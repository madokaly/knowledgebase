# UE5 怪物 AI 系统详解

以《鸣潮》《原神》《黑神话：悟空》等动作游戏中的怪物战斗为背景，讲解 UE5 怪物 AI 的整体架构、底层运行原理、行为决策、战斗设计、群体协作、性能优化以及面试高频问题。

下面涉及的商业项目架构属于通用的工程设计方案，不代表这些游戏实际使用的内部实现。

---

# 一、怪物 AI 核心知识体系

首先了解一个完整的怪物 AI 系统需要掌握哪些技术。

| 技术 | 中文名称 | 核心作用 | 学习优先级 |
|---|---|---|---|
| AIController | AI 控制器 | 控制怪物行为 | ★★★★★ |
| AI Perception | AI 感知系统 | 发现玩家、监听声音 | ★★★★★ |
| Behavior Tree | 行为树 | 行为决策与执行 | ★★★★★ |
| Blackboard | 黑板 | 存储 AI 决策数据 | ★★★★★ |
| FSM | 有限状态机 | 管理怪物状态 | ★★★★★ |
| NavMesh | 导航网格 | 寻路和移动 | ★★★★★ |
| EQS | 环境查询系统 | 选择战斗位置 | ★★★★★ |
| Threat System | 仇恨系统 | 确定攻击目标 | ★★★★★ |
| GAS | 游戏技能系统 | 释放技能、处理战斗效果 | ★★★★★ |
| Utility AI | 效用 AI | 技能评分与行为选择 | ★★★★★ |
| StateTree | 分层状态树 | 管理复杂的行为状态 | ★★★★ |
| Crowd Avoidance | 群体避障 | 避免怪物相互拥挤 | ★★★★ |
| Combat Director | 战斗调度器 | 管理多只怪物的战斗节奏 | ★★★★★ |
| AI LOD | AI 分级优化 | 降低大量怪物的运行开销 | ★★★★★ |
| Mass Entity | 大规模实体系统 | 大量单位的数据处理 | ★★★★ |

其中仇恨系统、战斗调度器、技能评分规则等，通常需要项目自行实现。

---

# 二、怪物 AI 整体架构

假设一只怪物具有以下行为。

- 平时在出生点附近巡逻。
- 发现玩家后进入警戒状态。
- 玩家靠近后开始追击。
- 距离较远时使用突进技能。
- 距离较近时使用普通攻击。
- 玩家正在攻击时可能进行闪避。
- 受到重击后进入硬直状态。
- 玩家逃跑后进行搜索。
- 超出追击范围后返回出生点。
- 生命值归零后死亡。

这些行为需要多个系统共同完成。

```mermaid
flowchart TD
    A["外部环境<br/>玩家、声音、伤害、障碍物"] --> B["AI Perception<br/>感知系统"]
    B --> C["仇恨系统<br/>目标选择"]
    C --> D["Blackboard<br/>黑板数据"]

    D --> E["行为决策系统"]
    E --> F["行为树 Behavior Tree"]
    E --> G["状态机 FSM"]
    E --> H["效用 AI Utility AI"]

    F --> I["行为执行"]
    G --> I
    H --> I

    I --> J["移动系统<br/>NavMesh"]
    I --> K["战斗系统<br/>GAS"]
    I --> L["位置选择<br/>EQS"]

    J --> M["Character 怪物角色"]
    K --> M
    L --> J

    M --> N["动画、特效、声音"]
    M --> B
```

可以将整个 AI 系统划分为五层。

| 层级 | 主要职责 | 典型问题 |
|---|---|---|
| 感知层 | 获取外界信息 | 我看见玩家了吗？ |
| 记忆层 | 保存和整理信息 | 玩家最后出现在哪里？ |
| 决策层 | 判断当前应该做什么 | 应该攻击还是撤退？ |
| 执行层 | 实际执行行为 | 如何移动、如何释放技能？ |
| 表现层 | 动画与视觉表现 | 如何播放攻击动画？ |

**怪物 AI 的核心就是不断获取信息、更新记忆、进行决策、执行行为，并根据执行结果调整下一次决策。**

---

# 三、AIController（AI 控制器）

## 3.1 AIController 是什么？

之前讲过 UE5 的 PlayerController、Pawn、Character 之间的关系。

AIController 和 PlayerController 都继承自 Controller。

```mermaid
flowchart TD
    A["AActor"] --> B["AController 控制器"]
    A --> C["APawn 可控制实体"]

    B --> D["APlayerController<br/>玩家控制器"]
    B --> E["AAIController<br/>AI 控制器"]

    C --> F["ACharacter 角色"]

    F --> G["玩家角色"]
    F --> H["怪物角色"]

    D -. "Possess 控制" .-> G
    E -. "Possess 控制" .-> H
```

主要区别如下。

| 对比 | PlayerController | AIController |
|---|---|---|
| 控制对象 | 玩家 Pawn | AI Pawn |
| 输入来源 | 键盘、鼠标、手柄 | AI 决策系统 |
| 移动方式 | 玩家输入 | 寻路、行为指令 |
| 技能释放 | 玩家按键 | AI 决策 |
| 多人网络 | 服务端和所属客户端 | 通常仅服务端 |

AIController 是一个独立的 Actor，通过 `Possess()` 控制 Pawn。

AIController 本身通常没有角色模型、骨骼和物理碰撞。

---

## 3.2 AIController 内部核心组件

| 类名 | 中文名称 | 作用 |
|---|---|---|
| `AAIController` | AI 控制器 | 协调 AI 各个模块 |
| `UBrainComponent` | AI 大脑组件 | AI 逻辑执行的基础组件 |
| `UBehaviorTreeComponent` | 行为树组件 | 运行行为树 |
| `UBlackboardComponent` | 黑板组件 | 存储决策数据 |
| `UAIPerceptionComponent` | 感知组件 | 接收感知信息 |
| `UPathFollowingComponent` | 路径跟随组件 | 沿导航路径移动 |
| `UCharacterMovementComponent` | 角色移动组件 | 实际执行移动与碰撞处理 |

其中 `UBehaviorTreeComponent` 继承自 `UBrainComponent`。

```mermaid
flowchart TD
    A["AAIController"] --> B["BrainComponent"]
    B --> C["BehaviorTreeComponent"]
    A --> D["BlackboardComponent"]
    A --> E["AIPerceptionComponent"]
    A --> F["PathFollowingComponent"]

    A -. "Possess" .-> G["EnemyCharacter"]
    G --> H["CharacterMovement"]
    G --> I["AbilitySystemComponent"]
    G --> J["SkeletalMeshComponent"]

    F --> H
    C --> D
    E --> D
```

这里展示的是常见的项目配置，部分组件需要自行创建或通过运行行为树初始化。

---

## 3.3 C++ 实现 AIController

### 头文件

```cpp
UCLASS()
class AEnemyAIController : public AAIController
{
    GENERATED_BODY()

public:

    AEnemyAIController();

protected:

    // AI控制器开始控制某个Pawn
    virtual void OnPossess(APawn* InPawn) override;

    // AI控制器解除控制
    virtual void OnUnPossess() override;

    // 行为树资源
    UPROPERTY(EditDefaultsOnly, Category = "AI")
    TObjectPtr<UBehaviorTree> BehaviorTreeAsset;

    // 感知组件
    UPROPERTY(VisibleAnywhere, Category = "AI")
    TObjectPtr<UAIPerceptionComponent> PerceptionComp;

    // 视觉配置
    UPROPERTY()
    TObjectPtr<UAISenseConfig_Sight> SightConfig;

    // 感知发生变化时的回调
    UFUNCTION()
    void OnTargetPerceptionUpdated(
        AActor* Actor,
        FAIStimulus Stimulus
    );
};
```

### CPP 实现

```cpp
AEnemyAIController::AEnemyAIController()
{
    // 创建AI感知组件
    PerceptionComp =
        CreateDefaultSubobject<UAIPerceptionComponent>(
            TEXT("PerceptionComp"));

    SetPerceptionComponent(*PerceptionComp);

    // 创建视觉感知配置
    SightConfig =
        CreateDefaultSubobject<UAISenseConfig_Sight>(
            TEXT("SightConfig"));

    // 发现目标的最大距离，单位cm
    SightConfig->SightRadius = 1500.0f;

    // 已发现目标的丢失距离
    SightConfig->LoseSightRadius = 1800.0f;

    // 视野半角，左右各60度
    SightConfig->PeripheralVisionAngleDegrees = 60.0f;

    // 感知记忆时间
    SightConfig->SetMaxAge(5.0f);

    // 检测敌对单位
    SightConfig->DetectionByAffiliation.bDetectEnemies = true;

    // 检测中立单位
    SightConfig->DetectionByAffiliation.bDetectNeutrals = true;

    // 忽略友方单位
    SightConfig->DetectionByAffiliation.bDetectFriendlies = false;

    // 注册视觉感知
    PerceptionComp->ConfigureSense(*SightConfig);

    // 设置主要感知方式
    PerceptionComp->SetDominantSense(
        SightConfig->GetSenseImplementation());
}
```

```cpp
void AEnemyAIController::OnPossess(APawn* InPawn)
{
    Super::OnPossess(InPawn);

    if (!InPawn || !BehaviorTreeAsset)
    {
        return;
    }

    // 启动行为树
    if (!RunBehaviorTree(BehaviorTreeAsset))
    {
        return;
    }

    // 注册感知事件，避免重复绑定
    PerceptionComp->OnTargetPerceptionUpdated.AddUniqueDynamic(
        this,
        &AEnemyAIController::OnTargetPerceptionUpdated
    );

    // 保存出生位置，方便脱战后返回
    if (UBlackboardComponent* BB = GetBlackboardComponent())
    {
        BB->SetValueAsVector(
            TEXT("HomeLocation"),
            InPawn->GetActorLocation()
        );
    }
}
```

```cpp
void AEnemyAIController::OnUnPossess()
{
    // 解除感知事件绑定
    PerceptionComp->OnTargetPerceptionUpdated.RemoveDynamic(
        this,
        &AEnemyAIController::OnTargetPerceptionUpdated
    );

    StopMovement();

    Super::OnUnPossess();
}
```

项目的 `Build.cs` 中通常需要加入相关模块。

```cpp
PublicDependencyModuleNames.AddRange(
    new string[]
    {
        "Core",
        "CoreUObject",
        "Engine",
        "AIModule",
        "GameplayTasks",
        "NavigationSystem"
    }
);
```

如果项目使用 GAS，还需要加入 `GameplayAbilities`、`GameplayTags` 等模块。

以上 C++ 为教学代码片段，省略了部分头文件、模块导出宏和项目自定义类型，未在具体 UE5 工程中编译验证。

---

## 3.4 怪物是如何启动 AI 的？

在怪物 Character 中配置。

```cpp
AEnemyCharacter::AEnemyCharacter()
{
    // 指定AI控制器类型
    AIControllerClass = AEnemyAIController::StaticClass();

    // 无论关卡放置还是运行时生成，都自动创建AI控制器
    AutoPossessAI = EAutoPossessAI::PlacedInWorldOrSpawned;
}
```

典型运行流程如下。

```mermaid
sequenceDiagram
    participant W as World
    participant P as EnemyCharacter
    participant C as AIController
    participant B as BehaviorTree
    participant K as Blackboard

    W->>P: 创建怪物
    P->>C: SpawnDefaultController
    C->>P: Possess
    C->>C: OnPossess
    C->>B: RunBehaviorTree
    B->>K: 初始化黑板
    B->>B: 开始执行行为逻辑
```

**为什么一般在 OnPossess 中启动行为树？**

因为此时 AIController 已经拥有了明确的控制对象，可以访问 Pawn 的移动组件、战斗组件以及属性数据。

直接在 `BeginPlay()` 中启动时，需要额外考虑控制器和 Pawn 的初始化时序。Epic 官方示例也使用 `On Possess` 启动行为树。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/environment-query-system-quick-start-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 四、AI Perception（AI 感知系统）

这是怪物与外部世界交互的重要模块。

怪物需要知道以下信息。

- 玩家在哪里？
- 玩家是否进入视野？
- 玩家是否躲到了墙壁后面？
- 附近有没有攻击声音？
- 自己受到了谁的攻击？
- 是否需要追击目标？

UE5 提供了 AI Perception 系统。

## 4.1 常用感知类型

| 感知类型 | UE 类名 | 用途 |
|---|---|---|
| 视觉感知 | `UAISense_Sight` | 发现视野中的玩家 |
| 听觉感知 | `UAISense_Hearing` | 感知脚步、攻击、爆炸 |
| 伤害感知 | `UAISense_Damage` | 感知伤害来源 |
| 接触感知 | `UAISense_Touch` | 感知物体接触 |
| 团队感知 | `UAISense_Team` | 传递团队信息 |
| 预测感知 | `UAISense_Prediction` | 预测目标未来的位置 |

动作游戏中最常用的是视觉、听觉和伤害感知。

---

## 4.2 视觉感知的数学原理

怪物要看见玩家，通常需要经过三个主要判断。

