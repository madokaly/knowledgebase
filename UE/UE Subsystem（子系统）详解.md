# UE5 Subsystem（子系统）详解

`Subsystem` 是 UE5 游戏客户端开发中非常重要的一套系统管理机制，尤其适用于大型商业游戏的架构设计、模块解耦、资源管理、战斗管理、UI 管理等场景。

对于类似《鸣潮》的开放世界动作游戏，可以利用 Subsystem 构建各种独立的管理系统。

本文从**底层原理、生命周期、源码结构、C++ 实现、商业项目应用以及高频面试题**几个方面进行讲解。

另外制作了一个可以交互的生命周期演示，能够模拟切换地图、角色重生、多人分屏、多个 PIE 实例等情况。

**:chatgpt-content-reference{index="18"}[UE5-Subsystem-Lab.html](sandbox:/mnt/data/UE5-Subsystem-Lab.html)**

---

# 一、什么是 Subsystem

## 1.1 基本概念

Subsystem（子系统）是 UE 提供的一种由引擎自动创建、初始化、管理生命周期和释放的 UObject 管理机制。

可以将其理解为：

**具有特定生命周期和作用域的单例管理系统。**

例如，我们在游戏开发中经常需要实现各种 Manager（管理器）。

| 管理器 | 作用 |
|---|---|
| ResourceManager | 资源管理器 |
| UIManager | UI 管理器 |
| AudioManager | 音频管理器 |
| CombatManager | 战斗管理器 |
| MonsterManager | 怪物管理器 |
| SaveManager | 存档管理器 |
| NetworkManager | 网络业务管理器 |
| QuestManager | 任务管理器 |
| ObjectPoolManager | 对象池管理器 |
| ConfigManager | 配置管理器 |

传统开发方式需要自己处理这些管理器的创建、初始化、访问和销毁。

UE 提供 Subsystem 后，只需要继承对应的子系统基类，引擎便会在对应作用域中管理符合条件的实例。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/programming-subsystems-in-unreal-engine?utm_source=chatgpt.com)

例如：

```cpp
UCLASS()
class UCombatSubsystem : public UWorldSubsystem
{
    GENERATED_BODY()

public:

    // 初始化
    virtual void Initialize(
        FSubsystemCollectionBase& Collection) override;

    // 反初始化
    virtual void Deinitialize() override;

    // 注册战斗单位
    void RegisterCombatActor(AActor* Actor);
};
```

其他地方直接获取即可。

```cpp
UCombatSubsystem* CombatSystem =
    GetWorld()->GetSubsystem<UCombatSubsystem>();
```

正常情况下无需手动调用：

```cpp
new UCombatSubsystem();

NewObject<UCombatSubsystem>();

delete CombatSystem;
```

这些生命周期管理工作由引擎负责。

---

## 1.2 为什么需要 Subsystem

假设没有 Subsystem，我们可能会将大量管理器放在 GameInstance 中。

```cpp
UCLASS()
class UMyGameInstance : public UGameInstance
{
    GENERATED_BODY()

public:

    UPROPERTY()
    TObjectPtr<UResourceManager> ResourceManager;

    UPROPERTY()
    TObjectPtr<UUIManager> UIManager;

    UPROPERTY()
    TObjectPtr<UAudioManager> AudioManager;

    UPROPERTY()
    TObjectPtr<UCombatManager> CombatManager;

    UPROPERTY()
    TObjectPtr<USaveManager> SaveManager;

    UPROPERTY()
    TObjectPtr<UQuestManager> QuestManager;
};
```

然后在 `Init()` 中逐个创建。

```cpp
void UMyGameInstance::Init()
{
    Super::Init();

    ResourceManager = NewObject<UResourceManager>(this);
    UIManager = NewObject<UUIManager>(this);
    AudioManager = NewObject<UAudioManager>(this);
    CombatManager = NewObject<UCombatManager>(this);

    ResourceManager->Init();
    UIManager->Init();
    AudioManager->Init();
    CombatManager->Init();
}
```

随着项目规模不断扩大，会产生以下问题。

- GameInstance 代码越来越庞大。
- 各个管理器之间耦合严重。
- 新增一个系统需要修改 GameInstance。
- 需要手动维护初始化和销毁顺序。
- 所有管理器被绑定到相同的生命周期。
- 不同开发人员经常修改同一个文件。
- 插件难以独立接入和移除。

使用 Subsystem 后，可以按照各个系统实际需要的生命周期进行拆分。

```mermaid
flowchart TD
    A["UE5 引擎"]

    A --> B["GameInstance"]
    A --> C["World"]
    A --> D["LocalPlayer"]

    B --> B1["资源管理子系统"]
    B --> B2["存档子系统"]
    B --> B3["配置子系统"]

    C --> C1["战斗子系统"]
    C --> C2["怪物管理子系统"]
    C --> C3["对象池子系统"]

    D --> D1["UI 子系统"]
    D --> D2["输入子系统"]
    D --> D3["目标锁定子系统"]
```

每个子系统独立维护自己的逻辑。

**Subsystem 最核心的价值是模块解耦、生命周期管理和统一的访问方式。**

---

# 二、UE5 五种常用 Subsystem ★★★★★

这是面试中最需要掌握的部分。

UE5 Gameplay 开发中最常见的五种子系统如下。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/USubsystem?application_version=5.8\&utm_source=chatgpt.com)

| 子系统 | 中文名称 | 生命周期 | 常用程度 |
|---|---|---|---|
| `UEngineSubsystem` | 引擎子系统 | 跟随 Engine | ★★★ |
| `UEditorSubsystem` | 编辑器子系统 | 跟随 Editor | ★★ |
| `UGameInstanceSubsystem` | 游戏实例子系统 | 跟随 GameInstance | ★★★★★ |
| `UWorldSubsystem` | 世界子系统 | 跟随 World | ★★★★★ |
| `ULocalPlayerSubsystem` | 本地玩家子系统 | 跟随 LocalPlayer | ★★★★★ |

另外还有一个非常常用的派生类：

| 子系统 | 作用 |
|---|---|
| `UTickableWorldSubsystem` | 支持每帧 Tick 的世界子系统 |

## 2.1 继承关系

```mermaid
flowchart TD
    A["UObject"] --> B["USubsystem"]

    B --> C["UDynamicSubsystem"]
    B --> D["UGameInstanceSubsystem"]
    B --> E["UWorldSubsystem"]
    B --> F["ULocalPlayerSubsystem"]

    C --> G["UEngineSubsystem"]
    C --> H["UEditorSubsystem"]

    E --> I["UTickableWorldSubsystem"]
    J["FTickableGameObject"] --> I
```

这里有几个重点。

- 所有这些 Subsystem 最终都继承自 UObject。
- Subsystem 不具有 Actor 默认提供的空间和网络能力。
- 普通 Subsystem 默认没有每帧 Tick。
- `UTickableWorldSubsystem` 通过多继承实现 Tick。
- `UDynamicSubsystem` 支持模块加载和卸载时，动态增减对应的子系统实例。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UDynamicSubsystem?lang=en-US\&utm_source=chatgpt.com)

---

# 三、不同 Subsystem 的生命周期 ★★★★★

理解 Subsystem 最重要的是理解它的生命周期。

假设玩家完整经历以下游戏流程。

```mermaid
flowchart TD
    A["启动游戏"] --> B["登录场景"]
    B --> C["进入主城"]
    C --> D["进入战斗副本"]
    D --> E["角色死亡并重生"]
    E --> F["返回主城"]
    F --> G["退出游戏"]
```

假设每次进入新场景都整体更换 UWorld，同时保留 GameInstance 和 LocalPlayer。

| 游戏阶段 | Engine 子系统 | GameInstance 子系统 | World 子系统 | LocalPlayer 子系统 |
|---|---|---|---|---|
| 启动游戏 | 创建 | 创建 | 随世界创建 | 随本地玩家创建 |
| 登录场景 | 保留 | 保留 | 世界 A | 保留 |
| 进入主城 | 保留 | 保留 | 世界 B，新建 | 保留 |
| 进入副本 | 保留 | 保留 | 世界 C，新建 | 保留 |
| 角色死亡重生 | 保留 | 保留 | 保留 | 保留 |
| 返回主城 | 保留 | 保留 | 世界 D，新建 | 保留 |
| 退出游戏 | 清理 | 清理 | 清理 | 清理 |

注意，这里的“清理”指进入反初始化和解除管理的阶段，UObject 的实际内存回收通常还要经过 GC。

---

## 3.1 最重要的生命周期区别

| 操作 | GameInstanceSubsystem | WorldSubsystem | LocalPlayerSubsystem |
|---|---|---|---|
| 角色死亡 | 保留 | 保留 | 保留 |
| 更换 Pawn | 保留 | 保留 | 保留 |
| 整体切换 World | 保留 | 重新创建 | 通常保留 |
| 加载流送子关卡 | 保留 | 保留 | 保留 |
| World Partition 加载区域 | 保留 | 保留 | 保留 |
| 新增分屏玩家 | 共用 | 共用 | 新增一份 |
| 移除分屏玩家 | 保留 | 保留 | 对应实例清理 |
| 结束游戏实例 | 清理 | 相应世界清理 | 相应玩家清理 |

**判断 Subsystem 是否重建，最直接的方法就是看它所归属的对象是否发生了变化。**

---

# 四、UGameInstanceSubsystem 游戏实例子系统

重要程度：★★★★★

这是游戏客户端开发中最常用的子系统之一。

## 4.1 什么是 GameInstanceSubsystem

它的生命周期跟随 `UGameInstance`。

通常在一个游戏实例启动后创建，在对应游戏实例关闭时进行反初始化。

同一个 GameInstance 在常规地图切换过程中会持续存在，因此非常适合管理跨地图的数据和业务。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-in-unreal-engine?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["UGameInstance"]

    A --> B["资源管理"]
    A --> C["存档管理"]
    A --> D["配置管理"]
    A --> E["登录管理"]
    A --> F["任务数据管理"]

    A --> G["当前 World"]

    G --> H["主城"]
    G --> I["副本"]
    G --> J["开放世界"]
