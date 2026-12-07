# Facial Age Estimation Benchmark

A reproducible environment for benchmarking facial age estimation models, starting with MiVOLO v2.

This public repository holds the environment and the model setup: a GPU-ready dev container, the Python dependency set and the MiVOLO v2 model files. Datasets and experiment results are not included.

## What is inside

| Path | Purpose |
|---|---|
| `.devcontainer/` | Dockerfile and dev container config (Python 3.10, PyTorch built for CUDA 12.1) |
| `requirements.txt` | Benchmark dependencies: PyTorch, timm, OpenCV, scikit-learn, pandas, matplotlib and MLflow |
| `third_party/mivolov2_d1_384/` | MiVOLO v2 model code and config as published on Hugging Face; the weights are tracked with Git LFS |
| `model_wrappers/` | Package reserved for wrappers that give every model the same interface (empty in this public version) |

## Run with Docker

Build the image:

```bash
docker build -t aging-prediction -f .devcontainer/Dockerfile .
```

Start a container with GPU access and a larger shared memory segment:

```bash
docker run --gpus all --shm-size 8g -it --rm -v "$PWD":/workspace aging-prediction /bin/bash
```

On Windows `cmd`, use `%CD%` in place of `"$PWD"`. Inside the container the code is mounted at `/workspace`, and `pip list` shows the installed packages.

## Use as a dev container

Open the folder in VS Code and choose **Reopen in Container**. The configuration in `.devcontainer/devcontainer.json` builds the same image.

## Model

MiVOLO v2 is a multi-input transformer for age and gender estimation by Maksim Kuprashevich, Grigorii Alekseenko and Irina Tolstykh. The model card, license and citation details are in `third_party/mivolov2_d1_384/README.md`.

- Code: <https://github.com/WildChlamydia/MiVOLO>
- Weights and model card: <https://huggingface.co/iitolstykh/mivolo_v2>
