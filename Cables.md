# Cables

Cables are tracked as individual tag records generated from intake batches. Viewing needs `assets.read`; intake, edits, Missing and Found and deletion need `assets.write`.

## Cable types

**Cable types** (`/cables/types`) have a readable display name (for example `3 Pin - 5 Pin DMX`), a short unique code (`DMX`, `XLR`, `PWR`, `CAT`, `HDMI`, `SDI`, and so on) and an optional description. Codes are unique case-insensitively. The display name is what operators read in lists, selectors and compatibility pickers; the code is what forms part of tags and batch codes.

Migration 13 backfilled existing types with their code as the display name; you can rename them from the type editor.

## Batch intake

Open **Cables -> Batches** (`/cables/batches`) and **Add batch** (`/cables/batches/new`). One batch creates one cable record per unit, in one transaction:

| Field | Rule |
|-------|------|
| Cable type | Required, must exist |
| Length | Required value and unit (`m`, `cm`, `mm`), stored in millimetres |
| Quantity | Whole number 1-1000 |
| Order date | Required `YYYY-MM-DD` |
| Supplier or source | Required, 2-160 characters |
| Connector A/B, colour | Optional text |
| Manufacturer | Optional catalog manufacturer |
| Unit cost | Optional decimal amount, stored in integer cents |
| PO / invoice reference | Optional text |
| Role and endpoints | Copied onto every generated cable; default role is `straight` |
| Notes | Optional free text |

A bad value rejects the whole batch; a partial intake cannot happen. Quantities are bounded at 1-1000 per batch and lengths at 1-100000 mm.

## Tags and roles

Tags follow `CBL-<TYPE>-<LENGTH>-<ID>`, for example `CBL-DMX-5M-001`.

- `<TYPE>` is the upper-cased type code, not the display name.
- `<LENGTH>` is the normalised label: `5000` mm prints `5M`, `500` mm prints `0.5M`, smaller values print as `5MM`.
- `<ID>` is a zero-padded sequence scoped to the type and length, not the role. The same `CBL-DMX-5M-` sequence continues across straight, adapter and breakout batches, and widens past 999.

Tags are never reused. Retiring or losing a cable does not release its number. Batch codes follow `BAT-<TYPE>-<YYYYMMDD>-<ID>`.

### Adapters, breakouts and converters

A cable record has a role: **straight**, **adapter**, **breakout**, **splitter** or **converter**. Direction is **bidirectional**, **A to B** or **B to A**. Endpoints are free text (`3.5mm TRS male`, `XLR 3-pin female`) and the B-side count (1-16) describes fan-outs. The generated label joins the endpoints with an arrow and appends the count, for example `3.5mm jack -> Dual XLR x2`. With no endpoints the label falls back to `<TYPE> <LENGTH>`. The tag page edits role, direction, endpoints, count, location and notes; each save writes a `cable.metadata` event and audit row.

## Status and counts

Statuses are **Available**, **Out**, **Missing** and **Retired**. Bookings allocate the `Out` state; `Retired` reserves a cable from service. Counts are always derived from stored status, grouped by type, length and role, and each count row drills into `/cables/tags` with that type, length and role selected.

## Missing and Found

From a tag page:

- **Missing** (`POST /cables/tags/:tag/missing`) requires a note of 2-500 characters, moves the cable to `Missing`, keeps its last location and appends a `cable.missing` event.
- **Found** (`POST /cables/tags/:tag/found`) is valid only from `Missing`, requires a note and restores `Available`. It can move the cable to a chosen location; if none is chosen the previous location stays. It appends a `cable.found` event.

Both write audit rows.

## Deletion

- **Delete a cable** from its record page by typing its exact tag.
- **Delete a batch** from its page by typing its exact batch code. Batch deletion removes the batch and every cable in it, including their event history, in one transaction.

Comparison is case-insensitive; a mismatch returns a validation error on the confirm field and deletes nothing. Both actions write an audit row. Deletion cannot be undone and tags are never reused.

## CSV export

`GET /cables/export.csv` accepts the same filters as `/cables/tags` and exports the tag list fields: Tag, Type name, Type code, Length, Role, Direction, Endpoint A, Endpoint B, B side count, Status, Location, Supplier, Order date, Notes. Batch cost, PO and invoice fields stay on the batch page.

## Labels

Each cable batch page and row links to **Print labels** / **Labels** (`/labels/print?kind=cable&batch=<id>`). Every cable in the batch arrives already ticked; a batch larger than the 500-label PDF limit ticks the first 500 and says so. No public QR code is issued until the PDF is rendered.

## Purchase orders

Receiving a cable line on a [purchase order](Suppliers-and-Purchase-Orders) opens the batch intake form pre-filled with the cable type, length, quantity, supplier, PO reference, order date, unit cost and notes. Saving stores the supplier and purchase order links, and the batch page shows the linked purchase order number. Manual batches and older batches leave those links empty.

## Limits

- There is no currency setting; unit cost is a plain decimal amount.
- Cable bundle lines are type-and-length lines only; a specific cable cannot be added to a bundle on its own.
- Cable photos and QR codes use the labels/QR modules rather than a cable-specific upload.
