# Open source starter files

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
Read [README.md](README.md) first, then [CONTRIBUTING.md](CONTRIBUTING.md).
{{OWNER}} maintains this project.

- {{RULE}}
- Keep personal details and local settings out of commits. Test with disposable data.
- Run `{{CHECK_COMMAND}}` and complete the [privacy checklist](docs/pre-push.md) before pushing.
````

## CONTRIBUTING.md

````text
# Contributing

For a bug, include the version, steps to reproduce it and what you expected.
Use made-up data and remove personal details from examples.

Start with the [install instructions](README.md#install). Keep each change focused,
add a test that shows the behaviour and update the affected guide.

Run `{{CHECK_COMMAND}}` from the repository root and follow the
[privacy checklist](docs/pre-push.md) before pushing. In the pull request,
explain what changed and how you checked it.
````

## LICENSE

````text
{{LICENCE_TEXT}}
````

## README.md

````text
# {{NAME}}

{{WHAT}}

## Install

{{REQUIREMENTS}}

```sh
{{INSTALL_COMMAND}}
```

## First use

```sh
{{FIRST_COMMAND}}
```

{{EXPECTED_RESULT}}

See the [guides](docs/README.md) for more examples.

## Help and contributions

{{HELP}}

To suggest a change or run the checks, read [Contributing](CONTRIBUTING.md).
{{OWNER}} maintains this project.

## Licence

[{{LICENCE}}](LICENSE)
````

## docs/README.md

````text
# {{NAME}} guides

- [Install and try it](../README.md#install)
- [Make and test a change](../CONTRIBUTING.md)
- [Check privacy before pushing](pre-push.md)
````

## docs/pre-push.md

````text
# Before publishing

Review every outgoing commit, including filenames, author and committer details,
messages and trailers. Inspect images, metadata, source maps and packaged files.
Run `gitleaks git --redact --log-opts="--all" .` from the root.
Use a nonempty private word list outside the checkout with one literal per line
and no blanks. For every revision from `git rev-list --all`, run
`git grep -aiqF -f "$PRIVATE_WORDS" "$revision" --` with the list path and revision set.
Exit 1 means no match. Stop on a match, missing input, missing history or tool error.
A later edit leaves old copies accessible. Get security review before first publication.
````
