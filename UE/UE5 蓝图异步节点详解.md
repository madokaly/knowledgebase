# UE5 蓝图异步节点详解

在 UE5 游戏客户端开发中，蓝图异步节点（Blueprint Async Node）应用非常广泛，尤其是资源加载、网络请求、动画播放、GAS 技能系统、UI 系统等模块。

例如：

- `Async Load Asset`：异步加载资源。
- `Delay`：延迟执行。
- `AI Move To`：等待 AI 移动结果。
- `Play Montage`：播放动画蒙太奇并监听播放结果。
- `Async Save Game To Slot`：异步存档。
- `Wait Gameplay Event`：等待游戏事件。
- `Play Montage And Wait`：GAS 播放蒙太奇并等待结果。

这些节点在蓝图中的使用方式比较相似，但底层实现存在较大区别。

下面从**执行原理、底层源码、C++ 自定义实现、对象生命周期、GC、多线程以及 GAS 战斗系统**几个方面深入讲解。

---

# 一、什么是蓝图异步节点

## 1.1 普通蓝图节点

假设我们有一个普通的同步资源加载节点。

```mermaid
flowchart TD
    A[玩家释放技能] --> B[同步加载技能资源]
    B --> C[等待资源加载完成]
    C --> D[播放技能动画]
    D --> E[执行后续逻辑]

    style B fill:#b45309,color:#fff
    style C fill:#b91c1c,color:#fff
```

对应 C++ 代码：

```cpp
void AMyCharacter::UseSkill()
{
    // 同步加载资源
    UAnimMontage* Montage = SkillMontage.LoadSynchronous();

    // 必须等待资源加载结束才能执行
    PlayAnimMontage(Montage);

    // 执行其他逻辑
    UpdateSkillUI();
}
```

假设资源加载需要 100ms，那么游戏线程可能会因为这次同步加载阻塞 100ms。

对于 60 FPS 的游戏，一帧的时间预算只有约 16.67ms，这就可能造成明显卡顿。

---

## 1.2 异步蓝图节点

使用异步加载后，执行流程变成：

```mermaid
flowchart TD
    A[玩家释放技能] --> B[异步加载技能资源]

    B -->|立即执行 Then| C[执行其他游戏逻辑]
    B -.->|提交加载请求| D[资源加载系统]

    C --> E[游戏继续运行]

    D --> F{加载结果}

    F -->|OnSuccess| G[播放技能动画]
    F -->|OnFailure| H[执行失败处理]

    style B fill:#2563eb,color:#fff
    style G fill:#15803d,color:#fff
    style H fill:#b91c1c,color:#fff
```

对应 C++ 代码：

```cpp
void AMyCharacter::UseSkill()
{
    // 获取资源流送管理器
    FStreamableManager& Manager =
        UAssetManager::GetStreamableManager();

    // 发起异步加载请求
    Manager.RequestAsyncLoad(
        SkillMontage.ToSoftObjectPath(),
        FStreamableDelegate::CreateUObject(
            this,
            &AMyCharacter::OnMontageLoaded
        )
    );

    // 不需要等待资源加载完成
    UpdateSkillUI();
}

void AMyCharacter::OnMontageLoaded()
{
    // 加载完成后执行回调
    if (UAnimMontage* Montage = SkillMontage.Get())
    {
        PlayAnimMontage(Montage);
    }
}
```

这里的 `SkillMontage` 是软引用。

```cpp
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> SkillMontage;
```

**蓝图异步节点的核心思想，就是将任务的发起和任务结果的处理分离，通过回调机制连接起来。**

---

# 二、异步节点一定会创建子线程吗？

这是一个非常经典的面试问题。

**不一定。异步执行和多线程执行是两个不同的概念。**

| 概念 | 含义 |
|---|---|
| Synchronous（同步） | 当前调用等待操作完成 |
| Asynchronous（异步） | 发起操作后可以继续执行其他逻辑，通过回调等方式获取结果 |
| Multithreading（多线程） | 使用多个线程执行任务 |
| Parallelism（并行） | 多个任务在同一时间实际执行 |
| Callback（回调） | 满足条件后调用提前注册的函数 |

例如下面这些节点：

| 蓝图节点 | 是否具有异步行为 | 底层实现方式 |
|---|---|---|
| Delay | 是 | 潜在动作管理器逐帧更新 |
| Set Timer | 是 | 定时器管理器 |
| AI Move To | 是 | 路径跟随与移动结果回调 |
| Play Montage | 是 | 动画播放及委托回调 |
| Async Load Asset | 是 | 异步资源加载系统 |
| HTTP 请求 | 是 | 网络请求模块 |
| Wait Gameplay Event | 是 | 事件监听与委托 |
| Async Save Game | 是 | 游戏线程与工作线程配合 |

例如 `Delay(3.0f)`，完全没有必要创建一个线程，然后让这个线程休眠三秒。

引擎只需要记录剩余时间，每帧检查一次即可。

## 2.1 单线程异步

```mermaid
sequenceDiagram
    participant BP as 蓝图
    participant GT as 游戏线程
    participant LM as 潜在动作管理器

    BP->>GT: 调用 Delay 3秒
    GT->>LM: 注册延迟任务
    GT-->>BP: 当前执行路径结束

    loop 后续游戏帧
        GT->>LM: 更新 DeltaTime
        LM->>LM: 扣除剩余时间
    end

    LM->>GT: 延迟时间结束
    GT->>BP: 执行 Completed 后续逻辑
```

整个过程可以在游戏线程中完成。

## 2.2 多线程异步

例如异步存档。

```mermaid
sequenceDiagram
    participant BP as 蓝图
    participant GT as 游戏线程
    participant WT as 工作线程

    BP->>GT: 发起异步存档
    GT->>GT: 序列化存档数据
    GT->>WT: 提交写入任务
    GT-->>BP: 继续执行其他逻辑

    WT->>WT: 写入存档文件
    WT-->>GT: 返回写入结果
    GT->>BP: 广播完成事件
```

UE 的 `AsyncSaveGameToSlot` 就采用类似流程，序列化发生在游戏线程，平台文件写入发生在工作线程，完成委托回到游戏线程执行。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Kismet/UGameplayStatics/AsyncSaveGameToSlot?application_version=5.5\&utm_source=chatgpt.com)

这也说明了一个重要问题：

**使用异步节点依然可能造成游戏线程卡顿。** 如果序列化、对象创建或者完成回调中的计算量过大，仍然会影响帧率。

---

# 三、UE 蓝图异步节点的三种主要实现方式

UE 中常见的异步蓝图逻辑可以分为三类。

```mermaid
flowchart TD
    A[蓝图异步逻辑]

    A --> B[Latent Action<br/>潜在动作]
    A --> C[Async Action<br/>异步代理对象]
    A --> D[Gameplay Task<br/>游戏任务]

    B --> B1[FPendingLatentAction]
    B1 --> B2[Delay]

    C --> C1[UBlueprintAsyncActionBase]
    C1 --> C2[自定义资源加载与网络请求]

    D --> D1[UGameplayTask]
    D1 --> D2[UAbilityTask]
    D2 --> D3[等待技能事件与动画]

    style B fill:#0369a1,color:#fff
    style C fill:#15803d,color:#fff
    style D fill:#7e22ce,color:#fff
```

| 对比项 | Latent Action | Async Action | AbilityTask |
|---|---|---|---|
| 中文名称 | 潜在动作 | 异步动作 | 技能任务 |
| 核心基类 | FPendingLatentAction | UBlueprintAsyncActionBase | UAbilityTask |
| 是否为 UObject | 否 | 是 | 是 |
| 主要管理者 | FLatentActionManager | 自身引用、GameInstance 等 | GameplayAbility、GameplayTasksComponent |
| 多个回调出口 | 需要额外设计 | 支持 | 支持 |
| 重复触发 | 由具体实现决定 | 通常每次创建新实例 | 通常每次创建新实例 |
| 是否自动 Tick | 管理器更新 | 否 | 可选择开启 |
| 典型用途 | 延迟、等待条件 | 加载、下载、网络请求 | 技能动画、输入、战斗事件 |

此外，UE 还存在专门实现的 `UK2Node` 编辑器节点，例如内置资源加载节点。因此不能仅凭节点外观判断其底层继承关系。

**如果我们需要自己使用 C++ 编写一个通用蓝图异步节点，最常用的基类就是 `UBlueprintAsyncActionBase`。**

---

# 四、UBlueprintAsyncActionBase 底层原理（重点）

## 4.1 类继承关系

```mermaid
flowchart TD
    A[UObjectBase] --> B[UObjectBaseUtility]
    B --> C[UObject]
    C --> D[UBlueprintAsyncActionBase]

    D --> E[自定义异步节点]
    D --> F[UCancellableAsyncAction]
    D --> G[UAsyncActionHandleSaveGame]
    F --> H[UAbilityAsync]

    style D fill:#2563eb,color:#fff
    style F fill:#15803d,color:#fff
```

源码位置：

```cpp
Engine/Source/Runtime/Engine/Classes/
Kismet/BlueprintAsyncActionBase.h
```

使用时包含：

```cpp
#include "Kismet/BlueprintAsyncActionBase.h"
```

简化后的类定义如下：

```cpp
UCLASS(MinimalAPI)
class UBlueprintAsyncActionBase : public UObject
{
    GENERATED_BODY()

public:

    // 激活异步任务
    UFUNCTION(BlueprintCallable,
        meta = (BlueprintInternalUseOnly = "true"))
    virtual void Activate();

    // 将当前异步对象注册到 GameInstance
    virtual void RegisterWithGameInstance(
        const UObject* WorldContextObject
    );

    // 任务结束，解除注册，允许后续 GC 回收
    virtual void SetReadyToDestroy();

protected:

    // 注册到指定 GameInstance
    virtual void RegisterWithGameInstance(
        UGameInstance* GameInstance
    );
};
```

这里省略了部分内部实现。

最重要的是以下三个函数。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UBlueprintAsyncActionBase?utm_source=chatgpt.com)

| 函数 | 中文含义 | 作用 |
|---|---|---|
| Activate | 激活 | 委托绑定完成后启动任务 |
| RegisterWithGameInstance | 注册到游戏实例 | 防止任务执行期间被 GC 回收 |
| SetReadyToDestroy | 准备销毁 | 解除注册，允许对象被 GC 回收 |

注意，这个类本身：

- 没有自动创建线程。
- 没有自动执行耗时操作。
- 没有提供默认 Tick 更新。
- 没有自动实现业务层面的取消逻辑。
- 没有自动决定任务什么时候完成。

这些逻辑需要由具体的派生类实现。

---

# 五、从零实现一个蓝图异步节点

我们先实现一个简单的异步等待节点，理解整个创建过程。

需求如下：

