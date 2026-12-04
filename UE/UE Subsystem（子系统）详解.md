# **UE Subsystem（子系统）详解**

Subsystem（子系统）是 UE4.22 开始引入的一种**由引擎自动实例化、自动管理生命周期，并提供统一访问接口的模块化架构机制**。

在 UE5 大型商业游戏开发中，Subsystem 非常适合用于管理战斗系统、任务系统、资源加载系统、音频系统、UI 系统、存档系统等相对独立的功能模块。

对于类似《鸣潮》的动作类游戏客户端开发，Subsystem 也是游戏框架设计和面试中值得重点掌握的知识。

下面从生命周期、使用方式、底层源码、模块间依赖、实际项目架构以及高频面试问题几个方面详细介绍。

# **一、为什么需要 Subsystem？**

## **1. 传统管理器的实现方式**

假设我们需要实现一个全局战斗管理器 `BattleManager`。

传统做法一般有以下几种：

- 使用 C++ Singleton（单例模式）。
- 在 GameInstance 中创建和管理对象。
- 在 GameMode 中创建和管理对象。
- 在场景中放置一个 Manager Actor。
- 使用静态变量保存管理器实例。

例如，在 GameInstance 中集中管理各种系统：

```
UCLASS()
class UMyGameInstance : public UGameInstance
{
    GENERATED_BODY()

public:

    UPROPERTY()
    TObjectPtr<UBattleManager> BattleManager;

    UPROPERTY()
    TObjectPtr<UQuestManager> QuestManager;

    UPROPERTY()
    TObjectPtr<UAudioManager> AudioManager;

    UPROPERTY()
    TObjectPtr<UResourceManager> ResourceManager;

    UPROPERTY()
    TObjectPtr<USaveManager> SaveManager;
};
```

随着项目规模扩大，这种方式容易产生以下问题：

- GameInstance 不断膨胀，承担过多职责。
- 每个管理器都需要手动创建和销毁。
- 模块之间耦合严重。
- 不同管理器的生命周期难以统一管理。
- 插件中的功能模块不方便独立接入。
- 多 World、多玩家、PIE 编辑器测试时，传统单例容易出现实例混用。

## **2. 使用 Subsystem 后**

<img width="740" height="417" alt="image" src="https://github.com/user-attachments/assets/5a20c344-d94e-45b0-9503-7355e2512465" />

每个系统只需要继承对应的 Subsystem 基类：

```
UCLASS()
class UBattleSubsystem : public UWorldSubsystem
{
    GENERATED_BODY()
};
```

需要使用时：

```
UBattleSubsystem* BattleSystem =
    GetWorld()->GetSubsystem<UBattleSubsystem>();
```

不需要手动 `NewObject`，也不需要自己维护全局单例指针。

**Subsystem 本质上是由 UE 框架管理的、具有特定生命周期和作用域的服务对象。**

# **二、Subsystem 的类型**

UE5 中有五种主要的 Subsystem 生命周期类型，另外还有一个常用的支持 Tick 的 WorldSubsystem 派生类。

<img width="742" height="553" alt="image" src="https://github.com/user-attachments/assets/12dc6127-e789-4509-8099-62f170b69f9e" />

|子系统类型|生命周期|常见用途|
|---|---|---|
|`UEngineSubsystem`|Engine|引擎级服务、全局工具|
|`UEditorSubsystem`|Editor|编辑器工具、资产检查|
|`UGameInstanceSubsystem`|GameInstance|配置、存档、登录、账号数据|
|`UWorldSubsystem`|World|战斗管理、怪物管理、场景交互|
|`ULocalPlayerSubsystem`|LocalPlayer|输入、UI、本地玩家设置|
|`UTickableWorldSubsystem`|World|需要每帧更新的世界级系统|

对于游戏客户端开发，最常用、最需要掌握的是：

**UGameInstanceSubsystem、UWorldSubsystem、ULocalPlayerSubsystem、UTickableWorldSubsystem。**

## **1. UEngineSubsystem（引擎子系统）**

生命周期与 `UEngine` 一致，通常在同一个游戏进程内共享，不会因为切换地图、切换 GameInstance 而重新创建。

适合的功能：

- 引擎级公共服务。
- 全局性能统计。
- 引擎级设备管理。
- 不依赖具体 World 的功能。
- 通用插件服务。

### **定义方式**

```
#include "Subsystems/EngineSubsystem.h"
#include "MyEngineSubsystem.generated.h"

UCLASS()
class UMyEngineSubsystem : public UEngineSubsystem
{
    GENERATED_BODY()

public:
    virtual void Initialize(
        FSubsystemCollectionBase& Collection
    ) override;

    virtual void Deinitialize() override;
};
```

### **获取方式**

```
if (GEngine)
{
    UMyEngineSubsystem* System =
        GEngine->GetEngineSubsystem<UMyEngineSubsystem>();
}
```

注意：在 PIE（Play In Editor，编辑器内运行）中，多个游戏实例可能共享同一个 EngineSubsystem。

因此，不建议在 EngineSubsystem 中存放某个玩家的背包、战斗状态、关卡 Actor 等数据。

否则多个 PIE 客户端可能互相影响。

## **2. UGameInstanceSubsystem（游戏实例子系统）**

这是实际项目中非常常用的一种子系统。

生命周期与 `UGameInstance` 一致。

普通地图切换时，GameInstance 不会销毁，因此 GameInstanceSubsystem 通常也不会销毁。

<img width="737" height="475" alt="image" src="https://github.com/user-attachments/assets/98634138-9beb-4840-80af-02d59b873c31" />

### **常见用途**

|系统|原因|
|---|---|
|ConfigSubsystem|游戏配置需要跨地图使用|
|SaveSubsystem|存档读写不依赖具体地图|
|AccountSubsystem|登录状态需要持续保存|
|InventorySubsystem|客户端背包数据需要跨地图保留|
|ResourceSubsystem|资源加载与缓存管理|
|NetworkSubsystem|跨地图的后台服务通信|
|AudioSubsystem|跨地图背景音乐管理|

### **获取方式**

```
UGameInstance* GI = GetGameInstance();

if (GI)
{
    UConfigSubsystem* ConfigSystem =
        GI->GetSubsystem<UConfigSubsystem>();
}
```

### **特别注意**

GameInstanceSubsystem 的生命周期很长。

如果它通过强引用保存当前地图的 Actor：

```
UPROPERTY()
TObjectPtr<AActor> CachedEnemy;
```

切换地图后，如果没有正确清理引用，就可能产生失效对象访问、旧 World 引用残留等问题。

对于仅需要观察的场景对象，更适合使用：

```
// 弱引用，不阻止对象被 GC 回收
TWeakObjectPtr<AActor> CachedEnemy;
```

并在地图切换或对象销毁时清理相关状态。

## **3. UWorldSubsystem（世界子系统）**

生命周期与 `UWorld` 一致。

每个符合创建条件的 World 都会拥有自己的一份 WorldSubsystem 实例。

非常适合战斗、场景、关卡相关的功能。

<img width="740" height="278" alt="image" src="https://github.com/user-attachments/assets/4eb5900b-bd65-492d-95f8-a926172d032d" />

### **常见用途**

