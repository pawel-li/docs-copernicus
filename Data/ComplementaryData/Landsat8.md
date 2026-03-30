The Landsat programme is a joint USGS and NASA-led enterprise for Earth observation that represents the world’s longest running system of satellites for moderate-resolution optical remote sensing for land, coastal areas and shallow waters.

Landsat-8 products (2013 – end of 2020) in the Copernicus Data Space Ecosystem originate from ESA processing and are available through the LANDSAT-8-ESA collection. For more information please visit [here](https://earth.esa.int/eogateway/missions/landsat).

Note

Landsat-8 Collection 2 Level-1 data with full worldwide coverage, mirrored from the United States Geological Survey, for the years 2021 to the present are now available in the Copernicus Data Space Ecosystem Catalogue. These datasets are systematically indexed in the OData Catalogue. This Landsat collection will be searchable via the Sentinel Hub API-s and the Copernicus Browser, including visualization. Downloading the full product is not available to general users.

Landsat-8 carries the Operational Land Imager (OLI) and the Thermal Infrared Sensor (TIRS). OLI provides imagery in the VIS, NIR and SWIR spectral ranges. It acquires images with 15 m panchromatic and 30 m multi-spectral spatial resolutions, covering a wide 185 km swath. This allows it to capture extensive areas of the Earth’s landscape while maintaining enough resolution to identify features like urban centers, farms, forests, and other land uses. The entire Earth falls within view once every 16 days due to Landsat-8’s near-polar orbit. The TIRS instrument is a thermal imager operating in a pushbroom mode with two Infra-Red channels: 10.8 µm and 12 µm with 100 m spatial resolution.

Access to Landsat-8 (USGS) data is possible via API

- OData

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27LANDSAT-8%27`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27LANDSAT-8-ESA%27)

Access to Landsat-8-ESA data is possible via API

- OData

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27LANDSAT-8-ESA%27`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27LANDSAT-8-ESA%27)

In order to get access to data at specific processing level as well as specific product types, you are advised to use queries provided in each section below.

If it is required to customize query in respect to spatial and time coverage, satellite features etc. please, follow instructions on:

• [OData](https://documentation.dataspace.copernicus.eu/APIs/OData.html)

Level-1 Level-2

## Landsat-8 OLI\_L1GT

#### Overview

Landsat-8 OLI L1GT refers to the Level-1 product that is systematically corrected and includes terrain correction, acquired by the Operational Land Imager (OLI) onboard the Landsat 8 satellite. Data were collected from only one instrument because the other instrument was unable to gather data due to technical issues, such as incomplete or incorrect data. L1GT product corrects for geometric distortions caused by satellite altitude, position, and attitude, as well as variations in terrain height. The corrected images are aligned to a cartographic projection and include radiometric corrections but they do not have the full atmospheric corrections required for precise top-of-atmosphere reflectance calculations. The L1GT product offers a geolocation accuracy that is lower than L1TP, typically more than 30 meters.

##### Offered Data

| Product | Archive Status | Spatial Extent | Temporal Extent | Origin |
| --- | --- | --- | --- | --- |
| OLI\_L1GT | Unpacked | World | Jan 2021 - Present | USGS |

Further details about the data collection

##### Useful Links

- Source: <https://www.usgs.gov/landsat-missions/landsat-8>
- More Information: <https://www.usgs.gov/landsat-missions/landsat-collection-2-level-1-data>

## Landsat-8 OLI\_L1TP

#### Overview

Landsat-8 OLI L1TP refers to the Level-1 Precision Terrain Corrected product acquired by the Operational Land Imager (OLI) and Thermal Infrared Sensor (TIRS) instruments on board the Landsat 8 satellite. This product includes radiometric, geometric and precision corrections, utilizing ground control points (GCPs) and a digital elevation model (DEM) to correct for parallax errors due to local topographic relief. The corrected images are orthorectified to a cartographic projection, ensuring high geometric accuracy. This processing level also provides radiometric corrections and may include some level of atmospheric correction to produce accurate top-of-atmosphere reflectance values. The L1TP product achieves a high level of geolocation accuracy, typically within 12 meters, making it suitable for detailed analysis and time-series studies.

##### Offered Data

| Product | Archive Status | Spatial Extent | Temporal Extent | Origin |
| --- | --- | --- | --- | --- |
| OLI\_L1TP | Unpacked | World | Jan 2021 - Present | USGS |

Further details about the data collection

##### Useful Links

- Source: <https://www.usgs.gov/landsat-missions/landsat-8>
- More Information: <https://www.usgs.gov/landsat-missions/landsat-collection-2-level-1-data>

## Landsat-8 OLI/TIRS\_L1GT

#### Overview

Landsat-8 OLI/TIRS L1GT refers to the Level-1 product that is systematically corrected and includes terrain correction, acquired by the Operational Land Imager (OLI) and Thermal Infrared Sensor (TIRS) instruments on board the Landsat 8 satellite. This product corrects for geometric distortions caused by satellite altitude, position, and attitude, as well as variations in terrain height. The corrected images are aligned to a cartographic projection and include radiometric corrections but they do not have the full atmospheric corrections required for precise top-of-atmosphere reflectance calculations. The L1GT product offers a geolocation accuracy that is lower than L1TP, typically more than 30 meters.

##### Offered Data

| Product | Archive Status | Spatial Extent | Temporal Extent | Origin |
| --- | --- | --- | --- | --- |
| OLI/TIRS\_L1GT | Unpacked | World | Jan 2021 - Present | USGS |

Further details about the data collection

##### Useful Links

- Source: <https://www.usgs.gov/landsat-missions/landsat-8>
- More Information: <https://www.usgs.gov/landsat-missions/landsat-collection-2-level-1-data>

## Landsat-8 OLI\_TIRS\_L1TP

#### Overview

Landsat-8 OLI/TIRS L1TP refers to the Level-1 Precision Terrain Corrected product acquired by the Operational Land Imager (OLI) and Thermal Infrared Sensor (TIRS) instruments on board the Landsat 8 satellite. This product includes radiometric, geometric and precision corrections, utilizing ground control points (GCPs) and a digital elevation model (DEM) to correct for parallax errors due to local topographic relief. The corrected images are orthorectified to a cartographic projection, ensuring high geometric accuracy. This processing level also provides radiometric corrections and may include some level of atmospheric correction to produce accurate top-of-atmosphere reflectance values. The L1TP product achieves a high level of geolocation accuracy, typically within 12 meters, making it suitable for detailed analysis and time-series studies.

##### Offered Data

| Product | Archive Status | Spatial Extent | Temporal Extent | Origin |
| --- | --- | --- | --- | --- |
| OLI/TIRS\_L1TP | Unpacked | World | Jan 2021 - Present | USGS |

Further details about the data collection

##### Useful Links

- Source: <https://www.usgs.gov/landsat-missions/landsat-8>
- More Information: <https://www.usgs.gov/landsat-missions/landsat-collection-2-level-1-data>

## Landsat-8 TIRS\_L1GT

#### Overview

Landsat-8 TIRS L1GT refers to the Level-1 product that is systematically corrected and includes terrain correction, acquired by the Thermal Infrared Sensor (TIRS) onboard the Landsat 8 satellite. Data were collected from only one instrument because the other instrument was unable to gather data due to technical issues, such as incomplete or incorrect data. L1GT product corrects for geometric distortions caused by satellite altitude, position, and attitude, as well as variations in terrain height. The corrected images are aligned to a cartographic projection and include radiometric corrections but they do not have the full atmospheric corrections required for precise top-of-atmosphere reflectance calculations. The L1GT product offers a geolocation accuracy that is lower than L1TP, typically more than 30 meters.

##### Offered Data

| Product | Archive Status | Spatial Extent | Temporal Extent | Origin |
| --- | --- | --- | --- | --- |
| TIRS\_L1GT | Unpacked | World | Jan 2021 - Present | USGS |

Further details about the data collection

##### Useful Links

- Source: <https://www.usgs.gov/landsat-missions/landsat-8>
- More Information: <https://www.usgs.gov/landsat-missions/landsat-collection-2-level-1-data>

## Landsat-8-ESA OLI/TIRS\_L1GT

#### Overview

Landsat-8 OLI/TIRS L1GT refers to the Level-1 Geocorrected and Terrain corrected product acquired by the Operational Land Imager (OLI) and Thermal Infrared Sensor (TIRS) instrument on board Landsat 8 satellite. This product is corrected for geometric distortions caused by satellite altitude, position, and attitude, as well as to correct for variations in terrain height. The corrected images are orthorectified to a cartographic projection, with radiometric and atmospheric corrections applied to produce accurate and calibrated reflectance values. The Landsat-8 OLI/TIRS L1GT product also includes a level of geolocation accuracy and precision that corresponds to 3-meters.

##### Offered Data

| Product | Archive Status | Spatial Extent | Temporal Extent | Origin |
| --- | --- | --- | --- | --- |
| OLI/TIRS\_L1GT | Unpacked | Europe | Mar 2013 - Dec 2020 | ESA |

Further details about the data collection

##### Useful Links

- Source: <https://landsat-diss.eo.esa.int/socat/LANDSAT-8_L1>
- More Information: <https://earth.esa.int/eogateway/missions/landsat-8>

## Landsat-8-ESA OLI/TIRS\_L1T

#### Overview

Landsat-8 OLI/TIRS L1T refers to the Level-1 Precision Terrain corrected product acquired by the Operational Land Imager (OLI) and Thermal Infrared Sensor (TIRS) instrument on board Landsat 8 satellite. This product is corrected for geometric distortions caused by the satellite’s altitude, position, and attitude, as well as to correct for variations in terrain height. The corrected images are orthorectified to a cartographic projection, with radiometric and atmospheric corrections applied to produce accurate and calibrated reflectance values. The Landsat-8 OLI/TIRS L1T product also includes a level of radiometric accuracy and precision that corresponds to 1/3 of a Landsat pixel.

##### Offered Data

| Product | Archive Status | Spatial Extent | Temporal Extent | Origin |
| --- | --- | --- | --- | --- |
| (\*) OLI/TIRS\_L1T | Unpacked | Europe | Mar 2013 - Aug 2020 | ESA |

(\*) not accessible by landsat-diss.eo.esa.int

Further details about the data collection

##### Useful Links

- Source: <https://landsat-diss.eo.esa.int/socat/LANDSAT-8_L1>
- More Information: <https://earth.esa.int/eogateway/missions/landsat-8>

## Landsat-8-ESA OLI/TIRS\_L1TP

#### Overview

Landsat-8 OLI/TIRS L1TP refers to the Level-1 Precision Terrain corrected product acquired by the Operational Land Imager (OLI) and Thermal Infrared Sensor (TIRS) instrument on board Landsat 8 satellite. This product is similar to the Landsat-8 OLI/TIRS L1T product, but with the addition of a Landsat Quality Assessment (QA) band. This QA band flags areas of the image affected by clouds, cloud shadow, haze, or other factors that may affect the overall quality of the image. The Landsat-8 OLI/TIRS L1TP product also includes the same level of radiometric and geometric accuracy and precision as the Landsat-8 OLI/TIRS L1T product.

##### Offered Data

| Product | Archive Status | Spatial Extent | Temporal Extent | Origin |
| --- | --- | --- | --- | --- |
| OLI/TIRS\_L1TP | Unpacked | Europe | Mar 2013 - Dec 2020 | ESA |

Further details about the data collection

##### Useful Links

- Source: <https://landsat-diss.eo.esa.int/socat/LANDSAT-8_L1>
- More Information: <https://earth.esa.int/eogateway/missions/landsat-8>

## Landsat-8-ESA OLI/TIRS\_L2SP

#### Overview

Landsat-8 OLI/TIRS L2SP refers to the Level-2 Surface Reflectance product acquired by the Operational Land Imager (OLI) and Thermal Infrared Sensor (TIRS) instrument on board Landsat 8 satellite. This product is derived from the Landsat-8 OLI/TIRS L1T or L1TP product and is generated using atmospheric correction algorithms to remove atmospheric effects and convert the top-of-atmosphere reflectance to surface reflectance values.

##### Offered Data

| Product | Archive Status | Spatial Extent | Temporal Extent | Origin |
| --- | --- | --- | --- | --- |
| OLI/TIRS\_L2SP | Unpacked | Europe | Jan 2015 - Dec 2020 | ESA |

Further details about the data collection

##### Useful Links

- Source: <https://landsat-diss.eo.esa.int/socat/LANDSAT-8_L1>
- More Information: <https://earth.esa.int/eogateway/missions/landsat-8>