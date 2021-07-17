# Create a Rocket class

This class creates a class that extends Rocket. We import the necessary classes, include a private instance, a getter, a constructor, and the 'getItem' method. 

By convention, we add the word 'Rocket' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:rocket <name>`

For example: `fo make:rocket CelebrationRocket`

## Result

```java
public class CelebrationRocket extends BlockTool {

    private static final Tool instance = new CelebrationRocket();

    // Optionally remove this with lombok's @Getter annotation
    public static Tool getInstance() {
	return instance;
    }
    
   protected RocketTest(Class<? extends Projectile> projectile) {
         super(projectile);
     }

     @Override
     public ItemStack getItem() {
         return null;
     }

}
```