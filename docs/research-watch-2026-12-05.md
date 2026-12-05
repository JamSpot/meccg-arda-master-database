# Arda research watch — 5 December 2026

## Finding: Arda Expanded World custom-card archive classified

A fresh review of the Council of Elrond's 2010 **Cards for Arda Expanded World** thread confirms that this is a collection of custom Arda cards created with Magic Set Editor (MSE), not an additional original-ICE card pool.

The author says the cards were revised for clarity and that print-ready PDFs and MSE source files were made available. The first post lists four old MegaUpload PDF links (characters, unique resources, non-unique resources and hazards) and a downloadable character ZIP attachment, **Arda cards Eric - characters.zip** (1.77 MiB). The MegaUpload links are obsolete. A later reply points users to the GCCG SVN checkout for the wider MSE files. The thread's follow-up explicitly distinguishes Dream Card/Virtual Card sets from Arda itself.

Source: [Cards for Arda Expanded World — Council of Elrond](https://www.councilofelrond.org/forum/viewtopic.php?f=37&t=1345).

### Database treatment

- Classify the Expanded World PDFs/MSE files as **custom-card resources**.
- Do not add them to the original-ICE master card catalogue or expansion quantities.
- Do not merge Dream Cards, Virtual Cards, proxies or custom cards into the physical card inventory.
- Retain the thread as historical evidence of an optional expanded variant.

This is a provenance clarification, not a new eligible Hero Arda decklist or quantity source. The forum's current Arda index still shows 46 topics; the newest 2026 topic is *The Nine are Abroad*, a Dream Card Minion build, which remains excluded.

## Existing downloadable spreadsheet leads

No newly verified original-ICE Hero Arda spreadsheet or complete deck file was found.

- **Gandalf Gene Arda XLS** remains the primary quantity source.
- **Thorondor 2015 no-rares XLS** remains the highest-value unparsed lead; its 83.5 KiB attachment is still not retrievable as a binary in this environment.
- **Jose-san BGG Arda XLS** remains a high-confidence local candidate (370 identities / 691 copies across alignments), but the original BGG attachment hash is still outstanding.
- **Cardnum Deck Build Helper v0.4** (1.63 MiB, 17 June 2025) remains a useful generic deck-handling workbook with 4,382 card-data entries, World-winning decks, official-guide decks and progressive decks. It is not an Arda inventory and includes Dream Card data. [Original thread and attachment](https://councilofelrond.org/forum/viewtopic.php?f=146&t=4912).
- **MECCG Card List v1.13** remains the catalogue cross-reference, not an Arda decklist. [BGG file archive](https://boardgamegeek.com/boardgame/1915/middle-earth/files).

## Canonical quantity status — unchanged

| Expansion | Gandalf Gene explicit copies |
|---|---:|
| The Wizards (METW) | 552 |
| The Dragons (METD) | 108 |
| Dark Minions (MEDM) | 32 |
| The Lidless Eye (MELE) | 6 |
| The Balrog (MEBA) | 1 |
| **Total** | **699** |

CCG Collector's 3 June 2020 report remains 695 copies and states 377 distinct identities, while its expansion identity counts sum to 376. The Gene transcription remains 699 explicit copies. These are separate unresolved checks; no quantities have been adjusted. Army of the Dead and The White Tree remain blank in the original quantity column. The unsupported old draft value of Army of the Dead x1 remains excluded.

## Repository and deployment

This watch and the source-register clarification are committed together. The canonical card inventory is unchanged. Deployment status should be checked in [GitHub Actions](https://github.com/JamSpot/meccg-arda-master-database/actions) after the commit; do not report a successful Pages deployment until the build and deploy jobs complete.

## Next research priorities

1. Retrieve and parse Thorondor's 2015 workbook.
2. Verify the Jose-san original attachment against the parsed local workbook.
3. Obtain a complete BanalityBob sheet export.
4. Reconcile 695 versus 699 copy totals and the 377 versus 376 identity breakdown against source rows.
5. Keep custom Expanded World, Dream Card and Virtual Card material separately classified.
