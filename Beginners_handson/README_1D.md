# Spectral Analysis with Gammapy 2.2

A beginner-friendly **2-hour hands-on tutorial** on one-dimensional gamma-ray spectral analysis with [Gammapy 2.2](https://docs.gammapy.org/2.2/). It follows the *Introduction to the Gammapy Library* lesson and uses public **H.E.S.S. DL3 DR1 Crab Nebula observations**.

## What you will learn

- Explore DL3 observations, event lists and instrument response functions (IRFs).
- Reduce observations to 1D spectra and estimate the background using reflected OFF regions.
- Fit a spectral model and inspect fit residuals.
- Evaluate detection significance and parameter uncertainties.
- Extract spectral flux points and upper limits.
- Compare power-law, log-parabola and cutoff power-law models.

## Requirements

- Python with **Gammapy 2.2**
- Jupyter Notebook or JupyterLab (recommended for the hands-on)
- Public H.E.S.S. DL3 DR1 data, available in the [Gammapy datasets](https://docs.gammapy.org/2.2/getting-started/index.html)

Example setup:

```bash
conda create -n gammapy-2.2 -c conda-forge gammapy=2.2 jupyterlab ipykernel requests
conda activate gammapy-2.2
gammapy download datasets
```

## Running the tutorial

1. Locate the downloaded `hess-dl3-dr1` dataset directory.
2. Set the dataset path in the notebook/script to match your local installation (the supplied script includes a path placeholder).
3. Open the Jupyter notebook version and run its cells in order, reading the explanations and trying the optional exercises.

`Spectral_analysis_1D.py` is a Python-script export of the tutorial notebook. For teaching, the **`.ipynb` notebook format** is preferable because it keeps Markdown explanations, code cells and plots together.

## References

- [Gammapy 2.2 spectral analysis tutorial](https://docs.gammapy.org/2.2/tutorials/analysis-1d/spectral_analysis.html)
- [H.E.S.S. DL3 Data Release 1](https://www.mpi-hd.mpg.de/HESS/pages/dl3-dr1/)
