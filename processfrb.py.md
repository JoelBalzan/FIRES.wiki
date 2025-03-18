# FRB Polarization Analysis

The [processfrb.py](https://github.com/JoelBalzan/FRB_SIM/blob/main/scripts/processfrb.py) file is a script for analyzing the polarization properties of Fast Radio Bursts (FRBs). This script estimates the rotation measure (RM), corrects for RM, and generates various plots for visualizing the results.

## Overview

This script performs the following steps:
1. Reads input parameters from the command line.
2. Loads the simulated FRB data from a pickle file.
3. Estimates noise spectra.
4. Depending on the mode, either estimates the RM or corrects for a given RM.
5. Generates plots for visualizing the results.

## Usage

To analyze the simulated FRB data, use the following command:
```sh
python processfrb.py <Name> <mode> <taums> <startms> <stopms> <startchan> <endchan> <rm0>