- 输入等待时间。
- 等待结束后触发 `OnSuccess`。
- 输入参数非法时触发 `OnFailure`。
- 等待期间不阻塞游戏线程。
- 任务结束后允许 GC 回收。

## 5.1 创建头文件

### AsyncWaitAction.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Kismet/BlueprintAsyncActionBase.h"
#include "TimerManager.h"

#include "AsyncWaitAction.generated.h"

// 声明动态多播委托
// Result 表示传递给蓝图的结果
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(
    FAsyncWaitDelegate,
    float,
    Result
);

UCLASS()
class YOURGAME_API UAsyncWaitAction
    : public UBlueprintAsyncActionBase
{
    GENERATED_BODY()

public:

    // 等待成功
    UPROPERTY(BlueprintAssignable)
    FAsyncWaitDelegate OnSuccess;

    // 等待失败
    UPROPERTY(BlueprintAssignable)
    FAsyncWaitDelegate OnFailure;

    // 静态工厂函数
    // 用来创建异步任务对象
    UFUNCTION(BlueprintCallable,
        meta = (
            BlueprintInternalUseOnly = "true",
            WorldContext = "WorldContextObject",
            DisplayName = "Async Wait"
        ),
        Category = "Async")
    static UAsyncWaitAction* AsyncWait(
        UObject* WorldContextObject,
        float Duration
    );

    // 蓝图绑定完委托后自动调用
    virtual void Activate() override;

private:

    // 保存任务所属的 World
    TWeakObjectPtr<UWorld> CachedWorld;

    // 等待时间
    float WaitDuration = 0.0f;

    // 定时器句柄
    FTimerHandle TimerHandle;

    // 定时器完成回调
    void OnWaitFinished();
};
```

其中 `YOURGAME_API` 替换成自己项目的模块导出宏。

---

## 5.2 创建实现文件

### AsyncWaitAction.cpp

```cpp
#include "AsyncWaitAction.h"
#include "Engine/Engine.h"
#include "Engine/World.h"
#include "Engine/GameInstance.h"

UAsyncWaitAction* UAsyncWaitAction::AsyncWait(
    UObject* WorldContextObject,
    float Duration)
{
    // 1. 创建异步任务对象
    UAsyncWaitAction* Task =
        NewObject<UAsyncWaitAction>();

    // 2. 保存输入参数
    Task->WaitDuration = Duration;

    // 3. 获取 World
    if (GEngine && IsValid(WorldContextObject))
    {
        Task->CachedWorld =
            GEngine->GetWorldFromContextObject(
                WorldContextObject,
                EGetWorldErrorMode::ReturnNull
            );
    }

    // 4. 注册到 GameInstance，防止被 GC 回收
    if (UWorld* World = Task->CachedWorld.Get())
    {
        Task->RegisterWithGameInstance(World);
    }

    // 5. 返回异步代理对象
    return Task;
}
```

这里还没有真正开始等待。

接下来重写 `Activate()`。

```cpp
void UAsyncWaitAction::Activate()
{
    UWorld* World = CachedWorld.Get();

    // 检查运行环境和输入参数
    if (!World ||
        !World->GetGameInstance() ||
        !FMath::IsFinite(WaitDuration) ||
        WaitDuration <= 0.0f)
    {
        // 广播失败
        OnFailure.Broadcast(WaitDuration);

        // 解除注册
        SetReadyToDestroy();

        return;
    }

    // 设置一次性定时器
    World->GetTimerManager().SetTimer(
        TimerHandle,
        this,
        &UAsyncWaitAction::OnWaitFinished,
        WaitDuration,
        false
    );
}
```

等待完成：

```cpp
void UAsyncWaitAction::OnWaitFinished()
{
    // 广播成功事件
    OnSuccess.Broadcast(WaitDuration);

    // 任务结束，解除 GameInstance 注册
    SetReadyToDestroy();
}
```

这是用于讲解基本流程的精简示例，尚未处理等待期间切换关卡导致定时器消失的情况。实际项目需要增加取消和 World 清理逻辑，后面会讲。

---

## 5.3 最终生成的蓝图节点

编译后，可以在蓝图事件图中搜索 `Async Wait`。

节点大致具有以下引脚：

```mermaid
flowchart LR
    A[执行输入] --> B

    D[Duration<br/>等待时间] --> B

    B["Async Wait<br/>异步等待"]

    B -->|Then| C[继续执行]
    B -->|On Success| E[成功逻辑]
    B -->|On Failure| F[失败逻辑]
    B -->|Result| G[float 结果]

    style B fill:#24558a,color:#fff
    style E fill:#15803d,color:#fff
    style F fill:#b91c1c,color:#fff
```

| 蓝图引脚 | C++ 来源 |
|---|---|
| 执行输入 | 静态工厂函数 |
| Duration | 工厂函数的参数 |
| Then | 异步节点生成的立即执行出口 |
| On Success | OnSuccess 动态多播委托 |
| On Failure | OnFailure 动态多播委托 |
| Result | 动态多播委托中的参数 |

这里有一个很重要的知识点：

**异步节点中的多个白色执行出口，可以由 C++ 动态多播委托自动生成。**

通常不需要自己编写编辑器模块来绘制这些节点。

---

# 六、详细解释每个宏的作用

## 6.1 DECLARE_DYNAMIC_MULTICAST_DELEGATE

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(
    FAsyncWaitDelegate,
    float,
    Result
);
```

拆开来看：

| 部分 | 含义 |
|---|---|
| DECLARE | 声明 |
| DYNAMIC | 动态委托，支持 UE 反射系统 |
| MULTICAST | 多播，可以绑定多个监听者 |
| DELEGATE | 委托 |
| OneParam | 包含一个参数 |
| FAsyncWaitDelegate | 委托类型名称 |
| float | 参数类型 |
| Result | 参数名称 |

和你之前了解的 UE 委托一样，动态委托需要提供参数名称，因为 UE 需要通过反射生成对应的蓝图引脚。

例如：

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(
    FOnSkillLoaded,
    int32,
    SkillID,
    UAnimMontage*,
    Montage
);
```

蓝图就可以得到两个数据输出：

- Skill ID
- Montage

### 为什么使用多播委托？

因为蓝图异步节点使用可绑定的动态多播委托来描述回调事件。

```cpp
UPROPERTY(BlueprintAssignable)
FOnSkillLoaded OnSuccess;
```

调用：

```cpp
OnSuccess.Broadcast(1001, Montage);
```

就可以触发蓝图绑定到 `OnSuccess` 的逻辑。

---

## 6.2 BlueprintAssignable

```cpp
UPROPERTY(BlueprintAssignable)
FAsyncWaitDelegate OnSuccess;
```

表示这个多播委托可以在蓝图中进行绑定。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/exposing-gameplay-elements-to-blueprints-visual-scripting-in-unreal-engine?utm_source=chatgpt.com)

对于普通 Actor，它常用来实现事件分发器。

```cpp
UPROPERTY(BlueprintAssignable)
FOnHealthChanged OnHealthChanged;
```

对于异步代理对象，蓝图节点生成逻辑会利用这些委托创建对应的执行出口。

例如：

```cpp
UPROPERTY(BlueprintAssignable)
FAsyncWaitDelegate OnSuccess;

UPROPERTY(BlueprintAssignable)
FAsyncWaitDelegate OnFailure;

UPROPERTY(BlueprintAssignable)
FAsyncWaitDelegate OnProgress;
```

就可以形成三个回调出口。

其中 `OnProgress` 可以广播多次。

```cpp
OnProgress.Broadcast(0.1f);

OnProgress.Broadcast(0.5f);

OnProgress.Broadcast(0.9f);

OnSuccess.Broadcast(1.0f);
```

**异步节点的回调次数由业务实现决定，可以触发一次，也可以持续触发。**

### 多个委托的参数可以不同吗？

使用标准的 `UK2Node_BaseAsyncTask` 自动生成节点时，建议多个输出委托使用相同的参数签名。

因为这些委托通常共享节点上的数据输出引脚，不同签名容易造成引脚生成和数据传递问题。

实际项目中可以定义统一的结果结构体。

```cpp
USTRUCT(BlueprintType)
struct FSkillLoadResult
{
    GENERATED_BODY()

    UPROPERTY(BlueprintReadOnly)
    int32 SkillID = 0;

    UPROPERTY(BlueprintReadOnly)
    TObjectPtr<UAnimMontage> Montage = nullptr;

    UPROPERTY(BlueprintReadOnly)
    FString ErrorMessage;

    UPROPERTY(BlueprintReadOnly)
    float Progress = 0.0f;
};
```

然后统一声明委托：

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(
    FSkillLoadDelegate,
    const FSkillLoadResult&,
    Result
);
```

```cpp
UPROPERTY(BlueprintAssignable)
FSkillLoadDelegate OnSuccess;

UPROPERTY(BlueprintAssignable)
FSkillLoadDelegate OnFailure;

UPROPERTY(BlueprintAssignable)
FSkillLoadDelegate OnProgress;
```

这样可以减少复杂异步节点的数据输出问题。

---

## 6.3 BlueprintInternalUseOnly

```cpp
meta = (
    BlueprintInternalUseOnly = "true"
)
```

这是异步节点中非常重要的一个元数据。

假设我们直接暴露普通工厂函数：

```cpp
UFUNCTION(BlueprintCallable)
static UAsyncWaitAction* AsyncWait(
    UObject* WorldContextObject,
    float Duration
);
```

它本身是一个返回 `UAsyncWaitAction*` 的静态函数。

而我们希望蓝图使用专门的异步节点形式，自动完成：

1. 创建异步对象。
2. 绑定回调事件。
3. 调用 Activate。
4. 暴露多个执行出口。

`BlueprintInternalUseOnly` 的作用是隐藏普通函数调用形式，使其主要供蓝图内部节点生成机制使用。

真正负责识别异步工厂函数的还有其所属类、返回类型、相关函数标记，以及 `UK2Node_AsyncAction` 的节点注册逻辑。

**单独添加 `BlueprintInternalUseOnly` 并不会让一个普通函数自动获得异步能力。**

---

## 6.4 WorldContext

```cpp
meta = (
    WorldContext = "WorldContextObject"
)
```

作用是告诉蓝图系统，哪个参数用于获取当前世界上下文。

例如：

```cpp
static UAsyncWaitAction* AsyncWait(
    UObject* WorldContextObject,
    float Duration
);
```

在具有有效 World 上下文的角色蓝图中调用时，蓝图通常会自动传入当前上下文对象。

相当于：

```cpp
UAsyncWaitAction::AsyncWait(this, 3.0f);
```

为什么需要 WorldContext？

因为 `UBlueprintAsyncActionBase` 继承自 `UObject`，普通 UObject 未必能够直接获得有效的 World。

