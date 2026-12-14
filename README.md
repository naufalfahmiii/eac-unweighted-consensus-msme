# Evidence Accumulation Clustering for Mixed-Type MSME Data: A Comparison of Unweighted Consensus Functions

Code, semi-synthetic data, aggregate results and figures for the paper
**"Evidence Accumulation Clustering for Mixed-Type MSME Data: A Comparison of Unweighted Consensus Functions"**,
submitted to *JUTI: Jurnal Ilmiah Teknologi Informasi* (revised version, under review).

The study asks which consensus function suits mixed-type registry data when all base clusterings are treated
equally (no weighting). It combines three base clusterings (K-Means, K-Prototypes and K-Medoids on the Gower
distance) and compares six unweighted consensus functions on the same ensemble:

| Consensus function | Input |
|---|---|
| AHC-average (evidence accumulation clustering, EAC) | dissimilarity 1 − *C* |
| AHC-complete | dissimilarity 1 − *C* |
| Spectral-CA | co-association matrix *C* as affinity |
| PAM-CA (K-Medoids) | dissimilarity 1 − *C* |
| MCLA | hypergraph of base-cluster labels (METIS) |
| K-Modes-label | base-cluster labels as categorical data |

The same pipeline is run, without changes, on two datasets:

| Dataset | Unit | Variables | Included here? |
|---|---|---|---|
| East Java MSME registry (Dinas Koperasi dan UKM Provinsi Jawa Timur) | 1,368 MSMEs | 6 numerical + 3 binary | No (confidential) |
| World Bank Enterprise Survey Indonesia 2023 | 1,446 small and medium firms | 5 numerical + 3 binary | No (World Bank terms of use) |

![Research framework](images/fig1_framework.png)

## What the notebook does

`NotebookColab_Pipeline_Fungsi_Konsensus_UMKM_ISES.ipynb` (comments in Indonesian) runs every analysis in the paper.

| Part | Content | Dataset |
|---|---|---|
| 0 | Setup (Colab or local), folders, checkpoints, data upload | both |
| 1 | Loading and preprocessing of each dataset | per dataset |
| 2 | Core functions: Gower distance, 3 base models, 6 consensus functions, robustness layers, evaluation | both |
| 3 | Main results for K = 2–10 and the protocol for choosing K | both |
| 4 | Layer 1 (30 seeds), Layer 2 (33-partition ensembles, 4 schemes), Layer 3 (80% subsampling, 5% categorical noise) | both |
| 5 | Friedman test with Nemenyi post-hoc, replicates as blocks (*q* = 2.850 for six functions) | both |
| 6 | Base methods, ablation (numerical only / binary only / all), execution time and memory, cluster profiles | both |
| 7 | Semi-synthetic simulation (180 datasets with known groups) and export of the datasets | MSME registry |
| 8 | Summary across datasets and Excel workbooks | both |

How each of the six consensus functions reaches its partition on the same eight MSMEs (Fig. 2 of the paper):

![Worked example](images/fig2_worked_example.png)

![Robustness and simulation results](images/fig3_robustness_and_simulation.png)

## Repository structure

```
.
├── NotebookColab_Pipeline_Fungsi_Konsensus_UMKM_ISES.ipynb   # full analysis, without outputs
├── data/
│   └── semi_synthetic/
│       └── Dataset_Semi_Sintetis_180.zip                     # 180 CSV files + daftar_dataset.csv + README.txt
├── results/
│   ├── Hasil_UMKM_publik.xlsx                                # aggregate tables, MSME registry
│   ├── Hasil_ISES_publik.xlsx                                # aggregate tables, Enterprise Survey
│   └── Ringkasan_Dua_Dataset.xlsx                            # comparison of the two datasets
├── images/
│   ├── fig1_framework.png
│   ├── fig2_worked_example.png
│   └── fig3_robustness_and_simulation.png
├── requirements.txt
├── CITATION.cff
├── LICENSE
├── .gitignore
└── README.md
```

## Data availability

**MSME registry.** The registry was provided by the East Java Provincial Office of Cooperatives and SMEs
(Dinas Koperasi dan UKM Provinsi Jawa Timur). It contains confidential business records and **cannot be shared
publicly**, so it is not included in this repository. Researchers may request access from the corresponding
author, subject to permission from the office.

