# Tracking: layout, progress, and dated spaced reviews

Tracking is on when the working folder or one of its parent folders has
`progress.md`, or a `*/*-roadmap.md` from a setup that never reached its first save
(then finish first-time setup: confirm the timezone and write `progress.md`). Every record is built from
**evidence**: work the user actually did in a session. Reminders happen only inside
tutoring sessions; nothing runs in the background.

## Layout

A **course** is a broad subject (`python`); a **topic** is one part of it (`list`).
Slugs are lowercase and hyphenated. Every topic file carries the `<course>-<topic>`
prefix, so file names stay unique in editor tabs and searches.

```
progress.md                                 every started topic: status, next review
<course>/
  <course>-roadmap.md                       planned topics in order, recurring patterns
  <course>-sources.md                       course-wide sources (see sources.md)
  sources/                                  cached text of course-wide web sources
  <topic>/
    <course>-<topic>-notes.md               concept notes (see capture.md)
    <course>-<topic>-mistakes.md            conceptual mistakes (see capture.md)
    <course>-<topic>-tutor-state.md         skill map, evidence, resume point
    <course>-<topic>-sources.md             extra sources for this topic only (optional)
    sources/                                cached text of those extra sources
```

Example: `python/list/python-list-notes.md`.

Files and folders are created from the learning history, at the first moment they
have content: notes when the user first saves an explanation, mistakes when the first
mistake is logged, tutor state at the first save. Empty placeholder files are never
created. A narrow subject is a course with a single topic, so the layout is the same
everywhere.

Each topic owns only its own files. Starting a topic adds its folder and a section in
`progress.md`; other topics' maps, notes, mistakes, and resume points stay as they are.

## Workspace root and scope

The **workspace root** is the nearest folder, starting from the working folder and
going up through its parents, that holds `progress.md`. All paths in these files are
relative to it, so a session started in a subfolder reads and writes the same files.

The working folder sets the session's **scope**:

- **Workspace root:** every course.
- **Inside a course folder** (`<root>/<course>/` or one of its topic folders): that
  course only. "progress" shows only its topics' skill maps and its reviews; resuming
  and "next" pick from its topics. Other courses' due reviews get one line at most
  (e.g. "2 reviews due in other courses"), never their maps.

The user can widen the scope at any time ("all courses", "progress for python").

## Writes: what needs approval

| Record | Written | Approval |
| --- | --- | --- |
| Notes | on "save this" / "save notes", and in the session-end summary | write directly; report the path in one line |
| Mistakes | automatically when a mistake's correction cycle closes, and in the session-end summary | write directly; report in one line |
| Roadmap | when the topic plan is created or changed by the tutor | propose, then write on approval |
| Goals section of the roadmap | after the goals interview, a re-check, or a goal the user states (`goals.md`) | write directly; report in one line |
| Borrowed concepts list in the roadmap | when a borrowed concept is explained, drilled, or its home topic starts (`capture.md`) | write directly; report in one line |
| Sources files | created at the sources check; source map updated after reading a user-added source | propose the new file; map updates write directly |
| Checkpoint: "Resume here" and "Unreviewed evidence" in the tutor state | after each closed exercise or review | write directly; no report needed |
| Levels and the rest of the tutor state, `progress.md` | at "save state", the session-end summary, after a review | write directly by default |

Notes, mistakes, and checkpoints are the learning record, captured as it happens so
quitting without saving loses at most the exercise in progress.

For levels, review dates, completion, and other tutor-state and progress updates,
use the workspace's `Confirm saves: on|off` setting in the `progress.md` header.
A missing setting means off, including in older workspaces. Apply the user's
explicit option change directly to that header. Before file tracking is enabled,
keep the choice in the chat and carry it into first-time setup.

With confirmation off, write updates directly. With confirmation on, show the
exact proposed changes and wait for explicit approval before writing them.
Update matching records in place. This setting applies to evidence-based saves,
including recovered updates and review results.

## Checkpoints

