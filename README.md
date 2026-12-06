# TCGA-p53-Capstone-Project-

This project investigates whether expression of gene CCNB1 responds to loss of p53 function in human tumours, and whether the direction of this relationship varies between cancer types.

The analysis uses The Cancer Genome Atlas (TCGA) data to investigate the relationship between gene expression and TP53 mutation status.

Assigned gene: CCNB1 (Cyclin B1)
Assigned cancer type: COAD (Colon Adenocarcinoma)

Research Question

Does CCNB1 expression differ between TP53-mutant and TP53-wild-type tumours in colon adenocarcinoma?

The project also investigates whether this relationship is consistent across different cancer types.

Repository Structure and How to Run

The project is organised into three notebooks:

Notebook 01: Data cleaning and cohort description, including the generation of a Table 1 summary.

Notebook 02: CCNB1 expression analysis, including the expression landscape across cancer types, comparisons between tumour and normal samples, comparisons between TP53-mutant and wild-type tumours, and data visualisation.

Notebook 03: Extension analysis (Option C), comparing CCNB1 expression between TP53-mutant and wild-type tumours across different cancer types.

Running the Analysis

Download the GitHub repository.

Open the notebooks using Google Colab.

Complete the setup cell at the beginning of each notebook, entering the required student identifier where indicated.

Run the notebooks in order, starting with Notebook 01 and then Notebook 02.

Run Notebook 03 to see the Option C extension analysis.

Main Findings

CCNB1 expression was significantly higher in COAD tumour samples compared with normal tissue (median difference = 4.4443 log2 units, p = 4.18 × 10⁻⁹⁴).

However, there was no statistically significant difference in CCNB1 expression between TP53-mutant and TP53-wild-type COAD tumours (median difference = −0.075 log2 units, p = 0.6225).

Extension: Option C

Across 12 cancer types, 10 showed significantly higher CCNB1 expression in TP53-mutant compared with wild-type tumours, with these associations remaining significant after Benjamini–Hochberg correction. This suggests that the relationship between TP53 mutation status and CCNB1 expression varies between cancer types.

One Sentence Conclusion

CCNB1 expression was significantly higher in COAD tumour compared with normal tissue, but showed no detectable difference between TP53-mutant and wild-type COAD tumours (median difference = −0.075 log2 units, p = 0.6225), suggesting no evidence of an association between TP53 mutation status and CCNB1 expression in this cohort.
