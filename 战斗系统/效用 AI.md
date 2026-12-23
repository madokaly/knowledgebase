# UE5 效用 AI（Utility AI）详解

在 UE5 动作游戏开发中，尤其是类似《鸣潮》《黑神话：悟空》这类拥有复杂战斗系统的游戏，**效用 AI（Utility AI）非常适合解决怪物和 Boss 的动态战斗决策问题。**

例如，一个 Boss 拥有以下行为：

- 普通攻击
- 重击
- 突进攻击
- 远程攻击
- 格挡
- 闪避
- 后撤
- 释放大招
- 追击玩家
- 绕圈寻找攻击机会

此时玩家距离 Boss 3 米，正在释放技能，自身生命值剩余 30%，Boss 的大招刚好冷却结束。

那么 Boss 应该执行哪个行为？

效用 AI 的解决思路是：

**根据当前环境，为所有候选行为计算一个分数，再根据分数选择合适的行为执行。**

下面以 UE5 中的动作游戏 Boss AI 为背景，从数学原理、引擎实现、C++ 源码设计、行为树、StateTree、GAS 结合以及商业项目优化等方面详细讲解。

---

# 一、什么是效用 AI

## 1.1 基本概念

Utility AI（效用人工智能）是一种基于数值评分的 AI 决策方法。

它将每一个可以执行的行为看作一个候选项，根据当前游戏环境计算每个行为的效用值（Utility Score），然后选择合适的行为。

例如当前战斗环境如下。

| 环境信息 | 当前数值 |
|---|---:|
| 玩家距离 | 2 米 |
| Boss 生命值 | 40% |
| 玩家生命值 | 20% |
| Boss 体力 | 80% |
| 玩家是否正在攻击 | 是 |
| 大招是否冷却完成 | 是 |
| 玩家是否处于硬直 | 否 |

经过评分系统计算，得到以下结果。

| 候选行为 | 效用分数 | 选择结果 |
|---|---:|---|
| 普通攻击 | 0.75 | |
| 重击 | 0.52 | |
| 突进攻击 | 0.15 | |
| 闪避 | 0.92 | ✅ |
| 格挡 | 0.81 | |
| 后撤 | 0.45 | |
| 释放大招 | 0.68 | |
| 追击 | 0.05 | |

如果采用最高分选择策略，Boss 就会执行闪避。

当玩家攻击结束，进入技能后摇状态，评分结果可能变成：

| 候选行为 | 原分数 | 新分数 |
|---|---:|---:|
| 普通攻击 | 0.75 | 0.82 |
| 重击 | 0.52 | **0.96** |
| 闪避 | 0.92 | 0.10 |
| 格挡 | 0.81 | 0.08 |
| 释放大招 | 0.68 | 0.85 |

此时 Boss 就会倾向于使用重击，惩罚玩家的技能后摇。

这就是效用 AI 的核心思想。

---

## 1.2 效用 AI 的整体执行流程

```mermaid
flowchart TD
    A["感知游戏环境<br/>AI Perception"] --> B["收集决策数据<br/>Context"]
    B --> C["获取所有候选行为<br/>Actions"]
    C --> D["过滤不可执行行为<br/>Conditions"]
    D --> E["计算各项影响因素<br/>Considerations"]
    E --> F["响应曲线映射<br/>Response Curve"]
    F --> G["计算最终效用分数<br/>Utility Score"]
    G --> H{"选择策略"}
    H --> I["最高分选择"]
    H --> J["加权随机选择"]
    I --> K["执行行为"]
    J --> K
    K --> L["行为结束或允许重新决策"]
    L --> B
```

可以将整个系统总结为六个步骤：

1. 感知环境。
2. 收集数据。
3. 筛选行为。
4. 计算分数。
5. 选择行为。
6. 执行行为。

其中最核心、最复杂的部分就是**评分系统和行为切换机制**。

---

# 二、效用 AI、行为树和状态机的区别

这是游戏客户端开发面试中比较值得掌握的知识点。

## 2.1 有限状态机 FSM

FSM（Finite State Machine，有限状态机）通过当前状态以及状态切换条件来控制 AI。

```mermaid
stateDiagram-v2
    [*] --> 待机
    待机 --> 巡逻
    巡逻 --> 追击: 发现玩家
    追击 --> 攻击: 进入攻击范围
    攻击 --> 追击: 玩家离开攻击范围
    攻击 --> 闪避: 检测到危险
    闪避 --> 攻击: 闪避结束
    攻击 --> 后撤: 体力不足
    后撤 --> 追击: 体力恢复
    追击 --> 巡逻: 丢失目标
```

例如：

```cpp
switch (CurrentState)
{
case EAIState::Chase:

    // 玩家进入攻击范围
    if (Distance < 200.f)
    {
        ChangeState(EAIState::Attack);
    }
    break;

case EAIState::Attack:

    // 玩家正在攻击，并且允许闪避
    if (bPlayerAttacking && bCanDodge)
    {
        ChangeState(EAIState::Dodge);
    }
    break;
}
```

### 优点

- 逻辑直观。
- 执行效率高。
- 状态生命周期清晰。
- 适合控制明确的行为阶段。

### 缺点

当状态越来越多时，状态之间的转换关系可能快速膨胀。

例如一个 Boss 拥有 30 个状态，如果每个状态都能够直接切换到其他状态，那么理论上最多存在：

\[
30\times29=870
\]

条有方向的状态转换关系。

这就是常说的**状态爆炸问题（State Explosion）**。

实际项目一般通过分层状态机、公共转换以及事件驱动等方式缓解。

---

## 2.2 行为树 BT

BT（Behavior Tree，行为树）通过树形结构组织 AI 的决策逻辑。

```mermaid
flowchart TD
    A["Selector<br/>选择节点"] --> B["Sequence<br/>闪避"]
    A --> C["Sequence<br/>攻击"]
    A --> D["Sequence<br/>追击"]
    A --> E["巡逻"]

    B --> B1["玩家正在攻击"]
    B --> B2["允许闪避"]
    B --> B3["执行闪避"]

    C --> C1["进入攻击范围"]
    C --> C2["执行攻击"]

    D --> D1["存在目标"]
    D --> D2["移动至目标"]
```

UE5 中常规的 Selector（选择节点）按照从左到右的顺序尝试分支，分支位置体现了决策优先级。UE 的行为树还支持通过黑板观察和分支中断实现事件驱动。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-behavior-tree-node-reference-composites?utm_source=chatgpt.com)

假设：

- 闪避条件满足。
- 攻击条件满足。
- 追击条件也满足。

那么按照上面的结构，会优先执行闪避。

### 存在的问题

如果希望实现以下逻辑：

- 玩家攻击威胁较低时，Boss 选择霸体攻击。
- 玩家攻击威胁较高时，Boss 选择闪避。
- 玩家生命值较低时，Boss 更倾向于攻击。
- Boss 体力较低时，更倾向于后撤。
- Boss 刚刚执行过闪避时，降低闪避倾向。

随着影响因素增加，行为树需要增加大量条件节点，或者将复杂判断封装进自定义节点。

效用 AI 很适合处理这种多因素共同影响的决策。

---

## 2.3 效用 AI

效用 AI 可以同时计算多个行为的适合程度。

```mermaid
flowchart TD
    A["当前战斗环境"] --> B["攻击评分 0.81"]
    A --> C["闪避评分 0.72"]
    A --> D["格挡评分 0.63"]
    A --> E["后撤评分 0.35"]

    B --> F["效用选择器"]
    C --> F
    D --> F
    E --> F

    F --> G["执行攻击"]
```

即使闪避条件满足，Boss 也可能因为玩家处于残血状态、攻击威胁很低，最终选择攻击。

这种方式能够表现出更加灵活的决策。

---

## 2.4 三者对比

| 对比项 | 状态机 FSM | 行为树 BT | 效用 AI |
|---|---|---|---|
| 核心机制 | 状态转换 | 树形条件判断 | 行为评分 |
| 决策依据 | 当前状态和转换条件 | 分支条件和优先级 | 当前环境下的效用值 |
| 优先级 | 显式定义 | 通常由树结构决定 | 动态变化 |
| 多因素决策 | 较复杂 | 中等 | 擅长 |
| 行为生命周期管理 | 强 | 强 | 需要配套系统 |
| 行为多样性 | 一般 | 较好 | 很好 |
| 可预测性 | 高 | 高 | 取决于评分及选择策略 |
| 调试难度 | 较低 | 中等 | 较高 |
| 性能开销 | 通常较低 | 取决于节点设计 | 取决于候选数量和评分成本 |
| 适合场景 | 状态控制 | 任务流程 | 动态战术决策 |

### 商业动作游戏推荐架构

这三种方法完全可以组合使用。

| 系统 | 负责内容 |
|---|---|
| FSM / StateTree | 管理 Boss 战斗阶段、死亡、受击、转阶段 |
| Behavior Tree | 管理巡逻、追击、战斗等任务流程 |
| Utility AI | 决定当前使用哪个技能或采取哪种战术 |
| GAS | 负责技能实际执行、伤害、冷却和消耗 |
| EQS | 选择攻击位置、闪避位置、绕后位置 |
| Animation Blueprint | 负责动画表现 |

---

# 三、效用 AI 的核心组成

效用 AI 通常包含以下几个核心概念。

| 英文名称 | 中文名称 | 作用 |
|---|---|---|
| Action | 候选行为 | AI 可以执行的行为 |
| Consideration | 考量因素、评分因子 | 影响行为选择的因素 |
| Context | 决策上下文 | 当前环境数据 |
| Response Curve | 响应曲线 | 将环境数据转换为评分 |
| Weight | 权重 | 控制行为的偏好程度 |
| Utility Score | 效用分数 | 行为最终得分 |
| Selector | 选择器 | 根据分数选择行为 |
| Inertia | 行为惯性 | 避免频繁切换行为 |
| Cooldown | 冷却时间 | 限制行为使用频率 |

下面依次详细介绍。

---

## 3.1 Action（候选行为）

Action 表示 AI 可以执行的一个行为。

例如：

```cpp
UENUM(BlueprintType)
enum class EUtilityAction : uint8
{
    None,           // 无行为

    Idle,           // 待机
    Patrol,         // 巡逻
    Chase,          // 追击

    LightAttack,    // 普通攻击
    HeavyAttack,    // 重击
    DashAttack,     // 突进攻击

    Dodge,          // 闪避
    Block,          // 格挡
    Retreat,        // 后撤

    Ultimate        // 大招
};
```

一个 Action 通常需要保存以下信息：

```cpp
struct FUtilityAction
{
    // 行为类型
    EUtilityAction ActionType;

    // 基础权重
    float Weight = 1.f;

    // 冷却时间
    float Cooldown = 0.f;

    // 最小执行时间
    float MinExecutionTime = 0.f;

    // 当前评分
    float Score = 0.f;

    // 是否允许被打断
    bool bCanInterrupt = true;
};
```

实际项目中还可能包含：

- GameplayAbility 技能引用。
- GameplayTag 标签要求。
- 评分曲线。
- 技能释放距离。
- 技能释放角度。
- 连招配置。
- 攻击目标。
- 行为执行器。

需要注意，运行时分数、冷却记录等数据应该由每个 AI 实例分别维护，避免多个怪物共享配置资产时互相影响。

---

## 3.2 Context（决策上下文）

Context 表示 AI 在当前决策时刻掌握的信息。

例如：

