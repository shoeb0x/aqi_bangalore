# The Impact of COVID-19 Lockdowns on the Air Quality of Bangalore

Did the 2020 travel restrictions actually make Bangalore's air cleaner, and what would the air have looked like without them?

The blog post for this project is [here](https://shoobydo.substack.com/p/the-covid-lockdowns-were-a-breath), and the rest of my projects are on my [portfolio](https://statxsphere.github.io/#projects). All the work is in [`Lockdown_AQI.ipynb`](Lockdown_AQI.ipynb).

## What I found

- I used 10th March 2020 as the cutoff, the day the first travel restriction in Karnataka came into effect (schools closing, then public places shutting), even though the official lockdown started later.
- Average weekly AQI dropped from about 96 before the restrictions to about 69 after. A one-way ANOVA on pre vs post gave a p-value of 0.0003, so the change is significant.
- PM2.5 averaged 41.8 before the restrictions, 26.1 during them and 18.7 in the lockdown. PM10 went from 89.8 to 57.5 to 44.0.
- Across the monitoring stations, Silk Board has the highest minimum AQI and Kadabesanahalli (Marathahalli) has the highest peak. Every station improved from the start of the data to the end, Jayanagar the least and City Railway Station the most (close to 180 AQI).
- The LSTM trained on pre-restriction data got a test RMSE of about 26 AQI. Projecting forward to September 2021, the forecast that includes the post-restriction data averages about 83 AQI against about 118 for the pre-restriction one, roughly 35 points lower.

![Projections](visuals/projections.png)

## Method

1. **EDA** - weather data (temperature, humidity, wind, rain and so on) against AQI, with a correlation heatmap.
2. **Hypothesis testing** - one-way F-test (ANOVA) on weekly AQI grouped into pre and post travel restrictions.
3. **Geospatial plots** - the AQI stations plotted on the BBMP ward map, showing the minimum, maximum and change in AQI per station.
4. **Forecasting** - a stateful LSTM (Keras) on weekly AQI. I tried windows of 2 to 10 previous weeks, picked the one with the lowest RMSE (10), then trained the final model for 2000 epochs and made projections from both the pre-restriction and the full data.

## Data

- AQI data - [Kaggle: Air Quality Data in India](https://www.kaggle.com/rohanrao/air-quality-data-in-india)
- Weather data - [World Weather Online](https://www.worldweatheronline.com/developer/api/historical-weather-api.aspx) historical weather API
- GIS data - [OpenBangalore](https://github.com/openbangalore)

## Repo layout

```
Lockdown_AQI.ipynb   the notebook
data/                weather, AQI, station and projection csvs
bangalore/           BBMP ward shapefiles and GeoJSON from OpenBangalore
visuals/             charts and maps used in the blog post
requirements.txt     python packages
```

## Running it

Python 3.9 to 3.12.

```
python -m venv .venv
.venv\Scripts\activate        # or: source .venv/bin/activate
pip install -r requirements.txt
```

- `data/city_day.csv` in this repo isn't the full Kaggle file. Download `city_day.csv` from the Kaggle dataset above and put it in `data/` before running.
- The weather data is already saved in `data/bangalore_weather.csv`, so you don't need an API key. If you delete it and want to pull it again, set your World Weather Online key first:

```
set WWO_API_KEY=your_key            # Windows
export WWO_API_KEY=your_key         # macOS / Linux
```

Then run `jupyter notebook Lockdown_AQI.ipynb`. The LSTM part takes a while to train.

## What could be better

1. Data - the AQI data only covers 2015 to 2020. More data, especially covering the second lockdown, would help the model a lot.
2. Modelling - because of compute I capped the window at 10 weeks and training at 2000 epochs. These could be tuned more, or models like SARIMAX/ARIMAX could be tried.
