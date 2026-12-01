# writing

An agent skill that makes a coding agent write prose the way I do, not the way a
model does by default. It covers pages on disk (docs, guides, READMEs, release
notes, changelogs) and replies in chat, commit messages and PR descriptions.

The rules come from real corrections: sentences I rejected in agent drafts, and
the replacements I accepted.

## Layout

```
skills/writing/
  SKILL.md                   work order, sentence rules, banned words, docs shape, hand-off
  references/
    checklist.md             the per-statement check, run on the whole page before hand-off
    before-after.md          rejected sentences with the replacement that passed
    tone.md                  reply voice: shape, attributes, lexicon, channels
    voice-rules.md           reference pages, dev notes, changelogs, PR text
```

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), in any project or globally:

```bash
npx skills add astraldev/writing
```

Or clone this repo and link the skill folder into the agent's skills directory.
For Claude Code:

```bash
ln -s "$PWD/skills/writing" ~/.claude/skills/writing
```

A project's own writing rules outrank this skill on project specifics such as
person, address and vocabulary. The sentence-level rules apply everywhere.
