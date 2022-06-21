## PickValue

This is basically a dropbox that supports a collection of distinct values. 

It is best suited for enum-like arguments, for example `–-mode 0`

### customDefault

The default value of this component. Note not to be confused with the default value of the underlying command. **This is supposed to be a custom value set by the user** to automatically fill in values. 

- Optional. Leave it empty if there is no need to specify any custom value. When the GUI is auto-generated, *Guify* will use this value to fill in the blanks. Users can always reset the modified values back to this custom default value. 

  Note if there is no custom default value and the user doesn’t supply any value, the field will be skipped upon unparsing (in order to use the underlying command’s default value), and the corresponding `ListBox` control will not have anything preselected. 

  If it is set to anything that is not listed in candidates (except for empty string), it will throw an error. 

- Type: `string`

