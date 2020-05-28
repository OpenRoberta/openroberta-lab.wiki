*This page is under construction.*

The first decision to make is whether the new plugin is standalone or can be categorized under a similar plugin as a sub plugin (e.g. `mbot` under `RobotArdu`).

The following two sections show a general overview of tasks for each of these cases. Details are either covered in their own wiki pages or in following sections below.

## Standalone plugin tasks:
  - *Under construction.*

## Sub plugin tasks:
- Basic plugin setup (based on [this commit](https://github.com/OpenRoberta/openroberta-lab/commit/d5d9177f6a8a1d41292b355053d4914042df814f#diff-5e6a54a0ee6f57428ce011298ea6113f))
  - create <robotname>.properties file in the parent plugin (orient on other plugins) see [Properties](#Properties)
  - add toolboxes and default configuration
  - add workers and associated visitors
    - codegeneration worker always needed
    - probably compiler worker
  - add a hardware visitor interface which defines capabilites of the robot
  - add tests for robot specific functionalities
  - add to robot.whitelist in openroberta.properties
  - add icon to typicons
  - add case <robotname> to `RobotDownloadProgram` in the server module (should be removed)
- Add necessary cross compiler resources
  - if arduino based -> [arduino-resources](https://github.com/OpenRoberta/arduino-resources)
    - add or reuse a packing.ino
    - add build_project if necessary
    - add compile_resources if necessary
    - add to compile_all script
    - add new external libraries to Dockerfile and packing.ino if necessary
    - add new custom libraries to RobotArdu/libraries
    - create a new release
    - update linked release version in ora-cc-rsc
  - else add resources directly to suitable folder in ora-cc-rsc
- Add blocks in blockly (will change soon) (based on [this commit](https://github.com/OpenRoberta/blockly/commit/b2d46fb8ea9b8f28b4ad394971348cb7c71302eb))
  - add case <robotname> to core/constants.js
  - reusing implementation of existing aciton blocks -> sometimes "if this.workspace.devices == '<robotname>' required in robActions
  - adding a new action block -> link to other documentation?
  - reusing a sensor block -> robSensorDefinitions, dont forget "sensorsAll" in the bottom
  - adding a new sensor block -> robSensorDefinitions, details in other documentation site?
  - adding a new configuration block -> robConfigDefinitions
    - add pins
  - build and copy over to openroberta-lab
- Connection type:
  - Flashable via drag and drop -> nothing should be needed (not sure)
  - Flashable via special program -> Connector (based on [this commit](https://github.com/OpenRoberta/openroberta-connector/commit/88f92ea4980621a9bacaf9312c99ab7bda2fb233))
    - add robot to specific *RobotType
    - add to specific *Detector
    - add to communicator
    - or if nothing exisiting fits, create everything from base
    - if wired add to wired-robot-ids.txt
  - Bluetooth/Smartphone -> android app

## Explanations

### Properties
The `<robotname>.properties` file is the entrypoint to your plugin. Here, almost everything related to your robot is specified or linked.
Let's take the [properties file of `unowifirev2`](https://github.com/OpenRoberta/openroberta-lab/blob/master/RobotArdu/src/main/resources/unowifirev2.properties) as an example.
First, the robots parent group (optional) is specified, together with the factory, which should almost always be `RobotFactory`, and the directory for cross compiler resources in the [ora-cc-rsc repo](https://github.com/OpenRoberta/ora-cc-rsc).
```
robot.plugin.group = arduino
robot.plugin.factory = de.fhg.iais.roberta.factory.RobotFactory
robot.plugin.compiler.resources.dir = RobotArdu/
```
The next entries are pretty obvious, which file extension the source and binary files of your robot have. `binary` is not limited to binary blobs and may also be `zip` as used for the `festobionics` robot.
```
robot.plugin.fileExtension.source = cpp
robot.plugin.fileExtension.binary = hex
```
The toolboxes and default program/configuration decide what the user has available in the frontend. These consist of blockly XMLs and should also be saved the java `resources`. As you can see `unowifirev2` uses everything from the generic `arduino` subdirectory because it shares its available blocks with similar Arduino based robots.
```
robot.program.toolbox.beginner = /arduino/program.toolbox.beginner.xml
robot.program.toolbox.expert = /arduino/program.toolbox.expert.xml
robot.program.default = /arduino/program.default.xml
robot.configuration.toolbox = /arduino/configuration.toolbox.xml
robot.configuration.default = /arduino/configuration.default.xml
```
This is just some general information, the pretty display name for the frontend and a help page which is linked through the *i* on the start popup. By using `en` and `de` different info pages for these two languages may be used.
```
robot.real.name = Nepo4Arduino Uno Wifi Rev2
robot.info.en = https://www.arduino.cc/
```
`robot.configuration` decides whether the robot has a visible configuration which can be changed by the user or a placeholder image with some generic information. This is useful for very simple robots without any additional ports.
The type is limited to `new` or `old-<sensorprefix>`. The name should make clear that `new` should be used.
```
robot.configuration = true
robot.configuration.type = new
```
The connection specifies how the robot will recieve the program. Available options are `token`, `autoConnection`, `webView`, `jsPlay` and `arduinoAgentOrToken`.
`token` needs an intermediate program that generates a token like our [EV3leJOS firmware](https://github.com/OpenRoberta/robertalab-ev3lejos-v1) or the [Connector](https://github.com/OpenRoberta/openroberta-connector).
`autoConnection` does not need an active connection and provides a downloadable binary file through the browser, which can be transferred to a robot simulating an USB drive. `webView` uses the [Android app](https://github.com/OpenRoberta/app-android) to interpret our intermediate simulation code and transfer it to the robot on a command by command basis. `jsPlay` is a specific method for the `edison` robot, which recieves its program through audio. `arduinoAgentOrToken` is deprecated and should not be used for new robots.
```
robot.connection = token
```
This specifies whether the robot has an attached simulation. This has some additional requirements and is explained here TODO.
```
robot.sim = false
```
These two YAML files provide some additional information 
```
robot.descriptor = classpath:/arduino.yml
```
robot.helperMethods = classpath:/common.methods.yml
```
The workers necessary for this plugin. As can be seen the `unowifirev2` robot uses a specific worker for validation but can reuse some generic implementations for the others.
For more information on workers check this TODO.
```
robot.plugin.worker.validate = de.fhg.iais.roberta.worker.validate.UnoConfigurationValidatorWorker
robot.plugin.worker.collect.hardware = de.fhg.iais.roberta.worker.collect.ArduinoUsedHardwareCollectorWorker
robot.plugin.worker.collect.method = de.fhg.iais.roberta.worker.collect.ArduinoUsedMethodCollectorWorker
robot.plugin.worker.generate = de.fhg.iais.roberta.worker.codegen.ArduinoCxxGeneratorWorker
robot.plugin.worker.setup = de.fhg.iais.roberta.worker.compile.ArduinoCompilerSetupWorker
robot.plugin.worker.compile = de.fhg.iais.roberta.worker.compile.ArduinoCompilerWorker
robot.plugin.worker.transfer = de.fhg.iais.roberta.worker.TransferWorker
```

```
robot.plugin.workflow.showsource = validate,collect.hardware,collect.method,generate
robot.plugin.workflow.compile = validate,collect.hardware,collect.method,generate,setup,compile
robot.plugin.workflow.run = validate,collect.hardware,collect.method,generate,setup,compile,transfer
robot.plugin.workflow.runnative = setup,compile,transfer
robot.plugin.workflow.compilenative = setup,compile
```

- what factory to use
- compiler directories
- fileextensions
- program and configuration toolboxes
- robot name/info/state
- what type of configuration
- connection type
- simulation yes no?
- yml descriptor file
- workers
- workflows
