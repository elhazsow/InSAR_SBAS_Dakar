# InSAR SBAS Analysis of Dakar

> **Historical project:** This notebook workflow is from 2021.

This repository contains a Jupyter Notebook workflow for exploring land
deformation in the Dakar, Senegal, area between 2019 and 2022. It combines
Sentinel-1 interferometric results processed with MintPy and HyP3 products
with local shapefile data for geospatial visualization and analysis.

> **Data availability:** the notebooks reference large external datasets,
> such as HyP3 interferograms and local shapefiles, that are not included in
> this repository. Update the paths in the notebooks before running the
> workflow.

## Contents

| Notebook | Purpose |
| --- | --- |
| [`Application_mintpy.ipynb`](Application_mintpy.ipynb) | Prepares HyP3 interferometric products and runs the MintPy-based SBAS processing and visualization workflow. |
| [`Insar_DAKAR.ipynb`](Insar_DAKAR.ipynb) | Loads the processed deformation products, reprojects Dakar shapefile data to EPSG:32628, and creates velocity and displacement maps. |

## Analysis workflow

1. Download or prepare Sentinel-1 HyP3 interferograms for the Dakar study area.
2. Place the HyP3 unwrapped-phase, coherence, incidence-angle, and metadata
   files in a local project directory.
3. Configure the MintPy project and working paths in
   `Application_mintpy.ipynb`.
4. Run MintPy time-series and SBAS processing.
5. Load the resulting point and shapefile data in `Insar_DAKAR.ipynb`.
6. Reproject and plot deformation velocity, standard deviation, uplift,
   subsidence, and unstable zones over Dakar.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- MintPy
- NumPy
- Matplotlib
- GeoPandas
- Contextily
- Matplotlib-scalebar
- GDAL-compatible geospatial drivers

Installing MintPy separately is strongly recommended because it provides the
SBAS processing environment and command-line tools used by the workflow.

The geospatial and plotting packages can be installed in a Conda environment:

```bash
conda create -n insar-dakar python=3.10 jupyter geopandas contextily matplotlib-scalebar
conda activate insar-dakar
conda install -c conda-forge mintpy
```

Package versions may vary, so use the installation method documented by the
MintPy project if this Conda setup does not resolve all dependencies.

## Getting started

Clone the repository and start Jupyter from the repository root:

```bash
git clone https://github.com/elhazsow/InSAR_SBAS_Dakar.git
cd InSAR_SBAS_Dakar
jupyter lab
```

Open the notebooks and update the absolute or relative paths before executing
cells.

## Expected local data layout

The notebooks currently contain machine-specific paths and refer to folders
such as these:

```text
<project-root>/
├── gaz/
│   └── dakar_esri.shp
├── dakar_ngao53/
│   └── dakar.shp
└── <mintpy-project>/
    ├── hyp3/
    └── mintpy/
```

The exact source and naming of these datasets is not stored in the repository,
so they must be supplied by the user. The notebooks use the following derived
fields and geospatial conventions:

- Ground deformation velocity, `VEL`
- Velocity uncertainty, `V_STDEV`
- Elevation and height-standard-deviation fields
- Sentinel-1 displacement columns with `DYYYYMMDD` names
- WGS 84 / UTM Zone 28N (`EPSG:32628`) for Dakar maps

## Notebook configuration

Before running `Application_mintpy.ipynb`, replace this style of local path:

```python
proj_dir = os.path.join('/media/sf_virtual_ubuntu_doc', proj_name)
```

with a path on your system, for example:

```python
proj_dir = os.path.abspath('data/cap_vert')
```

Before running `Insar_DAKAR.ipynb`, replace relative shapefile references
with valid local paths:

```python
shape_dk = gpd.read_file('data/gaz/dakar_esri.shp')
benchmark_points = gpd.read_file('data/dakar_ngao53/dakar.shp')
```

Some notebook cells are exploratory and contain outputs saved from previous
executions. Run the processing cells only after supplying the required data and
correcting the hard-coded paths.

## Outputs

Typical outputs include:

- Line-of-sight velocity maps
- Time-series displacement plots
- Velocity standard-deviation maps
- Uplift and subsidence maps
- Maps of potentially unstable areas
- PNG figures exported from the visualization notebook

Displacement values should be interpreted according to the reference point,
look geometry, processing parameters, and units used in the MintPy outputs.
The results demonstrate an InSAR analysis workflow and are not automatically
usable as a deformation-risk or engineering assessment.