```mermaid
flowchart TD
    A["获取候选目标"] --> B{"距离满足条件？"}
    B -->|否| F["无法看见"]
    B -->|是| C{"在视野角度内？"}
    C -->|否| F
    C -->|是| D{"视线被障碍物遮挡？"}
    D -->|是| F
    D -->|否| E["成功感知玩家"]
```

实际 UE 感知系统还会考虑阵营、感知源、查询预算以及特殊配置等因素。

### 第一步：距离检测

假设怪物位置为 \(A\)，玩家位置为 \(B\)。

距离公式：

\[
D=|B-A|
\]

展开：

\[
D=\sqrt{(B_x-A_x)^2+(B_y-A_y)^2+(B_z-A_z)^2}
\]

当距离小于视野半径时，进入下一步检测。

实际开发中通常使用距离平方，避免不必要的开平方运算。

```cpp
const FVector MonsterPos = GetActorLocation();

const FVector PlayerPos = Target->GetActorLocation();

// 计算距离平方
float DistanceSq = FVector::DistSquared(
    MonsterPos,
    PlayerPos
);

// 视野半径
float SightRadius = 1500.0f;

if (DistanceSq <= FMath::Square(SightRadius))
{
    // 玩家处于感知距离内
}
```

---

### 第二步：利用点积判断视野角度

设：

- \(\vec F\) 为怪物的单位前向向量。
- \(\vec D\) 为怪物指向玩家的单位向量。
- \(\theta\) 为两个向量之间的夹角。

根据向量点积公式：

\[
\vec F\cdot\vec D
=
|\vec F||\vec D|\cos\theta
\]

归一化后：

\[
\vec F\cdot\vec D=\cos\theta
\]

假设怪物视野为 120°，则左右各 60°。

\[
\cos60^\circ=0.5
\]

因此只需要判断：

\[
\vec F\cdot\vec D\geq0.5
\]

| 点积结果 | 夹角 | 玩家相对方向 | 是否在视野内 |
|---:|---:|---|---|
| 1 | 0° | 正前方 | 是 |
| 0.866 | 30° | 斜前方 | 是 |
| 0.5 | 60° | 视野边缘 | 是 |
| 0 | 90° | 正侧方 | 否 |
| -1 | 180° | 正后方 | 否 |

C++ 实现：

```cpp
// 获取怪物前方方向
FVector Forward = GetActorForwardVector();

// 获取怪物指向玩家的方向
FVector ToTarget =
    (Target->GetActorLocation() - GetActorLocation())
    .GetSafeNormal();

// 计算点积
float Dot = FVector::DotProduct(Forward, ToTarget);

// 视野半角为60度
float Threshold = FMath::Cos(
    FMath::DegreesToRadians(60.0f)
);

if (Dot >= Threshold)
{
    // 玩家处于视野范围内
}
```

### 面试重点

为什么使用点积，而不直接计算夹角？

因为只需要判断角度是否超过阈值，直接比较余弦值即可，可以省去 `acos` 反三角函数运算。

---

### 第三步：射线检测遮挡

即使玩家距离和角度都符合条件，中间也可能存在墙壁。

可以使用 `LineTrace`（射线检测）进行遮挡判断。

```cpp
FVector Start;
FRotator EyeRotation;

// 获取怪物的眼睛位置
GetActorEyesViewPoint(Start, EyeRotation);

// 示例中检测玩家中心位置
FVector End = Target->GetActorLocation();

FHitResult Hit;

FCollisionQueryParams Params;

// 忽略自己
Params.AddIgnoredActor(this);

bool bHit = GetWorld()->LineTraceSingleByChannel(
    Hit,
    Start,
    End,
    ECC_Visibility,
    Params
);

// 没有遇到阻挡，或者直接命中目标
bool bVisible = !bHit || Hit.GetActor() == Target;
```

上述是简化的视觉检测原理。

更复杂的项目还可以检测玩家的头部、胸口、腰部等多个位置，解决玩家身体部分被掩体遮挡时的感知问题。

---

## 4.3 SightRadius 和 LoseSightRadius 为什么不同？

这是非常经典的面试问题。

例如设置：

| 参数 | 数值 |
|---|---:|
| SightRadius（发现距离） | 1500 cm |
| LoseSightRadius（丢失距离） | 1800 cm |

假设玩家一直处于有效视野中，且不存在遮挡。

| 玩家距离 | 移动情况 | 感知状态 |
|---:|---|---|
| 2000 | 正在靠近 | 未发现 |
| 1600 | 正在靠近 | 未发现 |
| 1490 | 正在靠近 | 发现玩家 |
| 1600 | 正在远离 | 仍然感知 |
| 1750 | 正在远离 | 仍然感知 |
| 1810 | 正在远离 | 丢失玩家 |

这种设计叫作 **Hysteresis（滞回机制，也叫迟滞机制）**。

假设发现和丢失距离都是 1500 cm。

玩家在 1499 和 1501 之间反复移动，就可能导致怪物不断切换状态。

```mermaid
flowchart LR
    A["巡逻"] -->|"进入 1500 cm"| B["追击"]
    B -->|"超过 1800 cm"| A
```

滞回机制还可以用于：

- 追击与攻击状态切换。
- 锁定目标与解除锁定。
- AI LOD 切换。
- 仇恨目标切换。
- 怪物战斗与脱战判断。

注意，`LoseSightRadius` 只能解决距离边界问题，墙壁遮挡和视野角度变化仍然可能导致视觉丢失。视觉半角、阵营过滤和感知记忆时间均可通过视觉配置设置。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/ai-perception-in-unreal-engine?utm_source=chatgpt.com)

---

## 4.4 感知系统底层运行原理

UE5 感知系统主要涉及以下类。

| 类名 | 作用 |
|---|---|
| `UAIPerceptionSystem` | 统一管理感知逻辑 |
| `UAIPerceptionComponent` | 感知信息接收者 |
| `UAIPerceptionStimuliSourceComponent` | 感知刺激源组件 |
| `UAISense_Sight` | 视觉感知实现 |
| `UAISense_Hearing` | 听觉感知实现 |
| `FAIStimulus` | 一条感知刺激数据 |
| `FActorPerceptionInfo` | 某个 Actor 的感知记录 |

简化的内部流程如下。

```mermaid
flowchart TD
    A["玩家等感知源"] --> B["AIPerceptionSystem"]
    C["怪物感知组件<br/>注册监听者"] --> B
    B --> D["UAISense_Sight"]
    B --> E["UAISense_Hearing"]
    D --> F["距离、角度、遮挡检测"]
    E --> G["声音事件、距离判断"]
    F --> H["生成 FAIStimulus"]
    G --> H
    H --> I["PerceptionComponent"]
    I --> J["更新感知记录"]
    J --> K["OnTargetPerceptionUpdated"]
    K --> L["更新黑板和仇恨系统"]
```

视觉感知涉及大量监听者和目标之间的查询，UE 会通过查询优先级、时间预算等机制分配工作。

因此，并不能假设玩家刚进入视野的那一帧，所有怪物都一定立刻发现玩家。

---

## 4.5 FAIStimulus 是什么？

`FAIStimulus` 可以理解为一次感知事件的数据。

| 成员或方法 | 中文解释 |
|---|---|
| `StimulusLocation` | 刺激发生位置 |
| `ReceiverLocation` | 接收感知的位置 |
| `Strength` | 感知强度 |
| `Type` | 感知类型 |
| `Tag` | 刺激标签 |
| `GetAge()` | 感知信息年龄 |
| `WasSuccessfullySensed()` | 本次是否成功感知 |

例如：

```cpp
void AEnemyAIController::OnTargetPerceptionUpdated(
    AActor* Actor,
    FAIStimulus Stimulus)
{
    UBlackboardComponent* BB = GetBlackboardComponent();

    if (!IsValid(Actor) || !BB)
    {
        return;
    }

    // 教学示例，只处理玩家
    if (!Actor->ActorHasTag(TEXT("Player")))
    {
        return;
    }

    // 只处理视觉感知
    if (Stimulus.Type != UAISense::GetSenseID<UAISense_Sight>())
    {
        return;
    }

    if (Stimulus.WasSuccessfullySensed())
    {
        // 发现玩家
        BB->SetValueAsObject(TEXT("TargetActor"), Actor);

        BB->SetValueAsVector(
            TEXT("LastKnownLocation"),
            Stimulus.StimulusLocation
        );

        BB->SetValueAsBool(TEXT("HasLineOfSight"), true);
    }
    else if (BB->GetValueAsObject(TEXT("TargetActor")) == Actor)
    {
        // 丢失当前目标的视野
        BB->SetValueAsBool(TEXT("HasLineOfSight"), false);

        // 保留之前确认的位置，供搜索行为使用
    }
}
```

该示例适合单目标教学。多人游戏需要先更新候选目标记录，再由仇恨系统统一选择 `TargetActor`。

---

## 4.6 丢失玩家后如何进行搜索？

这是动作游戏中很重要的一个细节。

假设玩家躲到了墙角后面。

如果怪物仍然直接执行：

```cpp
MoveToActor(Player);
```

由于目标 Actor 的位置还在不断更新，怪物可能继续精确追踪玩家。

玩家就会感觉怪物拥有透视能力。

合理的处理流程如下。

```mermaid
flowchart TD
    A["看见玩家"] --> B["持续记录最后确认位置"]
    B --> C{"是否丢失视野？"}
    C -->|否| B
    C -->|是| D["停止跟踪实时位置"]
    D --> E["前往 LastKnownLocation"]
    E --> F["在附近搜索"]
    F --> G{"重新发现玩家？"}
    G -->|是| A
    G -->|否| H["搜索超时"]
    H --> I["返回出生点"]
```

需要注意三个概念。

| 概念 | 含义 |
|---|---|
| 当前可见 | 现在是否能看见玩家 |
| 感知记忆 | 过去是否感知过玩家 |
| 战斗仇恨 | 是否仍然希望攻击这个玩家 |

丢失视觉、遗忘目标、结束战斗是三个独立事件。

UE5 中使用自动遗忘机制时，需要关注 `Forget Stale Actors` 和 `Max Age`。如果同一目标同时存在听觉等其他有效刺激，丢失视觉通常不会立刻触发整个目标的遗忘事件。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/ai-perception-in-unreal-engine?utm_source=chatgpt.com)

另外，视觉变化回调未必每帧执行。项目可以在目标可见期间定期更新最后确认位置，避免保存的始终是第一次发现玩家的位置。

---

# 五、Blackboard（黑板系统）

## 5.1 黑板是什么？

黑板是行为树使用的一套共享数据存储机制。

例如怪物已经发现玩家，感知系统将相关信息写入黑板，行为树读取信息并决定下一步行为。

```mermaid
flowchart LR
    A["感知系统"] --> D["Blackboard"]
    B["仇恨系统"] --> D
    C["战斗系统"] --> D
    D --> E["行为树"]
    D --> F["EQS"]
    D --> G["技能决策"]
```

一个比较完整的怪物黑板可以设计成下面这样。

| Key | 类型 | 中文含义 |
|---|---|---|
| TargetActor | Object | 当前攻击目标 |
| HomeLocation | Vector | 出生位置 |
| PatrolLocation | Vector | 巡逻位置 |
| LastKnownLocation | Vector | 玩家最后确认位置 |
| AttackLocation | Vector | 计划攻击位置 |
| DistanceToTarget | Float | 与目标的距离 |
| HasLineOfSight | Bool | 是否看见玩家 |
| IsInCombat | Bool | 是否处于战斗 |
| CanStartAttack | Bool | 是否允许开始攻击 |
| IsStunned | Bool | 是否处于硬直 |
| IsDead | Bool | 是否死亡 |
| IsReturning | Bool | 是否正在返回 |
| HasAttackToken | Bool | 是否拥有攻击资格 |
| SelectedSkill | Name | 当前选中的技能 |
| AIState | Enum | 当前 AI 状态 |

## 5.2 黑板底层原理

行为树资源与黑板资源通常可以被大量怪物共用。

例如 100 只同类型怪物：

```mermaid
flowchart TD
    A["BT_Enemy<br/>共享行为树资源"] --> B["怪物A 行为树组件"]
    A --> C["怪物B 行为树组件"]
    A --> D["怪物C 行为树组件"]

    E["BB_Enemy<br/>共享黑板结构定义"] --> F["怪物A 黑板数据"]
    E --> G["怪物B 黑板数据"]
    E --> H["怪物C 黑板数据"]

    B --> F
    C --> G
    D --> H
```

- `UBlackboardData` 定义黑板有哪些 Key，以及每个 Key 的类型。
- `UBlackboardComponent` 保存具体 AI 的运行时数据。
- 行为树可以注册黑板数据变化监听。
- 黑板值发生改变后，可以触发行为树重新决策。

默认情况下，每只怪物的黑板运行时数据独立。需要特别注意 `Instance Synced` 等共享配置。

### 黑板应该存储哪些数据？

建议存储 AI 决策真正需要的数据。

例如：

```cpp
Blackboard->SetValueAsObject(
    TEXT("TargetActor"),
    Player
);

Blackboard->SetValueAsBool(
    TEXT("CanStartAttack"),
    true
);
```

