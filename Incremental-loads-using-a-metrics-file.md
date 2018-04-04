A metrics file is a Java properties file which contains metrics from the loader, including the the start time, the finish time, and the number of records processed.

The metrics file is written when the loader completes. However, it is also read (if it exists) at startup. The metrics file can thus be used to determine the start time of the last load.

Consider the following two configuration files. `incident_load.yaml` reads and loads all records from the incident table. When it completes, metrics will be written to the file `incident.metrics`.

`incident_update.yaml` reads and loads only those incident records which have been created or updated since the prior load started. The keyword `last` is a reference to the prior start time. ("last" is actually shorthand for "last.start". The prefix "last." causes the loader to read a value from the metrics file.) When the loader completes, the metrics file will be overwritten with fresh metrics including a new start time. Thus, this second job can be run repeatedly, and with each run it will perform an incremental load.

### incident_load.yaml

    metrics: incident.metrics
    tables: 
    - {name: incident, truncate: true, partition: month}

### incident_update.yaml

    metrics: incident.metrics
    tables:
    - {name: incident, since: last}

