# Barcelona rent data

Asking rents for Barcelona, by city, district and neighbourhood, counted once a day from every live rental ad [Alquilify](https://alquilify.com/en) sees: flats and rooms from portals, agency websites and room platforms, with the same flat posted on several sites counted once and likely scams left out.

- **Live file (updated daily):** https://alquilify.com/data/barcelona-rents.csv
- **Monthly report with charts and notes:** https://alquilify.com/en/reports (in Spanish: https://alquilify.com/es/informes)
- **How the figures are measured:** https://alquilify.com/en/rent-prices

This repository keeps dated copies of the daily file in `data/`, so a figure you quote can still be checked later.

## Columns

| Column | Meaning |
| --- | --- |
| `scope` | `city`, `district` or `barri` (neighbourhood; Barcelona has 10 districts and 73 neighbourhoods) |
| `area` | Name of the city, district or neighbourhood |
| `day` | Date of the count (Europe/Madrid) |
| `kind` | `all` ads, `flat` (whole flats), `long_term` (flats let for a year or more), `mid_term` (flats let for 1 to 11 months) or `room` |
| `live_ads` | Ads live that day |
| `new_last_7_days` | Ads first seen in the 7 days before |
| `median_rent_eur`, `p25_rent_eur`, `p75_rent_eur` | Monthly asking rent in euros: median, 25th and 75th percentile |
| `median_eur_per_m2` | Median asking rent per square metre |
| `median_size_m2` | Median size in square metres |
| `share_furnished`, `share_pets_allowed`, `share_with_lift`, `share_terrace_or_balcony` | Share of ads (0 to 1) that say so |
| `share_price_cut` | Share of ads whose asking rent went down while live |
| `median_days_listed` | Empty for now; it fills in once there is enough history |

A median needs at least 8 ads behind it, and a share needs enough ads too. Where there are fewer, the cell is empty.

## Read this before you quote a number

These are **asking rents**, not signed contracts. They run above official figures such as Incasòl's deposit-based averages, partly because the long-term flats still on the market lean expensive. Most whole flats on offer in Barcelona are mid-term lets, so check the `kind` column before comparing.

## Using the data

You may quote and republish these figures with a link to the page or file they come from. Suggested citation:

> Alquilify, "Barcelona rent data", data as of [day], https://alquilify.com/data/barcelona-rents.csv

Questions, or a cut of the data you don't see here: https://alquilify.com/en/contact
