# Hands-on sessions for the advanced users

The used Gammapy version will be the **v2.2**. See the installation page
[here](https://docs.gammapy.org/2.2/getting-started/index.html#recommended-setup).

**Disclaimer**: still under construction!

Location: ESO offices, Alonso de Córdova 3107, Santiago de Chile ([OpenStreeMap](https://www.openstreetmap.org/search?query=Alonso+de+C%C3%B3rdova+3107%2C+Santiago+de+Chile&zoom=19&minlon=2.3313519358634953&minlat=48.83244823194712&maxlon=2.336324751377106&maxlat=48.83413435118975#map=19/-33.399494/-70.600078&layers=N))

## Table of contents
1. [Features of Gammapy](#intro)
2. [Joint analysis](#join)
3. [Complex 3D analysis with astrophysical model](#tdana)
4. [Systematics error handling](#sys)

<a name="intro"></a>
## Features of the Gammapy Library (9h00/10h30)
This lecture will present the core components of gammapy.

Prepared by Quentin Remy (IRAP-CNRS, Toulouse).

- Notebook : [gammapy_in_depth](./gammapy_in_depth.ipynb)

<a name="join"></a>
## Joint Analysis (11h00/13h00)

This lecture will present joint analyses with Fermi-LAT and H.E.S.S.: one model fitted to datasets of different instruments, each with its own IRFs, masks and background. 

Prepared by David Green (CTAO, Bologna).

- Installation and data: [INSTALL.md](./JointAnalysis/INSTALL.md) (Gammapy v2.2 plus fermipy and the Fermitools; environment file [environment.yml](../environment.yml))

1. **PKS 2155-304** (blazar): Fermi-LAT data prepared with fermipy from the LAT data server and a H.E.S.S. 1D spectrum, fitted jointly with an intrinsic spectrum × EBL absorption, from 0.2 GeV to a few TeV.

- Notebook : [1_PKS2155_joint_gc2026](./JointAnalysis/1_PKS2155_joint_gc2026.ipynb)

2. **RX J1713.7-3946** (supernova remnant): a joint 3D fit of four Fermi-LAT datasets (one per PSF event type, 10 GeV – 1 TeV, in the Galactic plane with diffuse emission) and the H.E.S.S. map dataset, with one shared disk model, spectral model comparison and the GeV–TeV SED. Exercice include modelling astrophysical model with the Naima radiative library.

- Notebook : [2_RXJ1713_joint_gc2026](./JointAnalysis/2_RXJ1713_joint_gc2026.ipynb)


<a name="tdana"></a>
## Joint analysis exercices solutions (14h00/15h00)
This lecture will present solutions to the joint analysis excercises. 
Prepared by David Green (CTAO, Bologna).

- Notebook : [1_PKS2155_joint_gc2026](./JointAnalysis/1_PKS2155_joint_gc2026_solutions.ipynb)
- Notebook : [1_PKS2155_joint_gc2026](./JointAnalysis/2_RXJ1713_joint_gc2026_solutions.ipynb)


## Custom machine-learned models (15h00/15h30)
This lecture will present an example of machine-learning representation of physical models (Custom models, ML surrogate model training),

Prepared by Quentin Remy (IRAP-CNRS, Toulous)

- Notebook : [NaimaSurrogate](./NaimaSurrogate.ipynb)

<a name="sys"></a>
## Systematics error handling (16h00/17h30)
This lecture will present how to handle some systematic errors and how they impact the final results.

Prepared by Arnau Aguasca-Cabot (IFAE, Barcelona). Original notebook from the 3rd Cherenkov Astronomy Data School. Credit to Kirsty Feijen. 

- Notebook : [directory](./systematics.ipynb)

