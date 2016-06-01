__Work in progress...__

# pico-esp

The pico-esp is an esp8266 based WiFi module developed at the MAVLab TUDelft. 

<img src="https://github.com/paparazzi/esp8266_udp_firmware/blob/master/pictures/pico-esp.jpg" alt="pico_esp" width="500"/>

## Flashing the firmware UART

The very first time, or if things are screwed up, the firmware needs to be flashed to the pico-esp using UART. Use a **3.3V** USB-to-Serial cable and connect Tx->Rx, Rx->Tx, Gnd->Gnd. It is usually better to use an external power source for the 3.3V. The 3.3V USB-to-Serial cables have only 3.3V on Rx and Tx, the VCC is still 5V from USB which will fry your ESP.

To get the pico-esp in boot-mode, you have to connect GND with GPIO0 _while_ applying power. GPIO0 has no pin on the pico-esp, but just a very small patch at one corner.

<img src="https://github.com/paparazzi/esp8266_udp_firmware/blob/master/pictures/pico-esp-pins.jpg" alt="arduino_esp_configuration" width="500"/>

When the pico-esp is in boot mode, the firmware can be flashed from the Arduino-IDE. See [README.md](https://github.com/paparazzi/esp8266_udp_firmware/blob/master/README.md) for instructions on getting the IDE. Use the following configuration for flashing.

<img src="https://github.com/paparazzi/esp8266_udp_firmware/blob/master/pictures/arduino_esp_configuration.png" alt="arduino_esp_configuration" width="500"/>

## Updating firmware Over-The-Air

The firmware can be updated over WiFi, but this should be done carefully. It is crucial to configure the WiFi correctly in the new firmware, otherwise you will not be able to establish a connection with the ESP and you will need to reprogram it over UART.

To update over the air, first you need a firmware image. In the Arduino-IDE, this can be generated from the menu Sketch->Export compiled Binary. This generates a binary image in the folder of the sketch.

In _Client_ mode, the pico-esp connects to a router. If your computer is connected to the same network, you can upload the firmware with the following command. This command contains the link to the espota.py tool which is part of the ESP Arduino package. The directory might be different on your system. Also update the path to the binary.

`python ~/.arduino15/packages/esp8266/hardware/esp8266/2.1.0/tools/espota.py -i esp-module.local -r -f ~/git/esp8266_udp_firmware/pprz_udp_link/pprz_udp_link.cpp.generic.bin`

If you have configured the pico-esp in _AccesPoint_ mode, you can connect to the pico-esp with a laptop. The command is slightly different, since it now contains the IP of the module:

`python ~/.arduino15/packages/esp8266/hardware/esp8266/2.1.0/tools/espota.py -i 192.168.4.1 -r -f ~/git/esp8266_udp_firmware/pprz_udp_link/pprz_udp_link.cpp.generic.bin`