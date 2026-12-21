# Troubleshooting

## Setup

**"Setup token" is rejected or I lost it.** The token is generated per process and held in memory only. Restart the server, copy the new line `Setup token: ...` from stdout and unlock `/setup` again.

**Setup is asking for the token again after restart.** That is expected while setup is incomplete: the token and the 30-minute setup cookie do not survive a restart.

**`/setup` opens but no application pages do.** Until setup completes, only `/setup/*`, static files and `/branding/logo` respond; every other route answers `404`.

**Setup says restart required after choosing a database.** The wizard selected a different database than the one the server started with. Restart the server so it opens the chosen database, then continue or sign in.

**The setup wizard is closed after finishing.** That is intended. Setup routes return `404` permanently. Use `/settings` and `/companies` to change configuration.

**The terminal setup will not run again.** `npm run setup` refuses a second run unless `--reconfigure` is passed, and the flag currently reports that reconfiguration is unavailable. Use the web settings pages.

## Sign-in and accounts

**"Invalid credentials" with no detail.** Unknown username/email and wrong password return the same generic response. Check the username spelling and whether the email is linked.

**A new account is asked to choose a password at first sign-in.** Accounts created with an administrator-chosen initial password must change it. The temporary password expires after seven days; if it has expired, login says so and asks the user to contact an administrator. Use **Reset password** on the company page to generate a fresh temporary password (it works without email).

**The reset-password form says email is not configured.** SMTP is not configured. Ask your administrator for a temporary reset from the company page, or configure SMTP on **Settings**.

**Two-factor code is refused.** TOTP codes are accepted within one 30-second step; check the phone clock. Use a recovery code if available. Disabling 2FA needs the current password and a valid code or recovery code.

**I am locked out by rate limiting.** Login allows 10 attempts per 5 minutes per IP; 2FA 20 per 5 minutes; password reset 10 per 15 minutes; public QR 60 per minute. Wait for the window to clear, or restart the server (limits are in memory).

**A link to a protected page lands on the dashboard after sign-in.** Only local paths are carried as `next`. A URL that starts with another host, a scheme or a backslash is dropped on purpose (open redirect protection).

**A signed-in visitor sees "Signed in as ..." on `/login`.** No `next` path was given, so the login form is never shown to a signed-in session; it redirects to `/home`. With a `next` path the page offers Continue or Sign out.

**"Account cannot open item records".** The signed-in account lacks `assets.read`. Give it a role with that permission or sign in with another account.

## Branding, logos and labels

**Logo or favicon will not upload.** Formats are SVG, PNG and JPEG, up to 1 MiB. SVG must be a complete document without scripts, event handlers, external references or embedded HTML. The error is shown as a form message.

**A logo is missing on a PDF or label.** Only PNG and JPEG logos are drawn in PDFs and labels; an SVG logo is skipped and text branding is used. A company with no logo never borrows the primary company's logo. Publish a PNG/JPEG variant to print a mark.

**A label prints too small or is refused on tape.** `detailed` and `pat` need at least 16 mm inside the margin (about 20 mm stock with a 2 mm margin). On 12 mm tape use `simple` (one QR) or `cable_flag` (rows on both faces). Fewer ticked fields means larger type.

**A label is cut off on a sheet.** Sheet cells have a fixed width; the layout is scaled into the cell and truncated with an ellipsis. Use a roll template (the intended path) so width follows the content.

**The page shows "Unconfigured instance".** No company name has been saved (or the company was removed). Open **Companies** or **Settings** and set the company name.

**"The image format cannot be placed in a PDF" was an old error.** Current builds skip unsupported logo formats in PDFs instead of failing. If you see a PDF failure, check the log line and the logo file format.

## Uploads and files

**Event file "type is not allowed".** Add the extension to **Settings -> Allowed file types** (1-20 letters/digits per extension) or use an allowed format. The error lists the allowed extensions.

**"The file contents do not match its extension".** The file signature does not match the extension - for example a renamed text file called `.pdf`. Export or save it in the right format.

**"The file must be ... KiB or smaller".** The per-file cap is the instance `upload_max_bytes`. The per-event total is twice that value across current file versions.

**An event file returns 403.** The file is tagged with a subgroup and the account is not in that subgroup on an event team (and lacks `bookings.write`). Add the account to the team subgroup or upload without a subgroup.

**A photo upload fails at any size.** Photos are PNG, JPEG or WebP up to 5 MiB each and must be real images (the signature is checked).

