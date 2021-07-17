# Create a SimpleCommand class

This command scaffolds a class that extends SimpleCommand. It also imports SimpleCommand, and inserts a standard constructor, and includes the `onCommand()` method. By convention, we add the word 'Command' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:<command|cmd> <name>`

For example:
`fo make:cmd BossCommand`

## Result

```java
public class BossCommand extends SimpleCommand {

    public BossCommand() {
        super("boss");
    }
    
    @Override
    protected void onCommand() {
        
    }

}
```
 