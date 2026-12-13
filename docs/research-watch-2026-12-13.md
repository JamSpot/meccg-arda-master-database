# Research watch — 13 December 2026

## New card-reference lead: ccgdb Middle Earth catalogue

A public third-party catalogue now presents 11,602 Middle Earth card/printing records across 12 set filters, including The Wizards, The Dragons, Against the Shadow, Dark Minions, The White Hand, The Lidless Eye, Challenge Deck, The Balrog, Unlimited, promos and limited-printing categories.

- Catalogue: https://www.ccgdb.com/middle-earth
- The catalogue is useful as a secondary discovery and printing-coverage cross-check, especially for spotting alternate printings and multilingual records.
- Its displayed 11,602 figure is a catalogue-record count, not 11,602 distinct card identities or physical Arda cards. The page visibly repeats the same named card across Challenge Deck, limited and Unlimited printings, and includes non-English entries.
- It does not publish an Arda decklist, an Arda quantity pool, or a downloadable Arda spreadsheet. Do not import its record count into the master inventory or use market-price data as quantity evidence.
- The Council of Elrond official database remains the preferred card-text/errata authority; the ccgdb catalogue is supplementary metadata only.

## Published deck database recheck

MeCCG.com advertises a database of popular decks authored by players: https://meccg.com/decks/. The public page currently renders its heading and site footer in the retrieved view but exposes no deck entries or downloadable Arda list there. It is a lead to revisit, not a newly verified Arda source.

The MECCG Online repository still describes its included decks as generic test-play examples unsuitable for deckbuilding. Its Arda directory's previously parsed Wizards and Dragons file remains a test fixture, not an authoritative pool: https://github.com/Heinrich-Barth/meccg-online/tree/main/public/decks/Arda

## Existing source verification

The project's current source register and comparison files were read from the GitHub default branch during this review. They continue to distinguish the canonical Gandalf Gene transcription from independent Arda variants and test fixtures. No new qualifying original-ICE Hero Arda card-quantity list was verified today.

Current downloadable/reference leads remain:
- Gandalf Gene original XLS (primary Arda quantity source): https://councilofelrond.org/forum/viewtopic.php?f=37&t=2870
- Thorondor 2015 no-rares XLS (83.5 KiB; binary extraction remains blocked): https://councilofelrond.org/forum/viewtopic.php?f=37&t=2630
- Jose-san Arda deck example XLS (local workbook is a high-confidence candidate; original BGG attachment hash comparison remains outstanding): https://boardgamegeek.com/boardgame/1915/middle-earth/files
- Cardnum Deck Build Helper v0.4 (1.63 MiB; 4,382 card-data entries and historical deck sheets): https://councilofelrond.org/forum/viewtopic.php?f=146&t=4912
- Official CoE card database (identity, errata and text, not Arda quantities): https://github.com/council-of-elrond-meccg/meccg-cards-database

## Canonical quantity baseline — unchanged

| Expansion | Explicit Gandalf Gene copies |
|---|---:|
| The Wizards (METW) | 552 |
| The Dragons (METD) | 108 |
| Dark Minions (MEDM) | 32 |
| The Lidless Eye (MELE) | 6 |
| The Balrog (MEBA) | 1 |
| **Total** | **699** |

The separate CCG Collector report still states 695 copies and 377 identities, while its expansion identity subtotals total 376. These are unresolved source discrepancies, not grounds for adjusting card rows. Army of the Dead and The White Tree remain blank in the original Gene quantity transcription. Secondary observations from other lists do not fill those blanks.

## Next work

1. Obtain and hash-verify the original Gandalf Gene XLS binary against the project's Library copy.
2. Extract Thorondor's 2015 XLS and compare its actual card rows.
3. Hash-compare the local Jose-san workbook with the original BGG attachment.
4. Obtain a complete BanalityBob export if possible.
5. Resolve the 695/699 and 376/377 discrepancies against source rows, preserving source-specific variants.

No canonical quantities were changed. This review produced a supplementary catalogue lead, not new Arda quantity evidence.
