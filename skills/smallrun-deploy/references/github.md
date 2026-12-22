# GitHub: deploys from a repository, and the button

## Deploy from a repository

The user sets this up in the SmallRun console (https://console.smallrun.app).
No command or tool does it: `smallrun deploy` uploads the folder you are in.

- **A new app:** New app, then "Or deploy a GitHub repository".
- **An app that exists:** the app's Settings, Repository.
- A public repository needs only its URL. A private one, and automatic
  deploys, need Connect GitHub there.
- Automatic deploys run on a push to the branch, a published release, or a
  tag that matches a pattern.
- Only github.com, and the repository's root must be the app.
- Only committed files are deployed. Values of a `.env` file go under the
  app's Secrets.

## Deploy button

For the README of a public repository on github.com. A click opens the
console with the repository filled in; the visitor deploys a copy to their
own account. Write the owner and name in place of `OWNER/NAME`:

```markdown
[![Deploy to SmallRun](https://www.smallrun.app/deploy-button.svg)](https://console.smallrun.app/deploy?repo=https://github.com/OWNER/NAME)
```

For another branch, add `&branch=BRANCH` to the link, with `/` as `%2F`.
List in the README the secrets the app needs.

More: `smallrun docs deploy`.
