## 1. Prerequisites
For using USS you need a basic modding setup including an Unity project for creating assetbundles, and Visual Studio with a MSC mod project.  
[Download the newest mini dll of USS from here](https://github.com/Moritz448/USS/releases/) and add it to your unity project.  
**For usage in game and for coding, you need the [full release from Nexus](https://www.nexusmods.com/mysummercar/mods/5272)!**

## 2. Setting Up Your Item
Prepare your item prefab as you need it. Add an USSItem component to it, where you can tweak a bool that controls spoiling, and a float which sets the spoiling multiplicator. This multiplicator applies the same to the item being uncooled, cooled and frozen (with FridgeAPI).  

![Item setup](https://github.com/Moritz448/USS/blob/master/Github_Images/item.png)

## 3. Setting Up Your Shop
An USS shop consists of an empty gameobject with a (box) collider (not a trigger) with an itemshop script.  
In the script you have to set up the following fields:  
* Shop ID, needed for saving and loading, has to be unique
* Item name to be displayed as you look at the shop, the bought item name is just the name of the item prefab
* Item price
* Shop position and rotation (relative to the store_inside gameobject), see also [tweaking the shop position ingame](https://github.com/Moritz448/USS/wiki/Positioning-Shops-With-Commands)
* Item prefab to be spawned when you buy items from the shop
* Spawn in bag (true/false) - decides whether the item spawns in a bag (recommended for small items) or on the floor in front of the counter (for bigger items)  

![Shop setup](https://github.com/Moritz448/USS/blob/master/Github_Images/shop.png)

## 4. Filling Your Shop With Items
Those items are only needed to display on the shop shelf, therefore they only need a mesh and a texture. Parent the items to your shop. The name of the items doesn't matter at all, they will be hidden (as you buy items) in the hierarchy order. Below you can see an example hierarchy for a shop. When you stack up items, remeber to adjust the hierarchy accordingly so the top items get taken first - otherwise the remaining items would be in the air. 

![Unity hierarchy](https://github.com/Moritz448/USS/blob/master/Github_Images/shop_hierarchy.png)  

## 5. Building Your AssetBundle
Add the shop prefab to your AssetBundle. The item prefab gets added automatically when it is linked to the shop.

## 6. Adding Your Shop to the Game
In your mod onLoad function, instantiate the shop from your prefab. That's all it takes, the shop behaviour will do the remaining stuff including positioning the shop, hooking into the FSM etc.  
However, if you want to use the inbuilt saving system from USS, you need to call `shopGO.GetComponent<ItemShop>().LoadShop(this);` in PostLoad, and `shopGO.GetComponent<ItemShop>().SaveShop(this)` in OnSave.

## 7. Custom Actions on Events
USS offers the ability to execute user-specified actions on specific events, for example when you buy an item, or when the shop restocks. For more information on that, please read [Custom Actions on Events](https://github.com/Moritz448/USS/wiki/Custom-Actions-on-Events).