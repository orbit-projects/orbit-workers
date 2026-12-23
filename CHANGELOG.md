# Changelog

Notable changes to `orbit-workers` are recorded here.

## Unreleased

- Initial release notes for provider-neutral queue and publisher contracts and the bounded async
  worker runner, including retry limits, sanitized failure metadata, and cancellation handling.
- Documented at-least-once delivery and queue-adapter ownership. Broker implementations, durable
  storage, dead-letter handling, and exactly-once processing are outside this package.
