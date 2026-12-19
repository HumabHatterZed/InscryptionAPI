\# Rulebook Sections



\## Adding Custom Sections

In some rare cases, you may want to add a whole new section of pages to the rulebook.

This can get pretty technical, so an example has been provided below on how best to set up your new rulebook section.



Once everything is set up, call RuleBookManager.New() with the required arguments and you're good to go.

```c#

RuleBookManager.New(

&#x20;   MyPluginGuid, // a unique identifier for your mod

&#x20;   PageRangeType.Boons, // the PageRangeType we want to inherit our page style from

&#x20;   "Mod Tribes", // the subsection name that appears at the end of the header

&#x20;   GetInsertPosition, // a Function that determines where in the Rulebook to insert our custom section

&#x20;   CreatePages, // the Function to create the pages that will be in our custom section

&#x20;   headerPrefix: null, // optional argument, if left null one will be created for you

&#x20;   getStartingNumberFunc: GetStartingNumber, // optional argument, if left null the starting number will be 1

&#x20;   fillPageAction: FillPage // also optional, but if you want to display custom names, descriptions, etc you will need to set this

&#x20;   );

```



This will return a FullRuleBookRangeInfo object representing your custom section if you want to modify it further.



Note you can pass in STATIC methods as Func and Action arguments when creating your custom rulebook range.



```c#

// ---IMPORTANT---

// the return value and parameters MUST match the parameters and return value of the Func



// what part of the rulebook this section should be inserted into

// since we're using the BoonPage style, this will insert our pages AFTER the Boons section of the rulebook

private static int GetInsertPosition(PageRangeInfo pageRangeInfo, List<RuleBookPageInfo> pages)

{

&#x20;   return pages.FindLastIndex(rbi => rbi.pagePrefab == pageRangeInfo.rangePrefab) + 1;

}



private static List<RuleBookPageInfo> CreatePages(RuleBookInfo instance, PageRangeInfo currentRange, AbilityMetaCategory metaCategory)

{

&#x20;   // in this example, we're adding a rulebook section for custom Tribes

&#x20;   // foreach custom tribe that exists, we create a rulebook page then set the pageId to the tribe enum so we can use it later

&#x20;   List<TribeManager.TribeInfo> allTribes = TribeManager.NewTribes.ToList();

&#x20;   List<RuleBookPageInfo> retval = new();

&#x20;   foreach (var tribe in allTribes)

&#x20;   {

&#x20;       RuleBookPageInfo page = new();

&#x20;       page.pageId = tribe.tribe.ToString();

&#x20;       retval.Add(page);

&#x20;   }

&#x20;   return retval;

}



private static int GetStartingNumber(List<RuleBookPageInfo> addedPages)

{

&#x20;   return (int)Tribe.NUM\_TRIBES; // since we're doing mod Tribes only, our page numbers will start at 7.

}



private static void FillPage(RuleBookPage page, string pageId, object\[] otherArgs)

{

&#x20;   // in order to modify the page description you MUST convert it to the intended page type as shown

&#x20;   if (page is BoonPage boonPage \&\& int.TryParse(pageId, out int id))

&#x20;   {

&#x20;       TribeManager.TribeInfo tribe = TribeManager.NewTribes.FirstOrDefault(x => x.tribe == (Tribe)id);

&#x20;       if (tribe != null)

&#x20;       {

&#x20;           // We use the internal name of each tribe as our page title

&#x20;           // we also replace all instances of the word 'tribe' in the name if they exist so it reads more naturally

&#x20;           boonPage.nameTextMesh.text = Localization.Translate(tribe.name.ToLowerInvariant().Replace("tribe", ""));

&#x20;           

&#x20;           // if we wanted our pages to describe each Tribe, we would set those descriptions here

&#x20;           boonPage.descriptionTextMesh.text = "";



&#x20;           // boon pages have 2 renderers (one on the left and one on the right side of the page)

&#x20;           // in this example, we want them to both have the same texture

&#x20;           boonPage.iconRenderer.material.mainTexture = boonPage.iconRenderer2.material.mainTexture = tribe.icon.texture;

&#x20;       }

&#x20;   }

}

```



\## Useful Information on RuleBookPages

When filling the content of your custom pages, it's important to understand the page style and what fields you'll have access to.



When your custom section's FillPage() method is called, only certain parts of the current RuleBookPageInfo will be provided to you.

If you plan on using information beyond the pageId when filling your pages, you need to know the order of objects in the array so you can access them correctly.



\### AbilityPage

Ability icon texture is placed on the left of the page



otherArgs: headerText, ability, fillerAbilityIds



Class Fields:

\- AbilityPageContent \*mainAbilityGroup\*



\### StatIconPage

Stat Icon texture is placed on the left of the icon's name



otherArgs: headerText



Class Fields:

\- Renderer \*iconRenderer\*

\- TextMeshPro \*nameTextMesh\*

\- TextMeshPro \*descriptionTextMesh\*



\### BoonPage

Boon textures are placed on the left and right of the page (right icon is flipped horizontally)



otherArgs: headerText, boon



Class Fields:

\- Renderer \*iconRenderer\*

\- Renderer \*iconRenderer2\*

\- TextMeshPro \*nameTextMesh\*

\- TextMeshPro \*descriptionTextMesh\*



\### ItemPage

Item's rulebookSprite is placed on the left of the page



otherArgs: headerText



Class Fields:

\- Renderer \*iconRenderer\*

\- TextMeshPro \*nameTextMesh\*

\- TextMeshPro \*descriptionTextMesh\*

\- Transform \*itemModelParent\*

\- GameObject \*itemModel\*

