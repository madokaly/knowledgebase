# UE5 独立程序（Standalone Program）详解

UE5 除了可以开发游戏、编辑器、插件之外，还可以利用引擎提供的底层框架，开发一个能够独立运行的应用程序，例如配置检查工具、资源打包工具、性能分析工具、游戏启动器等。

这种程序在 UE 的构建体系中对应：

```cpp
TargetType.Program
```

例如你可以开发一个 `CombatConfigChecker.exe`，专门用于检查游戏中的技能配置，整个过程中不需要启动 UE 编辑器，也不需要加载游戏地图。

下面以 **UE5 源码版、Windows 平台、商业动作游戏客户端开发** 为背景，从底层原理、工程创建、源码启动流程、C++ 实现到实际项目应用进行讲解。

---

# 一、什么是 UE5 独立程序

## 1.1 UE5 的几种程序类型

UE5 使用 UBT（Unreal Build Tool，虚幻构建工具）管理不同类型的编译目标。

在 `TargetRules.cs` 中，可以找到 `TargetType` 枚举。

简化如下。

```csharp
public enum TargetType
{
    Game,       // 游戏程序
    Editor,     // 编辑器程序
    Client,     // 游戏客户端
    Server,     // 游戏专用服务器
    Program     // 独立工具程序
}
```

| 类型 | 中文名称 | 作用 |
|---|---|---|
| Game | 游戏程序 | 运行完整游戏 |
| Editor | 编辑器程序 | 扩展并运行 UE 编辑器 |
| Client | 客户端程序 | 构建不包含服务器专用代码的客户端 |
| Server | 服务端程序 | 构建不包含客户端专用代码的服务器 |
| Program | 独立程序 | 利用 UE 模块开发独立应用程序 |

其中，Epic 对 Program 的定义是基于 Unreal Engine 构建的独立工具程序。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-build-tool-target-reference?lang=en-US\&utm_source=chatgpt.com)

## 1.2 UE 自带的独立程序

实际上，我们平时使用 UE5 时，已经接触过大量独立程序。

| 程序 | 作用 |
|---|---|
| UnrealPak.exe | Pak 资源打包、解包等操作 |
| ShaderCompileWorker.exe | 独立进程编译 Shader |
| UnrealInsights.exe | 性能分析工具 |
| CrashReportClient.exe | 崩溃信息收集与上报 |
| UnrealLightmass.exe | CPU 静态光照烘焙 |
| UnrealFrontend.exe | 部署、运行、测试等工具 |
| SlateViewer | Slate 控件展示与测试 |
| BlankProgram | 独立程序空白模板 |

在 UE 源码目录下，可以重点查看：

```text
Engine/Source/Programs/
```

例如：

```text
Engine/Source/Programs/BlankProgram/
Engine/Source/Programs/UnrealPak/
Engine/Source/Programs/ShaderCompileWorker/
Engine/Source/Programs/UnrealInsights/
Engine/Source/Programs/CrashReportClient/
Engine/Source/Programs/SlateViewer/
```

具体目录和可用工具因引擎版本而异。

**学习独立程序最推荐从 BlankProgram 入手。**

---

# 二、独立程序和普通游戏有什么区别

这是理解 UE 独立程序最重要的一部分。

## 2.1 普通 UE 游戏的运行架构

一个典型的 UE 游戏启动后，需要初始化大量引擎系统。

```mermaid
flowchart TD
    A["Game.exe 游戏进程"] --> B["FEngineLoop 引擎循环"]
    B --> C["UGameEngine 游戏引擎"]
    C --> D["UGameInstance 游戏实例"]
    C --> E["UWorld 游戏世界"]
    E --> F["GameMode / GameState"]
    E --> G["Actor / Character"]
    E --> H["物理系统"]
    E --> I["动画系统"]
    C --> J["渲染系统"]
    C --> K["音频系统"]
    C --> L["网络系统"]

    style A fill:#3465a4,color:#fff
    style B fill:#3465a4,color:#fff
    style C fill:#3465a4,color:#fff
    style E fill:#26866a,color:#fff
```

假设我们只是想检查一个 JSON 文件里的技能伤害是否正确，那么这些系统大部分都用不到。

## 2.2 独立程序的运行架构

独立程序可以根据需求，只引入需要的模块。

```mermaid
flowchart TD
    A["CombatConfigChecker.exe"] --> B["自定义 main 入口"]
    B --> C["UE 基础环境初始化"]
    C --> D["Core 基础模块"]
    C --> E["Json 数据解析"]
    C --> F["Projects 项目管理"]
    D --> G["字符串与容器"]
    D --> H["文件读写"]
    D --> I["日志与内存管理"]
    D --> J["线程与任务系统"]
    E --> K["技能配置检查"]
    G --> K
    H --> K
    K --> L["输出检查结果并退出"]

    style A fill:#3465a4,color:#fff
    style C fill:#3465a4,color:#fff
    style K fill:#26866a,color:#fff
    style L fill:#26866a,color:#fff
```

这个程序仍然可以使用很多 UE 提供的功能。

```cpp
FString
FName
TArray
TMap
TSet

TSharedPtr
TWeakPtr
TUniquePtr

FFileHelper
FPaths

UE_LOG

FRunnable
Async
ParallelFor

FMath
FVector
FTransform
```

但是在没有引入 `CoreUObject` 和 `Engine` 模块的情况下，无法直接使用以下能力。

```cpp
UObject

AActor
APawn
ACharacter

UWorld
UGameInstance
UGameplayStatics

UActorComponent

UGameplayAbility
```

## 2.3 普通游戏与轻量独立程序对比

| 对比项 | 普通 UE 游戏 | 轻量独立程序 |
|---|---|---|
| TargetType | Game | Program |
| 程序入口 | UE 提供 | 自己实现 |
| Core 模块 | 有 | 通常有 |
| CoreUObject | 有 | 按需引入 |
| Engine 模块 | 有 | 按需引入 |
| UObject 反射 | 有 | 可选 |
| UObject GC | 有 | 可选 |
| UWorld | 自动创建 | 默认没有 |
| Actor | 有 | 默认没有 |
| BeginPlay | 有 | 默认没有 |
| 游戏 Tick | 有 | 自己决定 |
| 渲染系统 | 通常有 | 可选 |
| Slate 界面 | 可使用 | 可使用 |
| 启动速度 | 相对较慢 | 通常较快 |
| 内存占用 | 相对较高 | 通常较低 |
| 是否需要地图 | 通常需要 | 不需要 |
| 是否需要 `.uproject` | 项目开发通常需要 | 可以不需要 |

**独立程序的核心优势就是能够根据实际需求裁剪引擎依赖，并自行控制程序生命周期。**

---

# 三、独立程序底层的模块架构

UE 的模块化架构是独立程序能够存在的基础。

## 3.1 引擎模块依赖关系

下面是简化后的功能依赖关系，省略了大量中间模块。

```mermaid
flowchart BT
    A["Core 基础库"] --> B["CoreUObject 对象系统"]
    A --> C["Json 数据解析"]
    A --> D["Sockets 网络通信"]
    A --> E["ApplicationCore 平台应用"]
    A --> F["Projects 项目管理"]

    B --> G["Engine 游戏引擎"]
    E --> H["SlateCore UI基础"]
    H --> I["Slate UI框架"]
    G --> J["GameplayAbilities 技能系统"]
    G --> K["UMG 游戏UI"]
    I --> K
    G --> L["UnrealEd 编辑器"]

    style A fill:#26866a,color:#fff
    style B fill:#3465a4,color:#fff
    style G fill:#b97920,color:#fff
    style L fill:#b44343,color:#fff
```

例如一个 JSON 配置检查工具，只需要引入：

```csharp
"Core",
"Projects",
"Json"
```

如果开发网络通信工具，可以增加：

```csharp
"Sockets",
"Networking"
```

如果开发带窗口的应用程序，可以增加：

```csharp
"ApplicationCore",
"Slate",
"SlateCore",
"StandaloneRenderer"
```

## 3.2 常用模块详解

| 模块 | 中文作用 | 常用功能 |
|---|---|---|
| Core | 核心基础库 | FString、TArray、日志、线程、内存 |
| CoreUObject | UE 对象系统 | UObject、反射、GC |
| Engine | 游戏引擎 | Actor、World、组件、游戏框架 |
| Projects | 项目管理 | 项目描述、插件管理 |
| ApplicationCore | 平台应用层 | 窗口、输入、系统消息 |
| SlateCore | Slate 基础模块 | 控件基础、布局、绘制描述 |
| Slate | UI 框架 | 按钮、窗口、文本框 |
| StandaloneRenderer | 独立渲染器 | 为独立 Slate 程序提供渲染支持 |
| Json | JSON 模块 | JSON 解析及序列化 |
| JsonUtilities | JSON 扩展 | UStruct 与 JSON 转换等 |
| Sockets | Socket 模块 | TCP、UDP |
| Networking | 网络辅助模块 | 地址、网络辅助类 |
| HTTP | HTTP 请求模块 | HTTP 网络通信 |
| RHI | 渲染硬件接口 | GPU 资源、渲染接口 |
| PakFile | Pak 文件模块 | Pak 文件相关处理 |
| UnrealEd | 编辑器模块 | 编辑器资产操作、编辑器功能 |

需要注意，模块还可能间接依赖其他模块，最终引入哪些功能由整个依赖关系决定。

---

# 四、如何创建一个 UE5 独立程序

下面我们创建一个名为 `CombatTool` 的独立程序。

主要用于检查动作游戏中的技能配置。

## 4.1 准备 UE5 源码版

推荐使用源码版引擎进行学习。

安装版引擎（Epic Games Launcher 下载的版本）已经预编译了许多引擎模块，不能随意修改这些模块的编译环境。

在创建自定义 Program 时，可能遇到：

```text
Targets with a unique build environment cannot be built
with an installed engine.
```

