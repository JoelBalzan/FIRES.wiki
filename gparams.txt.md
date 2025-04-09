# `gparams.txt` Wiki Page

The `gparams.txt` file defines the parameters for Gaussian components used in the simulation of Fast Radio Bursts (FRBs). Each row in the file represents a Gaussian component with specific properties such as time offset, width, peak amplitude, dispersion measure (DM), rotation measure (RM), and polarization fractions. This file is essential for configuring the characteristics of the simulated FRBs.

---

## File Structure

### Overview
- The file contains rows of parameters, where each row corresponds to a Gaussian component.
- The **last row** represents modulation factors for the Gaussian parameters (used in `mgauss` mode).
- The **first row** is a dummy entry and should not be removed.
- Comments (lines starting with `#`) provide explanations or disable specific Gaussian components.

---

### Columns Description

| **Column**         | **Description**                                                                 |
|---------------------|---------------------------------------------------------------------------------|
| `t0(ms)`           | Time offset of the Gaussian pulse in milliseconds.                              |
| `W(ms)`            | Width of the Gaussian pulse in milliseconds.                                   |
| `Peak`             | Peak amplitude of the Gaussian pulse.                                          |
| `Spec`             | Spectral index of the Gaussian pulse.                                          |
| `DM`               | Dispersion measure in pc/cm³.                                                  |
| `RM`               | Rotation measure in rad/m².                                                    |
| `PA(rad)`          | Polarization angle in radians.                                                 |
| `(L/I)`            | Linear polarization fraction (ratio of linear polarization to total intensity). |
| `(V/I)`            | Circular polarization fraction (ratio of circular polarization to total intensity). |
| `dpadt(rad/ms)`    | Change in polarization angle with time in rad/ms.                              |
| `Other`            | Placeholder for any additional parameters.                                     |

---
