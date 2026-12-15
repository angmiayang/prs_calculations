# Polygenic risk score for body mass index in a Sri Lankan cohort

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)
![Bash](https://img.shields.io/badge/Bash-PLINK%201.9%20%7C%20awk-4EAA25.svg)
![R](https://img.shields.io/badge/R-data.table%20%7C%20magrittr%20%7C%20ggplot2-276DC3.svg)
![Paper: in preparation](https://img.shields.io/badge/paper-in%20preparation-yellow.svg)

Scripts for the project **Polygenic risk score (PRS) analysis of obesity-related traits in the Ragama cohort, Sri Lanka** (manuscript in preparation).

The analysis uses a GIANT meta-analysis BMI GWAS as the base data and genotypes from the Ragama cohort in Sri Lanka as the target data. The scripts clean the summary statistics and the genotypes, align alleles between the two, calculate clumping-and-thresholding PRS at nine P-value thresholds with PLINK, choose the best-fit PRS as the one that explains the most extra variance in BMI after covariates and six genetic principal components, and plot how the BMI PRS relates to BMI, blood pressure, lipids and fasting glucose. No data are included in this repository.

## Workflow

```
BMI GWAS summary statistics ─► 01-gwasQC.sh ─► BMI_GWAS_QC.txt.gz
                                                      │
SLK PLINK genotypes ─────────► 02-genotypeQC.sh ◄─────┘  (allele matching)
                                      │
                                SLK.QC.bed/.bim/.fam
                                      │
                               03-calculatePRS.sh ─► SLK.<threshold>.profile, SLK.eigenvec
                                      │
SLK.bmi, SLK.cov ──────────► 04-calculateBestFitPRS.R ─► best-fit threshold (R², P, beta, SE)
                                      │
                               05-drawBarPlot.R ─► SLK.bmi.bar.png
                                      │
SLK.<trait> phenotypes ────► 06-drawScatterPlot.R ─► scatter and decile box plots, correlations
```

## Contents

| Script | Step | Input | Output |
|---|---|---|---|
| [`01-gwasQC.sh`](01-gwasQC.sh) | Removes duplicated SNPs (column 4) and strand-ambiguous A/T and G/C SNPs (columns 5 and 6). MAF and INFO filters are present but commented out because the base file has neither column. Asks for file names interactively. | gzipped GWAS summary statistics | gzipped QC'd file; later steps expect `BMI_GWAS_QC.txt.gz` |
| [`02-genotypeQC.sh`](02-genotypeQC.sh) | Target QC with PLINK: MAF ≥ 0.01, HWE P ≥ 1 × 10⁻⁶, variant and sample missingness ≤ 1%, LD pruning (window 200, step 50, r² 0.8), heterozygosity F within 3 SD of the mean, relatedness cut-off 0.125; then flips, recodes or drops SNPs whose alleles do not match the base data | `SLK.bed/.bim/.fam`, `BMI_GWAS_QC.txt.gz` | `SLK.QC.bed/.bim/.fam`, `SLK.a1`, `SLK.mismatch`, `SLK.valid.sample` |
| [`03-calculatePRS.sh`](03-calculatePRS.sh) | Clumping (p1 = 1, r² 0.1, 250 kb), PRS at P-value thresholds 0.001, 0.005, 0.01, 0.05, 0.1, 0.2, 0.3, 0.4 and 0.5, and six principal components from pruned SNPs (window 200, step 50, r² 0.8) | `SLK.QC.*`, `BMI_GWAS_QC.txt.gz` | `SLK.clumped`, `SLK.<threshold>.profile`, `SLK.eigenvec` |
| [`04-calculateBestFitPRS.R`](04-calculateBestFitPRS.R) | Fits `BMI ~ covariates + PC1–PC6` with and without each PRS; PRS R² is the difference. Prints the threshold with the largest PRS R² | `SLK.bmi`, `SLK.cov`, `SLK.eigenvec`, `SLK.<threshold>.profile` | `prs.result` in the R session; printed best-fit row |
| [`05-drawBarPlot.R`](05-drawBarPlot.R) | Bar plot of PRS R² by threshold, labelled with the model P-value | `prs.result` from script 04 | `SLK.bmi.bar.png` |
| [`06-drawScatterPlot.R`](06-drawScatterPlot.R) | Scatter plots of the BMI PRS against eight traits by sex, Pearson correlations, and box plots of each trait by PRS decile | `SLK.0.001.profile`, `SLK.cov`, `SLK.bmi`, `SLK.sbp`, `SLK.dbp`, `SLK.tc`, `SLK.tg`, `SLK.glu`, `SLK.hdl`, `SLK.ldl` | `SLK.<trait>.scatter.png`, `SLK.<trait>.boxplot.png`; correlations printed |

## Quick start

**Requirements:** Bash with `gzip` and `awk`; PLINK 1.9 placed one folder above the working folder (the scripts call `../plink`); R with `data.table` (v1.12.0 or later), `magrittr` and `ggplot2`.

**Expected input formats.** The base file is whitespace-delimited with a header and columns named `CHR`, `BP`, `SNP`, `A1`, `A2` and `P`; the scripts also read it by position (column 4 SNP, 5 effect allele, 6 other allele, 8 BETA, 10 P). The target genotypes are the PLINK binary set `SLK`. Phenotype files are `FID IID <trait>` tables with the column names `BMI`, `SBP`, `DBP`, `Cholesterol`, `Triglyceride`, `Glucose`, `HDL` and `LDL`; `SLK.cov` holds the covariates, including `SEX`.

```bash
# 1. Base-data QC (name the output BMI_GWAS_QC.txt.gz when asked)
bash 01-gwasQC.sh

# 2. Target-data QC and allele matching
bash 02-genotypeQC.sh

# 3. Clumping, PRS at nine thresholds and principal components
bash 03-calculatePRS.sh
```

```r
# 4–5. Best-fit PRS and bar plot (run in one R session: script 05 uses prs.result from script 04)
install.packages(c("data.table", "magrittr", "ggplot2"))
source("04-calculateBestFitPRS.R")
source("05-drawBarPlot.R")

# 6. Associations with the other traits
source("06-drawScatterPlot.R")
```

Run all scripts in the folder that holds the input files.

## Notes and limitations

- **Data not included.** The Ragama cohort genotypes and phenotypes are individual-level participant data and are not distributed here. The base data come from a GIANT BMI meta-analysis; the exact release is not recorded in the scripts.
- **Genome build.** Base and target SNPs are merged on `SNP`, `CHR` and `BP`, so both must use the same genome build.
- **LD pruning threshold.** The code prunes at r² 0.8 for the heterozygosity, relatedness and principal-component steps, while the script comments describe 0.25. The code value is the one that runs; check which was intended before reuse.
- **Best-fit threshold in script 06.** Script 06 reads `SLK.0.001.profile` directly. If script 04 selects a different threshold, change the file name.
- **Sex labels.** Script 06 relabels the two `SEX` levels as Male and Female in sort order, which assumes the usual PLINK coding (1 = male, 2 = female).
- **Re-running.** Script 03 appends to `range_list`, so delete that file before running the script again.
- **Ancestry transfer.** The base GWAS is predominantly of European ancestry and the target cohort is South Asian. PRS accuracy usually falls across ancestries, so the variance explained should be read with that in mind.
- **Choosing the best threshold.** Selecting the best of nine thresholds in the same sample overstates the variance explained; an independent validation sample is needed for an unbiased estimate.

## Acknowledgement

The QC, allele-matching, scoring and plotting steps follow the structure of the PRS tutorial by Choi, Mak and O'Reilly:

> Choi SW, Mak TS, O'Reilly PF. Tutorial: a guide to performing polygenic risk score analyses. *Nat Protoc.* 2020;15(9):2759–2772. doi:[10.1038/s41596-020-0353-1](https://doi.org/10.1038/s41596-020-0353-1). PMID: [32709988](https://pubmed.ncbi.nlm.nih.gov/32709988/).

## Citation

Manuscript in preparation; the citation will be added on publication.

## Contact

Dr Mia Yang Ang, Sunway University, Malaysia. Please use [GitHub Issues](../../issues) for questions about the scripts.

## Licence

The scripts are released under the [MIT License](LICENSE). No data are included.
