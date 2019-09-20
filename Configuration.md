## Introduction
AVAIN and its modules can be configured to a high degree. The default configuration file is located at [``config/default_config.txt``](https://github.com/DustinBorn/avain/blob/master/config/default_config.txt). With the [``-c``](Usage#c_flag) program argument, the user can specify their own custom configuration. The values in the custom config file overwrite the default values. The custom config does not have to contain all configuration parameters, only the ones that should be overwritten. This wiki page describes the existing configuration parameters for AVAIN's core and all of its current modules. How a module can use the AVAIN framework to specify its own configuration parameters is described on the [Creating a New Module](Creating-a-New-Module) wiki page.

## Core
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| modules | Comma separated list of module names | <ul><li>Specifies the modules to use</li><li>The name of a module is its path relative to the ``modules`` directory without the file extension</li></ul> | All available modules |
| default_trust | integer / float | Used by the [scan result processor](Result-Sharing) to assign a quality of data / trust value to results without such a value | 3 |
| scan_trust_aggr_scheme | one of {TRUST_MAX, TRUST_AGGR} | Tells the [scan result processor](Result-Sharing) how to aggregate quality of data / trust values | TRUST_AGGR |
| scan_result_aggr_scheme | one of {SINGLE, MULTIPLE, FILTER} | Tells the [scan result processor](Result-Sharing) how different scan results for the same service are aggregated | MULTIPLE |
| module_update_interval | integer | The time period in minutes after which all of the modules should be updated | 20160 (two&nbsp;weeks) |
| print_result_types | Comma separated list of [result types](Result-Sharing) | Tells AVAIN what shared results to print to the screen at the end of the vulnerability analysis | SCAN, WEBSERVER_MAP |
