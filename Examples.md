This page shows examples on how to use PMBS. Please refer to the [Documentation](https://github.com/tdeeb/PaperMarioBattleSystem/wiki/Documentation) for details on the API.

For keeping these examples concise, presume that most values and references shown are already instantiated or defined elsewhere.

## Setting up the BattleManager

1. Instantiate a new BattleManager

`BattleManager battleManager = new BattleManager();`

2. Call Initialize on the BattleManager with the battle properties, Mario and Partner references, and a list of initial BattleEntities you wish to add to battle. For brevity, presume the values shown and passed in are instantiated elsewhere.

`battleManager.Initialize(battleProperties, mario, partner, enemyList);`

Initialize will set the BattleManager's respective fields to the ones passed in. While the list is not required, it allows you to clearly see the initial set of BattleEntities taking part in this battle. Keep in mind that the battle has not started yet.

3. Start the battle

`battleManager.StartBattle();`

The BattleManager will switch to the starting Phase and is usable immediately.

4. Update the BattleManager each frame

`battleManager.Update();`

This will update all BattleEntities in battle and let the battle progress. At this point, everything will be handled within the BattleEntities.

5. When finished with the BattleManager, call CleanUp

`battleManager.CleanUp();`

This will clean up all BattleEntities in the battle, clear all events, and mark the BattleManager as done.

## Defining a BattleEntity

## Creating a new move and sequence

## Adjusting the Damage Formula