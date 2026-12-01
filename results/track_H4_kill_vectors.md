# Track H4 — HIV-1 Therapeutic Kill-Vectors & Pan-HIV-1 M (10/10) Chokepoint Atlas (v3.7.0)

## 1. Theorem H5 — Evolutionary Judo Trap (APOBEC3 A-Scar vs. Conjugate Vulnerabilities, n = 36)

| Test | Effect | Two-Sided p |
|---|---:|---:|
| `A_frac_vs_SpCas9_NGG_per_kb` | ρ_S = -0.700 | 2.06e-06 |
| `A_frac_vs_Cas12a_TTTV_per_kb` | ρ_S = +0.556 | 4.30e-04 |
| `A_frac_vs_Cas12a_over_Cas9` | ρ_S = +0.597 | 1.22e-04 |
| `A_frac_vs_CAA_share_of_Gln` | ρ_S = +0.081 | 6.39e-01 |
| `A_frac_vs_TGGA_share_of_TGG` | ρ_S = +0.694 | 2.69e-06 |
| `AG_GG_vs_Cas12a_over_Cas9` | ρ_S = -0.117 | 4.97e-01 |
| `HIV1_M_vs_HTLV_HERV_Cas12a_over_Cas9` | r_rb = -0.120 (0.36 vs 0.37) | 7.68e-01 |

## 2. Theorem H6 — Exact Multi-Gene Lethal Sterilization Thresholds (HIV-1 HXB2)

| Kill Modality | Unique Lethal Sites | Dual-Frame Double-Kills | LD50 | LD99 | 3-Log Steril (LD99.9) | S(ε=1%) | S(ε=5%) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **APOBEC3G** | 117 | 0 | 0.59% | 3.86% | 5.73% | 3.09e-01 | 2.48e-03 |
| **APOBEC3F_TGG_A** | 38 | 0 | 1.81% | 11.41% | 16.62% | 6.83e-01 | 1.42e-01 |
| **Vif_Blockade_A3GF** | 155 | 0 | 0.45% | 2.93% | 4.36% | 2.11e-01 | 3.52e-04 |
| **CBE_C_to_T** | 194 | 0 | 0.36% | 2.35% | 3.50% | 1.42e-01 | 4.77e-05 |
| **Molnupiravir_CT_GA** | 374 | 0 | 0.19% | 1.22% | 1.83% | 2.33e-02 | 4.66e-09 |
| **Dual_Strike_VifBlock_plus_CBE** | 349 | 0 | 0.20% | 1.31% | 1.96% | 3.00e-02 | 1.68e-08 |

## 3. Pan-HIV-1 Group M 10/10 Subtypes Ultra-Conserved Kill Islands (10 islands)

| HXB2 Coords | Len | Gene(s) | Frame Depth | A3G Stops | A3F Stops | CBE Stops | Cas9 PAMs | Cas12a PAMs | Sequence (5'→3') |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| `4582..4604` | 23 | **pol+vif** | 2 | 1 | 0 | 2 | 2 | 1 | `GGATTATGGAAAACAGATGGCAG` |
| `4499..4521` | 23 | **pol** | 1 | 1 | 1 | 0 | 5 | 1 | `CTCTGGAAAGGTGAAGGGGCAGT` |
| `1921..1941` | 21 | **pol** | 1 | 1 | 1 | 0 | 3 | 2 | `ATGGAAACCAAAAATGATAGG` |
| `1620..1641` | 22 | **gag+pol** | 2 | 0 | 0 | 1 | 3 | 1 | `AGACAGGCTAATTTTTTAGGGA` |
| `3719..3738` | 20 | **pol** | 1 | 0 | 0 | 1 | 2 | 1 | `ATTGGAGGAAATGAACAAGT` |
| `8610..8635` | 26 | **nef** | 1 | 0 | 0 | 0 | 6 | 3 | `TTTTTAAAAGAAAAGGGGGGACTGGA` |
| `4327..4346` | 20 | **pol** | 1 | 0 | 0 | 0 | 5 | 3 | `TTTTAAAAGAAAAGGGGGGA` |
| `307..353` | 47 | **gag** | 1 | 0 | 0 | 0 | 5 | 1 | `TTTGACTAGCGGAGGCTAGAAGGAGAGAGATGGGTGCGAGAGCGTCA` |
| `1874..1902` | 29 | **pol** | 1 | 0 | 0 | 0 | 1 | 0 | `ACAGGAGCAGATGATACAGTATTAGAAGA` |
| `1363..1384` | 22 | **gag** | 1 | 0 | 0 | 0 | 0 | 1 | `TAGAAGAAATGATGACAGCATG` |

## 4. Theorem H7 — Exact Synonymous Escape Floor (Irreducible Trp + Gln Kill-Switches)

> Escapable Arg `CGA` depletion: **15/197 (7.61%)** vs uniform null `16.67%`. Dual-Impact (`STOP` in Frame 1 + `Missense` in overlapping Frame 2): `APOBEC3G = 15`, `CBE = 17`, `Dual-Strike = 39`. **Theorem H7b Dipeptide Lock:** `TGG|G (W-ADEGV) = 27`, `TGG|A (W-IMTNK) = 27`, `W-R ZAP/A3F Frustrated = 8`, `W-S Escapable = 5`.

| Modality | Native Sites | Zero-Escape Floor | Locked % | Native LD99.9 | Worst-Case Escape LD99.9 |
|---|---:|---:|---:|---:|---:|
| **APOBEC3G_Trp_plus_W_G_lock** | 117 | 117 | 100.0% | 5.73% | **5.73%** |
| **APOBEC3F_W_A_dipep_lock** | 38 | 27 | 71.1% | 16.62% | **22.57%** |
| **Vif_Blockade_exact_lock** | 155 | 144 | 92.9% | 4.36% | **4.68%** |
| **CBE_Gln_only** | 194 | 179 | 92.3% | 3.50% | **3.79%** |
| **Dual_Strike_exact_lock** | 349 | 323 | 92.6% | 1.96% | **2.12%** |
| **Molnupiravir_2xTrp_plus_Gln** | 374 | 359 | 96.0% | 1.83% | **1.91%** |