- BattleSubsystem：战斗管理。
- EnemySubsystem：怪物注册与查询。
- SpawnSubsystem：怪物生成管理。
- InteractionSubsystem：场景交互管理。
- TargetSubsystem：攻击目标查询。
- ProjectileSubsystem：投射物管理。
- ObjectPoolSubsystem：世界级对象池。
- AIManagerSubsystem：AI 集中调度。

### **获取方式**

```
if (UWorld* World = GetWorld())
{
    UBattleSubsystem* BattleSystem =
        World->GetSubsystem<UBattleSubsystem>();
}
```

### **WorldSubsystem 是否每切换一个子关卡就创建一次？**

不是。

需要区分：

|概念|含义|
|---|---|
|UWorld|整个游戏世界|
|ULevel|World 中的关卡|
|Level Streaming|子关卡流式加载|
|World Partition|大世界分区流式加载|

如果只是加载、卸载子关卡或者 World Partition 的 Cell，而没有更换 World，那么原来的 WorldSubsystem 仍然存在。

如果执行普通 `OpenLevel`，创建了新的 World，那么新 World 会初始化自己的 WorldSubsystem，旧 World 的子系统则随旧 World 的清理而反初始化。

## **4. ULocalPlayerSubsystem（本地玩家子系统）**

生命周期与 `ULocalPlayer` 一致，而不是与 PlayerController 或 Character 一致。

它主要解决**每个本地玩家独立拥有一套服务**的问题。

例如分屏游戏：

<img width="738" height="247" alt="image" src="https://github.com/user-attachments/assets/dba3aadf-6289-4db8-ad17-e5945a474ce3" />

### **常见用途**

|系统|功能|
|---|---|
|InputSubsystem|输入映射管理|
|UISubsystem|本地玩家 UI 管理|
|CameraSubsystem|本地玩家镜头控制|
|InputSettingsSubsystem|按键设置|
|HUDSubsystem|HUD 显示管理|

### **UE 自带的典型例子：Enhanced Input**

增强输入系统中的：

```
UEnhancedInputLocalPlayerSubsystem
```

就是 LocalPlayerSubsystem 的派生类。

```
#include "EnhancedInputSubsystems.h"

// 获取玩家控制器
APlayerController* PC =
    Cast<APlayerController>(GetController());

if (PC)
{
    // 获取本地玩家
    ULocalPlayer* LocalPlayer = PC->GetLocalPlayer();

    if (LocalPlayer)
    {
        // 获取增强输入子系统
        UEnhancedInputLocalPlayerSubsystem* InputSystem =
            LocalPlayer->GetSubsystem<
                UEnhancedInputLocalPlayerSubsystem>();

        if (InputSystem)
        {
            // 添加输入映射上下文
            InputSystem->AddMappingContext(
                DefaultMappingContext,
                0   // 输入映射优先级
            );
        }
    }
}
```

为什么输入系统不直接使用 WorldSubsystem？

因为同一个 World 中可能存在多个本地玩家，他们的按键映射、输入设备和输入状态可能不同。

### **LocalPlayerSubsystem 与 PlayerController 的区别**

PlayerController 在某些地图切换或玩家控制关系变化时可能被替换，但 LocalPlayer 可以继续存在。

因此，LocalPlayerSubsystem 可以用来保存不希望随着 PlayerController 重建而丢失的本地玩家数据。

它还提供了 `PlayerControllerChanged()` 回调，用于处理所属本地玩家的控制器变化。

## **5. UEditorSubsystem（编辑器子系统）**

主要用于 UE 编辑器功能开发，不用于普通打包后的游戏运行逻辑。

典型用途：

- 批量资产命名。
- 自动检查模型、贴图规格。
- 技能配置表合法性检测。
- 动画资源批量处理。
- 编辑器自动化工具。
- 关卡资源扫描。

获取方式：

```
#if WITH_EDITOR

if (GEditor)
{
    UMyEditorSubsystem* System =
        GEditor->GetEditorSubsystem<UMyEditorSubsystem>();
}

#endif
```

通常将其放在 Editor Module（编辑器模块）中，并配置相应的 `UnrealEd` 模块依赖，避免将编辑器依赖引入 Shipping 游戏模块。

# **三、Subsystem 的生命周期**

Subsystem 最核心的三个方法是：

```
virtual bool ShouldCreateSubsystem(
    UObject* Outer
) const;

virtual void Initialize(
    FSubsystemCollectionBase& Collection
);

virtual void Deinitialize();
```

<img width="738" height="623" alt="image" src="https://github.com/user-attachments/assets/00f5dbcb-173c-497f-bf46-34f8a862c79f" />

## **1. ShouldCreateSubsystem：控制是否创建**

默认情况下，符合条件的具体 Subsystem 类会被自动实例化。

但是某些系统并不需要在所有环境中创建。

例如：

- UI 系统不需要在 Dedicated Server（专用服务器）中运行。
- 编辑器预览 World 不需要创建战斗系统。
- 某些系统只应该在服务器端存在。
- 某些功能可以通过项目配置控制是否开启。

```
bool UBattleSubsystem::ShouldCreateSubsystem(
    UObject* Outer
) const
{
    // 先检查父类是否允许创建
    if (!Super::ShouldCreateSubsystem(Outer))
    {
        return false;
    }

    // WorldSubsystem 的 Outer 是所属 World
    const UWorld* World = Cast<UWorld>(Outer);

    if (!World)
    {
        return false;
    }

    // 只在游戏 World 中创建
    return World->IsGameWorld();
}
```

对于 WorldSubsystem，也可以直接重写 `DoesSupportWorldType()`，限制支持的 World 类型。

```
bool UBattleSubsystem::DoesSupportWorldType(
    const EWorldType::Type WorldType
) const
{
    return WorldType == EWorldType::Game ||
           WorldType == EWorldType::PIE;
}
```

### **高频面试知识：这个方法在哪个对象上执行？**

`ShouldCreateSubsystem()` 是在 **CDO（Class Default Object，类默认对象）** 上调用的，而不是在最终的 Subsystem 实例上调用。

Epic Developer Community+1

因为此时引擎还没有决定是否创建实际对象。

所以：

```
bool UBattleSubsystem::ShouldCreateSubsystem(
    UObject* Outer
) const
{
    // 正确：使用传入的 Outer 获取宿主对象
    const UWorld* World = Cast<UWorld>(Outer);

    return Super::ShouldCreateSubsystem(Outer)
        && World
        && World->IsGameWorld();
}
```

不要依赖尚未创建的实例状态，也不要认为此时 `GetWorld()` 一定能取得实际游戏 World。

## **2. Initialize：初始化**

这个方法类似于子系统自己的初始化入口。

一般用于：

- 初始化成员变量。
- 创建必要的 UObject。
- 初始化其他依赖的 Subsystem。
- 注册委托。
- 读取轻量配置。
- 启动异步资源加载。
- 初始化缓存。

```
void UBattleSubsystem::Initialize(
    FSubsystemCollectionBase& Collection
)
{
    Super::Initialize(Collection);

    // 初始化战斗状态
    bBattleStarted = false;

    // 清空敌人注册列表
    RegisteredEnemies.Reset();

    UE_LOG(LogTemp, Log,
        TEXT("BattleSubsystem Initialize"));
}
```

