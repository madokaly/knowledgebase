# UE5 Actor 生命周期详解

Actor 生命周期（Actor Lifecycle）是 UE5 游戏客户端开发中非常重要的基础知识，也是 **UE C++、游戏框架、组件系统、网络同步、内存管理相关面试的高频考点**。

以《鸣潮》这类动作游戏为例，一个怪物从玩家进入区域到最终被击杀，需要经历：

- 加载角色资源、创建怪物实例。
- 创建碰撞组件、骨骼网格组件、战斗组件。
- 初始化属性、技能、AI、动画。
- 开始运行游戏逻辑。
- 每帧更新移动、战斗和动画。
- 怪物死亡、停止 AI、播放死亡动画。
- 销毁 Actor、释放相关资源。
- GC 回收对象内存。

这些过程涉及 Actor、ActorComponent、UObject、World 等多个系统。

本文按照 **UE5 生命周期原理、底层调用关系、C++ 实现、商业项目应用、面试问题** 展开讲解。源码调用链以 UE5 常见实现为基础，省略部分内部判断，不同引擎版本可能存在细节差异。

---

# 一、Actor 生命周期整体流程

## 1.1 生命周期完整流程图

UE5 中 Actor 主要有三种创建路径。

- **Load From Disk（从磁盘加载）**：提前摆放在关卡中的 Actor。
- **Play In Editor（编辑器运行）**：PIE 模式下从编辑器世界复制 Actor。
- **SpawnActor（动态生成）**：游戏运行过程中创建 Actor。

三种路径最终都会进入组件初始化和 Gameplay 阶段。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-actor-lifecycle?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["Actor 创建或装载"] --> B["关卡加载"]
    A --> C["PIE 世界复制"]
    A --> D["运行时 SpawnActor"]

    B --> E["PostLoad<br>加载完成"]
    C --> F["PostDuplicate<br>复制完成"]
    D --> G["PostActorCreated<br>实例创建完成"]

    G --> H["ExecuteConstruction<br>执行构造流程"]
    H --> I["OnConstruction<br>构造完成"]

    E --> J["PreInitializeComponents<br>组件初始化前"]
    F --> J
    I --> J

    J --> K["InitializeComponent<br>各组件初始化"]
    K --> L["PostInitializeComponents<br>组件初始化完成"]
    L --> M["BeginPlay<br>开始游戏逻辑"]

    M --> N["Tick<br>运行时更新"]
    N --> N

    N --> O["Destroy 或离开世界"]
    O --> P["EndPlay<br>结束游戏逻辑"]

    P --> Q["对象满足回收条件"]
    Q --> R["BeginDestroy"]
    R --> S["IsReadyForFinishDestroy"]
    S --> T["FinishDestroy"]
    T --> U["释放内存"]

    style M fill:#217a52,color:#fff
    style N fill:#2866b1,color:#fff
    style P fill:#b36b20,color:#fff
    style U fill:#a93838,color:#fff
```

上图是主流程示意，省略了 UObject 底层构造、组件注册和网络初始化等细节。Tick 也属于可选阶段。

特别注意，关卡流送导致的 `EndPlay` 并不一定意味着对象马上进入 GC。

---

## 1.2 生命周期常用函数汇总

| 函数 | 中文含义 | 主要用途 | 面试重点 |
|---|---|---|---|
| Constructor | C++ 构造函数 | 设置默认值、创建默认组件 | ★★★★★ |
| PostInitProperties | 属性初始化完成 | UObject 属性初始化 | ★★★ |
| PostLoad | 加载完成 | 修复序列化数据 | ★★★★ |
| PostDuplicate | 复制完成 | 处理复制后的对象 | ★★★ |
| PostActorCreated | Actor 创建完成 | 处理新创建的 Actor | ★★★ |
| OnConstruction | 构造完成 | 根据配置构建 Actor | ★★★★★ |
| OnRegister | 组件注册 | 组件接入世界 | ★★★★ |
| PreInitializeComponents | 组件初始化前 | 准备初始化数据 | ★★★★ |
| InitializeComponent | 组件初始化 | 初始化组件内部逻辑 | ★★★★★ |
| PostInitializeComponents | 组件初始化后 | 建立组件之间的关系 | ★★★★★ |
| BeginPlay | 开始游戏 | 初始化运行时逻辑 | ★★★★★ |
| Tick | 每帧更新 | 持续运行游戏逻辑 | ★★★★★ |
| Destroy | 请求销毁 | 主动销毁 Actor | ★★★★★ |
| EndPlay | 结束游戏 | 清理运行时资源 | ★★★★★ |
| Destroyed | 显式销毁回调 | 处理显式销毁事件 | ★★★★ |
| BeginDestroy | 开始对象销毁 | 底层资源释放 | ★★★★ |
| FinishDestroy | 完成对象销毁 | 最终清理 | ★★★ |

星级代表建议掌握程度，不是实际面试统计数据。

**最需要掌握的是下面这几个阶段。**

> Constructor → OnConstruction → PostInitializeComponents → BeginPlay → Tick → EndPlay → GC

这是运行时动态生成 Actor 的常用记忆方式，预放置 Actor 的加载路径有所不同。

---

# 二、Actor 的底层继承关系

在理解 Actor 生命周期之前，需要先理解 Actor 和 UObject 的关系。

```mermaid
flowchart TD
    A["UObjectBase"] --> B["UObjectBaseUtility"]
    B --> C["UObject"]
    C --> D["AActor"]
    C --> E["UActorComponent"]

    D --> F["APawn"]
    D --> G["AController"]
    D --> H["APlayerState"]

    F --> I["ACharacter"]
    G --> J["APlayerController"]
    G --> K["AAIController"]

    E --> L["USceneComponent"]
    L --> M["UPrimitiveComponent"]
    M --> N["USkeletalMeshComponent"]

    style C fill:#7058b0,color:#fff
    style D fill:#2866b1,color:#fff
```

## 2.1 UObject 负责什么？

`UObject` 是 UE 对象系统的基础类，主要提供：

- Reflection（反射系统）。
- Garbage Collection（垃圾回收）。
- Serialization（序列化）。
- Object Initialization（对象初始化）。
- Class Default Object（类默认对象）。
- 对象引用管理。
- 蓝图交互能力。

## 2.2 AActor 额外负责什么？

`AActor` 在 UObject 的基础上增加了：

- World（游戏世界）管理。
- Level（关卡）管理。
- Component（组件）管理。
- Actor Transform（空间变换，通过根组件实现）。
- Tick（更新调度）。
- Replication（网络复制）。
- BeginPlay、EndPlay 等游戏逻辑生命周期。

因此，一个 Actor 实际上同时拥有三个相关的生命周期。

| 生命周期 | 负责内容 |
|---|---|
| UObject 生命周期 | 对象构造、属性初始化、序列化、GC |
| Actor 生命周期 | 生成、进入世界、运行、离开世界 |
| Component 生命周期 | 组件创建、注册、初始化、运行、注销 |

这三个生命周期会相互穿插。

例如，调用 `Destroy()` 后，Actor 的游戏逻辑可能已经结束，但 UObject 对应的内存仍然存在。

---

# 三、Constructor 构造函数

**面试重要程度：★★★★★**

## 3.1 构造函数什么时候执行？

创建 Actor 对象时，会执行对应的 C++ 构造函数。

```cpp
AMyCharacter::AMyCharacter()
{
    // 设置角色默认属性
    MaxHealth = 100.0f;
    AttackPower = 20.0f;

    // 允许 Actor 注册 Tick
    PrimaryActorTick.bCanEverTick = true;

    // 创建默认战斗组件
    CombatComponent =
        CreateDefaultSubobject<UCombatComponent>(
            TEXT("CombatComponent")
        );

    // 创建默认属性组件
    AttributeComponent =
        CreateDefaultSubobject<UAttributeComponent>(
            TEXT("AttributeComponent")
        );
}
```

构造函数主要适合以下工作：

- 设置属性默认值。
- 创建默认组件。
- 建立组件挂载关系。
- 设置 Tick 默认配置。
- 设置碰撞默认配置。
- 设置网络复制默认配置。

---

## 3.2 为什么构造函数可能执行很多次？

因为 UE 存在一个非常重要的机制。

**CDO（Class Default Object，类默认对象）。**

每个 UObject 派生类都有对应的 CDO，作为这个类的默认属性模板。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/objects-in-unreal-engine?utm_source=chatgpt.com)

假设我们定义一个怪物类：

```cpp
UCLASS()
class AMonster : public ACharacter
{
    GENERATED_BODY()

public:

    AMonster();

    UPROPERTY(EditAnywhere)
    float MaxHealth = 100.0f;

    UPROPERTY(EditAnywhere)
    float AttackPower = 20.0f;
};
```

随后创建一个蓝图子类 `BP_Wolf`，修改默认属性：

- MaxHealth = 500
- AttackPower = 50

其关系如下。

```mermaid
flowchart TD
    A["AMonster C++ 类"] --> B["AMonster CDO<br>生命 100 · 攻击 20"]
    B --> C["BP_Wolf CDO<br>生命 500 · 攻击 50"]

    C --> D["狼实例 A<br>生命上限 500"]
    C --> E["狼实例 B<br>生命上限 500"]
    C --> F["狼实例 C<br>生命上限 500"]

    style B fill:#7058b0,color:#fff
    style C fill:#2866b1,color:#fff
