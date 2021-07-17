# Create a BlockTool class

This class creates a class that extends BlockTools. We import the necessary classes, include a private instance, a getter, and three standard methods. 

By convention, we add the word 'BlockTools' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:blocktool <name>`

For example: `fo make:blocktool ClaimTool`

## Result

```java
public class ClaimTool extends BlockTool {

    private static final Tool instance = new ClaimTool();

    // Optionally remove this with lombok's @Getter annotation
    public static Tool getInstance() {
	return instance;
    }
    
    @Override
    protected String getPrompt(ConversationContext conversationContext) {
        return null;
    }

    @Override
    protected void onBlockClick(Player player, ClickType clickType, Block block) {

    }

    @Override
    public ItemStack getItem() {
        return null;
    }

}
```