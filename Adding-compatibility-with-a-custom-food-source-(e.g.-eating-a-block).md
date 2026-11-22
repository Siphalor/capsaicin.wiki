## Setup the optional dependency

First of, follow the [main README](https://github.com/Siphalor/capsaicin/blob/cross-version/README.md) for setting up the dependency.

This guide assumes that you want to keep the dependency optional, so declare the dependency on Capsaicin as either `modCompileOnly` or `compileOnly` (depending on your Minecraft version).

## Implementation

Since we want the dependency to be optional, create a class called `CapsaicinProxy`.
This is necessary because as an optional dependency Capsaicin's classes must not be called from your code directly.

In this class, we'll let Capsaicin modify your FoodProperties as it wants.

```java
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.food.FoodProperties;
import net.minecraft.world.level.block.state.BlockState;

import de.siphalor.capsaicin.api.food.DynamicFoodPropertiesAccess;

public class CapsaicinProxy {
  private CapsaicinProxy() {}

  public static FoodProperties modifyFoodProperties(FoodProperties foodProperties, LivingEntity eater, BlockState blockState) {
    return DynamicFoodPropertiesAccess.create()
      .withUser(eater)
      .withBlockState(blockState, de.siphalor.capsaicin.api.food.FoodProperties.from(foodProperties))
      .getModifiedFoodComponent();
  }
}
```

When having a custom food source, you'll have some point where you already have a call to `FoodData#eat(...)`.
This is the place we're gonna adapt:

```java
FoodProperties foodProperties = new FoodProperties(2, 0.5F, false); // your values
if (FabricLoader.getInstance().isModLoaded("capsaicin")) {
  foodProperties = CapsaicinProxy.modifyFoodProperties(foodProperties, player, blockState);
}
player.getFoodData().eat(foodProperties);
```