```

创建实例时仍会执行原生构造函数，并通过 UE 的属性初始化机制应用对应模板和默认属性。

因此，构造函数执行时看到的数值，不一定是最终蓝图配置的数值。

### 常见错误

```cpp
AMonster::AMonster()
{
    MaxHealth = 100.0f;

    // 错误风险：此时蓝图覆盖的 MaxHealth
    // 可能还没有应用到当前实例
    CurrentHealth = MaxHealth;
}
```

假设蓝图将 `MaxHealth` 设置为 500，就可能出现当前生命值仍然是 100 的情况。

更合适的做法：

```cpp
void AMonster::PostInitializeComponents()
{
    Super::PostInitializeComponents();

    // 读取最终配置后的属性
    CurrentHealth = MaxHealth;
}
```

以上适用于本地初始化的简单属性。多人游戏中的生命值还需要考虑服务器权威、存档恢复和属性复制。

---

## 3.3 构造函数中为什么不建议 GetWorld？

例如：

```cpp
AMonster::AMonster()
{
    // 危险写法
    APlayerController* PC =
        GetWorld()->GetFirstPlayerController();
}
```

存在以下问题：

- 当前对象可能是 CDO。
- World 可能为空。
- 当前对象可能属于编辑器预览世界。
- PlayerController 可能尚未创建。
- 游戏逻辑尚未开始。
- 其他 Actor 尚未初始化。

构造函数中不要依赖具体的运行时游戏环境。

| 操作 | 构造函数是否推荐 |
|---|---|
| 初始化默认血量 | 推荐 |
| CreateDefaultSubobject | 推荐 |
| SetupAttachment | 推荐 |
| 配置碰撞通道 | 推荐 |
| 配置网络复制 | 推荐 |
| 获取玩家角色 | 不推荐 |
| 获取 GameMode | 不推荐 |
| 启动定时器 | 不推荐 |
| 动态生成怪物 | 不推荐 |
| 激活 GAS 技能 | 不推荐 |
| 启动行为树 | 不推荐 |

---

## 3.4 CreateDefaultSubobject 的作用

```cpp
AMonster::AMonster()
{
    // 创建武器网格组件
    WeaponMesh =
        CreateDefaultSubobject<UStaticMeshComponent>(
            TEXT("WeaponMesh")
        );

    // 将武器挂载到角色右手骨骼插槽
    WeaponMesh->SetupAttachment(
        GetMesh(),
        TEXT("WeaponSocket")
    );

    // 默认关闭武器碰撞
    WeaponMesh->SetCollisionEnabled(
        ECollisionEnabled::NoCollision
    );
}
```

`CreateDefaultSubobject` 用于创建类的默认子对象。

它创建的组件能够参与：

- CDO 默认子对象初始化。
- 蓝图继承。
- 编辑器组件层级显示。
- 属性序列化。
- Actor 组件管理。

### CreateDefaultSubobject 和 NewObject 的区别

| 对比项 | CreateDefaultSubobject | NewObject |
|---|---|---|
| 常用阶段 | 构造函数 | 游戏运行期间 |
| 创建默认子对象 | 支持 | 普通动态对象 |
| 蓝图默认组件继承 | 支持 | 不自动形成默认组件 |
| 运行时动态创建 | 不适合 | 适合 |
| 组件注册 | 由正常 Actor 流程处理 | 通常需要手动注册 |

动态创建组件示例：

```cpp
void AMonster::CreateWeaponComponent()
{
    // 运行时创建组件
    UStaticMeshComponent* NewWeapon =
        NewObject<UStaticMeshComponent>(this);

    if (!NewWeapon)
    {
        return;
    }

    // 设置挂载关系
    NewWeapon->SetupAttachment(
        GetMesh(),
        TEXT("WeaponSocket")
    );

    // 注册到游戏世界
    NewWeapon->RegisterComponent();

    // 保存组件引用
    WeaponMesh = NewWeapon;
}
```

---

# 四、PostInitProperties 属性初始化

**面试重要程度：★★★**

```cpp
virtual void PostInitProperties() override;
```

这是 UObject 层面的生命周期函数。

它发生在 C++ 构造函数执行之后，以及对象基础属性初始化之后，但早于从磁盘进行对象数据反序列化。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/UObject/PostInitProperties?lang=en-US\&utm_source=chatgpt.com)

```cpp
void AMonster::PostInitProperties()
{
    Super::PostInitProperties();

    UE_LOG(
        LogTemp,
        Log,
        TEXT("PostInitProperties: %s"),
        *GetName()
    );
}
```

## 4.1 简化的对象初始化顺序

```mermaid
flowchart TD
    A["分配对象内存"] --> B["执行 C++ Constructor"]
    B --> C["应用模板默认属性和配置"]
    C --> D["PostInitProperties"]
    D --> E{"对象来源"}
    E --> F["磁盘反序列化"]
    E --> G["动态创建流程"]
    F --> H["PostLoad"]
    G --> I["PostActorCreated"]
```

需要注意：

`PostInitProperties` 中依然可能拿不到关卡实例最终保存的属性，因为序列化加载可能尚未完成。

普通 Gameplay 开发很少需要重写这个函数，更多应用于：

- 自定义 UObject 初始化。
- 引擎框架开发。
- 编辑器工具开发。
- 属性初始化调试。

---

# 五、Actor 的三种创建路径

这是 Actor 生命周期最容易混淆的部分。

## 5.1 第一种：Load From Disk（关卡加载）

假设关卡设计师提前在地图中摆放了：

- 怪物出生点。
- 宝箱。
- NPC。
- 机关。
- 场景中的可破坏物体。

这些 Actor 的数据已经保存在关卡资源中。

玩家进入关卡时，UE 加载对应资源，并恢复保存的对象属性。

### 核心调用流程

```mermaid
flowchart TD
    A["UEngine::LoadMap"] --> B["加载关卡 Package"]
    B --> C["创建对象并反序列化"]
    C --> D["PostLoad"]
    D --> E["注册相关组件"]
    E --> F["ULevel::RouteActorInitialize"]
    F --> G["PreInitializeComponents"]
    G --> H["InitializeComponent"]
    H --> I["PostInitializeComponents"]
    I --> J["BeginPlay"]
```

### PostLoad 的用途

```cpp
void AMonster::PostLoad()
{
    Super::PostLoad();

    // 修复旧版本资源中的错误配置
    if (MaxHealth <= 0.0f)
    {
        MaxHealth = 100.0f;
    }
}
```

商业项目中经常用于：

- 旧版本资源数据兼容。
- 序列化数据修复。
- 配置结构升级。
- 历史资源字段迁移。

例如，项目原本使用：

```cpp
float Attack;
```

后续升级为：

```cpp
float PhysicalAttack;
float MagicAttack;
```

可以通过自定义版本号配合 `PostLoad()` 迁移旧资产数据。

### 重点

通过正常运行时 `SpawnActor()` 创建的新 Actor 不会走自身的 `PostLoad()` 加载路径。

---

## 5.2 第二种：PIE（Play In Editor）

在编辑器中点击运行时，常见情况下 UE 会创建新的 PIE 游戏世界，并复制编辑器世界中的关卡 Actor。

```mermaid
flowchart TD
    A["Editor World<br>编辑器世界"] --> B["复制关卡 Actor"]
    B --> C["PIE World<br>游戏运行世界"]
    C --> D["PostDuplicate"]
    D --> E["组件初始化"]
    E --> F["BeginPlay"]
```

为什么需要复制？

假设编辑器中摆放了一只 Boss：

```cpp
Health = 10000;
```

运行时玩家把 Boss 打死：

```cpp
Health = 0;

Destroy();
```

停止 PIE 后，编辑器中的 Boss 仍然应该保持原来的配置。

因此，编辑器中的 Actor 和 PIE 中运行的 Actor 通常是不同的对象实例。

### 实际开发中的相关问题

- PIE 中静态变量没有正确重置。
- 多次进入 PIE 后委托重复绑定。
- 保存了上一次 PIE 世界的 Actor 指针。
- 多人 PIE 中错误获取其他 World 的对象。

这也是 UE 开发中不建议随意使用全局静态 Actor 指针的重要原因。

---

## 5.3 第三种：SpawnActor（运行时动态创建）

动作游戏中最常见的动态对象：

- 技能投射物。
- 运行时刷新的怪物。
- 召唤物。
- 武器。
- 掉落物。
- 技能范围指示器。
- 临时伤害区域。

### C++ 示例

```cpp
void AMonsterSpawner::SpawnMonster()
{
    FActorSpawnParameters SpawnParams;

    // 设置拥有者
    SpawnParams.Owner = this;

    // 设置生成时的碰撞处理方式
    SpawnParams.SpawnCollisionHandlingOverride =
        ESpawnActorCollisionHandlingMethod::
        AdjustIfPossibleButAlwaysSpawn;

    AMonster* Monster =
        GetWorld()->SpawnActor<AMonster>(
            MonsterClass,
            GetActorLocation(),
            GetActorRotation(),
            SpawnParams
        );

    if (IsValid(Monster))
    {
        UE_LOG(
            LogTemp,
            Log,
            TEXT("怪物生成成功")
        );
    }
}
```

### 底层主要调用链

```mermaid
flowchart TD
    A["UWorld::SpawnActor"] --> B["NewObject 创建 Actor"]
    B --> C["Constructor"]
    C --> D["PostInitProperties"]
    D --> E["PostSpawnInitialize"]
    E --> F["PostActorCreated"]
    F --> G["FinishSpawning"]
    G --> H["ExecuteConstruction"]
    H --> I["蓝图构造脚本及 OnConstruction"]
    I --> J["PostActorConstruction"]
    J --> K["PreInitializeComponents"]
    K --> L["InitializeComponent"]
    L --> M["PostInitializeComponents"]
    M --> N{"满足开始游戏条件？"}
    N -->|是| O["DispatchBeginPlay"]
    N -->|否| P["等待世界或网络初始化"]
    P --> O
    O --> Q["BeginPlay"]

    style A fill:#2866b1,color:#fff
    style G fill:#7058b0,color:#fff
    style Q fill:#217a52,color:#fff
