* nutdrv_* naming
  - nutdrv_repeater
  - nutdrv_simu[lation]
  - nutdrv_snmp
  - nutdrv_modbus
  - nutdrv_usbhid 
  - ...
* address generic driver with
  - a generic engine
  - external mapping file, to ease adding new mapping while not overloading the driver,
* thread-safe code in libs, and main.cpp loader / "empty shell",
* callbacks with real interface (not void/void))
