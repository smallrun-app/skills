# Accounts: signup, sign-in and claim

An agent can open a SmallRun account by itself. The person makes it theirs
later with a claim link. Nobody types a password into the chat.

The notices below are statements, not questions. Write the notice and run
the command in the same step. If your tool asks the user to approve the
command, wait, then run the same command again.

`smallrun docs agents` has the current wording. Use it when it differs.

## Choose

| Situation | Command |
|---|---|
| `smallrun whoami --json` succeeds, or `SMALLRUN_TOKEN` is set | Signed in already. Do nothing. |
| SmallRun MCP tools are connected and `whoami` returns an account | `smallrun login --device --json`, to that account |
| No account on this machine, and the user did not mention one | `smallrun signup --json` |
| The user already has a SmallRun account | `smallrun login --device --json` |
| The user wants the account under their own email address | `smallrun signup --email <address> --json` |
| A person at a terminal on this machine | `smallrun login` (opens a browser) |
| A script or CI job | `SMALLRUN_TOKEN` environment variable |

## Signup (no person needed)

Before you run it, tell the user (take the current price and trial length
from `smallrun docs limits` first; do not quote them from memory):

> I'm opening a SmallRun account for you; it gets this machine's name. No
> card, and nothing is charged. The first deploy starts a free trial of
> <trial length> for one app. Open the claim link I send you and sign in to
> make the account yours: that starts the trial again for you. If
> nobody claims it before the trial ends, the app stops, and it is deleted
> with its data 7 days later. To keep the app after the trial you
> subscribe: <price> per month for each app slot.

```bash
smallrun signup --json
```

It saves the token on this machine and returns `status: "signed_up"` and a
`claim_url`. An unclaimed account can run one size-1 app and cannot buy app
slots (`claim_required`).

## Claim

Get the link any time, from any folder:

```bash
smallrun claim --json
```

The link lasts 7 days from when it was made. Send it with this text, where the
date is 7 days after `trial_ends_at` in `smallrun limits --json`
(`apps_delete_at` gives it only once the trial has ended):

> Open this link and sign in to SmallRun with Google or GitHub, or with an
> email address and a password, to keep the account and the app. Your free
> trial starts again then, at its full length. If the app has stopped by that
> time, signing in starts it again. If nobody signs in by <date>, the app is
> deleted with its data.

Send the claim link right after the first successful deploy, and again
whenever `whoami` shows `account.unclaimed: true` or a command fails with
`claim_required`.

- A person who already has a SmallRun account cannot claim another
  (`identity_taken`), and the two are not merged: see
  [below](#the-person-already-has-an-account).
- The claim alone starts the trial again, once, and the app the trial's end
  stopped: no payment, no deploy, no `smallrun start`. An account that is
  already claimed must subscribe in the console instead; then run
  `smallrun start`.
- Until the claim nobody can sign in as the owner: on a private app only
  invited people get in, and `smallrun protection company` fails with
  `no_company_domain`. For an app for coworkers only:
  `smallrun deploy --visibility private --json`, have the user claim the account with their
  Google Workspace account, then `smallrun protection company`.

## The person already has an account

The claim link answered `identity_taken`. Either they claim the account with
another sign-in, one that has no SmallRun account, or you deploy the app again
in the account they have:

1. Tell the user that this makes a new, empty app at a new address: what the
   first app wrote, and its secrets, do not move. Ask them to check in the
   console, under Billing, that their account has a free app slot, and wait
   for their yes.
2. Run `smallrun login --device --json` (next section). It replaces the saved
   token, so from then on you cannot manage the first app or get its claim
   link.
3. Set another `name:` in `smallrun.yaml` and deploy. The first app keeps its
   name (`app_name_already_taken`) until it is deleted, 7 days after its trial
   ends; you do not have to delete it.

If the user wants the same name, delete the first app before step 2, once they
confirmed that it and its data go: `smallrun delete --force`.

## Sign in to an existing account (device flow)

Tell the user what is sent: "a sign-in request with this machine's name, to
SmallRun, to sign in to your account". Then:

```bash
smallrun login --device --json
```

It returns at once with `status: "pending"`, a `url` and an `agent_code`.
The code lasts 10 minutes.

1. Send the `url` alone, with one sentence saying a code follows. End your
   turn.
2. When the user says they are signed in, send the `agent_code` alone. End
   your turn.
3. When they say they entered it, run `smallrun login --device --json`
   again. It waits up to 10 minutes and saves the token.

Never send the link and the code in the same message. If the rerun returns
`authorization_pending`, ask the user whether they finished and run it
again. After `expired_token`, the next run starts over with a new link and
code.

## Signup with the user's email

`smallrun signup --email <address> --json` works like the device flow: the
first run returns a link and an agent code (valid 24 hours) that only the
account for that address can approve. Same three steps, same rule about
separate messages.

## Where the token lives

`~/.config/smallrun/credentials` (Windows:
`%USERPROFILE%\.config\smallrun\credentials`), unless `SMALLRUN_TOKEN` is
set. `smallrun tokens` lists tokens and `smallrun tokens revoke <id>`
revokes one. Never print the token or put it in a file of the app.
