To register a new bow, you'll need to create a new class which extends the `MoarBow` class and register it while the plugin is **loading**. You will also need to set MoarBows as a plugin dependency to make sure MoarBows loads first.\
\
Here is the class template:
```
public class New_Bow extends MoarBow {
	public New_Bow() {
		super("YOUR_BOW_ID", "Your Bow Name", new String[] { "This is your bow lore.", "Add as many lines as you wish." }, 0, 10, "explosion_normal", new String[] { "TNT,TNT,TNT", "TNT,BOW,TNT", "TNT,TNT,TNT" });

		addModifier("modifier-name", 8);
	}
	@Override
	public boolean shoot(EntityShootBowEvent event, Arrow arrow, Player shooter, ItemStack item) {
		// TODO
		return true;
	}

	@Override
	public void hit(EntityDamageByEntityEvent event, Arrow arrow, Entity hit, Player shooter) {
		// TODO
	}

	@Override
	public void land(Player shooter, Arrow arrow) {
		// TODO
	}
}
```
\
Using the main MoarBow constructor, you'll be defined your bow. The first argument is the Bow ID. This is the string you'll be using to get your bow using `/mb get <bow>`. The two **double** arguments are the bow durability and cooldown respectively. You can use the bow durability to give your custom bows different custom textures using the "Texture by durability" technique.\
\
The second to last argument is the bow particle effect. The last argument is its string-formatted crafting recipe.
\
\
**shoot(EntityShootBowEvent event, Arrow arrow, Player shooter, ItemStack item)** will be called whenever the player uses the bow and shoots an arrow.
* **event** returns the corresponding event
* **arrow** returns the arrow shot
* **shooter** return the player who just used the bow
* **item** returns the bow itemStack

**hit(EntityDamageByEntityEvent event, Arrow arrow, Entity hit, Player shooter)** will be called whenever the arrow actually hits an entity.
* **event** returns the corresponding event
* **arrow** returns the arrow
* **hit** returns the hit entity
* **shooter** returns the player who shot the arrow

**land(Player shooter, Arrow arrow)** will be called when the arrow lands on the ground, without hitting any entity.
* **arrow** returns the arrow
* **shooter** returns the player who sent the arrow

The `shoot` method returns a boolean. If you set it to **true**, the arrow will be sent as normal. If you set it to **false**, the arrow will **not** receive any custom effect and will be removed, the event will be cancelled.\
\
\
Registering the bow is trivial: create a new instance of the class you just wrote and use the `register` method. **Important:** don't forget to do that in the `onLoad` of your plugin.
```
public void onLoad() {
	MoarBows.getBowManager().register(new New_Bow());
}
```

There you go, now head to plugin.yml and make sure your plugin has MoarBows as (soft) dependency so it loads after MoarBows. You should be good to go. The bow you created now behaves as a default bow: this means you can edit its values in the bows.yml config file once it's registered.