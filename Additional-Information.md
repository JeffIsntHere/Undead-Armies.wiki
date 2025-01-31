## Definitions
### Power
A Number that represents how strong an undead mob is. This formula is used to calculate power

`(attack damage + 3) * (max_health + armor_point^2) * sqrt(movement speed on land + movement speed on sea) / 160`

### Quota
Quota is defined as `chance * 1/power`. 

### Reducer
Reduces the quota by an additional amount after every attempt at dropping loot.
## How it works
Everytime an undead mob dies, it will attempt to drop additional loot.
