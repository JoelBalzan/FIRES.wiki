# Welcome to the FRB_SIM Wiki

The **FRB_SIM** project is a Python-based package for simulating Fast Radio Bursts (FRBs) with scattering and polarization effects. This Wiki serves as a comprehensive guide to help you understand, install, and use the package effectively.

---

## Table of Contents

1. **[Introduction](#introduction)**
2. **[Installation](#installation)**
3. **[Usage](#usage)**
4. **[Command-Line Options](#command-line-options)**
5. **[Examples](#examples)**
6. **[Project Structure](#project-structure)**
7. **[Contributing](#contributing)**
8. **[Acknowledgements](#acknowledgements)**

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

| Flag                          | Type       | Default Value          | Description                                                                 |
|-------------------------------|------------|------------------------|-----------------------------------------------------------------------------|
| `-t`, `--scattering_timescale_ms` | `float`    | **Required**           | Scattering time scale in milliseconds.                                      |
| `-f`, `--frb_identifier`          | `str`      | `FRB`                  | Identifier for the simulated FRB.                                           |
| `-d`, `--output-dir`              | `str`      | `simfrbs/`             | Directory to save the simulated FRB data.                                   |
| `-o`, `--obs_params`              | `str`      | `utils/obsparams.txt`  | Path to the observation parameters file.                                    |
| `-g`, `--gauss_params`            | `str`      | `utils/gparams.txt`    | Path to the Gaussian parameters file.                                       |
| `--no-write`                      | `flag`     | `False`                | If set, the simulation will not be saved to disk and will return the data instead. |
| `--plot`                          | `str`      | `all`                  | Generate plots. Pass `all` for all plots or specify a plot name (`iquv`, `lvpa`, `dpa`, `rm`). |
| `--tz`                            | `float` x2 | `[0, 0]`               | Time zoom range for plots. Provide two values: start time and end time (ms).|
| `--fz`                            | `float` x2 | `[0, 0]`               | Frequency zoom range for plots. Provide two values: start frequency and end frequency (MHz). |
| `--rm`                            | `int`      | `-1`                   | Gaussian component to use for RM correction. Default is `-1` (last component). |

---

## Examples

### Basic Simulation
Simulate an FRB with a scattering timescale of 0.5 ms:
```sh
frb-sim -t 0.5
```
---

## Project Structure

FRB_SIM/
├── src/
│   ├── frb_sim/
│   │   ├── main.py                # Entry point for the simulation
│   │   ├── functions/
│   │   │   ├── genfrb.py          # FRB generation logic
│   │   │   ├── processfrb.py      # Plotting and processing logic
│   │   └── utils/
│   │       ├── obsparams.txt      # Observation parameters
│   │       ├── gparams.txt        # Gaussian parameters
├── [requirements.txt](http://_vscodecontentref_/0)               # Python dependencies
└── [README.md](http://_vscodecontentref_/1)                      # Documentation

---

## Contributing

We welcome contributions to improve the FRB_SIM package! If you'd like to contribute:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Submit a pull request with a detailed description of your changes.

---

## Acknowledgements

Acknowledgements
This project is based on the work by Tehya and Apurba Bera &mdash special thanks to all contributors for their efforts in improving the package.

---


