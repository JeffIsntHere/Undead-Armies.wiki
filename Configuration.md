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



