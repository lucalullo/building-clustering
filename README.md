# Building Clustering

Seven educational implementations of clustering mechanisms, from centroid and medoid partitioning to hierarchy, density, modes and probabilistic membership. Small two-dimensional point sets make assignments and intermediate calculations easy to inspect.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) [![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/lucalullo/building-clustering)

[Kaggle notebook](https://www.kaggle.com/code/lucalullo/building-clustering) · [Technical report](project-report.pdf)

[![Project roadmap and architecture](project-infographic.png)](project-infographic.png)

## Overview

Each notebook is an independent algorithmic study rather than a new revision of a single estimator. The first examples use two clearly separated groups. Density-based examples include an isolated point to expose noise handling. The purpose is to compare objectives, assumptions and behavior, not to rank algorithms by performance.

## Current capabilities

- Assign points around means or representative observations.
- Build single-linkage merge hierarchies.
- Discover density-connected groups and identify an isolated noise point.
- Shift local neighborhoods toward density modes.
- Compute soft memberships using fixed-spread Gaussian components.
- Construct a simplified mutual-reachability graph, spanning tree and largest-gap cluster cut.

## Architecture

The workflow or conceptual map is summarized below.

```text
2D observations + method-specific settings
    ├─ Partition: K-means / K-medoids → assignments
    ├─ Hierarchy: agglomerative → merge structure
    ├─ Density: DBSCAN / HDBSCAN-inspired → groups + noise
    ├─ Modes: mean shift → converged positions
    └─ Soft membership: simplified Gaussian mixture → responsibilities
```

## Version guide

Each numbered notebook is an independent technique with its own report and visual explanation.

| Version | Focus | Notebook | Report | Infographic |
| --- | --- | --- | --- | --- |
| V01 | **K-means** - Partition six two-dimensional points around two continuously valued centroids. | [Notebook](v01-k-means/building-clustering.ipynb) | [PDF](v01-k-means/version-report.pdf) | [PNG](v01-k-means/version-infographic.png) |
| V02 | **K-medoids** - Partition points around representative observations rather than arithmetic means. | [Notebook](v02-k-medoids/building-clustering.ipynb) | [PDF](v02-k-medoids/version-report.pdf) | [PNG](v02-k-medoids/version-infographic.png) |
| V03 | **Agglomerative clustering** - Build a hierarchy bottom-up using the closest pair of clusters. | [Notebook](v03-agglomerative-clustering/building-clustering.ipynb) | [PDF](v03-agglomerative-clustering/version-report.pdf) | [PNG](v03-agglomerative-clustering/version-infographic.png) |
| V04 | **DBSCAN** - Discover dense neighborhoods and leave isolated observations as noise. | [Notebook](v04-dbscan/building-clustering.ipynb) | [PDF](v04-dbscan/version-report.pdf) | [PNG](v04-dbscan/version-infographic.png) |
| V05 | **Mean shift** - Move points toward local density modes without fixing the cluster count. | [Notebook](v05-mean-shift/building-clustering.ipynb) | [PDF](v05-mean-shift/version-report.pdf) | [PNG](v05-mean-shift/version-infographic.png) |
| V06 | **Gaussian mixture model** - Introduce soft cluster membership with a simplified mixture of Gaussian components. | [Notebook](v06-gaussian-mixture-model/building-clustering.ipynb) | [PDF](v06-gaussian-mixture-model/version-report.pdf) | [PNG](v06-gaussian-mixture-model/version-infographic.png) |
| V07 | **HDBSCAN-inspired hierarchy** - Explore density-sensitive distances and a spanning-tree cluster representation. | [Notebook](v07-hdbscan/building-clustering.ipynb) | [PDF](v07-hdbscan/version-report.pdf) | [PNG](v07-hdbscan/version-infographic.png) |

## Observed results

The saved K-means centroids are approximately (1.33, 1.33) and (8.33, 8.33). DBSCAN identifies two clusters and one noise point at (20, 20). The HDBSCAN-inspired notebook reproduces those groups using a simplified spanning-tree cut. Agreement on a toy dataset does not establish general algorithmic equivalence.

## Getting started

### Requirements

Python 3 and Jupyter. The implementations use the Python standard library and small embedded point sets.

Install the main dependencies in a suitable Python environment if running locally. The requirements are indicative, not a version lock.

```bash
pip install jupyter
```

### Data and execution

All datasets are specified directly in the notebooks. No external files or specialized clustering estimator is required.

For the hosted environment, open the Kaggle notebook linked above and attach any required inputs. For local study, clone or download the repository and start Jupyter in the project directory:

```bash
jupyter notebook
```

For example, open:

```text
v07-hdbscan/building-clustering.ipynb
```

Read the cells in order. If local paths, dependencies or runtime settings need adjustment for execution, work on a separate copy of the notebook; keep the original export intact.

## Repository structure

The structure below follows the standardized project files. Each version folder keeps the original notebook filename unchanged.

```text
building-clustering/
├── README.md
├── project-report.pdf
├── project-infographic.png
├── v01-k-means/
│   ├── building-clustering.ipynb
│   ├── version-report.pdf
│   └── version-infographic.png
├── ...
└── v07-hdbscan/
    ├── building-clustering.ipynb
    ├── version-report.pdf
    └── version-infographic.png
```

## Documentation

- [Project report](project-report.pdf) - technical explanation, evidence and interpretation.
- [Project infographic](project-infographic.png) - visual overview of the series.
- Version-specific reports and infographics are linked individually in the version guide.
- Reports and figures interpret the original saved outputs. Cell references use one-based notebook positions, including Markdown cells. The local export is the exact archived version; the Kaggle series link may show a newer revision.

## Limitations

- An intermediate step in V04 starts from `core_points[0]`. With `min_samples = 3` and `eps = 0.5`, the example has no core points and this step raises `IndexError`. The saved run uses `eps = 1.5`.
- Small, intentionally separated groups and fixed settings do not measure robustness or scalability.
- The Gaussian mixture retains fixed spread and weights rather than learning full covariance structures.
- V07 uses a largest-gap cut, not the full condensed-tree and stability-based HDBSCAN algorithm.

## Project status

The seven documented methods complete the current educational collection. The supplied Kaggle notebook exports are preserved byte-for-byte; code, metadata and outputs have not been edited or rerun.

## License

This project is licensed under the [MIT License](LICENSE). Third-party datasets, models and dependencies remain subject to their own terms.

## Author

Created by [Luca Lullo](https://github.com/lucalullo).

[Portfolio](https://www.lucalullo.dev/) · [Kaggle](https://www.kaggle.com/lucalullo) · [GitHub](https://github.com/lucalullo)
