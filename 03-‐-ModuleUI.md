## Module UI (Module Manager Interface)

`ModuleUI` is a UI frontend for the module system: it creates a message-based configuration panel where
users can browse, enable, and disable modules via buttons, with pagination and breadcrumbs.

It relies on:

- `Module` / `MultiModule` -> the feature units.
- `ModuleRegistry` -> to list modules and resolve targeted ones.
- `InteractionsManager` -> to handle `dm_prev`, `dm_next`, `dm_go_back`, `toggle_...`, `show_...` and
  `settings_...` buttons.

It is the only concrete, directly instantiable class in the library. It is also itself a
`ModuleWithCachedMessage`, which is how it finds its own message again after a restart.

This section explains **how to set up `ModuleUI`**

---

### 1. Where to instantiate it

You should instantiate `ModuleUI` **once**, after the Discord client is ready and modules are registered:

```ts
import {Client} from 'discord.js';
import {ModuleUI} from '@spatulox/discord-module';

const client = new Client({ ... });

client.once(Events.ClientReady, () => {
    // 1. Ensure you register your modules before instanciating ModuleUI()

    // 2. Create a ModuleUI for a specific channel
    // Only one ModuleUI should be created, otherwise weird behaviours can occur
    new ModuleUI(client, 'YOUR_CHANNEL_ID_HERE');
});
```

- `client` -> the Discord `Client` instance.
- `'YOUR_CHANNEL_ID_HERE'` -> the text channel where the UI will be sent or edited.

The constructor does everything, so you can discard the returned reference. It:

- sets up an internal cache file to remember the message id,
- registers its own buttons,
- fetches or sends the UI message automatically.

> ⚠️ Never pass `ModuleUI` to `manager.register()`. It manages itself, and its `events` getter throws on
> purpose. It also cannot be disabled or toggled, `disable()` and `toggle()` are deliberate no-ops.

---

### 2. Channel and permissions

The target channel must:

- Be **text-based** and **sendable** (your bot must have `SendMessages` / `SendMessagesInThreads` permission).
- Be in a guild. DM-based channels are explicitly rejected.

If the message is deleted or never sent, `ModuleUI` will recreate it and update the cache.

The message id is stored under the cache key `discord-modules.cache`, which lands in
`.utilscache/discord-modules_cache.json`, relative to `process.cwd()`. Add `.utilscache/` to your
`.gitignore` and make sure it is writable wherever you deploy, otherwise the UI sends a new message on
every restart.

---

### 3. What the panel shows

- The root page lists your top-level modules, each with its name, description and a button.
- A module with submodules (`MultiModule`) or with a settings page shows a **Show Module** button that
  opens its own page, with a breadcrumb back to the root.
- A plain module shows its enable/disable button directly.
- A module that overrides `openSettings()` also gets a ⚙️ button on its page. See
  [[04 ‐ Settings Pages]].
- A module that overrides `createModuleUI()` draws its own section.

Discord caps the number of components per message, so the panel paginates automatically past 40
components, using the `dm_prev` / `dm_next` buttons. Every `TextDisplay` a module adds counts against that
budget.

After 2 minutes of inactivity the panel resets to the root page, so it is never left sitting on a
submenu someone opened hours ago.

---

### 4. Reserved custom ids

`ModuleUI` claims these globally, do not use them for your own components:

| Id | Purpose |
|---|---|
| `dm_prev`, `dm_next` | Pagination |
| `dm_go_back` | Breadcrumb |
| `dm_page` | Page indicator |
| `toggle_<module>` | Enable/disable a module |
| `show_<module>` | Open a module page |
| `settings_<module>` | Open a module's settings page |

The last three are matched by prefix, so avoid any custom id starting with `toggle_`, `show_` or
`settings_`.

---

### 5. Best practices for deployment

- Run `new ModuleUI(...)` **only once**, don't create multiple instances.
- Make sure to register your `Module` / `MultiModule` instances before calling `ModuleUI`.
- Remember the order of registration drives the order in the panel.
- Consider restricting the UI to moderators or admins (channel view permission), since anyone who can see
  the message can toggle your modules.
