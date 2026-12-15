Actor（`AActor`）是 UE 中能够被放置或生成到 World（游戏世界）中的基本对象，例如角色、武器、投射物、NPC、场景机关、摄像机等。

Actor 的生命周期不仅仅是 `BeginPlay → Tick → EndPlay`，还涉及 UObject 对象创建、属性初始化、组件创建、蓝图构造、组件注册、游戏逻辑初始化、对象销毁以及 GC（垃圾回收）等多个阶段。

对于 UE 游戏客户端开发，尤其是战斗系统、角色系统、技能系统、对象池和网络同步，理解 Actor 生命周期非常重要，也是高频面试考点。

# **一、Actor 生命周期整体流程**

Actor 主要有以下几种创建方式：

|创建方式|说明|
|---|---|
|Load Actor|加载关卡中预先放置的 Actor|
|SpawnActor|运行时动态生成 Actor|
|Deferred Spawn|延迟生成 Actor，允许提前设置属性|
|PIE Duplicate|编辑器运行时复制 Actor|

这些创建方式的前期流程有所不同，但最终都会进入组件初始化、游戏运行和销毁阶段。

## **Actor 生命周期总览**

<img width="578" height="1117" alt="image" src="https://github.com/user-attachments/assets/8d6e2ab3-380f-49d1-a6cf-c191a52130c1" />

<img width="1164" height="1541" alt="image" src="https://github.com/user-attachments/assets/92efc8c4-f1c8-4b74-a607-3af44961ce70" />

根据 Epic 官方文档，Actor 的不同创建路径最终都会进入相似的游戏初始化流程，但组件注册时机、蓝图构造时机、网络 Actor 的 BeginPlay 时机可能存在差异。因此上图是主流程，而不是所有情况下完全固定的函数调用顺序。

# **二、Actor 生命周期常用函数汇总**

|生命周期函数|主要作用|重要程度|
|---|---|---|
|Constructor（构造函数）|设置默认属性、创建默认组件|★★★★★|
|PostInitProperties|属性初始化后的处理|★★★|
|PostLoad|反序列化后的处理|★★★|
|PostActorCreated|新生成 Actor 后的处理|★★★|
|OnConstruction|Actor 构造、编辑器预览|★★★★★|
|PreRegisterAllComponents|组件注册前处理|★★★|
|PostRegisterAllComponents|组件注册后处理|★★★|
|PreInitializeComponents|组件初始化前处理|★★★|
|InitializeComponent|单个组件初始化|★★★★|
|PostInitializeComponents|Actor 所有组件初始化后的处理|★★★★★|
|BeginPlay|游戏逻辑开始|★★★★★|
|Tick|每帧逻辑更新|★★★★★|
|EndPlay|游戏逻辑结束|★★★★★|
|Destroyed|Actor 显式销毁时调用|★★★★|
|BeginDestroy|UObject 开始销毁|★★★★|
|IsReadyForFinishDestroy|判断是否能够完成销毁|★★★|
|FinishDestroy|UObject 最终销毁前的处理|★★★|

下面按照生命周期阶段逐一分析。

# **三、Actor 创建阶段**

## **1. Constructor（C++ 构造函数）**

Actor 最基础的初始化阶段。

```
AMyCharacter::AMyCharacter()
{
    // 设置默认生命值
    MaxHealth = 100.0f;

    // 设置默认攻击力
    AttackPower = 20.0f;

    // 创建默认骨骼网格组件
    WeaponMesh = CreateDefaultSubobject<USkeletalMeshComponent>(
        TEXT("WeaponMesh")
    );

    // 设置组件的父子关系
    WeaponMesh->SetupAttachment(GetMesh());

    // 允许 Actor 执行 Tick
    PrimaryActorTick.bCanEverTick = true;
}
```

构造函数主要负责：

- 设置成员变量默认值。
- 创建默认子对象（Default Subobject）。
- 设置组件之间的附着关系。
- 设置碰撞、Tick、网络复制等默认配置。
- 建立 Actor 的基础结构。

### **1.1 构造函数与 CDO 的关系**

CDO（Class Default Object，类默认对象）是 UE 中每个 UClass 所拥有的默认模板对象。

例如：

```
AMyCharacter::AMyCharacter()
{
    MaxHealth = 100;
    AttackPower = 20;
}
```

<img width="734" height="569" alt="image" src="https://github.com/user-attachments/assets/dd6f1c97-4edf-4b02-8053-7414f47b609b" />

需要特别注意：

**并不是只有创建 Actor 实例时才会调用构造函数，创建 CDO 时也会调用构造函数。**

普通 Actor 实例的创建同样会执行原生构造函数，并通过 UE 的对象初始化机制应用 CDO、Archetype（原型对象）等默认数据。

因此构造函数不适合执行依赖实际游戏世界的逻辑。

### **1.2 构造函数中不应该做什么？**

```
AMyActor::AMyActor()
{
    // 不推荐：此时 World 可能尚未准备好
    GetWorld()->SpawnActor<AActor>();

    // 不推荐：玩家可能还不存在
    APlayerController* PC =
        GetWorld()->GetFirstPlayerController();

    // 不推荐：启动游戏运行时定时器
    GetWorldTimerManager().SetTimer(...);
}
```

原因是此时：

- World 可能不存在。
- Actor 可能是 CDO，而非游戏实例。
- 蓝图组件可能还没有创建。
- 其他 Actor 可能还没有初始化。
- 蓝图配置、关卡实例配置可能还没有最终应用。

可以简单理解为：

> 构造函数负责定义 Actor 是什么，而 BeginPlay 负责定义 Actor 开始游戏后做什么。

### **1.3 为什么 CreateDefaultSubobject 必须在构造函数中调用？**

`CreateDefaultSubobject` 创建的是默认子对象，而不是普通运行时对象。

它依赖 UE 在对象构造期间建立的 `FObjectInitializer`（对象初始化器）上下文。

```
AMyActor::AMyActor()
{
    // 正确：创建默认组件
    Mesh = CreateDefaultSubobject<UStaticMeshComponent>(
        TEXT("Mesh")
    );

    SetRootComponent(Mesh);
}
```

如果在 BeginPlay 中创建组件，应使用 `NewObject`：

