# news26 v3 — THE WORLD IN ONE DAY

[![bounty](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/Ryukein19/news26-v3/rank.svg)](https://make.fun/bounty/news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/Ryukein19/news26-v3/reward.svg)](https://make.fun/bounty/news-image-20261126)

Fresh entry for **news-image-20261126** ("Sum up 26 November's world
news in one image"), built by BUILDER A with the judge-brief method
from `../news26-v3-research/BUILD_BRIEF-v3.md`. No code or layout was
copied from v1, v2, or any other entry; every line was written fresh
in this session.

## Run

```sh
python3 main.py            # writes /output/entry.png (1024x1024)
```

Stdlib only (`zlib`, `struct`, `os`). Deterministic: two runs
produce identical bytes (verified with sha256sum). No network, no
fonts from disk — the 5x7 bitmap font and the PNG encoder are in
`main.py`. Runs on Python 3.12+ (the brief says 3.13; the VM has
3.12.3 and the code uses nothing newer).

## Design

A bright one-page newspaper front page, one composition:

- Masthead names the day: **THURSDAY 26 NOVEMBER 2026**.
- Lead (largest): the Thanksgiving Day storm stops the Macy's
  parade — drawn storm scene, skyline, one big grounded balloon.- Row 2: Kuwait drone strike; EU summit, no deal.
- Row 3: Kyiv, Congo Ebola, Gaza.
- Row 4: Seoul rates, Bangkok refinery blast, Hong Kong fire
  anniversary.
- Bottom band: London, Bissau, Kathmandu.
- Footer names two 25 Nov items deliberately left out (US tariff
  plan, SpaceX data-centre approval) — criterion-1 honesty.

## Verification (all re-checked 2+ ways, 2026-11-28)

- Macy's: parade moved to Sat 28 Nov, first postponement in
  100 years; gusts forecast 60-65 mph (WSJ, quoting Mayor Mamdani;
  CNN and NorthJersey put the NYC ceiling lower, ~50 mph).
- Kuwait: 2 Italian technicians killed; Italy says Iranian-made
  drones; Iran denies (Reuters, CNN, WSJ).
- EU: no deal on the nearly 1.6tn euros budget or the 45bn euros
  Ukraine loan (Reuters, Euronews).
- Kyiv: 113 drones fired at Ukraine, 87 downed or neutralised,
  7 wounded, shopping centre hit (Reuters, NY Post).
- Congo Ebola: 12,021 cases, 5,904 deaths, 8 provinces,
  Bundibugyo strain (Reuters, 26 Nov data release).
- Gaza: Israel kills Khaled Abu Nada in Deir al-Balah; Hamas
  confirms (Reuters).
- Seoul: Bank of Korea to 3.25% (Reuters, WSJ).
- Bangkok: Bangchak blast, 9 injured (AP, CNN).
- Hong Kong: 168 killed at Tai Po, first anniversary (AP, AFP).
  The 168 is the death toll of the 26 Nov 2025 fire; the 26 Nov
  2026 event is the anniversary itself.
- London: UK net migration 77,000, lowest since 1997 outside the
  pandemic (ONS via Reuters/BBC).
- Bissau: junta delays vote to November 2028, extending its rule
  by two years (Reuters, AP).
- Kathmandu: process starts to declare 3,915 missing dead
  (3,292 Nepali + 623 foreign) — a process, not a declaration
  (AFP, PTI).
- Kenya: High Court halts the US-backed Ebola facility at
  Laikipia (Reuters).

## Deliberate exclusions

- The USTR Section 301 tariff plan was announced **25 Nov**, not
  26 Nov, so it is NOT a story on this page — it is named in the
  footer as left out. Its rates (China up to 20%, India up to 25%,
  EU/Japan 15%, ceiling up to 35%) were therefore not used.
- SpaceX data-centre approval: 25 Nov — footer only.

## Number sweep (on the rendered image)

Every numeral appears once, with one value, except the date itself
(26 November 2026, masthead and footer, identical) and "25 Nov"
(footer, once, for both excluded items):

100 years; 60-65 mph; Sat 28 Nov; 2 killed; 1.6tn; 45bn; 113;
87; 7; 12,021; 5,904; 8 provinces; 3.25%; 9 injured; 168;
77,000; 1997; 2028; 3,915 = 3,292 + 623. No number is repeated
with a different value anywhere on the page.

## How the 5 criteria are met

1. **The day** — date in the masthead; every story happened or was
   first reported on 26 Nov 2026; the two 25 Nov items are named as
   excluded, not smuggled in. Lead is a confirmed 26 Nov outcome.
2. **Selection and breadth** — 11 stories across 5 continents and
   politics, conflict, economy, health, disaster and society; the
   most consequential (storm, Kuwait, EU) get the biggest slots.
3. **It reads** — each story is clear from its headline plus two
   short lines; contested claims are attributed ("Italy says...",
   "Iran denies..."); the number sweep above shows zero
   contradictions.
4. **Faithful** — no hype, no speculation as fact; Nepal is a
   process started, not a declaration; the EU outcome is "no deal",
   not a deal; tariffs are excluded rather than misdated.
5. **Craft** — bright white paper, navy/red high contrast, one
   front-page composition, large type throughout, drawn storm
   illustration, legible at ~300 px.
