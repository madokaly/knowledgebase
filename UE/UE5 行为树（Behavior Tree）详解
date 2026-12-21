# UE5 行为树（Behavior Tree）详解

行为树是 UE5 中非常重要的 AI 决策系统，常用于普通怪物、精英怪、Boss、NPC、队友 AI 等。

以《鸣潮》这类动作游戏为背景，一个 Boss 可能需要实现以下行为。

- 没有发现玩家时，在指定区域巡逻。
- 发现玩家后，向玩家移动。
- 距离较远时，释放突进技能。
- 距离较近时，释放近战连招。
- 玩家攻击时，根据情况进行闪避、格挡或反击。
- 韧性耗尽时，打断当前行为，进入破防状态。
- 血量低于 50% 时，进入第二阶段。
- 玩家死亡或脱离战斗区域后，返回出生点。

这些行为之间涉及大量的条件判断、优先级、行为切换和中断处理，行为树非常适合管理这类逻辑。

下面从**基本原理、节点类型、黑板系统、执行机制、中断机制、底层源码、C++ 实现、Boss AI 架构及面试题**几个方面详细讲解。

---

# 一、什么是行为树

## 1.1 行为树的基本概念

Behavior Tree（行为树），简称 BT，是一种通过树形结构组织 AI 决策和行为的技术。

它将复杂的 AI 逻辑拆分为多个可以独立执行、组合和复用的节点。

例如，一个简单的怪物 AI。

```mermaid
flowchart TD
    Root["Root 根节点"] --> S["Selector 选择节点"]
    S --> A["死亡处理"]
    S --> B["受击处理"]
    S --> C["战斗行为"]
    S --> D["巡逻行为"]

    C --> E["近战攻击"]
    C --> F["追击玩家"]

    D --> G["寻找巡逻点"]
    D --> H["移动到巡逻点"]
    D --> I["等待"]

    style Root fill:#455a64,color:#fff
    style S fill:#3569a8,color:#fff
    style C fill:#3569a8,color:#fff
    style D fill:#3569a8,color:#fff
    style A fill:#b44b4b,color:#fff
    style B fill:#b97730,color:#fff
```

假设这些分支分别配置了相应的条件，AI 会按照优先级进行决策。

| 优先级 | 条件 | 行为 |
|---|---|---|
| 1 | 已经死亡 | 执行死亡处理 |
| 2 | 处于硬直状态 | 执行受击处理 |
| 3 | 存在攻击目标且满足攻击条件 | 攻击玩家 |
| 4 | 存在攻击目标且距离较远 | 追击玩家 |
| 5 | 没有攻击目标 | 巡逻 |

在 UE5 中，行为树的搜索顺序通常是**从上到下、从左到右**，左侧分支具有更高的执行优先级。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-tree-in-unreal-engine---overview?utm_source=chatgpt.com)

---

## 1.2 如果不使用行为树

假设我们直接使用 C++ 编写怪物 AI。

```cpp
void AEnemyCharacter::UpdateAI()
{
    // 角色死亡，优先处理
    if (bIsDead)
    {
        HandleDeath();
        return;
    }

    // 角色处于硬直状态
    if (bIsStunned)
    {
        HandleStun();
        return;
    }

    // 存在攻击目标
    if (TargetActor)
    {
        float Distance = GetDistanceTo(TargetActor);

        // 近战攻击
        if (Distance <= 200.f && bCanAttack)
        {
            Attack();
        }
        // 远距离突进
        else if (Distance >= 800.f && bCanDash)
        {
            DashAttack();
        }
        // 追击
        else
        {
            ChaseTarget();
        }
    }
    else
    {
        // 没有目标，进行巡逻
        Patrol();
    }
}
```

当 AI 行为比较简单时，这种方式完全可行。

但是随着需求增加，就会出现很多问题。

- 条件判断越来越复杂。
- 行为之间存在大量耦合。
- 每个行为都需要处理进入、持续和退出。
- 难以处理异步行为，例如移动、技能释放。
- 难以管理行为被打断后的资源清理。
- 策划难以直接调整 AI 行为。
- 不同怪物之间的逻辑难以复用。

行为树通过统一的节点执行规则和中断机制来管理这些问题。

---

# 二、UE5 AI 系统整体架构

理解行为树之前，首先需要了解它与 UE5 其他 AI 模块的关系。

## 2.1 整体架构图

```mermaid
flowchart TD
    A["AIController<br/>AI控制器"] --> B["AI Perception<br/>AI感知组件"]
    A --> C["Blackboard Component<br/>黑板组件"]
    A --> D["Behavior Tree Component<br/>行为树组件"]
    A --> E["Path Following Component<br/>路径跟随组件"]

    B -->|"写入感知信息"| C
    C -->|"读取数据、通知变化"| D

    D --> F["Move To<br/>移动任务"]
    D --> G["Attack<br/>攻击任务"]
    D --> H["EQS<br/>环境查询"]

    F --> E
    E --> I["Character Movement<br/>角色移动组件"]
    G --> J["GAS / 战斗组件"]
    J --> K["Montage<br/>动画蒙太奇"]

    I --> L["Character<br/>怪物角色"]
    K --> L

    style A fill:#365d96,color:#fff
    style C fill:#a87528,color:#fff
    style D fill:#357c59,color:#fff
    style L fill:#6d5296,color:#fff
```

## 2.2 核心类及职责

| 类名 | 中文名称 | 主要职责 |
|---|---|---|
| `AAIController` | AI 控制器 | 控制 Pawn，组织 AI 各模块 |
| `APawn` | 可控制对象 | 被 AIController 控制的实体 |
| `ACharacter` | 角色 | 提供骨骼、碰撞和角色移动能力 |
| `UBrainComponent` | 大脑组件 | AI 逻辑组件的基类 |
| `UBehaviorTree` | 行为树资产 | 保存行为树的结构和配置 |
| `UBehaviorTreeComponent` | 行为树组件 | 运行行为树、搜索节点、处理任务和中断 |
| `UBlackboardData` | 黑板资产 | 定义黑板变量的名称及类型 |
| `UBlackboardComponent` | 黑板组件 | 保存运行时的黑板数据 |
| `UAIPerceptionComponent` | AI 感知组件 | 处理视觉、听觉、伤害等感知信息 |
| `UPathFollowingComponent` | 路径跟随组件 | 管理 AI 沿导航路径移动 |
| `UNavigationSystemV1` | 导航系统 | 提供寻路和导航数据查询 |
| `UEnvQueryManager` | EQS 管理器 | 执行环境查询 |

可以简单理解为：

- **AIController**：组织和控制 AI。
- **AI Perception**：获取外界信息。
- **Blackboard**：保存 AI 已知的信息。
- **Behavior Tree**：根据已知信息进行决策。
- **Task**：执行具体行为。
- **Character**：完成实际的移动、攻击和动画表现。

---

## 2.3 AIController 和 Character 的关系

AIController 和 PlayerController 在角色控制体系中处于类似的位置。

```mermaid
flowchart TD
    A["AActor"] --> B["AController"]
    A --> C["APawn"]

    B --> D["APlayerController"]
    B --> E["AAIController"]

    C --> F["ACharacter"]

    D -.->|"Possess 玩家控制"| G["玩家角色"]
    E -.->|"Possess AI控制"| H["怪物角色"]

    F --> G
    F --> H

    style D fill:#3569a8,color:#fff
    style E fill:#357c59,color:#fff
```

玩家角色的行为通常来自玩家输入。

怪物角色的行为通常来自 AI 决策系统。

两者可以使用相同的移动组件、技能系统、属性系统和动画系统。

例如：

```cpp
// 玩家通过输入释放技能
PlayerInput -> AbilitySystemComponent

// AI通过行为树释放技能
BehaviorTree -> AbilitySystemComponent
```

这样可以让玩家和怪物复用大量底层战斗逻辑。

---

# 三、行为树的五种核心节点

UE5 行为树主要包含以下五类节点。

| 节点 | 中文名称 | 作用 | 重要程度 |
|---|---|---|---|
| Root | 根节点 | 行为树入口 | ★★★ |
| Composite | 组合节点 | 控制子节点执行顺序 | ★★★★★ |
| Task | 任务节点 | 执行具体行为 | ★★★★★ |
| Decorator | 装饰器节点 | 控制执行条件和行为中断 | ★★★★★ |
| Service | 服务节点 | 周期性更新数据 | ★★★★★ |

这五种节点是掌握行为树的基础。

---

# 四、Root（根节点）

Root 是行为树的入口节点。

每棵行为树只有一个 Root。

它具有以下特点。

- 只能连接一个直接子节点。
- 直接子节点必须是 Composite（组合节点）。
- 不能直接添加 Decorator 和 Service。
- 可以在行为树资产中指定使用的 Blackboard。

通常 Root 下面会连接一个 Selector。

```mermaid
flowchart TD
    A["Root"] --> B["Selector"]
    B --> C["死亡"]
    B --> D["战斗"]
    B --> E["巡逻"]
```

Root 本身主要负责提供行为树入口。

实际的决策通常从下面的组合节点开始。

---

# 五、Composite（组合节点）★★★★★

组合节点负责决定子节点按照什么顺序执行。

UE5 提供三种主要的组合节点。

| 节点 | 中文名称 | 核心规则 |
|---|---|---|
| Selector | 选择节点 | 遇到成功就结束 |
| Sequence | 顺序节点 | 遇到失败就结束 |
| Simple Parallel | 简单并行节点 | 主任务与后台子树同时运行 |

在讲解组合节点之前，需要先理解任务的执行结果。

## 5.1 行为树节点的执行结果

UE5 使用 `EBTNodeResult::Type` 表示节点结果。

```cpp
namespace EBTNodeResult
{
    enum Type
    {
        Succeeded,   // 执行成功
        Failed,      // 执行失败
        Aborted,     // 被中断
        InProgress   // 正在执行，尚未结束
    };
}
```

| 返回值 | 含义 | 示例 |
|---|---|---|
| Succeeded | 执行成功 | 成功到达目标位置 |
| Failed | 执行失败 | 找不到有效路径 |
| InProgress | 执行中 | 正在移动或释放技能 |
| Aborted | 被中断 | 移动过程中进入硬直 |

其中，**InProgress 是理解 UE5 行为树运行机制的关键**。

例如怪物需要移动 5 秒才能到达玩家身边。

移动任务开始后，会返回 `InProgress`，行为树保留当前任务的运行状态，直到移动结束或者被中断。

---

## 5.2 Selector（选择节点）

### 执行规则

Selector 可以理解为多个备选方案。

从左向右依次尝试子节点。

- 子节点成功，Selector 成功并结束。
- 子节点失败，继续尝试下一个。
- 子节点正在执行，等待该节点结束。
- 所有子节点失败，Selector 失败。

逻辑上类似于 OR（逻辑或）。

```mermaid
flowchart TD
    S["Selector 选择节点"] --> A{"近战攻击"}
    A -->|"成功"| OK["Selector 成功"]
    A -->|"失败"| B{"远程攻击"}
    B -->|"成功"| OK
    B -->|"失败"| C{"追击玩家"}
    C -->|"成功"| OK
    C -->|"失败"| F["Selector 失败"]

    style OK fill:#357c59,color:#fff
    style F fill:#b44b4b,color:#fff
```

### 示例

假设 Boss 有三个行为。

```text
Selector
    ├── 近战攻击
    ├── 远程攻击
    └── 追击玩家
```

当前玩家距离 Boss 600cm。

| 执行顺序 | 节点 | 执行结果 |
|---|---|---|
| 1 | 近战攻击 | Failed，距离过远 |
| 2 | 远程攻击 | InProgress，正在释放 |
| 3 | 追击玩家 | 暂时不会执行 |

当远程攻击成功结束后，Selector 同样返回成功，本轮选择结束。

### 原理伪代码

