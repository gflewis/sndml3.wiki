The Connection Profile is a properties file that looks like this:

    servicenow.instance=dev00000
    servicenow.username=admin
    servicenow.password=secret
    datamart.url=jdbc:mysql://localhost/sndm
    datamart.username=admin
    datamart.password=secret

At a minimum, the connection profile must contain these six values, but it may also contain other [[Global settings]].

You can specify the ServiceNow instance using an instance name, or a full URL.

    servicenow.instance=https://dev00000.service-now.com

If you are using a database that supports schemas (<i>e.g.</i> Oracle or PostgreSQL) then you can also specify a schema.

    datamart.schema=sndm

If the value of a property is enclosed in backticks, then it will be passed to `Runtime.exec()` for evaluation. For example, if you have the LastPass CLI installed in `/usr/local/bin`, then you may be able to do something like this:

    servicenow.password=`/usr/local/bin/lpass show --password my.servicenow.password`
    datamart.password=`/usr/local/bin/lpass show --password my.database.password`
