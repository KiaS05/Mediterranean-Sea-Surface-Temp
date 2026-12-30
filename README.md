# Mediterranean Sea Surface Temperature (SST) & Marine Heatwave Tracker

A Python data analysis project exploring long-term sea surface temperature trends and extreme marine heatwave events in the Mediterranean Sea from 1982 to 2026, built with **NumPy**, **Pandas**, and **Matplotlib**.

## Research Question
> *How have Mediterranean sea surface temperatures shifted relative to the 1991–2020 historical baseline, and which years experienced the most intense marine heatwaves?*

## Key Findings
* **Warming Trend:** Annual sea surface temperature anomalies show a linear warming trend of **+0.41 °C per decade** relative to the 1991–2020 baseline.
* **Total Marine Heatwaves (1982–2026):** Applying the 5+ consecutive day threshold above the 90th percentile (following the Hobday et al., 2016 framework) detected **48 sustained marine heatwave events**.
* **Data Quality:** The raw dataset contained 16,436 daily records with 164 missing sensor values (~1%), which were handled via time-based linear interpolation.

### Top 5 Most Intense Marine Heatwave Events
| Start Date | End Date | Duration (Days) | Max Intensity (°C) | Mean Intensity (°C) |
| :--- | :--- | :---: | :---: | :---: |
| 2023-07-08 | 2023-08-20 | 44 | +4.50 | +3.20 |
| 2003-07-15 | 2003-08-25 | 42 | +3.91 | +2.50 |
| 2023-09-22 | 2023-09-26 | 5 | +2.01 | +1.26 |
| 2025-11-09 | 2025-11-14 | 6 | +1.97 | +1.14 |
| 2023-12-11 | 2023-12-16 | 6 | +1.95 | +0.96 |

## Visualizations

### 1. Annual SST Anomalies (1982–2026)
Diverging bar chart comparing annual mean anomalies against the 1991–2020 baseline, overlaid with a linear trend line calculated via `np.polyfit`.

![Mediterranean Annual SST Anomalies](Images/annual_anomalies.png)

### 2. 2023 Marine Heatwave Zoom-In (Official 5+ Day Events)
Daily 2023 SST compared against the 1991–2020 seasonal mean and 90th-percentile threshold, shading only sustained 5+ day marine heatwave events.

![2023 Mediterranean Marine Heatwave](Images/mhw_2023.png)

## Tech Stack & Core Skills Demonstrated
* **NumPy:** Vectorized math, linear trend fitting (`np.polyfit`), conditional flagging (`np.where`), and synthetic seasonal/noise modeling.
* **Pandas:** Datetime indexing, time-based interpolation (`interpolate(method="time")`), 30-year baseline climatology aggregation (`groupby` & `quantile`), annual resampling (`resample("YE")`), and consecutive-run event detection (`.ne()`, `.shift()`, `.cumsum()`).
* **Matplotlib:** Custom diverging bar charts, `fill_between` event shading, spine removal, and clean, publication-style annotations.

## Project Structure
```text
Mediterranean-Sea-Surface-Temp/
├── Images/
│   ├── annual_anomalies.png
│   └── mhw_2023.png
├── mediterranean_sst.csv
├── sst_analysis.ipynb
└── README.md
```

## How to Run Locally
1. Clone the repository and navigate into the folder:
   ```bash
   git clone https://github.com/KiaS05/Mediterranean-Sea-Surface-Temp.git
   cd Mediterranean-Sea-Surface-Temp
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Mac/Linux:
   source .venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib ipykernel
   ```
4. Open `sst_analysis.ipynb` in VS Code (or Jupyter), select the `.venv` kernel, and run all cells.

## Future Improvements
* **Real Satellite Data:** Swap the synthetic CSV for observed daily Mediterranean SST data from **Copernicus Marine Service** or **NOAA OISST**.
* **Full Hobday Implementation:** Add an 11-day moving window to smooth the 90th-percentile climatology and bridge separate heatwave events that have gaps of 2 days or fewer.
* **Sub-Basin Comparison:** Compare warming rates across the Western vs. Eastern Mediterranean basins.