需要注意的是，`Initialize()` 执行时，不代表所有 Actor、PlayerController、Character 都已经创建完成。

所以不要直接假设：

```
GetWorld()->GetFirstPlayerController()
```

一定能返回有效对象。

## **3. Deinitialize：反初始化**

用于释放运行期间占用的资源、注销注册关系。

```
void UBattleSubsystem::Deinitialize()
{
    // 停止战斗
    bBattleStarted = false;

    // 清理敌人列表
    RegisteredEnemies.Reset();

    // 移除所有绑定到当前对象的定时器
    if (UWorld* World = GetWorld())
    {
        World->GetTimerManager()
            .ClearAllTimersForObject(this);
    }

    UE_LOG(LogTemp, Log,
        TEXT("BattleSubsystem Deinitialize"));

    Super::Deinitialize();
}
```

如果定时器使用的是没有绑定 UObject 的 Lambda，应保存 `FTimerHandle` 并显式清理。

**Deinitialize 不等于析构函数。**

它代表子系统的业务生命周期结束，不代表这块 UObject 内存会立即释放。

对象最终什么时候回收，仍然由 UE 的 GC 机制决定。

## **4. WorldSubsystem 的额外生命周期**

WorldSubsystem 还拥有几个常用的 World 相关回调。

Epic Developer Community

|方法|调用时机|
|---|---|
|`Initialize()`|当前子系统初始化|
|`PostInitialize()`|WorldSubsystem 整体完成初始化后|
|`OnWorldBeginPlay()`|World 准备开始 Gameplay 时|
|`OnWorldComponentsUpdated()`|World 组件更新后|
|`PreDeinitialize()`|WorldSubsystem 整体即将反初始化|
|`Deinitialize()`|当前子系统清理|

对于普通游戏 World，可以简化理解为：

```
World 创建
    ↓
各个 WorldSubsystem.Initialize()
    ↓
各个 WorldSubsystem.PostInitialize()
    ↓
WorldSubsystem.OnWorldBeginPlay()
    ↓
Actor.BeginPlay()
    ↓
游戏运行
    ↓
World 清理
    ↓
PreDeinitialize()
    ↓
Deinitialize()
    ↓
等待 GC 回收
```

注意，`OnWorldBeginPlay()` 并不意味着所有 Actor 已执行完自己的 `BeginPlay()`。

如果系统必须等待玩家角色生成完成，可以通过角色注册、Possess 回调或相应的 Gameplay 事件来通知，而不是依赖不可靠的初始化时序。

# **四、完整 C++ 实现案例**

以动作游戏中的敌人管理系统 `UEnemySubsystem` 为例，实现以下功能：

- 敌人生成时注册。
- 敌人销毁时注销。
- 获取当前敌人数量。
- 查找距离玩家最近的敌人。
- 切换地图时自动清理数据。

## **1. EnemySubsystem.h**

```
#pragma once

#include "CoreMinimal.h"
#include "Subsystems/WorldSubsystem.h"
#include "EnemySubsystem.generated.h"

UCLASS()
class UEnemySubsystem : public UWorldSubsystem
{
    GENERATED_BODY()

public:

    // 子系统初始化
    virtual void Initialize(
        FSubsystemCollectionBase& Collection
    ) override;

    // 子系统反初始化
    virtual void Deinitialize() override;

    // 控制支持的 World 类型
    virtual bool DoesSupportWorldType(
        const EWorldType::Type WorldType
    ) const override;

    // 注册敌人
    UFUNCTION(BlueprintCallable, Category = "Enemy")
    void RegisterEnemy(AActor* Enemy);

    // 注销敌人
    UFUNCTION(BlueprintCallable, Category = "Enemy")
    void UnregisterEnemy(AActor* Enemy);

    // 获取有效敌人数量
    UFUNCTION(BlueprintPure, Category = "Enemy")
    int32 GetEnemyCount() const;

    // 获取最近的敌人
    UFUNCTION(BlueprintCallable, Category = "Enemy")
    AActor* FindNearestEnemy(
        const FVector& Position
    ) const;

private:

    // 使用弱引用，避免延长敌人的生命周期
    // TSet 可以避免重复注册
    TSet<TWeakObjectPtr<AActor>> Enemies;
};
```

## **2. EnemySubsystem.cpp**

```
#include "EnemySubsystem.h"
#include "GameFramework/Actor.h"

void UEnemySubsystem::Initialize(
    FSubsystemCollectionBase& Collection
)
{
    Super::Initialize(Collection);

    Enemies.Reset();

    UE_LOG(LogTemp, Log,
        TEXT("EnemySubsystem 初始化"));
}

void UEnemySubsystem::Deinitialize()
{
    // 清理所有敌人引用
    Enemies.Reset();

    Super::Deinitialize();
}

bool UEnemySubsystem::DoesSupportWorldType(
    const EWorldType::Type WorldType
) const
{
    // 只在正式游戏和 PIE 中创建
    return WorldType == EWorldType::Game ||
           WorldType == EWorldType::PIE;
}

void UEnemySubsystem::RegisterEnemy(AActor* Enemy)
{
    // 保证敌人有效，而且属于当前 World
    if (IsValid(Enemy) &&
        Enemy->GetWorld() == GetWorld())
    {
        Enemies.Add(TWeakObjectPtr<AActor>(Enemy));
    }
}

void UEnemySubsystem::UnregisterEnemy(AActor* Enemy)
{
    Enemies.Remove(TWeakObjectPtr<AActor>(Enemy));
}

int32 UEnemySubsystem::GetEnemyCount() const
{
    int32 Count = 0;

    for (const auto& Enemy : Enemies)
    {
        // 弱引用可能已经失效
        if (Enemy.IsValid())
        {
            ++Count;
        }
    }

    return Count;
}

AActor* UEnemySubsystem::FindNearestEnemy(
    const FVector& Position
) const
{
    AActor* NearestEnemy = nullptr;

    float MinDistanceSq = MAX_flt;

    for (const auto& Enemy : Enemies)
    {
        // 获取弱引用对应的实际对象
        AActor* EnemyActor = Enemy.Get();

        if (!IsValid(EnemyActor))
        {
            continue;
        }

        // 使用距离平方，避免开平方运算
        const float DistanceSq = FVector::DistSquared(
            Position,
            EnemyActor->GetActorLocation()
        );

        if (DistanceSq < MinDistanceSq)
        {
            MinDistanceSq = DistanceSq;

            NearestEnemy = EnemyActor;
        }
    }

    return NearestEnemy;
}
```

## **3. 敌人注册与注销**

在敌人的 Character 类中：

```
void AEnemyCharacter::BeginPlay()
{
    Super::BeginPlay();

    // 获取当前 World 的敌人管理系统
    if (UEnemySubsystem* System =
        GetWorld()->GetSubsystem<UEnemySubsystem>())
    {
        // 将自己注册到系统中
        System->RegisterEnemy(this);
    }
}

void AEnemyCharacter::EndPlay(
    const EEndPlayReason::Type EndPlayReason
)
{
    if (UWorld* World = GetWorld())
    {
        if (UEnemySubsystem* System =
            World->GetSubsystem<UEnemySubsystem>())
        {
            // 注销自己
            System->UnregisterEnemy(this);
        }
    }

    Super::EndPlay(EndPlayReason);
}
```

