# Public front starter files

Keep the private project as the source of truth. Before release, test the export in a separate,
disposable checkout. Allow only the three filenames below. Reject links, shared files, missing files,
invalid UTF-8, zero bytes and private words in names or text. Check the entire set before copying
the checked bytes. Stop on errors and retain the prior version for recovery. Review the whole
destination for stale files and inspect the diff. Follow the [publication checks](open-source.md#docspre-pushmd)
before sharing. A successful export grants no permission to publish.

## .gitignore

````text
.env
.env.*
!.env.example
.private-words
*.log
````

## CHANGELOG.md

````text
# What's new in {{NAME}}

## {{VERSION}} ({{DATE}})

{{USER_CHANGES}}

[Get this release]({{PRODUCT_URL}})
````

## README.md

````text
# {{NAME}}

{{WHAT}}

[Get {{NAME}}]({{PRODUCT_URL}}) · [What's new](CHANGELOG.md)

## Getting started

{{FIRST_USE}}

## Questions and problems

{{HELP}}

## About this repository

The source code is private. Maintainers prepare each release in the private repository.

{{LICENCE}}
````
