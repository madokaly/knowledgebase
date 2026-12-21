# UE5 常用路径详解

在 UE5 游戏客户端开发中，无论是**资源加载、技能配置、存档系统、热更新、日志系统、插件开发，还是游戏打包**，都会涉及路径处理。

UE5 中最容易混淆的地方，就是同一个资源可以有多种不同的路径表示形式。

假设我们正在开发一个类似《鸣潮》的动作游戏，项目名称为 `ActionGame`，其中有一个普通攻击动画蒙太奇 `AM_Attack`。

它可能具有以下路径。

| 路径类型 | 路径示例 |
|---|---|
| 磁盘绝对路径 | `D:/ActionGame/Content/Combat/AM_Attack.uasset` |
| 磁盘相对路径 | `../../../ActionGame/Content/Combat/AM_Attack.uasset` |
| Package Path（包目录路径） | `/Game/Combat` |
| Package Name（长包名） | `/Game/Combat/AM_Attack` |
| Object Path（对象路径） | `/Game/Combat/AM_Attack.AM_Attack` |
| Export Text Path（导出文本路径） | `/Script/Engine.AnimMontage'/Game/Combat/AM_Attack.AM_Attack'` |
| Asset Name（资源名称） | `AM_Attack` |
| Class Path（资源类型路径） | `/Script/Engine.AnimMontage` |

这些路径都有各自的用途。

**建议优先掌握以下五个核心类。**

| 核心类 | 中文解释 | 主要用途 |
|---|---|---|
| `FPaths` | 文件路径工具类 | 获取项目目录、拼接路径、解析文件名 |
| `FPackageName` | 资源包路径工具类 | 磁盘路径与虚拟包路径转换 |
| `FSoftObjectPath` | 软对象路径 | 表示资源对象、按需加载 |
| `FSoftClassPath` | 软类路径 | 表示蓝图生成类、C++ 类 |
| `IFileManager` | 文件管理器 | 创建目录、删除文件、查找文件 |

下面以 Windows 下的 UE5 C++ 项目为例详细讲解。移动端和打包后的实际目录会有所不同。

---

# 一、UE5 项目目录结构

假设项目根目录为 `D:/ActionGame/`。

| 目录或文件 | 中文含义 | 主要作用 | 重要程度 |
|---|---|---|---|
| `ActionGame.uproject` | 项目描述文件 | 项目模块、插件、引擎关联信息 | ★★★★★ |
| `Content/` | 资源目录 | 蓝图、模型、动画、材质、关卡 | ★★★★★ |
| `Source/` | 源码目录 | C++ 游戏逻辑 | ★★★★★ |
| `Config/` | 配置目录 | 默认配置文件 | ★★★★★ |
| `Saved/` | 保存目录 | 日志、存档、运行时配置 | ★★★★★ |
| `Plugins/` | 插件目录 | 项目插件 | ★★★★★ |
| `Binaries/` | 二进制目录 | 编译生成的 DLL、EXE 等 | ★★★★ |
| `Intermediate/` | 中间文件目录 | 编译临时文件、UHT 生成文件 | ★★★★ |
| `Build/` | 构建目录 | 图标、平台构建配置等 | ★★★ |
| `DerivedDataCache/` | 派生数据缓存 | Shader、纹理等处理后的缓存数据 | ★★★★ |
| `.vs/` | IDE 缓存目录 | Visual Studio 本地缓存 | ★★ |

其中 DDC（Derived Data Cache，派生数据缓存）的实际位置取决于引擎版本和项目配置，也可能使用共享缓存或 Zen 存储服务。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-directory-structure?utm_source=chatgpt.com)

## 1.1 哪些目录需要提交到 Git 或 Perforce？

| 目录 | 是否通常提交 | 原因 |
|---|---|---|
| Content | ✅ | 游戏资源 |
| Source | ✅ | 游戏源码 |
| Config | ✅ | 项目默认配置 |
| Plugins | ✅ | 插件源码、资源和必要的预编译文件 |
| Build | ✅ 按需 | 平台构建需要的文件 |
| .uproject | ✅ | 项目描述文件 |
| Binaries | 通常不提交 | 可以重新编译，预编译分发情况除外 |
| Intermediate | ❌ | 可以重新生成 |
| Saved | ❌ | 个人运行数据 |
| DerivedDataCache | ❌ | 可以重新生成 |
| .vs | ❌ | IDE 本地缓存 |

## 1.2 哪些目录可以删除？

当遇到编译异常、反射代码没有更新、模块加载失败等问题时，经常会清理以下目录。

- `Intermediate`
- `.vs`
- 可以重新编译的 `Binaries`
- 可以重新生成的本地 DDC

需要注意：

**不要习惯性地直接删除整个 Saved 目录。**

它可能包含存档、自动保存的关卡、崩溃日志和本地配置。清理之前应该确认是否有需要保留的数据。

---

# 二、FPaths 文件路径工具类（重点）

`FPaths` 是 UE5 中使用频率最高的路径工具类之一。

它主要处理文件系统路径。

### 头文件

```cpp
#include "Misc/Paths.h"
```

### 引擎源码位置

```text
Engine/Source/Runtime/Core/Public/Misc/Paths.h

Engine/Source/Runtime/Core/Private/Misc/Paths.cpp
```

`FPaths` 中绝大多数常用方法都是静态方法，可以直接调用。

## 2.1 项目相关的常用路径

假设项目位于 `D:/ActionGame/`，下表展示转换为绝对路径后的典型结果。

| API | 示例结果 | 用途 |
|---|---|---|
| `FPaths::ProjectDir()` | `D:/ActionGame/` | 项目根目录 |
| `FPaths::ProjectContentDir()` | `D:/ActionGame/Content/` | 项目资源目录 |
| `FPaths::ProjectConfigDir()` | `D:/ActionGame/Config/` | 项目默认配置目录 |
| `FPaths::ProjectSavedDir()` | `D:/ActionGame/Saved/` | 项目保存目录 |
| `FPaths::ProjectLogDir()` | `D:/ActionGame/Saved/Logs/` | 日志目录 |
| `FPaths::ProjectPluginsDir()` | `D:/ActionGame/Plugins/` | 项目插件目录 |
| `FPaths::ProjectIntermediateDir()` | `D:/ActionGame/Intermediate/` | 中间文件目录 |
| `FPaths::GameSourceDir()` | `D:/ActionGame/Source/` | 游戏源码目录 |
| `FPaths::GeneratedConfigDir()` | `D:/ActionGame/Saved/Config/` | 生成配置的根目录 |
| `FPaths::ScreenShotDir()` | `D:/ActionGame/Saved/Screenshots/WindowsEditor/` | 截图目录 |
| `FPaths::GetProjectFilePath()` | `D:/ActionGame/ActionGame.uproject` | 项目描述文件路径 |

另外还有两个在商业项目中比较实用的接口。

| API | 作用 |
|---|---|
| `FPaths::ProjectUserDir()` | 当前项目的用户文件根目录 |
| `FPaths::ProjectPersistentDownloadDir()` | 跨游戏会话保留的下载数据目录 |

使用持久下载目录之前，可以通过 `HasProjectPersistentDownloadDir()` 判断平台是否提供该目录。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/FPaths?utm_source=chatgpt.com)

## 2.2 引擎相关的常用路径

假设引擎安装在 `D:/UE/UE_5.5/`。

| API | 示例结果 | 说明 |
|---|---|---|
| `FPaths::RootDir()` | `D:/UE/UE_5.5/` | 引擎目录树的根目录 |
| `FPaths::EngineDir()` | `D:/UE/UE_5.5/Engine/` | 引擎根目录 |
| `FPaths::EngineContentDir()` | `D:/UE/UE_5.5/Engine/Content/` | 引擎内置资源 |
| `FPaths::EngineConfigDir()` | `D:/UE/UE_5.5/Engine/Config/` | 引擎配置 |
| `FPaths::EnginePluginsDir()` | `D:/UE/UE_5.5/Engine/Plugins/` | 引擎插件 |
| `FPaths::EngineSourceDir()` | `D:/UE/UE_5.5/Engine/Source/` | 引擎源码 |
| `FPaths::EngineSavedDir()` | `D:/UE/UE_5.5/Engine/Saved/` | 引擎保存目录 |

