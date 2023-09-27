# Rulebooks and Checks

## Overview

ConfigMate is a tool engineered to scrutinize the contents of configuration files against a set of user-defined rules. These rules are crafted by engineers employing ConfigMate, customized to the distinct specifications of their configurations. The crux of ConfigMate revolves around three principal entities: **Rulebooks**, **Rules**, and **Checks**, which together orchestrate a structured and user-driven validation procedure.

## Rulebooks

A Rulebook is the cornerstone file employed when executing ConfigMate. It encapsulates a suite of rules along with metadata and the configuration files destined for validation. 

- **Name**: A distinctive identifier for the Rulebook.
- **Description**: A succinct description delineating the purpose of the Rulebook.
- **Files**: A map correlating aliases with the absolute paths of the configuration files set for validation.
- **Rules**: An array encompassing `Rule` structures that lay down the checks to be carried out.

## Rules

Rules are the manifestations of Checks within a Rulebook. They pinpoint the Check to be executed and the arguments to be relayed to it, either as immediate values or references to fields within the configuration files.

- **Description**: A mandatory field compelling engineers to articulate the intent behind the check, thus fostering a culture of clarity and averting a pile-up of unclear or redundant rules.
- **CheckName**: The name of the Check set for execution.
- **Args**: An array entailing the arguments to be dispatched to the Check.

## Checks

Checks are preset functions entrenched within ConfigMate that undertake specific validation tasks. While the initial version of ConfigMate encompasses hardcoded Checks, ensuing versions may furnish users with the ability to define custom Checks.

## Field References

Fields within configuration files are denoted using a dot notation prefixed by the file alias, for instance, `example.server.port`. This notation facilitates precise pinpointing of configuration fields within Rules.

## Example Rulebook (TOML format)

```toml
name = "Server Config Validation"
description = "A rulebook to validate server configuration files."

[files]
example = "/etc/example.config"

[[rules]]
description = "Validate server port"
checkName = "valid_port"
args = ["example.server.port"]
```

In this example, `valid_port` is a Check that ascertains whether the value at `example.server.port` is a legitimate port number. The `example` alias corresponds to the file denoted in the Files map of the Rulebook by that alias.