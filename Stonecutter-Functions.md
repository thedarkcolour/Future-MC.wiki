# Adding a recipe
Add valid output(s) to a given input.
```java
// mods.minecraftfuture.Stonecutter.addOutputs(IItemStack input, IItemStack... outputs);
mods.minecraftfuture.Stonecutter.addOutputs(<minecraft:stone>, <minecraft:glass>); // Adds glass as an option for cutting stone
```
# Removing a recipe
Remove a certain output from a given input.
```java
// mods.minecraftfuture.Stonecutter.removeOutputs(IItemStack input, IItemStack... outputs);
mods.minecraftfuture.Stonecutter.removeOutputs(<minecraft:stone>, <minecraft:stone_slab>); // Removes the option to cut stone into slabs
```
# Removing a valid input
Remove an input and all its outputs.
```java
// mods.minecraftfuture.Stonecutter.removeAllOutputsForInput(IItemStack input);
mods.minecraftfuture.Stonecutter.removeAllOutputsForInput(<minecraft:stone>); // Removes stone from being cuttable
```
# Clear default recipes
Call this before you add your own recipes if you would like to remove all the default recipes.
```java
mods.minecraftfuture.Stonecutter.clearRecipes();
```