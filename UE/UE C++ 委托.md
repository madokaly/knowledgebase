# UE5 C++ 委托（Delegate）详解

委托是 UE5 Gameplay 开发中非常重要的基础机制，也是 **UE 游戏客户端开发面试的高频知识点**。

在动作游戏中，角色受伤、技能释放、属性变化、动画结束、异步加载完成、UI 刷新等功能，都会大量使用委托。

本文以类似《鸣潮》的动作游戏开发为背景，从基础语法讲到源码实现、内存安全、GAS、网络同步以及实际项目中的使用规范。

---

# 一、什么是委托？

## 1.1 委托的定义

**委托（Delegate）是一种类型安全的函数回调机制，可以保存一个或多个函数，在需要的时候调用这些函数。**

可以先将它理解为一个能够保存函数的变量。

普通变量保存数据。

```cpp
int32 Damage = 100;
```

指针变量保存地址。

```cpp
AActor* TargetActor;
```

委托变量保存可调用对象及其绑定信息。

```cpp
FOnHealthChanged OnHealthChanged;
```

当角色血量发生变化时，调用委托，就可以通知所有监听血量变化的对象。

UE 的委托相较于普通 C++ 函数指针，还提供了成员函数绑定、对象生命周期检查、多播、反射、蓝图交互等功能。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/delegates-and-lambda-functions-in-unreal-engine?utm_source=chatgpt.com)

---

## 1.2 为什么需要委托？

假设现在开发一个角色受伤系统。

当角色受到伤害时，需要执行以下操作。

- 更新角色血量。
- 刷新 UI 血条。
- 播放受击音效。
- 显示伤害数字。
- 触发低血量特效。
- 更新 Boss AI 仇恨值。
- 触发相关被动技能。

### 不使用委托

```cpp
void AMyCharacter::TakeDamageInternal(float Damage)
{
    Health -= Damage;

    // 更新血条
    HealthWidget->UpdateHealth(Health);

    // 播放音效
    AudioComponent->PlayHitSound();

    // 显示伤害数字
    DamageWidget->ShowDamage(Damage);

    // 更新特效
    EffectComponent->UpdateLowHealthEffect(Health);

    // 更新AI仇恨
    AIComponent->UpdateThreat(Damage);

    // 触发被动技能
    SkillComponent->CheckPassiveSkill();
}
```

这种写法存在明显的问题。

```mermaid
flowchart TD
    A["角色 Character"] --> B["血条 UI"]
    A --> C["音效系统"]
    A --> D["伤害数字"]
    A --> E["特效系统"]
    A --> F["AI 系统"]
    A --> G["技能系统"]

    style A fill:#b45309,color:#fff
```

角色需要知道其他所有系统的存在。

每增加一个系统，都可能需要修改角色的受伤代码。

这就产生了**高耦合（High Coupling）**。

### 使用委托

```cpp
void AMyCharacter::TakeDamageInternal(float Damage)
{
    const float OldHealth = Health;

    Health = FMath::Max(Health - Damage, 0.0f);

    // 广播血量变化
    OnHealthChanged.Broadcast(OldHealth, Health);
}
```

其他系统自行注册监听函数。

```mermaid
flowchart TD
    A["角色受到伤害"] --> B["修改 Health"]
    B --> C["OnHealthChanged 委托"]
    C --> D["UI 刷新血条"]
    C --> E["音效系统"]
    C --> F["低血量特效"]
    C --> G["被动技能系统"]

    style C fill:#087f5b,color:#fff
    style A fill:#2563eb,color:#fff
```

此时角色只需要负责修改血量，并通知其他系统血量发生了变化。

至于有哪些系统监听、监听后执行什么操作，角色不需要关心。

实际项目中，伤害数字、仇恨等依赖伤害来源和伤害类型的逻辑，通常会另外定义 `OnDamageReceived` 事件，避免把所有行为都塞进血量变化事件。

这就是委托最重要的作用。

**降低模块之间的耦合，实现事件驱动（Event-Driven）和观察者模式（Observer Pattern）。**

---

# 二、委托的基本工作原理

委托的使用主要分为五个步骤。

| 步骤 | 英文 | 作用 |
|---|---|---|
| 1 | Declare | 声明委托类型 |
| 2 | Define | 定义委托变量 |
| 3 | Bind / Add | 绑定回调函数 |
| 4 | Execute / Broadcast | 执行委托 |
| 5 | Unbind / Remove | 解除绑定 |

例如：

```cpp
// 1. 声明委托类型
DECLARE_DELEGATE_OneParam(FOnDamage, float);

// 2. 定义委托变量
FOnDamage OnDamage;

// 3. 绑定函数
OnDamage.BindUObject(this, &AMyCharacter::HandleDamage);

// 4. 执行委托
OnDamage.ExecuteIfBound(100.0f);

// 5. 解除绑定
OnDamage.Unbind();
```

对应的回调函数：

```cpp
void AMyCharacter::HandleDamage(float Damage)
{
    UE_LOG(LogTemp, Warning,
        TEXT("受到伤害：%f"), Damage);
}
```

最终执行结果：

```text
受到伤害：100.000000
```

### 内存中的概念示意图

```mermaid
flowchart LR
    A["OnDamage 委托实例"] --> B["绑定信息"]
    B --> C["目标对象 this"]
    B --> D["成员函数 HandleDamage"]
    B --> E["可选附加参数"]
    C --> F["AMyCharacter 实例"]
    D --> G["函数实现"]

    style A fill:#2563eb,color:#fff
    style B fill:#087f5b,color:#fff
```

当调用 `ExecuteIfBound(100)` 时，委托会检查绑定是否可以安全执行，然后调用对应对象上的成员函数。

---

# 三、UE5 委托的分类（重点）

UE5 中最常用的是以下四种委托，以及一种特殊的事件形式。

| 委托类型 | 英文 | 绑定数量 | 返回值 | 蓝图支持 | 使用频率 |
|---|---|---:|---|---|---|
| 普通单播委托 | Single-cast Delegate | 1 | 支持 | 不直接支持 | ★★★★★ |
| 普通多播委托 | Multicast Delegate | 多个 | 不支持 | 不直接支持 | ★★★★★ |
| 动态单播委托 | Dynamic Delegate | 1 | 支持 | 支持反射交互 | ★★★★ |
| 动态多播委托 | Dynamic Multicast Delegate | 多个 | 不支持 | 支持 | ★★★★★ |
| 事件 | Event | 多个 | 不支持 | 通常用于 C++ | ★★★ |

实际上，可以通过两个维度理解委托。

```mermaid
flowchart TD
    A["Delegate 委托"] --> B["原生委托 Native"]
    A --> C["动态委托 Dynamic"]

    B --> D["原生单播"]
    B --> E["原生多播"]

    C --> F["动态单播"]
    C --> G["动态多播"]

    D --> H["单个回调，可返回结果"]
    E --> I["多个监听者"]
    F --> J["反射回调，可返回结果"]
    G --> K["蓝图事件分发器"]

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
```

第一个维度决定能绑定多少个函数。

第二个维度决定是否使用 UE 反射系统。

| 关键字 | 含义 |
|---|---|
| `DELEGATE` | 委托 |
| `MULTICAST` | 多播，允许绑定多个函数 |
| `DYNAMIC` | 动态，支持反射和序列化 |
| `RetVal` | 存在返回值 |
| `OneParam` | 一个参数 |
| `TwoParams` | 两个参数 |
| `ThreeParams` | 三个参数 |

---

# 四、普通单播委托（Single-cast Delegate）

## 4.1 基本概念

单播委托只能绑定一个回调函数。

再次绑定时，会替换之前绑定的函数。

```mermaid
flowchart LR
    A["技能系统"] --> B["OnSkillFinished"]
    B --> C["HandleSkillFinished"]

    style B fill:#2563eb,color:#fff
```

常见用途：

- 技能释放完成回调。
- 异步资源加载完成回调。
- AI 寻路完成回调。
- 自定义伤害计算。
- 一次任务的结果通知。

---

## 4.2 声明单播委托

### 无参数、无返回值

```cpp
DECLARE_DELEGATE(FOnSkillFinished);
```

对应函数签名：

```cpp
void Function();
```

### 一个参数

```cpp
DECLARE_DELEGATE_OneParam(
    FOnDamage,
    float
);
```

对应函数签名：

```cpp
void Function(float Damage);
```

### 两个参数

```cpp
DECLARE_DELEGATE_TwoParams(
    FOnHealthChanged,
    float,
    float
);
```

对应函数签名：

```cpp
void Function(float OldHealth, float NewHealth);
```

### 三个参数

```cpp
DECLARE_DELEGATE_ThreeParams(
    FOnHit,
    AActor*,
    float,
    FVector
);
```

对应函数签名：

```cpp
void Function(
    AActor* Target,
    float Damage,
    FVector HitLocation
);
```

### 存在返回值

```cpp
DECLARE_DELEGATE_RetVal_OneParam(
    bool,
    FCanUseSkill,
    int32
);
```

对应函数签名：

```cpp
bool Function(int32 SkillID);
```

注意，带返回值的声明中，返回值类型位于委托类型名称之前。

---

## 4.3 完整示例：技能结束回调

### MyCharacter.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "MyCharacter.generated.h"

// 声明委托类型
// 参数为技能ID
DECLARE_DELEGATE_OneParam(FOnSkillFinished, int32);

UCLASS()
class AMyCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    // 定义委托实例
    FOnSkillFinished OnSkillFinished;

    // 技能结束
    void FinishSkill(int32 SkillID);

    // 回调函数
    void HandleSkillFinished(int32 SkillID);

protected:

    virtual void BeginPlay() override;

    virtual void EndPlay(
        const EEndPlayReason::Type EndPlayReason
    ) override;
};
```

### MyCharacter.cpp

```cpp
#include "MyCharacter.h"

void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    // 将当前对象的成员函数绑定到委托
    OnSkillFinished.BindUObject(
        this,
        &AMyCharacter::HandleSkillFinished
    );
}

void AMyCharacter::FinishSkill(int32 SkillID)
{
    // 如果存在有效绑定，则执行回调
    OnSkillFinished.ExecuteIfBound(SkillID);
}

void AMyCharacter::HandleSkillFinished(int32 SkillID)
{
    UE_LOG(
        LogTemp,
        Warning,
        TEXT("技能 %d 释放结束"),
        SkillID
    );
}