The session can end at any moment (the user quits without saving), so the tutor-state
file is kept current as the session goes:

- After the diagnostic, write the checkpoint with one evidence line per subskill:
  `<YYYY-MM-DD> <subskill>: diagnostic placement <n>/5 — <what the answers showed>`.
  Placements become the starting skill map at the next save.
- After each closed exercise or review, rewrite **Resume here** (last activity, current
  subskill with its mode and whether its key idea has been explained, pending question,
  next task) and append one line to **Unreviewed evidence**:
  `<YYYY-MM-DD> <subskill>: <correct unaided | correct with help | missed> — <what
  happened>`. Review attempts say so: `review (due <date>): …`.
- When levels, review results, and `progress.md` updates are saved, the evidence
  lines they used move into "Evidence for current levels" (or the review history), and
  "Unreviewed evidence" is emptied.
- **Next session start:** when a topic's "Unreviewed evidence" is not empty, the last
  session ended without a save. Say so in one line and apply the pending updates
  from those lines before new material: level changes, a Completed review with its
  next Pending date, `progress.md` evidence. A review attempt recorded there counts as
  done on its recorded date. Find such topics by checking every
  `*/*/*-tutor-state.md`, since a topic first started in the unsaved session is not in
  `progress.md` yet. The tutor-state file is created at the topic's first checkpoint.
- Declined proposals: ask whether to keep the lines for later or discard them; kept
  lines are proposed again at the next save.

## Session end

When the user says "save state", "save session", or signals they are done for the day:

1. Write notes for concepts covered this session that are not yet in the notes file,
   following the teaching order and merge rules in `capture.md`.
2. Log any closed mistakes not yet logged; update statuses that changed.
3. Refresh the "Watch for" checklist at the top of the notes file from the mistakes.
4. Save the tutor-state and `progress.md` updates from "Unreviewed evidence"
   (levels, next Pending review) using the confirmation setting. After writing,
   clear "Unreviewed evidence" as described in Checkpoints.

## First-time setup

When the user enables tracking in a folder without `progress.md`:

1. Detect the system timezone: `timedatectl show -p Timezone --value`, falling back to
   `cat /etc/timezone`, then `readlink /etc/localtime` (the IANA name follows
   `zoneinfo/`). Show it with the current offset (`date +%z`) and ask the user to
   confirm or correct it. Record the IANA name (e.g. `America/New_York`), never an
   abbreviation such as MDT, which is ambiguous and changes with daylight saving.
2. Get today's date in that timezone: `TZ=<tz> date +%F`.
3. Agree the course slug and run the goals interview (`goals.md`). For a broad
   subject, propose the roadmap, shaped by the goals (topics in learning
   order) and write it on approval; for a narrow one, the roadmap has one topic.
4. Run the sources check in `sources.md`.
5. Write the `progress.md` header (timezone, baseline = today, confirmation setting,
   review policy) right away, so the next session finds tracking on even if this one
   is never saved.
6. Claude Code's prompt suggestions pre-fill the input with a predicted reply, which
   can reveal quiz answers. If `.claude/settings.json` in this folder does not set
   `"promptSuggestionEnabled": false`, offer to add it (merge into the existing JSON;
   it applies from the next session).
7. Agree the first topic slug and continue with the diagnostic. Topic sections in
   `progress.md` are added at the first save.

## Roadmap

`<course>/<course>-roadmap.md` is the course plan. The user may edit it: add, remove,
or reorder topics. Read it at the start of every session in that course. Topic status
lives in `progress.md`; the roadmap holds the goals, order, scope, recurring
patterns, and the borrowed concepts list. A roadmap with no `## Goals` section, or
one with placeholder answers, has no recorded goals (`goals.md`). When a topic is completed, suggest the next roadmap topic
that has not been started.

When a topic starts, its diagnostic first probes the borrowed concepts whose home it
is, and their status moves to `Taught` (`capture.md`, Borrowed concepts).

## Today's date