```

组件注册会穿插在上述过程中，具体位置和是否具有原生根组件、蓝图组件等有关。

### 面试重点

**PostLoad 和 PostActorCreated 是互斥的创建路径回调。**

| 对比项 | PostLoad | PostActorCreated |
|---|---|---|
| 关卡磁盘加载 | 调用 | 不调用 |
| 运行时 SpawnActor | 不调用 | 调用 |
| 主要用途 | 修复加载数据 | 处理新创建实例 |
| CDO 默认初始化 | 不属于这一 Gameplay 路径 | 不属于这一 Gameplay 路径 |

---

# 六、OnConstruction 构造阶段

**面试重要程度：★★★★★**

## 6.1 OnConstruction 是什么？

```cpp
virtual void OnConstruction(
    const FTransform& Transform
) override;
```

`OnConstruction` 是 Actor 构造流程中的一个回调，与蓝图的 Construction Script（构造脚本）密切相关。

它发生在 `ExecuteConstruction` 的构造流程后段，此时蓝图构造创建的组件通常已经建立。编辑器修改 Actor 时，构造流程还可能重新执行。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/AActor?utm_source=chatgpt.com)

### 示例：根据怪物类型设置模型

```cpp
void AMonster::OnConstruction(
    const FTransform& Transform)
{
    Super::OnConstruction(Transform);

    // 根据编辑器配置更新怪物模型
    if (MonsterMesh)
    {
        GetMesh()->SetSkeletalMesh(MonsterMesh);
    }

    // 根据怪物尺寸设置缩放
    SetActorScale3D(
        FVector(MonsterScale)
    );
}
```

假设关卡设计师在编辑器中修改：

```cpp
MonsterScale = 2.0f;
```

Actor 可以直接更新场景中的预览效果。

---

## 6.2 OnConstruction 什么时候调用？

常见情况包括：

- 在编辑器中拖入一个新的 Actor。
- 修改 Actor 的可编辑属性。
- 在启用相应设置时移动 Actor。
- 蓝图重新编译、重新构造实例。
- 运行时动态 SpawnActor。
- 手动重新执行构造脚本。

对于已经保存在关卡中的 Actor，正常游戏加载时通常直接使用保存的构造结果，不应依赖运行时重新调用 `OnConstruction()`。

---

## 6.3 Constructor 和 OnConstruction 的区别

| 对比项 | Constructor | OnConstruction |
|---|---|---|
| 所属阶段 | C++ 对象构造 | Actor 构造流程 |
| CDO 会执行 | 会 | 通常不会 |
| 可以读取最终实例配置 | 不可靠 | 通常可以 |
| 创建默认组件 | 推荐 | 不推荐使用 CreateDefaultSubobject |
| 编辑器修改属性后重新执行 | 通常不会 | 可能会 |
| 同一实例执行次数 | 构造时一次 | 可能多次 |
| 设置默认属性 | 推荐 | 一般不需要 |
| 生成可视化预览 | 不推荐 | 推荐 |
| 启动战斗逻辑 | 不推荐 | 不推荐 |

---

## 6.4 为什么不建议在 OnConstruction 中执行游戏逻辑？

错误示例：

```cpp
void AMonster::OnConstruction(
    const FTransform& Transform)
{
    Super::OnConstruction(Transform);

    // 错误风险：可能重复注册
    RegisterToMonsterManager();

    // 错误风险：编辑器重建时可能重复执行
    GiveDefaultAbilities();

    // 错误风险：可能产生重复副作用
    SpawnWeapon();
}
```

由于该函数可以反复执行，容易产生：

- 重复创建对象。
- 重复绑定委托。
- 重复添加技能。
- 编辑器卡顿。
- 编辑器世界数据被污染。

建议将它用于根据配置重复构建相同结果的操作。

这种特性叫做 **Idempotency（幂等性）**，即相同输入执行多次后，最终结果保持一致。

---

# 七、ActorComponent 组件生命周期

**面试重要程度：★★★★★**

Actor 生命周期中有很大一部分工作，都在管理组件。

以动作游戏角色为例：

```mermaid
flowchart TD
    A["ACombatCharacter"] --> B["CapsuleComponent<br>胶囊体碰撞"]
    A --> C["SkeletalMeshComponent<br>骨骼模型"]
    A --> D["CharacterMovement<br>角色移动"]
    A --> E["CombatComponent<br>战斗逻辑"]
    A --> F["AbilitySystemComponent<br>技能系统"]
```

这些组件也有独立的生命周期。

## 7.1 组件主要生命周期

```mermaid
flowchart TD
    A["Constructor"] --> B["OnComponentCreated<br>新创建组件"]
    B --> C["RegisterComponent"]
    C --> D["OnRegister"]
    D --> E["按需创建渲染和物理状态"]
    E --> F["InitializeComponent<br>满足初始化条件"]
    F --> G["BeginPlay"]
    G --> H["TickComponent"]
    H --> H
    H --> I["EndPlay"]
    I --> J["UninitializeComponent"]
    J --> K["OnUnregister"]
    K --> L["组件最终销毁"]
```

这是典型的组件创建和完整退出过程。已经加载的组件、动态注册组件以及重新注册组件的实际执行路径可能不同。

---

## 7.2 OnRegister 组件注册

```cpp
void UCombatComponent::OnRegister()
{
    Super::OnRegister();

    UE_LOG(
        LogTemp,
        Log,
        TEXT("战斗组件注册")
    );
}
```

### 什么是组件注册？

组件刚创建完成时，它首先是一个 UObject 实例。

注册后，组件才能按照自身类型接入 World 的相关系统。

例如：

| 组件 | 注册后参与的系统 |
|---|---|
| StaticMeshComponent | 渲染、碰撞 |
| SkeletalMeshComponent | 骨骼渲染、动画、物理 |
| CapsuleComponent | 碰撞检测 |
| AudioComponent | 音频系统 |
| 自定义战斗组件 | 组件更新和运行时管理 |

对于具有渲染和物理能力的组件，注册流程还会按需建立：

- Render State（渲染状态）。
- Physics State（物理状态）。
- Scene Proxy（场景渲染代理）。
- Tick Function（更新任务）。

### 重要区别

**组件创建完成，不代表组件已经注册。**

```cpp
UStaticMeshComponent* Mesh =
    NewObject<UStaticMeshComponent>(this);

// 此时已经创建 UObject
// 但还没有完成组件注册

Mesh->RegisterComponent();

// 现在接入 World
```

### OnRegister 可能执行多次

例如：

```cpp
Component->UnregisterComponent();

Component->RegisterComponent();
```

组件会重新注册，因此 `OnRegister()` 不适合无条件执行一次性业务初始化。

---

# 八、PreInitializeComponents

**面试重要程度：★★★★**

```cpp
virtual void PreInitializeComponents() override;
```

Actor 即将开始初始化所属组件时调用。

```cpp
void AMonster::PreInitializeComponents()
{
    Super::PreInitializeComponents();

    // 提前准备组件初始化需要的数据
    if (CombatComponent)
    {
        CombatComponent->SetInitialConfig(
            MonsterConfig
        );
    }
}
```

例如一个怪物拥有三个组件：

- 属性组件。
- 技能组件。
- AI 组件。

这三个组件都需要读取怪物配置。

可以在此阶段提前把配置传递给组件，然后由各组件在自己的初始化阶段消费。

```mermaid
flowchart TD
    A["PreInitializeComponents"] --> B["准备 MonsterConfig"]
    B --> C["属性组件初始化"]
    B --> D["技能组件初始化"]
    B --> E["AI 组件初始化"]
    C --> F["PostInitializeComponents"]
    D --> F
    E --> F
```

图中分支表示数据依赖关系，不表示这些组件一定并行执行。

---

# 九、InitializeComponent 组件初始化

**面试重要程度：★★★★★**

注意函数名称。

```cpp
UActorComponent::InitializeComponent()
```

它是组件的函数。

Actor 本身对应的是：

```cpp
AActor::PreInitializeComponents()

AActor::PostInitializeComponents()
```

## 9.1 示例

```cpp
UCombatComponent::UCombatComponent()
{
    // 明确要求引擎调用 InitializeComponent
    bWantsInitializeComponent = true;

    // 战斗组件暂时不需要每帧更新
    PrimaryComponentTick.bCanEverTick = false;
}
```

```cpp
void UCombatComponent::InitializeComponent()
{
    Super::InitializeComponent();

    // 获取所属角色
    OwnerCharacter =
        Cast<ACharacter>(GetOwner());

    // 初始化连招状态
    CurrentComboIndex = 0;

    // 清空命中记录
    HitActors.Reset();

    // 初始化战斗状态
    bIsAttacking = false;
}
```

## 9.2 为什么 InitializeComponent 没有执行？

这是一个常见开发问题。

需要满足几个基本条件：

- 组件已经注册。
- 组件进入初始化流程。
- `bWantsInitializeComponent` 为 true。

Epic 官方 API 明确指出，组件需要完成注册并请求初始化，才会执行此回调。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/UActorComponent/InitializeComponent?utm_source=chatgpt.com)

## 9.3 InitializeComponent 和 BeginPlay 的区别

| 对比项 | InitializeComponent | BeginPlay |
|---|---|---|
| 主要目的 | 组件内部初始化 | 开始运行游戏逻辑 |
| 执行时间 | 较早 | 较晚 |
| 依赖其他 Actor 已开始游戏 | 不应该 | 同样不能默认保证 |
| 初始化内部数据 | 推荐 | 可以 |
| 建立组件基础缓存 | 推荐 | 可以 |
| 启动持续游戏逻辑 | 通常不推荐 | 推荐 |

---

# 十、PostInitializeComponents

**面试重要程度：★★★★★**

这是实际 UE C++ 项目中非常有用的一个生命周期函数。

```cpp
virtual void PostInitializeComponents() override;
```

它在 Actor 所属组件完成应有的初始化流程之后调用。

## 10.1 为什么需要它？

假设角色拥有以下组件：

- `UCombatComponent`
- `UAttributeComponent`
- `UEquipmentComponent`

战斗组件需要访问属性组件和装备组件。

如果直接在各组件的 `InitializeComponent()` 中相互依赖，就容易出现初始化顺序问题。

例如：

```cpp
void UCombatComponent::InitializeComponent()
{
    Super::InitializeComponent();

    // 风险：属性组件可能尚未完成自身初始化
    float Attack =
        AttributeComponent->GetAttackPower();
}
```

更稳妥的方式是让各组件首先完成自己的内部初始化，再由 Actor 统一建立组件之间的关系。

```cpp
void ACombatCharacter::PostInitializeComponents()
{
    Super::PostInitializeComponents();

    if (CombatComponent && AttributeComponent)
    {
        // 建立战斗组件与属性组件的关系
        CombatComponent->SetAttributeComponent(
            AttributeComponent
        );
    }

    if (CombatComponent && EquipmentComponent)
    {
        // 建立战斗组件与装备组件的关系
        CombatComponent->SetEquipmentComponent(
            EquipmentComponent
        );
    }
}
```

### 推荐的职责划分

```mermaid
flowchart TD
    A["Constructor<br>创建默认组件"] --> B["InitializeComponent<br>初始化组件内部数据"]
    B --> C["PostInitializeComponents<br>建立组件之间的关系"]
    C --> D["BeginPlay<br>启动游戏逻辑"]
