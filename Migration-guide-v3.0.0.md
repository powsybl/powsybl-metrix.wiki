# Breaking changes

## Java 21
PowSyBl-Metrix now only supports Java 21 and higher. Please check that your installed SDK is still compatible. 

For example, if you are using Ubuntu 20.04 LTS and the preinstalled Maven version, you will need to upgrade your Maven version too at least up to a version 3.9.x.


## Class changes
The following classes have been moved:

|Class|Old package|New package|
|-----|-----------|-----------|
|`TimeSeriesMetadataIndex`|`com.powsybl.metrix.mapping.exception`|`com.powsybl.metrix.mapping.timeseries`|
|`TimeSeriesMappingException`|`com.powsybl.metrix.mapping`|`com.powsybl.metrix.mapping.exception`|


## Method removal
The following deprecated methods were removed:
- `importTimeSeries(List<TimeSeries> timeSeriesList, int version, boolean overwriteExisting, boolean append)`
- `importTimeSeries(BufferedReader reader, boolean overwriteExisting, boolean append)`


# Deprecations

## Exceptions
The exception classes `TimeSeriesMetadataNotFoundException` and `TimeSeriesStoreNotFoundException` are now deprecated, they should be defined in the user applications.