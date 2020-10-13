# Items and Stats

## Items and Stat Changes
### Name -- Rarity(Not Yet Implemented) -- Stat Change (Per Stack Change)
 - Bleed           | Common |  15% chance to bleed target (+ 15%)`  
 - Critical Chance | Common |  10% chance to do double Damage (+10%)`  
 - Fire Rate       | Common |  15% Attack Speed (+15%)`  
 - Move Speed      | Common |  10% Move Speed (+10%)`  
 - Amour           | Common |  10 Armour (+10)`  
  

Bleed - Damage over time, Over 4 seconds.  
Bleed will Reduce the targets hit points by 20% of the players Base Damage per Tick of Damage.  
Each Bleed effect will Tick 4 times per second, for 3 seconds.  
Applying a new bleed effect will refresh the duration all bleeds on the target.  

Crit - % Chance to do double damage.  

Fire Rate - Increases the Players Attack Speed, I might need to add Diminishing returns to this, as it might get a bit crazy high with little effort.  
Move Speed - Increases the Players Move Speed, Again, might need to Add Diminishing Returns on this. Needs Testing.   

# Armour Calculations

If you have positive armor:  

Your damage taken is multiplied by 100 / (100 + Armor).  
This is a number between 0 and 1.  
The formula for damage reduction is: Armor / (100 + Armor).  

If you have negative armor:  

Your damage taken is multiplied by 2 - 100 / (100 - Armor).  
This is a number between 1 and 2.  
Note that the negative armor is subtracted, and two negatives make a positive.  


## Planned but not fleshed out Items  
  
--- Healing ---  
Overtime - Small % of HP Restored over time  
Overtime Out of Combat - when not in combat, Restore Medium % Health over time  
  
--- Damage ---  
Deal More Damage to Bosses  
  
--- Movement ---  
Faster Sprinting - Flat move speed increase  
Armour While Sprinting - if Sprinting add flat armour value  
  
--- Healing ---  
OnHit - When player causes damage, restore X hp  
OnKill - Restore a large flat amount of hp on Kill  

