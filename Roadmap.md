
_Please note that the roadmap is intended to provide high-level visibility into the short term direction of the product. This can change at any time._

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