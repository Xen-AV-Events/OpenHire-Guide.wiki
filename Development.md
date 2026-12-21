# Development

OpenHire is an open-source Node.js and TypeScript application built in vertical slices. Each slice is usable end to end. Read the root operating manual (`AGENTS.md`) and `README.md` before changing source.

## Requirements and commands

- Node.js 24 or newer (`engines >=24.0.0`)
- TypeScript strict, ESM
- Fastify 5, `node:sqlite` and optional `pg`, `@node-rs/argon2`
- Tests use `node:test`; integration tests use real SQLite

```bash
npm install
npm run build          # compile TypeScript into dist/
npm run dev            # watch mode
npm start              # run the compiled server
npm test               # unit and integration
npm run test:e2e       # start compiled server and hit /healthz
npm run lint
npm run check:branding # fails on configured forbidden literals
npm run migrate        # apply pending migrations
npm run setup          # interactive terminal setup
npm run ci             # the sequence CI runs
```

In restricted environments where test isolation cannot spawn child processes, run the test runner directly:

```bash
node --test --test-isolation=none dist/tests/unit dist/tests/integration
```

## Source layout

```
src/
  app/            bootstrap, config, http server, worker
  lib/            shared utilities (ids, time, errors, pagination, logging, PDF, QR, CSV)
  db/             adapters, migrations, query helpers
  modules/
    setup/ auth/ users/ branding/ companies/ catalog/ assets/ bundles/
    locations/ cables/ cases/ bookings/ availability/ scanning/
    qr/ labels/ contracts/ teams/ kitmail/ files/ invoices/ purchasing/
    racks/ reports/
  ui/             templates, components, styles, client scripts
tests/            unit, integration, e2e
docs/             design and module documentation
```

Each module has `routes`, `service`, `repo`, `schema` and tests. Modules talk to each other through services; repositories use the narrow `Database` port. The branding reader is `BrandingResolver` only; the interface and PDFs accept a resolved branding object and fall back to the neutral placeholder.

## Conventions

- Validate all input at the route boundary and reject unknown fields.
- Typed application errors; never leak internals. Validation errors carry a field name.
- Migrations are forward-only and numbered; never edit an applied migration. Add a new one and register it.
- UTC at rest, instance timezone at display. Date windows are half-open `[start, end)`.
- Human-facing identifiers (tags, codes, booking numbers) are separate unique columns; tags/codes are never reused.
- Soft-delete assets and bookings; hard-delete only drafts and temporary records after typed confirmation where offered.
- Every state change on assets, cables, cases, bookings, racks and contracts writes an event and audit row.
- UI copy is plain, concise and emoji-free.
- Docs change in the same commit as behaviour.
- Never add a literal company name or default branding to source; extend `branding.forbidden.txt` instead.

## UI approach

One dark shell renders every signed-in page; public pages share the visual language. Navigation is grouped into permission-filtered categories defined once in `src/ui/shell.ts`. Pages use shared templates (`pageHead`, `notice`, `toast`, `badge`, `detailList`, `emptyState`, `hidden`) and form helpers (`textField`, `selectField`, `textArea`, `checkbox`, `checkboxGroup`, `dateField`). Checkboxes post a hidden `0` before the `1`; parsers use `lastFormValue` / `readBooleanField` so a ticked box reads as true.

List state lives in the URL and is parsed against a whitelist; search, filter, sort and paging run in SQL. HTML validation errors redirect with `303` to `?error=&field=`; JSON callers get typed errors. CSRF is required on every state-changing route.

## Testing

- Unit tests: pure parsing, geometry, PDF, QR, label layout, template rendering, schema bounds.
- Integration tests: real SQLite database, real Fastify server, sign in through the session flow, post browser-shaped forms (including repeated checkbox keys) and read the resulting pages and database.
- E2E: start the compiled server and hit `/healthz`.
- Run `npm run ci` before proposing a change; it is the same sequence CI runs.

## Adding a module checklist

1. Migration file in `src/db/migrations/000N_name.ts`, registered in `index.ts`, with migration tests updated.
2. `schema.ts`, `repo.ts`, `service.ts`, `routes.ts` under `src/modules/<name>/`.
3. Templates under `src/ui/templates/` and navigation in `src/ui/shell.ts` (permission-filtered category).
4. Permissions in `src/modules/auth/service.ts` if the module needs new keys.
5. Tests: unit parsing/rendering, integration end to end, and the acceptance criteria from the functional spec.
6. Documentation in `docs/` (and this wiki) in the same change.

## Documentation map

The repository `docs/` folder is the detailed reference; each wiki page summarises it:

| Topic | Repository document |
|-------|---------------------|
| Functional spec | `docs/FEATURES_SPEC.md` |
| Branding and UX | `docs/INSTANCE_BRANDING_AND_UX.md` |
| Workflow model | `docs/CURRENT_RMS_WORKFLOWS.md` |
| Setup | `docs/SETUP.md` |
| Auth and RBAC | `docs/AUTH.md` |
| Configuration | `docs/CONFIGURATION.md` |
| Database | `docs/DATABASE.md` |
| Backups | `docs/BACKUP.md` |
| Catalog | `docs/CATALOG.md` |
| Cables | `docs/CABLES.md` |
| Cases | `docs/CASES.md` |
| Racks | `docs/RACKS.md` |
| Bookings | `docs/BOOKINGS.md` |
| QR | `docs/QR.md` |
| Labels | `docs/LABELS.md` and `docs/LABEL_LAYOUT_SPEC.md` |
| Contracts | `docs/CONTRACTS.md` |
| Teams | `docs/TEAMS.md` |
| Files | `docs/FILES.md` |
| Invoices | `docs/INVOICES.md` |
| Purchasing | `docs/PURCHASING.md` |
| UI | `docs/UI.md` |

## Contributing

Plan first, implement in small changes, test unit and integration plus the e2e happy path, verify acceptance criteria, and update the handoff section of `AGENTS.md`. Keep the runtime small: one web process, at most one lightweight worker, bounded uploads, no headless-browser PDF rendering.
