# Scanning and the phone app

OpenHire has two input paths that share one parser, one resolver, one permission and one audit log: a keyboard-wedge scanner (or typing) on a desktop or PDA, and the installable camera app on a phone. Both post to the same endpoints.

## What a code can be

The shared resolver understands:

- **booking numbers** (`BK-0001`) in the check-in context;
- **asset tags** (`AST-1F2E3D`);
- **cable tags** (`CBL-DMX-5M-001`);
- **case codes** (`CASE-0001`).

In check-in, a code that appears on exactly one open booking (Prepping or Dispatched) resolves to that booking. If several bookings match, the page asks you to open the booking and check in there. In load-out, a booking must be chosen first; codes resolve to a unit requested on that booking and allocate it.

Every attempt writes a `scan_logs` row: actor, code, context, resolved booking and entity, action, outcome, message and device.

## Console scanning

### Single-code check-in

`/scan` pairs a single-code form with a bulk session above a table of bookings that are still out.

`POST /scan/check-in` resolves one code and applies an outcome (`returned`, `lost`, `damaged` or `issue`; anything other than returned needs a note). The form is autofocused so a wedge burst lands in it.

### Bulk check-in

`POST /scan/bulk` takes one code per line and returns a summary for each code. Use it when a vehicle arrives back and you want to scan everything in one go.

### Prep scanning (load out)

While a booking is Prepping, the prep panel carries a scan form (`POST /bookings/:id/prep/scan`, or the booking's check-in form with a code). Scanning an asset or cable allocates it through the same `allocate()` path as the picker forms, so the same rules apply: the booking must be prepping, and the item must be requested on a line, directly or by model. A duplicate scan of the same label is idempotent. Case codes and booking numbers are refused, because a case or a booking is not a unit to allocate. The reply includes the progress sentence and any PAT warnings.

## The phone scanner (`/scanner/`)

`/scanner/` is a standalone installable web app that uses the phone camera. The trailing slash matters: the service worker registered from `/scanner/sw.js` can only control that scope. `GET /scanner` redirects to `/scanner/`.

The page requires a session with `bookings.write` and renders inside the normal shell. The static shell files (script, manifest, icons, offline notice) are public so the phone can cache them before walking into a signal dead spot.

### Modes

The page has two large pressed-state buttons:

- **Check in** - posts to `/scan/check-in` (or `/bookings/<id>/check-in` when a booking is chosen), with an outcome and optional note.
- **Load out** - posts to `/bookings/<id>/prep/scan`, which resolves the code to an asset or cable and allocates it. Load out requires a booking and never dispatches.

The mode changes which booking picker is visible:

- **Apply to** lists bookings that are out, plus a global option.
- **Load out for** lists confirmed and prepping bookings with their tally in each option, for example `BK-0001 - Festival rig (Acme Ltd) - 6 of 9 loaded`.

Changing the picker, and every allocation, refreshes the counters from `GET /bookings/:id/prep/summary` without a reload.

### Camera behaviour

The client uses the browser's `BarcodeDetector` where available (Android Chrome and comparable browsers). Where it is not available, the code field remains a real form post, so the page works without a camera or with scripting off. Codes are deduplicated for 2.5 seconds so one label scans once. Each accepted scan vibrates the handset and beeps; rejections give a low buzz and a square tone. The camera waits for the previous scan's request to finish before reading again.

### Offline queue

A scan that cannot reach the server (rejected promise or a 5xx) is queued in `localStorage`, capped at the last 200 rows. Each queued row remembers its mode, booking, outcome and note, so a scan taken in one mode is never replayed against another. Rows send in order when the browser reports itself online, when the app loads, or on **Send queued scans**. A 4xx refusal records that row in the log and moves on. The status line carries `data-state` (`ok`, `warn`, `error`) as well as text, and the run list keeps the scanned value and the server's own words.

The service worker caches **only the shell**: script, manifest, icons and the offline notice. It never caches a navigation, a page or a POST, so a shared handset cannot show the previous operator's bookings.

### Installing on a phone

Open `https://your-instance/scanner/` in the phone browser and choose **Add to home screen** / **Install app**. The manifest name and launcher icons come from the configured company, not from the name OpenHire.

## Device column

`scan_logs.device` records which path captured a code: `console`, `phone` or `pda` (or empty for the keyboard wedge). The booking page shows it in the *Captured by* column. The value is an operator-declared label sent by the client, always paired with the authenticated actor; it is descriptive, not a security boundary. A value outside the allow-list is a 400 with a field error.

## Related limits

- **No emails from scans.** Kit list emails are on demand only; no scan event ever sends an email.
- **No case allocation.** Scanning a case during prep is refused.
- **No scan sessions.** Codes are not bound to a named session, so a run cannot be replayed or undone as a batch.
- **No badge or device login.** Device pairing and operator badges are reserved for a later change; they are not exposed in the current build.
