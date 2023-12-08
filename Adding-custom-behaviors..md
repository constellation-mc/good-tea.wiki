## Data packs

Create a file ending in `.json` in `good_tea/behaviors`.

Example:

```json
{
    "item_id": "minecraft:cactus", //can be an array []
    "disabled": false, //If all behaviors for the items above are off.
    "complement": true, //Should this behavior block others
    "user_commands": [ //Execute with user context (@s, @p)
        "/kill @s"
    ],
    "server_commands": [ //Executed with server context.
        "/kick @a"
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