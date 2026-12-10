---
name: write-readmes
description: Writes and restructures READMEs, docs pages and agent instruction files so a newcomer understands the project, each fact has one home, and nothing private leaks into a public repo. Use when creating or changing a README or docs page, documenting a service, script, site or folder, splitting a doc that grew too long, or checking a doc before the repo goes public.
---

# Write READMEs

Good docs answer: what is this, where is it, how do I run it, how do I change it, how do I get it back when it breaks,
and why was it built this way? They don't re-explain code line by line, because that goes stale: link the file or
function instead.

## Shape

- **README.md** is the project page, at most about 150 lines, with these headings: What it is, Where it lives, How it
  runs, How to change it, How to recover it, Decisions and why, Owner, More (links to topic files).
- **docs/<topic>.md**: one subject per file, named for it. Split a README past about 150 lines, or a topic file past
  about 400 lines. Avoid files under about 50 lines; tiny files scatter a subject.
- **Agent instruction file** (AGENTS.md or similar): 5 to 15 lines per project folder. What the folder is, "read the
  README first", the few rules never to break there, and the owner. Never a copy of the README. Always-loaded files
  stay small because they cost tokens on every turn.

## Rules

- **One fact, one home.** Elsewhere, link to it. Two copies that disagree are the worst mistake a doc can make.
- **Current state only.** History and old names go to version control or a changelog. Keep the decision and its reason.
- **Update the doc in the same change** that alters what it describes.
- **Never in a doc:** passwords, keys, tokens, or private details about a person.
- **Read it as a newcomer, on a phone.** Open with one or two sentences saying what the thing is, in words someone
  who has never seen it knows. Name the supported systems, the version and the maturity (for example alpha).
  Every "below", "here" and "this" points at something already named. Every command says what it does and where
  to run it. Every label or code is explained or removed. Define each real term where it first appears. Drop
  "just", "simply" and "obviously".
- **After fixing one unclear phrase, search the whole site or docs for the same phrase.**

## Public repositories

Anyone can read the tree and its history. Before the first push, check both
([references/public-checklist.md](references/public-checklist.md)): no machine or host names, addresses, ports,
paths, personal names, accounts or email addresses (commit author lines and trailers included), and no quotes from
private conversations. State decisions in neutral words.

## Restructuring a doc

1. Read it all and list its facts by heading.
2. Give each fact its one home: README, a topic file, or the changelog for history.
3. Move, do not rewrite. Keep the original wording of decisions.
4. Leave links where facts left, check every link (including relative links inside moved text) and commit it as one
   change.

## Credit

The newcomer-reading rules (plain opening, defined terms, nothing the reader has not met, dropped filler words) are
adapted from the charles-eli14 skill in charles-skills by Charles Liu (MIT). See NOTICE.md.
