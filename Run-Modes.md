### Introduction
When you run SNDML, you must specify 
> `--profile` _filename_ 

plus one of the following options
> --yaml  _filename_ \
> --table  _tablename_ \
> --scan _sys_id_ \
> --jobrun \
> --daemon \
> --server

🟢 indicates that this mode is used with the scoped app.\
🟠 indicates that this mode is NOT used with the scoped app.

### 🟠 `--yaml` _filename_
### 🟠 `--table` _tablename_
Simple table loader. This mode is not intended for production use. However, if is handy if you want to test connectivity or do a quick load of a small table. You can optionally specify an encoded query with `--filter "encodedquery"`.
### 🟢 `--scan`
Scan for and run all jobs which are in **Ready** state. After a job completes, the system will scan for additional jobs in **Ready** state. If there are no remaining jobs in **Ready** state then the program will terminate.
### 🟢 `--daemon`
Similar to `--scan`, but the program runs in an endless loop. After performing a scan the program sleeps for some number of seconds (as configured in the [[Connection Profile 3.5]] and then terminates.
### 🟢 `--jobrun` _sys_id_
### 🟢 `--server`
