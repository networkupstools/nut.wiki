# Introduction

NUT generic drivers (SNMP, XML/PDC, USB/HID, and upcoming Modbus) hold hard-coded textual data that map NUT variables to the native protocols ones.
As an example, each interesting SNMP OID (data) as an entry (line) in the snmp-ups driver, or more precisely in a subdriver implementation file (such as eaton-mib for Eaton ePDUs G1 and G2 declarations) that instructs the driver how to retrieve and process this data.

`{ "device.model", ST_FLAG_STRING, SU_INFOSIZE, ".1.3.6.1.4.1.534.6.6.7.1.2.1.2.0", "Eaton Powerware ePDU", SU_FLAG_STATIC | SU_FLAG_OK, NULL, NULL },`

Reference: https://github.com/networkupstools/nut/blob/master/drivers/eaton-mib.c#L240 

The above example maps the SNMP OID (numeric format) ".1.3.6.1.4.1.534.6.6.7.1.2.1.2.0" to the NUT variable "device.model".
It also instruct the snmp-ups driver that this is a static string (i.e. retrieved only once at startup time).
Also, in case of failure to retrieve the SNMP OID value, the default value "Eaton Powerware ePDU" will be published by NUT.

Hard-coded means that these declarations are located in implementation files (.c).
So each data addition requires recompilation of the driver, which is painful for a user and developer point of view.
Even more for BIOS since we will largely be expanding the devices support scope.


As a corollary, holding these declarations in the driver binary implies that these drivers are growing (in size) very fast.
So moving these information out of the driver binary will additionally improve the driver footprint and efficiency, which is desirable.

**These data should be moved out of the drivers source code, into some text files, so that these data can be created and edited without the need of recompiling NUT drivers.**

# Data Mapping Files specification proposal

This is the consolidated proposal of the Data Mapping Files (DMF) specification.
It takes into account the various comments, along with REQs and EXs requirements, both from the NUT Community and Eaton, in a consolidated form.

**Notes:**

*   Provided examples are based on [eaton-mib](https://github.com/networkupstools/nut/blob/master/drivers/eaton-mib.c) (Eaton ePDUs G1 and G2 declarations for snmp-ups),
*   The selected implementation format is JSON, for its flexibility and extensibility.
    Moreover, it's aligned with the state-of-the-art, and permit a wide consolidation of requirements.
    Other considered format were [TOML](https://github.com/toml-lang/toml)and NUT historic INI style.

## Notes on the scope of DMF

Data mapping files will in the end have to cover requirements for all the generic NUT drivers, either currently existing or upcoming (REQ requirements).
That is to say:

*     snmp-ups (existing)
      *   Note: this driver is scheduled for rewrite ([NUT Github #20: SNMP driver Gen3](https://github.com/networkupstools/nut/issues/20))
*     netxml-ups (existing)
      *   Notes: this driver is scheduled for evolution ([NUT Github #188: Add support for Eaton XML/PDC v4](https://github.com/networkupstools/nut/issues/188))
*     nutdrv_modbus (not yet existing)
      *   Note: this driver is scheduled for implementation ([NUT Github #50 Modbus driver](https://github.com/networkupstools/nut/issues/50))
*     usbhid-ups and mge-shut (existing)

This will probably imply some drivers evolution, which is for example scheduled for the SNMP driver.
Otherwise, the loader function of the driver (or common function) will take care of the suitable transformation to match the currently available data structures.

Moreover, some additional inputs and requirements were considered (Eaton EX (extended / optional) requirements).

## Global section

The global section provides generic information on the Data Mapping File, and its applicability.
It is partially equivalent to mib2nut_info_t for snmp-ups, and similar structures in other drivers.

### Generic entries (applicable to all drivers)

**Note:** all these fields are mandatory!