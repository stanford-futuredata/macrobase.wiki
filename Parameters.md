This document attempts to describe what the different parameters in Macrobase
mean.

The following are workload-specific parameters, and need to be specified for
every workload. These parameters do not have default values, so Macrobase will
throw an exception if these aren't specified.

- `taskName`

- `targetAttributes`

- `targetLowMetrics`

- `targetHighMetrics`

The following are generic parameters, used in both our streaming and batching
workloads.

- `minSupport`

- `minInlierRatio`

- `useZScore` and `zScore`

- `usePercentile` and `targetPercentile`

- `alphaMCD`

- `stoppingDeltaMCD`


The following are streaming-specific parameters, and make sense _only_ in
streaming workloads.

- `summaryRefreshPeriod`

- `modelRefreshPeriod`

- `useRealTimePeriod`

- `useTupleCountPeriod`

- `warmupCount`

- `decayRate`