```

图中后三个场景代表可能先后进入的不同世界。

## 4.2 适合管理什么

以开放世界动作游戏为例。

| 系统名称 | 主要职责 |
|---|---|
| ResourceSubsystem | 资源加载请求、预加载、资源句柄管理 |
| SaveSubsystem | 存档读取和保存 |
| ConfigSubsystem | 游戏配置表、技能配置索引 |
| LoginSubsystem | 登录状态管理 |
| AccountSubsystem | 账号信息 |
| QuestSubsystem | 跨地图任务数据 |
| NetworkSubsystem | 后端业务请求、连接状态管理 |
| AudioSubsystem | 跨场景音量设置、音乐切换策略 |
| LoadingSubsystem | 加载流程、进度管理 |

---

## 4.3 C++ 实现资源管理子系统

### 头文件 ResourceSubsystem.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Subsystems/GameInstanceSubsystem.h"
#include "ResourceSubsystem.generated.h"

UCLASS()
class MYGAME_API UResourceSubsystem
    : public UGameInstanceSubsystem
{
    GENERATED_BODY()

public:

    // 子系统初始化
    virtual void Initialize(
        FSubsystemCollectionBase& Collection) override;

    // 子系统反初始化
    virtual void Deinitialize() override;

    // 缓存资源
    UFUNCTION(BlueprintCallable, Category = "Resource")
    void CacheResource(FName ResourceID, UObject* Resource);

    // 获取已经缓存的资源
    UFUNCTION(BlueprintCallable, Category = "Resource")
    UObject* GetResource(FName ResourceID) const;

    // 从缓存中移除资源
    UFUNCTION(BlueprintCallable, Category = "Resource")
    void RemoveResource(FName ResourceID);

private:

    // 强引用缓存
    // 防止资源在缓存期间因为没有引用而被GC回收
    UPROPERTY(Transient)
    TMap<FName, TObjectPtr<UObject>> ResourceCache;
};
```

### 源文件 ResourceSubsystem.cpp

```cpp
#include "ResourceSubsystem.h"

void UResourceSubsystem::Initialize(
    FSubsystemCollectionBase& Collection)
{
    Super::Initialize(Collection);

    UE_LOG(
        LogTemp,
        Log,
        TEXT("资源管理子系统初始化")
    );

    // 可以在这里初始化资源索引
    // 加载基础配置
    // 绑定相关资源管理事件
}

void UResourceSubsystem::Deinitialize()
{
    UE_LOG(
        LogTemp,
        Log,
        TEXT("资源管理子系统反初始化")
    );

    // 解除缓存持有的强引用
    ResourceCache.Empty();

    Super::Deinitialize();
}

void UResourceSubsystem::CacheResource(
    FName ResourceID,
    UObject* Resource)
{
    if (!IsValid(Resource))
    {
        return;
    }

    ResourceCache.Add(ResourceID, Resource);
}

UObject* UResourceSubsystem::GetResource(
    FName ResourceID) const
{
    const TObjectPtr<UObject>* Found =
        ResourceCache.Find(ResourceID);

    return Found ? Found->Get() : nullptr;
}

void UResourceSubsystem::RemoveResource(
    FName ResourceID)
{
    ResourceCache.Remove(ResourceID);
}
```

其中 `MYGAME_API` 需要替换为自己项目对应的模块导出宏。

### 其他地方如何获取

```cpp
// 在Actor中获取GameInstance
UGameInstance* GI = GetGameInstance();

if (GI)
{
    // 获取资源子系统
    UResourceSubsystem* ResourceSystem =
        GI->GetSubsystem<UResourceSubsystem>();

    if (ResourceSystem)
    {
        UObject* Resource =
            ResourceSystem->GetResource(TEXT("Skill_1001"));
    }
}
```

---

## 4.4 商业项目中如何设计资源管理

真实项目中，通常还需要配合以下 UE 系统。

| UE 类型 | 作用 |
|---|---|
| `UAssetManager` | 主资源管理 |
| `FStreamableManager` | 资源异步加载管理 |
| `FStreamableHandle` | 加载请求和资源持有句柄 |
| `TSoftObjectPtr` | 资源软引用 |
| `FSoftObjectPath` | 资源路径 |
| `FPrimaryAssetId` | 主资源标识 |
| `TObjectPtr` | UObject 引用 |

例如，一个角色拥有 30 个技能，每个技能包含多个动画、音效和特效。

可以设计为以下流程。

```mermaid
flowchart TD
    A["玩家选择角色"] --> B["ResourceSubsystem"]
    B --> C["读取角色资源配置"]
    C --> D["收集软引用路径"]
    D --> E["AssetManager 与 StreamableManager"]
    E --> F["异步加载技能资源"]
    F --> G["保留资源句柄"]
    G --> H["通知战斗系统资源就绪"]
    H --> I["角色离队或资源不再需要"]
    I --> J["释放对应资源引用"]
```

注意：

GameInstanceSubsystem 会跨地图存在。

如果一直通过强引用缓存资源，却从来不释放，就可能导致玩家进入的地图越多，内存占用越大。

因此商业项目需要设计：

- 资源分组。
- 资源引用计数或使用权管理。
- 预加载策略。
- 缓存淘汰策略。
- 异步任务取消。
- 场景退出时的资源释放。

---

# 五、UWorldSubsystem 世界子系统

重要程度：★★★★★

对于战斗系统开发，`UWorldSubsystem` 非常重要。

## 5.1 基本概念

WorldSubsystem 的生命周期跟随 `UWorld`。

每个符合创建条件的 UWorld 都可以拥有自己独立的一套 WorldSubsystem。

例如：

```mermaid
flowchart TD
    A["GameInstance"]

    A --> B["主城 World"]
    A --> C["副本 World"]

    B --> D["主城 CombatSubsystem"]
    B --> E["主城 MonsterSubsystem"]
    B --> F["主城 ObjectPoolSubsystem"]

    C --> G["副本 CombatSubsystem"]
    C --> H["副本 MonsterSubsystem"]
    C --> I["副本 ObjectPoolSubsystem"]
```

不同 World 中的子系统属于不同实例。

当旧 World 被清理时，其对应的 WorldSubsystem 也会进入反初始化流程。

---

## 5.2 适合管理什么

| 系统 | 作用 |
|---|---|
| CombatSubsystem | 战斗单位注册、战斗事件分发 |
| MonsterSubsystem | 怪物注册、刷新、管理 |
| TargetSubsystem | 目标查询、空间筛选 |
| ObjectPoolSubsystem | 当前世界对象池 |
| ProjectileSubsystem | 投射物统一管理 |
| HitDetectionSubsystem | 攻击检测任务管理 |
| ThreatSubsystem | 仇恨关系管理 |
| AISubsystem | AI 调度 |
| InteractionSubsystem | 场景交互管理 |
| SpawnSubsystem | 场景对象生成管理 |

## 5.3 为什么战斗系统适合放在 WorldSubsystem

假设一个游戏存在以下对象。

- 玩家。
- 怪物。
- Boss。
- 投射物。
- 陷阱。
- 可破坏物体。
- 战斗特效。
- 场景碰撞体。

这些对象大部分都归属于当前 World。

如果我们将它们全部存储在 GameInstanceSubsystem 中，切换地图后就需要处理大量旧世界的引用。

例如：

```cpp
// 放在GameInstanceSubsystem中的持久强引用
UPROPERTY()
TArray<TObjectPtr<AActor>> AllMonsters;
```

进入副本后，旧世界已经结束，但管理器仍然存在。

可能产生：

- 保存已销毁或已退出游戏的 Actor 引用。
- 新旧地图数据混合。
- 旧世界对象或资源残留。
- 异步回调错误操作旧世界。
- PIE 多世界环境数据混乱。

将这类系统放在 WorldSubsystem 中，使其生命周期自然匹配场景对象的生命周期。

---

# 六、实战：实现战斗单位管理子系统

以动作游戏中的目标搜索、怪物注册、战斗对象管理为例。

## 6.1 架构设计

```mermaid
flowchart TD
    A["CombatWorldSubsystem"]

    B["玩家 Character"] -->|注册| A
    C["普通怪物"] -->|注册| A
    D["Boss"] -->|注册| A
    E["召唤物"] -->|注册| A

    F["目标锁定系统"] -->|查询目标| A
    G["技能系统 GAS"] -->|查询候选单位| A
    H["AI 系统"] -->|查询战斗单位| A

    A --> I["战斗单位注册表"]
```

## 6.2 头文件

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Subsystems/WorldSubsystem.h"
#include "CombatWorldSubsystem.generated.h"

class AActor;

UCLASS()
class MYGAME_API UCombatWorldSubsystem
    : public UWorldSubsystem
{
    GENERATED_BODY()

public:

    virtual void Initialize(
        FSubsystemCollectionBase& Collection) override;

    virtual void Deinitialize() override;

    // 注册战斗单位
    UFUNCTION(BlueprintCallable, Category = "Combat")
    void RegisterActor(AActor* Actor);

    // 注销战斗单位
    UFUNCTION(BlueprintCallable, Category = "Combat")
    void UnregisterActor(AActor* Actor);

    // 查询范围内的战斗单位
    UFUNCTION(BlueprintCallable, Category = "Combat")
    void QueryActorsInRange(
        FVector Center,
        float Radius,
        TArray<AActor*>& OutActors) const;

protected:

    // 限制允许创建子系统的World类型
    virtual bool DoesSupportWorldType(
        const EWorldType::Type WorldType) const override;

private:

    // 使用弱引用，避免管理器持有战斗单位的生命周期
    TArray<TWeakObjectPtr<AActor>> CombatActors;
};
```

## 6.3 源文件

```cpp
#include "CombatWorldSubsystem.h"
#include "GameFramework/Actor.h"

void UCombatWorldSubsystem::Initialize(
    FSubsystemCollectionBase& Collection)
{
    Super::Initialize(Collection);

    CombatActors.Reserve(256);

    UE_LOG(
        LogTemp,
        Log,
        TEXT("战斗子系统初始化")
    );
}

void UCombatWorldSubsystem::Deinitialize()
{
    CombatActors.Empty();

    Super::Deinitialize();
}

bool UCombatWorldSubsystem::DoesSupportWorldType(
    const EWorldType::Type WorldType) const
{
    // 只在正式游戏和编辑器运行游戏时创建
    return WorldType == EWorldType::Game ||
           WorldType == EWorldType::PIE;
}

