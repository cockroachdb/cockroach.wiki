Below is the roadmap for our 1.1 release. 

_Please note that the roadmap is intended to provide general guidance into the short term direction of the product. This can change at any time._

# 1.1 Product Roadmap

## Core Roadmap

TBD

## Enterprise Roadmap
In the 1.1 release, we are improving our distributed backup and restore story and providing more ways for teams to minimize downtime for their mission critical apps.

* Improve performance on restore (i.e. RocksDB AddFile) - Improve distributed restore performance

* Pause / resume / cancel jobs via CLI - Manage backup/restore job lifecycle

* Distributed bulk ingest via CSV - Improve the speed at which we load data into an empty cluster.

* Point in time rollback - The ability to quickly rollback a table (or parts of a table?) to any point in time within the garbage collection threshold (default 24h).

* Backup and restore jobs in the Admin UI (read only) - Provide the ability for users to see which distributed backup and restore jobs are running along with the information they need to manage them via the command line. 


