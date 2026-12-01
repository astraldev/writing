---
name: writing
description: How I want prose written and edited. Load when writing or editing docs, guides, READMEs, release notes, changelogs, announcements, or any user-facing copy. Also load before writing a chat reply, commit message or PR description, and when asked to tighten, reword, shorten, make it less AI, or review writing, and before handing back any page you changed. Covers structure, cutting, sentence rules, callouts, changelog voice, and the self-check that runs before the hand-off.
---

# Writing

The target voice: explaining what you built to a colleague who asked how it
works. Not copy trying to sell it, not a spec sheet. The reply voice for chat,
commit messages and PR text is in [`tone.md`](./references/tone.md). The body
of this skill is about the page on disk.

Three failures account for most of the corrections. Prose that reads as generated,
prose that is accurate but says nothing a reader can act on, and prose so compressed
that a reader without context cannot follow it. Fix all three before handing back.

Write for a reader who lands on the page cold, from search, with no context from
the rest of the site or the conversation.

## The goal

Two moves, and they do not compete:

1. **Expand until a cold reader follows.** Every statement that stays on the page
   gets the subject, the connective, the value and the consequence it needs. A
   short sentence that makes the reader ask "what?", "which?" or "why?" has
   failed, however few words it has.
2. **Cut what is irrelevant.** A statement that adds no fact, or changes nothing
   the reader does, is deleted whole.

Cutting removes statements. Expanding adds words to the statements that stay.
Word count is never the target in either direction. Every rule below serves these
two moves. Where two rules seem to collide, ask which reading lets a cold reader
follow and act, and take that one.

## How to use this skill

Load the reference that fits the task, then run
[`checklist.md`](./references/checklist.md) on the whole page
before you report.

| Task | Reference |
| --- | --- |
| Editing any page | [`checklist.md`](./references/checklist.md) — the per-statement check, run as a visible step |
| Learning the accepted shape | [`before-after.md`](./references/before-after.md) — real rejected sentences with the replacement that passed |
| Writing a changelog or release note | this file, "Changelog and release notes" |
| Writing a reference page, dev note, changelog or PR description | [`voice-rules.md`](./references/voice-rules.md) — no narrator voice, claims grounded in source, changelog verification |
| Replying in chat, or writing a commit message or PR text | [`tone.md`](./references/tone.md) — reply shape, voice attributes, lexicon, channels |

## The work order

Do these four in order, without asking. Only a page split needs a question.
In a docs project whose own rules say so, in-page cuts and restructure are in
scope for a page I asked you to improve. That is a project override of the
general rule against unrequested restructure. A split or a move
still needs my word.

1. **Structure.** Name the page's job. A page that mixes jobs, repeats another
   page, or buries the answer gets restructured first. Rewording a badly shaped
   page leaves the reader lost.
2. **Cut.** Delete every statement that adds no fact beyond its heading, table,
   sample or neighbour, and every fact that changes no decision the reader makes
   (a bundler detail on a usage page). A list item that restates the rule above it
   goes. This step is expected, not optional: waiting to be pointed at each
   sentence is the failure he keeps naming. Cut statements, not the words that
   make a statement understandable: subjects, connectives ("instead", "so",
   "after"), and the consequence stay.
3. **Reword.** Reorder for a cold reader, and add the words each remaining
   statement is missing. Keep the concrete images and comparisons. The order
   depends on what the passage is:
   - A task: instruction first, then the sample, then one line of why.
   - A concept: one concrete case first, then the general rule it shows.
4. **Verify.** Run every item of the checklist on the whole page and paste each
   item's evidence. A banned-word grep is one item, not the check. Never report a
   page as fixed or done before this step has run. Read every changed passage as if
   you had never seen it.

Shortening by going abstract, or by dropping the words that connect a cause to its
effect, is a regression, not an edit. "You shortened instead
of properly rewording" is the note that follows. Cut the sentence, or keep its concreteness and
reword it. Never trade meaning for fewer words.

## Sentence rules