这是因为 Installed Build（预编译分发版本）不支持需要独立构建环境的目标重新编译相应引擎代码。Epic 也建议在源码引擎中构建此类 Program，再随分发版本提供编译产物。[Epic Developer Community Forums](https://forums.unrealengine.com/t/program/2666142?utm_source=chatgpt.com)

## 4.2 复制 BlankProgram

找到：

```text
Engine/Source/Programs/BlankProgram/
```

复制一份，改名为：

```text
Engine/Source/Programs/CombatTool/
```

修改后的主要文件如下。

| 文件 | 作用 |
|---|---|
| `CombatTool.Target.cs` | 定义整个程序如何编译 |
| `CombatTool.Build.cs` | 定义当前模块依赖哪些模块 |
| `Private/CombatTool.h` | 程序头文件 |
| `Private/CombatTool.cpp` | 程序入口及业务逻辑 |

将文件内部的 `BlankProgram` 也替换成 `CombatTool`。

---

# 五、Target.cs 详解

`Target.cs` 负责描述整个编译目标。

例如：

```csharp
using UnrealBuildTool;

[SupportedPlatforms(UnrealPlatformClass.Desktop)]
public class CombatToolTarget : TargetRules
{
    public CombatToolTarget(TargetInfo Target)
        : base(Target)
    {
        // 指定当前目标是独立程序
        Type = TargetType.Program;

        // 使用整体链接模式
        LinkType = TargetLinkType.Monolithic;

        // 指定程序的启动模块
        LaunchModuleName = "CombatTool";

        // 不编译开发者工具
        bBuildDeveloperTools = false;

        // 不依赖完整游戏引擎
        bCompileAgainstEngine = false;

        // 不使用 UObject 对象系统
        bCompileAgainstCoreUObject = false;

        // 不需要平台窗口和输入系统
        bCompileAgainstApplicationCore = false;

        // 不编译 ICU 国际化库
        bCompileICU = false;

        // 构建控制台应用程序
        bIsBuildingConsoleApplication = true;
    }
}
```

不同 UE5 小版本的默认构建设置有所变化。实际创建时，建议保留当前版本 `BlankProgram.Target.cs` 的其余配置，再修改需要的选项。

## 5.1 Type

```csharp
Type = TargetType.Program;
```

告诉 UBT，当前构建目标是一个独立程序。

UBT 会根据目标类型以及其他编译选项，确定：

- 编译环境。
- 使用哪些模块。
- 生成哪些预处理宏。
- 如何进行链接。
- 使用哪种启动方式。
- 最终生成的可执行文件。

---

## 5.2 LinkType

```csharp
LinkType = TargetLinkType.Monolithic;
```

UE 常见的两种链接模式。

### Monolithic（整体链接）

```mermaid
flowchart TD
    A["CombatTool 模块"] --> E["链接器 Linker"]
    B["Core 模块"] --> E
    C["Json 模块"] --> E
    D["Projects 模块"] --> E
    E --> F["CombatTool.exe"]

    style F fill:#26866a,color:#fff
```

多个模块的代码最终链接到同一个可执行文件中。

优点：

- 减少模块 DLL 之间的依赖。
- 部署相对简单。
- 有利于部分跨模块编译优化。

缺点：

- 链接时间可能增加。
- 修改代码后可能需要重新链接整个程序。
- 不方便独立替换某个模块。

注意，整体链接仍然可能依赖第三方 DLL、系统运行库、配置文件和资源文件。

### Modular（模块化链接）

```mermaid
flowchart TD
    A["CombatTool.exe"] --> B["Core.dll"]
    A --> C["Json.dll"]
    A --> D["Projects.dll"]
    A --> E["其他模块 DLL"]

    style A fill:#3465a4,color:#fff
```

不同模块可以编译成不同的动态链接库，由程序加载使用。

典型的 UE 编辑器构建大量使用这种模式。

### 联系之前讲过的 `_API` 宏

例如：

```cpp
class COMBATTOOL_API FCombatConfig
{
};
```

在模块化编译模式下，`COMBATTOOL_API` 用于控制符号导入与导出。

简化理解：

```cpp
// 编译当前 DLL 时
#define COMBATTOOL_API __declspec(dllexport)

// 其他 DLL 使用当前模块时
#define COMBATTOOL_API __declspec(dllimport)
```

而在 Monolithic 模式下，模块代码链接到了同一个程序中，此类模块 API 宏通常展开为空。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/module-api-specifiers-in-unreal-engine?utm_source=chatgpt.com)

```cpp
#define COMBATTOOL_API
```

这也是为什么有些独立程序中的类没有 `_API` 宏。

---

## 5.3 LaunchModuleName

```csharp
LaunchModuleName = "CombatTool";
```

指定程序的启动模块。

例如我们的独立程序可能有三个模块。

| 模块 | 作用 |
|---|---|
| CombatTool | 程序入口 |
| CombatConfig | 配置解析 |
| CombatValidator | 数据校验 |

那么启动模块就是：

```csharp
LaunchModuleName = "CombatTool";
```

UBT 会将该模块作为程序的启动模块进行构建。

尤其在模块化构建下，它决定哪个模块被编译进目标的可执行文件中。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-build-tool-target-reference?utm_source=chatgpt.com)

需要注意，`LaunchModuleName` 和 UE 的 `Launch` 模块是两个不同的概念。

- `LaunchModuleName` 指定当前程序的启动模块。
- `Launch` 是 UE 提供引擎启动相关代码的模块。

---

## 5.4 bCompileAgainstEngine

```csharp
bCompileAgainstEngine = false;
```

控制是否编译对完整 Engine 模块体系的支持。

设置为 `false` 后，可以裁剪游戏引擎相关代码。

此时通常无法直接使用：

```cpp
AActor
UWorld
UGameInstance
UGameplayStatics
UCharacterMovementComponent
```

但是仍然能使用 Core 中的功能。

```cpp
FString Name = TEXT("Skill");

TArray<int32> DamageList;

FVector Position(100, 200, 300);

float Value = FMath::Clamp(150.f, 0.f, 100.f);
```

对应的源码条件编译宏通常是：

```cpp
#if WITH_ENGINE

// 依赖完整引擎的代码

#endif
```

---

## 5.5 bCompileAgainstCoreUObject

```csharp
bCompileAgainstCoreUObject = false;
```

控制是否支持 CoreUObject 对象系统。

如果关闭，程序不使用以下 UE 对象体系：

- UObject。
- UClass。
- UPROPERTY 反射。
- UObject 垃圾回收。
- UObject 序列化体系。
- 反射类型注册。

但是普通 C++ 类完全可以使用。

```cpp
class FSkillConfig
{
public:

    int32 SkillID;

    float Damage;

    float Cooldown;
};
```

也可以使用 UE 的普通智能指针。

```cpp
TSharedPtr<FSkillConfig> Config =
    MakeShared<FSkillConfig>();

Config->Damage = 100.f;
```

如果希望使用 UObject，需要在目标层面开启：

```csharp
bCompileAgainstCoreUObject = true;
```

同时在模块中添加依赖：

```csharp
PrivateDependencyModuleNames.Add("CoreUObject");
```

还需要根据程序启动方式，正确完成 UObject 系统和反射类型的初始化。

**开启 CoreUObject 并不意味着自动拥有 UWorld 和 Actor。**

因为它们属于更上层的 Engine 游戏框架。

---

## 5.6 bCompileAgainstApplicationCore

```csharp
bCompileAgainstApplicationCore = false;
```

ApplicationCore 主要负责：

- 操作系统窗口。
- 鼠标输入。
- 键盘输入。
- 平台消息。
- 应用程序与操作系统之间的交互。

如果只是一个命令行工具，通常可以关闭。

如果需要使用 Slate 创建桌面窗口，则通常需要打开。

```csharp
bCompileAgainstApplicationCore = true;
```

上述 Engine、CoreUObject、ApplicationCore 都属于 UBT 针对目标提供的不同能力开关。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-build-tool-target-reference?utm_source=chatgpt.com)

---

## 5.7 bIsBuildingConsoleApplication

```csharp
bIsBuildingConsoleApplication = true;
```

控制是否构建控制台应用程序。

以 Windows 为例：

| 配置 | 常见入口 | 典型应用 |
|---|---|---|
| true | main / wmain | 命令行检查工具 |
| false | WinMain / wWinMain | 桌面窗口工具 |

例如：

```cpp
int main(int argc, char* argv[])
{
    return 0;
}
```

或者：

```cpp
int WINAPI WinMain(
    HINSTANCE Instance,
    HINSTANCE PrevInstance,
    LPSTR CmdLine,
    int ShowCmd)
{
    return 0;
}
```

UE 提供了跨平台的入口宏，实际开发中通常直接使用这些宏。

---

# 六、Build.cs 详解

`Build.cs` 用于描述当前模块如何编译，以及依赖哪些其他模块。

```csharp
using UnrealBuildTool;

public class CombatTool : ModuleRules
{
    public CombatTool(ReadOnlyTargetRules Target)
        : base(Target)
    {
        // 允许访问 Launch 提供的启动相关头文件
        PublicIncludePathModuleNames.Add("Launch");

        PrivateIncludePathModuleNames.Add("Launch");

        // 当前模块依赖的其他模块
        PrivateDependencyModuleNames.AddRange(
            new string[]
            {
                "Core",       // UE基础功能
                "Projects",   // 项目与插件相关功能
                "Json"        // JSON解析
            }
        );
    }
}
```

## 6.1 Target.cs 和 Build.cs 有什么区别

这是一个非常常见的面试问题。

| 对比项 | Target.cs | Build.cs |
|---|---|---|
| 继承类 | TargetRules | ModuleRules |
| 管理范围 | 整个编译目标 | 单个模块 |
| 程序类型 | 负责 | 不负责 |
| 链接模式 | 负责 | 通常不负责 |
| 引擎功能开关 | 负责 | 根据目标使用 |
| 模块依赖 | 指定启动模块等 | 声明详细依赖 |
| 第三方库 | 通常不直接配置 | 负责 |
| 头文件路径 | 可进行全局设置 | 负责模块相关路径 |

