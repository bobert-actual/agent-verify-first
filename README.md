# agent-verify-first

A short set of rules for LLM agents that report on, or change, live systems. It exists because agents give *fluent guesses* when they haven't read the actual record, and they make promises they have no way to keep.

The rules were written for the agents in my home lab and grew out of two things: a cluster of real errors one agent made over about a day, and a second agent that kept promising work ("I'll bring it at noon") with nothing to carry the promise forward.

- [`VERIFY-FIRST.md`](VERIFY-FIRST.md): the seven rules, plus a block you can paste into an agent's standing instructions.
- [`PROCESS-REFINEMENTS.md`](PROCESS-REFINEMENTS.md): nine concrete mechanisms (gates, templates, wrappers), ranked by prevention value per cost of adoption, and the error classes they map to.

## The idea in one paragraph

Fluent output is not evidence. A claim about a live system is only as good as the record the agent actually opened this turn. So make the record visible in the message: tag each claim `[READ]`, `[INFERRED]` or `[UNKNOWN]`, name the deciding record before diagnosing, never promise without a mechanism, and only use status words like "done" or "fixed" after a read taken *after* the change shows it.

## Why instructions, not reminders

An agent that doesn't carry memory between messages will not reliably remember a reminder given in chat. Rules like these need to sit in its standing instructions (the system prompt or an always-loaded rules file) so they are loaded on every turn. A reviewer who checks work against the live machine before a human runs anything adds the second layer.

## Status

These are working rules, not a tested or benchmarked method. I haven't measured how much they reduce errors; the error classes below are real incidents, and each mechanism was proposed against one of them.

## License

MIT. See [LICENSE](LICENSE).
