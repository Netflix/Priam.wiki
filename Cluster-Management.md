#Flush on 1:* keyspaces from memory to disk
##Configuration
To flush specific keyspaces, create FP “Priam.flush.keyspaces” and provide a comma delimited list of values (e.g. pappyperftest,dse_system).  
If no FP exist, all kespaces (EXCLUDING system) will be flushed.
To specify interval, create FP “Priam.flush.interval”.  The value is a name=value where “name” is an enum of hour, daily.
-_hour_ means the flush will run at every hour.  The value is an integer representing the minute.  E.g. hour=0 will run on the hour, every hour.