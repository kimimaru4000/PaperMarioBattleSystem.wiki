This example will illustrate a way to adjust the damage formula. We're going to insert a simple new step in the damage formula that doubles the damage a BattleEntity receives from an attack when Frozen. This example assumes the damage formula is the default one and hasn't been altered.

First define a new class that inherits from `DamageCalcStep`:

```
private class VictimFrozenStep : DamageCalcStep
{
    protected override void OnCalculate(in InteractionParamHolder damageInfo)
    {
    }
}
```

We need to check if the BattleEntity being attacked, known as the victim, has the Frozen status. However, that's not all: the Frozen status may also be Effects suppressed, meaning that while the BattleEntity has the status, it isn't currently affected by it (in this case, unable to move). Therefore, we want to double the damage the BattleEntity takes only when it's being affected by Frozen.

`DamageCalcSteps` past the `InitStep` can access the victim of the interaction with `StepResult.VictimResult.Entity`. In addition, a BattleEntity's `EntityProperties` field handles all statuses on the BattleEntity and can provide us with the information we need. With this in hand, we can now do the checks we require:

```
private class VictimFrozenStep : DamageCalcStep
{
    protected override void OnCalculate(in InteractionParamHolder damageInfo)
    {
        BattleEntity victim = StepResult.VictimResult.Entity;
    
        //Check if the victim is afflicted with Frozen and Frozen isn't suppressed
        if (victim.EntityProperties.HasStatus(StatusTypes.Frozen) == true
            && victim.EntityProperties.IsStatusSuppressed(StatusTypes.Frozen, StatusSuppressionTypes.Effects) == false)
        {
            
        }
    }
}
```

Now that the checks are in place, there's only one thing left to do here: multiply the victim's damage received by 2. We can work off all the prior damage steps that took place by modifying the damage of the output result. `StepResult.VictimResult` will be the final result of the victim at the end of the interaction, so let's modify its damage:

```
private class VictimFrozenStep : DamageCalcStep
{
    protected override void OnCalculate(in InteractionParamHolder damageInfo)
    {
        BattleEntity victim = StepResult.VictimResult.Entity;
    
        //Check if the victim is afflicted with Frozen and Frozen isn't suppressed
        if (victim.EntityProperties.HasStatus(StatusTypes.Frozen) == true
            && victim.EntityProperties.IsStatusSuppressed(StatusTypes.Frozen, StatusSuppressionTypes.Effects) == false)
        {
            //Double the damage the victim receives by two
            StepResult.VictimResult.TotalDamage *= 2;
        }
    }
}
```

Great! Now we simply need to insert our new damage step into the current damage formula. A fitting place would be before the result of a Guard or Superguard, which is handled in the `VictimDefensiveStep`.

One way is to get the current damage formula with `Interactions.GetDamageFormula()` and look through the list to find one with a Type of `VictimDefensiveStep`. However, if we already know the formula, we can simply insert it at the appropriate index. `VictimDefensiveStep` is located at step 7 of the default damage formula, so if we insert it at step 6 we should be good to go:

`Interactions.AddDamageStep(new VictimFrozenStep(), 6);`

Now whenever a Frozen BattleEntity takes damage, the damage it receives will be doubled!