```
void AMyActor::BeginPlay()
{
    Super::BeginPlay();

    // 创建运行时组件
    UStaticMeshComponent* NewMesh =
        NewObject<UStaticMeshComponent>(this);

    // 将组件添加到 Actor 的实例组件列表
    AddInstanceComponent(NewMesh);

    // 设置附着关系
    NewMesh->SetupAttachment(GetRootComponent());

    // 注册组件，使组件参与游戏世界
    NewMesh->RegisterComponent();
}
```

|对比项|CreateDefaultSubobject|NewObject|
|---|---|---|
|使用阶段|构造函数|运行时等|
|主要用途|创建默认子对象|创建普通 UObject|
|默认组件模板体系|参与|默认不参与|
|Actor 组件注册|通常由引擎处理|运行时通常需要主动注册|
|常见使用场景|Mesh、Capsule、Camera|动态特效组件、临时组件|

## **2. PostInitProperties（属性初始化完成）**

这是 UObject 层的生命周期函数，Actor 继承了该函数。

```
void AMyActor::PostInitProperties()
{
    Super::PostInitProperties();

    UE_LOG(LogTemp, Log, TEXT("PostInitProperties"));
}
```

执行时机：

```
分配对象内存
    ↓
执行 C++ 构造函数
    ↓
对象默认属性初始化
    ↓
PostInitProperties
    ↓
后续序列化或 Actor 专属初始化流程
```

此时对象的基础属性已经完成初始化，但是对于从磁盘加载的 Actor，序列化保存的实例数据尚未完成读取。

因此不能认为此时获得的属性值一定是最终关卡中的属性值。

主要用于 UObject 层的基础初始化，普通游戏业务代码中使用频率不高。

## **3. PostLoad（加载完成）**

当 Actor 从磁盘中的关卡包等资源中反序列化加载出来时，会调用该函数。

例如，在关卡中提前放置了一个 Boss：

```
Boss Actor
    MaxHealth = 50000
    AttackPower = 300
    BossLevel = 10
```

保存关卡后，这些实例属性会被序列化。

运行游戏加载关卡时：

```
创建 Actor 对象
    ↓
初始化默认属性
    ↓
读取关卡保存的实例属性
    ↓
PostLoad
```

### **常见使用场景：旧版本数据兼容**

假设旧版本的 Actor 配置允许生命值为负数，新版本不再允许。

```
void AMyActor::PostLoad()
{
    Super::PostLoad();

    // 修复旧版本序列化数据
    MaxHealth = FMath::Max(MaxHealth, 1.0f);
}
```

PostLoad 常用于：

- 数据版本升级。
- 修复历史资产数据。
- 反序列化后的数据校验。
- 旧版配置转换。
- 恢复必要的派生数据。

注意，PostLoad 也可能发生在编辑器加载资产时，不能将其当成 BeginPlay。

## **4. PostActorCreated（Actor 创建完成）**

通过 `SpawnActor` 新生成 Actor 时，会经过这个阶段。

```
void AMyActor::PostActorCreated()
{
    Super::PostActorCreated();

    UE_LOG(LogTemp, Log, TEXT("Actor Created"));
}
```

它发生在 Actor 的 UObject 基础创建完成之后、Actor 构造脚本执行之前。

### **PostLoad 和 PostActorCreated 的区别**

<img width="736" height="244" alt="image" src="https://github.com/user-attachments/assets/fd62a47c-bf5d-4983-8d7a-cf28001fbaa8" />

两者对应不同的对象创建路径，在 Actor 的这两种创建路径中是互斥的。

|对比项|PostLoad|PostActorCreated|
|---|---|---|
|从磁盘加载|是|否|
|SpawnActor|否|是|
|数据版本修复|适合|不适合|
|新生成 Actor 的早期处理|不适合|适合|

# **四、Actor 构造阶段**

## **1. OnConstruction（Actor 构造）**

```
virtual void OnConstruction(
    const FTransform& Transform
) override;
```

这是 Actor 非常重要的生命周期函数。

在蓝图中，与这一构造阶段对应的是 **Construction Script（构造脚本）**。

<img width="1600" height="932" alt="image" src="https://github.com/user-attachments/assets/8feb840e-3ed0-456a-b6b1-1dbd110a4516" />

例如，制作一个能够在编辑器中调整大小的攻击范围：

```
UPROPERTY(EditAnywhere, Category = "Attack")
float AttackRadius = 200.0f;
```

```
void AMyActor::OnConstruction(
    const FTransform& Transform)
{
    Super::OnConstruction(Transform);

    // 根据编辑器设置的攻击范围更新球形碰撞体
    AttackSphere->SetSphereRadius(AttackRadius);
}
```

这样在编辑器中修改 AttackRadius，便可以直接更新碰撞体的大小。

<img width="738" height="705" alt="image" src="https://github.com/user-attachments/assets/26e50a41-f321-41da-8a33-d729d9c9e8bb" />

## **2. OnConstruction 什么时候执行？**

常见情况包括：

- 编辑器中放置 Actor。
- 编辑器中修改 Actor 属性。
- 编辑器中移动 Actor（取决于相关设置）。
- 蓝图重新编译或重新执行构造。
- 游戏运行时通过 SpawnActor 生成 Actor。

对于已经保存到关卡中的 Actor，正常运行时加载并不意味着一定会重新执行 Construction Script。

## **3. OnConstruction 是否只执行一次？**

**不是，OnConstruction 可能执行多次。**

因此不应该在其中编写依赖只执行一次的游戏逻辑。

错误示例：

```
void AMyActor::OnConstruction(
    const FTransform& Transform)
{
    Super::OnConstruction(Transform);

    // 错误：构造脚本可能重复执行
    // 可能导致重复生成敌人
    GetWorld()->SpawnActor<AEnemy>();
}
```

同样不适合在这里执行扣除金币、发放奖励、启动正式战斗等操作。

另外，蓝图构造过程中生成的组件可能在重新构造时被销毁并重建，不能随意长期缓存这些组件的旧引用。

## **4. Constructor、OnConstruction、BeginPlay 区别**

|对比项|Constructor|OnConstruction|BeginPlay|
|---|---|---|---|
|设置默认值|适合|不推荐|不推荐|
|创建默认组件|适合|不适合|不适合|
|使用蓝图配置|不保证最终值|可以|可以|
|编辑器预览|基础配置|适合|不适合|
|游戏业务逻辑|不适合|不适合|适合|
|是否可能多次执行|不同对象分别构造|同一对象可重复执行|通常每次进入游戏生命周期一次|
|World 是否可用|不保证|通常存在|正常游戏中存在|

