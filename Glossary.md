# Glossary

**Availability** - Computed stock left for an asset model in a booking's date window, including turnaround buffers and other active bookings. Warnings only; never blocks.

**Bundle** - A reusable kit template of model, specific asset, cable and rack lines. Applying it copies lines onto a booking; editing a bundle never changes a booking.

**Case code** - The human identifier on a flight case, for example `CASE-0001`. Also a possible QR entity.

**Case type** - A kind of flight case with optional compatibility lists (models, categories, cable types). Compatibility only warns.

**Child asset** - An asset attached to one parent asset that travels with it through bookings, cases and check-in.

**Cable batch** - One intake order for cables of a type and length, producing one cable record per unit and a batch code `BAT-<TYPE>-<YYYYMMDD>-<ID>`.

**Cable tag** - The individual cable identifier `CBL-<TYPE>-<LENGTH>-<ID>`, for example `CBL-DMX-5M-001`.

**Contract** - A versioned agreement template filled for a signer, signed by public link, frozen to a PDF. Replaces the older ULA sign-off.

**Countersignature** - An optional second signature (by the requester or a designated person) required before the contract is sent to the signer.

**Custom item** - A non-asset item and label in a rack, for example a blanking panel or patch bay.

**Dry hire** - A booking type where the customer takes equipment away; supports invoices.

**Event** - A booking type for a venue job with load-in/load-out times, venue and optional vehicle.

**Event file** - A file attached to a booking or project, optionally visible only to a team subgroup.

**Event team** - Crew assigned to one booking or project, grouped into subgroups, used for kit list emails and subgroup file visibility.

**Kit list email** - An on-demand email sent to a team or subgroup with notes, PAT warnings, shortages and an optional PDF. Never sent by scanning.

**Label** - A PDF sticker of an asset, cable, case or rack with a QR code and static fields, printed from a label template.

**Line** - A requested item on a booking: a model with quantity, one specific asset, or a cable type with length.

**Load out** - The prep-stage action of allocating physical units to a booking by picking or scanning.

**PAT** - Portable appliance testing. Stored per asset: result, last tested, next due, operator; status is derived.

**Parent asset** - An asset that owns child assets; allocating it brings its children.

**Primary company** - The company that supplies the instance defaults when nothing else applies.

**Project** - A grouping of bookings under one event, festival or tour.

**Purchase order** - A lightweight supplier order with asset-model or cable-length lines; receiving a line opens the stock intake form.

**Public code** - A random 10-character code encoded in a label QR link (`/q/<code>`); never sequential.

**Racked** - Asset status while an asset is in a rack; excluded from availability and not individually movable.

**Rack** - A 10/19-inch row-based unit holding rackmount assets and custom items, with front and rear spans.

**Reservation** - A booking stage holding stock provisionally.

**Scan log** - The record of every scan attempt with actor, code, context, outcome and device.

**Subgroup** - An instance-wide crew discipline (Audio, Lighting, Video, and custom) used on teams and file visibility.

**Tag** - A human identifier on an asset (`AST-...`), cable (`CBL-...`), case (`CASE-...`) or rack (`RACK-...`).

**Team** - See event team.

**Turnaround buffer** - Minutes added before and after a booking window during which the stock is still considered occupied for the next booking.

**ULA** - The legacy bulk sign-off document, migrated to contracts.

**Vehicle** - A truck or van with registration and Active/Inactive status, assigned to event bookings.

**Void** - Status of an invoice or contract that has been cancelled and cannot continue.
