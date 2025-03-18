# Gaussian Parameters (gparams.txt)

The `gparams.txt` file contains the parameters for the Gaussian components used in the FRB simulation. Each row in the file represents a Gaussian component with various properties such as time offset, width, peak amplitude, spectral index, dispersion measure, rotation measure, polarization angle, and polarization fractions.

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

## Example

Here is an example of the `gparams.txt` file:

```plaintext
#	Parameters for Gaussian components	
#
#	DO NOT remove the first (dummy) entry!
#
#	Each row represents a Gaussian components
#
#	Columns:
#	t0(ms)		  - Time offset of the Gaussian pulse in milliseconds
#	W(ms)		  - Width of the Gaussian pulse in milliseconds
#	Peak		  - Peak amplitude of the Gaussian pulse
#	Spec		  - Spectral index of the Gaussian pulse
#	DM			  - Dispersion measure in pc/cm^3
#	RM			  - Rotation measure in rad/m^2
#	PA(rad)		  - Polarization angle in radians
#	(L/I)		  - Linear polarization fraction
#	(V/I)		  - Circular polarization fraction
#	dpadt(rad/ms) - Change in polarization angle with time in rad/ms
#	Other 		  - Placeholder for any additional parameters

#t0(ms)	W(ms)	Peak	Spec	DM		RM		PA(rad)	(L/I)	(V/I)	dpadt(rad/ms)	Other 	
0.0		0.0		0.0		0.0		0.0		0.0		0.0		0.0		0.0		0.0		0.0
-5	    0.5 	0.3 	0.0 	0.0		0.0		-0.34 	1.0 	0.0 	1.0     0.0
-3   	0.8 	0.1 	0.0 	0.0		0.0	    0.2 	0.0 	0.0 	-0.5 	0.0
#0.0		0.1		1.0		0.0		0.0		0.0		0.0		1.0		0.0		0.0		0.0