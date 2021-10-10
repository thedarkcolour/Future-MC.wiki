# Composter
Modify the list of valid items for the composter. Here is the [default list of valid items](https://minecraft.gamepedia.com/Composter#Composting) with their chances of success.

# Adding Valid Items

Adds the item (metadata sensitive) to the list of valid items for the composter with a given chance of success.
You can also use IOreDictEntry instead of IItemStack

```java
// mods.futuremc.Composter.addValidItem(IItemStack item, int chance);
mods.futuremc.Composter.addValidItem(<minecraft:stick>, 20);
```

# Removing Valid Items

Removes the item (metadata sensitive) from the list of valid items for the composter.

```java
// mods.futuremc.Composter.removeValidItem(IItemStack item);
mods.futuremc.Composter.removeValidItem(<minecraft:potato>);
```

# Changing the Chance of an Item

Changes the chance of success for a valid item (metadata sensitive) for the composter.

```java
// mods.futuremc.Composter.replaceValidItemChance(IItemStack item, int newChance);
mods.futuremc.Composter.replaceValidItemChance(<minecraft:potato>, 100);
```

# Clearing valid items

Call this before you add your recipes to remove all the default valid items.
```java
mods.futuremc.Campfire.clearValidItems();
```