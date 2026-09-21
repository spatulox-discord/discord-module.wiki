## Overview

This lib provides a module / multi module system.
You can nest any module or multimodule inside a multimodule, or just use bare modules.

## What is a Module / MultiModule ?

- `Module` -> single feature unit that can be enabled/disabled and exposes an event map.
- `MultiModule` -> container module that groups several `Module` instances.

Both are abstract and take **no constructor argument**.

<br>

## Module

<details>
    <summary>Creating a Module</summary>

### Creating a Module

1. Create a class that extends `Module`
2. Implement `name` and `description`
3. Implement the `events` getter which binds an event to a method

```ts
import {Events, Message} from "discord.js";
import {Module, ModuleEventsMap} from "@spatulox/discord-module";

class MyModule extends Module {
    name = "MyModule";
    description = "A cool feature module";

    get events(): ModuleEventsMap {
        return {
            // Here we are using the default discordjs Events enum.
            // bind(this) is required, otherwise references to methods or fields
            // of the same class will not be available inside the handler
            [Events.MessageCreate]: this.handleMessage.bind(this)

            // Otherwise you can use raw event names, but it's not recommended
            // "messageCreate": this.handleMessage.bind(this)
        };
    }

    private async handleMessage(message: Message) {
        if(message.content == "!ping") {
            await message.reply("pong !")
        }
    }
}
```

`name` must be unique across every registered module. It is also turned into a component custom id,
which Discord caps at 100 characters, so keep names under roughly 90 characters.

A module that listens to nothing still has to implement the getter, just return an empty object:

```ts
public get events(): ModuleEventsMap { return {} }
```

### Linking multiple methods to an event

```ts
// You can optionnaly bind more than one method to an event
get events(): ModuleEventsMap {
    return {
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

Each `Events.[EventName]` inside the `events` getter can only be present one time, so the examples above
are not working together, they are only here to show the different styles.

### Why bind(this) is not optional

Handlers are stored and called as plain functions, without a receiver. If the method touches `this` and
you did not bind it, `this` is `undefined` at call time:

```ts
// works
[Events.MessageCreate]: this.handleMessage.bind(this)
// works
[Events.MessageCreate]: (message: Message) => this.handleMessage(message)
// crashes as soon as handleMessage uses this
[Events.MessageCreate]: this.handleMessage
```

</details>

<details>
<summary>Enabling, disabling and inspecting a module</summary>

<br>

| Member | Description |
|---|---|
| `enabled: boolean` | Read-only state. **Modules start disabled** |
| `enable()` / `disable()` / `toggle()` | Change the state |
| `parent: string` | Name of the owning `MultiModule`, or `"root"` |
| `instance: Module \| undefined` | Resolves this module through the registry |
| `hasSettings: boolean` | `true` when `openSettings()` is overridden |
| `openSettings(interaction)` | Override it to get a settings page, see [[04 ‐ Settings Pages]] |
| `createModuleUI(): SectionBuilder` | Override to customise how the module renders in the UI (dangerous behaviour) |

Enabling and disabling is instant and costs nothing: every handler is bound to the client **once**, at
registration time, wrapped in an `if (module.enabled)` guard. No listener is ever added or removed while
the bot runs. The flip side is that the `events` getter is read only once, at registration, so building
the map dynamically afterwards has no effect.

</details>

<details>
<summary>Module with built-in cache system, >= 0.8.0 </summary>

## ModuleWithCache&lt;TCache&gt;

Abstract generic class that extends `Module` with a typed persistent cache system. It handles reading,
writing, and synchronizing a file-based cache, with concurrent write protection via a shared mutex.

### Global architecture

`ModuleWithCache` sits within the bot's module system: any module that needs to persist data extends this
class instead of `Module` directly. The underlying `CacheManager` handles file serialization; this class
exposes a high-level interface for subclasses.

### Core behavior

The subclass must declare `cacheKey` (the cache filename) and implement `initData()` (which returns the
default value). All writes go through a static `SimpleMutex` shared across all instances, preventing race
conditions. `syncCache()` is the main atomic operation: it updates the in-memory data, writes to disk,
then re-reads to confirm.

Stored data is merged **over** the defaults returned by `initData()`, so adding a new key in a later
version gives existing installs the default value instead of `undefined`.

> ⚠️ `loadCache()` is **not** called for you. Call it from your constructor, otherwise the module runs on
> the `initData()` defaults and never reads what is on disk.

### Main methods

- **Reading / initialization**: `loadCache()`, `readCache()` load data from the file into `this.cacheData`.
- **Writing / synchronization**: `writeCache()`, `syncCache(data)` write `cacheData` to disk with mutex protection.
- **Accessors**: getters `key` and `cache` to read `cacheKey` and `cacheData` from outside the class.
- **Static utility methods**: `initCache`, `readCache`, `writeCache` usable without an instance, handy for one-off operations.

### Typical usage

```ts
// Defining a typed cache module
interface GuildSettings {
  prefix: string;
  welcomeChannel: string | null;
}