但很多操作都需要 World。

```cpp
World->GetTimerManager();

World->GetGameInstance();

World->GetFirstPlayerController();

World->GetLatentActionManager();
```

另外，编辑器 PIE 中可能同时存在多个 World，例如服务器和多个客户端，因此需要使用正确的上下文获取对应世界。

---

## 6.5 为什么工厂函数必须是 static？

```cpp
static UAsyncWaitAction* AsyncWait(
    UObject* WorldContextObject,
    float Duration
);
```

因为调用节点时，异步对象还没有被创建。

工厂函数本身负责创建该对象。

```cpp
UAsyncWaitAction* Task =
    NewObject<UAsyncWaitAction>();
```

然后返回它：

```cpp
return Task;
```

这种设计属于常见的工厂方法模式（Factory Method）。

每次执行节点时，通常都会创建一个独立的任务对象，因此不同请求能够保存各自的状态。

---

# 七、为什么需要 Activate，不能直接在工厂函数中执行吗？

**这是理解蓝图异步节点最关键的问题之一，也是非常常见的面试追问。**

先看错误写法。

## 7.1 错误写法

```cpp
UAsyncWaitAction* UAsyncWaitAction::AsyncWait(
    UObject* WorldContextObject,
    float Duration)
{
    UAsyncWaitAction* Task =
        NewObject<UAsyncWaitAction>();

    if (Duration <= 0.0f)
    {
        // 错误：此时蓝图还没有绑定委托
        Task->OnFailure.Broadcast(Duration);
    }

    return Task;
}
```

为什么会出问题？

因为此时工厂函数还没有返回对象，蓝图没有机会绑定 `OnFailure` 委托。

```mermaid
sequenceDiagram
    participant BP as 蓝图
    participant F as 工厂函数
    participant T as 异步对象

    BP->>F: 调用 AsyncWait
    F->>T: NewObject
    F->>T: OnFailure.Broadcast
    Note over T: 此时没有蓝图监听者
    F-->>BP: 返回 Task
    BP->>T: 绑定 OnFailure
    Note over BP,T: 回调已经丢失
```

`Broadcast()` 不会自动保存之前的广播结果。

---

## 7.2 正确写法

工厂函数只负责创建任务、初始化参数和建立必要的生命周期引用。

```cpp
UAsyncWaitAction* UAsyncWaitAction::AsyncWait(
    UObject* WorldContextObject,
    float Duration)
{
    UAsyncWaitAction* Task =
        NewObject<UAsyncWaitAction>();

    Task->WaitDuration = Duration;

    Task->RegisterWithGameInstance(
        WorldContextObject
    );

    return Task;
}
```

真正的任务启动放到 `Activate()`。

```cpp
void UAsyncWaitAction::Activate()
{
    if (WaitDuration <= 0.0f)
    {
        OnFailure.Broadcast(WaitDuration);

        SetReadyToDestroy();

        return;
    }

    // 真正启动异步任务
}
```

执行流程：

```mermaid
sequenceDiagram
    participant BP as 蓝图
    participant F as 工厂函数
    participant T as 异步代理对象
    participant S as 底层任务系统

    BP->>F: 调用静态工厂函数
    F->>T: NewObject 创建对象
    F->>T: 初始化参数
    F-->>BP: 返回代理对象

    BP->>T: 绑定 OnSuccess
    BP->>T: 绑定 OnFailure

    BP->>T: 调用 Activate
    T->>S: 启动异步任务
    T-->>BP: Activate 返回
    BP->>BP: 执行 Then

    S-->>T: 任务完成
    T->>BP: OnSuccess.Broadcast
    T->>T: SetReadyToDestroy
```

Epic 的 API 也明确将 `Activate()` 定义为委托完成绑定之后触发任务的入口。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UBlueprintAsyncActionBase?utm_source=chatgpt.com)

---

## 7.3 一个容易被忽略的执行顺序问题

假设：

```cpp
void UAsyncWaitAction::Activate()
{
    OnSuccess.Broadcast(100.0f);

    SetReadyToDestroy();
}
```

那么在标准异步节点展开流程下，执行顺序可能是：

```mermaid
flowchart TD
    A[进入异步节点] --> B[创建对象]
    B --> C[绑定委托]
    C --> D[Activate]
    D --> E[立即广播 OnSuccess]
    E --> F[执行蓝图成功分支]
    F --> G[Activate 返回]
    G --> H[执行 Then 分支]

    style E fill:#15803d,color:#fff
    style H fill:#2563eb,color:#fff
```

也就是说：

**OnSuccess 完全可能早于 Then 执行。**

因为 `Broadcast()` 通常是同步调用已绑定的委托。

即使节点叫异步节点，也不会自动将广播推迟到下一帧。

如果业务要求结果必须在下一帧返回，可以显式使用：

```cpp
World->GetTimerManager().SetTimerForNextTick(
    FTimerDelegate::CreateUObject(
        this,
        &UAsyncWaitAction::OnWaitFinished
    )
);
```

这个细节在处理本地缓存命中、参数校验失败、资源已经加载完成等情况时非常重要。

---

# 八、蓝图异步节点底层是怎么生成的？（源码重点）

前面我们只写了一个 UObject 派生类，却能够生成一个带多个执行出口的蓝图节点。

这是如何实现的？

主要涉及两个编辑器类。

```cpp
UK2Node_AsyncAction
UK2Node_BaseAsyncTask
```

继承关系：

```mermaid
flowchart TD
    A[UObject] --> B[UEdGraphNode]
    B --> C[UK2Node]
    C --> D[UK2Node_BaseAsyncTask]

    D --> E[UK2Node_AsyncAction]
    D --> F[UK2Node_PlayMontage]
    D --> G[UK2Node_AIMoveTo]
    D --> H[UK2Node_LatentGameplayTaskCall]

    style D fill:#2563eb,color:#fff
    style E fill:#15803d,color:#fff
```

这些类属于编辑器的 `BlueprintGraph` 模块。`UK2Node_AsyncAction` 负责通用的异步动作节点，`UK2Node_BaseAsyncTask` 提供通用的节点展开能力。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Editor/BlueprintGraph/UK2Node_AsyncAction?utm_source=chatgpt.com)

## 8.1 编辑器节点和运行时对象的区别

| 类 | 所属阶段 | 作用 |
|---|---|---|
| UK2Node | 编辑器 | 描述蓝图节点 |
| UK2Node_AsyncAction | 编辑器 | 识别并生成异步节点 |
| UK2Node_BaseAsyncTask | 编辑器 | 生成引脚、展开节点 |
| UBlueprintAsyncActionBase | 游戏运行时 | 执行异步任务 |
| UAsyncWaitAction | 游戏运行时 | 保存本次任务的数据和状态 |

这里非常重要：

**编辑器中看到的异步节点，与运行时通过 NewObject 创建的异步代理对象，是两个不同的对象。**

前者用于蓝图编辑和编译，后者负责游戏运行时逻辑。

---

## 8.2 核心源码路径

建议重点查看以下源码文件：

```cpp
// 异步任务基类
Runtime/Engine/Classes/Kismet/
BlueprintAsyncActionBase.h

// 异步任务基类实现
Runtime/Engine/Private/Kismet/
BlueprintAsyncActionBase.cpp

// 蓝图异步节点
Editor/BlueprintGraph/Classes/
K2Node_AsyncAction.h

Editor/BlueprintGraph/Private/
K2Node_AsyncAction.cpp

// 蓝图异步节点展开逻辑
Editor/BlueprintGraph/Classes/
K2Node_BaseAsyncTask.h

Editor/BlueprintGraph/Private/
K2Node_BaseAsyncTask.cpp
```

不同 UE5 小版本的实现文件位置可能略有调整。

主要关注下面几个函数：

| 函数 | 作用 |
|---|---|
| GetMenuActions | 注册蓝图右键菜单节点 |
| InitializeProxyFromFunction | 根据工厂函数初始化代理相关信息 |
| AllocateDefaultPins | 创建默认输入输出引脚 |
| ExpandNode | 编译时展开异步节点 |

---

## 8.3 ExpandNode 底层做了什么？

这是整个机制的核心。

假设我们蓝图中有这样一个节点：

```mermaid
flowchart LR
    A[BeginPlay] --> B[Async Wait<br/>Duration = 3]
    B -->|Then| C[打印 A]
    B -->|OnSuccess| D[打印 B]
    B -->|OnFailure| E[打印 C]
```

蓝图编译器在编译过程中，会将这个节点展开为多个更基础的节点。

概念上如下：

```mermaid
flowchart TD
    A[BeginPlay] --> B[调用 AsyncWait 工厂函数]
    B --> C[获得异步代理对象]
    C --> D{代理对象有效}

    D -->|是| E[绑定 OnSuccess 委托]
    E --> F[绑定 OnFailure 委托]
    F --> G[调用 Activate]
    G --> H[打印 A]

    I[生成的成功事件] --> J[保存结果参数]
    J --> K[打印 B]

    L[生成的失败事件] --> M[保存结果参数]
    M --> N[打印 C]

    E -.绑定.-> I
    F -.绑定.-> L

    style G fill:#2563eb,color:#fff
    style K fill:#15803d,color:#fff
    style N fill:#b91c1c,color:#fff
```

如果使用 C++ 表达等价逻辑，大致如下。

```cpp
// 蓝图编译展开后的等价逻辑
// 用于解释原理，并非引擎原始源码

UAsyncWaitAction* Task =
    UAsyncWaitAction::AsyncWait(this, 3.0f);

if (IsValid(Task))
{
    // 绑定成功事件
    Task->OnSuccess.AddDynamic(
        this,
        &AMyCharacter::HandleSuccess
    );

    // 绑定失败事件
    Task->OnFailure.AddDynamic(
        this,
        &AMyCharacter::HandleFailure
    );

    // 激活任务
    Task->Activate();
}

// Then 后续逻辑
PrintA();
```

回调函数：

```cpp
UFUNCTION()
void HandleSuccess(float Result)
{
    PrintB();
}

UFUNCTION()
void HandleFailure(float Result)
{
    PrintC();
}
```

**所以一个看上去非常复杂的蓝图异步节点，实际上可以理解为工厂函数、代理对象、动态多播委托和激活函数的组合。**

---

## 8.4 为什么打包后没有编辑器模块也能运行？

因为节点展开是在蓝图编译阶段完成的。

```mermaid
flowchart TD
    A[蓝图编辑器中的异步节点]
    A --> B[蓝图编译器]
    B --> C[ExpandNode 展开节点]
    C --> D[普通函数调用与委托绑定]
    D --> E[生成蓝图字节码]
    E --> F[打包后的游戏运行]
    F --> G[创建运行时异步对象]

    style B fill:#7e22ce,color:#fff
    style F fill:#15803d,color:#fff
```

