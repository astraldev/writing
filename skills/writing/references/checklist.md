# Editing checklist

Run this on the whole page before handing it back. Every item is a check on what
is on disk, not a plan to run later. Where an item says grep, work out the pattern
for the stack at hand and run it. An item whose grep cannot match the page has not
passed, it has not been run.

Report the list back with evidence: the line, the grep, or the diff hunk.

Every item serves the two moves in the skill: expand each statement until a cold
reader follows it, and cut the statements that are irrelevant. An item that does
not apply to the page is reported "not applicable" with the reason. Never add
text so that an item has something to pass.

## Structure

- The page's job is stated in one sentence, and every section serves it.
- A page that mixes jobs was restructured first, before any sentence was edited.
- A task passage runs instruction, sample, one line of why. A concept passage
  shows its example before its rule.
- Headings name what the reader does or sees, not a bare noun or a mechanism.
- No section repeats a fact another page already owns, and no two sections repeat
  each other.
- Every anchor other pages link to still exists. Grep for inbound links before
  renaming a heading.
- Where the project separates guides from reference: a guide is a procedure. Goal,
  why the reader needs to do it, numbered steps written as instructions with code,
  a check at the end. Reference facts inside a guide move to Reference.
- Each numbered step carries code, a decision or a check. A run of menu clicks
  with none of those is one arrow path.
- Sections are ordered by how much they matter to the reader. The most important
  advice is first, even when it is one line.

## Cut candidates

Read every statement, list item, heading and sample. For each one:

- Does it add a fact beyond the heading, table, sample or neighbouring sentence?
  If not, delete it.
- Would a reader act differently because of it? If not, delete it.
- Is it a dense paragraph of separate facts? Split it, one fact per item.
- Is it a list of per-API details where most items say "same as the rule"? Collapse
  to the exceptions.
- Does it restate a table or a sample that is already there? Delete it.
- Is it a fact about the dependency that this page does not own? Point at the
  dependency's docs instead.

## Sentences

- No em dashes. Grep for `—` and `–`.
- No semicolons. Grep for `;` outside code fences.
- No banned words or ceremony. Grep every entry of the "Banned words" list in
  [`SKILL.md`](../SKILL.md#banned-words). That list is the only one.
- No figurative verb where a plain one exists (*buys*, *reach for*, *fight*).
- No closing tail that restates the section.
- No reveal sentence ("X is what turns Y into Z").
- No rhetorical hook as an opener.
- Every change verb answers "by how much, or to what".
- Every "it", "this" and "the same" has one obvious referent, in the same
  sentence or the one before it.
- One idea per sentence, and a split at the second "and". No sentence was
  shortened by dropping its subject, connective or consequence.
- Read each sentence as a reader with no context. Any "what?", "which?", "for
  what?" or "why?" it raises is answered in that sentence or the one before it.
- Every condition ("on an arrow key", "when it matches") has the step that sets it up.
- Two sentences side by side share a context. A new context gets its own paragraph,
  callout or step.
- Advice the reader could skip (performance, ordering, correctness) states the
  cost or failure it avoids, in plain words.
- A mechanism appears only where it changes what the reader does, and after the
  instruction.
- No bare adjective ("free", "fast", "safe"): the sentence says for what, with
  what, or compared to what. A product the page has not introduced gets one clause
  saying what it is.
- No sentence only announces the next one ("X cannot do this alone."). Keep the
  reason, cut the announcement.
- Every "check that", "verify" and "test" names the action, where to look, and
  the result that passes.
- A parameter whose name does not say what it holds is explained or renamed.
  Self-naming parameters get no sentence.
- Direction words in lists ("down", "below", "lower") name the position or the
  thing instead.

## Samples and callouts

- Every demo shows the section's own claim, and one sentence says what the reader
  sees in it. The sentence does not say the demo "proves" anything.
- One example before the API, not a gallery.
- The wrong form is a `// wrong:` comment above the right line, not a second
  sample or a prose pair.
- A side fact (caveat, raw accessor, mechanism beyond the one line of why) sits in
  a note, not inline between the outcome and the instruction.
- A limit of a sample that the writer knows about (a case where it is wrong) is on
  the page in a callout, not only in the review notes.
- Consecutive callouts stack directly.
- Callout kind matches its own content: pointer or advice is a tip, a throw or a
  break is a warning.
- Every sample is valid syntax for its fence (in a `vue` fence, markup sits
  inside `<template>`).
- No sample shows more than about 20 lines unfolded. Setup the reader already saw
  in an earlier step is not repeated. Long full examples are linked, not pasted.
- Every name a sample uses is defined in that sample or in an earlier step of the
  same guide (template refs, helpers, data).
- Every code comment names what it refers to. A reason the reader must act on
  (performance, correctness) is in the prose or a callout, not only in a comment.
- Table headers and field names explain themselves. Long type signatures are in a
  code block, not a field header.
- Links sit on the phrase that needs them.
- What a sample shows is real: real component, real imports, no undefined helper
  like `log`. Unrelated setup may be elided, so the sample need not run end to
  end.
- A type table does not reproduce what the prose already said. Link the type.

## Changelog and release notes

- Each entry is one sentence on what changed, one fact.
- The affected API is named in the sentence, or on its own line when several are.
- Technical changelog: a fix opens with "Resolved" and quotes the error when the
  user saw one. A regression is named as a regression, not as "now works". The
  cause takes one clause at most.
- User-facing note: "improved", never "fixed" or "restored", and no internals.
- No duplicate docs entry, no "Before, ..." narration.
- Breaking changes first, then fixes.
- A forked package says what it forked and where the earlier history is.

## Hand-off

- Every item above was checked one by one, not only the greps. Banned-word and
  punctuation greps are one item, not the checklist.

- Read each changed passage cold and ask whether a stranger would call it an
  advert or generated text.
- Apply the correction across the whole page, not only the instance named.
- Wording he wrote or approved is unchanged.
- Report what changed, what was cut, and what remains open.
- A second reviewer is named, or its absence is stated.