class SettingsModule extends ModuleWithCache<GuildSettings> {
  public name: string = "Settings";
  public description: string = "Per-guild settings";
  protected cacheKey: string = "guild_settings";

  // Default data, used the first time and merged under whatever is on disk
  protected initData(): GuildSettings {
    return { prefix: "!", welcomeChannel: null };
  }

  constructor() {
    super();
    this.loadCache(); // required
  }

  public get events(): ModuleEventsMap { return {} }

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

### Where the files are written

`CacheManager` writes to `.utilscache/` **relative to `process.cwd()`**, one JSON file per key, with the
key sanitized (anything outside `a-zA-Z0-9_-` becomes `_`). So `cacheKey = "guild_settings"` becomes
`.utilscache/guild_settings.json`. Add `.utilscache/` to your `.gitignore`, and make sure the directory is
writable wherever you deploy.

---

## ModuleWithStaticCache

Static variant of `ModuleWithCache`: all cache operations are class-level methods, requiring no
instantiation. Designed for modules whose cache is shared globally rather than tied to a specific instance.

### Global architecture

It replaces `ModuleWithCache` in cases where a module has a single global state (e.g. bot configuration,
active command list). The subclass declares `static cacheKey` and `static cacheData` directly on the class,
and all access goes through `ClassName.method()`.

### Core behavior

An `assertOverridden()` guard checks at runtime that `cacheKey` and `cacheData` have been properly
overridden, throwing an explicit error if not. Data is never tied to an instance.

### Main methods

- **Reading / initialization**: `loadCache()`, `readCache()` load file data into `static cacheData`.
- **Writing / synchronization**: `writeCache()`, `syncCache(data)`, with mutex built into `syncCache`.
- **Accessors**: `getKey()`, `getCache()` return the static `cacheKey` and `cacheData`.

### Typical usage

```ts
// Defining a static cache module
interface BotConfig { maintenanceMode: boolean; allowedGuilds: string[] }

class BotConfigModule extends ModuleWithStaticCache {
  public name: string = "Bot Config";
  public description: string = "Global bot configuration";

  static override cacheKey = "bot_config";
  static override cacheData: BotConfig = { maintenanceMode: false, allowedGuilds: [] };

  // The base class types cacheData as `object`, so getCache() is untyped.
  // A typed accessor is worth adding once, here, rather than casting at every call site.
  static get cache(): BotConfig { return BotConfigModule.cacheData }

  public get events(): ModuleEventsMap { return {} }

  static async enableMaintenance() {
    await this.syncCache({ ...BotConfigModule.cache, maintenanceMode: true });
  }
}

// Load on bot startup
await BotConfigModule.loadCache();
```

```ts
// Reading and updating from a slash command handler
client.on("interactionCreate", async (interaction) => {
  if (!interaction.isChatInputCommand()) return;

  const config = BotConfigModule.cache; // getCache() works too, but returns `object`
  if (config.maintenanceMode) {
    return interaction.reply({ content: "Bot is under maintenance.", ephemeral: true });
  }

  await BotConfigModule.syncCache({
    ...config,
    allowedGuilds: [...config.allowedGuilds, interaction.guildId!],
  });
});
```

### Which one do I pick ?

`ModuleWithCache<T>` when the state belongs to one module instance and you want it fully typed through the
generic. `ModuleWithStaticCache` when the state is global and has to be read or mutated from elsewhere in
the bot without holding a module instance.

</details>

<details>
<summary>Module with a persistent message, >= 0.9.3</summary>

## ModuleWithCachedMessage

An abstract base class that manages a persistent Discord message tied to a module, automatically sending
it if it doesn't exist yet, or editing it in place.

### Role in the architecture

`ModuleWithCachedMessage` extends `ModuleWithCache`, which handles cache persistence to disk. Its cache
type is fixed to `{ channel_id: string, message_id: string }`, so you do not choose it.

### Core behavior

- In the constructor of your class, you need to call `this.loadCache()` in order to sync the cache in ram.
- The message will be sent or updated once, when the class is created (via its constructor).
- Inside the class or a child class, you can use `triggerUpdateMessage()` to manually trigger an update of
  the message whenever it needs to be refreshed.
- If the message was deleted in the meantime (Discord error `10008`), a new one is sent and the cache is
  updated.

### Methods to implement

Subclasses must provide three abstract methods: `getChannel()` to resolve the target Discord channel,
`buildMessage()` to construct the initial message payload, and `editMessage()` to produce the update
payload. The split between build and edit allows different content structures for creation vs. updates.

They also still have to provide `cacheKey` and `initData()` from `ModuleWithCache`, plus `name`,
`description` and `events` from `Module`.

### Methods provided

`triggerUpdateMessage()` is the only protected method subclasses should call, it dispatches internally to
either `updateMessage()` or `sendMessage()` depending on whether the message is already set. The `message`
getter exposes the current `Message` object for read-only access.

### Typical usage

```typescript
// Concrete subclass managing a live "server status" message
class StatusModule extends ModuleWithCachedMessage {
  public name: string = "Status";
  public description: string = "A live server status message";
  protected cacheKey: string = "status_module";

  constructor(private guild: Guild) {
    super();
    this.loadCache(); // required: triggers loadCache -> ensureMessageExist -> send/edit
  }

  protected initData() {
    return { channel_id: "123456789", message_id: "" };
  }

  public get events(): ModuleEventsMap { return {} }

  async getChannel(): Promise<GuildBasedChannel | null> {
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

The target channel must be a **guild** channel, DM-based channels are rejected.

</details>

## MultiModule

<details>
    <summary>Creating a MultiModule</summary>

### Creating a MultiModule

1. Create a class that extends `MultiModule`
2. Implement `name` and `description`
3. Implement `subModules`
4. You can optionnaly implement the `events` getter, same implementation as the `Module` class. Unlike
   `Module`, it is already implemented for you, so you can leave it out.

```ts
class MyFeaturePack extends MultiModule {
    name = "Feature Pack";
    description = "Group of related features";

