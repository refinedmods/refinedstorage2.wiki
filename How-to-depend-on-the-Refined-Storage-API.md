## Adding the CreeperHost Maven repository

The Refined Storage API is published on the CreeperHost Maven repository.

To add the CreeperHost Maven repository, add it to your `build.gradle.kts`:

```gradle
repositories {
    maven {
        name = "Refined Storage"
        url = uri("https://maven.creeperhost.net")
        content {
            includeGroup("com.refinedmods.refinedstorage")
        }
    }
}
```

We would like to thank CreeperHost for hosting Refined Storage.

<a href="https://www.creeperhost.net">
<img src="https://www.creeperhost.net/images/logo.svg" alt="CreeperHost logo" width="200">
</a>

## Adding dependencies

Once you've added the Maven repository, you may start adding dependencies.

For the value of `refinedstorageVersion` mentioned below, you may check the [GitHub releases](https://github.com/refinedmods/refinedstorage2/releases).

> An example value would be `2.0.0`.

### On NeoForge

```gradle
dependencies {
    api("com.refinedmods.refinedstorage:refinedstorage-neoforge:${refinedstorageVersion}")
}
```

### On Fabric

```gradle
dependencies {
    modApi("com.refinedmods.refinedstorage:refinedstorage-fabric:${refinedstorageVersion}")
}
```

### For multiplatform mods

If you are, or are planning to make, a multiplatform mod with a common project, you may use this dependency in there:

```gradle
dependencies {
    api("com.refinedmods.refinedstorage:refinedstorage-common:${refinedstorageVersion}")
}
```

This common project uses Mojang mappings.

## Refined Architect

If you are planning to make a multiplatform mod, you can use the Refined Architect Gradle build plugin.

Check out the [Refined Architect template repository](https://github.com/refinedmods/refinedarchitect-template) for more info.