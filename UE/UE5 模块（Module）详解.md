# UE5 模块（Module）详解

在 UE5 中，**模块（Module）是组织 C++ 代码、管理编译依赖、控制代码可见性以及管理代码加载与卸载的基本单位。**

UE5 引擎本身就是由大量模块组成的，大型商业游戏项目通常也会采用模块化架构。

例如，一个类似《鸣潮》的开放世界动作游戏，可以将代码拆分为战斗模块、角色模块、任务模块、UI 模块、网络模块、编辑器工具模块等。

理解 UE5 模块，对于以下几个方面非常重要。

- UE5 引擎源码阅读
- C++ 编译与链接
- 插件开发
- 大型游戏架构设计
- 编译速度优化
- 代码解耦与复用
- 游戏打包与跨平台开发

下面从基础概念一直讲到模块底层源码和商业项目实践。

---

# 一、什么是模块（Module）

## 1.1 UE5 引擎的模块化架构

我们平时使用的 UE5 类，其实分布在不同的模块中。

例如：

```cpp
FString
TArray
UObject
AActor
ACharacter
UUserWidget
UGameplayAbility
```

它们分别属于不同的模块。

| 模块名称 | 中文含义 | 主要类及功能 |
|---|---|---|
| Core | 核心基础模块 | FString、TArray、FName、FMath |
| CoreUObject | 对象系统模块 | UObject、UClass、反射、GC |
| Engine | 引擎核心模块 | AActor、APawn、ACharacter、UWorld |
| InputCore | 输入基础模块 | FKey、EKeys |
| EnhancedInput | 增强输入模块 | UInputAction、UInputMappingContext |
| UMG | UI 模块 | UUserWidget、UButton |
| Slate | 底层 UI 模块 | SButton、SWindow |
| SlateCore | Slate 基础模块 | SWidget、FGeometry |
| GameplayAbilities | 技能系统模块 | UGameplayAbility、ASC、GameplayEffect |
| GameplayTags | 游戏标签模块 | FGameplayTag、FGameplayTagContainer |
| GameplayTasks | 游戏任务模块 | UGameplayTask |
| AIModule | AI 模块 | AAIController、行为树 |
| NavigationSystem | 导航模块 | UNavigationSystemV1 |
| Niagara | 特效模块 | UNiagaraSystem、UNiagaraComponent |
| PhysicsCore | 物理基础模块 | 物理基础类型及接口 |
| RenderCore | 渲染核心模块 | 渲染资源、渲染命令等 |
| RHI | 渲染硬件接口模块 | GPU 资源与图形 API 抽象 |
| UnrealEd | 编辑器模块 | 编辑器功能、资产编辑工具 |

这些模块之间存在依赖关系。

```mermaid
flowchart BT
    Core["Core<br/>基础容器、数学、内存"]
    UObject["CoreUObject<br/>对象、反射、GC"]
    Engine["Engine<br/>Actor、World、组件"]
    GAS["GameplayAbilities<br/>技能系统"]
    UI["UMG<br/>UI 系统"]
    AI["AIModule<br/>AI 系统"]
    Game["游戏业务模块"]

    UObject --> Core
    Engine --> UObject
    Engine --> Core
    GAS --> Engine
    UI --> Engine
    AI --> Engine
    Game --> GAS
    Game --> UI
    Game --> AI
```

图中箭头表示上层模块依赖下层模块，省略了其他实际依赖关系。

例如 `ACharacter` 需要使用 `UObject` 的反射系统，同时还需要使用 `Core` 模块的数学库、容器和字符串。

这就构成了模块之间的依赖关系。

---

## 1.2 模块解决了什么问题

假设我们正在开发一个大型动作游戏，有以下代码。

```cpp
APlayerCharacter
ABossCharacter
UCombatComponent
USkillComponent
UInventoryComponent
UQuestSystem
UShopSystem
UWeaponSystem
UDamageSystem
UCombatEditor
```

如果全部放在一个模块中，随着项目规模扩大，可能出现以下问题。

- 战斗系统与 UI 系统互相依赖。
- 编辑器代码被引入游戏运行时。
- 公共头文件修改导致大量代码重新编译。
- 不同业务系统难以独立复用。
- 客户端与服务器代码难以分离。
- 第三方 SDK 难以进行平台隔离。

我们可以将其拆分为多个模块。

```mermaid
flowchart TD
    Game["MyGame<br/>游戏主模块"]

    Game --> Combat["Combat<br/>战斗模块"]
    Game --> Character["CharacterSystem<br/>角色模块"]
    Game --> UI["GameUI<br/>界面模块"]
    Game --> Quest["Quest<br/>任务模块"]

    Combat --> Common["GameCore<br/>公共基础模块"]
    Character --> Common
    UI --> Common
    Quest --> Common

    Editor["CombatEditor<br/>战斗编辑器模块"] --> Combat
    Combat --> GAS["GameplayAbilities<br/>GAS 模块"]
```

这样可以明确每个系统允许使用哪些代码。

**模块最大的价值之一，就是将架构上的依赖关系落实到编译系统中。**

只要依赖配置合理，就可以在编译阶段发现很多不合理的代码耦合。

---

# 二、UE5 模块的目录结构

假设我们使用 UE5 创建了一个名为 `MyGame` 的 C++ 项目，并且新增了一个 `Combat` 战斗模块。

项目结构如下。

```text
MyGame/
├── Binaries/
├── Config/
├── Content/
├── Intermediate/
├── Plugins/
├── Source/
│   ├── MyGame/
│   │   ├── Public/
│   │   ├── Private/
│   │   ├── MyGame.Build.cs
│   │   ├── MyGame.cpp
│   │   └── MyGame.h
│   │
│   ├── Combat/
│   │   ├── Public/
│   │   │   ├── CombatComponent.h
│   │   │   └── CombatTypes.h
│   │   ├── Private/
│   │   │   ├── CombatComponent.cpp
│   │   │   ├── CombatModule.cpp
│   │   │   └── DamageCalculator.h
│   │   └── Combat.Build.cs
│   │
│   ├── MyGame.Target.cs
│   └── MyGameEditor.Target.cs
│
└── MyGame.uproject
```

重点关注以下文件和目录。

| 文件或目录 | 作用 |
|---|---|
| `Public/` | 对其他模块公开的头文件 |
| `Private/` | 模块内部头文件和实现文件 |
| `Combat.Build.cs` | 战斗模块的编译规则和依赖关系 |
| `CombatModule.cpp` | 模块注册以及初始化、销毁逻辑 |
| `MyGame.Target.cs` | 游戏程序的构建规则 |
| `MyGameEditor.Target.cs` | 编辑器目标的构建规则 |
| `MyGame.uproject` | 项目描述、模块类型、加载阶段、插件配置 |
| `Binaries/` | 编译生成的二进制文件 |
| `Intermediate/` | 中间编译产物及反射生成代码等 |

其中最重要的三个部分是：

- `Build.cs`
- `Public` 和 `Private`
- `IMPLEMENT_MODULE`

Epic 官方也将这些文件作为创建普通 C++ 模块的核心组成部分。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/how-to-make-a-gameplay-module-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 三、Build.cs 详解（非常重要）

## 3.1 Build.cs 是什么

每个普通 UE5 C++ 模块都需要一个对应的 `Build.cs` 文件。

例如：

```text
Combat.Build.cs
```

它使用 C# 编写，继承自 `ModuleRules`。

```csharp
using UnrealBuildTool;

public class Combat : ModuleRules
{
    public Combat(ReadOnlyTargetRules Target)
        : base(Target)
    {
        // 预编译头文件的使用方式
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

        // 公共依赖模块
        PublicDependencyModuleNames.AddRange(
            new string[]
            {
                "Core",
                "CoreUObject",
                "Engine",
                "GameplayTags"
            }
        );

        // 私有依赖模块
        PrivateDependencyModuleNames.AddRange(
            new string[]
            {
                "GameplayAbilities",
                "GameplayTasks",
                "Niagara"
            }
        );
    }
}
```

这个文件告诉 UE5 构建系统：

- 当前模块需要依赖哪些模块。
- 哪些依赖需要向其他模块传递。
- 需要哪些头文件搜索路径。
- 需要链接哪些库。
- 需要定义哪些宏。
- 不同平台使用什么编译规则。
- 是否需要第三方 DLL。

具体依赖应当根据代码实际使用情况调整。

---

## 3.2 谁负责解析 Build.cs

负责解析它的是：

**UBT（Unreal Build Tool，虚幻构建工具）。**

UBT 主要使用 C# 编写，负责整个 UE5 C++ 项目的构建过程。

相关源码位置：

```text
Engine/Source/Programs/UnrealBuildTool/
```

建议重点阅读以下文件。

| 源码文件 | 作用 |
|---|---|
| `ModuleRules.cs` | 模块编译规则 |
| `TargetRules.cs` | 构建目标规则 |
| `UEBuildModule.cs` | 模块构建信息 |
| `UEBuildModuleCPP.cs` | C++ 模块编译处理 |
| `UEBuildTarget.cs` | 构建目标及依赖组织 |
| `UEBuildBinary.cs` | 二进制文件的构建处理 |

具体目录及部分实现会随 UE5 小版本调整。

整个构建过程可以简化为：

```mermaid
flowchart TD
    A["开始构建项目"] --> B["UBT<br/>虚幻构建工具"]

    B --> C["读取 Target.cs"]
    B --> D["读取 Build.cs"]
    B --> E["读取项目及插件描述文件"]

    C --> F["构建模块依赖关系"]
    D --> F
    E --> F

    F --> G["UHT 生成反射代码"]
    G --> H["C++ 编译器"]
    H --> I["生成目标文件"]
    I --> J["链接器"]
    J --> K["生成 DLL 或可执行程序"]
```

其中还有一个非常重要的工具。

**UHT（Unreal Header Tool，虚幻头文件工具）**，负责解析 UE 反射相关声明，并生成对应的 C++ 代码。

例如：

```cpp
UCLASS()
USTRUCT()
UFUNCTION()
UPROPERTY()
GENERATED_BODY()
```

UBT 负责组织构建，UHT 负责反射代码生成，最终由 C++ 编译器和链接器生成程序。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-build-tool-in-unreal-engine?utm_source=chatgpt.com)

### 一个高频面试问题

**为什么 UE5 项目不能只在 Visual Studio 里面添加一个库或者头文件目录？**

因为 UE5 的实际构建规则由 UBT 管理。

Visual Studio 的 `.sln`、`.vcxproj` 主要用于 IDE 开发和构建入口，修改其中的配置可能被重新生成项目文件的操作覆盖。

正确做法通常是修改对应的 `Build.cs`。

---

# 四、Public 和 Private 目录详解

这是初学 UE5 模块时非常容易混淆的地方。

