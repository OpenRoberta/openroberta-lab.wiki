Most of the USBProgram was refactored in [robertalab-usbprogram#1](https://github.com/OpenRoberta/robertalab-usbprogram/issues/1).

Here are some more ideas to improve the connection programs in general:

- Combine all of the connection programs USB, NXT and NAO into one:
  - General user experience is simplified
  - Changes of the UI would be easier and consistent
  - Unified server connection protocol for all robots
  - Only one program has to be supported
- Rework communication protocol between server and client
  - During this the remaining parts of the USBProgram will be refactored
- Taskbar mode
- Improved update process for EV3
  - Server decides files
  - Robot only validates the files, but does not choose them
- Add EV3dev to supported robots
- Calliope Bluetooth flashing
- Create .deb install for Debian based systems
- Automated testing
- Refactor UI

Done:
- Improved deployment
- Auto copying of the token