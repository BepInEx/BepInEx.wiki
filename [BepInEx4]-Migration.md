## Migration from previous versions of BepInEx

To migrate from a previous version of BepInEx, do the following:

1. Delete `UnityEngine.dll`, `0Harmony.dll` and `BepInEx.dll` from the `Managed` folder
2. Rename `UnityEngine.dll.bak` to `UnityEngine.dll`
3. [Install BepInEx 4 normally](./%5BBepInEx4%5D-Installation#installation)

## Migrating from Sybaris 2.x

1. Delete **all occurences* of the following DLLs in the game's folder:
    * `ExIni.dll`
    * `UnityInjector.dll`
    * `Mono.Cecil.dll` (and other DLLs starting with `Mono.Cecil`)
    * `Sybaris.Loader.dll`
    * `COM3D2.UnityInjector.Patcher` (or other Sybaris patchers)
    * `opengl32.dll`
2. [Install BepInEx 4 normally](./%5BBepInEx4%5D-Installation#installation)
3. Download and install [UnityInjectorLoader](https://github.com/BepInEx/BepInEx.UnityInjectorLoader/releases) and [SybarisLoader](https://github.com/BepInEx/BepInEx.SybarisLoader.Patcher/releases) to enable UnityInjector and Sybaris compatibility