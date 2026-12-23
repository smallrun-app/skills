# Writing an app for SmallRun

## Who is the visitor

- On a private app SmallRun signs the visitor in before the request reaches
  the app. A new app is public: there a visitor may be anonymous. For a new
  app, write no login, signup, sessions, password storage or OAuth.
- Headers on a signed-in request:
  - `X-SmallRun-User-Id`: stable id. Key users by it.
  - `X-SmallRun-User-Email`: verified email. It can change.
  - `X-SmallRun-User-Name`: display name.
  - `X-SmallRun-Identity`: the same facts as a short-lived EdDSA JWT
    (keys at `https://auth.smallrun.app/app/jwks.json`, `aud` is the app's
    id). Optional: the plain headers can be trusted, because the edge
    strips client-sent copies.
- Roles inside the app ("admin", "HR manager") are the app's own data,
  stored by user id. SmallRun sends no roles or groups.
- If the project already has its own login, keep it and leave the app
  public, so visitors do not sign in twice.

## Public and private

- A new app is **public**. A request from a visitor who has not signed in
  has no `X-SmallRun-User-*` headers: treat it as anonymous.
- On a public app, link to `/.smallrun/login?next=<path>` to sign a visitor
  in, and to `/.smallrun/logout` to sign them out. Do not build your own
  logout.
- On a **private** app every visitor request has the headers, and SmallRun
  has already decided the person may come in:
  - `invited` (default): the owner and people invited with
    `smallrun share`.
  - `company`: Google Workspace accounts on the owner's company domain.
  - `company+invited`: both.
  - `password`: anyone with the app's password, and no identity headers.
    Use only when the user asks for a shared password.
- Do not build an allow-list, and never decide access by an email domain.
  A public app has no company-only pages: put internal pages in a separate
  private app.
- Static sites get no identity headers. An app that needs to know who the
  visitor is must run its own server.

## Running

- Listen on the port in `PORT` (always set; 8080 unless the manifest says
  otherwise). `0.0.0.0` and `127.0.0.1` both work. Plain HTTP; TLS ends at
  the edge.
- The real client IP is in `X-Forwarded-For` and `X-Real-IP`.
- Health check: `GET /` (any answer counts), or `health.path` from the
  manifest (must answer below 400 with no signed-in person, within 5
  seconds). It is the one request without identity headers, also on a
  private app. Its `User-Agent` is `smallrun-health`. Six failures in a row
  restart the app.
- The app sleeps after 30 minutes without requests (`sleep.after_idle`)
  and wakes on the next request in a few hundred milliseconds. Open network
  connections are lost on wake: reconnect on error.
- Background workers run in the same microVM and sleep with the app.
  Declare undetected ones under `workers:`.
- Cron and scheduled tasks are not run.
- Nobody can open a shell in a running app or its database. Debug from
  `smallrun logs`. Run schema migrations from the app at startup.

## Data

- Every file the app writes is kept across restarts, sleeps and deploys,
  anywhere on disk except `/tmp` and `/run`. SQLite works as is.
- Disk per size step: 512 MB, shared by files, database and cache.
- `database: postgres | mysql | mongodb` gives one private database:
  `DATABASE_URL` (and `MONGODB_URL` for MongoDB). `mysql` is served by
  MariaDB, and `mongodb` by FerretDB. `cache: valkey` gives
  `REDIS_URL` (64 MB, writes fail when full).
- On a paid subscription the app is backed up once a day and the last 7
  backups are kept. Trial apps and unclaimed accounts are not backed up. If
  the data must not be lost, say so and offer an export in the app.

## Network

- Outgoing: HTTP/1.1 and HTTP/2 on TCP 80 and 443, HTTP/3 on UDP 443, and
  DNS. Everything else is refused: send email through a provider's HTTP
  API, not SMTP; use the app's own `database:`, not one elsewhere.
- At most 30 new connections a second and 1024 open: reuse connections.
- Apps cannot reach each other over a private network.
- An app is served at `https://<name>.smallrun.org`, and also at one custom
  domain if its owner adds one (`smallrun domains add <hostname>`).

## Not supported

TCP or UDP endpoints, shell access, Dockerfiles or container images,
cron, more than one database per app, replicas, autoscaling, more than one
custom domain per app, wildcard hostnames, link-only sharing.