void AMyCharacter::EndPlay(
    const EEndPlayReason::Type EndPlayReason)
{
    // 解除绑定
    OnSkillFinished.Unbind();

    Super::EndPlay(EndPlayReason);
}
```

调用：

```cpp
FinishSkill(1001);
```

执行过程：

```mermaid
sequenceDiagram
    participant C as Character
    participant D as OnSkillFinished
    participant F as 回调函数

    C->>D: BindUObject()
    Note over D: 保存对象和成员函数绑定信息
    C->>D: ExecuteIfBound(1001)
    D->>D: 检查绑定是否有效
    D->>F: HandleSkillFinished(1001)
    F-->>C: 技能结束处理完成
    C->>D: Unbind()
```

这里为了方便理解，让角色绑定了自己的函数。实际项目中更常见的是技能组件持有委托，角色或其他系统进行绑定。

---

## 4.4 Execute、ExecuteIfBound、IsBound 的区别

| 方法 | 作用 |
|---|---|
| `IsBound()` | 判断当前是否存在可执行的绑定 |
| `Execute()` | 直接执行委托，调用方负责确保绑定有效 |
| `ExecuteIfBound()` | 检查绑定有效后执行，常用于无返回值委托 |
| `Unbind()` | 清除单播委托绑定 |

### 不推荐直接执行

```cpp
OnSkillFinished.Execute(1001);
```

如果委托未绑定或绑定已经失效，可能触发断言甚至崩溃。

### 推荐写法

```cpp
if (OnSkillFinished.IsBound())
{
    OnSkillFinished.Execute(1001);
}
```

也可以简写：

```cpp
OnSkillFinished.ExecuteIfBound(1001);
```

对于有返回值的委托，需要自己处理未绑定时的默认返回值。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/delegates-and-lambda-functions-in-unreal-engine?utm_source=chatgpt.com)

```cpp
if (CanUseSkillDelegate.IsBound())
{
    return CanUseSkillDelegate.Execute(SkillID);
}

// 未绑定任何技能判断逻辑时，默认禁止释放
return false;
```

---

## 4.5 带返回值的委托实战

假设不同角色使用不同的伤害计算公式。

声明：

```cpp
DECLARE_DELEGATE_RetVal_TwoParams(
    float,
    FCalculateDamage,
    float,
    float
);
```

定义委托：

```cpp
FCalculateDamage CalculateDamageDelegate;
```

定义伤害公式：

```cpp
float AMyCharacter::CalculatePhysicalDamage(
    float Attack,
    float Defense)
{
    return FMath::Max(Attack - Defense, 0.0f);
}
```

绑定：

```cpp
CalculateDamageDelegate.BindUObject(
    this,
    &AMyCharacter::CalculatePhysicalDamage
);
```

执行：

```cpp
float FinalDamage = 0.0f;

if (CalculateDamageDelegate.IsBound())
{
    FinalDamage =
        CalculateDamageDelegate.Execute(300.0f, 100.0f);
}
```

最终结果：

```text
FinalDamage = 200
```

之后可以根据角色类型替换计算公式，实现不同的伤害策略。

---

# 五、普通多播委托（Multicast Delegate）

**这是纯 C++ Gameplay 事件系统中最常用的委托之一。**

## 5.1 基本概念

多播委托可以同时绑定多个函数。

一次 `Broadcast()` 可以通知所有有效监听者。

```mermaid
flowchart LR
    A["血量变化"] --> B["多播委托"]
    B --> C["更新血条"]
    B --> D["更新角色状态"]
    B --> E["播放低血量特效"]
    B --> F["触发被动技能"]

    style B fill:#087f5b,color:#fff
```

常见使用场景：

- 角色血量变化。
- 角色死亡。
- 装备变化。
- 游戏状态变化。
- 技能释放通知。
- 属性更新。
- 背包数据变化。

---

## 5.2 声明多播委托

```cpp
// 无参数
DECLARE_MULTICAST_DELEGATE(FOnDeath);

// 一个参数
DECLARE_MULTICAST_DELEGATE_OneParam(
    FOnDamage,
    float
);

// 两个参数
DECLARE_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float,
    float
);
```

定义委托变量：

```cpp
FOnDeath OnDeath;

FOnDamage OnDamage;

FOnHealthChanged OnHealthChanged;
```

---

## 5.3 绑定多个回调函数

```cpp
// UI系统监听
OnHealthChanged.AddUObject(
    HealthWidget,
    &UHealthWidget::UpdateHealth
);

// 音效系统监听
OnHealthChanged.AddUObject(
    AudioComponent,
    &UMyAudioComponent::HandleHealthChanged
);

// 技能系统监听
OnHealthChanged.AddUObject(
    SkillComponent,
    &USkillComponent::HandleHealthChanged
);
```

广播：

```cpp
OnHealthChanged.Broadcast(100.0f, 60.0f);
```

执行结果可能为：

```text
UI系统：血量更新为60
技能系统：检查低血量被动
音效系统：检查低血量提示音
```

注意，多播委托**不保证按照绑定顺序执行**，即使没有监听者也可以安全调用 `Broadcast()`。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/multicast-delegates-in-unreal-engine?utm_source=chatgpt.com)

---

## 5.4 多播委托常用方法

| 方法 | 作用 |
|---|---|
| `AddUObject()` | 添加 UObject 成员函数 |
| `AddRaw()` | 添加普通 C++ 对象成员函数 |
| `AddSP()` | 添加共享指针管理的对象成员函数 |
| `AddStatic()` | 添加静态函数或全局函数 |
| `AddLambda()` | 添加 Lambda 表达式 |
| `AddWeakLambda()` | 添加带 UObject 生命周期检查的 Lambda |
| `Add()` | 添加已经构造好的兼容委托 |
| `Broadcast()` | 广播事件 |
| `Remove()` | 根据句柄移除指定绑定 |
| `RemoveAll()` | 移除与指定对象关联的绑定 |
| `Clear()` | 清除全部绑定 |
| `IsBound()` | 检查是否存在绑定 |

---

## 5.5 为什么多播委托没有返回值？

假设存在以下三个回调函数。

```cpp
bool CheckSkillA()
{
    return true;
}

bool CheckSkillB()
{
    return false;
}

bool CheckSkillC()
{
    return true;
}
```

如果多播委托同时调用三个函数，那么最终应该返回什么？

- 第一个函数的结果？
- 最后一个函数的结果？
- 所有结果进行逻辑与？
- 所有结果进行逻辑或？

不同业务需要不同的组合方式，而且多播委托本身也不保证执行顺序。

因此 UE 的多播委托不支持返回值。

实际开发中的建议：

| 需求 | 推荐方案 |
|---|---|
| 判断技能能否释放 | 普通函数、接口、单播委托 |
| 计算最终伤害 | 普通函数、策略类、单播委托 |
| 通知技能已经释放 | 多播委托 |
| 通知角色已经死亡 | 多播委托 |
| 多个条件共同决定是否允许释放 | 显式遍历条件集合并汇总结果 |

**需要结果时明确计算规则，通知事件发生时使用多播委托。**

---

# 六、FDelegateHandle 委托句柄（重点）

## 6.1 什么是 FDelegateHandle？

`FDelegateHandle` 是一个用于标识特定委托绑定的句柄。

可以理解为一次注册操作对应的身份标识。

```cpp
FDelegateHandle HealthChangedHandle;
```

绑定时保存句柄：

```cpp
HealthChangedHandle =
    Character->OnHealthChanged.AddUObject(
        this,
        &UHealthWidget::UpdateHealth
    );
```

解除绑定：

```cpp
Character->OnHealthChanged.Remove(
    HealthChangedHandle
);

HealthChangedHandle.Reset();
```

### 概念示意图

```mermaid
flowchart TD
    A["OnHealthChanged"] --> B["监听列表"]

    B --> C["Handle 101<br/>血条刷新"]
    B --> D["Handle 102<br/>音效播放"]
    B --> E["Handle 103<br/>被动技能"]

    F["Remove 102"] -.-> D

    style D fill:#b91c1c,color:#fff
    style B fill:#2563eb,color:#fff
```

删除句柄 102 对应的绑定后，其他监听者仍然正常工作。

---

## 6.2 Remove、RemoveAll、Clear 的区别

```cpp
// 删除指定的一次绑定
OnHealthChanged.Remove(HealthChangedHandle);
```

```cpp
// 删除当前委托中关联到this的所有绑定
OnHealthChanged.RemoveAll(this);
```

```cpp
// 删除所有监听者
OnHealthChanged.Clear();
```

| 方法 | 删除范围 | 推荐使用场景 |
|---|---|---|
| `Remove(Handle)` | 指定的一次绑定 | 精确解绑，优先推荐 |
| `RemoveAll(this)` | 当前委托中与该对象关联的绑定 | 对象整体结束监听 |
| `Clear()` | 所有绑定 | 发布者整体清理 |

需要特别注意：

```cpp
OnHealthChanged.AddLambda([this]()
{
    // ...
});
```

如果是普通 `AddLambda`，仅仅捕获了 `this`，委托系统通常无法识别该 Lambda 与 `this` 的对象关联。

因此：

```cpp
OnHealthChanged.RemoveAll(this);
```

不能可靠地清除这种普通 Lambda 绑定，应当保存句柄进行移除。

---

## 6.3 Handle.IsValid() 的常见误区

```cpp
if (HealthChangedHandle.IsValid())
{
    // ...
}
```

`IsValid()` 只能说明句柄持有一个有效标识，无法保证对应绑定现在仍然存在。

例如：

```cpp
FDelegateHandle Handle =
    OnHealthChanged.AddUObject(
        this,
        &UMyComponent::HandleHealthChanged
    );

// 清空全部绑定
OnHealthChanged.Clear();

// Handle本身仍然可能返回true
bool bValid = Handle.IsValid();
```

因为委托清空绑定时，不会自动修改外部保存的句柄副本。Epic 的 API 文档也明确区分了句柄有效性和实际绑定状态。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FDelegateHandle?utm_source=chatgpt.com)

推荐在主动移除后重置句柄：

```cpp
OnHealthChanged.Remove(Handle);

