# Flush 
Flush the data in Memtables on 1:* keyspaces from memory to disk
## Configuration
1. **_priam.flush.keyspaces_**: To flush specific keyspaces, set property and provide a comma-delimited list of values (e.g. perftest,dse_system). If no override exists, all keyspaces (EXCLUDING system) will be flushed. Default: ```None```
2. **_priam.flush.schedule.type_**: This allows you to choose between 2 supported schedule types (CRON or HOUR) for the flush. The default value is ```HOUR```. 
* ```CRON```: This allows flush to run on CRON and it expects either a valid value of **_priam.flush.cron_** or no override(null) to be there. If not, priam will not start and fail fast. 
* **Deprecated** ```HOUR```: This allows flush to run either on a daily basis at a given hour or hourly at a certain minute. It expects either a valid value of **_priam.flush.interval_** or no override(null) to be there. If not, priam will not start and fail fast. 
3. **_priam.flush.cron_**: This allows flush to be run on CRON. Example: you want to run flush every 15 minutes. Value needs to be a valid CRON expression. To disable flush, remove any overrides i.e. return "-1" for this value. The default value is ```-1```. 
4. **Deprecated**: **_priam.flush.interval_**: Set this property to specify the interval between flushes. The value is a name=value where _name_ is an enum of _hour_ or _daily_. Default: ```None``` 
* _hour_ means the flush will run at every hour.  The value is an integer representing the minute.  E.g. ```hour=0``` will run on the hour, every hour.

* _daily_ means the flush will run once daily at the specified time.  The value is an integer representing the hour. E.g. ```daily=10``` will run at 10:00 a.m. daily.

## Manual Invocation
curl ```http://localhost:8080/Priam/REST/v1/cassadmin/flush```

The result will be a json payload.
* For success, the payload is ```{"Compcated":true}```
* For failure, the payload will be ```{"status":"ERROR", "desc":"error_reason"}```

# Compaction 
Compact the data in SSTables on 1:* keyspaces/CF. 
## Configuration
1. **_priam.compaction.cf.include_**: Column Family(ies), comma delimited, to start compactions (user-initiated or on CRON). If no override exists, all keyspaces (EXCLUDING system) will be compacted. The expected format is keyspace.cfname. CF name allows special character "*" to denote all the columnfamilies in a given keyspace. e.g. keyspace1.* denotes all the CFs in keyspace1. Compaction exclude list is applied first to exclude CF/keyspace and then compaction include list is applied to include the CF's/keyspaces. Default: ```None```
2.  **_priam.compaction.cf.exclude_**: Column Family(ies), comma delimited, to ignore while doing compactions (user-initiated or on CRON). The expected format is keyspace.cfname. CF name allows special character "*" to denote all the columnfamilies in a given keyspace. e.g. keyspace1.* denotes all the CFs in keyspace1. Compaction exclude list is applied first to exclude CF/keyspace and then compaction include list is applied to include the CF's/keyspaces. Default: ```None```
3. **_priam.compaction.cron_**: This allows compactions to be run on CRON. Example: you want to run compaction every 1 hour. Value needs to be a valid CRON expression. To disable compaction, remove any overrides i.e. return -1 for this value. The default value is ```-1```. 


## Manual Invocation
curl ```http://localhost:8080/Priam/REST/v1/cassadmin/compcat```

The result will be a json payload.
* For success, the payload is ```{"Compcated":true}```
* For failure, the payload will be ```{"status":"ERROR", "desc":"error_reason"}```

# Backup
Take the backup (full snapshot and incremental) of the cluster at a specified time. 
## Configuration
1. **_priam.s3.bucket_**: This is the default S3 location where all backup files will be uploaded to. E.g. ```s3_bucket_region```. Default: ```cassandra-archive```
2. **_priam.upload.throttle_**: This allows backup/incremental's to be throttled so they don't end up taking all the bandwidth from Cassandra. Note: try to schedule full snapshot during off-peak time. Tweak this only if required else your snapshot would starve. Default: ```MAX_INT_VALUE```. 
### Snapshot Configuration

1. **_priam.backup.schedule.type_**: This allows you to choose between 2 supported schedule types (CRON or HOUR) for backup. The default value is ```HOUR```. 
* ```CRON```: This allows backup to run on CRON and it expects a valid value of **_priam.backup.cron_** to be there. If not, priam will not start and fail fast. 
* **Deprecated**: ```HOUR```: This allows backup to run on a daily basis at a given hour. It expects a valid value of **_priam.backup.hour_** to be there. If not, priam will not start and fail fast. 
2. **Deprecated**: **_priam.backup.hour_**: This allows backup to run on a daily basis at a given hour. If the value is ```-1```, it means snapshot backups and incremental are disabled. Default value: ```12```
3. **_priam.backup.cron_**: This allows backups to be run on CRON. Example: you want to run a backup once a week. Value needs to be a valid CRON expression. To disable backup, use the value of ```-1```. The default value is to backup at ```12```. 
4. **_priam.backup.threads_**: The number of backup threads to be used to upload files to S3. Default: ```2```
5. **_priam.snapshot.keyspace.filter_**: List of the keyspace regex names separated by a comma to filter(exclude) while performing the snapshot for the cluster. E.g. ```system*,perftest*```. Default: ```None```
6. **_priam.snapshot.cf.filter_**: List of column family regex names separated by a comma to filter(exclude) while performing the snapshot for the cluster. E.g. ```system.local*,system.peers*,system.hints*```. Default: ```None```


