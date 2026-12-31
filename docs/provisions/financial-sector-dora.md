# Financial sector: how NIS2 and DORA fit together (Article 4)

**Tracked because:** banks and market infrastructure are NIS2 sectors, but the substance of their duties is in DORA.

## Where it stands

- **EU:** DORA is the special law. Its rules on ICT risk and incident reports apply **instead of** those of NIS2 — [recital 28](../../extracts/adopted/DIR-2022-2555_recitals.md#recital-28).
- **Netherlands:** the duties on security, reporting and the board in the Cyberbeveiligingswet do not apply where DORA does. Four groups must send their DORA reports to the national incident team as well — [below](#netherlands).
- **Digital omnibus:** would change the route of the reports under both laws — [incident reporting](incident-reporting.md#digital-omnibus).
- **DORA itself** is followed in the [DORA tracker](https://github.com/frankdevlabs/dora-2022-2554).

## Current law

NIS1 already gave way to sector rules with at least the same effect ([Article 1(7) NIS1](../../extracts/prior-law/DIR-2016-1148_nis1-key-articles.md#article-1-7)). There was no such general law for the financial sector before DORA.

## Adopted text

> "the relevant provisions of this Directive, including the provisions on supervision and enforcement laid down in Chapter VII, shall not apply to such entities"

Text: [Article 4(1)](../../extracts/adopted/DIR-2022-2555_general-provisions-art1-6.md#article-4-1).

- **In the NIS2 annex:** credit institutions, operators of trading venues and central counterparties ([Annex I, points 3 and 4](../../extracts/adopted/DIR-2022-2555_annexes.md#annex-i)). Insurers, pension funds, payment institutions and fund managers are **not** listed; they fall under DORA only.
- **Exempted from DORA by a Member State:** then NIS2 does not apply either ([Article 2(10)](../../extracts/adopted/DIR-2022-2555_general-provisions-art1-6.md#article-2-10)).
- **ICT providers of financial firms:** stay under NIS2 if they are of a listed type, such as cloud or managed services. If one is designated as critical under DORA, the NIS2 supervisor informs the DORA oversight forum ([Article 32(10)](../../extracts/adopted/DIR-2022-2555_supervision-enforcement-art31-37.md#article-32-10)).

<a id="netherlands"></a>

## Netherlands

| Subject | Rule | Text |
|---|---|---|
| Security measures | Do not apply where an EU sector law sets at least equal duties | [Article 22(1) Cbw](../../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-22-1) |
| Incident reporting | Same | [Article 31(1) Cbw](../../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-31-1) |
| Duties of the board | Do not apply where the security measures do not apply | [Article 24(13) Cbw](../../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-24-13) |
| **Extra copy of DORA reports** | Banks, trading venues, central securities depositories and central counterparties send them **also** to the incident response team (CSIRT) | [Article 30 Cbb](../../extracts/transposition-nl/STB-2026-189_cyberbeveiligingsbesluit.md#artikel-30) |
| Competent authority | Minister of Finance, for banking and financial market infrastructure | [Article 15(1) Cbw](../../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-15-1) |
| Cooperation | NIS2 and DORA supervisors exchange the information they need | [Article 57(1) Cbw](../../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-57-1) |

The NCSC repeated the extra reporting duty on [29 December 2026](https://www.ncsc.nl/nieuws/in-het-nieuws-verstoring-digitale-diensten-nederlandse-banken), during disruptions at several Dutch banks: banks that also fall under the Cyberbeveiligingswet must report serious ICT incidents to DNB **and** to the NCSC.

**Registration.** The act switches off three duties for these firms; registration ([Article 44](../../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-44-1)) is not among them. We found no text of the Ministry of Finance, DNB or the AFM that says how banks should deal with this.

**Group companies.** A subsidiary that provides ICT services to group companies can be a managed service provider in its own right. Then the Cyberbeveiligingswet applies to that subsidiary in full, unless DORA covers it too.

## Status

In force. DORA applies since 17 January 2025, the Dutch act since 15 August 2026.

## Open questions

- Must a bank register under the Cyberbeveiligingswet? See above; not confirmed.
- Who supervises the few NIS2 duties that remain for banks? The act names the minister. No published designation of supervisors was found.

## History

- **2026-12-29:** the NCSC points banks to the double report — [news](https://www.ncsc.nl/nieuws/in-het-nieuws-verstoring-digitale-diensten-nederlandse-banken).
- **2026-08-15:** the Dutch act and decree enter into force, with the extra copy of DORA reports.
- **2025-01-17:** DORA applies.
- **2023-09-18:** Commission guidelines on Article 4 published in the Official Journal.
