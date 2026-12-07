# CoLink Protocol Documentation

## Organization

- [`CoLinkServerRESTAPI`](CoLinkServerRESTAPI/) — HTTP and WebSocket protocols between devices and the cloud server, including [tunnels](CoLinkServerRESTAPI/tunnel/) for bulk device-to-device byte streams.
- [`CoLinkP2P`](CoLinkP2P/) — Device-to-device discovery, authentication, pairing, connection and transport protocols.
- [`CoLinkBusiness`](CoLinkBusiness/) — Transport-agnostic application-level messages.
- [`CoLinkURLScheme`](CoLinkURLScheme/) — The `colink://` URL scheme used to trigger actions in CoLink applications (deeplinks, pairing URLs).
- Normative requirements in protocol directories take precedence over `ImplementGuide`. If the two conflict, the implementation guide should be corrected — guides MUST NOT override protocol text.
- This repository is the sole source of protocol definitions. Implementations MUST strictly align with published protocol documents and MUST NOT define or modify protocol semantics through implementation code.

## Conventions

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT", "MAY" in all documents within this repository are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## Device Identity & Cryptography

Each device generates a local identity on first launch. A device identity consists of:

| Component | Source | Mutability |
|-----------|--------|-----------|
| Device ID | Random UUID v4 | Immutable |
| Display name | System hostname or device model | Mutable (user can rename) |
| Platform type | OS detection (`windows`, `macos`, `linux`, `android`, `ios`) | Immutable |
| Ed25519 key pair | Cryptographic generation | Mutable (explicit key rotation only) |

### Cryptography Change Rules

- Signature inputs MUST precisely define field order, character encoding, binary encoding, domain separation strings, and canonicalization rules.
- Nonce, IV, random values, and keys MUST specify length, generation method, uniqueness requirements, and lifecycle.
- Any change that alters signature results, pairing codes, key derivation, encrypted frame format, or authentication semantics MUST undergo protocol version and bidirectional compatibility assessment.
- Example keys and signatures are for format illustration only — they MUST NOT imply use of fixed keys, fixed nonces, or predictable randomness.

## Design Principles

- Server protocol: HTTP REST + WebSocket, handles account system, account-scoped cloud data, and message relay
- The Cloud WebSocket is primarily the control plane (signaling, presence, and lightweight business messages). Features that support tunnels send remote bulk traffic through tunnel nodes; relay data modes defined by existing Business Protocol documents (for example, `file.v3` and `camera.v2`) remain valid
- P2P protocol: peer discovery + WebSocket direct connection, handles device pairing
- Business protocol: unified message format, transport-agnostic (works over both server relay and P2P direct connections)

## Design Cleanliness and Coupling

Protocol designs MUST be clean and loosely coupled. Before adding a field, message, endpoint, or cross-reference, check:
- **Layering.** Infrastructure layers (Server REST API, tunnels, Cloud WebSocket, P2P transport) MUST NOT know business protocol names, versions, or semantics. A lower layer MUST NOT need to change when a business protocol is added or upgraded. Lower layers do not validate, allowlist, or branch on business identifiers.
- **Ownership.** Every concept has exactly one defining document. Other documents link to it and MUST NOT restate or redefine it. Behavior that several features need (for example, reliable delivery or the HTTPS data endpoint on the P2P service port) belongs in a shared document, not inside one feature that others then depend on.
- **Dependency direction.** Business protocols may depend on infrastructure, never the reverse. Protocol requirements MUST be defined in protocol documents, not only in `ImplementGuide`; linking to `ImplementGuide` for decisions that the protocol deliberately leaves to implementations is allowed. A newer protocol version SHOULD NOT depend on details defined only in an older version that may later be deprecated.
- **Minimal surface.** Do not add a field "for later", for metering, or for diagnostics unless a current requirement needs it. Every required field is a permanent compatibility commitment.
- **Capability versus state.** Discovery and capability results describe what is supported or enabled, not transient state (quotas, load). Transient conditions are reported where the operation fails.
- **Self-check.** For each change, ask: if a new business protocol used this, or this business protocol released v(n+1), what else would have to change? If the answer includes the server, a lower layer, or an unrelated feature, redesign.

## Versioning

There are three independent version axes. They are bumped separately and serve different purposes:

| Version | Where declared | Exchanged when | Governs |
|---------|---------------|----------------|---------|
| **P2P Protocol Version** | `CoLinkP2P/websocket/README.md` top | `protocol.hello` → `protocolVersion` | Transport-layer handshake: message envelope format, auth/pairing flow, cipher negotiation, key exchange method |
| **Business Protocol Version** | `CoLinkBusiness/README.md` top | `business.v1.version` → `businessVersion` | Application-layer messages: text, clipboard, file transfer, music sync, system info |
| **Cloud WebSocket Protocol Version** | `CoLinkServerRESTAPI/websocket/v1.md` top | WebSocket connection query parameter `wsVersion` | Cloud connection lifecycle, envelope, presence events, relay/broadcast behavior, and server-initiated WebSocket messages |

