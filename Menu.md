# Create a Menu class

This command creates a class that extends the Menu class from Foundation. We import the Menu and ItemStack class, include an empty constructor, and two standard methods. 

By convention, we add the word 'Menu' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:menu <name>`

For example: fo make:cmd QuestMenu

## Result
The result of this example is:

```java
public class QuestMenu extends Menu {

    public QuestMenu() {
        
    }

    @Override
    public ItemStack getItemAt(int slot) {
        return super.getItemAt(slot);
    }

    @Override
    protected String[] getInfo() {
        return super.getInfo();
    }

```
