# Breaking changes

## Metrix class refactoring
The Metrix public constructor has changed from
```java
public Metrix(Reader remedialActionsReader, ReadOnlyTimeSeriesStore store, ReadOnlyTimeSeriesStore resultStore,
                  ZipOutputStream logArchive, ComputationManager computationManager,
                  MetrixAppLogger logger, MetrixAnalysisResult analysisResult)
```
to
```java
public Metrix(Reader remedialActionsReader, ReadOnlyTimeSeriesStore store, ReadOnlyTimeSeriesStore resultStore,
                  ZipOutputStream logArchive, ToolRunningContext context,
                  MetrixAppLogger logger, MetrixAnalysisResult analysisResult)
```
If you call it, you have to change the `ComputationManager computationManager` parameter to a `ToolRunningContext context` parameter. For example:
```java
// Old version
new Metrix(remedialActionsReaderForRun, store, resultStore, logArchive, context.getLongTimeExecutionComputationManager(), logger, analysisResult)

// New version
new Metrix(remedialActionsReaderForRun, store, resultStore, logArchive, context, logger, analysisResult)
```
