# Understanding YAML
## Introduction

**YAML** stands for **“YAML Ain’t Markup Language.”**
It was originally known as “Yet Another Markup Language”, but the name was changed to emphasize that YAML is meant for **data representation**, not document markup.

YAML is **not a programming language**, but rather a **data format** used for **data exchange**. It is similar in purpose to **JSON** and **XML**, but it’s more **human-readable and cleaner** in appearance. YAML is often used to store configuration data in various tools and environments like **Docker**, **Kubernetes**, **GitHub Actions**, and **Ansible**, as well as in **log files**, **cache settings**, and **cloud deployment** files.

Because YAML can only store **data** and not **commands**, it falls under the category of **data serialization formats**.
👉 **Serialization** is the process of converting structured data (objects, dictionaries, lists) into a text or byte format that can be easily stored or transmitted.
👉 **Deserialization** is the reverse process — converting serialized data back into its original structure or object form.

### Benefits of YAML

- ✅ **Simple and easy to read** — it’s designed for humans, not just machines.

- ✅ **Strict syntax rules** — indentation and spacing are key.

- ✅ **Easily convertible** — YAML can be easily transformed to and from JSON or XML.

- ✅ **Widely used** — supported by many programming languages and automation tools.

- ✅ **Supports complex data structures** — can represent lists, dictionaries, nested data, and references.

- ✅ **Highly adaptable** — works well with parsers and frameworks like Docker Compose, Ansible, Kubernetes, Jenkins, etc.

---

### ➡️ Resources:

- Lens: https://k8slens.dev

- Monokle: https://github.com/kubeshop/monokle

- Datree: https://datree.io

- Validate YAML files: https://itnext.io/how-to-validate-kubernetes-yaml-files

---

## Syntax

YAML’s syntax is clean and minimal. However, spacing and indentation are critical — they determine the structure of the data. YAML files typically use either 2 or 4 spaces for indentation, but tabs are not allowed.

### Basic Rules:
- Data is represented as **key–value pairs**:

  `name: Sarah`
  `age: 30`
  `location: Ghana`

- YAML is **case-sensitive** —
Apple and apple are treated as **two different keys**.

Use --- to mark the **start or separation** of multiple YAML documents within one file.

> Example:
---
`app: backend`
`version: 1.0`
---
`app: frontend`
`version: 2.0`

Use ... to mark the **end** of a document (optional in most cases).

-Strings don’t always need quotes unless they contain special characters, but quotes can help prevent parsing errors:
 
 > yaml

 `message: "Hello, world!"`

- Comments begin with a # symbol:

>yaml

# This is a comment
`username: admin`

✅ **To check and validate YAML syntax**, you can use:

Online linter: https://yamllint.com

Command line:

> bash

`yamllint file.yaml`

---

## Properties / Data Types

YAML supports several data types similar to JSON, but they can be expressed in more flexible ways.

| **Data Type**                            | **Description**                                           | **Example**                                                                                   |                      |                                                                                                               |
| ---------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------------------------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Scalars (Strings, Numbers, Booleans)** | Basic data like text, numbers, and true/false values      | `name: Sarah`<br>`age: 30`<br>`is_active: true`                                               |                      |                                                                                                               |
| **Lists (Arrays)**                       | Represented using a dash `-` for each item                | `yaml fruits:  - apple  - banana  - mango `                                                   |                      |                                                                                                               |
| **Dictionaries (Mappings / Objects)**    | Represented using key-value pairs                         | `yaml person:   name: Sarah   age: 30   city: Accra `                                         |                      |                                                                                                               |
| **Nested Structures**                    | You can combine lists and dictionaries                    | `yaml users:   - name: John     role: admin   - name: Grace     role: editor `                |                      |                                                                                                               |
| **Multiline Strings**                    | Represented using `                                       | `(literal) or`>` (folded)                                                                     | ```yaml description: | This is a detailed   multi-line text block note. folded_text: >   This text is folded into a single line. ``` |
| **Null Values**                          | Represented by `null`, `~`, or empty value                | `yaml middle_name: null last_name: ~ nickname: `                                              |                      |                                                                                                               |
| **Anchors & Aliases**                    | Reuse data by referencing anchors (`&`) and aliases (`*`) | `yaml default: &defaults   retries: 3   timeout: 30 api_call:   <<: *defaults   timeout: 60 ` |                      |                                                                                                               |


---

### YAML Tools

Several tools and libraries exist for working with YAML, validating it, and converting it to other formats.

| **Tool / Library**            | **Purpose**                                                    | **Usage / Example**                    |
| ----------------------------- | -------------------------------------------------------------- | -------------------------------------- |
| **yamllint**                  | Syntax checker for YAML files                                  | `yamllint config.yaml`                 |
| **yq**                        | Command-line YAML processor (like jq for JSON)                 | `yq '.app.version' config.yaml`        |
| **PyYAML (Python)**           | YAML parser for Python                                         | `import yaml` → `yaml.safe_load(file)` |
| **ruamel.yaml (Python)**      | Advanced YAML parser that preserves formatting                 | Used in CI/CD pipelines                |
| **js-yaml (Node.js)**         | YAML parser and dumper for JavaScript                          | `const yaml = require('js-yaml');`     |
| **Kubernetes Lens / Monokle** | GUI tools for managing and validating YAML-based K8s manifests | Useful for DevOps engineers            |
| **Datree**                    | Validates Kubernetes YAML against policies                     | Prevents config errors in CI/CD        |


---

✅ **Key Takeaway**:
YAML is a **human-friendly**, **data-centric configuration format** that simplifies the representation of structured data. It’s the **go-to choice** for modern DevOps workflows, automation tools, and application configuration files because of its readability, flexibility, and interoperability with JSON and other data types.





