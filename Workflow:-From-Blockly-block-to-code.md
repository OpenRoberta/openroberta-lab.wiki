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

The XML is stored into a JSON object and send from the browser (up to this ponit everything is Javascript) to a REST-endpoint of the server. From here everything is implemented in Java.

XML is not nice to process and furthermore XML should be validated w.r.t. a schema. The XML, which Blockly generates, matches the schema defined in `OpenRobertaRobot/src/main/resources/blockly.xsd`. It is common to use the JAXB framework to process XML input and to use a JAXB tool to generate beans for the XML elements. This is done with maven at compile time. You'll find the generated classes in `OpenRobertaRobot/target/generated-sources/jaxb/blockly/de/fhg/iais/roberta/blockly/generated`.

For unit test there exist a lot of helper classes (whose names follow the pattern `*Helper*ForXmlTest`), which show, how the transformation with these generated classes is done programmatically. The basis of the transformation is class `JaxbHelper`:

* it takes the `blockly.xsd` to generate two static objects: the schema object `blockSetSchema` and the jaxb context object `jaxbContext`. Note, that objects of class `BlockSet` are the root of transformed XML.
* method `BlockSet xml2BlockSet(String blocklyXml)` of class `JaxbHelper` creates an unmarshaller (i.e. an transformer from XML to bean), sets the schema, starts the transformation and returns the `BlockSet` object representing the transformed XML.

Our code snippet is transformed to the Java object tree:

 

    



