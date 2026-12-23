# UE5 GAS（Gameplay Ability System）详解

GAS（Gameplay Ability System，游戏能力系统）是 UE5 提供的一套用于构建**技能系统、属性系统、Buff 系统、战斗状态系统以及多人网络预测**的 Gameplay 框架。

对于类似《鸣潮》的大型动作游戏，GAS 可以作为整个战斗系统的基础框架，在此基础上扩展连招、闪避、弹反、霸体、受击、元素反应等系统。

下面以 **UE5 动作游戏客户端开发、中高级岗位面试、引擎底层实现**为背景进行讲解。

另外，我做了一个交互式演示，可以调整网络延迟，逐步观察技能释放过程中客户端和服务器的数据变化。

**:chatgpt-content-reference{index="19"}[UE5-GAS-Lab.html](sandbox:/mnt/data/UE5-GAS-Lab.html)**

支持模拟正常命中、攻击挥空、服务器拒绝激活、技能前摇被打断。演示使用简化的网络模型，已检查 68 组情境与延迟组合，未在真实 UE 工程中运行，也未完成浏览器画面验证。

---

# 一、GAS 整体架构

## 1.1 GAS 解决了什么问题？

假设我们需要实现一个技能「烈焰斩」。

| 技能需求 | GAS 对应功能 |
|---|---|
| 按下 Q 键释放技能 | GameplayAbility |
| 判断角色是否处于眩晕 | GameplayTag |
| 判断蓝量是否充足 | AttributeSet |
| 消耗 20 点蓝量 | GameplayEffect |
| 进入 3 秒冷却 | GameplayEffect + Tag |
| 播放攻击动画 | AbilityTask + Montage |
| 检测武器是否命中 | 自定义碰撞检测 + AbilityTask |
| 计算攻击、防御、暴击 | ExecutionCalculation |
| 扣除敌人生命值 | GameplayEffect |
| 给敌人附加燃烧 | GameplayEffect |
| 播放火焰特效 | GameplayCue |
| 攻击过程中允许闪避取消 | GameplayTag + CancelAbility |
| 客户端提前播放技能 | PredictionKey |
| 服务器验证技能是否合法 | ASC + 服务器权威逻辑 |

如果完全自行开发，就需要处理这些模块之间的调用关系、生命周期、数据同步和预测纠正。

GAS 提供了其中大量通用机制。

## 1.2 GAS 核心组件

**下面这张表是学习 GAS 最重要的内容，建议全部掌握。**

| 缩写 | 英文全称 | 中文含义 | 核心职责 | 重要程度 |
|---|---|---|---|---|
| ASC | AbilitySystemComponent | 能力系统组件 | 管理整个 GAS | ★★★★★ |
| GA | GameplayAbility | 游戏能力、技能 | 技能执行逻辑 | ★★★★★ |
| GE | GameplayEffect | 游戏效果 | 伤害、治疗、Buff、冷却 | ★★★★★ |
| AS | AttributeSet | 属性集合 | 血量、攻击力、防御力 | ★★★★★ |
| Tag | GameplayTag | 游戏标签 | 状态管理、条件判断 | ★★★★★ |
| GC | GameplayCue | 游戏表现 | 特效、音效、表现反馈 | ★★★★★ |
| AT | AbilityTask | 技能任务 | 异步执行、动画、等待事件 | ★★★★★ |
| AbilitySpec | FGameplayAbilitySpec | 技能授予记录 | 技能等级、来源、实例信息 | ★★★★★ |
| EffectSpec | FGameplayEffectSpec | 效果运行时数据 | 本次效果的参数、上下文 | ★★★★★ |
| MMC | ModifierMagnitudeCalculation | 修饰器数值计算 | 自定义属性修改量 | ★★★★ |
| ExecCalc | GameplayEffectExecutionCalculation | 效果执行计算 | 复杂伤害计算 | ★★★★★ |
| PredictionKey | FPredictionKey | 预测键 | 客户端预测与服务器确认 | ★★★★★ |
| TargetData | GameplayAbilityTargetData | 技能目标数据 | 命中对象、位置、碰撞信息 | ★★★★ |

## 1.3 整体关系图

```mermaid
flowchart TD
    A["Character / PlayerState<br/>角色或玩家状态"] --> B["ASC<br/>能力系统组件"]

    B --> C["GameplayAbility<br/>技能管理"]
    B --> D["AttributeSet<br/>属性管理"]
    B --> E["GameplayEffect<br/>效果管理"]
    B --> F["GameplayTag<br/>状态管理"]

    C --> G["AbilityTask<br/>异步任务"]
    G --> H["动画、等待输入、命中检测"]

    C --> E
    E --> D
    E --> F
    E --> I["GameplayCue<br/>特效与音效"]
```

需要注意，碰撞检测、连招图、战斗 AI、伤害公式等具体玩法仍然需要项目自行实现。

Epic 官方的 Lyra 示例项目也基于 GAS 构建了大量技能、装备、属性和战斗逻辑。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/gameplay-ability-system-for-unreal-engine?utm_source=chatgpt.com)

---

# 二、ASC（AbilitySystemComponent）能力系统组件

**ASC 是整个 GAS 的核心管理组件。**

对应类为：

```cpp
UAbilitySystemComponent
```

继承关系如下。

```mermaid
flowchart TD
    A[UObject] --> B[UActorComponent]
    B --> C[UGameplayTasksComponent]
    C --> D[UAbilitySystemComponent]
    D --> E[UMyAbilitySystemComponent]
```

## 2.1 ASC 主要负责什么？

- 管理角色拥有的所有技能。
- 激活、取消和移除技能。
- 管理 AttributeSet。
- 管理正在生效的 GameplayEffect。
- 管理角色拥有的 GameplayTag。
- 管理技能相关的动画蒙太奇。
- 管理技能输入和事件。
- 处理网络复制和客户端预测。
- 处理技能消耗、冷却等检查。
- 提供属性和标签变化的监听接口。

## 2.2 ASC 内部核心数据结构

下面是简化后的结构示意，便于理解源码，省略了访问权限和大量内部实现。

```cpp
class UAbilitySystemComponent
{
    // 当前角色被授予的技能列表
    FGameplayAbilitySpecContainer ActivatableAbilities;

    // 当前正在生效的持续性游戏效果
    FActiveGameplayEffectsContainer ActiveGameplayEffects;

    // 当前注册的属性集合
    TArray<TObjectPtr<UAttributeSet>> SpawnedAttributes;

    // GameplayTag 以及对应的引用计数
    FGameplayTagCountContainer GameplayTagCountContainer;

    // 技能所属角色、实际执行角色等信息
    TSharedPtr<FGameplayAbilityActorInfo> AbilityActorInfo;

    // 当前预测窗口使用的预测键
    FPredictionKey ScopedPredictionKey;
};
```

例如一个玩家当前拥有以下数据。

| 管理模块 | 当前数据 |
|---|---|
| ActivatableAbilities | 普攻、重击、闪避、技能、大招 |
| ActiveGameplayEffects | 攻击力增加、护盾、技能冷却 |
| SpawnedAttributes | 生命值、攻击力、防御力、耐力 |
| GameplayTagCountContainer | State.Attacking、Buff.Shield |
| AbilityActorInfo | PlayerState、Character、Controller |

ASC 负责协调这些数据之间的关系。

## 2.3 ASC 应该挂在 Character 还是 PlayerState？

这是面试中非常常见的问题。

### 方案一：挂在 Character 上

```mermaid
flowchart TD
    A[Character] --> B[ASC]
    B --> C[技能]
    B --> D[属性]
    B --> E[Buff]
```

优点：

- 初始化简单。
- 角色与 ASC 生命周期一致。
- 适合怪物、NPC、简单单机游戏。

缺点：

- Character 销毁时 ASC 通常也会被销毁。
- 重生时需要重新初始化技能与属性。
- 切换角色时需要额外处理状态迁移。

### 方案二：挂在 PlayerState 上

```mermaid
flowchart TD
    A[PlayerController] --> B[PlayerState]
    B --> C[ASC]
    C --> D[技能与属性]
    C --> E[当前 Avatar]
    E --> F[Character A]
    E -.切换角色.-> G[Character B]
```

优点：

- 角色死亡重生时可以保留部分 GAS 数据。
- 支持角色切换。
- 玩家数据与实际操作的 Pawn 解耦。
- 适合多人游戏。

缺点：

- 初始化时机更加复杂。
- 需要处理 PlayerState 网络复制。
- 需要区分哪些技能、Buff 和属性应该保留。
- 需要正确清理旧 Avatar 的状态。

Epic 的 Lyra 示例使用 PlayerState 持有 ASC，并通过 Pawn 相关组件管理角色专属能力的授予与回收。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/abilities-in-lyra-in-unreal-engine?utm_source=chatgpt.com)

### 项目中如何选择？

| 使用场景 | 推荐方案 |
|---|---|
| 普通怪物 | Character |
| Boss | Character |
| 简单单机角色 | Character |
| 多人游戏玩家 | PlayerState |
| 死亡重生保留技能 | PlayerState |
| 多角色切换 | 根据每个角色是否独立保存战斗状态决定 |
| 召唤物 | 独立 Actor 上的 ASC，或按需求由主人管理 |

对于多角色切换游戏，如果每个角色拥有独立血量、技能冷却和 Buff，也可以采用每个角色独立 ASC，PlayerState 另外管理队伍共享数据。

---

## 2.4 OwnerActor 和 AvatarActor

这是理解 ASC 初始化的关键。

| 名称 | 中文含义 | 作用 |
|---|---|---|
| OwnerActor | 逻辑拥有者 | 谁拥有 ASC 和技能数据 |
| AvatarActor | 实际执行者 | 谁在场景中播放动画、移动、攻击 |
| PlayerController | 玩家控制器 | 谁控制当前角色 |

假设 ASC 挂在 PlayerState 上。

```cpp
ASC->InitAbilityActorInfo(
    PlayerState, // OwnerActor：逻辑拥有者
    Character    // AvatarActor：实际执行者
);
```

如果 ASC 挂在 Character 上。

```cpp
ASC->InitAbilityActorInfo(
    Character,
    Character
);
```

OwnerActor 和 AvatarActor 可以是同一个对象。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/UAbilitySystemComponent/InitAbilityActorInfo?lang=en-US\&utm_source=chatgpt.com)

在 GA 中获取它们。

```cpp
// 获取技能逻辑拥有者
AActor* Owner =
    GetOwningActorFromActorInfo();

// 获取技能实际执行者
AActor* Avatar =
    GetAvatarActorFromActorInfo();

// 获取 ASC
UAbilitySystemComponent* ASC =
    GetAbilitySystemComponentFromActorInfo();
```

例如播放攻击动画时，通常应该从 AvatarActor 获取 SkeletalMeshComponent。

---

## 2.5 ASC 的初始化流程

首先启用 GameplayAbilities 插件，并在 `Build.cs` 中添加模块。

```cpp
PublicDependencyModuleNames.AddRange(
{
    "GameplayAbilities",
    "GameplayTags",
    "GameplayTasks"
});
```

### 创建 ASC

```cpp
AMyPlayerState::AMyPlayerState()
{
    // 创建能力系统组件
    AbilitySystemComponent =
        CreateDefaultSubobject<UMyAbilitySystemComponent>(
            TEXT("AbilitySystemComponent"));

    // 开启网络复制
    AbilitySystemComponent->SetIsReplicated(true);

    // 玩家常用 Mixed 复制模式
    AbilitySystemComponent->SetReplicationMode(
        EGameplayEffectReplicationMode::Mixed);

    // 创建属性集合
    AttributeSet =
        CreateDefaultSubobject<UMyAttributeSet>(
            TEXT("AttributeSet"));
}
```

通常 PlayerState 和 Character 会实现：

```cpp
IAbilitySystemInterface
```

通过统一接口获取 ASC。

```cpp
UAbilitySystemComponent*
AMyPlayerState::GetAbilitySystemComponent() const
{
    return AbilitySystemComponent;
}
```

### 服务端初始化

```cpp
void AMyCharacter::PossessedBy(
    AController* NewController)
{
    Super::PossessedBy(NewController);

    InitAbilityActorInfo();

    // 只在服务器授予技能
    if (HasAuthority())
    {
        GrantStartupAbilities();
    }
}
```

### 客户端初始化

