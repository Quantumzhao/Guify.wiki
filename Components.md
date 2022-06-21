# Components

There are some components that you can use to represent command line options/flags. These are called components because they are not exact one-to-one correspondence to the controls that will be rendered. 

Here is a structure of the abstraction layers:

```
┌────────────────────┐
│ GUI Representation │
└────────────────────┘
          ⬆ Rendering & Data Binding
    ┌────────────┐
    │ Components │
    └────────────┘
          ⬆ Parsing
     ┌──────────┐
     │ XML File │
     └──────────┘
          ⬆ Conversion by User
┌─────────────────────┐
│ Command Line Syntax │
└─────────────────────┘
```

Most components are binded to a value which can be viewed as a field for some command line arguments. But there are 2 exceptions: 

- `infix`: not visible because it is for automation and joining different commands in a single execution
- `separator`: not part of the command line, but it is purely for visual so that it is easier to group components of similar functions

---

## ComponentBase

These are the attributes common to all components. 

### description

A brief description of the flags/values that this component represents. It can be any length, but better to be succinct. 

- Required. Otherwise the program will throw an exception upon parsing. 

### longName

The long name of the flag that this component represents. It should usually be in the form of `--[something]`.

> Of course if you are on Windows, the syntax would be like `/<something>`. 
>
> The program technically doesn’t care about whether the name follows a valid syntax. Upon unparsing, it will just merge these into a long string so this field could even be used as ~~an exploitation~~ clever way for unintended purposes

- Optional. If left empty, the program will assume this specific argument has no long names

### shortName

Same as long name. Just because *nix (and also Windows) has this shorthand. 

> Note: if both `shortName` and `longName` are left empty , then the compiled string will be like `... [value]`

### required

Indicates if a component is required to complete the command. 

- Optional. Leave it empty for *“Not Required”*
- Boolean. 