## **4. 玩家查找最近的敌人**

```
AActor* AMyCharacter::FindLockTarget()
{
    UEnemySubsystem* EnemySystem =
        GetWorld()->GetSubsystem<UEnemySubsystem>();

    if (!EnemySystem)
    {
        return nullptr;
    }

    // 以当前角色的位置为查询起点
    return EnemySystem->FindNearestEnemy(
        GetActorLocation()
    );
}
```

<img width="739" height="534" alt="image" src="https://github.com/user-attachments/assets/3536b7cf-eb70-4dda-b0db-17bc9a31f8fa" />

相比每次使用 `GetAllActorsOfClass()` 遍历查找敌人，这种主动注册的方式可以减少无关对象查询，也更方便集中管理。

不过上述最近敌人查询依然是 O(N) 时间复杂度。当敌人数量非常多、查询非常频繁时，可以进一步引入 Spatial Hash（空间哈希）、网格划分或 Dynamic AABB Tree（动态包围盒树）等空间查询结构。

# **五、Subsystem 如何实现 Tick？**

默认情况下，普通 Subsystem 不会自动执行 Tick。

例如：

```
UGameInstanceSubsystem
UWorldSubsystem
ULocalPlayerSubsystem
```

它们都没有 Actor 那样的默认 Tick 机制。

如果需要每帧更新，World 级别的系统可以继承：

```
UTickableWorldSubsystem
```

其继承关系为：

```
USubsystem
    ↓
UWorldSubsystem
    ↓
UTickableWorldSubsystem
```

同时，`UTickableWorldSubsystem` 还继承了 `FTickableGameObject`。

Epic Developer Community

## **1. 定义支持 Tick 的子系统**

```
#pragma once

#include "CoreMinimal.h"
#include "Subsystems/WorldSubsystem.h"
#include "BattleTickSubsystem.generated.h"

UCLASS()
class UBattleTickSubsystem
    : public UTickableWorldSubsystem
{
    GENERATED_BODY()

public:

    virtual void Initialize(
        FSubsystemCollectionBase& Collection
    ) override
    {
        Super::Initialize(Collection);

        bEnableUpdate = true;
    }

    virtual void Deinitialize() override
    {
        bEnableUpdate = false;

        Super::Deinitialize();
    }

    // 每帧执行
    virtual void Tick(float DeltaTime) override
    {
        // 更新战斗系统
        UpdateBattle(DeltaTime);
    }

    // 控制当前对象是否需要 Tick
    virtual bool IsTickable() const override
    {
        return Super::IsTickable() && bEnableUpdate;
    }

    // 性能统计需要的标识
    virtual TStatId GetStatId() const override
    {
        RETURN_QUICK_DECLARE_CYCLE_STAT(
            UBattleTickSubsystem,
            STATGROUP_Tickables
        );
    }

private:

    bool bEnableUpdate = false;

    void UpdateBattle(float DeltaTime)
    {
        // 战斗逻辑
    }
};
```

必须正确调用父类的 `Initialize()` 和 `Deinitialize()`，因为基类会参与管理 Tick 的启用和停止。

## **2. Tick 底层执行流程**

```
游戏主循环
    ↓
World Tick
    ↓
FTickableGameObject 更新流程
    ↓
判断 IsTickable()
    ↓
调用 Subsystem.Tick(DeltaTime)
    ↓
更新业务逻辑
```

这里的 Tick 机制与 Actor 使用的 `FTickFunction` 并不完全相同。

如果系统需要精确控制 TickGroup（Tick 分组）、物理前后执行顺序以及 Tick 依赖关系，就需要额外设计，而不能认为 TickableWorldSubsystem 拥有与 Actor 完全相同的 Tick 调度接口。

## **3. 集中 Tick 优化**

例如场景中有 100 个敌人需要进行目标距离检测。

传统方式：

<img width="739" height="301" alt="image" src="https://github.com/user-attachments/assets/91b13382-e99c-4bd1-98ed-b1a94587988d" />

集中 Tick 的潜在优势：

- 减少大量独立 Tick 的调度开销。
- 方便进行分帧更新。
- 方便按照距离控制更新频率。
- 方便统一管理更新顺序。
- 如果搭配连续内存的数据布局，可以改善 CPU Cache 命中率。

但仅仅把 100 个 Tick 合并成一个 Tick，并不会让原本 100 次计算自动变成一次计算。

真正的性能收益通常来自批处理、更新降频、数据布局优化以及避免无效计算。

例如将敌人的普通目标搜索分散到不同帧：

```
void UEnemyTickSubsystem::Tick(float DeltaTime)
{
    // 每帧最多更新 20 个敌人
    constexpr int32 MaxUpdateCount = 20;

    const int32 Count = Enemies.Num();

    if (Count == 0)
    {
        return;
    }

    const int32 UpdateCount =
        FMath::Min(MaxUpdateCount, Count);

    for (int32 i = 0; i < UpdateCount; ++i)
    {
        CurrentIndex %= Count;

        if (AEnemyCharacter* Enemy =
            Enemies[CurrentIndex].Get())
        {
            // 更新非实时敏感的 AI 逻辑
            Enemy->UpdateTargetSearch();
        }

        ++CurrentIndex;
    }
}
```

这里假设更新过程中不会修改敌人数组，否则应延迟处理注册和注销操作。

以 100 个敌人、每帧更新 20 个为例，每 5 帧可以完成一轮目标搜索。

<img width="739" height="264" alt="image" src="https://github.com/user-attachments/assets/12938675-3162-4e31-989c-d3ab4342b4a4" />

攻击判定、关键战斗状态、需要精确时序的技能逻辑则不能随意降低更新频率。

# **六、Subsystem 的初始化依赖关系**

这是 Subsystem 非常重要的一个知识点，也是面试高频问题。

假设项目中存在三个系统：

```
ConfigSubsystem
    ↑
InventorySubsystem
    ↑
ShopSubsystem
```

其中：

- InventorySubsystem 依赖 ConfigSubsystem。
- ShopSubsystem 依赖 InventorySubsystem。

那么必须保证初始化顺序为：

```
ConfigSubsystem.Initialize()
    ↓
InventorySubsystem.Initialize()
    ↓
ShopSubsystem.Initialize()
```

但是，UE 默认不保证各个独立 Subsystem 的初始化顺序符合你的业务需求。

因此，需要使用：

```
Collection.InitializeDependency<T>();
```

## **1. 正确的依赖声明方式**

假设三个系统均继承 `UGameInstanceSubsystem`。

```
void UInventorySubsystem::Initialize(
    FSubsystemCollectionBase& Collection
)
{
    Super::Initialize(Collection);

    // 声明当前系统依赖 ConfigSubsystem
    // 如果 ConfigSubsystem 尚未初始化，
    // 则先创建并初始化它
    UConfigSubsystem* ConfigSystem =
        Collection.InitializeDependency<UConfigSubsystem>();

    if (ConfigSystem)
    {
        // 初始化背包数据
        LoadInventoryConfig(ConfigSystem);
    }
}
```

ShopSubsystem：