因此，如果只需要继承 `UBlueprintAsyncActionBase` 实现普通异步节点，通常不需要在游戏运行时模块中添加 `BlueprintGraph` 和 `UnrealEd` 依赖。

常规示例的 `Build.cs` 依赖如下：

```cpp
PublicDependencyModuleNames.AddRange(
    new string[]
    {
        "Core",
        "CoreUObject",
        "Engine"
    }
);
```

如果需要完全自定义节点外观、动态引脚、特殊编译逻辑，才需要进一步实现自定义 `UK2Node`，通常放入独立编辑器模块。

还可以使用：

```cpp
UCLASS(meta = (HasDedicatedAsyncNode))
```

通知引擎该类拥有专门的异步节点实现，避免自动生成默认的 `UK2Node_AsyncAction`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UBlueprintAsyncActionBase?utm_source=chatgpt.com)

---

# 九、异步节点的生命周期与 GC（重点）

这是实际开发中非常容易产生 Bug 的地方。

## 9.1 为什么异步对象不会立即被 GC 回收？

假设我们这样写：

```cpp
UAsyncWaitAction* Task =
    NewObject<UAsyncWaitAction>();

return Task;
```

`Task` 是一个局部变量。

工厂函数返回后，局部指针就离开了作用域。

此时如果没有其他有效强引用，异步对象未来就可能被 GC 回收。

假设任务需要等待 10 秒。

| 时间 | 发生的事情 |
|---|---|
| 0 秒 | 创建异步对象 |
| 0.01 秒 | 发起异步请求 |
| 3 秒 | 引擎执行 GC |
| 3 秒 | 对象没有强引用，可能被回收 |
| 10 秒 | 底层任务完成 |
| 10 秒 | 回调目标已经失效 |

使用 `CreateUObject` 等弱绑定时，可能表现为回调没有执行。使用不安全的裸指针捕获时，甚至可能造成崩溃。

因此需要管理异步代理对象的生命周期。

---

## 9.2 RegisterWithGameInstance

```cpp
Task->RegisterWithGameInstance(
    WorldContextObject
);
```

它的作用是将当前异步对象注册到 GameInstance，使其在任务执行期间保持有效。

简化后的实现逻辑如下：

```cpp
void UBlueprintAsyncActionBase::
    RegisterWithGameInstance(UGameInstance* GameInstance)
{
    if (GameInstance)
    {
        // 记录注册的 GameInstance
        RegisteredWithGameInstance = GameInstance;

        // 让 GameInstance 持有当前对象
        GameInstance->RegisterReferencedObject(this);
    }
}
```

以上是机制示意，省略了重复注册等检查。

引用关系如下：

```mermaid
flowchart TD
    A[UE GC 可达对象] --> B[GameInstance]

    B -->|强引用| C[异步任务对象]

    C --> D[任务参数]
    C --> E[异步请求句柄]
    C --> F[动态多播委托]

    F -.弱目标引用.-> G[角色蓝图]

    style B fill:#2563eb,color:#fff
    style C fill:#15803d,color:#fff
```

只要 GameInstance 仍然有效并保持注册，该任务就能够继续存活，即使最初调用它的蓝图对象已经消失。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UBlueprintAsyncActionBase/RegisterWithGameInstance?application_version=5.8\&utm_source=chatgpt.com)

---

## 9.3 SetReadyToDestroy

```cpp
SetReadyToDestroy();
```

简化后的实现逻辑：

```cpp
void UBlueprintAsyncActionBase::SetReadyToDestroy()
{
    if (UGameInstance* GameInstance =
        RegisteredWithGameInstance.Get())
    {
        // 移除 GameInstance 对当前对象的引用
        GameInstance->UnregisterReferencedObject(this);

        RegisteredWithGameInstance.Reset();
    }
}
```

执行之后：

```mermaid
flowchart TD
    A[GameInstance]

    B[异步任务对象]

    A -.解除注册.-> B

    B --> C{是否还存在其他强引用}

    C -->|是| D[继续存活]
    C -->|否| E[后续 GC 回收]

    style E fill:#b91c1c,color:#fff
```

注意：

**SetReadyToDestroy() 不会立即销毁 UObject。**

它主要负责解除注册，使对象具备被 GC 回收的条件。

如果其他对象仍然持有它：

```cpp
UPROPERTY()
TObjectPtr<UAsyncWaitAction> CurrentTask;
```

那么调用 `SetReadyToDestroy()` 后，该任务仍可能继续存在。

---

## 9.4 如果忘记调用 SetReadyToDestroy 会发生什么？

假设每次释放技能都创建一个新的异步任务。

```cpp
Task->RegisterWithGameInstance(this);
```

但是任务结束后忘记：

```cpp
SetReadyToDestroy();
```

那么可能形成：

```mermaid
flowchart TD
    A[GameInstance]

    A --> B[异步任务 1 已完成]
    A --> C[异步任务 2 已完成]
    A --> D[异步任务 3 已完成]
    A --> E[异步任务 10000 已完成]

    style B fill:#b91c1c,color:#fff
    style C fill:#b91c1c,color:#fff
    style D fill:#b91c1c,color:#fff
    style E fill:#b91c1c,color:#fff
```

这些对象在 GameInstance 的生命周期内可能一直无法被回收。

造成：

- UObject 数量不断增长。
- 内存占用持续上涨。
- GC 遍历成本增加。
- 委托、资源句柄长期被持有。
- 部分监听任务可能继续接收事件。

因此，异步节点的所有终止路径都应该考虑清理逻辑。

包括：

- 成功。
- 失败。
- 主动取消。
- 超时。
- 所属对象销毁。
- World 被清理。

---

## 9.5 为什么不直接使用 AddToRoot？

也可以通过：

```cpp
Task->AddToRoot();
```

阻止对象被 GC 回收。

完成时调用：

```cpp
Task->RemoveFromRoot();
```

但需要更加谨慎地管理其生命周期。

| 对比项 | AddToRoot | RegisterWithGameInstance |
|---|---|---|
| 防止 GC | 可以 | 可以 |
| 生命周期 | RootSet 管理 | 指定 GameInstance 管理 |
| 多 PIE 世界隔离 | 需要手动考虑 | 更容易管理 |
| 忘记解除 | 可能长期存活 | 可能存活到 GameInstance 结束 |
| 普通游戏异步节点 | 通常不优先使用 | 推荐 |

还需要注意：

```cpp
NewObject<UAsyncWaitAction>(this);
```

即使指定了 `Outer`，也不能简单认为 Outer 一定会通过强引用保活所有内部对象。

`Outer` 主要表达对象的所属关系，不能替代明确的 GC 引用管理。

---

# 十、异步节点如何实现取消功能？

在动作游戏中非常重要。

例如：

1. 玩家释放技能 A。
2. 开始异步加载技能 A 的动画。
3. 玩家切换角色。
4. 技能 A 的动画加载完成。
5. 旧角色的技能逻辑错误执行。

这就需要取消异步任务。

UE 专门提供了一个基类：

```cpp
UCancellableAsyncAction
```

包含头文件：

```cpp
#include "Engine/CancellableAsyncAction.h"
```

继承关系：

```cpp
UObject
    -> UBlueprintAsyncActionBase
        -> UCancellableAsyncAction
```

核心函数：

```cpp
virtual void Cancel();

virtual bool IsActive() const;

virtual bool ShouldBroadcastDelegates() const;
```

以及用于检查 GameInstance 注册状态的：

```cpp
IsRegistered();
```

它还通过 `ExposedAsyncProxy` 元数据让蓝图获得代理对象，以便后续调用取消函数。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UCancellableAsyncAction?application_version=5.8\&utm_source=chatgpt.com)

---

## 10.1 ExposedAsyncProxy

我们也可以在自己的异步节点上声明：

```cpp
UCLASS(
    BlueprintType,
    meta = (ExposedAsyncProxy = "AsyncTask")
)
class YOURGAME_API UMyAsyncAction
    : public UBlueprintAsyncActionBase
{
    GENERATED_BODY()
};
```

这样蓝图节点就可以额外提供一个代理对象输出。

```mermaid
flowchart TD
    A[发起异步任务] --> B[Async Load Skill]

    B -->|AsyncTask| C[保存任务对象]
    B -->|OnSuccess| D[播放技能动画]
    B -->|OnFailure| E[处理失败]

    F[技能被打断] --> G[读取任务对象]
    C -.-> G
    G --> H[Cancel]

    style H fill:#b91c1c,color:#fff
```

蓝图可以将该对象保存到变量中，在需要时调用：

```cpp
CurrentTask->Cancel();
```

---

## 10.2 取消任务需要做什么？

以定时器任务为例：

```cpp
void UMyAsyncAction::Cancel()
{
    // 清除底层定时器
    if (UWorld* World = CachedWorld.Get())
    {
        World->GetTimerManager().ClearTimer(
            TimerHandle
        );
    }

    // 调用 UCancellableAsyncAction 的取消逻辑
    Super::Cancel();
}
```

以资源加载任务为例：

```cpp
void UMyAsyncAction::Cancel()
{
    if (LoadHandle.IsValid())
    {
        // 取消资源请求句柄
        LoadHandle->CancelHandle();

        LoadHandle.Reset();
    }

    Super::Cancel();
}
```

不同的底层任务需要对应的清理方式。

| 异步业务 | 取消时需要执行的操作 |
|---|---|
| Timer | ClearTimer |
| HTTP | CancelRequest |
| 异步资源加载 | CancelHandle |
| 事件监听 | RemoveDelegate、RemoveDynamic |
| 动画播放 | 解除监听，根据需求停止动画 |
| GAS 技能任务 | EndTask |
| 工作线程计算 | 设置取消标记，让任务主动退出 |

对于资源加载，`CancelHandle()` 会阻止该句柄的完成回调，包括已经进入延迟回调队列的情况。但共享资源仍可能因为其他请求继续加载。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/FStreamableHandle?application_version=5.5\&utm_source=chatgpt.com)

---

# 十一、实战：实现一个异步加载技能动画节点

下面实现一个更接近商业项目的示例。

需求：

- 使用软引用加载技能蒙太奇。
- 返回成功和失败回调。
- 蓝图可以主动取消。
- 防止重复完成。
- 任务执行期间防止 GC。
- 完成后释放加载句柄。
- 不同步加载资源。

这里使用 `UCancellableAsyncAction`。

## 11.1 头文件

### AsyncLoadSkillMontage.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Engine/CancellableAsyncAction.h"
#include "Engine/StreamableManager.h"
#include "Animation/AnimMontage.h"

#include "AsyncLoadSkillMontage.generated.h"

// 成功和失败统一使用相同的委托签名
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(
    FSkillMontageLoadDelegate,
    int32,
    SkillID,
    UAnimMontage*,
    Montage
);