void UCombatWorldSubsystem::RegisterActor(
    AActor* Actor)
{
    // 检查对象是否合法
    if (!IsValid(Actor))
    {
        return;
    }

    // 防止注册其他World中的Actor
    if (Actor->GetWorld() != GetWorld())
    {
        return;
    }

    // 防止重复注册
    CombatActors.AddUnique(
        TWeakObjectPtr<AActor>(Actor)
    );
}

void UCombatWorldSubsystem::UnregisterActor(
    AActor* Actor)
{
    // 同时清理无效对象和指定对象
    CombatActors.RemoveAllSwap(
        [Actor](const TWeakObjectPtr<AActor>& Item)
        {
            return !Item.IsValid() ||
                   Item.Get() == Actor;
        }
    );
}

void UCombatWorldSubsystem::QueryActorsInRange(
    FVector Center,
    float Radius,
    TArray<AActor*>& OutActors) const
{
    // 清空上次查询结果，保留数组容量
    OutActors.Reset();

    if (Radius < 0.0f)
    {
        return;
    }

    // 使用距离平方，避免开平方运算
    const double RadiusSquared =
        FMath::Square(static_cast<double>(Radius));

    for (const TWeakObjectPtr<AActor>& WeakActor
        : CombatActors)
    {
        AActor* Actor = WeakActor.Get();

        // 跳过已销毁对象
        if (!Actor)
        {
            continue;
        }

        // 计算距离平方
        const double DistSquared =
            FVector::DistSquared(
                Center,
                Actor->GetActorLocation()
            );

        if (DistSquared <= RadiusSquared)
        {
            OutActors.Add(Actor);
        }
    }
}
```

---

## 6.4 怪物如何注册和注销

在怪物的 `BeginPlay()` 中进行注册。

```cpp
void AMonsterCharacter::BeginPlay()
{
    Super::BeginPlay();

    UCombatWorldSubsystem* CombatSystem =
        GetWorld()->GetSubsystem<UCombatWorldSubsystem>();

    if (CombatSystem)
    {
        CombatSystem->RegisterActor(this);
    }
}
```

在 `EndPlay()` 中注销。

```cpp
void AMonsterCharacter::EndPlay(
    const EEndPlayReason::Type EndPlayReason)
{
    if (UWorld* World = GetWorld())
    {
        UCombatWorldSubsystem* CombatSystem =
            World->GetSubsystem<UCombatWorldSubsystem>();

        if (CombatSystem)
        {
            CombatSystem->UnregisterActor(this);
        }
    }

    Super::EndPlay(EndPlayReason);
}
```

这样就形成了完整的注册机制。

```mermaid
flowchart TD
    A["怪物生成"] --> B["BeginPlay"]
    B --> C["注册到 CombatSubsystem"]
    C --> D["参与战斗查询"]
    D --> E{"是否退出游戏世界"}
    E -->|否| D
    E -->|是| F["EndPlay"]
    F --> G["从注册表注销"]
    G --> H["等待后续对象清理"]
```

---

## 6.5 为什么使用 TWeakObjectPtr

这是非常重要的面试知识点。

战斗管理器通常只需要知道当前有哪些战斗对象，无需通过管理器来维持这些对象的存活。

因此我们使用弱引用。

```cpp
TArray<TWeakObjectPtr<AActor>> CombatActors;
```

对比不同引用方式：

| 引用方式 | 是否阻止普通 GC 回收 | 是否支持有效性检测 |
|---|---|---|
| 未被反射跟踪的裸指针 | 否 | 可能悬空 |
| `UPROPERTY` 修饰的 `TObjectPtr` | 是 | 支持 |
| `TWeakObjectPtr` | 否 | 支持 |
| `TSoftObjectPtr` | 否 | 支持加载状态和路径查询 |

`TWeakObjectPtr` 不会阻止 UObject 的垃圾回收，可以通过 `IsValid()` 或 `Get()` 检查对象是否仍然有效。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

但需要注意：

**使用弱引用以后，仍然需要主动注销。**

原因包括：

- 对象可能已经 EndPlay，但仍未被 GC。
- 怪物可能进入对象池，仍然属于有效 UObject。
- 怪物死亡后可能保留尸体。
- World Partition 可能卸载并重新加载区域。
- 数组中可能积累大量失效条目。

尤其是流送关卡卸载时，Actor 可能经过 EndPlay 后又被重新使用。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-actor-lifecycle?utm_source=chatgpt.com)

所以需要区分三个概念。

| 概念 | 含义 |
|---|---|
| UObject 有效 | 对象仍然可以安全访问 |
| Actor 处于游戏中 | 对象仍参与当前世界的游戏逻辑 |
| 战斗单位有效 | 对象仍然存活、可选中、可攻击 |

这三个条件并不完全等价。

---

## 6.6 上万只怪物如何优化查询

前面的代码采用线性遍历。

时间复杂度为：

\[
O(N)
\]

如果场景中有 10000 个怪物，每秒查询 60 次。

单个查询者每秒就需要执行：

\[
10000\times60=600000
\]

次候选对象检查。

如果 100 个 AI 都这样搜索目标：

\[
10000\times60\times100=60000000
\]

每秒就有 6000 万次候选对象检查。

商业项目通常需要引入空间加速结构。

| 数据结构 | 主要应用 |
|---|---|
| Spatial Hash（空间哈希） | 大量动态怪物 |
| Uniform Grid（均匀网格） | 高频范围搜索 |
| Quadtree（四叉树） | 地面单位管理 |
| Octree（八叉树） | 三维空间查询 |
| BVH（包围体层次结构） | 空间查询与碰撞加速 |
| Dynamic AABB Tree | 动态物体碰撞粗检测 |
| UE Overlap 查询 | 利用物理场景进行候选筛选 |

例如：

```mermaid
flowchart TD
    A["技能释放"] --> B["CombatSubsystem"]
    B --> C["查询附近空间网格"]
    C --> D["得到候选目标"]
    D --> E["距离筛选"]
    E --> F["角度筛选"]
    F --> G["阵营与存活状态过滤"]
    G --> H["精确碰撞或遮挡检测"]
    H --> I["确定命中目标"]
```

这就可以和你之前学习的 BVH、Dynamic AABB Tree、Broad Phase（碰撞粗检测）结合起来。

Subsystem 负责组织查询服务，具体的查询效率由数据结构和调度策略决定。

---

# 七、ULocalPlayerSubsystem 本地玩家子系统

重要程度：★★★★★

## 7.1 基本概念

LocalPlayerSubsystem 的生命周期跟随 `ULocalPlayer`。

理解它之前，需要先区分四个类。

| 类型 | 中文名称 | 作用 |
|---|---|---|
| `ULocalPlayer` | 本地玩家 | 表示当前机器上的本地玩家 |
| `APlayerController` | 玩家控制器 | 控制角色、处理输入和网络交互 |
| `APlayerState` | 玩家状态 | 保存需要网络同步的玩家状态 |
| `APawn` | 可控制实体 | 玩家实际控制的角色或载具 |

例如：

```mermaid
flowchart TD
    A["GameInstance"]
    A --> B["LocalPlayer 0"]
    A --> C["LocalPlayer 1"]

    B --> D["输入子系统 0"]
    B --> E["UI 子系统 0"]
    B --> F["PlayerController 0"]

    C --> G["输入子系统 1"]
    C --> H["UI 子系统 1"]
    C --> I["PlayerController 1"]

    F --> J["Character 0"]
    I --> K["Character 1"]
```

即使两个玩家处于同一个 World，也可以拥有独立的输入、UI 和锁定目标。

---

## 7.2 适合管理什么

| 系统 | 主要职责 |
|---|---|
| UI 子系统 | 界面打开、关闭、层级管理 |
| 输入子系统 | 输入映射、按键配置 |
| 目标锁定子系统 | 当前本地玩家锁定目标 |
| 相机管理子系统 | 本地相机策略 |
| 玩家设置子系统 | 本地操作习惯 |
| 引导子系统 | 当前玩家的新手引导 |

---

## 7.3 UE5 Enhanced Input 增强输入系统

UE5 中最典型的 LocalPlayerSubsystem 实例就是：

```cpp
UEnhancedInputLocalPlayerSubsystem
```

例如：

```cpp
#include "EnhancedInputSubsystems.h"
#include "Engine/LocalPlayer.h"

void AMyPlayerController::BeginPlay()
{
    Super::BeginPlay();

    // 获取本地玩家
    ULocalPlayer* LocalPlayer = GetLocalPlayer();

    if (!LocalPlayer)
    {
        return;
    }

    // 获取增强输入子系统
    UEnhancedInputLocalPlayerSubsystem* InputSystem =
        LocalPlayer->GetSubsystem<
            UEnhancedInputLocalPlayerSubsystem>();

    if (InputSystem && DefaultMappingContext)
    {
        // 添加默认输入映射
        // 第二个参数表示优先级
        InputSystem->AddMappingContext(
            DefaultMappingContext,
            0
        );
    }
}
```

这段示例假设已经定义了 `DefaultMappingContext` 并配置 EnhancedInput 模块。

为什么 Enhanced Input 需要放在 LocalPlayerSubsystem？

因为不同本地玩家可能拥有不同的：

- 键盘和手柄输入。
- 按键映射。
- 当前操作模式。
- 输入优先级。
- 操作设置。

例如一个玩家正在打开背包，另一个玩家仍然可以正常操作战斗角色。

---

## 7.4 动作游戏的目标锁定系统设计

目标锁定实际上非常适合拆分为两个子系统。

| 子系统 | 职责 |
|---|---|
| `UCombatWorldSubsystem` | 管理当前世界所有战斗候选对象 |
| `ULockOnSubsystem` | 管理当前本地玩家的锁定目标 |

```mermaid
flowchart TD
    A["玩家按下锁定键"]
    A --> B["LockOnSubsystem"]
    B --> C["CombatWorldSubsystem"]
    C --> D["附近可攻击目标"]
    D --> E["距离与屏幕位置评分"]
    E --> F["遮挡和有效性检查"]
    F --> G["选择最佳目标"]
    G --> H["保存当前锁定目标"]
    H --> I["通知相机与 UI"]
