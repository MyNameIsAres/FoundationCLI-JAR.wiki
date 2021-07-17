# Create a MenuQuantifiable class

This command creates a class that extends Menu, but imports MenuQuantifiable. We import the necessary classes, include a constructor that accepts an Iterable, and four standard methods.

By convention, we add the word 'Menu' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:<menuquantifiable|menuq> <name>`

For example: `fo make:menuq ElytraSpeedMenu`

## Result
The result of this example is:

```java
public class ElytraSpeedMenu extends Menu implements MenuQuantitable {

    public ElytraSpeedMenu() {
     
    }

    // Can be replaced with @Getter Lombok annotation
    @Override
    public MenuQuantity getQuantity() {
        return null;
    }

    // Can be replaced with @Setter Lombok annotation
    @Override
    public void setQuantity(MenuQuantity menuQuantity) {

    }

    @Override
    public ItemStack getItemAt(int slot) {
        return super.getItemAt(slot);
    }

    @Override
    protected String[] getInfo() {
        return super.getInfo();
    }
}
```

