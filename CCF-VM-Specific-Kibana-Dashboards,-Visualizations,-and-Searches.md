## Using Kibana Pre-built Items
There are multiple ways to interface with the data and this document will show the following pre-built items included: Searches, Visualizations and Dashboards.  These were made to provide a way to easily start looking at data and maximize the data provided by CDQR and Plaso.  

They were made to be hierarchical so that Searches are used to make Visualizations which are then used to make Dashboards.  This means that changes to the saved searches will be automatically updated in the Visualizations and Dashboards that use them.

## Using Indices Intelligently
By default, CCF-VM has an index of “case_cdqr-*” and this allows for searching all data uploaded by CDQR.
 
##  Search just one host or collection of artifacts
To view data from just one host/collection of artifacts a new index is required.  To create a new index replace the “logstash-\*” in the upper white box with “case_cdqr-\<index_name\>\*”.  This must match what was used in the CDQR command line.   In this example, “case_cdqr-test*” is used.

Next, the white box under the “Time-field name” entry must have “datetime” populated in it and the “Create” button turned green.  If that does not happen then check the index name to ensure it is accurate.

## Data Cleanup
To remove the index go to the Elasticsearch-KOPF cluster management interface: http://<CCF-VM IP address or localhost>:9200/_plugin/kopf/#!/cluster

The Searches are linked to the Visualizations which are linked to the Dashboards. Changing any part of the link affects them all.

Saved Search -> Saved Visualization(s) -> Saved Dashboard

## Searches
16 pre-built searches in the CCF-VM.  Table below contains the list of the built in Kibana Searches in CCF-VM.

| Name               | Search String                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Anti-Virus         | parser:mcafee_protection OR parser:symantec_scanlog OR parser:ccleaner                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Appcompatcache     | parser:appcompatcache                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| File System        | parser:filestat OR parser:recycle_bin                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Firewall           | parser:winfirewall OR parser:mac_appfirewall_log                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Internet History   | parser:binary_cookies OR parser:chrome_cache OR parser:chrome_preferences OR parser:firefox_cache OR parser:firefox_cache2 OR parser:java_idx OR parser:msiecf OR parser:opera_global OR parser:opera_typed_history OR parser:safari_history OR parser:chrome_cookies OR parser:chrome_extension_activity OR parser:chrome_history OR parser:firefox_cookies OR parser:firefox_downloads OR parser:firefox_history OR parser:google_drive OR parser:windows_typed_urls                                        |
| Linux              | parser:bsm_log OR parser:popularity_contest OR parser:selinux OR parser:utmp OR parser:utmpx                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Mac                | parser:mac_keychain OR parser:mac_securityd OR parser:mactime OR parser:plist OR parser:airport OR parser:apple_id OR parser:ipod_device OR parser:macosx_bluetooth OR parser:macosx_install_history OR parser:macuser OR parser:maxos_software_update OR parser:plist_default OR parser:spotlight OR parser:spotlight_volume OR parser:time_machine OR parser:appusage OR parser:mackeeper_cache                                                                                                             |
| MFT                | parser:mft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Persistence        | parser:appcompatcache OR parser:bagmru OR parser:mrulist_shell_item_list OR parser:mrulist_string OR parser:mrulistex_shell_item_list OR parser:mrulistex_string OR parser:mrulistex_string_and_shell_item OR parser:mrulistex_string_and_shell_item_list OR parser:msie_zone OR parser:mstsc_rdp OR parser:mstsc_rdp_mru OR parser:userassist OR parser:windows_boot_execute OR parser:windows_boot_verify OR parser:windows_run OR parser:windows_sam_users OR parser:windows_services OR parser:winrar_mru |
| Prefetch           | parser:prefetch                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Registry           | parser:winreg OR parser:winreg_default                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Scheduled Tasks    | parser:winjob OR parser:windows_task_cache                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Search by MD5      | parser:mft AND md5_hash:*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| System Information | parser:rplog OR parser:explorer_mountpoints2 OR parser:explorer_programscache OR parser:windows_shutdown OR parser:windows_timezone OR parser:windows_usb_devices OR parser:windows_usbstor_devices OR parser:windows_version                                                                                                                                                                                                                                                                                 |
| USNJRNL            | parser:usnjrnl                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

## Visualizations
15 pre-built Visualizations in the CCF-VM.  Table below contains the list of the built in Kibana Visualizations in CCF-VM.

| Name             | Saved Search Used                    |
|------------------|--------------------------------------|
| Anti-Virus       | Anti-Virus                           |
| Appcompat        | Appcompatcache                       |
| File System      | File System                          |
| Firewall         | Firewall                             |
| Internet History | Internet History                     |
| Linux            | Linux                                |
| MAC              | Mac                                  |
| OS Version       | System Information                   |
| Parser Results   | <no filtering: all results in index> |
| Persistence      | Persistence                          |
| Prefetch         | Prefetch                             |
| Registry         | Registry                             |
| Scheduled Tasks  | Scheduled Tasks                      |
| User Information | <no filtering: all results in index> |


## Dashboards
Six pre-built Dashboards in the CCF-VM.  Table below contains the list of the built in Kibana Dashboards in CCF-VM.

| Name                               | Saved Visualization(s) Used   |
|------------------------------------|-------------------------------|
| IR_01 Parser Details               | Parser Results                |
| IR_02 General Information          | OS Version / User Information |
| IR_03 Anti-Virus / Firewall        | Anti-Virus / Firewall         |
| IR_04 Appcompat / Internet History | Appcompat / Internet History  |
| IR_05 Linux / Mac                  | Linux / Mac                   |
| IR_06 Persistence / Prefetch       | Persistence / Prefetch        |
