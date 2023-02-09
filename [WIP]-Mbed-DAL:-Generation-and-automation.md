This text describes the process of generating DAL for micro:bit and Calliope Mini boards for the Open Roberta Lab.

# Workflow
For future upstream integrations, here is the complete workflow to be followed:
> Currently, our GitHub Action to automate release is found in branch `feature/mbed-dal-automation` on `ora-cc-rsc`.

There are two repositories, [OpenRoberta/microbit-dal](https://github.com/OpenRoberta/microbit-dal) and [OpenRoberta/microbit](https://github.com/OpenRoberta/microbit), that are forked and used to track upstream changes from the [calliope-mini project](https://github.com/calliope-mini).

- Look for a new tag that we want to integrate into our repositories. Carry out the following steps for repository `microbit-dal`:
  - Fetch from upstream to your local workspace.
  - Checkout branch `bluetooth-enabled` from the identified tag from upstream.
  ```bash
     git fetch
     git checkout <tag-name>
     git checkout -b bluetooth-enabled
     <cherry-pick all of our commits from cherry-pick-branch>
     <cherry-pick the topmost commit from cherry-pick-bluetooth-enabled branch>
  ```
  > Note the marker in the commit history for `cherry-pick-branch` that indicates the commits to be cherry picked.
  - Carry out the above for `bluetooth-disabled`, using the `cherry-pick-bluetooth-disabled` branch for the last step.
- Create and push two new tags to `microbit-dal`, using appropriate X, Y and Z values:
  - on the bluetooth-enabled branch vX.Y.Z-bluetooth-enabled.
  - on the bluetooth-disabled branch vX.Y.Z-bluetooth-disabled.
- Carry out the following steps for `microbit` repository:
  - Fetch from upstream to your local workspace.
  - Checkout branch `develop` from the identified tag from upstream.
  ```bash
     git fetch
     git checkout <tag-name>
     git checkout -b develop
     <cherry-pick all of our commits from cherry-pick-branch>
  ```
  > Note the marker in the commit history for `cherry-pick-branch` that indicates the commits to be cherry picked.
- Now go to GitHub and execute GitHub action `release.yml` on `microbit` repository to generate the release.
  - Release name should typically contain the same version numbering as `microbit-dal` repository to maintain uniformity between the two repositories.
- Next, [update pom.xml in `ora-cc-rsc`](https://github.com/OpenRoberta/ora-cc-rsc/blob/8d932d616548712a9bb38cb10beb014fd444ee17/pom.xml#L32) to reflect the correct release name in `microbit` repository.
- Finally, run `mvn clean install` in `ora-cc-rsc` to fetch and generate libs2017 for RobotMbed. This fetches the release from `microbit` repository.

# Explanation of release creation and generation 
There are two repositories, [OpenRoberta/microbit-dal](https://github.com/OpenRoberta/microbit-dal) and [OpenRoberta/microbit](https://github.com/OpenRoberta/microbit), that are forked and used to track upstream changes from the [calliope-mini project](https://github.com/calliope-mini).

To create and use the DALs (device abstraction layer) for micro:bit and Calliope Mini boards, the following steps are necessary (note, that these actions are now processed by a GitHub Action):
- Update these forks to upstream's latest release and accommodate any changes made by us, as outlined below.
- Build and create a release from the updated forks, as outlined below.
- Copy the resources to `ora-cc-rsc` repository's RobotMbed\libs2017 folder.
> There are two folders in RobotMbed, libs2016 and libs2017. libs2016 is for compatibility with older devices, whereas libs2017 is for newer devices. We focus our attention to the newer devices, thus libs2017.
- Create the lib files (.a) for all libraries in RobotMbed\libs2017 folder using script `compileLibrary.sh` from `ora-cc-rsc`. Currently, we're using the following additional libraries: `FourDigitDisplay`, `Grove_LED_BAR` and `Sht31`. The script is to be run as follows:
```bash
./compileLibrary.sh <compiler> <library_name> <library_location> <compiler_resources>
```
## Updating the repositories
_The following text describes the procedure to update the two repositories as of Febraury, 2023._

> For Bluetooth enabled devices, checkout branch bluetooth-enabled from microbit-dal before updating.

> For Bluetooth disabled devices, checkout branch bluetooth-disabled from microbit-dal before updating.

The upstream repositories for `microbit` and `microbit-dal` have had new releases since our repositories were last updated. 

We use releases [v2.2.0-rc6-calliope.rc3](https://github.com/calliope-mini/microbit-dal/releases/tag/v2.2.0-rc6-calliope.rc3) for `microbit-dal` and [v2.2.0-rc6-calliope.rc3](https://github.com/calliope-mini/microbit/releases/tag/v2.2.0-rc6-calliope.rc3) for `microbit`.
Pull these tags to your local repositories, then commit our changes from our `master` branch on top of it, as outlined below. 

> Changes made by us are primarily in the following files:
> - MicroBitCompat.h and MicroBitCompat.cpp
> - CalliopeRGB.h and CalliopeRGB.cpp
> - MicroBitAccelerometer.h and MicroBitAccelerometer.cpp
> - MicroBitCompass.h and MicroBitCompass.cpp
> - MicroBitDisplay.h and MicroBitDisplay.cpp
> - ManagedString.h and ManagedString.cpp
> - MicroBitImage.h and MicroBitImage.cpp

After successfully updating the `microbit-dal` repository, create two new tags, one each for bluetooth enabled and bluetooth disabled branches, following the nomenclature vX.Y.Z-bluetooth-enabled.

> In `microbit` repository, there is a dependency on `microbit-dal` that needs to be updated in `module.json`. After updating the `microbit-dal` repository with the our commits, two new tags have to be created and pushed to GitHub, for bluetooth enabled and bluetooth disabled. The new tags are to be repository for bluetooth enabled and bluetooth disabled devices, respectively.

## Cherry picking
In order to have a better overview of the changes made from upstream and a _cleaner commit history_, it was decided to start afresh with the latest suitable release from upstream and cherry pick our commits from `master` branches. This holds true for both `microbit` and `microbit-dal`. Following are the steps involved:
- Start off with a new `--orphan` branch without any commits.
- Checkout the relevant release from upstream.
- Cherry pick commits from our `master` branch.

### Cherry picked commits
Not all commits from us need to be cherry picked, since some simply update the version numbers in `module.json`. These commits can be safely avoided. Here is an overview of all commits, along with reasoning as to why they were/were not cherry picked:
- microbit-dal
  | Commit hash | Commit description | Cherry picked (Y/N) | Files updated | Remarks |
  | ----------- | ------------------ | ------------------- | ------------- | ------- |
  | cdbbbddb | OpenRoberta/robertalab#335 added animate images function to the dal | Y | MicroBitDisplay (.h and .cpp) | - |
  | 241a87f9 | create ManagedString from decimal number | Y | MicroBitCompat (.h and .cpp), ManagedString (.h and .cpp) | - |
  | 0900013f | display decimal only when have number larger then 0 after decimal point | Y | MicroBitCompat.cpp, ManagedString.cpp | - |
  | 74b7ae58 | OpenRoberta/robertalab#375 bug fix for animateImages | Y | MicroBitDisplay (.h and .cpp) | - |
  | 87845cea | Merge remote-tracking branch 'upstream/master' | N | - | Merge commit; we already have the upstream commits |
  | 9041448e | Merge remote-tracking branch 'upstream/master' | N | - | Merge commit; we already have the upstream commits |
  | 7d7977a3 | create managed string from unsigned long | Y | MicroBitCompat (.h and .cpp), ManagedString (.h and .cpp) | - |
  | 6f1202d5 | bump version | N | - | Version update to module.json |
  | 615d46c1 | Merge remote-tracking branch 'upstream/master' | N | - | Merge commit; we already have the upstream commits |
  | 13b63732 | add function for finding element occurrence in array | Y | MicroBitCompat (.h and .cpp), MicroBitDisplay (.h and .cpp) | - |
  | 8a64765c | #433 bump version for adding find element in array | N | - | Version update to module.json |
  | fb5e9dc9 | OpenRoberta/robertalab#410 add support for strength of acceleration | Y | MicroBitAccelerometer (.h and .cpp) | Removed MicroBitAccelerometer-bmx (.h and .cpp) from commit, since it is not used anymore |
  | 94c792c2 | OpenRoberta/#410 add shifting image functionality | Y | MicroBitImage (.h and .cpp) | - |
  | 450eaaa5 | OpenRoberta/#410 add invert operation on image | Y | MicroBitImage (.h and .cpp) | - |
  | 4f3645d7 | bump version for supporting shift and invert of a function | N | - | Version update to module.json |
  | 36d57eaa | OpenRoberta/robertalab#462 add color type to microbit-dal | Y | CalliopeRGB (.h and .cpp), MicroBitColor (.h and .cpp) | - |
  | 0c88f7e6 | bump version for added MicroBitColor type | N | - | Version update to module.json |
  | 908a7c18 | Merge remote-tracking branch 'upstream/master' | N | - | Merge commit; we already have the upstream commits |
  | fb977862 | bump version for fixing compass | N | - | Version update to module.json |
  | 48c40e6b | OpenRoberta/robertalab#510 implement != operator for ManagedStrings | Y | ManagedString (.h and .cpp) | - |
  | 85484d64 | bump version for supporting Managed String comparation | N | - | Version update to module.json |
  | 8e0946f1 | switched starting polarity of pulses for motor, so different values could be used for duty percentage | Y | CalliopeSoundMotor.cpp | - |
  | 378b591c | overriding slow speeds to kill the going to 100 on other motor bug | Y | CalliopeSoundMotor.cpp | - |
  | 4f77e2be | #542 bump version of micrbit-dal | N | - | Version update to module.json |
  | 6313b616 | #542 forgot semicolon | Y | CalliopeSoundMotor.cpp | - |
  | 3a4ed829 | #536 #535 normalised microphone values 0-100 and added read pulse | Y | MicroBitPin (.h and .cpp) | - |
  | 70f6e092 | #536 535 bump microbit version (or6) | N | - | Version update to module.json |
  | 320219ae | fixed timepulse OpenRoberta/robertalab#536 runtime->pulsetime | Y | MicroBitPin.cpp | - |
  | 9ff266bd | bump microbit-dal version | N | - | Version update to module.json |
  | 40b08c65 | OpenRoberta/robertalab#571 math on list implementation | Y | MicroBitCompat.h | Exclude module.json from the commit |
  | 803bce63 | OpenRoberta/roberatlab#803 add isPrime and isWhole functions | Y | MicroBitCompat (.h and .cpp) | Exclude module.json from the commit |
  | 2d2b4dd1 | OpenRoberta/robertalab#335 added animate images function to the dal | N | - | Same as commit cdbbbddb |
  | a9fba22f | create ManagedString from decimal number | N | - | Same as commit 241a87f9 |
  | 8ec94169 | display decimal only when have number larger then 0 after decimal point | N | - | Same as commit 0900013f |
  | 0a3215d4 | OpenRoberta/robertalab#375 bug fix for animateImages | N | - | Same as commit 74b7ae58 |
  | 2cb019e4 | create managed string from unsigned long | N | - | Same as commit 7d7977a3 |
  | b1868cd0 | bump version | N | - | Same as commit 6f1202d5 |
  | 7f747e0e | add function for finding element occurrence in array | N | - | Same as commit 13b63732 |
  | 9703dc3f | #433 bump version for adding find element in array | N | - | Same as commit 8a64765c |
  | 3cbe2fce | OpenRoberta/robertalab#410 add support for strength of acceleration | N | - | Same as commit fb5e9dc9 |
  | 8b8ff8f3 | OpenRoberta/#410 add shifting image functionality | N | - | Same as commit 94c792c2 |
  | 00488be2 | OpenRoberta/#410 add invert operation on image | N | - | Same as commit 450eaaa5 |
  | dda6e254 | bump version for supporting shift and invert of a function | N | - | Same as commit 4f3645d7 |
  | e3858315 | OpenRoberta/robertalab#462 add color type to microbit-dal  | N | - | Same as commit 36d57eaa |
  | bc2d46de | bump version for added MicroBitColor type | N | - | Same as commit 0c88f7e6 |
  | ae77a277 | bump version for fixing compass | N | - | Same as commit fb977862 |
  | a5a913a6 | OpenRoberta/robertalab#510 implement != operator for ManagedStrings | N | - | Same as commit 48c40e6b |
  | e9d250ce | bump version for supporting Managed String comparation | N | - | Same as commit 85484d64 |
  | e0b0a0d6 | switched starting polarity of pulses for motor, so different values could be used for duty percentage | N | - | Same as commit 8e0946f1 |
  | 9f25ad5f | overriding slow speeds to kill the going to 100 on other motor bug | N | - | Same as commit 378b591c |
  | d6bf00a1 | #542 bump version of micrbit-dal | N | - | Same as commit 4f77e2be |
  | eb68f81d | #542 forgot semicolon | N | - | Same as commit 6313b616 |
  | 48628b9d | #536 #535 normalised microphone values 0-100 and added read pulse | N | - | Same as commit 3a4ed829 |
  | 3557e0ba | #536 535 bump microbit version (or6) | N | - | Same as commit 70f6e092 |
  | dd7359c3 | fixed timepulse OpenRoberta/robertalab#536 runtime->pulsetime | N | - | Same as commit 320219ae |
  | e74789a5 | bump microbit-dal version | N | - | Same as commit 9ff266bd |
  | c76c895a | OpenRoberta/robertalab#571 math on list implementation | N | - | Same as commit 40b08c65 |
  | e2dd07b5 | OpenRoberta/roberatlab#803 add isPrime and isWhole functions | N | - | Same as commit 803bce63 |
  | 9395adc7 | rebasing with fork | N | - | Merge commit; we already have the upstream commits |
  | e561adc1 | bump version | N | - | Version update to module.json |
  | 5c977506 | update to v2.1.1 | N | - | Merge commit; we already have the upstream commits |
  | 34dadb22 | fix bugs from merging with upstream | N | - | Did not merge manually, so no bug to fix |
  | 786f2444 | add missing setColour function implementation | Y | CalliopeRGB.cpp | - |
  | e986dbca | bump the version to 2.1.2 | N | - | Version update to module.json |

- microbit
  | Commit hash | Commit description | Cherry picked (Y/N) | Files updated | Remarks |
  | ----------- | ------------------ | ------------------- | ------------- | ------- |
  | 2457e287 | bump to latest 2017 version | N | - | Version update to module.json |
  | c7b5ddfd | bump version | N | - | Version update to module.json |
  | e5470fd3 | Merge remote-tracking branch 'upstream/master' | N | - | Merge commit; we already have the upstream commits |
  | 4cfc182b | #433 bump version for adding find element in array | N | - | Version update to module.json |
  | 09bf0ebe | bump version for supporting shift and invert of a function | N | - | Version update to module.json |
  | 17d73ca3 | OpenRoberta/robertalab#462 add color type to microbit-dal | Y | MicroBit.h | - |
  | f40b5657 | bump version for added MicroBitColor type | N | - | Version update to module.json |
  | 7f23702d | sync fork | N | - | Merge commit; we already have the upstream commits |
  | c72e4239 | bump version for fixed compass sensor | N | - | Version update to module.json |
  | 857bcdb4 | bump version for supporting Managed String comparation | N | - | Version update to module.json |
  | e7ae444e | #542 bump version of micrbit-dal | N | - | Version update to module.json |
  | f23c3b75 | #536 535 bump microbit version | N | - | Version update to module.json |
  | a58e8979 | bump microbit version | N | - | Version update to module.json |
  | bc4a31d9 | bump version | N | - | Version update to module.json |
  | 88f9f2a5 | bump version | N | - | Version update to module.json |
  | 7dd5f3a1 | OpenRoberta/roberatlab#803 add isPrime and isWhole functions | N | - | Version update to module.json |
  | f9a60f55 | bump to latest 2017 version | N | - | Same as commit 2457e287 |
  | aa51278f | bump version | N | - | Same as commit c7b5ddfd |
  | 512db4bc | #433 bump version for adding find element in array | N | - | Same as commit 4cfc182b |
  | e87d734e | bump version for supporting shift and invert of a function | N | - | Same as commit 09bf0ebe |
  | 0f028f3c | OpenRoberta/robertalab#462 add color type to microbit-dal | N | - | Same as commit 17d73ca3 |
  | 45076518 | bump version for added MicroBitColor type | N | - | Same as commit f40b5657 |
  | b5aaa8bf | bump version for fixed compass sensor | N | - | Same as commit c72e4239 |
  | 82085757 | bump version for supporting Managed String comparation | N | - | Same as commit 857bcdb4 |
  | b7a04c7e | #542 bump version of micrbit-dal | N | - | Same as commit e7ae444e |
  | b1743c4c | #536 535 bump microbit version | N | - | Same as commit f23c3b75 |
  | d6b88b7f | bump microbit version | N | - | Same as commit a58e8979 |
  | 0accddb9 | bump version | N | - | Same as commit bc4a31d9 |
  | dc0500dd | bump version | N | - | Same as commit 88f9f2a5 |
  | eb18c2a0 | OpenRoberta/roberatlab#803 add isPrime and isWhole functions | N | - | Same as commit 7dd5f3a1 |
  | f2476ef4 | updated microbit-dal version | N | - | Merge commit; we already have the upstream commits |
  | d3d6432c | update to version 2.1.1 | N | - | Merge commit; we already have the upstream commits |
  | b1868cd0 | bump the version to 2.1.2 | N | - | Version update to module.json |

## Manually building and creating releases from the DALs, **if** GitHub Action is not being used
- yotta is needed to build the source code, as [outlined here](https://lancaster-university.github.io/microbit-docs/offline-toolchains/).
> The target embedded device can be found in yotta registry. For calliope-mini, yotta registry usage is [deprecated](https://support.microbit.org/support/solutions/articles/19000123284-arm-yotta-registry-deprecation). We have to use a new target embedded device, found at `calliope-mini-classic-gcc@https://github.com/calliope-mini/target-calliope-mini-classic-gcc`

> For Bluetooth enabled devices, checkout branch `bluetooth-enabled` before running the following commands.

> For Bluetooth disabled devices, checkout branch `bluetooth-disabled` before running the following commands.

- Clone the two repositories `microbit-dal` and `microbit` to your local workspace.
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
- Now copy directories in `yotta_modules` folder to RobotMbed/libs2017 folder, found in `ora-cc-rsc`.
- The static libraries (.a files in Ubuntu), found in the following directories, need to be copied to RobotMbed/libs2017 folder, found in `ora-cc-rsc`:
  
  ![image](https://user-images.githubusercontent.com/43172112/210037651-6c80b95d-1e8d-46dd-a0e2-f729d94c7bb9.png)
> The generated static libraries for Bluetooth enabled devices need to be renamed as follows:
* microbit-dal.a => microbit-dal-b.a
* mbed-classic.a => mbed-classic-b.a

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