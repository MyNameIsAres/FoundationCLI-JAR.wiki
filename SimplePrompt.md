# Create a SimplePrompt class

This command creates a class that extends SimplePrompt. We import the ConversationContext and Simple prompt classes. We also import four standard methods, typically found in a SimplePrompt class. 

By convention, we add the word 'Prompt' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:prompt <name>`

For example: `fo make:prompt QuestPrompt`

## Result
```java
public class QuestPrompt extends SimplePrompt {

   @Override
    protected String getPrompt(ConversationContext conversationContext) {
        return null;
    }

   @Override
    protected boolean isInputValid(final ConversationContext context, final String input) {
	return false;
    }

   @Override
   protected String getFailedValidationText(final ConversationContext context, final String invalidInput) {
	return "";
   }

   @Nullable
   @Override
   protected Prompt acceptValidatedInput(@NotNull ConversationContext context, @NotNull String input) {
       return null;
   }
}
```