```cpp
struct FUtilityAIContext
{
    // ===============================
    // 自身信息
    // ===============================

    float SelfHealthRatio = 1.f;     // 自身生命值比例
    float StaminaRatio = 1.f;        // 体力比例
    float ManaRatio = 1.f;           // 蓝量比例

    // ===============================
    // 目标信息
    // ===============================

    float TargetHealthRatio = 1.f;   // 玩家生命值比例
    float DistanceToTarget = 0.f;    // 与玩家距离，单位厘米
    float AngleToTarget = 0.f;       // 与玩家夹角

    bool bTargetAttacking = false;   // 玩家是否正在攻击
    bool bTargetStunned = false;     // 玩家是否处于硬直
    bool bTargetInAir = false;       // 玩家是否处于空中

    // ===============================
    // 战斗信息
    // ===============================

    float ThreatLevel = 0.f;         // 当前威胁程度
    float TargetRecoveryTime = 0.f;  // 玩家剩余硬直时间

    bool bHasLineOfSight = false;    // 是否拥有视野
    bool bCanMove = true;            // 是否允许移动
    bool bCanAttack = true;          // 是否允许攻击

    // ===============================
    // 历史信息
    // ===============================

    EUtilityAction LastAction =
        EUtilityAction::None;        // 上一个行为

    int32 ConsecutiveCount = 0;      // 连续使用次数
};
```

### 为什么要单独设计 Context？

假设一个 Boss 有 20 个技能，每个技能有 8 个评分因子。

如果每个评分因子都自己查询一次：

```cpp
GetActorLocation();
GetDistanceTo();
GetAbilitySystemComponent();
LineTraceSingleByChannel();
```

那么一次决策可能产生大量重复查询。

更合理的实现是：

```mermaid
flowchart TD
    A["AI Perception<br/>感知系统"] --> E["共享决策上下文 Context"]
    B["GAS<br/>血量、体力、标签"] --> E
    C["碰撞检测<br/>距离、视野、障碍物"] --> E
    D["历史行为记录"] --> E

    E --> F["普通攻击评分"]
    E --> G["重击评分"]
    E --> H["闪避评分"]
    E --> I["后撤评分"]
```

每次决策统一收集一次数据，所有行为读取同一份数据快照。

这样既能降低性能开销，还能保证同一次决策中的评分依据一致。

---

## 3.3 Consideration（评分因子）

评分因子是影响某个行为是否值得执行的因素。

例如重击行为受到以下因素影响：

| 评分因子 | 影响方式 |
|---|---|
| 玩家距离 | 距离合适时更容易命中 |
| 玩家硬直时间 | 硬直时间越长，越适合使用重击 |
| 自身体力 | 体力充足时更适合使用 |
| 玩家血量 | 玩家残血时可能倾向于斩杀 |
| 攻击威胁 | 自身面临危险时降低重击倾向 |
| 历史使用次数 | 避免连续使用同一技能 |

而闪避行为受到的因素不同。

| 评分因子 | 影响方式 |
|---|---|
| 玩家攻击威胁 | 威胁越高越需要闪避 |
| 攻击剩余命中时间 | 越接近合适闪避时机，分数越高 |
| 自身生命值 | 生命值越低，生存倾向可能越高 |
| 自身体力 | 体力越充足，越适合闪避 |
| 闪避方向 | 有安全位置时更适合闪避 |

不同的 Action 可以拥有完全不同的 Consideration。

```mermaid
flowchart TD
    A["重击 HeavyAttack"] --> B["距离评分"]
    A --> C["硬直评分"]
    A --> D["体力评分"]
    A --> E["安全性评分"]

    B --> F["聚合计算"]
    C --> F
    D --> F
    E --> F

    F --> G["最终效用分数"]
```

---

# 四、响应曲线 Response Curve

**响应曲线是效用 AI 数学原理中最重要的部分之一。**

它决定了环境数据如何影响 AI 的选择。

例如玩家距离 Boss 200 厘米。

这个数值不能直接和生命值比例 0.5、体力比例 0.8进行比较。

因此需要先进行归一化，再通过响应曲线映射成评分。

---

## 4.1 数据归一化 Normalization

归一化公式：

\[
x=\operatorname{Clamp}
\left(
\frac{Value-Min}{Max-Min},0,1
\right)
\]

其中：

- Value 表示当前数值。
- Min 表示最小值。
- Max 表示最大值。
- Clamp 表示限制数值范围。

例如距离范围为 0～1000 厘米。

| 玩家距离 | 归一化结果 |
|---:|---:|
| 0 cm | 0.0 |
| 100 cm | 0.1 |
| 200 cm | 0.2 |
| 500 cm | 0.5 |
| 800 cm | 0.8 |
| 1000 cm | 1.0 |
| 1500 cm | 1.0 |

UE5 C++ 实现：

```cpp
float NormalizeValue(
    float Value,
    float MinValue,
    float MaxValue)
{
    // 防止除零和配置范围错误
    if (MaxValue <= MinValue)
    {
        return 0.f;
    }

    return FMath::Clamp(
        (Value - MinValue) / (MaxValue - MinValue),
        0.f,
        1.f
    );
}
```

UE 也可以使用：

```cpp
float Result = FMath::GetMappedRangeValueClamped(
    FVector2D(0.f, 1000.f), // 输入范围
    FVector2D(0.f, 1.f),    // 输出范围
    Distance
);
```

---

## 4.2 线性递增曲线

公式：

\[
S(x)=x
\]

输入越大，评分越高。

```mermaid
xychart-beta
    title "线性递增响应曲线"
    x-axis "归一化输入" [0, 0.2, 0.4, 0.6, 0.8, 1]
    y-axis "效用分数" 0 --> 1
    line [0, 0.2, 0.4, 0.6, 0.8, 1]
```

例如远距离追击行为：

```cpp
// 玩家距离越远，追击意愿越强
float ChaseScore = FMath::Clamp(
    Distance / 1000.f,
    0.f,
    1.f
);
```

| 距离 | 追击评分 |
|---:|---:|
| 0 cm | 0.0 |
| 200 cm | 0.2 |
| 500 cm | 0.5 |
| 800 cm | 0.8 |
| 1000 cm | 1.0 |

适合：

- 追击。
- 威胁程度。
- 资源充足程度。
- 远程攻击倾向。

---

## 4.3 线性递减曲线

公式：

\[
S(x)=1-x
\]

```mermaid
xychart-beta
    title "线性递减响应曲线"
    x-axis "归一化输入" [0, 0.2, 0.4, 0.6, 0.8, 1]
    y-axis "效用分数" 0 --> 1
    line [1, 0.8, 0.6, 0.4, 0.2, 0]
```

例如近战攻击：

```cpp
// 距离越近，近战攻击分数越高
float AttackScore = 1.f - FMath::Clamp(
    Distance / 400.f,
    0.f,
    1.f
);
```

例如治疗行为：

```cpp
// 生命值越低，治疗意愿越强
float HealScore = 1.f - HealthRatio;
```

| 当前生命值 | 治疗评分 |
|---:|---:|
| 100% | 0.0 |
| 80% | 0.2 |
| 50% | 0.5 |
| 20% | 0.8 |
| 10% | 0.9 |

---

## 4.4 幂函数曲线

公式：

\[
S(x)=x^n
\]

```mermaid
xychart-beta
    title "幂函数响应曲线"
    x-axis "归一化输入" [0, 0.2, 0.4, 0.6, 0.8, 1]
    y-axis "效用分数" 0 --> 1
    line [0, 0.2, 0.4, 0.6, 0.8, 1]
    line [0, 0.04, 0.16, 0.36, 0.64, 1]
    line [0, 0.008, 0.064, 0.216, 0.512, 1]
```

三条曲线分别对应一次方、平方、立方。

| 输入 | \(x\) | \(x^2\) | \(x^3\) |
|---:|---:|---:|---:|
| 0.2 | 0.2 | 0.04 | 0.008 |
| 0.4 | 0.4 | 0.16 | 0.064 |
| 0.6 | 0.6 | 0.36 | 0.216 |
| 0.8 | 0.8 | 0.64 | 0.512 |
| 1.0 | 1.0 | 1.0 | 1.0 |

例如 Boss 的逃跑行为。

希望 Boss 在生命值较高时，几乎不会逃跑，只有进入残血状态才开始明显倾向于逃跑。

```cpp
// 计算已经损失的生命值比例
float LostHealth = 1.f - HealthRatio;

// 对生命值损失比例进行立方计算
float RetreatScore = FMath::Pow(LostHealth, 3.f);
```

| 剩余生命值 | 后撤评分 |
|---:|---:|
| 90% | 0.001 |
| 70% | 0.027 |
| 50% | 0.125 |
| 30% | 0.343 |
| 10% | 0.729 |
| 0% | 1.000 |

这里生命值为零只用于说明曲线，死亡状态应由硬条件直接接管。

通过幂函数，可以让 AI 对某些极端情况更加敏感。

---

## 4.5 S 型曲线 Sigmoid

公式：

\[
S(x)=\frac{1}{1+e^{-k(x-x_0)}}
\]

其中：

- \(k\) 控制曲线陡峭程度。
- \(x_0\) 控制曲线中心位置。

```mermaid
xychart-beta
    title "Sigmoid 响应曲线"
    x-axis "归一化输入" [0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1]
    y-axis "效用分数" 0 --> 1
    line [0.007, 0.018, 0.047, 0.119, 0.269, 0.5, 0.731, 0.881, 0.953, 0.982, 0.993]
```

C++ 实现：

```cpp
float Sigmoid(float X, float K, float Center)
{
    return 1.f /
        (1.f + FMath::Exp(-K * (X - Center)));
}
```

例如：

```cpp
float DodgeScore = Sigmoid(
    ThreatLevel, // 攻击威胁程度
    10.f,        // 曲线陡峭程度
    0.5f         // 转折点
);
```

适合以下情况：

- 威胁达到某个程度时快速提高闪避意愿。
- 血量进入危险区间时快速提高防御意愿。
- 玩家接近警戒距离时提高警觉程度。

相比简单的 `if (Threat > 0.5f)`，S 型曲线能提供更平滑的决策变化。

---

## 4.6 钟形曲线 Gaussian

对于动作游戏，钟形曲线非常实用。

例如 Boss 有一个突进斩技能：

- 距离太近，技能容易冲过头。
- 距离太远，技能无法命中。
- 距离 600 厘米时最适合释放。

可以使用高斯函数：

\[
S(d)=e^{-\frac{(d-\mu)^2}{2\sigma^2}}
\]

其中：

- \(d\) 表示当前距离。
- \(\mu\) 表示最佳攻击距离。
- \(\sigma\) 表示距离容忍程度。

```mermaid
xychart-beta
    title "突进攻击的距离评分"
    x-axis "与玩家距离（厘米）" [0, 200, 400, 600, 800, 1000, 1200]
    y-axis "效用分数" 0 --> 1
    line [0.011, 0.135, 0.607, 1, 0.607, 0.135, 0.011]
```

C++ 实现：

```cpp
float GaussianScore(
    float Value,
    float IdealValue,
    float Sigma)
{
    // 防止除零
    if (Sigma <= KINDA_SMALL_NUMBER)
    {
        return 0.f;
    }

    float Diff = Value - IdealValue;

    return FMath::Exp(
        -(Diff * Diff) /
        (2.f * Sigma * Sigma)
    );
}
```

使用：

```cpp
float DashAttackScore = GaussianScore(
    Distance,
    600.f,  // 最佳攻击距离
    200.f   // 距离容忍程度
);
```

这类曲线特别适合：

- 突进攻击。
- 跳跃攻击。
- 弓箭射击距离。
- 保持战斗距离。
- 完美闪避时间窗口。
- 技能释放时机。

---

## 4.7 UE5 中使用 CurveFloat

实际项目中，建议将大量响应曲线交给策划配置。

UE5 提供了 `UCurveFloat`（浮点曲线资产）。

