# Introduction
It is common to 'brick' the nRF52840 dongle and requires to re-flash the whole chipset. Due to the customised softdevice being developed at different times, we tends to flash older version of softdevice rather than updating to latter version of softdevice using nRF Connect tool. This page logs the step-by-step guide on how to flash the nRF52840 which is compatible with different version of softdevice and custom firmware.

# 1. Prepare J-Link debugger
First thing to do is to connect the J-Link to the nRF52840 dongle. And flash it with default bootloader and mbr.
The download can be found from here: [pca10059_bootloader](https://github.com/Beta-10/wiki_Reflashing_nrf52840_dongle/blob/main/7853.pca10059_bootloader_mbr_v1.0.1.hex)

# 2. Enter the bootloader and flash the desired softdevice
Then, invoke the bootloader using nRF Programmer, and loads the desired softdevice. In my case, I am using softdevice s140 7.0.1 for my development environment.
![Step 2](https://github.com/Beta-10/wiki_Reflashing_nrf52840_dongle/blob/main/001.png)

# 3. Flash the default BLE firmware
Once the softdevice is loaded, open the nRF Connect BLE tool, and select the dongle in bootloader mode. A window should pop out to ask to program the device before use. Click yes to let the BLE tool to flash the right default firmware matching the flashed softdevice.
![Step 3-1](https://github.com/Beta-10/wiki_Reflashing_nrf52840_dongle/blob/main/002.png)

![Step 3-2](https://github.com/Beta-10/wiki_Reflashing_nrf52840_dongle/blob/main/003.png)
Click yes to continue

# 4. Complete
Now the dongle is flashed with correct default booloader with desired softdevice. I am sure there are alternative ways to do it with nrf command line tool. But this is the way when we want an graphical and autonomous workaround.
![Step 3-3](https://github.com/Beta-10/wiki_Reflashing_nrf52840_dongle/blob/main/004.png) 