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



Sandbox
-------

- check [TomL|https://github.com/toml-lang/toml], which is very similar to NUT config files format
- how to address code-snippets inlined (small data processing functions, that are not present in the driver)?
- preliminary format:
  * variables declaration:
    [<nut varname>]
    varname = "<variable name, depending on the protocol>"
    flags = "driver specific flags..."
    default_value = "..."
    function = "function or lookup table to process data values (can be empty or omitted)"

  * values lookup declaration:

    [<value lookup name>]
    ...

- examples:
  * variables declaration:

    [device.model]
    varname = ".1.3.6.1.4.1.534.6.6.7.1.2.1.2.0"
    flags = "ST_FLAG_STRING SU_FLAG_STATIC"
    default_value = "Eaton Powerware ePDU"

  * values lookup declaration:
    