### Overview
A BattleEntity represents a character taking part in battle. It has a reference to the **BattleManager** it's part of and has a **BattleIndex** corresponding to its relativity to other BattleEntities of the same **EntityType**. 

Among its contents include **Stats**, **BattleEntityProperties**, its **HeightState**, **BattlePosition**, and how many turns it used this Phase Cycle as well as the max number of turns it has each Phase Cycle.

### BattleIndex
A BattleIndex isn't always unique. If you add the first two Enemies to battle, the first one added will have a BattleIndex of 0 and the second will have a BattleIndex of 1, unless specified otherwise. The same logic applies for other EntityTypes, so if you also added Mario and his Partner to battle, in that order, they would have BattleIndices of 0 and 1, respectively.

There are rare cases where two or more BattleEntities of the same EntityType have the same BattleIndex, and the battle system supports it. For example, a Yux creates several Mini-Yux with the same BattleIndex as itself. In these cases, the order is resolved by BattlePosition: left-to-right for Enemies, and right-to-left for Players. If X positions are the same, it's ordered by top-to-bottom. If Y positions are also the same, the relative order is undefined, allowing either BattleEntity to be considered first.