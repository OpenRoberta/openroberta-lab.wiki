## The problem: 

In a nutshell: `blockly` needs **python2.7**.  

Since an installation of python3+ is necessary for the lab and cross compilers, it can't be used **directly** with blockly.

## The solution: 

### Setting up virtualenv

The easiest way is to install a **virtualenv**. Open the `blockly` project and follow these steps:

* Install the python plugin für IntelliJ in **File -> Settings -> Plugins**:
  * Shortcut: **Ctrl + Alt + S**

![Installing python plugin](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/0fa4dfda-07ed-474c-b556-0dd4430d124a)

* Setup the project structure in **File -> Project Structure -> Project Settings -> Project**:
  * Shortcut: **Ctrl + Alt + Shift + S** 

![Setting up project structure](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/957221fe-4d6f-4fde-95b7-f3ffdc252961)

* Add a new **SDK**, in case one is not available:

![Adding SDK](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/6f068099-aaa9-449c-b473-d9a0a56c2e82)

* In **Add Python Interpreter** window, select the following options: 
  * **Virtualenv Environment**
  * **Base interpreter: /usr/bin/python2.7** 
    * Simply copy the above mentioned location and paste it into **Base interpreter**, instead of searching for it!
  
![Adding python interpreter](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/53d95918-dbbf-45dc-bf24-4c6dd9a5d4dd)

* And that's it! IntelliJ will download virtualenv in the background. To test the installation, open a **Terminal** window:
  * Shortcut: Alt + F12
  
  ![Opening Terminal](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/bec07bea-5e04-4dd2-81e1-b165a93be183)

  * In an open Terminal window, click on **+**
  
  ![Opening Terminal window](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/e283cda8-a69e-4b25-b5b2-f3a295ec17bc)

* When everything was setup correctly, **(venv)** will show up at the start of the command:
  * With `python --version` the version of python being used can be checked
  * With `which python` the source of python can be verified 

  ![Checking python version](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/6a2401d0-cd1b-4ada-8926-3b8e5de91696)

  * With `deactivate` the virtualenv can be deactivated

  ![Deactivating virtualenv](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/f04b3e24-1f53-42e4-8e61-23a0626a6a24)

  * And by opening a new Terminal window the virtualenv is activated again
  
  ![Opening a new Terminal window](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/813afa5d-becd-4b3c-a7df-b66e5478d557)
  ![Activating virtualenv](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/97538c85-55fa-4550-9fb2-949193575c30)

### Adding run configuration

Now a run configuration can be added to further ease **build**ing blockly. Following are the steps for the same:

* Click on **Run -> Edit configurations** or as follows:

![Editing configurations](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/c5762dd8-2371-4b83-b969-0cb593ed2d22)

* Add a new run configuration by clicking on **Add new run configuration**:

![Adding new configuration](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/f84501eb-afce-45d2-a9f7-5500d7d07b12)

* Select **Python** from the dropdown:

![Selecting python](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/42881e5a-c372-49af-8107-97f4cf1f99e3)

* Enter the following particulars in the next window:
  * **Name: Build**
  * **script**: **build.py**
  
![Setting up configuration](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/900a19f8-cafe-46de-8d2c-a12a2844695d)

* Click on **Apply** and **OK** and that's it! Now the created run configuration will show up as follows:

![Created run configuration](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/54539b7d-65b4-4cd3-9b47-f1052c407889)

By clicking on ![GetImage (4)](https://github.com/OpenRoberta/openroberta-lab/assets/43172112/75c34699-447b-49c0-8122-f8bcfd92e290) the configuration will be run, which in turn generates the blockly resources (compressed and messages).