# Adding New Challenges

The API supports adding new Challenges as part of Kaycee's Mod using the `ChallengeManager` class. You can add a new Challenge using `ChallengeManager.Add`, either by passing in a new `AscensionChallengeInfo` object or by passing the individual properties of your challenge (which will construct the information object for you). This will make your challenge automatically appear in the challenge selection screen.

If you use the overload of Add that takes an `AscensionChallengeInfo` object, note that the `challengeType` field of type `AscensionChallenge` is completely irrelevant. This is an enumerated value, and it will be set for you by the `ChallengeManager` to ensure there is no collision with other challenges created by other mods. As such, you need to save the ID that is returned by the Add method of `ChallengeManager` so that you can reference it later.

If your challenge can stack, set the stackable flag to `true` when adding your challenge. This will cause it to appear twice in the challenge selection screen. Yes, this means stackable challenges are currently limited to a max of two.

You will be responsible to write all of the necessary patches for your challenge to function. When writing those patches, you *must* make sure that the challenge is active before you do anything. This is entirely up to you - there is nothing in the API that can detect this for you.

You should also make sure to alert the user whenever your challenge has triggered some change in the game. The `ChallengeActivationUI` class (from `DiskCardGame`) has a helper to alert the user.

```c#
private static AscensionChallenge ID = ChallengeManager.Add
    (
        Plugin.PluginGuid,
        "Dummy Challenge",
        "This challenge doesn't do anything",
        15,
        Resources.Load<Texture2D>("Path/To/Texture")
    );

[HarmonyPatch(...)]
public static void DoSomething()
{
    if (AscensionSaveData.Data.ChallengeIsActive(ID))
    {
        ChallengeActivationUI.Instance.ShowActivation(ID);
        // Do some actual stuff
    }
}
```