```

锁定目标可以使用弱引用保存。

```cpp
UCLASS()
class MYGAME_API ULockOnSubsystem
    : public ULocalPlayerSubsystem
{
    GENERATED_BODY()

public:

    void SetLockTarget(AActor* Target)
    {
        CurrentTarget = Target;
    }

    AActor* GetLockTarget() const
    {
        return CurrentTarget.Get();
    }

    void ClearLockTarget()
    {
        CurrentTarget.Reset();
    }

private:

    TWeakObjectPtr<AActor> CurrentTarget;
};
```

这里需要特别注意：

LocalPlayerSubsystem 可能跨地图存在，而锁定目标属于旧 World。

换地图、目标死亡或者玩家切换控制角色时，需要清理或者重新验证锁定目标。

`ULocalPlayerSubsystem` 还提供了 `PlayerControllerChanged()` 回调，可以用于处理本地玩家更换控制器的情况。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Subsystems/ULocalPlayerSubsystem/PlayerControllerChanged?application_version=5.5\&utm_source=chatgpt.com)

---

# 八、UEngineSubsystem 引擎子系统

重要程度：★★★

它的作用域属于 `UEngine`。

一般用于跨多个游戏实例的引擎级功能。

例如：

- 性能数据采集。
- 全局调试系统。
- 引擎级插件服务。
- 通用分析系统。
- 引擎级资源统计。

## 8.1 实现方式

```cpp
#include "Subsystems/EngineSubsystem.h"

UCLASS()
class MYGAME_API UPerformanceSubsystem
    : public UEngineSubsystem
{
    GENERATED_BODY()

public:

    virtual void Initialize(
        FSubsystemCollectionBase& Collection) override;

    virtual void Deinitialize() override;
};
```

获取方式：

```cpp
if (GEngine)
{
    UPerformanceSubsystem* PerformanceSystem =
        GEngine->GetEngineSubsystem<UPerformanceSubsystem>();
}
```

## 8.2 为什么不建议将普通战斗逻辑放在这里

在编辑器中运行多个 PIE 游戏实例时，可能出现以下结构。

```mermaid
flowchart TD
    A["同一个 UEngine"]
    A --> B["EngineSubsystem"]
    A --> C["PIE 客户端 A"]
    A --> D["PIE 客户端 B"]

    C --> E["GameInstance A"]
    D --> F["GameInstance B"]

    E --> G["World A"]
    F --> H["World B"]
```

同一进程中的多个 PIE 游戏实例可能共享同一份 EngineSubsystem。

如果在这里保存：

```cpp
TArray<AActor*> AllMonsters;
```

就容易发生多个 World 数据混在一起的问题。

因此普通游戏业务优先考虑更具体的生命周期。

---

# 九、UEditorSubsystem 编辑器子系统

重要程度：★★

主要用于编辑器工具开发，在打包后的普通游戏运行环境中不应依赖它。

适合实现：

- 批量资源检查。
- 动画资源检查。
- 配置表校验。
- 资源命名规范检查。
- 材质批量处理。
- 关卡检查工具。
- 技能编辑器辅助功能。

例如：

```cpp
UCLASS()
class UAssetCheckSubsystem
    : public UEditorSubsystem
{
    GENERATED_BODY()

public:

    UFUNCTION(BlueprintCallable)
    void CheckAllSkillAssets();
};
```

获取方式：

```cpp
#if WITH_EDITOR

if (GEditor)
{
    UAssetCheckSubsystem* CheckSystem =
        GEditor->GetEditorSubsystem<UAssetCheckSubsystem>();
}

#endif
```

商业项目中，通常将这类代码放在独立的 Editor 模块里，避免运行时模块依赖编辑器模块。

---

# 十、Subsystem 底层源码原理 ★★★★★

接下来进入最值得中高级面试准备的部分。

## 10.1 核心源码位置

UE5 中主要查看以下源码文件。

| 源码文件 | 作用 |
|---|---|
| `Subsystem.h` | 子系统基类 |
| `Subsystem.cpp` | 子系统基础实现 |
| `SubsystemCollection.h` | 子系统集合定义 |
| `SubsystemCollection.cpp` | 子系统创建、查询、初始化和清理 |
| `GameInstanceSubsystem.h` | 游戏实例子系统 |
| `WorldSubsystem.h` | 世界子系统 |
| `WorldSubsystem.cpp` | 世界子系统生命周期 |
| `LocalPlayerSubsystem.h` | 本地玩家子系统 |
| `GameInstance.cpp` | GameInstance 初始化逻辑 |
| `World.cpp` | World 初始化与清理逻辑 |
| `LocalPlayer.cpp` | 本地玩家生命周期 |

主要目录：

```cpp
Engine/Source/Runtime/Engine/Public/Subsystems/

Engine/Source/Runtime/Engine/Private/Subsystems/
```

下面的源码采用简化形式讲解核心逻辑，具体实现会随 UE5 小版本变化。

---

## 10.2 USubsystem 基类

核心结构可以简化理解为：

```cpp
UCLASS(Abstract)
class USubsystem : public UObject
{
    GENERATED_BODY()

public:

    // 判断是否应该创建此子系统
    virtual bool ShouldCreateSubsystem(
        UObject* Outer) const;

    // 初始化
    virtual void Initialize(
        FSubsystemCollectionBase& Collection);

    // 反初始化
    virtual void Deinitialize();

private:

    // 指向所属子系统集合
    FSubsystemCollectionBase* InternalOwningSubsystem;
};
```

最核心的三个方法是：

| 方法 | 作用 |
|---|---|
| `ShouldCreateSubsystem()` | 决定是否创建实例 |
| `Initialize()` | 初始化业务 |
| `Deinitialize()` | 清理业务 |

那么问题来了。

**谁负责寻找所有 Subsystem，并自动创建这些对象？**

答案是：

```cpp
FSubsystemCollectionBase
```

---

## 10.3 FSubsystemCollectionBase 子系统集合

可以将它理解为专门管理 Subsystem 的容器。

不同的宿主对象拥有对应的子系统集合。

```mermaid
flowchart TD
    A["UGameInstance"]

    A --> B["SubsystemCollection"]

    B --> C["SubsystemMap"]
    B --> D["SubsystemArrayMap"]

    C --> E["UResourceSubsystem 实例"]
    C --> F["USaveSubsystem 实例"]
    C --> G["UConfigSubsystem 实例"]
```

其核心数据结构大致如下。

```cpp
class FSubsystemCollectionBase
{
protected:

    // 当前子系统集合支持的基类
    UClass* BaseType;

    // 集合所属对象
    UObject* Outer;

    // 子系统类型和实例的映射
    TMap<
        TObjectPtr<UClass>,
        TObjectPtr<USubsystem>
    > SubsystemMap;

    // 按基类或接口查询多个子系统时使用的缓存
    // 具体容器类型随引擎版本可能存在差异
    // SubsystemArrayMap
};
```

其中最重要的是：

```cpp
SubsystemMap
```

它保存了具体类型和子系统实例之间的映射关系。

| Key | Value |
|---|---|
| `UResourceSubsystem::StaticClass()` | 资源子系统实例 |
| `USaveSubsystem::StaticClass()` | 存档子系统实例 |
| `UConfigSubsystem::StaticClass()` | 配置子系统实例 |
| `UQuestSubsystem::StaticClass()` | 任务子系统实例 |

引擎的子系统集合还提供 `AddReferencedObjects()`，负责向 GC 系统报告集合持有的对象引用。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FSubsystemCollectionBase?utm_source=chatgpt.com)

---

# 十一、Subsystem 如何自动创建

## 11.1 GameInstanceSubsystem 创建调用流程

以 `UGameInstanceSubsystem` 为例。

可以将核心调用链理解为：

```mermaid
flowchart TD
    A["创建 UGameInstance"]
    A --> B["UGameInstance::Init"]
    B --> C["SubsystemCollection.Initialize"]
    C --> D["查找已加载的子系统派生类"]
    D --> E["遍历具体子系统类型"]
    E --> F{"是否允许创建"}
    F -->|否| G["跳过该类型"]
    F -->|是| H["NewObject 创建实例"]
    H --> I["加入 SubsystemMap"]
    I --> J["调用 Initialize"]
```

基本过程如下。

### 第一步：宿主初始化自己的子系统集合

```cpp
void UGameInstance::Init()
{
    // 其他初始化工作

    SubsystemCollection.Initialize(this);
}
```

这里的 `this` 就是当前 `UGameInstance`。

---

### 第二步：查找子系统派生类

引擎可以通过反射系统找到当前已注册的派生类型。

简化逻辑：

```cpp
TArray<UClass*> SubsystemClasses;

GetDerivedClasses(
    UGameInstanceSubsystem::StaticClass(),
    SubsystemClasses,
    true
);
```

假设项目中存在：

```cpp
UResourceSubsystem

USaveSubsystem

UConfigSubsystem
```

它们都继承自：

```cpp
UGameInstanceSubsystem
```

那么引擎就能够发现这些已经加载并注册到反射系统中的类型。

这里需要注意，尚未加载的蓝图资源或模块中的类未必会被发现。

---

### 第三步：判断是否应该创建

```cpp
// 简化逻辑

if (SubsystemClass->HasAnyClassFlags(CLASS_Abstract))
{
    // 抽象类无需创建实例
    return;
}

const USubsystem* CDO =
    SubsystemClass->GetDefaultObject<USubsystem>();

if (!CDO->ShouldCreateSubsystem(Outer))
{
    return;
}
```

这里涉及你之前学习过的 **CDO（Class Default Object，类默认对象）**。

由于此时子系统实例还没有创建，引擎通过 CDO 调用 `ShouldCreateSubsystem()` 来判断是否允许创建。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Subsystems/USubsystem/ShouldCreateSubsystem?application_version=5.5\&utm_source=chatgpt.com)

这一点非常重要。

---

### 第四步：创建子系统对象

```cpp
USubsystem* Subsystem =
    NewObject<USubsystem>(
        Outer,
        SubsystemClass
    );
```

对应关系如下。

| 子系统 | Outer |
|---|---|
| GameInstanceSubsystem | UGameInstance |
| WorldSubsystem | UWorld |
| LocalPlayerSubsystem | ULocalPlayer |
| EngineSubsystem | UEngine |
| EditorSubsystem | 对应编辑器宿主 |

---

### 第五步：注册并初始化

```cpp
// 简化示意

