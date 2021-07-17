# Create a Boss class

This command scaffolds a class that extends the Boss class from Project Orion. It imports the necessary classes and includes a protected constructor based on the standards from Project Orion.

By convention, we add the word 'Class' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:boss <name>`

For example:
`fo make:boss ZombieKing`

## Result

```java
public class ZombieKing extends Boss {

    protected ZombieKing() {
        super("ZombieKing", EntityType.SKELETON);

        setCustomName("ZombieKing");
        setHealth(10.0);
    }

}
```

## Warning
We don't currently import the Boss class. This is going to change in the next version! We also currently have an incorrect postfix/prefix set. This is also to be fixed in a future update.