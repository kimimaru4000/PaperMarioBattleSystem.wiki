In this example, we'll define a [Bristle](https://www.mariowiki.com/Bristle) from Paper Mario: The Thousand-Year Door. **For brevity, we will assume that all animations are already defined.** A Bristle has the following surface-level properties:

* Bristles are at Level 16 with 2 HP and 4 Defense
* Bristles are Spiked on the top and side, protecting them from all direct and approaching attacks
* Bristles are immune to Fire damage
* Bristles are immune to the Burn status

Let's define this information in a new class that derives from `BattleEnemy`:

```
public class Bristle : BattleEnemy
{
    public Bristle() : base(new Stats(16, 2, 0, 0, 4))
    {
            
    }
}
```

Great, we defined its stats! Now let's tell the Bristle that it's Spiked. A BattleEntity's PhysicalAttributes help describe itself when dealing with interactions, so let's add the Spiked attribute in the constructor: 
`EntityProperties.AddPhysAttribute(Enumerations.PhysicalAttributes.Spiked);`

That's two off the list; next we need to add a resistance to Fire damage. A BattleEntity has a set of `Resistances` to elemental damage that can reduce or negate the damage dealt from certain types of attacks. Add the following line in the constructor:
`EntityProperties.AddResistance(Enumerations.Elements.Fire, new ResistanceHolder(ResistanceTypes.NoDamage, 0));`

`ResistanceType.NoDamage` tells the Bristle to take no damage at all from any Fire damage. If it were set to `Heal`, then the Bristle would actually heal upon taking Fire damage!

Lastly, we need to add an immunity to the Burn status. The BattleEntity's `StatusProperties` define its chance of being afflicted with a status, how many more (or fewer) turns that status would be afflicted for, and whether it has an immunity to the status. Add the following line in the constructor:
`EntityProperties.AddStatusProperty(Enumerations.StatusTypes.Burn, new StatusPropertyHolder(0d, 0, 1));`

The immunity value in a `StatusPropertyHolder` is the last value in the constructor and is an integer. Anything above 0 means the BattleEntity is immune to the status in question. The value is an integer because there are several sources of granting status immunities: the Allergic status and Feeling Fine badge are two examples.

At this point the Bristle class should look like this:

```
public class Bristle : BattleEnemy
{
    public Bristle() : base(new Stats(16, 2, 0, 0, 4))
    {
        EntityProperties.AddPhysAttribute(Enumerations.PhysicalAttributes.Spiked);
        EntityProperties.AddResistance(Enumerations.Elements.Fire, new ResistanceHolder(ResistanceTypes.NoDamage, 0));
        EntityProperties.AddStatusProperty(Enumerations.StatusTypes.Burn, new StatusPropertyHolder(0d, 0, 1));  
    }
}
```

If we add the Bristle to battle and attack it with a Jump, we notice there's something off. Mario won't take damage when touching the Bristle! This happens because although we told the Bristle it's Spiked, we never told it to retaliate attacks with `Payback` damage, so Mario doesn't know he should get hurt when attacking the Bristle. Therefore, we need to define a Payback that the Bristle has.

Add the following field to the Bristle class:

`private StatusGlobals.PaybackHolder BristlePayback;`

We are keeping this in a field for easy reference; now let's define the Payback we want. `PaybackHolders` contain a lot of information, so this may seem overwhelming at first. To make the code less verbose, add `using static PaperMarioBattleSystem.Enumerations` and `using static PaperMarioBattleSystem.StatusGlobals` near the top of the file.

```
BristlePayback = new PaybackHolder(PaybackTypes.Constant, PhysicalAttributes.Spiked, Elements.Sharp,
                 new ContactTypes[] { ContactTypes.Latch, ContactTypes.SideDirect, ContactTypes.TopDirect },
                 new ContactProperties[] { ContactProperties.None, ContactProperties.WeaponDirect },
                 ContactResult.Failure, ContactResult.Failure, 1, null);
```

Let's break this down by parameter:
1. PaybackTypes describes the damage dealt when something attacks the Bristle. `Constant` indicates that the damage dealt is constant, just like how Mario always takes 1 damage when jumping on a Spiked Goomba.
2. This is the PhysicalAttribute the Payback takes effect on. We already defined that the Bristle is Spiked, so we have what we need in this regard.
3. The type of elemental damage to deal to the attacker. Since the Bristle has spikes, it's fitting to deal Sharp damage, though it can be any other type we want.
4. A set of ContactTypes the Payback takes effect on. As the Bristle has spikes on the top and side, moves with `TopDirect` or `SideDirect` contact, such as Jump or Lip Lock, will activate the Payback. `Latch` is another type that indicates a simple direct touch (Ex. Ms. Mowz' kiss in Kiss Thief).
5. A set of ContactProperties the Payback takes effect on. ContactProperties further describe how the contact is made. In this case, we want to activate the Payback when there is no special contact or if the attack was with a direct weapon, such as Mario's Hammer. If we added `Ranged` here, the Bristle would even be able to hurt BattleEntities attacking it from a distance with a projectile!
6. `ContactResult.Failure` indicates that damage will be dealt only to the attacker and not to the Bristle when this Payback takes effect. Equate it to what happens when Mario jumps on a Spiked Goomba.
7. This is the `ContactResult` when a BattleEntity with the same PhysicalAttribute attacks this one. In this case, if another Spiked BattleEntity, such as a Spiked Goomba, attacked the Bristle, the Spiked Goomba would get hurt and the Bristle would not take damage. For reference, this value will often be `ContactResult.Success` for Electrified enemies, as Electrified enemies generally can attack one another without taking damage in the PM games.
8. This is the amount of additional damage the Payback will deal. Since we specified `PaybackTypes.Constant`, 1 damage will be dealt to those attacking the Bristle.
9. This is a set of Status Effects to inflict upon the attacker when receiving Payback damage. For example, Poison Puffs inflict the Poison status with their Payback damage. Bristles don't inflict any statuses with their Payback.

Nice, our Payback is defined! With that complete, we can add it to the Bristle:
`EntityProperties.AddPayback(BristlePayback);`

Start up the battle again and notice that Mario will now take damage from a Jump or Hammer attack against the Bristle, and all by simply defining some properties! Here is our final Bristle class:

```
public class Bristle : BattleEnemy
{
    private StatusGlobals.PaybackHolder BristlePayback;

    public Bristle() : base(new Stats(16, 2, 0, 1, 4))
    {
        EntityProperties.AddPhysAttribute(Enumerations.PhysicalAttributes.Spiked);
        EntityProperties.AddResistance(Enumerations.Elements.Fire, new ResistanceHolder(ResistanceTypes.NoDamage, 0));
        EntityProperties.AddStatusProperty(Enumerations.StatusTypes.Burn, new StatusPropertyHolder(0d, 0, 1));

        BristlePayback = new PaybackHolder(PaybackTypes.Constant, PhysicalAttributes.Spiked, Elements.Sharp,
            new ContactTypes[] { ContactTypes.Latch, ContactTypes.SideDirect, ContactTypes.TopDirect },
            new ContactProperties[] { ContactProperties.None, ContactProperties.WeaponDirect },
            ContactResult.Failure, ContactResult.Failure, 1, null);

        EntityProperties.AddPayback(BristlePayback);
    }
}
```

This covers the basics of creating a BattleEntity in PMBS. We can do more by adjusting the Payback when the Bristle is inflicted with statuses so that Mario can safely Hammer it, but that won't be covered here.