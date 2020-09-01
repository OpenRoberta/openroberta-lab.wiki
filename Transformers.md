In the transition from the old configuration to the new configuration for Calliope & micro:bit the concept of transformers was introduced.
These are used for either altering the XML (XSLT transformers) or the AST itself (version transformers), the purposes and functionalities are detailed below.

## XSLT transformers
The main function of these is transforming the incoming, potentially invalid, XML files into data consumable by our JAXB implementation.
Old XMLs files may be invalid due to changes made in Blockly over the years or user manipulation. Usually, these changes are handled in Blockly itself, with various mappings and extensions done throughout. Previously, anything that touches JAXB went through Blockly beforehand, this however changed with the introduction of the Version Transformers. In order to apply transformations to the AST before returning anything to the frontend, the XMLs need to be valid right after the importing or database loading step.

Currently, there are two XSLT transformations which are applied in sequence:
- First, the `mapping.xslt` handles all *simple* renamings from one name to another.
- Second, the `expansion.xslt` expands or modifies elements, e.g. ensuring that all `*_getSample` blocks have a `MODE`, `PORT` and `SLOT` (and ***a lot*** more).

The transformers are loaded once in the singleton class `XsltTransformer` (injected with Guice) and operate on  the XML directly in the `/import` and `/listing` REST calls.

They were validated by cross checking the output with a [headless Blockly version](https://github.com/OpenRoberta/blockly/tree/two2three-transform/headless) from *before* any new configuration changes for Calliope were applied. This should ensure that all old programs a user may have as XML, or saved in the database should work the same as before.

## Version transformers