SubsystemMap.Add(
    SubsystemClass,
    Subsystem
);

Subsystem->Initialize(*this);
```

从此以后，其他对象就能够通过对应集合查询它。

注意，集合中已经能查到某个实例时，该实例的初始化工作也可能还在执行，初始化依赖需要通过专门的机制管理。

---

# 十二、GetSubsystem 底层是怎么实现的

重要程度：★★★★★

我们经常写：

```cpp
UCombatWorldSubsystem* CombatSystem =
    GetWorld()->GetSubsystem<UCombatWorldSubsystem>();
```

很多人会误以为它每次调用都需要遍历所有 UObject。

实际上，普通的具体类型查询主要通过子系统集合进行查找。

## 12.1 简化调用链

```mermaid
flowchart TD
    A["GetWorld"]
    A --> B["GetSubsystem"]
    B --> C["取得子系统 StaticClass"]
    C --> D["GetSubsystemInternal"]
    D --> E["查询 SubsystemMap"]
    E --> F{"是否找到"}
    F -->|是| G["返回已有实例"]
    F -->|否| H["按类型规则查询或返回空"]
```

简化代码：

```cpp
template<typename T>
T* GetSubsystem() const
{
    UClass* Class = T::StaticClass();

    USubsystem* Instance =
        SubsystemCollection.GetSubsystemInternal(Class);

    return Cast<T>(Instance);
}
```

内部具体类型查询可以简化为：

```cpp
USubsystem* GetSubsystemInternal(
    UClass* SubsystemClass) const
{
    return SubsystemMap.FindRef(SubsystemClass);
}
```

实际源码还会处理派生类型查询和相关缓存。

---

## 12.2 时间复杂度

由于核心查询使用 `TMap`，普通具体类型查询的平均时间复杂度是：

\[
O(1)
\]

它无需每次都执行：

```cpp
GetAllActorsOfClass()
```

也无需重新执行：

```cpp
NewObject()
```

因此日常调用 `GetSubsystem()` 通常开销较小。

如果处于大量对象的高频 Tick 中，可以提前缓存。

```cpp
// 宿主是UObject时
UPROPERTY(Transient)
TObjectPtr<UCombatWorldSubsystem> CombatSystem;
```

初始化：

```cpp
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    CombatSystem =
        GetWorld()->GetSubsystem<UCombatWorldSubsystem>();
}
```

如果缓存对象的生命周期可能长于子系统，则建议使用弱引用并在世界变化时重新获取。

```cpp
TWeakObjectPtr<UCombatWorldSubsystem> CombatSystem;
```

---

# 十三、ShouldCreateSubsystem 创建条件控制

重要程度：★★★★☆

并非所有子系统都需要在所有环境中创建。

例如：

- 专用服务器无需创建本地 UI 系统。
- 编辑器预览世界无需创建完整战斗系统。
- 某些服务只需要在服务器创建。
- 某些调试子系统只需要在开发环境创建。

可以重写：

```cpp
virtual bool ShouldCreateSubsystem(
    UObject* Outer) const override;
```

## 13.1 限制 World 类型

```cpp
bool UCombatWorldSubsystem::ShouldCreateSubsystem(
    UObject* Outer) const
{
    // 保留父类的创建条件
    if (!Super::ShouldCreateSubsystem(Outer))
    {
        return false;
    }

    // 从参数获取当前World
    const UWorld* World = Cast<UWorld>(Outer);

    if (!World)
    {
        return false;
    }

    return World->IsGameWorld();
}
```

对于 WorldSubsystem，如果仅仅需要限制世界类型，更推荐直接重写：

```cpp
bool UCombatWorldSubsystem::DoesSupportWorldType(
    const EWorldType::Type WorldType) const
{
    return WorldType == EWorldType::Game ||
           WorldType == EWorldType::PIE;
}
```

常见的 World 类型如下。

| WorldType | 含义 |
|---|---|
| Game | 游戏运行世界 |
| PIE | 编辑器中运行游戏 |
| Editor | 编辑器世界 |
| EditorPreview | 编辑器预览世界 |
| GamePreview | 游戏预览世界 |
| Inactive | 未激活世界 |

默认情况下，WorldSubsystem 支持 Game、PIE 和 Editor 等世界，因此战斗类子系统需要特别留意编辑器环境。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UWorldSubsystem/DoesSupportWorldType?lang=en-US\&utm_source=chatgpt.com)

---

## 13.2 为什么不能直接使用 GetWorld

以下写法存在问题。

```cpp
bool UMySubsystem::ShouldCreateSubsystem(
    UObject* Outer) const
{
    // 错误思路
    return GetWorld()->IsGameWorld();
}
```

因为此时调用方法的对象是 CDO。

真正的子系统实例还没有创建。

因此应该使用传入的 `Outer` 获取上下文。

```cpp
const UWorld* World = Cast<UWorld>(Outer);
```

另外，部分 World 在初始化早期网络驱动尚未完全建立。如果业务依赖最终的服务器或客户端身份，应在网络环境就绪后再检查 `NetMode`，避免仅凭过早的判断决定子系统是否存在。

---

# 十四、Subsystem 初始化顺序与依赖关系

重要程度：★★★★★

假设项目中存在三个子系统。

- ConfigSubsystem，配置管理。
- ResourceSubsystem，资源管理。
- SkillSubsystem，技能管理。

依赖关系是：

```mermaid
flowchart TD
    A["ConfigSubsystem 配置系统"]
    A --> B["ResourceSubsystem 资源系统"]
    B --> C["SkillSubsystem 技能系统"]
```

配置系统需要先初始化，资源系统才能读取配置，技能系统才能进一步使用资源系统。

如果没有明确声明初始化依赖，就可能出现资源系统初始化时，配置系统尚未初始化完成的情况。

## 14.1 InitializeDependency

UE 提供了：

```cpp
Collection.InitializeDependency<T>();
```

例如：

```cpp
void UResourceSubsystem::Initialize(
    FSubsystemCollectionBase& Collection)
{
    Super::Initialize(Collection);

    // 确保配置子系统已经初始化
    UConfigSubsystem* ConfigSystem =
        Collection.InitializeDependency<
            UConfigSubsystem>();

    if (!ConfigSystem)
    {
        return;
    }

    // 此时可以读取已经同步初始化好的配置
    LoadResourceConfig();
}
```

技能系统：

```cpp
void USkillSubsystem::Initialize(
    FSubsystemCollectionBase& Collection)
{
    Super::Initialize(Collection);

    // 确保资源系统已经初始化
    UResourceSubsystem* ResourceSystem =
        Collection.InitializeDependency<
            UResourceSubsystem>();

    if (!ResourceSystem)
    {
        return;
    }

    InitSkillData();
}
```

## 14.2 使用限制

`InitializeDependency()` 有两个重要限制。

- 只能在子系统的 `Initialize()` 初始化期间调用。
- 只能管理同一个子系统集合内的初始化依赖。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FSubsystemCollectionBase/InitializeDependency?utm_source=chatgpt.com)

例如：

| 依赖关系 | 是否可以使用 |
|---|---|
| GameInstanceSubsystem → GameInstanceSubsystem | 可以 |
| WorldSubsystem → 同一 WorldSubsystem 集合 | 可以 |
| LocalPlayerSubsystem → 同一 LocalPlayerSubsystem 集合 | 可以 |
| WorldSubsystem → GameInstanceSubsystem | 不可以 |
| LocalPlayerSubsystem → WorldSubsystem | 不可以 |

跨集合的依赖通常通过获取对应宿主、状态检查、事件通知等方式实现。

---

## 14.3 初始化完成是否意味着资源加载完成

这是一个非常容易忽略的问题。

假设资源子系统初始化时启动了异步加载。

```cpp
void UResourceSubsystem::Initialize(
    FSubsystemCollectionBase& Collection)
{
    Super::Initialize(Collection);

    // 启动异步加载请求
    RequestAsyncLoad();
}
```

此时另一个子系统调用：

```cpp
Collection.InitializeDependency<UResourceSubsystem>();
```

只能保证对应的同步初始化过程已经执行，无法保证异步任务完成。

因此项目中可以增加明确的状态。

```cpp
enum class ESystemState : uint8
{
    Uninitialized,  // 尚未初始化
    Loading,        // 加载中
    Ready,          // 已就绪
    Failed          // 初始化失败
};
```

配合事件通知：

```cpp
DECLARE_MULTICAST_DELEGATE(FOnResourceReady);
```

```mermaid
flowchart TD
    A["ResourceSubsystem.Initialize"]
    A --> B["启动异步加载"]
    B --> C["Initialize 返回"]
    C --> D["其他子系统继续初始化"]
    B --> E["资源加载完成"]
    E --> F["状态设置为 Ready"]
    F --> G["广播 OnResourceReady"]
    G --> H["技能系统开始使用资源"]
```

实际项目中，系统初始化完成和业务数据就绪是两个需要分别管理的阶段。

---

# 十五、WorldSubsystem 完整生命周期 ★★★★★

WorldSubsystem 比普通 Subsystem 提供了更多生命周期回调。

以 UE5 较新版本提供的接口为例。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UWorldSubsystem?application_version=5.8\&utm_source=chatgpt.com)

| 方法 | 调用时机 |
|---|---|
| `ShouldCreateSubsystem()` | 创建实例之前 |
| `Initialize()` | 子系统初始化 |
| `PostInitialize()` | 当前世界的 WorldSubsystem 初始化完成后 |
| `OnWorldBeginPlay()` | 世界即将开始游戏 |
| `OnWorldComponentsUpdated()` | 世界组件更新时 |
| `OnWorldEndPlay()` | 世界即将结束游戏 |
| `PreDeinitialize()` | WorldSubsystem 集合即将反初始化 |
| `Deinitialize()` | 子系统反初始化 |

不同 UE5 小版本提供的回调可能有所不同。

典型游戏世界的主要生命周期如下。

```mermaid
flowchart TD
    A["ShouldCreateSubsystem"]
    A --> B["创建子系统实例"]
    B --> C["Initialize"]
    C --> D["PostInitialize"]
    D --> E["OnWorldBeginPlay"]
    E --> F["场景 Actor 开始 BeginPlay"]
    F --> G["游戏运行"]
    G --> H["OnWorldEndPlay"]
    H --> I["世界结束与 Actor 清理"]
    I --> J["PreDeinitialize"]
    J --> K["Deinitialize"]
    K --> L["后续 GC 回收"]
