# gt3-pc-enhanced-mods

# Make backups of the original files before using.

## All Cars 1 Credit
```
UPDATE CAR set price=1
```

## All NA-Tunes 1 Credit
```
UPDATE NATune SET price=1
```

## All Turbos 1 Credit
```
UPDATE TurbineKit SET price=1
```

## All Mufflers Upgrades 1 Credit
```
UPDATE MUFFLER SET price=1
```

## All Port Polish Upgrades 1 Credit
```
UPDATE PortPolish SET price=1
```

## All Engine Balancing Upgrades 1 Credit
```
UPDATE EngineBalance SET price=1
```

## All Displacement Upgrades 1 Credit
```
UPDATE Displacement SET price=1
```

## Unlock Region Locked Cars
Allows cars like the Diablo to appear in events.
```
UPDATE CAR SET RegionLock=0;
```

## Remove AI Max Throttle Limits
```
UPDATE EVENT SET EnemySkillA_RWD=100,
EnemySkillA_FWD=100,
EnemySkillA_4WD=100,
EnemySkillA_GTR=100,
EnemySkillB_RWD=100,
EnemySkillB_FWD=100,
EnemySkillB_4WD=100,
EnemySkillB_GTR=100,
EnemySkillC_RWD=100,
EnemySkillC_FWD=100,
EnemySkillC_4WD=100,
EnemySkillC_GTR=100,
EnemySkillC2_RWD=100,
EnemySkillC2_FWD=100,
EnemySkillC2_4WD=100,
EnemySkillC2_GTR=100
```

## Give AI Extreme Slow Down
- If you fall behind the AI cars too much they will slow down to 1% speed.
```
UPDATE EVENT SET FastEnemyRestrainMax=99;
```

## Give AI Extreme Catch Up(buggy with racing cars)
- Make the AI cars up to 500% faster if they fall too far behind.
```
UPDATE EVENT SET SlowEnemyBoostMax=500;
```

## Remove Rubberband
```
UPDATE EVENT SET FastEnemyRestrainMax=0;
UPDATE EVENT SET SlowEnemyBoostMax=0;
```

## Remove Rubberband Arcade Events Only
```
UPDATE EVENT SET FastEnemyRestrainMax=0,SlowEnemyBoostMax=0 WHERE Label LIKE("AE%") OR Label LIKE("AH%") OR Label LIKE("AN%") OR Label LIKE("AP%")
```

## Remove AI Max Throttle Limits
```
UPDATE EVENT SET EnemySkillA_RWD=100,EnemySkillA_FWD=100,EnemySkillA_4WD=100,EnemySkillA_GTR=100 WHERE Label LIKE("AE%") OR Label LIKE("AH%") OR Label LIKE("AN%") OR Label LIKE("AP%")
```

## Make AI Terrified of Corners
```
UPDATE EVENT SET EnemySkillC_RWD=1,EnemySkillC_FWD=1,EnemySkillC_4WD=1,EnemySkillC_GTR=1
```

## Make AI Terrified of Corners Arcade Events Only
```
UPDATE EVENT SET EnemySkillC_RWD=1,EnemySkillC_FWD=1,EnemySkillC_4WD=1,EnemySkillC_GTR=1 WHERE Label LIKE("AE%") OR Label LIKE("AH%") OR Label LIKE("AN%") OR Label LIKE("AP%")
```

## Give All AI Cars Most Powerful Turbo Upgrade
```
UPDATE ENEMY_CARS SET TurbineKit='tk_altoworks_sport_ltd_97_d'
```

## Give All AI Cars Most Powerful Intercooler Upgrade
```
UPDATE ENEMY_CARS SET Intercooler='Ic_z_r_2by2_tt_98_b';
```

## Give Ai Most Power Turbo Upgrades + Longer Gear Ratios
```
UPDATE ENEMY_CARS SET TurbineKit='tk_altoworks_sport_ltd_97_d';
UPDATE ENEMY_CARS SET Intercooler='Ic_z_r_2by2_tt_98_b';
UPDATE ENEMY_CARS SET FinalGear=CEIL(FinalGear * 0.7);
```

## Give AI Most Powerful Muffler Upgrade
```
UPDATE ENEMY_CARS SET Muffler='mu__156_25v6_00_c';
```

