## Infix

This is a special component for automation. Because components will be compiled to a single command and then executed, so it is possible to utilize this feature by joining fields with special strings. 

For example, 

```shell
ls [arg1] | grep [arg2]
```

can be described as 

```xml
<root command="ls">
	<selectFolder description="..." />
	<infix code="| grep" />
	<string description="..." />
</root>
```

### code

The command segment for automation

- Required
