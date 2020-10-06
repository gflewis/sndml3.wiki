* [Action](#action)
* [Columns](#columns)
* [Created](#created)
* [Filter](#filter)
* [MaxRows](#maxrows)
* [MinRows](#minrows)
* [Name](#name)
* [PageSize](#pagesize)
* [Partition](#partition)
* [Since](#since)
* [Source](#source)
* [SQLAfter](#sqlafter)
* [SQLBefore](#sqlbefore)
* [Target](#target)
* [Truncate](#truncate)

### Action
Action is set to one of the following values:
* `update` - The loader will update an existing record based on the `sys_id`. If no record exists a new one will be inserted.
* `insert` - The loader will insert a new record. If there is is a constraint violation (_e.g._ duplicate key) then the record will be skipped.
* `sync` - The loader will compare the values for `sys_updated_on` and insert, update, delete or skip target records as appropriate.
* `prune` - The loader will scan `sys_audit_delete` and delete from the target any records which have been deleted in the source.

The default action is `update` unless `truncate` is true, in which case the default action is `insert`.

Refer to [[Actions]] for additional information.

### Columns

⚠️ This feature is experimental.

Allows specification of a list of columns. The specified columns will be loaded. `sys_created_on` and `sys_updated_on` are always loaded, regardless of whether or not they are included in the list. This option has no effect on SQL table creation.

    # Update category and assignment for all records created last week
    tables: 
    - {name: incident, created: [-14d, -7d], columns: category assignment_group assigned_to}

### Created
This is either a single date or a list of two dates as described in [[Dates and Date Ranges]]. It causes a `sys_created_on` filter to be appended to the [Filter](#Filter). All values are GMT. The ending value is exclusive; so, for example, the following example will load all incident records created 2016-01-01 00:00:00 GMT through 2016-12-31 23:59:59 GMT.

    # Load all records created in 2016
    tables: 
    - {name: incident, created: [2016-01-01, 2017-01-01]} 

### Filter
This is an encoded query which will be used to restrict what is loaded. Please refer to https://docs.servicenow.com/search?q=encoded+query+strings.

#### Example
    tables:
    - name: incident
      filter: "category=network"

### Name
Specify the name for this load. This value will also be used as the default for [Source](#source) and [Target](#target).

The relationship between **Name**, **Source** and **Target** is a bit confusing, so use this rule of thumb: If the source and target table names are the same, then specify **Name** and omit **Source** and **Target**; but if the source and target table names are different, then specify **Source** and **Target** and omit **Name**.

### MaxRows

The loader will fail if this number of records is exceeded. 
You may want to use this option to prevent the loader from running too long if an unexpectedly large number of rows are encountered.

### MinRows

The loader will fail if fewer than this number of records are processed.
Since the loader normally dies with an HTTP 403 error if the table cannot be read, the purpose of this option is unclear.

### PageSize

Records are normally processed in chunks of 200 at a time. If you are loading a table that has a small number of fields, you can improve the performance by using a larger page size.

#### Example

    tables:
    - {name: sys_user_grmember, action: insert, truncate: true, pagesize: 1000}

### Partition

The [[Partition]] option is used when loading history from large task based tables.

#### Example
    # Load all incidents since the beginning of time
    tables:
    - {name: incident, action: insert, partition: month}

### Since
Process all records created or updated since the specified date. The value is a date or variable as described in [[Dates and Date Ranges]]. It causes a `sys_updated_on` filter to be appended to the [Filter](#filter).

#### Example
    # Load all records updated in the last 24 hours
    tables: 
    - {name: incident, since: start-24h} 

For additional examples refer to [[Dates and Date Ranges]]. For information about incremental loads see [[Metrics]].

### Source
Specify the name of the source table in ServiceNow. If not specified this will default to [Name](#name).

### SQLAfter
Specify an SQL statement to be executed after the table is loaded.

### SQLBefore
Specify an SQL statement to be executed before the table is loaded.

#### Example

    # Reload all August 2017 Incident records
    tables: 
    - name: incident
      created: [2017-08-01, 2017-09-01]
      sqlbefore: >
        delete from incident 
        where sys_created_on >= '2017-08-01'
        and sys_created_on < '2017-09-01'

### Target
Specify the name of the SQL table to be loaded. If not specified, this will default to [Source](#source) or [Name](#name).

#### Example
    # Load 2016 records into incident_2016
    tables:
    - source: incident
      target: incident_2016
      created: [2016-01-01, 2017-01-01]

### Truncate
If "true", causes the target table to be truncated prior to loading. The default value is "false".

#### Example
    tables:
    - {name: sys_user_grmember, truncate: true} 