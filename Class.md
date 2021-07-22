# Create a (Player) Class (..class)

This command scaffolds a class that extends the (Player) Class from Project Orion. It imports all the necessary classes includes a constructor and four standard methods.

By convention, we add the word 'Class' as the prefix. If you omit this prefixfrom the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:class <name>`

For example:
`fo make:class Warrior`

## Result

```java
public class ClassWarrior extends ClassBase {

    protected ClassWarrior() {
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