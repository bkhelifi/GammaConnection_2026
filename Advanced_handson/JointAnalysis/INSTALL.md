# Installation: Joint analysis

This tutorial needs **Gammapy 2.2**, **fermipy** and the **Fermitools** (Fermi Science Tools), plus the public Gammapy datasets. One environment, `gammapy-2.2-gc2026`, contains all of them and also serves the Simple 3D analysis tutorial.

- `1_PKS2155_joint_gc2026.ipynb` runs fermipy and the Fermitools to prepare the Fermi-LAT data (about 1 minute). This step is optional: with `RUN_FERMIPY = False` in its first cell, the notebook reads the same Fermi-LAT dataset, pre-computed, from `data/`, and needs only Gammapy. Its solutions notebook reuses the fermipy products if they exist and the pre-computed dataset otherwise.
- `2_RXJ1713_joint_gc2026.ipynb` needs only Gammapy (the Fermi-LAT data come prepared); its solutions use fermipy for one task and `naima` for another (both in the environment).

Supported systems: macOS (Apple Silicon and Intel) and Linux. On Windows, use WSL (Windows Subsystem for Linux) and follow the Linux steps inside it: the Fermitools do not run on Windows directly.

## 1. Prerequisite: conda with mamba

If you do not have conda yet, install [Miniforge](https://github.com/conda-forge/miniforge) (it includes `mamba`, a faster conda). If you already use Anaconda or Miniconda, that works too.

## 2. Create the environment

From the folder that contains `environment.yml` (the top folder of the tutorials):

```bash
mamba env create -f environment.yml
```

(or `conda env create -f environment.yml`, which is slower). It uses the channels `conda-forge` and `fermi`, in that order, as the Fermitools require. The environment is about 3 GB on disk; allow 5–15 minutes.

Then **open a new terminal** and activate it:

```bash
conda activate gammapy-2.2-gc2026
```

Activating the environment sets the variables the Fermitools need (`FERMI_DIR`, `CALDB`, ...). If the environment was created or updated in the current terminal, deactivate and activate it again (or open a new terminal) before using the Fermitools.

Always start JupyterLab **from a terminal in which the environment is active**, after the installation is finished:

```bash
jupyter lab
```

## 3. Download the Gammapy datasets and set GAMMAPY_DATA

The tutorial reads the public H.E.S.S. data release (`hess-dl3-dr1`) and the 4FGL catalogue from the Gammapy datasets (about 180 MB). In the active environment, choose a folder for them, for example your home folder:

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

Alternatively, for the current terminal only (bash or zsh): `export GAMMAPY_DATA=$HOME/gammapy-data/2.2`. In the notebooks you can also set the path in the first cell (`MY_GAMMAPY_DATA`).

## 4. Data that come with this folder

| Folder | Size | Contents |
|---|---|---|
| `data/` | about 10 MB as shipped | PKS 2155-304: the Fermi-LAT photon and spacecraft files (11 days), the fermipy configuration, the Galactic diffuse cutout, the isotropic template, and the Fermi-LAT `MapDataset` already prepared from them (`pks2155_fermi_dataset_precomputed.fits.gz`, used when `RUN_FERMIPY = False`). Running fermipy adds its products here (about 60 MB). |
| `data_rxj/` | 18 MB | RX J1713.7-3946: the Fermi-LAT data (10 GeV – 1 TeV) prepared as four datasets, one per PSF event type, and as one dataset with all events (solutions); the Galactic diffuse cutout, the isotropic templates, and the two fermipy configurations that made them |
| `images/` | 0.6 MB | screenshots of the LAT data server used in the PKS 2155-304 notebook |

## 5. Check that everything works

```bash
conda activate gammapy-2.2-gc2026
python -c "import os, gammapy; print(gammapy.__version__, os.environ.get('GAMMAPY_DATA'))"
python -c "import fermipy; print('fermipy', fermipy.__version__)"
which gtselect && echo "FERMI_DIR=$FERMI_DIR"
```

The first command must print `2.2` and your data folder, the second the fermipy version, the third a path and a non-empty `FERMI_DIR`. Then open each notebook and run its **Setup check** cell at the top: every line must show ✅.

Run time on a recent laptop (Apple M-series): PKS 2155-304 about 4–5 min (solutions about 7 min); RX J1713.7-3946 about 6–8 min (solutions about 11–15 min). The joint fits take about a minute each.

## Troubleshooting

- **❌ GAMMAPY_DATA is not set** (or `FileNotFoundError ... hess-dl3-dr1`): do step 3, then deactivate and activate the environment again, and restart JupyterLab from that terminal.
- **A Fermitool (`gtselect`, `gtirfs`, ...) aborts, or fermipy cannot find `FERMI_DIR` or `CALDB`**: the environment was not activated after the installation. Close JupyterLab, open a new terminal, `conda activate gammapy-2.2-gc2026`, start `jupyter lab` again.
- **`ModuleNotFoundError: No module named 'fermipy'`** (or `gammapy`) in a notebook: JupyterLab was started from another environment, or before the installation. Same fix as above, and choose the kernel *Python 3 (ipykernel)*.
- **The PKS 2155-304 notebook fails in the fermipy cell after an interrupted run**: run the cell again; it overwrites the products in `data/`.
- **The Fermitools or fermipy do not work on your computer**: set `RUN_FERMIPY = False` in the first cell of the PKS 2155-304 notebook; the rest of the notebook then needs only Gammapy.
