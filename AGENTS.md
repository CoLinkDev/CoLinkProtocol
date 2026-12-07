# CoLink Protocol Agent Notes
Read README.md first. You MUST follow the design principles, design cleanliness and coupling rules, versioning, and compatibility rules defined in README.md.

## Keep the Protocol Clean
- The protocol documents are not a catch-all. They contain only what the parties must agree on to interoperate: messages, fields, states and timing that the other party observes, error codes, and security requirements.
- Before writing, review every addition: Does the other party observe or depend on it? If not, it is implementation policy (heuristics, retry and route preferences, development-environment allowances, UI behavior) and belongs in `ImplementGuide`, or nowhere. Would removing it affect interoperability or security? If not, do not add it.
- Prefer leaving a local decision to implementations, with a link to `ImplementGuide`, over fixing it in normative text.
- Do not change protocol documents without the user's approval of the concrete change.

## Unreleased Versions
- A protocol version is released once it is on `master`. A version that exists only on the current working branch is unreleased.
- Change an unreleased version in place: edit its documents and its CHANGELOG section directly, do not bump the version again, and do not add compatibility or degradation rules between revisions of that unreleased version. Compatibility is evaluated only against released versions.
- To check, compare the `Current Protocol Version` on `master` with the working branch.

## Changelog Rules
- Only add new entries to CHANGELOG.md. Never modify existing version sections of released versions (see [Unreleased Versions](#unreleased-versions)). Existing version entries (e.g., "v1.4.0 — 2026-07-30") and their content are immutable. Document path changes are tracked in the new entry, not by editing the old one.
- When refactoring documentation without changing protocol behavior, add a section under the appropriate protocol category (P2P Protocol, Business Protocol, Server Protocol) without version.

## Pre-Change Checks
- Classify the change into one of the following categories: P2P protocol, Business protocol, REST API, or documentation clarification with no impact on online runtime behavior.
- Evaluate bidirectional compatibility: legacy sender ↔ new receiver, new sender ↔ legacy receiver.
- Any cryptography-related changes require an assessment of protocol version impacts (refer to the "Cryptography Change Rules" section in README).

## Post-Change Synchronization
- Update the corresponding README files, including the `Current Protocol Version`, version negotiation rules, flowcharts, field tables, examples and cross-references (where applicable).
- For newly added capabilities, document the minimum supported protocol version, runtime behavior under version mismatches, and degradation paths for older peers.
