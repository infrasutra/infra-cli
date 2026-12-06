# Every `infra` command, and who runs it

Each command is one of three kinds:

- **read**: changes nothing. Run it whenever it helps. The few that print secret
  values are marked "read, with care": only when the user asks for a value.
- **change**: changes what is running or saved on the platform. Run it when the
  user asked for that outcome, after `infra whoami` shows the right account and
  org, and say afterwards what you changed.
- **user**: the user runs it in their own terminal. These sign in, change
  defaults that other terminals and agents rely on, or delete. Give the exact
  command and stop.

Every command takes these flags:

| Flag | What it does |
|------|--------------|
| `--context <name>` | the account for this one command; `INFRA_CONTEXT` does the same for a shell |
| `--project <name>`, `--stage <name>` | the project and stage for this one command; `INFRA_PROJECT` and `INFRA_STAGE` for a shell. For `infra up`, a `stage:` in infra.yaml wins over `--stage`, `--project` wins over `project:`, and with no stage anywhere it deploys to `dev` |
| `--org <name>` | a guard: the command stops if the login is working in another org |
| `-o json` | JSON from list, get, status, whoami, ctx, doctor and version commands. Commands that act, and `infra logs`, print text whatever you pass |

Without a terminal, a command that can't tell which service, project or context
you mean prints the choices and fails. Pass the name. Never fake a terminal.

## Who and where

| Command | Kind | Notes |
|---------|------|-------|
| `infra whoami` | read | the context, account and org this folder uses |
| `infra auth status` | read | whether this context is signed in |
| `infra ctx list` | read | every context, its account and its default project and stage |
| `infra ctx current -o json` | read | the context in use, and `source`: `--context`, `INFRA_CONTEXT`, a folder pin, or empty for the saved default |
| `infra orgs list` | read | the orgs this login can work in |
| `infra orgs get <org>` | read | one org |
| `infra doctor` | read | checks the API, the sign-in and Docker, and prints the fix for each problem |
| `infra version` | read | the CLI version |
| `infra update --check` | read | whether a newer CLI exists |

## Accounts and defaults

All of these change what later commands do, in every terminal and agent on the
machine. Choose per command with the flags above instead.

| Command | Kind | Notes |
|---------|------|-------|
| `infra auth login --context <name>` | user | adds an account; prints a code to approve in a browser |
| `infra auth logout` | user | signs this context out and clears its saved login |
| `infra auth account` | user | opens the account page in a browser |
| `infra ctx` | user | picks the default from a list; without a terminal it prints the list, like `infra ctx list` |
| `infra ctx <name>` | user | makes it the default; `infra ctx use <name>` is the same |
| `infra ctx -` | user | goes back to the previous default |
| `infra ctx pin <name>` | user | always use it in this folder and the ones inside it |
| `infra ctx unpin` | user | removes this folder's pin |
| `infra ctx create <name> --api-url <url>` | user | a context for another Infrasutra deployment |
| `infra ctx delete <name>` | user | deletes the context and signs it out |
| `infra projects use <project>` | user | the context's default project |
| `infra stages use <stage>` | user | the context's default stage |
| `infra orgs switch <org>` | user | changes the org for every terminal using this login |

## Deploying

| Command | Kind | Notes |
|---------|------|-------|
| `infra validate` | read | checks `infra.yaml` |
| `infra up --dry-run` | read | validates the spec and deploys nothing; not with `--build local` |
| `infra up --build local` | change | builds here, pushes, deploys; waits up to 10 minutes for the deploy. `--project-id <project>` picks the project. `--dockerfile <path>` only works with no infra.yaml, and the service takes the folder's name |
| `infra up infra.api.yaml` | change | deploys only the services in that spec; keep it next to infra.yaml so build contexts still resolve from the repo root |
| `infra up --watch=false` | change | returns once the deploy is accepted; poll `infra services get <name> -o json` for the result |
| `infra up --build platform` | change | only when SKILL.md says a local build is not possible |
| `infra deploy <file>` | change | an older way to deploy a spec; prefer `infra up` |
| `infra templates deploy <slug>` | change | deploys a marketplace template; `--project` and `--stage` don't apply to it |
| `infra open <name> --url-only` | read | prints the service's URL so you can check it answers; without `--url-only` it opens a browser |

## Inspecting

