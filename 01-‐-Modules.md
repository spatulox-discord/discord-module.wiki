## Overview
This lib provide you a module/multi module system
You can create any nested module/multimodule inside multimodule, or just bare module

## What is a Module/MultiModule ?
- `Module` → single feature unit that can be enabled/disabled and exposes an event map.  
- `MultiModule` → container module that groups several `Module` instances.  

<br>

## Module

<details>
    <summary>Creating a Module</summary>

### Creating a Module

1. Create a class that extends `Module`
2. Implement `name` and `description`
3. Implement the `events` getter which bind an event to a method

```ts

import {Events, Message} from "discord.js";
import {Module, ModuleEventsMap} from "@spatulox/discord-module";

class MyModule extends Module {
    name = "MyModule";
    description = "A cool feature module";

    get events(): ModuleEventsMap {
        return {
            // Here we are using the default discordjs Events enum
            [Events.MessageCreate]: this.handleMessage.bind(this) // you need to bind the current class you want, otherwise reference to methods or field of the same class will not be available
            
            // Otherwise you can use raw event name, but it's not recommended
            "messageCreate": this.handleMessage.bind(this) // you need to bind the current class you want, otherwise reference to methods or field of the same class will not be available
        };
    }

    private handleMessage(message: Message) {
        if(message.content == "!ping") {
            await message.reply("pong !")
        }
    }
}
```

### Linking multiple method to an event

```ts
// You can optionnaly bind more than one method to an event
get events(): ModuleEventsMap {
    return {
        // Here we are using the default discordjs Events enum
        [Events.MessageCreate]: [this.handleMessageOne.bind(this), this.handleMessageTwo.bind(this)]
    };
}
```

### Other ways to bind the class to a method

```ts
get events(): ModuleEventsMap {
    return {

        // You can also use callbacks instead of calling the "bind(this)" method
        [Events.MessageCreate]: (message: Message) => {
            this.handleMessageOne(message)
            this.handleMessageTwo(message)
        }
        
        // You can also define what to do inside the callback but...
        [Events.MessageCreate]: (message: Message) => {
            // Do Something
        }
    };
}
```

Each `Events.[EventName]` inside the `events` getter can only be present one time, so example above are not working, but are only here for example...


</details>

<details>
<summary>Module with built-in cache system, >= 0.8.0 </summary>

## ModuleWithCache<TCache>

Abstract generic class that extends `Module` with a typed persistent cache system. It handles reading, writing, and synchronizing a file-based cache, with concurrent write protection via a shared mutex.

### Global architecture

`ModuleWithCache` sits within the bot's module system: any module that needs to persist data extends this class instead of `Module` directly. The underlying `CacheManager` handles file serialization; this class exposes a high-level interface for subclasses.

### Core behavior

The subclass must declare `cacheKey` (cache filename) and `cacheData` (default value). All writes go through a static `SimpleMutex` shared across all instances, preventing race conditions. `syncCache()` is the main atomic operation: it updates the in-memory data, writes to disk, then re-reads to confirm.

### Main methods

- **Reading / initialization**: `loadCache()`, `readCache()` — load data from the file into `this.cacheData`.
- **Writing / synchronization**: `writeCache()`, `syncCache(data)` — write `cacheData` to disk with mutex protection.
- **Accessors**: getters `key` and `cache` to read `cacheKey` and `cacheData` from outside the class.
- **Static utility methods**: `initCache`, `readCache`, `writeCache` — usable without an instance, handy for one-off operations.

### Typical usage

```ts
// Defining a typed cache module
interface GuildSettings {
  prefix: string;
  welcomeChannel: string | null;
}

class SettingsModule extends ModuleWithCache<GuildSettings> {
  protected cacheKey = "guild_settings";
  protected cacheData: GuildSettings = { prefix: "!", welcomeChannel: null };

  async onLoad() {
    await this.loadCache(); // Load from file on startup
  }

  async setPrefix(prefix: string) {
    await this.syncCache({ ...this.cache, prefix }); // Atomic update
  }
}
```

```ts
// Using static methods without an instance
const existing = await ModuleWithCache.initCache("my_key", { count: 0 });
const raw = await ModuleWithCache.readCache("my_key");
await ModuleWithCache.writeCache("my_key", { count: 42 });
```

---

## ModuleWithStaticCache

Static variant of `ModuleWithCache`: all cache operations are class-level methods, requiring no instantiation. Designed for modules whose cache is shared globally rather than tied to a specific instance.

### Global architecture

It replaces `ModuleWithCache` in cases where a module has a single global state (e.g. bot configuration, active command list). The subclass declares `static cacheKey` and `static cacheData` directly on the class, and all access goes through `ClassName.method()`.

### Core behavior

