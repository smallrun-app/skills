# Writing an app for SmallRun

## Write the app

- **Port:** listen on the port in `PORT`, plain HTTP, on `0.0.0.0` or
  `127.0.0.1`. It is always set. An app that cannot read it may use one fixed
  port.
- **Login:** in a new app, build no login, signup, sessions, password storage,
  OAuth client or allow-list. If the project already has its own login, keep it.
- **Signed-in person:** read `X-SmallRun-User-Id`, `X-SmallRun-User-Email` and
  `X-SmallRun-User-Name`. Trust them as they are. Store people by the id: an
  email can change. (`X-SmallRun-Identity` has the same facts as a signed JWT;
  optional, see `smallrun docs identity`.)
- **No `X-SmallRun-User-Id`:** treat the request as anonymous.
- **Sign-in and sign-out links:** `/.smallrun/login?next=<path>` in a public
  app, `/.smallrun/logout` in any app. Build no logout.
- **Health check:** a request with no person, `User-Agent: smallrun-health`,
  also to a private app. It calls `/`, where any HTTP answer counts, or
  `health.path`, which must answer below 400 within 5 seconds.
- **Roles**, such as "HR manager", are the app's own data, stored by user id.
  Never decide access by the domain of an email address.
- **Internal pages of a public app:** put them in a separate private app.
- **Static sites** get no identity headers. An app that must know the visitor
  runs its own server.
- **Data:** write SQLite or files anywhere but `/tmp` and `/run`. They are kept
  across restarts, sleeps and deploys.
- **Database:** `database: postgres`, `mysql` (MariaDB) or `mongodb` (FerretDB)
  in `smallrun.yaml`; read `DATABASE_URL` (for MongoDB also `MONGODB_URL`).
- **Cache, queue or session store:** `cache: valkey`; read `REDIS_URL`. It holds
  64 MB, and writes fail when it is full.
- **Schema changes:** run them from the app at startup. There is no shell in the
  app or its database. Debug with `smallrun logs`.
- **Outgoing connections:** HTTP and HTTPS only. Send email through a provider's
  HTTP API, not SMTP. Use no database outside the app. Reuse connections: at
  most 30 new ones a second and 1024 open.
- **Sleep:** after 30 minutes without requests the app sleeps, and the next
  request wakes it. Open connections are lost: reconnect on error.
- **Background workers** sleep with the app. If they are not detected, declare
  them under `workers:`.
- **Scheduled tasks (cron)** are not run.
- **Build:** detected from the source. A Dockerfile is ignored: write none. If
  detection fails, set `build:` and `start:`.
- **Client IP:** `X-Forwarded-For` or `X-Real-IP`.

## Who can open the app

| Setting | Who gets in | `X-SmallRun-User-*` headers |
|---|---|---|
| Public, every new app | Anyone, with no sign-in | Only when the visitor signed in |
| Private, `invited` (its default) | The owner and invited people | On every visitor's request |
| Private, `company` | Google Workspace accounts on the owner's company domain | On every visitor's request |
| Private, `company+invited` | Both of the above | On every visitor's request |
| Private, `password` | Anyone with the app's password | Never |

Use `password` only when the user asks for a shared password and the app does
not need to know who is who.

## Size and backups

- Size 1, a new app's, is 256 MB of memory, a quarter of a core and 512 MB of
  disk, for the app with its database and cache. Each size up to 8 adds the
  same again and uses one more app slot. The free trial has one slot, so a
  larger size needs a subscription.
- If the app runs out of memory, tell the user and offer a larger size.
- Backups are taken once a day, the last 7 are kept, only with a paid
  subscription. In the trial there are none: if the data must not be lost, say
  so and offer an export in the app.

## Not supported

TCP or UDP endpoints, networking between apps, container images, more than one
database for each app, replicas, autoscaling, wildcard hostnames, an unlisted
"anyone with the link" setting.
