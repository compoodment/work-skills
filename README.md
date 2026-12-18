# work-skills

32 short Agent Skills for building and running software with an AI agent: planning, writing and fixing code, testing,
releasing, docs, privacy and design. Each one covers one job and says what proves that the job is done.

They are written for any project: alone or in a team, an app, a website, a bot, a script or a notebook. They work in any
agent that reads the [Agent Skills](https://agentskills.io) format, such as Claude Code and Codex.

## Install

**Claude Code, as a plugin.** Skills then have a prefix, for example `/work-skills:fix-bugs`:

```
/plugin marketplace add compoodment/work-skills
/plugin install work-skills@work-skills
```

**By copying, for any agent.** Copy the folders you want from `skills/`:

| Agent | For all your projects | For one project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |

Other agents have their own skills folder. Check first that you have no skill with the same name. A skill works on its
own; a link to another skill only helps if you installed that one too.

## Make them yours

You don't need all 32. Pick the ones for work you really do, then ask your agent:

> Use adapt-skills to fit these skills to this project.

It looks up your own details (test command, branch, who approves, where tasks and decisions live) and writes them under
one "Project facts" heading in your `AGENTS.md`, `CLAUDE.md` or README. It asks you only what it can't find. The skills
themselves stay unchanged, so you can update them later without losing your details. Where a skill and your project's
rules disagree, your rules win.

## The skills

### Start here

| Skill | What it does |
|---|---|
| [adapt-skills](skills/adapt-skills/SKILL.md) | Fits these skills to your project: which to install, and one place for your own facts. |
| [start-repo](skills/start-repo/SKILL.md) | Starts or audits a repository with open-source, private and public download templates. |

### Planning and working together

| Skill | What it does |
|---|---|
| [reconcile-requests](skills/reconcile-requests/SKILL.md) | Checks every request against the delivered work and identifies what remains open. |
| [track-work](skills/track-work/SKILL.md) | Keeps tasks, follow-ups and promises in one tracker, or as one Markdown note per task. |
| [decide-with-evidence](skills/decide-with-evidence/SKILL.md) | Settles an open choice by research and measurement, and records the outcome. |
| [delegate-to-subagents](skills/delegate-to-subagents/SKILL.md) | Hands a task to a helper agent with a brief it can finish alone, then checks the report. |
| [coordinate-with-teammates](skills/coordinate-with-teammates/SKILL.md) | Claims, splits and reviews shared work, and asks for decisions as numbered options. |
| [hand-off-work](skills/hand-off-work/SKILL.md) | Hands work to someone else, or to your own next session, so nobody has to ask. |
| [run-recurring-review](skills/run-recurring-review/SKILL.md) | A short regular review of what was repeated, forgotten or went stale. |

### Writing and changing code

| Skill | What it does |
|---|---|
| [write-clean-code](skills/write-clean-code/SKILL.md) | Names for what things do rather than one setup, visible failures, no leftovers. |
| [plan-architecture](skills/plan-architecture/SKILL.md) | Gives each rule one owner and puts module boundaries where they earn their place. |
| [fix-bugs](skills/fix-bugs/SKILL.md) | Reproduces a defect, proves the cause, fixes it once and checks what people really run. |
| [make-saves-durable](skills/make-saves-durable/SKILL.md) | Saves and shared updates that survive a crash, a full disk or two writers. |
| [review-changes](skills/review-changes/SKILL.md) | Reviews a change against its real callers and ends with a three-line verdict. |
| [merge-changes](skills/merge-changes/SKILL.md) | Lands a change through the project's checks and verifies what arrived and what is running. |

### Testing and measuring

| Skill | What it does |
|---|---|
| [run-a-trial](skills/run-a-trial/SKILL.md) | Compares alternatives on the same work and checks the results before recommending one. |
| [run-tests](skills/run-tests/SKILL.md) | Finds and runs the right checks, and keeps the first failure. |
| [speed-up-tests](skills/speed-up-tests/SKILL.md) | Makes a slow suite or CI faster without losing coverage. |
| [replay-user-flows](skills/replay-user-flows/SKILL.md) | Goes through whole workflows the way a person would and shrinks any failure. |
| [measure-performance](skills/measure-performance/SKILL.md) | Measures speed and memory, and tells a real improvement from noise. |

### Releasing

| Skill | What it does |
|---|---|
| [check-release-candidate](skills/check-release-candidate/SKILL.md) | Decides GO or NO-GO for a build, with evidence for every check. |
| [ship-release](skills/ship-release/SKILL.md) | The ordered steps of a public release, then proof that the live one is right. |

### Docs and privacy

| Skill | What it does |
|---|---|
| [write-a-skill](skills/write-a-skill/SKILL.md) | Turns a repeatable job into a skill and tests which requests should activate it. |
| [write-docs](skills/write-docs/SKILL.md) | Docs a newcomer can follow, with each fact in one place and nothing private in public. |
| [design-for-privacy](skills/design-for-privacy/SKILL.md) | Decides what a project may collect, log, send and keep about people. |
| [write-privacy-notices](skills/write-privacy-notices/SKILL.md) | Writes a privacy page from facts checked on the real system. |

### Design

| Skill | What it does |
|---|---|
| [offer-design-options](skills/offer-design-options/SKILL.md) | Shows real options as pictures with one recommendation and records the choice. |
| [design-clean-ui](skills/design-clean-ui/SKILL.md) | Simplifies a screen so the person's work leads, without hiding what it can do. |
| [remove-ai-look](skills/remove-ai-look/SKILL.md) | Removes generic, machine-made choices and invented claims. |
| [review-ui-motion](skills/review-ui-motion/SKILL.md) | Checks that motion has a reason, never moves the layout and finds the bad frame. |
| [stress-test-ui](skills/stress-test-ui/SKILL.md) | Tries a screen with the worst real content and conditions. |
| [match-reference](skills/match-reference/SKILL.md) | Matches a look or effect to an approved mockup, recording, screenshot or live page, side by side. |

## Safety

A skill is a set of instructions your agent follows, so read it before you install it. This pack is Markdown only: no
scripts, no hooks. Skills that merge, publish, delete or start helpers tell the agent to do that only with your
permission.

## Contributing

- **One job per skill**, something a person would ask for on its own.
- **Useful to anyone.** A solo developer, a chat bot, a data project and a larger team should all be able to follow it.
  Label examples as examples, and take them from different kinds of project.
- **Only what a good model would get wrong without it:** traps, defaults, exact commands and formats, and what counts as
  proof. Aim for 150 to 400 words in `SKILL.md`; move detail to `references/` and say when to read it.
- **One layout:** what it is for, the work, Traps, Done when, Read more, Credit. Leave out what doesn't apply.
- **Calm, exact wording.** Say what to do and why. Keep "never" for real harm.
- The folder name equals `name`. The front matter holds only `name` and `description`, which says what the skill does
  and "Use when ...". Test one request that should select the skill and a similar one it should skip.
- No personal names, machine names, paths or quotes from private conversations.

## Licence

MIT, see [LICENSE](LICENSE). Some skills adapt ideas from other public projects in new words; [NOTICE.md](NOTICE.md)
credits them with their licences.