## 4.1 Public 目录

Public 目录中的头文件，默认可以被依赖当前模块的其他模块包含。

例如：

```text
Combat/
└── Public/
    └── CombatComponent.h
```

```cpp
// CombatComponent.h

#pragma once

#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "CombatComponent.generated.h"

UCLASS(ClassGroup=(Combat),
       meta=(BlueprintSpawnableComponent))
class COMBAT_API UCombatComponent : public UActorComponent
{
    GENERATED_BODY()

public:

    // 执行普通攻击
    void Attack();

    // 执行闪避
    void Dodge();

private:

    // 内部攻击状态
    bool bIsAttacking = false;
};
```

当 `MyGame` 模块依赖 `Combat` 模块后，就能够使用：

```cpp
#include "CombatComponent.h"
```

不需要写：

```cpp
#include "Combat/Public/CombatComponent.h"
```

如果头文件位于子目录：

```text
Combat/Public/Components/CombatComponent.h
```

则正常写法为：

```cpp
#include "Components/CombatComponent.h"
```

这是因为 UBT 会配置模块的头文件搜索路径。

---

## 4.2 Private 目录

Private 目录用于存放模块内部的实现。

例如：

```text
Combat/
└── Private/
    ├── CombatComponent.cpp
    ├── DamageCalculator.h
    └── DamageCalculator.cpp
```

```cpp
// DamageCalculator.h

#pragma once

#include "CoreMinimal.h"

// 只在战斗模块内部使用
class FDamageCalculator
{
public:

    static float CalculateDamage(
        float Attack,
        float Defense)
    {
        return FMath::Max(Attack - Defense, 0.0f);
    }
};
```

在 `CombatComponent.cpp` 中可以直接使用：

```cpp
#include "CombatComponent.h"
#include "DamageCalculator.h"

void UCombatComponent::Attack()
{
    const float Damage =
        FDamageCalculator::CalculateDamage(100, 30);

    UE_LOG(
        LogTemp,
        Log,
        TEXT("造成伤害：%.2f"),
        Damage
    );
}
```

其他模块正常情况下无法通过默认的公共头文件搜索路径访问 `DamageCalculator.h`。

这就隐藏了战斗系统的内部实现。

---

## 4.3 Public、Private 和 C++ 访问权限的区别

这里实际上有三套不同的机制。

| 机制 | 控制的内容 |
|---|---|
| `Public/Private` 目录 | 其他模块能否正常包含该头文件 |
| C++ 的 `public/private/protected` | 哪些代码能够访问类成员 |
| `XXX_API` 宏 | 跨二进制模块的符号导入与导出 |

例如：

```cpp
// 位于 Combat/Public/

class COMBAT_API FCombatSystem
{
public:

    void Attack();

private:

    void CalculateDamage();
};
```

其他模块可以：

```cpp
FCombatSystem System;

System.Attack();  // 正确
```

但是不能：

```cpp
System.CalculateDamage();  // 错误，私有成员
```

头文件放入 Public 目录，并不会改变 C++ 自身的访问权限。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-modules?utm_source=chatgpt.com)

---

# 五、PublicDependency 和 PrivateDependency 详解（核心重点）

这是 UE5 模块中最值得掌握的知识点之一，也是面试经常问到的内容。

```csharp
PublicDependencyModuleNames
PrivateDependencyModuleNames
```

它们有什么区别？

## 5.1 先记住核心结论

| 对比项 | PublicDependency | PrivateDependency |
|---|---|---|
| 当前模块能否使用 | 能 | 能 |
| 当前模块能否包含依赖模块的公共头文件 | 能 | 能 |
| 是否建立普通编译和链接依赖 | 是 | 是 |
| 是否向使用者传播公共编译依赖 | 是 | 否 |
| 适合使用的位置 | 对外头文件需要完整定义 | `.cpp` 或内部头文件 |
| 对编译依赖范围的影响 | 较大 | 较小 |

**最关键的区别是依赖是否需要向下游模块传递。**

Epic 官方也建议，在条件允许时优先使用私有依赖，减少不必要的编译依赖。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-modules?utm_source=chatgpt.com)

---

## 5.2 PublicDependency 的使用场景

假设存在三个模块。

```mermaid
flowchart LR
    A["MyGame<br/>游戏模块"] --> B["Combat<br/>战斗模块"]
    B -->|"公共依赖"| C["GameplayTags<br/>标签模块"]
```

战斗模块的公共头文件如下。

```cpp
// Combat/Public/CombatTypes.h

#pragma once

#include "CoreMinimal.h"
#include "GameplayTagContainer.h"
#include "CombatTypes.generated.h"

USTRUCT(BlueprintType)
struct COMBAT_API FCombatData
{
    GENERATED_BODY()

    // 技能标签
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FGameplayTag SkillTag;

    // 技能伤害
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float Damage = 100.0f;
};
```

这里使用了：

```cpp
FGameplayTag
```

它属于：

```text
GameplayTags 模块
```

因此 `Combat.Build.cs` 应当配置：

```csharp
PublicDependencyModuleNames.AddRange(
    new string[]
    {
        "Core",
        "CoreUObject",
        "GameplayTags"
    }
);
```

为什么需要 Public？

因为其他模块包含 `CombatTypes.h` 时：

```cpp
#include "CombatTypes.h"
```

编译器还需要继续解析：

```cpp
#include "GameplayTagContainer.h"
```

并且必须知道 `FGameplayTag` 的完整定义，才能确定 `FCombatData` 的内存布局。

因此，`GameplayTags` 的公共编译环境需要传播给 `Combat` 的使用者。

---

## 5.3 PrivateDependency 的使用场景

假设战斗模块需要播放 Niagara 特效。

但对外接口只暴露一个普通函数。

```cpp
// Combat/Public/CombatEffect.h

#pragma once

#include "CoreMinimal.h"

class UObject;

class COMBAT_API FCombatEffect
{
public:

    // 在指定位置播放受击特效
    static void PlayHitEffect(
        UObject* WorldContextObject,
        const FVector& Location);
};
```

公共头文件中没有使用 Niagara 的类型定义。

具体实现放在 `.cpp` 文件中。

```cpp
// Combat/Private/CombatEffect.cpp

#include "CombatEffect.h"
#include "NiagaraFunctionLibrary.h"
#include "NiagaraSystem.h"

void FCombatEffect::PlayHitEffect(
    UObject* WorldContextObject,
    const FVector& Location)
{
    // 示例中省略特效资源的获取过程
    UNiagaraSystem* HitEffect = nullptr;

    if (HitEffect)
    {
        UNiagaraFunctionLibrary::SpawnSystemAtLocation(
            WorldContextObject,
            HitEffect,
            Location
        );
    }
}
```

此时只需要：

```csharp
PrivateDependencyModuleNames.Add("Niagara");
```

依赖关系如下。

```mermaid
flowchart LR
    A["MyGame"] --> B["Combat"]
    B -->|"私有依赖"| C["Niagara"]
```

MyGame 使用 Combat 的公共接口时，无须了解 Niagara 的实现。

以后即使将特效系统替换为其他方案，只要公共接口保持一致，业务层就无须跟着修改。

---

## 5.4 前向声明能否减少模块公共依赖

**可以。这也是大型 UE 项目中非常重要的编译优化手段。**

例如 GAS 中的：

```cpp
UAbilitySystemComponent
```

### 写法一：直接 Include

```cpp
#pragma once

#include "CoreMinimal.h"
#include "AbilitySystemComponent.h"

class COMBAT_API FCombatHandler
{
public:

    void Initialize(UAbilitySystemComponent* ASC);
};
```

因为公共头文件直接包含了：

```cpp
#include "AbilitySystemComponent.h"
```

通常需要：

```csharp
PublicDependencyModuleNames.Add("GameplayAbilities");
```

### 写法二：使用前向声明

```cpp
#pragma once

#include "CoreMinimal.h"

// 前向声明
class UAbilitySystemComponent;

class COMBAT_API FCombatHandler
{
public:

    void Initialize(UAbilitySystemComponent* ASC);
};
```

在 CPP 中包含完整定义。

```cpp
#include "CombatHandler.h"
#include "AbilitySystemComponent.h"

void FCombatHandler::Initialize(
    UAbilitySystemComponent* ASC)
{
    if (ASC)
    {
        // 在这里使用 ASC 的具体成员函数
        ASC->CancelAllAbilities();
    }
}
```

此时，如果没有其他公共接口依赖 GAS 的完整定义，就可以使用：

```csharp
PrivateDependencyModuleNames.Add("GameplayAbilities");
```

### 为什么指针可以前向声明？

因为编译器确定普通指针成员的内存布局时，只需要知道指针本身的大小。

```cpp
UAbilitySystemComponent* ASC;
```

在常见的 64 位平台中，普通对象指针占用 8 字节。

编译器暂时无须知道 `UAbilitySystemComponent` 内部有哪些成员。

但是以下情况通常需要完整定义。

```cpp
// 1. 继承
class UMyAbility : public UGameplayAbility
{
};

// 2. 按值成员
FGameplayTag SkillTag;

// 3. 获取类型大小
sizeof(FGameplayTag);

// 4. 在头文件内直接调用成员函数
ASC->CancelAllAbilities();
```

还要注意，涉及 UE 反射、模板实例化、内联析构函数时，也可能需要完整类型或额外的模块依赖。

### 实际开发判断口诀

> 使用者编译我的公共头文件时，如果必须依赖另一个模块的完整定义，就使用 PublicDependency。
>
> 如果只有我的内部实现需要它，就优先使用 PrivateDependency。

---

# 六、XXX_API 宏详解（高频面试）

UE5 中经常能看到这样的代码。

```cpp
class ENGINE_API AActor
```

```cpp
class COREUOBJECT_API UObject
```

```cpp
class GAMEPLAYABILITIES_API UGameplayAbility
```

```cpp
class MYGAME_API AMyCharacter
```

这些 `_API` 到底是什么？

## 6.1 本质是符号导入和导出

UE5 支持两种重要的链接方式。

| 类型 | 中文 | 特点 |
|---|---|---|
| Modular | 模块化链接 | 多个独立的动态库 |
| Monolithic | 单体链接 | 多个模块链接进同一个可执行文件 |

Windows 下的 UE 编辑器通常使用模块化链接。

例如可能生成：

```text
UnrealEditor-Core.dll
UnrealEditor-CoreUObject.dll
UnrealEditor-Engine.dll
UnrealEditor-Combat.dll
UnrealEditor-MyGame.dll
```

假设 `Combat.dll` 中存在一个伤害计算函数。

```cpp
class COMBAT_API FDamageSystem
{
public:

    static float CalculateDamage(float Attack);
};
```

```cpp
float FDamageSystem::CalculateDamage(float Attack)
{
    return Attack * 1.5f;
}
```

