This text describes the process of generating DAL for micro:bit and Calliope Mini boards for the Open Roberta Lab.

# Current setup
There are two repositories, [OpenRoberta/microbit-dal](https://github.com/OpenRoberta/microbit-dal) and [OpenRoberta/microbit](https://github.com/OpenRoberta/microbit), that are used to track upstream changes from the vendor.

To create and use the DALs for micro:bit and Calliope Mini boards, the following steps are taken:
- Update these forks to upstream's latest release.
- Accommodate any changes made by us.
- Build and create a release from the updated forks, as outlined below.
- Copy the sources to `ora-cc-rsc` repository's RobotMbed\libs2017 folder.
> There are two folders in RobotMbed, libs2016 and libs2017. libs2016 is for compatibility with older devices, whereas libs2017 is for newer devices. We focus our attention to the newer devices, thus libs2017.
- Create the lib files (.a) for all libraries in the folder using script `compileLibrary.sh`. Currently, we're using the following additional libraries: `FourDigitDisplay`, `Grove_LED_BAR` and `Sht31`. The script is to be run as follows:
```bash
./compileLibrary.sh <compiler> <library_name> <library_location> <compiler_resources>
```

## Building and creating releases from the DALs
- yotta is needed to build the source code, as [outlined here](https://lancaster-university.github.io/microbit-docs/offline-toolchains/).
> yotta registry usage is [deprecated](https://support.microbit.org/support/solutions/articles/19000123284-arm-yotta-registry-deprecation), target for our usage is `calliope-mini-classic-gcc@https://github.com/calliope-mini/target-calliope-mini-classic-gcc`

> For Bluetooth compatible devices, checkout branch `bluetooth-enabled` before running the following commands.

> For Bluetooth incompatible devices, checkout branch `bluetooth-disabled` before running the following commands.

- Execute the following commands from cloned `microbit-dal` directory:
```bash
yotta target calliope-mini-classic-gcc@https://github.com/calliope-mini/target-calliope-mini-classic-gcc
yotta --config=./config.json build
```
- Execute the following commands from cloned `microbit` directory:
```bash
yotta target calliope-mini-classic-gcc@https://github.com/calliope-mini/target-calliope-mini-classic-gcc
yotta build
```

- Following is the directory structure after successful running of the two commands:

  ![image](https://user-images.githubusercontent.com/43172112/210037075-d0a2ff99-2c6f-4470-9a77-1b1fd66c3f4e.png)
- Now copy directories in `yotta_modules` folder to RobotMbed/libs2017 folders.
- Static libraries (.a files in Ubuntu) can be found in the following directories:
  
  ![image](https://user-images.githubusercontent.com/43172112/210037651-6c80b95d-1e8d-46dd-a0e2-f729d94c7bb9.png)
> The generated static libraries for Bluetooth compatible devices need to be renamed as follows:
* microbit-dal.a => microbit-dal-b.a
* mbed-classic.a => mbed-classic-b.a

# Updating the repositories
The upstream repositories for `microbit` and `microbit-dal` have had new releases since our repositories were last updated. 

We use releases [v2.2.0-rc6-calliope.rc3](https://github.com/calliope-mini/microbit-dal/releases/tag/v2.2.0-rc6-calliope.rc3) for `microbit-dal` and [v2.2.0-rc6-calliope.rc3](https://github.com/calliope-mini/microbit/releases/tag/v2.2.0-rc6-calliope.rc3) for `microbit`.
Pull these tags to your local repositories, then rebase our `master` branch on it.

> It is imperative that changes made by us are added to the updated repositories as well, hence `git rebase` carefully!
> 
> Changes made by us are primarily in the following files:
> - MicroBitCompat.h and MicroBitCompat.cpp
> - CalliopeRGB.h and CalliopeRGB.cpp
> - MicroBitAccelerometer.h and MicroBitAccelerometer.cpp
> - MicroBitCompass.h and MicroBitCompass.cpp
> - MicroBitDisplay.h and MicroBitDisplay.cpp
> - ManagedString.h and ManagedString.cpp
> - MicroBitImage.h and MicroBitImage.cpp

For reference, [these are the changes](https://github.com/OpenRoberta/microbit-dal/compare/master...calliope-mini:microbit-dal:v2.2.0-rc6-calliope.rc3) from `calliope-mini/microbit-dal#v2.2.0.rc6-calliope.rc3` compared to `OpenRoberta/microbit-dal#v2.1.2`

> For `microbit`, the dependency on `microbit-dal` needs to be updated in `module.json`, so as to obtain the changes in updated `microbit-dal`. This has been updated to `RaghuvirShirodkar/microbit-dal#<release-version-for-devices>` for now, and will have to be updated after creating releases in `OpenRoberta/microbit-dal`.

# Testing
Now that the upstream repositories' changes have been included in our forks, we need to check whether device specific functions still work!
Following tests have been performed successfully:
- Radio transmission [found here](https://github.com/OpenRoberta/openroberta-lab/blob/feature/calliope-rx-tx-tests/OpenRobertaServer/src/test/resources/crossCompilerTests/robotSpecific/calliope/radio_tx.xml).
- Radio reception [found here](https://github.com/OpenRoberta/openroberta-lab/blob/feature/calliope-rx-tx-tests/OpenRobertaServer/src/test/resources/crossCompilerTests/robotSpecific/calliope/radio_tx.xml).

> To test the two radio programs, upload the programs to two Calliope Minis, one for transmission and one for reception. The program is as follows:
> - Both programs start with showing string "Hallo!".
> - Next, the display shows a _beating heart_, wherein images of a heart are shown. This is repeated 3 times to simulate a heartbeat.
> - After clearing the display, the LED shows red, orange, yellow, green and blue with an interval of 500 ms. These colours are defined in a variable called colours.
> - Next, the LED is switched off.
> - The display now shows a music symbol (beam note), and three notes (c', g and b') are played. The first two are quarter notes, and the last one is a half note.
> - The display is again cleared. 
> - Next, the displays show an arrow, indicating the user needs to press a button. The program waits until this button has been pressed.
>  - For `radio_tx`, this arrow points to the left, meaning button A needs to be pressed to continue. Upon pressing, a message "Hallo Roberta!" is transmitted.
>  - For `radio_rx`, this arrow points to the right, meaning button B needs to be pressed to continue. Upon pressing, a string message should be received.
> - After transmitting and receiving, the display shows a check mark. This indicates the programs are over.
>
> The programs run successfully, when the receiving Calliope Mini receives the string "Hallo Roberta!", thereby indicating that both transmission and reception work.

- Program transfer via Calliope Mini App (Bluetooth connectivity).
> To test program transfer, run a local instance of the server, then update Open Roberta Lab's default webpage (lab.open-roberta.org) address in your iOS device's settings to that of the local server's IP.
>  - On iOS devices, the following settings need to be updated:
>
>    ![image](https://user-images.githubusercontent.com/43172112/212259121-367a1338-3f26-4e33-921a-df4d2f0bb928.png)
>    - Under section `OPEN ROBERTA LAB`, replace the url as follows:
>      https://lab.open-roberta.org#loadSystem&&calliope2017 => http://<IP-address-of-local-server>:<port|default-1999>#loadSystem&&calliope2017
>
>  - On Android devices, the following settings need to be updated:
>
>    <img src="https://user-images.githubusercontent.com/43172112/212263377-90be9cd5-6a73-4d34-bac5-434517377250.jpg" width="480" height="640">
>
>    - Click on the custom link icon (top right, wrench icon), replace the url with the following:
>      http://<IP-address-of-local-server>:<port|default-1999>#loadSystem&&calliope2017
>
>    Calliope Mini Android app does not seem to allow IP addresses as urls in custom links:
>
>    <img src="https://user-images.githubusercontent.com/43172112/212263884-a11a6452-9848-4c88-930f-5e86acfd8bf0.jpg" width="480" height="640">

- Display, lights and sound blocks in the lab.
- Cross compiler tests [found here](https://github.com/OpenRoberta/openroberta-lab/tree/feature/calliope-rx-tx-tests/OpenRobertaServer/src/test/resources/crossCompilerTests/robotSpecific/calliope).

The generated .hex files are smaller in size compared to the ones generated with the old static libraries for all except `math_lists` cross compiler test:
| Filename      | File size (with old static libs, in kB) | File size (with new static libs, in kB) |
| ----------- | ----------- | ----------- |
| action_sound      | 395       | 393 |
| actor_dualmotor_without_pin      | 401       | 398 |
| actor_fourdigitdisplay_without_pin      | 419       | 417 |
| actor_ledbar_without_pin      | 395       | 392 |
| actors_pins      | 398       | 396 |
| actors_singlemotor_and_motionkit_without_pins      | 400       | 398 |
| callibot      | 401       | 399 |
| control_logic      | 398       | 396 |
| **math_lists**      | **472**       | **477** |
| messages      | 402       | 399 |
| motors      | 401       | 398 |
| radio_rx      | 409       | 406 |
| radio_tx      | 409       | 406 |
| sensor_pins      | 403       | 400 |
| sensors_all_without_pins_and_callibot_and_ultrasonic      | 443       | 441 |
| sensors_config_pin_pull      | 394       | 392 |
| sensor_ultrasonic_and_colourtcs3472      | 409       | 407 |
| text_colour_images_functions      | 413       | 411 |

# Automation ideas
Following is an idea to automate the process for DAL generation:
- Fetch the current (stable) release for the two upstream repositories.
- Build and create the static libraries from the DALs.
- Copy the sources to `ora-cc-rsc` repository's RobotMbed\libs201* folder.
- Create the lib files (.a) for all libraries in the folder.

This is the workflow created so far:
- `microbit-dal` needs two tags to be released for non-Bluetooth and Bluetooth devices respectively.
> Currently, the two releases are [v2.2.1.2-bluetooth-enabled](https://github.com/RaghuvirShirodkar/microbit-dal/releases/tag/v2.2.1.2-bluetooth-enabled) and [v2.2.1.2-bluetooth-disabled](https://github.com/RaghuvirShirodkar/microbit-dal/releases/tag/v2.2.1.2-bluetooth-disabled)
- Next, an action is triggered on `microbit` that creates a release after pushing tag with the form v*.
> Currently, `workflow_dispatch` has been selected for manually testing the workflow.
- This completes the process for the two repositories. A `mvn clean install` on `ora-cc-rsc` repository fetches the release from `microbit` and generates static libraries for external libraries. 

# Complete workflow
For future upstream integrations, here is the complete workflow to be followed:
> Currently, the changes are not yet merged into the main branches for the repositories used. Here is an overview of the current branches being used:
> - `microbit` and `microbit-dal` => `bluetooth-enabled` and `bluetooth-disabled`
> - `ora-cc-rsc` => `feature/mbed-dal-automation`
>
> Be sure to pull/update these branches to test them out!

- Update (rebase) the two repositories `microbit-dal` and `microbit` with new releases from `calliope-mini` upstream. Look for new tags/releases that have not been integrated with our repositories yet. Care should be taken during rebasing `microbit-dal`, so as to not lose our changes!
  - Working branches for both repositories are `bluetooth-enabled` and `bluetooth-disabled` for Bluetooth and non-Bluetooth devices respectively.
  - Rebase changes for `microbit-dal` on branches `bluetooth-enabled` and `bluetooth-disabled`.
- Once rebased, push two new tags to `microbit-dal` for non-Bluetooth and Bluetooth devices. Nomeclature to be followed is:
  - vX.Y.Z-bluetooth-enabled
  - vX.Y.Z-bluetooth-disabled

  where X, Y and Z are appropriate version numbers.
- Now push a tag of the form v* to trigger the GitHub action on `microbit`. This action creates a release that will later be used by `ora-cc-rsc`.
  - Tag should typically contain the same version numbering as `microbit-dal` to maintain uniformity between the two repositories.
- Next, [update pom.xml in `ora-cc-rsc`](https://github.com/OpenRoberta/ora-cc-rsc/blob/7a8d7c88d8cb32a3c27f2543069c30694a048827/pom.xml#L32) to reflect the correct release name in `microbit`.
  - This fetches the release from `microbit` and generates static libraries for external libraries as well.
- Finally, run `mvn clean install` in `ora-cc-rsc` to fetch and generate libs2017 for RobotMbed.

# PartialFlashingService
- More information [here](https://lancaster-university.github.io/microbit-docs/ble/partial-flashing-service/)