The `vx` in message type names (e.g. `business.v1.version`, `auth.v1.challenge`) is a message schema major version. It is part of the message type string, but it is not the same thing as the advertised P2P or Business semver. Each document defines which advertised version governs a message. For example, `business.v1.key-exchange` is part of the P2P encrypted-session setup and is governed by the P2P Protocol Version.

P2P, Business, and Cloud WebSocket each follow their own semantic versioning rules declared in their respective documents. Modifying one protocol MUST NOT automatically bump either of the others.

### Message Type Namespace vs Version Axis

The namespace in a message type name (e.g., `business.v1.*`) does not always indicate which version axis governs it. The governing axis is determined by the message's **role in the protocol stack**, not its namespace:

| Message Type | Namespace | Governed By | Reason |
|--------------|-----------|-------------|--------|
| `protocol.hello` | protocol | P2P Protocol Version | Transport handshake |
| `auth.v1.challenge` | auth | P2P Protocol Version | Authentication flow |
| `business.v1.version` | business | P2P Protocol Version | Business session setup |
| `business.v1.key-exchange` | business | **P2P Protocol Version** | Encrypted session setup |
| `message.v1.text` | message | Business Protocol Version | Application message |
| `file.v3.offer` | file | Business Protocol Version | Application feature |
| `relay` | (cloud) | Cloud WebSocket Protocol Version | Cloud transport |

**Key principle**: Messages involved in transport-layer setup (handshake, authentication, encryption negotiation) are governed by the P2P Protocol Version, even if their namespace suggests otherwise. Application-layer feature messages are governed by the Business Protocol Version.

Each protocol document specifies which version axis governs the messages it defines. When checking version compatibility in code, always use the correct version variable:
- P2P layer: check `protocolVersion` (from `protocol.hello`)
- Business layer: check `businessVersion` (from `business.v1.version`)
- Cloud layer: check `wsVersion` (from WebSocket connection URL)

## Compatibility Rules

- Adding backward-compatible capabilities bumps the minor version. Clarifications with no wire-level impact use a patch version. Breaking changes MUST bump the major version. If a change cannot satisfy both forward and backward compatibility, a new protocol version MUST be released.
- Within the same minor version: existing field semantics, data types, required status, default behavior, and lifecycle semantics MUST NOT change. New fields MUST be optional with well-defined fallback handling when absent. Existing fields, message types, or behaviors MUST NOT be removed directly; deprecated items MUST retain backward-compatible semantics for older peers.
- Receivers SHOULD only read fields required for current logic and MUST ignore unknown fields — messages MUST NOT be rejected due to unrecognized fields. When adding new enum values, message types, or reason codes, fallback behavior for older implementations MUST be defined.
- New capabilities (minor version bumps) MUST document the minimum peer version required. Within the same major version, the higher-version peer MUST detect the peer's advertised version during handshake and gracefully degrade when the peer does not meet the minimum — the protocol document MUST specify the exact degradation path (which phase to skip, which derivation to use, etc.). Documents MUST NOT describe only the ideal flow between peers at the same new version.
- When bumping a protocol version, the corresponding README's `Current Protocol Version`, version negotiation rules, flow diagrams, field tables, examples, and cross-references MUST be updated accordingly. Version files in implementation repositories only record which published protocol version the implementation currently aligns with.

**Version compatibility rules** are defined independently by each protocol (see respective documents).

## Reason Format

The `reason` field in protocol messages supports a structured format for machine-parseable reason codes.

### Format

```
colink:{domain}.{code}.{version}
```

| Part       | Description                                            | Example        |
|------------|--------------------------------------------------------|----------------|
| `colink:`  | Fixed prefix, used to identify structured reason codes | —              |
| `{domain}` | Protocol domain the reason belongs to                  | `auth`, `pairing`, `transfer` |
| `{code}`   | Specific reason identifier in snake_case               | `user_rejected`, `storage_full` |
| `{version}`| Format version                                         | `v1`           |

### Parsing Rules

- If the `reason` string starts with `colink:` → structured reason code, parse and handle by semantics.
- Unrecognized structured codes (valid prefix but unknown domain/code) MUST be treated as a generic failure within that domain.
- Each domain defines a `colink:{domain}.generic.v1` reason as the fallback. Senders that cannot find a specific reason MUST use the generic reason for that domain and describe details in `message`.
