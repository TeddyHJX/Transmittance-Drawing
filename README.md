# Transmittance Drawing

Python utilities for processing transmittance CSV files and generating time-scan plots.

## Contents

- `export_transparency_data.py`: reads CSV files in `Transparency-Data` and exports a combined Excel workbook.
- `plot_transparency_time_scan.py`: extracts the transmittance value at 400 nm from each time-point file and generates separate matplotlib plots for each sample.
- `Transparency-Time-Scan/`: generated PNG/PDF figures and extracted plotting data.
- `Transparency-Data_Result.xlsx`: combined Excel export from the source CSV files.

## Usage

Install dependencies:

```powershell
pip install -r requirements.txt
```

Export CSV data to Excel:

```powershell
python export_transparency_data.py
```

Generate transmittance time-scan figures:

```powershell
python plot_transparency_time_scan.py
```

The plotting script interprets file names such as `19.37.csv` as `19 min 37 s`, uses the earliest time point as the elapsed-time origin, and extracts the memory/transmittance value at 400 nm.
