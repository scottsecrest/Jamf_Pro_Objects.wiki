Welcome to the Jamf_Pro_Objects wiki!

## Details: 

### Supported Objects:
buildings, departments, categories, sites, ldapservers, userextensionattributes, computerextensionattributes, directorybindings, diskencryptionconfigurations, distributionpoints, dockitems, ibeacons, netbootservers, packages, printers, removablemacaddresses, scripts, softwareupdateservers, webhooks, networksegments, mobiledeviceextensionattributes, users, usergroups, classes, advancedusersearches, ebooks, advancedcomputersearches, computergroups, computerinvitations, licensedsoftware, macapplications, osxconfigurationprofiles, policies, restrictedsoftware, computers, advancedmobiledevicesearches, mobiledeviceapplications, mobiledeviceconfigurationprofiles, mobiledevicegroups, mobiledevices

### Options:

1) GET: GET all objects by ID from Jamf Pro API
2) CLEAN:
* Removes elements: "site", "category", "computers", "student_ids", "teacher_ids", "student_group_ids", "teacher_group_ids", "mobile_device_group_ids", "scope", "xprotect_version", "expiration_date_utc", "expiration_date_epoch", "remote_management", "self_service_categories", "self_service_icon"
* Modifies values: For Computers and Mobile Devices only - modifies values by incrementing starting at 1000: "name", "serial_number", "udid", "mac_address", "alt_mac_address", "wifi_mac_address", "bluetooth_mac_address"
3) POST: Attempts to POST all local XML in /path/to/Jamf_Pro_Objects/JSSResources/, if status = 409 then attempt PUT
4) EXIT: Moves logs into working directory and exists.

_Hidden Option_ 5) DELETE: **CAUTION!!!** This option is destructive. It deletes all objects from Jamf Pro API, which is why it is hidden.