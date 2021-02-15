## Overview
The YAML configuration file name is specified with a `-y` option on the command line as in this example:
<pre>
java -jar <i>jarfile</i> -p dev.profile -y users.yaml
</pre>

The file contains [[Global Settings]], followed by a list of tables to be loaded. For example

<pre>
metrics: user.metrics
tables:
- source: sys_user
- source: sys_user_group
- source: sys_user_grmember
</pre>

To specify multiple options for a table, use YAML syntax for an array of objects: 

<pre>
tables:
- source: sys_user_grmember
  target: group_member
  truncate: true
</pre>

or curly brackets:

<pre>
tables:
- {source: sys_user_grmember, target: group_member, truncate: true}
</pre>

JSON can also be used since YAML is a superset of JSON:

<pre>
{"tables":[{"source":"sys_user_grmember","target":"group_member","truncate":"true"}]}
</pre>

Keys and values are mostly case insensitive, except for table names which are case sensitive. This is okay:

    Tables:
    - {Source: incident}

This will **not** work:

    Tables:
    - {Source: Incident}

## Next
[[Table Settings]]
