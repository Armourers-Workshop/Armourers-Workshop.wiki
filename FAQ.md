# ❔ Common Questions ❔

**Q:** Can Slabs/Stairs be added?<br/>
**A:** No, it requires a lot of rendering power and is hard to implement.

**Q:** Is there a official AW server I can build and show my skins on?<br/>
**A:** Yes check the [Discord Server](https://discord.gg/5Z3KKvU ).

**Q:** I found a bug! Where can I report it?<br/>
**A:** Please use the [bug tracker](https://github.com/RiskyKen/Armourers-Workshop/issues) to report it

**Q:** Where can I get beta a beta code?<br/>
**A:**  Grab one from [here](https://plushie.moe/armourers_workshop/beta-codes.php).


**Q:** How do I save my skins?<br/>
**A:** Use the Library block (either Regular or Creative one) and save it there. Make sure it has a name!

**Q:** How do I equip skins?<br/>
**A:** Open Wardrobe by pressing P [default, can be configured] and put skins in corresponding slots.<br/>
**A:** Right-Click it, holding in your hand. It will be equipped in the last available slot of corresponding type.

**Q:** How do I add AW Skins to Armour/Weapons?<<br/>
**A:** Combine them in a Skinning Table.

**Q:** How do I remove a AW Skin from Armour/Weapons?<br/>
**A:** Combine it with Soap in the Skinning Table. (Note, that you don't get the skin back!)

**Q:** How to put an AW skin onto a CNPCs?<br/>
**A:** 1st solution: Using an item called Wand of Style (Creative only). Left-click a NPC(or a mob) with it and a GUI somewhat similar to a player's wardrobe will show up. Put your skins in the corresponding slots.<br/>
**A:** 2nd solution: Combine AW skin with an item called* Armour Container *in Skinning table just like you would do with an armour or an item. Then put it in NPC's armour slots.

**Q:** What are the commands for this mod?<br/>
**A:** Check here - https://github.com/RiskyKen/Armourers-Workshop/wiki/Commands

# 🔧 Troubleshooting 🔧

**Q:** Skins don't show on a weapon when I hold them and I can't apply skin to them in the Skinning Table!<br/>
**A:** You need to add this item to AW item list. On 1.7.10 hold item in your hand and type a command `/armourers seItemAsSkinnable`<br /> On 1.12.2+ hold item in your hand and type a command `/armourers setItemSkinnable <add|remove>`

**Q:** I entered Beta code, but it saying "Checking..." and nothing happens!<br/>
**A:** You are, most likely, using old Java version. Update your Java!

**Q:** I did that and nothing changed!<br/>
**A:** Make sure your launcher uses latest Java as well!

**Q:** I still don't get it!<br/>
**A:** Maybe <a href="https://www.youtube.com/watch?v=xZfaXHulmKo" target="_blank">this video guide</a> will help you.

**Q:** I installed some shaders and my player model's parts with AW armour disappeared.<br/>
**A:** Try changing `skinTextureRenderOverride` parameter in client.cfg under debug section.

**Q:** The items don't render anywhere.<br/>
**A:** If you have OptiFine installed, try updating it to latest version.

**Q:** Why do my items render in 1st person but not 3rd person or for other people<br/>
**A:** Do you have the "Obfuscate" mod installed? If so this is the cause. They are incompatible.


# Known Incompatibilities

 * Obfuscate
 * TLauncher ( the 3rd party version)