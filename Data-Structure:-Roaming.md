##### _A.K.A Locations, GeoPositions, Signals, etc_

Roaming data are GPS events collected at a high frequency used to profile daily users' movements.

## Fields

The following table provides an overview of the fields that are collected and transmitted to SingleSpot Partners.

|Parameter|Description|Type & Example|
|:---:|:---:|:---:|
|sptId|Custom identifier due to [GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation) in case of ad opt-out.|String (UUID)<br>`6a490c00-6c0f-49ab-`<br>`9982-d932b5db60e9`|
|uuid|Advertising identifier (IDFA/GAID), `00000000-0000-0000-0000-000000000000` in case of ad opt-out in the device settings.|String (UUID)<br>`6a490c00-6c0f-49ab-`<br>`9982-d932b5db60e9`|
|latitude|Latitude of the device in degrees|Decimal<br>`48.869709 `|
|longitude|Longitude of the device in degrees|Decimal<br>`2.329978`|
|accuracy|The horizontal accuracy of the GPS position captured, measured in meters.|Integer<br>`12`|
|speed|Distance traveled between two GPS position over the time between the two signals.|Float<br>`4.8217325`|
|iabConsentString|Compressed/Binary representation of the consents given by the device user. More information about IAB format specifications [here](https://github.com/InteractiveAdvertisingBureau/GDPR-Transparency-and-Consent-Framework).|String<br>`BOr34J6Or34NUDUAWBENC0-AAAAtGAFACEAHwAjgBswEcg`|
|systemVersion|Revision number which represents the operating system's version running at the moment.|String<br>`13.2.2`|
|deviceModel|The model and manufacturer as given by the device operating system.|String<br>`Sony J9210`|
|eventDate|The timestamp collected from the operating system when the location was captured (YYYY-MM-DD + [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) offset in the form ±HHMM).|Timestamp<br>`2019-01-01 01:02:03 +0200`|
|consentMedia|Determine wether the data can be used for targetted advertising.|Boolean<br>`True`|
|consentData|Determine wether the data can be used for statistical and marketing analyses.|Boolean<br>`False`|
|os|Operating system of the device.|String `[and, ios]`<br>`and`|
|eventId| a [Hash](https://en.wikipedia.org/wiki/Hash_function) generated from some attributes listed above for each data point.|String<br>`3d7f5562148a5d8ea8c9b`<br>`fb775d08a53f1a42049`|


## File format

The default format is **JSON** and the default encryption is **gzip**. If you are interested in any other formats or encryption, please contact [Singlespot](mailto:support@singlespot.com) to asses the feasibility and pricing.