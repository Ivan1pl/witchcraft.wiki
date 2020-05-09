# Commands

WitchCraft Framework provides a very simple way of defining commands using annotated classes and functions. The framework will take care of everything: annotated classes will be automatically registered and added to command
executor.

## Setup

You will need to add `witchcraft-plugin` library to your project.

### Maven

Add dependency on `witchcraft-plugin`:
```xml
<dependencies>
    <dependency>
        <groupId>com.ivan1pl.witchcraft</groupId>
        <artifactId>witchcraft-plugin</artifactId>
        <version>0.5.0</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

### Gradle

Add dependency on `witchcraft-plugin`:
```gradle
dependencies {
    compile "com.ivan1pl.witchcraft:witchcraft-plugin:0.5.0"
}
```

### Setup

Then simply extend `WitchCraftPlugin` instead of `JavaPlugin` in your main plugin class. That's it.

If you want to put your command in a different package tree (i.e. neither in the same package nor in any of its subpackages) from the main plugin class, use `@Plugin` annotation on your main plugin class to tell the framework where to search for them.

In most cases, this is all you need:
```java
public class WitchCraftExamplePlugin extends WitchCraftPlugin {
}
```

### Additional logic during initialization

You may want to add some logic during plugin initialization. The method `onEnable` has been marked as `final` which means you can no longer override it. Two other methods have been provided instead: `preInit` and `postInit`. The first one is invoked before WitchCraft initializes (before the plugin is scanned for commands and before dependency injection). The second one is invoked after WitchCraft initializes.

A natural use for `preInit` method is saving default config:
```java
@Override
protected void preInit() {
    saveDefaultConfig();
}
```

## Commands and subcommands

Note: _the framework assumes that each command may have many subcommands. If your command does not use any, simply define a single subcommand with empty name._

To define a new command, create a class within some package (the framework will not scan the default package) and annotate it with `@Command` annotation:
```java
@Command(name = "witchcraft-test")
public class TestCommand {
    //...
}
```
Of course, you can provide more data to the annotation: command description, required permission node and aliases:
```java
@Command(name = "witchcraft-test", aliases = {"wtest", "wctest"},
        permission = "witchcraft-example-plugin.witchcraft-test",
        description = "Test command for witchcraft-examples")
public class TestCommand {
    //...
}
```
Each command needs to have at least one subcommand (perhaps with empty name). To create a subcommand, create a `public` method returning `void`:
```java
@SubCommand("subcommand")
public void subcommand(/* parameters */) {
    //command body
}
```
You can give the method any name you want, the actual name will be taken from the `SubCommand` annotation. You can also provide a description and permission node required to execute the subcommand:
```java
@SubCommand(value = "sub", permission = "witchcraft-example-plugin.witchcraft-test.sub")
@Description(shortDescription = "Short description", detailedDescription = "Detailed description")
public void sub(/* parameters */) {
    //command body
}
```

### Command parameters

This is where the real magic starts. The framework will automatically resolve your subcommand method's parameters, and it will also generate tab completions for them! Let's use an example here:
```java
@Command(name = "witchcraft-test", aliases = {"wtest", "wctest"},
        permission = "witchcraft-example-plugin.witchcraft-test",
        description = "Test command for witchcraft-examples")
public class TestCommand {

    @SubCommand("")
    @Description(shortDescription = "Short description for witchcraft-test", detailedDescription = "Detailed description for witchcraft-test")
    public void witchcraftTest(@Sender CommandSender commandSender, int number, @Optional("42") int otherNumber) {
        commandSender.sendMessage(
                String.format("Executing default command; params: number=%d, otherNumber=%d", number, otherNumber));
    }

    @SubCommand(value = "any-sender", permission = "witchcraft-example-plugin.witchcraft-test.any")
    @Description(shortDescription = "Short description for any-sender", detailedDescription = "Detailed description for any-sender")
    public void anySenderCommand(@Sender CommandSender commandSender, Player player, int number, @Optional("42") int otherNumber) {
        commandSender.sendMessage(
                String.format("Executing command %s; params: player=%s, number=%d, otherNumber=%d",
                        "any-sender", player.getName(), number, otherNumber));
    }

