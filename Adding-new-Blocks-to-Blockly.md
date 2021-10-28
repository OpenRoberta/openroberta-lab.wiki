This page is Work in progress

## Testing
While making your new blocks you should be constantly testing. To do that without changing between repositories constantly you can use a 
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
  * a new message with the name of your robot titled: `Blockly.Msg.SENSOR_YOURBLOCK`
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
## Program

### Adding Sensor Blocks
### Adding Action Blocks e.g. motors


## Blockly Messages