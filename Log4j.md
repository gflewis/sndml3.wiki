SNDML3 uses [Apache Log4j 2](https://logging.apache.org/log4j/2.x/) for logging. To specify an alternate configuration file use the `-D` Java command line option to set the value of the `log4j.configurationFile` property, as in this example.

    java -ea -Dlog4j.configurationFile=log4j-debug.xml -jar ...

You can create a Log4j configuration file by extracting and modifying **/src/main/resources/log4j2.xml** or **/src/test/resources/log4j2-test.xml**.

