---
title: "DevDeck One: an open-source Linux phone for building electronics anywhere"
github: "https://github.com/Jpwaters09/DevDeck"
description: "DevDeck is an open-source, modular Linux phone combining a smartphone, portable computer and electronics development platform in one device.\n\nPowered by a Raspberry Pi Compute Module 5, it features a touchscreen, camera, 4G, GPS, a range of built-in sensors, NFC and a rechargeable battery, all housed in a custom 3D-printed enclosure.\n\nAn onboard ESP32-S3 exposes GPIO pins, allowing users to connect and control their own electronic circuits on the go. Replaceable modules make the hardware repairable and upgradeable.\n\nDevDeck will also feature a custom interface, SDK, on-device AI and HDMI desktop mode, making it a versatile platform for communication, computing and electronics experimentation."
created_at: "2026-12-12"
total_time: "54h"
---

# December 13, 2026: Researched and found suitable components
<!-- fabricate:entry 6198 -->

Compiled the following into the BOM file (more components to be added later, these are the main ones):
- Researched what compute module is best for this use case, went with the Raspberry Pi CM5 8gb RAM, 64GB storage, wireless, which will be able to run small AI models
- Researched what 4G modem is the best, went with the Quectel EG25GLGD-128-SGNS
- Researched what display is best to use, went with the Waveshare 6.25inch DSI Capacitive Touch Display Type B
- Found other components including camera, microcontrollers, battery, power/battery management, ports, audio components, NFC and antennas, motion and compass ICs, light and proximity sensors, vibration, LED (for the torch), and power/volume/action buttons.