UCLASS(BlueprintType)
class YOURGAME_API UAsyncLoadSkillMontage
    : public UCancellableAsyncAction
{
    GENERATED_BODY()

public:

    // 加载成功
    UPROPERTY(BlueprintAssignable)
    FSkillMontageLoadDelegate OnSuccess;

    // 加载失败
    UPROPERTY(BlueprintAssignable)
    FSkillMontageLoadDelegate OnFailure;

    // 工厂函数
    UFUNCTION(BlueprintCallable,
        meta = (
            BlueprintInternalUseOnly = "true",
            WorldContext = "WorldContextObject",
            DisplayName = "Async Load Skill Montage"
        ),
        Category = "Combat|Async")
    static UAsyncLoadSkillMontage* LoadSkillMontage(
        UObject* WorldContextObject,
        int32 SkillID,
        TSoftObjectPtr<UAnimMontage> MontageAsset
    );

    // 激活任务
    virtual void Activate() override;

    // 主动取消
    virtual void Cancel() override;

private:

    // 技能 ID
    int32 CachedSkillID = 0;

    // 技能动画软引用
    UPROPERTY()
    TSoftObjectPtr<UAnimMontage> CachedMontage;

    // 异步加载句柄
    TSharedPtr<FStreamableHandle> LoadHandle;

    // 是否已经进入终止状态
    bool bFinished = false;

    // 加载完成回调
    void OnLoadCompleted();

    // 统一处理成功和失败
    void Finish(UAnimMontage* Montage);
};
```

---

## 11.2 工厂函数实现

```cpp
#include "AsyncLoadSkillMontage.h"
#include "Engine/AssetManager.h"

UAsyncLoadSkillMontage*
UAsyncLoadSkillMontage::LoadSkillMontage(
    UObject* WorldContextObject,
    int32 SkillID,
    TSoftObjectPtr<UAnimMontage> MontageAsset)
{
    // 创建独立的异步任务实例
    UAsyncLoadSkillMontage* Task =
        NewObject<UAsyncLoadSkillMontage>();

    // 保存任务参数
    Task->CachedSkillID = SkillID;
    Task->CachedMontage = MontageAsset;

    // 防止任务过程中被 GC
    if (IsValid(WorldContextObject))
    {
        Task->RegisterWithGameInstance(
            WorldContextObject
        );
    }

    return Task;
}
```

---

## 11.3 激活异步任务

```cpp
void UAsyncLoadSkillMontage::Activate()
{
    // 防止重复激活
    if (bFinished || LoadHandle.IsValid())
    {
        return;
    }

    // 必须具有有效的游戏实例
    if (!IsRegistered())
    {
        bFinished = true;
        SetReadyToDestroy();
        return;
    }

    // 检查是否配置资源路径
    if (CachedMontage.IsNull())
    {
        Finish(nullptr);
        return;
    }

    // 获取全局资源流送管理器
    FStreamableManager& Manager =
        UAssetManager::GetStreamableManager();

    // 发起异步加载
    LoadHandle = Manager.RequestAsyncLoad(
        CachedMontage.ToSoftObjectPath(),

        FStreamableDelegate::CreateUObject(
            this,
            &UAsyncLoadSkillMontage::OnLoadCompleted
        )
    );

    // 请求创建失败
    if (!LoadHandle.IsValid())
    {
        Finish(nullptr);
    }
}
```

这里使用了三个重要的类。

| 类型 | 作用 |
|---|---|
| TSoftObjectPtr | 保存资源软引用 |
| FStreamableManager | 管理资源异步加载 |
| FStreamableHandle | 管理本次资源加载请求 |

`RequestAsyncLoad` 的典型行为是提交资源请求，然后通过委托通知加载完成。即使资源已经加载，标准接口也会安排稍后的完成回调。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/FStreamableManager/RequestAsyncLoad?application_version=5.5\&utm_source=chatgpt.com)

---

## 11.4 加载完成回调

```cpp
void UAsyncLoadSkillMontage::OnLoadCompleted()
{
    // 软引用尝试获取已经加载的对象
    UAnimMontage* Montage = CachedMontage.Get();

    Finish(Montage);
}
```

需要注意：

```cpp
CachedMontage.Get();
```

不会主动执行同步加载。

如果加载失败，可能返回 `nullptr`。

所以收到资源加载完成通知后，仍然需要检查最终对象是否有效。

---

## 11.5 统一处理完成逻辑

```cpp
void UAsyncLoadSkillMontage::Finish(
    UAnimMontage* Montage)
{
    // 防止重复完成
    if (bFinished)
    {
        return;
    }

    // 在广播前进入终止状态
    // 避免蓝图回调中重复调用 Cancel 等操作
    bFinished = true;

    // 检查任务是否仍然允许广播
    if (ShouldBroadcastDelegates())
    {
        if (IsValid(Montage))
        {
            OnSuccess.Broadcast(
                CachedSkillID,
                Montage
            );
        }
        else
        {
            OnFailure.Broadcast(
                CachedSkillID,
                nullptr
            );
        }
    }

    // 释放当前任务持有的加载句柄
    LoadHandle.Reset();

    // 解除注册，允许后续 GC 回收
    SetReadyToDestroy();
}
```

---

## 11.6 取消任务

```cpp
void UAsyncLoadSkillMontage::Cancel()
{
    if (bFinished)
    {
        return;
    }

    // 先标记为结束，防止重入
    bFinished = true;

    if (LoadHandle.IsValid())
    {
        // 取消当前请求
        LoadHandle->CancelHandle();

        LoadHandle.Reset();
    }

    // 执行基类的取消和解除注册逻辑
    Super::Cancel();
}
```

这里设计为主动取消后不再广播成功或者失败事件。如果业务需要 `OnCancelled` 出口，需要另外设计取消通知及广播时机。

---

## 11.7 完整生命周期

```mermaid
flowchart TD
    A[蓝图调用 LoadSkillMontage]
    A --> B[NewObject 创建异步对象]
    B --> C[保存技能ID和软引用]
    C --> D[注册到 GameInstance]
    D --> E[绑定蓝图委托]
    E --> F[Activate]

    F --> G{运行环境有效}
    G -->|否| R[结束任务]
    G -->|是| H{资源路径有效}

    H -->|否| I[OnFailure]
    H -->|是| J[RequestAsyncLoad]

    J --> K[等待资源加载]
    K --> L{加载结果}

    L -->|成功| M[OnSuccess]
    L -->|失败| I

    K -->|主动取消| N[CancelHandle]
    N --> O[Super Cancel]

    M --> P[释放加载句柄]
    I --> P
    P --> R

    R --> Q[SetReadyToDestroy]
    Q --> S[等待 GC]
    O --> S

    style F fill:#2563eb,color:#fff
    style M fill:#15803d,color:#fff
    style I fill:#b91c1c,color:#fff
    style N fill:#b45309,color:#fff
```

以上代码按照 UE5 常用 API 编写，假设运行在有效的游戏 World 中，尚未在具体 UE 工程里编译验证。实际接入时还需要由技能或角色的生命周期管理者，在技能结束、角色销毁时调用 `Cancel()`。

---

## 11.8 资源加载完成以后，会不会被 GC 回收？

会有这种可能。

注意这几个对象的区别：

```cpp
TSoftObjectPtr<UAnimMontage> CachedMontage;
```

软引用不会阻止资源被 GC 回收。

```cpp
TSharedPtr<FStreamableHandle> LoadHandle;
```

活跃的加载句柄可以帮助保持加载资源的引用。

执行：

```cpp
LoadHandle.Reset();
```

当相关句柄引用全部释放，并且没有其他强引用时，资源就可能在后续 GC 中被回收。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/FStreamableHandle/ReleaseHandle?utm_source=chatgpt.com)

因此，如果技能资源需要长期驻留，可以由角色资源管理组件保存。

```cpp
UPROPERTY(Transient)
TObjectPtr<UAnimMontage> LoadedSkillMontage;
```

```cpp
void UCombatComponent::OnSkillLoaded(
    int32 SkillID,
    UAnimMontage* Montage)
{
    // 保持资源强引用
    LoadedSkillMontage = Montage;
}
```

实际商业项目通常会区分：

- 异步任务的生命周期。
- 资源加载句柄的生命周期。
- 资源本身的生命周期。
- 使用资源的角色或技能生命周期。

这四者需要分别管理。

---

# 十二、Delay 节点底层是如何实现的？

前面讲的 `UBlueprintAsyncActionBase` 是异步代理对象。

但是 UE 自带的 `Delay` 使用另一套机制。

## 12.1 Latent Action（潜在动作）

主要涉及以下类：

| 类 | 中文名称 | 作用 |
|---|---|---|
| FLatentActionInfo | 潜在动作信息 | 保存恢复执行的位置 |
| FPendingLatentAction | 待处理潜在动作 | 定义任务更新逻辑 |
| FLatentActionManager | 潜在动作管理器 | 管理和更新潜在动作 |
| FLatentResponse | 潜在动作响应 | 通知管理器任务完成 |
| FDelayAction | 延迟动作 | 具体实现等待时间逻辑 |

## 12.2 Delay 函数声明

简化后的声明：

```cpp
UFUNCTION(
    BlueprintCallable,
    Category = "Utilities|FlowControl",
    meta = (
        WorldContext = "WorldContextObject",
        Latent,
        LatentInfo = "LatentInfo",
        Duration = "0.2"
    )
)
static void Delay(
    const UObject* WorldContextObject,
    float Duration,
    FLatentActionInfo LatentInfo
);
```

这里有两个特殊元数据：

```cpp
Latent
```

表示该函数属于潜在动作。

```cpp
LatentInfo = "LatentInfo"
```

指定哪个参数用于保存潜在动作的恢复信息。

---

## 12.3 FLatentActionInfo

这是理解 Delay 的关键数据结构。

```cpp
USTRUCT(BlueprintInternalUseOnly)
struct FLatentActionInfo
{
    GENERATED_BODY()

    // 蓝图恢复执行的位置
    int32 Linkage;

    // 当前潜在动作的标识
    int32 UUID;

    // 等待结束后需要调用的函数
    FName ExecutionFunction;

    // 恢复执行的目标对象
    TObjectPtr<UObject> CallbackTarget;
};
```

各个字段的作用如下。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FLatentActionInfo?lang=en-US\&utm_source=chatgpt.com)

| 字段 | 示例 | 含义 |
|---|---|---|
| CallbackTarget | BP_PlayerCharacter | 恢复哪个对象上的逻辑 |
| ExecutionFunction | ExecuteUbergraph_BP_PlayerCharacter | 恢复执行哪个蓝图函数 |
| Linkage | 125 | 从该函数的哪个入口继续执行 |
| UUID | 1001 | 标识和查找当前潜在动作 |

举个例子。

```mermaid
flowchart TD
    A[BeginPlay] --> B[打印 Hello]
    B --> C[Delay 3秒]
    C --> D[打印 World]
    D --> E[生成怪物]

    style C fill:#b45309,color:#fff
    style D fill:#15803d,color:#fff
