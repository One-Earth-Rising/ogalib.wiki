This scenario describes how a secondary developer wants to allow validated OGAs into their game from an existing developer.

The conditions for this scenario are as follows:
* Developer 1 created OGAs™.
* Players of Developer 1's games have been awarded OGAs™ via Battlepass progress.
* Developer 2 is external to Developer 1, but they want to allow specific OGAs™ from Developer 1 into their game.

To help visualize the scenario, pretend that Developer 1's game is a one-on-one fighting game and the OGAs™ are additional fighter characters awarded to players.  Developer 2 is external to Developer 1, but they also develop fighting games.  However Developer 2 wants to allow only specific OGAs™ into their game that they validate to be compatible with their game engine.  Developer 2 also wants to provide additional data such as mapping information like character animation names and 3D model scale.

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

Alongside the XML file, two pieces of information are required:
* The primary/existing OGA™ asset ID
* A name for this XML asset

Since this XML file is additional data to an existing asset, the ID of that asset is required.  Secondly a name will be required for this asset.  This name can be used inside the game code to appropriately load the asset.  In the fighting game scenario, Developer 2 will designate an existing OGA™ as validated when the additional data named "/FightingGameAsset" is present.

With the above XML file saved, visit the [/AddAssetData/v1/](https://ogahub.com/API/Docs/AddAssetData/v1/) API doc page.

![image](https://github.com/user-attachments/assets/592942c9-d741-42e9-8546-42d259ba2b88)

Drag-and-drop the XML file into the box and add the following information:
* parentId: 1
* name: /FightingGameAsset

![image](https://github.com/user-attachments/assets/88c13d76-c29b-4034-bee3-4fd4920558f3)

![image](https://github.com/user-attachments/assets/0ed80fa9-9f1d-43b3-b4cf-352f01c8af24)

On success, the output should be similar to this (numeric IDs and filenames may differ):

![image](https://github.com/user-attachments/assets/f7153588-dacb-4d8f-8fd6-8f7df47aa7e2)

At this point the scenario is solved.  The code in Developer 2's fighting game can call [/GetAssetDataManifest/v1/](https://ogahub.com/API/Docs/GetAssetDataManifest/v1/) with the id = 1 which is the primary asset identifier.  In the data manifest, there should be an item called "/FightingGameAsset" and values such as the URL to download the XML file.  If this file does NOT exist for an OGA™ in the player's wallet, then Developer 2's game will not proceed with downloading the asset and appending it to the fighter selection screen.

## Player Wallet Query

Even though an asset's data manifest can be queried via the [/GetAssetDataManifest/v1/](https://ogahub.com/API/Docs/GetAssetDataManifest/v1/) call, it is more practical to query the data manifest when a player's wallet contents are queried.  The [/GetPlayerWalletContent/v1/](https://ogahub.com/API/Docs/GetPlayerWalletContent/v1/) API call allows for parameters to download the metadata of the OGA™ as well as the added asset data manifest.  Inside this data manifest will be a reference to the XML file in this example.

![image](https://github.com/user-attachments/assets/86324cff-b3a5-48ba-9a04-62093196bece)

Enter the following information to query a player's wallet along with OGA™ metadata and the added asset data manifest.
* playerAccountId: 21448
* getOGAData: ✅
* getAssetDataManifest: ✅

The content of the player's wallet will be downloaded, and within the JSON response will be the OGA™ metadata if it exists as well as the added asset data manifest.  In the output below, the focused area of output is the XML file entry.

![image](https://github.com/user-attachments/assets/0af62702-08e4-49a5-a459-70d0560992fe)

## Player Wallet Content Filtering

The question arises about what if a third game developer adds an asset in the same way as Developer 2 did, and also used the exact same filename.  This issue is addressed by displaying the added asset's "userId" field.  Every developer's OGA™Hub account has an ID that can be found in the Account page under Settings.  This user ID can be used in filtering the player wallet query response.

![image](https://github.com/user-attachments/assets/3a7689fd-7dbc-409d-8687-34873198b142)

A player's wallet could potentially contain thousands of OGAs™ as well as hundreds of additional asset files associated with them.  This is why there are filtering opportunities when querying the player's wallet.  The "assetDataManifestFilterUserId" allows for the filtering of the data manifest that were added by a specific OGA™Hub account.  It is likely that only the current developer's additional assets are relevant to a game, so this field can be used to fetch only the desired asset files.

Filters will be added in the future which will further narrow-down the response such as a name filter by regular expression.