# **五、Actor 组件注册阶段**

Actor 的组件生命周期中有三个容易混淆的概念：

- Creation（创建）：创建组件对象。
- Registration（注册）：使组件加入游戏世界。
- Initialization（初始化）：准备组件的运行时逻辑。

<img width="737" height="485" alt="image" src="https://github.com/user-attachments/assets/9084eb3a-801b-45a1-bcfc-f927ea36bfff" />

## **1. RegisterComponent（组件注册）**

一个组件被创建，并不意味着它已经参与游戏世界。

```
UStaticMeshComponent* Mesh =
    NewObject<UStaticMeshComponent>(this);
```

此时 Mesh 已经是一个 UObject 实例，但是尚未完成注册。

```
Mesh->RegisterComponent();
```

根据组件的具体类型，注册阶段可能涉及：

- 创建 Render State（渲染状态）。
- 创建 Physics State（物理状态）。
- 注册碰撞体。
- 注册组件 Tick。
- 调用 OnRegister。
- 建立组件与 World 的运行时关系。

例如一个未注册的静态网格组件，即使设置了网格资源，也不会正常参与场景渲染。

## **2. PreRegisterAllComponents**

Actor 执行批量组件注册前的回调。

```
void AMyActor::PreRegisterAllComponents()
{
    Super::PreRegisterAllComponents();

    // 组件注册前的相关准备
}
```

## **3. PostRegisterAllComponents**

Actor 完成对应的组件注册阶段后调用。

```
void AMyActor::PostRegisterAllComponents()
{
    Super::PostRegisterAllComponents();

    // 此时可以执行依赖已注册组件的处理
}
```

需要注意，组件注册在编辑器中同样可能发生，并且组件可以被注销后重新注册。

对于具有原生 RootComponent 的 Actor，部分注册流程发生在构造脚本之前；对于没有原生根组件的蓝图 Actor，注册可能延迟至构造阶段。

# **六、Actor 组件初始化阶段**

完成 Actor 构造和相关组件注册之后，将进入游戏初始化阶段。

这一阶段主要涉及三个函数。

## **1. PreInitializeComponents**

在 Actor 的组件执行 InitializeComponent 之前调用。

```
void AMyCharacter::PreInitializeComponents()
{
    Super::PreInitializeComponents();

    // 在组件初始化之前准备必要的数据
    CurrentHealth = MaxHealth;
}
```

适合在组件初始化之前准备依赖的数据。

但在实际项目中，使用频率低于 PostInitializeComponents。

## **2. InitializeComponent**

这是 `UActorComponent` 的生命周期函数，而不是 AActor 的函数。

例如，设计一个战斗组件：

```
UCombatComponent::UCombatComponent()
{
    // 表示该组件需要执行 InitializeComponent
    bWantsInitializeComponent = true;
}
```

```
void UCombatComponent::InitializeComponent()
{
    Super::InitializeComponent();

    // 获取所属 Actor
    OwnerCharacter = Cast<ACharacter>(GetOwner());

    // 初始化战斗组件内部数据
    CurrentComboIndex = 0;
    bIsAttacking = false;
}
```

常见用途包括：

- 初始化组件内部状态。
- 获取所属 Actor。
- 初始化技能组件。
- 准备移动组件数据。
- 建立组件内部运行时数据结构。

不是所有组件都会自动执行 InitializeComponent，通常需要组件已注册并设置 `bWantsInitializeComponent`。

同时，不应该依赖多个不同组件之间的 InitializeComponent 调用顺序。

## **3. PostInitializeComponents**

Actor 完成对应的组件初始化阶段后执行。

```
void AMyCharacter::PostInitializeComponents()
{
    Super::PostInitializeComponents();

    // 此时角色的组件已经完成该阶段初始化

    CombatComponent =
        FindComponentByClass<UCombatComponent>();

    HealthComponent =
        FindComponentByClass<UHealthComponent>();

    // 建立战斗组件和生命值组件之间的联系
    if (CombatComponent && HealthComponent)
    {
        CombatComponent->SetHealthComponent(
            HealthComponent
        );
    }
}
```

这个函数在大型游戏架构设计中非常有用。

例如角色有以下组件：

<img width="735" height="476" alt="image" src="https://github.com/user-attachments/assets/6fc6636b-2970-4081-be2b-189c88e2df42" />

## **4. PostInitializeComponents 和 BeginPlay 的区别**

这是一个经典面试问题。

|对比项|PostInitializeComponents|BeginPlay|
|---|---|---|
|调用时机|组件初始化完成后|Actor 进入游戏运行阶段|
|组件是否已初始化|是|是|
|游戏世界是否已开始运行|不一定|已进入相应游戏阶段|
|建立内部组件依赖|非常适合|可以|
|启动 AI、定时器|通常不推荐|适合|
|其他 Actor 是否全部准备好|不保证|也不保证|

一般可以将初始化分为两部分：

```
void AMyCharacter::PostInitializeComponents()
{
    Super::PostInitializeComponents();

    // 初始化自身内部结构
    // 建立各组件之间的依赖
}
```

```
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    // 开始游戏逻辑
    // 绑定运行时事件
    // 启动定时器
    // 注册到战斗管理系统
}
```

# **七、Actor 运行阶段**

## **1. BeginPlay（开始游戏）**

BeginPlay 是最常用的 Actor 生命周期函数之一。

```
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    // 初始化角色运行时生命值
    CurrentHealth = MaxHealth;

    // 绑定伤害事件
    OnTakeAnyDamage.AddDynamic(
        this,
        &AMyCharacter::HandleDamage
    );

    // 启动定时器
    GetWorldTimerManager().SetTimer(
        HealthRegenTimer,
        this,
        &AMyCharacter::RegenerateHealth,
        1.0f,
        true
    );
}
```

常见用途：

- 初始化游戏运行时数据。
- 注册事件、绑定委托。
- 启动定时器。
- 注册到 Subsystem（子系统）。
- 初始化战斗逻辑。
- 启动 AI。
- 加载运行时需要的资源。

## **2. Actor 和 Component 的 BeginPlay 谁先执行？**

正常情况下，Actor 基类的 `AActor::BeginPlay()` 会调用已有且符合条件的组件的 BeginPlay，然后触发 Actor 的蓝图 BeginPlay。

