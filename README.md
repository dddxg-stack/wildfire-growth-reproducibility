# Wildfire growth forecast reproducibility code

Companion to “How monotonicity corrections change joint forecasts of hourly wildfire area growth”.

This release contains the analysis scripts. Third-party datasets, derived input tables, frozen predictions, and model checkpoints are not redistributed. The scripts require additional prepared inputs and do not provide a standalone replay of every result.

## Upstream data access

- WRF-SFIRE simulation data and original CFM implementation: https://github.com/isaaclee2/Wildfire_Size_Flow_Matching
- CONUS hourly source data: https://doi.org/10.5281/zenodo.18309021
- GOFER-Combined v0.2: https://doi.org/10.5281/zenodo.14642378
- GOFER methodology: https://doi.org/10.5194/essd-16-1395-2024
- Environmental inputs: https://rapidrefresh.noaa.gov/hrrr/ and https://landfire.gov/fuel/fbfm13

Obtain upstream datasets from their original providers under the providers' terms. The module scripts specify the expected paths and filenames for prepared inputs. The repository does not provide those study-specific input files.
