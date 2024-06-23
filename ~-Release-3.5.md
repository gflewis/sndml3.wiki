Release 3.5.0 is a significant upgrade to SNDML, and contains a number of enhancements to support a new release of the DataPump scoped app. The Java code has been significantly refactored. If you are exclusively using the YAML command line interface, then you may want to stick with 3.4.7 for now, as this release has been stable for since June 2022.

3.5.0 introduces significant changes in the Connection Profile. The most significant change is that the app now uses two separate sets of credentials for connecting to the ServiceNow instance:
* a user for reading ServiceNow data
* a user for interacting with the scoped app

This is done primarily for security reasons. When reading data from your instance, it is recommended that you use a read-only account. (This is done by granting the role `snc_read_only` to the user.) The account which interacts with the scoped app is NOT a read-only account. However, this account interacts only through scripted Web Services.

Whereas in 3.4.7 you might have a Connection Profile that looks like this:

    servicenow.instance=dev00000
    servicenow.username=admin
    servicenow.password=secret

    datamart.url=jdbc:mysql://localhost/sndm
    datamart.username=admin
    datamart.password=secret
    datamart.schema=sndm

In 3.5.0 it will look like this:

    reader.instance=dev00000
    reader.username=datamart.reader
    reader.password=secret

    app.instance=dev00000
    app.username=datamart.agent
    app.password=secret
    app.agent=main
    app.scope=x_108443_sndml

    database.url=jdbc:mysql://localhost/sndm
    database.username=admin
    database.password=secret
    database.schema=sndm

There has been some attempt made, for now, to support backwards compatibility with the old property prefixes.

The ServiceNow table layout is pulled through a Scripted REST API, so you no longer need to worry about access to `sys_dictionary` and `sys_db_object`.

The new version of the Scoped ServiceNow app and the associated Java app provide new mechanisms for running jobs. Previously (in 3.4.7), it was necessary to poll the ServiceNow instance for jobs ready to run. The new release allows the Java app to be installed on a MID Server or an HTTP Server, so that jobs can be started immediately.