```

该图用于说明主要阶段，动态加入的子系统、流送 Actor 以及特殊世界销毁路径可能有所不同。

---

## 15.1 Initialize 和 OnWorldBeginPlay 的区别

### Initialize

适合执行：

- 初始化数据结构。
- 创建内部管理对象。
- 声明初始化依赖。
- 读取基础配置。
- 初始化内部状态。

```cpp
void UCombatWorldSubsystem::Initialize(
    FSubsystemCollectionBase& Collection)
{
    Super::Initialize(Collection);

    CombatActors.Reserve(1000);
}
```

### OnWorldBeginPlay

适合执行：

- 开始当前世界的业务逻辑。
- 启动定时任务。
- 建立与当前游戏世界有关的事件监听。
- 初始化需要世界进入游戏阶段的系统。

```cpp
void UCombatWorldSubsystem::OnWorldBeginPlay(
    UWorld& InWorld)
{
    Super::OnWorldBeginPlay(InWorld);

    UE_LOG(
        LogTemp,
        Log,
        TEXT("当前世界开始游戏")
    );
}
```

### 一个非常重要的细节

`OnWorldBeginPlay()` 通常发生在世界开始游戏并向场景 Actor 分发 BeginPlay 之前。

因此不能认为：

```cpp
OnWorldBeginPlay()
```

执行时所有怪物已经完成了：

```cpp
AMonsterCharacter::BeginPlay()
```

如果怪物通过 BeginPlay 注册到战斗子系统，那么在 `OnWorldBeginPlay()` 中查询注册表时，结果可能仍然为空。

推荐使用 Actor 主动注册和事件通知机制。

---

# 十六、UTickableWorldSubsystem 支持 Tick 的子系统

重要程度：★★★★★

## 16.1 普通 Subsystem 默认没有 Tick

以下写法无法让普通 WorldSubsystem 自动逐帧执行。

```cpp
class UMySubsystem : public UWorldSubsystem
{
    void Tick(float DeltaTime);
};
```

如果需要 Tick，可以继承：

```cpp
UTickableWorldSubsystem
```

它继承了：

```cpp
UWorldSubsystem

FTickableGameObject
```

默认实现会在初始化后开始参与 Tick 调度，并在反初始化时停止。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Subsystems/UTickableWorldSubsystem?application_version=5.5\&utm_source=chatgpt.com)

## 16.2 C++ 实现

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Subsystems/WorldSubsystem.h"
#include "CombatTickSubsystem.generated.h"

UCLASS()
class MYGAME_API UCombatTickSubsystem
    : public UTickableWorldSubsystem
{
    GENERATED_BODY()

public:

    virtual void Initialize(
        FSubsystemCollectionBase& Collection) override;

    virtual void Deinitialize() override;

    // 每帧更新
    virtual void Tick(float DeltaTime) override;

    // 是否需要执行Tick
    virtual bool IsTickable() const override;

    // 性能统计标识
    virtual TStatId GetStatId() const override;

    void SetCombatActive(bool bActive)
    {
        bCombatActive = bActive;
    }

private:

    bool bCombatActive = false;

    float AccumulatedTime = 0.0f;
};
```

源文件：

```cpp
#include "CombatTickSubsystem.h"

void UCombatTickSubsystem::Initialize(
    FSubsystemCollectionBase& Collection)
{
    // 必须保留父类初始化逻辑
    Super::Initialize(Collection);

    bCombatActive = false;
}

void UCombatTickSubsystem::Deinitialize()
{
    bCombatActive = false;

    Super::Deinitialize();
}

bool UCombatTickSubsystem::IsTickable() const
{
    // 保留父类判断
    // 仅在战斗状态下执行更新
    return Super::IsTickable() && bCombatActive;
}

void UCombatTickSubsystem::Tick(float DeltaTime)
{
    AccumulatedTime += DeltaTime;

    // 每0.1秒执行一次低频更新
    if (AccumulatedTime >= 0.1f)
    {
        AccumulatedTime =
            FMath::Fmod(AccumulatedTime, 0.1f);

        // 更新怪物仇恨
        // 更新附近目标列表
        // 执行低频战斗逻辑
    }
}

TStatId UCombatTickSubsystem::GetStatId() const
{
    RETURN_QUICK_DECLARE_CYCLE_STAT(
        UCombatTickSubsystem,
        STATGROUP_Tickables
    );
}
```

该示例采用低频更新策略，掉帧时会合并部分更新，适用于允许降频的业务。

---

## 16.3 Tick 的底层机制

`UTickableWorldSubsystem` 通过 `FTickableGameObject` 参与游戏线程的 Tick 调度。

可以简化理解为：

```mermaid
flowchart TD
    A["游戏线程更新"]
    A --> B["World Tick"]
    B --> C["TickableGameObject 调度"]
    C --> D["筛选对应世界的对象"]
    D --> E["IsTickable 判断"]
    E --> F{"是否需要更新"}
    F -->|是| G["Tick DeltaTime"]
    F -->|否| H["跳过"]
```

需要注意，它与 Actor 的 `PrimaryActorTick` 属于不同的调度机制。

对于需要严格控制执行顺序的系统，例如：

- 骨骼动画更新后的武器检测。
- 物理模拟前后的逻辑。
- 指定 Actor 更新之后的逻辑。

需要考虑使用 `FTickFunction`、TickGroup、TickPrerequisite 或对应的引擎回调。

普通 TickableWorldSubsystem 并不能直接保证这些精确的执行依赖。

---

## 16.4 商业项目如何优化 Tick

一个常见问题是大量怪物都开启 Tick。

```cpp
void AMonster::Tick(float DeltaTime)
{
    UpdateTarget();
    UpdateAI();
    UpdateThreat();
    UpdateLOD();
}
```

如果有 10000 只怪物，就可能有大量独立 Tick 调度和重复查询。

可以考虑将部分逻辑集中到 Subsystem 中进行分级、分帧处理。

```mermaid
flowchart TD
    A["MonsterSubsystem"]
    A --> B["高优先级怪物"]
    A --> C["中优先级怪物"]
    A --> D["低优先级怪物"]
    A --> E["休眠怪物"]

    B --> F["每帧更新"]
    C --> G["每 0.1 秒更新"]
    D --> H["每 0.5 秒更新"]
    E --> I["事件唤醒"]
```

示例更新频率：

| 对象 | 更新频率 | 典型逻辑 |
|---|---|---|
| 当前战斗 Boss | 每帧 | 核心战斗逻辑 |
| 近距离战斗怪物 | 30～60Hz | 战斗表现 |
| 普通附近怪物 | 10～20Hz | AI 决策 |
| 远距离怪物 | 2～5Hz | 简化行为 |
| 休眠怪物 | 事件触发 | 激活检测 |

上述数值属于示例，需要根据实际性能测试和游戏设计调整。

集中管理也不会自动消除计算成本，真正的优化来自减少更新数量、空间筛选、数据局部性以及分帧调度。

---

# 十七、Subsystem 和 GC 垃圾回收机制

重要程度：★★★★★

## 17.1 Subsystem 为什么不会被 GC 回收

因为 Subsystem 实例会被所属的子系统集合持有，而集合会向 GC 系统报告这些引用。

简化引用关系：

```mermaid
flowchart TD
    A["GC 可达的宿主对象"]
    A --> B["SubsystemCollection"]
    B --> C["SubsystemMap"]
    C --> D["ResourceSubsystem"]
    C --> E["SaveSubsystem"]
    C --> F["CombatSubsystem"]

    D --> G["资源强引用"]
    G --> H["动画资源"]
    G --> I["特效资源"]
```

只要相应的引用链仍然有效，GC 就能够追踪到这些对象。

这里需要特别注意：

**Outer 关系本身不能完全替代 GC 强引用管理。**

真正保证 Subsystem 被 GC 正确追踪的是集合维护的引用及其 GC 引用收集机制。

通常无需给 Subsystem 手动调用：

```cpp
AddToRoot();
```

否则可能使对象在应该退出时仍然被保留。

---

## 17.2 Deinitialize 和析构函数有什么区别

```cpp
void UMySubsystem::Deinitialize()
{
    // 清理业务
}
```

和：

```cpp
~UMySubsystem()
{
}
```

二者区别如下。

| 对比 | Deinitialize | 析构函数 |
|---|---|---|
| 调用机制 | 子系统生命周期管理 | UObject 销毁过程 |
| 调用时机 | 子系统退出服务时 | 对象实际销毁阶段 |
| 解除委托 | 推荐 | 通常太晚 |
| 停止定时器 | 推荐 | 通常太晚 |
| 清理业务引用 | 推荐 | 不建议依赖 |
| 释放底层 C++ 资源 | 可以 | 可以配合 RAII |

正确的生命周期设计：

```cpp
void UMySubsystem::Deinitialize()
{
    // 1. 停止调度
    // 2. 解除委托
    // 3. 取消异步请求
    // 4. 清理对象池
    // 5. 释放资源引用
    // 6. 清理缓存

    Super::Deinitialize();
}
```

---

## 17.3 异步回调中的生命周期问题

以下写法非常危险。

```cpp
// 异步操作捕获裸this
StartAsyncTask(
    [this]()
    {
        UpdateData();
    }
);
```

如果异步操作执行期间发生切换地图，WorldSubsystem 可能已经退出服务，甚至被 GC 回收。

可以使用弱引用。

```cpp
TWeakObjectPtr<UMySubsystem> WeakThis(this);

StartAsyncTask(
    [WeakThis]()
    {
        // 假设此回调已经切换到游戏线程
        if (UMySubsystem* Self = WeakThis.Get())
        {
            Self->UpdateData();
        }
    }
);
```

更完整的方案还应具备：

- 在 Deinitialize 中取消异步操作。
- 检查子系统是否仍处于服务状态。
- 必要时检查请求版本或 World 身份。
- 在 Game Thread（游戏线程）访问与修改普通 UObject 状态。

因为对象仍然有效，并不能保证对象尚未执行过 Deinitialize。

---

# 十八、Subsystem 和网络同步 ★★★★★

这是多人游戏开发中非常容易出错的地方。

