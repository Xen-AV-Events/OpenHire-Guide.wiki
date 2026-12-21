# Install and first run

## Prerequisites

- Node.js **24 or newer** (the package requires `>=24.0.0` for `node:sqlite`).
- A writable data directory. The default is `data/` beside the working directory.
- Optional: an SMTP server, and PostgreSQL if you do not want SQLite.

## Build and start

From the repository root:

```bash
npm install
npm run build
npm start
```

On the first start OpenHire is in **setup mode**. The console prints:

```
Setup token: <token>
```

Open `http://localhost:3000` (or your configured host and port). The first-run page points to `/setup`. Enter the setup token to unlock the wizard. The token is generated per process, held in memory only and invalidated by a restart.

While setup is incomplete, `GET /setup` and its other setup routes are the only application routes that answer; everything else is unavailable.

## Browser setup wizard

The wizard asks for the same information in both setup paths:

1. **Database** - SQLite file path, or a PostgreSQL URL. **Test connection** validates the connection and applies migrations to the target. If the target differs from the database the server started with, completion reports that a restart is required.
2. **Administrator** - username, email address and password. Passwords use Argon2id hashing and must be at least 12 characters; obvious common passwords and passwords equal to the username or email are rejected. Two-factor authentication is enrolled later from `/account`.
3. **Company** - company name (required), contact email and phone, postal address, return instructions, website and accent colour. A logo is optional: SVG is preferred, and PNG and JPEG are accepted. Nothing is pre-filled with a literal company name.
4. **Settings** - timezone, public base URL, upload size cap and allowed file types, and the default turnaround buffer in minutes.
5. **Email** - optional SMTP host, port, TLS, username, password and From address. **Test send** reports failures as a clear message rather than a stack trace. SMTP settings saved here take effect immediately after setup completion; later edits to the config file require a restart.
6. **Review** - read-only summary, then **Finish**.

Setup validates input at the boundary and finishes in one transaction. It writes:

- the `admin` role and its permissions;
- the administrator account with an Argon2id password hash;
- the primary company and instance settings;
- a logo, if uploaded, under `<dataDir>/uploads/logos/` with a random name;
- an audit entry `setup.complete`;
- `setup_complete = 1`.

It then writes `data/config.json` (or `OPENHIRE_CONFIG`) with restrictive permissions containing the database, SMTP values and the settings needed on the next start. Secrets never go into the database or logs.

The setup session cookie (`openhire_setup`, 30 minutes, `HttpOnly`, `SameSite=Strict`, `Path=/setup`) is exchanged for the once-only setup token. Unlock attempts are rate limited: five attempts per five minutes per IP. Every setup write also needs the `x-setup-csrf` token returned by unlock. After completion the setup routes return `404`.

## Terminal setup

```bash
npm run setup
```

The terminal wizard asks the same questions, masks the password and prints the created administrator, company and config path when done. It drives the same `SetupService` as the browser wizard, so the resulting database tables are normalised-identical.

For scripted installs, set `OPENHIRE_SETUP_*` variables; when any are present the TUI runs non-interactively. Common variables are listed in [Configuration and database](Configuration-and-Database). The important ones are:

```text
OPENHIRE_SETUP_DB_DRIVER
OPENHIRE_SETUP_DB_FILE or OPENHIRE_SETUP_DB_URL
OPENHIRE_SETUP_ADMIN_USERNAME
OPENHIRE_SETUP_ADMIN_EMAIL
OPENHIRE_SETUP_ADMIN_PASSWORD
OPENHIRE_SETUP_COMPANY_NAME
OPENHIRE_SETUP_TIMEZONE
OPENHIRE_SETUP_PUBLIC_BASE_URL
OPENHIRE_SETUP_UPLOAD_MAX_MIB
OPENHIRE_SETUP_ALLOWED_FILE_TYPES
OPENHIRE_SETUP_TURNAROUND_BUFFER_MINUTES
OPENHIRE_SETUP_ACCENT_COLOR
OPENHIRE_SETUP_SMTP_HOST / _PORT / _SECURE / _USER / _PASSWORD / _FROM
```

Run the setup command once per instance. It refuses to run again unless `--reconfigure` is passed; that flag currently reports that reconfiguration is unavailable and exits without changing the instance. Use the web settings pages after setup instead.

## What happens after setup

`GET /` is no longer a landing page: a signed-in session is redirected to `/home`, and everyone else to `/login`. `GET /login` asks for username or email and a password only. A signed-in visitor with a local `next` link sees a small "Signed in as ..." panel with **Continue** and **Sign out** so a link can be followed safely.

The first administrator can set an optional display name at `/account`, and administrators can open `/settings` and `/companies` to finish the branding and settings described in [Companies and branding](Companies-and-Branding).

## Empty or missing logo

Logos are optional. A company with no logo shows an initial in the interface, and PDFs and labels fall back to text letterhead. `GET /branding/logo` and `GET /branding/favicon` serve the primary company's artwork; `/favicon.ico` redirects there. Logos and favicons are capped at 1 MiB. An SVG must be a complete `<svg>` document and is rejected if it contains scripts, event handlers, external references, `javascript:` URLs or embedded HTML.

## If a step is refused

- **Setup token wrong or expired** - restart the server and use the new token printed to the console.
- **Database connection fails** - check the SQLite directory permissions or PostgreSQL URL; the setup error names the problem without exposing secrets.
- **SMTP test fails** - the message is the transport reason. You can finish setup without email and add SMTP later.
- **Password rejected** - minimum 12 characters, not the same as the username or email, and not an obviously common password.

Next: [Your first week](Your-First-Week) or [Configuration and database](Configuration-and-Database).
