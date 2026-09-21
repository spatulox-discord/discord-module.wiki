## Interaction Manager

`InteractionsManager` is a centralized dispatcher for Discord interactions (`commands`, `buttons`, `modals`, `autocomplete`, `context menus`, etc.). It maps interaction IDs (custom IDs or command names) to handler functions and routes them automatically when an interaction is received.

### Main concepts

- `InteractionType` -> discriminates interaction kinds (slash, button, modal, autocomplete, select menu, context menus, etc.).  
- `InteractionMatchType` -> how the identifier is matched:
  - `EXACT` -> full match (`"my_button_id"`).  
  - `START_WITH` -> prefix match (`"myprefix_"` matches any `myprefix_xxx`).  
  - `END_WITH` -> suffix match (`"_suffix"` matches any `xxx_suffix`). Fixed in `0.11.1`, it silently matched nothing before.  
- `InteractionsManager` -> singleton that binds each type to its own map of handlers and routes events via `interactionCreate`.  

### Core methods

```ts
InteractionsManager.createOrGetInstance(client: Client): InteractionsManager
```
Returns a singleton instance for the given Discord `Client`.  
- Attaches itself to `client.on(Events.InteractionCreate)` so all interactions are routed through it.  

```ts
InteractionsManager.register(
    type: InteractionType,
    interaction: {
        name: string;
        func: InteractionHandler;
        matchType: InteractionMatchType;
    }
): boolean
```
Registers a handler for a specific interaction type and identifier.  
- `name` -> the key (command name or custom ID pattern).  
- `func` -> the function that receives the `Interaction` object.  
- `matchType` -> how it should be matched (`EXACT`, `START_WITH`, `END_WITH`).  

<details>
<summary>Yapping about internal implementation</summary>


```ts
InteractionsManager.handle(interactionMap: InteractionMap, infos: InteractionIdentifier, interaction: Interaction): Promise<void>
```
Internal routing that:

1. Tries an exact match first.  
2. If not found, looks for a `START_WITH` prefix.  
3. If still not found, looks for an `END_WITH` suffix.  
4. Calls the matching handler and throws if nothing matches.  

</details>

### Convenience helpers per type

For each interaction type, there is a helper that hides the `InteractionType` boilerplate:

```ts
registerAutocomplete(name, func, matchType?);
registerButton(name, func, matchType?);
registerMessageContextMenus(name, func, matchType?);
registerUserContextMenus(name, func, matchType?);
registerModal(name, func, matchType?);
registerPrimaryEntryPoint(name, func, matchType?);
registerSelectMenu(name, func, matchType?);
registerSlash(name, func, matchType?);
```

These are just sugar around `register(InteractionType.XXX, {name, func, matchType})`.  

### How users should use it

#### 1. Initialize the manager

```ts
import {Client} from 'discord.js';
import {InteractionsManager, InteractionMatchType} from "@spatulox/discord-module";

const client = new Client({ ... });

client.once(Events.ClientReady, () => {
const interactions = InteractionsManager.createOrGetInstance(client);
interactions.registerSlash("slash_command_name", SlashCommandName.execute.bind(SlashCommandName)) // Where SlashCommandName is a class with a static `execute` method
})
```

This attaches the router to `interactionCreate` so every interaction is handled automatically.  

#### 2. Register handlers

You can register interaction handlers either via **static class methods** or **non-static (instance-based) methods**. Both still fit the signature expected by `InteractionsManager`.

<details>
<summary>Static classes</summary>

<br>

Use `static` methods when the logic is state-less or uses shared state.

```ts
class BtnModuleTestStatic {
    static async execute(interaction: ButtonInteraction): Promise<void> {
        await interaction.update({ content: "Handled by static class" });
    }
}

// Register with `bind` to keep `this` correct
interactionManager.registerButton(
    "btn_test_static",
    BtnModuleTestStatic.execute.bind(BtnModuleTestStatic)
);
```

- `execute.bind(BtnModuleTestStatic)` ensures the method is called with the `BtnModuleTestStatic` context, even when routed by the manager.  
- No instance is needed; the handler is purely static.  

</details>

<details>
<summary>Class instance example</summary>

<br>

Use instance methods when you need per-instance state or dependency injection (e.g. per-module or per-guild logic).

```ts
class BtnModuleTest {
    async testAccessor(interaction: ButtonInteraction): Promise<void> {
        await interaction.update({
            content: `Handled by instance`
        });
    }
}

// Create an instance
const classInstance = new BtnModuleTest();

// Register by binding the instantiated class
interactionManager.registerButton(
    "btn_randombool_accessor1",
    classInstance.testAccessor.bind(classInstance)
);

// Register by wrapping the instance method
interactionManager.registerButton(
    "btn_randombool_accessor1",
    (interaction: ButtonInteraction) => {
        return classInstance.testAccessor(interaction);
    }
);

```
- The handler is a closure that keeps a reference to `classInstance`.  
- You can create multiple instances (e.g. `new BtnModuleTest("moduleB")`) and register them with different keys.  

</details>

<details>
    <summary>Callbacks</summary>

<br>

```ts
interactions.registerSlash("ping", async (interaction) => {
    await interaction.reply("Pong!");
});
```

Example: button with prefix matching

```ts
interactions.registerButton("confirm_", async (interaction) => {
    await interaction.update({ content: "Confirmed!" });
}, InteractionMatchType.START_WITH);
```

Now any button with a custom ID like `"confirm_123"` or `"confirm_delete"` will be routed to that handler.  

Example: autocomplete handler

```ts
interactions.registerAutocomplete("search", async (interaction) => {
    await interaction.respond([{ name: "Result", value: "result" }]);
});
```

</details>

### Typical usage patterns

- Use `registerSlash()` for chat-input commands.  
- Use `registerButton()`, `registerSelectMenu()`, and `registerModal()` for component-based responses.  
- Use `registerAutocomplete()` for autocomplete handlers.  
- Use `EXACT` for static IDs; `START_WITH` / `END_WITH` for dynamically-generated ones (e.g. module-scoped interactions).  

This gives you a clean separation between routing logic and business logic, and makes it easy to reason about which interaction maps to which handler.  
### Things to watch out for

**An unmatched interaction throws.** If a custom id matches no registration at all, the dispatcher throws
`No handler registered for "<id>"` inside the `InteractionCreate` listener, which surfaces as an unhandled
rejection rather than a silent no-op. If your bot emits component ids that are not all declared here,
register a `START_WITH` catch-all.

**Handlers are called without a receiver.** Bind them, or wrap them in an arrow function, as shown in the
examples above. Passing `new MyClass().method` directly loses `this`.

**Reserved custom ids.** [[03 ‐ ModuleUI]] claims `dm_prev`, `dm_next`, `dm_go_back`, `dm_page` and the
prefixes `toggle_`, `show_` and `settings_`. Avoid them for your own components.

**Duplicate keys throw.** Registering the same name twice for the same interaction type raises
`Duplicate entry when registering <TYPE>`.

**Registering is not declaring.** `registerSlash()` only routes an incoming command to your handler. You
still publish the command itself to Discord through the usual discord.js application command API.

Modules can also own a settings button handled entirely by themselves, without going through the
`InteractionsManager`. See [[04 ‐ Settings Pages]].
