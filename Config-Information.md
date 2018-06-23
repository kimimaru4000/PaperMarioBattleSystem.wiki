You can configure the initial battle in PMBS to your liking with an XML config file named **PMBSConfig.xml**. PMBS looks for this file in either the executable's directory or the root of the **Content** folder. This config file is not necessary for PMBS to run; if the config can't be loaded, a default battle is initialized.

**At any time, you can reload the battle from the config file by pressing `LeftCtrl + R` after enabling debug features with `LeftCtrl + D`.** This allows you to make changes to the config and test them without having to exit the game.

The battle's configuration settings are within a root **Battle** node. **The config is not case-sensitive**, meaning a node named "battle" will work as well.

The root Battle node has the following children nodes which have their own sets of attributes. The attribute type is listed next to the attribute name:

* BattleProperties
  * BattleSetting - BattleGlobals.BattleSettings 
  * Runnable - bool
* BattleEntity
  * Type - string; name of the BattleEntity Type. "Mario" to set Mario's information
  * Constructor parameters (names and types vary)
  * HP - int
  * FP - int
  * Attack - int
  * Defense - int
  * Rank (Partner-exclusive) - int (range: 1-3)
  * Boots (Mario-exclusive) - int (range: 1-3)
  * Hammer (Mario-exclusive) - int (range: 1-3)
  * SP (Mario-exclusive) - int

Stat information for BattleEntities is optional; for excluded stats, it will use the default value of that stat that the BattleEntity has (Ex. 1 Defense for Koopa Troopas, Normal boots for Mario).
BattleEntity nodes have the following children nodes with the following attributes:

* Item
  * Type - string; name of the Item Type
  * Constructor parameters (names and types vary)
* Badge
  * Type - string; name of the Badge Type
  * Constructor parameters (names and types vary)

For Mario and Partners, the items and Badges will be added to the Inventory, and the Badges will be equipped to the respective character. As Enemies can hold only one Item or Badge, the last one defined will be the one that is held.

The order of the constructor parameters defined does not matter, as the config will find the correct order based on what was given to it. The constructor with the highest parameter count is the one used.

**To perform Action Commands, you must add the Lucky Star item to the player inventory.**

# Example

Let's define a battle with the following information:
* A Dark battle that can be run from
* Mario with 37 HP, 8 FP, 2 Defense, and Super Boots
* Goombario with the Quick Change badge equipped
* A Life Shroom and Volt Shroom in the player Inventory
* A Gulpit holding a Power Plus badge
* Two Gulpit's Rocks: one large and one small
* The Lucky Star item in the player inventory, enabling Action Commands

Our config would look like this:

```
<?xml version="1.0" encoding="utf-8" ?>
<Battle>
  <BattleProperties BattleSetting="Dark" Runnable="true"></BattleProperties>
  <BattleEntity Type="Mario" HP="37" FP="8" Defense="2" Boots="2">
    <Item Type="LifeShroom"></Item>
    <Item Type="VoltShroom"></Item>
    <Item Type="LuckyStar"></Item>
  </BattleEntity>
  <BattleEntity Type="Goombario" HP="37" FP="8" Defense="2" Boots="2">
    <Badge Type="QuickChangeBadge"></Badge>
  </BattleEntity>
  <BattleEntity Type="Gulpit">
    <Badge Type="PowerPlusBadge"></Badge>
  </BattleEntity>
  <BattleEntity Type="GulpitsRock" bigRock="true"></BattleEntity>
  <BattleEntity Type="GulpitsRock" bigRock="false"></BattleEntity>
</Battle>
```