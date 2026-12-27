# Florianópolis beach water quality, as open data

Every point where IMA-SC (the state environment agency of Santa Catarina, Brazil) tests the water in Florianópolis, with coordinates and the result of the latest report. Compiled by [Floripa Sua Linda](https://floripasualinda.com.br/), the local guide to Florianópolis in Portuguese, Spanish and English.

Page: [floripasualinda.github.io](https://floripasualinda.github.io/) · Map: [English](https://floripasualinda.com.br/en/water-quality/map/), [Português](https://floripasualinda.com.br/balneabilidade/mapa/), [Español](https://floripasualinda.com.br/es/balneabilidad/mapa/)

| File | What it holds |
|---|---|
| [data/water-points.csv](data/water-points.csv), [.json](data/water-points.json) | one row per sampling point: number, beach, location, latitude, longitude, status (fit, unfit), sample date, report number and date, valid_until, page |
| [data/places.csv](data/places.csv) | every beach, trail, waterfall, neighborhood and event page of the guide, by language |

The files are updated when a new report comes out (weekly in summer, monthly in the low season); the git history keeps the earlier versions. After `valid_until` a result is no longer current and the status is removed.

Using the data? Please credit IMA-SC for the results and link to [floripasualinda.com.br](https://floripasualinda.com.br/) for the compilation. Official source: [balneabilidade.ima.sc.gov.br](https://balneabilidade.ima.sc.gov.br/).
