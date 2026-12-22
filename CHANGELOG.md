# Changelog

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
