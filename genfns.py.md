# `genfns.py` Wiki Page

The `genfns.py` module contains functions for generating and simulating dynamic spectra for Fast Radio Bursts (FRBs). These functions handle tasks such as Gaussian pulse generation, scattering, dispersion, Faraday rotation, and noise addition. The module supports both single Gaussian and sub-Gaussian pulse distributions.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Functions](#key-functions)
   - [Gaussian Dynamic Spectrum](#gaussian-dynamic-spectrum)
   - [Sub-Gaussian Dynamic Spectrum](#sub-gaussian-dynamic-spectrum)
3. [Features](#features)
4. [Usage Examples](#usage-examples)
5. [Dependencies](#dependencies)

---

## Overview

The `genfns.py` module provides tools to simulate FRB dynamic spectra with customizable parameters such as:
- Frequency and time resolution.
- Dispersion measure (DM) and scattering effects.
- Polarization properties (linear and circular polarization fractions).
- Noise addition and Faraday rotation.

The module supports generating dynamic spectra for both single Gaussian pulses and sub-Gaussian distributions, allowing for detailed modeling of FRB signals.

---

## Key Functions

### Gaussian Dynamic Spectrum

#### `gauss_dynspec`
Generates a dynamic spectrum for Gaussian pulses.

**Inputs**:
- `freq_mhz`: Frequency array in MHz.
- `time_ms`: Time array in milliseconds.
- `chan_width_mhz`: Frequency resolution in MHz.
- `time_res_ms`: Time resolution in milliseconds.
- `spec_idx`: Spectral index array.
- `peak_amp`: Peak amplitude array.
- `width_ms`: Width of the Gaussian pulse in milliseconds.
- `loc_ms`: Location of the Gaussian pulse in milliseconds.
- `dm`: Dispersion measure in pc/cm³.
- `pol_angle`: Polarization angle array.
- `lin_pol_frac`: Linear polarization fraction array.
- `circ_pol_frac`: Circular polarization fraction array.
- `delta_pol_angle`: Change in polarization angle with time.
- `rm`: Rotation measure array.
- `seed`: Random seed for reproducibility.
- `noise`: Noise level (scale factor).
- `scatter`: Boolean flag to enable scattering.
- `tau_ms`: Reference scattering timescale in milliseconds.
- `sc_idx`: Scattering index.
- `ref_freq_mhz`: Reference frequency in MHz.

**Returns**:
- `dynspec`: Dynamic spectrum array for all Stokes parameters (`IQUV`).

---

### Sub-Gaussian Dynamic Spectrum

#### `sub_gauss_dynspec`
Generates a dynamic spectrum for multiple main Gaussians, each with a distribution of sub-Gaussians.

**Inputs**:
- Same as `gauss_dynspec`, with additional parameters:
  - `num_sub_gauss`: Number of sub-Gaussians for each main Gaussian.
  - `width_range`: Range of sub-Gaussian widths as a percentage of the main Gaussian width.

**Returns**:
- `dynspec`: Dynamic spectrum array for all Stokes parameters (`IQUV`).

---

## Features

### Key Features of the Module:
1. **Dispersion**:
   - Simulates dispersion delays based on the dispersion measure (DM).
   - Uses the formula:  
     \[
     \text{Delay (ms)} = 4.15 \cdot \text{DM} \cdot \left( \frac{1}{\text{freq}^2} - \frac{1}{\text{ref\_freq}^2} \right)
     \]

2. **Scattering**:
   - Applies scattering effects using the `scatter_stokes_chan` function.
   - Scattering timescales are frequency-dependent and follow a power-law relationship.

3. **Faraday Rotation**:
   - Applies Faraday rotation to polarization angles based on the rotation measure (RM).

4. **Noise Addition**:
   - Adds Gaussian noise to Stokes I before calculating Stokes Q, U, and V.

5. **Polarization**:
   - Calculates Stokes Q, U, and V based on linear and circular polarization fractions.

---