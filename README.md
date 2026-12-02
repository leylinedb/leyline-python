# Leyline Python SDK (`leylinedb`)

Official Python client for the [Leyline](https://leylinedb.com) serverless graph database API.
Requires Python 3.11+ and provides both synchronous (`LeylineClient`) and asynchronous (`AsyncLeylineClient`) clients powered by `httpx`.

## Install

```sh
pip install leylinedb
```

## Quickstart

Set `LEYLINE_API_KEY` to a service-account credential with graph read access and `LEYLINE_ORGANIZATION_ID` to your organization identifier:

```python
import os

from leylinedb import LeylineClient, ListGraphsInput

with LeylineClient(token=os.environ["LEYLINE_API_KEY"]) as client:
    request = ListGraphsInput(organization_id=os.environ["LEYLINE_ORGANIZATION_ID"])
    for page in client.list_graphs_pages(request):
        for graph in page.graphs:
            print(graph.id, graph.name)
```

For async applications, use `AsyncLeylineClient` with `async with` and `async for`. Both clients default to `https://api.leylinedb.com` and automatically attach `x-amz-content-sha256` and `Leyline-Version` headers.

## Clearable inputs, pagination, and retries

- **Clearable fields:** Omit optional fields to leave them unchanged, pass `None` on clearable update fields (such as `UpdateGraphInput(description=None)`) to clear the value, or pass a string to replace it.
- **Pagination:** Use `client.<operation>_pages(request)` (sync or async) to iterate lazily until `next_token` is absent.
- **Idempotency & retries:** Omitted `client_token` values are generated once per call and reused across retries of that call, including throttling, transient `5xx`, and retryable `409 ConflictException` reasons (`concurrentModification`, `writeOutcomeUnknown`). Supply your own `client_token` to replay across process restarts.

## Documentation

- [SDK guides (`docs/`)](./docs/README.md)
- [Full Leyline documentation & API reference](https://leylinedb.com/docs/)
- [Python SDK reference](https://leylinedb.com/docs/sdk/python/)

## License

[Apache-2.0](./LICENSE)
