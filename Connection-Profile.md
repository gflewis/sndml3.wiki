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

You can create a modified version of the file `templates.xml` as described in [[Templates]] and instruct the loader to use your modified file by setting `datamart.templates` to the file name.

    datamart.templates=mytemplates.xml

## Password Substitution
If the value of a property is enclosed in backticks, then it will be passed to `Runtime.exec()` for evaluation. For example, if you have the LastPass CLI installed in `/usr/local/bin`, then you may be able to do something like this:

    servicenow.password=`/usr/local/bin/lpass show --password my.servicenow.password`
    datamart.password=`/usr/local/bin/lpass show --password my.database.password`

## Advanced Settings
🚧 Under Construction for 3.1.2 🚧 
| Property Name | Default Value | Description |
| ------------- | ------------- | ----------- |
| `datamart.templates` | _null_ | The name of an XML file to replace `templates.xml`. For information refer to [[Templates]]. |
| `loader.metrics_folder` | _null_ | Directory where metrics files are located. |
| `loader.warn_on_truncate` | **true** | A warning will be written to the log whenever a field is truncated when written to the database. || `servicenow.verify_session` | **true** | At startup the loader will verify that it can connect to ServiceNow by reading the **sys_user** record of the connecting user. |
| `servicenow.verify_timezone` | **false** | An exception will be thrown if the ServiceNow user time zone is not "GMT". |
