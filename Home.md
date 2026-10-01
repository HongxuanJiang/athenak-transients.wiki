# athenak-transients

<p align="center">
  <a href="https://youtu.be/Roow6KcmfUI">
    <img src="https://raw.githubusercontent.com/HongxuanJiang/athenak-transients/main/docs/media/tde_fid_7pmb.gif" width="480" alt="Gas density in the orbital plane of the fiducial tidal disruption run">
  </a>
  <br>
  <em>Fiducial (FID) tidal disruption run: gas density in the orbital plane over 7&nbsp;P<sub>mb</sub>.
  <a href="https://youtu.be/Roow6KcmfUI">YouTube</a> &middot;
  <a href="https://github.com/HongxuanJiang/athenak-transients/releases/download/v1.0.0/tde_fid_7pmb_full.mp4">original-resolution MP4</a></em>
</p>

An extended version of AthenaK for GPU simulations of self-gravitating,
radiation-pressure-dominated astrophysical flows, with tools that turn the output into
synthetic observables.  Tidal disruption events are the first fully validated application
(Jiang et al., *An End-to-End Numerical Framework for Tidal Disruption Events with AthenaK*,
ApJS, [arXiv:2609.37859](https://arxiv.org/abs/2609.37859)); the components are not specific to TDEs.  The code is in the
[repository](https://github.com/HongxuanJiang/athenak-transients); these pages mirror its
documentation.

## Highlights

* **End-to-end simulations on GPUs**: tabulated H/He EOS with radiation pressure,
  multigrid self-gravity, dual energy, localized adaptive time stepping (LAT), conservative
  remapping and frame conversion, sink particles, and the TDE problem generator.
* **`athenak_rt`: synthetic observables** from AthenaK snapshots (uniform or AMR):
  multifrequency H/He continuum transfer and grey reference modes, for any hydrodynamic
  snapshot written with the tabulated LTE EOS.  Its radiative transfer follows the
  photospheric method of
  [Yang et al. (2026, ApJ, 998, 118)](https://ui.adsabs.harvard.edu/abs/2026ApJ...998..118Y);
  publications that use it should cite Yang et al. (2026) and Jiang et al. (2026).
  See [athenak_rt](athenak_rt).

For general use of AthenaK, see the
[official AthenaK documentation](https://ias-astrophysics.github.io/athenak-docs) and the
[upstream repository](https://github.com/IAS-Astrophysics/athenak).

## Getting started

1. Build with `-D PROBLEM=tde_external` (see [TDE User Guide](TDE-User-Guide)).
2. Build the equation of state table with `./get_eos_table.sh` in the top-level directory.
3. Run the five-step example chain ([TDE Example Inputs](TDE-Example-Inputs)).

## Pages

**Synthetic observables: `athenak_rt`**
* [athenak_rt: overview](athenak_rt)
* [athenak_rt: user guide](athenak_rt-User-Guide) (modes, options, tables, outputs, examples)

**TDE workflow**
* [TDE User Guide](TDE-User-Guide)
* [TDE Example Inputs](TDE-Example-Inputs)
* [TDE Parameters](TDE-Parameters)
* [TDE AMR Guide](TDE-AMR)
* [TDE Outputs and Analysis](TDE-Outputs-and-Analysis)

**Components**
* [Tabulated EOS](Tabulated-EOS) ([implementation notes](Tabulated-EOS-Implementation-Notes)), [EOS Tables](EOS-Tables), [Chabrier EOS Data](Chabrier-EOS-Data)
* [Multigrid Self-Gravity](Multigrid-Self-Gravity) ([implementation notes](Multigrid-Self-Gravity-Implementation-Notes))
* [Dual Energy](Dual-Energy) ([implementation notes](Dual-Energy-Implementation-Notes))
* [Local Adaptive Time Stepping](Local-Adaptive-Time-Stepping) ([implementation notes](Local-Adaptive-Time-Stepping-Implementation-Notes))
* [Remapping](Remapping) ([implementation notes](Remapping-Implementation-Notes)), [Remap Usage](Remap-Usage)

## Contact

Hong-Xuan Jiang (masterjoe2000@outlook.com)
