# Catalog and assets

The catalogue module covers the equipment types you own, the serialised assets themselves, their photos, PAT (portable appliance testing), child assets, locations and bundles. Everything here needs `assets.read` to view and `assets.write` to change.

## Categories and disciplines

Categories are a parented tree under **Assets -> Categories** (`/catalog/categories`). Each category has a discipline: **Audio**, **Lighting**, **Video**, **Rigging**, **Power**, **Cable** or **Other**. The discipline is used for grouping kit emails and helps filter lists.

## Manufacturers and models

**Manufacturers** (`/catalog/manufacturers`) are a managed list, not free text. Names are unique regardless of case, trimmed and limited to 160 characters. A duplicate is refused.

**Asset models** (`/catalog/models`) hold:

- model name;
- category;
- manufacturer (chosen from the list);
- default weight;
- default PAT interval in months;
- whether the model is rentable.

Changing a manufacturer keeps its ID, so models stay linked when a display name changes. The pre-migration text manufacturer column is kept only as a fallback for older rows.

Models and assets can have **photos** (PNG, JPEG or WebP, up to 5 MiB each, signature checked). Model photos are inherited by assets that do not have a photo of their own: the asset page shows inherited photos labelled as such, and the model photo becomes the list thumbnail until an asset photo is added. Removing the asset photo brings the inherited photo back. Replacing a model photo updates every asset that inherits it. List rows show a 44 px photo thumbnail or up to two initials from the model name (`SM58` becomes `SM`). Photo uploads use base64 form fields (`photoFilename`, `photoBase64`, optional `caption`), not multipart.

## Serialised assets

**Assets** (`/assets`) are individual units with a unique tag. The asset editor stores:

- tag - leave it blank to allocate automatically from the configured pattern (default `AST-{code}`, six hexadecimal characters). `{seq}` and `{seq:n}` formats remain available for readable counters. Changing the pattern affects future tags only; existing tags, including soft-deleted ones, are never reused;
- model, owning company, optional location, optional parent asset;
- status: **Available**, **Reserved**, **In Prep**, **Out**, **Maintenance**, **Missing**, **Retired** (and **Racked**, controlled by racks);
- serial, purchase date, supplier, purchase cost and notes;
- PAT fields: result (**Pass**, **Fail**, **Not Required**, **Untested**), last tested date, next due date and operator.

### PAT status

PAT status is derived when a page is read, not stored:

- `Not Required` - the result says so;
- `Failed` - result Fail;
- `Untested` - no next-due date;
- `Expired`, `Due Soon`, `OK` - compared with the instance date and the due-soon window.

When you save a `Pass` with a last-tested date and leave next due blank, the next due date is derived from the model's default interval in months (month arithmetic clamps to the last day). The due-soon window defaults to 30 days and lives at **Catalog settings** (`/catalog/settings`). Expired or failed PAT is warned about on allocation, dispatch, check-in and scanning, but it never blocks those actions.

### History

Every status, location, PAT, parent attach/detach and deletion writes an event row (who, when, from, to, why), shown as the asset timeline. Soft-deleting an asset keeps its history and photos; an asset with children cannot be deleted.

`GET /assets/export.csv` exports the active asset filters as CSV. Cells are quoted, line endings are CRLF, a UTF-8 BOM is added, and text that starts with `=`, `+`, `-`, `@`, tab or carriage return gets a leading apostrophe to prevent spreadsheet formulas. The asset list is ordered by category name, then model name, then tag.

## Child assets

A child asset belongs to exactly one parent asset and travels with it:

- Attaching rejects self-parenting, an asset that already has a parent, and a parent that is a descendant of the child.
- Detaching requires a non-blank reason, which is stored in history.
- Allocating a parent allocates its whole descendant tree onto the same line; removing the parent removes the children too; dispatch moves the family to Out; check-in outcomes cascade. An attached child cannot be allocated or removed on its own.
- A child asset cannot be racked separately; it follows its parent.

## Locations and custodians

**Locations** (`/locations`) are parented (warehouse, bay, shelf, vehicle, customer site, venue). A location cannot be its own parent or move beneath an ancestor. Moving an asset writes an `asset.moved` event. Locations may have **custodians** - instance users linked to the location and listed on its page.

## Bundles

**Bundles** (`/bundles`) are reusable templates for kits. A bundle has four kinds of line:

- **Model** - model and quantity; adding the same model twice merges the quantity.
- **Specific asset** - quantity 1, and an asset cannot appear twice in one bundle.
- **Cable** - cable type, length and quantity; the same type and length merge.
- **Rack** - a rack and quantity; the same rack merges. Retired racks stay selectable so a template can still describe one.

Applying a bundle to a booking (`POST /bookings/:id/bundles`, `bookings.write`) copies its lines:

- model and cable lines merge with matching booking lines;
- specific assets are added once;
- rack lines add every racked asset in the rack as specific asset lines (a rack quantity above one still applies once, because an asset cannot be requested twice);
- deleted assets, attached children and already-requested specific assets are skipped and reported as warnings.

Editing a booking never changes a bundle, and editing a bundle never changes an existing booking. Each bundle page offers **Download bundle PDF** (`reports.read`) - a packing checklist listing every line with Item, Kind and Qty, the description, totals and a sign-off line.

## Lists, search and pickers

Lists use server-side search, filters and paging: default 25 rows, maximum 200, search up to 120 characters. Filters include `status`, `location` and `category` on assets, and the same `q` and `page` on every list.

**Global search** (`/search`) returns up to five results per type: companies (for `settings.manage`), and assets, models, cable tags, case codes, locations, bundles and booking hits (for the corresponding read permission). Every result links to its record.

Some pickers load at most 500 assets, ordered by tag, for cases, bundles and allocation forms; the rack builder's asset picker uses server-side search and is not capped.

See also [Racks](Racks) and [Settings reference](Settings-Reference).