```cpp
// 用于说明执行规则，省略运行状态保存和中断处理
Result ExecuteSelector()
{
    for (Node* Child : Children)
    {
        Result R = Child->Execute();

        // 任意一个节点成功，整体成功
        if (R == Succeeded)
        {
            return Succeeded;
        }

        // 当前行为还在执行
        if (R == InProgress)
        {
            return InProgress;
        }

        // 当前节点失败，继续尝试下一个节点
    }

    // 所有节点都失败
    return Failed;
}
```

实际 UE5 会保存当前执行进度，通过行为树组件管理后续搜索。

### 常见用途

- 攻击、追击、巡逻之间的选择。
- 不同技能之间的选择。
- 闪避、格挡、反击之间的选择。
- Boss 不同阶段的行为选择。

---

## 5.3 Sequence（顺序节点）

### 执行规则

Sequence 可以理解为依次完成多个步骤。

- 子节点成功，继续执行下一个。
- 子节点失败，整个 Sequence 失败。
- 子节点正在执行，等待其结束。
- 所有子节点成功，Sequence 成功。

逻辑上类似于 AND（逻辑与）。

Selector 和 Sequence 的执行规则也是 UE 官方组合节点的基本定义。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-behavior-tree-node-reference-composites?utm_source=chatgpt.com)

### 示例

假设 Boss 需要完成一次近战攻击。

```mermaid
flowchart TD
    A["Sequence 近战攻击流程"] --> B{"移动到攻击范围"}
    B -->|"成功"| C{"转向玩家"}
    C -->|"成功"| D{"释放攻击技能"}
    D -->|"成功"| E{"等待攻击后摇"}
    E -->|"成功"| F["整体成功"]

    B -->|"失败"| G["整体失败"]
    C -->|"失败"| G
    D -->|"失败"| G
    E -->|"失败"| G

    style F fill:#357c59,color:#fff
    style G fill:#b44b4b,color:#fff
```

如果移动到攻击范围失败，后面的转向、攻击、等待都不会执行。

### 原理伪代码

```cpp
Result ExecuteSequence()
{
    for (Node* Child : Children)
    {
        Result R = Child->Execute();

        // 任意一个步骤失败，整个流程失败
        if (R == Failed)
        {
            return Failed;
        }

        // 当前步骤没有完成，等待
        if (R == InProgress)
        {
            return InProgress;
        }

        // 当前步骤成功，继续下一个
    }

    return Succeeded;
}
```

### 常见用途

- 寻找目标 → 移动 → 攻击。
- 寻找掩体 → 移动 → 躲避。
- 选择巡逻点 → 移动 → 等待。
- 选择技能 → 调整朝向 → 释放技能。

---

## 5.4 Selector 和 Sequence 的区别

这是非常常见的面试题。

| 对比项 | Selector | Sequence |
|---|---|---|
| 中文名称 | 选择节点 | 顺序节点 |
| 逻辑关系 | OR | AND |
| 遇到成功 | 整体成功 | 继续执行 |
| 遇到失败 | 尝试下一个 | 整体失败 |
| 遇到 InProgress | 等待 | 等待 |
| 全部成功 | 成功 | 成功 |
| 全部失败 | 失败 | 失败 |
| 适用场景 | 多个备选行为 | 多个连续步骤 |

**记忆方法**

- Selector：只要有一个成功即可。
- Sequence：必须全部成功才行。

---

## 5.5 Simple Parallel（简单并行节点）

Simple Parallel 可以让两个行为在逻辑上同时执行。

它包含两个部分。

- Main Task（主任务），左侧的单个 Task。
- Background Tree（后台子树），右侧的辅助行为。

例如 Boss 一边移动，一边进行远程攻击。

```mermaid
flowchart TD
    A["Simple Parallel"] --> B["主任务<br/>持续远程攻击"]
    A --> C["后台子树<br/>Sequence"]
    C --> D["选择移动位置"]
    C --> E["移动到目标位置"]
    C --> F["调整朝向"]

    style B fill:#357c59,color:#fff
    style C fill:#3569a8,color:#fff
```

### Finish Mode（结束模式）

| 模式 | 含义 |
|---|---|
| Immediate | 主任务结束后，立即中断后台子树 |
| Delayed | 主任务结束后，等待后台子树执行结束 |

这是 UE5 Simple Parallel 官方提供的两种结束方式。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-behavior-tree-node-reference-composites?utm_source=chatgpt.com)

### 注意事项

这里的并行指逻辑上的并行，不代表 UE 会为两个行为分别创建线程。

例如：

- 移动任务持续执行。
- 攻击任务持续执行。
- 两者具有重叠的运行时间。

它们仍然需要协调角色的移动、旋转和动画控制权。

例如技能使用 Root Motion（根运动）控制角色冲刺，同时后台任务又执行 Move To，就可能产生移动冲突。

---

# 六、Blackboard（黑板系统）★★★★★

## 6.1 什么是黑板

Blackboard 是行为树运行期间使用的数据存储系统。

可以将它理解为 AI 的运行时记忆。

例如，一个 Boss 可能需要记录以下数据。

| Blackboard Key | 数据类型 | 含义 |
|---|---|---|
| TargetActor | Object / Actor | 当前攻击目标 |
| LastKnownLocation | Vector | 玩家最后出现的位置 |
| DistanceToTarget | Float | 与目标的距离 |
| HasLineOfSight | Bool | 是否具有目标视野 |
| IsDead | Bool | 是否死亡 |
| IsStunned | Bool | 是否处于硬直 |
| CanMeleeAttack | Bool | 当前是否允许发起近战攻击 |
| PatrolLocation | Vector | 巡逻目标位置 |
| SpawnLocation | Vector | 出生位置 |
| BossPhase | Enum | Boss 当前阶段 |
| SelectedSkillID | Int | 当前选择的技能 |
| HealthPercent | Float | 当前生命值比例 |

黑板本身负责保存数据。

具体的数据由感知系统、战斗系统、Service、Task 或 AIController 写入。

---

## 6.2 黑板的工作原理

```mermaid
flowchart LR
    A["视觉感知"] --> B["Blackboard<br/>黑板"]
    C["战斗组件"] --> B
    D["Service"] --> B
    E["AIController"] --> B

    B --> F["Decorator<br/>判断条件"]
    B --> G["Task<br/>读取目标"]
    B --> H["行为树<br/>重新决策"]

    style B fill:#a87528,color:#fff
```

例如视觉感知发现玩家。

```cpp
// 将玩家设置为攻击目标
Blackboard->SetValueAsObject(
    TEXT("TargetActor"),
    PlayerCharacter
);
```

行为树中的 Decorator 发现 `TargetActor` 已经存在，就可以允许战斗分支执行。

当目标丢失时。

```cpp
// 清除攻击目标
Blackboard->ClearValue(TEXT("TargetActor"));
```

如果设置了相应的观察中断，行为树就可以退出战斗分支。

---

## 6.3 黑板支持的数据类型

| 类型 | 用途 |
|---|---|
| Bool | 是否死亡、是否发现玩家 |
| Int | 技能 ID、攻击次数 |
| Float | 距离、血量比例 |
| Vector | 移动位置、目标位置 |
| Rotator | 目标旋转 |
| Object | 玩家、敌人、其他 UObject |
| Class | 指定对象类型 |
| Enum | 战斗阶段、行为状态 |
| Name | 名称标识 |
| String | 字符串信息 |

### C++ 操作示例

```cpp
UBlackboardComponent* BB = GetBlackboardComponent();

if (!BB)
{
    return;
}

// 写入布尔值
BB->SetValueAsBool(TEXT("IsStunned"), true);

// 写入距离
BB->SetValueAsFloat(
    TEXT("DistanceToTarget"),
    500.f
);

// 写入目标对象
BB->SetValueAsObject(
    TEXT("TargetActor"),
    TargetActor
);

// 写入位置
BB->SetValueAsVector(
    TEXT("PatrolLocation"),
    FVector(100.f, 200.f, 0.f)
);

// 读取目标对象
AActor* Target = Cast<AActor>(
    BB->GetValueAsObject(TEXT("TargetActor"))
);

// 读取距离
float Distance =
    BB->GetValueAsFloat(TEXT("DistanceToTarget"));

// 清理黑板变量
BB->ClearValue(TEXT("TargetActor"));
```

---

## 6.4 多个怪物使用同一个黑板资产，数据会共享吗？

这是一个非常重要的面试问题。

**默认情况下，每个 AI 拥有独立的黑板运行时数据。**

```mermaid
flowchart TD
    A["BB_Enemy<br/>共享黑板资产"] --> B["怪物A<br/>BlackboardComponent"]
    A --> C["怪物B<br/>BlackboardComponent"]
    A --> D["怪物C<br/>BlackboardComponent"]

    B --> E["目标 玩家1<br/>距离 200"]
    C --> F["目标 玩家2<br/>距离 500"]
    D --> G["目标 空<br/>正在巡逻"]

    style A fill:#a87528,color:#fff
```

原因是：

- `UBlackboardData` 负责定义数据结构。
- `UBlackboardComponent` 负责保存运行时的数据。

多个怪物可以使用相同的数据结构，各自维护自己的变量值。

### Instance Synced（实例同步）

如果某个黑板变量勾选了 `Instance Synced`，该变量可以在使用相应黑板定义的实例间同步。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/AIModule/FBlackboardEntry?utm_source=chatgpt.com)

例如：

- 共享警戒状态。
- 共享全局攻击目标。

需要注意，这里的同步属于黑板实例之间的数据同步，与多人游戏的网络复制是两个概念。

如果需要实现小队共享仇恨，实际项目中通常更适合使用专门的小队管理器，避免不同小队意外共享数据。

---

## 6.5 黑板底层数据结构

从源码角度看，黑板可以简化理解为以下结构。

```cpp
// 原理示意，省略实际源码中的其他字段
class UBlackboardData
{
    // 黑板变量定义
    TArray<FBlackboardEntry> Keys;
};

struct FBlackboardEntry
{
    // 变量名称
    FName EntryName;

    // 变量类型
    UBlackboardKeyType* KeyType;

    // 是否在实例之间同步
    bool bInstanceSynced;
};
```

黑板组件内部会管理值的存储空间和偏移信息。

```cpp
// 原理示意
class UBlackboardComponent
{
    // 黑板资产
    UBlackboardData* BlackboardAsset;

    // 保存实际变量数据的内存
    TArray<uint8> ValueMemory;

    // 每个变量对应的内存偏移信息
    TArray<uint16> ValueOffsets;
};
```

例如：

| KeyID | 变量 | 假设内存偏移 |
|---|---|---|
| 0 | IsDead | 0 |
| 1 | IsStunned | 1 |
| 2 | DistanceToTarget | 4 |
| 3 | TargetActor | 8 |

实际布局会受到类型大小和内存对齐影响。

读取变量时可以通过 KeyID 找到对应的内存位置。

```cpp
// 原理示意
uint8* ValuePtr =
    ValueMemory.GetData() + ValueOffsets[KeyID];
```

因此，在高频执行的 C++ 节点中，可以使用 `FBlackboardKeySelector` 和缓存的 KeyID，减少重复的名称查找。

---

# 七、Decorator（装饰器节点）★★★★★

Decorator 是行为树中非常重要的节点。

它主要负责：

1. 判断某个行为能否进入。
2. 检查正在执行的行为是否仍然满足条件。
3. 在条件发生变化时触发行为中断。
4. 实现冷却、循环、结果修改等特殊规则。

## 7.1 Decorator 的基本使用

例如，攻击行为需要存在攻击目标。

```mermaid
flowchart TD
    A["Selector"] --> B["Decorator<br/>TargetActor Is Set"]
    B --> C["Sequence 战斗"]
    C --> D["追击"]
    C --> E["攻击"]
    A --> F["巡逻"]

    style B fill:#a87528,color:#fff
```

