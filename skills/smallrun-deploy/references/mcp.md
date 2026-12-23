# Without a shell: the SmallRun MCP server

Server: `https://api.smallrun.app/mcp` (Streamable HTTP, OAuth). The first
tool call asks the user to connect their SmallRun account in the browser;
a new account is opened at that step if they have none.

The app rules in [app-rules.md](app-rules.md) and the manifest in
[manifest.md](manifest.md) are the same.

## Deploy

1. Write every file of the app.
2. Tell the user what is sent: "the app's files, to SmallRun, to build and
   run it". For a team or internal app without its own login, also say that
   a new app is public, recommend making it private, and wait for the
   answer, unless they already said who may open it.
3. Call `deploy` with `app` (the name) and every file in `files`. Binary
   files go with `encoding: base64`. Each deploy replaces all files, so
   always send the whole app. For a new app the user wants private, add
   `visibility: private` to the first deploy: the app is then never public. It
   does not change an app that exists (`visibility_differs`): use
   `set_visibility` for that.
4. If it returns `finished: false`, call `deployment` with its id until the
   deployment is `RUNNING` or `FAILED`.
5. Give the user the address. On a failure read `code`, `next_action` and
   the log lines, fix the files and deploy again; `logs` gives more.

SmallRun keeps no copy of the source to edit. Keep the files in the
conversation or the project.

## Tools

| Task | Tool | Ask first? |
|---|---|---|
| Deploy | `deploy`, then `deployment` | Only before the first deploy of a team app (above) |
| One app, all apps | `app_status`, `list_apps` | No |
| Logs | `logs` | No |
| Previous version | `rollback` | No |
| Backups | `list_backups`; `restore_backup` with `confirm: true` | Restore: yes |
| Stop, start | `stop_app`, `start_app` | Stop: yes |
| Delete | `delete_app` with `confirm: true` | Yes, name the app |
| Public or private | `set_visibility` | Yes |
| Protection | `set_protection` (private apps only; signs everyone out) | Yes |
| Size | `set_size` (restarts, one slot per size) | Yes |
| People | `list_app_members`, `share`, `unshare` | Share: yes |
| Secrets | `list_secrets`, `unset_secret` | Values are set by the user in the console |
| Account | `whoami`, `limits`, `app_slots` | No |

No tool takes a secret's value, buys app slots or adds a custom domain: the
account's owner does those in the SmallRun console. Deploys from a GitHub
repository are set up there too: [github.md](github.md).
