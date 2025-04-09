# `obsparams.txt` Wiki Page

The `obsparams.txt` file defines the observation parameters for the simulation of Fast Radio Bursts (FRBs). These parameters specify the frequency and time ranges, resolution, and scattering properties used in the simulation. This file is essential for configuring the observational setup of the simulated FRBs.

---

## File Structure

### Overview
- The file contains key-value pairs, where each parameter is defined on a separate line.
- Comments (lines starting with `#`) provide explanations for each parameter.

---

### Parameters Description

| **Parameter**         | **Description**                                                                 |
|------------------------|---------------------------------------------------------------------------------|
| `f0`                  | Starting frequency of the observation in MHz.                                   |
| `f1`                  | Ending frequency of the observation in MHz.                                     |
| `f_res`               | Frequency resolution in MHz (channel width).                                    |
| `t0`                  | Starting time of the observation in milliseconds.                              |
| `t1`                  | Ending time of the observation in milliseconds.                                |
| `t_res`               | Time resolution in milliseconds.                                               |
| `scattering_index`    | Scattering index (e.g., -4 for typical FRB scattering).                        |
| `reference_freq`      | Reference frequency in MHz for scattering calculations.                        |

---

## Example File

Below is an example of a typical `obsparams.txt` file:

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
# reference_freq: Reference frequency in MHz

f0=1100
f1=1450
f_res=2
t0=-2
t1=0.8
t_res=0.001

scattering_index=-4
reference_freq=1000
```