### DisableStaminaPerkWhenAiming

takes values 0/1, disable/enable this feature. 1 means no stamina boost while aiming

### PenalizedSkillAfterDeath

takes float array with 2 elements. First element representing minimal level to enable EXP penalization. Second number representing EXP multiplier when player died with life insurance or enabled `"SecureReachedSkill":1` [here](https://github.com/AlPepino/Next-Days/wiki/ND_1_RP_Options.json) 

### LevelMdf

float array representing perk behavior for every perk level. 1 means vannilla settings. Float number represents stamina modifier multiplier (lower number increase stamina)

### RequiredExp

float array representing required EXP for every perk level. Count of elements must be equel to LevelMdf count!!!