Handle.Reset();
```

单独调用 `Reset()` 也不会移除实际绑定。

---

# 七、动态委托（Dynamic Delegate）

## 7.1 什么是动态委托？

动态委托是支持 UE 反射系统（Reflection）的委托。

它具有以下特点：

- 支持按函数名称查找回调。
- 支持序列化。
- 可以与蓝图系统交互。
- 通常绑定 UObject 的 `UFUNCTION` 函数。
- 调用开销通常高于原生委托。

动态委托的核心价值在于反射系统和蓝图交互。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/dynamic-delegates-in-unreal-engine?utm_source=chatgpt.com)

注意，普通委托同样可以在运行时绑定、解绑函数，所以这里的 Dynamic 主要指反射能力。

---

## 7.2 声明动态单播委托

```cpp
DECLARE_DYNAMIC_DELEGATE_OneParam(
    FOnSkillFinished,
    int32,
    SkillID
);
```

与普通委托对比：

```cpp
// 普通委托
DECLARE_DELEGATE_OneParam(
    FOnSkillFinishedNative,
    int32
);
```

```cpp
// 动态委托
DECLARE_DYNAMIC_DELEGATE_OneParam(
    FOnSkillFinishedDynamic,
    int32,
    SkillID
);
```

动态委托需要额外提供参数名称，以便 UE 反射系统生成对应的函数参数信息。

---

## 7.3 使用动态单播委托

声明变量：

```cpp
FOnSkillFinished OnSkillFinished;
```

声明回调函数：

```cpp
UFUNCTION()
void HandleSkillFinished(int32 SkillID);
```

绑定：

```cpp
OnSkillFinished.BindDynamic(
    this,
    &AMyCharacter::HandleSkillFinished
);
```

执行：

```cpp
OnSkillFinished.ExecuteIfBound(1001);
```

解绑：

```cpp
OnSkillFinished.Unbind();
```

---

## 7.4 为什么动态委托必须使用 UFUNCTION？

普通原生委托可以通过 C++ 成员函数指针完成调用。

动态委托需要通过 UE 的反射系统找到对应函数。

当函数使用 `UFUNCTION()` 标记时，UHT（Unreal Header Tool，虚幻头文件工具）会生成反射相关代码，使对应的函数能够被反射系统查找和调用。

```mermaid
flowchart TD
    A["BindDynamic"] --> B["记录目标对象"]
    A --> C["记录函数名称 FName"]
    B --> D["执行动态委托"]
    C --> D
    D --> E["反射系统查找 UFunction"]
    E --> F["ProcessEvent"]
    F --> G["执行 C++ 或蓝图函数"]

    style E fill:#9333ea,color:#fff
    style F fill:#2563eb,color:#fff
```

如果忘记添加 `UFUNCTION()`：

```cpp
// 错误示例
void HandleSkillFinished(int32 SkillID);
```

即使成员函数指针的类型检查能够通过，也可能在运行时出现绑定失败、Ensure 或回调不执行。

正确写法：

```cpp
UFUNCTION()
void HandleSkillFinished(int32 SkillID);
```

---

# 八、动态多播委托（Dynamic Multicast Delegate）

**这是连接 C++ 和蓝图最常用的事件机制之一。**

蓝图中的 Event Dispatcher（事件分发器）与动态多播委托密切对应。

## 8.1 声明动态多播委托

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float, OldHealth,
    float, NewHealth
);
```

在类中定义：

```cpp
UPROPERTY(BlueprintAssignable, Category = "Combat")
FOnHealthChanged OnHealthChanged;
```

此时蓝图就可以绑定该事件。

---

## 8.2 完整示例：角色血量变化

### HealthComponent.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "HealthComponent.generated.h"

// 定义动态多播委托
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float, OldHealth,
    float, NewHealth
);

// 定义死亡事件
DECLARE_DYNAMIC_MULTICAST_DELEGATE(FOnCharacterDeath);

UCLASS(ClassGroup=(Combat),
    meta=(BlueprintSpawnableComponent))
class UHealthComponent : public UActorComponent
{
    GENERATED_BODY()

public:

    // 蓝图可以监听血量变化
    UPROPERTY(BlueprintAssignable, Category="Combat")
    FOnHealthChanged OnHealthChanged;

    // 蓝图可以监听死亡事件
    UPROPERTY(BlueprintAssignable, Category="Combat")
    FOnCharacterDeath OnDeath;

    // 受到伤害
    UFUNCTION(BlueprintCallable, Category="Combat")
    void ReceiveDamage(float Damage);

    UFUNCTION(BlueprintPure, Category="Combat")
    float GetHealth() const
    {
        return Health;
    }

private:

    float Health = 100.0f;

    float MaxHealth = 100.0f;
};
```

### HealthComponent.cpp

```cpp
#include "HealthComponent.h"

void UHealthComponent::ReceiveDamage(float Damage)
{
    // 已死亡或者伤害无效
    if (Health <= 0.0f || Damage <= 0.0f)
    {
        return;
    }

    // 记录旧血量
    const float OldHealth = Health;

    // 修改血量
    Health = FMath::Clamp(
        Health - Damage,
        0.0f,
        MaxHealth
    );

    const float NewHealth = Health;

    // 通知所有监听者
    OnHealthChanged.Broadcast(
        OldHealth,
        NewHealth
    );

    // 判断是否进入死亡状态
    if (OldHealth > 0.0f && NewHealth <= 0.0f)
    {
        OnDeath.Broadcast();
    }
}
```

这里使用的是本地教学示例。多人游戏还需要增加服务器权威判断和属性复制，复杂战斗系统也需要处理回调中再次修改血量的情况。

---

## 8.3 C++ 绑定动态多播委托

回调函数声明：

```cpp
UFUNCTION()
void HandleHealthChanged(
    float OldHealth,
    float NewHealth
);
```

绑定：

```cpp
HealthComponent->OnHealthChanged.AddDynamic(
    this,
    &UMyHealthWidget::HandleHealthChanged
);
```

回调函数实现：

```cpp
void UMyHealthWidget::HandleHealthChanged(
    float OldHealth,
    float NewHealth)
{
    UE_LOG(
        LogTemp,
        Warning,
        TEXT("血量变化：%.1f -> %.1f"),
        OldHealth,
        NewHealth
    );
}
```

解绑：

```cpp
HealthComponent->OnHealthChanged.RemoveDynamic(
    this,
    &UMyHealthWidget::HandleHealthChanged
);
```

---

## 8.4 蓝图如何绑定？

在蓝图中获取 `HealthComponent`，然后使用以下节点。

```mermaid
flowchart TD
    A["Event Construct"] --> B["获取角色"]
    B --> C["获取 HealthComponent"]
    C --> D["Bind Event to OnHealthChanged"]

    E["自定义事件 HandleHealthChanged"] -.绑定.-> D
    E --> F["NewHealth / MaxHealth"]
    F --> G["Set Percent 更新血条"]

    style D fill:#b45309,color:#fff
    style E fill:#b91c1c,color:#fff
    style G fill:#087f5b,color:#fff
```

常见蓝图节点的含义：

| 蓝图节点 | 作用 |
|---|---|
| Bind Event | 绑定事件 |
| Unbind Event | 解除指定绑定 |
| Unbind All Events | 清除相关事件绑定 |
| Assign | 创建并绑定事件 |
| Call | 调用事件分发器 |

### BlueprintAssignable 和 BlueprintCallable 的区别

```cpp
UPROPERTY(BlueprintAssignable)
FOnHealthChanged OnHealthChanged;
```

允许蓝图向委托注册事件。

```cpp
UPROPERTY(BlueprintAssignable, BlueprintCallable)
FOnHealthChanged OnHealthChanged;
```

还允许蓝图调用该多播委托。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-uproperties?utm_source=chatgpt.com)

实际战斗系统中，建议控制广播权限，通常只开放 `BlueprintAssignable`，由血量组件内部负责触发血量事件。

---

## 8.5 AddDynamic 和 AddUniqueDynamic 的区别

### AddDynamic

```cpp
OnHealthChanged.AddDynamic(
    this,
    &UMyWidget::UpdateHealth
);
```

添加一个绑定。

如果重复添加相同对象和函数，可能触发重复绑定检查，或者导致一次事件执行多次回调。

### AddUniqueDynamic

```cpp
OnHealthChanged.AddUniqueDynamic(
    this,
    &UMyWidget::UpdateHealth
);
```

只有相同对象与函数的绑定尚不存在时才会添加。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/Delegates/TBaseDynamicMulticastDelegate/__Internal_AddUn-/1?application_version=5.5\&utm_source=chatgpt.com)

对于可能反复初始化的 UI，推荐使用：

```cpp
HealthComponent->OnHealthChanged.AddUniqueDynamic(
    this,
    &UMyWidget::UpdateHealth
);
```

不过它只能避免同一个发布者上的重复绑定，角色切换时仍然需要解除旧角色上的绑定。

---

# 九、各种绑定方式详解（面试重点）

UE 提供了多种绑定方式，这是实际开发中最容易混淆的部分。

## 9.1 绑定方式汇总

| 单播 | 多播 | 绑定对象 | 生命周期检查 |
|---|---|---|---|
| `BindStatic` | `AddStatic` | 全局函数、静态函数 | 无对象需要检查 |
| `BindRaw` | `AddRaw` | 普通 C++ 对象 | 不检查 |
| `BindUObject` | `AddUObject` | UObject 派生对象 | 弱引用检查 |
| `BindSP` | `AddSP` | 共享指针管理的对象 | 弱引用检查 |
| `BindLambda` | `AddLambda` | Lambda 表达式 | 取决于捕获内容 |
| `BindWeakLambda` | `AddWeakLambda` | 关联 UObject 的 Lambda | 检查指定 UObject |
| `BindUFunction` | `AddUFunction` | 反射函数 | UObject 弱引用检查 |
| `BindDynamic` | `AddDynamic` | 动态委托的反射函数 | UObject 弱引用检查 |

---

## 9.2 BindStatic / AddStatic

绑定全局函数或者静态成员函数。

```cpp
void PrintDamage(float Damage)
{
    UE_LOG(
        LogTemp,
        Warning,
        TEXT("伤害：%f"),
        Damage
    );
}
```

绑定：

```cpp
OnDamage.BindStatic(&PrintDamage);
```

多播形式：

```cpp
OnDamageMulticast.AddStatic(&PrintDamage);
```

适合：

- 数学计算。
- 静态工具函数。
- 不依赖对象实例的回调。

由于静态函数没有 `this` 指针，因此不涉及目标对象被销毁的问题。

---

## 9.3 BindRaw / AddRaw

绑定普通 C++ 对象的成员函数。

```cpp
class FDamageManager
{
public:

    void HandleDamage(float Damage)
    {
        UE_LOG(
            LogTemp,
            Warning,
            TEXT("处理伤害：%f"),
            Damage
        );
    }
};
```

绑定：

```cpp
FDamageManager* Manager = new FDamageManager();

OnDamage.BindRaw(
    Manager,
    &FDamageManager::HandleDamage
);
```

### 危险情况

```cpp
delete Manager;

Manager = nullptr;

