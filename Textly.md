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


