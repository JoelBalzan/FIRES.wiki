# Gaussian Parameters (gparams.txt)

The [[gparams.txt]](https://github.com/JoelBalzan/FRB_SIM/blob/main/scripts/gparams.txt) file contains the parameters for the Gaussian components used in the FRB simulation. Each row in the file represents a Gaussian component with various properties such as time offset, width, peak amplitude, spectral index, dispersion measure, rotation measure, polarization angle, and polarization fractions.

## File Structure

- The first row is a header that describes the columns.
- The first entry is a dummy entry and should not be removed.
- Each subsequent row represents a Gaussian component.

## Columns

The columns in the `gparams.txt` file are as follows:

1. **t0(ms)**: Time offset of the Gaussian pulse in milliseconds.
2. **W(ms)**: Width of the Gaussian pulse in milliseconds.
3. **Peak**: Peak amplitude of the Gaussian pulse.
4. **Spec**: Spectral index of the Gaussian pulse.
5. **DM**: Dispersion measure in pc/cm³.
6. **RM**: Rotation measure in rad/m².
7. **PA(rad)**: Polarization angle in radians.
8. **(L/I)**: Linear polarization fraction.
9. **(V/I)**: Circular polarization fraction.
10. **dpadt(rad/ms)**: Change in polarization angle with time in rad/ms.
11. **Other**: Placeholder for any additional parameters.