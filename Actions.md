## Action: Update

This is the default action (unless `truncate: true` is specified). It is effectively an "Upsert" (_i.e._ Update/Insert). The loader will first try to update the target table based on the primary key (`sys_id`). If the update is unsuccessful because the target record is missing then an insert will be performed.

This action may be combined with `created`, `since`, `filter` or `partition`. 

For incremental loads since the last run refer to [[Metrics]]. 

## Action: Insert

This is the default action if `truncate: true` is specified. The loader will insert the record into the target table. If a primary key violation occurs then the record will be skipped.

This action may be combined with `created`, `since`, `filter` or `partition`.

For loading history from large tables refer to [[Partition]].

## Action: Sync

This action compares the timestamps (`sys_updated_on`) in the source and target tables and based on this comparison it will insert, update, or delete the target record. The target record will be skipped if `sys_updated_on` matches.

This action may be combined with a `created` parameter if you only want to compare records created within a date range or since a certain date.

Use of `since` and `filter` is **not** permitted with this action.

For large tables the use of `partition` is recommended.

**Warning:** `action: sync` does **NOT** do a full record compare.

## Action: Prune

This action deletes records in the target table if those records have been deleted in the source table. The list of deleted records is determined by reading `sys_audit_delete`.

This action is typically combined with the `since` parameter, in which case the query will filter on `sys_audit_delete.sys_created_on`.

    tables
    - {source: change_task, action: prune, since: last}

Note that the Prune action is dependent on the audit records, so Prune cannot be used for a table which is not audited. In addition, Prune cannot be used for a table such as `task` which has been subclassed, because the table name in the audit record will be the subclass name (_e.g._ `change_task`).