注意区分下面三个接口。

```cpp
FPaths::RootDir();     // 引擎目录树的根目录

FPaths::EngineDir();   // Engine 目录

FPaths::ProjectDir();  // 当前游戏项目目录
```

项目和引擎可以安装在完全不同的磁盘中。

---

## 2.3 打印当前项目的所有常用路径

实际开发中，建议直接将路径打印出来观察。

```cpp
#include "Misc/Paths.h"
#include "HAL/PlatformProcess.h"

void PrintCommonPaths()
{
    // 打印原始路径和转换后的绝对路径
    auto PrintPath = [](const TCHAR* Name, const FString& Path)
    {
        UE_LOG(LogTemp, Warning,
            TEXT("%s = %s"),
            Name,
            *Path);

        UE_LOG(LogTemp, Warning,
            TEXT("FullPath = %s"),
            *FPaths::ConvertRelativePathToFull(Path));
    };

    // 项目相关路径
    PrintPath(TEXT("ProjectDir"),
        FPaths::ProjectDir());

    PrintPath(TEXT("ContentDir"),
        FPaths::ProjectContentDir());

    PrintPath(TEXT("SavedDir"),
        FPaths::ProjectSavedDir());

    PrintPath(TEXT("ConfigDir"),
        FPaths::ProjectConfigDir());

    PrintPath(TEXT("LogDir"),
        FPaths::ProjectLogDir());

    PrintPath(TEXT("PluginsDir"),
        FPaths::ProjectPluginsDir());

    // 引擎相关路径
    PrintPath(TEXT("RootDir"),
        FPaths::RootDir());

    PrintPath(TEXT("EngineDir"),
        FPaths::EngineDir());

    // 当前进程的基础目录
    PrintPath(TEXT("BaseDir"),
        FPlatformProcess::BaseDir());
}
```

可以在 `BeginPlay()` 中调用，观察编辑器与打包后的区别。

---

# 三、相对路径与绝对路径

这是 UE 文件路径处理中最基础，也很容易出错的部分。

## 3.1 绝对路径（Absolute Path）

绝对路径包含完整的文件系统定位信息。

```text
D:/ActionGame/Content/Config/Skill.json
```

特点如下。

- 可以直接定位文件。
- 容易受到安装目录影响。
- 不适合硬编码到正式游戏逻辑中。

例如下面的写法就存在问题。

```cpp
// 不推荐
FString Path =
    TEXT("D:/ActionGame/Content/Config/Skill.json");
```

玩家将游戏安装到其他磁盘后，这个路径就会失效。

## 3.2 相对路径（Relative Path）

UE 中经常可以看到这样的路径。

```text
../../../ActionGame/Content/Config/Skill.json
```

其中：

| 符号 | 含义 |
|---|---|
| `./` | 当前目录 |
| `../` | 上一级目录 |
| `../../` | 上两级目录 |
| `../../../` | 上三级目录 |

例如进程基础目录为：

```text
D:/Games/ActionGame/Binaries/Win64/
```

向上三级目录后到达：

```text
D:/Games/
```

再拼接：

```text
ActionGame/Content/Config/Skill.json
```

最终得到：

```text
D:/Games/ActionGame/Content/Config/Skill.json
```

### 为什么 UE 经常返回 ../../../？

因为 UE 的目录布局通常可以通过进程基础目录定位引擎和游戏项目，同时也方便整个程序目录移动。

不过 `FPaths` 返回的项目路径并不保证总是相对路径，它会受到启动形式、项目位置和平台实现的影响。

## 3.3 相对路径转绝对路径

```cpp
FString RelativePath = FPaths::ProjectContentDir();

// 相对路径转换为绝对路径
FString AbsolutePath =
    FPaths::ConvertRelativePathToFull(RelativePath);

UE_LOG(LogTemp, Warning,
    TEXT("AbsolutePath = %s"),
    *AbsolutePath);
```

单参数版本的 `ConvertRelativePathToFull()` 使用进程的 `BaseDir()` 作为相对路径的解析基准。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/FPaths?utm_source=chatgpt.com)

也可以显式指定基准目录。

```cpp
// 获取项目根目录的绝对路径
FString ProjectDir =
    FPaths::ConvertRelativePathToFull(
        FPaths::ProjectDir());

// 相对于项目根目录进行转换
FString FullPath =
    FPaths::ConvertRelativePathToFull(
        ProjectDir,
        TEXT("Content/Config/Skill.json"));
```

## 3.4 绝对路径转相对路径

```cpp
FString FilePath =
    TEXT("D:/ActionGame/Content/Config/Skill.json");

FString BasePath =
    TEXT("D:/ActionGame/");

if (FPaths::MakePathRelativeTo(
        FilePath,
        *BasePath))
{
    UE_LOG(LogTemp, Warning,
        TEXT("%s"), *FilePath);
}
```

输出结果：

```text
Content/Config/Skill.json
```

注意，`MakePathRelativeTo()` 会直接修改传入的 `FilePath` 变量。

---

# 四、FPaths 常用路径操作函数

这一部分在日常开发中使用频率非常高。

## 4.1 Combine 拼接路径（★★★★★）

推荐使用 `FPaths::Combine()` 拼接路径。

```cpp
FString SkillPath = FPaths::Combine(
    FPaths::ProjectContentDir(),
    TEXT("Config"),
    TEXT("Combat"),
    TEXT("Skill.json"));
```

拼接后的典型结果：

```text
D:/ActionGame/Content/Config/Combat/Skill.json
```

也可以使用 UE 为 `FString` 提供的 `/` 运算符。

```cpp
FString SkillPath =
    FPaths::ProjectContentDir()
    / TEXT("Config")
    / TEXT("Combat")
    / TEXT("Skill.json");
```

不建议频繁手动使用 `+` 拼接。

```cpp
// 不推荐
FString Path =
    FPaths::ProjectContentDir()
    + TEXT("/Config/")
    + TEXT("Skill.json");
```

很容易出现重复斜杠或缺少斜杠的问题。

---

## 4.2 文件路径解析（★★★★★）

假设存在以下路径。

```cpp
FString Path =
    TEXT("D:/ActionGame/Content/Config/Skill.json");
```

| 函数 | 返回结果 | 作用 |
|---|---|---|
| `FPaths::GetPath(Path)` | `D:/ActionGame/Content/Config` | 获取目录 |
| `FPaths::GetCleanFilename(Path)` | `Skill.json` | 获取文件名 |
| `FPaths::GetBaseFilename(Path)` | `Skill` | 获取不带扩展名的文件名 |
| `FPaths::GetExtension(Path)` | `json` | 获取扩展名 |
| `FPaths::GetExtension(Path, true)` | `.json` | 获取带点的扩展名 |
| `FPaths::IsRelative(Path)` | `false` | 判断是否是相对路径 |
| `FPaths::ChangeExtension(Path, TEXT("csv"))` | `D:/ActionGame/Content/Config/Skill.csv` | 修改扩展名 |

### 实际代码

```cpp
// 文件所在目录
FString Directory = FPaths::GetPath(Path);

// 带扩展名的文件名
FString FileName = FPaths::GetCleanFilename(Path);

// 不带扩展名的文件名
FString BaseName = FPaths::GetBaseFilename(Path);

// 扩展名
FString Extension = FPaths::GetExtension(Path);
```

还可以一次性拆分。

```cpp
FString Directory;
FString FileName;
FString Extension;

// 将一个完整路径拆成三个部分
FPaths::Split(
    Path,
    Directory,
    FileName,
    Extension);
```

得到：

```cpp
// Directory = D:/ActionGame/Content/Config
// FileName  = Skill
// Extension = json
```

## 4.3 路径标准化（★★★★）

不同平台和外部工具生成的路径格式可能不同。

例如 Windows 通常使用反斜杠。

```text
D:\ActionGame\Content\Config\Skill.json
```

UE 内部一般使用正斜杠。

```text
D:/ActionGame/Content/Config/Skill.json
```

可以通过以下方法统一格式。

```cpp
FString Path =
    TEXT("D:\\ActionGame\\Content\\Config\\Skill.json");

// 将路径中的反斜杠统一转换为正斜杠
FPaths::NormalizeFilename(Path);
```

