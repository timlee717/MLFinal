# NGF or BDNF? Telling Two Growth Factors Apart from Single-Neuron Signaling Profiles

DS 4021 final project. Group members: Timothy Lee, Nathan Myers.

**Research question:** Can machine-learning models tell apart rat sympathetic neurons stimulated for 30 minutes with NGF from those stimulated with BDNF using their single-cell signaling profiles?

**Why this matters:** Sympathetic neurons control involuntary body functions such as heart rate and blood pressure, and during development they depend on NGF to survive. NGF keeps them alive through its receptor TrkA. BDNF cannot activate the Trk receptors on these neurons. Instead, it acts through the p75NTR receptor and can trigger cell death [1]. Neurons that receive strong NGF signals even release BDNF that kills weaker neighbors [2]. This competition decides how many neurons survive and how well each organ is connected to the nervous system. If a model can tell NGF-treated from BDNF-treated neurons using signaling measured only 30 minutes after exposure, the "survive" and "die" signals already differ in individual cells long before any cell dies. The markers that drive the separation point to where the two pathways diverge. (This dataset does not measure survival itself, only early signaling.)

[1] S. X. Bamji *et al.*, "The p75 neurotrophin receptor mediates neuronal apoptosis and is essential for naturally occurring sympathetic neuron death," *J. Cell Biol.*, vol. 140, no. 4, pp. 911–923, 1998. [doi:10.1083/jcb.140.4.911](https://doi.org/10.1083/jcb.140.4.911)

[2] C. D. Deppmann *et al.*, "A model for neuronal competition during development," *Science*, vol. 320, no. 5874, pp. 369–373, 2008. [doi:10.1126/science.1152677](https://doi.org/10.1126/science.1152677)

The data come from an unpublished imaging mass cytometry (IMC) experiment on cultured rat superior cervical ganglion (SCG) cells. This project uses two of the experiment's five treatments: 30-minute nerve growth factor (NGF, `N`) and 30-minute brain-derived neurotrophic factor (BDNF, `B`). See [CLAUDE.md](CLAUDE.md) for the full experiment, marker panel and data notes.

## Main result

All three models were tuned and compared on the same training set (2,688 neurons, 8 images) with the same 4 image-level CV folds. The PyTorch neural network had the highest mean CV ROC-AUC and was selected, refit on the entire training set, and scored once on the held-out reporting set (672 neurons, images `B_1_04` and `N_1_05`):

| Model | CV ROC-AUC | CV balanced accuracy | Reporting-set ROC-AUC | Reporting-set balanced accuracy |
|---|---|---|---|---|
| ElasticNet logistic regression | 0.937 ± 0.027 | 0.881 ± 0.046 | – | – |
| Random forest | 0.971 ± 0.020 | 0.921 ± 0.047 | – | – |
| **Neural network (selected)** | **0.977 ± 0.014** | **0.928 ± 0.026** | **0.951** | **0.895** |

Only the selected model is evaluated on the reporting set. Details are in `NOTEBOOKS/04_final_reporting_set_evaluation.ipynb` and `final_report.pdf`.

## Abbreviations

**Project and methods**

| Abbreviation | Meaning |
|---|---|
| NGF | Nerve growth factor |
| BDNF | Brain-derived neurotrophic factor |
| IMC | Imaging mass cytometry: antibodies tagged with metal isotopes are imaged by laser ablation and mass spectrometry, giving one intensity image per marker |
| SCG | Superior cervical ganglion, the source of the sympathetic neurons |
| ROI | Region of interest: one 1 mm × 1 mm image. Used here as "image" |
| KCl | Potassium chloride, added to the deprivation medium |
| CV | Cross-validation |
| ROC-AUC | Area under the receiver operating characteristic curve |

**Markers used as features** (a `p-` prefix means the phosphorylated, activated form of the protein)

| Abbreviation | Meaning |
|---|---|
| Tuj1 | Antibody against neuron-specific βIII-tubulin |
| TrkA | Tropomyosin receptor kinase A, the main NGF receptor |
| p-Tyr | Phosphotyrosine (broad tyrosine-phosphorylation readout) |
| p-Akt S473 / T308 | Akt kinase phosphorylated at serine 473 / threonine 308 |
| p-PLCγ2 | Phospholipase C gamma 2 |
| p-S6 | Ribosomal protein S6 |
| p-CREB | cAMP response element-binding protein |
| p-NFκB | Nuclear factor kappa B |
| p-ATM | Ataxia telangiectasia mutated kinase |
| c-Fos | Protein from an immediate early gene, a marker of recent cell activation |
| H3K9ac | Histone H3 acetylated at lysine 9 |
| Ir191 | Iridium-191 DNA stain (marks the nucleus) |

Markers excluded from the features (TH = tyrosine hydroxylase, p75NTR = p75 neurotrophin receptor, Ret = "rearranged during transfection" receptor, p-c-Jun, cleaved caspase-3) are explained under Datasets below.

## Repository contents

### Software and platform

| Item | Version |
|---|---|
| Python | 3.13 (last run with 3.13.9) |
| Jupyter notebooks | JupyterLab 4.6 with the ipykernel 7.4 Python kernel |
| Packages | pandas 3.1, numpy 2.5, scikit-learn 1.9, matplotlib 3.11, seaborn 0.13, PyTorch 2.15 (CPU only, no GPU needed) |
| Packages only for `scripts/build_cell_table.py` | tifffile, scipy, scikit-image |
| Operating system | macOS 15.7 |

These are the versions we last ran everything with. `requirements.txt` lists the minimum versions.

**Setup.** Install the packages from the repo root with either tool:

```bash
# uv
uv venv --python 3.13 && source .venv/bin/activate && uv pip install -r requirements.txt

# pip (e.g. inside an Anaconda environment with Python 3.13)
pip install -r requirements.txt
```

### Map of the repository

```
.
├── README.md
├── CLAUDE.md                     dataset handoff notes (experiment, markers, caveats)
├── requirements.txt              Python packages (minimum versions)
├── final_report.pdf              2-page final report (research question, methods, results, discussion)
├── report_src/
│   └── final_report.html         source of final_report.pdf (printed to PDF; uses the figure in OUTPUT/)
├── scripts/
│   ├── build_cell_table.py       builds the training/reporting CSVs below from the raw images and masks
│   └── make_cv_folds.py          builds cv_folds.csv from the training images in split_rois.csv
├── Data/
│   ├── reporting_set.csv         20% held-out set (2 whole images), used only once, in notebook 04
│   ├── training_set.csv          remaining 80% (8 images)
│   ├── split_rois.csv            which image went to which set
│   ├── cv_folds.csv              shared 4-fold CV assignment of the 8 training images (1 NGF + 1 BDNF per fold)
│   └── raw/
│       ├── metadata/
│       │   ├── fov_annotation.csv   one row per image (ROI): treatment, well, laser setting, image filename
│       │   ├── panel.csv            the 57 image channels in TIFF order
│       │   └── manifest.csv         ROI → mask file → source TIFF
│       ├── masks/                   16 NGF/BDNF segmentation masks (one per ROI, 1000×1000, uint32 labels)
│       ├── neuron_labels/
│       │   └── cell_neuron_assignments.csv   Well 1 neuron/non-neuron labels from the lab's gate
│       └── images/                  raw 57-channel TIFFs (local only, not in GitHub, see below)
├── NOTEBOOKS/
│   ├── README.md
│   ├── 01_descriptive_analysis.ipynb         group: exploratory figures and summary statistics (training set only)
│   ├── 02_student1_logreg_rf.ipynb           Nathan (Student 1): ElasticNet logistic regression + random forest
│   ├── 03_student2_pytorch_nn.ipynb          Tim (Student 2): PyTorch neural network
│   └── 04_final_reporting_set_evaluation.ipynb   group: model comparison, final fit, reporting-set evaluation
└── OUTPUT/                                   figures and tables
    ├── README.md
    ├── eda_neurons_per_image.png / .csv      neurons per training image and CV fold
    ├── eda_summary_stats_by_class.csv        summary statistics of all 34 features by treatment
    ├── eda_skewness_and_zeros.csv            skewness and share of zeros, raw vs arcsinh
    ├── eda_arcsinh_histograms.png            raw vs arcsinh histograms for example markers
    ├── eda_boxplots_nuc.png / _ring.png      nucleus / ring marker boxplots by treatment
    ├── eda_boxplots_shape_crowding.png       shape and crowding boxplots by treatment
    ├── eda_per_image_medians.png             image-to-image variation of each marker
    ├── eda_image_level_separation.csv        treatment gap vs within-treatment image spread
    ├── eda_correlation_heatmap.png           correlations between the 34 features
    ├── eda_univariate_auc.png / .csv         single-feature ROC-AUC (overall and weakest fold)
    ├── eda_pca.png                           PCA of all features, colored by treatment and by image
    ├── student1_logreg_heatmap.png           logistic regression tuning results
    ├── student1_rf_heatmap.png               random forest tuning results
    ├── student1_confusion_matrices.png       out-of-fold confusion matrices, both models
    ├── student1_roc_curves.png               ROC curves per validation fold, both models
    ├── student1_logreg_coefficients.png      logistic regression coefficients
    ├── student1_rf_importances.png           random forest feature importances
    ├── student1_logreg_cv_results.csv        all 30 logistic regression settings
    ├── student1_rf_cv_results.csv            all 36 random forest settings
    ├── student1_model_comparison.csv         best settings and mean ± SD for each model
    ├── student1_per_fold_scores.csv          fold-by-fold scores for both models
    ├── student1_best_params.json             best hyperparameters (for the reporting-set notebook)
    ├── student2_nn_cv_results.csv            all 180 neural network settings (architecture, dropout, lr, weight decay, epochs)
    ├── student2_nn_heatmap.png               neural network tuning results
    ├── student2_nn_epochs.png                mean CV ROC-AUC vs number of training epochs
    ├── student2_nn_learning_curves.png       training/validation loss and ROC-AUC per epoch, each fold
    ├── student2_nn_seed_check.csv            selected network re-trained with 6 random seeds
    ├── student2_nn_confusion_matrix.png      out-of-fold confusion matrix
    ├── student2_nn_roc_curves.png            ROC curves per validation fold
    ├── student2_nn_permutation_importance.png / .csv   permutation feature importance on held-out folds
    ├── student2_model_comparison.csv/.png    neural network summary, and all three models fold by fold
    ├── student2_per_fold_scores.csv          fold-by-fold neural network scores
    ├── student2_all_models_per_fold.csv      fold-by-fold scores for all three models side by side
    ├── student2_best_params.json             best neural network hyperparameters
    ├── student2_nn_final_model.pt            trained network + preprocessing statistics (for the reporting-set notebook)
    ├── final_cv_model_comparison.csv         CV ROC-AUC and balanced accuracy (mean, SD) of the three tuned models
    ├── final_nn_training_loss.png            training loss of the final network on the entire training set
    ├── final_reporting_set_metrics.csv       final model on the reporting set: ROC-AUC, balanced accuracy, accuracy, sensitivity, specificity, precision
    ├── final_reporting_confusion_roc.png     confusion matrix and ROC curve on the reporting set
    ├── final_reporting_predicted_proba.png   predicted probabilities by reporting image
    ├── final_reporting_per_image.csv         accuracy and confidence for each reporting image
    ├── final_reporting_image_check.csv       reporting images vs training images on the top features
    └── final_reporting_seed_check.csv        reporting-set scores of the selected network retrained with 6 seeds
```

The `mask_file` paths in `manifest.csv` are relative to `Data/raw/`. `manifest.csv` and `fov_annotation.csv` still list all 40 ROIs; only the NGF/BDNF masks are kept here.

**Raw images:** the 40 TIFFs (~217 MB each, 8.5 GB total) are too large for GitHub and are gitignored. Download them from [Google Drive](https://drive.google.com/drive/folders/1uI9Ybl1xGFKAJdR3-ZetKnKaAUxBWbwJ) into `Data/raw/images/` only if you want to rebuild the CSVs. The modeling notebooks only need `Data/training_set.csv`, `Data/cv_folds.csv` and `Data/reporting_set.csv`.

### How to reproduce

Run everything from the repo root after installing `requirements.txt`:

1. *(Optional, needs the raw images)* `python scripts/build_cell_table.py`, then `python scripts/make_cv_folds.py`. The CSVs in `Data/` are already included, so you can skip this step.
2. `NOTEBOOKS/01_descriptive_analysis.ipynb`: descriptive analysis of the training set.
3. `NOTEBOOKS/02_student1_logreg_rf.ipynb` and `NOTEBOOKS/03_student2_pytorch_nn.ipynb`: tune each model with the shared CV folds. They save their CV results to `OUTPUT/`.
4. `NOTEBOOKS/04_final_reporting_set_evaluation.ipynb`: compare the CV results, retrain the selected model and score the reporting set. It reads the files saved in step 3.

Every notebook sets seed 4021 and runs top to bottom on a CPU.

### Datasets

Built by `python scripts/build_cell_table.py` (about 10 seconds; it needs the raw images).

- **Rows:** one per gate-passing neuron in Well 1 of the 30-minute NGF (`N`) and BDNF (`B`) treatments. That is 3,360 neurons from 10 images. Well 2 has no neuron labels, so it is not used.
- **Split:** one NGF and one BDNF image are held out with a fixed seed (4021): `B_1_04` and `N_1_05`. That gives 672 reporting neurons (20.0%, 47.8% BDNF) and 2,688 training neurons (8 images, 56.7% BDNF).
- **Cross-validation folds:** `Data/cv_folds.csv` (built by `python scripts/make_cv_folds.py`, seed 4021) assigns the 8 training images to 4 folds, each holding out one NGF and one BDNF image. Every test fold therefore contains both classes, and no image is split between training and testing. Merge it onto `training_set.csv` by `roi`. Both modeling notebooks use these same folds.
- **Target:** `y` = 1 for BDNF, 0 for NGF (`treatment` holds the same information as text).
- **ID columns, not features:** `cell_id` (`<ROI>:<mask_label>`, traceable back to the image), `roi` (use as the group for cross-validation), `treatment`, `well`, `mask_label`, `centroid_x`, `centroid_y`.
- **Features (34):**
  - Mean intensity inside the nucleus mask (`_nuc`) and in a 3 µm ring around it (`_ring`) for Tuj1, H3K9ac, p-Akt S473, p-PLCγ2, p-Tyr, p-S6, c-Fos, p-ATM, TrkA, p-NFκB, p-Akt T308, p-CREB and Ir191.
  - Nucleus shape: `area_um2`, `perimeter`, `eccentricity`, `solidity`, `major_axis_length`, `minor_axis_length`.
  - Crowding: `n_neighbors_50um` and `nearest_neighbor_um`, counted over all segmented cells, not only neurons.
- **Left out on purpose:** TH, Ret and p75NTR, because the neuron gate used per-treatment cutoffs on them and they would leak the label. p-c-Jun and cleaved caspase-3 are left out because they are unreliable in this experiment.
- **Missing values:** 59 training neurons have no free ring pixels because they are fully surrounded by other cells, so their 13 `_ring` columns are empty. All models fill them with the training median inside the cross-validation pipeline.
- **Raw intensities:** values are raw ion counts with no transform. They are heavily right-skewed, so all models apply `arcsinh` to them inside the pipeline.

### Group member responsibilities

Group of two, following the Individual Component rubric:

| Member | Modeling task | Notebook |
|---|---|---|
| Nathan Myers | Student 1: penalized (ElasticNet) logistic regression AND random forest | `NOTEBOOKS/02_student1_logreg_rf.ipynb` |
| Timothy Lee | Student 2: neural network in PyTorch | `NOTEBOOKS/03_student2_pytorch_nn.ipynb` |

Both members use the same `training_set.csv`, the same cross-validation folds (`Data/cv_folds.csv`, grouped by image) and the same primary metric (ROC-AUC) so the models can be compared fairly.

Here is how we split up the group part:

**Nathan Myers** built the shared cross-validation folds (`Data/cv_folds.csv`, 1 NGF + 1 BDNF image per fold), added `requirements.txt` and wrote the first version of the README. Nathan also wrote and finished the descriptive analysis notebook (`NOTEBOOKS/01_descriptive_analysis.ipynb`) along with its EDA figures and tables. For the reporting-set notebook (`04`), Nathan wrote about the first half: the setup, the CV model comparison and model selection (sections 1-2), and then rebuilding the neural network pipeline and retraining it on the full training set (sections 3-4). Additionally, Nathan drafted about half of the final report in a shared Google Doc.

**Timothy Lee** reorganized the lab dataset for this project, built the neuron table (`scripts/build_cell_table.py`) and made the image-level training/reporting split. Timothy re-ran the descriptive analysis notebook top to bottom to check that it runs cleanly. For notebook `04`, Timothy wrote the second half: scoring the reporting set once with the metrics table, confusion matrix and ROC curve (sections 5-6), checking results per image and comparing the two reporting images to the training images (6.1-6.2), retraining with 6 seeds as a stability check (section 7) and writing the summary and limitations (section 8). Furthermore, Timothy finished the final report and exported it as `final_report.pdf`, then added the main result to the README, updated the repository map with every output file and did a last check that everything is complete and consistent.
