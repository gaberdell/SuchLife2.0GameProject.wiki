# Mechanics Info
Note: All of the calculations are subject to balancing in the future. More will be add in later as the development continues

## Damage Mitigation calculation
&nbsp;&nbsp;&nbsp;&nbsp; There will be 2 types of armor: Physical armor and Magic armor. MC will both have physical armor and magic armor. The damage taken will be calculated separately. If a weapon is a hybrid (deal both physical damage and magic damage), the damage applied to the player is the combination of 2 damage type after applying the damage reduction below.

* Physical Mitigation
   - Provide entities with physical damage reduction.
   - Gear with ‘Armor’ stats will decrease damage taken.
   - For any subsequent defenseBuff, add it into the enemydefense (enemyDefense + defenseBuff + defenseBuff + …)
      - Formula: <br> $\Huge ({1.25 \over {(enemyDefense + defenseBuff)*(1 - defReductionCoef) \over 375} + 1.5}) + 0.1$

* Magic mitigation
   - Provide entities with magic damage reduction.
   - Gear with ‘Magic’ stats will decrease damage taken.
   - For any subsequent defenseBuff, add it into the enemyDefense (enemyDefense + defenseBuff + defenseBuff + …)
      -	Formula: <br> $\Huge ({1.25 \over {(enemyDefense + defenseBuff) * (1 - defReductionCoef) \over 375} + 1.5}) + 0.1$

## Dodge as damage mitigation
&nbsp;&nbsp;&nbsp;&nbsp; Dodge will allow you to significantly reduce incoming damage to the entities. This mechanics will only apply to the MC, NPC (Both hostile and non-hostile human and humanoid creature), and Boss enemy. Once an entity “dodges” an attack, the damage applied to that entity will be cut by half. Max dodge chance can go as high as 90%. Any excess dodge chance would be removed.

## Agility and Accuracy Interaction
&nbsp;&nbsp;&nbsp;&nbsp; Agility (dodge chance) and accuracy (hit chance) will both be percentage and it’s an additive calculation. For example, if you have 50% dodge chance and 25% hit chance (accuracy), the final dodge chance would be 25%.
* Formula: Final dodge chance= Dodge chance - hit chance

## Applied Damage calculations
Terminology:
1. baseAttack: MC’s base attack at the current level
2. RarityAdditionalAttack: "rarity additional attack" chart in [Equipment Documentation](https://github.com/LordChunky/RCOSLife2.0GameProject/wiki/Equipment-Documentation#weapon-rarity) document
3. weapon_attack: attack stat of the weapon
4. equipment_attack: MC’s base attack + attack stats increase after equipping armor pieces.
5. total_attack = (base_attack + equipment_attack + weapon_attack + rarity_additional_attack) * attack_buff