**preconditions:** C/C++ or Python for MCU side and Java/JS for the server/frontend side

**context:** ESP8266 is a controller featuring the extensa lx106 CPU with WiFi connectivity in-built. Boards based on this controller, for example NodeMCU, wemos d1 and many others are widely used in the IoT community and are well-known. 

**problem:** currently OpenRoberta supports only Arduino as a DIY kit and learning platform, other robots are not well suited for using multiple different peripheral devices and Arduino does not integrate wireless connectivity, which limits users in ways of outputting data from their device.

**idea:** usage of a controller like ESP8266 would allow the usage of the multitude of the peripherals, sensors and actors, as well as wireless connectivity due to the in-built wifi. It is a more powerful controller in general, which means that more complicated programs can be written. Support for Python means that the entry level for understanding programs is lower, than for example for Arduino.

These controllers have 4 possibilities to be programmed:
- using NONOS_SDK for bare metal
- using RTOS_SDK for real-time OS
- using Micropython
- using Lua

When provided with a correct bootloader or when using python it is possible to do OTA updates of the firmware, effectively bringing the possibility to update user programs without the need to connect the board to a PC.

From the OpenRoberta point of view such devices are similar to Arduino and SenseBox, so the implementation itself should not be complicated. What could be a nice project is to write an OpenRoberta client for such a device, so it could output the token on a screen attached and then directly connect to lab.open-roberta.org. For such functionality custom firmware is required.

**task:**
- implement an additional plugin for OpenRoberta that could either create binaries (see possibilities to program) or generate Python programs for usage with micropython.
- extend the usbprogram to either transfer python files to the MCU or to flash the binaries with esptool
- research into the possibilities to connect the ESP directly to OpenRoberta, so it would act like a client, outputting the token to a screen, for example.

**note:** this can be embedded programming intense. This project requires the understanding of all parts of OpenRoberta project, as well as the robot-server communication protocol.

**contact:** artem.vinokurov AT iais.fraunhofer.de