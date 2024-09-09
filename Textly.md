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

| Block (Image)                               | Textly Representation                         |
|---------------------------------------------|-----------------------------------------------|
| ![AND Block][and]                           | `expr && expr`                                |
| ![OR Block][or]                             | `expr || expr`                                |
| ![Equal Block][equal]                       | `expr == expr`                                |
| ![Not Equal Block][not_equal]               | `expr != expr`                                |
| ![Greater Than Block][greater]              | `expr > expr`                                 |
| ![Less Than Block][less]                    | `expr < expr`                                 |
| ![Greater Equal Block][greater_equal]       | `expr >= expr`                                |
| ![Less Equal Block][less_equal]             | `expr <= expr`                                |
| ![Ternary Block][ternary]                   | `expr ? expr : expr`                          |
| ![NOT Block][not]                           | `!expr`                                       |
| ![Boolean Block][boolean]                   | `true` or `false`                             |
| ![Null Block][null]                         | `null`                                        |

[and]:(https://github.com/user-attachments/assets/76d2e6f8-28ad-4e62-9d22-b682b1b87997)
[or]:(https://github.com/user-attachments/assets/a4be6b14-7d4d-4cd3-a99d-dd848812d9f1)

