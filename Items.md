# Items and Stats

## Items and Stat Changes

### Name -- Rarity -- Stat Change (Per Stack Change)
Bleed | 15% chance to bleed target (+ 15%)
Critical Chance | 10% chance to do double Damage (+10% per Stack)
Fire Rate | 15% Attack Speed (+15% per Stack)
Move Speed |  10% Move Speed (+10% Per Stack)
Amour |  10 (+10 Per Stack)

## Planned but not fleshed out Items

--- Healing ---
Overtime - Small % of HP Restored over time
Overtime Out of Combat - when not in combat, Restore Medium % Health over time

Uncommon
--- Damage ---
Deal More Damage to Bosses

--- Movement ---
Faster Sprinting - Flat move speed increase
Armour While Sprinting - if Sprinting add flat armour value

--- Healing ---
OnHit - When player causes damage, restore X hp
OnKill - Restore a large flat amount of hp on Kill



Bleed - Damage over time, Over 4 seconds,
Bleed will Reduce the targets hit points by 20% of the players Base Damage per Tick of Damage

Crit - % Chance to do double damage.
Fire Rate - flat Fire Rate increase.


Each Bleed effect will Tick 4 times per second, for 3 seconds. 
Applying a new bleed effect will refresh the duration all bleeds on the target.


## Armour Calculations

If you have positive armor:

Your damage taken is multiplied by 100 / (100 + Armor).
This is a number between 0 and 1.
The formula for damage reduction is: Armor / (100 + Armor).

If you have negative armor:

Your damage taken is multiplied by 2 - 100 / (100 - Armor).
This is a number between 1 and 2.
Note that the negative armor is subtracted, and two negatives make a positive.