当 `TargetActor` 有值时，允许进入战斗分支。

当 `TargetActor` 为空时，跳过该分支，尝试巡逻。

在 UE 编辑器中，Decorator 是附加在 Composite 或 Task 上的条件节点，图中为便于理解单独画出。

---

## 7.2 常用 Decorator

| 装饰器 | 中文名称 | 作用 |
|---|---|---|
| Blackboard | 黑板条件 | 判断黑板变量是否满足条件 |
| Cooldown | 冷却 | 限制行为重复执行 |
| Loop | 循环 | 重复执行某个分支 |
| Time Limit | 时间限制 | 限制行为执行时间 |
| Force Success | 强制成功 | 让分支的普通失败结果转为成功 |
| Is At Location | 是否到达位置 | 判断 AI 是否到达指定位置 |
| Does Path Exist | 路径是否存在 | 判断目标是否可达 |
| Compare BB Entries | 比较黑板变量 | 比较两个黑板值 |
| Check Gameplay Tag Condition | GameplayTag 条件 | 判断角色是否具有指定标签 |
| Composite Decorator | 组合装饰器 | 组合 AND、OR、NOT 等复杂条件 |

例如 Boss 使用大招时需要满足：

```cpp
// 是否允许释放大招
bool CanUseUltimate =
    HealthPercent < 0.5f       // 血量低于50%
    && bHasTarget             // 存在目标
    && !bIsStunned            // 没有硬直
    && !bUltimateCooldown;    // 技能冷却结束
```

这类逻辑可以通过多个 Decorator、Composite Decorator 或自定义 C++ Decorator 实现。

---

# 八、Observer Aborts（观察中断机制）★★★★★

这是整个行为树中**最重要、最容易出错、面试最常被深入追问的知识点之一**。

## 8.1 为什么需要中断机制

假设怪物正在巡逻。

```text
Selector
    ├── 战斗（条件：存在目标）
    └── 巡逻
```

当前巡逻任务需要执行 10 秒。

执行到第 2 秒时，突然发现玩家。

此时黑板发生变化。

```cpp
TargetActor = Player;
```

那么问题来了。

**怪物会立即停止巡逻，开始战斗吗？**

答案取决于 Decorator 的 `Observer Aborts` 配置，以及当前任务自身的处理机制。

如果没有配置观察中断，巡逻任务可能继续执行，直到任务结束，行为树再次搜索时才进入战斗分支。

UE5 的行为树采用事件驱动机制，黑板变化可以通过观察者触发重新决策。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-tree-in-unreal-engine---overview?utm_source=chatgpt.com)

---

## 8.2 四种 Observer Aborts 模式

| 模式 | 中文名称 | 作用 |
|---|---|---|
| None | 不中断 | 不因该条件变化主动中断行为 |
| Self | 中断自身 | 当前分支不再满足条件时，中断自身 |
| Lower Priority | 中断低优先级 | 当前高优先级分支满足条件时，中断低优先级分支 |
| Both | 双向中断 | 同时具备 Self 和 Lower Priority 的能力 |

以上是 Blackboard Decorator 的核心观察中断设置。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-behavior-tree-node-reference-decorators?utm_source=chatgpt.com)

下面使用同一棵行为树进行解释。

```mermaid
flowchart TD
    A["Selector"] --> B["战斗分支<br/>条件 HasTarget = true"]
    A --> C["巡逻分支<br/>无条件"]

    B --> D["攻击或追击"]
    C --> E["移动和等待"]

    style B fill:#b44b4b,color:#fff
    style C fill:#357c59,color:#fff
```

战斗在左侧，优先级高。

巡逻在右侧，优先级低。

---

## 8.3 None（不中断）

假设战斗分支的 Decorator 设置为 None。

### 情况一：巡逻过程中发现玩家

| 时间 | HasTarget | 当前行为 |
|---|---|---|
| 0 秒 | false | 开始巡逻 |
| 2 秒 | true | 继续巡逻 |
| 5 秒 | true | 继续巡逻 |
| 10 秒 | true | 巡逻结束 |
| 下一轮搜索 | true | 进入战斗 |

### 情况二：战斗过程中丢失玩家

如果攻击任务自身没有检查目标有效性，也没有其他中断条件，那么该任务可以继续执行到结束。

### 适用场景

- 一旦开始，希望自然执行结束的行为。
- 技能释放时只需要检查进入条件。
- 不希望普通条件变化打断的动作。

---

## 8.4 Self（中断自身）

Self 的含义是，当自己的执行条件不再满足时，中断当前分支。

### 情况一：战斗过程中丢失玩家

```mermaid
flowchart TD
    A["正在执行战斗"] --> B["TargetActor 被清空"]
    B --> C["战斗条件不成立"]
    C --> D["Self 中断战斗分支"]
    D --> E["重新搜索行为"]
    E --> F["进入巡逻"]

    style D fill:#b44b4b,color:#fff
```

### 情况二：巡逻过程中发现玩家

Self 不具备抢占低优先级分支的能力。

因此，巡逻行为仍然可能继续执行。

### 适用场景

- 追击目标过程中，目标死亡。
- 持续施法过程中，施法条件失效。
- 防御过程中，体力耗尽。

---

## 8.5 Lower Priority（中断低优先级）

Lower Priority 的含义是，当高优先级分支满足执行条件时，可以打断其右侧正在执行的低优先级分支。

### 巡逻过程中发现玩家

```mermaid
flowchart TD
    A["正在巡逻"] --> B["发现玩家"]
    B --> C["HasTarget = true"]
    C --> D["高优先级战斗分支满足条件"]
    D --> E["中断巡逻任务"]
    E --> F["进入战斗分支"]

    style E fill:#b44b4b,color:#fff
    style F fill:#357c59,color:#fff
```

### 战斗过程中丢失玩家

Lower Priority 本身不会因为自己的条件失效而中断自身。

### 适用场景

- 死亡打断普通行为。
- 破防打断普通攻击。
- 紧急闪避打断追击。
- 特殊技能抢占普通行为。

需要注意，如果高优先级分支还有其他必须满足的条件，行为树会结合这些条件判断分支是否可执行。

---

## 8.6 Both（双向中断）

Both 同时拥有 Self 和 Lower Priority 的能力。

- 发现玩家，可以从巡逻切换到战斗。
- 丢失玩家，可以从战斗切换到巡逻。

```mermaid
flowchart LR
    A["巡逻"] -->|"发现玩家<br/>Lower Priority"| B["战斗"]
    B -->|"丢失玩家<br/>Self"| A

    style A fill:#357c59,color:#fff
    style B fill:#b44b4b,color:#fff
```

适用于需要根据条件动态切换的行为。

---

## 8.7 四种模式的交互演示

下面可以直接模拟黑板变量变化，观察当前执行分支是否发生切换。

两个分支都使用持续等待任务，以便单独观察 Decorator 的中断效果。切换模式会按照当前黑板重新开始搜索。

建议先选择 `None`，勾选“看见玩家”，然后再尝试 `Self`、`Lower Priority` 和 `Both`。



**理解中断机制的关键，是区分当前分支能否被取消，以及其他分支能否被抢占。**

---

## 8.8 Notify Observer（观察通知方式）

Blackboard Decorator 还有一个非常容易被忽略的属性。

`Notify Observer`

| 模式 | 含义 |
|---|---|
| On Result Change | 条件判断结果改变时触发重新评估 |
| On Value Change | 被观察的黑板变量值改变时触发重新评估 |

假设条件为：

```cpp
TargetActor != nullptr
```

当前目标从玩家 A 切换到玩家 B。

```cpp
TargetActor = PlayerA;

TargetActor = PlayerB;
```

虽然目标对象发生了变化，但条件判断结果仍然为 true。

| 变化 | On Result Change | On Value Change |
|---|---|---|
| 空 → 玩家 A | 重新评估 | 重新评估 |
| 玩家 A → 玩家 B | 条件结果未变 | 重新评估 |
| 玩家 B → 空 | 重新评估 | 重新评估 |

重新评估是否最终导致任务中断，还取决于 Observer Aborts、分支条件和当前执行状态。

---

# 九、Service（服务节点）★★★★★

## 9.1 什么是 Service

Service 用于在某个行为分支的活动期间，按照指定时间间隔执行逻辑。

典型用途包括：

- 更新与玩家的距离。
- 计算当前最优攻击目标。
- 更新能否攻击。
- 更新视野信息。
- 计算技能选择权重。
- 检测周围敌人数量。

例如：

```mermaid
flowchart TD
    A["Selector 主行为"] --> B["Sequence 战斗"]
    A --> C["Sequence 巡逻"]

    D["Service<br/>每0.2秒更新战斗数据"] -.-> B

    B --> E["选择技能"]
    B --> F["释放技能"]

    D --> G["Blackboard<br/>距离、攻击条件、目标"]

    style D fill:#357c59,color:#fff
    style G fill:#a87528,color:#fff
```

Service 可以附加在 Composite 或 Task 节点上，在对应行为活动期间按照配置执行。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-behavior-tree-node-reference-services?utm_source=chatgpt.com)

---

## 9.2 Service 常用属性

| 属性 | 中文说明 |
|---|---|
| Interval | 执行时间间隔 |
| Random Deviation | 随机时间偏差 |
| Call Tick on Search Start | 搜索进入时调用一次更新 |
| Restart Timer on Each Activation | 每次激活时重新设置计时器 |

例如设置：

```cpp
Interval = 0.2f;
RandomDeviation = 0.05f;
```

那么每次更新间隔通常在 0.15～0.25 秒之间。

### 为什么需要 Random Deviation？

假设场景中有 1000 个怪物。

它们同时生成，并且都每 0.2 秒执行一次距离检测。

如果更新时间高度一致，可能出现某些帧集中执行大量 AI 计算。

加入随机偏差后，可以将更新压力分散到不同帧，降低 CPU 峰值。

---

## 9.3 Service 的生命周期

| C++ 方法 | 作用 |
|---|---|
| `OnSearchStart()` | 行为树搜索进入时调用 |
| `OnBecomeRelevant()` | 服务开始生效 |
| `TickNode()` | 按间隔执行更新 |
| `OnCeaseRelevant()` | 服务不再生效 |

如果下面的 Decorator 在搜索期间就需要 Service 计算的数据，可以利用 `OnSearchStart` 完成必要的快速检查。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/AIModule/UBTService?utm_source=chatgpt.com)

---

## 9.4 C++ 实现一个计算目标距离的 Service

### 头文件

```cpp
#pragma once

#include "CoreMinimal.h"
#include "BehaviorTree/BTService.h"
#include "BTService_UpdateDistance.generated.h"

UCLASS()
class UBTService_UpdateDistance : public UBTService
{
    GENERATED_BODY()

public:

    UBTService_UpdateDistance();

protected:

    // 目标对象的黑板变量
    UPROPERTY(EditAnywhere, Category = "Blackboard")
    FBlackboardKeySelector TargetKey;

    // 距离对应的黑板变量
    UPROPERTY(EditAnywhere, Category = "Blackboard")
    FBlackboardKeySelector DistanceKey;

    virtual void TickNode(
        UBehaviorTreeComponent& OwnerComp,
        uint8* NodeMemory,
        float DeltaSeconds
    ) override;
};
```

### CPP 文件

