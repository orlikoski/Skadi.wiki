Must complete the steps to setup the CCF-VM automation script found on [Automation-Setup: CCF-VM](https://github.com/rough007/CCF-VM/wiki/Automation:-Configure-CCF-VM-and-Install-Automation-Script) prior to running these tests

# Assumptions
1. The `otto_rsa` private key is readable by user performing tests and is stored in /tmp/otto_rsa
2. `localhost` resolves to 127.0.0.1
3. No firewalls or other issues are blocking this communication
4. If on a remote device replace `localhost` with the resolvable FQDN or IP address for the CCF-VM server and ensure that TCP port 22 is allowed from the testing device to the CCF-VM server

# Tests
* [Testing Operating System (OS) Commands](https://github.com/rough007/CCF-VM/wiki/Automation:-Testing-Operating-System-(OS)-Commands)
* [Testing Data Process (DP) Commands](https://github.com/rough007/CCF-VM/wiki/Automation:-Testing-Data-Process-(DP)-Commands)
* [Testing ElasticSearch (ES) Commands](https://github.com/rough007/CCF-VM/wiki/Automation:-Testing-ElasticSearch-(ES)-Commands)
* [Testing TimeSketch (TS) Commands](https://github.com/rough007/CCF-VM/wiki/Automation:-Testing-TimeSketch-(TS)-Commands)

