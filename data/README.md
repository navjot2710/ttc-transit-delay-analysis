# Data Sources and Setup

Raw datasets are not included in this repository due to file size and licensing considerations.

Download the datasets from the sources below and place them in the corresponding folders before running the notebook.

---

## Data Folder Structure

```text
data/
├── Bus/
├── Streetcar/
├── Subway/
├── How_to_read/
└── processed/
```

---

## TTC Delay Data

Source:
- City of Toronto Open Data Portal

Datasets:
- TTC Bus Delay Data
- TTC Streetcar Delay Data
- TTC Subway Delay Data

Download:
- All available years (2014–2025)
- Place files into the corresponding folders:
  - `Bus/`
  - `Streetcar/`
  - `Subway/`

Website:
https://open.toronto.ca/

---

## Weather Data

Source:
- Meteostat API

Weather data is fetched automatically through the `meteostat` Python package during notebook execution.

No manual download required.

Website:
https://meteostat.net/

---

## Sports Event Data

Sources:
- ESPN API
- NHL API
- MLB API

Sports schedules are collected through public API endpoints during notebook execution.

No API key required.

---

## Concert and Event Data

Source:
- Setlist.fm API

A free API key is required.

Documentation:
https://api.setlist.fm/docs/1.0/index.html

Set the API key as an environment variable before running the notebook:

```bash
export SETLIST_API_KEY=your_api_key_here
```

Windows PowerShell:

```powershell
$env:SETLIST_API_KEY="your_api_key_here"
```

---

## Processed Files

Intermediate datasets generated during analysis are stored in:

```text
data/processed/
```

These files are excluded from GitHub using `.gitignore`.