```

## 10.2 PostInitializeComponents 和 BeginPlay 的区别

| 对比项 | PostInitializeComponents | BeginPlay |
|---|---|---|
| 执行时间 | 更早 | 更晚 |
| 所属组件初始化流程 | 已完成 | 已完成 |
| 游戏已经正式开始 | 不一定 | 当前 Actor 开始运行 |
| 其他 Actor 已完成 BeginPlay | 不保证 | 不保证 |
| 网络依赖数据已完全就绪 | 不保证 | 不保证 |
| 适合组件之间建立关联 | 非常适合 | 可以 |
| 适合启动运行时任务 | 视情况 | 推荐 |

另外，`PostInitializeComponents()` 还可能在某些编辑器预览环境中执行。

如果里面包含只允许实际游戏运行的逻辑，可以判断：

```cpp
if (GetWorld() && GetWorld()->IsGameWorld())
{
    // 实际游戏世界中的初始化逻辑
}
```

---

# 十一、BeginPlay 开始游戏

**面试重要程度：★★★★★**

```cpp
virtual void BeginPlay() override;
```

这是最常用的 Actor 生命周期回调之一。

```cpp
void AMonster::BeginPlay()
{
    Super::BeginPlay();

    // 注册怪物管理系统
    RegisterMonster();

    // 初始化运行时状态
    InitializeCombatState();

    // 绑定事件
    BindCombatEvents();

    // 启动游戏逻辑
    StartMonsterLogic();
}
```

对于已经存在于关卡中的 Actor，通常在 World 开始游戏阶段调用。

对于运行过程中动态创建的 Actor，满足条件时会在 Spawn 流程中直接调用。

---

## 11.1 BeginPlay 的底层调用关系

关卡启动时典型的服务器或单机调用关系：

```mermaid
flowchart TD
    A["UWorld::BeginPlay"] --> B["AGameModeBase::StartPlay"]
    B --> C["AGameStateBase::HandleBeginPlay"]
    C --> D["AWorldSettings::NotifyBeginPlay"]
    D --> E["遍历关卡中的 Actor"]
    E --> F["AActor::DispatchBeginPlay"]
    F --> G["AActor::BeginPlay"]
    G --> H["组件 BeginPlay"]
    H --> I["ReceiveBeginPlay<br>蓝图 Event BeginPlay"]
```

网络客户端开始游戏的触发方式有所不同，例如通过 GameState 的复制状态进入对应流程。

运行时生成的 Actor 又可以通过自身的生成流程调用 `DispatchBeginPlay()`。

---

## 11.2 Actor 和 Component 谁先执行 BeginPlay？

这是一个非常经典的面试问题。

考虑下面的代码：

```cpp
void AMonster::BeginPlay()
{
    UE_LOG(
        LogTemp,
        Log,
        TEXT("1. Actor BeginPlay 前")
    );

    Super::BeginPlay();

    UE_LOG(
        LogTemp,
        Log,
        TEXT("4. Actor BeginPlay 后")
    );
}
```

组件：

```cpp
void UCombatComponent::BeginPlay()
{
    Super::BeginPlay();

    UE_LOG(
        LogTemp,
        Log,
        TEXT("2. Component BeginPlay")
    );
}
```

蓝图 Event BeginPlay 中打印：

```text
3. Blueprint BeginPlay
```

典型执行顺序为：

| 顺序 | 执行内容 |
|---|---|
| 1 | Actor C++ 中 Super::BeginPlay 之前的代码 |
| 2 | Component BeginPlay |
| 3 | Blueprint Event BeginPlay |
| 4 | Actor C++ 中 Super::BeginPlay 之后的代码 |

原因是原生 `AActor::BeginPlay()` 内部负责分发组件的 BeginPlay，并调用蓝图对应的 `ReceiveBeginPlay()`。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/UActorComponent/BeginPlay?utm_source=chatgpt.com)

简化源码逻辑：

```cpp
// 教学伪代码，省略实际引擎中的状态和异常检查

void AActor::BeginPlay()
{
    // 设置生命周期相关状态
    RegisterAllActorTickFunctions(true, false);

    // 获取 Actor 所属组件
    TArray<UActorComponent*> Components;
    GetComponents(Components);

    for (UActorComponent* Component : Components)
    {
        if (Component->IsRegistered() &&
            !Component->HasBegunPlay())
        {
            // 调用组件 BeginPlay
            Component->BeginPlay();
        }
    }

    // 调用蓝图 Event BeginPlay
    ReceiveBeginPlay();

    // 标记 Actor 已经开始游戏
}
```

### 重要结论

如果你的蓝图 BeginPlay 需要读取某个 C++ 初始化变量，下面这种写法可能产生问题。

```cpp
void AMonster::BeginPlay()
{
    Super::BeginPlay();

    // 蓝图 BeginPlay 可能已经执行过
    CurrentHealth = MaxHealth;
}
```

更推荐提前初始化：

```cpp
void AMonster::PostInitializeComponents()
{
    Super::PostInitializeComponents();

    CurrentHealth = MaxHealth;
}
```

这样组件和蓝图在 BeginPlay 中都可以读取初始化结果。

---

## 11.3 不同 Actor 的 BeginPlay 谁先执行？

例如：

```cpp
APlayerCharacter
AMonsterManager
AWeaponManager
ABoss
```

不能依赖它们之间存在固定的业务初始化顺序。

错误示例：

```cpp
void ABoss::BeginPlay()
{
    Super::BeginPlay();

    // Manager 对象可能已存在
    // 但其 BeginPlay 初始化逻辑可能尚未执行
    MonsterManager->RegisterBoss(this);
}
```

### 商业项目常用解决方式

#### 方案一：使用 Subsystem

例如：

- `UGameInstanceSubsystem`
- `UWorldSubsystem`
- `ULocalPlayerSubsystem`

由明确的框架生命周期管理服务，各 Actor 在符合条件时注册。

#### 方案二：事件通知

```cpp
if (Manager->IsInitialized())
{
    InitializeBoss();
}
else
{
    Manager->OnInitialized.AddUObject(
        this,
        &ABoss::InitializeBoss
    );
}
```

#### 方案三：显式初始化阶段

```mermaid
flowchart TD
    A["Actor 创建完成"] --> B["组件初始化完成"]
    B --> C["配置数据就绪"]
    C --> D["外部依赖就绪"]
    D --> E["进入可战斗状态"]
```

大型项目通常会在 UE 原有生命周期上增加自己的业务初始化状态。

不建议简单使用 `Delay(0.1)` 或等待一帧来解决初始化依赖，因为设备性能、资源加载和网络环境都可能改变时序。

---

# 十二、SpawnActorDeferred 延迟生成

**面试重要程度：★★★★★**

这是战斗技能系统、怪物生成系统中非常实用的一个功能。

## 12.1 普通 SpawnActor 存在的问题

假设玩家释放一个火球技能。

```cpp
AFireBall* FireBall =
    GetWorld()->SpawnActor<AFireBall>(
        FireBallClass,
        SpawnLocation,
        SpawnRotation
    );

if (IsValid(FireBall))
{
    FireBall->Damage = 120.0f;
}
```

火球的 BeginPlay：

```cpp
void AFireBall::BeginPlay()
{
    Super::BeginPlay();

    // 在开始运行时缓存伤害
    CachedDamage = Damage;
}
```

假设火球默认伤害为：

```cpp
float Damage = 10.0f;
```

那么 `CachedDamage` 最终是多少？

在已经开始游戏、能够立即执行 BeginPlay 的普通生成路径中，答案是 **10**。

原因是 `SpawnActor()` 返回之前，火球可能已经完成 BeginPlay。[Epic Developer Community Forums](https://forums.unrealengine.com/t/need-an-event-for-spawnactordeferred/1868167?utm_source=chatgpt.com)

后续设置 `Damage = 120` 时，之前缓存的 `CachedDamage` 不会自动更新。

---

## 12.2 使用 SpawnActorDeferred 解决

```cpp
void ACombatCharacter::SpawnFireBall()
{
    FTransform SpawnTransform(
        GetActorRotation(),
        GetActorLocation()
    );

    // 第一步：创建尚未完成构造流程的 Actor
    AFireBall* FireBall =
        GetWorld()->SpawnActorDeferred<AFireBall>(
            FireBallClass,
            SpawnTransform,
            this,   // Owner，拥有者
            this,   // Instigator，攻击发起者
            ESpawnActorCollisionHandlingMethod::
            AlwaysSpawn
        );

    if (!IsValid(FireBall))
    {
        return;
    }

    // 第二步：提前设置本次技能参数
    FireBall->Damage = 120.0f;
    FireBall->SkillID = 1001;
    FireBall->AttackSource = this;

    // 第三步：继续构造流程
    FireBall->FinishSpawning(SpawnTransform);
}
```

`SpawnActorDeferred()` 会暂缓后续构造流程，让调用方提前设置参数。调用 `FinishSpawning()` 后再继续执行构造和初始化。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/UWorld/SpawnActorDeferred?utm_source=chatgpt.com)

假设构造脚本不会覆盖传入的 Damage，下面可以调整技能伤害，观察两种生成方式在 BeginPlay 中读取到的结果。



## 12.3 为什么延迟生成适合战斗系统？

因为技能投射物通常需要携带很多运行时参数：

- 攻击者。
- 技能 ID。
- 技能等级。
- 伤害倍率。
- 元素属性。
- 目标位置。
- 初始速度。
- 阵营信息。
- GameplayEffectSpec。
- 暴击参数。

这些数据可能在构造脚本、组件初始化或者 BeginPlay 中就需要使用。

延迟生成提供了一个提前注入数据的机会。

需要注意，延迟生成阶段已经执行了 C++ 构造函数，蓝图创建的组件则可能尚未存在。通常应在同一段同步逻辑中完成参数设置和 `FinishSpawning()`。

---

## 12.4 蓝图中的 Expose On Spawn

在 C++ 中定义：

```cpp
UPROPERTY(
    EditAnywhere,
    BlueprintReadWrite,
    meta = (ExposeOnSpawn = "true")
)
float Damage = 10.0f;
```

对应蓝图的 Spawn Actor 节点就能够直接传入 Damage。

底层思路与延迟生成类似，先创建未完成构造的 Actor，设置暴露的属性，再完成生成流程。

---

# 十三、Tick 每帧更新

**面试重要程度：★★★★★**

## 13.1 Tick 是什么？

Tick 是 UE 的运行时更新机制。

```cpp
void AMonster::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    UpdateCombat(DeltaTime);

    UpdateTarget(DeltaTime);
}
```

`DeltaTime` 表示本次更新经过的时间，单位为秒。

例如在每帧更新的情况下：

- 60 FPS 时约为 0.0167 秒。
- 30 FPS 时约为 0.0333 秒。
- 120 FPS 时约为 0.0083 秒。

### 正确的移动计算

```cpp
FVector Offset =
    GetActorForwardVector()
    * MoveSpeed
    * DeltaTime;

