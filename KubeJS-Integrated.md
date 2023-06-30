### Wardrobe

AW add a `wardrobe` field to all entities in KubeJS
```js
var wardrobe = entity.wardrobe;
```


### Skin

Get a skin object:
```js
skin = wardrobe.loadSkin("ks:10830");
skin = wardrobe.loadSkin("db:xxxxx"); // <WorldDir>/skin-database/objects/xxxxx
skin = wardrobe.loadSkinFromDB("ks:10830");
skin = wardrobe.loadSkinFromDB("ws:/path/to/file.armour"); // <GameDir>/skin-library/path/to/file.armour
```

That `wardrobe.loadSkinFromDB` will save the skin to the skin skin-database, and the returns a object referenced to skin-database. so you just call once at the right time, and then reuse this skin object.
```js
if (global_skin === null) {
    global_skin = wardrobe.loadSkinFromDB("ks:10830");
}
skin = global_skin;
```

Get a skin object from item stack:
```js
skin = wardrobe.loadSkinByItem(itemStack);
```

Get a skin object to item stack:
```js
itemStack = skin.asItemStack();
```

Get a skin object type:
```js
skin_type = skin.type;
```

Get a skin object identifier:
```js
skin_identifier = skin.identifier;
```

Add a skin into item stack:
```js
skin.addTo(itemStack);
```

Clear a skin from item stack:
```js
skin.removeFrom(itemStack);
```

### Control

Although you can always get the wardrobe object, but you can't change wardrobe when AW unsupported entity, so you need check it first:
```js
if (wardrobe.isValid()) {
    // dosomething.
}
```

Get a equipped skin item stack from entity:
```js
itemStack = wardrobe.getItem("outfit", 0);
```

Equip a skin item stack into entity:
```js
wardrobe.setItem(skin.type, 0, skin.asItemStack());
```

Unequip a skin item stack from entity, you need equip a empty item stack:
```js
wardrobe.setItem("outfit", 0, Item.empty);
```

Unequip all skin item stack from entity:
```js
wardrobe.clear();
```

Change the render optins:
```js
wardrobe.enable("render.head");
wardrobe.enable("render.chest");
wardrobe.enable("render.legs");
wardrobe.enable("render.feet");
wardrobe.disable("render.extra");
```


### Example

```js
EntityEvents.spawned("minecraft:zombie", event => {
    var wardrobe = event.entity.wardrobe;
    if (wardrobe.isVaild()) {
        var skin = wardrobe.loadSkin("ks:10830");
        wardrobe.setItem(skin.type, 0, skin.itemStack);
        console.log("set outfit: " + event.entity.wardrobe);
    }
})
```