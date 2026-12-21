# Racks

The rack builder manages rackmount equipment in 10-inch or 19-inch racks. It is behind the same catalogue permissions as the rest of inventory: `assets.read` to view, `assets.write` to change.

## Building a rack

Open **Inventory -> Racks** (`/racks`). A rack has:

- a code - allocated automatically as `RACK-0001` or typed (upper-cased and unique case-insensitively);
- a width: 10 or 19 inch;
- a row count from 1 to 100, numbered top to bottom from row 1;
- an owning company;
- an optional location and optional **flight case**.

The rack page shows a builder grid with one row per rack row, plus the item list with move and remove actions. The add form defaults the front row to the first free row.

### Items and spans

A rack item is either a **rackmount asset** or a **custom item** such as "Patch bay", "Blank panel" or "Power strip". A custom item has a name and optional notes; custom names are unique within the rack.

An item occupies one or more **front** rows and may also record a **rear** row and span. Front and rear spans must fit inside the rack and must not overlap another item on the same face. Rack items can be moved to another row or removed.

### Choosing an asset

Adding an asset uses a server-paged search on the rack page: it lists rackable assets (root assets that are not Retired, Missing or already racked), filters by tag, model, manufacturer or serial, and pages 25 at a time with the same `q` and `page` query keys. Selecting a result fills a hidden field and shows a removable chip.

### Shrinking a rack

You can change the row count on the edit page. Shrinking below an occupied row is refused and names the item that must be moved or removed first.

## Racked status

Putting an asset in a rack changes its status to **Racked**; removing it restores **Available**. Both changes write an asset status event with the rack reason, a rack event and an audit row.

While an asset is Racked:

- it appears as Racked on the asset list, detail page and reports, and is excluded from available counts, booking allocation candidates and the availability engine;
- it cannot be deleted or have its status changed on the asset editor, or by booking dispatch or check-in, until it is removed from the rack; other editable details can still be saved;
- a child asset cannot be racked separately; it follows its parent;
- Retired and Missing assets cannot be racked;
- an asset that is Out, Reserved, In Prep or Maintenance can be racked, and the page warns that its prior status changed.

## Case assignment

A rack may be assigned to a flight case from the rack page or rack form. The case page lists its assigned racks with links back. If the case is deleted, the rack's case link is cleared and the rack and contents stay.

## Labels and public QR

`rack` is a QR entity type and a label template type. A rack label prints its code, its name and optional template custom text. Start a print run from the rack page or the rack list (`/labels/print?kind=rack`, optionally with `id=<rackId>` to pre-tick one rack). Printing issues the rack's public code; its public page shows the rack name, the owning company's letterhead and return instructions, and a signed-in user can open `/racks/<id>`.

## Reports

- **All racks** - `/reports/racks` and `/reports/racks/export.pdf` list racks with width, rows, used rows, contents, location, case and status, filtering on the list's `q` and `status`.
- **Per rack** - `/reports/racks/:id/export.pdf` prints one table row per rack row (1 to the rack's row count) with **Front** and **Rear** contents: multi-row items say *(continued)* on covered rows, separate rear spans show on their own rows, a missing rear span mirrors the front, and untouched rows say **Empty**. The rack page links to it as **Download rack PDF**.

Both reports need `reports.read`.

## Limits

There is no rack deletion yet. Rack events and audit rows record creation, edits, item add/move/remove and case assignment changes.
