# Flush 
Flush the data in Memtables on 1:* keyspaces from memory to disk
## Configuration
1. **_priam.flush.keyspaces_**: To flush specific keyspaces, set property and provide a comma delimited list of values (e.g. perftest,dse_system). If no FP exist, all keyspaces (EXCLUDING system) will be flushed.

2. **_priam.flush.interval_**: Set this property to specify the interval between flushes. The value is a name=value where _name_ is an enum of _hour_, _daily_.
> > -_hour_ means the flush will run at every hour.  The value is an integer representing the minute.  E.g. hour=0 will run on the hour, every hour.

> > -_daily_ means the flush will run once daily at the specified time.  The value is an integer representing the hour. E.g. daily=10 will run at 10:00 a.m. daily.



## Manual Invocation
curl ```http://localhost:8080/Priam/REST/v1/cassadmin/flush```

The result will be a json payload.
* For success, the payload is a list of keyspace(s) flushed.  E.g. ```{"keyspace_flushed":["dse_system","perftest","system_traces"]}```
* For failure, the payload will be ```{“status:ERROR”, “component:flush”}```
***
