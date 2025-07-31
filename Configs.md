# 📋 | Configs

Here you will find where the config is located, what you can do in it and other useful stuff.

# Main plugin config

The config file is auto-generated and is located at: ``%AppData%\EXILED\Configs\Plugins\s_l_wardrobe\(ServerPortHere).yml`` (``~/.config/EXILED/Configs/Plugins/s_l_wardrobe/(ServerPortHere).yml`` on Linux)

Below is a table explaning the WHOLE config, what option is what variable type, its default value and a description of what it does.

| config                              | type       | default       | description                                                                  |
|-------------------------------------|-----------:|:-------------:|:----------------------------------------------------------------------------:|
| is_enabled                          | bool       | true          | If the plugin is enabled                                                     |
| debug                               | bool       | false         | If debug logging to the server console is enabled                            |
| suit_update_interval                | float      | 0.33          | How often to update suit positions in seconds                                |
|                                                                                                                                                 |
| suits                               | dictionary |               | Define custom suits. Each suit has its own name and list of parts            |
| example_suit                        |            |               | The name of the suit. This is what you will type in the command "suit"       |
| description                         | string     | "Custom Suit" | The description of the suit. This is what you will see when using "listsuits"|
| make_wearer_invisible               | bool       | false         | Makes the wearer completely invisible. And its not like 268, it makes you invisible, but still giving you freedom to interact with doors, shoot guns and have NO visibilty purpleish dark hue effect (or whatever hat does) |
| wearer_type                         | string     | "Human"       | Wearer type for this suit. This means what bone config will the suit use. For more info please read the BoneMapping part of the wiki! |
| parts                               | list       |               | List of parts that make up the suit                                          |
| schematic_name                      | string     | ""            | The name of the schematic that will be binded to the bone                    |
| bone_name                           | string     | "body"        | The name of the bone to attach the schematic to                              |
| position_x                          | float      | 0             | Local position offset X between bone and schematic                           |
| position_y                          | float      | 0             | Local position offset Y between bone and schematic                           |
| position_z                          | float      | 0             | Local position offset Z between bone and schematic                           |
| rotation_x                          | float      | 0             | Local rotation offset X between bone and schematic                           |
| rotation_y                          | float      | 0             | Local rotation offset Y between bone and schematic                           |
| rotation_z                          | float      | 0             | Local rotation offset Z between bone and schematic                           |
| scale_x                             | float      | 1             | Schematic scale, with this you can make the schematic larger or smaller on the X |
| scale_y                             | float      | 1             | Schematic scale, with this you can make the schematic larger or smaller on the Y |
| scale_z                             | float      | 1             | Schematic scale, with this you can make the schematic larger or smaller on the Z |
| hide_for_wearer                     | bool       | false         | Hide the Bone-Schematic from the player wearing the suit (Other players will still see it) |

# BoneMapping

