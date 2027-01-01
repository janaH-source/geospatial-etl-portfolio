# Janalle Hymon — Front-End Developer Portfolio

**Front-End Developer | Web Mapping & Geospatial Applications**
Philadelphia, PA · Open to remote opportunities

Portfolio: https://janah-source.github.io/geospatial-etl-portfolio/

This repository contains my responsive portfolio homepage and three browser-based geospatial applications. The homepage includes locally stored project preview illustrations and links to each live application and source repository.

## Featured projects

### 1. Global Earthquake ETL Map
- **Live:** https://janah-source.github.io/global-earthquake-etl-map/
- **Source:** https://github.com/janaH-source/global-earthquake-etl-map
- **Problem:** Earthquake feeds are difficult to scan as raw records; the map makes current events explorable by location.
- **Approach:** JavaScript Fetch API retrieves and validates USGS GeoJSON. Leaflet renders magnitude-scaled markers colored by depth and displays Raw, Loaded, and Dropped counts.
- **Measured scope:** 3 selectable summary feeds (past day, past week M2.5+, and past month M4.5+); validation covers event type, magnitude, coordinates, depth, valid geographic ranges, and duplicate IDs.
- **Technologies and data:** JavaScript, Fetch API, Leaflet 1.9.4, GeoJSON, OpenStreetMap tiles, and USGS Earthquake Hazards Program feeds.

### 2. Parks & Public Transit ETL Map
- **Live:** https://janah-source.github.io/parks-transit-etl-map/
- **Source:** https://github.com/janaH-source/parks-transit-etl-map
- **Problem:** Comparing nearby green space and public transit means looking across separate map layers.
- **Approach:** JavaScript requests OpenStreetMap features from the Overpass API around a Chicago map center and transforms park ways and transit nodes into GeoJSON. MapLibre GL JS renders toggleable layers and click popups.
- **Measured scope:** 3 feature groups (parks, bus stops, rail stations) queried within a 1,500-meter radius.
- **Technologies and data:** JavaScript, MapLibre GL JS 4.7.1, Overpass API, OpenStreetMap data, OpenFreeMap Liberty style, and GeoJSON.

### 3. Chicago Population Choropleth
- **Live:** https://janah-source.github.io/neighborhood-choropleth-etl-map/
- **Source:** https://github.com/janaH-source/neighborhood-choropleth-etl-map
- **Problem:** Population estimates in a table are difficult to compare spatially.
- **Approach:** JavaScript retrieves boundary GeoJSON and ACS 2023 population records from two City of Chicago Data Portal endpoints in parallel, normalizes community names, and joins population values to boundary features. MapLibre renders the result as an interactive choropleth.
- **Measured scope:** 2 public datasets loaded in parallel; a 4-color graduated map reports matched areas and preserves unmatched values as null.
- **Technologies and data:** JavaScript, Fetch API, MapLibre GL JS 4.7.1, GeoJSON, and City of Chicago Data Portal datasets `igwz-8jzy` (boundaries) and `t68z-cikk` (ACS 2023 population).

## Technologies
JavaScript (ES6+), HTML5, CSS3, Fetch API, JSON, GeoJSON, Leaflet, MapLibre GL JS, USGS GeoJSON, Overpass API, City of Chicago Data Portal, Git, GitHub, and GitHub Pages.

## Portfolio preview images
The `assets/` SVG files are locally stored illustrations of each application's map interface. They keep the project cards fast and available without embedding third-party live sites; live application links open the current maps and data.

## Hosting and workflow note
The live applications are hosted on GitHub Pages. The current repositories do not contain a custom `.github/workflows` deployment file, so this portfolio does not claim a custom GitHub Actions workflow. GitHub Pages can publish directly from a configured branch or use a custom Actions workflow; those are distinct publishing configurations.

## Contact
- Email: landintelligencegis@gmail.com
- GitHub: https://github.com/janaH-source