```cpp
void AMyCharacter::OnRep_PlayerState()
{
    Super::OnRep_PlayerState();

    InitAbilityActorInfo();
}
```

### 公共初始化逻辑

```cpp
void AMyCharacter::InitAbilityActorInfo()
{
    AMyPlayerState* PS =
        GetPlayerState<AMyPlayerState>();

    if (!PS)
    {
        return;
    }

    AbilitySystemComponent =
        PS->GetAbilitySystemComponent();

    if (AbilitySystemComponent)
    {
        AbilitySystemComponent->InitAbilityActorInfo(
            PS,
            this);
    }
}
```

### 为什么不全部放在 BeginPlay？

因为多人游戏中，各个对象并不保证在同一时间完成初始化和复制。

可能发生：

1. Character 已经 BeginPlay。
2. PlayerState 尚未复制到客户端。
3. Controller 尚未准备完成。
4. 输入系统已经开始接收输入。
5. ASC 尚未正确初始化。

因此，实际项目通常还会增加初始化状态检查、重复初始化保护以及 Avatar 切换时的清理逻辑。

---

# 三、GA（GameplayAbility）技能系统

对应类：

```cpp
UGameplayAbility
```

GA 主要描述一个技能的行为和执行流程。

例如：

```cpp
UGA_NormalAttack     // 普攻
UGA_HeavyAttack      // 重击
UGA_Dodge            // 闪避
UGA_Parry            // 弹反
UGA_Skill            // 主动技能
UGA_Ultimate         // 大招
UGA_HitReaction      // 受击
UGA_Death            // 死亡
```

技能中可以处理：

- 激活条件。
- 技能消耗。
- 技能冷却。
- 动画播放。
- 技能位移。
- 攻击检测。
- 目标选择。
- 技能取消。
- 连招切换。
- 技能结束。

## 3.1 GA 完整生命周期

```mermaid
flowchart TD
    A["GiveAbility<br/>授予技能"] --> B["TryActivateAbility<br/>尝试激活"]

    B --> C{"CanActivateAbility<br/>是否允许激活"}

    C -->|失败| D[返回失败原因]
    C -->|成功| E["ActivateAbility<br/>执行技能逻辑"]

    E --> F{"CommitAbility<br/>提交消耗与冷却"}

    F -->|失败| G[结束技能]
    F -->|成功| H["AbilityTask<br/>播放动画、等待事件"]

    H --> I[应用伤害或其他效果]
    I --> J["EndAbility<br/>正常结束"]

    H --> K["CancelAbility<br/>技能打断"]
    K --> J
```

这里使用的是常见的出手时提交消耗方案，项目也可以在蓄力完成或其他阶段调用 CommitAbility。

## 3.2 GA 核心函数

| 函数 | 作用 | 重要程度 |
|---|---|---|
| GiveAbility | 授予技能 | ★★★★★ |
| ClearAbility | 移除技能 | ★★★★ |
| TryActivateAbility | 尝试激活 | ★★★★★ |
| CanActivateAbility | 检查能否激活 | ★★★★★ |
| ActivateAbility | 执行技能逻辑 | ★★★★★ |
| CommitAbility | 提交消耗和冷却 | ★★★★★ |
| CheckCost | 检查消耗 | ★★★★ |
| ApplyCost | 应用消耗 | ★★★★ |
| CheckCooldown | 检查冷却 | ★★★★ |
| ApplyCooldown | 应用冷却 | ★★★★ |
| CancelAbility | 取消技能 | ★★★★★ |
| EndAbility | 结束技能 | ★★★★★ |
| OnGiveAbility | 技能被授予时调用 | ★★★ |
| OnAvatarSet | Avatar 设置时调用 | ★★★★ |

## 3.3 GiveAbility 授予技能

```cpp
// 服务器授予技能
if (HasAuthority() && AbilityClass)
{
    FGameplayAbilitySpec Spec(
        AbilityClass, // 技能类型
        1,            // 技能等级
        0,            // 输入 ID
        this          // 技能来源
    );

    FGameplayAbilitySpecHandle Handle =
        ASC->GiveAbility(Spec);
}
```

GiveAbility 的主要作用是向 ASC 注册一条技能记录。

**授予技能并不代表立即释放技能。**

例如角色进入游戏时已经拥有闪避技能，但是只有按下闪避键时才激活。

联网游戏中，技能授予与移除由服务器负责。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-gameplay-abilities-in-unreal-engine?utm_source=chatgpt.com)

---

## 3.4 CanActivateAbility 激活条件检查

常见检查包括：

- 技能是否已授予。
- 网络执行权限是否满足。
- 当前是否处于冷却。
- 蓝量、耐力是否足够。
- 是否存在阻止激活的标签。
- 是否拥有必须存在的标签。
- 技能是否允许重复激活。
- 项目自定义条件是否满足。

例如闪避技能需要角色处于地面。

```cpp
bool UGA_Dodge::CanActivateAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayTagContainer* SourceTags,
    const FGameplayTagContainer* TargetTags,
    FGameplayTagContainer* OptionalRelevantTags) const
{
    // 先检查 GAS 默认条件
    if (!Super::CanActivateAbility(
        Handle,
        ActorInfo,
        SourceTags,
        TargetTags,
        OptionalRelevantTags))
    {
        return false;
    }

    const ACharacter* Character =
        Cast<ACharacter>(
            ActorInfo->AvatarActor.Get());

    if (!Character)
    {
        return false;
    }

    // 项目规则：空中不能使用地面闪避
    return Character->GetCharacterMovement()
                    ->IsMovingOnGround();
}
```

### 注意

CanActivateAbility 可能被多次调用，例如 UI 检查按钮是否可用时。

因此不应该在这里执行：

- 扣除蓝量。
- 生成子弹。
- 播放动画。
- 修改角色状态。
- 造成伤害。

应该尽量保持检查过程没有副作用。

---

## 3.5 ActivateAbility 执行技能

```cpp
void UGA_Attack::ActivateAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo,
    const FGameplayEventData* TriggerEventData)
{
    // 提交技能消耗与冷却
    if (!CommitAbility(
        Handle,
        ActorInfo,
        ActivationInfo))
    {
        // 提交失败，结束本次技能
        EndAbility(
            Handle,
            ActorInfo,
            ActivationInfo,
            true,
            true);

        return;
    }

    // 清理上一次攻击的命中记录
    HitActors.Reset();

    // 创建动画任务、监听攻击事件
    StartAttackTasks();
}
```

其中 `StartAttackTasks()` 是项目自定义函数。

这里有一个非常重要的概念：

**ActivateAbility 函数执行结束，不代表整个技能已经结束。**

例如：

- 第 0 秒进入 ActivateAbility。
- 第 0.01 秒函数执行完毕。
- 第 0.2 秒动画触发攻击检测。
- 第 0.4 秒开放连招窗口。
- 第 0.6 秒动画播放结束。
- 第 0.6 秒调用 EndAbility。

技能可以通过 AbilityTask 和事件持续运行。

---

## 3.6 CommitAbility 提交技能

CommitAbility 是高频面试知识点。

假设技能需要：

- 消耗 20 蓝量。
- 进入 3 秒冷却。

简化调用流程如下。

```mermaid
flowchart TD
    A[CommitAbility] --> B[CommitCheck]
    B --> C[CheckCooldown]
    B --> D[CheckCost]
    C --> E{检查通过}
    D --> E
    E -->|通过| F[CommitExecute]
    E -->|失败| G[返回 false]
    F --> H[ApplyCooldown]
    F --> I[ApplyCost]
```

### 为什么 CanActivateAbility 已经检查过，还需要 CommitCheck？

假设一个技能需要蓄力两秒。

| 时间 | 行为 | 当前蓝量 |
|---|---|---:|
| 0s | 激活技能，检查通过 | 100 |
| 1s | 被敌人的吸蓝技能命中 | 10 |
| 2s | 蓄力结束，准备释放 | 10 |

此时技能需要消耗 20 蓝量，已经无法满足条件。

因此提交阶段需要重新检查。

### CommitAbility 会自动调用吗？

通常需要开发者在合适的时机主动调用。

| 提交时机 | 适用场景 |
|---|---|
| 激活时 | 普攻、闪避、瞬发技能 |
| 蓄力完成时 | 蓄力攻击 |
| 发射子弹时 | 射击技能 |
| 命中时 | 命中才消耗资源的技能 |
| 分阶段提交 | 持续施法、多段技能 |

已经提交的消耗和冷却，在普通技能取消时不会自动返还。需要退款或缩短冷却时，应当实现对应的玩法规则。

---

## 3.7 EndAbility 与 CancelAbility

| 对比项 | EndAbility | CancelAbility |
|---|---|---|
| 含义 | 结束技能 | 请求取消技能 |
| 常见场景 | 动画播放完成 | 被眩晕、闪避取消 |
| 是否检查可取消性 | 常规结束不需要 | 可以被拒绝 |
| 是否触发取消相关通知 | 取决于结束路径 | 成功取消时触发 |
| 是否执行结束清理 | 是 | 成功取消后是 |
| 自动返还消耗 | 否 | 否 |

技能结束通常涉及：

- 清理 AbilityTask。
- 移除技能激活期间赋予的标签。
- 解除对其他技能的阻止。
- 更新技能激活计数。
- 通知 ASC。
- 必要时同步技能结束。
- 清理自定义攻击窗口、定时器和回调。

**EndAbility 不会自动移除所有由本技能产生的 GE。**

例如一个技能持续 0.5 秒，但产生的燃烧 Buff 持续 8 秒，技能结束后燃烧仍然可以继续生效。

如果忘记调用 EndAbility，可能造成技能无法再次激活、其他技能一直被阻止等问题。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-gameplay-abilities-in-unreal-engine?utm_source=chatgpt.com)

---

# 四、FGameplayAbilitySpec 技能授予记录

这是 GAS 中最容易混淆，也是非常容易被面试官深入追问的知识点。

## 4.1 AbilitySpec 到底是什么？

假设有一个火球术技能：

```cpp
UGA_FireBall
```

玩家 A 和玩家 B 都拥有这个技能。

| 数据 | 玩家 A | 玩家 B |
|---|---|---|
| 技能类型 | GA_FireBall | GA_FireBall |
| 技能等级 | 10 | 3 |
| 输入按键 | Q | E |
| 技能来源 | 法杖 | 天赋 |
| 是否激活 | 是 | 否 |

技能类型相同，但是玩家拥有的技能数据不同。

这些数据就需要通过 `FGameplayAbilitySpec` 管理。

## 4.2 AbilitySpec 数据结构

```cpp
// 简化结构
struct FGameplayAbilitySpec
{
    // 技能的唯一授予记录句柄
    FGameplayAbilitySpecHandle Handle;

    // 指向技能类默认对象 CDO
    TObjectPtr<UGameplayAbility> Ability;

    // 技能等级
    int32 Level;

    // 输入 ID
    int32 InputID;

    // 当前输入是否按下
    uint8 InputPressed;

    // 技能当前未结束的激活次数
    uint8 ActiveCount;

    // 技能来源，例如武器、装备
    TWeakObjectPtr<UObject> SourceObject;

    // 技能实例
    TArray<TObjectPtr<UGameplayAbility>>
        NonReplicatedInstances;

    TArray<TObjectPtr<UGameplayAbility>>
        ReplicatedInstances;
};
```

这里非常重要的一点是，`Spec.Ability` 指向 GA 的 **CDO（Class Default Object，类默认对象）**。

运行时技能实例由其他字段保存。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/FGameplayAbilitySpec?utm_source=chatgpt.com)

## 4.3 GA、CDO、AbilitySpec、Instance 的关系

```mermaid
flowchart TD
    A["UGA_FireBall<br/>技能类"] --> B["CDO<br/>共享默认对象"]

    C["玩家 A 的 ASC"] --> D["AbilitySpec A<br/>等级 10"]
    E["玩家 B 的 ASC"] --> F["AbilitySpec B<br/>等级 3"]

    D --> B
    F --> B

    D --> G["技能实例 A<br/>当前蓄力 2 秒"]
    F --> H["技能实例 B<br/>当前蓄力 0 秒"]
```

| 对象 | 负责保存的数据 |
|---|---|
| GA Class | 技能类型、行为定义 |
| GA CDO | 技能默认配置 |
| AbilitySpec | 技能等级、来源、授予句柄 |
| GA Instance | 技能运行中的临时状态 |
| AbilitySpecHandle | 定位某条技能记录 |

