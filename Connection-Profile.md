## Connection Profile
The Connection Profile is a properties file that looks like this:

    servicenow.instance=dev00000
    servicenow.username=admin
    servicenow.password=secret
    datamart.url=jdbc:mysql://localhost/sndm
    datamart.username=admin
    datamart.password=secret

The connection profile is specified with the `-p` command line option.

<pre>
java -jar sndm-3.<i>n.n</i>-mysql.jar -p <i>profile</i> -y <i>yamlfile</i>
</pre>

At a minimum, the connection profile must contain the six values shown above, but it may also contain other settings.

You can specify the ServiceNow instance using an instance name, or a full URL.

    servicenow.instance=https://dev00000.service-now.com

If you are using a database that supports schemas (<i>e.g.</i> Oracle or PostgreSQL) then you can also specify a schema.

    datamart.schema=sndm

## Variable Substitution 🚧 
🚧 Under Construction for 3.1.2 🚧 

The loader will interpolate environment variables using the notation `${varname}`. For example, if the environment variable `SNDML_CONFIG` has been defined, then you can do something like this:

    loader.metrics_folder=${SNDML_CONFIG}/metrics

If the entire property value is enclosed in backticks, then it will be passed to `Runtime.exec()` for evaluation. For example, if you have the LastPass CLI installed in `/usr/local/bin`, then you may be able to do something like this:

    servicenow.password=`/usr/local/bin/lpass show --password my.servicenow.password`
    datamart.password=`/usr/local/bin/lpass show --password my.database.password`

## Advanced Settings 🚧 
🚧 Under Construction for 3.1.2 🚧 
| Property Name | Description |
| ------------- | ----------- |
| `datamart.dialect` | Specifies a section in the file sqltemplates.xml. If not specified, the loader will establish a match based on the <drivers> element of the template and the JDBC prefix of the datamart URL. |
| `datamart.templates` | The name of an XML file to use for generating SQL statements. If not specified, the loader will use `sqltemplstes.xml` which is embedded in the JAR. For information refer to [[Templates]]. |
| `loader.metrics_folder` | The name of a directory where metrics files are located. If not specified, metrics files will be relative to the current working directory. For information refer to [[Metrics]]. |
| `loader.warn_on_truncate` | Causes a warning will be written to the log whenever a field is truncated when written to the database. Default is **true**. |
| `servicenow.verify_session` | Causes the loader, at startup, to verify that it can connect to ServiceNow by reading the **sys_user** record of the connecting user. Default is **true**. |
| `servicenow.verify_timezone` | Causes an exception will be thrown if the ServiceNow user time zone is not "GMT". Default is **false**. |
