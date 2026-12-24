# UE5 定时器（Timer）详解

定时器是 UE5 游戏客户端开发中非常常用的功能，尤其是在**动作战斗系统、技能系统、AI、Buff 系统、对象池、UI 和网络同步**中。

例如，开发《鸣潮》这类动作游戏时，经常会遇到以下需求。

| 游戏需求 | 实现方式 |
|---|---|
| 技能释放后进入 5 秒冷却 | 单次定时器 |
| 角色中毒，每秒扣除 10 点生命值 | 循环定时器 |
| 怪物死亡后 10 秒刷新 | 单次定时器 |
| 角色受到攻击后无敌 0.5 秒 | 单次定时器 |
| Boss 每隔 3 秒进行一次决策 | 循环定时器 |
| 子弹生成后 5 秒自动回收 | 单次定时器 |
| 玩家停止攻击 2 秒后重置连招 | 重置定时器 |
| 延迟到下一次更新执行初始化 | NextTick 定时器 |

本文按照 **基础使用 → C++ 实现 → 蓝图使用 → 引擎源码原理 → 时间精度 → 性能优化 → 商业项目实践 → 高频面试题** 的顺序进行讲解。

另外，我制作了一个交互式定时器实验，可以调整 FPS、定时器间隔和游戏卡顿时间，观察定时器的实际回调次数。

**:chatgpt-content-reference{index="19"}[UE5-Timer-Lab.html](sandbox:/mnt/data/UE5-Timer-Lab.html)**

该实验是基于定时器调度原理的教学模拟，已验证 1785 组参数组合的计算结果，未在真实 UE 工程中运行。

---

# 一、UE5 定时器是什么

## 1.1 基本概念

Timer（定时器）用于在指定时间之后，自动调用某个函数，或者按照指定时间间隔重复调用某个函数。

例如，角色释放技能后，需要等待 5 秒才能再次释放。

如果使用 Tick 实现：

```cpp
// 技能剩余冷却时间
float CooldownTime = 0.f;

// 是否正在冷却
bool bIsCooldown = false;

void AMyCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    // 每帧判断是否处于冷却状态
    if (bIsCooldown)
    {
        // 减少剩余冷却时间
        CooldownTime -= DeltaTime;

        if (CooldownTime <= 0.f)
        {
            bIsCooldown = false;

            UE_LOG(LogTemp, Warning, TEXT("技能冷却结束"));
        }
    }
}
```

使用定时器实现：

```cpp
// 开启一个5秒后执行的定时器
GetWorldTimerManager().SetTimer(
    CooldownHandle,
    this,
    &AMyCharacter::OnCooldownFinished,
    5.f,
    false
);
```

```cpp
void AMyCharacter::OnCooldownFinished()
{
    bIsCooldown = false;

    UE_LOG(LogTemp, Warning, TEXT("技能冷却结束"));
}
```

定时器能够将时间管理交给引擎统一处理，业务代码只需要关心到期时执行什么逻辑。

## 1.2 定时器的本质

**UE5 的 Gameplay Timer 本质上是一个由游戏线程驱动、基于时间和委托的任务调度系统。**

具有以下特点：

- 由游戏线程（Game Thread）执行。
- 由 TimerManager 统一管理。
- 底层依赖每帧 Tick 推进时间。
- 不会为每个定时器创建线程。
- 支持暂停、恢复、取消、循环。
- 支持绑定成员函数、委托、Lambda 表达式。
- 使用堆结构管理活跃定时器。

官方文档明确说明 Gameplay Timer 当前并非线程安全，应当在游戏线程中操作。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/gameplay-timers-in-unreal-engine?utm_source=chatgpt.com)

---

# 二、定时器的核心组成

UE5 定时器主要涉及以下几个类和结构体。

| 类型 | 中文名称 | 作用 | 重要程度 |
|---|---|---|---|
| FTimerManager | 定时器管理器 | 管理、更新、调度所有定时器 | ★★★★★ |
| FTimerHandle | 定时器句柄 | 唯一标识和操作定时器 | ★★★★★ |
| FTimerDelegate | 定时器委托 | 保存定时器回调函数 | ★★★★★ |
| FTimerData | 定时器数据 | 保存间隔、到期时间、状态等信息 | ★★★★★ |
| FTimerUnifiedDelegate | 统一定时器委托 | 封装不同类型的回调 | ★★★★ |
| FTimerManagerTimerParameters | 定时器参数结构体 | 控制循环、首次延迟、每帧执行次数 | ★★★★ |

## 2.1 整体架构

```mermaid
flowchart TD
    A["游戏业务逻辑"] --> B["SetTimer 注册定时器"]
    B --> C["FTimerManager<br/>定时器管理器"]
    C --> D["FTimerHandle<br/>定时器句柄"]
    C --> E["FTimerData<br/>定时器数据"]
    E --> F["Rate<br/>执行间隔"]
    E --> G["ExpireTime<br/>到期时间"]
    E --> H["Status<br/>当前状态"]
    E --> I["Delegate<br/>回调委托"]
    I --> J["角色成员函数"]
    I --> K["Lambda 表达式"]
    I --> L["蓝图事件"]
```

可以这样理解：

- **FTimerManager** 负责管理和调度任务。
- **FTimerHandle** 负责定位任务。
- **FTimerData** 负责保存任务数据。
- **FTimerDelegate** 负责保存任务需要执行的函数。

---

# 三、FTimerManager（定时器管理器）

## 3.1 如何获取定时器管理器

### 方式一：在 Actor 中获取

最常用的方式。

```cpp
FTimerManager& TimerManager = GetWorldTimerManager();
```

### 方式二：通过 World 获取

适合 ActorComponent、具有有效 World 的 UObject 等。

```cpp
FTimerManager& TimerManager =
    GetWorld()->GetTimerManager();
```

### 方式三：通过 GameInstance 获取

```cpp
FTimerManager& TimerManager =
    GetGameInstance()->GetTimerManager();
```

UE 提供了 World 和 GameInstance 层面的定时器管理入口。实际使用时，World 的访问入口可能返回 GameInstance 持有的管理器，具体取决于 World 上下文及引擎实现。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/gameplay-timers-in-unreal-engine?utm_source=chatgpt.com)

### 使用建议

| 使用场景 | 推荐方式 |
|---|---|
| Character | GetWorldTimerManager() |
| Actor | GetWorldTimerManager() |
| ActorComponent | GetWorld()->GetTimerManager() |
| UObject | 获取有效 World 后使用 |
| 跨关卡业务 | GameInstance 或 GameInstanceSubsystem 管理业务状态 |
| GAS 技能 | AbilityTask 或 GameplayEffect，按需求补充 Timer |

注意，不能仅凭使用了 `GetGameInstance()->GetTimerManager()` 就认定回调一定能够跨关卡执行。还需要考虑绑定对象是否存活、World 是否切换以及业务状态是否保留。

---

## 3.2 常用 API 汇总

这是实际开发和面试中最需要掌握的部分。

| API | 中文含义 | 重要程度 |
|---|---|---|
| SetTimer | 创建或重置定时器 | ★★★★★ |
| ClearTimer | 清除指定定时器 | ★★★★★ |
| ClearAllTimersForObject | 清除绑定到指定对象的定时器 | ★★★★★ |
| PauseTimer | 暂停定时器 | ★★★★★ |
| UnPauseTimer | 恢复定时器 | ★★★★★ |
| IsTimerActive | 判断是否处于活动状态 | ★★★★★ |
| IsTimerPaused | 判断是否暂停 | ★★★★ |
| TimerExists | 判断定时器是否存在 | ★★★★★ |
| GetTimerRemaining | 获取剩余时间 | ★★★★★ |
| GetTimerElapsed | 获取当前周期已过去时间 | ★★★★ |
| GetTimerRate | 获取执行间隔 | ★★★★ |
| SetTimerForNextTick | 下一次定时器更新时执行 | ★★★★★ |
| IsTimerPending | 判断是否等待激活 | ★★★ |

---

# 四、SetTimer 详细讲解

## 4.1 函数原型

常用的成员函数绑定重载可以简化理解为：

```cpp
template<class UserClass>
void SetTimer(
    FTimerHandle& InOutHandle,
    UserClass* InObj,
    typename FTimerDelegate::TMethodPtr<UserClass> InTimerMethod,
    float InRate,
    bool InbLoop,
    float InFirstDelay = -1.f
);
```

### 参数详解

| 参数 | 中文解释 | 示例 |
|---|---|---|
| InOutHandle | 定时器句柄，引用传递 | SkillHandle |
| InObj | 回调函数所属对象 | this |
| InTimerMethod | 需要执行的成员函数 | &AMyCharacter::Attack |
| InRate | 执行间隔，单位秒 | 1.0f |
| InbLoop | 是否循环执行 | true |
| InFirstDelay | 首次执行前等待的时间 | 2.0f |

其中 `InFirstDelay` 是非常容易忽略的参数。

---

## 4.2 单次定时器

需求：3 秒后执行爆炸。

```cpp
// .h 文件
#include "TimerManager.h"

// 保存爆炸定时器句柄
FTimerHandle ExplosionHandle;

// 爆炸函数
void Explode();
```

```cpp
// .cpp 文件

void ABomb::BeginPlay()
{
    Super::BeginPlay();

    // 3秒后执行一次爆炸
    GetWorldTimerManager().SetTimer(
        ExplosionHandle,
        this,
        &ABomb::Explode,
        3.f,
        false
    );
}

void ABomb::Explode()
{
    UE_LOG(LogTemp, Warning, TEXT("炸弹爆炸"));

    // 执行范围伤害、特效、音效等逻辑

    Destroy();
}
```

执行过程：

| 游戏时间 | 状态 |
|---|---|
| 0 秒 | 创建定时器 |
| 1 秒 | 剩余约 2 秒 |
| 2 秒 | 剩余约 1 秒 |
| 3 秒附近 | 执行 Explode |
| 执行完成 | 自动移除定时器 |

单次定时器正常执行完毕后，不需要手动清除。

---

## 4.3 循环定时器

需求：角色中毒，每秒扣除 10 点生命值。

```cpp
FTimerHandle PoisonHandle;
```

```cpp
void AMyCharacter::StartPoison()
{
    GetWorldTimerManager().SetTimer(
        PoisonHandle,
        this,
        &AMyCharacter::ApplyPoisonDamage,
        1.f,   // 每隔1秒执行
        true   // 循环执行
    );
}

void AMyCharacter::ApplyPoisonDamage()
{
    Health -= 10.f;

    UE_LOG(
        LogTemp,
        Warning,
        TEXT("中毒伤害，当前生命值：%.2f"),
        Health
    );

    // 角色死亡后停止定时器
    if (Health <= 0.f)
    {
        GetWorldTimerManager().ClearTimer(PoisonHandle);
    }
}
```

假设初始生命值为 100。