```cpp
UPROPERTY(EditAnywhere, BlueprintReadOnly,
    Category = "UtilityAI")
TObjectPtr<UCurveFloat> DistanceCurve;
```

计算评分：

```cpp
float CalculateDistanceScore(float Distance) const
{
    if (!DistanceCurve)
    {
        return 0.f;
    }

    // 对曲线进行采样
    float Score = DistanceCurve->GetFloatValue(Distance);

    // 限制输出范围
    return FMath::Clamp(Score, 0.f, 1.f);
}
```

策划可以直接配置以下关键帧：

| 输入距离 | 输出分数 |
|---:|---:|
| 0 | 0.0 |
| 200 | 0.2 |
| 400 | 0.8 |
| 600 | 1.0 |
| 800 | 0.7 |
| 1000 | 0.1 |
| 1200 | 0.0 |

无需修改 C++，就可以改变 Boss 的突进攻击倾向。

注意，这段自定义代码使用厘米作为曲线横轴。后面介绍的 StateTree 原生 Float Input 会先归一化输入，配置曲线时要区分两种输入约定。

---

# 五、多个评分因子如何计算最终分数

这是效用 AI 最核心的算法问题。

假设一个重击行为具有以下评分：

| 评分因子 | 分数 |
|---|---:|
| 距离评分 | 0.9 |
| 玩家硬直评分 | 0.8 |
| 自身体力评分 | 0.7 |
| 安全性评分 | 0.6 |

如何将这四个因素合并成一个最终分数？

常用方法有以下几种。

---

## 5.1 简单平均法

公式：

\[
U=\frac{\sum_{i=1}^{n} S_i}{n}
\]

代入：

\[
U=\frac{0.9+0.8+0.7+0.6}{4}=0.75
\]

```cpp
float Score =
    (DistanceScore +
     StunScore +
     StaminaScore +
     SafetyScore) / 4.f;
```

### 优点

- 简单。
- 容易理解。
- 不容易因为评分因子数量不同产生明显偏差。

### 缺点

不同因素可以互相补偿。

例如：

| 评分因子 | 分数 |
|---|---:|
| 距离 | 0 |
| 玩家硬直 | 1 |
| 体力 | 1 |
| 安全性 | 1 |

最终分数：

\[
U=0.75
\]

即使距离完全不合适，重击依然可能被选中。

如果攻击距离属于必须满足的条件，就应该单独过滤。

---

## 5.2 加权平均法 Weighted Average

这是自定义效用 AI 中很常用的评分方式。

公式：

\[
U=\frac{\sum_{i=1}^{n}w_iS_i}
{\sum_{i=1}^{n}w_i}
\]

例如：

| 评分因子 | 分数 | 权重 |
|---|---:|---:|
| 距离 | 0.9 | 0.4 |
| 玩家硬直 | 0.8 | 0.3 |
| 体力 | 0.7 | 0.2 |
| 安全性 | 0.6 | 0.1 |

计算：

\[
U=0.9\times0.4+
0.8\times0.3+
0.7\times0.2+
0.6\times0.1
\]

\[
U=0.8
\]

C++ 实现：

```cpp
float Score =
    DistanceScore * 0.4f +
    StunScore     * 0.3f +
    StaminaScore  * 0.2f +
    SafetyScore   * 0.1f;
```

这里各项权重之和为 1。

### 如何体现不同 Boss 的战斗风格？

可以通过修改权重实现。

| 评分因素 | 激进型 Boss | 保守型 Boss |
|---|---:|---:|
| 攻击机会 | 0.5 | 0.2 |
| 玩家残血程度 | 0.3 | 0.1 |
| 自身安全程度 | 0.1 | 0.4 |
| 自身体力 | 0.1 | 0.3 |

即使使用完全相同的技能和评分因子，两种 Boss 也可以表现出不同的行为倾向。

---

## 5.3 乘法评分 Multiplicative Scoring

公式：

\[
U=\prod_{i=1}^{n}S_i
\]

代入：

\[
U=0.9\times0.8\times0.7\times0.6
\]

\[
U=0.3024
\]

C++ 实现：

```cpp
float Score =
    DistanceScore *
    StunScore *
    StaminaScore *
    SafetyScore;
```

乘法评分的特点是任何一个评分为零，最终评分都会变成零。

例如：

```cpp
float AttackScore =
    DistanceScore *   // 距离
    AngleScore *      // 角度
    ResourceScore *   // 资源
    OpportunityScore; // 攻击机会
```

### 一个非常重要的问题

**评分因子越多，最终分数越容易变小。**

假设两个行为的所有评分都是 0.8。

| 行为 | 评分因子数量 | 最终分数 |
|---|---:|---:|
| 普通攻击 | 2 | 0.64 |
| 重击 | 4 | 0.4096 |
| 大招 | 8 | 0.1678 |

即使每一个因素都同样合适，大招也会因为评分因子数量多而吃亏。

这是乘法评分中非常典型的问题。

---

## 5.4 几何平均法 Geometric Mean

为了缓解上述问题，可以使用几何平均：

\[
U=\sqrt[n]{\prod_{i=1}^{n}S_i}
\]

C++ 实现：

```cpp
float CalculateGeometricMean(
    const TArray<float>& Scores)
{
    if (Scores.IsEmpty())
    {
        return 0.f;
    }

    float Product = 1.f;

    for (float Score : Scores)
    {
        Product *= FMath::Clamp(Score, 0.f, 1.f);
    }

    return FMath::Pow(
        Product,
        1.f / Scores.Num()
    );
}
```

此时所有评分均为 0.8：

| 评分因子数量 | 直接相乘 | 几何平均 |
|---:|---:|---:|
| 2 | 0.6400 | 0.8 |
| 4 | 0.4096 | 0.8 |
| 8 | 0.1678 | 0.8 |

几何平均能够缓解不同技能评分因子数量带来的偏差，同时保留低分因素的明显影响。

评分因子非常多时，还可以使用对数求和的方式降低浮点数下溢风险。

---

## 5.5 最小值和最大值法

这一点在 UE5 中非常重要，因为 **StateTree 原生效用选择器采用了这种组合逻辑。**

### AND（与）

取两个评分中的最小值：

\[
S_{AND}=\min(S_1,S_2)
\]

例如：

```cpp
float HeavyAttackScore = FMath::Min(
    DistanceScore,
    TargetStunScore
);
```

| 距离评分 | 硬直评分 | 最终评分 |
|---:|---:|---:|
| 0.9 | 0.8 | 0.8 |
| 0.9 | 0.2 | 0.2 |
| 0.4 | 0.9 | 0.4 |

适合表达多个条件都需要比较合适的情况。

### OR（或）

取两个评分中的最大值：

\[
S_{OR}=\max(S_1,S_2)
\]

例如：

```cpp
float RetreatScore = FMath::Max(
    LowHealthScore,
    HighThreatScore
);
```

只要生命值很低，或者当前攻击威胁很高，就可以提高后撤评分。

### 组合计算

例如某个反击技能：

\[
U=W\times\min
\left(
Distance,\max(Stun,Recovery)
\right)
\]

对应代码：

```cpp
float Score = Weight * FMath::Min(
    DistanceScore,
    FMath::Max(
        StunScore,
        RecoveryScore
    )
);
```

表现的含义是：

- 玩家距离需要合适。
- 玩家处于硬直或者技能后摇，都可以作为反击机会。
- 最后乘以行为本身的权重。

UE5 StateTree 原生 Consideration 的 AND、OR、缩进优先级和 Weight 就是按照这一类规则组合的。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/statetree-selectors-overview?lang=en-US\&utm_source=chatgpt.com)

---

## 5.6 各种评分算法对比

| 算法 | 特点 | 推荐场景 |
|---|---|---|
| 简单平均 | 所有因素同等重要 | 简单 AI |
| 加权平均 | 可灵活控制不同因素的重要程度 | 通用战术决策 |
| 直接相乘 | 对低分因素敏感 | 多项条件共同约束 |
| 几何平均 | 缓解因子数量差异 | 复杂技能评分 |
| Min | 最差因素决定结果 | 多条件共同满足 |
| Max | 最好因素决定结果 | 多个可替代机会 |

实际项目可以混合使用。

---

# 六、硬条件和软条件的区别

**这是设计效用 AI 时最容易出现错误的地方之一。**

假设一个技能需要满足：

- 技能已经解锁。
- 技能冷却结束。
- 自身体力足够。
- 当前没有被眩晕。
- 玩家处于攻击范围。
- 玩家正在释放技能。
- 玩家处于残血。

这些条件不应该全部简单地放在一起计算分数。

应该将其划分为两类。

## 6.1 硬条件 Hard Condition

硬条件决定行为有没有资格执行。

| 条件 | 不满足时的处理 |
|---|---|
| 技能冷却完成 | 排除技能 |
| 技能已解锁 | 排除技能 |
| 资源消耗足够 | 排除技能 |
| 自身没有被控制 | 排除技能 |
| 目标有效 | 排除技能 |
| 必须满足的攻击距离 | 排除技能 |
| 必须满足的技能标签 | 排除技能 |

C++ 实现：

```cpp
bool CanExecuteAction(
    const FUtilityAIContext& Context)
{
    // 当前无法攻击
    if (!Context.bCanAttack)
    {
        return false;
    }

    // 体力不足
    if (Context.StaminaRatio < 0.3f)
    {
        return false;
    }

    // 超出技能最大释放距离
    if (Context.DistanceToTarget > 800.f)
    {
        return false;
    }

    return true;
}
```

---

## 6.2 软条件 Soft Condition

软条件决定行为有多值得执行。

例如：

- 距离虽然在攻击范围内，但是否处于最佳距离。
- 玩家是否正在后摇。
- 当前攻击是否容易命中。
- 自身血量是否安全。
- 这个技能是否刚刚使用过。

```cpp
float CalculateUtility(
    const FUtilityAIContext& Context)
{
    // 越接近最佳攻击距离，评分越高
    float DistanceScore = GaussianScore(
        Context.DistanceToTarget,
        400.f,
        150.f
    );

    // 玩家处于硬直时提高攻击意愿
    float StunScore =
        Context.bTargetStunned ? 1.f : 0.3f;

    // 当前环境越安全，越适合攻击
    float SafetyScore =
        1.f - Context.ThreatLevel;

    return DistanceScore * 0.4f
         + StunScore * 0.4f
         + SafetyScore * 0.2f;
}
```

完整决策过程：

```mermaid
flowchart TD
    A["获取候选技能"] --> B{"硬条件是否满足"}
    B -->|否| C["排除候选技能"]
    B -->|是| D["计算软条件评分"]
    D --> E["计算最终效用"]
    E --> F["参与行为选择"]
```

### 为什么不能只是把不可用技能分数设置为零？

如果所有行为都得到了零分，而选择器依然尝试从中获取最大值，就可能选中一个实际无法执行的行为。

因此应明确区分：

- 行为不可执行。
- 行为可执行但不合适。

并准备一个走位、等待或重新寻找目标等保底行为。

---

# 七、行为选择算法

计算完所有分数后，接下来需要决定执行哪个行为。

## 7.1 最高分选择 ArgMax

公式：

\[
Action^*=\underset{a}{\arg\max}\ U(a)
\]

```cpp
float BestScore = -1.f;

EUtilityAction BestAction =
    EUtilityAction::None;

for (const FUtilityAction& Action : Actions)
{
    if (Action.Score > BestScore)
    {
        BestScore = Action.Score;
        BestAction = Action.ActionType;
    }
}
```

例如：

| 行为 | 分数 |
|---|---:|
| 普通攻击 | 0.8 |
| 重击 | 0.9 |
| 闪避 | 0.7 |
| 后撤 | 0.3 |

