# Breaking changes

## FileSystemTimeSeriesStore

The class `FileSystemTimeseriesStore` has been renamed `FileSystemTimeSeriesStore`.

The method `FileSystemTimeSeriesStore.importTimeSeries(List, int, boolean, boolean)` is now deprecated. You should instead use `FileSystemTimeSeriesStore.importTimeSeries(List, int, ExistingFiles)`.