```
void UShopSubsystem::Initialize(
    FSubsystemCollectionBase& Collection
)
{
    Super::Initialize(Collection);

    // 保证 InventorySubsystem 已完成初始化
    UInventorySubsystem* InventorySystem =
        Collection.InitializeDependency<
            UInventorySubsystem>();

    if (InventorySystem)
    {
        // 初始化商城相关数据
    }
}
```

<img width="739" height="319" alt="image" src="https://github.com/user-attachments/assets/9e2057e0-4c58-41ea-86d2-af425034c69c" />

## **2. InitializeDependency 和 GetSubsystem 的区别**

|对比|InitializeDependency|GetSubsystem|
|---|---|---|
|主要用途|建立初始化依赖|获取已有实例|
|是否主动初始化依赖|是，满足创建条件时|否|
|使用时机|Initialize 中|正常业务运行期间|
|是否解决初始化顺序|是|否|
|是否可能返回 nullptr|是|是|

不要在 `Initialize()` 中仅仅通过 `GetSubsystem()` 就认为目标系统一定完成初始化。

## **3. 能否跨类型初始化依赖？**

例如：

```
// 当前是 WorldSubsystem
void UBattleSubsystem::Initialize(
    FSubsystemCollectionBase& Collection
)
{
    Super::Initialize(Collection);

    // 错误：ConfigSubsystem 是 GameInstanceSubsystem
    Collection.InitializeDependency<UConfigSubsystem>();
}
```

这种方式不能正确建立跨 Collection 的依赖。

**InitializeDependency 仅支持同一个 SubsystemCollection 内的初始化依赖。**

Epic Developer Community

如果 WorldSubsystem 需要 GameInstanceSubsystem，应通过所属对象获取：

```
UGameInstance* GI =
    GetWorld()->GetGameInstance();

if (GI)
{
    UConfigSubsystem* ConfigSystem =
        GI->GetSubsystem<UConfigSubsystem>();
}
```

同时选择合适的初始化时机，例如 `PostInitialize()`、`OnWorldBeginPlay()` 或显式的业务就绪事件。

## **4. 初始化完成不等于资源加载完成**

例如：

```
void UConfigSubsystem::Initialize(
    FSubsystemCollectionBase& Collection
)
{
    Super::Initialize(Collection);

    // 发起异步资源加载
    StartAsyncLoadConfig();
}
```

即使使用 `InitializeDependency<UConfigSubsystem>()`，也只能保证其 `Initialize()` 执行完成，不能保证异步资源已经加载完成。

需要额外设计：

```
bool bConfigReady = false;

// 配置加载完成委托
FOnConfigReady OnConfigReady;
```

通过 Ready 状态和完成事件协调业务执行。

## **5. 循环依赖问题**

错误的依赖关系：

<img width="738" height="261" alt="image" src="https://github.com/user-attachments/assets/18e08d61-4e19-4e54-9ea7-e3992e17adf3" />

A 初始化时依赖 B，B 初始化时又依赖 A。

这可能导致获取到尚未完成初始化的对象，引发错误状态或初始化失败。

常见解决方案是提取公共模块、使用事件通知、接口解耦，或者设计明确的多阶段初始化流程。

另外，不要将 `InitializeDependency()` 理解为一套完整的业务依赖销毁管理机制。反初始化阶段同样需要主动避免对已经关闭的其他系统进行调用。

# **七、Subsystem 底层源码原理**

Subsystem 底层主要涉及以下内容：

|核心机制|作用|
|---|---|
|UObject|对象基础类型|
|UClass|类型信息|
|CDO|判断是否允许创建实例|
|Reflection|反射系统，发现派生类|
|FSubsystemCollectionBase|子系统集合管理|
|NewObject|创建子系统实例|
|GC|管理对象最终回收|

## **1. 核心源码位置**

在 UE 引擎源码中，可以重点查看：

```
Engine/Source/Runtime/Engine/

├── Public/Subsystems/
│   ├── Subsystem.h
│   ├── SubsystemCollection.h
│   ├── EngineSubsystem.h
│   ├── GameInstanceSubsystem.h
│   ├── WorldSubsystem.h
│   └── LocalPlayerSubsystem.h
│
└── Private/Subsystems/
    ├── Subsystem.cpp
    ├── SubsystemCollection.cpp
    └── WorldSubsystem.cpp
```

其中最重要的是：

```
USubsystem
FSubsystemCollectionBase
FSubsystemCollection
FObjectSubsystemCollection
```

不同 UE5 小版本的集合类型、内部字段与调用流程存在差异。以下代码为便于理解而编写的等价机制伪代码，不是逐行复制的某个具体版本源码。

## **2. USubsystem 基类**

简化后的结构：

```
UCLASS(Abstract)
class USubsystem : public UObject
{
    GENERATED_BODY()

public:

    // 是否需要创建子系统
    virtual bool ShouldCreateSubsystem(
        UObject* Outer
    ) const
    {
        return true;
    }

    // 初始化
    virtual void Initialize(
        FSubsystemCollectionBase& Collection
    )
    {
    }

    // 反初始化
    virtual void Deinitialize()
    {
    }

private:

    // 所属子系统集合
    FSubsystemCollectionBase* InternalOwningSubsystem;
};
```

可以看到，Subsystem 本质上仍然是 UObject。

它不是 Actor，也不是 ActorComponent，不具备 Transform、碰撞组件、Actor 网络复制等能力。

## **3. FSubsystemCollectionBase（子系统集合）**

引擎需要一个容器统一管理某个宿主对象下的所有 Subsystem。

可以将其简化理解为：

```
class FSubsystemCollectionBase
{
private:

    // 当前集合所管理的子系统基类
    UClass* BaseType;

    // 所属对象，例如 GameInstance、World
    UObject* Outer;

    // 子系统类型 -> 子系统实例
    TMap<UClass*, USubsystem*> SubsystemMap;

public:

    void Initialize(UObject* NewOuter);

    void Deinitialize();

    USubsystem* GetSubsystemInternal(
        UClass* SubsystemClass
    );
};
```

这里最核心的是：

```
TMap<UClass*, USubsystem*> SubsystemMap;
```

它通过类的反射类型作为 Key，通过子系统实例作为 Value。

<img width="737" height="445" alt="image" src="https://github.com/user-attachments/assets/3a97373b-57ba-47e4-ab31-b44421f60904" />

## **4. 子系统自动发现原理**

为什么只写了一个：

```
UCLASS()
class UBattleSubsystem : public UWorldSubsystem
{
    GENERATED_BODY()
};
```

没有手动注册，引擎却知道需要创建它？

这是因为 UE 的反射系统能够获取已经加载、注册的 `UClass` 以及它们的继承关系。

简化后的初始化逻辑：

```
void FSubsystemCollectionBase::Initialize(
    UObject* NewOuter
)
{
    Outer = NewOuter;

    // 获取当前基类的所有已加载派生类
    TArray<UClass*> SubsystemClasses;

    GetDerivedClasses(
        BaseType,
        SubsystemClasses,
        true
    );

    // 遍历所有符合条件的派生类
    for (UClass* Class : SubsystemClasses)
    {
        AddAndInitializeSubsystem(Class);
    }
}
```

假设当前管理的是 WorldSubsystem：

```
BaseType = UWorldSubsystem::StaticClass();
```

那么就可以发现类似这样的类型：

