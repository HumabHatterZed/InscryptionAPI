\# Custom Maps and Encounters



Unlike abilities, encounters are encoded into the game's data through a combination of enumerations and strings. For example, Opponents are enumerated by the enumeration Opponent.Type, but special sequencers and unique AI rules are represented as strings buried in each encounters data.



To create a custom encounter (for example, a custom boss fight), you will need some combination of opponents, special sequencers, and AI.



\## Encounter Turn Plans

When you're creating an encounter, you'll want to also create a turn plan that determines what cards are played during the encounter.



The API adds a number of methods to make this process easier for you.



In this example, we will create a turn plan that is 14 turns long with the following card sequence:

```

Turn 1 - Play 2 Bonehounds; the slots they spawn in are chosen by the game; you have no control of it when making a turn plan

Turn 2 - Play nothing

Turn 3 - Play nothing

Turn 4 - Play 1 Bonepile

Turn 5 - Play 1 Bonepile that is replaced with a Bonehound at difficulties >= 10

Turn 6 - Play nothing

Turn 7 - Play 1 Bonepile

Repeat turns 1-7 one time.

```



```c#

using static InscryptionAPI.Encounters.EncounterManager;



private void AddEncounters()

{

&#x20;   CardBlueprint bonePile\_rp = NewCardBlueprint("Bonepile").SetReplacement("Bonehound", 10);

&#x20;   

&#x20;   List<List<CardBlueprint>> turnPlan = new()

&#x20;   {

&#x20;       CreateTurn("Bonehound", "Bonehound"),

&#x20;       CreateTurn(),

&#x20;       CreateTurn(),

&#x20;       CreateTurn("Bonepile"),

&#x20;       CreateTurn(bonePile\_rp),

&#x20;       CreateTurn(),

&#x20;       CreateTurn("Bonepile")

&#x20;   };

&#x20;   

&#x20;   New("ExampleEncounter").AddTurns(turnPlan).DuplicateTurns(1);

}

```



The following methods are provided for convenience:

\- \*\*`New`:\*\* Creates a new instance of `EncounterBlueprintData` and adds it to the API (does not add the `EBD` to any regions).

\- \*\*`NewCardBlueprint`:\*\* Creates a new `CardBlueprint`.

\- \*\*`CreateTurn`:\*\* Creates a new `List<CardBlueprint>` that represents a single turn in an encounter's turn plan. Can pass card names through or `CardBlueprints`, or nothing if you want an empty turn.



The following extensions are available for making turn plans, sorted by what class they affect:

\- `EncounterBlueprintData`

&#x20;   - \*\*`SetDifficulty`:\*\* Sets the minimum and maximum difficulties at which the encounter can be used.

&#x20;   - \*\*`AddDominantTribes`:\*\* Used in Totem battles to determine the potential Totem top that will be used.

&#x20;   - \*\*`SetRegionSpecific`:\*\* Unused by the game, just here for posterity (unless you want to use it for something yourself).

&#x20;   - \*\*`AddRandomReplacementCards`:\*\* When making a card blueprint, you can set whether the card can be randomly replaced. This field determines the cards that can potentially replace that card.

&#x20;   - \*\*`SetRedundantAbilities`:\*\* Sets what abilities can't be chosen by Leshy to be used for his totem during Totem battles.

&#x20;   - \*\*`SetUnlockedCardPrerequisites`:\*\* Sets what cards have to be unlocked in order to be used in this encounter.

&#x20;   - \*\*`AddTurnMods`:\*\* Used in Part 3 to overclock played cards above the specified difficulty on the specified turn.

&#x20;   - \*\*`AddTurn`:\*\* Adds a turn to the turn plan.

&#x20;   - \*\*`AddTurns`:\*\* Adds turns to the turn plan.

&#x20;   - \*\*`DuplicateTurns`:\*\* Duplicates all turns currently in the turn plan by the specified amount.

&#x20;   - \*\*`SyncDifficulties`:\*\* Sets the minimum and maximum difficulties of all cards in the turn plan.

\-  `CardBlueprint`

&#x20;   - \*\*`SetDifficulty`:\*\* Sets the minimum and maximum difficulties at which this card can be played.

&#x20;   - \*\*`SetReplacement`:\*\* Sets the card that will replace the base card at and above the specified difficulty.

\- `List<CardBlueprint>`

&#x20;   - \*\*`SetTurnDifficulty`:\*\* Sets the minimum and maximum difficulties of each card in the list.

&#x20;   - \*\*`DuplicateTurn`:\*\* Duplicates the list the specified number of times. Designed to be used with `EncounterBlueprintData.AddTurns()`.

