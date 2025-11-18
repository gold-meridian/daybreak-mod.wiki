**DAYBREAK** has many abstractions to make rendering faster and easier to write, safer to use, and more resistant to unknown contexts (such as when layered on top of other mods).

# Buffer APIs

`RenderTarget`s are **buffers** provided by the `GraphicsDevice`. They will not be explained here.

## `RenderTargetLease`

A `RenderTargetLease` is an object returned by [`RenderTargetPool`s](#RenderTargetPool) which hold a reference to a `RenderTarget2D`. It is possible for the owning pool to mutate the target inside the lease (a function utilized by [`ScreenspaceTargetPool`](ScreenspaceTargetPool) to provide targets which are tied to the size of the screen).

These objects should be directly returned to the pool by calling `Dispose`. If you need to give up ownership over the lease to an external API that may use the target arbitrarily, you can queue it to be automatically disposed next render frame with `RenderTargetPool.ReturnNextFrame`.

## `RenderTargetPool`

`RenderTargetPool`s provide APIs for obtaining `RenderTarget2D`s which are managed by the pool. This pattern promotes reuse across buffers and decreases VRAM usage, as well as providing a reliable way to obtain non-null targets which can be mutated.

The default implementation can be accessed through `RenderTargetPool.Shared`, which will hold onto rented targets indefinitely to be recycled later.

### `Rent`

Rents a target. This API has various iterations depending on the context. Always returns a valid lease to a target.

### `Return`

Returns a leased target to the pool. Should rarely be invoked manually; use `RenderTargetLease.Dispose`.