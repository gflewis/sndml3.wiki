## 🚫 This page documents unreleased 3.5 functionality

## Connection Profile
The Connection Profile is a properties file that looks like this:

    reader.instance=dev00000
    reader.username=admin
    reader.password=secret
    database.url=jdbc:mysql://localhost/sndm
    database.schema=sndm
    database.username=admin
    database.password=secret

The connection profile is specified with the `-p` command line option.

<pre>
java -jar sndm-3.<i>n.n</i>-mysql.jar -p <i>profile</i> -y <i>yamlfile</i>
</pre>

## Release 3.5
Release 3.5 introduces new properties for ServiceNow connections and renames a number of existing properties. The most significant change is that 3.5 uses separate connections (and separate credentials) for reading data tables and for communications with the DataPump App. In the first case read-only credentials are recommended while in the second case read-write credentials are required. Alternate names for many properties are provided in order to maintain backwards compatibility with property files created for earlier releases.

## ServiceNow Connections
If you have installed and are using the DataPump App, then it is recommended that you use two separate user accounts to connect to your ServiceNow instance.
* `reader` &mdash; These credentials are used to read data records from the instance. This account should be granted `snc_read_only` role, plus additional roles as required to access the records being exported.
* `app` &mdash; These credentials are used to connect to the DataPump App, but are not used to read data. This account should be granted `x_108443_sndml.daemon` role. This account is unnecessary if you are using the command line (YAML) loader.

If you are **NOT** using the DataPump App, then you only need to specify a `reader` account.  However, an option is provided to use a separate `dict` account for obtaining ServiceNow schema information. SNDML requires access to the following tables in order to read the schema:
* `sys_db_object`
* `sys_dictionary`
* `sys_glide_object` 

If you do not have production ACLs granting read access to these tables, then you have the option of reading dictionary from one instance (_e.g._ a non-production instance) and data from a different instance (_e.g._ a production instance). This option is not applicable if using the DataPump App since the App provides schema information via a scripted API.

## Database Connection

Database `username`, `password` and `schema` are required unless you are using SQLite. For SQLite you only need to provide a URL. The value of `datamart.schema` will vary based on the DBMS.

* For MySQL, `datamart.schema` should be the name of the database
* For Oracle, `datamart.schema` should be the name of the user
* For Microsoft SQL Server, `datamart.schema` should be `dbo`
* For SQLite, `datamart.schema` should be `main` or left blank

## Variable Substitution 

The loader will interpolate environment variables using the notation `${varname}`. For example, if the environment variable `SNDML_CONFIG` has been defined, then you can do something like this:

    loader.metrics_folder=${SNDML_CONFIG}/metrics

If the entire property value is enclosed in backticks, then it will be passed to `Runtime.exec()` for evaluation. For example, if you have the LastPass CLI installed in `/usr/local/bin`, then you may be able to do something like this:

    servicenow.password=`/usr/local/bin/lpass show --password my.servicenow.password`
    datamart.password=`/usr/local/bin/lpass show --password my.database.password`

## List of Properties
| Property Name | Alternate Name | Notes / Description |
| ------------- | -------------- | --------------------|
| `reader.instance` | `servicenow.instance` | Required. Name or URL of the ServiceNow instance from which data records will be retrieved. You can specify an instance name (_e.g._ `dev12345`) or a URL (_e.g._ `https://dev12345.service-now.com`) |
| `reader.username` | `servicenow.username` | Required. |
| `reader.password` | `servicenow.password` | Required. |
| `reader.pagesize` | `servicenow.pagesize` | Number of records to be processed at a time if not overridden at the table level. Default is 200. |
| `reader.verify_session` | `servicenow.verify_session` | Causes the loader, at startup, to verify that it can connect to ServiceNow by reading the **sys_user** record of the connecting user. Default is **true**. |
| `reader.verify_timezone` | `servicenow.verify_timezone` | Causes an exception will be thrown if the ServiceNow user time zone is not "GMT". Default is **false**. |
| `app.agent` | `daemon.agent` | Required if using the **DataPump** app. |
| `app.scope` | `daemon.scope` | Optional. Default is `x_108443_sndml` |
| `app.instance` | `servicenow.instance` | Recommended if using the **DataPump** app. Name or URL of the instance where the app is installed. |
| `app.username` | `servicenow.username` | Required if `app.instance` is specified. |
| `app.password` | `servicenow.password` | Required if `app.instance` is specified. |
| `dict.instance` | `servicenow.instance` or `reader.instance` | Name or URL of the instance from which dictionary information will be obtained. This is optional and the default is to use `reader.instance`. This property is not applicable if using the DataPump app (_i.e._ if `app.instance` is specified.) |
| `dict.username` | `servicenow.username` or `reader.username` | Required only if `dict.instance` is specified. |
| `dict.password` | `servicenow.password` or `reader.password` | Required only if `dict.instance` is specified. |
| `database.url` | `datamart.url` | Required. JDBC URL for the target database. Refer to the documentation for your selected JDBC driver. |
| `database.username` | `datamart.username` | Required unless database is SQLite. User name for the target database. |
| `database.password` | `datamart.password` | Required unless database is SQLite. |
| `database.dialect` | `datamart.dialect` | Specifies a section in the templates file. If not specified, the loader will infer the correct section using the <drivers> element of the template and the JDBC prefix of the datamart URL. |
| `database.schema` | `datamart.schema` | Recommended. Refer to notes above. |
| `database.templates` | `datamart.templates` | The name of an XML file to use for generating SQL statements. If not specified, the loader will use `sqltemplates.xml` which is embedded in the JAR. For information refer to [[Templates]]. |
| `database.timezone` | | This is normally **not** specified. If omitted then "GMT" will be used. If set to "default" then the time zone of the Java VM will be used. |
| `loader.metrics_folder` | | The name of a directory where metrics files are located. If not specified, metrics files are assumed to reside in the current working directory. For information refer to [[Metrics]]. |
| `loader.warn_on_truncate` | | Causes a warning will be written to the log whenever a field is truncated when written to the database. 
| `server.port` | | Required if using `--server` |
| `daemon.interval` | | Required if using `--daemon` |