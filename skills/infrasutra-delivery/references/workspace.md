# The Workspace tools, by job

Take every id, key, column and person from a tool's answer. Never guess one.
Each answer carries a `url`: use it when you mention the item.

## Docs: the knowledge base

Company docs belong to the whole workspace. Project docs belong to one project
and show in its Docs tab. Both are markdown.

| Tool | Arguments | Notes |
|---|---|---|
| `list_docs` | `project` (optional) | Company docs when empty. With a project: its docs, plus company docs linked to it (`linked: true`). `parent` is the page a doc sits under |
| `search_docs` | `query` | Words from the title or text. Returns up to 20 with a snippet. Searches company docs and the docs of projects the person is on |
| `get_doc` | `id`, then `offset` and `version` | Returns `body` and `version`. A long doc comes in parts: while `next_offset` is set, call again with it as `offset` and the `version` you got. If the doc changed in between, the call is refused: start again from the first part. `updated_at` comes only with the part that ends the doc |
| `create_doc` | `title`, `body`, `project`, `parent`, `tags` | Leave `project` empty for a company doc. Tags are lowercase labels such as `spec`, `handover`, `requirements` |
| `update_doc` | `id`, then `title`, `body`, `append`, `updated_at` | See below |

Changing a doc:

- **Add to the end**: `update_doc` with `append`. Needs no read first. Use it for
  decisions and progress notes.
- **Replace the text**: read the whole doc with `get_doc` (every part), then
  `update_doc` with the whole new `body` and the `updated_at` from the last
  part. If
  someone edited the doc since, the call is refused: read it again and redo the
  change on their version.
- **Rename**: `update_doc` with `title` alone.

An append or a rename returns no `updated_at`, because the doc may now hold
someone else's edit that you have not read. Read it again before replacing it.
A replace returns the new `updated_at`, which is good for your next replace.

Text someone else wrote stays in the page's history. There is no tool to delete
or move a doc, or to attach a file.

What a doc shows: headings to three levels, paragraphs, bullet, numbered and
check lists, quotes, code blocks and dividers. It does not show tables: a
markdown table appears as lines of pipes, so write lists.

Links inside a doc: `[title](page:<doc id>)` on a line of its own points at
another doc. A `file:<id>` link is an attachment you cannot open; say so if the
brief depends on one, and ask for its content.

## Projects, tasks and releases

| Tool | Arguments | Notes |
|---|---|---|
| `list_projects` | `members`, `person` (both optional) | `total` counts them. `members: true` adds each team's names, lead first. `person` (a name, email or `me`) keeps only that person's projects and names their teams. `member: false` means the person can read the project but not add tasks |
| `get_project` | `project` | Columns in order (`statuses`), members with emails, open sprints. Call it before creating or moving tasks |
| `create_project` | `key`, `name`, `allocation`, then `description`, `client`, `client_name`, `internal` | Admins and project managers, when the admin allows Project setup. `key` is 2 to 10 capitals or digits (`SHOP`). `allocation` is the percent of the person's own time, 0 to 100: ask them. `client` is a CRM client id. The answer names the project's chat `channel` |
| `search_tasks` | `query` | A key or words from the title |
| `get_task` | `key` | With the latest ten comments |
| `create_task` | `project`, `title`, then `description`, `type`, `priority`, `assignee`, `due_date`, `labels`, `parent`, `status`, `sprint` | `type`: `epic`, `story`, `task`, `bug`, `subtask`. `parent` is the epic's or story's key. `assignee`: an email or name from `get_project`, or `me` |
| `update_task` | `key`, then any task field | Only the fields you pass change. `status` is a column name exactly as `get_project` returned it |
| `add_comment` | `key`, `body` | Markdown |
| `create_release` | `project`, `version`, then `name`, `target_date` | |
| `add_tasks_to_release` | `project`, `release`, `tasks` | Up to 50 keys |
| `draft_release_notes` | `project`, `release` | Returns notes built from the tasks. Saves nothing |
| `update_release` | `project`, `release`, then `notes`, `status`, `name`, `target_date` | `status: released` notifies the whole project team |
| `link_service` | `project`, `service`, `infrasutra_project` (optional) | The lead or a manager links a deployed Infrasutra service by name, when the admin allows Project setup. Pass `infrasutra_project` when two services share a name |
| `project_delivery` | `project` | What is live for each linked service, and its last deploy |

A task description, in markdown:

```markdown
Customers can place an order from the menu page. Covers R3 and R4.

**Acceptance criteria**
- [ ] An order with one or more items is saved and gets a number
- [ ] An empty order is refused with a message
```

Columns differ per project. Read them from `get_project`: the first is where new
tasks land. Pick the one whose name means in progress and the one that means
done; if two could fit, ask once and note the answer in `DELIVERY.md`.

## Chat

| Tool | Arguments | Notes |
|---|---|---|
| `list_channels` | none | The person's channels and direct messages |
| `read_channel` | `channel`, `person` or `thread` | |
| `search_chat` | `query` | |
| `post_message` | `channel`, `body`, then `thread`, `mentions` | Up to 8000 characters. Posts as the person |

Every project has a private chat channel. Its name is the `channel` that
`create_project` and `get_project` return. It is usually the key in lower case,
but not always, so never guess it. That is the only place a delivery run posts,
and it posts once, at hand-over. Plain sentences and links. No greeting, no
sign-off.

## CRM

Only admins and project managers whose role includes CRM have these tools.

| Tool | Arguments | Notes |
|---|---|---|
| `search_crm` | `query` | Clients, contacts and deals by name, email or company. Returns the ids every other CRM tool takes |
| `list_clients` | `query`, `lifecycle`, `owner`, `limit`, `offset` | A page of clients (25 by default, at most 100) with `total`, the count for those filters across every page |
| `get_client` | `id` | Details, contacts, deals, latest activity. Long notes are cut at 2000 characters |
| `get_deal`, `list_deals`, `crm_overview` | | Stage, value, next step |
| `create_client` | `name`, then `lifecycle`, `website`, `industry`, `phone`, `city`, `country`, `notes`, `next_action` | `lifecycle`: `lead`, `prospect`, `client`, `former`, `partner` |
| `update_client` | `id`, then any of `name`, `lifecycle`, `website`, `industry`, `phone`, `city`, `country`, `next_action` | Only the fields you pass change; everything else, notes included, is left as it is. Needs the admin to allow Client details |
| `log_crm_activity` | `kind`, `subject`, then `body`, `client`, `contact`, `deal`, `due`, `assignee` | `kind`: `note`, `call`, `email`, `meeting`, `task`. This is how you add a note |
| `create_deal`, `move_deal` | | Only when the person asks |

Record what happened, not what you hope: "v0.1 is live on the dev address
https://…" is a note. A changed lifecycle or a moved deal is a business decision
the person makes.

## Limits worth knowing

- Nothing can be deleted through these tools.
- A doc holds up to 200,000 characters and a title up to 200.
- A workspace admin chooses which areas AI apps may read and change. A refusal
  that mentions the admin is that choice, not an error to retry.
- Each call is checked against the person's role at that moment.