`MyGame.dll` 想要调用它，就需要正确处理跨 DLL 符号访问。

```mermaid
flowchart LR
    A["MyGame.dll"] --> B["导入函数符号"]
    B --> C["Combat.dll"]
    C --> D["导出 CalculateDamage"]
```

这里就需要 `COMBAT_API` 宏。

---

## 6.2 API 宏的底层展开

在常见 Windows 模块化构建下，可以将其理解为以下形式。

```cpp
// 编译 Combat 模块自身时

#define COMBAT_API __declspec(dllexport)
```

`dllexport` 表示将符号导出，允许其他 DLL 使用。

```cpp
// 其他模块使用 Combat 时

#define COMBAT_API __declspec(dllimport)
```

`dllimport` 表示从其他 DLL 导入符号。

```cpp
// 单体链接模式下

#define COMBAT_API
```

单体链接时，通常展开为空。

这些宏由 UBT 根据模块名称、编译环境和链接方式自动配置。其他平台可能使用不同的符号可见性机制。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/module-api-specifiers-in-unreal-engine?utm_source=chatgpt.com)

---

## 6.3 不写 API 宏会发生什么

例如：

```cpp
// Combat/Public/DamageSystem.h

class FDamageSystem
{
public:

    static float CalculateDamage(float Attack);
};
```

当前模块内部使用一般没有问题。

其他模块调用：

```cpp
#include "DamageSystem.h"

float Damage = FDamageSystem::CalculateDamage(100.0f);
```

可能出现以下错误。

```text
LNK2019: unresolved external symbol
FDamageSystem::CalculateDamage
```

中文含义为：

**无法解析的外部符号。**

为什么头文件已经包含成功，还是会报错？

因为编译和链接是两个阶段。

```mermaid
flowchart TD
    A["包含 DamageSystem.h"] --> B["编译器找到函数声明"]
    B --> C["编译成功"]
    C --> D["链接器寻找函数实现"]
    D --> E{"是否存在可访问的符号"}
    E -->|"是"| F["链接成功"]
    E -->|"否"| G["LNK2019"]
```

编译器能够看到函数声明，链接器却可能找不到可访问的函数实现。

解决方法之一：

```cpp
class COMBAT_API FDamageSystem
{
public:

    static float CalculateDamage(float Attack);
};
```

当然，LNK2019 也可能是模块依赖缺失、函数没有实现、声明和定义不一致等原因造成的。

---

## 6.4 是否所有类都需要 API 宏

并不需要。

| 使用场景 | 是否通常需要 API 宏 |
|---|---|
| 只在当前模块内部使用 | 不需要 |
| 其他模块调用非内联函数 | 需要 |
| 跨模块继承 C++ 类 | 通常需要 |
| 纯头文件模板类 | 通常不需要 |
| 完全在头文件实现的内联函数 | 通常不需要 |
| 仅通过反射和蓝图访问 | 视具体 C++ 访问需求而定 |

还可以只导出特定函数。

```cpp
class FCombatSystem
{
public:

    // 只导出这个函数
    COMBAT_API void Attack();

private:

    void UpdateInternalState();
};
```

这样可以减少不必要的符号导出。

---

## 6.5 MinimalAPI 是什么

在 UE5 引擎源码中，还能够看到：

```cpp
UCLASS(MinimalAPI)
class UMyCombatObject : public UObject
{
    GENERATED_BODY()

public:

    COMBAT_API void Attack();

    void InternalUpdate();
};
```

`MinimalAPI` 表示最小化导出类的类型信息。

其他模块可以进行必要的类型识别和类型转换，但普通非内联成员函数默认不会全部导出，需要时可以单独使用 API 宏导出。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/class-specifiers?utm_source=chatgpt.com)

这是阅读 UE5 引擎源码时经常遇到的情况。

有时你明明能够继承某个引擎类，却无法调用它的某个方法，就需要检查该函数是否被导出。

---

# 七、模块注册机制

## 7.1 IMPLEMENT_PRIMARY_GAME_MODULE

打开 UE5 自动创建的游戏主模块 CPP 文件，通常可以看到：

```cpp
#include "MyGame.h"
#include "Modules/ModuleManager.h"

IMPLEMENT_PRIMARY_GAME_MODULE(
    FDefaultGameModuleImpl,
    MyGame,
    "MyGame"
);
```

这个宏负责注册游戏主模块。

参数含义如下。

| 参数 | 作用 |
|---|---|
| `FDefaultGameModuleImpl` | 模块实现类 |
| `MyGame` | 模块名称 |
| `"MyGame"` | 游戏名称 |

普通游戏项目通常有一个主游戏模块。

---

## 7.2 三种模块注册宏的区别

| 宏 | 用途 |
|---|---|
| `IMPLEMENT_PRIMARY_GAME_MODULE` | 注册主游戏模块 |
| `IMPLEMENT_GAME_MODULE` | 注册额外的游戏模块 |
| `IMPLEMENT_MODULE` | 注册普通模块、插件模块及编辑器模块等 |

例如：

```cpp
// 游戏主模块
IMPLEMENT_PRIMARY_GAME_MODULE(
    FDefaultGameModuleImpl,
    MyGame,
    "MyGame"
);
```

```cpp
// 额外的游戏模块
IMPLEMENT_GAME_MODULE(
    FDefaultGameModuleImpl,
    Combat
);
```

```cpp
// 普通模块
IMPLEMENT_MODULE(
    FDefaultModuleImpl,
    CombatEditor
);
```

普通运行时模块也可以使用 `IMPLEMENT_MODULE`，Epic 官方的新增 Gameplay 模块教程就采用了这一方式。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/how-to-make-a-gameplay-module-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 八、IModuleInterface 模块生命周期

## 8.1 自定义模块实现

如果需要在模块加载时执行初始化逻辑，就可以自定义模块类。

```cpp
// CombatModule.h

#pragma once

#include "Modules/ModuleInterface.h"

class FCombatModule : public IModuleInterface
{
public:

    // 模块启动
    virtual void StartupModule() override;

    // 模块关闭
    virtual void ShutdownModule() override;
};
```

```cpp
// CombatModule.cpp

#include "CombatModule.h"
#include "Modules/ModuleManager.h"
#include "CoreMinimal.h"

void FCombatModule::StartupModule()
{
    UE_LOG(
        LogTemp,
        Log,
        TEXT("Combat 模块初始化")
    );

    // 注册全局委托
    // 注册模块服务
    // 注册工厂
    // 初始化模块级资源
}

void FCombatModule::ShutdownModule()
{
    UE_LOG(
        LogTemp,
        Log,
        TEXT("Combat 模块销毁")
    );

    // 解绑全局委托
    // 注销模块服务
    // 释放模块级资源
}

IMPLEMENT_MODULE(FCombatModule, Combat);
```

`IModuleInterface` 就是 UE5 模块的基础接口。

源码位置：

```text
Engine/Source/Runtime/Core/Public/Modules/ModuleInterface.h
```

---

## 8.2 IModuleInterface 常用方法

| 方法 | 中文含义 |
|---|---|
| `StartupModule()` | 模块加载后初始化 |
| `ShutdownModule()` | 模块卸载前清理 |
| `PreUnloadCallback()` | 模块卸载前的回调 |
| `PostLoadCallback()` | 特定加载流程完成后的回调 |
| `SupportsDynamicReloading()` | 是否支持动态重新加载 |
| `SupportsAutomaticShutdown()` | 是否支持自动关闭 |
| `IsGameModule()` | 是否标识为游戏模块 |

其中最常用的是：

```cpp
StartupModule()
ShutdownModule()
```

正常引擎关闭时，模块一般按照完成 `StartupModule()` 的逆序执行 `ShutdownModule()`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/IModuleInterface/ShutdownModule?utm_source=chatgpt.com)

例如：

```mermaid
sequenceDiagram
    participant E as 引擎
    participant C as Combat
    participant T as GameplayTags

    E->>C: StartupModule
    C->>T: 请求加载依赖模块
    T-->>C: 初始化完成
    C-->>E: 初始化完成

    Note over E,T: 引擎运行

    E->>C: ShutdownModule
    E->>T: ShutdownModule
```

---

## 8.3 StartupModule 能否获取 UWorld

这是一个很容易踩坑的问题。

例如：

```cpp
void FCombatModule::StartupModule()
{
    UWorld* World = GEngine->GetWorld();
}
```

这段代码不安全。

因为模块初始化时：

- `GEngine` 可能还没有完成初始化。
- 游戏地图可能还没有加载。
- `UWorld` 可能还没有创建。
- `GameInstance` 可能还不存在。
- 玩家角色可能还没有生成。
- 编辑器中还可能同时存在多个 World。

模块生命周期和游戏世界生命周期存在明显区别。

### StartupModule 适合做什么？

- 注册编辑器菜单。
- 注册控制台命令。
- 注册全局委托。
- 注册资产类型。
- 注册模块级服务。
- 初始化与具体 World 无关的系统。

### 哪些逻辑不建议直接放在 StartupModule？

- 获取玩家角色。
- 初始化当前关卡中的怪物。
- 给角色授予 GAS 技能。
- 创建战斗 HUD。
- 初始化某一局的战斗状态。

这些逻辑更适合使用 Subsystem、Component 或 Actor 生命周期进行管理。

---

# 九、模块加载底层源码原理（进阶重点）

## 9.1 FModuleManager 是什么

UE5 使用：

```cpp
FModuleManager
```

统一管理模块加载、查询、卸载以及模块实例。

源码位置：

```text
Engine/Source/Runtime/Core/Public/Modules/ModuleManager.h

Engine/Source/Runtime/Core/Private/Modules/ModuleManager.cpp
```

可以将它理解为引擎中的模块管理中心。

```mermaid
flowchart TD
    Manager["FModuleManager<br/>模块管理器"]

    Manager --> A["Core 模块"]
    Manager --> B["Engine 模块"]
    Manager --> C["Combat 模块"]
    Manager --> D["GameUI 模块"]

    C --> E["模块实例"]
    C --> F["模块加载状态"]
    C --> G["动态库句柄或静态注册信息"]
```

常用访问方式为：

```cpp
FModuleManager& Manager = FModuleManager::Get();
```

---

## 9.2 FModuleManager 内部存储了什么

从原理上可以将内部数据结构简化为以下形式。

```cpp
// 教学伪代码，省略线程同步、版本检查等细节

struct FModuleInfo
{
    // 模块文件路径
    FString Filename;

    // 动态库句柄
    void* Handle = nullptr;

    // 模块接口实例
    TUniquePtr<IModuleInterface> Module;

    // 加载顺序
    int32 LoadOrder = 0;
};
```

模块管理器维护模块名和模块信息之间的映射。