| 时间 | 当前生命值 |
|---|---:|
| 0 秒 | 100 |
| 1 秒 | 90 |
| 2 秒 | 80 |
| 3 秒 | 70 |
| 4 秒 | 60 |
| 5 秒 | 50 |

这里为了突出定时器使用方式，省略了网络权限、伤害计算等逻辑。

---

## 4.4 首次执行延迟 InFirstDelay

```cpp
GetWorldTimerManager().SetTimer(
    AttackHandle,
    this,
    &AMyCharacter::Attack,
    2.f,
    true,
    5.f
);
```

含义为：

- 第一次等待 5 秒。
- 后续每隔 2 秒执行一次。

| 执行次数 | 理论执行时间 |
|---|---:|
| 第 1 次 | 5 秒 |
| 第 2 次 | 7 秒 |
| 第 3 次 | 9 秒 |
| 第 4 次 | 11 秒 |
| 第 5 次 | 13 秒 |

### 不同参数的区别

| InRate | InFirstDelay | 理论执行时间 |
|---:|---:|---|
| 2 秒 | -1 秒 | 2、4、6、8 秒 |
| 2 秒 | 1 秒 | 1、3、5、7 秒 |
| 2 秒 | 5 秒 | 5、7、9、11 秒 |
| 2 秒 | 0 秒 | 尽早调度首次回调，之后每 2 秒 |

当 `InFirstDelay < 0` 时，首次延迟使用 `InRate`。当 `InRate <= 0` 时，会清除该句柄对应的现有定时器。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/FTimerManager/SetTimer?utm_source=chatgpt.com)

### 常见错误

```cpp
// 错误理解：希望立即执行
GetWorldTimerManager().SetTimer(
    Handle,
    this,
    &AMyCharacter::Attack,
    0.f,
    false
);
```

上述代码不会创建一个立即执行的定时器。

如果希望立即执行一次，然后每隔 2 秒执行，可以这样写：

```cpp
// 立即执行一次
Attack();

// 后续每隔2秒执行
GetWorldTimerManager().SetTimer(
    AttackHandle,
    this,
    &AMyCharacter::Attack,
    2.f,
    true
);
```

`FirstDelay = 0` 也不等于当前调用栈内立即调用函数。

---

# 五、FTimerHandle（定时器句柄）

这是一个非常重要的面试知识点。

## 5.1 什么是句柄

```cpp
FTimerHandle TimerHandle;
```

FTimerHandle 是定时器的标识，用于查询和操作定时器。

实际的定时器数据保存在 FTimerManager 中。

```mermaid
flowchart LR
    A["FTimerHandle<br/>业务层持有"] --> B["Index<br/>数据索引"]
    A --> C["SerialNumber<br/>序列号"]
    B --> D["FTimerManager<br/>查找定时器"]
    C --> D
    D --> E["FTimerData<br/>实际定时器数据"]
```

从底层设计上，可以将其简化理解为：

```cpp
// 教学伪代码
struct FTimerHandle
{
    uint64 Handle;

    // 从Handle中提取索引
    int32 GetIndex() const;

    // 从Handle中提取序列号
    uint64 GetSerialNumber() const;
};
```

## 5.2 为什么需要序列号

假设定时器管理器中存在以下数据。

| Index | SerialNumber | 对应定时器 |
|---:|---:|---|
| 0 | 100 | 技能冷却 |
| 1 | 101 | 中毒伤害 |
| 2 | 102 | AI 检测 |

现在删除中毒定时器，然后创建一个新的回血定时器。

| Index | SerialNumber | 对应定时器 |
|---:|---:|---|
| 0 | 100 | 技能冷却 |
| 1 | 103 | 自动回血 |
| 2 | 102 | AI 检测 |

原来的中毒定时器句柄：

```cpp
Index = 1;
SerialNumber = 101;
```

新的回血定时器句柄：

```cpp
Index = 1;
SerialNumber = 103;
```

虽然两个定时器使用了相同的索引，但是序列号不同。

因此，旧句柄无法误操作新定时器。

**这种设计可以解决数组槽位复用导致的旧句柄失效问题。**

类似的设计也可以用于：

- 对象池句柄。
- ECS 实体 ID。
- 资源管理系统。
- 游戏对象管理器。
- 技能实例管理器。

---

## 5.3 FTimerHandle 是局部变量会怎么样

```cpp
void AMyCharacter::StartSkill()
{
    FTimerHandle LocalHandle;

    GetWorldTimerManager().SetTimer(
        LocalHandle,
        this,
        &AMyCharacter::OnSkillEnd,
        3.f,
        false
    );
}
```

当 `StartSkill()` 函数结束后，局部变量 `LocalHandle` 被销毁。

**定时器仍然会正常执行。**

原因是定时器数据由 TimerManager 持有，句柄仅仅用于定位数据。

但是，后续就很难通过原来的句柄操作该定时器。

### 推荐使用方式

| 场景 | 句柄存储方式 |
|---|---|
| 延迟执行一次，不需要取消 | 局部变量 |
| 技能冷却 | 成员变量 |
| 循环伤害 | 成员变量 |
| Buff 管理 | TMap |
| 多个不同技能冷却 | TMap |
| 批量管理定时器 | TArray 或 TMap |

---

## 5.4 IsValid 不等于定时器存在

这是实际开发中非常容易出现的 Bug。

```cpp
if (TimerHandle.IsValid())
{
    // 是否说明定时器仍然在运行？
}
```

答案是：**不能说明。**

`IsValid()` 只能说明这个句柄曾经被初始化且没有被显式失效。

单次定时器执行完成后，外部保存的句柄仍可能返回 true。官方 API 也特别说明了这一点。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Kismet/UKismetSystemLibrary/K2_IsValidTimerHandle?application_version=5.5\&utm_source=chatgpt.com)

应该通过管理器查询。

```cpp
FTimerManager& TM = GetWorldTimerManager();

// 定时器是否存在
bool bExists = TM.TimerExists(TimerHandle);

// 定时器是否处于活动状态
bool bActive = TM.IsTimerActive(TimerHandle);

// 定时器是否暂停
bool bPaused = TM.IsTimerPaused(TimerHandle);
```

### 状态对比

| 定时器状态 | Handle.IsValid() | TimerExists | IsTimerActive | IsTimerPaused |
|---|---|---|---|---|
| 从未创建 | false | false | false | false |
| 正常计时 | true | true | true | false |
| 暂停中 | true | true | false | true |
| 单次执行结束，外部句柄未清理 | 可能为 true | false | false | false |
| 使用 ClearTimer 清除该句柄 | false | false | false | false |

---

## 5.5 重复使用同一个 Handle 会怎么样

```cpp
GetWorldTimerManager().SetTimer(
    Handle,
    this,
    &AMyCharacter::Attack,
    5.f,
    false
);
```

经过 2 秒后，再次调用：

```cpp
GetWorldTimerManager().SetTimer(
    Handle,
    this,
    &AMyCharacter::Attack,
    5.f,
    false
);
```

原来的定时器会被替换，重新开始计时。

| 时间 | 发生的事件 |
|---|---|
| 0 秒 | 创建定时器，预计第 5 秒执行 |
| 2 秒 | 使用相同 Handle 重置 |
| 5 秒 | 不执行 |
| 7 秒附近 | 执行 Attack |

这个特性非常适合实现：

- 连招超时重置。
- Buff 持续时间刷新。
- 玩家输入防抖。
- UI 自动隐藏。
- 受击状态刷新。

### 实战：连招重置

```cpp
FTimerHandle ComboResetHandle;

int32 ComboIndex = 0;
```

```cpp
void AMyCharacter::Attack()
{
    // 增加连招段数
    ComboIndex++;

    // 播放对应攻击动画
    PlayAttackMontage();

    // 每次攻击都重新计时
    GetWorldTimerManager().SetTimer(
        ComboResetHandle,
        this,
        &AMyCharacter::ResetCombo,
        2.f,
        false
    );
}

void AMyCharacter::ResetCombo()
{
    // 最后一次攻击结束一段时间后重置连招
    ComboIndex = 0;
}
```

假设玩家连续攻击：

| 时间 | 操作 | 连招段数 | 预计重置时间 |
|---|---|---:|---:|
| 0 秒 | 普攻 | 1 | 2 秒 |
| 0.5 秒 | 普攻 | 2 | 2.5 秒 |
| 1 秒 | 普攻 | 3 | 3 秒 |
| 1.5 秒 | 普攻 | 4 | 3.5 秒 |
| 3.5 秒附近 | 超时 | 0 | 无 |

---

# 六、定时器暂停、恢复、清除与查询

## 6.1 暂停定时器

```cpp
GetWorldTimerManager().PauseTimer(TimerHandle);
```

## 6.2 恢复定时器

```cpp
GetWorldTimerManager().UnPauseTimer(TimerHandle);
```

假设创建一个 10 秒定时器。

| 游戏时间 | 操作 | 剩余时间 |
|---:|---|---:|
| 0 秒 | 创建 | 10 秒 |
| 3 秒 | 暂停 | 7 秒 |
| 5 秒 | 暂停中 | 7 秒 |
| 8 秒 | 恢复 | 7 秒 |
| 15 秒附近 | 执行回调 | 0 秒 |

暂停时，定时器保留剩余时间。恢复时，从原来的剩余时间继续执行。

## 6.3 清除定时器

```cpp
GetWorldTimerManager().ClearTimer(TimerHandle);
```

作用：

- 停止定时器后续执行。
- 将传入的句柄置为无效。
- 允许该句柄以后重新使用。

### 注意 Invalidate()

```cpp
TimerHandle.Invalidate();
```

这个操作只会让当前句柄失效。

**不会主动通知 TimerManager 删除对应定时器。**

所以不要使用 `Invalidate()` 代替 `ClearTimer()`。

---

## 6.4 清除对象绑定的所有定时器

```cpp
GetWorldTimerManager().ClearAllTimersForObject(this);
```

通常可以在 Actor 生命周期结束时调用。

```cpp
void AMyCharacter::EndPlay(
    const EEndPlayReason::Type EndPlayReason)
{
    // 清理绑定到当前角色的定时器
    GetWorldTimerManager().ClearAllTimersForObject(this);

    Super::EndPlay(EndPlayReason);
}
```

注意，这个函数清理的是能够识别为绑定到该对象的委托。

普通 Lambda 捕获 `this` 时，管理器通常无法通过该接口识别其所属对象，后面会详细讲解。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/FTimerManager/ClearAllTimersForObject?application_version=5.5\&utm_source=chatgpt.com)

---

## 6.5 获取剩余时间和已执行时间

```cpp
FTimerManager& TM = GetWorldTimerManager();

// 获取剩余时间
float RemainingTime = TM.GetTimerRemaining(TimerHandle);

// 获取当前周期已经过去的时间
float ElapsedTime = TM.GetTimerElapsed(TimerHandle);

// 获取定时器执行间隔
float Rate = TM.GetTimerRate(TimerHandle);
```

假设创建了一个 5 秒定时器，已经运行 2 秒。

