Filter upgrades pick up items from the ground and place them directly into the backpack.

#### Technical Details

Uses event based onPickup to trigger when the player encounters any EntityItem. The item is then checked against the filter, and, if it matches it is placed directly into the backpack.