最终选择重击。

### 优点

- 实现简单。
- 决策稳定。
- 方便调试。
- 容易分析 AI 为什么执行某个行为。

### 缺点

如果环境变化不大，AI 可能始终选择同一个技能。

玩家很容易摸清 AI 的行为规律。

---

## 7.2 加权随机选择 Weighted Random

把每个行为的评分转换成概率。

公式：

\[
P_i=\frac{S_i}{\sum S_j}
\]

例如：

| 行为 | 分数 | 选择概率 |
|---|---:|---:|
| 普通攻击 | 0.8 | 32% |
| 重击 | 0.9 | 36% |
| 闪避 | 0.5 | 20% |
| 后撤 | 0.3 | 12% |

这样 AI 仍然最倾向于重击，但有机会选择其他行为。

C++ 实现：

```cpp
int32 SelectWeightedRandom(
    const TArray<float>& Scores,
    FRandomStream& RandomStream)
{
    float TotalScore = 0.f;
    int32 LastValidIndex = INDEX_NONE;

    // 计算所有有效分数总和
    for (int32 i = 0; i < Scores.Num(); ++i)
    {
        if (Scores[i] > 0.f &&
            FMath::IsFinite(Scores[i]))
        {
            TotalScore += Scores[i];
            LastValidIndex = i;
        }
    }

    // 没有有效候选行为
    if (TotalScore <= 0.f)
    {
        return INDEX_NONE;
    }

    // 随机生成一个落在总分范围内的数值
    float RandomValue =
        RandomStream.FRand() * TotalScore;

    // 轮盘赌选择
    for (int32 i = 0; i < Scores.Num(); ++i)
    {
        if (Scores[i] <= 0.f ||
            !FMath::IsFinite(Scores[i]))
        {
            continue;
        }

        RandomValue -= Scores[i];

        if (RandomValue < 0.f)
        {
            return i;
        }
    }

    // 处理浮点数误差
    return LastValidIndex;
}
```

这种算法也叫作轮盘赌选择（Roulette Wheel Selection）。

### 实际模拟 Boss 决策

下面可以调整玩家距离、玩家硬直时间以及技能可用状态，观察最高分选择和加权随机选择的区别。示例采用 StateTree 的 Min 组合规则，并给走位保留固定分数。



尝试将玩家距离拉到 500 厘米，再禁止突进，就能观察到保底走位行为的作用。

---

## 7.3 Top-K 选择

实际战斗中，直接对所有行为进行随机选择，可能产生一些很奇怪的行为。

例如：

| 行为 | 评分 |
|---|---:|
| 普通攻击 | 0.95 |
| 重击 | 0.93 |
| 闪避 | 0.89 |
| 无意义后撤 | 0.08 |
| 远距离技能 | 0.03 |

最后两个行为仍然存在被选中的概率。

因此可以先选择评分最高的 K 个行为，再进行加权随机。

```cpp
// 从高到低排序
Candidates.Sort(
    [](const FUtilityAction& A,
       const FUtilityAction& B)
    {
        return A.Score > B.Score;
    }
);

// 最多保留前三个候选行为
Candidates.SetNum(
    FMath::Min(3, Candidates.Num())
);

// 随后对剩余候选行为进行加权随机
```

还可以使用相对分数阈值：

```cpp
// 只保留分数达到最高分80%的行为
float Threshold = BestScore * 0.8f;
```

这种方式比较适合动作游戏 Boss，既能保证行为合理性，也能增加一定的不可预测性。

---

## 7.4 Softmax 选择

Softmax 可以通过温度参数控制随机程度。

公式：

\[
P_i=\frac{e^{S_i/T}}
{\sum_j e^{S_j/T}}
\]

其中 \(T\) 表示温度（Temperature）。

- 温度越低，越倾向于最高分行为。
- 温度越高，各行为的选择概率越接近。
- 当温度趋于零时，结果趋向于最高分选择，最高分并列时会在并列项间分配概率。

实际代码通常先减去最大值以提高数值稳定性。

```cpp
float ExponentialScore = FMath::Exp(
    (Score - MaxScore) /
    FMath::Max(Temperature, 0.001f)
);
```

适合用来控制 AI 的战斗风格。

| AI 类型 | 温度倾向 |
|---|---|
| 新手难度怪物 | 较高 |
| 普通怪物 | 中等 |
| 精英怪物 | 较低 |
| 高难度 Boss | 根据战斗设计调整 |

需要注意，随机程度只代表选择分散程度，AI 难度还受到反应时间、攻击频率、技能配置等因素影响。

---

# 八、UE5 原生 StateTree 效用 AI

这是 UE5 实现方面的重点。

UE5.5 的官方 API 中已经提供了 StateTree 效用选择器及 Consideration 相关类型。不同引擎版本的编辑器界面和部分 C++ API 可能存在差异。[Unreal Python 5.5 (Experimental) documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/StateTreeStateSelectionBehavior?application_version=5.5\&utm_source=chatgpt.com)

## 8.1 什么是 StateTree

StateTree（状态树）是 UE5 提供的一种分层状态机系统。

它结合了：

- 状态机的状态管理。
- 行为树的选择机制。
- 数据绑定。
- 任务执行。
- 条件转换。
- 效用选择。

因此 StateTree 自身就可以承担效用 AI 的一部分职责。

---

## 8.2 开启相关插件

在 UE 编辑器中进入：

`Edit → Plugins`

搜索并启用：

- StateTree
- GameplayStateTree

随后重启编辑器。

创建 StateTree 资产时，对于基于 AIController 的敌人，可以选择 `StateTreeAIComponentSchema`，并在 AIController 中添加 `StateTreeAIComponent`。该组件专门用于 AIController，能够提供相应的控制器上下文。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/statetree-quick-start-guide?utm_source=chatgpt.com)

---

## 8.3 StateTree 的选择方式

StateTree 中可以通过父状态的 Selection Behavior（选择行为）控制如何选择子状态。

| 选择方式 | 中文解释 |
|---|---|
| Try Enter | 尝试直接进入当前状态 |
| Try Select Children in Order | 按顺序选择子状态 |
| Try Select Children at Random | 随机选择子状态 |
| Try Select Children with Highest Utility | 选择效用最高的子状态 |
| Try Select Children at Random Weighted by Utility | 根据效用值加权随机选择 |
| Try Follow Transitions | 尝试跟随状态转换 |

其中最重要的是：

- **Try Select Children with Highest Utility**
- **Try Select Children at Random Weighted by Utility**

第一种会优先选择满足进入条件且分数最高的状态，同分时按列表顺序尝试。第二种会根据效用值进行加权随机选择。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/statetree-selectors-overview?lang=en-US\&utm_source=chatgpt.com)

---

## 8.4 搭建一个 Boss StateTree

推荐使用以下层次结构：

```mermaid
flowchart TD
    A["Root 根状态"] --> B["死亡"]
    A --> C["受击与控制"]
    A --> D["战斗 Combat"]
    A --> E["巡逻 Patrol"]

    D --> F["战斗决策<br/>Highest Utility"]

    F --> G["普通攻击"]
    F --> H["重击"]
    F --> I["突进攻击"]
    F --> J["闪避"]
    F --> K["走位"]

    H --> L["执行重击技能"]
    I --> M["执行突进技能"]
```

在 Combat 下创建一个战斗决策父状态，将其 Selection Behavior 设置为：

```cpp
EStateTreeStateSelectionBehavior::
    TrySelectChildrenWithHighestUtility
```

各个子状态配置不同的 Enter Conditions（进入条件）和 Considerations（评分因素）。

死亡、控制等特殊状态还需要配置相应的转换触发机制，确保战斗过程中能够正确切换过去。

---

## 8.5 StateTree 原生 Consideration 类型

UE5 提供了几种原生评分因子。

| 类型 | 作用 |
|---|---|
| Float Input | 输入浮点数，通过响应曲线计算分数 |
| Enum Input | 根据枚举值查表得到分数 |
| Constant | 输出固定分数 |

此外，还可以通过 C++ 和蓝图实现自定义 Consideration。

Float Input 支持配置输入范围和响应曲线，Enum Input 支持枚举到分数的映射。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/statetree-selectors-overview?lang=en-US\&utm_source=chatgpt.com)

### 例子一：普通攻击

配置进入条件：

- 存在目标。
- 目标存活。
- 技能可用。
- 当前允许攻击。

配置 Consideration：

| 属性 | 配置 |
|---|---|
| 类型 | Float Input |
| Input | DistanceToTarget |
| Input Range | 0～400 |
| Response Curve | 线性递减 |
| Weight | 0.8 |

当前距离 100 厘米：

\[
X=\frac{100}{400}=0.25
\]

\[
S=1-0.25=0.75
\]

最终效用：

\[
U=0.75\times0.8=0.6
\]

### 例子二：重击

配置两个评分因素：

- 距离评分。
- 玩家硬直评分。

通过 AND 连接。

\[
U=1.2\times\min(DistanceScore,StunScore)
\]

假设：

- 距离评分为 0.9。
- 硬直评分为 0.8。

则：

\[
U=1.2\times0.8=0.96
\]

### 例子三：后撤

配置两个评分因素：

- 自身残血程度。
- 当前攻击威胁。

通过 OR 连接。

\[
U=0.9\times\max(LowHealth,Threat)
\]

假设：

- 残血评分为 0.4。
- 威胁评分为 0.9。

则：

\[
U=0.9\times0.9=0.81
\]

### 注意 Weight

StateTree 中单个 Consideration 的结果会被归一化到 0～1。

最终的状态评分乘以 Weight 后不会再次归一化，因此最终分数可以超过 1。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/statetree-selectors-overview?lang=en-US\&utm_source=chatgpt.com)

---

## 8.6 StateTree 底层源码分析

如果你想阅读 UE5 引擎源码，重点关注以下类型。

| 类名 | 中文作用 |
|---|---|
| `FStateTreeExecutionContext` | 状态树运行时执行上下文 |
| `FStateTreeConsiderationBase` | 评分因子基类 |
| `FStateTreeFloatInputConsideration` | 浮点输入评分 |
| `FStateTreeEnumInputConsideration` | 枚举输入评分 |
| `FStateTreeConstantConsideration` | 固定评分 |
| `FStateTreeConsiderationResponseCurve` | 响应曲线 |
| `UStateTreeConsiderationBlueprintBase` | 蓝图评分因子基类 |
| `EStateTreeStateSelectionBehavior` | 状态选择方式 |
| `UStateTreeAIComponent` | AI 状态树组件 |

重点源码文件：

```text
Engine/Plugins/Runtime/StateTree/Source/
    StateTreeModule/
        Public/
            StateTreeExecutionContext.h
            StateTreeConsiderationBase.h
            StateTreeTypes.h
            Considerations/
                StateTreeCommonConsiderations.h

        Private/
            StateTreeExecutionContext.cpp
```

### 核心函数一：GetScore

在 `FStateTreeConsiderationBase` 中存在以下核心接口：

```cpp
virtual float GetScore(
    FStateTreeExecutionContext& Context
) const;
```

用于计算当前评分因子的分数。

还有：

```cpp
float GetNormalizedScore(
    FStateTreeExecutionContext& Context
) const;
```

用于获取归一化后的评分。该基类在部分版本的官方 API 中仍标记为实验性接口。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/StateTreeModule/FStateTreeConsiderationBase?application_version=5.8\&utm_source=chatgpt.com)

### 核心函数二：EvaluateUtility

UE5.5 官方 API 能查到以下函数：

```cpp
float EvaluateUtility(
    const FStateTreeExecutionFrame* CurrentParentFrame,
    const FStateTreeExecutionFrame& CurrentFrame,
    const int32 ConsiderationsOffset,
    const int32 ConsiderationsNum,
    const float StateWeight
);
```