| API | 返回值 |
|---|---:|
| GetTimerRemaining | 约 3 秒 |
| GetTimerElapsed | 约 2 秒 |
| GetTimerRate | 5 秒 |

当找不到对应定时器时，这三个查询通常返回 `-1.f`。

需要注意，循环定时器的 `GetTimerElapsed()` 通常表示当前周期的进度，不能直接用它获取定时器从创建至今的累计运行时间。自定义首次延迟时，也需要留意它与 Rate 的关系。

### 实战：技能冷却进度条

```cpp
float AMyCharacter::GetCooldownProgress()
{
    FTimerManager& TM = GetWorldTimerManager();

    // 技能已经冷却完毕
    if (!TM.TimerExists(CooldownHandle))
    {
        return 1.f;
    }

    // 获取剩余时间
    const float Remaining =
        TM.GetTimerRemaining(CooldownHandle);

    // 获取总冷却时间
    const float Total =
        TM.GetTimerRate(CooldownHandle);

    if (Total <= 0.f)
    {
        return 1.f;
    }

    // 0表示刚开始冷却，1表示冷却完成
    return FMath::Clamp(
        1.f - Remaining / Total,
        0.f,
        1.f
    );
}
```

这里假设首次延迟与 Rate 一致。

---

# 七、定时器如何绑定回调函数

UE5 定时器常用的绑定方式有四种。

| 绑定方式 | 是否支持参数 | 生命周期安全性 | 推荐程度 |
|---|---|---|---|
| 直接绑定 UObject 成员函数 | 默认无参 | 较高 | ★★★★★ |
| FTimerDelegate + BindUObject | 支持 | 较高 | ★★★★★ |
| 普通 Lambda | 支持捕获 | 取决于捕获方式 | ★★★ |
| 弱绑定 Lambda | 支持捕获 | 较高 | ★★★★★ |

---

## 7.1 绑定普通成员函数

```cpp
GetWorldTimerManager().SetTimer(
    TimerHandle,
    this,
    &AMyCharacter::Attack,
    1.f,
    false
);
```

```cpp
void AMyCharacter::Attack()
{
    // 执行攻击逻辑
}
```

这种方式通常不需要添加 `UFUNCTION()`。

因为使用的是原生 C++ 成员函数指针绑定。

---

## 7.2 绑定带参数的函数

例如，希望 3 秒后对指定目标造成 100 点伤害。

```cpp
void AMyCharacter::ApplyDelayedDamage(
    TWeakObjectPtr<AActor> Target,
    float Damage)
{
    // 目标可能已经死亡或销毁
    if (!Target.IsValid())
    {
        return;
    }

    UGameplayStatics::ApplyDamage(
        Target.Get(),
        Damage,
        GetController(),
        this,
        UDamageType::StaticClass()
    );
}
```

创建委托：

```cpp
void AMyCharacter::StartDelayedDamage(AActor* Enemy)
{
    FTimerDelegate DamageDelegate;

    // 使用弱引用保存目标
    TWeakObjectPtr<AActor> WeakEnemy = Enemy;

    // 将参数绑定到委托
    DamageDelegate.BindUObject(
        this,
        &AMyCharacter::ApplyDelayedDamage,
        WeakEnemy,
        100.f
    );

    // 3秒后执行
    GetWorldTimerManager().SetTimer(
        DamageHandle,
        DamageDelegate,
        3.f,
        false
    );
}
```

### 为什么使用 TWeakObjectPtr

假设：

- 第 0 秒注册定时器。
- 第 1 秒敌人死亡并销毁。
- 第 3 秒定时器回调执行。

如果直接保存一个普通裸指针，就存在访问失效对象的风险。

使用 `TWeakObjectPtr` 可以在回调执行时判断目标对象是否仍然有效。

这里还需要注意，委托绑定对象 `this` 的生命周期安全，并不会自动保证委托参数里的其他 UObject 也安全。

---

## 7.3 使用 Lambda 表达式

```cpp
GetWorldTimerManager().SetTimer(
    TimerHandle,
    [this]()
    {
        Health += 100.f;
    },
    3.f,
    false
);
```

这种写法非常方便，但是存在生命周期问题。

假设角色在第 2 秒被销毁，定时器仍然有可能在第 3 秒执行 Lambda，访问已经失效的 `this` 指针。

更严重的是，当业务对象被对象池复用时，即使指针依然有效，也可能操作错误的角色状态。

---

## 7.4 使用 CreateWeakLambda

推荐写法：

```cpp
FTimerDelegate Delegate =
    FTimerDelegate::CreateWeakLambda(
        this,
        [this]()
        {
            // 当绑定的this有效时才执行
            Health += 100.f;

            UE_LOG(
                LogTemp,
                Warning,
                TEXT("恢复100点生命值")
            );
        }
    );

GetWorldTimerManager().SetTimer(
    TimerHandle,
    Delegate,
    3.f,
    false
);
```

也可以手动捕获弱指针：

```cpp
TWeakObjectPtr<AMyCharacter> WeakThis(this);

GetWorldTimerManager().SetTimer(
    TimerHandle,
    [WeakThis]()
    {
        if (AMyCharacter* Character = WeakThis.Get())
        {
            Character->Health += 100.f;
        }
    },
    3.f,
    false
);
```

UE 的 UObject 委托绑定机制可以使用弱引用跟踪对象生命周期，避免在目标对象失效后继续调用成员函数。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/delegates-and-lambda-functions-in-unreal-engine?utm_source=chatgpt.com)

### 常见危险写法

```cpp
void AMyCharacter::Test()
{
    int32 Damage = 100;

    GetWorldTimerManager().SetTimer(
        TimerHandle,
        [&Damage]()
        {
            // 危险！
            // Test执行结束后，Damage已经离开作用域
            UE_LOG(LogTemp, Warning, TEXT("%d"), Damage);
        },
        3.f,
        false
    );
}
```

正确写法：

```cpp
[Damage]()
{
    // 按值捕获，保存Damage的副本
    UE_LOG(LogTemp, Warning, TEXT("%d"), Damage);
}
```

**延迟执行的 Lambda 要特别注意局部变量引用捕获和 UObject 裸指针捕获。**

---

# 八、SetTimerForNextTick（下一次更新执行）

## 8.1 基本使用

```cpp
GetWorldTimerManager().SetTimerForNextTick(
    this,
    &AMyCharacter::InitializeWeapon
);
```

也可以保存返回的句柄。

```cpp
FTimerHandle NextTickHandle =
    GetWorldTimerManager().SetTimerForNextTick(
        this,
        &AMyCharacter::InitializeWeapon
    );
```

当前 UE5 C++ API 提供返回 `FTimerHandle` 的重载。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FTimerManager/SetTimerForNextTick?application_version=5.8\&utm_source=chatgpt.com)

## 8.2 为什么需要 NextTick

常见需求：

- 推迟当前调用栈中的操作。
- 等待当前初始化流程结束。
- 避免遍历容器时直接修改容器。
- 延迟处理组件注册后的逻辑。
- 将递归操作拆分到后续更新。

### 示例

```cpp
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    // 推迟执行武器初始化逻辑
    GetWorldTimerManager().SetTimerForNextTick(
        this,
        &AMyCharacter::InitializeWeapon
    );
}
```

### 注意

`SetTimerForNextTick()` 应理解为交给 TimerManager 的下一次相应调度执行。

根据注册时机和引擎版本，它不一定代表完整经过一个渲染帧。

同时，它也无法保证某个异步加载任务、网络属性复制或者其他 Actor 的初始化一定已经完成。

这类情况更适合使用加载完成委托、初始化事件或明确的依赖关系。

---

# 九、蓝图定时器详解

UE5 蓝图中常用以下节点。

| 蓝图节点 | 中文含义 |
|---|---|
| Set Timer by Event | 通过事件设置定时器 |
| Set Timer by Function Name | 通过函数名设置定时器 |
| Clear and Invalidate Timer by Handle | 清除定时器并使句柄失效 |
| Pause Timer by Handle | 暂停 |
| Unpause Timer by Handle | 恢复 |
| Does Timer Exist by Handle | 判断定时器是否存在 |
| Is Timer Active by Handle | 判断是否活动 |
| Get Timer Remaining Time by Handle | 获取剩余时间 |
| Get Timer Elapsed Time by Handle | 获取已过去时间 |

## 9.1 Set Timer by Event

推荐优先使用。

```mermaid
flowchart TD
    A["Event BeginPlay"] --> B["Set Timer by Event"]
    C["自定义事件<br/>ApplyPoisonDamage"] -.绑定.-> B
    B --> D["Time = 1.0"]
    B --> E["Looping = true"]
    B --> F["Return Value<br/>保存 TimerHandle"]
    C --> G["Health 减少 10"]
    G --> H{"Health ≤ 0 ?"}
    H -->|是| I["Clear and Invalidate Timer"]
    H -->|否| J["等待下一次执行"]
```

### 参数说明

| 参数 | 含义 |
|---|---|
| Event | 到期执行的事件 |
| Time | 定时器执行间隔 |
| Looping | 是否循环 |
| Max Once Per Frame | 每帧最多执行一次 |
| Initial Start Delay | 初始延迟 |
| Initial Start Delay Variance | 初始延迟的随机变化范围 |
| Return Value | 返回定时器句柄 |

`Initial Start Delay Variance` 在大量 AI 同时创建定时器时很有用，可以让它们错开执行时间，降低同一帧出现性能峰值的概率。

注意蓝图节点对初始延迟的处理与 C++ `InFirstDelay` 的传参语义存在差异，不建议直接照搬数值。

## 9.2 Set Timer by Function Name

通过字符串指定函数名称，例如：

```cpp
"ApplyPoisonDamage"
```

优点是使用简单。

缺点是：

- 依赖函数名称。
- 拼写错误可能导致调用失败。
- 重构时需要检查名称引用。
- 依赖反射机制。
- 不适合需要直接传递业务参数的场景。

一般更推荐 `Set Timer by Event`。

---

# 十、Timer 与 Delay 的区别

这也是蓝图面试高频题。

## 10.1 Delay（延迟节点）

Delay 属于 Latent Action（潜伏动作）。

它可以让蓝图中的后续执行逻辑等待指定时间。

```mermaid
flowchart LR
    A["释放技能"] --> B["Delay 3秒"]
    B --> C["恢复技能"]
    C --> D["更新UI"]
```

Delay 并不会阻塞游戏线程，它会向潜伏动作管理器注册等待任务。

## 10.2 Timer 和 Delay 对比

| 对比项 | Timer | Delay |
|---|---|---|
| 底层管理器 | FTimerManager | FLatentActionManager |
| 循环执行 | 原生支持 | 需要额外组织逻辑 |
| 暂停恢复 | 方便 | 普通节点不直接支持 |
| 主动取消 | 通过 Handle | 普通节点操作不方便 |
| 查询剩余时间 | 支持 | 普通节点不直接支持 |
| 多个任务独立管理 | 方便 | 受潜伏动作标识影响 |
| C++ 使用 | 非常方便 | 相对复杂 |
| 典型场景 | 技能、Buff、AI | 简单蓝图流程 |