    @SubCommand(value = "player-sender", permission = "witchcraft-example-plugin.witchcraft-test.player")
    @Description(shortDescription = "Short description for player-sender", detailedDescription = "Detailed description for player-sender")
    public void playerSenderCommand(@Sender Player commandSender, Player player, int number, @Optional("42") int otherNumber) {
        commandSender.sendMessage(
                String.format("Executing command %s; params: player=%s, number=%d, otherNumber=%d",
                        "player-sender", player.getName(), number, otherNumber));
    }

    @SubCommand(value = "console-sender", permission = "witchcraft-example-plugin.witchcraft-test.console")
    @Description(shortDescription = "Short description for console-sender", detailedDescription = "Detailed description for console-sender")
    public void consoleSenderCommand(@Sender ConsoleCommandSender commandSender, Player player, int number, @Optional("42") int otherNumber) {
        commandSender.sendMessage(
                String.format("Executing command %s; params: player=%s, number=%d, otherNumber=%d",
                        "console-sender", player.getName(), number, otherNumber));
    }
}
```
Let's explain the new annotations that appeared in this example:
* `@Sender`: the framework will try to assign the command executor to all parameters annotated with this annotation. Use this only if you need to know who executed the command.
* `@Optional`: if the parameter was not passed to the command, the value provided with this annotation will be used instead.

There is one more very useful annotation that can be used here: `@ConfigurationValue`. This way you can tell the framework to read the value from the plugin configuration file and it will automatically do this for you!

The framework will try to match the first parameter to all declared subcommands. If a matching one is found, it will go through parameters (except those annotated with `@Sender` or `@ConfigurationValue`) in order they were declared and try to assign command parameters to them (automatically performing any needed type conversions).

Now let's assume a player types in a command: `/wtest any-sender somePlayer 55`. The method `anySenderCommand` will be called, with parameters:
* `commandSender`: an object of type `Player` (representing the player who executed the command) will be assigned here
* `player`: if a player `somePlayer` exists, the framework will assign that player here; otherwise the command will fail
* `number`: `55`
* `otherNumber`: the value was not provided, so the default one will be used: `42`

The command body is very simple here, the player who executed the command will simply receive a message describing command parameters: `Executing command any-sender; params: player=somePlayer, number=55, otherNumber=42`.

If the same player tries to execute the subcommand `console-sender`, the command will fail, even if all required parameters are provided - because the player cannot be assigned to `ConsoleCommandSender` type; that subcommand can only be executed from console.

### Parameter types

Of course it is impossible to handle all possible cases, so here is a list of all supported types:

For parameters annotated with `@Sender`, all types are allowed (but the command will fail if the command sender cannot be assigned to it, so this is your limitation here).

For parameters annotated with `@ConfigurationValue`, all types supported by Bukkit's `Configuration` class will be accepted.

For other parameters, this is a (still growing) list of all currently supported types:
* `String`
* `boolean`
* `Boolean`
* `int`
* `Integer`
* `long`
* `Long`
* `float`
* `Float`
* `double`
* `Double`
* `Biome`
* `BlockData`
* `EntityEffect`
* `EntityType`
* `EquipmentSlot`
* `GameMode`
* `Instrument`
* `Material`
* `Player`
* `PotionType`
* `WeatherType`
* `World`
* `WorldType`

But even here, if a type is not yet supported, the framework provides a way to use it. You can use the annotation `@Adapter` and create a class implementing the `TypeAdapter` interface and annotated with `@Managed` annotation. The interface contains only one method `Object convert(String arg)` which provides a way to convert a `String` value to your desired type. Your class should be located in the same package tree as your plugin class (or the one indicated by `@Plugin` annotation if you use it) and should contain a single public constructor with parameters supported by dependency injection feature.

### Tab completion

The framework will automatically complete subcommand names and parameters of the following types (more types will be added in the future):
* `Biome`
* `BlockData`
* `EntityEffect`
* `EntityType`
* `EquipmentSlot`
* `GameMode`
* `Instrument`
* `Material`
* `Player`
* `PotionType`
* `WeatherType`
* `World`
* `WorldType`

However, it is very easy to provide possible tab completions to any other parameter: simply create a class implementing `TabCompleter` interface (it contains only one method `Set<String> getSuggestions(String partial)` returning all suggestions for given partial value), annotate that class with `@Managed` annotation and annotate the parameter with `@TabComplete` annotation. Your class should be located in the same package tree as your plugin class (or the one indicated by `@Plugin` annotation if you use it) and should contain a single public constructor with parameters supported by dependency injection feature.

### Help

The framework will automatically generate help pages for your commands. They are registered as subcommands named "help". If there are many subcommants and the help message would be too long, it will be automatically divided into pages. Help message is interactive - you can navigate to different pages simply by clicking on the message text, and if you click on any of the subcommands, it will display help for that subcommand.

If you want to prepare help message yourself, simply create your own subcommand named "help" - default help messages will not be generated if you do.

#### Preserving parameter names

Generated help messages will use method parameter names as command parameter names. By default java compiler discards such information during compilation. You can tell java compiler to preserve parameter names by passing `-parameters` argument to it.

##### Maven

Java compiler command line parameters can be configured in `maven-compiler-plugin` configuration.

```xml
<plugin>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <source>1.8</source>
        <target>1.8</target>
        <compilerArgs>
            <arg>-parameters</arg>
        </compilerArgs>
    </configuration>
