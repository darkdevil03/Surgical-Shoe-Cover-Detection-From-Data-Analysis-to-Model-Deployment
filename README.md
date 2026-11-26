# Surgical Shoe Cover Detection

A YOLO-based pipeline for training an oriented-bounding-box (OBB) shoe-cover detector and checking shoe-cover use in images and videos. The notebook also uses a person detector to associate shoe-cover detections with people and can save annotated media and video snapshots.

## Repository contents

- `Surgical_Shoe_Cover_Detection.ipynb` — training, tuning, and image/video inference workflow.
- `Dataset/ShoeCover.yolov8-obb_shoe_only/data.yaml` — dataset split and class configuration. Dataset images and labels are not included.
- `Doc/` — project documentation.
- `Shoe_cover_detection_version.txt` — pipeline version notes.
- `requirements.txt` — Python package dependencies.

## Setup

Use a Python environment supported by PyTorch and Ultralytics, then install the dependencies:

```powershell
python -m pip install -r requirements.txt
```

For GPU acceleration, install the PyTorch build that matches your CUDA/driver setup using the official PyTorch installation selector. The notebook can also run on CPU, but model training will be slower. Open the notebook in Jupyter or a compatible IDE and run its cells.

## Dataset

Dataset files are intentionally excluded from Git because of their size and potential licensing restrictions. Obtain the datasets separately and place them in the expected structure:

```text
Dataset/
├── ShoeCover.yolov8-obb_shoe_only/
│   ├── data.yaml
│   ├── train/images/
│   ├── train/labels/
│   ├── valid/images/
│   ├── valid/labels/
│   ├── test/images/
│   └── test/labels/
└── shoe-dataset/
    ├── training/
    └── validation/
```

The shoe-cover data YAML uses split paths relative to its dataset directory. The `shoe-dataset` folder is an optional source of background footwear images used by the notebook's dataset-merging step.

Before running the notebook, update the dataset directory variables in its `main()` function to match this repository's `Dataset/` paths. The current notebook still contains absolute paths from the original workstation. Keep private datasets, test media, and trained weights outside version control unless you have permission and a clear reason to publish them.

## Outputs and model weights

The notebook creates annotated images/videos and training results locally. Generated outputs, model weights, tuning runs, archives, and external test cases are ignored by `.gitignore`. Ultralytics may download its base model weights on first use; trained checkpoints are not included in this repository.
