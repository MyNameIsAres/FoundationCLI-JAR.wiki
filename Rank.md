# Create a Rank class

This command scaffolds a class that extends the Rank class from Project Orion. It imports all the necessary classes includes a constructor and two standard methods.

By convention, we add the word 'Rank' as the prefix. If you omit this prefix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:rank <name>`

For example:
`fo make:rank Builder`

## Result

```java
public class RankBuilder extends Rank {

    protected RankBuilder Builder() {
        super("builder", ChatColor.GREEN);
    } 

    @Override
    protected boolean canUpgrade(final Player player, final PlayerCache cache, final Rank rank) {
        return false;
    }

    @Override
    public Rank getNext() {
        return null;
    }
    
}
```

## Warning
We don't currently import the Rank class. This is going to change in the next version!