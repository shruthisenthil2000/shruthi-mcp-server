# Railway Deployment Plan — saksham-mcp-server

Deploy the FastAPI Google Docs + Gmail MCP server to [Railway](https://railway.app).

## Architecture

```mermaid
flowchart LR
  subgraph Railway
    ENV[Environment variables]
    SV[server.py startup]
    UV[uvicorn on PORT]
    AUTH[auth.get_creds]
    TOOLS[docs_tool / gmail_tool]
  end
  Client[HTTP client] --> UV
  ENV -->|GOOGLE_CREDENTIALS_JSON| SV
  SV -->|writes credentials.json| SV
  ENV -->|GOOGLE_TOKEN_JSON| AUTH
  UV --> AUTH
  AUTH --> TOOLS
```

## 1. Prerequisites

1. **Google Cloud Console**
   - Create a project and enable **Google Docs API** and **Gmail API**.
   - Configure OAuth consent screen.
   - Create OAuth credentials (**Desktop app**).
   - Download `credentials.json` into the project root (git-ignored).

2. **Local OAuth** (required once — interactive login does not run on Railway)

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   python auth.py
   ```

   This creates `token.json` locally. Never commit `credentials.json` or `token.json`.

3. **Railway account** — [railway.app](https://railway.app) and/or CLI: `npm i -g @railway/cli`

## 2. Repository config (included in this repo)

| File | Purpose |
|------|---------|
| `railway.toml` | Nixpacks build, uvicorn start command, health check on `/` |
| `.python-version` | Pins Python `3.11.9` for Nixpacks |
| `requirements.txt` | Python dependencies |
| `server.py` | Writes `credentials.json` from env; auto-approve on Railway; optional API key |
| `auth.py` | Loads `GOOGLE_TOKEN_JSON`; no interactive OAuth when `RAILWAY_ENVIRONMENT` is set |
| `.env.example` | Documents env var names (no secrets) |

**Start command** (from `railway.toml`):

```bash
uvicorn server:app --host 0.0.0.0 --port $PORT
```

Do not use `--reload` in production.

## 3. Deploy steps

### Option A — GitHub (recommended)

1. Push this repo to GitHub (no secrets in the repo).
2. Railway → **New Project** → **Deploy from GitHub repo** → select the repo.
3. Open the service → **Variables** → add variables from [§4](#4-required-environment-variables).
4. **Settings → Networking** → **Generate Domain** → note `https://<name>.up.railway.app`.
5. Wait for deploy; Railway builds with Nixpacks from `requirements.txt`.

### Option B — CLI

```bash
railway login
railway init
# or: railway link

railway variables set AUTO_APPROVE=true
railway variables set MCP_API_KEY="$(openssl rand -hex 32)"
railway variables set GOOGLE_CREDENTIALS_JSON="$(cat credentials.json)"
railway variables set GOOGLE_TOKEN_JSON="$(cat token.json)"

railway up
```

## 4. Required environment variables

| Variable | Required | Notes |
|----------|----------|-------|
| `GOOGLE_TOKEN_JSON` | **Yes** | Full contents of `token.json` |
| `GOOGLE_CREDENTIALS_JSON` | **Recommended** | Full contents of `credentials.json`; recreated on disk at startup |
| `AUTO_APPROVE` | **Yes** | Set to `true` to skip local CLI approval |
| `MCP_API_KEY` | **Strongly recommended** | Secret; clients must send header `X-API-Key: <value>` on tool routes |
| `PORT` | Auto | Set by Railway |
| `RAILWAY_ENVIRONMENT` | Auto | Enables deployment mode (auto-approve, no disk token write) |

`AUTO_APPROVE` can be omitted if you rely on `RAILWAY_ENVIRONMENT` alone (auto-approve still runs), but setting `AUTO_APPROVE=true` is explicit and matches local `.env.example` docs.

## 5. Secure handling of credentials

### Do

- Store secrets only in **Railway Variables** (treat as sensitive).
- Keep `credentials.json` and `token.json` in `.gitignore`.
- Use `MCP_API_KEY` on any public Railway URL.
- Rotate `MCP_API_KEY` if exposed.

### Do not

- Commit `credentials.json`, `token.json`, or `.env`.
- Log env var values.
- Share Railway variable screenshots publicly.

### How secrets are used at runtime

- **`GOOGLE_CREDENTIALS_JSON`** — `server.py` writes `credentials.json` on container start (ephemeral disk).
- **`GOOGLE_TOKEN_JSON`** — `auth.py` loads from memory via `Credentials.from_authorized_user_info`; **not** written to disk when `RAILWAY_ENVIRONMENT` is set.
- **Token refresh** — Access tokens refresh in memory using the refresh token. The env var remains the source of truth; update `GOOGLE_TOKEN_JSON` in Railway only if you re-run OAuth locally or Google revokes the token.

## 6. Post-deploy verification

```bash
APP=https://<your-service>.up.railway.app
KEY=<your-mcp-api-key>

curl "$APP/"
curl -H "X-API-Key: $KEY" "$APP/tools"

curl -X POST "$APP/append_to_doc" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $KEY" \
  -d '{"doc_id":"YOUR_DOC_ID","content":"hello from railway"}'

curl -X POST "$APP/create_email_draft" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $KEY" \
  -d '{"to":"you@example.com","subject":"test","body":"hi"}'
```

- `GET /` — no API key (Railway health check).
- `/tools`, `/append_to_doc`, `/create_email_draft` — require `X-API-Key` when `MCP_API_KEY` is set.

Logs: `railway logs`

## 7. Updating OAuth token

If Google APIs return auth errors after a long time:

```bash
python auth.py   # locally, with credentials.json present
railway variables set GOOGLE_TOKEN_JSON="$(cat token.json)"
```

Redeploy if the service does not pick up variable changes immediately.

## 8. Optional: Railway Volume for token persistence

For advanced setups, mount a volume (e.g. `/data`) and set `TOKEN_PATH=/data/token.json`, then extend `auth.py` to read/write that path when deployed. The default env-var-only path is enough for hobby/dev use.

## 9. Troubleshooting

| Symptom | Likely cause |
|---------|----------------|
| `Missing GOOGLE_TOKEN_JSON` | Variable not set or invalid JSON |
| `401 Invalid or missing API key` | Missing/wrong `X-API-Key` header |
| Health check fails | App not binding to `0.0.0.0:$PORT` |
| Google API 403 | APIs not enabled or doc not shared with OAuth account |
| Deploy hangs on approval | `AUTO_APPROVE` not true and `RAILWAY_ENVIRONMENT` missing (should not happen on Railway) |

## 10. Related files

- `render.yaml` — optional Render.com blueprint (ignored by Railway)
- `README.md` — local development setup