```

当执行到 Delay 时，引擎会记录必要的信息：

```cpp
CallbackTarget = 当前角色对象;

ExecutionFunction = 蓝图生成的事件图函数;

Linkage = 打印World对应的恢复入口;

UUID = 当前Delay节点的标识;
```

三秒后，通过这些信息恢复执行后续蓝图逻辑。

可以将其理解为保存了一个蓝图执行的恢复位置。

它不需要让游戏线程在此处休眠，也不需要一直保留当前 C++ 调用栈。

---

## 12.4 FDelayAction 的实现

简化源码如下：

```cpp
class FDelayAction : public FPendingLatentAction
{
public:

    // 剩余等待时间
    float TimeRemaining;

    // 恢复执行的函数
    FName ExecutionFunction;

    // 恢复入口
    int32 OutputLink;

    // 回调目标，使用弱引用
    FWeakObjectPtr CallbackTarget;

    FDelayAction(
        float Duration,
        const FLatentActionInfo& LatentInfo)
        : TimeRemaining(Duration)
        , ExecutionFunction(
            LatentInfo.ExecutionFunction)
        , OutputLink(LatentInfo.Linkage)
        , CallbackTarget(
            LatentInfo.CallbackTarget)
    {
    }

    virtual void UpdateOperation(
        FLatentResponse& Response) override
    {
        // 每次更新扣除经过的时间
        TimeRemaining -= Response.ElapsedTime();

        // 时间结束后通知管理器恢复执行
        Response.FinishAndTriggerIf(
            TimeRemaining <= 0.0f,
            ExecutionFunction,
            OutputLink,
            CallbackTarget
        );
    }
};
```

核心就是：

```cpp
TimeRemaining -= Response.ElapsedTime();
```

以及：

```cpp
Response.FinishAndTriggerIf(...);
```

`FPendingLatentAction` 提供 `UpdateOperation` 更新接口，`FLatentResponse` 提供经过时间和任务完成通知等功能。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FPendingLatentAction?utm_source=chatgpt.com)

---

## 12.5 Delay 的注册过程

简化后的实现：

```cpp
void UKismetSystemLibrary::Delay(
    const UObject* WorldContextObject,
    float Duration,
    FLatentActionInfo LatentInfo)
{
    UWorld* World =
        GEngine->GetWorldFromContextObject(
            WorldContextObject,
            EGetWorldErrorMode::ReturnNull
        );

    if (World)
    {
        // 获取当前世界的潜在动作管理器
        FLatentActionManager& Manager =
            World->GetLatentActionManager();

        // 查找当前对象是否已经存在该延迟任务
        FDelayAction* ExistingAction =
            Manager.FindExistingAction<FDelayAction>(
                LatentInfo.CallbackTarget,
                LatentInfo.UUID
            );

        if (!ExistingAction)
        {
            // 注册新的延迟任务
            Manager.AddNewAction(
                LatentInfo.CallbackTarget,
                LatentInfo.UUID,
                new FDelayAction(
                    Duration,
                    LatentInfo
                )
            );
        }
    }
}
```

注意这里的：

```cpp
FindExistingAction<FDelayAction>(
    LatentInfo.CallbackTarget,
    LatentInfo.UUID
);
```

这就是为什么同一个 Delay 节点在等待期间再次触发，通常不会创建新的等待任务。

---

## 12.6 Delay 和 Retriggerable Delay 的区别

假设等待时间为 3 秒。

玩家在第 0 秒、第 1 秒、第 2 秒分别触发一次。

### 普通 Delay

| 时间 | 操作 | 剩余时间 |
|---|---|---:|
| 0 秒 | 第一次触发 | 3 秒 |
| 1 秒 | 再次触发，被忽略 | 2 秒 |
| 2 秒 | 再次触发，被忽略 | 1 秒 |
| 3 秒 | 执行完成 | 0 秒 |

### Retriggerable Delay（可重新触发延迟）

| 时间 | 操作 | 剩余时间 |
|---|---|---:|
| 0 秒 | 第一次触发 | 3 秒 |
| 1 秒 | 再次触发，重置时间 | 3 秒 |
| 2 秒 | 再次触发，重置时间 | 3 秒 |
| 3 秒 | 继续等待 | 2 秒 |
| 4 秒 | 继续等待 | 1 秒 |
| 5 秒 | 执行完成 | 0 秒 |

底层逻辑差别主要在于：

```cpp
if (ExistingAction)
{
    // 重置剩余时间
    ExistingAction->TimeRemaining = Duration;
}
```

官方文档也明确说明，普通 Delay 会忽略倒计时期间的重复调用，Retriggerable Delay 会重置倒计时。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Utilities/FlowControl/Delay?utm_source=chatgpt.com)

### 游戏应用场景

例如角色受到攻击后，5 秒内不再受到攻击就自动回血。

可以使用 Retriggerable Delay。

```mermaid
flowchart TD
    A[角色受到伤害] --> B[停止自动回血]
    B --> C[Retriggerable Delay 5秒]
    C --> D[开始自动回血]

    E[期间再次受到伤害] --> B

    style C fill:#b45309,color:#fff
    style D fill:#15803d,color:#fff
```

每次受到伤害都会重新开始计算等待时间。

---

# 十三、蓝图异步节点与多线程结合

如果我们希望实现真正的后台计算，例如：

- 大量伤害模拟。
- 大量怪物距离计算。
- 数据解析。
- 地形数据生成。
- 路径数据计算。
- 大型配置文件处理。

可以使用 `Async` 或 `UE::Tasks` 等任务系统。

## 13.1 基本实现

```cpp
#include "Async/Async.h"
```

```cpp
void UAsyncCalculateAction::Activate()
{
    // 在游戏线程准备弱引用
    TWeakObjectPtr<UAsyncCalculateAction> WeakThis(this);

    // 提前复制需要计算的数据
    const TArray<float> DataCopy = InputData;

    Async(
        EAsyncExecution::ThreadPool,

        [WeakThis, DataCopy]()
        {
            // 当前位于工作线程

            double Result = 0.0;

            for (float Value : DataCopy)
            {
                Result += Value * Value;
            }

            // 将计算结果提交回游戏线程
            AsyncTask(
                ENamedThreads::GameThread,

                [WeakThis, Result]()
                {
                    // 当前位于游戏线程

                    UAsyncCalculateAction* Task =
                        WeakThis.Get();

                    if (!Task)
                    {
                        return;
                    }

                    // 假设此类继承 UCancellableAsyncAction
                    if (!Task->ShouldBroadcastDelegates())
                    {
                        return;
                    }

                    // 广播给蓝图
                    Task->OnSuccess.Broadcast(Result);

                    // 结束任务
                    Task->SetReadyToDestroy();
                }
            );
        }
    );
}
```

执行流程：

```mermaid
sequenceDiagram
    participant BP as 蓝图
    participant GT as 游戏线程
    participant TP as 线程池

    BP->>GT: Activate
    GT->>GT: 复制计算数据
    GT->>TP: 提交计算任务
    GT-->>BP: 执行 Then

    TP->>TP: 执行大量计算
    TP->>GT: AsyncTask GameThread

    GT->>GT: 检查对象和任务状态
    GT->>BP: OnSuccess.Broadcast
    GT->>GT: SetReadyToDestroy
```

---

## 13.2 为什么不能直接在子线程操作 Actor？

错误示例：

```cpp
Async(EAsyncExecution::ThreadPool, [this]()
{
    // 危险：直接访问游戏对象
    OwnerCharacter->SetActorLocation(
        FVector::ZeroVector
    );

    // 危险：直接触发蓝图事件
    OnSuccess.Broadcast();
});
```

可能存在以下问题：

- 游戏线程同时修改 Actor。
- UObject 可能正在被销毁或回收。
- 蓝图执行环境通常要求游戏线程。
- 组件和物理状态可能正在更新。
- 出现数据竞争和非法内存访问。

常规游戏逻辑建议遵循以下规则：

| 操作 | 工作线程是否适合 |
|---|---|
| 纯数学计算 | 可以 |
| 操作独立的 FVector 数据 | 可以 |
| 读取独立复制的数组 | 可以 |
| JSON 解析独立数据 | 可以 |
| 修改正在使用的 Actor | 通常不可以 |
| SpawnActor | 通常不可以 |
| 修改 UMG 控件 | 不可以 |
| 广播普通蓝图事件 | 应回到游戏线程 |
| 修改游戏线程共享容器 | 需要同步或重新设计 |

对于明确声明为线程安全的引擎接口，可以按照对应接口的约定使用。

---

## 13.3 为什么要使用 TWeakObjectPtr？

错误写法：

```cpp
Async(EAsyncExecution::ThreadPool, [this]()
{
    DoSomething();
});
```

假设后台任务执行 5 秒，但是对象在第 2 秒就已经销毁。

Lambda 捕获的 `this` 就可能成为悬空指针。

推荐方式：

```cpp
TWeakObjectPtr<UMyAsyncAction> WeakThis(this);
```

回到游戏线程后检查：

```cpp
if (UMyAsyncAction* Task = WeakThis.Get())
{
    Task->HandleResult();
}
```

但还存在一个容易忽略的问题：

**弱指针有效，只能说明对象仍然有效，无法说明对应的业务任务仍然有效。**

例如：

- 玩家取消了技能。
- 角色已经切换。
- 加载请求已经过期。
- 任务已调用 SetReadyToDestroy，但还没有发生 GC。

因此还需要判断：

```cpp
if (!Task->ShouldBroadcastDelegates())
{
    return;
}
```

或者检查自定义状态：

```cpp
if (Task->bCancelled || Task->bFinished)
{
    return;
}
```

如果后台计算也需要立即停止，可以使用线程安全的取消标记，并在计算循环中定期检查。

---

# 十四、异步节点在 GAS 战斗系统中的应用

对于鸣潮类动作游戏的战斗系统，这部分尤其重要。

GAS 中大量节点都具有异步行为。

例如：

| AbilityTask | 作用 |
|---|---|
| PlayMontageAndWait | 播放蒙太奇并等待结果 |
| WaitGameplayEvent | 等待 GameplayEvent |
| WaitDelay | 等待一段时间 |
| WaitInputPress | 等待按键按下 |
| WaitInputRelease | 等待按键释放 |
| WaitGameplayTagAdd | 等待标签添加 |
| WaitGameplayTagRemove | 等待标签移除 |
| WaitTargetData | 等待目标数据 |
| ApplyRootMotionConstantForce | 施加持续根运动力 |
| ApplyRootMotionMoveToForce | 通过根运动移动到目标位置 |

## 14.1 AbilityTask 的继承关系

```mermaid
flowchart TD
    A[UObject]

    A --> B[UBlueprintAsyncActionBase]
    B --> C[UCancellableAsyncAction]
    C --> D[UAbilityAsync]

    A --> E[UGameplayTask]
    E --> F[UAbilityTask]

    F --> G[PlayMontageAndWait]
    F --> H[WaitGameplayEvent]
    F --> I[WaitInputRelease]

    style B fill:#2563eb,color:#fff
    style F fill:#7e22ce,color:#fff
