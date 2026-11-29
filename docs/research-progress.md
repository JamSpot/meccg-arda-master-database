# Research Progress

## Current stage
The original Gandalf Gene workbook and a separate Jose-san Arda workbook are parsed and compared. The full local MECCG Card List v1.13 catalogue has 1,674 original ICE card-ID rows across the seven official expansions: 1,657 base expansion cards plus 17 promo rows; 48 N/A-ID sourcebook scenario/site entries are excluded. The 2024 Arda Intro Game PDF is normalized against the current Council of Elrond card database: 727 row-level records across two variants, with no unmatched card identities after spelling/abbreviation aliases. Expansion totals are now reconciled: the no-rares physical pool is METW 461 + METD 93 = 554; the all-rarities pool has 625 assigned copies (METW 514, METD 89, MEDM 15, MELE 6, MEAS 1) plus 69 unresolved cross-set hazard copies (57 METW/MELE candidates and 12 METD/MELE candidates), totalling 694. The Intro Game totals include MP-paired sites and remain separate from Gandalf Gene and Jose-san. The canonical Gene inventory remains 699 explicit copies versus CCG Collector's independent 695-copy community summary; the static 691 Desglose tab remains stale. No Intro Game quantities have been merged into Gene. The Council of Elrond Rules Committee cards.json and changes-guide.xlsx are the current errata/text reference, while the MeCCG downloads page and independent metw.net/CollecCards catalogues provide additional metadata cross-checks.

## Confirmed from the extracted Gandalf Gene workbook
- 377 named card rows after excluding title/header structure.
- 375 rows have numeric quantities.
- 374 distinct names among numeric rows because Nenseldë the Wingild appears twice; the two blank-quantity rows bring the unique named identity count to 376.
- Numeric quantity sum: 699. CCG Collector's 3 June 2020 Council post independently reports 695, leaving +4 unresolved. The Gene workbook's static Desglose table actually sums to 691 and is stale; its categories match the separate Jose-san pool, not the current Gene card rows.
- Army of the Dead and The White Tree have blank quantity fields; independent catalogue identifies both as METW.
- Peril Returned (3 copies) is corrected from MEDM to METD; Uruk-Lieutenant and Wild Trolls (3 copies each) are corrected from MEDM to MELE. v1.13 confirms their rarities as Common, Rare and Common respectively for Peril Returned, Uruk-Lieutenant and Wild Trolls.
- Verified expansion copies are METW 552, METD 108, MEDM 32, MELE 6 and MEBA 1; total remains 699.
- Published expansion distinct counts 300 + 59 + 14 + 2 + 1 sum to 376, matching the working unique named identities. CCG Collector's headline says 377; the duplicate Nenseldë row may explain the headline difference, but that counting convention is not confirmed.

## Latest source-watch result — 27 November 2026

- Audited the early Library workbook `Middle-earth_CCG_Arda_Master_Database_v1.xlsx`: only 17 populated master rows; its Army of the Dead x1 entry has no source-row evidence and is not corroborated by the original Gene workbook. The quantity is quarantined as an unsupported draft value; Army of the Dead and The White Tree remain blank.
- Successfully parsed the Council of Elrond cards.json through the GitHub API. This reconfirmed the existing 1,682-record original-ICE catalogue count after excluding the non-ICE TW-500 Lure of MECCG entry. It is metadata/current-text verification, not an Arda quantity source; no card-level data was copied into the project.
- Rechecked the current MeCCG Decks library. It provides conventional constructed decklists, not Arda shared-pile lists.
- No new qualifying original-ICE Hero Arda pool or downloadable deck file was found. Gandalf Gene remains 699 explicit copies versus CCG Collector's 695; the four-copy discrepancy is open.
- Highest-priority unresolved downloads remain Thorondor's 2015 no-rares XLS, the original Jose-san BGG workbook for hash verification, and a complete BanalityBob export.

