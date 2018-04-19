### If you are installing on a fresh game

1. You need to extract the .zip to your base Koikatsu folder. It should look like this:
![windows explorer example](https://a.safe.moe/AaawpOO.png)
2. Run the `BepInEx.Patcher.exe`. If it closes without writing anything on the console, then you're good to go.

**NOTE:** The patcher will not do anything by itself. You need to install some plugins into the BepInEx folder for it to do anything. For example, here are my plugins for Koikatsu: https://github.com/bbepis/BepisPlugins/releases

----

### If you are updating your game, or installing from BepInEx v0.1 or IPA

1. You need a fresh `Managed` folder. This is located in `KoikatuTrial_Data/Managed`. Delete the folder, and replace it with a new one (either from your game update or from your game installer).
2. Follow the instructions from `If you are installing on a fresh game`.

### If you are updating the patcher from BepInEx v1.x to v1.y

Instructions are identical from `If you are installing on a fresh game`, however you may not need to patch again. It's a good idea and even recommended that you do, though. The patcher keeps a backup of the .dll it needs to patch, so it doesn't patch the same .dll twice.

### If you are updating the patcher from BepInEx v1.x to v2.y

1. First, you need to delete some files:
- `Koikatu/Mono.Cecil.dll`
- `Koikatu/BepInEx.Patcher.pdb` (if it exists)
2. Extract the new version over the existing install.
3. Run the patcher again.

### If you are updating the patcher from BepInEx v2.x to v3.y

1. You need to delete your BepInEx folder, and make a new one. Backup anything that you don't want to lose.
2. Extract the new version over the existing install.
3. Run the patcher again.