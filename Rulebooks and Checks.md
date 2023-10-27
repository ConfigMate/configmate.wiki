# Rulebooks and Checks

## Overview

ConfigMate is a tool engineered to scrutinize the contents of configuration files against a set of user-defined rules. These rules are crafted by engineers employing ConfigMate, customized to the distinct specifications of their configurations. The crux of ConfigMate revolves around three principal entities: **Rulebooks**, **Rules**, and **Checks**, which together orchestrate a structured and user-driven validation procedure.

## Rulebooks

A Rulebook is the main file employed when executing ConfigMate. It encapsulates a suite of rules along with metadata and the configuration files destined for validation. 

- **Name**: A distinctive identifier for the Rulebook.
- **Description**: A succinct description delineating the purpose of the Rulebook.
- **Files**: A map correlating aliases with the absolute paths of the configuration files set for validation.
- **Rules**: An array encompassing `Rule` structures that describe the configuration fields we are interested in and lay down the checks to be carried out.

## Rules

Rules reference a specific field within a configuration file and defines some structural information and metadata that we use to validate the field and give detailed error reports. Here is the structure of a Rule:
```go
type Rule struct {
	Field    string      // Field to check
	Type     string      // Type of the field
	Optional bool        // Whether the field is optional
	Checks   []string    // List of checks to perform
	Default  interface{} // Default value of the field
	Notes    string      // Notes about the rule
}
```
As we can see, the first thing we define for a rule is the field it is going to check. This field is defined using a dot separated text segments, where the first segement is the alias of the file and the rest is the path to the field inside the configuration.

The next thing we define is the type of the field. We you assign a type to a field, you are instructing ConfigMate how to interpret that field and what functions can be performed on it. This becomes very important when we define the checks for the rule.

The optional field is a boolean that indicates whether the field is optional or not. If the field is optional, it and all its decendants will not be checked if not present in the configuration file.

The default and notes field do not have any effect on the validation process, but they are used to give more information to the user and assist in the process of fixing problematic configurations. These can help someone less familiar with the configuration files to understand what the field is used for and the thinking behind the checks being run.

## Checks

Checks are programmatic expressions, written in a minimalistic language called ConfigMate Check Language (CMCL). The details of CMCL are explained in the [Checks](Checks.md) document. But in short, checks are composed of simple expressions direclty invoking functions that fields support based on their specified type. The language also supports logical operators, grouping of expressions, `if-elseif-else` control structures and `foreach` statements.

Here are some examples of checks:
```go
field = "config0.server.host"
type = "host"
checks = ["eq('localhost')"]
``` 
```go
field = "config0.server.port"
type = "port"
checks = ["range(25, 100)"]
```
```go
field = "config0.dns_servers"
type = "list:host"
checks = [
    "len().gte(3)",
    "foreach(s : this) { s.reachable() }",
]
```
```go
field = "config0.diagnostics.email"
type = "string"
checks = ["regex('^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\\.[a-zA-Z0-9-.]+$')"]
```


