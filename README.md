# FOXO1 nuclear translocation: image analysis of a public high-content screen

Python analysis of a public cell-imaging screen: finding nuclei, measuring where a GFP-tagged transcription factor sits in each of ~17,000 cells, fitting dose-response curves and checking assay quality, plus an accuracy check of the segmentation against hand-drawn outlines and a deep-learning model (Cellpose).

**Author:** Prathyush Pothukuchi, cell biologist (Cambridge, UK). Code written with AI assistance; analysis choices, checks and interpretation are my own.

## The question

When PI3K signalling is blocked, the transcription factor FOXO1 moves from the cytoplasm into the nucleus. Using public images of cells expressing FOXO1-GFP:

1. Does PI3K inhibition (wortmannin, LY294002) drive FOXO1 into the nucleus in a dose-dependent way, and with what potency (EC50)?
2. How good is this as a screening assay (Z′)?
3. How accurate is the nucleus-finding step, and is it good enough for this readout?

## Key results

| Drug | Readout | EC50 (dataset units) | Z′ |
|---|---|---|---|
| Wortmannin | % cells translocated | 6.35 | 0.94 |
| LY294002 | % cells translocated | 2.59 | 0.91 |
| Wortmannin | median nucleus/cytoplasm ratio | 11.5 | 0.81 |
| LY294002 | median nucleus/cytoplasm ratio | 4.91 | 0.72 |

- Both drugs move FOXO1-GFP into the nucleus dose-dependently (Hill slope about 3).
- Assay quality reproduces the published values: Z′ of 0.94 and 0.91 for % translocated vs 0.94 and 0.90 reported (Logan & Carpenter, 2010).
- The results are robust: changing the expression cut-off from 1,000 to 3,000 changes EC50s by under 2% and Z′ by 0.02 or less.
- Segmentation accuracy on 50 hand-annotated test images (5,720 nuclei): the classic method reaches F1 0.85; Cellpose reaches 0.94. The classic method is fit for purpose here, because each well's readout is a median over ~180 cells and the drug effect is large.

![Dose-response curves](Figures/dose_response.png)

*Dose-response for both readouts. Dots are individual wells; lines are four-parameter logistic fits.*

![Segmentation comparison](Figures/segmentation_comparison.png)

*One test image: hand-drawn outlines (156 nuclei), classic method (159) and Cellpose (151). The classic count looks almost perfect, yet object-by-object matching shows 35 errors that cancel out in the count; Cellpose makes 8.*

## Notebooks

| Notebook | What it does | Open |
|---|---|---|
| [01_FOXO1_translocation_analysis](01_FOXO1_translocation_analysis.ipynb) | Plate layout check → nucleus segmentation → per-cell nucleus/cytoplasm ratio → per-well readouts → dose-response (EC50) and Z′ | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prathyush-pothukuchi/foxo1-translocation-image-analysis/blob/main/01_FOXO1_translocation_analysis.ipynb) |
| [02_segmentation_accuracy](02_segmentation_accuracy.ipynb) | Classic segmentation vs Cellpose vs hand-drawn outlines: precision, recall, F1 | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prathyush-pothukuchi/foxo1-translocation-image-analysis/blob/main/02_segmentation_accuracy.ipynb) |

## Method in brief

- **Nuclei:** Gaussian smoothing (sigma 2), Otsu threshold, distance-transform watershed (min_distance 7, chosen after comparing 5 and 7), small objects removed.
- **Per cell:** FOXO1-GFP in the nucleus vs a 5-pixel cytoplasm ring, background-subtracted; readout = nucleus ÷ cytoplasm.
- **Quality filter:** cells with very low total GFP removed (integrated intensity over the whole cell, which does not depend on where the GFP sits); about 2% of cells.
- **Per well:** median ratio, and % of cells above a threshold set from untreated cells (95th percentile, ratio 1.28).
- **Analysis:** four-parameter logistic fits per drug and readout; Z′ from control wells; sensitivity check on the filter.
- **Accuracy check:** predicted nuclei matched to hand-drawn ones at IoU ≥ 0.5; precision, recall, F1.

Plate map checked before analysis: control positions differ between the two drugs (wortmannin rows: negatives in columns 1–2, positive in column 12; LY294002 rows: positive in column 1, negatives in columns 2 and 12).

## Limitations

- Dose units are not stated in the dataset (likely nM for wortmannin and µM for LY294002), so EC50s are reported in dataset units.
- Dose always increases left to right across the plate, so dose and plate position are confounded.
- The % translocated threshold comes from the same negative wells used to calculate Z′.
- Some touching nuclei remain merged with the classic method.
- Cellpose's training data partly overlaps BBBC039, so its accuracy here may be somewhat optimistic.

## How to run

Click an **Open in Colab** button above, then **Runtime → Run all**. The notebooks download the public data themselves. They save files to Google Drive (folder `MyDrive/proofB`); allow Drive access when asked, or change that path. Notebook 02 installs Cellpose (`cellpose<4`), which takes a few minutes; if it fails to import, restart the session and run again.

## Data and licences

- **BBBC013** (FOXO1/FKHR-GFP translocation), Broad Bioimage Benchmark Collection, CC BY 3.0: https://bbbc.broadinstitute.org/BBBC013
- **BBBC039** (U2OS nuclei with hand-drawn outlines), Broad Bioimage Benchmark Collection, CC0: https://bbbc.broadinstitute.org/BBBC039
- Ljosa V, Sokolnicki KL, Carpenter AE. Annotated high-throughput microscopy image sets for validation. *Nature Methods* 9, 637 (2012).
- Stringer C, Wang T, Michaelos M, Pachitariu M. Cellpose: a generalist algorithm for cellular segmentation. *Nature Methods* 18, 100–106 (2021).
- Code in this repository: MIT licence.
