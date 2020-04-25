# Plugin.yml generation

If you want to save yourself some time and avoid some of the boring work while developing your plugins, this is a feature you need. WitchCraft will generate your `plugin.yml` for you! Of course you still need to provide all the required data for generation, but it is now much easier and quicker.

## Setup

You will need to add `witchcraft-plugin-generator` annotation processor to your project.

### Maven

Add dependency on `witchcraft-plugin-generator`:
```xml
<dependencies>
    <dependency>
        <groupId>com.ivan1pl.witchcraft</groupId>
        <artifactId>witchcraft-plugin-generator</artifactId>
        <version>0.4.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Gradle

Add dependency on `witchcraft-plugin-generator`:
```gradle
dependencies {
    annotationProcessor "com.ivan1pl.witchcraft:witchcraft-plugin-generator:0.4.0"
}
```

## Standard data

Nothing very fancy here, this data just needs to be passed in some way, it will not appear out of nowhere. The real good thing about this is that this is all you need:

```java
@PluginData(
        name = "witchcraft-example",
        version = "0.3.0",
        description = "Example plugin built with WitchCraft Framework",
        apiVersion = "1.13",
        authors = "Ivan1pl",
        permissions = {
                @Permission(
                        node = "witchcraft-example-plugin.witchcraft-test.*",
                        description = "Default permission",
                        defaultValue = PermissionDefault.TRUE,
                        children = {
                                @ChildPermission(
                                        node = "witchcraft-example-plugin.witchcraft-test.any",
                                        inherit = false),
                                @ChildPermission(
                                        node = "witchcraft-example-plugin.witchcraft-test.player",
                                        inherit = false),
                                @ChildPermission(
                                        node = "witchcraft-example-plugin.witchcraft-test.console",
                                        inherit = false)
                        }),
                @Permission(
                        node = "witchcraft-example-plugin.witchcraft-test.any",
                        description = "Permission to execute /witchcraft-test any-sender",
                        defaultValue = PermissionDefault.TRUE),
                @Permission(
                        node = "witchcraft-example-plugin.witchcraft-test.player",
                        description = "Permission to execute /witchcraft-test player-sender",
                        defaultValue = PermissionDefault.TRUE),
                @Permission(
                        node = "witchcraft-example-plugin.witchcraft-test.console",
                        description = "Permission to execute /witchcraft-test console-sender",
                        defaultValue = PermissionDefault.TRUE)
        })
public class WitchCraftExamplePlugin extends WitchCraftPlugin {
}
```

This looks like a lot, but you would need to write all that in your `plugin.yml` anyway. But if you look closely, you'll notice that there are no commands here. And there is no need for them to be! The framework will find all the classes you annotate with `@Command` annotation and generate `commands` section of the file from them, filled with descriptions, auto-generated usage and permissions.

Let's go through all the other data you can pass to the generator with `@PluginData` annotation:
* `name` - this is your plugin's name
* `version` - this is your plugin's version
* `description` - this is your plugin's description
* `apiVersion` - this is the version of Bukkit API you use
* `loadStage` - this is the server load stage when the plugin should be loaded; possible values are `LoadStage.STARTUP` and `LoadStage.POSTWORLD`, default is `LoadStage.POSTWORLD`
* `authors` - this is an array of plugin's authors
* `website` - this is plugin's or author's website
* `depend` - this is an array of plugins needed by this plugin to load
* `prefix` - this is a prefix that will be used in all console log messages instead your plugin's name if you provide it
* `softDepend` - this is an array of plugins needed by this plugin to have full functionality
* `loadBefore` - this is an array of plugins that should be loaded after this plugin
* `permissions` - permissions supported by this plugin

## Permissions

Permissions are structured in the same way as in the `plugin.yml` file: you need to provide root nodes (using `@Permission` annotation) and then you can provide a list of child permissions for all root permissions.

`@Permission` annotation accepts the following data:
* `node` - permission node name
* `description` - a short description of the permission
* `defaultValue` - default permission value; possible values are `PermissionDefault.DEFAULT`, `PermissionDefault.TRUE`, `PermissionDefault.FALSE`, `PermissionDefault.OP` and `PermissionDefault.NOT_OP`
* `children` - array of child nodes of this permission

Child permission data consists of only two informations: permission node name (`node`) and an information whether to inherit parent permission (`inherit`).