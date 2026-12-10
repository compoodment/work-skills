---
name: write-privacy-notices
description: Writes and checks the privacy page or notice of a public app, site or service so it says plainly and truthfully what is kept today, where, for how long and in what form, based on verified facts from the real system and its host. Use when adding or updating a privacy page, declaration or privacy line, or when asked whether a site's privacy text is right.
---

# Write privacy notices

A privacy notice is a factual claim about a system. It is wrong the moment it describes a setup nobody verified, and
people act on it. Write it from what the system actually does, today. This is writing guidance, not legal advice: some
places require specific wording or disclosures.

Decide what the system should do first with [design-for-privacy](../design-for-privacy/SKILL.md); this skill
describes it.

## What the notice says

- What is kept, where, for how long and in what form: logs and backups included.
- Who is responsible, by name or role, where the law or the platform requires one.
- What people post to be seen (an issue, a comment) is public, and the notice says so.
- How mail is handled, in one sentence, such as "kept no longer than needed to handle your message, then deleted."
- Only what is true now. A dated "until last spring the logs held..." history is more than readers need; leave
  history to the changelog.
- Describe the whole path, not only the happy one: what the error handler and the crash hook keep.

## Where the facts come from

Do not guess the hosting facts. Ask whoever runs each system, or read its configuration, and write down the answers
before drafting. A checklist: [references/facts-to-collect.md](references/facts-to-collect.md). If you cannot confirm a
fact, leave it out or say "not yet confirmed" in your report; do not put it on the page.

## Verify before publishing

1. Take the data map from design-for-privacy (or build one) and compare each row with the draft.
2. Run a real request or run through the app, then read the actual output: the log line, the stored record, the report.
3. Run an error path the same way.
4. Check each retention period against the host's real setting, not its documentation.
5. If the system changed, say so in the same change as the notice.

## Wording

- Plain sentences a visitor can follow on a phone. Say "we do not keep X" only when you checked.
- One home for each fact. A shared service's behaviour (a mail server's blocklist, a CDN) is described on that
  service's page, not repeated on every project page that passes through it.
- Use the closest page you already trust as the model for structure, and keep the same terms across your pages.
- Do not claim more than you do, and do not hide a retention period inside a paragraph.

Reading it as a stranger: [write-readmes](../write-readmes/SKILL.md) has the newcomer checklist.
