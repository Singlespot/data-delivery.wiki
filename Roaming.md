Roaming data are GPS events collected at a high frequency used to profile daily users movements.

The following table provides an overview of the fields that are collected and transmitted to Singlespot Partners.

|Parameter|Description|Type|Example Android|Example iOS|
|---|---|---|---|---|
|`idfa`|Advertising identifier (IDFA/GAID)|String (UUID)|`6a490c00-6c0f-49ab-9982-d932b5db60e9`|`BD697556-5C6C-44EC-9848-06F019784D74`|
|`latitude`|Latitude of the device in degrees|Decimal|`48.869709 `|`48.869709 `|
|`longitude`|Longitude of the device in degrees|Decimal|`2.329978`|`2.329978`|
|`accuracy`|The accuracy of the GPS position captured, measured in meters.|Integer||`35`|
|`local_date`|The local UTC timestamp of the device at which the location was captured.|Timestamp|`2019-01-01 01:02:03`|`2019-01-01 01:02:03`|
|`date`|A corrected UTC timestamp of the event in order to avoid errors due to devices prone to time manipulation or errors.|Timestamp|`2019-01-01 01:02:03`|`2019-01-01 01:02:03`|
|`timezone`|The event timezone determined, in minutes.|Integer|60|60|
|`geomedia_consent`||Boolean|`True`|`True`|
|`geodata_consent`||Boolean|`False`|`False`|
|`os`|Operating system of the device.|String `[and, ios]`|`and`|`ios`|
|`created_at`|Database timestamp at which the event was created.|Timestamp|`2019-01-01 01:02:03`|`2019-01-01 01:02:03`|

|`custom_attributes`|A custom optional map of additional data, not used so far|Map<String, String>|||