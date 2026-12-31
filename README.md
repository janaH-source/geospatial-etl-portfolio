# Janalle Hymon — Geospatial Developer Portfolio

**Geospatial Developer · GIS & Data Analyst**  
Philadelphia, PA · Open to remote opportunities

Portfolio: https://janah-source.github.io/geospatial-etl-portfolio/

This repository contains my portfolio landing page and links to three browser-based geospatial applications. The portfolio uses live application previews and links to each project's source repository.

## Featured projects

### 1. Global Earthquake ETL Map
- **Live:** https://janah-source.github.io/global-earthquake-etl-map/
- **Source:** https://github.com/janaH-source/global-earthquake-etl-map
- **Implementation:** JavaScript Fetch API retrieves USGS GeoJSON feeds. The browser checks event type, magnitude, coordinate/depth values, geographic bounds, and duplicate event IDs. Leaflet renders magnitude-scaled markers colored by depth and displays Raw, Loaded, and Dropped counts.

### 2. Parks & Public Transit ETL Map
- **Live:** https://janah-source.github.io/parks-transit-etl-map/
- **Source:** https://github.com/janaH-source/parks-transit-etl-map
- **Implementation:** JavaScript requests OpenStreetMap features through Overpass API around a Chicago map center and 1,500-meter radius. Park-way geometry is converted to GeoJSON polygons; bus-stop and railway-station nodes become GeoJSON points. MapLibre GL JS renders toggleable layers and click popups.

### 3. Chicago Population Choropleth
- **Live:** https://janah-source.github.io/neighborhood-choropleth-etl-map/
- **Source:** https://github.com/janaH-source/neighborhood-choropleth-etl-map
- **Implementation:** JavaScript retrieves community-area boundary GeoJSON and ACS 2023 population records from the City of Chicago Data Portal in parallel. It normalizes community names, joins population values to boundary features, reports matched areas, and renders a graduated MapLibre choropleth with a legend and popups.

## Technologies
JavaScript (ES6+), HTML5, CSS3, Fetch API, JSON, GeoJSON, Leaflet, MapLibre GL JS, USGS GeoJSON, Overpass API, City of Chicago Data Portal, Git, GitHub, and GitHub Pages.

## Hosting and workflow note
The live applications are hosted on GitHub Pages. The current repositories do not contain a custom `.github/workflows` deployment file, so this portfolio does not claim a custom GitHub Actions workflow. GitHub Pages can publish directly from a configured branch or use a custom Actions workflow; those are distinct publishing configurations.

## Contact
- Email: landintelligencegis@gmail.com
- GitHub: https://github.com/janaH-source
