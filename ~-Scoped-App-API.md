## Introduction
This page describes ServiceNow APIs created by installation of the DataPump App

## gettableschema
#### Input Parameters
* `tablename` - Name of a table
#### Sample Output
## getrunlist

Returns a list of jobs in a `ready` state.

#### Input Parameters
None
#### Sample Output

    {
      'runs': [
        {
          'sys_id':
          'number':
          'start':
        }
      ]
    }

## putrunstatus