```
UWorldSubsystem
    ├── UBattleSubsystem
    ├── UEnemySubsystem
    ├── USpawnSubsystem
    ├── UInteractionSubsystem
    └── UProjectileSubsystem
```

抽象类、非权威类或者不符合创建条件的类会被过滤。

对于 `UDynamicSubsystem` 相关类型，还涉及模块加载、卸载时的动态管理机制，并非所有 Subsystem 都会在任意模块加载后自动补建实例。

## **5. 子系统实例创建原理**

`AddAndInitializeSubsystem()` 的核心逻辑可以简化成：

```
USubsystem* AddAndInitializeSubsystem(
    UClass* SubsystemClass
)
{
    // 1. 如果已经存在，则直接返回
    if (USubsystem** Found =
        SubsystemMap.Find(SubsystemClass))
    {
        return *Found;
    }

    // 2. 抽象类不允许实例化
    if (SubsystemClass->HasAnyClassFlags(CLASS_Abstract))
    {
        return nullptr;
    }

    // 3. 获取类默认对象 CDO
    const USubsystem* CDO =
        SubsystemClass->GetDefaultObject<USubsystem>();

    // 4. 判断是否允许创建
    if (!CDO->ShouldCreateSubsystem(Outer))
    {
        return nullptr;
    }

    // 5. 创建实际的 UObject 实例
    USubsystem* Subsystem =
        NewObject<USubsystem>(
            Outer,
            SubsystemClass
        );

    // 6. 保存到集合中
    SubsystemMap.Add(
        SubsystemClass,
        Subsystem
    );

    // 7. 建立内部集合关联（简化）
    // Subsystem->InternalOwningSubsystem = this;

    // 8. 执行初始化
    Subsystem->Initialize(*this);

    return Subsystem;
}
```

整个自动创建过程如下：

<img width="736" height="693" alt="image" src="https://github.com/user-attachments/assets/651f3d80-31cc-469a-b763-5272631fa53d" />

## **6. GetSubsystem 底层原理**

例如：

```
UBattleSubsystem* BattleSystem =
    GetWorld()->GetSubsystem<UBattleSubsystem>();
```

其核心逻辑可以简化为：

```
template<typename T>
T* GetSubsystem() const
{
    return Cast<T>(
        SubsystemCollection.GetSubsystemInternal(
            T::StaticClass()
        )
    );
}
```

集合内部进行查询：

```
USubsystem* GetSubsystemInternal(
    UClass* SubsystemClass
)
{
    // 按照类信息查找已经创建的实例
    if (USubsystem** Found =
        SubsystemMap.Find(SubsystemClass))
    {
        return *Found;
    }

    return nullptr;
}
```

所以 GetSubsystem 不是每次都创建对象，而是从现有集合中查询对象。

通常具体类型查询是基于 `TMap` 的哈希查询，平均时间复杂度为 O(1)。基类或派生类型集合查询可能涉及额外的查找与缓存逻辑。

因此，与遍历场景 Actor 的查找方式相比，GetSubsystem 通常是相对轻量的操作。

## **7. Subsystem 和 GC 的关系**

Subsystem 不会在正常使用期间被 GC 随意回收，主要原因是所属的 SubsystemCollection 会参与 UE 的引用收集机制，使子系统实例保持可达。

具体实现中，UE 存在通过 `FGCObject` 或由宿主 UObject 转发引用收集的集合类型。

<img width="736" height="285" alt="image" src="https://github.com/user-attachments/assets/e6646560-4343-48a0-a5ed-cbd706af5131" />

需要特别注意：

```
NewObject<UBattleSubsystem>(Outer);
```

仅仅给 UObject 设置 Outer，并不能保证该对象永远不会被 GC。

真正重要的是 GC 能否通过引用收集机制找到该对象。

当 SubsystemCollection 清理时：

```
Subsystem->Deinitialize();

// 清除集合引用
SubsystemMap.Empty();
```

如果没有其他有效强引用，Subsystem 就可以在后续 GC 中被回收。

# **八、Subsystem 与单例模式的区别**

Subsystem 经常被称为 UE 中的单例管理器，但这种说法并不完全准确。

**Subsystem 是作用域单例（Scoped Singleton），而不是传统意义上的进程全局单例。**

传统 C++ 单例：

```
class BattleManager
{
public:

    static BattleManager& Get()
    {
        static BattleManager Instance;

        return Instance;
    }
};
```

这种实现通常在进程中只存在一份实例。

而 WorldSubsystem：

```
WorldA->GetSubsystem<UBattleSubsystem>();

WorldB->GetSubsystem<UBattleSubsystem>();
```

两个 World 可以返回两个不同的对象。

<img width="737" height="443" alt="image" src="https://github.com/user-attachments/assets/eae7bce0-dc6b-4eed-a418-f1efdada5826" />

|对比|C++ 单例|Subsystem|
|---|---|---|
|实例数量|通常进程唯一|对应作用域内唯一|
|生命周期|手动设计|引擎管理|
|GC 支持|默认没有|支持|
|蓝图支持|默认没有|支持|
|多 World 支持|需要额外设计|天然支持隔离|
|初始化依赖|自己管理|InitializeDependency|
|插件扩展|需要额外接入|方便自动接入|
|地图切换|手动处理|根据子系统类型处理|
|线程安全|取决于实现|默认不保证|

注意，Subsystem 并没有限制一个进程中某个类型绝对只能创建一个 UObject。所谓作用域单例，指的是引擎自动管理的集合中，一个具体子系统类型通常对应一个实例。

# **九、Subsystem 与 GameMode、GameState、GameInstance 的区别**

这几个类在大型游戏架构设计中很容易混淆。

|类型|生命周期|是否自带网络复制|主要职责|
|---|---|---|---|
|GameInstance|游戏会话|否|游戏实例与跨地图状态|
|GameMode|游戏 World|仅服务器存在|游戏规则|
|GameState|游戏 World|是|全局玩法同步状态|
|PlayerState|玩家相关|是|玩家公共同步数据|
|PlayerController|玩家控制关系|部分|输入、控制、RPC|
|WorldSubsystem|World|否|世界级功能服务|
|GameInstanceSubsystem|游戏会话|否|跨地图功能服务|
|LocalPlayerSubsystem|本地玩家|否|本地玩家功能服务|

## **1. Subsystem 能否完全替代 GameInstance？**

不能。

GameInstance 是引擎游戏实例框架的一部分，也是 GameInstanceSubsystem 的宿主对象。

Subsystem 的作用是将 GameInstance 中的具体业务模块拆分出去，而不是取代 GameInstance 本身。

## **2. Subsystem 能否替代 GameMode？**

不应该完全替代。

例如游戏副本：

```
GameMode
    ├── 副本进入规则
    ├── 胜负判断规则
    └── 玩家重生规则

BattleSubsystem
    ├── 战斗事件分发
    ├── 战斗对象管理
    └── 战斗服务与查询

GameState
    ├── 副本剩余时间
    ├── 当前战斗阶段
    └── Boss 阶段等同步状态
```

GameMode 主要负责服务器权威的游戏规则，而 Subsystem 可以负责通用的业务服务。

## **3. Subsystem 与 ActorComponent 的区别**

