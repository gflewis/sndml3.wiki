* [Metrics](#metrics)
* [Threads](#threads)
* [Verify](#verify)

### Metrics
Allows specification of an alternate metrics file. By default, the name of the metrics file is the same as the name of the configuration file with the extension replaced by ".metrics".
#### Example
    metrics: user.metrics

### Threads
Causes tables to be loaded in parallel (in separate threads). This parameter has no effect unless it is greater than 1.

#### Example

    # Load three tables in parallel
    threads: 3
    tables: [problem, incident, change_request] 

### Verify
If `true` then the application will attempt to verify access to requisite meta-data tables in the ServiceNow instance. This verification will occur at startup, prior to the load process.