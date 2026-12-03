
# Data Notes

## 1. Study Area Boundary

- Dataset: Mushin Local Government Area boundary
- Data type: Vector
- Geometry: Polygon
- Format: Shapefile / GeoPackage
- Description: Defines the geographical extent of the study area.
- Purpose: Used to clip other datasets to Mushin LGA.
- Source: https://www.openstreetmap.org/
- Original CRS: WGS 84 – EPSG:4326

## 2. Digital Elevation Model (DEM)

- Dataset: Digital Elevation Model
- Data type: Raster
- Format: GeoTIFF
- Description: Represents the elevation of the Earth's surface.
- Purpose: Used to derive elevation and slope for flood susceptibility modelling.
- Source: https://opentopography.org/
- Original CRS: WGS 84 – EPSG:4326
- Resolution: 30 meter resolution

## 3. Waterways

- Dataset: Waterways within and around Mushin LGA
- Data type: Vector
- Geometry: LineString
- Format: Shapefile / GeoPackage
- Description: Represents mapped waterway features.
- Purpose: Used to assess the proximity of locations to waterways.
- Source: (https://www.openstreetmap.org/)
- Original CRS: WGS 84 – EPSG:4326

## 4. Building Footprints

- Dataset: Building footprints in Mushin LGA
- Data type: Vector
- Geometry: Polygon
- Format: Shapefile / GeoPackage
- Description: Represents the spatial footprints of buildings.
- Purpose: Used to examine building exposure to different flood susceptibility zones.
- Source: (https://www.openstreetmap.org/)
- Original CRS: WGS 84 – EPSG:4326

## Data Inspection

The datasets were opened in a GIS environment and inspected to establish:

1. Their spatial data types and geometry.
2. Their coordinate reference systems.
3. Their attribute fields and data types.
4. The presence of missing or null values.
5. Their geographical coverage and suitability for the study.
