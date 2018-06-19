This page lists improvements that can be made to PMBS. There is no roadmap at the moment, so these are not listed in order.

* The Audience, a core feature of TTYD's battle system, is missing
* Implementing the rest of the moves in the PM games
* While Simplifier and Unsimplifier adjust the CommandRank of a successful Action Command, Action Commands need to adjust their difficulties based on how many are equipped
* Allowing MoveActions and Sequences to be defined from files
* Allowing BattleEntities to be defined from files
  * By extension, this may allow for more flexibility with regards to EntityType (Ex. having Gulpit as an ally or Mario as an enemy)
* Simplifying the data type used for storing ElementOverrides in BattleEntityProperties
* Making some way to separate the battle system itself from core game components, such as the SpriteRenderer, which is used for rendering
  * This would make it easier to add PMBS to different types of projects
* A type of animation that better supports Pokeys and more complex animations (Ex. skeletal animations)
* Better methods of unit testing the damage formula and other features
* Improving the BattleEventManager so Battle Events don't conflict as often
* First Strikes and Enemy First Strikes as options to start off battles
* Implementing Merlee's spells
* Improving how an ItemAction's properties are set by not requiring so many interface type casts
* Providing a means to create a deep, identical copy of a BattleEntity
  * This would allow us to easily replace winged BattleEntities with their grounded counterparts (Ex. A Paragoomba with a Goomba) instead of adding special handling for the winged versions to act like the grounded ones