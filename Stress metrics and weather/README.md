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
| `logger_site_data_to_fill.csv` | Blank table for coordinates, slope, aspect, PDIR and plant size. |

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
- **`ltri3`: removed from all results** (Matt's decision, 2026-12-25), because it was probably in direct sun. It ran hotter than the other two creosote loggers from the first day, and from mid May it usually ran hotter around 1 pm than every open logger. Nights were normal. The rise was gradual, so there is no clear date before which it is safe. White Tanks creosote now rests on two loggers. Its daily high averages 8.0 °C cooler than open ground, against 5.4 °C with `ltri3` included.
- **`open2`, from June 5, 2022: kept, but suspect.** Its daily high rose about 8 °C against the other loggers overnight. It affects this logger's own totals only, because differences from open are blank once `open1` stops.

## Weather
- `station_` and `gauge_` columns are from NOAA GHCN-Daily. Morning rain readings are assigned to the day before, when most of that rain fell.
- `power_` columns are NASA POWER estimates for large grid cells (roughly 50 km for weather and 100 km for sunlight), by local solar day. They show regional conditions, not conditions at the plants.
- Sites were placed from their names, and Cottonwood Creek from Matt's description (about 1 mile west of Lake Pleasant). Distances are approximate until logger coordinates are added.
- Cottonwood Creek uses Deer Valley airport for temperature (32 km) and Anthem for rain (19 km). Closer stations were too high (Humbug Creek, 1,600 m) or had almost no readings for these dates.
- Stanton (Wickenburg) and Sunset Point (Black Canyon) are at 1,097 m and 902 m, probably higher and cooler than the loggers. Use them for day-to-day changes, not exact air temperature.
