# UE5 动作游戏战斗性能优化详解

以《鸣潮》这类开放世界、多人联机、即时动作战斗游戏为背景，结合 UE5、GAS、动画系统、物理碰撞、Niagara、网络同步以及引擎底层机制，详细讲解战斗性能优化。

重点面向 **UE5 中高级游戏客户端开发、战斗系统开发、社招面试**。

以下采用典型商业动作游戏架构进行分析，性能数据为教学示例，不代表《鸣潮》的实际内部实现或实测数据。

---

# 一、战斗性能优化知识体系

战斗系统是游戏中多个高消耗模块集中运行的场景。

假设一个多人战斗场景中存在：

- 3 名玩家同时释放技能。
- 30 只普通怪物。
- 1 个大型 Boss。
- 100 个持续性 Buff。
- 200 个飞行物。
- 大量刀光、爆炸、受击特效。
- 大量伤害飘字、血条。
- 多人网络同步。

这些系统可能在同一帧集中产生计算压力。

```mermaid
flowchart TD
    A[战斗性能优化]
    A --> B[CPU 优化]
    A --> C[GPU 优化]
    A --> D[内存与资源优化]
    A --> E[网络优化]

    B --> B1[技能与 GAS]
    B --> B2[动画与骨骼]
    B --> B3[碰撞与移动]
    B --> B4[AI 与寻敌]
    B --> B5[战斗 UI]

    C --> C1[Niagara 特效]
    C --> C2[透明与过度绘制]
    C --> C3[角色与阴影]
    C --> C4[屏幕后处理]

    D --> D1[对象池]
    D --> D2[异步加载]
    D --> D3[GC 与内存分配]
    D --> D4[PSO 预缓存]

    E --> E1[同步频率]
    E --> E2[技能预测]
    E --> E3[数据压缩与相关性]
```

## 1.1 核心优化模块

下面的星级表示建议的面试复习优先级。

| 模块 | 核心瓶颈 | 优化方案 | 优先级 |
|---|---|---|---|
| Tick 调度 | 大量对象每帧更新 | 事件驱动、集中管理、分帧 | ★★★★★ |
| 技能系统 | 技能实例、条件检查 | GAS 优化、按需执行 | ★★★★★ |
| Buff 系统 | 属性计算、持续效果更新 | 事件驱动、时间调度 | ★★★★★ |
| 攻击检测 | 大量 Sweep、Overlap | 碰撞过滤、窗口检测 | ★★★★★ |
| 寻敌系统 | 全场遍历、射线检测 | 空间划分、候选集过滤 | ★★★★★ |
| 骨骼动画 | 动画求值、骨骼更新 | 并行、URO、动画预算 | ★★★★★ |
| 战斗特效 | 粒子、透明、材质 | 分级、裁剪、限制过度绘制 | ★★★★★ |
| 对象管理 | Spawn、Destroy、GC | 对象池、生命周期管理 | ★★★★★ |
| 资源加载 | 首次释放技能卡顿 | 异步加载、资源预热 | ★★★★★ |
| AI | 感知、决策、寻路 | 分频、事件驱动、分帧 | ★★★★★ |
| 战斗 UI | 飘字、血条、布局更新 | 复用、集中绘制、合并表现 | ★★★★ |
| 网络同步 | RPC、属性复制 | 降低冗余、预测、相关性 | ★★★★★ |
| 多线程 | 游戏线程压力 | 数据快照、任务并行 | ★★★★★ |
| 性能分析 | 无法确定真正瓶颈 | Unreal Insights | ★★★★★ |

---

# 二、首先确定战斗性能瓶颈

这是面试中非常重要的一点。

假设面试官问：

> 战斗过程中释放大招，从 60 帧掉到了 30 帧，你会如何优化？

首先应该定位瓶颈。

## 2.1 帧率与时间预算

| 目标帧率 | 每帧时间预算 |
|---|---:|
| 30 FPS | 33.33 ms |
| 45 FPS | 22.22 ms |
| 60 FPS | 16.67 ms |
| 90 FPS | 11.11 ms |
| 120 FPS | 8.33 ms |

假设目标是 60 FPS，那么每帧只有 16.67ms。

UE5 中主要关注以下线程。

| 线程 | 中文名称 | 战斗中的主要工作 |
|---|---|---|
| Game Thread | 游戏线程 | 技能、AI、GAS、移动、碰撞查询 |
| Render Thread | 渲染线程 | 组织渲染指令、可见性处理 |
| RHI Thread | 渲染硬件接口线程 | 提交底层图形 API 指令 |
| Worker Thread | 工作线程 | 并行动画、异步任务 |
| GPU | 图形处理器 | 角色、粒子、阴影、后处理 |

由于流水线并行执行，稳定状态下帧时间可以粗略理解为：

\[
T_{Frame}\approx \max(T_{Game},T_{Render},T_{RHI},T_{GPU})
\]

实际还会受到线程等待、同步、帧率限制、垂直同步等因素影响。

### 场景一：CPU 瓶颈

| 性能指标 | 耗时 |
|---|---:|
| Game | **25 ms** |
| Draw | 10 ms |
| GPU | 12 ms |
| Frame | 约 25 ms |

此时帧率约为 40 FPS。

优先排查：

- 技能逻辑。
- GAS 属性计算。
- AI。
- 骨骼动画。
- 攻击检测。
- 角色移动。
- 大量对象创建。

此时单纯降低分辨率，收益通常有限。

### 场景二：GPU 瓶颈

| 性能指标 | 耗时 |
|---|---:|
| Game | 9 ms |
| Draw | 11 ms |
| GPU | **30 ms** |
| Frame | 约 30 ms |

优先排查：

- 大招透明特效。
- 粒子过度绘制。
- 动态阴影。
- 屏幕空间后处理。
- 角色复杂材质。
- 特效动态光源。

### 场景三：偶发卡顿

平时稳定 60 FPS，第一次释放大招时突然卡顿 150ms，之后恢复正常。

优先排查：

- 同步资源加载。
- PSO 创建及编译。
- Niagara 首次初始化。
- 大量 Actor、Component 创建。
- GC 垃圾回收。
- 渲染资源初始化。

这类问题通常需要直接检查卡顿帧的时间线。

---

## 2.2 UE5 常用性能分析命令

```cpp
stat fps              // 查看帧率
stat unit             // 查看各线程耗时
stat unitgraph        // 线程耗时曲线

stat game             // 游戏线程性能
stat anim             // 动画性能
stat ai               // AI 性能
stat collision        // 碰撞相关统计
stat physics          // 物理性能

stat gpu              // GPU 各阶段耗时
stat scenerendering   // 场景渲染统计
stat rhi              // 渲染硬件接口统计

stat slate            // UI 性能
stat memory           // 内存统计
stat net              // 网络统计

ProfileGPU            // GPU 性能分析
```

部分统计组和 GPU 分析命令的可用性及输出形式取决于 UE 版本、平台和构建配置。

## 2.3 Unreal Insights 精确定位

实际项目中，建议给战斗模块添加自定义性能埋点。

```cpp
#include "ProfilingDebugging/CpuProfilerTrace.h"

void UCombatComponent::TickCombat(float DeltaTime)
{
    TRACE_CPUPROFILER_EVENT_SCOPE(Combat_Tick);

    {
        TRACE_CPUPROFILER_EVENT_SCOPE(Combat_TargetSearch);

        // 更新战斗目标
        UpdateTarget();
    }

    {
        TRACE_CPUPROFILER_EVENT_SCOPE(Combat_HitDetection);

        // 攻击检测
        UpdateHitDetection();
    }

    {
        TRACE_CPUPROFILER_EVENT_SCOPE(Combat_Damage);

        // 伤害计算
        UpdateDamage();
    }
}
```

在 Unreal Insights 中就可以分别查看各模块的执行时间、调用次数、父子调用关系以及线程等待情况。

还可以使用 Memory Insights 分析内存分配，Networking Insights 分析网络流量。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/timing-insights-in-unreal-engine?utm_source=chatgpt.com)

例如采样得到以下结果。

| 模块 | 单帧耗时 | 调用次数 |
|---|---:|---:|
| 动画更新 | 5.2 ms | 60 |
| 攻击检测 | 4.3 ms | 800 |
| AI 决策 | 3.8 ms | 100 |
| GAS 伤害计算 | 2.5 ms | 300 |
| 伤害飘字 | 1.8 ms | 200 |
| 其他逻辑 | 5.0 ms | — |

此时应该优先检查动画、攻击检测与 AI 的调用规模。

尤其要注意区分：

- Inclusive Time，包含子函数的总耗时。
- Exclusive Time，函数自身耗时。
- Instance Count，调用次数。
- Wait Time，线程等待时间。

一个函数自身只耗时 0.01ms，如果每帧调用 1000 次，就会累计到 10ms。

---

# 三、战斗 Tick 性能优化

★★★★★

这是战斗系统最基础、最常见的优化方向。

## 3.1 为什么大量 Tick 会造成性能问题？

假设有 100 个怪物，每个怪物拥有以下组件。

| 组件 | 每帧执行次数 |
|---|---:|
| CombatComponent | 100 |
| BuffComponent | 100 |
| TargetComponent | 100 |
| AIComponent | 100 |
| MovementComponent | 100 |
| HealthComponent | 100 |
| WeaponComponent | 100 |
| SkillComponent | 100 |

每帧就有 800 次组件更新。

60 FPS 下：

\[
800\times60=48000
\]

每秒执行 48000 次组件 Tick。

除了具体业务逻辑，还存在：

- Tick 任务调度。
- 虚函数调用。
- 对象指针访问。
- CPU Cache Miss，缓存未命中。
- Tick 依赖管理。
- 无效条件判断。

## 3.2 优化一：事件驱动

### 优化前

```cpp
void UHealthComponent::TickComponent(...)
{
    // 每帧检查死亡
    if (Health <= 0)
    {
        Die();
    }

    // 每帧更新血条
    UpdateHealthBar();
}
```

即使角色没有受到伤害，也会每帧执行。

### 优化后

```cpp
void UHealthComponent::SetHealth(float NewHealth)
{
    const float OldHealth = Health;

    Health = FMath::Clamp(NewHealth, 0.f, MaxHealth);

    if (OldHealth != Health)
    {
        // 血量发生变化时才通知 UI
        OnHealthChanged.Broadcast(Health);
    }

    if (OldHealth > 0.f && Health <= 0.f)
    {
        // 只在进入死亡状态时执行
        Die();
    }
}
```

适合事件驱动的系统：

| 系统 | 触发事件 |
|---|---|
| 血条 | 血量变化 |
| 死亡 | 血量降到 0 |
| 霸体 | GameplayTag 变化 |
| 技能图标 | 技能状态改变 |
| Buff 图标 | Buff 添加、移除 |
| AI 仇恨 | 受到攻击 |
| 连招 | 输入事件、连招窗口开启 |
| 攻击检测 | 攻击有效窗口开启 |

---

## 3.3 优化二：按需开启 Tick

例如武器攻击检测。

角色绝大部分时间都没有处于攻击有效期，因此可以在攻击窗口开启时启用 Tick。

