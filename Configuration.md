## Introduction
AVAIN and its modules can be configured to a high degree. The default configuration file is located at [``config/default_config.txt``](https://github.com/DustinBorn/avain/blob/master/config/default_config.txt). With the [``-c``](Usage#c_flag) program argument, the user can specify their own custom configuration. The values in the custom config file overwrite the default values. The custom config does not have to contain all configuration parameters, only the ones that should be overwritten. This wiki page describes the existing configuration parameters for AVAIN's core and all of its current modules. How a module can use the AVAIN framework to specify its own configuration parameters is described on the [Creating a New Module](Creating-a-New-Module) wiki page.

## Nmap Scanner Module
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| add_nmap_params | string of program arguments | Specifies what additional program arguments to supply to the Nmap call | commented out |
| scan_type | string | The [scan types for Nmap](https://nmap.org/book/man-port-scanning-techniques.html) to use, e.g. S for Syn, U for UDP or SU for both | S |
| fast_scan | boolean | If true, scan with [``T5``](https://nmap.org/book/man-performance.html) timing template and [``-F``](https://nmap.org/book/man-port-specification.html) Nmap flag | False |
| add_scripts | comma separated list of Nmap scripts | Additional scripts that Nmap should use while scanning | default, http-headers, smb&#8209;os-discovery, banner |
| timing_template | integer | The [timing template](https://nmap.org/book/man-performance.html) for Nmap to use | 3 |

## CVE Analysis Module
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| DB_expire | integer | The time period in minutes after which the locally built NVD database expires and should be updated | 10080 (one&nbsp;week) |
| skip_os | boolean | Whether to skip searching for CVE / NVD entries for the OS node in a host's [scan result](Result-Sharing). Mosty likely, OS information is sparse in which case searching for entries takes a long time | True |
| max_cve_count | integer | The maximum number of CVE / NVD entries to put into the ```found_cves.json`` result file for a given CPE in a host's [scan result](Result-Sharing) | -1 (unlimited) |
| squash_cpes | boolean | If a given CPE is invalid or too imprecise, the module tries to discover appropriate sub CPEs. If ``squash_cpes`` is True, the CVEs for every discovered CPE are logically put under the original CPE in the JSON output file and not under the actual CPE they were discovered by. | True |
| allow_versionless_search | boolean | Whether to search for CVE / NVD entries for a CPE string without a version entry | True |
| max_print_count | integer | How many NVD entries per CPE to print on the screen during the analysis | 20 |


## Core
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| modules | Comma separated list of module names | <ul><li>Specifies the modules to use</li><li>The name of a module is its path relative to the ``modules`` directory without the file extension</li></ul> | All available modules |
| default_trust | integer / float | Used by the [scan result processor](Result-Sharing) to assign a quality of data / trust value to results without such a value | 3 |
| scan_trust_aggr_scheme | one of {TRUST_MAX, TRUST_AGGR} | Tells the [scan result processor](Result-Sharing) how to aggregate quality of data / trust values | TRUST_AGGR |
| scan_result_aggr_scheme | one of {SINGLE, MULTIPLE, FILTER} | Tells the [scan result processor](Result-Sharing) how different scan results for the same service are aggregated | MULTIPLE |
| module_update_interval | integer | The time period in minutes after which all of the modules should be updated | 20160 (two&nbsp;weeks) |
| print_result_types | Comma separated list of [result types](Result-Sharing) | Tells AVAIN what shared results to print to the screen at the end of the vulnerability analysis | SCAN, WEBSERVER_MAP |