// 危险！委托内部保存的原始地址没有自动失效
OnDamage.ExecuteIfBound(100.0f);
```

此时可能访问已经释放的内存，产生悬空指针（Dangling Pointer）和未定义行为。

```mermaid
flowchart TD
    A["Delegate"] --> B["原始指针 0x1234"]
    B --> C["FDamageManager 实例"]
    D["delete Manager"] --> C
    C --> E["内存已释放"]
    B -.再次调用.-> E

    style E fill:#b91c1c,color:#fff
```

正确处理：

```cpp
OnDamage.Unbind();

delete Manager;

Manager = nullptr;
```

**BindRaw 不负责管理对象生命周期，ExecuteIfBound 也无法判断普通原始指针的内存是否已经释放。**

---

## 9.4 BindUObject / AddUObject

UE Gameplay 开发中最常用的绑定方式之一。

适用于：

- `AActor`
- `ACharacter`
- `UActorComponent`
- `UUserWidget`
- `UGameInstance`
- `UObject`
- `USubsystem`

```cpp
OnDamage.BindUObject(
    this,
    &AMyCharacter::HandleDamage
);
```

多播：

```cpp
OnDamageMulticast.AddUObject(
    this,
    &AMyCharacter::HandleDamage
);
```

其内部会保存目标 UObject 的弱引用。

可以简化理解为：

```cpp
TWeakObjectPtr<AMyCharacter> WeakObject;
```

执行时的逻辑类似：

```cpp
// 概念伪代码
if (WeakObject.IsValid())
{
    WeakObject->HandleDamage(Damage);
}
```

如果目标 UObject 已失效，使用安全执行路径时会跳过这个回调。

### BindUObject 会阻止 GC 吗？

不会。

```mermaid
flowchart TD
    A["委托"] -.弱引用.-> B["UObject"]
    C["有效 GC 强引用链"] --> B
    D["GC 垃圾回收"] --> E{"对象是否仍可达"}
    E -->|是| F["保留对象"]
    E -->|否| G["对象可被回收"]

    style A fill:#2563eb,color:#fff
    style G fill:#b91c1c,color:#fff
```

`BindUObject` 和 `AddUObject` 不会单独使目标对象保持 GC 可达状态。

如果希望对象一直存在，需要通过正确的 UObject 引用关系管理其生命周期，例如：

```cpp
UPROPERTY()
TObjectPtr<UMyObject> MyObject;
```

### BindUObject 需要 UFUNCTION 吗？

不需要。

```cpp
void HandleDamage(float Damage);
```

普通 C++ 成员函数即可，因为 `BindUObject` 使用原生 C++ 成员函数绑定。

---

## 9.5 BindSP / AddSP

SP 是 Shared Pointer（共享指针）的缩写。

用于由 `TSharedPtr` 或 `TSharedRef` 管理的普通 C++ 对象。

```cpp
class FDamageManager
    : public TSharedFromThis<FDamageManager>
{
public:

    void HandleDamage(float Damage)
    {
        // 处理伤害
    }
};
```

创建对象：

```cpp
TSharedPtr<FDamageManager> Manager =
    MakeShared<FDamageManager>();
```

绑定：

```cpp
OnDamage.BindSP(
    Manager.ToSharedRef(),
    &FDamageManager::HandleDamage
);
```

释放：

```cpp
Manager.Reset();
```

如果已经没有其他强引用，对象就会被销毁。

此时：

```cpp
OnDamage.ExecuteIfBound(100.0f);
```

会跳过失效对象。

原理是委托保存共享指针对应的弱引用，在执行时尝试获取有效的共享引用。

常用于：

- Slate UI。
- 编辑器工具。
- 普通 C++ 管理器。
- 使用 UE 智能指针管理的对象。

注意，UObject 使用自身的 GC 体系，通常不应该使用 `TSharedPtr` 管理 UObject 生命周期。

---

# 十、Lambda 委托详解（非常重要）

Lambda 表达式在 UE 的异步加载、定时器、Gameplay 事件中非常常见。

## 10.1 AddLambda 基本使用

```cpp
OnHealthChanged.AddLambda(
    [](float OldHealth, float NewHealth)
    {
        UE_LOG(
            LogTemp,
            Warning,
            TEXT("血量：%.1f -> %.1f"),
            OldHealth,
            NewHealth
        );
    }
);
```

不需要单独声明成员函数，直接在绑定位置编写回调逻辑。

---

## 10.2 Lambda 捕获方式

| 捕获方式 | 含义 |
|---|---|
| `[]` | 不捕获外部变量 |
| `[=]` | 默认按值捕获使用到的外部局部变量 |
| `[&]` | 默认按引用捕获使用到的外部局部变量 |
| `[this]` | 捕获当前对象指针 |
| `[Damage]` | 按值捕获 Damage |
| `[&Damage]` | 按引用捕获 Damage |
| `[this, Damage]` | 捕获当前对象指针以及 Damage 副本 |

---

## 10.3 捕获局部变量导致的崩溃

错误示例：

```cpp
void AMyCharacter::RegisterDelegate()
{
    int32 SkillID = 1001;

    OnDeath.AddLambda([&SkillID]()
    {
        UE_LOG(
            LogTemp,
            Warning,
            TEXT("技能ID：%d"),
            SkillID
        );
    });
}
```

当 `RegisterDelegate()` 执行完毕后，局部变量 `SkillID` 生命周期结束。

如果之后角色死亡，Lambda 仍然尝试通过引用读取 `SkillID`，就产生了悬空引用。

```mermaid
sequenceDiagram
    participant F as RegisterDelegate
    participant S as 局部变量 SkillID
    participant D as OnDeath

    F->>S: 创建 SkillID
    F->>D: 按引用捕获 SkillID
    F->>S: 函数结束，变量生命周期结束
    Note over D: 委托仍然存在
    D->>S: 尝试访问已经失效的引用
    Note over S: 未定义行为
```

正确写法：

```cpp
OnDeath.AddLambda([SkillID]()
{
    UE_LOG(
        LogTemp,
        Warning,
        TEXT("技能ID：%d"),
        SkillID
    );
});
```

通过值捕获保存一份独立副本。

---

## 10.4 捕获 this 导致的崩溃

这是 UE 项目中非常常见的委托崩溃原因。

```cpp
GlobalManager->OnGameEvent.AddLambda([this]()
{
    UpdateCharacterState();
});
```

假设：

1. 角色绑定全局事件。
2. 角色死亡并被销毁。
3. GlobalManager 仍然存在。
4. 全局事件再次广播。
5. Lambda 访问失效的 `this`。

```mermaid
flowchart TD
    A["GlobalManager 长生命周期"] --> B["普通 Lambda"]
    B --> C["捕获 this"]
    C --> D["Character"]
    E["角色销毁"] --> D
    B -.后续广播.-> F["访问失效对象"]

    style F fill:#b91c1c,color:#fff
```

`[this]` 捕获的是普通指针，不会自动获得 `BindUObject` 的生命周期保护。

---

## 10.5 推荐使用 AddWeakLambda

```cpp
GlobalManager->OnGameEvent.AddWeakLambda(
    this,
    [this]()
    {
        UpdateCharacterState();
    }
);
```

当作为第一个参数传入的 UObject 失效后，委托就不再执行该 Lambda。

概念上相当于：

```cpp
TWeakObjectPtr<AMyCharacter> WeakThis(this);

GlobalManager->OnGameEvent.AddLambda(
    [WeakThis]()
    {
        if (AMyCharacter* Character = WeakThis.Get())
        {
            Character->UpdateCharacterState();
        }
    }
);
```

### AddWeakLambda 能保护所有捕获对象吗？

不能。

```cpp
OnGameEvent.AddWeakLambda(
    this,
    [this, TargetActor]()
    {
        TargetActor->Destroy();
    }
);
```

这里只检查了 `this`，没有自动检查 `TargetActor`。

推荐写法：

```cpp
TWeakObjectPtr<AActor> WeakTarget(TargetActor);

OnGameEvent.AddWeakLambda(
    this,
    [this, WeakTarget]()
    {
        if (AActor* Target = WeakTarget.Get())
        {
            Target->Destroy();
        }
    }
);
```

**AddWeakLambda 只负责检查指定的 UObject，其他捕获变量仍然需要独立管理生命周期。**

---

# 十一、委托附加参数 Payload

Payload 可以理解为在绑定委托时，提前保存一些额外参数。

这是原生委托中非常实用的功能。

假设多个技能使用相同的回调函数，但是需要区分技能 ID。

声明委托：

```cpp
DECLARE_DELEGATE_OneParam(
    FOnSkillDamage,
    float
);
```

回调函数：

```cpp
void AMyCharacter::HandleSkillDamage(
    float Damage,
    int32 SkillID)
{
    UE_LOG(
        LogTemp,
        Warning,
        TEXT("技能%d造成%.1f伤害"),
        SkillID,
        Damage
    );
}
```

绑定：

```cpp
FOnSkillDamage OnSkillDamage;

OnSkillDamage.BindUObject(
    this,
    &AMyCharacter::HandleSkillDamage,
    1001
);
```

执行：

```cpp
OnSkillDamage.ExecuteIfBound(300.0f);
```

最终相当于：

```cpp
HandleSkillDamage(300.0f, 1001);
```

```mermaid
flowchart TD
    A["绑定阶段<br/>SkillID = 1001"] --> C["委托"]
    B["调用阶段<br/>Damage = 300"] --> C
    C --> D["HandleSkillDamage"]
    D --> E["Damage = 300"]
    D --> F["SkillID = 1001"]

    style C fill:#2563eb,color:#fff
```

参数顺序必须注意。

```cpp
void Function(
    执行时参数,
    绑定时附加参数
);
```

原生委托支持这种附加参数机制，动态委托不支持相同形式的 Payload。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/delegates-and-lambda-functions-in-unreal-engine?utm_source=chatgpt.com)

---

# 十二、Event 事件与 Multicast Delegate 的区别

## 12.1 普通多播委托的问题

假设角色公开了死亡委托。

```cpp
public:

    FOnDeath OnDeath;
```

那么外部对象可以绑定。

```cpp
Character->OnDeath.AddUObject(
    this,
    &UMyWidget::HandleDeath
);
```

也能够直接调用：

```cpp
Character->OnDeath.Broadcast();
```

甚至：

```cpp
Character->OnDeath.Clear();
```

这样就可能出现角色还活着，其他系统却主动发送了死亡通知的问题。

---

## 12.2 DECLARE_EVENT

UE 提供了 Event 形式的委托。

```cpp
class FCombatSystem
{
public:

    DECLARE_EVENT(
        FCombatSystem,
        FOnCombatFinished
    );

    FOnCombatFinished& OnCombatFinished()
    {
        return CombatFinishedEvent;
    }

