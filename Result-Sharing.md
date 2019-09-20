## Introduction
One feature of the AVAIN framework is that modules can share results which are automatically aggregated by the AVAIN core. This decreases the overall scanning / analysis work that modules have to do, as prior results can just be reused. It also allows for the creation of more sophisticated modules. As of now, result sharing only works for so called AVAIN results, which each have a predefined format and their own result processor class that is responsible for the aggregation and other tasks. The format of all AVAIN results is JSON or a Python dict, respectively. Apart from the AVAIN results, the idea exists to add simple result sharing without any aggregation etc. in the future.

This wiki page describes the format of the three currently available AVAIN result types: scan results, webserver map results and vuln score results. How modules can actually share these results is described on the [Creating a New Module](Creating-a-New-Module) wiki page.

## Scan Result
An example scan result looks like the following (as JSON):
```json
{
   "192.168.178.36": {
      "os": [
         {
            "name": "Apple OS X 10.10.X",
            "cpes": [
               "cpe:/o:apple:mac_os_x:10.10"
            ],
            "accuracy": "97"
         }
      ],
      "ip": {
         "addr": "192.168.178.36",
         "type": "ipv4"
      },
      "tcp": {
         "80": [
            {
               "portid": "80",
               "protocol": "tcp",
               "cpes": [
                  "cpe:/a:apache:http_server:2.4.33"
               ],
               "name": "Apache httpd 2.4.33",
               "service": "http"
            }
         ]
      }
   },
   "trust": 4
}
```
For brevity, only one host is shown above. All hosts are indexed by their (IPv4) network address. Their content is another object that can contain several more fields. AVAIN requires the ``os``, ``tcp`` and ``udp`` fields to abide by a certain format:
* The ``os`` node is a list that contains one or more OS information nodes. If an OS information node has an entry called ``cpes``, it has to be a list of CPEs for the detected / presumed OS. ``name`` has to be the OSs name as string.
* The ``tcp`` and ``udp`` entries are each dissected into objects for every detected port, hence their indexing by port numbers.
* Every port node contains one or more port information nodes stored within a list, similar to the "os" node. For port information nodes the same rules apply for the ``name`` and ``cpes`` entry as for OS information nodes. Furthermore, if the ``service`` field exists, it has to be a string describing the service, e.g, ``"ssh"`` or ``"http"``.

Additionally, a scan result can contain one or more ``"trust"`` fields that can reside on any one of the different hierarchy levels. This fields symbolizes how much a module trusts its results, i.e. how accurate and valuable it perceives its results to be. It is basically a quality of data indicator. The value of the ``"trust"`` field can be any integer or floating point number. Apart from the aforementioned restrictions, scan results can contain other custom information, which is not specially aggregated like the constrained information is.

### Aggregation
<!-- say where to find the aggregated files in the output -->

## Webserver Map Result
...

## Vuln Score Result
The format for vulnerability score results is fairly simple. An example result is:
```json
{
    "192.168.0.24": 6.8,
    "192.168.0.42": 7.9,
    "192.168.0.64": 9.8,
    "192.168.0.78": 8.2,
    "192.168.0.101": 7.4
}
```
It is as simple as listing every host with its vulnerability / security score. The score has to be a float between 0 and 10. Apart from that there are no restrictions. The semantic meaning behind the score should be somewhat aligned to the [CVSSv3.1 framework|(https://www.first.org/cvss/) by considering the attack vector of the discovered vulnerability of a host.

### Aggregation
<!-- say where to find the aggregated files in the output -->