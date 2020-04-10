## Introduction
AVAIN is a **modular** framework for the vulnerability analysis or penetration test of computer networks and individual machines. As such, its functionality is highly dependent on its modules. This wiki page describes what kind of modules avain *currently* has, what they can do, how their output looks like and what other tools and data they use.

## Module Overview

### Nmap Scanner
* **Path**: [``modules/nmap``](https://github.com/DustinBorn/avain/tree/master/modules/nmap)
* **Description:**
  * Configurable Nmap scan (with additional scripts)
  * Aggregation of Nmap's results:
    * Correlation of different results within Nmap's output
    * Determination of most likely OS judging by Nmap's OS, service &amp; script results
* **Output files:**
  * Raw Nmap txt output
  * Raw Nmap XML output
  * An AVAIN [scan result](Result-Sharing)
  * Several files that contain information about the modules's aggregation decisions (mostly useful for debugging)
* **Used Software:** [Nmap](https://nmap.org) (Apt / Homebrew)

***

### CVE Analyzer
* **Path**: [``modules/cve_correlation``](https://github.com/DustinBorn/avain/tree/master/modules/cve_correlation)
* **Description:**
  * Uses the shared AVAIN [scan result](Result-Sharing) to look up CVE / NVD information for OS and services
  * Use CVE / NVD information and Exploit DB data to search for available exploits
  * Uses a locally built NVD database to find fitting CVE / NVD and EDB entries (i.e. the module works *offline*)
  * The update interval of the local database is configurable
  * **Only** works for OS &amp; services that have a [CPE](https://csrc.nist.gov/projects/security-content-automation-protocol/specifications/cpe/) string in the scan result
  * The module file is executable and can be run without AVAIN by supplying a [CPE](https://csrc.nist.gov/projects/security-content-automation-protocol/specifications/cpe/) string and a file to write the results to
* **Output files:**
  * A file containing all found NVD entries for every service on every scanned host. Every entry contains the CVE ID, a description, a link to the entry on the NVD's website, a CVSSv3 score &amp; the CVSS attack vector and if available links to public exploits on EDB.
  * A CVE summary file that shows the number of CVE / NVD entries found for every service and the aggregated CVSSv3 score  for every service and for the host itself
  * An AVAIN [vuln score](Result-Sharing) result
  * Several files that contain information about the modules's aggregation decisions (mostly useful for debugging)
* **Used Software:**
  * [Sqlite3](https://www.sqlite.org/index.html) (Apt / Homebrew)
  * [cvsslib](https://github.com/ctxis/cvsslib) (Pip)
  * [packaging](https://pypi.org/project/packaging/) (Pip)
  * [Nlohmann's JSON parser for C++](https://github.com/nlohmann/json)
  * [SQLiteCpp](https://github.com/SRombauts/SQLiteCpp) (Git submodule)
* **Used data:**
  * [NVD vulnerability data feeds](https://nvd.nist.gov/vuln/data-feeds)
  * [CVE <-> EDB mapping information from cve-searchsploit](https://github.com/andreafioraldi/cve_searchsploit)
  * [Data from the Exploit DB](https://www.exploit-db.com/) as necessary

***

### Gobuster Directory Brute Force
* **Path**: [``modules/web/gobuster``](https://github.com/DustinBorn/avain/tree/master/modules/web/gobuster)
* **Description:**
  * Directory brute force based on the given AVAIN [scan result](Result-Sharing)
  * Configurable wordlist, extensions, depth and more
  * Configurable timeout per directory and host
  * Directories to exclude from the brute force can be configured
* **Output files:**
  * The full gobuster output
  * An AVAIN [webserver map](Result-Sharing)
* **Used Software:** [gobuster](https://github.com/OJ/gobuster) (Apt / Go / Homebrew)

***

### Web Crawler / Scraper
* **Path**: [``modules/web/crawler``](https://github.com/DustinBorn/avain/tree/master/modules/web/crawler)
* **Description:**
  * Uses the given AVAIN [scan result &amp; webserver map](Result-Sharing) to crawl every host with an HTTP(s) server running
  * Uses [Scrapy]() at its base and parses HTML forms to discover GET / POST parameters
  * Uses [https://github.com/SeleniumHQ/selenium] &amp; [https://github.com/wkeeling/selenium-wire] to crawl website dynamically, i.e. execute the scripts and observe the HTTP requests made
  * Discovers new domains and source code comments
  * Can use [LinkFinder](https://github.com/GerbenJavado/LinkFinder) to search for more URLs in code
* **Output files:**
  * The full scrapy output
  * An AVAIN [webserver map](Result-Sharing)
  * The discovered comments in txt an JSON format
  * The discovered domains
* **Used Software:**
  * [Scrapy](https://github.com/scrapy/scrapy) (Pip)
  * [Selenium](https://github.com/SeleniumHQ/selenium) & [Selenium-wire](https://github.com/wkeeling/selenium-wire) (both via Pip)
  * [comment_parser](https://github.com/jeanralphaviles/comment_parser) (Pip)
  * [Chromedriver](https://github.com/SeleniumHQ/selenium/wiki/ChromeDriver) (Apt)
  * [LinkFinder](https://github.com/GerbenJavado/LinkFinder) (via download of repository)
* **Problem:**
  * In some cases the crawler can get stuck when using Selenium. If that happens, simply [disable Selenium crawling in the config of this module](https://github.com/DustinBorn/avain/wiki/Configuration#web-crawler--scraper-module)

***

### SQLMap Module
* **Path:** [``modules/web/sqlmap``](https://github.com/DustinBorn/avain/tree/master/modules/web/sqlmap)
* **Description:**
  * Uses the given AVAIN [scan result &amp; webserver map](Result-Sharing) to test every host with an HTTP(s) server for SQL Injections in its parameters and cookies.
  * Because this can take a long time, the number and type of parameters can be influenced via [the module's configuration](https://github.com/DustinBorn/avain/wiki/Configuration#sqlmap-module)
  * If configured, it can use found SQL Injections to dump data
* **Output files:**
  * A file that contains all found SQL Injections, including type information
  * The entire SQLMap output with and without coloring
  * The directory that SQLMap created and used to store its final and intermediate results in
  * If SQL Injections were found and data was dumped, all the dumped data
* **Used software:**
  * (SQLMap](https://github.com/sqlmapproject/sqlmap)
* **Note:**
  * SQLMap in some cases may have side effects that change DB data if SQL Injections are found. Therefore you may not want to disable this module against a sensitive or valuable system.

***

### SMB Enumeration
* **Path:** [``modules/smb/avain_enum.py``](https://github.com/DustinBorn/avain/tree/master/modules/smb/avain_enum.py)
* **Description:**
  * Enumerates SMB services to discover shares, users and other things
  * By default only uses a guest account, but further accounts to use for authentication [can be configured](https://github.com/DustinBorn/avain/wiki/Configuration#smb-enumeration-module)
  * Uses all Nmap SMB vulnerability scripts to check whether SMB services are vulnerable
* **Output files:**
  * Output of SMBMap
  * Output of Enum4Linux
  * Output of Nmap SMB vulnerability scripts
* **Used software:**
  * [SMBMap](https://github.com/ShawnDEvans/smbmap)
  * [Enum4Linux](https://github.com/portcullislabs/enum4linux) (*only if available; has to be installed manually by the user*)
  * [Nmap SMB vulnerability scripts](https://github.com/nmap/nmap/tree/master/scripts)
* **Note:**
  * Some Nmap vulnerability scripts can cause Denial of Service. Therefore if you use this module (is enabled by default) against a sensitive or valuable system, [disable usage of the Nmap scripts via the config](https://github.com/DustinBorn/avain/wiki/Configuration#smb-enumeration-module).

***

### WPScan Module
* **Path:** [``modules/web/cms_scanner/wpscan``](https://github.com/DustinBorn/avain/tree/master/modules/web/cms_scanner/wpscan)
* **Description:**
  * Uses the given AVAIN [scan result &amp; webserver map](Result-Sharing) to find common WordPress paths and files, e.g. ``wp-content``, anywhere on the web server
  * Uses WPScan to analyze the WordPress instance for version, installed plugins, users and other information
* **Output files:**
  * WPScans output with and without coloring
  * A file containing URLs to every discovered WordPress installation
* **Used software:**
  * [WPScan](https://github.com/wpscanteam/wpscan)

***

### SSH Credential Brute Force
* **Path**: [``modules/login_bruteforce/hydra_ssh``](https://github.com/DustinBorn/avain/tree/master/modules/login_bruteforce/hydra_ssh)
* **Description:**
  * Uses the given AVAIN [scan result](Result-Sharing) and [Hydra](https://github.com/vanhauser-thc/thc-hydra) to brute force SSH servers for valid login credentials
  * Number of tasks &amp; wordlist to use are configurable
* **Output files:**
  * The full Hydra output as txt and JSON
  * A list of found valid credentials
* **Used Software:** [Hydra](https://github.com/vanhauser-thc/thc-hydra) (Apt / (Homebrew))
* **Note:** There are problems ([see Hydra's README](https://github.com/vanhauser-thc/thc-hydra/)) with Hydra and its SSH support on macOS. Therefore installing a good version of Hydra with working SSH support on macOS needs to be done manually.

***

### Telnet Credential Brute Force
* **Path**: [``modules/login_bruteforce/hydra_telnet``](https://github.com/DustinBorn/avain/tree/master/modules/login_bruteforce/hydra_telnet)
* **Description:**
  * Uses the given AVAIN [scan result](Result-Sharing) and [Hydra](https://github.com/vanhauser-thc/thc-hydra) to brute force Telnet servers for valid login credentials
  * Number of tasks &amp; wordlist to use are configurable
  * **Note:** there have been issues with running Hydra against Telnet servers. Therefore this module times Hydra out after a configurable period of time. In case a timeout occurred, a special ``timeout.txt`` file is output as part of the module's results.
* **Output files:**
  * The full Hydra output as txt and JSON
  * A list of found valid credentials
  * In case of a timeout: ``timeout.txt``
* **Used Software:** [Hydra](https://github.com/vanhauser-thc/thc-hydra) (Apt / (Homebrew))