- **One idea per sentence.** Split at the second "and". Length is a ceiling, not a
  target: about 25 words at most. Never drop the subject, the connective or the
  consequence to get under it. "The grid does not catch a rejected promise, and page
  loading stops after one." is short and hard to follow. "The virtual grid does not
  handle a rejected promise. If your provider throws or rejects, the grid stops
  loading pages." is longer and clear.
- **Name what every word points at.** A reader asked "matches what?", "on an arrow
  key for what?", "write one what?", "keep which items?". Each was a noun or a
  condition the sentence never named. Name the object: "the item whose index equals
  `focusedIndex`", "write your own provider for an API".
- **Show how the reader got there.** A step that starts "On an arrow key" needs the
  earlier step that listens for keys. Never start from a condition the page has not
  set up.
- **Keep sentences of one context together, and split different contexts.** "The
  grid does not handle keys. A roving tabindex works with virtualized items." puts
  two contexts side by side. Give the second its own paragraph or callout, or cut it.
- **State the consequence in the reader's terms.** "The grid sets its own height,
  overriding whatever you set, and the page scrolls instead of the grid" beats
  "which overrides yours". The reader recognises the symptom they will see.
- **Name the actor and the value.** "The panel grows 80px" beats "the container
  expands to fit". A change verb that cannot answer "by how much, or to what" is
  unfinished. "A callback lengthens the timeline" says nothing until it gives the
  value: the end moves to the later of the last tween end and the callback time.
- **No em dashes, no semicolons.** A sentence reaching for one is holding two
  thoughts. Split it. A colon before a list is fine.
- **A concept gets its example before its rule.** Show the concrete case, then
  state the general rule it illustrates. A task is the other way round: the
  instruction comes first, then its sample.
- **The mechanism comes after the instruction, and only when the reader needs
  it.** There are three cases:
  - It changes nothing the reader does: leave it out. Internals are noise.
  - The instruction makes no sense without it: state it in plain words, in the
    one line of why after the instruction. "Write styles after it, not between two
    reads, or the browser lays out the page twice" is shorthand the reader could
    not act on. "Reading a position right after changing a style makes the browser
    recompute the layout on the spot. Read every position first, then write every
    style." is the same advice with its mechanism.
  - It is a side detail or a caveat: put it in a note.
- **Advice the reader could skip states the cost it avoids.** This covers
  performance, ordering and correctness advice, where the code works either way
  and only the reason makes the reader follow it. "Use a writable object" needs
  its reason: the handler runs on every scroll event, and a new object per event
  is garbage the browser collects while the user scrolls. An instruction that is
  the only way to do the task needs no cost attached.
- **Explain a parameter whose name does not say what it holds.** A reader asked
  "what is `out`?". Say it is the object the result is written into, and why the
  API works that way (no new object per call). Better still, name it for what it
  holds (`rect`, `cell`). A parameter that names itself (`index`, `length`) gets no
  sentence.
- **Point at the type instead of reproducing it.** A returns table that lists what
  the reader already saw in the prose is repetition. Link the type.

### Banned words

This is the one list. The checklist and `tone.md` point here.

- Hype adjectives: *powerful*, *seamless*, *effortless*, *robust*,
  *comprehensive*, *holistic*.
- Filler: *just*, *really*, *actually*, *simply*, *obviously*.
- Ceremony: *It is important to note*, *It's worth noting*, *Keep in mind*, *As
  you can see*.
- LLM tells: *delve*, *dive in*, *embark on a journey*, *leverage*, *utilize*,
  *unlock*, *In this guide we will explore*.
- Verbs that hide the mechanism: *ensures*, *allows for*. Say what happens.

One exception: a blog post in my own voice may open a sentence with "Just..." or
"Or...". That is a sentence lead, not the filler adverb, and it stays out of docs.

These apply to published prose. Internal rule and spec files follow the surrounding
file's register, where em dashes and semicolons already appear.

## Sentence shapes to avoid

- **Reveal sentences.** "X is what turns Y into Z" is advert cadence. State the
  fact plainly.