```mermaid
flowchart TD
    A["CombatTool.Target.cs"] --> B["UBT 构建工具"]
    B --> C["CombatTool.Build.cs"]
    B --> D["Core.Build.cs"]
    B --> E["Json.Build.cs"]
    B --> F["Projects.Build.cs"]
    C --> G["生成编译与链接任务"]
    D --> G
    E --> G
    F --> G
    G --> H["CombatTool.exe"]

    style A fill:#3465a4,color:#fff
    style B fill:#b97920,color:#fff
    style H fill:#26866a,color:#fff
```

UBT 会读取 Target 和各模块的构建规则，递归分析模块依赖，最终驱动编译器和链接器生成目标文件。这个过程独立于 Visual Studio 的 `.sln` 工程文件。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-build-tool-in-unreal-engine?utm_source=chatgpt.com)

## 6.2 为什么 Target.cs 开启了模块，Build.cs 还需要添加依赖

例如：

```csharp
// Target.cs
bCompileAgainstCoreUObject = true;
```

并不能代替：

```csharp
// Build.cs
PrivateDependencyModuleNames.Add("CoreUObject");
```

可以将它们理解为两个层次。

- Target.cs 允许整个目标使用 CoreUObject 的相关编译环境。
- Build.cs 声明当前模块需要使用 CoreUObject 的头文件和链接符号。

只有其中一项正确，仍然可能出现编译或者链接错误。

## 6.3 为什么 Launch 放在 IncludePathModuleNames

```csharp
PrivateIncludePathModuleNames.Add("Launch");
```

和下面这行存在区别。

```csharp
PrivateDependencyModuleNames.Add("Launch");
```

| 配置 | 作用 |
|---|---|
| IncludePathModuleNames | 获取模块提供的相应头文件访问路径 |
| DependencyModuleNames | 建立编译和链接依赖 |

BlankProgram 这类程序需要访问启动相关头文件，并通过 `RequiredProgramMainCPPInclude.h` 等机制组织启动实现，因此应优先参考当前版本模板中的 Launch 配置。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/module-properties-in-unreal-engine?utm_source=chatgpt.com)

---

# 七、独立程序的入口函数详解

这是整个独立程序的核心。

## 7.1 CombatTool.h

```cpp
#pragma once

#include "CoreMinimal.h"
```

## 7.2 CombatTool.cpp

下面使用 UE5 常见的 BlankProgram 启动结构。

```cpp
#include "CombatTool.h"

#include "RequiredProgramMainCPPInclude.h"
#include "Misc/ScopeExit.h"
#include "Modules/ModuleManager.h"

// 定义当前程序的日志分类
DEFINE_LOG_CATEGORY_STATIC(
    LogCombatTool,
    Log,
    All
);

// 定义应用程序相关的全局信息
IMPLEMENT_APPLICATION(CombatTool, "CombatTool");

// 跨平台控制台程序入口
INT32_MAIN_INT32_ARGC_TCHAR_ARGV()
{
    // 当前作用域结束时执行清理逻辑
    ON_SCOPE_EXIT
    {
        // 请求程序退出
        RequestEngineExit(TEXT("CombatTool Finished"));

        // 应用程序退出前的清理
        FEngineLoop::AppPreExit();

        // 关闭已加载的模块
        FModuleManager::Get().UnloadModulesAtShutdown();

        // 清理应用程序基础环境
        FEngineLoop::AppExit();
    };

    // 初始化UE基础运行环境
    const int32 Result =
        GEngineLoop.PreInit(ArgC, ArgV);

    // 初始化失败
    if (Result != 0)
    {
        return Result;
    }

    // 正式执行自己的业务代码
    UE_LOG(
        LogCombatTool,
        Display,
        TEXT("CombatTool Start")
    );

    TArray<int32> DamageList;

    DamageList.Add(100);
    DamageList.Add(200);
    DamageList.Add(300);

    for (int32 Damage : DamageList)
    {
        UE_LOG(
            LogCombatTool,
            Display,
            TEXT("Damage = %d"),
            Damage
        );
    }

    UE_LOG(
        LogCombatTool,
        Display,
        TEXT("CombatTool Finish")
    );

    return 0;
}
```

预期日志内容：

```text
CombatTool Start
Damage = 100
Damage = 200
Damage = 300
CombatTool Finish
```

下面逐个分析这些代码。

---

# 八、RequiredProgramMainCPPInclude.h 是什么

```cpp
#include "RequiredProgramMainCPPInclude.h"
```

这是 UE 独立程序入口中非常重要的一个头文件。

在常见 UE5 源码布局中，可以从以下位置查找：

```text
Engine/Source/Runtime/Launch/Public/
```

它负责将 Program 需要的启动实现及相关定义引入当前入口编译单元。

一些 UE5 版本的实现中，可以看到类似代码：

```cpp
#include "LaunchEngineLoop.cpp"
```

这也是为什么某些独立程序在没有按照普通游戏方式链接 Launch 模块的情况下，仍然可以使用：

```cpp
GEngineLoop.PreInit(...)
```

以及：

```cpp
FEngineLoop::AppExit();
```

### 为什么要在头文件中包含 cpp？

正常业务开发一般不会这样做。

这里属于 UE 启动框架的特殊组织方式。

不同程序可能有不同的编译宏。

例如：

```cpp
WITH_ENGINE
WITH_COREUOBJECT
WITH_APPLICATION_CORE
IS_PROGRAM
```

启动代码需要根据这些编译宏，裁剪出对应的初始化逻辑。

简化理解：

```cpp
int32 FEngineLoop::PreInit(...)
{
    // 初始化基础系统

#if WITH_COREUOBJECT

    // 初始化 UObject 相关系统

#endif

#if WITH_ENGINE

    // 执行游戏引擎相关的初始化逻辑

#endif

    return 0;
}
```

这样就可以复用 UE 的启动代码，同时适配不同的程序类型。

注意，这个头文件通常只应放在程序入口所在的 `.cpp` 中，避免重复定义全局符号。具体包含内容和启动实现以当前 UE5 分支为准。

---

# 九、IMPLEMENT_APPLICATION 宏详解

```cpp
IMPLEMENT_APPLICATION(CombatTool, "CombatTool");
```

这个宏主要用于提供 UE 应用程序需要的相关全局定义。

例如：

- 应用程序名称。
- 项目名称相关信息。
- 引擎目录相关信息。
- 当前构建模式所需的其他全局定义。

具体展开内容会受到引擎版本、平台和编译模式影响。

它和游戏中常见的模块宏有区别。

| 宏 | 作用 |
|---|---|
| `IMPLEMENT_APPLICATION` | 提供独立应用程序相关定义 |
| `IMPLEMENT_MODULE` | 注册普通 UE 模块 |
| `IMPLEMENT_GAME_MODULE` | 注册游戏模块 |
| `IMPLEMENT_PRIMARY_GAME_MODULE` | 定义游戏主模块 |
| `IMPLEMENT_PRIMARY_GAME_MODULE` 配合游戏启动框架 | 参与普通游戏启动流程 |

例如，普通游戏项目通常包含：

```cpp
IMPLEMENT_PRIMARY_GAME_MODULE(
    FDefaultGameModuleImpl,
    MyGame,
    "MyGame"
);
```

而独立程序通常包含：

```cpp
IMPLEMENT_APPLICATION(
    CombatTool,
    "CombatTool"
);
```

**IMPLEMENT_APPLICATION 本身不会替你执行程序业务逻辑，也不会自动创建游戏世界。**

真正的业务代码仍然由入口函数负责调用。

---

# 十、INT32_MAIN_INT32_ARGC_TCHAR_ARGV 详解

```cpp
INT32_MAIN_INT32_ARGC_TCHAR_ARGV()
```

这个宏是 UE 对不同平台控制台入口函数的封装。

可以近似理解成：

```cpp
int32 main(int32 ArgC, TCHAR* ArgV[])
{
}
```

在 Windows 使用宽字符入口时，概念上类似：

```cpp
int wmain(int argc, wchar_t* argv[])
{
}
```

### ArgC

Argument Count，命令行参数数量。

### ArgV

Argument Vector，命令行参数数组。

例如执行：

```bat
CombatTool.exe -SkillID=1001 -Damage=200
```

参数内容大致为：

| 参数 | 内容 |
|---|---|
| ArgC | 3 |
| ArgV[0] | CombatTool.exe |
| ArgV[1] | -SkillID=1001 |
| ArgV[2] | -Damage=200 |

可以直接遍历。

```cpp
for (int32 Index = 0; Index < ArgC; ++Index)
{
    UE_LOG(
        LogCombatTool,
        Display,
        TEXT("ArgV[%d] = %s"),
        Index,
        ArgV[Index]
    );
}
```

UE 还提供了更加方便的命令行解析方式。

```cpp
int32 SkillID = 0;

FParse::Value(
    FCommandLine::Get(),
    TEXT("-SkillID="),
    SkillID
);
```

读取布尔型开关：

```cpp
bool bDebug = FParse::Param(
    FCommandLine::Get(),
    TEXT("Debug")
);
```

运行：

```bat
CombatTool.exe -SkillID=1001 -Debug
```

得到：

```cpp
SkillID = 1001;

bDebug = true;
```

---

# 十一、GEngineLoop.PreInit 底层源码详解

```cpp
GEngineLoop.PreInit(ArgC, ArgV);
```

这是独立程序能够正常使用大量 UE 基础功能的关键步骤。

## 11.1 GEngineLoop 是什么

UE 提供了一个全局的引擎循环对象。

```cpp
FEngineLoop GEngineLoop;
```

重点源码路径：

```text
Engine/Source/Runtime/Launch/Public/LaunchEngineLoop.h

Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp
```

`FEngineLoop` 中包含以下重要方法。

```cpp
class FEngineLoop
{
public:

    // 预初始化
    int32 PreInit(...);

    // 初始化
    int32 Init();

    // 每帧更新
    void Tick();

    // 引擎退出
    void Exit();

    // 应用程序退出前清理
    static void AppPreExit();

    // 应用程序退出
    static void AppExit();
};
```

