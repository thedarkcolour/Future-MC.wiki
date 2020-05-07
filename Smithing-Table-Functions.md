Add recipes to the smithing table.

The import for 1.12 is NOT IMPLEMENTED.

The import for 1.15 is
```
import futuremc.crafttweaker.SmithingTable;
```

# Adding a Recipe
Adds a recipe to the smithing table.
Parameters:

name: String - The name of the recipe to add (ex. "netherite_pickaxe_from_smithing")

result: IItemStack - The resulting upgrade of the input (ex. Netherite Pickaxe)

input: IIngredient - The item to be upgraded (ex. Diamond Pickaxe)

material: IIngredient - The material to upgrade the input with (ex. Netherite Ingot)

materialCost: int - The amount of material needed to ugprade the item (ex. 1)
```
import futuremc.crafttweaker.SmithingTable;

SmithingTable.addRecipe("netherite_pickaxe_from_smithing", <item:futuremc:netherite_pickaxe>, <item:minecraft:diamond_pickaxe>, <item:futuremc:netherite_ingot>, 1);
```

# Removing a Recipe
NOT IMPLEMENTED.

# Clearing defaults
NOT IMPLEMENTED.