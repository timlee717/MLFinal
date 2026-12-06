# NOTEBOOKS

All project notebooks, numbered in the order they should be run. Open them from this folder: every notebook reads data with paths relative to it, such as `../Data/training_set.csv`.

| Notebook | Who | What it does |
|---|---|---|
| `01_descriptive_analysis.ipynb` | Group | Exploratory figures and summary statistics of the training set (the reporting set is never loaded) |
| `02_student1_logreg_rf.ipynb` | Nathan Myers (Student 1) | Tunes ElasticNet logistic regression and a random forest with the shared 4-fold, image-level CV |
| `03_student2_pytorch_nn.ipynb` | Timothy Lee (Student 2) | Tunes a feedforward neural network in PyTorch with the same CV folds |
| `04_final_reporting_set_evaluation.ipynb` | Group | Compares the three models' CV results, retrains the selected model on the full training set and scores it once on the reporting set |

Notebook 04 reads the CV results that notebooks 02 and 03 save to `OUTPUT/`, so run those two first.
