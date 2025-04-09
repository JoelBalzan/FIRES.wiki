# FIRES: The Fast, Intense Radio Emission Simulator

Welcome to the **FIRES** Wiki! This documentation serves as a guide to help you understand, install, and use the FIRES package for simulating Fast Radio Bursts (FRBs) with scattering and polarization effects.

---

## Overview

**FRB_SIM** is a Python package designed to simulate FRBs with customizable parameters, including scattering timescales, noise levels, and polarization properties. It provides tools for generating dynamic spectra, saving simulation data, and visualizing results through various plots.

### Key Features:
- Simulate FRBs with Gaussian or sub-Gaussian pulse distributions.
- Apply scattering effects with adjustable timescales.
- Add noise and customize polarization properties.
- Generate and save dynamic spectra and polarization plots.
- Analyze polarization angle RMS and other FRB properties.

---

## Getting Started

### Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/JoelBalzan/FIRES.git
    cd FRB_SIM
    ```

2. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

3. Install the package in editable mode:
    ```bash
    pip install -e .
    ```

---

## Usage

### Command-Line Options

| **Flag**                  | **Type**   | **Default**       | **Description**                                                                                     |
|---------------------------|------------|-------------------|-----------------------------------------------------------------------------------------------------|
| `-t`, `--scattering_timescale_ms` | `float`   | `0.0`            | Scattering time scale(s) in milliseconds. Provide single values or ranges `(start,stop,step)`.      |
| `-f`, `--frb_identifier`  | `str`      | `FRB`             | Identifier for the simulated FRB.                                                                  |
| `-d`, `--output-dir`       | `str`      | `simfrbs/`        | Directory to save the simulated FRB data.                                                          |
| `-o`, `--obs_params`       | `str`      | `obs_params_path` | Path to observation parameters file.                                                               |
| `-g`, `--gauss_params`     | `str`      | `gauss_params_path` | Path to Gaussian parameters file.                                                                  |
| `--write`                  | `flag`     | `False`           | Save the simulation to disk.                                                                       |
| `-p`, `--plot`             | `str`      | `lvpa`            | Generate plots. Options: `all`, `None`, `iquv`, `lvpa`, `dpa`, `rm`, `pa_rms`.                     |
| `-s`, `--save-plots`       | `flag`     | `False`           | Save plots to disk.                                                                                |
| `--tz`                    | `float`    | `[0, 0]`          | Time zoom range for plots (start and end in milliseconds).                                         |
| `--fz`                    | `float`    | `[0, 0]`          | Frequency zoom range for plots (start and end in MHz).                                             |
| `-m`, `--mode`             | `str`      | `gauss`           | Mode for generating pulses: `gauss` or `sgauss`.                                                   |
| `--n-gauss`               | `int`      | **Required**      | Number of sub-Gaussians for each main Gaussian (required if `--mode` is `sgauss`).                 |
| `--seed`                  | `int`      | `None`            | Seed for repeatability in `sgauss` mode.                                                           |
| `--sg-width`              | `float`    | `[10, 50]`        | Min and max percentage of the main Gaussian width for sub-Gaussians.                               |
| `--noise`                 | `float`    | `0`               | Noise scale in the dynamic spectrum.                                                               |
| `--scatter`               | `flag`     | `True`            | Enable scattering.                                                                                 |
| `--no-scatter`            | `flag`     | `False`           | Disable scattering. Overrides `--scatter`.                                                        |
| `--figsize`               | `float`    | `[6, 10]`         | Figure size for plots (width and height in inches).                                                |


The `frb-sim` command-line tool allows you to customize and run FRB simulations. Below are some common use cases:

### Basic Simulation
Simulate an FRB with a scattering timescale of 0.5 ms:
```bash
frb-sim -t 0.5 --mode gauss --noise 2
```

## Contributing

We welcome contributions to improve the FRB_SIM package! If you'd like to contribute:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Submit a pull request with a detailed description of your changes.

---

## Acknowledgements

Acknowledgements
This project is based on the work by Tehya Conroy and Apurba Bera.

---


