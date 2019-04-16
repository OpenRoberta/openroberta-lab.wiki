A configuration is created by an user using blockly. Blockly generates XML from the blocks. This XML is stored in the database. For code generation the XML is translated with JAXB generated functionality to a Configuration bean and this bean is used later.

The XML configuration is both low-level and verbose. As we feel the necessity to have more graphical (~blockly) representations of the configuration, especially to support the configuration flexibility of arduinos, we want to use a more abstract and dense configuration definition. The following two examples show, what we consider:

Example of ev3 configuration written as JSON instead of XML:

```javascript
{ "meta": "configuration",
  "version": "2.0",
  "robot": "ev3",
  "variant": "v0",
  "properties": {
    "wheel diameter": 5.6,
	"track width": 18
  },
  "devices": [
    { "name": "usFront",
	  "type": "ultrasonic",
	  "properties": {
	    "regulation": true,
		"direction of rotation": "forward",
		"side": "right",
		"port": "A"
	  }
	},
	{ "name": "touchFront",
	  "type": "touch sensor",
	  "properties": {
		"port": "1"
	  }
	},
	{ "name": "touchRear",
	  "type": "touch sensor",
	  "properties": {
		"port": "2"
	  }
	}
  ]
}
```

Example of arduino configuration written as JSON instead of XML:

```javascript
{ "meta": "configuration",
  "version": "2.0",
  "robot": "arduino",
  "variant": "uno",
  "devices": [
    { "name": "lcd0",
	  "type": "lcd",
	  "properties": {
	    "RS": 12,
	    "E": 11,
	    "D4": 5,
	    "D5": 4,
	    "D6": 3,
	    "D7": 2
	  }
	},
    { "name": "rgb0",
	  "type": "RGB LED",
	  "properties": {
	    "red": 6,
	    "green": 7,
	    "blue": 8
	  }
	},
	{ "name": "us0",
	  "type": "ultrasonic",
	  "properties": {
	    "trig": 9,
	    "echo": 10
	  }
	}
  ]
}
```

Notes:
* "variant":
  * ev3 has "v0", "v1", "py" (ev3dev)
  * ardu has "uno", "mega", ...
* configuration level property has required properties for 2-wheel-2-motor-robots "wheel diameter" and "track width"
* device level property for ev3 has required property "port"

An "own" language/syntay is more compact, but needs more effort to be implemented. E.g.:

  `ultrasonic us0 with trig 9, echo 10`
  
We have:
* jaxb-generated functionality to create a Configuration bean from XML (for ev3, ..., but not for the "new" XML as used for arduino)

We need:
* jaxb-generated functionality to create a Configuration bean from the "new" XML
* a "generateJson()" method to generate JSON from a configuration object
* a class "JsonConfig2XML" with 2 methods to generate old and new XML from a JSON configuration object

If we have this well-tested, it is easy to migrate the server:
* configurations are stored as JSON in the db
* exporting programs will export JSON for the configuration
* importing programs will accept both JSON and (old) XML to achieve compatibility

These changes are **required** if we want to support arduinos. Further we should change the blockly view of configurations to the new ("arduino-like") view. This change will be **compatible** with stored and exported programs. Note: if a program with "old" configuration style is imported and the configuration is shown, the "new" configuration will be used without any information loss.