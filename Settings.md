# Create a Settings command
This command simply scaffolds a class that extends 'SimpleSettings'. We only insert one method in by default.

## Command
The format of this command is: 
<br/>
`fo make:settings <name>`

For example:
<br/>
`fo make:settings PlayerSettings`

## Result
This example creates the following class

```java

public class PlayerSettings extends SimpleSettings {

    @Override
    protected int getConfigVersion() {
        return 0;
    }

}
```

