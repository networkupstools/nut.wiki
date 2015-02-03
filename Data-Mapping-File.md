This is the specification of the NUT Data Mapping File.

Requirements
------------

tracker #https://github.com/networkupstools/nut/issues/182

NUT drivers (SNMP, XML/PDC, USB/HID, ...) hold hard-coded textual data, that maps NUT variables to the protocols-native ones. For example, each interesting SNMP OID (data) as an entry (line) in the snmp-ups driver that tells it how to retrieve and process this data:
https://github.com/networkupstools/nut/blob/master/drivers/eaton-mib.c#L253
https://github.com/networkupstools/nut/blob/master/drivers/apc-mib.c#L153
https://github.com/networkupstools/nut/blob/master/drivers/mge-xml.c#L903

These data should be moved out the drivers source code, into some text files, so that these data can be created and edited without the need to recompile NUT.

A specification is under writing to describe the Data Mapping File (DMF / .dmf)

Specification
-------------
This format is used to store mapping data that feed the various generic NUT drivers, such as snmp-ups, netxml-ups, usbhid-ups, ...


