# Mechanics Info
Note: All of the calculations are subject to balancing in the future.

## Damage Mitigation calculation
&nbsp;&nbsp;&nbsp;&nbsp; There will be 2 types of armor: Physical armor and Magic armor. MC will both have physical armor and magic armor. The damage taken will be calculated separately. If a weapon is a hybrid (deal both physical damage and magic damage), the damage applied to the player is the combination of 2 damage type after applying the damage reduction below.

* Physical Mitigation
   - Provide entities with physical damage reduction.
   - Gear with ‘Armor’ stats will decrease damage taken.
   - For any subsequent defense_buff, add it into the enemy_defense (enemy_defense + defense_buff + defense_buff + …)
      - Formula: 
$({1.25 \over {(enemy_defense+defense_buff)*(1-def_reduction_coef) \over 375)} + 1.5}) + 0.1$


