# Observation Parameters (obsparams.txt)

The [obsparams.txt](https://github.com/JoelBalzan/FRB_SIM/blob/main/scripts/obsparams.txt) file contains the observation parameters used in the FRB simulation. These parameters define the simulation's frequency and time ranges, resolution, and scattering properties.

## File Structure

- The first row is a header that describes the columns.
- Each subsequent row represents a specific observation parameter.

## Parameters

The parameters in the `obsparams.txt` file are as follows:

1. **f0**: Starting frequency in MHz.
2. **f1**: Ending frequency in MHz.
3. **f_res**: Frequency resolution in MHz.
4. **t0**: Starting time in milliseconds.
5. **t1**: Ending time in milliseconds.
6. **t_res**: Time resolution in milliseconds.
7. **scattering_index**: Scattering index.
8. **reference_freq**: Reference frequency for scattering in MHz.

## Example

Here is an example of the `obsparams.txt` file:

```plaintext
# Observation Parameters
# ----------------------
# f0: Starting frequency in MHz
# f1: Ending frequency in MHz
# f_res: Frequency resolution in MHz
# t0: Starting time in milliseconds
# t1: Ending time in milliseconds
# t_res: Time resolution in milliseconds
# scattering_index: Scattering index
# reference_freq: reference frequency for scattering in MHz

f0=1100
f1=1450
f_res=2
t0=-10
t1=10
t_res=0.1

scattering_index=-4
reference_freq=1000