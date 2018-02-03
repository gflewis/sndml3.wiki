## Time Zone

All date and timestamp processing is done in UTC. Dates and timestamps are stored in UTC in the SQL database. If you need to display dates and/or times using other time zones, you should set a database variable and allow the database to do the translation. For MySQL, use the following to convert to US/Eastern

    set time_zone = 'US/Eastern';

## Date Format

Dates and timestamps must be in "YYYY-MM-DD" or "YYYY-MM-DD HH:MM:SS" format. Dates and timestamps are assumed to be UTC.

## Variables

The following pre-defined variables which can be used instead of a hard-coded date.

| Variable | Description |
|----------|-------------|
| `start`  | The start time of this load. |
| `today`  | The start time of this load truncated to midnight UTC. |
| `last`   | This start time of the last load (requires a metrics file). |
| `void`   | No date. (See note under [Date Range](#date-range)) |

## Relative Dates (Date Expressions) 

You can construct a date expression by appending a relative interval to a date variable (except `void`). The interval must be preceded by `-` or `+` with no spaces. Units are expressed using one of the following:
* `m` - Minutes
* `h` - Hours
* `d` - Days

| Expression  | Description |
|-------------|-------------|
| `start-1d`  | Start time minus 1 day |
| `today-1d`  | Today minus 1 day, (_i.e._ yesterday) |
| `today+4h`  | 4 AM UTC |
| `start-3d`  | Start time minus 3 days |
| `start-36h` | 36 hours ago |
| `last-15m`  | 15 minutes before the last load (based on the start time in the metrics file) |
 
If the variable is `start`, then it can be omitted:

| Expression | Description |
|------------|-------------|
| `-2d` | 2 days ago |
| `-2h` | 2 hours ago |

## Date Range
A date range is an array with an array with two dates: a starting date and an ending date. The starting date is inclusive. The ending date is exclusive. The following two examples (which are equivalent) represent all records created during the month of January 2017 (UTC).

    created: [2017-01-01, 2017-02-01]

    created: ["2017-01-01 00:00:00", "2017-02-01 00:00:00"]

If the second date is omitted, it assumed to be `start`. These three equivalent examples represent all records created after December 2016.

    created: 2017-01-01

    created: [2017-01-01]

    created: [2017-01-01, start]

The reserved variable `void` is used to represent no date. The following example represents all records created before January 2017.

    created: [void, 2017-01-01]

The following example represents all records created after December 2016, potentially including records created after the start of the load.

    created: [2016-12-31, void]

## Examples
Here are some examples of using relative dates and date ranges.

Load all incidents updated since 1:00 AM EST (6:00 AM UTC)

    table:
    - {name: incident, since: today+6h}

Load all incidents created or updated in the last 36 hours

    tables:
    - {name: incident, since: -36h}

Load all incidents created or updated since the last incident load

    metrics: incident.metrics
    tables:
    - {name: incident, since: last}

Load all sys_email and sys_email_log records created since the last load

    metrics: email_update.metrics
    - {name: sys_email, created: last}
    - {name: sys_email_log, created:last}

Load all incidents created in January or February 2017

    tables:
    - {name: incident, created: [2017-01-01, 2017-03-01]}

Load all incidents created in January or February 2017 EST (UTC-5)

    tables:
    - {name: incident, created: ["2017-01-01 05:00:00", "2017-03-01 05:00:00"]}
 