Always take the date from the runtime: `TZ=<timezone from progress.md> date +%F`. If no
timezone is recorded, detect the system timezone as in first-time setup and state
which date and timezone you used. When the detected system timezone differs from the
recorded one (e.g. the user is travelling), mention it once and keep the recorded one
unless the user changes it.

## Due-review check

Run at session start and on `start`, `next`, `continue drill`, `review-due`.

1. Read `progress.md` and get today's date.
2. A review is **due** when its Status is Pending and its Due is a valid ISO date on or
   before today. Completed reviews are never due. Placeholder dates are ignored; ask
   about ambiguous records.
3. List due reviews in scope: overdue ones oldest first, then today's. Show
   course/topic, review topic, and due date. When scoped to one course, add one line
   with the count of reviews due in other courses, if any.
4. Offer at most 3 reviews per session, the oldest first; the rest stay Pending for
   a later session (say how many are waiting). Offer each as a 5–10 minute recall
   exercise, or a skip. Wait for the choice.
5. A skip leaves the review Pending and holds for the rest of the session.
6. With nothing due, say so in one line and continue.

## Building and running a review

A review is 3–5 questions (5–10 minutes), drawn in this priority order:

1. **Mistakes file**: Open and Fixed entries, mistakes and preconceptions alike, each
   tested through a fresh example of the same misconception.
2. **Tutor-state file**: subskills raised recently that delayed recall has not yet
   confirmed.
3. **Notes file**: one concept from solid material, rotating through the notes
   sections across reviews (record which in the review's Result).
4. **Integrative question**, from the 7-day review on: two or three concepts combined,
   possibly from an earlier topic.

Confirmed mistakes are resampled about once every few reviews. The Pending review's
`Topic:` line, written when it was scheduled, names the focus.

Running it: fresh questions (never the examples stored in notes or sources), recall
before any notes are shown, same strictness as the evaluation rules. When grounded,
build questions from the cited sections' cached text. After the last answer, show the
relevant note section for each miss.

Afterwards:

- Mistake statuses: passed → Confirmed; missed → Open, with the date added. These are
  written directly, like other mistake updates.
- Save the `progress.md` and tutor-state updates using the confirmation setting:
  the Completed review with its result, level changes, and the next Pending review,
  whose `Topic:` names what is
  still weak.

## Scheduling

- Each topic has exactly one Pending review: only the next one is scheduled.
- The first review is 1 day after the topic's baseline (its `Started` date: the
  first save for that topic). Each later interval comes
  from the previous interval and how the review went:

  | Review result | Next interval |
  | --- | --- |
  | Clean recall | next step of 1 → 3 → 7 → 21 days; after 21, previous × 2–2.5 (≈50 days, ≈4 months, …) |
  | Correct with help | same interval again, or about half of it |
  | Failed | 3 days, then grow again from 3 → 7 → 21 → … |

- **Retired:** after a clean review at an interval of about 4 months or more, with
  every mistake in the topic Confirmed, the topic leaves dated review. Record
  `Review: Retired on <YYYY-MM-DD>` in `progress.md`. Later topics and the course's
  final assessment still check it. A retired topic that shows a missed concept in
  later work gets a new Pending review 3 days out.
- **Use in later topics:** when later-topic work shows correct, unprompted use of
  this topic's concepts, the Pending review may be pushed back by up to one interval
  step. Include the evidence for the change.
- Count the next interval from the day the review was actually done. A late review
  gets one realistic next date, never a batch of already-overdue catch-up entries.
- Compute dates with `date -d '<YYYY-MM-DD> + N days' +%F` and check the result is a
  real calendar date.
- Finishing a new exercise does not complete a scheduled review; only doing that
  review does.

## Evidence rules

- Record only observed evidence. Label unknowns as `Unknown` (historical completion
  date, verified hint count) and say whether learner work was run by automated tests
  or is conversational.
- A completed review moves to `Review history:` with Status Completed, the actual
  completion date, and its evidence. Give the next Pending review its own entry.
