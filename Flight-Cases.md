# Flight cases

Flight cases are loose transport groupings of assets and cables. They are not stock themselves: a case has a code and name, holds items, records issues and moves, and warns about compatibility. Viewing needs `assets.read`; changes need `assets.write`.

## Case codes and types

Codes are generated as `CASE-0001` through the shared sequence table and widen beyond 9999. You may type a code instead; it is upper-cased, limited to `[A-Z0-9][A-Z0-9._-]*` and unique case-insensitively. Codes are never reused.

**Case types** (`/cases/types`) describe a kind of case such as "Audio case" and can restrict what is compatible:

- list asset **models**, **categories** and **cable types**;
- or tick **All cable types (any cable)** to accept every cable while still restricting assets;
- no type, or a type with every list empty, accepts everything.

An asset is compatible when its model or its category (or an ancestor category) is listed. A cable is compatible when all cable types is ticked or its type is listed. The model, category and cable-type pickers filter as you type, scroll within a list, and show selected entries as removable chips; without JavaScript they fall back to native checkbox grids.

Compatibility is evaluated when you add an item. Anything incompatible produces a warning on the page and in the JSON `warning` field, and **the item is still added**. There is no override switch and no blocking mode.

## Adding, moving and removing

On a case page (`/cases/:id`):

- **Add** an asset or cable by scanning or typing its tag. A child asset resolves to its root parent; the case stores the parent and the detail view lists the children underneath.
- If the tag already belongs to another case, it is moved automatically and both cases receive history. Adding a tag already in the same case is a no-op with a message.
- **Move** sends an item to a target case code you type; moving to the same case is refused.
- **Remove** detaches the item without deleting it.
- An asset or cable can be in at most one case. Unresolved issues follow the item to its new case; resolved issues stay where they were closed.

## Issues

**Mark issue** records a 2-1000 character note against an asset or cable in the case. **Resolve** closes it with an optional note. Active issues are listed first, resolved issues separately. Issues do not change asset or cable status and do not block a move. They are case-scoped records, separate from booking check-in outcomes.

## Contents view and PAT

The case page lists the contents with status and PAT badges. A racked asset is not shown as loose stock; see [Racks](Racks).

## Racks and cases

A rack can be assigned to a flight case from the rack page or rack form. The case page lists its assigned racks with links back to the builder. Removing a case clears the rack's link; the rack and its contents stay intact.

## Deleting a case and a case type

- **Delete case type** from the type editor. Cases using it become unrestricted (the type link is cleared), contents stay, and an audit row records what was removed.
- **Delete case** from the case page after typing the exact case code (case-insensitive). This is a hard delete: the case row, its contents list, issues and history are removed, while assets, cables and racks stay. Assigned racks become unassigned. An audit row records what was removed, and you are redirected to `/cases?deleted=1`.

A successful delete cannot be undone.

## Labels, QR and reports

A flight case can carry a label like an asset: print from the case page with **Print label** or from `/labels/print?kind=case`. Its public QR page shows the case name, the owning company letterhead and return instructions; a signed-in user with `assets.read` gets a link to open the record.

## Limits

- There is no case CSV export.
- Compatibility is advisory by design.
- Cases are hard-deleted on typed confirmation; there is no archive.