```cpp
// 教学伪代码
TMap<FName, TSharedPtr<FModuleInfo>> Modules;
```

例如：

| 模块名称 | 模块实例 | 状态 |
|---|---|---|
| Core | FCoreModule | 已加载 |
| Engine | FEngineModule | 已加载 |
| Combat | FCombatModule | 已加载 |
| CombatEditor | 空 | 未加载 |

因此，使用模块名就能找到对应模块的信息。

---

## 9.3 IMPLEMENT_MODULE 宏底层做了什么

例如：

```cpp
IMPLEMENT_MODULE(FCombatModule, Combat);
```

这个宏会根据当前链接方式生成必要的模块初始化入口或静态注册代码。

### Modular 模式

在动态库模式下，可以近似理解为：

```cpp
// 教学伪代码，非完整引擎宏展开

extern "C" DLLEXPORT
IModuleInterface* InitializeModule()
{
    return new FCombatModule();
}
```

这里有几个关键点。

#### extern "C"

禁用 C++ 函数名称修饰，使引擎能够按约定名称查找模块入口。

#### DLLEXPORT

导出模块初始化函数。

#### InitializeModule

创建模块的实现类实例，返回统一的模块接口指针。

引擎就能够通过动态库入口创建对应模块。

### Monolithic 模式

在单体链接模式中，模块代码已经链接到了程序内部。

可以通过静态注册机制登记模块初始化函数。

近似理解为：

```cpp
// 教学伪代码

static FStaticallyLinkedModuleRegistrant<FCombatModule>
    CombatRegistrant(TEXT("Combat"));
```

引擎后续可以根据模块名找到注册的初始化函数并创建模块实例。

UE5 中存在 `FStaticallyLinkedModuleRegistrant` 和模块初始化函数指针等对应的底层类型。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FStaticallyLinkedModuleRegistran-/InitializeModule?application_version=5.8\&utm_source=chatgpt.com)

两种模式的区别如下。

```mermaid
flowchart TD
    A["IMPLEMENT_MODULE"] --> B{"链接方式"}

    B -->|"Modular"| C["生成动态库初始化入口"]
    B -->|"Monolithic"| D["注册静态初始化函数"]

    C --> E["加载动态库并查找入口"]
    D --> F["查询已注册的初始化函数"]

    E --> G["创建模块对象"]
    F --> G

    G --> H["StartupModule"]
```

**所以即使打包后没有独立的 Combat.dll，Combat 模块仍然可以存在。**

模块的逻辑边界和最终二进制文件的物理边界是两个不同概念。

---

## 9.4 模块自动加载调用链

UE5 启动时，会根据项目和插件描述文件中的配置，在指定阶段加载模块。

关键源码位置：

| 源码文件 | 作用 |
|---|---|
| `LaunchEngineLoop.cpp` | 引擎启动流程 |
| `ProjectManager.cpp` | 项目模块管理 |
| `PluginManager.cpp` | 插件管理 |
| `ModuleDescriptor.cpp` | 模块描述和加载条件 |
| `ModuleManager.cpp` | 模块实际加载与管理 |

典型调用关系可以简化为：

```mermaid
flowchart TD
    A["FEngineLoop<br/>引擎启动"] --> B["进入某个 LoadingPhase"]

    B --> C["IProjectManager<br/>加载项目模块"]
    B --> D["IPluginManager<br/>加载已启用插件模块"]

    C --> E["FModuleDescriptor<br/>LoadModulesForPhase"]
    D --> E

    E --> F["检查模块类型、平台和阶段"]

    F --> G["FModuleManager<br/>LoadModuleWithFailureReason"]

    G --> H["创建模块实例"]
    H --> I["StartupModule"]
```

这是项目模块与插件模块自动加载过程的简化调用关系，省略了引擎核心模块的特殊加载路径及部分中间函数。

可以重点搜索以下源码函数。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Launch/FEngineLoop?utm_source=chatgpt.com)

```cpp
FEngineLoop::PreInit()

IProjectManager::LoadModulesForProject()

IPluginManager::LoadModulesForEnabledPlugins()

FModuleDescriptor::LoadModulesForPhase()

FModuleManager::LoadModuleWithFailureReason()
```

---

## 9.5 FModuleManager 加载模块的具体过程

以动态库模式为例，核心逻辑可以抽象为：

```cpp
// 教学伪代码，展示核心过程
IModuleInterface* LoadModule(FName ModuleName)
{
    // 1. 查找模块信息
    FModuleInfo* Info = FindModule(ModuleName);

    // 2. 如果已经加载，直接复用
    if (Info && Info->Module)
    {
        return Info->Module.Get();
    }

    // 3. 查找模块动态库路径
    FString Path = FindModulePath(ModuleName);

    // 4. 加载动态库
    void* Handle =
        FPlatformProcess::GetDllHandle(*Path);

    if (!Handle)
    {
        return nullptr;
    }

    // 5. 查找模块初始化入口
    using FInitializeModule =
        IModuleInterface* (*)();

    FInitializeModule Initialize =
        reinterpret_cast<FInitializeModule>(
            FPlatformProcess::GetDllExport(
                Handle,
                TEXT("InitializeModule")
            )
        );

    if (!Initialize)
    {
        FPlatformProcess::FreeDllHandle(Handle);
        return nullptr;
    }

    // 6. 创建模块对象
    IModuleInterface* Module = Initialize();

    // 7. 执行模块初始化
    Module->StartupModule();

    // 8. 保存模块及动态库信息
    RegisterLoadedModule(ModuleName, Handle, Module);

    return Module;
}
```

真实引擎源码还需要处理：

- 模块版本兼容性。
- 静态链接模块。
- 模块加载失败原因。
- UObject 反射注册。
- 模块加载事件。
- 重复加载和重入。
- 引擎关闭状态。
- 动态库生命周期。

这里主要帮助理解最核心的实现原理。

---

# 十、如何手动加载和获取模块

## 10.1 常用 API

| API | 作用 | 未加载时的行为 |
|---|---|---|
| `LoadModuleChecked<T>()` | 加载并获取模块 | 尝试加载，失败视为严重错误 |
| `LoadModulePtr<T>()` | 尝试加载模块 | 失败返回空指针 |
| `GetModuleChecked<T>()` | 获取已加载模块 | 要求模块已经加载 |
| `GetModulePtr<T>()` | 查询已加载模块 | 未加载返回空指针 |
| `IsModuleLoaded()` | 判断模块是否已加载 | 返回 false |
| `UnloadModule()` | 请求卸载模块 | 取决于模块及运行条件 |

这些 API 都属于 `FModuleManager`。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/FModuleManager/LoadModulePtr?utm_source=chatgpt.com)

---

## 10.2 LoadModuleChecked

适合必须成功加载的模块。

```cpp
#include "Modules/ModuleManager.h"
#include "AssetRegistry/AssetRegistryModule.h"

FAssetRegistryModule& AssetRegistryModule =
    FModuleManager::LoadModuleChecked<FAssetRegistryModule>(
        TEXT("AssetRegistry")
    );

// 获取资产注册表接口
IAssetRegistry& AssetRegistry =
    AssetRegistryModule.Get();
```

还需要配置对应的模块依赖。

```csharp
PrivateDependencyModuleNames.Add("AssetRegistry");
```

如果模块已经加载，通常会复用现有实例，不会重复创建。

---

## 10.3 LoadModulePtr

适用于允许加载失败的功能。

```cpp
FAssetRegistryModule* Module =
    FModuleManager::LoadModulePtr<FAssetRegistryModule>(
        TEXT("AssetRegistry")
    );

if (Module)
{
    IAssetRegistry& Registry = Module->Get();
}
```

---

## 10.4 GetModulePtr

只获取已经加载的模块。

```cpp
FAssetRegistryModule* Module =
    FModuleManager::GetModulePtr<FAssetRegistryModule>(
        TEXT("AssetRegistry")
    );

if (Module)
{
    // 模块已经加载
}
```

特别适合模块清理流程，避免在引擎关闭时重新触发模块加载。

---

## 10.5 IsModuleLoaded

```cpp
bool bLoaded =
    FModuleManager::Get().IsModuleLoaded(
        TEXT("Combat")
    );

if (bLoaded)
{
    UE_LOG(
        LogTemp,
        Log,
        TEXT("Combat 已加载")
    );
}
```

---

## 10.6 动态加载与 Build.cs 的关系

还可以在 `Build.cs` 中声明：

```csharp
DynamicallyLoadedModuleNames.Add("CombatDebug");
```

表示当前模块在运行时可能需要动态加载 `CombatDebug`。

如果需要包含其接口头文件，但希望避免建立普通链接依赖，还可以根据接口组织方式配置：

```csharp
PrivateIncludePathModuleNames.Add("CombatDebug");
```

这类设计通常配合纯虚接口使用。

```cpp
class ICombatDebugModule : public IModuleInterface
{
public:

    virtual void DrawAttackRange() = 0;
};
```

```cpp
ICombatDebugModule* DebugModule =
    FModuleManager::LoadModulePtr<ICombatDebugModule>(
        TEXT("CombatDebug")
    );

if (DebugModule)
{
    DebugModule->DrawAttackRange();
}
```

`DynamicallyLoadedModuleNames` 用于描述构建关系，不会自动替你调用加载函数。模块本身仍需对当前构建目标可用。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/module-properties-in-unreal-engine?utm_source=chatgpt.com)

另外，普通 C++ 模块的动态加载能力也不等同于游戏运行时可以随意下载、卸载或更新任意 C++ 代码。

特别是包含 UObject 类型的模块，卸载时需要考虑存活对象、反射元数据、委托和函数指针等问题。

---

# 十一、uproject 中的模块配置

打开项目的 `.uproject` 文件，可以看到类似配置。

```json
{
    "FileVersion": 3,
    "Modules": [
        {
            "Name": "MyGame",
            "Type": "Runtime",
            "LoadingPhase": "Default"
        },
        {
            "Name": "Combat",
            "Type": "Runtime",
            "LoadingPhase": "Default"
        },
        {
            "Name": "CombatEditor",
            "Type": "Editor",
            "LoadingPhase": "PostEngineInit"
        }
    ]
}
```

这里有三个重要属性。

| 属性 | 作用 |
|---|---|
| Name | 模块名称 |
| Type | 模块可以在哪些环境中加载 |
| LoadingPhase | 模块默认自动加载的阶段 |

---

# 十二、模块类型 Type 详解

模块类型定义在：

```text
Engine/Source/Runtime/Projects/Public/ModuleDescriptor.h
```

对应的枚举为：

```cpp
EHostType::Type
```

常用类型如下。

