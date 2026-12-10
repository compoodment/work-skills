---
name: design-for-privacy
description: Applies a privacy-by-default checklist when an app, site or service collects, stores, logs, sends or shows data about people - maps every place their data passes through, keeps only allowlisted fields, avoids plain IP addresses, previews anything that leaves the machine, limits retention and keeps secrets out. Use when building or changing crash or bug reports, logs, counters, support intake, update checks, accounts or any network feature, or when privacy is raised.
---

# Design for privacy

This is a template. The rules in [references/defaults-to-edit.md](references/defaults-to-edit.md) are strict defaults;
your project may set different limits, such as a different retention period, and that is fine as long as you write the
choice down and follow it. This is engineering guidance, not legal advice: your obligations depend on where your users
are and what you collect.

## Start from the people

Decide who counts as "people" (app users, site visitors, anyone who writes to you or opens an issue), and what is
yours to protect: what your apps write and send, what your site builds contain, what you copy or keep from reports.
Servers, mailboxes, backups and third parties belong to whoever runs them, but adding a new third party needs a reason.

## Map the data before it ships

List every place a person's data passes through, and for each record what is written, where it goes, how it is
transformed and when it expires:

- what the app writes on the person's machine;
- what it sends, and to whom;
- what a bug report or "copy details" holds;
- what the site loads (fonts, scripts, images from elsewhere);
- what the host and any relay log;
- what you keep from support requests.

A table to fill in is in [references/data-map.md](references/data-map.md).

## Rules of thumb

1. **Collect less.** Prefer no analytics, tracking cookies, fingerprinting or access logs. A cookie or session id
   only for a feature that needs it, ended when done. Check any outside service before adding it.
2. **No plain IP addresses in records.** Drop them. If a counter needs one, count in memory for minutes, or store a
   keyed hash or an address masked to a network prefix, with the key kept out of the data. Security blocklists are
   a separate case with their own reason to keep an address.
3. **People see what they share.** A bug report shows its text before it leaves, defaults to diagnostic fields, and
   puts anything that can hold a path, file name or their own words behind an explicit opt-in. Test it with a fake
   address, user name and project path.
4. **Expire what you keep.** Logs, counters, reports, temporary files and every copy of them have a retention limit.
   Local crash notes stay bounded.
5. **Public on purpose stays public.** What people post to be seen is public. Copy out of it only what you need.
6. **Secrets stay out** of logs, crash notes, commits, site builds, packages and chats.
7. **The privacy page tells the truth today:** [write-privacy-notices](../write-privacy-notices/SKILL.md).

## Check the paths that are easy to forget

- Every fallback path: an error handler or crash hook can record more than the normal path does.
- Allowlist named fields. Keep referrers, query strings, cookies, authorization headers, client hints, language and
  form text out of logs, and use fixed error codes where a diagnostic would copy a request or someone's text.
- Run a real sample and an error path through the system and read what was written, before updating the privacy page.
- Trimming the home folder to `~` in a report still leaves project and file names behind. Treat those as personal.

Worst-case content to test with: [stress-test-ui](../stress-test-ui/SKILL.md) for the preview screen, and
[fix-bugs](../fix-bugs/SKILL.md) when a leak is found.
