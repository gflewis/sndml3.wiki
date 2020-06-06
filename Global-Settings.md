## Introduction
As of version 3.1.2, the only supported [[YAML file|YAML Configuration]] global settings are `metrics` and `threads`. Other settings must be specified in the [[Connection Profile]].

## Metrics
Specification of a metrics file. For additional information refer to [[Metrics]].

#### Example
    metrics: /sndml/profile/user.metrics

## Threads
Causes tables to be loaded in parallel (in separate threads). This parameter has no effect unless it is greater than 1.

#### Example

    # Load three tables at the same time
    threads: 3
    tables: [problem, incident, change_request] 

