# HIV & Lentivirus Klein $V_4$ Codon-Torus Project — Master Report (v3.7.0)

> **Standalone Zero-RNG Run** · `2026-12-01T07:30:31Z` · `script_sha256 = d9123b945a47d095` · Algebraic Self-Tests: `65/65 PASS` · Live HIV-1 HXB2 Check: `6/6 PASS`.

## Generated Project Artifacts (All Inside One Project Folder)
- `data/hiv_ncbi_manifest.json` — Frozen 36-genome vector-free NCBI manifest
- `data/ncbi_cache/` — Verified FASTA `.fna.gz` genomes & HXB2 GenBank feature table
- `results/track_H1_lentivirus_atlas.{json,md}` — 36-genome + clade-pooled ledger & unbiased Theorem H4
- `results/track_H2_hxb2_microscope.{json,md}` — 9-gene HIV-1 microscope, overlaps & 5'→3' scan
- `results/track_H3_lethal_mutagenesis.{json,md}` — Exact degree-6 lethal mutagenesis curves
- `results/track_H4_kill_vectors.{json,md}` — Theorems H5/H6-NoGo/H7/H8, Pan-HIV-1 M 10/10 islands & excision cocktail
- `results/track_H5_latent_radar.{json,md}` — Out-of-sample & adversarial blind chiral radar on real 185-kb Human RB1
- `results/track_H6_vaccine_design.{json,md}` — Pan-HIV-1 M 10/10 CTL 9-mers & Theorems H9/H9c Viterbi mRNA
- `results/track_H6_raw_cds_prototypes.fasta` — Intermediate Track H6 CDS-only encoding benchmarks (use `vaccine_blueprint/` for full IVT/mRNA)
- `results/track_H7_stages_and_age.{json,md}` — Clinical stages, LTR aging clock & Theorem H10 immunosenescence
- `results/track_H8_human_24chr.{json,md}` — All 24 Human T2T-CHM13v2.0 chromosomes impedance & 24-chr blind radar
- `results/track_H9_vaccine_blueprint.{json,md}` — Theorems V1–V5, Pareto sweep & complete *in silico* mRNA blueprint QC
- `results/track_H10_full_human_3Gb.{json,md}` — Full 3.12-Gb Human T2T-CHM13v2.0 (6.23-Gb dsDNA) & 130,857-protein proteome audit
- `results/track_H11_integration_mimicry_and_asp.{json,md}` — LTR promoters, 12-nt Perez resonance, mirror ASP, ribosome programmer, Congo 3-piece chimera & 53-genome 4-lock Fisher audit
- `results/vaccine_blueprint/` — Complete GenBank `.gb`, IVT DNA `.fasta`, mature mRNA `.fasta`, epitope `.tsv` & 6.23-Gb safe CRISPR guides `.tsv`
- `results/HIV_TORUS_FULL_LOG.txt` — Unified full-run terminal log in a single file
- `results/verification_receipt.json` — Complete cryptographic SHA-256 receipt & parameter provenance ledger


---

# Track H1 — HIV, SIV, Lentivirus & HERV-K Klein $V_4$ Atlas (v3.7.0, Zero-RNG)

> `2026-12-01T07:08:38Z` · `36` Vector-Free NCBI Genomes · `zero_rng = true` · `p = 0`.

## 1. Clade-Pooled Zero-Censoring Klein $V_4$ Ledger

| Clade | n | Pairs N | A % | GC % | CpG O/E | AG/GG | PR2-ok % | 3600-D % | I_nonbr | cos(M2) vs HIV-1 M | cos(W_--) vs HIV-1 M |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **hiv1_M** | 10 | 92,321 | 35.9% | 41.9% | 0.203 | 0.99 | 55.0% | 60.2% | 0.0912 | +1.000 | +1.000 |
| **hiv1_ONP** | 3 | 28,469 | 34.9% | 42.8% | 0.193 | 1.01 | 61.7% | 44.5% | 0.0474 | +0.453 | +0.541 |
| **siv_ape** | 4 | 37,462 | 34.9% | 42.6% | 0.201 | 1.01 | 61.2% | 35.5% | 0.0404 | +0.486 | +0.612 |
| **hiv2_smm** | 4 | 40,838 | 33.8% | 44.7% | 0.296 | 1.02 | 60.2% | 50.0% | 0.0681 | +0.124 | +0.335 |
| **siv_monkey** | 5 | 47,174 | 33.8% | 43.7% | 0.279 | 1.05 | 61.6% | 30.4% | 0.0288 | +0.261 | +0.412 |
| **lenti_nonprimate** | 5 | 44,681 | 36.2% | 40.6% | 0.341 | 0.89 | 70.4% | 24.4% | 0.0204 | +0.097 | +0.277 |
| **retro_ctrl** | 3 | 30,686 | 27.7% | 47.1% | 0.486 | 0.87 | 82.3% | 35.8% | 0.0358 | +0.073 | +0.052 |
| **herv_fossil** | 2 | 18,925 | 32.2% | 41.8% | 0.326 | 0.91 | 54.8% | 65.0% | 0.1471 | +0.170 | +0.050 |

## 2. Theorem H4 — Unbiased Midpoint Operator-Basis Projections

| Jump | R²(W_--) | cos(W_--, A3G) | cos(W_--, A3F) | cos(W_--, ADAR1) | R²(W_+-) | cos(W_+-, A3G) | cos(W_+-, A3F) | cos(W_+-, ADAR1) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **SIVcpzPtt -> HIV-1 M (HXB2)** | 0.5% | +0.041 | -0.038 | +0.041 | 0.6% | -0.012 | -0.042 | +0.064 |
| **SIVcpzPtt -> HIV-1 M (Sub C)** | 0.2% | -0.037 | -0.001 | -0.016 | 0.8% | -0.074 | -0.009 | +0.028 |
| **SIVgor -> HIV-1 Group O** | 0.6% | +0.030 | +0.068 | +0.024 | 1.6% | +0.110 | +0.046 | +0.000 |
| **SIVgor -> HIV-1 Group P** | 0.3% | -0.037 | -0.035 | -0.030 | 3.2% | -0.004 | -0.125 | +0.175 |
| **SIVsmm -> HIV-2 Group A** | 0.5% | -0.031 | +0.056 | -0.042 | 2.9% | +0.091 | +0.093 | -0.160 |
| **SIVsmm -> SIVmac239** | 1.9% | -0.096 | +0.009 | +0.042 | 0.7% | -0.071 | -0.010 | +0.054 |
| **HIV-1 M -> Fossil HERV-K113** | 2.3% | -0.003 | +0.147 | -0.021 | 5.2% | -0.074 | +0.121 | +0.017 |
| **POOLED SIV_ape -> HIV-1 M (10g)** | 1.5% | -0.022 | -0.063 | -0.081 | 1.6% | +0.039 | +0.070 | -0.123 |
| **POOLED SIV_monkey -> HIV-1 M (10g)** | 6.0% | -0.077 | -0.113 | -0.187 | 10.2% | +0.053 | +0.138 | -0.298 |
| **POOLED HIV-1 M -> HERV-K Fossil** | 4.1% | -0.037 | +0.066 | -0.162 | 5.6% | -0.052 | +0.104 | -0.005 |

