Run `/undeadArmies dumpConfig` command in game to get all configurations that can be changed.

**If a configuration cannot be loaded, no errors will be provided instead, it will simply skip the value, and use the default one.**

## Format
All configurations use this format:
```
name
{
option 1 name{value}
}
```

Example:
```
stacking
{
    enable{false}
}
```
## Value Types
Boolean = true/false or t/f or y/n

Decimal = 1.2 or 4.2 or 3.3

Number = 1 or 2 or -2

# Special configuration for mining.specific
```
  specific
  --> this is used to manually specify block hp for any block.
  {}
```

### Here is the syntax:
```
specific 
{
  {
    {block (String)}{blockHp (Decimal)}{type, (Boolean)}
  }
}
```
### block (String)

the full string for the block, supports nbt as well.

The example below sets the block as dirt
```
{minecraft:dirt}
```

### blockHp (Decimal)

the block hp for the block

the example below sets the block hp as 100.35
```
{100.35}
```

### type (Boolean)

By default, this value is set to **true**

This value tells the mod whether or not the block should be regarded as generic (for all blocks) or nbt-specific (for blocks whose's nbt is exactly the same)

Here is an example of generic vs nbt specific when comparing if 2 blocks are the same or not.
| blockA | blockB| generic (type = true) | nbt-specific (type = false)|
| --- | --- | --- | --- |
| minecraft:chest | minecraft:chest[facing=east] | yes | no |
| minecraft:chest[facing=north] | minecraft:chest[facing=north] | yes | yes |
| minecraft:chest[facing=south] | minecraft:chest[facing=south] | yes | yes |

the example below sets the type to be nbt-specific (type = false)
```
{false}
```

### Putting it all together

the example below sets a dirt block to have 100 block hp 

```
{
  {{minecraft:dirt}{100}} 
}
```

the example below sets chests facing east to have 40 block hp and chests facing west to have 10 block hp

```
{
  {{chest[facing=east]}{40}{false}}
  {{chest[facing=west]}{10}{false}}
}
```

the example below sets the block hp of dirt and chests to be 5000

```
{
  {{minecraft:chest}{5000}} 
  {{minecraft:dirt}{5000}}
}
```

