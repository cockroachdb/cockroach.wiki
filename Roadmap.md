_Please note that the roadmap is intended to provide high-level visibility into the short-term direction of the product. This can change at any time._

# 19.2 Product Roadmap Highlights
Below you'll find a selection of features we plan to deliver in the next release of CockroachDB. Those efforts can be found in our GitHub. 

## CockroachDB Core Roadmap
### **SQL**
* **Improved Foreign Key Performance** - In 19.1 and older versions, CockroachDB validates FK constraints "during" inserts, updates, and deletes in-between every row changed. Postgres, most other SQL databases, and the SQL standard, require FK constraints to be validated at the end of the statement because it is more accurate (FKs should not prevent insertions mid transaction) and performant. Delaying the constraint till the end of transaction improves performance because it limits repeated checks throughout the transaction. CockroachDB’s implementation of Foreign Key constraints will now match PG and other SQL engines. Further, the CBO now plans FKs which will improve performance for both single and multi-region deployments.
* **Vectorized Execution** - Vectorized query execution uses a columnar orientation to dramatically increase query execution performance for all supported queries. In 19.2, we will be targeting the use of vectorized execution on a subset of queries. 
* **Admission Control** - Admission control limits the rate of query execution across the cluster to levels that the system can handle without significant performance degradation. Once resource limits have been reached, and the cluster is overloaded (e.g. RAM, CPU, I/O, Network), incoming queries must wait to begin execution. These queries are stalled (queued) and are admitted (that is, begin executing) when the resources become available. If the time queries spend in the queue + execution exceed a connection time limit the application requests will no longer be stalled and are outright rejected. DBAs can set when admission control will begin queuing, a maximum number of connections per node, and a query timeout. 
* **Geo-partitioning enhancements** - Geo-partitioning, the ability to provide row-level control of data, will be streamlined to work more intuitively via a number of polishing features. 
* **Cost-based Optimizer Improvements** - The CBO will improve it's cost model by being more efficiently tuned for query execution as well as incorporating a greater variety of statistics into its' model. In addition, the CBO will now plan window functions, foreign keys, and all remaining read-only components previously planned by the heuristic planner. 

### **Core**
* **Parallel Commit** - The parallel commit feature is a major optimization that halves the latency of distributed transactions, including those caused by secondary indexes. Previously, transactions would involve two synchronous rounds of replication consensus - one for write operations performed in parallel via [transaction pipelining](../v19.2/architecture/transaction-layer.html#transaction-pipelining) and then another for the commit. Now, replication for the commit runs in parallel with other write operations, avoiding an extra synchronous round trip and dramatically increasing overall transaction performance. This is achieved via a new "implicit" commit status that is nonetheless atomic and durable and that is resolved to an "explicit" status quickly for the efficiency of conflicting transactions. 
* **Atomic Rebalancing** - Atomic rebalancing increases CockroachDBs ability to be highly available and fault tolerant in the event of node failure. It does this by ensuring that the cluster is not vulnerable to unavailable data in the event of a node failure during rebalancing. This is particularly relevant when protecting against outage of an availability zone or region.
* **Better insight into constraint conformance** - Users can tell if their cluster is in a healthy state based on the status of conformance to constraints like zone configurations, lease preferences, and replica diversification so that they can gain confidence in CRDB and take action should the exposed status warrant changes to return to a healthy state. As a result of this work, users will be able to know if geo-partitioning + zone configuration changes have taken effect so that they can create automated test scripts to verify and confirm that CRDB is highly available. 
### **Web UI**
* **Logical Query Plans in the Web UI**- users can now view the execution plan for their query in the UI, giving them greater control over how it will be executed and helping to identify bottlenecks.

## CockroachDB Enterprise Roadmap
* **Change Data Capture (CDC)** - In 


### **Security**
* **GSSAPI (Kerberos) Authentication for LDAP/Active Directory**- CockroachDB now supports integration with Kerberos, a common enterprise-level authentication protocol. Users can use their corporate credentials to access CockroachDB according to their pre-configured access level.
* **Encryption at Rest**- CockroachDB now fully supports the ability to encrypt data while it is stored on disk without requiring changes to client applications for enterprise users.

## Managed CockroachDB Roadmap
* **Self-service UI for managed CockroachDB** - For new and existing managed customers, request a single tenant, managed CockroachDB cluster that runs Enterprise CockroachDB, with automatic machine provisioning, software upgrades, and automatic backups