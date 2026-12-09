# Capture: notes and mistakes from the learning history

The notes and mistakes files are written from what actually happened in the session:
the explanations the user asked to keep and the mistakes the user worked through.
Paths follow the layout in `tracking.md`:
`<course>/<topic>/<course>-<topic>-notes.md` and `...-mistakes.md`. Create the folder
and file on the first write.

After each write, add one line before the next question, e.g.
`Saved to python/list/python-list-notes.md (section: Slicing).` The question still
ends the message.

## Notes

**When:**

- The user says "save this" or "save notes": save the explanation or overview just
  given (or the part the user names).
- Session end: add concepts covered this session that the notes do not have yet.

**How:**

- Read the existing notes before saving. Order the concept sections so each
  prerequisite appears before the sections that use it. Insert a newly covered
  prerequisite earlier even if it was taught later, and move existing sections
  as needed to make the sequence work. If the file is out of order beyond the new
  material (from saves made before this rule), suggest "tidy notes" in one line.
- Give each standalone concept one `##` section. Merge new material into an existing
  section when it develops the same concept. If it only explains a term or a step
  in another concept, incorporate it where the reader first needs it.
- When moving or merging material, preserve facts, examples, source locators, and
  mistake references. Update any section references affected by a heading change.
- Write for the user rereading months later with no memory of the session:
  - **Plain language.** Short sentences, everyday words, active voice. Sound like a
    patient colleague explaining at a whiteboard, not a textbook.
  - **The point first.** Open each section with an "In short:" line that states the
    idea in one sentence.
  - **Every term defined where it first appears**, in plain words, and listed under
    "Terms" at the top of the file. A comparison or nickname from the session (e.g.
    "votes") is explained in the note or left out.
  - **Words before symbols.** State a formula's idea in a sentence first, then show
    the formula with every symbol named. Prefer a worked example with real numbers.
  - **Small pieces.** One idea per paragraph, bullets for lists, no paragraph over
    four lines.
  - Keep the explanation and example that made it click in the session.
- Grounded topics: put the source locator on each section, e.g. `[C1, p. 142]`.
  Summarize in your own words; quote at most a sentence or two.
- Keep the "Watch for" checklist at the top: 3–7 short reminders drawn from the Open
  and Fixed mistakes. Refresh it at session end.
