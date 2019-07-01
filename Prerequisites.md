### Setting up the project on Ubuntu 18.04 LTS ###
All of the steps are done in the Terminal:

* Create a new folder with `mkdir ~/OpenRoberta`
* `git clone` both the '*openroberta-lab*' and '*ora-cc-rsc*' repository into the '*OpenRoberta*' directory
* Download the [GNU Toolchain for ARM](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads) and extract it into the '*OpenRoberta*' directory
* Add the absolute path to the '*gcc-arm-none-eabi-8-2018-q4-major/bin*' folder to your \$PATH with `echo export PATH="$PATH:/home/$USER/OpenRoberta/gcc-arm-none-eabi-8-2018-q4-major/bin" >> ~/.profile`
* Log out and log back in (or reboot)
* Navigate to the '*openroberta-lab*' directory
* Run `mvn clean install` and `./ora.sh create-empty-db`