完整的技能冷却列表、伤害记录、复杂仇恨数据、角色属性等更适合保存在对应的业务组件中，黑板只保留决策所需的结果。

---

# 六、Behavior Tree（行为树）

行为树是 UE5 怪物 AI 最常用的决策方案之一。

## 6.1 行为树的核心节点

| 节点 | 中文名称 | 作用 |
|---|---|---|
| Root | 根节点 | 行为树入口 |
| Selector | 选择节点 | 尝试多个候选行为 |
| Sequence | 顺序节点 | 按顺序执行一系列行为 |
| Simple Parallel | 简单并行节点 | 主任务与后台分支协同 |
| Task | 任务节点 | 执行具体行为 |
| Decorator | 装饰器 | 判断执行条件 |
| Service | 服务节点 | 周期性更新数据 |

### Selector（选择节点）

从左往右尝试执行。

- 子节点成功，则 Selector 成功。
- 子节点失败，则尝试下一个节点。
- 子节点执行中，则等待执行结果，除非发生中断。

### Sequence（顺序节点）

从左往右依次执行。

- 子节点成功，则继续执行。
- 任意子节点失败，则 Sequence 失败。
- 全部成功，Sequence 才成功。

这是 UE 官方定义的两种核心组合节点语义。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-behavior-tree-node-reference-composites?utm_source=chatgpt.com)

---

## 6.2 设计一棵完整的怪物行为树

```mermaid
flowchart TD
    A["Root"] --> B["Selector 根选择器"]

    B --> C["① 死亡"]
    B --> D["② 硬直或受控"]
    B --> E["③ 脱战返回"]
    B --> F["④ 战斗"]
    B --> G["⑤ 非战斗"]

    C --> C1["执行死亡处理"]
    D --> D1["等待控制结束"]
    E --> E1["MoveTo 出生点"]

    F --> H["Selector 战斗决策"]
    H --> I["释放技能"]
    H --> J["追击玩家"]
    H --> K["战斗走位"]

    G --> L["搜索玩家"]
    G --> M["巡逻"]
    G --> N["待机"]
```

同一个 Selector 下，实际在编辑器中按照从左到右的排列决定优先级。

例如：

| 优先级 | 行为 | 执行条件 |
|---:|---|---|
| 1 | 死亡 | HP ≤ 0 |
| 2 | 硬直 | 命中打断条件 |
| 3 | 返回出生点 | 超出活动范围 |
| 4 | 攻击 | 满足技能释放条件 |
| 5 | 追击 | 目标可见但距离较远 |
| 6 | 搜索 | 丢失视野但还有位置记忆 |
| 7 | 巡逻 | 无有效目标 |

下面可以交互模拟怪物的行为选择。

先改变玩家距离，再勾选「攻击已起手」，然后将玩家距离拉远，最后勾选「受到强打断」，观察行为优先级的变化。







---

## 6.3 UE5 行为树每帧都会从根节点遍历吗？

**这是行为树最重要的面试问题之一。**

UE5 行为树采用 Event-Driven（事件驱动）的设计。

传统的简单行为树实现可能每帧重新遍历整棵树。

UE5 可以通过以下机制减少不必要的重复判断：

- Blackboard Observer（黑板观察者）。
- Decorator Observer Aborts（装饰器观察中断）。
- Task 执行完成通知。
- Service 定时更新。

当黑板数据变化或者任务完成时，行为树根据需要重新搜索执行路径。正在运行的 Task、Service 等仍然可能存在 Tick 或周期性更新。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-tree-in-unreal-engine---overview?utm_source=chatgpt.com)

例如怪物正在巡逻：

```mermaid
sequenceDiagram
    participant P as 感知系统
    participant B as 黑板
    participant T as 行为树
    participant M as 移动任务

    T->>M: 执行巡逻
    P->>B: 设置 TargetActor
    B->>T: 通知目标发生变化
    T->>T: 判断高优先级分支
    T->>M: 中断巡逻
    T->>M: 开始追击玩家
```

---

## 6.4 Observer Aborts（观察中断）

这是实际开发中非常容易引发 Bug 的地方。

| 模式 | 中文含义 | 效果 |
|---|---|---|
| None | 不中断 | 条件变化不主动中断当前任务 |
| Self | 中断自身 | 自身分支条件失效时中断 |
| Lower Priority | 中断低优先级 | 条件成立时抢占右侧低优先级分支 |
| Both | 两者同时生效 | 同时支持上述两类中断 | :chatgpt-content-reference{index="6"}


例如：

```mermaid
flowchart TD
    A["Selector"] --> B["攻击分支"]
    A --> C["追击分支"]
    A --> D["巡逻分支"]

    B --> E["CanStartAttack = true"]
    C --> F["TargetActor 有效"]
    D --> G["随机巡逻"]
```

假设攻击分支的条件是距离小于 200 cm。

### 情况一：None

怪物当前正在执行追击。

玩家已经进入攻击距离，但是当前 MoveTo 任务可能继续执行，直到任务结束才重新选择攻击。

### 情况二：Lower Priority

玩家进入攻击距离，攻击分支可以抢占追击分支。

追击任务被中止，开始攻击。

### 情况三：Self

怪物正在攻击时，玩家离开攻击范围，攻击分支可能被立即中止。

### 情况四：Both

进入攻击范围时抢占低优先级分支。

离开攻击范围时中断攻击分支。

### 动作游戏中的一个经典问题

如果攻击距离条件设置为 `Both`，可能出现以下情况：

1. 玩家进入攻击范围。
2. 怪物开始挥刀。
3. 玩家向后移动。
4. 攻击距离条件失效。
5. 怪物立即取消攻击动画。
6. 怪物再次追击。
7. 玩家靠近，重新播放攻击前摇。

最终玩家看到怪物一直抽搐、反复抬手。

合理方案是将两个条件分开。

| 条件 | 用途 |
|---|---|
| CanStartAttack | 能否开始一次攻击 |
| CanContinueAttack | 当前攻击能否继续执行 |

攻击已经起手之后，通常允许玩家通过走位或闪避让怪物挥空。

常见做法是让攻击准入条件使用 `Lower Priority`，由独立的硬直、死亡等条件管理强制中断，同时检查所有父分支是否存在会意外取消攻击的装饰器。

---

# 七、Task（任务节点）底层原理

## 7.1 Task 的返回状态

C++ 行为树任务通常继承：

```cpp
UBTTaskNode
```

最重要的方法：

```cpp
virtual EBTNodeResult::Type ExecuteTask(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory
) override;
```

主要执行结果：

| 返回值 | 含义 |
|---|---|
| Succeeded | 执行成功 |
| Failed | 执行失败 |
| InProgress | 正在执行 |
| Aborted | 已经中断 |

其中 `Aborted` 主要用于任务中断流程。

---

## 7.2 为什么攻击任务需要返回 InProgress？

一个攻击技能可能持续 1.5 秒。

| 时间 | 动作 |
|---:|---|
| 0.0 秒 | 开始攻击 |
| 0.3 秒 | 前摇 |
| 0.6 秒 | 开启攻击判定 |
| 0.8 秒 | 关闭攻击判定 |
| 1.2 秒 | 后摇 |
| 1.5 秒 | 技能结束 |

假设这样实现：

```cpp
Enemy->PlayAttackMontage();

return EBTNodeResult::Succeeded;
```

那么动画刚开始播放，行为树就认为攻击已经完成。

接下来可能立即开始移动、再次攻击或者执行其他动作。

正确的异步处理方式如下。

```mermaid
sequenceDiagram
    participant B as 行为树
    participant T as 攻击Task
    participant G as 技能系统
    participant A as 动画系统

    B->>T: ExecuteTask
    T->>G: 请求释放技能
    G->>A: 播放攻击蒙太奇
    T-->>B: InProgress
    A->>G: 开启攻击判定
    A->>G: 关闭攻击判定
    A->>G: 动画结束
    G->>T: 技能结束事件
    T->>B: FinishLatentTask
```

UE 的 `ExecuteTask()` 支持返回 `InProgress`，后续通过 `FinishLatentTask()` 完成。异步中断则对应 `FinishLatentAbort()`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/AIModule/BehaviorTree/UBTTaskNode/ExecuteTask?application_version=5.5\&utm_source=chatgpt.com)

---

## 7.3 C++ 实现异步攻击 Task

下面以项目自定义的战斗组件接口为例。假设组件返回有效攻击请求 ID，并保证结束事件在请求返回后触发。

```cpp
UBTTask_Attack::UBTTask_Attack()
{
    NodeName = TEXT("怪物攻击");

    // 每个AI拥有独立的节点实例
    bCreateNodeInstance = true;
}
```

```cpp
EBTNodeResult::Type UBTTask_Attack::ExecuteTask(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory)
{
    AAIController* AI = OwnerComp.GetAIOwner();

    if (!AI)
    {
        return EBTNodeResult::Failed;
    }

    AEnemyCharacter* Enemy =
        Cast<AEnemyCharacter>(AI->GetPawn());

    if (!Enemy)
    {
        return EBTNodeResult::Failed;
    }

    // 获取战斗组件
    CombatComp = Enemy->GetCombatComponent();

    if (!CombatComp.IsValid())
    {
        return EBTNodeResult::Failed;
    }

    // 保存当前行为树组件，使用弱引用
    CachedOwner = &OwnerComp;

    // 监听技能结束
    EndHandle = CombatComp->OnAttackEnded.AddUObject(
        this,
        &UBTTask_Attack::OnAttackEnded
    );

    // 请求释放攻击技能
    AttackID = CombatComp->TryStartAttack();

    if (AttackID == INDEX_NONE)
    {
        CombatComp->OnAttackEnded.Remove(EndHandle);

        return EBTNodeResult::Failed;
    }

    // 等待技能结束
    return EBTNodeResult::InProgress;
}
```

技能结束时：

```cpp
void UBTTask_Attack::OnAttackEnded(
    int32 FinishedID,
    bool bCancelled)
{
    // 防止其他攻击的结束事件误触发
    if (FinishedID != AttackID)
    {
        return;
    }

    if (CombatComp.IsValid())
    {
        CombatComp->OnAttackEnded.Remove(EndHandle);
    }

    AttackID = INDEX_NONE;

    if (CachedOwner.IsValid())
    {
        FinishLatentTask(
            *CachedOwner.Get(),
            bCancelled
                ? EBTNodeResult::Failed
                : EBTNodeResult::Succeeded
        );
    }
}
```

任务被中断时：

```cpp
EBTNodeResult::Type UBTTask_Attack::AbortTask(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory)
{
    if (CombatComp.IsValid())
    {
        // 先解除绑定，防止取消攻击时同步触发结束事件
        CombatComp->OnAttackEnded.Remove(EndHandle);

        // 示例假设该接口可以同步完成取消与清理
        CombatComp->CancelAttack(AttackID);
    }

    AttackID = INDEX_NONE;

    CachedOwner.Reset();

    return EBTNodeResult::Aborted;
}
```

真实项目还需要处理技能拒绝取消、异步取消、任务超时、怪物销毁和其他异常情况。

---

## 7.4 为什么 Task 中不能随便保存成员变量？

**这是 UE5 AI 底层面试高频题。**

默认情况下，原生行为树节点通常会被多个 AI 共享。

例如 100 只怪物都使用同一个行为树资源。

如果在共享 Task 中定义：

```cpp
UPROPERTY()
AActor* CurrentTarget;

float AttackTimer;
```

可能出现：

- 怪物 A 将目标设置为玩家 1。
- 怪物 B 将目标设置为玩家 2。
- 怪物 A 读取时已经变成玩家 2。

这就是共享运行数据导致的逻辑错误。

UE 提供了三种常用方案。

| 方案 | 优点 | 缺点 |
|---|---|---|
| Blackboard | 简单、方便调试 | 不适合大量内部临时数据 |
| NodeMemory | 内存效率高 | 实现更复杂 |
| bCreateNodeInstance | 可以安全使用实例成员 | 增加对象和内存开销 |

Epic 官方文档也明确说明了行为树节点共享、节点实例化及节点内存机制。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/behavior-tree-node-reference-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### NodeMemory 示例

```cpp
// 每只AI独立拥有的任务运行数据
struct FAttackTaskMemory
{
    float StartTime;

    float Duration;

    int32 AttackID;
};
```

```cpp
uint16 UBTTask_Attack::GetInstanceMemorySize() const
{
    return sizeof(FAttackTaskMemory);
}
```

```cpp
EBTNodeResult::Type UBTTask_Attack::ExecuteTask(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory)
{
    // 读取当前AI自己的运行内存
    FAttackTaskMemory* Memory =
        reinterpret_cast<FAttackTaskMemory*>(NodeMemory);

    Memory->StartTime =
        OwnerComp.GetWorld()->GetTimeSeconds();

    Memory->Duration = 1.5f;

    Memory->AttackID = INDEX_NONE;

    // 后续需要通过Tick或者事件完成任务
    return EBTNodeResult::InProgress;
}
```

如果 NodeMemory 使用复杂、非平凡构造的数据结构，还需要正确处理构造、初始化和销毁。

---

# 八、FSM（有限状态机）与怪物状态设计

只有行为树往往难以清晰描述复杂的动作状态，因此实际项目可以结合状态机。

