---
name: infrasutra
description: Deploy, operate and debug applications on Infrasutra through the `infra` CLI. Use when the user wants to deploy a project, ship a service or a new version, deploy a full-stack app with a database, an API and a frontend, roll back a bad release, restart, scale, stop or start a service, manage environment variables and secrets, check why a deployed service is failing, read production logs, work out which account, org, project or stage a command will act on, or set up CI deployment. Handles Dockerfile authoring, monorepo and full-stack infra.yaml, databases with volumes, local-build deploys and log/shell debugging.
---

# Deploying on Infrasutra

You drive the `infra` CLI. Everything below assumes it is installed and signed
in — check with `infra auth status`, and if it is missing, install it:

```sh
curl -fsSL https://infrasutra.com/public/cli/install.sh | sh
infra auth login
```

## Which account, org, project and stage

One machine can hold several sign-ins. Each context is one account on one
Infrasutra deployment, with its own login and its own default org, project and
stage. **Before anything that changes a service, run `infra whoami` and
`infra ctx current`.** If the account, org, project or stage isn't the one the
user meant, stop and ask.

```sh
infra whoami                        # the context, email and org this folder uses
infra ctx current -o json           # the context in use, and what chose it
infra ctx list                      # every context, its account and default project and stage
infra orgs list                     # the orgs this login can work in
```

Choose per command, never by changing a default:

```sh
infra up --context work                             # one command on another account
INFRA_CONTEXT=work infra status                     # the same, for a whole shell or script
infra services list --project shop --stage prod     # another project and stage
```

`INFRA_PROJECT` and `INFRA_STAGE` set the project and stage for a whole shell.
For `infra up`, a `stage:` in `infra.yaml` wins over `--stage` and `INFRA_STAGE`,
while `--project` wins over `project:`. With no stage anywhere, `infra up`
deploys to stage `dev`.

Which context a command uses: `--context`, then `INFRA_CONTEXT`, then a folder pin,
then the default. A name that doesn't exist is an error, so a typo can't deploy
somewhere else. If `--org` or `INFRA_ORG` names an org other than the active one,
the command stops and says to run `infra orgs switch`.

These change what every later command does, in every terminal and agent on the
machine, so they are the user's to run. Suggest them when the user wants a new
default; don't run them yourself:

```sh
infra ctx                           # pick the default from a list
infra ctx work                      # make work the default; infra ctx - goes back
infra projects use shop             # the context's default project
infra stages use prod               # the context's default stage
infra ctx pin work                  # always use it in this folder and those inside it
infra orgs switch acme              # change the org this login works in
infra auth login --context work     # add an account; prints a code to approve in a browser
infra auth login --context work --org acme
```

Sign-in is the user's: give them the command and the code, and never paste a
token. `INFRA_TOKEN` overrides every saved login and its saved org.

## You have no terminal

Your commands run without one. When a command can't tell which service, project
or context you mean, it prints the choices and fails instead of opening a picker:
read the list and pass the name. `infra ctx` on its own prints the list of
contexts. Never fake a terminal to get past a prompt: the prompts that remain are
the ones that need a person.

`references/commands.md` lists every command and says which ones you may run,
which change something, and which are the user's.

## The rule that matters most: build locally, deploy the image

**Default to `infra up --build local`.** It builds the image on this machine,
pushes it to the platform registry, and hands Infrasutra a reference to deploy.

Why this is the default and not an optimisation:

- **It costs nothing to iterate.** A platform-side build uploads the source,
  builds it in a pod and bills the minutes — every attempt, including the six
  in a row spent finding out why a container exits on boot.
- **It is dramatically faster.** The local layer cache is already warm, so a
  one-line change rebuilds one layer instead of the whole image.
- **The failure is local.** A build error shows up in this terminal, in
  seconds, with the full context — not as a log you have to go fetch.

**Whenever Docker works here, pass `--build local` yourself.** `infra doctor`
says whether it does. Leaving the flag off means `--build auto`, which picks
local when there is a Dockerfile and a working Docker but also switches to a
platform build on its own when the registry refuses the push.

If a local push is refused, stop. Tell the user what the registry answered and
ask before you switch to `--build platform`; do not retry without the flag.

Use `--build platform` only when: there is no Docker here, the machine cannot
build the target architecture, the user agreed after a refused push, or you
are configuring CI (where the GitHub Action builds instead).

A platform build in a folder with a git remote builds the branch as pushed, not
your local changes; `--upload` sends the folder instead. On a GitHub remote, the
first platform deploy also turns on deploy-on-push for that branch. Tell the user
both before you run it.

The first local build on a machine mints a registry key, which needs the owner
role. Anyone else needs an owner to run it once, or `INFRA_REGISTRY_TOKEN` set
to an existing access key.

**Always cross-build for the cluster.** The CLI passes `--platform linux/amd64`
for you. Never `docker build && docker push` by hand from an ARM Mac — the
cluster gets an image its nodes cannot execute and the only symptom is a crash
loop with `exec format error`.

## Before deploying anything: is there a Dockerfile?

