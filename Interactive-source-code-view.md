preconditions: Javascript/Typescript

**context**: The Open Roberta® Lab using the graphical programming language NEPO provides an easy access in the world of programming robot system without any prior programming experience. In parallel to the program created with the NEPO language one can also see the corresponding source code generated for the selected robot system. Currently in the source code view the whole code is shown.

**problem**
We would like to add code folding and hide boilerplate code by default, so that new users are not distracted. In addition we would like to link the graphical blocks to the generated code, and the possibility by changing parts of the generated source code the NEPO representation of the program to change.

On the technical side, the project involves:

* extending the code generators (written in Java) to link block ids to character ranges in the generated code
* adding UI support for highlighting and jumping to code when a block is clicked
* identifying and hiding boilerplate code (eg when block id is invalid)
* optionally, linking the block parameters to the parameters in the generated code
* optionally, improving the readability of generated code

**contact**: Beate Jost <beate.jost AT iais.fraunhofer.de> @bjost2s, Reinhard Budde <reinhard.budde AT iais.fraunhofer.de> @rbudde, Kostadin