### 为什么不直接修改 CDO？

因为 CDO 是同一个类共享的默认对象。

如果将某个角色的当前目标、蓄力时间、命中列表写入 CDO，就可能导致多个角色之间的数据相互污染。

---

## 4.4 为什么需要 AbilitySpecHandle？

假设玩家装备两把武器，两把武器都授予了相同的技能。

```cpp
GA_FireBall
```

但是：

- 武器 A 授予 10 级火球术。
- 武器 B 授予 5 级火球术。

此时只根据技能 Class 无法唯一确定需要操作的授予记录。

可以保存各自的 Handle。

```cpp
FGameplayAbilitySpecHandle WeaponAHandle;
FGameplayAbilitySpecHandle WeaponBHandle;
```

卸下武器 A 时：

```cpp
ASC->ClearAbility(WeaponAHandle);
```

这样就可以准确移除对应技能。

另外，不建议长期缓存从技能列表中获得的 `FGameplayAbilitySpec*` 裸指针，因为容器发生变化后指针可能失效。需要时通过 Handle 重新查找。

---

# 五、GA 的实例化策略

Instancing Policy（实例化策略）决定 GA 对象如何创建和复用。

## 5.1 三种实例化策略

| 策略 | 中文含义 | 实例数量 | 特点 |
|---|---|---|---|
| NonInstanced | 不实例化 | 使用 CDO | 无独立运行时成员状态 |
| InstancedPerActor | 每条角色技能记录复用实例 | 通常一个 | 开销适中，常用 |
| InstancedPerExecution | 每次执行创建实例 | 每次激活一个 | 状态隔离，创建成本更高 |

UE5.5 起，Epic 已将旧的 NonInstanced 策略标记为弃用，并推荐使用 InstancedPerActor 作为默认选择。阅读旧教程与旧项目时仍然会经常遇到 NonInstanced。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/Abilities/EGameplayAbilityInstancingPolicy-?application_version=5.5\&utm_source=chatgpt.com)

## 5.2 InstancedPerActor

动作游戏中非常常用。

```cpp
UGA_Attack::UGA_Attack()
{
    InstancingPolicy =
        EGameplayAbilityInstancingPolicy::
        InstancedPerActor;
}
```

```mermaid
flowchart TD
    A[玩家 A 的攻击技能实例] --> B[第一次攻击]
    A --> C[第二次攻击]
    A --> D[第三次攻击]
```

相同授予记录的技能实例会重复使用。

优点：

- 减少 UObject 创建。
- 减少垃圾回收压力。
- 可以保存成员变量。
- 适合高频使用的技能。

缺点：

- 每次激活前需要清理上一次的临时数据。
- 同一个实例的并发执行受到限制。

例如：

```cpp
// 本次攻击已经命中的目标
TSet<TWeakObjectPtr<AActor>> HitActors;

// 当前连招段数
int32 ComboIndex;

// 当前攻击目标
TWeakObjectPtr<AActor> CurrentTarget;
```

在每次攻击开始时，需要根据设计重置相应数据。

```cpp
HitActors.Reset();

CurrentTarget.Reset();
```

否则可能出现第二次攻击无法命中第一次攻击过的敌人。

## 5.3 InstancedPerExecution

每次技能执行都会创建一个新的实例。

```mermaid
flowchart TD
    A[同一个 AbilitySpec] --> B[第一次执行实例]
    A --> C[第二次执行实例]
    A --> D[第三次执行实例]
```

适合需要独立运行时数据、并且允许多个执行过程并存的技能。

缺点是频繁创建 UObject 会带来对象分配和 GC 成本。

### 项目推荐

| 技能类型 | 推荐策略 |
|---|---|
| 普攻 | InstancedPerActor |
| 闪避 | InstancedPerActor |
| 连招 | InstancedPerActor |
| 蓄力攻击 | InstancedPerActor |
| 大招 | 通常 InstancedPerActor |
| 需要相互独立的并发技能 | InstancedPerExecution |

---

# 六、GameplayTag 游戏标签

**GameplayTag 是 GAS 中实现战斗状态管理的核心机制。**

它使用层级结构描述状态、能力、输入、事件和效果分类。

## 6.1 常见标签设计

| 标签 | 中文含义 |
|---|---|
| State.Dead | 死亡 |
| State.Stunned | 眩晕 |
| State.Attacking | 攻击中 |
| State.Dodging | 闪避中 |
| State.Invincible | 无敌 |
| State.SuperArmor | 霸体 |
| State.Parrying | 弹反中 |
| State.HitReaction | 受击中 |
| Ability.Attack.Normal | 普通攻击技能 |
| Ability.Attack.Heavy | 重击技能 |
| Ability.Dodge | 闪避技能 |
| Cooldown.Skill.Q | Q 技能冷却 |
| Input.Attack | 攻击输入 |
| Event.Attack.Hit | 攻击命中事件 |
| Damage.Element.Fire | 火元素伤害 |
| GameplayCue.Hit.Fire | 火焰受击表现 |

## 6.2 为什么使用 Tag，而不是大量 bool？

传统写法：

```cpp
bool bIsDead;
bool bIsAttacking;
bool bIsDodging;
bool bIsStunned;
bool bIsInvincible;
bool bIsSuperArmor;
```

当状态越来越多时，技能之间的依赖关系会变得复杂。

使用 GameplayTag 后，可以把技能条件配置为标签集合。

```cpp
if (ASC->HasMatchingGameplayTag(
    TAG_State_Stunned))
{
    return;
}
```

或者检查多个状态。

```cpp
FGameplayTagContainer BlockedTags;

BlockedTags.AddTag(TAG_State_Dead);
BlockedTags.AddTag(TAG_State_Stunned);
BlockedTags.AddTag(TAG_State_Frozen);

if (ASC->HasAnyMatchingGameplayTags(BlockedTags))
{
    return;
}
```

标签可以通过数据配置进行组合，也可以使用 GameplayTagQuery 描述更复杂的逻辑。

---

## 6.3 GameplayTag 的层级匹配

假设角色拥有：

```cpp
State.Control.Stun
```

查询结果如下。

| 查询标签 | 普通层级匹配 |
|---|---|
| State | true |
| State.Control | true |
| State.Control.Stun | true |
| State.Control.Frozen | false |

```cpp
Tag.MatchesTag(ParentTag);
```

允许向父层级匹配。

```cpp
Tag.MatchesTagExact(OtherTag);
```

要求完全相同。

匹配具有方向性，拥有子标签可以匹配父标签，反过来不成立。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/GameplayTags/MatchesTag?utm_source=chatgpt.com)

---

## 6.4 GameplayTag 为什么需要引用计数？

假设角色同时获得两个无敌效果。

- 闪避赋予 0.3 秒无敌。
- 大招赋予 2 秒无敌。

如果使用 bool：

```cpp
bInvincible = true;
```

闪避结束后：

```cpp
bInvincible = false;
```

此时大招还没有结束，却提前失去了无敌状态。

GAS 使用标签计数解决这个问题。

| 时间 | 行为 | State.Invincible 计数 | 是否无敌 |
|---|---|---:|---|
| 0s | 闪避开始 | 1 | 是 |
| 0.1s | 大招开始 | 2 | 是 |
| 0.3s | 闪避结束 | 1 | 是 |
| 2.1s | 大招结束 | 0 | 否 |

底层相关数据结构：

```cpp
FGameplayTagCountContainer
```

简化理解：

```cpp
TMap<FGameplayTag, int32> TagCountMap;
```

只要标签计数大于零，就意味着对应状态存在。

---

## 6.5 GA 中最重要的标签配置

| 配置 | 中文含义 | 示例 |
|---|---|---|
| Asset Tags / Ability Tags | 技能自身分类 | Ability.Attack |
| Activation Owned Tags | 技能执行期间赋予角色的标签 | State.Attacking |
| Activation Required Tags | 激活必须拥有的标签 | State.Grounded |
| Activation Blocked Tags | 存在时禁止激活 | State.Dead |
| Block Abilities With Tag | 阻止其他技能激活 | Ability.Attack |
| Cancel Abilities With Tag | 取消正在执行的技能 | Ability.Attack |

不同 UE5 小版本中，部分标签配置的名称和访问接口有所变化。

### 举例：闪避取消普通攻击

普通攻击 GA：

| 配置 | 内容 |
|---|---|
| Asset Tags | Ability.Attack.Normal |
| Activation Owned Tags | State.Attacking |
| Activation Blocked Tags | State.Dead、State.Stunned |

闪避 GA：

| 配置 | 内容 |
|---|---|
| Asset Tags | Ability.Dodge |
| Activation Owned Tags | State.Dodging |
| Cancel Abilities With Tag | Ability.Attack |
| Activation Blocked Tags | State.Dead、State.Stunned |

当闪避激活时，GAS 可以尝试取消正在运行的攻击技能。

### Block 和 Cancel 有什么区别？

- **Block** 阻止新的技能激活。
- **Cancel** 尝试终止已经激活的技能。

如果攻击技能当前不可取消，Cancel 可能失败。

实际动作游戏还需要根据动画阶段设置取消窗口，避免角色在任意帧都可以闪避。

---

## 6.6 GameplayTag 的添加方式

| 方式 | 生命周期 | 常见使用场景 |
|---|---|---|
| Activation Owned Tags | 跟随 GA | 攻击中、施法中 |
| GE Granted Tags | 跟随 GE | 无敌、霸体、眩晕 |
| Loose GameplayTag | 开发者手动管理 | 自定义临时状态 |
| 显式复制的 Loose Tag | 开发者控制 | 需要同步的手动状态 |

需要注意普通 Loose GameplayTag 不会因为调用添加接口就自动完成网络同步。

技能分类标签和 GE 自身的 Asset Tags 也不会自动变成角色拥有的状态标签。

在较新的 UE5 GE 配置中，可以通过 `UTargetTagsGameplayEffectComponent` 给目标赋予标签，通过 `UAssetTagsGameplayEffectComponent` 标记 GE 自身。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/gameplay-effects-for-the-gameplay-ability-system-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 七、AttributeSet 属性系统

对应类：

```cpp
UAttributeSet
```

用于管理角色身上的数值属性。

## 7.1 常见属性设计

| 属性 | 中文含义 |
|---|---|
| Health | 当前生命值 |
| MaxHealth | 最大生命值 |
| Mana | 当前法力 |
| Stamina | 耐力 |
| AttackPower | 攻击力 |
| Defense | 防御力 |
| CriticalRate | 暴击率 |
| CriticalDamage | 暴击伤害 |
| MoveSpeed | 移动速度 |
| AttackSpeed | 攻击速度 |
| Toughness | 韧性 |
| Shield | 护盾 |
| IncomingDamage | 待结算伤害 |

大型项目可以拆分多个 AttributeSet。

```cpp
UHealthAttributeSet    // 生命、护盾
UCombatAttributeSet    // 攻击、防御、暴击
UMovementAttributeSet  // 移动属性
UResourceAttributeSet  // 蓝量、耐力、能量
```

## 7.2 FGameplayAttributeData

GAS 中的属性通常通过以下类型声明：

```cpp
FGameplayAttributeData
```

例如：

```cpp
UPROPERTY(BlueprintReadOnly,
    ReplicatedUsing = OnRep_Health)
FGameplayAttributeData Health;
```

其核心包含两个值。

```cpp
// 简化结构
struct FGameplayAttributeData
{
    // 基础值
    float BaseValue;

    // 最终生效值
    float CurrentValue;
};
```

## 7.3 BaseValue 和 CurrentValue 的区别

**这是 GAS 高频面试题。**

假设角色基础攻击力为 100。

现在获得一个持续 10 秒的 Buff，攻击力增加 50。

| 时间 | BaseValue | CurrentValue |
|---|---:|---:|
| 初始状态 | 100 | 100 |
| 获得攻击 Buff | 100 | 150 |
| Buff 持续期间 | 100 | 150 |
| Buff 结束 | 100 | 100 |

如果角色在 Buff 期间升级，基础攻击力增加 20。

| 时间 | BaseValue | CurrentValue |
|---|---:|---:|
| 初始状态 | 100 | 100 |
| Buff 生效 | 100 | 150 |
| 角色升级 | 120 | 170 |
| Buff 结束 | 120 | 120 |