```cpp
UWeaponTraceComponent::UWeaponTraceComponent()
{
    PrimaryComponentTick.bCanEverTick = true;

    // 默认关闭 Tick
    PrimaryComponentTick.bStartWithTickEnabled = false;
}

void UWeaponTraceComponent::BeginAttack()
{
    // 清空本次攻击的命中记录
    HitActors.Reset();

    // 记录攻击开始时的武器位置
    CacheWeaponPositions();

    SetComponentTickEnabled(true);
}

void UWeaponTraceComponent::EndAttack()
{
    SetComponentTickEnabled(false);

    HitActors.Reset();
}
```

注意以下情况也需要关闭检测：

- 技能被打断。
- 角色死亡。
- Montage 异常停止。
- 技能取消。
- 武器切换。
- Actor 回收到对象池。

不能只依赖正常播放结束时的动画通知。

---

## 3.4 优化三：降低非关键逻辑执行频率

```cpp
// 每 0.2 秒更新一次
SetComponentTickInterval(0.2f);
```

不同逻辑应该使用不同的更新频率。

| 战斗逻辑 | 示例更新频率 | 原因 |
|---|---:|---|
| 玩家输入 | 每帧 | 保证响应速度 |
| 玩家移动 | 每模拟步 | 保证移动精度 |
| 近战攻击检测 | 有效窗口内按需采样 | 避免漏判 |
| 完美闪避 | 精确时间窗口 | 保证判定准确 |
| 普通怪物技能选择 | 5～10Hz | 无需每帧重新选择 |
| 远处怪物寻敌 | 1～5Hz | 降低无效查询 |
| 仇恨排序 | 事件驱动或低频 | 仇恨变化有限 |
| 远处角色动画 | 10～30Hz | 表现允许降级 |
| 伤害持续效果 | 按配置周期 | 保持规则一致 |

这些频率仅作为初始调优参考，最终需要结合战斗节奏、设备和性能测试确定。

**核心原则是保证关键判定的时间精度，优先减少不需要实时响应的计算。**

---

## 3.5 优化四：分帧更新

假设有 100 个怪物，每 0.2 秒执行一次 AI 决策。

如果所有怪物同时创建，并在同一时刻更新，就可能出现周期性卡顿。

| 帧 | 未分帧 | 分帧后 |
|---|---:|---:|
| 第 1 帧 | 100 | 10 |
| 第 2 帧 | 0 | 10 |
| 第 3 帧 | 0 | 10 |
| 第 4 帧 | 0 | 10 |
| … | … | … |
| 第 10 帧 | 0 | 10 |

简单的轮询实现：

```cpp
void UCombatManager::UpdateEnemyAI()
{
    TRACE_CPUPROFILER_EVENT_SCOPE(Combat_AIUpdate);

    const int32 Num = Enemies.Num();

    if (Num == 0)
    {
        return;
    }

    // 每帧最多更新 10 个敌人
    const int32 Count = FMath::Min(10, Num);

    for (int32 i = 0; i < Count; ++i)
    {
        const int32 Index = CurrentIndex % Num;

        if (AEnemy* Enemy = Enemies[Index].Get())
        {
            Enemy->UpdateCombatDecision();
        }

        CurrentIndex = (CurrentIndex + 1) % Num;
    }
}
```

实际项目还需要处理：

- 更新过程中敌人列表发生变化。
- 不同设备帧率不同。
- 不同怪物的重要程度不同。
- 某个怪物单次决策耗时过高。

更完善的方案是采用**时间预算 + 优先级队列 + 最长等待时间**。

例如每帧给普通怪物决策分配 1ms，超过预算的低优先级任务推迟到下一帧，同时避免某个 AI 长期得不到更新。

### 哪些操作不能随意分帧？

- 伤害结算。
- 技能消耗。
- 无敌判定。
- 弹反判定。
- 死亡判定。
- 攻击打断。
- 关键网络校验。

否则可能改变战斗结果。

---

# 四、技能系统与 GAS 性能优化

★★★★★

## 4.1 一次技能释放有哪些消耗？

典型的 GAS 技能执行过程可以简化为：

```mermaid
flowchart TD
    A[玩家输入] --> B[TryActivateAbility]
    B --> C[CanActivateAbility]
    C --> D[检查 Tag、消耗、冷却]
    D --> E[ActivateAbility]
    E --> F[CommitAbility]
    F --> G[播放 Montage]
    G --> H[攻击窗口开启]
    H --> I[碰撞与命中检测]
    I --> J[构造 GameplayEffectSpec]
    J --> K[应用 GameplayEffect]
    K --> L[属性与状态变化]
    L --> M[GameplayCue 与 UI]
    M --> N[EndAbility]
```

这是典型项目执行流程，实际调用顺序由具体能力实现决定。例如 `CommitAbility()` 通常由技能代码主动调用。

一次普通攻击的消耗可能很小。

但一个多段 AOE 技能，可能瞬间执行大量伤害计算。

假设：

- 3 名玩家。
- 每人释放 10 段攻击。
- 每段攻击命中 20 个敌人。

那么：

\[
3\times10\times20=600
\]

会产生 600 次有效命中。

每次命中还可能触发：

- 伤害 GE。
- 暴击判断。
- 属性捕获。
- 护盾计算。
- Buff 触发。
- 吸血。
- 受击动画。
- 特效。
- 飘字。
- 网络同步。

这就是战斗性能容易出现瞬时峰值的原因。

---

## 4.2 GameplayAbility 实例化策略优化

GAS 的技能实例化策略直接影响对象创建、内存使用和运行状态管理。

| 策略 | 含义 | 性能特点 |
|---|---|---|
| NonInstanced | 使用类默认对象 CDO 执行 | 对实例状态限制较多，需要关注版本支持 |
| InstancedPerActor | 每个拥有者维护对应能力实例 | 可重复使用，适合大量常规技能 |
| InstancedPerExecution | 每次激活创建新实例 | 支持独立执行状态，创建与回收成本更高 |

例如普通攻击。

```cpp
UGA_NormalAttack::UGA_NormalAttack()
{
    InstancingPolicy =
        EGameplayAbilityInstancingPolicy::InstancedPerActor;
}
```

适合使用 `InstancedPerActor` 的场景：

- 普通攻击。
- 闪避。
- 跳跃。
- 格挡。
- 常规角色技能。

需要同时存在多个独立执行实例的技能，可以考虑 `InstancedPerExecution`。

例如多个需要独立管理生命周期的并发能力。

### 注意

复用技能实例时，必须清理上一次执行留下的数据。

```cpp
void UGA_NormalAttack::ResetAttackState()
{
    HitActors.Reset();

    ComboIndex = 0;

    bCanCancel = false;

    bAttackWindowOpen = false;
}
```

否则可能出现上一次攻击命中过的敌人，本次攻击无法再次命中的问题。

---

## 4.3 减少 GameplayAbility 的每帧轮询

例如每帧检查是否进入眩晕状态。

```cpp
// 不推荐每个技能每帧检查
if (ASC->HasMatchingGameplayTag(StunTag))
{
    CancelCurrentSkill();
}
```

可以使用 GameplayTag 变化事件。

```cpp
ASC->RegisterGameplayTagEvent(
    StunTag,
    EGameplayTagEventType::NewOrRemoved
).AddUObject(
    this,
    &UCombatComponent::OnStunChanged
);
```

```cpp
void UCombatComponent::OnStunChanged(
    FGameplayTag Tag,
    int32 NewCount)
{
    if (NewCount > 0)
    {
        // 进入眩晕状态
        CancelInterruptibleAbilities();
    }
    else
    {
        // 恢复行动能力
        RestoreCombatState();
    }
}
```

`NewOrRemoved` 适合只关心 Tag 是否存在的情况。

如果关心具体层数变化，可以使用 `AnyCountChange`。

组件重新初始化、切换角色或回收时，还需要解除旧委托，避免重复绑定。

---

## 4.4 GameplayEffect 伤害计算优化

典型的伤害计算过程涉及：

```mermaid
flowchart LR
    A[攻击者属性] --> C[伤害计算]
    B[防御者属性] --> C
    C --> D[抗性与暴击]
    D --> E[护盾与生命值]
    E --> F[触发后续事件]
```

如果每次伤害都进行以下操作，消耗就会逐渐放大：

- 动态查找伤害配置。
- 重复查找 ASC。
- 重复构造 Tag。
- 重复计算攻击者固定属性。
- 创建大量临时数组。
- 重复查询相同 Buff。
- 为每种表现额外应用 GE。

### 优化方法

#### ① 缓存稳定引用

```cpp
// 初始化或角色绑定时获取
CachedASC =
    UAbilitySystemGlobals::GetAbilitySystemComponentFromActor(
        GetOwner()
    );
```

需要在角色重生、Avatar 切换、ASC 更新时重新绑定。

#### ② 使用属性变化事件

```cpp
ASC->GetGameplayAttributeValueChangeDelegate(
    UCombatAttributeSet::GetHealthAttribute()
).AddUObject(
    this,
    &UCombatComponent::OnHealthChanged
);
```

血量发生变化时再更新相关逻辑。

#### ③ 区分可缓存属性与实时属性

假设技能伤害公式为：

\[
Damage=Attack\times SkillRate\times DefenseRate
\times CriticalRate
\]

| 数据 | 是否适合缓存 |
|---|---|
| 技能配置倍率 | 适合 |
| 技能基础参数 | 适合 |
| 固定元素类型 | 适合 |
| 释放时锁定的攻击力 | 取决于快照规则 |
| 当前敌人防御 | 通常需要按目标计算 |
| 当前护盾 | 实时计算 |
| 当前无敌状态 | 实时检查 |
| 每段暴击 | 根据技能规则计算 |

GAS 中需要特别关注属性捕获的 Snapshot（快照）机制。

例如一个持续 10 秒的火焰领域，设计上可能要求锁定释放时攻击力，也可能要求实时受到攻击力 Buff 影响。

**缓存方式必须符合技能设计规则。**

#### ④ 避免重复的表现逻辑

例如一次伤害同时触发：

- 火焰特效。
- 音效。
- 受击闪白。
- 镜头震动。
- 伤害飘字。

这些表现可以通过 GameplayCue 或项目表现系统集中分发。

GameplayCue 适合视觉和声音等表现事件，关键伤害与状态必须由可靠的游戏逻辑维护。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/understanding-the-unreal-engine-gameplay-ability-system?lang=en-US\&utm_source=chatgpt.com)

---

# 五、Buff 系统性能优化

★★★★★

## 5.1 大量 Buff 的问题

假设有 100 个怪物，每个怪物有 20 个 Buff。

总计：

\[
100\times20=2000
\]

如果每个 Buff 每帧更新，那么 60 FPS 下，每秒需要执行 120000 次更新。

```cpp
// 简化的低效实现
for (FBuffData& Buff : ActiveBuffs)
{
    Buff.RemainingTime -= DeltaTime;

    Buff.Update(DeltaTime);

    if (Buff.RemainingTime <= 0)
    {
        RemoveBuff(Buff);
    }
}
```

