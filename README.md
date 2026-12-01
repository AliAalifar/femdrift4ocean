[README.md](https://github.com/user-attachments/files/35676953/README.md)
<div align="center">
  <img src="femdrift4ocean_logo.png" alt="FEMDrift4Ocean logo" width="180">
  <h1>FEMDrift4Ocean</h1>
  <p><strong>From coastal hydrodynamics to particle transport and time-dependent marine connectivity</strong></p>
  <p>SHYFEM · OpenDrift · Retention Clock Matrix · EDITO</p>
  <p>Developed by the Coast2Ocean Team, CNR-ISMAR, Venice<br>EDITO Model Lab Hackathon 2025</p>
  <p><a href="https://aliaalifar.github.io/femdrift4ocean/">Watch the video demonstration</a> · <a href="FEMDrift4Ocean_Tutorial.pdf">Read the technical tutorial (PDF)</a> · <a href="https://datalab.dive.edito.eu">Open EDITO DataLab</a></p>
</div>

## Overview

**FEMDrift4Ocean** is an integrated modelling framework connecting the finite-element hydrodynamic model [SHYFEM](https://github.com/shyfemcm/shyfemcm) with the Lagrangian particle-tracking framework [OpenDrift](https://opendrift.github.io/) and a **Retention Clock Matrix (RCM)** analysis. It is designed to explore the transport, dispersion and regional exchange of floating material, including marine litter and passive tracers, in complex coastal environments.

The framework combines spatially flexible, unstructured-grid hydrodynamics with particle-based transport simulations and time-resolved connectivity diagnostics. It provides a reproducible training workflow for exploring coastal circulation, retention and potential transport pathways relevant to marine pollution response, coastal resilience and marine spatial management.

## Modelling workflow

```mermaid
flowchart LR
    A[SHYFEM hydrodynamics] --> B[CF / UGRID NetCDF conversion]
    B --> C[OpenDrift particle tracking]
    D[Release regions and landmask] --> C
    C --> E[Trajectory NetCDF]
    E --> F[Retention Clock Matrix]
    G[Analysis polygons] --> F
```

| Component | Purpose | Output |
| --- | --- | --- |
| SHYFEM | Simulate coastal circulation on an unstructured finite-element mesh | Hydrodynamic fields (`.shy`) |
| SHYFEM-to-NetCDF | Prepare forcing for the OpenDrift reader | CF/UGRID NetCDF |
| OpenDrift | Track virtual particles using the hydrodynamic forcing | Particle trajectories and status |
| Retention Clock | Evaluate regional particle occupancy through successive time intervals | Time-dependent source–destination matrix |

## Demonstration: Mar Menor lagoon, Spain

The example provided in the EDITO service demonstrates a one-day particle-dispersal experiment using SHYFEM hydrodynamic output, OpenDrift and predefined analysis polygons. Two notebook variants are available: a compact **test** workflow and an **annotated** workflow with a broader release distribution and more detailed regional partitioning.

The resulting Retention Clock Matrix shows time-resolved connectivity: rows represent source regions, columns represent destination regions, and each wedge represents a successive time interval (two hours in the example). Diagonal cells indicate occupancy of the source region, while off-diagonal cells show exchange with other regions.

The example is a methodological demonstration, not a validated forecast. Particle status, forcing coverage and probability normalization should be checked before interpreting results.

## Getting started

This GitHub repository hosts the public-facing documentation and demonstration video. The runnable notebooks, SHYFEM utilities and example data are provided through the EDITO project service; they are not bundled in this documentation repository.

1. Sign in to [EDITO DataLab](https://datalab.dive.edito.eu) using an EDITO account.
2. In the Service catalog, find and launch the `femdrift4ocean` project service, subject to access and service availability.
3. Prepare the Mar Menor hydrodynamic forcing with the supplied `shyfem2nc_od.sh` conversion script.
4. Open `shyfem-opendrift-test.ipynb` or `shyfem-opendrift-annotated.ipynb` and run the particle simulation.
5. Open the corresponding Retention Clock notebook and generate the connectivity matrix using the trajectory output and analysis polygons.

For detailed instructions, figures and troubleshooting, see the [FEMDrift4Ocean training and technical tutorial](FEMDrift4Ocean_Tutorial.pdf).

### EDITO workspace structure

```text
femdrift4ocean/
├── shyfem/
│   ├── mar-menor_test_case/
│   ├── shyfemcm_8.1.1/
│   └── shyfem2nc_od.sh
├── shapefiles/
├── opendrift-output/
├── shyfem-opendrift-annotated.ipynb
├── shyfem-opendrift-test.ipynb
├── retention-clock-annotated.ipynb
└── retention-clock-test.ipynb
```

This is the EDITO service structure, not the file tree of this public GitHub repository.

## Video and documentation

- [Video demonstration (browser player)](https://aliaalifar.github.io/femdrift4ocean/) — requires GitHub Pages to be deployed.
- [Video file (MP4)](EDITO_FEMDrift4Ocean.mp4) — download from GitHub if the browser player is unavailable.
- [Training and technical tutorial (PDF)](FEMDrift4Ocean_Tutorial.pdf).
- [SHYFEM source code](https://github.com/shyfemcm/shyfemcm) and [OpenDrift documentation](https://opendrift.github.io/).

## Development team

Developed as part of the **EDITO Model Lab Hackathon 2025** by the **Coast2Ocean Team**, Institute of Marine Sciences, National Research Council of Italy (CNR-ISMAR), Venice.

Ali Aalifar · Sofia Bosi · Alessia Rizzi · Christian Ferrarin · Michol Ghezzo · Stefano Menegon · Elena Gissi

For project enquiries, contact [Ali Aalifar](mailto:aliaalifar@cnr.it).

## Scientific references

- Dagestad, K. F., Röhrs, J., Breivik, Ø., & Ådlandsvik, B. (2018). OpenDrift v1.0: a generic framework for trajectory modelling. *Geoscientific Model Development, 11*, 1405–1420.
- Defne, Z., Ganju, N. K., & Aretxabaleta, A. (2016). Estimating time-dependent connectivity in marine systems. *Geophysical Research Letters, 43*, 1193–1201.
- Ferrarin, C., Maicu, F., & Umgiesser, G. (2017). The effect of lagoons on Adriatic Sea tidal dynamics. *Ocean Modelling, 119*, 57–71.
- Umgiesser, G., Canu, D. M., Cucco, A., & Solidoro, C. (2004). A finite element model for the Venice Lagoon. Development, set up, calibration and validation. *Journal of Marine Systems, 51*, 123–145.

## Access and reuse

The documentation describes the training workflow and its demonstration case. Consult the respective model repositories and EDITO service terms for software, data access and reuse conditions.
