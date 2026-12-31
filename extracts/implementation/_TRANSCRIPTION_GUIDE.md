# Transcription guide — implementing acts, drafts, Dutch rules

Rules for the text versions in this folder and in [`../transposition-nl/`](../transposition-nl/). The text must be exact, so that a later
version can be compared with it.

## Which documents

- **Transcribe** every implementing or delegated act under NIS2, a corrigendum that changes the English text, and any draft that the
  Commission puts out for consultation. Of a judgment or action: the operative part and the key paragraphs.
- **Transcribe** every Dutch act, decree or ministerial rule under the Cyberbeveiligingswet, in Dutch, in `../transposition-nl/`.
- **Not transcribed:** guidelines, reports, letters and protocols. They stay in the [register](../../sources/README.md).
- **The text of the directive itself** belongs in [`../adopted/`](../adopted/).

## File names

`<TYPE>-<year>-<number>_<topic>_final.md`. `IR` is an implementing regulation, `DR` a delegated regulation. A draft:
`<TYPE>-DRAFT-<year>_<topic>_draft.md`. Dutch rules: `STB-<year>-<number>_<topic>.md` or `STCRT-<year>-<number>_<topic>.md`.

## Making a text version

**Official Journal**

1. Get the XHTML from Cellar: `http://publications.europa.eu/resource/celex/<CELEX>` with the headers
   `Accept: application/xhtml+xml` and `Accept-Language: eng`. No WAF. Get the PDF for `sources/implementation/` as well.
2. Run the script from the root of the repo:

   ```bash
   python3 -I .claude/skills/transcribe-council-extract/oj_extract.py <file.html> --list
   python3 -I .claude/skills/transcribe-council-extract/oj_extract.py <file.html> --articles 1-7 --recitals --annexes > /tmp/out.md
   ```

**Commission draft (PDF only)**

`python3 .claude/skills/transcribe-council-extract/commission_draft.py <file.pdf>` gives one line per paragraph. It needs PyMuPDF 1.26 and
numpy, and it skips tables: convert the forms in the annexes separately and compare them with the PDF.

**Staatsblad and Staatscourant**

1. Get the XML: `https://zoek.officielebekendmakingen.nl/<id>.xml`, for example `stcrt-2026-25627`. Get the PDF for `sources/member-states/`.
2. `python3 -I .claude/skills/transcribe-council-extract/stb_extract.py <file.xml> > /tmp/out.md`
3. `python3 -I .claude/skills/transcribe-council-extract/stb_extract.py <file.xml> --check <out.md>` must report OK.

**Always**

1. Add the header of the other files: title, source, status, hosted file, coverage, link to the analysis.
2. Compare the words of the source with the words of the result; nothing may be missing or extra.
3. Run `linkcheck.py`. It must end with "0 broken".

## Faithfulness

- Copy the text word for word, with the document's **own** numbering. **Keep errors in the source.**
- Leave out only page headers, page numbers and footnotes; say so in the header.
- A correction of the directive goes into [`../adopted/DIR-2022-2555_corrigenda.md`](../adopted/DIR-2022-2555_corrigenda.md), not into the text.
- The Dutch files show the text **as published**. A later change is a file of its own (example: health, Stcrt. 2026, 35238).
