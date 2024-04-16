OGA™Hub provides you, the developer, the ability to upload additional assets for general usage in game projects.

The original asset is uploaded for the intent of being used in games as well as being used as the asset that is minted onto the blockchain when the time comes.  In the example of minting, the original asset contains a file or multiple files via NFT+ format such as a GLTF 3D model file with textures.  Once minted, this model file is permanently on the blockchain, and it can no longer be changed.

However as time marches on, developers change, publishers change, game engines change, and data formats change.  New sequels of games could be developed by new studios using updated game engines using the latest data file formats.  It is not possible to change the original asset on the blockchain since that would defeat the purpose of genuine token ownership by players.  What can be done instead is to leverage OGA™Hub and ogalib as a data transmission solution to transfer additional assets that are relevant to the originally minted asset.

Take for example a 3D model asset in FBX format with a specific amount of triangles and texture resolution.  Perhaps in ten years the FBX format becomes deprecated in most game engines, and the texture resolution can be magnitudes larger in the GPUs of the future.  Additionally, the newest tech is being adapted as of the writing of this article into game engines called [Mesh Shaders](https://developer.nvidia.com/blog/introduction-turing-mesh-shaders/). 
 In short, Mesh Shaders can vastly improve rendering performance but it requires meshes to be sliced into smaller meshes so they can be processed in parallel by the graphics device.

![image](https://github.com/One-Earth-Rising/ogalib/assets/151403/116cc294-a180-48a9-8d9d-69aad9ca66d5)

This article is not about Mesh Shaders, but rather that the acknowledgement that data formats will change over a period of time, and there needs to be a solution to the fact that original assets minted onto the blockchain must be "updated".  As mentioned in [[OGA™Hub Asset Processing]], the OGA™Hub servers will begin processing assets uploaded by developers so that individual and targeted asset formats will be available upon request.  For example, a 3D GLTF model can contain its own textures, and the OGA™Hub servers will extract those source textures and process them into suitable texture formats such as Block Compression and mipmaps.

The OGA™Hub servers will interface through an API request called [/AddAssetData](https://ogahub.com/API/Docs/AddAssetData/v1/).  The servers will process the developer's assets and perform the API call to add assets as a special user account.  Any developer can make use of this call to add their own additional assets however they see fit.  So in the example of a future scenario where a Mesh Shader-ready version of an asset is now required by the game engines of the future, the developer can add a new asset file while referencing the original asset's ID value.  Once added successfully, this asset will appear in the list of assets from the [/GetAssetDataManifest](https://ogahub.com/API/Docs/GetAssetDataManifest/v1/) API call.

The documentation page for [/AddAssetData](https://ogahub.com/API/Docs/AddAssetData/v1/) describes all of the requirements, but briefly here is the info required:
* the additional asset file
* a parent asset ID
* a name for the additional asset

## Live Demonstration

Try an example right now.  Here is a link to download a [3D version of a Plague Doctor](https://github.com/One-Earth-Rising/ogalib/raw/main/PrimeDemo/data/Asset/PlagueDoctor3D.glb).  The original Plague Doctor is a 2D skeletal animated character used in two games named SkullPirates and Plague Road Rebirth.

![image](https://github.com/One-Earth-Rising/ogalib/assets/151403/4d83dbf6-07dd-41d1-a0eb-ecbc11994d1d)

_The original blockchain-minted asset as a 2D character in a retro, side-scrolling brawler game._

![image](https://github.com/One-Earth-Rising/ogalib/assets/151403/3e91412e-476d-4dbb-ba9f-7295e3b926cb)

_The new 3D model that can be used in games that are generally rendered in 3D._

In this example, we are uploading a [3D model version](https://github.com/One-Earth-Rising/ogalib/raw/main/PrimeDemo/data/Asset/PlagueDoctor3D.glb) of a Plague Doctor.  With the PlagueDoctor3D.glb file downloaded, proceed to the [/AddAssetData](https://ogahub.com/API/Docs/AddAssetData/v1/) API call.  This API call requires authorization, so make sure that you've signed-in with your OGA™Hub developer account.  This means the additional asset is controlled and linked to your own account, and it will not affect the original developer's asset or account data.

![image](https://github.com/One-Earth-Rising/ogalib/assets/151403/d038b45a-6617-4f0b-8c88-6a527302e8b5)

Next, drag-and-drop the PlagueDoctor3D.glb file into the drop zone, and specify parentId = 1, and name = "3DVersion".  Then hit the Submit button.  You should see a response in the output field below.

![image](https://github.com/One-Earth-Rising/ogalib/assets/151403/01b1f582-6123-4f21-8384-673846e9281f)

Example output:

![image](https://github.com/One-Earth-Rising/ogalib/assets/151403/643d7c2b-e0a8-4e03-82c3-90dab9641e78)

If successfully added, the added asset ID file of the 3D model will be returned in the output (asset ID = 285).  This asset ID will be unique to your OGA™Hub account.  This ID value can be entered directly into [/GetAssetInfo](https://ogahub.com/API/Docs/GetAssetInfo/v1/) API call, and this asset will be available in the original asset's [/GetAssetDataManifest](https://ogahub.com/API/Docs/GetAssetDataManifest/v1/) API call (using asset ID = 1) when accessed through the developer's account.


