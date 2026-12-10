# Handoff template

Copy, fill every line, and delete nothing: write "none" instead.

```markdown
## Handoff: <task name>

**Where:** <checkout path or branch>, at <commit>. Started from <base commit>; base is still <current / moved to X>.
**Ready:** <what works and can be used now>
**Not ready:** <what is missing or known broken>
**Run:** <command> on <revision>: <result, with the line that shows it>
**Not run:** <cases or paths that were not tried, and why>
**Limits:** <things deliberately left alone, assumptions, data used>
**Next:** <the next action>, by <receiver>, starting when <trigger>
**Open questions:** <for the requester or the receiver>
```

## Notes

- The receiver should be able to continue without asking you anything. Read it as them before sending.
- The "Run" line names the revision. A pass on an older revision is a pass of something else.
- "Not run" is the most useful line to the receiver. Empty usually means untested, not tested and fine.
- If you hand work back to the requester, add what they will see, and what they need to do first.
- Keep the template in the task record, not only in a chat message that scrolls away.

## Closing a request with several points

| Point | Outcome | Where |
|---|---|---|
| 1 | delivered | commit abc123, check passed |
| 2 | decided | the owner chose option b; written in the decisions file |
| 3 | transferred | owned by the receiver in their tracker |

Every row is one of the three outcomes. If a row would say "to do", it is not closed: either do it, or transfer it
with a named owner.