```

注意：

**UAbilityTask 并没有继承 UBlueprintAsyncActionBase。**

它继承的是：

```cpp
UGameplayTask
```

虽然蓝图表现形式类似，但拥有独立的任务管理机制。

---

## 14.2 AbilityTask 的典型实现

以等待技能事件为例。

```cpp
UAbilityTask_WaitGameplayEvent* Task =
    UAbilityTask_WaitGameplayEvent::WaitGameplayEvent(
        this,
        FGameplayTag::RequestGameplayTag(
            TEXT("Event.Combat.Hit")
        )
    );
```

绑定委托：

```cpp
Task->EventReceived.AddDynamic(
    this,
    &UMyGameplayAbility::OnHitEvent
);
```

激活任务：

```cpp
Task->ReadyForActivation();
```

注意这里调用的是：

```cpp
ReadyForActivation();
```

普通异步节点通常调用：

```cpp
Activate();
```

`UGameplayTask` 的 `ReadyForActivation()` 会进入任务系统的激活流程，处理任务状态和必要的调度。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/GameplayTasks/UGameplayTask?utm_source=chatgpt.com)

---

## 14.3 一个技能内部可以同时存在多个异步任务吗？

完全可以。

例如一个蓄力攻击技能。

```mermaid
flowchart TD
    A[ActivateAbility] --> B[播放蓄力动画]
    A --> C[等待按键释放]
    A --> D[等待蓄力达到3秒]
    A --> E[监听角色受到控制]

    C -->|玩家松开按键| F[释放蓄力攻击]
    D -->|达到最大蓄力| F
    E -->|受到控制| G[取消技能]

    F --> H[EndAbility]
    G --> H

    H --> I[结束剩余 AbilityTask]

    style A fill:#2563eb,color:#fff
    style F fill:#15803d,color:#fff
    style G fill:#b91c1c,color:#fff
```

同时存在的任务：

```cpp
UAbilityTask_PlayMontageAndWait

UAbilityTask_WaitInputRelease

UAbilityTask_WaitDelay

UAbilityTask_WaitGameplayTagAdded
```

这些任务可以同时等待不同条件。

当玩家松开按键时：

1. `WaitInputRelease` 触发。
2. 判断当前蓄力等级。
3. 播放攻击动画。
4. 结束不再需要的等待任务。
5. 技能最终结束。
6. 清理剩余 AbilityTask。

GAS 会在所属 GameplayAbility 结束时终止仍然关联的 AbilityTask。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/gameplay-ability-tasks-in-unreal-engine?utm_source=chatgpt.com)

---

## 14.4 UAbilityTask 和普通异步节点的区别

| 对比项 | UBlueprintAsyncActionBase | UAbilityTask |
|---|---|---|
| 所属体系 | 通用蓝图 | GAS |
| 父类 | UObject | UGameplayTask |
| 创建方式 | NewObject | 通常使用 NewAbilityTask |
| 激活方法 | Activate | ReadyForActivation |
| 结束方法 | SetReadyToDestroy | EndTask |
| 生命周期 | 自行管理或注册到 GameInstance | 关联 GameplayAbility |
| Tick 支持 | 需要额外实现 | 支持任务 Tick |
| 技能结束自动清理 | 默认不支持 | 支持 |
| 技能预测相关机制 | 自行实现 | 可以结合 GAS 预测体系 |
| 适用场景 | 资源加载、网络请求、UI | 技能执行流程 |

另外还有 `UAbilityAsync`，它适合在普通 Actor、UI 等蓝图中监听 GAS 相关变化，不受某一次 GameplayAbility 生命周期的直接约束。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/UAbilityAsync?lang=en-US\&utm_source=chatgpt.com)

例如：

- UI 监听角色血量变化。
- UI 监听技能冷却标签。
- 角色蓝图监听特定 GameplayEvent。
- Buff 面板监听 GameplayTag 数量变化。

这类长期监听任务需要格外注意解除绑定。

---

# 十五、商业项目中常见的异步问题

## 15.1 请求乱序返回

假设玩家快速切换三个角色。

| 时间 | 操作 |
|---|---|
| 0ms | 请求角色 A 的资源 |
| 20ms | 请求角色 B 的资源 |
| 40ms | 请求角色 C 的资源 |
| 100ms | 角色 C 加载完成 |
| 150ms | 角色 B 加载完成 |
| 200ms | 角色 A 加载完成 |

如果直接使用加载结果，最终可能错误显示角色 A。

```mermaid
sequenceDiagram
    participant P as 玩家
    participant M as 角色管理器
    participant L as 资源加载系统

    P->>M: 选择角色A
    M->>L: 请求A
    P->>M: 选择角色B
    M->>L: 请求B
    P->>M: 选择角色C
    M->>L: 请求C

    L-->>M: C加载完成
    M->>M: 显示角色C

    L-->>M: B加载完成
    M->>M: 忽略过期结果

    L-->>M: A加载完成
    M->>M: 忽略过期结果
```

常见解决方案是请求版本号。

```cpp
// 当前请求版本
uint64 CurrentRequestID = 0;
```

发起请求时：

```cpp
void UCharacterManager::LoadCharacter(
    TSoftObjectPtr<USkeletalMesh> Mesh)
{
    // 每次请求生成一个新的版本号
    const uint64 RequestID = ++CurrentRequestID;

    UAssetManager::GetStreamableManager()
        .RequestAsyncLoad(
            Mesh.ToSoftObjectPath(),

            FStreamableDelegate::CreateWeakLambda(
                this,

                [this, RequestID, Mesh]()
                {
                    // 检查是否仍然是最新请求
                    if (RequestID != CurrentRequestID)
                    {
                        return;
                    }

                    if (USkeletalMesh* LoadedMesh =
                        Mesh.Get())
                    {
                        ApplyCharacterMesh(LoadedMesh);
                    }
                }
            )
        );
}
```

实际项目中通常结合使用：

- 主动取消旧请求。
- 请求版本号校验。
- 对象有效性检查。
- 当前角色和技能状态校验。

---

## 15.2 技能结束后异步回调仍然执行

假设技能流程为：

```mermaid
flowchart TD
    A[释放技能] --> B[异步加载技能特效]
    B --> C[等待加载]

    D[角色受到攻击] --> E[技能被打断]
    E --> F[EndAbility]

    C --> G[特效加载完成]
    G --> H{技能是否仍然有效}

    H -->|有效| I[播放特效]
    H -->|无效| J[丢弃结果]

    F -.状态变化.-> H

    style I fill:#15803d,color:#fff
    style J fill:#b91c1c,color:#fff
```

如果使用普通异步代理对象，那么 `EndAbility()` 默认不会自动清理它。

可以在技能结束时显式取消。

```cpp
void UMyGameplayAbility::EndAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo,
    bool bReplicateEndAbility,
    bool bWasCancelled)
{
    // 取消当前异步任务
    if (IsValid(CurrentLoadTask))
    {
        CurrentLoadTask->Cancel();

        CurrentLoadTask = nullptr;
    }

    Super::EndAbility(
        Handle,
        ActorInfo,
        ActivationInfo,
        bReplicateEndAbility,
        bWasCancelled
    );
}
```

对于允许重复激活或并发激活的技能，还需要区分每次技能激活实例或激活序号，避免上一次技能的回调影响新技能。

---

## 15.3 异步任务永久不结束

例如一个等待事件节点：

```cpp
WaitGameplayEvent(
    Event_Combat_AttackEnd
);
```

如果动画被打断，导致对应的 AnimNotify 没有触发，那么任务可能一直等待。

常见解决方案：

- 监听动画正常完成。
- 监听动画被打断。
- 监听技能取消。
- 设置超时保护。
- 在对象销毁时解除委托。
- 将所有终止条件汇总到统一清理函数。

典型的异步任务状态机：

```mermaid
stateDiagram-v2
    state "已创建" as Created
    state "执行中" as Running
    state "成功" as Success
    state "失败" as Failure
    state "已取消" as Cancelled
    state "超时" as Timeout
    state "清理资源" as Cleanup

    [*] --> Created
    Created --> Running
    Created --> Cancelled

    Running --> Success
    Running --> Failure
    Running --> Cancelled
    Running --> Timeout

    Success --> Cleanup
    Failure --> Cleanup
    Cancelled --> Cleanup
    Timeout --> Cleanup

    Cleanup --> [*]
```

对于一次性任务，建议保证所有终止状态互斥，最终清理逻辑最多执行一次。

---

## 15.4 大量异步任务同时存在导致卡顿

假设一个大型战斗场景中，有 1000 个怪物，每个怪物正在等待 5 个异步任务。

就可能同时存在 5000 个任务。

需要根据实际实现分析成本：

- UObject 创建与 GC 成本。
- TimerManager 更新成本。
- LatentActionManager 更新成本。
- 动态委托广播成本。
- Tick 更新成本。
- 资源加载造成的 IO 压力。
- 大量任务在同一帧完成造成的主线程峰值。

优化方案：

| 问题 | 优化方式 |
|---|---|
| 大量重复加载同一资源 | 请求合并、资源缓存 |
| 大量对象独立 Tick | 集中批量更新 |
| 大量重复事件监听 | 在必要范围内注册 |
| 瞬间大量加载完成 | 分帧处理后续业务 |
| 大量动态委托调用 | 高频纯 C++ 路径优先原生委托 |
| 频繁创建临时任务 | 复用底层请求数据，减少无意义的对象创建 |
| 技能首次释放时加载 | 角色入场、战斗前预加载 |

对于鸣潮类高响应动作游戏，核心攻击动画、闪避动画、受击动画通常应该提前准备好。

如果每次按下攻击键后才开始加载攻击动画，即使使用异步加载，也会产生明显的操作响应延迟。

---

# 十六、为什么蓝图函数中通常不能使用异步节点？

这是另一个高频面试问题。

普通蓝图函数具有明确的调用和返回关系。

例如：

```cpp
int32 GetDamage()
{
    return 100;
}
```

调用方期望立即获取函数结果。

```cpp
int32 Damage = GetDamage();

