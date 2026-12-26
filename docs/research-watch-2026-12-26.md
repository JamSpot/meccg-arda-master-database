# Research watch — 26 December 2026

## Executive result

No new complete, independently verified original-ICE Hero Arda quantity list was found in this review. The canonical Gandalf Gene inventory therefore remains unchanged. Two useful supporting resources were confirmed: the original Gandalf Gene attachment is still available and now displays 1,257 downloads; and MECCG.com exposes digitized ICE Player Guides, which contain expansion-specific sample decks, card lists, errata and card-by-card notes. These are validation/reference sources, not Arda quantity inventories.

## Fresh public checks

### Gandalf Gene original attachment

The Council of Elrond's original 26 December 2016 post remains accessible:
https://councilofelrond.org/forum/viewtopic.php?p=23844

The post describes the format as a 2–5 player shared-deck game. It explicitly says the Play Deck contains 171 resource cards and 252 creature/hazard cards; the MP Deck is separate; the Roving Character Deck uses all characters including promotions and Strider from The Balrog; the Offering Deck uses three copies of most minor items; and no Underdeep sites are used. The post also states no optional Arda card errata or variations are used.

The attached GandalfGeneArda.xls is listed as 79 KiB and displayed 1,257 downloads at this check. The workbook remains the primary quantity source. The Library copy is 80,896 bytes (79 KiB), but a binary hash comparison with the live attachment is still outstanding.

### Digitized ICE Player Guides — newly highlighted cross-check resource

MECCG.com now exposes the original ICE Player Guides as searchable PDFs:
https://meccg.com/ice-books/

The six expansion guides cover The Wizards, The Dragons, Dark Minions, The Lidless Eye, Against the Shadow and The White Hand. The site describes them as including strategy and sample decks, errata and clarifications, card lists, and card-by-card notes. The Against the Shadow and The White Hand guides were announced but never printed; surviving layout files are available.

These are official expansion-era references useful for validating card identities, historical card text, and sample deck composition. They are not Arda pool lists and must not be merged into any Arda quantity totals.

The same site provides the 1997 book Mastering Middle-earth: Strategies for The Wizards as a 61.3 MB PDF. Its contents include deck construction and card-list appendices for The Wizards, The Dragons and Dark Minions:
https://meccg.com/ice-books/mastering-middle-earth/

### Current published Arda and solo material

- Council of Elrond's Gandalf Gene's Arda Deck attachment remains the strongest direct quantity source.
- The BoardGameGeek archive currently lists 69 files, including the MECCG Card List v1.13 XLS, the Jose-san Starter Set Deck Lists XLS, Arda Revised PDF, Compiled Arda Ruleset — Hero PDF, and multiple solo resources: https://boardgamegeek.com/boardgame/1915/middle-earth/files
- BGG's Turning MECCG into a Modular Solo Board Game – ARDA, Variants & Card Lists. Is it possible? discussion remains a recent lead, but this check found no verified new attached inventory: https://boardgamegeek.com/boardgame/1915
- The Road Goes Ever On — Solo Rules for MECCG (13 April 2024) is listed in the BGG files archive. It is a rules resource, not a card-quantity source.
- The Lure of Middle-earth page lists the Arda Game rules for its 12–14 February 2027 event: https://lureofmiddleearth.com/rules-middle-earth-the-wizard/

### Current community tools and databases

- Council of Meduseld: Collection Generator, Deck Checker and Deck Distinction: https://theo-donly.github.io/MECCG/
- Official Council of Elrond card database and errata: https://www.councilofelrond.org/cards/
- MeCCG lists and downloads: https://meccg.com/cards/lists-and-downloads/
- MeCCG published deck catalogue: https://meccg.com/decks/

These resources support card identity, deck and collection checking, but none supplies a new verified Hero Arda inventory in this run.

## Existing normalized comparisons already in the project

The current repository already contains useful independent pool work that should remain separate rather than being described as a new discovery:

1. Arda Intro Game (2024 PDF): normalized 727-row card inventory, expansion summary and row-level comparison against Gandalf Gene. The two variants contain 554 and 694 physical components once paired sites are counted. The all-rarities pool has 69 copies whose printing expansion is ambiguous.
2. Jose-san ARDA.xls: 370 identities / 691 copies across all alignments; the Hero/Neutral/Avatar subset is 322 identities / 623 copies. This is a separate variant, not a replacement for Gandalf Gene.
3. MECCG Online Wizards and Dragons sample: 834-copy main deck (METW 577, METD 206, MEAS 51), plus a 6-copy pool and 19-copy sideboard. The upstream README says these are generic test-play samples and not suitable for deckbuilding; treat as a digital fixture only.
4. ChanSterling 2018 Hero Play Deck: retained as a separate comparison list.
5. Leon 2022 workbook: user-supplied mixed/uncertain pool; not a verified public list and not an ICE-only source.

## Canonical Gandalf Gene working inventory

The current card-inventory page reports 374 distinct names with numeric quantities and 699 explicit copies:

| Expansion | Distinct identities with numeric quantities | Explicit copies |
|---|---:|---:|
| The Wizards (METW) | 298 | 552 |
| The Dragons (METD) | 59 | 108 |
| Dark Minions (MEDM) | 14 | 32 |
| The Lidless Eye (MELE) | 2 | 6 |
| The Balrog (MEBA) | 1 | 1 |
| **Total** | **374** | **699** |

Army of the Dead and The White Tree are two additional named METW rows with blank quantity cells. This yields 376 distinct named identities, while the source has 377 named rows because Nenseldë the Wingild appears twice.

CCG Collector's 3 June 2020 forum post reports 377 distinct cards and 695 total copies, with expansion identity subtotals 300 METW, 59 METD, 14 MEDM, 2 MELE and 1 MEBA. Those expansion identity subtotals add to 376. The 699 explicit workbook rows remain four copies above the published 695 figure. The workbook's static Desglose tab totals 691 but its categories appear to match a different Jose-san pool and are treated as stale.

No quantities have been inferred for Army of the Dead or The White Tree. The four-copy and one-identity reconciliation questions remain open.

## Next work

1. Obtain and hash-verify the live Gandalf Gene XLS against the 80,896-byte Library copy.
2. Extract Thorondor's 2015 no-rares XLS (83.5 KiB); its binary has not yet been parsed.
3. Hash-match the BGG Jose-san XLS to the local parsed ARDA.xls.
4. Resolve the four-copy 695/699 difference at row level and preserve source-row evidence.
5. Keep the 376/377 identity discrepancy explicit; investigate the duplicated Nenseldë row rather than counting it twice.
6. Use the digitized ICE Player Guides as corroborating expansion-era references, never as Arda quantity evidence.

## Scope

Only original officially published ICE cards are eligible for the master physical-card inventory. Minion Arda, Dream Cards, Virtual/custom cards, proxies and unreleased cards remain excluded. Separate published Arda variants remain separate datasets.
