## Getting the MoarBow instance from an item
Use `MoarBow.get(ItemStack)` to get the `MoarBow` instance corresponding to the bow given as argument if the item is a custom bow. Since it returns a null value if the bow is not a custom bow, you can use `MoarBow.get(ItemStack) != null` to check if an item is a custom bow.\
\
This method also detects custom bows from MMOItems to which you gave a custom bow effect from MoarBows. To avoid detecting MMOItems bows, use `MoarBow.getFromDisplayName(ItemStack)`. This method will only scan the bow display name and not its NBTTags in which the data from MMOItems is saved.\
\
\
Additionally, you can use methods from the `MoarBows` class like `MoarBows.getBows()` to get all the currently registered bow instances.