| Command | Kind | Notes |
|---------|------|-------|
| `infra status` | read | the services in the context's default project and stage (all of them when there is none), with the reason behind anything failing |
| `infra services list -o json` | read | what exists and its state |
| `infra services get <name> -o json` | read | `status`, and the platform's explanation in `status_reason`, `status_title`, `status_message`, `status_hint` (only in JSON) |
| `infra logs <name> --since 30m --tail 200` | read | add `--level error` or `--filter <text>`; `--follow` streams until stopped |
| `infra logs --service api,worker` | read | several services at once |
| `infra deployments list --service <name>` | read | VERSION, image and status, newest first |
| `infra deployments get <deployment-id> --service <name>` | read | one deployment; `--watch` follows the service's status for up to 10 minutes |
| `infra builds list --service <name>` | read | build history |
| `infra builds get <build-id>` | read | one build |
| `infra builds logs <build-id>` | read | its output, kept for 24 hours |
| `infra projects list` | read | projects in the active org |
| `infra projects get <project>` | read | one project |
| `infra stages list` | read | stages |
| `infra stages get <stage>` | read | one stage |
| `infra env list --service <name>` | read | values stored as secrets are masked; plain values print in full |
| `infra env list --service <name> --show-values` | read, with care | prints secrets: only when the user asks for a value, and never into the conversation |
| `infra templates list` | read | templates in the active org |
| `infra templates get <id-or-slug>` | read | one template |
| `infra templates search` | read | the marketplace; `--category <name>`, `--featured` |
| `infra ssh <name>` | user | an interactive shell in the container; needs a terminal, the developer role and a paid plan. Ask the user to run it and paste what you need |
| `infra` | user | the interactive dashboard; without a terminal it prints help |
| `infra tui` | user | the same dashboard, even without a terminal: never run it yourself |

## Operating a running service

| Command | Kind | Notes |
|---------|------|-------|
| `infra services restart <name>` | change | a full deploy of the current image with the current env vars; `pre_deploy` hooks run again. Needed after `infra env set` |
| `infra services scale <name> --replicas <n>` | change | more or fewer copies |
| `infra down <name>` | change | stops it and keeps its configuration, env and volumes. Always name the service: bare `infra down` stops every service in infra.yaml |
| `infra services start <name>` | change | starts a stopped service |
| `infra deployments rollback --service <name> --to-version <n>` | change | redeploys that version's image with the current env and settings, no build. `<n>` is a VERSION from `infra deployments list`, one of the last five successful. Without `--to-version` it takes the newest successful deployment before the current one, and running it twice returns to where you started |
| `infra env set --service <name> KEY=value` | change | add `--secret` for credentials; `--from-file <path>` reads several. Takes effect after `infra services restart` |
| `infra env import --service <name> --file <path>` | change | loads a dotenv file; add `--secret` for credentials. Takes effect after `infra services restart` |
| `infra env export --service <name>` | read, with care | prints every value, secrets included: only when the user asks. `-o <file>` here names a file, not a format. Never commit the result |
| `infra services create <name> --type web` | change | an empty service; `--type worker` or `--type cron` for the others |
| `infra projects create <name>` | change | `--region <key>` when the account has several regions |
| `infra stages create <name> --project <project>` | change | a new stage |

## Templates you publish

| Command | Kind | Notes |
|---------|------|-------|
| `infra templates create <name> --repo <url>` | change | a template from a GitHub repository |
| `infra templates update <id>` | change | its name, description, branch or config |
| `infra templates sync <id>` | change | pulls the repository again |
| `infra templates publish <id>` | change | lists it in the public marketplace: confirm with the user first |
| `infra templates unpublish <id>` | change | removes it from the marketplace |

## Agent setup

| Command | Kind | Notes |
|---------|------|-------|
| `infra skill list` | read | the agents found on this machine |
| `infra skill print` | read | this guidance, to paste elsewhere |
| `infra skill install` | change | writes the skill into the agents' config files |
| `infra connect` | read | prints how to connect an AI app that has no terminal, such as Claude on the web; `infra connect claude` opens its connector page |
| `infra connect workspace` | user | lets agents on this machine use Workspace |

## Deletes: always the user's

`infra services delete <name>`, `infra projects delete <project>`,
`infra stages delete <stage>`, `infra templates delete <id>`,
`infra clusters remove <id>` and `infra env unset --service <name> <KEY>`.

Each asks a person to type the resource's name in a real terminal. Do not get
around that with `--yes`, piped input, a fake terminal or a direct API call.
Say what would be destroyed, offer `infra down` when stopping is enough, and give
the user the exact command.
