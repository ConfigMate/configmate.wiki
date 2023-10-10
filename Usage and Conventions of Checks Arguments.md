# Usage and Conventions of Check Arguments

## Introduction
For the analyzer package, there are conventions for representing check arguments. These conventions are essential for parsing and validating arguments used in rules. Check arguments are encoded as strings in the format "source:type:value," where:

- **source** can be either **"f:" (file)** or **"l:" (literal)**.
- **type** can be one of the following: **"i:" (integer), "f:" (float), "b:" (boolean), or "s:" (string)**.
- **value** is the **actual value** of the argument.

This page explains the conventions and provides details on how to parse and use these check arguments within the program logic.

## Conventions for Check Argument Representation
### Source
- **File (f:)**: If the argument source is a file, it is represented as ***"f:"***. The value should be in the format ***"file_alias.path.to.field"*** and will refer to a specific field or value in a configuration file.

- **Literal (l:)**: If the argument source is a literal, it is represented as ***"l:"***. The value directly represents the argument's value.

### Type
The type component specifies the data type of the argument value. The following types are supported:

- **Integer (i:)**: Arguments of this type should be represented as ***"i:"*** followed by an integer value, ***e.g.: "i:42"***.

- **Float (f:)**: For floating-point arguments, use ***"f:"*** followed by a floating-point value, ***e.g.: "f:3.14"***.

- **Boolean (b:)**: Boolean arguments are represented as ***"b:"*** followed by either **"true"** or **"false"**, ***e.g.: "b:true"***.

- **String (s:)**: String arguments are represented as ***"s:"*** followed by the string value enclosed in quotes, ***e.g.: "s:'example'"***.