An `assertOverridden()` guard checks at runtime that `cacheKey` and `cacheData` have been properly overridden — throwing an explicit error if not. Data is never tied to an instance..

### Main methods

- **Reading / initialization**: `loadCache()`, `readCache()` — load file data into `static cacheData`.
- **Writing / synchronization**: `writeCache()`, `syncCache(data)` — with mutex built into `syncCache`.
- **Accessors**: `getKey()`, `getCache()` — return the static `cacheKey` and `cacheData`.

### Typical usage

```ts
// Defining a static cache module
class BotConfigModule extends ModuleWithStaticCache {
  static override cacheKey = "bot_config";
  static override cacheData = { maintenanceMode: false, allowedGuilds: [] as string[] };

  static async enableMaintenance() {
    await this.syncCache({ ...this.cacheData, maintenanceMode: true });
  }
}

// Load on bot startup
await BotConfigModule.loadCache();
```

```ts
// Reading and updating from a slash command handler
client.on("interactionCreate", async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  const config = BotConfigModule.getCache();
  if (config.maintenanceMode) {
    return interaction.reply({ content: "Bot is under maintenance.", ephemeral: true });
  }

  await BotConfigModule.syncCache({
    ...config,
    allowedGuilds: [...config.allowedGuilds, interaction.guildId!],
  });
});
```

</details>

<details>
<summary>Module with built-in cache system, >= 0.9.3</summary>

## ModuleWithCachedMessage

An abstract base class that manages a persistent Discord message tied to a module — automatically sending it if it doesn't exist yet, or editing it in place

### Role in the architecture

`ModuleWithCachedMessage` extends `ModuleWithCache`, which handles cache persistence to disk.

### Core behavior

- In the constructor or the top class, you need to call this.loadCache() in order to sync the cache in ram.
- The message will be sent/update one, when the class is created (via it's constructor)
- Inside the class or child class, you can use the `triggerUpdateMessage()` to manually trigger the update the message whenever it need to be updated

### Methods to implement

Subclasses must provide three abstract methods: `getChannel()` to resolve the target Discord channel, `buildMessage()` to construct the initial message payload, and `editMessage()` to produce the update payload. The split between build and edit allows different content structures for creation vs. updates.

### Methods provided

`triggerUpdateMessage()` is the only protected method subclasses should call — it dispatches internally to either `updateMessage()` or `sendMessage()` depending on whether `_message` is already set. The `message` getter exposes the current `Message` object for read-only access.

### Instantiation

Since the class is abstract, you instantiate a concrete subclass. Call `loadCache()` (inherited from `ModuleWithCache`) inside the subclass constructor to bootstrap the cache and trigger the message setup flow.

### Typical usage

```typescript
// Concrete subclass managing a live "server status" message
class StatusModule extends ModuleWithCachedMessage {
  constructor(private guild: Guild) {
    super();
    this.loadCache(); // required: triggers loadCache → ensureMessageExist → send/edit
  }

  async getChannel() {
    return this.guild.channels.cache.get("123456789") as GuildBasedChannel;
  }

  buildMessage(): MessageCreateOptions {
    return { content: "🟢 Server is online." };
  }

  editMessage(): MessageEditOptions {
    return { content: `🟢 Last updated: ${new Date().toISOString()}` };
  }
}
```

</details>

## MultiModule

<details>
    <summary>Creating a MultiModule</summary>

### Creating a MultiModule

1. Create a class that extends `MultiModule`:
2. Implement `name` and `description`
3. You can optionnaly implement the `events` getter, same implementation as the `Module` class

```ts
class MyFeaturePack extends MultiModule {
    name = "Feature Pack";
    description = "Group of related features";

    readonly subModules = [
        new MyModuleA(),
        new MyModuleB(),
        new MyModuleC()
    ];
}
```


</details>

## Register a Module

<details>
    <summary>Registering a Module/MultiModule</summary>

<br>

One you bot is ready, you can register all the modules

```ts

client.once(Events.ClientReady, async () => {
   const manager = ModuleManager.getOrCreateInstance(client)
   manager.register(new MyModule())
   manager.register(new MyFeaturePack())
})

```


Submodules of a MultiModule will be automatically registered<br>
Note that the order of modules/submodule are important for the ModuleUI() class

</details>

## Module Registry

⚠️ ⛔ `ModuleRegistry.setModuleManager()` should **NEVER** be used since it's handle automatically when creating the ModuleManager instance

<details>
<summary>Module/MultiModule instance</summary>

### How to get an instance of any Module

From anywhere in you code, you can request an instance of a module :
```ts
ModuleRegistry.getModule("module name")
```

You can also retrieve all the module
```ts
ModuleRegistry.getModules()
```

This can be used too know if the module is enabled or not

</details>