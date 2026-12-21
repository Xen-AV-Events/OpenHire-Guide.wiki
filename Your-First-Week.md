# Your first week

This page is an operator's path through a working instance. You do not need to complete every step before using the system; each module stands on its own. Use it as a checklist.

## Day 1 - make the instance yours

1. Sign in at `/login` with the administrator account created by setup.
2. Open **Account** to set a display name and enable two-factor authentication. Optionally save the recovery codes the enrolment page gives you.
3. Open **Settings** and confirm:
   - timezone (it controls booking calendar dates and displayed times);
   - public base URL (it is the base of QR links and emails);
   - upload size limit and allowed file types;
   - turnaround buffer in minutes;
   - accent colour, email signature and footer credit.
4. Open **Companies** to review the primary company: name, logo, contact email and phone, address, return instructions. These details appear on public QR pages and documents.
5. Add company accounts for staff from the company page. Choose a role and an optional display name. An administrator-chosen first password expires after seven days and must be changed at the first sign-in. **Reset password** generates a temporary password, shows it once, signs the account out everywhere and forces a change.

Permissions per role are on [Users, roles and permissions](Users-Roles-and-Permissions).

## Day 2 - load the catalogue

1. Add **categories** first, for example Audio, Lighting, Video, Power; choose a discipline so kit emails group correctly later.
2. Add **manufacturers** (optional) and **asset models** with their default PAT interval in months.
3. Add **locations** (warehouse bays, vehicles, customer sites, venues) and custodians where useful.
4. Add **assets** - serialised units. Leave the tag blank to allocate one from the configured pattern (default random `AST-{code}`), or type a tag. Record purchase details and PAT results.
5. Add **cable types** and enter at least one **cable batch** with a type, length, quantity, order date and supplier. Each unit gets a tag such as `CBL-DMX-5M-001`.
6. Create **flight case types** and **cases** if you group assets and cables for transport. Compatibility rules only warn; you decide what belongs inside.
7. Create **bundles** for kits you send out repeatedly. A bundle is a template; applying it copies its lines onto a booking and never changes the template.

## Day 3 - book work

1. Create a **project** if several bookings belong together, for example a festival weekend.
2. Create a **booking**:
   - choose **Dry hire** for pickups, deliveries and returns to a customer, or **Event** for a venue job with load-in and load-out times.
   - The booking number is allocated automatically as `BK-0001`.
   - Give it dates, customer contact and a title.
3. On the booking page add requested **lines** - a model with a quantity, a specific asset, or a cable type and length. Or use **Apply a bundle**.
4. Move the booking through stages. **Enquiry -> Draft -> Quote -> Reservation -> Confirmed -> Prepping -> Dispatched -> Returned -> Closed**; **Cancelled** and **Lost** are off-ramps. Going backwards, cancelling or marking lost requires a reason.
5. The availability panel warns when the requested window, including turnaround buffers, overlaps other active bookings and suggests same-category alternatives. Shortages never block a stage change.

## Day 4 - pack and leave

1. Move the booking to **Confirmed** or **Prepping**.
2. Open **Load out** or the booking page. Allocate real units from the prep list, or scan them on `/scanner/` (phone) or the prep form (keyboard wedge). Allocating the same unit twice is harmless.
3. Parent assets bring their children automatically. A racked asset cannot be allocated until removed from its rack. Expired or failed PAT warns but does not block.
4. Move the booking to **Dispatched**. Allocated assets become `Out`; the booking stays on the calendar. A warning remains if any PAT is expired.
5. Assign a **vehicle** to an event booking if you track the vehicle.

## Day 5 - return and check in

1. Open the booking and use the check-in form, or scan with **Return** (`/scan` or `/scanner/`). **Check items in** offers **Returned**, **Lost**, **Damaged** and **Issue**. Anything other than Returned needs a short note.
2. Damaged units move to `Maintenance`; lost units to `Missing`; an issue moves the asset to `In Prep` until resolved. Cables are marked Missing (or restored with **Found** on the tag page).
3. Scanning a parent asset applies the same outcome to outstanding children in its family.
4. Move the booking to **Returned**, then **Closed** once paperwork is done.

## Paperwork and communication when needed

- **Labels** - create a template (roll stock is the intended print path) and print labels from an item page, the print page, a cable batch or a rack. Print the same label again and the item keeps its QR code.
- **Contracts** - create a contract template with a signature block, request a contract for a customer, attach booking equipment if useful, countersign if required, then email the signing link. Signed PDFs are frozen and go to the signer and requester.
- **Teams and kit emails** - create an event team, add crew with subgroups, then send a kit list to the team or a subgroup when you are ready.
- **Event files** - upload rig plans and patch sheets to a booking or project, optionally tagged to a subgroup.
- **Invoices** - on a dry-hire booking, **New invoice** pre-fills the lines; add prices, tax, and a PDF.
- **Purchase orders** - create a supplier and an order, receive lines into asset or cable batch intake when stock arrives.

## First-week habits that save time

- Add fields that are missing in the catalogue before adding stock; models, categories and cable types are cheap to change early.
- Scan stock into and out of bookings rather than editing asset pages by hand; the history is then complete.
- Put cables and small accessories in cases and racks so the case or rack travels with everything.
- Keep return instructions current - they are what a finder sees when scanning a lost item.
- Use the reports page for printable summaries of the lists you are already looking at.
