This brief example will demonstrate how to modify PMBS to allow Gulpits to spit not only Gulpits' Rocks, but other BattleEntities such as Bobbery Bombs.

Open up the `GulpitAI` class and look at the `PerformAction` method. Reading through, you'll notice that the current logic involves looking through all Neutral BattleEntities and finding which ones implement an interface known as `IUsableEntity`.

Bobbery Bombs are already Neutral BattleEntities, so simply implementing this interface in them will allow Gulpits to spit them at Mario and company, essentially providing these enemies with a means to counter Bomb Squad.

Open up the `BobberyBomb` class and look at the class definition:

`public sealed class BobberyBomb : BattleEntity`

All we need to do on this line is implement the interface:

`public sealed class BobberyBomb : BattleEntity, IUsableEntity`

Each `IUsableEntity` must implement a getter called `UsableValue` that returns an int. Gulpits use this value as the amount of damage the usable object deals when spit at an opponent.

Implement the interface by adding the following property to `BobberyBomb`:

`public int UsableValue => BattleStats.TotalAttack;`

Since BobberyBombs take in the amount of damage they deal in their constructor, it's fitting to have them deal that much damage upon hit. However, this value can be anything else you find appropriate. Since we're using the BobberyBomb's `TotalAttack`, any Attack-boosting statuses inflicted on the bombs will also increase their damage output!

Add the Gulpit to battle and use Bomb Squad to place some bombs. Notice that the Gulpit will now pick up a bomb and spit it at Mario!