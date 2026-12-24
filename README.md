# Recommendation System

**Language:** Python  
**Area:** Personalised recommendation

## Overview

This repository explores personalised recommendation through a focused, reproducible Python project. The aim is to understand the underlying algorithms, implement the important components clearly, and evaluate the results rather than treating a machine-learning library as a black box.

## Objectives

- [ ] Create a user-item interaction data model.
- [ ] Implement a popularity-based baseline.
- [ ] Implement user-based and/or item-based collaborative filtering.
- [ ] Generate top-N recommendations while excluding seen items.
- [ ] Evaluate with ranking metrics such as precision@k and recall@k.

## Planned project structure

```text
recommendation-system/
├── data/
│   └── README.md
├── examples/
├── src/
├── tests/
├── .gitignore
└── README.md
```

## Requirements

The planned dependencies are:

- `NumPy`
- `pandas`
- `pytest`

Use a virtual environment and install only the dependencies needed by the implementation. A pinned `requirements.txt` or `pyproject.toml` should be added when the implementation is created.

## Setup

```bash
python -m venv .venv
```

Activate it:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

Install the project dependencies once the dependency file is available:

```bash
pip install -r requirements.txt
```

## Data

A ratings or interaction dataset with user IDs, item IDs, and optional ratings.

See [`data/README.md`](data/README.md) for data handling guidance. Do not commit secrets, private datasets, or large generated files.

## Running

The implementation and runnable examples will be documented here when the source code is added. The intended entry points will live in `examples/`.

## Testing

Tests will live in `tests/` and should be runnable with:

```bash
python -m pytest
```

## Development principles

- Prefer readable, modular code over premature optimisation.
- Make experiments reproducible with fixed random seeds where applicable.
- Validate input shapes, types, and edge cases.
- Separate training, evaluation, and inference.
- Report meaningful metrics and explain their limitations.
- Document assumptions, design choices, and known limitations.

## Status

**Status:** Project scaffold and documentation prepared; implementation is the next step.

## Licence

Add a licence before publishing code. Also verify the licences of any datasets, pretrained weights, and third-party resources used by this project.
