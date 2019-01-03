# Developer Documentation
## Package File Structure
![](https://i.imgur.com/ZgCeWZ3.png)
## root.smd Info
### Description
The root.smd file is what the launcher uses to generate the resourcepacks and comptability IDs for `CustomModelData` and such. 
### Example
Format:<br />
`packname\resourcepack\models\item\vanilla_item.smgen|block\smgen_parent_model`<br />
Real World Example:<br />
1 `thermal_expansion\models\item\dropper.smgen|block\dropper`<br />
2 `thermal_expansion\models\item\command_block.smgen|block\command_block`<br />
3 `thermal_expansion\models\item\diamond_pickaxe.smgen|item\diamond_pickaxe`
## model.smgen Info
### Description
The model.smgen file is what replaces the file you use for your `CustomModelData` overrides normally. The launcher uses this to grab the `CustomModelData` IDs.
### Example
Format:<br />
`custom_id|model\path`<br />
Real World Example:<br />
1 `thermal_expansion:copper_ore|block\thermal_expansion\copper_ore`<br />
2 `thermal_expansion:tin_ore|block\thermal_expansion\tin_ore`