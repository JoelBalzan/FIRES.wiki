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
    git clone https://github.com/JoelBalzan/FRB_SIM.git
    cd FRB_SIM
    ```
## Usage

To run the simulation, use the following command:
```sh
python genfrb.py <scattering_time_scale> <frb_identifier>
```
e.g.
```sh
python scripts/genfrb.py 1.0 FRB_123
```
To Analyse the simulated FRB data, use the following command:
```sh
python processfrb.py <Name> <mode> <taums> <startms> <stopms> <startchan> <endchan> <rm0>
```
Supported Modes:
 - calcrm: Estimate Rotation Measure (RM).
 - iquv: Plot IQUV dynamic spectra.
 - lvpa: Plot L, V, and PA profiles.
 - dpa: Find PA change.

e.g.
```sh
python processfrb.py FRB_123 iquv 1.0 -1.5 2.5 0 0 0.0
```
# Acknowledgements
This project is based on the work by Tehya and Apurba Bera.
