## Overview
Release 3.5 is a significant upgrade to SNDML, and contains a number of enhancements to support a new release of the [DataPump scoped app](https://gflewis.github.io/sndml3/). The Java code has been significantly refactored. If you are exclusively using the YAML command line interface, then you may want to stick with 3.4.6 for now, since it has been stable since June 2022.

## Connection Profile
3.5 introduces significant changes in the Connection Profile. The most significant change is that the app now uses two separate sets of credentials for connecting to the ServiceNow instance:
* a user for reading ServiceNow data
* a user for interacting with the scoped app

This is done primarily for security reasons. When reading data from your instance, it is recommended that you use a read-only account. (This is done by granting the role `snc_read_only` to the user.) 

The account which interacts with the scoped app is NOT a read-only account. However, this account interacts only through scripted Web Services.

The ServiceNow table layout is pulled through a Scripted REST API using the scoped app account, so you no longer need to worry about access to `sys_dictionary` and `sys_db_object`.

Whereas in 3.4.6 you might have a Connection Profile that looks like this:

    servicenow.instance=dev00000
    servicenow.username=admin
    servicenow.password=secret

    datamart.url=jdbc:mysql://localhost/sndm
    datamart.username=admin
    datamart.password=secret
    datamart.schema=sndm

    daemon.agent=main
    daemon.scope=x_108443_sndml

In 3.5 it will look like this:

    reader.instance=dev00000
    reader.username=datamart.reader
    reader.password=secret

    app.instance=dev00000
    app.username=datamart.agent
    app.password=secret
    app.agent=main

    database.url=jdbc:mysql://localhost/sndm
    database.username=admin
    database.password=secret
    database.schema=sndm

In order to maintain backwards compatibility with 3.4, the original property names remain available.
The list of property default values and alternate names is maintained in the file
[property_names.xml](https://github.com/gflewis/sndml3/blob/master/src/main/resources/property_names.xml).
For more information on the Connection Profile refer to [[Connection Profile 3.5]].

## Scoped App Upgrade and new Command Line Options

The new version of the Scoped ServiceNow app and the associated upgraded version of the Java app provide new mechanisms for running jobs. Previously (v3.4.6) it was necessary to poll the ServiceNow instance for jobs ready to run. The new release allows the Java app to be installed on a MID Server or as an HTTP Server, so that jobs can be started immediately.

For details refer to [[Run Modes]].

The `--jobrun <sys_id>` command line option is designed for use when SNDML is installed on a MID Server. In this scenario, the DataPump App executes a PowerShell (for Windows) or Bash (for Linux) script on the MID Server as soon the **Job Run** is placed in a `Ready` state. The script executes a Java program (SNDML), passing in the `sys_id` of the **Job Run** as an argument. SNDML runs that single job and then shuts down. In this case the **Agent** configuration will look like this:

<img width="800" alt="autostart_mid_server" src="https://github.com/user-attachments/assets/8e0dfbf3-d4ad-48b9-a322-5e5d6c773002">

The `--server` command line option implements `com.sun.net.httpserver.HttpServer`, which is a simple HTTP Server. The SNDML Server listens on a TCP port for jobs that are ready to run. The HTTP request contains the `sys_id` of the **Job Run** record. SNDML then connects to the ServiceNow instance over a secure HTTPS connection (using credentials from the Connection Profile), and locates the **Job Run** record using the `sys_id`. If the **Job Run** record is not found or is not in a `Ready` state, then the HTTP request is rejected. If the Job Run is found then the Server responds with an `OK` and starts running the job. All further communications occur over the secure HTTPS connections.

If the `--server` command line option is used, then the HTTP port is specified in the Connection Profile as shown here:

    server.port=5124

and also in the **Agent** configuration as shown here:

<img width="800" alt="http_server_host2" src="https://github.com/user-attachments/assets/48897b5b-1ae6-4058-bb00-a0fb2df9f554">

## Cancel an executing job

The "Cancel" UI Action on the Job Run form works as follows:
1. The **UI Action** sets the `status` field of the `x_108443_sndml_action_run` record to `cancelled`.
2. The next time the Java app calls the `JobRunStatus PUT` API to update the status, the ServiceNow script detects that the record status has been changed, and it returns an HTTP status of 410 (Gone).
3. The Java code detects the 410 error, and throws a `JobCancelledException`.