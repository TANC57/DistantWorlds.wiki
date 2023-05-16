Configurability was added in v1.0.5 and currently under development.

When starting the game, Distant Worlds mod will generate a configuration file with the path "_.minecraft/config/distantworlds-common.toml_". There you can find some values and change them:

### Main
-  `Grant Guide Books` (Default: true)

If enabled, you will receive guide books during the game

### Teleportation
-  `Require Dimension` (Default: true)

If enabled, teleporting to mod dimensions can only be done from a certain other dimension
-  `Garhenna Teleportation Height` (Default: 6.0, Limitation: ≥0)

Maximum height required for teleportation to Garhenna dimension (Null value allows any)
-  `Allow Portals` (Default: false)

Allows players to teleport to other dimensions from the mod's dimensions

### Researches
-  `Research Time Modifier` (Default: 1.0, Limitation: ≥0)

Modifier for the time required for one research attempt
-  `Research Experience Reward Modifier` (Default: 1.0, Limitation: ≥0)

Modifier of experience gained after completing research

### Rituals
-  `Required Energy Modifier` (Default: 1.0, Limitation: ≥0)

Modifier of the energy required for the ritual
-  `Required Experience Modifier` (Default: 1.0, Limitation: ≥0)

Modifier for the experience levels required for the ritual
-  `Recovery Modifier` (Default: 1.0, Limitation: ≥0)

Modifier of recovery after ritual

### Garhenna
-  `Disable Garhenna Depletion` (Default: false)

Garhenna Depletion effect will not be applied to you in this dimension
-  `Max Garhenna Depletion` (Default: 20000.0, Limitation: ≥1200)

Maximum number of Garhenna Depletion points at which player dies. Other negative effects will also be applied depending on this value