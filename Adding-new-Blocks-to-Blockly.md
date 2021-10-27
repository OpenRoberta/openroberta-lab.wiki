This page is Work in progress

## Testing
While making your new blocks you should be constantly testing. To do that without changing between repositories constantly you can use a 
"playground".
Most robots already have a working playground in which you can test blocks intended for that specific robot, you can find them in 
`blockly/tests/`.
If you need to test configuration blocks you should use a programConfiguration Playground like `programConfiguration_playground_mbed.html`.

Once you made a block you can add it to your playgrounds html and test it by opening it in a browser of your choice.

You can see the generated Xml in the playground by typing `Blockly.Xml.workspaceToDom(Blockly.getMainWorkspace())` into your browsers console.
### If your blocks are for a new robot/plugin
You should start by making your playground.
* copy an already existing playground that seems most similar to what you are trying to add
* modify it to your needs
  * look for `setDevice` and replace the robot name and group with yours
  * remove blocks from the categories `TOOLBOX_SENSOR` , `TOOLBOX_ACTION` in  `<toolbox_set id="toolbox-Program"...` and `<toolbox_set id="toolbox-Configuration"...`


***




## Adding Sensor Blocks
### Configuration
If you want to add a simple sensor to your configuration go to `blockly/blocks/robConfigDefinitions.js`

First check if that sensor already exists for a different robot
* if not you can add it by adding:
   *  `confBlocks.yoursensorname = {};`
   *  `confBlocks.yoursensor.yourRobot = {
    title: 'YOURSENSOR',
};`
      * yoursensorname should not have uppercase letters
  * a new message with the name of your robot titled: `Blockly.Msg.SENSOR_YOURSENSOR`
  * a message for the tool tip of your sensor titled: `Blockly.Msg.YOURSENSOR_TOOLTIP`


### Program

## Adding Action Blocks e.g. motors
### Configuration
### Program

## Blockly Messages