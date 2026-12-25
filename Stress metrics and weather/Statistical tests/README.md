# Statistical tests for the stress metrics

Added on 2026-12-25 by Claude. To remove the tests, delete this folder. Nothing else depends on it.

| File | What it holds |
| :--- | :--- |
| `stress_tests.ipynb` | The tests, with the method explained at the top. |
| `test_results.csv` | Every comparison: difference, 95% interval, p-values and result. |
| `test_results.png` | Daily high, low and range comparisons. |

## Method in short
- Each logger is one sample. Days from the same logger are not independent, so they are averaged first.
- Loggers are compared only within their own site, and the site differences are then averaged with equal weight.
- Each comparison uses a permutation test and a Welch t-test, and keeps the larger p-value. Holm's method then allows for testing many metrics (`p_holm`).
- In simulated data with no real effect, this gave false positives 1 to 5% of the time in the four cases checked, within the 5% target.

## All plants against open ground (36 under-plant and 12 open loggers)

| Metric | Difference | 95% interval | Adjusted p | Result |
| :--- | ---: | :--- | ---: | :--- |
| Daily high | -7.8 °C | -8.8 to -6.8 | < 0.001 | Supported |
| Daily low | +1.1 °C | 0.4 to 1.8 | 0.014 | Supported |
| Daily range | -8.9 °C | -10.5 to -7.4 | < 0.001 | Supported |
| Daily mean | -2.2 °C | -2.6 to -1.9 | < 0.001 | Supported |
| Daytime mean | -7.0 °C | -7.8 to -6.3 | < 0.001 | Supported |
| Night mean | +0.4 °C | -0.1 to 0.9 | 0.12 | Not supported |
| Hours at 40 °C or above, per day | -1.9 | -2.4 to -1.5 | < 0.001 | Supported |
| Degree-hours above 40 °C, per day | -27 | -32 to -22 | < 0.001 | Supported |
| Hours at 56 °C or above, per day | -0.26 | -0.52 to -0.003 | 0.097 | Not supported |
| Hours at 0 °C or below, per day | -0.16 | -0.27 to -0.06 | none | One night only (February 24, 2022, Wickenburg) |

## Species
- *A. deltoidea*, *L. tridentata* and *P. microphylla* each had lower daily highs, daytime means and daily ranges than open ground (supported). Warmer daily lows are supported for *A. deltoidea* only.
- No difference between those three species is supported. With this few loggers, a real difference of 2 to 3 °C in daily highs could be missed.
- *O. tesota* cannot be tested on its own. With 3 loggers against 3 at one site, the permutation test can never go below p = 0.1, however large the effect.

## Limits
- "Not supported" means the data cannot settle it, not that there is no effect.
- Each site was logged in one season, so site and season effects cannot be separated.
- `p_sites_as_samples` treats each site as one sample. The temperature results supported above for all plants also pass this check (p = 0.002 to 0.03). The 40 °C results do not (p = 0.19 to 0.22), because the size of that effect varied widely between seasons.
