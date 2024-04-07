If you want to position your shop using the builtin USS commands, you need to complete all steps to get your shop into the game. For the transform values of the shop, just enter 0,0,0.  

Then, when youre in-game, open the mod console and type `uss list` to display all loaded USS shops. Next to the shop name it will display you an index you need for the next step.  

`uss move [index]` parents a shop back to store_inside so you can move it around with Dev Toolset. After you finish, copy over the transform values to your shop prefab and rebuild your AssetBundle.