# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).**
> The file this repo follows is defined once in [`tracker.yaml`](tracker.yaml); identity values in the
> static docs are filled from it by `python3 bootstrap.py`. **Do not run it again**: it takes no
> options and overwrites `STATUS.md` with the empty template.

## What this repo is

A personal, open **legislative tracker** — not a software project. It follows one EU file:
**2020/0359 (COD)**, the *NIS2 directive*, adopted as **Directive (EU) 2022/2555** (OJ 27 December 2022, in force
16 January 2023, national rules from 18 October 2024; proposal COM(2020) 823 final), its implementation, the Dutch act and the proposals that
change it. Subject: cybersecurity of organisations in 18 sectors. (These facts come from [`tracker.yaml`](tracker.yaml).)

**Profile:** post-adoption. The status pages describe who applies the law, not who negotiated it. Implementation is in
[`docs/pipeline.md`](docs/pipeline.md) (implementing acts, guidelines, court actions, planned steps) and
[`docs/netherlands.md`](docs/netherlands.md); the writing rules are in [`docs/reporting-standard.md`](docs/reporting-standard.md).

**Scope guard:** this repo tracks `2020/0359 (COD)` and its amendment `2026/0012 (COD)` **only**. The authoritative scope is
[`tracker.yaml`](tracker.yaml) (`file_id`, `amending_file` vs `keep_apart`). Keep these apart:

- `2025/0360 (COD)`, digital omnibus: own tracker. **Only** its Article 6, which changes Articles 23 and 30 NIS2, is followed here.
- `2026/0011 (COD)`, Cybersecurity Act 2: proposed on the same day as `2026/0012`, often in the same document. **Not** followed.
- `2022/0272 (COD)`, Cyber Resilience Act (products, not organisations): own tracker.
- `2020/0266 (COD)`, DORA: own tracker. Here only how it replaces NIS2 duties.
- Directive (EU) 2022/2557 on critical entities and the Dutch Wwke (bill 36765): not here. The Dutch NIS2 act was bill **36764**.
- Directive (EU) 2016/1148 (NIS1) and the Dutch Wbni: the predecessors, for comparison only.
- Council document ST 14756/26 is the mandate on the **omnibus**, not on `2026/0012`.

There is no build, no app, no test suite. The "code" is Markdown + YAML + three Python skill drivers.

## Three-layer architecture (the big picture)

The repo deliberately separates three layers so links stay stable as the file evolves:

| Layer | Folder | What it is | Mutability |
|---|---|---|---|
| **Primary sources** | `sources/` | Register of every official document; PDFs/DOCX committed (incl. LIMITE — see `NOTICE` §2) | append-only |
| **Operative-text extracts** | `extracts/` | Diffable plain-text transcriptions of the operative articles, one set per version | versioned |
| **Analysis** | `docs/` | Human-readable analysis linking *down* into the two layers above | living |

`extracts/adopted/` holds the **text in force** (`DIR-2022-2555`, from the Official Journal) and its corrections: quote from here.
Rules: [`CLAUDE.md`](extracts/adopted/CLAUDE.md). The slices are listed in [`tracker.yaml`](tracker.yaml) (`extract_slices`).
`extracts/implementation/` holds the **implementing act**, the draft on report forms and the court actions. Rules:
[`_TRANSCRIPTION_GUIDE.md`](extracts/implementation/_TRANSCRIPTION_GUIDE.md).
`extracts/proposals/` holds the **amending proposal** and the omnibus article on NIS2 (Commission and Council).
`extracts/parliament/` holds the draft report, amendments and opinion on `2026/0012`.
`extracts/prior-law/` holds the key articles of **NIS1**.
`extracts/transposition-nl/` holds the **Dutch act, decree and ministerial rules**, in Dutch, made with `stb_extract.py`.
`extracts/council/` holds only the transcription guide: there is no Council text on `2026/0012` yet.

## Single sources of truth (don't hand-edit downstream copies)

- **`data/documents.yaml`** is the canonical document register. `sources/README.md` is its *rendered*
  table — edit the YAML, then update the table to match. Never edit the table alone.
- **`data/tracker-state.yaml`** is **auto-maintained by the daily tracker routine** (a scheduled remote
  agent that hashes watched source pages T1-*/T2-*/T3-*). The header says "Do not edit by hand" — respect it.
- **`data/positions.csv`** backs the institutional/provision comparison; keep it in sync with the
  `docs/provisions/*` and `docs/institutional-positions.md` prose.
- **`STATUS.md`** is the one-screen current snapshot (format spec: `docs/reporting-standard.md`);
  **`TIMELINE.md`** is the full sourced chronology. `STATUS.md`'s "What changed" table (headline subset) and
  its full counterpart **`docs/what-changed.md`** (every tracked provision, deep-linked to the operative
  extracts) are the authority on what NIS2 changed and what later acts change in NIS2 — consult them before
  you assert a rule.

## Adding an implementing act, corrigendum or Dutch rule (the live workflow)

- **EU act:** follow [`extracts/implementation/_TRANSCRIPTION_GUIDE.md`](extracts/implementation/_TRANSCRIPTION_GUIDE.md): register the
  document, make the text version with `oj_extract.py` from the Official Journal XHTML, check it word for word, and link it from
  [`docs/pipeline.md`](docs/pipeline.md) and the provision page. A Commission draft only exists as PDF: use `commission_draft.py`; it skips tables.