### Delay 与 Retriggerable Delay

| 类型 | 等待期间再次触发同一个节点 |
|---|---|
| Delay | 通常忽略本次重复调用 |
| Retriggerable Delay | 重新开始倒计时 |
| SetTimer 使用相同 Handle | 替换原来的定时器，重新计时 |

`Retriggerable Delay` 的重复触发会重置等待时间。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Utilities/FlowControl/RetriggerableDelay?utm_source=chatgpt.com)

---

# 十一、定时器底层源码原理（重点）

这一部分是中高级 UE5 客户端面试最值得掌握的内容。

## 11.1 源码位置

主要查看以下文件。

```text
Engine/Source/Runtime/Engine/Public/TimerManager.h

Engine/Source/Runtime/Engine/Private/TimerManager.cpp

Engine/Source/Runtime/Engine/Private/LevelTick.cpp
```

重点关注以下函数：

```cpp
FTimerManager::SetTimer()

FTimerManager::InternalSetTimer()

FTimerManager::Tick()

FTimerManager::InternalClearTimer()

FTimerManager::FindTimer()

FTimerManager::PauseTimer()

FTimerManager::UnPauseTimer()
```

以下源码部分采用简化伪代码讲解，突出核心机制，省略引擎版本差异、事务处理、调试和部分边界条件。

---

## 11.2 FTimerManager 核心数据结构

```cpp
class FTimerManager
{
private:

    // 存储所有定时器实际数据
    TSparseArray<FTimerData> Timers;

    // 活跃定时器堆
    // 最早到期的定时器位于堆顶
    TArray<FTimerHandle> ActiveTimerHeap;

    // 暂停中的定时器
    TSet<FTimerHandle> PausedTimerSet;

    // 等待激活的定时器
    TSet<FTimerHandle> PendingTimerSet;

    // 对象与其绑定定时器之间的映射
    TMap<const void*, TSet<FTimerHandle>> ObjectToTimers;

    // 定时器管理器的内部时间
    double InternalTime;

    // 当前正在执行的定时器
    FTimerHandle CurrentlyExecutingTimer;

    // 上一次执行Tick的帧号
    uint64 LastTickedFrame;
};
```

这些核心成员可以在 Epic 官方 FTimerManager API 中查到。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FTimerManager?application_version=5.8\&utm_source=chatgpt.com)

### 数据结构总览

```mermaid
flowchart TD
    A["FTimerManager"] --> B["Timers<br/>TSparseArray"]
    A --> C["ActiveTimerHeap<br/>最小堆"]
    A --> D["PausedTimerSet<br/>暂停集合"]
    A --> E["PendingTimerSet<br/>等待激活集合"]
    A --> F["ObjectToTimers<br/>对象映射表"]
    B --> G["FTimerData"]
    C --> H["FTimerHandle"]
    D --> H
    E --> H
    F --> H
    H -.索引查找.-> G
```

这里有一个非常重要的设计思想：

**定时器数据集中存储，其他容器主要保存定时器句柄。**

这样可以减少重复数据，也方便统一管理生命周期。

---

# 十二、FTimerData（定时器内部数据）

简化后的结构：

```cpp
struct FTimerData
{
    // 是否循环执行
    bool bLoop;

    // 每帧是否最多执行一次
    bool bMaxOncePerFrame;

    // 单次执行间隔
    float Rate;

    // 到期时间
    double ExpireTime;

    // 定时器当前状态
    ETimerStatus Status;

    // 保存回调函数
    FTimerUnifiedDelegate TimerDelegate;

    // 对应的句柄
    FTimerHandle Handle;
};
```

`ExpireTime` 使用管理器内部时钟计算到期时间。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/FTimerData?utm_source=chatgpt.com)

## 12.1 为什么保存到期时间，而不是每帧减少剩余时间

假设有 10000 个定时器。

一种简单实现是：

```cpp
// 简单实现，每帧遍历所有定时器
for (FTimerData& Timer : Timers)
{
    Timer.RemainingTime -= DeltaTime;

    if (Timer.RemainingTime <= 0.f)
    {
        Timer.Execute();
    }
}
```

这样每一帧都需要遍历所有定时器。

时间复杂度：

\[
O(N)
\]

假设：

- 定时器数量为 10000。
- 游戏帧率为 60 FPS。

每秒就需要执行约：

\[
10000\times60=600000
\]

次定时器检查。

UE 的主要处理思路是保存绝对到期时间，并用最小堆管理活跃定时器。

例如：

```cpp
// 当前内部时间为100秒
InternalTime = 100.0;

// 间隔为5秒
Rate = 5.f;

// 到期时间为105秒
ExpireTime = InternalTime + Rate;
```

随后每帧只需要推进内部时钟，并检查堆顶是否到期。

不需要每帧修改所有活跃定时器的剩余时间。

---

# 十三、为什么使用最小堆（Min Heap）

这是定时器底层最重要的数据结构。

## 13.1 假设有五个定时器

当前内部时间为 100 秒。

| 定时器 | 功能 | 间隔 | 到期时间 |
|---|---|---:|---:|
| A | 技能冷却 | 5 秒 | 105 |
| B | 中毒伤害 | 1 秒 | 101 |
| C | 怪物刷新 | 10 秒 | 110 |
| D | AI 检测 | 2 秒 | 102 |
| E | 自动回血 | 3 秒 | 103 |

构建一个合法的最小堆。

```mermaid
flowchart TD
    B["B 中毒伤害<br/>101秒"]
    D["D AI检测<br/>102秒"]
    A["A 技能冷却<br/>105秒"]
    C["C 怪物刷新<br/>110秒"]
    E["E 自动回血<br/>103秒"]
    B --> D
    B --> A
    D --> C
    D --> E
    style B fill:#c8f1d4,stroke:#238636,color:#123920
```

最小堆保证：

- 父节点的到期时间小于等于子节点。
- 堆顶一定是最早到期的定时器。
- 不要求整个数组完全有序。

UE 使用 `TArray` 保存堆，并使用堆操作维护顺序。

## 13.2 每帧如何检查

当：

```cpp
InternalTime = 100.5;
```

堆顶到期时间为：

```cpp
ExpireTime = 101.0;
```

因为最早到期的定时器都还没有到期，所以后面的定时器也一定没有到期。

可以直接结束本轮检查。

只需要查看堆顶。

当：

```cpp
InternalTime = 101.1;
```

此时：

```cpp
101.1 > 101.0
```

B 定时器到期。

执行过程：

1. 将 B 从堆顶弹出。
2. 执行 B 对应的回调函数。
3. 如果 B 是循环定时器，计算下一次到期时间。
4. 重新加入最小堆。
5. 继续检查新的堆顶。

## 13.3 时间复杂度

| 操作 | 时间复杂度 |
|---|---|
| 查看堆顶 | O(1) |
| 插入活跃定时器 | O(log N) |
| 弹出堆顶 | O(log N) |
| 按句柄查找定时器数据 | 通常 O(1) |
| 一帧没有定时器到期时的堆检查 | O(1) |
| 一帧处理 K 个到期定时器 | 通常 O(K log N)，另加回调成本 |

任意位置删除、暂停、延迟清理等操作还要考虑具体实现，不能认为所有操作都是 O(log N)。

**最小堆的核心优势在于，大量定时器尚未到期时，可以避免逐一遍历。**

---

# 十四、定时器完整执行流程

## 14.1 SetTimer 注册阶段

```mermaid
flowchart TD
    A["调用 SetTimer"] --> B{"原句柄是否对应已有定时器"}
    B -->|是| C["清除旧定时器"]
    B -->|否| D{"Rate 是否大于 0"}
    C --> D
    D -->|否| E["结束"]
    D -->|是| F["创建 FTimerData"]
    F --> G["计算首次延迟"]
    G --> H["生成 FTimerHandle"]
    H --> I{"本帧管理器是否已完成更新"}
    I -->|是| J["加入 ActiveTimerHeap"]
    I -->|否| K["加入 PendingTimerSet"]
    J --> L["等待到期"]
    K --> M["管理器更新末尾激活"]
    M --> L
```

### 简化源码

```cpp
void FTimerManager::InternalSetTimer(...)
{
    // 1. 查找旧定时器
    if (TimerExists(InOutHandle))
    {
        InternalClearTimer(InOutHandle);
    }

    // 2. 非法时间间隔
    if (InRate <= 0.f)
    {
        return;
    }

    // 3. 创建定时器数据
    FTimerData NewTimer;

    NewTimer.Rate = InRate;
    NewTimer.bLoop = bLoop;
    NewTimer.TimerDelegate = Delegate;

    // 4. 计算首次延迟
    const float FirstDelay =
        InFirstDelay >= 0.f
        ? InFirstDelay
        : InRate;

    // 5. 根据本帧更新状态注册
    if (HasBeenTickedThisFrame())
    {
        NewTimer.Status = ETimerStatus::Active;

        NewTimer.ExpireTime =
            InternalTime + FirstDelay;

        // 保存数据并加入活跃堆
        AddToActiveHeap(NewTimer);
    }
    else
    {
        NewTimer.Status = ETimerStatus::Pending;

        // 待激活阶段暂存相对延迟
        NewTimer.ExpireTime = FirstDelay;

        AddToPendingSet(NewTimer);
    }
}
```

为什么需要 PendingTimerSet？

因为注册定时器时，当前帧 TimerManager 的内部时间可能还没有更新。

如果直接基于上一帧内部时间计算到期时间，就可能把创建之前的一部分帧时间也算进去。

通过等待激活集合，可以统一处理本帧内新增定时器的时间基准，同时降低回调期间修改调度结构带来的复杂性。

---

## 14.2 Tick 更新阶段

```mermaid
flowchart TD
    A["UWorld::Tick"] --> B["FTimerManager::Tick"]
    B --> C["InternalTime 增加 DeltaTime"]
    C --> D{"活跃堆是否为空"}
    D -->|是| J["处理等待激活的定时器"]
    D -->|否| E{"堆顶是否到期"}
    E -->|否| J
    E -->|是| F["弹出堆顶"]
    F --> G["计算本轮需要执行的次数"]
    G --> H["执行回调委托"]
    H --> I{"仍然有效且需要循环？"}
    I -->|是| K["更新到期时间并重新入堆"]
    I -->|否| L["移除或处理状态变化"]
    K --> D
    L --> D
    J --> M["结束本帧更新"]
```

### 简化源码

