# Raymond Hung

Data engineer interested in query engines, columnar storage, and distributed systems. In my own time I contribute to open source data systems, mostly [Apache DataFusion](https://github.com/apache/datafusion) and [arrow-rs](https://github.com/apache/arrow-rs) in Rust.

[Blog](https://raymondhung.dev/) · [LinkedIn](https://www.linkedin.com/in/yuchuanhung/)

## Selected work

**Correctness**

- Fixed wrong query results when an aggregate groups by columns that share a name and feeds a partitioned hash join ([datafusion#27529](https://github.com/apache/datafusion/pull/27529))
- Fixed outer sort-merge joins failing when a join filter reads NULL-padded columns ([datafusion#26027](https://github.com/apache/datafusion/pull/26027))
- Fixed `HashJoinExec` probe metrics that were wrong when one probe batch produced several output chunks ([datafusion#25272](https://github.com/apache/datafusion/pull/25272))

**Performance**

- Specialized the `scatter` kernel by type, making `CASE` divide-by-zero protection 1.5–2.5x faster in benchmarks when the data contains zeros ([datafusion#20498](https://github.com/apache/datafusion/pull/20498))
- Reused cached dictionary slots across batches in vectorized group-by comparison ([datafusion#25652](https://github.com/apache/datafusion/pull/25652))
- Stopped Comet's native Parquet writer from creating one row group per batch on HDFS ([datafusion-comet#7936](https://github.com/apache/datafusion-comet/pull/7936))

**Features**

- Added a builder API for Parquet Bloom filter properties ([arrow-rs#9877](https://github.com/apache/arrow-rs/pull/9877), [write-up](https://raymondhung.dev/posts/2026-11-arrow-rs-bloom-filter-builder/))
- Added Spark-compatible `json_tuple` ([datafusion#20412](https://github.com/apache/datafusion/pull/20412), [write-up](https://cutechuanchuan.github.io/posts/datafusion-json-tuple/)) and `size` ([datafusion#19592](https://github.com/apache/datafusion/pull/19592))

All merged PRs: [DataFusion](https://github.com/apache/datafusion/pulls?q=is%3Apr+author%3ACuteChuanChuan+is%3Amerged) · [arrow-rs](https://github.com/apache/arrow-rs/pulls?q=is%3Apr+author%3ACuteChuanChuan+is%3Amerged) · [Comet](https://github.com/apache/datafusion-comet/pulls?q=is%3Apr+author%3ACuteChuanChuan+is%3Amerged) · [Ballista](https://github.com/apache/datafusion-ballista/pulls?q=is%3Apr+author%3ACuteChuanChuan+is%3Amerged) · [Iceberg](https://github.com/apache/iceberg/pulls?q=is%3Apr+author%3ACuteChuanChuan+is%3Amerged)

## Interested in

Join execution, dynamic filter pushdown and spilling in DataFusion.

## Tech stack

- **Languages:** Rust, Python, Scala
- **Data:** Spark, Iceberg, Kafka
