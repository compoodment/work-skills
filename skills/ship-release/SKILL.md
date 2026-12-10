---
name: ship-release
description: Runs the ordered steps of a public software release - version, changelog, a pinned candidate, tag, draft with tested assets, secrets and licence checks, then verification of the live release and download. Use when releasing, tagging, publishing to GitHub or a package registry, writing a changelog or release notes, or planning code signing.
---

# Ship a release

Publishing is outward-facing and hard to undo. Start a release, and publish it, only on the owner's explicit go. A build
that has not passed your qualification checks ([check-release-candidate](../check-release-candidate/SKILL.md)) does
not reach this step.

## 1. Version, changelog, tag

- **Version first.** Bump the version before building anything for the release: manifest and lockfile together,
  one commit. If the format of saved data changed since the last release so that old files no longer open,
  that is a larger version step than the commit count suggests. Measure what changed since the last tag (commits,
  features, data format) and propose the version with those numbers.
- **Pin the candidate.** Record the commit, version, expected test scope and package digest, and work from that commit
  in its own working copy while the main branch keeps moving. A fix found during qualification goes on a short-lived
  release branch, which makes a new candidate (new commit, package, proof).
- **Changelog against what ships.** Write it for the final candidate, not from memory of the work. If writing it
  changes the source, rebuild and recheck the artifact. Format: [references/changelog.md](references/changelog.md).
- **Tag the checked commit** explicitly, at publishing time.

## 2. Assets and notes

- Build the release assets once from the pinned commit. The downloadable bytes must match the checksums you tested.
- If the host makes releases immutable (check your host), attach every tested asset to a **draft** first, then publish:
  published assets cannot be changed afterwards.
- Notes link the checksum file and the exact commit. They do not copy a hash, because notes stay editable and a copy
  can drift.
- Scan the whole history for secrets. List licences and notices for every bundled dependency, font and icon. Check
  that no machine names, paths, personal names or private quotes are in the tree, the history or the artifacts
  ([references/public-hygiene.md](references/public-hygiene.md)).
- Sign binaries and installers with a timestamp where your platform expects it. Unsigned installers trigger strong
  warnings on some systems. Rules, prices and eligibility change often, so check the current ones.

## 3. The whole site, not only the download

A release updates everything a reader sees, from the same checked build: the home page description and screenshots,
the docs (menus, keys, commands), the changes page and every page that names a version. Before handing the site over,
read each page as a newcomer and list what still describes the previous release.

## 4. After publishing

Both checks are read-only. Test that they reject a wrong tag and a wrong link before you rely on them
([references/verify-live-release.md](references/verify-live-release.md)).

- The tag, resolved to its commit, equals the pinned commit.
- The downloaded asset's SHA-256 equals the recorded digest.
- After the site deploys, follow its live download button as a reader, check the version shown, and hash those bytes
  again.
- On any mismatch, hold the announcement and say which URL or digest differed.

## When a release breaks

Fix forward with a new version rather than rolling back. A notice inside a broken build may never be seen, so for a
serious regression the download page and the old release's notes name the affected version, what to avoid and where
to follow the fix. Keep the old URL and its history. Never leave a known data-loss build as the recommended download
while the fix is pending.
