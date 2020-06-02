## 🚧 Under construction for 3.1.2 🚧 
The `bin` directory contains a collection of `bash` scripts for running SNDML.

These scripts assume that the environment variable `$SNDML_HOME` is the name of the directory where SNDML has been installed, and that within `$SNDML_HOME` the following structure exists.

| File or directory | Description |
| ----------------- | ----------- |
| pom.xml | Maven Project Object Model |
| src/ | Location of source code |
| target/ | Location of JAR files |
| profiles/ | Profiles directory (excluded in .gitignore) |
| profiles/xxxxx/ | `SNDML_BASE` |
| profiles/xxxxx/.sndml_profile | `SNDML_PROFILE` |
| profiles/xxxxx/yaml/ | Location of yaml files |
| profiles/xxxxx/metrics/ | Location of metrics files |
| profiles/xxxxx/log/ | Location of log files |

1. In your `.profile` or `.bash_profile`, set the variable `$SNDML_HOME` to the directory where you have installed the SDNDM files.
2. Add `/profiles/` to your `.gitignore` file.
