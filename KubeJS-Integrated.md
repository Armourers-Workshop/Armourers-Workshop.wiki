### Wardrobe

AW add a `wardrobe` field to all entities in KubeJS
```js
var wardrobe = entity.wardrobe;
```

Although you can always get the wardrobe object, but you can't change wardrobe when AW unsupported entity, so you need to use `wardrobe.isVaild()` check it first.
```js
if (wardrobe.isValid()) {
    // dosomething.
}
```


### Skin

Get a skin object:
```js
skin = wardrobe.loadSkin("ks:13776");
skin = wardrobe.loadSkinFromDB("ks:13776");
```

That `wardrobe.loadSkinFromDB` will save the skin to the skin database, and the returns a skin object pointing to db. so you need call once at the right time, and then reuse this skin object.
```js
if (global_skin === null) {
    global_skin = wardrobe.loadSkinFromDB("ks:13776");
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

Add a skin object into item stack:
```js
skin.addTo(itemStack);
```

Clear a skin object from item stack:
```js
skin.removeFrom(itemStack);
```

### Control

Get a equipped skin item stack from entity:
```js
itemStack = wardrobe.getItem("outfit", 0);
```

Equip a skin item stack into entity:
```js
wardrobe.setItem(skin.type, 0, skin.asItemStack());
```

Unequip a skin item stack from entity, you need equip a air item stack:
```js
wardrobe.setItem("outfit", 0, AIR_ITEM_STACK);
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