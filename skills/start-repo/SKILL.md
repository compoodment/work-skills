---
name: start-repo
description: Sets up a new Git repository or audits an existing layout against a starter set. Use when starting a project, separating public downloads from private source or checking repository structure. For README edits alone use write-docs.
---

# Start or check a repository

Choose the audience first. Confirm any unclear ownership, publication terms and licence with the project owner.

## The work

1. Inspect hidden files and run `git rev-parse --show-toplevel` from the closest existing directory.
   Distinguish an absent repository from permission or other errors. Stop on unexpected errors.
2. **For a checkout or populated folder, give a review only.** Check branch settings and `git worktree list`
   in a checkout. Compare contents, including hidden files, with the appropriate set. Respect deliberate
   differences. Leave files and branches alone and skip project commands.
3. **For a new project**, use an approved empty directory outside other checkouts. Run `git init -b main`
   there unless the project specifies another branch. Each heading in a set names a relative file to create
   from the block below it. Replace double braces and their contents with verified project facts.
   - [Open source](references/open-source.md) shares code and contribution instructions. Obtain the full approved licence.
   - [Private](references/private.md) keeps source, tests and decisions together. Local projects need no remote.
   - [Public front](references/public-front.md) offers downloads and help. Prepare this set under an empty
     `public/` in the new private project. For an existing producer, propose integration there first.
4. Adjust ignored outputs and test locations to the toolchain. Check links after moving files.
   Leave commits, remotes and publication for separate approval.

## Traps

An ignored file can already be tracked. Check the index and history before sharing anything.
Keep other worktrees outside the project so builds cannot include them.

## Done when

For reviews, give each gap's path, evidence and proposed fix. For new projects, list files and adaptations,
check `git branch --show-current`, search generated files including dotfiles for `{{`, and try safe first-use
and test commands with disposable data. Report missing answers and untested steps. Block publication on either.
