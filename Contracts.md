# Contracts

Contracts replace the old in-person ULA flow. A contract is a versioned template filled for a signer, emailed as a public signing link, signed on the customer's own device (or on a staff device when assisted), frozen to a signed PDF and emailed to the signer and the requester.

`/ula` and `/ula/*` redirect to `/contracts` and `/contracts/*`. Legacy ULA templates and signed records were copied into contract records when migration 0020 ran.

## Permissions

- `contracts.read` - view the contract list, contract details and PDFs, and preview templates.
- `contracts.write` - create and edit templates, request contracts, manage unsigned contracts, countersign and use on-device signing.
- `admin` means the role named `admin`, not merely a user with write permission.
- A requester, an admin, or a staff member listed as an **assistant** with current `contracts.write` may manage an unsigned contract: resend, remind, extend, void, manage assistants and create on-device links. Removing an assistant or revoking their write permission takes effect immediately, including revoking their on-device links.

## Templates

Templates are shared instance-wide and versioned. Open **Contracts -> Templates** (`/contracts/templates`).

| Field | Meaning |
|-------|---------|
| `name` | required, unique case-insensitively, up to 80 characters |
| `title` | optional document title printed under the reference |
| `body` | required Markdown subset, 20-20,000 characters, with exactly one signature block |
| `isDefault` | preselected on the request form; only one default |
| `emailSubject`, `emailIntro` | optional email overrides; merge fields are substituted |
| `reminderOffsets` | comma-separated offsets before expiry; default `1d, 4h, 1h, 30m` |
| `typedFields` | fields required from a typed signer; default `legalName`, `company`, `phone` |
| `countersignature` | require a countersignature before the contract is sent |
| `assistedCountersign` | allow the requester or assistant to countersign on the countersigner's behalf |

Saving an existing template bumps its version. Contracts already requested or signed keep their own frozen copy of the template body, settings and version. Deleting a template leaves contracts untouched.

### Markdown and blocks

Supported Markdown: headings (`#` to `###`), paragraphs, bold, italic, code, links, bullet and numbered lists, blockquotes and horizontal rules. Inline HTML is escaped.

Directives occupy their own line:

| Directive | Result |
|-----------|--------|
| `:::issuer` | issuing company, issuer name and letterhead contact snapshot |
| `:::signer` | signer details |
| `:::booking` | booking snapshot; omitted when no booking is attached |
| `:::items` | equipment table; optional `columns=tag,description,kind,quantity,owner` |
| `:::signature` | customer signature panel plus countersignature panel when required |
| `:::pagebreak` | page break |
| `:::callout text` | highlighted note paragraph |

### Merge fields

`{{reference}}`, `{{title}}`, `{{dateIssued}}`, `{{expiryDate}}`, `{{issuerName}}`, `{{issuerCompany}}`, `{{signerName}}`, `{{signerEmail}}`, `{{signerCompany}}`, `{{signerPhone}}`, `{{signerContact}}`, `{{itemCount}}`, `{{bookingReference}}`, `{{bookingTitle}}`.

Legacy aliases remain: `{{company}}`, `{{signer}}`, `{{contact}}`, `{{date}}`, `{{hire}}`. Unknown fields are refused when saving a template. The editor has a live preview.

## Requesting a contract

**New contract** (`/contracts/new`) asks for:

- `templateId` and `issuerCompanyId` - the issuing company letterhead (name, contact details, timezone, logo) is snapshotted at request time and is always required;
- `issuerName` - the person issuing it;
- `signerEmail` - required; signer name, company and phone are optional;
- `expiryDate` - always required and must be in the future. The form defaults it to 14 days ahead.

### Booking equipment

Select a booking to pull its allocated equipment and remaining requested lines into the contract. Items are optional and can be ticked individually. Items owned by another company do not block the request: the contract records a mixed-company warning naming the owner, shown on the detail page and stored in the activity log, and the issuer sees the warning rather than being restricted.

### Countersignature

Countersigning can be overridden per request: use the template default, require it, or not require it. When required:

- the countersigner defaults to the requester;
- the contract waits in `awaiting_countersign` and is **never emailed to the signer** until the designated countersigner completes the countersign form;
- if the template allows assisted countersigning, the requester or an assistant may countersign for the designated person, and the record shows who assisted.

### Assistants

Assistants are chosen from active staff with `contracts.write`. They may manage the contract until it is signed, declined, expired or voided.

### Lifecycle states

`draft` -> `awaiting_countersign` -> `sent` -> `viewed` -> `signed`, plus `declined`, `expired` and `voided`.

A contract is sent when there is no countersignature or the countersignature is complete. **Extend** moves the expiry date, extends active signing tokens and reschedules pending reminders. **Void** stops reminders and revokes every link. **Resend** sends a fresh link.

## Signing

The signing email sends a random 256-bit token; only its SHA-256 hash is stored. The link is `/sign/<token>` and is valid until the contract expires. Opening it marks `sent` -> `viewed`; the first view is recorded in the timeline and **not** emailed.

The signing page lives outside the app shell for the customer.

- **Drawn signature** is normally the customer's method. The page captures an opaque PNG from the signature canvas, validated as a real PNG before storage.
- **Typed signature** requires the template's configured fields (falling back to full legal name, company and phone) plus a 6-digit verification code emailed to the signer. The code is stored hashed, expires after 10 minutes and allows 5 attempts. The signature records when the email was verified.
- The signature always records name, method, timestamp, IP address and user agent, and an explicit consent tick.
- **Decline** - the signer may decline with an optional reason; the requester is alerted by email.

### On-device assisted signing

The requester, an admin or a listed assistant can use **Sign on device** (`POST /contracts/:id/sign-on-device`) to obtain a 30-minute `assist` token and open the signing page on a staff device. The customer still draws or types their own signature; the signature and PDF record `assistedBy`. A typed assist signature still requires the template's typed fields but skips the emailed verification code because the customer is present with staff. Removing the assistant or their write permission invalidates their assist links immediately.

On-device signing is intended as a staff fallback, not the primary route. The customer's own device with the emailed link is the main path.

## Reminders and expiry

The template's reminder offsets create reminder rows due at `expiry - offset`; the default is 1 day, 4 hours, 1 hour and 30 minutes before expiry. A background tick runs every minute. Each due reminder is claimed atomically (`pending` -> `sending`), so repeated ticks never duplicate one. A due reminder sends the signer a fresh link email and copies the requester.

**Manual reminders** are available while the contract is unsigned, with a 5-minute debounce.

Signing, declining, voiding or expiry cancels pending reminders. Overdue contracts become `expired`, the requester is emailed, and the signing token expires with the contract.

## Signed PDF and email outbox

On signature the contract renders one PDF and stores it with its SHA-256 in the contract record. That frozen PDF is served by authenticated `GET /contracts/:id/pdf` and by the signer's read-only `/sign/<token>/pdf` link. It contains the template document with the snapshotted issuer letterhead and logo (PNG/JPEG; SVG falls back to text letterhead), signature panel(s) with drawn images or typed proof, and a completion certificate page with the activity timeline.

Every outbound email is recorded in the contract's outbox with kind, recipient, subject, status, attempts and error. Bodies never store raw signing links or verification codes in the log; the real message carries the live link. Signed copies with the PDF attachment go to **both the signer and the requester**. The requester also receives decline, expiry, reminder and delivery-failure alerts. Failed non-OTP emails can be retried from the contract page with a fresh link.

## Contract page actions

While unsigned, the detail page offers:

- **Resend**, **Manual reminder**, **Extend expiry**, **Sign on device**, **Manage assistants**, **Void**;
- **Countersign** when a countersignature is required;
- retry the failed outbox emails.

The page shows the rendered document, the frozen signed PDF download, reminders, outbox and the activity timeline. The signed PDF hash is shown on the detail page.

## Limits

- No headless-browser PDF rendering; the PDF uses the shared dependency-free writer.
- Templates are versioned on the record but there is no separate template history table.
- Reminder timing is relative to the expiry timestamp; per-template offsets are edited as text.
- The signed PDF certificate does not print its own hash line (the hash is computed from those bytes).
