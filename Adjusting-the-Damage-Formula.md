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

`DamageCalcSteps` past the `InitStep` can access the victim of the interaction with `StepResult.VictimResult.Entity`. In addition, a BattleEntity's `EntityProperties` field handles all statuses on the BattleEntity and can provide us with the information we need. With these in hand, we can do the checks we require:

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

One way is to get the index of the step we want with `Interactions.GetDamageStepIndex<T>()` and insert our new step at that index. If we call that on the `VictimDefensiveStep` in the default damage formula, we'll see that it's located at index 6. If we insert it at this index, we'll be good to go:

```
int stepIndex = Interactions.GetDamageStepIndex<VictimDefensiveStep>();
Interactions.AddDamageStep(new VictimFrozenStep(), stepIndex);
```

Now whenever a Frozen BattleEntity takes damage, the damage it receives will be doubled!