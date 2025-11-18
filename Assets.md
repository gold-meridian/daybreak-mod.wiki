## Asset Replacing

You can use `AssetReplacer` to make transient asset replacements.

When calling an API in `AssetReplacer`, you will be given a `AssetReplacer.Handle<T>` object which, when disposed, sets the replaced asset back to its original value.

> [!WARNING]
> Not disposing of the handle is undefined behavior which is likely to result in a crash.

### `AssetReplacer.Replace`

Replaces the value of the asset in `Asset<T>` with the new asset.

There are also utility APIs like `Npc` and `Extra` which take an index value and replace their respect assets in their `TextureAssets` arrays.

An example of replacing an asset for the scope of a method in NIGHTSHADE:

```cs
// Replace the stool texture for the entire draw player routine because
// other mods may modify the method strangely (CalRemix).
On_LegacyPlayerRenderer.DrawPlayer += (orig, self, camera, player, position, rotation, origin, shadow, scale) =>
{
    if (!player.GetModPlayer<TrackHoC>().IsEquipped)
    {
        orig(self, camera, player, position, rotation, origin, shadow, scale);
        return;
    }

    using (AssetReplacer.Extra(ExtrasID.PortableStool, Assets.Images.Content.VanillaTweaks.HandOfCreationStool.Asset.Value))
    {
        orig(self, camera, player, position, rotation, origin, shadow, scale);
    }
};
```

Observe how the returned handle is scoped to only replace the texture for the detoured method.

> [!TIP]
> It is safe to replace texture assets when they're consumed by a deferred `SpriteBatch` because it holds references to the `Texture2D` object rather than the `Asset<T>` object. This principle extends to all APIs; if it holds the underlying value instead of the `Asset<T>` object, you do not need to keep the handle alive past the `Asset<T>.Value` request.

## `Asset<T>` Creation

`DummyAssetProvider` is designed to allow you to create `Asset<T>` objects in situations where a consuming API must take one and you are unable to request an asset through an `AssetRepository` (such as when the asset is created at runtime, or your API needs to support non-`Asset<T>` versions of your object.

### `DummyAssetProvider.From<T>`

Returns an `Asset<T>` created from the given value. Always loaded and has no source.
