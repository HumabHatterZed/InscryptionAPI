\# DamageShieldBehaviour



Ever wanted to create your own version of the Armoured sigil, but were frustrated by the game's simplistic boolean logic for shields?

Worry not! Using the API, you can now easily create your own!

Simply create a class that inherits from DamageShieldBehaviour (or ActivatedDamageShieldBehaviour) and you're good to go.



Abilities using either of these classes must specify a starting number of shields the sigil will provide to a card.



A basic example can be found here:

```csharp

public class APIDeathShield : DamageShieldBehaviour

{

&#x20;   public override Ability Ability => Ability.DeathShield;

&#x20;   

&#x20;   // for stackable sigils, you'll want to set StartingNumShields to something like this if you want the stacks to be counted

&#x20;   public override int StartingNumShields => base.Card.GetAbilityStacks(Ability);



&#x20;   // For non-stackable sigils (or perhaps special cases) just setting it to a number will suffice.

&#x20;   // public override int StartingNumShields => 1;

}

```



You can continue to modify the shield count during battle:

```csharp

public void RegainShields

{

&#x20;   // NumShield tracks the current shield amount for the ability instance; it cannot be negative

&#x20;   if (NumShield == 0)

&#x20;   {

&#x20;       ResetShields(true); // Resets NumShield to the starting amount and updates the card display

&#x20;   }

}

public void ChangeShieldCount()

{

&#x20;   // to modify shield count you need to use numShield NOT NumShield

&#x20;   // NumShield cannot be modified directly

&#x20;   if (addShield == true)

&#x20;   {

&#x20;       numShield++;

&#x20;   }

&#x20;   else

&#x20;   {

&#x20;       numShield--;

&#x20;   }

&#x20;   base.Card.RenderCard(); // update the card display if we need to

}

```



You can check how many shields a card has using card.GetTotalShields().



For stacking shields sigils, one stack is hidden whenever the card is damaged IF the ability has been set to behave that way using SetHideSingleStacks().

Otherwise, the sigil is hidden only when that specific ability's internal shield count hits 0.

