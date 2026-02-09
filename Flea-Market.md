## 1. Prerequisites
For using USS you need a basic modding setup including an Unity project for creating assetbundles, and Visual Studio with a MSC mod project.  
[Download the newest mini dll of USS from here](https://github.com/Moritz448/USS/releases/) and add it to your unity project.  
**For usage in game and for coding, you need the [full release from Nexus](https://www.nexusmods.com/mysummercar/mods/5272)!**

## 2. Setting Up Your Item
Prepare your item prefab as you need it. Ideally you give it a rigidbody and some sort of collider, also set it to layer 19 (Parts) and tag ITEM to make it pickable.

## 3. Setting Up Your Shop
An USS flea market shop consists of an empty gameobject with a (box) collider (not a trigger) with a `FleamarketShop`component.  
In the component you have to set up the following fields:  
* Shop ID, needed for saving and loading, has to be unique
* Item name to be displayed as you look at the shop, the bought item name is just the name of the item prefab
* Item prefab to be spawned when you buy items from the shop
* Item size (see below for more info)
* Availability chance (see below for more info)
* Chained chance (see below for more info)
* Price settings (see below for more info)
* Maximum resale price for which the item will sell when the player attempts to resell it in the flea market (vanilla items have this too)

![Shop setup](https://github.com/Moritz448/USS/blob/master/Images/fleamarketshop.png)

### Item size
The flea market has 4 different shelf sizes you can choose from. See the following illustration:

![Fleamarket Shelf sizes](https://github.com/Moritz448/USS/blob/master/Images/fleamarket_shelfsizes.png)

By choosing ItemSize in your shop prefab, you decide where the items will spawn. Please note that shops with size set to `Small` can also spawn in `Medium` shelfs.

Box collider sizes for the different shelves are as following:
* Small: `X0.7 Y0.25 Z0.3`
* Medium: `X0.7 Y0.357 Z0.3`
* Large: `X0.7 Y0.5 Z0.3`
* Full Shelf: `X0.7 Y1.324 Z0.58`

I strongly recommend you sticking to those sizes as they match the shelves exactly. For reference, you can get the exported shelf and cubes of the shelf sizes [here](https://github.com/Moritz448/USS/blob/master/shelves.fbx)

### Item availability
Since the flea market sells used items brought there by individuals (like the player can do), not every item is available (in the same amount) regularly. Therefore the FleamarketShop has a setting to choose the chance of an item to spawn. It attempts to spawn new items every Saturday at 00:00, deleting the current stock and rerolling.

The first item (of your max stock, determined by the child count of the shop gameobject) gets spawned with a chance of **P = AvailabilityChance**. For subsequent items, it depends on whether ChainedChance is true or not.

If it is true, the chance of an item to spawn is **P = AvailabilityChance<sup>(previously spawned items) + 1</sup>**. So for example, your AvailabilityChance is 0.2 (20%) and you have 3 children to the shop. Then the first item will spawn with 20% chance (0.2<sup>1</sup>). The second item will spawn with 4% chance (0.2<sup>2</sup>), and the third with 0.8% (2<sup>3</sup>).

If ChainedChance is false, each item will have the same chance to spawn, so the chance for at least one item to spawn is **P = AvailabilityChance * ChildCount**.


### Price settings and price dynamics
Price is determined by base price, scarcity factor and a randomness range. 
Base price is the minimum price an item will cost (disregarding randomness factor) and is exactly what your item will always cost when you set scarcity 
factor to 1 and randomness range to 0. 

Scarcity factor is multiplied with the difference of items in stock and theroetical maximum. 

Randomness range just picks a random number in between +RandomnessRange and -RandomnessRange and adds that number to the price to give some variation.

Price is calculated by the following formula:

`ItemPrice = BasePrice + RoundToInt(ScarcityFactor * Max(maxStock - actualStock - 1, 0)) + Round(Random(-RandomnessRange, RandomnessRange))`


## 4. Filling Your Shop With Items
Those items are only needed to display on the shop shelf, therefore they only need a mesh and a texture. Parent the items to your shop. The name of the items doesn't matter at all, they will be hidden (as you buy items) in the hierarchy order. Below you can see an example hierarchy for a shop. When you stack up items, remeber to adjust the hierarchy accordingly so the top items get taken first - otherwise the remaining items would be in the air. 

![Unity hierarchy](https://github.com/Moritz448/USS/blob/master/Images/fleamarket_hierarchy.png)  

## 5. Building Your AssetBundle
Add the shop prefab to your AssetBundle. The item prefab gets added automatically when it is linked to the shop.

## 6. Adding Your Shop to the Game
In your mod OnLoad function, instantiate the shop from your prefab. That's all it takes, the shop behaviour will do the remaining stuff including positioning the shop, hooking into the FSM etc.  
However, if you want to use the inbuilt saving system from USS, you need to call `shopGO.GetComponent<FleamarketShop>().LoadShop(this);` in PostLoad, and `shopGO.GetComponent<FleamarketShop>().SaveShop(this)` in OnSave.

## 7. Custom Actions on Events
USS offers the ability to execute user-specified actions on specific events, for example when you buy an item, or when the shop restocks. For more information on that, please read [Custom Actions on Events](https://github.com/Moritz448/USS/wiki/Custom-Actions-on-Events).