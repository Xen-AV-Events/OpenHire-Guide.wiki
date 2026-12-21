# Settings reference

Most settings live on **Settings** (`/settings`) and **Catalog settings** (`/catalog/settings`). Both are protected by permissions: instance settings need `settings.manage`; catalog settings need `assets.read` to view and `assets.write` to change.

## Instance settings (`/settings`)

| Setting | Used for | Notes |
|---------|----------|-------|
| Timezone | Calendar dates and displayed times | IANA timezone, for example `Europe/London` |
| Public base URL | QR payload URLs, signing and reset links in emails | Absolute URL; falls back to the request origin when unset |
| Upload max size | Per-file cap for event files and photos | Stored as `upload_max_bytes` |
| Allowed file types | Event file extensions | Default `png`, `jpg`, `jpeg`, `svg`, `pdf`; 1-20 letters/digits extensions |
| Turnaround buffer | Default buffer between bookings in minutes | Booking-level overrides exist |
| Accent colour | Links, primary buttons, brand mark, focus rings, selected nav entry | Hex colour; checked for contrast against dark surfaces |
| Label header text | Short label header line where used | Plain text |
| Email signature | Appended to system emails | Plain text |
| Footer credit | Show "Powered by OpenHire" | Can be turned off |
| Public QR show hire | Show the active hire name on public QR pages | Only when the item is out; default off |
| SMTP | Password reset, contracts, kit emails | Host, port, TLS, user, password, From address. A test send is available |

SMTP values saved during setup apply immediately after completion; editing the config file outside setup requires a restart. Secrets in config live in the config file or environment only, never in the database.

## Catalog settings (`/catalog/settings`)

| Setting | Notes |
|---------|-------|
| PAT due-soon window | Days before a next-due date that count as `Due Soon` (0-3650, default 30). Expired or failed PAT always warns and never blocks. |
| Automatic asset tag format | `hex`, `base32` (letters and digits without I, L, O, U) or `numeric` |
| Automatic asset tag length | 4, 5, 6 or 8 characters |
| Sample tag | Shows what the next allocated tag would look like |

The default pattern is `AST-{code}`. `{seq}` and `{seq:n}` remain available for readable counters. Changing the format affects future tags only.

## Setup-time values

Setup also asks for the initial administrator, primary company details and the core settings above. See [Install and first run](Install-and-First-Run).

## File and upload limits in one place

| Limit | Value |
|-------|-------|
| Company logo and favicon | 1 MiB, SVG/PNG/JPEG |
| Asset and model photos | 5 MiB, PNG/JPEG/WebP; route body 8 MiB |
| Event file per file | Instance `upload_max_bytes`; route body 32 MiB |
| Event file per event | Twice the per-file cap, current versions only |
| Public codes / label PDF | Up to 500 labels per print run |
| List page size | Default 25, maximum 200 |
