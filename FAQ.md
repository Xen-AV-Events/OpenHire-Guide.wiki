# FAQ

## General

**Does OpenHire put my company name in labels and emails?**
No. The software name never appears as your business; company name, logo, contacts and document letterheads come from the database. The only OpenHire text is an optional footer credit that an administrator can hide.

**Can I run more than one company?**
Yes. One company is primary and supplies instance defaults. Assets, cases, racks, invoices and purchase orders can reference a company and use its branding. Cables and cables' reports use the instance branding.

**Is this an accounting package?**
No. Invoices have a manual Paid flag, a simple tax rate and a PDF; purchase orders record lines and receipts. There is no ledger, payment processing or tax engine.

**How do I print?**
Use **Download PDF** or **Print labels** actions; PDFs are generated on the server with no browser. The only printable reports are under `/reports` and the per-record PDFs on racks, bundles, invoices, purchase orders and contracts.

## Catalog and stock

**How are asset tags created?**
Leave the tag blank when adding an asset and one is allocated from the configured pattern (default random `AST-{code}`). You can type a tag instead. Existing tags are never reused, including after soft delete.

**Why does a model show a photo on an asset that has none?**
The asset inherits its model's photos until you add an asset photo. Removing the asset photo brings the inherited view back.

**What happens when PAT expires?**
The asset shows an expired PAT badge and warnings on allocation, scan, dispatch and the booking page. It does not block those actions.

**Can I delete an asset with children?**
No. Detach the children first (detaching needs a reason and is recorded).

**Why can't I change the status of a racked asset?**
Racked assets follow their rack. Remove the asset from the rack; its status returns to Available.

## Bookings and scanning

**Can I book more units than I have?**
Yes. Availability warns and lists same-category alternatives, but shortages never block a quote, reservation or confirmation.

**Retroactive stage moves?**
Moving backwards, cancelling or marking lost requires a 3-500 character reason.

**What does a scan do?**
At check-in it resolves a booking number, asset tag, cable tag or case code to the one open booking and applies the outcome. At load-out it allocates a requested unit to the chosen booking. Every attempt is logged.

**Does scanning send emails?**
No. Kit list emails are on demand only.

**Can a phone do everything?**
The installable `/scanner/` app covers check-in (return, lost, damaged, issue) and load-out allocation by scanning. Other work, including dispatch itself, happens on the booking page.

**What happens if the phone loses signal?**
Scans that cannot reach the server (or get a 5xx) are queued in the browser (last 200) with their mode, booking, outcome and note and sent when online. A 4xx refusal is logged and skipped.

**Does a lost scan undo by itself?**
No. Codes are not bound to a scan session yet, so there is no batch undo.

## Labels and QR

**Why does a label's width change?**
On roll stock, height comes from the template and width follows the content so nothing is cut. A longer tag makes a wider label.

**Why is my detailed label refused on 12 mm tape?**
The type would be below the readable floor. Use `simple` or `cable_flag`, or a taller stock.

**Do I get a new QR code every time I print?**
No. An item keeps its public code for its whole life; printing again reuses it.

**What does someone with a phone see when they scan a label?**
The owning company's name and logo, the item's name, return and contact instructions, and the active hire name only if enabled and the item is out. Staff signing in with `assets.read` get a link to the record. No serials, PAT, costs, issues, locations or customers.

## Contracts

**Why does the signer not have an email yet?**
The contract is waiting for a countersignature required by the template or the request. Complete the countersign or let an assistant countersign on their behalf where the template allows.

**Can the customer sign on a staff tablet?**
Yes, with an on-device assistant link valid for 30 minutes. The customer signs; the record shows who assisted. The emailed link on the customer's own device is the primary path.

**Do typed signatures need extra proof?**
Typed signatures need the template's fields (default full legal name, company and phone) and an emailed 6-digit code (skipped for on-device assisted signing).

**What happens after signing?**
The signed PDF is frozen (hash stored) and emailed to the signer and the requester. The requester gets copies and alerts for decline, expiry, reminders and delivery failures, but not for first view.

**Can I change a template after contracts are signed?**
Yes. Existing contracts keep their own copy of the template body, settings and version.

**How often are reminders sent?**
At the template's offsets before expiry (default 1 day, 4 hours, 1 hour, 30 minutes) plus manual reminders while unsigned.

## Teams, files and emails

**Who receives a kit email?**
Active team members with an email, either the whole team or selected subgroups. No recipients means the send is refused with a message.

**Who can see a subgroup event file?**
Members of that subgroup on an event team for the booking or project, plus accounts with `bookings.write`.

**What can I upload to event files?**
Extensions allowed in **Settings** (default `png`, `jpg`, `jpeg`, `svg`, `pdf`), up to the instance upload cap per file and twice that per event. File signatures are checked.

## Administration

**Can I run without email?**
Yes. SMTP is optional; password resets can be given as temporary passwords from the company page. Contract signing links and kit emails need SMTP configured.

**Are there other roles beyond the seeded ones?**
Permissions are defined per role; seeded roles cover the common split (admin, Manager, Warehouse, Crew, Read-only). Custom roles or per-user grants may need new permission keys added after an upgrade.

**Can I turn off the "Powered by OpenHire" credit?**
Yes, on **Settings**.
