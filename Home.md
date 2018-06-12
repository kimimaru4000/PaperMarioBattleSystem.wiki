Welcome to the PaperMarioBattleSystem wiki! Here's where you can find a brief outline of the system's core components and how it works.

_This wiki is currently a WIP. This message will be removed once it's done._

## BattleManager
### Overview
The BattleManager is the core of the battle system and keeps everything together. It contains all the BattleEntities in battle and facilitates handling the battle by determining who goes next based on the information it has. BattleEntities are grouped by **EntityType** (Player, Enemy, Neutral) in the **AllEntities** Dictionary contained within the BattleManager.

You can obtain a lot of information from it, including all BattleEntities of a certain type (Ex. Player, Enemy), how many BattleEntities are in battle, and more. **BattleManagerUtils** is a separate static class that contains a set of helper methods you can use to help retrieve the information you want, such as filtering a set of BattleEntities by HeightState.

### Phases

The BattleManager handles turn order through a concept called **Phases**:
* Each Phase of battle corresponds to a particular EntityType, and the Phase ends when all BattleEntities of that type are out of turns.
  * For example, the start of battle is the Player Phase, so after all players (Mario and his Partner) move, it switches to the Enemy Phase.
* The **PhaseOrder** array defines the order in which EntityTypes go. Even if no BattleEntities of a particular EntityType currently exist in battle, you will need to have their EntityType in this array for them to have a chance to move when added.
* A **Phase Cycle** occurs when all EntityTypes have finished their Phases and the Phase Order wraps back to the starting Phase. Many important events, such as Status Effects, take place at the start of a Phase Cycle. The **PhaseCycleCount** property indicates how many Phase Cycles occurred since the start of battle - this value is 0 on the very first Phase.

The current BattleEntity taking a turn can be retrieved with the **EntityTurn** property. When the **TurnEnd()** method is called, the BattleManager will scan through all BattleEntities in the current Phase, see who has turns remaining, and set EntityTurn to that BattleEntity. If none are available, it will then switch to the next Phase.

### Additional Information

The **Properties** field allows you to set information about the battle, such as whether it's a Dark battle or if Mario's party can run from the battle. Not all of these properties may work just by setting them. For example, look at **BattleDarknessObj** for the functional side of Dark battles (preventing Mario and company from targeting enemies with insufficient light) and **LightingManager** for the visual side of them. This is done to let the BattleManager serve its purpose efficiently and prevent other features from being tied directly to it.

You can have as many BattleManagers as you want and move BattleEntities between them.

* Initialize the BattleManager with **Initialize(BattleProperties, BattleMario, BattlePartner, List<BattleEntity>)**. This will automatically add the BattleEntities provided to the battle.
* **AddEntity(BattleEntity, int?, bool)** can be used to add a BattleEntity to battle. There is also a similar method for adding multiple BattleEntities. You can subscribe to the **EntityAddedEvent** to see when a BattleEntity was added to battle.
* **RemoveEntity(BattleEntity, bool)** similarly can be used to remove a BattleEntity from battle. There is also a similar method for removing multiple BattleEntities. You can subscribe to the **EntityRemovedEvent** to see when a BattleEntity was removed from battle.
* **StartBattle()** will officially begin a battle, and **EndBattle(BattleResults)** will end the battle with the result provided. There is a **BattleStartedEvent** and a **BattleEndedEvent** you can subscribe to, which is called when the battle starts and ends, respectively.
* Call **Update()** on the BattleManager each frame you want it to update. 

## BattleEntity
### Overview
A BattleEntity represents a character taking part in battle. It has a reference to the **BattleManager** it's part of and has a **BattleIndex** corresponding to its relativity to other BattleEntities of the same **EntityType**. 

Among its contents include **Stats**, **BattleEntityProperties**, its **HeightState**, **BattlePosition**, and how many turns it used this Phase Cycle as well as the max number of turns it has each Phase Cycle.

### BattleIndex
A BattleIndex isn't always unique. If you add the first two Enemies to battle, the first one added will have a BattleIndex of 0 and the second will have a BattleIndex of 1, unless specified otherwise. The same logic applies for other EntityTypes, so if you also added Mario and his Partner to battle, in that order, they would have BattleIndices of 0 and 1, respectively.

There are rare cases where two or more BattleEntities of the same EntityType have the same BattleIndex, and the battle system supports it. For example, a Yux creates several Mini-Yux with the same BattleIndex as itself. In these cases, the order is resolved by BattlePosition: left-to-right for Enemies, and right-to-left for Players. If X positions are the same, it's ordered by top-to-bottom. If Y positions are also the same, the relative order is undefined, allowing either BattleEntity to be considered first.