各个参数的含义：

| 参数 | 含义 |
|---|---|
| CurrentParentFrame | 当前父级执行帧 |
| CurrentFrame | 当前执行帧 |
| ConsiderationsOffset | 评分因子的起始偏移 |
| ConsiderationsNum | 评分因子数量 |
| StateWeight | 当前状态的权重 |

该函数负责计算指定范围内所有 Consideration 的最终效用值，实现在 `StateTreeExecutionContext.cpp` 中。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/StateTreeModule/FStateTreeExecutionContext/EvaluateUtility?application_version=5.5\&utm_source=chatgpt.com)

### 底层执行流程

下面是简化后的逻辑调用关系，用来理解源码职责，省略了执行帧管理、属性绑定、状态链接及失败回退等细节。

```mermaid
flowchart TD
    A["StateTree 启动或触发转换"] --> B["SelectState"]
    B --> C["SelectStateInternal"]
    C --> D["根据父状态选择方式处理"]
    D --> E["检查候选状态及进入条件"]
    E --> F["EvaluateUtility"]
    F --> G["GetNormalizedScore"]
    G --> H["GetScore"]
    H --> I["响应曲线与评分组合"]
    I --> J["计算最终状态效用"]
    J --> K["确定可进入的子状态"]
    K --> L["执行状态的 Task"]
```

可以将不包含缩进分组的评分逻辑简化理解为：

```cpp
// 教学伪代码，省略引擎内部的数据绑定和分组处理
float EvaluateUtility(
    const TArray<FConsideration>& Factors,
    float Weight)
{
    if (Factors.IsEmpty())
    {
        return Weight;
    }

    float Result = Factors[0].GetNormalizedScore();

    for (int32 i = 1; i < Factors.Num(); ++i)
    {
        float Score =
            Factors[i].GetNormalizedScore();

        switch (Factors[i].Operator)
        {
        case EOperator::And:

            // AND 取较小值
            Result = FMath::Min(Result, Score);
            break;

        case EOperator::Or:

            // OR 取较大值
            Result = FMath::Max(Result, Score);
            break;
        }
    }

    // 最终乘以状态权重
    return Result * Weight;
}
```

---

## 8.7 StateTree 会不会每帧重新选择最高分行为？

**默认情况下，StateTree 不会因为某个行为的评分提高，就自动切换到该行为。**

StateTree 的状态选择主要由启动和 Transition（状态转换）触发。当前状态被选中后，其任务会持续执行，直到发生相应的状态转换。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/overview-of-state-tree-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

例如：

| 时刻 | 重击评分 | 闪避评分 | 当前行为 |
|---|---:|---:|---|
| 0.0 秒 | 0.90 | 0.20 | 重击 |
| 0.1 秒 | 0.85 | 0.40 | 重击 |
| 0.2 秒 | 0.60 | 0.95 | 重击 |
| 0.3 秒 | 0.30 | 0.98 | 重击 |

以上分数代表假设在这些时刻重新计算得到的结果。

即使闪避评分更高，只要没有触发重新选择，Boss 仍然会继续执行重击。

如果需要重新决策，可以设计：

- 当前攻击任务执行结束。
- 当前攻击失败。
- 收到玩家攻击威胁事件。
- 进入动画取消窗口。
- 目标丢失。
- 战斗阶段发生变化。
- 周期性条件触发转换。

然后转换回战斗决策父状态，重新选择子状态。

这一点非常适合动作游戏，因为技能通常拥有完整的前摇、攻击和后摇生命周期。

---

# 九、使用 UE5 C++ 自定义效用 AI 系统

如果需要更灵活的评分算法，例如几何平均、Top-K、历史行为惩罚、复杂的数据驱动配置，可以设计自己的效用 AI 组件。

以下是核心实现示例，展示系统设计，省略完整工程中的模块声明、资源初始化和任务执行代码。

## 9.1 架构设计

```mermaid
flowchart TD
    A["AAIController"] --> B["UUtilityAIComponent"]
    A --> C["UAIPerceptionComponent"]

    C --> D["FUtilityAIContext"]
    E["AbilitySystemComponent"] --> D
    F["战斗历史记录"] --> D

    D --> B
    G["UUtilityActionDataAsset"] --> B

    B --> H["硬条件过滤"]
    H --> I["评分计算"]
    I --> J["行为选择"]
    J --> K["行为执行器"]

    K --> L["GAS 技能"]
    K --> M["AI MoveTo"]
    K --> N["EQS 查询"]
```

---

## 9.2 定义评分因子

```cpp
UENUM(BlueprintType)
enum class EUtilityFactor : uint8
{
    Distance,           // 目标距离
    SelfHealth,         // 自身生命
    TargetHealth,       // 目标生命
    Stamina,            // 自身体力
    Threat,             // 攻击威胁
    TargetRecovery      // 玩家剩余硬直时间
};
```

```cpp
USTRUCT(BlueprintType)
struct FUtilityConsideration
{
    GENERATED_BODY()

    // 评分因子的类型
    UPROPERTY(EditAnywhere)
    EUtilityFactor FactorType =
        EUtilityFactor::Distance;

    // 输入最小值
    UPROPERTY(EditAnywhere)
    float MinInput = 0.f;

    // 输入最大值
    UPROPERTY(EditAnywhere)
    float MaxInput = 1.f;

    // 对应响应曲线
    UPROPERTY(EditAnywhere)
    TObjectPtr<UCurveFloat> ResponseCurve = nullptr;

    // 评分因子权重
    UPROPERTY(EditAnywhere, meta = (ClampMin = "0"))
    float Weight = 1.f;
};
```

例如重击行为可以配置：

- Distance，权重 0.4。
- TargetRecovery，权重 0.4。
- Stamina，权重 0.2。

---

## 9.3 定义行为配置资产

使用 `UDataAsset` 实现数据驱动。

```cpp
UCLASS(BlueprintType)
class UUtilityActionData : public UDataAsset
{
    GENERATED_BODY()

public:

    // 行为类型
    UPROPERTY(EditAnywhere)
    EUtilityAction ActionType =
        EUtilityAction::None;

    // 行为整体权重
    UPROPERTY(EditAnywhere, meta = (ClampMin = "0"))
    float BaseWeight = 1.f;

    // 最小释放距离
    UPROPERTY(EditAnywhere)
    float MinDistance = 0.f;

    // 最大释放距离
    UPROPERTY(EditAnywhere)
    float MaxDistance = 1000.f;

    // 行为使用后，AI 再次选用的等待时间
    UPROPERTY(EditAnywhere)
    float DecisionCooldown = 0.f;

    // 评分因子集合
    UPROPERTY(EditAnywhere)
    TArray<FUtilityConsideration> Considerations;

    // 对应的GAS技能，使用软引用
    UPROPERTY(EditAnywhere)
    TSoftClassPtr<UGameplayAbility> AbilityClass;

    // 必须拥有的标签
    UPROPERTY(EditAnywhere)
    FGameplayTagContainer RequiredTags;

    // 禁止拥有的标签
    UPROPERTY(EditAnywhere)
    FGameplayTagContainer BlockedTags;
};
```

这里区分两种不同的权重：

| 权重 | 作用 |
|---|---|
| Consideration.Weight | 当前因素在该行为中的重要程度 |
| Action.BaseWeight | 整个行为与其他行为相比的偏好程度 |

对于技能资源，建议在怪物生成、进入战斗等阶段提前完成加载和技能授予，在决策过程中通过已经缓存的 `FGameplayAbilitySpecHandle` 激活技能，避免评分时同步加载资源。

---

## 9.4 获取评分因子对应的原始值

```cpp
float GetFactorValue(
    EUtilityFactor Factor,
    const FUtilityAIContext& Context)
{
    switch (Factor)
    {
    case EUtilityFactor::Distance:
        return Context.DistanceToTarget;

    case EUtilityFactor::SelfHealth:
        return Context.SelfHealthRatio;

    case EUtilityFactor::TargetHealth:
        return Context.TargetHealthRatio;

    case EUtilityFactor::Stamina:
        return Context.StaminaRatio;

    case EUtilityFactor::Threat:
        return Context.ThreatLevel;

    case EUtilityFactor::TargetRecovery:
        return Context.TargetRecoveryTime;

    default:
        return 0.f;
    }
}
```

---

## 9.5 计算单个评分因子

```cpp
float EvaluateConsideration(
    const FUtilityConsideration& Factor,
    const FUtilityAIContext& Context)
{
    // 1. 获取原始环境数据
    const float RawValue = GetFactorValue(
        Factor.FactorType,
        Context
    );

    // 2. 归一化到0~1
    const float NormalizedValue = NormalizeValue(
        RawValue,
        Factor.MinInput,
        Factor.MaxInput
    );

    // 3. 默认使用线性递增映射
    float Score = NormalizedValue;

    // 4. 如果配置了曲线，则进行曲线采样
    if (Factor.ResponseCurve)
    {
        Score = Factor.ResponseCurve->GetFloatValue(
            NormalizedValue
        );
    }

    // 5. 防止异常值进入评分系统
    if (!FMath::IsFinite(Score))
    {
        return 0.f;
    }

    return FMath::Clamp(Score, 0.f, 1.f);
}
```

---

## 9.6 计算整个行为的评分

这里采用加权平均法。

```cpp
float CalculateActionScore(
    const UUtilityActionData& Action,
    const FUtilityAIContext& Context)
{
    float TotalScore = 0.f;
    float TotalWeight = 0.f;

    // 逐个计算评分因子
    for (const FUtilityConsideration& Factor
         : Action.Considerations)
    {
        // 跳过无效权重
        if (Factor.Weight <= 0.f)
        {
            continue;
        }

        const float FactorScore =
            EvaluateConsideration(Factor, Context);

        // 加权累加
        TotalScore += FactorScore * Factor.Weight;
        TotalWeight += Factor.Weight;
    }

    // 没有评分因子时作为固定分数行为
    if (Action.Considerations.IsEmpty())
    {
        return Action.BaseWeight;
    }

    // 配置错误保护
    if (TotalWeight <= KINDA_SMALL_NUMBER)
    {
        return 0.f;
    }

    // 计算加权平均分数
    float FinalScore = TotalScore / TotalWeight;

    // 乘以整个行为的基础权重
    FinalScore *= Action.BaseWeight;

    // 对连续使用同一个行为进行惩罚
    if (Context.LastAction == Action.ActionType)
    {
        FinalScore *= FMath::Pow(
            0.65f,
            Context.ConsecutiveCount
        );
    }

    return FinalScore;
}
```

---

## 9.7 选择最合适的行为

```cpp
const UUtilityActionData*
UUtilityAIComponent::SelectBestAction(
    const FUtilityAIContext& Context)
{
    const UUtilityActionData* BestAction = nullptr;

    float BestScore = 0.f;

    for (const UUtilityActionData* Action : Actions)
    {
        if (!IsValid(Action))
        {
            continue;
        }

        // 第一步：距离硬条件过滤
        if (Context.DistanceToTarget < Action->MinDistance ||
            Context.DistanceToTarget > Action->MaxDistance)
        {
            continue;
        }

        // 第二步：检查冷却、标签、技能激活条件等
        if (!CanExecuteAction(*Action, Context))
        {
            continue;
        }

        // 第三步：计算效用评分
        const float Score =
            CalculateActionScore(*Action, Context);

        // 第四步：选择评分最高的行为
        if (FMath::IsFinite(Score) && Score > BestScore)
        {
            BestScore = Score;
            BestAction = Action;
        }
    }

    // 没有合适行为时使用保底行为
    if (!BestAction)
    {
        return FallbackAction.Get();
    }

    return BestAction;
}
```

