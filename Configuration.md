## Introduction
AVAIN and its modules can be configured to a high degree. The default configuration file is located at [``config/default_config.txt``](https://github.com/DustinBorn/avain/blob/master/config/default_config.txt). With the [``-c``](Usage#c_flag) program argument, the user can specify their own custom configuration. The values in the custom config file overwrite the default values. The custom config does not have to contain all configuration parameters, only the ones that should be overwritten. This wiki page describes the existing configuration parameters for AVAIN's core and all of its current modules. How a module can use the AVAIN framework to specify its own configuration parameters is described on the [Creating a New Module](Creating-a-New-Module) wiki page.

## Core
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| modules | Comma separated list of module names | <ul><li>Specifies the modules to use</li><li>The name of a module is its path relative to the ``modules`` directory without the file extension</li></ul> | All available modules |