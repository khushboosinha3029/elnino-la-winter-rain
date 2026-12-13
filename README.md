# Does El Niño bring a wetter winter to Los Angeles?

A team data project for **BANA 212: Data & Programming for Analytics** (UC Irvine, MS in Business Analytics, Fall 2026, Team 6).

We followed a chain of cause and effect: **ocean buoys in the Pacific → El Niño strength → storms reaching Southern California → heavy-rain days → flood risk in Los Angeles.**

- **Live app:** [bana212-elnino-la-rain.streamlit.app](https://bana212-elnino-la-rain.streamlit.app)
- **Team code and saved models:** [github.com/wddcd/bana212-elnino-la-rain](https://github.com/wddcd/bana212-elnino-la-rain)

![Summary slide: the buoys give LA a head start](summary_slide.png)

*Summary slide from my part of the final presentation.*

## Questions we answered

1. How do ocean and air conditions in the Pacific differ between El Niño, La Niña and normal months?
2. Which buoy readings signal El Niño best, and can they warn earlier than NOAA's official index?
3. After an El Niño fall, how much more likely is a wet, stormy winter in Los Angeles?

## Data

| Source | What it is |
|---|---|
| UCI El Niño dataset | About 178,000 daily readings from Pacific Ocean buoys, 1980–1998 |
| NOAA PMEL buoy array | The same buoys, 1998–2026 |
| NOAA Oceanic Niño Index (ONI) | The official monthly El Niño / La Niña measure |
| NOAA daily rainfall, Downtown LA | 76 rain seasons, 1950–2025 |
| National Weather Service | Flood warnings for Los Angeles County |

## What we did

- **Cleaned** messy raw files: missing-value markers, dates, buoy locations, duplicates.
- **Labelled** each month as El Niño, La Niña or Neutral using the ONI.
- **Explored** the data with charts: maps, time series, distributions, correlations.
- **Built models** (logistic regression, random forest) to forecast El Niño up to 6 months ahead, tested on later years the models never saw.
- **Measured LA rain** by fall El Niño strength, with confidence intervals and statistical tests.

## Key findings

- **El Niño and La Niña are mirror images.** Sea temperature and air temperature differ strongly between the two (about 1.3–1.4 standard deviations); humidity barely changes.
- **Buoys give an early signal.** A month's buoy data is ready about a month before NOAA can publish that month's index. Three or more months ahead, our buoy model beat the "same as last month" baseline in the 1995–98 test and called the 1997 El Niño.
- **El Niño falls usually mean wet LA winters.** After an El Niño fall, LA had a wetter-than-usual winter **65% of the time vs 45%** after other falls, and about **50% more heavy-rain days** (1 inch or more), the days that cause flooding. Most fall between December and March.
- **Winter 2026–27:** this fall's strong El Niño (ONI +2.46) points to an **86% chance of a storm-heavy winter** in LA (95% range: 56–98%). Odds, not a promise.
- **But not always.** 2015–16 was a strong El Niño and still a dry winter in LA.

## Tools

Python · pandas · NumPy · matplotlib · seaborn · Plotly · scikit-learn · SciPy · Streamlit · Google Colab

## How to run

Open the notebook in Google Colab and choose **Runtime → Run all**. It downloads the raw data itself and takes about an hour.

## Team

Team 6, BANA 212, UC Irvine Paul Merage School of Business. My part: the closing presentation (limits, conclusions and recommendations) and the matching report sections.
