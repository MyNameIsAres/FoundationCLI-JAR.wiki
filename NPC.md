# Create a NPC class

This command scaffolds a class that extends the BossSkill class from Project Orion. It imports the necessary classes and includes a constructor and a standard method.

By convention, we add the word 'NPC' as the prefix. If you omit this prefixfrom the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:npc <name>`

For example:
`fo make:npc JohnDoe`

## Result

```java
public class NPCJohnDoe extends NPCCitizen{

    public NPCJohnDoe() {
        super("JohnDoe", EntityType.VILLAGER);
    }

    @Override
    protected void onNPCSpawn(final Location location, final LivingEntity entity) {
       Valid.checkBoolean(entity instanceof Villager, "NPC must be Villager but got " + entity.getClass().getSimpleName());

	if (HookManager.isCitizensLoaded()) {
		CitizensHook.applyNavigation(this, entity);
        }
     }
}
```

## Warning
We don't import the Citizens(hook) class. lease keep in mind that the Citizens library is required for an NPC to work properly.