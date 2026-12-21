# QR codes and public pages

Every label carries a QR code that encodes a plain URL: `<public-base-url>/q/<CODE>`. A phone camera opens that page directly; it is the only unauthenticated route that reveals anything about a physical item.

## What a code is

- A public code is 10 characters of the Crockford alphabet (digits and letters without I, L, O and U). It is random and says nothing about how many items exist or in what order they were added.
- `qr_codes` stores one row per item kind and internal ID, so an item keeps the same code for its whole life. Printing a label for an item that has never had one issues it; reprinting reuses it.
- The QR payload is `<public-base-url>/q/<CODE>`, upper case. The base URL comes from instance settings.
- The label page draws the QR as filled squares, so it prints on the server's PDF writer without a browser.

## The shared parser

The parser accepts what an operator, a keyboard-wedge scanner or a phone camera hands over:

| Input | Result |
|-------|--------|
| `https://hire.example.test/q/AB12CD34EF` | the code |
| `https://hire.example.test/q/ab12cd34ef?hint=1` | the code, upper-cased |
| a URL on another host | not accepted |
| a relative path such as `/q/AB12CD34EF` | not accepted as a scannable payload |
| `AB12CD34EF` | the code |
| `AST-8F31C2` | the raw tag, for the scan resolver |
| empty or over 2048 characters | not accepted |

`GET /q/:code` validates the segment again, so a hand-typed `/q/not-a-code` returns 400 without touching the database.

## What the public page shows

`GET /q/:code` is rate limited to 60 lookups per minute per address. It always renders the summary page, whether or not a session is present.

| Shown | Never shown |
|-------|-------------|
| Owning company's name and logo | Internal tag or serial number |
| The item's name - model, cable label or case name, rack name | Supplier, batch, purchase price, cost |
| Active hire name, only when the public QR setting is on **and** the item is out | PAT date or result |
| Return instructions and contact phone and email | Issue notes, location, customer names, prices |

The response carries `noindex, nofollow` and `X-Content-Type-Options: nosniff`. The public page carries no internal tag, so a photographed label reveals no inventory number.

### Visitor panel

The page adds a small panel that depends on the session, and only for a known code:

- **Signed out** - the public summary and *Staff? Sign in to open this item's record.* with a **Sign in** button linking to `/login?next=/q/<code>`. The sign-in page carries that local path through the password and 2FA steps, so signing in lands back on the item page, which then offers the record. Only a local path is accepted (one leading `/`, no `//host`, no backslash, no scheme); anything else is dropped.
- **Signed in without `assets.read`** - the summary, "Signed in as ...", and a note that the account cannot open item records. No link.
- **Signed in with `assets.read`** - the summary, "Signed in as ...", the item's real name, and **Open item record** linking to `/assets/<id>`, `/cables/tags/<tag>`, `/cases/<id>` or `/racks/<id>`.
- **Unknown code** - the plain *Code not recognised* page (HTTP 200 so a scanner does not retry) for everyone, with no sign-in link and no record link.

## Which company's branding

The company name, contacts and logo are the **owning company's**: an asset's, case's or rack's company selects them through `BrandingResolver.brandingFor()`. A cable has no owning company, and an unknown code has no owner, so both show the instance branding and primary company mark. A company with no logo shows an initial instead of borrowing another company's mark.

The page's logo is served by `GET /q/<code>/logo` (public, same rate-limit bucket), because the company image route needs `settings.manage` and a phone scanning a label has no session. It serves the mark for that code's owner and returns 404 when the owner has no mark; an unknown code answers with the instance mark.

## Enabling the hire name

The setting `public_qr_show_hire` is toggled on **Settings** and defaults to off. When on, the active hire name appears on the public page only while the item is dispatched (out).

## Scanning versus looking

Reading a QR code with the phone camera does not write a scan log row. Only scan endpoints (`/scan/check-in`, `/scan/bulk`, booking prep scanning) write `scan_logs`. See [Scanning and the phone app](Scanning-and-Phone-App).

## Limits

- Codes are not bound to labels in the UI; there is no retire-code action.
- When a cable, case, rack or asset is soft-deleted or deleted, old labels still point at the code; the page shows the record only while it resolves.
