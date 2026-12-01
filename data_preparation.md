
# Data Preparation and Quality Assessment

## 1. Coordinate Reference System

The datasets were prepared using a common projected coordinate reference system to ensure spatial consistency during analysis.

- Geographic CRS: WGS 84 (EPSG:4326), where applicable to the original datasets.
- Projected CRS: WGS 84 / UTM Zone 31N (EPSG:32631).

The projected CRS was selected because it is suitable for the study location and uses metres as its measurement unit.

## 2. Reprojection

Datasets with different coordinate reference systems were transformed into the selected projected CRS.

Reprojection was performed to ensure that spatial measurements, distances and overlay operations were carried out consistently.

## 3. Clipping

The Mushin LGA boundary was used as the study area mask to extract relevant portions of the spatial datasets.

This reduced the geographical extent of the datasets to the area of interest.

## 4. Data Preparation

The following operations were carried out:

- Inspection of original datasets.
- Coordinate reference system harmonisation.
- Clipping of vector datasets to the study boundary.
- Preparation of elevation raster.
- Derivation of slope raster.
- Preparation of waterways for proximity analysis.
- Preparation of building footprints for settlement exposure analysis.

## 5. Data Quality Assessment

The prepared datasets were assessed using the following quality questions:

1. Are the datasets in the correct coordinate reference system?
2. Do the datasets cover the intended study area?
3. Are there missing or null values?
4. Are the geometries valid?
5. Are the spatial resolutions and attributes appropriate for the intended analysis?

## 6. Output

Prepared vector datasets were saved in GeoPackage format where appropriate.

Raster datasets were maintained in GeoTIFF format.

The prepared datasets form the basis for subsequent spatial analysis.