| 类型 | 中文说明 | 使用场景 |
|---|---|---|
| Runtime | 运行时模块，通常适用于游戏和编辑器 | 战斗、角色、任务 |
| RuntimeNoCommandlet | 排除命令行工具模式的运行时模块 | 部分交互功能 |
| Editor | 编辑器模块 | 编辑器工具 |
| EditorNoCommandlet | 排除命令行工具模式的编辑器模块 | 编辑器交互界面 |
| DeveloperTool | 启用开发工具时使用 | 调试和开发工具 |
| ClientOnly | 排除专用服务器 | 客户端表现功能 |
| ServerOnly | 排除专用客户端 | 服务端相关功能 |
| Program | 独立程序模块 | 独立工具程序 |
| CookedOnly | 仅 Cook 后的游戏环境 | 特定发行环境功能 |
| UncookedOnly | 仅未 Cook 环境 | 部分开发期功能 |

这里的 ClientOnly、ServerOnly 按构建目标进行区分。特别是 ServerOnly 也可能在包含服务器代码的 Game 目标中可用，不能将其简单理解为只在独立服务器进程中运行。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Projects/EHostType__Type?utm_source=chatgpt.com)

---

## 12.1 Runtime 模块

最常用的模块类型。

```json
{
    "Name": "Combat",
    "Type": "Runtime",
    "LoadingPhase": "Default"
}
```

适合存放：

- 战斗逻辑
- GAS 技能系统
- 角色移动
- 网络同步
- 背包系统
- AI 系统
- 伤害计算

---

## 12.2 Editor 模块

只在编辑器目标中使用。

```json
{
    "Name": "CombatEditor",
    "Type": "Editor",
    "LoadingPhase": "PostEngineInit"
}
```

例如开发动作游戏时，我们可能需要：

- 技能时间轴编辑器。
- 连招图编辑器。
- Boss 行为配置工具。
- 武器攻击轨迹预览。
- 技能碰撞盒编辑工具。
- 资产合法性检查工具。
- 动画事件批量处理工具。

这些代码应该放到 Editor 模块中。

### 正确的依赖方向

```mermaid
flowchart TD
    E["CombatEditor<br/>编辑器工具"] --> R["Combat<br/>运行时战斗逻辑"]
    E --> U["UnrealEd<br/>引擎编辑器模块"]
    R --> G["GameplayAbilities"]
    R --> C["Engine"]
```

一般应避免出现反向依赖：

```text
Combat → CombatEditor → UnrealEd
```

否则可能导致游戏打包失败。

### 常见报错

```text
Unable to instantiate UnrealEd module
for non-editor targets
```

或者：

```text
Non-editor build cannot depend on
non-redistributable modules
```

典型原因就是运行时模块直接或间接依赖了编辑器模块。

---

## 12.3 WITH_EDITOR 和 Editor 模块的区别

有些项目还会使用：

```cpp
#if WITH_EDITOR

void UCombatComponent::PostEditChangeProperty(
    FPropertyChangedEvent& PropertyChangedEvent)
{
    Super::PostEditChangeProperty(PropertyChangedEvent);

    // 编辑器中修改属性后的处理
}

#endif
```

两者区别如下。

| 对比项 | WITH_EDITOR | Editor 模块 |
|---|---|---|
| 控制粒度 | 一段代码 | 整个模块 |
| 原理 | 预处理宏 | 模块构建和加载规则 |
| 适合场景 | 少量编辑器逻辑 | 独立编辑器功能 |
| 依赖隔离 | 需要额外处理 | 更容易隔离 |
| 大型工具开发 | 不方便 | 推荐 |

如果运行时模块确实有少量编辑器功能，还可以在 `Build.cs` 中添加条件依赖。

```csharp
if (Target.bBuildEditor)
{
    PrivateDependencyModuleNames.AddRange(
        new string[]
        {
            "UnrealEd",
            "PropertyEditor"
        }
    );
}
```

对应的 C++ 代码也必须正确使用条件编译。

需要注意：

```cpp
WITH_EDITOR
```

和：

```cpp
WITH_EDITORONLY_DATA
```

用途也不同。

前者主要控制编辑器功能代码，后者主要控制编辑器专用数据是否存在于当前构建环境中。

---

# 十三、LoadingPhase 模块加载阶段详解

LoadingPhase 决定模块默认在哪个阶段自动加载。

相关枚举：

```cpp
ELoadingPhase::Type
```

常见加载阶段如下。

| 加载阶段 | 含义 | 使用场景 |
|---|---|---|
| EarliestPossible | 尽可能早地加载 | 文件读取、压缩格式插件 |
| PostConfigInit | 配置系统初始化后 | 需要提前注册的底层功能 |
| PostSplashScreen | 启动画面之后 | 特定启动流程 |
| PreEarlyLoadingScreen | 更早期的加载界面之前 | 底层加载界面功能 |
| PreLoadingScreen | 加载界面之前 | 自定义加载界面 |
| PreDefault | 默认加载阶段之前 | 需要提前提供类型的模块 |
| Default | 默认加载阶段 | 大多数游戏模块 |
| PostDefault | 默认加载阶段之后 | 依赖默认阶段初始化的功能 |
| PostEngineInit | 引擎初始化完成之后 | 部分编辑器工具 |
| None | 不自动加载 | 手动按需加载 |

具体定义可以查看 Epic 官方的加载阶段枚举。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Projects/ELoadingPhase__Type?utm_source=chatgpt.com)

## 13.1 Default

普通游戏模块一般直接使用：

```json
"LoadingPhase": "Default"
```

例如：

```text
Combat
Inventory
Quest
CharacterSystem
```

---

## 13.2 PreDefault

假设一个插件提供了自定义的 C++ 基类。

```cpp
UCLASS()
class COMBAT_API UMyGameplayAbility
    : public UGameplayAbility
{
    GENERATED_BODY()
};
```

蓝图资产继承了这个类。

如果蓝图加载时模块还没有完成相应类型注册，就可能出现类似问题：

```text
Failed to find script package /Script/Combat
```

或者蓝图提示找不到父类。

在确认模块确实存在、构建正确、插件已经启用的前提下，可以考虑提前加载。

```json
{
    "Name": "Combat",
    "Type": "Runtime",
    "LoadingPhase": "PreDefault"
}
```

但是不能把所有加载错误都通过提前加载来解决。

还需要排查模块名称、依赖、类型迁移和资产引用等问题。

---

## 13.3 PostEngineInit

适合需要等待引擎完成初始化的部分功能。

例如：

```json
{
    "Name": "CombatEditor",
    "Type": "Editor",
    "LoadingPhase": "PostEngineInit"
}
```

典型场景包括编辑器菜单和工具扩展。

即使在这个阶段，也不能默认某个具体游戏世界已经进入了 BeginPlay。

---

## 13.4 None

```json
{
    "Name": "CombatDebug",
    "Type": "Runtime",
    "LoadingPhase": "None"
}
```

表示不通过默认阶段进行自动加载。

可以在需要时手动请求。

```cpp
FModuleManager::LoadModuleChecked<ICombatDebugModule>(
    TEXT("CombatDebug")
);
```

---

## 13.5 Build.cs 依赖能否保证模块初始化顺序

**不能只根据 Build.cs 中的依赖关系，推断两个模块的 StartupModule 执行顺序。**

例如：

```csharp
PrivateDependencyModuleNames.Add("Combat");
```

这说明当前模块建立了对 Combat 的构建依赖。

如果当前模块初始化时必须使用 Combat 已经注册好的服务，应该显式保证其加载。

```cpp
void FGameUIModule::StartupModule()
{
    ICombatModule& Combat =
        FModuleManager::LoadModuleChecked<ICombatModule>(
            TEXT("Combat")
        );

    // 此时可以使用 Combat 已完成初始化的服务
}
```

同时要避免两个模块在初始化过程中互相请求加载对方。

需要区分以下三个概念。

| 配置 | 控制内容 |
|---|---|
| Build.cs | 编译和链接依赖 |
| LoadingPhase | 默认自动加载阶段 |
| LoadModuleChecked | 运行时显式加载并获取模块 |

---

# 十四、Target.cs 和 Build.cs 的区别

UE5 项目一般存在以下两个文件。

```text
MyGame.Target.cs
MyGameEditor.Target.cs
```

## 14.1 MyGame.Target.cs

```csharp
using UnrealBuildTool;

public class MyGameTarget : TargetRules
{
    public MyGameTarget(TargetInfo Target)
        : base(Target)
    {
        // 构建游戏程序
        Type = TargetType.Game;

        // 加入游戏主模块
        ExtraModuleNames.Add("MyGame");
    }
}
```

---

## 14.2 MyGameEditor.Target.cs

```csharp
using UnrealBuildTool;

public class MyGameEditorTarget : TargetRules
{
    public MyGameEditorTarget(TargetInfo Target)
        : base(Target)
    {
        // 构建编辑器目标
        Type = TargetType.Editor;

        ExtraModuleNames.AddRange(
            new string[]
            {
                "MyGame",
                "CombatEditor"
            }
        );
    }
}
```

实际项目中还需保留对应 UE5 版本自动生成的构建设置。

`ExtraModuleNames` 用于向当前 Target 添加需要构建的模块，其他模块还可以通过依赖关系被纳入构建。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-build-tool-target-reference?lang=en-US\&utm_source=chatgpt.com)

---

## 14.3 Target 类型

| TargetType | 作用 |
|---|---|
| Game | 普通游戏程序 |
| Editor | 编辑器目标 |
| Client | 纯客户端目标 |
| Server | 专用服务器目标 |
| Program | 独立工具程序 |

例如一个多人动作游戏，可以设计以下构建目标。

```mermaid
flowchart TD
    A["游戏项目"] --> B["Game Target"]
    A --> C["Editor Target"]
    A --> D["Client Target"]
    A --> E["Server Target"]

    B --> F["公共游戏逻辑"]
    C --> F
    C --> G["编辑器工具"]
    D --> F
    D --> H["客户端表现"]
    E --> F
    E --> I["服务器逻辑"]
```

---

## 14.4 三种配置文件总结

| 文件 | 核心职责 |
|---|---|
| `.Target.cs` | 这次要构建什么程序 |
| `.Build.cs` | 某个模块应该如何编译、依赖哪些模块 |
| `.uproject` | 项目包含哪些模块、插件及加载配置 |
| `.uplugin` | 插件包含哪些模块、插件依赖及加载配置 |

可以将一个 Target 理解为最终构建目标，一个 Target 通常包含多个 Module。

---

# 十五、Module 和 Plugin 的区别（面试高频）

很多人容易将模块和插件混为一谈。

## 15.1 Module

Module 是代码的组织和构建单位。

例如：

```text
Combat
CombatEditor
CombatDebug
```

## 15.2 Plugin

Plugin 是功能的封装、复用和分发单位。

一个插件可以同时包含：

