## Getting the MoarBow instance from an item
Bows are registered in a map that can be manipulated using the `BowManager` class. `MoarBows.getBowManager().get(ItemStack)` will return the corresponding `MoarBow` instance if the given itemStack is a custom bow. You can thus also use `MoarBows.getBowManager().get(ItemStack) != null` to check if an item is a custom bow.\
\
This method also detects custom bows from MMOItems to which you gave a custom bow effect from MoarBows. To avoid detecting MMOItems bows, use `MoarBows.getBowManager().getFromName(ItemStack)`. This method will only scan the bow display name and not its NBTTags in which the data from MMOItems is saved.\
\
\
The `BowManager` class also features a method to get the collection of all registered custom bows which `BowManager#getBows()`.