- Existing evidence and completed review history are kept.
- Levels rise only per the skill's evaluation rules; a level confirmed by delayed
  review says so.

## `progress.md` template

```markdown
# Learning progress

Learner timezone: <IANA timezone>

Confirm saves: off

Tracking baseline: <YYYY-MM-DD>, as agreed when tracking started. Interpret review dates in the learner's timezone.

Review policy: 1, 3, 7, 21 days, then ×2–2.5 per clean review, adjusted to observed recall; a topic retires after a clean review at about 4 months. Only the next review is scheduled per topic; at most 3 reviews per session. Reminders happen in sessions only.

## <Course> / <Topic>

Folder: `<course>/<topic>/`
Started: <YYYY-MM-DD>
Status: In progress | Completed
Target: 4/5 per subskill
Sources: <Grounded: course sources C1–Cn, topic sources T1–Tn | Model knowledge>
Evidence: <one or two sentences of observed evidence>
Assistance: None | Partial | Heavy; <what needed guidance>
Verified hint count: <number or Unknown>
Automated tests: <Run: result | Not run; conversational evidence>
Next step: <next subskill or task>

Review history:
- Topic: <what was reviewed>
  Due: <YYYY-MM-DD>
  Status: Completed
  Scheduled from: <YYYY-MM-DD>
  Interval: <N> days
  Completed: <YYYY-MM-DD>
  Result: <evidence summary>

Review:
- Topic: <what the review will test>
  Due: <YYYY-MM-DD>
  Status: Pending
  Scheduled from: <YYYY-MM-DD>
  Interval: <N> days
```

## `<course>-roadmap.md` template

```markdown
# <Course> — roadmap

## Goals
Recorded <YYYY-MM-DD> · Last checked <YYYY-MM-DD>. The user's own words; edit freely.

- Why: <why the user is learning this, and why now>
- Use: <where and how they will use it; a typical task>
- AI tools today: <which tools, for what, how output is checked | none>
- Understand deeply: <parts that need the user's own understanding and judgment>
- Direct and check: <parts AI tools handle well; learn enough to specify, read, and verify>

## Topics (edit this list)
Order = learning order. One topic per line: slug — name — scope. Changes are picked up next session.

1. <slug> — <name> — <what it covers>
2. <slug> — <name> — <what it covers>

## Recurring patterns across topics
Maintained by the tutor from the mistakes files.

- <pattern>: <course>-<topic>-mistakes.md M<n>, <course>-<topic>-mistakes.md M<n>

## Borrowed concepts
Concepts used in one topic but taught in another. Maintained by the tutor; probed first when the home topic starts.

- <concept> — home: <slug> [(proposed)] — used in: <topic> (<YYYY-MM-DD>, <notes file> "<section>") — <Explained <date> | Drilled <date>: <result> | Taught>
```

## `<course>-<topic>-tutor-state.md` template

```markdown
# <Course> / <Topic> — tutor state

Status: <In progress | Completed>. Last updated <YYYY-MM-DD> (<timezone>).
Target: 4/5 per subskill, then a final mixed assessment.

## Resume here
- Last activity: <what was done>
- Current subskill: <subskill> — mode: <explain first | faded | Socratic> — key idea explained: <yes | no>
- Pending question: <the unanswered question, or None>
- Next: <next task>
On resume, the teaching mode is chosen again from the level; a pending question that does not fit that mode is dropped.

## Unreviewed evidence
Checkpoint lines not yet turned into levels or progress updates. Empty after each save.
- <YYYY-MM-DD> <subskill>: <correct unaided | correct with help | missed> — <what happened>

## Skill map
| Subskill | Level |
| --- | --- |
| <subskill> | <n>/5 |

## Evidence for current levels
### <Subskill>
- <observed evidence, with dates where known>

## Final assessment
<Not run | results per subskill>

## User preferences
- Style for new material: balanced | explain | discover
- <other session preferences the user stated>
```
