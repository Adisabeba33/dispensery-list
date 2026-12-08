# Research report — NYC + Westchester dispensaries

Snapshot time: **2026-12-08T00:04:20.274Z**

## Result

Published current-license records: **467**.
- OPEN: **348**
- APPROVED_NOT_OPEN: **100**
- UNKNOWN: **19**
- VERIFIED_OFFICIAL: **467 / 467 (100%)**

### By county

| County | Total | Open | Approved not open | Unknown |
|---|---:|---:|---:|---:|
| New York | 125 | 102 | 20 | 3 |
| Kings | 116 | 89 | 23 | 4 |
| Queens | 117 | 86 | 26 | 5 |
| Bronx | 36 | 24 | 11 | 1 |
| Richmond | 24 | 20 | 2 | 2 |
| Westchester | 49 | 27 | 18 | 4 |

## Source integrity findings

The official OCM public-open page text advertises 717 adult-use dispensaries statewide, while the HTML table snapshot parsed into **772 data rows**. This mismatch is preserved as a source inconsistency; no synthetic 717th row was created.

The raw Current OCM Licenses snapshot contains **3074** rows. The first-pass six-county retail-ish filter produced **480** OCM-format licensed rows: **458 Active** and **8 Inactive/expired** before geography sanity filtering.

Two rows are tagged `county=New York` / `region=Manhattan` in the official registry but have clearly upstate addresses and ZIPs; they are excluded from the NYC/Westchester deliverable and kept in the raw evidence:
- `OCM-MICR-24-000199` — Copperhead Grow, LLC — 10242 State Route 12, Remsen NY 13438.
- `OCM-RETL-26-000482` — Forage Dispensaries, LLC — 734 NY-32A, Palenville NY 12414.

Expired/inactive OCM-format retail licenses excluded from the current directory: **20**.
- `OCM-RETL-24-000121` — Altitude NY LLC — expired 2026-07-10.
- `OCM-MICR-24-000043` — BKL Flowers LLC — expired 2026-04-08.
- `OCM-CAURD-24-000214` — The Alchemy — expired 2026-11-01.
- `OCM-RETL-24-000195` — Buds R Us LLC — expired 2026-10-09.
- `OCM-RETL-24-000167` — Cannabis Creations INC — expired 2026-08-22.
- `OCM-CAURD-24-000208` — Budr Cannabis — expired 2026-09-27.
- `OCM-CAURD-24-000213` — Common Courtesy Dispensary Inc — expired 2026-11-01.
- `OCM-CAURD-24-000158` — DISCO HERBATORY LLC — expired 2026-06-28.
- `OCM-CAURD-24-000210` — Exotic Herbals LLC — expired 2026-10-18.
- `OCM-CAURD-24-000049` — Culture House — expired 2026-01-12.
- `OCM-RETL-24-000006` — HUDSON ECONOMICS LLC — expired 2026-02-28.
- `OCM-CAURD-24-000206` — Gotham Williamsburg — expired 2026-09-20.
- `OCM-CAURD-24-000186` — LAR MEMORABILIA LLC — expired 2026-08-09.
- `OCM-RETL-24-000067` — MamitaJoy LLC — expired 2026-04-18.
- `OCM-CAURD-24-000193` — Northern Lights Dispensary LLC — expired 2026-08-23.
- `OCM-CAURD-24-000211` — Kaya Bliss Dispensary — expired 2026-10-18.
- `OCM-CAURD-23-000015` — Statis Cannabis Co — expired 2025-06-27.
- `OCM-CAURD-24-000207` — R & R Remedies — expired 2026-09-27.
- `OCM-RETL-24-000185` — Satura Development Group LLC — expired 2026-09-19.
- `MM0802D` — Sunnyside — expired date unavailable.

## Registered Organizations

OCM publishes these with legacy IDs such as `MM0906D` rather than the `OCM-XXX-YY-NNNNNN` pattern, which the licence contract used to refuse — so they were absent from the register entirely. The schema now accepts both forms and they are included: **8** of **9** in-scope registry rows were published, the remainder failing the same active/geography filters as any other row. A medical Registered Organization is recorded as serving patients; whether it also dispenses adult-use is a separate permission the registry does not state here, so that field is left null rather than assumed.

