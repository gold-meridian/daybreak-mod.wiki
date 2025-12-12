# Named ID Sets

Various named ID sets are provided to facilitate common behaviors for global content cases.

> [!TIP]
> See the [tModLoader Named ID Sets pull request](https://github.com/tModLoader/tModLoader/pull/4381) for information on the underlying tModLoader API.

> [!TIP]
> See [the official tModLoader wiki page](https://github.com/tModLoader/tModLoader/wiki/Named-ID-Sets) indexing known named sets from other mods.

## Item Sets (`DaybreakItemSets`)

Sets that apply to item IDs.

### `PreRenderedItems`

Used to apply a custom `IPreRenderedItem` implementation to a vanilla item or item not implemented by your mod. See [the page on Item Pre-Rendering](Item Pre-Rendering) for more information.

## NPC Sets (`DaybreakNpcSets`)

Sets that apply to NPC IDs.

### `CanParty`

Whether the NPC can participate in parties.

### `ContributesToEocSpawn`

Whether the NPC should be counted when determining whether the Eye of Cthulhu is eligible to spawn.

### `ContributesToTravelingMerchantSpawn`

Whether the NPC should be counted when determining whether the Traveling Merchant is eligible to spawn.

### `TravelingMerchantCanSpawnNear`

Whether the Traveling Merchant can choose this NPC as an NPC to randomly spawn near.

### `VulnerableToAfterPartyOfDoom`

Whether this NPC may be killed when the 'after-party of doom' is triggered.

### `TownNpcContributesToTownNpcSlots`

Whether this town NPC contributes to town NPC slot counts.

### `ContributesToTownNpcSpawnCount`

Whether this NPC contributes to the town NPC spawn count.

## Rarity Sets (`DaybreakRaritySets`)

Sets that apply to rarity IDs.

### `SpecialRarity`

Used to apply a custom `IRarityTextRenderer` implementation to a vanilla rarity or rarity not implemented by your mod. See [the page on Rarity Rendering](Rarity-Rendering) for more information.

## Tile Sets (`DaybreakTileSets`)

Sets that apply to tile IDs.

### `OtherTileDrawDataToCopy`

Copies the draw data of another tile. Specifically, it copies the parameters set by `TileDrawing.GetTileDrawData`.