## Bookings, scanning and returns

**A stage change is refused and asks for a reason.** Moving backwards, cancelling or marking a booking lost needs a 3-500 character reason.

**Going from Enquiry to Closed is refused.** Stages follow the allowed transition table; move through the intermediate stages. Check the exact message on the page - it names the allowed next stages.

**A scan adds nothing or says the item is not on the booking.** Load-out scanning allocates only units requested on a line: a specific asset line must exist for that asset, or a model line of the same model; a cable needs a matching type line. Add the line or allocate from the prep list.

**Scanning a case code during prep is refused.** Cases are not units and cannot be allocated by scan yet. Allocate the racked or cased assets individually.

**A racked asset cannot be allocated or dispatched.** Racked assets are excluded from availability until removed from their rack. Open the rack, remove the item, and it returns to `Available`.

**An outgoing scan did not come back to the phone at once.** The phone may be offline: scans are queued in `localStorage` (last 200) and sent when the browser reports itself online or on **Send queued scans**. A 4xx refusal is logged and skipped; a 5xx or unreachable server is queued.

**A booking has an expired PAT notice but dispatch still worked.** PAT is warn-only by design. Test and update the asset's PAT result to clear the warning.

**Stock shows short even though there are units.** Availability counts only Available, Reserved and Out assets; Maintenance, Missing, Retired, Racked and soft-deleted assets and overlapping booking windows (including turnaround buffers) reduce what is left. Check the alternatives listed with the shortage.

**The phone app cannot be installed.** Open `/scanner/` with the trailing slash over HTTPS. The app's service worker only controls that path.

## Kit emails and contracts

**Kit email says there are no recipients.** Only active team members with an email address receive it; with subgroup scope, only members assigned one of the selected subgroups.

**A kit email failed.** The send is logged in the team log and email log with the error. Check SMTP on **Settings**; resend once it is fixed.

**A contract is waiting in `awaiting_countersign` and the signer has no email.** That is intended: the contract is not sent until the designated countersigner signs. If the template allows assisted countersigning, countersign on their behalf.

**A typed signature refuses a verification code.** Codes expire after 10 minutes and allow 5 attempts. Resend or use the drawn signature where the template allows.

**A contract link says it has expired.** Contracts expire at their expiry date (14 days by default). Extend the expiry while it is still unsigned, then resend to send a fresh link.

**A signing link fails for a staff member.** Signing links are public tokens and do not need an account. If the token is void, the contract was voided or expired; request a resend.

**A contract email in the outbox shows no link.** Email bodies store redacted links and codes by design; the real message carried the live link. Use **Resend** for a fresh one.

## Invoices and purchase orders

**"New invoice" is missing on a booking.** It appears on dry-hire bookings for accounts with `invoices.write`. Event bookings cannot be linked to an invoice, and the prefill route refuses them.

**An invoice cannot be marked paid.** A void invoice cannot be paid. Change the status back first if the void was a mistake.

**An invoice number is refused as a duplicate.** Invoice numbers are unique case-insensitively.

**Receiving a purchase order line opened an intake form, but the order still shows "Part Received".** The receive form records the received quantity; the stock intake is a separate save. Save the cable batch or asset form to add the stock, then receive the remaining quantity.

## Reports and PDFs

**Reports is missing from navigation.** The account lacks `reports.read`. Manager and Read-only have it; Crew does not.

**A report PDF differs from the screen.** Reports take the same query keys as the list screen: `q`, `status`, `category`, `location`, `type`, `caseType`, `stage`, `kind`, `project`. Use the **Download PDF** action beside the filters rather than copying a URL.

## Database and server

**Startup stops with a configuration error.** The message on stderr names the key. Unknown keys in the config file are rejected, a postgres driver needs a `postgres://` or `postgresql://` URL, and an unreadable config file is an error.

**After an upgrade, a new menu item is missing.** Run `npm run build` and `npm run migrate`, then restart. New seeded permissions are granted on restart; custom roles may need them added.

**Port 3000 is in use.** Set `OPENHIRE_PORT` or `port` in the config file.

**A page returns 404 for `/devices`, `/pair` or `/operators`.** Device pairing and operator badges are disabled in the current build.

## What to check in logs

Logs are one JSON object per line on stdout: `time`, `level`, `message` and structured fields. Secret-shaped fields are `[redacted]`. Look for the `message` around the time of the failure; the HTTP response itself is deliberately generic for unknown credentials and not-found records.
