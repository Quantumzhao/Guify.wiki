## Number

This is the component for entering a number, whether it to be an integer or a float number. 

### customDefault

The default value of this component. Note not to be confused with the default value of the underlying command. **This is supposed to be a custom value set by the user** to automatically fill in values. 

- Optional. Leave it empty if there is no need to specify any custom value. When the GUI is auto-generated, *Guify* will use this value to fill in the blanks. Users can always reset the modified values back to this custom default value. 

  Note if there is no custom default value and the user doesn’t supply any value, the field will be skipped upon unparsing (in order to use the underlying command’s default value)

- Type: `float`

### max

The maximum value

- Optional. By default it is `float.MaxValue`
- Type: `float`

### min

The minimum value

- Optional. By default it is `float.MinValue`
- Type: `float`
