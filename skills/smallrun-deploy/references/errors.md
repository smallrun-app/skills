# Errors and warnings

Every error has a stable `code`, a `message` and a `next_action`. With
`--json` the command prints `{"error": {"code", "message", "next_action"}}`
and exits 1. Tell the user the message and do what `next_action` says,
unless it is in the table "Ask the user first" of the skill: those need the
user's yes first.

## Errors

| Code | Meaning | What to do |
|---|---|---|
| `unauthorized` | No saved token and no `SMALLRUN_TOKEN`. | Sign up or sign in: [accounts.md](accounts.md). |
| `claim_required` | Unclaimed account: one size-1 app, no slot purchases. | Send the claim link (`smallrun claim --json`), not a link to pay. A second app or a larger size also needs a subscription after the claim. Then run the command again. |
| `billing_required` | Trial over or payment due. | On an unclaimed account, send the claim link, not a link to pay. Otherwise tell the user, give the link in `next_action` and the date `apps_delete_at` from `smallrun limits --json`. Retry after they say it is done. |
| `no_app_slot` | All app slots are used. | In the free trial, give the user the link to subscribe from `next_action`. With a subscription, tell the price in `next_action` and ask. On a yes, run the command it names, then the failed command again. On a no, offer to delete an app or to lower a size. |
| `app_limit` | The account reached its app maximum. | Tell the user. |
| `visibility_differs` | `--visibility` is not what the existing app has; a deploy does not change it. | Deploy without the flag. Run `smallrun visibility` only if the user wants the change. |
| `invalid_app_name` | Not lowercase letters, digits and hyphens, or over 63 characters. | Fix `name:` or the folder name. |
| `app_name_already_taken` | Another account has this name. | Set another `name:` in `smallrun.yaml`. |
| `invalid_manifest` | A field or value in `smallrun.yaml` is not allowed. | Fix the field the message names. |
| `source_too_large` | Over 100 MB compressed. | Exclude build output and data with `.smallrunignore`. |
| `runtime_not_available` | That language version is not offered. | Change `runtime:` or the version file. |
| `app_stopped` | The app was stopped during the build, or a rollback of a stopped app. | `smallrun start`. |
| `deploy_timeout` | Not finished in 30 minutes. | `smallrun status --json`; do not redeploy meanwhile. |
| `disk_too_full` | A smaller size does not fit the files. | Keep the size; tell the user. |

A build or start failure also returns `deployment.failed_phase`,
`failure_code`, `failure_message` and the last `logs` lines. Fix the
source and deploy again. If detection picked the wrong commands, set
`build:` and `start:`.

## Sign-in states

`authorization_pending` (the person has not finished; ask and rerun) and
`expired_token` (rerun to get a new link and code).

## Warnings on a successful deploy

A warning does not stop the deploy. Tell the user each one:

- `shadowed_paths` in the answer: the app changed those files at run time and
  still sees its own copies, not the new ones. Say which files.
- `database_at_size_1`: the app and its database share 256 MB. Say that
  size 2 is recommended. It uses two app slots, so it needs a subscription:
  in the free trial, leave the app at size 1.
- `schedule_not_supported`: a cron or scheduled task was found and will not
  run. Name it.
- `workers_paused_by_sleep`: background workers run only while the app is
  awake.
- `env_file_deployed`: the source had a `.env` file and the app has it now.
  Offer to move its values to secrets and to list `.env` in
  `.smallrunignore`.
- `dockerfile_ignored`: the source has a Dockerfile, and SmallRun does not use
  it. If the app needs something from it, set `build:` and `start:`.
- `django_allowed_hosts`, `django_static_files`: a Django setting is missing.
  The warning's text says which; fix it and deploy again.
