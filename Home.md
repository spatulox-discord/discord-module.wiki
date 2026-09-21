# discord-module

A type-safe module system for [discord.js](https://discord.js.org/) that turns a bot into a set of
independent features you can enable or disable at runtime, from a Discord message, without a restart.

```bash
npm install @spatulox/discord-module discord.js @spatulox/utils
```

## Documentation

| Page | Contents |
|---|---|
| [[01 ‐ Modules]] | `Module`, `MultiModule`, the cache modules, registering and `ModuleRegistry` |
| [[02 ‐ Interactions]] | `InteractionsManager`, match types, handler binding |
| [[03 ‐ ModuleUI]] | The generated control panel |
| [[04 ‐ Settings Pages]] | Giving a module its own settings page |

The [README](https://github.com/spatulox-discord/discord-module#readme) is the condensed version of all
of this, and the [CHANGELOG](https://github.com/spatulox-discord/discord-module/blob/master/CHANGELOG.md)
tracks what changed in each release.

## The 30 second version

```ts
client.once(Events.ClientReady, () => {
    // 1. Managers first (both are singletons)
    const manager = ModuleManager.createOrGetInstance(client);
    const interactions = InteractionsManager.createOrGetInstance(client);

    // 2. Register your modules
    manager.register(new MyModule());

    // 3. Modules are DISABLED by default
    manager.enableAll();

    // 4. Optional: post the control panel in a channel
    new ModuleUI(client, "CHANNEL_ID");

    // 5. Register your interactions
    interactions.registerSlash("ping", MyModule.pingCommand);
});
```

Two rules that catch everyone out: the managers must exist **before** any `MultiModule` is constructed,
and modules start **disabled**.

## Requirements

| | Version | Notes |
|---|---|---|
| Node.js | 18+ | |
| `discord.js` | `^14.26.0` | Hard floor: the UI uses Components V2 |
| `@spatulox/utils` | `^0.2.0` | Not optional, used for cache persistence, mutexes and logging |

Both are peer dependencies, so you install them yourself.

Feel free to ask any question on the [Discord](https://discord.gg/bAAZebKKYS).
