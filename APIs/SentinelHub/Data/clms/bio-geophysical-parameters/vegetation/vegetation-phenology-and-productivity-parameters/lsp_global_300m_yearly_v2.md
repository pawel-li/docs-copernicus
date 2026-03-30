## About

[Official documentation](https://land.copernicus.eu/en/products/vegetation/land-surface-phenology-2014-present-raster-300m-global-yearly-version-2)

Land Surface Phenology (LSP) is the term for land surface vegetation phenology estimated from remotely sensed data. It involves the analysis of time series of vegetation indices, which provide quantitative measures of green biomass and photosynthetic activity. LSP is an invaluable indicator in ecosystem studies and climate research.

[View this dataset in Copernicus Browser](https://browser.dataspace.copernicus.eu/?zoom=10&lat=41.82019&lng=12.57866&themeId=DEFAULT-THEME&datasetId=COPERNICUS_CLMS_LSP_300M_YEARLY_V2&clmsSelectedPath=Vegetation%20Phenology%20and%20Productivity%20Parameters&clmsSelectedCollection=COPERNICUS_CLMS_LSP_300M_YEARLY_V2) (Click on ‘Show latest date’ after the page loads.)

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

`bd57d759-b39b-4066-90ff-041bf183f411`

## Date range

2014 - present

## Bands

| Name | Description | Units | Source format | Range | Scaling | Offset |
| --- | --- | --- | --- | --- | --- | --- |
| TPROD\_S2 | Growing season integral computed as the time-integrated Plant Phenology Index values between the dates of the season start and end. | m2 × m-2 × day | INT16 | 0.0-2000.0 | 1 | 0 |
| LENGTH\_S2 | Number of days between the start and the end of the growing season. | Day | INT16 | 0.0-730.0 | 1 | 0 |
| SOSV\_S2 | Value of the Plant Phenology Index at the start of the vegetation growing season. | PPI unit m2 × m-2 | INT16 | 0.0-5000.0 | 1/1000 | 0 |
| RSLOPE\_S1 | Absolute value of the decreasing rate of Plant Phenology Index during vegetation green-down. | m2 × m-2 × day-1 | INT16 | -1000.0-1000.0 | 1/1000 | 0 |
| LENGTH\_S1 | Value of the increasing rate of Plant Phenology Index during vegetation green-up. | Day | INT16 | 0.0-730.0 | 1 | 0 |
| LSLOPE\_S2 | Value of the increasing rate of Plant Phenology Index during vegetation green-up. | m2 × m-2 × day-1 | INT16 | -1000.0-1000.0 | 1/1000 | 0 |
| AMPL\_S2 | Difference between the Season Maximum value and the Season Minimum Value. | PPI unit m2 × m-2 | INT16 | 0.0-5000.0 | 1/1000 | 0 |
| QA\_S2 | Indicate the quality of the start, peak and end of the growing season, as well as the overall quality of the three phases, in a form of a certainty level. | - | UINT8 | — | 1 | 0 |
| SPROD\_S1 | Growing season integral computed as the time-integrated Plant Phenology Index values between the dates of the season start and end minus their base level value. | m2 × m-2 × day | INT16 | 0.0-2000.0 | 1 | 0 |
| LSLOPE\_S1 | Value of the increasing rate of Plant Phenology Index during vegetation green-up. | m2 × m-2 × day-1 | INT16 | -1000.0-1000.0 | 1/1000 | 0 |
| QA\_S1 | Indicate the quality of the start, peak and end of the growing season, as well as the overall quality of the three phases, in a form of a certainty level. | - | UINT8 | — | 1 | 0 |
| EOSD\_S2 | Day of the year when the vegetation growing season ends in the time profile of the Plant Phenology Index. | Day-Of-Year | INT16 | 0.0-730.0 | 1 | 0 |
| MAXV\_S2 | Maximum value that the Plant Phenology Index reaches during the vegetation growing season i.e. value of the Plant Phenology Index at the maximum season date. | PPI unit m2 × m-2 | INT16 | 0.0-5000.0 | 1/1000 | 0 |
| MAXD\_S2 | Day of the year in the vegetation growing season when the Plant Phenology Index reaches its maximum value. | Day-Of-Year | INT16 | 0.0-366.0 | 1 | 0 |
| MINV\_S2 | The average of the Plant Phenology Index value of the minima on left and right sides of the season. | PPI unit m2 × m-2 | INT16 | 0.0-5000.0 | 1/1000 | 0 |
| EOSV\_S2 | Value of the Plant Phenology Index at the end of the vegetation growing season. | PPI unit m2 × m-2 | INT16 | 0.0-5000.0 | 1/1000 | 0 |
| SOSD\_S2 | Day of the year when the vegetation growing season starts in the time profile of the Plant Phenology Index. | Day-Of-Year | INT16 | -365.0-365.0 | 1 | 0 |
| SOSD\_S1 | Day of the year when the vegetation growing season starts in the time profile of the Plant Phenology Index. | Day-Of-Year | INT16 | -365.0-365.0 | 1 | 0 |
| EOSD\_S1 | Day of the year when the vegetation growing season ends in the time profile of the Plant Phenology Index. | Day-Of-Year | INT16 | 0.0-730.0 | 1 | 0 |
| RSLOPE\_S2 | Absolute value of the decreasing rate of Plant Phenology Index during vegetation green-down. | m2 × m-2 × day-1 | INT16 | -1000.0-1000.0 | 1/1000 | 0 |
| SOSV\_S1 | Value of the Plant Phenology Index at the start of the vegetation growing season. | PPI unit m2 × m-2 | INT16 | 0.0-5000.0 | 1/1000 | 0 |
| SPROD\_S2 | Growing season integral computed as the time-integrated Plant Phenology Index values between the dates of the season start and end minus their base level value. | m2 × m-2 × day | INT16 | 0.0-2000.0 | 1 | 0 |
| TPROD\_S1 | Growing season integral computed as the time-integrated Plant Phenology Index values between the dates of the season start and end. | m2 × m-2 × day | INT16 | 0.0-2000.0 | 1 | 0 |
| MAXD\_S1 | Day of the year in the vegetation growing season when the Plant Phenology Index reaches its maximum value. | Day-Of-Year | INT16 | 0.0-366.0 | 1 | 0 |
| MINV\_S1 | The average of the Plant Phenology Index value of the minima on left and right sides of the season. | PPI unit m2 × m-2 | INT16 | 0.0-5000.0 | 1/1000 | 0 |
| EOSV\_S1 | Value of the Plant Phenology Index at the end of the vegetation growing season. | PPI unit m2 × m-2 | INT16 | 0.0-5000.0 | 1 | 0 |
| MAXV\_S1 | Maximum value that the Plant Phenology Index reaches during the vegetation growing season i.e. value of the Plant Phenology Index at the maximum season date. | PPI unit m2 × m-2 | INT16 | 0.0-5000.0 | 1/1000 | 0 |
| AMPL\_S1 | Difference between the Season Maximum value and the Season Minimum Value. | PPI unit m2 × m-2 | INT16 | 0.0-5000.0 | 1/1000 | 0 |

## Evalscript

**[Example scripts for this product.](https://github.com/eu-cdse/sentinel-hub-custom-scripts/tree/main/clms/bio-geophysical-parameters/vegetation/vegetation-phenology-and-productivity-parameters/lsp_global_300m_yearly_v2)**

Use the link above to access dedicated Evalscript examples for this product in the Copernicus Data Space Ecosystem Sentinel Hub Custom Scripts repository.

An Evalscript (or “custom script”) is a piece of Javascript code which defines how the data shall be processed by Sentinel Hub and what values the service shall return. It is a required part of any [process](../../../../../../../APIs/SentinelHub/Process.html), [batch processing](../../../../../../../APIs/SentinelHub/BatchV2.html) or [OGC request](../../../../../../../APIs/SentinelHub/OGC.html).

Evalscripts can use any JavaScript function or language structures, along with certain [utility functions](../../../../../../../APIs/SentinelHub/Evalscript/Functions.html) we provide for your convenience. For running evalscripts we use the [Chrome V8](https://v8.dev/) JavaScript engine.