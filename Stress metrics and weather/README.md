# Stress metrics and weather for the nurse plant loggers

Made on 2026-12-25 by Claude at Matt's request. The original data files were not changed. Run `stress_metrics.ipynb` again after changing a limit in its settings cell.

| File | What it holds |
| :--- | :--- |
| `daily_stress_metrics.csv` | One row per logger per full day. `diff_` columns are the logger minus the average open logger at that site on that day. |
| `logger_summary.csv` | Average of each daily metric per logger. |
| `clock_check.csv` | The four suspect loggers with and without clock corrections. |
| `white_tanks_creosote_check.csv` | White Tanks creosote averages with and without `ltri3`. |
| `daily_weather.csv` | Daily weather for each site and logging period. |
| `weather_stations.csv` | Stations used, with elevation and rough distance. |
| `figures/` | The four figures below, made by the last section of the notebook. |
| `logger_site_data_to_fill.csv` | Site data for each logger. In the public repository, latitude and longitude are one value per site, rounded to two decimals, elevation is in meters, and PDIR is calculated from slope, aspect and latitude (McCune and Keon 2002, MJ/cm²/yr). Plant size is not filled in yet. |

## Figures
Sites were logged in different seasons and years, so compare species within a site, not sites with each other.

**Cooling of daily highs by logger.** Every under-plant logger averaged cooler daily highs than open ground, by 4.1 to 12.7 °C.

<img src="figures/cooling_by_logger.png" width="600">

**Days at the 56 °C heat limit.** Only White Tank Mountains and Cottonwood Creek reached it. One of the 36 under-plant loggers did (White Tanks `adelt2`, 5 of 83 days), against 5 of the 6 open loggers at those two sites.

<img src="figures/extreme_heat_days.png" width="600">

**Smaller daily range.** The swing from daily low to daily high averaged 4.1 to 14.1 °C smaller under plants.

<img src="figures/daily_range_reduction.png" width="600">

**Cooling and daily sunlight.** Sunnier days brought more cooling at Wickenburg and Black Canyon. White Tank Mountains and Cottonwood Creek had few cloudy days and show no clear pattern. Sunlight is a regional estimate, not measured on site.

<img src="figures/cooling_and_sunlight.png" width="600">

## Limits
- **Heat, 56 °C:** the temperature at which about half of cells were damaged in seedlings of desert succulents grown at 30/20 °C day/night. Seedlings acclimated to heat tolerated over 60 °C. Nobel, P. S. (1984), *Oecologia* 62:310-317 (read as an abstract).
- **Warm, 40 °C:** a descriptive limit with no biological source, so cooler sites can still be compared.
- **Cold, 0 °C:** the freezing point of water. The same paper puts the seedling limit near -7 °C, which no logger reached.
- These limits are for plant tissue. The loggers measured shielded temperature at ground level, so an hour over a limit is a sign of stress, not proof of damage.

## Clock corrections
- **White Tank Mountains `adelt3`: 45 hours added.** Its hourly changes match the other loggers best at 45 hours (correlation 0.83, against 0.21 as recorded). Its raw file also starts and ends about 45 hours before that of `adelt2`.
- **Cottonwood Creek `A. deltoidea 3`: 1 hour subtracted.** Correlation is 0.94, against 0.75 as recorded.
- **Cottonwood Creek `P. microphylla 1` and `3`: not changed.** The evidence for a 1 hour error is weak.

## Readings left out or in doubt (White Tank Mountains)
Each can be switched in the notebook's settings cell. The original files still hold every reading.
- **`ltri1`, May 13 to 23, 2022: left out.** Readings went nearly flat (about 29 to 34 °C day and night), as if the logger was covered or buried.
- **`open1`, June 4 to 5, 2022: left out.** The clock jumped, so it showed about 55 °C at 3 am. The logger stopped on June 5.
- **`ltri3`: removed from all results** (Matt's decision, 2026-12-25), because it was probably in direct sun. It ran hotter than the other two creosote loggers from the first day, and from mid May it usually ran hotter around 1 pm than every open logger. Nights were normal. The rise was gradual, so there is no clear date before which it is safe. White Tanks creosote now rests on two loggers. Its daily high averages 7.9 °C cooler than open ground, against 5.4 °C with `ltri3` included.
- **`open2`, from June 5, 2022: kept, but suspect.** Its daily high rose about 8 °C against the other loggers overnight. It affects this logger's own totals only, because differences from open are blank once `open1` stops.

## Weather
- `station_` and `gauge_` columns are from NOAA GHCN-Daily. Morning rain readings are assigned to the day before, when most of that rain fell.
- `power_` columns are NASA POWER estimates for large grid cells (roughly 50 km for weather and 100 km for sunlight), by local solar day. They show regional conditions, not conditions at the plants.
- Updated 2026-12-27 with the recorded logger locations. Earlier versions guessed the site positions, about 20 km off for Wickenburg and Black Canyon. Distances are rounded to 5 km.
- Black Canyon now uses Deer Valley airport for temperature and Cave Creek 9.8 W for rain. Closer rain gauges had missing days. Its sunlight estimate comes from a different grid cell, and its rank correlation with cooling changed from 0.78 to 0.81.
- Cottonwood Creek uses Deer Valley airport for temperature and Anthem for rain. Closer rain gauges had almost no readings for these dates.
- Stanton (Wickenburg) is at 1,097 m, about 500 m above the loggers, so it is probably cooler. Use it for day-to-day changes, not exact air temperature.
