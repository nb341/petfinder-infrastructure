# Local floci

[floci](https://floci.io/aws/) emulates AWS on `http://localhost:4567`. Use it now and then to try cdktn changes without an AWS account. AWS changes are verified against AWS itself, with synth and diff. None of this is used by the AWS environments.

The petfinder app repo runs its own floci on `4566` for day-to-day development. This one has its own compose project, container, port and data, so deploying or wiping stacks here never touches the app's local resources.

- `docker-compose.yml`: floci only (compose project `petfinder-infrastructure`).
- `floci.ts`: the only code that knows about floci (its endpoints, test credentials and local state). The stacks use it only when `INFRA_ENV=local`.
- `config.ts`: settings for the `local` env, which is dev's config pointed at floci.

Run `docker compose` commands from this folder.

| Task | Command |
| --- | --- |
| Start | `docker compose up -d floci` |
| Health | `curl http://localhost:4567/_localstack/health` |
| Logs | `docker compose logs -f floci` |
| Stop | `docker compose stop floci` |
| Wipe emulated resources | `docker compose rm -sf floci && rm -rf .floci .state` |
| Smoke test | `./scripts/floci-smoke.sh` |
| cdktn against floci (from the repo root) | `npm run bootstrap:local`, then `synth:local`, `diff:local`, `deploy:local`, `destroy:local` |
| Registry against floci (from the repo root) | `npm run deploy:registry:local`, `npm run destroy:registry:local` |

- **Image:** pinned to `floci/floci:2.5.0`. Bump it on purpose, never use `latest`.
- **Ports:** `4567` (AWS API, floci's `4566` inside the container) and `7001-7099` (RDS proxies), bound to `127.0.0.1` only because floci's API is unauthenticated.
- **Credentials:** any values work. Use `test` / `test` in region `us-east-1`.
- **Persistence:** emulator data lives in `.floci/`, and cdktn state for the `local` stacks lives in `.state/`. Both are git-ignored. Wipe them together, or the state describes resources floci no longer has.
- **Docker socket:** mounted so floci can run RDS, ECS and Lambda as real containers. On Docker Desktop, turn on Settings → Advanced → "Allow the default Docker socket to be used". Without it, an RDS instance reaches `available` but nothing listens behind it.
- **Smoke test:** `features/local-emulator.feature` describes floci's expected behavior, and `scripts/floci-smoke.sh` checks it with only `curl` and `docker`.

## Known floci gaps

- `db_endpoint` is floci's internal Docker IP. From your machine, connect to `localhost:<db_port>` instead. `db_port` is a proxy port, `7001` and up.
- floci reports `referenced_security_group_id` as `000000000000/sg-…`, so `diff:local` always shows one harmless update on `db-from-app`.
- floci's ECR only creates and lists repositories without Docker. Deleting a repository and pushing or pulling images need the Docker socket setting above. Without it, `npm run destroy:registry:local` hangs, because the provider keeps retrying floci's 500 "Backing registry unreachable". Stop it with Ctrl-C.

## Point the api at floci RDS

After `npm run deploy:local`, read the generated password from Secrets Manager:

```bash
cd cdktn.out/stacks/local-application
PORT=$(tofu output -raw db_port)
SECRET=$(tofu output -raw db_secret_arn)
curl -s --aws-sigv4 "aws:amz:us-east-1:secretsmanager" --user test:test \
  -H 'X-Amz-Target: secretsmanager.GetSecretValue' -H 'Content-Type: application/x-amz-json-1.1' \
  -d "{\"SecretId\":\"$SECRET\"}" http://localhost:4567/ | jq -r '.SecretString | fromjson | .password | @uri'
```

Then set `DATABASE_URL=postgresql://petfinder:<password>@localhost:<PORT>/petfinder` in the app repo's `.env` and run the api as usual.
