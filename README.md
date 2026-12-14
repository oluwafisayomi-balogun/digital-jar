# good things jar

A shared jar for the year. Each week, everyone in the jar writes down one good thing, folds it and drops it in. Notes stay sealed, even from the person who wrote them, until the jar opens on 31 December.

## How it fits together

| Folder | What it is |
| --- | --- |
| `web/` | React + Vite + TypeScript app. Reads jars and note metadata straight from Supabase (row-level security decides what each person can see) and listens for new notes over Realtime. |
| `api/` | FastAPI service. Every write goes through here: making jars, invites, joining, writing notes. Note text is encrypted with AES-GCM before it reaches the database, and only `GET /jars/{id}/reveal` decrypts it, after the opening date. |
| `supabase/` | Postgres schema, row-level security policies and local auth config. |
| `design-canvas/` | Design mocks and the note drop prototype (`drop.html`). |

## Run it locally

You need Docker running, Node 22+, and [uv](https://docs.astral.sh/uv/).

```sh
# 1. database, auth and realtime (first run downloads the images)
npm install
npm run db:start

# 2. api on :8000
cd api
cp .env.example .env        # then fill in DATABASE_URL, SUPABASE_URL and NOTE_KEYS (see below)
uv sync
uv run uvicorn app.main:app --port 8000 --reload

# 3. web app on :5180
cd web
cp .env.example .env.local  # paste the publishable key from `npx supabase status`
npm install
npm run dev
```

Open http://127.0.0.1:5180. Sign-in emails land in Mailpit at http://127.0.0.1:54324.

Make a note key for `api/.env`:

```sh
cd api && uv run python -c "from app.crypto import new_key; print('NOTE_KEYS=1:' + new_key())"
```

Keep that key safe. Without it, sealed notes can never be opened.

## Tests

```sh
cd api && uv run pytest     # needs `npm run db:start` first
cd api && uv run ruff check .
cd web && npm run build
```

## Fonts

Every font is self-hosted from Fontsource and licensed under OFL or Apache 2.0. `npm install` in `web/` copies each license into `web/public/fonts/LICENSES/`.
# digital-jar