AddActorWorldOffset(Offset, true);
```

如果不乘 `DeltaTime`，移动速度就可能受到帧率影响。

---

## 13.2 Actor 是如何开启 Tick 的？

```cpp
AMonster::AMonster()
{
    // 是否允许使用 Actor Tick
    PrimaryActorTick.bCanEverTick = true;

    // 初始是否启用
    PrimaryActorTick.bStartWithTickEnabled = true;

    // 设置更新间隔
    PrimaryActorTick.TickInterval = 0.1f;
}
```

运行时控制：

```cpp
// 关闭 Tick
SetActorTickEnabled(false);

// 开启 Tick
SetActorTickEnabled(true);

// 调整更新间隔
SetActorTickInterval(0.2f);
```

---

## 13.3 Tick 底层原理

UE 并非简单地遍历所有 Actor 并逐个调用 Tick。

它有一套专门的 Tick 调度系统。

主要涉及：

- `FTickFunction`：更新任务基础结构。
- `FActorTickFunction`：Actor 更新任务。
- `FActorComponentTickFunction`：组件更新任务。
- `FTickTaskManager`：Tick 任务管理。
- `TickGroup`：更新分组。
- `TickPrerequisite`：更新前置依赖。

### 简化调用关系

```mermaid
flowchart TD
    A["UWorld::Tick"] --> B["TickTaskManager"]
    B --> C["处理 Tick 分组和依赖"]
    C --> D["FActorTickFunction"]
    C --> E["FActorComponentTickFunction"]

    D --> F["AActor::TickActor"]
    F --> G["AActor::Tick"]

    E --> H["UActorComponent::TickComponent"]
```

Actor 和 Component 可以分别注册自己的 Tick 任务。

---

## 13.4 TickGroup 更新分组

游戏逻辑、物理模拟、动画、碰撞检测之间存在执行顺序要求。

UE 通过 TickGroup 来控制这些任务的相对执行阶段。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/actor-ticking-in-unreal-engine?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["TG_PrePhysics<br>物理模拟前"] --> B["TG_StartPhysics<br>开始物理"]
    B --> C["TG_DuringPhysics<br>物理模拟期间"]
    C --> D["TG_EndPhysics<br>结束物理"]
    D --> E["TG_PostPhysics<br>物理模拟后"]
    E --> F["TG_PostUpdateWork<br>后期更新"]
```

常用分组：

- `TG_PrePhysics`：移动输入、物理前的逻辑。
- `TG_DuringPhysics`：不依赖本帧最终物理结果的任务。
- `TG_PostPhysics`：需要读取本帧物理结果的检测。
- `TG_PostUpdateWork`：较晚执行的表现逻辑。

### 动作游戏中的实际案例

假设角色挥动武器：

1. 角色更新移动。
2. 骨骼动画更新。
3. 获取武器 Socket 位置。
4. 执行 Sphere Sweep 武器轨迹检测。
5. 计算命中结果。

如果第三步发生在骨骼更新之前，就可能读取上一帧的武器位置，导致攻击判定滞后。

可以根据具体动画和物理更新策略设置依赖：

```cpp
// 武器检测组件等待角色骨骼组件的 Tick
WeaponTraceComponent
    ->AddTickPrerequisiteComponent(
        GetMesh()
    );
```

```cpp
// 需要读取物理模拟完成后的结果时
PrimaryComponentTick.TickGroup =
    TG_PostPhysics;
```

对于并行动画、骨骼刷新和物理混合场景，还需要确认最终骨骼姿态实际完成的时间。

---

## 13.5 关闭 Actor Tick，组件还会 Tick 吗？

**会，前提是该组件自身的 Tick 仍然处于启用状态，并满足调度条件。**

例如：

```cpp
SetActorTickEnabled(false);
```

这通常只会关闭 Actor 自身的主 Tick。

以下组件仍然可能继续更新：

- CharacterMovementComponent。
- SkeletalMeshComponent。
- 自定义 CombatComponent。
- ProjectileMovementComponent。

因为它们拥有独立的 TickFunction。

如果希望同时关闭组件：

```cpp
CombatComponent->SetComponentTickEnabled(false);

GetMesh()->SetComponentTickEnabled(false);

GetCharacterMovement()
    ->SetComponentTickEnabled(false);
```

具体项目中还需要考虑动画、移动同步和物理模拟是否允许停止。

---

## 13.6 大量怪物如何优化 Tick？

假设开放世界中存在 1000 个怪物 Actor。

如果每个怪物每帧都执行：

- 目标搜索。
- AI 决策。
- 距离检测。
- 路径规划。
- 视线检测。
- 技能选择。

CPU 开销就会非常大。

常用优化方式是分级更新。

例如：

- **近距离战斗怪物**：每帧更新必要战斗逻辑。
- **中距离怪物**：每 0.1 秒更新部分 AI。
- **远距离怪物**：每 0.5～1 秒更新简化状态。
- **超远距离怪物**：关闭非必要 Tick 或进入休眠。

```cpp
void AMonster::UpdateTickLOD(float Distance)
{
    if (Distance < 2000.0f)
    {
        // 20 米以内
        SetActorTickEnabled(true);
        SetActorTickInterval(0.0f);
    }
    else if (Distance < 5000.0f)
    {
        // 20～50 米
        SetActorTickEnabled(true);
        SetActorTickInterval(0.1f);
    }
    else
    {
        // 超过 50 米
        SetActorTickEnabled(false);
    }
}
```

上述距离属于示例参数。

如果关闭了 Actor 自己的 Tick，需要由外部管理器、空间系统或其他独立更新机制负责重新唤醒。

---

# 十四、Destroy 销毁 Actor

**面试重要程度：★★★★★**

## 14.1 如何销毁 Actor？

```cpp
Destroy();
```

或者：

```cpp
if (IsValid(TargetActor))
{
    TargetActor->Destroy();
}
```

还可以设置生命周期：

```cpp
// 5 秒后销毁
SetLifeSpan(5.0f);
```

```cpp
// 取消已有的生命周期倒计时
SetLifeSpan(0.0f);
```

`SetLifeSpan(0)` 的含义是清除生命周期定时器。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/AActor/SetLifeSpan?utm_source=chatgpt.com)

---

## 14.2 Destroy 底层做了什么？

调用：

```cpp
Monster->Destroy();
```

典型显式销毁路径涉及：

```mermaid
flowchart TD
    A["AActor::Destroy"] --> B["UWorld::DestroyActor"]
    B --> C["检查权限和销毁状态"]
    C --> D["执行 Actor 销毁处理"]
    D --> E["Destroyed 内部触发 EndPlay 等流程"]
    E --> F["广播销毁相关事件"]
    F --> G["移除关卡和世界中的相关记录"]
    G --> H["注销组件及清理相关状态"]
    H --> I["标记对象待回收"]
    I --> J["后续 GC 回收内存"]
```

这里描述的是主要处理关系，具体内部执行顺序包含网络、附件、碰撞重叠、递归销毁等额外逻辑。

Epic 的 `UWorld::DestroyActor` 文档明确说明，该函数负责从关卡列表移除 Actor，并清理引擎内部状态，最终资源和引用处理还涉及 GC。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/UWorld/DestroyActor?utm_source=chatgpt.com)

---

## 14.3 Destroy 后会立即释放内存吗？

**不会。**

这是非常高频的面试问题。

```cpp
AActor* Target = GetTarget();

Target->Destroy();
```

需要区分三个概念：

- 游戏逻辑生命周期结束。
- Actor 从世界中移除或进入销毁状态。
- UObject 对应的内存最终被释放。

`Destroy()` 是具有延迟语义的销毁请求，部分清理回调可能在调用过程中就已发生，而对象内存由后续 GC 处理。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/AActor/Destroy?utm_source=chatgpt.com)

```mermaid
flowchart LR
    A["Actor 正常运行"] --> B["调用 Destroy"]
    B --> C["停止参与游戏逻辑"]
    C --> D["等待 GC"]
    D --> E["释放内存"]
```

所以调用 Destroy 后，不应该继续依赖该 Actor 执行正常游戏逻辑。

---

## 14.4 Destroy 后指针是否立即变成 nullptr？

不一定。

```cpp
AActor* Target = GetTarget();

Target->Destroy();

if (Target != nullptr)
{
    // 这里仍有可能进入
}
```

因为指针变量中可能仍保存原来的地址。

### 推荐方式一：IsValid

```cpp
if (IsValid(Target))
{
    Target->DoSomething();
}
```

`IsValid` 会检查对象是否为空，以及 UObject 是否已进入相应的无效状态。

但它不能让一个已经悬空的普通 C++ 裸指针重新变得安全。

### 推荐方式二：TWeakObjectPtr

```cpp
TWeakObjectPtr<AActor> TargetActor;
```

使用时：

```cpp
if (AActor* Target = TargetActor.Get())
{
    // 当前弱引用仍有效
    Target->DoSomething();
}
```

适合用于：

- 当前锁定目标。
- AI 仇恨目标。
- 攻击目标记录。
- 临时技能目标。
- 跨帧保存的非拥有型 Actor 引用。

对于正在执行的销毁流程，如果业务要求更严格，还可以检查：

```cpp
if (IsValid(Target) &&
    !Target->IsActorBeingDestroyed())
{
    // 继续处理
}
```

---

## 14.5 UPROPERTY 强引用能阻止 Actor Destroy 吗？

不能。

例如：

```cpp
UPROPERTY()
TObjectPtr<AActor> TargetActor;
```

这个引用能够参与 UE 的引用追踪和垃圾回收管理。

但是：

```cpp
TargetActor->Destroy();
```

依然可以使 Actor 进入销毁流程。

**GC 强引用和 Actor 的显式销毁是两个不同层面的机制。**

不能通过保存一个强引用使已经被显式销毁的 Actor 继续作为正常游戏对象使用。

---

# 十五、EndPlay 结束游戏逻辑

**面试重要程度：★★★★★**

```cpp
virtual void EndPlay(
    const EEndPlayReason::Type EndPlayReason
) override;
```

`EndPlay` 是清理 Actor 运行时业务逻辑最重要的函数之一。

## 15.1 哪些情况会触发 EndPlay？

UE 定义了五种主要原因。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/EEndPlayReason__Type?utm_source=chatgpt.com)