其他常用方法：

```cpp
// 标准化目录名称，并处理末尾多余的斜杠
FPaths::NormalizeDirectoryName(Path);

// 处理路径中的 ../ 等相对目录部分
FPaths::CollapseRelativeDirectories(Path);

// 移除重复的斜杠
FPaths::RemoveDuplicateSlashes(Path);
```

注意，路径格式标准化与检查文件是否存在是两个独立操作。

---

# 五、Saved 目录详解（重点）

游戏运行过程中产生的大量数据都会保存在 `Saved` 目录或者平台提供的用户可写目录中。

```cpp
FString SavedDir = FPaths::ProjectSavedDir();
```

## 5.1 Saved 下常见的子目录

| 目录 | 用途 |
|---|---|
| `Saved/Logs/` | 游戏运行日志 |
| `Saved/SaveGames/` | 本地游戏存档 |
| `Saved/Config/` | 运行过程中生成或修改的配置 |
| `Saved/Screenshots/` | 游戏截图 |
| `Saved/Autosaves/` | 编辑器自动保存 |
| `Saved/Crashes/` | 崩溃相关数据 |
| `Saved/Cooked/` | 传统文件形式的 Cook 输出 |
| `Saved/StagedBuilds/` | 打包暂存输出 |
| `Saved/Profiling/` | 部分性能分析输出 |

具体目录是否存在取决于平台、引擎版本、构建方式和功能是否被使用。

## 5.2 为什么存档一般要放在 Saved？

因为游戏安装目录可能存在以下限制。

- 玩家没有写入权限。
- 游戏资源已经打包成容器。
- Android、iOS 等平台具有应用沙盒。
- 游戏更新可能替换安装目录中的文件。
- 不同用户需要独立的数据。

开发环境下的 UE 存档通常为 `.sav` 文件，位于 `Saved/SaveGames`，主机等平台则可能使用不同的存储机制。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/saving-and-loading-your-game-in-unreal-engine?utm_source=chatgpt.com)

### 常规游戏存档

推荐优先使用 UE 提供的 SaveGame 系统。

```cpp
#include "Kismet/GameplayStatics.h"

// SaveObject 为已经创建并填充数据的存档对象
bool bSuccess = UGameplayStatics::SaveGameToSlot(
    SaveObject,
    TEXT("PlayerSave"),
    0);
```

### 自定义普通文件

```cpp
FString FilePath = FPaths::Combine(
    FPaths::ProjectSavedDir(),
    TEXT("PlayerData"),
    TEXT("Player.json"));
```

适合保存自定义 JSON、调试数据、录像索引和其他运行时文件。

---

# 六、Config 和 Saved/Config 的区别（高频面试题）

这两个目录非常容易混淆。

## 6.1 Config 默认配置目录

```cpp
FPaths::ProjectConfigDir();
```

一般包含以下文件。

| 配置文件 | 主要作用 |
|---|---|
| `DefaultEngine.ini` | 引擎、渲染、网络、默认地图等配置 |
| `DefaultGame.ini` | 游戏项目配置 |
| `DefaultInput.ini` | 输入相关配置 |
| `DefaultGameUserSettings.ini` | 用户设置默认值 |
| `DefaultEditor.ini` | 项目编辑器配置 |

例如：

```ini
; Config/DefaultGame.ini

[CombatSettings]
MaxComboCount=5
PerfectDodgeTime=0.2
```

这类配置通常随项目源码一起进行版本管理。

## 6.2 Saved/Config 生成配置目录

```cpp
FPaths::GeneratedConfigDir();
```

Windows 下常见的目录包括：

```text
Saved/Config/WindowsEditor/
Saved/Config/Windows/
```

例如：

```text
Saved/Config/Windows/GameUserSettings.ini
```

其中可能包含玩家修改过的分辨率、画质、帧率上限等参数。

## 6.3 UE 配置加载顺序

可以将常见的配置合并过程简化理解为下图。

```mermaid
flowchart TD
    A["Engine/Config/Base.ini<br>引擎基础配置"] --> B["引擎分类默认配置"]
    B --> C["项目 Default 配置"]
    C --> D["平台专属配置"]
    D --> E["适用的用户及生成配置"]
    E --> F["内存中的最终配置"]
    F --> G["游戏逻辑读取"]
```

对于同一普通配置项，后加载的配置通常能够覆盖前面的配置。数组配置还涉及追加、移除和清空等操作，实际层级也包含更多平台扩展。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/configuration-files-in-unreal-engine?utm_source=chatgpt.com)

## 6.4 C++ 读取配置

```cpp
#include "Misc/ConfigCacheIni.h"

int32 MaxComboCount = 0;

// 从已经合并的 Game 配置中读取
if (GConfig && GConfig->GetInt(
    TEXT("CombatSettings"),
    TEXT("MaxComboCount"),
    MaxComboCount,
    GGameIni))
{
    UE_LOG(LogTemp, Log,
        TEXT("最大连招数量 = %d"),
        MaxComboCount);
}
```

常见全局配置变量：

| 变量 | 作用 |
|---|---|
| `GEngineIni` | Engine 配置 |
| `GGameIni` | Game 配置 |
| `GInputIni` | Input 配置 |
| `GGameUserSettingsIni` | 用户设置配置 |

实际项目中，读取 UE 配置优先通过配置系统完成，这样才能正确处理多层配置的合并和覆盖。

---

# 七、UE 虚拟资源路径（核心重点）

前面介绍的 `FPaths` 主要解决文件系统路径问题。

接下来介绍 UE 资源管理系统使用的逻辑路径。

这是资源加载、AssetManager、GAS 技能配置和热更新中非常重要的知识点。

## 7.1 什么是 /Game/？

假设我们有一个技能资源。

```text
D:/ActionGame/Content/Skills/Fire/DA_Fireball.uasset
```

在 UE 资源系统中的长包名为：

```text
/Game/Skills/Fire/DA_Fireball
```

这里的 `/Game/` 是一个 **Mount Point（挂载点）**。

它通常映射到当前项目的 `Content` 目录。

## 7.2 常见的虚拟路径根目录

| 虚拟根路径 | 对应内容 | 用途 |
|---|---|---|
| `/Game/` | 项目 `Content/` | 游戏资源 |
| `/Engine/` | 引擎 `Engine/Content/` | 引擎内置资源 |
| `/PluginName/` | 对应内容插件的 `Content/` | 插件资源 |
| `/Script/` | 原生反射模块 | C++ 反射类型 |
| `/Temp/` | 临时包命名空间 | 临时资源 |
| `/Memory/` | 内存包命名空间 | 部分运行时生成的包 |

前三种是开发过程中最常使用的内容挂载路径。

`/Script/` 比较特殊，它通过模块名定位原生反射类型，不对应一个普通的 `.uasset` 目录。

## 7.3 挂载点的工作原理

```mermaid
flowchart LR
    A["UE 资源加载请求"] --> B{"解析挂载点"}

    B -->|"/Game/"| C["项目 Content"]
    B -->|"/Engine/"| D["引擎 Content"]
    B -->|"/CombatPlugin/"| E["插件 Content"]

    C --> F["资源包访问系统"]
    D --> F
    E --> F

    F --> G["编辑器资源文件"]
    F --> H["打包后的容器数据"]
```

例如：

```text
/Game/Characters/Hero/SK_Hero
```

在编辑器环境中，可以对应：

```text
D:/ActionGame/Content/Characters/Hero/SK_Hero.uasset
```

而打包后，资源数据可能已经存储在 `.pak`、`.ucas` 等容器中。

游戏逻辑依然可以使用相同的 UE 资源路径。

这也是 UE 资源系统能够隔离底层存储形式变化的重要原因。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/FPackageName?utm_source=chatgpt.com)

---

# 八、Package Path、Package Name、Object Path 的区别（非常重要）

假设有一个角色蓝图。

```text
D:/ActionGame/Content/Characters/Hero/BP_Hero.uasset
```

它在 UE 中有多种表示形式。

## 8.1 Package Path（包目录路径）

```text
/Game/Characters/Hero
```

表示资源所在的逻辑目录。

常用于：

