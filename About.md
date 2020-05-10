**sndml3** (ServiceNow Data Mart Loader) is the third major iteration of a project that was started in 2012 to create a Java application that could load data from ServiceNow into an SQL database. The application uses the REST and SOAP APIs to extract meta-data and data from ServiceNow. It creates tables in an SQL database based on meta-data extracted from ServiceNow. 

This site provides pre-built JAR files for Oracle, Microsoft SQL Server, MySQL and PostgreSQL. Because **sndml3** relies on JDBC for database interaction, it should work with any relational database.

**sndml3** is a command line application. It is typically run from the Linux or Windows command line. Script files with load instructions are written in [[YAML|YAML Configuration]]. Since the application tends to pull a lot of data from ServiceNow over the internet, it is best to run it from a hosted environment such as AWS. 

**sndml3** supports a number of number of [[load operations|Action]]. The three most common use cases are:
* Initial loading of tables (`action: insert` which is often combined with `partition: month` for particularly large tables)
* Incremental loading of records which have been updated or inserted since the last run based on **sys_updated_on** (`action: update, since: last`)
* Periodic synchronization to account for any differences including record deletions (`action: sync`)

This program is freely distributed software. You are welcome to redistribute and/or modify it. This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY, explicit or implied. 

## Next
[[Getting Started]]