以上是便于理解的简化结构，部分成员受条件编译控制。`PreInit` 也提供接收 ArgC、ArgV 的重载，将标准入口参数转换成 UE 命令行。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Launch/FEngineLoop/PreInit?application_version=5.8\&utm_source=chatgpt.com)

---

## 11.2 普通游戏启动流程

Windows 下典型游戏启动流程可以简化为：

```mermaid
flowchart TD
    A["WinMain"] --> B["LaunchWindowsStartup"]
    B --> C["GuardedMain"]
    C --> D["EnginePreInit"]
    D --> E["GEngineLoop.PreInit"]
    E --> F["GEngineLoop.Init"]
    F --> G["初始化 UGameEngine"]
    G --> H["创建游戏实例与世界"]
    H --> I["进入游戏主循环"]
    I --> J["GEngineLoop.Tick"]
    J --> K{"请求退出？"}
    K -->|否| J
    K -->|是| L["GEngineLoop.Exit"]

    style E fill:#3465a4,color:#fff
    style F fill:#3465a4,color:#fff
    style J fill:#26866a,color:#fff
    style L fill:#b44343,color:#fff
```

可以重点阅读以下源码：

```text
Runtime/Launch/Private/Windows/LaunchWindows.cpp

Runtime/Launch/Private/Launch.cpp

Runtime/Launch/Private/LaunchEngineLoop.cpp
```

---

## 11.3 独立程序启动流程

```mermaid
flowchart TD
    A["main / wmain"] --> B["注册 ON_SCOPE_EXIT"]
    B --> C["GEngineLoop.PreInit"]
    C --> D{"初始化成功？"}
    D -->|否| H["执行退出清理"]
    D -->|是| E["执行自定义业务逻辑"]
    E --> F["读取配置"]
    F --> G["校验并输出结果"]
    G --> H
    H --> I["AppPreExit"]
    I --> J["UnloadModulesAtShutdown"]
    J --> K["AppExit"]
    K --> L["返回退出码"]

    style C fill:#3465a4,color:#fff
    style E fill:#26866a,color:#fff
    style L fill:#b44343,color:#fff
```

可以看到，简单独立程序一般只需要调用：

```cpp
GEngineLoop.PreInit(ArgC, ArgV);
```

完成自己的任务之后直接退出。

不需要进入完整的游戏初始化和游戏循环。

---

## 11.4 PreInit 到底做了什么

在 UE5 中，可以重点关注：

```cpp
FEngineLoop::PreInit()

FEngineLoop::PreInitPreStartupScreen()

FEngineLoop::PreInitPostStartupScreen()
```

从职责上可以将其理解为以下过程。

```mermaid
flowchart TD
    A["PreInit"] --> B["构建命令行"]
    B --> C["初始化平台基础环境"]
    C --> D["初始化文件系统与路径"]
    D --> E["初始化配置和日志"]
    E --> F["初始化任务与线程相关系统"]
    F --> G["加载启动所需模块"]
    G --> H{"需要 CoreUObject？"}
    H -->|是| I["处理对象系统初始化"]
    H -->|否| J["继续后续初始化"]
    I --> J
    J --> K["返回初始化结果"]

    style A fill:#3465a4,color:#fff
    style H fill:#b97920,color:#fff
    style K fill:#26866a,color:#fff
```

这是按功能归纳的流程。实际执行顺序、延迟初始化过程以及启用哪些系统，取决于 UE 版本、平台和编译宏。

主要涉及：

| 系统 | 相关类 |
|---|---|
| 命令行 | FCommandLine |
| 平台基础环境 | FPlatformMisc |
| 文件系统 | IPlatformFile、FPlatformFileManager |
| 路径系统 | FPaths |
| 日志系统 | GLog、FOutputDevice |
| 配置系统 | GConfig、FConfigCacheIni |
| 模块管理 | FModuleManager |
| 线程与任务 | TaskGraph、UE Tasks 相关系统 |
| 国际化 | FInternationalization |
| UObject 系统 | 根据编译配置决定 |

注意，内存分配器、部分静态对象等基础设施可能在 `PreInit` 之前或首次访问时已经初始化。

### 为什么独立程序调用了 PreInit，却没有创建 UWorld？

因为 `PreInit` 负责启动阶段的基础环境准备。

普通游戏还需要继续执行：

```cpp
GEngineLoop.Init();
```

以及后续的：

```cpp
UGameEngine::Init();

UGameEngine::Start();
```

随后才会进入相应的游戏实例、地图加载、World 初始化流程。

在裁剪了 Engine 模块的独立程序中，这些游戏框架代码甚至可能没有参与编译。

---

# 十二、为什么使用 ON_SCOPE_EXIT

```cpp
ON_SCOPE_EXIT
{
    RequestEngineExit(TEXT("Exiting"));

    FEngineLoop::AppPreExit();

    FModuleManager::Get().UnloadModulesAtShutdown();

    FEngineLoop::AppExit();
};
```

这是 UE 提供的作用域退出管理机制，基于 **RAII（资源获取即初始化）** 思想。

## 12.1 不使用 ON_SCOPE_EXIT

```cpp
int32 RunTool()
{
    Init();

    if (!LoadFile())
    {
        // 忘记清理
        return -1;
    }

    if (!CheckConfig())
    {
        // 忘记清理
        return -2;
    }

    Shutdown();

    return 0;
}
```

一旦提前返回，就可能遗漏资源清理。

## 12.2 使用 ON_SCOPE_EXIT

```cpp
int32 RunTool()
{
    ON_SCOPE_EXIT
    {
        Shutdown();
    };

    Init();

    if (!LoadFile())
    {
        return -1;
    }

    if (!CheckConfig())
    {
        return -2;
    }

    return 0;
}
```

无论从哪个正常的 `return` 离开作用域，都会执行清理函数。

## 12.3 底层原理

简化实现：

```cpp
class FScopeGuard
{
public:

    FScopeGuard(TFunction<void()> InCallback)
        : Callback(MoveTemp(InCallback))
    {
    }

    ~FScopeGuard()
    {
        // 对象析构时执行回调
        Callback();
    }

private:

    TFunction<void()> Callback;
};
```

使用：

```cpp
FScopeGuard Guard([]()
{
    Shutdown();
});
```

当函数结束时，局部变量 `Guard` 被析构，自然就执行了回调。

这种机制不能保证在进程被强制终止或发生不可恢复崩溃时完成清理。

---

# 十三、独立程序的退出流程

## 13.1 RequestEngineExit

```cpp
RequestEngineExit(TEXT("CombatTool Finished"));
```

请求 UE 进入退出状态。

可以近似理解成设置全局退出标记，并记录退出原因。

对于存在循环的程序：

```cpp
while (!IsEngineExitRequested())
{
    // 执行程序循环
}
```

当请求退出后，循环就可以正常结束。

## 13.2 FEngineLoop::AppPreExit

```cpp
FEngineLoop::AppPreExit();
```

执行应用程序退出前的相关清理工作。

例如通知相应的退出委托、让部分系统准备关闭等。

## 13.3 UnloadModulesAtShutdown

```cpp
FModuleManager::Get().UnloadModulesAtShutdown();
```

关闭适合在退出阶段关闭的已加载模块。

例如一个自定义模块：

```cpp
class FCombatConfigModule : public IModuleInterface
{
public:

    virtual void StartupModule() override
    {
        // 模块启动

        UE_LOG(
            LogTemp,
            Display,
            TEXT("CombatConfig Startup")
        );
    }

    virtual void ShutdownModule() override
    {
        // 释放模块持有的资源

        UE_LOG(
            LogTemp,
            Display,
            TEXT("CombatConfig Shutdown")
        );
    }
};

IMPLEMENT_MODULE(
    FCombatConfigModule,
    CombatConfig
);
```

退出时，模块管理器会处理模块关闭，通常按照模块启动完成顺序的逆序执行相关关闭逻辑，以维护模块依赖关系。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FModuleManager/UnloadModulesAtShutdown?application_version=5.8\&utm_source=chatgpt.com)

## 13.4 FEngineLoop::AppExit

```cpp
FEngineLoop::AppExit();
```

完成应用程序的相关退出清理。

独立程序应该参考当前版本 BlankProgram 的退出流程，避免重复执行引擎退出逻辑。

尤其对于自己创建的线程、Socket、异步任务，应在相关模块关闭之前完成停止和回收。

---

# 十四、实战案例：开发一个技能配置检查工具

假设我们正在开发一款类似鸣潮的动作游戏。

策划配置了一个技能 JSON 文件。

## 14.1 技能配置文件

`Skill.json`

```json
{
    "SkillID": 1001,
    "SkillName": "HeavyAttack",
    "Damage": 300,
    "Cooldown": 5.0,
    "AttackStart": 0.2,
    "AttackEnd": 0.6,
    "AnimationLength": 1.2
}
```

我们希望独立程序检查以下规则。

| 检查内容 | 规则 |
|---|---|
| 技能 ID | 必须大于 0 |
| 技能伤害 | 不能小于 0 |
| 技能冷却 | 不能小于 0 |
| 攻击开始时间 | 不能小于 0 |
| 攻击结束时间 | 必须大于开始时间 |
| 攻击结束时间 | 不能超过动画长度 |
| 动画长度 | 必须大于 0 |

以上是本示例设定的业务规则，实际项目可以支持负伤害治疗、特殊冷却等其他设计。

## 14.2 添加头文件

```cpp
#include "Misc/FileHelper.h"
#include "Misc/CommandLine.h"
#include "Misc/Parse.h"

#include "Dom/JsonObject.h"
#include "Serialization/JsonReader.h"
#include "Serialization/JsonSerializer.h"
```

## 14.3 实现配置检查逻辑