除了性能问题，在遍历过程中直接删除元素还可能导致迭代器失效。

## 5.2 根据 Buff 类型选择更新方式

| Buff 类型 | 示例 | 推荐实现 |
|---|---|---|
| 固定属性 Buff | 攻击力提高 20% | 添加和移除时处理 |
| 持续伤害 | 每秒扣血 | 周期执行 |
| 持续回血 | 每秒恢复生命 | 周期执行 |
| 被动触发 | 受击后回血 | 监听伤害事件 |
| 状态 Buff | 霸体、眩晕 | GameplayTag |
| 限时 Buff | 10 秒后结束 | 到期调度 |
| 条件 Buff | 低血量增加攻击 | 监听属性变化 |
| 光环 Buff | 范围内增益 | 范围事件或低频检测 |

GAS 已经提供持续时间、周期效果、属性聚合以及 Tag 等能力，优先利用现有机制，避免再实现一套重复的每帧轮询系统。

## 5.3 大规模自定义 Buff 调度

如果项目自行实现大量定时效果，可以考虑：

- 最小堆。
- 时间轮。
- 集中计时器。
- 到期事件队列。

### 最小堆 Min Heap

按照下一次执行时间排序。

| Buff | 下次触发时间 |
|---|---:|
| 中毒 | 10.1s |
| 燃烧 | 10.3s |
| 回血 | 11.0s |
| 攻击提升结束 | 15.0s |

每次只检查最早需要处理的事件。

```cpp
// 示意伪代码
while (!EventHeap.IsEmpty())
{
    const FBuffEvent& Event = EventHeap.Top();

    // 最早的事件都没到时间
    if (Event.ExecuteTime > CurrentTime)
    {
        break;
    }

    FBuffEvent Pending = EventHeap.Pop();

    // 检查 Buff 是否仍有效
    if (IsBuffEventValid(Pending))
    {
        ExecuteBuffEvent(Pending);
    }
}
```

复杂度对比：

| 实现 | 无事件到期时 | 添加事件 | 取出到期事件 |
|---|---:|---:|---:|
| 全量遍历 | O(N) | O(1) 均摊 | 依赖容器 |
| 最小堆 | O(1) | O(log N) | O(log N) |
| 时间轮 | 通常接近 O(1) 加当前槽开销 | 通常 O(1) | 与当前槽事件数有关 |

还需要考虑：

- Buff 被提前驱散。
- Buff 刷新持续时间。
- Buff 层数变化。
- 时间膨胀。
- 游戏暂停。
- 掉帧后的周期补算。
- 同一时间大量 Buff 到期。

### 面试常见追问

**1000 个 Buff 同时到期，使用时间轮能完全解决卡顿吗？**

不能。

时间轮主要减少查找和调度成本。如果 1000 个 Buff 确实需要同时执行复杂逻辑，执行成本仍然存在。

可以进一步优化：

- 合并重复属性刷新。
- 合并 UI 更新。
- 减少重复委托广播。
- 缓存可复用的计算数据。
- 分帧处理不影响战斗结果的表现。

---

# 六、攻击检测与碰撞优化

★★★★★

这是动作游戏战斗开发中非常核心的内容。

## 6.1 常用攻击检测方式

| 检测方式 | 中文含义 | 适用场景 |
|---|---|---|
| LineTrace | 射线检测 | 枪械、视野遮挡 |
| SphereTrace | 球体扫掠 | 刀剑、拳头 |
| BoxTrace | 盒体扫掠 | 宽范围斩击 |
| CapsuleTrace | 胶囊体扫掠 | 突刺、冲刺 |
| Overlap | 重叠查询 | 范围技能、爆炸 |
| Component Overlap | 组件重叠事件 | 持续触发区域 |
| 数学几何检测 | 距离、扇形、矩形 | 批量范围筛选 |

实际性能与查询范围、碰撞体复杂度、场景密度、返回结果数量等因素有关。

---

## 6.2 碰撞检测底层流程

结合 Chaos 物理系统，可以将一次场景查询简化理解为：

```mermaid
flowchart TD
    A[发起 Sweep 或 Overlap]
    A --> B[Broad Phase 粗检测]
    B --> C[空间加速结构筛选候选物体]
    C --> D[碰撞通道及查询过滤]
    D --> E[Narrow Phase 精细检测]
    E --> F[几何体相交计算]
    F --> G[生成命中结果]
    G --> H[战斗逻辑处理]
```

实际实现中，过滤可能发生在多个阶段。

性能消耗主要来自：

1. 查询次数。
2. 查询覆盖空间。
3. 空间内候选物体数量。
4. 碰撞几何体复杂度。
5. 命中结果数量。
6. 命中后的业务逻辑。

优化这些因素通常比单纯替换某个碰撞 API 更有效。

---

## 6.3 优化一：仅在攻击有效窗口检测

例如一个普通攻击动画持续 1 秒。

| 时间 | 动作阶段 | 是否检测 |
|---|---|---|
| 0～0.3s | 前摇 | 否 |
| 0.3～0.5s | 攻击有效期 | 是 |
| 0.5～1.0s | 后摇 | 否 |

假设每帧执行 5 次 SphereSweep。

60 FPS 下：

全程检测：

\[
60\times5=300
\]

仅攻击窗口检测：

\[
60\times0.2\times5=60
\]

理论查询次数减少 80%。

可以通过：

- AnimNotifyState。
- 技能时间轴。
- Montage 事件。
- GAS AbilityTask。
- 自定义战斗帧系统。

控制攻击窗口开启与关闭。

需要处理某一帧直接跨过整个攻击窗口的情况，尤其是在低帧率、高攻速和时间缩放下。

---

## 6.4 优化二：独立碰撞通道

例如创建专门的攻击检测通道 `WeaponTrace`。

| 碰撞对象 | WeaponTrace 响应 |
|---|---|
| 敌人受击盒 | Overlap |
| 自身 | Ignore |
| 无关装饰物 | Ignore |
| 草地 | Ignore |
| 掉落物 | Ignore |
| 技能特效 | Ignore |
| 阻挡攻击的墙壁 | Block |
| 允许穿透的物体 | Ignore 或 Overlap |

这样可以减少无关碰撞结果。

### C++ 示例

```cpp
void UWeaponTraceComponent::TraceWeapon(
    const FVector& Start,
    const FVector& End)
{
    TRACE_CPUPROFILER_EVENT_SCOPE(Combat_WeaponSweep);

    FCollisionQueryParams Params(
        SCENE_QUERY_STAT(WeaponTrace),
        false,       // 使用简单碰撞
        GetOwner()   // 忽略自身
    );

    // 复用数组内存
    TraceHits.Reset();

    GetWorld()->SweepMultiByChannel(
        TraceHits,
        Start,
        End,
        FQuat::Identity,
        ECC_GameTraceChannel1, // 项目配置的武器通道
        FCollisionShape::MakeSphere(8.f),
        Params
    );

    // 即使没有 Blocking Hit，也可能存在 Overlap
    for (const FHitResult& Hit : TraceHits)
    {
        AActor* Target = Hit.GetActor();

        if (!IsValid(Target))
        {
            continue;
        }

        if (!IsEnemy(Target))
        {
            continue;
        }

        if (HitActors.Contains(Target))
        {
            continue;
        }

        // 本段攻击已经命中
        HitActors.Add(Target);

        ApplyCombatHit(Target, Hit);
    }
}
```

其中 `TraceHits` 和 `HitActors` 可以作为组件成员维护。示例假设命中回调不会重入并修改当前查询数组。

### 一个容易踩坑的细节

```cpp
if (GetWorld()->SweepMultiByChannel(...))
{
    ProcessHits();
}
```

这种写法可能漏掉敌人。

因为 `SweepMultiByChannel()` 的返回值表示是否存在 Blocking Hit。当全部结果都是 Overlap 时，返回值可能是 `false`，但结果数组仍然包含有效目标。

另外，该接口会在最近的阻挡命中处终止后续检测。需要穿透多个敌人时，应正确配置敌人和墙体的碰撞响应。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/UWorld/SweepMultiByChannel?application_version=5.5\&utm_source=chatgpt.com)

---

## 6.5 优化三：简单碰撞代替复杂碰撞

角色战斗通常会用到：

- Capsule，胶囊体。
- Sphere，球体。
- Box，盒体。
- Physics Asset，物理资产中的简单碰撞体。

例如 Boss 可以设置：

| 身体部位 | 碰撞体 |
|---|---|
| 头部 | Sphere |
| 身体 | Capsule |
| 左手 | Capsule |
| 右手 | Capsule |
| 尾巴 | 多段 Capsule |
| 弱点 | Sphere |

普通小怪可以只保留身体受击盒。

大型 Boss 才需要更精细的分部位判定。

```cpp
Params.bTraceComplex = false;
```

对于需要可靠部位伤害、弱点破坏的情况，使用专门的简单受击体通常更便于控制成本和判定范围。

---

## 6.6 优化四：武器轨迹自适应采样

这是动作游戏面试中的重点。

假设角色挥舞一把长剑，在两个采样时刻之间旋转了 120°。

如果直接使用上一帧刀尖位置和当前帧刀尖位置进行一次直线 Sweep，就可能漏掉圆弧经过的敌人。

下面以刀尖旋转半径 200cm、扫掠半径 8cm、目标受击半径 8cm 为例，可以调整采样次数观察漏判和误差。



### 数学原理

假设刀尖绕固定中心旋转，旋转半径为 \(R\)，旋转角度为 \(\theta\)。

用直线代替圆弧时，最大误差为：

\[
E=R\left(1-\cos\frac{\theta}{2}\right)
\]

如果分成 N 段检测：

\[
E=R\left(1-\cos\frac{\theta}{2N}\right)
\]

因此可以通过控制最大误差，动态计算检测次数。

```cpp
int32 CalculateSweepCount(
    float Radius,
    float AngleRad,
    float MaxError)
{
    if (Radius <= KINDA_SMALL_NUMBER ||
        MaxError <= 0.f)
    {
        return 1;
    }

    const float CosValue = FMath::Clamp(
        1.f - MaxError / Radius,
        -1.f,
        1.f
    );

    // 每一段允许的最大旋转角度
    const float MaxAngle =
        2.f * FMath::Acos(CosValue);

    if (MaxAngle <= KINDA_SMALL_NUMBER)
    {
        return 8;
    }

    // 限制最坏情况下的查询次数
    return FMath::Clamp(
        FMath::CeilToInt(
            FMath::Abs(AngleRad) / MaxAngle
        ),
        1,
        8
    );
}
```

实际应用中：

- 低速挥剑，减少采样。
- 高速挥剑，增加采样。
- 长武器，适当增加采样。
- 短武器，适当减少采样。
- 低帧率，增加时间区间内的采样。

注意，达到采样次数上限后，最大误差可能超过目标值，需要根据技能设计增加保守碰撞范围或采用其他方案。

### 为什么直接对两个刀尖位置进行 Lerp 不行？

因为：

```cpp
FVector::Lerp(Start, End, Alpha);
```

仍然是在原来的直线上插值。

