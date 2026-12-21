# Labels

Label templates turn selected assets, cables, flight cases or racks into a printable PDF of QR labels. The PDF is generated on the server without a browser. Viewing needs `assets.read`; templates and printing need `assets.write` for template edits, and `assets.read` for print runs.

## Templates

Open **Inventory -> Labels** (`/labels`) to list templates; **New template** opens the editor. A template holds:

| Field | Meaning |
|-------|---------|
| `name` | up to 80 characters |
| `entityType` | `asset`, `cable`, `case`, `rack` or `any` |
| `labelType` | `detailed`, `simple`, `cable_flag` or `pat` |
| `heightMm` | label stock height, 12-320 mm |
| `marginMm` | blank space around the print, 0-10 mm |
| `diameterMm` | cable diameter a flag folds around, 1-100 mm; geometry only, never printed |
| `fields` | ticked fields, printed one per row in the order chosen |
| `customText` | an extra line of up to 60 characters when `customText` is a ticked field |
| `widthMm`, `columns`, `rows` | a sheet template's cell and grid (ignored on roll stock) |
| `pageWidthMm`, `pageHeightMm` | a sheet template's paper, 20-1000 mm |
| `showLogo` | the owning company's logo square at one end |
| `showQr` | the item's QR code square at the other end |
| `isDefault` | the template used when none is chosen; one per entity type |

The editor holds the preset picker, millimetre dimensions, grid and content switches; choosing a preset fills the fields and **Custom** lets you type them. Presets include the label-itself paper preset for roll stock.

### Width and height

- **Height comes from the template.** Label stock is bought in heights; the admin picks one.
- **Width is computed from the data.** A roll label is as wide as its content needs, so no value is ever cut or joined. A longer asset tag makes a wider label; a shorter one makes a narrower label.
- For a **sheet** template, the grid fixes the cell width and an over-long value is truncated with an ellipsis.

### Fields

Only static properties are offered, because a label outlives any status or location printed on it:

| Field | Assets | Cables | Cases | Racks |
|-------|--------|--------|-------|-------|
| `tag` | asset tag | cable tag | case code | rack code |
| `model` | model | cable label | case name | rack name |
| `manufacturer` | yes | | | |
| `category` | category | cable type | | |
| `serial` | yes | | | |
| `supplier` | yes | yes | | |
| `cableType`, `length`, `role`, `endpoints`, `batch` | | yes | | |
| `patResult`, `patLastTested`, `patNextDue`, `patOperator` | yes | | | |
| `customText` | template line | template line | template line | template line |

Deliberately not printable: PAT status, asset status, quantity, notes, current location, custodian, company, purchase date, purchase cost and booking details. A ticked field with no value on a particular item is skipped and takes no row, so a serial-less asset does not waste height. `tag` and `model` print in bold.

## Label formats

- **detailed** - logo, text block and QR side by side across the printable height.
- **pat** - the same arrangement for PAT fields.
- **simple** - one centred QR square and nothing else.
- **cable_flag** - a QR at each end, a fold gap in the middle sized to the cable diameter, rows on both faces, and three fold ticks (both edges of the gap and its centre). The diameter is never printed as a number.

### Geometry in brief

```
inset           = min(marginMm, height / 4)
printableHeight = height - inset * 2
logo / QR side  = printableHeight
rowHeight       = printableHeight / rows.length
```

Rows are evenly distributed from top to bottom and each row's ink is centred in its slice so it never touches a neighbour or the paper edge. The font size follows the row height (`rowHeight / 1.3`, clamped), so fewer fields means bigger type. Every figure is cut to a tenth of a point, never rounded up.

### Tape down to 12 mm

12 mm is the narrowest tape stock. `simple` is one QR square and prints at any scannable height; `cable_flag` uses both faces of the fold and still prints readable type at 12 mm. `detailed` and `pat` stack a logo, QR and text side by side and below the 16 mm threshold (measured inside the margin) the type would fall below the 5 pt floor, so the editor refuses that pairing and names the two formats that do fit. The margin counts against the height: 20 mm stock accepts `detailed` with a 2 mm margin and refuses it with 2.5 mm.

## Printing

- **Print from an item page** - the **Print label** action on an asset, cable tag, flight case or rack page links to `/labels/print?kind=<kind>&id=<id>`. That item is listed first and already ticked; an unresolvable id shows *That item no longer exists*. Describing the item never issues a public code.
- **Print from a cable batch** - the batch page's **Print labels** and the batch list's **Labels** link to `/labels/print?kind=cable&batch=<id>`. Every cable arrives ticked, up to the 500-label PDF limit (the rest are noted and unticked). An unknown batch says *That cable batch no longer exists*.
- **Print from the print page** - `/labels/print` lets you choose a template and tick items from the first 100 per kind, or search them.

`POST /labels/print` renders the PDF inline (`application/pdf`) and issues public QR codes only at that moment. Items listed in the picker do not get codes until printed. The print body repeats `items`, each `asset:<id>`, `cable:<id>`, `case:<id>` or `rack:<id>`.

## Branding and page size

Each label carries the logo of the company that owns its item (asset, case or rack company). A cable has no owning company, so it uses the instance branding and primary mark. A company with no logo prints with no logo square rather than borrowing another company's. A mixed print run puts the right mark on each page. Only PNG and JPEG logos are drawn in a PDF; an SVG logo is skipped and the label prints without a mark.

- **Roll template** - the page is the label: as tall as `heightMm` and as wide as its content. A PDF has one page size, so a run is as wide as its widest label and narrower labels are centred.
- **Sheet template** - the page is the paper the admin set; the grid is centred on it. A grid that cannot fit the paper is refused when saving.
- A hairline border shows the cut line on plain paper and vanishes on die-cut stock.

## Limits

- Sheet stock keeps the old fixed-cell scaled path; the block layout targets roll stock.
- Printing renders inline in the request; a few hundred labels are fine, thousands belong to a background worker (not built).
- There is no browser preview of a label; the print route streams the PDF.
- Label templates are not versioned.
- Printing a label does not reserve or allocate the item; it only issues a public code.