```cpp
static bool CheckSkillConfig(const FString& FilePath)
{
    FString JsonContent;

    // 第一步，读取文件
    if (!FFileHelper::LoadFileToString(
        JsonContent,
        *FilePath))
    {
        UE_LOG(
            LogCombatTool,
            Error,
            TEXT("文件读取失败: %s"),
            *FilePath
        );

        return false;
    }

    // 第二步，创建JSON读取器
    TSharedRef<TJsonReader<>> Reader =
        TJsonReaderFactory<>::Create(JsonContent);

    TSharedPtr<FJsonObject> JsonObject;

    // 第三步，将JSON字符串解析为对象
    if (!FJsonSerializer::Deserialize(
            Reader,
            JsonObject)
        || !JsonObject.IsValid())
    {
        UE_LOG(
            LogCombatTool,
            Error,
            TEXT("JSON格式错误")
        );

        return false;
    }

    // 第四步，读取技能属性
    double SkillID = 0;
    double Damage = 0;
    double Cooldown = 0;
    double AttackStart = 0;
    double AttackEnd = 0;
    double AnimationLength = 0;

    // 检查字段是否存在且能读取为数值
    if (!JsonObject->TryGetNumberField(
            TEXT("SkillID"), SkillID)
        || !JsonObject->TryGetNumberField(
            TEXT("Damage"), Damage)
        || !JsonObject->TryGetNumberField(
            TEXT("Cooldown"), Cooldown)
        || !JsonObject->TryGetNumberField(
            TEXT("AttackStart"), AttackStart)
        || !JsonObject->TryGetNumberField(
            TEXT("AttackEnd"), AttackEnd)
        || !JsonObject->TryGetNumberField(
            TEXT("AnimationLength"), AnimationLength))
    {
        UE_LOG(
            LogCombatTool,
            Error,
            TEXT("配置字段缺失或类型错误")
        );

        return false;
    }

    // 第五步，检查业务逻辑
    bool bValid = true;

    if (SkillID <= 0)
    {
        UE_LOG(
            LogCombatTool,
            Error,
            TEXT("技能ID必须大于0")
        );

        bValid = false;
    }

    if (Damage < 0)
    {
        UE_LOG(
            LogCombatTool,
            Error,
            TEXT("技能伤害不能小于0")
        );

        bValid = false;
    }

    if (Cooldown < 0)
    {
        UE_LOG(
            LogCombatTool,
            Error,
            TEXT("技能冷却不能小于0")
        );

        bValid = false;
    }

    if (AnimationLength <= 0)
    {
        UE_LOG(
            LogCombatTool,
            Error,
            TEXT("动画长度必须大于0")
        );

        bValid = false;
    }

    if (AttackStart < 0 ||
        AttackEnd <= AttackStart)
    {
        UE_LOG(
            LogCombatTool,
            Error,
            TEXT("攻击判定时间区间错误")
        );

        bValid = false;
    }

    if (AttackEnd > AnimationLength)
    {
        UE_LOG(
            LogCombatTool,
            Error,
            TEXT("攻击结束时间超过动画长度")
        );

        bValid = false;
    }

    return bValid;
}
```

这里使用的文件读取功能来自 Core，JSON 对象和字段解析来自 Json 模块。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/FFileHelper/LoadFileToString?utm_source=chatgpt.com)

## 14.4 修改程序入口

将前面程序入口中的业务代码替换成下面的内容，并保留初始化和退出逻辑。

```cpp
// 获取传入的配置路径
FString ConfigPath;

if (!FParse::Value(
        FCommandLine::Get(),
        TEXT("-Config="),
        ConfigPath))
{
    UE_LOG(
        LogCombatTool,
        Error,
        TEXT("请传入 -Config=配置文件路径")
    );

    return 2;
}

// 执行技能检查
const bool bSuccess =
    CheckSkillConfig(ConfigPath);

if (!bSuccess)
{
    UE_LOG(
        LogCombatTool,
        Error,
        TEXT("技能配置检查失败")
    );

    return 1;
}

UE_LOG(
    LogCombatTool,
    Display,
    TEXT("技能配置检查成功")
);

return 0;
```

---

## 14.5 编译独立程序

在源码引擎根目录中执行：

```bat
GenerateProjectFiles.bat
```

重新生成工程文件后，可以在 Visual Studio 中找到对应的程序目标。

也可以直接调用 UE 的构建脚本。

```bat
Engine\Build\BatchFiles\Build.bat CombatTool Win64 Development
```

默认情况下，生成结果通常位于：

```text
Engine/Binaries/Win64/CombatTool.exe
```

如果 Target.cs 设置了 `ExeBinariesSubFolder`，输出目录会相应变化。

## 14.6 运行程序

```bat
CombatTool.exe -Config="D:\Game\Config\Skill.json" -stdout
```

正确配置的预期输出：

```text
LogCombatTool: Display: 技能配置检查成功
```

假设配置错误：

```json
{
    "SkillID": 1001,
    "Damage": -300,
    "Cooldown": -5,
    "AttackStart": 0.2,
    "AttackEnd": 1.5,
    "AnimationLength": 1.2
}
```

预期输出：

```text
LogCombatTool: Error: 技能伤害不能小于0
LogCombatTool: Error: 技能冷却不能小于0
LogCombatTool: Error: 攻击结束时间超过动画长度
LogCombatTool: Error: 技能配置检查失败
```

## 14.7 为什么要使用 return 0、return 1

因为独立程序经常需要和自动化构建系统配合使用。

本例约定：

| 返回值 | 含义 |
|---|---|
| 0 | 检查成功 |
| 1 | 配置检查失败 |
| 2 | 参数错误 |

例如通过批处理调用：

```bat
@echo off

CombatTool.exe -Config="D:\Game\Config\Skill.json"

if errorlevel 1 (
    echo Config Check Failed
    exit /b 1
)

echo Config Check Success

exit /b 0
```

商业项目中可以将它接入 Jenkins、构建服务器等 CI（持续集成）流程。

```mermaid
flowchart TD
    A["策划提交技能配置"] --> B["CI 自动拉取配置"]
    B --> C["运行 CombatTool.exe"]
    C --> D{"检查是否通过？"}
    D -->|失败| E["输出错误报告"]
    E --> F["阻止后续构建"]
    D -->|成功| G["生成正式配置"]
    G --> H["客户端与服务器构建"]
    H --> I["发布测试版本"]

    style C fill:#3465a4,color:#fff
    style E fill:#b44343,color:#fff
    style G fill:#26866a,color:#fff
```

实际项目还应增加字段类型严格校验、整数范围、技能 ID 重复检查、技能引用关系检查等。

本节代码是基于 UE5 BlankProgram 的教学实现，未在本地 UE 源码环境中实际编译运行，启动相关配置需要与所用引擎版本的模板保持一致。

---

# 十五、独立程序如何使用 Slate 创建窗口

独立程序除了命令行，还可以创建带界面的桌面应用程序。

例如：

- 游戏启动器。
- 服务器管理工具。
- 技能编辑工具。
- 日志分析工具。
- 性能分析工具。
- 配置表编辑工具。

UE 自带的 Unreal Insights 就是非常值得参考的工具程序。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-insights-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

## 15.1 修改 Target.cs

```csharp
// 不使用完整游戏引擎
bCompileAgainstEngine = false;

// 根据 Slate 模块依赖启用对象系统
bCompileAgainstCoreUObject = true;

// 启用窗口和消息处理
bCompileAgainstApplicationCore = true;

// Windows 窗口应用
bIsBuildingConsoleApplication = false;
```

Windows 窗口程序还需要对应的窗口程序入口。也可以在学习阶段保留控制台入口，同时创建 Slate 窗口方便查看日志。

## 15.2 修改 Build.cs

```csharp
PrivateDependencyModuleNames.AddRange(
    new string[]
    {
        "Core",
        "CoreUObject",
        "Projects",
        "ApplicationCore",
        "Slate",
        "SlateCore",
        "StandaloneRenderer"
    }
);
```

## 15.3 创建 Slate 窗口

下面展示核心逻辑，省略平台入口、反射注册以及部分初始化代码。

```cpp
#include "StandaloneRenderer.h"

#include "Framework/Application/SlateApplication.h"

#include "Widgets/SWindow.h"
#include "Widgets/Input/SButton.h"
#include "Widgets/Text/STextBlock.h"
```

```cpp
// 初始化独立 Slate 应用程序
FSlateApplication::InitializeAsStandaloneApplication(
    GetStandardStandaloneRenderer()
);

// 创建窗口
TSharedRef<SWindow> MainWindow =
    SNew(SWindow)

    // 窗口标题
    .Title(FText::FromString(TEXT("战斗配置工具")))

    // 窗口尺寸
    .ClientSize(FVector2D(800, 600))

    [
        // 创建按钮
        SNew(SButton)

        .Text(FText::FromString(TEXT("检查技能配置")))

        .OnClicked_Lambda([]()
        {
            UE_LOG(
                LogTemp,
                Display,
                TEXT("开始检查技能配置")
            );

            return FReply::Handled();
        })
    ];

// 将窗口添加至应用程序
FSlateApplication::Get().AddWindow(MainWindow);
```

`FSlateApplication` 专门提供了 `InitializeAsStandaloneApplication` 接口，用于建立独立 Slate 应用。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Slate/FSlateApplication/InitializeAsStandaloneApplicatio-?utm_source=chatgpt.com)

---

## 15.4 为什么 Slate 独立程序需要主循环

假如创建窗口后直接：

```cpp
return 0;
```

程序就结束了，窗口自然也无法继续显示。

因此需要一个循环来持续处理：

- 鼠标移动。
- 鼠标点击。
- 键盘输入。
- 窗口移动。
- 窗口关闭。
- UI 更新与绘制。

核心代码示意：

```cpp
while (!IsEngineExitRequested())
{
    // 处理操作系统窗口消息
    FPlatformApplicationMisc::PumpMessages(true);

    // 更新 Slate 控件及界面绘制
    FSlateApplication::Get().Tick();

    // 简单避免空循环持续占满CPU
    FPlatformProcess::Sleep(0.01f);
}

// 关闭 Slate 应用程序
FSlateApplication::Shutdown();
```

