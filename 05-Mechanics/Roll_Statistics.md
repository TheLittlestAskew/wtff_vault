# Roll Statistics — Where the Flowers Forget

> Roll trends and stats across sessions, from the D&D Beyond roll archive (Supabase view `wtff_session_rolls`, project `Rectrix_Caedere`).

**Status:** live. 62 digital rolls archived through S10 (S01–S07 pulled 2026-10-11; S08 added 2026-10-19; S10 added 2026-12-13 from the pre-fetched file; S09 still pending). Only rolls made on D&D Beyond's dice roller are counted; physical dice never reach the archive, so these numbers cover a small part of the table. Each session note's **DDB Roll Archive** table has the roll-by-roll detail.

## Per-Character Totals
Avg d20 uses the die kept (the higher die on advantage), before modifiers.

| Character | Total Rolls | Avg d20 | Nat 20s | Nat 1s |
|---|---|---|---|---|
| [[Isla 'Bruin' Kaplan\|Bruin]] | 50 | 10.6 (38 d20s) | 4 | 1 |
| [[Artie (Art) Veyr\|Artie]] | 4 | 3.8 (4 d20s) | 0 | 0 |
| [[Eliza Duskbloom\|Eliza]] | 4 | — (0 d20s) | 0 | 0 |
| [[BE-BO (Botanical Energy Balance Operator)\|Bebo]] | 1 | 6.0 (1 d20) | 0 | 0 |
| [[Zarna Morganach\|Zarna]] | 2 | 1.5 (2 d20s) | 0 | 1 |
| [[Tobias Wolfe\|Tobias]] | 1 | 16.0 (1 d20) | 0 | 0 |

## Per-Session Roll Counts
| Session | Date | DDB Rolls | Who rolled on DDB |
|---|---|---|---|
| S01 | 2026-06-14 | 3 | Bruin |
| S02 | 2026-06-28 | 7 | Artie, Bruin, Eliza |
| S03 | 2026-07-12 | 5 | Bruin, Eliza |
| S04 | 2026-07-26 | 20 | Bruin, Bebo, Eliza |
| S05 | 2026-08-09 | 14 | Bruin |
| S07 | 2026-09-20 | 3 | Bruin |
| S08 | 2026-10-18 | 3 | Bruin, Zarna |
| S09 | 2026-11-15 | ⚠️ pending (archive not checked) | ⚠️ pending |
| S10 | 2026-11-29 | 7 | Bruin (5), Zarna (1), Tobias (1) |

**S09:** the watcher's pre-fetch of `wtff_session_rolls` for 2026-11-15 **failed** (`"ok": false`, `"error": "fetch failed"`, 2026-11-16T03:56Z), so the session note has no DDB Roll Archive table and **per-character totals above are unchanged**. The note logs 86 transcript roll events (all `physical/verbal`). Re-run the fetch, add the table to the note, then update this file. New PC [[Emren]] has no row yet.

S00 (OOC) and S06 (no recording) have no archived rolls. **S08:** 3 archived rolls (Zarna's Maul 7 on a 2; Bruin's Insight 16; Bruin's advantage Athletics 26 on a nat 20) against 17 transcript roll events in the session note; Zarna's first DDB roll. Bruin's average is recomputed from the stored 10.3 over 32 dice, so it is accurate to ±0.05.

**S10:** 7 archived rolls (`_pipeline/S10/ddb_rolls.json`, `"ok": true`, fetched 2026-12-14T01:37Z) against 38 roll events in the session note. Bruin: Perception 15 (die 14), 5 (die 4), 3 (die 2), the hot-spring d12 (1; not a d20, so counted in Total Rolls only) and Nature 22 (natural 20). Zarna: Perception natural 1. Tobias: an archive-only "dex" check, 20 (die 16), with no Dex check called on air (F30; likely a stray click, still counted). Bruin's average is carried forward from the stored 10.7 over 34 dice, so it is accurate to about ±0.05. **Correction:** the Zarna row also counts her S08 Maul attack (die 2), which was in the S08 per-session count but had been left out of the per-character totals. Tobias's first DDB roll.
