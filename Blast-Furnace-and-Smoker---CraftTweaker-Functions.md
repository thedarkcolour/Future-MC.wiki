Add and remove recipes for the Blast Furnace and Smoker.
If you want to change the output for a specific item like sand, you can remove its recipe and then add a new one.

# Adding a recipe
```java
// mods.futuremc.Smoker.addRecipe(IItemStack input, IItemStack output);
mods.futuremc.Smoker.addRecipe(<minecraft:pumpkin>, <minecraft:seeds>); // Pumpkin -> Seeds
```
```java
// mods.futuremc.BlastFurnace.addRecipe(IItemStack input, IItemStack output);
mods.futuremc.BlastFurnace.addRecipe(<minecraft:cobblestone>, <futuremc>); // Cobblestone -> Smooth Stone
```

# Removing a recipe
**You must disable FutureMC config options "Smoker copies furnace recipes"
and "Blast Furnace copies furnace recipes" in order to use these functions.**
```java
// mods.futuremc.Smoker.removeRecipe(IItemStack input);
mods.futuremc.Smoker.removeRecipe(<minecraft:beef>); // Removes the recipe for cooking steak
```
```java
// mods.futuremc.BlastFurnace.removeRecipe(IItemStack input);
mods.futuremc.BlastFurnace.removeRecipe(<minecraft:diamond_ore>); // Removes the recipe for smelting diamonds
```