还需要将主窗口关闭行为关联到退出请求，并按程序需求处理任务队列、计时和其他模块更新。

```cpp
MainWindow->SetOnWindowClosed(
    FOnWindowClosed::CreateLambda(
        [](const TSharedRef<SWindow>& Window)
        {
            RequestEngineExit(
                TEXT("Main Window Closed")
            );
        }
    )
);
```

循环过程如下。

```mermaid
flowchart TD
    A["初始化基础环境"] --> B["初始化 Slate"]
    B --> C["创建 SWindow"]
    C --> D["处理系统窗口消息"]
    D --> E["处理鼠标与键盘输入"]
    E --> F["Slate Tick"]
    F --> G["更新布局并绘制UI"]
    G --> H{"窗口已关闭？"}
    H -->|否| D
    H -->|是| I["关闭 Slate"]
    I --> J["程序退出"]

    style B fill:#3465a4,color:#fff
    style F fill:#26866a,color:#fff
    style I fill:#b44343,color:#fff
```

## 15.5 为什么可以使用 Slate，却没有 UWorld

因为 Slate 是相对底层的 C++ UI 框架，可以独立于游戏世界运行。

```cpp
SWindow
SButton
STextBlock
SVerticalBox
SHorizontalBox
SListView
```

这些控件主要通过普通 C++ 对象和共享指针管理。

```cpp
TSharedPtr<SButton> Button;
```

而 UMG 的控件：

```cpp
UUserWidget
UButton
UTextBlock
```

建立在 UObject 和更上层的引擎体系上，通常需要更多运行环境支持。

| 对比项 | Slate | UMG |
|---|---|---|
| 基础对象 | SWidget | UObject 派生对象 |
| 内存管理 | 共享指针为主 | UObject GC |
| UI 编写方式 | C++ | 蓝图、C++ |
| 对游戏框架的依赖 | 相对较少 | 相对较多 |
| 轻量独立工具 | 非常适合 | 通常不优先 |
| 游戏 HUD | 可以 | 常用 |
| 编辑器工具 | 常用 | 部分场景使用 |

---

# 十六、独立程序如何使用 UObject 和 GC

这是相对深入、也很容易出错的部分。

## 16.1 开启 CoreUObject

Target.cs：

```csharp
bCompileAgainstEngine = false;

bCompileAgainstCoreUObject = true;
```

Build.cs：

```csharp
PrivateDependencyModuleNames.Add("CoreUObject");
```

这样目标可以支持 UObject 系统，同时继续裁剪完整的游戏 Engine 模块。

## 16.2 定义 UObject 类型

```cpp
#pragma once

#include "CoreMinimal.h"
#include "UObject/Object.h"

#include "SkillData.generated.h"

UCLASS()
class USkillData : public UObject
{
    GENERATED_BODY()

public:

    UPROPERTY()
    int32 SkillID = 1001;

    UPROPERTY()
    float Damage = 100.f;
};
```

在反射系统正确初始化后，可以创建对象。

```cpp
USkillData* SkillData =
    NewObject<USkillData>();

SkillData->Damage = 500.f;
```

## 16.3 反射类型注册

某些独立程序启动方式中，在 `PreInit` 后还需要处理新加载的反射对象。

```cpp
// 处理已加载模块中注册的反射类型
ProcessNewlyLoadedUObjects();

// 使后续加载模块时能够处理新注册类型
FModuleManager::Get()
    .StartProcessingNewlyLoadedObjects();
```

是否需要显式执行这些操作，应参考当前版本使用 CoreUObject 的 Program 示例，避免与现有引擎初始化流程重复。

## 16.4 独立程序中的 UObject 会自动 GC 吗

这里要特别注意。

普通游戏中，引擎会在运行过程中根据配置和状态调度垃圾回收。

但是独立程序如果只有自己编写的循环：

```cpp
while (!IsEngineExitRequested())
{
    DoSomething();
}
```

就不能假设游戏引擎会自动替你周期性地执行 GC。

例如：

```cpp
while (!IsEngineExitRequested())
{
    USkillData* Data =
        NewObject<USkillData>();

    // 处理完成后，不再使用 Data
}
```

如果没有相应的垃圾回收调度，可能导致大量 UObject 长时间未被回收。

可以在适当的安全阶段主动执行：

```cpp
CollectGarbage(RF_NoFlags);
```

如果对象需要跨越 GC 存活，可以使用：

```cpp
TStrongObjectPtr<USkillData> SkillData(
    NewObject<USkillData>()
);
```

或者显式管理 Root 引用：

```cpp
USkillData* Data =
    NewObject<USkillData>();

// 阻止对象被GC回收
Data->AddToRoot();

// 执行业务逻辑

// 允许对象后续被GC回收
Data->RemoveFromRoot();
```

对于单纯的配置处理工具，我更推荐使用：

```cpp
struct FSkillData
{
    int32 SkillID;

    float Damage;

    float Cooldown;
};
```

配合：

```cpp
TArray<FSkillData>
TMap<int32, FSkillData>
```

能够避免引入不必要的对象系统、反射注册和 GC 生命周期管理。

---

# 十七、独立程序没有游戏 Tick，定时器和异步任务怎么办

## 17.1 自己实现 Tick

```cpp
double LastTime = FPlatformTime::Seconds();

while (!IsEngineExitRequested())
{
    const double CurrentTime =
        FPlatformTime::Seconds();

    // 计算时间间隔
    const double DeltaTime =
        CurrentTime - LastTime;

    LastTime = CurrentTime;

    // 执行自定义更新
    Update(DeltaTime);

    // 短暂休眠
    FPlatformProcess::Sleep(0.001f);
}
```

这里的 Tick 是自己控制的。

没有 Actor 的：

```cpp
Tick(float DeltaSeconds);
```

也没有：

```cpp
UWorld::Tick();
```

---

## 17.2 使用 FTSTicker

UE 的 Core 模块提供了 Ticker（周期回调）机制。

```cpp
#include "Containers/Ticker.h"
```

注册一个每秒执行一次的任务：

```cpp
FTSTicker::GetCoreTicker().AddTicker(
    FTickerDelegate::CreateLambda(
        [](float DeltaTime)
        {
            UE_LOG(
                LogTemp,
                Display,
                TEXT("每秒执行一次")
            );

            // 返回true，继续执行
            return true;
        }
    ),

    // 间隔1秒
    1.0f
);
```

在自己的主循环中驱动：

```cpp
FTSTicker::GetCoreTicker().Tick(
    static_cast<float>(DeltaTime)
);
```

### 和 TimerManager 的区别

| 对比项 | FTSTicker | FTimerManager |
|---|---|---|
| 所属模块 | Core | Engine |
| 常见使用场景 | 工具、基础系统 | 游戏逻辑 |
| 是否必须依赖 UWorld | 否 | 常通过 World 或 GameInstance 获取 |
| 轻量独立程序 | 适合 | 需要更多引擎支持 |
| 回调方式 | 返回 bool 决定是否继续 | 定时器委托及句柄 |

---

## 17.3 使用多线程

独立程序同样可以利用 UE 的多线程能力。

例如，我们需要检查一万个技能配置文件。

```cpp
#include "Async/ParallelFor.h"
```

```cpp
TArray<FString> ConfigFiles;

// 收集文件
IFileManager::Get().FindFilesRecursive(
    ConfigFiles,
    TEXT("D:/Game/Config"),
    TEXT("*.json"),
    true,
    false
);

// 每一个文件对应一个独立的结果位置
TArray<uint8> Results;

Results.SetNumZeroed(ConfigFiles.Num());

// 并行检查
ParallelFor(
    ConfigFiles.Num(),
    [&](int32 Index)
    {
        const bool bSuccess =
            CheckSkillConfig(ConfigFiles[Index]);

        Results[Index] = bSuccess ? 1 : 0;
    }
);

// ParallelFor 返回后汇总结果
int32 FailedCount = 0;

for (uint8 Result : Results)
{
    if (Result == 0)
    {
        ++FailedCount;
    }
}

UE_LOG(
    LogTemp,
    Display,
    TEXT("失败数量: %d"),
    FailedCount
);
```

```mermaid
flowchart TD
    A["10000个技能配置"] --> B["ParallelFor"]
    B --> C["工作线程1"]
    B --> D["工作线程2"]
    B --> E["工作线程3"]
    B --> F["工作线程N"]
    C --> G["写入各自的结果位置"]
    D --> G
    E --> G
    F --> G
    G --> H["主线程汇总检查结果"]

    style B fill:#3465a4,color:#fff
    style H fill:#26866a,color:#fff
```

这里使用提前分配空间的 `TArray<uint8>`，每个任务只写自己的位置。

不能让多个线程在没有同步机制的情况下执行：

```cpp
// 多线程下存在竞争风险
Results.Add(Result);
```

因为 `Add` 可能修改数组长度并触发内存重新分配。

另外，大量文件读取可能受磁盘 IO 限制，实际项目需要测试适合的并发度。

---

# 十八、独立程序能不能直接加载游戏资源

例如：

```cpp
UAnimMontage* Montage =
    LoadObject<UAnimMontage>(
        nullptr,
        TEXT("/Game/Animation/AM_Attack.AM_Attack")
    );
```

答案是需要相应的引擎模块和资源加载环境。

单纯的 BlankProgram 默认无法完成这种操作。

因为它涉及：

- UObject 系统。
- Engine 模块。
- 动画资源对应的类型及其依赖模块。
- Package 加载。
- 资源文件路径挂载。
- 项目及插件加载环境。
- Cooked 或 Uncooked 资源格式。
- 部分资源所需的渲染和编辑器环境。

例如你只是想检查：

```json
{
    "Animation": "/Game/Animation/AM_Attack"
}
```

字符串格式是否合法，轻量 Program 就可以完成。

但如果你想检查：