```cpp
void FTimerManager::Tick(float DeltaTime)
{
    // 推进管理器内部时间
    InternalTime += DeltaTime;

    // 循环处理到期的定时器
    while (ActiveTimerHeap.Num() > 0)
    {
        // 获取最早到期的定时器
        FTimerHandle Handle =
            ActiveTimerHeap.HeapTop();

        FTimerData* Timer = FindTimer(Handle);

        // 省略待删除状态处理

        // 最早的定时器尚未到期
        if (InternalTime <= Timer->ExpireTime)
        {
            break;
        }

        // 从活跃堆中移除
        PopTimerFromHeap();

        Timer->Status = ETimerStatus::Executing;

        // 计算本次需要补执行的周期数
        int32 CallCount = 1;

        if (Timer->bLoop)
        {
            CallCount =
                FMath::FloorToInt(
                    (InternalTime - Timer->ExpireTime)
                    / Timer->Rate
                ) + 1;
        }

        // 限制每帧最多一次
        const int32 ExecuteCount =
            Timer->bMaxOncePerFrame
            ? 1
            : CallCount;

        for (int32 i = 0; i < ExecuteCount; ++i)
        {
            // 执行回调
            Timer->TimerDelegate.Execute();

            // 回调可能清除或重置自己
            // 必须重新确认旧定时器是否仍然存在
            Timer = FindTimer(Handle);

            if (!Timer ||
                Timer->Status != ETimerStatus::Executing)
            {
                break;
            }
        }

        // 回调期间可能已经改变定时器状态
        if (!Timer ||
            Timer->Status != ETimerStatus::Executing)
        {
            continue;
        }

        if (Timer->bLoop)
        {
            // 根据原计划时间计算下次到期时间
            Timer->ExpireTime +=
                CallCount * Timer->Rate;

            Timer->Status = ETimerStatus::Active;

            PushTimerToHeap(Handle);
        }
        else
        {
            // 单次定时器执行完毕
            RemoveTimer(Handle);
        }
    }

    // 激活本帧新增的待处理定时器
    ActivatePendingTimers();
}
```

这里最关键的三个知识点：

1. 使用最小堆查找到期定时器。
2. 循环定时器可能在同一帧执行多次。
3. 回调期间可能清除、重置或暂停自身，所以执行后必须重新检查状态。

---

# 十五、定时器的状态机

UE5 定时器内部使用 `ETimerStatus` 枚举管理状态。

常见状态如下。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/ETimerStatus?utm_source=chatgpt.com)

| 状态 | 中文含义 |
|---|---|
| Pending | 等待激活 |
| Active | 正常活动 |
| Paused | 已暂停 |
| Executing | 正在执行回调 |
| ActivePendingRemoval | 活跃但等待移除 |

部分较新版本还包含内部事务相关状态。

```mermaid
stateDiagram-v2
    [*] --> Pending: 创建并等待激活
    [*] --> Active: 直接注册
    Pending --> Active: 激活
    Pending --> Paused: 暂停
    Active --> Paused: 暂停
    Paused --> Active: 恢复
    Active --> Executing: 时间到期
    Executing --> Active: 循环执行
    Executing --> Paused: 暂停
    Executing --> [*]: 单次执行完成
    Active --> ActivePendingRemoval: 清除
    ActivePendingRemoval --> [*]: 内部移除
    Paused --> [*]: 清除
    Pending --> [*]: 清除
```

这是简化的业务相关状态转换图。

## 为什么存在 ActivePendingRemoval？

因为定时器处于活跃堆中时，如果每次清除都立即查找并移除任意堆节点，可能产生额外的维护成本。

引擎可以先标记该定时器为等待移除，使其在业务层立即失效，再在后续调度处理中回收内部数据。

这种优化思想称为：

**Lazy Deletion（惰性删除、延迟删除）。**

---

# 十六、定时器在 UE5 一帧中的执行顺序

非常重要，尤其是战斗系统开发。

UE5 的 Actor Tick 存在多个 Tick Group（更新组）。

```mermaid
flowchart TD
    A["TG_PrePhysics<br/>物理模拟前"] --> B["TG_DuringPhysics<br/>物理模拟中"]
    B --> C["TG_PostPhysics<br/>物理模拟后"]
    C --> D["Latent Actions<br/>潜伏动作处理"]
    D --> E["FTimerManager::Tick<br/>定时器更新"]
    E --> F["Camera Update<br/>相机更新"]
    F --> G["TG_PostUpdateWork<br/>后期更新"]
    G --> H["帧末尾处理"]
    style E fill:#ffdf99,stroke:#d58b00,color:#352000
```

在常规 World 更新流程中，TimerManager 的更新位于 `TG_PostPhysics` 与 `TG_PostUpdateWork` 之间。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/actor-ticking-in-unreal-engine?utm_source=chatgpt.com)

## 实际会造成什么问题？

假设角色移动逻辑运行在 PrePhysics。

```cpp
void AMyCharacter::StartMove()
{
    bCanMove = true;
}
```

使用定时器触发：

```cpp
GetWorldTimerManager().SetTimer(
    MoveHandle,
    this,
    &AMyCharacter::StartMove,
    1.f,
    false
);
```

可能出现以下执行顺序。

| 帧 | 阶段 | 行为 |
|---|---|---|
| 第 100 帧 | PrePhysics | 角色检查 bCanMove，结果为 false |
| 第 100 帧 | Physics | 处理物理模拟 |
| 第 100 帧 | TimerManager | 将 bCanMove 修改为 true |
| 第 101 帧 | PrePhysics | 角色开始移动 |

虽然定时器在第 100 帧到期，但依赖该变量的角色移动可能要到下一帧才能处理。

因此，对执行顺序有严格要求的功能，例如：

- 角色移动。
- 武器碰撞检测。
- 物理驱动。
- 动画骨骼更新。
- 相机跟随。
- 攻击判定。

需要明确 Tick Group、Tick 依赖关系以及数据更新时间。

---

# 十七、定时器时间精度问题（面试重点）

## 17.1 定时器能否精确到 1 毫秒？

需要区分三个概念：

- 定时器能够设置的时间间隔。
- 定时器回调的实际执行时刻。
- 游戏逻辑或物理模拟的更新频率。

假设游戏运行在 60 FPS。

每帧时间约为：

\[
\Delta t=\frac{1}{60}=0.01667s
\]

也就是：

\[
16.67ms
\]

现在创建一个每隔 5 毫秒执行一次的定时器。

```cpp
GetWorldTimerManager().SetTimer(
    TimerHandle,
    this,
    &AMyCharacter::AttackCheck,
    0.005f,
    true
);
```

理论上每秒执行：

\[
\frac{1}{0.005}=200次
\]

但是游戏每秒只有 60 帧。

那么会发生什么？

## 17.2 同一帧补执行多次

默认循环定时器可能在同一次 TimerManager 更新中连续执行多次回调。

假设定时器已经激活，忽略边界浮点误差。

| 帧 | 当前时间 | 理论到期时间 | 本帧回调次数 |
|---|---:|---|---:|
| 第 1 帧 | 16.67 ms | 5、10、15 ms | 3 |
| 第 2 帧 | 33.33 ms | 20、25、30 ms | 3 |
| 第 3 帧 | 约 50 ms | 35、40、45、50 ms 附近 | 3～4 |
| 第 4 帧 | 66.67 ms | 其余到期周期 | 3～4 |

这里最重要的是：

**回调可能在同一游戏帧、同一个游戏线程中连续执行三四次。**

这些回调之间并没有自动进行新的角色移动、骨骼动画求值或者物理模拟。

UE5.4 的官方更新说明也明确描述了这种补触发行为。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-4-release-notes?application_version=5.4\&lang=de\&utm_source=chatgpt.com)

## 17.3 为什么会补执行

假设：

```cpp
Rate = 0.01f;           // 10毫秒执行一次

ExpireTime = 1.01;      // 下一次到期时间

InternalTime = 1.035;   // 当前时间
```

理论上应该触发：

- 1.01 秒。
- 1.02 秒。
- 1.03 秒。

总计三次。

简化计算公式：

\[
CallCount=
\left\lfloor
\frac{InternalTime-ExpireTime}{Rate}
\right\rfloor+1
\]

代入：

\[
CallCount=
\left\lfloor
\frac{1.035-1.01}{0.01}
\right\rfloor+1
\]

\[
=2+1=3
\]

因此，管理器会尝试补执行三次。

---

## 17.4 UE5.4 新增 bMaxOncePerFrame

从 UE5.4 开始，可以控制循环定时器每帧最多执行一次。

```cpp
FTimerManagerTimerParameters Params;

// 循环执行
Params.bLoop = true;

// 限制每帧最多执行一次
Params.bMaxOncePerFrame = true;

// 首次延迟使用Rate
Params.FirstDelay = -1.f;

GetWorldTimerManager().SetTimer(
    TimerHandle,
    this,
    &AMyCharacter::AttackCheck,
    0.005f,
    Params
);
```

官方提供了对应参数结构体及蓝图选项。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FTimerManagerTimerParameters?utm_source=chatgpt.com)

假设游戏稳定在 60 FPS。

| 定时器间隔 | 理论频率 | 默认循环平均频率 | 限制每帧一次 |
|---|---:|---:|---:|
| 1 秒 | 1 Hz | 约 1 Hz | 约 1 Hz |
| 0.1 秒 | 10 Hz | 约 10 Hz | 约 10 Hz |
| 0.01 秒 | 100 Hz | 约 100 Hz | 最多 60 Hz |
| 0.005 秒 | 200 Hz | 约 200 Hz | 最多 60 Hz |
| 0.001 秒 | 1000 Hz | 约 1000 Hz | 最多 60 Hz |

开启这个参数可以减少低帧率时同帧大量回调，但也可能减少实际业务执行次数。

例如每次固定扣 10 点血，开启限制后，如果项目发生卡顿，总伤害就可能发生变化。

---

## 17.5 为什么不能用高频 Timer 解决武器穿透

这是动作游戏开发中特别重要的问题。

假设角色挥剑：

- 游戏帧率为 60 FPS。
- 上一帧剑尖位置为 A。
- 当前帧剑尖位置为 B。
- 敌人位于 A 和 B 之间。

程序员希望提高攻击检测精度，于是设置：

```cpp
// 每1毫秒检测一次攻击
SetTimer(..., 0.001f, true);
```

此时一帧可能执行十几次检测。

但是这些检测很可能读取到相同的骨骼 Socket 位置。

| 调用次数 | 获取的剑尖位置 |
|---|---|
| 第 1 次 | B |
| 第 2 次 | B |
| 第 3 次 | B |
| 第 4 次 | B |
| 第 5 次 | B |

增加调用次数并没有补充 A 到 B 之间的运动轨迹。

### 正确处理方式

使用：

- Sphere Sweep（球体扫掠）。
- Capsule Sweep（胶囊体扫掠）。
- 上一帧与当前帧 Socket 位置。
- 多点武器轨迹采样。
- 旋转轨迹子步插值。
- 单次攻击命中去重。

简化示例：

