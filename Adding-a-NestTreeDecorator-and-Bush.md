# The NestTreeDecorator

_**THIS IS STILL VERY NEW, IM PROBABLY GOING TO UPDATE THIS A LOT.**_

The NestTreeDecorator is the class that implements the generation of Colonies near Bushes.

To make a new one we simply create a new class:

```java
public class ExampleNestTreeDecorator extends AntNestTreeDecorator {

    public static final ExampleNestTreeDecorator INSTANCE = new ExampleNestTreeDecorator(0.1f, AntVariant.MY_VARIANT, AntsBlocks.DIRT_ANT_NEST);
    public static final Codec<ExampleNestTreeDecorator> CODEC = Codec.unit(() -> INSTANCE);
 
    public ExampleNestTreeDecorator(float probability, AntVariant antVariant, Block nestBlock) {
        super(probability, antVariant, nestBlock);
    }
}
```

Now this class still isn't finished and will provide an error that we are going to fix soon.

Little Ants provides a TreeDecoratorTypeInvoker, this is needed to register the TreeDecorator.
So create a new class (let's call it `TreeDecorators`) and do the following:

```java
public class TreeDecorators {

    public static TreeDecoratorType<ExampleNestTreeDecorator> EXAMPLE_NEST_DECORATOR;

    public static void init()
    {
        EXAMPLE_NEST_DECORATOR = TreeDecoratorTypeInvoker.callRegister("example_nest_decorator", ExampleNestTreeDecorator.CODEC);
    }
}

```

Then, call `init()` method in your Mod's Main class (The one that implements ModInitializer) inside the method `onIntialize()`.

```java
@Override
public void onInitialize() {
    TreeDecorators.init();
}
```

Alright, we can get back to our ExampleNestTreeDecorator class.

Here we are going to fix the error by adding the following method to the class:

```java
@Override
protected TreeDecoratorType<?> getType() {
   //Make sure to reference the Instance of the correct decorator
   return TreeDecorators.EXAMPLE_NEST_DECORATOR;
}
```

With this, we should be done with the TreeDecorators.

# The Bushes

The bushes are unfortunately trees. So we'll need to add new trees.

Lets make a new class and lets name it `Bushes`:

```java
public class Bushes {

    public static final RegistryEntry<ConfiguredFeature<TreeFeatureConfig, ?>> EXAMPLE_BUSH =
        ConfiguredFeatures.register("example_bush", Feature.TREE, new TreeFeatureConfig.Builder(
            BlockStateProvider.of(YOUR_LOG_BLOCK),
            new StraightTrunkPlacer(2, 0, 0),
            BlockStateProvider.of(YOUR_LEAF_BLOCK),
            new BlobFoliagePlacer(ConstantIntProvider.create(2), ConstantIntProvider.create(0), 1),
            new TwoLayersFeatureSize(1, 0, 1)).decorators(Collections.singletonList(ExampleNestTreeDecorator.INSTANCE)).build()); //HERE CALL YOUR TREE DECORATOR INSTANCE

    public static final RegistryEntry<PlacedFeature> EXAMPLE_CHECKED =
            PlacedFeatures.register("example_bush_checked", EXAMPLE_BUSH,
            PlacedFeatures.wouldSurvive(Blocks.OAK_SAPLING)); //LETS USE THE OAK SAPLING, YOU CAN USE ANY SAPLIN THO.
        
    public static final RegistryEntry<ConfiguredFeature<RandomFeatureConfig, ?>> EXAMPLE_SPAWN =
        ConfiguredFeatures.register("example_bush_spawn", Feature.RANDOM_SELECTOR,
        new RandomFeatureConfig(List.of(new RandomFeatureEntry(EXAMPLE_CHECKED, 0.5f)),
            EXAMPLE_CHECKED));

    public static final RegistryEntry<PlacedFeature> EXAMPLE_BUSH_PLACED = PlacedFeatures.register("example_bush_placed",
        EXAMPLE_SPAWN, VegetationPlacedFeatures.modifiers(
        PlacedFeatures.createCountExtraModifier(1, 0.0001f, 2)));

    public static void init(){

        BiomeModifications.addFeature(BiomeSelectors.tag(BiomeTags.IS_FOREST), //LETS MAKE IT SPAWN IN EVERY FOREST, YOU CAN CHOOSE ANY BIOME TAG HERE
        GenerationStep.Feature.VEGETAL_DECORATION, EXAMPLE_BUSH_PLACED.getKey().get());

    }
}
```
Then, call `init()` method in your Mod's Main class (The one that implements ModInitializer) inside the method `onIntialize()`.

```java
@Override
public void onInitialize() {
    TreeDecorators.init();
    Bushes.init(); //It's important that this goes after TreeDecorators.init()
}
```

After this, Bushes with your own Variant should be thrilling the biome you chose!

If not, consider texting me on Discord (MastroCaleb#4781)