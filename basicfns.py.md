# `basicfns.py` Wiki Page

The `basicfns.py` module contains core functions for processing and analyzing Fast Radio Burst (FRB) data. These functions handle tasks such as scattering, polarization analysis, rotation measure (RM) synthesis, noise estimation, and dynamic spectrum processing.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Functions](#key-functions)
   - [Scattering Functions](#scattering-functions)
   - [Dynamic Spectrum Processing](#dynamic-spectrum-processing)
   - [Rotation Measure (RM) Analysis](#rotation-measure-rm-analysis)
   - [Noise Estimation](#noise-estimation)
   - [Stokes Parameter Calculations](#stokes-parameter-calculations)
3. [Usage Examples](#usage-examples)
4. [Dependencies](#dependencies)

---

## Overview

This module provides the following capabilities:
- Simulating scattering effects on Stokes parameters.
- Correcting dynamic spectra for Faraday rotation.
- Estimating noise and extracting time profiles from dynamic spectra.
- Performing RM synthesis and RM cleaning using external tools.
- Calculating polarization properties such as angles and fractional polarizations.

---

## Key Functions

### Scattering Functions

#### `scatter_stokes`
Applies scattering to all Stokes parameters (`IQUV`) using a causal exponential impulse response function (IRF).

**Inputs**:
- `dspec`: Dynamic spectrum array (`IQUV`).
- `freq_mhz`: Frequency array in MHz.
- `time_ms`: Time array in milliseconds.
- `tau_ms`: Reference scattering timescale at `ref_freq_mhz`.
- `sc_idx`: Scattering index (e.g., -4).
- `ref_freq_mhz`: Reference frequency in MHz.

**Returns**:
- `sc_dspec`: Scattered dynamic spectrum.

---

#### `scatter_stokes_chan`
Applies scattering to a single Stokes parameter (`I`) using a causal exponential IRF with padding to prevent boundary artifacts.

**Inputs**:
- `stokes_I`: 1D array of Stokes I values.
- `freq_mhz`: Channel frequency in MHz.
- `time_ms`: Time array in milliseconds.
- `tau_ms`: Reference scattering timescale at `ref_freq_mhz`.
- `sc_idx`: Scattering index.
- `ref_freq_mhz`: Reference frequency in MHz.

**Returns**:
- `sc_stokes_I`: Scattered Stokes I.
- `tau_cms`: Scattering timescale at `freq_mhz`.

---

### Dynamic Spectrum Processing

#### `process_dynspec`
Processes the dynamic spectrum by applying RM correction, estimating noise, and extracting time profiles.

**Inputs**:
- `dynspec`: Dynamic spectrum array.
- `frequency_mhz_array`: Frequency array in MHz.
- `time_ms_array`: Time array in milliseconds.
- `startms`: Start time for processing in milliseconds.
- `stopms`: Stop time for processing in milliseconds.
- `startchan`: Starting channel index.
- `endchan`: Ending channel index.
- `rm`: Rotation measure array.

**Returns**:
- `tsdata`: Time profiles.
- `corrdspec`: RM-corrected dynamic spectrum.
- `noisespec`: Noise spectrum.

---

### Rotation Measure (RM) Analysis

#### `rm_synth`
Performs RM synthesis using the RMtools library.

**Inputs**:
- `freq_ghz`: Frequency array in GHz.
- `iquv`: Stokes parameters (`IQUV`).
- `diquv`: Noise in Stokes parameters.
- `outdir`: Output directory for saving results.
- `save`: Boolean flag to save results.

**Returns**:
- `res`: List containing RM, RM error, polarization angle, and polarization angle error.

---

#### `rm_correct_dynspec`
Applies RM correction to the dynamic spectrum.

**Inputs**:
- `dynspec`: Dynamic spectrum array.
- `freq_mhz`: Frequency array in MHz.
- `rm0`: Rotation measure to correct for.

**Returns**:
- `new_dynspec`: RM-corrected dynamic spectrum.

---

### Noise Estimation

#### `estimate_noise`
Estimates the noise spectrum for `IQUV` parameters.

**Inputs**:
- `dynspec`: Dynamic spectrum array.
- `time_ms`: Time array in milliseconds.
- `left_window_ms`: Left window for noise estimation in milliseconds.
- `right_window_ms`: Right window for noise estimation in milliseconds.

**Returns**:
- `noisespec`: Noise spectrum.

---

### Stokes Parameter Calculations

#### `calculate_stokes`
Calculates Stokes parameters (`Q`, `U`, `V`) based on input parameters.

**Inputs**:
- `temp_dynspec`: Dynamic spectrum array.
- `lin_pol_frac`: Linear polarization fraction.
- `circ_pol_frac`: Circular polarization fraction.
- `faraday_rot_angle`: Faraday rotation angle.

**Returns**:
- `stokes_q`: Stokes Q.
- `stokes_u`: Stokes U.
- `stokes_v`: Stokes V.

---