- **Closing tails.** Do not end a section by restating it or congratulating the
  reader. End on the last real point.
- **Figurative verbs where a plain one exists.** *buys*, *unlocks*, *powers*,
  *hands you*, *reach for*, *fight*, *live on*. Say what to do, or what happens.
- **Rule without reason.** "Always use template refs" transfers nothing. Give the
  reason in one line.
- **Rhetorical hooks.** Negation-as-opener, italics-for-drama and rhetorical
  questions are blog devices. Open on the instruction, or on the fact the page
  teaches.
- **Subject switches mid-sentence.** One cause, one effect, one sentence.
- **Passive nominalization.** Name the actor: "It reads the panel's own scroll",
  not "The scroll being read is the panel's own".
- **Dangling pronouns and gerund subjects.** If "it" needs resolving, name it.
- **Pointing at the page layout.** "The tab above", "as above", "the other two"
  make the reader hunt. Name the thing.

## Docs shape

- **Guides are procedures. Reference is facts.** Where a project separates the
  two, a guide opens with what the reader builds and why they need to do it, then
  numbered steps written as instructions ("Add `role="list"` to `<VirtualGrid>`."),
  each with its code, and ends with how to check it works. A table of roles or a
  list of API facts inside a guide moves to Reference. A guide that reads as loose
  sentences about a topic is not a guide.
- **A step earns its number.** A step that carries code, a decision or a check
  stays a numbered step. A run of clicks through menus, where no step carries
  any of those, collapses to one arrow path: "Settings → Deployment → Branch
  settings".
- **Most important first.** Order sections by how much they matter to the reader,
  not by how much there is to say. A one-line setting that saves the most work (a
  request debounce) goes first, even if it is the simplest.
- **A page has one job.** Name it, then outline sections by what the reader does
  or sees, not by bare nouns. A page that mixes API and concept gets split in
  spirit: separate them even if the split asks first.
- **One example before the API.** Extra examples are demoted or cut, not kept as
  variety.
- **Every demo shows its own section's claim.** A demo that shows the dependency's
  feature instead of what this project adds fails. Say in one sentence what the
  reader sees in it ("In the demo, the popover keeps following the item"). Do not
  write that the demo "proves" something.
- **Instruction in prose, side detail in a note.** The instruction and its one
  line of why stay inline. A caveat, a "use the raw accessor here" fact, or
  mechanism beyond that one line goes into the project's note component.
- **Samples are valid for their fence, and short.** Markup in a `vue` fence sits
  inside `<template>` (and script inside `<script setup>`), or the highlighter
  breaks. That does not mean every sample is a full SFC:
  - Past about 20 visible lines, fold the parts that are not the point, so the
    lines being taught stay in view.
  - In a guide, do not render again what an earlier step already showed. Show only
    what the step adds.
  - A full, runnable example that is long belongs in the repository (or a
    playground) and is linked, not pasted.
- **Samples say where every name comes from.** `grid.value.measurement` means
  nothing until the sample shows `const grid = useTemplateRef("grid")` and
  `ref="grid"`. Define each variable the reader did not write. A name defined in
  an earlier step of the same guide counts as defined, so "show only what the step
  adds" still holds.
- **A code comment names what it is about.** "// created once and reused, so a
  scroll event allocates nothing" left the reader asking what is created once. Short
  comments that label a line are fine, as long as the reader can tell which thing
  they refer to.
- **A reason the reader must act on does not live only in a code comment.** A
  performance or correctness reason (why the object is reused, what breaks if it is
  not) is easy to skim past in a comment. State it in the line of why, or in a
  note under the sample when it runs longer, and say what the object is.
