# Sources: grounding lessons in the user's material

A topic is **grounded** when the user supplies sources: PDFs, web pages, or whole
websites. The sources are the first authority for what is taught, how it is worded,
and how answers are graded. With no sources, the topic is taught from model knowledge,
and that choice is recorded so the user can add sources later.

## Sources files

With tracking on, sources live at two levels (paths per the layout in `tracking.md`):

- **Course sources**, `<course>/<course>-sources.md`: material for the whole course,
  such as a book. Cited as `C1`, `C2`, …
- **Topic sources**, `<course>/<topic>/<course>-<topic>-sources.md`, optional: extra
  material for one topic. Cited as `T1`, `T2`, … For that topic, topic sources rank
  above course sources.

The user may edit either file at any time, so the tutor reads both at the start of
every session. Each has two parts:

- **Sources (edit this list)**: owned by the user. A numbered list; the number is the
  priority (1 = highest). One path or URL per line, with an optional note after ` — `.
- **Source map (maintained by the tutor)**: one entry per source the tutor has read:
  what it covers, where (page ranges, URL + headings), when it was read, and where its
  cached text is.

Cached text of web sources lives in the `sources/` folder next to the sources file (one
Markdown file per page, e.g. `python/sources/C2-datastructures.md`) so reviews reread
the same text the lesson used, even if the page changes. PDFs stay where they are;
cache only pages whose text extraction was expensive.

Without tracking, keep the same lists and maps in the chat and include them in the
`save state` block.

## Session check (run every session, before teaching)

**New course, no course sources file:**

1. Ask: "Do you have sources to learn this from (PDF paths, web pages, or websites)?
   List them in priority order, or say none."
2. Sources given → read them (below), then propose the course sources file and wait
   for approval before writing it.
3. None → propose a course sources file whose list is empty, with the line `None yet —
   teaching from model knowledge.` The user can add sources to it later.

**New topic in an existing course:** name the course sources in one line and ask
whether this topic has extra sources. Extras → read them and propose the topic sources
file. None → no topic file.

**Returning topic:** read the course and topic sources files and compare each list
with its source map.

- New entry in the list → read it and add it to the map.
- Entry removed → drop it from the map; its cached text may stay.
- Order changed → the new order is the priority from now on.
- Source that failed before (missing file, fetch error) → try again.
- No changes → continue without comment.

Report changes in one or two lines ("Added C3: realpython.com, comprehension pages
read"). The user's edit is the request, so map updates are written directly.

## Reading a source

Locate before reading: build an outline first, then read only the sections the
current concept needs.

| Source | Outline from | Read with |
| --- | --- | --- |
| PDF | table of contents and `pdfinfo` page count | the Read tool with a page range (≤20 pages per call), or `pdftotext -f N -l M -layout file.pdf -` |
| Web page | the page's headings | a web fetch asking for the full text of the relevant sections, verbatim; when the fetch returns a summary, fetch the raw HTML and extract the text |
| Website | its table of contents, docs index, or sitemap | follow only links about the current concept, staying on that site |
| Login-only, paywalled, or script-rendered page | — | the user's browser (Claude in Chrome), after telling the user |

A scanned PDF (no text layer) is read page by page as images, which is slow; say so
and suggest a text PDF if one exists. A source that cannot be read is marked
`Unreadable: <reason>` in the map and reported to the user; teaching continues from the
remaining sources.

## Grounding rules

- Read the relevant section before teaching it, writing questions on it, or grading
  answers about it.
- Use the sources' terms, notation, and order of topics.
- Cite a locator with explanations and answer keys: `[C1, p. 142]`, `[T2, §5.1.3]`,
  where C/T is the course or topic list and the number is the position in it.
- Sources disagree → follow the higher-priority source and point out the difference.
- Source and model knowledge disagree → teach the source's version and say plainly
  what differs, so the user decides. Where code can be run, run it to settle the
  question.
- Material the sources do not cover → mark it `(not from your sources)`.
- Notes are summaries in the tutor's own words with locators; quote at most a sentence
  or two. Review questions use fresh examples, not the sources' own exercises.

## Sources file template (`<course>-sources.md` or `<course>-<topic>-sources.md`)

```markdown
# <Course> or <Course> / <Topic> — sources

## Sources (edit this list)
Number = priority (1 is highest). One path or URL per line; add a note after " — " if useful.
Changes are picked up at the start of the next session.

1. <path or URL> — <optional note>
2. <path or URL>

## Source map (maintained by the tutor)

### C1. <title>   (T1 in a topic sources file)
- Location: <path or URL>
- Type: PDF | Web page | Website
- Read: <YYYY-MM-DD>
- Cached text: <`sources/<file>.md` | none (PDF read in place)>
- Covers:
  - <topic>: <pages or URL + heading>
```