## 8.1 怪物常见状态

```cpp
UENUM(BlueprintType)
enum class EEnemyState : uint8
{
    Idle,           // 待机

    Patrol,         // 巡逻

    Alert,          // 警戒

    Chase,          // 追击

    Attack,         // 攻击

    Dodge,          // 闪避

    HitReact,       // 受击

    Stunned,        // 硬直

    Search,         // 搜索

    ReturnHome,     // 返回出生点

    Dead            // 死亡
};
```

状态流转示意图：

```mermaid
flowchart TD
    A["待机 Idle"] --> B["巡逻 Patrol"]
    B -->|"发现玩家"| C["警戒 Alert"]
    C --> D["追击 Chase"]
    D -->|"进入攻击范围"| E["攻击 Attack"]
    E -->|"攻击结束，目标较远"| D
    E -->|"攻击结束，继续战斗"| F["战斗走位"]
    F --> E

    D -->|"丢失目标"| G["搜索 Search"]
    G -->|"重新发现"| D
    G -->|"搜索超时"| H["返回 ReturnHome"]
    H --> A

    E -->|"受击且允许打断"| I["硬直 Stunned"]
    I -->|"硬直结束"| D

    I -->|"生命归零"| J["死亡 Dead"]
```

图中省略了其他存活状态直接死亡等全局转换。

---

## 8.2 行为树和状态机如何分工？

| 对比 | 行为树 | 状态机 |
|---|---|---|
| 核心职责 | 选择行为 | 管理当前状态 |
| 擅长 | 优先级、条件、行为组合 | 状态生命周期与转换限制 |
| 常见问题 | 现在应该做什么？ | 现在允许做什么？ |
| 典型应用 | 追击、攻击、撤退 | 前摇、攻击、硬直、死亡 |

举一个例子。

行为树判断：

> 玩家距离 150 cm，可以使用重攻击。

状态机判断：

> 当前处于受击硬直，暂时不能释放攻击。

技能系统判断：

> 重攻击技能还剩 2 秒冷却，无法激活。

最终需要由战斗执行系统进行权威校验。

---

## 8.3 为什么复杂怪物需要分层状态机？

如果把所有怪物状态放在同一个枚举中，很容易出现状态爆炸。

例如：

- 移动攻击。
- 空中攻击。
- 霸体攻击。
- 霸体移动攻击。
- 中毒霸体移动攻击。
- 狂暴霸体移动攻击。

更合理的做法是分层管理。

| 状态层 | 状态示例 |
|---|---|
| AI 行为层 | 巡逻、追击、战斗、返回 |
| 动作层 | 待机、移动、攻击、受击 |
| 移动层 | 地面、空中、飞行 |
| 技能阶段层 | 前摇、生效、后摇 |
| 效果层 | 霸体、中毒、冻结、无敌 |

可以借助 GameplayTag 管理可组合状态。

```cpp
State.Combat
State.Attacking
State.Stunned
State.Dead

Status.SuperArmor
Status.Invincible
Status.Frozen

Ability.Attack.Heavy
Ability.Attack.Dash
```

例如一次攻击可以同时存在：

```cpp
State.Combat
State.Attacking
Status.SuperArmor
```

受到普通攻击时扣血，但不进入硬直。

---

## 8.4 StateTree 在怪物 AI 中的作用

StateTree 是 UE5 提供的分层状态逻辑系统。

主要概念如下。

| 概念 | 中文含义 |
|---|---|
| State | 状态 |
| Transition | 状态转换 |
| Enter Condition | 进入条件 |
| Task | 状态任务 |
| Evaluator | 数据评估器 |
| Data Binding | 数据绑定 |

例如：

```mermaid
flowchart TD
    A["Alive 存活"] --> B["非战斗"]
    A --> C["战斗"]

    B --> D["待机"]
    B --> E["巡逻"]

    C --> F["追击"]
    C --> G["攻击"]
    C --> H["防御"]

    G --> I["攻击前摇"]
    G --> J["攻击生效"]
    G --> K["攻击后摇"]
```

当选择到一个叶子状态时，其父级状态也可以保持激活，激活路径上的任务可以共同执行。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-state-tree-in-unreal-engine?utm_source=chatgpt.com)

对于状态层次清晰、转换条件复杂的怪物，可以使用 StateTree 管理高层逻辑。

项目也可以只使用行为树搭配战斗状态组件，无须同时引入所有 AI 技术。

---

# 九、仇恨系统（Threat System）

多人动作游戏非常重要的模块。

假设三名玩家同时攻击一只怪物。

怪物应该攻击谁？

- 距离最近的玩家？
- 伤害最高的玩家？
- 最先攻击自己的玩家？
- 当前血量最低的玩家？
- 使用嘲讽技能的玩家？

这些都需要仇恨系统进行管理。

## 9.1 仇恨表的数据结构

```cpp
struct FThreatEntry
{
    // 仇恨对象
    TWeakObjectPtr<AActor> Target;

    // 累积仇恨
    float ThreatValue = 0.0f;

    // 最近受到该目标攻击的时间
    float LastDamageTime = 0.0f;

    // 最后一次看见目标的时间
    float LastSeenTime = 0.0f;

    // 最后确认的位置
    FVector LastKnownLocation = FVector::ZeroVector;

    // 当前是否可见
    bool bVisible = false;
};
```

```cpp
// 每个目标对应一条仇恨记录
TMap<TWeakObjectPtr<AActor>, FThreatEntry> ThreatMap;
```

使用弱引用可以避免仇恨记录保持已经无须存活的目标对象，同时仍需要定期清理失效记录。

---

## 9.2 仇恨值如何计算？

一个简化的仇恨计算公式：

\[
H =
D\times W_d+
P\times W_p+
T\times W_t+
B
\]

其中：

- \(D\) 为造成的伤害。
- \(P\) 为距离评分。
- \(T\) 为额外的技能仇恨。
- \(B\) 为其他仇恨修正。
- \(W\) 为对应权重。

例如：

| 玩家 | 伤害仇恨 | 距离加成 | 技能仇恨 | 总仇恨 |
|---|---:|---:|---:|---:|
| 玩家 A | 500 | 100 | 0 | 600 |
| 玩家 B | 800 | 20 | 0 | 820 |
| 玩家 C | 300 | 100 | 600 | 1000 |

怪物优先攻击玩家 C。

```cpp
void UThreatComponent::AddThreat(
    AActor* Target,
    float Damage)
{
    if (!IsValid(Target))
    {
        return;
    }

    FThreatEntry& Entry = ThreatMap.FindOrAdd(Target);

    Entry.Target = Target;

    // 根据伤害增加仇恨
    Entry.ThreatValue += Damage * DamageWeight;

    Entry.LastDamageTime =
        GetWorld()->GetTimeSeconds();
}
```

---

## 9.3 如何避免怪物频繁切换攻击目标？

这是仇恨系统的重点。

例如：

| 时间 | 玩家 A 仇恨 | 玩家 B 仇恨 |
|---|---:|---:|
| 第 1 秒 | 100 | 99 |
| 第 2 秒 | 100 | 101 |
| 第 3 秒 | 102 | 101 |
| 第 4 秒 | 102 | 103 |

如果每次都选择仇恨最高的玩家，怪物就会左右转头、不断切换攻击目标。

### 方案一：切换阈值

只有新目标的仇恨超过当前目标一定比例时才切换。

\[
H_{new}>H_{current}\times1.2
\]

```cpp
if (NewThreat > CurrentThreat * 1.2f)
{
    SwitchTarget(NewTarget);
}
```

### 方案二：目标锁定时间

切换目标之后，至少 2 秒内禁止普通切换。

### 方案三：技能期间锁定目标

怪物已经进入攻击前摇时，保存本次技能的目标快照。

即使仇恨发生变化，也不立刻改变本次挥刀方向。

### 方案四：仇恨衰减

长时间没有参与战斗的玩家逐渐降低仇恨。

```cpp
Entry.ThreatValue = FMath::Max(
    0.0f,
    Entry.ThreatValue - DecayRate * DeltaTime
);
```

角色死亡、失效、强制嘲讽等情况可以拥有更高的处理优先级。

---

# 十、NavMesh（导航网格）与怪物寻路

## 10.1 NavMesh 是什么？

NavMesh 是对游戏地图中可行走区域的抽象表示。

UE5 常用的导航方案基于 Recast 和 Detour。

| 模块 | 作用 |
|---|---|
| Recast | 生成导航网格 |
| Detour | 导航数据查询与路径搜索 |
| Detour Crowd | 群体路径跟随与避障 |

地图中的楼梯、地面、斜坡、障碍物，最终会被处理成可供 AI 使用的导航多边形网络。

导航多边形可以关联不同的通行代价，寻路时会尝试寻找代价较低的路径。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/basic-navigation-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 10.2 NavMesh 如何生成？

```mermaid
flowchart TD
    A["地图几何和碰撞数据"] --> B["体素化 Rasterization"]
    B --> C["过滤不可行走区域"]
    C --> D["根据角色半径收缩区域"]
    D --> E["生成连通区域"]
    E --> F["提取区域轮廓"]
    F --> G["生成导航多边形"]
    G --> H["构建导航数据与邻接关系"]
```

主要配置参数：

| 参数 | 中文含义 | 作用 |
|---|---|---|
| Agent Radius | 代理半径 | 决定能否通过狭窄通道 |
| Agent Height | 代理高度 | 决定能否通过低矮区域 |
| Agent Max Slope | 最大坡度 | 决定能否爬坡 |
| Agent Max Step Height | 最大台阶高度 | 决定能否跨越台阶 |
| Cell Size | 水平体素大小 | 影响导航精度 |
| Cell Height | 垂直体素高度 | 影响高度精度 |
| Tile Size | 导航分块大小 | 影响导航构建和更新粒度 |

例如小型怪物能够穿过洞口，大型 Boss 无法穿过，就需要考虑不同尺寸的导航代理配置。

---

## 10.3 A* 寻路算法

NavMesh 上的导航多边形可以抽象成图结构，使用 A* 等图搜索算法进行路径搜索。

核心公式：

\[
F(n)=G(n)+H(n)
\]

| 参数 | 含义 |
|---|---|
| G(n) | 从起点到当前节点的实际代价 |
| H(n) | 当前节点到目标的估计代价 |
| F(n) | 经过当前节点到终点的估计总代价 |

假设存在以下路径。

```mermaid
flowchart LR
    S["起点 S"] -->|"2"| A["A"]
    S -->|"4"| B["B"]
    A -->|"6"| C["C"]
    B -->|"1"| C
    A -->|"10"| T["目标 T"]
    C -->|"2"| T
```

| 路径 | 总代价 |
|---|---:|
| S → A → T | 12 |
| S → A → C → T | 10 |
| S → B → C → T | 7 |

最终选择第三条路径。

获得多边形路径后，还可以通过 Funnel Algorithm（漏斗算法）等方法，利用相邻多边形之间的通道边界，提取更自然的移动路径。

---

## 10.4 MoveTo 底层调用流程

行为树中的 `Move To` 最终需要导航系统和移动组件共同工作。

下面是典型调用关系的简化示意，具体中间函数根据引擎版本和任务实现有所差异。

```mermaid
flowchart TD
    A["UBTTask_MoveTo"] --> B["UAITask_MoveTo / AAIController"]
    B --> C["MoveTo"]
    C --> D["NavigationSystem"]
    D --> E["RecastNavMesh 路径查询"]
    E --> F["FNavigationPath 导航路径"]
    F --> G["PathFollowingComponent"]
    G --> H["FollowPathSegment"]
    H --> I["RequestPathMove 或 RequestDirectMove"]
    I --> J["CharacterMovementComponent"]
    J --> K["移动、碰撞、滑动、台阶处理"]
    K --> L["检查是否到达目标"]
    L -->|"未到达"| G
    L -->|"已到达"| M["通知任务完成"]
```

几个核心职责需要区分。

| 模块 | 主要职责 |
|---|---|
| AIController | 发起移动请求 |
| NavigationSystem | 查询可行路径 |
| PathFollowingComponent | 沿路径移动 |
| CharacterMovement | 执行角色实际移动 |
| Collision | 处理碰撞 |

`AAIController::MoveTo()` 返回的是移动请求提交结果。导航移动组件可以接收方向输入或期望速度请求。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/AIModule/AAIController/MoveTo?application_version=5.5\&utm_source=chatgpt.com)

---

## 10.5 MoveToActor 和 MoveToLocation 的区别

```cpp
// 追踪正在移动的玩家
AIController->MoveToActor(
    TargetActor,
    100.0f
);
```

```cpp
// 移动到固定位置
AIController->MoveToLocation(
    LastKnownLocation,
    100.0f
);
```

| 对比 | MoveToActor | MoveToLocation |
|---|---|---|
| 移动目标 | Actor | FVector |
| 目标位置 | 可以动态跟踪 | 固定位置 |
| 常见用途 | 追击玩家 | 搜索、巡逻、返回 |
| 玩家丢失视觉后 | 容易继续精确追踪 | 可以搜索最后已知位置 |

---

## 10.6 为什么怪物追到玩家附近却不攻击？