## Give AI Most Power Racing Chip Upgrades
```
UPDATE ENEMY_CARS SET Computer='co__156_25v6_00_a';
```

## Give AI Most Powerful Displacement Upgrades
```
UPDATE ENEMY_CARS SET Displacement='ds_civic_r_98_a';
```

## Give AI Most Powerful Engine Balance Upgrades
```
UPDATE ENEMY_CARS SET EngineBalance='eb__156_25v6_00_a';
```


## Give AI Most Powerful Port Polish Upgrades
```
UPDATE ENEMY_CARS SET PortPolish='pp__156_25v6_00_a';
```

## Give AI Most Powerful NA Tunr Upgrade
```
UPDATE ENEMY_CARS SET NATune='nt_beetle_20_00_c';
```

## Make Brakes Useless
```
UPDATE BRAKE SET BrakeTorqueF=0,BrakeTorqueR=0
```

## 0-100 Brake Bias
```
UPDATE BRAKE SET BrakeTorqueF=0,BrakeTorqueR=100
```


## Like The Wind
- Give All AI Cars Dodge Viper Engine, drivetrain, gearing and remove turbos and mufflers.(Changing racing modifier changes the car model)
```
UPDATE ENEMY_CARS SET Engine='en_viper_gts_00_a',TurbineKit='na',Drivetrain='dt_viper_gts_00_a',Clutch='cl_viper_gts_00_a',LSD='ls_viper_gts_00_a',Gear='ge_viper_gts_00_a',Muffler=NULL,FinalGear=3070 where Label LIKE 'ltw_h_%'
```

- Give All AI cars Escudo Engine, Alto Works Stage 3 Turbo, and leftovers from viper video.
```
UPDATE ENEMY_CARS SET Engine='en_escudo_pikespeak_00_a',TurbineKit='tk_altoworks_sport_ltd_97_d',Drivetrain='dt_viper_gts_00_a',Clutch='cl_viper_gts_00_a',LSD='ls_viper_gts_00_a',Gear='ge_viper_gts_00_a',Muffler=NULL,FinalGear=2070 where Label LIKE 'ltw_h_%'
```


## Like The Wind AI Gearing Fixes
- Uses same as my pcsx2 patch found here https://github.com/scottadkin/Gran-Turismo-3-NTSC-Patches/blob/main/LikeTheWind/AI%20Gear%20Fixes%202/8AA991B0.pnach
```
UPDATE ENEMY_CARS SET FinalGear=2100 WHERE Label='ltw_h_zonda_c12s_00';
UPDATE ENEMY_CARS SET FinalGear=2700 WHERE Label='ltw_h_esprit_sport350_00';
UPDATE ENEMY_CARS SET FinalGear=2400 WHERE Label='ltw_h_supra_rz_97';
UPDATE ENEMY_CARS SET FinalGear=3250 WHERE Label='ltw_h_arta_nsx_00';
UPDATE ENEMY_CARS SET FinalGear=3200 WHERE Label='ltw_h__787b_91';
UPDATE ENEMY_CARS SET FinalGear=3550 WHERE Label='ltw_h_gt_one_race_99';
UPDATE ENEMY_CARS SET FinalGear=2800 WHERE Label='ltw_h_cerbera_speed12_00';
UPDATE ENEMY_CARS SET FinalGear=2750 WHERE Label='ltw_h_castrol_supra_00';
UPDATE ENEMY_CARS SET FinalGear=3000 WHERE Label='ltw_h_r34_gtr_v_99';
```

