This text describes the process of generating DAL for micro:bit and Calliope Mini boards for the Open Roberta Lab.

# Current setup
There are two repositories, [OpenRoberta/microbit-dal](https://github.com/OpenRoberta/microbit-dal) and [OpenRoberta/microbit](https://github.com/OpenRoberta/microbit), that are used to track upstream changes from the vendor.

To create and use the DALs for micro:bit and Calliope Mini boards, the following steps are taken:
- update these forks to upstream's current master.
- build and create a release from the updated forks, as outlined below.
- copy the sources to `ora-cc-rsc` repository's RobotMbed\libs201* folder.
> There are two folders in RobotMbed, libs2016 and libs2017. libs2016 is for compatibility with older devices, whereas libs2017 is for newer devices.
- create the lib files (.a) for all libraries in the folder using script `compileLibrary.sh`. Currently, we're using the following additional libraries: `FourDigitDisplay`, `Grove_LED_BAR` and `Sht31`.
```bash
./compileLibrary.sh <compiler> <library_name> <library_location> <compiler_resources>
```

## Building and creating releases from the DALs
- yotta is needed to build the source code, as [outlined here](https://lancaster-university.github.io/microbit-docs/offline-toolchains/).
> yotta registry usage is [deprecated](https://support.microbit.org/support/solutions/articles/19000123284-arm-yotta-registry-deprecation), target for our usage is `calliope-mini-classic-gcc@https://github.com/calliope-mini/target-calliope-mini-classic-gcc`
- execute the following commands from cloned `microbit` directory:
```bash
yotta target calliope-mini-classic-gcc@https://github.com/calliope-mini/target-calliope-mini-classic-gcc`
yotta build
```
> For generating static libraries for Bluetooth compatible devices, update definition `MICROBIT_BLE_ENABLED` in `MicroBitConfig.h` to 1. The resulting build files (microbit-dal.a, mbed-classic.a) need to be renamed to **microbit-dal-b**.a and **mbed-classic-b**.a respectively.


- following is the directory structure after successful running of the two commands:

  ![image](https://user-images.githubusercontent.com/43172112/210037075-d0a2ff99-2c6f-4470-9a77-1b1fd66c3f4e.png)
- now copy directories in `yotta_modules` folder to RobotMbed/libs201* folders.
- static libraries (.a files in Ubuntu) can be found in the following directories:
  
  ![image](https://user-images.githubusercontent.com/43172112/210037651-6c80b95d-1e8d-46dd-a0e2-f729d94c7bb9.png)
- repeat the steps for cloned `microbit-dal` directory.
> For non Bluetooth devices, use branch `calliope-mini-2016 branch` and repeat the steps mentioned.

# Updating the repositories
The upstream repositories for `microbit` and `microbit-dal` have had new releases since our repositories were last updated.

We use releases [v2.2.0-rc6-calliope.rc3](https://github.com/calliope-mini/microbit-dal/releases/tag/v2.2.0-rc6-calliope.rc3) for `microbit-dal` and [v2.2.0-rc6-calliope.rc3](https://github.com/calliope-mini/microbit/releases/tag/v2.2.0-rc6-calliope.rc3) for `microbit`.

> It is imperative that changes made by us are added to the updated repositories as well, hence `git rebase` carefully!
 
# Automation ideas
Following is an idea to automate the process for DAL generation:
- fetch the current (stable) release for the two upstream repositories.
- build and create the static libraries from the DALs.
- copy the sources to `ora-cc-rsc` repository's RobotMbed\libs201* folder.
- create the lib files (.a) for all libraries in the folder.

# PartialFlashingService
- More information [here](https://lancaster-university.github.io/microbit-docs/ble/partial-flashing-service/)

# Open questions
- A distinct repository for RobotMbed, like `arduino-resources`?
- How are files appended with `-b` (with Bluetooth libs?) created?
- Set up everything in Docker?