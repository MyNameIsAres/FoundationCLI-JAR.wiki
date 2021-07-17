# Create a NPC class

This command scaffolds a class that extends the BossSkill class from Project Orion. It imports the necessary classes and includes a constructor and a standard method.

By convention, we add the word 'NPC' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make:npc <name>`

For example:
`fo make:npc JohnDoe`

## Result

```java
public class JohnDoeNPC extends NPCCitizen{

    public JohnDoeNPC() {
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
We don't currently import the NPC class. This is going to change in the next version! Please keep in mind that the Citizens library is required for an NPC to work properly.