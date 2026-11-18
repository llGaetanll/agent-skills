# agent-skills

Skills for coding agents — design knowledge that is worth having in every
project rather than in one repo's docs directory.

One directory per skill under `skills/`, each with a `SKILL.md` carrying `name`
and `description` frontmatter, plus a `references/` directory for the detail the
agent should load only when it needs it.

| Skill | What it covers |
| --- | --- |
| [state-machines](skills/state-machines/SKILL.md) | Building a program as a deterministic machine: events in, actions out, IO at the edge, replayable logs, pattern-based tests. |
| [rust-style](skills/rust-style/SKILL.md) | House style for Rust: rustfmt on nightly with item-level imports, a pre-commit hook, spacing, tracing-only logging, and when comments get written. |
| [web-projects](skills/web-projects/SKILL.md) | How a web project is laid out and run: a service per container, a port scheme that keeps projects on one machine apart, HTML sketches, and two scripts — dev and deploy. |

## Using them

Symlink or copy a skill into a project's `.claude/skills/`, or into
`~/.claude/skills/` to have it everywhere:

```sh
ln -s "$PWD/skills/state-machines" ~/.claude/skills/state-machines
```

The agent picks a skill up from its `description`, so that field is the part
that decides whether a skill is ever used. Write it as a list of situations and
trigger words, not as a summary.
