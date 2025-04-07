# Welcome to the FRB_SIM Wiki

The **FRB_SIM** project is a Python-based package for simulating Fast Radio Bursts (FRBs) with scattering and polarization effects. This Wiki serves as a comprehensive guide to help you understand, install, and use the package effectively.

---

## Table of Contents

1. **[Introduction](#introduction)**
2. **[Installation](#installation)**
3. **[Usage](#usage)**
4. **[Command-Line Options](#command-line-options)**
5. **[Examples](#examples)**
6. **[Contributing](#contributing)**
7. **[Acknowledgements](#acknowledgements)**

---

## Introduction

**FRB_SIM** is designed to simulate FRBs with customizable parameters such as scattering timescales, frequency ranges, and time ranges. The package also provides tools for visualizing FRB properties through various plots.

Key features include:
- Simulating FRBs with Gaussian pulses and scattering effects.
- Saving simulated data to disk or returning it directly.
- Generating plots for Stokes parameters, polarization angles, and rotation measures.
- Zooming into specific time or frequency ranges for detailed analysis.

---

## Installation

To install the package, follow these steps:

1. Clone the repository:
    ```sh
    git clone https://github.com/JoelBalzan/FRB_SIM.git
    cd FRB_SIM
    ```

2. Install the required dependencies:
    ```sh
    pip install -r requirements.txt
    ```

3. Install the package in editable mode:
    ```sh
    pip install -e .
    ```

---

## Usage

The `frb-sim` command-line tool provides several options to customize the simulation of FRBs. Below is a summary of the available flags and their descriptions.

---

## Command-Line Options

| **Flag**                  | **Type**   | **Default**       | **Description**                                                                                     |
|---------------------------|------------|-------------------|-----------------------------------------------------------------------------------------------------|
| `-t`, `--scattering_timescale_ms` | `float`   | **Required**    | Scattering time scale in milliseconds.                                                             |
| `-f`, `--frb_identifier`  | `str`      | `FRB`             | Identifier for the simulated FRB.                                                                  |
| `-d`, `--output-dir`       | `str`      | `simfrbs/`        | Directory to save the simulated FRB data.                                                          |
| `-o`, `--obs_params`       | `str`      | `obs_params_path` | Observation parameters for the simulated FRB.                                                      |
| `-g`, `--gauss_params`     | `str`      | `gauss_params_path` | Gaussian parameters for the simulated FRB.                                                         |
| `--no-write`               | `flag`     | `False`           | If set, the simulation will not be saved to disk and will return the data instead.                 |
| `-p`, `--plot`             | `str`      | `lvpa`            | Generate plots. Options: `all`, `None`, `iquv`, `lvpa`, `dpa`, `rm`.                               |
| `-s`, `--save-plots`       | `flag`     | `False`           | Save plots to disk.                                                                                |
| `--tz`                    | `float`    | `[0, 0]`          | Time zoom range for plots. Provide two values: start time and end time (in milliseconds).          |
| `--fz`                    | `float`    | `[0, 0]`          | Frequency zoom range for plots. Provide two values: start frequency and end frequency (in MHz).    |
| `-m`, `--mode`             | `str`      | `gauss`           | Mode for generating pulses: `gauss` or `sgauss`.                                                   |
| `--n-gauss`               | `int`      | **Required**      | Number of sub-Gaussians to generate for each main Gaussian (required if `--mode` is `sgauss`).      |
| `--seed`                  | `int`      | `None`            | Set seed for repeatability in `sgauss` mode.                                                       |
| `--sg-width`              | `float`    | `[10, 50]`        | Minimum and maximum percentage of the main Gaussian width to generate micro-Gaussians.             |
| `--noise`                 | `float`    | `2`               | Noise scale in the dynamic spectrum. Multiplied by the standard deviation of each frequency channel.|
| `--scatter`               | `flag`     | `True`            | Enable scattering.                                                                                 |
| `--no-scatter`            | `flag`     | `False`           | Disable scattering. Overrides `--scatter` if both are provided.                                    |
| `--figsize`               | `float`    | `[6, 10]`         | Figure size for plots. Provide two values: width and height (in inches).                           |

---

## Examples

### Basic Simulation
1. Basic simulation with scattering:
```sh
frb-sim -t 0.5 --mode gauss --noise 2
```
2. Simulation with 2 main gaussians comprised of (30 and 20) sub-gaussians with widths of ~10% and ~40% of their respective main gaussians:
```sh
frb-sim -t 0.5 --mode sgauss --n-gauss 30 20 --sg-width 10 40
```
---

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