|对比|Subsystem|ActorComponent|
|---|---|---|
|作用范围|World、GameInstance 等|单个 Actor|
|创建方式|引擎自动管理|手动或默认组件创建|
|数量|每种作用域下通常一份|每个 Actor 可拥有多个|
|网络复制|默认不支持|可以支持|
|典型用途|全局或集中服务|单个对象的能力与状态|

例如：

```
EnemySubsystem
    管理所有敌人

EnemyCharacter
    ├── HealthComponent       血量
    ├── CombatComponent       战斗行为
    ├── MovementComponent     移动
    └── AbilitySystemComponent 技能与属性
```

一个很重要的架构原则是：

**单个角色自身的状态和能力放在 Actor 或 Component 中；跨多个角色的管理、调度、查询等服务放在 Subsystem 中。**

# **十、Subsystem 与多人网络同步**

这是 UE 动作游戏客户端开发中非常重要的知识点。

## **1. Subsystem 是否会自动网络同步？**

**不会。**

Subsystem 是 UObject，不是具有 Actor 网络复制机制的对象。

即使在 Subsystem 中写了：

```
UPROPERTY(Replicated)
int32 EnemyCount;
```

也不能仅凭这个声明就让数据自动从服务器同步到客户端。

默认 Subsystem 没有 Actor 的复制通道，也没有直接的网络 RPC 执行通道。

## **2. 服务器和客户端是否拥有各自的 Subsystem？**

有，只要满足各自的创建条件。

<img width="738" height="521" alt="image" src="https://github.com/user-attachments/assets/5b32559a-eae3-4417-b20e-7c3917060a47" />

例如多人组队副本：

服务器的 WorldSubsystem 可以负责：

- 怪物生成调度。
- 战斗对象查询。
- 权威战斗事件处理。
- 全局战斗服务。

客户端的 WorldSubsystem 可以负责：

- 本地目标查询。
- 客户端战斗表现。
- 特效调度。
- 本地预测辅助逻辑。

两个系统的数据不会因为类名相同而自动同步。

## **3. 正确的网络同步方式**

例如服务器计算当前副本的敌人数量：

```
// 服务器端 BattleSubsystem
void UBattleSubsystem::UpdateEnemyCount()
{
    AMyGameState* GS =
        GetWorld()->GetGameState<AMyGameState>();

    if (GS && GS->HasAuthority())
    {
        // 更新可复制的 GameState 属性
        GS->RemainingEnemyCount = GetEnemyCount();
    }
}
```

GameState 中：

```
UPROPERTY(ReplicatedUsing = OnRep_EnemyCount)
int32 RemainingEnemyCount = 0;

UFUNCTION()
void OnRep_EnemyCount();
```

注册网络复制：

```
void AMyGameState::GetLifetimeReplicatedProps(
    TArray<FLifetimeProperty>& OutLifetimeProps
) const
{
    Super::GetLifetimeReplicatedProps(
        OutLifetimeProps
    );

    DOREPLIFETIME(
        AMyGameState,
        RemainingEnemyCount
    );
}
```

客户端接收到同步状态：

```
void AMyGameState::OnRep_EnemyCount()
{
    // 通知客户端战斗系统
    if (UBattleSubsystem* System =
        GetWorld()->GetSubsystem<UBattleSubsystem>())
    {
        System->OnEnemyCountChanged(
            RemainingEnemyCount
        );
    }
}
```

也就是说：

```
Subsystem：业务服务

Actor / GameState：网络同步载体
```

当然，也可以专门实现 UObject Subobject 的网络复制，但那需要显式依附到合适的复制 Actor 和网络框架上，并不是 Subsystem 自带的功能。

# **十一、Subsystem 如何在蓝图中使用？**

假设我们定义：

```
UCLASS(BlueprintType)
class UBattleSubsystem : public UWorldSubsystem
{
    GENERATED_BODY()

public:

    UFUNCTION(BlueprintCallable, Category = "Battle")
    void StartBattle();

    UFUNCTION(BlueprintPure, Category = "Battle")
    bool IsInBattle() const;

private:

    bool bInBattle = false;
};
```

在蓝图中，可以搜索对应的 Subsystem 获取节点，然后调用暴露给蓝图的函数。

<img width="740" height="440" alt="image" src="https://github.com/user-attachments/assets/0b22635c-7218-4e86-ad2c-5e91caa2a669" />

不需要在场景中放置 BattleSubsystem，也不需要手动构造它。

蓝图获取的对象与 C++ 调用 `GetSubsystem()` 得到的，是对应作用域下的同一个子系统实例。

不过，**获取 Subsystem 和通过蓝图继承自定义 Subsystem 是两回事**。如果使用蓝图派生类实现子系统，还需要确保类可以被发现并在集合初始化前加载。一般建议核心 Subsystem 使用 C++ 实现，再将接口暴露给蓝图。

# **十二、大型动作游戏中的 Subsystem 架构设计**

以类似《鸣潮》的开放世界动作游戏为例，可以按照生命周期划分系统。

以下是推荐的通用 UE 项目架构设计，并不是对《鸣潮》实际内部源码架构的断言。

<img width="738" height="994" alt="image" src="https://github.com/user-attachments/assets/fd884ba2-9181-4d24-a37f-e3f57123ebf5" />

## **1. 战斗系统应该如何划分？**

很多初学者会将所有战斗逻辑都塞进：

```
UBattleSubsystem
```

例如角色血量、技能冷却、连招状态、受击状态、闪避无敌帧等。

这样并不合理。

对于 UE GAS（Gameplay Ability System，游戏技能系统）架构，更合适的划分是：

|功能|建议归属|
|---|---|
|HP、攻击力、防御力|AttributeSet|
|技能释放|GameplayAbility|
|Buff、Debuff|GameplayEffect|
|技能冷却|ASC / GameplayEffect|
|连招状态|CombatComponent / Ability|
|角色受击状态|Character / ASC|
|攻击碰撞检测|AbilityTask / CombatComponent|
|全场战斗对象管理|WorldSubsystem|
|战斗事件汇总|WorldSubsystem|
|本地锁定目标与输入|LocalPlayerSubsystem / Component|
|副本胜负规则|GameMode|
|副本同步状态|GameState|

Subsystem 应该承担跨对象的服务，而不是把每个角色本身的行为全部接管。

## **2. 资源管理应该放在哪里？**

通常可以在现有 `UAssetManager` 和 `FStreamableManager` 的基础上建立项目自己的 ResourceSubsystem。

```
GameInstanceSubsystem
        ↓
ResourceSubsystem
        ↓
AssetManager / StreamableManager
        ↓
异步资源加载
```

ResourceSubsystem 负责：

- 按角色、玩法、地图组织加载请求。
- 管理资源加载句柄。
- 处理加载优先级。
- 缓存资源。
- 管理资源释放策略。

底层实际的 UE 资产识别与加载，则继续使用引擎已有的资源管理能力。

不需要为了使用 Subsystem 而重新实现一套 AssetManager。

# **十三、Subsystem 常见性能问题与设计误区**

