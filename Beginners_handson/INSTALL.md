# Installation: beginners hands-on sessions

The beginners sessions (spectral analysis, simple 3D analysis, simulations) need **Gammapy 2.2** and the public Gammapy datasets. Nothing else is required.

The commands below are for a Unix shell (macOS, Linux, or WSL on Windows). The reference is the [Gammapy 2.2 installation guide](https://docs.gammapy.org/2.2/getting-started/index.html#recommended-setup).

## 1. Prerequisite: conda with mamba

If you do not have conda yet, install [Miniforge](https://github.com/conda-forge/miniforge) (it includes `mamba`, a faster conda). If you already use Anaconda or Miniconda, that works too.

## 2. Create the environment

In a terminal, download the official Gammapy 2.2 environment file and create the environment from it:

```bash
curl -O https://gammapy.org/download/install/gammapy-2.2-environment.yml
mamba env create -f gammapy-2.2-environment.yml
```

(or `conda env create -f gammapy-2.2-environment.yml`, which is slower). This creates the environment `gammapy-2.2`; it includes JupyterLab.

Then **open a new terminal** and activate it:

```bash
conda activate gammapy-2.2
```

Always start JupyterLab **from a terminal in which the environment is active**, after the installation is finished:

```bash
jupyter lab
```

## 3. Download the Gammapy datasets and set GAMMAPY_DATA

The tutorials read the public H.E.S.S. data release (`hess-dl3-dr1`) and catalogues from the Gammapy datasets. In the active environment, choose a folder for them, for example your home folder:

```bash
cd ~
gammapy download datasets --out gammapy-data
```

The data for Gammapy 2.2 are then in `~/gammapy-data/2.2`. Tell Gammapy where they are, permanently for this environment:

```bash
conda env config vars set GAMMAPY_DATA=$HOME/gammapy-data/2.2
conda deactivate
conda activate gammapy-2.2
```

Alternatively, for the current terminal only (bash or zsh): `export GAMMAPY_DATA=$HOME/gammapy-data/2.2`. In the 3D notebook you can also set the path in the first cell (`MY_GAMMAPY_DATA`).

## 4. Data that come with the 3D tutorial

These files are in the `3DAnalysis/` folder:

| File | Size | Used for |
|---|---|---|
| `ctao_rxj1713_stacked_MapDataset.fits` | 94 MB | the CTAO part (a simulated reduced dataset, DL4) |
| `rx_j1713.7-3946_template.fits` | 32 kB | the spatial template of RX J1713.7-3946 for the CTAO part |

The 3D notebook writes `stacked_MapDataset.fits` and `rxj1713_flux_points.fits` into the same folder when you run it.

## 5. Check that everything works

```bash
conda activate gammapy-2.2
gammapy info --no-system | head -20
python -c "import os, gammapy; print(gammapy.__version__, os.environ.get('GAMMAPY_DATA'))"
```

The second command must print `2.2` and your data folder. Then open `3DAnalysis/3D_analysis_gc2026.ipynb` and run the **Setup check** cell at the top: every line must show ✅.

Run time of the 3D tutorial on a recent laptop (Apple M-series): the main notebook about 3 min; the solutions take a few minutes more.

## Troubleshooting

- **❌ GAMMAPY_DATA is not set** (or `FileNotFoundError ... hess-dl3-dr1`): do step 3, then deactivate and activate the environment again, and restart JupyterLab from that terminal.
- **`ModuleNotFoundError: No module named 'gammapy'`** in the notebook: JupyterLab was started from another environment, or before the installation. Close it, `conda activate gammapy-2.2`, start `jupyter lab` again, and choose the kernel *Python 3 (ipykernel)*.
- **Wrong Gammapy version** printed by the setup cell: the environment is not the one created from `gammapy-2.2-environment.yml`; check with `conda env list` and activate `gammapy-2.2`.
