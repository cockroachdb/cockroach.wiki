
_Please note that the roadmap is intended to provide high-level visibility into the short-term direction of the product. This can change at any time._

# 2.1 Product Roadmap Highlights
Below you'll find the features we plan to deliver in the 2.1 release of CockroachDB. Note this does not include the work we are doing to improve performance and stability. Those efforts can be found in our GitHub. 

## CockroachDB Core Roadmap
### SQL Updates
* **[Cost-based Query Optimizer](https://github.com/cockroachdb/cockroach/blob/e0307f6586cd6109d09319e9000901e1ad3dc997/docs/RFCS/20170908_sql_optimizer_statistics.md)** - Provide orders of magnitude query speed-ups by using statistics to improve query plan selection.
* **[ZigZag Joins](https://github.com/cockroachdb/cockroach/issues/23520)** - Efficiently calculates the cartesian product of rows to improve performance.
* **[Correlated Subqueries](https://github.com/cockroachdb/cockroach/issues/3288)** - Support subquery that uses values from the outer query. Implementing this increases our support for more ORM functionality. 
* **[Support Timetz Datatype](https://github.com/cockroachdb/cockroach/issues/20944)** - Increased SQL coverage to improve our drop-in compatibility with existing Hibernate applications

### Core Updates
* **[Load-based Splitting](https://github.com/cockroachdb/cockroach/issues/19154)** - Use per-replica load as an input for splitting a range.
* **[Read from follower with Timestamp Bound](https://github.com/cockroachdb/cockroach/issues/16593)** - Support consistent reads from a historical snapshot.

### Troubleshooting & Supportability
* **[Track and report in-flight query execution stats](https://github.com/cockroachdb/cockroach/issues/19476)** - Add more stats in our existing tracing pathway to get more insight into how queries execute.
* **[Pause / resume / cancel schema changes via SQL](https://github.com/cockroachdb/cockroach/issues/16018#issuecomment-322948046)** - Manage schema change job lifecycle
* **Persist stmtstats table results** - Store stmtstats on disk so if the database crashes or if time has passed and the cache has been cleared, developers can retroactively view query statistics.

### Other
* **[Global/ multi-region Kubernetes cluster](https://github.com/cockroachdb/docs/issues/2933)** - Support running CockroachDB in a K8 cluster across multiple regions so that a developer can have a highly available application, low latency and fault isolation
* **[CockroachDB performance optimization on Kubernetes](https://www.cockroachlabs.com/docs/stable/kubernetes-performance.html)** - Provide performance optimization suggestions to run CRDB in Kubernetes
* **[MySQL to CockroachDB via IMPORT](https://github.com/cockroachdb/cockroach/issues/25163)** -A fast and easy way to migrate from a mysql dump file to CockroachDB. 
* **V2 AWS CloudFormation Template: Secure** - Provide template for running secure dev/test CockroachDB clusters in AWS using Cockroach Labs' best practices

### Web UI
* **[Allow users to identify bottlenecks in performance due to CPU / memory / IO / network issues](https://github.com/cockroachdb/cockroach/issues/21416)** - provide better visibility into how resources are being utilized so that users can plan for adequate hardware to meet their performance needs
* **[User Authentication](https://github.com/cockroachdb/cockroach/issues/25529)** - Implement basic login (authentication) that gives logged in users the ability to access the admin UI (rather than giving everyone with the URL root access).

## Enterprise Roadmap
* **[Change Data Capture (CDC)](https://github.com/cockroachdb/cockroach/issues/2656)** - Support pushing database changes into Kafka rather than having to run periodic/polling jobs to pull data out. 
* **Point-in-time restore** - The ability to quickly rollback a table to any point in time within the garbage collection threshold (default 24h). 
* **[Distributed CSV Export](https://github.com/cockroachdb/cockroach/pull/24755)** - provide better visibility into how resources are being utilized so that users can plan for adequate hardware to hit their performance needs
* **[Encryption at Rest](https://github.com/cockroachdb/cockroach/issues/19783)** - Allow users to encrypt data on a per-store basis.
* **[Select foo Partition (p1) Syntax](https://github.com/cockroachdb/cockroach/issues/20885)** - Support querying data directly from a partition to improve performance.