- Asset Registry 资源注册表查询。
- 批量扫描资源。
- AssetManager 配置扫描目录。
- 设置需要 Cook 的资源目录。

例如：

```cpp
FName PackagePath(
    TEXT("/Game/Characters/Hero"));
```

## 8.2 Package Name（资源包名称）

完整长包名也称为 Long Package Name。

```text
/Game/Characters/Hero/BP_Hero
```

特点：

- 包含挂载点。
- 包含资源包名称。
- 不包含 `.uasset` 扩展名。
- 不包含包内对象名称。

常用于：

```cpp
LoadPackage(
    nullptr,
    TEXT("/Game/Characters/Hero/BP_Hero"),
    LOAD_None);
```

`LoadPackage()` 用于加载资源包，返回 `UPackage*`。

## 8.3 Object Path（对象路径）

```text
/Game/Characters/Hero/BP_Hero.BP_Hero
```

基本格式为：

```text
长包名.对象名
```

例如：

```text
/Game/Combat/AM_Attack.AM_Attack
```

其中：

| 部分 | 含义 |
|---|---|
| `/Game/Combat` | 包所在目录 |
| `/Game/Combat/AM_Attack` | 长包名 |
| `AM_Attack` | 包内的对象名称 |
| `.` | 包名与对象名的分隔符 |

## 8.4 为什么资源名称需要写两遍？

这是一个非常经典的面试问题。

因为 UE 中的资源包 `UPackage` 和资源对象 `UObject` 是两个不同层级的概念。

```mermaid
flowchart TD
    A["BP_Hero.uasset"] --> B["UPackage<br>BP_Hero"]

    B --> C["UBlueprint<br>BP_Hero"]
    B --> D["UBlueprintGeneratedClass<br>BP_Hero_C"]
    B --> E["其他相关对象"]

    D --> F["类默认对象 CDO<br>Default__BP_Hero_C"]
```

上图是蓝图资源的简化逻辑关系。

一个资源包中可以包含多个对象。因此，仅知道资源包名称，并不一定能够确定要访问的具体对象。

两个名字相同，是普通资源常见的命名约定。

例如：

```text
/Game/Combat/AM_Attack.AM_Attack
```

前面的 `AM_Attack` 表示资源包。

后面的 `AM_Attack` 表示资源包中的动画蒙太奇对象。

## 8.5 Asset Registry 中的对应关系

UE5 的 `FAssetData` 中就明确区分了这些字段。

```cpp
FAssetData AssetData;

// 资源所在目录
AssetData.PackagePath;

// 资源包完整名称
AssetData.PackageName;

// 资源对象名称
AssetData.AssetName;

// 资源类型路径
AssetData.AssetClassPath;

// 获取软对象路径
FSoftObjectPath SoftPath =
    AssetData.GetSoftObjectPath();
```

以动画蒙太奇为例：

| 字段 | 值 |
|---|---|
| PackagePath | `/Game/Combat` |
| PackageName | `/Game/Combat/AM_Attack` |
| AssetName | `AM_Attack` |
| AssetClassPath | `/Script/Engine.AnimMontage` |
| ObjectPath | `/Game/Combat/AM_Attack.AM_Attack` |

这些信息可以在不主动加载资源对象的情况下，通过资源注册表进行查询。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/FAssetData?utm_source=chatgpt.com)

---

# 九、蓝图资源路径为什么要加 _C？（高频面试题）

这是 UE 动态加载资源时最常见的问题之一。

假设存在一个怪物蓝图。

```text
/Game/Monster/BP_Boss
```

它有两个非常重要的对象路径。

| 路径 | 对应对象 |
|---|---|
| `/Game/Monster/BP_Boss.BP_Boss` | 蓝图资产对象 `UBlueprint` |
| `/Game/Monster/BP_Boss.BP_Boss_C` | 蓝图生成类 `UBlueprintGeneratedClass` |

`_C` 是蓝图编译后生成的类通常使用的名称后缀。[Epic Developer Community Forums](https://forums.unrealengine.com/t/meaning-of-_c/8577?utm_source=chatgpt.com)

## 9.1 加载普通资源

例如加载动画蒙太奇。

```cpp
#include "Animation/AnimMontage.h"

UAnimMontage* Montage =
    LoadObject<UAnimMontage>(
        nullptr,
        TEXT("/Game/Combat/AM_Attack.AM_Attack"));

if (Montage)
{
    UE_LOG(LogTemp, Log,
        TEXT("动画加载成功"));
}
```

这里使用的是对象路径。

## 9.2 加载蓝图生成类

例如动态生成一个 Boss。

```cpp
#include "GameFramework/Character.h"

// 加载蓝图编译后生成的类
UClass* BossClass =
    LoadClass<ACharacter>(
        nullptr,
        TEXT("/Game/Monster/BP_Boss.BP_Boss_C"));

if (BossClass && GetWorld())
{
    // 使用加载到的类生成角色实例
    ACharacter* Boss =
        GetWorld()->SpawnActor<ACharacter>(
            BossClass,
            FVector(100, 0, 100),
            FRotator::ZeroRotator);
}
```

这里需要的是可以实例化的 `UClass`，因此使用 `_C` 对应的生成类路径。

## 9.3 蓝图、生成类、CDO、实例的关系

结合你之前学习过的 CDO，可以这样理解。

```mermaid
flowchart TD
    A["BP_Boss<br>蓝图资产"] -->|蓝图编译| B["BP_Boss_C<br>蓝图生成类"]

    B --> C["Default__BP_Boss_C<br>类默认对象 CDO"]

    B -->|SpawnActor| D["Boss 实例 1"]
    B -->|SpawnActor| E["Boss 实例 2"]
    B -->|SpawnActor| F["Boss 实例 3"]

    C -.提供默认属性.-> D
    C -.提供默认属性.-> E
    C -.提供默认属性.-> F
```

| 对象 | 用途 |
|---|---|
| BP_Boss | 编辑器中创建和编辑的蓝图资产 |
| BP_Boss_C | 蓝图编译产生的类 |
| Default__BP_Boss_C | 该类的默认对象 |
| Boss 实例 | 游戏世界中实际运行的角色 |

运行时需要生成角色、武器、技能投射物时，应优先引用生成类。蓝图编辑资产本身在 Cook 后不一定会保留。

---

# 十、Copy Reference 复制出来的路径是什么？

在 Content Browser（内容浏览器）中右键资源，选择 **Copy Reference（复制引用）**。

可能得到：

```text
/Script/Engine.Texture2D'/Game/UI/T_Icon.T_Icon'
```

这种路径叫做：

**Export Text Path（导出文本路径）**

它同时包含类型信息和对象路径信息。

| 部分 | 含义 |
|---|---|
| `/Script/Engine.Texture2D` | 资源所属类型 |
| `/Game/UI/T_Icon.T_Icon` | 实际对象路径 |
| `' '` | 对象路径的包裹符号 |

一些旧版本或者不同工具中也可能看到：

```text
Texture2D'/Game/UI/T_Icon.T_Icon'
```

## 如何提取真正的对象路径？

```cpp
#include "Misc/PackageName.h"

FString ExportPath =
    TEXT("/Script/Engine.Texture2D'/Game/UI/T_Icon.T_Icon'");

// 去掉外部类型信息
FString ObjectPath =
    FPackageName::ExportTextPathToObjectPath(
        ExportPath);
```

结果：

```text
/Game/UI/T_Icon.T_Icon
```

建议使用官方解析函数处理复制引用的结果，避免手动截取字符串。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/FPackageName/ExportTextPathToObjectPath?utm_source=chatgpt.com)

---

# 十一、FPackageName 路径转换（核心实战）

这是负责资源包路径处理的核心工具类。

```cpp
#include "Misc/PackageName.h"
```

源码主要位于：

```text
Engine/Source/Runtime/CoreUObject/Public/Misc/PackageName.h

Engine/Source/Runtime/CoreUObject/Private/Misc/PackageName.cpp
```

## 11.1 路径转换关系

