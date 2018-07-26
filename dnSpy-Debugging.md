## Debugging with dnSpy

Due to the in-memory patching introduced in BepInEx 4.0, it is not possible to use dnSpy to debug plugins with the base installation of BepInEx. Instead, the developers must use the modified `BepInEx.Patcher.exe`.

### Setting up BepInEx

Currently, the new `BepinEx.Patcher.exe` not available as a prebuilt binary. The developers must build the patcher from source manually.

To set up BepInEx to work with dnSpy debugger, do the following:

1. [Build latest BepInEx from source](./Building). You must build the following projects:
    * `BepInEx`
    * `BepInEx.Bootstrap`
    * `BepInEx.Patcher`
2. Place fresh `BepInEx.dll`, `0Harmony.dll` and `Mono.Cecil.dll` to `<Game Root>/BepInEx/core`
3. Place `BepInEx.Patcher.dll` into the game's root folder
4. Run `BepInEx.Patcher.exe`. This will patch game's `UnityEngine.dll` and place `BepInEx.Bootstrap.dll` into the game's `Managed` folder.
5. Modify `doorstop_config.ini` as follows: 

    ```ini
    enabled=false
    ```
