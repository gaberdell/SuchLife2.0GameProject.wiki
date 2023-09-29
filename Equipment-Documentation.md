# General Info
&nbsp;&nbsp;&nbsp;&nbsp; This section will encompass common things that both Armor and Weapon have.
## Rarity
&nbsp;&nbsp;&nbsp;&nbsp; There will be 6 tiers of equipment, each will have different conditions on how each sub-stat is given. 


<ins>**Equipment Rarity**</ins>

|Rarity| Surplus (gray)|Common (green) |Uncommon (blue)|Epic (purple)  |Legendary (gold)|Mythic (red)  |
|:-----|:-:|:-:|:-:|:-:|:-:|:-:|
| # of starting sub-stats    |  1             |     1          |      2         |        3       |        4       |       5        |
| Max # of sub-stats    |       3        |       3        |          3     |         4      |      4         |        5       |
| Note    |               |               |               |               |               |      Usually have pre-determine stats         |


## Crafting
&nbsp;&nbsp;&nbsp;&nbsp; You must obtain a blueprint first before you craft your equipment. Blueprints for items from Surplus to Legendary can be obtained through research. Mythic item blueprints can only be obtained through doing boss fights. If you do not like equipment that you just craft, you can recycle it to get <ins>**floor(half)**</ins> of the hunting material back. The refund amount increases depending on the blacksmith level of the MC. When calculating the percent reduction on crafting related requirement, always use <ins>**floor()**</ins> to get the final number.

## Enhancements
&nbsp;&nbsp;&nbsp;&nbsp; You can enhance your equipment up to +20, and every 4 levels, the sub-stats can either be added in or will be randomly upgraded. Equipment has a [wear and tear system](#wear-and-tear-system). Below is the enhancement chart for all the available rarity. For future-proof, please record the percentage stat increase/new substats.

<ins>**Equipment enhancement**</ins>
|     Grade        |     +4                   |     +8                   |     +12                  |     +16                  |     +20                  |
|:-----------------|:-------------------------|:-------------------------|:-------------------------|:-------------------------|:-----------------------|
|     Surplus      |     Substat   enhance    |     New substat          |     Substat   enhance    |     New substat          |     Substat   enhance    |
|     Common       |     Substat   enhance    |     New substat          |     Substat   enhance    |     New substat          |     Substat   enhance    |
|     Uncommon     |     Substat   enhance    |     Substat   enhance    |     Substat enhance      |     New substat          |     Substat   enhance    |
|     Epic         |     Substat   enhance    |     Substat   enhance    |     New substat          |     Substat   enhance    |     Substat   enhance    |
|     Legendary    |     Substat   enhance    |     Substat   enhance    |     Substat   enhance    |     Substat   enhance    |     Substat   enhance    |
|     Mythic       |     Substat   enhance    |     Substat   enhance    |     Substat   enhance    |     Substat   enhance    |     Substat   enhance    |

&nbsp;&nbsp;&nbsp;&nbsp; As you enhance your equipment, the EXP requirement increases. The increase will be linear most of the time. The total EXP = Base EXP * Sum of all multipliers. For example: the base exp of a Mythic item is 500, and the sum of the multiplier is 205.25, therefore, the total EXP that it takes for the player to enhance a Mythic item up to max level is 102,625.
|     Rarity    |     Surplus    |     Common    |     Uncommon    |     Epic    |     Legendary    |     Mythic    |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|     Base Exp    |     150    |     200    |     250    |     300    |     400    |     500    |


<ins>**EXP requirement for enhancement**</ins>
|     EXP level enhancement    |     Multiplier    |
|:---:|:---:|
|     +0    |     1.0x    |
|     +1    |     1.25x    |
|     +2    |     1.5x    |
|     +3    |     2.0x    |
|     +4    |     2.5x    |
|     +5    |     3.5x    |
|     +6    |     4.5x    |
|     +7    |     5.0x    |
|     +8    |     5.5x    |
|     +9    |     6.0x    |
|     +10    |     6.5x    |
|     +11    |     7.0x    |
|     +12    |     8.0x    |
|     +13    |     9.0x    |
|     +14    |     10.0x    |
|     +15    |     13.0x    |
|     +16    |     17.0x    |
|     +17    |     21.0x    |
|     +18    |     24.0x    |
|     +19    |     27.0x    |
|     +20    |     30.0x    |

&nbsp;&nbsp;&nbsp;&nbsp; Multiplier increase linear for most of the enhancement level until the few levels at the end. When the stat is a decimal, **use round it up to the nearest whole number**. This multiplier applies to all rarity. The multiplier will be calculated using base main stat. For example, if an equipment with a base stat of 10% atk that is enhanced to +12, the result would be 37.5% attack increase, but since we are rounding up to the nearest whole number, the result would be 38% atk.

<ins>**Main stat multiplier**</ins>
|     Level   enhancement    |     Multiplier    |     Increment    |
|:---:|:---:|:---:|
|     +0    |     1.0x    |          |
|     +1    |     1.2x    |     0.2     |
|     +2    |     1.4x    |     0.2     |
|     +3    |     1.6x    |     0.2     |
|     +4    |     1.8x    |     0.2     |
|     +5    |     2.0x    |     0.2     |
|     +6    |     2.2x    |     0.2     |
|     +7    |     2.4x    |     0.2     |
|     +8    |     2.6x    |     0.2     |
|     +9    |     2.85x    |     0.25     |
|     +10    |     3.15x    |     0.25    |
|     +11    |     3.45x    |     0.25    |
|     +12    |     3.75x    |     0.25    |
|     +13    |     4.05x    |     0.25    |
|     +14    |     4.35x    |     0.25    |
|     +15    |     4.65x    |     0.25    |
|     +16    |     4.95x    |     0.25    |
|     +17    |     5.3x    |     0.35    |
|     +18    |     5.8x    |     0.50    |
|     +19    |     6.55x    |     0.75    |
|     +20    |     8x    |     1.45    |

## Substats Rolling Range calculation
Adding any new substat through equipment enhancement will be done using this formula: ${1 \over t - n - 1}$, where ‘t’ is the total number of substats, and ‘n’ is the number of substats that is already in that gear and number 1 there is the main stat. You cannot have duplicate substats and the newly added substat cannot be the same as the main stat. For example, a ring has an %Atk main stats and 3 other substats. There are total of 12 substats, including %Atk and 3 other substats. According to the formula, chances of getting a substat x = ${1 \over 12 - 3 - 1}$ = ${1 \over 8}$. As there are more substats, the chance of getting substat ‘x’ will increase.

## Substats increase probability
Attack






# Armor Info
## Wear And Tear System

# Weapon Info

# Tools Info

# Weapon and Tools slots

# Experimental Weapons