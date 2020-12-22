#### 1. Anvil Pisces has mismatched retro thruster strength

`EntityClassDefinition.ANVL_Pisces_Thruster_Retro_Right` has `thrustCapacity="121454"`, but `EntityClassDefinition.ANVL_Pisces_Thruster_Retro_Left` has `thrustCapacity="421454"`. Both have the same burn rate.

#### 2. Drake Caterpillar has wrong role
The Drake Caterpillar's `vehicleRole` is `@vehicle_class_mediumfreight` but it should probably be `@vehicle_class_heavyfreight` (currently it shows up as the same size as a regular Freelancer).

#### 3. Anvil Carrack has weird mass value
The root `Part` has got `mass="97858‬.0d"` and a unicode PDF marker at the end. This is weird because a) it is the only non-numeric mass in the data and b) it seems far too low. Mass should be about 6,440,971kg (as it accelerates at 2.5G)

#### 4. Aegis Avenger has got a PDF marker at the end of its `mass`
Maybe not an issue, but I can't parse such strings as numbers.

#### ~~5. The Gladius' life support has got a S1 weapon hardpoint~~
~~`EntityClassDefinition.LFSP_Gladius` has got an `SItemPortDef` which accepts a `WeaponGun.Gun` or a `Turret.GunTurret`.~~

#### 6. The Tumbril Cyclone AA's turret module is marked as a cargo container
`EntityClassDefinition.TMBL_Cyclone_Module_AntiAir` has got `AttachDef type="Container" subType="Cargo"` but should probably be `AttachDef type="TurretBase" subType="MannedTurret"`

#### 7. The Nova Venom Rocket used in the Rattler II is marked as size 9
`EntityClassDefinition.NOVP_Rocket_Venom_S1_Strike_TL_IR` has `AttachDef size="9"` and `DamageEnergy` of 395620.4!