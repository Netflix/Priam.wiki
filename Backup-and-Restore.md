Priam supports both snapshot and incremental backups for Cassandra SSTable files and uses S3 to save these files.

## Snapshot or complete backup
Priam leverages Cassandra's snapshot feature to have an eventually consistent backup.  Cassandra's snapshot feature flushes data to disk and hard links all SSTable files into a snapshot directory. These files are then picked up by Priam and uploaded to S3.  Although snapshotting across the cluster is not guaranteed to produce a consistent backup of the cluster, consistency is resumed upon restore by Cassandra and running repairs. 
Priam uses Quartz to schedule all tasks.  Snapshot backups are run as a recurring task.  They can also be triggered via REST API (refer API section), which is useful during upgrades or maintenance operations.  
Snapshots are run on a daily/CRON basis for the entire cluster, at a specific time, ideally during non-peak hours. Priam's _backup.hour_ or _backup.cron_ property allows you to set daily snapshot time (refer properties). The snapshot backup orchestrates invoking of Cassandra **_snapshot_** JMX command, uploading files to S3 and cleaning up the directory.  

### meta.json

All SSTable files are uploaded individually to S3 with built-in retries on failure.  Upon completion, the meta file (_meta.json_) is uploaded which contains a reference to all files that belong to the snapshot.   This is then used for validation during restore.   

### Multipart upload

Priam leverages the multipart upload feature of S3.  This helps in uploading large files in parallel.  Each file is chunked into several parts and each part is uploaded in parallel. 

## Incremental backup

When incremental backups are enabled in Cassandra, hard links are created for all new SSTables created in the incremental backup directory. Since SSTables are immutable files they can be safely copied to an external source. Priam scans this directory frequently for incremental SSTable files and uploads to S3. 

## Backup file path
To identify backup files and to avoid collision, Priam organizes the files in S3 by including time, keyspace name, token, date, DC/region and cluster name. Here is the general format:

```text
<App Prefix>/<Region or DC>/<Cluster name>/<Token>/<Date & Time>/<File type>/<Keyspace>/<FileName>
```

Here are valid file types (refer _AbstractBackupPath.BackupFileType_):

```text
SNAP - Snapshot file
META - Meta file for all snapshot files 
SST - Incremental SSTable file
```
Here is a sample snapshot file in S3:

```text
test_backup/eu-west-1/cass_test/37809151880104273718152734159458104939/201202142346/SNAP/MyKeyspace/MyCF-g-265-Data.db
```

## Compression
Priam uses snappy compression to compress data files.  Each file is chunked and compressed on the fly. 

## Throttling
Throttling of uploads helps reduce disk IO and network IO as well. With Priam properties, you can set the Mb/s which are read from the disk. 

## SNS Notifications
Priam can send SNS Notifications, pre and post upload of any file to S3. This allows a cleaner integration with external service depending on backups which are about to be uploaded. 

## Restore
Data from a snapshot can be restored to the same cluster or a different cluster.  To restore a cluster, the user specifies a start and end time for which the backup data is available.  Priam executes the following sequence of steps for restoring:

* Search for the latest snapshot within the time range 
* Download meta file for the snapshot
* Download snapshot files specified in the meta file
* Download all available incremental files up to the end time
* Execute a post restore hook if available, and wait for completion of the hook execution
* Start the cluster and join the ring
The _LocationInfo_ files are ignored and not backed up.  This forces Cassandra to rediscover other nodes in the cluster upon restore and refresh the ring nodes. 

Restores should only be performed on the same size cluster. 

## References

* More on Cassandra's backup feature on [Datastax blog here.](http://www.datastax.com/docs/1.0/operations/backup_restore ): 