即使插值 100 次，也无法还原真实挥剑圆弧。

更合理的方式包括：

- 对旋转进行四元数插值。
- 根据武器局部坐标重建采样点。
- 预烘焙动画中的武器轨迹。
- 根据技能时间轴采样武器位置。

对于真实的复杂骨骼动画，旋转中心也可能移动，因此上面的圆弧公式主要用于理解和估算误差。

---

## 6.7 优化五：避免重复命中

假设一个敌人拥有 10 个受击碰撞体。

一次攻击可能返回多个 `FHitResult`。

如果全部进行伤害结算，就会重复扣血。

```cpp
TSet<TWeakObjectPtr<AActor>> HitActors;
```

```cpp
if (HitActors.Contains(Target))
{
    return;
}

HitActors.Add(Target);

ApplyDamage(Target);
```

不同技能需要不同的去重规则。

| 技能类型 | 去重依据 |
|---|---|
| 普通挥剑 | 攻击实例 + 目标 |
| 三段连击 | 攻击实例 + 段数 + 目标 |
| 持续火焰 | 目标 + 下次允许命中时间 |
| 多部位 Boss | 攻击实例 + 目标 + 部位 |
| 穿透箭 | 飞行物实例 + 目标 |
| 旋转攻击 | 目标 + 命中间隔 |

小规模命中集合也可以使用预分配的 `TArray` 进行线性查找，避免哈希容器额外开销。应结合实际命中数量测试。

---

# 七、AOE 技能与寻敌系统优化

★★★★★

## 7.1 避免全场遍历

低效实现：

```cpp
TArray<AActor*> Enemies;

UGameplayStatics::GetAllActorsOfClass(
    GetWorld(),
    AEnemy::StaticClass(),
    Enemies
);

for (AActor* Enemy : Enemies)
{
    CheckTarget(Enemy);
}
```

如果有 1000 个敌人，每个敌人都需要查找其他目标，最坏情况下可能形成：

\[
O(N^2)
\]

即 100 万级别的候选关系。

## 7.2 建立战斗单位管理器

```mermaid
flowchart TD
    A[CombatWorldSubsystem]
    A --> B[玩家集合]
    A --> C[怪物集合]
    A --> D[空间索引]
    A --> E[技能与飞行物集合]
    D --> F[查询附近单位]
    F --> G[阵营与状态过滤]
    G --> H[距离与角度过滤]
    H --> I[遮挡检测及目标评分]
```

可以使用：

- `UWorldSubsystem` 管理场景战斗对象。
- 阵营分类。
- 空间哈希。
- 均匀网格。
- 四叉树。
- 引擎现有碰撞场景查询。

对于一般规模的动作游戏，首先评估 Chaos 的空间查询是否已经满足需求，避免维护重复空间索引。

### 空间网格示例

假设地图被划分为多个网格，每个网格边长 10 米。

技能半径只有 8 米，就只需查询其范围覆盖的附近网格。

```cpp
FIntPoint GetGridIndex(const FVector& Position)
{
    constexpr float CellSize = 1000.f; // 10 米

    return FIntPoint(
        FMath::FloorToInt(Position.X / CellSize),
        FMath::FloorToInt(Position.Y / CellSize)
    );
}
```

场景疏密不均时，需要进一步评估网格尺寸、更新成本和热点区域退化问题。

---

## 7.3 先进行便宜的检测，再进行昂贵的检测

推荐的寻敌筛选流程：

| 顺序 | 检测内容 | 示例剩余数量 |
|---|---|---:|
| 1 | 局部空间查询 | 100 |
| 2 | 阵营过滤 | 60 |
| 3 | 死亡、不可选中过滤 | 45 |
| 4 | 距离过滤 | 20 |
| 5 | 角度过滤 | 8 |
| 6 | 目标评分 | 3 个优先候选 |
| 7 | 遮挡射线检测 | 1 个有效目标 |

如果要求找到最高评分的可见目标，应按评分继续检查后续候选，直到满足条件或达到项目允许的查询预算。

### 距离检测优化

```cpp
// 无需计算真实距离时，使用距离平方
const float DistanceSq =
    FVector::DistSquared(
        OwnerLocation,
        TargetLocation
    );

if (DistanceSq > AttackRange * AttackRange)
{
    return false;
}
```

### 扇形攻击检测

```cpp
bool IsInAttackSector(
    const FVector& Origin,
    const FVector& Forward,
    const FVector& Target,
    float Range,
    float HalfAngle)
{
    const FVector Delta = Target - Origin;

    // 第一步，距离过滤
    if (Delta.SizeSquared2D() > Range * Range)
    {
        return false;
    }

    // 第二步，方向过滤
    const FVector Direction =
        Delta.GetSafeNormal2D();

    const float Dot = FVector::DotProduct(
        Forward.GetSafeNormal2D(),
        Direction
    );

    const float CosThreshold =
        FMath::Cos(
            FMath::DegreesToRadians(HalfAngle)
        );

    return Dot >= CosThreshold;
}
```

固定角度的余弦值可以提前计算。

实际技能还需要处理高度差、目标碰撞半径以及目标与攻击者重合的情况。

### 为什么使用点积？

\[
A\cdot B=|A||B|\cos\theta
\]

当两个方向均已归一化时：

\[
A\cdot B=\cos\theta
\]

因此直接比较余弦值即可，通常无需调用 `Acos()` 计算实际角度。

---

# 八、骨骼动画性能优化

★★★★★

动作游戏中，骨骼动画往往是 CPU 性能优化的重点。

## 8.1 动画系统的主要消耗

```mermaid
flowchart TD
    A[动画更新 Update] --> B[状态机与动画蓝图]
    B --> C[BlendSpace 与 Montage]
    C --> D[动画求值 Evaluate]
    D --> E[姿势混合]
    E --> F[IK 与骨骼控制]
    F --> G[骨骼变换刷新]
    G --> H[Socket 与物理资产更新]
    H --> I[渲染蒙皮]
```

可能包含：

- AnimInstance 更新。
- AnimGraph 动画图。
- 状态机切换。
- Montage 混合。
- AimOffset 瞄准偏移。
- Foot IK 脚部 IK。
- Control Rig。
- 骨骼空间转换。
- 物理动画。
- 布料模拟。

一个角色可能消耗很低，但当几十个角色同时存在时，累计开销会非常明显。

---

## 8.2 动画多线程优化

UE5 支持将满足条件的动画更新与求值工作放到工作线程。

```cpp
void UCombatAnimInstance::NativeThreadSafeUpdateAnimation(
    float DeltaSeconds)
{
    Super::NativeThreadSafeUpdateAnimation(
        DeltaSeconds
    );

    // 使用已经安全传递的运动数据
    Speed = CachedVelocity.Size2D();

    bShouldMove = Speed > 5.f;
}
```

推荐：

- 使用 Thread Safe Update Animation。
- 使用 Property Access。
- 使用 AnimInstanceProxy 或安全的数据快照。
- 使用 Animation Fast Path。
- 减少 AnimBP Event Graph 中的复杂计算。

避免在工作线程随意访问可变的 Actor、Component 和其他 UObject。

动画的并行能力也会受到 Root Motion、动画节点以及项目配置影响，最终需要结合 Insights 检查实际执行线程。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/animation-optimization-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

---

## 8.3 URO 动画更新频率优化

URO 全称为 Update Rate Optimization，更新频率优化。

```cpp
GetMesh()->bEnableUpdateRateOptimizations = true;
```

其核心思路是根据角色的重要程度降低部分动画更新或求值频率，必要时进行姿势插值。

例如：

| 角色 | 示例动画更新频率 |
|---|---:|
| 本地玩家 | 60Hz |
| 当前战斗 Boss | 60Hz |
| 近处攻击怪物 | 30～60Hz |
| 中距离怪物 | 20～30Hz |
| 远距离怪物 | 10～15Hz |
| 背景角色 | 5～10Hz |

### 存在的问题

假设一个怪物的动画每 4 帧求值一次。

如果攻击检测依赖武器 Socket，可能出现：

- 武器位置长时间不更新。
- 敌人挥剑轨迹失真。
- 攻击判定延迟。
- 骨骼受击盒位置过期。

因此处于关键攻击窗口的角色需要提高重要性，或者使用独立的逻辑攻击轨迹。

---

## 8.4 Animation Budget Allocator

Animation Budget Allocator，动画预算分配器。

它允许项目为骨骼动画设置性能预算，根据重要性动态调整动画工作量。

例如：

- 给动画系统分配一定的 Game Thread 时间预算。
- 优先保证本地玩家和重要角色。
- 降低低优先级角色更新频率。
- 使用插值维持视觉连续性。

UE 提供了 `USkeletalMeshComponentBudgeted` 等配套机制。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-budget-allocator-in-unreal-engine?utm_source=chatgpt.com)

### 如何计算角色重要性？

可以综合考虑：

\[
Score =
W_dD+W_vV+W_cC+W_tT+W_aA
\]

其中各项表示归一化后的重要程度。

| 参数 | 含义 |
|---|---|
| D | 距离重要性 |
| V | 是否处于可见范围 |
| C | 是否处于战斗 |
| T | 是否为玩家锁定目标 |
| A | 是否正在执行关键攻击 |

例如一个距离玩家较远的 Boss，正在释放全屏攻击。

即使距离较远，也应该具有较高的战斗重要性。

---

## 8.5 Visibility Based Anim Tick Option

这是战斗服务器优化中非常容易出现问题的配置。

| 配置 | 不可见时的行为 |
|---|---|
| AlwaysTickPoseAndRefreshBones | 更新姿势并刷新骨骼变换 |
| AlwaysTickPose | 更新姿势，通常不刷新不可见骨骼变换 |
| OnlyTickMontagesAndRefreshBonesWhenPlayingMontages | 不可见时按 Montage 相关条件更新并刷新骨骼 |
| OnlyTickMontagesWhenNotRendered | 不可见时主要更新 Montage |
| OnlyTickPoseWhenRendered | 仅渲染时更新姿势 |

这些选项决定了 `TickPose` 和 `RefreshBoneTransforms` 的执行条件。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/Components/EVisibilityBasedAnimTickOption?application_version=5.5\&utm_source=chatgpt.com)

### 面试重点：Dedicated Server 不渲染角色，攻击检测怎么办？

假设服务器通过：

```cpp
GetMesh()->GetSocketLocation("WeaponTip");
```

获取武器刀尖位置。

如果服务器没有刷新骨骼变换，那么获取到的 Socket 可能是过期位置。

### 解决方案一：服务器持续刷新骨骼

```cpp
GetMesh()->VisibilityBasedAnimTickOption =
    EVisibilityBasedAnimTickOption::
        AlwaysTickPoseAndRefreshBones;
```

优点：

- 实现简单。
- 可以获取动画驱动的 Socket 位置。

缺点：

- 大量角色时服务器 CPU 消耗高。

### 解决方案二：攻击期间提高骨骼更新频率

角色进入攻击前准备阶段时恢复完整骨骼更新，攻击结束后降低频率。

需要保证首次攻击采样前已经获得正确骨骼姿势。

