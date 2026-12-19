\# Custom Totem Tops



When creating custom Tribes, mostly likely you'll want it to be usable with Totems as well.

There is a default model for custom Totem Tops, but if you have a custom-made model you want to use, the API's got you covered.



If you want to add your own model for your top then you can use the example below.

```csharp

TotemManager.NewTopPiece<CustomIconTotemTopPiece>("NameOfTotem", Plugin.PluginGuid, Tribe, prefab);

```



If you are using a model that you have created then here is an example of how to use asset bundles to include it.

```csharp

if (AssetBundleHelper.TryGet("pathToAssetBundle", "nameOfPrefabInAssetBundle", out GameObject prefab))

{

&#x20;   TotemManager.NewTopPiece<CustomIconTotemTopPiece>("NameOfTotem", Plugin.PluginGuid, Tribe, prefab);

}

```



\## "I Don't Have an Icon to Show on My Totem Top!"

You will need a new class for your totem top so it doesn't look for an icon to populate from a tribe.   



```csharp

public class MyCustomTotemTopPiece : CompositeTotemPiece

{

&#x20;   protected virtual string EmissionGameObjectName => "GameObjectName";

&#x20;   

&#x20;   public override void SetData(ItemData data)

&#x20;   {

&#x20;       base.SetData(data);



&#x20;       // Set emissiveRenderer so the game knows what to highlight when hovering their mouse over the totem top

&#x20;       emissiveRenderer = this.gameObject.FindChild(EmissionGameObjectName);

&#x20;       if (emissiveRenderer != null)

&#x20;       {

&#x20;           emissiveRenderer = icon.GetComponent<Renderer>();

&#x20;       }

&#x20;       

&#x20;       if (emissiveRenderer == null)

&#x20;       {

&#x20;           InscryptionAPIPlugin.Logger.LogError($"emissiveRenderer not assigned to totem top!");

&#x20;       }

&#x20;   }

}

```



Then add your totem with your new class:

```csharp

if (AssetBundleHelper.TryGet("pathToAssetBundle", "nameOfPrefabInAssetBundle", out GameObject prefab))

{

&#x20;   TotemManager.NewTopPiece<MyCustomTotemTopPiece>("NameOfTotem", Plugin.PluginGuid, Tribe, prefab);

}

```