## Like The Wind Adding Different AI Cars
- R390 From the GT All Star Event, z06, ctr12, 3000gt, a stock Escudo and one with a torque modifier to try and match what a player can tune.
```
INSERT INTO ENEMY_CARS ('Label', 'Car', 'Brake', 'BrakeController', 'Steer', 'Chassis', 'Lightweight', 'RacingModify', 'Engine', 'PortPolish', 'EngineBalance', 'Displacement', 'Computer', 'NATune', 'TurbineKit', 'Drivetrain', 'Flywheel', 'Clutch', 'PropellerShaft', 'LSD', 'Gear', 'Suspension', 'Intercooler', 'Muffler', 'FrontTire', 'RearTire', 'ASCC', 'TCSC', 'Wheel', 'LSDInitialF', 'LSDAccelF', 'LSDDecelF', 'LSDInitialR', 'LSDAccelR', 'LSDDecelR', 'MaxSpeed', 'Bound1F', 'Bound2F', 'Rebound1F', 'Rebound2F', 'Bound1R', 'Bound2R', 'Rebound1R', 'Rebound2R', 'DownforceF', 'DownforceR', 'CamberF', 'CamberR', 'ToeF', 'ToeR', 'StabilizerF', 'StabilizerR', 'RideHeightF', 'RideHeightR', 'SpringRateF', 'SpringRateR', 'TCSCLevel', 'ASCCLevel', 'TorqueGain', 'FinalGear') VALUES ('ltw_h_r390_race_98', 'r390_race_98', 'br_r390_race_98_a', 'a', 'n1', 'ch_r390_race_98_a', NULL, 'rm_r390_race_98_a', 'en_r390_race_98_a', NULL, NULL, NULL, NULL, NULL, 'tk_r390_race_98_a', 'dt_r390_race_98_a', NULL, 'cl_r390_race_98_a', NULL, 'ls_r390_race_98_a', 'ge_r390_race_98_a', 'su_r390_race_98_a', NULL, 'mu_r390_race_98_a', 'ft_r390_race_98_a', 'rt_r390_race_98_a', 'a', 'a', NULL, 0, 0, 0, 10, 40, 20, 40, 7, 7, 7, 7, 7, 7, 7, 7, 74, 91, 20, 10, 128, 128, 4, 4, 85, 85, 158, 138, 6, 11, 1810, 3429);
INSERT INTO ENEMY_CARS ('Label', 'Car', 'Brake', 'BrakeController', 'Steer', 'Chassis', 'Lightweight', 'RacingModify', 'Engine', 'PortPolish', 'EngineBalance', 'Displacement', 'Computer', 'NATune', 'TurbineKit', 'Drivetrain', 'Flywheel', 'Clutch', 'PropellerShaft', 'LSD', 'Gear', 'Suspension', 'Intercooler', 'Muffler', 'FrontTire', 'RearTire', 'ASCC', 'TCSC', 'Wheel', 'LSDInitialF', 'LSDAccelF', 'LSDDecelF', 'LSDInitialR', 'LSDAccelR', 'LSDDecelR', 'MaxSpeed', 'Bound1F', 'Bound2F', 'Rebound1F', 'Rebound2F', 'Bound1R', 'Bound2R', 'Rebound1R', 'Rebound2R', 'DownforceF', 'DownforceR', 'CamberF', 'CamberR', 'ToeF', 'ToeR', 'StabilizerF', 'StabilizerR', 'RideHeightF', 'RideHeightR', 'SpringRateF', 'SpringRateR', 'TCSCLevel', 'ASCCLevel', 'TorqueGain', 'FinalGear') VALUES ('ltw_h_escudo_pikespeak_00', 'escudo_pikespeak_00', 'br_escudo_pikespeak_00_a', 'n', 'n1', 'ch_escudo_pikespeak_00_a', NULL, 'rm_escudo_pikespeak_00_a', 'en_escudo_pikespeak_00_a', NULL, NULL, NULL, NULL, NULL, 'tk_escudo_pikespeak_00_a', 'dt_escudo_pikespeak_00_a', NULL, 'cl_escudo_pikespeak_00_a', NULL, 'ls_escudo_pikespeak_00_a', 'ge_escudo_pikespeak_00_a', 'su_escudo_pikespeak_00_a', NULL, 'mu_escudo_pikespeak_00_a', 'ft_escudo_pikespeak_00_a', 'rt_escudo_pikespeak_00_a', 'a', 'a', NULL, 10, 20, 10, 10, 40, 20, 0, 5, 5, 5, 5, 5, 5, 6, 7, 24, 35, 20, 10, 128, 128, 4, 4, 140, 140, 137, 65, 6, 11, 1800, 1500);
INSERT INTO ENEMY_CARS ('Label', 'Car', 'Brake', 'BrakeController', 'Steer', 'Chassis', 'Lightweight', 'RacingModify', 'Engine', 'PortPolish', 'EngineBalance', 'Displacement', 'Computer', 'NATune', 'TurbineKit', 'Drivetrain', 'Flywheel', 'Clutch', 'PropellerShaft', 'LSD', 'Gear', 'Suspension', 'Intercooler', 'Muffler', 'FrontTire', 'RearTire', 'ASCC', 'TCSC', 'Wheel', 'LSDInitialF', 'LSDAccelF', 'LSDDecelF', 'LSDInitialR', 'LSDAccelR', 'LSDDecelR', 'MaxSpeed', 'Bound1F', 'Bound2F', 'Rebound1F', 'Rebound2F', 'Bound1R', 'Bound2R', 'Rebound1R', 'Rebound2R', 'DownforceF', 'DownforceR', 'CamberF', 'CamberR', 'ToeF', 'ToeR', 'StabilizerF', 'StabilizerR', 'RideHeightF', 'RideHeightR', 'SpringRateF', 'SpringRateR', 'TCSCLevel', 'ASCCLevel', 'TorqueGain', 'FinalGear') VALUES ('ltw_h_escudo_pikespeak_00_stock', 'escudo_pikespeak_00', 'br_escudo_pikespeak_00_a', 'n', 'n1', 'ch_escudo_pikespeak_00_a', NULL, 'rm_escudo_pikespeak_00_a', 'en_escudo_pikespeak_00_a', NULL, NULL, NULL, NULL, NULL, 'tk_escudo_pikespeak_00_a', 'dt_escudo_pikespeak_00_a', NULL, 'cl_escudo_pikespeak_00_a', NULL, 'ls_escudo_pikespeak_00_a', 'ge_escudo_pikespeak_00_a', 'su_escudo_pikespeak_00_a', NULL, 'mu_escudo_pikespeak_00_a', 'ft_escudo_pikespeak_00_a', 'rt_escudo_pikespeak_00_a', 'a', 'a', NULL, 10, 20, 10, 10, 40, 20, 0, 5, 5, 5, 5, 5, 5, 6, 7, 24, 35, 20, 10, 128, 128, 4, 4, 140, 140, 137, 65, 6, 11, 1000, 1900);
INSERT INTO ENEMY_CARS ('Label', 'Car', 'Brake', 'BrakeController', 'Steer', 'Chassis', 'Lightweight', 'RacingModify', 'Engine', 'PortPolish', 'EngineBalance', 'Displacement', 'Computer', 'NATune', 'TurbineKit', 'Drivetrain', 'Flywheel', 'Clutch', 'PropellerShaft', 'LSD', 'Gear', 'Suspension', 'Intercooler', 'Muffler', 'FrontTire', 'RearTire', 'ASCC', 'TCSC', 'Wheel', 'LSDInitialF', 'LSDAccelF', 'LSDDecelF', 'LSDInitialR', 'LSDAccelR', 'LSDDecelR', 'MaxSpeed', 'Bound1F', 'Bound2F', 'Rebound1F', 'Rebound2F', 'Bound1R', 'Bound2R', 'Rebound1R', 'Rebound2R', 'DownforceF', 'DownforceR', 'CamberF', 'CamberR', 'ToeF', 'ToeR', 'StabilizerF', 'StabilizerR', 'RideHeightF', 'RideHeightR', 'SpringRateF', 'SpringRateR', 'TCSCLevel', 'ASCCLevel', 'TorqueGain', 'FinalGear') VALUES ('ltw_h_ctr2_00', 'ctr2_00', 'br_ctr2_00_a', 'n', 'n1', 'ch_ctr2_00_a', NULL, 'rm_ctr2_00_a', 'en_ctr2_00_a', NULL, NULL, NULL, NULL, NULL, 'tk_ctr2_00_a', 'dt_ctr2_00_a', NULL, 'cl_ctr2_00_a', NULL, 'ls_ctr2_00_a', 'ge_ctr2_00_a', 'su_ctr2_00_c', NULL, NULL, 'ft_ctr2_00_e', 'rt_ctr2_00_e', 'a', 'a', NULL, 0, 0, 0, 7, 30, 15, 0, 5, 5, 5, 5, 5, 5, 5, 5, 29, 47, 10, 5, 128, 128, 2, 2, 130, 130, 72, 93, 6, 11, 1850, 3100);
INSERT INTO ENEMY_CARS ('Label', 'Car', 'Brake', 'BrakeController', 'Steer', 'Chassis', 'Lightweight', 'RacingModify', 'Engine', 'PortPolish', 'EngineBalance', 'Displacement', 'Computer', 'NATune', 'TurbineKit', 'Drivetrain', 'Flywheel', 'Clutch', 'PropellerShaft', 'LSD', 'Gear', 'Suspension', 'Intercooler', 'Muffler', 'FrontTire', 'RearTire', 'ASCC', 'TCSC', 'Wheel', 'LSDInitialF', 'LSDAccelF', 'LSDDecelF', 'LSDInitialR', 'LSDAccelR', 'LSDDecelR', 'MaxSpeed', 'Bound1F', 'Bound2F', 'Rebound1F', 'Rebound2F', 'Bound1R', 'Bound2R', 'Rebound1R', 'Rebound2R', 'DownforceF', 'DownforceR', 'CamberF', 'CamberR', 'ToeF', 'ToeR', 'StabilizerF', 'StabilizerR', 'RideHeightF', 'RideHeightR', 'SpringRateF', 'SpringRateR', 'TCSCLevel', 'ASCCLevel', 'TorqueGain', 'FinalGear') VALUES ('ltw_h_corvette_z06_00', 'corvette_z06_00', 'br_corvette_z06_00_a', 'n', 'n1', 'ch_corvette_z06_00_a', NULL, 'rm_corvette_z06_00_a', 'en_corvette_z06_00_a', NULL, NULL, NULL, NULL, NULL, 'na', 'dt_corvette_z06_00_a', NULL, 'cl_corvette_z06_00_a', NULL, 'ls_corvette_z06_00_a', 'ge_corvette_z06_00_a', 'su_corvette_z06_00_c', NULL, NULL, 'ft_corvette_z06_00_d', 'rt_corvette_z06_00_d', 'a', 'a', NULL, 0, 0, 0, 7, 30, 15, 0, 5, 5, 5, 5, 5, 5, 5, 5, 29, 47, 10, 5, 128, 128, 2, 2, 100, 100, 97, 88, 6, 11, 2350, 3200);
INSERT INTO ENEMY_CARS ('Label', 'Car', 'Brake', 'BrakeController', 'Steer', 'Chassis', 'Lightweight', 'RacingModify', 'Engine', 'PortPolish', 'EngineBalance', 'Displacement', 'Computer', 'NATune', 'TurbineKit', 'Drivetrain', 'Flywheel', 'Clutch', 'PropellerShaft', 'LSD', 'Gear', 'Suspension', 'Intercooler', 'Muffler', 'FrontTire', 'RearTire', 'ASCC', 'TCSC', 'Wheel', 'LSDInitialF', 'LSDAccelF', 'LSDDecelF', 'LSDInitialR', 'LSDAccelR', 'LSDDecelR', 'MaxSpeed', 'Bound1F', 'Bound2F', 'Rebound1F', 'Rebound2F', 'Bound1R', 'Bound2R', 'Rebound1R', 'Rebound2R', 'DownforceF', 'DownforceR', 'CamberF', 'CamberR', 'ToeF', 'ToeR', 'StabilizerF', 'StabilizerR', 'RideHeightF', 'RideHeightR', 'SpringRateF', 'SpringRateR', 'TCSCLevel', 'ASCCLevel', 'TorqueGain', 'FinalGear') VALUES ('ltw_h_mini_cooper_13i_00', 'mini_cooper_13i_00', 'br_mini_cooper_13i_00_a', 'n', 'n1', 'ch_mini_cooper_13i_00_a', 'lw_mini_cooper_13i_00_c', 'rm_mini_cooper_13i_00_a', 'en_mini_cooper_13i_00_a', 'pp_mini_cooper_13i_00_a', 'eb_mini_cooper_13i_00_a', 'ds_mini_cooper_13i_00_a', 'co_mini_cooper_13i_00_a', 'nt_mini_cooper_13i_00_a', 'tk_mini_cooper_13i_00_c', 'dt_mini_cooper_13i_00_a', NULL, 'cl_mini_cooper_13i_00_a', NULL, 'ls_mini_cooper_13i_00_e', 'ge_mini_cooper_13i_00_c', 'su_mini_cooper_13i_00_a', NULL, 'mu_mini_cooper_13i_00_c', 'ft_mini_cooper_13i_00_c', 'rt_mini_cooper_13i_00_c', 'a', 'a', NULL, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 30, 42, 0, 0, 128, 128, 1, 1, 105, 105, 32, 27, 6, 11, 15333, 900);
UPDATE EVENT SET 'Opponent12'='ltw_h_r390_race_98','Opponent13'='ltw_h_escudo_pikespeak_00','Opponent14'='ltw_h_escudo_pikespeak_00_stock','Opponent15'='ltw_h_ctr2_00','Opponent16'='ltw_h_corvette_z06_00','Opponent17'='ltw_h_gto_tt_99',Opponent18='ltw_h_mini_cooper_13i_00' WHERE Label='Gwind_h_0001'
```


