 # Create a SimpleFlatDatabase class

We currently only support the SimpleFlatDatabase. To my knowledge, this is the more frequently used database option from Foundation. In the future, more database options are to be supported in a different Git Bash Command package.

We include two standard methods: `onLoad()` and `onSave()`. We extend the SimpleFlatDatabase class, and import SimpleFlatDatabase, as well as the SerializedMap class. We add the 'Database' postfix as per conventions. If you choose to omit this, it's automatically inserted for you.

# Command 
The standard format of this command has two arguments: `fo make:<flatdatabase|flatdb> <name> <type>`

SimpleFlatDatabase class expects a given type. For reference, please refer to the video in Project Orion for details:
https://mineacademy.org/lessons/project-orion/5967/

For example:
`fo make:flatdatabase PlayerDatabase PlayerCache` or `fo make:flatdb PlayerDatabase PlayerCache`

## Result

This example creates the following class

```java
public class PlayerDatabase extends SimpleFlatDatabase<PlayerCache> {

    @Override
    protected void onLoad(SerializedMap serializedMap, PlayerCache playercache) {

    }

    @Override
    protected SerializedMap onSave(PlayerCache playercache) {
        return null;
    }
}
```




## Warning:
We cannot automatically import the Type you insert in the second argument. This has to be done manually by the developer. It also lacks camel case support. This may be updated in a future version, but is not expected to be an immediate feature anytime soon.