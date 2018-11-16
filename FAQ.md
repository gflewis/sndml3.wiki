### ServiceNow field name too long

You can rename a field by editing the `fieldmaps` section of `sqltemplates.xml` as describe in [[Templates]].

### Records with empty `sys_created_on` not loaded

The default `created` range is `[void, start]`, which causes the loader to **not** load records inserted after the loader starts running. However, the resulting encoded query also causes records to not be loaded at all if `sys_created_on` is empty. The solution is to use `[void, void]` to override the default `created` range and a `filter` to specify the records that need to be loaded.

    created: [void, void], filter: sys_created_onISEMPTY

For additional details refer to [[Dates and Date Ranges]].


