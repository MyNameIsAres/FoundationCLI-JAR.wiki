# Create a MenuPagged class

This command creates a class that extends MenuPagged. We import the necessary classes, include a constructor that accepts an Iterable, and three standard methods.

By convention, we add the word 'MenuPagged' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:<menupagged|menup> <name>`

For example: `fo make:menup QuestsAvailable`

## Result
The result of this example is:

```java
public class QuestsAvailable extends MenuPagged {

   public QuestsAvailable(Iterable<T> pages) {
        super(pages);
    }

    @Override
    protected ItemStack convertToItemStack(T t) {
        return null;
    }

    @Override
    protected void onPageClick(Player player, T t, ClickType clickType) {

    }

    @Override
    protected String[] getInfo() {
        return super.getInfo();
    }
}
```

## Warning
We currently don't accept a Type parameter. This has to be inserted manually by the developer.