## 3. All 36 Individual Vector-Free Genomes

| Genome | Clade | Acc | Len | A % | CpG O/E | AG/GG | PR2-ok % | cos(W_--, HXB2) | SHA-256 (12) |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| **HIV1_M_B_HXB2** | `hiv1_M` | `NC_001802.1` | 9,181 | 35.6% | 0.21 | 1.06 | 61.7% | +1.000 | `ebd09bd80c69` |
| **HIV1_M_B_LAI** | `hiv1_M` | `K02013.1` | 9,229 | 35.6% | 0.20 | 1.04 | 56.6% | +0.958 | `2fc633aab67c` |
| **HIV1_M_A1** | `hiv1_M` | `AB253429.1` | 9,690 | 35.5% | 0.20 | 0.97 | 62.3% | +0.511 | `f43543297fa6` |
| **HIV1_M_C** | `hiv1_M` | `U46016.1` | 9,031 | 36.2% | 0.20 | 0.97 | 73.5% | +0.549 | `1f4c1ba1598e` |
| **HIV1_M_D** | `hiv1_M` | `K03454.1` | 9,176 | 36.3% | 0.21 | 1.00 | 68.8% | +0.680 | `59293f960c81` |
| **HIV1_M_F1** | `hiv1_M` | `AF077336.1` | 8,903 | 35.9% | 0.21 | 0.94 | 63.7% | +0.528 | `a2387a323492` |
| **HIV1_M_G** | `hiv1_M` | `AF084936.1` | 9,707 | 35.6% | 0.19 | 1.00 | 55.2% | +0.538 | `0d3346988d32` |
| **HIV1_M_H** | `hiv1_M` | `AF190127.1` | 9,056 | 36.4% | 0.19 | 0.98 | 66.2% | +0.546 | `cefc453f465f` |
| **HIV1_M_CRF01_AE** | `hiv1_M` | `U54771.1` | 9,203 | 36.2% | 0.22 | 1.00 | 71.6% | +0.490 | `0d2821875d7b` |
| **HIV1_M_CRF02_AG** | `hiv1_M` | `L39106.1` | 9,201 | 35.9% | 0.21 | 0.99 | 66.9% | +0.546 | `386051e20194` |
| **HIV1_O_ANT70** | `hiv1_ONP` | `L20587.1` | 9,754 | 35.2% | 0.21 | 0.96 | 74.0% | +0.229 | `12ed9713f4eb` |
| **HIV1_N_YBF30** | `hiv1_ONP` | `AJ006022.1` | 9,182 | 35.6% | 0.19 | 1.03 | 74.9% | +0.389 | `5c41543b6c7e` |
| **HIV1_P_RBF168** | `hiv1_ONP` | `GU111555.1` | 9,869 | 34.0% | 0.18 | 1.03 | 54.3% | +0.365 | `3eb03aa0820d` |
| **SIVcpz_Ptt_MB66** | `siv_ape` | `DQ373063.1` | 9,281 | 35.9% | 0.20 | 1.03 | 68.5% | +0.407 | `f2934c257964` |
| **SIVcpz_Ptt_GAB1** | `siv_ape` | `X52154.1` | 9,811 | 34.2% | 0.21 | 1.00 | 60.1% | +0.347 | `8a5500f221ce` |
| **SIVcpz_Pts_TAN1** | `siv_ape` | `AF447763.1` | 9,326 | 35.1% | 0.20 | 1.00 | 78.9% | +0.270 | `daa9656a61e9` |
| **SIVgor_CP684** | `siv_ape` | `FJ424871.1` | 9,143 | 34.7% | 0.20 | 1.00 | 76.6% | +0.291 | `c9b680be3d40` |
| **HIV2_A_BEN** | `hiv2_smm` | `NC_001722.1` | 10,359 | 33.8% | 0.32 | 1.05 | 58.0% | +0.177 | `4b66331a085e` |
| **HIV2_B_EHO** | `hiv2_smm` | `U27200.1` | 10,351 | 33.8% | 0.31 | 1.00 | 63.5% | +0.163 | `94e1b2cc0957` |
| **SIVsmm_SL92b** | `hiv2_smm` | `AF334679.1` | 9,613 | 33.8% | 0.30 | 1.04 | 66.2% | +0.191 | `10f74f469131` |
| **SIVmac239** | `hiv2_smm` | `M33262.1` | 10,535 | 33.6% | 0.25 | 1.00 | 58.4% | +0.187 | `3f411efdfbd6` |
| **SIVagm_ver** | `siv_monkey` | `NC_001549.1` | 9,623 | 33.7% | 0.34 | 0.97 | 46.4% | +0.166 | `22fbc51d621a` |
| **SIVagm_sab1** | `siv_monkey` | `U04005.1` | 10,036 | 32.8% | 0.24 | 1.08 | 62.8% | +0.260 | `d1b7dfc81422` |
| **SIVmnd1_GB1** | `siv_monkey` | `M27470.1` | 9,215 | 36.1% | 0.15 | 1.12 | 51.1% | +0.186 | `a36a7b57ca9b` |
| **SIVsyk173** | `siv_monkey` | `L06042.1` | 9,597 | 33.1% | 0.35 | 0.94 | 58.2% | +0.167 | `a80bbfd760b8` |
| **SIVcol_CGU1** | `siv_monkey` | `AF301156.1` | 8,728 | 33.4% | 0.28 | 1.16 | 66.6% | +0.151 | `2ef8522e9fe4` |
| **FIV_Petaluma** | `lenti_nonprimate` | `NC_001482.1` | 9,474 | 37.7% | 0.30 | 0.95 | 72.9% | +0.157 | `2b24ce9a0bed` |
| **BIV_R29** | `lenti_nonprimate` | `NC_001413.1` | 8,482 | 31.8% | 0.40 | 0.94 | 70.1% | +0.067 | `00358ee698dc` |
| **EIAV** | `lenti_nonprimate` | `NC_001450.1` | 8,359 | 35.5% | 0.27 | 0.79 | 78.9% | +0.108 | `20df30af7534` |
| **Visna_Maedi** | `lenti_nonprimate` | `NC_001452.1` | 9,202 | 37.2% | 0.39 | 0.88 | 60.8% | +0.073 | `25ce2cf76cbb` |
| **CAEV** | `lenti_nonprimate` | `NC_001463.1` | 9,189 | 38.2% | 0.31 | 0.92 | 70.5% | +0.163 | `2c2fea47f7b3` |
| **HTLV1** | `retro_ctrl` | `NC_001436.1` | 8,507 | 23.2% | 0.58 | 0.94 | 71.4% | +0.013 | `4bf7ce91a76f` |
| **HTLV2** | `retro_ctrl` | `NC_001488.1` | 8,952 | 24.2% | 0.56 | 0.73 | 89.2% | +0.013 | `9935da1d7a5c` |
| **PFV_Foamy** | `retro_ctrl` | `NC_001736.1` | 13,242 | 33.0% | 0.31 | 0.94 | 68.3% | +0.093 | `dbc6489f69b5` |
| **HERV_K113** | `herv_fossil` | `AY037928.1` | 9,472 | 32.2% | 0.33 | 0.91 | 67.2% | +0.030 | `7d726aecd14a` |
| **HERV_K115** | `herv_fossil` | `AY037929.1` | 9,463 | 32.3% | 0.33 | 0.90 | 56.9% | +0.042 | `8f09164ea518` |



