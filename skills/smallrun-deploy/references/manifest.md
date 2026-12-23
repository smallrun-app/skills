# smallrun.yaml

Optional. Put it in the app's folder. `smallrun init [name]` writes one
with the detected language and commands and every other field as a
comment (it never overwrites an existing file). The JSON schema:
`smallrun docs schema` or https://www.smallrun.app/manifest.schema.json.
Unknown fields fail the deploy with `invalid_manifest`.

## Fields

| Field | Example | Notes |
|---|---|---|
| `name` | `leave-tracker` | Lowercase letters, digits, hyphens; up to 63. Default: folder name. The app's address is `<name>.smallrun.org`. |
| `runtime` | `node@22`, `python@3.12`, `php@8.4`, `dotnet@11`, `go@1.27`, `rust`, `elixir@1.20` | Default: detected from the source. |
| `build` | `npm run build` | Overrides detection. |
| `start` | `node server.js` | The web process. Turns static-site mode off. |
| `workers` | `mailer: php artisan queue:work` | Extra background processes, same microVM. |
| `http.port` | `3000` | Only if the app cannot read `PORT`. |
| `health.path` | `/healthz` | Must answer below 400 with nobody signed in. |
| `database` | `postgres`, `mysql`, `mongodb`, `postgres@17` | One per app. Gives `DATABASE_URL`. Use size 2 or larger. |
| `cache` | `valkey` | Gives `REDIS_URL`. |
| `env` | `APP_URL: ${app.url}` | Literals or references (below). Numbers and booleans become text. |
| `sleep.after_idle` | `2h` | From `1m` to `24h`. Default `30m`. |

There is no volume field: every file the app writes is kept.

## References in `env`

- `${app.url}`
- `${database.url}`, `${database.host}`, `${database.port}`,
  `${database.name}`, `${database.user}`, `${database.password}`
- `${cache.url}`, `${cache.host}`, `${cache.port}`, `${cache.password}`
- `${secrets.NAME}`

Use them when the framework expects other variable names than
`DATABASE_URL` or `REDIS_URL`. Never write a password as a literal: the
manifest is part of the source.

## Secrets

A secret can be set only once the app exists, so the app must be able to
start without it the first time: deploy, then do the steps below.

1. The app reads the secret as an environment variable of the same name. A
   line in `env` is needed only for another name, for example
   `STRIPE_API_KEY: ${secrets.STRIPE_KEY}`.
2. Ask the user to set the value themselves, either in the SmallRun
   console on the app's Secrets page, or by running
   `smallrun secrets set STRIPE_KEY` in their terminal and typing the value
   (it is read from stdin).
3. Deploy again after they say it is done.

Do not ask the user to paste a secret into the chat, and do not put one in
the app's files or in a command you run. `smallrun secrets list` shows
names only. An unset secret is empty and the deploy log warns.

## Examples

A Node app with Postgres and one secret:

```yaml
name: team-wiki
database: postgres
env:
  OPENAI_API_KEY: ${secrets.OPENAI_API_KEY}
health:
  path: /healthz
```

A Laravel app with its own variable names (the example from SmallRun's docs):

```yaml
name: leave
runtime: php@8.4
database: postgres
cache: valkey
workers:
  mailer: php artisan queue:work
env:
  APP_URL: ${app.url}
  DB_HOST: ${database.host}
  DB_PASSWORD: ${database.password}
  REDIS_HOST: ${cache.host}
  MAIL_KEY: ${secrets.MAIL_KEY}
health:
  path: /healthz
```

Leave `start` out for PHP: SmallRun runs the web server itself.

## Errors from the manifest

`invalid_manifest`, `app_name_already_taken` (pick another `name`),
`runtime_not_available`, `several_databases`, `database_not_supported`,
`database_version_not_available`, `cache_not_supported`.
