# Create a Tool class

This class creates a class that extends Tool. We import the necessary classes, include a private instance, a getter, and two standard methods. 

By convention, we add the word 'Tool' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:tool <name>`

For example: `fo make:tool AdminTool`

## Result

```java
public class AdminToolextends Tool {

    private static final Tool instance = new AdminTool();

    // Optionally remove this with lombok's @Getter annotation
    public static Tool getInstance() {
	return instance;
    }

    @Override
    public ItemStack getItem() {
        return null;
    }

    @Override
    protected void onBlockClick(final PlayerInteractEvent playerInteractEvent) {

    }
}
```