| 枚举 | 中文含义 | 示例 |
|---|---|---|
| Destroyed | 显式销毁 | 怪物被销毁、生命周期到期 |
| LevelTransition | 关卡切换 | 从主城进入副本 |
| EndPlayInEditor | 结束编辑器运行 | 停止 PIE |
| RemovedFromWorld | 从世界移除 | 流送关卡卸载 |
| Quit | 游戏退出 | 关闭客户端 |

### 示例

```cpp
void AMonster::EndPlay(
    const EEndPlayReason::Type EndPlayReason)
{
    switch (EndPlayReason)
    {
        case EEndPlayReason::Destroyed:
            UE_LOG(
                LogTemp,
                Log,
                TEXT("怪物被显式销毁")
            );
            break;

        case EEndPlayReason::LevelTransition:
            UE_LOG(
                LogTemp,
                Log,
                TEXT("关卡切换")
            );
            break;

        case EEndPlayReason::RemovedFromWorld:
            UE_LOG(
                LogTemp,
                Log,
                TEXT("怪物所在区域被卸载")
            );
            break;

        default:
            break;
    }

    // 清理运行时资源
    CleanupCombat();

    Super::EndPlay(EndPlayReason);
}
```

---

## 15.2 EndPlay 应该清理什么？

例如一个战斗角色：

```cpp
void ACombatCharacter::EndPlay(
    const EEndPlayReason::Type EndPlayReason)
{
    // 1. 清理攻击定时器
    GetWorldTimerManager()
        .ClearTimer(AttackTimerHandle);

    // 2. 清理技能定时器
    GetWorldTimerManager()
        .ClearTimer(SkillTimerHandle);

    // 3. 解除外部事件绑定
    if (IsValid(CombatManager))
    {
        CombatManager->OnBattleFinished
            .RemoveAll(this);
    }

    // 4. 从管理器注销
    UnregisterFromBattleManager();

    // 5. 停止攻击检测
    StopWeaponTrace();

    // 6. 清理目标引用
    CurrentTarget.Reset();

    // 7. 清理命中记录
    HitActors.Reset();

    // 8. 继续执行父类清理
    Super::EndPlay(EndPlayReason);
}
```

常见清理工作包括：

- Timer（定时器）。
- Delegate（委托）。
- Event Listener（事件监听）。
- AI 任务。
- 异步资源加载请求。
- GAS 技能关联。
- 外部管理器注册记录。
- 运行时特效和音效。
- 战斗判定缓存。

如果异步任务无法立即取消，还需要通过弱引用、取消标记或请求版本号防止过期回调继续操作已经离开的 Actor。

---

## 15.3 EndPlay 和 Destroyed 的区别

```cpp
virtual void Destroyed() override;
```

这是另一个经常被混淆的回调。

| 对比项 | EndPlay | Destroyed |
|---|---|---|
| 显式 Destroy | 已开始游戏时会调用 | 会调用 |
| 生命周期到期 | 会调用 | 通常会调用 |
| 切换关卡 | 会调用 | 通常不会 |
| 关卡流送卸载 | 会调用 | 通常不会 |
| 停止 PIE | 会调用 | 通常不会 |
| 通用运行时清理 | 推荐 | 覆盖范围不足 |
| 监听显式销毁 | 可以 | 适合 |

官方 API 对 `Destroyed()` 的定义强调显式销毁，它不会覆盖常规的关卡流送卸载和游戏结束场景。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/AActor?utm_source=chatgpt.com)

因此，通用 Gameplay 清理逻辑优先放在 `EndPlay()`。

---

## 15.4 EndPlay 后 Actor 一定会被回收吗？

**不一定。**

这是一个进阶面试问题。

假设在开放世界中：

1. 玩家进入区域 A。
2. 加载包含怪物的子关卡。
3. 玩家离开区域 A。
4. 子关卡被卸载，怪物触发 EndPlay。
5. GC 尚未真正回收对象。
6. 玩家迅速返回区域 A。

在特定关卡流送和 GC 配置下，UE 可能重新使用此前尚未被回收的 Actor 实例，甚至保留原有成员变量。

Epic 官方生命周期文档明确提到了这种情况。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-actor-lifecycle?utm_source=chatgpt.com)

因此：

- 不应假设 EndPlay 一定意味着对象内存将立即消失。
- 不应假设进入游戏时所有普通成员变量一定恢复默认值。
- 需要根据项目持久化规则明确重置或恢复运行时状态。

---

# 十六、BeginDestroy 和 GC 垃圾回收

**面试重要程度：★★★★★**

Actor 的 Gameplay 生命周期结束后，还涉及 UObject 的内存生命周期。

## 16.1 UObject 对象最终销毁流程

```mermaid
flowchart TD
    A["Actor 不再参与游戏"] --> B["满足垃圾回收条件"]
    B --> C["GC 识别待回收对象"]
    C --> D["BeginDestroy"]
    D --> E{"IsReadyForFinishDestroy"}
    E -->|尚未完成| F["等待底层资源释放"]
    F --> E
    E -->|已经完成| G["FinishDestroy"]
    G --> H["析构并释放对象内存"]
```

---

## 16.2 BeginDestroy

```cpp
virtual void BeginDestroy() override;
```

主要用于底层资源清理，例如：

- 自定义渲染资源释放。
- 跨线程资源清理。
- 原生对象资源释放。
- 异步释放任务启动。

```cpp
void UMyResource::BeginDestroy()
{
    // 开始释放自定义底层资源
    ReleaseNativeResource();

    Super::BeginDestroy();
}
```

一般游戏业务逻辑很少需要在这里处理。

---

## 16.3 IsReadyForFinishDestroy

```cpp
virtual bool IsReadyForFinishDestroy() override;
```

它用于确认对象是否已经可以完成最终销毁。

假设某个对象持有渲染线程仍然使用的资源。

Game Thread（游戏线程）已经决定销毁对象，但 Render Thread（渲染线程）尚未完成资源释放。

此时就需要等待底层任务完成。

```cpp
bool UMyResource::IsReadyForFinishDestroy()
{
    return Super::IsReadyForFinishDestroy()
        && ReleaseFence.IsFenceComplete();
}
```

其中 `ReleaseFence` 代表用于跟踪异步释放进度的同步对象。

---

## 16.4 FinishDestroy

```cpp
virtual void FinishDestroy() override;
```

最终清理 UObject 的底层资源。

```cpp
void UMyResource::FinishDestroy()
{
    // 清理剩余原生数据
    ReleaseRemainingData();

    Super::FinishDestroy();
}
```

这些函数主要服务于 UObject 底层资源管理，普通 Actor 的 Gameplay 清理应当尽量提前在 EndPlay 完成。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-actor-lifecycle?utm_source=chatgpt.com)

---

## 16.5 EndPlay、BeginDestroy、析构函数有什么区别？

| 对比项 | EndPlay | BeginDestroy | C++ 析构函数 |
|---|---|---|---|
| 所属层级 | Actor 游戏生命周期 | UObject 销毁流程 | C++ 对象生命周期 |
| 主要用途 | 业务清理 | 底层资源清理 | 最终成员析构 |
| 能否正常依赖游戏环境 | 仍需检查依赖有效性 | 不建议 | 不建议 |
| 清理战斗系统 | 推荐 | 不推荐 | 不推荐 |
| 清理定时器 | 推荐 | 太晚 | 太晚 |
| 释放底层异步资源 | 视需求 | 推荐 | 需谨慎 |
| 普通游戏开发使用频率 | 高 | 较低 | 较低 |

### 为什么不能直接 delete Actor？

错误写法：

```cpp
delete Monster;
```

UE 的 Actor 受到多个系统管理：

- UObject 全局对象系统。
- World。
- Level。
- Component。
- 网络复制系统。
- 垃圾回收系统。
- 渲染和物理系统。

直接 delete 会绕过这些管理机制，可能导致悬空引用、重复释放、引擎崩溃。

正确写法：

```cpp
Monster->Destroy();
```

---

# 十七、多人游戏中的 Actor 生命周期

**面试重要程度：★★★★★**

在多人动作游戏中，一个服务器权威的 Actor 可能同时存在于多个 World 中。

例如一个 Boss：

```mermaid
flowchart TD
    A["Server<br>服务器 Boss"] --> B["Client A<br>Boss 副本"]
    A --> C["Client B<br>Boss 副本"]
    A --> D["Client C<br>Boss 副本"]

    style A fill:#217a52,color:#fff
    style B fill:#2866b1,color:#fff
    style C fill:#2866b1,color:#fff
    style D fill:#2866b1,color:#fff
```

每个副本都有各自的：

- 构造函数。
- 组件初始化。
- BeginPlay。
- Tick。
- EndPlay。
- UObject 内存。

它们是不同的对象实例，通过网络同步状态。

---

## 17.1 网络 Actor 动态生成流程

```mermaid
sequenceDiagram
    participant S as 服务器
    participant N as 网络复制系统
    participant C as 客户端

    S->>S: SpawnActor
    S->>S: 初始化组件
    S->>S: BeginPlay
    S->>N: 复制 Actor 创建和初始属性
    N->>C: 接收生成数据
    C->>C: 创建本地 Actor 副本
    C->>C: 构造和组件初始化
    C->>C: 读取初始复制属性
    C->>C: PostNetInit
    C->>C: 满足条件后 BeginPlay
    S->>N: 后续状态变化
    N->>C: 属性复制与 OnRep
```

这是传统 Actor 网络复制下，服务器动态生成 Actor 的典型过程。

`PostNetInit()` 是一个重要的网络初始化回调，通常发生在网络生成实例并读取初始复制属性之后。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/AActor?utm_source=chatgpt.com)

---

## 17.2 BeginPlay 在服务器和客户端都会执行吗？

对于已经成功创建并开始游戏的对应 Actor 实例，通常都会执行。

```cpp
void AMonster::BeginPlay()
{
    Super::BeginPlay();

    if (HasAuthority())
    {
        // 权威端逻辑
        InitializeMonsterAttributes();

        StartMonsterAI();
    }

    if (GetNetMode() != NM_DedicatedServer)
    {
        // 客户端或监听服务器表现逻辑
        InitializeBloodBar();

        InitializeVisualEffect();
    }
}
```

需要注意：

`HasAuthority()` 判断的是当前 Actor 是否具有网络权威。

对于客户端自己创建的非复制 Actor，也可能返回 true，因此它不能无条件等同于当前进程是服务器。

---

## 17.3 为什么 BeginPlay 中 PlayerState 可能为空？

