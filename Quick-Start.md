# Quick Start

## 1. Prerequisites
For using USS you need a basic modding setup including an Unity project for creating assetbundles, and Visual Studio with a MSC mod project.  
[Download the newest mini dll of USS from here](https://github.com/Moritz448/USS/releases/) and add it to your unity project.
### For usage in game and for coding, you need the [full release from Nexus](https://www.nexusmods.com/mysummercar/mods/5272)!

## 2. Setting up your item
Prepare your item with everything it needs, just as you would use it in the game, with all MonoBehaviours etc. USS will instantiate bought items from the given prefab. Then, drag a USSItem component from the USS assembly you added onto your prefab. USSItem exposes two settings: A bool that controls whether the item can spoil or not, and a float which sets the spoiling multiplicator. This multiplicator applies the same to the item being uncooled, cooled and frozen (with FridgeAPI).

## 3. Setting up your shop