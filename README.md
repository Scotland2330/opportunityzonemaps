# Opportunity Zone Maps: Limerick and Old Louisville

An interactive aerial map of commercial, industrial and vacant buildings inside federal Opportunity Zones around KyCAD at 1140 Garvin Place, Louisville, KY 40203.

Two views:

- **Around 1140 Garvin Pl**: every building on the surrounding blocks, with commercial and industrial buildings highlighted inside Census Tract 51.
- **2 miles around KyCAD**: every commercial and industrial building inside a 2018 or 2027 Opportunity Zone within a 2-mile radius, plus buildings flagged vacant.

Tap any building to see its address, land use, zoning, Opportunity Zone tract, footprint and vacancy record.

## Viewing it

Open `index.html` through a web server (the page loads `map.json` and `map2.json`, which browsers block when the file is opened straight from disk). With GitHub Pages turned on for this repository, the map is served at `https://scotland2330.github.io/opportunityzonemaps/`.

To preview locally:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The map page |
| `map.json`, `aerial.jpg` | Close-up view data and aerial photo |
| `map2.json`, `aerial2.jpg` | 2-mile view data and aerial photo |

## Data sources

- Aerial imagery: Esri World Imagery (Maxar, Earthstar Geographics)
- Building footprints: LOJIC and OpenStreetMap contributors
- Land use (commercial and industrial): LOJIC Jefferson County land use layer (2013)
- Addresses: LOJIC Jefferson County address points
- Vacancy: Louisville Metro property maintenance inspections recording a "Vacant Structure"
- 2018 Opportunity Zones: HUD Opportunity Zones layer
- 2027 Opportunity Zones: tracts designated by Treasury in November 2026, effective January 1, 2027

## Caveats

- Land use dates from 2013; confirm current use with Jefferson County PVA.
- Footprint is ground coverage, not total floor area.
- The vacant tag only covers buildings a Metro inspector has visited, and a "Closed" case may mean the issue was resolved.
- Not tax advice. Opportunity Zone eligibility depends on Qualified Opportunity Fund rules.

Data compiled December 4, 2026.
