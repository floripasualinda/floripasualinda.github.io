# Florianópolis beach water quality, as open data

Every point where IMA-SC (the state environment agency of Santa Catarina, Brazil) tests the water in Florianópolis, with coordinates and the result of the latest report. Compiled by [Floripa Sua Linda](https://floripasualinda.com.br/), the local guide to Florianópolis in Portuguese, Spanish and English.

Page: [floripasualinda.github.io](https://floripasualinda.github.io/) · Map: [English](https://floripasualinda.com.br/en/water-quality/map/), [Português](https://floripasualinda.com.br/balneabilidade/mapa/), [Español](https://floripasualinda.com.br/es/balneabilidad/mapa/)

| Source | What it holds |
|---|---|
| [Live JSON](https://floripasualinda.com.br/wp-json/fsl/v1/water-map) | the current status of every point; a result that is too old is withdrawn there |
| [data/points.csv](data/points.csv) | every sampling point: number, beach, location, latitude, longitude, page |
| [data/reports/](data/reports) | one CSV per IMA-SC report, named by its date: what that report found (fit, unfit), the sample date and the last day it counted as current |
| [data/places.csv](data/places.csv) | every beach, trail, waterfall, neighborhood and event page of the guide, by language |

A file in `data/reports/` is a dated record, not the water today: for that, use the live JSON or the map.

Using the data? Please credit IMA-SC for the results and link to [floripasualinda.com.br](https://floripasualinda.com.br/) for the compilation. Official source: [balneabilidade.ima.sc.gov.br](https://balneabilidade.ima.sc.gov.br/).