- 动画资源是否真实存在。
- Montage 实际长度是多少。
- Montage 中有没有对应的 Notify。
- 攻击判定窗口是否超过动画长度。
- 动画使用的 Skeleton 是否符合角色要求。

这时一般更推荐使用 **Commandlet（命令行任务）**。

---

# 十九、Program 和 Commandlet 的区别

这是 UE 工具开发中非常重要的一个面试问题。

## 19.1 什么是 Commandlet

Commandlet 是 UE 提供的一种命令行任务机制。

它通常继承：

```cpp
UCommandlet
```

例如：

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Commandlets/Commandlet.h"

#include "SkillCheckCommandlet.generated.h"

UCLASS()
class USkillCheckCommandlet : public UCommandlet
{
    GENERATED_BODY()

public:

    USkillCheckCommandlet();

    virtual int32 Main(
        const FString& Params
    ) override;
};
```

实现：

```cpp
#include "SkillCheckCommandlet.h"
#include "Animation/AnimMontage.h"

USkillCheckCommandlet::USkillCheckCommandlet()
{
    IsClient = false;

    IsServer = false;

    IsEditor = true;

    LogToConsole = true;
}

int32 USkillCheckCommandlet::Main(
    const FString& Params)
{
    UAnimMontage* Montage =
        LoadObject<UAnimMontage>(
            nullptr,
            TEXT("/Game/Animation/AM_Attack.AM_Attack")
        );

    if (!Montage)
    {
        UE_LOG(
            LogTemp,
            Error,
            TEXT("动画资源不存在")
        );

        return 1;
    }

    UE_LOG(
        LogTemp,
        Display,
        TEXT("动画长度: %f"),
        Montage->GetPlayLength()
    );

    return 0;
}
```

运行：

```bat
UnrealEditor-Cmd.exe "D:\Game\MyGame.uproject" -run=SkillCheck -unattended -nop4
```

UE 官方的数据验证功能也支持通过 Commandlet 来执行：

```bat
UnrealEditor-Cmd.exe MyGame.uproject -run=DataValidation
```

这类机制非常适合自动化资产检查。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UCommandlet?utm_source=chatgpt.com)

---

## 19.2 两者启动流程区别

```mermaid
flowchart TD
    subgraph A["Program 独立程序"]
        A1["CombatTool.exe"] --> A2["自定义 main"]
        A2 --> A3["初始化所需基础系统"]
        A3 --> A4["检查外部配置"]
        A4 --> A5["退出程序"]
    end

    subgraph B["Commandlet 命令行任务"]
        B1["UnrealEditor-Cmd.exe"] --> B2["初始化引擎及项目环境"]
        B2 --> B3["查找对应 Commandlet 类"]
        B3 --> B4["调用 Main"]
        B4 --> B5["检查游戏资产"]
        B5 --> B6["退出程序"]
    end

    style A1 fill:#3465a4,color:#fff
    style B1 fill:#3465a4,color:#fff
    style A4 fill:#26866a,color:#fff
    style B5 fill:#26866a,color:#fff
```

## 19.3 对比总结

| 对比项 | Program | Commandlet |
|---|---|---|
| 是否拥有自己的 EXE | 通常有 | 通常复用 UnrealEditor-Cmd |
| 是否需要继承 UObject | 不需要 | 需要 |
| 入口 | main / WinMain | UCommandlet::Main |
| 引擎初始化 | 自己控制 | 引擎负责 |
| 启动速度 | 轻量配置下较快 | 通常较慢 |
| 内存占用 | 可以很低 | 通常较高 |
| 访问游戏资源 | 需要额外配置 | 相对方便 |
| 访问编辑器功能 | 需要额外配置 | 编辑器环境下方便 |
| 自定义 UI | 适合 | 通常不用于交互界面 |
| 外部 JSON 检查 | 非常适合 | 可以 |
| UAsset 检查 | 配置复杂 | 非常适合 |
| 资源批量修改 | 配置复杂 | 非常适合 |

### 商业项目中的选择

| 开发需求 | 推荐方案 |
|---|---|
| 检查 Excel 导出的 JSON | Program |
| 技能配置格式转换 | Program |
| 客户端资源下载器 | Program |
| 游戏启动器 | Program + Slate |
| 独立日志分析工具 | Program + Slate |
| 检查动画 Notify | Commandlet |
| 检查材质引用 | Commandlet |
| 批量修改蓝图资产 | Commandlet / 编辑器插件 |
| 检查贴图尺寸 | Commandlet |
| 在编辑器中预览技能 | 编辑器插件 |
| 在游戏中模拟战斗 | Game / 专门测试环境 |

---

# 二十、Program、插件、Subsystem、Commandlet 的区别

结合之前讲过的 UE 插件和 Subsystem，可以把这些概念放在一起理解。

| 特性 | Program | Plugin | Subsystem | Commandlet |
|---|---|---|---|---|
| 中文 | 独立程序 | 插件 | 子系统 | 命令行任务 |
| 本质 | 构建目标 | 功能组织与扩展单元 | 自动管理生命周期的服务对象 | 命令行任务类 |
| 独立 EXE | 通常有 | 本身没有 | 没有 | 通常没有 |
| 自己控制入口 | 可以 | 由宿主加载模块 | 由宿主管理 | 实现 Main |
| 是否必须 UObject | 否 | 否 | 是 | 是 |
| 生命周期 | 自己管理 | 模块和宿主管理 | 引擎自动管理 | 一次任务 |
| 典型场景 | 外部工具 | 功能扩展 | 游戏系统管理 | 资产批处理 |

这些机制还可以相互配合使用。

例如：

```mermaid
flowchart TD
    A["CombatCore 公共战斗逻辑模块"] --> B["Game 游戏"]
    A --> C["CombatTool 独立程序"]
    A --> D["Editor Plugin 编辑器插件"]
    A --> E["Commandlet 自动检查任务"]
    B --> F["战斗 Subsystem"]
    C --> G["外部配置检查"]
    D --> H["技能编辑器"]
    E --> I["动画资产检查"]

    style A fill:#b97920,color:#fff
    style B fill:#3465a4,color:#fff
    style C fill:#3465a4,color:#fff
    style D fill:#3465a4,color:#fff
    style E fill:#3465a4,color:#fff
```

这样能够让不同的程序复用相同的业务逻辑。

---

# 二十一、商业动作游戏中如何设计独立工具架构

以一款大型动作游戏为例，可以将战斗系统拆分成以下几个模块。

## 21.1 模块划分

| 模块 | 职责 | 主要依赖 |
|---|---|---|
| CombatCore | 伤害公式、数值运算、基础数据结构 | Core |
| CombatConfig | 配置读取、解析 | Core、Json |
| CombatValidation | 配置检查规则 | CombatCore、CombatConfig |
| CombatRuntime | Actor、GAS、战斗执行 | Engine、GameplayAbilities |
| CombatEditor | 技能编辑器、资源检查 | UnrealEd、Slate |
| CombatTool | 独立程序入口 | CombatValidation |

## 21.2 模块架构图

```mermaid
flowchart TD
    A["CombatTool.exe"] --> D["CombatValidation"]
    B["UE 编辑器"] --> E["CombatEditor"]
    C["游戏客户端"] --> F["CombatRuntime"]

    E --> D
    F --> G["CombatConfig"]
    D --> G
    D --> H["CombatCore"]
    F --> H

    G --> I["Json"]
    H --> J["Core"]
    I --> J

    E --> K["UnrealEd"]
    F --> L["Engine / GAS"]

    style A fill:#3465a4,color:#fff
    style B fill:#3465a4,color:#fff
    style C fill:#3465a4,color:#fff
    style H fill:#26866a,color:#fff
    style G fill:#26866a,color:#fff
    style J fill:#b97920,color:#fff
```

这里最重要的设计是：

**将可以脱离游戏世界运行的战斗算法，从 Actor、GAS 和 Engine 依赖中抽离出来。**

例如，下面这种写法会让伤害计算高度依赖游戏对象。

```cpp
float CalculateDamage(
    ACharacter* Attacker,
    ACharacter* Target)
{
    // 获取角色属性

    // 获取GAS组件

    // 获取Buff

    // 计算伤害

    return 0.f;
}
```

独立程序很难直接复用。

可以将计算输入抽象出来。

```cpp
struct FDamageInput
{
    // 攻击力
    float Attack = 0.f;

    // 防御力
    float Defense = 0.f;

    // 技能倍率
    float SkillRate = 1.f;

    // 暴击伤害倍率
    float CritMultiplier = 1.5f;

    // 是否暴击
    bool bCritical = false;
};
```

然后实现纯计算逻辑。

```cpp
class FDamageCalculator
{
public:

    static float Calculate(
        const FDamageInput& Input)
    {
        // 基础伤害
        float Damage =
            Input.Attack * Input.SkillRate;

        // 防御减伤，示例公式
        Damage *=
            100.f /
            (100.f + FMath::Max(
                Input.Defense,
                0.f
            ));

        // 暴击计算
        if (Input.bCritical)
        {
            Damage *= Input.CritMultiplier;
        }

        return FMath::Max(Damage, 0.f);
    }
};
```

这样可以实现：

- 游戏客户端调用同一套伤害公式。
- 服务器调用同一套伤害公式。
- 独立程序批量测试伤害。
- 自动化测试验证数值结果。
- 策划工具预览技能伤害。
- 平衡性分析工具进行大量模拟。

游戏中的 GAS 负责收集属性、状态标签以及其他战斗上下文，再将数据交给统一的计算模块。

这种设计对于大型商业项目的代码复用、自动化测试和维护非常有价值。

---

# 二十二、独立程序和游戏进程如何通信

独立程序拥有自己的进程地址空间。

例如：

```text
MyGame.exe

