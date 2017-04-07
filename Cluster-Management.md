# Flush 
Flush the data in Memtables on 1:* keyspaces from memory to disk
## Configuration
1. **_priam.flush.keyspaces_**: To flush specific keyspaces, set property and provide a comma delimited list of values (e.g. perftest,dse_system). If no override exists, all keyspaces (EXCLUDING system) will be flushed. Default: ```None```

2. **_priam.flush.interval_**: Set this property to specify the interval between flushes. The value is a name=value where _name_ is an enum of _hour_, _daily_. Default: ```None``` 
* _hour_ means the flush will run at every hour.  The value is an integer representing the minute.  E.g. ```hour=0``` will run on the hour, every hour.

* _daily_ means the flush will run once daily at the specified time.  The value is an integer representing the hour. E.g. ```daily=10``` will run at 10:00 a.m. daily.

## Manual Invocation
curl ```http://localhost:8080/Priam/REST/v1/cassadmin/flush```

The result will be a json payload.
* For success, the payload is a list of keyspace(s) flushed.  E.g. ```{"keyspace_flushed":["dse_system","perftest","system_traces"]}```
* For failure, the payload will be ```{“status:ERROR”, “component:flush”}```

# Backup
Take the backup (full snapshot and incremental) of the cluster at a specified time. 
## Configuration
### Snapshot Configuration
1. **_priam.s3.bucket_**: This is the default S3 location where all backup files will be uploaded to. E.g. ```s3_bucket_region```. Default: ```cassandra-archive```
2. **_priam.backup.schedule.type_**: This allows you to choose between 2 supported schedule types (CRON or HOUR) for backup. The default value is ```HOUR```. 
* ```CRON```: This allows backup to run on CRON and it expects a valid value of **_priam.backup.cron_** to be there. If not, priam will not start and fail fast. 
* ```HOUR```: This allows backup to run on a daily basis at a given hour. It expects a valid value of **_priam.backup.hour_** to be there. If not, priam will not start and fail fast. 
3. **_priam.backup.hour_**: This allows backup to run on a daily basis at a given hour. If the value is ```-1```, it means snapshot backups and incremental are disabled. Default value: ```12```
4. **_priam.backup.cron_**: This allows backups to be run on CRON. Example: you want to run a backup once a week. Value needs to be a valid CRON expression. To disable backup, use the value of ```-1```. The default value is to backup at ```12```. 
5. **_priam.backup.threads_**: The number of backup threads to be used to upload files to S3. Default: ```2```
6. **_priam.snapshot.keyspace.filter_**: List of the keyspace regex names separated by a comma to filter(exclude) while performing the snapshot for the cluster. E.g. ```system*,perftest*```. Default: ```None```
7. **_priam.snapshot.cf.filter_**: List of column family regex names separated by a comma to filter(exclude) while performing the snapshot for the cluster. E.g. ```system.local*,system.peers*,system.hints*```. Default: ```None```


### Incremental Configuration
1. **_priam.backup.incremental.enable_**: This allows the incremental backups to be uploaded to S3. By default every 10 seconds, Priam will try to upload any new files flushed/compacted by Cassandra to disk. Default: ```true```
2. **_priam.incremental.keyspace.filter_**: List of the keyspace regex names separated by a comma to filter(exclude) while backing up the incremental's for the cluster. E.g. ```system*,perftest*```. Default: ```None```
3. **_priam.incremental.cf.filter_**: List of column family regex names separated by a comma to filter(exclude) while backing up the incremental's for the cluster. E.g. ```system.local*,system.peers*,system.hints*```. Default: ```None```

# Restore
Restore the cluster from a backup (for disaster recovery/debugging etc) to a similar sized cluster. 
## Configuration
1. **_priam.restore.prefix_**: This is the location from where the backup will be restored. This has to be the fully qualified location where cluster backup is stored (till cluster name). E.g. ```bucket_name/test_backup/test/us-east-1/cass_appname```. Default: ```None```
2. **_priam.restore.snapshot_**: This is the start dateTime and end dateTime from which cluster will be restored. Priam will start finding the latest full snapshot from the end dateTime and will keep going till start dateTime. After the full snapshot is found, Priam downloads all the incremental's. E.g. ```2017040500,201704092359```. Default: ```None```
3. **_priam.restore.threads_**: The number of threads to use for restore. Default: ```8```
4. **_priam.restore.keyspace.filter_**: List of the keyspace regex names separated by a comma to filter(exclude) while restoring the cluster. E.g. ```system*,perftest*```. Default: ```None```
5. **_priam.restore.cf.filter_**: List of column family regex names separated by a comma to filter(exclude) while restoring the cluster. E.g. ```system.local*,system.peers*,system.hints*```. Default: ```None```
6. **_priam.restore.keyspaces_**: List of keyspaces to be restored from the backup. This is equivalent to include filter. Noe that the exclude filters (**_priam.restore.keyspace.filter_** and **_priam.restore.cf.filter_**) are applied before this filter. Default: ```None```
***
