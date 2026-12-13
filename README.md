# Switchboard

Switchboard is a remote MCP (Model Context Protocol) server that puts five business tools behind one service: Postgres, Pinecone, Google Sheets, Gmail and Google Calendar. 

## Design choices

- It runs remotely over Streamable HTTP. It is not a local stdio script.
- Auth is OAuth 2.1. The server only checks bearer tokens issued by an outside identity provider (Auth0). It never handles login or issues tokens itself.
- Access tokens are JWTs, checked locally against the provider's public JWKS, so there is no session store to run.
- Every tool carries MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`), so a calling agent can judge the risk before it invokes anything.
- Tools are higher-level operations, not one-to-one wrappers around each API's endpoints.
- Resources and prompts are implemented as well as tools. Most example servers skip them.
- SQL has three layers of protection: parameterized queries, least-privilege database roles, and a separate statement-shape guard.
- There is a pytest suite and CI, plus a LangGraph client in `client/` that runs an agentic task against the live server from start to finish.

[`docs/architecture.md`](docs/architecture.md) has the full design and a request-flow diagram. [`docs/requirements.md`](docs/requirements.md) has the functional and non-functional requirements I built against.

## Tools

| Integration | Tools |
|---|---|
| Postgres | `query_database`, `list_tables`, `describe_table`, `execute_write` |
| Pinecone | `list_indexes`, `semantic_search`, `upsert_documents`, `delete_vectors` |
| Google Sheets | `read_range`, `list_sheets`, `append_row`, `update_range` |
| Gmail | `search_emails`, `read_email`, `create_draft`, `send_email` |
| Google Calendar | `list_events`, `check_availability`, `create_event` |

There are also `ping` and `whoami`, for checking connectivity and auth.

Resources: `switchboard://postgres/schema` (the live database schema) and `switchboard://calendar/upcoming` (events for the next 7 days).

Prompts: `draft_follow_up_email` and `summarize_week_events`.

## Running it

This stops at a working local Docker Compose setup. I still built it the way I'd build something deployed, with OAuth, locked-down database roles and tests. The commands below are PowerShell.

### 1. Clone and configure

```powershell
git clone <this repo>
cd switchboard-mcp
Copy-Item .env.example .env
```

Fill in `.env`. `.env.example` explains each variable and where to get it. You'll need:

- An Auth0 tenant with an API and a Machine-to-Machine application. `docs/architecture.md` explains the auth model.
- Postgres credentials of your own choosing. The server creates the roles itself on first boot (see `db/init/`).
- A Pinecone API key.
- Google OAuth credentials, created once with `python scripts/google_oauth_setup.py` (the script's docstring explains how).

### 2. Start it

```powershell
docker compose up --build
```

This starts the server next to a local Postgres container seeded with demo data.

### 3. Run the tests

```powershell
pip install -e .
pip install -r requirements-dev.txt
pytest tests/ -v
```

To poke at the running server by hand, `scripts/call-tool.ps1` wraps the MCP Inspector CLI:

```powershell
$env:SWITCHBOARD_TOKEN = "..."  # see scripts/ for how to get one
.\scripts\call-tool.ps1 -ToolName list_tables
```

### 4. Try the agent

```powershell
cd client
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env   # fill it in
python agent.py
```

This runs a LangGraph agent against the live server. It checks calendar availability, drafts a follow-up email and logs the outcome to a Google Sheet.

## Security

- Postgres: queries are parameterized, and the code enforces it. The read path runs under a database role with no write permissions, and the statement-shape guard is a third, independent layer.
- Every tool output is treated as untrusted before it goes back into the calling agent's context.
- Each integration gets its own least-privilege credentials, so no single credential can reach every tool.

## CI

On every push, GitHub Actions runs `ruff`, the pytest suite, an import check against the actual entrypoint, and a Docker build check.

## Repo structure

```
switchboard-mcp/
├── src/switchboard/
│   ├── server.py              # entry point; registers every tool, resource and prompt
│   ├── auth/                  # Auth0 token validation, scopes
│   ├── core/                  # config, lifespan (connection pools), Google credentials
│   ├── tools/                 # one module per integration
│   ├── resources/
│   ├── prompts/
│   └── security/              # SQL guard
├── client/                    # LangGraph agent that exercises the server end to end
├── db/init/                   # schema, seed data, role provisioning
├── tests/
├── scripts/                   # setup and manual-testing helpers
├── docs/
└── .github/workflows/ci.yml
```

## License

MIT. See `LICENSE`.