## Operational unknowns

These licenses are `Active` and the registry operating-address status is `Active`, but no confident match was found on the current OCM public-open list. They remain `UNKNOWN` rather than being guessed open:
- `OCM-CAURD-25-000276` — Weed Land Inc. — 1260 Castle Hill Ave, Bronx 10462
- `OCM-CAURD-25-000315` — DIAMOND DISPENSARY LLC — 455 Graham Ave, Brooklyn 11222
- `OCM-CAURD-25-000262` — DTV Enterprises — 314 Livingston St, Brooklyn 11217
- `OCM-RETL-25-000297` — Greenerie LLC — 301 Clifton Pl, Brooklyn 11216
- `OCM-CAURD-25-000250` — Sunset Cannabis Club — 512 55th St, Brooklyn 11220
- `OCM-RETL-25-000338` — Fire Escape — 103 Avenue A, New York 10009
- `OCM-RETL-24-000262` — Free Thinkers LLC — 2 Coenties Slip, New York 10004
- `OCM-RETL-26-000514` — NY Retail 4 Inc. — 435 5th Ave, New York 10016
- `OCM-RETL-25-000369` — M & M Neighborhood Convenience Inc. — 246-01 Jamaica Ave, Bellerose 11426
- `OCM-CAURD-25-000231` — Token Retail Inc — 9229 Queens Blvd, Rego Park 11374
- `OCM-CAURD-26-000326` — Gaia Operations LLC — 10412 Lefferts Blvd, South Richmond Hill 11419
- `OCM-RETL-24-000125` — Wee4justice 3 — 48 35 41 street, sunnyside 11104
- `OCM-RETL-24-000046` — KiKi Buddz Corp. — 50-12 72nd Street, Woodside 11377
- `OCM-CAURD-25-000273` — A Cannaful Life LLC — 1547 Arthur Kill Road, Staten Island 10312
- `OCM-RETL-25-000443` — Quality Control Dispensary Staten Island — 1172 Victory Blvd # 4, Staten Island 10301
- `OCM-RETL-25-000275` — Soulful Matter LLC — 365B North Ave, New Rochelle 10801
- `OCM-RETL-24-000013` — Lucky Leaf — 50 N Highland Ave, Ossining 10562
- `OCM-CAURD-26-000342` — Peek Buds — 1719 Main St, Peekskill 10566
- `OCM-RETL-24-000152` — RSSQ Holding LLC — 1200 Mamaroneck Ave, White Plains 10605

## OCM public-open-list address discrepancies

Five current public-open entries were matched only after manual review because the OCM public-open table carries a ZIP different from the registry for the same storefront address/identity. Each affected record carries a warning; the registry address remains canonical.

## Municipal opt-out audit

`data/municipalities.json` was rebuilt from OCM's current official opt-out workbook, not the older secondary 22-municipality list. The workbook currently contains **34 Westchester opt-out rows**, of which **27** include Retail Dispensary opt-out and **34** include On-Site Consumption opt-out. The file also includes the five NYC borough geographic records and all 45 Westchester local-government units; the three coextensive town/villages (Harrison, Mount Kisco, Scarsdale) are represented as separate town/village schema records because OCM's workbook lists both municipality types.

## What we still do not know

- `geo` is still null; no rooftop coordinates were invented.
- Phone numbers are still null unless a later website-enrichment pass verifies them.
- Menu provider/order URL is still null pending website-by-website menu-platform enrichment.
- Pickup/curbside/ADA/payment/parking fields remain null unless explicitly sourced.
- The 16 operational UNKNOWN records above need a future OCM public-list appearance or other regulator-level reconciliation before they can be called OPEN.
- Registered Organizations are now included, but the OCM public-open list covers adult-use retail, so most of them will sit at `UNKNOWN` until another regulator source confirms they are trading.