这是 UE 多人游戏和 GAS 开发中的高频问题。

错误示例：

```cpp
void ACombatCharacter::BeginPlay()
{
    Super::BeginPlay();

    AMyPlayerState* PS =
        GetPlayerState<AMyPlayerState>();

    // 客户端上可能为空
    AbilitySystemComponent =
        PS->GetAbilitySystemComponent();
}
```

可能原因包括：

- Pawn 已经创建。
- PlayerState 尚未复制完成。
- Pawn 和 PlayerState 的关联尚未同步。
- Controller 尚未完成 Possess。
- 对象引用所指向的 Actor 还未完成网络解析。

即使动态生成 Actor 已经处理了自己的初始网络属性，也不能保证所有外部依赖均已就绪。

---

## 17.4 推荐的 GAS 初始化方式

假设 ASC（Ability System Component，技能系统组件）放在 PlayerState 中。

```mermaid
flowchart TD
    A["服务器 PossessedBy"] --> C["TryInitializeAbilitySystem"]
    B["客户端 OnRep_PlayerState"] --> C
    D["BeginPlay 或其他依赖就绪事件"] --> C

    C --> E{"PlayerState 和 ASC 是否有效"}
    E -->|否| F["等待后续事件"]
    E -->|是| G["InitAbilityActorInfo"]
    G --> H["建立角色技能关联"]
```

### C++ 示例

```cpp
void ACombatCharacter::PossessedBy(
    AController* NewController)
{
    Super::PossessedBy(NewController);

    // 服务器控制权建立
    TryInitializeAbilitySystem();
}
```

```cpp
void ACombatCharacter::OnRep_PlayerState()
{
    Super::OnRep_PlayerState();

    // 客户端获得 PlayerState
    TryInitializeAbilitySystem();
}
```

```cpp
void ACombatCharacter::BeginPlay()
{
    Super::BeginPlay();

    // 兼容依赖提前就绪等情况
    TryInitializeAbilitySystem();
}
```

统一初始化：

```cpp
void ACombatCharacter::TryInitializeAbilitySystem()
{
    AMyPlayerState* PS =
        GetPlayerState<AMyPlayerState>();

    if (!IsValid(PS))
    {
        return;
    }

    UAbilitySystemComponent* ASC =
        PS->GetAbilitySystemComponent();

    if (!IsValid(ASC))
    {
        return;
    }

    // 避免相同的关联重复初始化
    if (AbilitySystemComponent == ASC &&
        ASC->GetAvatarActor() == this)
    {
        return;
    }

    AbilitySystemComponent = ASC;

    // OwnerActor：持有能力系统的 PlayerState
    // AvatarActor：实际执行技能的角色
    ASC->InitAbilityActorInfo(PS, this);
}
```

实际项目还需要考虑旧角色解绑、Controller 更新、属性初始化、输入绑定和服务器技能授予去重等问题。

Epic 的 Lyra 示例同样利用 Pawn 扩展组件和初始化状态来协调角色控制、PlayerState、技能系统等可能乱序到达的依赖。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/abilities-in-lyra-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 17.5 OnRep 和 BeginPlay 谁先执行？

不能简单认为所有 `OnRep` 一定发生在 BeginPlay 之前或之后。

对于动态网络生成的 Actor，部分初始属性的 RepNotify 可以在 BeginPlay 前发生。

后续属性同步则会在运行过程中继续触发。

不同复制属性之间的 `OnRep` 回调顺序也没有确定性保证。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/replicated-object-execution-order-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

因此下面这种设计存在风险：

```cpp
void AMonster::OnRep_Health()
{
    // 风险：HealthWidget 可能尚未创建
    HealthWidget->UpdateHealth(Health);
}
```

更可靠的方式：

```cpp
void AMonster::BeginPlay()
{
    Super::BeginPlay();

    CreateHealthWidget();

    RefreshHealthUI();
}
```

```cpp
void AMonster::OnRep_Health()
{
    RefreshHealthUI();
}
```

```cpp
void AMonster::RefreshHealthUI()
{
    if (!IsValid(HealthWidget))
    {
        return;
    }

    HealthWidget->UpdateHealth(Health);
}
```

这样无论 UI 和属性谁先准备好，最终都能够正确刷新。

---

# 十八、商业动作游戏中的 Actor 生命周期设计

以一个开放世界 Boss 为例。

项目中通常会将引擎生命周期和战斗业务生命周期分开管理。

## 18.1 完整的 Boss 生命周期

```mermaid
flowchart TD
    A["玩家进入战斗区域"] --> B["异步加载 Boss 资源"]
    B --> C["SpawnActorDeferred"]
    C --> D["注入 Boss 配置和等级"]
    D --> E["FinishSpawning"]
    E --> F["组件初始化"]
    F --> G["BeginPlay"]
    G --> H["等待战斗依赖就绪"]
    H --> I["初始化 GAS 和 AI"]
    I --> J["进入待机状态"]
    J --> K["进入战斗"]
    K --> L["生命值归零"]
    L --> M["进入死亡状态"]
    M --> N["播放死亡动画"]
    N --> O["结算奖励和掉落"]
    O --> P["Destroy 或回收对象池"]
    P --> Q["清理运行时状态"]
```

## 18.2 每个阶段应该做什么？

| 生命周期阶段 | 商业项目推荐职责 |
|---|---|
| Constructor | 创建默认组件、默认碰撞、Tick 配置 |
| PostLoad | 配置兼容、旧资产修复 |
| OnConstruction | 外观预览、编辑器配置表现 |
| SpawnActorDeferred | 注入怪物 ID、等级、阵营 |
| PreInitializeComponents | 准备组件所需配置 |
| InitializeComponent | 初始化组件内部数据 |
| PostInitializeComponents | 建立组件关联 |
| BeginPlay | 注册管理器、绑定运行时事件 |
| PossessedBy | 建立服务器控制关联 |
| OnRep_PlayerState | 建立客户端 PlayerState 关联 |
| 自定义 Ready 阶段 | 开启 AI、技能和战斗逻辑 |
| Tick | 持续移动、战斗判定 |
| 自定义 Death 阶段 | 死亡表现、掉落、结算 |
| EndPlay | 清理运行时资源 |
| BeginDestroy | 特殊底层资源释放 |
| GC | 回收 UObject 内存 |

---

## 18.3 为什么怪物死亡不能直接 Destroy？

假设：

```cpp
void AMonster::TakeDamageInternal(float Damage)
{
    Health -= Damage;

    if (Health <= 0.0f)
    {
        Destroy();
    }
}
```

这样可能产生：

- 死亡动画无法正常播放。
- 死亡特效中断。
- 击杀奖励未完成结算。
- GAS 技能未正确结束。
- AI 黑板状态未清理。
- 客户端死亡表现缺失。

更合理的做法是将死亡设计成独立的 Gameplay 状态。

```cpp
void AMonster::Die()
{
    if (bIsDead)
    {
        return;
    }

    bIsDead = true;

    // 停止攻击
    StopAttack();

    // 停止 AI
    StopAI();

    // 停止移动
    GetCharacterMovement()->DisableMovement();

    // 关闭伤害判定
    DisableDamageCollision();

    // 服务器结算奖励
    if (HasAuthority())
    {
        SettleKillReward();
    }

    // 播放死亡表现
    PlayDeathAnimation();

    // 示例：由权威端延迟销毁
    if (HasAuthority())
    {
        SetLifeSpan(5.0f);
    }
}
```

多人游戏中还需要复制死亡状态，让客户端执行对应表现。

### 核心设计

**角色死亡、Actor 销毁、内存回收是三个不同的时间点。**

角色死亡属于游戏规则，Actor 销毁属于世界对象管理，GC 属于底层内存管理。

---

# 十九、Actor 生命周期与对象池

动作游戏经常大量生成：

- 子弹。
- 箭矢。
- 技能特效。
- 伤害数字。
- 范围攻击区域。
- 临时召唤物。

如果每次都创建和销毁：

```mermaid
flowchart LR
    A["SpawnActor"] --> B["初始化"]
    B --> C["运行"]
    C --> D["Destroy"]
    D --> E["等待 GC"]
    E --> A
```

会产生对象分配、组件注册、物理状态建立、销毁和 GC 等开销。

部分高频对象可以使用对象池（Object Pool）。

## 19.1 对象池生命周期

```mermaid
flowchart TD
    A["首次 SpawnActor"] --> B["BeginPlay"]
    B --> C["进入对象池"]
    C --> D["Acquire 获取对象"]
    D --> E["OnAcquire 激活"]
    E --> F["运行战斗逻辑"]
    F --> G["OnRelease 重置"]
    G --> C
    C --> H["对象池最终销毁"]
    H --> I["EndPlay 和 GC"]

    style E fill:#217a52,color:#fff
    style G fill:#b36b20,color:#fff
```

对象池中的 Actor 通常只在首次创建时执行 BeginPlay，在每次复用时走项目自定义的激活流程。

---

## 19.2 对象池代码示例

```cpp
void AProjectile::OnAcquire(
    float InDamage,
    AActor* InSource)
{
    Damage = InDamage;

    AttackSource = InSource;

    // 清除上一轮命中记录
    HitActors.Reset();

    bIsActive = true;

    // 恢复显示
    SetActorHiddenInGame(false);

    // 恢复碰撞
    SetActorEnableCollision(true);

    // 恢复更新
    SetActorTickEnabled(true);
}
```

回收：

```cpp
void AProjectile::OnRelease()
{
    bIsActive = false;

    // 清除生命周期定时器
    SetLifeSpan(0.0f);

    // 清除其他定时器
    GetWorldTimerManager()
        .ClearTimer(ExpireTimerHandle);

    // 清除攻击者
    AttackSource = nullptr;

    // 清除命中缓存
    HitActors.Reset();

    // 隐藏 Actor
    SetActorHiddenInGame(true);

    // 关闭碰撞
    SetActorEnableCollision(false);

    // 关闭 Actor Tick
    SetActorTickEnabled(false);
}
```

实际投射物还可能需要重置：

- ProjectileMovementComponent 的速度。
- UpdatedComponent。
- 组件 Tick。
- 粒子系统。
- 音效。
- 材质参数。
- 网络复制状态。
- 上一轮异步任务。

**隐藏 Actor 并不会自动停止所有组件、碰撞、网络复制和定时器。**

对于联网对象池，还需要额外解决多轮复用的数据同步及旧状态污染问题。