```cpp
// 上一帧剑尖位置
FVector PreviousLocation;

// 当前帧剑尖位置
FVector CurrentLocation =
    WeaponMesh->GetSocketLocation(TEXT("SwordTip"));

TArray<FHitResult> Hits;

FCollisionQueryParams QueryParams;

// 忽略攻击者自身
QueryParams.AddIgnoredActor(this);

// 对两帧之间的轨迹执行球体扫掠
GetWorld()->SweepMultiByChannel(
    Hits,
    PreviousLocation,
    CurrentLocation,
    FQuat::Identity,
    ECC_Pawn,
    FCollisionShape::MakeSphere(10.f),
    QueryParams
);

// 保存当前帧位置
PreviousLocation = CurrentLocation;
```

实际项目中，还要初始化上一帧位置，处理武器中段、旋转弧线、碰撞通道、阻挡命中及重复命中。

**高频 Timer 只能增加回调频率，无法自动提高物理和动画的采样频率。**

---

# 十八、定时器与时间膨胀（Time Dilation）

动作游戏经常存在：

- 完美闪避慢动作。
- 弹反时间减速。
- Hit Stop（打击停顿）。
- Boss 技能时间冻结。
- 游戏暂停。

这些都会涉及时间系统。

## 18.1 全局时间膨胀

```cpp
UGameplayStatics::SetGlobalTimeDilation(
    GetWorld(),
    0.5f
);
```

表示游戏以约 0.5 倍速度运行。

常规 World Gameplay Timer 随游戏时间更新，也会受到全局时间膨胀影响。

假设创建一个 5 秒定时器。

| 全局时间倍率 | 理论现实等待时间 |
|---:|---:|
| 1.0 | 5 秒 |
| 0.5 | 10 秒 |
| 0.25 | 20 秒 |
| 2.0 | 2.5 秒 |

以上忽略引擎时间钳制和帧误差。

## 18.2 自定义时间膨胀

```cpp
CustomTimeDilation = 0.5f;
```

这是 Actor 级别的时间缩放。

通常会影响该 Actor 的 Tick DeltaTime。

但通过 World TimerManager 注册的普通定时器并不会自动使用该 Actor 的 `CustomTimeDilation`。

因为 TimerManager 统一管理大量对象，并不按照每个 Actor 各自的时间倍率推进内部时钟。

### 对比

| 操作 | Actor Tick | 普通 World Timer |
|---|---|---|
| GlobalTimeDilation | 受影响 | 受影响 |
| Actor CustomTimeDilation | 受影响 | 通常不受影响 |
| SetGamePaused | 默认停止 | 通常停止 |
| SetActorTickEnabled(false) | 停止 | 继续 |
| PauseTimer | 无影响 | 指定定时器暂停 |

## 18.3 暂停期间仍然运行的倒计时怎么办

例如：

- 暂停菜单倒计时。
- 网络连接超时。
- 商城活动倒计时。
- 不受慢动作影响的 UI 动画。

需要使用合适的真实时间来源和仍然运行的更新机制。

```cpp
// 获取平台单调时间
double CurrentTime = FPlatformTime::Seconds();
```

```cpp
// 保存真实时间结束点
double EndTime =
    FPlatformTime::Seconds() + 5.0;
```

每次在允许暂停期间执行的更新入口中计算：

```cpp
double RemainingTime =
    FMath::Max(
        0.0,
        EndTime - FPlatformTime::Seconds()
    );
```

仅仅更换时间函数还不够，检查逻辑本身也必须在暂停期间能够执行。

如果是服务器活动倒计时，则应使用经过同步的服务器时间。

---

# 十九、定时器与 Tick 的区别（高频面试题）

## 19.1 对比

| 对比项 | Tick | Timer |
|---|---|---|
| 执行频率 | 默认每帧，可设置间隔 | 指定时间间隔 |
| 驱动方式 | TickFunction 调度 | TimerManager 调度 |
| 底层依赖帧更新 | 是 | 是 |
| 是否支持 DeltaTime | 直接提供 | 普通回调不直接提供 |
| 指定 Tick Group | 支持 | 普通 Timer 不支持 |
| 连续运动 | 非常适合 | 不推荐 |
| 低频逻辑 | 可以降低 Tick 频率 | 非常适合 |
| 单次延迟任务 | 需要自行管理 | 非常适合 |
| 同帧多次补执行 | 常规 Actor Tick 通常不会 | 循环 Timer 可能 |
| 生命周期 | 依赖 Tick 注册 | 依赖管理器和委托 |

## 19.2 哪些功能应该使用 Tick

| 功能 | 原因 |
|---|---|
| 角色移动 | 需要连续更新 |
| 相机跟随 | 需要平滑表现 |
| 武器轨迹检测 | 需要获取连续姿态 |
| 插值动画 | 需要 DeltaTime |
| 锁定目标旋转 | 需要持续调整 |
| 物理相关逻辑 | 需要明确更新阶段 |
| 高频输入处理 | 对响应时间敏感 |

## 19.3 哪些功能应该使用 Timer

| 功能 | 建议间隔 |
|---|---|
| 技能冷却结束 | 根据技能配置 |
| Buff 到期 | 根据 Buff 配置 |
| 持续伤害 | 0.5～1 秒 |
| AI 低频感知 | 0.1～0.5 秒 |
| 怪物刷新 | 5～30 秒 |
| 自动回血 | 1 秒 |
| UI 自动隐藏 | 2～5 秒 |
| 对象池延迟回收 | 根据资源配置 |

这些数值属于项目设计示例，需要结合玩法调整。

---

## 19.4 Timer 一定比 Tick 性能好吗

**不一定。**

假设有 1000 个怪物，每个怪物每帧执行一次目标搜索。

60 FPS 下：

\[
1000\times60=60000次/秒
\]

改为每隔 0.2 秒执行一次 Timer：

\[
1000\times5=5000次/秒
\]

业务执行次数减少约：

\[
91.67\%
\]

但这里主要收益来源于降低了业务更新频率。

如果改成：

```cpp
PrimaryActorTick.TickInterval = 0.2f;
```

也可以降低 Tick 执行次数。

而且当大量定时器都以每帧甚至高于帧率的频率执行时，还会产生：

- 委托调用开销。
- 堆维护开销。
- 句柄查找开销。
- 同帧补触发开销。
- CPU 缓存局部性问题。

因此需要结合实际业务判断。

---

# 二十、大量定时器如何优化

## 20.1 避免大量定时器同一帧到期

假设存在 10000 只怪物。

每只怪物创建：

```cpp
SetTimer(..., 1.f, true);
```

如果它们同时初始化，就可能每隔 1 秒集中执行 10000 次回调。

产生明显的周期性卡顿。

### 优化方式：随机首次延迟

```cpp
// 每秒检测一次
const float Interval = 1.f;

// 首次执行随机分布到1秒内
const float FirstDelay =
    FMath::FRandRange(0.f, Interval);

GetWorldTimerManager().SetTimer(
    AIHandle,
    this,
    &AMyMonster::UpdateAI,
    Interval,
    true,
    FirstDelay
);
```

在理想均匀分布下：

\[
10000\div60\approx167
\]

平均每帧只需执行约 167 次。

实际项目可以采用确定性的分组策略，让每帧负载更加可控。

---

## 20.2 集中式管理

当怪物数量达到数千甚至上万时，可以考虑使用统一管理器。

```mermaid
flowchart TD
    A["MonsterManager<br/>怪物管理器"] --> B["近距离怪物"]
    A --> C["中距离怪物"]
    A --> D["远距离怪物"]
    A --> E["休眠怪物"]
    B --> F["高频更新"]
    C --> G["每0.2秒"]
    D --> H["每1秒"]
    E --> I["停止常规更新"]
```

集中管理的优点：

- 减少大量独立委托。
- 提高 CPU 缓存局部性。
- 方便进行距离分级。
- 可以进行分帧处理。
- 可以限制每帧最大工作量。
- 更容易结合 Mass Entity、ECS 等架构。

对于大型商业项目，常见的优化方向是根据业务规模选择普通 Timer、集中调度、分组更新或者专用时间轮结构。

---

## 20.3 避免在 Tick 中重复创建定时器

错误写法：

```cpp
void AMyCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    GetWorldTimerManager().SetTimer(
        TimerHandle,
        this,
        &AMyCharacter::Attack,
        1.f,
        false
    );
}
```

因为每帧都会重新设置同一个定时器，它可能一直无法到期。

另一种更危险的情况：

```cpp
void AMyCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    FTimerHandle LocalHandle;

    GetWorldTimerManager().SetTimer(
        LocalHandle,
        this,
        &AMyCharacter::Attack,
        1.f,
        true
    );
}
```

每一帧都创建一个新的循环定时器。

60 FPS 运行 10 秒，就可能累计约 600 个循环定时器。

正确做法：

```cpp
void AMyCharacter::StartAttackTimer()
{
    FTimerManager& TM = GetWorldTimerManager();

    // 定时器已经存在，无需重复创建
    if (TM.TimerExists(TimerHandle))
    {
        return;
    }

    TM.SetTimer(
        TimerHandle,
        this,
        &AMyCharacter::Attack,
        1.f,
        true
    );
}
```

---

# 二十一、定时器与 UObject、GC、对象生命周期

## 21.1 Actor 销毁后定时器会怎么样

对于正常绑定 UObject 成员函数的定时器：

```cpp
GetWorldTimerManager().SetTimer(
    Handle,
    this,
    &AMyCharacter::Attack,
    5.f,
    false
);
```

如果 Actor 在定时器到期之前被销毁，UE 的 UObject 委托生命周期机制通常会阻止后续回调到失效对象。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/gameplay-timers-in-unreal-engine?utm_source=chatgpt.com)

不过商业项目依然推荐显式管理业务生命周期。

```cpp
void AMyCharacter::EndPlay(
    const EEndPlayReason::Type EndPlayReason)
{
    FTimerManager& TM = GetWorldTimerManager();

    TM.ClearTimer(AttackHandle);
    TM.ClearTimer(CooldownHandle);
    TM.ClearTimer(PoisonHandle);

    Super::EndPlay(EndPlayReason);
}
```

## 21.2 对象池为什么必须主动清除定时器

假设一颗子弹使用对象池管理。

```cpp
// 5秒后回收
GetWorldTimerManager().SetTimer(
    RecycleHandle,
    this,
    &ABullet::Recycle,
    5.f,
    false
);
```

发生以下情况：

| 时间 | 事件 |
|---|---|
| 0 秒 | 子弹 A 发射 |
| 1 秒 | 子弹 A 命中敌人，提前回收 |
| 2 秒 | 对象池再次使用该对象发射子弹 B |
| 5 秒 | 原来子弹 A 的定时器触发 |
| 5 秒 | 错误回收正在飞行的子弹 B |

因为对象池并没有销毁 UObject，旧对象仍然有效。

如果旧定时器没有被取消或替换，弱引用检查也无法解决这个问题。

### 正确处理

