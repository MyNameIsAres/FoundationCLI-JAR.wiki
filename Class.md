# Create a (Player) Class (..class)

This command scaffolds a class that extends the (Player) Class from Project Orion. It imports all the necessary classes includes a constructor and four standard methods.

By convention, we add the word 'Class' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:class <name>`

For example:
`fo make:class Warrior`

## Result

```java
public class Warrior extends ClassBase {

    protected Warrior() {
        super("Warrior")
    }


    @Override
    protected boolean canUpgrade(final Player player, final PlayerCache cache, final int nextTier) {
	return false;
    }

    @Override
    protected void onUpgrade(final Player player, final int nextTier) {

    }
}
```

## Warning
We don't currently import the (Player) Class class. This is going to change in the next version!