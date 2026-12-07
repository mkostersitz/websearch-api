# Admin API key

Docs, scripts and tests used to contain a hard-coded admin API key. That key
belonged to an old local database and has been replaced everywhere with the
placeholder `<your-admin-api-key>` or the `ADMIN_API_KEY` environment variable.

## Get a key

Keys are random (`GA_...`) and stored hashed in MongoDB, so each database
needs its own. With MongoDB running on `localhost:27017`:

```bash
python scripts/create_admin.py
```

It prints the admin API key **once**. If the admin client already exists the
key is not shown again; delete that client from the `websearch_api` database
and rerun, or create a new client with an existing admin key:

```bash
curl -X POST http://localhost:8000/api/v1/admin/clients \
  -H "X-API-Key: $ADMIN_API_KEY" -H "Content-Type: application/json" \
  -d '{"name": "my-client", "rate_limit_per_minute": 100}'
```

## Use it

Export it in your shell (or a git-ignored `.env`), never in tracked files:

```bash
export ADMIN_API_KEY="GA_..."
```

| Where | What changed |
|---|---|
| `run.sh` | reads `ADMIN_API_KEY` from the environment (used by `./run.sh test`) |
| `start-dashboard.sh` | prints `ADMIN_API_KEY` if set, otherwise a hint |
| `tests/test_integration.py` | reads `ADMIN_API_KEY`; authenticated tests fail without it |
| `*.md` docs | `<your-admin-api-key>`: substitute your key or `$ADMIN_API_KEY` |