```mermaid
flowchart TD
    A["磁盘文件路径<br>Content/Combat/AM_Attack.uasset"]
    B["长包名<br>/Game/Combat/AM_Attack"]
    C["对象路径<br>/Game/Combat/AM_Attack.AM_Attack"]
    D["包目录路径<br>/Game/Combat"]
    E["对象名称<br>AM_Attack"]

    A -->|"TryConvertFilenameToLongPackageName"| B
    B -->|"TryConvertLongPackageNameToFilename"| A
    C -->|"ObjectPathToPackageName"| B
    B -->|"GetLongPackagePath"| D
    C -->|"ObjectPathToObjectName"| E
```

## 11.2 磁盘路径转长包名

```cpp
FString Filename = FPaths::Combine(
    FPaths::ProjectContentDir(),
    TEXT("Combat/AM_Attack.uasset"));

FString PackageName;

// 根据挂载点将文件路径转换成资源包名称
if (FPackageName::TryConvertFilenameToLongPackageName(
        Filename,
        PackageName))
{
    UE_LOG(LogTemp, Log,
        TEXT("%s"), *PackageName);
}
```

输出：

```text
/Game/Combat/AM_Attack
```

## 11.3 长包名转磁盘路径

```cpp
FString PackageName =
    TEXT("/Game/Combat/AM_Attack");

FString Filename;

// 添加 .uasset 扩展名
if (FPackageName::TryConvertLongPackageNameToFilename(
        PackageName,
        Filename,
        FPackageName::GetAssetPackageExtension()))
{
    FString FullPath =
        FPaths::ConvertRelativePathToFull(Filename);

    UE_LOG(LogTemp, Log,
        TEXT("%s"), *FullPath);
}
```

编辑器环境下的典型输出：

```text
D:/ActionGame/Content/Combat/AM_Attack.uasset
```

如果是关卡资源，可以使用：

```cpp
FPackageName::GetMapPackageExtension();

// 返回 .umap
```

## 11.4 对象路径转包名、目录、资源名

```cpp
FString ObjectPath =
    TEXT("/Game/Combat/AM_Attack.AM_Attack");

// 获取完整包名
FString PackageName =
    FPackageName::ObjectPathToPackageName(
        ObjectPath);

// 获取包所在目录
FString PackagePath =
    FPackageName::GetLongPackagePath(
        PackageName);

// 获取对象名称
FString ObjectName =
    FPackageName::ObjectPathToObjectName(
        ObjectPath);

// 获取包的短名称
FString ShortName =
    FPackageName::GetShortName(
        PackageName);
```

结果：

```cpp
// PackageName = /Game/Combat/AM_Attack

// PackagePath = /Game/Combat

// ObjectName  = AM_Attack

// ShortName   = AM_Attack
```

## 11.5 常用 API 总结

| 函数 | 用途 |
|---|---|
| `TryConvertFilenameToLongPackageName()` | 磁盘路径转长包名 |
| `TryConvertLongPackageNameToFilename()` | 长包名转文件路径 |
| `ObjectPathToPackageName()` | 对象路径转包名 |
| `ObjectPathToObjectName()` | 提取对象名称 |
| `GetLongPackagePath()` | 获取包所在目录 |
| `GetShortName()` | 获取包的短名称 |
| `ExportTextPathToObjectPath()` | 导出文本路径转对象路径 |
| `IsValidLongPackageName()` | 检查长包名格式 |
| `DoesPackageExist()` | 检查资源包是否存在 |
| `RegisterMountPoint()` | 注册内容挂载点 |

**特别注意，路径转换成功不代表资源一定存在。**

`TryConvertFilenameToLongPackageName()` 主要根据已注册的挂载关系进行转换，不会验证磁盘中是否真的存在这个文件。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/FPackageName?utm_source=chatgpt.com)

---

# 十二、FSoftObjectPath 软对象路径（重点）

对于大型动作游戏客户端开发，这部分非常重要。

## 12.1 什么是 FSoftObjectPath？

```cpp
#include "UObject/SoftObjectPath.h"

FSoftObjectPath AssetPath(
    TEXT("/Game/Combat/AM_Attack.AM_Attack"));
```

创建一个 `FSoftObjectPath`，可以记录资源的位置，不需要立即将资源加载到内存。

## 12.2 底层数据结构

UE5 中较新的实现可以简化理解为：

```cpp
// 简化示意，省略引擎内部细节

struct FTopLevelAssetPath
{
    // 完整资源包名称
    FName PackageName;

    // 包内顶层对象名称
    FName AssetName;
};

struct FSoftObjectPath
{
    // 顶层对象路径
    FTopLevelAssetPath AssetPath;

    // 可选的子对象路径
    // 具体字符串类型随 UE5 小版本而变化
    FString SubPathString;
};
```

`FSoftObjectPath` 内部使用顶层资产路径和可选子对象路径共同定位对象。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/FSoftObjectPath?utm_source=chatgpt.com)

例如：

```text
/Game/Maps/BattleMap.BattleMap:PersistentLevel.Boss.Mesh
```

分解后得到：

| 字段 | 内容 |
|---|---|
| PackageName | `/Game/Maps/BattleMap` |
| AssetName | `BattleMap` |
| SubPathString | `PersistentLevel.Boss.Mesh` |

其中冒号 `:` 用于分隔顶层对象和子对象路径。后续的点号表示子对象层级。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/ConcertSyncCore/FObjectPathOuterIterator?application_version=5.8\&utm_source=chatgpt.com)

## 12.3 FSoftObjectPath 常用操作

```cpp
FSoftObjectPath Path(
    TEXT("/Game/Combat/AM_Attack.AM_Attack"));

// 获取长包名
FString PackageName =
    Path.GetLongPackageName();

// 获取顶层对象名
FString AssetName =
    Path.GetAssetName();

// 获取完整路径字符串
FString FullPath =
    Path.ToString();

// 获取子对象路径
FString SubPath =
    Path.GetSubPathString();
```

### ResolveObject 和 TryLoad 的区别

```cpp
// 仅查找已经加载到内存的对象
UObject* Object1 = Path.ResolveObject();

// 如果尚未加载，尝试同步加载
UObject* Object2 = Path.TryLoad();
```

| 方法 | 是否可能触发资源加载 | 作用 |
|---|---|---|
| `IsNull()` | 否 | 判断是否为空路径 |
| `IsValid()` | 否 | 判断路径是否具有可能有效的对象标识 |
| `ResolveObject()` | 否 | 查找内存中已经存在的对象 |
| `TryLoad()` | 是 | 尝试同步加载资源 |

`IsValid()` 不能证明目标资源确实存在，更不能保证已经加载成功。

---

# 十三、TSoftObjectPtr 和 TSoftClassPtr 的区别

这是 UE 资源管理面试中经常被问到的问题。

## 13.1 TSoftObjectPtr 软对象引用

主要用于引用资源对象。

```cpp
UPROPERTY(EditAnywhere, BlueprintReadOnly)
TSoftObjectPtr<UAnimMontage> AttackMontage;
```

可以引用：

- 动画蒙太奇。
- 纹理。
- 音效。
- 静态网格。
- 骨骼网格。
- Niagara 特效。
- DataAsset。

使用示例：

```cpp
// 获取路径，不触发加载
FSoftObjectPath Path =
    AttackMontage.ToSoftObjectPath();

// 获取已经加载的对象
UAnimMontage* Montage =
    AttackMontage.Get();

// 主动同步加载
UAnimMontage* LoadedMontage =
    AttackMontage.LoadSynchronous();
```

## 13.2 TSoftClassPtr 软类引用

主要用于引用一个类。

```cpp
UPROPERTY(EditAnywhere, BlueprintReadOnly)
TSoftClassPtr<ACharacter> BossClass;
```

使用示例：

```cpp
// 加载蓝图生成类
UClass* LoadedClass =
    BossClass.LoadSynchronous();

if (LoadedClass && GetWorld())
{
    GetWorld()->SpawnActor<ACharacter>(
        LoadedClass,
        FVector::ZeroVector,
        FRotator::ZeroRotator);
}
```

## 13.3 四种常用引用方式对比

以下按常规可序列化 `UPROPERTY` 成员的使用方式比较。

| 类型 | 引用目标 | 引用方式 | 是否通常产生硬加载依赖 |
|---|---|---|---|
| `TObjectPtr<UAnimMontage>` | 对象 | 硬引用 | 是 |
| `TSubclassOf<AActor>` | 类 | 硬类引用 | 是 |
| `TSoftObjectPtr<UAnimMontage>` | 对象 | 软引用 | 否 |
| `TSoftClassPtr<AActor>` | 类 | 软类引用 | 否 |