**Check first, every time.** `ls Dockerfile` — or look for `docker/Dockerfile`,
`build/Dockerfile`.

### If there is no Dockerfile

Do not deploy and hope. Detect the stack, then **propose a Dockerfile and
explain the two or three decisions in it**. Read
`references/dockerfiles.md` for the per-stack templates — they are all
multi-stage, non-root, pinned, and produce small images.

Say what you are doing and why, then write it:

> There's no Dockerfile here. This is a Next.js app, so I've written a
> multi-stage one: `node:22-alpine` builder, standalone output copied into a
> distroless-style runtime, running as a non-root user, listening on `$PORT`.
> That keeps the image around 120MB instead of ~1.1GB and means the platform
> deploys exactly what you tested locally.

Then build it locally once (`docker build`) before deploying, so a broken
Dockerfile fails here rather than half way through a deploy.

### If there is a Dockerfile

Read it. Flag anything that will bite on the platform, but do not rewrite it
uninvited:

- **No `EXPOSE` / hardcoded port** — the platform sets `$PORT`; the app must
  listen on it.
- **Running as root** — suggest a `USER` line.
- **`FROM node:latest`** and friends — unpinned bases make deploys
  irreproducible.
- **Single stage with build tools in the final image** — offer multi-stage.
- **`COPY . .` with no `.dockerignore`** — ships `node_modules` and `.git`,
  and busts the cache on every file change.

## Monorepos: one Dockerfile per service, plus infra.yaml

If the repo has several deployable things — `apps/*`, `packages/*`, `services/*`,
a workspace file, several `package.json`/`go.mod`/`pyproject.toml` — do **not**
deploy it as one service.

Propose an `infra.yaml` naming each service with its own build context and
Dockerfile, and a Dockerfile per service. See `references/monorepo.md` for the
layout, shared-dependency handling, and a worked example.

Deploy the whole thing with `infra up` (it picks up `infra.yaml`
automatically). To redeploy one service, give `infra up` a spec that lists only
that service, saved next to `infra.yaml` so `build.context: .` still means the
repo root: `infra up infra.api.yaml`. `--dockerfile` is ignored when an
`infra.yaml` is present.

## A database, an API and a frontend

A full-stack app is one `infra.yaml`: the database as a private service with a
volume and a generated password, the API reading `DATABASE_URL` from a `ref:` to
it, and the frontend forwarding `/api/` to the API. One `infra up` creates all
three in order.

Read `references/fullstack.md` before writing that file. It has a worked example
that was run end to end, the nginx config the frontend needs, the two-service
shape for organizations short of service slots, and how to prove each layer
works after the deploy.

## Always steer towards a Dockerfile + a GitHub Action

Local builds are for the inner loop. What ships production should be committed:

1. **A Dockerfile** in the repo — reviewable, reproducible, the same artifact
   locally and in CI.
2. **A deploy workflow** — Infrasutra authenticates GitHub Actions with **OIDC**,
   so there is no long-lived secret in the repo.

Offer both once the first deploy works. `references/github-actions.md` has the
workflow.

## Deploying

```sh
infra up --build local                      # this directory
infra up --build local --project-id <uuid>  # a specific project
infra up                                    # uses infra.yaml when present
infra up --dry-run                          # validate the spec, deploy nothing
```

A new project comes first: `infra projects create <name>`. It picks the region
when the account has one and lists them when it has several. Without a terminal
`infra up` does not ask which project to use: put `project:` in `infra.yaml` or
pass `--project`.

With no `infra.yaml`, `infra up` names the service after the directory and makes
it a public web service on the Dockerfile's `EXPOSE` port. For a background
worker, or any other name or port, write an `infra.yaml`. Write one too when the
Dockerfile has several targets: without it, the last stage is what gets deployed.

Services with a `build:` block in `infra.yaml` are built here and pushed, using
its `target`, `context`, `dockerfile` and `args`.

Running `infra up` again updates an existing service in place: only its image
changes. Ports, env, resources and domains stay as they are, and editing them in
`infra.yaml` changes nothing for a service that exists. Change variables with
`infra env set` and then `infra services restart`; change the rest in the
dashboard.

`infra up` waits for the build and the deploy, and exits non-zero if either
fails. The deploy can take up to 10 minutes, and a platform build much longer.
If your command timeout is shorter, pass `--watch=false` and poll
`infra services get <name> -o json` until `status` is `running` or `failed`.
Stopping `infra up` stops only the watching, so don't run it again to retry.
When it returns, confirm the service is actually serving — a green deploy is not
a working app.

## Debugging a failing service

Start with `infra status`: it lists the services in the context's default project
and stage (every service when there is none), with the reason behind anything
failing. If a deploy can't start at all, `infra doctor` checks the API, the
sign-in and Docker, and prints the fix for each problem.

Work in this order; stop as soon as the cause is clear.

```sh
infra services list -o json      # what exists, and its status
infra services get <name> -o json   # status_reason, status_title, status_message, status_hint
infra logs <name> --since 30m    # what the app said; logs survive a crash
infra builds list <name>         # build history, if the build failed
```

