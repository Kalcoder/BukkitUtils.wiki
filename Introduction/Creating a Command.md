# Creating a Command

An important part of most plugins are the custom commands. With this utility set, you can easily create commands with modifiers such as player only.

## Setup

If your plugin doesn't already have an `onEnable`, you will need one for this utility set. You can do this by adding the following into your main class:

```java
@Override
public void onEnable() {
  // Code goes here
}
```

## Creation

To create a command, you need to create a new class that extends `BaseCommand`

```java
public class HelloCommand extends BaseCommand {
  // Code goes here
}
```

As `BaseCommand` is *abstract*, you will need to override the `execute()` method. This is what will be run when your command is executed. Add the following to your command:

```java
@Override
public void execute(CommandSender sender, String[] args) {
  // Code goes here
}
```

You will also need to create a constructor, as BaseCommand has no default. This is a boilerplate constructor. Feel free to add as much logic as you want.

```java
public HelloCommand(JavaPlugin plugin) {
  super(plugin, "hello")
}
```

After you've finished setting up the class, go back to your main class and add the following to your `onEnable()`:

```java
@Override
public void onEnable() {
  ...
  new HelloCommand(this)
  ...
}
```

This registers the command, but you still have to add it to your plugin.yml.

## Modifiers

There are a few modifiers you can add to your commands.
**NOTE** All modifiers can be combined with one another!

### IPlayerCommand

```java
public class MyPlayerOnlyCommand extends BaseCommand implements IPlayerCommand {
  ...
}
```

### IConsoleCommand

```java
public class MyConsoleOnlyCommand extends BaseCommand implements IConsoleCommand {
  ...
}
```


### ICommandBlockCommand

```java
public class MyCommandBlockOnlyCommand extends BaseCommand implements ICommandBlockCommand {
  ...
}
```

### ITabCompleter

```java
public class MyTabCompleterCommand extends BaseCommand implements ITabCompleter {
  ...
  public List<String> onTabComplete(CommandSender sender, Command command, String label, String[] args) {
    // Handle tab completion...
  }
}
```

### Combining Modifiers

```java
public class MyPlayerConsoleTabCompleterCommand extends BaseCommand implements IPlayerCommand, IConsoleCommand, ITabCompleter {
  ...
  public List<String> onTabComplete(CommandSender sender, Command command, String label, String[] args) {
    // Handle tab completion...
  }
}
```