---

# Track H2 — Intra-Genome HIV-1 HXB2 Toric Microscope (v3.7.0, Zero-RNG)

## 1. All 9 Canonical HIV-1 Genes (`NC_001802.1`)

| Gene | Len (bp) | A % | GC % | CpG O/E | GG O/E | AG/GG | PR2-ok % | Ω_cond | TGG Traps | TGG/100 | Barrier/(705/256) | Anti-Stop % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **gag** | 1,503 | 36.9% | 44.0% | 0.208 | 1.198 | 1.08 | 52.2% | 0.0794 | 9 | 1.80 | 0.9697 | 9.31% |
| **pol** | 3,006 | 39.0% | 39.3% | 0.088 | 1.268 | 0.97 | 55.4% | 0.0925 | 29 | 2.89 | 0.9650 | 7.58% |
| **vif** | 579 | 36.1% | 42.0% | 0.040 | 1.275 | 0.97 | 53.0% | 0.0636 | 8 | 4.15 | 0.9695 | 11.69% |
| **vpr** | 291 | 32.6% | 45.4% | 0.209 | 1.174 | 1.15 | 53.7% | n/a | 3 | 3.09 | 0.9846 | 6.59% |
| **tat** | 261 | 31.4% | 48.7% | 0.396 | 0.927 | 1.77 | 50.6% | n/a | 1 | 1.15 | 0.9858 | 8.28% |
| **rev** | 351 | 29.9% | 51.3% | 0.573 | 1.057 | 1.26 | 48.1% | 0.0585 | 1 | 0.85 | 0.9485 | 9.52% |
| **vpu** | 249 | 38.6% | 37.8% | 0.000 | 0.939 | 1.31 | 50.7% | n/a | 2 | 2.41 | 0.8732 | 7.48% |
| **env** | 2,571 | 34.7% | 41.1% | 0.247 | 1.145 | 0.97 | 51.1% | 0.0999 | 31 | 3.62 | 0.9470 | 9.39% |
| **nef** | 621 | 30.6% | 49.4% | 0.188 | 1.012 | 1.35 | 50.7% | 0.1022 | 6 | 2.90 | 0.9501 | 7.94% |



---

# Track H3 — Exact Degree-6 Lethal Mutagenesis on HIV-1 HXB2 (v3.7.0, Zero-RNG)

> Total in-frame `TGG` (Trp → Amber Stop) kill-switches across all 9 genes: **90**.

| Operator | ‖J_--‖²×10⁴ | ‖H_--‖²×10⁴ | cos(J_--, H_--) | PR2(0) | PR2(5%) | PR2(25%) | PR2(100%) |
|---|---:|---:|---:|---:|---:|---:|---:|
| `APOBEC3G_GG_to_AG` | 0.448 | 1.929 | -0.508 | 52.7% | 52.6% | 51.9% | 47.8% |
| `APOBEC3F_GA_to_AA` | 0.433 | 0.522 | -0.360 | 52.7% | 53.1% | 55.0% | 57.0% |
| `APOBEC3GF_GR_to_AR` | 0.930 | 5.294 | -0.588 | 52.7% | 53.1% | 54.6% | 53.0% |
| `ADAR1_HA_to_HG` | 1.645 | 12.606 | -0.699 | 52.7% | 52.3% | 51.1% | 51.2% |
| `ZAP_CpG_sym` | 0.077 | 0.272 | -0.760 | 52.7% | 52.8% | 53.3% | 53.3% |



---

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



---

# Track H5 — Alignment-Free Latent HIV-1 Provirus Chiral Radar on Real Human DNA (v3.7.0)

> Real human chromosomal host: `NG_009009.1` (`RB1`, chr13, 185,144 bp, SHA-256 `bcaa911dd956`).

| Scenario | Insert Span (bp) | Detected Peak | Hit Inside? | Peak/Flank ‖W_--‖² | Signed Polarity Z | Insert Integral (×10⁴) | Strand |
|---|---:|---:|:---:|---:|---:|---:|:---:|
| **real_Human_RB1_plus** | `92,572..101,753` | 94,000 | YES | 1.08× | **+14.0σ** | +907.6 | `+` |
| **real_Human_RB1_minus** | `92,572..101,753` | 100,500 | YES | 1.11× | **-13.7σ** | -905.4 | `-` |
| **real_Human_RB1_hh** | `92,572..110,934` | 94,000 | YES | 1.08× | **+13.8σ** | +18.3 | `+` |
| **OOS_RB1_SubC_plus** | `92,572..101,603` | 94,000 | YES | 1.04× | **+8.0σ** | +481.0 | `+` |
| **OOS_RB1_SubC_minus** | `92,572..101,603` | 100,500 | YES | 1.02× | **-7.9σ** | -487.4 | `-` |
| **OOS_RB1_SubA1_plus** | `92,572..102,262` | 94,500 | YES | 1.01× | **+8.4σ** | +498.5 | `+` |
| **OOS_RB1_GroupO_plus** | `92,572..102,326` | 95,000 | YES | 1.15× | **+5.2σ** | +224.7 | `+` |
| **OOS_RB1_SubC_Hyper15** | `92,572..101,603` | 94,500 | YES | 1.11× | **+7.6σ** | +444.5 | `+` |
| **NEG_RB1_HERV_K113** | `92,572..102,044` | 96,500 | YES | 1.08× | **+3.0σ** | +49.8 | `+` |
| **NEG_RB1_HTLV1** | `92,572..101,079` | 131,500 | NO | 1.03× | **+2.8σ** | +10.6 | `+` |
| **NEG_RB1_Clean_NULL** | `92,572..92,572` | 123,000 | NO | 1.04× | **+3.0σ** | +0.0 | `+` |
| **pr2_null_flank_plus** | `49,500..58,681` | 51,000 | YES | 2.05× | **+30.9σ** | +940.2 | `+` |
| **pr2_null_flank_minus** | `49,500..58,681` | 53,000 | YES | 1.90× | **-29.6σ** | -935.9 | `-` |



---

# Track H6 — Toric Vaccine Optimizer: Pan-HIV-1 M 10/10 CTL Epitopes & Theorem H9 Viterbi mRNA (v3.7.0)

## 1. Alignment-Free Pan-HIV-1 Group M (10/10 Subtypes) Conserved MHC-I 9-mer CTL Epitopes