这样就不需要在 Buff 结束时保存和恢复旧攻击力。

底层通过属性聚合器 FAggregator 重新计算最终值。

### 注意几个容易出错的地方

- BaseValue 代表属性的基础值，**不等于最大值**。
- 当前生命值的 BaseValue 也可以随伤害和治疗不断变化。
- Instant GE 通常修改 BaseValue。
- 非周期性的 Duration、Infinite GE 通常提供临时修改器。
- 周期性 GE 每次执行时可以修改 BaseValue。

例如中毒每秒扣除 10 点生命值，中毒结束后已经扣除的生命值不会自动恢复。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/understanding-the-unreal-engine-gameplay-ability-system?lang=en-US\&utm_source=chatgpt.com)

---

## 7.4 FAggregator 属性聚合器

这是理解 Buff 系统底层实现的关键。

假设当前角色拥有：

- 基础攻击力 100。
- 武器增加 50。
- Buff 增加 20%。
- Debuff 减少 10%。

FAggregator 负责收集符合条件的属性修改器，计算当前生效值。

```mermaid
flowchart TD
    A["BaseValue<br/>基础攻击力 100"] --> E[FAggregator]
    B["武器加成 +50"] --> E
    C["攻击 Buff"] --> E
    D["攻击 Debuff"] --> E

    E --> F["CurrentValue<br/>最终攻击力"]
```

经典 GAS 单个计算通道的简化计算方式为：

\[
Value=
\frac{(Base+Additive)\times Multiplicative}
{Division}
\]

如果存在有效的 Override（覆盖），则会按照相应规则覆盖结果。

常见修改类型：

| 类型 | 含义 |
|---|---|
| Additive / AddBase | 加法 |
| Multiplicative / MultiplyAdditive | 乘法类聚合 |
| Division / DivideAdditive | 除法类聚合 |
| Override | 直接覆盖 |

注意，经典 GAS 同一通道内多个乘法类修改器通常按照相对于 1 的偏移量进行累加。

例如两个 1.5 倍增益：

\[
1+(1.5-1)+(1.5-1)=2
\]

最终可能为两倍，而非：

\[
1.5\times1.5=2.25
\]

实际结果还取决于使用的修饰操作、计算通道及引擎版本。如果战斗策划要求不同乘区独立相乘，就需要明确配置相应计算规则或使用自定义计算。

---

## 7.5 AttributeSet 常用回调

| 回调 | 调用时机 | 常用用途 |
|---|---|---|
| PreAttributeChange | CurrentValue 即将变化 | 限制移动速度等 |
| PreAttributeBaseChange | BaseValue 即将变化 | 限制基础值 |
| PreGameplayEffectExecute | GE 执行修改前 | 检查、拒绝本次修改 |
| PostGameplayEffectExecute | GE 执行修改后 | 处理伤害、死亡、治疗 |
| OnRep_Health | 属性网络复制到达时 | 更新客户端属性与预测协调 |

### PreAttributeChange

```cpp
void UMyAttributeSet::PreAttributeChange(
    const FGameplayAttribute& Attribute,
    float& NewValue)
{
    Super::PreAttributeChange(Attribute, NewValue);

    if (Attribute == GetMoveSpeedAttribute())
    {
        // 限制最终移动速度
        NewValue = FMath::Clamp(
            NewValue,
            100.f,
            1200.f);
    }
}
```

该函数适合调整即将赋给 CurrentValue 的值，但并不会永久修改聚合器内部的全部 Modifier 数据。

### PostGameplayEffectExecute

```cpp
void UMyAttributeSet::PostGameplayEffectExecute(
    const FGameplayEffectModCallbackData& Data)
{
    Super::PostGameplayEffectExecute(Data);

    if (Data.EvaluatedData.Attribute ==
        GetHealthAttribute())
    {
        // 限制当前血量
        SetHealth(FMath::Clamp(
            GetHealth(),
            0.f,
            GetMaxHealth()));
    }
}
```

它主要在 GE 实际执行并修改基础值之后触发，持续 Buff 的普通属性聚合变化不一定触发这个回调。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/UAttributeSet/PostGameplayEffectExecute?utm_source=chatgpt.com)

---

# 八、GE（GameplayEffect）游戏效果

GameplayEffect 是 GAS 中处理属性修改、Buff、Debuff、消耗、冷却的重要机制。

对应类：

```cpp
UGameplayEffect
```

例如：

```cpp
GE_Damage          // 伤害
GE_Heal            // 治疗
GE_Burn            // 燃烧
GE_Poison          // 中毒
GE_AttackUp        // 攻击力增加
GE_Stun            // 眩晕
GE_Cost            // 技能消耗
GE_Cooldown        // 技能冷却
GE_Invincible      // 无敌
```

## 8.1 GE 三种持续时间策略

| 类型 | 中文含义 | 生命周期 | 示例 |
|---|---|---|---|
| Instant | 瞬时 | 执行一次 | 伤害、治疗、扣蓝 |
| Has Duration | 有限持续时间 | 到期移除 | 增益、无敌、眩晕 |
| Infinite | 无限持续时间 | 主动移除 | 装备属性、永久光环 |

### Instant 瞬时效果

```cpp
GE_Damage
```

配置：

| 参数 | 数值 |
|---|---|
| Duration Policy | Instant |
| Attribute | Health |
| Modifier Op | Additive |
| Magnitude | -100 |

执行后生命值从 1000 变为 900。

在服务器正常运行路径下，这种瞬时效果通常不会长期保存在 ActiveGameplayEffects 中。

### Has Duration 持续效果

```cpp
GE_AttackUp
```

配置：

| 参数 | 数值 |
|---|---|
| Duration Policy | Has Duration |
| Duration | 10 秒 |
| Attribute | AttackPower |
| Modifier Op | Additive |
| Magnitude | +50 |

持续 10 秒，结束后移除相应修改器。

### Infinite 无限效果

例如装备武器。

```cpp
GE_WeaponAttribute
```

装备时应用，卸下时通过 Handle 移除。

```cpp
FActiveGameplayEffectHandle WeaponEffectHandle;

// 卸下装备时移除效果
ASC->RemoveActiveGameplayEffect(
    WeaponEffectHandle);
```

---

## 8.2 Period 周期效果

例如中毒技能。

| 配置项 | 数值 |
|---|---|
| Duration Policy | Has Duration |
| Duration | 5 秒 |
| Period | 1 秒 |
| Health 修改 | -10 |
| Execute Periodic Effect On Application | false |

每隔一秒执行一次效果。

Period 和 Duration 是两个独立概念。

- Duration 决定效果存在多久。
- Period 决定效果多久执行一次。

是否在应用时立即执行，会影响首次扣血时间。持续时间边界也需要结合项目实际 Tick 与定时器执行情况测试。

---

## 8.3 GE 的核心配置

| 配置 | 作用 |
|---|---|
| Duration Policy | 持续类型 |
| Duration Magnitude | 持续时间 |
| Period | 执行周期 |
| Modifiers | 属性修改器 |
| Executions | 自定义执行计算 |
| Gameplay Cues | 表现效果 |
| Stacking | 叠加规则 |
| Granted Tags | 给目标施加标签 |
| Application Requirements | 应用条件 |
| Ongoing Requirements | 持续生效条件 |
| Immunity | 效果免疫 |

较新的 UE5 版本将很多 GE 行为拆分为 GameplayEffectComponent，可以通过组合组件完成标签授予、免疫、效果移除等功能。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/gameplay-effects-for-the-gameplay-ability-system-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 九、GameplayEffectSpec 与 ActiveGameplayEffect

和 GA 一样，GE 也有定义数据与运行时数据。

## 9.1 三个对象的区别

| 对象 | 中文含义 | 作用 |
|---|---|---|
| UGameplayEffect | 效果定义 | 保存效果的默认配置 |
| FGameplayEffectSpec | 效果规格数据 | 保存本次应用的等级、参数、上下文 |
| FActiveGameplayEffect | 正在生效的效果记录 | 保存持续效果的时间、句柄、运行状态 |

```mermaid
flowchart TD
    A["GE_Damage<br/>伤害效果定义"] --> B["EffectSpec A<br/>伤害 100"]
    A --> C["EffectSpec B<br/>伤害 500"]

    B --> D[敌人 A]
    C --> E[敌人 B]

    F["GE_Burn<br/>燃烧效果定义"] --> G["EffectSpec<br/>持续 5 秒"]
    G --> H["ActiveGameplayEffect<br/>运行中的燃烧效果"]
```

## 9.2 为什么需要 EffectSpec？

假设有 100 个技能都可以造成伤害。

没有必要创建 100 个仅仅伤害数值不同的 GE。

可以复用一个：

```cpp
GE_Damage
```

在每次应用时，将不同的伤害值放进 EffectSpec。

```cpp
// 简化结构
struct FGameplayEffectSpec
{
    // 效果定义
    TObjectPtr<const UGameplayEffect> Def;

    // 效果等级
    float Level;

    // 持续时间
    float Duration;

    // 周期
    float Period;

    // 效果上下文
    FGameplayEffectContextHandle EffectContext;

    // 调用方传入的动态数值
    TMap<FGameplayTag, float>
        SetByCallerTagMagnitudes;

    // 捕获的属性数据
    FGameplayEffectAttributeCaptureSpecContainer
        CapturedRelevantAttributes;
};
```

## 9.3 SetByCaller 动态传值

动作游戏中使用频率非常高。

假设使用以下标签传递伤害：

```cpp
Data.Damage
```

技能在命中目标后：

```cpp
// 示例假设已经在服务器完成命中验证
void ApplyDamageEffect(
    UAbilitySystemComponent* SourceASC,
    UAbilitySystemComponent* TargetASC,
    TSubclassOf<UGameplayEffect> DamageClass,
    const FHitResult& HitResult,
    float Damage)
{
    if (!SourceASC || !TargetASC || !DamageClass)
    {
        return;
    }

    // 创建效果上下文
    FGameplayEffectContextHandle Context =
        SourceASC->MakeEffectContext();

    // 记录命中位置、骨骼等信息
    Context.AddHitResult(HitResult, true);

    // 创建本次伤害的运行时数据
    FGameplayEffectSpecHandle SpecHandle =
        SourceASC->MakeOutgoingSpec(
            DamageClass,
            1.f,
            Context);

    if (!SpecHandle.IsValid())
    {
        return;
    }

    // 动态传入正数伤害值
    SpecHandle.Data->SetSetByCallerMagnitude(
        TAG_Data_Damage,
        Damage);

    // 将效果应用到目标
    SourceASC->ApplyGameplayEffectSpecToTarget(
        *SpecHandle.Data.Get(),
        TargetASC);
}
```

这里假设 GE 的 Modifier 使用 SetByCaller，并将正数伤害写入 `IncomingDamage`，随后统一结算。

如果 Modifier 直接修改 Health，通常需要传入负值或通过计算转换符号。

---

# 十、GAS 伤害计算系统

这是动作游戏战斗开发最核心的部分之一。

## 10.1 GAS 常用的数值计算方式

| 方式 | 中文含义 | 适用场景 |
|---|---|---|
| Scalable Float | 可缩放数值 | 固定伤害、等级成长曲线 |
| Attribute Based | 基于属性计算 | 按最大生命值治疗 |
| SetByCaller | 调用方动态传值 | 技能倍率、动态伤害 |
| MMC | 自定义修改器数值计算 | Buff 加成、动态消耗 |
| ExecCalc | 自定义执行计算 | 暴击、防御、抗性、伤害结算 |

## 10.2 MMC 与 ExecCalc 的区别

| 对比项 | MMC | ExecCalc |
|---|---|---|
| 完整类名 | UGameplayModMagnitudeCalculation | UGameplayEffectExecutionCalculation |
| 主要输出 | 一个 Modifier 的数值 | 零个或多个属性修改结果 |
| 能否读取多个属性 | 可以 | 可以 |
| 适合持续 Buff | 是 | 通常不用于普通持续聚合 |
| 适合复杂伤害 | 可以处理部分计算 | 非常适合 |
| 常规 GAS 客户端预测 | 满足条件时可以 | 通常由服务器权威执行 |
| 常见用途 | 消耗、攻击加成 | 伤害、治疗、复杂结算 |

### MMC 示例

