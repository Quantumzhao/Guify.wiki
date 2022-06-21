 ## String

This component is an abstraction of any string typed fields in a command line program. 

Although it can also be inputs of other types such as booleans, integers and floats, and even argument lists, it is advised to use specialized components for them. 

### customDefault

The default value of this component. Note not to be confused with the default value of the underlying command. **This is supposed to be a custom value set by the user** to automatically fill in values. 

- Optional. Leave it empty if there is no need to specify any custom value. When the GUI is auto-generated, *Guify* will use this value to fill in the blanks. Users can always reset the modified values back to this custom default value. 

  Note if there is no custom default value and the user doesn’t supply any value, the field will be skipped upon unparsing (in order to use the underlying command’s default value)