| Gene | Length (aa) | 10/10 Conserved 9-mers | Conserved % | Merged Vaccine Domains |
|---|---:|---:|---:|---:|
| **gag** | 500 | 23 | 4.7% | 7 |
| **pol** | 1001 | 119 | 12.0% | 24 |
| **vif** | 192 | 2 | 1.1% | 1 |
| **vpr** | 96 | 0 | 0.0% | 0 |
| **tat** | 86 | 0 | 0.0% | 0 |
| **rev** | 116 | 1 | 0.9% | 1 |
| **vpu** | 82 | 2 | 2.7% | 1 |
| **env** | 856 | 9 | 1.1% | 4 |
| **nef** | 206 | 0 | 0.0% | 0 |

## 2. Theorems H9 & H9c — Exact Zero-RNG Viterbi Toric mRNA Vaccine Optimization (100.00% Identical Protein)

| Construct & Encoding | GC % | U % | CpG # | TTTT # | Hom4 # | CpG O/E | Human CAI | Anti-Stops | PR2-ok % |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **HIV1_Gag_500aa** (`Native_HIV1`) | 44.1% | 19.1% | **15** | **8** | **50** | 0.208 | 0.703 | 31 | 52.1% |
| **HIV1_Gag_500aa** (`naive_max_human`) | 63.6% | 10.3% | **73** | **0** | **38** | 0.482 | 1.000 | 0 | 53.3% |
| **HIV1_Gag_500aa** (`toric_zap_stealth`) | 58.7% | 11.6% | **0** | **0** | **29** | 0.000 | 0.942 | 0 | 52.2% |
| **HIV1_Gag_500aa** (`toric_zap_polyU_shield`) | 57.5% | 11.6% | **0** | **0** | **0** | 0.000 | 0.934 | 0 | 53.2% |
| **HIV1_Vif_192aa** (`Native_HIV1`) | 42.0% | 21.9% | **1** | **3** | **15** | 0.040 | 0.695 | 12 | 52.7% |
| **HIV1_Vif_192aa** (`naive_max_human`) | 61.6% | 12.0% | **23** | **0** | **15** | 0.422 | 1.000 | 0 | 53.0% |
| **HIV1_Vif_192aa** (`toric_zap_stealth`) | 57.6% | 13.9% | **0** | **0** | **14** | 0.000 | 0.951 | 0 | 53.3% |
| **HIV1_Vif_192aa** (`toric_zap_polyU_shield`) | 56.2% | 13.9% | **0** | **0** | **1** | 0.000 | 0.944 | 0 | 51.9% |
| **Pan_HIV1M_GagPolVif_Mosaic** (`naive_max_human`) | 73.9% | 9.5% | **151** | **0** | **88** | 0.668 | 1.000 | 0 | 51.7% |
| **Pan_HIV1M_GagPolVif_Mosaic** (`toric_zap_stealth`) | 64.8% | 10.9% | **0** | **0** | **15** | 0.000 | 0.923 | 0 | 55.4% |
| **Pan_HIV1M_GagPolVif_Mosaic** (`toric_zap_polyU_shield`) | 64.1% | 10.9% | **0** | **0** | **0** | 0.000 | 0.919 | 0 | 56.8% |

## 3. Top 12 Pan-HIV-1 M (10/10 Subtypes) Zero-Escape MHC-I 9-mer CTL Epitopes

| Gene | HXB2 Span | Epitope (9-mer) | Frame Depth | Locked W/Q |
|---|---|---|---:|---:|
| **pol** | `3311..3337` | `WQATWIPEW` | 1 | 4 |
| **pol** | `3314..3340` | `QATWIPEWE` | 1 | 3 |
| **gag** | `720..746` | `SQNYPIVQN` | 1 | 2 |
| **gag** | `906..932` | `VGGHQAAMQ` | 1 | 2 |
| **gag** | `909..935` | `GGHQAAMQM` | 1 | 2 |
| **gag** | `912..938` | `GHQAAMQML` | 1 | 2 |
| **gag** | `915..941` | `HQAAMQMLK` | 1 | 2 |
| **pol** | `2159..2185` | `KQWPLTEEK` | 1 | 2 |
| **pol** | `2162..2188` | `QWPLTEEKI` | 1 | 2 |
| **pol** | `2333..2359` | `LNKRTQDFW` | 1 | 2 |
| **pol** | `2336..2362` | `NKRTQDFWE` | 1 | 2 |
| **pol** | `2339..2365` | `KRTQDFWEV` | 1 | 2 |



---

# Track H7 — HIV-1 Clinical Stages & Host-Age Toric Coupling (v3.7.0)

> **Host-Age Epigenetic Latency Lock:** HIV-1 LTR `CpG O/E = 0.483` vs Coding Body `CpG O/E = 0.173` (**2.79×** promoter methylation target enrichment).

## 1. Theorem H10 — Immunosenescence Nonlinear Escape Amplification (2× Host Dose Drop)

| Kill Modality | Sites N | Young Dose (LD99.9) | Old Dose (0.5×) | Young S(ε) | Old S(ε/2) | Viral Escape Amplification | Elasticity η |
|---|---:|---:|---:|---:|---:|---:|---:|
| **APOBEC3G** | 117 | 5.73% | 2.87% | 1.00e-03 | 3.33e-02 | **33.3×** | -7.12 |
| **Vif_Blockade_A3GF** | 155 | 4.36% | 2.18% | 1.00e-03 | 3.29e-02 | **32.9×** | -7.06 |
| **CBE_C_to_T** | 194 | 3.50% | 1.75% | 1.00e-03 | 3.26e-02 | **32.6×** | -7.03 |
| **Dual_Strike_VifBlock_plus_CBE** | 349 | 1.96% | 0.98% | 1.00e-03 | 3.22e-02 | **32.2×** | -6.98 |

> **Theorem H10b Fixed-Dose Age-65+ Rescue (ε = 2.0%):** `S(APOBEC3G) = 9.41e-02` (FAIL) → `S(Vif-Block) = 4.37e-02` → `S(CBE) = 1.99e-02` → **`S(Dual-Strike) = 8.67e-04`** (**108.5×** survival reduction; restores 3-log sterilization).

## 2. Live NCBI Clinical-Stage HIV-1 Cohort

| Clinical Stage | n | Median A % | Median CpG O/E | Median GG O/E | Median TGG/kb | Median PR2-ok % |
|---|---:|---:|---:|---:|---:|---:|
| **Stage1_Acute_TF** | 5 | 36.4% | 0.184 | 1.229 | 21.10 | 53.6% |
| **Stage2_Controller_LTNP** | 4 | 35.7% | 0.209 | 1.197 | 21.75 | 51.1% |
| **Stage3_Hypermutated_Reservoir** | 5 | 38.5% | 0.207 | 1.007 | 10.75 | 51.9% |



---

# Track H8 — Complete 24-Chromosome Human T2T-CHM13v2.0 HIV-1 Impedance & Blind Radar Atlas (v3.7.0)

> Mode: `FULL_3.12Gb_NPZ (human_t2t_euch_ref_v2_8.npz) + 24x250kb Live Radar` · **24/24 Human Chromosomes (`chr1`–`chrY`)** · Blind Out-of-Sample Subtype C Detection: **24/24 HITs**, `AUC(SubC vs HERV-K) = 1.0000` (`p = 6.20e-14`).

