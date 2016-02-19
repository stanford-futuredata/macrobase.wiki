This document attempts to describe the important parameters in Macrobase that
affect its behavior.

We first describe workload-specific parameters, that _need_ to be specified for
every workload. These parameters do not have default values, so Macrobase will
throw an exception if these aren't specified.

- `taskName`: Human-readable task name, used to identify the workload.

- `targetAttributes`: List of attributes that we're going to group by. These
must be categorical.

- `targetLowMetrics`: List of metrics that we're interested in analyzing.
These metrics have _low_ values, and so we label them as low so that Macrobase's
outlier detection algorithms can gain more separation by looking at their
reciprocals.

- `targetHighMetrics`: List of metrics that we're interested in analyzing. These
metrics have _high_ values, and can be easily separated as is.

All metrics must be floating point numbers.

- `baseQuery`: Query used to specify input data source. Can be used to restrict
the rows or columns Macrobase needs to look at.

The following are generic parameters, used in both our streaming and batching
workloads.

- `minSupport`: Only attributes (or groups of attributes) that have
relative count greater than this value are returned.

- `minInlierRatio`: Only attributes (or groups of attributes) that occur
in the outliers `minInlierRatio` more times than in the inliers are returned.

- `useZScore` and `zScore`: Use a specific zScore threshold to distinguish the
outliers from the inliers. The zScore is as defined by the detection mechanism's
`getZScoreEquivalent` method.

- `usePercentile` and `targetPercentile`: Use a specified percentile threshold to
distinguish the outliers from the inliers. If `targetPercentile` is set to `99%`,
then all points with scores greater than the score of the `99%`th point are flagged
as outliers.

- `alphaMCD`": This is a *MCD-only* parameter. It is used to control the size of
the cloud of points sampled from the entire dataset of points. In the first
example described
[here](https://tr8dr.wordpress.com/2010/09/24/minimum-covariance-determination/)
, `alphaMCD = 0.9`, for example.

- `stoppingDeltaMCD`: This is again a *MCD-only* parameter. It is used to control
the stopping condition in the training phase of MCD.


The following are streaming-specific parameters, and make sense _only_ in
streaming workloads.

- `inputReservoirSize`: Controls the number of points we sample from the
input data stream. Whenever we train our outlier detection model, we use
the tuples that are currently in the input reservoir. The larger this parameter,
the more context our detection algorithms will have in the training phase. (and
consequently, the longer the training phase will take)

- `scoreReservoirSize`: Controls the number of points we sample from the
scored data stream. Used to estimate the threhold score when `usePercentile`
(described above) is set to `true`. The larger this parameter, the more accurate
the chosen threshold will be. (although we would need to spend more time keeping
the reservoir sorted)

- `summaryRefreshPeriod`: Unused parameter.

- `modelRefreshPeriod`: Controls how frequently the model needs to be refreshed.
Could be a time (in case `useRealTimePeriod` is set to `true`) or a tuple count
(in case `useTupleCountPeriod` is set to `true`).

- `useRealTimePeriod`: If true, we re-train the model at regular periods of time.

- `useTupleCountPeriod`: If true, we-retrain the model at regular tuple counts.

- `warmupCount`: Model is initialized after `warmupCount` tuples filter into the
system. After `warmupCount` tuples enter the system, the system retrains the model
periodically, depending on the settings of `modelRefreshPeriod`, `useRealTimePeriod`
and `useTupleCountPeriod`.

- `decayRate`: Controls how much old tuples are discounted. The lower this parameter
value, the less importance we give to older tuples, and more importance we give
to newer tuples.