假设技能消耗为最大法力的 10%。

\[
Cost=MaxMana\times0.1
\]

当 MaxMana 为 500 时，技能消耗为 50。

这种只需要输出一个数值的计算就很适合使用 MMC。

---

## 10.3 ExecCalc 复杂伤害计算

假设我们设计一套示例伤害公式。

\[
基础伤害=攻击力\times技能倍率
\]

\[
防御系数=\frac{100}{100+防御力}
\]

\[
最终伤害=基础伤害\times防御系数
\times暴击系数\times抗性系数
\]

假设：

| 属性 | 数值 |
|---|---:|
| 攻击力 | 1000 |
| 技能倍率 | 200% |
| 敌人防御力 | 100 |
| 暴击倍率 | 150% |
| 元素抗性 | 20% |

计算过程：

\[
1000\times2=2000
\]

\[
2000\times\frac{100}{100+100}=1000
\]

\[
1000\times1.5=1500
\]

\[
1500\times0.8=1200
\]

最终造成 1200 点伤害。

这是用于讲解的项目自定义公式，GAS 本身没有规定统一的伤害计算公式。

### ExecCalc 示例

```cpp
void UDamageExecution::
Execute_Implementation(
    const FGameplayEffectCustomExecutionParameters&
        ExecutionParams,

    FGameplayEffectCustomExecutionOutput&
        OutExecutionOutput) const
{
    // 获取本次伤害的 EffectSpec
    const FGameplayEffectSpec& Spec =
        ExecutionParams.GetOwningSpec();

    // 读取技能倍率
    float SkillRate =
        Spec.GetSetByCallerMagnitude(
            TAG_Data_SkillRate,
            false,
            1.f);

    float AttackPower = 0.f;
    float Defense = 0.f;

    FAggregatorEvaluateParameters Params;

    // 设置来源和目标标签
    Params.SourceTags =
        Spec.CapturedSourceTags.GetAggregatedTags();

    Params.TargetTags =
        Spec.CapturedTargetTags.GetAggregatedTags();

    // 读取攻击者攻击力
    ExecutionParams
        .AttemptCalculateCapturedAttributeMagnitude(
            AttackPowerDef,
            Params,
            AttackPower);

    // 读取目标防御力
    ExecutionParams
        .AttemptCalculateCapturedAttributeMagnitude(
            DefenseDef,
            Params,
            Defense);

    Defense = FMath::Max(0.f, Defense);

    // 计算基础伤害
    float Damage = AttackPower * SkillRate;

    // 防御减伤
    Damage *= 100.f / (100.f + Defense);

    // 输出待结算伤害
    OutExecutionOutput.AddOutputModifier(
        FGameplayModifierEvaluatedData(
            UMyAttributeSet::
                GetIncomingDamageAttribute(),

            EGameplayModOp::Additive,

            FMath::Max(0.f, Damage)));
}
```

示例省略了属性捕获定义、构造函数注册以及暴击和抗性部分。实际实现需要将 `AttackPowerDef`、`DefenseDef` 注册到 `RelevantAttributesToCapture`，并处理捕获失败。

---

## 10.4 属性捕获 Capture 与 Snapshot

伤害计算需要读取攻击者和受击者的属性。

GAS 提供属性捕获机制。

| 参数 | 含义 |
|---|---|
| Source | 效果来源，例如攻击者 |
| Target | 效果目标，例如受击者 |
| Snapshot | 是否在捕获时保存数值快照 |

### 举例：火球飞行过程中攻击力发生变化

玩家释放火球时攻击力为 1000，火球飞行两秒。

飞行过程中玩家获得攻击 Buff，攻击力变成 1500。

火球命中时应该使用哪个值？

| 设计 | 使用的攻击力 |
|---|---:|
| 释放时锁定攻击力 | 1000 |
| 命中时实时读取攻击力 | 1500 |

GAS 中可以通过捕获时机和 Snapshot 配置实现不同需求。

| 捕获对象 | Snapshot = true | Snapshot = false |
|---|---|---|
| Source | 创建 Spec 时捕获 | 保留对应属性聚合器关联，在求值时读取 |
| Target | 应用到目标时捕获 | 应用时建立关联，在求值时读取 |

如果希望火球使用释放时攻击力，需要在发射时创建 EffectSpec 并快照 Source 属性。

如果直到命中后才创建 Spec，即使开启 Snapshot，也只能得到命中时创建 Spec 所对应的攻击力。

---

# 十一、为什么使用 IncomingDamage，而不直接扣血？

这是中高级 GAS 面试常见问题。

假设要处理以下战斗规则：

- 无敌。
- 护盾。
- 伤害减免。
- 免死。
- 锁血。
- 伤害统计。
- 受击事件。
- 死亡判定。
- 伤害数字。

如果所有技能都直接修改 Health，这些规则就需要在多个地方处理。

更加方便的做法是使用 Meta Attribute（中间属性）。

```cpp
IncomingDamage
```

它用于临时保存本次需要结算的伤害。

## 11.1 伤害结算流程

```mermaid
flowchart TD
    A[攻击命中] --> B[创建 Damage EffectSpec]
    B --> C[ExecCalc 计算伤害]
    C --> D[写入 IncomingDamage]
    D --> E[PostGameplayEffectExecute]

    E --> F{是否无敌}
    F -->|是| G[忽略伤害]
    F -->|否| H[护盾吸收]

    H --> I[扣除生命值]
    I --> J{生命值是否归零}

    J -->|是| K[死亡处理]
    J -->|否| L[受击处理]
```

## 11.2 代码示例

```cpp
void UMyAttributeSet::PostGameplayEffectExecute(
    const FGameplayEffectModCallbackData& Data)
{
    Super::PostGameplayEffectExecute(Data);

    if (Data.EvaluatedData.Attribute !=
        GetIncomingDamageAttribute())
    {
        return;
    }

    // 获取本次待处理伤害
    float Damage = GetIncomingDamage();

    // 立即清零，避免影响下次结算
    SetIncomingDamage(0.f);

    if (Damage <= 0.f)
    {
        return;
    }

    UAbilitySystemComponent& TargetASC =
        Data.Target;

    // 无敌判定
    if (TargetASC.HasMatchingGameplayTag(
        TAG_State_Invincible))
    {
        return;
    }

    // 优先扣除护盾
    float AbsorbDamage =
        FMath::Min(
            FMath::Max(GetShield(), 0.f),
            Damage);

    SetShield(GetShield() - AbsorbDamage);

    Damage -= AbsorbDamage;

    // 记录旧生命值
    float OldHealth = GetHealth();

    // 扣除剩余伤害
    float NewHealth = FMath::Clamp(
        OldHealth - Damage,
        0.f,
        GetMaxHealth());

    SetHealth(NewHealth);

    // 仅在生命值首次归零时触发
    if (OldHealth > 0.f && NewHealth <= 0.f)
    {
        // 项目自定义死亡事件
        HandleDeath(Data);
    }
}
```

Meta Attribute 通常不需要复制给客户端，客户端主要关心最终生命值、护盾值和必要的战斗表现。

Lyra 的伤害与治疗设计也使用类似的中间属性与自定义 Execution 机制。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/abilities-in-lyra-in-unreal-engine?utm_source=chatgpt.com)

---

# 十二、Buff 与 Debuff 系统

## 12.1 Buff 叠加策略

假设一个燃烧 Buff：

- 每层每秒造成 10 点伤害。
- 最多叠加 5 层。
- 持续 5 秒。

需要处理的问题包括：

- 重复施加是否增加层数？
- 是否刷新持续时间？
- 不同玩家是否共用层数？
- 达到最大层数后如何处理？
- 到期后一次移除还是逐层移除？

GAS 的 Stacking（叠加）系统提供了相应配置。

## 12.2 Stacking Type

| 类型 | 中文含义 | 说明 |
|---|---|---|
| None | 不合并叠层 | 每个效果独立存在 |
| AggregateBySource | 按来源叠加 | 不同来源分别累计 |
| AggregateByTarget | 按目标叠加 | 不同来源可以共同累计 |

例如玩家 A 和玩家 B 同时攻击 Boss。

玩家 A 施加三层燃烧，玩家 B 施加两层。

| 叠加策略 | Boss 身上的效果 |
|---|---|
| None | 五个独立效果 |
| AggregateBySource | A 三层、B 两层 |
| AggregateByTarget | 总计五层 |

### 常见叠加配置

| 配置 | 作用 |
|---|---|
| Stack Limit Count | 最大叠加层数 |
| Stack Duration Refresh Policy | 是否刷新持续时间 |
| Stack Period Reset Policy | 是否重置周期 |
| Stack Expiration Policy | 到期后如何处理层数 |
| Overflow Effects | 超过最大层数触发额外效果 |

例如元素积累机制可以利用叠层和溢出效果实现，但复杂的元素反应通常还需要独立的战斗规则。

---

# 十三、AbilityTask 技能异步任务

对应类：

```cpp
UAbilityTask
```

GA 通常依赖 AbilityTask 完成跨帧执行的技能逻辑。

## 13.1 为什么需要 AbilityTask？

假设一个攻击技能包括：

1. 播放攻击动画。
2. 等待 0.2 秒。
3. 开启攻击判定。
4. 等待连招输入。
5. 关闭攻击判定。
6. 等待动画结束。
7. 结束技能。

这种操作会跨越多个游戏帧，需要管理等待过程、回调和取消。

AbilityTask 就是用来组织这类逻辑的。

**AbilityTask 的异步不代表在后台线程执行。** 大部分技能任务通过游戏线程事件、定时器、委托或 Tick 跨帧运行。

## 13.2 常用 AbilityTask

| AbilityTask | 作用 |
|---|---|
| PlayMontageAndWait | 播放动画并监听结束 |
| WaitGameplayEvent | 等待 GameplayEvent |
| WaitDelay | 等待指定时间 |
| WaitInputPress | 等待按键按下 |
| WaitInputRelease | 等待按键松开 |
| WaitTargetData | 等待目标数据 |
| WaitGameplayTagAdded | 等待标签添加 |
| WaitGameplayTagRemoved | 等待标签移除 |
| WaitAttributeChange | 等待属性变化 |
| ApplyRootMotionConstantForce | 施加持续移动力 |
| ApplyRootMotionMoveToForce | 移动到指定位置 |

## 13.3 播放攻击动画

```cpp
UAbilityTask_PlayMontageAndWait* Task =
    UAbilityTask_PlayMontageAndWait::
        CreatePlayMontageAndWaitProxy(
            this,
            NAME_None,
            AttackMontage,
            1.f);

if (!Task)
{
    // 按项目规则结束技能
    return;
}

// 动画正常结束
Task->OnCompleted.AddDynamic(
    this,
    &UGA_Attack::OnMontageCompleted);

// 被其他动画打断
Task->OnInterrupted.AddDynamic(
    this,
    &UGA_Attack::OnMontageInterrupted);

// 任务取消
Task->OnCancelled.AddDynamic(
    this,
    &UGA_Attack::OnMontageCancelled);

// 启动任务
Task->ReadyForActivation();
```

相关回调：

| 回调 | 含义 |
|---|---|
| OnCompleted | 动画完整播放结束 |
| OnBlendOut | 动画开始淡出 |
| OnInterrupted | 动画被其他蒙太奇打断 |
| OnCancelled | 任务或技能被取消 |

要避免多个回调重复结束技能或重复结算伤害。

## 13.4 AbilityTask 生命周期

```mermaid
flowchart TD
    A[创建 AbilityTask] --> B[绑定委托]
    B --> C[ReadyForActivation]
    C --> D[Activate]
    D --> E[等待事件或跨帧运行]
    E --> F[广播结果]
    F --> G[EndTask]
    G --> H[OnDestroy 清理]
```

技能结束时，相关任务也会进入结束和清理流程。自定义任务应在 OnDestroy 中解除外部委托、定时器和其他资源。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/gameplay-ability-tasks-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 十四、GameplayEvent 游戏事件

GameplayEvent 用于在不同模块之间传递事件和数据。

例如动画系统需要告诉技能系统：

- 攻击判定开始。
- 攻击判定结束。
- 开启连招窗口。
- 开启取消窗口。
- 发射子弹。
- 触发弹反。

## 14.1 动画通知与 GAS 结合

