_WIP_

In this example, we'll define a [Bristle](https://www.mariowiki.com/Bristle) from Paper Mario: The Thousand-Year Door. A Bristle has the following surface-level properties:

* Bristles are at level 16 with 2 HP and 4 Defense
* Bristles have spikes on the top and side
* Bristles are immune to Fire damage
* Bristles cannot be inflicted with the Burn status

There are more details about Bristles that we'll go into later. For now, let's define this information in a new class that derives from `BattleEnemy`:

```
public class Bristle : BattleEnemy
{
    public Bristle() : base(new Stats(16, 2, 0, 0, 4))
    {
            
    }
}
```