CombatTool.exe
```

即使它们使用了完全相同的 C++ 类，也不能直接共享普通全局变量或对象指针。

```cpp
// 游戏进程中的全局变量
int32 GPlayerHP = 100;
```

在独立程序中直接读取同名变量，只能访问独立程序自己的那份数据。

如果需要通信，就需要 IPC（Inter-Process Communication，进程间通信）。

| 通信方式 | 特点 | 使用场景 |
|---|---|---|
| 文件 | 简单、容易调试 | 配置导入导出 |
| TCP | 可靠、有序 | GM 工具、远程调试 |
| UDP | 延迟低、允许丢包 | 实时性能数据 |
| HTTP | 接口清晰 | 管理工具、后台服务 |
| 命名管道 | 适合本机进程通信 | 本地工具控制 |
| 共享内存 | 数据传递开销低 | 大量实时数据 |
| 命令行参数 | 启动时传递数据 | 自动化构建 |

例如开发一个战斗调试工具。

```mermaid
sequenceDiagram
    participant T as 战斗调试工具
    participant G as 游戏客户端
    participant C as 战斗系统

    T->>G: TCP连接
    G-->>T: 返回连接结果
    T->>G: 请求当前角色属性
    G->>C: 获取属性数据
    C-->>G: HP、攻击力、防御力
    G-->>T: 返回序列化数据
    T->>T: 更新Slate界面
    T->>G: 请求释放测试技能
    G->>C: 校验并执行技能
    C-->>G: 返回执行结果
    G-->>T: 返回技能结果
```

这种外部调试接口应限制在受控开发环境中，并做好权限控制，避免在正式发布版本中暴露调试能力。

---

# 二十三、独立程序和 Standalone Game 有什么区别

UE 编辑器中还有一个很容易混淆的选项。

**Standalone Game（独立运行游戏）**

它和本文讲的 Program 属于不同的概念。

Standalone Game 是编辑器提供的一种游戏测试运行方式，会在独立进程中运行游戏预览。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/ineditor-testing-play-and-simulate-in-unreal-engine?utm_source=chatgpt.com)

例如：

```bat
UnrealEditor.exe MyGame.uproject -game -log
```

`-game` 可以让编辑器可执行程序以游戏客户端方式运行。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/commandline-arguments-in-unreal-engine?lang=es-MX\&utm_source=chatgpt.com)

| 对比项 | Standalone Game | Standalone Program |
|---|---|---|
| 中文 | 独立运行游戏 | 独立工具程序 |
| 用途 | 测试游戏 | 开发独立应用 |
| 是否运行游戏框架 | 是 | 可选 |
| 是否创建 World | 是 | 默认没有 |
| 是否有 GameInstance | 是 | 默认没有 |
| 是否有 Actor | 是 | 默认没有 |
| 是否有 BeginPlay | 是 | 默认没有 |
| 是否需要自己写 main | 否 | 通常需要 |
| 是否属于 TargetType.Program | 否 | 是 |

另外，Standalone Game 也不能完全代替打包后的 Shipping 游戏测试，因为资源加载方式、编译宏和运行环境都可能存在差异。

---

# 二十四、高频面试题及答案

## 1. UE5 的独立程序是什么？

独立程序是 UE 使用 `TargetType.Program` 构建的一种独立应用程序。

它可以根据需求选择 Core、CoreUObject、Engine、Slate 等模块，并自行控制程序入口、初始化、主循环和退出流程。

典型应用包括 UnrealPak、ShaderCompileWorker、Unreal Insights 和各种业务工具。

---

## 2. 独立程序为什么可以不启动完整的 UE 引擎？

因为 UE 采用模块化架构，并通过 UBT 构建规则和条件编译机制控制功能依赖。

例如：

```csharp
bCompileAgainstEngine = false;

bCompileAgainstCoreUObject = false;
```

可以裁剪大量游戏引擎代码。

同时通过 Build.cs 只引入需要的模块，即可使用 UE 的基础容器、文件系统、日志、线程等功能。

---

## 3. 独立程序为什么需要调用 GEngineLoop.PreInit？

为了初始化程序运行所需的 UE 基础环境，例如命令行、日志、文件系统、配置系统、模块管理和相关任务系统。

简单程序通常调用 `PreInit` 后就可以执行业务逻辑，不需要进入完整游戏循环。

---

## 4. GEngineLoop 和 GEngine 有什么区别？

这个问题非常值得记住。

| 对比项 | GEngineLoop | GEngine |
|---|---|---|
| 类型 | FEngineLoop | UEngine* |
| 是否 UObject | 否 | 指向 UObject 派生对象 |
| 主要职责 | 管理引擎启动、循环和退出 | 提供引擎级运行功能 |
| 所属层次 | Launch 启动框架 | Engine 引擎体系 |
| 独立程序中是否可以存在 | 可以 | 取决于编译与初始化配置 |

一个不依赖 Engine 的独立程序可以使用：

```cpp
GEngineLoop.PreInit(...);
```

但不能据此认为下面的代码也能使用：

```cpp
GEngine->AddOnScreenDebugMessage(...);
```

---

## 5. 独立程序可以使用 UObject 吗？

可以。

需要满足以下条件：

- Target.cs 开启 CoreUObject 支持。
- Build.cs 添加 CoreUObject 依赖。
- 完成 UHT 反射代码生成。
- 正确初始化对象与反射系统。
- 根据程序生命周期处理 GC。

但是只有 CoreUObject 依然不能直接使用 Actor 和 World。

---

## 6. 独立程序中可以使用蓝图吗？

理论上可以通过引入相应引擎模块和运行环境实现部分蓝图相关功能。

完整蓝图资源加载与执行通常涉及 Engine、资源加载、反射、蓝图生成类及其依赖。

如果需求是批量查看蓝图、分析蓝图依赖、修改蓝图资产，优先考虑 Commandlet 或编辑器插件。

---

## 7. 独立程序可以使用多线程吗？

可以。

UE 的 Core 模块提供了大量多线程相关功能。

例如：

```cpp
FRunnable

FRunnableThread

Async

ParallelFor

FCriticalSection

FEvent

TAtomic
```

使用前需要保证对应任务系统已经初始化，退出前需要正确停止线程和回收异步任务。

---

## 8. 为什么独立程序通常使用 Slate 开发界面？

Slate 可以在不创建游戏世界的情况下支持独立窗口、输入、布局和控件绘制。

配合 ApplicationCore、SlateCore、Slate、StandaloneRenderer 等模块，就可以构建桌面应用程序。

UMG 对 UObject 和游戏引擎体系的依赖更深。

---

## 9. 如何降低独立程序的启动时间和内存占用？

主要从模块依赖和初始化流程入手。

- 关闭不需要的 Engine 支持。
- 关闭不需要的 CoreUObject 支持。
- 关闭不需要的 ApplicationCore 支持。
- 减少不必要的第三方库。
- 避免无用的插件和模块加载。
- 必要时关闭 ICU 等功能。
- 避免初始化不需要的渲染系统。
- 对大型数据采用按需加载。
- 检查模块是否间接引入 Engine。

尤其要注意模块的传递依赖。

例如：

```mermaid
flowchart LR
    A["CombatTool"] --> B["CombatConfig"]
    B --> C["CombatRuntime"]
    C --> D["Engine"]
    D --> E["更多依赖"]
    
    style D fill:#b44343,color:#fff
    style E fill:#b44343,color:#fff
```

即使 `CombatTool.Build.cs` 没直接添加 Engine，仍然可能通过其他模块间接引入 Engine，甚至与目标的裁剪设置产生冲突。

---

## 10. 为什么不直接使用普通 C++ 或 Python 开发工具？

取决于工具需要复用哪些能力。

| 方案 | 优势 |
|---|---|
| 普通 C++ | 依赖少、运行效率高、部署灵活 |
| Python | 开发快、自动化方便、数据处理生态丰富 |
| UE Program | 可以复用 UE 模块和游戏项目的 C++ 逻辑 |
| UE Commandlet | 适合处理 UE 原生资源 |
| Editor Plugin | 适合编辑器内交互式工具 |

如果需要复用项目中的伤害公式、序列化规则、UE 类型、网络协议、配置解析等代码，UE Program 具有明显优势。

---

# 二十五、总结

UE5 独立程序有四个最重要的核心知识点。

| 核心知识点 | 作用 |
|---|---|
| Target.cs | 决定整个程序如何构建以及支持哪些引擎能力 |
| Build.cs | 决定模块依赖关系和编译链接需求 |
| main 入口 | 自己控制程序的生命周期 |
| GEngineLoop.PreInit | 初始化所需的 UE 基础运行环境 |

整个架构可以总结为：

```mermaid
flowchart TD
    A["UE5 独立程序"] --> B["Target.cs"]
    A --> C["Build.cs"]
    A --> D["C++ 程序入口"]

    B --> E["Program 类型"]
    B --> F["引擎能力裁剪"]

    C --> G["Core"]
    C --> H["按需添加其他模块"]

    D --> I["GEngineLoop.PreInit"]
    I --> J{"程序用途"}

    J --> K["命令行工具"]
    J --> L["Slate 桌面应用"]
    J --> M["后台服务程序"]

    K --> N["执行业务后退出"]
    L --> O["窗口消息循环"]
    M --> P["自定义工作循环"]

    O --> Q["退出清理"]
    P --> Q
    N --> Q

    style A fill:#3465a4,color:#fff
    style I fill:#b97920,color:#fff
    style K fill:#26866a,color:#fff
    style L fill:#26866a,color:#fff
    style M fill:#26866a,color:#fff
```

对于 UE 游戏客户端中高级岗位，我建议重点掌握以下六个方面：

1. **Target.cs 和 Build.cs 的区别及 UBT 构建原理。**
2. **Monolithic 和 Modular 链接模式及 `_API` 宏原理。**
3. **Core、CoreUObject、Engine 三者的关系。**
4. **GEngineLoop 的 PreInit、Init、Tick、Exit 生命周期。**
5. **Program、Commandlet、Editor Plugin 的使用场景。**
6. **如何将战斗核心算法抽离成能够被游戏和独立工具共同复用的模块。**

其中最后一点对于大型商业动作游戏尤其重要，它直接体现了开发者的模块化设计、代码解耦和工程架构能力。
