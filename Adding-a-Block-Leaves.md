# Setup for Other Modders

## Old Method (STILL WORKS)
**_To do this you HAVE to know how to use Block Tags._**

For now there is a really basic third party implementation, but im working on a better one.
_(Do not worry, this method of adding ant food will still work after the new one is released)_
The only thing that you have to do is add your block to one of the Block Tags that are contained in **"#ants:food/ant_food.json"**:

_(Please, use one of these and DO NOT add your blocks directly to this tag while using this method)_

### Vanilla Tags - Only food (no leaf)

> * "#minecraft:leaves": **If your block is in this tag: Ants will obtain the leaf from the block, without showing anything in their mouth.**
> * "#minecraft:saplings": **If your block is in this tag: Ants will obtain the leaf from the block, without showing anything in their mouth.**

### Vanilla Tags - Vanilla Leaves

If for some reason you want to use a vanilla leaf for your block, add it to one of these:

> * "#ants:food/vanilla/acacia_leaf_food": **Ants will have the Acacia Leaf in their mouth.**
> * "#ants:food/vanilla/azalea_leaf_food": **Ants will have the Azalea Leaf in their mouth.**
> * "#ants:food/vanilla/birch_leaf_food": **Ants will have the Birch Leaf in their mouth.**
> * "#ants:food/vanilla/dark_oak_leaf_food":** Ants will have the Dark Oak Leaf in their mouth.**
> * "#ants:food/vanilla/flowering_azalea_leaf_food": **Ants will have the Flowring Azalea Leaf in their mouth.**
> * "#ants:food/vanilla/jungle_leaf_food": **Ants will have the Jungle Leaf in their mouth.**
> * "#ants:food/vanilla/oak_leaf_food": **Ants will have the Oak Leaf in their mouth.**
> * "#ants:food/vanilla/spruce_leaf_food": **Ants will have the Spruce Leaf in their mouth.**

### Colored Leaves Tags - Colored Leaves

Colored Leaves! I know a lot of mods like to color their leaves. For now i added the colors of the Concrete (16 Colors):

> * "#ants:food/colored/oak_black_leaf_food": **The Oak Leaf, but its Black**
> * "#ants:food/colored/oak_blue_leaf_food": **The Oak Leaf, but its Blue**
> * "#ants:food/colored/oak_brown_leaf_food": **The Oak Leaf, but its Brown**
> * "#ants:food/colored/oak_cyan_leaf_food": **The Oak Leaf, but its Cyan**
> * "#ants:food/colored/oak_gray_leaf_food": **The Oak Leaf, but its Gray**
> * "#ants:food/colored/oak_green_leaf_food": **The Oak Leaf, but its Green**
> * "#ants:food/colored/oak_light_blue_leaf_food": **The Oak Leaf, but its Light Blue**
> * "#ants:food/colored/oak_light_gray_leaf_food": **The Oak Leaf, but its Light Gray**
> * "#ants:food/colored/oak_lime_leaf_food": **The Oak Leaf, but its Lime**
> * "#ants:food/colored/oak_magenta_leaf_food": **The Oak Leaf, but its Magenta**
> * "#ants:food/colored/oak_orange_leaf_food": **The Oak Leaf, but its Orange**
> * "#ants:food/colored/oak_pink_leaf_food": **The Oak Leaf, but its Pink**
> * "#ants:food/colored/oak_purple_leaf_food": **The Oak Leaf, but its Purple**
> * "#ants:food/colored/oak_red_leaf_food": **The Oak Leaf, but its Red**
> * "#ants:food/colored/oak_white_leaf_food": **The Oak Leaf, but its White**
> * "#ants:food/colored/oak_yellow_leaf_food": **The Oak Leaf, but its Yellow**

## New Method

**To find an example of how the texture should be look in the Code section of the Repository and find the **"assets/ants/textures/entity/leaves"** directory.**

Let's start. With this method of adding food you won't need to use my ugly ahh leaves, you can create your own!

Now, you still need to add your block to the **"#ants:food/ant_food.json"** Block Tag.

Once your block is in the tag the Ant is ready to search for your food, ants still dont have a texture assigned to your food block tho.

To do this you simply have to add your texture inside **"assets/ants/textures/entity/leaves"**

Here you are going to name your texture like this: (modid being the namespace of the block and path being the path of the block)

**"modid_path.png"**

EXAMPLE:

If you wanted to add a texture for the diamond block you would do:
**"minecraft_diamond_block.png"**
