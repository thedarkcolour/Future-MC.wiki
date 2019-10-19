# Adding a recipe
Add a recipe that can be cooked on the campfire.
```java
// mods.minecraftfuture.Campfire.addRecipe(IItemStack input, IItemStack output, int duration);
mods.minecraftfuture.Campfire.addRecipe(<minecraft:cobblestone>, <minecraft:stone>, 1200); // Adds cobblestone -> stone recipe that takes 60 seconds to complete.
```
# Removing a recipe
Removes a recipe for the given input.
```java
// mods.minecraftfuture.Campfire.removeRecipe(IItemStack stack);
mods.minecraftfuture.Campfire.removeRecipe(<minecraft:beef>); // Removes beef from being cooked on the campfire
```
# Clearing default recipes
Call this before you add your recipes to remove all the default recipes.
```java
mods.minecraftfuture.Campfire.clearRecipes();
```