# Expression Block

The Expression block in Open Roberta Lab allows users to write complex expressions directly in text format using the TextlyJava language, enhancing the versatility of programming in Open Roberta Lab.

To access the Expression block in Open Roberta Lab, press Ctrl + 4 (or Strg + 4 for German keyboards).Once the block appears, users can write any expression and either generate the corresponding code or run a simulation using the available options in Open Roberta Lab.

The Expression block includes a combo box that allows users to select the appropriate data type for their expression. The available data types depend on the robot being used. For example, for the Microbitv2, users can choose from specific options tailored to that device. Selecting the correct data type ensures compatibility with other blocks and operations in Open Roberta Lab.

## Example: 

Consider the mathematical expression:

$$ \frac{\sqrt{31^2 + \sin^2(10)}}{e^{\pi}} $$

While this expression could be represented using multiple NEPO blocks, using the Expression block allows for a faster textual representation:

sqrt(31^2 + sin(10)^2) / exp(pi)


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

## General Expression Types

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