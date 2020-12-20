#### 1. Anvil Pisces has mismatched retro thrusters

`ANVL_Pisces_Thruster_Retro_Right` has 121kN thrust, `ANVL_Pisces_Thruster_Retro_Left` has 421kN

#### 3. Drake Caterpillar has wrong role
The Drake Caterpillar's `vehicleRole` is `@vehicle_class_mediumfreight` but it should probably be `@vehicle_class_heavyfreight` (currently it shows up as the same size as a regular Freelancer).

#### 4. Anvil Carrack has wrong mass
The root part has got `mass="97858‬.0d"` and a PDF marker at the end. Mass should probably be about 6,440,971kg (as it accelerates at 2.5G)

#### 5. Aegis Avenger has got a PDF marker at the end of its `mass`
Maybe not an issue, but I can't parse such strings as numbers.

#### 6. The Gladius' life support has got a S1 weapon hardpoint
`EntityClassDefinition.LFSP_Gladius` has cot an `SItemPortDef` which accepts a `WeaponGun.Gun` or a `Turret.GunTurret`.

#### 7. The Tumbril Cyclone AA's turret module is marked as a cargo container
`AttachDef Type="Container" SubType="Cargo"` should probably be `AttachDef Type="TurretBase" SubType="MannedTurret"`
