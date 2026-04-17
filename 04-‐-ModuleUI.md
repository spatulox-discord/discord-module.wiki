## Module UI (Module Manager Interface)

`ModuleUI` is a UI frontend for the module system: it creates a message‑based configuration panel where users can browse, enable, and disable modules via buttons, with pagination and breadcrumbs.

It relies on:

- `Module` / `MultiModule` → the feature units.  
- `ModuleRegistry` → to list modules and resolve targeted ones.  
- `InteractionManager` → to handle `dm_prev`, `dm_next`, `dm_go_back`, `toggle_...`, `show_...` buttons.  

This section explains **how to set up `ModuleUI`**

---

### 1. Where to instantiate it

You should instantiate `ModuleUI` **once**, after the Discord client is ready and modules are registered:

```ts
import {Client} from 'discord.js';
import {ModuleUI} from './ModuleUI';

const client = new Client({ ... });

client.once('ready', () => {
    // 1. Ensure you register your modules before instanciating ModuleUI()

    // 2. Create a ModuleUI for a specific channel
    // Only one ModuleUI should be created, otherwise weird behaviours can occur
    new ModuleUI(client, 'YOUR_CHANNEL_ID_HERE');
});
```

- `client` → the Discord `Client` instance.  
- `'YOUR_CHANNEL_ID_HERE'` → the text channel where the UI will be sent or edited.  

- Sets up an internal cache file (`.dmcache/discord-modules.cache.json`) to remember the message ID.  
- Attaches button handlers via `InteractionManager`.  
- Fetches or sends the UI message automatically.  

---

### 2. Channel and permissions

The target channel must:

- Be **text‑based** and **sendable** (your bot must have `SendMessages` / `SendMessagesInThreads` permission).  
- Be in a guild (direct DM support is not implied; it must be a guild text channel).  

If the message is deleted or never sent, `ModuleUI` will recreate it and update the cache.

---


### 3. Best practices for deployment

- Run `new ModuleUI(...)` **only once**; don’t create multiple instances.
- Make sure to register your `Module` / `MultiModule` instances before calling `ModuleUI`.  
- Consider restricting the UI to moderators or admins (channel view permission)