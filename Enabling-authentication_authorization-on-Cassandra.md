* Make sure following parameters are either commented or do not exist in _cassandra.yaml_ before enabling authentication / authorization on Cassandra, if not done will generate huge schema differences. 
```text
auth_replication_strategy
auth_replication_options
replication_factor
```
* Start/create normal cluster with no authentication. 

* Set Cassandra in transitional mode by setting the following properties:
``` 
priam.authenticator = com.datastax.bdp.cassandra.auth.TransitionalAuthenticator
priam.authorizer = com.datastax.bdp.cassandra.auth.TransitionalAuthorizer
```
* Re-start Priam and C* on a node and ensure that the system_auth KS is created by logging using the defualt cassandra user / password 
```
cqlsh -u cassandra -p cassandra
		cqlsh> use system_auth ;
cqlsh:system_auth> desc TABLEs
credentials  permissions  users

cqlsh:system_auth> select * from system_auth.users ;

 name      | super
-----------+-------
 		cassandra |  True
```

* Alter the system_auth KS to all the DC's your cluster is in. For _example_: 
```
Alter KEYSPACE system_auth WITH replication = {   'class': 'NetworkTopologyStrategy',  'us-east': '3', 'us-east-2': '3'};
```

*  Create the users and alter the default password for user "_cassandra_".
```
Alter user cassandra with password ‘XYZ’ 
CREATE USER appuser1 WITH PASSWORD 'password';
```

* Repair the keyspace to ensure data is propogated to all the instances. 
```
nt repair system_auth
```

* Change the authenticator and authorizer property in Priam to following values: 
```
priam.auto.bootstrap = true
priam.authenticator = org.apache.cassandra.auth.PasswordAuthenticator
priam.authorizer = org.apache.cassandra.auth.CassandraAuthorizer
```

* Perform a rolling restart of Priam and Cassandra on all the instances. 

* Make sure to give permissions to app users to do SELECT etc. via GRANT command.