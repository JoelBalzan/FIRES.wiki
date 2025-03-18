# Plotting Functions (plotfns.py)

The [plotfns.py](https://github.com/JoelBalzan/FRB_SIM/blob/main/scripts/plotfns.py) file contains various plotting functions used to visualize the results of the FRB simulation (from [genfrb.py](https://github.com/JoelBalzan/FRB_SIM/blob/main/scripts/genfrb.py)). These functions generate plots for Stokes parameters, dynamic spectra, polarization angles, and more.

## Function List

- `plot_stokes(plotdir, dspec4, iquvt, fmhzarr, tmsarr, xlim, fsize)`: Plot Stokes IQUV profiles and dynamic spectra.
- `plot_ilv_pa_ds(plotdir, noistks, dspec4, frbdat, fmhzarr, tmsarr, xlim, fsize)`: Plot ILV and PA profiles, and I dynamic spectrum.
- `plot_dpa(plotdir, noistks, frbdat, tmsarr, fsize, ntp)`: Plot PA profile and dPA/dt.

## Functions

### `plot_stokes`

Plot Stokes IQUV profiles and dynamic spectra.

#### Inputs:
- `plotdir`: Directory to save the plot.
- `dspec4`: Dynamic spectrum array.
- `iquvt`: IQUV time series array.
- `fmhzarr`: Frequency array in MHz.
- `tmsarr`: Time array in ms.
- `xlim`: X-axis limits for the plot.
- `fsize`: Figure size.

#### Description:
This function generates a plot of the Stokes IQUV profiles and dynamic spectra. It includes subplots for each Stokes parameter (I, Q, U, V) and displays the normalized flux density over time.

### `plot_ilv_pa_ds`

Plot ILV and PA profiles, and I dynamic spectrum.

#### Inputs:
- `plotdir`: Directory to save the plot.
- `noistks`: Noise levels for each Stokes parameter.
- `dspec4`: Dynamic spectrum array.
- `frbdat`: FRB data object.
- `fmhzarr`: Frequency array in MHz.
- `tmsarr`: Time array in ms.
- `xlim`: X-axis limits for the plot.
- `fsize`: Figure size.

#### Description:
This function generates a plot of the ILV and PA profiles, as well as the I dynamic spectrum. It includes subplots for the normalized flux density, dynamic spectrum, and polarization angle over time.

### `plot_dpa`

Plot PA profile and dPA/dt.

#### Inputs:
- `plotdir`: Directory to save the plot.
- `noistks`: Noise levels for each Stokes parameter.
- `frbdat`: FRB data object.
- `tmsarr`: Time array in ms.
- `fsize`: Figure size.
- `ntp`: Number of points for slope calculation.

#### Description:
This function generates a plot of the polarization angle (PA) profile and the rate of change of PA (dPA/dt). It calculates the slope of the PA profile using a specified number of points and displays the results.