```cpp
void ABullet::Recycle()
{
    // 清除本次使用产生的定时器
    GetWorldTimerManager().ClearTimer(RecycleHandle);

    // 恢复对象状态
    SetActorHiddenInGame(true);

    SetActorEnableCollision(false);

    SetActorTickEnabled(false);

    // 归还对象池
}
```

复杂对象池还可以增加 Generation ID（复用代数、生命周期序号），避免上一轮异步回调影响新一轮对象。

---

# 二十二、UE5 多人游戏中的定时器

## 22.1 定时器会自动网络同步吗

**不会。**

服务器和客户端拥有各自的游戏运行环境及定时器管理器。

```mermaid
flowchart TD
    A["服务器"] --> B["服务器 TimerManager"]
    C["客户端 A"] --> D["本地 TimerManager"]
    E["客户端 B"] --> F["本地 TimerManager"]
    B --> G["权威技能冷却与伤害"]
    D --> H["本地冷却UI"]
    F --> I["本地冷却UI"]
    G -.复制结束时间.-> H
    G -.复制结束时间.-> I
```

以下内容不会因为注册 Timer 自动同步：

- FTimerHandle。
- 定时器的内部状态。
- 剩余时间。
- 定时器执行次数。
- 定时器回调函数。

需要自己设计网络同步方案。

---

## 22.2 错误的技能冷却同步方式

服务器和客户端各自开启一个 5 秒定时器。

假设网络单向延迟为 100ms。

| 时间 | 服务器 | 客户端 |
|---|---|---|
| 0 秒 | 开始冷却 | 尚未收到消息 |
| 0.1 秒 | 已冷却 0.1 秒 | 开始冷却 |
| 5 秒 | 冷却结束 | 还剩约 0.1 秒 |
| 5.1 秒 | 已经结束 | 冷却结束 |

客户端会出现冷却显示误差。

网络延迟、丢包、重新连接和中途加入都会让这个问题更复杂。

---

## 22.3 推荐方案：同步服务器结束时间

服务器保存技能冷却结束时间。

```cpp
UPROPERTY(Replicated)
double CooldownEndTime = 0.0;
```

服务器开始冷却：

```cpp
void AMyCharacter::StartCooldown()
{
    // 服务器进行权威处理
    if (!HasAuthority())
    {
        return;
    }

    AGameStateBase* GameState =
        GetWorld()->GetGameState();

    if (!GameState)
    {
        return;
    }

    const double CurrentServerTime =
        GameState->GetServerWorldTimeSeconds();

    // 保存服务器结束时间
    CooldownEndTime = CurrentServerTime + 5.0;

    // 服务器定时器负责到期事件
    GetWorldTimerManager().SetTimer(
        CooldownHandle,
        this,
        &AMyCharacter::OnCooldownFinished,
        5.f,
        false
    );
}
```

客户端计算剩余时间：

```cpp
double AMyCharacter::GetCooldownRemaining() const
{
    const AGameStateBase* GameState =
        GetWorld()->GetGameState();

    if (!GameState)
    {
        return 0.0;
    }

    // 获取同步后的估算服务器时间
    const double ServerTime =
        GameState->GetServerWorldTimeSeconds();

    return FMath::Max(
        0.0,
        CooldownEndTime - ServerTime
    );
}
```

还需要在 `GetLifetimeReplicatedProps()` 中注册属性复制，并启用 Actor 复制。

```cpp
DOREPLIFETIME(AMyCharacter, CooldownEndTime);
```

`AGameStateBase::GetServerWorldTimeSeconds()` 提供同步的服务器游戏时间，可用于此类网络时间计算。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/game-mode-and-game-state-in-unreal-engine?utm_source=chatgpt.com)

公式：

\[
技能剩余时间=服务器冷却结束时间-当前估算服务器时间
\]

优点：

- 无需每帧同步冷却剩余时间。
- 降低网络带宽。
- 支持中途加入时恢复正确进度。
- 减少消息延迟造成的显示误差。
- 服务端可以统一验证技能冷却是否合法。

实际商业项目还会结合客户端预测、服务器确认和预测失败回滚。

---

# 二十三、动作战斗系统中如何使用定时器

## 23.1 技能冷却

适合使用 Timer 或 GAS GameplayEffect。

```cpp
void AMyCharacter::UseSkill()
{
    FTimerManager& TM = GetWorldTimerManager();

    // 正在冷却
    if (TM.TimerExists(SkillCooldownHandle))
    {
        return;
    }

    // 执行技能
    ExecuteSkill();

    // 进入5秒冷却
    TM.SetTimer(
        SkillCooldownHandle,
        this,
        &AMyCharacter::OnSkillReady,
        5.f,
        false
    );
}
```

---

## 23.2 Buff 持续伤害

可以使用固定间隔和固定结算次数。

需求：

- 持续 5 秒。
- 每秒造成一次伤害。
- 总共造成 5 次伤害。

```cpp
int32 RemainingDamageCount = 0;

FTimerHandle BurnHandle;
```

```cpp
void AMyCharacter::StartBurn()
{
    // 服务器进行伤害结算
    if (!HasAuthority())
    {
        return;
    }

    RemainingDamageCount = 5;

    GetWorldTimerManager().SetTimer(
        BurnHandle,
        this,
        &AMyCharacter::ApplyBurnDamage,
        1.f,
        true
    );
}
```

```cpp
void AMyCharacter::ApplyBurnDamage()
{
    if (RemainingDamageCount <= 0 || Health <= 0.f)
    {
        GetWorldTimerManager().ClearTimer(BurnHandle);
        return;
    }

    Health -= 10.f;

    RemainingDamageCount--;

    if (RemainingDamageCount <= 0 || Health <= 0.f)
    {
        GetWorldTimerManager().ClearTimer(BurnHandle);
    }
}
```

为什么这里使用剩余次数控制结束？

如果同时创建：

- 一个每秒执行一次的伤害定时器。
- 一个 5 秒后结束 Buff 的定时器。

第 5 秒两个定时器可能同时到期。如果先执行 Buff 清除逻辑，就可能少结算一次伤害。

因此，需要明确 Buff 的结算规则，避免依赖相同到期时间定时器之间的执行顺序。

---

## 23.3 短暂无敌

```cpp
void AMyCharacter::StartInvincible()
{
    bInvincible = true;

    GetWorldTimerManager().SetTimer(
        InvincibleHandle,
        this,
        &AMyCharacter::EndInvincible,
        0.5f,
        false
    );
}

void AMyCharacter::EndInvincible()
{
    bInvincible = false;
}
```

适合固定持续时间的无敌效果。

如果无敌时间需要严格跟随翻滚动画的播放速度、打断、跳转或动画混合，应使用动画通知状态配合战斗逻辑管理。

---

## 23.4 攻击窗口应该用 Timer 吗

假设攻击动画时长为 1 秒。

| 动画时间 | 行为 |
|---|---|
| 0～0.2 秒 | 攻击前摇 |
| 0.2～0.5 秒 | 攻击判定 |
| 0.5～0.8 秒 | 连招窗口 |
| 0.8～1 秒 | 攻击后摇 |

如果直接创建 Timer：

```cpp
// 0.2秒后开启攻击判定
SetTimer(..., 0.2f, false);

// 0.5秒后关闭攻击判定
SetTimer(..., 0.5f, false);
```

当以下情况发生时，定时器可能和动画产生错位：

- 攻击速度提升。
- Montage 播放速度变化。
- 动画被打断。
- Montage 跳转 Section。
- 动画暂停。
- 角色局部时间膨胀。
- 受击取消技能。

### 推荐方案

```mermaid
flowchart TD
    A["播放攻击 Montage"] --> B["AnimNotifyState Begin"]
    B --> C["开启攻击判定"]
    C --> D["每帧更新武器轨迹"]
    D --> E["Sphere Sweep"]
    E --> F["命中去重与伤害处理"]
    F --> G["AnimNotifyState End"]
    G --> H["关闭攻击判定"]
    A --> I["技能中断或取消"]
    I --> H
```

| 战斗功能 | 推荐方案 |
|---|---|
| 技能 CD | Timer / GameplayEffect |
| Buff 持续时间 | Timer / GameplayEffect |
| 持续伤害 | 循环 Timer / 周期性 GE |
| 攻击判定窗口 | AnimNotifyState |
| 连招窗口 | AnimNotifyState / 战斗时间轴 |
| 动画取消窗口 | AnimNotifyState / 战斗时间轴 |
| 武器轨迹检测 | Tick + Sweep |
| 固定延迟爆炸 | Timer |
| 怪物刷新 | Timer |
| 技能异步等待 | AbilityTask |
| 战斗逻辑帧判定 | 专用战斗时间轴或固定步长系统 |

---

# 二十四、Timer 与 GAS 的关系

如果项目使用了 Gameplay Ability System（GAS），很多定时需求可以直接使用 GAS 提供的能力。

| 普通定时器需求 | GAS 对应方案 |
|---|---|
| 技能冷却 | Cooldown GameplayEffect |
| Buff 持续时间 | Duration GameplayEffect |
| 每秒中毒 | Periodic GameplayEffect |
| 等待指定时间 | UAbilityTask_WaitDelay |
| 等待动画结束 | UAbilityTask_PlayMontageAndWait |
| 等待战斗事件 | UAbilityTask_WaitGameplayEvent |
| 无敌状态 | GameplayTag + GameplayEffect |
| 等待属性变化 | 对应的 AbilityTask 或属性变化委托 |

GameplayEffect 原生支持持续性效果和周期性属性变化。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/gameplay-attributes-and-gameplay-effects-for-the-gameplay-ability-system-in-unreal-engine?application_version=5.2\&utm_source=chatgpt.com)

## 为什么使用 GAS 自带的机制

普通定时器需要自行处理：

- 技能取消。
- 技能结束。
- 角色死亡。
- Buff 移除。
- 网络复制。
- 预测失败。
- 状态标签。
- Buff 叠加和刷新。

GAS 已经提供了很多相关的生命周期管理机制。

例如，技能内部使用：

```cpp
UAbilityTask_WaitDelay* WaitTask =
    UAbilityTask_WaitDelay::WaitDelay(
        this,
        1.f
    );

WaitTask->OnFinish.AddDynamic(
    this,
    &UMyGameplayAbility::OnDelayFinished
);

WaitTask->ReadyForActivation();
```

```cpp
UFUNCTION()
void OnDelayFinished();
```

AbilityTask 可以跟随技能生命周期进行管理。

需要注意，如果直接在 GameplayAbility 内注册普通 Timer，而技能已经结束，Timer 并不一定会自动跟随技能业务状态结束。尤其是可复用的技能实例，应在 `EndAbility()` 等对应位置主动清理。

---

# 二十五、定时器调试与性能分析

## 25.1 查看当前定时器列表

在支持调试控制台的环境输入：

```text
listtimers
```

可以查看当前注册的定时器信息。

适合排查：

- 重复创建定时器。
- 未清除的循环定时器。
- 异常执行频率。
- 大量活跃的定时任务。

## 25.2 输出耗时定时器

使用：

