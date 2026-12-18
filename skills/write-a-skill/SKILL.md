---
name: write-a-skill
description: Writes or revises a SKILL.md for one repeatable job and checks that it guides the right requests. Use when creating a skill, splitting a broad one or correcting a skill that gets picked for the wrong work. Use adapt-skills for project settings.
---

# Write a skill

Start with a request someone actually made and the result they needed. Keep steps that prove one result together.
If someone could ask for either half alone and each has its own proof, split them.

## The work

1. **Check the neighbours.** Read the closest descriptions. Extend the skill that already owns the job. Write down
   one request that should select it and one similar request that belongs elsewhere.
2. **Name the task.** Use a short verb phrase in lowercase with hyphens. In the folder's `SKILL.md`, put only
   `name` and `description` between two lines of `---`. Match the folder name exactly. Describe the outcome in
   third person, then say "Use when ..." with words from likely requests. Exclude the near miss.
3. **Teach the hard parts.** Give the order, limits on authority, when to stop and what evidence to return.
   Keep the common path here. Put occasional detail in `references/` and link directly where the reader needs it,
   saying when to open it.
4. **Write traps as cause and effect.** Say what triggers the mistake, what goes wrong and how to prevent and
   check it. For example, a test filter can select nothing and still exit successfully. Check the count and names.

## Traps

A reference may be skipped. Keep permissions and checks that apply to every run in the main file. A missing
companion skill should leave the instructions usable.

## Done when

Parse the front matter, check the folder name and follow each link, including links back from other skills.
Try both requests against the descriptions alone. Then follow the skill on a small authorised task from a fresh
start. Show the promised result and its proof. Fix any step that required guessing.