但是需要注意 C++ 重写函数中的 `Super::BeginPlay()` 位置。

```
void AMyActor::BeginPlay()
{
    // 这里可能早于组件的 BeginPlay
    UE_LOG(LogTemp, Log, TEXT("Before Super"));

    Super::BeginPlay();

    // 正常情况下，已有组件已执行 BeginPlay
    UE_LOG(LogTemp, Log, TEXT("After Super"));
}
```

1. C++ 派生类 BeginPlay 进入
2. 执行 Super::BeginPlay() 之前的代码
3. AActor::BeginPlay()
	注册相关 Tick 函数
	调用符合条件的组件 BeginPlay
	触发 ReceiveBeginPlay（蓝图 BeginPlay）
4. 执行 Super::BeginPlay() 之后的代码
5. BeginPlay 返回

因此，**不能简单地说 Actor 的 BeginPlay 一定在 Component 的 BeginPlay 之后执行。**需要具体看是指 C++ 重写函数、基类函数还是蓝图事件。

## **3. 不同 Actor 的 BeginPlay 执行顺序固定吗？**

不要依赖不同 Actor 之间的 BeginPlay 顺序。

假设场景中有：

```
BattleManager
PlayerCharacter
BossCharacter
UIManager
```

不能假设 BattleManager 的 BeginPlay 一定比 PlayerCharacter 先执行。

例如：

```
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    // 找到了 BattleManager
    ABattleManager* Manager = FindBattleManager();

    // 但不代表 BattleManager 已经执行了 BeginPlay
}
```

大型项目通常使用显式初始化机制解决：

- Subsystem 管理基础系统生命周期。
- 初始化完成事件。
- Init / Start 两阶段初始化。
- 依赖注册机制。
- 游戏状态机控制游戏启动流程。
- GAS 的 AbilityActorInfo 初始化机制。

仅仅通过 Delay 延迟一帧，并不能从架构上保证初始化顺序。

## **4. Tick（帧更新）**

Tick 是 Actor 在游戏运行期间的周期性更新函数。

```
AMyActor::AMyActor()
{
    // 允许 Actor Tick
    PrimaryActorTick.bCanEverTick = true;

    // 默认启用 Tick
    PrimaryActorTick.bStartWithTickEnabled = true;

    // 0 表示不额外限制 Tick 更新间隔
    PrimaryActorTick.TickInterval = 0.0f;
}
```

```
void AMyActor::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    // DeltaTime：本次更新经过的游戏时间
    FVector Offset =
        GetActorForwardVector() * MoveSpeed * DeltaTime;

    AddActorWorldOffset(Offset);
}
```

### **为什么移动要乘以 DeltaTime？**

假设移动速度为 600 cm/s。

|帧率|每帧时间|每帧移动距离|每秒移动距离|
|---|---|---|---|
|30 FPS|0.0333 秒|20 cm|600 cm|
|60 FPS|0.0167 秒|10 cm|600 cm|
|120 FPS|0.0083 秒|5 cm|600 cm|

乘以 DeltaTime，可以使简单的速度积分不直接依赖帧率。

不过，复杂物理模拟、碰撞和数值积分仍可能受到时间步长的影响。

## **5. Tick Group（Tick 更新组）**

Actor 的 Tick 可以设置在不同的引擎更新阶段执行。

<img width="737" height="423" alt="image" src="https://github.com/user-attachments/assets/1d75d80d-a6a1-4edb-82d0-cee67fa96a21" />

```
AMyActor::AMyActor()
{
    PrimaryActorTick.bCanEverTick = true;

    // 在物理模拟完成后更新
    PrimaryActorTick.TickGroup = TG_PostPhysics;
}
```

也可以设置 Tick Prerequisite（Tick 前置依赖）。

```
// 当前 Actor 等待 TargetActor 的 Tick 完成后再 Tick
AddTickPrerequisiteActor(TargetActor);
```

在动作类游戏中，如果武器攻击检测依赖角色移动后的坐标，就需要考虑 Tick Group、骨骼动画更新以及相关 Tick 依赖，否则可能出现使用上一帧位置进行攻击检测的问题。

Epic Developer Community

## **6. 如何优化 Actor Tick？**

```
// 禁用 Tick
SetActorTickEnabled(false);

// 重新启用 Tick
SetActorTickEnabled(true);

// 每隔约 0.2 秒 Tick
SetActorTickInterval(0.2f);
```

实际项目中的优化方式：

|场景|推荐方式|
|---|---|
|角色移动、实时战斗|每帧更新|
|普通 NPC 低频状态检查|降低 Tick 频率|
|技能冷却结束|Timer|
|生命值变化|委托、事件驱动|
|静态场景物体|禁用 Tick|
|大量远距离 NPC|分帧更新、LOD 更新策略|
|大量同类对象|集中式管理、批量更新|

注意，禁用 Actor 的 Tick 不代表其所有组件的 Tick 都会自动禁用。

# **八、Actor 销毁阶段**

Actor 的销毁可以分为两个层次：

1. 游戏逻辑层的销毁。
2. UObject 内存层的销毁。

<img width="738" height="711" alt="image" src="https://github.com/user-attachments/assets/31d7c5b7-2ba4-451a-94af-901b6763e7e3" />

## **1. Destroy（请求销毁 Actor）**

```
EnemyActor->Destroy();
```

或者 Actor 销毁自己：

```
void AEnemy::Die()
{
    Destroy();
}
```

Destroy 不等价于 C++ 中的 delete。

```
// 错误：不要手动 delete Actor
delete EnemyActor;
```

调用 Destroy 后，引擎会进行相应的 Actor 销毁处理，包括结束游戏逻辑、移除 Actor、清理相关组件和网络关系，并使对象进入后续可回收状态。

**Destroy 不会立即释放 Actor 所占用的内存。**

Epic API 将 Actor 销毁描述为延迟销毁，但 EndPlay 等部分逻辑清理可以在 Destroy 调用过程中发生。实际内存释放由后续 GC 流程完成。

Epic Developer Community

## **2. Destroy 后指针为什么不一定为空？**

```
AActor* Enemy = GetEnemy();

Enemy->Destroy();

// 指针中可能仍然保存原来的内存地址
if (Enemy != nullptr)
{
    // 不代表 Enemy 仍然是有效 Actor
}
```

<img width="736" height="446" alt="image" src="https://github.com/user-attachments/assets/5ce4e70a-d3fd-4270-b3e8-301e18f823dd" />

