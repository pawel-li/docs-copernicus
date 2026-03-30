This section provides a high-level overview of the Copernicus Contributing Missions (CCMs), which supplement the Sentinel missions by delivering diverse Earth observation data. For detailed information on specific instruments and missions, please refer to the documentation provided by the respective data providers.

The information on dataset specifications are available at the page [Copernicus Contributing Missions Collections Description](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/ccm-collections-description).

The tables provided in each mission section outline the product types delivered by that mission for systematic collections, and the relevant catalogue path.

Tip

The CCM data collections can also be accessed using CCM-specific metadata parameters.

The [Catalogue and search attributes](#catalogue-and-search-attributes) section explains the specific attributes and the relevant allowable values that can be utilized in data searches via the OData API and the Copernicus Browser.

For further guidance on how to use OData and the Browser, kindly refer to the [OData](../../APIs/OData.html) and [About the Browser](../../Applications/Browser.html) pages.

# Copernicus DEM

The Copernicus DEM is a Digital Surface Model (DSM) that represents the surface of the Earth including buildings, infrastructure and vegetation. The Copernicus DEM is provided in 3 different instances: EEA-10, GLO-30 and GLO-90.

## Copernicus DEM EEA-10

The Copernicus DEM EEA-10 offers coverage on Europe at a resolution of 10 metres. Access is limited to eligible CCM User Categories and requires an application. For application process please visit [How to access COP-DEM 10m?](https://documentation.dataspace.copernicus.eu/FAQ.html#how-to-access-COP-DEM-10m) and proceed accordingly.

| Dataset | CCM native product type | productType |
| --- | --- | --- |
| COP-DEM\_EEA-10-DGED | SAR\_DGE\_10 | SAR\_DGE\_10\_9319 |
| COP-DEM\_EEA-10-INSP | SAR\_INS\_10 | SAR\_INS\_10\_52C5 |

Once access is granted, the Copernicus DEM EEA-10 can be downloaded from [OData](https://documentation.dataspace.copernicus.eu/APIs/OData.html) or from the [Copernicus Browser](https://browser.dataspace.copernicus.eu/). For details please see the [Copernicus DEM subtitle](https://documentation.dataspace.copernicus.eu/Data/Others/CCM.html#copernicus-dem-1) at the bottom of this page.

For more information on Copernicus DEM, please visit the [Copernicus DEM - Global and European Digital Elevation Model](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM) page.

## Copernicus DEM GLO-30 and Copernicus DEM GLO-90

The Copernicus DEM GLO-30 offers global coverage at a resolution of 30 metres.

| Dataset | CCM native product type | productType |
| --- | --- | --- |
| COP-DEM\_GLO-30-DGED | SAR\_DGE\_30 | SAR\_DGE\_30\_A4AD |
| COP-DEM\_GLO-30-DTED | SAR\_DTE\_30 | SAR\_DTE\_30\_615C |

\
 The Copernicus DEM GLO-90 offers global coverage at a resolution of 90 metres.

| Dataset | CCM native product type | productType |
| --- | --- | --- |
| COP-DEM\_GLO-90-DGED | SAR\_DGE\_90 | SAR\_DGE\_90\_A407 |
| COP-DEM\_GLO-90-DTED | SAR\_DTE\_90 | SAR\_DTE\_90\_61F6 |

All CDSE users that are registered for CCM data (i.e. [How to register to access Copernicus Contributing Missions data](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/ccm-how-to-register)) can freely access the 30m and 90m resolution instances of the Copernicus DEM.

The Copernicus DEM GLO-30 or Copernicus DEM GLO-90 can be downloaded from [OData](https://documentation.dataspace.copernicus.eu/APIs/OData.html) or from the [Copernicus Browser](https://browser.dataspace.copernicus.eu/). For details please see the [Copernicus DEM subtitle](https://documentation.dataspace.copernicus.eu/Data/Others/CCM.html#copernicus-dem-1) at the bottom of this page.

For more information on Copernicus DEM, please visit the [Copernicus DEM - Global and European Digital Elevation Model](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM) page.

# Optical missions

## GeoEye-1

#### Overview

GeoEye-1, launched in 2008, is a high-resolution Earth observation satellite operated by Maxar Technologies, distributor for Europe is EUSI. This satellite is equipped with a multispectral imaging system capable of capturing images in both panchromatic and multispectral modes. The panchromatic sensor delivers a ground resolution of 0.41 meters, while the multispectral sensor provides 1.65-meter resolution across four spectral bands: blue, green, red, and near-infrared. GeoEye-1 can collect imagery over 350,000 square kilometers of Earth surface’s each day, making it ideal for large-scale mapping and surveillance applications. It operates in a sun-synchronous orbit at an altitude of 681 kilometers, ensuring consistent lighting conditions for imaging. GeoEye-1’s high spatial resolution and large area coverage capabilities have made it a valuable asset for applications ranging from agriculture and forestry to urban planning and disaster response. For detailed specifications, visit the [Maxar website](https://www.maxar.com) and download the [GeoEye-1 datasheet](https://resources.maxar.com/data-sheets/geoeye-1).

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| GIS\_MS4\_OR | Unpacked | IAD (Immediately available data) | /eodata/CCM/VHR\_IMAGE\_2015/GIS\_MS4\_OR\*/ |
|  |  | /eodata/CCM/VHR\_IMAGE\_2021/GIS\_MS4\_OR\*/ |
| GIS\_MS4\_SO | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_2015/GIS\_MS4\_SO\*/ |
|  |  | /eodata/CCM/VHR\_IMAGE\_2021/GIS\_MS4\_SO\*/ |
| GIS\_PM4\_OR | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_2015/GIS\_PM4\_OR\*/ |
|  |  | /eodata/CCM/VHR\_IMAGE\_2021/GIS\_PM4\_OR\*/ |
| GIS\_PM4\_SO | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_2015/GIS\_PM4\_SO\*/ |
|  |  | /eodata/CCM/VHR\_IMAGE\_2021/GIS\_ PM4\_SO\*/ |

## GeoSat-1

#### Overview

Originally launched as Deimos-1 in 2009, Geosat-1 is a medium-resolution Earth observation satellite designed for wide-area monitoring. It carries a multispectral imager with a spatial resolution of 22 meters and a swath width of 600 kilometers, allowing for extensive area coverage in a single pass. The satellite captures imagery in three spectral bands: green, red, and near-infrared, which are particularly useful for applications such as vegetation monitoring, land use classification, and environmental management. Operating in a sun-synchronous orbit at an altitude of 686 kilometers, Geosat-1 revisits the same location every two to three days, providing regular updates that are crucial for time-sensitive monitoring tasks. The satellite’s ability to cover vast areas quickly makes it an important tool for large-scale agricultural assessments and natural resource management. Further details about the mission can be found on the [GEOSAT website](https://www.geosat.space/).

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| SL6\_22P\_1R | Unpacked | IAD (Immediately available data) | /eodata/CCM/DWH\_MG2\_CORE\_09/SL6\_22P\_1R\* |
|  |  | /eodata/CCM/EUR\_HR2\_MULTITEMP/SL6\_22P\_1R\* |
| SL6\_22P\_1T | Unpacked | IAD | /eodata/CCM/DWH\_MG2\_CORE\_09/SL6\_22P\_1T\* |
|  |  | /eodata/CCM/EUR\_HR2\_MULTITEMP/SL6\_22P\_1T\* |
| SL6\_22S\_1R | Unpacked | IAD | /eodata/CCM/DWH\_MG2\_CORE\_09/SL6\_22S\_1R\* |
|  |  | /eodata/CCM/EUR\_HR2\_MULTITEMP/SL6\_22S\_1R\* |
| SL6\_22S\_1T | Unpacked | IAD | /eodata/CCM/DWH\_MG2\_CORE\_09/SL6\_22S\_1T\* |
|  |  | /eodata/CCM/EUR\_HR2\_MULTITEMP/SL6\_22S\_1T\* |

## GeoSat-2

#### Overview

Launched in 2014, Geosat-2 (formerly known as Deimos-2) is a high-resolution satellite designed for detailed Earth observation tasks. It carries an advanced multispectral imager capable of capturing sub-meter resolution images, with a panchromatic resolution of 0.75 meters and a multispectral resolution of 3 meters. Geosat-2 operates in four spectral bands: blue, green, red, and near-infrared, enabling detailed analysis of land cover and vegetation health. The satellite has a swath width of 12 kilometers, which, combined with its high resolution, allows it to cover up to 150,000 square kilometers per day with a revisit time of two days globally. Geosat-2’s agile platform enables it to perform precise targeting and rapid response imaging, making it suitable for applications such as urban planning, disaster management, and environmental monitoring. For comprehensive technical details, download the [GEOSAT-2 Imagery User Guide](https://earth.esa.int/eogateway/documents/20142/37627/GEOSAT-2-Imagery-User-Guide.pdf) and visit the [GEOSAT website](https://www.geosat.space/).

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| HRS\_MS4\_1B | Unpacked | IAD (Immediately available data) | /eodata/CCM/VHR\_IMAGE\_20nn/HRS\_MS4\_1B\* |
| HRS\_MS4\_1C | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/HRS\_MS4\_1C\* |
| HRS\_PM4\_1B | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/HRS\_PM4\_1B\* |
| HRS\_PM4\_1C | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/HRS\_PM4\_1C\* |

## Kompsat 3-3A

#### Overview

KOMPSAT-3 and KOMPSAT-3A (Korean Multi-purpose Satellites) are Earth observation satellites operated by the Korea Aerospace Research Institute (KARI). KOMPSAT-3, launched in 2012, is equipped with a panchromatic camera with a ground resolution of 0.7 meters and a multispectral imager with a resolution of 2.8 meters, capturing images in red, green, blue, and near-infrared bands. It supports various applications, including urban planning, agricultural monitoring, and environmental management. KOMPSAT-3A, launched in 2015, enhances the capabilities of KOMPSAT-3, offering a higher panchromatic resolution of 0.55 meters and a multispectral resolution of 2.2 meters. It also carries an infrared sensor for nighttime observation, enabling thermal imaging. The addition of the infrared sensor expands its use to areas such as disaster monitoring, land surface temperature mapping, and resource exploration. Both satellites operate in sun-synchronous orbits, ensuring consistent revisit times for regular monitoring of specific areas. The data provided by these missions play a critical role in detailed analysis and mapping tasks, supporting a wide range of civilian and governmental applications.\
KOMPSAT is owned by the Korean government. For more details of the mission, visit the website of [SI Imaging Services (SIIS)](https://www.si-imaging.com/page/21_01_2).

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| AIS\_MSP\_1R | Unpacked | IAD (Immediately available data) | /eodata/CCM/VHR\_IMAGE\_20nn/AIS\_MSP\_1G\* |
| AIS\_MSP\_1G | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/AIS\_MSP\_1G\* |

## PlanetScope

#### Overview

PlanetScope is a satellite constellation operated by Planet, consisting of hundreds of small satellites known as Doves. Launched in multiple batches from 2014 onwards, these satellites are designed to provide high-resolution, near-daily imagery of the Earth’s entire landmass. Each Dove satellite carries an optical imaging system that captures imagery at a resolution of 3 to 5 meters across four spectral bands: red, green, blue, and near-infrared. The PlanetScope constellation operates in sun-synchronous orbits, ensuring consistent imaging conditions and enabling regular revisits to the same location. The high frequency of revisits makes PlanetScope ideal for monitoring dynamic environments, such as agricultural fields, forests, and urban areas. The constellation’s “always-on” capability eliminates the need for tasking requests, providing users with continuous and up-to-date imagery. This unique capability supports a wide range of applications, including crop health monitoring, disaster response, and land use planning. For detailed specifications, refer to the [Combined Imagery Product Specification](https://assets.planet.com/docs/Planet_Combined_Imagery_Product_Specs_letter_screen.pdf) available on the [Planet](https://www.planet.com/) website.

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| DOV\_MS\_L1A | Unpacked | IAD (Immediately available data) | /eodata/CCM/VHR\_IMAGE\_2018/DOV\_MS\_L1A\* |
| DOV\_MS\_L3A | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_2018/DOV\_MS\_L3A\* |

## Pleiades

#### Overview

The Pléiades constellation, consisting of Pléiades 1A and 1B, was launched in 2011 and 2012, respectively, and is operated by Airbus Defence and Space. These high-resolution satellites capture images with a panchromatic resolution of 0.5 meters and a multispectral resolution of 2 meters, covering blue, green, red, and near-infrared bands. Operating in the same orbit as the SPOT 6 and SPOT 7 satellites, Pléiades 1A and 1B provide a daily revisit capability, making them well-suited for applications such as detailed cartography, precision agriculture, forestry management, and disaster response. The satellites’ agility allows for rapid tasking and collection of images with high geometric accuracy. Pléiades imagery supports a wide range of uses, from mapping and land management to monitoring environmental changes and urban development. For more detailed information, download the [Pléiades imagery user guide](https://www.intelligence-airbusds.com/automne/api/docs/v1.0/document/download/ZG9jdXRoZXF1ZS1kb2N1bWVudC01NTY0Mw==/ZG9jdXRoZXF1ZS1maWxlLTU1NjQy/airbus-pleiades-imagery-user-guide-15042021.pdf) and visit the relevant section at [Airbus website](https://www.intelligence-airbusds.com/imagery/constellation/pleiades/).

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| PHR\_BUN\_1A | Unpacked | IAD (Immediately available data) | /eodata/CCM/VHR\_IMAGE\_20nn/PHR\_BUN\_1A\* |
|  |  | /eodata/CCM/DWH\_MG2b\_CORE\_03/PHR\_BUN\_1A\* |
| PHR\_BUN\_\_3 | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/PHR\_BUN\_\_3\* |
|  |  | /eodata/CCM/DWH\_MG2b\_CORE\_03/PHR\_BUN\_\_3\* |
| PHR\_MS\_\_2A | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/PHR\_MS\_\_2A\* |
|  |  | /eodata/CCM/DWH\_MG2b\_CORE\_03/PHR\_MS\_\_2A\* |
| PHR\_MS\_\_\_3 | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/PHR\_MS\_\_\_3\* |
|  |  | /eodata/CCM/DWH\_MG2b\_CORE\_03/PHR\_MS\_\_\_3\* |

## Pleiades Neo

#### Overview

Pléiades Neo is Airbus next-generation constellation, launched in 2021, providing ultra-high-resolution Earth imagery with a resolution of 0.3 meters. The constellation consists of two identical satellites phased 180° apart in the same orbit, ensuring high frequency revisit capabilities over any point on Earth. Pléiades Neo’s advanced optics and on-board processing systems enable the capture of highly detailed imagery with a swath width of 14 kilometers. The satellites are equipped with smart tasking capabilities, allowing them to quickly respond to urgent imaging requests and cover large areas efficiently. This makes Pléiades Neo particularly valuable for monitoring sensitive sites, managing natural disasters, and conducting large-scale mapping projects. The constellation is designed to guarantee continuity with the original Pléiades mission while providing enhanced performance to meet the evolving needs of Earth observation users. For comprehensive technical details, visit the [Airbus](https://www.intelligence-airbusds.com/imagery/constellation/pleiades-neo/) website or the specific [Pléiades Neo pages](https://www.airbus.com/en/space/earth-observation/earth-observation-portfolio/pleiades-neo)

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| PNE\_MS2\_\_3 | Unpacked | IAD (Immediately available data) | /eodata/CCM/VHR\_IMAGE\_2024/PNE\_MS2\_\_3\* |

## Resourcesat 1-2

#### Overview

The Resourcesat series, developed by the Indian Space Research Organisation (ISRO), consists of two satellites: Resourcesat-1 (launched in 2003) and Resourcesat-2 (launched in 2011). These satellites are equipped with three main sensors: the Linear Imaging Self-Scanning Sensor (LISS-IV), which provides 5.8-meter resolution multispectral imagery; LISS-III, which captures imagery at 23.5-meter resolution; and the Advanced Wide Field Sensor (AWiFS), offering 56-meter resolution with a wide swath of 740 kilometers. These sensors operate in multiple spectral bands, including green, red, near-infrared, and shortwave infrared, enabling comprehensive monitoring of land and water resources. The satellites operate in sun-synchronous orbits, allowing for regular and consistent observations that are crucial for long-term environmental monitoring and agricultural assessments. For more detailed technical information, consult the key parameters of the [IRS-R2 sensors](https://www.euromap.de/docs/doc_007.html). Visit the [ISRO website](https://www.isro.gov.in/RESOURCESAT_2.html) for an overview of the mission.

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| AWF\_XA\_\_1O | Unpacked | IAD (Immediately available data) | /eodata/CCM/DWH\_MG2b\_CORE\_30/AWF\_XA\_\_1O\* |
|  |  | /eodata/CCM/MR\_IMAGE\_2015/AWF\_XA\_\_1O\* |
|  |  | /eodata/CCM/HR\_IMAGE\_2015/AWF\_XA\_\_1O\* |
|  |  | /eodata/CCM/DWH\_MG2\_CORE\_01/AWF\_XA\_\_1O\* |
|  |  | /eodata/CCM/DWH\_MG2-3\_CORE\_08/AWF\_XA\_\_1O\* |
| AWF\_XA\_\_3O | Unpacked | IAD | /eodata/CCM/DWH\_MG2b\_CORE\_30/AWF\_XA\_\_3O\* |
|  |  | /eodata/CCM/MR\_IMAGE\_2015/AWF\_XA\_\_3O\* |
|  |  | /eodata/CCM/HR\_IMAGE\_2015/AWF\_XA\_\_3O\* |
|  |  | /eodata/CCM/DWH\_MG2\_CORE\_01/AWF\_XA\_\_3O\* |
|  |  | /eodata/CCM/DWH\_MG2-3\_CORE\_08/AWF\_XA\_\_3O\* |
| AWF\_XB\_\_1O | Unpacked | IAD | /eodata/CCM/DWH\_MG2b\_CORE\_30/AWF\_XB\_\_1O\* |
|  |  | /eodata/CCM/MR\_IMAGE\_2015/AWF\_XB\_\_1O\* |
|  |  | /eodata/CCM/HR\_IMAGE\_2015/AWF\_XB\_\_1O\* |
|  |  | /eodata/CCM/DWH\_MG2\_CORE\_01/AWF\_XB\_\_1O\* |
|  |  | /eodata/CCM/DWH\_MG2-3\_CORE\_08/AWF\_XB\_\_1O\* |
| AWF\_XB\_\_3O | Unpacked | IAD | /eodata/CCM/DWH\_MG2b\_CORE\_30/AWF\_XB\_\_3O\* |
|  |  | /eodata/CCM/MR\_IMAGE\_2015/AWF\_XB\_\_3O\* |
|  |  | /eodata/CCM/HR\_IMAGE\_2015/AWF\_XB\_\_3O\* |
|  |  | /eodata/CCM/DWH\_MG2\_CORE\_01/AWF\_XB\_\_3O\* |
|  |  | /eodata/CCM/DWH\_MG2-3\_CORE\_08/AWF\_XB\_\_3O\* |
| LI3\_X\_\_\_1O | Unpacked | IAD | /eodata/CCM/DWH\_MG2b\_CORE\_30/LI3\_X\_\_\_1O\* |
|  |  | /eodata/CCM/MR\_IMAGE\_2015/LI3\_X\_\_\_1O\* |
|  |  | /eodata/CCM/HR\_IMAGE\_2015/LI3\_X\_\_\_1O\* |
|  |  | /eodata/CCM/DWH\_MG2\_CORE\_01/LI3\_X\_\_\_1O\* |
|  |  | /eodata/CCM/DWH\_MG2-3\_CORE\_08/LI3\_X\_\_\_1O\* |
| LI3\_X\_\_\_3O | Unpacked | IAD | /eodata/CCM/DWH\_MG2b\_CORE\_30/LI3\_X\_\_\_3O\* |
|  |  | /eodata/CCM/MR\_IMAGE\_2015/LI3\_X\_\_\_3O\* |
|  |  | /eodata/CCM/HR\_IMAGE\_2015/LI3\_X\_\_\_3O\* |
|  |  | /eodata/CCM/DWH\_MG2\_CORE\_01/LI3\_X\_\_\_3O\* |
|  |  | /eodata/CCM/DWH\_MG2\_CORE\_02/LI3\_X\_\_\_3O\* |
| AWF\_XA\_\_3T | Unpacked | IAD | /eodata/CCM/DWH\_MG2b\_CORE\_30/AWF\_XA\_\_3T\* |
|  |  | /eodata/CCM/MR\_IMAGE\_2015/AWF\_XA\_\_3T\* |
|  |  | /eodata/CCM/HR\_IMAGE\_2015/AWF\_XA\_\_3T\* |
|  |  | /eodata/CCM/DWH\_MG2\_CORE\_01/AWF\_XA\_\_3T\* |
|  |  | /eodata/CCM/DWH\_MG2-3\_CORE\_08/AWF\_XA\_\_3T\* |
| AWF\_XB\_\_3T | Unpacked | IAD | /eodata/CCM/DWH\_MG2b\_CORE\_30/AWF\_XB\_\_3T\* |
|  |  | /eodata/CCM/MR\_IMAGE\_2015/AWF\_XB\_\_3T\* |
|  |  | /eodata/CCM/HR\_IMAGE\_2015/AWF\_XB\_\_3T\* |
|  |  | /eodata/CCM/DWH\_MG2\_CORE\_01/AWF\_XB\_\_3T\* |
|  |  | /eodata/CCM/DWH\_MG2-3\_CORE\_08/AWF\_XB\_\_3T\* |
| LI3\_X\_\_\_3T | Unpacked | IAD | /eodata/CCM/DWH\_MG2b\_CORE\_30/LI3\_X\_\_\_3T\* |
|  |  | /eodata/CCM/MR\_IMAGE\_2015/LI3\_X\_\_\_3T\* |
|  |  | /eodata/CCM/HR\_IMAGE\_2015/LI3\_X\_\_\_3T\* |
|  |  | //eodata/CCM/DWH\_MG2\_CORE\_01/LI3\_X\_\_\_3T\* |
|  |  | /eodata/CCM/DWH\_MG2-3\_CORE\_08/LI3\_X\_\_\_3T\* |

## Spot 6-7

#### Overview

SPOT 6 and SPOT 7, launched in 2012 and 2014 respectively, are high-resolution Earth observation satellites operated by Airbus Defence and Space. These twin satellites provide 1.5-meter resolution imagery in panchromatic mode and 6-meter resolution in multispectral mode, with a swath width of 60 kilometers. The satellites are designed for wide-area monitoring and are particularly effective for applications such as agriculture, forestry, land management, and mapping. SPOT 6/7 operate in the same orbit as the Pléiades constellation, enabling complementary use of high-resolution and very-high-resolution data. This orbital synergy allows for daily revisit capabilities, making SPOT imagery highly valuable for time-sensitive monitoring tasks. The satellites’ high geometric accuracy and large-area coverage make them ideal for creating detailed land cover maps and large-scale mosaics. For more information, download the [SPOT User Guide](https://storage.googleapis.com/p-oaf-ibe-back-00e-strapi-uploads/SPOT_User_Guide_2021_09_low2_d145a2a31b/SPOT_User_Guide_2021_09_low2_d145a2a31b.pdf) and visit the [Airbus website](https://www.intelligence-airbusds.com/imagery/constellation/spot/).

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| NAO\_BUN\_\_3 | Unpacked | IAD (Immediately available data) | /eodata/CCM/VHR\_IMAGE\_20nn/NAO\_BUN\_\_3\* |
|  |  | /eodata/CCM/DWH\_MG2b\_CORE\_03/NAO\_BUN\_\_3\* |
| NAO\_BUN\_1A | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/NAO\_BUN\_1A\* |
|  |  | /eodata/CCM/DWH\_MG2b\_CORE\_03/NAO\_BUN\_1A\* |
| NAO\_MS\_\_\_3 | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/NAO\_MS\_\_\_3\* |
|  |  | /eodata/CCM/DWH\_MG2b\_CORE\_03/NAO\_MS\_\_\_3\* |
| NAO\_MS\_\_1A | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/NAO\_MS\_\_1A\* |
|  |  | /eodata/CCM/DWH\_MG2b\_CORE\_03/NAO\_MS\_\_1A\* |
| NAO\_MS4\_\_3 | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/NAO\_MS4\_\_3\* |
|  |  | /eodata/CCM/DWH\_MG2b\_CORE\_03/NAO\_MS4\_\_3\* |
| NAO\_MS4\_2A | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/NAO\_MS4\_2A\* |
|  |  | /eodata/CCM/DWH\_MG2b\_CORE\_03/NAO\_MS4\_2A\* |
| NAO\_PMS\_\_3 | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/NAO\_PMS\_\_3\* |
|  |  | /eodata/CCM/DWH\_MG2b\_CORE\_03/NAO\_PMS\_\_3\* |

## Vision-1

#### Overview

Vision-1, launched by Airbus in 2019, is a sub-meter resolution Earth observation satellite that delivers imagery across five optical bands: panchromatic, blue, green, red, and near-infrared. With a ground resolution of 0.87 meters in panchromatic mode and 3.48 meters in multispectral mode, Vision-1 is well-suited for high-precision monitoring applications. The satellite operates in a sun-synchronous orbit, ensuring consistent imaging conditions with daily revisit capabilities. Vision-1’s agility and high-resolution imaging capabilities make it an ideal complement to the SPOT and Pléiades satellites, supporting various applications such as urban monitoring, infrastructure management, and environmental monitoring. The satellite’s advanced imaging system allows for rapid response to tasking requests, providing timely data that is crucial for decision-making in dynamic situations. For more technical details, visit the Airbus dedicated page [Vision-1](https://intelligence.airbus.com/imagery/our-optical-and-radar-satellite-imagery/vision-1/).

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| S14\_MS4\_2A | Unpacked | IAD (Immediately available data) | /eodata/CCM/VHR\_IMAGE\_2021/S14\_MS4\_2A\* |
| S14\_MS4\_\_3 | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_2021/S14\_MS4\_\_3\* |

## WorldView 2-3

#### Overview

WorldView-2 and WorldView-3, launched in 2009 and 2014 respectively, are high-capacity Earth observation satellites operated by Maxar Technologies with data distributed in Europe by EUSI. WorldView-2 captures imagery with a panchromatic resolution of 0.46 meters and an 8-band multispectral resolution of 1.85 meters, covering coastal, yellow, red, red edge, and near-infrared bands in addition to the traditional RGB bands. WorldView-3 improves upon this with a panchromatic resolution of 0.31 meters and a 16-band multispectral resolution of 1.24 meters, including additional shortwave infrared (SWIR) and CAVIS (Cloud, Aerosol, Water Vapor, Ice, and Snow) bands. These capabilities allow for detailed analysis of a wide range of environmental and man-made features, supporting applications such as urban planning, agriculture, and disaster response. WorldView-3’s ability to capture data in SWIR bands makes it particularly useful for material identification and geological surveys. Both satellites operate in sun-synchronous orbits, providing daily revisit capabilities. For more information visit the [Maxar website](https://www.maxar.com/constellation) for an overview of the WorldView Series or access the specific missions datasheets at [WorldView-2](https://resources.maxar.com/data-sheets/worldview-2) and [WorldView-3](https://resources.maxar.com/data-sheets/worldview-3).

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| WV1\_MS4\_OR | Unpacked | IAD (Immediately available data) | /eodata/CCM/VHR\_IMAGE\_20nn/WV1\_MS4\_OR\* |
|  |  | /eodata/CCM/VHR1-2\_Urban\_Atlas\_2012/WV1\_MS4\_OR\* |
| WV1\_MS4\_SO | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/WV1\_MS4\_SO\* |
|  |  | /eodata/CCM/VHR1-2\_Urban\_Atlas\_2012/WV1\_MS4\_SO\* |
| WV1\_PM4\_OR | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/WV1\_PM4\_OR\* |
|  |  | /eodata/CCM/VHR1-2\_Urban\_Atlas\_2012/WV1\_PM4\_OR\* |
| WV1\_PM4\_SO | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/WV1\_PM4\_SO\* |
|  |  | /eodata/CCM/VHR1-2\_Urban\_Atlas\_2012/WV1\_PM4\_SO\* |
| WV1\_PM8\_SO | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/WV1\_PM8\_SO\* |
|  |  | /eodata/CCM/VHR1-2\_Urban\_Atlas\_2012/WV1\_PM8\_SO\* |
| WV3\_MS4\_OR | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/WV3\_MS4\_OR\* |
|  |  | /eodata/CCM/VHR1-2\_Urban\_Atlas\_2012/WV3\_MS4\_OR\* |
| WV3\_MS4\_SO | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/WV3\_MS4\_SO\* |
|  |  | /eodata/CCM/VHR1-2\_Urban\_Atlas\_2012/WV3\_MS4\_SO\* |
| WV3\_PM4\_OR | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/WV3\_PM4\_OR\* |
|  |  | /eodata/CCM/VHR1-2\_Urban\_Atlas\_2012/WV3\_PM4\_OR\* |
| WV3\_PM4\_SO | Unpacked | IAD | /eodata/CCM/VHR\_IMAGE\_20nn/WV3\_PM4\_SO\* |
|  |  | /eodata/CCM/VHR1-2\_Urban\_Atlas\_2012/WV3\_PM4\_SO\* |

# Radar missions

## Cosmo Skymed

#### Overview

COSMO-SkyMed is a constellation of four X-band synthetic aperture radar (SAR) satellites, launched between 2007 and 2010, and operated by the Italian Space Agency (ASI) and the Italian Ministry of Defense. Designed to provide high-resolution radar imagery with a ground resolution of up to 1 meter, COSMO-SkyMed is capable of acquiring data regardless of weather conditions, day or night. The constellation’s short revisit times-ranging from a few hours to a couple of days-make it highly effective for applications such as emergency response, maritime surveillance, and environmental monitoring. COSMO-SkyMed’s SAR sensors operate in multiple modes, including spotlight, stripmap, and scanSAR, allowing for flexible imaging configurations that can be tailored to specific mission requirements. The constellation supports both civilian and defense applications, offering valuable data for managing ice monitoring, natural disasters and infrastructure monitoring. For more detailed information, visit the COSMO-SkyMed mission and products description at [e-GEOS](http://www.e-geos.it/) website and more specifically at [Cosmo-SkyMed](https://www.asi.it/en/earth-science/cosmo-skymed/) web page.

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| SAR\_HIM\_1B | Unpacked | IAD (Immediately available data) | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_HIM\_1B\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_HIM\_1B\* |
| SAR\_HIM\_1C | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_HIM\_1C\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_HIM\_1C\* |
| SAR\_HIM\_AB | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_HIM\_AB\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_HIM\_AB\* |
| SAR\_SCH\_1B | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SCH\_1B\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SCH\_1B\* |
| SAR\_SCH\_1C | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SCH\_1C\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SCH\_1C\* |
| SAR\_SCH\_AB | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SCH\_AB\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SCH\_AB\* |
| SAR\_SCW\_1B | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SCW\_1B\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SCW\_1B\* |
| SAR\_SCW\_1C | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SCW\_1C\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SCW\_1C\* |
| SAR\_SCW\_1D | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SCW\_1D\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SCW\_1D\* |
| SAR\_SCW\_AB | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SCW\_AB\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SCW\_AB\* |
| SAR\_SPP\_1C | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SPP\_1C\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SPP\_1C\* |

## Iceye

#### Overview

ICEYE is a pioneering small satellite constellation operator, providing synthetic aperture radar (SAR) imagery with rapid revisit times and global coverage. The constellation, which began launching in 2018, consists of multiple small satellites equipped with high-frequency X-band SAR sensors capable of imaging at resolutions down to 0.5 meters. ICEYE’s Dwell Fine mode enhances image clarity by extending the radar illumination time over a target area, making it ideal for applications requiring detailed analysis, such as infrastructure monitoring and disaster assessment. The constellation’s agile design and multiple revisit capabilities-up to several times per day-enable near real-time monitoring of dynamic events, including ice monitoring, floods, forest fires, and urban development. ICEYE’s small satellites are designed for fast deployment and can be quickly added to the constellation, ensuring that users receive the most current and reliable data. For more information and detailed product specifications, visit the [ICEYE product documentation portal](https://iceye-ltd.github.io/product-documentation/5.0/).

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| SAR\_SC\_\_GR | Unpacked | IAD (Immediately available data) | /eodata/SAR\_SEA\_ICE/SAR\_SC\_\_GR\* |

## PAZ

#### Overview

PAZ is an X-band synthetic aperture radar (SAR) satellite launched in 2018 as part of a public-private partnership between Hisdesat and Airbus Defence and Space. The satellite is capable of capturing up to 100 images daily, covering more than 300,000 square kilometers with a resolution of up to 25 centimeters in high-resolution modes. PAZ operates in multiple imaging modes, including spotlight, stripmap, and scanSAR, offering flexibility in data acquisition for different applications. The satellite’s SAR capabilities allow for all-weather, day-and-night imaging, making it particularly valuable for maritime surveillance, border control, emergency response and ice monitoring. PAZ also carries an Automatic Identification System (AIS) for tracking ship movements, enhancing its utility for monitoring maritime traffic and ensuring security in coastal areas. For detailed technical information, visit the [Hisdesat website](https://www.hisdesat.es/en/paz/).

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| SAR\_SC\_GEC | Unpacked | IAD (Immediately available data) | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SC\_GEC\* |
| SAR\_SC\_MGD | Unpacked | IAD | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SC\_MGD\* |
| SAR\_SM\_EEC | Unpacked | IAD | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SM\_EEC\* |
| SAR\_SM\_MGD | Unpacked | IAD | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SM\_MGD\* |
| SAR\_WS\_GEC | Unpacked | IAD | /eodata/CCM/SAR\_SEA\_ICE/SAR\_WS\_GEC\* |

## Radarsat-2

#### Overview

RADARSAT-2 is a synthetic aperture radar (SAR) satellite launched in 2007, operated by MDA in collaboration with the Canadian Space Agency (CSA). The satellite provides all-weather, day-and-night imaging capabilities with resolutions as fine as 1 meter in spotlight mode. RADARSAT-2 operates in a variety of imaging modes, including standard, fine, wide, and ultrafine, allowing for customizable data collection depending on user needs. The satellite’s high-resolution imaging capabilities make it suitable for a wide range of applications, including environmental monitoring, resource management, disaster response, maritime surveillance and ice monitoring. RADARSAT-2’s polarimetric imaging capability, which allows for the differentiation of various surface types, is particularly useful for monitoring changes in the environment, such as deforestation, ice movement, and oil spills. For more information and detailed product specifications, visit the [Canadian Space Agency website.](https://www.asc-csa.gc.ca/eng/satellites/radarsat2/)

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| SAR\_SN\_SCN | Unpacked | IAD (Immediately available data) | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SN\_SCN\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SN\_SCN\* |
| SAR\_SN\_SGF | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SN\_SGF\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SN\_SGF\* |
| SAR\_SW\_SCW | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SW\_SCW\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SW\_SCW\* |
| SAR\_SW\_SGF | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SW\_SGF\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SW\_SGF\* |
| SAR\_Wx\_SGF | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_Wx\_SGF\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_Wx\_SGF\* |

## TerraSar-X

#### Overview

TerraSAR-X, launched in 2007, is an X-band synthetic aperture radar (SAR) satellite operated by Airbus Defence and Space. The satellite is capable of delivering high-resolution radar imagery with a ground resolution of up to 1 meter in spotlight mode and 3 meters in stripmap mode. TerraSAR-X’s radar system operates at a frequency of 9.65 GHz, enabling it to capture detailed images of the Earth’s surface regardless of weather conditions or time of day. The satellite’s multiple imaging modes allow for versatile data acquisition, making it suitable for a wide range of applications, including maritime surveillance, urban mapping, and environmental monitoring. TerraSAR-X’s ability to detect subtle changes in the Earth’s surface over time is particularly valuable for ice monitoring, tracking natural disasters, and infrastructure monitoring. For more technical details and imagery samples, visit the [Airbus website](https://www.intelligence-airbusds.com/imagery/constellation/radar-constellation/).

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| SAR\_SC\_GEC | Unpacked | IAD (Immediately available data) | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SC\_GEC\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SC\_GEC\* |
| SAR\_SC\_MGD | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SC\_MGD\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SC\_MGD\* |
| SAR\_SC\_SSC | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_SC\_SSC\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_SC\_SSC\* |
| SAR\_WS\_EEC | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_WS\_EEC\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_WS\_EEC\* |
| SAR\_WS\_GEC | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_WS\_GEC\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_WS\_GEC\* |
| SAR\_WS\_MGD | Unpacked | IAD | /eodata/CCM/DWH\_MG1\_CORE\_11/SAR\_WS\_MGD\* |
|  |  | /eodata/CCM/SAR\_SEA\_ICE/SAR\_WS\_MGD |

# Other contributing missions

There are other few product types coming from different missions that contributed very marginally to some old datasets. Hereinafter a very short description with a single table summarizing the product types provided by these missions.

## ALOS-1

#### Overview

The ALOS-1 mission was a Japanese Earth-imaging satellite from the Japan Aerospace Exploration Agency (JAXA) that launched on 24 January 2006 and completed its operational phase on 12 May 2011 due to a power anomaly. It carried three instruments (2 optical and one SAR).

## QuickBird

#### Overview

QuickBird-2 was an Earth-imaging satellite of Maxar which launched in October 2001 and ceased operations in 2015. ESA has an agreement with European Space Imaging (EUSI) to distribute data products from the mission. The satellite collected panchromatic imagery at 61 centimeter resolution and multispectral imagery at 2.44 to 1.63-metre.

## Formosat-2

#### Overview

Formosat-2 was an earth image satellite of Taiwan Space Agency, operated until August 2016 when it was dismissed. Its data for Copernicus, 2 meters panchromatic and 8 meters multispectral, has been processed and distributed by Airbus.

##### Offered Data

| Product Type | File Description | Data Access Type | Catalogue |
| --- | --- | --- | --- |
| AV2\_OBS\_3A (ALOS) | Unpacked | IAD (Immediately available data) | /eodata/CCM/DAP\_MG2b\_01/AV2\_OBS\_3A\* |
|  |  | /eodata/CCM/DAP\_MG2b\_02/AV2\_OBS\_3A\* |
| PSM\_OB1\_3A (ALOS) | Unpacked | IAD | /eodata/CCM/ DAP\_MG2b\_01/PSM\_OB1\_3A\* |
|  |  | /eodata/CCM/ DAP\_MG2b\_02/PSM\_OB1\_3A\* |
| BGI\_PM4\_SO (QuickBird) | Unpacked | IAD | /eodata/CCM/ DAP\_MG2b\_01/BGI\_PM4\_SO\* |
| RSI\_FUS\_\_3 (Formosat) | Unpacked | IAD | /eodata/CCM/ DAP\_MG2b\_01/RSI\_FUS\_\_3\* |
| A3D\_DEM\_18 (Delivered by Airbus) | Unpacked | IAD | /eodata/CCM/ DEM\_VHR\_2018/A3D\_DEM\_18\* |

# Emerging CCMs

The European Emerging Contributing Missions are commercial satellite missions aiming to provide Earth Observation data to the Copernicus program complementing to Sentinel observations and established Data Providers contributions to fulfil the data needs of the Copernicus Services.

Although Copernicus is hugely successful, the aim of bringing emerging European New Space companies into Copernicus is to help keep the programme ahead of the game in the rapidly changing sector of observing Earth from space.

Once the companies have their missions in orbit, the data will complement that of the Sentinel missions by providing information about changing land, oceans and atmosphere.

As of now, 9 European emerging Copernicus Contributing Missions are under contract with ESA to supply multispectral and hyperspectral images, thermal infrared and atmospheric composition data.

# Catalogue and search attributes

The CCM data collections can also be accessed using CCM-specific metadata parameters.

This section explains the specific attributes and the relevant allowable values that can be utilized in data searches via the OData API and the Copernicus Browser.

For further guidance on how to use OData and the Browser, kindly refer to the [OData](../../APIs/OData.html) and [About the Browser](../../Applications/Browser.html) pages.

## Examples of OData queries

Below are some (not exhaustive) examples of OData queries that you can use and modify according to your needs.

List of acceptable expand attribute names for CCM:

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Attributes(CCM)`](https://catalogue.dataspace.copernicus.eu/odata/v1/Attributes(CCM))

To search the entire CCM collection:

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27CCM%27`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27CCM%27)

To search for CCM collection and products acquired between two dates:

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27CCM%27%20and%20ContentDate/Start%20gt%202005-05-03T00:00:00.000Z%20and%20ContentDate/Start%20lt%202022-05-03T00:11:00.000Z`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27CCM%27%20and%20ContentDate/Start%20gt%202005-05-03T00:00:00.000Z%20and%20ContentDate/Start%20lt%202022-05-03T00:11:00.000Z)

To search for CCM collection products with footprints intersecting specific coordinates:

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27CCM%27%20and%20OData.CSC.Intersects(area=geography%27SRID=4326;POLYGON((12.655118166047592%2047.44667197521409,21.39065656328509%2048.347694733853245,28.334291357162826%2041.877123516783655,17.47086198383573%2040.35854475076158,12.655118166047592%2047.44667197521409))%27)&$top=20`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27CCM%27%20and%20OData.CSC.Intersects(area=geography%27SRID=4326;POLYGON((12.655118166047592%2047.44667197521409,21.39065656328509%2048.347694733853245,28.334291357162826%2041.877123516783655,17.47086198383573%2040.35854475076158,12.655118166047592%2047.44667197521409))%27)&$top=20)

To search for CCM collection products acquired between two dates with footprints intersecting specific coordinates:

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27CCM%27%20and%20OData.CSC.Intersects(area=geography%27SRID=4326;POLYGON((12.655118166047592%2047.44667197521409,21.39065656328509%2048.347694733853245,28.334291357162826%2041.877123516783655,17.47086198383573%2040.35854475076158,12.655118166047592%2047.44667197521409))%27)%20and%20ContentDate/Start%20gt%202021-05-20T00:00:00.000Z%20and%20ContentDate/Start%20lt%202021-07-21T00:00:00.000Z`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27CCM%27%20and%20OData.CSC.Intersects(area=geography%27SRID=4326;POLYGON((12.655118166047592%2047.44667197521409,21.39065656328509%2048.347694733853245,28.334291357162826%2041.877123516783655,17.47086198383573%2040.35854475076158,12.655118166047592%2047.44667197521409))%27)%20and%20ContentDate/Start%20gt%202021-05-20T00:00:00.000Z%20and%20ContentDate/Start%20lt%202021-07-21T00:00:00.000Z)

To query a subset of CCM data for a specific area of interest and time period, selecting a specific mission (e.g., only Worldview-3):

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27CCM%27%20and%20OData.CSC.Intersects(area=geography%27SRID=4326;POLYGON%20((6.535492%2050.600673,%206.535492%2050.937662,%207.271576%2050.937662,%207.271576%2050.600673,%206.535492%2050.600673))%27)%20and%20Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27platformName%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27WorldView-3%27)%20and%20ContentDate/Start%20gt%202022-05-20T00:00:00.000Z%20and%20ContentDate/Start%20lt%202022-07-21T00:00:00.000Z`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Collection/Name%20eq%20%27CCM%27%20and%20OData.CSC.Intersects(area=geography%27SRID=4326;POLYGON%20((6.535492%2050.600673,%206.535492%2050.937662,%207.271576%2050.937662,%207.271576%2050.600673,%206.535492%2050.600673))%27)%20and%20Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27platformName%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27WorldView-3%27)%20and%20ContentDate/Start%20gt%202022-05-20T00:00:00.000Z%20and%20ContentDate/Start%20lt%202022-07-21T00:00:00.000Z)

To search all products of a specific CCM dataset (e.g., products belonging to VHR\_IMAGE\_2018):

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27datasetFull%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27VHR_IMAGE_2018%27)&$expand=Attributes`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27datasetFull%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27VHR_IMAGE_2018%27)&$expand=Attributes)

To search all products of a specific CCM sub-dataset (e.g., products belonging to VHR\_IMAGE\_2018/IT\_N/Level\_3):

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27dataset%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27VHR_IMAGE_2018/IT_N/Level_1%27)&$expand=Attributes`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27dataset%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27VHR_IMAGE_2018/IT_N/Level_1%27)&$expand=Attributes)

To search for CCM specific product by name / CPP filename:

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Name%20eq%20%27SP07_NAO_MS4_2A_20210729T064948_20210729T064958_TOU_1234_90f0.DIMA%27&$expand=Attributes`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Name%20eq%20%27SP07_NAO_MS4_2A_20210729T064948_20210729T064958_TOU_1234_90f0.DIMA%27&$expand=Attributes)

More details on the structure of OData queries and available functionalities can be found in the [OData](../../APIs/OData.html) documentation.

## Filters panel and values in the Copernicus Browser

This section reports the attributes that are available for searching specific CCM data (e.g., mission, product type) through the “Filters” panel in the Copernicus Browser for the three CCM collections (Optical, SAR, and DEM).

### Optical data

\

**EOP IDENTIFIER**

This is the unique identifier for a metadata item, including the ground segment namespace to ensure uniqueness within EOP. Example value:

```
urn:eop:SPOT:MULTISPECTRAL_4m:DS_SPOT7_202107290649485_FR1_FR1_SV1_SV1_E045S13_01871_projected_90f0
```

**PLATFORM SHORT NAME and PLATFORM NAME**

These are the mission identifiers, with a four-character code for the CCM ID and its long name. The full list of available values for Optical collections is provided in the following table:

| CCM ID four chars code (platformShortName) | Full mission name (platformName) |
| --- | --- |
| AL01 | ALOS |
| AR3D | ALOS REF 3d DEM |
| BJ01 | Beijing-1 |
| DC00 | DMC Constellation |
| DE01 | GEOSAT-1 |
| DEM1 | Copernicus DEM |
| DM01 | GEOSAT-1 |
| DM02 | GEOSAT-2 |
| EW02 | WorldView-2 |
| EW03 | WorldView-3 |
| FO02 | FORMOSAT2 |
| GY01 | GeoEye-1 |
| IR06 | IRS-P6 Resourcesat-1 |
| IR07 | IRS-R2 Resourcesat-2 |
| KS03 | KOMPSAT3 |
| KS04 | KOMPSAT3A |
| NG01 | NigeriaSat 1 |
| PH00 | Pleiades Constellation |
| PH1A | Pleiades 1A |
| PH1B | Pleiades 1B |
| PL00 | Planetscope |
| PN00 | Pleiades Neo Constellation |
| PN03 | Pleiades Neo |
| PN04 | Pleiades Neo |
| QB02 | QuickBird-2 |
| RE00 | RapidEye |
| S20A | Sentinel 2A |
| SP00 | Spot 6/7 Constellation |
| SP04 | Spot-4 |
| SP05 | Spot-5 |
| SP06 | Spot-6 |
| SP07 | Spot-7 |
| SW00 | SUPERVIEW-1 Constellation |
| TR00 | TripleSat Constellation |
| UK01 | UK DMC1 |
| UK02 | UK DMC2 |
| VS01 | Vision -1 |

\

**Dataset and SUB-DATASET**

CCM data are organized in a dataset-subdataset hierarchy. The dataset can be used as a search parameter directly in the Copernicus Browser search panel, according to the dataset-collection mapping reported in the table below. The search for data belonging to a specific sub-dataset can be performed through the SUB-DATASET field in the Filters panel (e.g., HR\_IMAGE\_2015/AL/Coverage\_2/L3\_European …).

| CCM collection | Collection name | Dataset |
| --- | --- | --- |
| CCM Optical | HR Europe (2006, 2009) | DAP\_MG2-3\_01 |
|  |  | DWH\_MG2\_CORE\_02 |
|  | VHR Urban Atlas (2006, 2009) | DAP\_MG2b\_01 |
|  |  | DAP\_MG2b\_02 |
|  | HR Europe (2011–2013) | DWH\_MG2\_CORE\_01 |
|  | VHR 2018 DEM | DEM\_VHR\_2018 |
|  | HR Sub-Saharan (2011–2013) | DWH\_MG2\_CORE\_09 |
|  | MR Europe monthly (2011-2012) | DWH\_MG2-3\_CORE\_08 |
|  | VHR Europe (2011-2013) | DWH\_MG2b\_CORE\_03 |
|  | HR Europe monthly (Apr-Oct 2015) | EUR\_HR2\_MULTITEMP |
|  | HR Europe (2014-2015) | HR\_IMAGE\_2015 |
|  | MR Europe monthly (Mar-Oct 2014) | MR\_IMAGE\_2015 |
|  | VHR Europe (2014–2016) | VHR\_IMAGE\_2015 |
|  | VHR Europe (2017–2019) | VHR\_IMAGE\_2018 |
|  |  | VHR\_IMAGE\_2018\_ENHANCED |
|  | VHR Europe (2020–2022) | VHR\_IMAGE\_2021 |
|  | VHR Europe (2023–2025) | VHR\_IMAGE\_2024 |
|  | VHR Urban Atlas (2011-2013) | VHR1-2\_Urban\_Atlas\_2012 |

\

**PRODUCT TYPE**

This describes the product type, specific to the mission, instrument, and processing level. Access rights at CDSE are granted at the product type level. For CCM data, the same product types can exist in different datasets with different access rights. To ensure uniqueness within a specific dataset and to implement the correct access rights, the product types have been updated according to the following algorithm:

```
<productType> = <CCM_native_productType>_<CRC-16/ARC_of_dataset>
```

Hereinafter the full table according to the data currently present:

| Dataset | CCM native product type | productType |
| --- | --- | --- |
| DAP\_MG2b\_01 | HRG\_THX\_\_3 | HRG\_THX\_\_3\_56FB |
| DAP\_MG2b\_01 | MSI\_IMG\_3A | MSI\_IMG\_3A\_56FB |
| DAP\_MG2b\_01 | HRG\_T\_\_\_\_3 | HRG\_T\_\_\_\_3\_56FB |
| DAP\_MG2b\_01 | HRG\_J\_\_\_\_3 | HRG\_J\_\_\_\_3\_56FB |
| DAP\_MG2b\_01 | PSM\_OB1\_3A | PSM\_OB1\_3A\_56FB |
| DAP\_MG2b\_01 | AV2\_OBS\_3A | AV2\_OBS\_3A\_56FB |
| DAP\_MG2b\_01 | BGI\_PM4\_SO | BGI\_PM4\_SO\_56FB |
| DAP\_MG2b\_01 | RSI\_FUS\_\_3 | RSI\_FUS\_\_3\_56FB |
| DAP\_MG2b\_02 | AV2\_OBS\_3A | AV2\_OBS\_3A\_57BB |
| DAP\_MG2b\_02 | HRG\_J\_\_\_\_3 | HRG\_J\_\_\_\_3\_57BB |
| DAP\_MG2b\_02 | HRG\_T\_\_\_\_3 | HRG\_T\_\_\_\_3\_57BB |
| DAP\_MG2b\_02 | HRG\_THX\_\_3 | HRG\_THX\_\_3\_57BB |
| DAP\_MG2b\_02 | PSM\_OB1\_3A | PSM\_OB1\_3A\_57BB |
| DAP\_MG2-3\_01 | HIR\_I\_\_\_\_3 | HIR\_I\_\_\_\_3\_44AF |
| DAP\_MG2-3\_01 | HIR\_M\_\_\_\_3 | HIR\_M\_\_\_\_3\_44AF |
| DAP\_MG2-3\_01 | HIR\_MI\_\_\_3 | HIR\_MI\_\_\_3\_44AF |
| DAP\_MG2-3\_01 | HRG\_A\_\_\_\_3 | HRG\_A\_\_\_\_3\_44AF |
| DAP\_MG2-3\_01 | HRG\_J\_\_\_\_3 | HRG\_J\_\_\_\_3\_44AF |
| DAP\_MG2-3\_01 | HRVI\_I\_\_\_3O | HRVI\_I\_\_\_3O\_44AF |
| DAP\_MG2-3\_01 | LI3\_X\_\_\_3O | LI3\_X\_\_\_3O\_44AF |
| DAP\_MG2\_25 | SL6\_22P\_1T | SL6\_22P\_1T\_6485 |
| DAP\_MG2\_25 | SL6\_22S\_1T | SL6\_22S\_1T\_6485 |
| DAP\_MG2\_25 | SL6\_32T\_1T | SL6\_32T\_1T\_6485 |
| DAP\_MG2\_25 | MSI\_IMG\_3A | MSI\_IMG\_3A\_6485 |
| DAP\_MG2\_25 | SL6\_32S\_1T | SL6\_32S\_1T\_6485 |
| DAP\_MG2\_25 | SL6\_32P\_1T | SL6\_32P\_1T\_6485 |
| DAP\_MG2\_25 | SL6\_22T\_1T | SL6\_22T\_1T\_6485 |
| DEM\_VHR\_2018 | A3D\_DEM\_18 | A3D\_DEM\_18\_7854 |
| DWH\_MG2\_CORE\_01 | MSI\_IMG\_3A | MSI\_IMG\_3A\_7BC7 |
| DWH\_MG2\_CORE\_01 | MSI\_IMG\_1B | MSI\_IMG\_1B\_7BC7 |
| DWH\_MG2\_CORE\_01 | HRG\_J\_\_\_1A | HRG\_J\_\_\_1A\_7BC7 |
| DWH\_MG2\_CORE\_01 | HIR\_I\_\_\_\_3 | HIR\_I\_\_\_\_3\_7BC7 |
| DWH\_MG2\_CORE\_01 | HIR\_I\_\_\_1A | HIR\_I\_\_\_1A\_7BC7 |
| DWH\_MG2\_CORE\_01 | HRG\_J\_\_\_\_3 | HRG\_J\_\_\_\_3\_7BC7 |
| DWH\_MG2\_CORE\_01 | LI3\_X\_\_\_3O | LI3\_X\_\_\_3O\_7BC7 |
| DWH\_MG2\_CORE\_01 | LI3\_X\_\_\_1O | LI3\_X\_\_\_1O\_7BC7 |
| DWH\_MG2\_CORE\_02 | HRG\_J\_\_\_\_3 | HRG\_J\_\_\_\_3\_7A87 |
| DWH\_MG2\_CORE\_02 | HIR\_I\_\_\_\_3 | HIR\_I\_\_\_\_3\_7A87 |
| DWH\_MG2\_CORE\_02 | HRV\_X\_\_\_\_3 | HRV\_X\_\_\_\_3\_7A87 |
| DWH\_MG2\_CORE\_02 | LI3\_X\_\_\_3O | LI3\_X\_\_\_3O\_7A87 |
| DWH\_MG2\_CORE\_09 | SL6\_22P\_1T | SL6\_22P\_1T\_BDC6 |
| DWH\_MG2\_CORE\_09 | SL6\_22S\_1R | SL6\_22S\_1R\_BDC6 |
| DWH\_MG2\_CORE\_09 | SL6\_22S\_1T | SL6\_22S\_1T\_BDC6 |
| DWH\_MG2\_CORE\_09 | SL6\_22P\_1R | SL6\_22P\_1R\_BDC6 |
| DWH\_MG2-3\_CORE\_08 | AWF\_XB\_\_1O | AWF\_XB\_\_1O\_5597 |
| DWH\_MG2-3\_CORE\_08 | AWF\_XA\_\_3O | AWF\_XA\_\_3O\_5597 |
| DWH\_MG2-3\_CORE\_08 | AWF\_XA\_\_1O | AWF\_XA\_\_1O\_5597 |
| DWH\_MG2-3\_CORE\_08 | AWF\_XB\_\_3O | AWF\_XB\_\_3O\_5597 |
| DWH\_MG2b\_CORE\_03 | HRG\_THX\_\_3 | HRG\_THX\_\_3\_54FA |
| DWH\_MG2b\_CORE\_03 | NAO\_PMS\_\_3 | NAO\_PMS\_\_3\_54FA |
| DWH\_MG2b\_CORE\_03 | PHR\_MS\_\_\_3 | PHR\_MS\_\_\_3\_54FA |
| EUR\_HR2\_MULTITEMP | SL6\_22P\_1T | SL6\_22P\_1T\_C98A |
| EUR\_HR2\_MULTITEMP | SL6\_22S\_1T | SL6\_22S\_1T\_C98A |
| HR\_IMAGE\_2015 | HRG\_J\_\_\_\_3 | HRG\_J\_\_\_\_3\_62E1 |
| HR\_IMAGE\_2015 | LI3\_X\_\_\_3T | LI3\_X\_\_\_3T\_62E1 |
| HR\_IMAGE\_2015 | HRG\_J\_\_\_1A | HRG\_J\_\_\_1A\_62E1 |
| HR\_IMAGE\_2015 | NAO\_MS\_\_\_3 | NAO\_MS\_\_\_3\_62E1 |
| HR\_IMAGE\_2015 | NAO\_MS\_\_1A | NAO\_MS\_\_1A\_62E1 |
| HR\_IMAGE\_2015 | MSI\_IM\_\_1C | MSI\_IM\_\_1C\_62E1 |
| HR\_IMAGE\_2015 | LI3\_X\_\_\_1O | LI3\_X\_\_\_1O\_62E1 |
| MR\_IMAGE\_2015 | AWF\_XB\_\_1O | AWF\_XB\_\_1O\_67ED |
| MR\_IMAGE\_2015 | AWF\_XA\_\_3T | AWF\_XA\_\_3T\_67ED |
| MR\_IMAGE\_2015 | AWF\_XB\_\_3T | AWF\_XB\_\_3T\_67ED |
| MR\_IMAGE\_2015 | AWF\_XA\_\_1O | AWF\_XA\_\_1O\_67ED |
| VHR\_IMAGE\_2015 | PHR\_BUN\_1A | PHR\_BUN\_1A\_71F4 |
| VHR\_IMAGE\_2015 | PHR\_BUN\_\_3 | PHR\_BUN\_\_3\_71F4 |
| VHR\_IMAGE\_2015 | NAO\_BUN\_\_3 | NAO\_BUN\_\_3\_71F4 |
| VHR\_IMAGE\_2015 | WV1\_PM4\_OR | WV1\_PM4\_OR\_71F4 |
| VHR\_IMAGE\_2015 | NAO\_BUN\_1A | NAO\_BUN\_1A\_71F4 |
| VHR\_IMAGE\_2015 | GIS\_PM4\_SO | GIS\_PM4\_SO\_71F4 |
| VHR\_IMAGE\_2015 | WV1\_PM4\_SO | WV1\_PM4\_SO\_71F4 |
| VHR\_IMAGE\_2015 | WV3\_PM4\_OR | WV3\_PM4\_OR\_71F4 |
| VHR\_IMAGE\_2015 | HRS\_PM4\_1C | HRS\_PM4\_1C\_71F4 |
| VHR\_IMAGE\_2015 | GIS\_PM4\_OR | GIS\_PM4\_OR\_71F4 |
| VHR\_IMAGE\_2015 | WV3\_PM4\_SO | WV3\_PM4\_SO\_71F4 |
| VHR\_IMAGE\_2015 | SAR\_SC\_MGD | SAR\_SC\_MGD\_71F4 |
| VHR\_IMAGE\_2015 | HRS\_PM4\_1B | HRS\_PM4\_1B\_71F4 |
| VHR\_IMAGE\_2018 | AIS\_MSP\_1G | AIS\_MSP\_1G\_E1F0 |
| VHR\_IMAGE\_2018 | AIS\_MSP\_1R | AIS\_MSP\_1R\_E1F0 |
| VHR\_IMAGE\_2018 | NAO\_MS4\_\_3 | NAO\_MS4\_\_3\_E1F0 |
| VHR\_IMAGE\_2018 | NAO\_MS4\_2A | NAO\_MS4\_2A\_E1F0 |
| VHR\_IMAGE\_2018 | DOV\_MS\_L1A | DOV\_MS\_L1A\_E1F0 |
| VHR\_IMAGE\_2018 | DOV\_MS\_L3A | DOV\_MS\_L3A\_E1F0 |
| VHR\_IMAGE\_2018 | PHR\_MS\_\_2A | PHR\_MS\_\_2A\_E1F0 |
| VHR\_IMAGE\_2018 | OPT\_MS4\_1B | OPT\_MS4\_1B\_E1F0 |
| VHR\_IMAGE\_2018 | PHR\_MS\_\_\_3 | PHR\_MS\_\_\_3\_E1F0 |
| VHR\_IMAGE\_2018 | OPT\_MS4\_1C | OPT\_MS4\_1C\_E1F0 |
| VHR\_IMAGE\_2018 | VHI\_MS4\_1C | VHI\_MS4\_1C\_E1F0 |
| VHR\_IMAGE\_2018 | VHI\_MS4\_1B | VHI\_MS4\_1B\_E1F0 |
| VHR\_IMAGE\_2018 | HRS\_MS4\_1C | HRS\_MS4\_1C\_E1F0 |
| VHR\_IMAGE\_2018 | HRS\_MS4\_1B | HRS\_MS4\_1B\_E1F0 |
| VHR\_IMAGE\_2018\_ENHANCED | PHR\_MS\_\_2A | PHR\_MS\_\_2A\_B34B |
| VHR\_IMAGE\_2018\_ENHANCED | PHR\_MS\_\_\_3 | PHR\_MS\_\_\_3\_B34B |
| VHR\_IMAGE\_2018\_ENHANCED | AIS\_MSP\_1G | AIS\_MSP\_1G\_B34B |
| VHR\_IMAGE\_2018\_ENHANCED | AIS\_MSP\_1R | AIS\_MSP\_1R\_B34B |
| VHR\_IMAGE\_2018\_ENHANCED | OPT\_MS4\_1B | OPT\_MS4\_1B\_B34B |
| VHR\_IMAGE\_2018\_ENHANCED | OPT\_MS4\_1C | OPT\_MS4\_1C\_B34B |
| VHR\_IMAGE\_2018\_ENHANCED | NAO\_MS4\_\_3 | NAO\_MS4\_\_3\_B34B |
| VHR\_IMAGE\_2018\_ENHANCED | NAO\_MS4\_2A | NAO\_MS4\_2A\_B34B |
| VHR\_IMAGE\_2021 | WV3\_MS4\_SO | WV3\_MS4\_SO\_07B6 |
| VHR\_IMAGE\_2021 | PHR\_MS\_\_2A | PHR\_MS\_\_2A\_07B6 |
| VHR\_IMAGE\_2021 | PHR\_MS\_\_\_3 | PHR\_MS\_\_\_3\_07B6 |
| VHR\_IMAGE\_2021 | NAO\_MS4\_\_3 | NAO\_MS4\_\_3\_07B6 |
| VHR\_IMAGE\_2021 | NAO\_MS4\_2A | NAO\_MS4\_2A\_07B6 |
| VHR\_IMAGE\_2021 | OPT\_MS4\_1B | OPT\_MS4\_1B\_07B6 |
| VHR\_IMAGE\_2021 | OPT\_MS4\_1C | OPT\_MS4\_1C\_07B6 |
| VHR\_IMAGE\_2021 | AIS\_MSP\_1G | AIS\_MSP\_1G\_07B6 |
| VHR\_IMAGE\_2021 | AIS\_MSP\_1R | AIS\_MSP\_1R\_07B6 |
| VHR\_IMAGE\_2021 | WV1\_MS4\_SO | WV1\_MS4\_SO\_07B6 |
| VHR\_IMAGE\_2021 | GIS\_MS4\_SO | GIS\_MS4\_SO\_07B6 |
| VHR\_IMAGE\_2021 | WV1\_MS4\_OR | WV1\_MS4\_OR\_07B6 |
| VHR\_IMAGE\_2021 | WV3\_MS4\_OR | WV3\_MS4\_OR\_07B6 |
| VHR\_IMAGE\_2021 | GIS\_MS4\_OR | GIS\_MS4\_OR\_07B6 |
| VHR\_IMAGE\_2021 | S14\_MS4\_2A | S14\_MS4\_2A\_07B6 |
| VHR\_IMAGE\_2021 | S14\_MS4\_\_3 | S14\_MS4\_\_3\_07B6 |
| VHR\_IMAGE\_2021 | VHI\_MS4\_1B | VHI\_MS4\_1B\_07B6 |
| VHR\_IMAGE\_2021 | VHI\_MS4\_1C | VHI\_MS4\_1C\_07B6 |
| VHR\_IMAGE\_2021 | HRS\_MS4\_1B | HRS\_MS4\_1B\_07B6 |
| VHR\_IMAGE\_2021 | HRS\_MS4\_1C | HRS\_MS4\_1C\_07B6 |
| VHR\_IMAGE\_2024 | HRS\_MS4\_1C | HRS\_MS4\_1C\_0476 |
| VHR\_IMAGE\_2024 | HRS\_MS2\_1D | HRS\_MS2\_1D\_0476 |
| VHR\_IMAGE\_2024 | PHR\_MS\_\_\_3 | PHR\_MS\_\_\_3\_0476 |
| VHR\_IMAGE\_2024 | NAO\_MS4\_\_3 | NAO\_MS4\_\_3\_0476 |
| VHR\_IMAGE\_2024 | S14\_MS4\_\_3 | S14\_MS4\_\_3\_0476 |
| VHR\_IMAGE\_2024 | S14\_MS2\_\_3 | S14\_MS2\_\_3\_0476 |
| VHR\_IMAGE\_2024 | PNE\_MS2\_\_3 | PNE\_MS2\_\_3\_0476 |
| VHR1-2\_Urban\_Atlas\_2012 | WV1\_PM8\_SO | WV1\_PM8\_SO\_5558 |

\

**MAX ACROSS TRACK ANGLE (ONA)**

The maximum across track angle can be specified in this field. Note that the Max Across Track Angle/ONA is not populated for every product, so the query results might not include all available catalogue entries. \

### SAR data

\

**EOP IDENTIFIER**

This is the unique identifier for a metadata item, including the ground segment namespace to ensure uniqueness within EOP. Example value:

```
urn:eop:RS02:SAR_SEA_ICE:RS2_20161224_155421_0077_SCWA_HHHV_SGF_527951_1381_14621589
```

**PLATFORM SHORT NAME and PLATFORM NAME**

These are the mission identifiers, with a four-character code for the CCM ID and its long name. The full list of available values for SAR collections is provided in the following table:

| CCM ID four chars code (platformShortName) | Full mission name (platformName) |
| --- | --- |
| CS00 | COSMO-SkyMed Constellation |
| CS01 | COSMO-SkyMed 1 |
| CS02 | COSMO-SkyMed 2 |
| CS03 | COSMO-SkyMed 3 |
| CS04 | COSMO-SkyMed 4 |
| IE00 | ICEYE |
| PAZ1 | PAZ (HISDESAT) |
| RS02 | RADARSAT-2 |
| TX01 | TerraSAR-X |

\

**Dataset and SUB-DATASET**

CCM data are organized in a dataset-subdataset hierarchy. The dataset can be used as a search parameter directly in the Copernicus Browser search panel, according to the dataset-collection mapping reported in the table below. The search for data belonging to a specific sub-dataset can be performed through the SUB-DATASET field in the Filters panel (e.g. SAR\_SEA\_ICE/RS02/Eurarctic …).

| CCM collection | Collection name | Dataset |
| --- | --- | --- |
| CCM SAR | HR-MR sea ice monitoring (2011-2014) | DWH\_MG1\_CORE\_11 |
|  | HR-MR sea ice monitoring (2015–2024) | SAR\_SEA\_ICE |

\

**PRODUCT TYPE**

This describes the product type, specific to the mission, instrument, and processing level. Access rights at CDSE are granted at the product type level. For CCM data, the same product types can exist in different datasets with different access rights. To ensure uniqueness within a specific dataset and to implement the correct access rights, the product types have been updated according to the following algorithm:

```
<productType> = <CCM_native_productType>_<CRC-16/ARC_of_dataset>
```

\

| Dataset | CCM native product type | productType |
| --- | --- | --- |
| DWH\_MG1\_CORE\_11 | SAR\_SW\_SCW | SAR\_SW\_SCW\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SW\_SGF | SAR\_SW\_SGF\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SN\_SGF | SAR\_SN\_SGF\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SN\_SCN | SAR\_SN\_SCN\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_Wx\_SGF | SAR\_Wx\_SGF\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SCH\_1B | SAR\_SCH\_1B\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SCW\_AB | SAR\_SCW\_AB\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SCH\_1C | SAR\_SCH\_1C\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_HIM\_1C | SAR\_HIM\_1C\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SCW\_1C | SAR\_SCW\_1C\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SCW\_1B | SAR\_SCW\_1B\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SC\_GEC | SAR\_SC\_GEC\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SC\_MGD | SAR\_SC\_MGD\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_HIM\_1B | SAR\_HIM\_1B\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SCW\_1D | SAR\_SCW\_1D\_1BD2 |
| DWH\_MG1\_CORE\_11 | SAR\_SPP\_1C | SAR\_SPP\_1C\_1BD2 |
| SAR\_SEA\_ICE | SAR\_SCH\_1C | SAR\_SCH\_1C\_6F15 |
| SAR\_SEA\_ICE | SAR\_SCH\_1B | SAR\_SCH\_1B\_6F15 |
| SAR\_SEA\_ICE | SAR\_SW\_SCW | SAR\_SW\_SCW\_6F15 |
| SAR\_SEA\_ICE | SAR\_WS\_MGD | SAR\_WS\_MGD\_6F15 |
| SAR\_SEA\_ICE | SAR\_HIM\_1C | SAR\_HIM\_1C\_6F15 |
| SAR\_SEA\_ICE | SAR\_SC\_GEC | SAR\_SC\_GEC\_6F15 |
| SAR\_SEA\_ICE | SAR\_HIM\_1B | SAR\_HIM\_1B\_6F15 |
| SAR\_SEA\_ICE | SAR\_SC\_MGD | SAR\_SC\_MGD\_6F15 |
| SAR\_SEA\_ICE | SAR\_SC\_SSC | SAR\_SC\_SSC\_6F15 |
| SAR\_SEA\_ICE | SAR\_SCW\_1C | SAR\_SCW\_1C\_6F15 |
| SAR\_SEA\_ICE | SAR\_HIM\_AB | SAR\_HIM\_AB\_6F15 |
| SAR\_SEA\_ICE | SAR\_SCH\_AB | SAR\_SCH\_AB\_6F15 |
| SAR\_SEA\_ICE | SAR\_SPP\_1C | SAR\_SPP\_1C\_6F15 |
| SAR\_SEA\_ICE | SAR\_WS\_GEC | SAR\_WS\_GEC\_6F15 |
| SAR\_SEA\_ICE | SAR\_WS\_EEC | SAR\_WS\_EEC\_6F15 |
| SAR\_SEA\_ICE | SAR\_SM\_MGD | SAR\_SM\_MGD\_6F15 |
| SAR\_SEA\_ICE | SAR\_SM\_EEC | SAR\_SM\_EEC\_6F15 |
| SAR\_SEA\_ICE | SAR\_SC\_\_GR | SAR\_SC\_\_GR\_6F15 |

\

### Copernicus DEM

\

**EOP IDENTIFIER**

This is the unique identifier for a metadata item, including the ground segment namespace to ensure uniqueness within EOP. Example value:

```
urn:eop:DLR:CDEM90:Copernicus_DSM_30_N37_00_E051_00:V3388
```

**DELIVERY**

The delivery ID allows searching for a specific COP DEM delivery. The most recent delivery contains all the latest corrections and improvements to the baseline, but previous full deliveries can also be searched, selected and downloaded if needed. This attribute is specific to COP DEM data.

**GRID ID**

This attribute allows selection of available data for a specific grid ID. The syntax is as follows:

```
<N/S><cell_id_latitude>_<E/W><cell_id_longitude>
```

Example: N28\_W115

The equivalent OData query to retrieve all COP DEM products for that grid cell is:

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27gridId%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27N28_W115%27)&$expand=Attributes`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27gridId%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27N28_W115%27)&$expand=Attributes)

It is specific and available only for COP DEM data.

**Other attributes for COP DEM data**

Even though Dataset, Sub-dataset, and Product Type are not available in the “Filters” panel, they can still be used to query the CDSE catalog for COP DEM data, through OData interface.

The search of data belonging to specific sub-dataset can be done through the “dataset” OData attribute, as well as for the other CCM collections:

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27dataset%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27COP-DEM_GLO-30-DGED/2024_1%27)&$expand=Attributes`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27dataset%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27COP-DEM_GLO-30-DGED/2024_1%27)&$expand=Attributes)

Regarding the Product Type, the same considerations as for Optical and SAR data apply to COP DEM. Below is a full table according to the data currently available:

| Dataset | CCM native product type | productType |
| --- | --- | --- |
| COP-DEM\_EEA-10-DGED | SAR\_DGE\_10 | SAR\_DGE\_10\_9319 |
| COP-DEM\_EEA-10-INSP | SAR\_INS\_10 | SAR\_INS\_10\_52C5 |
| COP-DEM\_GLO-30-DGED | SAR\_DGE\_30 | SAR\_DGE\_30\_A4AD |
| COP-DEM\_GLO-30-DTED | SAR\_DTE\_30 | SAR\_DTE\_30\_615C |
| COP-DEM\_GLO-90-DGED | SAR\_DGE\_90 | SAR\_DGE\_90\_A407 |
| COP-DEM\_GLO-90-DTED | SAR\_DTE\_90 | SAR\_DTE\_90\_61F6 |

\

And hereinafter a sample OData query on productType attribute:

- HTTPS Request

[`https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27productType%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27SAR_DGE_30_A4AD%27)&$expand=Attributes`](https://catalogue.dataspace.copernicus.eu/odata/v1/Products?$filter=Attributes/OData.CSC.StringAttribute/any(att:att/Name%20eq%20%27productType%27%20and%20att/OData.CSC.StringAttribute/Value%20eq%20%27SAR_DGE_30_A4AD%27)&$expand=Attributes)

# COG products of VHR datasets

The primary optical CCM data collections are being processed into Cloud-Optimized GeoTIFF (COG) format to enable the View service for all eligible users. The native data will remain available as is, with COG products added as an extension to the catalog.

The COG products can also be accessed via data searches using [S3 Access](https://documentation.dataspace.copernicus.eu/APIs/S3.html), [OData](https://documentation.dataspace.copernicus.eu/APIs/OData.html) and the [Copernicus Browser](https://browser.dataspace.copernicus.eu/). The same access rights valid for native products described at [Copernicus Contributing Missions User Categories](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/ccm-user-categories) remain applicable.

## Metadata updates

Certain CCM-specific metadata parameters have been customized for the COG products (e.g., product type) to define specific attributes and relevant allowable values for data searches.

All previously documented OData queries remain valid. However, to easily distinguish COG products from their native counterparts, the following catalog metadata changes have been implemented:

1. **Product Names in CDSE catalogue**: a -COG suffix has been added to product names. Example: SP07\_NAO\_MS4\_2A\_20210729T064948\_20210729T064958\_TOU\_1234\_90f0.DIMA -> SP07\_NAO\_MS4\_2A\_20210729T064948\_20210729T064958\_TOU\_1234\_90f0.DIMA-COG
2. **Product Names in S3 interface**: for technical constraints and avoid data overwriting, a \_COG suffix has been added to product names before the final dot when present. Example: KS04\_AIS\_MSP\_1G\_20170517T121901\_20170517T121903\_TOU\_1234\_4169.DIMA\_3b0deec3 -> KS04\_AIS\_MSP\_1G\_20170517T121901\_20170517T121903\_TOU\_1234\_4169\_COG.DIMA\_3b0deec3
3. **Product Types**: A -COG suffix has been appended to product types. Example: PHR\_BUN\_\_3\_71F4 -> PHR\_BUN\_\_3\_71F4-COG

## Data access

COG products are available not only for visualization but also for direct access via S3, OData, and Copernicus Browser, following the same procedures and access rights as native products, except for the metadata updates described above (i.e., the -COG suffix in product names and types).

**Note:**Only the L3 products, processed in the European projection, have also been converted to COG format and made available for download.

As a result, on the Copernicus Browser search results page, the **Visualise** button will be enabled only for these products, as in the example below:

## Reflectance calculation from native data

To ensure optimal visualization in the Copernicus Browser, native products have been processed to convert radiance values into reflectance values for the COGified products. This procedure, described below, is being applied to VHR 2021 and VHR 2018 coverages, and will be implemented for VHR 2024 once the dataset is delivered and processed.

The radiometric values of VHR campaign data are provided either as Digital Numbers (DNs) or scaled radiance with 16-bit depth. Scaled radiance values can be treated as DNs. The metadata for each delivered dataset includes the necessary information to convert DNs to Top of Atmosphere (TOA) Reflectance. This information is structured within a common metadata format, specifically in the MTD\_TL file included in the product package.

This metadata structure allows end-users to automate the reflectance conversion process by extracting key parameters from the relevant metadata tags. The essential reflectance conversion parameters provided in the metadata include:

- Formula to convert DN into radiance (L=DN\*GAIN+BIAS)
- Gain
- Bias
- Solar irradiance value for each spectral band
- Solar zenith/elevation angle at the time of acquisition
- Earth-Sun distance formula
- Earth-Sun distance value in astronomical units for Day of the Year - DOY
- Formula to convert radiance into reflectance
- Coefficient of the formula to convert radiance into reflectance

Within the MTD\_TL file, a dedicated metadata block provides gain and bias values for each spectral band, allowing conversion from DN to radiance:

Additionally, the MTD\_TL file includes the gain and bias values required for radiance-to-reflectance conversion, which are derived from Earth-Sun distance, solar irradiance values, and solar elevation:

## Reflectance Calculation Workflow

The reflectance conversion process follows two main steps:

1. Radiance calculation from DN
2. Reflectance calculation from radiance

Processing steps:

1. **Extract metadata**: Read the MTD\_TL.xml file to retrieve gain and bias values.
2. **Read raster data**: Open the image files and generate associated VRT (Virtual Raster Table) files.
3. **Apply scale transformations**: Modify the VRT file by adding scale\_ratio and scale\_offset fields, computed as follows: Radiance calculation: L = DN x G1 + B1 Reflectance calculation: R = L x G2 + B2 Final scale parameters: ScaleRatio = G1 x G2 ScaleOffset = B1 x G2 + B2
4. **Generate COG output**: Create the COG file, applying scale\_ratio and scale\_offset to modify pixel values accordingly

Credits for the support in this procedure: Airbus DS.