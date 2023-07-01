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