# NYC Charter Schools Map

An interactive map of every charter school in New York City, pulled live from a federal dataset that is refreshed each school year.

**Live map:** https://YOUR-GITHUB-USERNAME.github.io/nyc-charter-schools/

## What it does

- Plots each charter school as a point, colored by borough
- Click a point for the school name, address, and NCES school ID
- Search by name; toggle boroughs on and off; a "Success Academy only" switch, with Success Academy schools outlined in gold on the full map
- Shows the school year of the data and a running count of schools displayed

## Data

Source: the National Center for Education Statistics (NCES) EDGE program's **Public School Locations** layer, a live ArcGIS query service that publishes point locations (latitude and longitude) for every public school in the United States, updated for each school year. The page queries it directly at load time, so there is no copy of the data in this repo and nothing to refresh by hand.

Query: schools in New York State, in the five NYC counties (Bronx, Kings, New York, Queens, Richmond), whose name contains "charter." New York Education Law requires every charter school's name to include the words "charter school," so a name match is a reliable filter in this state.

The page tries the newest school year's layer first (2025–26), then falls back to 2024–25 and 2023–24. When NCES publishes the next year, the map picks it up with no code change.

## Known limitations

- NCES data lags the school year it describes by several months, so a charter school that opened this fall may not appear until the next annual release. For a same-week list, the NYC DOE's LCGMS school directory is the authoritative source, but it does not publish coordinates through an API; a production version would geocode its addresses on a schedule.
- Co-located schools share a building point, so a campus with several charter schools shows overlapping markers at the same coordinates.
- School counts follow how charters are reported to the federal government, not how networks count their own schools. Success Academy, for example, holds 38 open charters but describes itself as running 57 schools, because one charter can cover more than one grade-span school. The name search returns 38 entries, matching the charter count.
- A charter school whose name omits the word "charter" would be missed. In New York this is rare because of the naming requirement, but it is a filter on names rather than on a legal-status field, which NCES does not expose in this layer.

## How it's built

One HTML file. [Leaflet](https://leafletjs.com/) for the map, OpenStreetMap basemap tiles, and the browser's `fetch` for the data. No build step, no dependencies to install. Open `index.html` in a browser or use the GitHub Pages link above.

## Time spent

About an hour: finding a source that is both current and self-updating, validating the charter filter, the map and filters, and this README.
