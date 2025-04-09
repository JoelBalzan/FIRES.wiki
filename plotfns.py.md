# `plotfns.py` Wiki Page

The `plotfns.py` module contains functions for visualizing the results of Fast Radio Burst (FRB) simulations. These functions generate plots for dynamic spectra, Stokes parameters, polarization angle (PA), and other properties. The module supports saving plots to disk and displaying them interactively.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Functions](#key-functions)
   - [plot_stokes](#plot_stokes)
   - [plot_dpa](#plot_dpa)
   - [plot_ilv_pa_ds](#plot_ilv_pa_ds)
   - [plot_pa_rms_vs_scatter](#plot_pa_rms_vs_scatter)
3. [Features](#features)

---

## Overview

The `plotfns.py` module provides tools for visualizing FRB simulation data, including:
- **Dynamic Spectra**:
  - Visualize Stokes parameters (`IQUV`) as a function of time and frequency.
- **Polarization Analysis**:
  - Plot polarization angle (PA) and its rate of change (`dPA/dt`).
  - Visualize the RMS of PA as a function of scattering timescale.
- **Customizable Plots**:
  - Control figure size, save plots to disk, and toggle interactive display.

---

## Key Functions

### `plot_stokes`

Plots the Stokes parameters (`IQUV`) as time series and dynamic spectra.

**Inputs**:
- `fname`: Filename for saving the plot.
- `outdir`: Output directory for saving the plot.
- `dspec4`: Dynamic spectrum array for `IQUV`.
- `iquvt`: Time series array for `IQUV`.
- `fmhzarr`: Frequency array in MHz.
- `tmsarr`: Time array in milliseconds.
- `xlim`: X-axis limits for the plot.
- `save`: Boolean indicating whether to save the plot.
- `figsize`: Tuple specifying the figure size (width, height).
- `show_plots`: Boolean indicating whether to display the plot interactively.

---

### `plot_dpa`

Plots the polarization angle (PA) and its rate of change (`dPA/dt`).

**Inputs**:
- `fname`: Filename for saving the plot.
- `outdir`: Output directory for saving the plot.
- `noistks`: Noise levels for each Stokes parameter.
- `frbdat`: FRB data object containing PA and `dPA/dt`.
- `tmsarr`: Time array in milliseconds.
- `ntp`: Number of points for slope calculation.
- `save`: Boolean indicating whether to save the plot.
- `figsize`: Tuple specifying the figure size (width, height).
- `show_plots`: Boolean indicating whether to display the plot interactively.

---

### `plot_ilv_pa_ds`

Plots the Stokes parameters (`I`, `L`, `V`), dynamic spectrum, and polarization angle.

**Inputs**:
- `sc_dspec`: Dynamic spectrum data.
- `freq_mhz`: Frequency array in MHz.
- `time_ms`: Time array in milliseconds.
- `save`: Boolean indicating whether to save the plot.
- `fname`: Filename for saving the plot.
- `outdir`: Output directory for saving the plot.
- `tsdata`: Time series data object.
- `noistks`: Noise levels for each Stokes parameter.
- `figsize`: Tuple specifying the figure size (width, height).
- `scatter`: Scattering mode identifier.
- `show_plots`: Boolean indicating whether to display the plot interactively.

---

### `plot_pa_rms_vs_scatter`

Plots the RMS of the polarization angle (PA) and its error bars as a function of scattering timescale.

**Inputs**:
- `scatter_timescales`: Array of scattering timescales.
- `pa_rms`: Array of PA RMS values.
- `dpa_rms`: Array of errors associated with the PA RMS values.
- `save`: Boolean indicating whether to save the plot.
- `fname`: Filename for saving the plot.
- `outdir`: Output directory for saving the plot.
- `figsize`: Tuple specifying the figure size (width, height).
- `show_plots`: Boolean indicating whether to display the plot interactively.

---

## Features

### Key Features of the Module:
1. **Dynamic Spectra Visualization**:
   - Plot Stokes parameters (`IQUV`) as time series and 2D spectra.
   - Highlight polarization properties such as linear (`L`) and circular (`V`) polarization.

2. **Polarization Analysis**:
   - Plot polarization angle (PA) and its rate of change (`dPA/dt`).
   - Visualize the RMS of PA as a function of scattering timescale.

3. **Customizable Output**:
   - Save plots to disk in high-resolution PDF format.
   - Control figure size and toggle interactive display with `show_plots`.
---