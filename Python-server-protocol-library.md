**prerequisites**: python; pip; raspberry pi

**context**: The [robertalab-ev3dev](https://github.com/OpenRoberta/robertalab-ev3dev/tree/develop/roberta) module contains python code to communicate with an Open Roberta® Lab server.

**problem**: We'd like to expand of platform offering with eg supporting the raspberry pi. For this platform we would need similar code.

**idea**: Extract the code that handles the communication ([lab.py](https://github.com/OpenRoberta/robertalab-ev3dev/blob/develop/roberta/lab.py)) with the server into a separate library, together with unit tests and documentation and publish it on pypy + readthedocs. This new library would need to provide some hooks for device specific implementations for eg aborting programs, showing error messages, etc. The name for the library should be "openroberta". Documentation can be based on this [article from the wiki](https://github.com/OpenRoberta/robertalab/wiki/Robot-Server-Protocol).

Next step would be to refactor robertalab-ev3dev to use the new library and start a robertalab-raspberrypi that uses the library. A starting point for the HAL would be to support a basic set of actions (play beeps, speak via espeak and blink led on gpio).

**references**:
* [robertalab-ev3dev issues 68](https://github.com/OpenRoberta/robertalab-ev3dev/issues/68)

**contact**: Stefan (ensonic)