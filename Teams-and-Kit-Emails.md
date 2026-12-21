# Teams and kit emails

Event teams assign crew to one booking or project and group them into shared subgroups. Kit list emails are sent on demand to the whole team or selected subgroups. Teams and kit emails reuse the booking permissions: `bookings.read` to view, `bookings.write` to create, edit, manage subgroups and send.

## Subgroups

Subgroups are instance-wide. **Audio**, **Lighting** and **Video** are seeded; add more from the team list page. Deleting a subgroup leaves files that referenced it visible to everyone on the event, and members become unassigned from that subgroup.

## Teams

**Bookings -> Event teams** (`/teams`) lists teams with search and paging (25 per page, up to 200) and the subgroup panel.

A team belongs to **exactly one** booking or project. The booking page links **Event team** with the booking preselected; a project page does the same for projects. On a team you can:

- edit its name and notes;
- add a member by choosing an account, a role label (for example FOH, rigger, stagehand) and an optional subgroup;
- remove a member.

One account appears once per team.

## Kit list emails

From a team page, choose **Send kit list**. This is on demand only; no scan route, scanner client or booking workflow sends email, and nothing sends email on a scan event.

Options:

- **Recipients** - the whole team (`all`), or selected subgroups (`subgroups` with subgroup ids). Only active team members with an email address receive it, deduplicated case-insensitively. With subgroup scope, only members assigned one of the chosen subgroups receive it; a selection with no recipients is refused with a form error.
- **Include notes** - booking and line notes.
- **Include PAT warnings** - expired or failed PAT for allocated gear.
- **Include shortages** - availability shortages for the booking window.
- **Attach PDF** - a branded kit list PDF built with the instance letterhead and logo.

Content is grouped by discipline: Audio, Lighting, Video, Rigging, Power, Cables and Other. Model category discipline, asset category discipline and cable lines decide the group.

Mail goes through the instance SMTP settings from [Settings reference](Settings-Reference). Every attempt writes a row in the send log (`kit_email_logs`) with recipients, options, scope, sender, status and any error. A failed send is logged and returned as a form error. The team page shows that team's log, and `/teams/email-log` lists recent attempts across teams. Each send and failure writes an audit row.

Kit email logs are viewable by anyone with `bookings.read`.

## Event files and subgroups

[Event files](Event-Files) tagged with a subgroup are visible only to that subgroup's team members, plus accounts with `bookings.write`. This is why members should be given a subgroup where appropriate.

## Limits

- Team membership does not assign work or schedule shifts; it is a list with subgroups for this event.
- A member can belong to only one subgroup per team (the form offers one subgroup per member).
- There is no per-member email preference or unsubscribe; unsubscribing is removing the member or having no email on the account.
