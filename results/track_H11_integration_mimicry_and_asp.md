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

