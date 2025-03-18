# FRB Simulation Project

Welcome to the FRB Simulation Project! This project simulates Fast Radio Bursts (FRBs) with scattering and polarization effects. The simulation generates dynamic spectra for Gaussian pulses, applies scattering, and saves the simulated FRB data to disk. Additionally, it provides tools for analyzing the simulated FRB data.

## Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
  - [Generating Simulated FRB Data](#generating-simulated-frb-data)
  - [Analyzing Simulated FRB Data](#analyzing-simulated-frb-data)
- [Parameters](#parameters)
  - [Gaussian Parameters](#gaussian-parameters)
  - [Observation Parameters](#observation-parameters)
- [Output](#output)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Overview

This project provides a comprehensive framework for simulating and analyzing Fast Radio Bursts (FRBs). It includes scripts for generating simulated FRB data, applying scattering effects, and analyzing the resulting data.

## Installation

1. Clone the repository:
    ```sh
    git clone https://github.com/yourusername/FRB_SIM.git
    cd FRB_SIM
    ```

2. Install the required Python packages:
    ```sh
    pip install -r requirements.txt
    ```

## Usage

### Generating Simulated FRB Data

To run the simulation, use the following command:
```sh
python [genfrb.py](http://_vscodecontentref_/0) <scattering_time_scale> <frb_identifier>