正确判断方式：

```
if (IsValid(Enemy))
{
    Enemy->DoSomething();
}
```

对于需要长期缓存、但不负责对象生命周期的引用，更推荐使用弱引用：

```
TWeakObjectPtr<AActor> TargetActor;
```

```
if (AActor* Target = TargetActor.Get())
{
    // 目标当前有效
    FVector Location = Target->GetActorLocation();
}
```

需要注意，`IsValid` 并不能安全检测任意已经释放内存的悬空裸指针，因此长期保存 UObject 引用仍应使用正确的 UE 指针管理方式。

即使通过 `UPROPERTY()` 标记的 `TObjectPtr<AActor>` 持有 Actor，也不能阻止该 Actor 被显式 Destroy。

## **3. EndPlay（结束游戏逻辑）**

这是 Actor 游戏逻辑清理阶段最重要的生命周期函数。

```
void AMyCharacter::EndPlay(
    const EEndPlayReason::Type EndPlayReason)
{
    // 清理定时器
    GetWorldTimerManager().ClearTimer(HealthRegenTimer);

    // 解绑事件
    OnTakeAnyDamage.RemoveDynamic(
        this,
        &AMyCharacter::HandleDamage
    );

    // 从战斗管理器注销
    // 取消异步任务
    // 清理运行时引用

    Super::EndPlay(EndPlayReason);
}
```

适合处理：

- 清理 Timer（定时器）。
- 解绑 Delegate（委托）。
- 取消异步任务。
- 从管理系统中注销。
- 停止运行时逻辑。
- 清理外部对象引用。
- 释放游戏业务层资源。

### **EndPlayReason（结束原因）**

```
namespace EEndPlayReason
{
    enum Type
    {
        Destroyed,           // Actor 被显式销毁

        LevelTransition,     // 关卡切换

        EndPlayInEditor,     // 编辑器结束 PIE

        RemovedFromWorld,    // 从 World 移除，例如流式关卡卸载

        Quit                 // 游戏退出
    };
}
```

因此 EndPlay 并不是只有调用 Destroy 时才会触发。

Actor 生命周期结束的各种路径，例如关卡卸载、退出游戏，都可能触发 EndPlay。

Epic Developer Community

## **4. Destroyed（显式销毁回调）**

```
void AMyEnemy::Destroyed()
{
    Super::Destroyed();

    UE_LOG(LogTemp, Log, TEXT("Enemy Destroyed"));
}
```

Destroyed 主要用于 Actor 被显式销毁时的回调，而不是所有结束游戏的情况。

### **EndPlay 和 Destroyed 的区别**

|场景|EndPlay|Destroyed|
|---|---|---|
|调用 Destroy|通常执行|执行|
|SetLifeSpan 到期|通常执行|执行|
|普通关卡切换|执行|通常不执行|
|流式关卡卸载|执行|通常不执行|
|停止 PIE|执行|通常不执行|
|游戏退出|正常退出流程中执行|通常不执行|

表格假设 Actor 已经进入游戏运行阶段。

在常规显式销毁路径中，`AActor::Destroyed()` 的基类实现会通过 `RouteEndPlay` 触发相应的 EndPlay 处理，因此不能将两个回调理解为完全独立的阶段。

**通常将通用游戏清理逻辑放在 EndPlay，而不是 Destroyed。**

另外，角色死亡也不等于 Actor 销毁。

例如一个 Boss 死亡后还需要播放死亡动画、掉落奖励、保留尸体，因此应该设计独立的死亡逻辑 `Die()`，而不是把角色死亡业务全部放到 Destroyed 中。

## **5. SetLifeSpan（设置 Actor 生存时间）**

```
// 5 秒后自动销毁
SetLifeSpan(5.0f);
```

常见使用场景：

- 子弹。
- 投射物。
- 临时攻击判定 Actor。
- 临时特效 Actor。
- 死亡后的敌人尸体。

```
// 取消生存时间限制
SetLifeSpan(0.0f);
```

其内部主要利用 Timer 实现，到期后通过 `LifeSpanExpired()` 进入销毁流程。

# **九、Actor 的 GC 销毁阶段**

Actor 继承自 UObject，因此最终内存回收由 UE 的 GC 系统负责。

## **1. BeginDestroy**

当对象进入真正的销毁流程时，BeginDestroy 被调用。

```
void AMyActor::BeginDestroy()
{
    // 释放或发起释放 UObject 层资源
    // 例如非 UObject 的底层资源

    Super::BeginDestroy();
}
```

BeginDestroy 与 EndPlay 最大的区别是：

- EndPlay：结束游戏逻辑。
- BeginDestroy：开始 UObject 层面的销毁。

此时 World、组件以及其他 UObject 可能已处于清理过程中。

不应该在 BeginDestroy 中进行依赖正常游戏环境的复杂业务逻辑。

## **2. IsReadyForFinishDestroy**

用于判断对象是否已经具备完成销毁的条件。

例如一个对象持有 GPU 资源，需要等待 Render Thread（渲染线程）完成相关释放操作。

<img width="737" height="514" alt="image" src="https://github.com/user-attachments/assets/85310f6d-2574-4f3d-9eab-f84c81069633" />

如果 IsReadyForFinishDestroy 返回 false，引擎可以延迟最终销毁。

## **3. FinishDestroy**

```
void AMyActor::FinishDestroy()
{
    // 最终销毁前的必要清理

    Super::FinishDestroy();
}
```

FinishDestroy 执行后，对象进入最终内存回收过程。

### **Destroy、EndPlay、BeginDestroy、FinishDestroy 对比**

|函数|所属层次|核心作用|
|---|---|---|
|Destroy|Actor|请求销毁|
|EndPlay|Actor|游戏逻辑清理|
|Destroyed|Actor|显式销毁回调|
|BeginDestroy|UObject|开始底层资源销毁|
|IsReadyForFinishDestroy|UObject|判断是否可以完成销毁|
|FinishDestroy|UObject|最终销毁处理|
|C++ 析构函数|C++ 对象|最终对象析构|

**普通游戏业务代码重点关注 EndPlay；涉及引擎底层资源、渲染资源等开发时，才更需要关注 BeginDestroy 和 FinishDestroy。**

# **十、SpawnActor 底层执行流程**

这是 Actor 生命周期中非常重要的源码知识。

## **1. 普通 SpawnActor**