| Chr | GC % | CpG O/E | PR2-ok % | 3600-D % | cos(HIV-1 M) | cos_M2(HIV-1 M) | cos(HTLV-1) | cos(HERV-K) | OOS SubC Z | HERV-K Z | Clean Null Z |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **chr1** | 41.8% | 0.233 | 100.00% | 39.4% | +0.306 | -0.020 | +0.270 | +0.298 | **8.8σ** (HIT) | 2.8σ | 3.4σ |
| **chr2** | 40.2% | 0.222 | 100.00% | 34.6% | +0.328 | -0.018 | +0.276 | +0.304 | **8.2σ** (HIT) | 2.8σ | 3.0σ |
| **chr3** | 39.6% | 0.208 | 100.00% | 34.2% | +0.330 | -0.022 | +0.276 | +0.306 | **7.2σ** (HIT) | 2.2σ | 3.9σ |
| **chr4** | 38.1% | 0.210 | 100.00% | 34.0% | +0.331 | -0.026 | +0.270 | +0.299 | **7.5σ** (HIT) | 2.6σ | 2.6σ |
| **chr5** | 39.4% | 0.213 | 100.00% | 33.8% | +0.332 | -0.023 | +0.275 | +0.306 | **8.1σ** (HIT) | 2.8σ | 3.6σ |
| **chr6** | 39.5% | 0.222 | 100.00% | 34.9% | +0.327 | -0.021 | +0.274 | +0.302 | **6.8σ** (HIT) | 2.3σ | 2.7σ |
| **chr7** | 40.5% | 0.237 | 100.00% | 37.7% | +0.316 | -0.020 | +0.271 | +0.298 | **9.2σ** (HIT) | 3.2σ | 2.8σ |
| **chr8** | 40.1% | 0.226 | 100.00% | 34.9% | +0.325 | -0.022 | +0.273 | +0.303 | **8.1σ** (HIT) | 2.6σ | 2.9σ |
| **chr9** | 41.4% | 0.239 | 99.99% | 37.4% | +0.316 | -0.018 | +0.273 | +0.300 | **7.5σ** (HIT) | 2.4σ | 2.6σ |
| **chr10** | 41.6% | 0.236 | 100.00% | 37.5% | +0.313 | -0.020 | +0.273 | +0.302 | **7.6σ** (HIT) | 2.6σ | 2.8σ |
| **chr11** | 41.4% | 0.222 | 100.00% | 33.8% | +0.328 | -0.018 | +0.280 | +0.309 | **7.8σ** (HIT) | 2.6σ | 3.1σ |
| **chr12** | 40.8% | 0.235 | 100.00% | 40.3% | +0.302 | -0.025 | +0.266 | +0.292 | **8.4σ** (HIT) | 2.8σ | 2.7σ |
| **chr13** | 38.1% | 0.216 | 100.00% | 33.6% | +0.332 | -0.025 | +0.270 | +0.295 | **7.3σ** (HIT) | 2.4σ | 3.0σ |
| **chr14** | 40.5% | 0.223 | 99.99% | 34.3% | +0.327 | -0.020 | +0.277 | +0.308 | **8.2σ** (HIT) | 2.9σ | 3.4σ |
| **chr15** | 42.2% | 0.239 | 100.00% | 38.8% | +0.308 | -0.019 | +0.274 | +0.298 | **9.8σ** (HIT) | 3.2σ | 2.9σ |
| **chr16** | 44.8% | 0.277 | 99.99% | 46.4% | +0.269 | -0.019 | +0.255 | +0.274 | **7.5σ** (HIT) | 2.6σ | 2.8σ |
| **chr17** | 45.5% | 0.290 | 99.95% | 50.9% | +0.254 | -0.018 | +0.232 | +0.260 | **9.3σ** (HIT) | 3.2σ | 2.6σ |
| **chr18** | 39.8% | 0.230 | 99.99% | 34.5% | +0.326 | -0.023 | +0.274 | +0.302 | **7.5σ** (HIT) | 2.6σ | 2.5σ |
| **chr19** | 48.4% | 0.328 | 99.96% | 57.9% | +0.213 | -0.022 | +0.227 | +0.240 | **6.3σ** (HIT) | 2.6σ | 3.0σ |
| **chr20** | 44.1% | 0.248 | 99.99% | 39.1% | +0.300 | -0.017 | +0.271 | +0.298 | **7.9σ** (HIT) | 2.8σ | 2.8σ |
| **chr21** | 40.5% | 0.252 | 99.98% | 34.1% | +0.328 | -0.018 | +0.276 | +0.303 | **7.4σ** (HIT) | 2.5σ | 2.8σ |
| **chr22** | 47.3% | 0.286 | 99.96% | 45.5% | +0.268 | -0.014 | +0.254 | +0.273 | **8.6σ** (HIT) | 2.8σ | 2.3σ |
| **chrX** | 39.3% | 0.205 | 100.00% | 34.5% | +0.335 | -0.022 | +0.270 | +0.311 | **7.3σ** (HIT) | 2.5σ | 2.8σ |
| **chrY** | 40.1% | 0.216 | 99.43% | 36.2% | +0.331 | -0.009 | +0.248 | +0.308 | **7.9σ** (HIT) | 2.9σ | 3.8σ |

## Theorem H11 — 24-Chromosome HIV-1 Integration Hotspot Law (chr19/17/16/22 vs chr4/13/18/Y)

| Test | Effect | Two-Sided p |
|---|---:|---:|
| `GC_vs_3600D_share` | ρ_S = +0.806 | 1.99e-06 |
| `GC_vs_cos_Wmp_HIV1M` | ρ_S = -0.878 | 1.69e-08 |
| `GC_vs_cos_M2_HIV1M` | ρ_S = +0.557 | 4.74e-03 |
| `GC_vs_cos_Wmp_HTLV1` | ρ_S = -0.316 | 1.33e-01 |
| `CpG_vs_cos_Wmp_HIV1M` | ρ_S = -0.895 | 3.68e-09 |
| `Hotspots_19_17_16_22_vs_Deserts_4_13_18_Y_3600D` | r_rb = +1.000 (med 0.486 vs 0.342) | 2.86e-02 |
| `Hotspots_vs_Deserts_cos_Wmp_HIV1M` | r_rb = -1.000 (med 0.261 vs 0.331) | 2.86e-02 |



---

# Track H9 — Complete *In Silico* mRNA Vaccine Blueprint & GenBank Dossier (v3.7.0)

> **Research & Computational Verification Notice:** All constructs below are Zero-RNG deterministic *in silico* subunit/mosaic mRNA designs (hard constraints `CpG=0, TTTT=0, AntiStops=0`; explicit Pareto weights logged in `verification_receipt.json`) exported in GenBank (`.gb`) and FASTA formats for bioinformatics inspection. Wet-lab IVT synthesis, LNP formulation, HLA binding, immunogenicity, and preclinical toxicology are required before any biological use.

