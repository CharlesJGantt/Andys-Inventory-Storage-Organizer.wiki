# Personal Inventory

## Organize Now

Immediately applies the active sorting rule to every movable position. Preserve mode, pins, empty-gap protection, Handy Hotbar protection, and Palette Paver protection can reserve positions before planning begins.

Whole stacks use native slot swaps. If the live inventory no longer matches the snapshot, the operation stops.

## Restack Only

Combines compatible partial stacks without applying the later sorting plan. Active saved layouts skip restacking to preserve their recorded stack arrangement.

Different names, lore, enchantments, damage/component data, or incompatible native stacks are not deliberately merged.

## Always Organize

Always Organize is per player and off by default. When enabled, the Organizer waits approximately 1.5 seconds after personal inventory changes settle, then runs once. Additional changes replace the pending request rather than creating overlapping sorts.

It follows the current rule, hotbar mode, Compact Hotbar, pins, and active layout. It does not turn any other option on.

## Hotbar controls

### Preserve

The default. All nine positions remain fixed, including empty positions.

### Sort

Occupied hotbar positions participate in the whole-inventory sort. With Compact Hotbar off, empty hotbar positions remain reserved.

### Compact Hotbar

Separate and off by default. It affects only Sort mode.

- Off: empty positions stay empty.
- On: items may fill empty hotbar positions during sorting.

## Individual pins

Open Layouts & Pins → Edit Slot Pins. Every personal slot can be pinned. Set all desired toggles, then choose **Save Personal Pins**; cancelling leaves the existing pins unchanged.

- Occupied pin: current stack stays in that position.
- Empty pin: position remains empty.

Pins remain active regardless of the selected sorting rule.

## Saved layouts

Save up to five named layouts. Non-empty saved positions become targets; empty saved positions remain sortable.

To apply one:

1. Activate the saved layout.
2. Use Organize Now, or allow the next Always Organize event to run.

Layouts move only matching items already in the inventory. Matching uses item identifier and custom name, so several otherwise matching enchanted or component-bearing copies may not be individually distinguishable.

Choose **None** in Select Active Layout and save to restore ordinary restacking and free sorting.

## Undo Last Sort

Undo is available only for a recent pure rearrangement while the inventory still matches the recorded post-sort state. Restacking, Quick Stack, later player actions, consumption, pickup, drop, or another add-on change can invalidate it.

## Diagnostics

Enable only while investigating a problem. `[AIO-DIAG]` Content Log entries record organization totals, inventory change events, and nearby item-entity spawns. Turn it off after reproducing the issue.