- 多个模块
- C++ 代码
- 蓝图
- 材质
- 动画
- 数据资产
- 配置文件
- 第三方库

例如我们封装一个战斗插件。

```text
Plugins/
└── CombatPlugin/
    ├── CombatPlugin.uplugin
    ├── Content/
    │   ├── Abilities/
    │   ├── Animations/
    │   └── Data/
    ├── Config/
    ├── Resources/
    └── Source/
        ├── CombatRuntime/
        │   ├── Public/
        │   ├── Private/
        │   └── CombatRuntime.Build.cs
        ├── CombatEditor/
        │   ├── Public/
        │   ├── Private/
        │   └── CombatEditor.Build.cs
        └── CombatDebug/
            └── CombatDebug.Build.cs
```

插件描述文件：

```json
{
    "FileVersion": 3,
    "Version": 1,
    "VersionName": "1.0",
    "FriendlyName": "Combat Plugin",
    "CanContainContent": true,
    "Modules": [
        {
            "Name": "CombatRuntime",
            "Type": "Runtime",
            "LoadingPhase": "Default"
        },
        {
            "Name": "CombatEditor",
            "Type": "Editor",
            "LoadingPhase": "PostEngineInit"
        },
        {
            "Name": "CombatDebug",
            "Type": "DeveloperTool",
            "LoadingPhase": "Default"
        }
    ],
    "Plugins": [
        {
            "Name": "GameplayAbilities",
            "Enabled": true
        }
    ]
}
```

UE5 插件可以组织多个模块，也可以是纯内容插件。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/plugins-in-unreal-engine?utm_source=chatgpt.com)

---

## 15.3 Module 和 Plugin 对比

| 对比项 | Module | Plugin |
|---|---|---|
| 中文 | 模块 | 插件 |
| 核心作用 | 代码编译与依赖管理 | 功能封装与分发 |
| 描述文件 | Build.cs | uplugin |
| 是否可以包含多个模块 | 否 | 可以 |
| 是否可以拥有独立内容目录 | 通常由所属项目或插件提供 | 可以 |
| 是否适合跨项目复用 | 可以 | 更方便 |
| 是否可以在插件面板启用和禁用 | 通常不能单独操作 | 可以 |
| 是否具有模块加载阶段 | 有 | 由内部模块配置 |

### 以 GAS 为例

`GameplayAbilities` 是一个插件名称，同时也存在同名模块。

使用 GAS 时，通常需要启用对应插件，并在使用方的 `Build.cs` 中声明实际需要的模块。

```csharp
PublicDependencyModuleNames.AddRange(
    new string[]
    {
        "GameplayAbilities",
        "GameplayTags",
        "GameplayTasks"
    }
);
```

这里的 Public 和 Private 仍然根据实际头文件暴露情况选择。

如果是自己开发的插件依赖其他插件，还应该在 `.uplugin` 中声明插件级依赖。

---

# 十六、Module 和 Subsystem 的区别

这个问题在大型游戏架构设计中非常重要。

假设我们需要开发以下系统。

```text
战斗系统
任务系统
背包系统
怪物管理系统
```

应该使用 Module 还是 Subsystem？

它们可以同时使用。

| 对比项 | Module | Subsystem |
|---|---|---|
| 中文 | 模块 | 子系统 |
| 主要职责 | 组织代码、管理依赖 | 管理运行时功能和状态 |
| 常用基类 | IModuleInterface | USubsystem |
| 是否属于 UObject | 模块实现类通常不属于 | 是 |
| 生命周期 | 模块加载到卸载 | 由所属对象决定 |
| 是否适合存储单局状态 | 通常不适合 | 适合 |
| 是否参与 GC | 模块对象自身不参与 | 参与 |

常见 Subsystem 类型如下。

| 类型 | 生命周期 |
|---|---|
| UEngineSubsystem | 跟随 Engine |
| UGameInstanceSubsystem | 跟随 GameInstance |
| UWorldSubsystem | 跟随 World |
| ULocalPlayerSubsystem | 跟随本地玩家 |
| UEditorSubsystem | 跟随编辑器 |

Subsystem 由引擎按照其所属对象的生命周期进行管理。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/programming-subsystems-in-unreal-engine?utm_source=chatgpt.com)

例如战斗模块可以包含：

```text
Combat/
├── Public/
│   ├── CombatWorldSubsystem.h
│   ├── CombatComponent.h
│   ├── DamageExecution.h
│   └── CombatTypes.h
└── Private/
    ├── CombatModule.cpp
    ├── CombatWorldSubsystem.cpp
    ├── CombatComponent.cpp
    └── DamageExecution.cpp
```

具体职责可以这样安排。

```mermaid
flowchart TD
    M["Combat 模块"]

    M --> A["FCombatModule"]
    M --> B["UCombatWorldSubsystem"]
    M --> C["UCombatComponent"]
    M --> D["UGameplayAbility"]

    A --> A1["模块注册与清理"]
    B --> B1["当前世界战斗管理"]
    C --> C1["单个角色战斗状态"]
    D --> D1["具体技能执行"]
```

**Module 解决代码放在哪里、依赖哪些功能的问题。Subsystem 解决运行时系统由谁管理、什么时候创建和销毁的问题。**

---

# 十七、模块与 UObject 反射系统的关系

这个知识点在重构项目和移动 C++ 类时非常有用。

## 17.1 为什么 UE5 中会出现 /Script/ 模块路径

例如：

```cpp
UCLASS()
class COMBAT_API UFireAbility
    : public UGameplayAbility
{
    GENERATED_BODY()
};
```

这个类属于 Combat 模块。

它的反射对象路径通常为：

```text
/Script/Combat.FireAbility
```

可以通过代码查看。

```cpp
UE_LOG(
    LogTemp,
    Log,
    TEXT("%s"),
    *UFireAbility::StaticClass()->GetPathName()
);
```

输出类似：

```text
/Script/Combat.FireAbility
```

其中：

| 部分 | 含义 |
|---|---|
| `/Script/` | 原生代码对应的脚本包路径 |
| `Combat` | 所属模块名称 |
| `FireAbility` | 去掉 U 前缀后的反射类名 |

模块名称是原生反射对象路径的重要组成部分。

---

## 17.2 为什么把 C++ 类移动到另一个模块，蓝图会丢失父类

假设原来的位置是：

```text
MyGame 模块
```

类路径：

```text
/Script/MyGame.FireAbility
```

现在将它移动到：

```text
Combat 模块
```

新的类路径变成：

```text
/Script/Combat.FireAbility
```

虽然 C++ 类名称没有变化，但蓝图序列化保存的旧引用仍然可能指向原来的路径。

这就可能导致：

- 蓝图父类丢失。
- 数据资产引用丢失。
- 蓝图节点失效。
- 加载资产时报错。

### 解决方法：Core Redirects

在：

```text
Config/DefaultEngine.ini
```

中添加：

```ini
[CoreRedirects]
+ClassRedirects=(OldName="/Script/MyGame.FireAbility",NewName="/Script/Combat.FireAbility")
```

这样引擎在解析旧路径时，就能将其重定向到新路径。

对于结构体和枚举还可以使用对应的重定向类型。

```ini
[CoreRedirects]
+StructRedirects=(OldName="/Script/MyGame.CombatData",NewName="/Script/Combat.CombatData")
+EnumRedirects=(OldName="/Script/MyGame.ECombatState",NewName="/Script/Combat.ECombatState")
```

迁移完成后，还应验证并重新保存受影响的资产。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/core-redirects-in-unreal-engine?utm_source=chatgpt.com)

这是大型 UE 项目进行模块重构时必须注意的问题。

---

# 十八、实战：从零创建一个 Combat 战斗模块

下面完整演示如何在已有 C++ 项目 `MyGame` 中新增一个战斗模块。

目标是让主模块能够调用战斗模块提供的伤害计算函数，同时支持蓝图调用。

## 第一步：创建目录

```text
Source/
└── Combat/
    ├── Public/
    │   └── CombatDamageLibrary.h
    ├── Private/
    │   ├── CombatDamageLibrary.cpp
    │   └── CombatModule.cpp
    └── Combat.Build.cs
```

---

## 第二步：创建 Combat.Build.cs

```csharp
using UnrealBuildTool;

public class Combat : ModuleRules
{
    public Combat(ReadOnlyTargetRules Target)
        : base(Target)
    {
        PCHUsage =
            PCHUsageMode.UseExplicitOrSharedPCHs;

        PublicDependencyModuleNames.AddRange(
            new string[]
            {
                "Core",
                "CoreUObject",
                "Engine"
            }
        );
    }
}
```

---

## 第三步：实现模块注册

```cpp
// CombatModule.cpp

#include "CoreMinimal.h"
#include "Modules/ModuleManager.h"

class FCombatModule : public IModuleInterface
{
public:

    virtual void StartupModule() override
    {
        UE_LOG(
            LogTemp,
            Log,
            TEXT("[Combat] 模块加载完成")
        );
    }

    virtual void ShutdownModule() override
    {
        UE_LOG(
            LogTemp,
            Log,
            TEXT("[Combat] 模块关闭")
        );
    }
};

IMPLEMENT_MODULE(FCombatModule, Combat);
```

如果没有初始化逻辑，也可以简化为：

```cpp
#include "Modules/ModuleManager.h"

IMPLEMENT_MODULE(FDefaultModuleImpl, Combat);
```

两种实现二选一即可。

---

## 第四步：创建伤害计算类

```cpp
// CombatDamageLibrary.h

#pragma once

#include "CoreMinimal.h"
#include "Kismet/BlueprintFunctionLibrary.h"
#include "CombatDamageLibrary.generated.h"

UCLASS()
class COMBAT_API UCombatDamageLibrary
    : public UBlueprintFunctionLibrary
{
    GENERATED_BODY()

public:

    // 计算最终伤害
    // Attack：攻击力
    // Defense：防御力
    // SkillRate：技能倍率
    // CriticalRate：暴击伤害倍率

    UFUNCTION(BlueprintPure, Category="Combat")
    static float CalculateDamage(
        float Attack,
        float Defense,
        float SkillRate,
        float CriticalRate
    );
};
```

```cpp
// CombatDamageLibrary.cpp

#include "CombatDamageLibrary.h"

float UCombatDamageLibrary::CalculateDamage(
    float Attack,
    float Defense,
    float SkillRate,
    float CriticalRate)
{
    // 1. 避免负防御导致计算异常
    const float SafeDefense =
        FMath::Max(Defense, 0.0f);

    // 2. 防御减伤系数
    const float DefenseFactor =
        100.0f / (100.0f + SafeDefense);

    // 3. 技能基础伤害
    const float BaseDamage =
        Attack * SkillRate;

    // 4. 计算最终伤害
    const float FinalDamage =
        BaseDamage *
        DefenseFactor *
        CriticalRate;

    // 5. 保证伤害不小于零
    return FMath::Max(FinalDamage, 0.0f);
}
```

