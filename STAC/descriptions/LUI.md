Land use intensity (LUI) for Denmark and the Netherlands for the years 2018–2023, produced by LEON Pilot 5 (Natural Capital and Economic Accounting).

The LUI layers provide a spatially explicit representation of land use classes and their associated management intensity, following the PREDICTS land use and land use intensity framework (Hudson et al., 2014). Each pixel is assigned a land use type (e.g. cropland, pasture, plantation, secondary vegetation, urban) and one of three management intensity levels: minimal, light or intense. The layers are derived from yearly-updated Earth observation products, mainly from the Copernicus Land Monitoring Service (CLMS), and are the input to the pilot's Biodiversity Intactness Index (BII) predictions.

## Data

- One single-band GeoTIFF per country and year, named `lui_<ISO3 country code>_<year>_<version>`, e.g. `lui_dnk_2018_v7`.
- Data type `uint8`, categorical; nodata is `0`.
- CRS EPSG:3035 (ETRS89-extended / LAEA Europe).

## Classes

- **Urban** — minimal 1, light 2, intense 3
- **Crop** — minimal 4, light 5, intense 6
- **Pasture** — minimal 7, light 8, intense 9
- **Plantation** — minimal 10, light 11, intense 12
- **Secondary vegetation, indeterminate age** — minimal 13, light 14, intense 15
- **Secondary vegetation, young** — minimal 16, light 17, intense 18
- **Secondary vegetation, intermediate** — minimal 19, light 20, intense 21
- **Secondary vegetation, mature** — minimal 22, light 23, intense 24

## Known limitations

- CLMS products are consistently available only from 2018 onward and only for Europe.
- Some PREDICTS land use descriptions, such as hunting pressure or fertiliser type, cannot be observed from Earth observation data.
- The Natural Forest 2020 dataset, used to separate plantation forest from secondary vegetation, is a single snapshot and is treated as static over 2018–2023.
- Forest structural stages (young to mature) are distinguished using tree cover density, which is a proxy for canopy development rather than a direct measure of forest structure.
- Cropland intensity uses bare soil days and small woody features as proxies. Where bare soil observations are missing, a uniform 90 bare soil days is assumed. Bare soil days are the gap between harvest and the next emergence, not a direct observation of bare soil.
- Land use intensity thresholds were calibrated mainly visually on Danish landscapes using high-resolution imagery.