## Completed
- Added a [reconciliation log](reconciliation-log.html) with the count bridge and named anomalies.
- Added a machine-readable [expansion checksum CSV](../data/expansion-checksums.csv).
- Added the [inventory data method](card-inventory-method.html).
- Published the [card-by-card working inventory](card-inventory.html) and [downloadable CSV](../data/gandalf-gene-arda-card-inventory.csv).
- Added the [24 October 2026 source watch](research-watch-2026-10-24.html), including the Samwise deckbuilding tool and BGG file-format clarification.
- Added the [25 October 2026 source watch](research-watch-2026-10-25.html), documenting direct MeCCG catalogue downloads for independent card identity, expansion and rarity checks.
- Added the [26 October 2026 source watch](research-watch-2026-10-26.html); its earlier non-standard variant material was removed from active research on 2 November under the official-ICE-only scope.
- Added the [27 October 2026 source watch](research-watch-2026-10-27.html), verifying current official card database download artifacts, tracking recent BGG Arda discussion leads, and recording three independent expansion corrections.
- Added the [28 October 2026 source watch](research-watch-2026-10-28.html), documenting a previously untracked 2013 solo-Arda build with a session report and comparing its pile structure with the canonical format.
- Added the [29 October 2026 source watch](research-watch-2026-10-29.html), documenting Arda Rules 4.0's general pile-sizing guidance, contrasting it with the 423-card Gandalf Gene Play Deck, and adding five targeted CoE card-metadata checks to the inventory.
- Added the [30 October 2026 source watch](research-watch-2026-10-30.html), cataloguing the 2014 Arda Revised rules, the 2023–24 Hero compiled ruleset, Thorin's Wizards/Dragons treasure-travel aid, the 2022 Spanish solo-Arda variant, and the BGG Arda deck example XLS lead. Corrected the source register's earlier PDF label for that XLS.
- Added the [31 October 2026 source watch](research-watch-2026-10-31.html), parsed the local Jose-san ARDA.xls candidate, created a 322-row strict Hero/Neutral/Avatar alignment-filtered comparison CSV, identified the source of the 695-copy figure, and corrected the stale Gene Desglose attribution.
- Added the [4 November 2026 source watch](research-watch-2026-11-04.html), normalized both Arda Intro Game sample pools against official card IDs, added a 727-row card inventory CSV and an expansion summary CSV, counted the additional MP-paired site cards, and isolated 69 cross-set ambiguous hazard copies plus promo-printing uncertainties.

- Added the 31 October Council of Elrond discussion context: Hero and Minion Arda are separate pool designs, and community commentary suggests Dragon Ahunt/Drake omissions in the Gene hazard mix may be intentional balance curation rather than extraction gaps.

- Added Kober's separate Arda Solitaire v0.2 rules PDF (2015) and a 2016 comparison with Callasmar's site/card pairing approach; it is a solo-rules source, not a quantity list, and its PDF binary remains unavailable for extraction.

- Identified a downloadable 83.5 KiB bilingual Arda Sample Deck_no rares.xls by Thorondor (20 July 2015), a low-rarity METW/METD/MEDM comparison pool. The attachment is listed but not yet retrievable for row-level extraction.

- Parsed the full local MECCG Card List v1.13 workbook (1,674 official card-ID rows across seven ICE expansions; 48 N/A-ID sourcebook entries excluded) and matched all 377 Gandalf Gene rows and all 370 Jose-san rows; corrected six Gene metadata exceptions, added `data/catalogue-v1-13-audit.csv`, and marked every inventory row's catalogue match status without changing quantities.

## Previous source-watch result — 4 November 2026

- Normalized Jared Brayshaw's 2024 Arda Intro Game PDF against the current Council of Elrond cards.json (latest repository commit message: CRF 22 applied). Created a 727-row inventory covering both variants, MP resources, MP-paired sites, characters, minor items, rings, avatars and Haven sites.
- Reproduced the author's 505/606 listed totals, then counted the additional 49/88 MP-paired site cards. The resulting physical totals are 554 and 694.
- Expansion totals including paired sites: no-rares METW 461 / METD 93; all-rarities METW 514 / METD 89 / MEDM 15 / MELE 6 / MEAS 1, plus 69 cross-set ambiguous hazard copies.
- Identified four confirmed METW promo copies in the all-rarities pool and 14 further copies where base-versus-promo printing is unspecified. The no-rares pool has 13 such copies. The Arkenstone row is resolved to Hero TW-341; the Minion promo LE-418 is not used.
- Confirmed that Dreams of Lore (TW-210) is an original ICE Hero card, not a Dream Card. No Dream Cards, custom cards or Minion Arda decklists were imported.
- Rechecked current Arda forum topics: the newest 2026 topic is a Dream Card/Minion variant and is excluded. BanalityBob's public sheet currently exposes only seven populated rows in the browser view; it is not a complete quantity source in this pass.
- The 699 explicit Gandalf Gene copies versus CCG Collector's 695 remain unresolved. No canonical Gene quantities changed.

## Latest source-watch result — 2 November 2026