## 18.1 Subsystem 是否支持自动网络复制

**默认不支持。**

Subsystem 继承自 UObject，没有直接获得 Actor 的网络复制通道和所有权机制。

假设存在一个专用服务器和两个客户端。

```mermaid
flowchart TD
    A["专用服务器"]
    B["客户端 A"]
    C["客户端 B"]

    A --> D["服务器 CombatSubsystem"]
    B --> E["客户端 A CombatSubsystem"]
    C --> F["客户端 B CombatSubsystem"]

    D --> G["服务器战斗数据"]
    E --> H["客户端 A 本地数据"]
    F --> I["客户端 B 本地数据"]
```

上面三个 CombatSubsystem 是相互独立的。

服务器执行：

```cpp
CombatSubsystem->BossHP = 5000;
```

客户端不会自动得到这个值。

即使写成：

```cpp
UPROPERTY(Replicated)
float BossHP;
```

也无法让普通 Subsystem 自动参与网络复制。

UE 支持通过复制 Actor 托管 UObject 子对象等方式实现 UObject 网络同步，但这需要额外的网络集成。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/replicating-uobjects-in-unreal-engine?utm_source=chatgpt.com)

---

## 18.2 正确的多人战斗架构

通常让 Subsystem 负责管理和计算，让具备网络复制能力的对象负责同步数据。

| 类 | 职责 |
|---|---|
| GameMode | 服务器权威游戏规则 |
| GameState | 全局战斗状态同步 |
| PlayerState | 玩家状态同步 |
| Character | 角色位置、运动与表现状态 |
| ActorComponent | 可复制的角色功能模块 |
| ASC | GAS 技能、属性和效果管理 |
| CombatSubsystem | 战斗调度、查询和计算 |

例如：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant P as PlayerController或ASC
    participant S as 服务端战斗子系统
    participant A as 服务端角色或ASC
    participant R as 客户端表现

    C->>P: 发起攻击请求
    P->>S: 服务器执行战斗逻辑
    S->>S: 命中检测与规则校验
    S->>A: 应用伤害
    A-->>R: 复制属性或战斗状态
    R->>R: 更新血条与受击表现
```

服务器可以在 CombatSubsystem 中处理：

```cpp
void UCombatWorldSubsystem::ApplyDamage(
    AActor* Attacker,
    AActor* Target,
    float Damage)
{
    if (!IsValid(Attacker) || !IsValid(Target))
    {
        return;
    }

    // 禁止普通客户端直接执行权威伤害
    if (GetWorld()->GetNetMode() == NM_Client)
    {
        return;
    }

    // 校验攻击距离、阵营、技能状态等

    // 调用目标ASC应用GameplayEffect
    // 通过GAS自身的复制机制同步属性
}
```

真实多人项目还必须基于服务器可信状态判断技能消耗、攻击窗口、伤害数值等条件。

---

## 18.3 不同网络模式下的实例数量

假设一个专用服务器和两个独立客户端，每个客户端各有一名本地玩家，并且各端只考虑一个正在运行的游戏世界。

| 子系统 | 专用服务器 | 客户端 A | 客户端 B |
|---|---:|---:|---:|
| GameInstanceSubsystem | 1 | 1 | 1 |
| WorldSubsystem | 1 | 1 | 1 |
| LocalPlayerSubsystem | 0 | 1 | 1 |

专用服务器没有 LocalPlayer。

因此专用服务器通常不会创建 LocalPlayerSubsystem。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/ULocalPlayer?application_version=5.5\&utm_source=chatgpt.com)

而服务器虽然存在多个 PlayerController，也不会因此为每个远程玩家创建一个 LocalPlayerSubsystem。

这是面试中很容易混淆的一点。

---

# 十九、Subsystem 与其他 UE 架构的区别

重要程度：★★★★★

## 19.1 Subsystem 和 GameInstance 的区别

| 对比 | GameInstance | GameInstanceSubsystem |
|---|---|---|
| 生命周期 | 游戏实例级 | 游戏实例级 |
| 创建方式 | 引擎创建 | 引擎自动管理 |
| 同一游戏实例数量 | 一个 GameInstance | 多种不同子系统 |
| 功能职责 | 游戏实例整体管理 | 独立业务模块 |
| 模块解耦 | 取决于设计 | 较方便 |
| 插件扩展 | 需要额外设计 | 较方便 |
| 默认网络复制 | 不支持 | 不支持 |

GameInstance 可以负责整体游戏流程，Subsystem 可以将独立功能模块拆分出去。

---

## 19.2 Subsystem 和 Actor 的区别

| 对比 | Subsystem | Actor |
|---|---|---|
| 继承 | UObject | AActor |
| 空间位置 | 默认没有 | 支持 |
| 碰撞 | 默认没有 | 通过组件支持 |
| 网络复制 | 默认没有 | 支持 |
| 生命周期 | 跟随对应宿主 | 由世界和业务管理 |
| 创建方式 | 自动管理 | SpawnActor 或场景放置 |
| Tick | 需要专门支持 | 支持 |
| 典型用途 | 系统管理 | 游戏实体 |

例如：

- 怪物本身适合 Actor。
- 怪物管理系统适合 WorldSubsystem。
- 投射物实体适合 Actor。
- 投射物调度系统适合 WorldSubsystem。

---

## 19.3 Subsystem 和 ActorComponent 的区别

| 对比 | Subsystem | ActorComponent |
|---|---|---|
| 管理范围 | 游戏实例、世界或本地玩家 | 所属 Actor |
| 实例数量 | 每个对应作用域按具体类型创建 | 可以每个 Actor 一份 |
| 网络复制 | 默认没有 | 可以跟随所属 Actor 复制 |
| 生命周期 | 跟随子系统宿主 | 通常跟随所属 Actor |
| 适用场景 | 系统级管理 | 单个对象的功能模块 |

以动作战斗游戏为例。

```mermaid
flowchart TD
    A["CombatWorldSubsystem"]
    A --> B["玩家 Character"]
    A --> C["怪物 Character"]

    B --> D["AbilitySystemComponent"]
    B --> E["HitDetectionComponent"]
    B --> F["EquipmentComponent"]

    C --> G["AbilitySystemComponent"]
    C --> H["ThreatComponent"]
    C --> I["HitReactionComponent"]
```

这里的箭头表示管理或关联关系。

- CharacterComponent 负责角色自己的功能。
- Subsystem 负责多个角色之间的公共管理和调度。

---

## 19.4 Subsystem 和普通 C++ 单例的区别

普通 C++ 单例：

```cpp
class FCombatManager
{
public:

    static FCombatManager& Get()
    {
        static FCombatManager Instance;
        return Instance;
    }
};
```

两者对比如下。

| 对比 | 普通 C++ 单例 | UE Subsystem |
|---|---|---|
| 生命周期 | 通常与静态对象或模块有关 | 引擎管理 |
| 作用域 | 通常进程或模块级 | 可按 World 等隔离 |
| 多 World 支持 | 需要自己处理 | 自然支持对应作用域 |
| PIE 多实例 | 容易混用数据 | 可以隔离 |
| GC 集成 | 需要自己处理 | 引擎提供管理机制 |
| 蓝图访问 | 需要额外封装 | 支持专门的访问节点 |
| 初始化依赖 | 手动管理 | InitializeDependency |
| 反初始化 | 手动设计 | Deinitialize |

**Subsystem 可以理解为 UE 针对不同生命周期提供的作用域单例机制。**

这里的“单例”是指同一集合内，同一个具体子系统类型通常由引擎管理一个实例。

整个进程中仍然可能存在多个同类型实例。

---

## 19.5 Subsystem 和 BlueprintFunctionLibrary 的区别

| 对比 | Subsystem | BlueprintFunctionLibrary |
|---|---|---|
| 实例对象 | 有 | 通常通过静态方法使用 |
| 保存运行时状态 | 适合 | 不适合 |
| 生命周期回调 | 有 | 没有对应实例生命周期 |
| 典型用途 | 数据管理、系统服务 | 工具函数、数学计算 |

例如：

```cpp
// 两个位置之间的距离计算
// 适合FunctionLibrary
static float CalculateDistance(
    FVector A,
    FVector B);
```

而：

```cpp
// 维护所有战斗对象
// 适合Subsystem
TArray<TWeakObjectPtr<AActor>> CombatActors;
```

---

# 二十、蓝图如何使用 Subsystem

Subsystem 支持通过专门的蓝图节点访问。

例如在 C++ 中定义：

```cpp
UCLASS()
class MYGAME_API UInventorySubsystem
    : public UGameInstanceSubsystem
{
    GENERATED_BODY()

public:

    UFUNCTION(BlueprintCallable, Category = "Inventory")
    void AddItem(int32 ItemID, int32 Count);

    UFUNCTION(BlueprintPure, Category = "Inventory")
    int32 GetItemCount(int32 ItemID) const;
};
```

编译后，在蓝图中搜索对应的子系统获取节点。

```mermaid
flowchart LR
    A["按下背包键"] --> B["Get Inventory Subsystem"]
    B --> C["Get Item Count"]
    C --> D["刷新背包 UI"]
```

UE 可以为子系统提供带类型的获取节点，减少手动类型转换。具体可调用接口由 `UFUNCTION` 等反射标记控制。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/programming-subsystems-in-unreal-engine?utm_source=chatgpt.com)

需要注意，允许蓝图调用 Subsystem 和使用纯蓝图定义并自动实例化 Subsystem 属于两个问题。

商业项目中常见做法是：

- C++ 定义具体的 Subsystem。
- C++ 实现生命周期和核心业务。
- 蓝图调用业务接口。
- 使用委托向蓝图通知状态变化。
- 通过 DataAsset 或 DataTable 提供数据配置。

如果依赖蓝图派生子系统，需要额外保证相应类在集合发现类型时已经加载。

---

# 二十一、类似鸣潮的商业动作游戏如何设计 Subsystem

下面是一套可用于 UE5 大型动作游戏的参考架构，并非《鸣潮》的实际内部源码。

## 21.1 整体架构

```mermaid
flowchart TD
    A["UE5 游戏客户端"]

    A --> B["GameInstance 层"]
    A --> C["World 层"]
    A --> D["LocalPlayer 层"]
    A --> E["Character 层"]

    B --> B1["配置与资源管理"]
    B --> B2["账号与存档管理"]
    B --> B3["任务与业务网络"]

    C --> C1["战斗与目标查询"]
    C --> C2["怪物与 AI 调度"]
    C --> C3["投射物与对象池"]

    D --> D1["输入与 UI 管理"]
    D --> D2["相机与目标锁定"]

    E --> E1["GAS 能力系统"]
    E --> E2["角色移动组件"]
    E --> E3["武器与受击组件"]
