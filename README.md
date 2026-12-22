# Bahamas — OpenStreetMap places and cities

The named places and the cities of **Bahamas** (BS), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 17,458 places in 2 part(s) of this repository
- 287 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 223 transport stops and 46 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **2 cities**, **21 towns** and 264 smaller settlements, 287 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Freeport | city | 26.5357 | -78.6954 |
| Nassau | city | 25.0782 | -77.3383 |
| Alice Town | town | 25.7272 | -79.2965 |
| Bailey Town | town | 25.7342 | -79.2926 |
| Bimini Bay | town | 25.7481 | -79.2827 |
| Cherokee | town | 26.2821 | -77.0537 |
| Clarence Town | town | 23.0917 | -74.9606 |
| Current Village | town | 25.4099 | -76.7834 |
| Eight Mile Rock | town | 26.5409 | -78.8063 |
| Freetown | town | 26.6117 | -78.3573 |
| Governor's Harbour | town | 25.1935 | -76.2453 |
| High Rock | town | 26.6265 | -78.2832 |
| Hope Town | town | 26.5407 | -76.9594 |
| Marsh Harbour | town | 26.5383 | -77.0610 |
| Matthew Town | town | 20.9504 | -73.6727 |
| Matthew Town | town | 20.9514 | -73.6741 |
| Nicholl's Town | town | 25.1426 | -78.0057 |
| Porgy Bay | town | 25.7403 | -79.2890 |
| Scrub Hill Settlement | town | 23.0987 | -74.9664 |
| Snug Corner Settlement | town | 22.5524 | -73.8797 |
| Tarpum Bay | town | 24.9717 | -76.1825 |
| Treasure Cay | town | 26.6775 | -77.2895 |
| West End | town | 26.6850 | -78.9648 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
