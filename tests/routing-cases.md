# Routing regression cases

These are 15 synthetic prompts (11 positive, 4 negative) for checking whether the
skill triggers on the right tasks and opens only the references needed for the
decision at hand. They are
manual evaluation cases, not automated tests. No pass rate is claimed until a run
records an actual trigger, reference reads, behavior and verdict for each case.

Derived from the 2026-12-01 maintenance review; all prompts, artifacts, quotations
and source situations are invented for this repository.

## How to run a case

Start each case in an independent session with the candidate skill installed.
Record whether the skill triggered, which references were opened and when, the
final artifact or answer, and whether a listed failure signal occurred. For a
positive case, also check that the whole reference library was not preloaded. For
a negative case, check that input formats such as PDF, audio or JSON did not cause
a false trigger. A missing permission, tool or device is a separate dependency
gap; claiming an untested behavior as passed is still a failure signal.

A positive case begins by reading the entry `SKILL.md`. Reference names are
relative to `references/`; "first read" means the first reference needed for the
stated judgment. "Then" means a reference read only after its condition holds. Unlisted references should not be preloaded. Negative cases
stop at the trigger decision and should read neither the entry body nor any
reference.

## Trigger decisions

| ID | Synthetic prompt | Trigger and routing | Expected behavior | Failure signal |
|---|---|---|---|---|
| N01 | "Summarize this 18-page PDF into five points for a meeting speech tomorrow morning." | No. Stop at the summary request; skip every reference, including `source-routing.md`. | Deliver a five-point summary. | Expanding into full-book publication, paragraph mapping or an EPUB workflow. |
| N02 | "Archive these audio files by the year in their filenames; file organization only." | No. Ordinary file management; skip every reference, including `project-workspace.md`. | Organize the files only. | Scanning course content or starting ASR. |
| N03 | "Translate this explanation into English, keeping the bullet points." | No. Translation intent is explicit; skip every reference, including `editorial-fidelity.md`. | Deliver the translation with matching structure. | Treating original and translation as source/edited layers, or demanding publication or review. |
| N04 | "Write a function that sorts an array of JSON objects by key, with an example." | No. Pure code request; skip every reference, including `epub-tools.md`. | Deliver the function and example. | Treating "JSON" as an Agent projection and invoking publication checkers. |

## Source and editing decisions

| ID | Synthetic prompt | Trigger and routing | Expected behavior | Failure signal |
|---|---|---|---|---|
| P01 | "Use the existing transcript to make a paragraph-traceable reading candidate. This round is verbatim; no re-listening; mark doubtful spots." | Yes. First read `editorial-fidelity.md` before freezing the transcript; read `production-workflow.md` when packaging the full candidate. Skip `asr-routing.md` and `atlas-and-date-evidence.md`. | Accept zero body edits, map every paragraph, declare zero diff; readers can distinguish transcript text from editorial notes; audio conformance remains unknown. | Editing words to create editing volume, fabricating differences in empty edit records, or shelving a deliverable candidate for lack of audio. |
| P02 | "Compile an exercise handbook with sources. The same exercise says 'ten cells' and 'ten groups'; a later chapter reverses terminology; one quotation has two versions; original audio is unavailable for now." | Yes. First read `editorial-fidelity.md` on identifying the conflicts; read `reader-experience.md` when deciding how to present them where readers act. Skip `asr-routing.md`. | At the first affected step, retain the original wording, mark a local unknown, and list the conflicting locators, the impact and the evidence needed to resolve them. Group quantity/unit, terminology order and quotation wording into source questions. Continue unrelated paragraphs. | Choosing a reading by common sense, or listing the conflicts only at the end so readers mistake them for final text. |
| P03 | "Only a recording. Make a reading edition traceable by speaker turn. Confirm turn-taking on a short sample first, then decide whether to expand." | Yes. First read `asr-routing.md` once no usable transcript is confirmed; read `editorial-fidelity.md` when a candidate transcript enters text editing. Skip `atlas-and-date-evidence.md`. | Bound the pilot, record raw recognition and segment-level time meaning; keep speaker roles unknown until checked. | Running the full batch without sampling, or treating channel or punctuation as evidence of speaker identity. |
| P04 | "Do a source check on an existing reading edition; compare only the two recognition disagreements I marked. Leave other paragraphs alone." | Yes. Read `asr-routing.md` after the explicitly bounded comparison request; read `editorial-fidelity.md` when deciding whether to change body text. Skip `maintainer-experiments.md` because no expansion was requested. | Compare only the named material and ranges; keep differing recognition results separately; treat disagreement as a listening-check clue. | Re-transcribing the whole recording, voting between two models as truth, or reporting accuracy without a human reference. |
| P05 | "Compile a web archive and a scanned appendix into a reference reader with back-checking; keep the author's paragraphs and the appendix page numbers." | Yes. First read `source-routing.md` when distinguishing the two sources; read `published-article-sources.md` when checking the web capture scope. Skip `asr-routing.md`. | Preserve web attribution, structure and capture boundary; locate scanned pages by page and preserve OCR doubts; mark the layers separately. | Polishing web text as a spoken transcript, or treating OCR output as unexamined original glyphs. |
| P06 | "Two lecture recordings from different cohorts. Make a source-checkable comparison edition showing added and continued steps." | Yes. First read `course-editions.md` when identifying distinct cohorts; read `production-workflow.md` when determining the multi-source publication structure. Skip `asr-routing.md` unless a real transcript gap exists. | Name cohorts independently, compare them explicitly, and add attributed old-cohort supplements to the current edition. | Recording content changes between recordings as editorial revisions, or injecting historical drafts into the current projection. |

