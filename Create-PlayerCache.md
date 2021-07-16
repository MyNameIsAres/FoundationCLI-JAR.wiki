# Create a Cache class
We frequently use the PlayerCache class in Project Orion. It's a class to 'cache' (verb) different information about the player, programmatically. It's assumed you want to create a PlayerCache class. 

However, this can also be a different type of cache class, should you want to create one. To achieve that, you can simply remove or change the methods after the class is created.

## Command
The standard format of this command is: fo make:cache <name>

For example:
fo make:enchantment PlayerCache

## Result

```java
public class PlayerCache extends YamlSectionConfig {

    private static final Map<UUID,PlayerCache > cacheMap = new HashMap<>();

    private final UUID uuid;

    protected PlayerCache(final UUID uuid) {
        super(uuid.toString());

        this.uuid = uuid;

        loadConfiguration(NO_DEFAULT, "data.db");
    }

    @Override
    protected void onLoadFinish() {

    }

    public static PlayerCache getCache(final Player player) {
	return getCache(player.getUniqueId());
    }

   public static PlayerCache getCache(final UUID uuid) {
	PlayerCache cache = cacheMap.get(uuid);

	if (cache == null) {
		cache = new PlayerCache(uuid);
		cacheMap.put(uuid, cache);
	}

	return cache;
   }

}
```
