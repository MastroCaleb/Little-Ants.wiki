# The NestTreeDecorator

_**THIS IS STILL VERY NEW, IM PROBABLY GOING TO UPDATE THIS A LOT.**_

The NestTreeDecorator is the class that implements the generation of Colonies near Bushes.

To make a new one we simply create a new class:

```java
public class BlackNestTreeDecorator extends AntNestTreeDecorator {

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

