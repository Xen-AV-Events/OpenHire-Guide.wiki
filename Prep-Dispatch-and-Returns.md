# Prep, dispatch and returns

This page covers what happens between **Confirmed** and **Closed**: loading out a booking, sending it, and checking it back in. All changes need `bookings.write` (and `scans.perform` for scanning).

## Load out

While a booking is **Prepping**, the prep panel on the booking page compares requested units against allocated units.

- **Allocate** one unit at a time from the prep list: choose an asset or cable that is free for the booking's window.
- A **specific asset** line must exist for the asset, or a **model** line of the same model. A cable needs a matching cable-type line.
- Allocating the same unit twice is a no-op.
- **Remove** an allocation before dispatch to put the unit back.

### Parents and children

Allocating a parent asset allocates its whole descendant tree onto the same requested line, and the prep counters count those children as requested units once allocated. An attached child cannot be allocated independently. Removing the parent removes its children too; removing a child while its parent is allocated is refused.

### PAT warnings

Allocating or dispatching an asset whose PAT is **Expired** or **Failed** succeeds and returns a warning in the reply, on the booking page and in the scan reply. There is no blocking setting.

### Load-out counters

`prepProgress` reports units requested (plus children following an allocated parent) against units allocated. The scan reply and the JSON summary route carry the same line, for example:

```
AST-1F2E3D allocated. 6 of 9 units on BK-0001; 3 still to load.
```

and `... are all accounted for.` when the counts meet. Counters are read live, so a line added on a desktop shows on the phone at the next scan.

The **Load out** page (`/load`) lists confirmed and prepping bookings, prepping first and soonest first, each linking to the booking's prep panel. Allocation itself stays on the booking page or on the phone scanner.

## Dispatch

Move the booking to **Dispatched** from the stage form. On dispatch:

- every allocated asset is marked `Out` and its family (parent and children) moves together;
- the booking stays on the calendar as out;
- PAT warnings do not block dispatch.

For an **Event**, assign the vehicle if you use vehicles. The vehicle is shown on the booking and in reports. There is no vehicle double-booking blocker.

For **Dry hire**, record pickup, delivery or courier details on the booking: who is collecting and the handover method.

## Check-in

You can check items back in from the booking page, from `/scan` (console and keyboard wedge) or from the phone scanner. Outcomes:

| Outcome | Effect |
|---------|--------|
| **Returned** | The asset returns to `Available` (or to its allocated location). This is the default. |
| **Lost** | Requires a note; the asset moves to `Missing`. On a cable it becomes `Missing`. |
| **Damaged** | Requires a note; the asset moves to `Maintenance`. |
| **Issue** | Requires a note; the asset moves to `In Prep` until resolved. |

Anything other than Returned needs a note of 2-500 characters. Checking in a parent asset applies the same outcome to its outstanding children. A single-item check-in for a parent checks the family.

Moving the booking to **Returned** checks every outstanding item back in as Returned and returns assets to `Available`, while items already recorded as lost, damaged or issue keep that outcome. Move to **Closed** once issues and paperwork are done.

### Cables

Cables use the same outcomes. A cable checked in as Lost becomes `Missing`; restore it from the cable tag page with **Found**. See [Cables](Cables).

## Scanning at prep and check-in

Both a **keyboard-wedge scanner** on a laptop or PDA and the **phone camera app** post to the same endpoints. See [Scanning and the phone app](Scanning-and-Phone-App) for setup and device behaviour.

## What is recorded

Every allocation, removal, dispatch and check-in writes an event. Every scan attempt (including unknown codes and rejected bookings) writes a `scan_logs` row: actor, code, context, resolved booking and entity, action, outcome, message and device (`console`, `phone`, `pda`). The booking page shows the scan history.

## Current limits

- Dispatch-time case allocation is manual. Scanning a case code during prep is refused.
- Allocation pickers list up to 500 assets and 500 available cables; the pickers are not yet server-searched.
- There is no undo batch for a scan session.
