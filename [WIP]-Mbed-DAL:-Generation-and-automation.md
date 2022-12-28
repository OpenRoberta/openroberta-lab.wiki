This text describes the process of generating DAL for micro:bit and Calliope Mini boards for the Open Roberta Lab.

## Current setup
There are two repositories, [OpenRoberta/microbit-dal](https://github.com/OpenRoberta/microbit-dal) and [OpenRoberta/microbit](https://github.com/OpenRoberta/microbit), that are used to track upstream changes from the vendor.

To create and use the DALs for micro:bit and Calliope Mini boards, the following steps are taken:
- update these forks to upstream's current master.
- create a release from the updated forks.
- copy the sources to `ora-cc-rsc` repository's RobotMbed\libs201* folder.
> There are two folders in RobotMbed, libs2016 and libs2017. libs2016 is for compatibility with older devices, whereas libs2017 is for newer devices.
- create the lib files (.a) for all libraries in the folder.

## Automation ideas
Following is an idea to automate the process for DAL generation:
- fetch the current (stable) release for the two upstream repositories.
- copy the sources to `ora-cc-rsc` repository's RobotMbed\libs201* folder.
- create the lib files (.a) for all libraries in the folder.

## PartialFlashingService
- More information [here](https://lancaster-university.github.io/microbit-docs/ble/partial-flashing-service/)

## Open questions
- A distinct repository for RobotMbed, like `arduino-resources`?
- Set up everything in Docker?