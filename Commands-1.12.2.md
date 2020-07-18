Stub - Unfinished Page
# Contents
* [Info](Commands#Info)
* [Commands](Commands#Commands)

# Info
Commands can run with the prefix `/armourers`.<br/><br/>
Commands parameters with angle brackets **<>** are required.<br/>
Commands parameters with square brackets **[]** are optional.<br/>
Commands parameters with vertical bars **|** show command options.

# Overview
### Public Build
* `armourers`
  * `adminPanel`
  * `clearModelCache <player>`
  * `clearSkin <player>`
  * `clearSkins <player> <skin type> <slot id>`
  * `exportSkin <format> "<file name>" [scale]`
  * `giveSkin "<skin name>" [dye]`
  * `resyncWardrobe <player>`
  * `setItemSkinnable <skintype> <add|remove>`
  * `setSkin <player> <slot id> "<skin name>" [dye]`
  * `setUnlockedWardrobeSlots <player> <skin type> <amount 1-8>`
  * `setWardrobeOption setWardrobeOption <player> <option> <value>`
  * `wardrobe`
    * `setColour <player> <colour type> <colour>`

### Dev Build
* `armourers`
  * `admin_panel`
  * `export_skin <format> "<file name>" [scale]`
  * `give_skin "<skin name>" [dye]`
  * `set_item_skinnable <skintype> <add|remove>`
  * `clear_cache <client | server> [player]`
  * `wardrobe`
    * `clear_skin <player> <skin type> <slot id>`
    * `clear_skins <player>`
    * `set_colour <player> <colour type> <colour>`
    * `set_skin <player> <slot id> "<skin name>" [dye]`
    * `set_unlocked_slots <player> <skin type> <amount 1-8>`
    * `set_option <player> <option> <value>`
    * `resync <player>`

# Commands
#### Admin Panel  
**Usage:** `/armourers adminPanel`  
**Result:** Opens the admin panel.  
  
#### Clear Model Cache  
**Usage:** `/armourers clearModelCache <player>`  
**Result:** Clears the players model cache.  
  
####  Clear Skins  
**Usage:** `/armourers clearSkins <player>`  
**Result:** Clears all skins from the players wardrobe.  
  
####  Give Skin  
**Usage:** `/armourers giveSkin <player> "<skin name>" [dye]`  
**Result:** Give a skin to the player.  
  
**Example:** Gives the library skin "official/Fez".  
`/armourers giveSkin @p "official/Fez"`  
  
**Example:** Gives the library skin "official/Fez" with white dye in the first dye slot.<br/>
`/armourers giveSkin @p "official/Fez" 1-#FFFFFF`<br/>
or<br/>
`/armourers giveSkin @p "official/Fez" 1-255,255,255`
  
**Example:** Gives the library skin "official/Fez" with white dye in the first dye slot and black dye in the second slot.<br/>
`/armourers giveSkin @p "official/Fez" 1-#FFFFFF 2-#000000`<br/>
or<br/>
`/armourers giveSkin @p "official/Fez" 1-255,255,255 2-0,0,0`  
  
**Example:** Gives the library skin "official/Fez" with white dye of the type hair paint in the first dye slot.  
`/armourers giveSkin @p "official/Fez" 1-#FFFFFF-hair` or `/armourers giveSkin @p "official/Fez" 1-255,255,255-hair`  
  
####  Set Skin  
**Usage:** `/armourers setSkin <player> <slot id> "<skin name>" [dye]`  
**Result:** Set a skin in the players wardrobe slot.  
  
**Example:** Sets the library skin "official/Fez" in the first wardrobe slot.  
`/armourers setSkin @p 1 "official/Fez"`  
  
**Example:** Sets the library skin "official/Fez" in the first wardrobe slot, with white dye in the first dye slot.<br/>
`/armourers setSkin @p 1 "official/Fez 1-#FFFFFF"`<br/>
or<br/>
`/armourers setSkin @p 1 "official/Fez" 1-255,255,255`  
  
**Example:** Sets the library skin "official/Fez" in the first wardrobe slot, with white dye in the first dye slot and black dye in the second slot.<br/>
`/armourers setSkin @p 1 "official/Fez 1-#FFFFFF 2-#000000"`<br/>
or<br/>
`/armourers setSkin @p 1 "official/Fez" 1-255,255,255 2-0,0,0`  
  
**Example:** Sets the library skin "official/Fez" in the first wardrobe slot, with white dye of the type hair paint in the first dye slot.<br/>
`/armourers setSkin @p 1 "official/Fez" 1-#FFFFFF-hair`<br/>
or<br/>
`/armourers setSkin @p 1 "official/Fez" 1-255,255,255-hair`  
  
####  Resync Wardrobe
**Usage:** `/armourers resyncWardrobe <player>`  
**Result:** Resyncs the players wardrobe with the server.  
  
####  Set Item Skinnable   
**Usage:** While holding the item to be marked as skinnable `/armourers setItemSkinnable <skintype> <add|remove>`  
**Result:** Make an item skinnable/not skinnable.  
  
**Example:** Makes the item in the player main hand able to accept sword skins.  
`/armourers setItemSkinnable sword add`  
  
#### Set Unlocked Wardrobe Slots  
**Usage:** `/armourers setUnlockedWardrobeSlots <player> <skin type> <amount 1-8>`  
**Result:**  
  
#### Set Wardrobe Option  
**Usage:** `/armourers setWardrobeOption <player> <option> <value>`  
**Result:**  
  
## Dyes
Dyes can be set 2 ways, with a hash `dyeIndex-0xRRGGBB[-paintType]` or as RGB `dyeIndex-R,G,B[-paintType]`

**Hash**

Here are some hash examples.<br/>
`1-#000000` - Would set the 1st dye slot to black.<br/>
`3-#FFFFFF-hair` - Would set the 3rd dye slot to white with the paint type hair.

**RGB**

Here are some RGB examples.<br/>
`1-0,0,0` - Would set the 1st dye slot to black.<br/>
`3-255,255,255-hair` - Would set the 3rd dye slot to white with the paint type hair.

**Use Examples**

`/armourers giveSkin @p "official/Fez" 1-#FFFFFF-hair`<br/>
`/armourers giveSkin @p "official/Fez" 1-255,255,255-hair`<br/>
Both commands are giving the player a Fez skin with a white dye bottle in the first slot with the paint type hair.


## Spawning  
#### Skins  
```
/give @p armourers_workshop:item.skin 1 0 {armourersWorkshop:{skinType:"armourers:wings", identifier:{libraryFile:"Angel Wings"}}}
/give @p armourers_workshop:item.skin 1 0 {armourersWorkshop:{skinType:"armourers:wings", identifier:{localId:-1559653466}}}
/give @p armourers_workshop:item.skin 1 0 {armourersWorkshop:{skinType:"armourers:wings", identifier:{globalId:293}}}
```
#### Gifts  
Colours are ints, try using [https://www.shodor.org/stella2java/rgbint.html](https://www.shodor.org/stella2java/rgbint.html) to get colours.  
```
/give @p armourers_workshop:item.gift-sack 1 0 {colour1:255,colour2:16711680,giftItem:{id:"minecraft:dirt",Count:1}}
/give @p armourers_workshop:item.gift-sack 1 0 {colour1:255,colour2:16711680,giftItem:{id:"minecraft:dirt",Count:1,Damage:1}}
```