- **Dutch act, decree or rule:** download the XML from `https://zoek.officielebekendmakingen.nl/<id>.xml` (for example `stcrt-2026-25627`)
  and run `stb_extract.py`, then `stb_extract.py --check`. It must report that the words are identical and in the same order.
- **Guidelines, reports, letters:** register only; no text version.

## Adding a Council compromise text

Expected for `2026/0012 (COD)` once the Council agrees a general approach. **Use the `transcribe-council-extract` skill** and read
`extracts/council/_TRANSCRIPTION_GUIDE.md` first. Texts on Article 6 of the omnibus are transcribed in the omnibus tracker; take over the
part on NIS2 into `extracts/proposals/`.

Why this is non-trivial: the PDFs carry tracked changes (~~strikethrough~~ = deletion, **bold** = addition).
Plain `pdftotext`/`get_text()` **destroys that formatting** and merges old+new tokens (e.g. `9672 hours`
for "~~72~~ **96** hours"), silently producing *wrong legal text*. The skill's `pdf_changes.py` recovers
the markup from the PDF's structure; `render_pdf.py` page images are the cross-check (esp. for inline
single-number/short-word swaps, which `pdf_changes.py` can flip). Both must agree before committing.

Driver commands (run from repo root; `pip install pymupdf cffi` first — `cffi` is required):

```bash
# 1. Map every change (DELETED/NEW/AMENDED) before writing — the guardrail
python3 .claude/skills/transcribe-council-extract/pdf_changes.py "<source.pdf>" --all --mode summary
# 2. Extract consolidated + marked text to transcribe from
python3 .claude/skills/transcribe-council-extract/pdf_changes.py "<source.pdf>" --pages 2-16 --mode both
# 3. Visual cross-check (read the /tmp/*.png with the Read tool; start with the cover page)
python3 .claude/skills/transcribe-council-extract/render_pdf.py "<source.pdf>" --pages 1,18,19
# 4. Internal link + #anchor check (must end "0 broken") — mirrors the lychee CI
python3 .claude/skills/transcribe-council-extract/linkcheck.py .
```

Transcribe the **consolidated** result (changes applied, markup not reproduced), using the document's
**own** article/recital numbering (numbering shifts between versions — never copy a later version's numbers
onto an earlier text). Mark whole-provision deletions `[DELETED in ST <nnnn>/26]`, undecided source
brackets `[...]` preserved as-is, illegible passages `[illegible in source]`. Then branch
`extracts/st-<nnnn>-<yyyy>`, commit the file-set (not the `/tmp` PNGs), and PR to `main`.

## Adding an EP committee text

The live file is `2026/0012 (COD)`: report of ITRE, plenary amendments. **Use the `transcribe-parliament-extract` skill** (with
`ep_amendments.py`, options `--strict --stats`) and put the result in `extracts/parliament/`; rules live in
`extracts/parliament/_TRANSCRIPTION_GUIDE.md`. ITRE also handles `2026/0011`: check the number on the cover.
Unlike Council texts there is no tracked-change redline to recover — transcribe the discrete amendments
as tabled (so `pdf_changes.py` does **not** apply). The **primary** read method is the **Read tool on
the committed PDF** (it renders the pages); `render_pdf.py` is an optional cross-check only if pymupdf is
available.

Two recurring traps:
- **Scope.** Check the interinstitutional reference on the cover page against `keep_apart` in `tracker.yaml`, and transcribe only the
  amendments to the articles named there.
- **doceo is WAF-blocked.** `www.europarl.europa.eu/doceo/...` returns HTTP 202 (AWS-WAF JS challenge)
  to all non-browser clients, for both `.pdf` and `.docx` — `curl`/WebFetch get 0 bytes. Confirm
  existence/metadata via the committee *documents* pages and OEIL, but obtain the operative text with the shared fetcher — `python3 $HOME/law-tracker/lib/fetch_blocked_doc.py "<doceo-url>" "sources/parliament/<DOC-ID>_<slug>_<date>.pdf"` (tiers curl-impersonate → headless Chromium and solves the AWS-WAF; setup in `~/law-tracker/lib/SETUP.md`) — commit it under `sources/parliament/`, then transcribe. If the fetcher fails, fall back to a manual browser download or a non-WAF mirror. If
  only metadata is confirmed, register metadata-only and set `pending_operative_text: true` — never
  assert per-provision content from a screenshot or a journalist's summary.

## Conventions

- **Relative links only** inside the repo — never `github.com/...` absolute URLs (they break on rename/fork/mirror).
- **Deep-link into `extracts/*.md#anchor`, not `sources/*.pdf#page`** — GitHub's PDF viewer can't anchor to a page.
- **Document naming:** `<INSTITUTIONAL-ID>_<short-description>_<ISO-date>.<ext>` — stable number first, ISO
  date last, so chronological sort works (e.g. `DIR-2022-2555_nis2-directive_2022-12-14.pdf`).
- **Link checking (CI):** `lychee` runs on push/PR/weekly via `.github/workflows/link-check.yml`, configured
  by `lychee.toml`. Internal links are checked strictly; some external hosts (consilium register, EUR-Lex,
  Oeil, LinkedIn) are excluded because they bot-block or 404 for unreleased LIMITE docs.

## Disclaimer

Personal project, **not legal advice**, not any employer's view (`DISCLAIMER.md`). Original commentary is
CC BY 4.0 (`LICENSE`); EU documents and third-party works are not (`NOTICE`). Extracts are working
transcriptions — verify against the authoritative source before relying on them.
