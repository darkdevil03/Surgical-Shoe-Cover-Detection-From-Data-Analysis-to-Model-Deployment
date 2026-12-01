# Surgical Shoe Cover Detection

A practical, theory-backed computer-vision curriculum that takes one project from dataset analysis through oriented-bounding-box (OBB) model training, evaluation, and local image/video inference. The notebook also examines an experimental person-to-shoe-cover overlap heuristic; its output is not a clinical or automated safety determination.

## Repository contents

- `Surgical_Shoe_Cover_Detection.ipynb` — the sequential, five-stage learning and implementation path.
- `datasets/shoe_cover_obb/data.yaml` — tracked dataset split and class configuration; dataset images and labels may be excluded from Git.
- `docs/` — project documentation and the archived legacy pipeline snapshot.
- `data/archives/` — source dataset archives (local-only).
- `data/external_test_cases/` — local image/video examples (local-only).
- `models/pretrained/` — local pretrained Ultralytics weights.
- `models/checkpoints/historical/` — historical training outputs; not a verified current baseline.
- `requirements.txt` — Python package dependencies.

## Project layout

This is currently a notebook-first project: the root notebook contains the data audit, annotation checks, training, evaluation, inference, and export workflow. Directory names use lowercase `snake_case`; dataset splits use the conventional `train/`, `val/`, and `test/` names. Reusable Python modules can be extracted into `src/shoe_cover_detection/` as the workflow is modularized; no placeholder package is added while the implementation still lives in the notebook.

```text
.
├── datasets/
│   ├── shoe_classification/         # auxiliary footwear images
│   └── shoe_cover_obb/              # target OBB dataset and data.yaml
├── data/
│   ├── archives/                    # original dataset archives (ignored)
│   └── external_test_cases/         # local inference examples (ignored)
├── docs/                            # project documents and legacy snapshot
├── models/
│   ├── checkpoints/historical/      # prior training runs (ignored)
│   └── pretrained/                  # downloaded model weights (ignored)
├── README.md
├── requirements.txt
└── Surgical_Shoe_Cover_Detection.ipynb
```

## Setup

Use a Python environment supported by the installed PyTorch and Ultralytics releases, then install the dependencies from the repository root:

```powershell
python -m pip install -r requirements.txt
```

For GPU acceleration, install the PyTorch build that matches your CUDA/driver setup using the official PyTorch installation selector. The notebook can run on CPU, but training and inference will be slower. Open `Surgical_Shoe_Cover_Detection.ipynb` in Jupyter or a compatible IDE and run the cells in order from the top. The notebook uses the repository-relative dataset YAML and does not rewrite it.

## Learning stages

1. **Problem framing and data audit** — object detection versus OBB, target definition, data provenance, split roles, image readability/dimensions, class counts, duplicate checks, and representative visualizations.
2. **Annotation quality and preparation** — normalized OBB label validation, image/label pairing, class and split checks, leakage review, and safe treatment of unlabeled images.
3. **Baseline and controlled experiments** — seeded `yolov8n-obb.pt` transfer-learning baseline, saved configuration and curves, then an optional one-factor-at-a-time tuning experiment.
4. **Evaluation and error analysis** — validation-based selection, confidence/IoU analysis, error galleries, final held-out test evaluation, and separate review of the person/cover heuristic.
5. **Local inference and export** — run a saved checkpoint on sample images/video, record artifact/runtime details, and optionally export and compare a TorchScript artifact.

Each stage explains the goal and essential theory, runs focused project code, and provides expected outputs and interpretation guidance. Full training is gated by the preflight and annotation checks; do not bypass them by inventing empty labels or mixing unlabeled footwear into validation/test data.

## Dataset

Dataset images and labels may be excluded from Git because of their size and licensing restrictions. Obtain authorized, correctly labeled ShoeCover data and place it in this structure (the tracked `data.yaml` configures the image split paths):

```text
datasets/
├── shoe_cover_obb/
│   ├── data.yaml
│   ├── train/images/
│   ├── train/labels/
│   ├── val/images/
│   ├── val/labels/
│   ├── test/images/
│   └── test/labels/
└── shoe_classification/
    ├── train/
    └── val/
```

The shoe-cover data YAML uses split paths relative to its dataset directory. The notebook reports missing paths, unreadable images, unpaired labels, malformed OBB rows, and likely leakage, then stops training when its checks fail. It does not silently rewrite the configuration. The optional `datasets/shoe_classification/` contains ordinary footwear without shoe-cover labels; it is not target ground truth, a validation set, or a test set, and the notebook does not automatically merge it into the target dataset. Only use negative examples after explicit human review and a documented split protocol.

If the dataset is missing, restore the authorized image/label files under `datasets/shoe_cover_obb/` before training. Do not edit the YAML paths to point at a workstation-specific location. Keep private datasets, external test media, and trained weights outside version control unless you have permission and a clear reason to publish them.

## Running the curriculum

1. Install the requirements and open `Surgical_Shoe_Cover_Detection.ipynb` with the project root as the working directory (the notebook also searches parent directories for the repository dataset config).
2. Run cells from top to bottom. Review the Stage 1 audit and Stage 2 label/split checks before proceeding.
3. If preflight reports missing or invalid target labels, resolve the data issue first. Training and evaluation cells will skip rather than start an invalid experiment.
4. With authorized, fully labeled train/validation data, run the baseline and compare candidates using validation data. The test split is reserved for the final report and is not used for tuning or threshold selection.
5. Review the final local inference/export stage. It uses `data/external_test_cases/` examples when present; outputs and reports are written under `runs/shoe_cover_curriculum/` and are ignored by Git.

Historical checkpoints under `models/checkpoints/historical/` are not a verified baseline for the current YAML because their saved configurations refer to older absolute paths. The notebook labels any historical-checkpoint fallback as provenance-unverified and uses it only for qualitative local inference, not current validation/test claims.

## Outputs and model weights

The notebook creates annotated media, training/evaluation results, and optional export artifacts locally. Generated outputs, model weights, tuning runs, archives, and external test cases are ignored by `.gitignore`. Before training, place `yolov8n-obb.pt` in `models/pretrained/`; the optional person-association review also uses `yolov8n.pt` from that folder. Trained checkpoints are not included in this repository. Export compatibility and runtime depend on the installed software and hardware. This project demonstrates local reproducible inference only—not cloud hosting, production API infrastructure, compliance certification, or clinical readiness.
