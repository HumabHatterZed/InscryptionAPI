\# Getting Started (Modders)



So your interested in learning how to modify Inscryption? Well this section of our guide should come in really handy for you! Albeit if your an artist, a developer, or just passing by, we hope you find these guides of value.



First off let's get you to the right branch of the guides. Let's get some groundwork's out of the way now. Based on the item below, you should be funneled to the level your after. \*Note for the IDE Question, if you have familiarity with \[IntelliJ Idea](https://www.jetbrains.com/idea/), you'll likely prefer JetBrains Rider.\*



```mermaid

flowchart TD

&#x20;   A\["Are you trying to make a Simple Cardpack?"]

&#x20;   A --> A1\["If this item applied to you, than let's head to the<br/>\~\~ JSONLoader Branch \~\~<br/>Unless your willing to challenge yourself?<br/>If you want the challenge, follow the other tree!"]



&#x20;   B\["Are you after something more Complex in terms of your Project?"]

&#x20;   B --> C\["Are you already familiar with C#?"]



&#x20;   C -->|Yes| D\["What is your preferred of the two? Visual Studio, or JetBrains Rider?"]

&#x20;   C -->|No| C1\["If this was your case, than let's head into the<br/>\~\~ C# Basics Branch \~\~</br>To get you familiar with the underlying concepts,<br/>and knowledge you will need in order to make your mod."]



&#x20;   D -->|Visual Studio| D1\["If this was your choice, let us navigate into the<br/>\~\~ API Project Setup Guide for Visual Studio \~\~"]

&#x20;   D -->|JetBrains Rider| D2\["If this was your choice, let us navigate into the<br/>\~\~ API Project Setup Guide for JetBrains Rider \~\~"]



&#x20;   click A1 "jsonloader\_projects/index.html" "Open JSONLoader Branch"

&#x20;   click C1 "c\_sharp\_basics/index.html" "Open C# Basics Branch"

&#x20;   click D1 "api\_projects\_vs\_edition/index.html" "Open Visual Studio Setup Guide"

&#x20;   click D2 "api\_projects\_rider\_edition/index.html" "Open JetBrains Rider Setup Guide"

```



\_\_\_



\## Modding Resources

\- \[Inscryption Modding Discord](https://discord.gg/QrJEF5Denm)

\- \[BepInEx documentation](https://docs.bepinex.dev/)

\- \[Harmony patching article](https://harmony.pardeike.net/articles/patching.html)

\- \[Example Mod using C#](https://github.com/debugman18/InscryptionExampleMod)

\- \[Vanilla and Modded Enumerations](https://github.com/SaxbyMod/SabyModEnums)

