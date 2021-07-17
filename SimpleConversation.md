# Create a SimpleConversation class

This command creates a class that extends SimpleConversation It includes two imports for the SimpleConversation and Prompt class.
It also includes the 'getFirstPrompt()' method. By convention, we add the word 'Conversation' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:<conversation|conv> <name>`

For example: `fo make:conv QuestConversation`

## Result
The result of the example above is:

```java
public class QuestConversation extends SimpleConversation {

    @Override
    protected Prompt getFirstPrompt() {
        return null;
    }


}
```