## TVR Speed 12 Extra Upgrades
- Mufflers
```
INSERT INTO MUFFLER ('Label', 'Car', 'Kind', 'TorqueTopRate', 'TorqueBottomRate', 'Price') VALUES ('mu_cerbera_speed12_00_a', 'cerbera_speed12_00', 1, 104, 104, 4800);
INSERT INTO MUFFLER ('Label', 'Car', 'Kind', 'TorqueTopRate', 'TorqueBottomRate', 'Price') VALUES ('mu_cerbera_speed12_00_b', 'cerbera_speed12_00', 2, 107, 107, 5555);
INSERT INTO MUFFLER ('Label', 'Car', 'Kind', 'TorqueTopRate', 'TorqueBottomRate', 'Price') VALUES ('mu_cerbera_speed12_00_c', 'cerbera_speed12_00', 3, 122, 122, 6666);
```
- Racing Chip
```
INSERT INTO COMPUTER ('Label', 'Car', 'Kind', 'TorqueTopRate', 'TorqueBottomRate', 'Price') VALUES ('nt_cerbera_speed12_00_a', 'cerbera_speed12_00', 1, 104, 104, 1234);
```
- Engine Balancing 
```
INSERT INTO 'main'.'ENGINEBALANCE' ('Label', 'Car', 'Kind', 'CurveRpmAdd', 'RevLimitAdd', 'TorqueTopRate', 'TorqueBottomRate', 'Price') VALUES ('eb_cerbera_speed12_00_a', 'cerbera_speed12_00', 1, 1, 1, 102, 102, 12333);
```