一个很常见的项目 Bug。

假设：

| 参数 | 数值 |
|---|---:|
| 怪物胶囊体半径 | 50 cm |
| 玩家胶囊体半径 | 40 cm |
| Acceptable Radius | 150 cm |
| 攻击距离 | 200 cm |

如果开启了：

- Reach Test Includes Agent Radius。
- Reach Test Includes Goal Radius。

简化后的水平到达距离阈值可能达到：

\[
150+50+40=240cm
\]

于是：

- MoveTo 在距离 240 cm 时认为已经到达。
- 战斗系统判断距离大于 200 cm。
- 怪物无法攻击。
- 再次执行 MoveTo，又立即认为到达。

怪物就会站在玩家面前发呆。

UE 的 `Move To` 确实提供了加入自身半径、目标半径、动态目标跟踪和部分路径等设置。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-behavior-tree-node-reference-tasks?utm_source=chatgpt.com)

### 解决方案

统一战斗系统和导航系统对距离的定义。

假如攻击系统使用角色中心距离，可以适当减小移动到达半径，或者关闭额外半径计算。

如果技能关注胶囊体边缘距离，也可以计算：

\[
D_{surface}=\max(0,D_{center}-R_1-R_2)
\]

同时需要检查角色高度差、目标可达性、攻击朝向以及实际武器攻击范围。

---

# 十一、EQS（环境查询系统）

EQS 全称 Environment Query System。

主要用于解决一个问题：

**怪物应该移动到哪个位置，才能更好地完成自己的行为？**

例如：

- 近战怪物应该站在玩家的哪个方向？
- 远程怪物应该在哪个位置射击？
- Boss 应该选择哪个位置进行跳跃攻击？
- 怪物应该躲在哪个掩体后面？
- 多只怪物如何包围玩家？

---

## 11.1 EQS 的三个核心部分

| 模块 | 中文 | 作用 |
|---|---|---|
| Generator | 生成器 | 生成候选点或候选对象 |
| Context | 上下文 | 提供查询参考对象 |
| Test | 测试器 | 过滤和评分 |

EQS 的核心流程是生成候选项，使用上下文作为查询参考，再通过各种测试进行过滤和评分。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/environment-query-system-overview-in-unreal-engine?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["Generator 生成候选位置"] --> B["导航可达性检测"]
    B --> C["距离检测"]
    C --> D["视线检测"]
    D --> E["其他怪物占用检测"]
    E --> F["综合评分"]
    F --> G["选择最佳位置"]
    G --> H["写入 Blackboard"]
    H --> I["MoveTo"]
```

---

## 11.2 近战怪物如何选择攻击位置？

假设玩家周围存在五个候选位置。

| 候选点 | 距离玩家 | 是否可达 | 是否被占用 | 是否有视线 | 综合评分 |
|---|---:|---|---|---|---:|
| A | 150 cm | 是 | 是 | 是 | 低 |
| B | 180 cm | 是 | 否 | 是 | 高 |
| C | 160 cm | 否 | 否 | 是 | 淘汰 |
| D | 300 cm | 是 | 否 | 是 | 中 |
| E | 170 cm | 是 | 否 | 否 | 淘汰 |

最终选择 B。

示例评分公式：

\[
Score =
0.4S_{distance}+
0.3S_{path}+
0.2S_{space}+
0.1S_{angle}
\]

各项先归一化到 0～1。

- \(S_{distance}\) 为与理想攻击距离的匹配程度。
- \(S_{path}\) 为路径成本评分。
- \(S_{space}\) 为周围空间是否充足。
- \(S_{angle}\) 为攻击朝向评分。

应先过滤明显无效的位置，再对有效位置评分。

---

## 11.3 不同类型怪物如何使用 EQS？

| 怪物类型 | 主要位置选择策略 |
|---|---|
| 近战怪物 | 玩家附近且未被占用的位置 |
| 远程怪物 | 保持射程并拥有清晰视线的位置 |
| 刺客怪物 | 玩家侧面或背后 |
| 坦克怪物 | 玩家正面，阻挡玩家移动 |
| 治疗怪物 | 靠近友军并远离玩家 |
| Boss | 适合释放当前技能的区域 |

### 面试重点：EQS 和 NavMesh 有什么区别？

- EQS 负责选择去哪里。
- NavMesh 负责提供可行走区域以及路径查询。
- PathFollowing 负责如何沿路径移动。
- CharacterMovement 负责实际移动和碰撞。

---

# 十二、怪物技能决策系统（Utility AI）

普通怪物只需要简单的条件判断。

```cpp
if (Distance < 200.0f)
{
    NormalAttack();
}
else
{
    Chase();
}
```

但是 Boss 可能拥有几十个技能。

- 普通攻击。
- 连续攻击。
- 突进攻击。
- 范围攻击。
- 防御。
- 闪避。
- 召唤小怪。
- 转阶段技能。
- 大招。
- 反击技能。

如果全部依靠行为树分支判断，将产生大量条件组合。

这时可以引入 Utility AI（效用 AI）进行技能选择。

---

## 12.1 Utility AI 核心原理

为每一个可选技能计算评分，然后根据评分选择技能。

```mermaid
flowchart TD
    A["获取怪物技能列表"] --> B["过滤不可用技能"]
    B --> C["距离评分"]
    B --> D["血量评分"]
    B --> E["目标状态评分"]
    B --> F["历史使用评分"]

    C --> G["计算综合评分"]
    D --> G
    E --> G
    F --> G

    G --> H["选择技能"]
    H --> I["GAS 执行技能"]
```

例如当前玩家距离为 600 cm。

| 技能 | 距离评分 | 状态评分 | 历史评分 | 综合评分 |
|---|---:|---:|---:|---:|
| 普通攻击 | 0 | 0.8 | 1 | 不满足距离 |
| 突进攻击 | 1 | 0.9 | 0.8 | 0.93 |
| 远程攻击 | 0.8 | 0.8 | 0.6 | 0.76 |
| 范围攻击 | 0.2 | 0.5 | 1 | 0.45 |
| 防御 | 0.3 | 0.2 | 1 | 0.41 |

示例采用以下加权公式：

\[
Score=0.5D+0.3S+0.2H
\]

最终选择突进攻击。

---

## 12.2 技能配置数据结构

```cpp
USTRUCT(BlueprintType)
struct FEnemySkillConfig
{
    GENERATED_BODY()

    // 技能标签
    UPROPERTY(EditAnywhere)
    FGameplayTag SkillTag;

    // 技能最小释放距离
    UPROPERTY(EditAnywhere)
    float MinDistance = 0.0f;

    // 技能最大释放距离
    UPROPERTY(EditAnywhere)
    float MaxDistance = 500.0f;

    // 基础权重
    UPROPERTY(EditAnywhere)
    float BaseWeight = 1.0f;

    // 距离评分曲线
    UPROPERTY(EditAnywhere)
    TObjectPtr<UCurveFloat> DistanceCurve;

    // 血量评分曲线
    UPROPERTY(EditAnywhere)
    TObjectPtr<UCurveFloat> HealthCurve;

    // 连续释放惩罚
    UPROPERTY(EditAnywhere)
    float RepeatPenalty = 0.5f;
};
```

---

## 12.3 C++ 实现技能评分

下面采用乘法评分模型，适合某项条件不合适时显著降低总分的场景。

```cpp
float UEnemyDecisionComponent::EvaluateSkill(
    const FEnemySkillConfig& Skill,
    float Distance,
    float HealthPercent)
{
    // 硬性条件过滤
    if (Distance < Skill.MinDistance ||
        Distance > Skill.MaxDistance)
    {
        return 0.0f;
    }

    // 冷却中不能释放
    if (IsSkillOnCooldown(Skill.SkillTag))
    {
        return 0.0f;
    }

    // 基础权重
    float Score = Skill.BaseWeight;

    // 距离评分
    if (Skill.DistanceCurve)
    {
        Score *= Skill.DistanceCurve->GetFloatValue(
            Distance
        );
    }

    // 血量评分
    if (Skill.HealthCurve)
    {
        Score *= Skill.HealthCurve->GetFloatValue(
            HealthPercent
        );
    }

    // 避免连续释放同一技能
    if (Skill.SkillTag == LastSkillTag)
    {
        Score *= Skill.RepeatPenalty;
    }

    return FMath::Max(0.0f, Score);
}
```

通过 `CurveFloat`，策划可以直接配置技能在不同距离下的使用倾向。

例如：

| 玩家距离 | 普攻评分 | 突进评分 | 远程评分 |
|---:|---:|---:|---:|
| 100 | 1.0 | 0.0 | 0.1 |
| 200 | 0.8 | 0.1 | 0.2 |
| 400 | 0.0 | 0.8 | 0.6 |
| 600 | 0.0 | 1.0 | 0.8 |
| 800 | 0.0 | 0.6 | 1.0 |
| 1200 | 0.0 | 0.1 | 0.9 |

---

## 12.4 为什么 Boss 不应该永远选择最高分技能？

如果每次都选择最高分，那么在相似环境下，Boss 可能一直重复同一个最优技能。

可以采用加权随机选择。

\[
P_i=\frac{Score_i}{\sum_{j=1}^{n}Score_j}
\]

例如：

| 技能 | 评分 | 释放概率 |
|---|---:|---:|
| 突进 | 80 | 40% |
| 连击 | 60 | 30% |
| 跳劈 | 40 | 20% |
| 防御 | 20 | 10% |

```cpp
int32 SelectSkillByWeight(
    const TArray<float>& Scores,
    FRandomStream& RandomStream)
{
    float TotalWeight = 0.0f;

    int32 LastValidIndex = INDEX_NONE;

    // 计算总权重
    for (int32 i = 0; i < Scores.Num(); ++i)
    {
        if (Scores[i] > 0.0f)
        {
            TotalWeight += Scores[i];

            LastValidIndex = i;
        }
    }

    if (TotalWeight <= 0.0f)
    {
        return INDEX_NONE;
    }

    // 随机取一个权重位置
    float RandomValue =
        RandomStream.FRand() * TotalWeight;

    for (int32 i = 0; i < Scores.Num(); ++i)
    {
        if (Scores[i] <= 0.0f)
        {
            continue;
        }

        RandomValue -= Scores[i];

        if (RandomValue < 0.0f)
        {
            return i;
        }
    }

    return LastValidIndex;
}
```

常见的技能随机策略还包括：

- 连续技能使用惩罚。
- 技能组公共冷却。
- 最近 N 次技能记录。
- 连招关系加权。
- 特定阶段专属技能。
- 保底技能机制。

---

# 十三、怪物 AI 与 GAS 战斗系统结合

这是动作游戏客户端开发非常重要的一部分。

## 13.1 各系统如何分工？

```mermaid
flowchart TD
    A["行为树"] --> B["决定是否攻击"]
    B --> C["Utility AI 选择技能"]
    C --> D["攻击 Task"]
    D --> E["AbilitySystemComponent"]
    E --> F["GameplayAbility"]

    F --> G["播放 Montage"]
    F --> H["处理技能位移"]
    F --> I["开启攻击判定"]
    F --> J["处理冷却与消耗"]

    I --> K["命中检测"]
    K --> L["GameplayEffect 伤害结算"]
    L --> M["玩家受击"]
    F --> N["EndAbility"]
    N --> D
```

| 模块 | 职责 |
|---|---|
| AI | 判断什么时候攻击 |
| Utility AI | 判断使用什么技能 |
| GAS | 技能激活、冷却、消耗、取消 |
| Montage | 动画播放 |
| AnimNotify | 动作时间点通知 |
| Root Motion | 动画驱动位移 |
| Motion Warping | 动态修正技能位移 |
| Hit Detection | 攻击命中检测 |
| GameplayEffect | 伤害、Buff、属性变化 |

---

## 13.2 AI 如何释放 GAS 技能？

```cpp
bool UEnemyCombatComponent::TryActivateAttack(
    FGameplayTag SkillTag)
{
    if (!AbilitySystemComponent)
    {
        return false;
    }

    // 构造技能标签容器
    FGameplayTagContainer SkillTags;

    SkillTags.AddTag(SkillTag);

    // 请求激活匹配标签的技能
    return AbilitySystemComponent
        ->TryActivateAbilitiesByTag(SkillTags);
}
```

如果标签可能对应多个能力，项目应使用准确的技能映射或 `FGameplayAbilitySpecHandle` 激活指定技能，防止意外激活多个匹配能力。

在 GAS 内部仍然需要考虑：

- 技能是否已经授予。
- 技能是否处于冷却。
- 消耗是否满足。
- 角色是否死亡。
- 是否存在阻止激活的标签。
- 当前技能是否允许被取消。

技能完成后应正确调用 `EndAbility()`，取消流程还需要考虑技能是否允许取消。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-gameplay-abilities-in-unreal-engine?utm_source=chatgpt.com)

---

## 13.3 怪物攻击阶段如何设计？

以 Boss 的重攻击为例。

| 时间 | 阶段 | 主要逻辑 |
|---|---|---|
| 0～0.3 秒 | 起手阶段 | 面向玩家 |
| 0.3～0.6 秒 | 蓄力阶段 | 特效预警、限制转向 |
| 0.6～0.8 秒 | 出招阶段 | 锁定方向、技能位移 |
| 0.8～1.0 秒 | 攻击生效 | 武器轨迹检测 |
| 1.0～1.5 秒 | 后摇阶段 | 玩家反击窗口 |
| 1.5 秒后 | 技能结束 | 重新决策 |

```mermaid
flowchart LR
    A["前摇"] --> B["锁定方向"]
    B --> C["攻击生效"]
    C --> D["后摇"]
    D --> E["重新决策"]

    A -. "允许部分打断" .-> F["受击"]
    C -. "霸体期间" .-> G["继续攻击"]
