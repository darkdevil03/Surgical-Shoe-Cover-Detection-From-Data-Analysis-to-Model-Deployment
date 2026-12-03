<div align="center">

<h1>Surgical Shoe Cover Detection</h1>

<p><strong>A notebook-first computer-vision learning project</strong></p>

<p>From dataset validation and oriented bounding boxes to model evaluation and local inference.</p>

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-Computer%20Vision-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Jupyter Notebook" src="https://img.shields.io/badge/Jupyter-Notebook%20Workflow-F37626?style=for-the-badge&logo=jupyter&logoColor=white">
  <img alt="Oriented Bounding Boxes" src="https://img.shields.io/badge/Detection-Oriented%20Bounding%20Boxes-2E8B57?style=for-the-badge">
</p>

</div>

---

> [!IMPORTANT]
> This repository is an educational computer-vision project. Its experimental person-to-shoe-cover overlap heuristic is not a clinical assessment, safety determination, or substitute for human review.

## Contents

- [Project overview](#project-overview)
- [Quick start](#quick-start)
- [Dataset setup](#dataset-setup)
- [Notebook workflow](#notebook-workflow)
- [Outputs and limitations](#outputs-and-limitations)
- [Repository structure](#repository-structure)

## Project overview

This project follows a five-stage workflow for surgical shoe-cover detection using oriented bounding boxes (OBBs). The notebook combines practical implementation with explanations of data quality, model training, evaluation, and local image/video inference.

| Stage | Focus |
| --- | --- |
| 1 | Problem framing and dataset audit |
| 2 | OBB annotation validation and data preparation |
| 3 | Reproducible baseline and controlled experiments |
| 4 | Evaluation, error analysis, and held-out testing |
| 5 | Local inference and optional model export |

Each stage explains its goal, runs focused project code, and describes expected outputs. Training is gated by dataset preflight and annotation checks; resolve reported data issues rather than bypassing those checks.

### Key files

| Path | Purpose |
| --- | --- |
| `Surgical_Shoe_Cover_Detection.ipynb` | Main, sequential learning and implementation workflow |
| `datasets/shoe_cover_obb/data.yaml` | Dataset split and class configuration |
| `documentation/` | Project documentation and archived legacy pipeline snapshot |
| `requirements.txt` | Python package dependencies |

## Quick start

Use a Python environment compatible with the installed PyTorch and Ultralytics releases. From the repository root, install the project dependencies:

```powershell
python -m pip install -r requirements.txt
```

For GPU acceleration, install a PyTorch build that matches your CUDA and driver setup using the official PyTorch installation selector. CPU execution is supported, but training and inference will be slower.

Open `Surgical_Shoe_Cover_Detection.ipynb` in Jupyter or a compatible IDE with the repository root as the working directory, then run cells from top to bottom. The notebook uses the repository-relative dataset configuration and does not rewrite it.

## Dataset setup

Dataset images and labels may be omitted from Git because of their size or licensing restrictions. Obtain authorized, correctly labeled ShoeCover data and place it in the following structure:

```text
datasets/
├── shoe_cover_obb/
│   ├── data.yaml
│   ├── train/
│   │   ├── images/
│   │   └── labels/
│   ├── val/
│   │   ├── images/
│   │   └── labels/
│   └── test/
│       ├── images/
│       └── labels/
└── shoe_classification/   # Optional ordinary-footwear images
    ├── train/
    └── val/
```

The shoe-cover YAML uses paths relative to its dataset directory. The notebook checks for missing paths, unreadable images, unpaired labels, malformed OBB rows, and likely leakage. It stops training when these checks fail and does not silently alter the configuration.

The optional `datasets/shoe_classification/` data contains ordinary footwear without shoe-cover labels. It is not target ground truth or a validation/test set, and the notebook does not merge it into the target dataset. Use negative examples only after human review and with a documented split protocol. Keep private datasets and external test media out of version control unless you have permission to publish them.

## Notebook workflow

1. Install dependencies and open the notebook from the project root.
2. Review the Stage 1 audit and Stage 2 annotation and split checks.
3. If preflight reports missing or invalid labels, resolve the data issue before continuing. Training and evaluation cells skip invalid experiments.
4. With authorized, fully labeled training and validation data, run the baseline and compare candidates using validation data. Reserve the test split for final evaluation—not tuning or threshold selection.
5. Review local inference and export. When available, examples are read from `data/external_test_cases/`; outputs are written under `runs/shoe_cover_curriculum/`.

If the dataset is missing, restore authorized image and label files under `datasets/shoe_cover_obb/`. Do not change the YAML to use workstation-specific paths.

## Outputs and limitations

Before training, place `yolov8n-obb.pt` in `models/pretrained/`. The optional person-association review also uses `yolov8n.pt` from that directory. The notebook creates annotated media, training and evaluation results, and optional export artifacts locally. Generated outputs, model weights, tuning runs, archives, and external test cases are ignored by Git; trained checkpoints are not included in the repository.

Historical checkpoints in `models/checkpoints/historical/` are not verified baselines for the current YAML because their saved configurations refer to older absolute paths. They may be used for qualitative local inference only—not for current validation or test claims.

Export compatibility and runtime depend on the installed software and hardware. This project demonstrates local reproducible inference only; it does not provide cloud hosting, production API infrastructure, compliance certification, or clinical readiness.

## Repository structure

```text
.
├── data/
│   ├── archives/                    # Local source archives (ignored)
│   └── external_test_cases/         # Local inference examples (ignored)
├── datasets/
│   ├── shoe_classification/         # Optional auxiliary footwear images
│   └── shoe_cover_obb/              # Target OBB dataset and data.yaml
├── documentation/                   # Project documents and legacy snapshot
├── models/
│   ├── checkpoints/historical/      # Historical training outputs (ignored)
│   └── pretrained/                  # Local pretrained weights (ignored)
├── runs/                            # Local experiment outputs (ignored)
├── README.md
├── requirements.txt
└── Surgical_Shoe_Cover_Detection.ipynb
```
