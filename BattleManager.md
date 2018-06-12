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