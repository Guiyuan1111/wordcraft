# Writing Insights

Writing Insights answers "how readable is my document, and where can it improve?" with
deterministic text statistics — no network, no language model. It lives in the
`wordcraft-insights` crate (layer L2, like `layout` and `docx`: it reads the document model and
nothing below `engine`).

## Where you find it

- **Desktop app** — Review › Proofing › **Writing Insights** opens the side panel. The panel
  refreshes itself whenever the document changes (the report is cached against the document
  revision, so scrolling and selecting never recompute it).
- **CLI** — `wordcraft-cli insights <file> [--json] [--notes] [--format text|markdown|html|csv] [--out <file>]` prints the report or writes it to a file.
- **Command bus** — the `review.insights` command (`{"includeTextBoxes": true|false}`) returns the
  report as JSON, with every finding annotated `pos: {story, path, off}` for jump-to-source.
- **MCP** — `review.insights` is exposed like every other command.

## What the report contains

| Section | Contents |
|---|---|
| Document | words (Latin words + CJK characters), characters, sentences, paragraphs, estimated reading and speaking time |
| Readability | Flesch Reading Ease with a plain-language band, and the school-grade band averaged over Flesch-Kincaid, Gunning Fog, SMOG, Coleman-Liau and ARI |
| Sentence length | a nine-bucket histogram (1–5, 6–10, …, 41–45 words) and the five longest sentences, clickable in the panel |
| Top words | the 20 most frequent content words (stop words removed, Latin only) |
| Issues | long sentences, passive voice, wordy phrases, filler adverbs, repeated words, repeated sentence openers, long paragraphs, vague phrases — each with a message and a click-to-jump range |

Mixed Latin/CJK text is measured with both traditions: words for the Latin runs, characters per
sentence for CJK (the measure Chinese style guides use). When a document is too short, or CJK
dominates, the Latin formulas return nothing rather than a nonsense grade.

## Design notes

- **Everything is statistics.** Tokenising (UAX-style word bounds, one token per CJK character),
  sentence splitting (abbreviation-aware, CJK full stops) and syllable counting (vowel-group
  method, digits count as one syllable) are all local and deterministic; the same input always
  yields the same report.
- **Findings carry positions, the UI stays dumb.** Detectors report byte ranges inside the
  paragraph's text; the report builder attaches the body block path. The panel only reads the
  JSON — `ui-egui` does not depend on the insights crate.
- **Analysis cannot fail.** Following the crate-wide no-panic discipline, hostile input yields an
  empty report, never a panic; `review.insights` is a pure command, so refreshing the panel never
  touches the undo stack.
- **Tables are analysed recursively.** A sentence inside a table cell is found, labelled with its
  full path (`[block, row, cell, paragraph]`), and jumps correctly. Notes and text boxes add to
  the counts (`--notes`) but never to findings or jump targets, since only the body has stable
  paths.

## 0.7.0 additions

- **CJK readability band.** CJK-dominant documents (three or more sentences) get a length-based
  band from the measure Chinese style guides use — average non-whitespace characters per
  sentence: ≤20 "Easy read · short sentences", ≤35 "Moderate · general audience", ≤50
  "Dense · high-school level", otherwise "Heavy · academic/professional". It fills the report's
  `cjk` field (the Latin `grade` stays `None` for these documents), shows in the panel's
  Readability section, and renders as a `CJK band` row in the Markdown/HTML outputs (the text report prints `cjk band: …`; CSV carries `cjk_chars_per_sentence` / `cjk_label`).
- **Two new detectors.** Long paragraphs (above 150 words in Latin-dominant paragraphs, above 320
  characters excluding newlines in CJK-heavy ones — `cjk*3 > words`) are flagged with their full range; vague
  attributions — "studies show", "it is widely known" and six more English phrases, plus
  twelve Chinese ones ("有关部门", "据统计", "众所周知", …) — are reported per occurrence with
  the suggestion "Attribute the claim or drop it". The Issues list now has eight kinds.
- **HTML export and CLI `--out`/`--format`.** `report::to_html` renders a standalone document
  (inline styles, system-ui/'Segoe UI'/'Microsoft YaHei' font stack, no external assets). The
  CLI writes the rendered report to a file with `--out` or to stdout without it:

  ```sh
  wordcraft-cli insights report.docx --format html --out report.html   # standalone page
  wordcraft-cli insights report.docx --format markdown                  # to stdout
  ```

  `--format` takes `text` (default), `markdown`, `html` or `csv`; `--json` still prints the raw report.
- **CSV export.** `report::to_csv` renders the summary (`section,key,value`) and the findings as
  two RFC 4180 tables — CRLF rows, fields holding commas or quotes escaped — ready for a
  spreadsheet; `--format` now also takes `csv`:

  ```sh
  wordcraft-cli insights report.docx --format csv --out findings.csv
  ```
