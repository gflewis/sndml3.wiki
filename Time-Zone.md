## Time Zone

All date and timestamp processing is done in UTC. Dates and timestamps are stored in UTC in the SQL database. If you need to display dates and/or times using other time zones, you should set a database variable and allow the database client to do the translation. For MySQL, use the following to convert to US/Eastern

    set time_zone = 'US/Eastern';
