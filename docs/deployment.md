# Deployment

How to build the service as container images and run them against your own Postgres, with no Encore Platform involved.

Day-to-day development doesn't need Docker (`encore run` runs Postgres itself). Docker is needed only to run the images.

## Run it locally

Requires Docker with Compose, `jq` and `openssl`, plus this machine's signing key (`go run ./edge/cmd/dev-keys`, once; see [Security](security.md)).

```bash
scripts/self-host.sh          # build, configure and start; the edge listens on http://127.0.0.1:8080
scripts/self-host.sh check    # health, 401 without a token, then list, slots and book with one
scripts/self-host.sh down     # stop and delete the database
```

[`deploy/compose.yaml`](../deploy/compose.yaml) starts, in order: Postgres, the migrations, the seed (`appointments/cmd/seed/fixtures.sql`, on an empty database only), `appointments`, then `edge`. Only `edge` is published. Each checkout gets its own Compose project, `appointments-<directory>-<path hash>`. If `.self-host/.env` is lost, `up` refuses to start until you restore it or run `down`.

## What the script does

| Step | Command | Output in `.self-host/` |
| --- | --- | --- |
| 1. Build one image per service | `encore build docker --tag 'appointments-{name}:local' --metadata-out .self-host/build-meta` | `build-meta/` (incl. `migrations/appointments/`) |
| 2. Generate the infra configs | `encore build infracfg .self-host/build-meta --output '.self-host/infra.{image}.json' --env-type production` | `infra.edge.json`, `infra.appointments.json` |
| 3. Fill them in | Add `sql_servers` to the appointments config; copy `jwks` from `edge/auth.user.config.toml` into the edge config | same files |
| 4. Generate credentials, once | Random `DB_PASSWORD` and `SERVICE_AUTH_KEY` | `.env` |
| 5. Start the stack and wait until healthy | `docker compose -p appointments-<directory>-<path hash> -f deploy/compose.yaml --env-file .self-host/.env up -d --wait edge` | — |

`.self-host/` is gitignored. [`deploy/infra.edge.example.json`](../deploy/infra.edge.example.json) and [`deploy/infra.appointments.example.json`](../deploy/infra.appointments.example.json) show the filled-in configs without credentials.

## How the images are configured

- The images hold no configuration. Each container reads its config from `ENCORE_INFRA_CONFIG_PATH`, plus the variables its `$env` entries name.
- `edge` needs `ENCORE_SERVICE_AUTH_KEY`. `appointments` also needs `DB_PASSWORD`.
- Calls from `edge` to `appointments` are signed with `ENCORE_SERVICE_AUTH_KEY`; `appointments` refuses unsigned calls.
- The images don't run migrations. Apply `build-meta/migrations/appointments/` with [golang-migrate](https://github.com/golang-migrate/migrate) before starting a new image; the `migrate` service does this.
- `GET /__encore/healthz` returns 200 once a container is ready.

## The AWS deploy role

Deploying to AWS isn't set up yet. What exists is the check of the role a deployment would use: [`deploy.yml`](../.github/workflows/deploy.yml), a workflow named `Deploy` that is started by hand.

It calls the `verify-deploy-role` workflow of [aws-foundation-actions](https://github.com/Sunit-Kulkarni/aws-foundation-actions/blob/main/docs/verify-deploy-role.md), pinned by commit. That signs in to AWS with GitHub's token for this run, with no stored key, and then:

| Step | Passes when |
| --- | --- |
| Sign-in | A run from `main` is let in as the role. A run from another branch is kept out: start that one with `expect-sign-in: refused` |
| Its own things | AWS allows one of each thing the application needs, made and removed again. It also reads the Cloud Map namespace that the AWS foundation made for the application, and is refused a namespace of its own making, with a tag or without. It makes a service with no tasks, once in that namespace with ECS Service Connect and once without, and is refused one in a namespace that isn't its own |
| Another's things | AWS refuses the same things under another application's name, each creation tried by itself, and a namespace without a tag |

The job's summary has a table of what was tried and what AWS answered, and so does the job's log.

- It needs one Actions secret, `DEPLOY_ROLE`: the role's ARN. Without it no sign-in is tried, nothing reaches AWS, and the run fails.
- The AWS foundation must publish the application's Cloud Map namespace, at `/foundation/applications/trainer-booking/namespace/arn`. Without it the checks stop before trying anything.
- The check puts one rule on the load balancer that the account's applications share, for a few seconds, at priority 49000. If another application has that priority, start the run with another as `rule-priority`.
- It makes and deletes the application's ECS cluster, four times in a run, so run it before the first deployment, and never beside one. A real deployment has to hold the same concurrency group, `foundation-trainer-booking-staging`.

What a green run doesn't show:

- **That the role is refused every namespace but its own.** The run names one namespace that isn't the role's, which doesn't exist, so that nothing can be made in someone else's. A refusal shows the role may not name that one, and no more.
- **That a task can use Service Connect.** The service the run makes in the namespace has no tasks, so nothing starts: no image is pulled and no call goes from one service to another.
- **What Service Connect put in the namespace.** The row says how many services Cloud Map counted there while the service existed. A count of 0 doesn't fail the run. Read the row.
- **That AWS refused a run from another branch.** The sign-in step fails the same way for a refusal as for any other reason. Read that step's log before taking a green run with `expect-sign-in: refused` as proof that the branch is kept out.

A trial that AWS allows and that the role then can't remove fails the run and names what it left. A role wrongly allowed to make a Cloud Map namespace may not be allowed to delete one, and each run would leave another, up to the account's quota. So before another run an administrator deletes each namespace that the failed run named, and only those: each is named `trainer-booking-try-` or `unowned-try-` and four characters, and its description says it is a trial and safe to delete. Check both for each, and that no run of the check is going, since another application could have a name of that shape.

ECS may leave a service in the Cloud Map namespace after the run's service is deleted: AWS doesn't say, and the role can't delete there. After a run, an administrator checks that the namespace `trainer-booking` holds no service named `trainer-booking-try-` and four characters, and deletes one that is left.

A run that gets as far as registering a task definition leaves it behind, retired and named `trainer-booking-try-` and four characters, and a full run registers four: the role may retire a task definition and may not delete one. A run that is kept out, or has no `DEPLOY_ROLE`, makes nothing and leaves nothing.