**World Bank Enterprise Survey Indonesia 2023.** The microdata are available free of charge from the
[World Bank Enterprise Surveys](https://www.enterprisesurveys.org/) portal after registration. The terms of use do
not allow redistribution, so the file is not included here. Download the Indonesia 2023 full survey data in Stata
format and use the file `Indonesia-2023-full-data.dta` (the ZIP from the portal can also be used directly). The
notebook selects the small (5–19 employees) and medium (20–99 employees) firms, treats negative codes (don't know,
refused, not applicable) as missing, and keeps firms with complete values on eight variables: firm age (b5),
permanent employees (l1), annual sales (d2), labor cost (n2a), electricity cost (n2b), having a website (c22b),
international quality certification (b8) and access to finance as a major or very severe obstacle (k30 ≥ 3).
Sampling weights are not used. When using these data, cite the source as: World Bank Enterprise Surveys, www.enterprisesurveys.org.

**What is public.** The workbooks in `results/` contain only aggregate tables. Record-level sheets produced by the
notebook (representative objects and cluster labels per object) are written only to the private workbooks
`Hasil_<DATASET>.xlsx` and are not published.

All results are deterministic for a fixed seed except the execution times (sheets 13–14), which depend on the
machine and its load. The workbooks here come from a full rerun of the published notebook; the times reported in
Table 13 of the paper (for example 8.5 s for the three base models at n = 1,368) are from an earlier run of the same
code, and a rerun gives similar but not identical values.

The **180 semi-synthetic datasets** in `data/semi_synthetic/` contain no real records. They were generated with a
Gaussian copula that reproduces the marginal distributions of the nine registry variables, with planted groups of
known size. See `README.txt` inside the ZIP for the generator, the separation settings and the seed formula.
Part 7 of the notebook regenerates every file exactly.

## How to run

### Option A: Google Colab

1. Open the notebook in Colab.
2. Run all cells. The first code cell installs any missing packages and mounts Google Drive; the working folder is
   `MyDrive/EAC_Pipeline_Terpadu`.
3. When asked, upload `dataset_umkmjatim_full2000.xlsx` and `Indonesia-2023-full-data.dta` (only needed once; a
   copy is kept in Drive).

### Option B: Local (Jupyter)

```bash
python -m venv .venv
# Windows PowerShell:  .venv\Scripts\Activate.ps1
# macOS / Linux:       source .venv/bin/activate
pip install -r requirements.txt
```

Put the two data files in a folder named `EAC_Pipeline_Terpadu` next to the notebook, or point to another folder
with the environment variable `EAC_BASE_DIR`, then open the notebook with Jupyter and run all cells.

`DATASET_AKTIF` in the first code cell selects the datasets to run (for example `["ISES"]` if you only have the
public survey). Intermediate results are cached in `checkpoint/`; set `RESET_CHECKPOINT = True` to recompute
everything, and `N_JOBS` to control parallel processes. Results are written to `hasil/`. Both folders are
git-ignored.

### Key settings

| Setting | Value |
|---|---|
| Random seed | `RANDOM_STATE = 42` |
| Number of clusters | K = 2–10 evaluated; the two K with the lowest summed composite score are compared (registry: K = 3 and 4; Enterprise Survey: K = 2 and 5) |
| Replicates per robustness layer | `N_REP = 30` |
| Ensemble for Layer 2 | 33 partitions, 4 schemes |
| Semi-synthetic simulation | 3 separation sources × 3 levels × K ∈ {3, 4} × 10 replicates = 180 datasets, n = 1,368 each |
| Nemenyi critical value | *q*₀.₀₅ = 2.850 (k = 6) |

## License

- **Code** (notebook): MIT License, see [`LICENSE`](LICENSE).
- **Semi-synthetic datasets, aggregate results and figures**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Paper text** follows the license of the journal once published.

## Contact

Mohammad Naufal Fahmi, Department of Information Systems, Universitas Trunojoyo Madura.
Email: naufal.fahmi0423@gmail.com