软引用可以支持按需加载，同时自身也不会阻止已加载对象被垃圾回收。需要保持资源常驻时，应保存有效的强引用，或者通过资源管理系统管理加载句柄。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/asynchronous-asset-loading-in-unreal-engine?utm_source=chatgpt.com)

## 13.4 商业动作游戏中的技能资源配置

结合 GAS，一个技能的数据可以设计成：

```cpp
USTRUCT(BlueprintType)
struct FSkillResourceData
{
    GENERATED_BODY()

    // 技能ID
    UPROPERTY(EditAnywhere)
    int32 SkillID = 0;

    // GAS 技能类
    UPROPERTY(EditAnywhere)
    TSoftClassPtr<UGameplayAbility> AbilityClass;

    // 技能动画
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UAnimMontage> Montage;

    // 技能特效
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UNiagaraSystem> Effect;

    // 技能音效
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<USoundBase> Sound;

    // 技能图标
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UTexture2D> Icon;
};
```

这种设计非常适合拥有大量角色、技能和特效的游戏。

```mermaid
flowchart TD
    A["游戏启动"] --> B["加载技能基础配置"]
    B --> C["记录各资源软引用"]
    C --> D["玩家选择角色"]
    D --> E["收集该角色的资源路径"]

    E --> F["异步加载动画"]
    E --> G["异步加载特效"]
    E --> H["异步加载技能类"]

    F --> I["资源准备完成"]
    G --> I
    H --> I

    I --> J["进入战斗"]
```

这样可以避免读取全部技能配置时，就将所有角色的动画和特效全部加载到内存。

### 异步加载示例

```cpp
#include "Engine/AssetManager.h"
#include "Engine/StreamableManager.h"

// 收集需要加载的资源路径
TArray<FSoftObjectPath> Paths;

if (!SkillData.Montage.IsNull())
{
    Paths.AddUnique(
        SkillData.Montage.ToSoftObjectPath());
}

if (!SkillData.Effect.IsNull())
{
    Paths.AddUnique(
        SkillData.Effect.ToSoftObjectPath());
}

// 获取全局资源流式加载管理器
FStreamableManager& StreamableManager =
    UAssetManager::GetStreamableManager();

// LoadHandle 为当前对象的成员变量
// TSharedPtr<FStreamableHandle> LoadHandle;

if (!Paths.IsEmpty())
{
    LoadHandle = StreamableManager.RequestAsyncLoad(
        Paths,
        FStreamableDelegate::CreateUObject(
            this,
            &UMySkillComponent::OnResourcesLoaded));
}
```

加载完成后，还需要检查各软引用的 `Get()` 是否成功，并管理后续资源生命周期。

---

# 十四、插件路径 Plugin Path

假设项目中有一个战斗插件。

```text
D:/ActionGame/Plugins/CombatPlugin/
```

其目录可能包括：

| 目录 | 作用 |
|---|---|
| `CombatPlugin.uplugin` | 插件描述文件 |
| `Source/` | 插件源码 |
| `Content/` | 插件资源 |
| `Config/` | 插件配置 |
| `Resources/` | 图标等插件附属文件 |
| `Binaries/` | 插件二进制文件 |

## 14.1 获取插件真实路径

建议使用 `IPluginManager`。

```cpp
#include "Interfaces/IPluginManager.h"

TSharedPtr<IPlugin> Plugin =
    IPluginManager::Get().FindPlugin(
        TEXT("CombatPlugin"));

if (Plugin.IsValid())
{
    // 插件根目录
    FString PluginDir =
        Plugin->GetBaseDir();

    // 插件资源目录
    FString ContentDir =
        Plugin->GetContentDir();

    // 插件虚拟挂载根路径
    FString MountPath =
        Plugin->GetMountedAssetPath();
}
```

需要在模块的 `Build.cs` 中加入 `Projects` 依赖。

```cpp
PrivateDependencyModuleNames.AddRange(
    new string[]
    {
        "Projects"
    });
```

实际结果可能为：

| 方法 | 返回值 |
|---|---|
| `GetBaseDir()` | `D:/ActionGame/Plugins/CombatPlugin/` |
| `GetContentDir()` | `D:/ActionGame/Plugins/CombatPlugin/Content/` |
| `GetMountedAssetPath()` | `/CombatPlugin/` |

这种方式能够兼容插件安装在引擎目录、项目目录或者其他插件搜索路径的情况。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Projects/IPlugin?utm_source=chatgpt.com)

## 14.2 加载插件中的资源

假设插件支持内容，并且已经启用和挂载。

```text
Plugins/CombatPlugin/Content/Effects/NS_Hit.uasset
```

对应对象路径通常为：

```text
/CombatPlugin/Effects/NS_Hit.NS_Hit
```

加载代码：

```cpp
UNiagaraSystem* Effect =
    LoadObject<UNiagaraSystem>(
        nullptr,
        TEXT("/CombatPlugin/Effects/NS_Hit.NS_Hit"));
```

注意不能直接写成：

```text
/Game/Plugins/CombatPlugin/Content/Effects/NS_Hit
```

因为内容插件通常拥有独立的挂载点。

---

# 十五、文件的读取、写入和查找

## 15.1 常用文件操作类

| 类 | 中文解释 | 用途 |
|---|---|---|
| `FPaths` | 路径工具类 | 路径获取和处理 |
| `FFileHelper` | 文件辅助类 | 读取和写入文本、二进制数据 |
| `IFileManager` | 文件管理器 | 文件操作、目录操作、遍历 |
| `IPlatformFile` | 平台文件接口 | 底层和平台相关文件操作 |
| `FPlatformFileManager` | 平台文件管理器 | 获取当前使用的平台文件接口 |

## 15.2 读取 JSON 文件

```cpp
#include "Misc/FileHelper.h"
#include "Misc/Paths.h"

FString FilePath = FPaths::Combine(
    FPaths::ProjectContentDir(),
    TEXT("Config"),
    TEXT("Skill.json"));

FString JsonString;

// 将整个文件读取到字符串中
if (FFileHelper::LoadFileToString(
        JsonString,
        *FilePath))
{
    UE_LOG(LogTemp, Log,
        TEXT("读取成功，字符数量 = %d"),
        JsonString.Len());
}
else
{
    UE_LOG(LogTemp, Error,
        TEXT("读取文件失败，路径 = %s"),
        *FilePath);
}
```

这里的 `Skill.json` 是普通外部数据文件，需要正确配置打包规则。

## 15.3 写入 JSON 文件

```cpp
#include "HAL/FileManager.h"
#include "Misc/FileHelper.h"
#include "Misc/Paths.h"

bool SavePlayerData()
{
    // 创建玩家数据目录路径
    FString Directory = FPaths::Combine(
        FPaths::ProjectSavedDir(),
        TEXT("PlayerData"));

    // 创建目录，true 表示允许递归创建父目录
    IFileManager& FileManager =
        IFileManager::Get();

    if (!FileManager.DirectoryExists(*Directory)
        && !FileManager.MakeDirectory(
            *Directory, true))
    {
        return false;
    }

    // 拼接最终文件路径
    FString FilePath = FPaths::Combine(
        Directory,
        TEXT("Player.json"));

    // 示例JSON内容
    FString JsonString =
        TEXT("{\"Level\":50,\"Gold\":10000}");

    // 使用UTF-8编码进行保存
    return FFileHelper::SaveStringToFile(
        JsonString,
        *FilePath,
        FFileHelper::EEncodingOptions::ForceUTF8WithoutBOM);
}
```

## 15.4 判断文件或目录是否存在

```cpp
// 判断文件是否存在
bool bFileExists =
    FPaths::FileExists(FilePath);

// 判断目录是否存在
bool bDirectoryExists =
    FPaths::DirectoryExists(Directory);
```

也可以使用：

```cpp
IFileManager& FileManager =
    IFileManager::Get();

bool bExists =
    FileManager.FileExists(*FilePath);
```

## 15.5 遍历指定目录下的文件

