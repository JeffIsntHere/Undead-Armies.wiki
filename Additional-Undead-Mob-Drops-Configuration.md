# This optional configuration enables undead mobs to drop loot based off how hard it is to kill them.

If there are any questions, feel free to create an issue.

## Configuration

`item:{}`

The item that you want to drop. It supports nbt as well. 

Examples:
* `item:{minecraft:air}` this is the default.
* `item:{minecraft:green_wool}`
* `item:{netherite_sword[enchantments={levels:{'sweeping_edge':3,'sharpness':5,'fire_aspect':2,'looting':2,'unbreaking':3,'mending':1}}]}`
***

`quota:{}`

It is just `chance * 1/power`, although you can treat it as chance of the item dropping.

Examples:
* `quota:{0.0}` this is the default.
* `quota:{0.1}`
* `quota:{1.2}`
***

`reducer:{}`

It reduces quota additionally. Can be used to limit drop amounts. 

Examples:
* `reducer:{1.0}` this is the default.
* `reducer:{99999.34}` setting the number to be 1 lower than quota effectively limits the amount of drops to 1.
***

`minimumPower:{}`

How strong or how much power an undead mob needs to be to be able to drop this.

Examples:
* `minimumPower:{0.0}` this is default.
* `minimumPower:{3.2}` 

## Putting it all together

Make sure to put the text in undead_armies/loot

Example one:

`{
    item:{minecraft:green_wool}
    quota:{1.0}
}
`

In this example, minimumPower and reducer is set to default. This example makes undead mobs drop green wool when they die 100% of the time.

Example two:
`{
    item:{minecraft:green_wool}
    quota:{0.5}
}
{
    item:{minecraft:red_wool}
    quota:{0.5}
}
`

In this example, minimumPower and reducer is set to default. This example makes undead mobs drop green wool when they die 100% of the time.