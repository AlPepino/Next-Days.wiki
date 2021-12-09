### RadiationAffectsNVG

takes values 0/1, disable/enable interference of NVG in case of entering radiation zone

### RadiationResistanceInBuilding

takes any positive real number which represents building protection against radiation in Sv/h.

### AntiRadBlockDurationEffect

takes any positive integer which represents duration effect of anti-rad pills in seconds. 

### EffectAntiRadBlockPills

takes any positive integer which represents radiation doses reduction per second in Sv/h

### AutoRadiationReduce

takes any positive real number which represents natural reduce radiation doses in body per second in Sv/h

### ShowMissionRadius

takes string value, which represents label for safe zone area. Leaving empty disable this option.

### EnableSafePosition

takes values 0/1, disable/enable using safe position for vanilla contamined area. In case of spawning in that zone you are immediately teleported to safe location.

### UseDefaultSafePosition

takes values 0/1, disable/enable using vanilla vector array of safe positions to teleporting 

### SafePositions

array of positions (x,y). This is an alternative to declare new safe positions in case of teleporting from dangerous position to safe one.