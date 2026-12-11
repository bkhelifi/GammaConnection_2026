# Hands-on sessions for the beginners

The used Gammapy version will be the **v2.2**. Installation and data for all the beginners sessions:
[INSTALL.md](./INSTALL.md) (based on the [Gammapy 2.2 installation page](https://docs.gammapy.org/2.2/getting-started/index.html#recommended-setup)).

Location: ESO offices, Alonso de Córdova 3107, Santiago de Chile ([OpenStreetMap](https://www.openstreetmap.org/search?query=Alonso+de+C%C3%B3rdova+3107%2C+Santiago+de+Chile&zoom=19&minlon=2.3313519358634953&minlat=48.83244823194712&maxlon=2.336324751377106&maxlat=48.83413435118975#map=19/-33.399494/-70.600078&layers=N))

## Table of contents

1. [Introduction to Gammapy](#intro)
2. [Spectral analysis](#spec)
3. [Simple 3D source analysis](#tdana)
4. [Simulations](#simu)

<a name="intro"></a>

## Introduction to the Gammapy Library (9h00/10h30)

This lecture will also present the data analysis workflow.

<<<<<<< HEAD
Prepared by Lívia Silva Rocha (USP, São Paulo). Lecturers: Lívia Rocha (USP, São Paulo) and Arnau Aguasca-Cabot (IFAE, Barcelona).
=======
Prepared by Lívia Silva Rocha (USP, São Paulo). Lecturers: Lívia Rocha (USP, São Paulo) and Arnau Aguasca-Cabot (ICCUB-IEEC, Barcelona).
>>>>>>> main

- Link to the presentation : [slides](./GammaConnection_IntroGammapy.pdf)

<a name="spec"></a>

## Spectral Analysis (11h00/13h00)

This lecture will also present the Data Structure and IRFs, the data reduction with background measurement in OFF regions, simple spectral modeling/fitting, confidence calculation, flux points and upper limits computation, and the spectral model comparison.

Prepared by Ivana Batković (CTAO, Bologna). Lecturers: Ivana Batković (CTAO, Bologna)

- Notebook : [Spectral 1D Analysis](./Spectral_analysis_1D.ipynb)

<a name="tdana"></a>

## Simple 3D Source Analysis (14h00/15h30)

This lecture will present a 3D (spatial and spectral) analysis of the supernova remnant RX J1713.7-3946 with the public H.E.S.S. data: the data reduction into a stacked map dataset with Field of View (FoV) background and an exclusion mask, counts, excess and significance maps, a 3D fit of a spatial and spectral model with its residuals and flux points, building a better model step by step (Gaussian or disk, power law or cutoff power law), and the same source seen by CTAO on a simulated dataset, compared with H.E.S.S.

Prepared by David Green (CTAO, Bologna). Lecturers: David Green (CTAO, Bologna)

- Notebook : [directory](./3DAnalysis) (`3D_analysis_gc2026.ipynb`, with worked solutions in `3D_analysis_gc2026_solutions.ipynb`)
- Installation and data: [INSTALL.md](./INSTALL.md) (Gammapy v2.2)

<a name="simu"></a>

## Simulations (16h00/17h30)

Prepared by Quentin Remy (IRAP-CNRS). Lecturers: Quentin Remy (IRAP-CNRS)

This lecture will present how to fake datasets and the full event-wise simulations.

- Notebook : [Simulations_intro](./Simulations_intro.ipynb)

This lecture will present how to evaluate source detectability and extension detectability for given observation durations.

- Notebook : [Simulations_extended](./Simulations_extended.ipynb)
