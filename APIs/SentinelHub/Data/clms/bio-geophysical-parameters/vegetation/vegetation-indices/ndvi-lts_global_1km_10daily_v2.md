## About

[Official documentation](https://land.copernicus.eu/en/products/vegetation/normalised-difference-vegetation-index-long-term-statistics-v2-0-1km)

Based upon SPOT/VEGETATION and PROBA-V NDVI 1km version 2, long-term statistics include the minimum, median, maximum, mean, standard deviation and the number of observations over the 19-years period 1999-2017.

[View this dataset in Copernicus Browser](https://browser.dataspace.copernicus.eu/?zoom=10&lat=41.82019&lng=12.57866&themeId=DEFAULT-THEME&datasetId=COPERNICUS_CLMS_NDVI_1KM_STATS_V2&clmsSelectedPath=Vegetation%20Indices&clmsSelectedCollection=COPERNICUS_CLMS_NDVI_1KM_STATS_V2) (Click on ‘Show latest date’ after the page loads.)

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

`35976c51-6ea0-4feb-b433-a24706d621fa`

## Date range

1999 - 2017

## Bands

| Name | Description | Units | Source format | Range | Scaling | Offset |
| --- | --- | --- | --- | --- | --- | --- |
| NDVI\_MAX\_LTS | Maximum of the physical NDVI values | - | UINT8 | -0.08-0.92 | 1/250 | -0.08 |
| NDVI\_MEAN\_LTS | Mean of the physical NDVI values | - | UINT8 | -0.08-0.92 | 1/250 | -0.08 |
| NDVI\_MEDIAN\_LTS | Median of the physical NDVI values | - | UINT8 | -0.08-0.92 | 1/250 | -0.08 |
| NDVI\_MIN\_LTS | Minimum of the physical NDVI values | - | UINT8 | -0.08-0.92 | 1/250 | -0.08 |
| NDVI\_NOBS\_LTS | Number of physical NDVI values used to calculate the statistics | - | UINT8 | 0.0-19.0 | 1 | 0 |
| NDVI\_STDEV\_LTS | Standard deviation of physical NDVI values | - | UINT8 | 0.0-1.0 | 1/250 | 0 |

## Evalscript

**[Example scripts for this product.](https://github.com/eu-cdse/sentinel-hub-custom-scripts/tree/main/clms/bio-geophysical-parameters/vegetation/vegetation-indices/ndvi-lts_global_1km_10daily_v2)**

Use the link above to access dedicated Evalscript examples for this product in the Copernicus Data Space Ecosystem Sentinel Hub Custom Scripts repository.

An Evalscript (or “custom script”) is a piece of Javascript code which defines how the data shall be processed by Sentinel Hub and what values the service shall return. It is a required part of any [process](../../../../../../../APIs/SentinelHub/Process.html), [batch processing](../../../../../../../APIs/SentinelHub/BatchV2.html) or [OGC request](../../../../../../../APIs/SentinelHub/OGC.html).

Evalscripts can use any JavaScript function or language structures, along with certain [utility functions](../../../../../../../APIs/SentinelHub/Evalscript/Functions.html) we provide for your convenience. For running evalscripts we use the [Chrome V8](https://v8.dev/) JavaScript engine.