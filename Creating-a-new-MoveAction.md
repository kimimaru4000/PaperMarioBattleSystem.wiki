This example will illustrate how to create a new MoveAction that a BattleEntity can perform in battle. We will be defining [Bobbery's Hold Fast move](https://www.mariowiki.com/Hold_Fast). This example won't cover creating a Sequence or Action Command for the move, so we will forgo them for brevity.

While we could create this using the MoveAction constructor, we should make a separate class so it would be easier to reuse where we want. Create a class deriving from MoveAction:

```
public class HoldFastAction : MoveAction
{
    public HoldFastAction(BattleEntity user) : base(user)
    {

    }
}
```

The first thing we can do is define the MoveAction's `Name` in the constructor. Since this will be shown in a battle menu, it's important to not overlook it.

`Name = "Hold Fast";`

Next we will need to define the `MoveInfo`, which contains various properties about the move, such as who it affects, its resource type (FP, SP), resource cost, and so on. To make this next part less verbose, add `using static PaperMarioBattleSystem.Enumerations;` near the top of the file.

We'll create a new `MoveInfo` right away and set its fields one at a time to make things easier to understand. Add this line in the constructor:

`MoveInfo = new MoveActionData();`

Let's define the more crucial information first. MoveActions have descriptions of what they do. In Hold Fast's case, we want to accurately describe its effects. Let's use the actual description text from TTYD:

`MoveInfo.Description = "Damage enemies that directly\nattack Bobbery.";`

Next we should state its resource type and cost. Hold Fast costs 4 FP to use.

```
MoveInfo.ResourceType = MoveResourceTypes.FP;
MoveInfo.ResourceCost = 4;
```
While every MoveAction has a resource cost associated with it, they can choose whether to show it or not. This is useful for certain MoveActions that it doesn't make sense to show for, such as changing partners, or moves that cost nothing to use, like Focus. In this case, we want to show the resource cost, which we can do through the `CostDisplayType`.

`MoveInfo.CostDisplayType = CostDisplayTypes.Shown;`

Great! At this point we have defined that the move is called Hold Fast, filled out an accurate description, and told it to show an FP cost of 4. Now we need to tell the move who it affects. Fortunately, Hold Fast is very simple and affects only the user. We can set this through the `MoveAffectionType`:

`MoveInfo.MoveAffectionType = MoveAffectionTypes.Self;`

With this set, the target selection menu will only add the user of Hold Fast to the target list. We can easily change this to target the user's allies as well if we set the `MoveAffectionType` to `MoveAffectionTypes.Self | MoveAffectionTypes.Ally`. There are several more options that allow for even more flexibility, but we won't cover them here.

Since we defined `MoveAffectionTypes.Self`, whatever we set for the next option doesn't matter since there's only one target. For now set the `SelectionType` to the following:

`MoveInfo.SelectionType = EntitySelectionType.First;`

This tells the target selection menu to only allow selecting the first BattleEntity in the target list. If we had allies as well, it would still target only the user. An `EntitySelectionType` of `Single` would let you choose a single BattleEntity to use the move on, and `All` would use the move on all BattleEntities. Keep in mind that a MoveAction's Sequence may not always account for all affected BattleEntities.

Next, we should mention that Hold Fast does not use up a charge a BattleEntity has. If this value is true and the BattleEntity is afflicted with the Charged status, it will lose its charge after performing the move.

`MoveInfo.UsesCharge = false;`

Lastly, let's tell the move which heights to affect. Moves such as Hammer can only affected Grounded BattleEntities; if there are no BattleEntities that the move affects, it will be disabled in the menu. Hold Fast should be able to affect the user no matter what, so simply set the `HeightsAffected` array to null to indicate this.

`MoveInfo.HeightsAffected = null;`

At this point, our class should look like this:

```
public class HoldFastAction : MoveAction
{
    public HoldFastAction(BattleEntity user) : base(user)
    {
        Name = "Hold Fast";

        MoveInfo = new MoveActionData();
        MoveInfo.Description = "Damage enemies that directly\nattack Bobbery.";
        MoveInfo.ResourceType = MoveResourceTypes.FP;
        MoveInfo.ResourceCost = 4;
        MoveInfo.CostDisplayType = CostDisplayTypes.Shown;
        MoveInfo.MoveAffectionType = MoveAffectionTypes.Self;
        MoveInfo.SelectionType = EntitySelectionType.First;
        MoveInfo.UsesCharge = false;
        MoveInfo.HeightsAffected = null;
    }
}
```

We're not done quite yet. While we have all of this information, one thing is missing: actually telling it to afflict the Hold Fast status! Each MoveAction has a `DamageInfo` field containing damage-related information, including the statuses it should inflict. While the Sequence can simply directly afflict it, using the MoveAction's information allows it to be reused in more places.

```
DamageInfo = new DamageData();
DamageInfo.Statuses = new StatusChanceHolder[] { new StatusChanceHolder(100d, new HoldFastStatus(1)) };
```

Here we're defining a new `DamageData` and telling it to have a 100% chance of inflicting the Hold Fast status for 1 turn. Hold Fast's Action Command can eventually be used in conjunction with the Sequence to increase how many turns it's afflicted for based off the player's performance, but that won't be covered here.

To guarantee that Hold Fast will be afflicted, we can say that the move can't ever miss. We're not sure how the Sequence might be implemented, but this'll at least give it some more information to work with. This property would also be true for all Crystal Star special moves, as they can hit enemies afflicted with the Invisible status.

`DamageInfo.CantMiss = true;`

Since Hold Fast doesn't actually deal damage, the other fields aren't of importance to it. They include properties like how much damage and the type of elemental damage to deal, whether it's affected by the All Or Nothing badge, and whether it ignores Guard and/or Superguard.

Our final class looks like this:
```
public class HoldFastAction : MoveAction
{
    public HoldFastAction(BattleEntity user) : base(user)
    {
        Name = "Hold Fast";

        MoveInfo = new MoveActionData();
        MoveInfo.Description = "Damage enemies that directly\nattack Bobbery.";
        MoveInfo.ResourceType = MoveResourceTypes.FP;
        MoveInfo.ResourceCost = 4;
        MoveInfo.CostDisplayType = CostDisplayTypes.Shown;
        MoveInfo.MoveAffectionType = MoveAffectionTypes.Self;
        MoveInfo.SelectionType = EntitySelectionType.First;
        MoveInfo.UsesCharge = false;
        MoveInfo.HeightsAffected = null;

        DamageInfo = new DamageData();
        DamageInfo.Statuses = new StatusChanceHolder[] { new StatusChanceHolder(100d, new HoldFastStatus(1)) };
        DamageInfo.CantMiss = true;
    }
}
```

We've successfully defined the move properties for Hold Fast! If we had a proper Sequence and Action Command for this move, we'd call `SetMoveSequence()`, and set the `actionCommand` property, respectively.