### 解决方案三：预烘焙攻击轨迹

将武器轨迹提前保存到技能配置中。

```cpp
struct FWeaponTrajectorySample
{
    float Time;

    FVector WeaponRoot;

    FVector WeaponMiddle;

    FVector WeaponTip;
};
```

运行时根据技能时间和角色逻辑变换，计算武器世界空间位置。

```cpp
const FVector WorldTip =
    CharacterTransform.TransformPosition(
        Sample.WeaponTip
    );
```

优点：

- 降低服务器骨骼动画依赖。
- 更容易控制判定精度。
- 适合逻辑验证与回放。
- 便于进行攻击轨迹分段采样。

缺点：

- 需要轨迹烘焙工具。
- 动画修改后需要重新生成数据。
- Motion Warping、动态 IK、武器长度变化等需要额外适配。

这是值得重点掌握的商业项目设计方案。

---

# 九、角色移动与物理优化

★★★★★

## 9.1 CharacterMovementComponent 为什么比较耗性能？

UE5 的 `UCharacterMovementComponent` 包含大量功能。

典型调用结构可以简化为：

```mermaid
flowchart TD
    A[TickComponent] --> B[PerformMovement]
    B --> C[StartNewPhysics]
    C --> D[PhysWalking]
    C --> E[PhysFalling]
    C --> F[PhysCustom]
    D --> G[CalcVelocity]
    D --> H[FindFloor]
    D --> I[MoveAlongFloor]
    I --> J[碰撞扫掠]
    J --> K[StepUp 或 SlideAlongSurface]
```

每个角色可能进行：

- 地面检测。
- 速度计算。
- 移动 Sweep。
- 台阶检测。
- 斜坡处理。
- 滑动处理。
- 穿透修正。
- Root Motion 处理。
- 网络预测与重演。

如果场景中有 200 个完整的 `ACharacter`，移动系统就可能带来明显的 CPU 开销。

## 9.2 不同角色使用不同移动方案

| 对象 | 推荐移动方案 |
|---|---|
| 本地玩家 | 完整 CharacterMovement |
| 重要 Boss | 完整或定制移动组件 |
| 普通近战怪物 | 精简移动逻辑 |
| 远距离怪物 | 低频导航与简化移动 |
| 大量背景单位 | Mass 或批量移动 |
| 普通子弹 | 数学积分与 Sweep |
| 纯表现飞行物 | 客户端表现模拟 |

### 注意

直接降低玩家 CharacterMovement 的 Tick 频率，可能影响：

- 客户端预测。
- 服务器校验。
- Root Motion。
- 地面检测。
- 冲刺与闪避。
- 网络平滑。

需要针对具体瓶颈处理。

---

## 9.3 飞行物优化

假设一个技能释放 500 枚弹幕。

如果每枚弹幕都是：

- 独立 Actor。
- 独立 ProjectileMovementComponent。
- 独立 CollisionComponent。
- 独立 Tick。
- 独立 NiagaraComponent。
- 独立网络复制。

性能和内存压力都会很大。

可以使用集中式飞行物管理。

```cpp
struct FCombatProjectile
{
    FVector Position;

    FVector Velocity;

    float Radius;

    float RemainingTime;

    int32 SkillID;
};

TArray<FCombatProjectile> Projectiles;
```

集中更新：

```cpp
void UProjectileManager::Update(float DeltaTime)
{
    for (int32 i = Projectiles.Num() - 1; i >= 0; --i)
    {
        FCombatProjectile& P = Projectiles[i];

        const FVector Start = P.Position;

        const FVector End =
            Start + P.Velocity * DeltaTime;

        // 在旧位置和新位置之间执行扫掠
        if (CheckProjectileHit(Start, End, P.Radius))
        {
            // 先记录命中，避免回调破坏遍历
            QueueProjectileHit(P);

            Projectiles.RemoveAtSwap(i);
            continue;
        }

        P.Position = End;

        P.RemainingTime -= DeltaTime;

        if (P.RemainingTime <= 0.f)
        {
            Projectiles.RemoveAtSwap(i);
        }
    }

    ProcessPendingHits();
}
```

优势：

- 减少 UObject 数量。
- 减少 Actor Tick 调度。
- 提高内存连续性。
- 更方便批量处理。
- 更方便进行数据并行。
- 更容易控制表现与网络同步。

复杂的追踪弹、可交互飞行物仍然可以使用独立 Actor。

---

# 十、Boss AI 与怪物 AI 性能优化

★★★★★

## 10.1 AI 主要性能来源

| AI 模块 | 性能消耗来源 |
|---|---|
| AI Perception | 感知更新、视线检测 |
| Behavior Tree | Service、Task、条件检查 |
| EQS | 候选点生成与测试 |
| Navigation | 路径搜索、路径更新 |
| 仇恨系统 | 目标遍历、排序 |
| 技能选择 | 条件检查、评分 |
| 群体避让 | 邻居搜索、速度调整 |

---

## 10.2 行为树事件驱动

UE 的行为树具有事件驱动设计，可以通过 Blackboard 变化以及 Decorator 的观察机制响应状态变化。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-trees-in-unreal-engine?utm_source=chatgpt.com)

例如 Boss 进入第二阶段：

```cpp
void ABossCharacter::OnHealthChanged(float NewHealth)
{
    const float Rate = NewHealth / MaxHealth;

    if (Rate <= 0.5f && CurrentPhase == 1)
    {
        CurrentPhase = 2;

        Blackboard->SetValueAsInt(
            PhaseKey,
            CurrentPhase
        );
    }
}
```

无需每帧遍历全部阶段条件。

## 10.3 减少 EQS 执行

假设一次 EQS 查询：

- 生成 200 个候选点。
- 每个候选点进行距离检查。
- 每个候选点进行视线检查。
- 每个候选点进行路径检查。

如果 50 只怪物每秒执行 10 次，就可能产生：

\[
200\times50\times10=100000
\]

每秒十万个候选点测试。

优化方式：

1. 降低候选点密度。
2. 优先使用距离、方向等廉价条件过滤。
3. 减少路径与射线测试。
4. 降低查询频率。
5. 缓存短期有效结果。
6. 多个怪物错峰查询。
7. 只在目标明显变化时重新查询。

## 10.4 导航寻路优化

不推荐：

```cpp
// 每帧重新请求移动和寻路
AIController->MoveToActor(Target);
```

更合理的方式：

- 使用能够跟踪目标的移动请求。
- 当前移动请求失效时重新处理。
- 目标移动超过一定距离后再重新寻路。
- 路径受阻时重新规划。
- 对普通小怪限制重规划频率。
- 远处怪物降低寻路更新频率。

---

# 十一、Niagara 战斗特效优化

★★★★★

战斗过程中，GPU 掉帧非常常见的原因就是大量特效叠加。

## 11.1 一个技能特效有哪些消耗？

例如一个大招包含：

- 刀光。
- 火焰。
- 烟雾。
- 地面裂纹。
- 爆炸。
- 能量球。
- 光照。
- 屏幕扭曲。
- 残影。
- 受击特效。
- 全屏后处理。

每个元素都可能产生：

- Niagara System 实例管理。
- Emitter 发射器计算。
- 粒子模拟。
- 渲染提交。
- 材质计算。
- 像素着色。
- 透明混合。
- 显存带宽消耗。

---

## 11.2 Overdraw 过度绘制

这是战斗特效 GPU 优化的重中之重。

假设屏幕分辨率为：

\[
1920\times1080=2073600
\]

约 207 万像素。

如果存在 10 层完全覆盖屏幕的透明特效，粗略估算需要处理：

\[
2073600\times10=20736000
\]

约 2074 万次像素覆盖。

实际开销还与材质、深度测试、渲染分辨率及硬件架构有关。

透明特效通常不会像不透明物体一样写入深度，因此多个透明层之间难以通过常规深度遮挡减少彼此的绘制。

即使粒子数量很少，大面积覆盖屏幕的透明粒子也可能非常昂贵。Epic 的 Niagara 性能指南也特别强调了透明粒子重叠和着色器复杂度。[Epic Developer Community](https://dev.epicgames.com/documentation/ja-jp/unreal-engine/measuring-performance-in-niagara?utm_source=chatgpt.com)

### 优化方法

| 优化方式 | 原理 |
|---|---|
| 减少大面积透明粒子 | 减少片元着色次数 |
| 缩短粒子生命周期 | 减少同屏重叠数量 |
| 减少透明层数 | 降低混合与带宽消耗 |
| 使用贴合轮廓的粒子几何体 | 减少透明空白区域绘制 |
| 简化特效材质 | 降低每个片元的运算量 |
| 减少折射 | 降低场景颜色采样开销 |
| 降低部分透明效果分辨率 | 减少实际像素工作量 |
| 控制贴脸特效 | 避免特效覆盖整个屏幕 |

可以使用：

- Shader Complexity。
- Quad Overdraw。
- GPU Profiler。
- Niagara Debugger。

辅助定位问题。

---

## 11.3 CPU 粒子与 GPU 粒子

| 对比 | CPU Simulation | GPU Simulation |
|---|---|---|
| 计算位置 | CPU | GPU |
| 大规模并行粒子 | 相对较弱 | 较强 |
| 与游戏逻辑交互 | 相对方便 | 存在数据回读等成本 |
| 少量粒子 | 可能更合适 | 存在固定调度成本 |
| 大量烟雾、火花 | CPU 压力较大 | 通常更适合 |
| 精确权威攻击判定 | 可独立实现逻辑 | 不建议依赖视觉模拟结果 |

需要注意：

**将 Niagara 改成 GPU Simulation，并不意味着 CPU 消耗为零。**

CPU 仍可能承担：

- System 实例管理。
- Emitter 管理。
- 参数更新。
- 组件 Tick。
- 渲染数据组织。
- 任务调度。

如果存在 1000 个 Niagara System，每个系统只有 10 个粒子，即使使用 GPU 模拟，也可能产生较大的 CPU 管理开销。

---

## 11.4 减少 Niagara System 和 Emitter 数量

例如一次 AOE 技能命中 100 个怪物。

传统方案：

- 100 个 NiagaraComponent。
- 每个包含 5 个 Emitter。
- 合计 500 个 Emitter。

可以考虑：

- 合并相似 Emitter。
- 复用 NiagaraComponent。
- 使用 Niagara Data Channels 传递命中位置。
- 按空间区域复用特效系统。
- 一个系统管理多个相似受击效果。

Epic 将这种复用已有系统、向其添加粒子的方案称为 Systems as a Service，并提供 Niagara Data Channels 支持系统之间的数据传递。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/scalability-and-best-practices-for-niagara?utm_source=chatgpt.com)

该方案特别适合：

- 弹幕。
- 火花。
- 子弹撞击。
- 小型爆炸。
- 高频受击。
- 地面碎片。

集中系统也需要控制 Bounds，避免一个巨大包围盒导致整个系统长期无法被裁剪。

---

## 11.5 战斗特效分级

商业动作游戏需要区分特效重要程度。

