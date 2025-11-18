**DAYBREAK** introduces many features for mod developers to leverage in the form of APIs. Practically every feature lies somewhere within the `Daybreak.Common` namespace or its descendants.

## Asset Utilities (Loading, Manipulation)

> See [the page on Asset Utilities](features/Assets).

DAYBREAK introduces APIs for transient mutation of assets on a per-frame basis as well APIs to create `Asset<T>` objects from `T` objects independent of an `AssetRepository`.

## CIL (IL Editing and Detours)

> See [the page on IL editing utilities](features/CIL).

DAYBREAK introduces APIs for common IL manipulation tasks.

## CodeAnalysis and Contracts

> See [the page on code analysis and contracts](features/CodeAnalysis).

DAYBREAK introduces APIs for compile-time and runtime code analysis.

## tModLoader Features

> See [the page on tModLoader-integrated features](features/Content).

DAYBREAK introduces many APIs for creating content within tModLoader, configuring behavior, and integrating into vanilla systems.

## ID Sets

> See [the page on Asset Utilities](features/IDs).

DAYBREAK adds many ID sets for tweaking behavior for content instances.

## Rendering Utilities

> See [the page on Asset Utilities](features/Rendering).

DAYBREAK boasts a diverse set of APIs for aiding in rendering, including novel systems for scoping behavior and safely interfacing with unknowable rendering states (promoting mod compatibility and circumventing contexts where rendering would have to be delayed for a frame).