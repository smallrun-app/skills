# Changelog

## 0.1.7

- The skill is shorter and says each rule once: one table of what needs the
  user's yes, one of who gets in to an app. No rule changed.
- What a claim does after the trial ended: the app starts again, with no
  payment and no deploy.
- The runtime lines `dotnet@11`, `go@1.27` and `elixir@1.20` (Phoenix).

## 0.1.6

- With the MCP server, a private app is created private: `deploy` takes
  `visibility`.
- What to do when the claim link answers `identity_taken`, step by step.
- The claim message gives the date the app is deleted.
- No question about public or private when the user already said it.
- The warning `dockerfile_ignored`, and what serves `mysql` and `mongodb`.

## 0.1.5

- The warning `env_file_deployed`: the source had a `.env` file.

## 0.1.4

- A team app the user wants private is created private, with
  `smallrun deploy --visibility private`, so it is never public in between.

## 0.1.3

- The free trial is 24 hours; the skill reads its length from the docs.
- Before the first deploy of a team app without its own login, the agent
  asks whether to make it private and waits for the answer.
- `smallrun protection` is always given with `smallrun visibility private`.
- An agent that also has SmallRun's MCP tools uses their account and does
  not sign up a second one.
- `smallrun deploy` takes no `--app`. The Laravel example has no `start`.
- What an unclaimed account cannot do, when a secret can be set, and the
  Django warnings.

## 0.1.2

- Deploys from a GitHub repository, and the "Deploy to SmallRun" button.

## 0.1.1

- An app can have one custom domain (`smallrun domains`).
- In the free trial an app with a database deploys at size 1, with no
  question about the size.
- `no_payment_method` is removed: it no longer occurs.

## 0.1.0

- First release: the `smallrun-deploy` skill. It installs the `smallrun`
  CLI, opens or signs in to an account without asking for a password,
  writes the app for SmallRun and deploys it. Agents without a shell use
  the SmallRun MCP server.