    void FinishCombat()
    {
        CombatFinishedEvent.Broadcast();
    }

private:

    FOnCombatFinished CombatFinishedEvent;
};
```

Event 的设计目的，是允许外部注册回调，同时由事件所属类型控制事件触发。

不同 UE5 版本的宏实现和访问限制存在差异，不建议仅依赖宏名来保证严格的权限隔离。

在工程中，如果需要明确禁止外部广播，更可靠的写法是将委托设为私有，并且仅提供注册和注销接口。

```cpp
class FCombatSystem
{
public:

    DECLARE_MULTICAST_DELEGATE(FOnCombatFinished);

    FDelegateHandle RegisterListener(
        FOnCombatFinished::FDelegate Callback)
    {
        return CombatFinishedEvent.Add(
            MoveTemp(Callback)
        );
    }

    void UnregisterListener(FDelegateHandle Handle)
    {
        CombatFinishedEvent.Remove(Handle);
    }

    void FinishCombat()
    {
        CombatFinishedEvent.Broadcast();
    }

private:

    FOnCombatFinished CombatFinishedEvent;
};
```

这样可以明确控制事件的发布权限。

---

# 十三、UE5 委托底层源码原理（进阶重点）

下面从源码层面理解 UE 委托为什么能够绑定各种不同类型的函数。

不同 UE5 小版本的模板层次会有差异，下面的代码使用简化伪代码解释核心机制。

## 13.1 相关源码文件

主要位于：

```text
Engine/Source/Runtime/Core/Public/Delegates/
```

| 源码文件 | 主要作用 |
|---|---|
| `Delegate.h` | 委托公共入口 |
| `DelegateCombinations.h` | 各种委托声明宏 |
| `DelegateSignatureImpl.inl` | 委托模板、绑定与执行逻辑 |
| `DelegateBase.h` | 委托基础存储和访问机制 |
| `DelegateInstancesImpl.h` | 不同绑定方式的具体实现 |
| `IDelegateInstance.h` | 委托实例接口和句柄 |
| `MulticastDelegateBase.h` | 多播委托列表管理 |
| `UObject/ScriptDelegates.h` | 动态委托相关实现 |

---

## 13.2 DECLARE_DELEGATE 宏做了什么？

当我们编写：

```cpp
DECLARE_DELEGATE_OneParam(
    FOnDamage,
    float
);
```

可以近似理解为定义了一个模板类型别名。

```cpp
using FOnDamage = TDelegate<void(float)>;
```

带返回值：

```cpp
DECLARE_DELEGATE_RetVal_OneParam(
    bool,
    FCanUseSkill,
    int32
);
```

可以近似理解为：

```cpp
using FCanUseSkill = TDelegate<bool(int32)>;
```

多播委托：

```cpp
DECLARE_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float,
    float
);
```

近似为：

```cpp
using FOnHealthChanged =
    TMulticastDelegate<void(float, float)>;
```

因此，委托宏的一个重要作用就是方便生成具有指定函数签名的委托类型。

底层仍然大量使用：

- C++ 模板。
- 可变参数模板。
- 成员函数指针。
- 类型擦除。
- 多态。
- 弱引用。

---

## 13.3 单播委托底层数据结构

可以将单播委托简化为以下结构。

```cpp
// 教学伪代码
class FDelegate
{
private:

    // 保存具体的委托绑定实例
    IDelegateInstance* Instance;

public:

    bool IsBound() const
    {
        return Instance != nullptr
            && Instance->IsSafeToExecute();
    }

    void ExecuteIfBound(float Damage)
    {
        if (IsBound())
        {
            Instance->Execute(Damage);
        }
    }
};
```

真实 UE 使用专门的委托存储、分配和类型化接口，并非简单地用一个裸指针实现。

关键在于委托对外提供统一接口，内部可以保存不同类型的绑定实例。

```mermaid
flowchart TD
    A["TDelegate"] --> B["委托实例接口"]

    B --> C["Static 实例"]
    B --> D["Raw 实例"]
    B --> E["UObject 实例"]
    B --> F["SharedPtr 实例"]
    B --> G["Lambda 实例"]

    C --> H["函数指针"]
    D --> I["原始对象指针"]
    E --> J["UObject 弱引用"]
    F --> K["共享对象弱引用"]
    G --> L["可调用对象和捕获数据"]

    style A fill:#2563eb,color:#fff
    style B fill:#087f5b,color:#fff
```

这就是类型擦除（Type Erasure）的一种应用。

调用者只需要知道：

```cpp
void(float)
```

不需要知道目标对象的具体类型。

---

## 13.4 BindUObject 底层实现

当执行：

```cpp
OnDamage.BindUObject(
    this,
    &AMyCharacter::HandleDamage
);
```

UE 会创建对应的 UObject 成员函数委托实例。

相关核心类型：

```cpp
TBaseUObjectMethodDelegateInstance
```

简化实现：

```cpp
// 教学伪代码
template<typename UserClass>
class TUObjectDelegateInstance
{
private:

    // UObject弱引用
    TWeakObjectPtr<UserClass> UserObject;

    // 成员函数指针
    void (UserClass::*Method)(float);

public:

    bool IsSafeToExecute() const
    {
        return UserObject.IsValid();
    }

    void Execute(float Damage)
    {
        UserClass* Object = UserObject.Get();

        // 调用成员函数
        (Object->*Method)(Damage);
    }
};
```

这里最关键的是：

```cpp
(Object->*Method)(Damage);
```

这是 C++ 成员函数指针的调用语法。

例如：

```cpp
void (AMyCharacter::*FunctionPtr)(float);

FunctionPtr = &AMyCharacter::HandleDamage;

(Character->*FunctionPtr)(100.0f);
```

UE 委托在这个基础上增加了统一封装、对象有效性检查以及参数管理。

原生 UObject 委托实例中可以看到 `Execute`、`IsSafeToExecute` 等对应接口。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TBaseUObjectMeth-?application_version=5.8\&utm_source=chatgpt.com)

---

## 13.5 多播委托底层实现

多播委托可以理解为维护了一个监听列表（Invocation List）。

```cpp
// 教学伪代码
class FMulticastDelegate
{
private:

    TArray<FDelegate> InvocationList;

public:

    void Add(FDelegate Delegate)
    {
        InvocationList.Add(Delegate);
    }

    void Broadcast(float Damage)
    {
        for (FDelegate& Delegate : InvocationList)
        {
            Delegate.ExecuteIfBound(Damage);
        }
    }
};
```

真实 UE 的多播委托还需要处理：

- 广播过程中移除监听者。
- 已失效对象的跳过。
- 无效绑定清理。
- 委托列表压缩。
- 广播嵌套。
- 不同线程安全策略。

### 广播时为什么不能简单删除数组元素？

假设列表中存在三个监听者。

| 下标 | 监听者 |
|---|---|
| 0 | UI |
| 1 | Audio |
| 2 | Skill |

当前正在执行 UI 回调。

UI 回调内部删除了自己，此时后续元素的位置可能发生变化。

如果继续简单执行 `Index++`，就可能跳过某个监听者。

UE 的原生多播委托实现中，会使用监听列表的锁定计数、失效标记和适当时机的列表压缩等机制处理这类问题。

概念流程如下。

```mermaid
flowchart TD
    A["Broadcast"] --> B["进入监听列表遍历保护"]
    B --> C["获取一个监听者"]
    C --> D{"绑定是否有效"}
    D -->|是| E["执行回调"]
    D -->|否| F["跳过并记录清理需求"]
    E --> G{"还有监听者吗"}
    F --> G
    G -->|是| C
    G -->|否| H["结束遍历保护"]
    H --> I["按需清理无效绑定"]

    style A fill:#2563eb,color:#fff
    style I fill:#087f5b,color:#fff
```

这里的遍历保护不代表默认委托支持多线程并发操作。

---

## 13.6 动态委托底层实现

普通原生委托的绑定信息主要包括目标对象、成员函数指针或可调用对象。

动态委托底层使用了脚本委托结构，例如 `TScriptDelegate`。

其关键数据可以简化为：

```cpp
struct FScriptDelegate
{
    // 目标对象弱引用
    FWeakObjectPtr Object;

    // 函数名称
    FName FunctionName;
};
```

调用过程类似：

```cpp
// 教学伪代码
UObject* Target = Object.Get();

if (Target)
{
    UFunction* Function =
        Target->FindFunction(FunctionName);

    if (Function)
    {
        Target->ProcessEvent(
            Function,
            &Parameters
        );
    }
}
```

相关源码中的 `TScriptDelegate` 包含弱对象引用和函数名称，`ProcessDelegate` 用于调用指定名称的函数。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/UObject/TScriptDelegate?application_version=5.5\&utm_source=chatgpt.com)

### 原生委托与动态委托的执行路径对比

```mermaid
flowchart TD
    A["触发委托"] --> B["原生委托"]
    A --> C["动态委托"]

    B --> D["检查绑定实例"]
    D --> E["通过成员函数指针或可调用对象执行"]
    E --> F["目标函数"]

    C --> G["检查 UObject"]
    G --> H["根据 FName 获取 UFunction"]
    H --> I["构造和传递反射参数"]
    I --> J["ProcessEvent"]
    J --> F

    style B fill:#2563eb,color:#fff
    style C fill:#9333ea,color:#fff
    style F fill:#087f5b,color:#fff
