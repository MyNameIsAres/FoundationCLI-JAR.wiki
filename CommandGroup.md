# Create a CommandGroup class

This command has two approaches. In either approach, however, we create a package and insert a class that serves as the 'parent' of the command group.

## Command approach 1
The command format is: `fo make:<commandgroup|cmdgroup> <name>`

For example:
`fo make:cmdgroup Player` or `fo make:cmdgroup PlayerCommandGroup`

### Result of approach 1
This creates a package called 'player' in your command folder, and also includes a 'PlayerCommandGroup' class:

```java
public class PlayerCommandGroup extends SimpleCommandGroup {

	protected void registerSubcommands() {
		
	}
}

```

## Command approach 2
By convention, we take the first argument and use it to create both the command group package name and parent class. In this approach, you can specify a different name for the package.

The command format is: `fo make:<commandgroup|cmdgroup> <name> <subpackageName>`

For example:
`fo make:cmdgroup Players Users`

### Result of approach 2
This creates a package called 'users' in your command folder, and also includes a 'PlayerCommandGroup' class:

```java
public class PlayerCommandGroup extends SimpleCommandGroup {

	protected void registerSubcommands() {
		
	}
}

```




