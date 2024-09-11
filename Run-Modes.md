## Introduction
When you run SNDML, you must specify two command line options.
> `--profile` _filename_ 

plus one of the following
> --yaml  _filename_ \
> --table  _tablename_ \
> --scan \
> --daemon \
> --jobrun  _sys_id_\
> --server

`--jobrun` and `--server` are new in version 3.5.

🟠 indicates that this mode is NOT used with the scoped app.\
🟢 indicates that this mode is used with the scoped app.

## Execution Modes
### `--yaml` _filename_
🟠 Loads a list of tables as specified in  [[YAML Configuration]].

### `--table` _tablename_
🟠 Simple table loader. This mode is not intended for production use since it provides limited options for configuring the table loader. However, it can be handy for testing connectivity or performing a quick load of a small table. You can optionally specify an encoded query with `--filter "encodedquery"`.

### `--scan`
🟢 Scan for and run all jobs which are in **Ready** state. After a job completes, the system will scan for additional jobs in **Ready** state. If there are no remaining jobs in **Ready** state then the program will terminate.

### `--daemon`
🟢 Similar to `--scan`, but the program runs in an endless loop. After performing a scan the program sleeps for some number of seconds (as configured in the [[Connection Profile 3.5]]) and then terminates.

### `--jobrun` _sys_id_
🟢 Executes a single load job, and then terminates. The `sys_id` of the **Job Run** record is specified as a command line argument. This mode is intended for use when running jobs via a MID Server. Each job runs in a separate process.

### `--server`
🟢 Run as an HTTP Server. The program listens on a TCP/IP port for requests from the scoped app, and executes each job in a separate thread.