```

这也是动态委托通常具有更高调用开销的原因。

---

# 十四、委托的性能分析

## 14.1 不同调用方式的性能

在其他条件相同、回调逻辑相对简单的情况下，可以进行以下定性比较。

| 调用方式 | 相对开销 | 主要原因 |
|---|---|---|
| 普通函数调用 | 很低 | 可能被编译器内联 |
| 函数指针 | 较低 | 间接调用 |
| 虚函数 | 较低 | 虚表间接调用 |
| 原生单播委托 | 较低至中等 | 绑定实例分派及有效性检查 |
| 原生多播委托 | 随监听者增加 | 遍历监听列表 |
| 动态单播委托 | 较高 | 反射调用 |
| 动态多播委托 | 通常更高 | 监听列表遍历和反射调用 |

具体性能受到编译优化、引擎版本、绑定方式、监听者数量和回调内容影响，不存在适用于所有项目的固定倍数。

---

## 14.2 时间复杂度

以常规原生委托实现为例。

| 操作 | 常见时间复杂度 |
|---|---|
| 单播执行 | O(1) |
| 多播添加 | 通常摊销 O(1)，清理或扩容时可能更高 |
| 多播广播 | O(N) |
| 多播 Remove | O(N) |
| 多播 RemoveAll | O(N) |
| 动态多播检查重复绑定 | 通常 O(N) |

其中 N 为监听列表长度，不包含各回调函数自身的执行成本。

特别注意，`FDelegateHandle` 提供精确标识，不代表移除操作一定是 O(1)。UE 官方文档明确标明原生多播 `Remove` 的性能为 O(N)。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/multicast-delegates-in-unreal-engine?utm_source=chatgpt.com)

---

## 14.3 动作游戏中的性能优化建议

假设场景中存在 500 个怪物，每个怪物每帧广播一次委托，每个委托绑定 5 个监听者，游戏运行在 60 FPS。

那么每秒回调次数为：

\[
500 \times 5 \times 60 = 150000
\]

每秒可能产生 15 万次回调。

如果使用动态委托，并且每个监听者还包含复杂的蓝图逻辑，就可能产生明显的 Game Thread 开销。

推荐根据事件频率选择方案。

| 使用场景 | 推荐方案 |
|---|---|
| 每帧移动计算 | 普通函数 |
| 骨骼逐关节计算 | 普通函数、批量计算 |
| 高频战斗数值计算 | 普通函数、原生委托 |
| 血量发生变化 | 原生多播委托 |
| 蓝图监听角色死亡 | 动态多播委托 |
| 装备变化 | 原生或动态多播委托 |
| 玩家打开背包 | 动态多播委托 |
| 异步加载完成 | 原生单播委托 |

优化原则：

- 避免没有数据变化时重复广播。
- 避免每帧重复绑定和解绑。
- 避免 Lambda 捕获大型数据副本。
- 高频事件优先考虑原生 C++ 路径。
- 使用 Unreal Insights 定位真正耗时的回调。

---

# 十五、委托与 UObject 生命周期（项目实战）

## 15.1 应该什么时候绑定和解绑？

| 对象类型 | 推荐绑定时机 | 推荐解绑时机 |
|---|---|---|
| Actor | BeginPlay | EndPlay |
| ActorComponent | BeginPlay | EndPlay |
| UserWidget | NativeConstruct | NativeDestruct |
| UserWidget 一次性内部初始化 | NativeOnInitialized | 按对应资源生命周期处理 |
| GameInstance | Init | Shutdown |
| Subsystem | Initialize | Deinitialize |
| GameplayAbility | ActivateAbility | EndAbility |
| AbilityTask | Activate | OnDestroy |

这些是常见配对，具体应以业务监听周期为准。

例如，UI 的 `Construct` 和 `Destruct` 都可能因控件反复加入或移出界面而执行多次，`OnInitialized` 在普通运行时实例中通常只执行一次。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/UMG/Blueprint/UUserWidget/Construct?application_version=5.5\&utm_source=chatgpt.com)

---

## 15.2 为什么不要随便在构造函数中绑定？

UE 的 UObject 构造函数也会参与 CDO（Class Default Object，类默认对象）的创建过程。

如果在构造函数中执行依赖运行时对象的绑定，可能出现：

- 目标对象尚未初始化。
- World 尚不可用。
- 错误地绑定到默认对象。
- 默认值复制或蓝图序列化带来非预期绑定。
- 后续初始化时重复绑定。

不过，在构造函数中给已经创建好的默认子组件绑定固定事件，在 UE 中也是常见写法。

例如：

```cpp
CollisionComponent =
    CreateDefaultSubobject<USphereComponent>(
        TEXT("Collision")
    );

CollisionComponent->OnComponentBeginOverlap.AddDynamic(
    this,
    &AMyActor::HandleBeginOverlap
);
```

这里需要区分默认子组件的固定关系和依赖运行时对象的业务监听。

---

## 15.3 AddUObject 有弱引用保护，为什么还需要解绑？

这是非常典型的面试问题。

原因是**对象生命周期与业务监听生命周期并不完全一致。**

例如：

1. 玩家打开背包。
2. 背包 UI 监听角色属性变化。
3. 玩家关闭背包。
4. UI 被缓存，尚未被 GC 回收。
5. 玩家继续战斗。
6. 隐藏的背包 UI 仍然不断刷新数据。

虽然不会出现悬空指针，但仍然会产生无效计算和错误业务行为。

另一个例子是角色切换。

```mermaid
flowchart TD
    A["玩家血条 UI"] --> B["角色 A 的血量委托"]
    A --> C["角色 B 的血量委托"]

    D["切换至角色 B"] --> C
    E["角色 A 受到伤害"] --> B
    B --> F["错误更新当前血条"]

    style F fill:#b91c1c,color:#fff
```

角色 A 仍然存活，所以弱引用检查完全正常，但它已经不应该影响当前 UI。

因此，主动解绑具有以下作用：

- 结束不再需要的业务监听。
- 避免重复绑定。
- 减少无效回调。
- 及时释放 Lambda 捕获的数据。
- 避免旧对象影响新对象的状态。

---

## 15.4 实战：正确处理角色切换与血条刷新

假设血量组件定义了原生多播委托。

```cpp
DECLARE_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChangedNative,
    float,
    float
);
```

UI 中保存当前监听对象及句柄。

```cpp
// 当前监听的血量组件
TWeakObjectPtr<UHealthComponent> ObservedHealth;

// 委托句柄
FDelegateHandle HealthHandle;
```

绑定逻辑：

```cpp
void UMyHealthWidget::ObserveHealth(
    UHealthComponent* NewHealthComponent)
{
    // 先解除旧角色的绑定
    StopObservingHealth();

    if (!IsValid(NewHealthComponent))
    {
        return;
    }

    ObservedHealth = NewHealthComponent;

    // 监听新角色
    HealthHandle =
        NewHealthComponent->OnHealthChangedNative.AddUObject(
            this,
            &UMyHealthWidget::HandleHealthChanged
        );

    // 主动刷新一次当前血量
    RefreshHealth(NewHealthComponent->GetHealth());
}
```

解绑逻辑：

```cpp
void UMyHealthWidget::StopObservingHealth()
{
    if (UHealthComponent* Health = ObservedHealth.Get())
    {
        if (HealthHandle.IsValid())
        {
            Health->OnHealthChangedNative.Remove(
                HealthHandle
            );
        }
    }

    HealthHandle.Reset();

    ObservedHealth.Reset();
}
```

UI 销毁：

```cpp
void UMyHealthWidget::NativeDestruct()
{
    StopObservingHealth();

    Super::NativeDestruct();
}
```

这里有一个非常重要的设计细节：

```cpp
RefreshHealth(NewHealthComponent->GetHealth());
```

为什么绑定以后还要主动刷新一次？

因为委托不会自动补发之前已经发生的事件。

假设角色当前血量为 35，UI 此时才创建，如果只注册委托，那么在下一次血量变化之前，UI 可能一直显示错误的初始值。

正确的模式是：

**读取当前状态完成初始化，再通过委托持续监听后续变化。**

在游戏线程内通常可以先完成绑定，随后立即读取当前值。

---

# 十六、委托与 GAS 的结合

GAS（Gameplay Ability System，游戏能力系统）内部大量使用委托。

例如：

| GAS 事件 | 作用 |
|---|---|
| `GetGameplayAttributeValueChangeDelegate` | 监听属性变化 |
| `OnAbilityEnded` | 监听技能结束 |
| `AbilityActivatedCallbacks` | 监听技能激活 |
| `RegisterGameplayTagEvent` | 监听标签计数变化 |
| `OnActiveGameplayEffectAddedDelegateToSelf` | 监听 GameplayEffect 添加 |
| `OnAnyGameplayEffectRemovedDelegate()` | 监听 GameplayEffect 移除 |

## 16.1 监听 GAS 血量变化

```cpp
FDelegateHandle HealthChangedHandle;
```

绑定：

```cpp
HealthChangedHandle =
    AbilitySystemComponent
    ->GetGameplayAttributeValueChangeDelegate(
        UMyAttributeSet::GetHealthAttribute()
    )
    .AddUObject(
        this,
        &UMyHealthWidget::OnHealthChanged
    );
```

回调：

```cpp
void UMyHealthWidget::OnHealthChanged(
    const FOnAttributeChangeData& Data)
{
    // 旧属性值
    const float OldHealth = Data.OldValue;

    // 新属性值
    const float NewHealth = Data.NewValue;

    UE_LOG(
        LogTemp,
        Warning,
        TEXT("Health：%.1f -> %.1f"),
        OldHealth,
        NewHealth
    );

    RefreshHealth(NewHealth);
}
```

解绑：

```cpp
if (IsValid(AbilitySystemComponent))
{
    AbilitySystemComponent
        ->GetGameplayAttributeValueChangeDelegate(
            UMyAttributeSet::GetHealthAttribute()
        )
        .Remove(HealthChangedHandle);
}

HealthChangedHandle.Reset();
```

`FOnAttributeChangeData` 是 GAS 属性变化回调使用的临时参数结构，其中包含属性、旧值、新值等信息。不要在回调结束后继续持有它的引用。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/UAbilitySystemComponent/GetGameplayAttri-?application_version=5.3\&utm_source=chatgpt.com)

### GAS 属性变化流程

```mermaid
flowchart TD
    A["技能命中目标"] --> B["应用 GameplayEffect"]
    B --> C["属性计算与修改"]
    C --> D["Health 数值发生变化"]
    D --> E["ASC 属性变化委托"]

    E --> F["更新血量 UI"]
    E --> G["更新低血量特效"]
    E --> H["通知相关业务系统"]

    style B fill:#9333ea,color:#fff
    style E fill:#2563eb,color:#fff
```

如果项目使用 GAS 管理血量，通常可以直接利用 ASC 已有的属性变化委托，减少重复维护相同事件的成本。

---

## 16.2 监听 GameplayTag 变化

例如监听角色是否进入眩晕状态。

```cpp
const FGameplayTag StunTag =
    FGameplayTag::RequestGameplayTag(
        FName("State.Stun")
    );

StunHandle =
    AbilitySystemComponent
    ->RegisterGameplayTagEvent(
        StunTag,
        EGameplayTagEventType::NewOrRemoved
    )
    .AddUObject(
        this,
        &AMyCharacter::OnStunTagChanged
    );