这里使用的是示例伤害公式。

\[
最终伤害 =
攻击力 \times 技能倍率
\times \frac{100}{100+防御力}
\times 暴击倍率
\]

---

## 第五步：修改 MyGame.uproject

在原有 `Modules` 数组中新增 Combat。

```json
"Modules": [
    {
        "Name": "MyGame",
        "Type": "Runtime",
        "LoadingPhase": "Default"
    },
    {
        "Name": "Combat",
        "Type": "Runtime",
        "LoadingPhase": "Default"
    }
]
```

保留原有其他项目配置。

---

## 第六步：添加主模块依赖

打开：

```text
Source/MyGame/MyGame.Build.cs
```

添加：

```csharp
PrivateDependencyModuleNames.Add("Combat");
```

假设主模块只在 CPP 中使用伤害计算函数，那么私有依赖已经足够。

---

## 第七步：在角色中调用

```cpp
// MyCharacter.cpp

#include "MyCharacter.h"
#include "CombatDamageLibrary.h"

void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    const float Damage =
        UCombatDamageLibrary::CalculateDamage(
            1000.0f,  // 攻击力
            100.0f,   // 防御力
            2.0f,     // 技能倍率
            1.5f      // 暴击倍率
        );

    UE_LOG(
        LogTemp,
        Log,
        TEXT("最终伤害：%.2f"),
        Damage
    );
}
```

计算结果：

\[
1000 \times 2 \times \frac{100}{200}\times1.5
=1500
\]

预期日志：

```text
[Combat] 模块加载完成
最终伤害：1500.00
```

---

## 第八步：重新生成并编译项目

Windows 环境常用流程：

1. 关闭 UE 编辑器。
2. 右键 `.uproject`。
3. 选择 Generate Visual Studio project files。
4. 打开重新生成的解决方案。
5. 选择 Development Editor 配置进行编译。
6. 启动编辑器验证日志和蓝图函数。

新增模块或调整构建规则时，建议通过完整的 UBT 构建验证。

以上示例按 UE5 通用模块接口编写，没有在具体 UE 工程中实际编译运行。

---

# 十九、大型商业动作游戏如何设计模块

以下以类似《鸣潮》的多人开放世界动作游戏为背景，给出一种可落地的架构设计示例，并非该游戏公开确认的内部实现。

## 19.1 推荐模块划分

| 模块 | 主要职责 |
|---|---|
| GameCore | 基础类型、公共接口、公共标签 |
| GameData | 数据配置、数据访问 |
| GameResource | 资源管理、异步加载、缓存 |
| GameCharacter | 角色基础能力 |
| GameMovement | 自定义移动、攀爬、空中移动 |
| GameCombat | 伤害、受击、霸体、弹反、闪避 |
| GameAbility | GAS 技能实现 |
| GameAnimation | 战斗动画、动画事件 |
| GameAI | 怪物 AI、Boss 决策 |
| GameUI | HUD、战斗 UI、背包 UI |
| GameNetwork | 网络相关业务及公共通信接口 |
| GameQuest | 任务系统 |
| GameInventory | 背包和道具 |
| GameEditor | 通用编辑器工具 |
| CombatEditor | 战斗配置及预览工具 |

---

## 19.2 推荐依赖架构

```mermaid
flowchart TD
    Main["Game<br/>主游戏模块"]

    Main --> UI["GameUI"]
    Main --> AI["GameAI"]
    Main --> Ability["GameAbility"]
    Main --> Character["GameCharacter"]

    UI --> Combat["GameCombat"]
    AI --> Combat
    Ability --> Combat
    Character --> Movement["GameMovement"]

    Ability --> GAS["GameplayAbilities"]

    Combat --> Data["GameData"]
    Combat --> Core["GameCore"]

    Movement --> Core
    Data --> Core

    Editor["CombatEditor"] --> Combat
    Editor --> Ability
```

设计原则如下。

### 原则一：基础模块不能依赖高层业务模块

例如：

```text
GameCore
```

可以存放：

```cpp
FCombatResult
FCharacterID
FSkillID
ICombatTarget
```

不应随意依赖：

```text
GameUI
GameQuest
GameAbility
```

否则所有使用 GameCore 的系统都可能被迫承担额外依赖。

---

### 原则二：战斗模块不要直接依赖 UI 模块

不推荐：

```cpp
void UCombatComponent::TakeDamage(float Damage)
{
    Health -= Damage;

    // 战斗系统直接操作具体 UI
    HealthWidget->UpdateHealth(Health);
}
```

这样 Combat 需要了解具体 UI 实现。

更好的方式是通过委托广播。

```cpp
// 声明血量变化委托
DECLARE_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float,  // 当前血量
    float   // 最大血量
);
```

```cpp
// CombatComponent.h

FOnHealthChanged OnHealthChanged;
```

```cpp
// CombatComponent.cpp

void UCombatComponent::ApplyDamage(float Damage)
{
    Health = FMath::Clamp(
        Health - Damage,
        0.0f,
        MaxHealth
    );

    // 通知所有关心血量变化的系统
    OnHealthChanged.Broadcast(
        Health,
        MaxHealth
    );
}
```

UI 模块负责监听。

```cpp
CombatComponent->OnHealthChanged.AddUObject(
    this,
    &UMyHealthWidget::UpdateHealth
);
```

实际项目还应处理重复绑定和解绑。

运行时事件关系如下。

```mermaid
flowchart TD
    A["战斗系统扣血"] --> B["广播血量变化事件"]
    B --> C["血条 UI 更新"]
    B --> D["受击表现"]
    B --> E["低血量音效"]
    B --> F["Boss 阶段切换"]
```

这样战斗模块不需要知道有多少个系统正在监听血量变化。

在 GAS 项目中，还可以使用 ASC 提供的属性变化委托完成类似设计。

---

### 原则三：避免模块循环依赖

假设出现以下依赖。

```mermaid
flowchart LR
    A["GameCharacter"] --> B["GameCombat"]
    B --> C["GameAbility"]
    C --> A
```

例如：

- Character 需要 CombatComponent。
- CombatComponent 需要 Ability。
- Ability 需要具体的 Character 类。

这样就形成了循环依赖。

解决方法之一是抽取公共接口。

```cpp
// GameCore/Public/ICombatTarget.h

#pragma once

class GAMECORE_API ICombatTarget
{
public:

    virtual ~ICombatTarget() = default;

    virtual void ReceiveDamage(float Damage) = 0;

    virtual bool IsDead() const = 0;
};
```

角色实现接口。

```cpp
class AMyCharacter
    : public ACharacter
    , public ICombatTarget
{
    // 此处省略反射声明及其他成员

public:

    virtual void ReceiveDamage(float Damage) override;

    virtual bool IsDead() const override;
};
```

战斗系统只使用接口。

```cpp
void ApplyCombatDamage(
    ICombatTarget* Target,
    float Damage)
{
    if (Target && !Target->IsDead())
    {
        Target->ReceiveDamage(Damage);
    }
}
```

改造后的依赖关系：

```mermaid
flowchart TD
    A["GameCharacter"] --> B["GameCombat"]
    C["GameAbility"] --> B

    A --> D["GameCore<br/>ICombatTarget"]
    B --> D
    C --> D
```

如果需要蓝图实现、反射以及通过 UObject 进行接口查询，可以进一步使用 UE 的 `UINTERFACE` 机制。

UBT 虽然提供了循环依赖相关的兼容配置，但新项目应优先通过架构设计消除循环关系。

---

# 二十、模块化与编译性能优化

## 20.1 为什么拆分模块能够优化编译速度

假设一个项目拥有 5000 个 CPP 文件。

如果大量文件都间接包含同一个大型公共头文件，那么这个头文件发生变化时，可能导致大量编译单元重新编译。

例如：

```cpp
// GameCommon.h

#include "CharacterSystem.h"
#include "CombatSystem.h"
#include "InventorySystem.h"
#include "UISystem.h"
#include "AISystem.h"
```

大量文件都使用：

```cpp
#include "GameCommon.h"
```

当 `CombatSystem.h` 发生变化时，原本与战斗无关的代码也可能受到影响。

通过模块化和合理的头文件设计，可以缩小这种影响。

| 修改内容 | 可能产生的影响 |
|---|---|
| Private 中单个 CPP | 通常仅影响对应编译单元或 Unity 编译单元 |
| Private 中公共内部头文件 | 影响当前模块中包含它的代码 |
| Public 中被广泛使用的头文件 | 影响其他依赖模块 |
| Build.cs | 可能导致构建规则和编译环境重新计算 |
| 公共反射类声明 | 可能触发 UHT 和相关 C++ 文件重新编译 |

真正影响重新编译范围的核心因素之一，是头文件的实际包含关系。

单纯增加模块数量并不能保证编译速度提高。

---

## 20.2 IWYU

全称：

**Include What You Use，使用什么就包含什么。**

不推荐直接使用大型聚合头文件。

```cpp
#include "Engine.h"
```

应该尽量包含实际需要的头文件。

```cpp
#include "GameFramework/Character.h"
#include "Components/CapsuleComponent.h"
#include "GameFramework/CharacterMovementComponent.h"
```

同时建议让 CPP 首先包含自己对应的头文件。

```cpp
// CombatComponent.cpp

#include "CombatComponent.h"

#include "AbilitySystemComponent.h"
#include "NiagaraFunctionLibrary.h"
```

这样更容易发现头文件缺少必要依赖的问题。

---

## 20.3 PCH 预编译头

PCH 全称：

**Precompiled Header，预编译头文件。**

```csharp
PCHUsage =
    PCHUsageMode.UseExplicitOrSharedPCHs;
```

其基本原理是将大量重复解析的公共头文件预先编译，后续编译单元复用处理结果。

例如多个 CPP 都包含：

```cpp
#include "CoreMinimal.h"
```

通过 PCH 可以减少重复处理稳定公共头文件的成本。

但如果 PCH 中包含频繁修改的业务代码，修改后也可能引起大范围重新编译。

---

## 20.4 Unity Build

注意这里和 Unity 游戏引擎没有关系。

UE5 的 Unity Build 是一种合并编译技术。

假设原来存在：

```text
Attack.cpp
Dodge.cpp
Damage.cpp
Skill.cpp
```

UBT 可以将多个 CPP 合并为较大的编译单元。

原理近似于：

```cpp
// 自动生成的 Unity 编译文件

#include "Attack.cpp"
#include "Dodge.cpp"
#include "Damage.cpp"
#include "Skill.cpp"
```

好处：

- 减少重复解析头文件的成本。
- 减少编译器启动等开销。
- 通常能够提升全量编译速度。

缺点：