- Notes hold the correct concepts, and may list common wrong ideas neutrally ("Not
  sent: weights, because…"). The user's own wrong answers go to the mistakes file as an
  `M` or `P` entry, written in the same step as any note they prompted; the note's
  "Watch for" line points to the entry (e.g. "Only gradients are exchanged — see P1").
  Evidence about the user's levels belongs in the tutor-state file.

## Tidying notes

Notes saved over many sessions drift: wording falls short of the writing rules, and
sections fall out of learning order (a later section defines a term or states a fact
that an earlier section already relied on). On "tidy notes" (optionally naming a
topic; default the current one), rewrite the whole notes file so it reads front to
back, each idea built only on ideas above it, in the writing rules above.

1. **Inventory.** Read the whole file. List every concept section, and for each one
   the terms, facts, and other concepts it uses. Note every place a section uses
   something that is first explained only further down, and any two sections that
   explain the same concept.
2. **Order.** Arrange the concepts so each comes after everything it depends on.
   Among concepts with no dependency between them, keep the source's order when
   grounded, otherwise the order they were taught. Break a cycle by splitting out
   the shared idea as its own earlier section.
3. **Propose, if structure changes.** When any section moves, merges, or splits, or a
   fact moves between sections, show the new outline: the section list in order, and
   one line per change (e.g. "Moved 'what a view is' from Slicing up into Indexing,
   where it is first needed"). Wait for approval; the user can adjust the order.
   When the order is already right, skip this step.
4. **Rewrite.** Move each piece of material to where the reader first needs it:
   a definition or fact buried in a later section moves up to the first section
   that uses it, and the later section keeps a short back-reference ("see
   Indexing"). Merge duplicate explanations into one, keeping every distinct
   example. Rewrite every section to the writing rules above. Rebuild the "Terms"
   list in the new order of first appearance.
5. **Preserve.** Keep every fact, example, code block, source locator, mistake
   reference (`M`/`P`), and borrowed-concept subsection with its `Borrowed:` line.
   Nothing is dropped.
6. **Update references.** Renamed or moved sections: update section names quoted
   in the course roadmap's "Borrowed concepts" entries and in the tutor-state file.
7. **Report.** The path and a short summary: moves and merges, and the main wording
   changes.

Without tracking, apply the same steps to the notes in the chat and emit the tidied
notes as one block.

## Mistakes

**What counts:** a conceptual misunderstanding the user expressed. Typos, formatting
slips, misreading the question, and bare guesses ("maybe X?", with no reasoning) are
left out; when it is unclear which it was, ask before logging.

Two kinds of entry:

- **Mistake** (`M<n>`): a misunderstanding of something already taught or already
  known. Counts in level judgments.
- **Preconception** (`P<n>`): a wrong idea the user reasoned their way to before the
  concept was taught. It shows what the explanation must correct. Never counts against
  levels; reviews recheck it like an Open mistake.

**When:** automatically, as soon as an entry's **correction cycle** closes. For a
preconception that is the check question after the explanation; for a mistake, the user
reaches the correct answer, or you explain after 2–3 attempts and the retest is done.
Logging waits for the close so the log records the whole story and the Socratic
questioning stays uninterrupted. At session end, log any closed mistakes not yet
written.

**How:**

- Check the file first. The same misconception seen again updates its existing entry
  (add the date and context to `Seen`) instead of creating a new one.
- Number mistakes `M1`, `M2`, … and preconceptions `P1`, `P2`, … in order; numbers
  never change. A preconception that reappears after it was taught becomes a mistake:
  add an `M` entry that links the `P` entry.
- Record what the user answered and their reasoning as they expressed it, the correct
  answer, and why. Use the session's actual code or values.
- Status moves only on evidence:
  - **Open**: corrected with help this session.
  - **Fixed**: answered correctly later without help (a fresh question, not the same one).
  - **Confirmed**: answered correctly at a dated review.
  - A Fixed or Confirmed entry missed again goes back to Open, with the date added.
- A misconception that also appeared in another topic: link the other entry under
  `Related`, and add or update the line in the course roadmap's
  "Recurring patterns across topics".

## Borrowed concepts

A **borrowed concept** is one the lesson leans on that belongs outside the current
topic's roadmap scope (e.g. tuple unpacking met while looping over a dictionary), and
that the user shows they have not learned: they say so, miss it, or need it explained.
A concept the user handles correctly stays unrecorded.

**When:** as soon as its explanation is given, before returning to the question.

**How:**

- **Note:** save the explanation in the current topic's notes as a `###` subsection of
  the section that used it, with the line `Borrowed: home topic <slug>` under its
  heading. The note stays next to the code that needed it.
- **Roadmap entry:** add or update its line in the course roadmap's "Borrowed
  concepts" list (template in `tracking.md`). The home is the roadmap topic whose
  scope covers it, or a new slug marked `(proposed)`. Met again in another topic: add
  that topic to the same entry's `Used in`.
- **Levels:** it counts in no level of the current topic. A wrong idea about it,
  shown before the explanation, is a preconception (`P`) in the current topic's
  mistakes file.
- **Proposed homes:** once two entries share a proposed home, or the user asks,
  propose adding that topic to the roadmap (roadmap changes need approval).
- **Status:** `Explained <date>` → `Drilled <date>: <result>` after a "drill" →
  `Taught` when the home topic starts. Then the note moves to the home topic's notes
  and the original subsection keeps one line linking to it.

## `<course>-<topic>-notes.md` template

~~~markdown
# <Course> / <Topic> — notes

## Watch for
1. <short reminder from an Open or Fixed entry>

## Terms
- **<term>**: <plain-language meaning in one line>

## <Concept>
<source locator, if grounded>

In short: <the idea in one plain sentence>

<why it works, in a few short sentences or bullets>

Example: <concrete scenario with real numbers or code, step by step>

```<language>
<short example>
# <output or result>
```

Gotcha: <the trap and how to avoid it>
~~~

## `<course>-<topic>-mistakes.md` template

```markdown
# <Course> / <Topic> — mistakes

Conceptual entries only; typos, slips, and bare guesses are excluded.
M = mistake on taught material (counts in levels) · P = preconception before teaching (does not count).
Status: Open = corrected with help · Fixed = later correct without help · Confirmed = correct at a dated review.

## <M|P><n>. <the misconception, in a few words>
- Status: Open | Fixed | Confirmed
- Subskill: <subskill>
- Seen: <YYYY-MM-DD> (<exercise or review>)
- I answered: <the answer and reasoning, with code if relevant>
- Correct: <the right answer>
- Why: <the concept that explains it>
- Recheck: <YYYY-MM-DD>: <fresh question, result>
- Related: <other-topic mistakes file and entry, if any>
```
