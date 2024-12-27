# Basic Model

The advanced skin allows combine multiple skin of the part type to a complex skin.

So first we needs create a skin of the part type by the `armourer`, and the put that skins in your inventory. 

## Building

Place the advanced skin builder block in the Minecraft.

And then right click to open the GUI.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/41b72ff8-4465-412e-a910-97c8c6aa6989">

Click the skin type name on the top right to change the skin type you needs.

> [!WARNING]
> Change the skin type will clear all contents

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/6b1453f0-ce49-4ebb-9ab5-582702b238a5">

After change skin type, we see have some default root nodes.

The root node will automatic bind to the bone, so we can't change the name or remove it.

Use the mouse right click in the node tree (at arrow) to open the node menu.

- Add Node: Add a new child node in selected node.
- Copy Node: Copy the selected node and child nodes to the pasteboard.
- Paste Node: Paste a node from the pasteboard.
- Duplicate Node: Duplicate selected node in current hierarchy, only work when selected a child node. 
- Move Up: Move the selected node level to up.
- Move to Top: Move the selected node level to top.
- Move Down: Move the selected node level to down.
- Move to Bottom: Move the selected node level to bottom.

> [!TIP]
> When node only one part, don’t need a child node.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/ceb04f94-8672-4ad8-b660-1568686363e8">
<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/594bc935-573c-46b4-91c4-03851c9610ef">

And then we need to choose a skin of part type for the node.

1. The node name, click to change it when a child node.
2. The skin of part type of node, click to open menu.
3. The translate of node, click slider to change it.
4. The rotate of node, click slider to change it.
5. The scale of node, click slider to change it.
6. Set false will disable rendering.
7. Set true will mirror the rendering.
8. Set skin from `block bench model`.
9. Set skin to none.
10. Set skin from inventory.
11. Set skin from history.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/22a76503-e9d0-42a3-970e-8c28b30bf6c3">

Enter the name and description of the skin on the left of the GUI.

Config the skin properties on the right (at arrow) of the GUI.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/a9ac16f9-18da-470d-9a75-d78e1a6c8b3c">

Export your model into inventory with with shortcut `CTRL + E` or `CMD + E`.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/82bb03ea-943d-435b-8da4-e4a4e4bf97b1">

Now, enjoy it.

# Block Bench Model

The advanced skin allows importing some `block bench model`(extension `.bbmodel`) into advanced skin builder.

