Below is the roadmap for our 1.1 release. 

_Please note that the roadmap is intended to provide high-level visibility into the short term direction of the product. This can change at any time._

# 1.1 Product Roadmap

## Core Roadmap
While the theme of 1.0 was production readiness, in the 1.1 we’re focused on ruggedizing the product and improving the production experience for operators and developers

### Ruggedization

* Faster DROP and TRUNCATE table - Improve the speed and reliability of drop and truncate table

* Reduce to recovery after chaos events - Improve the speed at which we recover from Chaos events without impacting traffic. 

* Improve schema change backfill performance - Improve speed of schema changes by an order of magnitude. 

* Support distributed OUTER JOIN, UNION, INTERSECT, EXCEPT  - Increase DistSQL feature parity by adding these operations.

* Plan queries with merge joins - Allow merge joins to be used in distributed queries.

* Other performance improvements - ex. improved rebalancing heuristics, fixes for 99%-tile latencies, and correcting performance degradations.

### Improved production operations

* Explicit cluster “init” - a new init command to be run after nodes have been
started, to take the place of automatic bootstrapping on a node with no join flags.

* Decommissioning (removing) a node - Enable a node to be permanently removed from a cluster.

* Network diagnostics - Provide a network diagnostics tool that checks: DNS resolution, Ping connectivity, latencies, etc.

* Inspect and cancel running queries via CLI - Provide ability to manage queries 

* Inspect connected sessions on a cluster via CLI - Provide ability to list sessions

* Track and report in-flight query execution stats - Add more stats to provide more insight into how queries execute. 

* Read-only Jobs Table in the Admin UI - Component for visualizing running jobs and their status.

* User Authentication in the Admin UI - basic login for the admin UI. 

### Improved developer experience

* Iterate on Hibernate - Improve support for the popular Java ORM

* Enable storing non-PK ARRAY columns. - Support PostgreSQL array types and operations.

* Provide a native UUID column type - Improves our support for SQLAlchemy ORM

## Enterprise Roadmap
In the 1.1 release, we are improving our distributed backup and restore story and providing more ways for teams to minimize downtime for their mission critical apps.

* Improve performance on restore (i.e. RocksDB AddFile) - Improve distributed restore performance

* Pause / resume / cancel jobs via CLI - Manage backup/restore job lifecycle

* Distributed bulk ingest via CSV - Improve the speed at which we load data into an empty cluster.

* Point in time rollback - The ability to quickly rollback a table (or parts of a table?) to any point in time within the garbage collection threshold (default 24h).

* Backup and restore jobs in the Admin UI (read only) - Provide the ability for users to see which distributed backup and restore jobs are running.