```cpp
#include "BTService_UpdateDistance.h"
#include "AIController.h"
#include "BehaviorTree/BehaviorTreeComponent.h"
#include "BehaviorTree/BlackboardComponent.h"
#include "GameFramework/Pawn.h"

UBTService_UpdateDistance::UBTService_UpdateDistance()
{
    NodeName = TEXT("更新目标距离");

    // 每0.2秒更新一次
    Interval = 0.2f;

    // 增加随机偏差，避免大量AI同时更新
    RandomDeviation = 0.05f;

    // 启用Tick通知
    bNotifyTick = true;

    // 限制黑板变量类型
    TargetKey.AddObjectFilter(
        this,
        GET_MEMBER_NAME_CHECKED(
            UBTService_UpdateDistance,
            TargetKey
        ),
        AActor::StaticClass()
    );

    DistanceKey.AddFloatFilter(
        this,
        GET_MEMBER_NAME_CHECKED(
            UBTService_UpdateDistance,
            DistanceKey
        )
    );
}

void UBTService_UpdateDistance::TickNode(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory,
    float DeltaSeconds)
{
    Super::TickNode(OwnerComp, NodeMemory, DeltaSeconds);

    // 获取AI控制器
    AAIController* AI = OwnerComp.GetAIOwner();

    // 获取黑板组件
    UBlackboardComponent* BB =
        OwnerComp.GetBlackboardComponent();

    if (!AI || !BB || !AI->GetPawn())
    {
        return;
    }

    // 从黑板获取目标
    AActor* Target = Cast<AActor>(
        BB->GetValueAsObject(TargetKey.SelectedKeyName)
    );

    if (!IsValid(Target))
    {
        // 目标无效，防止继续使用旧距离
        BB->SetValueAsFloat(
            DistanceKey.SelectedKeyName,
            MAX_flt
        );

        return;
    }

    // 计算AI与目标之间的水平距离
    const float Distance = FVector::Dist2D(
        AI->GetPawn()->GetActorLocation(),
        Target->GetActorLocation()
    );

    // 更新黑板
    BB->SetValueAsFloat(
        DistanceKey.SelectedKeyName,
        Distance
    );
}
```

在行为树编辑器中，将 TargetKey 配置为 `TargetActor`，DistanceKey 配置为 `DistanceToTarget`。

这里使用二维距离，适用于主要在地面进行战斗的怪物。存在跳跃、飞行、上下楼层时，还需要额外检查高度和可达性。

---

## 9.5 Service 最常见的设计错误

假设你设计了以下逻辑。

```text
战斗分支
    Decorator：HasTarget == true

    Service：寻找玩家，并设置 HasTarget

    Task：攻击玩家
```

初始状态下 `HasTarget` 为 false。

此时行为树无法进入战斗分支，依赖该分支激活的 Service 也无法正常持续寻找玩家。

最终 AI 可能永远无法进入战斗。

正确做法之一是将目标搜索放在公共父节点上。

```mermaid
flowchart TD
    A["Selector 主节点"] --> B["战斗分支<br/>HasTarget = true"]
    A --> C["巡逻分支"]

    D["Service 寻找目标"] -.-> A
    D --> E["Blackboard<br/>HasTarget"]

    style D fill:#357c59,color:#fff
```

更适合视觉发现目标的方式，是让 AI Perception 通过感知事件直接更新黑板。

---

# 十、Task（任务节点）★★★★★

Task 是行为树真正执行具体行为的叶子节点。

## 10.1 UE5 常用内置 Task

| Task | 中文名称 | 用途 |
|---|---|---|
| Move To | 移动到目标 | 基于导航系统移动 |
| Move Directly Toward | 直接向目标移动 | 不进行常规导航寻路 |
| Wait | 等待 | 等待指定时间 |
| Rotate to Face BB Entry | 面向黑板目标 | 控制 AI 朝向 |
| Play Animation | 播放动画 | 执行简单动画 |
| Play Sound | 播放音效 | 播放声音 |
| Run Behavior | 运行子行为树 | 复用行为树 |
| Run Behavior Dynamic | 动态运行子树 | 动态切换行为逻辑 |
| Run EQS Query | 执行环境查询 | 查找合适的位置或对象 |
| Finish With Result | 指定结果结束 | 强制返回指定结果 |

商业项目中还会创建大量自定义 Task。

例如：

```cpp
UBTTask_SelectSkill          // 选择技能
UBTTask_ActivateAbility      // 激活GAS技能
UBTTask_Dodge                // 闪避
UBTTask_Block                // 格挡
UBTTask_ReturnHome           // 返回出生点
UBTTask_FindAttackPosition   // 查找攻击位置
UBTTask_EnterBossPhase       // 切换Boss阶段
```

---

## 10.2 Task 的生命周期

```mermaid
flowchart TD
    A["ExecuteTask<br/>开始执行"] --> B{"返回结果"}

    B -->|"Succeeded"| C["任务成功"]
    B -->|"Failed"| D["任务失败"]
    B -->|"InProgress"| E["持续执行"]

    E --> F{"发生什么事件"}

    F -->|"正常完成"| G["FinishLatentTask"]
    F -->|"被高优先级行为打断"| H["AbortTask"]

    G --> C
    G --> D

    H -->|"立即清理完成"| I["Aborted"]
    H -->|"需要异步清理"| J["FinishLatentAbort"]
    J --> I

    style E fill:#a87528,color:#fff
    style C fill:#357c59,color:#fff
    style D fill:#b44b4b,color:#fff
```

### 核心方法

| 函数 | 作用 |
|---|---|
| `ExecuteTask()` | 任务开始执行 |
| `TickTask()` | 持续更新任务 |
| `AbortTask()` | 任务被中断 |
| `OnTaskFinished()` | 任务结束通知 |
| `FinishLatentTask()` | 主动结束异步任务 |
| `FinishLatentAbort()` | 完成异步中断 |

如果 `ExecuteTask()` 返回 `InProgress`，就需要在后续完成时通知行为树。

如果 `AbortTask()` 返回 `InProgress`，也需要在异步清理完成后调用 `FinishLatentAbort()`。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/AIModule/UBTTaskNode?utm_source=chatgpt.com)

---

## 10.3 同步任务和异步任务的区别

### 同步任务

例如修改怪物移动速度。

```cpp
EBTNodeResult::Type UBTTask_SetSpeed::ExecuteTask(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory)
{
    AAIController* AI = OwnerComp.GetAIOwner();

    if (!AI)
    {
        return EBTNodeResult::Failed;
    }

    ACharacter* Character =
        Cast<ACharacter>(AI->GetPawn());

    if (!Character)
    {
        return EBTNodeResult::Failed;
    }

    // 修改角色最大移动速度
    Character->GetCharacterMovement()->MaxWalkSpeed = 600.f;

    // 操作已经完成，直接返回成功
    return EBTNodeResult::Succeeded;
}
```

修改速度可以在一次函数调用内完成。

### 异步任务

例如释放一个持续 2 秒的攻击技能。

```cpp
// 原理示意
EBTNodeResult::Type UBTTask_Attack::ExecuteTask(...)
{
    // 开始释放技能
    StartAttack();

    // 技能尚未执行完毕
    return EBTNodeResult::InProgress;
}
```

技能结束后：

```cpp
void UBTTask_Attack::OnAttackFinished(...)
{
    // 通知行为树，当前任务结束
    FinishLatentTask(
        OwnerComp,
        EBTNodeResult::Succeeded
    );
}
```

如果开始播放攻击动画后就直接返回成功，行为树可能立刻执行下一个任务。

这样就容易出现：

- 技能还没有放完，AI 又开始移动。
- 同一个技能连续重复释放。
- 动画被其他行为覆盖。
- 攻击后摇没有正确执行。

---

## 10.4 蓝图 Task 如何实现

创建一个继承自 `BTTask_BlueprintBase` 的蓝图。

主要使用以下事件。

| 蓝图事件或方法 | 作用 |
|---|---|
| Receive Execute AI | 开始执行 |
| Receive Tick AI | 持续更新 |
| Receive Abort AI | 任务被中断 |
| Finish Execute | 结束任务 |
| Finish Abort | 完成中断 |
| Is Task Executing | 判断任务是否还在运行 |
| Is Task Aborting | 判断是否处于中断阶段 |

例如攻击任务。

```mermaid
flowchart TD
    A["Receive Execute AI"] --> B{"目标有效？"}
    B -->|"否"| C["Finish Execute · False"]
    B -->|"是"| D["绑定技能结束事件"]
    D --> E{"技能激活成功？"}
    E -->|"否"| F["解绑事件"]
    F --> C
    E -->|"是"| G["等待技能结束回调"]
    G --> H["解绑事件"]
    H --> I["Finish Execute · True"]

    J["Receive Abort AI"] --> K["解绑回调、取消对应技能"]
    K --> L["Finish Abort"]
```

蓝图 Task 被中断时，引擎会清理与该实例相关的潜在操作，但是外部事件委托等仍然需要开发者自己管理。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/AIModule/UBTTask_BlueprintBase?utm_source=chatgpt.com)

---

# 十一、行为树的底层执行原理★★★★★

这一部分是中高级 UE5 客户端面试的重点。

## 11.1 行为树是否每帧从根节点重新遍历？

**UE5 行为树采用事件驱动的执行机制，通常不会每帧从 Root 开始完整遍历整棵树。**

部分传统行为树实现会采用类似以下方式。

```cpp
void Tick(float DeltaTime)
{
    // 每一帧都重新评估行为树
    Root->Evaluate();
}
```

假设有 1000 个怪物，每棵行为树有 100 个节点，每秒 60 帧。

如果每帧都完整检查所有节点，理论上每秒可能产生：

\[
1000 \times 100 \times 60
= 6\,000\,000
\]

次节点检查。

实际执行数量会受到短路和分支选择影响。

UE5 采用事件驱动机制，尽量避免重复进行无意义的判断。

### 常见重新决策的触发来源

- 当前 Task 执行结束。
- Blackboard 中被观察的变量发生变化。
- Decorator 主动请求重新评估。
- 当前行为被中断。
- 行为树启动、重新启动或切换子树。

不过，行为树组件本身仍然存在 Tick，活动的 Service、启用 Tick 的 Task、部分 Decorator 也可能持续更新。

**事件驱动不等于完全没有 Tick。**

---

## 11.2 行为树的执行过程

假设怪物正在执行巡逻任务。

```mermaid
flowchart TD
    A["启动行为树"] --> B["搜索可执行节点"]
    B --> C["检查Decorator条件"]
    C --> D["选择巡逻任务"]
    D --> E["ExecuteTask"]
    E --> F["返回 InProgress"]

    F --> G{"等待相关事件"}

    G -->|"巡逻结束"| H["OnTaskFinished"]
    G -->|"发现玩家"| I["黑板通知观察者"]

    H --> B
    I --> J["请求重新决策"]
    J --> K["必要时中断旧任务"]
    K --> B

    style F fill:#a87528,color:#fff
    style I fill:#357c59,color:#fff
```

在巡逻任务运行期间，行为树会保留运行信息。

除非发生了相关事件，否则没有必要每帧重新从根节点判断死亡、受击、战斗、巡逻等所有分支。

---

## 11.3 行为树核心源码类

```mermaid
flowchart TD
    A["UObject"] --> B["UBTNode"]
    B --> C["UBTCompositeNode"]
    B --> D["UBTTaskNode"]
    B --> E["UBTAuxiliaryNode"]

    C --> F["UBTComposite_Selector"]
    C --> G["UBTComposite_Sequence"]
    C --> H["UBTComposite_SimpleParallel"]

    E --> I["UBTDecorator"]
    E --> J["UBTService"]

    D --> K["UBTTask_MoveTo"]
    D --> L["UBTTask_Wait"]
    D --> M["自定义攻击任务"]

    style B fill:#3569a8,color:#fff
    style E fill:#357c59,color:#fff
```

其中：

| 核心类 | 职责 |
|---|---|
| `UBTNode` | 所有行为树节点的基类 |
| `UBTCompositeNode` | 管理子节点执行顺序 |
| `UBTTaskNode` | 执行实际任务 |
| `UBTAuxiliaryNode` | 辅助节点基类 |
| `UBTDecorator` | 条件判断与执行控制 |
| `UBTService` | 周期性更新 |
| `UBehaviorTreeComponent` | 管理整个执行过程 |
| `UBehaviorTreeManager` | 管理行为树模板等共享数据 |