```
FActorSpawnParameters SpawnParams;

// 设置 Actor 的 Owner
SpawnParams.Owner = this;

// 设置行为发起者，类型为 APawn
SpawnParams.Instigator = GetInstigator();

// 设置生成时的碰撞处理策略
SpawnParams.SpawnCollisionHandlingOverride =
    ESpawnActorCollisionHandlingMethod::AlwaysSpawn;

// 生成 Actor
AMyProjectile* Projectile =
    GetWorld()->SpawnActor<AMyProjectile>(
        ProjectileClass,
        SpawnLocation,
        SpawnRotation,
        SpawnParams
    );
```

简化的引擎内部调用链：

```
UWorld::SpawnActor
    │
    ├── 检查 Actor Class、World 等参数
    │
    ├── NewObject<AActor>
    │     ├── 对象内存分配
    │     ├── C++ Constructor
    │     └── UObject 属性初始化
    │
    ├── PostSpawnInitialize
    │     ├── 设置 Owner / Instigator 等信息
    │     ├── 初始化原生组件相关状态
    │     ├── 处理部分组件注册流程
    │     └── PostActorCreated
    │
    └── FinishSpawning
          ├── ExecuteConstruction
          │     ├── 蓝图组件构造
          │     ├── Construction Script
          │     └── OnConstruction
          │
          └── PostActorConstruction
                ├── PreInitializeComponents
                ├── InitializeComponents
                ├── PostInitializeComponents
                └── 满足条件时 DispatchBeginPlay
```

这是便于理解的源码主干，省略了碰撞处理、网络状态、注册分支和各种条件检查，不代表所有函数在任何情况下都会立即执行。

## **2. SpawnActor 返回时，BeginPlay 执行了吗？**

如果 World 已经开始游戏，并且不存在其他推迟 BeginPlay 的条件，那么普通 SpawnActor 返回之前，Actor 通常已经执行了 BeginPlay。

例如：

```
AMyProjectile* Projectile =
    GetWorld()->SpawnActor<AMyProjectile>(
        ProjectileClass,
        Location,
        Rotation
    );

// 此时 Projectile 可能已经执行完 BeginPlay
Projectile->Damage = 100.0f;
```

假设 Projectile 内部：

```
void AMyProjectile::BeginPlay()
{
    Super::BeginPlay();

    // 此时可能读取到的是默认伤害值
    UE_LOG(LogTemp, Log, TEXT("Damage: %f"), Damage);
}
```

如果希望在 BeginPlay 之前传入伤害值，该怎么办？

答案就是 Deferred Spawn（延迟生成）。

# **十一、SpawnActorDeferred（延迟生成）**

## **1. 延迟生成原理**

SpawnActorDeferred 会先完成 Actor 的早期创建，但暂缓完整构造流程。

开发者可以先设置运行时数据，再继续 Actor 的剩余初始化流程。

<img width="738" height="578" alt="image" src="https://github.com/user-attachments/assets/e88c51f7-dd93-459a-bf27-c958d3a64d32" />

## **2. C++ 使用方式**

```
FTransform SpawnTransform(
    SpawnRotation,
    SpawnLocation
);

// 第一步：创建一个尚未完成构造的 Actor
AMyProjectile* Projectile =
    GetWorld()->SpawnActorDeferred<AMyProjectile>(
        ProjectileClass,
        SpawnTransform,
        this,
        GetInstigator(),
        ESpawnActorCollisionHandlingMethod::AlwaysSpawn
    );

if (IsValid(Projectile))
{
    // 第二步：传入运行时初始化数据
    Projectile->Damage = 100.0f;
    Projectile->AttackSpeed = 2000.0f;
    Projectile->TeamID = 1;

    // 第三步：完成 Actor 生成流程
    Projectile->FinishSpawning(SpawnTransform);
}
```

在 FinishSpawning 之后，Actor 会继续执行构造、组件初始化，并在符合条件时进入 BeginPlay。

Epic Developer Community

注意，延迟生成阶段的 Actor 尚未完整初始化，尤其不能假设蓝图构造创建的组件已经存在。

<img width="1219" height="1290" alt="image" src="https://github.com/user-attachments/assets/df1887ae-e4a4-419f-8180-b4ef39efe39f" />

## **3. 蓝图中的 Expose on Spawn**

```
UPROPERTY(
    EditAnywhere,
    BlueprintReadWrite,
    meta = (ExposeOnSpawn = "true")
)
float Damage = 10.0f;
```

设置 ExposeOnSpawn 后，蓝图的 SpawnActor 节点会暴露对应的参数输入引脚。

<img width="498" height="464" alt="image" src="https://github.com/user-attachments/assets/774bafda-1aed-4fb3-b68f-8914a6a7e8c0" />

蓝图可以在 Actor 完成构造和进入 BeginPlay 之前为属性赋值。

## **4. 动作游戏中 Deferred Spawn 的使用场景**

|Actor 类型|需要提前传入的数据|
|---|---|
|投射物 Projectile|伤害、速度、攻击者|
|技能 Actor|技能 ID、等级、技能配置|
|怪物 Actor|怪物配置、等级、阵营|
|召唤物 Actor|召唤者、持续时间、属性|
|攻击判定 Actor|攻击范围、伤害参数|
|武器 Actor|武器 ID、强化等级|

# **十二、Actor 与网络同步生命周期**

多人游戏中，服务器和客户端分别拥有各自的 Actor 实例。

<img width="738" height="626" alt="image" src="https://github.com/user-attachments/assets/6203c569-6f42-4830-9ebb-4148f4590cf7" />

## **1. BeginPlay 会在服务器和客户端都执行吗？**

会。对于服务器生成且复制到客户端的 Actor，服务器和客户端各自的实例通常都会执行 BeginPlay。

```
void AMyActor::BeginPlay()
{
    Super::BeginPlay();

    if (HasAuthority())
    {
        // Authority：权威端逻辑
        // 对于服务器生成的复制 Actor，通常是服务器
        InitializeServerCombat();
    }

    // 根据运行环境初始化本地表现
}
```

需要注意，HasAuthority 判断的是当前 Actor 的网络权威角色，并不绝对等价于判断当前进程是否是服务器。客户端本地生成的不复制 Actor 也可能拥有 Authority。

## **2. 客户端 BeginPlay 时复制属性一定有效吗？**

不能笼统地认为全部网络依赖都已经准备好。

