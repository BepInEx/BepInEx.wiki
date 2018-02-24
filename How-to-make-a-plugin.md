## Plugin development

Assuming you already know your way around Visual Studio and C#, this is the basics of making a plugin.

1. You need to create a .NET framework class library. You need to select .NET 3.5, or change it to that after you've created the project.
2. Then you need to reference the main BepInEx library. This is where your helper classes are (`Logger` and `Config`), and most importantly your base class.
3. In your new plugin class, you want to inherit `BepInEx.BaseUnityPlugin`, so the injector can detect your plugin. This behaves exactly the same as a MonoBehaviour except with some extra fields for plugin management, so if you want to subscribe to an event, you have to declare the method manually. [Unity reference material](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)
4. Then, your plugin gets loaded on game launch if it's placed in the `BepInEx` folder in your main Koikatsu folder.

---
### BaseUnityPlugin
The three fields that are required in `BaseUnityPlugin` are:
- `ID` - This is the unique identifier for your plugin, which is expected to never change. You can use this for instance, to scan over all plugins that are currently loaded/loading so you can check if a dependency is available or not.
- `Name` - This is the user-friendly name of the plugin. Mainly used for visuals, so the user knows what is being loaded.
- `Version` - This is the version of the plugin. Other than for displaying to the user, you can also use this to check if a dependency is a certain version (or a range of).

---
### Helper classes
- `BepInLogger` - This class handles all logging, either debug or not. By default, the Developer Console is the only plugin that is a dedicated output for this, showing all visible logs to the user as a message popup, and all non-visible logs hidden away in the console (F12).
  - `BepInLogger.Log(string message, bool visible)` is what you use to log something. The visible bool indicates whether or not the user should be directly shown the message, such as in a popup.
  - `BepInLogger.EntryLogged` is the event for a message being logged. You can add your own subscriber here, if you need to monitor the log.

- `Config` - This class handles persistent data, which can also be edited by the user manually. Currently subject to change, so please keep this in mind. The current standard is a global configuration file, where the keys are prefaced with an ID, such as `colorcorrector-saturationenabled`.
  - `Config.SaveOnConfigSet` is a property that determines if the config file should be saved on an entry being set, for convenience. The default is true. If you're about to write a large amount of values to the config, it may be the best option to disable this, write all your values, re-enable this and save manually.
  - `Config.ReloadConfig()` reloads all config values from disk. You will lose all unwritten changes, so be careful with this.
  - `Config.SaveConfig()` writes the config to disk.
  - `Config.GetEntry(string key, string defaultValue) returns the value of the key if the entry in the config is found, otherwise returns the default value.
  - `Config.SetEntry(string key, string value) sets the key to the specified value in the config.

- `Chainloader` - This class is used for initializing the framework, but also contains a useful helper method:
  - `Chainloader.IsIDLoaded(string ID)` allows you to check for if a plugin with a specific ID has been loaded into the game. You **MUST** use `void Start()` as your entrypoint however, not all plugins are guaranteed to have been loaded if you use `void Awake()` or the constructor.

---
### Tips

- Your entry point depends on if you rely on other plugins. If you rely on another plugin and need to use `Chainloader.IsIDLoaded(string ID)`, you're pretty much required to use `void Start()` as your entry point. However, if you are independant and do not rely on another plugin, you can use `void Awake()` or even the constructor.
- Make sure to disable `Copy Local` in your references for certain references to avoid clutter.
  - You would want to disable it for references to assemblies that are already included in the base game (Assembly-CSharp.dll, UnityEngine.dll etc.) and for references that are already are part of the plugin (BepInEx.dll, 0Harmony.dll [unless you need a certain version, that's another issue of it's own]).
- Also set your build directory to your BepInEx folder inside your koikatsu folder, so that you don't have to copy it manually every time you build it.