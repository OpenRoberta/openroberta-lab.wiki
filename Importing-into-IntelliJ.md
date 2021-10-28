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

### Start the server ###
* Locate `ServerStarter.java` by pressing `STRG + N` and typing `ServerStarter`
* When class is loaded press `STRG + SHIFT + F10` to run this class
* If your generated sources or your ora-cc-rsc aren't in the default directories:
    * Edit the run configuration of `ServerStarter` (Menu: 'Run / Edit Configurations... ')
        * in `Program Arguments` add: `-d server.staticresources.dir=./OpenRobertaServer/staticResources -d robot.crosscompiler.resourcebase=../ora-cc-rsc`
        * Make sure the `Working directory` is set: `<path to your git repo>` (relative paths also work)

### Run the tests ###

* Use 'Run | Edit Configurations'
* Click 'Add', select 'Maven', call the new entry 'tests'
* Set the working directory to 'OpenRobertaParent' (the git checkout dir)
* Set the command line to 'test'
