**DAYBREAK** has many abstractions to make rendering faster and easier to write, safer to use, and more resistant to unknown contexts (such as when layered on top of other mods).

# Buffer APIs

`RenderTarget`s are **buffers** provided by the `GraphicsDevice`. They will not be explained here.

## `RenderTargetLease`

A `RenderTargetLease` is an object returned by [`RenderTargetPool`s](#RenderTargetPool) which hold a reference to a `RenderTarget2D`. It is possible for the owning pool to mutate the target inside the lease (a function utilized by [`ScreenspaceTargetPool`](#ScreenspaceTargetPool) to provide targets which are tied to the size of the screen).

These objects should be directly returned to the pool by calling `Dispose`. If you need to give up ownership over the lease to an external API that may use the target arbitrarily, you can queue it to be automatically disposed next render frame with `RenderTargetPool.ReturnNextFrame`.

## `RenderTargetPool`

`RenderTargetPool`s provide APIs for obtaining `RenderTarget2D`s which are managed by the pool. This pattern promotes reuse across buffers and decreases VRAM usage, as well as providing a reliable way to obtain non-null targets which can be mutated.

The default implementation can be accessed through `RenderTargetPool.Shared`, which will hold onto rented targets indefinitely to be recycled later.

### `Rent`

Rents a target. This API has various iterations depending on the context. Always returns a valid lease to a target.

### `Return`

Returns a leased target to the pool. Should rarely be invoked manually; use `RenderTargetLease.Dispose`.

## `ScreenspaceTargetPool`

A [`RenderTargetPool`](#RenderTargetPool) which provides targets whose size is determined by the screen size, automatically disposing of targets and acquiring new targets in response to size changes. This pool does not actually cache targets for reuse later currently.

You should generally not initialize this object directly; use `ScreenspaceTargetPool.Shared`.

### `Rent`

Avoid using the default `Rent` APIs, instead preferring APIs that have callbacks in their signature that determine the size based on the size of the backbuffer (and optionally the size of the vanilla `tileTarget` and related which take `offscreenRange` into account).

Example of requesting a target that is always the size of the backbuffer:

```cs
rtLease = ScreenspaceTargetPool.Shared.Rent(Main.instance.GraphicsDevice);
```

Example of requesting a target that is always half the size of the backbuffer:

```cs
rtLease = ScreenspaceTargetPool.Shared.Rent(
    Main.instance.GraphicsDevice,
    (width, height) => (width / 2, height / 2)
);
```

Example of requesting a target that is the size of `Main.tileTarget` and related:

```cs
rtLease = ScreenspaceTargetPool.Shared.Rent(
    Main.instance.GraphicsDevice,
    (width, height, targetWidth, targetHeight) => (targetWidth, targetHeight)
);
```