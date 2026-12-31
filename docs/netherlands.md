# Netherlands: the Cyberbeveiligingswet

## Where it stands (31 December 2026)

- **Law:** the [Cyberbeveiligingswet](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md) (Cbw, Stb. 2026, 187) and the [Cyberbeveiligingsbesluit](../extracts/transposition-nl/STB-2026-189_cyberbeveiligingsbesluit.md) (Cbb, Stb. 2026, 189) apply since **15 August 2026**, 22 months after the EU deadline.
- **Sectors:** six ministerial rules are in force; higher education is still to be designated — [below](#sector-rules).
- **EU case:** the Commission decided on 8 July 2026 to go to court. No court action against the Netherlands was found; a formal closure of the case is **not confirmed** — [below](#infringement).
- **Next:** the first report to parliament is due by 15 February 2028, the training certificate of board members by 15 August 2028.

## How it came about

| Date | Step |
|---|---|
| 2 June 2025 | Bill 36764 sent to the House of Representatives (Tweede Kamer) |
| 15 April 2026 | Adopted by the House |
| 7 July 2026 | Adopted by the Senate (Eerste Kamer) |
| 10 July 2026 | Act (of 8 July) and decree published |
| 15 August 2026 | Entry into force ([Article 35 Cbb](../extracts/transposition-nl/STB-2026-189_cyberbeveiligingsbesluit.md#artikel-35)); the older act, the Wbni, is repealed ([Article 106 Cbw](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-106)) |

The Commission checks against the official [table](https://zoek.officielebekendmakingen.nl/stcrt-2026-26250.html) that shows where each article of the directive ended up.

## What the act adds to the directive

| Subject | Dutch rule | Page |
|---|---|---|
| Local government | Municipalities, provinces and water authorities are **essential** — [Article 8(1)](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-8-1) | [scope](provisions/scope-entities.md) |
| Higher education | Covered once designated; security duties start 36 months later — [Article 97](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-97) | [below](#higher-education) |
| Board | Certificate for every member; fine of at most EUR 25,000 | [board](provisions/governance-board.md#netherlands) |
| Suppliers | A minister can ban products for national security — [Article 21a](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-21a-1) | [supply chain](provisions/supply-chain.md#netherlands) |
| Financial sector | Banks and market infrastructure copy DORA reports to the incident team | [DORA](provisions/financial-sector-dora.md#netherlands) |

<a id="supervisors"></a>
## Who supervises

The act names ministers ([Article 15(1) Cbw](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-15-1)); inspectorates do the work.

| Sector | Minister | Inspectorate |
|---|---|---|
| Digital infrastructure, ICT services, space, post, most manufacturing, digital providers | Economic Affairs | RDI |
| Energy | Climate and Green Growth | RDI |
| Government, except water authorities | Interior | RDI |
| Transport, drinking water, waste water, waste, chemicals, water authorities | Infrastructure and Water Management | ILT |
| Food | Agriculture | NVWA |
| Health and medical devices | Health | IGJ |
| Banking, financial market infrastructure | Finance | No published designation found |
| Higher education, once designated | Education | Not yet known |

The Minister of Justice and Security coordinates. The supervisors work together under a [protocol](https://zoek.officielebekendmakingen.nl/stcrt-2026-46382.html), renewed on 24 December 2026 to add the nuclear regulator ANVS.

**Incident response teams.** The NCSC, also for [municipalities](https://www.ncsc.nl/nieuws/het-ncsc-blijft-csirt-voor-gemeenten), for the Minister of Justice and Security, unless another team is named ([Article 2 Cbb](../extracts/transposition-nl/STB-2026-189_cyberbeveiligingsbesluit.md#artikel-2)): Z-CERT for [health](../extracts/transposition-nl/STCRT-2026-35238_wijziging-regeling-zorg.md), CERT-WM for the [water authorities](../extracts/transposition-nl/STCRT-2026-24093_regeling-ienw.md). Requirements for these teams: [regulation](../extracts/transposition-nl/STCRT-2026-26021_regeling-csirts.md).

<a id="registration"></a>
## Registration

- **Who:** every essential and important entity, and domain name registrars ([Article 44(1) Cbw](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-44-1)). Through [Mijn NCSC](https://www.ncsc.nl/cyberbeveiligingswet-nis2/registreren).
- **What:** name, address, contact details, IP ranges, sector, countries, chamber of commerce number and domain names ([Article 44(1)](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-44-1), [Article 27 Cbb](../extracts/transposition-nl/STB-2026-189_cyberbeveiligingsbesluit.md#artikel-27)). Changes within two weeks ([Article 44(2)](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-44-2)).
- **How many:** the government expects about **8,100** organisations. On 14 August 2026 there were 2,942 registrations for 4,144 organisations ([Computable](https://www.computable.nl/2026/08/14/helft-bedrijven-mist-deadline-registratie-cyberbeveiligingswet-nis2/)). No later official figure found.

<a id="reporting"></a>
## Reporting an incident

One desk, at the NCSC ([Article 25 Cbb](../extracts/transposition-nl/STB-2026-189_cyberbeveiligingsbesluit.md#artikel-25)). The report reaches both the incident team and the supervisor.

1. early warning: within 24 hours ([Article 26(1) Cbw](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-26-1))
2. notification: within 72 hours ([Article 27(1)](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-27-1))
3. final report: within one month after the notification ([Article 29(1)](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-29-1))

Each ministry sets the thresholds for its sectors ([Article 23(1) Cbb](../extracts/transposition-nl/STB-2026-189_cyberbeveiligingsbesluit.md#artikel-23-1)). Reports by manufacturers under the Cyber Resilience Act are a separate duty, at the same desk ([letter of 22 December 2026](https://zoek.officielebekendmakingen.nl/kst-1287006.pdf)); that act has its [own tracker](https://github.com/frankdevlabs/cra-2024-2847).

<a id="sector-rules"></a>
## Rules per sector

| Regulation | Published | In short |
|---|---|---|
| [Infrastructure and water](../extracts/transposition-nl/STCRT-2026-24093_regeling-ienw.md), Stcrt. 2026, 24093 | 13 July 2026 | ISO 27001; for water authorities the government standard BIO2 |
| [Energy](../extracts/transposition-nl/STCRT-2026-22078_regeling-energie.md), Stcrt. 2026, 22078 | 15 July 2026 | Measures and thresholds for electricity, gas, oil, heat and hydrogen |
| [Economic Affairs](../extracts/transposition-nl/STCRT-2026-25627_regeling-ezk.md), Stcrt. 2026, 25627 | 21 July 2026 | Measures and thresholds for telecom, space, post, manufacturing and research |
| [Food](../extracts/transposition-nl/STCRT-2026-25478_regeling-lvvn.md), Stcrt. 2026, 25478 | 23 July 2026 | Measures and thresholds for food companies |
| [Government](../extracts/transposition-nl/STCRT-2026-27679_regeling-overheid.md), Stcrt. 2026, 27679 | 5 August 2026 | ISO 27001 and 27002, BIO2; thresholds such as a four-hour outage |
| [Health](../extracts/transposition-nl/STCRT-2026-28763_regeling-zorg.md), Stcrt. 2026, 28763 | 14 August 2026 | Builds on NEN 7510; [changed](../extracts/transposition-nl/STCRT-2026-35238_wijziging-regeling-zorg.md) on 5 October 2026 to name Z-CERT |

**Digital providers** under [Implementing Regulation 2024/2690](../extracts/implementation/IR-2024-2690_risk-measures-significant-incidents_final.md) follow that regulation instead of the detailed measures in the decree ([Article 4 Cbb](../extracts/transposition-nl/STB-2026-189_cyberbeveiligingsbesluit.md#artikel-4)).

**Exempted:** the special investigation services of four ministries, among them the FIOD — [decision](https://zoek.officielebekendmakingen.nl/stcrt-2026-29204.html), published 2 November 2026.

<a id="higher-education"></a>
**Higher education.** The government plans to designate publicly funded universities and colleges in spring 2027, with SURFcert BV as their incident team — [letter of 11 December 2026](https://zoek.officielebekendmakingen.nl/kst-1286056.pdf).

<a id="infringement"></a>
## The EU case

| Date | Step |
|---|---|
| 27 November 2024 | Letter of formal notice to 23 Member States, among them the Netherlands |
| 7 May 2025 | Reasoned opinion to 19 |
| 8 July 2026 | Decision to refer Ireland, Spain, France and the Netherlands to the Court — [press release](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_1499) |
| 1 and 2 October 2026 | Actions against [Spain](../extracts/implementation/CJEU-2026_non-transposition-actions.md#c-1080-26), [France](../extracts/implementation/CJEU-2026_non-transposition-actions.md#c-1089-26) and [Ireland](../extracts/implementation/CJEU-2026_non-transposition-actions.md#c-1076-26); none found against the Netherlands |

The Dutch case number is INFR(2024)0288. The Dutch act was published two days after the decision to refer.

## Evaluation

- By 15 February 2028: report on how the act works in practice ([Article 94(1) Cbw](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-94-1), 18 months).
- By 15 August 2028: report on its effects, then every three years ([Article 94(2)](../extracts/transposition-nl/STB-2026-187_cyberbeveiligingswet.md#artikel-94-2)).
- The criteria for significant incidents are reviewed at least every four years ([Article 23(3) Cbb](../extracts/transposition-nl/STB-2026-189_cyberbeveiligingsbesluit.md#artikel-23-3)).

## Open questions

- How many organisations should have registered but have not?
- How does the act apply to small healthcare providers? The minister explained the size rule in a [letter of 27 November 2026](https://zoek.officielebekendmakingen.nl/kst-1285696.pdf).
- What will the Dutch act need if [2026/0012](provisions/pending-amendment-2026-0012.md) is adopted?