```

### 为什么怪物的攻击需要方向锁定？

如果怪物攻击过程中始终完全朝向玩家：

- 玩家绕到怪物背后。
- 怪物瞬间旋转 180°。
- 玩家仍然受到攻击。

这种设计会让玩家觉得闪避和走位没有意义。

合理的做法是：

| 阶段 | 转向策略 |
|---|---|
| 攻击前摇 | 允许较快转向 |
| 蓄力阶段 | 限制转向速度 |
| 即将命中 | 锁定方向 |
| 攻击生效 | 保持攻击方向 |
| 后摇 | 限制或禁止转向 |

C++ 示例：

```cpp
// 计算目标方向
FVector Direction =
    Target->GetActorLocation() - GetActorLocation();

Direction.Z = 0.0f;

if (!Direction.IsNearlyZero())
{
    FRotator TargetRotation = Direction.Rotation();

    // 最多每秒旋转180度
    FRotator NewRotation = FMath::RInterpConstantTo(
        GetActorRotation(),
        TargetRotation,
        DeltaTime,
        180.0f
    );

    SetActorRotation(NewRotation);
}
```

实际项目需要统一 `AIController Focus`、CharacterMovement、Root Motion、Motion Warping 对角色旋转的控制，避免多个系统互相覆盖。

---

# 十四、怪物受击、霸体与韧性系统

## 14.1 受击是否应该打断攻击？

怪物受到伤害后，需要进行多种判断。

```mermaid
flowchart TD
    A["受到攻击"] --> B{"是否无敌？"}
    B -->|是| C["忽略伤害"]
    B -->|否| D["计算生命与韧性伤害"]
    D --> E{"是否死亡？"}
    E -->|是| F["死亡处理"]
    E -->|否| G{"韧性是否击破？"}
    G -->|是| H["进入破韧硬直"]
    G -->|否| I{"霸体能否抵抗本次攻击？"}
    I -->|是| J["继续当前动作"]
    I -->|否| K["普通受击"]
```

该流程采用了允许破韧覆盖普通霸体的示例规则，具体优先级由战斗设计决定。

---

## 14.2 霸体和无敌有什么区别？

| 状态 | 是否扣血 | 是否受击硬直 | 是否允许继续攻击 |
|---|---|---|---|
| 普通状态 | 是 | 可能 | 可能被打断 |
| 霸体 | 是 | 通常免疫普通硬直 | 是 |
| 无敌 | 通常否 | 通常否 | 由技能决定 |
| 破韧 | 是 | 进入特殊硬直 | 通常否 |

## 14.3 韧性系统实现

假设 Boss 有以下属性：

```cpp
float MaxPoise = 1000.0f;

float CurrentPoise = 1000.0f;
```

不同攻击造成不同的削韧值。

| 攻击类型 | 生命伤害 | 韧性伤害 |
|---|---:|---:|
| 普通攻击 | 100 | 20 |
| 重攻击 | 250 | 100 |
| 特殊技能 | 500 | 200 |
| 弹反 | 300 | 400 |

```cpp
void UEnemyCombatComponent::ApplyPoiseDamage(
    float Damage)
{
    // 已处于破韧状态，防止重复触发
    if (bPoiseBroken)
    {
        return;
    }

    CurrentPoise = FMath::Clamp(
        CurrentPoise - Damage,
        0.0f,
        MaxPoise
    );

    if (CurrentPoise <= 0.0f)
    {
        bPoiseBroken = true;

        // 取消允许被破韧打断的技能
        CancelCurrentAttack();

        // 进入破韧状态
        EnterStaggerState();
    }
}
```

怪物 AI 在破韧期间暂停正常战斗决策，等待硬直结束，再根据恢复规则重新进入战斗。

---

# 十五、多只怪物如何协同攻击玩家？

**这是动作游戏 AI 极其重要的设计问题，也是中高级面试高频题。**

假设玩家附近有 10 只近战怪物。

如果每只怪物都独立运行以下逻辑：

```cpp
if (CanAttack())
{
    AttackPlayer();
}
```

就可能出现：

- 10 只怪物同时攻击。
- 所有怪物挤到玩家面前。
- 玩家被连续硬直。
- 后排怪物一直推挤前排怪物。
- 玩家无法观察和反应。

通常需要引入 Combat Director（战斗调度器）。

---

## 15.1 攻击令牌机制（Attack Token）

假设战斗调度器规定同一时刻只允许两只近战怪物主动进攻。

```mermaid
flowchart TD
    A["Combat Director<br/>攻击令牌数量 2"] --> B["怪物A 获得令牌"]
    A --> C["怪物B 获得令牌"]
    A --> D["怪物C 等待"]
    A --> E["怪物D 等待"]
    A --> F["怪物E 等待"]

    B --> G["执行攻击"]
    C --> H["执行攻击"]

    D --> I["侧面走位"]
    E --> J["威胁动作"]
    F --> K["保持距离"]
```

当攻击结束时归还令牌，其他怪物可以申请。

```cpp
class UCombatDirectorComponent : public UActorComponent
{
    GENERATED_BODY()

public:

    // 同时允许攻击的怪物数量
    int32 MaxAttackers = 2;

    // 正在攻击的怪物
    TSet<TWeakObjectPtr<AActor>> ActiveAttackers;

    bool RequestAttackToken(AActor* Enemy);

    void ReleaseAttackToken(AActor* Enemy);
};
```

```cpp
bool UCombatDirectorComponent::RequestAttackToken(
    AActor* Enemy)
{
    if (!IsValid(Enemy))
    {
        return false;
    }

    // 清理已经失效的攻击者
    for (auto It = ActiveAttackers.CreateIterator(); It; ++It)
    {
        if (!(*It).IsValid())
        {
            It.RemoveCurrent();
        }
    }

    // 已经拥有令牌
    if (ActiveAttackers.Contains(Enemy))
    {
        return true;
    }

    // 令牌已经用完
    if (ActiveAttackers.Num() >= MaxAttackers)
    {
        return false;
    }

    ActiveAttackers.Add(Enemy);

    return true;
}
```

```cpp
void UCombatDirectorComponent::ReleaseAttackToken(
    AActor* Enemy)
{
    ActiveAttackers.Remove(Enemy);
}
```

令牌需要在以下情况正确归还：

- 攻击结束。
- 攻击激活失败。
- 技能被打断。
- 怪物死亡。
- 怪物脱战。
- 目标发生变化。
- 怪物被回收进对象池。

还可以设置令牌超时回收，避免逻辑异常造成其他怪物永远无法攻击。

---

## 15.2 攻击槽位系统（Attack Slot）

攻击令牌解决有多少只怪物能够攻击。

攻击槽位解决怪物应该站在哪里。

假设以玩家为中心，将周围划分为 8 个位置。

每个位置的角度：

\[
\theta_i=\frac{2\pi i}{N}
\]

位置计算公式：

\[
X_i=P_x+R\cos\theta_i
\]

\[
Y_i=P_y+R\sin\theta_i
\]

其中：

- \(P\) 为玩家位置。
- \(R\) 为包围半径。
- \(N\) 为槽位数量。

C++ 实现：

```cpp
TArray<FVector> GenerateAttackSlots(
    FVector PlayerLocation,
    int32 SlotCount,
    float Radius)
{
    TArray<FVector> Slots;

    if (SlotCount <= 0)
    {
        return Slots;
    }

    Slots.Reserve(SlotCount);

    for (int32 i = 0; i < SlotCount; ++i)
    {
        // 每个槽位的弧度
        float Angle = 2.0f * PI * i / SlotCount;

        FVector Offset(
            FMath::Cos(Angle) * Radius,
            FMath::Sin(Angle) * Radius,
            0.0f
        );

        Slots.Add(PlayerLocation + Offset);
    }

    return Slots;
}
```

获得槽位之后，还需要进行：

1. 投影到 NavMesh。
2. 检查是否存在障碍物。
3. 检查是否可达。
4. 检查是否被其他怪物占用。
5. 根据路径距离和站位偏好分配槽位。
6. 玩家移动一定距离后更新槽位。

需要避免每帧重新分配全部槽位，否则怪物可能持续交换位置、左右横跳。

---

## 15.3 攻击预算系统（Attack Budget）

不同技能对玩家产生的压力不同。

因此还可以将简单的令牌数量扩展为攻击预算。

假设当前战斗预算为 100。

| 攻击类型 | 消耗预算 |
|---|---:|
| 普通攻击 | 20 |
| 重攻击 | 40 |
| 突进攻击 | 50 |
| 远程攻击 | 20 |
| 大范围攻击 | 80 |

允许的组合：

- 两个重攻击加一个普通攻击。
- 一个大范围攻击加一个普通攻击。
- 一个突进攻击加两个远程攻击。

可以根据游戏难度、玩家数量、玩家当前状态以及战斗阶段动态调整预算。

这样能够更精确地控制整个战斗的压力。

---

# 十六、怪物群体避障

即使怪物被分配到不同位置，移动过程中仍可能产生碰撞。

UE5 常见的两种避障方案：

- RVO（Reciprocal Velocity Obstacles，相互速度障碍）。
- Detour Crowd（群体导航与避障）。

## 16.1 RVO 原理

RVO 主要在速度空间中进行避障。

假设两个怪物相向移动。

系统获取：

- 当前怪物速度。
- 其他怪物速度。
- 双方位置。
- 碰撞半径。
- 期望移动方向。

预测未来一段时间内是否可能碰撞，选择更合适的移动速度。

\[
V_{actual}=V_{preferred}+\Delta V
\]

其中：

- \(V_{preferred}\) 为原始期望速度。
- \(\Delta V\) 为避障修正量。

实际 RVO 的速度求解比上述示意公式更复杂。

UE 中可以通过 CharacterMovement 开启。

```cpp
GetCharacterMovement()->bUseRVOAvoidance = true;

GetCharacterMovement()->AvoidanceConsiderationRadius =
    500.0f;
```

## 16.2 Detour Crowd 原理

Detour Crowd 会结合导航路径、局部避障和周围代理信息，对移动进行调整。

可以通过继承：

```cpp
ADetourCrowdAIController
```

或者配置 `UCrowdFollowingComponent` 使用。

| 对比 | RVO | Detour Crowd |
|---|---|---|
| 主要方式 | 局部速度避障 | 路径跟随与群体避障结合 |
| NavMesh 约束 | 避障本身不依赖 NavMesh | 与导航路径结合 |
| 配置难度 | 较低 | 较高 |
| 适用场景 | 少量角色局部避障 | 较多角色协同移动 |
| 注意事项 | 可能偏离导航区域 | 需要合理配置代理数量等参数 |

UE 官方提供这两套避障方案，通常应选择其中一种，避免同时启用导致相互干扰。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-avoidance-with-the-navigation-system-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 高频面试问题

既然有了 RVO，为什么还需要攻击槽位？

因为避障只负责减少移动过程中的碰撞。

它无法决定：

- 谁应该站在玩家正面。
- 谁应该从背后攻击。
- 谁应该保持距离。
- 哪只怪物允许出招。

这些属于更高层的战术决策。

---

# 十七、Boss AI 如何设计？

Boss 与普通怪物的主要区别在于行为阶段、技能组合、战斗节奏以及玩家交互设计更加复杂。

## 17.1 Boss 分阶段系统

例如：

| 阶段 | 血量范围 | 行为 |
|---|---|---|
| 第一阶段 | 100%～70% | 普攻、基础突进 |
| 第二阶段 | 70%～40% | 解锁连招、范围技能 |
| 第三阶段 | 40%～10% | 加快节奏、解锁特殊技能 |
| 狂暴阶段 | 10%～0% | 高频攻击、终结技能 |

```mermaid
flowchart TD
    A["Boss 战斗开始"] --> B["第一阶段"]
    B -->|"HP ≤ 70%"| C["转阶段技能"]
    C --> D["第二阶段"]
    D -->|"HP ≤ 40%"| E["转阶段技能"]
    E --> F["第三阶段"]
    F -->|"HP ≤ 10%"| G["狂暴阶段"]
    G --> H["死亡"]
```

需要考虑：

- 一次受到大量伤害跨越多个阶段。
- 转阶段时是否锁血。
- 是否允许跳过阶段。
- 是否取消当前技能。
- 转阶段期间是否无敌。
- 多人游戏如何同步阶段变化。

---

## 17.2 Boss 连招系统

例如 Boss 有如下连招关系。

```mermaid
flowchart TD
    A["横斩"] --> B{"玩家位置"}
    B -->|"近距离"| C["第二段横斩"]
    B -->|"远距离"| D["突进追击"]
    B -->|"玩家绕后"| E["回旋斩"]

    C --> F{"继续连招？"}
    F -->|"满足条件"| G["重击"]
    F -->|"结束"| H["攻击后摇"]

    D --> H
    E --> H
    G --> H
