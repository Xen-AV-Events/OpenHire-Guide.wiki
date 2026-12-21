# OpenHire

OpenHire is self-hosted software for dry-hire and event equipment: the catalogue, cables, flight cases, bookings, scanning, labels, contracts, budgets and lightweight commercial records in one dark web application.

It is the software name, not your business name. Company names, logos, contact details, return instructions, colours and document letterheads come from the database and are managed in the instance itself.

> **New to OpenHire?** Install and configure an instance first, then read [Your first week](Your-First-Week).

## Guide map

### Getting started

- [Install and first run](Install-and-First-Run): prerequisites, configuration, database, setup wizard and terminal setup
- [Your first week](Your-First-Week): a practical path from setup to the first booking and return
- [Updating and backups](Updating-and-Backups): back up, update, migrate and restore an instance

### Working in OpenHire

- [Catalog and assets](Catalog-and-Assets): categories, models, manufacturers, serialised assets, PAT, children, locations and bundles
- [Cables](Cables): cable types, batch intake, tags, adapters, Missing and Found, deletion and CSV export
- [Flight cases](Flight-Cases): case types, compatibility warnings, contents, issues, moves and deleting cases
- [Racks](Racks): 19/10-inch builders, front and rear spans, racked assets, case assignment, labels and reports
- [Bookings and availability](Bookings-and-Availability): projects, vehicles, booking types, stages, lines, bundles and shortage checks
- [Prep, dispatch and returns](Prep-Dispatch-and-Returns): load out, pickup and delivery, vehicle dispatch, check-in outcomes and issues
- [Scanning and the phone app](Scanning-and-Phone-App): `/scan`, keyboard wedges, bulk check-in and `/scanner/` on a phone
- [QR codes and public pages](QR-Codes): what a scanned label shows to a visitor and to staff
- [Labels](Labels): label formats, templates, roll stock, 12 mm tape, cable flags and printing
- [Contracts](Contracts): shared templates, issuing companies, equipment items, signing, countersigning, reminders and signed PDFs
- [Teams and kit emails](Teams-and-Kit-Emails): event teams, subgroups, on-demand kit list email and the send log
- [Event files](Event-Files): per-event files, subgroup visibility, limits and version history
- [Invoices](Invoices): dry-hire invoice records, lines, tax, totals, statuses and PDFs
- [Suppliers and purchase orders](Suppliers-and-Purchase-Orders): supplier records, order lines and receiving into asset and cable intake
- [Reports](Reports): printable reports and their filters

### Administration and reference

- [Users, roles and permissions](Users-Roles-and-Permissions): sign-in, 2FA, accounts, roles and the permission table
- [Companies and branding](Companies-and-Branding): primary company, logo, favicon, contact details and instance settings
- [Settings reference](Settings-Reference): settings pages, upload limits, timezone, turnaround buffer and email
- [Configuration and database](Configuration-and-Database): environment variables, config file, SQLite and PostgreSQL
- [Troubleshooting](Troubleshooting): common setup, SMTP, upload, print and permission problems
- [Glossary](Glossary): the words used in the interface
- [FAQ](FAQ): short answers for operators and administrators
- [Development](Development): source layout, build, tests, migrations and documentation

## Two ways to install

- **Browser setup** - start the server and complete the first-run wizard at `/setup`. On first start the process prints a one-time setup token; unlock the wizard with it.
- **Terminal setup** - `npm run setup` asks the same questions and writes the same database state.

Both paths create the administrator, primary company, instance settings and delivery configuration. After setup, `/setup/*` is closed and the application is available.

## A five-minute sense of the app

1. Add a company and optional logo in **Companies**, then finish **Settings**.
2. Create categories, models and a few serialised assets in **Assets**.
3. Create a booking, add requested lines or apply a bundle, then move it through stages.
4. Allocate stock from **Load out** or `/scanner/` on a phone, dispatch, then check items in.
5. Print labels and QR codes so equipment, cables, cases and racks link back to their records.
6. Send a contract or kit email when the job needs it; create an invoice or purchase order without pretending this is an accounting package.

## Important boundaries

- OpenHire is operational software, not a ledger. Invoices have a manual Paid status and a simple tax rate; purchase orders are tracked, not paid automatically.
- Kit list emails are sent only when someone asks. Scanning never sends email.
- Labels and public QR pages never use a literal company name; if a company has no logo, the text branding or an initial stands in.
- Shortages and compatibility checks warn, they do not refuse a booking or stage change. Only invalid state combinations are blocked.
- The documented routes are all under the same server. An authenticated HTML browser gets redirects on validation errors; JSON clients get typed errors.
