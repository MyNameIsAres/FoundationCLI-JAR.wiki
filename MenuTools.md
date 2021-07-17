# Create a MenuQuantifiable class

This command creates a class that extends MenuTools. We import the MenuTools class, include a constructor, and two standard methods.

By convention, we add the word 'Menu' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:<menutools|menut> <name>`

For example: `fo make:menut ClaimToolsMenu`

## Result
The result of this example is:

```java
public class ClaimToolsMenu extends MenuTools {

    public ClaimToolsMenu() {
     
    }

    @Override
    protected Object[] compileTools() {
        return new Object[0];
    } 

    @Override
    protected String[] getInfo() {
        return super.getInfo();
    }
}
```

