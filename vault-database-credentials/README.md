# Database credentials from Vault

Compose configuration examples for running Enterprise with PostgreSQL or MongoDB
credentials issued by HashiCorp Vault. Both databases support a static role that
rotates a password and a dynamic role that issues short-lived usernames and passwords.

These examples require an Enterprise source checkout and development distribution
containing the prerelease Vault database credential provider. A release version
will be specified when the feature is published.

## Local setup

Install Docker Compose v2, Bash and OpenSSL. Follow the Enterprise repository's
build instructions to prepare the coordinated `waltid-unified-build` checkout.
Build the development distribution from that build root.

~~~bash
./gradlew :waltid-enterprise-api-development:installDist
~~~

Export `ENTERPRISE_SOURCE_DIR` as the absolute path of the private
`waltid-identity-enterprise` checkout. It supplies `waltid-enterprise-api/config/`
and the matching `dev-license/` development material. `ENTERPRISE_DIST_DIR`
defaults to
`$ENTERPRISE_SOURCE_DIR/waltid-enterprise-api-development/build/install/waltid-enterprise-api-development`.
Set an absolute `ENTERPRISE_DIST_DIR` if the distribution is installed elsewhere.

Choose the [PostgreSQL](postgres-vault/) or [MongoDB](mongodb-vault/) configuration.
From this repository's root, prepare local runtime files and start the selected
Compose project.

~~~bash
export DEMO_MODE=dynamic
export DEMO_API_PORT=${DEMO_API_PORT:-17500}
./vault-database-credentials/prepare.sh postgres "$DEMO_MODE"
cd vault-database-credentials/postgres-vault
docker compose up -d
~~~

Use `static` for a password rotation role. For MongoDB, pass `mongodb` to
`prepare.sh`, use API port `17503` and enter
`vault-database-credentials/mongodb-vault`. Keep the selected mode and port
exported for startup and cleanup. The Compose files use separate project names
for each role mode. Set the port variables described in each example when running
more than one configuration concurrently.

`prepare.sh` stages development license files from the private source checkout and
generates bootstrap credentials under the selected example's ignored
`artifacts/<mode>/` directory. The runtime mounts the distribution, configuration
and license material read-only. `docker compose down --volumes` removes containers
and data volumes. The ignored bootstrap files remain available for another local run.
To place those files elsewhere, export an absolute `DEMO_STATE_DIR` before preparing
and keep it exported for Compose.

Preparation generates a private `example-account-password` and configures
`exampleAccountPassword`; it creates no account. Repeated preparation preserves
secrets. Rerun preparation and restart `api` when updating a running example.

## Verify rotation manually

For optional checks, install curl and jq. From the backend directory, keep the
startup variables exported. Seed synthetic records/keys only once on a fresh
example database; repeated seeding can conflict with existing sample data.

~~~bash
state=${DEMO_STATE_DIR:-"$PWD/artifacts/$DEMO_MODE"}
umask 077
api() {
  local route="$1"; shift
  curl -fsS --noproxy '*' --resolve "enterprise.localhost:$DEMO_API_PORT:127.0.0.1" \
    -w '%{stderr}HTTP %{http_code}\n' "$@" "http://enterprise.localhost:$DEMO_API_PORT$route"
}
api /readyz
printf 'X-Dev-Mode-Token: %s\n' "$(cat "$state/dev-mode-token")" |
  api /v1/dev/add-example-data -X POST -H @-
jq -Rn '{email:"user@walt.id",password:input}' < "$state/example-account-password" |
  api /auth/account/emailpass -H 'Content-Type: application/json' --data-binary @- |
  jq -er '.token | strings | select(length > 0) | "Authorization: Bearer " + .' > "$state/api-header"
api /v1/account/preferences -H @"$state/api-header" -H 'Content-Type: application/json' \
  -X PUT --data '{"timeZone":"Europe/Vienna","languagePreference":"EN"}'
api /v1/account/info -H @"$state/api-header" | jq -er '.accountPreferences.timeZone'
rotation_since=$(date -u +%Y-%m-%dT%H:%M:%SZ)
docker inspect --format 'PID={{.State.Pid}} started={{.State.StartedAt}} restarts={{.RestartCount}}' "$(docker compose ps -q api)"
~~~

Expect HTTP `200` throughout and the saved value `Europe/Vienna`. For **static**
mode, force rotation with the local operator identity (the API token is read-only):

~~~bash
docker compose exec -T vault sh -ec '
  export VAULT_TOKEN="$(cat /run/secrets/vault-root-token)"
  vault write -f database/rotate-role/waltid-static >/dev/null'
~~~

For **dynamic** mode, wait for a new login. Check
`docker compose logs --since "$rotation_since" --tail=100 api` for
`Rotated PostgreSQL credentials from Vault (STATIC)` or the matching backend/mode.
Repeat the GET, then the PUT with `timeZone` changed to `UTC` and another GET;
expect HTTP `200` and `UTC`. Repeat the container inspection and compare PID,
start time and restart count. This checks authenticated account persistence
through rotation, without inspecting database passwords or creating a superadmin.

## Local Vault token lifetime

The scoped API token lasts four hours without renewal. Expiry stops refresh and
can revoke dynamic child leases. With the same Vault/database still running and
the same startup variables exported, replace an expired token from the backend directory:

~~~bash
docker compose run --rm --no-deps vault-init
~~~

Check recovery in the API logs and repeat an authenticated read. Production token
authentication and renewal belong to an external issuer.

## Deployment guidance

The configurations use local development licensing and Vault development mode.
Production Vault authentication, token renewal and TLS configuration belong to
the deployment. Deployment guidance is available in the
[Enterprise quickstart guide preview](https://github.com/walt-id/waltid-enterprise-quickstart/blob/codex/vault-database-credentials/VAULT-DATABASES.md)
and the
[Vault credential runbook preview](https://github.com/walt-id/waltid-docs/blob/codex/vault-database-credentials/src/content/3.enterprise-stack/3.setup/2.deployment/7.vault-database-credentials.md).
These are prerelease previews. Released documentation and stable Quickstart links
will replace them when the feature is published.
