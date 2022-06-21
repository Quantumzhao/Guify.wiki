## YesNo

This component is an abstraction of flags/Boolean values. 

*Inherits: [`ComponentBase`](./ComponentBase.md)*

### group

Indicates which group this component belongs to. This attribute determines whether the auto-generated GUI control should be a check box or a radio button

- Optional. Leave it empty if this flag is independent of any other flags, i.e. it is best represented as a check box with no restrictions. 

  If the group has a meaningful name (i.e. not empty nor skipped), *Guify* will try to find other `YesNo` components associated with the same group name and convert them to a radio button group

### customDefault

The default value of this component. Note not to be confused with the default value of the underlying command. **This is supposed to be a custom value set by the user** to automatically fill in values. 

- Optional. Leave it empty if there is no need to specify any custom value. When the GUI is auto-generated, *Guify* will use this value to fill in the blanks. Users can always reset the modified values back to this custom default value. 

  Note if there is no custom default value and the user doesn’t supply any value, the field will be skipped upon unparsing (in order to use the underlying command’s default value)

- Type: `bool`

### isFlag

Indicates whether this component should be interpreted as a flag, 

> - If set to `true`, then it is a flag and will be unparsed as `... --<flag>`
> - If `false`, then it is `... –-<flag> [true|false]`

- Optional. Leave it empty for `true`