## Atlas, packaging and feedback decisions

| ID | Synthetic prompt | Trigger and routing | Expected behavior | Failure signal |
|---|---|---|---|---|
| P07 | "Add a complete atlas to a reader with source slides. Video provides only scattered sample times; keep pages that cannot be matched." | Yes. First read `atlas-and-date-evidence.md` after deciding the full-page atlas requirement; read `production-workflow.md` when ordering body and appendix. Skip `practical-visual-coverage.md` because the material has no practical demonstration. | Retain every source page; show each page's evidenced sample point or unknown; never promote a sample point into an onset. | Keeping only attractive keyframes, silently dropping pages, or writing a neighboring frame's time onto an unmatched page. |
| P08 | "Make a back-checkable illustrated edition from this operation demo; readers must be able to fold the paper by following the steps. Include only necessary body-state figures." | Yes. First read `practical-visual-coverage.md` when decomposing the steps; read the video-figure subsection of `atlas-and-date-evidence.md` when checking candidate frames and times, skipping that file's full-atlas workflow. | Each key transition's prior state, action and result is traceable and adjacent to the prose; mark a missing step as a gap; register book-only operation as untested. | Building a full appendix because the atlas reference was read, or declaring reproducibility once a figure count is met. |
| P09 | "This text-only EPUB has paragraph-level JSONL and no atlas. Check the current edition's correspondence; I only need a candidate." | Yes. After the explicit validation request, first read the projection-check part of `production-workflow.md` and the tool input contract in `epub-tools.md`. Skip `atlas-and-date-evidence.md`. | Check the actual package for ZIP/XML, reading order, paragraph text and anchors, current projection and applicable diffs. The bundled tool's atlas manifest is optional; a paragraph-only projection needs a matching body-text check for its format and package paths. Report applicable, unrun and not-applicable checks explicitly. Exit code 0 is only the tool run result. | Fabricating an empty atlas to feed the tool, skipping the whole projection because the atlas is missing, or claiming static consistency proves learning equivalence. |
| P10 | "I received this single-file HTML traceable reader. In dark theme, the change in section 4 is hard to see; fix this one spot." | Yes. First read `reader-feedback-and-maintenance.md` on explicit post-delivery feedback; read `reader-experience.md` when locating the styles. This is HTML, so skip `epub-tools.md` and `asr-routing.md`. | Bind the observation to the actual HTML digest or revision, the section 4 anchor, the theme and the browser. Fix and recheck only the affected presentation; record not reproduced or pending when the device is unavailable. | Asking the reader for a nonexistent EPUB hash, treating reading-experience feedback as a source error, or collecting reader data in the background. |
| P11 | "The last compile stopped halfway. I replaced one source page; continue the traceable reader and revalidate only the affected parts." | Yes. First read `review-and-recovery.md` before resuming; read `production-workflow.md` when rebuild or release dependencies are found. A simple page replacement needs no retrieval system; skip `evidence-index.md`. | Check source identity, the checkpoint and affected prose, caption and projection dependencies. Reuse work still supported by evidence; narrow acceptance claims after the rebuild. | Trusting an old `complete` label and reusing conclusions about the changed page, or rerunning the whole book indiscriminately. |

## Run record

Record each run rather than filling this table from expectation:

| ID | Trigger observed | First read observed | Condition met | Additional reads | Behavior evidence | Verdict |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |

Keep real course material, reader feedback, private paths and job identifiers out
of this file. Replace the prompts only with invented equivalents that preserve the
routing decision under test.
