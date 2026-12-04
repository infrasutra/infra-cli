# Building the app

## Which stack

In this order:

1. **The folder already has code.** Use what is there. Do not add a second
   framework or rewrite what works.
2. **The workspace has a standard.** `search_docs` for "tech stack", "engineering
   standards" or "how we build". A team's own rules beat the default below.
3. **The brief names one.** Use it.
4. **None of those.** TypeScript throughout: a Vite and React frontend, a Node
   API, PostgreSQL. It builds fast, and one language keeps the repository small.

Write the choice and the reason under "How it runs" in the spec.

Add a dependency only when the app needs it. A form does not need a form
library, and a three-route API does not need a framework with plugins.

## Layout

The layout the deploy expects, with one Dockerfile per deployed service:

```
api/            the API, its tests, its migrations, its Dockerfile
web/            the frontend, its Dockerfile, default.conf.template
infra.yaml      the three services
DELIVERY.md     where everything is
README.md       how to run it here
.dockerignore   .git, node_modules, dist, .env
```

Dockerfiles are built from the repository root (`context: .`), so their `COPY`
lines start with `api/` or `web/`.

## What the API must do

- Listen on `$PORT`, default 8080, on `0.0.0.0`.
- Take every setting from the environment. `DATABASE_URL` is the only way it
  learns about the database.
- Serve `GET /healthz` that runs `SELECT 1` and answers 200 only if it worked.
- Create and change its own tables with migrations that are safe to run twice,
  at start or as `pre_deploy`.
- Validate everything a request sends: types, lengths, required fields. Use
  query parameters, never text pasted into SQL.
- Answer errors as JSON with a message a person can read, and never include a
  stack trace or a connection string.
- Log to standard output. `infra logs` reads it.

## What the frontend must do

- Call the API at `/api/...` on its own address. No API address in the code.
- Work on a phone: a viewport tag, no fixed widths, controls a thumb can hit.
- Show something for loading, for an empty list and for a failed request.
- Label every form field, and let the whole thing be used from the keyboard.

## Tests

Each task leaves tests for what it added:

- The API: one test per route for the normal case, plus the refusals the spec
  names (missing field, bad id). Run them against a real PostgreSQL, since
  constraints and SQL are most of what can break.
- The frontend: the build passes and the type check is clean. Add a component
  test only where there is logic, such as a price total.

A throwaway database for tests and local runs:

```sh
docker run -d --rm --name app-test-db -e POSTGRES_PASSWORD=test -e POSTGRES_DB=app \
  -p 127.0.0.1:55432:5432 postgres:17-alpine
export DATABASE_URL=postgresql://postgres:test@127.0.0.1:55432/app
```

Stop it with `docker stop app-test-db` when the run ends.

## The check before deploying

Do this once the last task is done. It finds in a minute what a deploy would
take ten to show.

```sh
docker network create app-check
docker run -d --name shop-db --network app-check -e POSTGRES_USER=app \
  -e POSTGRES_PASSWORD=check -e POSTGRES_DB=app postgres:17-alpine
docker build -t shop-api -f api/Dockerfile . && docker build -t shop-web -f web/Dockerfile .
docker run -d --name shop-api --network app-check -e PORT=8080 \
  -e DATABASE_URL=postgresql://app:check@shop-db:5432/app shop-api
docker run -d --name shop-web --network app-check -e PORT=8080 \
  -e API_UPSTREAM=shop-api:8080 -p 127.0.0.1:18080:8080 shop-web

curl -fsS localhost:18080/              >/dev/null && echo "frontend serves"
curl -fsS localhost:18080/a/deep/link   >/dev/null && echo "deep links load"
curl -fsS localhost:18080/api/healthz               && echo " api reaches the database"
```

Use the service names from `infra.yaml` as the container names, so the addresses
are the ones the platform will use. Then go through "How we will know it works"
in the spec against `localhost:18080`, one requirement at a time.

Clean up before deploying:

```sh
docker stop shop-web shop-api shop-db && docker rm shop-web shop-api shop-db
docker network rm app-check
```

These are containers this check started. Stopping them is not the deleting the
rules forbid.

## Commits

One commit per task, the task key first: `SHOP-7 Add the order form`. Do not
commit `.env`, a database dump or anything with a secret in it. Push only when
the person asked for it.
