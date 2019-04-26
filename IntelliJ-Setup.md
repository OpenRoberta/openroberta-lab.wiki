IntelliJ provides a free IDEA community edition.

### Adding custom code style formatter ###

We have designed our code style formatter for Java and JavaScript code.

* Go to **File->Settings->Editor->Code Style->Java->Cog symbol->Import Scheme->Eclipse XML Profile** and import openRobertaJava formatter from robertalab/Resources/formatter folder
* Do the same for Javascript (in IDEA Ultimate)


### Import the project ###

* Start intellij and use 'File | Open Project (Alt + F + O)'
* Enter the OpenRobertaParent directory and select the pom.xml (the Maven project descriptor file).
* In the coming dialog select 'Open as project'
* In the popup in the button 'Unregistered VCS root detected', click 'Add root'
* Open module settings for OpenRobertaServer
* Add all robot plugin modules as a Compile dependency

### Start the server ###

* Go to OpenRobertaServer module (de.fhg.iais.roberta.main)
    * right click it and select `Open module setting` (F4)
        * select all 'Robot*' module and make sure it says 'Compile' at the right
    * locate and run ServerStarter.java
        * This will immediately start the server, but paths to the compiler are not correct until now
        * Terminate the server with a click on the red square
* Open newly generated Run Configuration
    * in `Program Arguments` add: `-d database.parentdir=<path to git repository>/OpenRobertaServer/ -d server.staticresources.dir=<path to git repository>/OpenRobertaServer/staticResources -d
robot.crosscompiler.resourcebase=<path to the ora-cc-rsc repository>` (relative paths also work)
    * Make sure the `Working directory` is set: `<path to your git repo>/openroberta-lab/` (relative paths also work)

### Run the tests ###

* Use 'Run | Edit Configurations'
* Click 'Add', select 'Maven', call the new entry 'tests'
* Set the working directory to 'OpenRobertaParent'
* Set the command line to 'test'