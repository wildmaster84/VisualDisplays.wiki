- Spawns a BlockTerminal at x: 0, y: 109, z: 0 in world: world, facing NORTH.
- Since it requires having a full block, it will also set a BLACK_CONCRETE before spawning the BlockTerminal.
- Then, each time a player chats, it will print its name and their message on the BlockTerminal.

```java
public class VisualDisplaysTest extends JavaPlugin implements Listener {
	private BlockTerminal terminal;
	
	@Override
	public void onEnable() {
		Bukkit.getPluginManager().registerEvents(this, this);
		Bukkit.getScheduler().runTask(this, () -> {
			Location location = new Location(Bukkit.getWorld("world"), 0, 109, 0);
			Block block = location.getBlock();
			block.setType(Material.BLACK_CONCRETE);
			blockTerminal = VisualDisplayFactory.getInstance().createBlockTerminal(block, BlockFace.NORTH);
		});
	}

	@EventHandler
	public void onChat(AsyncPlayerChatEvent event){
		String name = event.getPlayer().getName();
		String message = event.getMessage();
		String to = name+": "+message;
		terminal.display(to);
	}
}
```