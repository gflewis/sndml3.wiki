## Time Zone

All date and timestamp processing is done in UTC. Dates and timestamps are stored in UTC in the SQL database. The `sys_user` record for the ServiceNow account which is used by SNDML should specify the Time Zone as "GMT".

Modern databases have time zone capabilities built-in. If you need to display dates and/or times in your local time, then you should allow the DBMS do the translation. For MySQL, use the following to convert to US/Eastern:

    set time_zone = 'US/Eastern';
