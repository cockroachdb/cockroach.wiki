A good starting point is Andy Pavlo's ["What's New with NewSQL"](http://15721.courses.cs.cmu.edu/spring2016/papers/pavlo-newsql2015.pdf) survey paper on NewSQL, which also covers the history of SQL and NoSQL databases. You might also find some [lectures](https://www.youtube.com/playlist?list=PLSE8ODhjZXjbisIGOepfnlbfxeH7TW-8O) from his [database internals class](http://15721.courses.cs.cmu.edu/spring2016/) useful, especially if you need a crash course on a specific topic like query planning or concurrency control.

Academic papers on Spanner/F1 (and related predecessors) are also a valuable resource, since Spanner was the original inspiration for CockroachDB:

* The [Spanner](http://research.google.com/archive/spanner-osdi2012.pdf) itself.
* The [F1](http://datascienceassn.org/sites/default/files/F1%20A%20Distributed%20SQL%20Database%20That%20Scales.pdf) system builds more features on top of Spanner, some of which might make it to Cockroach.
* [Online Asynchronous Schema Change in F1](http://research.google.com/pubs/pub41376.html) describes how to evolve schemas in F1.
* The Spanner paper assumes in many places an understanding of [Bigtable](http://research.google.com/archive/bigtable-osdi06.pdf
) and [Colossus](http://pages.cs.wisc.edu/~remzi/Classes/736/Spring2000/Papers/gfs-sosp2003.pdf), so you might want to read those (at least the BigTable paper for sure) before attempting to understand Spanner.

Once you get the high level picture, you might want to focus on some specific building blocks of CockroachDB in more detail. Here are some subtopics, although this section could use some more expansion.

Distributed systems lower levels:

* Raft provides the lowest level building block on which we distribute work: establishing [consensus](https://en.wikipedia.org/wiki/Consensus_(computer_science)). 
    * The [secret lives of data](http://thesecretlivesofdata.com/raft/) explains Raft through an easy-to-understand animation.
    * The [extended version of the Raft paper](https://raft.github.io/raft.pdf) is a good next step.
    * Raft's [github page](https://raft.github.io/) has an in-browser cluster that you can play around with as well as links to publications, talks, and more.
    * Many details that are omitted from the Raft paper can be found in [Diego Ongaro's PhD thesis](https://ongardie.net/var/blurbs/pubs/dissertation.pdf).
* We use [gossip](https://en.wikipedia.org/wiki/Gossip_protocol) for efficiently transmitting information as well.
    * [The Promise, and Limitations, of Gossip Protocols](http://dl.acm.org/citation.cfm?id=1317382) is a good survey of Gossip. Not everything can (or should) be gossiped, and this paper covers these tradeoffs.
* Concurrency control is best covered by Andy Pavlo's 15-721 lectures (lecture 3-5).
* Jeff Hodge's [Notes on distributed systems](https://www.somethingsimilar.com/2013/01/14/notes-on-distributed-systems-for-young-bloods/) from 2013.

Database internals:

* Trying to understand a complex database concept that is new to you can be very difficult, particularly in a distributed setting. The MySQL documentation can be a good place to start, so that you first get a good grip of the single-machine setting before extending it to the distributed setting:
    * [The InnoDB storage engine](https://dev.mysql.com/doc/refman/5.7/en/innodb-storage-engine.html) is the underlying building block of MySQL.
    * The [MySQL optimization](https://dev.mysql.com/doc/refman/5.7/en/optimization.html) reference is useful for understanding indexing and other query optimizations in the single-machine setting.


Query optimization: 

* [The Cascades Query Optimization Framework](http://www.cse.iitb.ac.in/infolab/Data/Courses/CS632/Papers/Cascades-graefe.pdf)
* [Volcano Optimizer](http://www.seas.upenn.edu/~zives/03s/cis650/P209.PDF)

Other database systems:

* [Apache Calcite](https://calcite.apache.org/). Some slides [here](http://www.slideshare.net/julianhyde/calcite-stratany2014)
* [Spark SQL](http://web.eecs.umich.edu/~prabal/teaching/resources/eecs582/armbrust15sparksql.pdf)
* [Apache Trafodion](http://trafodion.apache.org/)
* [Vertica](http://vldb.org/pvldb/vol5/p1790_andrewlamb_vldb2012.pdf) (evolved from [C-Store](http://db.lcs.mit.edu/projects/cstore/))
* [VoltDB](https://www.openhub.net/p/voltdb/) (evolved from [H-Store](http://hstore.cs.brown.edu/))
* [ql](https://github.com/cznic/ql): go embedded database, potentially interesting to look at implementation details
* [TiDB](https://github.com/pingcap/tidb): SQL over distributed transactional KV in go

### Other readings (not necessarily DB-specific)
* [MTS sketch](https://arxiv.org/pdf/1611.01853.pdf) for cardinality estimation.
