# Expression Block

The Expression block in Open Roberta Lab allows users to write complex expressions directly in text format using the TextlyJava language, enhancing the versatility of programming in Open Roberta Lab.

To access the Expression block in Open Roberta Lab, press Ctrl + 4 (or Strg + 4 for German keyboards).Once the block appears, users can write any expression and either generate the corresponding code or run a simulation using the available options in Open Roberta Lab.

The Expression block includes a combo box that allows users to select the appropriate data type for their expression. The available data types depend on the robot being used. For example, for the Microbitv2, users can choose from specific options tailored to that device. Selecting the correct data type ensures compatibility with other blocks and operations in Open Roberta Lab.

## Example: 

Consider the mathematical expression:

$$ c = \sqrt{a^2 + b^2 - 2ab \cdot \cos(\gamma)} $$

While this expression could be represented using multiple NEPO blocks, using the Expression block allows for a faster textual representation:

sqrt(a^2 + b^2 - 2\*a\*b * cos(gamma))

For example, given:
- a = 5
- b = 7
- gamma = $$\frac{\pi}{3} \$$ 

To compute the value of \( c \) using the Law of Cosines, the corresponding NEPO program representation is as follows:
![block_2](https://github.com/user-attachments/assets/cca32007-8c72-4aff-a3a3-cabdba63da76)
When utilizing the **EvalExpr** block for a textual expression, the representation of the equation is:

![block_3](https://github.com/user-attachments/assets/2c16e222-99bb-4e43-bbd6-a237be610740)

# TextlyJava Expression Language Guide

**TextlyJava** is a flexible expression language used for programming robots and handling a variety of tasks like arithmetic operations, logic, image manipulations, and robot-specific commands. This guide will introduce how to use various types of expressions supported by TextlyJava.

## Expressions Overview
Expressions in TextlyJava represent programmable blocks of various types, such as:
- Numbers
- Strings
- Booleans
- Connections
- Colors
- Images
- Arrays of these types

Each expression can perform arithmetic, logical operations, and string manipulations, with specialized expressions for specific robots.

## General Expressions:

### Logic Expressions 


| Block (Image)                               | Textly Representation                         | Example                                  |
|---------------------------------------------|-----------------------------------------------|------------------------------------------|
| ![AND Block][and]                           | `expr && expr`                                | `a && b`                                 |
| ![OR Block][or]                             | `expr \|\| expr`                              | `a \|\| b`                               |
| ![Equal Block][equal]                       | `expr == expr`                                | `a == b`                                 |
| ![Not Equal Block][not_equal]               | `expr != expr`                                | `a != b`                                 |
| ![Greater Than Block][greater]              | `expr > expr`                                 | `a > b`                                  |
| ![Less Than Block][less]                    | `expr < expr`                                 | `a < b`                                  |
| ![Greater Equal Block][greater_equal]       | `expr >= expr`                                | `a >= b`                                 |
| ![Less Equal Block][less_equal]             | `expr <= expr`                                | `a <= b`                                 |
| ![Ternary Block][ternary]                   | `expr ? expr : expr`                          | `a == b ? x : y`                         |
| ![NOT Block][not]                           | `!expr`                                       | `!a`                                     |
| ![True Block][true]                         | `true`                                        | `true`                                   |
| ![False Block][false]                       | `false`                                       | `false`                                  |
| ![Null Block][null]                         | `null`                                        | `null`                                   |

[and]: https://github.com/user-attachments/assets/76d2e6f8-28ad-4e62-9d22-b682b1b87997
[or]: https://github.com/user-attachments/assets/a4be6b14-7d4d-4cd3-a99d-dd848812d9f1
[equal]: https://github.com/user-attachments/assets/268f1579-dcbf-41f4-81e4-ae237f9663c2
[false]: https://github.com/user-attachments/assets/e4b7fd07-6de8-48ba-854c-b09b72ff9e01
[greater]: https://github.com/user-attachments/assets/1c5337ef-081e-4da0-94de-7ad0aac40ef5
[greater_equal]: https://github.com/user-attachments/assets/147bc5df-7490-4ca2-9a94-260a2bfe4aa5
[less]: https://github.com/user-attachments/assets/0abb5043-c561-474d-a0ab-f15d04ac7282
[less_equal]: https://github.com/user-attachments/assets/87339916-c499-4412-8e1e-9834d1253e14
[not]: https://github.com/user-attachments/assets/dc2f737c-1474-4c5e-94ad-fcd0cb263081
[not_equal]: https://github.com/user-attachments/assets/b945d15e-4bcc-42b0-94af-b018fcef4c92
[null]: https://github.com/user-attachments/assets/fa4998dd-d066-4536-a553-086c5ff4b571
[ternary]: https://github.com/user-attachments/assets/dc8e8c4b-481e-4b11-af62-7af104c24b7d
[true]: https://github.com/user-attachments/assets/244c6239-3adf-4869-af5a-feff0f50acf4



### Mathematical and Function Expressions


| Block (Image)                               | Textly Representation                         | Example                                  |
|---------------------------------------------|-----------------------------------------------|------------------------------------------|
| ![Add Block][add]                           | `expr + expr`                                 | `a + b`                                  |
| ![Subtract Block][sub]                      | `expr - expr`                                 | `a - b`                                  |
| ![Multiply Block][mul]                      | `expr * expr`                                 | `a * b`                                  |
| ![Divide Block][div]                        | `expr / expr`                                 | `a / b`                                  |
| ![Power Block][pow]                         | `expr ^ expr`                                 | `a ^ b`                                  |
| ![Modulo Block][mod]                        | `expr % expr`                                 | `a % b`                                  |
| ![Unary Minus Block][usub]                  | `- expr`                                      | `-a`                                     |
| ![Sin Block][sin]                           | `sin(expr)`                                   | `sin(90)`                                |
| ![Cos Block][cos]                           | `cos(expr)`                                   | `cos(90)`                                |
| ![Tan Block][tan]                           | `tan(expr)`                                   | `tan(45)`                                |
| ![Asin Block][asin]                         | `asin(expr)`                                  | `asin(1)`                                |
| ![Acos Block][acos]                         | `acos(expr)`                                  | `acos(1)`                                |
| ![Atan Block][atan]                         | `atan(expr)`                                  | `atan(1)`                                |
| ![Exp Block][exp]                           | `exp(expr)`                                   | `exp(1)`                                 |
| ![Square Block][square]                     | `square(expr)`                                | `square(2)`                              |
| ![Sqrt Block][sqrt]                         | `sqrt(expr)`                                  | `sqrt(4)`                                |
| ![Abs Block][abs]                           | `abs(expr)`                                   | `abs(-10)`                               |
| ![Log10 Block][log10]                       | `log10(expr)`                                 | `log10(100)`                             |
| ![Log Block][log]                           | `log(expr)`                                   | `log(10)`                                |
| ![Random Int Block][randomInt]              | `randomInt(expr, expr)`                       | `randomInt(1, 100)`                      |
| ![Random Float Block][randomFloat]          | `randomFloat()`                               | `randomFloat()`                          |
| ![Random Item Block][randomItem]            | `randomItem(ListExpression)`                  | `randomItem(ListExpression)`             |
| ![Floor Block][floor]                       | `floor(expr)`                                 | `floor(3.14)`                            |
| ![Ceil Block][ceil]                         | `ceil(expr)`                                  | `ceil(3.14)`                             |
| ![Round Block][round]                       | `round(expr)`                                 | `round(3.5)`                             |
| ![Is Even Block][isEven]                    | `isEven(expr)`                                | `isEven(2)`                              |
| ![Is Odd Block][isOdd]                      | `isOdd(expr)`                                 | `isOdd(3)`                               |
| ![Is Prime Block][isPrime]                  | `isPrime(expr)`                               | `isPrime(7)`                             |
| ![Is Whole Block][isWhole]                  | `isWhole(expr)`                               | `isWhole(3)`                             |
| ![Is Positive Block][isPositive]            | `isPositive(expr)`                            | `isPositive(10)`                         |
| ![Is Negative Block][isNegative]            | `isNegative(expr)`                            | `isNegative(-5)`                         |
| ![Is Divisible By Block][isDivisibleBy]     | `isDivisibleBy(expr, expr)`                   | `isDivisibleBy(10, 5)`                   |
| ![Sum Block][sum]                           | `sum(ListExpression)`                         | `sum(ListExpression)`                    |
| ![Max Block][max]                           | `max(ListExpression)`                         | `max(ListExpression)`                    |
| ![Min Block][min]                           | `min(ListExpression)`                         | `min(ListExpression)`                    |
| ![Average Block][average]                   | `average(ListExpression)`                     | `average(ListExpression)`                |
| ![Median Block][median]                     | `median(ListExpression)`                      | `median(ListExpression)`                 |
| ![Standard Deviation Block][stddev]         | `stddev(ListExpression)`                      | `stddev(ListExpression)`                 |
| ![Constrain Block][constrain]               | `constrain(expr, expr, expr)`                 | `constrain(50, 0, 100)`                  |
| ![Cast to String Block][castToString]       | `castToString(expr)`                          | `castToString(123)`                      |
| ![Cast to Char Block][castToChar]           | `castToChar(expr)`                            | `castToChar(65)`                         |
| ![Phi Constant Block][phi]                  | `phi`                                         | `phi`                                    |
| ![Pi Constant Block][pi]                    | `pi`                                          | `pi`                                     |
| ![E Constant Block][e]                      | `e`                                           | `e`                                      |
| ![Sqrt2 Constant Block][sqrt2]              | `sqrt2`                                       | `sqrt2`                                  |
| ![Sqrt(1/2) Constant Block][sqrt_1_2]       | `sqrt_1_2`                                    | `sqrt_1_2`                               |
| ![Infinity Block][inf]                      | `inf`                                         | `inf`                                    |


[abs]: https://github.com/user-attachments/assets/58f5c931-402c-452c-a38f-49912dc4fb0c
[acos]: https://github.com/user-attachments/assets/e4a4473f-d3ef-4575-a7a3-b26431a3f054
[add]: https://github.com/user-attachments/assets/2461c4ac-26a6-45ee-9c47-60b0a023b21f
[asin]: https://github.com/user-attachments/assets/8f532bc5-abd6-4892-baa9-7f617758294f
[atan]: https://github.com/user-attachments/assets/0f43a2e3-c3be-4b73-90bb-eb4260facbdf
[average]: https://github.com/user-attachments/assets/e5b730d9-6da2-4396-b6a0-ff964ee74c55
[castToChar]: https://github.com/user-attachments/assets/ec620141-222e-4523-b0c7-ad874d259b4d
[castToString]: https://github.com/user-attachments/assets/f8018fdd-ad12-424d-8c6b-282435ee51af
[ceil]: https://github.com/user-attachments/assets/fcd8f6fd-f81f-4832-afb2-0e73a9811bdc
[constrain]: https://github.com/user-attachments/assets/7bc4d812-b11a-43c8-a1f3-19c2006da2dd
[cos]: https://github.com/user-attachments/assets/aa30e712-4ea5-4505-af36-f78e493a05a5
[div]: https://github.com/user-attachments/assets/474e5eb0-a103-465c-b30b-a97e5b1965f1
[e]: https://github.com/user-attachments/assets/22a278e4-5710-49e2-8b23-58dfdbfa567b
[exp]: https://github.com/user-attachments/assets/a98e92f4-cb23-4306-b61e-a4865cd8d425
[floor]: https://github.com/user-attachments/assets/640910e6-3ac0-438f-96e6-1f521c065e01
[inf]: https://github.com/user-attachments/assets/79cfddb6-39a8-4682-8b65-5ff9a527c3ac
[isDivisibleBy]: https://github.com/user-attachments/assets/12416a64-3d0b-47f5-807b-40ac71df47c5
[isEven]: https://github.com/user-attachments/assets/1fc7ccf5-6c44-4f85-9765-5e0c99d4555c
[isNegative]: https://github.com/user-attachments/assets/fbcec5ec-32ff-47a7-bf24-cc4bc8db1f5d
[isOdd]: https://github.com/user-attachments/assets/d8ce726f-6ff9-480d-aa78-d988b5bc2a2a
[isPositive]: https://github.com/user-attachments/assets/4f21d5ed-8567-4826-91a9-0ea5cac65756
[isPrime]: https://github.com/user-attachments/assets/11003de0-628b-4085-88e1-fd880dd420c1
[isWhole]: https://github.com/user-attachments/assets/e16bfa58-c9af-4bc6-9fe2-615d67ed6c13
[log]: https://github.com/user-attachments/assets/0f4ac874-484c-47bc-88d9-3b9b4997c567
[log10]: https://github.com/user-attachments/assets/b452d7dc-bac8-4dbf-89d3-226aa2c68bd8
[max]: https://github.com/user-attachments/assets/52e61bc0-68a4-4357-b432-0d3b217166d9
[median]: https://github.com/user-attachments/assets/b6285560-a829-4aa7-aaf8-2b8d555d43f5
[min]: https://github.com/user-attachments/assets/2af76370-2d8e-436e-b14c-d75485a37278
[mod]: https://github.com/user-attachments/assets/250e26bc-8240-4e20-be9a-cccca93fb806
[mul]: https://github.com/user-attachments/assets/5b0fb158-6d50-40c0-b78d-7c816affa08e
[phi]: https://github.com/user-attachments/assets/ced0138b-4ab5-497a-816a-f2c1cf2dfda0
[pi]: https://github.com/user-attachments/assets/86123bf5-6e44-49d4-964e-f478cbd57e22
[pow]: https://github.com/user-attachments/assets/8a136612-d2fd-4292-a0b0-de0236905ee7
[randomFloat]: https://github.com/user-attachments/assets/5c8800ae-c9a5-4ffc-8aa8-c7feba70efe7
[randomInt]: https://github.com/user-attachments/assets/2baa3d4e-d203-4c3e-88a1-dee533e4baa2
[randomItem]: https://github.com/user-attachments/assets/8016f9c8-1fdd-4bce-b3d2-edbeec0b90e9
[round]: https://github.com/user-attachments/assets/30f39415-24f2-4983-aced-1620743c7a18
[sin]: https://github.com/user-attachments/assets/b3729ee2-7e06-461a-957d-ea2dbf757a69
[sqrt]: https://github.com/user-attachments/assets/69d85dc0-4a3e-4d14-b300-37e44b5bee50
[sqrt2]: https://github.com/user-attachments/assets/42113d4d-bf2d-4190-b1b5-8a3f1a995251
[sqrt_1_2]: https://github.com/user-attachments/assets/3a464a71-76b7-4957-8f2e-98c03dae3d44
[square]: https://github.com/user-attachments/assets/12ce04a7-dd34-4b66-aab2-274b11f11443
[stddev]: https://github.com/user-attachments/assets/296f178e-a672-4f13-b923-d636f57492e2
[sub]: https://github.com/user-attachments/assets/62366a5b-62ce-491e-8f9f-737f0281138e
[sum]: https://github.com/user-attachments/assets/46511498-0f53-4cca-b1a7-b7810f04063c
[tan]: https://github.com/user-attachments/assets/c5757e5c-2d65-4ab7-a213-8ce57b1af0f5
[usub]: https://github.com/user-attachments/assets/2a3b02c1-3ebc-468a-a27d-1ad4a7165fd8


#### Clarification:


- **ListExpression**: In all examples where `ListExpression` is used, it refers to a **predefined list of numbers**. In TextlyJava, you can only work with predefined lists, so you need to define `ListExpression` beforehand. An example of a predefined list could be:

` textly ListExpression = [1, 2, 3, 4, 5]  `



### Text Expressions


| Block (Image)                               | Textly Representation                         | Example                                  |
|---------------------------------------------|-----------------------------------------------|------------------------------------------|
| ![ConstStr Block][conststr]                 | `"String"`                                    | `"Hello World"`                          |
| ![Create Text With Block][createTextWith]   | `createTextWith(expr, expr, ...)`             | `createTextWith("Hello", " ", "World")`  |
| ![Cast To Number Block][castToNumber]       | `castToNumber(expr)`                          | `castToNumber("123")`                    |
| ![Cast String To Number Block][castStringToNumber] | `castStringToNumber(expr)`             | `castStringToNumber("HelloWorld", 1)`           |


[conststr]: https://github.com/user-attachments/assets/8b191a79-7fe7-43e9-b8f4-3073c93e3f20
[createTextWith]: https://github.com/user-attachments/assets/c42262bf-9484-4157-9f69-b45f577569f3
[castToNumber]: https://github.com/user-attachments/assets/ca010b75-f547-47c2-a8fb-6b6f9b543c27
[castStringToNumber]: https://github.com/user-attachments/assets/6b8d5384-3704-401f-b9b2-dcf5eba4e685



### List Expressions


| Block (Image)                               | Textly Representation                         | Example                                  |
|---------------------------------------------|-----------------------------------------------|------------------------------------------|
| ![List Block][list]                         | `[expr, expr, ...]`                           | `[1, 2, 3, 4, 5]`                       |
| ![Create List With Block][createListWith]   | `createListWith(expr, expr, ...)`             | `createListWith(1, 5)`               |
| ![Create Empty List Block][createEmptyList] | `createEmptyList(Type of list)`               | `createEmptyList(Number)`                     |
| ![Size Block][size]                         | `size(ListExpression)`                        | `size(ListExpression)`                  |
| ![Is Empty Block][isEmpty]                  | `isEmpty(ListExpression)`                     | `isEmpty(ListExpression)`               |
| ![Index of First Block][indexOfFirst]       | `indexOfFirst(ListExpression, expr)`          | `indexOfFirst(ListExpression, 2)`       |
| ![Index of Last Block][indexOfLast]         | `indexOfLast(ListExpression, expr)`           | `indexOfLast(ListExpression, 3)`        |
| ![Get Block][get]                           | `get(ListExpression, index)`                  | `get(ListExpression, 0)`                |
| ![Get From End Block][getFromEnd]           | `getFromEnd(ListExpression, index)`           | `getFromEnd(ListExpression, 1)`         |
| ![Get First Block][getFirst]                | `getFirst(ListExpression)`                    | `getFirst(ListExpression)`              |
| ![Get Last Block][getLast]                  | `getLast(ListExpression)`                     | `getLast(ListExpression)`               |
| ![Get and Remove Block][getAndRemove]       | `getAndRemove(ListExpression, index)`         | `getAndRemove(ListExpression, 1)`       |
| ![Get and Remove From End Block][getAndRemoveFromEnd] | `getAndRemoveFromEnd(ListExpression, index)` | `getAndRemoveFromEnd(ListExpression, 1)` |
| ![Get and Remove First Block][getAndRemoveFirst] | `getAndRemoveFirst(ListExpression)`      | `getAndRemoveFirst(ListExpression)`     |
| ![Get and Remove Last Block][getAndRemoveLast] | `getAndRemoveLast(ListExpression)`        | `getAndRemoveLast(ListExpression)`      |
| ![Sub List Block][subList]                  | `subList(ListExpression, from, to)`           | `subList(ListExpression, 1, 3)`         |
| ![Sub List From Index to Last Block][subListFromIndexToLast] | `subListFromIndexToLast(ListExpression, index)` | `subListFromIndexToLast(ListExpression, 1)` |
| ![Sub List From Index to End Block][subListFromIndexToEnd] | `subListFromIndexToEnd(ListExpression, index)` | `subListFromIndexToEnd(ListExpression, 1)` |
| ![Sub List From First to Index Block][subListFromFirstToIndex] | `subListFromFirstToIndex(ListExpression, index)` | `subListFromFirstToIndex(ListExpression, 1)` |
| ![Sub List From First to Last Block][subListFromFirstToLast] | `subListFromFirstToLast(ListExpression)` | `subListFromFirstToLast(ListExpression)` |
| ![Sub List From First to End Block][subListFromFirstToEnd] | `subListFromFirstToEnd(ListExpression)` | `subListFromFirstToEnd(ListExpression)` |
| ![Sub List From End to Index Block][subListFromEndToIndex] | `subListFromEndToIndex(ListExpression, index)` | `subListFromEndToIndex(ListExpression, 1)` |
| ![Sub List From End to End Block][subListFromEndToEnd] | `subListFromEndToEnd(ListExpression, index)` | `subListFromEndToEnd(ListExpression, 1)` |
| ![Sub List From End to Last Block][subListFromEndToLast] | `subListFromEndToLast(ListExpression, index)` | `subListFromEndToLast(ListExpression, 1)` |



[createEmptyList]: https://github.com/user-attachments/assets/74eb5064-cbc8-4394-8a2c-4d6fdd3e8d31
[createListWith]: https://github.com/user-attachments/assets/7d800ce9-7ff7-492a-8fc5-bb5ef5ecd284
[get]: https://github.com/user-attachments/assets/69943e4a-06f8-4bf7-86ba-e9cddcca745e
[getAndRemove]: https://github.com/user-attachments/assets/4455df4b-e476-44b7-8dd7-3cbde986f98e
[getAndRemoveFirst]: https://github.com/user-attachments/assets/342550a1-1c1a-46c6-ad27-2b08d47a084e
[getAndRemoveFromEnd]: https://github.com/user-attachments/assets/3f02ef7a-bf7d-41b8-b5d6-36d3bf417662
[getAndRemoveLast]: https://github.com/user-attachments/assets/4fdb3bae-4fbc-4708-9eae-6db2642ce1cd
[getFirst]: https://github.com/user-attachments/assets/395c6956-ffe6-4f92-91eb-41371fe24a03
[getFromEnd]: https://github.com/user-attachments/assets/3078c16d-4b1e-4d8a-b5b3-dbd962015259
[getLast]: https://github.com/user-attachments/assets/d5b79f49-594a-4a2e-a23a-99cad175e675
[indexOfFirst]: https://github.com/user-attachments/assets/c6810d80-0d4d-4237-8acd-0c8fee1799cb
[indexOfLast]: https://github.com/user-attachments/assets/ce79e19e-38fc-4f2a-a08a-e309f5c3f3c6
[isEmpty]: https://github.com/user-attachments/assets/02987151-9b38-42b9-97e9-d8ac95fde031
[list]: https://github.com/user-attachments/assets/acacbe01-3468-403b-a8d6-669ca7d75570
[size]: https://github.com/user-attachments/assets/31659ee8-2428-4c70-b709-0323ef8546b3
[subList]: https://github.com/user-attachments/assets/e32700cd-6d97-45fb-b11a-396e66ee53b0
[subListFromEndToEnd]: https://github.com/user-attachments/assets/29de1ba2-a732-4a6b-a766-e5c080364324
[subListFromEndToIndex]: https://github.com/user-attachments/assets/97053dfc-f09a-406e-90a2-159d975d7839
[subListFromEndToLast]: https://github.com/user-attachments/assets/b3386e74-a95c-4186-a98a-8de5fb7e607b
[subListFromFirstToEnd]: https://github.com/user-attachments/assets/eb1c2889-42a1-41fe-b779-cb1cc3121291
[subListFromFirstToIndex]: https://github.com/user-attachments/assets/a8cef888-abee-426e-8d70-a86f31d37f51
[subListFromFirstToLast]: https://github.com/user-attachments/assets/fde41940-3d22-48f3-bab3-db8fb0d3a40c
[subListFromIndexToEnd]: https://github.com/user-attachments/assets/1b622f4e-b627-44c0-a674-6576cbddbb57
[subListFromIndexToLast]: https://github.com/user-attachments/assets/71d0bc69-1e39-412d-be5f-268a36e422bb


### User-Defined Function Call


| Block (Image)                               | Textly Representation                         | Example                                  |
|---------------------------------------------|-----------------------------------------------|------------------------------------------|
| ![User-Defined Function Call Block][userDefCall] | `functionName(expr, expr, ...)`              | `myFunction(0, 0)`                      |


[userDefCall]: https://github.com/user-attachments/assets/a6727043-9476-4bab-8e00-ae77980b813c


## Specific Robot Expressions

### MicrobitV2

| Block (Image)                                | Textly Representation                                               | Example                                                                                   |
|----------------------------------------------|---------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| ![Predefined Image][predefined_image]        | `image(ImageName)` <br> <sub>**ImageName options:** <br> heart, heartSmall, happy, smile,<br> sad, confused, angry, asleep,<br> surprised, silly, fabulous, meh, <br> yes, no, triangle, triangleLeft, <br> chessboard, diamond, diamondSmall, squareBig, <br> squareSmall, rabbit, cow, musicCrotchet, <br> musicQuaver, musicQuavers, pitchfork, xmas, <br> pacman, target, tshirt, rollerskate, <br> duck, house, tortoise, butterfly, <br> stickFigure, ghost, sword, giraffe, <br> skull, umbrella, snake</sub> | `image(heart)` |
| ![User-Defined Image][user_defined_image]    | `image.define(Image defined by the user)`                                  | `image.define([ [0, 0, 0, 0, #], [0, 0, 0, 0, #], [0, 0, 0, 0, #], [0, 0, 0, 0, #], [0, 0, 0, 0, #] ])` |
| ![Image Shift][image_shift]                  | `image.shift(Direction, expr, expr)` <br> **Direction options:** up, down, left, right                                | `image.shift(left, 2, 3)` |
| ![Image Invert][image_invert]                | `image.invert(expr)`                                                | `image.invert(image)`                                                                     |
| ![Accelerometer Sensor][accelerometer_sensor] | `microbitv2.accelerometerSensor(Slot)` <br> **Slot options:** x, y, z, strength | `microbitv2.accelerometerSensor(x)` |
| ![Logo Touch Sensor][logo_touch_sensor]      | `microbitv2.logoTouchSensor.isPressed()`                                        | `microbitv2.logoTouchSensor.isPressed()`                                                             |
| ![Compass Sensor][compass_sensor]            | `microbitv2.compassSensor.getAngle()`                                           | `microbitv2.compassSensor.getAngle()`                                                                |
| ![Gesture Sensor][gesture_sensor]            | `microbitv2.gestureSensor.currentGesture(Gesture)` <br> **Gesture options:** up, down, faceDown, faceUp, shake, freefall | `microbitv2.gestureSensor.currentGesture(shake)` |
| ![Keys Sensor][keys_sensor]                  | `microbitv2.keysSensor.isPressed(Button)` <br> **Button options:** Defined in robot configuration | `microbitv2.keysSensor.isPressed(A)` |
| ![Light Sensor][light_sensor]                | `microbitv2.lightSensor.getLevel()`                                             | `microbitv2.lightSensor.getLevel()`                                                                  |
| ![Pin Get Value Sensor][pin_get_value_sensor]| `microbitv2.pinGetValueSensor(Pin, Mode)` <br> **Pin:** Defined in robot configuration <br>**Mode options:** analog, digital, pulseHigh, pulseLow | `microbitv2.pinGetValueSensor(P0, analog)` |
| ![Pin Touch Sensor][pin_touch_sensor]        | `microbitv2.pinTouchSensor.isPressed(INT)`                                      | `microbitv2.pinTouchSensor.isPressed(1)`                                                             |
| ![Sound Sensor][sound_sensor]                | `microbitv2.soundSensor.microphone.soundLevel()`                                | `microbitv2.soundSensor.microphone.soundLevel()`                                                     |
| ![Temperature Sensor][temperature_sensor]    | `microbitv2.temperatureSensor()`                                                | `microbitv2.temperatureSensor()`                                                                     |
| ![Timer Sensor][timer_sensor]                | `microbitv2.timerSensor()`                                                      | `microbitv2.timerSensor()`                                                                           |
| ![Get LED Brightness][led_brightness]        | `microbitv2.getLedBrightness(expr, expr)`                                       | `microbitv2.getLedBrightness(1, 2)`                                                                  |
| ![Receive Message][receive_message]          | `microbitv2.receiveMessage(DataType)` <br> **DataType options:** Number, Boolean, String | `microbitv2.receiveMessage(Number)` |


[accelerometer_sensor]: https://github.com/user-attachments/assets/59c4b7b5-eaa9-41c5-9df5-99581a3fdd9a
[compass_sensor]: https://github.com/user-attachments/assets/884f9fff-d2ab-415e-ab4f-e72f0ebe47d8
[gesture_sensor]: https://github.com/user-attachments/assets/74f4b34d-9217-43a8-97c4-2ab8cff02084
[image_invert]: https://github.com/user-attachments/assets/f62f7280-d7e5-4799-aad4-40a52f8367d2
[image_shift]: https://github.com/user-attachments/assets/d5b8e871-b63c-48ed-8b02-9894fefb68dd
[keys_sensor]: https://github.com/user-attachments/assets/0c4f8182-3ba8-4d64-8817-05c20f7fe978
[led_brightness]: https://github.com/user-attachments/assets/5a2afa64-5b13-4a13-baf9-5d872498bcbf
[light_sensor]: https://github.com/user-attachments/assets/6c5638b7-830b-47de-8f93-d8058711d4a6
[logo_touch_sensor]: https://github.com/user-attachments/assets/443cfc4a-d108-4715-ba65-777d7226bcc3
[pin_get_value_sensor]: https://github.com/user-attachments/assets/03c3a267-3731-458a-8279-53e7df5499ae
[pin_touch_sensor]: https://github.com/user-attachments/assets/c77fcf04-7ddc-4e27-aa55-c874f92de419
[predefined_image]: https://github.com/user-attachments/assets/3493fb2b-fecd-48e9-a679-f352961cf174
[receive_message]: https://github.com/user-attachments/assets/ae1d1c96-2064-4207-ad78-8827dd0704a7
[sound_sensor]: https://github.com/user-attachments/assets/c253d257-288d-47d3-b459-12fa511659c9
[temperature_sensor]: https://github.com/user-attachments/assets/6d383e4b-eb52-4595-94d9-077cfedc7a64
[timer_sensor]: https://github.com/user-attachments/assets/c8c12058-b0cc-4f03-860e-c64b5202f0da
[user_defined_image]: https://github.com/user-attachments/assets/57ed4f74-2089-457a-8122-a1b9b3740d99


### WeDo 



| Block (Image)                           | Textly Representation                        | Example                                  |
|-----------------------------------------|----------------------------------------------|------------------------------------------|
| ![Pink][pink] ![Purple][purple] ![Blue][blue] ![Green][green] ![LightGreen][lightgreen] ![Orange][orange] ![Red][red] ![White][white] ![Yellow][yellow] | `#color` <br> **Color options:** `#pink`, `#purple`, `#blue`, `#green`, `#lightgreen`, `#yellow`, `#orange`, `#red`, `#white`, `#rgb(XXXXXX)` | `#green`, `#rgb(008000)`        |
| ![Gyro Sensor - isTilted][gyroSensor]  | `wedo.gyroSensor.isTilted(port, direction)` <br> **Port options:** Defined in robot configuration <br> **Direction options:** `up`, `down`, `back`, `front`, `no`, `any` | `wedo.gyroSensor.isTilted(port1, front)`      |
| ![Infrared Sensor][infraredSensor]     | `wedo.infraredSensor(port)` <br> **Port options:** Defined in robot configuration | `wedo.infraredSensor(port2)`                  |
| ![Keys Sensor][keysSensor]             | `wedo.keysSensor.isPressed(button)` <br> **Button options:** Defined in robot configuration | `wedo.keysSensor.isPressed(button1)`          |
| ![Timer Sensor][timerSensor]           | `timerSensor()`                              | `timerSensor()`                          |

[pink]:https://github.com/user-attachments/assets/1ae679e3-82d7-454c-bdcd-3a271efd5ca9
[purple]:https://github.com/user-attachments/assets/1cf3c8e3-ff02-4151-96ff-f9843a6196a5
[blue]:https://github.com/user-attachments/assets/7a8da2b5-ab74-428d-a42c-d948044a1bdd
[green]:https://github.com/user-attachments/assets/7fbc3ae1-1eed-46f5-b074-95321c7a5d95
[lightgreen]:https://github.com/user-attachments/assets/f104e531-3a06-4967-8e16-9c5d8339762b
[orange]:https://github.com/user-attachments/assets/301edaba-8e7b-40c3-baea-305e5d544bc0
[red]:https://github.com/user-attachments/assets/eda3eb63-5b1e-4062-a74a-acb900b5154e
[white]:https://github.com/user-attachments/assets/9cb3c5a3-43ff-49ae-a91c-b3d1dd3ab6ae
[yellow]:https://github.com/user-attachments/assets/0ff43d83-939d-4dfc-9985-a96a91919472
[gyroSensor]: https://github.com/user-attachments/assets/f5e5a346-4941-4733-b64d-e3ca5bc86fac
[infraredSensor]: https://github.com/user-attachments/assets/f7faa9d1-d226-47c7-9c6c-8426ff8d05e8
[keysSensor]: https://github.com/user-attachments/assets/07609df8-f15d-4b69-bde5-33fefd8635a9
[timerSensor]: https://github.com/user-attachments/assets/23c14c51-adbc-446b-95c3-8cf5f268feb4

### Ev3

| **Block (Image)**                 | **Textly Representation**                                 | **Example**                                 |
|-----------------------------------|-----------------------------------------------------------|---------------------------------------------|
| ![Color1][color1] <br> ![Color2][color2] <br> ![Color3][color3] <br> ![Color4][color4] <br> ![Color5][color5] <br> ![Color6][color6] <br> ![Color7][color7] <br> ![Color8][color8]  | `#rgb(hex)` or `#colorName` <br> **Colors**: `#rgb(0057a6)` or `#blue`, `#rgb(585858)` or `#gray`, `#rgb(000000)` or `#black`, `#rgb(f7d117)` or `#yellow`, `#rgb(00642e)` or `#green`, `#rgb(b30006)` or `#red`, `#rgb(FFFFFF)` or `#white`, `#rgb(532115)` or `#brown` | `#rgb(0057a6)` <br> `#rgb(f7d117)` |
| ![Connect1][connect1]             | `ev3.connectToRobot(expr)`                                | `ev3.connectToRobot("weDo")`                |
| ![Connect2][connect2]             | `ev3.receiveMessage(expr)`                                | `ev3.receiveMessage(null)`                  |
| ![Connect3][connect3]             | `ev3.waitForConnection()`                                 | `ev3.waitForConnection()`                   |
| ![MotorSpeed1][motorspeed1]       | `ev3.getSpeedMotor(port)` <br> **Port options**: `A`, `B`, `C`, `D` | `ev3.getSpeedMotor(B)`                      |
| ![Volume1][volume1]               | `ev3.getVolume()`                                          | `ev3.getVolume()`                           |
| ![TouchSensor1][touchsensor1]      | `ev3.touchSensor.isPressed(port)` <br> **Port options**: `1`, `2`, `3`, `4` | `ev3.touchSensor.isPressed(1)`              |
| ![Ultrasonic1][ultrasonic1] <br> ![Ultrasonic2][ultrasonic2]  | `ev3.ultrasonicSensor.getDistance(port)` <br> `ev3.ultrasonicSensor.getPresence(port)` <br> **Port options**: `1`, `2`, `3`, `4` | `ev3.ultrasonicSensor.getDistance(4)` <br> `ev3.ultrasonicSensor.getPresence(4)` |
| ![ColorSensor1][colorsensor1]  | `ev3.colorSensor(mode, port)` <br> **Modes**: `colour`, `light`, `ambientlight`, `rgb` <br> **Port options**: `1`, `2`, `3`, `4` | `ev3.colorSensor(colour, 3)` <br> `ev3.colorSensor(light, 3)` |
| ![Infrared1][infrared1] <br> ![Infrared2][infrared2] | `ev3.infraredSensor.getDistance(port)` <br> `ev3.infraredSensor.getPresence(port)` <br> **Port options**: `1`, `2`, `3`, `4` | `ev3.infraredSensor.getDistance(4)` <br> `ev3.infraredSensor.getPresence(4)` |
| ![Encoder1][encoder1] <br> ![Encoder2][encoder2] <br> ![Encoder3][encoder3] | `ev3.encoderSensor.getDegree(port)` <br> `ev3.encoderSensor.getRotation(port)` <br> `ev3.encoderSensor.getDistance(port)` <br> **Port options**: `A`, `B`, `C`, `D` | `ev3.encoderSensor.getDegree(B)` <br> `ev3.encoderSensor.getRotation(B)` <br> `ev3.encoderSensor.getDistance(B)` |
| ![KeysSensor1][keyssensor1] | `ev3.keysSensor.isPressed(button)` <br> **Buttons**: `up`, `down`, `left`, `right`, `escape`, `any` | `ev3.keysSensor.isPressed(up)` <br> `ev3.keysSensor.isPressed(any)` |
| ![Gyro1][gyro1] <br> ![Gyro2][gyro2] | `ev3.gyroSensor.getAngle(port)` <br> `ev3.gyroSensor.getRate(port)` <br> **Port options**: `1`, `2`, `3`, `4` | `ev3.gyroSensor.getAngle(2)` <br> `ev3.gyroSensor.getRate(2)` |
| ![Timer1][timer1]                 | `ev3.timerSensor(port)` <br> **Port options**: `1`, `2`, `3`, `4`, `5` | `ev3.timerSensor(1)` |
| ![Sound1][sound1]                 | `ev3.soundSensor.getSoundLevel(port)` <br> **Port options**: `1`, `2`, `3`, `4` | `ev3.soundSensor.getSoundLevel(4)` |
| ![HiTechCompass1][hitechcompass1] <br> ![HiTechCompass2][hitechcompass2] | `ev3.hiTechCompassSensor.getAngle(port)` <br> `ev3.hiTechCompassSensor.getCompass(port)` <br> **Port options**: `1`, `2`, `3`, `4` | `ev3.hiTechCompassSensor.getAngle(4)` <br> `ev3.hiTechCompassSensor.getCompass(4)` |
| ![HiTechInfrared1][hitechinfrared1] <br> ![HiTechInfrared2][hitechinfrared2] | `ev3.hiTechInfraredSensor.getModulated(port)` <br> `ev3.hiTechInfraredSensor.getUnmodulated(port)` <br> **Port options**: `1`, `2`, `3`, `4` | `ev3.hiTechInfraredSensor.getModulated(4)` <br> `ev3.hiTechInfraredSensor.getUnmodulated(4)` |
| ![HiTechColor1][hitechcolor1] | `ev3.hiTechColorSensor(mode, port)` <br> **Modes**: `colour`, `light`, `ambientlight`, `rgb` <br> **Port options**: `1`, `2`, `3`, `4` | `ev3.hiTechColorSensor(colour, 3)` <br> `ev3.hiTechColorSensor(rgb, 3)` |


[color1]: https://github.com/user-attachments/assets/21afbd0d-7fd6-4d57-b099-7a95267ac1be
[color2]: https://github.com/user-attachments/assets/55cddc0d-e63d-4b01-96a6-58c2d9cd5040
[color3]: https://github.com/user-attachments/assets/3e2fa895-e42d-4f5c-9288-acb761632383
[color4]: https://github.com/user-attachments/assets/18a40789-05e8-4d79-9564-b60d5ac154dc
[color5]: https://github.com/user-attachments/assets/68b944b1-74b6-4117-ad3d-7788d1cb031a
[color6]: https://github.com/user-attachments/assets/843f82c9-d789-4a22-971a-c0e0ff29894c
[color7]: https://github.com/user-attachments/assets/42175b74-f53f-4f58-8957-ea906478b82f
[color8]: https://github.com/user-attachments/assets/6fbd780b-5aa1-44a0-b8b6-8f0c7843b045
[connect1]: https://github.com/user-attachments/assets/6ca711a5-229f-4299-9b6e-dafd269c37cf
[connect2]: https://github.com/user-attachments/assets/5b6dc85e-800a-4ba3-a7d3-656114b684fe
[connect3]: https://github.com/user-attachments/assets/ea4116b1-e069-431f-a1e1-052b15ee1dd3
[motorspeed1]: https://github.com/user-attachments/assets/49a7bd6e-d980-40d6-8416-83da90022fc2
[volume1]: https://github.com/user-attachments/assets/b503592d-aa0d-44a3-851c-35b9ed4e8a75
[touchsensor1]: https://github.com/user-attachments/assets/129789ea-454b-4b50-94f3-64653b9bda7e
[ultrasonic1]: https://github.com/user-attachments/assets/5810d279-94e5-44f6-b9af-ed2346453a96
[ultrasonic2]: https://github.com/user-attachments/assets/b797b66a-b695-442e-91b4-f1b7c89aa60b
[colorsensor1]: https://github.com/user-attachments/assets/4e93eccc-5889-4402-9caf-94a0a06c8d9c
[infrared1]: https://github.com/user-attachments/assets/9ca310e5-a380-48de-b48f-06d36262a640
[infrared2]: https://github.com/user-attachments/assets/3035460c-6daf-43e6-bc2c-6670ecd73a09
[encoder1]: https://github.com/user-attachments/assets/c9656fd6-0504-400f-aa3b-d404e6fbc55e
[encoder2]: https://github.com/user-attachments/assets/98f3a39c-2f2b-429e-8fab-ab891967cdcd
[encoder3]: https://github.com/user-attachments/assets/8855dcb3-3a5a-45d4-9ba3-fa9ee7639f4c
[keyssensor1]: https://github.com/user-attachments/assets/4ddc41d4-c105-40ae-b2fd-8577ff8f0e0e
[gyro1]: https://github.com/user-attachments/assets/e36cccf7-cd8b-4d72-8f68-72cd258bfbfd
[gyro2]: https://github.com/user-attachments/assets/5fdd86e5-ebae-4744-a354-8e18b368d073
[timer1]: https://github.com/user-attachments/assets/524cfcf8-1a60-4a3c-90ac-00b3282e3f78
[sound1]: https://github.com/user-attachments/assets/e024215f-b97c-449f-82d8-98650aa980f4
[hitechcompass1]: https://github.com/user-attachments/assets/f6f2c69d-02e0-4335-82c4-ffbf958be297
[hitechcompass2]: https://github.com/user-attachments/assets/503a9687-c9c8-4be4-b584-97847de39c40
[hitechinfrared1]: https://github.com/user-attachments/assets/311b2f89-cb22-46ee-a429-eaca546adc2f
[hitechinfrared2]: https://github.com/user-attachments/assets/c92e0cea-b24e-4d96-95ef-fd61bfe585ad
[hitechcolor1]: https://github.com/user-attachments/assets/881f09b1-86fc-42f0-ac08-3dbcfa1175e2










