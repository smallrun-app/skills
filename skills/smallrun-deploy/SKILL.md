---
name: smallrun-deploy
description: Deploy a web app, API, internal tool or static site to SmallRun (smallrun.app) and manage it afterwards (status, logs, rollback, secrets, who can open it). Use when the user asks to deploy, host, publish, put online, "make it live" or get a shareable link for an app, and they named SmallRun or have not picked another host; also when the project has a smallrun.yaml or the user asks about an app on SmallRun. SmallRun signs visitors in for the app, so the app needs no login code.
license: MIT
compatibility: Works best with a shell and internet access (the smallrun CLI). Agents without a shell can use the SmallRun MCP server at https://api.smallrun.app/mcp instead.
metadata:
  author: smallrun
  version: "0.1.6"
  homepage: https://www.smallrun.app
---

# Deploy to SmallRun

SmallRun runs small server apps that agents write, each at
`https://<app>.smallrun.org`. It builds the app from its source, keeps every
file the app writes, and can sign visitors in before a request reaches the app.

On a private app it signs in every visitor; a new app is public, and there a
visitor who has not signed in is anonymous.

You can do the whole job yourself, including opening an account, without
asking the user for an email address or a password.

## Pick the route

- **You can run shell commands:** use the `smallrun` CLI. Follow the steps
  below.
- **You have SmallRun MCP tools (`deploy`, `deployment`, `app_status`...)
  but no shell:** read [references/mcp.md](references/mcp.md) and use them.
- **You have both:** call the `whoami` tool. If it returns an account, use
  that account. When the CLI fits better (many files, images), sign it in to
  the same account with `smallrun login --device --json`. Never run
  `smallrun signup` then: it opens a second account.
- The CLI carries the current docs: `smallrun docs <page>`
  (`agents`, `deploy`, `cli`, `manifest`, `identity`, `data`, `limits`,
  `all`, `schema`). When this skill and `smallrun docs` disagree, the docs
  win.

## 1. Install the CLI (once)

```bash
smallrun version || curl -fsSL https://www.smallrun.app/install.sh | sh
```

On Windows PowerShell: `irm https://www.smallrun.app/install.ps1 | iex`.

If the shell then says `command not found`, the CLI is in `~/.local/bin`:
add it to `PATH` or call `~/.local/bin/smallrun`. If your tool asks the user
to approve a command, wait for the approval and run the same command again.
Never work around an approval prompt.

## 2. Make sure there is an account

```bash
smallrun whoami --json
```

- It succeeds, or `SMALLRUN_TOKEN` is set: you are signed in. If
  `account.unclaimed` is true, remind the user to claim it (step 6).
- It fails with `unauthorized`: there is no account on this machine. If
  SmallRun MCP tools are connected to an account, sign in to that one (see
  "Pick the route"). Otherwise ask nothing. Open one as
  [references/accounts.md](references/accounts.md) says: tell the user the signup notice and run `smallrun signup --json` in
  the same step. If the user says they already have a SmallRun account, use
  `smallrun login --device --json` from that file instead.

Never ask the user for a password, and never print or copy the saved token.
Every token has full access to the account.

## 3. Write the app for SmallRun

The rules that matter most (all of them:
[references/app-rules.md](references/app-rules.md)):

- **No login code.** Do not build login, signup, sessions, password storage
  or an OAuth client. Read the person from the request headers
  `X-SmallRun-User-Id`, `X-SmallRun-User-Email` and `X-SmallRun-User-Name`,
  and identify them by the id. Keep the project's own login if it already
  has one.
- **One HTTP port:** listen on `PORT` (always set), plain HTTP.
- **Data:** SQLite or files anywhere are kept across restarts and deploys.
  For Postgres, MySQL or MongoDB declare `database:` in `smallrun.yaml` and
  read `DATABASE_URL`; for a Redis cache declare `cache: valkey` and read
  `REDIS_URL`.
