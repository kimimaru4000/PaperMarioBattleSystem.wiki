This example will illustrate how to create a new MoveAction that a BattleEntity can perform in battle. We will be defining [Bobbery's Hold Fast move](https://www.mariowiki.com/Hold_Fast). This example won't cover creating a Sequence or Action Command for the move, so we will use existing ones.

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
While every MoveAction has a resource cost associated with it, they can choose whether show it or not. This is useful for certain MoveActions that it doesn't make sense to show for, such as changing partners, or moves that cost nothing to use, like Focus. In this case, we want to show the resource cost, which we can do through the `CostDisplayType`.

`MoveInfo.CostDisplayType = CostDisplayTypes.Shown;`

Great! At this point we have defined that the move is called Hold Fast, filled out an accurate description, and told it to show an FP cost of 4. Now we need to tell the move who it affects. Fortunately, Hold Fast is very simple and affects only the user, namely Bobbery. We can set this through the `MoveAffectionType`.

`MoveInfo.MoveAffectionType = MoveAffectionTypes.Self;`

With this set, the target selection menu will only add the user of Hold Fast to the target list. We can easily change this to target the user's allies as well if we set the `MoveAffectionType` to `MoveAffectionTypes.Self | MoveAffectionTypes.Ally`. There are several more options that allow for even more flexibility, but we won't cover them here.

Since we defined `MoveAffectionTypes.Self`, whatever we set for the next option doesn't matter since there's only one target. For now set the `SelectionType` to the following:

`MoveInfo.SelectionType = EntitySelectionType.First;`

This tells the target selection menu to only allow selecting the first BattleEntity in the target list. If we had allies as well, it would still target only Bobbery. An `EntitySelectionType` of `Single` would let you choose a single BattleEntity to use the move on, and `All` would use the move on all BattleEntities. Keep in mind that a MoveAction's Sequence may not always account for all affected BattleEntities.

