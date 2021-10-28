This page is Work in progress

## Testing
While making your new blocks you should be constantly testing. To do that without constantly switching between repositories you can use a 
"playground".
Most robots already have a working playground in which you can test blocks intended for that specific robot, you can find them in 
`blockly/tests/`.
If you need to test configuration blocks you should use a programConfiguration Playground like `programConfiguration_playground_mbed.html`.

Once you made a block you can add it to your playgrounds html and test it by opening it in a browser of your choice.

You can see the generated Xml in the playground by typing `Blockly.Xml.workspaceToDom(Blockly.getMainWorkspace())` into your browsers console.
### If Your Blocks Are For a New Robot/Plugin
You should start by making your playground.
* copy an already existing playground that seems most similar to what you are trying to add
* modify it to your needs
  * look for `setDevice` and replace the robot name and group with yours
  * remove blocks from the categories `TOOLBOX_SENSOR` , `TOOLBOX_ACTION` in  `<toolbox_set id="toolbox-Program"...` and `<toolbox_set id="toolbox-Configuration"...`


***

## Adding Configuration Blocks
If you want to add a simple sensor/actor to your configuration go to `blockly/blocks/robConfigDefinitions.js`

First check if that sensor already exists for a different robot
* if not you can add it by adding:
   *  `confBlocks.yourblock = {};`
   *  `confBlocks.yourblock.yourRobot = {
    title: 'YOURBLOCK',
};`
      * "yourblock" should not have uppercase letters
  * a new message with the name of your robot titled: `Blockly.Msg.SENSOR_YOURSENSOR` or `Blockly.Msg.ACTION_YOURACTOR`
  * a message for the tooltip of your sensor titled: `Blockly.Msg.YOURBLOCK_TOOLTIP`

If that sensor already exists but you want to change the name or tooltip of it you can do that by adding a new message titled:
`Blockly.Msg.SENSOR_YOURBLOCK_YOURROBOT` or `Blockly.Msg.YOURBLOCK_TOOLTIP_YOURROBOT`

when adding a new configuration block through the generator you have the following options:
* `title:` name of your sensor when other want to reference it
* `sensor:` true or false, depending on whether or not your block is a sensor
* `inbuilt:` this boolean decides if your block should have a visible name that can be changed or not
* `ports:` the ports of your block
* `pins:` dropdown menu of pins your ports can connect to
* `inputs:` additional input fields the user can type in
* `fixedPorts:` ports that cant be changed by the user
* `brick:` adds a field connected to blocks with the `getVarDecl` function

If the block you are trying to add is more complex than possible with these variables you can make a fully custom block in `robBrick.js`.
Be aware though that the name of your block actually matters on how it is displayed.
For example all generated configuration blocks start with `robConf_` so if your block is supposed to behave similar, it should also start with `robConf_`.

When writing a custom block you can look at other already implemented blocks or the [Blockly guide](https://developers.google.com/blockly/guides/overview)

## Adding Program Blocks

### Adding Sensor Blocks
If you have a simple sensor block with an output you can use its generator by adding it to the class `robSensorDefinitions.js`
This is very similar to adding configuration blocks but with a few different options.
* `title:` name of program block
* `ports:` sensors the user can choose from, or `'CONFIGURATION'` if its supposed to be synced with config blocks that have the same title
* `slots:` adds a drop-down menu used if a sensor has multiple options for the same type of output e.g sides
  * you can also make slots that depend on the port chosen you can use `sensors.touch.nao` as a reference
* `modes:` modes of your sensor corresponding to its output

Every block created using the generator also need these messages added:
* `Blockly.Msg.SENSOR_YOURBLOCK`
* `YOURSENSOR_GETSAMPLE_TOOLTIP`
  * if you want a message specific to your robot add _YOURROBOT

when adding Sensors to a robots toolbox through this method you should also add it to var `sensorsAll` in `robSensorsDefiniton.js` 
### Adding Action Blocks e.g. motors


## How to Add Blockly Messages