```

执行回调：

```cpp
void AMyCharacter::OnStunTagChanged(
    const FGameplayTag Tag,
    int32 NewCount)
{
    if (NewCount > 0)
    {
        // 进入眩晕
        EnterStunState();
    }
    else
    {
        // 解除眩晕
        ExitStunState();
    }
}
```

`NewOrRemoved` 主要关心标签从无到有、从有到无的变化。

如果需要监听每次计数变化，可以选择：

```cpp
EGameplayTagEventType::AnyCountChange
```

例如眩晕效果叠加。

| 标签计数变化 | NewOrRemoved | AnyCountChange |
|---|---|---|
| 0 → 1 | 触发 | 触发 |
| 1 → 2 | 不触发 | 触发 |
| 2 → 1 | 不触发 | 触发 |
| 1 → 0 | 触发 | 触发 |

---

# 十七、委托与网络同步

## 17.1 委托是否支持网络同步？

**委托的广播不会自动跨网络传播。**

假设服务器执行：

```cpp
OnHealthChanged.Broadcast(100.0f, 60.0f);
```

那么服务器当前进程中的对应委托监听者会收到通知。

客户端不会因此自动执行自己的委托回调。

即使声明的是：

```cpp
UPROPERTY(BlueprintAssignable)
FOnHealthChanged OnHealthChanged;
```

也不会自动产生网络同步。

注意区分以下概念：

| 技术 | 作用 |
|---|---|
| Multicast Delegate | 本地通知多个监听者 |
| NetMulticast RPC | 通过网络通知相关客户端执行函数 |
| Property Replication | 同步网络属性状态 |
| RepNotify / OnRep | 接收复制属性后的本地通知 |

---

## 17.2 正确做法：属性复制 + OnRep + 委托

### 声明复制属性

```cpp
UPROPERTY(ReplicatedUsing = OnRep_Health)
float Health = 100.0f;

UFUNCTION()
void OnRep_Health(float OldHealth);
```

### 注册属性复制

```cpp
#include "Net/UnrealNetwork.h"

void AMyCharacter::GetLifetimeReplicatedProps(
    TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);

    DOREPLIFETIME(AMyCharacter, Health);
}
```

同时确保 Actor 已开启复制。

```cpp
bReplicates = true;
```

### 服务器修改血量

```cpp
void AMyCharacter::ApplyDamageInternal(float Damage)
{
    if (!HasAuthority() || Damage <= 0.0f)
    {
        return;
    }

    const float OldHealth = Health;

    Health = FMath::Max(Health - Damage, 0.0f);

    if (OldHealth != Health)
    {
        // 服务器本地通知
        OnHealthChanged.Broadcast(OldHealth, Health);
    }
}
```

### 客户端收到复制属性

```cpp
void AMyCharacter::OnRep_Health(float OldHealth)
{
    // 客户端本地广播
    OnHealthChanged.Broadcast(OldHealth, Health);
}
```

完整流程：

```mermaid
sequenceDiagram
    participant S as 服务器
    participant N as 网络复制
    participant C as 客户端角色
    participant D as 客户端委托
    participant U as 客户端 UI

    S->>S: Health 100 → 60
    S->>S: 服务器本地广播
    S->>N: 复制 Health
    N->>C: 更新 Health = 60
    C->>C: OnRep_Health(100)
    C->>D: Broadcast(100, 60)
    D->>U: 更新血条
```

C++ 中直接修改服务器上的复制属性，通常不会自动调用服务器自身的 `OnRep`，因此需要显式处理服务器本地通知。客户端则通过 RepNotify 接收变化。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/replicate-actor-properties-in-unreal-engine?utm_source=chatgpt.com)

### 一个容易忽略的问题

如果服务器在两次网络更新之间连续扣血：

```text
100 → 90 → 80 → 70
```

客户端可能只观察到：

```text
100 → 70
```

因此，血量属性变化委托适合更新血条，但如果要求准确表现每一次命中、每一次伤害数字，就应额外设计对应的伤害事件传输机制。

---

# 十八、委托与多线程

## 18.1 委托会自动切换到游戏线程吗？

不会。

普通委托通常是同步执行的。

```cpp
OnDamage.Broadcast(100.0f);
```

在哪个线程调用 `Broadcast()`，对应回调通常就在该线程中执行。

如果在工作线程中广播：

```cpp
Async(EAsyncExecution::ThreadPool, [this]()
{
    OnDamage.Broadcast(100.0f);
});
```

那么监听函数也可能在工作线程中运行。

如果回调函数里访问：

```cpp
Character->SetActorLocation(...);

HealthWidget->UpdateHealth(...);

GetWorld()->SpawnActor(...);
```

就可能引发线程安全问题。

此外，普通委托默认策略本身也不提供通用的并发访问保护。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FDefaultDelegateUserPolicy?utm_source=chatgpt.com)

---

## 18.2 正确做法

工作线程完成纯数据计算，然后切换回游戏线程广播。

```cpp
#include "Async/Async.h"

void AMyCharacter::StartAsyncCalculation()
{
    // 在游戏线程创建弱引用
    TWeakObjectPtr<AMyCharacter> WeakThis(this);

    Async(EAsyncExecution::ThreadPool,
        [WeakThis]()
        {
            // 工作线程只进行纯数据计算
            const float Result = 100.0f * 2.0f;

            // 切换回游戏线程
            AsyncTask(
                ENamedThreads::GameThread,
                [WeakThis, Result]()
                {
                    // 在游戏线程检查对象有效性
                    if (AMyCharacter* Character =
                        WeakThis.Get())
                    {
                        Character->OnDamageMulticast
                            .Broadcast(Result);
                    }
                }
            );
        }
    );
}
```

```mermaid
sequenceDiagram
    participant G as Game Thread
    participant W as Worker Thread
    participant D as Delegate
    participant U as UI

    G->>W: 提交数据计算任务
    W->>W: 执行计算
    W->>G: AsyncTask 返回结果
    G->>G: 检查 UObject 有效性
    G->>D: Broadcast
    D->>U: 刷新 UI
```

还要注意，即使使用线程安全版本的委托，也只是解决委托自身相应的并发访问问题，回调函数内部的业务代码仍然需要独立保证线程安全。

---

# 十九、大型动作游戏中的委托架构设计

以一个动作游戏战斗系统为例，可以设计以下事件。

| 事件名称 | 参数 | 监听者 |
|---|---|---|
| `OnHealthChanged` | 旧血量、新血量 | 血条、低血量特效 |
| `OnDamageReceived` | 伤害上下文 | 伤害数字、音效、仇恨 |
| `OnDeath` | 死亡上下文 | AI、任务、掉落系统 |
| `OnSkillActivated` | 技能信息 | UI、特效 |
| `OnSkillEnded` | 技能信息、结束原因 | 连招、输入缓存 |
| `OnPerfectDodge` | 闪避上下文 | 时停、特效、被动技能 |
| `OnParrySuccess` | 弹反上下文 | 镜头、特效、反击系统 |
| `OnStaminaChanged` | 体力变化 | UI |
| `OnWeaponChanged` | 新武器 | 动画、技能、外观系统 |

### 推荐架构

```mermaid
flowchart TD
    A["战斗逻辑"] --> B["伤害结算"]
    A --> C["技能系统"]
    A --> D["角色状态"]

    B --> E["伤害事件"]
    C --> F["技能事件"]
    D --> G["状态变化事件"]

    E --> H["表现系统"]
    F --> H
    G --> H

    H --> I["UI"]
    H --> J["音效"]
    H --> K["特效"]
    H --> L["镜头"]

    style A fill:#2563eb,color:#fff
    style E fill:#087f5b,color:#fff
    style F fill:#087f5b,color:#fff
    style G fill:#087f5b,color:#fff
```

## 19.1 不要过度使用委托

假设一次攻击需要按照严格顺序执行：

1. 检查是否无敌。
2. 检查是否弹反。
3. 计算减伤。
4. 计算最终伤害。
5. 扣除血量。
6. 判断死亡。

不推荐把这些操作全部注册到一个多播委托中。

```cpp
OnAttack.AddUObject(this, &ThisClass::CheckInvincible);

OnAttack.AddUObject(this, &ThisClass::CheckParry);

OnAttack.AddUObject(this, &ThisClass::CalculateDamage);

OnAttack.AddUObject(this, &ThisClass::ApplyDamage);
```

因为多播委托不保证执行顺序，而且这些操作具有明确的逻辑依赖。

推荐由战斗流程显式控制。

```cpp
void UCombatComponent::ProcessHit(
    const FHitContext& Context)
{
    // 1. 无敌判定
    if (IsInvincible())
    {
        return;
    }

    // 2. 弹反判定
    if (TryParry(Context))
    {
        OnParrySuccess.Broadcast(Context);
        return;
    }

    // 3. 计算最终伤害
    const float Damage = CalculateDamage(Context);

    // 4. 修改战斗状态
    ApplyFinalDamage(Damage);

    // 5. 通知其他系统
    OnDamageReceived.Broadcast(Context, Damage);
}
```

核心逻辑通过显式函数调用保证执行顺序，结算完成后通过委托通知其他系统。

---

## 19.2 使用结构体传递复杂事件

假设一次伤害需要传递：

- 攻击者。
- 受击者。
- 技能 ID。
- 伤害值。
- 是否暴击。
- 命中位置。
- 命中方向。
- 伤害类型。

如果全部定义为委托参数，接口会非常臃肿。

推荐使用事件上下文结构体。

```cpp
USTRUCT(BlueprintType)
struct FCombatDamageContext
{
    GENERATED_BODY()

    // 攻击者
    UPROPERTY(BlueprintReadOnly)
    TObjectPtr<AActor> Attacker = nullptr;

    // 受击者
    UPROPERTY(BlueprintReadOnly)
    TObjectPtr<AActor> Target = nullptr;

    // 技能ID
    UPROPERTY(BlueprintReadOnly)
    int32 SkillID = 0;

    // 最终伤害
    UPROPERTY(BlueprintReadOnly)
    float FinalDamage = 0.0f;

    // 是否暴击
    UPROPERTY(BlueprintReadOnly)
    bool bCritical = false;

    // 命中位置
    UPROPERTY(BlueprintReadOnly)
    FVector HitLocation = FVector::ZeroVector;
};
```

声明委托：

```cpp
DECLARE_MULTICAST_DELEGATE_OneParam(
    FOnDamageReceived,
    const FCombatDamageContext&
);
```

广播：

```cpp
FCombatDamageContext Context;

Context.Attacker = Attacker;
Context.Target = Target;
Context.SkillID = 1001;
Context.FinalDamage = 350.0f;
Context.bCritical = true;

