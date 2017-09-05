
_Please note that the roadmap is intended to provide high-level visibility into the short term direction of the product. This can change at any time._

# 1.1 Product Roadmap Highlights

## Core Roadmap

While the theme of 1.0 was production readiness, in the 1.1 we’re focused on ruggedizing the product and improving the production experience for operators and developers

### Ruggedization

* Faster DROP and TRUNCATE table - Improve the speed and reliability of drop and truncate table

* Reduce time to recovery after chaos events - Improve the speed at which we recover from Chaos events without impacting traffic.

* Improve schema change backfill performance - Improve speed of schema changes by an order of magnitude.

* Support distributed OUTER JOIN, UNION, INTERSECT, EXCEPT - Increase DistSQL feature parity by adding these operations.

* Plan queries with merge joins - Allow merge joins to be used in distributed queries.

* Other performance improvements - ex. improved rebalancing heuristics, fixes for 99%-tile latencies, and correcting performance degradations.

### Improved production operations

* Inspect and cancel running queries via CLI - Provide ability to manage queries

* Inspect connected sessions on a cluster via CLI - Provide ability to list sessions

* Explicit cluster “init” - a new init command to be run after nodes have been started, to take the place of automatic bootstrapping on a node with no join flags.

* Distributed bulk ingest via CSV - Enables fast migrations from other databases.

* Decommissioning (removing) a node - Enable a node to be permanently removed from a cluster.

* Network diagnostics - Provide a network diagnostics tool that checks: DNS resolution, Ping connectivity, latencies, etc.

* Track and report in-flight query execution stats - Add more stats to provide more insight into how queries execute.

* Read-only Jobs Table in the Admin UI - Component for visualizing running jobs and their status.

* User Authentication in the Admin UI - basic login for the admin UI.

### Improved developer experience

* Iterate on Hibernate - Improve support for the popular Java ORM

* Enable storing non-PK ARRAY columns. - Support PostgreSQL array types and operations.

* Provide a native UUID column type - Improves our support for SQLAlchemy ORM

* Provide support for Flyway to simplify migrations for Java developers.

* ActiveRecord support for Rails 4 (we already support Rails 5)

## Enterprise Roadmap

In the 1.1 release, we are improving our distributed backup and restore story and providing more ways for teams to minimize downtime for their mission critical apps.

* Improve performance on restore (i.e. RocksDB AddFile) - Improve distributed restore performance

* Pause / resume / cancel jobs via CLI - Manage backup/restore job lifecycle

* Backup and restore jobs in the Admin UI (read only) - Provide the ability for users to see which distributed backup and restore jobs are running.

# 1.2 Product Roadmap Highlights
Below you'll find the features we plan to deliver in the 1.2 release of CockroachDB. Note this does not include the work we are doing to improve performance and stability. Those efforts can be found in our GitHub. 

## Core Roadmap

### SQL Updates
* **JSON support** - Better support unstructured data by storing, validating, indexing, and performing operations on JSON documents. 

* **Row-level CASCADE (ON DELETE/UPDATE)** - Give users more power to maintain the integrity of their database by automatically deleting or updating rows when the rows on which they depend change. 

* **SQL sequences** - Support objects that generate sequential integers according to some rule. 

* **Support inet and cidr data types** - Improve support for ip addresses. 

* **Query optimizer hints** - Give users the ability to control query plans to improve the performance of certain queries. 

* **Support UNION, INTERSECT, EXCEPT for distributed queries** - Increase DistSQL feature parity.

* **Support LIMIT for distributed queries** - Speed up queries that can be satisfied with a small fraction of the ranges for the specified tables.

### Integrations

* **Change Data Capture (CDC)** - Support pushing database changes into another system (ex via ETL pipeline using something like Kafka) rather than having to run periodic/polling jobs to pull data out. 

### Troubleshooting & Supportability
* **Pause / resume / cancel schema changes via SQL** - Provide ability to manage in-flight schema changes
 
* **Pause / resume / cancel import via SQL** - Provide ability to manage in-flight imports 

* **Visual query plan** - Generate a query plan that shows how queries are executed

### Admin UI
* **Cluster Visualization: General Overview** - Provide a visual overview for a cluster so people can understand the value proposition and quickly resolve problems.

* **User Authentication in the Admin UI** - Enable users to config basic login for the admin UI.

* **Graph event annotations** - Place markers on graphs that reveal when events occur. 

* **Zoom on time scale** - Allow click and drag navigation of time series metrics. Also allow panning. This should be reflected in the URL so that it is shareable.

* **Display cluster configs** - Surface important configurations (zone, cluster, network, and certs) in the admin UI. 

## Enterprise Roadmap
* **Partitioning** - This feature allows developers to specify where rows physically live using a combination of key prefixes and zone configurations (http://bit.ly/2tQ0pwD) to help their businesses comply with industry regulations, improve performance, and reduce costs. 

* **Role based access control (RBAC)** - This gives users the ability to assign permissions to groups of users rather than individuals to simplify access control.

* **Point-in-time restore** - The ability to quickly rollback a table to any point in time within the garbage collection threshold (default 24h). 