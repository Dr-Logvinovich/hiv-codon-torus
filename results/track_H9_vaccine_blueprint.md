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

