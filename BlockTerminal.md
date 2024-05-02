- Spawns a BlockTerminal at x: 0, y: 109, z: 0 in world: world, facing NORTH.
- Since it requires having a full block, it will also set a BLACK_CONCRETE before spawning the BlockTerminal.
- Then, each time a player chats, it will print its name and their message on the BlockTerminal.
- When the server shuts down, it sets the block to AIR and removes all entities related to BlockTerminal (this is not needed in this case since such entities are not persistent by default).

```java
public class VisualDisplaysTest extends JavaPlugin implements Listener {
	private BlockTerminal terminal;
	private Block block;
	
	@Override
	public void onEnable() {
		Bukkit.getPluginManager().registerEvents(this, this);
		Bukkit.getScheduler().runTask(this, () -> {
			Location location = new Location(Bukkit.getWorld("world"), 0, 109, 0);
			block = location.getBlock();
			block.setType(Material.BLACK_CONCRETE);
			blockTerminal = VisualDisplayFactory.getInstance().createBlockTerminal(block, BlockFace.NORTH);
		});
	}

	@Override
	public void onDisable() {
		block.setType(Material.AIR);
		blockTerminal.remove(); // not needed since BlockTerminal entities are not persistent by default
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