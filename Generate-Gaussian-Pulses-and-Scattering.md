# Functions for Generating Gaussians and Simulating Scattering (genfns.py)

The [genfns.py](https://github.com/JoelBalzan/FRB_SIM/blob/main/scripts/genfns.py) file contains functions for simulating scattering and generating dynamic spectra for Fast Radio Bursts (FRBs). These functions are essential for creating realistic FRB simulations with scattering and polarization effects.

## Function List

- `gauss_dynspec(freq_mhz, time_ms, chan_width_mhz, time_res_ms, spec_idx, peak_amp, width_ms, loc_ms, dm, pol_angle, lin_pol_frac, circ_pol_frac, delta_pol_angle, rm, time_per_bin_ms)`: Generate dynamic spectrum for Gaussian pulses.
- `scatter_dynspec(dspec, freq_mhz, time_ms, chan_width_mhz, time_res_ms, tau_ms, sc_idx, rm=0.0)`: Scatter a given dynamic spectrum.

## Functions

### `gauss_dynspec`

Generate dynamic spectrum for Gaussian pulses.

#### Inputs:
- `freq_mhz`: Frequency array in MHz.
- `time_ms`: Time array in ms.
- `chan_width_mhz`: Frequency resolution in MHz.
- `time_res_ms`: Time resolution in ms.
- `spec_idx`: Spectral index array.
- `peak_amp`: Peak amplitude array.
- `width_ms`: Width of the Gaussian pulse in ms.
- `loc_ms`: Location of the Gaussian pulse in ms.
- `dm`: Dispersion measure in pc/cm³.
- `pol_angle`: Polarization angle array.
- `lin_pol_frac`: Linear polarization fraction array.
- `circ_pol_frac`: Circular polarization fraction array.
- `delta_pol_angle`: Change in polarization angle with time.
- `rm`: Rotation measure array.
- `time_per_bin_ms`: Time per bin in ms.

#### Description:
This function generates a dynamic spectrum for Gaussian pulses. It calculates the normalized amplitude for each frequency, applies Faraday rotation, and adds the Gaussian pulse to the dynamic spectrum. The function also calculates the dispersion delay and applies it to the dynamic spectrum.

### `scatter_dynspec`

Scatter a given dynamic spectrum.

#### Inputs:
- `dspec`: Dynamic spectrum array.
- `freq_mhz`: Frequency array in MHz.
- `time_ms`: Time array in ms.
- `chan_width_mhz`: Frequency resolution in MHz.
- `time_res_ms`: Time resolution in ms.
- `tau_ms`: Scattering time scale in ms.
- `sc_idx`: Scattering index.
- `rm`: Rotation measure to correct for (default is 0.0).

#### Description:
This function scatters a given dynamic spectrum. It calculates the scattering time scale for each frequency, applies the impulse response function, and convolves the dynamic spectrum with the impulse response function. The function also adds noise to the scattered dynamic spectrum and calculates the linear polarization intensity. It then estimates the noise spectra, corrects for the given RM, and estimates the time profiles. Finally, it plots the polarization angle and the mean across all frequency channels.