This is the part where you see which rig has what name and whats the name of the hitbox.
| wearer_type                         | bone_name        | hitbox_name              | shortcomment                                                                   |
|------------------------------------:|:----------------:|:------------------------:|:------------------------------------------------------------------------------:|
| Human                               |                  |                          |                                                                                |
|                                     | head             | Head                     |                                                                                |
|                                     | neck             | Neck                     |                                                                                |
|                                     | chest            | Chest                    |                                                                                |
|                                     | body             | SpineMiddle              |                                                                                |
|                                     | hip              | Hip                      |                                                                                |
|                                     | leftarm          | Arm.L                    |                                                                                |
|                                     | rightarm         | Arm.R                    |                                                                                |
|                                     | leftforearm      | Forearm.L                |                                                                                |
|                                     | rightforearm     | Forearm.R                |                                                                                |
|                                     | leftthigh        | Thigh.L                  |                                                                                |
|                                     | rightthigh       | Thigh.R                  |                                                                                |
|                                     | leftleg          | leg.L                    |                                                                                |
|                                     | rightleg         | leg.R                    |                                                                                |
|                                     | lefttoes         | Toes.L                   |                                                                                |
|                                     | righttoes        | Toes.R                   |                                                                                |
| SCP-3114                            |                  |                          |                                                                                |
|                                     | head             | mixamorig:Head           |                                                                                |
|                                     | chest            | mixamorig:Spine          |                                                                                |
|                                     | leftarm          | mixamorig:LeftArm        |                                                                                |
|                                     | rightarm         | mixamorig:RightArm       |                                                                                |
|                                     | leftforearm      | mixamorig:LeftForeArm    |                                                                                |
|                                     | rightforearm     | mixamorig:RightForeArm   |                                                                                |
|                                     | leftthigh        | mixamorig:LeftUpLeg      |                                                                                |
|                                     | rightthigh       | mixamorig:RightUpLeg     |                                                                                |
|                                     | leftleg          | mixamorig:LeftLeg        |                                                                                |
|                                     | rightleg         | mixamorig:RightLeg       |                                                                                |
| SCP-049-2                           |                  |                          |                                                                                |
|                                     | head             | mixamorig:HeadTop_End    |                                                                                |
|                                     | chest            | mixamorig:Spine2         |                                                                                |
|                                     | leftarm          | mixamorig:LeftArm        |                                                                                |
|                                     | rightarm         | mixamorig:RightArm       |                                                                                |
|                                     | leftforearm      | mixamorig:LeftForeArm    |                                                                                |
|                                     | rightforearm     | mixamorig:RightForeArm   |                                                                                |
|                                     | leftthigh        | mixamorig:LeftUpLeg      |                                                                                |
|                                     | rightthigh       | mixamorig:RightUpLeg     |                                                                                |
|                                     | leftleg          | mixamorig:LeftLeg        |                                                                                |
|                                     | rightleg         | mixamorig:RightLeg       |                                                                                |
| SCP-173                             |                  |                          |                                                                                |
|                                     | body             | Center                   |                                                                                |
|                                     | head             | Heads                    |                                                                                |
|                                     | tophead          | Top head                 |                                                                                |
|                                     | backarm          | Little arm               |                                                                                |
|                                     | leftarmup        | Arm pair 1               |                                                                                |
|                                     | leftarmdown      | Arm pair 2               |                                                                                |
|                                     | rightarm         | Big arm                  |                                                                                |
|                                     | backleg          | Big leg                  |                                                                                |
|                                     | rightleg         | Middle leg               |                                                                                |
|                                     | leftleg          | Little leg               |                                                                                |
|                                     | frontpelvis      | Front pelvis             |                                                                                |
| SCP-939                             |                  |                          |                                                                                |
|                                     | chest            | Hitbox (9)               |                                                                                |
|                                     | stomach          | Hitbox (8)               | Same name as LeftLegUpper - prevents LeftLegUpper binding                      |
|                                     | leftshoulder     | Hitbox (10)              | Same name as Head hitbox - prevents Head binding                               |
|                                     | leftarm          | Hitbox (13)              |                                                                                |
|                                     | leftforearm      | Hitbox (14)              |                                                                                |
|                                     | lefthand         | Hitbox (17)              |                                                                                |
|                                     | rightshoulder    | Hitbox (11)              |                                                                                |
|                                     | rightarm         | Hitbox (12)              |                                                                                |
|                                     | rightforearm     | Hitbox (15)              |                                                                                |
|                                     | righthand        | Hitbox (16)              |                                                                                |
|                                     | leftthighupper   | Hitbox                   |                                                                                |
|                                     | leftthighlower   | Hitbox (1)               |                                                                                |
|                                     | rightthighupper  | Hitbox (2)               |                                                                                |
|                                     | rightthighlower  | Hitbox (3)               |                                                                                |
|                                     | leftlegfoot      | Hitbox (6)               |                                                                                |
|                                     | rightlegupper    | Hitbox (4)               |                                                                                |
|                                     | rightleglower    | Hitbox (5)               |                                                                                |
|                                     | rightlegfoot     | Hitbox (7)               | Same name as Pelvis and LefLegLower - prevents Pelvis and LeftLegLower binding |
| SCP-096                             |                  |                          |                                                                                |
|                                     | root             | Hitbox                   | 096's only hitbox                                                              |
| SCP-049                             |                  |                          |                                                                                |
|                                     | root             | Hitbox                   | 049's only hitbox                                                              |
| SCP-106                             |                  |                          |                                                                                |
|                                     | chest            | Capsule                  | 106's every hitbox named CAPSULE (like why)                                    |