```mermaid
flowchart TD
    A[GA_Attack] --> B[播放 Montage]
    B --> C[AnimNotify 动画通知]
    C --> D[发送 GameplayEvent]
    D --> E[ASC 接收事件]
    E --> F[WaitGameplayEvent]
    F --> G[执行攻击检测]
```

动画通知中发送事件：

```cpp
FGameplayEventData Payload;

Payload.EventTag =
    TAG_Event_Attack_Hit;

Payload.Instigator =
    MeshComp->GetOwner();

UAbilitySystemBlueprintLibrary::
    SendGameplayEventToActor(
        MeshComp->GetOwner(),
        TAG_Event_Attack_Hit,
        Payload);
```

GA 中监听：

```cpp
UAbilityTask_WaitGameplayEvent* Task =
    UAbilityTask_WaitGameplayEvent::
        WaitGameplayEvent(
            this,
            TAG_Event_Attack_Hit);

Task->EventReceived.AddDynamic(
    this,
    &UGA_Attack::OnAttackEvent);

Task->ReadyForActivation();
```

## 14.2 FGameplayEventData

常用字段如下。

| 字段 | 含义 |
|---|---|
| EventTag | 事件类型 |
| Instigator | 发起者 |
| Target | 目标 |
| EventMagnitude | 事件数值 |
| TargetData | 目标数据 |
| OptionalObject | 可选对象 |
| ContextHandle | 效果上下文 |
| InstigatorTags | 施法者标签 |
| TargetTags | 目标标签 |

### 注意网络问题

`SendGameplayEventToActor()` 本身不会自动把任意本地事件发送到服务器。

如果客户端 AnimNotify 触发了命中事件，服务器不一定也会收到。

多人游戏需要明确选择：

- 服务器独立驱动攻击时间轴。
- 服务器运行相应动画并处理通知。
- 客户端发送 TargetData，服务器重新校验。
- 使用专门的网络 RPC 和历史碰撞回溯机制。

---

# 十五、GameplayCue 游戏表现系统

GameplayCue 主要用于处理：

- Niagara 粒子特效。
- 攻击音效。
- 命中特效。
- Buff 特效。
- 镜头震动。
- 伤害数字。
- 材质变化。

常见标签：

```cpp
GameplayCue.Hit.Fire
GameplayCue.Hit.Ice
GameplayCue.Buff.Shield
GameplayCue.Skill.Ultimate
```

## 15.1 GameplayCue 两种常用类型

| 类型 | 特点 | 使用场景 |
|---|---|---|
| GameplayCueNotify_Static | 通常无独立运行时 Actor 状态 | 瞬时命中特效、音效 |
| GameplayCueNotify_Actor | 有独立 Actor 实例，可管理持续表现 | 护盾、燃烧、持续光环 |

## 15.2 GameplayCue 生命周期

| 事件 | 作用 |
|---|---|
| OnActive | 效果首次激活时 |
| WhileActive | 效果处于生效状态时建立持续表现 |
| OnRemove | 效果移除时 |
| OnExecute | 瞬时执行表现 |

注意 `WhileActive` 不代表每帧 Tick。

例如燃烧 Buff：

- OnActive 播放点燃特效。
- WhileActive 建立持续燃烧粒子。
- OnExecute 播放周期性的火焰表现。
- OnRemove 关闭燃烧粒子。

## 15.3 为什么伤害不能写在 GameplayCue 中？

因为 GameplayCue 主要承担表现职责，网络传递和执行时机不能作为权威战斗结算的保证。

正确的职责划分：

| 逻辑 | 负责模块 |
|---|---|
| 扣除生命值 | GE / AttributeSet |
| 死亡判定 | 服务器战斗逻辑 |
| 是否无敌 | Tag / GE / 战斗规则 |
| 播放受击火花 | GameplayCue |
| 播放受击音效 | GameplayCue |
| 显示伤害数字 | GameplayCue 或 UI 事件 |

这样即使客户端关闭特效、特效资源加载失败，也不会影响最终战斗结果。

---

# 十六、GAS 如何实现技能冷却和消耗？

## 16.1 技能消耗 Cost

创建：

```cpp
GE_Cost_SkillQ
```

配置：

| 参数 | 数值 |
|---|---|
| Duration Policy | Instant |
| Attribute | Mana |
| Modifier Op | Additive |
| Magnitude | -20 |

将这个 GE 配置给 GA 的 Cost Gameplay Effect。

激活时：

```cpp
CheckCost();
```

检查资源是否足够。

提交时：

```cpp
ApplyCost();
```

应用消耗效果。

---

## 16.2 技能冷却 Cooldown

创建：

```cpp
GE_Cooldown_SkillQ
```

配置：

| 参数 | 数值 |
|---|---|
| Duration Policy | Has Duration |
| Duration | 3 秒 |
| Granted Tags | Cooldown.Skill.Q |

执行流程：

```mermaid
flowchart TD
    A[释放技能] --> B[CommitAbility]
    B --> C[应用冷却 GE]
    C --> D[获得 Cooldown.Skill.Q]
    D --> E[再次释放技能]
    E --> F[CheckCooldown 检查失败]
    C --> G[3 秒后 GE 到期]
    G --> H[移除冷却标签]
    H --> I[允许重新激活]
```

这种机制的优点是冷却直接复用了 GE 的生命周期和 Tag 系统。

### 如何实现公共冷却？

例如三个技能共享 1 秒公共冷却。

让相应技能检查共同的标签：

```cpp
Cooldown.Global
```

释放技能时，根据项目规则同时应用：

```cpp
GE_GlobalCooldown   // 公共冷却
GE_SkillCooldown    // 技能独立冷却
```

### 如何实现动态冷却缩减？

例如基础冷却 10 秒，冷却缩减 30%。

\[
实际冷却时间=10\times(1-0.3)=7秒
\]

可以通过 MMC 或 SetByCaller 动态计算 GE 的持续时间。

---

# 十七、GAS 网络同步与客户端预测

**这是中高级 UE5 客户端岗位非常重要的一部分。**

## 17.1 为什么需要客户端预测？

假设玩家网络 RTT（往返延迟）为 120ms。

如果每次释放技能都需要等待服务器确认，玩家按下攻击键后，需要等待约 120ms 才能看到动作。

对于动作游戏，这种操作延迟非常明显。

客户端预测允许本地玩家立即执行允许预测的技能逻辑。

## 17.2 Net Execution Policy 网络执行策略

| 策略 | 中文含义 | 客户端 | 服务器 | 常用场景 |
|---|---|---|---|---|
| LocalOnly | 仅本地执行 | 执行 | 通常不执行 | 本地 UI、表现 |
| LocalPredicted | 本地预测 | 立即执行 | 权威执行 | 普攻、闪避、技能 |
| ServerOnly | 仅服务器执行 | 不执行 GA 主体 | 执行 | AI、权威结算 |
| ServerInitiated | 服务器发起 | 收到激活后执行 | 先执行 | 服务器触发的玩家能力 |

动作游戏玩家技能常用：

```cpp
NetExecutionPolicy =
    EGameplayAbilityNetExecutionPolicy::
    LocalPredicted;
```

---

## 17.3 客户端预测完整流程

假设：

- 当前蓝量 100。
- 技能消耗 20。
- 技能冷却 3 秒。
- 网络 RTT 120ms。

```mermaid
sequenceDiagram
    participant C as 本地客户端
    participant S as 服务器
    participant O as 其他客户端

    C->>C: 按下攻击键
    C->>C: 创建 PredictionKey
    C->>C: 预测播放动画、蓝量变为80
    C->>S: 请求激活技能及预测键

    S->>S: 检查技能条件
    S->>S: 权威扣蓝、应用冷却
    S-->>C: 确认激活及同步权威数据
    S-->>O: 复制相关状态与表现

    C->>C: 协调预测与服务器结果
    S->>S: 权威命中检测、伤害结算
    S-->>C: 同步目标生命值
    S-->>O: 同步生命值及表现
```

时间变化如下，忽略服务器帧等待和属性复制调度。

| 时间 | 客户端 | 服务器 |
|---|---|---|
| 0ms | 按下技能，预测扣蓝至 80 | 蓝量 100 |
| 60ms | 播放技能前摇 | 收到请求，实际扣蓝至 80 |
| 120ms | 获得确认，显示蓝量 80 | 蓝量 80 |
| 220ms | 本地挥刀 | 等待命中窗口 |
| 280ms | 等待结果 | 命中并结算伤害 |
| 340ms | 收到目标血量变化 | 已结算 |

这里客户端不会从 80 再扣到 60。

实现这个协调机制的核心就是 PredictionKey。

---

# 十八、PredictionKey 预测键底层原理

## 18.1 PredictionKey 是什么？

PredictionKey 用于标识一次预测操作，并将预测产生的相关副作用关联起来。

例如：

```cpp
PredictionKey = 37
```

本次客户端预测包含：

- 激活技能。
- 扣除 20 蓝量。
- 添加冷却效果。
- 添加部分状态标签。
- 播放预测表现。

预测相关的 GAS 操作可以通过预测键进行关联。

## 18.2 预测成功

假设客户端预测：

```cpp
Mana = 100 - 20 = 80;
```

服务器实际计算：

```cpp
Mana = 100 - 20 = 80;
```

对于可预测的瞬时属性修改，GAS 可以在客户端通过临时预测修改器表示这个变化，保留与权威属性协调的能力。

初始状态：

| 数据 | 数值 |
|---|---:|
| 权威基础蓝量 | 100 |
| 本地预测修改 | -20 |
| 当前显示蓝量 | 80 |

权威结果完成同步与预测追平后：

| 数据 | 数值 |
|---|---:|
| 权威基础蓝量 | 80 |
| 本地预测修改 | 0 |
| 当前显示蓝量 | 80 |

最终不会重复扣蓝。

## 18.3 预测失败

假设服务器知道玩家已经眩晕，但是该状态尚未复制到本地。

客户端认为可以释放技能，服务器拒绝。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    C->>C: 预测攻击
    C->>C: 蓝量100变80
    C->>C: 添加冷却和播放动画

    C->>S: 请求激活 K37
    S->>S: 检测到眩晕状态
    S-->>C: 拒绝 K37

    C->>C: 清理预测效果
    C->>C: 蓝量恢复100
    C->>C: 移除预测冷却
    C->>C: 结束预测技能
```

PredictionKey 主要解决三个问题。

| 问题 | 解决方式 |
|---|---|
| Undo | 预测失败后撤销关联效果 |
| Redo | 避免已预测效果重复执行 |
| Dependency | 管理多个预测操作之间的依赖关系 |

## 18.4 Prediction Window 预测窗口

这是很多人学习 GAS 时容易忽略的知识点。

```cpp
FScopedPredictionWindow
```

默认的激活预测窗口主要覆盖技能初始激活的同步调用过程。

例如：

```cpp
ActivateAbility()
{
    // 通常处于有效激活预测窗口
    CommitAbility();

    // 启动一个持续 0.5 秒的任务
    StartDelayTask();
}
```

任务 0.5 秒之后回调：

```cpp
void OnDelayFinished()
{
    // 不能假设最初的预测窗口仍然有效
    ApplyAnotherEffect();
}
```

技能仍处于激活状态，不代表原始 PredictionKey 仍可以用于新增预测操作。

后续跨帧操作需要使用支持预测同步的 AbilityTask、合适的预测窗口和服务器对应处理流程。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/FPredictionKey?utm_source=chatgpt.com)

## 18.5 GAS 能预测哪些内容？

| 内容 | 常规预测支持情况 |
|---|---|
| 技能激活 | 支持 |
| 技能动画 | 支持 |
| 简单属性 Modifier | 支持 |
| 技能消耗 | 支持，取决于实现 |
| 冷却效果应用 | 支持，但存在延迟相关限制 |
| 预测 GE 赋予的标签 | 支持 |
| GameplayCue | 支持部分预测与去重 |
| 周期性伤害 | 常规机制不支持自动预测 |
| ExecCalc 复杂执行 | 常规激活预测路径通常不自动预测 |
| 移除已有 GE | 常规机制不支持完整预测 |
| 自定义生成 Actor | 需要自行实现预测与协调 |
| 整个世界状态 | 不支持自动回滚 |

GAS 预测针对特定能力操作及其相关副作用，不具备完整世界快照回滚能力。

---

# 十九、ASC 的网络复制模式

ASC 的 ReplicationMode 控制 GameplayEffect 的详细数据如何复制。

## 19.1 三种复制模式

| 模式 | 自己的客户端 | 其他模拟客户端 | 常用场景 |
|---|---|---|---|
| Full | 完整 GE 信息 | 完整 GE 信息 | 简单多人游戏、调试 |
| Mixed | 完整 GE 信息 | 最小化 GE 信息 | 多人游戏玩家 |
| Minimal | 最小化 GE 信息 | 最小化 GE 信息 | AI、怪物 |

设置方式：

```cpp
ASC->SetReplicationMode(
    EGameplayEffectReplicationMode::Mixed);
