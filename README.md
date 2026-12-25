# Internet speed and night lights in Japan

Do brighter places have faster internet? This notebook compares satellite images of light at night with internet speed tests in two parts of Japan: Tokyo, a big city, and Tottori, a much smaller one. It was a university data analysis project.

![Light and download speed, colored by city](images/light-vs-speed.png)

Blue is Tokyo ("Smart City" in the notebook) and orange is Tottori ("Developing City").

## What I found

| | Link between light and download speed (Pearson r) |
| --- | --- |
| Both cities together | 0.36 |
| Tokyo only | -0.07 |
| Tottori only | 0.12 |

- Put together, the data looks like brighter places have faster internet.
- Inside each city the link almost disappears. Tokyo is both brighter and faster than Tottori, and that difference creates most of the pattern.
- A linear regression explains about 71% of the variation in download speed on test data (R² 0.713). Upload speed does most of that work, so light alone would predict far less.

## Data

- **Night lights:** VIIRS satellite radiance for Japan, one value per grid point
- **Internet speed:** Ookla speed test tiles for the four quarters of 2020

After cleaning there are 11,152 grid points, each matched to the speed tile that covers it, or to the nearest tile when none does. The raw files are not in this repo, so the notebook shows its saved results but needs those files to run again.

## Limits

- 6,555 of the 11,152 points had no matching tile and use the nearest one instead.
- Each point keeps the speed of only one quarter, so the quarterly charts do not show a real trend over time.
- Two cities are not enough to say anything about Japan as a whole.

## Built with

Python, pandas, GeoPandas, scikit-learn, SciPy, Matplotlib and Seaborn.
