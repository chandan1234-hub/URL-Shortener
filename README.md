# URL Shortener

A TypeScript URL shortener with a React and Vite frontend, an Express API, and
PostgreSQL storage through Prisma.

## Run with Docker Compose

Docker Compose starts the frontend and API. Short URL creation and redirects
require an existing PostgreSQL 15+ database provisioned with the schema
expected by the backend; Compose does not create one. Configure the backend
environment in `backend/.env` before starting the stack. The file is not tracked
by Git. Set `DATABASE_URL` to a connection string using a hostname reachable
from inside the backend container. For a database running on the host with
Docker Desktop, use `host.docker.internal` instead of `localhost`.

For example, add this to `backend/.env`:

```dotenv
DATABASE_URL=postgresql://user:password@host.docker.internal:5432/shortener
```

Then start the stack:

```sh
docker compose up --build
```

Open the frontend at <http://localhost:5173>. The API is available at
<http://localhost:3000>. The frontend uses `http://localhost:3000` by default
in local development. To target another API origin, set `VITE_API_URL` to a
URL reachable by the browser and rebuild the frontend with
`docker compose up --build`.

## Deploy on Vercel

The root `vercel.json` configures the `backend` Express service and `frontend`
Vite service. `/api/*` requests and 8-character short-link paths route to the
backend; all other paths route to the frontend. Set `DATABASE_URL` in the
Vercel project environment for short URL creation and redirects. The frontend
uses the same origin for API requests in production.

The API health check can pass without `DATABASE_URL`, but creating or resolving
short URLs will fail until the database is configured.
