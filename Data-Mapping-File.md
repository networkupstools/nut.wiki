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

|*Field*|*Details*|*Example(s)*|
|:-----------|:------------|:------------|
|_*Name*_|Name of the Data Mapping File|Eaton (Aphel) Genesis II MIB (monitored ePDU)|
|_*Identifier*_|Single word identifier of the DMF|eaton_aphel_genesisII|
|_*Version*_|Version of the Data Mapping File for the specific device|0.46|
|_*DMFVersion*_|Version of the Data Mapping File specification used|1.0|
|_*Protocol or DriverName*_|Type of protocol, used by the drivers to match if appropriate|SNMP, USB/HID, XML/PDC<br>FIXME: Decide on wether Protocol or DriverName (or both?!).<br>DriverName is probably more suitable, since being more focused, while providing indirectly the supported Protocol|
|_*Description*_|Description of the Data Mapping File|Definitions to monitor Eaton and Aphel ePDUs using Genesis II SNMP MIB|
|_*Author*_|Author(s) and Copyright information|Arnaud Quette <arnaud.quette@gmail.com><br>Arnaud Quette <ArnaudQuette@Eaton.com>|
|_*License*_|License information|GNU GPL v2+|

### Possible additions to generic entries

Note: these field(s) are optional!


|Field|Details|Example|
|:-----------|:------------|:------------|
|_*ExtensionLibrary*_|Name or path to a library (.so, .dll) that provides additional callback functions<br>to process data. For more details, refer to [On the conversion functions](#NUTDataMappingFiles-extlib_inlinedscript)|nutdrv_snmp_eaton_genesis.so|
|_*Include*_|Directive to include an existing DMF into another one.<br>The use case is that a DMF may already exist in NUT, but with limited scope (entries).<br>And Eaton can extend this DMF with another one, possibly under a different license.|in Eaton_genesis_advanced (Eaton version)<br>=> Include Eaton_genesis_(NUT version)|

Other directives are under consideration, such as:

*   **Replace**: instead of extending an existing DMF, we may want to replace it.
    Rationale: instead of extending an existing DMF, shipped with NUT, we may want to fully override it.
    i.e. fully replace the provided DMF by another implementation. In this case, the Include directive would not be sufficient.

### Specific entries (applicable to specific drivers)

Specific global entries are mainly used for the initial matching of the right DMF by the drivers, or by the nut-scanner.
Depending on the protocol, different strategies are used.

#### <a name="snmp_sysObjectID"></a>SNMP driver

For SNMP, the discovery / DMF matching strategy is that:

*     We try first to match the sysObjectID, when provided.
*     If sysObjectID is not missing, we use the provided device.model entry to match the DMF.
*     This requires a general manifest file that provides these information, as it is currently with mib2nut_info_t.<br>The creation of this manifest file requires a script that iterates over all DMFs, and automatically create this file using the DMF information.

**Note:** all these fields are mandatory!

|Field|Details|Example|
|:-----------|:------------|:------------|
|*sysObjectID*|systemObjectID, allowing to detect if the DMF is applicable to a target (or discovered device)<br>**Note:**This can also be a list of sysOIDs.|.1.3.6.1.4.1.17373 |

#### XML/HTTP (XML/PDC) driver

...To be completed

#### USB/HID driver

...To be completed

#### Modbus driver

...To be completed

## Data mapping entries

### General considerations

Data Mapping entries are the actual mapping between protocol specific data and NUT namespace.

These entries MUST list the following information to be useful:
* protocol-specific-variable: for example, an SNMP OID, XML/PDC data, ...
* NUT variable name: the NUT data that will receive and store the protocol-specific-variable value
    *   Reference: NUT command and variable naming scheme
        *        [Formatted version](http://www.networkupstools.org/docs/developer-guide.chunked/apa.html)
        *        [Plain text version](https://github.com/networkupstools/nut/blob/master/docs/nut-names.txt)
    *   Note: in case there is no suitable variable in NUT namespace, an RFC must be issued to the NUT project to propose a new variable and get an approval.
* flags: information related to the type of data, so that the NUT driver knows how to process it. It can be
    *   a variable (value only),
    *   a command (stop an outlet, launch battery test, ...)
    *   or a setting (change a parameter in the device)
* Data value lookup information: a reference to the below presented [value lookup structure](#value_lookup_structure), to transform the protocol-specific-variable value into NUT standard compliant ones.

### General format specification


|Field|Details|Comments|Allowed values|Example value|
|:-----------|:------------|:------------|:------------|:------------|
|_*NUTVariable*_|NUT variable name||String value.|device.model|
|*_ProtocolVariable_*|Protocol variable name||String value.|Protocol dependent:<br>* SNMP: .1.3.6.1.4.1.17373.3.1.1.0"<br>* XML: "System.Description"<br>* HID: N/A in its current form|
|_*NUTFlags*_|NUT general data flags (used by *dstate_setflags*())|Relates to [nut/include/extstate.h](https://github.com/networkupstools/nut/blob/master/include/extstate.h#L16)<br>#define ST_FLAG_RW               0x0001<br>#define ST_FLAG_STRING        0x0002<br>#define ST_FLAG_IMMUTABLE  0x0004<br>Extended (FFE: For Future Extension)|String value.<br>Data type related:<br><br>* _*Integer* _(default if nothing specified),<br>* _*String*_,<br>* _*Float*_<br>Data access related:<br><br>* _*ReadOnly* _(default if nothing specified),<br>* _*ReadWrite*_<br>* _*Immutable*_<br>* _*Sensitive* _(value published as ****,<br>apart if user logged with right privileges ; FFE)|"String, ReadWrite"|
|_*NUTVariableLength*_|NUT general data length (used by *dstate_setaux*())<br>i.e. maximum length of the string|NUT checks for max. 256 chars for ST_FLAG_STRING|Integer value|32|
|_*DriverFlags*_|Drivers specific flags|Usefulness needs to be asserted WRT_*NUT_variable_flags*_<br>*FIXME: Consider merging both to simplify*{color}|String value.|Static|
|*_DefaultValue_*|Default value if the data can't be retrieved|If DefaultValue is present, and the data can't be retrieved,<br>the data will still be published by NUT.<br>Otherwise, if omitted, the data will not be published.|String value.|"Eaton Powerware ePDU Monitored"|
|_*ValueLookup*_|A named reference to the value lookup structure||String value.<br>Can be:<br><br>* _*NULL* (*empty*), i.e. not specified<br>* an existing callback function, either:<br>** in the driver (built-in),<br>** in the extension library,<br>** as inlined-code (embedded script)||

### JSON format specification

    "<NUT variable>" : {
      "ProtocolVariable" : "...",
      "NUTFlags" : "...",
      "NUTVariableLength" : "...",
      "DriverFlags" : "...",
      "DefaultValue" : "...",
      "ValueLookup" : "..."
    }

### Example (SNMP)

    "device.model" : {
      "ProtocolVariable" : ".1.3.6.1.4.1.17373.3.1.1.0",
      "NUTFlags" : "ST_FLAG_STRING",
      "NUTVariableLength" : "32",
      "DriverFlags" :  [ "SU_FLAGS_STATIC", "SU_FLAGS_ABSENT", "SU_FLAGS_OK"],
      "DefaultValue" : "Eaton Powerware ePDU Monitored",
      "ValueLookup" : { "..." }
    }
