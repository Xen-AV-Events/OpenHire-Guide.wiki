# Bookings and availability

Bookings are the centre of OpenHire: a requested list of gear and services over a date window. Projects group bookings; vehicles are resources assigned to event bookings. Viewing needs `bookings.read`; creating, editing and moving stages needs `bookings.write`.

## Booking types

- **Dry hire** - the customer takes gear away. It has a collected-by / delivery address, pickup/delivery/courier method and return method. The customer contact is required. Dry-hire booking pages offer **New invoice** to accounts with `invoices.write`.
- **Event** - a venue job. It has an event context, venue, load-in and load-out times; load-out must be after load-in. An event may have an assigned vehicle.

Some fields belong to one type only: switching type clears the fields that do not apply.

## Numbers and stages

Booking numbers are allocated as `BK-0001` and widen past 9999. Stages are:

1. **Enquiry** - early interest, minimal detail.
2. **Draft** - working list being built.
3. **Quote** - itemised proposal sent.
4. **Reservation** - gear provisionally held.
5. **Confirmed** - agreed hire.
6. **Prepping** - warehouse picking.
7. **Dispatched** - gear is out.
8. **Returned** - gear is back.
9. **Closed** - complete.
10. **Cancelled** and **Lost** - off-ramps.

Allowed transitions are explicit. Moving a booking backwards, cancelling it or marking it lost requires a reason of 3-500 characters. Details and lines stay editable until dispatch. Every stage change writes a booking event with who, when and why.

Moving to **Dispatched** allocates the booking and marks every allocated asset `Out`. Moving to **Returned** checks every outstanding item back in as Returned and returns the assets to `Available`; items already recorded as lost, damaged or issue keep that outcome.

## Lines and bundles

A booking line is one of:

- an **asset model** with a quantity;
- one **specific asset**;
- a **cable type** with a length.

Add lines from the booking page while the booking is editable. **Apply a bundle** copies a bundle template's lines: model and cable lines merge with existing lines, specific assets are added once, and rack lines add each racked asset as a specific asset line. Deleted assets, attached children and already-requested specific assets are skipped with a warning. The bundle is never changed, and one `booking.bundle.applied` event and audit row record the copy.

## Availability and shortages

Availability is computed when a page is read; nothing is stored. Each booking occupies the window:

```
[start - bufferBefore, end + bufferAfter)
```

Turnaround buffers come from the booking (with the instance default from setup, measured in minutes). Another active booking (any stage other than Cancelled, Lost and Closed) that overlaps the window reserves its stock for the whole window. Stock counts assets in Available, Reserved or Out and ignores Maintenance, Missing, Retired, Racked and soft-deleted assets.

The availability report on the booking and the add-line form lists each shortage with the required quantity, the available quantity and up to three same-category alternatives that still have stock. **Shortages warn and never block a stage change.**

## Bookings calendar

`/bookings` is a Monday-first month calendar in the instance timezone rather than a table. `month=YYYY-MM` chooses the month; an empty month means the current month from the server clock. Search, stage, type and project filters apply, and Previous, Next and Today keep them.

Each booking appears on every local date from its start through its end, including adjacent-month cells in the complete week grid. The grid is capped at 500 bookings, with a warning showing the number displayed and the total; an invalid `month` value is a 400. The PDF report link keeps active filters but not the displayed month.

## Projects and vehicles

**Projects** (`/projects`) group several bookings under one event, festival or tour. Names are unique case-insensitively. Projects have no stage of their own; their progress is derived from their bookings. Project pages link to a shared event team and event files.

**Vehicles** (`/vehicles`) are trucks and vans with a unique registration and status **Active** or **Inactive**. Inactive vehicles stay on bookings that already use them but cannot be newly assigned.

## The booking page

The booking page stacks:

- details and the stage form side by side;
- requested items with inline add-line forms and **Apply a bundle**;
- the availability table;
- the prep list with allocate forms (see [Prep, dispatch and returns](Prep-Dispatch-and-Returns));
- check-in;
- the scan history table, with a *Captured by* column showing whether a code came from the console, phone or PDA.

Expired or failed PAT warnings appear as a notice on the booking, after an allocation or dispatch, and in scan replies, without blocking anything.

The page also links to **Event team**, **Event files** and, on dry hire for accounts with `invoices.write`, **New invoice**.

## Reports

Bookings, project and vehicle lists link to PDF reports when the account holds `reports.read`; filters match the list screens. See [Reports](Reports).

## Current limits

- Dispatch-time case allocation is manual; a case code scanned during prep is refused because a case is not a unit to allocate.
- The prep pickers list up to 500 assets and 500 available cables.
- Codes are not bound to a scan session, so a scan cannot be replayed or undone as a batch.