- Added the Council of Elrond Rules Committee's current cards database: 4,163,611-byte cards.json and 22,147-byte changes-guide.xlsx. The latest repository commit is 19 May 2026 (“CRF 22 applied”); its README says approximately 300 card texts have been updated. This is the current errata/text reference, not an Arda quantity source or literal original-print transcription.
- Added direct MeCCG.com downloads: the MeCCG List of Cards XLS, character-list XLSX, Challenge Decks ZIP, full spoiler PDF, fixed-set PDF and Challenge Deck player aid PDF. These are catalogue or product references, not new Arda quantity lists.
- Added metw.net's seven expansion cardlist PDFs. Their stated totals are METW 484, METD 180, MEDM 180, MELE 417, MEBA 104, MEWH 122 and MEAS 170. They provide historical card-category and rarity/distribution checks, not Arda quantities. Reparsed v1.13 by set code: 1,674 original ICE card-ID rows across the seven official expansions, plus 48 N/A-ID sourcebook scenario/site entries that are excluded. The metw.net PDFs are 17 lower across METW/METD/MEDM/MELE because v1.13 includes 17 promo rows; removing those rows produces an exact match to the 1,657-card base expansion counts.
- Added CollecCards' searchable English catalogue with set code, name, rarity, type and notes. Repeated entries include alignment-specific versions and Challenge Deck entries; they are not quantities to sum.
- Rechecked current searches for new standard Arda decklists. No new standard Hero Arda XLS/deck file was verified. BanalityBob's spreadsheet and Thorondor's no-rares XLS remain the highest-priority unparsed list leads.
- Enforced the user's scope: original, officially published ICE cards only. Dream Cards, fan-made/custom cards, unreleased cards and proxies are excluded. No quantities have been changed.
- Canonical Gandalf Gene quantities remain METW 552, METD 108, MEDM 32, MELE 6 and MEBA 1 = 699. The four-copy difference versus CCG Collector's 695 remains unresolved.

## Previous source-watch result — 31 October 2026
- Parsed the local ARDA.xls workbook, a high-confidence candidate for BGG's Jose-san Arda deck example XLS. It has 370 unique names / 691 copies across all alignments.
- Excluded 48 Minion-alignment rows / 68 copies from the project's Hero comparison. The Hero/Neutral/Avatar subset has 322 names / 623 copies, with expansion totals METW 410, METD 126, MEDM 48, MELE 12, MEAS 18, MEWH 6 and MEBA 3.
- Compared the subset with Gandalf Gene: 242 shared names, 80 Jose-only, 134 Gene-only and 29 shared-name quantity differences. Added a downloadable card-by-card comparison CSV.
- Identified CCG Collector's 3 June 2020 Council of Elrond post as the source of the 377 / 695 community summary. The 695 figure is not in the Gene workbook's Desglose tab.
- The Gene workbook's static Desglose table totals 691 and matches the Jose-san category table, including Minion categories absent from the Gene card rows. Treat it as stale, not as a Gene checksum.
- Found a La BSK 2014–2017 solo-Arda pool lead and a linked Google Docs list; automated extraction returned HTTP 410, so no quantities were adopted.
- Canonical Gene quantities remain METW 552, METD 108, MEDM 32, MELE 6 and MEBA 1 = 699. The +4 difference versus CCG Collector's 695 remains open. No user input is needed.

## Previous source-watch result — 30 October 2026
- Found additional BGG Arda resources: Arda Revised (2014 PDF); Compiled Arda Ruleset — Hero (2023, revisions through 13 March 2024); Thorin's Travel Guide to Treasure (2023 PDF, explicitly The Wizards and The Dragons only); and a Spanish Arda summary with a solitaire version added in November 2022.
- Corrected the BGG archive format for **Arda deck example** by Jose-san: the archive lists it as **XLS**, not PDF. The workbook attachment was not retrievable for extraction in this pass, so it has not yet been compared card-by-card or used to change any quantities.
- The Hero compiled ruleset is a community compilation with optional variants, not an official Council of Elrond ruling. The travel guide is a site/item aid, not an inventory. The Spanish file is a separate language-specific solo variant.
- No newly found file establishes a replacement canonical quantity list. Explicit quantities remain METW 552, METD 108, MEDM 32, MELE 6 and MEBA 1 (699 total), versus CCG Collector's published 695 community summary. Army of the Dead and The White Tree remain blank-quantity rows.
- No user decision is required for this pass.

