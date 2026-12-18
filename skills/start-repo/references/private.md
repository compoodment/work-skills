# Private starter files

Omit the public release section and public editing rule and skip docs/release.md unless maintaining a public front.

## .claude/skills/README.md

````text
Keep project workflows here only if this directory is used by the project.
Share one source across tools and verify that each resolves to the same files.
````

## .gitignore

````text
.env
.env.*
!.env.example
.private-words
*.log
````

## AGENTS.md

````text
# Working on {{NAME}}

{{WHAT}}
Read [README.md](README.md) first. {{OWNER}} maintains this project.

- {{RULE}}
- Never test against live data or commit secrets.
- Edit public files in this repository's `public/` folder only.
- Run `{{CHECK_COMMAND}}` from the repository root.
````

## README.md

````text
# {{NAME}}

## What it is

{{WHAT}}

## How it runs

{{REQUIREMENTS}}

From the repository root, run

```sh
{{FIRST_COMMAND}}
```

{{EXPECTED_RESULT}}

## How to change it

{{CHANGE_STEPS}}

Run `{{CHECK_COMMAND}}` before submitting a change.
See [tests](tests/README.md) and [project notes](docs/README.md).

## Public releases

Prepare README.md, CHANGELOG.md and .gitignore in `public/`.
Export only these files to a separate checkout using [the release procedure](docs/release.md).
Review the entire checkout and run {{PUBLIC_CHECKS}} before publication.

## Owner

{{OWNER}}

{{HELP}}
````

## docs/README.md

````text
# {{NAME}} project notes

Start with [how to run and change the project](../README.md).
See [tests](../tests/README.md) for the checks.

Add a link here for each new topic. Record choices that affect future changes
in [decisions](decisions/README.md).
````

## docs/decisions/README.md

````text
# Decisions

For each lasting choice, add a file named `YYYY-MM-DD-short-title.md`.
Link it here and mark any earlier decision it replaces.

Copy this outline into the new file.

```markdown
# Short title

Date, owner and status

## What needed a decision
What problem or constraint prompted the choice?

## What we chose and why
Which alternatives did we consider? What ruled them out?

## Consequences
What changes for users and maintainers? When should we reconsider?
```
````

## tests/README.md

````text
# Checking {{NAME}}

Follow the [setup instructions](../README.md#how-it-runs), then run
`{{CHECK_COMMAND}}` from the repository root.

{{CHECK_RESULT}}

Use disposable folders and invented data. For a bug fix, show that the
test fails before the fix and passes afterwards.
````

## docs/release.md

````text
# Prepare a public release

Use {{EXPORT_PROCEDURE}} from the private root with a clean, separate destination.
Check both repository roots and reject nested checkouts. Accept only README.md,
CHANGELOG.md and .gitignore from public/. Reject links, binary files and missing
inputs. Scan filenames and UTF-8 content against a private list outside both trees.
Block the whole export on any match or check failure.

Test with a disposable copy first. Plant a fake blocked word in the last file
and verify the destination stays unchanged. After a successful trial, compare
all files including hidden ones. Check for stale files and review the public
history before requesting approval to publish.
````
