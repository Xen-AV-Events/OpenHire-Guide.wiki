# Updating and backups

## Backups first

Backups are operator-managed files; OpenHire never uploads them anywhere.

### SQLite

Use SQLite's online backup API on the live connection - safe while the server is running and consistent. The helper lives in `src/db/backup.ts`:

- `backupSqlite(database, destination)` copies a file database and returns `{ path, pages }`.
- `backupDatabase(database, destination)` dispatches by dialect and rejects PostgreSQL with a pointer to `pg_dump`.

It refuses in-memory databases and a destination that resolves to the live database file, and creates the destination directory if missing. A cron-style call:

```ts
import { openDatabase } from "./db/index.js";
import { backupSqlite } from "./db/backup.js";
import { SqliteDatabase } from "./db/sqlite.js";

const database = openDatabase(config.database);
if (database instanceof SqliteDatabase) {
  const result = await backupSqlite(database, "backups/openhire-" + new Date().toISOString().replaceAll(":", "-") + ".sqlite");
  // result.path, result.pages
  await database.close();
}
```

For a manual backup, stop the server and copy the whole data directory (database, `config.json`, uploads) somewhere else. If the database file sits outside the data directory, copy it too.

### PostgreSQL

```bash
pg_dump --format=custom --file="openhire-2026-12-03.dump" "$OPENHIRE_DB_URL"
```

Restore into an empty database:

```bash
pg_restore --clean --if-exists --dbname="$OPENHIRE_DB_URL" "openhire-2026-12-03.dump"
```

### Restore check

After restoring, run `npm run migrate`; it must print `No pending migrations.`. Start the server and check `/healthz`.

## Updating an existing instance

Everything an instance owns at runtime is in the data directory (`data/` by default, or `OPENHIRE_DATA_DIR`): the SQLite database, `config.json`, uploaded logos and favicons, event files and logs. That directory is git-ignored and is never overwritten by an update.

```bash
# 1. Back up: stop the server and copy the whole data directory elsewhere.
#    If the database is outside it, copy that file or take a pg_dump too.

git fetch
git pull            # or update your checkout
npm install         # dependency changes only
npm run build       # rebuild dist/
npm run migrate     # apply new forward-only migrations
npm start
```

**Which files change:** built output and dependencies, not instance data. On a server that usually means replacing `package.json`, `package-lock.json`, `dist/` and `node_modules/`, plus changed files under `src/`, `scripts/`, `docs/`, `.github/`, `branding.forbidden.txt`, `eslint.config.js`, `tsconfig.json` and the root markdown files. Never copy over `data/`, and never reuse someone else's `config.json`.

Do **not** copy `node_modules/` between machines: `@node-rs/argon2` is a native module and must match the target operating system and CPU architecture. Run `npm install` on the server.

Migrations are additive and forward-only, so running `npm run migrate` twice is safe. A release may add new permissions to seeded roles; they are seeded idempotently at bootstrap, so existing role assignments pick them up on restart. Custom roles or hand-made grants may need the new permissions added.

### After an update

1. Sign in and check the **Home** page loads.
2. Check `/settings` and `/companies` look right (logo, favicon, accent colour).
3. Check **Reports** still print.
4. If the release adds a module, check its new navigation entries appear for your role.

## Moving to a new server

1. Back up the old server.
2. Install the same code version on the new server and run `npm install && npm run build`.
3. Copy the data directory (and the database if configured outside it) to the same relative location.
4. Run `npm run migrate`.
5. Start the server and check `/healthz`, then sign in.
