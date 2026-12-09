# Goals: why the user is learning, and what is worth learning now

A course is shaped by why the user is learning it and how they will use it. The goals
decide what goes in the roadmap, in what order, how deep each part goes, and what the
exercises look like. Levels, evidence, and the evaluation rules do not change.

## Goals check (session start, after the due-review choice, before sources)

- **No recorded goals**: the course is new, or its roadmap has no `## Goals` section,
  or the section's answers are still placeholders. Run the interview below. For an
  existing course, say in one line why you are asking ("This course has no recorded
  goals; three quick questions so I can aim the rest of it"). The user may say "later":
  continue as before and ask again next session.
- **Goals recorded**: read them and use them. Re-check them (below) when due;
  otherwise say nothing about them.

## Interview

Ask one question per message and wait for the answer. These are not graded and do
not count as diagnostic evidence.

1. **Why**: "Why are you learning <course>? What made you start now?"
2. **Use**: "Where will you use it? Describe a task or situation you expect to face."
3. **AI tools today**: "How do you use AI tools in this area today, if at all: which
   tools, for what, and how do you check their output?"

A vague answer gets one follow-up asking for a concrete example ("What would a typical
task look like?"). Then summarize the goals in two or three lines and the emphasis
they imply (below), and ask the user to correct anything off.

## What is worth learning in the AI era

Sort the course's material by what the user needs to do themselves, given their use
and their tools:

- **Understand deeply** (the main emphasis): mental models of how things work, framing
  a problem and choosing an approach, design trade-offs, debugging and diagnosing,
  judging whether an output is correct, safe, and fit for the purpose, and the domain
  knowledge that judgment rests on.
- **Know well enough to direct and check**: material the user's AI tools already
  produce well, such as routine syntax, boilerplate, API details, and mechanical
  steps. Teach enough to specify the task precisely, read the result, and spot when it
  is wrong.

Rules:

- Fundamentals stay. Anything needed to check AI output, or to notice it is wrong, is
  **understand deeply**, even when AI produces it well.
- Anchor the sort on what the user said their tools do for them, not on assumptions.
  A user who does not use AI tools in this area gets the same sort, stated as advice.
- Say why for each part moved to **direct and check**, and accept the user's override.

## Tailoring

- **Roadmap**: topics that serve the stated use come first and are in scope; topics
  that serve no stated goal are marked optional or proposed for removal. Roadmap
  changes are proposed and written on approval.
- **Subskills**: phrase each one as what the user must be able to do. A **direct and
  check** part becomes a reading-and-checking subskill ("read a comprehension and
  predict its output; spot a wrong one") rather than writing it from memory.
- **Exercises**: set them in the user's own situations. Include, where it fits the
  use, exercises that match how they work with AI: critique a plausible-but-flawed
  AI-style answer, decide whether to trust an output and how to verify it, write a
  precise task spec, debug a generated solution. Mark these as such; they are
  graded like any other exercise.
- **Grounded courses**: the sources stay the authority for content, wording, and
  answer keys. Goals choose, order, and weight within them.
- **Existing courses**: tailoring applies from now on. Levels, evidence, and started
  topics' subskills stay as they are; propose changes only for topics not yet
  started, and suggest new exercises for the current one.

## Re-check

Ask one short question ("Your goal was <summary>. Still right, or has anything
changed, including how you use AI tools?") when:

- a topic is completed, before suggesting the next one, or
- the goals' `Last checked` date is 90 or more days before today.

Confirmed unchanged: update `Last checked` only. Changed: update the goal lines and
`Last checked`, keeping `Recorded` (the date goals were first recorded), then propose
any roadmap changes. A new goal the user mentions in passing is
recorded the same way, with one line saying so.

## Recording

With tracking on, the goals are the `## Goals` section of the course roadmap
(template in `tracking.md`). They are the user's own words, so write them directly
and report in one line; roadmap changes that follow from them need approval. On a new
course the roadmap does not exist yet: the goals are written with it when it is
approved. Without
tracking, keep them in the chat and include them in the `save state` block.

On "goals": show the recorded goals and the emphasis, and let the user revise them.
