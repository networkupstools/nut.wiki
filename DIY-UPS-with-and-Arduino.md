# WARNING! WARNING! WARNING!
Be careful! Building this sort of project involves potentially lethal mains level voltage and potentially high current. You need to understand how to do this safely, size components appropriately, etc.

NOTE: As of 2024-05-16, this is a work in progress.

# ROUGH OUTLINE
## NUT communication using Arduino
The overall idea is to use an Arduino Pro Micro (built in USB connector) and the [HIDPowerDevice Arduino Library](https://github.com/abratchik/HIDPowerDevice) project. As of NUT v2.8.2, an Arduino Pro Micro using this library in a sketch will be correctly detected by NUT using the Arduino sub-driver for usb-hid. See `drivers/arduino-hid.c` in the NUT source code for details.

The HIDPowerDevice library has a sample sketch as an example. The rough idea is that once you initialize the library, you send reports to NUT periodically calling a `sendReport` function with various flags set. Ex:

`PowerDevice.sendReport(HID_PD_PRESENTSTATUS, &iPresentStatus, sizeof(iPresentStatus));`
`iPresentStatus` is a bitfield with a ton of info in it, like:
`PRESENTSTATUS_ACPRESENT`, `PRESENTSTATUS_DISCHARGING`, `PRESENTSTATUS_CHARGING`, etc. See the project for full details. 

A minimal implementation would look for the status of mains AC on a pin using an [opto-isolated AC detection module](https://www.amazon.com/gp/product/B082PWV586), then set or clear `HID_PD_PRESENTSTATUS` and call `sendReport()`

A next step would be to use a voltage divider to sense the DC voltage and turn it into a percentage you can report with `PowerDevice.sendReport(HID_PD_REMAININGCAPACITY, &iRemaining, sizeof(iRemaining));`

## UPS components
With the above Arduino handling status updates to NUT there are many choices for cobbling together a UPS.

### Minimal online double conversion architecture
Sample 12V equipment. Can be used for loads less than 800-1000W. Beyond this, use 24/48V 
* 12V Pure sine inverter. It's going to run 24/7 so reliability may be a concern. Possibly derate it to extend lifetime?
* 12V Lead acid battery bank. Size this for the load and the run time you want.
* PowerMax RV 12V converter/charger. This does AC/DC conversion, chargers the battery, powers and inverter when AC power is on.
* Cables to connect the above. Size them for the load. 4/6/8AWG may be needed depending on equipment and load.


### Notes about battery choices
#### 12/24/48V systems
A rough guide is: For less than 1000W, 12V is ok. From 1000-2000W 24V is ok. Above 2000W, use 48V.
Generally, you will find more equipment choices at 12V. But, be careful because some 12V equipment assumes 12V always means "lead acid batteries" and that may not be what you choose. Going to a higher voltage system allows smaller diameter cables connecting things. As of May 2024, there are more choices in 48V equipment than a few years ago, I think mostly because folks are scaling up home solar systems. 24V feels like it is getting more rare. 

#### Battery chemistry
This is a deep topic, there's no single right answer. Keep in mind the use case for your UPS. For many people, the battery is fully charged almost 100% of the time and discharged rarely. In many cases, a lead acid battery can be very cost effective for this. 