IntelliJ IDEA Community Edition can be downloaded for free from [here](https://www.jetbrains.com/idea/download/).

### Adding the custom code style formatter ###

We have designed our code style formatter for Java (Javascript and Typescript only works in the IntelliJ Ultimate edition and not in the IntelliJ Community edition, we are using VS code instead)

* Go to **File | Settings | Editor | Code Style** click on the gear icon, select **Import Scheme | IntelliJ IDEA code style XML**, navigate to `openroberta-lab/Resources/formatter/openRobertaIdea.xml` and click **ok**.
* The Scheme `openRoberta` should now be selected

### Import the project in IntelliJ ###
This assumes that you have read and followed the 'Prerequisites' page in our wiki with the same paths.
* Start IntelliJ and use 'File | Open Project (Alt + F + O)'
* Navigate to the '*openroberta-lab*' directory that was cloned with git and double-click it
* (In the upcoming dialog select 'Open as project')
* If 'Unregistered VCS root detected' pops up, click 'Add root'
* Right click OpenRobertaServer and choose 'Open Module Settings (F4)'
* Add all robot plugin modules as a Compile dependency (Not WedoInterpreter)
  * select all 'Robot*' module and make sure it says 'Compile' at the right

### Start the server ###

* Go to OpenRobertaServer module (*de.fhg.iais.roberta.main*)
    * locate 'ServerStarter.java' *(src/main/java/de/fhg/iais/roberta/main/ServerStarter.java)* and run it (Ctrl + Shift + F10)
        * This will immediately start the server, but paths to the compiler are not correct until now
        * Terminate the server with a click on the red square
* Open newly generated Run Configuration (Menu: 'Run / Edit Configurations... ')
    * in `Program Arguments` add: `-d server.staticresources.dir=./OpenRobertaServer/staticResources -d robot.crosscompiler.resourcebase=../ora-cc-rsc`
    * Make sure the `Working directory` is set: `<path to your git repo>` (relative paths also work)

### Run the tests ###

* Use 'Run | Edit Configurations'
* Click 'Add', select 'Maven', call the new entry 'tests'
* Set the working directory to 'OpenRobertaParent' (the git checkout dir)
* Set the command line to 'test'
