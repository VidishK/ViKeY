# ViKeY

An AI workflow helper built for the Auth0 "Authorized to Act" / Token Vault hackathon. You describe a workflow in plain English, and the app can fetch your GitHub starred repositories and write them into a Notion database.

Auth0 is used for login. GitHub access uses GitHub OAuth, and the access token is stored in a local session file (`Backend/sessions.json`). Notion is connected with a static integration secret (`NOTION_SECRET`), not a per-user OAuth token.

## What's in the repo

```
ViKeY/
├── Backend/
│   ├── main.py              # FastAPI app: Auth0, GitHub, Notion, workflows
│   └── requirements.txt
└── Frontend/
    └── index.html           # Standalone UI (open this in a browser)
```

The frontend is a single HTML page. `Frontend/package.json` only lists `@anthropic-ai/claude-agent-sdk`; there is no separate React `src/` app in this repository. `Frontend/node_modules` is committed, which is why the repo is large.

## Setup

### 1. Auth0 and API keys

Create a Regular Web Application in Auth0 and note the domain, client ID, and client secret. You will also need a GitHub OAuth app, a Notion internal integration (share at least one page with it), and an Anthropic API key.

In `Backend/`, create a `.env` file (the backend loads it with python-dotenv). There is no `.env.example` in the repo today. The variables `main.py` reads are:

```bash
AUTH0_DOMAIN=
AUTH0_CLIENT_ID=
AUTH0_CLIENT_SECRET=
AUTH0_AUDIENCE=
ANTHROPIC_API_KEY=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
NOTION_SECRET=
```

The Auth0 and GitHub callback URLs in the code are `http://localhost:8000/auth/callback` and `http://localhost:8000/auth/github/callback`. After GitHub connects, the backend redirects to `http://localhost:3000`. CORS allows `localhost:3000` and `localhost:8000`.

### 2. Backend

```bash
cd Backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

`GET http://127.0.0.1:8000/health` reports whether Auth0, GitHub, Notion, and Anthropic keys are present.

### 3. Frontend

Open `Frontend/index.html` in a browser, or serve that folder on port 3000 if you want the GitHub OAuth return URL to match the backend redirect.

## Main API routes

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | Configuration check |
| GET | `/auth/login` | Start Auth0 login |
| GET | `/auth/github` | Start GitHub OAuth for a session |
| GET | `/session/{session_id}` | Whether GitHub and Notion are connected |
| GET | `/github/starred` | Starred repos for the connected GitHub account |
| GET | `/notion/databases` | Notion databases visible to the integration |
| POST | `/workflow/generate` | Claude turns a prompt into workflow steps |
| POST | `/workflow/run` | Fetch starred repos and upsert them into a Notion database titled "GitHub Starred Repos - ViKeY" |

`/workflow/generate` may mention other product names in its prompt schema, but the implemented runner is the GitHub → Notion path above.

## License

MIT
