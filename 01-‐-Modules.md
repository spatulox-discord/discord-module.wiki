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