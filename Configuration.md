## Introduction
AVAIN and its modules can be configured to a high degree. The default configuration file is located at [``config/default.txt``](https://github.com/ra1nb0rn/avain/blob/master/config/default.txt). With the [``-c``](Usage#c_flag) program argument, the user can specify their own custom configuration file or an existing configuration profile. The values in the custom config file overwrite the default values. The custom config does not have to contain all configuration parameters, only the ones that should be overwritten. It is advised that the user supplies their own configuration file instead of manually overwriting the default configuration file. This wiki page describes the structure of the configuration file, the concept of configuration profiles and the existing configuration parameters for AVAIN's core and all of its current modules. How a module can use the AVAIN framework to specify its own configuration parameters is described on the [Creating a New Module](Creating-a-New-Module) wiki page.

## Structure
Like in many programming languages, comments can be made with ``//`` and ``/* */``. The strings surrounded by ``[`` and ``]`` specify the module the following configuration settings apply to. Every setting has to be placed on a separate line. Settings are specified using a ``key = value`` structure. The keys and values can be custom for every module; mostly AVAIN does not have restrictions on keys or values. For examples, have a look at the folder of configuration profiles [``config``](https://github.com/ra1nb0rn/avain/blob/master/config).

## Configuration Profiles
Configuration profiles are essentially the same as normal configuration files. By placing these files into AVAIN's designated [``config``](https://github.com/ra1nb0rn/avain/blob/master/config) directory, they become configuration profiles. The good thing about configuration profiles is that you can use them globally without having to know the exact file path of the configuration file. For example, say you are in AVAIN's base directory and want to use a custom config file called ``myconfig.txt`` that is placed in AVAIN's ``config`` directory. When you call AVAIN, you can now either specify this configuration using its filepath:
```
avain -n 192.168.0.42 -c config/myconfig.txt
```
or by referring to its configuration profile:
```
avain -n 192.168.0.42 -c myconfig
```
Again, you can use the latter call from anywhere on the file system and your custom config from ``myconfig.txt`` will be used. Generally, to specify a profile to use via the [``-c``](Usage#c_flag) argument, you simply have to give it the name (or an unambiguous prefix thereof) of the file within the config directory *without its file extension*. Note: in case of a naming conflict of a local file that has no extension and configuration profile, the local file will be used by AVAIN.

## Module & Core Configurations

### Core
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| modules | Comma separated list of module names | <ul><li>Specifies the modules to use</li><li>The name of a module is its path relative to the ``modules`` directory without the file extension</li></ul> | All available modules |
| default_trust | integer / float | Used by the [scan result processor](Result-Sharing) to assign a quality of data / trust value to results without such a value | 3 |
| scan_trust_aggr_scheme | one of {TRUST_MAX, TRUST_AGGR} | Tells the [scan result processor](Result-Sharing) how to aggregate quality of data / trust values | TRUST_AGGR |
| scan_result_aggr_scheme | one of {SINGLE, MULTIPLE, FILTER} | Tells the [scan result processor](Result-Sharing) how different scan results for the same service are aggregated | MULTIPLE |
| print_result_types | Comma separated list of [result types](Result-Sharing) | Tells AVAIN what shared results to print to the screen at the end of the vulnerability analysis | SCAN, WEBSERVER_MAP |
| module_update_interval | integer | The time period in minutes after which all of the modules should be updated | 20160 (two&nbsp;weeks) |
| automatic_module_updates | boolean | Whether module data should be updated automatically after every ``module_update_interval`` minutes or not | True |


### Nmap Scanner Module
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| add_nmap_params | string of program arguments | Specifies what additional program arguments to supply to the Nmap call | is commented out |
| scan_type | string | The [scan types for Nmap](https://nmap.org/book/man-port-scanning-techniques.html) to use, e.g. S for Syn, U for UDP or SU for both | S |
| fast_scan | boolean | If true, scan with [``T5``](https://nmap.org/book/man-performance.html) timing template and [``-F``](https://nmap.org/book/man-port-specification.html) Nmap flag | False |
| add_scripts | comma separated list of Nmap scripts | Additional scripts that Nmap should use while scanning | default, http-headers, smb&#8209;os-discovery, banner |
| timing_template | integer | The [timing template](https://nmap.org/book/man-performance.html) for Nmap to use | 3 |


### CVE Analysis Module
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| DB_expire | integer | The time period in minutes after which the locally built NVD database expires and should be updated | 10080 (one&nbsp;week) |
| skip_os | boolean | Whether to skip searching for CVE / NVD entries for the OS node in a host's [scan result](Result-Sharing). Mosty likely, OS information is sparse in which case searching for entries takes a long time | True |
| max_cve_count | integer | The maximum number of CVE / NVD entries to put into the ``found_cves.json`` result file for a given CPE in a host's [scan result](Result-Sharing) | -1 (unlimited) |
| squash_cpes | boolean | If a given CPE is invalid or too imprecise, the module tries to discover appropriate sub CPEs. If ``squash_cpes`` is True, the CVEs for every discovered CPE are logically put under the original CPE in the JSON output file and not under the actual CPE they were discovered by. | True |
| allow_versionless_search | boolean | Whether to search for CVE / NVD entries for a CPE string without a version entry | True |
| max_print_count | integer | How many NVD entries per CPE to print on the screen during the analysis | 20 |
| allow_general_with_cpes | boolean | NVD entries often affect standalone software. However, sometimes only combinations of software are vulnerable. If this parameter is False, the module retrieves NVD entries for such combinations only if both softwares are specific and have versions. As an example, if we scan a WordPress version, an NVD entry for a WordPress plugin would not be returned if it doesn't affect the specifically scanned WordPress version. | False |


### Hydra Credential Brute Forcer for SSH
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| wordlists | a comma separated list of wordlists to use | <ul><li>Wordlists need to be specified as absolute path or relative to the module's (working) directory</li><li>Wordlists have to have one ``name:password`` entry per line</li></ul> | The [Mirai wordlist](https://github.com/ra1nb0rn/avain/blob/master/modules/login_bruteforce/wordlists/mirai_user_pass.txt) |
| tasks | integer | The number Hydra tasks (or threads) to use | 4 |


### Hydra Credential Brute Forcer for Telnet
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| wordlists | a comma separated list of wordlists to use | <ul><li>Wordlists need to be specified as absolute path or relative to the module's (working) directory</li><li>Wordlists have to have one ``name:password`` entry per line</li></ul> | The [Mirai wordlist](https://github.com/ra1nb0rn/avain/blob/master/modules/login_bruteforce/wordlists/mirai_user_pass.txt) |
| tasks | integer | The number Hydra tasks (or threads) to use | 16 |
| timeout | integer | The number of seconds after which to kill the Hydra process. Sometimes Hydra cannot brute force a Telnet service properly, so killing the process is the fallback strategy. | 300 (5&nbsp;minutes) |


### Gobuster Directory Brute Force Module
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| wordlist | filepath to wordlist | The filepath needs to be absolute or relative to the module's (working) directory | [Dirbuster's small directory wordlist](https://www.owasp.org/index.php/Category:OWASP_DirBuster_Project#The_DirBuster_Lists) |
| extensions | comma separated list | list of file extensions to search for (no extension is always searched for) | php, html |
| depth | integer | The maximum depth to brute force to (base = depth 1), e.g. the directory ``/news/december/`` is not brute forced for new paths by default | 2 |
| threads | integer | How many threads gobuster should use | 10 |
| do_reverse_dns | boolean | Whether to lookup an IPs domain name and use that for brute forcing | True |
| allow_file_depth_search | boolean | Whether to brute force what appears to be file endpoints for new directories, e.g. to find the path /index.php/news | False |
| exclude_dirs | comma separated list of directories | Directories that should not be brute forced | js, css |
| per_directory_timeout | integer | Specifies a timeout in seconds after which to kill the gobuster process for the current directory in case brute forcing takes too much time | 300 (5&nbsp; minutes) |
| per_host_timeout | integer | Specifies a timeout in seconds after which to stop bruteforcing the current host, in case the host is too slow | 1800 (30&nbsp;minutes) |


### Web Crawler / Scraper Module
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| do_reverse_dns | boolean | Whether to lookup an IPs domain name and use that for brute forcing | True |
| max_depth | integer | Specifies the maximum depth to crawl / scrape, e.g. by default the path ``/news/december/resources/`` is not scraped. Specify an integer < 0 to for unlimited.| 3 |
| user_agent | string | The user agent string to use while crawling | Mozilla/5.0 (X11; Linux x86_64; rv:60.0) Gecko/20100101 Firefox/60.0 |
| cookie_str | string | The cookies to use while crawling, e.g. authorization cookies. A cookie is specified as key=value pair. Different cookies are separated in the string via a semicolon. This format is equal to the format of the ``document.cookie`` variable in JavaScript.  | "" (None) |
| exclude_paths | list | A comma-separated list of regex strings (surrounded by ") that specify paths (incl. query) to exclude from crawling  | "" (None) |
| use_selenium | boolean | Whether to use Selenium to crawl websites dynamically, execute the scripts on a website, and observe the made HTTP requests to find new URLs and GET / POST parameters | True |
| extract_info_from_forms | boolean | Parse HTML forms in a website's source code to extract new URLs and GET / POST parameters | True |
| extract_comments | boolean | Whether to extract comments from the source code of crawled websites | True |
| use_linkfinder | boolean | Whether to use LinkFinder to extract new URLs. LinkFinder can lead to false positives. | False |
| check_linkfinder | boolean | Whether to check discovered URLs by LinkFinder for existence to weed out false positives | True |
| linkfinder_check_timeout | boolean | How long to wait for a response when checking for a URLs existence | |
| crawl_parameter_links | boolean | Whether to crawl paths again, but with different GET parameters than before | True |
| max_path_visits | integer | How many times max to visit / crawl a path. E.g. if a timestamp is included into the URL via a GET parameter, without using ``max_path_visits`` we would crawl forever. On the other hand, if a website uses GET parameters to send the visitor to a specific page, we may miss pages if this parameter is set too low. | 250 |


### SQLMap Module
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| cookie_str | string | The cookies to use while testing, e.g. authorization cookies. A cookie is specified as key=value pair. Different cookies are separated in the string via a semicolon. This format is equal to the format of the ``document.cookie`` variable in JavaScript.  | "" (None) |
| user_agent | string | The user agent string to use while testing | Mozilla/5.0 (X11; Linux x86_64; rv:60.0) Gecko/20100101 Firefox/60.0 |
| exclude_paths | list | A comma-separated list of regex strings (surrounded by ") that specify paths (incl. query) to exclude from testing  | "" (None) |
| default_fill_value | string | If an HTTP parameter has no value, fill with this value for injection tests | avain |
| threads | integer | Max number of concurrent HTTP requests sqlmap makes | 4 |
| level | integer | sqlmap test level (see: https://github.com/sqlmapproject/sqlmap/wiki/Usage#level) | 1 |
| risk | integer | risk of tests to perform (see: https://github.com/sqlmapproject/sqlmap/wiki/Usage#risk) | 1 |
| num_common_params | integer | The number of other HTTP parameters that should change for different tests of a HTTP parameter | 1 |
| max_per_param_tests | integer | The maximum number of tests per HTTP parameter (multiple tests are done only if the param's usage differs) | 3 |
| param_test_rate | float | The rate of HTTP parameters to test per URI path. GET / POST are handled separately. *Must be between 0 and 1*. | 0.75 |
| min_params_test_count | integer | The minimum number of  HTTP parameters to test per URI path, overwriting results param_test_rate | 5 |
| ignore_code | string | Comma-separated list of HTTP codes to ignore when testing (see https://github.com/sqlmapproject/sqlmap/wiki/Usage#ignore-problematic-http-error-code) | 404 |
| follow_refresh_intent | boolean | Whether to follow a refresh intent (refresh signaled inside HTML: ``<meta http-equiv="refresh" content="...">)`` | False |
| show_sqlmap_output | boolean | Print the full output of every sqlmap call made (very verbose) | False |
| dump_data | boolean | If SQL Injections are found, exploit these to dump DB data & tables | False |
| var_optimal | float | Optimal variance of a HTTP parameter (used for computing commonality scores of HTTP params). *Must be between 0 and 1* | 0.8 |
| weight_frequency | float | Importance of frequency of HTTP parameters (used for computing commonality scores of HTTP params). *Must be between 0 and 1* | 0.75 |
| weight_variance | float | importance of variance of HTTP parameters (used for computing commonality scores of HTTP params). *Must be between 0 and 1* | 0.25 |


### SMB Enumeration Module
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| use_nmap_scripts | boolean | Whether the Nmap SMB vulnerability scripts should be used | True |
| accounts | list of tuples | List of accounts to use for authentication to SMB services while enumerating | is commented out |


### WPScan Module
| Parameter name | Type | Description | Default |
|:---:|:---:|---|:---:|
| multiple_wp_sites | boolean | Whether one host (ip + port + hostname) can serve multiple WordPress sites at different paths | False |
| cookie_str | string | The cookies to use when scanning with WPScan | "" (None) |
| user_agent | string | The user agent to use when scanning with WPScan | Mozilla/5.0 (X11; Linux x86_64; rv:60.0) Gecko/20100101 Firefox/60.0 |
| wpvulndb_api_token | string | For WPScan to show vulnerabilities of the scanned WordPress site, you need to specify an WPVulnDB Token for WPScan to use, see https://github.com/wpscanteam/wpscan#vulnerability-database. However, because WPScan can reliably determine the WordPress version and AVAIN comes with its own vulnerability database (CVE / NVD), most, if not all, vulnerabilities can be found without a specified token. | "" (None) |
| max_threads | integer | The max threads to use within WPScan | 5 |
| disable_tls_checks | boolean | "Disables SSL/TLS certificate verification, and downgrade to TLS1.0+" (from WPScan help) | True |
| stealthy | boolean | Use a random user agent and passive detection methods (see WPScan help) | False |
| plugins_detection_mode | string | The WPScan plugins detection mode to use ("passive", "aggressive", or "mixed"). Note that "aggressive" and "mixed" can significantly increase scan time. | passive |
