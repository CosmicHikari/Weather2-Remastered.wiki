The EZ Config *(also known as EZ Config)* is a configuration gui designed for players who want a quicker and easier way to modify their settings for Weather2. To access the EZ Gui, enter any world of your choice, and pause the game. On the pause menu above "**Back To Game**", you can find a button labeled "**Weather2 EZ Config**". Press that button to enter the EZ Gui.

![2023-06-15_07 42 30](https://github.com/Mrbt0907/Weather2-Remastered/assets/50820746/38bbcf14-a221-4afe-9726-c5e96d600308)

## Interface
The EZ Gui at first glance will look like the image below.

![2023-06-15_07 44 53](https://github.com/Mrbt0907/Weather2-Remastered/assets/50820746/3b665d58-5b17-41bb-a0a1-2f3f33360084)

The top of the screen is the title of the current page "**Weather2 EZ Settings - Graphics**". Below the title is four buttons labeled "**Graphics**", "**System**", "**Storms**", and "**Dimensions**". These are known as categories, and pressing any of the buttons will switch the page to that category.

In the middle of the page is the list of settings. You can click any of the buttons to switch the setting. Each setting in the EZ Gui will change multiple variables in the advanced gui for you to get the results you may ask for. There may be multiple pages of settings to look for; indicated by the "**1/2**" at the bottom of the page. To move to the next page of settings, click on "**Next**". To back up one page, click on "**Last**".

Also at the bottom is the "**Advanced Menu**" button. On older versions of Weather2 Remastered, this button may be obscured. To fix this, leave the gui -> pause the game again -> click "**Options...**" -> click "**Video Settings...**" -> and change "**GUI Scale**" down one scale. If it's on auto, switch it to large.

Clicking on the advanced menu button will take you to the advanced gui. From there, you can fine tune each individual setting to your liking.

Right of advanced menu is the final button labeled "**Save & Exit**". Clicking this will save your changes and exit the gui, putting you back in the game.

Now, if you are on a multiplayer server, you will notice a few things: The advanced menu button may be gone, and all settings beyond the Graphics category is gone. This is because you need to be an admin to enter the advanced gui and categories beyond Graphics. Without op, you can only edit your client settings under Graphics. For those who have admin but these options are still gone, re-entering the gui or switching categories should reveal the features again.

Any time you change categories, switch to the advanced gui, or click "**Save & Exit**", the gui will save your settings. You do not need to click the save button to save your settings. HOWEVER, your settings can be canceled if you press escape. Keep that in mind.

## Settings - Graphics
This category contains various client side settings that modify the visuals of Weather2. This category is available to all clients on a server, and in single player.

![2023-06-15_07 44 53](https://github.com/Mrbt0907/Weather2-Remastered/assets/50820746/3b665d58-5b17-41bb-a0a1-2f3f33360084)
![2023-06-15_07 45 12](https://github.com/Mrbt0907/Weather2-Remastered/assets/50820746/fdd52a8e-9459-4e50-8793-9c92a46c070a)

#### Quality Of Clouds
Changes how many cloud particles may spawn in all storms. This includes the wall cloud.
Valid Options:
- **Potato** - No cloud particles will spawn
- **Very Low** - Cloud particles will rarely spawn
- **Low** - Cloud particles will slowly spawn
- **Medium (Default)** - Cloud particles will spawn at a normal rate
- **High** - Cloud particles will spawn frequently
- **Very High** - Cloud particles will spawn rapidly
- **Yes** - Cloud particles will spawn every tick

#### Quality Of Storms
Changes how many storm particles may spawn in all storms. This includes the funnel cloud.
Valid Options:
- **Potato** - No storm particles will spawn
- **Very Low** - Storm particles will rarely spawn
- **Low** - Storm particles will slowly spawn
- **Medium (Default)** - Storm particles will spawn at a normal rate
- **High** - Storm particles will spawn frequently
- **Very High** - Storm particles will spawn rapidly
- **Yes** - Storm particles will spawn every tick

#### Quality Of Precipitation
Changes how much rain will spawn when under a raining storm. This also changes whether distant downfall could be seen
Valid Options:
- **None** - No rain particles will spawn
- **Very Low** - Vanilla rain particles will spawn
- **Low (Default)** - Weather2 rain particles will spawn at a low rate
- **Medium** - Weather2 rain particles will spawn at the normal rate, and distant downfall can be seen
- **High** - Weather2 rain and distant downfall particles will spawn at an increased rate
- **Very High** - Weather2 rain and distant downfall particles will spawn at a high rate
- **Ultra** - Weather2 rain and distant downfall will blind the player with excessive particle spam

#### Quality Of Effects
Changes how many ambient particles will spawn in the environment around you. Setting this to **Low** or greater will allow the screen to shake during tornadic activity and straight line winds.
Valid Options:
- **None** - No ambient particles will spawn
- **Very Low** - Ambient particles will rarely spawn
- **Low (Default)** - Ambient particles will slowly spawn
- **Medium** - Ambient particles will spawn at a normal rate
- **High** - Ambient particles will spawn frequently
- **Very High** - Ambient particles will spawn rapidly
- **Ultra** - Ambient particles will fill the air

#### Use Enhanced Fujita Scale
Changes whether tornados on radar will use the Enhanced Fujita Scale (EF) or not. The Fujita Scale in Weather2 measures how big the funnel is, and the Enhanced Fujita Scale measures how fast the wind speeds are in a tornado. Use Enhanced Fujita Scale for the original Weather2 experience.
Valid Options:
- **Off (Default)** - Switches all radars to use the F scale
- **On** - Switches all radars to use the EF scale

#### Shader Compatability Mode
Ignoring the typo, this changes three options in the config to allow for some shaders to work much better than before. Options labeled with "**(-)**" do not work very well as there isn't much that can be done to get the particles to look good. Options not labeled with it work perfectly fine with the mode on.
Valid Options:
- **Off (Default)** - Original settings for rendering is set
- **Vanilla** - Fixes storm particles rendering behind water
- **BSL/COMP** - BSL and Complementary Shaders compatibility mode
- **Continuum (-)** - Continuum compatibility mode
- **KUDA (-)** - KUDA Shaders compatibility mode
- **SEUS** - SEUS compatibility mode
- **SEUS Renew (-)** - SEUS Renewed compatibility mode
- **SEUS Ultra** - SEUS Ultra compatibility mode
- **Sildurs ED** - Sildurs Enhanced Default compatibility mode
- **Sushi S (-)** - Sushi Shader compatibility mode
- **SVS Lite (-)** - SVS Lite compatibility mode
- **VPlus** - Vanilla Plus compatibility mode

#### Enable Foliage Shaders
Changes whether plants and vegetation move in the wind. This setting will reload your resources, and will freeze your game.
Valid Options:
- **Off (Default)** - Disables the foliage rendering system
- **On** - Enables the foliage rendering system

#### Extended Render Distance
When enabled, pushes the skybox back to allow for storms to render much farther than your current render distance. Values higher than low will have a big performance impact as the particle limit is removed. This does work with mods that add LODs to terrain like Far Planes mod. **Does not work with optifine installed**.
Valid Options:
- **Off (Default)** - Disables the extended rendering system
- **Lowest** - Particles will render 128 blocks away
- **Very Low** - Particles will render 256 blocks away
- **Low** - Particles will render 370 blocks away
- **Medium** - Particles will render 512 blocks away
- **High** - Particles will render 750 blocks away
- **Very High** - Particles will render 1028 blocks away
- **Ultra** - Particles will render 2300 blocks away

## Settings - System
This category contains server side settings related to weather2's systems and mechanics. This category is only available in single player and ops in multiplayer servers.

![2023-06-15_07 45 28](https://github.com/Mrbt0907/Weather2-Remastered/assets/50820746/3d8f5447-df5d-4f40-9661-996980fb1b6e)

#### Enable Global Weather
Changes whether overcast mode is enabled or not. Overcast mode forces storms to die when the entire world is not raining. Storms in this mode can only form when the world is raining.
Valid Options:
- **Off (Default)** - Storms may form at any time
- **On** - Storms cannot form unless the world is raining

#### Enable Extra Radar Information
Changes whether all radars will display debugging information about all storms including clouds. This option will take a bit to update.
Valid Options:
- **Off (Default)** - All radars will not display extra debugging information
- **On** - All radars will display extra debugging information

## Settings - Storms
This category contains server side settings related to storms. This category is only available in single player and ops in multiplayer servers.

![2023-06-15_07 45 43](https://github.com/Mrbt0907/Weather2-Remastered/assets/50820746/b2034843-9028-42c8-a394-5745c713e5f3)
![2023-06-15_07 45 58](https://github.com/Mrbt0907/Weather2-Remastered/assets/50820746/0fafa69f-5474-4c31-b7d9-d276329b429d)

#### Enable Tornados
Changes whether tornados can spawn in the world.
Valid Options:
- **Off** - Tornados will not spawn
- **On (Default)** - Tornados will spawn

#### Enable Hurricanes
Changes whether hurricanes can spawn in the world.
Valid Options:
- **Off** - Hurricanes will not spawn
- **On (Default)** - Hurricanes will spawn

#### Enable Sandstorms
Changes whether sandstorms can spawn in the world.
Valid Options:
- **Off** - Sandstorms will not spawn
- **On (Default)** - Sandstorms will spawn

#### Frequency Of Storms
Changes how often storms will spawn in your world
Valid Options:
- **Realistic** - Storms will have a 5% chance to spawn every two Minecraft hours
- **Very Rare** - Storms will have a 10% chance to spawn every Minecraft hour
- **Rare** - Storms will have a 15% chance to spawn every Minecraft hour
- **Normal (Default)** - Storms will have a 30% chance to spawn every 750 ticks
- **Common** - Storms have a 40% chance to spawn every 650 ticks, and can spawn up to 40 storms
- **Very Common** - Storms have a 50% chance to spawn every 500 ticks, and can spawn up to 50 storms
- **Oh No** - Storms have a 100% chance to spawn every 200 ticks, and can spawn up to 100 storms. Storm aiming is enabled.

#### Storm Grab Blocks
Changes whether tornados and hurricanes can grab blocks.
Valid Options:
- **Off** - Storms will not grab blocks
- **On (Default)** - Storms will grab blocks

#### Storms Grab Items
Changes whether tornados and hurricanes can grab items on the ground.
Valid Options:
- **Off (Default)** - Storms will not grab items on the ground
- **On** - Storms will grab items on the ground

#### Storms Grab Mobs
Changes whether tornados and hurricanes can grab animals and mobs.
Valid Options:
- **Off** - Storms will not grab entities
- **On (Default)** - Storms will grab entities

#### Storms Grab Players
Changes whether tornados and hurricanes can grab players.
Valid Options:
- **Off** - Storms will not grab players
- **On (Default)** - Storms will grab players

#### Spawn Storms For Each Player
Changes whether storms can spawn once per spawn tick, or multiple times for each player. This will greatly increase the chances for each player in the world to see storms and clouds when enabled.
Valid Options:
- **Off (Default)** - Storms can only spawn once per spawn tick
- **On** - Storms can spawn multiple times for each player per spawn tick

## Settings - Dimensions
As of 2.8.5.8 and below, this category is bugged and will not work as intended. This category contains server side settings related to dimension rules for Weather2. This category is only available in single player and ops in multiplayer servers.

![2023-06-15_07 46 12](https://github.com/Mrbt0907/Weather2-Remastered/assets/50820746/d3178dd4-6101-440c-9beb-86182ea074cc)

For every dimension in this category, two buttons will appear along side the name of the dimension to the right. The buttons being "**Weather On/Off**" and "**Effects On/Off**". If **Weather** is enabled, storms can spawn in that dimension and the wind system will be enabled for that dimension. If **Effects** is enabled, particle effects like rain, leaves, waterfalls, etc. can render in that dimension.

In the name of the dimension, the dimension id will display behind the "**:>**" symbol.
Default values are as follows:
- **0, or Overworld** - Weather On, Effects On
- **-1, or The Nether** - Weather Off, Effects Off
- **1, or The End** - Weather Off, Effects Off