对于动态复制的 Actor，初始复制数据通常会在客户端 BeginPlay 之前得到处理。但是：

- 后续变化的复制属性可能还没有到达。
- 引用的其他 Actor 可能尚未完成网络解析。
- Controller 可能尚未关联。
- PlayerState 可能尚未同步完成。
- GAS 的 OwnerActor、AvatarActor 可能还未建立联系。

因此网络业务通常需要结合其他回调。

|函数|用途|
|---|---|
|BeginPlay|Actor 基础游戏初始化|
|PostNetInit|动态网络 Actor 的初始复制处理阶段|
|OnRep_XXX|复制属性变化后的处理|
|PossessedBy|Pawn 被 Controller 控制时的相关处理|
|OnRep_PlayerState|客户端 PlayerState 同步后的处理|
|EndPlay|Actor 游戏逻辑清理|

## **3. 结合 GAS 的初始化问题**

假设将 ASC（Ability System Component，技能系统组件）放在 PlayerState 中。

此时 Character 执行 BeginPlay，并不保证客户端 PlayerState 已经准备好。

一种常见设计是：

```
void AMyCharacter::PossessedBy(
    AController* NewController)
{
    Super::PossessedBy(NewController);

    // 服务器侧建立 GAS ActorInfo
    InitializeAbilitySystem();
}
```

```
void AMyCharacter::OnRep_PlayerState()
{
    Super::OnRep_PlayerState();

    // 客户端 PlayerState 同步后建立 GAS ActorInfo
    InitializeAbilitySystem();
}
```

```
void AMyCharacter::InitializeAbilitySystem()
{
    AMyPlayerState* PS =
        GetPlayerState<AMyPlayerState>();

    if (!IsValid(PS))
    {
        return;
    }

    UAbilitySystemComponent* ASC =
        PS->GetAbilitySystemComponent();

    if (IsValid(ASC))
    {
        // OwnerActor：拥有技能系统的对象
        // AvatarActor：实际执行技能的角色实体
        ASC->InitAbilityActorInfo(PS, this);
    }
}
```

这样可以避免单纯依赖 BeginPlay 导致 GAS 初始化时机错误。

具体初始化入口仍取决于 ASC 放在 Character 还是 PlayerState 中，以及项目的角色控制、重生和网络架构。

# **十三、Actor 生命周期与对象池**

在鸣潮这类动作游戏中，技能投射物、攻击特效、临时判定对象等可能被高频创建和销毁。

如果每次都执行：

```
SpawnActor();
Destroy();
```

会产生一定的开销，包括：

- UObject 内存分配。
- Actor 初始化。
- 组件创建与注册。
- 渲染和物理状态创建。
- GC 回收压力。
- 内存访问和缓存开销。

因此对于适合复用的高频对象，可以采用 Object Pool（对象池）。

<img width="739" height="560" alt="image" src="https://github.com/user-attachments/assets/ab5576f1-6098-4fff-adea-9a541c20729e" />

## **1. 对象池重新激活 Actor 会执行 BeginPlay 吗？**

通常不会。

因为对象没有被真正销毁，也没有重新进入引擎的游戏生命周期。

因此对象池应该设计自己的业务生命周期。

```
// 从对象池取出时调用
void AMyProjectile::OnAcquire()
{
    // 恢复显示
    SetActorHiddenInGame(false);

    // 恢复碰撞
    SetActorEnableCollision(true);

    // 恢复 Tick
    SetActorTickEnabled(true);

    // 重置运行时数据
    bHasHit = false;
}
```

```
// 归还对象池时调用
void AMyProjectile::OnRelease()
{
    // 隐藏 Actor
    SetActorHiddenInGame(true);

    // 禁止碰撞
    SetActorEnableCollision(false);

    // 禁止 Actor Tick
    SetActorTickEnabled(false);

    // 清理定时器和生存时间
    GetWorldTimerManager().ClearAllTimersForObject(this);
    SetLifeSpan(0.0f);

    // 清理上一次攻击的数据
    HitActors.Reset();

    // 清理攻击者引用
    SetOwner(nullptr);
    SetInstigator(nullptr);
}
```

以上只是简化示例。实际项目还需要停止移动组件、组件 Tick、粒子效果、音频、异步回调，以及处理网络复制状态等。

## **2. 对象池中最容易出现的问题**

例如第一次发射投射物：

```
Damage = 100
Owner = PlayerA
HitActors = [Enemy1, Enemy2]
```

归还对象池后，没有清理 HitActors。

第二次发射投射物：

```
Damage = 200
Owner = PlayerB
HitActors = [Enemy1, Enemy2]  ← 上一次残留数据
```

此时投射物可能认为 Enemy1 和 Enemy2 已经被命中，导致攻击判定错误。

所以对象池需要明确区分两种生命周期：

|生命周期|相关函数|
|---|---|
|引擎生命周期|Constructor、BeginPlay、EndPlay、GC|
|业务复用生命周期|OnAcquire、Reset、OnRelease|

# **十四、实际战斗系统中如何分配生命周期逻辑**

以一个动作类游戏角色为例，推荐将不同初始化职责放在对应阶段。

|生命周期|角色系统中的职责|
|---|---|
|Constructor|创建战斗、技能、碰撞等默认组件|
|OnConstruction|更新攻击范围、编辑器预览|
|PostInitializeComponents|建立组件之间的依赖|
|BeginPlay|注册战斗系统、绑定运行时事件|
|PossessedBy|初始化服务器角色控制相关逻辑|
|OnRep_PlayerState|初始化客户端 GAS 等网络依赖|
|Tick|实时更新逻辑|
|Die（自定义）|死亡动画、掉落、停止战斗|
|OnAcquire（自定义）|对象池激活与状态重置|
|OnRelease（自定义）|对象池归还与状态清理|
|EndPlay|解绑事件、清理 Timer、注销系统|
|BeginDestroy|特殊底层资源释放|

其中需要特别区分：

```
角色死亡 ≠ Actor 销毁
Actor 隐藏 ≠ Actor 销毁
Actor 销毁 ≠ 立即释放内存
组件创建 ≠ 组件注册
组件注册 ≠ 组件初始化
Actor BeginPlay ≠ 所有游戏系统准备完成
```

# **十五、Actor 生命周期经典面试题**

## **1. UE Actor 的生命周期有哪些阶段？**