## Previous source-watch result — 29 October 2026
- Added the published [Arda Rules 4.0 PDF](https://lureofmiddleearth.com/wp-content/uploads/2016/03/arda_4.0_en.pdf). It describes shared-deck multiplayer Arda (2–7 players) and recommends a 250+ Play Deck with equal resources/hazards, about 15 MP cards per player, a character pool of about 70 for larger games, and a 30–35 card Minor Item Offering Deck.
- The 1:1 resource/hazard recommendation differs from the current Gandalf Gene transcription (171 resources and 252 creatures/hazards). This is a rules/build comparison; do not alter the source quantities without evidence.
- Targeted Council of Elrond database checks verified TW-193 Army of the Dead, TW-348 The White Tree, TD-54 Peril Returned, LE-96 Uruk-lieutenant and LE-100 Wild Trolls. The inventory now records card IDs and metadata; source quantities for Army of the Dead and The White Tree remain blank.
- Identified direct downloads for MeCCG's character XLSX, Challenge Decks ZIP and Challenge Decks player-aid PDF. These are catalogue/Challenge Deck references, not new Arda quantity sources.
- No new standard Hero Arda spreadsheet or exact deck file was found. The 699 explicit copies versus CCG Collector's 695 community summary remains unresolved.
- The full 4.16 MB CoE JSON could not be loaded as one parseable file through the current GitHub connector, so the full automated match remains outstanding.

## Previous source-watch result — 28 October 2026
- Found [My Solo Arda Build with Session Report](https://boardgamegeek.com/thread/1058232/my-solo-arda-build-with-session-report), published 22 October 2013 and edited with additional turns in November 2013. It describes separate MP, Ring, Resource, Minor Item, two Character, Hazard and Site decks, generally using one of each owned card plus selected multiples. It excludes Lidless Eye, White Hand and Balrog.
- This is a meaningful solo-method comparison but not an exact decklist: no card-by-card quantities, spreadsheet or downloadable deck file were verified. It must not be used to change canonical card counts.
- The original Gandalf Gene workbook remains the canonical quantity source. Its 699 explicit copies still conflict with CCG Collector's published 695 community summary.
- Compared the locally archived MECCG_Card_List.xlsx: 144 catalogue rows, 45 normalized name overlaps, and no rarity values. It is too partial to establish the full pool or override set assignments; it does not resolve quantities.
- No user decision is required for this research step.

## Previous source-watch result — 27 October 2026
- Cross-checked five expansion assignments against an independent catalogue: Army of the Dead and The White Tree are METW; Peril Returned is METD; Uruk-Lieutenant and Wild Trolls are MELE. This corrects working metadata while preserving all quantities.
- Verified the Council of Elrond official card database repository has a latest commit dated 19 May 2026 (CRF 22 applied) and contains a 4,163,611-byte `cards.json` plus a 22,147-byte `changes-guide.xlsx`. The JSON was too large for the connector's content-fetch limit, so full machine matching remains outstanding.
- Flagged three BGG community leads: a modular solo/Arda/variants thread (shown as 23 days old), a request for ARDA card lists (21 days old), and the Gen Con 2026 Arda thread (four months old, 24 replies). BGG thread access was blocked, so no new attachment or quantity source was verified.
- Corrected distinct-card counts now align with the published expansion subtotals at 376 unique identities. The headline 377 likely counts duplicate Nenseldë twice. The physical-copy total remains 699 versus the published 695.

## Previous source-watch result — 26 October 2026
- The earlier 26 October source-watch entry for non-physical/custom Arda material has been superseded by a scope correction. Such material is no longer catalogued or compared in this project.
- Reconfirmed the available downloads: BGG's MECCG Card List v1.13 XLS and Starter Set Decks Lists XLS, BGG's Arda example PDF, plus MeCCG's direct card catalogue XLS, Full Spoiler PDF and Fixed Sets PDF.
- No new standard Hero Arda quantity source resolves the discrepancy. Explicit quantities remain 699 versus the published 695.

## Previous source-watch result — 25 October 2026
- MeCCG's downloads page links a separate [MeCCG List of Cards XLS](https://meccg.es/meta/cards/list/MeCCG%20List%20of%20Cards.xls), a [Full Spoiler List PDF](https://meccg.es/meta/cards/MeCCG%20Full%20Spoiler%20List.pdf) and a [Fixed Sets PDF](https://meccg.es/meta/cards/list/Fixed%20Sets.pdf).
- The XLS is a candidate cross-check for card identity, expansion and rarity; its version/date and actual coverage have not yet been verified. The spoiler PDF states it was updated in February 2007.
- These are reference/catalogue resources, not Arda quantity lists. No newly found downloadable Arda spreadsheet or alternate canonical pool changes the inventory baseline.
- The 699 explicit-copy total versus the published 695 summary remains unresolved.

## Latest source-watch result — 21 November 2026

- Reviewed the Council of Elrond's 2024 **ARDA VARIANTS** comparison. It distinguishes Basic Game v5, Gandalf Gene's build, the Wizards of ME community variant and a Winter/Lure 2024 practice. Their pile counts, character drafts, Wizard selection, Minor Item procedures, player limits and Council thresholds differ; the comparison is rules context, not a new card-quantity list.
- Reviewed the July 2025 **How manage special minor items?** discussion. Goblin King's practice uses four face-up offerings, site-appropriate claiming and left-most replacement each turn. The source explicitly says Arda is not an official ICE format; this is not a universal rule.
- Rechecked BanalityBob's 2020 Google Sheet. The accessible view exposes only seven populated rows and cannot support a complete pool extraction. Its post describes a personal variant with separate themed Resource and Hazard decks, non-standard characters and Minor Items, different Ring handling and no Under-deeps.
- Rechecked the Council of Elrond Arda forum index. Recent 2025–26 Dream Card variants are excluded from the original-ICE-only database; Minion Arda remains out of scope.
- Rechecked the BGG files archive: 69 files are listed, including the Jose-san Arda deck example XLS, Arda Revised PDF, Compiled Arda Ruleset — Hero PDF and Spanish Arda summary. No new complete ICE Hero Arda quantity file was verified.
- No quantities changed. Gandalf Gene remains 699 explicit copies (METW 552, METD 108, MEDM 32, MELE 6, MEBA 1) against CCG Collector's 695-copy report; Army of the Dead and The White Tree remain blank. Jose-san remains 623 Hero/Neutral/Avatar copies. The 2024 Intro Game remains 554 no-rares physical cards and 694 all-rarities physical cards, including paired sites and 69 unresolved cross-set hazard copies.
- Next blockers remain Thorondor's 83.5 KiB no-rares XLS binary, a binary match for the Jose-san BGG XLS, a complete BanalityBob export, the Gene four-copy discrepancy and the 69 ambiguous Intro Game hazard printings. No decision is required from the user today.

## Next concrete work
1. Retrieve and parse Thorondor's 83.5 KiB Arda Sample Deck_no rares.xls as an independent low-rarity pool comparison.
2. Confirm the local Jose-san ARDA.xls against the BGG attachment, ideally by binary hash or direct file comparison.
3. Retrieve the La BSK Google Docs pool and Kober's Arda Solitaire v0.2 PDF; both remain blocked at the binary/document extraction stage.
4. Trace the four-copy difference between the 699 explicit Gene rows and CCG Collector's 695 community summary; treat the static 691 Desglose tab as stale.
5. Obtain a parseable copy of the Council of Elrond `cards.json` or catalogue XLS, then match every source row by identity, expansion and rarity.
6. Match all source rows to the independent transcription, resolve remaining identity/rarity anomalies, and produce an audited physical-card acquisition table with provenance for every quantity.

## Status labels
- Verified — identity and source fields checked.
- Source discrepancy — source summaries disagree.
- Needs reconciliation — row-level investigation remains.
- Variant — belongs to another Arda list/ruleset.
- Excluded — outside canonical project scope.


## 8 November 2026 — Challenge Deck reference-source audit

- Added a dated research watch and updated the homepage and Sources & Downloads register.
- Checked the current MeCCG card-list XLS, Fixed Sets PDF, Challenge Decks ZIP and Challenge Deck player aid. The PDF references are readable; the XLS and ZIP binaries remain unavailable for extraction in this environment.
- Inspected all ten plaintext Challenge Deck `.deck` files in Samwise. The main A-deck quantities match the player aid, but A–E sideboards are one card short in the `.deck` files because the separately listed backup Wizard is absent. Prefer the player aid for complete Challenge Deck lists.
- These are conventional Challenge Deck/product references, not Arda shared pools. No Dream Cards or custom cards were imported.
- **Arda quantity result: no change.** Gandalf Gene remains at 699 explicit copies; the 695 comparison and two blank quantities remain unresolved.


## Latest source-watch result — 9 November 2026

- Identified two recent BoardGameGeek hot-thread leads: “Turning MECCG into a Modular Solo Board Game – ARDA, Variants & Card Lists. Is it possible?” and “Looking for card lists to build ARDA decks,” both by proxegentyc and listed as roughly three weeks old. Direct BGG thread access returned HTTP 403; thread contents and attachments are unverified, so neither is treated as a card list.
- Verified the official Gen Con 2026 listing for a 4–18 player shared-deck Hero Arda event. The organizer said almost all cards would be official versions rather than Virtuals. This is evidence of active physical-card play, not a card-pool source.
- Rechecked Arda Rules 4.0 as the published general format reference; its 250+ Play Deck and balanced resource/hazard guidance are sizing recommendations, not a fixed list.
- No new downloadable Arda card pool or deck file was verified. Gandalf Gene remains 699 explicit copies versus CCG Collector's 695; the two blank quantity rows remain unresolved. No quantities changed.


## Latest source-watch result — 12 November 2026

- Reviewed the 46-topic Council of Elrond Arda forum index and rechecked the available original-card Hero Arda leads. Recent 2025–26 topics are Dream Card / Minion variants and remain excluded.
- Identified the 2010 “Cards for Arda Expanded World” printable archive, including a 1.77 MiB character ZIP and associated MSE/PDF card files. The thread describes community-created custom cards, not ICE releases; recorded as an explicit exclusion and did not import any card identities or quantities.
- Reviewed the 2023 Arda Co-op proposal. It describes an eight-pile cooperative variant based on Gandalf Gene, but supplies no complete decklist or expansion counts.
- Rechecked BanalityBob's public Google Sheet; the accessible preview remains incomplete, so no quantities were adopted.
- The canonical Gandalf Gene inventory remains 699 explicit copies (METW 552, METD 108, MEDM 32, MELE 6, MEBA 1) against CCG Collector's 695-copy report. The four-copy discrepancy and blank quantities for Army of the Dead / The White Tree remain unresolved.


- Reviewed the user-supplied Council of Elrond attachment **Arda Rules 5.1.pdf** (attachment 466; 32 pages; posted 28 May 2012). Confirmed provenance and version history from the original forum thread. Recorded Basic Game pile structure, flexible size guidance, setup, hazard-passing threshold and separate 20-MP Basic / 25-MP Expanded World Council thresholds. The Ring Special Item Deck is the standout Expanded World addition. The PDF is rules-only, not a card-quantity source; its Virtual Card Set 1, custom Arda designs and altered-card text are explicitly excluded from the ICE-only master inventory. No card quantities changed. See [Arda Rules 5.1 source review](arda-rules-5-1-source-review.html).


## Latest source-watch result — 14 November 2026

- Rechecked the Council of Elrond Arda forum index and the current BoardGameGeek files index. The newest Arda forum lead is a 23 September 2026 nine-player Dream Card Minion Arda; the BGG Arda-specific file surfaced is the March 2024 *Compiled Arda Ruleset - Hero*, which is rules material rather than a card pool. No new eligible ICE-only Hero Arda XLS/XLSX or deck file was verified.
- Found and reviewed two published Dream Card Arda lists: *The Houses of the North* (Dwarves-themed, 888 cards; 2021–2025) and *Northern Exposure* (three-player avatarless Hero alignment, with a 95-card sideboard; July–August 2025). Both mix ICE cards with Dream Card/non-ICE material and are excluded. Their complete lists are text across forum posts, not separate spreadsheets.
- Re-audited the user-supplied 2022 Leon workbook. Its category formulas total 974, but the listed quantities sum to 975 because the hazard-creature formula omits one Carrion Birds copy. Exact-name screening against v1.13 matched 803 of 898 names; 95 unresolved names carry 112 copies. Several of those names are confirmed Dream Card entries, so the workbook is not ICE-only and cannot supply reliable expansion totals. No quantities were imported.
- The canonical Gandalf Gene baseline remains 699 explicit copies (METW 552, METD 108, MEDM 32, MELE 6, MEBA 1) against CCG Collector's independent 695-copy report. The four-copy discrepancy and the two blank quantity rows remain unresolved.

See [14 November source watch](research-watch-2026-11-14.html) and [comparison-list audit](comparison-lists.html#leon-2022-arda-pool).

## Latest source-watch result — 15 November 2026

- No new eligible ICE-only Hero Arda card pool, Arda spreadsheet or standalone Arda deck file was verified.
- Identified Theo-Donly's MECCG Deck Checker, Deck Distinction and Collection Generator HTML utilities. The Deck Checker contains 1,736 catalogue keys and can serve as a secondary card-name/type/alignment/rarity cross-check, but it is not a unique-card count or Arda pool. Five targeted expansion assignments agree with the existing v1.13 audit.
- Rechecked the current BGG file archive, CardGameGeek deck database, MeCCG.com deck archive and targeted Council of Elrond searches. The Arda-related BGG entries remain the previously catalogued Jose-san XLS and rules PDFs; the CardGameGeek result remains a derivative Gandalf Gene transcription missing two hazards. No new eligible list was found.
- Thorondor's no-rares XLS and BanalityBob's Google Sheet remain the two highest-priority unparsed list leads; neither yielded a complete downloadable export in this pass.
- Canonical Gandalf Gene quantities remain METW 552, METD 108, MEDM 32, MELE 6 and MEBA 1 = 699. CCG Collector's 695-copy report and the two blank quantity rows remain unresolved. No quantities changed.


## Latest source-watch result — 17 November 2026

- Rechecked the Council of Elrond Arda forum and identified previously unregistered printable play aids in the 2009 Components and Game Aids thread and 2011 Arda Goodies thread: a roving-character placemat (451.92 KiB) and an all-piles Arda placemat (3.11 MiB). These improve physical table organisation but contain no card quantities.
- Added the 2010 Arda Mission Cards proposal as a rules-only variant: region objectives award separate Region Points, not Marshaling Points. No card pool is supplied.
- Rechecked the Council of Elrond card database, MeCCG.com list/download page and deck archive, BGG files archive, and Samwise repository. No new eligible ICE-only Hero Arda pool or complete downloadable Arda deck file was verified.
- The CoE database remains a card-identity/text/errata reference, not a quantity authority; its README requires acknowledgement and notification to the Council of Elrond before third-party projects use its data. The full JSON was too large for one-shot retrieval through the connected GitHub file reader in this pass.
- No card quantities were imported or changed. Thorondor's 2015 XLS and a complete export of BanalityBob's sheet remain the main unparsed pool leads.


## Latest source-watch result — 18 November 2026

- Found and parsed a previously unregistered downloadable Arda-format `.meccg` deck file, **Wizards and Dragons**, in the public [MECCG Online repository](https://github.com/Heinrich-Barth/meccg-online). The file was added 31 January 2024 in commit [ba6ea3f](https://github.com/Heinrich-Barth/meccg-online/commit/ba6ea3fdbd560099cd1b12d001a7879acbae86a9).
- The main Deck section contains 421 distinct entries / 834 copies: 293 hazards, 72 Hero characters and 469 Hero resources. Main-deck expansion totals are METW 577, METD 206 and MEAS 51. A separate Pool has 6 copies (five Wizards plus Hero Rumours of Rings from MEBA); a separate Sideboard has 19 copies.
- Cross-checked all main-deck entries against the platform's set-specific card metadata. All 72 characters are Hero, all 469 resources are Hero, and all 293 hazards are Neutral. No Minion-alignment player resources were included in the main deck.
- Compared main-deck rows with the current Gandalf Gene inventory by normalized card name and expansion: 300 of 421 entries / 514 copies matched; 121 entries / 320 copies were not found by that exact comparison. All 23 Against the Shadow entries (51 copies) are absent from Gandalf Gene. These are differences between independent builds, not quantities to merge.
- Added a source-review page and downloadable normalized row-level and expansion-summary CSVs. The original .meccg file remains available from its source repository. The source repository README cautions that included sample data is intended for test play, so this is a comparative digital-play list rather than a canonical acquisition authority.
- No Gandalf Gene quantities were changed. The new pool remains separate, and the 699-copy working baseline is unchanged.

See [18 November source review](wizards-and-dragons-arda-source-review.html) and [Comparison Lists](comparison-lists.html#wizards-and-dragons-arda-deck-18-november-2026).


## Latest source-watch result — 19 November 2026

- Re-audited the MECCG Online `public/decks/Arda` directory and confirmed it contains only `Wizards and Dragons.meccg`.
- Verified the original 31 January 2024 commit (“arda deck added”) and reparsed the complete file: 434 rows / 859 copies across all sections; main Deck 421 rows / 834 copies; Pool 6 copies; Sideboard 19 copies.
- Independently recomputed main-deck category totals: 126 Hazard entries / 293 copies; 72 Character entries / 72 copies; 223 Resource entries / 469 copies.
- Recomputed main-deck expansion totals from the set codes: TW / The Wizards 577; TD / The Dragons 206; AS / Against the Shadow (MEAS) 51. Pool: TW 5 and BA / The Balrog 1. Sideboard: TW 19.
- Corrected the source-quality description: MECCG Online's README says its included decks are for test play and that the data files are not suitable for deckbuilding. Classify this as a **digital test fixture**, not an author-validated independent Hero Arda pool.
- Identified one The White Tree (TW) in the sample's main Resource section; Army of the Dead is absent. This is not evidence to fill either blank in Gandalf Gene's separate workbook.
- No new eligible independent ICE-only Hero Arda card pool, spreadsheet or deck file was verified. No canonical quantities were changed.


## Latest source-watch result — 23 November 2026

- Reviewed the full 2019 [Arda Ten Years Later](https://www.councilofelrond.org/forum/viewtopic.php?t=3944) discussion. It distinguishes early Arda's Elf-Lords, Arda-specific altered text associated with Virtual Card Set 1 and scenario cubes from the Gandalf Gene approach, which Goblin King describes as using no non-errata card text. Other Hero variants may add later expansions and roadblock hazards.
- Added a provenance rule to keep original ICE printing identity, current official errata and optional Arda/Virtual/custom text separate. This is important for data quality but does not change card eligibility or quantities.
- Reviewed the [April 2019 four-player ARDA Play through](https://www.councilofelrond.org/forum/viewtopic.php?f=37&t=3813). It illustrates drafting and card use but is not a complete list or quantity source.
- Rechecked current community activity, including the [Gen Con 2026 Arda event](https://www.gencon.com/events/303679). It confirms a shared-deck event for 4–18 players on 1 August 2026 and says almost all cards would be official versions rather than Virtuals; no decklist or pool counts are supplied.
- No new eligible original-ICE Hero Arda spreadsheet, complete deck file or card pool was verified. Thorondor's XLS, Jose-san's BGG binary match and a complete BanalityBob export remain outstanding.
- Gandalf Gene remains 699 explicit copies (METW 552, METD 108, MEDM 32, MELE 6, MEBA 1). The 695-copy comparison, two blank quantities and all other reconciliation issues remain unchanged.

See the [23 November research watch](research-watch-2026-11-23.html).


## Latest source-watch result — 24 November 2026

- Found and transcribed ChanSterling's 16 September 2018 [Arda Deck Comments?](https://www.councilofelrond.org/forum/viewtopic.php?f=37&t=3499) Google Sheet: 79 Hero Resource identities / 158 copies.
- Mapped the list to original ICE expansions using the current Council of Elrond card database: METW 52 identities / 111 copies; METD 24 / 40; MEDM 3 / 7. The three MEDM cards are Hero-aligned Resources; MEDM is their expansion, not their alignment.
- Compared with Gandalf Gene: 48 shared identities / 105 Chan copies versus 140 Gene copies; 31 Chan-only identities / 53 copies; 25 shared quantities differ (24 lower, one higher: Gates of Morning 5 versus 3).
- Added a normalized 79-row card comparison CSV and an expansion-summary CSV. The list remains a partial Hero resource component; no hazard list or other Arda piles are exposed. Nothing was merged into Gene.
- Reviewed the Basic Game copy-count guidance and the 2020 community debate about additional duplicates; added a practical large-pile method (four or five stacks, still one shared deck) and two downloadable Arda placemats to the physical deck guide.
- Recorded the Arda Expanded World custom-card ZIP as excluded material and checked the TTS discussion; no public named TTS deck file was found.
- The canonical Gene baseline remains 699 explicit copies (METW 552, METD 108, MEDM 32, MELE 6, MEBA 1). The 695 comparison and two blank quantities remain unresolved.

See [24 November research watch](research-watch-2026-11-24.html) and [Comparison Lists](comparison-lists.html#chansterling--2018-hero-play-deck-component-reviewed-24-november-2026).


## Latest source-watch result — 29 November 2026

- Reviewed the nine-post [Unique Cards in an Arda Deck?](https://www.councilofelrond.org/forum/viewtopic.php?f=37&t=4276) discussion (4–6 July 2020). It adds useful card-quantity design context but no decklist: participants discuss the usual one-copy unique / up-to-three non-unique guidance, the trade-off between more copies and a larger, less varied shared deck, and the possible use of a duplicate unique card when attempting to influence it away. These are community strategy observations, not an official ruling.
- Added the discussion to Sources & Downloads and the physical deck-construction guide. The guide now recommends keeping the published source quantities intact for the first build and recording all quantity tuning as a separate variant.
- Rechecked the Council of Elrond Arda forum index (46 topics). Its newest 2026 topic is a Dream Card Minion Arda list; the 2025 Northern Exposure topic is also a Dream Card Hero-alignment variant. Both are excluded. No new qualifying original-ICE Hero Arda card pool or complete downloadable deck was found.
- Rechecked BGG's 69-file MECCG archive. The Arda deck example remains the known Jose-san XLS candidate; the Arda Revised and Compiled Arda Ruleset files are rules references, not quantity lists.
- Checked the current MeCCG Decks library and Play Online page. The former is a conventional constructed-deck archive, not an Arda pool; the latter documents Mellon support for Arda and local deck/saved-game files, with Cardnum/GCCG import. This is a possible future file-inspection route, not a new public Arda list.
- Thorondor's 2015 no-rares XLS remains listed but its binary attachment is inaccessible from this retrieval environment. Jose-san's original BGG attachment hash and a complete BanalityBob export remain outstanding.
- No card quantities changed. Gandalf Gene remains 699 explicit copies: METW 552, METD 108, MEDM 32, MELE 6 and MEBA 1. The 695-copy community comparison, two blank quantities and four-copy discrepancy remain unresolved.

See the [29 November research watch](research-watch-2026-11-29.html).
