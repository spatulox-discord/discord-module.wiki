## Per-module settings pages

*Available since `0.11.0`.*

Toggling a module on and off is often not enough: a volume module wants a number, a welcome module wants
a channel and a template. Rather than inventing a configuration format, the library lets a module answer
a button press however it likes.

## How it works

Override `openSettings(interaction)` on any `Module` or `MultiModule`. There is nothing to register: the
override is detected automatically (the library compares your method against the base implementation), and
the UI adapts on its own.

| | Without `openSettings()` | With `openSettings()` |
|---|---|---|
| In the module list | Enable/disable button | **Show Module** button |
| On the module's own page | Enable/disable button | ⚙️ button **and** the enable/disable button |

For a `MultiModule`, its page then shows the ⚙️ button, the enable/disable button, **and** the list of its
submodules.

## Writing one

Your module fully owns the interaction, and it **must answer it**. An ephemeral reply, a modal, an update,
anything discord.js allows is fine. If your handler throws, the UI falls back to an ephemeral
`Unable to open the settings of <name>` so the interaction never hangs.

<details>
<summary>Simple ephemeral reply</summary>

<br>

```ts
import {ButtonInteraction, MessageFlags} from "discord.js";
import {ModuleWithCache, ModuleEventsMap} from "@spatulox/discord-module";

interface VolumeCache { volume: number }

export class VolumeModule extends ModuleWithCache<VolumeCache> {
    public name: string = "Volume";
    public description: string = "Controls the volume";
    protected cacheKey: string = "volume_module";

    protected initData(): VolumeCache { return {volume: 50} }

    constructor() {
        super();
        this.loadCache(); // required, see the cache section of the Modules page
    }

    public get events(): ModuleEventsMap { return {} }

    // Overriding this is enough, the button shows up on its own
    override async openSettings(interaction: ButtonInteraction): Promise<void> {
        await interaction.reply({
            content: `Current volume : ${this.cache.volume}`,
            flags: MessageFlags.Ephemeral,
        });
    }
}
```

</details>

<details>
<summary>Opening a modal</summary>

<br>

A modal is the natural fit when the setting is a value the user has to type. Remember that the modal
submission is a separate interaction, so register its handler with the `InteractionsManager`.

```ts
import {ActionRowBuilder, ButtonInteraction, ModalBuilder, TextInputBuilder, TextInputStyle} from "discord.js";

override async openSettings(interaction: ButtonInteraction): Promise<void> {
    const input = new TextInputBuilder()
        .setCustomId("volume_value")
        .setLabel("Volume (0-100)")
        .setStyle(TextInputStyle.Short);

    const modal = new ModalBuilder()
        .setCustomId("volume_settings_modal")
        .setTitle("Volume settings")
        .addComponents(new ActionRowBuilder<TextInputBuilder>().addComponents(input));

    await interaction.showModal(modal);
}
```

```ts
// At startup, next to your other registrations
const volume = new VolumeModule();
manager.register(volume);

interactions.registerModal("volume_settings_modal", async (modal) => {
    const value = Number(modal.fields.getTextInputValue("volume_value"));
    await volume.setVolume(value);
    await modal.reply({content: `Volume set to ${value}`, flags: MessageFlags.Ephemeral});
});
```

Note the pattern: keep a reference to the module instance so the modal handler can reach it. A closure is
the simplest way, `ModuleRegistry.getModule("Volume")` works too.

</details>

<details>
<summary>On a MultiModule</summary>

<br>

Identical, and additive. The submodule list keeps working.

```ts
export class MusicPack extends MultiModule {
    public name: string = "Music";
    public description: string = "Everything music-related";

    public readonly subModules: Module[] = [new PlayModule(), new VolumeModule()];

    override async openSettings(interaction: ButtonInteraction): Promise<void> {
        await interaction.reply({
            content: "Global music settings",
            flags: MessageFlags.Ephemeral,
        });
    }
}
```

</details>

## Notes

- Persisting what the settings page changes is the job of [[01 ‐ Modules]] and its cache classes.
  `openSettings()` only handles the interaction.
- The ⚙️ button uses the reserved custom id prefix `settings_`, so do not create components of your own
  starting with `settings_`, `toggle_` or `show_`.
- Do not call `openSettings()` yourself. The base implementation throws on purpose, which is exactly what
  makes the automatic detection work.
