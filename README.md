# Delimitation 2026: Who Gets How Many Seats, and How Many People per MP?

An Excel project (Power Query, Power Pivot / DAX, Filled Map) analysing how the
2026 delimitation bills change Lok Sabha seat allocation across 35 States/UTs.

![Dashboard](E:\My Shit\delimitation-2026-analysis\image)

## Questions
1. Does the new bill hurt the South?
2. Does it make every vote equal?
3. Is the "uniform 50%" increase really uniform?

## Scenarios compared
| Scenario | Total seats |
|---|---|
| Today (1971 basis) | 543 |
| April 2026 proposal (population-based, +50%) | 813 |
| November 2026 bill (uniform +50%, round-up) | 823 |

## Key findings
- The new bill keeps every region's seat share unchanged (South: 24.3% before and after).
- But it freezes today's inequality: one MP covers ~16.1 lakh people in the North
  vs ~11.7 lakh in the Northeast (1.37x gap; today 1.34x).
- Over-representation is mostly a small-unit effect; the least represented are large states
  (Rajasthan, Bihar, Haryana, UP, MP).
- Under the round-up method, nine single-seat units go from 1 to 2 seats (+100%).

## Method
- Power Query: clean tables, merge Region mapping.
- Power Pivot / DAX: population share, seat share, People per MP, Representation Index
  (seat share / population share).
- Excel Filled Map for state-wise Representation Index.

## Limitations
- All figures use the 2011 Census, as the bill does; current populations differ.
- Andhra Pradesh includes Telangana; J&K includes Ladakh (no separate data in source).
- Regions are my own grouping.
- "Uniform 50%" assumes PRS's round-up method; the Bill's rounding rule was not verified.
- Bill status as of 2 Dec 2026: passed Lok Sabha; Rajya Sabha and state ratification pending.

## Sources
- PRS Legislative Research, *Issues for Consideration: Delimitation Bills of 2026* (16 Apr 2026)
- PRS Bill Track: The Delimitation (Second) Bill, 2026
- News reports: SCC Online, The News Minute, CJP, ANI

Data in `/data` is from PRS; used here for educational analysis.
