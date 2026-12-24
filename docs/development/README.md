# Orbit Workers: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pip-audit --skip-editable --progress-spinner off
pytest
ruff check src tests
ruff format --check src tests
mypy
```

The local CPython 3.11.14, 3.12.14, 3.13.15, and 3.14.7 runs each passed 26 tests, lint,
formatting, strict type checks, dependency audit, and wheel/source builds. Hosted CI and broker-backed
deployment validation remain separate release gates.

## Release readiness

Before publication, align the alpha version and release state across `pyproject.toml`,
`CHANGELOG.md`, and release notes. Build and inspect the wheel and source distribution, checking the
public queue/publisher contracts, runner modules, license, typing marker, and dependency metadata.
CI installs each archive into a separate temporary target without resolving dependencies and
verifies the import comes from that target. Verify clean installation on CPython 3.11–3.14 and keep
provider SDKs outside this contract package.

Review message and settlement behavior against the README. Confirm bounded worker concurrency,
payload and header sizes, prefetch requirements for adapters, and exactly-once settlement ownership.
Verify that handler failure uses the configured bounded exponential retry policy and attempt limit;
queue receive or settlement failure raises a sanitized `WorkerQueueError` and stops the worker
group. Preserve cancellation behavior: cancelled deliveries remain unsettled for broker redelivery,
and shutdown can be delayed by handlers that suppress cancellation. Confirm that the runner leaves
queue shutdown to the adapter/application host and does not install signal handlers.

Keep delivery claims at-least-once. Publisher adapters return only after backend confirmation and
raise on failed or ambiguous publication, but duplicate delivery remains possible and consumer side
effects require idempotency. Do not claim durable storage, dead-letter storage, cross-worker
ordering, or exactly-once processing unless a separately documented adapter provides those
properties. Release notes should describe changes to retry timing, attempt counting, visibility or
lease behavior, settlement failure, cancellation, and shutdown limits.

Record local fake-backed tests, hosted CI, and broker validation as separate evidence. A live
adapter check should identify its broker/version, queue durability and visibility/lease settings,
prefetch and confirmation behavior, retry/redelivery scenarios, and cancellation/restart behavior.
The `WorkQueue` contract suite does not establish these backend properties. State any unverified
adapter behavior explicitly and keep provider credentials, SDKs, and lifecycle in the adapter.

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