```

`Mixed` 模式会为拥有者和自主代理保留完整效果信息，对其他模拟代理仅复制最小化效果信息。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/EGameplayEffectReplicationMode?utm_source=chatgpt.com)

### 重要区别

**ASC 的 GE 复制模式不直接决定 AttributeSet 属性是否复制。**

即使使用 Minimal 模式，Health 仍可以通过正常属性复制同步给其他玩家。

需要区分三个不同配置：

| 配置 | 决定什么 |
|---|---|
| GA NetExecutionPolicy | 技能在哪些机器执行 |
| GA ReplicationPolicy | 技能实例及相关状态是否复制 |
| ASC ReplicationMode | GameplayEffect 的复制详细程度 |

这三个概念经常被混淆。

---

## 19.2 AttributeSet 网络复制

定义属性：

```cpp
UPROPERTY(
    BlueprintReadOnly,
    ReplicatedUsing = OnRep_Health)
FGameplayAttributeData Health;
```

注册属性复制：

```cpp
void UMyAttributeSet::
GetLifetimeReplicatedProps(
    TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(
        OutLifetimeProps);

    DOREPLIFETIME_CONDITION_NOTIFY(
        UMyAttributeSet,
        Health,
        COND_None,
        REPNOTIFY_Always);
}
```

处理网络复制：

```cpp
void UMyAttributeSet::OnRep_Health(
    const FGameplayAttributeData& OldHealth)
{
    GAMEPLAYATTRIBUTE_REPNOTIFY(
        UMyAttributeSet,
        Health,
        OldHealth);
}
```

### 为什么使用 REPNOTIFY_Always？

客户端预测后，本地数值可能正好与服务器复制过来的数值相同。

依然需要正确执行 GAS 的属性复制通知，让预测修改器、属性聚合器以及权威数据完成协调。

`REPNOTIFY_Always` 可以在属性收到复制更新时，即使本地当前值相同，也执行对应通知。[GitHub](https://github.com/tranek/GASDocumentation/blob/master/README.md?plain=1\&utm_source=chatgpt.com)

---

# 二十、GAS 与 CharacterMovementComponent 的关系

动作游戏中，技能释放经常伴随角色位移。

例如：

- 闪避。
- 突进斩。
- 空中连击。
- 击飞。
- 击退。
- 冲锋。

不同系统的职责如下。

| 模块 | 职责 |
|---|---|
| GAS | 技能激活、状态、消耗、技能预测 |
| CharacterMovementComponent | 角色移动模拟、碰撞、移动预测和纠正 |
| Root Motion | 从动画中提取位移 |
| Root Motion Source | 通过程序控制一段移动 |
| Motion Warping | 调整动画根运动以匹配目标 |

## 20.1 闪避技能示例

```mermaid
flowchart TD
    A[按下闪避键] --> B[GA_Dodge 激活]
    B --> C[消耗耐力]
    B --> D[播放闪避动画]
    B --> E[应用无敌 GE]
    B --> F[Root Motion Source]
    F --> G[CharacterMovementComponent]
    G --> H[移动与碰撞处理]
    H --> I[网络预测与位置纠正]
```

对于动作游戏，通常不建议在预测技能中直接每帧调用：

```cpp
SetActorLocation();
```

强行控制角色位移可能绕过正常移动模拟，引发服务器纠正、碰撞穿透和客户端拉回。

可以根据需要使用：

```cpp
UAbilityTask_ApplyRootMotionConstantForce
UAbilityTask_ApplyRootMotionMoveToForce
```

或者动画 Root Motion、自定义 MovementMode。

### GAS 预测与 CMC 预测的区别

| 对比 | GAS | CMC |
|---|---|---|
| 预测对象 | 技能与部分效果 | 角色移动 |
| 核心机制 | PredictionKey | SavedMove |
| 错误处理 | 撤销预测副作用、协调权威数据 | 位置纠正与移动重放 |
| 是否负责碰撞移动 | 通常交给移动组件 | 是 |
| 是否自动回滚整个世界 | 否 | 否 |

两套系统可以协同工作，但各自有独立的预测数据和同步流程。

---

# 二十一、以动作游戏为例，如何使用 GAS 实现完整战斗系统？

下面是类似《鸣潮》玩法的架构设计示例，不代表具体商业游戏的内部实现。

## 21.1 战斗架构

```mermaid
flowchart TD
    A["Enhanced Input<br/>增强输入"] --> B["Input Buffer<br/>输入缓存"]
    B --> C["自定义 ASC"]

    C --> D["GA<br/>技能执行"]
    C --> E["Tag<br/>战斗状态"]
    C --> F["AttributeSet<br/>战斗属性"]

    D --> G["Combo System<br/>连招系统"]
    D --> H["Montage<br/>动画系统"]
    D --> I["Movement<br/>技能位移"]

    H --> J["Hit Detection<br/>攻击检测"]
    J --> K["Combat Resolution<br/>战斗判定"]

    K --> L["GE / ExecCalc<br/>伤害计算"]
    L --> F
    L --> M["GameplayCue<br/>战斗表现"]
```

## 21.2 普攻连招

假设有五段普通攻击。

| 攻击段 | 动画时长 | 攻击判定窗口 | 连招输入窗口 |
|---|---:|---|---|
| 普攻 1 | 0.6s | 0.15～0.25s | 0.3～0.5s |
| 普攻 2 | 0.7s | 0.2～0.35s | 0.4～0.6s |
| 普攻 3 | 0.8s | 0.25～0.4s | 0.5～0.7s |
| 普攻 4 | 0.9s | 0.3～0.5s | 0.6～0.8s |
| 普攻 5 | 1.2s | 0.4～0.65s | 无 |

常见实现有两种。

### 方案一：一个 GA 管理所有连招

```cpp
GA_NormalAttack
```

内部维护：

```cpp
int32 ComboIndex;

bool bComboWindowOpen;

bool bHasBufferedInput;
```

根据 ComboIndex 切换 Montage Section。

优点：

- 状态集中。
- 连招切换方便。
- 减少频繁技能激活。

缺点：

- 连招分支复杂后 GA 容易膨胀。
- 各段技能的独立配置需要额外设计。

### 方案二：每一段攻击一个 GA

```cpp
GA_Attack_01
GA_Attack_02
GA_Attack_03
GA_Attack_04
GA_Attack_05
```

通过连招图和标签管理技能间的切换。

优点：

- 独立配置能力强。
- 不同攻击段容易组合。
- 适合大量派生攻击。

缺点：

- 激活、取消与网络预测关系更加复杂。
- 需要处理技能衔接和输入缓存。

大型商业项目还可以通过数据驱动的 ComboGraph 描述技能切换规则，让 GA 作为具体执行单元。

---

## 21.3 攻击检测与命中去重

高速武器攻击时，需要记录上一帧和当前帧的武器 Socket 位置。

```cpp
FVector PreviousBladePosition;
FVector CurrentBladePosition;
```

在两帧之间执行 Sphere Sweep（球体扫掠）。

```cpp
GetWorld()->SweepMultiByChannel(
    HitResults,
    PreviousBladePosition,
    CurrentBladePosition,
    FQuat::Identity,
    ECC_GameTraceChannel1,
    FCollisionShape::MakeSphere(10.f),
    QueryParams);
```

对于长武器，需要对刀根、刀身、刀尖等多个采样点进行扫掠，必要时增加旋转轨迹子步。

### 如何防止重复命中？

```cpp
TSet<TWeakObjectPtr<AActor>> HitActors;
```

```cpp
for (const FHitResult& Hit : HitResults)
{
    AActor* Target = Hit.GetActor();

    if (!IsValid(Target))
    {
        continue;
    }

    // 本次攻击段已经命中过
    if (HitActors.Contains(Target))
    {
        continue;
    }

    HitActors.Add(Target);

    // 进入服务器战斗判定
    ProcessCombatHit(Hit);
}
```

注意，多段技能应该按攻击段或判定窗口分别管理命中记录。

例如同一个旋风斩可以合法命中敌人五次，就不能整个技能共用一个永不清空的 HitActors。

---

## 21.4 无敌、霸体、弹反的设计

| 状态 | 是否受伤 | 是否播放普通受击 | 是否允许反击 |
|---|---|---|---|
| 普通状态 | 是 | 是 | 根据规则 |
| 无敌 | 否 | 通常否 | 根据规则 |
| 霸体 | 通常是 | 通常否 | 可以 |
| 防御 | 减伤 | 防御受击 | 根据规则 |
| 完美闪避 | 否 | 否 | 可以 |
| 弹反成功 | 通常否 | 否 | 触发反击 |

标签示例：

```cpp
State.Invincible
State.SuperArmor
State.ParryWindow
State.PerfectDodgeWindow
State.Blocking
```

服务器战斗判定可以按项目优先级处理。

```cpp
// 简化的战斗判定伪代码

if (TargetCanParry && AttackIsParryable)
{
    ExecuteParry();
    return;
}

if (TargetInPerfectDodgeWindow)
{
    ExecutePerfectDodge();
    return;
}

if (TargetIsInvincible)
{
    return;
}

// 结算伤害
ApplyDamage();

if (!TargetHasSuperArmor)
{
    // 普通受击、打断技能
    ApplyHitReaction();
}
```

### 霸体为什么不能直接设计成无敌？

霸体主要用于抵抗受击硬直和技能打断。

角色通常仍然需要承受伤害。

具体项目还可能区分：

- 普通霸体。
- 强霸体。
- 抗击飞。
- 抗击退。
- 抗控制。
- 韧性削减。
- 破霸体攻击。

这些可以通过标签、属性和独立的战斗判定规则组合实现。

---

# 二十二、GAS 底层源码调用链

建议重点阅读以下源码。

GAS 插件主要位于 UE 引擎源码目录：

```text
Engine/Plugins/Runtime/GameplayAbilities/
Source/GameplayAbilities/
```

## 22.1 核心源码文件

| 文件 | 主要内容 |
|---|---|
| AbilitySystemComponent.h | ASC 核心接口 |
| AbilitySystemComponent.cpp | GE、属性、标签等管理 |
| AbilitySystemComponent_Abilities.cpp | 技能授予、激活、结束 |
| GameplayAbility.h/.cpp | GA 生命周期 |
| GameplayAbilitySpec.h | 技能授予记录 |
| GameplayEffect.h/.cpp | 效果定义、执行、持续效果 |
| GameplayEffectAggregator.h/.cpp | 属性聚合器 |
| AttributeSet.h/.cpp | 属性系统 |
| GameplayPrediction.h/.cpp | 预测键和预测窗口 |
| GameplayCueManager.h/.cpp | GameplayCue 分发 |
| AbilityTask.h/.cpp | 技能异步任务 |
| GameplayEffectExecutionCalculation.h | 自定义执行计算 |

具体文件拆分可能随 UE 小版本变化。

## 22.2 技能激活源码调用链

下面是忽略网络权限、实例化分支和作用域锁之后的主要逻辑。

```mermaid
flowchart TD
    A[TryActivateAbility] --> B[InternalTryActivateAbility]
    B --> C[FindAbilitySpecFromHandle]
    C --> D[CanActivateAbility]

    D --> E[CheckCooldown]
    D --> F[CheckCost]
    D --> G[检查标签与其他条件]

    E --> H[检查通过]
    F --> H
    G --> H

    H --> I[处理技能实例与预测]
    I --> J[CallActivateAbility]
    J --> K[PreActivate]
    K --> L[ActivateAbility]
    L --> M[项目技能逻辑]
