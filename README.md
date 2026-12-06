# VFX Dependency Guardian

A desktop tool that answers one production question:

> **Is this asset or shot using the latest published versions of everything it depends on?**

VFX Dependency Guardian reads a project's published asset packages, its master registry and its shot files, then flags every dependency that is **outdated**, **missing** or **invalid**. It is built with Python and PySide6, and all data is stored as JSON files on disk.

---

## About this project

I built this project because I ran into the problem myself.

In a VFX pipeline, one asset is made of many parts that depend on each other. The rig depends on the model. The texture depends on the model. Shots then pull in specific versions of all of those parts. When someone publishes a new model, everything downstream can quietly become stale. Nobody notices until a shot renders with an old rig, a deprecated cache or a version that was never published.

Finding these problems usually means opening files one by one and comparing version numbers by hand. That is slow, it is easy to get wrong, and it tends to happen at the worst possible moment, right before a deadline.

I wanted a tool that would tell me, at a glance, what is wrong, where it is, and what version it should be on. Instead of working around the problem, I decided to design a proper solution to the best of my abilities. I scoped it carefully, kept the validation logic separate from the UI, and made the results clear enough that an artist or TD can act on them without digging through JSON.

This project is also my way of learning and showing how I approach pipeline problems: understand the real workflow first, model the data honestly, and build something people would actually want to use.

---

## Features

- **Two validation modes**
  - **Assets**: checks that each component of an asset is built on the latest version of its upstream components (for example, rig is built on the latest model).
  - **Shots**: checks that every asset component a shot uses matches the latest published version in that asset's package.
- **Clear results** for every check: `OK`, `OUTDATED`, `MISSING` or `INVALID`. An asset or shot is `FAILED` if any of its checks fail.
- **Multiple projects**: switch between projects found under `src/data/projects/`.
- **Filtering and search**: filter by asset type or sequence, and search by name.
- **Sortable results table** with a details panel for the selected asset or shot.
- **Validation summary bar** with counts for each result.
- **Exportable reports**: save a plain-text validation report for all, selected or ticked rows.
- **Read-only by design**: the tool reports problems and never edits your data.
- **Tooltips** throughout the UI to explain every column and status.

---

## Feature walkthrough

### Assets and shots
Switch between checking assets and checking shots.

![Switching between Assets and Shots modes](docs/gifs/01_validation_modes.gif)

### Dependency details
Click any row to see each component's current and expected version, and a plain-text report.

![Details panel showing dependency checks for the selected item](docs/gifs/02_details_panel.gif)

### Switching projects
Every folder under `src/data/projects/` shows up in the project dropdown.

![Switching between projects](docs/gifs/03_project_switching.gif)

### Filtering
Filter assets by type, or shots by sequence. The summary bar updates to match.

![Filtering by asset type and by sequence](docs/gifs/04_filtering.gif)

### Search
Find an asset or shot by typing part of its name.

![Searching the results table](docs/gifs/05_search.gif)

### Sorting
Click a column header to sort the results.

![Sorting the results by issues, status and type](docs/gifs/06_sorting.gif)

### Exporting a report
Export a validation report for all rows, or only the ones you tick.

![Exporting a validation report for selected assets](docs/gifs/07_export_report.gif)


---

## Validation results

| Result     | Meaning |
|------------|---------|
| `OK`       | Using the latest version. |
| `OUTDATED` | A newer version exists and should be used instead. |
| `MISSING`  | The component or asset can't be found. It may never have been published. |
| `INVALID`  | The version referenced was never published, so it can't be trusted. |
| `FAILED`   | Overall status: at least one check on this asset or shot is not `OK`. |

"Latest" means the highest version number (`v003` is newer than `v002`).

---

## Getting started

### Requirements

- Python 3.10 or newer
- [PySide6](https://pypi.org/project/PySide6/)
- [QtAwesome](https://pypi.org/project/QtAwesome/)

### Install

```bash
git clone https://github.com/seemanshu10/VFX-Dependency-Guardian.git
cd VFX-Dependency-Guardian

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### Run

```bash
python main.py
```

**Windows shortcut:** once the virtual environment is set up, you can double-click `VFXdependency_validator.bat` in the project folder. It activates `.venv` and starts the app for you, so you don't need to open a terminal.

Pick a project from the dropdown, switch between **Assets** and **Shots**, and click any row to see its dependency details.

You can also run the validator on its own and print the results to the console:

```bash
python -m src.validator
```
---

## Data layout

Each project is a folder under `src/data/projects/`:

```
<project>/
├── registry.json               # Master registry: every asset, component and version
├── assets/
│   └── <asset>/<asset>.json    # Published package for one asset
└── shots/
    └── <SEQ>_<SHOT>.json       # Which asset component versions a shot uses
```

### registry.json

The registry is the source of truth for asset validation. Each version records its status and the upstream versions it was built on.

```json
{
  "assets": {
    "character_A": {
      "name": "Character A",
      "type": "character",
      "components": {
        "model": {
          "versions": {
            "v003": { "status": "AVAILABLE", "author": "a.chen", "dependencies": {} }
          }
        },
        "rig": {
          "versions": {
            "v003": { "status": "PENDING", "author": "m.okafor", "dependencies": { "model": "v002" } }
          }
        }
      }
    }
  }
}
```

Here the latest rig (`v003`) was built on model `v002`, but model `v003` exists, so the rig is reported as **OUTDATED**.

### Asset package (`assets/<asset>/<asset>.json`)

Lists the published versions of each component. Shots are checked against these files.

```json
{
  "asset": "character_A",
  "type": "character",
  "components": {
    "rig": {
      "versions": {
        "v001": { "status": "AVAILABLE" },
        "v002": { "status": "APPROVED" },
        "v003": { "status": "PENDING" }
      }
    }
  }
}
```

### Shot file (`shots/<SEQ>_<SHOT>.json`)

Records which version of each asset component the shot uses.

```json
{
  "shot": "SQ010_SH010",
  "sequence": "SQ010",
  "name": "SH010",
  "author": "T.Hanks",
  "packages": {
    "character_A": { "model": "v004", "rig": "v002" }
  }
}
```

Checked against the package above, `rig v002` is **OUTDATED** because the latest is `v003`. `model` is **MISSING** because the package has no model component. If the package did have a model, but not `v004`, the result would be **INVALID**.

### Adding your own project

1. Create a new folder under `src/data/projects/`.
2. Add a `registry.json`, an `assets/` folder and a `shots/` folder using the formats above.
3. Restart the app. The project will appear in the project dropdown.

---

## Design decisions

- **Validation is separate from the UI.** The validator and report builder are plain Python, so the core logic can be tested and reused on its own.
- **Read-only.** The tool tells you what is wrong and what version is expected. Updating is left to the artist or TD, because changing production data automatically is risky.
- **Plain JSON on disk.** Easy to read, easy to edit by hand, and easy to diff in version control.
- **Two tiers of checks.** Assets are checked for internal consistency. Shots are checked against what has been published. Each answers a different question.

---

## Future updates

- **External database for asset metadata.** Asset, component and version metadata will move out of JSON files into an external database. The database will be the single source of truth, and it scales better as a project grows.
- **Data scraper.** A scraper will collect publish information from the project and fill in the data automatically, using the data structure I designed. The data will no longer be hardcoded and will stay up to date as new versions are published.
