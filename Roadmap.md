
_Please note that the roadmap is intended to provide high-level visibility into the short-term direction of the product. This can change at any time._

# 2.2 Product Roadmap Highlights
Below you'll find a selection of features we plan to deliver in the next release of CockroachDB. Those efforts can be found in our GitHub. 

## CockroachDB Core Roadmap
### SQL Updates
* **[Cost-based Query Optimizer](https://github.com/cockroachdb/cockroach/blob/e0307f6586cd6109d09319e9000901e1ad3dc997/docs/RFCS/20170908_sql_optimizer_statistics.md)** - Provide orders of magnitude query speed-ups by using statistics to improve query plan selection.
* **[Correlated Subqueries](https://github.com/cockroachdb/cockroach/issues/3288)** - Support subquery that uses values from the outer query. Implementing this increases our support for more ORM functionality. 

### Core Updates
* **[Read from follower with Timestamp Bound](https://github.com/cockroachdb/cockroach/issues/16593)** - Support consistent reads from a historical snapshot.

### Troubleshooting & Supportability
* **[Cancel schema changes via SQL](https://github.com/cockroachdb/cockroach/issues/16018#issuecomment-322948046)** - Manage schema change job lifecycle

### Other
* **Self-service UI for managed CockroachDB** - For new and existing managed customers, request a single tenant, managed CockroachDB cluster that runs Enterprise CockroachDB, with automatic machine provisioning, software upgrades, and automatic backups

* **[MySQL and PostgreSQL to CockroachDB via IMPORT](https://github.com/cockroachdb/cockroach/issues/25163)** -A fast and easy way to migrate from a MySQL or PG dump file to CockroachDB. 

### Web UI

## Enterprise Roadmap
* **[Change Data Capture (CDC)](https://www.cockroachlabs.com/docs/v2.1/change-data-capture.html)** - Support pushing database changes into Kafka rather than having to run periodic/polling jobs to pull data out. 
* **[Encryption at Rest](https://github.com/cockroachdb/cockroach/issues/19783)** - Allow users to encrypt data on a per-store basis.
