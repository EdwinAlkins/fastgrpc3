# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/) (0.x: the API may change between minor
versions).

## [0.1.3] - 2026-12-27

### Added

- Python 3.15: the test suite runs on it, on both transports (the tonic one has Python 3.15
  wheels since fastgrpc3-transport 0.1.2).

### Changed

- Requires protoruf 0.6.0 or later, the first release with Python 3.15 wheels.

## [0.1.2] - 2026-11-02

### Documentation

- A logo: on the README (GitHub and PyPI) and the documentation home page; the bird mark is
  the documentation's icon and favicon.

## [0.1.1] - 2026-10-30

### Documentation

- The documentation is online: https://edwinalkins.github.io/fastgrpc3/ (published from `docs/` by GitHub Pages).
- New README: what fastgrpc3 is for, the performance against `grpc.aio` and fastgrpc2,
  links that work on PyPI; a rewritten performance page.
- Package metadata: project URLs (documentation, repository, changelog, issues), keywords,
  "Beta" status.

## [0.1.0] - 2026-10-30

First release: a FastAPI-like gRPC framework for Python on the protoruf codec.

### Added

- Contracts both ways: Pydantic models to `.proto` (code first, field numbers pinned in
  `proto.lock`), and `.proto` files to generated models, services and typed clients
  (`fastgrpc3 generate`); `fastgrpc3 export`, `lock`, `check`, `breaking --against REF`.
- Server: the four kinds of call from `async` handlers, dependency injection
  (`Depends`, sub-dependencies, per-call cache, `yield` cleanup, overrides, `@blocking`),
  hooks, middlewares, exception handlers, `GrpcError` with the standard `google.rpc`
  details, deadline propagation, request validation (`validate_requests=False` to skip it).
- Typed clients (`GrpcClient`, `Channel`): TLS, mTLS, bearer tokens, retries, deadlines.
- Explicit transport security (`TLS`, `MTLS`, `Insecure`), size limits, compression,
  keepalive, admission limit.
- Health checking (`grpc.health.v1`), server reflection (v1, v1alpha), interactive docs
  (Swagger UI, OpenAPI, JSON gateway: extra `fastgrpc3[docs]`).
- `fastgrpc3 run app:app [--workers N] [--transport grpc_aio|tonic]`, `TestClient`.
- Two transports: `grpc.aio` (default) and tonic, a Rust server (extra `fastgrpc3[tonic]`,
  experimental): `GrpcApp(transport=...)`, `FASTGRPC_TRANSPORT`, `available_transports()`.

[0.1.3]: https://github.com/EdwinAlkins/fastgrpc3/releases/tag/v0.1.3
[0.1.2]: https://github.com/EdwinAlkins/fastgrpc3/releases/tag/v0.1.2
[0.1.1]: https://github.com/EdwinAlkins/fastgrpc3/releases/tag/v0.1.1
[0.1.0]: https://github.com/EdwinAlkins/fastgrpc3/releases/tag/v0.1.0
