# TCGA p53 capstone: does *TP53I3* respond to p53 loss in prostate cancer?
Testing whether *TP53I3* expression changes with *TP53* mutation and deletion in TCGA prostate adenocarcinoma (PRAD), C7147 capstone project.

## Title and purpose
**Gene:** *TP53I3* | **Cancer type:** prostate adenocarcinoma (PRAD)

This project cleans a raw TCGA patient export into a Table 1 for the PRAD cohort, then tests whether *TP53I3* (also called *PIG3*), a well known p53 target gene, is expressed differently when p53 is lost. Loss is tested in two different ways: *TP53* mutation (Notebook 02) and *TP53* deletion in tumours with no mutation (Notebook 03).

## How to run program
Open each notebook in Google Colab using the "Open in Colab" logo/icon, then choose Runtime followed by Run all. The first cell of each notebook downloads all the data files you need for you.

1. `personal_01_cohort_table.ipynb`: cleans the patient data and builds Table 1.
2. `personal_02_p53_analysis.ipynb`: expression landscape, statistical comparisons, figure and final answer.
3. `personal_03_extension.ipynb`: Option A, *TP53* deletion in tumours with no *TP53* mutation.
   
Each notebook runs on its own accord, so they can be opened in any order.

## Inputs and outputs
Inputs:
- `phenotype_raw_PRAD.csv`: raw patient export (barcodes, sample type codes, follow-up in days, vital status).
- `expression_TP53I3_PRAD.csv`: tidy expression table with `log2_tpm`, `tp53_status` and `tp53_cn` for each sample.

Outputs:
- `load_and_clean` returns a tidy table with one row per sample.
- `describe_cohort` returns the six numbers for Table 1.
- `expression_landscape` returns median *TP53I3* expression in tumours for each cancer type.
- `compare_groups` returns medians, the difference and a Mann-Whitney p-value for any two groups.
- `plot_comparison` returns a figure of normal, *TP53* wild-type and *TP53*-mutant tissue.
- `run_analysis` runs the Notebook 02 analysis and returns the final verdict.
- `compare_tp53_deletion` compares *TP53* wild-type tumours with and without a *TP53* deletion.

## Answer
In prostate adenocarcinoma, *TP53I3* expression did not differ between *TP53*-mutant and wild-type tumours (median log2 TPM 4.04 vs 3.92, difference +0.11, n = 58 vs 434, Mann–Whitney p = 0.57), so despite being a canonical p53 target it shows no detectable response to p53 loss in this cohort, although the small number of *TP53*-mutant prostate tumours limits power to detect a modest effect.

## Results
| | |
|---|---|
| Patients / samples | 495 / 548 |
| Tumour vs normal | -0.19 log2, p = 0.021 |
| *TP53* mutant vs wild-type | +0.11 log2, p = 0.57 (n = 58 vs 434) |
| *TP53* deleted vs normal copy number (wild-type only) | -0.27 log2, p = 0.025 (n = 74 vs 352) |

*TP53* mutation showed no detectable effect on *TP53I3*, but *TP53* deletion in tumours with no mutation lowered it, which is expected for a p53 target gene. About 17% of the Notebook 02 wild-type group had a deletion, so that control group was contaminated. Only 58 PRAD tumours are *TP53*-mutant, which does limit the power of the mutation comparison.

## Code design
1. One function for both comparisons: tumour vs normal and mutant vs wild-type do the same maths calculations on different columns, so `compare_groups` takes the column and the two labels as arguments. I did consider two separate functions, but they would have been basically identical and harder to keep in sync.
2. Reading the raw CSV as text: `load_and_clean` reads every column with `dtype=str`. Otherwise pandas turns the sample code `01` into the number `1`, and it no longer matches `SAMPLE_TYPES`. It also means the missing-value sentinels become NaN before anything is converted to a number.
3. Mann-Whitney and medians rather than a t-test and means: expression data is skewed, with a few tumours expressing far more than the rest. Mann-Whitney compares ranks, so one extreme sample can't drag the result in a particular direction.
4. Showing every sample in the figure: `plot_comparison` draws every sample as a point and puts n under each group, so it's clear the mutant group (n = 58) is much smaller than the wild-type group (n = 434).
5. Choosing a deletion threshold: `tp53_cn` is continuous, so I chose -0.3 from the histogram, which is past the peak of copy-neutral tumours around 0 but still leaves 74 deleted tumours. Because this is a judgement call, I reran the test from -0.1 to -0.5. The direction stayed the same throughout, but it was only significant at -0.3 and above.
6. Docstrings and comments: after my feedback on Project 1, all main functions use Google-style docstrings that describe each parameter and its type, as well as the return value. I also added a few more comments throughout explaining why, as Doran suggested I should.


## Code testing
1. Every function in Notebooks 01 and 02 was checked against the worked example (*CDKN1A* in breast cancer), and all checks pass, including the expected *CDKN1A* fall of -0.65 log2 in *TP53*-mutant tumours.
2. Tumours with unknown *TP53* status were dropped, not counted as wild-type: PRAD has 495 tumours, but the *TP53* comparison uses 58 + 434 = 492.
3. Missing follow-up: 40 PRAD samples had no usable follow-up time. These became NaN and were left out of the median rather than causing an error.
4. For the extension I added three checks of my own, each chosen to catch a specific mistake:
   - Every wild-type tumour with a known copy number lands in exactly one group. This would catch tumours being lost or double-counted, for example from using `<=` in one place and `<` in another, or from mutant tumours slipping back in.
   - The deleted group's median matches one calculated separately, outside the function. This would catch a filtering bug, such as the wrong cancer type or group being kept in the data.
   - A stricter threshold never puts more tumours in the deleted group. This would catch the threshold working backwards, for example labelling tumours above the cut-off as deleted.
