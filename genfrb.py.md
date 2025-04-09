# `genfrb.py` Wiki Page

The `genfrb.py` module is the core of the FRB_SIM package, responsible for generating simulated Fast Radio Bursts (FRBs) with customizable properties. It supports scattering, dispersion, polarization, and noise effects, and can output dynamic spectra or polarization angle RMS (PA RMS) values.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Functions](#key-functions)
   - [generate_frb](#generate_frb)
   - [process_dynspec_with_pa_rms](#process_dynspec_with_pa_rms)
   - [generate_dynspec](#generate_dynspec)
3. [Features](#features)
4. [Usage Examples](#usage-examples)
5. [Dependencies](#dependencies)

---

## Overview

The `genfrb.py` module provides tools to simulate FRBs with the following features:
- **Dynamic Spectrum Generation**:
  - Supports Gaussian and sub-Gaussian pulse distributions.
  - Includes scattering, dispersion, and noise effects.
- **Polarization Analysis**:
  - Calculates Stokes parameters (`IQUV`).
  - Computes polarization angle RMS (PA RMS) and its error.
- **Customizable Parameters**:
  - Scattering timescales, dispersion measures, rotation measures, and more.
- **Output Options**:
  - Save simulated FRB data to disk.
  - Generate PA RMS values for multiple scattering timescales.

---

## Key Functions

### `generate_frb`

Generates a simulated FRB with a dispersed and scattered dynamic spectrum.

**Inputs**:
- `scattering_timescale_ms`: Scattering timescale(s) in milliseconds.
- `frb_identifier`: Identifier for the simulated FRB.
- `data_dir`: Directory to save the output data.
- `mode`: Pulse generation mode (`gauss` or `sgauss`).
- `num_micro_gauss`: Number of sub-Gaussians for each main Gaussian (used in `sgauss` mode).
- `seed`: Random seed for reproducibility.
- `width_range`: Range of sub-Gaussian widths as a percentage of the main Gaussian width.
- `write`: Boolean flag to save the output data.
- `obs_params`: Path to observation parameters file.
- `gauss_params`: Path to Gaussian parameters file.
- `noise`: Noise level (scale factor).
- `scatter`: Boolean flag to enable scattering.
- `plot`: Plot mode (`pa_rms` or other).
- `startms`, `stopms`: Time range for processing in milliseconds.
- `startchan`, `endchan`: Frequency channel range for processing.

**Returns**:
- If `plot != 'pa_rms'`: Simulated FRB data and rotation measure (RM).
- If `plot == 'pa_rms'`: Arrays of PA RMS values and their errors for each scattering timescale.

---

### `process_dynspec_with_pa_rms`

Processes the dynamic spectrum to calculate PA RMS and its error.

**Inputs**:
- `dynspec`: Dynamic spectrum array.

**Returns**:
- `pa_rms`: Polarization angle RMS.
- `pa_rms_error`: Error in the polarization angle RMS.

---

### `generate_dynspec`

Generates the dynamic spectrum for the FRB.

**Inputs**:
- `mode`: Pulse generation mode (`gauss` or `sgauss`).
- `s`: Scattering timescale (optional, defaults to `scattering_timescale_ms`).

**Returns**:
- `dynspec`: Dynamic spectrum array for all Stokes parameters (`IQUV`).

---

## Features

### Key Features of the Module:
1. **Dynamic Spectrum Simulation**:
   - Generates dynamic spectra with customizable frequency and time resolutions.
   - Supports Gaussian and sub-Gaussian pulse distributions.

2. **Dispersion**:
   - Simulates dispersion delays based on the dispersion measure (DM).

3. **Scattering**:
   - Applies scattering effects using the `scatter_stokes_chan` function.

4. **Polarization**:
   - Calculates Stokes parameters (`IQUV`) and polarization angle RMS.

5. **Noise Addition**:
   - Adds Gaussian noise to Stokes I before calculating Stokes Q, U, and V.

6. **Output Options**:
   - Save simulated FRB data to disk in `.pkl` format.
   - Generate PA RMS values for multiple scattering timescales.

---