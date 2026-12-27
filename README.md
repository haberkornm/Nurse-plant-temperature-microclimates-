# Analysis of Sonoran Desert Nurse Plant Microclimates

Microclimate ground temperature data were collected beneath the canopies of *Ambrosia deltoidea*, *Parkinsonia microphylla*, *Olneya tesota*, *Larrea tridentata*, and in open ground outside the influence of plant canopies at four locations within the Sonoran Desert, using Kestrel Drop 1 temperature loggers. Within each location, all loggers were placed in an area with similar slope and aspect, which were estimated in the field. Data were recorded between January and July over multiple years. Not all plant species were present at every location, resulting in incomplete species coverage across sites.

| Location | Latitude | Longitude | Mean elevation (m) | Elevation range (m) | Slope | Aspect | Widest logger spacing (m) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Wickenburg | 33.81 | -112.83 | 604 | 602–605 | 1° | 150° | 257 |
| White Tank Mountains | 33.55 | -112.51 | 425 | 421–427 | 3° | 110° | 134 |
| Black Canyon | 33.90 | -112.18 | 570 | 563–573 | 5° | 120° | 34 |
| Cottonwood Creek | 33.90 | -112.34 | 598 | 597–600 | 8° | 330° | 19 |

Latitude and longitude are rounded to two decimal places. Widest logger spacing is the largest distance between any two loggers at a location.

<img src="docs/diff_from_open_combined.png" alt="Nurse plant microclimate temperature difference from open habitat temperature." width="900">

Across all four plant species, canopy microclimates consistently exhibited lower daily maximum temperatures, higher daily minimum temperatures, and reduced daily temperature ranges compared to open habitats. In the average hourly pattern, ground beneath nurse plants was up to 11.6 °C cooler than open ground in summer and 9.9 °C cooler in winter during the day, and up to 3.7 °C warmer in summer and 1.8 °C warmer in winter during the night and early morning.

**Statistical results.** Each logger counts as one sample, because days from the same logger are not independent, and only days with complete hourly readings are used. Compared with open ground, and averaged over the four locations, ground beneath nurse plants had daily maximum temperatures 7.8 °C lower (95% interval 6.8 to 8.8, p < 0.001), daily minimum temperatures 1.1 °C higher (0.4 to 1.8, p = 0.018), and daily temperature ranges 8.9 °C smaller (7.4 to 10.5, p < 0.001).

| Species | Daily maximum (°C) | Daily minimum (°C) | Daily range (°C) |
| :--- | :--- | :--- | :--- |
| *A. deltoidea* | **-8.4** (-9.3 to -7.4) | **+1.4** (0.8 to 2.1) | **-9.8** (-11.3 to -8.3) |
| *L. tridentata* | **-7.8** (-9.7 to -6.0) | +1.0 (-0.03 to 2.0) | **-8.8** (-11.5 to -6.1) |
| *P. microphylla* | **-7.4** (-9.2 to -5.7) | +0.9 (0.04 to 1.9) | **-8.4** (-10.7 to -6.1) |
| *O. tesota* (descriptive only) | -9.1 (-12.7 to -5.5) | +1.2 (-1.5 to 4.0) | -10.3 (-16.5 to -4.2) |

Values are differences from open ground with 95% intervals. Bold differences are statistically significant (p < 0.05) after adjusting for testing many metrics, so an interval can miss zero and still not be significant. *O. tesota* was logged at one location with only 3 loggers, too few to test on its own. No difference between species was statistically significant, although with this few loggers a real difference of 2 to 3 °C in daily maximums could be missed. Each location was logged in one season, so location and season effects cannot be separated. Methods and all results are in [Statistical tests](Stress%20metrics%20and%20weather/Statistical%20tests).
 
<img src="docs/diff_from_mean_combined.png" alt="Nurse plant microclimate temperature difference from mean daily temperature." width="900">

**Problem readings left out (December 2026).** One *L. tridentata* logger at the White Tank Mountains was removed because it was probably exposed to direct sun. Shorter stretches were removed from a second *L. tridentata* logger that appeared to be covered or buried and from an open-ground logger whose clock failed, and the clocks of two *A. deltoidea* loggers were corrected. The changes are made at the start of `Nurse_plant_analysis.ipynb`; the raw data files are unchanged.

These results demonstrate that nurse plants provide substantial protection from daily temperature extremes, resulting in stabilized temperature microclimates in desert ecosystems.  These results could also be applied as demonstrations of the potential for desert plants to stabilize and reduce temperatures in urban habitats. 

<div align="center">
  <img src="docs/range_diff_from_open.png" width="400"><br>
  <em>Nurse plant microclimate daily temperature range difference from open habitat, with 95% intervals.</em>
</div>
<br>

<div align="center">
  <img src="docs/maximum_diff_from_open.png" width="400"><br>
  <em>Nurse plant microclimate daily maximum temperature difference from open habitat, with 95% intervals.</em>
</div>
<br>

<div align="center">
  <img src="docs/minimum_diff_from_open.png" width="400"><br>
  <em>Nurse plant microclimate daily minimum temperature difference from open habitat, with 95% intervals.</em>
</div>
<br>

<div align="center">
  <img src="Stress%20metrics%20and%20weather/figures/extreme_heat_days.png" alt="Share of logged days reaching 56 °C for each logger." width="600"><br>
  <em>Share of logged days reaching 56 °C, a heat stress limit for desert succulent seedlings. Most were on open ground, but the difference narrowly missed statistical significance (adjusted p = 0.0502).</em>
</div>
<br>

<div align="center">
  <img src="Stress%20metrics%20and%20weather/figures/cooling_and_sunlight.png" alt="Daily cooling under nurse plants against daily sunlight at each location." width="600"><br>
  <em>Daily cooling under nurse plants against daily sunlight. Sunnier days brought more cooling at the two winter locations. Sunlight is a regional estimate, and the pattern is descriptive only.</em>
</div>
