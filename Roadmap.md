
_Please note that the roadmap is intended to provide high-level visibility into the short-term direction of the product. This can change at any time._

# 2.1 Product Roadmap Highlights
Below you'll find the features we plan to deliver in the 2.1 release of CockroachDB. Note this does not include the work we are doing to improve performance and stability. Those efforts can be found in our GitHub. 

## CockroachDB Core Roadmap
### SQL Updates
* **[Cost-based Query Optimizer](https://github.com/cockroachdb/cockroach/blob/e0307f6586cd6109d09319e9000901e1ad3dc997/docs/RFCS/20170908_sql_optimizer_statistics.md)** - Provide orders of magnitude query speed-ups by using statistics to improve query plan selection.
* **Zigzag Joins** 
* **Correlated subqueries**
* **Support timetz datatype**

### Core Updates
* **Load-based splitting**
* **Read from follower with timestamp bound**

### Troubleshooting & Supportability
* **Track and report in-flight query execution stats**
* **Pause / resume / cancel schema changes via SQL**
* **Persist stmtstats table results** 

### Other
* **V2 AWS CloudFormation Template: Secure** - Provide template for running secure dev/test CockroachDB clusters in AWS using Cockroach Labs' best practices
* **Global / Multi-DC Kubernetes configurations** - Support running CockroachDB in a K8 cluster across multiple regions so that a developer can have a highly available application, low latency and fault isolation
* **Pivotal Cloud Foundry: Service Broker GA** - Make CockroachDB Cloud foundry integration secure and available on the Pivnet marketplace. 
* **Package Managers** - Support deployment of CockroachDB via DEB and RPM

### Web UI
* **Allow users to identify bottlenecks in performance due to CPU / memory / IO / network issues**
**User Authentication**

## Enterprise Roadmap
* **Change Data Capture (CDC)** - Support pushing database changes into Kafka rather than having to run periodic/polling jobs to pull data out. 
* **Point-in-time restore** - The ability to quickly rollback a table to any point in time within the garbage collection threshold (default 24h). 
* **Distributed CSV Export**
* **Encryption at Rest** - Allow users to encrypt data on a per-store basis.
* **SELECT foo PARTITION (p1) syntax**