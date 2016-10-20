#Nodetool flush
Purpose: perform nodetool flush on 1:* keyspaces
##Configuration
To flush specific keyspaces, create FP “Priam.flush.keyspaces” and provide a comma delimited list of values (e.g. pappyperftest,dse_system).  
If no FP exist, all kespaces (EXCLUDING system) will be flushed. 