    readonly subModules: Module[] = [
        new MyModuleA(),
        new MyModuleB(),
        new MyModuleC()
    ];
}
```

A `MultiModule` can contain another `MultiModule`, nesting is supported.

> ⚠️ A `MultiModule` constructor throws `Module Manager Instance is null` if no `ModuleManager` exists yet.
> Always call `ModuleManager.createOrGetInstance(client)` before constructing one.

### Extra members

| Member | Description |
|---|---|
| `enableAll()` / `disableAll()` | Apply to every submodule, recursively |
| `isAnyEnabled(): boolean` | `true` if at least one submodule is on |
| `enable(interaction?)` / `disable(interaction?)` | Passing the interaction re-renders the UI in place |

</details>

## Register a Module

<details>
    <summary>Registering a Module/MultiModule</summary>

<br>

Once your bot is ready, you can register all the modules

```ts
client.once(Events.ClientReady, async () => {
   const manager = ModuleManager.createOrGetInstance(client)
   manager.register(new MyModule())
   manager.register(new MyFeaturePack())

   manager.enableAll() // modules are disabled by default
})
```

Submodules of a MultiModule will be automatically registered, so pass only the `MultiModule`.<br>
Note that the order of modules/submodules is important for the `ModuleUI()` class.

`register()` throws `Duplicate Module name : '<name>' already exist` if two modules share a name.

### Other ModuleManager members

| Member | Description |
|---|---|
| `createOrGetInstance(client)` | The public factory. `createInstance` is private |
| `getInstance()` | Returns the existing instance or `null` |
| `enableAll()` / `disableAll()` | Apply to every registered module |
| `getModule(name)` | Case-insensitive lookup |
| `getRoot()` | Top-level modules |
| `enabledCount` | How many modules are currently on |
| `modules` | The full `parent -> Module[]` map |

</details>

## Module Registry

⚠️ ⛔ `ModuleRegistry.setModuleManager()` should **NEVER** be used since it's handled automatically when
creating the ModuleManager instance

<details>
<summary>Module/MultiModule instance</summary>

### How to get an instance of any Module

From anywhere in your code, you can request an instance of a module :
```ts
ModuleRegistry.getModule("module name")
```

You can also retrieve all the modules
```ts
ModuleRegistry.getModules()
```

and the top-level ones only
```ts
ModuleRegistry.getRoot()
```

This can be used to know if the module is enabled or not

```ts
const mod = ModuleRegistry.getModule("Volume")
if (mod?.enabled) {
    // ...
}
```

</details>
