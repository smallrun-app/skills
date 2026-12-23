---
name: smallrun-deploy
description: Deploy a web app, API, internal tool or static site to SmallRun (smallrun.app) and manage it afterwards (status, logs, rollback, secrets, who can open it). Use when the user asks to deploy, host, publish, put online, "make it live" or get a shareable link for an app, and they named SmallRun or have not picked another host; also when the project has a smallrun.yaml or the user asks about an app on SmallRun. SmallRun signs visitors in for the app, so the app needs no login code.
license: MIT
compatibility: Works best with a shell and internet access (the smallrun CLI). Agents without a shell can use the SmallRun MCP server at https://api.smallrun.app/mcp instead.
metadata:
  author: smallrun
  version: "0.1.7"
  homepage: https://www.smallrun.app
---

# Deploy to SmallRun

SmallRun runs small server apps that agents write, each at
`https://<app>.smallrun.org`. It builds the app from its source, keeps every
file the app writes, and can sign visitors in. You can do the whole job
yourself, also opening an account.

When this skill and `smallrun docs <page>` disagree, the docs win. Pages:
`agents`, `deploy`, `cli`, `manifest`, `identity`, `data`, `limits`.

## Pick the route

| You have | Do |
|---|---|
| A shell | Use the `smallrun` CLI: the steps below |
| SmallRun's MCP tools (`deploy`, `app_status`...) and no shell | Follow [references/mcp.md](references/mcp.md) |
| Both | Call the `whoami` tool. If it returns an account, never run `smallrun signup`: it opens a second one. For many files or images, sign the CLI in to that account with `smallrun login --device --json` |

## 1. Install the CLI

```bash
smallrun version || curl -fsSL https://www.smallrun.app/install.sh | sh
```

On Windows, in PowerShell: `irm https://www.smallrun.app/install.ps1 | iex`.
On `command not found` after the install, call `~/.local/bin/smallrun`.

If your tool asks the user to approve a command, wait for the approval and run
the same command again. Never work around that prompt.

## 2. Make sure there is an account

Run `smallrun whoami --json` and take the first line that fits:

1. It succeeds, or `SMALLRUN_TOKEN` is set: you are signed in. If
   `account.unclaimed` is true, remind the user to claim it (step 6).
2. The user has an account: `smallrun login --device --json`, with the steps in
   [references/accounts.md](references/accounts.md).
3. Otherwise: write the signup notice from
   [references/accounts.md](references/accounts.md) and run
   `smallrun signup --json` in the same step. Ask nothing.

Never ask for a password, and never print or copy the saved token.

## 3. Write the app

Read [references/app-rules.md](references/app-rules.md) first. In short:

- Build no login. Read the person from `X-SmallRun-User-Id`,
  `X-SmallRun-User-Email` and `X-SmallRun-User-Name`; store people by the id.
  Keep a login the project already has.
- Listen on `PORT`, plain HTTP.
- Keep data in SQLite or files, or declare `database:` or `cache:`.
- No Dockerfile, no cron, no SMTP, no database outside the app.
- Secrets never go in files or in the chat.

`smallrun.yaml` is optional: fields and secrets are in
[references/manifest.md](references/manifest.md). Go, Rust, PHP, .NET, Python,
Node, Elixir (Phoenix) and static sites build with no configuration.
`smallrun dev` runs the app on this machine with your own identity headers.

## 4. Before the first deploy

**Who can open it.** Take the first line that fits:

1. The user already said who may open it: do that. Do not ask again.
2. The app has its own login: deploy it public.
3. It is an internal or team app, or holds a team's data: say that a new app is
   public, recommend private, and wait for the answer.
4. Any other app: deploy it public.

**Size, only for an app with a database.** Size 2 is recommended and uses two
app slots. In the free trial, which has one, do not ask: deploy at size 1 and
say that size 2 is recommended after subscribing. With a subscription, ask
before you write the app; on a yes, run `smallrun size 2` after the first
deploy.

**The notice.** Say, without waiting for an answer: "I'm sending the source in
this folder to SmallRun, to build and run it".

Everything in the folder is uploaded except `.git` and what `.gitignore` lists.
`.env` is uploaded all the same: list it in `.smallrunignore` to keep it out.

## 5. Deploy

Run it in the app's folder:

```bash
smallrun deploy --json                        # a new app is public
smallrun deploy --visibility private --json   # a new app the user wants private
```

The flag is for the first deploy only. If the CLI does not know it, install the
CLI again. For coworkers only, also run `smallrun protection company` after the
deploy; on an unclaimed account the user must claim it first
([references/accounts.md](references/accounts.md#claim)).

- **`RUNNING`:** give the user `deployment.url`, say who can open the app, and
  tell them each item of `deployment.warnings` and `deployment.shadowed_paths`
  ([references/errors.md](references/errors.md)).
- **`FAILED`:** read `error`, `deployment.failed_phase` and `logs`, fix the
  files and deploy again.
- **Your shell stopped the command:** the deployment goes on. Do not deploy
  again: run `smallrun status --json` until it is `RUNNING` or `FAILED`.

## 6. After the first deploy

If the account is unclaimed, send the claim link from `smallrun claim --json`
with the text in [references/accounts.md](references/accounts.md#claim).
Without a claim the app stops when the trial ends and is deleted 7 days later.

## Ask the user first

Do these only on the condition given, also when an error's `next_action` names
them.

| Action | Command | Condition |
|---|---|---|
| Buy app slots | `smallrun slots add <n> --yes` | They said yes to the price in `next_action`. It charges their card at once |
| Delete an app | `smallrun delete --force` | They asked for it and confirmed that app. Its data is gone for good |
| Restore a backup | `smallrun backups restore <id> --yes` | They confirmed. What the app wrote since is lost |
| Open or close an app | `smallrun visibility public` or `private` | They asked or said yes |
| Change who gets in to a private app | `smallrun protection` | They asked or said yes. It signs everyone out |
| Change the size | `smallrun size <1-8>` | They asked or said yes. It restarts the app and uses one slot for each size |
| Invite a person | `smallrun share <email>` | They asked. It sends an email |
| Stop an app | `smallrun stop` | They asked |

## Other tasks

| Task | Do |
|---|---|
| Logs | `smallrun logs --tail 200` |
| Undo the last deploy | `smallrun rollback`. Data is not reverted |
| Who has access, open requests | `smallrun access --json` |
| Start a stopped app | `smallrun start` |
| Set a secret | The user types the value: [references/manifest.md](references/manifest.md#secrets) |
| Custom domain, one for each app, free | When they ask: `smallrun domains add <hostname>`, and give them the two DNS records it prints |
| Deploys from GitHub, or a "Deploy to SmallRun" button | [references/github.md](references/github.md) |
| Price, trial length or a limit | Quote `smallrun limits --json`, or `smallrun docs limits` without an account. Never quote from memory |
| Any error or warning code | [references/errors.md](references/errors.md) |