| 优先级 | 特效类型 | 优化策略 |
|---|---|---|
| S | Boss 攻击预警、危险区域 | 保证清晰可见 |
| S | 弹反提示、关键闪避反馈 | 优先保留 |
| A | 本地玩家核心技能 | 保留主要表现 |
| B | 队友技能 | 降低粒子数量、透明层数 |
| B | 当前目标受击 | 保留关键反馈 |
| C | 普通小怪技能装饰 | 距离裁剪、简化 |
| D | 碎石、烟雾、装饰火花 | 超预算优先关闭 |

可以使用 Niagara Effect Type 配置：

- 最大实例数量。
- 距离裁剪。
- 可见性裁剪。
- 平台差异化配置。
- 性能预算。
- 重要性排序。

这些属于 Niagara 官方提供的可扩展性管理能力。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/Niagara/UNiagaraEffectType?utm_source=chatgpt.com)

### 多人战斗的设计重点

本地玩家释放技能时，保留主要表现。

队友释放技能时，可以：

- 降低粒子数量。
- 减少屏幕扭曲。
- 关闭非必要动态光源。
- 减少高代价后处理。
- 降低烟雾和拖尾密度。

敌人的危险预警则需要保证在低画质下依然可读。

---

# 十二、对象池优化

★★★★★

## 12.1 为什么频繁 SpawnActor 和 Destroy 消耗高？

一个 Actor 从创建到销毁可能涉及：

```mermaid
flowchart TD
    A[SpawnActor] --> B[对象内存分配]
    B --> C[构造与属性初始化]
    C --> D[组件创建与注册]
    D --> E[物理和渲染状态初始化]
    E --> F[BeginPlay]
    F --> G[参与战斗]
    G --> H[Destroy]
    H --> I[组件注销与 EndPlay]
    I --> J[后续 GC 回收]
```

高频创建和销毁还会造成：

- UObject 数量增加。
- 内存分配压力。
- GC 标记与回收压力。
- 组件反复注册。
- 碰撞体反复创建。
- 渲染资源状态更新。

---

## 12.2 哪些对象适合对象池？

| 对象 | 是否推荐 |
|---|---|
| 普通子弹 | 推荐 |
| 高频飞行物 | 推荐 |
| 受击特效 | 推荐 |
| 伤害飘字 | 推荐 |
| 地面贴花 | 推荐 |
| 高频生成的小怪 | 根据初始化成本决定 |
| 普通 Boss | 通常没必要 |
| 玩家角色 | 谨慎 |
| 大量短生命周期组件 | 视复用成本决定 |
| GAS 内部对象 | 优先使用引擎自身生命周期机制 |

## 12.3 对象池基本实现

```cpp
UPROPERTY(Transient)
TArray<TObjectPtr<ACombatProjectile>> FreeList;
```

### 获取对象

```cpp
ACombatProjectile* UProjectilePool::Acquire(
    const FTransform& Transform)
{
    ACombatProjectile* Projectile = nullptr;

    while (!FreeList.IsEmpty())
    {
        Projectile = FreeList.Pop(
            EAllowShrinking::No
        );

        if (IsValid(Projectile))
        {
            break;
        }

        Projectile = nullptr;
    }

    if (!Projectile)
    {
        Projectile =
            GetWorld()->SpawnActor<ACombatProjectile>(
                ProjectileClass,
                Transform
            );
    }

    if (Projectile)
    {
        Projectile->ActivateFromPool(Transform);
    }

    return Projectile;
}
```

### 激活对象

```cpp
void ACombatProjectile::ActivateFromPool(
    const FTransform& Transform)
{
    // 初始化位置
    SetActorTransform(
        Transform,
        false,
        nullptr,
        ETeleportType::TeleportPhysics
    );

    // 重置业务数据
    HitActors.Reset();

    RemainingTime = MaxLifeTime;

    bInPool = false;

    // 恢复表现与逻辑
    SetActorHiddenInGame(false);

    SetActorEnableCollision(true);

    SetActorTickEnabled(true);
}
```

### 回收对象

```cpp
void ACombatProjectile::DeactivateToPool()
{
    bInPool = true;

    SetActorHiddenInGame(true);

    SetActorEnableCollision(false);

    SetActorTickEnabled(false);

    // 清理计时器
    GetWorldTimerManager()
        .ClearAllTimersForObject(this);

    // 清理数据
    HitActors.Reset();

    SetOwner(nullptr);

    SetInstigator(nullptr);

    // 项目中还要停止移动组件、
    // 粒子、音效以及解除事件绑定
}
```

### 对象池最容易遗漏的问题

| 遗漏项 | 可能造成的问题 |
|---|---|
| 委托绑定 | 重复触发回调 |
| Timer | 回收后仍然执行逻辑 |
| 碰撞 | 看不见的子弹造成伤害 |
| 组件 Tick | Actor 关闭后仍消耗 CPU |
| Velocity | 再次使用时保留旧速度 |
| Owner | 伤害归属错误 |
| HitActors | 无法命中之前的敌人 |
| GameplayTag | 残留异常状态 |
| 异步回调 | 旧任务影响新的对象 |
| 网络复制状态 | 客户端状态异常 |

尤其要注意 `SetActorTickEnabled(false)` 不会自动关闭所有组件自己的 Tick。

### 对象池的缺点

- 增加常驻内存。
- 增加状态重置复杂度。
- 可能延长资源引用生命周期。
- 网络复制对象的复用更复杂。
- 池容量过大可能增加 GC 扫描负担。

因此需要设置：

- 初始容量。
- 最大容量。
- 扩容策略。
- 空闲回收策略。
- 生命周期管理。
- 重复回收保护。

---

# 十三、战斗资源加载与技能首次卡顿优化

★★★★★

## 13.1 为什么首次释放技能容易卡顿？

假设一个玩家拥有 50 个技能。

每个技能包含：

- 动画 Montage。
- Niagara System。
- 材质。
- 贴图。
- 音效。
- 飞行物蓝图。
- 镜头动画。

如果所有资源都使用硬引用，加载角色时可能把大量依赖资源一起加载。

如果全部延迟到释放时才同步加载，那么第一次释放时又可能出现卡顿。

## 13.2 使用软引用

```cpp
USTRUCT(BlueprintType)
struct FSkillResource
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UAnimMontage> Montage;

    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UNiagaraSystem> Effect;

    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<USoundBase> Sound;

    UPROPERTY(EditAnywhere)
    TSoftClassPtr<AActor> ProjectileClass;
};
```

通过资源分组管理：

| 加载阶段 | 加载内容 |
|---|---|
| 登录 | 基础战斗公共资源 |
| 角色选择 | 当前角色相关资源 |
| 进入地图 | 当前区域常用怪物资源 |
| 接近战斗区域 | 附近敌人的技能资源 |
| Boss 战开始前 | Boss 主要战斗资源 |
| Boss 转阶段前 | 下一阶段技能资源 |
| 离开场景 | 释放不再需要的引用 |

## 13.3 异步加载

```cpp
TArray<FSoftObjectPath> Paths;

Paths.Add(SkillData.Montage.ToSoftObjectPath());

Paths.Add(SkillData.Effect.ToSoftObjectPath());

Paths.Add(SkillData.Sound.ToSoftObjectPath());

FStreamableManager& Manager =
    UAssetManager::GetStreamableManager();

LoadHandle = Manager.RequestAsyncLoad(
    Paths,
    FStreamableDelegate::CreateUObject(
        this,
        &USkillComponent::OnSkillResourcesLoaded
    )
);
```

通过 `FStreamableManager` 或 `AssetManager` 异步加载资源，并在需要期间维护相应的加载句柄或强引用。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/asynchronous-asset-loading-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 为什么已经异步加载了，首次释放仍然卡顿？

因为资源加载完成后，还可能存在：

- UObject 初始化和 PostLoad。
- Niagara 首次激活。
- 渲染资源创建。
- 材质管线准备。
- PSO 编译。
- 组件首次注册。
- 对象池首次扩容。

---

## 13.4 PSO 预缓存

PSO 全称为 Pipeline State Object，管线状态对象。

包含图形管线需要的多种状态组合，例如：

- 顶点着色器。
- 像素着色器。
- 混合状态。
- 深度模板状态。
- 光栅化状态。
- 渲染目标格式。

假设玩家第一次释放冰属性大招，GPU 驱动或引擎首次创建对应的管线状态，就可能产生明显卡顿。

UE 提供：

- PSO Precaching，自动收集并异步准备 PSO。
- Bundled PSO Cache，基于采集结果构建缓存。

两种方案均需要在目标平台进行覆盖率和卡顿验证。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine?utm_source=chatgpt.com)

### 实际项目推荐流程

```mermaid
flowchart TD
    A[进入战斗区域前] --> B[异步加载技能资源]
    B --> C[准备所需 PSO]
    C --> D[创建必要对象池]
    D --> E[预热高频特效]
    E --> F[检查核心资源就绪]
    F --> G[进入战斗]
```

预热本身也会消耗 CPU、GPU 和内存，因此要避免在玩家刚进入高负载场景时集中完成所有预热。

---

# 十四、伤害飘字和战斗 UI 优化

★★★★

## 14.1 为什么伤害飘字容易卡顿？

假设一次技能命中 50 个敌人，每个敌人受到 10 次伤害。

就可能生成 500 个伤害飘字。

如果每个飘字都：

- CreateWidget。
- AddToViewport。
- 独立 Tick。
- 独立动画。
- 世界坐标转屏幕坐标。
- 更新文本。
- 更新布局。
- RemoveFromParent。

CPU 和 UI 渲染压力都会迅速增长。

## 14.2 伤害飘字优化方法

### ① 对象池

重复使用已有 Widget。

### ② 集中更新

使用一个管理器维护所有飘字数据。

```cpp
struct FDamageNumberData
{
    FVector WorldPosition;

    float Damage;

    float ElapsedTime;

    float LifeTime;

    bool bCritical;
};
```

统一处理：

- 坐标投影。
- 生命周期。
- 上升动画。
- 缩放。
- 透明度。
- 回收。

### ③ 合并低优先级伤害表现

例如同一个怪物在很短时间内受到：

```text
100
120
80
150
50
```

可以根据表现设计合并显示为：

```text
500
```

服务器仍然执行原本的五次伤害计算。

暴击、击杀、弱点击破等关键反馈可以单独保留。

### ④ 限制同屏飘字数量

例如：

| 类型 | 示例上限 |
|---|---:|
| 本地玩家暴击 | 30 |
| 本地玩家普通伤害 | 50 |
| 队友伤害 | 20 |
| 持续伤害 | 20 |

超过预算后优先合并或隐藏低优先级表现。

### ⑤ 使用 Slate 自定义绘制

对于大量飘字，可以使用：

- 自定义 Slate Widget。
- `OnPaint` 集中提交绘制。
- 数字图集。
- 批量生成文字或图片绘制元素。

进一步减少独立 Widget 的数量。

UMG 官方优化指南也建议减少 Tick 与轮询式属性绑定，通过事件更新 UI，并合理利用 Invalidation 缓存。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/optimization-guidelines-for-umg-in-unreal-engine?utm_source=chatgpt.com)