- **5'-UTR:** Real Human `HBA1` (`NM_000558.5`, 37 nt, `CpG=0`, `TTTT=0`, SHA-256 `f7cd976225e5`)
- **3'-UTR:** Real Human `HBB` (`NM_000518.5`, 134 nt, `CpG=1`, `TTTT=1`, SHA-256 `7aacdab8e847`)
- **IVT Architecture:** `T7 CleanCap AG` → `HBA1 5'-UTR + Kozak` → `ToricVax 5'-Ramp CDS` → `Dual Stop (TGATAA)` → `HBB 3'-UTR` → `Segmented Poly(A) A30-L10-A70` → `Scarless BspQI`.

| Construct | AA | Mature mRNA | CDS CpG | CDS TTTT | CDS Hom4 | IVT Forbidden | Human CAI | 5'-36nt GC (Ramp vs Naive) | 5'-Hairpin (Ramp vs Naive) | Detox / Biosafety |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **ToricVax_H1_Mosaic** | 512 | 1,825 nt | **0** | **0** | **0** | **0** | 0.866 | 42% vs 67% | **50** vs 54 | 32 exact 10/10 Gag/Pol/Vif domains (short non-enzymatic fragments) + N-term PADRE CD4+ helper |
| **ToricVax_H2_GagG2A** | 500 | 1,789 nt | **0** | **0** | **0** | **0** | 0.890 | 53% vs 75% | **52** vs 57 | G2A myristoylation knockout (prevents membrane tethering & VLP budding) |
| **ToricVax_H3_VifDetox** | 192 | 865 nt | **0** | **0** | **1** | **0** | 0.884 | 47% vs 53% | **48** vs 50 | SLQ(144-146)->AAA BC-box knockout (abolishes Cul5/EloBC binding & host APOBEC3G degradation) |
| **ToricVax_H4_LocksASP** | 293 | 1,168 nt | **0** | **0** | **1** | **0** | 0.872 | 42% vs 67% | **50** vs 54 | 5 exact Track H11 pandemic locks + full-length 189-aa antisense latency target ASP (closes all H11 blind spots) |

## Theorems V1, V2 & V3 — Combinatorial Space, Cryptic +1/+2 ORF Suppression & Exact Zero ZAP Jacobian

> **Theorem V1 (Exhaustive Genetic-Code Proof):** `400/400` dipeptides & `8000/8,000` tripeptides admit simultaneous `CpG=0`, `TTTT=0`, `AntiStops=0`; `399/400` admit `Hom4=0` with **sole algebraic obstruction `['WG']`** (`TGG|GGN`).

| Construct | Valid Safe Space N | Max Cryptic +1/+2 ORF (Naive → ToricVax) | +1/+2 Ambush Stops | ZAP ‖J‖²×10⁴ (Naive → ToricVax) | 24-Chr 6-Mb Self-Hits |
|---|---:|---:|---:|---:|---:|
| **ToricVax_H1_Mosaic** | $10^{180.1}$ | 511 aa → **48 aa** | 96 | 199.43 → **0.0** | **0** |
| **ToricVax_H2_GagG2A** | $10^{184.5}$ | 499 aa → **55 aa** | 118 | 26.24 → **0.0** | **0** |
| **ToricVax_H3_VifDetox** | $10^{69.1}$ | 191 aa → **23 aa** | 52 | 37.93 → **0.0** | **0** |
| **ToricVax_H4_LocksASP** | $10^{116.8}$ | 292 aa → **54 aa** | 66 | 77.33 → **0.0** | **1** |

## Theorem V4 — Out-of-Sample Pan-Clade & Live Clinical Patient 9-mer CTL Coverage (Mosaic vs Env)

| Viral Cohort | Split | n | Mosaic % (Matched/144) | HXB2 Gag % | HXB2 Env % (Matched/848) |
|---|---|---:|---:|---:|---:|
| **HIV1_GroupM_10_Subtypes** | `IN_SAMPLE_DESIGN_SET` | 10 | **100.0%** (144.0/144) | 43.2% | 33.3% (282.0/848) |
| **HIV1_Groups_N_O_P_OOS** | `OUT_OF_SAMPLE` | 3 | **51.4%** (74.0/144) | 11.5% | 3.5% (30.0/848) |
| **SIVcpz_GreatApe_OOS** | `OUT_OF_SAMPLE` | 4 | **49.0%** (70.5/144) | 13.3% | 6.0% (50.5/848) |
| **Live_Acute_TF_Patients_OOS** | `OUT_OF_SAMPLE` | 5 | **93.8%** (135.0/144) | 32.6% | 14.7% (124.4/848) |
| **Live_Controllers_LTNP_OOS** | `OUT_OF_SAMPLE` | 4 | **95.1%** (137.0/144) | 51.7% | 26.3% (223.0/848) |
| **Live_Hypermutated_Res_OOS** | `OUT_OF_SAMPLE` | 5 | **63.5%** (91.4/144) | 37.1% | 18.8% (159.8/848) |

## Pareto Sensitivity Sweep (ToricVax_H1_Mosaic — Smooth Tradeoff Verification)

| `ambush_w` | Human CAI | GC % | CpG | TTTT | Hom4 | +1/+2 Ambush Stops | Max Cryptic ORF (aa) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| `0.0` | 0.891 | 57.6% | 0 | 0 | 0 | 45 | **193 aa** |
| `1.0` | 0.891 | 57.6% | 0 | 0 | 0 | 45 | **193 aa** |
| `2.5` | 0.888 | 57.4% | 0 | 0 | 0 | 47 | **193 aa** |
| `4.0` | 0.888 | 57.1% | 0 | 0 | 0 | 59 | **74 aa** |
| `5.5` | 0.866 | 54.9% | 0 | 0 | 0 | 96 | **48 aa** |
| `8.0` | 0.807 | 53.0% | 0 | 0 | 0 | 126 | **47 aa** |
| `12.0` | 0.807 | 53.0% | 0 | 0 | 0 | 126 | **47 aa** |

## 2D Weight Robustness (`u_w`, `ramp_gc_w`) — Exact `math.inf` Hard Invariants

| `(u_w, ramp_gc_w)` | Human CAI | U % | CpG | TTTT | Hom4 | AntiStops | 5'-Hairpin | Max Cryptic ORF |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `(2.0, 2.0)` | 0.864 | 18.7% | 0 | 0 | 0 | 0 | 50 | **51 aa** |
| `(3.5, 3.8)` | 0.866 | 17.9% | 0 | 0 | 0 | 0 | 50 | **48 aa** |
| `(5.0, 6.0)` | 0.879 | 15.8% | 0 | 0 | 0 | 0 | 50 | **74 aa** |



---

# Track H10 — Complete 3.12-Gb Human T2T-CHM13v2.0 Genome & RefSeq Proteome Audit (v3.7.0)

> **Whole-Genome DNA:** `GCF_009914755.1_T2T-CHM13v2.0_genomic.fna.gz` (`3,117,275,501` bp; both strands `6,234,551,002` bp; SHA-256 `1e57906a609bf97f`).
> **Whole Proteome:** `GCF_009914755.1_T2T-CHM13v2.0_protein.faa.gz` (`130,857` proteins; `90,465,142` aa; SHA-256 `3dcb56d2f8781f89`).