```

每个技能可以配置后续允许衔接的技能。

```cpp
USTRUCT(BlueprintType)
struct FComboTransition
{
    GENERATED_BODY()

    // 当前技能
    UPROPERTY(EditAnywhere)
    FGameplayTag CurrentSkill;

    // 下一个技能
    UPROPERTY(EditAnywhere)
    FGameplayTag NextSkill;

    // 转换权重
    UPROPERTY(EditAnywhere)
    float Weight = 1.0f;

    // 允许衔接的最小距离
    UPROPERTY(EditAnywhere)
    float MinDistance = 0.0f;

    // 允许衔接的最大距离
    UPROPERTY(EditAnywhere)
    float MaxDistance = 500.0f;
};
```

通过连招窗口触发下一次决策，将技能表现与技能选择分离。

---

## 17.3 Boss 如何实现闪避和反击？

当玩家开始攻击时，Boss 可以根据感知到的攻击信息决定如何应对。

常见方案：

1. 监听玩家攻击产生的战斗事件。
2. 判断玩家距离。
3. 判断玩家朝向。
4. 估算攻击是否能够命中。
5. 判断 Boss 当前状态。
6. 经过反应延迟。
7. 决定闪避、防御或者反击。

例如：

```cpp
if (CanDodge() &&
    IsPlayerAttackThreatening() &&
    IsDodgeCooldownReady())
{
    float Chance = FMath::FRand();

    if (Chance < DodgeProbability)
    {
        RequestDodge();
    }
}
```

为了避免玩家感受到 Boss 在读取输入，需要合理设计反应限制。

| 参数 | 示例数值 |
|---|---:|
| 反应延迟 | 200～500 ms |
| 闪避概率 | 30% |
| 闪避冷却 | 3 秒 |
| 连续闪避次数 | 最多 2 次 |
| 攻击后摇期间 | 禁止闪避 |

这些是战斗体验参数示例，需要结合角色动作速度实际调整。

---

# 十八、怪物脱战与返回系统

动作游戏尤其是开放世界游戏，必须考虑怪物脱战。

## 18.1 常见脱战条件

| 条件 | 示例 |
|---|---|
| 超出出生点距离 | 3000 cm |
| 丢失目标时间过长 | 10 秒 |
| 所有仇恨目标死亡 | 是 |
| 目标进入安全区 | 是 |
| 长时间无法到达目标 | 8 秒 |
| 怪物卡死 | 5 秒 |

## 18.2 为什么要使用出生点判断？

假设系统只判断怪物和玩家之间的距离。

玩家不断向前移动，怪物始终距离玩家 500 cm。

那么玩家就可能把怪物从地图的一端引到另一端。

因此需要同时判断：

```cpp
float DistanceFromHomeSq = FVector::DistSquared2D(
    Enemy->GetActorLocation(),
    HomeLocation
);

if (DistanceFromHomeSq >
    FMath::Square(MaxLeashDistance))
{
    EnterReturnState();
}
```

这种活动范围限制通常称为 Leash（追击边界）。

## 18.3 返回出生点的完整处理

```mermaid
flowchart TD
    A["触发脱战"] --> B["停止战斗决策"]
    B --> C["取消当前技能"]
    C --> D["清理仇恨与攻击令牌"]
    D --> E["进入返回状态"]
    E --> F["MoveTo 出生点"]
    F --> G{"成功到达？"}
    G -->|是| H["恢复配置与巡逻"]
    G -->|否| I["重新寻路或执行卡死恢复"]
    I --> F
```

返回期间需要根据玩法决定是否允许重新进入战斗，以及是否回血、是否无敌。

还要防止玩家在脱战边界反复攻击怪物，导致怪物在返回和追击之间无限切换。

---

# 十九、多人游戏中怪物 AI 如何同步？

对于多人联机动作游戏，通常采用服务器权威架构。

```mermaid
flowchart TD
    A["服务器"] --> B["AIController"]
    B --> C["行为树与感知"]
    C --> D["仇恨与技能决策"]
    D --> E["怪物 Character"]
    E --> F["移动、攻击、伤害结算"]

    F --> G["客户端A"]
    F --> H["客户端B"]
    F --> I["客户端C"]

    G --> J["位置平滑、动画与特效"]
    H --> K["位置平滑、动画与特效"]
    I --> L["位置平滑、动画与特效"]
```

在 UE 常规网络架构中，AIController 在服务器运行，客户端上的怪物通常以模拟代理的形式接收移动数据。[Unreal Python 5.0 (Experimental) documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/AIController?application_version=5.0\&utm_source=chatgpt.com)

## 19.1 哪些数据需要同步？

| 数据 | 是否通常需要同步 |
|---|---|
| 整棵行为树 | 否 |
| 黑板所有数据 | 否 |
| 所有候选技能评分 | 否 |
| 完整的仇恨表 | 否 |
| 完整的寻路路径 | 通常否 |
| 怪物位置和旋转 | 是 |
| 当前生命值 | 是 |
| 关键战斗状态 | 是 |
| 当前释放的技能 | 是 |
| Boss 阶段 | 是 |
| 技能开始时间 | 视同步方案而定 |
| 伤害与死亡结果 | 是 |

核心思路是同步客户端需要呈现的行为结果。

---

## 19.2 为什么客户端不需要运行完整的怪物 AI？

假设服务器和三个客户端分别运行怪物行为树。

可能由于：

- 感知检测时间不同。
- 玩家位置存在网络延迟。
- 随机数不同。
- 客户端帧率不同。
- 寻路结果不同。

导致同一只怪物在不同机器上选择不同的攻击目标和技能。

所以战斗决策一般由服务器统一处理，客户端可以执行不影响权威战斗结果的辅助表现逻辑。

---

## 19.3 如何同步 Boss 攻击技能？

可以设计一份攻击状态数据。

```cpp
USTRUCT()
struct FReplicatedEnemyAttack
{
    GENERATED_BODY()

    // 技能ID
    UPROPERTY()
    int32 SkillID = INDEX_NONE;

    // 本次攻击序号
    UPROPERTY()
    int32 AttackSequence = 0;

    // 服务器开始攻击的时间
    UPROPERTY()
    float ServerStartTime = 0.0f;

    // 攻击目标
    UPROPERTY()
    TObjectPtr<AActor> Target = nullptr;

    // 已锁定的攻击方向
    UPROPERTY()
    FRotator AttackRotation;
};
```

```cpp
UPROPERTY(ReplicatedUsing = OnRep_Attack)
FReplicatedEnemyAttack ReplicatedAttack;
```

客户端收到数据后：

```cpp
void AEnemyCharacter::OnRep_Attack()
{
    AGameStateBase* GS =
        GetWorld()->GetGameState();

    if (!GS)
    {
        return;
    }

    // 获取同步后的服务器时间
    float ServerNow =
        GS->GetServerWorldTimeSeconds();

    // 估算该技能已经播放了多久
    float ElapsedTime = FMath::Max(
        0.0f,
        ServerNow - ReplicatedAttack.ServerStartTime
    );

    // 从对应时间点开始播放动画
    PlayAttackAtTime(
        ReplicatedAttack.SkillID,
        ElapsedTime
    );
}
```

例如攻击动画总长 1.5 秒，客户端收到时已经过去 0.1 秒，可以从对应时间开始播放，降低表现延迟。

实际工程还要处理播放倍率、蒙太奇段落、取消、过期事件、丢失的短暂状态以及中途加入游戏等情况。

如果项目已经使用 GAS 的蒙太奇复制机制，需要统一同步来源，避免重复播放。

---

# 二十、大量怪物 AI 性能优化

假设场景中存在 1000 只怪物。

如果每只怪物每帧都执行：

- 周围玩家搜索。
- 视野射线检测。
- 仇恨值计算。
- 行为树复杂判断。
- EQS 查询。
- 技能评分。
- 寻路请求。
- 骨骼动画更新。

Game Thread 很容易成为性能瓶颈。

---

## 20.1 AI LOD（AI 分级优化）

根据怪物与玩家之间的距离、屏幕可见性、战斗重要性进行分级。

以下为示例配置。

| 等级 | 怪物情况 | 决策更新频率 |
|---|---|---|
| LOD0 | 正在近距离战斗 | 20～30 Hz |
| LOD1 | 附近活跃怪物 | 10 Hz |
| LOD2 | 中距离非战斗怪物 | 2～5 Hz |
| LOD3 | 远距离怪物 | 0.5～1 Hz |
| LOD4 | 极远距离休眠 | 暂停大部分逻辑 |

注意，决策降频、技能时间精度、移动更新频率、碰撞检测频率是不同概念。

即使 AI 每秒只重新决策 10 次，也可以让已经开始的角色移动和攻击正常逐帧执行。

---

## 20.2 分帧更新

假设有 1000 只怪物，需要每 10 帧执行一次某项决策。

如果全部怪物在同一帧更新：

| 帧 | 更新数量 |
|---|---:|
| 第 1 帧 | 1000 |
| 第 2 帧 | 0 |
| 第 3 帧 | 0 |
| 第 10 帧 | 0 |
| 第 11 帧 | 1000 |

这就容易出现周期性卡顿。

可以将怪物分成 10 组。

```cpp
// 为每个怪物分配更新分组
int32 GroupIndex = EnemyID % 10;

// 当前帧需要更新的分组
int32 CurrentGroup = FrameCounter % 10;

if (GroupIndex == CurrentGroup)
{
    UpdateAIDecision();
}
```

理想均匀分组后，每帧只需要更新约 100 只怪物。

对于真正的大规模 AI，建议使用集中调度器维护各个更新分组，直接遍历当前待更新的怪物，减少每帧逐个检查的开销。

---

## 20.3 感知系统优化

### 错误方式

每只怪物每帧使用：

```cpp
UGameplayStatics::GetAllActorsOfClass(...);
```

获取所有玩家或怪物，然后进行大量判断。

### 推荐方式

- 使用 AI Perception 的事件通知。
- 使用空间网格筛选附近对象。
- 使用距离平方。
- 先判断阵营、距离和角度，再进行射线检测。
- 设置每帧检测预算。
- 降低远距离感知频率。
- 限制不必要的感知源注册。

如果 1000 只怪物都需要考虑其他 1000 个对象，直接两两判断可能接近百万次候选比较。

空间划分可以大幅减少需要进一步测试的对象数量。

---

## 20.4 寻路优化

非常重要的一点：

**不要每帧重新发起 MoveTo 请求。**

```cpp
void Tick(float DeltaTime)
{
    // 不推荐
    AIController->MoveToActor(Player);
}
```

频繁提交请求可能造成：

- 旧移动任务被反复终止。
- 重复路径查询。
- 路径跟随状态不断重置。
- 怪物移动抖动。

推荐做法：

- 利用 MoveToActor 的动态目标跟踪能力。
- 玩家位置变化超过阈值后再重新规划固定目的地。
- 路径失效时进行重新查询。
- 对大量寻路请求进行排队。
- 避免远距离怪物持续寻路。
- 对失败的寻路设置重试间隔。

---

## 20.5 EQS 优化

假设：

- 100 只怪物。
- 每只怪物生成 100 个候选点。
- 每个候选点进行一次射线检测。

一轮查询就可能涉及 10000 次射线检测。

优化方式：

1. 减少 Generator 的候选点数量。
2. 优先过滤距离等低成本条件。
3. 仅对剩余候选点进行昂贵检测。
4. 缓存短时间内有效的查询结果。
5. 避免每帧查询。
6. 分帧调度不同怪物的查询。
7. 简单包围场景优先考虑攻击槽位系统。

---

## 20.6 AI 优化总结

| 模块 | 优化方案 |
|---|---|
| 行为树 | 事件驱动、减少高频 Service |
| 感知 | 空间划分、预算控制、降低频率 |
| 黑板 | 减少无意义的数据写入 |
| EQS | 降低查询频率、减少候选点 |
| 寻路 | 避免重复 MoveTo |
| 技能选择 | 决策时机触发、缓存候选技能 |
| 群体避障 | 控制邻居数量和检测半径 |
| 角色移动 | 分级模拟、降低远距离开销 |
| 动画 | Animation Budget、URO、骨骼 LOD |
| 网络 | 相关性过滤、更新频率分级 |
| 大量单位 | Mass Entity、简化代理、集中调度 |

当同屏怪物数量达到数千甚至上万时，需要考虑使用 Mass Entity、简化移动与表现代理等方案，避免每个单位都承担完整 Character、AIController、行为树和骨骼动画的运行成本。

---

# 二十一、商业动作游戏推荐的怪物 AI 架构

如果让我设计一套类似开放世界动作游戏的怪物 AI 系统，会采用以下模块化设计。

```mermaid
flowchart TD
    A["EnemyCharacter"] --> B["EnemyAIController"]
    A --> C["EnemyCombatComponent"]
    A --> D["AbilitySystemComponent"]
    A --> E["EnemyStateComponent"]

    B --> F["PerceptionComponent 感知"]
    B --> G["ThreatComponent 仇恨"]
    B --> H["DecisionComponent 决策"]
    B --> I["PathFollowing 路径跟随"]

    H --> J["BehaviorTree 高层行为"]
    H --> K["UtilityAI 技能选择"]
    H --> L["EQS 战术位置"]

    C --> M["连招与攻击窗口"]
    C --> N["命中与受击处理"]
    C --> O["韧性与霸体"]

    D --> P["GameplayAbility"]
    D --> Q["GameplayEffect"]

    R["CombatDirector 群体调度"] --> H
    S["AIManager 分级更新"] --> B

    T["DataAsset 怪物配置"] --> H
    T --> C
    T --> G
