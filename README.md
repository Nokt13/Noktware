# Noktware
A quick Trainer/Menu i made for the Expedition Into The Darkness Demo On Steam
Install GUIDE:

NoktWare V2 installation guide

This guide installs the plugin for **Expedition Into Darkness Demo** on Windows. Install it only for offline/single-player use.

## 1. Find the game's folder

In Steam, right-click **Expedition Into Darkness Demo**, select **Manage → Browse local files**, and keep that folder open. The default path is:

`C:\Program Files (x86)\Steam\steamapps\common\Expedition Into Darkness Demo`

## 2. Install BepInEx if needed

Skip to step 3 if the game folder already contains a `BepInEx` folder. Otherwise, install the **BepInEx 6 Unity IL2CPP Windows x64** build by following the [official BepInEx IL2CPP installation guide](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_il2cpp.html). Extract its files into the game's folder from step 1, launch the game once, wait for it to reach the main menu, then close it. This first launch lets BepInEx create its folders and game interop files.

## 3. Add the plugin

1. Make sure the game is closed.
2. In the game folder, open `BepInEx`. Create a folder named `plugins` if it is missing.
3. Copy `ExpeditionSpawnMenu.dll` into `BepInEx\plugins`.

The final path should look like:

`C:\Program Files (x86)\Steam\steamapps\common\Expedition Into Darkness Demo\BepInEx\plugins\ExpeditionSpawnMenu.dll`

If Windows asks for administrator permission to copy into `Program Files (x86)`, approve the file copy.

## 4. Start and open the menu

Launch the game normally through Steam. Once in-game, press **F6** to open or close the menu. The menu title is **NoktWare V2**.

## Troubleshooting

- If F6 does nothing, confirm the DLL is directly inside `BepInEx\plugins`, then restart the game.
- Check `BepInEx\LogOutput.log` for startup errors. The log should show that the spawn menu loaded.
- If the game updated and the plugin stopped loading, verify BepInEx is still functioning and that the installed BepInEx build matches the game's IL2CPP runtime. Game updates can change interop assemblies and may require a compatible plugin rebuild.
- To remove the plugin, close the game and delete `BepInEx\plugins\ExpeditionSpawnMenu.dll`.



## NOTE WHEN UPDATES ARE RELEASED I WILL CHOSE WHETHER OR NOT TO UPDATE