上面 `CanExecuteAction` 是项目自定义函数，需要结合实际 GAS、标签、冷却以及目标有效性完成判断。`FallbackAction` 也需要保证能够安全执行。

---

# 十、效用 AI 如何避免频繁切换行为

这是效用 AI 在商业项目中非常重要的问题。

## 10.1 行为抖动问题 Oscillation

假设 Boss 在攻击和后撤之间进行选择。

| 时间 | 攻击评分 | 后撤评分 | 最终行为 |
|---|---:|---:|---|
| 0.0 秒 | 0.80 | 0.79 | 攻击 |
| 0.1 秒 | 0.79 | 0.81 | 后撤 |
| 0.2 秒 | 0.82 | 0.80 | 攻击 |
| 0.3 秒 | 0.78 | 0.79 | 后撤 |
| 0.4 秒 | 0.81 | 0.80 | 攻击 |

如果直接根据最高分切换，就会出现：

- 怪物移动来回抖动。
- 动画频繁切换。
- 技能刚释放就取消。
- AI 行为看起来非常不自然。

常用解决方案有以下几种。

---

## 10.2 行为惯性 Inertia

给当前正在执行的行为额外增加分数。

```cpp
if (CandidateAction == CurrentAction)
{
    Score += 0.15f;
}
```

例如：

| 行为 | 原始评分 | 惯性加成 | 最终评分 |
|---|---:|---:|---:|
| 当前攻击 | 0.75 | 0.15 | 0.90 |
| 后撤 | 0.82 | 0 | 0.82 |

虽然当前后撤原始评分较高，AI 仍然会保持攻击。

---

## 10.3 切换阈值 Hysteresis

只有新行为分数明显高于旧行为时，才允许切换。

```cpp
float SwitchThreshold = 0.15f;

// 新行为必须比当前行为高出一定分数
if (NewScore > CurrentScore + SwitchThreshold)
{
    SwitchAction(NewAction);
}
```

例如：

| 当前分数 | 新行为分数 | 是否切换 |
|---:|---:|---|
| 0.7 | 0.72 | 否 |
| 0.7 | 0.80 | 否 |
| 0.7 | 0.91 | 是 |

这里的当前分数通常需要根据当前环境重新评估，不能一直沿用刚开始执行时的旧分数。

如果当前行为已经失效，则应直接处理失效情况。

---

## 10.4 最小执行时间

```cpp
// 行为至少执行0.5秒
if (CurrentExecutionTime < 0.5f)
{
    return;
}
```

例如：

| 行为 | 示例最小执行时间 |
|---|---:|
| 追击 | 0.3 秒 |
| 绕圈 | 0.8 秒 |
| 后撤 | 0.5 秒 |
| 格挡 | 0.4 秒 |
| 重击 | 根据技能阶段决定 |

这样可以避免刚开始移动就立刻切换方向。

---

## 10.5 行为锁定和动画取消窗口

对于动作游戏，这是更加关键的解决方案。

一个重击动画通常包含：

```mermaid
flowchart LR
    A["前摇<br/>0～0.3秒"] --> B["攻击判定<br/>0.3～0.5秒"]
    B --> C["后摇<br/>0.5～0.8秒"]
    C --> D["动作结束"]
```

可以设计以下取消规则：

| 动作阶段 | 是否允许切换行为 |
|---|---|
| 前摇初期 | 允许部分取消 |
| 前摇后期 | 禁止普通取消 |
| 攻击判定 | 禁止普通取消 |
| 后摇初期 | 根据技能配置 |
| 后摇末期 | 允许 |
| 动作结束 | 允许重新决策 |

通过 GameplayTag 管理：

```cpp
State.Combat.Attacking
State.Combat.CanCancel
State.Combat.SuperArmor
State.CC.Stunned
State.Dead
```

决策时首先判断：

```cpp
if (bIsAttacking && !bCanCancel)
{
    // 当前技能还处于不可取消阶段
    return;
}
```

如果怪物死亡、被破防或者进入强制控制状态，则由更高优先级的战斗规则决定是否中断技能。

**效用分数负责表达行为意愿，技能系统负责决定当前动作能否被取消。**

---

# 十一、效用 AI 如何与 GAS 结合

对于 UE5 动作游戏项目，比较推荐将 AI 决策和技能执行分离。

## 11.1 整体架构

```mermaid
flowchart TD
    A["Utility AI<br/>决定使用重击"] --> B["检查技能可用性"]
    B --> C["ASC TryActivateAbility"]
    C --> D["GameplayAbility"]
    D --> E["CommitAbility<br/>消耗资源与冷却"]
    E --> F["播放 Montage"]
    F --> G["攻击窗口与武器检测"]
    G --> H["GameplayEffect<br/>伤害结算"]
    H --> I["EndAbility"]
    I --> J["通知 AI 任务结束"]
    J --> A
```

具体分工：

| 功能 | 负责系统 |
|---|---|
| 是否倾向于使用重击 | Utility AI |
| 重击技能是否可用 | GAS |
| 重击冷却时间 | GameplayEffect |
| 重击资源消耗 | GAS |
| 重击动画 | Montage |
| 攻击命中检测 | 战斗判定系统 |
| 伤害计算 | GameplayEffect / ExecutionCalculation |
| 是否允许取消 | GAS + 战斗规则 |
| 技能结束后的重新决策 | StateTree / Behavior Tree |

---

## 11.2 在评分之前检查技能是否可用

通过已经授予的 AbilitySpecHandle 查询技能：

```cpp
bool CanActivateSkill(
    UAbilitySystemComponent* ASC,
    FGameplayAbilitySpecHandle Handle)
{
    if (!ASC)
    {
        return false;
    }

    // 查找角色已经拥有的技能规格
    FGameplayAbilitySpec* Spec =
        ASC->FindAbilitySpecFromHandle(Handle);

    if (!Spec || !Spec->Ability)
    {
        return false;
    }

    // 优先使用技能实例，否则使用技能默认对象
    const UGameplayAbility* Ability =
        Spec->GetPrimaryInstance();

    if (!Ability)
    {
        Ability = Spec->Ability.Get();
    }

    // 检查技能的激活条件
    return Ability->CanActivateAbility(
        Handle,
        ASC->AbilityActorInfo.Get()
    );
}
```

具体工程需要保证 ASC 和 ActorInfo 完成初始化，并根据技能实例化策略处理技能实例。

`CanActivateAbility` 可以作为技能可用性预检查，实际执行时仍需处理激活失败。

---

## 11.3 执行选中的技能

```cpp
bool ExecuteSelectedSkill(
    UAbilitySystemComponent* ASC,
    FGameplayAbilitySpecHandle Handle)
{
    if (!ASC || !Handle.IsValid())
    {
        return false;
    }

    // 尝试激活对应的GameplayAbility
    return ASC->TryActivateAbility(Handle);
}
```

GAS 会在激活过程中进行相应的条件检查。技能执行过程中通常还需要调用 `CommitAbility` 提交消耗和冷却，并在结束时正确调用 `EndAbility`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-gameplay-abilities-in-unreal-engine?utm_source=chatgpt.com)

### 注意一个常见问题

```cpp
ASC->TryActivateAbility(Handle);
```

返回成功只代表技能成功开始激活，技能可能还需要执行后续动画、攻击判定和后摇。

因此 AI 任务不能立即返回成功。

正确的任务生命周期应该是：

1. AI 选择技能。
2. 注册对应技能结束的监听。
3. 请求激活技能。
4. 激活失败则清理监听并返回失败。
5. 激活成功则任务保持 Running。
6. 等待技能结束或取消。
7. 清理监听并结束任务。
8. AI 重新决策。

监听时还应匹配对应技能的 Handle，必要时关联具体激活实例，避免其他技能结束时错误地完成当前任务。

---

# 十二、效用 AI 如何与行为树结合

如果项目已经使用 Behavior Tree，完全可以继续沿用现有框架。

## 12.1 推荐行为树结构

```mermaid
flowchart TD
    A["Root"] --> B["Selector"]
    B --> C["死亡处理"]
    B --> D["受击与控制"]
    B --> E["战斗 Sequence"]
    B --> F["巡逻"]

    E --> G["BTT_SelectUtilityAction"]
    G --> H["BTT_ExecuteUtilityAction"]
    H --> I["等待行为结束"]
```

战斗分支可以通过 Service 更新决策所需的环境数据。

UE5 的 Behavior Tree Service 可以在所属分支处于执行状态时，按照配置频率执行检查和黑板更新。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-behavior-tree-node-reference-services?utm_source=chatgpt.com)

黑板可以保存：

| Blackboard Key | 类型 | 作用 |
|---|---|---|
| TargetActor | Object | 当前目标 |
| TargetDistance | Float | 目标距离 |
| ThreatLevel | Float | 威胁值 |
| SelectedAction | Enum | 当前选中的行为 |
| SelectedActionData | Object | 行为配置 |
| CanInterrupt | Bool | 当前是否允许取消 |
| TargetLocation | Vector | 移动目标 |

---

## 12.2 自定义行为树 Task

```cpp
EBTNodeResult::Type
UBTTask_SelectUtilityAction::ExecuteTask(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory)
{
    AAIController* Controller =
        OwnerComp.GetAIOwner();

    if (!Controller)
    {
        return EBTNodeResult::Failed;
    }

    UUtilityAIComponent* UtilityAI =
        Controller->FindComponentByClass<
            UUtilityAIComponent>();

    UBlackboardComponent* Blackboard =
        OwnerComp.GetBlackboardComponent();

    if (!UtilityAI || !Blackboard)
    {
        return EBTNodeResult::Failed;
    }

    // 收集当前决策上下文
    const FUtilityAIContext Context =
        UtilityAI->BuildContext();

    // 选择最合适的行为
    const UUtilityActionData* Action =
        UtilityAI->SelectBestAction(Context);

    if (!Action)
    {
        return EBTNodeResult::Failed;
    }

    // 将选择结果写入黑板
    Blackboard->SetValueAsEnum(
        TEXT("SelectedAction"),
        static_cast<uint8>(Action->ActionType)
    );

    return EBTNodeResult::Succeeded;
}
```

后续通过 `BTTask_ExecuteUtilityAction` 执行对应行为。

这里有两个容易遗漏的细节。

### 问题一：Service 更新行为会不会导致攻击被打断？

如果 Service 持续修改黑板中的行为类型，而 Decorator 又配置了 Observer Aborts，就可能中断正在执行的技能。

因此建议区分：

- DesiredAction，当前期望行为。
- CurrentAction，正在执行的行为。

只有在满足取消条件时，才将期望行为提交给执行系统。

### 问题二：多个怪物是否会共享行为树节点数据？

UE 行为树默认存在节点模板共享机制。

如果将某个怪物的当前评分、当前技能 Handle、异步回调状态直接存入共享 Task 成员变量，可能造成多个怪物之间的数据污染。

可以采用：

- NodeMemory。
- 实例化行为树节点。
- Blackboard。
- AIController 上的独立组件。

在拥有大量怪物的场景中，我更推荐将主要运行时数据维护在每个 AI 自己的组件上。

---

# 十三、效用 AI 如何与 EQS 结合

EQS（Environment Query System，环境查询系统）可以通过 Generator 生成候选位置或 Actor，然后利用多个 Test 对候选项进行过滤和评分。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/environment-query-system-overview-in-unreal-engine?utm_source=chatgpt.com)

效用 AI 与 EQS 可以形成非常清晰的分工。

例如 Boss 检测到玩家正在释放大范围技能。

效用 AI 判断：

| 行为 | 分数 |
|---|---:|
| 格挡 | 0.4 |
| 继续攻击 | 0.2 |
| 闪避 | 0.95 |

