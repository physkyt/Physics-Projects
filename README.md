# Physics-Projects

A series of computational physics projects using open-source data, Monte Carlo simulations, and machine learning to perform data analysis and rediscover existing physics.

The projects range from analyses of real experimental data (LIGO, ATLAS, CMS, ALICE, TOTEM) to string-theory and holography calculations and ML-driven classical dynamics. Each project consists of a notebook (`.ipynb`) and, for most projects, a companion **write-up** (`… Information.md`) describing the method and showing the resulting figures and tables.

## Table of Contents

- [Projects](#projects)
  - [Experimental and Open-Data Analyses](#experimental-and-open-data-analyses)
  - [Theoretical and Mathematical Physics](#theoretical-and-mathematical-physics)
  - [Classical Dynamics with Machine Learning](#classical-dynamics-with-machine-learning)
- [Setup and Requirements](#setup-and-requirements)
- [Repository Layout](#repository-layout)

## Projects

### Experimental and Open-Data Analyses

| Project | Links | Summary |
| :--- | :--- | :--- |
| **GW150914 Gravitational Waves** | [Notebook](GW150914%20LIGO%20Data.ipynb) · [Write-up](GW150914%20LIGO%20Data%20Information.md) | Detects the first binary black-hole merger in public LIGO H1/L1 strain data (GWOSC): noise PSDs, whitening, bandpass filtering, spectrograms, and frequency-domain matched filtering against a numerical-relativity template, with recovered SNRs compared to the published values. |
| **ATLAS Dark Matter Search** | [Notebook](ATLAS%20Dark%20Matter%20Search.ipynb) · [Write-up](ATLAS%20Dark%20Matter%20Search%20Information.md) | Separates dark-matter signal from Standard Model backgrounds using Monte Carlo samples and ATLAS open-data CSVs. Compares Random Forest, XGBoost, Isolation Forest (unsupervised), and a PyTorch MLP with class weighting, grid search, and ROC/AUC threshold optimization. |
| **Z Boson Analysis** | [Notebook](Z%20Boson%20Analysis.ipynb) · [Write-up](Z%20Boson%20Analysis%20Information.md) | Reconstructs the Z resonance in the dimuon invariant-mass spectrum: first from a simulated Breit–Wigner ⊗ Gaussian model on an exponential background, then from public CMS dimuon data fitted with a Voigt profile to extract the Z mass, width, and detector resolution. |
| **ALICE Pb–Pb Spectra (5.02 TeV)** | [Notebook](Pb-Pb%20data%20energy%205.02%20TeV%20run%20245545.ipynb) · [Write-up](Pb-Pb%20data%20energy%205.02%20TeV%20run%20245545%20Information.md) | Models pion and proton transverse-momentum spectra from ALICE Pb–Pb collisions (Run 245545) with a numerically stabilized Blast-Wave model; Monte Carlo rejection sampling and a global two-species fit extract the kinetic freeze-out temperature and radial flow. |
| **TOTEM pp Elastic Scattering** | [Notebook](pp%20elastic%20scattering%20TOTEM%20Collab%2C%20Aspell%20et%20al.%20%282013%29.ipynb) · [Write-up](pp%20elastic%20scattering%20TOTEM%20Collab%2C%20Aspell%20et%20al.%20%282013%29%20Information.md) | Fits the differential elastic cross-section $d\sigma/dt$ of proton–proton scattering (TOTEM, Aspell et al. 2013) in log space to extract the nuclear slope parameter $B$ and $\chi^2/\mathrm{ndf}$, using an embedded reference spectrum. |
| **AI Analysis of Displaced Vertices** | [Notebook](AI%20Analyzation%20of%20Displaced%20Vertices.ipynb) · [Write-up](AI%20Analyzation%20of%20Displaced%20Vertices%20Information.md) | Simulates detector hits from long-lived particle decays and combines Hough-transform features with an MLP classifier to separate displaced-vertex tracks from background, plus a momentum-space signal/background study. Inspired by the Zooniverse New Particle Search. |

### Theoretical and Mathematical Physics

| Project | Links | Summary |
| :--- | :--- | :--- |
| **Bosonic String Spectrum** | [Notebook](Bosonic%20String%20Spectrum.ipynb) · [Write-up](Bosonic%20String%20Spectrum%20Information.md) | Computes exact state degeneracies of the 26-dimensional bosonic string from $1/\eta(\tau)^{24}$, verifies the asymptotic growth $d(N)\sim e^{4\pi\sqrt{N}}$ by fitting, and derives the Hagedorn temperature. |
| **Regge Trajectories and Veneziano Amplitude** | [Notebook](Regge%20Trajectories%20and%20Veneziano%20Amplitude.ipynb) · [Write-up](Regge%20Trajectories%20and%20Veneziano%20Amplitude%20Information.md) | Fits a Chew–Frautschi plot to PDG meson data, tests the trajectory on held-out states, compares nucleon and $\Delta$ trajectories, and inserts the fitted trajectory into the Veneziano amplitude to compare its poles with the meson spectrum. |
| **GKP ¾: Free N=4 SYM vs. AdS₅ Black Brane** | [Notebook](GKP%20%C2%BE%20Free%20N%3D4%20Super-Yang-Mills%20vs.%20AdS5%20Black-Brane%20Supergravity.ipynb) · [Write-up](GKP%20%C2%BE%20Free%20N%3D4%20Super-Yang-Mills%20vs.%20AdS5%20Black-Brane%20Supergravity%20Information.md) | Symbolically (SymPy) derives the free $\mathcal{N}=4$ SYM thermodynamics and compares it with the black 3-brane supergravity result, recovering the Gubser–Klebanov–Peet ratio $F_{\mathrm{strong}}/F_{\mathrm{free}} = 3/4$. |
| **Calabi–Yau Manifold Visualization** | [Notebook](Calabi_Yau_Manifold.ipynb) · [Write-up](Calabi_Yau_Manifold%20Information.md) | Ray-marches a quintic-inspired implicit surface ($\sum z_i^5 = 0$) projected into 3D and animates it as a rotation parameter varies. A mathematical visualization, not a physical simulation. |

### Classical Dynamics with Machine Learning

| Project | Links | Summary |
| :--- | :--- | :--- |
| **Three-Body Problem** | [Notebook](3-Body%20Simulation.ipynb) | Integrates the planar three-body problem from figure-eight orbit initial conditions with `solve_ivp`, trains a PyTorch MLP to predict the next state, and animates the autoregressive ML trajectory. |
| **Double Pendulum** | [Notebook](Double%20Pendulum.ipynb) | Integrates the chaotic double-pendulum equations of motion with `solve_ivp`, trains a PyTorch MLP to predict the next state, and animates the ML-predicted motion. |

## Setup and Requirements

The projects require **Python 3.9+** and the following packages, collected from the imports across all notebooks:

| Package | Used for |
| :--- | :--- |
| `numpy`, `scipy` | Numerical arrays, ODE integration, fitting, signal processing, special functions |
| `matplotlib` | All plotting and animations |
| `pandas` | Tabular results and data loading |
| `scikit-learn` | Random Forest, Isolation Forest, MLP classifiers, metrics |
| `torch` (PyTorch) | Neural networks (ATLAS, three-body, double pendulum) |
| `xgboost` | Gradient-boosted classifiers (ATLAS; optional, skipped if missing) |
| `seaborn` | Statistical plots (ATLAS) |
| `sympy` | Symbolic thermodynamics (GKP ¾) |
| `h5py`, `requests` | Downloading and reading LIGO HDF5 strain data |
| `imageio` | Assembling the Calabi–Yau animation |
| `ipython`, `jupyter` | Notebook display and inline animations |

Install everything with:

```bash
pip install numpy scipy matplotlib pandas scikit-learn torch xgboost seaborn sympy h5py requests imageio ipython jupyter
```

**Data notes**

- **GW150914** and **Z Boson Analysis** download their data at runtime (GWOSC and a public CMS dimuon CSV), so they need internet access.
- **ATLAS Dark Matter Search** looks for local ATLAS open-data CSV exports (`ATLAS_DM_ML_notebook_*.csv`), which are not included in this repository. The sections that need them are skipped if the files are missing; the Monte Carlo sections run without them.
- The remaining projects are self-contained (simulated or embedded data).

> **Note:** the `.ipynb` files in this repository currently contain plain Python source rather than Jupyter notebook JSON, so GitHub and Jupyter cannot open them as notebooks. They can be run directly with `python "<file>.ipynb"`, or their contents pasted into a Jupyter cell. Figures are shown in each project's write-up.

## Repository Layout

All files live at the repository root:

- `*.ipynb`: project source code, one file per project
- `* Information.md`: project write-ups with methods, results, and references
- `*.png` / `*.gif`: result figures embedded in the write-ups