## 1. H10a — Whole-Genome 3.12-Gb (6.23-Gb dsDNA) Pan-HIV-1 M CRISPR Off-Target Audit (Total Hits = **17**)

| HXB2 Island | Gene(s) | 20-mers Tested | Zero-Offtarget 20-mers | Exact Hits in Full 3.12-Gb Human Genome |
|---|---|---:|---:|---:|
| `4582..4604` | **pol+vif** | 4 | 4 | **0** |
| `4499..4521` | **pol** | 4 | 4 | **0** |
| `1921..1941` | **pol** | 2 | 1 | **1** |
| `1620..1641` | **gag+pol** | 3 | 3 | **0** |
| `3719..3738` | **pol** | 1 | 1 | **0** |
| `8610..8635` | **nef** | 7 | 5 | **11** |
| `4327..4346` | **pol** | 1 | 0 | **5** |
| `307..353` | **gag** | 28 | 28 | **0** |
| `1874..1902` | **pol** | 10 | 10 | **0** |
| `1363..1384` | **gag** | 3 | 3 | **0** |

## 2. H10b — Unfiltered Full 3.12-Gb 24-Chromosome Theorem H11 Tropism Verification

| Test (Raw Unfiltered Full 3.12-Gb T2T-CHM13v2.0) | Effect | Two-Sided p |
|---|---:|---:|
| `GC_vs_3600D_share` | ρ_S = +0.444 | 2.96e-02 |
| `GC_vs_cos_Wmp_HIV1M` | ρ_S = -0.506 | 1.16e-02 |
| `CpG_vs_cos_Wmp_HIV1M` | ρ_S = -0.944 | 4.22e-12 |
| `Hotspots_19_17_16_22_vs_Deserts_4_13_18_Y_3600D` | r_rb = +0.375 (med 0.605 vs 0.466) | 4.86e-01 |
| `Hotspots_vs_Deserts_cos_Wmp_HIV1M` | r_rb = -0.500 (med 0.188 vs 0.255) | 3.43e-01 |

## 3. H10c — Complete Human RefSeq Proteome Autoimmune Self-Mimicry Audit (130,857 Proteins)

| Vaccine Construct | 9-mers Tested | Exact 9-mer Human Proteome Hits | 8-mers Tested | Exact 8-mer Human Proteome Hits |
|---|---:|---:|---:|---:|
| **ToricVax_H1_Mosaic** | 504 | **0** | 505 | 2 |
| **ToricVax_H2_GagG2A** | 492 | **0** | 493 | 3 |
| **ToricVax_H3_VifDetox** | 184 | **0** | 185 | 2 |
| **ToricVax_H4_LocksASP** | 285 | **0** | 286 | 3 |



---

# Track H11 — LTR Promoters, 12-nt Perez Resonance, Mirror ASP, Congo Chimera & 4-Lock Audit (v3.7.0)

## 1. H11a — Terminal LTR CpG-Promoter Architecture vs Coding Body vs Bulk Human RB1

| Region | Valid bp | A % | GC % | CpG O/E | PR2-ok % | cos(W_-+, RB1) | Human RB1 9-mer Microhomology % |
|---|---:|---:|---:|---:|---:|---:|---:|
| **HIV1_LTR_Termini** | 553 | 22.1% | 55.3% | 0.483 | 56.1% | +0.095 | **60.1%** |
| **HIV1_Coding_Body** | 8,610 | 36.5% | 41.3% | 0.173 | 52.1% | +0.278 | **78.7%** |
| **Human_RB1_Ref_10kb** | 10,000 | 28.8% | 42.0% | 0.459 | 62.7% | +0.609 | **100.0%** |

## 2. H11c — Mirror-Strand Antisense Gene `ASP` & Non-RRE Antisense Stop Purge

> Pandemic HIV-1 M homologous `ASP`: **10/10** (`>=150 aa`: **9/10**) vs Non-M Primate/HERV `>=150 aa`: **0/14** (`r_rb = +0.886`, `p = 3.09e-04`). Non-RRE half (`6922..7254`) antisense stops by frame `(f0, f1, f2) = [0, 8, 8]` (`P_null = 2.73e-03`).

## 3. H11e — Congo Basin 3-Piece Chimera, Anti-A% Plasmodium Control & 53-Genome 4-Lock Fisher Audit

| Organism | Group | Len | A % | CpG O/E | cos(W_--) | cos(W_-+) | 15-mers (/10kb) | 7-aa (/10kaa) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **SIVcpz_Ptt_MB66** | `siv_ape` | 9,281 | 35.9% | 0.20 | +0.407 | +0.438 | 751 (809.2) | 796 (428.9) |
| **SIVrcm** | `siv_congo_extra` | 9,509 | 34.5% | 0.23 | +0.304 | +0.350 | 114 (119.9) | 199 (104.6) |
| **SIVdrl** | `siv_congo_extra` | 9,703 | 33.8% | 0.29 | +0.158 | +0.296 | 82 (84.5) | 145 (74.7) |
| **SIVgsn** | `siv_congo_extra` | 9,448 | 32.8% | 0.32 | +0.197 | +0.308 | 27 (28.6) | 125 (66.2) |
| **SIVmus** | `siv_congo_extra` | 9,420 | 31.9% | 0.32 | +0.167 | +0.276 | 23 (24.4) | 96 (51.0) |
| **SIVmon** | `siv_congo_extra` | 9,448 | 30.6% | 0.44 | +0.160 | +0.251 | 22 (23.3) | 89 (47.1) |
| **SIVdeb** | `siv_congo_extra` | 9,265 | 33.6% | 0.22 | +0.144 | +0.299 | 42 (45.3) | 74 (39.9) |
| **SIVden** | `siv_congo_extra` | 9,679 | 34.0% | 0.27 | +0.174 | +0.306 | 27 (27.9) | 73 (37.7) |
| **SIVlhoest** | `siv_congo_extra` | 8,594 | 35.5% | 0.13 | +0.195 | +0.315 | 29 (33.7) | 58 (33.8) |
| **Plasmodium_falc** | `congo_parasite` | 250,000 | 40.2% | 0.74 | -0.089 | -0.005 | 30 (1.2) | 4 (0.1) |
| **Ebola_Zaire** | `congo_virus` | 18,959 | 32.0% | 0.60 | +0.040 | +0.130 | 0 (0.0) | 0 (0.0) |
| **SV40_vaccine** | `injection_ctrl` | 5,243 | 29.0% | 0.12 | +0.003 | +0.203 | 2 (3.8) | 0 (0.0) |
| **Poliovirus_1** | `injection_ctrl` | 7,440 | 29.7% | 0.54 | +0.074 | +0.083 | 0 (0.0) | 0 (0.0) |
| **Treponema_yaws** | `injection_ctrl` | 249,991 | 22.8% | 1.08 | +0.001 | +0.030 | 6 (0.2) | 3 (0.1) |
| **Aedes_aegypti** | `biter_ctrl` | 250,000 | 32.0% | 0.97 | +0.012 | +0.168 | 7 (0.3) | 1 (0.0) |
| **HSV2_genital** | `sti_ctrl` | 154,675 | 14.9% | 1.06 | -0.008 | +0.032 | 0 (0.0) | 1 (0.0) |
| **Mycoplasma_gen** | `sti_ctrl` | 250,000 | 34.9% | 0.37 | -0.033 | -0.024 | 5 (0.2) | 7 (0.1) |
| **Human_LINE1_Hs** | `germline_ctrl` | 6,059 | 38.5% | 0.35 | +0.079 | +0.146 | 1 (1.7) | 0 (0.0) |

