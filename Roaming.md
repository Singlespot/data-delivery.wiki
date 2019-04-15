Roaming data are GPS events collected at a high frequency used to profile daily users movements.

The following table provides an overview of the fields that are collected and transmitted to Singlespot Partners.

|Parameter|Description|Type|Example Android|Example iOS|
|---|---|---|---|---|
|`idfa`|Advertising identifier (IDFA/GAID)|String (UUID)|`6a490c00-6c0f-49ab-9982-d932b5db60e9`|`BD697556-5C6C-44EC-9848-06F019784D74`|
|`latitude`|Latitude of the device in degrees|Decimal|`48.869709 `|`48.869709 `|
|`longitude`|Longitude of the device in degrees|Decimal|`2.329978`|`2.329978`|
|`accuracy`|The accuracy of the GPS position captured, measured in meters.|Integer||`35`|
|`local_date`|The local UTC timestamp of the device at which the location was captured.|Timestamp|`2019-01-01 01:02:03`|`2019-01-01 01:02:03`|
|`date`|A corrected version of the UTC timestamp to avoid local time manipulations or errors that could happen on devices.|Timestamp|`2019-01-01 01:02:03`|`2019-01-01 01:02:03`|
|`timezone`|The device timezone determined when the event was captured, in minutes.|Integer|60|60|
|`geomedia_consent`|Determined if the data can be used for targetted advertising.|Boolean|`True`|`True`|
|`geodata_consent`|Determined if the data can be used for statistic analysis and marketting purposes.|Boolean|`False`|`False`|
|`os`|Operating system of the device.|String `[and, ios]`|`and`|`ios`|
|`created_at`|Database timestamp at which the event was created.|Timestamp|`2019-01-01 01:02:03`|`2019-01-01 01:02:03`|

As this is a new design of the current dat model, the local_date field might be missing and only the date field migth be present. In this case, the date field is the local timestamp collected on the device.