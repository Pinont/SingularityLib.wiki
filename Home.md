# SingularityLib Wiki

This wiki provides documentation and examples for core classes and features in [SingularityLib](https://github.com/Pinont/SingularityLib), a Minecraft plugin API designed to streamline plugin development.

---

## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Core Concepts](#core-concepts)
    - [CorePlugin](#coreplugin)
    - [Command System](#command-system)
    - [Auto-Registration](#auto-registration)
    - [Custom Items](#custom-items)
    - [Entity Creation](#entity-creation)
    - [Database Utilities (MySQL)](#database-utilities-mysql)
    - [Event System](#event-system)
4. [Class Examples](#class-examples)
5. [Contributing](#contributing)
6. [Roadmap](#roadmap)

---

## Overview

SingularityLib is a Minecraft plugin API providing improved command registration, configuration utilities, GUI creation, item and entity management, database support, and Discord integration.  
It is a fork of [ExperienceLib](https://github.com/pinont/ExperienceLib).

> **Note:** The project is in active development. Bugs and missing features may be present. Report issues [here](https://github.com/Pinont/SingularityLib/issues).

---

## Installation

### Maven

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>io.github.pinont</groupId>
        <artifactId>SingularityLib</artifactId>
        <version>2.2.0</version>
    </dependency>
</dependencies>
```

### Gradle

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'io.github.pinont:SingularityLib:2.2.0'
}
```

---

## Core Concepts

### CorePlugin

Your main plugin class should extend `CorePlugin` instead of `JavaPlugin`:

```java
public class Main extends CorePlugin {
    @Override
    public void onPluginStart() {
        // Initialization logic
    }
    @Override
    public void onPluginStop() {
        // Cleanup logic
    }
}
```

---

### Command System

SingularityLib simplifies command registration and management.

#### Example: Creating a Simple Command

```java
public class FlySpeed implements SimpleCommand {
    @Override
    public String getName() { return "flyspeed:fs"; }
    @Override
    public String description() { return "Set Player Flying speed"; }
    @Override
    public void execute(CommandSourceStack commandSourceStack, String[] args) {
        Player player = (Player) commandSourceStack.getSender();
        // Command logic here
    }
}
```

#### Example: Vanish Command

```java
public class Vanish implements SimpleCommand {
    @Override
    public String getName() { return "vanish:v"; }
    @Override
    public String description() { return "Vanish player"; }
    @Override
    public void execute(CommandSourceStack commandSourceStack, String[] args) {
        // Vanish logic here
    }
}
```

---

### Auto-Registration

Automatically register annotated components using the `Register` class:

```java
Register register = new Register();
register.scanAndCollect("your.package.name");
register.registerAll(plugin);
```

- Scans for classes annotated with `@AutoRegister` and registers listeners, commands, and custom items.

---

### Custom Items

Create items with custom interactions and appearances by inheriting from `CustomItem`.

#### Example: Custom Item

```java
public class MyCustomItem extends CustomItem {
    @Override
    public ItemInteraction getInteraction() {
        // Define interaction logic
    }
    @Override
    public ItemCreator register() {
        // Set visual/item properties
    }
}
```

#### Example: Player Head Item

```java
ItemStack head = new ItemStack(Material.PLAYER_HEAD);
ItemHeadCreator creator = new ItemHeadCreator(head)
    .setName("Cool Head")
    .setOwner("PlayerName");
ItemStack finalHead = creator.create();
```

---

### Entity Creation

Use `EntityCreator` to spawn and configure entities:

#### Example: Spawning an Entity

```java
EntityCreator creator = new EntityCreator(EntityType.ZOMBIE)
    .setMaxHealth(40)
    .setVisualFire(true);
Entity zombie = creator.spawn(world, x, y, z);
```

---

### Database Utilities (MySQL)

Manage MySQL connections and configuration easily:

#### Example: Connecting to MySQL

```java
MySQL mysql = new MySQL();
Connection conn = mysql.getConnection();
// Use conn for database operations
```

If configuration is missing, the class creates a template config and prompts you to fill in credentials.

---

### Event System

Listen to custom item interactions with `ItemExecuteEvent`:

#### Example: Using ItemExecuteEvent

```java
@EventHandler
public void onItemExecute(ItemExecuteEvent event) {
    Player player = event.getPlayer();
    ItemStack item = event.getItem();
    if (!event.isCancelled()) {
        event.execute();
    }
}
```

---

## Class Examples

- [FlySpeed Command](https://github.com/Pinont/SingularityLib/blob/main/src/main/java/io/github/pinont/singularitylib/plugin/cmd/FlySpeed.java)
- [Vanish Command](https://github.com/Pinont/SingularityLib/blob/main/src/main/java/io/github/pinont/singularitylib/plugin/cmd/Vanish.java)
- [CustomItem](https://github.com/Pinont/SingularityLib/blob/main/src/main/java/io/github/pinont/singularitylib/api/items/CustomItem.java)
- [ItemHeadCreator](https://github.com/Pinont/SingularityLib/blob/main/src/main/java/io/github/pinont/singularitylib/api/items/ItemHeadCreator.java)
- [Register (Auto-registration)](https://github.com/Pinont/SingularityLib/blob/main/src/main/java/io/github/pinont/singularitylib/plugin/register/Register.java)
- [EntityCreator](https://github.com/Pinont/SingularityLib/blob/main/src/main/java/io/github/pinont/singularitylib/api/entity/EntityCreator.java)
- [MySQL Utility](https://github.com/Pinont/SingularityLib/blob/main/src/main/java/io/github/pinont/singularitylib/api/utils/MySQL.java)
- [ItemExecuteEvent](https://github.com/Pinont/SingularityLib/blob/main/src/main/java/io/github/pinont/singularitylib/api/event/ItemExecuteEvent.java)

> Results above are limited to 10 classes.  
> [View more source files on GitHub](https://github.com/Pinont/SingularityLib/search?q=class)

---

## Contributing

PRs and issues are welcome! Priority feedback areas:
- Command API ergonomics
- Desired GUI patterns (animation, pagination)
- Item metadata extension needs
- Database extensibility

---

## Roadmap

- Paginated & Animated GUI
- Item enchantment & attribute expansion
- Custom entities
- Command aliases and subcommands
- Custom crafting recipes
- Discord event listeners
- Additional database backends (SQLite, MongoDB)

---

For detailed JavaDocs and more class examples, visit the [GitHub repository](https://github.com/Pinont/SingularityLib).

---

**Note:** This documentation was generated using code search and may be incomplete. For full class listings and up-to-date docs, [browse the repo](https://github.com/Pinont/SingularityLib/search?q=class).
