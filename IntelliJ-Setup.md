IntelliJ provides a free IDEA community edition.

### Adding custom code style formatter ###

We have designed our code style formatter for Java and JavaScript code.

* Go to **File->Settings->Editor->Code Style->Java->Cog symbol->Import Scheme->Eclipse XML Profile** and import openRobertaJava formatter from robertalab/Resources/formatter folder
* Do the same for Javascript (in IDEA Ultimate)


### Import the project ###

* Start intellij and use 'File | Open Project (Alt + F + O)'
* Enter the openroberta-lab directory that was cloned with git and select the pom.xml (the Maven project descriptor file).
* In the coming dialog select 'Open as project'
* In the popup in the button 'Unregistered VCS root detected', click 'Add root'
* Right click OpenRobertaServer and choose 'Open Module Settings (F4)'
* Add all robot plugin modules as a Compile dependency

### Start the server ###

* Go to OpenRobertaServer module (de.fhg.iais.roberta.main)
    * locate ServerStarter.java (src/main/java/de/fhg/iais/roberta/main/ServerStarter.java) and run it (Ctrl + Shift + F10)
        * This will immediately start the server, but paths to the compiler are not correct until now
        * Terminate the server with a click on the red square
* Open newly generated Run Configuration (Menu: 'Run / Edit Configurations... ')
    * in `Program Arguments` add: `-d database.parentdir=./OpenRobertaServer -d server.staticresources.dir=./OpenRobertaServer/staticResources -d robot.crosscompiler.resourcebase=.`
    * Make sure the `Working directory` is set: `<path to your git repo>` (relative paths also work)

### Run the tests ###

* Use 'Run | Edit Configurations'
* Click 'Add', select 'Maven', call the new entry 'tests'
* Set the working directory to 'OpenRobertaParent' (the git checkout dir)
* Set the command line to 'test'
