# Basic Model

Coming soon...

# Block Bench Model

The advanced skin allows your importing some `block bench model`(extension `.bbmodel`) into advanced skin builder.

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

<img width="854" alt="image" src="https://github.com/Armourer s-Workshop/Armourers-Workshop/assets/6903353/c7db892c-0372-4309-ab46-4d1ba60ede60">

Select the model file you needs, the interactive same the skin library.

After select the model file, click the `OK` button to start importing.

> [!TIP]
> Your selected model file must abide by [bone conventions](#bone-conventions) of the skin type.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/10c8f23e-aa98-4943-9e69-bc795212584d">

Check the import status of each node in the node tree view.

Your can change the model of the node by left of the node name.

For bones that do not abide by bone conventions, its will be added to the static node.

> [!WARNING]
> Currently the static node not supported in skin rendering.

<img width="854" alt="image" src="https://github.com/Armourers-Workshop/Armourers-Workshop/assets/6903353/8ca824c5-dd38-4743-a5cd-64cfdc106636">

You can enter the name and description of the skin on the left of the GUI.

You can config the skin properties on the right (at arrow) of the GUI.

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

For the lighting texture, your need add normal texture and rename it use main texture name + `_s`.

For the particle texture, currently not supported.

### Animation

Coming soon...

