# Adding a recipe
Add a recipe.
```java
// mods.futuremc.Stonecutter.addOutput(IItemStack input, IItemStack outputs);
mods.futuremc.Stonecutter.addOutput(<minecraft:stone>, <minecraft:furnace>); // Adds glass as an option for cutting stone
```
Shortcut function to add multiple recipes for each output.
```java
// mods.futuremc.Stonecutter.addOutputs(IItemStack input, IItemStack... outputs);
mods.futuremc.Stonecutter.addOutputs(<minecraft:stone>, <minecraft:glass>, <minecraft:sandstone>); // Adds glass as an option for cutting stone
```
# Removing a recipe
Remove a certain output from a given input.
```java
// mods.futuremc.Stonecutter.removeOutputs(IItemStack input, IItemStack... outputs);
mods.futuremc.Stonecutter.removeOutputs(<minecraft:stone>, <minecraft:stone_slab>); // Removes the option to cut stone into slabs
```
# Removing a valid input
Remove an input and all its outputs.
```java
// mods.futuremc.Stonecutter.removeAllOutputsForInput(IItemStack input);
mods.futuremc.Stonecutter.removeAllOutputsForInput(<minecraft:stone>); // Removes stone from being cuttable
```
# Clear default recipes
Call this before you add your own recipes if you would like to remove all the default recipes.
```java
mods.futuremc.Stonecutter.clearRecipes();
```