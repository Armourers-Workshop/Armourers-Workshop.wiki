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

For get a skin object, you need to use `wardrobe.loadSkin` or `wardrobe.loadSkinFromDB`.
```js
skin = wardrobe.loadSkin("ks:13776");
skin = wardrobe.loadSkinFromDB("ks:13776");
```

That `wardrobe.loadSkinFromDB` will save the skin to the skin database, and the returns a skin object pointing to db. so you need to call once at the right time, and then reuse the skin object.
```js
if (g_skin === null) {
    g_skin = wardrobe.loadSkinFromDB("ks:13776");
}
skin = g_skin;
```

For get a skin object from item stack, you need to use `wardrobe.loadSkinByItem`.
```js
skin = wardrobe.loadSkinByItem(itemStack);
```

For get a skin object to item stack, you need to use `skin.asItemStack()`.
```js
itemStack = skin.asItemStack();
```

For get a skin object type, you need to use `skin.type`.
```js
skin_type = skin.type;
```

For get a skin object identifier, you need to use `skin. identifier `.
```js
skin_identifier = skin.identifier;
```

For add a skin object into item stack, you need to use `skin.addTo`.
```js
skin.addTo(itemStack);
```

For clear a skin object from item stack, you need to use `skin.removeFrom`.
```js
skin.removeFrom(itemStack);
```

### Control

For get a equipped skin item stack from entity, you need to use `wardrobe.getItem(type, slot)`
```js
itemStack = wardrobe.getItem("outfit", 0);
```

For equip a skin item stack into entity, you need to use `wardrobe.setItem(type, slot, itemStack)`.
```js
wardrobe.setItem(skin.type, 0, skin.asItemStack());
```

For unequip a skin item stack from entity, you need equip a air item stack.
```js
wardrobe.setItem("outfit", 0, AIR_ITEM_STACK);
```

For unequip all skin item stack from entity, you need to use `wardrobe.clear()`.
```js
wardrobe.clear();
```

For change the render optins, you need to use `wardrobe.enable` or `wardrobe.disable`.
```js
wardrobe.enable("render.head");
wardrobe.enable("render.chest");
wardrobe.enable("render.legs");
wardrobe.enable("render.feet");
wardrobe.disable("render.extra");
```