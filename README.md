# Machine Learning Prediction of Thermoelectric ZT

This repository contains the Jupyter notebook used for machine learning-based prediction of the maximum thermoelectric figure of merit (*ZT*) and screening of cation dopants in Bi–Te–S thermoelectric materials.

## Notebook

- [`ZT_prediction_ML.ipynb`](ZT_prediction_ML.ipynb) — preprocessing of Starrydata curves, calculation of Magpie composition descriptors, Random Forest regression with five-fold cross-validation, feature importance analysis, dopant screening, and visualization (including PCA-based applicability-domain analysis).

## Input data

The notebook requires **`starrydata_curves.csv`**, obtained from [Starrydata](https://starrydata.nims.go.jp/). The data are not included in this repository.

Download the **full (unsplit) curves dataset** from the [official Starrydata dataset downloads](https://starrydata.github.io/starrydata_datasets/). If provided as `.csv.gz`, decompress the file and place it in the notebook's working directory as `starrydata_curves.csv`.

The data source and original download date are specified in the accompanying manuscript. Because the database is updated, using a different dataset snapshot may produce different results.

## Requirements

Python 3 and the following packages:

```bash
pip install numpy pandas scipy scikit-learn matplotlib pymatgen matminer
```

## Usage

1. Place `starrydata_curves.csv` in the working directory.
2. Open the notebook in Jupyter or Google Colab and run the cells **in order**, from top to bottom.
3. Model evaluation statistics are printed, and the plots are saved as `.tiff` files in the working directory.

The notebook uses fixed Random Forest hyperparameters by default (`RUN_GRID_SEARCH = False`). For dopant-screening predictions, the auxiliary variables p/n, peak_category, and monotonic were fixed to 0, corresponding to the intended low-temperature n-type thermoelectric system.

## Citation

If you use this code in your research, please cite the associated publication:

Dopant Engineering Coupled with Defect-Informed Compositional Control for High Thermoelectric Performance in n-Type S-Substituted Bi2Te3.

*Nano Energy*.

https://doi.org/10.1016/j.nanoen.2026.112697