- NA Tune
```
INSERT INTO NATUNE ('Label', 'Car', 'Kind', 'CurveRpmAdd', 'RevLimitAdd', 'TorqueTopRate', 'TorqueBottomRate', 'Price') VALUES ('nt_cerbera_speed12_00_b', 'cerbera_speed12_00', 2, 3, 2, 251, 248, 24000);
INSERT INTO NATUNE ('Label', 'Car', 'Kind', 'CurveRpmAdd', 'RevLimitAdd', 'TorqueTopRate', 'TorqueBottomRate', 'Price') VALUES ('nt_cerbera_speed12_00_c', 'cerbera_speed12_00', 3, 5, 3, 457, 456, 676767);

```

## Failed Attempt to Remove AI Driving Aids
```


INSERT INTO ASCC ("Label", "Car", "Kind", "VSCParam1Levels", "VSCParam1Default", "VSCParam2", "VSCParam1Min", "VSCParam1Max", "VSCBrakeOn", "VSCBrakeOff", "VSCParamBLevels", "VSCParamBMin", "VSCParamBMax", "VSCParamBDefault", "VUCBrakeOn", "VUCBrakeOff", "VUCParam1Levels", "VUCParam1Min", "VUCParam1Max", "VUCParam1Default", "VUCParam2", "VUCParamBLevels", "VUCParamBMin", "VUCParamBMax", "VUCParamBDefault", "Price") VALUES ('really_off', '00000', 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0);
INSERT INTO TCSC ("Label", "Car", "Kind", "TCSDefault", "TCSLevels", "ThrottleGain", "FadeGain", "TCSMin", "TCSMax", "FadeStart", "Price") VALUES ('really_off', '00000', 0, 0, 0, 0, 0, 0, 0, 0, 0);
UPDATE ENEMY_CARS SET ASCC='really_off', TCSC='really_off', TCSCLevel=0, ASCCLevel=0;

```


## Make all cars 4wd
```
UPDATE ENEMY_CARS SET DriveTrain='dt_fto_lm_race_00_a';
UPDATE CAR SET DriveTrain='dt_fto_lm_race_00_a';
```

## Make na Turbo Overpowered
Cars without turbos get 3x power
```
UPDATE TURBINEKIT SET TorqueBottomRate=300,TorqueTopRate=300 WHERE Label='na'
```