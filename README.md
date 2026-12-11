# Global-Ransomware-Landscape-Explorer
*Explorador del Panorama Global del Ransomware*

An interactive Streamlit dashboard that lets you explore recent ransomware
attacks worldwide. Filter by country, sector, and attacker group to see
where and how often organizations are being hit.

## Features
- Filter by **country**, **sector**, and **ransomware group** (sidebar)
- Bar chart of attacks by country
- Bar chart of attacks by sector
- Searchable table of victims with the attacker group, country, sector,
  and description
- Bilingual labels (English/Spanish)
- Cached data (refreshes every hour) so the app doesn't call the API on every interaction

## Screenshots
![Attacks by country](dashboard-country.png)
![Attacks by sector](dashboard-sector.png)

## Data Source
Data comes from the [ransomware.live](https://www.ransomware.live/) API:
- `https://api.ransomware.live/v2/recentvictims`
- `https://api.ransomware.live/v2/recentcyberattacks` (fallback if the first fails)

The app detects column names automatically, since the two endpoints use
different field names.

## Installation
```bash
git clone https://github.com/Ofemat/Global-Ransomware-Landscape-Explorer.git
cd Global-Ransomware-Landscape-Explorer
python -m pip install -r requirements.txt
```

`requirements.txt`:
```
streamlit>=1.50
pandas
plotly
requests
```

## Run
```bash
python -m streamlit run app.py
```
Then open http://localhost:8501.

## How It Works
1. `load_data()` requests the API (with a 1-hour cache) and falls back to the second URL if the first fails.
2. `pick()` maps the API's column names to standard names (Group, Country, Sector, etc.).
3. Sidebar filters narrow the DataFrame.
4. Plotly charts and a table are built from the filtered data.

## Limitations / Future Work
- Only shows *recent* attacks, not a full historical record
- Add a date-range filter
- Some records are missing country or sector information

## Disclaimer
Data is provided by a third party and may be incomplete or contain
errors. This project is for educational purposes.