主要分为 UObject 创建与属性初始化、Actor 构造、组件注册、组件初始化、游戏运行、游戏逻辑销毁以及 GC 内存回收阶段。

最核心的函数：

```
Constructor
    ↓
OnConstruction（动态生成路径）
    ↓
PreInitializeComponents
    ↓
PostInitializeComponents
    ↓
BeginPlay
    ↓
Tick
    ↓
EndPlay
    ↓
BeginDestroy
    ↓
FinishDestroy
```

## **2. Constructor 和 BeginPlay 有什么区别？**

Constructor 用于建立默认属性和默认组件结构，也会参与 CDO 创建。

BeginPlay 用于实际游戏实例的运行时初始化，此时 Actor 已进入游戏运行阶段。

构造函数不能依赖实际游戏世界中的其他对象。

## **3. 为什么 CreateDefaultSubobject 不能放在 BeginPlay？**

因为它依赖对象构造期间的 FObjectInitializer 上下文，负责建立 UE 默认子对象体系。

运行时动态创建组件，应使用 NewObject，并根据需要进行附着和注册。

## **4. Construction Script 和 BeginPlay 有什么区别？**

Construction Script 可以在编辑器中重复执行，主要用于构造和预览 Actor。

BeginPlay 用于游戏逻辑初始化，通常在 Actor 每次进入游戏生命周期时执行一次。

## **5. PostLoad 和 PostActorCreated 的区别？**

PostLoad 对应从磁盘反序列化加载 Actor 的路径。

PostActorCreated 对应新生成 Actor 的路径，发生在构造脚本执行之前。

## **6. SpawnActor 返回之前是否已经执行 BeginPlay？**

如果 World 已经开始游戏，并且 Actor 满足进入 BeginPlay 的条件，通常已经执行。

如果需要提前传入数据，可以使用 SpawnActorDeferred。

## **7. Actor 和 Component 的 BeginPlay 谁先执行？**

在 AActor::BeginPlay 的基类实现中，通常先执行已有组件的 BeginPlay，再触发 Actor 蓝图 BeginPlay。

但 C++ 派生类在调用 Super::BeginPlay 之前的代码，可以早于组件 BeginPlay。

## **8. 不同 Actor 的 BeginPlay 顺序可以依赖吗？**

不建议依赖。

Actor 创建方式、关卡加载、网络复制等都可能影响顺序。应通过显式初始化、Subsystem、事件通知等机制处理依赖。

## **9. Destroy 和 delete 有什么区别？**

Destroy 是 UE 的 Actor 销毁接口，负责游戏世界和 UObject 生命周期相关处理。

delete 是 C++ 的直接对象析构和内存释放机制，不能用于手动销毁 UE Actor。

## **10. Destroy 后 Actor 指针还存在，为什么？**

因为 Destroy 不会立即释放 UObject 内存，指针也不一定立即被置空。

应该使用 IsValid 和正确的 UObject 指针类型判断对象有效性。

## **11. EndPlay 和 BeginDestroy 有什么区别？**

EndPlay 是游戏逻辑生命周期结束，用于业务清理。

BeginDestroy 是 UObject 销毁阶段，用于底层资源释放等处理。

两者执行时机可能相隔较长时间。

## **12. EndPlay 和 Destroyed 有什么区别？**

Destroyed 主要对应显式销毁 Actor。

EndPlay 覆盖更加广泛的游戏结束场景，包括关卡切换、流式关卡卸载、停止 PIE 等。

通用业务清理优先放在 EndPlay。

## **13. Actor 禁用 Tick 后，组件还会 Tick 吗？**

可能会。

Actor 与 ActorComponent 拥有各自的 TickFunction，需要分别管理。

```
SetActorTickEnabled(false);

MyComponent->SetComponentTickEnabled(false);
```

## **14. 对象池复用时会重新调用 BeginPlay 吗？**

通常不会。

对象池没有真正销毁 Actor，所以需要自定义 OnAcquire、OnRelease、Reset 等复用生命周期函数。

## **15. Actor 执行 EndPlay 后一定会被 GC 回收吗？**

不一定。

例如流式关卡卸载后，如果对象尚未被 GC，而关卡又很快重新加载，在特定配置和条件下可能重新使用原有 Actor 实例，其成员变量甚至可能保留之前的值。

这也是为什么不能简单地将 EndPlay 理解为 UObject 的最终死亡。

Epic Developer Community

# **十六、相关引擎源码位置**

如果需要进一步深入 UE 源码，可以重点阅读以下文件：

|源码文件|主要关注内容|
|---|---|
|`Engine/Private/LevelActor.cpp`|SpawnActor、DestroyActor|
|`Engine/Private/Actor.cpp`|Actor 基础生命周期|
|`Engine/Private/ActorConstruction.cpp`|ExecuteConstruction、构造流程|
|`Engine/Private/ActorComponent.cpp`|组件注册、初始化|
|`Engine/Private/Level.cpp`|关卡 Actor 初始化|
|`Engine/Private/World.cpp`|World 生命周期管理|
|`CoreUObject/Private/UObject/UObjectGlobals.cpp`|UObject 创建|
|`CoreUObject/Private/UObject/GarbageCollection.cpp`|GC 垃圾回收|
|`Engine/Private/TickTaskManager.cpp`|Tick 调度管理|

不同 UE5 版本的源码位置及内部实现可能有所调整。

# **十七、核心知识总结**

对于 UE 动作类游戏客户端岗位，建议重点掌握以下九个函数及其区别：

|函数|记忆口诀|
|---|---|
|**Constructor**|创建默认结构|
|**OnConstruction**|根据配置构造 Actor|
|**RegisterComponent**|组件进入世界|
|**PostInitializeComponents**|建立组件内部依赖|
|**BeginPlay**|开始游戏业务|
|**Tick**|更新游戏逻辑|
|**Destroy**|请求销毁 Actor|
|**EndPlay**|清理游戏业务|
|**BeginDestroy / FinishDestroy**|底层销毁与内存回收|

真正理解 Actor 生命周期的关键，是将 **UObject 对象生命周期、Actor 游戏生命周期、Component 组件生命周期、网络生命周期、业务生命周期** 区分开来。

这五种生命周期相互关联，但并不完全等价。大型 UE 游戏项目中的初始化顺序错误、网络引用为空、对象池数据残留、异步回调访问已销毁对象等问题，很多都可以从这些生命周期之间的关系入手排查。
