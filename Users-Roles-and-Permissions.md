# Users, roles and permissions

OpenHire uses password sign-in with optional two-factor authentication, per-account display names, and role-based permissions. Every route is default-deny.

## Sign-in

`GET /login` shows one form: username **or** email address, and password. It never shows a 2FA field until the password is accepted.

- Unknown identifiers and wrong passwords get the same generic 401 response with comparable timing.
- A valid account without 2FA receives a session cookie and CSRF token immediately.
- A valid account with 2FA receives a five-minute, single-use pending challenge; `GET /login/2fa` asks for a 6-digit code or a recovery code.
- A local `next` path is carried through sign-in, 2FA and password change so a link to a protected page lands there after sign-in. Off-site values are dropped and the flow falls back to `/home`.
- A signed-in visitor on `/login` is redirected to `/home`; with a `next` path a small "Signed in as ..." panel offers **Continue** and **Sign out**.

Buttons that change state need a CSRF token from the form's hidden `_csrf` field or an `x-csrf-token` header.

Sessions expire after eight hours and are refreshed by use. Cookies are `HttpOnly`, `SameSite=Strict` and `Secure` when the instance runs with `NODE_ENV=production`. Tokens are stored hashed. `POST /logout` revokes the session.

## Display names

Every user can set an optional display name at `/account`. The interface prefers it and keeps `@username` beside it. Names are not unique and never authenticate. Empty clears the name. Administrators can set one when creating an account. Maximum 80 characters.

## Accounts and temporary passwords

Administrators with `settings.manage` and `users.manage` manage accounts from the company page (`/companies/:id`).

- **Add account** - username, email, role, optional display name and an initial password. The password expires after seven days.
- The account must choose a new password at its first sign-in (minimum 12 characters, matching confirmation, different from the temporary one). The challenge is a short-lived in-memory pending state, not a session. After success all sessions for the account are revoked and the user signs in at `/login?changed=1`.
- **Reset password** generates a 20-character random temporary password, shows it once, stores only its Argon2id hash, signs the account out everywhere and starts the same forced-change flow. It works without SMTP.
- **Remove account** deletes it when this is its last company link; if it belongs to other companies only this link is removed. Unlinked leftover accounts are listed on `/companies` and can be deleted explicitly, which frees the username.
- The last account with `users.manage` and the signed-in administrator's own account cannot be removed.

## Password reset by email

`POST /password-reset` always returns the same response whether or not the address exists. If SMTP is configured it emails a single-use link that expires after one hour and is valid once. The form shows a clear notice when SMTP is not configured instead of claiming a link was sent. Reset tokens are stored hashed.

## Conditional two-factor authentication

Enrol from `/account`:

1. **Enrol** shows an inline SVG QR code and a manual base32 key, and an `otpauth://` URI for authenticator apps.
2. Enter a current code to **confirm**. Confirmation returns ten single-use recovery codes in plaintext once; only hashes are stored. Recovery codes ignore case and separators.
3. Each accepted code step is recorded so a code cannot be replayed; codes are accepted within one 30-second step of the current time.
4. **Disable** requires the current password and a valid code or recovery code.

Login asks for the second step only after the password is verified, so the login page never reveals whether 2FA exists for an account.

## Roles

Roles and their permissions are seeded at bootstrap. The `admin` role gets every permission. The seeded roles are:

| Role | Permissions |
|------|-------------|
| `admin` | all permissions |
| `Manager` | assets read/write, bookings read/write, contracts read/write, invoices read/write, purchasing read/write, scans, reports, devices, operators |
| `Warehouse` | assets read/write, bookings read, contracts read/write, invoices read, purchasing read, scans, reports |
| `Crew` | assets read, bookings read, contracts read, scans |
| `Read-only` | assets read, bookings read, contracts read, invoices read, purchasing read, reports |

Permission keys:

| Key | Allows |
|-----|--------|
| `assets.read` | View catalog, assets, cables, cases, racks, labels, locations, bundles |
| `assets.write` | Create and edit those, plus templates and label printing |
| `bookings.read` | View bookings, projects, vehicles, event teams, event files, kit logs |
| `bookings.write` | Create and change those, plus allocation, dispatch, check-in |

`scans.perform`
: Scan assets, operator badges and check-in codes.

`contracts.read` / `contracts.write`
: View contracts and templates / request, sign, manage and edit templates.

`invoices.read` / `invoices.write`
: View invoices and PDFs / create, edit and mark paid.

`purchasing.read` / `purchasing.write`
: View suppliers and purchase orders / create, edit and receive.

`reports.read`
: View and print reports.

`devices.manage`, `operators.manage`
: Reserved for device pairing and operator badges, which are not exposed in the current build.

`users.manage`
: Create and edit user accounts.

`settings.manage`
: Change instance settings, companies and branding.

Admin means the role named **admin**, not merely a user with write permission. Within controls, "requester, admin or assistant" is judged by role.

New permissions added in a later version are seeded idempotently at bootstrap: existing role assignments pick them up on restart. Custom roles or individual grants made by hand may need the new keys added.

## Rate limits

Limits are enforced per client IP in memory and reset when the process restarts:

| Action | Limit |
|--------|-------|
| Login | 10 attempts per 5 minutes |
| Password reset request and completion | 10 per 15 minutes |
| Forced password change | 10 per 15 minutes |
| 2FA verification | 20 per 5 minutes, plus ten attempts per pending challenge |
| Public QR lookup | 60 per minute |

## Audit

Sign-in, forced-change challenges, 2FA enrol/confirm/disable, login 2FA success and failure, logout, password reset request and completion, forced password change, administrator resets, pairing, revocation, operator creations, badge resolutions and permission-relevant failures are recorded in the audit log. Passwords, temporary passwords and tokens are never included.

## Not in the current build

Device pairing (`/devices`, `/pair`) and operator badges (`/operators`) are implemented internally but disabled; those routes return 404 and have no navigation links. A badge identifies attribution only and never authenticates a request.
