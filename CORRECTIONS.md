# InsightNodes corrections log

Every correction to data published on insightnodes.com, newest first. Entries are never edited or removed; a later fix gets its own entry.

| Date | What was wrong | What it is now | Source |
|---|---|---|---|
| 2026-12-02 | PJSC Fortum (Russia) was shown as headquartered in Chelyabinsk. | Moscow: the company, now PJSC Forward Energo under Russian state temporary management, lists its office at Presnenskaya Naberezhnaya 10, Moscow. | [link](https://frwd.energy/contact) |
| 2026-12-02 | Yamal LNG was shown as headquartered in Sabetta. | Moscow: Sabetta is the site of the LNG plant; the company's executive office is in Moscow and its registered address is in Yar-Sale. | [link](https://yamallng.ru/en/contacts/) |
| 2026-12-01 | Bull, base and bear scenario triggers on 57 analyst profiles still pointed at quarters that had already been reported. | Each trigger now points at the next reporting period or is marked as met or missed with the reported figure; refreshes must now update triggers every quarter. |  |
| 2026-12-01 | What Changed and company change logs listed about 2,850 entities and 1,706 links as removed on 1 December 2026. | Nothing was removed: the daily snapshot compared against stored rows for registry entries that are loaded separately. The snapshot was fixed and the false removal rows are deleted at the next daily run. |  |

## Corrections from the data audit

A correction is made when an audit finds that a figure, name or link is not supported by the filing it cites. The figure is then re-cited to the filing passage that contains it, changed to the figure the filing prints, or removed. Ended links keep their history with the end date the filing states.

| Date | Batch | What changed | Re-cited | Corrected | Removed | Sign fixes | Links ended / retracted |
|---|---|---|---|---|---|---|---|
| 2026-12-28 | C13 | Headline figures for 12 companies re-cited to their SEC filings; one sign error fixed (Silicon Labs FY2025 net loss had been stored as a positive number). | 51 | 1 | 0 | 1 | 0 / 0 |
| 2026-12-28 | C12 | Headline figures for NVIDIA, Microsoft and AMD re-cited to their SEC filings. | 23 | 3 | 0 | 0 | 0 / 0 |
| 2026-12-28 | C11 | Headline figures for Monolithic Power Systems, Ciena and Veeco re-cited to their SEC filings. | 71 | 63 | 0 | 0 | 0 / 0 |
| 2026-12-28 | C10 | Analyst-profile figures for 21 companies re-cited to filing extracts; figures with no supporting extract removed. | 177 | 26 | 236 | 0 | 0 / 0 |
| 2026-12-28 | C9 | Analyst-profile figures for 40 companies re-cited to filing extracts; figures with no supporting extract removed. | 409 | 17 | 757 | 0 | 0 / 0 |
| 2026-12-28 | C8 | Analyst-profile figures for 40 companies re-cited to filing extracts; figures with no supporting extract removed. | 455 | 0 | 861 | 0 | 0 / 0 |
| 2026-12-28 | C7 | Analyst-profile figures for Carrier Global re-cited to filing extracts. | 14 | 0 | 0 | 0 | 0 / 0 |
| 2026-12-28 | C6 | Secondary analyst-profile figures and names for 41 companies removed because the cited source passage did not contain them. | 0 | 0 | 359 | 0 | 0 / 0 |
| 2026-12-28 | C5 | Secondary analyst-profile figures and names for 40 companies removed because the cited source passage did not contain them. | 0 | 0 | 527 | 0 | 0 / 0 |
| 2026-12-28 | C4 | Secondary analyst-profile figures and names for 40 companies removed because the cited source passage did not contain them. | 0 | 0 | 943 | 0 | 0 / 0 |
| 2026-12-28 | C3 | Analyst-profile figures for 13 companies re-cited to verbatim filing extracts. | 72 | 4 | 0 | 0 | 0 / 0 |
| 2026-12-28 | C2 | Analyst-profile figures and names for 45 companies re-cited to verbatim filing extracts; figures with no usable extract removed. | 105 | 7 | 4 | 0 | 0 / 0 |
| 2026-12-28 | C1 | Analyst-profile figures and names for Arm Holdings, Silicon Motion and SK hynix re-cited to verbatim filing extracts. No value needed changing. | 13 | 0 | 0 | 0 | 0 / 0 |
| 2026-12-28 | Ended links | Two ownership links that had ended were still shown as current. Each now carries the end date stated in the filing. | 0 | 0 | 0 | 0 | 2 / 0 |
| 2026-12-27 | Retracted link | A supplier link pointed at the wrong company: Lantheus was shown supplying Cardinal Energy (an oil producer) instead of Cardinal Health. | 0 | 0 | 0 | 0 | 0 / 1 |
| 2026-12-27 | Ended link | Hino Motors was still shown as part of Toyota after it left the Toyota group. | 0 | 0 | 0 | 0 | 1 / 0 |

### Corrected values (old → new)

| Date | Entity | Field | Was | Now | Filing |
|---|---|---|---|---|---|
| 2026-12-28 | silicon-labs | Key financials: Net loss, FY2025 (sign) | 64,907,000 | -64,907,000 | [filing](https://www.sec.gov/Archives/edgar/data/1038074/000103807426000005/R5.htm) |
| 2026-12-28 | nvidia | Segment revenue: Data Center, Q3 FY2026 | 51,200,000,000 | 51,215,000,000 | [filing](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm) |
| 2026-12-28 | nvidia | Key financials: Operating income (GAAP), Q3 FY2027 | 77,500,000,000 | 77,520,000,000 | [filing](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/R2.htm) |
| 2026-12-28 | nvidia | Key financials: Net income (GAAP), Q3 FY2027 | 65,300,000,000 | 65,287,000,000 | [filing](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/R2.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Enterprise Data, Q2 2025 | 144,000,000 | 143,964,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Storage and Computing, Q2 2025 | 195,300,000 | 195,320,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Automotive, Q2 2025 | 145,100,000 | 145,132,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Communications, Q2 2025 | 73,800,000 | 73,783,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Consumer, Q2 2025 | 59,700,000 | 59,663,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Industrial, Q2 2025 | 46,700,000 | 46,712,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Enterprise Data, Q2 2026 | 380,600,000 | 380,561,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Storage and Computing, Q2 2026 | 199,800,000 | 199,830,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Automotive, Q2 2026 | 157,100,000 | 157,068,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Communications, Q2 2026 | 131,500,000 | 131,571,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Consumer, Q2 2026 | 56,800,000 | 56,805,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Industrial, Q2 2026 | 54,800,000 | 54,807,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026053275/mpwr-20260630.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Storage and Computing, Q3 2026 | 192,200,000 | 192,164,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026069440/mpwr-20260930.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Automotive, Q3 2026 | 180,700,000 | 180,702,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026069440/mpwr-20260930.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Communications, Q3 2026 | 187,400,000 | 187,440,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026069440/mpwr-20260930.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Consumer, Q3 2026 | 64,000,000 | 63,976,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026069440/mpwr-20260930.htm) |
| 2026-12-28 | monolithic-power-systems | Segment revenue: Industrial, Q3 2026 | 71,400,000 | 71,380,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026069440/mpwr-20260930.htm) |
| 2026-12-28 | monolithic-power-systems | Key financials: Operating income, FY2025 | 728,600,000 | 728,636,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000143774926006113/R4.htm) |
| 2026-12-28 | monolithic-power-systems | Key financials: Net income, FY2025 | 615,900,000 | 621,483,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000143774926006113/R4.htm) |
| 2026-12-28 | monolithic-power-systems | Key financials: Operating income, Q3 2026 | 357,700,000 | 357,687,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026069440/R4.htm) |
| 2026-12-28 | monolithic-power-systems | Key financials: Net income, Q3 2026 | 271,100,000 | 271,067,000 | [filing](https://www.sec.gov/Archives/edgar/data/1280452/000162828026069440/R4.htm) |
| 2026-12-28 | ciena | Segment revenue: Networking Platforms, FY2026 | 5,244,700,000 | 5,244,696,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026078523/R113.htm) |
| 2026-12-28 | ciena | Segment revenue: Platform Software and Services, FY2026 | 383,600,000 | 383,628,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026078523/R113.htm) |
| 2026-12-28 | ciena | Segment revenue: Blue Planet Automation Software and Services, FY2026 | 91,800,000 | 91,787,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026078523/R113.htm) |
| 2026-12-28 | ciena | Segment revenue: Global Services, FY2026 | 746,400,000 | 746,380,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026078523/R113.htm) |
| 2026-12-28 | ciena | Segment revenue: Networking Platforms, Q2 FY2025 | 866,300,000 | 866,315,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026040767/R66.htm) |
| 2026-12-28 | ciena | Segment revenue: Platform Software and Services, Q2 FY2025 | 85,400,000 | 85,441,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026040767/R66.htm) |
| 2026-12-28 | ciena | Segment revenue: Blue Planet Automation Software and Services, Q2 FY2025 | 28,000,000 | 27,951,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026040767/R66.htm) |
| 2026-12-28 | ciena | Segment revenue: Global Services, Q2 FY2025 | 146,200,000 | 146,171,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026040767/R66.htm) |
| 2026-12-28 | ciena | Segment revenue: Networking Platforms, Q3 FY2025 | 941,400,000 | 941,354,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026060361/R73.htm) |
| 2026-12-28 | ciena | Segment revenue: Platform Software and Services, Q3 FY2025 | 90,000,000 | 89,961,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026060361/R73.htm) |
| 2026-12-28 | ciena | Segment revenue: Blue Planet Automation Software and Services, Q3 FY2025 | 27,800,000 | 27,805,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026060361/R73.htm) |
| 2026-12-28 | ciena | Segment revenue: Global Services, Q3 FY2025 | 160,200,000 | 160,265,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026060361/R73.htm) |
| 2026-12-28 | ciena | Segment revenue: Networking Platforms, Q2 FY2026 | 1,274,000,000 | 1,274,078,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026040767/R66.htm) |
| 2026-12-28 | ciena | Segment revenue: Platform Software and Services, Q2 FY2026 | 93,900,000 | 93,878,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026040767/R66.htm) |
| 2026-12-28 | ciena | Segment revenue: Blue Planet Automation Software and Services, Q2 FY2026 | 23,400,000 | 23,361,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026040767/R66.htm) |
| 2026-12-28 | ciena | Segment revenue: Global Services, Q2 FY2026 | 179,400,000 | 179,422,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026040767/R66.htm) |
| 2026-12-28 | ciena | Segment revenue: Networking Platforms, Q3 FY2026 | 1,355,700,000 | 1,355,675,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026060361/R73.htm) |
| 2026-12-28 | ciena | Segment revenue: Platform Software and Services, Q3 FY2026 | 98,600,000 | 98,657,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026060361/R73.htm) |
| 2026-12-28 | ciena | Segment revenue: Blue Planet Automation Software and Services, Q3 FY2026 | 23,200,000 | 23,205,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026060361/R73.htm) |
| 2026-12-28 | ciena | Segment revenue: Global Services, Q3 FY2026 | 193,600,000 | 193,592,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026060361/R73.htm) |
| 2026-12-28 | ciena | Key financials: Revenue, FY2025 | 4,769,500,000 | 4,769,507,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026078523/R5.htm) |
| 2026-12-28 | ciena | Key financials: Operating income (GAAP), FY2025 | 197,500,000 | 197,531,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026078523/R5.htm) |
| 2026-12-28 | ciena | Key financials: Net income (GAAP), FY2025 | 123,300,000 | 123,338,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026078523/R5.htm) |
| 2026-12-28 | ciena | Key financials: Revenue, FY2026 | 6,466,500,000 | 6,466,491,000 | [filing](https://www.sec.gov/Archives/edgar/data/936395/000162828026078523/R5.htm) |
| 2026-12-28 | veeco | Segment revenue: Semiconductor, Q3 2025 | 118,300,000 | 118,322,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926122721/veco-20260930x10q.htm) |
| 2026-12-28 | veeco | Segment revenue: Semiconductor, Q2 2026 | 130,700,000 | 130,678,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926091158/veco-20260630x10q.htm) |
| 2026-12-28 | veeco | Segment revenue: Semiconductor, Q3 2026 | 135,300,000 | 135,254,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926122721/veco-20260930x10q.htm) |
| 2026-12-28 | veeco | Segment revenue: Compound Semi, Q3 2025 | 10,900,000 | 10,912,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926122721/veco-20260930x10q.htm) |
| 2026-12-28 | veeco | Segment revenue: Compound Semi, Q2 2026 | 20,500,000 | 20,527,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926091158/veco-20260630x10q.htm) |
| 2026-12-28 | veeco | Segment revenue: Compound Semi, Q3 2026 | 40,200,000 | 40,202,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926122721/veco-20260930x10q.htm) |
| 2026-12-28 | veeco | Segment revenue: Data Storage, Q3 2025 | 10,000,000 | 9,971,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926122721/veco-20260930x10q.htm) |
| 2026-12-28 | veeco | Segment revenue: Data Storage, Q2 2026 | 22,200,000 | 22,201,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926091158/veco-20260630x10q.htm) |
| 2026-12-28 | veeco | Segment revenue: Data Storage, Q3 2026 | 20,000,000 | 20,006,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926122721/veco-20260930x10q.htm) |
| 2026-12-28 | veeco | Segment revenue: Scientific & Other, Q3 2025 | 26,700,000 | 26,676,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926122721/veco-20260930x10q.htm) |
| 2026-12-28 | veeco | Segment revenue: Scientific & Other, Q2 2026 | 20,100,000 | 20,075,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926091158/veco-20260630x10q.htm) |
| 2026-12-28 | veeco | Segment revenue: Scientific & Other, Q3 2026 | 13,900,000 | 13,922,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926122721/veco-20260930x10q.htm) |
| 2026-12-28 | veeco | Key financials: Revenue, FY2025 | 664,300,000 | 664,294,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926019711/R4.htm) |
| 2026-12-28 | veeco | Key financials: Operating income (GAAP), FY2025 | 35,700,000 | 35,707,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926019711/R4.htm) |
| 2026-12-28 | veeco | Key financials: Net income (GAAP), FY2025 | 35,400,000 | 35,390,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926019711/R4.htm) |
| 2026-12-28 | veeco | Key financials: Revenue, Q3 2026 | 209,400,000 | 209,384,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926122721/R4.htm) |
| 2026-12-28 | veeco | Key financials: Operating income (GAAP), Q3 2026 | 14,100,000 | 14,099,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926122721/R4.htm) |
| 2026-12-28 | veeco | Key financials: Net income (GAAP), Q3 2026 | 13,600,000 | 13,635,000 | [filing](https://www.sec.gov/Archives/edgar/data/103145/000110465926122721/R4.htm) |
| 2026-12-28 | vishay | Key financials: Operating income, FY2025 | 56,900,000 | 56,868,000 | [filing](https://www.sec.gov/Archives/edgar/data/103730/000010373026000019/R4.htm) |
| 2026-12-28 | american-tower | Segment revenue: U.S. & Canada, Q3 2025 | 1,319,000,000 | 1,318,800,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment operating income: U.S. & Canada, Q3 2025 | 1,060,000,000 | 1,060,200,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment revenue: Africa & APAC, Q3 2025 | 371,000,000 | 370,800,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment operating income: Africa & APAC, Q3 2025 | 238,000,000 | 238,200,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment revenue: Europe, Q3 2025 | 244,000,000 | 243,600,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment operating income: Europe, Q3 2025 | 138,000,000 | 137,500,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment revenue: Latin America, Q3 2025 | 417,000,000 | 416,500,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment operating income: Latin America, Q3 2025 | 256,000,000 | 255,500,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment revenue: Data Centers, Q3 2025 | 267,000,000 | 266,600,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment operating income: Services, Q3 2025 | 41,000,000 | 41,100,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment revenue: U.S. & Canada, Q3 2026 | 1,275,000,000 | 1,275,200,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment operating income: U.S. & Canada, Q3 2026 | 1,010,000,000 | 1,009,800,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment revenue: Africa & APAC, Q3 2026 | 428,000,000 | 427,900,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment operating income: Africa & APAC, Q3 2026 | 256,000,000 | 255,800,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment revenue: Europe, Q3 2026 | 258,000,000 | 257,900,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment operating income: Europe, Q3 2026 | 147,000,000 | 146,500,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment operating income: Latin America, Q3 2026 | 302,000,000 | 302,100,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment operating income: Data Centers, Q3 2026 | 165,000,000 | 165,100,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Segment revenue: Services, Q3 2026 | 51,000,000 | 51,400,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R4.htm) |
| 2026-12-28 | american-tower | Segment operating income: Services, Q3 2026 | 13,000,000 | 13,200,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R81.htm) |
| 2026-12-28 | american-tower | Key financials: Revenue, FY2025 | 10,645,000,000 | 10,644,600,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000035/R5.htm) |
| 2026-12-28 | american-tower | Key financials: Net income, FY2025 | 2,629,000,000 | 2,628,500,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000035/R5.htm) |
| 2026-12-28 | american-tower | Key financials: Revenue, Q3 2026 | 2,785,000,000 | 2,785,400,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R4.htm) |
| 2026-12-28 | american-tower | Key financials: Net income, Q3 2026 | 781,000,000 | 780,800,000 | [filing](https://www.sec.gov/Archives/edgar/data/1053507/000105350726000157/R4.htm) |
| 2026-12-28 | terawulf | Key financials: Adjusted EBITDA, FY2025 | -23,100,000 | -23,109,000 | [filing](https://www.sec.gov/Archives/edgar/data/1083301/000108330126000031/wulf-20251231.htm) |
| 2026-12-28 | materion | Segment revenue: Performance Materials, Q3 2025 | 170,800,000 | 170,787,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | materion | Segment operating income: Performance Materials, Q3 2025 | 26,800,000 | 26,632,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | materion | Segment revenue: Performance Materials, Q3 2026 | 199,000,000 | 198,978,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | materion | Segment operating income: Performance Materials, Q3 2026 | 30,400,000 | 30,234,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | materion | Segment revenue: Electronic Materials, Q3 2025 | 246,800,000 | 246,837,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | materion | Segment operating income: Electronic Materials, Q3 2025 | 16,300,000 | 16,482,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | materion | Segment revenue: Electronic Materials, Q3 2026 | 336,600,000 | 336,608,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | materion | Segment operating income: Electronic Materials, Q3 2026 | 28,400,000 | 28,423,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | materion | Segment revenue: Precision Optics, Q3 2025 | 27,200,000 | 27,184,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | materion | Segment operating income: Precision Optics, Q3 2025 | 700,000 | 954,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | materion | Segment revenue: Precision Optics, Q3 2026 | 31,700,000 | 31,704,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | materion | Segment operating income: Precision Optics, Q3 2026 | 3,000,000 | 3,235,000 | [filing](https://www.sec.gov/Archives/edgar/data/1104657/000110465726000053/R41.htm) |
| 2026-12-28 | rambus | Revenue line: Royalties, FY2025 | 279,400,000 | 279,378,000 | [filing](https://www.sec.gov/Archives/edgar/data/917273/000119312526057101/rmbs-20251231.htm) |
| 2026-12-28 | rambus | Revenue line: Contract and other revenue, FY2025 | 80,500,000 | 80,498,000 | [filing](https://www.sec.gov/Archives/edgar/data/917273/000119312526057101/rmbs-20251231.htm) |
| 2026-12-28 | semtech | Key financials: Net income (loss) (GAAP), FY2026 | -40,400,000 | -40,376,000 | [filing](https://www.sec.gov/Archives/edgar/data/88941/000008894126000005/smtc-20260125.htm) |
| 2026-12-28 | synopsys | Key financials: Net income attributed to Synopsys (GAAP), FY2025 | 1,332,200,000 | 1,332,220,000 | [filing](https://www.sec.gov/Archives/edgar/data/883241/000088324126000027/snps-20261031.htm) |
| 2026-12-28 | synopsys | Key financials: Cash & short-term investments, Q4 FY2026 (as of Oct 31, 2026) | 3,599,200,000 | 3,599,212,000 | [filing](https://www.sec.gov/Archives/edgar/data/883241/000088324126000027/snps-20261031.htm) |
| 2026-12-28 | eplus | Key financials: Net sales, FY2026 | 2,442,500,000 | 2,442,549,000 | [filing](https://www.sec.gov/Archives/edgar/data/1022408/000114036126023171/R4.htm) |
| 2026-12-28 | eplus | Key financials: Net sales, Q2 FY2027 | 667,900,000 | 667,924,000 | [filing](https://www.sec.gov/Archives/edgar/data/1022408/000114036126042128/R4.htm) |
| 2026-12-28 | x-energy | Key financials: Revenue (total revenues and grant income), Q3 2026 | 66,300,000 | 66,340,000 | [filing](https://www.sec.gov/Archives/edgar/data/2088896/000119312526456659/R4.htm) |
| 2026-12-28 | x-energy | Key financials: Revenue (total revenues and grant income), 9M 2026 | 164,400,000 | 164,364,000 | [filing](https://www.sec.gov/Archives/edgar/data/2088896/000119312526456659/R4.htm) |
| 2026-12-28 | advance-auto-parts | Segment revenue: Automotive aftermarket parts (single reportable segment), FY2025 | 8,600,000,000 | 8,601,000,000 | [filing](https://www.sec.gov/Archives/edgar/data/1158449/000119312526051305/aap-20260103.htm) |
| 2026-12-28 | kaiser-aluminum | Segment revenue: Semi-fabricated aluminum products (single reportable segment), FY2025 | 3,370,000,000 | 3,373,000,000 | [filing](https://www.sec.gov/Archives/edgar/data/811596/000119312526059575/kalu-20251231.htm) |
| 2026-12-28 | omnicell | Key financials: GAAP gross margin, FY2025 | 0.425 | 0.42 | [filing](https://www.sec.gov/Archives/edgar/data/926326/000092632626000006/omcl-20251231.htm) |
| 2026-12-28 | virtus-investment-partners-inc | Key financials: Total debt, 2026-09-30 | 411,000,000 | Revolver borrowings outstanding 15000000; Term Loan outstanding 396000000 | [filing](https://www.sec.gov/Archives/edgar/data/883237/000088323726000065/vrts-20260930.htm) |
| 2026-12-28 | sk-hynix | Segment revenue: Semiconductor (memory), FY2025 | 97,146,700,000,000 | 97,146,675,000,000 | [filing](https://www.sec.gov/Archives/edgar/data/2120882/000119312526280172/d32785df1.htm) |
| 2026-12-28 | sk-hynix | Revenue by region: China, FY2025 | 19,137,899,900,000 | 19,136,000,000,000 | [filing](https://www.sec.gov/Archives/edgar/data/2120882/000119312526280172/d32785df1.htm) |
| 2026-12-28 | lowes | Key financials: Total debt (calculated), Q3 FY2026 | 37,548,000,000 | Current maturities of long-term debt 3070000000; Long-term debt, excluding current maturities 34478000000 | [filing](https://www.sec.gov/Archives/edgar/data/60667/000006066726000130/low-20261030.htm) |
