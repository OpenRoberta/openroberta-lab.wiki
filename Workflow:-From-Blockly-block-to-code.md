We start with a blockly code snippet, that adds `1` and `2` and stores the result in `x`. This is the result of the user's work with the browser-based front-end. Blockly handles all user actions.

[[images/x-1-add-2.png]]

Now the user clicks the `show code` button. Blockly generates a XML representation of the graphical program. Our code snipped is represented as:

    <block type="variables_set" id="b|fRG]X]?T;L=467q;dp" intask="true">
        <mutation datatype="Number"/>
        <field name="VAR">x</field>
        <value name="VALUE">
            <block type="math_arithmetic" id="3SQf4D5*xXxH%iAR:@;3" intask="true">
                <field name="OP">ADD</field>
                <value name="A">
                    <block type="math_number" id="kp`TFdz?,*z}t!dd_4!J" intask="true">
                        <field name="NUM">1</field>
                    </block>
                </value>
                <value name="B">
                    <block type="math_number" id="nL4n}Uj(OK%d14@UB:2V" intask="true">
                        <field name="NUM">2</field>
                    </block>
                </value>
            </block>
        </value>
    </block>

The XML is stored in a JSON object and send from the browser (till here everything is Javascript) to a REST-endpoint of the server. From here everything is implemented in Java.

XML is not nice to process and should be validated w.r.t. a schema. The XML, which Blockly generates, matches a schema defined in `blockly.xsd`. It is common to use the JAXB framework to process XML input:

* from the xsd a JAXB tool generates beans for the XML elements and so on. You'll 