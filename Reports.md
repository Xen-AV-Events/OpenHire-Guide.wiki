# Reports

Reports print the collections you manage as PDFs. Everything under `/reports` needs `reports.read`.

## What is available

`GET /reports` lists every report with a short description and a total. Each entry opens `/reports/<key>`, a preview of the columns and active filters, with **Download PDF** and a link back to the live list.

Report keys:

| Key | What it lists |
|-----|---------------|
| `assets` | Assets with model, location, status and PAT dates |
| `asset-models` | Models with category, manufacturer and unit counts |
| `categories` | Categories |
| `manufacturers` | Manufacturers |
| `locations` | Locations |
| `bundles` | Bundles with line counts and descriptions |
| `cables` | Cable tags |
| `cable-types` | Cable types |
| `cable-batches` | Cable intake batches |
| `cases` | Flight cases |
| `case-types` | Case types |
| `bookings` | Bookings grouped by stage |
| `projects` | Projects |
| `vehicles` | Vehicles |
| `racks` | Racks with width, rows, contents, location, case and status |

The PDF URL is `GET /reports/<key>/export.pdf`, accepting the same query keys as the list screens: `q`, `status`, `category`, `location`, `type`, `caseType`, and `stage`, `kind` and `project` on the bookings, projects and vehicles reports. A **Download PDF** action beside a screen's filters prints exactly the rows you are looking at. Actions appear only when the account holds `reports.read`.

## Per-record PDFs

- **Per rack** - `GET /reports/racks/:id/export.pdf` prints one row per rack row with **Front** and **Rear** contents, marking continued spans, separate rear spans and empty rows, plus rack notes. Linked from the rack page as **Download rack PDF**.
- **Per bundle** - `GET /reports/bundles/:id/export.pdf` prints a packing checklist: one row per bundle line (Item, Kind, Qty - models, specific assets, cables and racks), the description, line and unit totals, and a sign-off line. Linked from the bundle page as **Download bundle PDF**.
- **Per invoice** - `GET /invoices/:id/pdf` (see [Invoices](Invoices)).
- **Per purchase order** - `GET /purchase-orders/:id/pdf` (see [Suppliers and purchase orders](Suppliers-and-Purchase-Orders)).
- **Per contract** - `GET /contracts/:id/pdf` (see [Contracts](Contracts)), with the frozen signed PDF.

## Look and feel

PDFs share one layout: the letterhead from `BrandingResolver` on the first page (the owning or issuing company for item and commercial documents, the instance letterhead for list reports), a running header afterwards, repeated table headings across page breaks and a `Page N` footer. Reports are greyscale; the accent colour is not used inside printed documents. Every logo is drawn only if it is a PNG or JPEG the writer can read; an SVG logo is skipped and text branding stands in.

## Current limits

- Bookings are grouped by stage in the report; project and vehicle reports carry their own filters.
- There are no list reports yet for invoices, purchase orders, teams, contracts or event files; those have their own per-record PDFs where listed above.
- No CSV export for bookings, projects or vehicles.
