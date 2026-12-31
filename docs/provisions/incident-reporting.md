# Incident reporting (Articles 23 and 30)

**Tracked because:** three files want to change it: the digital omnibus, the NIS2 amendment and a Commission act on report forms.

## Where it stands

- **NIS2:** a warning within 24 hours, a notification within 72 hours, a final report within a month.
- **Commission:** a draft act with EU report forms; the feedback period closed on 22 December 2026 — [below](#templates).
- **Digital omnibus:** the Commission wants one EU entry point; the Council prefers national ones; Parliament has no position yet — [below](#digital-omnibus).
- **NIS2 amendment:** adds questions about ransomware — [below](#ransomware).
- **Netherlands:** one reporting desk, at the NCSC — [Netherlands](../netherlands.md#reporting).

## Current law

Under NIS1, operators had to report "without undue delay", with no fixed hours ([Article 14(3) NIS1](../../extracts/prior-law/DIR-2016-1148_nis1-key-articles.md#article-14-3)).

## Adopted text

> "without undue delay and in any event within 24 hours of becoming aware of the significant incident, an early warning"

Text: [Article 23(4)](../../extracts/adopted/DIR-2022-2555_risk-management-reporting-art20-25.md#article-23-4).

| Step | Time limit | Content |
|---|---|---|
| Early warning | 24 hours after becoming aware | Possible crime? Effect across borders? |
| Incident notification | 72 hours after becoming aware (trust services: 24 hours) | First assessment of severity and impact |
| Intermediate report | On request | Status |
| Final report | One month after the notification | Description, cause, measures, cross-border impact |
| Progress report | If the incident is still going on after that month | Status; the final report follows within a month after handling |

- **When is an incident significant?** If it causes or can cause severe disruption or financial loss, or considerable damage to others ([Article 23(3)](../../extracts/adopted/DIR-2022-2555_risk-management-reporting-art20-25.md#article-23-3)).
- **Customers** are told where appropriate ([Article 23(1)](../../extracts/adopted/DIR-2022-2555_risk-management-reporting-art20-25.md#article-23-1)), also about serious threats ([Article 23(2)](../../extracts/adopted/DIR-2022-2555_risk-management-reporting-art20-25.md#article-23-2)).
- **No extra liability** because of the report itself ([Article 23(1)](../../extracts/adopted/DIR-2022-2555_risk-management-reporting-art20-25.md#article-23-1)).
- **Voluntary reports** of near misses and threats are possible, also by others ([Article 30(1)](../../extracts/adopted/DIR-2022-2555_information-sharing-art29-30.md#article-30-1)).

### Thresholds for digital providers

An incident is significant, among other things, at a loss above EUR 500,000 or 5% of turnover (the lower of the two), theft of trade secrets, a death, or malicious access that can cause severe disruption ([2024/2690, Article 3(1)](../../extracts/implementation/IR-2024-2690_risk-measures-significant-incidents_final.md#article-3-1)). There are extra thresholds per service, for example a cloud service that is completely down for more than 30 minutes ([Article 7](../../extracts/implementation/IR-2024-2690_risk-measures-significant-incidents_final.md#article-7)). For other sectors, national thresholds apply.

<a id="templates"></a>

## Draft: EU report forms

The Commission published a [draft implementing regulation](../../extracts/implementation/IR-DRAFT-2026_incident-templates_draft.md) on 24 November 2026.

- Fixed [forms](../../extracts/implementation/IR-DRAFT-2026_incident-templates_draft.md#annex-i) and a [glossary](../../extracts/implementation/IR-DRAFT-2026_incident-templates_draft.md#annex-ii), the same in every Member State ([Article 1](../../extracts/implementation/IR-DRAFT-2026_incident-templates_draft.md#article-1)).
- Mandatory for the early warning, the notification and the final report; optional for the reports in between ([Article 2](../../extracts/implementation/IR-DRAFT-2026_incident-templates_draft.md#article-2)).
- An entity can withdraw an incident that turns out not to be significant ([Article 3](../../extracts/implementation/IR-DRAFT-2026_incident-templates_draft.md#article-3)).

Feedback closed on 22 December 2026 with 95 responses. Planned for the fourth quarter of 2026; **not adopted** on 31 December 2026.

<a id="digital-omnibus"></a>

## Proposed change: the digital omnibus

| | NIS2 | Commission, 19 November 2025 | Council, 21 October 2026 |
|---|---|---|---|
| Route | To the CSIRT or supervisor | [One EU entry point](../../extracts/proposals/COM-2025-837_omnibus-art6.md), run by ENISA | [National entry points](../../extracts/proposals/ST-14756-2026_omnibus-art6.md#article-23b-national-entry-point) |
| Role of ENISA | — | Runs the entry point | An [information point](../../extracts/proposals/ST-14756-2026_omnibus-art6.md#article-23a-information-point) that receives no reports |
| Report under the Cyber Resilience Act | Separate | Counts for NIS2 if complete | [Same](../../extracts/proposals/ST-14756-2026_omnibus-art6.md#article-23-significant-incidents) |
| Aligning rules on reports | — | — | [Commission report](../../extracts/proposals/ST-14756-2026_omnibus-art6.md#article-23c-harmonising-framework) after 6 months, then ENISA guidelines |

Who must report and the time limits do not change. The whole file is followed in the [digital omnibus tracker](https://github.com/frankdevlabs/digital-omnibus-2025-0360).

<a id="ransomware"></a>

## Proposed change: 2026/0012

- The forms must ask whether there was ransomware, how it came in and what was done ([point 8, new paragraph 12](../../extracts/proposals/COM-2026-13_nis2-amendments.md#article-1-point-8)).
- On request, an entity must say whether ransom was demanded and paid, how much and to whom ([new paragraph 13](../../extracts/proposals/COM-2026-13_nis2-amendments.md#article-1-point-8)).
- The rapporteur wants that information kept confidential and out of enforcement ([amendment 15](../../extracts/parliament/ITRE-PR-792221_draft-report.md#amendment-15)), and reports through the EU entry point of the omnibus ([amendment 13](../../extracts/parliament/ITRE-PR-792221_draft-report.md#amendment-13)).

## Status

In force. All three changes are pending.

## Open questions

- EU or national entry points? Parliament has not decided on the omnibus.
- When will the report forms be adopted? The planned quarter has passed.

## History

- **2026-12-22:** feedback on the draft forms closes.
- **2026-11-24:** Commission publishes the draft forms.
- **2026-10-21:** Council mandate on the digital omnibus.
- **2025-11-19:** Commission proposes the digital omnibus.
- **2024-10-17:** thresholds for digital providers adopted.
