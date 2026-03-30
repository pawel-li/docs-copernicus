## About

[Official documentation](https://land.copernicus.eu/en/products/vegetation/gross-dry-matter-productivity-v2-0-300m)

Provides information about the total amount of dry matter produced by land plants per unit time through photosynthesis. It is equivalent to Gross Primary Production (GPP) but expressed in kg of dry matter per hectare and per day. Every 10-days estimates are available at global scale, at a spatial resolution of ~ 300 m, from January 2014 to the present.

[View this dataset in Copernicus Browser](https://browser.dataspace.copernicus.eu/?zoom=10&lat=41.82019&lng=12.57866&themeId=DEFAULT-THEME&datasetId=COPERNICUS_CLMS_GDMP_GLOBAL_300M_10DAILY_V2_RT0&clmsSelectedPath=Dry/Gross%20Dry%20Matter%20Productivity&clmsSelectedCollection=COPERNICUS_CLMS_GDMP_GLOBAL_300M_10DAILY_V2_RT0) (Click on ‘Show latest date’ after the page loads.)

## Attribution and use

The service is implemented by the Joint Research Centre (JRC) and the European Environment Agency (EEA) on behalf of the European Commission. All products are free of charge and can be used for any purpose.

## Accessing CLMS data

CLMS products are provided as Bring Your Own COG (BYOC) collections ([BYOC API](../../../../../../../APIs/SentinelHub/Byoc.html)) and are accessed like any other data using Sentinel Hub APIs. In all cases, a `collectionId` and a product-specific `evalscript` is needed, which can be onbtained from the respective sections below.

### Data type identifier

#### API requests

For direct use of the APIs with e.g. oauthlib or cURL requests, use `byoc-<collectionId>` as the value of the `input.data.type` parameter in your API requests. For example, set it to `byoc-ab0e1e8e-508c-4faa-9b5b-c9c4734ef29e` for the BYOC collection with id `ab0e1e8e-508c-4faa-9b5b-c9c4734ef29e`.

[Check out this example request](../../../../../../../APIs/SentinelHub/Process/Examples/BYOC.html)

#### sentinelhub Python package

For using the [sentinelhub Python package](https://sentinelhub-py.readthedocs.io/en/latest/index.html), please provide the `collectionId` as follows:

```
byoc_collection = DataCollection.define_byoc(
    collection_id="<collectionId>"
)
```

[Check out this Jupyter Notebook example](../../../../../../../notebook-samples/sentinelhub/cloudless_process_api.html)

[Click here](../../../../../../../APIs/SentinelHub/Byoc.html) for more information about the BYOC API.

### Collection ID

| Version | ID |
| --- | --- |
| RT0 | `b30949ba-bde1-4ac8-adf7-1126b9473b51` |
| RT1 | `2f76a954-18ff-4207-ab17-0ee6f78f7a76` |
| RT2 | `949eecb5-7592-4812-9c76-5f8995626358` |
| RT6 | `bfc9927a-9cb9-4c15-bb7e-4cd85c24b008` |

## Date range

2014 - present

## Bands

| Name | Description | Units | Source format | Range | Scaling | Offset |
| --- | --- | --- | --- | --- | --- | --- |
| GDMP | Gross Dry Matter Productivity | kg/ha/day | INT16 | 0.0-655.34 | 1/50 | 0 |
| QFLAG | Bitwise quality flag | - | UINT8 | — | 1 | 0 |

## Evalscript

**[Example scripts for this product.](https://github.com/eu-cdse/sentinel-hub-custom-scripts/tree/main/clms/bio-geophysical-parameters/vegetation/dry-gross-dry-matter-productivity/gdmp_global_300m_10daily_v2)**

Use the link above to access dedicated Evalscript examples for this product in the Copernicus Data Space Ecosystem Sentinel Hub Custom Scripts repository.

An Evalscript (or “custom script”) is a piece of Javascript code which defines how the data shall be processed by Sentinel Hub and what values the service shall return. It is a required part of any [process](../../../../../../../APIs/SentinelHub/Process.html), [batch processing](../../../../../../../APIs/SentinelHub/BatchV2.html) or [OGC request](../../../../../../../APIs/SentinelHub/OGC.html).

Evalscripts can use any JavaScript function or language structures, along with certain [utility functions](../../../../../../../APIs/SentinelHub/Evalscript/Functions.html) we provide for your convenience. For running evalscripts we use the [Chrome V8](https://v8.dev/) JavaScript engine.