# Estimating Solar Magnetic Field Strengths via Coronal Seismology
Code repository for a PHY1064 Final Year Project at Dublin City University, School of Physical Sciences.
This project applies coronal seismology to estimate the magnetic field strength of coronal loops oscillating in response to a solar flare on 15 October 2024, using simultaneous observations from Solar Dynamics Observatory and Solar Orbiter spacecraft.

## Notebooks
- aia_complete_pipeline.ipynb — SDO/AIA data processing pipeline. Covers data download and calibration (via aiapy), region-of-interest cropping, MGN enhancement, slit definition, time-distance diagram construction, Gaussian centroid tracking, damped cosine fitting, loop length measurement, DEM analysis (via demregpy), and magnetic field calculation.
- eui_complete_pipeline.ipynb — Solar Orbiter/EUI data processing pipeline. Covers Level 2 data handling, exposure normalisation, MGN enhancement, slit definition, time-distance analysis, Gaussian centroid tracking, damped cosine fitting, and loop length measurement. Plasma densities are taken from the AIA DEM results.
- emd_complete_pipeline.ipynb — Empirical Mode Decomposition analysis pipeline. Applies EMD (via WaLSAtools) to the displacement time series from both instruments, performs IMF selection and significance testing, constructs cleaned oscillation signals, and refits with the damped cosine model.

## Dependencies
- Python 3.10+
- [SunPy](https://sunpy.org/) and [sunpy-soar](https://github.com/sunpy/sunpy-soar)
- [aiapy](https://aiapy.readthedocs.io/)
- [Astropy](https://www.astropy.org/)
- [sunkit-image](https://docs.sunpy.org/projects/sunkit-image/)
- [demregpy](https://github.com/ianan/demregpy)
- [WaLSAtools](https://github.com/WaLSA-team/WaLSAtools)
- NumPy, SciPy, Matplotlib

## Data
AIA data were obtained from [JSOC](http://jsoc.stanford.edu/) via the SunPy Fido interface. EUI data were obtained from the [Solar Orbiter Archive (SOAR)](https://soar.esac.esa.int/soar/). GOES X-ray flux data were retrieved from NOAA.

## Author
Noah Campbell, Dublin City University
Supervisor: Dr David Long, Dublin City University

## Licence
This repository is provided for academic assessment purposes. No licence is applied.