---

## 11.4 行为树启动源码调用链

通常由 AIController 在控制角色后启动行为树。

```cpp
void AEnemyAIController::OnPossess(APawn* InPawn)
{
    Super::OnPossess(InPawn);

    if (BehaviorTreeAsset)
    {
        // 启动行为树
        RunBehaviorTree(BehaviorTreeAsset);
    }
}
```

简化后的关键调用关系如下，实际内部调用顺序可能因 UE5 小版本和初始化状态发生变化。

```mermaid
flowchart TD
    A["AAIController::OnPossess"] --> B["RunBehaviorTree"]
    B --> C["UseBlackboard<br/>初始化黑板"]
    C --> D["创建或复用 BehaviorTreeComponent"]
    D --> E["StartTree"]
    E --> F["初始化行为树实例"]
    F --> G["RequestExecution"]
    G --> H["ProcessExecutionRequest"]
    H --> I["FindChildToExecute"]
    I --> J["ExecuteTask"]

    style H fill:#3569a8,color:#fff
    style J fill:#357c59,color:#fff
```

这里最值得深入理解的是 `UBehaviorTreeComponent`。

它负责：

- 当前行为树运行状态。
- 当前激活的任务。
- 节点内存。
- 活动的辅助节点。
- 行为树实例栈。
- 重新搜索请求。
- 任务中断与切换。

官方 API 中可以查看 `RequestExecution`、`ProcessExecutionRequest`、`OnTaskFinished` 等相关方法。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/AIModule/UBehaviorTreeComponent?utm_source=chatgpt.com)

---

## 11.5 Blackboard 变化如何触发行为树中断

假设当前行为树正在执行巡逻。

AI Perception 突然发现玩家。

```cpp
Blackboard->SetValueAsObject(
    TEXT("TargetActor"),
    Player
);
```

内部关键过程可以简化为：

```mermaid
flowchart TD
    A["SetValueAsObject"] --> B["写入黑板数据"]
    B --> C{"值是否变化"}
    C -->|"没有变化"| D["通常无需通知"]
    C -->|"发生变化"| E["NotifyObservers"]

    E --> F["OnBlackboardKeyValueChange"]
    F --> G["Decorator 重新评估"]
    G --> H{"是否需要改变执行流程"}

    H -->|"否"| I["继续当前任务"]
    H -->|"是"| J["RequestExecution"]

    J --> K["处理搜索和旧任务中断"]
    K --> L["执行新的任务"]

    style E fill:#a87528,color:#fff
    style J fill:#3569a8,color:#fff
    style L fill:#357c59,color:#fff
```

核心涉及观察者模式（Observer Pattern）。

黑板组件提供的相关接口包括：

```cpp
RegisterObserver();      // 注册观察者

NotifyObservers();       // 通知观察者

UnregisterObserver();    // 移除观察者

UnregisterObserversFrom(); // 移除指定对象的观察者
```

Blackboard Decorator 会通过类似 `OnBlackboardKeyValueChange()` 的回调响应变量变化。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/AIModule/UBlackboardComponent?utm_source=chatgpt.com)

### 观察者模式原理伪代码

```cpp
void Blackboard::SetValue(KeyID Key, Value NewValue)
{
    // 数据没有改变，无需重复通知
    if (OldValue == NewValue)
    {
        return;
    }

    // 更新数据
    StoreValue(Key, NewValue);

    // 通知观察该Key的对象
    NotifyObservers(Key);
}
```

```cpp
void BlackboardDecorator::OnValueChanged()
{
    // 根据新的黑板数据重新评估条件
    bool bCondition = EvaluateCondition();

    // 结合中断模式以及当前分支状态
    if (ShouldUpdateExecution(bCondition))
    {
        // 请求行为树重新决策
        BehaviorTree->RequestExecution(this);
    }
}
```

需要注意，`RequestExecution()` 表示提交执行请求，不能简单理解为写入黑板的这一行代码会同步完成整个行为切换。

如果旧任务需要异步中断，新的任务还可能需要等待清理完成。

---

# 十二、NodeMemory（节点内存机制）★★★★★

这是 UE5 行为树 C++ 开发中非常重要的底层知识。

## 12.1 每个怪物都有独立的行为树节点对象吗？

**默认情况下，使用同一棵行为树的多个 AI 会共享许多原生 C++ 节点模板对象。**

每个 AI 独立维护自己的行为树运行信息。

例如有 1000 个怪物，使用同一棵行为树。

```mermaid
flowchart TD
    A["共享行为树节点模板<br/>BTTask_Attack"] --> B["怪物A<br/>BehaviorTreeComponent"]
    A --> C["怪物B<br/>BehaviorTreeComponent"]
    A --> D["怪物C<br/>BehaviorTreeComponent"]

    B --> E["NodeMemory A<br/>剩余时间 0.5秒"]
    C --> F["NodeMemory B<br/>剩余时间 1.2秒"]
    D --> G["NodeMemory C<br/>剩余时间 0.2秒"]

    style A fill:#3569a8,color:#fff
    style E fill:#357c59,color:#fff
    style F fill:#357c59,color:#fff
    style G fill:#357c59,color:#fff
```

这样可以减少 UObject 数量和内存消耗。

但是也带来了一个非常重要的问题。

---

## 12.2 错误写法

```cpp
class UBTTask_Attack : public UBTTaskNode
{
    GENERATED_BODY()

private:

    // 错误：默认非实例化节点中保存AI运行状态
    float RemainingTime;

    // 错误：不同AI可能相互覆盖目标
    AActor* CurrentTarget;
};
```

假设怪物 A 开始执行攻击。

```cpp
RemainingTime = 2.f;
CurrentTarget = PlayerA;
```

随后怪物 B 也开始执行攻击。

```cpp
RemainingTime = 5.f;
CurrentTarget = PlayerB;
```

如果它们使用相同的节点模板，那么怪物 B 就会覆盖怪物 A 的运行数据。

最终可能出现：

- 怪物 A 攻击错误目标。
- 技能计时器相互干扰。
- 多个怪物的行为异常同步。
- 只生成一个怪物时正常，生成多个怪物时出现 Bug。

Epic 官方明确指出，默认非实例化 Task 不能通过修改节点对象成员来保存每个 AI 的独立运行状态。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/AIModule/UBTTaskNode?utm_source=chatgpt.com)

---

## 12.3 解决方案一：NodeMemory

NodeMemory 是分配给行为树运行实例的节点专属内存。

适合存储：

- 剩余时间。
- 当前执行阶段。
- 请求 ID。
- 执行计数。
- 其他简单运行时数据。

下面实现一个自定义等待任务。

### 定义节点内存结构

```cpp
struct FWaitTaskMemory
{
    // 当前AI自己的剩余等待时间
    float RemainingTime;
};
```

### 创建 Task

```cpp
UCLASS()
class UBTTask_CustomWait : public UBTTaskNode
{
    GENERATED_BODY()

public:

    UBTTask_CustomWait();

    virtual uint16 GetInstanceMemorySize() const override;

    virtual EBTNodeResult::Type ExecuteTask(
        UBehaviorTreeComponent& OwnerComp,
        uint8* NodeMemory
    ) override;

    virtual void TickTask(
        UBehaviorTreeComponent& OwnerComp,
        uint8* NodeMemory,
        float DeltaSeconds
    ) override;

protected:

    // 配置数据可以由节点模板共享
    UPROPERTY(EditAnywhere, Category = "Wait")
    float WaitTime = 2.f;
};
```

### 实现任务

```cpp
UBTTask_CustomWait::UBTTask_CustomWait()
{
    NodeName = TEXT("自定义等待");

    // 开启任务Tick
    bNotifyTick = true;
}

uint16 UBTTask_CustomWait::GetInstanceMemorySize() const
{
    // 告诉行为树需要分配多少运行内存
    return sizeof(FWaitTaskMemory);
}

EBTNodeResult::Type UBTTask_CustomWait::ExecuteTask(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory)
{
    // 获取当前AI对应的节点内存
    FWaitTaskMemory* Memory =
        reinterpret_cast<FWaitTaskMemory*>(NodeMemory);

    // 初始化本次执行的等待时间
    Memory->RemainingTime = WaitTime;

    if (Memory->RemainingTime <= 0.f)
    {
        return EBTNodeResult::Succeeded;
    }

    // 等待结束后再通知行为树
    return EBTNodeResult::InProgress;
}

void UBTTask_CustomWait::TickTask(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory,
    float DeltaSeconds)
{
    FWaitTaskMemory* Memory =
        reinterpret_cast<FWaitTaskMemory*>(NodeMemory);

    // 更新当前AI自己的计时器
    Memory->RemainingTime -= DeltaSeconds;

    if (Memory->RemainingTime <= 0.f)
    {
        // 通知行为树任务执行成功
        FinishLatentTask(
            OwnerComp,
            EBTNodeResult::Succeeded
        );
    }
}
```

这样，即使多个 AI 共享同一个 Task 节点模板，每个 AI 的等待时间也相互独立。

对于包含复杂构造和析构逻辑的结构体，还需要使用相应的内存初始化和清理机制，不能简单地将原始字节内存当作已经完成构造的复杂对象。

---

## 12.4 解决方案二：开启节点实例化

```cpp
UBTTask_Attack::UBTTask_Attack()
{
    // 为每个AI创建独立的节点实例
    bCreateNodeInstance = true;
}
```

开启后，就可以在节点实例中保存当前 AI 自己的运行信息。

```cpp
// 当前使用的技能
FGameplayAbilitySpecHandle SkillHandle;

// 当前攻击目标
TWeakObjectPtr<AActor> CurrentTarget;

// 当前任务所属的行为树组件
TWeakObjectPtr<UBehaviorTreeComponent> OwnerComponent;
```

适合：

- 需要绑定复杂委托的任务。
- 需要管理异步回调的任务。
- GAS 技能释放任务。
- 复杂的动画控制任务。

代价是更多的 UObject 实例以及相关的内存管理开销。

UE5 中 `UBTTask_BlueprintBase` 等节点就使用了实例化机制。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-tree-node-reference-in-unreal-engine?utm_source=chatgpt.com)

---

## 12.5 三种数据存储方式对比

| 对比项 | Blackboard | NodeMemory | 节点实例化 |
|---|---|---|---|
| 数据范围 | 当前 AI 的多个节点 | 当前节点运行数据 | 当前节点对象 |
| 跨节点访问 | 方便 | 不方便 | 不建议 |
| 内存开销 | 较低 | 通常最低 | 较高 |
| 复杂委托管理 | 不适合 | 较复杂 | 方便 |
| 蓝图使用 | 方便 | 不方便 | 方便 |
| 典型用途 | 当前目标、战斗阶段 | 计时器、请求 ID | 技能、复杂异步任务 |

推荐原则：

- 多个节点需要共享的数据，放 Blackboard。
- 节点内部的简单临时状态，放 NodeMemory。
- 复杂的异步对象和委托状态，可以使用实例化节点。
- 生命值、技能冷却等权威战斗数据，由战斗系统或 GAS 持有。

---

# 十三、Move To（移动任务）底层原理

Move To 是行为树最常使用的任务之一。

## 13.1 Move To 的整体执行流程

```mermaid
flowchart TD
    A["UBTTask_MoveTo"] --> B["读取黑板目标"]
    B --> C["构建 FAIMoveRequest"]
    C --> D["UAITask_MoveTo / AIController"]
    D --> E["导航系统寻路"]
    E --> F["生成 NavigationPath"]
    F --> G["PathFollowingComponent"]
    G --> H["CharacterMovementComponent"]
    H --> I["角色移动与碰撞处理"]

    I --> J{"是否到达目标"}
    J -->|"继续移动"| G
    J -->|"到达或失败"| K["通知行为树任务结束"]

    style A fill:#3569a8,color:#fff
    style G fill:#a87528,color:#fff
    style H fill:#357c59,color:#fff
```

