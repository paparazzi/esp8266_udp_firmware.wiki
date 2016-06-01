__Work in progress...__

# pico-esp

The pico-esp is an esp8266 based WiFi module developed at the MAVLab TUDelft. 

<img src="https://github.com/paparazzi/esp8266_udp_firmware/blob/master/pictures/pico-esp.jpg" alt="pico_esp" width="500"/>

## Updating firmware Over-The-Air
todo

## Flashing the firmware UART

The very first time, or if things are screwed up, the firmware needs to be flashed to the pico-esp using UART. Use a **3.3V** USB-to-Serial cable and connect Tx->Rx, Rx->Tx, Gnd->Gnd. It is usually better to use an external power source for the 3.3V. The 3.3V USB-to-Serial cables have only 3.3V on Rx and Tx, the VCC is still 5V from USB which will fry your ESP.

To get the pico-esp in boot-mode, you have to connect GND with GPIO0 _while_ applying power. GPIO0 has no pin on the pico-esp, but just a very small patch at one corner.

<img src="https://github.com/paparazzi/esp8266_udp_firmware/blob/master/pictures/pico-esp-pins.jpg" alt="arduino_esp_configuration" width="500"/>

When the pico-esp is in boot mode, the firmware can be flashed from the Arduino-IDE. See [README.md](https://github.com/paparazzi/esp8266_udp_firmware/blob/master/README.md) for instructions on getting the IDE. Use the following configuration for flashing.

<img src="https://github.com/paparazzi/esp8266_udp_firmware/blob/master/pictures/arduino_esp_configuration.png" alt="arduino_esp_configuration" width="500"/>