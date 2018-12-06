
_Please note that the roadmap is intended to provide high-level visibility into the short-term direction of the product. This can change at any time._

# 2.2 Product Roadmap Highlights
Below you'll find a selection of features we plan to deliver in the next release of CockroachDB. Those efforts can be found in our GitHub. 

## CockroachDB Core Roadmap
### SQL Updates
* **[Cost-based Query Optimizer](https://github.com/cockroachdb/cockroach/blob/e0307f6586cd6109d09319e9000901e1ad3dc997/docs/RFCS/20170908_sql_optimizer_statistics.md)** - Provide orders of magnitude query speed-ups by using statistics to improve query plan selection.
* **[Support remaining read-only features for cost-based optimizer](https://github.com/cockroachdb/cockroach/issues/32882)**
* **[Support mutations/CRUD in cost-based optimizer](https://github.com/cockroachdb/cockroach/issues/32884)**
* **[Support hints for the cost-based optimizer](https://github.com/cockroachdb/cockroach/issues/19117)**
* **[Include automatic statistics into planning decisions made by the cost-based optimizer](https://github.com/cockroachdb/cockroach/issues/24586)**
* **[Correlated Subqueries](https://github.com/cockroachdb/cockroach/issues/3288)** - Support subquery that uses values from the outer query. Implementing this increases our support for more ORM functionality. 
* **[Support the creation of a Query Plan Cache](https://github.com/cockroachdb/cockroach/issues/32886)**

### Core Updates
* **[Read-from-follower with Timestamp Bound](https://github.com/cockroachdb/cockroach/issues/16593)** - Support consistent reads from a historical snapshot.
* **[Load-based splitting](https://github.com/cockroachdb/cockroach/issues/19154)** - Automatically split new tables to reduce contention and improve performance 
* **[Parallel Commits](https://github.com/cockroachdb/cockroach/issues/30999)** - Improve secondary index performance by cutting the commit latency for the final batch of a transaction in half, from two rounds of consensus down to one through the introduction of a new transaction status STAGED which can be written in parallel with the final batch.

### Operational Usability
* **[Cancel schema changes via SQL](https://github.com/cockroachdb/cockroach/issues/16018#issuecomment-322948046)** - Manage schema change job lifecycle
* Ability to control the impact of jobs on foreground traffic

### Bulk IO
* **[MySQL and PostgreSQL to CockroachDB via IMPORT](https://github.com/cockroachdb/cockroach/issues/25163)** -A fast and easy way to migrate from a MySQL or PG dump file to CockroachDB. 
* Incremental IMPORT (append to existing tables) - Enable users to execute IMPORT statements to efficiently load large amounts of data into tables that already exist.

### Web UI
* Allow users to view query plans - We will be adding [logical](https://github.com/cockroachdb/cockroach/pull/28603) and physical query plans to the Statement details page in the Web UI
* UI Alerting - Guide users' attention to problems and actionable solutions in the UI

## Enterprise Roadmap
* **[Change Data Capture (CDC)](https://www.cockroachlabs.com/docs/v2.1/change-data-capture.html)** - Support pushing database changes into Kafka rather than having to run periodic/polling jobs to pull data out. 
* Allow users to see historical statement performance in the Web UI
* Group statements by a transaction in the Web UI
### Security
* **[Encryption at Rest](https://github.com/cockroachdb/cockroach/issues/19783)** - Allow users to encrypt data on a per-store basis.
* GSSAPI (Kerberos) Authentication for LDAP/Active Directory

## Managed CockroachDB
* **Self-service UI for managed CockroachDB** - For new and existing managed customers, request a single tenant, managed CockroachDB cluster that runs Enterprise CockroachDB, with automatic machine provisioning, software upgrades, and automatic backups