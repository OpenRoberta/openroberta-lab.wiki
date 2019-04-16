### Lists vs arrays problem

Blockly allows users to utilise Lists in its original sense with add/remove/insert/delete operations possible as well as varying length. We have different implementations for different robot platforms partially because of language limitations like NXC and partially because of implementation specifics, like Calliope.

Here we summarise all the discussions on this topic. Let's begin with a picture.
![Decision tree](https://files.gitter.im/open-roberta-lab/Development/hsOi/lists-vs-arrays.png)

### Concept for all robots
#### Overview
| Robot  |  Language | List support wanted | Notes |
|---|---|---|---|
| EV3Lejos  |  Java | 	&#10004; | java.util.List
|  EV3dev | Python | 	&#10004; | standard python list []
| Microbit  | Python  | 	&#10004; | standard python list []
| NAO  | Python  | 	&#10004; | standard python list []
| Calliope  | C++  | 	&#10004; | STL std::list
| BOB3  | C++  | 	&#10004; | Decision needed &#10067;
| Arduino  | C++ subset  | 	&#10004; | ArduinoSTL std::list
| Bot'n Roll  | C++ subset  | 	&#10004; | ArduinoSTL std::list
| NXT  | NXC  |	&#10008; | no implementation possible
| WeDo | Javascript |	&#10008; | not wanted
| Simulations | Javascript | 	&#10004; | Javascript object

#### ArduinoSTL
I have tested ArduinoSTL (a port that can be installed directly through the Arduino IDE) on Arduino UNO, which has ATMega328p CPU.

**empty sketch:**
Sketch uses _444 bytes_ (1%) of program storage space. Maximum is _32256 bytes._
Global variables use _9 bytes_ (0%) of dynamic memory, leaving _2039 bytes_ for local variables. Maximum is _2048 bytes._

**including stl + list:**
Sketch uses _3864 bytes_ (11%) of program storage space. Maximum is _32256 bytes._
Global variables use _420 bytes_ (20%) of dynamic memory, leaving _1628 bytes_ for local variables. Maximum is _2048 bytes._

**adding 16 int values to the list and printing them to serial:**
Sketch uses _4884 bytes_ (15%) of program storage space. Maximum is _32256 bytes._
Global variables use _463 bytes_ (22%) of dynamic memory, leaving _1585 bytes_ for local variables. Maximum is _2048 bytes._

BOB3 uses 88p, which has 8k in-system flash and 512 bytes of SRAM, so here we may run into issues. This requires more close research.

#### List operations
_**Indices start from 0**_

|Block|Options|Meaning|
|---|---|---|
|![createEmpty](https://user-images.githubusercontent.com/7438960/46200426-e34af180-c311-11e8-9c2d-267dcf408180.png)||Creates an empty list.|
|![createSpecific](https://user-images.githubusercontent.com/7438960/46200453-f362d100-c311-11e8-9ae1-d5aed2518e5e.png)||Creates a list with the specified elements.|
|![createRepeat](https://user-images.githubusercontent.com/7438960/46200477-04abdd80-c312-11e8-9c65-ffbc4b3bc9b4.png)||Creates a list with the specified element repeated x times.|
|![length](https://user-images.githubusercontent.com/7438960/46200497-19887100-c312-11e8-99ac-e75b4cb1d3cb.png)||Returns the length of the list.|
|![isEmpty](https://user-images.githubusercontent.com/7438960/46200506-2311d900-c312-11e8-9b45-65b3a1213eed.png)||Returns `true` if the list is empty, `false` if it has elements.|
|![findFirst](https://user-images.githubusercontent.com/7438960/46200530-31f88b80-c312-11e8-808e-be71fce0d9da.png)||Returns the index of the first occurrence of the element.|
|![findLast](https://user-images.githubusercontent.com/7438960/46200745-bd721c80-c312-11e8-9aaf-8ce693de8065.png)||Returns the index of the last occurrence of the element.|
|![get](https://user-images.githubusercontent.com/7438960/46200768-cb27a200-c312-11e8-9ccd-03d13b1991e6.png)|![image](https://user-images.githubusercontent.com/7438960/46200859-0629d580-c313-11e8-9ffe-2e1d0c12b572.png)|Returns the element at the specified index.|
|![seekAndDestroy](https://user-images.githubusercontent.com/7438960/46200790-daa6eb00-c312-11e8-9928-a30f4bb280e5.png)|![image](https://user-images.githubusercontent.com/7438960/46200859-0629d580-c313-11e8-9ffe-2e1d0c12b572.png)|Removes the element at the specified index and returns its value.|
|![remove](https://user-images.githubusercontent.com/7438960/46200805-e4c8e980-c312-11e8-9c16-4fea39e1a236.png)|![image](https://user-images.githubusercontent.com/7438960/46200859-0629d580-c313-11e8-9ffe-2e1d0c12b572.png)|Removes the element at the specified index.|
|![set](https://user-images.githubusercontent.com/7438960/46200873-117d0100-c313-11e8-8b47-8a0e6ec4e394.png)|![image](https://user-images.githubusercontent.com/7438960/46200859-0629d580-c313-11e8-9ffe-2e1d0c12b572.png)|Sets the element at the specified index to the specified value.|
|![insertAt](https://user-images.githubusercontent.com/7438960/46200894-23f73a80-c313-11e8-8c0d-4804851fad03.png)|![image](https://user-images.githubusercontent.com/7438960/46200859-0629d580-c313-11e8-9ffe-2e1d0c12b572.png)|Inserts the specified value at the specified position. Insert at `first` means prepend. Insert at `last` means append.|
|![getSubList](https://user-images.githubusercontent.com/7438960/46200958-47ba8080-c313-11e8-82c2-129d49d84124.png)|![image](https://user-images.githubusercontent.com/7438960/46201225-d6c79880-c313-11e8-9819-c98eb9b2e4f2.png)|Returns the sublist specified by the positions. The `from` is inclusive, the `to` is exclusive.|
|![listMath](https://user-images.githubusercontent.com/7438960/46201038-73d60180-c313-11e8-8f71-691d97d35d0a.png)|||
|![forEach](https://user-images.githubusercontent.com/7438960/46201079-95cf8400-c313-11e8-9aa8-3d4a8adcfbd5.png)|| How to handle removing or adding elements: Decision needed &#10067;|
|![assignment](https://user-images.githubusercontent.com/7438960/46205112-ce755a80-c31f-11e8-85f2-4e5c7e6fe7a1.png)||Assignment, copy or deep copy: Decision needed &#10067;|

#### List comparison
[Here](https://en.cppreference.com/w/cpp/container/list/operator_cmp) it says that comparison operators for std::list are overloaded, so that equal/not equal:
> Checks if the contents of lhs and rhs are equal, that is, they have the same number of elements and each element in lhs compares equal with the element in rhs at the same position.

and less/greater and the company:
>Compares the contents of lhs and rhs lexicographically. The comparison is performed by a function equivalent to std::lexicographical_compare.

for [java lists](https://docs.oracle.com/javase/8/docs/api/java/util/List.html#equals-java.lang.Object-):
>Compares the specified object with this list for equality. Returns true if and only if the specified object is also a list, both lists have the same size, and all corresponding pairs of elements in the two lists are equal. (Two elements e1 and e2 are equal if (e1==null ? e2==null : e1.equals(e2)).) In other words, two lists are defined to be equal if they contain the same elements in the same order. This definition ensures that the equals method works properly across different implementations of the List interface.

for python there is a topic on [stackoverflow](https://stackoverflow.com/questions/9623114/check-if-two-unordered-lists-are-equal)

**All implementations have to be checked!**

#### Other thoughts
- Random should be removed from all options: the specific random block can be used.
- Functions should take references, not local copies.
- List functions from BlocklyMethods should be extracted into one-liners, if possible.
- Printing lists should be possible.
- Check APIs for acceptance of used list implementations.
- Checking index out of bounds should be left to the user.
- Setting or inserting out of bounds should be documented per language.
- Setting or inserting out of bounds in the simulation should follow the behaviour of the real robot.


### Plan of Attack
1. Start with Java implementation.
2. Enable the same list blocks for supported robots (see list).
3. Write a test program covering all of the operations and the expected results, according to the specifications.
4. Implement C++ list operations in accordance to the test program.
5. Implement Python list operations in accordance to the test program.