最终选择闪避。

接下来需要决定往哪里闪避。

EQS 可以生成多个候选位置：

| 候选位置 | 安全性 | 可达性 | 反击机会 | 综合评分 |
|---|---:|---:|---:|---:|
| 左侧 | 0.9 | 1.0 | 0.8 | 0.90 |
| 右侧 | 0.5 | 1.0 | 0.7 | 0.73 |
| 后方 | 1.0 | 1.0 | 0.2 | 0.73 |
| 玩家身后 | 1.0 | 1.0 | 0.9 | 0.97 |

最终选择闪避到玩家身后。

```mermaid
flowchart TD
    A["Utility AI"] --> B["决定执行闪避"]
    B --> C["EQS 生成候选位置"]
    C --> D["导航可达性检测"]
    D --> E["攻击范围安全检测"]
    E --> F["反击机会评分"]
    F --> G["选择最佳位置"]
    G --> H["GAS 执行闪避技能"]
    H --> I["Motion Warping 调整位移"]
```

可以简单记忆：

- **Utility AI 决定做什么。**
- **EQS 决定在哪里做。**
- **GAS 决定如何执行技能。**

对于需要依赖位置才能决定是否执行的技能，可以提前缓存环境查询结果，或者在选中后验证位置，如果失败则重新选择其他行为。

---

# 十四、动作游戏 Boss 效用 AI 的进阶设计

以下是面向类似《鸣潮》的动作战斗项目设计示例，不代表具体商业游戏实际使用的内部实现。

## 14.1 多层效用 AI

如果 Boss 拥有 50 个技能，直接将 50 个技能放在一起评分，会带来以下问题：

- 调参困难。
- 技能间相互竞争复杂。
- 难以控制战斗节奏。
- 不同类别行为评分标准难以统一。

可以使用分层决策。

```mermaid
flowchart TD
    A["第一层：战斗阶段"] --> B["普通阶段"]
    A --> C["狂暴阶段"]
    A --> D["虚弱阶段"]

    B --> E["第二层：战术决策"]
    E --> F["进攻"]
    E --> G["防御"]
    E --> H["走位"]

    F --> I["第三层：技能决策"]
    I --> J["普通攻击"]
    I --> K["重击"]
    I --> L["突进攻击"]
    I --> M["大招"]

    G --> N["格挡"]
    G --> O["闪避"]
```

### 第一层：战斗阶段

通过状态机或 StateTree 管理。

- 第一阶段。
- 第二阶段。
- 狂暴阶段。
- 破防阶段。
- 剧情阶段。

### 第二层：战术选择

通过效用 AI 判断：

- 进攻。
- 防御。
- 拉开距离。
- 寻找机会。
- 追击。

### 第三层：技能选择

如果决定进攻，再对当前可用的攻击技能进行评分。

分层能够降低调参复杂度，但也可能出现战术层选中了进攻、技能层却没有可用技能的问题，因此上层需要考虑下层行为的可用性。

---

## 14.2 避免 Boss 重复使用同一技能

假设大招基础评分始终最高，那么只要技能冷却完成，Boss 就会立刻使用。

可以增加历史行为惩罚。

\[
U'=U\times P^n
\]

其中：

- \(U\) 为原始评分。
- \(P\) 为重复惩罚系数。
- \(n\) 为连续使用次数。

假设：

\[
U=0.9,\quad P=0.6
\]

| 连续使用次数 | 最终评分 |
|---:|---:|
| 0 | 0.900 |
| 1 | 0.540 |
| 2 | 0.324 |
| 3 | 0.194 |
| 4 | 0.117 |

```cpp
if (Action == LastAction)
{
    Score *= FMath::Pow(
        0.6f,
        ConsecutiveCount
    );
}
```

还可以实现随时间恢复的惩罚：

```cpp
// 距离上次使用该技能已经过去的时间
float ElapsedTime =
    CurrentTime - LastUsedTime;

// 5秒内逐渐恢复评分
float RecoveryFactor = FMath::Clamp(
    ElapsedTime / 5.f,
    0.f,
    1.f
);

float FinalScore = BaseScore * RecoveryFactor;
```

这里需要区分：

- 技能冷却，限制能不能使用。
- 历史惩罚，降低再次使用的意愿。

---

## 14.3 连招系统如何结合效用 AI

动作游戏中，一个 Boss 的技能可能存在以下连招关系。

```mermaid
flowchart TD
    A["普通攻击第一段"] --> B["普通攻击第二段"]
    B --> C["普通攻击第三段"]
    B --> D["蓄力重击"]
    B --> E["后撤闪避"]

    C --> F["终结技"]
    D --> G["跳跃攻击"]
```

当第一段普通攻击结束后，不一定需要重新评估全部技能。

可以根据连招图获取允许衔接的候选技能。

```cpp
TArray<FSkillID> Candidates =
    ComboGraph.GetNextSkills(CurrentSkill);
```

随后只对合法的下一段技能进行效用评分。

例如：

| 可衔接技能 | 评分 |
|---|---:|
| 普攻第三段 | 0.65 |
| 蓄力重击 | 0.92 |
| 后撤闪避 | 0.35 |

最终选择蓄力重击。

这种设计能够同时保证：

- 动画衔接合理。
- 连招规则正确。
- AI 可以根据玩家反应动态调整连招。
- 避免随机选择无法衔接的技能。

---

## 14.4 Boss 如何判断是否闪避玩家攻击

简单的做法是：

```cpp
if (PlayerIsAttacking)
{
    Dodge();
}
```

这样会导致 Boss 在玩家刚开始攻击、甚至攻击根本无法命中时就立即闪避。

更合理的方案是计算攻击威胁程度。

例如：

\[
Threat =
HitProbability
\times DamageDanger
\times TimeUrgency
\]

三个因素分别代表：

- 攻击命中可能性。
- 攻击伤害危险程度。
- 攻击即将命中的紧迫程度。

```cpp
float HitProbability = 0.9f;

// 伤害相对于当前生命值的危险程度
float DamageDanger = FMath::Clamp(
    ExpectedDamage / FMath::Max(CurrentHealth, 1.f),
    0.f,
    1.f
);

// 攻击命中剩余时间越短，紧迫程度越高
float TimeUrgency = 1.f - FMath::Clamp(
    TimeToImpact / 0.8f,
    0.f,
    1.f
);

float Threat =
    HitProbability *
    DamageDanger *
    TimeUrgency;
```

如果需要判断完美闪避，则可以将剩余命中时间通过钟形曲线进行评分：

```cpp
float DodgeTimingScore = GaussianScore(
    TimeToImpact,
    0.18f,  // 理想闪避提前时间
    0.06f   // 容忍范围
);
```

还要结合技能实际无敌帧、位移距离、方向及 AI 反应时间进行判断。

---

## 14.5 避免 Boss 拥有读指令能力

玩家刚按下攻击键，Boss 就立即闪避，会产生明显的 AI 作弊感。

可以设计：

- 感知延迟。
- 决策延迟。
- 反应时间。
- 感知精度。
- 反应概率。
- 可见性检测。

示例配置：

| 参数 | 普通怪物 | 精英怪物 | 高难度 Boss |
|---|---:|---:|---:|
| 反应时间 | 400 ms | 250 ms | 150 ms |
| 闪避反应概率 | 20% | 50% | 80% |
| 战术决策间隔 | 0.4 s | 0.2 s | 0.1 s |

这些是设计示例，需要根据游戏战斗速度调整。

AI 可以根据已经表现出来的攻击动作、技能前摇、攻击范围和感知事件做出反应，避免直接读取玩家尚未表现出来的输入意图。

---

## 14.6 多只怪物如何避免同时攻击玩家

这是群体战斗 AI 的经典问题。

假设附近有 10 只怪物，每只怪物都发现当前攻击评分最高，那么可能出现 10 只怪物同时攻击玩家。

可以引入 Attack Token（攻击令牌）机制。

```mermaid
flowchart TD
    A["战斗协调管理器"] --> B["攻击令牌池<br/>共2个"]

    B --> C["怪物A 获得令牌"]
    B --> D["怪物B 获得令牌"]

    C --> E["允许攻击"]
    D --> E

    A --> F["其他怪物暂无令牌"]
    F --> G["绕圈、走位、等待"]
```

在行为筛选时：

```cpp
// 没有获得攻击令牌的怪物
// 暂时不能参与近战攻击选择
if (Action.bRequiresAttackToken &&
    !CombatManager->HasAttackToken(Self))
{
    return false;
}
```

也可以将令牌分配本身设计成效用评分系统。

例如综合：

- 怪物与玩家距离。
- 距离上次攻击时间。
- 当前攻击角度。
- 技能威胁。
- 怪物类型。
- 当前是否拥有攻击机会。

让最适合攻击的怪物获得令牌。

令牌还需要在行为结束、技能失败、怪物死亡、目标丢失等情况下及时释放。

---

# 十五、效用 AI 的性能优化

## 15.1 是否需要每帧计算所有行为？

通常没有必要。

假设：

- 场景中存在 100 只怪物。
- 每只怪物拥有 20 个候选行为。
- 每个行为拥有 8 个评分因子。
- 游戏帧率为 60 FPS。

如果每帧全部计算：

\[
100\times20\times8\times60
=960000
\]

每秒需要执行 96 万次评分因子计算。

如果每秒只计算 5 次：

\[
100\times20\times8\times5
=80000
\]

每秒降到 8 万次。

评分次数降低约 91.7%。

当然，真实 CPU 时间还取决于每个评分因子的具体实现。

---

## 15.2 决策降频

参考设计：

| AI 类型 | 决策间隔 |
|---|---:|
| 远距离普通怪物 | 1～2 秒 |
| 附近非战斗怪物 | 0.5～1 秒 |
| 普通战斗怪物 | 0.2～0.5 秒 |
| 精英怪物 | 0.1～0.3 秒 |
| Boss 战术选择 | 0.1～0.2 秒 |
| 紧急闪避、受击 | 事件驱动 |

这些时间属于调优起点。

**需要将战术决策频率、技能更新频率和碰撞检测频率分开。**

AI 每 0.2 秒选择一次战术，不代表武器攻击检测也应该每 0.2 秒执行一次。

---

## 15.3 事件驱动

以下事件可以立即请求重新决策：

- 当前技能结束。
- 当前目标死亡。
- 目标丢失。
- 当前移动失败。
- 受到攻击威胁。
- 进入下一战斗阶段。
- 玩家进入破防状态。
- 关键技能冷却结束。

```cpp
void UUtilityAIComponent::RequestReevaluation()
{
    // 标记下一次需要重新决策
    bDecisionDirty = true;
}
```

```cpp
void UUtilityAIComponent::UpdateDecision(float DeltaTime)
{
    TimeSinceLastDecision += DeltaTime;

    if (!bDecisionDirty &&
        TimeSinceLastDecision < DecisionInterval)
    {
        return;
    }

    // 当前还不允许进行普通行为切换
    if (!CanReevaluateNow())
    {
        return;
    }

    bDecisionDirty = false;
    TimeSinceLastDecision = 0.f;

    EvaluateAndSelectAction();
}
```

紧急强制控制、死亡等事件应有独立处理途径，避免被普通决策限制阻塞。

---

## 15.4 先进行低成本过滤

不同检测的性能开销存在明显差异。

| 检测 | 相对开销 |
|---|---|
| 布尔值判断 | 很低 |
| 数值比较 | 很低 |
| 距离平方 | 很低 |
| GameplayTag 判断 | 通常较低 |
| 曲线采样 | 较低 |
| 射线检测 | 取决于场景 |
| 多次碰撞 Sweep | 较高 |
| 导航寻路 | 可能较高 |
| 复杂 EQS 查询 | 可能较高 |

