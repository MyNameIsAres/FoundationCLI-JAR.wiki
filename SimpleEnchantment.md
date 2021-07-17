# Create a SimpleEnchantment class

This command scaffolds a class that extends 'SimpleEnchantment'. We create a private instance of the enchantment, a constructor, and one of the methods to select what type of item can receive this enchantment. By convention, we add the word 'Enchantment' as the postfix. If you omit it from the command argument, we add it for you.

## Command 

The standard format of this command is: `fo make:<enchantment|ec> <name>`

For example: 
<br/>
`fo make:enchantment MyCustomEnchantment` or `fo make:ec MyCustomEnchantment`

## Result
This example creates the following class

```java

public class MyCustomEnchantment extends SimpleEnchantment {

    // Add a @Getter with Lombok!
    private static final Enchantment intance = new MyCustomEnchantment();

    private MyCustomEnchantment() {
        super("", 0);
    }

    @Override
    public SimpleEnchantmentTarget getCustomItemTarget() {
        return SimpleEnchantmentTarget.ARMOR_TORSO;
    }

}
````