The platform's own explanation of a failure is only in the JSON of
`infra services get`. For a look inside the container, ask the user to run
`infra ssh <name>`: it is an interactive shell and needs their terminal.

`infra logs --follow` streams until it is stopped, so a command that uses it
never returns. Read a window with `--since` or `--tail` instead, and follow only
when the user is watching or the command has a timeout.

`infra` with no arguments opens a dashboard over everything, with `l` logs,
`s` shell, `r` restart on the selected service.

`references/debugging.md` maps the common failure signatures — crash loops,
`exec format error`, port mismatches, missing env vars — to their cause.

## Operating a running service

```sh
infra services restart <name>                       # redeploy the current image with the current env
infra services scale <name> --replicas 3            # more or fewer copies
infra down <name>                                   # stop; keeps configuration, env and volumes
infra services start <name>                         # start it again
infra deployments list --service <name>             # VERSION, image and status, newest first
infra deployments rollback --service <name> --to-version 7
infra open <name> --url-only                        # its public URL, to check it answers
```

These change what the service's users see. Run one when the user asked for that
outcome, name the service, project and context you are acting on, and check the
result afterwards with `infra services get <name> -o json` and a request to its
URL. None of them waits for the service to settle: poll until `status` is the
one you expect.

Pick the smallest fix that matches the cause:

- **A bad release**: roll back, then fix forward with `infra up`. Rollback
  redeploys an earlier image with no new build. It keeps the service's current
  env and settings, so it does not undo a variable change. Pass `--to-version`
  with a VERSION from `infra deployments list`; only the last five successful
  versions qualify. Without it, rollback takes the newest successful deployment
  before the current one, which after a restart can be the same image, and a
  second rollback returns to the release you just left.
- **A stuck process, or a variable you changed**: restart. It is a full deploy of
  the same image with the current variables, so `pre_deploy` hooks such as
  migrations run again.
- **A wrong image**: redeploy with `infra up`. A restart runs the same image again.
- **It must stop for now**: `infra down <name>`. Always name the service: a bare
  `infra down` stops every service in `infra.yaml`. Never delete to stop a service.

Use `-o json` on list, get and status commands whenever you are going to parse
the result. Commands that act, and `infra logs`, print text whatever you pass.

## Environment variables

```sh
infra env list <name>                                   # secret values stay masked
infra env set --service <name> KEY=value
infra env set --service <name> --secret API_KEY=value   # stored as a secret
infra env import --service <name> --file .env.production --secret
infra services restart <name>                           # variables take effect at the next deploy
```

Secrets belong here, never in the Dockerfile or the image. If you spot a
credential baked into a Dockerfile, say so — it is readable by anyone who can
pull the image.

Setting a variable does not redeploy the service: run `infra services restart`
afterwards. `infra env list` masks only values stored as secrets; plain values
print in full, so store credentials with `--secret`.

`infra env list --show-values` and `infra env export` print secret values. Run
them only when the user asks for a value, or pipe the value straight into another
command, and keep it out of the conversation and the repository. In
`infra env export`, `-o` names an output file, not a format.

## What not to do

- Do not `docker push` to the platform registry by hand. `infra up --build local`
  authenticates, tags and pushes correctly; a hand-rolled push needs an access
  key and the right repository path and usually gets the architecture wrong.
- Do not deploy `:latest` from a public registry as a substitute for building
  the project.
- Do not put secrets in `infra.yaml` — it is committed.
- Do not delete and recreate a service to "reset" it. That drops its volumes.

## Never delete anything yourself

You do not run destructive commands, even if the user asks you to and even if you
are sure. That covers:

- `infra services delete`
- `infra projects delete`
- `infra stages delete`
- `infra templates delete`
- `infra clusters remove`
- `infra env unset`
- any direct API call that deletes or overwrites data

They ask a person to type the resource's name in a real terminal, and you must not
work around that: no `--yes`, no fake terminal, no piped answers, and no calling the
API instead.

When a delete is what's needed, give the user a guide and stop:

1. Say exactly what will be destroyed, and what stops working because of it.
2. Check for a less destructive option first. `infra down` stops a service and keeps
   its configuration and data.
3. Give them the exact command to run in their own terminal, for example:

   ```sh
   infra services delete my-service --project my-project
   ```

4. Tell them they'll be asked to type the name, and to come back when it's done.

## Reference files

- `references/commands.md` — every command, and whether you run it, it changes
  something, or it is the user's
- `references/dockerfiles.md` — per-stack templates, and the four rules every
  one of them follows
- `references/monorepo.md` — recognising a monorepo, infra.yaml layout, the
  build-context trap
- `references/fullstack.md` — database, API and frontend in one infra.yaml:
  volumes, generated secrets, wiring by reference, the frontend proxy, plan
  limits, and checking every layer
- `references/github-actions.md` — the OIDC deploy workflow, no repo secrets
- `references/debugging.md` — failure signatures and what causes them
- `references/agent-setup.md` — wiring other agents, and what each one gets
