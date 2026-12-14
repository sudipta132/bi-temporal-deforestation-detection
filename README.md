# Bi-Temporal Siamese CNN for Deforestation Monitoring

This repository assembles the most complete local project snapshot found in the supplied folders: the OSCD dataset, processed arrays, four executed research notebooks, model checkpoints, figures, result files, and a local manuscript candidate (excluded from Git until release rights are confirmed). The original folders remain unchanged.

> **Research scope needs correction before public release.** The project currently uses the Onera Satellite Change Detection (OSCD) dataset. The dataset's official page describes its pixel labels as urban changes such as new buildings and roads. Those labels do not establish deforestation ground truth. Results from this project should therefore be described as OSCD urban change-detection results unless a forest-specific labeled dataset and evaluation are added. The manuscript uses deforestation framing, so its claims and dataset need to be reconciled.

## Pipeline

1. `3_Code/notebooks/01_oscd_preprocessing.ipynb` loads the 13 Sentinel-2 bands and binary change masks, then saves per-city arrays. Its saved output shows all 24 cities processed.
2. `3_Code/notebooks/02_patch_generation.ipynb` extracts 128 × 128 patches and creates combined train/test arrays.
3. `3_Code/notebooks/03_siamese_cnn_training.ipynb` trains the shared-encoder Siamese segmentation model for 15 epochs with weighted binary cross-entropy. The saved run selected epoch 9 by validation IoU.
4. `3_Code/notebooks/04_generate_figures.ipynb` generates example, prediction, and training figures and writes a metrics summary.

Open Jupyter from this repository, then run the notebooks in order. Install the listed packages with `python -m pip install -r requirements.txt`. Dependency versions and the original Python/PyTorch environment were not recorded, so the requirements are unpinned.

## Saved 15-epoch result

The notebook output and matching `current_15_epoch_run` files report test loss **1.7373**, accuracy **0.9027**, IoU **0.2651**, and F1 **0.4013**. The best validation IoU is **0.1509** at epoch **9**. These are reported saved results, not a new independent reproduction.

An older project snapshot reports different test metrics (loss **2.1936**, accuracy **0.9345**, IoU **0.2802**, F1 **0.4125**) and contains a 50-epoch history. It is preserved under `5_Figures/training_results/previous_project_snapshot/`; do not combine it with the 15-epoch run.

The training notebook creates validation data by randomly splitting training patches. Because nearby patches can be spatially related, a scene-level validation split should be evaluated before treating the reported metrics as a reliable generalization estimate.

## Data and GitHub

The OSCD dataset and all derived `.npy`/`.tif` arrays are present locally in the project copy but excluded from Git by `.gitignore`. This keeps the working folder useful while preventing a large dataset push by accident. To use the notebooks in a fresh clone, obtain OSCD from its [official source](https://rcdaudt.github.io/oscd/) and place it under `1_Dataset/Raw data/OSCD/`. The OSCD notice included with the local data says the change maps are CC BY-NC-SA and the imagery contains modified Copernicus data; check the applicable terms before redistributing any source or derived data. Cite the dataset paper when using OSCD.

The manuscript and supporting PDFs are present in the local working copy but excluded from Git until their public-release permissions are confirmed.

## Contents

- `1_Dataset/` — local OSCD snapshot and download/terms notes.
- `2_Processed_data/` — local preprocessing and 128-pixel patch arrays; large arrays are Git-ignored.
- `3_Code/notebooks/` — the four most complete pipeline notebooks.
- `3_Code/saved_models/current_15_epoch_run/` — checkpoints corresponding to the curated run.
- `3_Code/saved_models/previous_project_snapshot/` — older/different checkpoints retained separately.
- `4_Manuscript/` — one local copy of the manuscript candidate and a supporting preparation memo; PDFs are Git-ignored pending release permission.
- `5_Figures/` — figures, current run metrics, and archived older results.

No standalone `.py` scripts, project code license, or pinned dependency file were found. Choose a license for the project-authored code and confirm manuscript release rights before publishing.



## OSCD citation

Caye Daudt, R., Le Saux, B., Boulch, A., and Gousseau, Y. “Urban Change Detection for Multispectral Earth Observation Using Convolutional Neural Networks.” IEEE International Geoscience and Remote Sensing Symposium (IGARSS), 2018. https://doi.org/10.1109/IGARSS.2018.8518015


