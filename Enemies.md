0.0.5.1

Enemies -  
Enemies will Have a Level that will give them their Stats as the game progresses  

`enemyLevel = 1 + (coeff - playerFactor)/0.33`  

No matter the number of players or difficulty, this means that enemies should always start at level 1.  

`enemyXpReward = coeff * monsterValue * rewardMultiplier` - Giving the Player Exp on Death  
`enemyGoldReward = 2 * coeff * monsterValue * rewardMultiplier` - Giving the Player Currency on Death  

monsterValue and rewardMultiplier are taken from the Spawning Director

Current Enemies
* Low
* Light
* Average
* High
* Extreme 

Spider (M) - Blue Spider - Average Damage, Average Attack Speed, Average Health, Average Speed  
Spider (S) - Glass Spider - Light Damage, High Attack Speed, Low Health, High Speed  
Spider (L) - Red Spider - High Damage, Light Attack Speed, High Health, Light Speed



All AI is very Basic and needs some TLC