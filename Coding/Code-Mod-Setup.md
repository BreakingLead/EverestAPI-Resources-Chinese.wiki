# Table of Contents

* [项目设置](#项目设置)
  * [前置要求](#前置要求)
  * [模板](#模板)
  * [手动安装](#手动安装)
* [模组类](#模组类)
* [设置,session和存档数据](#设置-session和存档数据)



# 项目设置

## 前置要求

- Everest: https://everestapi.github.io/
- Visual Studio 2015 及以上版本或 Jetbrains Rider, 或其他 C# IDE. 你也可以用跨平台的[dotnet cli:link:](https://docs.microsoft.com/en-us/dotnet/core/tools/). 请安装 .NET Framework >=4.5.2 版本, 如果你在用最新的 VS 2022, 也请手动安装[.NET Framework 4.5.2 Targeting Pack](https://www.microsoft.com/en-us/download/details.aspx?id=42637)或安装.NET Framework 4.6目标包，并使你的库以其为目标。（如果你使用的是下文所述的模板，这可能需要手动编辑 .csproj 文件中的`TargetFramework`）。

----

每一个Everest 的 Code Mod 开始都是一个 C# 类库，目标是.NET 4.5.2（与Celeste本身相同）.

----

## 模板
最简单的设置 Code Mod 开发环境的方式是用模板.
一些社区创建的可选项包括:
- [CelesteMod.Templates - `swoolcock`:link:](https://github.com/swoolcock/CelesteModTemplate) (for use with the dotnet cli - `dotnet new --install CelesteMod.Templates`)
- [Everest Code Mod Template - `coloursofnoise`:link:](https://github.com/coloursofnoise/TemplateMod)
- [aridai's Celeste Code Mod Template - `aridai-shi`:link:](https://github.com/aridai-shi/CelesteCodeModTemplate)

## 手动安装
略

This setup doesn't require NuGet or git, but if you're a Windows user, you'll need to switch to the OpenGL branch. Linux and macOS users are already using FNA. **Everest will relink your mod from FNA to XNA at runtime.**
- In Steam, right-click the game in your library, select "Properties" and select the `opengl` "beta".
- In itch, simply install the Celeste Windows OpenGL version.
- Epic Games is already using FNA

Note that it is not necessary to *play* on the OpenGL version to use mods, so a copy of the game files can be used solely for building mods.

After the update has finished, make sure to reinstall Everest.

- Open your C# IDE (f.e. Visual Studio 2015).
- Create a new project.
- In the top bar, select `.NET Framework 4.5.2`
- In the left bar, select `Installed` > `Visual C#`
- Select the template `Class Library` or `Class Library (.NET Framework)` (**not** `Standard`, `Core`, `Portable`, `Universal Windows`, ...).
- Create your mod in Celeste/Mods

The dialog should look similar to this:

![1-newproj](https://user-images.githubusercontent.com/1200380/55094149-1a7a3f80-50b6-11e9-89bc-939573f4b578.png)

- Create a new `everest.yaml` text file with the following content:

```yaml
- Name: YourMod
  Version: 1.0.0
  DLL: Code/bin/Debug/YourMod.dll
  Dependencies:
    - Name: Everest
      Version: 1.0.0
```

----

<div>
<h5>NOTE</h5>
<p>

For more info about the mod structure, the `everest.yaml` format, how to add extra content and on how to zip up your mod, [read the mod structure page](Mod-Structure).

</p>
</div>

----

- Right-click your project's "References" and select "Add Reference...", then "Browse..." into your Celeste installation directory and setup your references like on the following screenshot (add the relevant references and remove extra ones that got added automatically):

![2-refs](https://user-images.githubusercontent.com/1200380/55094153-1bab6c80-50b6-11e9-8135-2d484d589ab4.png)

You'll find most of those references as dlls in your Celeste installation directory. "Celeste" is Celeste.exe itself.

----

<div>
<h5>IMPORTANT</h5>
<p>

Make sure to select all those references, right-click > "Properties" and set "Copy Local" to "False", or you will accidentally include copies of those files in your mod!

</p>
</div>

----

----

<div>
<h5>IMPORTANT</h5>
<p>

If you want to maintain cross-platform compatibility, make sure to only use .NET Framework system libraries (dependencies, not namespaces) from this list.
- System
- System.Configuration
- System.Core
- System.Data
- System.Drawing (available, but behaves unpredictably)
- System.Runtime.Serialization
- System.Security
- System.Xml
- System.Xml.Linq

This means: Microsoft.CSharp, System.Windows.Anything, System.IO.Compression and other libraries must be removed from your references.  
For an up-to-date list, check the [list of precompiled MonoKickstart libraries:link:](https://github.com/flibitijibibo/MonoKickstart/tree/master/precompiled), as Celeste uses them for Linux / macOS.

</p>
</div>

----

## 模组类

为了让你的模组运行, 你**必须**在你的工程中创建一个继承`EverestModule`类的类. (如果你不需要, 可以留着 `Load()` and `Unload()` 方法不实现.)

你的模组类应该与示例中的相似.

----

<div>
<h5>NOTE</h5>
<p>

This example only shows a subset of Everest's capabilities.  
[**See `ExampleMod/ExampleModule` for more of what Everest can do.**:link:](https://github.com/EverestAPI/ExampleMod/blob/master/ExampleModule.cs)

</p>
</div>

----

```cs
// Example usings.
using Celeste.Mod.UI;
using FMOD.Studio;
using Microsoft.Xna.Framework;
using Monocle;
using Celeste;
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Celeste.Mod.Example {
    public class ExampleModule : EverestModule {

        // Only one alive module instance can exist at any given time.
        public static ExampleModule Instance;

        public ExampleModule() {
            Instance = this;
        }

        // Check the next section for more information about mod settings, save data and session.
        // Those are optional: if you don't need one of those, you can remove it from the module.

        // If you need to store settings:
        public override Type SettingsType => typeof(ExampleModuleSettings);
        public static ExampleModuleSettings Settings => (ExampleModuleSettings) Instance._Settings;

        // If you need to store save data:
        public override Type SaveDataType => typeof(ExampleModuleSaveData);
        public static ExampleModuleSaveData SaveData => (ExampleModuleSaveData) Instance._SaveData;

        // If you need to store session data:
        public override Type SessionType => typeof(ExampleModuleSession);
        public static ExampleModuleSession Session => (ExampleModuleSession) Instance._Session;

        // Set up any hooks, event handlers and your mod in general here.
        // Load runs before Celeste itself has initialized properly.
        public override void Load() {
        }

        // Optional, initialize anything after Celeste has initialized itself properly.
        public override void Initialize() {
        }

        // Optional, do anything requiring either the Celeste or mod content here.
        public override void LoadContent(bool firstLoad) {
        }

        // Unload the entirety of your mod's content. Free up any native resources.
        public override void Unload() {
        }

    }
}
```

## 设置,session和存档数据

模组可以定义这些类来存储额外数据:
* **全局设置** (`EverestModuleSettings`): 存储_全局_数据  (例如设置). 其保存在`Saves/modsettings-[modname].celeste`.
* **存档数据** (`EverestModuleSaveData`): 存储一个存档中的数据. 可以用于保存玩家的成就进度等. 其保存在 `Saves/[savenumber]-modsave-[modname].celeste`.
* **模组 session** (`EverestModuleSession`): 存储一个 session 中的数据. 每次玩家开始关卡时都会重置，所以如果玩家重新开始这一章，这个就会被重置，但如果他们选择保存并退出，就会被保存。例如，在保存一个实体的状态时可能很有用. 存储在 `Saves/[savenumber]-modsession-[modname].celeste`.

你的设置类应该与该例子类似。

保存数据和会话类非常相似，但继承自 `EverestModuleSaveData`/`EverestModuleSession`, 但`Setting*`属性是没有的.
----

<div>
<h5>NOTE</h5>
<p>

**All entries must be properties**, unless you're overriding `Load/SaveSettings`, `Read/Write/Deserialize/SerializeSaveData` and `Read/Write/Deserialize/SerializeSession` to bypass YamlDotNet's restrictions.

This example only shows a subset of Everest's capabilities.  
**See the [Mod Settings](Mod-Settings) wiki page and [`ExampleMod/ExampleModuleSettings`:link:](https://github.com/EverestAPI/ExampleMod/blob/master/ExampleModuleSettings.cs) for more of what can be done with mod settings.**

</p>
</div>

----

```cs
// Example usings.
using Celeste;
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using YamlDotNet.Serialization;

namespace Celeste.Mod.Example {
    // If no SettingName is applied, it defaults to
    // modoptions_[typename without settings]_title
    // The value is then used to look up the UI text in the dialog files.
    // If no dialog text can be found, Everest shows a prettified mod name instead.
    [SettingName("modoptions_examplemodule_title")]
    public class ExampleModuleSettings : EverestModuleSettings { 

        // SettingName also works on props, defaulting to
        // modoptions_[typename without settings]_[propname]

        // Example ON / OFF property with a default value.
        public bool ExampleSwitch { get; set; } = false;

        [SettingIgnore] // Hide from the options menu, but still load / save it.
        public string ExampleHidden { get; set; } = "";

        [SettingRange(0, 10)] // Allow choosing a value from 0 (inclusive) to 10 (inclusive).
        public int ExampleSlider { get; set; } = 5;

        [SettingRange(0, 10)]
        [SettingInGame(false)] // Only show this in the main menu.
        public int ExampleMainMenuSlider { get; set; } = 5;

        [SettingRange(0, 10)]
        [SettingInGame(true)] // Only show this in the in-game menu.
        public int ExampleInGameSlider { get; set; } = 5;

        [YamlIgnore] // Don't load / save it, but show it in the options menu.
        [SettingNeedsRelaunch] // Tell the user to restart for changes to take effect.
        public bool LaunchInDebugMode {
            get {
                return Settings.Instance.LaunchInDebugMode;
            }
            set {
                Settings.Instance.LaunchInDebugMode = value;
            }
        }

        // Example string property. Selecting it will show a file naming-like menu.
        // Max length defaults to 12 if the attribute is not set.
        [SettingMaxLength(40)]
        public string ExampleString { get; set; } = "test";

        public int SomethingWeird { get; set; } = 42;

        // Custom entry creation methods are always called Create[propname]Entry
        // and offer an alternative to overriding CreateModMenuSection in your module class.
        public void CreateSomethingWeirdEntry(TextMenu menu, bool inGame) {
            // Create your own menu entry here.
            // Maybe you want to create a toggle for an int property?
        }

    }
}
```
