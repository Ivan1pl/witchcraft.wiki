# Other features

WitchCraft Framework comes with several other features, mostly added to be used within other features of the project. However, you can use them separately, you don't even need to include libraries containing those other features, thus keeping your `jar` file small.

## Setup

You will need to add `witchcraft-core` library to your project. If you use other libraries of this framework with tools like `maven` or `gradle`, this library will be automatically included and you don't have to do anything.

### Maven

Add dependency on `witchcraft-core`:
```xml
<dependencies>
    <dependency>
        <groupId>com.ivan1pl.witchcraft</groupId>
        <artifactId>witchcraft-core</artifactId>
        <version>0.4.0</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

### Gradle

Add dependency on `witchcraft-core`:
```gradle
dependencies {
    compile "com.ivan1pl.witchcraft:witchcraft-core:0.4.0"
}
```

## Features

This is a (still growing) list of core features of this framework.

### MessageBuilder and RawMessageBuilder

MessageBuilder provides a convenient way to build simple messages.

Example:
```java
player.sendMessage(new MessageBuilder()
    .color(ChatColor.AQUA).append("Use ")
    .color(ChatColor.DARK_RED).append(commandName).append(" help <")
    .color(ChatColor.RED).append("subcommand name").color(ChatColor.DARK_RED).append(">")
    .color(ChatColor.AQUA).append(" to display detailed help for specific subcommand.")
    .build());
```

RawMessageBuilder provides a convenient way to build complex JSON messages.

Example:
```java
MessageUtils.sendJsonMessage(player, new RawMessageBuilder()
    .color(ChatColor.AQUA).append("Click <")
    .textHover("Click to execute command")
        .action(ClickEvent.Action.RUN_COMMAND, "/some-command")
            .color(ChatColor.RED).append("here")
        .end()
    .end()
    .color(ChatColor.AQUA).append("> to execute some-command.")
    .toString());
```