```

## 21.1 各模块职责

| 类名 | 具体职责 |
|---|---|
| AEnemyCharacter | 怪物实体、模型、移动 |
| AEnemyAIController | AI 控制与模块协调 |
| UEnemyThreatComponent | 仇恨表、目标切换 |
| UEnemyDecisionComponent | 技能筛选和评分 |
| UEnemyStateComponent | 战斗状态限制 |
| UEnemyCombatComponent | 攻击流程、连招管理 |
| UAbilitySystemComponent | GAS 技能与效果 |
| UEnemyConfigDataAsset | 怪物配置资源 |
| UCombatDirectorSubsystem | 群体攻击调度 |
| UAIManagerSubsystem | AI LOD 和分帧更新 |

其中组件的归属可以根据怪物是否允许更换控制器、是否使用对象池、数据是否需要复制等因素调整。

## 21.2 不同类型的怪物如何复用？

可以通过数据驱动控制怪物行为。

| 配置 | 剑士怪 | 弓箭怪 | 刺客怪 | Boss |
|---|---:|---:|---:|---:|
| 感知距离 | 1500 | 2500 | 1800 | 4000 |
| 理想攻击距离 | 180 | 1200 | 150 | 350 |
| 闪避概率 | 10% | 20% | 60% | 30% |
| 攻击间隔 | 1.5 秒 | 2 秒 | 1 秒 | 0.8 秒 |
| 追击距离 | 3000 | 3500 | 4000 | 6000 |
| 技能数量 | 3 | 4 | 6 | 20 |
| 是否允许绕后 | 否 | 否 | 是 | 是 |

多种怪物可以共享基础行为树、通用任务和战斗组件，通过配置资产、技能集合和专属子树产生行为差异。

---

# 二十二、UE5 怪物 AI 如何调试？

UE5 提供了非常实用的 Gameplay Debugger。

运行游戏时，默认按键如下。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/ai-debugging-in-unreal-engine?utm_source=chatgpt.com)

| 快捷键 | 功能 |
|---|---|
| `'` | 开启或关闭 AI 调试 |
| 小键盘 0 | 显示 NavMesh |
| 小键盘 1 | 显示 AI 基础信息 |
| 小键盘 2 | 显示行为树与黑板 |
| 小键盘 3 | 显示 EQS |
| 小键盘 4 | 显示感知信息 |

此外还有：

| 工具 | 用途 |
|---|---|
| Behavior Tree Debugger | 查看当前行为树活动路径 |
| Visual Logger | 回放 AI 行为和空间信息 |
| Unreal Insights | 分析 AI CPU 性能开销 |
| EQS Testing Pawn | 测试环境查询 |
| 编辑器 P 键 | 显示导航网格 |

## 常见 Bug 排查

| 问题 | 优先检查 |
|---|---|
| 怪物完全不动 | AIController、AutoPossessAI、行为树启动 |
| 怪物看不见玩家 | 感知配置、阵营过滤、遮挡 |
| 怪物无法寻路 | NavMesh、代理尺寸、目标可达性 |
| 怪物一直追击 | 攻击条件、距离、Service 更新 |
| 怪物站在玩家面前发呆 | Acceptable Radius、攻击距离 |
| 怪物反复抬手 | Observer Aborts、攻击中断条件 |
| 怪物同时攻击同一目标 | 仇恨与群体调度 |
| 多只怪物行为相互影响 | Task 共享成员变量、黑板共享配置 |
| 怪物攻击后行为树卡住 | InProgress 未完成、结束回调丢失 |
| 怪物穿墙追踪 | 丢失视野后仍在跟踪实时 Actor |
| 大量怪物周期性卡顿 | 同帧决策、EQS、寻路请求集中 |
| 怪物死亡后仍然移动 | 移动、技能、行为树未停止 |

---

# 二十三、UE5 怪物 AI 高频面试题及答案

## 1. UE5 中一只怪物的 AI 系统如何设计？★★★★★

**参考回答：**

使用 AIController 控制 Character，通过 AI Perception 获取环境信息，仇恨系统选择攻击目标，Blackboard 保存决策数据，Behavior Tree 进行高层行为决策。

移动方面使用 NavMesh 和 PathFollowingComponent，战斗位置通过 EQS 或攻击槽位选择，复杂技能通过 Utility AI 进行评分，最后由 GAS 执行攻击、冷却和伤害结算。

多人游戏由服务器进行 AI 权威决策，客户端负责移动同步、动画和特效表现。

---

## 2. 行为树和状态机有什么区别？★★★★★

行为树擅长优先级判断、行为组合和条件决策。

状态机擅长管理当前状态、生命周期和状态之间的转换限制。

动作游戏中可以使用行为树决定追击、攻击、撤退等行为，使用状态机管理攻击、硬直、死亡等动作状态。

---

## 3. UE5 行为树每帧都会遍历整棵树吗？★★★★★

不会默认每帧完整遍历。

UE5 行为树采用事件驱动机制，通过黑板变化、装饰器观察中断和任务完成事件触发重新决策。

Task 和 Service 仍然可以按照配置进行 Tick 或周期性更新。

---

## 4. Observer Aborts 有哪几种模式？★★★★★

- None，条件变化不主动中断。
- Self，条件失效时中断自身分支。
- Lower Priority，条件成立时中断低优先级分支。
- Both，同时具备上述两类中断能力。

动作游戏需要特别注意攻击起手后的中断规则，避免怪物反复取消前摇。

---

## 5. 为什么行为树 Task 中不能直接保存运行时变量？★★★★★

因为原生行为树节点默认可能被多个 AI 共享。

直接保存当前目标、技能 ID、计时器等实例数据，可能导致不同怪物相互覆盖。

解决方案包括 Blackboard、NodeMemory 和 `bCreateNodeInstance`。

---

## 6. 如何实现一个异步攻击任务？★★★★★

任务开始时请求技能激活。

激活成功后返回 `InProgress`，监听技能完成或取消事件，收到通知后通过 `FinishLatentTask()` 完成任务。

如果任务被中断，需要取消对应技能、解除事件绑定、清理临时状态，并处理同步或异步中断。

---

## 7. AI 视觉检测如何实现？★★★★★

主要使用：

- 距离平方判断范围。
- 向量点积判断视野夹角。
- 射线检测判断遮挡。
- 感知事件更新目标信息。

大量怪物场景还要通过查询预算、空间划分和分帧更新控制性能。

---

## 8. 如何防止怪物频繁切换攻击目标？★★★★★

通过仇恨值选择目标，同时加入仇恨切换阈值、目标锁定时间、技能期间目标锁定以及仇恨衰减。

目标死亡、失效和强制嘲讽可以绕过普通切换限制。

---

## 9. 如何处理多只怪物同时围攻玩家？★★★★★

可以使用战斗调度器统一管理：

- 攻击令牌控制同时攻击数量。
- 攻击预算控制战斗压力。
- 攻击槽位分配包围位置。
- EQS 选择有效站位。
- RVO 或 Detour Crowd 解决局部避障。
- 等待怪物执行走位、威胁动作和防御。

---

## 10. 如何设计 Boss 技能选择系统？★★★★★

使用行为树管理高层行为，使用 Utility AI 对可用技能进行评分。

首先根据距离、冷却、阶段和状态过滤不可用技能，再根据玩家状态、技能使用历史、战斗环境等进行评分。

最终通过最高分或加权随机选择技能，结合连招关系、攻击节奏和阶段限制进行执行。

---

## 11. EQS 和 NavMesh 的区别是什么？★★★★★

EQS 用于查询和选择合适的位置。

NavMesh 用于表示可行走区域，提供导航路径查询。

例如远程怪物先使用 EQS 选择一个有清晰视线且距离合适的位置，再使用导航系统寻路到达该位置。

---

## 12. 如何解决怪物 AI 攻击时一直旋转的问题？★★★★

为技能的不同阶段配置转向权限和最大转向速度。

前摇阶段允许追踪玩家，接近攻击生效时锁定方向，攻击期间限制 AI Focus 和移动组件的旋转控制。

同时保证 Root Motion 和 Motion Warping 使用统一的攻击目标与方向规则。

---

## 13. 玩家躲到墙后，怪物应该如何处理？★★★★

视觉丢失后停止实时跟踪目标位置，保存最后确认位置，通过 `MoveToLocation` 前往搜索。

如果搜索期间重新感知玩家，则恢复追击；如果搜索超时，则根据仇恨和脱战规则返回出生点。

---

## 14. 多人游戏怪物 AI 为什么放在服务器？★★★★★

服务器统一执行目标选择、技能决策、移动逻辑、伤害判定和状态转换，可以避免不同客户端出现 AI 行为不一致的问题。

客户端接收服务器复制的关键状态，完成怪物移动平滑、技能动画和视觉效果。

---

## 15. 大量怪物 AI 如何优化？★★★★★

从多个层面进行优化：

1. AI LOD，根据重要性分配更新频率。
2. 分帧调度，避免集中更新。
3. 事件驱动行为树，减少无效计算。
4. 感知查询预算和空间划分。
5. 限制寻路与 EQS 查询频率。
6. 降低远距离动画、碰撞和移动开销。
7. 使用网络相关性和更新频率分级。
8. 超大规模场景使用 Mass Entity 或简化模拟方案。

最后通过 Unreal Insights 定位具体瓶颈，针对实际耗时最高的模块进行优化。

---

# 二十四、建议重点掌握的 UE5 AI 源码

如果准备中高级 UE5 动作游戏客户端面试，建议重点阅读以下源码。

| 源码文件 | 核心内容 | 优先级 |
|---|---|---|
| `AIController.cpp` | AI 控制、Possess、MoveTo | ★★★★★ |
| `BehaviorTreeComponent.cpp` | 行为树搜索、执行、中断 | ★★★★★ |
| `BTTaskNode.cpp` | 任务执行与完成 | ★★★★★ |
| `BTTask_MoveTo.cpp` | 行为树移动任务 | ★★★★★ |
| `BTDecorator_Blackboard.cpp` | 黑板条件与观察机制 | ★★★★★ |
| `BlackboardComponent.cpp` | 黑板存储与数据通知 | ★★★★★ |
| `AIPerceptionSystem.cpp` | 感知系统调度 | ★★★★★ |
| `AIPerceptionComponent.cpp` | 感知记录与事件 | ★★★★★ |
| `AISense_Sight.cpp` | 视觉查询与预算 | ★★★★★ |
| `PathFollowingComponent.cpp` | 路径跟随和到达判断 | ★★★★★ |
| `NavigationSystem.cpp` | 导航查询管理 | ★★★★ |
| `RecastNavMesh.cpp` | 导航网格实现 | ★★★★ |
| `EnvQueryManager.cpp` | EQS 查询管理 | ★★★★ |
| `CrowdFollowingComponent.cpp` | 群体导航 | ★★★★ |
| `CharacterMovementComponent.cpp` | 实际角色移动 | ★★★★★ |

主要源码目录：

```text
Engine/Source/Runtime/AIModule/

Engine/Source/Runtime/NavigationSystem/

Engine/Source/Runtime/Navmesh/

Engine/Source/Runtime/Engine/Private/Components/

Engine/Plugins/Runtime/GameplayAbilities/
```

---

# 二十五、总结

对于鸣潮类动作游戏客户端岗位，我最建议重点掌握以下八个方向。

| 顺序 | 核心知识 | 必须能够回答的问题 |
|---:|---|---|
| 1 | AIController | 怪物从创建到运行行为树的全过程 |
| 2 | Behavior Tree | 如何决策、观察中断、异步任务如何执行 |
| 3 | AI Perception | 视觉原理、感知记忆、感知性能 |
| 4 | NavMesh | A* 寻路、MoveTo、路径跟随 |
| 5 | Utility AI | Boss 如何选择技能和连招 |
| 6 | GAS 战斗系统 | 攻击、受击、霸体、技能取消 |
| 7 | 群体战斗 | 攻击令牌、攻击槽位、包围与避障 |
| 8 | AI 性能优化 | 分帧更新、AI LOD、感知和寻路优化 |

**对于中高级动作游戏客户端开发，尤其需要掌握行为决策、动作执行、技能生命周期以及多人怪物协同之间的关系。**

能够搭建一棵追击攻击的行为树属于基础能力。进一步需要解决攻击中断、技能选择、仇恨切换、群体战斗节奏、服务器权威和大规模 AI 性能等实际工程问题。
