# Compatibility and Troubleshooting

## Compatibility

- Minecraft Bedrock 26.30+
- Standard graphics and Vibrant Visuals
- Single-player, multiplayer, Realms, and supported servers
- Overworld, Nether, and End
- No experiments, cheats, or required companion add-on
- Uses its own item and dynamic-property namespaces
- Does not overwrite vanilla UI files

Achievement eligibility is not guaranteed.

## Companion behavior

### Handy Hotbar Reloader

If Handy is enabled and manages at least one slot, the Organizer protects the entire hotbar. This lets Handy retain ownership of its Slot Memory and Blueprint workspace.

### Palette Paver

Detection of a vanilla stick named `Palette Paver` protects the complete slot 1–9 working hotbar.

### Locks & Keys

Coordinate-locked vanilla storage fails closed. The Organizer does not bypass or reinterpret Locks & Keys authorization.

### Explorer's Backpack

The off-hand equipment slot and custom backpack storage are outside Organizer targeting. Backpack automation and personal-inventory automatic sorting can both react to gameplay activity, so test Magnet/Vacuum combinations in a backed-up world.

### Portable Campsite

Uses separate identifiers. Organize a campsite's vanilla storage only when it is fully deployed, open, and stable.

## Troubleshooting

### Wand recipe missing

Obtain Charcoal, use a Crafting Table, and arrange Charcoal above two Sticks. Verify Organizer 0.1.6 and inspect recipe errors in the Creator Content Log.

### Menu does not open

Use the custom Organizer Wand, crouch, close other forms/chat, and try again. A renamed stick is not the wand.

### Storage settings open the personal menu

Update both linked packs to Organizer 0.1.6 or newer and remove any obsolete duplicate packs under Settings → Storage. Crouch-use the wand on the container, choose Storage Settings, set the toggle/dropdown, and press Save Storage Settings. The confirmation and returned Storage Organizer screen must show the saved values.

### Hotbar items shift into a gap

Use Preserve mode, or use Sort with Compact Hotbar off. Compact Hotbar is the only Organizer setting intended to fill empty hotbar positions.

### Always Organize feels intrusive

Turn it off, then use Organize Now manually. Add pins or a layout before enabling automatic organization again.

### Items do not combine

Active layouts skip restacking. Otherwise, names, enchantments, lore, damage/component data, or native stack incompatibility may keep stacks separate.

### Layout target missing

Layouts use only items already present. Activate the layout and run Organize Now. Confirm a matching item identifier and custom name exists.

### Automation attached

A directly adjacent hopper blocks sorting. Disconnect it first.

### Container locked

Use Locks & Keys to remove or change the coordinate protection before sorting.

### Undo unavailable

The inventory changed after sorting, the record expired, or the operation involved restacking/Quick Stack. Refusal protects newer state.

### Unexpected or duplicate item

1. Stop automatic organization.
2. Enable Diagnostics.
3. Reproduce once in a world copy.
4. Save `[AIO-DIAG]` and Content Log entries.
5. Test a new world with only the Organizer.
6. Add Behavior Packs back one at a time.

An item-entity spawn before an inventory event indicates pickup/world behavior. An inventory event without a nearby spawn points toward direct inventory modification.

### Duplicate Pack Detected

Remove obsolete Organizer copies under Settings → Storage, restart Minecraft, import the higher version again, and verify matching BP/RP versions.

## Problem reports

Include Organizer/Minecraft versions, platform, operation, settings, container type, exact items, active companion versions, reproduction steps, logs, and whether the issue occurs with only the Organizer enabled.
