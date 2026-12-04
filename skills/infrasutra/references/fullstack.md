# A full-stack app: database, API and frontend

One `infra.yaml` describes all three, and the first `infra up` creates them
together, in dependency order. If any one fails to provision, none is left behind.

## Pick the shape first

| Shape | Services | Use when |
|---|---|---|
| Three services | `<app>-db`, `<app>-api`, `<app>-web` | The default. The frontend is its own nginx container and forwards `/api/` to the API over the private network |
| Two services | `<app>-db`, `<app>-app` | The organization is short of service slots, or the app is small: the API serves the built frontend from the same container |

A trial or free organization gets three services in total, across every project.
`infra status -o json` shows what already exists. When a deploy is refused with
`API error (402)`, read the message: it names the limit. Switch to two services or
tell the user which plan lifts it. Do not delete someone's service to make room.

Prefix every service with the app's name. Public addresses are built from the
service name and are unique per organization and stage, across projects, so a
second project with a service called `web` or `api` is refused.

## The file

```yaml
version: "1"
project: notes
stage: dev
services:
  - name: notes-db
    type: worker
    image: postgres
    tag: 17-alpine
    ports:
      - port: 5432
    env:
      - key: POSTGRES_USER
        value: app
      - key: POSTGRES_PASSWORD
        generator: password
        length: 32
      - key: POSTGRES_DB
        value: app
      - key: PGDATA
        value: /var/lib/postgresql/data/pgdata
    volumes:
      - name: notes-db-data
        path: /var/lib/postgresql/data
        size: 1024
    health_check:
      type: exec
      command: ["pg_isready", "-U", "app"]
      initial_delay: 10
      interval: 10
      timeout: 5
      retries: 5
    cpu: 100
    memory: 256

  - name: notes-api
    type: worker
    build:
      context: .
      dockerfile: api/Dockerfile
    ports:
      - port: 8080
    env:
      - key: DATABASE_URL
        ref: notes-db
      - key: SESSION_SECRET
        generator: secret
    health_check:
      type: http
      path: /healthz
      port: 8080
      initial_delay: 5
    cpu: 100
    memory: 256

  - name: notes-web
    type: web
    build:
      context: .
      dockerfile: web/Dockerfile
    ports:
      - port: 8080
    exposure:
      public: true
    env:
      - key: API_UPSTREAM
        ref: notes-api
    health_check:
      type: http
      path: /
      port: 8080
    cpu: 100
    memory: 128
```

Check it before deploying: `infra validate` prints the deployment order, and it
must read database, API, frontend.

What each part does:

- **`type: worker` with no `exposure`** keeps a service private. The database and
  the API are reachable only from the project's own services, by service name:
  `notes-db:5432`, `notes-api:8080`. Never give a database `exposure`.
- **`generator: password`** makes the platform create the value and keep it as a
  secret. Nobody types it, and it never appears in the repository. Other
  generators: `secret`, `hex`, `uuid`.
- **`ref: notes-db` on a key containing `DATABASE_URL`** resolves to a full
  connection string, with the generated password URL-encoded:
  `postgresql://app:<password>@notes-db:5432/app`. It works the same for `mysql`
  and `mariadb` images. For `mongo` and `redis` it gives the address without
  credentials, so build the URL yourself:
  `value: "redis://:${notes-cache.REDIS_PASSWORD|url}@notes-cache:6379"`.
- **`ref: notes-api` on any other key** resolves to `notes-api:8080`.
  `from: notes-db.POSTGRES_PASSWORD` copies one value.
- **A reference also sets the order**: the service that is referred to starts first.
- **`volumes`** is the database's data. Size is in MB, a multiple of 32. `PGDATA`
  points at a subfolder because the volume's root holds a `lost+found`.
- **`ports`** is required on every service another one calls, and on every `web`.
- **`${PUBLIC_URL}`** in a `value` is the service's own public address, for
  callback URLs and allowed origins.

Memory is in MB and CPU in millicores. A trial organization has 1 vCPU and
1024 MB to share across all running services, so keep the three small.

## The frontend container

The frontend calls the API on its own address, `/api/...`, and nginx forwards it.
The browser sees one origin, so there is no CORS to configure and no API address
baked into the bundle.

`web/default.conf.template`:

```nginx
server {
    listen ${PORT};
    root /usr/share/nginx/html;

    location /api/ {
        proxy_pass http://${API_UPSTREAM}/;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

`web/Dockerfile`:

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY web/package*.json ./
RUN npm ci
COPY web/ .
RUN npm run build

FROM nginxinc/nginx-unprivileged:1.27-alpine
COPY web/default.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist /usr/share/nginx/html
ENV PORT=8080
EXPOSE 8080
```

