# Create an event listener

There are two methods to create an event listener. The first approach imports the Listener interface and EventHandler annotation for the developer. The second approach is to pass in an argument as the second parameter. This scaffolds a listener method for you, with basic starting code included.

This command creates a class with "Listener" attached as the postfix as per common conventions. If you choose to omit the word 'Listener', it will be added to the class name for you.

## Approach 1: A standard Listener
This approach expects a name as its only argument. The standard format is: `fo make:listener <name>`

The command can be written as:
<br/>
`fo make:listener PlayerListener` or `fo make:listener Player` 

Both create a PlayerListener class with the Listener interface and Eventhandler annotation, respectively. 

## Approach 2: Scaffold a specific Listener
The second approach expects a second argument to be passed in. This second argument is a pre-defined string. Each string corresponds to a method to scaffold a Listener for you.

FoundationCLI currently has 20 pre-defined event listeners. All these listeners are commonly used in Project Orion and are commonly found in other Minecraft Java plugin projects.

The format for this command is: `fo make:listener <name> <eventType>`

The command can be written as:
<br/>
`fo make:listener PlayerListener join` or `fo make:listener Player join` 

This creates a PlayerListener class with a PlayerJoinEvent listener:

```java
  @EventHandler
  public void onPlayerJoin(final PlayerJoinEvent event) {
	final Player player = event.getPlayer();

  } 
```

## A list of supported Listeners

### Player Events
| Event Listener              | Command Argument |
| -------------               | -------------    |
| PlayerJoinEvent             | join             |
| PlayerQuitEvent             | quit             |
| PlayerDeathEvent            | pdeath           |
| PlayerInteractEvent         | pinteract        |
| PlayerInteractEntityEvent   | interacte        |
| PlayerInteractAtEntityEvent | interactae       |
| AsyncPlayerChatEvent        | chat             |

### Entity Events
| Event Listener              | Command Argument |
| -------------               | -------------    |
| EntitySpawnEvent            | espawn           |
| EntitySpawnerSpawnEvent     | spawner          |
| EntityInteractEvent         | einteract        |
| EntityDeathEvent            | edeath           |
| EntityDamageEvent           | edamage          |
| EntityDamageByEntity        | edamagebe        |

### Block Events
| Event Listener              | Command Argument |
| -------------               | -------------    |
| BlockBreakEvent             | bbreak           | 
| BlockPlaceEvent             | bplace           |

### Inventory Events
| Event Listener              | Command Argument |
| -------------               | -------------    |
| InventoryClickEvent         | iclick           | 
| InventoryOpenEvent          | iopen            |
| InventoryCloseEvent         | iclose           |

### Projectile Events
| Event Listener              | Command Argument |
| -------------               | -------------    |
| ProjectileHitEvent          | projhit          | 
| ProjectileLaunchEvent       | projlaunch       |