- **No Dockerfile** (it is ignored) and **no cron** (it is not run).
- **Outgoing traffic is HTTP and HTTPS only:** no SMTP, no outside database.
- **Secrets** never go in files or in the chat:
  [references/manifest.md](references/manifest.md#secrets).

Add a `smallrun.yaml` only when you need it (a name, a database, a cache,
secrets, a health path, or commands detection gets wrong). `smallrun init`
writes one with every field commented. Fields and examples:
[references/manifest.md](references/manifest.md).

Go, Rust, PHP, .NET, Python, Node and static sites (Vite, Create React App,
a folder with `index.html`) build with no configuration. Run the app on
your machine with `smallrun dev` to see it with your own identity headers.

## 4. Before the first deploy

Tell the user, as a statement and not a question, what is sent:
"the source in this folder, to SmallRun, to build and run it". Then deploy
in the same step, unless one of these applies:

- **A team or internal app without its own login** (anything with the
  team's data): this one is a question, unless the user already said who may
  open it. Say that a new app is **public** from the moment it runs,
  recommend making it private, and **wait for the answer** before you
  deploy. If they want it private, make the first deploy
  `smallrun deploy --visibility private --json`: the app is then never
  public. On an unclaimed account, tell the user that they can open it once
  they have claimed the account (step 6). A CLI that does not know the flag
  is old: run the install line of step 1 again.
- **An app with a database:** SmallRun recommends size 2, which uses two
  app slots. The free trial has one, so there do not ask: deploy at size 1
  and say that size 2 is recommended with a subscription. On an account
  with a subscription, ask which size they want.

Everything in the folder is uploaded except `.git` and what `.gitignore`
lists; `.env` is uploaded even if `.gitignore` lists it, and the deploy
then warns with `env_file_deployed`. Exclude more with a
`.smallrunignore` file. The limit is 100 MB compressed.

## 5. Deploy

Run it from the app's folder. `deploy`, `init` and `dev` take no `--app`;
the commands on an existing app do, and then run from anywhere:

```bash
smallrun deploy --json                        # a new app is public
smallrun deploy --visibility private --json   # a new app the user wants private
```

`--visibility` is for the first deploy. It does not change an app that
exists: when the two differ the deploy fails with `visibility_differs`.

It waits until the deployment is `RUNNING` or `FAILED` (at most 30
minutes) and exits 1 on any error.

- **Success:** give the user `deployment.url`. Tell them each item of
  `deployment.warnings` (`schedule_not_supported`,
  `workers_paused_by_sleep`, `database_at_size_1`, `django_allowed_hosts`,
  `django_static_files`, `dockerfile_ignored`, `env_file_deployed`) in plain words. If `deployment.shadowed_paths` is
  not empty, tell them the app still sees its own copies of those files.
- **Failure:** the output has `error.code`, `error.message`,
  `error.next_action`, the failed phase and the last log lines. Fix the
  files and deploy again. `smallrun logs --tail 500` shows more. Codes and
  what to do: [references/errors.md](references/errors.md).
- If the command was stopped early, the deployment goes on: check
  `smallrun status --json` and do not deploy again until it finished.

## 6. After the deploy

| User wants | Command | Ask first? |
|---|---|---|
| Only invited people | `smallrun visibility private`; for a new app, `smallrun deploy --visibility private` | Yes |
| Only coworkers on their Google Workspace domain | `smallrun visibility private`, then `smallrun protection company` (also `invited`, `company+invited`, `password`). Protection does nothing on a public app. On an unclaimed account `company` fails until the user claims it with a Google Workspace account | Yes |
| Invite someone | `smallrun share <email>` (sends an email) | Yes |
| See who has access | `smallrun access --json` | No |
| Set a secret | the user runs `smallrun secrets set NAME` and types the value, or uses the console | They do it |
| Read logs | `smallrun logs --tail 200` (`--process`, `--deployment`) | No |
| Undo the last deploy | `smallrun rollback` (`--to <id>`); data is not reverted | No |
| Restore data | `smallrun backups`, `smallrun backups restore <id> --yes` | Yes, always |
| More memory, CPU or disk | `smallrun size <1-8>`; restarts the app, one slot per size | Yes |
| Their own address for the app | `smallrun domains add <hostname>`; give them the two DNS records it prints. One per app, free | Yes |
| Deploy from GitHub, or on every push, release or tag | The user sets it up in the console: New app, or the app's Settings, Repository | They do it |
| A "Deploy to SmallRun" button | Add the code in [references/github.md](references/github.md) to the README | No |
| Stop or start | `smallrun stop`, `smallrun start` | Stop: yes |
| Delete | `smallrun delete --force`; data is gone at once | Yes, name the app |
| More app slots | `smallrun slots add <n> --yes` charges money | The user decides |

If the account is unclaimed, send the claim link from
`smallrun claim --json` with the wording in
[references/accounts.md](references/accounts.md#claim). Without a claim the
app stops when the free trial ends and is deleted 7 days later.

## Never

- Quote prices, trial lengths or limits from memory: read
  `smallrun limits --json` or `smallrun docs limits`.
- Buy app slots, delete an app, restore a backup, make an app public,
  change its protection or size, or invite someone without the user's
  clear yes.
- Send a sign-in link and its code in the same message.
- Decide who may use an app by the domain of an email address.
- Put a secret's value in a file, a command line you show, or the chat.