OnDamageReceived.Broadcast(Context);
```

好处：

- 减少委托参数数量。
- 后续扩展字段更加方便。
- 提高代码可读性。
- 通过常量引用减少额外复制。
- 方便多个系统共享同一次伤害信息。

注意不能直接把这个栈上结构体的引用保存到异步任务中使用，需要按实际生命周期复制必要数据。

---

# 二十、委托常见 Bug 汇总

| 问题 | 常见原因 | 解决方案 |
|---|---|---|
| 委托不执行 | 没有绑定 | 检查绑定流程 |
| 动态委托绑定失败 | 缺少 UFUNCTION | 添加 UFUNCTION |
| 一次事件执行多次 | 重复绑定 | 保存句柄或使用 AddUniqueDynamic |
| 委托执行崩溃 | BindRaw 对象已释放 | 正确解绑或使用弱引用 |
| Lambda 崩溃 | 捕获失效的 this | AddWeakLambda |
| Lambda 数据异常 | 引用捕获局部变量 | 按值捕获 |
| UI 关闭后仍刷新 | UI 仍存活并保持绑定 | 主动解绑 |
| 切换角色后血条错误 | 仍监听旧角色 | 切换前解除旧绑定 |
| 初始血量显示错误 | 错过之前的广播 | 绑定后读取当前状态 |
| 客户端收不到事件 | 委托没有网络复制 | OnRep 或 RPC |
| 回调顺序错误 | 依赖多播绑定顺序 | 显式控制执行流程 |
| 多线程崩溃 | 工作线程操作 UObject | 切回 Game Thread |
| 委托无限递归 | 回调再次触发同一事件 | 状态检查、重入保护或事件队列 |
| 解绑后仍然执行 | 移除了错误的委托实例 | 检查发布者与句柄 |
| RemoveAll 无效 | 普通 Lambda 仅捕获 this | 使用句柄精确解绑 |

---

# 二十一、高频面试题及答案

## 1. 什么是 UE 委托？有什么作用？★★★★★

委托是 UE 提供的类型安全函数回调机制。

它可以把一个或者多个函数绑定到委托实例上，在特定事件发生时执行对应函数。

主要作用包括：

- 降低模块耦合。
- 实现事件驱动。
- 实现观察者模式。
- 支持异步任务回调。
- 支持 C++ 与蓝图交互。

---

## 2. 单播委托和多播委托有什么区别？★★★★★

| 对比项 | 单播 | 多播 |
|---|---|---|
| 绑定数量 | 一个 | 多个 |
| 返回值 | 支持 | 不支持 |
| 绑定方法 | Bind | Add |
| 执行方法 | Execute | Broadcast |
| 解绑方法 | Unbind | Remove |
| 再次绑定 | 替换 | 添加 |

---

## 3. 普通委托和动态委托有什么区别？★★★★★

原生委托主要通过 C++ 成员函数指针、Lambda 等可调用对象完成调用。

动态委托依赖反射系统，保存目标 UObject 和函数名称，支持序列化以及蓝图交互，通常有更高的调用开销。

---

## 4. BindRaw、BindUObject、BindSP 有什么区别？★★★★★

- `BindRaw` 保存原始对象指针，需要开发者保证生命周期。
- `BindUObject` 保存 UObject 弱引用，适用于 UE GC 体系。
- `BindSP` 保存共享指针体系对应的弱引用，适用于共享指针管理的普通 C++ 对象。

---

## 5. BindUObject 会阻止 UObject 被 GC 吗？★★★★★

不会。

`BindUObject` 保存的是弱引用，不会单独建立使对象持续可达的 GC 强引用链。

---

## 6. 为什么 AddUObject 还需要主动解绑？★★★★★

弱引用能够避免失效对象被安全广播路径调用，但对象可能仍然存活，业务上却已经不应该继续监听。

例如隐藏 UI、对象池、角色切换、技能结束等情况。

主动解绑还能够减少无效回调及重复注册。

---

## 7. AddDynamic 为什么需要 UFUNCTION？★★★★★

动态委托通过反射系统查找目标函数。

`UFUNCTION()` 允许 UHT 生成对应的反射信息，使运行时能够找到 `UFunction` 并完成调用。

---

## 8. AddLambda 捕获 this 有什么风险？★★★★★

普通 Lambda 捕获的 `this` 是原始指针。

如果委托的生命周期超过目标对象，后续回调可能访问已经销毁的对象。

可以使用 `AddWeakLambda`、`TWeakObjectPtr` 或主动保存句柄解绑。

---

## 9. 多播委托是否保证执行顺序？★★★★★

不保证。

多播委托内部需要处理监听列表维护、移除及压缩等行为。

如果多个业务操作具有明确的前后依赖，应使用显式流程控制。

---

## 10. FDelegateHandle 有什么作用？★★★★

它用于标识某一次委托绑定。

可以通过 `Remove(Handle)` 精确删除指定监听者。

`Handle.IsValid()` 不代表实际绑定一定仍然存在，`Handle.Reset()` 也不会主动移除委托中的绑定。

---

## 11. 多播委托 Broadcast 前是否需要 IsBound？★★★★

不需要。

即使没有监听者，调用 `Broadcast()` 也是安全的。

如果构造事件参数的成本很高，可以先判断是否存在监听者，从而避免无意义的参数构造。

---

## 12. 委托是否支持跨线程调用？★★★★★

委托本身不会自动进行线程调度。

普通广播在哪个线程执行，回调通常就在该线程执行。

默认委托也不保证并发读写安全。

对于需要访问 Gameplay UObject 和 UI 的操作，一般应该切换到游戏线程执行。

---

## 13. 多播委托和 NetMulticast 有什么区别？★★★★★

多播委托是本地事件通知机制。

NetMulticast 是 UE 网络 RPC 机制，可以由服务器向相关客户端发送远程函数调用。

两者虽然都包含 Multicast，但处理的是不同层面的问题。

---

## 14. 委托和虚函数有什么区别？★★★★

| 对比项 | 虚函数 | 委托 |
|---|---|---|
| 实现机制 | 继承与虚表 | 函数绑定与调用 |
| 是否需要继承关系 | 需要对应的多态接口 | 通常不需要监听者之间存在继承关系 |
| 调用目标 | 对象的具体实现 | 运行时绑定的回调 |
| 是否支持多个监听者 | 单次虚调用对应一个实现 | 多播委托支持 |
| 常用场景 | 行为扩展 | 事件通知 |

例如：

- 不同怪物实现不同的 `Attack()`，适合虚函数。
- 怪物死亡后通知任务、掉落、UI 系统，适合委托。

---

## 15. 委托和 std::function 有什么区别？★★★★

| 功能 | std::function | UE Delegate |
|---|---|---|
| 类型安全回调 | 支持 | 支持 |
| Lambda | 支持 | 原生委托支持 |
| UObject 弱引用绑定 | 需要手动实现 | 内置支持 |
| 多播机制 | 需要自行封装 | 内置支持 |
| 蓝图交互 | 不直接支持 | 动态委托支持 |
| 反射序列化 | 不直接支持 | 动态委托支持 |
| 绑定句柄 | 需要自行封装 | 原生多播支持 |

UE 还提供了类似通用函数包装器的 `TFunction`、`TUniqueFunction` 和非拥有式的 `TFunctionRef`。

---

# 二十二、最后总结：实际开发应该怎么选？

## 委托选择流程

```mermaid
flowchart TD
    A["需要回调机制"] --> B{"是否需要多个监听者"}

    B -->|否| C{"是否需要蓝图反射交互"}
    B -->|是| D{"是否需要蓝图监听"}

    C -->|否| E["普通单播委托"]
    C -->|是| F["动态单播委托"]

    D -->|否| G["普通多播委托"]
    D -->|是| H["动态多播委托"]

    E --> I["异步加载、结果回调"]
    F --> J["蓝图传入回调"]
    G --> K["C++ 战斗事件"]
    H --> L["蓝图 UI、事件分发器"]

    style E fill:#2563eb,color:#fff
    style F fill:#9333ea,color:#fff
    style G fill:#087f5b,color:#fff
    style H fill:#b45309,color:#fff
```

## 最需要记住的代码

```cpp
// ==============================
// 1. 普通单播
// ==============================

DECLARE_DELEGATE_OneParam(FOnDamage, float);

FOnDamage OnDamage;

OnDamage.BindUObject(this, &ThisClass::HandleDamage);

OnDamage.ExecuteIfBound(100.0f);

OnDamage.Unbind();


// ==============================
// 2. 普通多播
// ==============================

DECLARE_MULTICAST_DELEGATE_OneParam(
    FOnHealthChanged,
    float
);

FOnHealthChanged OnHealthChanged;

FDelegateHandle Handle =
    OnHealthChanged.AddUObject(
        this,
        &ThisClass::HandleHealthChanged
    );

OnHealthChanged.Broadcast(100.0f);

OnHealthChanged.Remove(Handle);

Handle.Reset();


// ==============================
// 3. 动态单播
// ==============================

DECLARE_DYNAMIC_DELEGATE_OneParam(
    FOnSkillFinished,
    int32, SkillID
);

FOnSkillFinished OnSkillFinished;

OnSkillFinished.BindDynamic(
    this,
    &ThisClass::HandleSkillFinished
);

OnSkillFinished.ExecuteIfBound(1001);

OnSkillFinished.Unbind();


// ==============================
// 4. 动态多播
// ==============================

DECLARE_DYNAMIC_MULTICAST_DELEGATE(
    FOnCharacterDeath
);

// 在UCLASS中声明
UPROPERTY(BlueprintAssignable)
FOnCharacterDeath OnDeath;

// 在初始化函数中绑定
OnDeath.AddUniqueDynamic(
    this,
    &ThisClass::HandleDeath
);

OnDeath.Broadcast();

OnDeath.RemoveDynamic(
    this,
    &ThisClass::HandleDeath
);
```

以上为各类委托的语法速查片段，动态委托的回调需要声明为 `UFUNCTION()`，类型声明、成员变量和运行时代码应分别放到对应位置。示例没有在具体 UE 工程中编译验证。

对于中高级 UE5 游戏客户端岗位，建议优先掌握以下八个知识点。

| 优先级 | 知识点 |
|---|---|
| ★★★★★ | 四种委托的区别与使用场景 |
| ★★★★★ | BindUObject、BindRaw、BindSP 的生命周期区别 |
| ★★★★★ | Lambda 捕获与悬空指针 |
| ★★★★★ | FDelegateHandle 与主动解绑 |
| ★★★★★ | 动态委托、UFUNCTION 与反射原理 |
| ★★★★★ | 委托与 GC、Actor 生命周期的关系 |
| ★★★★★ | GAS 属性变化与 GameplayTag 事件 |
| ★★★★ | TDelegate、委托实例及多播监听列表底层实现 |

**委托真正的难点在于管理发布者与监听者的生命周期、事件执行时机、广播权限和模块之间的依赖关系。** 这些也是实际商业项目开发中最容易出现问题的地方。