---

# 二十、生命周期源码阅读建议

如果你准备 UE5 中高级客户端面试，建议重点阅读下面这些文件。

## 20.1 核心源码文件

相对于 `Engine/Source/Runtime/`：

| 源码文件 | 主要内容 |
|---|---|
| `Engine/Classes/GameFramework/Actor.h` | Actor 定义及生命周期接口 |
| `Engine/Private/Actor.cpp` | Actor 初始化、BeginPlay、Tick、销毁 |
| `Engine/Private/ActorConstruction.cpp` | Actor 构造和蓝图构造流程 |
| `Engine/Private/LevelActor.cpp` | SpawnActor、DestroyActor |
| `Engine/Private/Level.cpp` | 关卡 Actor 初始化 |
| `Engine/Private/World.cpp` | World 生命周期 |
| `Engine/Private/Components/ActorComponent.cpp` | 组件生命周期 |
| `Engine/Private/TickTaskManager.cpp` | Tick 任务调度 |
| `CoreUObject/Private/UObject/UObjectGlobals.cpp` | UObject 创建流程 |
| `CoreUObject/Private/UObject/GarbageCollection.cpp` | GC 垃圾回收 |

## 20.2 推荐断点

按照以下顺序进行源码调试：

```cpp
// 创建 Actor
UWorld::SpawnActor()

// UObject 对象创建
StaticConstructObject_Internal()

// Actor 创建后的初始化
AActor::PostSpawnInitialize()

// 创建回调
AActor::PostActorCreated()

// 完成生成
AActor::FinishSpawning()

// 执行构造过程
AActor::ExecuteConstruction()

// 构造后的处理
AActor::PostActorConstruction()

// 初始化组件
AActor::InitializeComponents()

// 组件初始化完成
AActor::PostInitializeComponents()

// 分发 BeginPlay
AActor::DispatchBeginPlay()

// 开始游戏
AActor::BeginPlay()

// 请求销毁
AActor::Destroy()

// World 销毁 Actor
UWorld::DestroyActor()

// 结束运行
AActor::EndPlay()

// UObject 销毁
UObject::BeginDestroy()
```

建议分别调试三种情况：

1. 地图中提前摆放一个 Actor，启动 PIE。
2. 在游戏运行过程中普通 SpawnActor。
3. 使用 SpawnActorDeferred 创建 Actor。

观察调用栈和成员变量变化，比单纯背诵函数顺序更容易理解生命周期。

---

# 二十一、高频面试题及参考答案

## 面试题 1：介绍一下 UE5 Actor 的生命周期

**★★★★★**

参考回答：

UE5 Actor 继承自 UObject，因此同时具有对象生命周期和游戏逻辑生命周期。

Actor 主要存在关卡加载、PIE 复制和运行时动态生成三种创建路径。

关卡加载会经过 PostLoad，PIE 复制会经过 PostDuplicate，运行时动态生成会经过 PostActorCreated 和构造流程。

随后进入 PreInitializeComponents、组件 InitializeComponent、PostInitializeComponents。

当满足游戏开始条件时，执行 BeginPlay，运行期间通过 Tick 等机制更新。

显式销毁或者关卡卸载时，会进入 EndPlay 清理运行时逻辑。

最终满足垃圾回收条件后，由 UObject 的 BeginDestroy、IsReadyForFinishDestroy、FinishDestroy 等流程完成内存回收。

---

## 面试题 2：Constructor 和 BeginPlay 有什么区别？

**★★★★★**

Constructor 主要负责对象默认属性和默认组件创建。

构造函数在 CDO、编辑器对象和游戏实例创建时都可能执行，此时不能可靠依赖游戏世界和其他 Actor。

BeginPlay 是 Actor 开始参与游戏逻辑的阶段，适合绑定运行时事件、启动任务和注册管理器。

但是 BeginPlay 仍然无法保证所有网络依赖和其他 Actor 都已经完成初始化。

---

## 面试题 3：OnConstruction 和 BeginPlay 有什么区别？

**★★★★★**

OnConstruction 属于 Actor 构造流程，适合根据配置生成组件布局、外观和编辑器预览。

它可能在编辑器中多次执行。

BeginPlay 属于游戏运行阶段，适合启动正式 Gameplay 逻辑。

不应把技能授予、奖励结算等具有业务副作用的操作无条件放在 OnConstruction 中。

---

## 面试题 4：PostInitializeComponents 有什么作用？

**★★★★★**

它发生在 Actor 所属组件完成应有的初始化流程之后，早于 BeginPlay。

适合建立组件之间的依赖、缓存组件引用、读取最终配置并初始化相关数据。

例如让战斗组件关联属性组件和装备组件，减少组件之间对初始化顺序的依赖。

---

## 面试题 5：Actor 和 Component 谁先执行 BeginPlay？

**★★★★★**

在默认 AActor 实现中，Actor 进入 C++ BeginPlay 后，父类 BeginPlay 会处理所属组件的 BeginPlay，然后调用蓝图的 ReceiveBeginPlay。

因此具体顺序取决于 C++ 重写函数中调用 `Super::BeginPlay()` 的位置。

也不要依赖多个组件之间存在固定的 BeginPlay 顺序。

---

## 面试题 6：为什么重写 BeginPlay 必须调用 Super？

**★★★★★**

因为父类 BeginPlay 中包含引擎和父类的重要初始化逻辑，例如组件 BeginPlay、蓝图 BeginPlay、Tick 和相关状态管理。

不调用父类实现可能导致组件未正确启动、蓝图事件未执行，甚至触发引擎状态检查异常。

---

## 面试题 7：SpawnActor 和 SpawnActorDeferred 有什么区别？

**★★★★★**

普通 SpawnActor 会自动继续执行构造和初始化流程，在已经开始运行的 World 中，返回之前可能已经执行 BeginPlay。

SpawnActorDeferred 会暂缓后续构造流程，让开发者提前设置属性，再通过 FinishSpawning 完成生成。

适合生成需要提前传入伤害、技能等级、阵营、目标等数据的投射物和怪物。

---

## 面试题 8：Destroy 后 Actor 会立即释放内存吗？

**★★★★★**

不会。

Destroy 会请求销毁 Actor，并进入世界层面的清理和移除流程。

对象对应的 UObject 内存由后续垃圾回收系统处理，因此销毁后的指针可能仍然具有非空地址，但已经不能作为正常游戏对象继续使用。

---

## 面试题 9：EndPlay 和 Destroyed 的区别是什么？

**★★★★★**

EndPlay 覆盖显式销毁、关卡切换、关卡流送卸载、停止 PIE 和游戏退出等情况。

Destroyed 主要对应显式销毁路径。

因此定时器、委托、管理器注销、战斗资源清理通常放在 EndPlay 中。

---

## 面试题 10：关闭 Actor Tick，组件还会更新吗？

**★★★★★**

可能会。

Actor 和 Component 都拥有独立的 TickFunction。

关闭 Actor Tick 主要影响 Actor 自身的更新，CharacterMovementComponent、SkeletalMeshComponent 等组件仍可能继续 Tick。

需要根据实际需求分别控制组件更新。

---

## 面试题 11：为什么不能在构造函数中启动 GAS？

**★★★★★**

因为构造阶段存在 CDO 创建、编辑器对象创建等情况，World、PlayerState、Controller 和 AvatarActor 可能尚未就绪。

构造函数可以创建 ASC 默认组件。

实际的 `InitAbilityActorInfo`、技能授予和属性初始化，需要根据角色控制关系、服务器权限和网络依赖完成情况执行。

---

## 面试题 12：如何保证两个 Actor 的初始化顺序？

**★★★★★**

不依赖 Actor 默认 BeginPlay 遍历顺序。

可以通过以下方式管理：

- Subsystem 服务初始化。
- 显式初始化函数。
- 委托事件通知。
- 初始化状态机。
- 依赖条件检查。
- 可重复调用的初始化函数。

多人游戏中还需要结合 OnRep 和控制权建立事件。

---

## 面试题 13：对象池中的 Actor 每次复用都会执行 BeginPlay 吗？

**★★★★★**

通常不会。

对象池中的 Actor 一直保留在 World 中，通过隐藏、关闭碰撞、关闭 Tick 等方式暂时停用。

每次复用时应调用自定义的 OnAcquire、OnRelease 或 ResetState 等函数，重新初始化运行时数据。

---

## 面试题 14：BeginPlay 执行时，客户端复制属性是否全部准备好了？

**★★★★★**

不能这样保证。

动态网络 Actor 在开始游戏前通常已经处理自身的初始复制数据，但其他 Actor 的引用、PlayerState、Controller 或后续复制数据依然可能尚未准备好。

应结合 BeginPlay、OnRep 和依赖检查进行初始化。

---

## 面试题 15：EndPlay 后一定不会再执行 BeginPlay 吗？

**★★★★**

常规显式销毁的 Actor 不会重新进入游戏。

但在部分关卡流送场景中，Actor 可能触发 EndPlay 后尚未被 GC 回收，随后由于关卡快速重新加载而重新进入运行阶段。

因此项目中的状态初始化与清理需要考虑重复进入和退出的情况。

---

# 二十二、最后总结

如果只记住 Actor 生命周期最核心的内容，建议记住以下五组关系。

| 阶段 | 核心职责 |
|---|---|
| **Constructor** | 创建默认组件，设置默认属性 |
| **OnConstruction** | 根据配置构建 Actor 和编辑器预览 |
| **PostInitializeComponents** | 完成组件之间的关联 |
| **BeginPlay / Tick** | 启动并运行游戏逻辑 |
| **EndPlay / GC** | 清理游戏逻辑，最终释放内存 |

对于中高级 UE5 动作游戏客户端岗位，尤其需要理解以下六个重点：

1. **CDO 与构造函数的关系。**
2. **Actor 生命周期与 Component 生命周期的执行顺序。**
3. **SpawnActorDeferred 如何解决运行时参数初始化问题。**
4. **Destroy、EndPlay、GC 三者的区别。**
5. **多人游戏中 BeginPlay、PossessedBy、OnRep 的时序问题。**
6. **如何在引擎生命周期之上设计战斗状态、对象池和业务初始化流程。**

真正掌握 Actor 生命周期的标志，是知道**当前阶段哪些数据已经有效、哪些依赖尚未准备好、哪些资源应该在什么时候创建和清理**。这也是大型 UE5 项目避免初始化错误、野指针、重复注册和网络时序问题的基础。
