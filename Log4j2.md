SNDML3 uses [Apache Log4j2](https://logging.apache.org/log4j/2.x/) for logging. To specify an alternate configuration file use the `-D` Java command line option to set the value of the `log4j.configurationFile` property. For example:

    java -ea -Dlog4j.configurationFile=log4j-debug.xml -jar ...

You can create a Log4j configuration file by extracting and modifying **/src/main/resources/log4j2.xml** or **/src/test/resources/log4j2-test.xml**.

If you are using a Log4j Pattern Layout, then the following MDC variables are available:

| Name | Description |
|------|-------------|
| `%X{table}` | Name of the ServiceNow table being accessed (`source`) |
| `%X{context}` | Name of the table loader (`name`) or the target table (`target`) |
| `%X{uri}` | URI of of the REST, SOAP or JSONv2 API |

`%marker` will be set to one of the following values
* INIT
* FINISH
* SCHEMA
* REQUEST
* RESPONSE
* PROCESS
* TEST

