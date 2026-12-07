# Heat Pump Quote Portal

A heat-pump quote flow built to learn Next.js (Pages Router) and Django REST Framework.
All prices are fictional. Not affiliated with any company.

Live demo: https://heatpump-quote-portal.onrender.com/ (free plan: the first visit after a quiet period can take about a minute)

![Step 1 of the advice form: choose a house type](docs/advice-form.png)

![Quote page with the estimated price and the answers](docs/quote-page.png)

## Architecture

Browser → Next.js (SSG/SSR + API route) → Django REST API → PostgreSQL

| Route | Where | What it does |
|---|---|---|
| `/` | Next.js, SSG (regenerated at most every 30 s) | Landing page, link to your last quote |
| `/advies` | Next.js, static page | 3-step form, step and answers in the URL |
| `/offerte/[id]` | Next.js, SSR | Loads one quote from Django on the server |
| `POST /api/quotes` | Next.js API route | Forwards the form to Django |
| `POST /api/quotes/` | Django | Validates input, calculates the price, saves (60/hour per IP) |
| `GET /api/quotes/<uuid>/` | Django | Returns one quote, or 404 |
| `/admin/` | Django | Staff see all quotes |

`frontend/` and `backend/` are separate git repos ([frontend](https://github.com/leomacode/heat-pump-quote-portal-frontend), [backend](https://github.com/leomacode/heat-pump-quote-portal-backend)). This root repo holds `docker-compose.yml`, `render.yaml`, the screenshots in `docs/` and this README.

## Tech stack

Next.js 14.2.35, React 18.3.1, TypeScript 5.9.3, Node 20 · Django 5.2.20, Django REST Framework 3.18.3, psycopg 3.3.9, Python 3.12 · PostgreSQL 16 · Playwright 1.65.2

## How to run

Needs Docker, Python 3.12 and Node 20.

```bash
git clone https://github.com/leomacode/heat-pump-quote-portal.git
cd heat-pump-quote-portal
git clone https://github.com/leomacode/heat-pump-quote-portal-frontend.git frontend
git clone https://github.com/leomacode/heat-pump-quote-portal-backend.git backend

cp backend/.env.example backend/.env          # also read by the Postgres container
cp frontend/.env.example frontend/.env.local
docker compose up -d db

cd backend
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver                    # http://localhost:8000/admin/

cd ../frontend
npm install
npm run dev                                   # http://localhost:3000
```

To run everything in containers instead: `docker compose up --build` (stop the dev servers first, it uses ports 3000 and 8000).

Environment variables (example values in `backend/.env.example` and `frontend/.env.example`):

| Variable | File | Purpose |
|---|---|---|
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | `backend/.env` | Database name and credentials; the Postgres container creates them on first start |
| `POSTGRES_HOST`, `POSTGRES_PORT` | `backend/.env` | Where Django finds Postgres (compose sets the host to `db`) |
| `DJANGO_DEBUG` | `backend/.env` | `1` for local development; anything else is production mode |
| `DJANGO_SECRET_KEY` | `backend/.env` | Required when `DJANGO_DEBUG` is not `1` |
| `DJANGO_ALLOWED_HOSTS`, `DJANGO_CSRF_TRUSTED_ORIGINS` | `backend/.env` | Comma-separated, production only |
| `BACKEND_URL` | `frontend/.env.local` | Django base URL, used on the server only |

## How to test

```bash
cd backend && python manage.py test     # unit and API tests; needs the db container
cd ../frontend && npx playwright install   # once
npm run test:e2e                        # full flow in Chromium, Firefox, WebKit; needs both dev servers
```

## Deploy

`render.yaml` is a Render Blueprint: Postgres, the Django API and the Next.js site, all on the free plan. In the Render dashboard, choose New → Blueprint and select this repo.

Free-plan limits to know:

- Slow first request: services sleep after about 15 minutes idle. Waking one takes about a minute, but Next gives up on Django after 10 seconds. So the first quote after a quiet period can show "Er ging iets mis"; trying again then works.
- Database expiry: the free database expires 30 days after creation, and Render deletes it 14 days after that unless you upgrade.
- Public API: Django gets its own public URL, because free services can't talk to each other privately. Input limits and the rate limit still apply to direct requests.
- Shared rate limit: on Render, Next.js sits behind Render's proxy, so the rate limit is shared by all visitors. The fix is to forward the client IP that Render adds to `X-Forwarded-For`.

## Key decisions and trade-offs

- **SSG for the landing page, SSR for the quote page.** The landing page is the same for every visitor, so it is served as static HTML. Each quote is different and lives in Django, so it is loaded on the server: `BACKEND_URL` never reaches the browser and an unknown id becomes a real 404. Cost: every quote view is a request to Django.
- **Form step in the URL.** Refresh and the back button keep the answers. The current answer is saved with `replace` before `push`ing the next step, so going back lands on a URL that still has it. Cost: the URL is user input, so the page ignores invalid steps and does not allow skipping unanswered ones.
- **Proxy through a Next.js API route.** The browser only talks to Next.js, so Django needs no CORS setup. Locally (Docker Compose) Django is not exposed publicly; on Render's free plan it is (see Deploy). The route also adds a 10 s timeout (then 502) and forwards the visitor's IP for rate limiting. Cost: one extra hop.
- **No public list of quotes.** Quote ids are random UUIDs, so a quote URL cannot be guessed. localStorage keeps only the last quote id, not the answers. The first two answers (house type, floor area) do appear in the form URL, so they end up in browser history; for real customers I'd keep them out of the URL. Staff see all quotes in the Django admin. Cost: anyone with the link can open a quote.
- **Pricing in `services.py`.** The price is a plain function, tested without a database or HTTP, and the view only validates and serializes. The create serializer accepts only the three inputs, so a client cannot set its own price.
- **Limits in Django, not only in the form.** Very large inputs overflowed the price column and returned 500. Django now enforces the same limits as the form, and quote creation is rate-limited per IP. Cost: the rate-limit counts live in memory per gunicorn worker.

## What I learned

- Hydration errors come from anything that differs between server and browser. `localStorage` is read after mount, and dates are formatted on the server with a fixed time zone and passed as props.
- On a static page `router.query` is empty on the first render, so the form waits for `router.isReady` before reading the step.
- Validating in the form is for the user; validating in the API is for the database. Skipping the second turned a typo-sized input into a 500.

## Next steps

- CI with GitHub Actions: Django tests, lint, type check and Playwright on every push.
- Auth, so customers only see their own quotes.
- Keep Django private (paid plan or own server), so only Next.js can reach it.
