# 📋 | Configs

Here you will find where the config is located, what you can do in it and other useful stuff.

# Main plugin config

The config file is auto-generated and is located at: ``%AppData%\EXILED\Configs\Plugins\s_l_wardrobe\(ServerPortHere).yml`` (``~/.config/EXILED/Configs/Plugins/s_l_wardrobe/(ServerPortHere).yml`` on Linux)

The Suit and Weapon Configs are generated and located at: ``%AppData%\Exiled\Configs\SLWardrobe\Suits|Weapons`` or on linux: ``~/.config/Exiled/Configs/SLWardrobe/Suits|Weapons``

Below is a table explaning the WHOLE config, what option is what variable type, its default value and a description of what it does.

# sl_wardrobe Config.

| Config                              | type       | default       | Description                                                                  |
|-------------------------------------|-----------:|:-------------:|:----------------------------------------------------------------------------:|
| is_enabled                          | bool       | true          | If the plugin is enabled                                                     |
| debug                               | bool       | false         | If debug logging to the server console is enabled                            |
| check_for_updates                   | bool       | true          | Checks if the Main plugin has been updated.                                  |
| update_interval                     | float      | 0.33          | How often (seconds) to poll held items for weapon detection. Does not effect suit smoothness |
| lod_distance                        | float      | 0             | Maximum distance (meters) at which other players can see cosmetics. 0 = always visible |
| lod_check_interval                  | float      | 0.75          | How often (seconds) LOD visibility is checked per user.                      |
| ssss                                | list       |               | The Server Specific setting System Configuration                             |
| enabled                             | bool       | true          | Enable SSS integration (shows settings in player's server settings menu)     |
| allow_suit_toggle                   | bool       | true          | Allow players to toggle their own suit visibility                            |
| allow_lod_control                   | bool       | true          | Allow players to control their personal cosmetic render distance             |
| min_lod_distance                    | float      | 15            | minimum LOD distance players can set.                                        |
| max_lod_distance                    | float      | 200           | maximum LOD distance players can set.                                        |

# SLWardrobe Suit Config.

| Config                              | type       | default       | Description                                                                  |
|-------------------------------------|-----------:|:-------------:|:----------------------------------------------------------------------------:|
| name                                | string     | ""            | Sets the Name of the suit                                                    |
| description                         | string     | "Custom suit:"| Sets the description of the suit                                             |
| make_wearer_invisible               | bool       | false         | If wearing the suit will hide the player model                               |
| wearer_type                         | string     | "Human"       | Wearer type for this suit. This means what bone config will the suit use. For more info please read the BoneMapping part of the wiki! |
| dynamic_scale                       | bool       | false         | If the suit will scale with the player                                       |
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

# SLWardrobe Weapon Config.

| Config                              | type       | default       | Description                                                                  |
|-------------------------------------|-----------:|:-------------:|:----------------------------------------------------------------------------:|
| name                                | string     | ""            | Sets the Name of the suit                                                    |
| description                         | string     | "Custom Weapon:"| Sets the description of the suit                                           |
| detection                           | list       |               | What item the weapon is going to be assigned to                              |
| type                                | string     | VanillaItem   | if it's a VanillaItem or a CustomItem                                        |
| identifier                          | string     | ""            | VanillaItem = ItemType names (Flaslight, GunCOM15..) CustomItem = CI's ID or name |
| custom_item_source                  | string     | ''            | If it's an Exiled Custom Item, LabAPI, or UCI.                               |
| attach_bone                         | string     | "rightforearm"| The name of the bone to attach the weapon to                                 |
| wearer_type                         | string     | "Human"       | Wearer type for this suit. This means what bone config will the suit use. For more info please read the BoneMapping part of the wiki! |
| parts                               | list       |               | List of parts that make up the suit                                          |
| schematic_name                      | string     | ""            | The name of the schematic that will be binded to the bone                    |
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
| static                              | bool       | false         | if the schematic should track the weapon location                            |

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