这里涉及几个关键模块。

| 模块 | 职责 |
|---|---|
| Move To | 发起移动请求并等待结果 |
| Navigation System | 计算导航路径 |
| NavMesh | 描述可行走区域 |
| PathFollowingComponent | 跟随路径、检查是否到达 |
| CharacterMovementComponent | 实际进行速度计算、位移和碰撞处理 |

---

## 13.2 Move To 常用参数

| 参数 | 中文解释 |
|---|---|
| Blackboard Key | 移动目标，可以是 Actor 或 Vector |
| Acceptable Radius | 允许的到达距离 |
| Allow Partial Path | 是否允许使用部分路径 |
| Allow Strafe | 是否允许侧向移动 |
| Track Moving Goal | 是否持续跟踪移动目标 |
| Observe Blackboard Value | 黑板目标变化时是否更新移动请求 |
| Reach Test Includes Agent Radius | 到达检测是否包含 AI 自身半径 |
| Reach Test Includes Goal Radius | 到达检测是否包含目标半径 |
| Project Goal Location | 是否将目标位置投影到导航数据上 |

这些参数会直接影响追击效果和停止距离。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/AIModule/UBTTask_MoveTo?utm_source=chatgpt.com)

---

## 13.3 为什么怪物还没有贴近玩家就停止移动？

假设：

- Acceptable Radius = 100cm。
- 怪物胶囊体半径 = 50cm。
- 玩家胶囊体半径 = 40cm。
- 同时启用了两种半径计算。

在简化的水平距离模型下，到达判断阈值可能为：

\[
100 + 50 + 40 = 190cm
\]

也就是说，两个角色的中心距离还有约 190cm 时，Move To 就可能返回成功。

如果攻击判断要求：

```cpp
DistanceToTarget <= 150.f
```

就可能出现：

1. Move To 判断已经到达。
2. 攻击判断距离不够。
3. 再次执行 Move To。
4. Move To 又立即成功。
5. 怪物原地不动或者行为反复切换。

因此需要统一：

- 导航停止距离。
- 技能释放距离。
- 碰撞体半径。
- 实际攻击判定范围。

在动作游戏中，这类问题非常常见。

---

# 十四、AI Perception（AI 感知系统）与行为树结合

AI Perception 负责获取周围环境信息。

## 14.1 常用感知类型

| 感知类型 | 中文名称 | 用途 |
|---|---|---|
| AISense_Sight | 视觉 | 发现视野中的玩家 |
| AISense_Hearing | 听觉 | 听到脚步、枪声 |
| AISense_Damage | 伤害感知 | 感知攻击来源 |
| AISense_Team | 团队感知 | 接收队友相关信息 |

视觉感知中常用的参数。

| 参数 | 作用 |
|---|---|
| Sight Radius | 发现目标的距离 |
| Lose Sight Radius | 已发现目标后允许保持视觉感知的距离 |
| Peripheral Vision Angle | 周边视野半角 |
| Max Age | 感知刺激的最大有效时间 |
| Detection By Affiliation | 按敌对、友好、中立关系筛选目标 |

---

## 14.2 感知到玩家后更新黑板

AIController 中可以监听：

```cpp
OnTargetPerceptionUpdated
```

该事件会提供目标对象以及 `FAIStimulus` 感知刺激数据。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/ai-perception-in-unreal-engine?utm_source=chatgpt.com)

示例：

```cpp
void AEnemyAIController::OnTargetUpdated(
    AActor* Actor,
    FAIStimulus Stimulus)
{
    UBlackboardComponent* BB = GetBlackboardComponent();

    if (!BB || !IsValid(Actor))
    {
        return;
    }

    // 此处假设已经完成敌我过滤，
    // 并且当前回调只处理视觉感知

    if (Stimulus.WasSuccessfullySensed())
    {
        // 成功发现目标
        BB->SetValueAsObject(
            TEXT("TargetActor"),
            Actor
        );

        BB->SetValueAsBool(
            TEXT("HasLineOfSight"),
            true
        );

        // 记录最后发现的目标位置
        BB->SetValueAsVector(
            TEXT("LastKnownLocation"),
            Stimulus.StimulusLocation
        );
    }
    else
    {
        // 仅处理当前锁定目标的视野丢失
        if (BB->GetValueAsObject(TEXT("TargetActor")) == Actor)
        {
            BB->SetValueAsBool(
                TEXT("HasLineOfSight"),
                false
            );
        }
    }
}
```

如果同时启用了视觉、听觉等多种感官，需要根据感知类型分别处理。

多人目标场景还需要加入目标筛选或者仇恨系统，避免最后一个感知事件随意覆盖当前攻击目标。

---

## 14.3 丢失视野后应该怎么办？

对于动作游戏，一般不会在丢失视野的瞬间直接忘记玩家。

可以设计为：

```mermaid
flowchart TD
    A["发现玩家"] --> B["战斗和追击"]
    B --> C{"是否丢失视野"}
    C -->|"否"| B
    C -->|"是"| D["前往最后已知位置"]
    D --> E["搜索玩家"]
    E --> F{"重新发现玩家？"}
    F -->|"是"| B
    F -->|"超过搜索时间"| G["清除攻击目标"]
    G --> H["返回巡逻"]

    style B fill:#b44b4b,color:#fff
    style D fill:#a87528,color:#fff
    style H fill:#357c59,color:#fff
```

例如：

- 丢失视野后，保留目标记忆 5 秒。
- 移动到最后一次看到玩家的位置。
- 到达后搜索 3 秒。
- 没有重新发现玩家，则退出战斗。

这些时间属于游戏设计参数。

---

# 十五、如何实现一个完整的 UE5 行为树

下面创建一个最基础的巡逻、追击、攻击 AI。

## 15.1 创建资源

在内容浏览器中创建以下资源。

| 资源名称 | 类型 |
|---|---|
| BP_EnemyCharacter | Character |
| BP_EnemyAIController | AIController |
| BB_Enemy | Blackboard |
| BT_Enemy | Behavior Tree |
| BTT_Attack | BTTask_BlueprintBase |
| BTT_FindPatrolPoint | BTTask_BlueprintBase |
| BTS_UpdateCombatData | BTService_BlueprintBase |

在 C++ 项目中，需要根据使用的功能在 `Build.cs` 添加相应模块。

```cpp
PublicDependencyModuleNames.AddRange(
    new string[]
    {
        "Core",
        "CoreUObject",
        "Engine",

        // AI控制器、行为树、黑板、感知
        "AIModule",

        // 导航系统
        "NavigationSystem",

        // GameplayTask相关功能
        "GameplayTasks"
    }
);
```

---

## 15.2 配置 Character

在 `BP_EnemyCharacter` 中设置：

| 属性 | 设置 |
|---|---|
| AI Controller Class | BP_EnemyAIController |
| Auto Possess AI | Placed in World or Spawned |

在场景中放置 `NavMeshBoundsVolume`，覆盖怪物需要移动的区域。

按下 `P` 键可以检查导航网格覆盖情况。

在 AIController 的 `Event On Possess` 中调用 `Run Behavior Tree`，传入 `BT_Enemy`。这也是 UE 官方快速入门采用的初始化方式。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/behavior-tree-in-unreal-engine-quick-start-guide?utm_source=chatgpt.com)

---

## 15.3 配置黑板

| Key | 类型 |
|---|---|
| TargetActor | Object，Base Class 为 Actor |
| PatrolLocation | Vector |
| DistanceToTarget | Float |
| CanAttack | Bool |
| IsStunned | Bool |

## 15.4 配置行为树

```mermaid
flowchart TD
    R["Root"] --> S["Selector 主决策"]

    S --> A["硬直处理<br/>IsStunned = true"]
    S --> B["Selector 战斗<br/>TargetActor Is Set"]
    S --> C["Sequence 巡逻"]

    B --> D["Sequence 攻击<br/>CanAttack = true"]
    B --> E["Sequence 接近或调整位置"]

    D --> D1["面向目标"]
    D --> D2["释放攻击技能"]

    E --> E1["Move To 目标"]
    E --> E2["短暂等待"]

    C --> C1["寻找巡逻点"]
    C --> C2["Move To 巡逻点"]
    C --> C3["Wait"]

    F["Service<br/>更新距离和攻击条件"] -.-> B

    style S fill:#3569a8,color:#fff
    style B fill:#3569a8,color:#fff
    style C fill:#3569a8,color:#fff
    style F fill:#357c59,color:#fff
    style A fill:#b44b4b,color:#fff
```

### 推荐的 Decorator 设置

| 分支 | 条件 | Observer Aborts |
|---|---|---|
| 硬直 | IsStunned 为 true | Both |
| 战斗 | TargetActor 有效 | Both |
| 攻击 | CanAttack 为 true | Lower Priority |
| 接近或调整位置 | 根据移动需求 | 按设计设置 |
| 巡逻 | 默认兜底 | 无 |

攻击分支使用 `Lower Priority` 的原因是：

当 Boss 进入攻击范围时，可以中断接近行为。

攻击开始后，即使玩家稍微离开攻击范围，也允许 Boss 完成本次挥刀。

如果出现硬直，则由更高层的硬直分支负责打断。

如果任务开始时技能进入冷却，`CanAttack` 也不会因为立即变为 false 而使攻击任务自己中断。

这是动作游戏行为树中一个很重要的设计细节。

---

# 十六、行为树与 GAS 技能系统结合★★★★★

以你之前学习的 UE5 GAS 为背景，行为树和 GAS 在动作游戏中通常承担不同职责。

## 16.1 模块职责划分

| 模块 | 主要负责 |
|---|---|
| Behavior Tree | 什么时候攻击、选择什么行为 |
| AIController | 目标管理、控制角色 |
| Blackboard | 保存决策所需要的信息 |
| GAS | 技能激活、冷却、消耗、技能取消 |
| GameplayAbility | 技能具体执行逻辑 |
| AnimMontage | 攻击动作表现 |
| AnimNotify | 动画关键事件 |
| GameplayEffect | 伤害、Buff、Debuff |
| GameplayTag | 战斗状态和技能限制 |

例如 Boss 决定释放冲刺斩。

```mermaid
flowchart TD
    A["行为树"] --> B["选择冲刺斩"]
    B --> C["BTTask_ActivateAbility"]
    C --> D["AbilitySystemComponent"]
    D --> E{"能否激活技能"}
    E -->|"失败"| F["Task Failed"]
    E -->|"成功"| G["GameplayAbility"]
    G --> H["播放Montage"]
    G --> I["Root Motion / Motion Warping"]
    G --> J["攻击判定"]
    J --> K["GameplayEffect 伤害"]
    G --> L["技能结束"]
    L --> M["FinishLatentTask"]

    style A fill:#3569a8,color:#fff
    style G fill:#357c59,color:#fff
    style M fill:#a87528,color:#fff
```

行为树只需要知道技能能否启动、何时结束、是否被取消，以及这些结果对下一步决策有什么影响。

具体的攻击帧、伤害倍率、位移曲线和连招窗口交给技能系统管理。

---

## 16.2 GAS 攻击任务设计

下面是项目级的逻辑示意，省略具体战斗组件接口和委托实现。

```cpp
EBTNodeResult::Type UBTTask_ActivateSkill::ExecuteTask(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory)
{
    // 1. 获取AI控制的角色
    ACharacter* Character = GetAICharacter(OwnerComp);

    if (!Character)
    {
        return EBTNodeResult::Failed;
    }

    // 2. 获取技能系统
    UAbilitySystemComponent* ASC = GetASC(Character);

    if (!ASC)
    {
        return EBTNodeResult::Failed;
    }

    // 3. 获取行为树选择的技能
    FGameplayAbilitySpecHandle Handle =
        GetSelectedAbilityHandle(OwnerComp);

    // 4. 监听对应技能的结束事件
    BindAbilityEndEvent(ASC, Handle);

    // 5. 尝试激活技能
    if (!ASC->TryActivateAbility(Handle))
    {
        UnbindAbilityEndEvent();

        return EBTNodeResult::Failed;
    }

    // 6. 等待技能结束
    return EBTNodeResult::InProgress;
}
```

