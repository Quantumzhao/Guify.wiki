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