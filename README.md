# NIS2 Directive Tracker — File 2020/0359 (COD)

A personal, open tracker for the EU **NIS2 directive**, adopted as
[Directive (EU) 2022/2555](http://data.europa.eu/eli/dir/2022/2555/oj). It sets a common level of cybersecurity for organisations in 18
sectors: security measures, responsibility of the board, incident reports, registration and supervision.
The tracker follows how it is put into practice, with extra attention for the **Dutch Cyberbeveiligingswet**, and the proposals that would change it.

> **Built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).**
> The file this repo follows is set once in [`tracker.yaml`](tracker.yaml). The directive is adopted, so the pages follow the
> **post-adoption profile** in the [reporting standard](docs/reporting-standard.md): who applies the law, not who negotiated it.

> **Scope.** This repo tracks `2020/0359 (COD)` — Commission proposal **COM(2020) 823 final** of 2020-12-16, now Directive (EU) 2022/2555 —
> its implementation, and changes to it: the amendment **`2026/0012 (COD)`** in full and Article 6 of the digital omnibus (`2025/0360`).
> It is **not** the Cyber Resilience Act (`2022/0272`), the Cybersecurity Act 2 (`2026/0011`), DORA (`2020/0266`) or the critical entities
> directive. The Cyber Resilience Act, DORA and the digital omnibus have their own trackers.
> See [`tracker.yaml`](tracker.yaml) (`file_id` vs `keep_apart`).

**Current status (high level):** NIS2 is **in force** and national rules had to apply from **18 October 2024**; in the Netherlands the **Cyberbeveiligingswet** has applied since **15 August 2026**. The Commission has taken **Ireland, Spain and France** to court for missing transposition. **Two pending files would change the text**: the NIS2 amendment of January 2026 (`2026/0012`), on which Parliament's lead committee has not voted, and the digital omnibus. The Commission must review the directive by **17 October 2027**. Snapshot: **[`STATUS.md`](STATUS.md)**.

---

## How this repo is organised

The repo deliberately separates three layers so that links stay stable over time:

| Layer | Folder | What it is | Mutable? |
|---|---|---|---|
| **Primary sources** | [`sources/`](sources/) | Register of every official document, with links to authoritative copies | append-only |
| **Operative-text extracts** | [`extracts/`](extracts/) | Plain text of the operative articles — [`adopted/`](extracts/adopted/) is the text in force, [`implementation/`](extracts/implementation/) the implementing act, a draft and the court actions, [`proposals/`](extracts/proposals/) pending changes, [`parliament/`](extracts/parliament/) amendments, [`prior-law/`](extracts/prior-law/) NIS1, [`transposition-nl/`](extracts/transposition-nl/) the Dutch act, decree and ministerial rules | versioned |
| **Analysis** | [`docs/`](docs/) | The human-readable analysis that links *to* the layers above | living |

### Navigation

- **[`STATUS.md`](STATUS.md)** — where the file stands right now (one screen).
- **[`TIMELINE.md`](TIMELINE.md)** — full chronology, every entry linked to a source.
- **[`docs/summary.md`](docs/summary.md)** — the plain-language summary.
- **[`docs/what-changed.md`](docs/what-changed.md)** — NIS1 against NIS2, and NIS2 against the proposed changes.
- **[`docs/pipeline.md`](docs/pipeline.md)** — implementing acts, guidelines, court actions and planned steps, per stage.
- **[`docs/netherlands.md`](docs/netherlands.md)** — the Cyberbeveiligingswet: who, which supervisor, registration, sector rules, the EU case.
- **[`docs/provisions/`](docs/provisions/)** — one page per subject, among them the [pending amendment](docs/provisions/pending-amendment-2026-0012.md) and the [financial sector](docs/provisions/financial-sector-dora.md).
- **[`docs/fault-lines.md`](docs/fault-lines.md)** — what is contested now, by whom and why it matters.
- **[`docs/institutional-positions.md`](docs/institutional-positions.md)** — who applies the directive, and how the institutions stand on pending changes.
- **[`docs/stakeholders.md`](docs/stakeholders.md)** — advisory bodies and stakeholders.
- **[`docs/instruments/related-instruments.md`](docs/instruments/related-instruments.md)** — related law and what is not tracked here.
- **[`docs/reporting-standard.md`](docs/reporting-standard.md)** — how the status pages are written.
- **[`sources/README.md`](sources/README.md)** — the document register.
- **Dutch memo** (private; needs access) — [Memo NIS2: stand van zaken 31 december 2026](https://claude.ai/artifact/NXRtEktdxa5RjbsQNZKqhp)

---

## Linking conventions

1. **Relative links only.** Never link to `github.com/...` absolute URLs inside the repo — relative
   paths survive renames, forks and a move to a private mirror.
2. **Deep-link into extracts, not PDFs.** GitHub's PDF viewer does not support reliable
   `#page=` anchors, so to point at a specific article use the markdown extract's heading anchor,
   e.g. `extracts/adopted/DIR-2022-2555_risk-management-reporting-art20-25.md#article-23-4`.
3. **Source PDFs are committed in `sources/`.** The register also records the authoritative URL of each document. See
   [`NOTICE`](NOTICE) §2. The markdown extracts in [`extracts/`](extracts/) are the *linkable* working copies — link
   `extracts/...md#anchor`, not `sources/...pdf#page`.

## Naming convention for documents

`<INSTITUTIONAL-ID>_<short-description>_<ISO-date>.<ext>` — the stable document number first,
ISO date last, so chronological sort always works
(e.g. `DIR-2022-2555_nis2-directive_2022-12-14`).

## Contributing / adding a document

Open an issue using [`.github/ISSUE_TEMPLATE/new-document.md`](.github/ISSUE_TEMPLATE/new-document.md),
or run the `register-document` skill: it adds the entry to [`data/documents.yaml`](data/documents.yaml),
regenerates the register row in [`sources/README.md`](sources/README.md). A draft or final implementing measure also gets a text
version; see the [guide](extracts/implementation/_TRANSCRIPTION_GUIDE.md).

---

## Reusing this template for another EU file

This repo was made from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).
To track a different file: *Use this template* → fill `tracker.yaml` → run `python3 bootstrap.py` →
follow the template's `SETUP.md`.

## Disclaimer & licence

This is a **personal project** published in a personal capacity. It is **not legal advice** and does
**not** represent the views of any employer. See **[`DISCLAIMER.md`](DISCLAIMER.md)**.

- Original analysis and commentary in this repo: licensed under **CC BY 4.0** — see [`LICENSE`](LICENSE).
- EU documents and third-party works are **not** covered by that licence — see [`NOTICE`](NOTICE).
