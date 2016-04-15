# Compatibility, branches, and you 

In general, the master branch of priam coordinates with the current major version of the apache-cassandra project. The version numbers in priam branch names also correlate to the version of cassandra it works with. Thus the priam 1.1 branch works with apache-cassandra 1.1, priam 1.0 works with cassandra 1.0 (and 0.8), and so on.

Current compatibility matrix (August 2013) is like this:
* priam master - in general, cassandra 1.2 - 2.0. Note: vnode deployments are not supported yet, but you can use priam for the "one token per node" paradigm (basically, everything before vnodes).
* priam 1.2.x - cassandra 1.2 only
* priam vnodes - a Work In Progress that is integrating c* 1.2's vnodes into priam. DO NOT USE IN PRODUCTION, it's far from ready (August 2013).
* priam 1.1 - cassandra 1.1 only, **no longer under active devleopment**
* priam 2.x - cassandra 2.0
* priam 3.x - cassandra 2.1
* priam dse - this was an experimental branch to get the basic integration with Datastax Enterprise going. That work was rolled up into the proper 1.1 branch (as of early March 2013).
* priam 1.0/nflx-109 - cassandra 1.0 and 0.8, **no longer under active devleopment**