- **Link at the phrase that needs it.** "Use the helper for data in memory, or
  [write your own provider for an API](#write-your-own)" beats a later section the
  reader has to find.
- **Table headers explain themselves.** A column called "Fits the grid's DOM" needed a
  question to decode. Name the column for what it answers, or use a sentence.
- **Long type signatures do not go in field headers.** They wrap and render badly.
  Use a short signature code block under a heading, then a field list.
- **Wrong form as a comment above the right line.** `// wrong: onComplete:
  props.onDone` above `onComplete: () => props.onDone()`. One realistic sample.
  It does not have to run end to end: elide unrelated setup. What it does show
  is real: a real component, real imports, no undefined helper.
- **Consecutive callouts stack directly.** No paragraph between them.
- **Pick the callout by what it says.** A pointer or advice is a tip. A fact
  about something that throws or breaks is a warning. Not the other way round.
- **Cut what the page's own reader cannot act on.** A fact that changes no
  decision is deleted, not reworded.
- **Do not repeat a fact already stated on the page,** in any section, including
  the returns table.

## Sources and citations

- A source is added only where the document makes that claim and the source
  supports it. Never add one to reach a count.
- Name the author as the subject with an active verb, tied to what was built or
  tested. Do not tack a citation on as an end-of-sentence parenthetical, and do
  not use journal filler such as "recent assessments echo this".
- Prefer dropping a weak citation over forcing it.

## Changelog and release notes

- One entry: the change type tag, then one short sentence saying what changed.
  Name the affected API inside the sentence, or on its own line at the end when
  several are affected. Do not lead with names.
- For a fix in the technical changelog, quote the error when the user saw one
  and open with "Resolved". Users search for the message. In a user-facing release note,
  never imply something was broken: say improved, not fixed or restored.
- In the technical changelog, name the regression honestly. "Now works" is wrong
  when it was a regression in the last release: "Resolved the v3 build error
  introduced in 0.3.0."
- The technical changelog may give the cause in one clause ("due to the leave
  animation running after unmount"). A user-facing note carries no internals.
- No duplicate of a docs entry, no prose list of component names, no "Before,
  ..." narration.
- Say where the history starts. A forked package states what it was forked from
  and where the releases before the fork are recorded.
- One fact per entry. Details live on the linked page.
- Release notes and announcements: one short post, plain lines. State
  possibilities, not a description of the image below. No hype, no call to
  action. His review comes before any publish.

## Before you hand back

1. Run [`checklist.md`](./references/checklist.md) on the whole
   page, not only the lines you touched, item by item. Fix what fails. Greps for
   banned words and punctuation are one item of the checklist, not the checklist.
   Saying it was run when only the greps ran is the failure he catches.
2. Grep the page for the banned words and for `—` and `;`.
3. Read each changed passage cold. Ask: would a stranger skim this as an advert?
4. Apply a correction across the whole page in the same pass. If he names one
   instance, the sibling instances are yours to find.
5. Report what changed, what you cut, and what is still open. Do not describe the
   page back to him.
6. Never present the events of pasted source material (an essay, a colleague's
   notes, another codebase) as my own experience. Ask for the real event, or
   write the piece without the anecdote.
7. Omit a template section that genuinely does not apply rather than filling it
   with "Not applicable".

A second agent reviews docs and design when the work is substantial. Name that
review or state that it did not happen.

## Delegating an editorial pass

State the intent and the prohibitions, not the sentence list. The delegate reads
the page itself.

- Name the page's job and the reader.
- Name what must not appear: no new sections, no new examples, no restructure
  beyond the named one, no copy hype.
- Point at the rules: this skill and the project's prose reference.
- Require the checklist back in the report, item by item, with the grep or line
  that proves it. A checklist answered by "done" was not run.
- Brief an audit for relevance and structure, not only accuracy: does a reader
  need this passage here, and does the page separate API from concepts? An
  accuracy-only brief produces an accuracy-only audit.
- Verify the diff yourself before reporting it.

## Relationship to other rules

- Reply voice and chat mechanics: [`tone.md`](./references/tone.md).
- Reference pages, dev notes and changelogs: [`voice-rules.md`](./references/voice-rules.md).
- Project prose references outrank this skill on project specifics (person,
  address, component syntax). The sentence-level rules here are universal.
