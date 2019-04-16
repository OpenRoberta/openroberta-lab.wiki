In order to add blockly blocks to OpenRoberta the first thing you need is to clone `https://github.com/OpenRoberta/blockly.git`.
Inside this repository there is a folder blocks that contains all javascript files containing blocks that will get merged together on build stage. Go inside the 'blocks' folder and choose an appropriate file (currently files are named after robots or grouped by some logic). If you feel that your blocks fall into some specific group that is not present, just create a new file. Typically files are named <robot>Actions.js <robot>Sensors.js and so on.

simSensors.js can serve as an example:

[SimSensors](https://github.com/OpenRoberta/blockly/blob/master/blocks/simSensors.js)

`Blockly.Blocks['sim_touch_isPressed']` this starts a block definition, sim_touch_isPressed is the blockly block name as it appears client side. One must provide init function in order for the block to be constructed. There is a number of predefined elements that could be used, like FieldDropdown or checkboxes. 

Play around with this simple block to see how it changes. You can observe the changes to the block by opening playgorund.html from 'tests' folder. If you have added a new javascript file, do not forget to modify the html page, so it would include your new script:

`<script src="../blocks/simSensors.js"></script>`

Another important thing in the playground is that blocks are grouped in toolboxes, so in order to actually be able to use the block it must be put in the appropriate toolbox:

```xml
<category name="TOOLBOX_SENSOR" svg="true">
<block type="sim_touch_isPressed"></block>
...
```

The above example adds blocks of given types (see blockly block name above) to `TOOLBOX_SENSOR` toolbox.

**making blocks change their port dynamically according to the changed port in configuration block**

- when writing an action block (robActions.js) in order to make it change the port dynamically add the following lines to the init function of the block:

```
var ports = getConfigPorts('conf_block_title_in_lower_case');
        this.dependConfig = {
            'type' : 'conf_block_title_in_lower_case',
            'dropDown' : ports
        };
```
conf_block_title_in_lower_case can be found in the configuration block definition (robConfigDefinitions.js) as property 'title', just put it in lower case.

For example:

```
confBlocks.plotting = {}
confBlocks.plotting.sensebox = {
    title : 'PLOTTING',
```
here title is PLOTTING, so to make the plot_point block dynamically update the port the following is needed:

```
Blockly.Blocks['robActions_plot_point'] = {
    init : function() {
        this.setColour(Blockly.CAT_ACTION_RGB);
        var dropDownPorts = getConfigPorts('plotting');
        this.dependConfig = {
            'type' : 'plotting',
            'dropDown' : dropDownPorts
        };
```