---

# 十五、战斗多线程优化

★★★★★

## 15.1 哪些逻辑适合放到工作线程？

| 逻辑 | 是否适合并行 |
|---|---|
| 批量距离计算 | 适合 |
| 扇形角度检测 | 适合 |
| 目标评分 | 适合 |
| 大规模飞行物数学计算 | 适合 |
| 只读数据上的伤害预计算 | 适合 |
| 动画求值 | 引擎支持 |
| 直接修改 ASC | 通常放游戏线程 |
| SpawnActor | 通常放游戏线程 |
| 修改 ActorTransform | 通常放游戏线程 |
| 直接修改 GameplayTag | 通常放游戏线程 |
| 调用任意 UObject 方法 | 需要确认线程安全性 |

## 15.2 为什么不能直接把战斗逻辑丢进 ParallelFor？

错误示例：

```cpp
ParallelFor(Enemies.Num(), [&](int32 Index)
{
    AEnemy* Enemy = Enemies[Index];

    // 可能访问正在变化的 UObject 状态
    Enemy->TakeDamage(...);

    Enemy->PlayAnimMontage(...);
});
```

可能出现：

- 数据竞争。
- UObject 生命周期问题。
- 委托并发执行。
- 非线程安全容器访问。
- 游戏状态不一致。
- 引擎线程断言。
- 随机崩溃。

## 15.3 推荐方案：数据快照与结果提交

```mermaid
flowchart TD
    A[Game Thread 收集战斗数据]
    A --> B[生成只读数据快照]
    B --> C1[Worker 目标评分]
    B --> C2[Worker 几何检测]
    B --> C3[Worker 数学计算]
    C1 --> D[收集计算结果]
    C2 --> D
    C3 --> D
    D --> E[Game Thread 校验结果]
    E --> F[应用伤害与状态]
```

### 数据结构

```cpp
struct FTargetSnapshot
{
    int32 TargetID;

    FVector Position;

    float Health;

    bool bTargetable;
};

struct FTargetResult
{
    int32 TargetID;

    float Score;

    bool bValid;
};
```

### 并行计算

```cpp
TArray<FTargetResult> Results;

Results.SetNum(Snapshots.Num());

ParallelFor(
    Snapshots.Num(),
    [&](int32 Index)
    {
        const FTargetSnapshot& Target =
            Snapshots[Index];

        FTargetResult& Result =
            Results[Index];

        Result.TargetID = Target.TargetID;

        const float DistanceSq =
            FVector::DistSquared(
                PlayerPosition,
                Target.Position
            );

        Result.bValid =
            Target.bTargetable &&
            Target.Health > 0.f;

        Result.Score =
            1.f / (DistanceSq + 1.f);
    }
);
```

整个计算过程中：

- 输入数组只读。
- 输出数组提前分配。
- 每个线程只写自己的下标。
- 不执行 UObject 状态修改。

之后回到游戏线程应用结果。

```cpp
for (const FTargetResult& Result : Results)
{
    if (!Result.bValid)
    {
        continue;
    }

    // 再次验证目标是否仍然有效
    if (AEnemy* Enemy =
        FindEnemyByID(Result.TargetID))
    {
        ProcessTarget(Enemy, Result.Score);
    }
}
```

### 面试重点

**使用 ParallelFor 就一定能够提升性能吗？**

不一定。

并行也存在：

- 任务创建成本。
- 数据复制成本。
- 线程调度成本。
- 缓存竞争。
- 同步等待。
- 工作线程负载不均。

普通 `ParallelFor` 会等待本次并行工作完成。如果游戏线程没有其他工作可以执行，仍可能出现明显等待。

只有当计算规模足够大、数据布局合理、任务相互独立时，才能获得较好的收益。

---

# 十六、多人战斗网络性能优化

★★★★★

## 16.1 减少冗余 RPC

假设一个技能拥有：

- 10 段伤害。
- 每段命中 20 个敌人。
- 每个敌人播放 3 种特效。

如果每个特效都单独发送 RPC，就有可能产生 600 次表现事件发送请求。

可以考虑按技能过程同步必要数据。

```cpp
struct FSkillNetEvent
{
    uint16 SkillID;

    uint16 SequenceID;

    float ServerStartTime;

    FVector_NetQuantize StartPosition;

    FVector_NetQuantizeNormal Direction;

    int32 RandomSeed;
};
```

客户端收到必要信息后，根据已知配置重建技能表现。

```mermaid
sequenceDiagram
    participant C as 本地客户端
    participant S as 权威服务器
    participant R as 其他客户端
    C->>C: 预测播放技能
    C->>S: 发送技能激活请求
    S->>S: 校验技能与消耗
    S->>R: 同步必要技能信息
    R->>R: 重建技能表现
    S->>S: 权威命中与伤害计算
    S->>C: 同步结果和纠正
    S->>R: 同步必要战斗状态
```

随机种子可以帮助重建视觉效果，但不能保证不同平台的全部物理和动画模拟完全一致。

---

## 16.2 GAS ReplicationMode 优化

```cpp
ASC->SetReplicationMode(
    EGameplayEffectReplicationMode::Mixed
);
```

| 模式 | 效果复制行为 | 常见适用场景 |
|---|---|---|
| Full | 向相关客户端复制完整效果信息 | 确实需要完整信息的能力对象 |
| Mixed | 拥有者等接收完整信息，模拟代理接收精简信息 | 玩家 |
| Minimal | 复制最少的效果信息 | 普通 AI 怪物 |

这是针对 GameplayEffect 复制的策略，AttributeSet 的属性复制仍然需要单独配置。Mixed 模式还需要正确的网络所有权关系。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/EGameplayEffectReplicationMode?lang=en-US\&utm_source=chatgpt.com)

## 16.3 战斗同步数据分级

| 数据 | 同步策略 |
|---|---|
| 死亡状态 | 权威状态复制 |
| 血量 | 属性复制 |
| 技能激活 | GAS 预测与服务器校验 |
| 玩家移动 | CharacterMovement 网络预测 |
| Boss 阶段 | 权威状态复制 |
| 关键控制效果 | 可靠状态管理 |
| 刀光 | 本地表现重建 |
| 受击火花 | 精简表现事件 |
| 飘字 | 根据伤害信息本地生成 |
| 镜头震动 | 本地执行 |
| 碎石、烟雾 | 本地模拟 |

## 16.4 降低无效复制

常用方案：

- Actor Relevancy，网络相关性。
- NetUpdateFrequency，网络更新频率。
- Dormancy，网络休眠。
- Replication Graph，复制图。
- Iris，UE 的新一代复制系统。
- Fast Array Serializer，增量数组复制。
- 数据量化与自定义序列化。
- 按接收对象区分同步内容。

需要注意，正在攻击玩家的敌人即使距离较远，也可能具有很高的网络重要性。

可以使用 Networking Insights 检查：

- 哪个 Actor 占用带宽最多。
- 哪个 RPC 调用频率最高。
- 哪个属性重复发送。
- 每个连接发送的数据量。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/networking-insights-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 十七、商业项目核心方案：战斗 LOD

★★★★★

LOD 通常表示 Level Of Detail，细节层次。

战斗系统同样可以建立逻辑和表现的分级策略。

这是非常值得在中高级面试中展开讲解的架构设计。

## 17.1 战斗重要性分级

| 等级 | 对象 |
|---|---|
| LOD0 | 本地玩家、关键 Boss、当前锁定目标 |
| LOD1 | 正在直接交战的近距离敌人 |
| LOD2 | 附近等待攻击的普通怪物 |
| LOD3 | 远距离、非关键战斗单位 |
| LOD4 | 休眠或背景单位 |

## 17.2 各模块分级方案

以下为示意配置。

| 模块 | LOD0 | LOD1 | LOD2 | LOD3 |
|---|---|---|---|---|
| 动画 | 完整 | 高频 | 中频 | 低频 |
| IK | 完整 | 部分 | 关闭非必要项 | 关闭 |
| 布料 | 完整 | 简化 | 关闭 | 关闭 |
| AI 决策 | 高优先级 | 正常 | 低频 | 极低频 |
| 寻路 | 按需及时 | 正常 | 降频 | 简化 |
| 受击表现 | 完整 | 正常 | 简化 | 极简 |
| 技能特效 | 完整 | 正常 | 粒子减量 | 裁剪装饰 |
| 动态阴影 | 高质量 | 正常 | 简化 | 关闭或替代 |
| 血条 | 完整 | 正常 | 按需 | 隐藏 |
| 网络更新 | 高优先级 | 正常 | 降低 | 按相关性处理 |
| 权威伤害 | 保留 | 保留 | 保留 | 按真实玩法规则处理 |

## 17.3 战斗 LOD 动态切换

```mermaid
flowchart TD
    A[计算角色重要性] --> B{是否关键战斗对象}
    B -->|是| C[高优先级]
    B -->|否| D{是否附近交战}
    D -->|是| E[正常优先级]
    D -->|否| F{是否可见或相关}
    F -->|是| G[低频更新]
    F -->|否| H[简化或休眠]
```

### 不能只通过距离判断

例如：

- 远程弓箭手正在瞄准玩家。
- Boss 正在准备全屏攻击。
- 屏幕外怪物正在冲刺。
- 玩家正在锁定远处敌人。
- 敌人正在被玩家技能命中。
- 怪物即将进入视野。

这些情况都应该提高相应模块的优先级。

### 防止频繁切换 LOD

使用迟滞机制 Hysteresis。

例如：

```cpp
if (CurrentLOD == ECombatLOD::High)
{
    // 超过 25 米才降级
    if (Distance > 2500.f)
    {
        SetCombatLOD(ECombatLOD::Medium);
    }
}
else
{
    // 进入 20 米才升级
    if (Distance < 2000.f)
    {
        SetCombatLOD(ECombatLOD::High);
    }
}
```

避免角色在某一个距离阈值附近反复切换，造成额外初始化消耗和视觉抖动。

可以结合 UE 的 Significance Manager（重要性管理器）进行统一管理。

---

# 十八、实际项目优化案例

假设一个多人 Boss 战存在以下情况。

- 3 名玩家。
- 40 只小怪。
- 1 个 Boss。
- 150 个飞行物。
- 大量持续伤害。
- 3 名玩家同时释放大招。

目标帧率 60 FPS。

## 18.1 优化前

| 性能指标 | 示例耗时 |
|---|---:|
| Game Thread | 28 ms |
| Render Thread | 16 ms |
| GPU | 35 ms |
| 帧率 | 约 28 FPS |
| 首次释放大招 | 出现 180ms 卡顿 |

分析 Game Thread。

| 模块 | 耗时 |
|---|---:|
| 动画 | 7.0 ms |
| 攻击检测 | 5.0 ms |
| AI | 4.0 ms |
| GAS 与 Buff | 3.5 ms |
| 飞行物 | 3.0 ms |
| UI | 2.5 ms |
| 其他 | 3.0 ms |

## 18.2 第一轮优化：GPU

