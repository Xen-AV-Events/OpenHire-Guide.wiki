# Companies and branding

OpenHire is the software name. Your company name, logo, colours and contact details live in the database and are set during setup and then managed in the instance.

## The resolver

One service, `BrandingResolver`, is the only reader of branding data. The interface, PDFs, emails, public QR pages and reports all take their branding from it. If branding is incomplete the interface shows a neutral placeholder. No source file contains a literal company name, and a branding check in CI fails on configured forbidden literals.

## What branding includes

| Item | Where it comes from |
|-----|---------------------|
| Company name, legal name | Company record |
| Logo (one per company) | Company record, stored file |
| Favicon | Company record, falling back to logo |
| Email, phone, address, website | Company record |
| Return instructions | Company record; shown on public QR pages |
| Accent colour | Instance setting, contrast-checked against dark surfaces |
| Label header text | Instance setting |
| Email signature | Instance setting |
| Footer credit "Powered by OpenHire" | Instance setting, optional |
| Timezone, public base URL, upload policy, turnaround buffer | Instance settings |

## Companies

**Companies** (`/companies`) requires `settings.manage`.

- One company is the **primary company** and supplies the default branding (`/companies/:id/primary`).
- You can create more companies, each with a name, legal name, contact email and phone, address, website, return instructions, and optionally its own logo and favicon.
- An asset, invoice, purchase order, case and rack can reference a company. Labels, public QR pages, invoices and purchase orders use the owning or issuing company's branding, not the primary company's.
- A company with no logo gets no logo in PDFs or labels and no mark on its public page rather than borrowing the primary company's logo.

### Logos and favicons

Upload from the company editor using a file picker; the browser sends base64 fields (`logoBase64`, `logoFilename`, or favicon equivalents), and the server checks the type and size again. Logos and favicons are capped at **1 MiB**.

Accepted formats: **SVG** (preferred), **PNG** and **JPEG**. SVG must be a complete `<svg>` document and is rejected if it contains scripts, event handler attributes, external references, `javascript:` URLs or embedded HTML.

Stored artwork is served with `Content-Disposition: inline`, `X-Content-Type-Options: nosniff` and a restrictive CSP. Company marks always render on a transparent background; do not add a white chip behind a logo.

`GET /branding/logo` and `GET /branding/favicon` serve the primary company's mark (favicon falls back to logo). `?company=<id>` previews another company's mark and requires `settings.manage`. `GET /favicon.ico` redirects there.

### Company accounts

Each company lists its linked accounts (`company_users`). See [Users, roles and permissions](Users-Roles-and-Permissions) for adding accounts, resetting passwords and removing them.

## Instance settings

**Settings** (`/settings`) requires `settings.manage` and covers timezone, public base URL, upload policy, turnaround buffer, accent colour, label header, email signature, the footer credit, the public QR "show hire" switch, SMTP values, the catalog PAT window and the tag format. The individual settings are described in [Settings reference](Settings-Reference).

## Multi-company notes

- A company's branding is used for its assets, cases, racks, invoices and purchase orders.
- Cables have no owning company and use the instance branding.
- Bookings do not carry a company; reports use the instance letterhead.
- Mixed-company equipment on a contract warns the issuer and is allowed; it is not blocked.

## Branding check for contributors

`npm run check:branding` scans `src`, `tests` and `scripts` for literals listed in `branding.forbidden.txt`, case-insensitively. Add real company names to that file before shipping an instance, and never add branding defaults to source.