推荐顺序：

```mermaid
flowchart TD
    A["20个候选技能"] --> B["冷却与标签过滤"]
    B --> C["剩余12个"]
    C --> D["距离与角度过滤"]
    D --> E["剩余6个"]
    E --> F["基础效用评分"]
    F --> G["选出高分候选"]
    G --> H["视野、路径、碰撞验证"]
    H --> I["执行最终技能"]
```

对于最终验证失败的行为，应继续检查剩余候选或重新决策。

---

## 15.5 使用距离平方

```cpp
// 获取距离平方
float DistSquared = FVector::DistSquared(
    SelfLocation,
    TargetLocation
);

// 比较时同样使用最大距离的平方
if (DistSquared > FMath::Square(MaxDistance))
{
    return false;
}
```

距离筛选阶段可以避免不必要的开平方运算。

如果后续响应曲线需要真实距离，则可以在过滤完成后统一计算一次。

---

## 15.6 多线程优化

效用 AI 中的纯数学评分适合进行并行计算。

推荐结构：

```mermaid
flowchart TD
    A["Game Thread<br/>收集游戏对象数据"] --> B["生成只读 Context 快照"]
    B --> C["Worker Thread 1<br/>怪物1～50"]
    B --> D["Worker Thread 2<br/>怪物51～100"]
    B --> E["Worker Thread 3<br/>怪物101～150"]

    C --> F["Game Thread<br/>收集决策结果"]
    D --> F
    E --> F

    F --> G["校验并执行行为"]
```

工作线程适合执行：

- 数学公式。
- 数组遍历。
- 预采样曲线查表。
- 加权评分。
- 候选行为筛选。

需要避免未经线程安全保证地在工作线程中执行：

- 访问和修改 Actor。
- 访问可能变化的 UObject。
- 调用 GAS 激活技能。
- 修改 Blackboard。
- 操作动画和 AIController。

推荐在游戏线程提取数据快照，将必要的曲线预采样为只读数组，工作线程完成计算后，再回到游戏线程验证结果是否仍然有效。

对于少量 Boss，通常没有必要专门进行多线程评分，任务调度开销可能超过收益。

---

# 十六、多人游戏中的效用 AI

在服务器权威的多人动作游戏中，主要战斗 AI 决策建议放在服务器执行。

```mermaid
flowchart TD
    A["服务器 AIController"] --> B["感知玩家"]
    B --> C["Utility AI 计算评分"]
    C --> D["选择攻击技能"]
    D --> E["服务器 GAS 激活技能"]
    E --> F["服务器伤害判定"]

    E --> G["同步技能与动画表现"]
    F --> H["同步生命值与战斗状态"]

    G --> I["客户端A"]
    G --> J["客户端B"]
    H --> I
    H --> J
```

一般不需要向所有客户端同步：

- 每个技能的效用评分。
- 每个评分因子的输入值。
- 行为树完整运行状态。
- AI 内部选择随机数。
- 所有候选行为。

通常只需要同步玩家能够观察或需要参与表现的结果：

- 怪物位置和旋转。
- 当前技能及其执行状态。
- 攻击目标。
- 必要的动作时间信息。
- 生命值。
- 受击状态。
- 战斗阶段。

客户端可以负责表现层的插值和特效处理。

对于加权随机决策，通常由服务器完成选择并同步结果，避免多个客户端独立随机导致表现不一致。

---

# 十七、效用 AI 如何调试

效用 AI 最麻烦的工程问题之一就是调试。

当策划问：

> 为什么 Boss 明明可以攻击，却连续后撤了三次？

如果系统只输出最终选中的行为，就很难定位问题。

建议为每一次重要决策记录评分明细。

例如：

| 行为 | 距离 | 机会 | 安全性 | 权重 | 历史修正 | 最终分数 |
|---|---:|---:|---:|---:|---:|---:|
| 普通攻击 | 0.90 | 0.80 | 0.70 | 1.0 | 0.6 | 0.480 |
| 重击 | 0.80 | 0.90 | 0.70 | 1.1 | 1.0 | 0.880 |
| 闪避 | 0.80 | 0.40 | 0.60 | 1.0 | 1.0 | 0.600 |
| 后撤 | 0.50 | 0.70 | 0.90 | 1.0 | 1.0 | 0.700 |

上表采用等权平均后乘以行为权重和历史修正。

同时需要记录：

- 当前选中行为。
- 当前行为持续时间。
- 行为是否允许取消。
- 所有被过滤的技能。
- 每个技能被过滤的原因。
- 本次决策触发事件。
- 随机选择使用的随机种子或结果。

UE5 中可以结合：

- Gameplay Debugger。
- Visual Logger。
- Unreal Insights。
- Behavior Tree Debugger。
- StateTree Debugger。
- 自定义 Debug HUD。

例如通过屏幕调试信息显示：

```cpp
DrawDebugString(
    GetWorld(),
    BossLocation + FVector(0.f, 0.f, 180.f),
    FString::Printf(
        TEXT("当前行为: %s 评分: %.2f"),
        *ActionName,
        FinalScore
    ),
    nullptr,
    FColor::Green,
    0.2f
);
```

性能分析时还可以使用：

```cpp
TRACE_CPUPROFILER_EVENT_SCOPE(
    UtilityAI_EvaluateActions
);
```

在 Unreal Insights 中查看 AI 决策实际消耗。

---

# 十八、效用 AI 高频面试题及答案

## 1. 什么是效用 AI？★★★★★

效用 AI 是一种基于数值评分的决策方法。

它将 AI 可以执行的行为作为候选项，根据当前环境信息，通过评分因子和响应曲线计算每个行为的效用值，最后采用最高分选择、加权随机等方式决定执行哪个行为。

适合同时受到距离、血量、体力、威胁程度和战斗机会等多种因素影响的决策场景。

---

## 2. 效用 AI 和行为树有什么区别？★★★★★

传统行为树通常通过树结构、条件节点和分支优先级决定执行哪个行为。

效用 AI 通过实时计算行为评分，动态确定行为优先级，更适合多因素共同影响的战术决策。

两者可以结合使用，由行为树负责整体任务流程，效用 AI 负责具体行为选择。

---

## 3. 为什么需要响应曲线？★★★★★

不同环境数据具有不同的数值范围和业务含义。

例如距离以厘米表示，生命值以百分比表示，时间以秒表示。

响应曲线能够将这些输入转换到统一的评分范围，同时表达非线性的行为偏好。

例如突进技能距离过远或者过近都不合适，可以使用钟形曲线描述最佳释放距离。

---

## 4. 多个 Consideration 如何计算最终分数？★★★★★

常用方法包括：

- 加权平均。
- 直接相乘。
- 几何平均。
- Min 与 Max。
- 多种方法组合。

加权平均允许因素互相补偿，乘法对低分因素更加敏感，几何平均可以缓解不同评分因子数量带来的偏差。

UE5 StateTree 原生效用选择器使用 AND 取最小值、OR 取最大值的组合方式。

---

## 5. 如何避免 AI 在多个行为之间频繁切换？★★★★★

可以采用：

1. 当前行为评分加成。
2. 行为切换阈值。
3. 最小执行时间。
4. 行为锁定。
5. 动画取消窗口。
6. 降低普通决策频率。
7. 区分当前行为和期望行为。

动作游戏中还需要结合 GAS 和 Montage 的技能生命周期，防止 AI 随意打断正在执行的攻击。

---

## 6. 为什么不直接选择评分最高的技能？★★★★★

如果环境变化较小，最高分策略可能导致 AI 持续使用同一个技能，降低行为多样性。

可以采用：

- 加权随机。
- Top-K 随机。
- Softmax。
- 技能冷却。
- 重复行为惩罚。
- 历史行为记忆。

在合理性和不可预测性之间进行平衡。

---

## 7. 效用 AI 如何与 GAS 结合？★★★★★

首先收集 ASC 的属性、标签、冷却和资源信息，对无法使用的技能进行过滤。

随后计算剩余技能的效用分数，选择合适的 GameplayAbility，通过 `TryActivateAbility` 请求激活。

技能激活后由 GAS 管理资源消耗、冷却、动画和技能生命周期，AI 等待技能结束或允许取消后重新决策。

---

## 8. StateTree 效用 AI 是否每帧重新选择最高分行为？★★★★★

不会自动因为分数变化而重新选择。

StateTree 主要在启动和触发状态转换时执行状态选择。需要通过任务结束、事件或条件转换等方式，重新进入对应的效用选择流程。

---

## 9. 如何优化大量怪物的效用 AI？★★★★★

主要包括：

- 降低决策频率。
- 根据距离进行 AI LOD。
- 使用事件驱动。
- 多个怪物分帧更新。
- 共享 Context 数据。
- 先执行低成本硬条件过滤。
- 对高分候选执行昂贵的空间查询。
- 预采样响应曲线。
- 对批量纯数学评分进行并行化。

最后使用 Unreal Insights 验证实际性能瓶颈。

---

## 10. 如何设计一个具有智能感的动作游戏 Boss？★★★★★

可以采用分层 AI 架构。

由 StateTree 管理 Boss 战斗阶段、死亡、受击和转阶段，由效用 AI 根据玩家距离、攻击威胁、技能后摇、自身体力、技能冷却以及历史行为选择战术和技能。

通过 GAS 执行技能，使用 EQS 选择战斗位置，同时加入反应延迟、行为惯性、重复行为惩罚、连招约束和动画取消窗口。

多人游戏中由服务器进行权威决策和战斗判定，客户端负责同步后的表现。

---

# 十九、总结

对于 UE5 动作游戏客户端开发，建议重点掌握以下知识点。

| 知识点 | 重要程度 |
|---|---|
| 效用 AI 基本原理 | ★★★★★ |
| Action 和 Consideration | ★★★★★ |
| Context 决策上下文 | ★★★★★ |
| Response Curve 响应曲线 | ★★★★★ |
| 多因素评分算法 | ★★★★★ |
| 硬条件与软条件 | ★★★★★ |
| 最高分与加权随机选择 | ★★★★★ |
| 行为惯性与切换阈值 | ★★★★★ |
| StateTree 原生效用选择 | ★★★★★ |
| 效用 AI 与 GAS 结合 | ★★★★★ |
| 技能取消与生命周期 | ★★★★★ |
| 行为树与效用 AI 结合 | ★★★★★ |
| Boss 连招决策 | ★★★★★ |
| 群体攻击令牌 | ★★★★ |
| EQS 空间位置选择 | ★★★★ |
| 多线程与性能优化 | ★★★★ |
| Softmax 选择 | ★★★ |

最后，可以用下面这套架构理解整个动作游戏 AI 系统。

```mermaid
flowchart TD
    A["AI Perception<br/>我感知到了什么"] --> B["Context<br/>我当前处于什么环境"]
    B --> C["StateTree / FSM<br/>我处于什么战斗阶段"]
    C --> D["Utility AI<br/>我现在应该做什么"]
    D --> E["EQS<br/>我应该去哪里"]
    D --> F["GAS<br/>我应该释放什么技能"]
    E --> G["Navigation / Movement<br/>如何移动"]
    F --> H["Montage / Motion Warping<br/>如何表现动作"]
    H --> I["战斗判定与伤害计算"]
    I --> J["行为结束与环境变化"]
    J --> B
```

**效用 AI 最核心的价值，是将复杂的行为选择问题转化为可以配置、可以计算、可以调试的数值评分问题。**

对于中高级 UE5 动作游戏客户端岗位，尤其需要理解从环境感知、动态评分、技能选择，到 GAS 执行、动作取消和重新决策这一整套闭环。