|错误做法|潜在问题|正确做法|
|---|---|---|
|所有系统都继承 GameInstanceSubsystem|生命周期过长|按实际作用域划分|
|所有系统都执行 Tick|CPU 开销增加|优先使用事件、定时器|
|Initialize 同步加载大量资源|游戏启动卡顿|按需异步加载|
|长期强引用场景 Actor|旧对象引用残留|弱引用、及时清理|
|每帧遍历全部 Actor|无效查询开销|主动注册、空间索引|
|系统之间相互依赖|初始化与维护困难|单向依赖、事件解耦|
|不注销委托和定时器|失效回调、业务异常|Deinitialize 中清理|
|默认认为线程安全|数据竞争|主线程操作或显式同步|
|默认认为支持网络同步|客户端状态不一致|使用 Actor 复制机制|
|将所有业务塞入一个 Subsystem|巨型管理器|按职责拆分模块|

其中还有一个非常容易忽略的问题：异步任务可能在子系统反初始化之后才返回。

例如异步加载回调直接捕获：

```
[this]()
{
    // 使用 Subsystem
}
```

如果任务生命周期超过 Subsystem，就可能访问失效对象或已经关闭的业务系统。

可以使用：

```
TWeakObjectPtr<UMySubsystem> WeakThis(this);

auto Callback = [WeakThis]()
{
    if (UMySubsystem* System = WeakThis.Get())
    {
        // 对象仍然有效
        // 还应检查业务系统是否已经关闭
    }
};
```

同时，在 `Deinitialize()` 中尽可能取消任务、释放句柄，并阻止后续业务回调。

弱引用只能判断对象有效性，并不能自动保证线程安全，也不能判断业务系统是否已经完成反初始化。

# **十四、Subsystem 高频面试问题及答案**

## **1. UE Subsystem 是什么？**

Subsystem 是 UE 基于 UObject、反射系统和集合管理机制实现的模块化功能扩展框架。

它可以根据 Engine、GameInstance、World、LocalPlayer 等不同宿主对象自动创建实例，并统一管理生命周期与访问接口。

## **2. Subsystem 为什么不需要手动创建？**

因为引擎初始化 SubsystemCollection 时，会通过反射系统发现已经加载的子系统派生类，检查创建条件，调用 `NewObject()` 实例化，再保存至集合并调用 `Initialize()`。

## **3. Subsystem 是单例吗？**

是作用域单例，而不是严格意义上的进程全局单例。

同一个 World 通常只有一个具体类型的 WorldSubsystem 实例，不同 World 可以拥有各自独立的实例。

## **4. GameInstanceSubsystem 和 WorldSubsystem 有什么区别？**

GameInstanceSubsystem 跟随 GameInstance 生命周期，适合跨地图的数据和服务。

WorldSubsystem 跟随 UWorld 生命周期，适合战斗、怪物、场景交互等与游戏世界绑定的系统。

## **5. 切换地图时 Subsystem 会不会销毁？**

取决于类型和地图切换方式。

普通地图切换时，GameInstanceSubsystem 和 LocalPlayerSubsystem 通常保留，旧 WorldSubsystem 会反初始化，新 World 创建自己的实例。

Level Streaming 只加载或卸载子关卡时，不会因此重新创建 WorldSubsystem。

## **6. Subsystem 为什么不会被 GC 回收？**

因为 SubsystemCollection 通过 UE 的 GC 引用收集机制维护子系统实例的可达性。

集合解除引用后，如果对象不再可达，才会被后续 GC 回收。

## **7. 如何控制 Subsystem 是否创建？**

重写：

```
ShouldCreateSubsystem(UObject* Outer) const
```

对于 WorldSubsystem，也可以重写：

```
DoesSupportWorldType(EWorldType::Type WorldType) const
```

根据宿主对象、运行环境和项目配置控制创建条件。

## **8. ShouldCreateSubsystem 是在什么对象上调用的？**

在 CDO 上调用，因为此时实际子系统实例尚未创建。

## **9. 如何保证多个 Subsystem 的初始化顺序？**

在 `Initialize()` 中使用：

```
Collection.InitializeDependency<UMySubsystem>();
```

保证同一 Collection 中的目标依赖先完成初始化。

## **10. Subsystem 可以 Tick 吗？**

普通 Subsystem 默认没有 Tick。

WorldSubsystem 可以通过继承 `UTickableWorldSubsystem` 实现每帧更新。

其他生命周期的 Subsystem 可以根据需要使用定时器、Ticker 或自行接入 `FTickableGameObject` 等机制，但需要正确管理执行时机和生命周期。

## **11. Subsystem 可以进行网络同步吗？**

默认不支持自动属性复制与 RPC。

通常通过 GameState、PlayerState、PlayerController 或其他 Actor 承担网络通信，再通知对应的 Subsystem。

## **12. Subsystem 与 ActorComponent 如何选择？**

ActorComponent 用于单个 Actor 自身的状态和能力。

Subsystem 用于某个作用域下多个对象共享的服务、管理与调度。

例如角色血量使用 Component 或 AttributeSet，所有敌人的查询管理使用 WorldSubsystem。

## **13. GetSubsystem 每次都会创建对象吗？**

不会。

GetSubsystem 主要从 SubsystemCollection 中查询已有实例，并返回对应的对象指针。

如果该对象没有创建或已经从集合移除，则可能返回 nullptr。

## **14. Subsystem 的 Initialize 和构造函数有什么区别？**

|构造函数|Initialize|
|---|---|
|UObject 构造阶段执行|子系统初始化阶段执行|
|CDO 也会执行|针对实际子系统实例|
|设置默认属性|初始化业务逻辑|
|不应依赖完整游戏环境|可以访问合适的宿主对象|
|不适合复杂业务依赖初始化|支持 InitializeDependency|

但 Initialize 同样不能保证所有游戏 Actor 和其他异步资源都已经准备完成。

## **15. Subsystem 有哪些缺点？**

Subsystem 并不是万能架构。

其主要问题包括：容易过度全局化、模块之间产生隐式依赖、初始化顺序需要管理、默认不支持网络同步、没有自动线程安全保证，以及长生命周期对象容易积累无效引用。

大型项目中应该按照生命周期、职责、数据归属和网络权威关系合理划分，而不是把所有管理器都改成 Subsystem。

# **十五、如何快速选择 Subsystem 类型？**

# **十六、核心知识总结**

|关键词|核心知识|
|---|---|
|Subsystem|引擎自动管理的模块化服务对象|
|USubsystem|所有子系统的基础类|
|SubsystemCollection|保存和管理子系统实例|
|UClass|类型发现与实例查询|
|CDO|创建前的条件判断|
|NewObject|实例化子系统|
|Initialize|业务初始化|
|Deinitialize|业务反初始化|
|InitializeDependency|同一集合内的初始化依赖|
|ShouldCreateSubsystem|控制是否创建|
|GetSubsystem|查询已存在的实例|
|TickableWorldSubsystem|支持每帧更新|
|GC|管理 UObject 最终回收|
|Scoped Singleton|作用域单例|
|Replication|默认不支持，需要额外网络载体|


**对于 UE 动作游戏客户端岗位，最重要的是理解 Subsystem 的生命周期选择、初始化依赖、反射自动实例化原理、GC 引用管理，以及它与 GAS、ActorComponent、GameMode 和网络同步模块之间的职责划分。** 这些才是项目架构设计和高级客户端面试中最有价值的内容。
