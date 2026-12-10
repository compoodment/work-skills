# work-skills

Twenty-six Agent Skills for everyday engineering work that has to be checked, not just claimed: delegating and handing
off, fixing and reviewing, testing and measuring, releasing, writing docs and privacy notices, and designing screens.

Each skill is a short `SKILL.md` that tells an agent what to do and what evidence to show before saying it is done.
Longer material sits in a `references/` folder next to it and is read only when needed. The skills use only the
standard `name` and `description` fields, so they work in any agent that reads the Agent Skills format.

## Install

**Claude Code, as a plugin.** Skills appear namespaced, for example `/work-skills:fix-bugs`:

```
/plugin marketplace add compoodment/work-skills
/plugin install work-skills@work-skills
```

**Claude Code, by copying.** Copy the folders you want from `skills/` into `~/.claude/skills/` (all projects) or
`.claude/skills/` (one project). Copied skills are not namespaced, so check that you have no skill of the same name.

**Codex and other agents.** Copy the folders you want from `skills/` into `.agents/skills/` in a repository, or into
`~/.agents/skills/` for all of your projects. Other agents that follow the Agent Skills format take the same folders in
their own skills directory.

Each skill folder holds its `SKILL.md` and its own `references/`. Skills point to related skills by name; a pointer
only helps if that skill is installed too, and everything else in a skill works without it.

## The skills

### Working with agents and teammates

| Skill | What it does |
|---|---|
| [delegate-to-subagents](skills/delegate-to-subagents/SKILL.md) | Hands work to a helper agent with a brief it can finish alone, then verifies its report. |
| [coordinate-with-teammates](skills/coordinate-with-teammates/SKILL.md) | Claims, splits and reviews shared work, keeps status useful, and asks for decisions as numbered options. |
| [hand-off-work](skills/hand-off-work/SKILL.md) | Hands work over with the facts the receiver needs, and closes each point as delivered, decided or transferred. |
| [decide-with-evidence](skills/decide-with-evidence/SKILL.md) | Settles an open design question by research, measurement, critique and a recorded outcome. |
| [run-recurring-review](skills/run-recurring-review/SKILL.md) | A short regular self-review with evidence per finding and a log that prunes dead checks. |

### Building and fixing

| Skill | What it does |
|---|---|
| [fix-bugs](skills/fix-bugs/SKILL.md) | Reproduces a defect, proves the cause, fixes it once and verifies it on the real entry point. |
| [plan-architecture](skills/plan-architecture/SKILL.md) | Gives each rule one owner, chooses module boundaries and plans the checks for a new layer or format. |
| [make-saves-durable](skills/make-saves-durable/SKILL.md) | Designs saves, autosave and shared updates so a crash or full disk cannot lose work. |
| [review-changes](skills/review-changes/SKILL.md) | Reviews a diff or plan against real callers and closes with a three-line verdict. |
| [merge-changes](skills/merge-changes/SKILL.md) | Lands a reviewed change through the exact gate and verifies what reached main and what is running. |

### Testing and measuring

| Skill | What it does |
|---|---|
| [run-tests](skills/run-tests/SKILL.md) | Chooses and runs checks, reads output cheaply and keeps the first failure. |
| [speed-up-test-feedback](skills/speed-up-test-feedback/SKILL.md) | Shortens feedback time by measuring bottlenecks, selection rules and lane capacity. |
| [replay-user-flows](skills/replay-user-flows/SKILL.md) | Drives whole workflows through real controls and reduces failures to a minimal seeded sequence. |
| [measure-ui-latency](skills/measure-ui-latency/SKILL.md) | Measures input-to-response time and memory, and judges whether a change is a real improvement. |

### Releasing

| Skill | What it does |
|---|---|
| [check-release-candidate](skills/check-release-candidate/SKILL.md) | Produces a GO / NO-GO report with evidence per row, including every way the app starts. |
| [test-windows-installers](skills/test-windows-installers/SKILL.md) | Runs installer and desktop checks on a remote Windows machine, with the traps that cause silent failures. |
| [ship-release](skills/ship-release/SKILL.md) | Runs the ordered steps of a public release and verifies the live tag, asset and download. |

### Docs and privacy

| Skill | What it does |
|---|---|
| [write-readmes](skills/write-readmes/SKILL.md) | Writes docs a newcomer can follow, keeps each fact in one place and keeps private details out of public repos. |
| [design-for-privacy](skills/design-for-privacy/SKILL.md) | A privacy-by-default checklist with editable defaults and a data map. |
| [write-privacy-notices](skills/write-privacy-notices/SKILL.md) | Writes a privacy notice from verified facts of the real system. |

### Design and UI

| Skill | What it does |
|---|---|
| [offer-design-options](skills/offer-design-options/SKILL.md) | Shows real options on one page with a recommendation, then builds the pick and compares it to the mockup. |
| [design-clean-ui](skills/design-clean-ui/SKILL.md) | Simplifies screens so the work leads, without hiding capability. |
| [remove-ai-look](skills/remove-ai-look/SKILL.md) | Removes generic, generated-looking choices and invented claims from screens and copy. |
| [review-ui-motion](skills/review-ui-motion/SKILL.md) | Checks that motion has a reason, never moves the layout, respects reduced motion and finds the bad frame. |
| [stress-test-ui](skills/stress-test-ui/SKILL.md) | Tries a screen with the worst real content and conditions before it ships. |
| [match-reference](skills/match-reference/SKILL.md) | Matches an effect or screen to a reference recording frame by frame. |

## Safety

A skill is instructions that an agent follows, so install skills as you would any software. This pack contains Markdown
only: no scripts, no hooks, no network calls. Read a skill before you install it.

## Contributing

Keep a `SKILL.md` to about 400-650 words and move detail to `references/`. Use verb-first, lowercase-hyphen names, make
the folder name equal the `name` field, and write the description in the third person with what the skill does and
"Use when...". Keep the front matter to the standard `name` and `description`. Write lessons in neutral words, with no
personal names, paths, machine names or quotes from private conversations.

## Licence

MIT. See [LICENSE](LICENSE). Several skills adapt ideas from other public projects in new words; they are credited in
[NOTICE.md](NOTICE.md) with their licences.
