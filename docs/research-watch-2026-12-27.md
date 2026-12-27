# Research watch — 27 December 2026

## Executive result

No new complete, independently verified original-ICE Hero Arda quantity list was found in this review. The Gandalf Gene inventory remains the canonical working reference, with its 695-versus-699 copy discrepancy unresolved.

A useful additional cross-check resource was identified: a downloadable **Middle-earth: The Wizards card-list PDF** at metw.net. It is a set checklist, not an Arda inventory. It explicitly lists Army of the Dead and The White Tree among Hero resources, supporting their METW identity but providing no Arda quantities.

## Fresh public checks

### Independent The Wizards checklist PDF

- PDF: https://metw.net/documents/cardlist/Middle-Earth-The-Wizards-Cardlist.pdf
- The document labels itself “Middle-earth: The Wizards — Card-list (484 cards)”.
- It groups Hero characters, Hero resources, hazards and sites, and records rarity/distribution codes.
- It explicitly lists **Army of the Dead** and **The White Tree** in the Hero resources section.
- This is a useful independent set-level completeness and identity check for METW, but it does not establish how many copies belong in any Arda pool. Do not fill either blank quantity from this checklist.

### Cardnum Deck Build Helper — download activity

The Council of Elrond's Offsite Deck Build Helper thread remains available:
https://councilofelrond.org/forum/viewtopic.php?p=41862

The attached Cardnum_deckholder_v04.xlsx is 1.63 MiB and displayed 224 downloads at this check (up from 162 in the previously recorded review). The 17 June 2025 post says the workbook's first worksheet contains updated Cardnum JSON-derived card data and text, with 4,382 entries (possibly including blank templates). Other worksheets include card type/alignment, set counts, World-winning decks, 20 official guide decks and Progressive Game decks. This is a strong general deck/card metadata reference, not a published Arda pool or quantity authority.

### Current Arda discussions and event listings

- BoardGameGeek's Middle-earth file archive currently reports 69 files. It continues to list the 2010 MECCG Card List v1.13 XLS and the “Turning MECCG into a Modular Solo Board Game – ARDA, Variants & Card Lists” discussion. No new verified Hero Arda attachment was found: https://boardgamegeek.com/boardgame/1915/middle-earth/files
- Council of Elrond's September 2026 “The Nine are Abroad” is explicitly a nine-player Dream Card Minion Arda box. It is excluded from the original-ICE Hero master inventory: https://councilofelrond.org/forum/viewtopic.php?p=38931
- Lure of Middle-earth lists Arda rules for its 12–14 February 2027 event: https://lureofmiddleearth.com/rules-middle-earth-the-wizard/

## Existing inventory and comparisons

The repository's existing normalized comparison datasets remain separate variants and must not be merged:
- Gandalf Gene: 699 explicit copies in the local transcription; 374 identities with numeric quantities, plus two named METW rows with blank quantities. Nenseldë the Wingild appears twice in the source rows.
- Published CCG Collector report: 695 copies and 377 distinct cards; its expansion identity subtotals sum to 376.
- Jose-san: 370 identities / 691 copies across all alignments; Hero/Neutral/Avatar subset 322 identities / 623 copies.
- Arda Intro Game: two pools with 554 and 694 physical components after paired sites are counted; 69 copies in the all-rarities list have unresolved printing expansion.
- MECCG Online Wizards and Dragons fixture: 834 main-deck copies, plus separate pool and sideboard; upstream labels these generic test-play samples, not suitable for deckbuilding.
- ChanSterling 2018 and other comparison pools remain separate.

## Gandalf Gene expansion totals — working transcription only

| Expansion | Identities with numeric quantities | Explicit copies |
|---|---:|---:|
| The Wizards (METW) | 298 | 552 |
| The Dragons (METD) | 59 | 108 |
| Dark Minions (MEDM) | 14 | 32 |
| The Lidless Eye (MELE) | 2 | 6 |
| The Balrog (MEBA) | 1 | 1 |
| **Total** | **374** | **699** |

Army of the Dead and The White Tree are two additional named METW rows with blank quantities. The new METW checklist corroborates their identity/expansion but supplies no Arda quantity. The four-copy and identity discrepancies remain open.

## Next work

1. Obtain and hash-verify the live Gandalf Gene XLS against the 80,896-byte Library copy.
2. Extract Thorondor's 2015 no-rares XLS (83.5 KiB); its binary has not yet been parsed.
3. Hash-match the BGG Jose-san XLS to the local parsed ARDA.xls.
4. Reconcile the four-copy difference at row level and preserve source-row evidence.
5. Investigate the duplicate Nenseldë row and maintain the published 377 versus 376 arithmetic discrepancy explicitly.
6. Use the METW checklist and official Council of Elrond database as identity/expansion cross-checks only.

## Scope

Only original officially published ICE cards are eligible for the master physical-card inventory. Minion Arda, Dream Cards, Virtual/custom cards, proxies and unreleased cards remain excluded. Separate published Arda variants remain separate datasets.
