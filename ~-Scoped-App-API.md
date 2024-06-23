## Introduction
This page describes ServiceNow APIs created by installation of the DataPump App

## Get Table Schema
**HTTP Method:** GET

#### Path
`/schema/{tablename}`

#### Input Parameters
`{tablename}` - Name of a table

#### Sample Output

## Get Run List
Returns a list of jobs in a `ready` state.

**HTTP Method:** GET

#### Path
`/getrunlist`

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

## Get Run

**HTTP Method:** GET

#### Path
`/jobrun/{sys_id}`

#### Input Parameters
`{sys_id}` - `sys_id` of `x_108443_sndml_action_run`


#### Input Parameters


## Put Run Status
Used to update the status of a `x_108443_sndml_action_run` record.

**HTTP Method:** PUT

#### Path
`/jobrun/{sys_id}`

#### Sample Input
    {
      'sys_id':
      'status':
    }

