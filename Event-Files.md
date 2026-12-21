# Event files

Event files give a booking or a project a small file space for paperwork, plans and photos: rig plans, stage plots, patch sheets, risk assessments, delivery notes. Listing and downloading need `bookings.read` plus visibility; uploading and replacing need `bookings.write`.

## Where to find them

- **Bookings -> Event files** (`/files`) lists files for the event you can see; the booking and project pages link **Event files** filtered to that event (`?bookingId=` or `?projectId=`).
- **New file** (`/files/new`) chooses a booking or project, an optional subgroup, a display name and a file.

## Visibility and permissions

- `bookings.write` sees every file on the event and may upload or replace.
- A file with **no subgroup** is visible to any account with `bookings.read`.
- A file **tagged with a subgroup** is visible to accounts that are members of an event team for that booking or project in that subgroup, plus accounts with `bookings.write`. Other readers get `403` on the detail page and download.
- There are no public links. Signed-out browser requests redirect to `/login?next=...`; JSON callers get `401`.

Downloads set `Content-Disposition: attachment`, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store` and the stored content type. Storage names are random UUIDs with the original extension and are never shown to users.

## Limits and validation

- **Allowed extensions** come from the instance setting `allowed_file_types`, configured on **Settings**. The default is `png`, `jpg`, `jpeg`, `svg`, `pdf`; add extensions such as `txt`, `csv`, `xlsx`, `docx`, `vwx`, `zip`, `md`, `gif` as needed (1-20 extensions).
- **Per-file size cap** is the instance `upload_max_bytes` from Settings. The browser encodes the chosen file as base64 before posting.
- **Per-event total cap** is twice that value, computed from the current versions of the event's files. Replacing a file counts the replacement instead of the old version.
- **File signature check** - known formats are matched against their signature (PDF, PNG, JPEG, GIF, ZIP-based XLSX/DOCX/VWX/ZIP); text formats reject NUL bytes. A mismatch is refused with a form error on the file field.

## Version history

The file list holds the display name, event, subgroup and current version. Each version keeps the original filename, stored file row, uploader, time and an optional change note.

**Replace** (`POST /files/:id/replace`) adds a version and makes it current; earlier versions stay listed on the detail page with who changed it and when, and remain readable in `files`. The download always serves the current version. Each version has its own stored file with random storage name, SHA-256, byte size and content type under `<dataDir>/uploads/events/`.

## Limits

- Files are stored on disk under the data directory; back them up with the database (see [Updating and backups](Updating-and-Backups)).
- There is no per-file delete in the UI; replacing is the normal correction.
- The body limit on upload routes is 32 MiB, so the instance upload cap should stay well below that.
