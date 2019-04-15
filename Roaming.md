Roaming data are GPS events collected at a high frequency used to profile daily users' movements.

The following table provides an overview of the fields that are collected and transmitted to SingleSpot Partners.

|Parameter|Description|Type|Example|
|---|---|---|---|
|`idfa`|Advertising identifier (IDFA/GAID)|String (UUID)|`6a490c00-6c0f-49ab-9982-d932b5db60e9`|
|`latitude`|Latitude of the device in degrees|Decimal|`48.869709 `|
|`longitude`|Longitude of the device in degrees|Decimal|`2.329978`|
|`accuracy`|The accuracy of the GPS position captured, measured in meters.|Integer|`12`|
|`local_date`|The local UTC timestamp of the device at which the location was captured.|Timestamp|`2019-01-01 01:02:03`|
|`date`|A corrected version of the UTC timestamp to avoid local time manipulations or errors that could happen on devices.|Timestamp|`2019-01-01 01:02:03`|
|`timezone`|The device timezone determined when the event was captured, in minutes.|Integer|`60`|
|`geomedia_consent`|Determined if the data can be used for targetted advertising.|Boolean|`True`|
|`geodata_consent`|Determined if the data can be used for statistical and marketing analyses.|Boolean|`False`|
|`os`|Operating system of the device.|String `[and, ios]`|`and`|
|`created_at`|Database timestamp at which the event was created.|Timestamp|`2019-01-01 01:02:03`|


## Notes
As this is a new design of the current data model, the local_date field might be missing and only the date field might be present. In this case, the date field is the local timestamp collected on the device.
