# Installation: Simple 3D analysis

This tutorial needs **Gammapy 2.2** and the public Gammapy datasets. It does **not** need fermipy or the Fermitools. The same environment also serves the Joint analysis tutorial, so you install it only once.

Supported systems: macOS (Apple Silicon and Intel) and Linux. On Windows, use WSL (Windows Subsystem for Linux) and follow the Linux steps inside it: the Fermitools of the joint tutorial do not run on Windows directly.

## 1. Prerequisite: conda with mamba

If you do not have conda yet, install [Miniforge](https://github.com/conda-forge/miniforge) (it includes `mamba`, a faster conda). If you already use Anaconda or Miniconda, that works too.

## 2. Create the environment

From the folder that contains `environment.yml` (the top folder of the tutorials):

```bash
mamba env create -f environment.yml
```

(or `conda env create -f environment.yml`, which is slower). This creates the environment `gammapy-2.2-gc2026`, about 3 GB on disk; allow 5–15 minutes.

Then **open a new terminal** and activate it:

```bash
conda activate gammapy-2.2-gc2026
```

Always start JupyterLab **from a terminal in which the environment is active**, after the installation is finished:

```bash
jupyter lab
```

## 3. Download the Gammapy datasets and set GAMMAPY_DATA

The tutorial reads the public H.E.S.S. data release (`hess-dl3-dr1`) from the Gammapy datasets (about 180 MB). In the active environment, choose a folder for them, for example your home folder:

```bash
cd ~
gammapy download datasets --out gammapy-data
```

The data for Gammapy 2.2 are then in `~/gammapy-data/2.2`. Tell Gammapy where they are, permanently for this environment:

```bash
conda env config vars set GAMMAPY_DATA=$HOME/gammapy-data/2.2
conda deactivate
conda activate gammapy-2.2-gc2026
```

Alternatively, for the current terminal only (bash or zsh): `export GAMMAPY_DATA=$HOME/gammapy-data/2.2`. In the notebook you can also set the path in the first cell (`MY_GAMMAPY_DATA`).

## 4. Data that come with this folder

| File | Size | Used for |
|---|---|---|
| `ctao_rxj1713_stacked_MapDataset.fits` | 94 MB | the CTAO part (a simulated reduced dataset, DL4) |
| `rx_j1713.7-3946_template.fits` | 32 kB | the spatial template of RX J1713.7-3946 for the CTAO part |

The notebook writes `stacked_MapDataset.fits` and `rxj1713_flux_points.fits` into this folder when you run it.

## 5. Check that everything works

```bash
conda activate gammapy-2.2-gc2026
gammapy info --no-system | head -20
python -c "import os, gammapy; print(gammapy.__version__, os.environ.get('GAMMAPY_DATA'))"
```

The second command must print `2.2` and your data folder. Then open `3D_analysis_gc2026.ipynb` and run the **Setup check** cell at the top: every line must show ✅.

Run time on a recent laptop (Apple M-series): the main notebook about 3 min; the solutions take a few minutes more.

## Troubleshooting

- **❌ GAMMAPY_DATA is not set** (or `FileNotFoundError ... hess-dl3-dr1`): do step 3, then deactivate and activate the environment again, and restart JupyterLab from that terminal.
- **`ModuleNotFoundError: No module named 'gammapy'`** in the notebook: JupyterLab was started from another environment, or before the installation. Close it, `conda activate gammapy-2.2-gc2026`, start `jupyter lab` again, and choose the kernel *Python 3 (ipykernel)*.
- **Wrong Gammapy version** printed by the setup cell: the environment is not the one created from `environment.yml`; check with `conda env list` and activate `gammapy-2.2-gc2026`.