| Humanization / Pandemic Lock | Target Group | Hits (Live OOS) | Comparator Group | Hits | Exact Fisher p | q_BH (5 locks) |
|---|---|---:|---|---:|---:|---:|
| **Gag278==S** | All HIV-1 (M+ONP+Live) | **22/22** (`9/9`) | Ape+Monkey SIV+HIV2 | 1/21 | **2.19e-11** | 1.09e-10 |
| **Pol271==V** | Pandemic HIV-1 M+Live | **19/19** (`9/9`) | Non-M+All SIV+HIV2 | 5/24 | **5.37e-08** | 8.94e-08 |
| **Env246==Q** | Pandemic HIV-1 M+Live | **19/19** (`9/9`) | All Ape+Monkey SIV | 1/17 | **2.33e-09** | 5.82e-09 |
| **Env569==T** | Pandemic HIV-1 M+Live | **19/19** (`9/9`) | Non-M+Ape/Monkey SIV | 10/20 | **4.36e-04** | 5.45e-04 |
| **Homologous_ASP** | Pandemic HIV-1 M+Live | **19/19** (`9/9`) | Non-M+All SIV+HIV2 | 14/24 | **1.07e-03** | 1.07e-03 |

## 4. H11e-BLIND — Zero-Pre-Selection Whole-Proteome Lock Scan (873 sites; 147 pass BH-FDR q<0.05; 118 fixed 9/9 OOS; 47 convergent 3/3 O/N/P)

| Site | 9-mer Anchor | Disc M | Disc SIV | Disc Fisher p | Whole-Prot q_BH | Held-Out OOS (p_oos) | O/N/P Conv. |
|---|---|---:|---:|---:|---:|---:|---:|
| **gag:204:T** | `MLKETINEE` | 10/10 | 0/13 | 8.74e-07 | 3.79e-04 | **9/9** (2.01e-06) | 0/3 |
| **pol:181:E** | `WPLTEEKIK` | 10/10 | 1/17 | 1.30e-06 | 3.79e-04 | **9/9** (3.20e-06) | 0/3 |
| **pol:832:S** | `TDNGSNFTG` | 10/10 | 1/17 | 1.30e-06 | 3.79e-04 | **8/9** (4.93e-05) | 1/3 |
| **pol:645:E** | `DSGLEVNIV` | 10/10 | 1/14 | 5.61e-06 | 1.22e-03 | **7/9** (1.05e-03) | 0/3 |
| **pol:185:K** | `EEKIKALVE` | 10/10 | 1/13 | 9.61e-06 | 1.55e-03 | **9/9** (2.01e-05) | 0/3 |
| **pol:623:T** | `VVTLTDTTN` | 10/10 | 0/10 | 1.08e-05 | 1.55e-03 | **6/9** (3.10e-03) | 0/2 |
| **pol:953:K** | `KGPAKLLWK` | 10/10 | 2/16 | 1.24e-05 | 1.55e-03 | **9/9** (2.69e-05) | 1/3 |
| **gag:398:E** | `NCGKEGHTA` | 10/10 | 2/15 | 2.02e-05 | 2.20e-03 | **9/9** (4.21e-05) | 2/3 |
| **pol:763:M** | `KGEAMHGQV` | 9/10 | 1/16 | 3.03e-05 | 2.70e-03 | **4/9** (4.03e-02) | 2/3 |
| **env:225:I** | `AGFAILKCN` | 10/10 | 1/12 | 3.40e-05 | 2.70e-03 | **9/9** (3.40e-05) | 2/3 |
| **vpu:12:L** | `AIVALVVAI` | 9/10 | 0/11 | 3.40e-05 | 2.70e-03 | **5/9** (8.13e-03) | 0/2 |
| **pol:429:V** | `PGIKVRQLC` | 9/10 | 1/15 | 4.62e-05 | 3.10e-03 | **9/9** (7.65e-06) | 1/3 |
| **pol:758:L** | `DKCQLKGEA` | 9/10 | 1/15 | 4.62e-05 | 3.10e-03 | **8/9** (1.04e-04) | 1/3 |
| **gag:495:N** | `SLFGNDPSS` | 10/10 | 2/14 | 6.73e-05 | 4.20e-03 | **6/9** (2.28e-02) | 1/3 |
| **pol:927:Q** | `TKELQKQIT` | 10/10 | 2/12 | 1.04e-04 | 4.33e-03 | **9/9** (2.21e-04) | 2/3 |

## 5. H11b-DEEP — Out-of-Sample Validation & Codon-Position Decomposition of d=12 Perez Resonance

> Held-out 9 clinical patients: `AA(12) > AA(10)` in **9/9** (`p = 4.11e-05`); `PR2(12) < median(other)` in **8/9** (`p = 1.85e-03`).
> HXB2 9-gene pooled CDS: `Obs = +11.82` = `ProteinNull (+7.40)` + `SynExcess (+4.42)`; `Pos1 = +11.78` (`+8.01`), `Pos2 = +10.40` (`+11.01`), **`Pos3 wobble = +10.29` (`+0.39`)**.


## 6. H11d — Co-Translational Ribosome Programmer Map (HIV-1 HXB2)

| Gene | Codons | Mean CAI | 5'-15cod CAI | Min 15-cod CAI (Pause Trap) | A3 Wobble % | Rare Codons (w<0.4) |
|---|---:|---:|---:|---|---:|---:|
| **gag** | 501 | 0.703 | 0.503 | `0.503` @ aa1 | 42.3% | 16.8% |
| **pol** | 1002 | 0.667 | 0.752 | `0.441` @ aa632 | 46.6% | 19.9% |
| **vif** | 193 | 0.695 | 0.819 | `0.441` @ aa142 | 39.9% | 18.2% |
| **vpr** | 97 | 0.724 | 0.792 | `0.589` @ aa19 | 35.1% | 15.6% |
| **tat** | 87 | 0.738 | 0.750 | `0.613` @ aa64 | 28.7% | 14.0% |
| **rev** | 117 | 0.733 | 0.851 | `0.579` @ aa68 | 29.9% | 14.7% |
| **vpu** | 83 | 0.597 | 0.413 | `0.354` @ aa6 | 53.0% | 32.9% |
| **env** | 857 | 0.694 | 0.877 | `0.430` @ aa688 | 35.9% | 17.8% |
| **nef** | 207 | 0.747 | 0.794 | `0.615` @ aa73 | 32.9% | 11.2% |