```cpp
TArray<FString> Files;

FString Directory = FPaths::Combine(
    FPaths::ProjectSavedDir(),
    TEXT("PlayerData"));

// 递归查找目录下所有JSON文件
IFileManager::Get().FindFilesRecursive(
    Files,
    *Directory,
    TEXT("*.json"),
    true,   // 查找文件
    false,  // 不返回目录
    true);  // 清空原有结果

for (const FString& File : Files)
{
    UE_LOG(LogTemp, Log,
        TEXT("%s"), *File);
}
```

如果要查找 UE 资源，例如查找某个目录下的全部动画蒙太奇，通常优先使用 Asset Registry，尤其是在打包环境中。

---

# 十六、编辑器路径与打包后路径的区别（非常重要）

这是商业项目中经常遇到的问题。

> 为什么编辑器里能够正常读取文件，打包后就读取失败了？

首先要理解 UE 的打包流程。

## 16.1 UE 打包流程

```mermaid
flowchart TD
    A["项目源码及原始资源"] --> B["Build 编译代码"]
    A --> C["Cook 烘焙资源"]

    B --> D["Stage 收集分发文件"]
    C --> D

    D --> E["Package 打包"]

    E --> F["游戏可执行程序"]
    E --> G["Pak 文件"]
    E --> H["IoStore 容器"]
    E --> I["独立部署的普通文件"]
```

| 阶段 | 中文解释 |
|---|---|
| Build | 编译游戏代码 |
| Cook | 将资源处理成适合目标平台运行的数据 |
| Stage | 收集运行游戏所需文件 |
| Package | 生成最终可分发的游戏内容 |

## 16.2 编辑器环境

资源可能以独立文件存在。

```text
Content/Combat/AM_Attack.uasset

Content/Config/Skill.json

Content/Maps/BattleMap.umap
```

## 16.3 打包后环境

启用相应的容器打包方式后，可能看到：

```text
ActionGame/Content/Paks/
```

其中包含：

| 文件 | 作用 |
|---|---|
| `.pak` | Pak 归档文件 |
| `.utoc` | IoStore 容器目录及索引信息 |
| `.ucas` | IoStore 容器实际数据 |

启用 IoStore 后，资源包数据可以存储在 `.utoc` 和 `.ucas` 对应的容器中，部分其他文件仍可能使用 Pak。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/packaging-your-project?utm_source=chatgpt.com)

此时，原始的独立 `.uasset` 文件可能已经不存在。

所以不能简单地认为下面的判断就能确定资源是否存在。

```cpp
// 不适合用于通用的打包资源存在性判断
FPaths::FileExists(
    TEXT(".../Content/Combat/AM_Attack.uasset"));
```

应当根据需求使用：

```cpp
// 检查资源包
FPackageName::DoesPackageExist(
    TEXT("/Game/Combat/AM_Attack"));
```

或者使用 Asset Registry 查询资源元数据，再通过资源加载系统访问对象。

---

## 16.4 JSON、CSV、Lua 等文件如何打包？

在项目设置中找到：

**Project Settings → Packaging**

重点关注以下三个选项。

| 设置名称 | 中文含义 | 用途 |
|---|---|---|
| Additional Asset Directories to Cook | 额外烘焙资源目录 | 确保指定 UE 资源参与 Cook |
| Additional Non-Asset Directories to Package | 额外打包非资源目录 | 由 UE 文件系统读取的普通文件 |
| Additional Non-Asset Directories to Copy | 额外复制非资源目录 | 需要作为独立文件部署的数据 |

### 第一种，Additional Asset Directories to Cook

例如项目有一批通过字符串动态加载的技能资源。

```text
/Game/Skills
```

如果没有其他可追踪的资源引用，可以在此处配置额外 Cook，或者使用 AssetManager 的 Cook 规则进行管理。

### 第二种，Additional Non-Asset Directories to Package

例如：

```text
Content/GameData/Skill.json
```

设置中加入：

```text
GameData
```

适合通过 `FFileHelper` 等 UE 文件系统接口读取。

### 第三种，Additional Non-Asset Directories to Copy

例如：

```text
Content/ThirdPartyData/
```

适合需要使用操作系统原生文件接口读取文件的第三方库。

后两个选项的目录通常相对于项目的 `Content` 目录填写。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/project-section-of-the-unreal-engine-project-settings?utm_source=chatgpt.com)

---

# 十七、打包后的 Saved 目录在哪里？

Windows 下常见的两种情况如下。

### 编辑器环境

```text
D:/ActionGame/Saved/
```

### 部分 Windows 打包环境

```text
C:/Users/用户名/AppData/Local/ActionGame/Saved/
```

也就是：

```text
%LOCALAPPDATA%/ActionGame/Saved/
```

实际位置受到平台、构建和启动参数等因素影响。[Epic Online Services Developer](https://dev.epicgames.com/docs/epic-online-services/eos-fundamentals/logging-interface/logging-guide/find-and-analyze-your-log-messages?lang=en-US\&utm_source=chatgpt.com)

因此不要在业务代码中写死 AppData 路径。

```cpp
// 获取当前环境下的实际保存目录
FString SavePath =
    FPaths::ConvertRelativePathToFull(
        FPaths::ProjectSavedDir());
```

对于 Android、iOS、VR 一体机等平台，也应该通过 UE 和对应平台提供的接口获取可写路径，避免直接依赖 Windows 目录结构。

---

# 十八、UE 热更新中的路径与挂载点

很多商业动作游戏都存在资源热更新、角色资源分包下载、活动资源下载等需求。

## 18.1 热更新的一般流程

```mermaid
flowchart TD
    A["启动游戏"] --> B["检查本地资源版本"]
    B --> C{"是否存在新资源"}

    C -->|否| I["进入游戏"]
    C -->|是| D["下载资源包"]

    D --> E["保存到持久下载目录"]
    E --> F["校验版本与完整性"]
    F --> G["挂载资源容器"]
    G --> H["更新资源可见性与索引"]
    H --> I
```

## 18.2 保存下载资源

```cpp
FString DownloadDir;

if (FPaths::HasProjectPersistentDownloadDir())
{
    DownloadDir =
        FPaths::ProjectPersistentDownloadDir();
}
else
{
    // 项目选择的备用可写目录
    DownloadDir = FPaths::Combine(
        FPaths::ProjectSavedDir(),
        TEXT("Downloads"));
}

FString PatchPath = FPaths::Combine(
    DownloadDir,
    TEXT("CombatPatch.pak"));
```

## 18.3 注册虚拟挂载点

```cpp
FString LocalContentDir = FPaths::Combine(
    FPaths::ProjectSavedDir(),
    TEXT("DLC/Content/"));

// 注册逻辑根路径和本地内容目录之间的映射
FPackageName::RegisterMountPoint(
    TEXT("/DLC/"),
    LocalContentDir);
```

之后，资源系统就能够根据挂载关系解析类似下面的包名。

```text
/DLC/Characters/BP_NewHero
```

这里需要特别区分三个操作。

| 操作 | 解决的问题 |
|---|---|
| 挂载 Pak 或 IoStore 容器 | 让底层资源数据可以被访问 |
| 注册 Mount Point | 建立逻辑包路径和内容目录的映射 |
| 加载或更新 Asset Registry | 让资源能够被元数据查询系统发现 |

调用 `RegisterMountPoint()` 本身不会完成 Pak 解包、IoStore 注册或资源索引更新。

完整热更新还需要处理容器版本兼容、资源依赖、挂载优先级和已经加载到内存的旧对象等问题。

---

# 十九、UObject 自身的路径获取

如果已经获得一个 `UObject` 对象，可以通过以下方法获取它的信息。

```cpp
if (Object)
{
    // 对象名称
    FString Name =
        Object->GetName();

    // 对象完整路径
    FString PathName =
        Object->GetPathName();

    // 包含类型信息的完整名称
    FString FullName =
        Object->GetFullName();

    // 对象所属资源包
    FString PackageName =
        Object->GetPackage()->GetName();

    // 对象所属类型路径
    FString ClassPath =
        Object->GetClass()->GetPathName();
}
```

假设 `Object` 是 `AM_Attack` 动画蒙太奇。

| 方法 | 典型结果 |
|---|---|
| `GetName()` | `AM_Attack` |
| `GetPathName()` | `/Game/Combat/AM_Attack.AM_Attack` |
| `GetFullName()` | `AnimMontage /Game/Combat/AM_Attack.AM_Attack` |
| `GetPackage()->GetName()` | `/Game/Combat/AM_Attack` |
| `GetClass()->GetPathName()` | `/Script/Engine.AnimMontage` |

`GetPathName()` 与对象的 Outer（外部对象）层级有关。运行时动态生成的 Actor 和组件也具有对象路径，但这种路径可能随关卡、实例和 PIE 会话发生变化。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/UObjectBaseUtility?utm_source=chatgpt.com)

