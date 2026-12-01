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

