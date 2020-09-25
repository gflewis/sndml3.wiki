## 🚧 Under Construction 🚧 

The `bin` directory contains a collection of `bash` scripts for running SNDML. This structure allows for multiple SNDML configurations.

These scripts assume that the environment variable `$SNDML_HOME` is the name of the directory where SNDML has been installed, and that within `$SNDML_HOME` the following structure exists.

| File or directory | Description |
| ----------------- | ----------- |
| pom.xml | Maven POM file |
| src/ | Location of Java source code |
| target/ | Location of JAR files |
| configs/ | Configurations directory (excluded in .gitignore) |
| configs/xxxxx/ | `SNDML_CONFIG` |
| configs/xxxxx/.sndml_profile | `SNDML_PROFILE` - [[Connection Profile]] |
| configs/xxxxx/yaml/ | Location of YAML files |
| configs/xxxxx/metrics/ | Location of metrics files |
| configs/xxxxx/log/ | Location of log files |

The steps to create this structure are as follows.

1. In your `.profile` or `.bash_profile`, set the variable **$SNDML_HOME** to the directory where you have installed the SDNDL files.
2. Add `$SNDML_HOME/bin` to your **PATH**.
3. Add `/configs/` to your `.gitignore` file.
4. Within **$SNDML_HOME** create a directory named `configs`.
5. Within `configs` create a directory named `main` or `test` or `mydev` or whatever you want to call your first configuration. We will assume that you called it `mydev`.
6. Within this directory create a [[Connection Profile]] named `.sndml_profile`.
7. Create subdirectories named `yaml`, `metrics` and `log`.
8. Place your YAML files in the `yaml` directory. Each file should have a `.yaml` extension.

If you have multiple configurations that share the same set of YAML files, then `yaml` might not be a directory. It might be a symbolic link to a shared directory.

Most of the `bash` scripts require two arguments, the first of which is either the name of a config directory or the path of a config directory. If the config directory is the current directory, then you can use a period. For example:

    load-fg . incident_load

### <tt>generate-create <var>config</var> _tablename_</tt>
Print the SQL that would be used to create the SQL table. (The table is not actually created.)
###### Example

    generate-create . incident

### <tt>load-fg <var>config</var> <var>yamlfile</var></tt>
Run the loader in foreground. 
##### Example
Load using `$SNDML_HOME/configs/mydev/yaml/incident_load.yaml`

    load-fg mydev incident_load

### 🚧 <tt>load-bg <var>config</var> <var>yamlfile</var></tt>
Run the loader in background using `nohup`. Output will be sent to the `log` directory.

##### Example
Load using `$SNDML_HOME/configs/mydev/yaml/incident_load.yaml`

    load-bg mydev incident_load

### <tt>load-table <var>config</var> <var>tablename</var></tt>
Load a table. This is equivalent to the `-t` command line option.
#### Example

    load-table mydev incident

### <tt>sndml-setup</tt>
Defines functions which are used by the other scripts on this page.