| 问题 | 优化方案 |
|---|---|
| 大招透明层数过多 | 减少透明层、缩小覆盖面积 |
| 队友特效过多 | 队友特效分级 |
| 受击粒子实例过多 | 复用系统、集中发射 |
| 动态光源过多 | 限制特效光源 |
| 全屏后处理叠加 | 合并或降低非必要效果 |

假设 GPU 从 35ms 降低至 18ms。

此时游戏线程仍然为 28ms。

帧率约为：

\[
FPS=\frac{1000}{28}\approx35.7
\]

即使 GPU 耗时降低接近一半，整体帧率仍然无法达到 60 FPS，因为瓶颈转移到了 CPU。

## 18.3 第二轮优化：CPU

| 模块 | 优化前 | 优化后 | 实施方案 |
|---|---:|---:|---|
| 动画 | 7.0 | 3.8 | 动画预算、IK 分级 |
| 攻击检测 | 5.0 | 1.8 | 有效窗口、碰撞过滤 |
| AI | 4.0 | 1.5 | 分帧、降低寻路频率 |
| GAS 与 Buff | 3.5 | 1.8 | 事件驱动、减少重复计算 |
| 飞行物 | 3.0 | 1.2 | 集中更新与复用 |
| UI | 2.5 | 0.7 | 飘字池、合并表现 |
| 其他 | 3.0 | 3.0 | 暂不调整 |
| **合计** | **28.0** | **13.8** | — |

单位为 ms，假设各项为不重复计算的耗时。

## 18.4 第三轮优化：资源与峰值

- 核心技能资源提前异步加载。
- PSO 预缓存。
- 高频对象池预创建。
- Niagara 分批预热。
- 避免大量同帧创建与回收。
- GPU 进一步压缩非关键效果。

最终假设：

| 指标 | 优化前 | 优化后 |
|---|---:|---:|
| Game Thread | 28 ms | 13.8 ms |
| Render Thread | 16 ms | 10 ms |
| GPU | 35 ms | 15 ms |
| 理论稳定帧率 | 约 28 FPS | 约 66 FPS |
| 锁 60 帧目标 | 不满足 | 有一定余量 |

这组数据用于说明优化流程以及瓶颈转移现象，实际项目的优化收益需要通过设备实测确定。

---

# 十九、战斗性能优化最容易踩的坑

| 优化操作 | 潜在问题 | 正确处理 |
|---|---|---|
| 降低攻击检测频率 | 高速挥剑漏判 | 连续扫掠与轨迹补采样 |
| 关闭不可见动画 | Socket 位置过期 | 关键骨骼刷新或逻辑轨迹 |
| 所有 AI 同时降频 | 周期性卡顿 | 分帧与错峰更新 |
| 所有伤害合并计算 | 暴击、吸血、被动异常 | 保留独立结算规则 |
| 全部使用对象池 | 常驻内存过高 | 高频对象按需复用 |
| 只隐藏对象 | Tick、碰撞仍然执行 | 完整停用流程 |
| 全部放入多线程 | 数据竞争、崩溃 | 数据快照与主线程提交 |
| 全部粒子改用 GPU | CPU 管理成本仍然存在 | 同时减少实例数量 |
| 降低所有网络频率 | 攻击反馈延迟 | 根据网络重要性分级 |
| 异步加载所有资源 | 首次激活仍卡顿 | PSO 与运行时预热 |
| 只看平均 FPS | 忽略战斗瞬时卡顿 | 检查 P95、P99 帧时间 |
| 直接使用视觉位置判定 | 网络平滑导致逻辑误差 | 基于权威逻辑状态判定 |

## 如何验证优化没有破坏战斗？

建议做以下回归测试：

- 30 FPS、60 FPS、120 FPS 下攻击命中数量是否一致。
- 低帧率下高速挥剑是否漏判。
- 角色离开屏幕后能否正确攻击。
- 专用服务器上的 Socket 是否正确更新。
- 多个碰撞体是否造成重复伤害。
- 全部命中为 Overlap 时能否正常结算。
- 技能中断后攻击窗口是否关闭。
- 对象池复用后是否存在残留状态。
- 弱网下技能预测和纠正是否正确。
- 低画质下能否看清 Boss 攻击预警。

---

# 二十、战斗性能优化高频面试题及答案

## 1. 战斗过程中释放大招掉帧，如何排查？

首先使用 `stat unit` 判断 Game Thread、Render Thread 和 GPU 的耗时。

CPU 瓶颈通过 Unreal Insights 排查动画、技能、碰撞、AI、对象创建和线程等待。

GPU 瓶颈通过 GPU Profiling 排查透明特效、Overdraw、动态阴影、材质和后处理。

如果只在第一次释放时卡顿，则重点排查资源同步加载、PSO 创建及 Niagara 首次初始化。

最后在目标设备上进行相同战斗场景的对比测试。

---

## 2. 如何优化大量怪物的 Tick？

主要有六种方式：

1. 使用事件驱动代替无效轮询。
2. 按需启用 Tick。
3. 降低非关键逻辑执行频率。
4. 分帧和错峰更新。
5. 使用统一管理器集中处理。
6. 根据战斗重要性动态调整更新策略。

---

## 3. 如何优化一次命中几十个怪物的 AOE 技能？

先进行范围查询，获得局部候选集合。

随后进行阵营、状态、距离、角度过滤，最后执行必要的精确碰撞和遮挡检测。

按技能实例与攻击段数去重。

伤害、暴击、吸血等逻辑保持设计要求的结算粒度，受击特效与飘字采用合并、复用及预算限制。

---

## 4. 如何优化大量 Buff？

根据 Buff 类型采用不同的调度方式。

固定属性 Buff 在添加和移除时处理，持续伤害按周期执行，被动效果监听事件。

对于自定义大规模计时系统，可以使用最小堆或时间轮，减少每帧全量遍历。

同时减少重复属性刷新和重复委托广播。

---

## 5. 武器攻击检测如何兼顾性能和准确性？

- 仅在攻击有效窗口检测。
- 使用专用碰撞通道。
- 优先使用简单几何体。
- 使用连续 Sweep 防止高速穿越。
- 根据角速度、武器长度和时间间隔自适应采样。
- 使用命中集合避免重复结算。
- 对关键攻击采用预烘焙轨迹或可靠的骨骼采样。

---

## 6. 如何优化 100 个角色同时播放骨骼动画？

- 开启动画并行更新与求值。
- 使用 Thread Safe Update 和 Fast Path。
- 使用动画 LOD。
- 使用 URO 或动画预算分配器。
- 远距离角色关闭 IK、布料及非必要骨骼控制。
- 相似背景单位使用动画共享。
- 战斗关键角色临时提高更新优先级。

---

## 7. 为什么 GPU 粒子仍然会造成 CPU 瓶颈？

因为 GPU 模拟主要转移粒子计算工作。

Niagara System 的实例管理、Emitter 调度、参数更新、组件生命周期和渲染提交仍可能消耗 CPU。

因此还需要减少 System 和 Emitter 数量，复用组件，并使用批量发射等方案。

---

## 8. 为什么使用对象池后仍然卡顿？

可能存在：

- 对象池容量不足，战斗中集中扩容。
- 对象回收时组件仍然运行。
- 激活时重新加载资源。
- 大量碰撞组件重新启用。
- Niagara 首次激活。
- PSO 尚未准备。
- 状态重置逻辑过于复杂。
- 大量对象同时激活造成峰值。

对象池主要减少频繁创建与销毁成本，其他执行成本仍需要单独优化。

---

## 9. 如何优化服务器上的战斗动画？

服务器通常没有完整渲染需求，但需要保留权威战斗逻辑。

可以对非关键角色降低骨骼刷新频率，在攻击窗口或重要受击阶段恢复必要的骨骼更新。

对于大量近战怪物，可以预烘焙武器轨迹，通过技能时间轴和角色逻辑变换重建攻击位置，减少对完整动画求值的依赖。

---

## 10. 如何处理几千个飞行物？

使用集中式管理器，将位置、速度、半径、生命周期等数据存放在连续内存中。

批量进行运动计算，使用扫掠检测高速碰撞，根据需求进行空间划分以及并行数学计算。

逻辑飞行物和视觉飞行物分离，视觉部分使用批量 Niagara 等方式表现。

服务器维护必要的权威状态，避免每个普通飞行物都独立复制完整 Actor 状态。

---

## 11. 战斗逻辑如何进行多线程优化？

采用数据快照、并行计算和游戏线程提交的方式。

游戏线程提取角色位置、属性和状态，工作线程进行距离计算、目标评分和数学检测。

计算完成后，由游戏线程重新验证目标有效性，执行伤害、技能和属性修改。

需要避免线程竞争以及游戏线程等待所有并行任务造成的新瓶颈。

---

## 12. 性能优化如何保证不影响战斗手感？

首先区分关键战斗逻辑和可降级表现。

必须优先保证：

- 输入响应。
- 攻击有效窗口。
- 闪避与弹反判定。
- 技能打断。
- 角色移动。
- 权威伤害。
- Boss 攻击预警。

可以优先降低：

- 远处角色动画。
- 队友装饰性特效。
- 碎石和烟雾。
- 非必要 IK。
- 伤害飘字数量。
- 非关键 AI 决策频率。

最后在不同帧率、网络延迟、角色数量和画质配置下进行战斗正确性验证。

---

# 二十一、面试时可以直接使用的总结

如果面试官问：

**你在 UE5 动作游戏项目中，如何设计和优化整个战斗系统的性能？**

可以这样回答：

> 我会先通过 stat unit 和 Unreal Insights 定位游戏线程、渲染线程以及 GPU 的瓶颈，并建立战斗场景的性能预算。
>
> 在战斗逻辑方面，我会通过事件驱动、按需 Tick、分帧调度和战斗重要性分级，减少无效计算。GAS 中重点优化技能实例生命周期、GameplayEffect 属性计算、Buff 调度和重复事件。
>
> 在攻击判定方面，通过空间查询、碰撞通道过滤、简单碰撞体、攻击有效窗口以及自适应轨迹采样，减少查询次数，同时保证高速攻击的准确性。
>
> 在动画方面，利用多线程动画、Fast Path、URO 和 Animation Budget Allocator 降低骨骼计算成本。对于服务器攻击检测，可以使用预烘焙攻击轨迹，减少对完整骨骼更新的依赖。
>
> 在表现方面，对 Niagara 特效进行分级，控制透明过度绘制、Emitter 数量和同屏实例数量。对飞行物、受击特效、伤害飘字使用对象池和集中管理。
>
> 在资源方面，通过 AssetManager 异步加载、PSO 预缓存和对象预热，解决首次释放技能卡顿。
>
> 在网络方面，通过服务器权威、客户端预测、网络相关性和精简表现事件，降低带宽及复制压力。
>
> 最后通过目标设备压力测试，检查平均帧时间、P99 帧时间、内存峰值及战斗判定正确性，保证优化不会破坏操作手感和游戏规则。

**对于中高级动作游戏战斗客户端岗位，最值得深入掌握的五个方向是攻击检测优化、骨骼动画优化、GAS 性能优化、Niagara 特效优化，以及基于战斗重要性的统一调度架构。**