技能执行完成时：

```cpp
void UBTTask_ActivateSkill::OnSkillEnded(
    bool bWasCancelled)
{
    // 解绑技能结束回调
    UnbindAbilityEndEvent();

    // 仅当当前任务仍处于正常执行状态时完成
    if (IsCurrentExecutionActive())
    {
        FinishLatentTask(
            GetCurrentOwnerComp(),

            bWasCancelled
                ? EBTNodeResult::Failed
                : EBTNodeResult::Succeeded
        );
    }
}
```

中断时：

```cpp
EBTNodeResult::Type UBTTask_ActivateSkill::AbortTask(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory)
{
    // 先解绑，避免取消技能时重复收到结束通知
    UnbindAbilityEndEvent();

    // 按战斗规则取消当前任务启动的技能
    CancelCurrentSkillIfAllowed();

    // 假设这里已经完成全部必要的清理
    return EBTNodeResult::Aborted;
}
```

正式项目还要处理：

- 技能激活后同步结束的情况。
- 上一次技能的延迟回调。
- 同一个技能连续多次激活的识别。
- 技能是否允许被取消。
- 任务中断后技能仍然在运行的情况。
- 异步取消完成后才能切换行为的情况。

因此复杂 GAS Task 通常会使用实例化节点或独立的任务执行上下文。

---

# 十七、鸣潮类动作游戏的 Boss AI 如何设计

以下是适用于此类动作游戏的一种架构设计示例，不代表《鸣潮》实际项目的内部实现。

## 17.1 Boss 行为树整体结构

```mermaid
flowchart TD
    R["Root"] --> S["Selector 总决策"]

    S --> A["死亡处理"]
    S --> B["破防 / 强制受击"]
    S --> C["阶段转换"]
    S --> D["Selector 战斗决策"]
    S --> E["脱战 / 待机"]

    D --> F["紧急防御"]
    D --> G["特殊技能"]
    D --> H["常规技能选择"]
    D --> I["战术移动"]

    F --> F1["闪避 / 格挡 / 弹反"]
    G --> G1["大招 / 阶段技能"]
    H --> H1["近战 / 突进 / 远程"]
    I --> I1["绕圈 / 后退 / 接近"]

    style S fill:#3569a8,color:#fff
    style D fill:#3569a8,color:#fff
    style A fill:#b44b4b,color:#fff
    style B fill:#b44b4b,color:#fff
    style C fill:#a87528,color:#fff
    style H fill:#357c59,color:#fff
```

### 行为优先级示例

| 优先级 | 行为 | 设计目标 |
|---|---|---|
| 最高 | 死亡 | 终止正常行动 |
| 1 | 破防、强制控制 | 打断可被打断的技能 |
| 2 | 阶段转换 | 切换战斗策略 |
| 3 | 紧急防御 | 应对玩家攻击 |
| 4 | 特殊技能 | 执行重要战斗机制 |
| 5 | 常规攻击 | 维持战斗循环 |
| 6 | 战术移动 | 调整距离和位置 |
| 最低 | 待机、脱战 | 恢复初始状态 |

对于不可打断的转阶段动画、霸体攻击等，需要由战斗规则进一步决定哪些高优先级事件能够生效。

---

## 17.2 如何避免 Boss 永远释放第一个技能？

假设直接使用 Selector。

```text
Selector
    ├── 技能A
    ├── 技能B
    ├── 技能C
    └── 技能D
```

如果技能 A 始终满足执行条件，那么 Selector 每次都会优先选择技能 A。

后面三个技能可能永远无法执行。

实际项目中可以使用**技能评分系统（Utility AI，效用决策）**配合行为树。

### 第一步：筛选可用技能

```cpp
// 判断技能能否参加本轮选择
bool IsSkillAvailable(const FSkillData& Skill)
{
    return IsCooldownReady(Skill)
        && IsInSkillRange(Skill)
        && IsPhaseAllowed(Skill)
        && HasEnoughResource(Skill)
        && IsTargetValid();
}
```

### 第二步：计算技能评分

假设技能评分公式为：

\[
Score =
BaseWeight
\times DistanceFactor
\times PhaseFactor
\times RepeatFactor
\times TargetFactor
\]

| 参数 | 中文含义 |
|---|---|
| BaseWeight | 技能基础权重 |
| DistanceFactor | 距离适配程度 |
| PhaseFactor | 当前阶段加成 |
| RepeatFactor | 重复释放惩罚 |
| TargetFactor | 对当前目标状态的适配程度 |

例如：

| 技能 | 基础权重 | 距离系数 | 重复惩罚 | 最终评分 |
|---|---:|---:|---:|---:|
| 普通三连击 | 100 | 1.0 | 0.3 | 30 |
| 横扫 | 80 | 1.2 | 1.0 | 96 |
| 突进斩 | 90 | 0.2 | 1.0 | 18 |
| 跳跃重击 | 70 | 0.8 | 1.0 | 56 |

假设其余系数均为 1。

此时可以选择评分最高的横扫，也可以根据最终评分进行权重随机。

```cpp
// 简化的技能评分示例
float CalculateSkillScore(const FSkillData& Skill)
{
    float Score = Skill.BaseWeight;

    // 当前距离是否适合该技能
    Score *= GetDistanceFactor(Skill);

    // 当前Boss阶段的技能偏好
    Score *= GetPhaseFactor(Skill);

    // 降低连续释放同一技能的概率
    Score *= GetRepeatFactor(Skill);

    // 根据目标状态进行调整
    Score *= GetTargetFactor(Skill);

    return Score;
}
```

这样可以让 AI 同时具有合理性和一定的不可预测性。

---

## 17.3 如何防止 Boss 在追击和攻击之间反复切换？

假设攻击范围为 200cm。

```cpp
bCanAttack = Distance <= 200.f;
```

玩家在攻击范围边缘移动。

| 时间 | 距离 | AI 行为 |
|---|---:|---|
| 0.0 秒 | 201 | 追击 |
| 0.1 秒 | 199 | 攻击 |
| 0.2 秒 | 202 | 追击 |
| 0.3 秒 | 198 | 攻击 |
| 0.4 秒 | 201 | 追击 |

如果错误地为攻击条件配置 Both，就可能导致攻击不断中断。

### 解决方案一：滞回区间（Hysteresis）

进入攻击范围与离开攻击范围使用不同阈值。

```cpp
// 当前处于追击状态
if (!bInAttackRange)
{
    // 进入攻击范围
    if (Distance <= 180.f)
    {
        bInAttackRange = true;
    }
}
else
{
    // 已经在攻击范围内
    // 需要超过更大的距离才退出
    if (Distance >= 240.f)
    {
        bInAttackRange = false;
    }
}
```

| 距离 | 处理方式 |
|---|---|
| ≤ 180cm | 进入攻击范围 |
| 180～240cm | 保持之前的状态 |
| ≥ 240cm | 离开攻击范围 |

### 解决方案二：攻击承诺

当攻击技能成功启动后，允许角色完成该次攻击。

玩家闪避离开攻击范围时，Boss 可能挥空。

这也是动作游戏中玩家通过走位、闪避规避攻击的重要基础。

### 解决方案三：取消窗口

通过战斗系统定义：

- 前摇阶段能否取消。
- 攻击判定阶段能否转向。
- 后摇阶段能否衔接下一个技能。
- 霸体期间能否进入硬直。

行为树负责提出行为请求，由战斗系统决定是否合法。

---

# 十八、行为树与状态机的区别★★★★★

这是 AI 相关面试中非常常见的问题。

## 18.1 状态机 FSM

FSM（Finite State Machine，有限状态机）主要通过状态和状态转换条件管理行为。

```mermaid
stateDiagram-v2
    [*] --> 巡逻
    巡逻 --> 追击: 发现玩家
    追击 --> 攻击: 进入攻击范围
    攻击 --> 追击: 目标离开
    追击 --> 巡逻: 丢失目标
    攻击 --> 受击: 被打断
    追击 --> 受击: 被攻击
    受击 --> 追击: 硬直结束
    受击 --> 死亡: 生命耗尽
    死亡 --> [*]
```

当状态数量不断增加时，转换关系可能变得非常复杂。

假设有 \(N\) 个状态，每个状态都可以转换到其他状态，那么最多存在：

\[
N(N-1)
\]

条有向转换关系。

例如 20 个状态，理论上最多可以有 380 条转换。

实际项目通常通过层次状态机、公共转换等方式减少复杂度。

---

## 18.2 行为树 BT

行为树通过组合节点、条件和任务管理行为。

新增一个高优先级行为时，通常可以通过增加一个分支和相应的中断条件来实现。

例如新增紧急闪避。

```mermaid
flowchart TD
    A["Selector"] --> B["死亡"]
    A --> C["受击"]
    A --> D["紧急闪避"]
    A --> E["攻击"]
    A --> F["追击"]

    style D fill:#357c59,color:#fff
```

## 18.3 两者对比

| 对比项 | 行为树 BT | 状态机 FSM |
|---|---|---|
| 核心关注 | 当前应该做什么 | 当前处于什么状态 |
| 组织形式 | 树形结构 | 状态与转换关系 |
| 行为优先级 | 通过分支顺序和装饰器管理 | 通常通过转换逻辑管理 |
| 复杂行为扩展 | 较方便 | 取决于状态和转换设计 |
| 行为复用 | 可以复用节点和子树 | 可以复用状态逻辑 |
| 中断处理 | Observer Aborts 等机制 | 状态切换条件与退出逻辑 |
| 适合场景 | AI 行为决策 | 动作阶段、角色状态 |
| 调试方式 | 查看活动路径和黑板 | 查看当前状态和转换条件 |

### 在大型动作游戏中的组合使用

```mermaid
flowchart TD
    A["行为树<br/>决定使用什么行为"] --> B["战斗系统 / GAS"]
    B --> C["动作状态机<br/>管理技能执行阶段"]
    C --> D["动画系统<br/>Montage / AnimGraph"]
    D --> E["角色最终动作表现"]

    style A fill:#3569a8,color:#fff
    style B fill:#357c59,color:#fff
    style C fill:#a87528,color:#fff
```

例如：

- 行为树决定释放三连击。
- GAS 管理三连击的激活、消耗和取消。
- 动作状态机管理前摇、攻击、后摇和连招阶段。
- 动画系统完成姿势融合与动作表现。

这些系统可以互相配合。

---

# 十九、多人游戏中的行为树如何同步

在 UE5 标准多人游戏的服务器权威架构中，AIController 通常只存在于服务器。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/AIModule/AAIController?utm_source=chatgpt.com)

因此一般由服务器运行怪物的行为树。

```mermaid
flowchart TD
    subgraph Server["服务器"]
        A["AI Perception"] --> B["Blackboard"]
        B --> C["Behavior Tree"]
        C --> D["AI移动"]
        C --> E["GAS技能"]
        E --> F["伤害与状态结算"]
    end

    D --> G["网络复制"]
    E --> G
    F --> G

    G --> H["客户端A<br/>移动、动画、特效"]
    G --> I["客户端B<br/>移动、动画、特效"]
    G --> J["客户端C<br/>移动、动画、特效"]

    style C fill:#3569a8,color:#fff
    style G fill:#a87528,color:#fff
```

### 一般需要同步的数据

- 怪物位置和旋转。
- 技能释放状态。
- 需要客户端表现的攻击目标。
- 血量和韧性。
- GameplayTag 或对应战斗状态。
- Boss 阶段。
- 必要的动画、特效和技能时间信息。

