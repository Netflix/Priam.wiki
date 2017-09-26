Compatibility, branches, and you
======================

Master branch
------------------------

In general, the master branch of priam coordinates with the current stable major version of the apache-cassandra project. 


> **Note:**
vnode deployments are not supported yet, but you can use priam for the "one token per node" paradigm (basically, everything before vnodes).

Compatibility Matrix
------------------------

Priam versions and their compatibility with Cassandra versions in explained in matrix below

|Priam Branch (Release) |Cassandra Version |Description |
| :------- | :---- | :--- |
|master |C* 1.2 - 2.0| Currently it supports C* v1.2 and 2.0|
|3.11| C* 3.11 | Currently it supports Apache Cassandra 3.11 |
|3.x| C* 2.1.x and C* 3.0.x | Any minor version of C* 2.1.x and C* 3.0.x is supported|
|2.x| C* 2.0.x| Any minor version of C* 2.0.x is supported|
|1.2.x | C* 1.2 only | Any minor version of C* 1.2.x is supported |
|1.1| C* 1.1 only| No longer under active devleopment|
|1.0/nflx-109| C* 1.0 and 0.8 |No longer under active devleopment|
|vnodes | To support vnodes in C*|a Work In Progress that is integrating c* 1.2's vnodes into priamDO NOT USE IN PRODUCTION, it's far from ready|