Of course your needs abide by some [bone conventions](#bone-conventions) and [bone restrictions](#bone-restrictions).

### Import

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/0bfed48d-ecdf-4f49-a063-552e0f73f2e6">

Put your `.bbmodel` files in the `<game dir>/armourers_workshop/model-imports` directory.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/3eae6aea-6c07-47df-958b-1a1f57a176ba">

Place the advanced skin builder block in the Minecraft.

And then right click to open the GUI.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/41b72ff8-4465-412e-a910-97c8c6aa6989">

Click the skin type name on the top right to change the skin type you needs.

And then open the model picker dialog with shortcut `CTRL + I` or `CMD + I`.

> [!WARNING]
> Change the skin type will clear all contents

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/c7db892c-0372-4309-ab46-4d1ba60ede60">

Select the model file you needs, the interactive same the skin library.

After select the model file, click the `OK` button to start importing.

> [!TIP]
> The selected model file must abide by [bone conventions](#bone-conventions) of the skin type.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/10c8f23e-aa98-4943-9e69-bc795212584d">

Check the import status of each node in the node tree view.

Your can change the model of the node by left of the node name.

For bones that do not abide by bone conventions, its will be added to the static node.

> [!WARNING]
> The static node not supported in skin rendering.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/8ca824c5-dd38-4743-a5cd-64cfdc106636">

Enter the name and description of the skin on the left of the GUI.

Config the skin properties on the right (at arrow) of the GUI.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/a3ca61a0-f34b-4c5f-8044-f858f819d38e">

Export your model into inventory with with shortcut `CTRL + E` or `CMD + E`.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/f53941b4-3750-4017-ae44-9e9a35e1ade2">

Now, enjoy it.

### Bone Conventions
| Bone Name | Node Name |
|-----------|-----------|
|Head|Root - Head|
|Chest|Root - Chest|
|Torso|Root - Torso|
|Skirt|Root - Skirt|
|Arm_L|Root - Left Arm|
|Arm_R|Root - Right Arm|
|Hand_L|Root - Left Hand|
|Hand_R|Root - Right Hand|
|Thigh_L|Root - Left Thigh|
|Thigh_R|Root - Right Thigh|
|Leg_L|Root - Left Leg|
|Leg_R|Root - Right Leg|
|Foot_L|Root - Left Foot|
|Foot_R|Root - Right Foot|
|Wing_L|Root - Left Wing|
|Wing_R|Root - Right Wing|
|Phalanx_L|Root - Left Phalanx|
|Phalanx_R|Root - Right Phalanx|

Template file: [bipped.bbmodel](../blob/develop/web/doc/template/bipped.bbmodel?raw=true)

Supported Skin Type: `Head`/`Chest`/`Feet`/`Legs`/`Wings`/`Outfit`

| Bone Name | Node Name |
|-----------|-----------|
|Head|Root - Head|
|Neck|Root - Neck|
|Chest|Root - Chest|
|Thigh_LF|Root - Left Front Thigh|
|Thigh_RF|Root - Right Front Thigh|
|Thigh_LB|Root - Left Hind Thigh|
|Thigh_RB|Root - Right Hind Thigh|
|Leg_LF|Root - Left Front Leg|
|Leg_RF|Root - Right Front Leg|
|Leg_LB|Root - Left Hind Leg|
|Leg_RB|Root - Right Hind Leg|
|Tail|Root - Tail|

Template file: [horse.bbmodel](../blob/develop/web/doc/template/horse.bbmodel?raw=true)

Supported Skin Type: `Horse`


| Bone Name | Node Name |
|-----------|-----------|
|Body|Root - Body|

Supported Skin Type: `Minecart`

| Bone Name | Node Name |
|-----------|-----------|
|Body|Root - Body|
|Paddle_L|Root - Left Paddle|
|Paddle_R|Root - Right Paddle|

Supported Skin Type: `Boat`

| Bone Name | Node Name |
|-----------|-----------|
|Arrow|Root - Arrow|
|Frame0|Root - Frame 0|
|Frame1|Root - Frame 1|
|Frame2|Root - Frame 2|
|Frame3|Root - Frame 3|

Supported Skin Type: `Bows`

| Bone Name | Node Name |
|-----------|-----------|
|Hook|Root - Hook|
|Frame0|Root - Rod|
|Frame1|Root - Rod (Cast)|

Supported Skin Type: `Fishing Rod`

### Bone Restrictions

<img width="724" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/02f5f62d-6846-4e22-b677-e951fb06ed4c">

The convention bone needs to set the **correct** `pivot`, and we will use the `pivot` as the origin point of the bone.

The convention bone will ignore any rotation when import, but you can still rotate it for testing and previewing model.


> [!TIP]
> The bipped `Chest` and `Torso` bone pivot always move up (0, 6, 0), so you need to move down (0, 6, 0). 

> [!TIP]
> If you need to rotate a convention bone, you must add a child bone and then rotate it.

### Texture

<img width="833" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/0df11d5c-5633-4e4a-8088-6ef107820d34">

For the animated texture, you need add animated texture and config it in your block bench project.

<img width="813" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/ac5c5f4f-9868-4522-9f31-640c6120f80b">

For the lighting texture, you can add the suffix to file name.

| suffix | feature |
|--------|---------|
| _e     | self-emissive texture (multiple textures: you also can set render mode to emissive) |
| _s     | specular map texture |
| _n     | normal map texture |

For the particle texture, currently not supported.

### Animation

> [!WARNING]
> You can't add animation to the main bone

Autoplay Animaton
| animation name | function |
|------|------|
| idle | play when no action |
| walk | play when walk |
| run  | play when run | 
| jump | play when jump |
| sneak | play when sneak |
| swim | play when swim |
| fly | play when fly |
| fall_fly | play when fall fly |
| ride | play when ride |
| boat | play when drive boat |
| crawl | |
| climb | |

Manual play animation

`/armourers animation entity @e play <animation name> <play count>`

`/armourers animation block x y z play <animation name> <play count>`

`/armourers animation entity @e stop [animation name]`

`/armourers animation block x y z stop [animation name]`


