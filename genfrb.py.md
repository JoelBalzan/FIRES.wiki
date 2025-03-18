# Simulating FRBs

The [genfrb.py](https://github.com/JoelBalzan/FRB_SIM/blob/main/scripts/genfrb.py) file is the main script for generating and saving simulated Fast Radio Burst (FRB) data. This script simulates scattering effects and generates dynamic spectra for Gaussian pulses.

## Overview

This script performs the following steps:
1. Reads input parameters from the command line.
2. Generates an array of frequency channels and time bins.
3. Loads Gaussian parameters from a file.
4. Generates an initial dispersed dynamic spectrum with Gaussian components.
5. Applies scattering to the dynamic spectrum.
6. Saves the simulated FRB data to disk.

## Usage

To run the simulation, use the following command:
```sh
python genfrb.py <scattering_time_scale> <frb_identifier>