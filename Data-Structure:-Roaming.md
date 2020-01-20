##### _A.K.A Locations, GeoPositions, Signals, etc_

Roaming data are GPS events collected at a high frequency used to profile daily users' movements.

## Fields

The following table provides an overview of the fields that are collected and transmitted to SingleSpot Partners.

|Parameter|Description|Type & Example|
|---|---|---|---|
|`sptId`|Custom identifier due to RGPD in case of ad opt-out.|String (UUID)\n`6a490c00-6c0f-49ab-9982-d932b5db60e9`|
|`uuid`|Advertising identifier (IDFA/GAID), `00000000-0000-0000-0000-000000000000` in case of ad opt-out in the device settings.|String (UUID)|`6a490c00-6c0f-49ab-9982-d932b5db60e9`|
|`latitude`|Latitude of the device in degrees|Decimal|`48.869709 `|
|`longitude`|Longitude of the device in degrees|Decimal|`2.329978`|
|`accuracy`|The horizontal accuracy of the GPS position captured, measured in meters.|Integer|`12`|
|`speed`||||
|`iabConsentString`||||
|`systemVersion`||||
|`deviceModel`||||
|`eventDate`|The timestamp of the device at which the location was captured.|Timestamp|`2019-01-01 01:02:03`|
|`consentMedia`|Determined if the data can be used for targetted advertising.|Boolean|`True`|
|`consentData`|Determined if the data can be used for statistical and marketing analyses.|Boolean|`False`|
|`os`|Operating system of the device.|String `[and, ios]`|`and`|
|`eventId`| Hash generated from a couple of attributes listed above.|String|`3d7f5562148a5d8ea8c9bfb775d08a53f1a42049`|


## File format

The default format is **json** and the default encryption is **gzip**. If you are interested in any other formats or encryption, please contact [Singlespot](mailto:support@singlespot.com) to asses the feasability and pricing.