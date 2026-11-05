# Deepchecks Demo — SE4AI

Lab notebook for the *Software Engineering for AI-enabled Systems* (SE4AI) course, showing how to use [Deepchecks](https://docs.deepchecks.com/stable/) for data quality assurance on:

- **tabular data** (Iris dataset): individual checks, built-in suites, customized suites, custom suites;
- **image data** (a small sample of the RGB [EuroSAT](https://github.com/phelber/eurosat) dataset): the train-test validation suite.

## Setup

The project is managed with [uv](https://docs.astral.sh/uv/), which also installs the right Python version (3.12) for you.

Clone this repository and install the dependencies with `uv sync`: this creates a virtual environment in `.venv/` with everything needed, including PyTorch (CPU-only build on Linux/Windows).

## Run the notebook

```bash
uv run jupyter lab deepchecks_demo.ipynb
```

**VS Code users**: open the folder, open `deepchecks_demo.ipynb`, and select the `.venv` Python interpreter as the kernel ("Select Kernel" → "Python Environments" → `.venv`).

The image-data section downloads the EuroSAT dataset (~90 MB) the first time it runs, into `data/`, and builds a small train/test sample in `EuroSAT/`.

## Notes on dependency pins

Deepchecks 0.19.1 (December 2024) is the latest release and is not compatible with some recent libraries, so `pyproject.toml` pins `numpy<2`, `scikit-learn<1.8`, and `setuptools<80.9`.
