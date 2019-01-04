# Developer Documentation
## Package File Structure
![](https://i.imgur.com/ZgCeWZ3.png)
## root.smd Info
### Description
The root.smd file is what the launcher uses to generate the resourcepacks and comptability IDs for `CustomModelData` and such. 
### Example
Format:<br />
`packname\resourcepack\models\item\vanilla_item.smgen|block/smgen_parent_model`<br />
Real World Example:<br />
1 `thermal_expansion\models\item\dropper.smgen|block/dropper`<br />
2 `thermal_expansion\models\item\command_block.smgen|block/command_block`<br />
3 `thermal_expansion\models\item\diamond_pickaxe.smgen|item/diamond_pickaxe`
## model.smgen Info
### Description
The model.smgen file is what replaces the file you use for your `CustomModelData` overrides normally. The launcher uses this to grab the `CustomModelData` IDs.
### Example
Format:<br />
`custom_id|model/path`<br />
Real World Example:<br />
1 `thermal_expansion:copper_ore|block\thermal_expansion/copper_ore`<br />
2 `thermal_expansion:tin_ore|block\thermal_expansion/tin_ore`
## How to use in your function
### Explanation
Being that this launchers main focus is to make packs uploaded to it compatible it is important that you, the content creator, understand how to use this in your functions. First, there are some tips to keep your things from conflicting:<br />
* Prefix your custom IDs
* Prefix your scoreboards and tags
* Use subfolders for models, textures, functions, etc to keep from having conflicting names
Second, instead of using numerical IDs for your `CustomModelData`, ex: `CustomModelData:1`, use `CustomModelData:|custom_id|`. Minecraft won't recognize this but the launcher will find all of them and replace them with their own number so that no other pack will have any issues with it. The `|custom_id|`s will only be replaced if they are in a `.smgen` in the resourcepack portion.
### Full Example
`give @a dropper{CustomModelData:|thermal_expansion:copper_ore|} 1`<br />
`execute as @a if entity @s[nbt={SelectedItem:{id:"minecraft:dropper",tag:{CustomModelData:|copper_ore|}}}] run say found`