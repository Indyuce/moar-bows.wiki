## Getting the MoarBow instance from an item
Bows are registered in a map that can be manipulated using the `BowManager` class. `MoarBows.plugin.getBowManager().get(ItemStack)` will return the corresponding `MoarBow` instance if the given itemStack is a custom bow. You can thus also use `MoarBows.plugin.getBowManager().get(ItemStack) != null` to check if an item is a custom bow.\
\
The `BowManager` class also features a method to get the collection of all registered custom bows which is `BowManager#getBows()`.

## MoarBowShootEvent
You can listen to this event & cancel it to make players unable to use bows in certain conditions. Cancelling this event will **not** apply the bow cooldown nor effects. You can also make the player use a different bow using `MoarBowShootEvent#setBow(MoarBow)`\
**Example Use:**
```
@EventHandler
public void a(MoarBowShootEvent event) {
    Player player = event.getPlayer();

    // this will make the player unable to use any bow if he does 
    // not have enough energy i.e if he has less than 5 food.
    if (player.getFoodLevel() < 5) {
        event.setCancelled(true);

    // this will make the player consume 5 food whenever
    // he uses a custom bow.
    } else {
        player.setFoodLevel(player.getFoodLevel() - 5);
    }
}