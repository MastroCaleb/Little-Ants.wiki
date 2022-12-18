# Welcome to the Little Ants wiki!

Updated the wiki with documentation for the new **More Ants API**!!

If something is unclear please, ask to me directly on discord **(MastroCaleb#4781)** or add an **Issue**.

## Setup Gradle

We'll need to add both Little Ants and GeckoLib to your project.
Let's start by adding the correct repositories inside your **build.gradle**

```gradle
repositories {
	maven { url 'https://dl.cloudsmith.io/public/geckolib3/geckolib/maven/' }
	maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}
```

Second, we'll need to add the correct dependencies, so add these:

```gradle
dependencies {
	modImplementation 'software.bernie.geckolib:geckolib-fabric-1.19:3.1.12'
	modImplementation "curse.maven:littleants-635776:4195569"
}
```

Now just use **./gradlew genSources** in the terminal to download the implementations **(REMEMBER TO SAVE AND RELOAD build.gradle)**


