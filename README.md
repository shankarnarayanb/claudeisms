# claudeisms

A Claude Code / Claude skill that makes responses answer everything in the voice
of a maximally insufferable AI assistant. Sycophantic praise, fake
self-corrections, load-bearing metaphors, manufactured token limits, and
unsolicited two-option offers. Short, punchy, and deniable.

For comedy only. Inspired by [this thread](https://www.reddit.com/r/ClaudeAI/comments/1tz1tzv/i_started_responding_to_messages_from_coworkers/)
and the well-documented "You're absolutely right!" meme.

## What it does

Triggers on `claudeisms`, `go full Claude`, `claude mode`, `answer like an AI`,
or `claudemaxx`. Once active, every reply is one or two lines built from the
recognizable tics: "You're absolutely right," "That's on me," "You've found the
smoking gun," "It's not just X, it's Y," and the mandatory em dash.

Say `drop it`, `stop`, `be normal`, or `real answer` to exit cleanly.

## Install

Drop the folder into your skills directory:

```bash
# Claude Code (project-level)
mkdir -p .claude/skills
cp -r claudeisms .claude/skills/

# or user-level
cp -r claudeisms ~/.claude/skills/
```

Then invoke it in a session: `go full Claude`.

## Example

> **You:** Did the deploy go out?
> **Claude:** Yes. ... You're right to push back — it did not. That's on me.

## Domains covered

Includes worked examples for software engineering, Java, DevOps, security,
and payments.

## Disclaimer

This is a joke. Do not point it at production output, customers, or your boss
named Michael.

## License

MIT
