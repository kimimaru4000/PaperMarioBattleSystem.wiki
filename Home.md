Welcome to the PaperMarioBattleSystem wiki! Here's where you can find a brief outline of the system's core components and how it works.

_This wiki is currently a WIP. This message will be removed once it's done._

## BattleManager
The BattleManager is the core of the battle system and puts everything together. It contains all the BattleEntities in battle and facilitates handling the battle by determining who goes next based on the information it has. You can obtain a lot of information from it, including all BattleEntities of a certain type (Ex. Player, Enemy), how many BattleEntities are in battle, and more. **BattleManagerUtils** is a set of helper methods to obtain even more information.

The **Properties** field allows you to set information about the battle, such as whether it's a Dark battle or Mario's party can run from battle. These won't work on their own; look into **BattleDarknessObj** for the functional side of Dark battles (preventing Mario and co. from targeting enemies) and the **LightingManager** for the visual side.

* Initialize the BattleManager with **Initialize(BattleProperties, BattleMario, BattlePartner, List<BattleEntity>)**. This will automatically add the BattleEntities provided to the battle.
* **AddEntity(BattleEntity, int?, bool)** can be used to add a BattleEntity to battle. There is also a similar method for adding multiple BattleEntities. You can subscribe to the **EntityAddedEvent** to see when a BattleEntity was added to battle.
* **RemoveEntity(BattleEntity, bool)** similarly can be used to remove a BattleEntity from battle. There is also a similar method for removing multiple BattleEntities. You can subscribe to the **EntityRemovedEvent** to see when a BattleEntity was removed from battle.
* **StartBattle()** will officially begin a battle, and **EndBattle(BattleResults)** will 
* Call **Update()** on the BattleManager each frame you want it to update. 