# Python SDK Documentation

This directory holds handwritten Python guides and examples owned by `leylinedb/leyline-python`.
Generated source files under `src/leylinedb/` and `AGENTS.md` are synced automatically from the Leyline API contract; edit `README.md`, `docs/`, `examples/`, and `tests/` directly in this repository.

## Topics

- **Sync & Async Clients:** `LeylineClient` and `AsyncLeylineClient` share identical typed input/output models and context-manager lifecycle (`with` / `async with`).
- **Clearable Optional Fields:** Omitting a field leaves it unchanged (`UNSET`), passing `None` serializes JSON `null` to clear it, and passing a value replaces it.
- **Retries & Errors:** Transient `429`, `5xx`, and retryable `409 ConflictException` reasons (`concurrentModification`, `writeOutcomeUnknown`) retry automatically while honoring `Retry-After` and keeping `client_token` stable.
- **API Reference:** See [leylinedb.com/docs/api/](https://leylinedb.com/docs/api/) for every operation, error shape, and role permission.
