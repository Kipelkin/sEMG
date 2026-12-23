# Memristive Spiking Neural Networks for Continual Myoelectric Decoding

This repository accompanies a study submitted to the *Journal of Neural Engineering* (JNE-112033) on the relationship between memristive synaptic dynamics and continual adaptation in spiking neural networks for surface electromyography (sEMG) decoding.

The repository provides literature-derived device characteristics, empirical synaptic representations, supplementary data, archived computational results, and Python scripts for data visualization.

## Repository structure

| Directory | Contents |
|---|---|
| `device_data/` | Programming and relaxation characteristics of six memristive devices |
| `revision_data/` | Supplementary data on spike activity, programming requirements, relaxation dynamics, and computational timing |
| `archived_direct_runs/` | Archived classification and software execution records for NinaPro DB6 and GrabMyo |
| `plotting/` | Python scripts for graphical representation of the available data |
| `DATA_MANIFEST.csv` | Data sources, file descriptions, and SHA-256 checksums |

## Data visualization

The plotting scripts use Python 3, NumPy, pandas, and Matplotlib. They generate figures directly from the supplied data files.

Install the required dependencies:

```bash
pip install -r plotting/requirements.txt
```

Run the corresponding scripts to generate figures in the `figures_output/` directory.

## Data provenance

Device characteristics are derived from the original experimental publications and associated source data. Measured quantities, numerical estimates, and archived computational runs are identified separately in the data files and documentation.

## Citation

When using the repository materials, please cite the associated manuscript and the relevant original publications describing the memristive devices.

The manuscript citation and DOI will be provided upon publication.