### Incremental Configuration
1. **_priam.backup.incremental.enable_**: This allows the incremental backups to be uploaded to S3. By default every 10 seconds, Priam will try to upload any new files flushed/compacted by Cassandra to disk. Default: ```true```
2. **_priam.incremental.keyspace.filter_**: List of the keyspace regex names separated by a comma to filter(exclude) while backing up the incremental's for the cluster. E.g. ```system*,perftest*```. Default: ```None```
3. **_priam.incremental.cf.filter_**: List of column family regex names separated by a comma to filter(exclude) while backing up the incremental's for the cluster. E.g. ```system.local*,system.peers*,system.hints*```. Default: ```None```
4. **_priam.incremental.bkup.parallel_**: Allow upload of incremental's in parallel using multiple threads. Note that this will take more bandwidth of your cluster and thus should be used with caution. It may be required when you do repair your instance primary token range using subrange repair creating a lot of small files during the process. Default: ```false```
5. **_priam.incremental.bkup.max.consumers_**: The maximum number of consumer threads to use while uploading incremental's when running in parallel mode. Default: ```4```
6. **_priam.incremental.bkup.queue.size_**: The max size of the queue in which `producer` can put the incremental files to be uploaded by consumers. Default: ```100000```

### Commit log Configuration
1. **_priam.clbackup.enabled_**: This allows the backup of the commit logs from Cassandra to the backup location. The default value to check for new commit log is 1 min. Default: ```false```
# Restore
Restore the cluster from a backup (for disaster recovery/debugging etc) to a similar sized cluster. 
## Configuration
1. **_priam.restore.prefix_**: This is the location from where the backup will be restored. This has to be the fully qualified location where cluster backup is stored (till cluster name). E.g. ```bucket_name/test_backup/test/us-east-1/cass_appname```. Default: ```None```
2. **_priam.restore.snapshot_**: This is the start dateTime and end dateTime from which cluster will be restored. Priam will start finding the latest full snapshot from the end dateTime and will keep going till start dateTime. After the full snapshot is found, Priam downloads all the incremental's. E.g. ```2017040500,201704092359```. Default: ```None```
3. **_priam.restore.threads_**: The number of threads to use for restore. Default: ```8```
4. **_priam.restore.keyspace.filter_**: List of the keyspace regex names separated by a comma to filter(exclude) while restoring the cluster. E.g. ```system*,perftest*```. Default: ```None```
5. **_priam.restore.cf.filter_**: List of column family regex names separated by a comma to filter(exclude) while restoring the cluster. E.g. ```system.local*,system.peers*,system.hints*```. Default: ```None```
6. **_priam.restore.keyspaces_**: List of keyspaces to be restored from the backup. This is equivalent to include filter. Noe that the exclude filters (**_priam.restore.keyspace.filter_** and **_priam.restore.cf.filter_**) are applied before this filter. Default: ```None```
7. **_priam.clrestore.max_**: Max number of commit logs to restore. This will by default take last N number of commit logs to restore if commit log backup is enabled. Default: ```10```. 
8. **_priam.postrestorehook.enabled_**: indicates if postrestorehook is enabled.
9. **_priam.postrestorehook_**: contains the command with arguments to be executed as part of postrestorehook. Priam would wait for completion of this hook before proceeding to starting C*.
10. **_priam.postrestorehook.heartbeat.filename_**: heartbeat file that postrestorehook emits. Priam keeps a tab on this file to make sure postrestorehook is making progress. Otherwise, a new process of postrestorehook would be spawned (upon killing existing process if still exists)
11. **_priam.postrestorehook.done.filename_**:'done' file that postrestorehook creates upon completion of execution.
12. **_priam.postrestorehook.timeout.in.days_**:maximum time that Priam should wait before killing the postrestorehook process (if not already complete)

# Encryption of Backup/Restore
Backups can be encrypted by Priam. Priam can also restore from the encrypted backups for disaster recovery. Note that encryption/decryption is generally CPU and time-intensive process. While uploading the file, it would be first compressed and then encrypted. The reverse of that happens when downloading the file i.e. decrypt and then decompress. 
## Configuration
1. **_priam.encrypted.backup.enabled_**: Allow encryption while uploading of the snapshot, incremental and commit logs. Default: ```false```
2. **_priam.encrypted.restore.enabled_**: Allow decryption while downloading/restoring of the snapshot, incremental and commit logs. Default: ```false```
3. **_priam.pgp.password.phrase_**: The passphrase used by the cryptography algorithm to encrypt/decrypt. By default, it is expected that this value will be encrypted using open encrypt. Default: ```None```.  
4. **_priam.private.key.location_**: The location on disk of the private key used by the cryptography algorithm. 
5. **_priam.pgp.pubkey.file.location_**: The location on disk of the public key used by the cryptography algorithm. 

# Support for Google Cloud/Secondary AWS accounts
Currently, Google cloud and secondary/cross AWS accounts are mainly supported for restoring the backups. 
## Configuration
1. **_priam.gcs.service.acct.id_**: Google Cloud Storage service account id. This value is supposed to be encrypted using open encrypt. Default: ```None```
2. **_priam.gcs.service.acct.private.key_**: The absolute path on disk for the Google Cloud Storage PFX file (i.e. the combined format of the private key and certificate). This value is supposed to be encrypted using open encrypt. Default: ```None```
3. **_priam.restore.source.type_**: The type of source for the restore.  Valid values: AWSCROSSACCT or GOOGLE. Default: ```None```
4. **_priam.roleassumption.arn_**: Amazon Resource Name to assume while restoring the backups from an AWS account which requires cross-account assumption. Default: ```None```

# Support for SNS Notifications
Priam can send a PRE and POST SNS message for each file that is going to be uploaded to S3. 
## Configuration
1. **_priam.backup.notification.topic.arn_**: Amazon Resource Name for the SNS service where notifications need to be sent. This assumes that all the topics are created and the instance has permission to send SNS messages. Disabled if the value is null or empty. Default: ```None```. 

***
