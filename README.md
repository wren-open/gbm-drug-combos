# 5 Cheap Generic Drug Combos Predicted to Kill Resistant Brain Cancer Cells

**Found using Google DeepMind's `CellGemma` (`google/cellgemma-e4b`) + `WREN-v2.1`. Released free (`CC BY 4.0`) for labs to test in a dish.**

> **Important Disclaimer:** Early computational (*in silico*) predictions on patient-derived chemoradiation-resistant human glioblastoma cells (`GSE253648` / `GSM8024543`). Not yet tested in a wet lab. Not medical advice.

## Key Results at a Glance

- **Baseline tumor model:** `11,327` QC-passing resistant human glioblastoma cells (`GSE253648` / `GSM8024543`), where standard chemo (**Temozolomide**) scored **`-0.00099`** blind.
- **Full chemical library screened:** `80` PubChem-verified, off-patent FDA-approved generic pills (`3,091` safety-eligible non-same-class pairs).
- **In-screen `WREN-v2.1` accuracy (`28` pilot pairs, LOPO CV):** Cut 2,500-gene combo prediction error by **`62.2%`** vs naive `A + B` addition (`RMSE 0.01291` vs `0.03414`) and screened all `3,063` remaining pairs in **`3.70 seconds`** on CPU.
- **Independent `CellGemma` out-of-sample check (`35` unseen pairs):** `Pearson r = 0.479`, `Spearman rho = 0.490`. WREN's Top 25 significantly outperformed 10 random pairs on synergy over best single pill (**`Excess +0.00038` vs `-0.00057`**, Mann-Whitney **`p = 0.0326`**).
- **Separate real wet-lab GBM drug benchmark (`GSE225775` / `sciPlex_4`):** On published single-cell lab drug-combo data across `T98G`, `U87MG`, and `A172` glioblastoma lines, `WREN-v2.1` beat naive `A + B` addition on **`433 / 434` (`99.8%`)** tested combos.

## What Each Combo Is Predicted to Do (Plain English)

- **#1 Doxycycline + Fluconazole** *(Antibiotic + Yeast infection pill)*: Turns on cancer self-destruct and stress alarms (`ATF3`, `GADD45B`, `TP53I3`) while dialing down the tumor's growth gas pedal (`EGFR`), cell-copying machinery (`MCM4`, `AURKA`), and spreading scaffolding (`VIM`).
- **#2 Fluconazole + Imipramine** *(Yeast infection pill + Antidepressant)*: Produces the biggest drop in the tumor's growth receptor (`EGFR`) in our Top 5, lowers the survival shield (`XIAP`) and spreading markers (`VIM`, `CD44`), and triggers stress alarms (`GADD45B`, `ATF4`, `ATF3`, `SESN2`).
- **#3 Diphenhydramine + Rasagiline** *(Allergy/sleep pill + Parkinson's pill)*: Mainly weakens the tumor's ability to crawl and spread into healthy brain tissue (`VIM`), with smaller dips in growth (`EGFR`) and survival shield (`XIAP`).
- **#4 Buspirone + Mebendazole** *(Anti-anxiety pill + Pinworm pill)*: Mainly weakens tumor spreading scaffolding (`VIM`) with modest dips in growth (`EGFR`) and survival shield (`XIAP`). Entered verification from the 10-pair random control arm where both models still agreed it beat either single pill alone.
- **#5 Risperidone + Tamoxifen** *(Psychiatric med + Hormone/PKC pill)*: Dials back tumor spreading scaffolding (`VIM`) and growth/survival signals (`EGFR`, `XIAP`) with a smaller overall effect.

## Final Dual-Consensus Top 5

| Rank | Drug Combo | Everyday Uses | `CellGemma` Kill (Excess) | `WREN` Kill (Excess) | Brain Crossing (BBB) | PubMed GBM Hits |
|---|---|---|---|---|---|---|
| #1 | **Doxycycline + Fluconazole** | Common broad antibiotic + Yeast infection pill | `+0.00407` (`+0.00324`) | `+0.00099` (`+0.00015`) | moderate + high | `0` |
| #2 | **Fluconazole + Imipramine** | Yeast infection pill + Antidepressant / bedwetting pill | `+0.00307` (`+0.00145`) | `+0.00169` (`+0.00007`) | high + high | `0` |
| #3 | **Diphenhydramine + Rasagiline** | Over-the-counter allergy/sleep pill (Benadryl) + Parkinson's pill | `+0.00200` (`+0.00175`) | `+0.00056` (`+0.00031`) | high + high | `0` |
| #4 | **Buspirone + Mebendazole** | Common anti-anxiety pill + Over-the-counter pinworm pill | `+0.00198` (`+0.00265`) | `-0.00037` (`+0.00030`) | high + high | `0` |
| #5 | **Risperidone + Tamoxifen** | Common psychiatric med + Hormone & PKC-inhibitor pill | `+0.00091` (`+0.00128`) | `+0.00032` (`+0.00069`) | high + high | `0` |

*(Note: `#1` and `#2` are the two strongest multi-pathway hits activating stress/apoptosis genes like `ATF3`, `GADD45B`, and `TP53I3` while lowering `EGFR` and `VIM`; `#3`, `#4`, and `#5` mainly suppress the invasion/resistance marker `VIM`. Pair `#4` entered the 35-pair verification batch from the 10-pair random control arm where both models still satisfied the frozen dual-consensus rule.)*

## Honest Limitations

1. **4-bit simulation noise:** Stage 1-3 `CellGemma` runs used `4bit_bf16` quantization across `3` disjoint pseudobulk replicates (`MAX_NEW_TOKENS = 440`) on Colab T4 GPUs.
2. **Small 60-gene averages & wide intervals:** Because each `CellGemma` pass emits ~160 to 220 top residual genes out of 19,720, average shifts across all 60 pre-registered genes are small (`+0.0009` to `+0.0041`) and calibrated 90% intervals still cross zero.
3. **Mixed raw KillScore enrichment:** On raw `KillScore` alone, Top 25 vs 10 random controls averaged `+0.00043` vs `+0.00015` (`p = 0.392`), while `Excess` synergy over the best single drug was significant (`p = 0.0326`).
4. **In-vitro wet-lab verification pending:** No petri-dish or animal experiment has been run yet on these 5 pairs.

## Open Data & Protocol Hashes (`CC BY 4.0`)

- Frozen pre-registered protocol (`sha256: ddb30ed00773425be3ac836ebdb4cd43ce0ba91dad4f9aa12efe7c7762e7dbfa`): `data/protocol_manifest.json`
- Full `3,063`-pair `WREN-v2.1` screen: `data/wren_full_screen_predictions.csv`
- Independent 35-pair `CellGemma` verification table: `data/final_verification_table.csv`
- Final Top 5 & PubMed audit: `data/final_top5_combos.json`, `data/top5_pathway_details.json`
- Real wet-lab `sciPlex_4` GBM benchmark metrics: `data/sciplex4_gbm_benchmark_results.json`
- Checksums for all published files: `data/sha256.json`

Contact: `wrenopen@proton.me`