因此，存档系统需要永久标识某个运行时生成的怪物时，通常会设计独立的持久化 ID，避免直接依赖动态对象路径。

---

# 二十、UE5 蓝图中的常用路径节点

上述许多 `FPaths` 功能都有对应的蓝图节点，主要由 `UBlueprintPathsLibrary` 提供。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/UBlueprintPathsLibrary?utm_source=chatgpt.com)

| 蓝图节点 | 中文作用 |
|---|---|
| Project Dir | 获取项目目录 |
| Project Content Dir | 获取项目资源目录 |
| Project Saved Dir | 获取项目保存目录 |
| Project Config Dir | 获取项目配置目录 |
| Project Log Dir | 获取项目日志目录 |
| Engine Dir | 获取引擎目录 |
| Engine Content Dir | 获取引擎资源目录 |
| Combine | 拼接路径 |
| Get Path | 提取文件所在目录 |
| Get Base Filename | 获取无扩展名的文件名 |
| Get Clean Filename | 获取完整文件名 |
| Get Extension | 获取扩展名 |
| Convert Relative Path to Full | 相对路径转绝对路径 |
| Get Path Name | 获取对象路径 |
| Async Load Asset | 异步加载软对象引用 |
| Async Load Class Asset | 异步加载软类引用 |

---

# 二十一、UE5 路径相关高频面试题

## 1. FPaths 和 FPackageName 有什么区别？

`FPaths` 主要负责文件系统路径。

```text
D:/ActionGame/Content/Skills/Fire.uasset
```

`FPackageName` 主要负责 UE 资源包的逻辑路径以及文件路径和包名之间的转换。

```text
/Game/Skills/Fire
```

普通文件读取通常使用 `FPaths`，UE 资源访问则需要理解包名和对象路径。

---

## 2. 为什么不能直接使用磁盘绝对路径加载 UE 资源？

因为资源在 Cook 和打包之后，存储形式可能发生变化。

资源可能存储在 Pak 或 IoStore 容器中，并且不同平台的安装目录也不一样。

通过挂载点和逻辑资源路径，可以使上层游戏代码保持稳定。

---

## 3. 为什么 UE 对象路径中会出现两个相同的资源名？

因为对象路径包含资源包名称和包内对象名称。

```text
/Game/Combat/AM_Attack.AM_Attack
```

资源包可以包含多个对象，因此引擎需要区分资源包和具体对象。

---

## 4. 为什么动态加载蓝图时需要加 _C？

因为蓝图资产和蓝图编译后生成的类是两个不同的对象。

生成 Actor、创建技能实例时需要获取对应的 `UClass`，其蓝图生成类名称通常带有 `_C` 后缀。

---

## 5. FSoftObjectPath 会导致资源加载吗？

单纯创建或者保存 `FSoftObjectPath` 不会主动加载目标资源。

以下操作才可能触发加载：

- `TryLoad()`
- `LoadSynchronous()`
- `RequestAsyncLoad()`

`ResolveObject()` 仅尝试查找已经加载的目标对象。

---

## 6. 为什么使用字符串动态加载资源，编辑器正常，打包后失败？

通常需要依次排查：

1. 对象路径和生成类路径是否正确。
2. 目标资源是否参与 Cook。
3. 资源是否已经部署到打包结果中。
4. 对应插件或者资源容器是否已经挂载。
5. 资源依赖是否完整。
6. 资源移动后是否仍在使用旧路径。
7. 是否存在平台相关的文件名大小写问题。

普通字符串动态拼接出来的资源路径，Cook 系统不一定能够发现。

可以通过可序列化的软引用、AssetManager、Primary Asset Label 或额外 Cook 目录管理资源收集规则。

---

## 7. 为什么游戏运行时不建议往 Content 目录写文件？

因为 Content 通常存放随游戏发布的资源，打包后可能属于只读安装内容或者已经进入资源容器。

运行期间产生的数据应该优先存储在 `ProjectSavedDir()` 或平台指定的可写目录。

---

## 8. FSoftObjectPath 和 TSoftObjectPtr 有什么区别？

`FSoftObjectPath` 主要负责记录对象的路径信息。

`TSoftObjectPtr` 在软对象路径的基础上提供了模板类型约束、弱对象访问和按需加载能力。

业务配置中一般优先使用 `TSoftObjectPtr<T>`，通用资源管理系统中经常使用 `FSoftObjectPath` 统一处理不同类型的资源。

---

## 9. 如何避免所有技能资源随配置一起加载？

将技能配置中的动画、音效、特效、技能类等字段设计为软引用。

加载配置时只获取基础数据和资源引用，在角色出场、切换武器或者进入战斗之前，通过 AssetManager 批量异步加载。

加载完成后统一管理资源引用和释放时机。

---

## 10. 资源移动后，旧路径为什么有时还能正常加载？

UE 在编辑器中移动或者重命名资源时，可能在原位置创建 Redirector（重定向器），将旧引用指向新资源。

通过编辑器的 **Fix Up Redirectors** 可以更新相关资源引用，并清理可以移除的重定向器。

外部 JSON、数据库或者普通 C++ 字符串中保存的路径仍然需要项目自行维护。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/asset-redirectors-in-unreal-engine?utm_source=chatgpt.com)

---

# 二十二、常用路径速查总结

实际开发中，下面这些接口最值得优先记住。

| 开发需求 | 推荐接口 | 优先级 |
|---|---|---|
| 获取项目根目录 | `FPaths::ProjectDir()` | ★★★★★ |
| 获取资源目录 | `FPaths::ProjectContentDir()` | ★★★★★ |
| 获取保存目录 | `FPaths::ProjectSavedDir()` | ★★★★★ |
| 获取配置目录 | `FPaths::ProjectConfigDir()` | ★★★★★ |
| 获取日志目录 | `FPaths::ProjectLogDir()` | ★★★★ |
| 获取引擎目录 | `FPaths::EngineDir()` | ★★★★ |
| 获取插件目录 | `IPluginManager::Get().FindPlugin()` | ★★★★ |
| 拼接路径 | `FPaths::Combine()` | ★★★★★ |
| 获取绝对路径 | `FPaths::ConvertRelativePathToFull()` | ★★★★★ |
| 获取文件名 | `FPaths::GetCleanFilename()` | ★★★★ |
| 获取文件扩展名 | `FPaths::GetExtension()` | ★★★★ |
| 判断文件存在 | `FPaths::FileExists()` | ★★★★★ |
| 读取文本 | `FFileHelper::LoadFileToString()` | ★★★★★ |
| 写入文本 | `FFileHelper::SaveStringToFile()` | ★★★★★ |
| 文件路径转包名 | `TryConvertFilenameToLongPackageName()` | ★★★★★ |
| 包名转文件路径 | `TryConvertLongPackageNameToFilename()` | ★★★★ |
| 获取对象路径 | `UObject::GetPathName()` | ★★★★★ |
| 获取软对象路径 | `FSoftObjectPath` | ★★★★★ |
| 延迟引用资源 | `TSoftObjectPtr` | ★★★★★ |
| 延迟引用蓝图类 | `TSoftClassPtr` | ★★★★★ |
| 异步加载资源 | `FStreamableManager::RequestAsyncLoad()` | ★★★★★ |

最后，可以通过下面的交互示例切换蓝图资产、蓝图生成类、关卡组件、插件资源和 C++ 原生类，观察同一个资源包中不同对象的路径组成。







**记住最核心的区别：`FPaths` 解决文件放在哪里，`FPackageName` 解决资源属于哪个包，`FSoftObjectPath` 解决需要访问包中的哪个对象。**
