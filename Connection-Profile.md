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
