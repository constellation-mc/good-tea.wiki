## Data packs

Since 1.2.0 Good Tea uses [Commander](https://modrinth.com/mod/cmd) to add custom behaviors. So you'll have to have this mod installed. You can learn about commands, Arithmetica and more over at its wiki. https://constellation-mc.github.io/commander/

Create a file ending in `.json` in `commander/behaviors`.

Example:

`parameters` accepts additional `complement` (d: true) and `disabled` (d: false) parameters.

```json
{
  "event": "good-tea:drank_tea",
  "parameters": {
    "items": "minecraft:cactus" //can be an array
  },
  "commands": [
    {
      "type": "commander:commands",
      "selector": "this_entity",
      "commands": [
        "/cmd:explode"
      ]
    }
  ]
}
```

## KubeJS

You can easily add new behaviors via reflection in KubeJS

Example:

Works with KJS 6

```javascript
const TeaBehavior = Java.loadClass("me.melontini.goodtea.behaviors.TeaBehavior")

StartupEvents.postInit(event => {
	TeaBehavior.INSTANCE.addBehavior(Item.of("cobblestone") , (entity, stack) => {
		entity.kill(); //Every time a living entity drinks cobblestone tea, it dies.
	})
})
```