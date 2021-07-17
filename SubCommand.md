# Create a SubCommand class

This command creates a class that extends SimpleCommand, but serves as a sub-command for a command group. We import all the necessary classes, include a constructor, and the 'onCommand()' method.

By convention, we add the word 'Command' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:<subcommand|subcmd> <name> <subPackageName>`

For example: `fo make:subcmd HideCommand orion`

## Result

```java

public class HideCommand extends SimpleSubCommand {

    public HideCommand (final SimpleCommandGroup parent) {
        super(parent, "hide");
    }

    @Override
    protected void onCommand() {
        
    }
}
```

## Warning
This command expects two arguments. The second argument specifies the package for this sub-command. Should you omit this, or type an invalid package name, we fall back to the regular commands folder.