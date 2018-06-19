This example will show how to modify a Paragoomba's WingedBehavior to ground it when inflicted with the Dizzy status. We'll be working inside the `ParagoombaWingedBehavior` class.

Define a new method:

```
private void OnStatusInflicted(StatusEffect statusEffect)
{
    
}
```

This will act as an event handler for when the Paragoomba is inflicted with a status. To do that, we need to subscribe to the event. Add this in the constructor:

```
Entity.EntityProperties.StatusInflictedEvent += OnStatusInflicted;
```

`OnStatusInflicted` will now be called when the Paragoomba is afflicted with a status. Our goal is to ground it when it's inflicted with Dizzy. `ParagoombaWingedBehavior` implements the `IWingedBehavior` interface, which has a `HandleGrounded` method. We can see that it has already been implemented, so let's simply call it when inflicted with Dizzy. The `StatusType` of a `StatusEffect` can be used to quickly tell what type of status we're dealing with.

```
private void OnStatusInflicted(StatusEffect statusEffect)
{
    if (statusEffect.StatusType == Enumerations.StatusTypes.Dizzy)
    {
        HandleGrounded();
    }
}
```

That's it for the implementation! If we wanted to ground it on other statuses, we can check for those too.

We're not quite done yet; we should ensure that all events are unsubscribed from the behavior. In addition, we don't need the event handler anymore once the Paragoomba is grounded, so we can unsubscribe from it afterwards.

Add the following line at the bottom of the `HandleGrounded` method and in the conditional block in the `CleanUp` method:

`Entity.EntityProperties.StatusInflictedEvent -= OnStatusInflicted;`

Add the Paragoomba to battle, and use a Dizzy Dial on it to see it fall after being inflicted with Dizzy!