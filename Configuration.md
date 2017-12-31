# This page is under construction
## Overview
The configuration file is a YAML file. The file name is specified with a `-y` option on the command line as in this example:
<pre>
java -jar <i>jarfile</i> -p dev.profile -y users.yaml
</pre>

The file contains some (optional) global settings, followed by a list of tables to be loaded. For example

    metrics: user.metrics
    tables:
    - sys_user
    - sys_user_group
    - sys_user_grmember

The names of keys are case insensitive. Values are not. This is okay:

    Tables:
    - {Name: incident}

This will **not** work:

    Tables:
    - {Name: Incident}

## Global Settings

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

## List of Tables

Each entry in the list of tables can either be a scalar, or an associative array. If the latter, then a "name" field is required. The following two examples are equivalent.

<pre>
tables:
- sys_user
- sys_user_group
</pre>

<pre>
tables:
- {name: sys_user}
- {name: sys_user_group} 
</pre>

* [Action](#action)
* [Created](#created)
* [Filter](#filter)
* [Name](#name)
* [Since](#since)
* [Target](#target)
* [Truncate](#truncate)

### Action

### Created
This is either a single date or a list of two dates as described in [[Dates and Date Ranges]]. It causes a `sys_created_on` filter to be appended to the [Filter](#Filter). All values are GMT. The ending value is exclusive; so, for example, the following example will load all incident records created 2016-01-01 00:00:00 GMT through 2016-12-31 23:59:59 GMT.

    # Load all records created in 2016
    tables: 
    - {name: incident, created: [2016-01-01, 2017-01-01]} 

### Filter
This is an encoded query which will be used to restrict what is loaded. Please refer to the ServiceNow documentation on "Encoded Query Strings".

#### Example
    tables:
    - name: incident
      filter: "category=network"

### Name
Specify the name of the source table. This field is required. 

### Since

### Target
Specify an alternate name for the SQL table to be loaded.
#### Example
    # Load 2016 records into incident_2016
    tables:
    - name: incident
      target: incident_2016
      created: [2016-01-01, 2017-01-01]

### Truncate
If "true", causes the target table to be truncated prior to loading. The default value is "false".
#### Example
    tables:
    - {name: sys_user_group, truncate: true} 