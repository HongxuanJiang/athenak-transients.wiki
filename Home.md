# athenak-tde

An AthenaK-based end-to-end framework for tidal disruption events (TDEs), released with
Jiang et al., *An End-to-End Numerical Framework for Tidal Disruption Events with AthenaK*
(ApJS).  The code is in the [repository](https://github.com/HongxuanJiang/athenak-tde); these wiki
pages mirror its documentation.

This project supports the TDE workflow of the paper: the `tde_external` problem generator
and the components it uses.  For general use of AthenaK, see the
[official AthenaK documentation](https://ias-astrophysics.github.io/athenak-docs) and the
[upstream repository](https://github.com/IAS-Astrophysics/athenak).

## Getting started

1. Build with `-D PROBLEM=tde_external` (see [TDE User Guide](TDE-User-Guide)).
2. Build the equation of state table with `./get_eos_table.sh` in the top-level directory.
3. Run the five-step example chain ([TDE Example Inputs](TDE-Example-Inputs)).

## Pages

**TDE workflow**
* [TDE User Guide](TDE-User-Guide)
* [TDE Example Inputs](TDE-Example-Inputs)
* [TDE Parameters](TDE-Parameters)
* [TDE Outputs and Analysis](TDE-Outputs-and-Analysis)
* [TDE Radiative Transfer (`tde_rt`)](TDE-Radiative-Transfer)

**Components**
* [Tabulated EOS](Tabulated-EOS), [EOS Tables](EOS-Tables), [Chabrier EOS Data](Chabrier-EOS-Data)
* [Multigrid Self-Gravity](Multigrid-Self-Gravity)
* [Dual Energy](Dual-Energy)
* [Local Adaptive Time Stepping](Local-Adaptive-Time-Stepping)
* [Remapping](Remapping), [Remap Usage](Remap-Usage)

## Contact

Hong-Xuan Jiang (masterjoe2000@outlook.com)
