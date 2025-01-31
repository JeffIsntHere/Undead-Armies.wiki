# This optional configuration enables undead mobs to drop loot based off how hard it is to kill them.

If there are any questions, feel free to create an issue.

### Power

An estimation of how strong an undead mob is. It is calculated using this formula:

`(attack damage + 3) * (hp + armor point^2) * sqrt(movement speed on land + movement efficiency)`

## Configuration

### Item

The item that you want to drop. It supports nbt as well. 

Examples:
* `item:{minecraft:air}` this is the default.
* `item:{minecraft:green_wool}`
* `item:{netherite_sword[enchantments={levels:{'sweeping_edge':3,'sharpness':5,'fire_aspect':2,'looting':2,'unbreaking':3,'mending':1}}]}`
***

### Quota

Defined as `chance * 1/power`, it is used in calculating amount of items to be dropped.

On calculating, this value is multiplied by the mob's power. 

Then it is reduced by an random decimal from 0.0 to 1.0 and reduced again by the value in reducer.

It will keep being reduced until it is 0 or negative.

The amount of times this value is reduced will become the amount of items to be dropped. 


Examples:
* `quota:{0.0}` this is the default.
* `quota:{0.1}`
* `quota:{1.2}`
***

### Reducer

It reduces quota additionally. Can be used to limit drop amounts. 

Examples:
* `reducer:{1.0}` this is the default.
* `reducer:{99999.34}` setting the number to be 1 lower than quota effectively limits the amount of drops to 1.
***

### Minimum Power

How much power an undead mob needs to be to be able to drop this.

Examples:
* `minimumPower:{0.0}` this is default.
* `minimumPower:{3.2}` 

## Examples

Make sure to put the text in undead_armies/loot

==== example one ====
```
{
    item:{minecraft:green_wool}
    quota:{1.0}
}
```
==== example one ====

==== example two ====
```
{
    item:{minecraft:green_wool}
    quota:{0.5}
}
{
    item:{minecraft:red_wool}
    quota:{0.5}
}
```
==== example two ====

==== example three ====
```
{
    item:{minecraft:green_wool}
    quota:{0.5}
}
{
    item:{minecraft:red_wool}
    quota:{0.5}
}
```
==== example three ====
```
{
    item:{netherite_sword[enchantments={levels:{'sweeping_edge':3,'sharpness':5,'fire_aspect':2,'looting':2,'unbreaking':3,'mending':1}}]}
    quota:{1.0}
    reducer:{0.5}
    minimumPower:{2.0}
}
```