![](https://fabricate.hackclub-assets.com/87235a5e26c3e826ea532a7fb9c9660adc31c30a2739d81e800a9d030b93966b/image-png/Capture.PNG)

**Total time spent: 5h**

# December 15, 2026: Researched and added more components onto the BOM list
<!-- fabricate:entry 6434 -->

Added the following into the BOM file (more components to be added later, these are the main ones):
 - SD card reader controller
 - 1.8V supply IC
 - ESD protection for HDMI, USB and SIM
 - 3.3V supply IC
 - 5V load switch
 - VBUS MOSFET
 - Level shifter for the modem
 - SIM card reader
 - U.FL connectors
 - LTE main, diversity and GNSS antennas
 - FPC connector for CM5
 - MIPI connectors for display and camera
 - Crystal for NFC IC

Changed the proximity sensor to one that is supported by the mainline kernel driver.

![](https://fabricate.hackclub-assets.com/ce0d7f893b6db0919520944e93ba54f57262dd4e489303a5a4942db248870c03/image-png/image_2026-12-15_202829102.png)

**Total time spent: 2h**

# December 16, 2026: Added more componenets to the BOM and mapped I2C addresses
<!-- fabricate:entry 6579 -->

Added the following components to the BOM:
 - RTC battery holder
 - Torch LED driver
 - Raspberry Pi CM5 passive heat sink

Also mapped every I2C address to avoid conflicts.

![](https://fabricate.hackclub-assets.com/ca7c69a66d9d57b72449f8c93cdc265d2b4d57023d03f28bc98fd2abfede743f/image-png/image.png)
![](https://fabricate.hackclub-assets.com/4046cfc6fdac6d0f53d7fd33da9892e679661037773aa6d1b5b79dd54776cd72/image-png/image.png)

**Total time spent: 2h**

# December 18, 2026: Finished off the BOM and started the schematic
<!-- fabricate:entry 6792 -->

Added a WIFI/Bluetooth antenna to the BOM.
Started the schematic in KiCad, added the USB-C, USB PD IC, and battery charging IC symbols, and wired them up.

![](https://fabricate.hackclub-assets.com/f3b967c3cb9878fd234b041d8b4639c07f07f653ea32d22921d7e9f09aaaacf5/image-png/image_2026-12-18_192818150.png)

**Total time spent: 5h**

# December 22, 2026: Finished the power schematics, starting CM5 and cellular
<!-- fabricate:entry 7393 -->

Finished and revised the power input and charging, and the power regulation schematics.
Started the compute module and cellular schematics.
Removed some unneeded components from the BOM.
Added a 3.8V boost converter to the BOM to power the modem.
Changed the modem to EG25GGB-256-SGNS as the last one did not support VoLTE.

![](https://fabricate.hackclub-assets.com/6e9a2cc74aa8b74af72b525d518ef99976ee2e03e76529fa748e4728c52d1257/image-png/image.png)
![](https://fabricate.hackclub-assets.com/63121abc353c0d2231db5bae06e2b5ae7af802722a4b5d3c49e246c6fcd926d6/image-png/image.png)
![](https://fabricate.hackclub-assets.com/8048527a728375b15acf7600419ac22443b8797d7a9871c4a1b13d4cfce512d3/image-png/image.png)
![](https://fabricate.hackclub-assets.com/622b771167afdefa9b77fd244f1bc67da984267441de2694e42a3646491bb1f6/image-png/image.png)

**Total time spent: 12h**

# December 23, 2026: Finishing the cellular schematic
<!-- fabricate:entry 7526 -->

Connected the modem STATUS pin via a level shifter to allow the ATtiny to check the status.
Connected a transistor to the WAKEUP_IN pin on the modem to allow the ATtiny to put the modem into or out of sleep mode, and connected another transistor to the AP_READY to allow the ATtiny to tell the modem that the CM5 is entering sleep mode.

![](https://fabricate.hackclub-assets.com/13db4478a500f38ce71b87b325a7ce0e3508f1080b0e328c0389d7216b610c91/image-png/image.png)

**Total time spent: 2h**

# December 25, 2026: Finished the cellular and audio schematics
<!-- fabricate:entry 7768 -->

Checked all connections and component values in the cellular schematic.
Finished the audio schematic - wired up the audio codec to the amp, speakers and microphones.

![](https://fabricate.hackclub-assets.com/13777a1d03a22e62dba52d880cbbc358b6a7c419a393c7a0eae8edf294c8c48b/image-png/image.png)

**Total time spent: 5h**

# December 27, 2026: Checked every schematic
<!-- fabricate:entry 8051 -->

Went through every component in each schematic and checked if they connect to the right components, ended up changing many connections including:
 - Added pull-up resistors to SCL/SDA data lines in the power input and regulation schematic
 - Added a MOSFET to PMIC_ENABLE pin on CM5
 - Added pull-up resistors to RESET_N, PWRKEY and STATUS pins on the modem
 - Connected up the audio jack to the codec

![](https://fabricate.hackclub-assets.com/10782a8a40cf96f62547322bb90f0172473fee5c7b93797519bcfbd01d06c8e6/image-png/image.png)
![](https://fabricate.hackclub-assets.com/20e99758fb3afdc6135589114c9931472f56d8dfeaf99854f7c58f5b40ba7187/image-png/image.png)
![](https://fabricate.hackclub-assets.com/dd39c298ea755687961e9b9024ccb59f2b7acc393f2048c2b9a9e2b36715c5bc/image-png/image.png)
![](https://fabricate.hackclub-assets.com/b5ddab263744199ea8afa0f28be1519959a1c72b2cb08960009b0e8b5b111369/image-png/image.png)
![](https://fabricate.hackclub-assets.com/22f120935089dc2ec427bfe0576e9646a97262dc0e06e1297aef300cc192f341/image-png/image.png)

**Total time spent: 3h**

# December 30, 2026: Created the ports, sensors, haptic and NFC schematics
<!-- fabricate:entry 8587 -->

- Changed the power input on the USB protection diode in the power input and charging schematic to the 5V net instead of 5V_BOOST, also done the same for the one in the cellular schematic
- Created and finished the ports schematic (includes DSI connectors for camera and display, ESD protected micro HDMI port, and ESD protected micro SD card slot with controller)
- Created and finished the sensors schematic (includes accelerometer and gyroscope IC, magnetic sensor IC, and proximity and ambient light sensor IC)
- Created and finished the haptics and NFC schematic (includes NFC IC, NFC coil, NFC crystal, vibration motor driver and vibration motor)

![](https://fabricate.hackclub-assets.com/a6e91725429cc8d735595904a80f50a4635f0c1c354be57c550ed6aefbc186e2/image-png/image.png)
![](https://fabricate.hackclub-assets.com/a1eda765a84ed4d7d6da088c05d41c906cf425676585bf2134a789b14cdeb375/image-png/image.png)
![](https://fabricate.hackclub-assets.com/6f0e24cced8989589757c094cf4b9316b0a0d3336036069a22320999e313199f/image-png/image.png)

**Total time spent: 6h**

# December 31, 2026: Finishing the schematics
<!-- fabricate:entry 8676 -->

Added the microcontrollers schematic (added the ATtiny, ESP32, GPIO expander, and 40-pin header).
Added the torch driver and LED to the torch and sensors schematic.
Added power, volume and action buttons to the ports and buttons schematic.
Removed the 1.8V supply as it was not needed.
Tidied up all schematics - added boxes and labels around components to make it easier to read.
Changed the magnetic sensor to a more up-to-date one as the previous one was obsolete.
Removed the STATUS connection on the modem as there was not enough pins on the ATtiny.
Added CM5 I2C devices to one bus to save on pins.

![](https://fabricate.hackclub-assets.com/6a5ad0f689b2f7e7e54e98a4a6c1a772ec9da4c9e553a2d7530c2dc0cfbf56cc/image-png/image.png)
![](https://fabricate.hackclub-assets.com/dabfe7e2dcfef1bf50562ff5246b9d746d7593129a2eeeb5f127ab58869b6f9e/image-png/image.png)
![](https://fabricate.hackclub-assets.com/47fc95b0e15499ae9952c885af5a62bc13fe010ed4eea7d5067eff64ba5a0e05/image-png/image.png)
![](https://fabricate.hackclub-assets.com/360f4a6b19e1eb6380c93cd2147c5c1b33c406834db6807c7ec36dccc5f16739/image-png/image.png)
![](https://fabricate.hackclub-assets.com/4786b379142aeb3d8bd74bfcd2cc816ff8c8386d4edbc07c8f1a688ac96c0a1a/image-png/image.png)
![](https://fabricate.hackclub-assets.com/ae9275edfccf1d4e264c82db9d630249f91a106a0c39960a9118f81bc01281c6/image-png/image.png)
![](https://fabricate.hackclub-assets.com/a1841cac9f23bc5b88c8ee5391421b8403fdb6b89542bc295d33edb298e6246e/image-png/image.png)
![](https://fabricate.hackclub-assets.com/be2d76ab72f9e27ce285665616d7bef7bf90c9fde4834cf07f9b463330298b58/image-png/image.png)
![](https://fabricate.hackclub-assets.com/6f4c537f009962418a8eafe6df77381a301247de5f538ab54acb1a8316afb3bb/image-png/image.png)

**Total time spent: 6h**

# January 1, 2027: Checked the microcontroller schematic and added test points
<!-- fabricate:entry 8728 -->

Check every connection on the ATtiny, ESP32, GPIO expander and the 40-pin header.
Added test points to the 5V load switch EN pin and to the 5V regulator EN pin so the CM5 can be powered while flashing the ATtiny (power management microcontroller).

![](https://fabricate.hackclub-assets.com/5a08a31ffb9c973dc0f289caf191e7fad2df495968761987012bbcdadaa11c0e/image-png/image.png)

**Total time spent: 1h**

# January 1, 2027 (entry 2): Assigned all footprints and made some changes
<!-- fabricate:entry 8801 -->

Checked all of the wiring in each schematic.
Changed the VBUS MOSFET to a more suitable one that should not overheat.
Added a test point from 3.3V to the FLASH_MODE net label so the CM5 can be flashed while the ATtiny does not have any firmware.
Added mounting holes to the compute module schematic so the heatsink can be mounted, also added mounting holes to the ports and buttons schematic so the board can be mounted to the housing.
Added a connector to power the display.
Assigned all footprints to every component.

Added the following components to the BOM:
 - Battery JST connector
 - 3.3V regulator inductor
 - Battery management, 5v regulator and torch driver inductor
 - Torch driver inductor
 - NFC controller inductor (120nH, 150nH and 180nH)
 - Modem transistors

![](https://fabricate.hackclub-assets.com/28d82e82531180268eab46b23ee7d7e50719eeb2f0bc6a70dba0b042ef33a616/image-png/image.png)
![](https://fabricate.hackclub-assets.com/b8dc0b8fc713614ffc6ed03aa09be7f4135e5015708be2fee528760b844af9fd/image-png/image.png)
![](https://fabricate.hackclub-assets.com/6dadce4ea4dff8a45d01f9f17abaae06ab3c981c4b51db9e541f3489783d6216/image-png/image.png)

**Total time spent: 5h**
