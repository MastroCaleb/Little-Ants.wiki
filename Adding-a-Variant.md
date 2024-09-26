# Adding your Variant

Here we are going to go over every passage needed to add a new Ant Variant!

First of all, we need to create the variant.
In a class of your choice, write this code with the following parameters:

-String namespace: Your Mod's id (modid)

-String path: The name of your variant (Please write it lower case)

-TagKey<Biome> spawnBiomeTag: This is where the variant would spawn (It does NOT create a new type of Bush, it's only for the Spawn Egg)
 You can use your own biome tags or the vanilla ones from "BiomeTags"

-Rarity rarity: This is the rarity of the Ant. This is used only to change the spawn chance while breeding from other variants (Higher rarities easily make high rarity variants) and to change the rarity of the Bottle Item (purely cosmetic).
```java
//THE VALUES IN HERE ARE ONLY A PLACEHOLDER!!
public static final AntVariant MY_VARIANT = AntVariant.register("modid",  "my_variant", BiomeTags.BIOME, Rarity.COMMON);
```

After this, once the game is launched we will have a new Bottle Item with your Ant variant!
We still haven't given it textures tho.

# Adding Textures to the Ant and the Bottle Item

**To give it the textures you are going to add them in your assets directory in:** \n
`"modid/textures/entity/my_variant_ant/my_variant_ant.png".` \n
It's important that you call your directories and png file the same as the NAMESPACE and PATH of your Ant Variant, otherwise the ant won't have any texture.

**To add the Bottle Item texture you add the png in:** \n
`"modid/textures/item/my_variant_bottle.png".` \n
And make a new Item Model in: `"modid/models/item/my_variant_in_a_bottle.json".`

Again, its important you change "modid" and "my_variant" with your NAMESPACE and PATH from the variant.

Now you can check in game and, if everything was right, you'll see that textures have been correctly assigned.

For any problem, ask directly to me on Discord (MastroCaleb#4781)