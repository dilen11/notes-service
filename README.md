# Team Notes

A backend for small teams to write, share and search notes. Built with Python, FastAPI and SQLite.

## What it does

- People sign up, create teams and add teammates.
- Each note belongs to one team and is either shared with that team or private to its author.
- Notes can be tagged, searched, edited, deleted and restored.
- Every saved version of a note is kept.

## Run it

With Docker:

```bash
docker compose up --build
```

Or with Python 3.11+:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
uvicorn app.main:app
```

Then open <http://localhost:8000/docs> to try every endpoint. Run the tests with `python -m pytest`.

## Services

| Part | Job |
| --- | --- |
| Auth | Sign-up, login and logout. Repeated failed logins are blocked for a while |
| Teams | Teams, members, and owner or member roles |
| Notes | Notes, tags, search, trash and version history |
| Database | One SQLite file, so there is no database server to run |

## API

Everything except register, login and health needs an `Authorization: Bearer <token>` header.

| Endpoint | What it does |
| --- | --- |
| `POST /auth/register`, `/auth/login`, `/auth/logout` | Create an account, log in, log out |
| `GET /auth/me` | Show the current user |
| `GET /teams`, `POST /teams` | List your teams, or create one |
| `PATCH /teams/{id}` | Rename a team |
| `GET /teams/{id}/members`, `POST` | List members, or add one by email |
| `PATCH /teams/{id}/members/{user_id}`, `DELETE` | Change a role, or remove a member |
| `POST /teams/{id}/notes` | Create a note |
| `GET /notes` | List and search with `q`, `tag`, `team_id`, `trashed`, `limit`, `cursor` |
| `GET /notes/{id}`, `PATCH`, `DELETE` | Read, edit or delete a note |
| `POST /notes/{id}/restore` | Restore a deleted note |
| `GET /notes/{id}/versions`, `GET .../versions/{n}` | List old versions, or read one |
| `POST /notes/{id}/versions/{n}/restore` | Go back to an old version |
| `GET /health` | Check that the service is working |

Editing a note or going back to an old version needs an `If-Match` header with the note's `ETag`, such as `If-Match: "1"`.

## Design choices

1. **One rule decides who can see a note.** It is a single query in `app/notes_store.py` that every read and write uses, so no endpoint can skip it. The tradeoff is that a note can't be shared with two teams.
2. **Edits never silently overwrite each other.** If a teammate saved first, the second save gets a `412` error. The tradeoff is that the client has to fetch the note and try again.
3. **SQLite instead of Postgres.** It needs no setup and is enough for small teams. The tradeoff is that the service runs on one machine only.

## With more time

- **Add:** permanent deletion, password reset and email invitations.
- **Change:** rank search results by relevance instead of by last update.
- **Stop:** running database migrations every time the app starts.

