## Introduction
Global settings may be specified in one of three ways:

1. [[YAML Configuration]]
2. [[Connection Profile]]
3. Java System Property

A Connection Profile setting will override the YAML Configuration File and a Java System Property will override a Connection Profile property.

The following global settings are available.

| YAML Setting | Connection Profile | System Property | Type |
|--------------|------------------|-----------------|------|
| [Dialect](#dialect) :warning: | datamart.dialect | datamart.dialect :warning: | String |
| [Metrics](#metrics) | loader.metrics :warning: | loader.metrics :warning: | File path |
| [Templates](#templates) :warning: | datamart.templates | datamart.templates :warning:| File path |
| [Threads](#threads) | loader.threads | loader.threads | Integer |
| [Verify](#verify) :anguished:  | loader.verify :anguished: | loader.verify :anguished: | true/false |

* :warning: Deprecated.
* :anguished: Not yet implemented.

## Dialect
Specifies a section in the file `sqltemplates.xml`. If not specified, the application will establish a match based on the `<drivers>` element of the template and the JDBC prefix of the datamart URL.

## Metrics
Specification of a metrics file. For additional information refer to [[Metrics]].

#### Example
    metrics: /sndml/profile/user.metrics

## Templates
Specification of an alternate templates file to be substituted for the built-in file `templates.xml`. For additional information refer to [[Templates]].

As of 3.2, specification of an alternate template file in the YAML is not permitted. Please use the `datamart.templates` connection profile property.

## Threads
Causes tables to be loaded in parallel (in separate threads). This parameter has no effect unless it is greater than 1.

#### Example

    # Load three tables at the same time
    threads: 3
    tables: [problem, incident, change_request] 

## Verify
If `true` then the application will attempt to verify access to requisite meta-data tables in the ServiceNow instance. This verification will occur at startup, prior to the load process. :anguished:

:anguished: Not yet implemented