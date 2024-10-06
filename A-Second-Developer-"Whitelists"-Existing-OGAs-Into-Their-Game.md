This scenario describes how a secondary developer wants to allow validated OGAs into their game from an existing developer.

The conditions for this scenario are as follows:
* Developer 1 created OGAs.
* Players of Developer 1's games have been awarded OGAs via Battlepass progress.
* Developer 2 is external to Developer 1, but they want to allow specific OGAs from Developer 1 into their game.

To help visualize the scenario, pretend that Developer 1's game is a one-on-one fighting game and the OGAs are additional fighter characters awarded to players.  Developer 2 is external to Developer 1, but they also develop fighting games.  However Developer 2 wants to allow only specific OGAs into their game that they validate to be compatible with their game engine.  Developer 2 also wants to provide additional data such as mapping information like character animation names and 3D model scale.

## The Solution

Here are the OGA™Hub API functions that can be used to arrive at a solution.
* [/AddAssetData/v1/](https://ogahub.com/API/Docs/AddAssetData/v1/)
* [/GetPlayerWalletContent/v1/](https://ogahub.com/API/Docs/GetPlayerWalletContent/v1/)

To recap briefly, [AddAssetData](https://ogahub.com/API/Docs/AddAssetData/v1/) is an API call which allows a game developer to upload a data file which is linked to an existing asset.  This is a way to amend the existing asset with additional data which can be used in a wide range of scenarios.  In this example, an XML file will be added to provide additional information that is useful to Developer 2's game.  The mere existence of this file also serves the purpose of "whitelisting" the primary asset to be used in their game.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<asset>
  <string name="title" value="Brute Baddie"/>
  <scale x="5.0" y="5.0" z="5.0"/>
  <animation_map>
    <animation source_name="Jump02" dest_name="jump"/>
    <animation source_name="_Attack_Forward" dest_name="punch"/>
    <animation source_name="_Attack_Power05" dest_name="punchUltimate"/>
    <animation source_name="__crouch_down__" dest_name="duck"/>
  </animation_map>
</asset>
```

With the above XML file saved, visit the [/AddAssetData/v1/](https://ogahub.com/API/Docs/AddAssetData/v1/) API doc page.

![image](https://github.com/user-attachments/assets/25c0fbd3-4174-445a-8b2e-732875c8a7a4)

Drag-and-drop the XML file into the box and add the following information:
* parentId: 1
* name: FightingGameAsset

![image](https://github.com/user-attachments/assets/8b2cb612-c900-4ff1-81a2-275f38f187d2)




