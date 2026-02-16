# TR-ARPES Interactive Analysis Tool

A Jupyter notebook with an interactive GUI for analyzing time-resolved angle-resolved photoemission spectroscopy (TR-ARPES) data from the Kaindl endstation at Lawrence Berkeley National Lab.

## What This Does

TR-ARPES measures how a material's electronic band structure changes after ultrafast laser excitation. This tool provides a simple interface to:

- **Browse scans** — auto-discovers all `.pxt` files in your data folder
- **Compare two spectra** — pick a reference (pump off) and a pumped scan, see them side-by-side
- **View the differential** — red/blue colormap showing where spectral weight moved after pumping
- **Extract EDCs** — toggle energy distribution curve overlays at any emission angle
- **Adjust on the fly** — smoothing and contrast sliders for noisy data

<img width="1630" height="699" alt="image" src="https://github.com/user-attachments/assets/e47310c6-1d46-4924-a64c-1a649fc88445" />


## Quick Start

### Prerequisites

- Python 3.8 environment with [PyARPES](https://arpes.readthedocs.io/) installed
- `ipywidgets` and `matplotlib` (included with standard Jupyter installs)

If you don't have PyARPES set up, see the [installation guide](https://arpes.readthedocs.io/installation.html) or follow the instructions on the documentation website.

### Usage

1. **Download** `trarpes-gui.ipynb` into your data session folder (e.g., `D:\Data\HHG ARPES Data\20260203\`)

2. **Edit the data path** in Cell 1:
   ```python
   DATA_DIR = r"D:\Data\HHG ARPES Data\20260203\data"
   ```

3. **Run all cells** — the notebook will:
   - Scan for all `scan_NNN.pxt` files (static 2D ARPES snapshots)
   - Read metadata from `.txt` files to label each scan
   - Display the GUI

4. **Select scans to compare:**
   - **Scan A (ref):** Your pump-off or equilibrium reference
   - **Scan B (pump):** The scan taken at a different delay stage position
   - The differential map (B − A) shows what changed

## How It Works

Each `.pxt` file from the Scienta analyzer is a 2D snapshot of the band structure (kinetic energy × emission angle). The delay stage position is changed between scans — each scan captures the electronic state at one specific pump-probe delay.

```python
# This is the core of TR-ARPES analysis:
reference = load_scan(30)   # pump off
pumped = load_scan(31)      # delay = 242.7 mm

differential = pumped - reference
# Red = electrons gained energy (excited above gap)
# Blue = electrons lost (depopulated by pump)
```

### Reading the Differential Map

| Color | Meaning |
|-------|---------|
| **Red** | Intensity increased — electrons excited to higher energy states |
| **White** | No change |
| **Blue** | Intensity decreased — states depopulated by the pump pulse |

In 1T-TaS₂, you should see blue below the CDW gap and red above it, indicating the charge-density-wave gap is collapsing after pump excitation.

## Data File Types

The Kaindl endstation produces several files per scan:

| Pattern | What it is |
|---------|-----------|
| `scan_030.pxt` | 2D ARPES spectrum (eV × angle) — **use these for TR-ARPES** |
| `scan_001_001.pxt` | 3D angle map (Fermi surface) — these are NOT delay scans |
| `scan_030.txt` | Metadata (region name, scan parameters, 1D energy distribution curve) |
| `scan_030_AI.txt` | Analog instrument readings (photocurrent, temperature vs time) |
| `_Motor_Pos.txt` | Sample manipulator positions during angle map scans |

**Important:** The `_001.pxt` files with an underscore suffix are Theta/Fermi-surface maps where the sample was rotated, NOT pump-probe delay scans. Only the plain `scan_NNN.pxt` files are used for TR-ARPES analysis.

## GUI Controls

| Control | What it does |
|---------|-------------|
| **Scan A (ref)** | Select the reference spectrum (pump off or early time) |
| **Scan B (pump)** | Select the pumped spectrum (different delay stage position) |
| **Smoothing** | Gaussian blur (σ) to reduce noise. 1.0–2.0 is usually good |
| **Diff contrast %** | Percentile for the differential color scale. Lower = more contrast |
| **Show EDC comparison** | Overlay energy distribution curves from both scans |
| **EDC at phi** | Emission angle (radians) for the EDC cut |

## Sample & Experimental Details

This tool was developed for data from:

- **Sample:** 1T-TaS₂ (#126), bulk crystal, in-situ cleave
- **Lab:** Harmony Lab, LBL B2-328 (Lanzara group)
- **Analyzer:** Scienta R4000 hemispherical
- **Probe:** 21.7 eV (9th harmonic of 515 nm via HHG in Kr)
- **Pump:** 1035 nm, s-polarized, ~190 µJ/cm²
- **Temperature:** 80 K (LN₂ cooling)
- **Software:** PyARPES v3.0.1

## Dependencies

```
python==3.8
arpes==3.0.1
numpy
matplotlib
ipywidgets
scipy
```

## License

This tool is provided for use within the Lanzara group at UC Berkeley / LBNL. For questions, contact haoyuejiang@berkeley.edu.
