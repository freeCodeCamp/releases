# releases

This repo is public: put no secret in it. Secrets are in 1Password.

This repo says which version of each app runs where. Flux on each cluster applies `main` within about a minute.

`<env>/<folder>/<app>.yaml` is what must run. `<env>/<folder>/good/<app>.json` lists up to 10 older healthy versions, the newest first.

## Actions

Deploy, roll back, scale or restart with the workflow [`app`](../../actions/workflows/app.yml), or from a terminal:

```bash
gh workflow run app.yml -R freeCodeCamp/releases -f env=prd -f app=api -f action=rollback
gh workflow run app.yml -R freeCodeCamp/releases -f env=prd -f app=api -f action=restart
gh workflow run app.yml -R freeCodeCamp/releases -f env=prd -f app=api -f action=scale -f copies=8
gh workflow run app.yml -R freeCodeCamp/releases -f env=prd -f app=api -f action=deploy -f digest=sha256:<digest>
```

- The button deploys `api`, `socrates` and one News language. In `prd`, the lowest number of copies is 3.
- A rollback takes the newest listed version that differs from the present one. It restores the image digest and the release settings. The number of copies stays.

## The result of a run

| Result | What it means |
| --- | --- |
| Green | Flux reports that the health checks passed. |
| Red, "failed" | The checks failed. The run undoes the change and prints what Git names now. |
| Red, "No answer" | Flux gave no report in 30 minutes. Git may name a failed version, or the app may be paused. |
| Red, "A newer change" | The folder changed again during the run. This run undid nothing. If no newer run waits, check the app, and run `rollback` only if it is not healthy. |
| Red, "Start a new run" | You used "Re-run failed jobs", which cannot repeat the wait. Start a new run. |

An undo brings the whole folder back to its last healthy state. It also removes a scale, a restart or the change of another language that came after that state. With no healthy state in the newest 100 commits of `main`, it changes nothing, and Git names the failed version.

"Healthy" means only that the health checks passed. A version can pass them and be broken for users. If you fix such a version with a new one, a rollback can bring the broken one back. Read the digest that the run prints.

After an undo, a rollback stops until Flux reports on the restored state.

## Deploy `learn`

The app repo sends the deploy. To send it by hand, give each language its values:

```bash
gh api repos/freeCodeCamp/releases/dispatches -f event_type=deploy \
  -f 'client_payload[env]=stg' -f 'client_payload[app]=learn' \
  -f 'client_payload[versions][learn-eng][image][digest]=sha256:<digest>' \
  -f 'client_payload[versions][learn-eng][env][CLIENT_RELEASE]=<release>' \
  -f 'client_payload[versions][learn-eng][env][CLIENT_RELEASE_SHA256]=<sha256>' \
  -f 'client_payload[versions][learn-eng][env][DEPLOYMENT_VERSION]=<version>'
```

## Without GitHub Actions

Edit the file on `main` by hand. Flux applies it the same way.

All people can read this repo: image names, settings, versions and failed runs.