### 一般不需要同步的数据

- 整棵行为树。
- 所有 Blackboard 变量。
- 每个节点的执行状态。
- AI 内部评分结果。
- 导航路径中的所有路径点。
- 每个 Service 的执行时间。

例如服务器决定 Boss 使用横扫，客户端只需要获得足够重现横扫动作和战斗表现的信息。

---

# 二十、行为树性能优化★★★★★

## 20.1 减少高频 Service

错误示例：

```cpp
Interval = 0.01f;
```

如果大量怪物都在高频进行目标搜索、射线检测、技能评分，就会造成明显的 Game Thread（游戏线程）压力。

可以根据行为的重要程度设置不同更新频率。

以下为项目调优的初始参考值。

| 逻辑 | 建议初始间隔 |
|---|---:|
| Boss 战斗距离检测 | 0.05～0.15 秒 |
| 普通怪物距离检测 | 0.2～0.5 秒 |
| 技能权重评估 | 0.2～0.5 秒或事件触发 |
| 目标重新选择 | 0.3～1 秒 |
| 远距离巡逻逻辑 | 1～3 秒 |
| 死亡、破防、技能结束 | 事件触发 |

具体数值需要结合怪物数量、移动速度、反应时间需求以及性能测试调整。

---

## 20.2 使用事件驱动更新黑板

例如生命值变化。

低效方式：

```cpp
// 周期性查询生命值
void TickNode(...)
{
    float HP = Character->GetHealth();

    Blackboard->SetValueAsBool(
        TEXT("IsDead"),
        HP <= 0.f
    );
}
```

可以改为监听属性变化事件。

```cpp
// 生命值发生变化时才执行
void OnHealthChanged(float NewHealth)
{
    Blackboard->SetValueAsBool(
        TEXT("IsDead"),
        NewHealth <= 0.f
    );
}
```

如果使用 GAS，可以监听 Attribute（属性）变化或 GameplayTag 状态变化。

---

## 20.3 使用距离平方

如果只需要判断距离大小，就没有必要每次计算平方根。

```cpp
// 计算距离平方
const float DistanceSquared = FVector::DistSquared(
    SelfLocation,
    TargetLocation
);

// 攻击范围
const float AttackRange = 300.f;

// 使用平方进行比较
if (DistanceSquared <= FMath::Square(AttackRange))
{
    // 进入攻击范围
}
```

其数学依据是：

\[
d=\sqrt{x^2+y^2+z^2}
\]

当只判断 \(d \leq R\) 时，可以直接判断：

\[
x^2+y^2+z^2 \leq R^2
\]

---

## 20.4 AI LOD（AI 分级更新）

根据怪物的重要程度和距离进行分级。

| AI 等级 | 示例 | 策略 |
|---|---|---|
| LOD0 | 当前战斗 Boss | 完整行为树和战斗逻辑 |
| LOD1 | 玩家附近怪物 | 正常感知和行为决策 |
| LOD2 | 中距离怪物 | 降低更新频率 |
| LOD3 | 远距离怪物 | 简化行为和寻路 |
| LOD4 | 极远且不参与玩法的怪物 | 暂停非必要 AI 逻辑或进行简化模拟 |

多人游戏中需要综合考虑所有相关玩家、任务和战斗状态，避免只根据某一个客户端的相机距离决定服务器 AI 是否更新。

---

## 20.5 其他常见优化

- 使用 NodeMemory 减少不必要的节点实例化。
- 减少高频蓝图 Task 和 Service。
- 避免每帧调用 `GetAllActorsOfClass` 寻找目标。
- 减少重复寻路请求。
- 避免高频执行复杂 EQS 查询。
- 使用合理的仇恨列表和空间查询。
- 避免频繁修改黑板引发无意义的重新搜索。
- 对大量 AI 使用分帧更新。
- 合理设置导航目标位置变化容差。
- 使用 Unreal Insights 定位实际性能瓶颈。

大量怪物场景中，寻路、感知、碰撞检测和动画的开销也可能高于行为树本身，需要分别进行性能分析。

---

# 二十一、行为树如何调试

## 21.1 行为树编辑器调试

运行游戏后，打开行为树资产，在调试对象中选择对应的 AI 实例。

可以查看：

- 当前正在执行的节点。
- 行为树的执行路径。
- 当前任务是否结束。
- Blackboard 的运行时数据。
- Decorator 条件是否成立。

UE 官方快速入门也介绍了行为树编辑器中查看运行时黑板值的方式。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/behavior-tree-in-unreal-engine-quick-start-guide?utm_source=chatgpt.com)

## 21.2 常见问题排查

| 现象 | 优先排查 |
|---|---|
| AI 完全不动 | AIController、Possess、RunBehaviorTree |
| Move To 一直失败 | NavMesh、目标位置、路径可达性 |
| 发现玩家后继续巡逻 | Decorator 是否配置 Lower Priority 或 Both |
| 丢失玩家后继续攻击 | Self 中断、目标清理、攻击任务规则 |
| 行为树一直停在某个 Task | 是否遗漏 FinishExecute 或 FinishLatentTask |
| 中断后行为树卡死 | 是否遗漏 FinishAbort 或 FinishLatentAbort |
| 攻击动作频繁重新开始 | 条件抖动、中断配置、技能结束通知 |
| 多个怪物互相影响 | 共享节点成员、Instance Synced |
| AI 在攻击距离边缘抽搐 | 距离阈值、胶囊半径、滞回区间 |
| AI 不断重复释放一个技能 | Selector 优先级、冷却和技能评分 |

---

# 二十二、UE5 行为树高频面试题及参考答案

## 1. UE5 行为树有哪些节点？

主要包括 Root、Composite、Task、Decorator、Service。

- Root 提供入口。
- Composite 管理执行顺序。
- Task 执行具体行为。
- Decorator 管理条件和中断。
- Service 在活动期间周期性更新数据。

---

## 2. Selector 和 Sequence 有什么区别？

Selector 按顺序尝试子节点，任意一个成功就返回成功，所有节点失败才返回失败。

Sequence 按顺序执行子节点，任意一个失败就返回失败，所有节点成功才返回成功。

两者遇到 `InProgress` 都会等待当前正在执行的任务。

---

## 3. UE5 行为树每帧都会从根节点遍历吗？

不会每帧完整遍历整棵树。

UE5 采用事件驱动架构，通过保存当前执行状态，在任务完成、黑板变量变化、Decorator 请求重新评估等情况下执行相应的搜索。

活动的 Task、Service 等仍然可以进行 Tick 更新。

---

## 4. Blackboard 的作用是什么？

Blackboard 用于保存 AI 决策所需要的运行时数据，实现感知、决策和行为执行等模块之间的数据通信。

它还提供观察者机制，可以在变量发生变化时通知相关节点，触发行为树重新决策。

---

## 5. Decorator 和 Service 有什么区别？

Decorator 主要决定行为是否可以进入，或者是否需要中断。

Service 主要负责在行为活动期间更新决策所需要的数据。

例如：

- Service 计算目标距离。
- Decorator 判断是否进入攻击范围。
- Task 负责释放攻击技能。

---

## 6. Observer Aborts 的四种模式有什么区别？

- None：不主动中断。
- Self：条件失效时中断自身。
- Lower Priority：满足条件时抢占低优先级行为。
- Both：同时支持自身中断和低优先级抢占。

---

## 7. 为什么 AI 已经发现玩家，却仍然执行巡逻？

可能原因包括：

- 战斗分支的 Decorator 没有设置 Lower Priority 或 Both。
- 战斗分支的执行优先级低于巡逻分支。
- Blackboard 更新了错误的 Key。
- 其他战斗条件仍然不满足。
- 当前巡逻任务正在等待异步中断完成。
- 目标搜索 Service 放置在尚未激活的分支上。

---

## 8. UE5 行为树如何处理异步任务？

Task 在 `ExecuteTask()` 中返回 `InProgress`。

任务完成后，调用 `FinishLatentTask()` 通知行为树。

如果任务被中断，则通过 `AbortTask()` 清理资源。异步中断完成后需要调用 `FinishLatentAbort()`。

---

## 9. 为什么不能直接在 C++ Task 成员变量中保存 AI 状态？

因为许多原生行为树节点默认使用共享模板。

多个 AI 使用相同的节点对象时，直接修改成员变量会造成运行数据相互覆盖。

可以使用：

- Blackboard。
- NodeMemory。
- `bCreateNodeInstance = true`。

---

## 10. Service 和 Actor Tick 有什么区别？

Actor Tick 通常按照 Actor 自身的 Tick 设置执行。

Service 依附于行为树节点，在对应行为活动期间更新，并且可以配置执行间隔和随机偏差。

因此 Service 更适合与特定 AI 行为相关的周期性计算。

---

## 11. 行为树如何与 GAS 结合？

行为树负责技能选择和技能释放时机。

Task 调用 ASC 尝试激活对应的 GameplayAbility，激活成功后进入 `InProgress`。

技能结束时通过委托或事件通知行为树完成任务。

如果行为被打断，需要根据技能取消规则进行清理，防止出现残留回调和技能重复执行。

---

## 12. 如何设计复杂 Boss AI？

可以使用分层行为树结合技能评分系统。

- 上层管理死亡、控制、阶段转换和战斗状态。
- 中层管理攻击、防御、移动等行为。
- 下层通过技能权重、距离、冷却、重复惩罚选择具体技能。
- GAS 执行技能并管理状态。
- 动画系统完成动作表现。
- 通过黑板观察者和战斗事件实现及时响应。

---

## 13. 如何优化大量怪物的行为树？

主要从以下方面优化。

1. 使用事件驱动，减少高频轮询。
2. 降低 Service 更新频率。
3. 使用随机偏差和分帧更新。
4. 使用 NodeMemory 减少实例化。
5. 使用 AI LOD 控制更新精度。
6. 减少高频寻路、EQS 和感知查询。
7. 使用 Unreal Insights 分析游戏线程开销。

---

# 二十三、行为树知识点重要程度总结

如果你的目标是 UE5 中高级动作游戏客户端开发岗位，建议按以下优先级掌握。

| 知识点 | 面试重要程度 | 掌握要求 |
|---|---|---|
| Selector 和 Sequence | ★★★★★ | 熟练理解执行结果 |
| Blackboard | ★★★★★ | 数据存储、观察者机制 |
| Decorator | ★★★★★ | 条件控制与行为中断 |
| Observer Aborts | ★★★★★ | 四种模式及应用场景 |
| 事件驱动执行机制 | ★★★★★ | 理解何时重新搜索 |
| Task 生命周期 | ★★★★★ | 异步完成、中断与清理 |
| NodeMemory | ★★★★★ | 共享模板与运行数据隔离 |
| Service | ★★★★★ | 生命周期与性能优化 |
| 行为树与 GAS 结合 | ★★★★★ | 技能激活、结束与取消 |
| 行为树与状态机区别 | ★★★★★ | 架构选型 |
| Boss AI 设计 | ★★★★★ | 优先级、评分、阶段切换 |
| Move To 底层原理 | ★★★★ | 寻路、路径跟随、到达判断 |
| AI Perception | ★★★★ | 感知事件和黑板更新 |
| Simple Parallel | ★★★★ | 主任务与后台行为 |
| EQS 环境查询 | ★★★★ | 战术选点与位置评分 |
| AI 性能优化 | ★★★★★ | 更新频率、AI LOD、分帧 |

**最后用一句话总结 UE5 行为树的核心原理：**

AI 通过感知系统和战斗系统获取信息，将决策数据写入 Blackboard，由 Decorator 判断执行条件，Composite 决定执行顺序，Task 完成实际行为，Service 持续更新必要数据，再通过观察者机制和异步任务回调实现动态决策与行为切换。
