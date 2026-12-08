# VFX Dependency Guardian

A desktop tool that answers one production question:

> **Is this asset or shot using the latest published versions of everything it depends on?**

It reads a project's registry, asset packages and shot files, then flags every dependency that is **outdated**, **missing** or **invalid**. Built with Python and PySide6, with all data stored as JSON.

![Switching between Assets and Shots modes](docs/gifs/01_validation_modes.gif)

## Why I built it

In a VFX pipeline, rigs depend on models, textures depend on models, and shots pull in specific versions of all of them. When a new model is published, everything downstream can quietly go stale, and nobody notices until a shot renders with an old rig. Checking this by hand is slow and error-prone, so I built a tool that shows what's wrong, where, and which version it should be on.

## Features

- **Two modes.** **Assets** checks that each component is built on the latest upstream version (for example, the rig is built on the latest model). **Shots** checks that every component a shot uses is the latest published version.
- **Details panel** with current and expected versions for every check.
- **Multiple projects**, **filtering**, **search** and **sorting**.
- **Exportable reports** for all rows or only ticked ones.
- **Read-only by design.** It reports problems and never edits your data.

| Filtering | Export |
|---|---|
| ![Filtering](docs/gifs/03_filtering.gif) | ![Export report](docs/gifs/04_export_report.gif) |

<details>
<summary>More demos: switching projects, search and sorting</summary>

![Switching projects, searching and sorting](docs/gifs/02_projects_search_sorting.gif)

</details>

## Results

| Result | Meaning |
|---|---|
| `OK` | Using the latest version. |
| `OUTDATED` | A newer version exists. |
| `MISSING` | The component or asset can't be found. |
| `INVALID` | The version referenced was never published. |
| `FAILED` | At least one check on the asset or shot is not `OK`. |

"Latest" means the highest version number (`v003` is newer than `v002`).

## Getting started

Requires Python 3.10+.

```bash
git clone https://github.com/seemanshu10/VFX-Dependency-Guardian.git
cd VFX-Dependency-Guardian
python -m venv .venv
.venv\Scripts\activate          # macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

On Windows, you can also double-click `VFXdependency_validator.bat` once the virtual environment is set up.

## Data layout

Each project is a folder under `src/data/projects/`, and every folder there appears in the project dropdown.

```
<project>/
├── registry.json               # Every asset, component and version, with what each was built on
├── assets/<asset>/<asset>.json # Published versions of one asset's components
└── shots/<SEQ>_<SHOT>.json     # Which component versions a shot uses
```

Assets are checked against `registry.json`. Shots are checked against the asset packages. See `src/data/projects/demo_project` for examples.

## Roadmap

- Move asset metadata from JSON into an external database.
- Add a scraper that fills in publish data automatically.
