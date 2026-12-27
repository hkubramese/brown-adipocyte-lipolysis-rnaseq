# Lipolysis in Brown Adipocytes | Bulk RNA-Seq Quality Control

Which genes change when lipolysis (fat breakdown) is stimulated for 3 hours in human brown adipocytes?

This repository contains the first step towards that question: quality control and trimming of the raw RNA-Seq reads. I prepared it as my DNA Academy BIF301 assignment.

## Data

- **Paper:** Markussen et al. (2022), [Nature Communications 13, 3956]([https://doi.org/10.1038/s41467-022-31525-8](https://pubmed.ncbi.nlm.nih.gov/35803907/))
- **GEO:** [GSE203247](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE203247)
- **Sequencing:** Illumina NovaSeq 6000, paired-end, 2 × 50 bases
- **Design:** 3 Vehicle (control) and 3 SR-3420 samples. Each sample was sequenced on two lanes, so there are 12 runs. See `samples.csv`.

FASTQ files are not included because of their size. The notebook downloads them from SRA.

## Files

| File | Content |
|---|---|
| `BIF301_Assignment.ipynb` | Code, results and my notes |
| `FullData_PreQC_ReQC_MultiQC.html` | MultiQC report before and after trimming (download it and open it in a browser) |
| `samples.csv` | Sample table |

## Workflow

Raw FASTQ → FastQC and MultiQC → Cutadapt → FastQC and MultiQC

I first tested every step on the first 250,000 read pairs of each run. Then I repeated the quality control and trimming on the full data.

## Results

- I processed 195,559,311 read pairs.
- The mean base quality is about 36 along the whole read in all files.
- At least 99.87% of the read pairs were kept after trimming (Q20, minimum length 30 bases).
- "Per base sequence content" fails in all files because the first ~12 bases are uneven. This is common in RNA-Seq.
- I found no serious quality problem, so the data is ready for alignment.

## Limitations

- The control samples were sequenced more deeply than the SR-3420 samples, and their duplication is also higher.
- The two lanes were merged only for the pilot data. The full data will be merged before alignment.
- The paper does not report adapter trimming, so I chose the trimming parameters myself.

## Next steps

Alignment → gene counting → DESeq2 → comparison with the paper

## Acknowledgement

The workflow is based on the Bulk RNA-Seq QC notebook from the DNA Academy BIF301 course.
