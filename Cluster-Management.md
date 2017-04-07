# Flush 
Flush the data in Memtables on 1:* keyspaces from memory to disk
## Configuration
1. **_priam.flush.keyspaces_**: To flush specific keyspaces, set property and provide a comma delimited list of values (e.g. perftest,dse_system). If no override exist, all keyspaces (EXCLUDING system) will be flushed.

2. **_priam.flush.interval_**: Set this property to specify the interval between flushes. The value is a name=value where _name_ is an enum of _hour_, _daily_. No default value. 
* -_hour_ means the flush will run at every hour.  The value is an integer representing the minute.  E.g. hour=0 will run on the hour, every hour.

* -_daily_ means the flush will run once daily at the specified time.  The value is an integer representing the hour. E.g. daily=10 will run at 10:00 a.m. daily.

## Manual Invocation
curl ```http://localhost:8080/Priam/REST/v1/cassadmin/flush```

The result will be a json payload.
* For success, the payload is a list of keyspace(s) flushed.  E.g. ```{"keyspace_flushed":["dse_system","perftest","system_traces"]}```
* For failure, the payload will be ```{“status:ERROR”, “component:flush”}```

# Backup
Take the backup (full snapshot and incremental) of the cluster at a specified time. 
## Configuration
1. **_priam.s3.bucket_**: This is the default S3 location where all backup files will be uploaded to. 
2. **_priam.backup.incremental.enable_**: This allows the incremental backups to be uploaded to S3. By default every 10 seconds, Priam will try to upload any new files flushed/compacted by Cassandra to disk. 
3. **_priam.backup.schedule.type_**: This allows you to choose between 2 supported schedule types (CRON or HOUR) for backup. Default value is HOUR. 
* ```CRON```: This allows backup to run on CRON and it expects a valid value of **_priam.backup.cron_** to be there. If not, priam will not start and fail fast. 
* ```HOUR```: This allows backup to run on a daily basis at a given hour. It expects a valid value of **_priam.backup.hour_** to be there. If not, priam will not start and fail fast. 
4. **_priam.backup.hour_**: This allows backup to run on a daily basis at a given hour. If the value is ```-1```, it means snapshot backups and incremental are disabled. Default value: 12
5. **_priam.backup.cron_**: This allows backups to be run on CRON. Example: you want to run a backup once a week. Value needs to be a valid CRON expression. To disable backup, use the value of ```-1```. Default value is to backup at 12. 
6. **_priam.backup.threads_**: Number of backup threads to be used to upload files to S3. Default: 2

***
