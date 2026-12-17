# MongoDB credentials from Vault

This Compose configuration connects the Enterprise API to an authenticated MongoDB
8.0 replica set using Vault's MongoDB database plugin. Follow the
[local setup](../README.md#local-setup) to build the development distribution and
export `ENTERPRISE_SOURCE_DIR`.

From the examples repository root:

~~~bash
export DEMO_MODE=dynamic
export DEMO_API_PORT=${DEMO_API_PORT:-17503}
./vault-database-credentials/prepare.sh mongodb "$DEMO_MODE"
cd vault-database-credentials/mongodb-vault
docker compose up -d
~~~

Select `DEMO_MODE=static` to use the existing `waltid_static` MongoDB account with
a Vault-managed password. The static password rotates hourly and the API polls
Vault every two seconds. The dynamic configuration issues users with 50-second
leases. The API obtains replacement credentials before expiry.

The default loopback ports are `17503` for the API, `27029` for MongoDB and
`18203` for Vault. Override `DEMO_API_PORT`, `DEMO_MONGO_PORT` and
`DEMO_VAULT_PORT` when another configuration uses those ports. The replica set
advertises `mongo:27017` inside Compose. The API shares Vault's network namespace
to access Vault over loopback HTTP.

Run `docker compose down --volumes` from the same directory to remove the local
containers and database volumes.

Follow [manual verification](../README.md#verify-rotation-manually) to seed a
synthetic account, authenticate, and read/write through a rotation. It includes
the operator command to trigger a static rotation. The local scoped Vault token
lasts four hours; see [token recovery](../README.md#local-vault-token-lifetime).

## Database and Vault setup

`init-mongo.js` initializes the replica set and creates the Vault user-management
account. The static and leased users are stored in `admin` and have `readWrite`
access to `waltid-enterprise`, where the API runs its startup migrations.
`mongodb.vault.authSource` selects the authentication database, while
`mongodb.database` selects the application database.

The API's Vault token can read only its selected database credential endpoint.
The API loads the token file on every Vault request. Deployed instances supply
and refresh that file using their chosen Vault authentication mechanism.

Superseded clients can drain operations and sessions until the earlier of
`maxDrainSeconds` (default 30) and dynamic lease expiry. Active subscriptions fail
and the old client closes at that deadline.

For a planned Vault token rollover, first confirm that every API replica has
activated credentials issued through the new token. Keep the old token valid
until operations and transactions using the old client finish or reach the
earlier of their drain deadline and lease expiry. Then revoke the old token.
Emergency revocation can interrupt that work immediately.
