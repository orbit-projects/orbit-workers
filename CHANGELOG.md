# Changelog

Notable changes to `orbit-workers` are recorded here.

## Unreleased

- Remove dependency-manifest and source-path inventories from the architecture guide; keep the public contract and broker boundary.
- Remove stale local test, lint, type-check, audit, and build results from public documentation.
- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.
- Initial release notes for provider-neutral queue and publisher contracts and the bounded async
  worker runner, including retry limits, sanitized failure metadata, and cancellation handling.
- Documented at-least-once delivery and queue-adapter ownership. Broker implementations, durable
  storage, dead-letter handling, and exactly-once processing are outside this package.
