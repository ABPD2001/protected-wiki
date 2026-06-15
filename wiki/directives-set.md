# Directive set

_Directives_ are special instructions used to communicate directly with the **Assembler**. Unlike standard operational instructions, directives are used to control how the application assembles the code and manages the build process.

> _Note:_ Current Status: The set of available directives in **Gama-X** is currently limited. Many advanced features are still under active development and will be expanded in future releases.

## Quick menu

- **[Quick menu](#quick-menu)**

- **[The Build Process: Linker & Assembler](#the-build-process-linker--assembler)**
  - **[The Build Process: Linker & Assembler](#the-build-process-linker--assembler)**
  - **[The Linker](#1-the-linker)**
  - **[The Assembler](#2-the-assembler)**
  - **[Project Workflow](#project-workflow)**
- **[Directives table](#directives-table)**
  - **[Macro Instruction Definition](#macro-instruction-definition)**
    - **[`.module`](#module)**
- **[Next step](#next-step)**
- **[Author](#author)**

## The Build Process: Linker & Assembler

Compiling a complete program, especially for large-scale projects, requires two essential components: the Linker and the Assembler.

### 1. The Linker

The Linker is responsible for **managing libraries**, **resolving dependencies**, and **merging** multiple source files and modules into a single, unified file.

### 2. The Assembler

The Assembler takes that single unified file and processes it to generate the final executable output.

### Project Workflow

In a typical large-scale project, the workflow follows these steps:

1. **Linking Phase:** The Linker bundles all external libraries and project files into one consolidated source.

2. **Assembly Phase:** The Assembler converts this consolidated source into a processable, executable program.

## Directives table

there is directives table:

| Directive  | Syntax                       | Description                                                                                                                                                    | Limit                                                                                        |
| :--------- | :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- |
| `.main`    | `.main <label>`              | Used to specify the program's execution starting point.                                                                                                        | only _labels_ are accepted.                                                                  |
| `.module`  | `.module`                    | Used to declare this is a dependent code snippet, or in other words, it doesnt have main point to start. point.                                                | no limitation, just for more reliability dont call it more than once.                        |
| `.replace` | `.replace <name> <value>`    | Used to replace a name (_macro_) with a specific value throughout the code.                                                                                    | no limitation, anything accepted but space betwen _directive_ and _arguments_ are sensetive. |
| `.include` | `.include "<path>"`          | It links a code snippet from another file into the program during compilation.                                                                                 | path must be a valid file.                                                                   |
| `.import`  | `.import <library>`          | imports a library from specefied user interface defined repository, then links it to application at compile time.                                              | library must be a valid library based on specefied repository.                               |
| `.argular` | `.argular "<path>"`          | Read a argument-based input file and parse it. It is used together with its corresponding instruction `argint` to read argument values from a file.            | the path must be a valid argument based file.                                                |
| `.extern`  | `.extern "<path>" <name>`    | Read contents of a input file. It is used together with its corresponding instruction `exint` to read numeric value of file (by using its name).               | the path must be a numeric-value based file and name must be unique.                         |
| `.define`  | `.define <name> <agruments>` | Used to define new custom instruction based on macro, this feature is explained more at [Macro Instruction Definition](#macro-instruction-definition) section. | nothing to explain here.                                                                     |
| `.enddef`  | `.enddef`                    | Used to signal end of definition of macro instruction.                                                                                                         | just call it once.                                                                           |
| `.break`   | `.break`                     | Used to signal the end of directives processing without any further processing.                                                                                | no limitaion, just its better to not call it more than once.                                 |
| `.end`     | `.end`                       | Used to signal the end of directives but implements some features like macro instruction definition.                                                           | no limitation, just its better to not call it more than once.                                |

```armasm
@ Examples

.replace test1 #1234
@ replace every "test1" word to "#1234".

.import "mylib"
@ imports library 'mylib' at compile time.

.include "./my-file.s"
@ includes './my-file.s' file content at compile time.

.extern "./extern-file.txt" extern1
@ reads './extern-file.txt' file content as a numeric file, its usable by 'extern1' name and 'exint' instruction.

.argint "./arg-file.txt"
@ reads './arg-file.txt' file content and parse it to argument based values, its usable with 'argint' instruction.

.main _start
@ set start point to "_start" label.

.break
@ end of directive instructions (no directive after this instruction allowed, also not any features are gonna implemented).

.end
@ end of directive instructions (no directive after this instruction allowed, also some features are gonna implemented).

_start:
  @ body of label.
```

### Macro Instruction Definition

there is a important feature for implementing new custom instruction, this is known as _macro instruction_ or _pre-defined instruction_ implemention, achieving this feature is possible with `.define` directive:

```armasm
.define <name> <argument>:<type>=<default value>
add $<argument>,$<argument>,#1
transpile
.enddef
```

- `<name>`: name of custom instruction to define.
- `<argument>`: name of argument in definition, to use the argument inside of definition, must be called it with `$` prefix, like (`$myarg` or `$<argument>` and ...).
- `<type>`: type of argument, there is three possible type:
  - `val`: numbers or registers.
  - `txt`: only strings (like `"text"` or `"this is a string"`), most of time, this type is used to detemine which functionality to use instead to being used as a value.
  - `<v1>|<v2>|...`: this type, only allows value where includes this list. for example, `0|1|"test"` only allow to `0` or `1` or `"test"` values to pass.
    > _Important:_ its not allowed to use this kind of types `val|txt` or `test1|test2|test4`, items must be a _string_ or _number_.

- `<default value>`: default value of argument, this is not required but if you want to declare your argument as partial argument, then it is required.
  > _Important:_ setting default value for an argument, makes it partial instead of required.

Example:

```armasm
.define test1 x:val,y:txt="TEST"
cmptxt $y,"TEST"
mov.eq $x,#0
mov.ne $x,#1
transpile
.enddef
.main _start
.end

_start:
  @ ...
  test1 #2
  @ or
  test1 #2,"TEST"
  @ or
  test1 r0
```

_Important:_ its better to know [`cmptxt`]() instruction funcationality if youre gonna use `.define` directive.

---

## Next step

check [wiki/instruction-set](https://github.com/ABPD2001/gama-x/blob/main/wiki/instruction-set.md) for instruction set.

## Author

by ABPD2001 (_Abolfazl Pouretemadi_)
