## We STRONGLY recommend to run a local lab in a docker container.

See: [run with docker ](https://github.com/OpenRoberta/openroberta-lab/wiki/Instructions-to-run-a-openroberta-lab-server-using-DOCKER)

### Why
Many people, teachers and students, around the world have no good internet connection or other good reasons not to use our online server at https://lab.open-roberta.org. This tutorial explains how to setup the server in a lokal system, either as standalone version (not recommended), or as a local network installation, e.g. in classrooms or maybe in a school or intranet network (sorry, no real experience in this).

You can install the Open Roberta Lab on several different systems. We recommend to install it on a linux system like Ubuntu, which is easy, but depending on what you want to use, Windows can be an alternative. An installation on a Mac Os X is possible, but not part of this tutorial. 

### 1. Get the Open Roberta Lab Server Binaries
* Download the binaries from the latest release [here](https://github.com/OpenRoberta/openroberta-lab/releases). Please choose the latest version `openrobertalab_binaries.zip`
* Extract the zip file and copy the content of the the openrobertalab_binaries folder to your desired location, e.g. into a new folder "OpenRobertaLab".

***
License information is available [here](https://github.com/OpenRoberta/openroberta-lab). Please read the file [LICENCE](https://github.com/OpenRoberta/openroberta-lab/blob/master/LICENSE) and [NOTICE](https://github.com/OpenRoberta/openroberta-lab/blob/master/NOTICE) carefully. If you have questions please contact us.
***

### 2. Get Java for your System
* Make sure that Java Runtime Environment (JRE) is available. Open a command prompt and type `java -version`, if it is already available then the output is something with `java version "1.8.a_b"` or a higher version number.
* If you do not have the JRE already installed, please search in the internet for it and install it. Make sure that the above point is met.

### Start the Open Roberta Lab server
#### For a unix like system
* start a terminal
* navigate to the folder where you have extracted the binaries in step 1
* type  `./admin.sh start-embedded-server`, you should see the output of the starting process in the terminal.
* check now if the server is available in the browser: type `localhost:1999` in the adress field and the Open Roberta Lab site will appear

With the admin.sh script you can configure the start of the server with a couple of parameters Here is an overview what is possible and the default values:
* determine the port: `-d server.port=1999`
* determine the available robot systems and their order in the menu: 
  `-d robot.whitelist=sim,ev3lejos,ev3dev,calliope2017,calliope2016,nxt,microbit,ardu,nao`
* determine the directory server internal temporary files: `-d plugin.tempdir=/tmp/`
* determine the location of the admin folder: `-d server.admin.dir=./admin`

If you want to run the server in the background: wrap the start command with `nohup` and `&`.
Example server start: `nohup ./admin.sh start-embedded-server -d robot.whitelist=sim,ev3lejos,ev3dev -d server.port=1234 &`

#### For Windows 10
The `admin.sh` script cannot be used on a Windows system. There are two workarounds available:
* Download and install [Git](https://git-scm.com/) or another method to run shell scripts on Windows. During the Git installation make sure to keep the option `run .sh files with git bash` ticked. Once you have installed it, open the program "Git Bash" and follow the instructions "For a unix like system"
* Use the `adminWindows.bat` script. This script does not offer any configurations so far, but when you run it, the server will start with the default parameters.

---
With this tutorial you can check if the server will start correctly. You can't yet compile any code for the robots/systems, but here is a list, what you can already do with the server and maybe this is already sufficient for you:
* run all simulations from the robots/systems in the whitelist if there is a simulation available
* run and test tutorials: put your tutorial JSON file into the admin/tutorial folder
* use all functionalities around the database, e.g. create user accounts, edit and store programs, configurations ... 
---

**If you try to use any functionality around cross compilations the server will probably react with a "Server Error". This might be confusing for other users, so it is highly recommended to follow the instructions "how to set up the cross compiler and their resources" to have a fully working system.**