The image fills `${PORT}` and `${API_UPSTREAM}` in when the container starts and
leaves nginx's own `$uri` and `$host` alone. The trailing slash on `proxy_pass`
drops the `/api` prefix, so the API sees `/notes`, not `/api/notes`. `try_files`
sends every unknown path to `index.html`, which a single-page app needs for a
reload on a deep link.

The API needs no public address in this shape. Give it `type: web` and
`exposure: {public: true}` only when something outside the project calls it, such
as a mobile app or a webhook.

## The API container

Three things the platform needs from it:

- Listen on `$PORT`, on `0.0.0.0`.
- Read the database from `DATABASE_URL`. Nothing else about the database belongs
  in the image or the repository.
- Answer `/healthz` only after a real query (`SELECT 1`). A health check that
  does not touch the database reports a broken deploy as healthy.

Schema changes belong to the API: run them as its `pre_deploy`
(`pre_deploy: ["npm", "run", "migrate"]`) or at start. They must be safe to run
twice.

## Two services instead of three

Build the frontend in the API's Dockerfile and let the API serve it:

```dockerfile
FROM node:22-alpine AS web
WORKDIR /web
COPY web/package*.json ./
RUN npm ci
COPY web/ .
RUN npm run build

FROM node:22-alpine
WORKDIR /app
COPY api/package*.json ./
RUN npm ci --omit=dev
COPY api/ .
COPY --from=web /web/dist ./public
USER node
EXPOSE 8080
CMD ["node", "server.js"]
```

The service is `type: web` with `exposure: {public: true}` and the same
`DATABASE_URL` reference. Serve the files from `./public`, answer the API under
`/api`, and send every other path to `index.html`.

## Deploying it

```sh
infra whoami
infra projects create notes
infra validate
infra up --build local
```

`infra projects create` picks the region when the account has one, and lists
them when it has several. With no terminal attached `infra up` does not ask
which project to use, so name it in `infra.yaml` (`project:`), or pass
`--project`.

A `build:` block is built on this machine, so it needs Docker, and local is
always the way to build when Docker works. If the registry refuses the push,
stop and tell the person what it answered; do not switch to a platform build
without their yes. Without Docker at all, deploy each folder as one service
with `infra up --build platform` and no `infra.yaml`; the platform builds it
and names it after the folder. Create the
database from an `infra.yaml` that holds only the database, then copy its
connection string across as described under "Changing it later".

## Proving it works

A finished deploy is not a working app. Check all three layers:

```sh
url=$(infra open notes-web --url-only --project notes --stage dev)
curl -fsS "$url/"                >/dev/null && echo "frontend serves"
curl -fsS "$url/some/deep/link"  >/dev/null && echo "deep links load"
curl -fsS "$url/api/healthz"                 && echo " api reaches the database"
```

`infra open <service> --url-only` prints a public service's address (`infra up`
prints it too; `infra up -o json` and `infra status -o json` leave it out).
`infra status -o json` gives each service's `status`, and a `problem` and `hint`
when it is failing. Then write one record through the API and read it back.

Every unknown name under the platform's domain answers `ok` on `/healthz`, so
`curl <api name>.<domain>/healthz` returning 200 does not mean the API is
public. Check a path only the API serves.

Commands that act on one service (`infra logs`, `infra env`, `infra services`)
take `--project notes --stage dev`. Pass both: they do not read `infra.yaml`.

If the frontend returns 502 for `/api/`, the API is not running: read
`infra logs notes-api`. If the API exits at start, it usually could not reach the
database: `infra services get notes-db` says whether the database is up.

## Changing it later

- **New code**: `infra up --build local` again. Existing services get the new
  image and keep everything else.
- **Environment, ports, volumes, resources**: an `infra.yaml` edit does not reach
  a service that already exists. Change variables with `infra env set --service
  notes-api KEY=value`, add `--secret` for secrets, then `infra services restart
  notes-api`: a variable takes effect at the next start.
- **A new service that needs the database**: `ref:` reaches only services created
  by the same `infra up`. For a service added later, copy the value without
  printing it:

  ```sh
  infra env set --service notes-jobs --secret \
    DATABASE_URL="$(infra env list --service notes-api --show-values -o json \
      | jq -r '.[] | select((.key // .name) == "DATABASE_URL") | .value')"
  infra services restart notes-jobs
  ```

- **The database itself**: never delete and recreate it. Its volume is the data.
