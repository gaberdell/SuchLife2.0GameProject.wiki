# Mechanics Info
Note: All of the calculations are subject to balancing in the future.

## Damage Mitigation calculation
&nbsp;&nbsp;&nbsp;&nbsp; There will be 2 types of armor: Physical armor and Magic armor. MC will both have physical armor and magic armor. The damage taken will be calculated separately. If a weapon is a hybrid (deal both physical damage and magic damage), the damage applied to the player is the combination of 2 damage type after applying the damage reduction below.

* Physical Mitigation
   - Provide entities with physical damage reduction.
   - Gear with ‘Armor’ stats will decrease damage taken.
   - For any subsequent defense_buff, add it into the enemy_defense (enemy_defense + defense_buff + defense_buff + …)
      - Formula: <br>
$\Huge ({1.25 \over {(enemy_defense+defense_buff)*(1-def_reduction_coef) \over 375)} + 1.5}) + 0.1$

* Magic mitigation
   - Provide entities with magic damage reduction.
   - Gear with ‘Magic’ stats will decrease damage taken.
   - For any subsequent defense_buff, add it into the enemy_defense (enemy_defense + defense_buff + defense_buff + …)
      -	Formula: <br>
$\Huge ({1.25 \over {(enemy_defense+defense_buff)*(1-def_reduction_coef) \over 375)} + 1.5}) + 0.1$

## Dodge as damage mitigation
&nbsp;&nbsp;&nbsp;&nbsp; Dodge will allow you to significantly reduce incoming damage to the entities. This mechanics will only apply to the MC, NPC (Both hostile and non-hostile human and humanoid creature), and Boss enemy. Once an entity “dodges” an attack, the damage applied to that entity will be cut by half. Max dodge chance can go as high as 90%. Any excess dodge chance would be removed.

## Agility and Accuracy Interaction
&nbsp;&nbsp;&nbsp;&nbsp; Agility (dodge chance) and accuracy (hit chance) will both be percentage and it’s an additive calculation. For example, if you have 50% dodge chance and 25% hit chance (accuracy), the final dodge chance would be 25%.
* Formula: Final dodge chance= Dodge chance - hit chance

## Applied Damage calculations