</plugin>
```

##### Gradle

Simply add this in your `build.gradle` file.

```gradle
tasks.withType(JavaCompile) {
    options.compilerArgs << '-parameters'
}
```

### Varargs

If the last parameter of your subcommand method is an array, all the remaining parameters will be converted into the array component type and passed to that parameter. If you use `@Adapter` or `@TabComplete` annotations for this parameter, they will be applied to each element of the array.

```java
@SubCommand("vararg1")
@Description(shortDescription = "Varargs test", detailedDescription = "Varargs test")
public void vararg1(@Sender CommandSender commandSender, int num, double[] doubles) {
    commandSender.sendMessage("num=" + num + ";doubles=" + Arrays.toString(doubles));
}

@SubCommand("vararg2")
@Description(shortDescription = "Vararg test 2", detailedDescription = "Vararg test 2")
public void vararg2(@Sender CommandSender commandSender, String someText, Material[] materials) {
    commandSender.sendMessage("someText=" + someText + ";materials=" + Arrays.toString(materials));
}
```

### Options

You can enable both short (`-a`) and long (`--option`) options in your command. To do that, you will need to annotate a parameter with `@Option` annotation (you can still use `@Adapter` and `@TabComplete` for option parameters). If you annotate a `boolean` or `Boolean` parameter, only the option is passed. If you annotate parameter of a different type, a value has to be passed to it (`-a value`, `--option value`).

Options by definitions are not required and if you do not provide them when executing a command, `null` values will be passed (`false` for booleans). That means you should not use primitive types for option parameter (i.e. use `Integer` instead of `int`, `Long` instead of `long` etc). The only exception is `boolean`.

#### Example

```java
@SubCommand("opt")
@Description(shortDescription = "Options test", detailedDescription = "Options test")
public void opt(@Sender CommandSender commandSender, Material material1, Material material2,
                @Option(shortName = 'a', longName = "all", description = "All option") boolean optA,
                @Option(longName = "list", description = "List option") boolean optL,
                @Option(shortName = 'x', longName = "extra", max = 3, description = "Additional materials") Material[] parX,
                @Option(shortName = 'w', description = "World") World parW) {
    commandSender.sendMessage("material1=" + material1 + ";material2=" + material2 + ";all=" + optA + ";list=" +
            optL + ";extra=" + Arrays.toString(parX) + ";world=" + (parW == null ? "null" : parW.getName()));
}
```

If you use this subcommand:

`/wctest opt --list -x minecraft:oak_planks -x minecraft:birch_planks minecraft:slime_block minecraft:stone`,

you will see the message:

`material1=SLIME_BLOCK;material2=STONE;all=false;list=true;extra=[OAK_PLANKS, BIRCH_PLANKS];world=null`.

The generated help message looks like this:

```
witchcraft-test opt [options] <material1> <material2> - Options test
Options test
Available options:
  -a         --all           All option
             --list          List option
  -x <parX>  --extra <parX>  Additional materials
  -w <parW>                  World
```

#### Multiple values

As you may have already seen in the example, you can pass multiple option values. To do that, use an array as parameter type and set `max` attribute of your `@Option` annotation. Default value is `1`, if you set it to `0` or less, the uses of this option will not be limited. If no values are passed, you will get an empty array.