```

其中 `TryActivateAbility()` 返回 true，也不能保证后续整个技能一定完成，甚至可能在后续激活过程中失败。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/UAbilitySystemComponent/TryActivateAbility?utm_source=chatgpt.com)

## 22.3 GE 应用源码调用链

```mermaid
flowchart TD
    A[MakeEffectContext] --> B[MakeOutgoingSpec]
    B --> C[ApplyGameplayEffectSpecToTarget]
    C --> D[ApplyGameplayEffectSpecToSelf]
    D --> E[检查免疫、应用条件、叠层]

    E --> F{效果类型}

    F -->|瞬时| G[ExecuteGameplayEffect]
    F -->|持续| H[ActiveGameplayEffects]

    H --> I[注册 Modifier 与 Tag]
    H --> J[管理持续时间和周期]

    J -->|周期执行| G
    G --> K[执行 Modifier 或 ExecCalc]
    K --> L[修改 Attribute]
    L --> M[PostGameplayEffectExecute]
```

---

## 22.4 FastArraySerializer 增量复制

GAS 内部技能列表和持续效果列表使用了 Fast Array 相关机制。

重要结构：

```cpp
FGameplayAbilitySpecContainer
FActiveGameplayEffectsContainer
```

传统数组同步如果处理不当，可能产生大量重复数据。

Fast Array 可以根据项目新增、修改和删除情况进行增量复制。

假设玩家拥有 100 个技能。

现在只有技能 25 从 1 级升级到 2 级。

使用增量复制机制时，可以标记发生变化的技能记录。

```cpp
// 在服务器执行
FGameplayAbilitySpec* Spec =
    ASC->FindAbilitySpecFromHandle(Handle);

if (Spec)
{
    Spec->Level++;

    // 标记对应技能记录发生变化
    ASC->MarkAbilitySpecDirty(*Spec);
}
```

这样网络复制系统可以识别该条记录发生变化，避免无意义地重新发送整个技能列表。

需要注意，Fast Array 的具体字段复制粒度还会受到引擎版本、复制后端和序列化实现的影响。

---

# 二十三、GAS 常见性能优化

| 优化点 | 优化方案 |
|---|---|
| GA 频繁创建 | 高频技能优先复用 InstancedPerActor |
| 每帧查询标签 | 改为标签变化事件监听 |
| UI 每帧读取属性 | 使用属性变化委托 |
| 大量怪物同步 Buff | 合理使用 Minimal |
| 技能资源一次性加载 | 软引用、AssetManager、预加载 |
| 命中特效频繁生成 | Niagara 池化、Cue 复用 |
| 大量周期伤害 | 控制执行频率，必要时集中调度 |
| 大量属性计算 | 控制捕获范围和不必要的重算 |
| AbilityTask 泄漏 | 及时 EndTask 和解除委托 |
| 高频技能查询 | 缓存 Handle，避免反复遍历 |
| 大量非重要 NPC | 依据需求采用轻量化战斗数据方案 |

## 23.1 属性监听替代 Tick

不推荐：

```cpp
void UHealthWidget::NativeTick(...)
{
    HealthBar->SetPercent(
        GetHealth() / GetMaxHealth());
}
```

推荐监听属性变化：

```cpp
ASC->GetGameplayAttributeValueChangeDelegate(
    UMyAttributeSet::GetHealthAttribute())
.AddUObject(
    this,
    &UMyWidgetController::OnHealthChanged);
```

## 23.2 标签监听替代 Tick

```cpp
ASC->RegisterGameplayTagEvent(
    TAG_State_Stunned,
    EGameplayTagEventType::NewOrRemoved)
.AddUObject(
    this,
    &AMyCharacter::OnStunChanged);
```

```cpp
void AMyCharacter::OnStunChanged(
    const FGameplayTag Tag,
    int32 NewCount)
{
    if (NewCount > 0)
    {
        // 进入眩晕状态
    }
    else
    {
        // 解除眩晕状态
    }
}
```

这样可以减少大量无意义的每帧状态检查。

---

# 二十四、GAS 调试方法

开发环境可以尝试使用以下控制台命令。

```text
showdebug abilitysystem
```

用于观察 GAS 相关状态。

```text
AbilitySystem.Debug.NextCategory
```

切换调试分类。

常见需要检查的内容：

- 当前授予了哪些技能。
- 当前有哪些技能激活。
- 当前拥有哪些标签。
- 是否存在未消除的冷却。
- 当前生效的 GameplayEffect。
- 属性 BaseValue 和 CurrentValue。
- 技能激活失败原因。

### 常见问题排查

| 问题 | 优先检查 |
|---|---|
| 技能无法激活 | ASC 初始化、技能是否授予、标签、消耗和冷却 |
| 只能释放一次技能 | 是否调用 EndAbility |
| 第二次攻击不造成伤害 | HitActors 是否清空 |
| 技能被打断后无法攻击 | 标签、任务和取消清理 |
| Buff 结束后属性错误 | BaseValue、CurrentValue、Modifier 类型 |
| 客户端能释放服务器不能 | Authority、ActorInfo、网络策略 |
| 客户端重复扣蓝 | 预测键、属性复制、是否重复提交 |
| 技能特效播放两次 | 本地表现与服务器复制重复 |
| 服务端无法检测攻击 | 动画更新、Socket 刷新、事件同步 |
| 换角色后技能操作旧角色 | AvatarActor、旧委托和实例缓存 |

---

# 二十五、GAS 高频面试题及答案

## 1. GAS 的核心组件有哪些？★★★★★

ASC 负责能力系统管理，GA 负责技能执行，GE 负责属性和效果修改，AttributeSet 管理数值，GameplayTag 管理状态，GameplayCue 管理表现，AbilityTask 管理跨帧任务。

此外，AbilitySpec 管理技能授予数据，EffectSpec 管理效果运行时参数，PredictionKey 负责预测协调。

## 2. ASC 为什么经常放在 PlayerState 上？★★★★★

PlayerState 的生命周期通常长于 Pawn，可以在角色死亡、重生和切换过程中保留玩家相关的技能、属性、冷却等数据。

通过 InitAbilityActorInfo 将 PlayerState 设置为 OwnerActor，将当前 Character 设置为 AvatarActor。

同时需要主动管理角色专属能力的授予与回收。

## 3. GameplayAbility 和 GameplayAbilitySpec 有什么区别？★★★★★

GameplayAbility 定义技能的行为和默认配置。

GameplayAbilitySpec 是某个 ASC 被授予该技能后产生的记录，保存等级、来源、输入、激活计数和技能实例等数据。

同一个技能类可以对应多个不同的 AbilitySpec。

## 4. AbilitySpec.Ability 指向什么？★★★★★

指向技能类的 CDO。

技能实例需要通过 GetPrimaryInstance、GetAbilityInstances 等接口获取，具体取决于实例化策略。

## 5. 为什么 GAS 需要 CommitAbility？★★★★★

激活检查与实际提交可能存在时间差。

CommitAbility 用于在真正消耗资源和应用冷却之前再次检查条件，随后执行消耗和冷却逻辑。

## 6. 为什么技能释放一次之后就不能再次释放？★★★★★

常见原因包括：

- 未调用 EndAbility。
- 技能没有正确处理动画中断。
- Activation Owned Tags 未清理。
- 冷却仍然存在。
- 技能实例不允许重复激活。
- Block 标签仍然存在。

## 7. BaseValue 和 CurrentValue 的区别？★★★★★

BaseValue 是属性基础值。

CurrentValue 是结合当前有效修改器后得到的结果。

Instant 和周期执行通常修改基础值，普通持续性 Buff 通常通过聚合器修改最终值。

## 8. GE 与 EffectSpec 有什么区别？★★★★★

GE 保存效果定义和默认配置。

EffectSpec 保存某次应用效果的运行时参数，例如等级、持续时间、SetByCaller 数值、属性捕获和效果上下文。

同一个 GE 可以被不同 EffectSpec 复用。

## 9. MMC 和 ExecCalc 有什么区别？★★★★★

MMC 用于返回一个 Modifier 的数值，适合动态消耗和属性加成。

ExecCalc 可以读取多个属性并输出多个修改结果，适合复杂的伤害和治疗结算。常规多人战斗中通常在服务器执行。

## 10. GAS 如何实现无敌和霸体？★★★★★

通过持续 GE 或技能激活标签赋予角色无敌和霸体状态。

伤害结算时检查无敌标签，受击和技能打断时检查霸体标签。

这样可以分别控制是否掉血、是否产生硬直以及是否允许打断。

## 11. 为什么使用 GameplayTag 引用计数？★★★★★

因为同一标签可能由多个技能或 Buff 同时赋予。

引用计数可以确保某个效果结束时，只移除自己贡献的标签计数，避免错误清除其他效果仍然需要的状态。

## 12. GAS 如何实现客户端预测？★★★★★

客户端在本地激活可预测技能并创建 PredictionKey，将支持预测的属性修改、标签和表现与预测键关联。

服务器独立验证并执行权威逻辑。

预测成功后协调权威数据并清理临时预测效果，预测被拒绝时撤销关联的预测副作用。

## 13. GAS 为什么不会重复扣蓝？★★★★★

客户端预测扣蓝可以通过临时属性修改器表示。

服务器复制权威属性后，GAS 利用 PredictionKey 和属性复制通知完成预测协调，清理已经被权威数据接替的预测修改。

## 14. 为什么客户端预测伤害比较困难？★★★★★

伤害涉及多个角色的数据，以及防御、护盾、无敌、弹反、暴击、死亡等复杂依赖。

客户端往往没有完整且最新的权威信息。

实际动作游戏通常优先预测攻击动作、技能消耗和部分表现，由服务器决定最终命中和伤害。

## 15. GAS 如何实现闪避取消攻击？★★★★★

给攻击技能配置 Ability.Attack 分类标签。

在闪避技能中设置取消对应攻击技能，并结合攻击动画中的取消窗口控制闪避激活条件。

攻击技能取消时清理伤害检测、动画任务、临时标签和相关委托。

## 16. AbilityTask 和普通异步任务有什么区别？★★★★

AbilityTask 与 GA 生命周期绑定，支持技能事件、委托、取消和部分网络同步机制。

普通异步任务需要开发者自行管理生命周期、对象有效性和取消流程。

AbilityTask 也不意味着一定使用额外线程。

## 17. GAS 如何处理高频 Buff 和大量怪物？★★★★

可以使用 Minimal 复制模式降低怪物效果同步开销，减少无意义的周期执行，采用属性和标签事件驱动，控制技能实例创建，并根据怪物重要程度采用不同复杂度的战斗模拟。

具体优化方向应结合 Unreal Insights 和网络分析结果决定。

---

# 二十六、GAS 学习优先级总结

如果你主要准备 UE5 动作游戏客户端岗位面试，建议按以下顺序学习。

| 阶段 | 知识点 | 优先级 |
|---|---|---|
| 第一阶段 | ASC、GA、GE、AttributeSet | ★★★★★ |
| 第二阶段 | GameplayTag、技能生命周期 | ★★★★★ |
| 第三阶段 | AbilitySpec、CDO、实例化策略 | ★★★★★ |
| 第四阶段 | EffectSpec、SetByCaller、Buff 叠加 | ★★★★★ |
| 第五阶段 | MMC、ExecCalc、伤害结算 | ★★★★★ |
| 第六阶段 | AbilityTask、Montage、GameplayEvent | ★★★★★ |
| 第七阶段 | PredictionKey、网络复制 | ★★★★★ |
| 第八阶段 | 连招、取消窗口、受击、霸体 | ★★★★★ |
| 第九阶段 | FAggregator、FastArray、底层源码 | ★★★★ |
| 第十阶段 | 性能优化、项目架构扩展 | ★★★★ |

**最终需要建立的核心认知是：**

- **ASC** 管理角色拥有的战斗能力和数据。
- **GA** 决定技能如何执行。
- **GE** 决定效果如何生效。
- **AttributeSet** 管理数值。
- **GameplayTag** 管理状态与规则条件。
- **AbilityTask** 管理跨帧执行过程。
- **GameplayCue** 管理视听表现。
- **AbilitySpec** 管理角色拥有的技能记录。
- **EffectSpec** 管理每次效果应用的数据。
- **PredictionKey** 管理客户端预测与权威结果的协调。

对于中高级 UE5 战斗客户端开发岗位，最值得深入研究的四个方向是 **技能生命周期与实例化、属性聚合与伤害结算、动画驱动的战斗执行、网络预测与服务器权威**。这些知识能够直接串联起整个动作游戏战斗系统。
