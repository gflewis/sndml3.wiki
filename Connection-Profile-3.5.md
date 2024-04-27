## 🚫 This page documents 3.5 planned functionality

## ServiceNow Accounts
If you have installed and are using the DataPump App, then it is recommended that you use two separate user accounts to connect to your ServiceNow instance.
* **app** &mdash; This account is used to connect to the Datapump App but not to read data. This account should be granted `x_108443_sndml.daemon` role.
* **reader** &mdash; This account is used to read ServiceNow data records. This account should be granted `snc_read_only` role, plus additional roles as required to access records being exported.

If you are **NOT** using the DataPump App, then an option is provided to use a separate `dict` account for obtaining ServiceNow schema information. SNDML requires access to the following tables in order to read the schema:
* `sys_db_object`
* `sys_dictionary`
* `sys_glide_object` 

If you do not have production ACLs granting read access to these tables, then you have the option of reading dictionary from one instance (_e.g._ a non-production instance) and data from a different instance (_e.g._ a production instance). This option is not applicable if using the DataPump App since the app provides schema information via a scripted API.

## Reference
| Property Name | Vers | Alternate Name | Notes / Description |
| ------------- | ---- | -------------- | --------------------|
| `reader.instance` | 3.5 | `servicenow.instance` | Required. Name or URL of the ServiceNow instance from which data records will be retrieved. You can specify an instance name (_e.g._ `dev12345`) or a URL (_e.g._ `https://dev12345.service-now.com`) |
| `reader.username` | 3.5 | `servicenow.username` | Required. |
| `reader.password` | 3.5 | `servicenow.password` | Required. |
| `reader.pagesize` | 3.5 | `servicenow.pagesize` | Number of records to be processed at a time if not overridden at the table level. Default is 200. |
| `reader.verify_session` | 3.5 | `servicenow.verify_session` | Causes the loader, at startup, to verify that it can connect to ServiceNow by reading the **sys_user** record of the connecting user. Default is **true**. |
| `reader.verify_timezone` | 3.5 | `servicenow.verify_timezone` | Causes an exception will be thrown if the ServiceNow user time zone is not "GMT". Default is **false**. |
| `app.instance` | 3.5 | `servicenow.instance` | Recommended if using the **DataPump** app. Name or URL of the instance where the app is installed. |
| `app.username` | 3.5 | `servicenow.username` | Required if `app.instance` is specified. |
| `app.password` | 3.5 | `servicenow.password` | Required if `app.instance` is specified. |
| `app.scope` | 3.5 | `daemon.scope` | Default is `x_108443_sndml` |
| `app.agent` | 3.5 | `daemon.agent` | Default is `main` |
| `dict.instance` | 3.5 | `servicenow.instance` or `reader.instance` | Name or URL of the instance from which schema information will be obtained. This is optional and the default is to use `reader.instance`. This property is not applicable if using the DataPump app (_i.e._ if `app.instance` is specified.) |
| `dict.username` | 3.5 | `servicenow.username` or `reader.username` | Required only if `schema.instance` is specified. |
| `dict.password` | 3.5 | `servicenow.password` or `reader.password` | Required only if `schema.instance` is specified. |