- 修改一个 CPP 可能需要重新编译整个合并单元。
- 可能掩盖头文件依赖缺失。
- 可能产生静态变量或函数名称冲突。

可以在模块中临时关闭 Unity Build 进行依赖检查。

```csharp
bUseUnity = false;
```

如果某段代码开启 Unity Build 时正常，关闭后报找不到类型，就要重点排查是否依赖了其他 CPP 偶然引入的头文件。

---

## 20.5 模块是否越多越好

并非如此。

| 模块过少 | 模块过多 |
|---|---|
| 代码耦合严重 | 构建规则管理复杂 |
| 公共头文件容易膨胀 | DLL 数量可能增加 |
| 难以隔离编辑器功能 | 跨模块接口维护成本增加 |
| 复用困难 | 链接与模块初始化成本增加 |
| 依赖边界不明确 | 更容易出现各种循环依赖 |

商业项目通常根据以下因素决定是否拆分模块。

- 是否有明确业务边界。
- 是否需要独立复用。
- 是否存在独立的编译条件。
- 是否包含编辑器专用功能。
- 是否需要区分客户端与服务器。
- 是否需要独立管理第三方库。
- 是否能够减少实际编译依赖。

例如，战斗系统中的每一个技能通常不需要单独创建一个 C++ 模块。

---

# 二十一、常见模块报错及解决方法

| 报错 | 常见原因 | 解决方案 |
|---|---|---|
| `C1083 Cannot open include file` | 缺少模块依赖或路径错误 | 检查 Build.cs 和头文件路径 |
| `LNK2019 unresolved external symbol` | 未导出符号、缺少链接依赖、没有实现 | 检查 API 宏、Build.cs 和 CPP |
| `LNK2001` | 外部符号缺失 | 检查定义及导出 |
| `Could not find definition for module` | Build.cs 缺失或名称不一致 | 检查模块名称及 ModuleRules 类 |
| `Missing or incompatible modules` | 二进制文件缺失或版本不匹配 | 使用对应引擎版本重新构建 |
| `Circular dependency detected` | 模块循环依赖 | 抽取接口或公共模块 |
| `Failed to find script package` | 模块没有正确加载或类型已迁移 | 检查加载阶段、插件和 Core Redirects |
| `Unable to instantiate UnrealEd` | 运行时依赖编辑器模块 | 拆分 Editor 模块 |
| `Module could not be loaded` | DLL 缺失、第三方依赖或初始化失败 | 查看更早的日志及模块依赖 |
| `generated.h file not found` | UHT 错误、反射声明或构建配置异常 | 优先检查第一条 UHT 错误 |

建议按以下顺序排查。

```mermaid
flowchart TD
    A["发生模块错误"] --> B{"错误发生在哪个阶段"}

    B -->|"构建规则"| C["检查 Build.cs 和模块名"]
    B -->|"编译"| D["检查头文件和类型定义"]
    B -->|"链接"| E["检查 API 宏和函数实现"]
    B -->|"启动加载"| F["检查 DLL、插件和 LoadingPhase"]
    B -->|"打包"| G["检查 Target 和 Editor 依赖"]
```

---

# 二十二、高频面试题及答案

## 1. UE5 的 Module 是什么？

Module 是 UE5 中组织 C++ 代码、管理编译依赖、控制代码可见性及模块加载生命周期的基本单位。

每个普通 C++ 模块通过 Build.cs 定义构建规则，并通过模块注册宏提供模块初始化入口。

---

## 2. PublicDependency 和 PrivateDependency 有什么区别？

两者都会建立当前模块对目标模块的构建依赖。

PublicDependency 会向模块使用者传播相关公共编译依赖，PrivateDependency 主要服务于当前模块内部实现。

公共头文件需要完整使用其他模块类型时使用 Public，只有 CPP 或内部头文件需要时优先使用 Private。

---

## 3. Public 文件夹和 PublicDependency 有什么区别？

Public 文件夹控制当前模块向其他模块公开哪些头文件。

PublicDependency 控制当前模块使用的哪些依赖需要向其他使用者传播。

一个控制自身头文件的可见性，一个控制依赖关系的传播。

---

## 4. 为什么已经 Include 头文件了，还需要在 Build.cs 添加依赖？

因为 Include 用于让编译器看到声明和定义。

Build.cs 则负责配置模块编译环境、头文件搜索路径、链接关系等。

即使能够偶然找到头文件，也可能在链接阶段产生错误。

---

## 5. UE5 的 XXX_API 是什么？

它是由 UBT 配置的模块符号导入导出宏。

Windows 模块化构建下：

- 编译模块自身时通常为 `__declspec(dllexport)`。
- 其他模块引用时通常为 `__declspec(dllimport)`。
- 单体链接时通常展开为空。

---

## 6. UE5 每个模块最终都会生成 DLL 吗？

不会。

Modular 模式通常生成多个动态库。

Monolithic 模式会将多个模块链接到统一的可执行文件中。

具体由构建目标、平台和链接配置决定。

---

## 7. IMPLEMENT_MODULE 宏做了什么？

它为模块生成必要的注册和初始化代码。

动态库模式下提供模块初始化入口，单体链接模式下通过静态注册机制登记模块初始化函数。

FModuleManager 利用这些入口创建模块实例，并调用 StartupModule。

---

## 8. StartupModule 和 BeginPlay 有什么区别？

| StartupModule | BeginPlay |
|---|---|
| 属于模块生命周期 | 属于游戏对象生命周期 |
| 在模块加载时执行 | 在对象进入游戏运行阶段时执行 |
| 通常每次模块加载执行一次 | 每个符合条件的对象分别执行 |
| 不保证存在游戏 World | 具备对应的游戏世界上下文 |
| 适合注册功能 | 适合初始化游戏逻辑 |

---

## 9. 如何解决模块循环依赖？

常见方法有：

- 抽取公共接口模块。
- 抽取公共数据结构。
- 使用前向声明减少不必要的头文件依赖。
- 使用委托和事件进行通信。
- 使用依赖倒置，将具体类型依赖替换为接口依赖。
- 重新划分职责不清的模块。

需要注意，前向声明主要解决头文件层面的依赖，无法自动消除真实存在的双向链接依赖。

---

## 10. Module 和 Plugin 有什么区别？

Module 是代码的编译及依赖管理单位。

Plugin 是功能封装和复用单位，可以包含多个模块，以及蓝图、资源、配置和第三方库。

插件中的每个 C++ 模块仍然需要自己的 Build.cs。

---

## 11. 为什么 Runtime 模块不能随便依赖 UnrealEd？

因为 UnrealEd 属于编辑器模块，普通游戏目标不具备对应的编辑器功能。

如果 Runtime 模块无条件依赖 UnrealEd，就可能导致非编辑器目标构建和打包失败。

通常应该拆分 Runtime 和 Editor 模块。

---

## 12. 如何优化大型 UE 项目的模块编译速度？

主要方法包括：

- 合理拆分模块。
- 优先使用私有依赖。
- 减少公共头文件包含。
- 使用前向声明。
- 遵循 IWYU。
- 合理使用 PCH。
- 合理配置 Unity Build。
- 避免频繁修改基础模块公共头文件。
- 避免循环依赖。

最终目标是缩小编译单元之间的依赖范围，减少发生修改时需要重新编译的代码数量。

---

## 13. 模块之间的构建依赖能否保证初始化顺序？

不能单凭 Build.cs 确定模块的 StartupModule 回调顺序。

如果一个模块初始化时必须使用另一个模块提供的服务，可以在初始化过程中通过 LoadModuleChecked 显式加载，并合理设置 LoadingPhase。

---

## 14. 为什么将 UObject 移动到另一个模块后蓝图会失效？

因为原生 UObject 类型的反射路径包含模块名称。

例如：

```text
/Script/MyGame.FireAbility
```

移动后变为：

```text
/Script/Combat.FireAbility
```

已有蓝图可能还保存着旧路径，需要使用 Core Redirects 重定向并重新保存相关资产。

---

## 15. 如果让你设计一个大型动作游戏的模块架构，你会怎么做？

可以这样回答：

> 我会先根据业务边界和构建需求进行模块划分，建立 GameCore 公共基础模块，存放公共类型、接口和基础功能。
>
> 战斗、角色、技能、动画、AI、UI 和资源管理分别根据实际依赖关系拆分模块，保持依赖方向清晰。
>
> 战斗模块通过接口和委托与 UI、角色系统交互，避免直接依赖具体表现层。编辑器功能独立放到 Editor 模块，防止运行时引入编辑器依赖。
>
> 编译方面尽量使用 PrivateDependency、前向声明和 IWYU，控制公共头文件的传播范围。
>
> 模块生命周期主要用于注册和注销功能，具体游戏状态则由 Subsystem、Component 和 GameplayAbility 等对象管理。

---

# 二十三、核心知识点总结

如果你是为了准备中高级 UE5 游戏客户端面试，建议优先掌握以下内容。

| 优先级 | 知识点 |
|---|---|
| ★★★★★ | PublicDependency 与 PrivateDependency |
| ★★★★★ | XXX_API 导入导出宏 |
| ★★★★★ | Public 与 Private 目录 |
| ★★★★★ | Build.cs 与 Target.cs 的区别 |
| ★★★★★ | Module 与 Plugin 的区别 |
| ★★★★★ | Runtime 与 Editor 模块隔离 |
| ★★★★★ | 模块循环依赖及解决方法 |
| ★★★★☆ | IMPLEMENT_MODULE 底层原理 |
| ★★★★☆ | FModuleManager 加载机制 |
| ★★★★☆ | StartupModule 与 ShutdownModule |
| ★★★★☆ | LoadingPhase 加载阶段 |
| ★★★★☆ | 模块编译优化、PCH、Unity Build |
| ★★★★☆ | 模块与 UObject 反射路径 |
| ★★★★☆ | Modular 与 Monolithic 链接模式 |

最后，把 UE5 模块体系归纳成以下几个层次。

```mermaid
flowchart TD
    A["UE5 模块体系"]

    A --> B["构建层"]
    A --> C["代码可见性"]
    A --> D["链接层"]
    A --> E["运行时加载层"]

    B --> B1["UBT / Target.cs / Build.cs"]

    C --> C1["Public / Private"]
    C --> C2["PublicDependency / PrivateDependency"]

    D --> D1["XXX_API"]
    D --> D2["Modular / Monolithic"]

    E --> E1["FModuleManager"]
    E --> E2["LoadingPhase"]
    E --> E3["StartupModule / ShutdownModule"]
```

**理解 UE5 模块体系的关键，就是分清编译、链接、加载和游戏对象生命周期这四个阶段。** 一旦把这四个阶段区分开，绝大多数模块依赖问题、跨模块调用报错以及打包问题都会容易理解很多。
