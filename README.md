<p align="center"><img src="assets/banner.svg" width="100%" alt="Thailand: 1,240 API endpoints for AI agents. agentpopulation.com."></p>

# Thailand API endpoints

**1,240 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 33 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Thailand_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 1,240.

Selection rule: rows where `country` is `TH` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Thailand_API_Endpoints_AgentPopulation_part01.csv.gz` | 1,240 |
| `data/Thailand_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Thailand_API_Services_AgentPopulation.csv` | 33 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| portal.sphere.gistda.or.th | portal.sphere.gistda.or.th | 483 |
| National Housing Authority (ArcGIS Online) | services-ap1.arcgis.com | 137 |
| เทศบาลเมืองเลย (ArcGIS Online) | services-ap1.arcgis.com | 99 |
| Esri Thailand (ArcGIS Online) | services.arcgis.com | 83 |
| Esri Thailand - Business Development (ArcGIS Online) | services1.arcgis.com | 70 |
| GIS for Training (ArcGIS Online) | services1.arcgis.com | 69 |
| Geography, Srinakharinwirot (ArcGIS Online) | services8.arcgis.com | 50 |
| ArcGIS Indoors (ArcGIS Online) | services3.arcgis.com | 33 |
| geonode.rimes.int | geonode.rimes.int | 33 |
| DEPA - CDP (ArcGIS Online) | services-ap1.arcgis.com | 27 |

## Examples

- [landmark krabi](https://services1.arcgis.com/rwFKxf3hxIxgmxLP/arcgis/rest/services/landmark_krabi/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · GIS for Training (ArcGIS Online) · 2026-12-17
- [Factory Industrial](https://services-ap1.arcgis.com/Wy4XnQv20qegarTU/arcgis/rest/services/Factory_Industrial/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · HeaL-BiP Research Unit (ArcGIS Online) · 2026-12-19
- [ราดยาง](https://services-ap1.arcgis.com/RrWFQb21BNhkHDg6/arcgis/rest/services/Local_Roads/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · เทศบาลเมืองเลย (ArcGIS Online) · 2026-12-19
- [export shp ExportFeatures](https://services1.arcgis.com/IuJ6Kp9PhPlV1Qlr/arcgis/rest/services/export_shp_ExportFeatures/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri Thailand - Business Development (ArcGIS Online) · 2026-12-20
- [Droughtra\_0](https://portal.sphere.gistda.or.th/geoserver/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=geonode%3ADroughtra_0&count=5&outputFormat=application%2Fjson) · portal.sphere.gistda.or.th · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 724, geojson 516.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