```text
TimerManager.DumpTimerLogsThreshold 0.001
```

设置耗时日志阈值，单位为秒。

`0.001` 对应 1 毫秒。具体输出行为可以结合项目引擎版本检查。[Tom Looman](https://tomlooman.com/unreal-engine-cpp-timers/?utm_source=chatgpt.com)

## 25.3 使用 Unreal Insights

对于复杂回调，可以添加性能标记。

```cpp
void AMyMonster::UpdateAI()
{
    TRACE_CPUPROFILER_EVENT_SCOPE(Monster_UpdateAI);

    // 搜索目标
    FindTarget();

    // 进行AI决策
    UpdateDecision();

    // 更新攻击状态
    UpdateAttackState();
}
```

重点观察：

- Game Thread 耗时。
- TimerManager 的整体耗时。
- 单个回调函数耗时。
- 是否存在固定周期的性能峰值。
- 同一帧是否集中执行大量定时器。
- 是否存在大量无效的查询和重复计算。

---

# 二十六、UE5 定时器常见 Bug 汇总

| 问题 | 原因 | 解决方法 |
|---|---|---|
| 定时器一直不执行 | 每帧使用相同 Handle 重置 | 只在需要时注册 |
| 定时器执行越来越多 | 每次使用新的局部 Handle 注册循环 | 保存并复用成员句柄 |
| 定时器设置 0 秒不执行 | Rate 小于等于 0 | 直接调用或 NextTick |
| Actor 销毁后崩溃 | Lambda 捕获裸 this | 使用弱绑定 |
| IsValid 为 true 但定时器不运行 | 句柄仍保留历史值 | TimerExists |
| 关闭 Actor Tick 后 Timer 还在运行 | 两者独立调度 | 主动暂停或清除 |
| 慢动作导致技能 CD 延长 | Timer 受到游戏时间影响 | 使用合适的时间来源 |
| 游戏卡顿后瞬间受到多次伤害 | 循环定时器补触发 | 明确伤害补算规则 |
| 武器检测频率很高仍然漏判 | 同帧获取相同骨骼位置 | Sweep + 轨迹采样 |
| 对象池复用后异常回收 | 上一轮 Timer 没有清除 | 回收时主动清理 |
| 技能结束后仍触发伤害 | Timer 独立于技能业务生命周期 | EndAbility 清理 |
| Buff 最后一次伤害丢失 | 到期任务执行顺序冲突 | 按结算次数或时间轴管理 |
| 客户端冷却时间不同步 | 各端独立开始计时 | 同步服务器结束时间 |
| AI 每秒固定卡顿 | 同时注册、同时到期 | 随机首次延迟或分帧 |

---

# 二十七、UE5 定时器高频面试题及答案

以下是建议重点掌握的面试问题。

## 1. UE5 定时器的底层原理是什么？★★★★★

**参考回答：**

UE5 游戏定时器由 FTimerManager 统一管理，通过游戏线程中的 Tick 推进内部时间。

底层使用 TSparseArray 保存定时器数据，通过 FTimerHandle 定位数据，使用最小堆维护活跃定时器的到期顺序。

每帧检查堆顶定时器是否到期，到期后执行绑定的委托。单次定时器执行完毕后移除，循环定时器重新计算下一次到期时间并加入堆中。

此外，还使用 PendingTimerSet、PausedTimerSet 和 ObjectToTimers 等结构管理等待激活、暂停和对象绑定关系。

---

## 2. UE5 定时器是否会创建独立线程？★★★★★

不会。

普通 Gameplay Timer 在游戏线程执行，由 FTimerManager::Tick 驱动。

如果定时器回调执行了大量计算、同步加载或者阻塞操作，同样会造成游戏线程卡顿。

---

## 3. 为什么定时器使用最小堆？★★★★★

因为定时器调度最关心的是哪个任务最先到期。

使用最小堆可以：

- O(1) 查看最早到期任务。
- O(log N) 插入活跃定时器。
- O(log N) 弹出堆顶任务。
- 避免每帧遍历所有尚未到期的任务。

尤其适合大量低频定时器的管理。

---

## 4. Timer 和 Tick 有什么区别？★★★★★

Tick 适合需要连续更新、明确执行顺序、依赖 DeltaTime 的逻辑，例如位移、旋转、动画和碰撞检测。

Timer 适合低频、延迟或者周期性任务，例如技能冷却、Buff、怪物刷新。

两者都依赖游戏帧更新，Timer 不具备独立的高精度线程调度能力。

---

## 5. 定时器间隔小于帧时间会怎么样？★★★★★

默认情况下，循环定时器可能在同一帧补执行多次。

例如 60 FPS 时，每帧约 16.67 毫秒，设置 5 毫秒循环定时器，一帧可能连续执行三到四次。

UE5.4 开始可以通过 `bMaxOncePerFrame` 限制每帧最多执行一次。

---

## 6. FTimerHandle 为什么需要 Index 和 SerialNumber？★★★★★

Index 用于快速定位定时器在底层容器中的位置。

SerialNumber 用于区分相同索引上不同生命周期的定时器。

当旧定时器删除、数组槽位被新定时器复用时，可以通过序列号避免旧句柄误操作新定时器。

---

## 7. FTimerHandle 是局部变量，函数结束后定时器还存在吗？★★★★★

存在。

TimerManager 持有实际数据，FTimerHandle 只是一个标识。

局部句柄销毁不会自动删除定时器，但后续会失去通过该句柄直接操作定时器的能力。

---

## 8. 同一个 Handle 重复 SetTimer 会发生什么？★★★★★

会清除该句柄对应的旧定时器，并创建新的定时器。

可以利用这一机制实现连招超时刷新、Buff 持续时间刷新、延迟自动保存和输入防抖。

---

## 9. Actor 销毁后 Timer 是否自动清除？★★★★★

正常绑定 UObject 成员函数的定时器可以通过 UObject 委托生命周期机制避免调用失效对象。

但普通 Lambda 捕获 `this` 不一定具备这种保护。

此外，对象池回收、技能结束和逻辑状态取消并不代表 UObject 销毁，因此商业项目通常需要主动清理定时器。

---

## 10. 定时器是否受时间膨胀影响？★★★★★

常规 World Timer 受到全局时间膨胀和游戏暂停的影响。

Actor 自身的 CustomTimeDilation 通常不会自动作用于通过 World TimerManager 创建的普通定时器。

如果需要真实时间计时，应选择真实时间来源和支持暂停期间执行的更新方式。

---

## 11. 为什么不能使用高频 Timer 实现高速武器检测？★★★★★

因为定时器回调虽然可能在同一帧执行多次，但是动画骨骼和物理世界没有同步进行多次更新。

多次检测可能读取到完全相同的位置。

应该使用前后帧武器 Socket 位置、Sweep 扫掠、多点采样、轨迹插值以及命中去重解决高速攻击漏判问题。

---

## 12. 如何优化上万个定时器？★★★★★

可以采用：

- 降低不必要的业务执行频率。
- 随机化首次执行延迟。
- 使用集中式调度管理。
- 根据距离进行更新分级。
- 使用分帧处理和每帧预算。
- 避免同一帧大量补触发。
- 及时清除无效定时器。
- 使用 Unreal Insights 定位实际瓶颈。

当业务规模足够大时，可以进一步考虑时间轮、批量数据处理或者 ECS 架构。

---

## 13. 定时器能否在自己的回调函数中清除或重新设置自己？★★★★

可以。

```cpp
void AMyCharacter::Attack()
{
    // 清除当前定时器
    GetWorldTimerManager().ClearTimer(AttackHandle);

    // 根据业务需求重新设置
    GetWorldTimerManager().SetTimer(
        AttackHandle,
        this,
        &AMyCharacter::Attack,
        2.f,
        false
    );
}
```

TimerManager 内部具有正在执行的状态跟踪，并处理回调期间发生的定时器变化。

这种方式也适合实现动态间隔的 AI 决策和技能连续释放。

---

## 14. 定时器是否会自动进行网络同步？★★★★★

不会。

服务器和客户端各自维护本地定时器。

多人游戏中，建议由服务器进行权威时间判断和业务结算，通过复制服务器结束时间，让客户端基于同步的服务器时间计算剩余冷却时间。

---

## 15. 为什么循环定时器使用原到期时间加间隔，而不是当前时间加间隔？★★★★★

这是为了减少累计时间漂移。

假设定时器每秒执行一次，但每次都晚了 0.02 秒。

如果使用：

```cpp
NextTime = CurrentTime + Rate;
```

| 次数 | 下次计划时间 |
|---|---:|
| 第 1 次实际触发 | 1.02 秒 |
| 第 2 次实际触发 | 2.04 秒 |
| 第 3 次实际触发 | 3.06 秒 |
| 第 100 次实际触发 | 102 秒 |

在每次都额外延迟 0.02 秒的假设下，误差会不断累计。

如果使用：

```cpp
NextTime = PreviousExpireTime + Rate;
```

则计划时间仍然保持：

```text
1秒、2秒、3秒、4秒、5秒……
```

即使实际回调受到帧时间影响稍有延迟，也可以尽量保持原来的时间节奏。

发生严重卡顿时，再结合周期补算处理时间误差。

---

# 二十八、最终知识点总结

建议重点记住以下内容。

| 核心知识点 | 必须掌握的内容 |
|---|---|
| 定时器本质 | 游戏线程驱动的时间任务调度 |
| FTimerManager | 统一管理所有定时器 |
| FTimerHandle | 索引 + 序列号 |
| FTimerData | 保存到期时间、间隔、委托与状态 |
| TSparseArray | 存储实际定时器数据 |
| ActiveTimerHeap | 最小堆管理活跃定时器 |
| PendingTimerSet | 管理等待激活的任务 |
| PausedTimerSet | 管理暂停任务 |
| ObjectToTimers | 快速定位对象绑定的定时器 |
| 时间精度 | 受到帧更新限制 |
| 高频定时器 | 可能同帧补执行多次 |
| bMaxOncePerFrame | UE5.4 新增的每帧执行限制 |
| 生命周期 | 注意 Lambda、对象池和技能取消 |
| 网络同步 | 同步服务器结束时间 |
| 性能优化 | 降频、错峰、分帧、集中管理 |
| 战斗系统 | 动画窗口使用动画通知，连续检测使用 Sweep |

**面试时最值得背下来的一段回答：**

> UE5 定时器由 FTimerManager 统一管理，在游戏线程中通过 Tick 推进内部时间。底层使用 TSparseArray 存储定时器数据，通过带有索引和序列号的 FTimerHandle 定位对象，并使用最小堆维护活跃定时器的到期顺序。每帧检查堆顶任务，到期后执行委托，循环任务重新计算到期时间并入堆。由于定时器依赖游戏帧更新，高频循环任务可能在同一帧补执行多次，因此在动作游戏中，需要根据业务场景合理选择 Timer、Tick、动画通知、物理扫掠以及 GAS 相关机制。