```

## 21.2 具体职责划分

### GameInstanceSubsystem 层

| 子系统 | 职责 |
|---|---|
| UConfigSubsystem | 配置加载、配置版本校验 |
| UResourceSubsystem | 角色、技能、特效资源管理 |
| ULoginSubsystem | 登录流程 |
| USaveSubsystem | 本地存档 |
| UQuestSubsystem | 跨场景任务数据 |
| UBackendSubsystem | 后端业务请求 |
| ULoadingSubsystem | 场景切换流程 |

### WorldSubsystem 层

| 子系统 | 职责 |
|---|---|
| UCombatWorldSubsystem | 战斗调度与战斗事件 |
| UTargetQuerySubsystem | 空间查询、候选目标筛选 |
| UMonsterSubsystem | 怪物注册与刷新 |
| UObjectPoolSubsystem | 场景对象池 |
| UProjectileSubsystem | 投射物更新 |
| UHitDetectionSubsystem | 攻击检测任务 |
| UAIUpdateSubsystem | AI 分级与分帧调度 |
| UInteractionSubsystem | 世界交互 |

### LocalPlayerSubsystem 层

| 子系统 | 职责 |
|---|---|
| UUISubsystem | UI 层级和界面管理 |
| ULockOnSubsystem | 当前锁定目标 |
| UCameraSubsystem | 相机模式 |
| UEnhancedInputLocalPlayerSubsystem | 输入映射 |
| UGuideSubsystem | 本地引导 |

### ActorComponent 层

| 组件 | 职责 |
|---|---|
| AbilitySystemComponent | 属性、技能、效果 |
| CharacterMovementComponent | 角色移动和网络预测 |
| EquipmentComponent | 装备、武器 |
| HitReactionComponent | 受击、击飞 |
| WeaponTraceComponent | 武器轨迹采样 |
| ComboComponent | 连招和输入缓存 |

---

## 21.3 完整的一次攻击流程

假设玩家释放一个范围斩击技能。

```mermaid
sequenceDiagram
    participant I as 输入系统
    participant G as GAS
    participant R as 资源子系统
    participant W as 战斗世界子系统
    participant T as 目标角色

    I->>G: 玩家输入技能
    G->>G: 检查冷却和消耗
    G->>R: 获取技能动画与特效资源
    R-->>G: 返回已就绪资源
    G->>G: 播放 Montage
    G->>W: 攻击窗口开始
    W->>W: 查询附近候选目标
    W->>W: 执行武器扫掠检测
    W-->>G: 返回有效命中结果
    G->>T: 服务器应用伤害效果
    T->>T: 更新属性与受击状态
```

图中省略了客户端预测和服务器请求的具体网络过程。

这套架构中，各系统各司其职。

- Subsystem 负责公共服务和跨对象调度。
- GAS 负责技能生命周期与战斗属性。
- Component 负责单个角色的功能。
- Actor 负责游戏实体。
- GameState 和 PlayerState 负责对应的网络状态。

---

# 二十二、Subsystem 高频面试题及答案

## 面试题 1：什么是 Subsystem？

★★★★★

**参考回答：**

Subsystem 是 UE 提供的一套基于 UObject 的自动实例化和生命周期管理机制。

它能够依附于 Engine、Editor、GameInstance、World 和 LocalPlayer 等对象存在。

底层通过 SubsystemCollection 管理子系统实例，并利用反射系统发现符合条件的派生类，通过 NewObject 创建实例，存储在映射容器中。

主要用于实现模块解耦、管理器功能和统一生命周期管理。

---

## 面试题 2：Subsystem 是单例吗？

★★★★★

从设计模式角度可以理解为作用域单例。

同一个 World 中，同一个具体类型的 WorldSubsystem 通常只有一个由集合管理的实例。

假设有三个独立游戏 World，就可能存在三个同类型的 WorldSubsystem 实例。

因此必须结合宿主对象和作用域来判断实例数量。

---

## 面试题 3：GameInstanceSubsystem 和 WorldSubsystem 有什么区别？

★★★★★

核心区别是生命周期。

GameInstanceSubsystem 跟随游戏实例，可以跨地图保存状态，适合管理资源、存档、配置、账号等功能。

WorldSubsystem 跟随当前世界，在世界清理时进行反初始化，适合管理怪物、战斗单位、投射物和场景对象池。

---

## 面试题 4：Subsystem 是如何自动创建的？

★★★★★

主要过程如下。

1. 宿主对象初始化自己的 SubsystemCollection。
2. 通过反射系统查找已加载的子系统派生类。
3. 排除抽象类等不符合条件的类型。
4. 通过 CDO 调用 ShouldCreateSubsystem。
5. 使用 NewObject 创建实例。
6. 将实例加入 SubsystemMap。
7. 调用 Initialize 完成初始化。

---

## 面试题 5：GetSubsystem 每次都会创建新对象吗？

★★★★★

不会。

正常情况下，子系统在对应集合初始化时已经创建完成。

`GetSubsystem()` 主要负责通过类型查询已有实例，对于具体类型通常通过 TMap 进行查找，平均时间复杂度为 O(1)。

如果子系统没有创建，可能返回 nullptr。

---

## 面试题 6：Subsystem 为什么不会被 GC 回收？

★★★★★

因为所属的 SubsystemCollection 会维护子系统实例引用，并通过 GC 引用收集机制让这些对象保持可达。

当集合清理并释放引用，且不存在其他有效强引用时，子系统对象才可能在后续 GC 中被回收。

通常不需要手动 AddToRoot。

---

## 面试题 7：如何控制 Subsystem 的初始化顺序？

★★★★★

通过：

```cpp
Collection.InitializeDependency<UConfigSubsystem>();
```

确保依赖的同集合子系统先完成初始化。

需要避免循环依赖，并且额外处理异步资源是否已经加载完成的问题。

---

## 面试题 8：普通 Subsystem 如何实现 Tick？

★★★★★

对于 WorldSubsystem，可以继承：

```cpp
UTickableWorldSubsystem
```

并根据需要重写：

```cpp
Tick()

IsTickable()

GetStatId()
```

其他类型的子系统也可以根据需求结合 `FTickableGameObject`、Ticker 或 TimerManager 实现周期性调度。

如果只是低频任务，还应考虑事件或者定时器驱动。

---

## 面试题 9：Subsystem 能直接进行网络同步吗？

★★★★★

普通 Subsystem 默认没有 Actor 的复制通道与网络所有权。

通常由 Subsystem 负责业务逻辑和数据管理，通过 PlayerController、GameState、PlayerState、ActorComponent 或 GAS 的复制机制完成同步。

---

## 面试题 10：为什么 ShouldCreateSubsystem 中不能依赖实例状态？

★★★★☆

因为该方法在实际子系统实例创建之前，通过 CDO 调用。

此时不能假设 `this` 已经是具有正确游戏世界上下文的实际实例。

应该使用传入的 Outer 获取宿主信息。

---

## 面试题 11：World Partition 加载新区域会重新创建 WorldSubsystem 吗？

★★★★★

通常不会。

World Partition 将一个持续存在的世界划分为多个可以动态加载和卸载的区域。只要对应的 UWorld 没有被替换，原来的 WorldSubsystem 就会继续存在。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/world-partition-in-unreal-engine?lang=es-MX\&utm_source=chatgpt.com)

因此需要处理区域对象的动态注册与注销。

---

## 面试题 12：Subsystem 和 ActorComponent 如何选择？

★★★★★

如果功能属于单个角色，例如装备、连招、角色受击、角色技能，优先考虑 ActorComponent。

如果功能需要统一管理多个角色，例如怪物查询、战斗调度、场景对象池，优先考虑 WorldSubsystem。

如果业务需要跨地图保存，则进一步考虑 GameInstanceSubsystem。

---

# 二十三、最后总结

实际开发时，可以按照下面的流程选择。

```mermaid
flowchart TD
    A["需要实现一个功能"]
    A --> B{"是否属于单个 Actor"}

    B -->|是| C["ActorComponent"]
    B -->|否| D{"是否属于本地玩家"}

    D -->|是| E["LocalPlayerSubsystem"]
    D -->|否| F{"是否依赖当前 World"}

    F -->|是| G["WorldSubsystem"]
    F -->|否| H{"是否为游戏实例级业务"}

    H -->|是| I["GameInstanceSubsystem"]
    H -->|否| J{"是否为编辑器工具"}

    J -->|是| K["EditorSubsystem"]
    J -->|否| L["考虑 EngineSubsystem 或其他模块"]
```

对于 UE5 游戏客户端面试，最应该记住以下内容。

| 核心知识点 | 重要程度 |
|---|---|
| 五种 Subsystem 的生命周期 | ★★★★★ |
| GameInstanceSubsystem 与 WorldSubsystem 区别 | ★★★★★ |
| SubsystemCollection 底层原理 | ★★★★★ |
| SubsystemMap 与 GetSubsystem 查询 | ★★★★★ |
| InitializeDependency 初始化依赖 | ★★★★★ |
| Subsystem 和 GC 引用关系 | ★★★★★ |
| Subsystem 与网络复制 | ★★★★★ |
| UTickableWorldSubsystem | ★★★★★ |
| ShouldCreateSubsystem 与 CDO | ★★★★★ |
| World Partition 与子系统生命周期 | ★★★★☆ |
| 多人 PIE 与作用域隔离 | ★★★★☆ |
| 异步资源生命周期管理 | ★★★★★ |

**一句话总结：GameInstanceSubsystem 管跨地图业务，WorldSubsystem 管当前世界，LocalPlayerSubsystem 管本地玩家，ActorComponent 管单个实体。**

以上 C++ 为教学实现，尚未在实际 UE 工程中编译。配套交互演示已验证各操作的实例变化逻辑，采用模拟生命周期，未连接真实 UE 引擎。
