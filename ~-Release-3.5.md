Release 3.5.0 is a significant upgrade to SNDML, and contains a number of enhancements to support a new release of the DataPump scoped app. The Java code has been significantly refactored. If you are exclusively using the YAML command line interface, then you may want to stick with 3.4.7 for now, since it has been stable for since June 2022.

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

The new version of the Scoped ServiceNow app and the associated upgraded version of the Java app provide new mechanisms for running jobs. Previously (in 3.4.7), it was necessary to poll the ServiceNow instance for jobs ready to run. The new release allows the Java app to be installed on a MID Server or an HTTP Server, so that jobs can be started immediately.

The `--jobrun <sys_id>` command line option is designed for use when SNDML is installed on a MID Server. In this scenario, the DataPump App executes a PowerShell (for Windows) or Bash (for Linux) script on the MID Server as soon the Job Run is placed in a `Ready` state. The script executes a Java program, passing in the `sys_id` of the Job Run as an argument. The Java program executes that single job and then shuts down.

The `--server` command line option implements `com.sun.net.httpserver.HttpServer`, which is a simple HTTP Server. The Java program listens on a TCP port for jobs that are ready to run. This implementation uses HTTP, and not HTTPS, which is okay since no identifying information is transmitted over the HTTP connection. The HTTP request simply contains the `sys_id` of the Job Run record. The Java program (Server) then connects to the ServiceNow instance over a secure HTTPS connection, and locates the Job Run. If the Job Run is not found or is not in a `Ready` state, then the HTTP Request is rejected and no identifying information is return. If the Job Run is found then the Server responds with an `OK` and starts running the job. All further communications occur over the secure HTTPS connection.

If the `--server` command line option is used, then the HTTP is specified in the Connection Profile as shown here:

    server.port=5124

and also in Agent configuration as shown here:

<img width="800" alt="http_server_host2" src="https://github.com/user-attachments/assets/48897b5b-1ae6-4058-bb00-a0fb2df9f554">


