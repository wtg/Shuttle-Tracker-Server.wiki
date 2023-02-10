## SSH Connections
Our production server supports opening a remote shell over SSH. (You must be connected to the Rensselaer network, either directly or over the VPN.) You can sign in by running `ssh -p 2222 [username]@srv1.webtech.union.rpi.edu`, where `[username]` is your username for the production server as was configured by the server administrator. Conventionally, this is set to your RCS ID, but it’s possible for it to be something else. Remember that when using `scp` to transfer files, the port must be specified with `-P 2222` (note the use of an uppercase letter “P” instead of a lowercase letter “p”).

## Manual SQL Queries
1. Open an SSH connection to the production server.
2. Run `dokku postgres:enter shuttletracker_new`.
    - Replace `shuttletracker_new` with `shuttletracker_new_staging` for the staging environment.
3. Run `su postgres`.
4. Run `psql`.
5. Run `\c shuttletracker_new`.
    - Replace `shuttletracker_new` with `shuttletracker_new_staging` for the staging environment.
6. Run your manual SQL queries.

### Migration Versions
With the introduction of our in-house versioned migrator, you might occasionally need to add migration-version records manually on the production server, such as when you encounter a deployment error that complains that a particular versioned database table already exists. You can use following SQL query to do so:
```sql
INSERT INTO migrationversions VALUES ('[uuid]', '[schema-name]', [schema-version]);
```
- `[uuid]` is a universally unique identifier (UUID) that should be newly generated with the `uuidgen` shell utility for each new record.
- `[schema-name]` is the name of the relevant schema (`analyticsentries`, for example) exactly as is specified in the source code.
- `[schema-version]` is an unsigned integer that indicates the current schema version. Usually, if you’re manually creating a migration-version record, this should be the same schema version that’s specified in the source code.

Make sure to keep the semicolon!