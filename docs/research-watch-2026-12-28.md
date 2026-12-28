# Research watch — 28 December 2026

## Findings

A fresh public check of the original Council of Elrond source confirms the Gandalf Gene post is still the primary quantity authority and the original attachment remains listed as **GandalfGeneArda.xls (79 KiB)**. The live forum page currently displays **1,232 downloads** (page checked 28 December 2026). This supersedes earlier watch-note download figures; download counters are dynamic and should not be treated as evidence of changes to the file.

The post itself confirms the core Play Deck contains **171 resource cards and 252 creature/hazard cards**. It separately describes the MP Deck, Roving Character Deck, Minor Item Offering Deck and Site Deck, so the 423-card Play Deck subtotal must not be confused with the full Arda setup. The author states that the build uses no optional rules, variations or Arda card errata. The attachment download link was exposed, but the binary endpoint could not be retrieved in this run; its checksum and row contents remain unverified.

A derivative CardGameGeek transcription titled **Gandalf Gene's Arda Deck** was also surfaced. Its page describes itself as recreated from the Council of Elrond source and explicitly says **two hazards are missing**. It is therefore a partial derivative transcription, not an independent source and not a complete substitute for the XLS. Its listed Main section has 178 entries; do not interpret that as the full Arda inventory because the original setup has multiple separate piles and the transcription itself flags omissions.

## Other current checks

- BoardGameGeek's Middle-earth files archive still lists 69 files, including MECCG Card List v1.13, Arda rules and example resources. No new complete original-ICE Hero Arda quantity workbook was verified.
- The Lure of Middle-earth page currently advertises its event for **12–14 February 2027** and links the published Arda Game rules alongside other tournament formats. This is a rules/event resource, not a new card pool.
- Council of Elrond's official card database remains the appropriate card-text and errata cross-check, not an Arda quantity authority.
- The repository's latest commit before this note was the 27 December research watch. The combined CI status query returned no status records, so no deployment success is inferred.

## Quantity status

No new card-level evidence changes the working inventory or resolves the known reconciliation:

- Published community summary: 695 copies and 377 distinct cards.
- Existing local transcription: 699 explicit copies.
- Expansion identity figures in the published summary sum to 376, not 377.
- Army of the Dead and The White Tree remain quantity-unresolved.

Keep all other published Arda variants, Dream Cards, Minion Arda, custom cards and digital test fixtures separate from the original-ICE Hero inventory.

## Next actions

1. Obtain the original XLS binary through a working download route and compare its SHA-256 with the local 80,896-byte copy.
2. Parse original rows and reconcile 695/699 and 376/377 at card level.
3. Keep the CardGameGeek transcription as a partial cross-check only; identify its two missing hazards if its complete export becomes accessible.
4. Continue independent comparison with Thorondor and Jose-san source attachments.

No user decision is required by this finding.