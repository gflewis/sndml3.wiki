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

The names of keys are case insensitive. Values are not. This is okay:

    Tables:
    - {Source: incident}

This will **not** work:

    Tables:
    - {Source: Incident}

## List of Tables

Each entry in the list of tables can either be a scalar, or an associative array. If the latter, then a "source" field is required. The following two examples are equivalent.

<pre>
tables:
- sys_user
- sys_user_group
</pre>

<pre>
tables:
- {source: sys_user}
- {source: sys_user_group}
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

Refer to [[Table Settings]] for additional details.
