# `processfrb.py` Wiki Page

The `processfrb.py` module is responsible for handling the processing and visualization of Fast Radio Burst (FRB) data. It integrates dynamic spectrum processing, polarization analysis, and plotting functionalities to provide insights into the simulated FRB data.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Functions](#key-functions)
   - [plots](#plots)
3. [Features](#features)

---

## Overview

The `processfrb.py` module provides tools for:
- Processing dynamic spectra to extract time profiles, corrected spectra, and noise estimates.
- Visualizing FRB data through various plots, including:
  - Stokes parameters (`IQUV`).
  - Polarization angle (PA) and its rate of change (`dPA/dt`).
  - RMS of PA vs scattering timescale.
- Supporting multiple plotting modes for flexibility in analysis.

---

## Key Functions

### `plots`

The `plots` function is the central plotting function for FRB data. It handles the generation of various plots based on the specified mode.

**Inputs**:
- `fname`: Filename for saving the plots.
- `FRB_data`: FRB data object containing the dynamic spectrum and related properties.
- `mode`: Plotting mode. Options include:
  - `"all"`: Generate all available plots.
  - `"iquv"`: Plot Stokes parameters (`IQUV`).
  - `"lvpa"`: Plot linear (`L`), circular (`V`), and polarization angle (PA).
  - `"dpa"`: Plot the rate of change of polarization angle (`dPA/dt`).
  - `"rm"`: Estimate and plot rotation measure (RM).
  - `"pa_rms"`: Plot RMS of PA vs scattering timescale.
- `startms`, `stopms`: Time range for processing in milliseconds.
- `startchan`, `endchan`: Frequency channel range for processing.
- `rm`: Rotation measure array.
- `outdir`: Output directory for saving the plots.
- `save`: Boolean indicating whether to save the plots.
- `figsize`: Tuple specifying the figure size (width, height).
- `scattering_timescale`: Array of scattering timescales.
- `pa_rms`: Array of PA RMS values (used in `"pa_rms"` mode).
- `dpa_rms`: Array of errors associated with PA RMS values (used in `"pa_rms"` mode).
- `show_plots`: Boolean indicating whether to display the plots interactively.

**Functionality**:
- Processes the dynamic spectrum to extract time profiles, corrected spectra, and noise estimates.
- Generates plots based on the specified mode.
- Saves the plots to disk if `save=True`.
- Displays the plots interactively if `show_plots=True`.

---

## Features

### Key Features of the Module:
1. **Dynamic Spectrum Processing**:
   - Extracts time profiles, corrected spectra, and noise estimates from the dynamic spectrum.

2. **Flexible Plotting Modes**:
   - Supports multiple modes for visualizing different aspects of FRB data:
     - `"iquv"`: Stokes parameters.
     - `"lvpa"`: Linear and circular polarization with PA.
     - `"dpa"`: Rate of change of PA.
     - `"rm"`: Rotation measure estimation.
     - `"pa_rms"`: RMS of PA vs scattering timescale.

3. **Customizable Output**:
   - Save plots to disk in high-resolution formats.
   - Control figure size and toggle interactive display.

4. **Error Handling**:
   - Handles invalid or noisy data gracefully by masking or skipping problematic values.

---