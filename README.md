# sane-diff

> **Continued in [diff-scribe](https://github.com/tylergneill/diff-scribe)**,
> which brings sane-diff and claude-sanskrit-scribe together in one tool. This
> repository is no longer developed.

Reconciles two page-aligned transcriptions of the same text, one page at a
time, with a language model reading both, and the page images too if you
like. Language-agnostic, with Sanskrit as a default.

The **base** is the text whose readings are kept by default, usually the one
readers already trust. The **suggester** is a second transcription that
proposes changes to it. These can be OCR, a hand transcription, another
model's output, or anything in between. Both texts must carry the same page
markers, `<p.12>` or `=== 12 ===` (detected per file).

Each page is seen in isolation from every other. General prompts are set in
`agents/` and shown equally to every inference call or agent. The LLM can
issue decisions either on the level of individual diff items, or it can
rewrite the whole page.

Currently supported:
- LLM backends Claude subscription or Gemini API
- Visual reference to PDF (Claude only)
- Text-specific instructions in `input/notes.md` (Claude only)
- Diff-item-specific review of results (Claude only)
- API cost reporting (Gemini only)

With vision, keep the transcriptions in the same script as the page images;
otherwise the model has to transliterate as it reads.

## Install

| what | how | needed for |
|---|---|---|
| Python 3.9+ (tested on 3.11) | on macOS already, or `brew install python` | everything |
| `make` | `xcode-select --install` | everything |
| poppler | `brew install poppler` | extracting page images |
| litellm, tqdm, claude-sanskrit-scribe | `pip install -r requirements.txt`, with [claude-sanskrit-scribe](https://github.com/tylergneill/claude-sanskrit-scribe) checked out beside this repo (installed editable) | the Gemini run; progress bars (optional); fix-gaps' second reading |
| Claude Code | [claude.com/claude-code](https://claude.com/claude-code), then run `claude` once to log in (Max plan or higher recommended; see below) | the Claude runs |
| Gemini API key | `GEMINI_API_KEY=...` in `.env` at the repo root (gitignored), or in your environment | the Gemini run |
| meld | `brew install --cask meld` | optional: reading output against the base |

Everything else is Python standard library. `make review-items` opens images with
macOS `open`.

## Run

```sh
make init BASE=path/to/base.txt SUGGESTER=path/to/suggester.txt IMAGE=path/to/image.pdf
make prep-images
make prep-diffs
make resolve
make review-items
make clean-up
```

| target | what it does | output |
|---|---|---|
| `init` | clears `input/` (except `notes.md`), `tmp/` and `output/`, asking first if the last two hold anything, then copies in the files. `IMAGE` is optional; without it only no-vision runs work. | |
| `prep-images` | extracts every page image from the PDF into `tmp/pages/NNNN/page.jpg`, where it stays until `clean-up` | |
| `prep-diffs` | finds every disagreement, page by page, and lists pages still to resolve. Run it again whenever the texts change: a page that now agrees drops out, and a page whose diffs would change under existing verdicts is refused. | |
| `resolve` | Claude sub-agents settle each disagreement, looking at the page image | `output/claude-vision/` |
| `resolve-claude-no-vision` | the same, from the texts and notes only | `output/claude-no-vision/` |
| `resolve-gemini-no-vision` | the Gemini API rewrites each page whole, as the old notebook did | `output/gemini-no-vision/` |
| `review-items` | walks the `resolve` run's questionable verdicts, opening each page image | |
| `review-items-summary` | counts the `resolve` run's verdicts by source and confidence | |
| `review-items-no-vision`, `review-items-no-vision-summary` | the same for `resolve-claude-no-vision` | |
| `report` | writes the `resolve` run's output from its verdicts; `VISION=no` for `resolve-claude-no-vision`. Each run ends with this on its own; run it again after settling verdicts in review. | `output/<run>/` |
| `clean-up` | deletes the page images, the bulk of `tmp/`, and the crops agents made | |

Every target takes `PAGES=3-5`. `resolve-claude-no-vision` takes
`LANGUAGE=Latin` (or any language; the default is the `LANGUAGE` line in
`scripts/common.py`). The other two targets use their original prompts,
`agents/claude-adjudicator.md` and `agents/gemini-harmonizer.md`, unchanged,
and those name Sanskrit themselves.

Every `resolve*` target takes `WORKERS=10` to change how many pages run at
once: Claude sub-agents in flight (default 25, in `agents/dispatcher.md`) or
concurrent Gemini calls (default 20, in `scripts/merge.py`).

`PDF_OFFSET` depends on what the page markers in the two texts count, not on
where the PDF starts:

- If the markers already give printed page numbers (`=== 152 ===` on the PDF's
  first page), give `prep-images` the PDF page index minus the printed number,
  e.g. `PDF_OFFSET=-151` when the PDF starts at printed page 152, or
  `PDF_OFFSET=-2` when it starts at printed page 3.
- If the markers count PDF pages from 1 (`=== 1 ===` on the PDF's first page,
  as OCR that doesn't know the edition's numbering usually writes them), leave
  `PDF_OFFSET` out. Using an offset with these markers points every page at a
  PDF page that doesn't exist, so no page gets an image and a vision run has
  nothing to read. Renumber the markers to printed page numbers at the end,
  in the final text: `make renumber FILE=corrected.txt OFFSET=151` adds 151
  to every marker (the opposite sign of the `PDF_OFFSET` it replaces) and
  writes `corrected.renumbered.txt` beside it.

Directory `tmp/pages/NNNN/` takes the marker's number either way. Later image
extraction reuses the offset `prep-images` recorded in `tmp/pages/prep.json`.

Each `resolve*` ends by writing `output/<run>/`. A Claude run does this inside
its Claude session, once no page is left to dispatch; if you end the session
early, run `make report` yourself. The page images stay until `make clean-up`;
the `review-items*` targets extract any that are missing.

The `resolve*` targets differ along three axes:

| axis | variable | values |
|---|---|---|
| backend | `BACKEND` | `claude`: Claude sub-agents (on your subscription) · `gemini`: Gemini API |
| unit | `UNIT` | `item`: the model decides each disagreement and a script applies its answers · `page`: the model rewrites the whole page |
| vision | `VISION` | `yes`: the model sees the page image · `no`: it does not |

`make resolve` runs whichever combination these name (default
`BACKEND=claude UNIT=item VISION=yes`); `resolve-claude-no-vision` and
`resolve-gemini-no-vision` are shorthands for the other two that are built.
The Gemini run takes `MODEL=2.5-pro` (default `2.5-flash`); the model needs
a price in `scripts/gemini.py`.

A Claude run starts Claude Code as `claude "<prompt>"`, which follows
`agents/dispatcher.md`: `scripts/workflow.py` splits the pending pages into
workflows, each running one sub-agent per page, at most min(16, CPUs − 2)
at a time, and as many workflows run at once as it takes to reach
`WORKERS`. The session finishes the run when every page is done. An
interrupted run resumes where it stopped.

**Claude runs are token-hungry.** Each page gets a fresh sub-agent, and in
a vision run each one reads a full page image. A whole book uses a lot of
your subscription, so these runs are recommended only on a Max plan or
higher. Try `PAGES=1-3` first to see what a page costs you.

## Gemini

Every billed response, failed ones included, is logged in
`tmp/usage/gemini-2.5-flash.jsonl` with its usage, price and cost. The report
prints the running total:

```
label             pages  calls  failed  prompt tok  output tok  thought tok  cost USD
gemini-2.5-flash      2      2       0       1,733         425        5,639    0.0157
```

Prompt tokens are charged at the input rate; visible output and thinking at
the output rate, as Google bills them. The rates are in `PRICES` in
`scripts/gemini.py`, dated; keep them current. A model with no price is
refused rather than recorded at $0. `make init` deletes the ledger with the
rest of `tmp/`, after asking.

The prompt is `agents/gemini-harmonizer.md`, the old notebook's, with the two
pages filled in; it does not use `input/notes.md`. `python3 scripts/merge.py
prompt 12` prints exactly what page 12 is sent.

## Getting the two texts to line up

Before resolving, the two texts often need work to line up: page markers,
big gaps, then line by line. The steps for these sit between `prep-images`
and `resolve`:

```sh
make prep-images
make align-pages SOURCE=suggester   # ends in a chat
make prep-diffs
make fix-gaps                       # ends in a chat
make align-lines                    # ends in a chat
make prep-diffs
make resolve
```

Each ends in a Claude session that reports what it did and waits for you;
nothing in `input/` changes unless you say so there. Each has its own notes
file in `input/`, kept by `make init`: `notes_markers.md` for
`align-pages`, `notes_gaps.md` for `fix-gaps`, `notes_lines.md` for
`align-lines`.

**align-pages** puts the source's page markers into the other text in place
of its own. `SOURCE` is `base`, `suggester`, or a path to another file with
the same text and the complete set; `TARGET=both` rewrites both inputs.
Markers that agree (same number, within 20 letters) are left exactly as
they were; a wrong number is fixed in place; a missing marker goes in on
its own line, adding no blank lines, so the spacing that tells a new
paragraph from prose running across a page survives. Nothing else in the
text changes, and the script checks that. The placing is done by
`scripts/align.py`, with `scripts/transfer_page_markers.py`, a copy of
hansel-data's.

It writes `tmp/align/<role>.txt` and `report.txt`, worst first. The session
then looks at the flagged pages in their images and tells you what
happened on each: old markers misnumbered, a marker missing, the transfer
unsure but right, or wrong. If a passage one text lacks throws the transfer
off, the report says where (`LOST from page 214 on ... page(s) 214, 215,
216 not in the base`): close that gap first, then run it again.

**fix-gaps** closes the big gaps: a run of about a line (8 words) or more
that one text has and the other lacks, and a line repeated within a few
lines in one text only, the usual OCR failure. Anything smaller is left to
resolve. Each page with gaps goes through two agents: scribe
([claude-sanskrit-scribe](https://github.com/tylergneill/claude-sanskrit-scribe))
transcribes the lines around each gap from the page image, finding them by
the words just before and after, and without seeing the gap's text in
either transcription; then a settler (`agents/gap-settler.md`) decides each gap from the two
texts, scribe's reading as a second opinion, and the image, making both
texts read the same there. A gap it can't decide, or a passage that isn't
on the page's image at all, it leaves open. `scripts/gaps.py` then checks
that every change falls within a gap (a page whose edits stray is set
aside), and writes `tmp/gaps/base.txt`, `suggester.txt` and `report.txt`:
what was done, by kind, and the open cases, hardest first.

`SCRIBE_PROFILE` (default `deva_print`) is scribe's profile for the
edition. A `## Scribe` section in `notes_gaps.md` is passed to scribe as
notes on the edition; the rest of the notes, being about the two texts,
goes to the settler only.

**align-lines** lines the two texts up line by line. Neither text's layout
can simply be copied, so an agent per page (`agents/line-setter.md`) first
sets out the base's lines following the print, diplomatically: one line
per prose paragraph, one per verse line, and a blank line between blocks.
`notes_lines.md` says where the text should differ from the print. It
changes only whitespace, and keeps each page's start
and end, which say whether the page runs on from the one before.
`scripts/lines.py` then refuses any page whose words changed, and carries
the base's layout over to the suggester by aligning the words. It writes
`tmp/lines/base.txt`, `suggester.txt` and `report.txt`.

The agents run on Sonnet by default (`LINES_MODEL=` with nothing uses the
session's model). In a test on four
pages, it set them out as the default did, except for one verse the print
runs on like prose: Sonnet kept it as printed, the default set it out as
verse. Say which you want in `notes_lines.md`.

## Review

Output should be inspected directly with a good diff tool like [Meld](https://meld.en.softonic.com/)

```sh
meld input/base.txt output/claude-vision/corrected.txt
```

Pro tip: to make the changed characters stand out in bright yellow (instead of the default pale blue), edit `/Applications/Meld.app/Contents/Resources/share/meld/styles/meld-base.style-scheme.xml` and change the `meld:inline` line to `<style name="meld:inline" background="#ffff00" foreground="#000000"/>`, then restart Meld. A Meld update will replace that file, so you'll have to make the edit again after upgrading.

![Meld with changed characters highlighted in yellow](docs/meld-yellow-hack.png)

To put a number on it, `scripts/count_diffs.py` counts the differences Meld
would highlight, one per yellow inline span (`--unit word` for words,
`--unit block` for Meld's blocks, `-v` to list each with context):

```sh
python3 scripts/count_diffs.py input/base.txt output/claude-vision/corrected.txt
```

`corrected.marked.txt` shows each change with its verdict:

| mark | |
|---|---|
| *(none)* | base kept, high confidence |
| `{+}` | suggester adopted |
| `{!}` | agent override — neither candidate |
| `{~}` `{?}` | medium / low confidence, combined (`{+~}`, `{!?}`) |

This same markup in `corrected.marked.txt` is consumed by sane-diff's own
review system: `make review-items` opens a CLI interface that walks the low- and
medium-confidence verdicts page by page, showing the base, the suggester,
the reading and the agent's note, and opens each page image without raising
the viewer (so place the image viewer window where you want it first).
High-confidence verdicts are never shown. For narrower
walks, `scripts/review.py --overrides` shows only `other` verdicts, and
`--low` only low-confidence ones.

Between pages, `b` or `s` rewrites a verdict to the base or the suggester
(`b3` for item 3 on a page with several), saving at once. It becomes
`decided_by: human` at `high` confidence and drops out of later walks.

`scripts/review.py --set p0002-002=suggester` settles one named item without
walking. For a reading neither source has, edit the page's verdict file:
`choice` to `other`, and the `reading` yourself. Don't edit `corrected.txt`;
the report regenerates it.

**Settling verdicts changes only the verdict files.** To see the change in
`output/`, run `make report` after reviewing the `resolve` run, or
`make report VISION=no` after reviewing `resolve-claude-no-vision`. The page
images stay, for another walk.

`report.flagged.tsv` lists the overrides and low-confidence readings,
`report.tsv` every item, `report.json` the same plus totals.

## How the item unit decides

Most disagreements are easy — a dropped mark, a typo — and are settled
automatically. The hard ones are left for you at low confidence. The base is
the default: the agent adopts the suggester's reading when the evidence
points to it, and proposes its own (`other`, at most medium confidence) only
when neither can be right. A wrong correction is hard to find once applied,
while an open item costs a minute of review. Every verdict is applied;
confidence only sets the mark. The reasoning is in `docs/adjudicate-spec.md`.

## Starting over

`make init` starts a new text. To redo a run, delete its verdict files
(`tmp/pages/*/verdicts.json`, or `verdicts.claude-no-vision.json`), or for
Gemini `tmp/pages/*/merged/`, and resolve again; for one page, delete just
its file.