ApplyDamage(Damage);
```

如果允许函数内部随意暂停：

```cpp
int32 GetDamage()
{
    Delay(3.0f);

    return 100;
}
```

那么调用方将面临：

- 当前函数什么时候返回？
- 调用者的执行栈如何保留？
- 返回值存放在哪里？
- C++ 调用蓝图函数时如何处理等待？

UE 的普通蓝图函数图采用同步调用和返回的语义，因此标准 Delay、常规异步代理节点通常不能直接放入普通函数图中。

| 蓝图环境 | 常规潜在动作与异步节点 |
|---|---|
| Event Graph 事件图 | 支持 |
| Custom Event 自定义事件 | 支持 |
| 普通 Function 函数图 | 通常不支持 |
| Construction Script 构造脚本 | 通常不支持 |
| Macro 宏 | 取决于宏所在环境和展开位置 |
| GameplayAbility 事件图 | 支持对应的任务节点 |

如果需要在函数中发起异步操作，可以使用普通 C++ 函数提交任务并传入回调，或者触发一个自定义事件，由事件图处理后续流程。

---

# 十七、异步节点和协程有什么区别？

结合你之前学习的协程，可以这样理解。

### 异步代理对象

```cpp
void StartSkill()
{
    LoadSkillAsync(OnLoaded);
}

void OnLoaded()
{
    PlayMontageAsync(OnMontageFinished);
}

void OnMontageFinished()
{
    ApplyDamage();
}
```

### 协程形式

以下为概念示例：

```cpp
Coroutine StartSkill()
{
    co_await LoadSkillAsync();

    co_await PlayMontageAsync();

    ApplyDamage();
}
```

两者都可以实现跨帧的异步流程。

| 对比项 | 蓝图异步代理节点 | C++ 协程 |
|---|---|---|
| 状态保存 | UObject 成员变量等 | 协程帧 |
| 恢复执行 | 委托回调 | 协程恢复 |
| 生命周期 | UObject 引用与 GC | 协程句柄及框架管理 |
| 多次事件 | 多播委托比较自然 | 需要相应的异步抽象 |
| 蓝图支持 | 原生支持 | 通常需要额外封装 |
| 是否必须创建线程 | 否 | 否 |

而 UE 的 Latent Action 在概念上更接近保存执行位置后等待恢复的机制，但它和 C++20 原生协程仍有不同的实现方式。

---

# 十八、蓝图异步节点高频面试题

## 1. UE 蓝图异步节点的底层实现原理是什么？

**参考回答：**

常见自定义蓝图异步节点通过继承 `UBlueprintAsyncActionBase` 实现。

使用静态工厂函数创建异步代理对象，并通过 `BlueprintAssignable` 动态多播委托声明回调出口。

蓝图编译器通过 `UK2Node_AsyncAction` 和 `UK2Node_BaseAsyncTask` 将节点展开为工厂函数调用、委托绑定、Activate 调用等逻辑。

异步任务完成后通过 Broadcast 触发蓝图后续逻辑，最后调用 SetReadyToDestroy 解除注册。

---

## 2. 为什么需要 Activate？

因为工厂函数执行期间，蓝图还没有绑定代理对象的回调委托。

如果在工厂函数中直接广播结果，可能导致回调丢失。

Activate 会在标准蓝图节点完成委托绑定之后调用，因此适合作为真正的任务启动入口。

---

## 3. 为什么异步节点使用动态多播委托？

因为动态委托支持 UE 反射系统，多播委托支持蓝图事件绑定。

通过 `BlueprintAssignable` 可以让蓝图异步节点生成对应的执行出口，并利用委托参数传递异步结果。

---

## 4. 异步节点一定运行在子线程吗？

不一定。

异步表示任务发起和结果返回在执行流程上分离，可以通过定时器、事件监听、逐帧更新、IO 请求或者工作线程实现。

例如 Delay 和 WaitGameplayEvent 都不需要为每次调用创建一个子线程。

---

## 5. 如何防止异步节点被 GC 回收？

常见方式包括：

- RegisterWithGameInstance。
- 由其他 UObject 使用 UPROPERTY 强引用。
- 特殊情况下使用 AddToRoot。

任务完成后，需要解除相应的强引用。

---

## 6. SetReadyToDestroy 是否立即销毁对象？

不会。

它主要解除异步对象在 GameInstance 中的注册。

只有当对象不再被其他有效强引用持有时，才可能在后续 GC 中被回收。

---

## 7. 为什么 Delay 在等待期间重复调用没有效果？

因为普通 Delay 会通过 `CallbackTarget + UUID` 查找已经存在的延迟任务。

如果该任务尚未完成，就忽略重复调用。

Retriggerable Delay 则会重置已有任务的剩余时间。

---

## 8. 同一个异步节点连续执行十次，会创建几个对象？

对于每次工厂函数都执行 `NewObject` 的普通异步节点，通常会创建十个独立代理对象。

每个对象拥有独立的任务状态、输入参数和回调委托。

但具体实现可以增加请求合并或去重机制。普通 Delay 则有自己基于 UUID 的重复调用处理方式。

---

## 9. 为什么不能直接在子线程中 Broadcast 蓝图委托？

因为动态委托广播可能进入蓝图虚拟机，并访问 Actor、组件、UI 等游戏线程对象。

通常需要使用：

```cpp
AsyncTask(
    ENamedThreads::GameThread,
    []()
    {
        // 广播蓝图委托
    }
);
```

将结果提交回游戏线程，检查对象和业务状态后再执行。

---

## 10. 异步任务的调用者被销毁后，任务是否会自动结束？

不一定。

如果异步任务注册到了 GameInstance，那么调用者销毁后，异步代理对象仍然可能继续存活。

弱绑定可以防止调用已失效的对象，但不能自动终止所有底层任务。

因此需要结合 EndPlay、技能取消、World 清理等机制主动结束任务。

---

## 11. UAbilityTask 和 UBlueprintAsyncActionBase 有什么区别？

前者属于 GAS 的技能任务体系，关联具体 GameplayAbility，可以由技能统一管理，并在技能结束时清理。

后者属于通用异步代理机制，适用于网络请求、资源加载、UI 等场景，生命周期需要开发者自行设计。

---

## 12. C++ 中直接调用蓝图异步节点的工厂函数，是否会自动调用 Activate？

**不会自动调用。**

例如：

```cpp
UAsyncWaitAction* Task =
    UAsyncWaitAction::AsyncWait(this, 3.0f);
```

这仅仅创建了任务对象。

还需要：

```cpp
Task->OnSuccess.AddDynamic(
    this,
    &AMyCharacter::OnWaitSuccess
);

Task->Activate();
```

蓝图中的自动调用来自节点的编译展开逻辑。

普通 C++ 调用不会经过 `UK2Node_AsyncAction::ExpandNode` 所属的蓝图编译流程。

同理，AbilityTask 在 C++ 中通常需要手动调用：

```cpp
Task->ReadyForActivation();
```

---

## 13. 如何防止异步请求返回顺序错乱？

常见方法包括：

- 唯一请求 ID。
- 请求版本号。
- 取消过期请求。
- 比较当前角色、技能和目标状态。
- 对回调进行有效性校验。

对于支持技能重复激活的战斗系统，还要区分不同激活实例。

---

## 14. 异步节点如何实现多个回调？

定义多个动态多播委托：

```cpp
UPROPERTY(BlueprintAssignable)
FAsyncResult OnSuccess;

UPROPERTY(BlueprintAssignable)
FAsyncResult OnFailure;

UPROPERTY(BlueprintAssignable)
FAsyncResult OnProgress;
```

在不同条件下分别广播。

```cpp
OnProgress.Broadcast(Result);

OnSuccess.Broadcast(Result);

OnFailure.Broadcast(Result);
```

对于一次性任务，成功、失败、取消等终止事件需要进行互斥控制，避免重复完成。

---

## 15. 蓝图异步节点为什么可能出现内存泄漏？

常见原因：

- RegisterWithGameInstance 后没有解除注册。
- 无限等待一个永远不会触发的事件。
- 长期持有资源加载句柄。
- 循环定时器没有清理。
- 长期监听委托没有解除。
- 调用者通过 UPROPERTY 一直持有已完成的任务。
- 切换关卡后底层任务失效，但代理对象仍注册在 GameInstance。

解决方案是建立统一的完成和取消流程，并确保任务具有明确的生命周期。

---

# 十九、核心总结

整个 UE 蓝图异步节点体系，可以用下面这张图进行概括。

```mermaid
flowchart TD
    A[蓝图异步节点]

    A --> B[编辑器编译阶段]
    A --> C[游戏运行阶段]

    B --> D[UK2Node AsyncAction]
    D --> E[UK2Node BaseAsyncTask]
    E --> F[ExpandNode 展开节点]
    F --> G[生成函数调用与委托绑定]

    C --> H[静态工厂函数]
    H --> I[NewObject 创建代理对象]
    I --> J[RegisterWithGameInstance]
    J --> K[绑定动态多播委托]
    K --> L[Activate]

    L --> M[定时器]
    L --> N[资源加载系统]
    L --> O[事件监听]
    L --> P[工作线程]

    M --> Q[任务结果处理]
    N --> Q
    O --> Q
    P --> Q

    Q --> R[游戏线程 Broadcast]
    R --> S[执行蓝图后续逻辑]
    S --> T[清理句柄与委托]
    T --> U[SetReadyToDestroy]
    U --> V[后续 GC 回收]

    style A fill:#2563eb,color:#fff
    style F fill:#7e22ce,color:#fff
    style L fill:#0369a1,color:#fff
    style R fill:#15803d,color:#fff
    style U fill:#b45309,color:#fff
```

对于 UE5 中高级游戏客户端开发岗位，建议优先掌握以下知识点。

| 优先级 | 知识点 |
|---|---|
| ★★★★★ | UBlueprintAsyncActionBase 的实现原理 |
| ★★★★★ | 工厂函数与 Activate 的调用顺序 |
| ★★★★★ | 动态多播委托如何形成蓝图执行出口 |
| ★★★★★ | RegisterWithGameInstance 与 GC |
| ★★★★★ | 异步任务的取消及生命周期管理 |
| ★★★★★ | 异步和多线程的区别 |
| ★★★★★ | Delay 与 LatentActionManager 的实现 |
| ★★★★★ | AbilityTask 与普通异步节点的区别 |
| ★★★★☆ | UK2Node_BaseAsyncTask::ExpandNode |
| ★★★★☆ | 异步资源加载与请求乱序处理 |
| ★★★★☆ | 工作线程与游戏线程之间的结果传递 |

**最核心的一句话：UE 的通用蓝图异步节点通过 UObject 代理对象保存任务状态，通过蓝图编译器自动完成委托绑定和任务激活，通过动态多播委托返回结果，并通过明确的引用管理控制任务生命周期。**
