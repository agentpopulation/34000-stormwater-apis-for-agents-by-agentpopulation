<p align="center"><img src="assets/banner.svg" width="100%" alt="Stormwater: 34,367 API endpoints for AI agents. agentpopulation.com."></p>

# Stormwater API endpoints

**34,367 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 3,793 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Stormwater_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 34,367.

Selection rule: rows whose title contains one of these words: `storm, stormwater, drainage, catchbasin`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Stormwater_API_Endpoints_AgentPopulation_part01.csv.gz` | 34,367 |
| `data/Stormwater_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Stormwater_API_Services_AgentPopulation.csv` | 3,793 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| maps.casperwy.gov | maps.casperwy.gov | 438 |
| maps.arvada.org | maps.arvada.org | 372 |
| BrisMAP Public (ArcGIS Online) | services2.arcgis.com | 330 |
| maps.cityofdubuque.org | maps.cityofdubuque.org | 312 |
| maps.thorntonco.gov | maps.thorntonco.gov | 252 |
| maps.kamloops.ca | maps.kamloops.ca | 229 |
| gis.jolietcity.org | gis.jolietcity.org | 228 |
| gis.chandleraz.gov | gis.chandleraz.gov | 224 |
| arcserver2.mccormicktaylor.com | arcserver2.mccormicktaylor.com | 221 |
| ArcGIS organization usrsvcs | utility.arcgis.com | 221 |

## Examples

- [Drainage Basins](https://data.everettwa.gov/resource/7kdn-wtem.json?$limit=5) · data.everettwa.gov · 2026-12-16
- [CDD Drainage Pipe](https://services8.arcgis.com/q702LPaxuJ6qX4xo/arcgis/rest/services/CDD_Drainage_Updates_0725/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization q702LPaxuJ6qX4xo · 2026-12-19
- [Storm Pipes](https://services5.arcgis.com/3DoY8p7EnUTzaIE7/arcgis/rest/services/Storm_Layer_%28View_Only%29/FeatureServer/7/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 3DoY8p7EnUTzaIE7 · 2026-12-20
- [Thurston/Stormwater\_Utility\_Assets\_prod / Beaver Dams](https://map.co.thurston.wa.us/arcgis/rest/services/Thurston/Stormwater_Utility_Assets_prod/MapServer/10/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · map.co.thurston.wa.us · 2026-12-24
- [DSM/MH\_Inspections\_STORM\_Web\_Map / StormInlet](https://gis.erie.gov/server/rest/services/DSM/MH_Inspections_STORM_Web_Map/MapServer/31/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.erie.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 34,130, geojson 169, xml 48, csv 20.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
