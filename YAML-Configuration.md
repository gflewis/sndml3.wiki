## Overview
The YAML configuration file name is specified with a `-y` option on the command line as in this example:
<pre>
java -jar <i>jarfile</i> -p dev.profile -y users.yaml
</pre>

The file contains [[Global Settings]], followed by a list of tables to be loaded. For example

    metrics: user.metrics
    tables:
    - sys_user
    - sys_user_group
    - sys_user_grmember

Keys and values are mostly case insensitive, except for table names which are case sensitive. This is okay:

    Tables:
    - {Source: incident}

This will **not** work:

    Tables:
    - {Source: Incident}

## List of Tables

Each entry in the list of tables can either be a scalar or a field map. The following two examples are equivalent.

<pre>
tables:
- sys_user
- sys_user_group
</pre>

<pre>
tables:
- {name: sys_user}
- {name: sys_user_group}
</pre>

Use the second format to specify additional options. For example,
<pre>
tables:
- {source: sys_user_grmember, target: group_member, truncate: true}
</pre>

Or vertically,
<pre>
tables:
- source: sys_user_grmember
  target: group_member
  truncate: true
</pre>

JSON can also be used since YAML is a superset of JSON.

    {"tables":[{"source":"sys_user_grmember","target":"group_member","truncate":"true"}]}

Refer to [[Table Settings]] for a list of available options.
