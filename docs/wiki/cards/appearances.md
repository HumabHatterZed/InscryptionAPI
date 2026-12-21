# Card Appearance Behaviours
Card Appearance Behaviours are special classes that modify a card's appearance in-game.
They can be built into a `CardInfo`, or added to a card mid-game.

Appearance behaviours are implemented similarly to special abilities (for more information on those, see [here](ability_management.md#special-triggered-abilities)).

```c#
public readonly static CardAppearanceBehaviour.Appearance MyAppearanceID = CardAppearanceBehaviourManager.Add(MyPlugin.guid, "Special Appearance", typeof(MyAppearanceBehaviour)).Id;
```

Appearance behaviours implement the `CardAppearanceBehaviour` class.
There is an abstract method called `ApplyAppearance` that you must implement - this where you'll override the default appearance of the card.
There are also three other virtual methods: `ResetAppearance`, `OnCardAddedToDeck`, and `OnPreRenderCard` that give other hooks for changing the card's appearance.

Here is an example from the base game:
```c#
public class RedEmission : CardAppearanceBehaviour
{
    public override void ApplyAppearance()
    {
        base.Card.RenderInfo.forceEmissivePortrait = true;
        base.Card.StatsLayer.SetEmissionColor(GameColors.Instance.glowRed);
    }

    public override void ResetAppearance()
    {
        base.Card.RenderInfo.forceEmissivePortrait = false;
        // reset to the default Act 1 emission colour
        base.Card.StatsLayer.SetEmissionColor(GameColors.Instance.glowSeafoam);
    }
}
```