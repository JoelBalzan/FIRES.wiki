# Functions for FRB Polarization Analysis

The [basicfns.py](https://github.com/JoelBalzan/FRB_SIM/blob/main/scripts/basicfns.py) file contains functions for analyzing the polarization properties of Fast Radio Bursts (FRBs). These functions include estimating the rotation measure (RM), correcting for RM, and estimating time profiles and spectra.

## Function List

- `pol_angle_diff(angle, ref_angle)`: Calculate the difference between two angles, taking care of wrapping around.
- `rm_synth(freq_ghz, iquv, diquv)`: Determine RM using RM synthesis with RMtool.
- `estimate_noise(dynspec, time_ms, left_window_ms, right_window_ms)`: Estimate noise spectra for IQUV.
- `estimate_rm(dynspec, freq_mhz, time_ms, noisespec, left_window_ms, right_window_ms, phi_range, dphi, start_chan, end_chan)`: Estimate rotation measure.
- `rm_correct_dynspec(dynspec, freq_mhz, rm0)`: Generate RM corrected dynamic spectrum.
- `est_profiles(dynspec, freq_mhz, time_ms, noisespec, start_chan, end_chan)`: Estimate time profiles.
- `est_spectra(dynspec, freq_mhz, time_ms, noisespec, left_window_ms, right_window_ms)`: Estimate spectra.

## Functions

### `pol_angle_diff`

Calculate the difference between two angles, taking care of wrapping around.

#### Inputs:
- `angle`: Array of angles in degrees.
- `ref_angle`: Reference angle in degrees.

#### Returns:
- `dpang`: Difference between angles in degrees.

### `rm_synth`

Determine RM using RM synthesis with RMtool.

#### Inputs:
- `freq_ghz`: Frequencies in GHz.
- `iquv`: I Q U V spectrum.
- `diquv`: I Q U V noise spectrum.

#### Returns:
- `res`: List containing RM, RM error, polarization angle, and polarization angle error.

### `estimate_noise`

Estimate noise spectra for IQUV.

#### Inputs:
- `dynspec`: Dynamic spectrum array.
- `time_ms`: Time array in ms.
- `left_window_ms`: Left window in ms for noise estimation.
- `right_window_ms`: Right window in ms for noise estimation.

#### Returns:
- `noisespec`: Noise spectrum.

### `estimate_rm`

Estimate rotation measure.

#### Inputs:
- `dynspec`: Dynamic spectrum array.
- `freq_mhz`: Frequency array in MHz.
- `time_ms`: Time array in ms.
- `noisespec`: Noise spectrum.
- `left_window_ms`: Left window in ms for RM estimation.
- `right_window_ms`: Right window in ms for RM estimation.
- `phi_range`: Range of RM values to search.
- `dphi`: Step size for RM search.
- `start_chan`: Starting channel index.
- `end_chan`: Ending channel index.

#### Returns:
- `res_rmtool`: List containing RM, RM error, polarization angle, and polarization angle error.

### `rm_correct_dynspec`

Generate RM corrected dynamic spectrum.

#### Inputs:
- `dynspec`: Dynamic spectrum array.
- `freq_mhz`: Frequency array in MHz.
- `rm0`: Rotation measure to correct for.

#### Returns:
- `new_dynspec`: RM corrected dynamic spectrum.

### `est_profiles`

Estimate time profiles.

#### Inputs:
- `dynspec`: Dynamic spectrum array.
- `freq_mhz`: Frequency array in MHz.
- `time_ms`: Time array in ms.
- `noisespec`: Noise spectrum.
- `start_chan`: Starting channel index.
- `end_chan`: Ending channel index.

#### Returns:
- `frb_time_series`: Object containing time profiles.

### `est_spectra`

Estimate spectra.

#### Inputs:
- `dynspec`: Dynamic spectrum array.
- `freq_mhz`: Frequency array in MHz.
- `time_ms`: Time array in ms.
- `noisespec`: Noise spectrum.
- `left_window_ms`: Left window in ms for spectra estimation.
- `right_window_ms`: Right window in ms for spectra estimation.

#### Returns:
- `frb_spectrum`: Object containing spectra.