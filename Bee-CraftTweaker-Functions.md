Add or remove valid flowers for pollination.

# Allowing a flower
Allows a bee to search for and collect pollen from this flower. It can even be blocks that aren't flowers, like Cake.
```java
// mods.minecraftfuture.Bee.addFlower(IBlock flower);
mods.minecraftfuture.Bee.addFlower(<minecraft:cake>); // Allows Bees to collect pollen from Cakes.
```

# Disallowing a flower
Prevents the bee from searching and collecting pollen from this flower.
```java
// mods.minecraftfuture.Bee.removeFlower(IBlock flower);
mods.minecraftfuture.Bee.removeFlower(<minecraft:red_flower>); // Prevents bees from collecting pollen from Poppies.
```

# Clearing defaults
If you want to overhaul the flowers that a bee can pollinate, use this function before you add your own recipes.
```java
mods.minecraftfuture.Bee.clearValidFlowers();
```