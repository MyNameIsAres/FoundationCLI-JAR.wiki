# Create a Quest class

This command scaffolds a class that extends the Questclass from Project Orion. It imports all the necessary classes includes a constructor and four standard methods.

By convention, we add the word 'Quest' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:quest <name>`

For example:
`fo make:quest CollectItemsQuest `

## Result

```java
public class CollectItemsQuest  extends Quest {

    protected CollectItemsQuest() {
        super("collectitems");
    }

    @Override
    public Quest getNext(final ClassBase classBase) {
        return null;
    }

    @Override
    public CompMaterial getIcon {
        return CompMaterial.BEACON;
    }

    @Override
    public String[] getMenuLore() {
	return new String[] {
		""
	};
    }

    @Override
    public String getCompletion(final Player player, final Object completionData) {
	return "";
    }
}
```

## Warning
We don't currently import the Quest class. This is going to change in the next version!