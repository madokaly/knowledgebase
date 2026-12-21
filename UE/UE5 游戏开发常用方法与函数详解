# UE5 游戏开发常用方法与函数详解

以 **UE5 C++ 游戏客户端开发、第三人称动作游戏、战斗系统开发** 为背景，系统整理实际项目中经常使用的函数。

重点讲解以下几个方面。

- 函数属于哪个类。
- 函数的作用及底层原理。
- 参数和返回值的含义。
- 实际游戏开发中的应用场景。
- 容易出现的错误及性能问题。
- 高频面试考点。

我还整理了一份包含 **128 个常用条目、10 个分类、39 个优先掌握条目** 的离线速查手册，支持中文搜索、函数名搜索、分类筛选和展开代码示例。

**:chatgpt-content-reference{index="20"}[UE5-Gameplay-API.html](sandbox:/workspace/scratch/8f2d560104b5/UE5-Gameplay-API.html)**

手册和下文的 C++ 示例均为教学片段，部分变量、类和碰撞通道需要根据项目配置。手册已通过结构和交互逻辑检查，尚未进行浏览器画面检查及 UE 工程编译验证。

---

# 一、UE5 常用函数知识体系

建议按照以下顺序学习。

| 序号 | 模块 | 核心函数与类 | 重要程度 |
|---|---|---|---|
| 1 | 生命周期 | BeginPlay、Tick、EndPlay | ★★★★★ |
| 2 | 对象获取 | GetWorld、GetOwner、GetController | ★★★★★ |
| 3 | 对象创建与销毁 | SpawnActor、NewObject、Destroy | ★★★★★ |
| 4 | 类型转换 | Cast、IsA、IsValid | ★★★★★ |
| 5 | 组件管理 | CreateDefaultSubobject、SetupAttachment | ★★★★★ |
| 6 | 坐标与旋转 | GetActorLocation、SetActorRotation | ★★★★★ |
| 7 | 数学计算 | FVector、FMath、FTransform | ★★★★★ |
| 8 | 角色移动 | AddMovementInput、LaunchCharacter | ★★★★★ |
| 9 | 碰撞检测 | LineTrace、Sweep、Overlap | ★★★★★ |
| 10 | 定时器 | SetTimer、ClearTimer | ★★★★★ |
| 11 | 动画系统 | Montage_Play、Montage_Stop | ★★★★★ |
| 12 | 事件与委托 | AddDynamic、Broadcast | ★★★★★ |
| 13 | 网络同步 | HasAuthority、OnRep、RPC | ★★★★★ |
| 14 | 资源加载 | LoadSynchronous、RequestAsyncLoad | ★★★★★ |
| 15 | 容器操作 | TArray、TMap、TSet | ★★★★★ |
| 16 | GAS 技能系统 | GiveAbility、TryActivateAbility | ★★★★★ |
| 17 | UI 系统 | CreateWidget、AddToViewport | ★★★★ |
| 18 | 游戏工具类 | UGameplayStatics | ★★★★★ |
| 19 | 调试工具 | UE_LOG、DrawDebug、ensure | ★★★★★ |
| 20 | 数据配置 | FindRow、DataAsset | ★★★★ |

这里的星级是按照动作游戏客户端开发的学习优先级划分。

---

# 二、Actor 生命周期相关函数

所属类主要为 `AActor`。

这是 UE 游戏开发中最基础的一组函数。

## 2.1 生命周期执行顺序

以下以运行期间动态生成的 Actor 为例，省略部分引擎内部步骤。

```mermaid
flowchart TD
    A["SpawnActor 生成对象"] --> B["Constructor 构造函数"]
    B --> C["PostActorCreated"]
    C --> D["OnConstruction 构造脚本"]
    D --> E["PreInitializeComponents"]
    E --> F["InitializeComponent 组件初始化"]
    F --> G["PostInitializeComponents"]
    G --> H["BeginPlay 开始游戏"]
    H --> I["Tick 持续更新"]
    I --> I
    I --> J["Destroy 或关卡卸载等"]
    J --> K["EndPlay 结束游戏"]
    K --> L["后续垃圾回收"]
```

从关卡加载的 Actor 和动态生成的 Actor 在初始化早期存在区别，例如加载路径会涉及 `PostLoad()`。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-actor-lifecycle?utm_source=chatgpt.com)

## 2.2 常用生命周期函数

| 函数 | 中文含义 | 常见用途 |
|---|---|---|
| Constructor | 构造函数 | 创建默认组件、设置默认值 |
| OnConstruction | 构造脚本 | 编辑器预览、根据配置生成内容 |
| PostInitializeComponents | 组件初始化完成 | 初始化组件之间的关系 |
| BeginPlay | 开始游戏 | 初始化运行时数据 |
| Tick | 帧更新 | 持续执行游戏逻辑 |
| EndPlay | 结束运行 | 清理事件、定时器、外部引用 |
| Destroy | 销毁请求 | 移除 Actor |
| SetLifeSpan | 设置生命周期 | 延迟销毁 |

## 2.3 Constructor 构造函数

```cpp
AMyCharacter::AMyCharacter()
{
    // 允许 Actor 执行 Tick
    PrimaryActorTick.bCanEverTick = true;

    // 初始化默认生命值
    MaxHealth = 100.0f;
    Health = MaxHealth;

    // 创建默认武器组件
    WeaponMesh =
        CreateDefaultSubobject<UStaticMeshComponent>(
            TEXT("WeaponMesh")
        );

    // 将武器挂接到角色骨骼插槽
    WeaponMesh->SetupAttachment(
        GetMesh(),
        TEXT("WeaponSocket")
    );
}
```

### 构造函数适合做什么？

- 创建默认组件。
- 设置默认属性。
- 设置碰撞配置。
- 设置组件父子关系。
- 设置 Tick 和网络复制默认参数。

### 构造函数不适合做什么？

```cpp
// 不建议在构造函数中执行这些运行时操作

GetWorld()->SpawnActor<AEnemy>();

UGameplayStatics::GetPlayerController(this, 0);

GetWorldTimerManager().SetTimer(...);
```

因为 UE 在创建 CDO（Class Default Object，类默认对象）时也会执行构造函数，此时不一定存在有效的游戏世界和玩家。

---

## 2.4 BeginPlay()

游戏开始运行时执行。

```cpp
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    // 初始化血量
    Health = MaxHealth;

    // 获取角色控制器
    AController* MyController = GetController();

    // 初始化技能系统
    InitSkillSystem();

    // 初始化武器
    InitWeapon();

    // 注册战斗事件
    BindCombatEvents();
}
```

### 常见用途

- 初始化角色运行时数据。
- 注册事件。
- 初始化战斗系统。
- 启动定时器。
- 请求异步资源加载。

### 高频面试问题

**BeginPlay 执行时，能否保证其他 Actor 已经初始化完成？**

不能。

尤其在多人游戏中，`BeginPlay()` 执行时，以下对象或数据都可能尚未准备好。

- PlayerState。
- Controller。
- 网络复制属性。
- 异步加载资源。
- 其他依赖的 Actor。

例如 GAS 初始化经常还需要结合：

```cpp
PossessedBy();
OnRep_PlayerState();
OnRep_Controller();
```

具体取决于 ASC 所属对象和项目初始化流程。

---

## 2.5 Tick()

每次调度更新时执行的函数，默认可以配置为每帧执行。

```cpp
void AMyCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    // 更新锁定目标
    UpdateLockTarget();

    // 更新武器轨迹检测
    UpdateWeaponTrace();

    // 更新角色转向
    UpdateRotation(DeltaTime);
}
```

### DeltaTime 是什么？

表示距离上一次更新经过的时间，单位为秒。

| 帧率 | 每帧时间 |
|---|---:|
| 30 FPS | 0.0333 秒 |
| 60 FPS | 0.0167 秒 |
| 120 FPS | 0.0083 秒 |

假设一个物体每秒需要移动 600 厘米。

```cpp
// 错误：每帧固定移动600厘米
Location.X += 600.0f;
```

```cpp
// 正确：根据经过的时间计算位移
Location.X += 600.0f * DeltaTime;
```

计算公式：

\[
位移 = 速度 \times 时间
\]

注意，并非所有函数都需要乘以 `DeltaTime`，例如后面讲到的 `AddMovementInput()`。

### Tick 优化相关函数

```cpp
// 关闭当前 Actor 的主 Tick
SetActorTickEnabled(false);

// 开启 Tick
SetActorTickEnabled(true);

// 每0.2秒更新一次
SetActorTickInterval(0.2f);

// 关闭组件 Tick
CombatComponent->SetComponentTickEnabled(false);
```

### Tick 执行顺序控制

```cpp
// 让武器检测组件等待骨骼网格组件更新
WeaponTraceComponent->AddTickPrerequisiteComponent(
    GetMesh()
);
```

| Tick Group | 中文含义 | 应用场景 |
|---|---|---|
| TG_PrePhysics | 物理模拟前 | 移动输入、物理准备 |
| TG_DuringPhysics | 物理模拟期间 | 不依赖最新物理结果的逻辑 |
| TG_PostPhysics | 物理模拟后 | 依赖物理结果的检测 |
| TG_PostUpdateWork | 更新后期 | 部分视觉表现 |

UE 支持通过 Tick Group 和 Tick 前置依赖控制不同对象的更新顺序。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/actor-ticking-in-unreal-engine?utm_source=chatgpt.com)

例如动作游戏中，武器判定应当尽量读取本次更新后的骨骼位置，否则可能出现攻击动画和攻击判定相差一帧的问题。

---

## 2.6 EndPlay()

```cpp
void AMyCharacter::EndPlay(
    const EEndPlayReason::Type EndPlayReason)
{
    // 清理定时器
    GetWorldTimerManager().ClearTimer(AttackTimer);

    // 解除事件监听
    UnbindCombatEvents();

    // 清理目标引用
    CurrentTarget.Reset();

    Super::EndPlay(EndPlayReason);
}
```

常见触发原因包括：

- Actor 被销毁。
- 切换关卡。
- 流式关卡卸载。
- 退出游戏。
- 编辑器停止运行。

**EndPlay 和 C++ 析构函数发生在不同阶段。**

EndPlay 负责游戏运行阶段的清理，对象内存通常在后续 GC（垃圾回收）过程中释放。

---

# 三、获取游戏对象的常用函数

这是实际 UE 开发中使用频率非常高的一组函数。

## 3.1 常用函数汇总

| 函数 | 返回类型 | 作用 |
|---|---|---|
| GetWorld() | UWorld* | 获取当前游戏世界 |
| GetOwner() | AActor* | 获取所属对象 |
| GetInstigator() | APawn* | 获取行为发起者 |
| GetController() | AController* | 获取控制器 |
| GetPawn() | APawn* | 获取被控制角色 |
| GetMesh() | USkeletalMeshComponent* | 获取角色骨骼网格 |
| GetCharacterMovement() | UCharacterMovementComponent* | 获取角色移动组件 |
| GetCapsuleComponent() | UCapsuleComponent* | 获取角色胶囊组件 |
| GetGameInstance() | UGameInstance* | 获取游戏实例 |
| GetGameState() | AGameStateBase* | 获取对局状态 |
| GetPlayerState() | APlayerState* | 获取玩家状态 |
| GetAnimInstance() | UAnimInstance* | 获取动画实例 |
| FindComponentByClass() | 指定的组件类型 | 根据类型寻找组件 |

## 3.2 GetWorld()

```cpp
UWorld* World = GetWorld();
```

`UWorld` 可以理解为当前游戏世界的管理对象，是大量游戏功能的访问入口。

```mermaid
flowchart TD
    A["UWorld 游戏世界"]
    A --> B["Level 关卡"]
    A --> C["Actor 场景对象"]
    A --> D["物理与碰撞查询"]
    A --> E["TimerManager 定时器"]
    A --> F["GameMode 对局规则"]
    A --> G["GameState 对局状态"]
    A --> H["WorldSubsystem 世界子系统"]
```

常见使用方式：

```cpp
UWorld* World = GetWorld();

if (!World)
{
    return;
}

// 获取世界运行时间
double Time = World->GetTimeSeconds();

// 获取帧时间
float DeltaTime = World->GetDeltaSeconds();

// 获取对局状态
AGameStateBase* GameState = World->GetGameState();

// 获取世界子系统
auto* CombatSystem =
    World->GetSubsystem<UCombatWorldSubsystem>();
```

### 高频面试问题

**所有 UObject 都可以直接通过 GetWorld 获取游戏世界吗？**

不一定。

Actor 和 ActorComponent 通常有明确的世界上下文，普通 UObject 则需要根据其 Outer、所属对象以及 `GetWorld()` 的实现确定。

---

## 3.3 GetOwner()、GetInstigator()、GetController()

这三个函数非常容易混淆。

假设玩家发射了一颗火球。

```mermaid
flowchart TD
    A["PlayerController 玩家控制器"] -->|控制| B["Character 玩家角色"]
    B -->|持有| C["Weapon 武器"]
    C -->|生成| D["Projectile 火球"]
    D -->|Owner 可设置为| C
    D -->|Instigator 设置为| B
    D -->|命中| E["Enemy 敌人"]
```

```cpp
FActorSpawnParameters Params;

// 火球所属对象为武器
Params.Owner = Weapon;

// 火球实际发起者为角色
Params.Instigator = this;

AProjectile* Projectile =
    GetWorld()->SpawnActor<AProjectile>(
        ProjectileClass,
        SpawnTransform,
        Params
    );
```

在火球对象内部：

```cpp
// 获取所属武器
AActor* Weapon = GetOwner();

// 获取释放火球的角色
APawn* Attacker = GetInstigator();

// 获取攻击者对应的控制器
AController* AttackController =
    GetInstigatorController();
```

| 函数 | 实际含义 | 示例 |
|---|---|---|
| GetOwner | 对象归属关系 | 武器 |
| GetInstigator | 行为发起 Pawn | 玩家角色 |
| GetController | Pawn 当前的控制者 | PlayerController |
| GetInstigatorController | 发起者对应的控制器 | 玩家控制器 |

另外，组件的 `GetOwner()` 返回拥有该组件的 Actor。

在网络游戏中，Actor 的 Owner 还与网络所有权、RPC 调用和部分复制条件有关。

---

## 3.4 UGameplayStatics 获取游戏对象

头文件：

```cpp
#include "Kismet/GameplayStatics.h"
```

```cpp
// 获取玩家控制器
APlayerController* PC =
    UGameplayStatics::GetPlayerController(this, 0);

// 获取玩家角色
ACharacter* Character =
    UGameplayStatics::GetPlayerCharacter(this, 0);

// 获取玩家 Pawn
APawn* Pawn =
    UGameplayStatics::GetPlayerPawn(this, 0);

// 获取 GameMode
AGameModeBase* GM =
    UGameplayStatics::GetGameMode(this);

// 获取 GameState
AGameStateBase* GS =
    UGameplayStatics::GetGameState(this);

// 获取 GameInstance
UGameInstance* GI =
    UGameplayStatics::GetGameInstance(this);
```

### 注意事项

`GetPlayerController(this, 0)` 中的 `0` 表示该世界上下文中的玩家控制器索引。

它不能作为全局统一的网络玩家 ID。

多人游戏中还要注意：

| 对象 | 服务器 | 客户端 |
|---|---|---|
| GameMode | 有 | 无 |
| GameState | 有 | 有，需完成复制 |
| PlayerState | 有 | 通常有各玩家状态 |
| PlayerController | 有各连接控制器 | 通常只有本地玩家控制器 |
| GameInstance | 有 | 有，彼此独立 |

普通网络客户端调用 `GetGameMode()` 会得到空指针。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/BlueprintAPI/Game/GetGameMode?utm_source=chatgpt.com)

---

# 四、对象创建与销毁函数

## 4.1 常用创建方法区别

| 方法 | 创建对象 | 使用时机 |
|---|---|---|
| CreateDefaultSubobject | 默认子对象、组件 | 构造函数 |
| NewObject | UObject、运行时组件 | 运行期间 |
| SpawnActor | Actor | 运行期间 |
| SpawnActorDeferred | 延迟完成生成的 Actor | 需要提前传参 |
| CreateWidget | UI 对象 | 创建界面 |
| DuplicateObject | 复制 UObject | 需要独立对象副本 |

这是 UE C++ 面试中的高频知识点。

---

## 4.2 CreateDefaultSubobject()

创建默认子对象。

```cpp
AMyCharacter::AMyCharacter()
{
    // 创建战斗组件
    CombatComponent =
        CreateDefaultSubobject<UCombatComponent>(
            TEXT("CombatComponent")
        );

    // 创建摄像机弹簧臂
    CameraBoom =
        CreateDefaultSubobject<USpringArmComponent>(
            TEXT("CameraBoom")
        );

    CameraBoom->SetupAttachment(
        GetRootComponent()
    );
}
```

常见场景：

- 血量组件。
- 战斗组件。
- 技能组件。
- 摄像机组件。
- 碰撞组件。
- 骨骼网格组件。

---

## 4.3 NewObject()

运行时创建 UObject 对象。

```cpp
// 创建一个技能运行时对象
USkillInstance* Skill =
    NewObject<USkillInstance>(this);
```

常见写法：

```cpp
// 在头文件中声明
UPROPERTY()
TObjectPtr<USkillInstance> CurrentSkill;
```

```cpp
// 运行时创建
CurrentSkill =
    NewObject<USkillInstance>(this);
```

这里的 `this` 是 Outer（外部对象、归属对象）。

### 为什么还需要 UPROPERTY？

Outer 主要描述对象之间的归属和命名关系。

仅指定 Outer 不能保证外部对象一直通过 GC 强引用保留该对象。

需要长期持有时，应当建立 GC 可以追踪的引用。

---

## 4.4 运行时创建组件

```cpp
UStaticMeshComponent* NewMesh =
    NewObject<UStaticMeshComponent>(this);

// 设置父组件
NewMesh->SetupAttachment(GetRootComponent());

// 设置模型资源
NewMesh->SetStaticMesh(MeshAsset);

// 注册组件，使其加入世界
NewMesh->RegisterComponent();
```

### RegisterComponent() 的作用

根据组件类型，注册过程会涉及：

- 将组件注册到所属世界。
- 执行组件注册回调。
- 创建渲染状态。
- 创建物理状态。
- 注册相关更新逻辑。

运行时 `NewObject` 创建组件之后，需要注意注册流程。

---

## 4.5 SpawnActor()

生成场景中的 Actor。

```cpp
FActorSpawnParameters Params;

Params.Owner = this;
Params.Instigator = this;

// 即使存在碰撞也尝试直接生成
Params.SpawnCollisionHandlingOverride =
    ESpawnActorCollisionHandlingMethod::AlwaysSpawn;

AProjectile* Projectile =
    GetWorld()->SpawnActor<AProjectile>(
        ProjectileClass,
        GetActorLocation(),
        GetActorRotation(),
        Params
    );

if (IsValid(Projectile))
{
    Projectile->InitProjectile();
}
```

### 常用生成碰撞策略

| 枚举 | 含义 |
|---|---|
| AlwaysSpawn | 无论是否存在碰撞都生成 |
| AdjustIfPossibleButAlwaysSpawn | 尝试调整位置，失败仍生成 |
| AdjustIfPossibleButDontSpawnIfColliding | 尝试调整位置，失败则不生成 |
| DontSpawnIfColliding | 存在阻挡碰撞则不生成 |

### 项目应用

- 生成怪物。
- 生成投射物。
- 生成掉落道具。
- 生成交互物体。
- 生成技能范围 Actor。

---

## 4.6 SpawnActorDeferred()

延迟完成 Actor 的生成流程。

### 为什么需要延迟生成？

例如生成火球时，需要提前设置伤害值。

普通生成方式：

```cpp
AProjectile* Projectile =
    GetWorld()->SpawnActor<AProjectile>(
        ProjectileClass,
        SpawnTransform
    );

if (Projectile)
{
    Projectile->Damage = 100.0f;
}
```

问题在于，游戏运行期间 `SpawnActor()` 返回时，Actor 的 `BeginPlay()` 可能已经执行。

如果在 `BeginPlay()` 中读取伤害值，就可能读到默认值。

### 正确处理方式

```cpp
AProjectile* Projectile =
    GetWorld()->SpawnActorDeferred<AProjectile>(
        ProjectileClass,
        SpawnTransform,
        this,
        this
    );

if (Projectile)
{
    // 在蓝图构造脚本和 BeginPlay 前设置参数
    Projectile->Damage = 100.0f;
    Projectile->Speed = 2000.0f;

    // 完成生成
    Projectile->FinishSpawning(SpawnTransform);
}
```

延迟生成会为调用者保留一个设置参数的阶段，此时 C++ 构造函数已经执行，蓝图构造脚本尚未执行。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UWorld/SpawnActorDeferred?utm_source=chatgpt.com)

---

## 4.7 Destroy() 和 SetLifeSpan()

```cpp
// 请求销毁当前 Actor
Destroy();

// 请求销毁目标 Actor
TargetActor->Destroy();

// 3秒之后销毁
SetLifeSpan(3.0f);

// 取消寿命倒计时
SetLifeSpan(0.0f);
```

常见应用：

- 子弹命中后销毁。
- 怪物死亡后延迟销毁。
- 临时技能区域消失。
- 掉落道具超时回收。

注意不要对 UE 管理的 UObject 直接执行：

```cpp
// 错误
delete TargetActor;
```

---

# 五、类型转换和对象有效性判断

## 5.1 Cast<>() 类型转换

```cpp
AActor* Target = HitResult.GetActor();

AEnemyCharacter* Enemy =
    Cast<AEnemyCharacter>(Target);

if (Enemy)
{
    Enemy->EnterCombat();
}
```

常见简写：

```cpp
if (AEnemyCharacter* Enemy =
        Cast<AEnemyCharacter>(Target))
{
    Enemy->EnterCombat();
}
```

### 底层原理

UE 的 `Cast` 主要依赖 UE 自身的反射类型信息进行类型检查。

可以简化理解为以下过程。

```mermaid
flowchart TD
    A["传入 UObject 指针"] --> B{"对象是否为空"}
    B -->|是| C["返回 nullptr"]
    B -->|否| D{"是否兼容目标类型"}
    D -->|是| E["返回目标类型指针"]
    D -->|否| C
```

`Cast` 不会创建新的对象，也不会复制原对象的数据。

---

## 5.2 IsA()

判断对象是否属于指定类型或其子类。

```cpp
if (IsValid(Target) &&
    Target->IsA<AEnemyCharacter>())
{
    // 目标属于敌人类型
}
```

也可以写成：

```cpp
Target->IsA(AEnemyCharacter::StaticClass());
```

### Cast 和 IsA 的区别

| 函数 | 返回结果 | 使用场景 |
|---|---|---|
| Cast | 指定类型的指针 | 判断后需要调用目标类函数 |
| IsA | bool | 只判断类型 |
| CastChecked | 指定类型的指针 | 明确要求转换必须成立的代码 |

---

## 5.3 IsValid()

```cpp
if (!IsValid(TargetActor))
{
    return;
}
```

主要检查对象是否为空，以及是否进入 UE 判定的无效状态。

与普通判空相比：

```cpp
if (TargetActor != nullptr)
{
}
```

一个 Actor 已经被请求销毁时，其指针仍可能暂时非空。

因此战斗系统中，经常使用：

```cpp
if (!IsValid(CurrentTarget))
{
    CancelLockTarget();
    return;
}
```

但 `IsValid()` 无法安全修复任意已经悬空的裸指针。

对于可能随时被销毁的对象，更推荐使用弱引用。

```cpp
TWeakObjectPtr<AActor> LockTarget;

if (AActor* Target = LockTarget.Get())
{
    // 安全读取当前有效目标
}
```

## 5.4 UE 常用对象指针

| 类型 | 中文含义 | 应用场景 |
|---|---|---|
| T* | 裸指针 | 局部变量、函数参数 |
| TObjectPtr | UObject 对象指针 | 配合 UPROPERTY 持有成员 |
| TWeakObjectPtr | 弱引用 | 锁定目标、临时缓存 |
| TSoftObjectPtr | 资源软引用 | 技能动画、模型、特效 |
| TSoftClassPtr | 类软引用 | 怪物类、技能类 |
| TSharedPtr | 共享指针 | 非 UObject 普通 C++ 对象 |
| TUniquePtr | 独占指针 | 非 UObject 独占资源 |

UE 官方也建议根据对象生命周期和资源加载需求选择不同的对象指针。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 六、位置、旋转、缩放相关函数

## 6.1 Actor 常用变换函数

| 函数 | 中文含义 |
|---|---|
| GetActorLocation | 获取世界位置 |
| GetActorRotation | 获取世界旋转 |
| GetActorScale3D | 获取缩放 |
| GetActorTransform | 获取完整变换 |
| SetActorLocation | 设置世界位置 |
| SetActorRotation | 设置世界旋转 |
| SetActorScale3D | 设置缩放 |
| SetActorTransform | 设置完整变换 |
| AddActorWorldOffset | 增加世界空间位移 |
| AddActorLocalOffset | 增加局部空间位移 |
| GetActorForwardVector | 获取前方向量 |
| GetActorRightVector | 获取右方向量 |
| GetActorUpVector | 获取上方向量 |
| GetDistanceTo | 获取与目标的距离 |

---

## 6.2 GetActorLocation()

```cpp
FVector Location = GetActorLocation();

double X = Location.X;
double Y = Location.Y;
double Z = Location.Z;
```

UE 默认坐标方向：

| 坐标轴 | 方向 |
|---|---|
| X | 前方 |
| Y | 右方 |
| Z | 上方 |

默认长度单位为厘米。

```cpp
100.0f   // 1米
500.0f   // 5米
1000.0f  // 10米
```

注意，标准 Character 的 Actor 位置通常位于胶囊体中心。

如果需要获取脚底位置，可以使用：

```cpp
FVector FeetLocation =
    GetCharacterMovement()->GetActorFeetLocation();
```

---

## 6.3 SetActorLocation()

```cpp
FVector NewLocation(100, 200, 300);

SetActorLocation(NewLocation);
```

完整参数示例：

```cpp
FHitResult HitResult;

bool bMoved = SetActorLocation(
    NewLocation,          // 目标位置
    true,                 // 是否开启扫掠检测
    &HitResult,           // 输出碰撞结果
    ETeleportType::None   // 物理传送方式
);
```

### bSweep 参数非常重要

| 参数 | 效果 |
|---|---|
| false | 移动时不进行路径扫掠 |
| true | 沿移动路径进行扫掠检测 |

假设角色要移动 500 厘米，在前方 300 厘米处存在墙壁。

- `bSweep = false` 时可能穿过墙壁。
- `bSweep = true` 时，开启有效阻挡碰撞的根组件会在墙壁前停止。

**需要注意，SetActorLocation 开启 Sweep 后，默认只对根组件进行阻挡扫掠，子组件会跟随移动。** [Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/GameFramework/AActor/SetActorLocation?application_version=5.5\&utm_source=chatgpt.com)

这也是很多武器穿墙问题的来源之一。

---

## 6.4 世界坐标和局部坐标

```cpp
// 沿世界X轴移动100厘米
AddActorWorldOffset(FVector(100, 0, 0));

// 沿角色自身前方移动100厘米
AddActorLocalOffset(FVector(100, 0, 0));
```

假设角色朝向世界 Y 轴。

| 操作 | 最终移动方向 |
|---|---|
| AddActorWorldOffset(100,0,0) | 世界 X 轴 |
| AddActorLocalOffset(100,0,0) | 世界 Y 轴 |

实际应用：

- 世界坐标移动用于沿固定方向运动的平台。
- 局部坐标移动用于沿自身方向运动的机关。
- 联网角色的常规移动优先通过角色移动组件处理。

---

## 6.5 GetActorForwardVector()

获取角色当前朝向的单位向量。

```cpp
FVector Forward = GetActorForwardVector();

// 获取角色前方3米处的位置
FVector TargetLocation =
    GetActorLocation() + Forward * 300.0f;
```

常见应用：

- 法术释放位置。
- 近战攻击范围。
- 冲刺方向。
- 前方交互检测。
- 判断敌人是否在正面。

---

## 6.6 组件常用变换函数

| 函数 | 作用 |
|---|---|
| GetComponentLocation | 获取组件世界位置 |
| GetComponentRotation | 获取组件世界旋转 |
| GetComponentTransform | 获取组件世界变换 |
| GetRelativeLocation | 获取相对位置 |
| GetRelativeRotation | 获取相对旋转 |
| SetWorldLocation | 设置世界位置 |
| SetRelativeLocation | 设置相对位置 |
| SetRelativeRotation | 设置相对旋转 |
| GetSocketLocation | 获取插槽世界位置 |
| GetSocketTransform | 获取插槽变换 |
| AttachToComponent | 运行时挂接组件 |
| DetachFromComponent | 解除挂接 |

---

# 七、FVector、FMath、FTransform 数学函数

这是动作游戏战斗开发最重要的基础之一。

## 7.1 FVector 常用函数

| 函数 | 中文含义 | 实际用途 |
|---|---|---|
| Size() | 向量长度 | 获取速度大小 |
| SizeSquared() | 长度平方 | 距离判断优化 |
| Size2D() | 水平长度 | 地面移动速度 |
| GetSafeNormal() | 安全归一化 | 获取单位方向 |
| GetSafeNormal2D() | 水平归一化 | 地面攻击方向 |
| Normalize() | 原地归一化 | 修改原向量 |
| Dist() | 两点距离 | 获取目标距离 |
| DistSquared() | 两点距离平方 | 大量目标筛选 |
| DotProduct() | 点积 | 判断前后、夹角 |
| CrossProduct() | 叉积 | 判断左右、法向量 |
| Rotation() | 向量转旋转 | 计算目标朝向 |
| IsNearlyZero() | 是否接近零向量 | 判断有效方向 |

---

## 7.2 获取两个角色之间的距离

```cpp
FVector MyLocation = GetActorLocation();

FVector EnemyLocation =
    Enemy->GetActorLocation();

double Distance = FVector::Dist(
    MyLocation,
    EnemyLocation
);
```

底层数学公式：

\[
Distance=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2}
\]

### 性能优化

如果只判断目标是否进入攻击范围：

```cpp
// 直接计算距离
if (FVector::Dist(A, B) < 300.0f)
{
    Attack();
}
```

可以改为：

```cpp
// 使用距离平方，避免开平方计算
if (FVector::DistSquared(A, B)
    < FMath::Square(300.0f))
{
    Attack();
}
```

在大量 AI、自动索敌和范围筛选中较为常用。

---

## 7.3 GetSafeNormal() 归一化

```cpp
FVector Direction =
    EnemyLocation - MyLocation;

// 转换为单位方向向量
Direction = Direction.GetSafeNormal();
```

公式：

\[
\hat{V}=\frac{V}{|V|}
\]

例如：

\[
V=(3,4,0)
\]

长度为：

\[
|V|=5
\]

归一化后：

\[
\hat{V}=(0.6,0.8,0)
\]

归一化用于保留方向信息，将非零向量的长度转换为 1。

### 为什么叫 SafeNormal？

当向量长度非常小时，函数会进行保护处理，避免直接除以接近零的数值。

```cpp
// 地面战斗中忽略高度差
FVector AttackDirection =
    (EnemyLocation - MyLocation).GetSafeNormal2D();
```

---

## 7.4 DotProduct() 点积——判断敌人是否在前方

这是非常高频的面试题。

```cpp
// 获取角色前方
FVector Forward = GetActorForwardVector();

// 获取角色指向敌人的方向
FVector ToEnemy =
    (Enemy->GetActorLocation() -
     GetActorLocation()).GetSafeNormal();

// 计算点积
double Dot = FVector::DotProduct(
    Forward,
    ToEnemy
);
```

数学公式：

\[
A\cdot B=|A||B|\cos\theta
\]

当 A 和 B 都是单位向量时：

\[
A\cdot B=\cos\theta
\]

| 夹角 | 点积结果 | 敌人位置 |
|---|---:|---|
| 0° | 1 | 正前方 |
| 30° | 0.866 | 前方 |
| 60° | 0.5 | 斜前方 |
| 90° | 0 | 正侧方 |
| 120° | -0.5 | 斜后方 |
| 180° | -1 | 正后方 |

```cpp
if (Dot > 0)
{
    // 敌人在前方半球
}
else if (Dot < 0)
{
    // 敌人在后方半球
}
```

### 实战：实现扇形攻击检测

需求：

- 攻击半径为 3 米。
- 攻击总角度为 120°。
- 只检测水平方向。
- 高度差限制为 150 厘米。

```cpp
bool AMyCharacter::IsInAttackRange(
    AActor* Target) const
{
    if (!IsValid(Target) || Target == this)
    {
        return false;
    }

    // 角色指向目标的向量
    FVector Offset =
        Target->GetActorLocation()
        - GetActorLocation();

    // 高度差判断
    if (FMath::Abs(Offset.Z) > 150.0)
    {
        return false;
    }

    // 水平距离判断
    const double Radius = 300.0;

    if (Offset.SizeSquared2D() >
        FMath::Square(Radius))
    {
        return false;
    }

    // 获取水平方向
    FVector Direction =
        Offset.GetSafeNormal2D();

    FVector Forward =
        GetActorForwardVector().GetSafeNormal2D();

    if (Direction.IsNearlyZero())
    {
        return true;
    }

    // 计算点积
    double Dot =
        FVector::DotProduct(Forward, Direction);

    // 总角度120度，半角为60度
    double Limit =
        FMath::Cos(FMath::DegreesToRadians(60.0));

    return Dot >= Limit;
}
```

为什么使用 60°？

因为前方 120° 的扇形区域，是角色前方左右各 60°。

这种判断可以用于：

- 普通攻击。
- Boss 扇形技能。
- 正面格挡。
- 背刺判断。
- AI 视野检测。
- 自动锁敌。

它只完成几何范围判断，实际战斗还需考虑目标碰撞体、阵营和墙体遮挡。

---

## 7.5 CrossProduct() 叉积——判断敌人在左边还是右边

```cpp
FVector Forward = GetActorForwardVector();

FVector ToEnemy =
    (Enemy->GetActorLocation()
    - GetActorLocation()).GetSafeNormal2D();

FVector Cross =
    FVector::CrossProduct(Forward, ToEnemy);

if (Cross.Z > 0)
{
    // 敌人在右侧
}
else if (Cross.Z < 0)
{
    // 敌人在左侧
}
```

在 UE 默认 Z 轴向上的水平坐标环境中，可以利用叉积的 Z 分量判断左右。

也可以直接使用右方向量点积：

```cpp
double Side = FVector::DotProduct(
    GetActorRightVector(),
    ToEnemy
);
```

常见应用：

- 左右受击动画。
- 左右闪避方向。
- Boss 转向。
- 环绕目标移动。

---

## 7.6 FMath 常用函数

| 函数 | 中文含义 | 用途 |
|---|---|---|
| FMath::Max | 最大值 | 数值下限 |
| FMath::Min | 最小值 | 数值上限 |
| FMath::Clamp | 范围限制 | 生命值、体力 |
| FMath::Abs | 绝对值 | 高度差 |
| FMath::Square | 平方 | 距离计算 |
| FMath::Sqrt | 开平方 | 长度计算 |
| FMath::Lerp | 线性插值 | 固定进度变化 |
| FMath::FInterpTo | 浮点平滑插值 | 血条、镜头 |
| FMath::VInterpTo | 向量平滑插值 | 位置跟随 |
| FMath::RInterpTo | 旋转平滑插值 | 角色转向 |
| FMath::VInterpConstantTo | 向量匀速插值 | 匀速靠近目标 |
| FMath::RandRange | 随机数 | 随机伤害 |
| FMath::FRandRange | 随机浮点数 | 随机参数 |
| FMath::IsNearlyEqual | 浮点近似相等 | 浮点数比较 |
| FMath::DegreesToRadians | 角度转弧度 | 三角函数 |
| FMath::RadiansToDegrees | 弧度转角度 | 角度计算 |

---

## 7.7 Clamp()

限制数值范围。

```cpp
Health = FMath::Clamp(
    Health - Damage,
    0.0f,
    MaxHealth
);
```

例如：

| 当前血量 | 伤害 | 计算结果 | Clamp 后 |
|---:|---:|---:|---:|
| 100 | 30 | 70 | 70 |
| 100 | 150 | -50 | 0 |
| 90 | -30 | 120 | 100 |

如果业务规则不允许负伤害，需要提前限制伤害输入。

---

## 7.8 Lerp() 线性插值

```cpp
float Result = FMath::Lerp(
    0.0f,
    100.0f,
    0.3f
);
```

结果为 30。

公式：

\[
Result=A+(B-A)\times Alpha
\]

| Alpha | 结果 |
|---:|---:|
| 0 | 0 |
| 0.25 | 25 |
| 0.5 | 50 |
| 0.75 | 75 |
| 1 | 100 |

### 实现固定时间移动

```cpp
ElapsedTime += DeltaTime;

// 计算当前进度
float Alpha = FMath::Clamp(
    ElapsedTime / Duration,
    0.0f,
    1.0f
);

// 起点和终点在移动开始时保存
FVector NewLocation = FMath::Lerp(
    StartLocation,
    EndLocation,
    Alpha
);

SetActorLocation(NewLocation, true);
```

这里假设 `Duration > 0`，且移动过程中没有遇到阻挡。

---

## 7.9 FInterpTo() 平滑插值

```cpp
DisplayHealth = FMath::FInterpTo(
    DisplayHealth, // 当前值
    RealHealth,    // 目标值
    DeltaTime,     // 帧时间
    5.0f           // 插值速度参数
);
```

常见应用是血条的延迟下降效果。

例如实际血量从 100 瞬间变成 20，而视觉血条逐渐下降。

其核心计算可以简化理解为：

```cpp
// 简化原理，省略边界处理
float Distance = Target - Current;

float Move = Distance *
    FMath::Clamp(
        DeltaTime * InterpSpeed,
        0.0f,
        1.0f
    );

return Current + Move;
```

距离越远，变化越快，距离越近，变化越慢。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FMath/FInterpTo?utm_source=chatgpt.com)

### Lerp 和 InterpTo 的区别

| 函数 | 运动特点 | 适合场景 |
|---|---|---|
| Lerp | 由 Alpha 控制进度 | 固定时间动画 |
| FInterpTo | 随距离减速 | 血条拖尾 |
| VInterpTo | 位置平滑跟随 | 摄像机跟随 |
| RInterpTo | 旋转平滑跟随 | 锁敌转向 |
| VInterpConstantTo | 匀速靠近 | 匀速位置移动 |
| RInterpConstantTo | 按恒定角速度靠近 | 限制转向速度 |

---

## 7.10 RInterpTo() 实现角色自动朝向敌人

```cpp
void AMyCharacter::FaceTarget(
    AActor* Target,
    float DeltaTime)
{
    if (!IsValid(Target))
    {
        return;
    }

    // 计算目标方向
    FVector Direction =
        Target->GetActorLocation()
        - GetActorLocation();

    // 忽略高度差
    Direction.Z = 0;

    if (Direction.IsNearlyZero())
    {
        return;
    }

    // 向量转换为旋转
    FRotator TargetRotation =
        Direction.Rotation();

    // 平滑旋转
    FRotator NewRotation = FMath::RInterpTo(
        GetActorRotation(),
        TargetRotation,
        DeltaTime,
        10.0f
    );

    SetActorRotation(NewRotation);
}
```

如果角色旋转同时受到 CharacterMovement、Controller 或 Root Motion 控制，需要统一旋转控制逻辑，避免多个系统互相覆盖。

---

# 八、角色输入与移动相关函数

## 8.1 常用函数汇总

| 函数 | 作用 |
|---|---|
| AddMovementInput | 添加移动输入 |
| AddControllerYawInput | 添加水平视角输入 |
| AddControllerPitchInput | 添加垂直视角输入 |
| GetControlRotation | 获取控制器旋转 |
| GetVelocity | 获取速度 |
| Jump | 跳跃 |
| StopJumping | 停止持续跳跃输入 |
| LaunchCharacter | 击飞、击退 |
| Crouch | 下蹲 |
| UnCrouch | 取消下蹲 |
| IsFalling | 是否处于 Falling 模式 |
| IsMovingOnGround | 是否在地面移动 |
| StopMovementImmediately | 立即停止当前运动 |
| SetMovementMode | 设置移动模式 |
| DisableMovement | 禁用移动 |

---

## 8.2 Enhanced Input 增强输入

UE5 项目中常见的输入绑定方式。

```cpp
void AMyCharacter::SetupPlayerInputComponent(
    UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(
        PlayerInputComponent
    );

    if (UEnhancedInputComponent* Input =
        Cast<UEnhancedInputComponent>(
            PlayerInputComponent))
    {
        // 移动输入
        Input->BindAction(
            MoveAction,
            ETriggerEvent::Triggered,
            this,
            &AMyCharacter::Move
        );

        // 普通攻击按下
        Input->BindAction(
            AttackAction,
            ETriggerEvent::Started,
            this,
            &AMyCharacter::Attack
        );
    }
}
```

### 常用触发类型

| TriggerEvent | 中文含义 |
|---|---|
| Started | 开始评估输入 |
| Ongoing | 正在持续评估 |
| Triggered | 满足触发条件 |
| Completed | 从触发状态结束 |
| Canceled | 触发完成前被取消 |

具体是否连续触发取决于 Input Action 配置的 Trigger（触发器）。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/enhanced-input-in-unreal-engine?utm_source=chatgpt.com)

---

## 8.3 AddMovementInput()

```cpp
void AMyCharacter::Move(
    const FInputActionValue& Value)
{
    // 获取二维移动输入
    FVector2D Input = Value.Get<FVector2D>();

    if (!Controller)
    {
        return;
    }

    // 获取摄像机控制方向
    FRotator Rotation =
        Controller->GetControlRotation();

    // 忽略俯仰角和翻滚角
    FRotator YawRotation(
        0,
        Rotation.Yaw,
        0
    );

    // 获取摄像机水平方向的前方
    FVector Forward =
        FRotationMatrix(YawRotation)
        .GetUnitAxis(EAxis::X);

    // 获取摄像机水平方向的右方
    FVector Right =
        FRotationMatrix(YawRotation)
        .GetUnitAxis(EAxis::Y);

    // 前后移动
    AddMovementInput(Forward, Input.Y);

    // 左右移动
    AddMovementInput(Right, Input.X);
}
```

### AddMovementInput 底层原理

它主要负责累计移动输入。

角色移动由后续的移动组件执行。

```mermaid
flowchart TD
    A["玩家输入 WASD"] --> B["Enhanced Input"]
    B --> C["AddMovementInput"]
    C --> D["累计输入向量"]
    D --> E["CharacterMovement 消费输入"]
    E --> F["计算加速度和速度"]
    F --> G["PerformMovement"]
    G --> H["PhysWalking / PhysFalling"]
    H --> I["移动与碰撞处理"]
    I --> J["更新角色位置"]
```

角色移动组件还承担网络预测、服务器校验、移动重放等工作。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/GameFramework/APawn/AddMovementInput?application_version=5.5\&utm_source=chatgpt.com)

### 为什么一般不用乘 DeltaTime？

```cpp
// 常规写法
AddMovementInput(Forward, Input.Y);
```

移动输入表示方向和输入强度，移动组件在后续模拟中会处理时间积分。

如果写成：

```cpp
AddMovementInput(
    Forward,
    Input.Y * DeltaTime
);
```

就可能造成输入强度过小，并引入帧率依赖问题。

---

## 8.4 GetCharacterMovement()

获取角色移动组件。

```cpp
UCharacterMovementComponent* Movement =
    GetCharacterMovement();

// 最大行走速度
Movement->MaxWalkSpeed = 600.0f;

// 最大加速度
Movement->MaxAcceleration = 2048.0f;

// 地面摩擦力
Movement->GroundFriction = 8.0f;

// 行走制动减速度
Movement->BrakingDecelerationWalking = 2000.0f;

// 重力倍率
Movement->GravityScale = 2.0f;

// 跳跃初速度
Movement->JumpZVelocity = 700.0f;

// 空中控制能力
Movement->AirControl = 0.3f;
```

### 常用成员变量

| 变量 | 中文含义 |
|---|---|
| MaxWalkSpeed | 最大行走速度 |
| MaxAcceleration | 最大加速度 |
| GroundFriction | 地面摩擦 |
| BrakingDecelerationWalking | 地面制动减速度 |
| GravityScale | 重力倍率 |
| JumpZVelocity | 跳跃垂直速度 |
| AirControl | 空中控制能力 |
| RotationRate | 旋转速度 |
| MaxStepHeight | 最大跨台阶高度 |
| bOrientRotationToMovement | 自动朝移动方向旋转 |
| bUseControllerDesiredRotation | 使用控制器期望旋转 |

---

## 8.5 LaunchCharacter()

用于实现击飞、击退、弹跳等效果。

```cpp
LaunchCharacter(
    FVector(-500, 0, 800),
    true,
    true
);
```

参数含义：

```cpp
LaunchCharacter(
    LaunchVelocity, // 发射速度
    bXYOverride,    // 是否覆盖水平速度
    bZOverride      // 是否覆盖垂直速度
);
```

### 实现受击击退

```cpp
void AMyCharacter::KnockBack(
    AActor* Attacker)
{
    if (!IsValid(Attacker))
    {
        return;
    }

    // 计算远离攻击者的方向
    FVector Direction =
        GetActorLocation()
        - Attacker->GetActorLocation();

    Direction = Direction.GetSafeNormal2D();

    // 水平击退速度
    FVector Velocity = Direction * 800.0f;

    // 垂直击飞速度
    Velocity.Z = 400.0f;

    LaunchCharacter(
        Velocity,
        true,
        true
    );
}
```

`LaunchCharacter()` 会设置待处理的发射速度，在后续角色移动更新中生效，并使角色进入 Falling 移动模式。

---

## 8.6 SetMovementMode()

```cpp
// 设置行走模式
GetCharacterMovement()->SetMovementMode(
    MOVE_Walking
);

// 设置下落模式
GetCharacterMovement()->SetMovementMode(
    MOVE_Falling
);

// 设置飞行模式
GetCharacterMovement()->SetMovementMode(
    MOVE_Flying
);

// 禁止移动
GetCharacterMovement()->DisableMovement();
```

| 移动模式 | 含义 | 应用场景 |
|---|---|---|
| MOVE_None | 无移动 | 特殊控制状态 |
| MOVE_Walking | 行走 | 地面移动 |
| MOVE_NavWalking | 导航地面移动 | 部分 AI 移动 |
| MOVE_Falling | 空中下落模式 | 跳跃、坠落 |
| MOVE_Swimming | 游泳 | 水中移动 |
| MOVE_Flying | 飞行 | 飞行技能 |
| MOVE_Custom | 自定义移动 | 攀爬、滑墙、特殊冲刺 |

### 一个容易出错的地方

```cpp
GetCharacterMovement()->IsFalling();
```

角色跳跃上升时，同样可能返回 `true`。

如果需要判断正在向上还是向下运动，在默认重力方向下需要进一步判断：

```cpp
if (GetCharacterMovement()->IsFalling())
{
    if (GetVelocity().Z > 0)
    {
        // 正在上升
    }
    else
    {
        // 正在下落
    }
}
```

---

# 九、碰撞检测相关函数

这是动作游戏战斗系统中最重要的部分之一。

## 9.1 常用碰撞检测函数

| 函数 | 中文含义 | 应用场景 |
|---|---|---|
| LineTraceSingleByChannel | 单射线检测 | 射击、视线 |
| LineTraceMultiByChannel | 多结果射线 | 穿透检测 |
| SweepSingleByChannel | 单结果形状扫掠 | 冲刺碰撞 |
| SweepMultiByChannel | 多结果形状扫掠 | 近战武器攻击 |
| SweepMultiByObjectType | 按对象类型扫掠 | 特定类型目标查询 |
| OverlapMultiByObjectType | 多目标范围重叠 | 范围技能 |
| OverlapAnyTestByChannel | 是否存在重叠 | 空间占用判断 |
| GetOverlappingActors | 获取当前重叠对象 | 触发区域 |
| OnComponentHit | 碰撞命中事件 | 物理碰撞 |
| OnComponentBeginOverlap | 开始重叠事件 | 进入区域 |
| OnComponentEndOverlap | 结束重叠事件 | 离开区域 |

## 9.2 三种检测方式的区别

| 检测方式 | 检测区域 | 特点 |
|---|---|---|
| LineTrace | 一条线段 | 精确、无体积 |
| Sweep | 形状沿路径扫掠 | 可以覆盖移动轨迹 |
| Overlap | 指定位置的形状 | 检查当前空间范围 |

---

## 9.3 LineTraceSingleByChannel()

实现角色前方射线检测。

```cpp
FHitResult Hit;

// 射线起点
FVector Start = GetActorLocation();

// 射线终点
FVector End =
    Start + GetActorForwardVector() * 1000.0f;

// 查询参数
FCollisionQueryParams Params;

// 忽略自身
Params.AddIgnoredActor(this);

// 执行射线检测
bool bHit = GetWorld()->LineTraceSingleByChannel(
    Hit,
    Start,
    End,
    ECC_Visibility,
    Params
);

if (bHit)
{
    AActor* Target = Hit.GetActor();

    UE_LOG(
        LogTemp,
        Warning,
        TEXT("命中目标：%s"),
        *GetNameSafe(Target)
    );
}
```

### 常用碰撞通道

| 通道 | 用途 |
|---|---|
| ECC_Visibility | 可见性查询 |
| ECC_Camera | 摄像机查询 |
| ECC_WorldStatic | 静态场景对象 |
| ECC_WorldDynamic | 动态场景对象 |
| ECC_Pawn | Pawn 对象 |
| ECC_PhysicsBody | 物理对象 |
| ECC_GameTraceChannel1 | 项目自定义通道 |

前两种通常作为查询通道使用，WorldStatic、Pawn 等通常作为对象类型使用。自定义通道的具体语义由项目碰撞设置决定。

---

## 9.4 FHitResult 命中结果

| 成员或函数 | 中文含义 |
|---|---|
| GetActor() | 命中的 Actor |
| GetComponent() | 命中的组件 |
| Location | 检测形状到达阻挡时的位置 |
| ImpactPoint | 实际接触点 |
| Normal | 与扫掠形状相关的命中法线 |
| ImpactNormal | 被命中表面的法线 |
| Distance | 从检测起点到命中位置的距离 |
| Time | 命中时的路径比例 |
| BoneName | 命中骨骼名称 |
| bBlockingHit | 是否发生阻挡 |
| bStartPenetrating | 起始位置是否已经穿透 |
| PenetrationDepth | 穿透深度信息 |

### Location 和 ImpactPoint 有什么区别？

假设半径为 20 厘米的球向墙壁移动。

墙壁表面位于 X = 100。

当球接触墙壁时：

| 数据 | X 坐标 |
|---|---:|
| Location（球心位置） | 80 |
| ImpactPoint（接触点） | 100 |

对于普通射线检测，这两个位置通常一致。

对于球形扫掠、胶囊扫掠等带体积的检测，两者可能不同。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/FHitResult?application_version=5.5\&utm_source=chatgpt.com)

因此生成刀光火花、弹孔特效时，一般优先使用：

```cpp
Hit.ImpactPoint;
Hit.ImpactNormal;
```

---

## 9.5 SweepMultiByChannel() 武器轨迹检测

例如角色挥舞长剑，需要检测上一帧剑尖到当前帧剑尖之间经过的区域。

```cpp
// 头文件中保存
FVector LastWeaponPosition;

TSet<TWeakObjectPtr<AActor>> HitActors;
```

```cpp
void AMyCharacter::UpdateWeaponTrace()
{
    // 获取当前剑尖位置
    FVector CurrentPosition =
        WeaponMesh->GetSocketLocation(
            TEXT("WeaponTip")
        );

    TArray<FHitResult> Hits;

    FCollisionQueryParams Params;

    // 忽略攻击者自身
    Params.AddIgnoredActor(this);

    // 创建半径为15厘米的球
    FCollisionShape Shape =
        FCollisionShape::MakeSphere(15.0f);

    // 从上一帧位置扫掠到当前帧位置
    GetWorld()->SweepMultiByChannel(
        Hits,
        LastWeaponPosition,
        CurrentPosition,
        FQuat::Identity,
        ECC_GameTraceChannel1,
        Shape,
        Params
    );

    for (const FHitResult& Hit : Hits)
    {
        AActor* Target = Hit.GetActor();

        if (!IsValid(Target))
        {
            continue;
        }

        // 项目自定义函数，过滤墙体、友军等
        if (!CanDamageTarget(Target))
        {
            continue;
        }

        TWeakObjectPtr<AActor> TargetKey(Target);

        // 同一段攻击只命中一次
        if (HitActors.Contains(TargetKey))
        {
            continue;
        }

        HitActors.Add(TargetKey);

        // 由权威端结算伤害
        if (HasAuthority())
        {
            UGameplayStatics::ApplyDamage(
                Target,
                100.0f,
                GetController(),
                this,
                UDamageType::StaticClass()
            );
        }
    }

    // 保存当前位置，供下一帧使用
    LastWeaponPosition = CurrentPosition;
}
```

这里假设 `ECC_GameTraceChannel1` 已配置为武器攻击查询通道。

### 为什么要使用 TSet？

一次攻击可能持续 0.3 秒。

假设游戏为 60 FPS：

\[
0.3\times60=18帧
\]

如果敌人一直处于攻击范围内，每帧都可能检测到相同目标。

假设每次伤害为 100：

\[
18\times100=1800
\]

原本应该造成 100 点伤害，却可能造成 1800 点伤害。

因此需要按攻击伤害窗口进行去重。

```cpp
void AMyCharacter::BeginAttackWindow()
{
    // 开启新的伤害窗口
    bCanAttackTrace = true;

    // 清除上一段攻击的命中记录
    HitActors.Reset();

    // 初始化轨迹起点
    LastWeaponPosition =
        WeaponMesh->GetSocketLocation(
            TEXT("WeaponTip")
        );
}
```

### 一个非常容易踩坑的问题

`SweepMultiByChannel()` 返回 `false` 是否一定表示没有命中任何敌人？

**不一定。**

该函数的 bool 返回值表示是否存在阻挡命中。

即使只有 Overlap（重叠）结果，Hits 数组仍然可能包含有效目标。并且遇到最近的 Block（阻挡）结果后，不会继续检测其后方。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/UWorld/SweepMultiByChannel?application_version=5.5\&utm_source=chatgpt.com)

因此，多目标近战攻击可以按业务需求配置：

| 对象 | 对武器查询通道的响应 |
|---|---|
| 攻击者自身 | Ignore |
| 敌人受击组件 | Overlap |
| 不参与判定的特效 | Ignore |
| 墙壁 | Block |

如果还需要防止武器从墙后起扫、多个采样点绕过墙体等情况，应额外进行遮挡校验。

### 商业动作游戏中的进一步优化

上述代码只检测剑尖，完整长剑判定通常还需要：

- 剑柄、剑身、剑尖多点采样。
- 高速旋转时进行轨迹细分。
- 避免低帧率下用直线代替过大的圆弧。
- 使用攻击实例和伤害阶段进行去重。
- 确认服务器骨骼姿势实际刷新。
- 处理攻击动画被打断的情况。
- 区分客户端表现与服务器伤害结算。

---

# 十、定时器相关函数

头文件：

```cpp
#include "TimerManager.h"
```

## 10.1 常用定时器函数

| 函数 | 作用 |
|---|---|
| SetTimer | 设置定时器 |
| ClearTimer | 清除定时器 |
| PauseTimer | 暂停定时器 |
| UnPauseTimer | 恢复定时器 |
| IsTimerActive | 是否正在运行 |
| IsTimerPaused | 是否已暂停 |
| TimerExists | 定时器是否存在 |
| GetTimerRemaining | 获取剩余时间 |
| GetTimerElapsed | 获取已执行时间 |
| SetTimerForNextTick | 计划下一次 Tick 执行 |
| ClearAllTimersForObject | 清理绑定到对象的定时器 |

## 10.2 SetTimer()

```cpp
// 在头文件声明句柄
FTimerHandle SkillTimer;
```

```cpp
// 3秒后执行一次
GetWorldTimerManager().SetTimer(
    SkillTimer,
    this,
    &AMyCharacter::SkillReady,
    3.0f,
    false
);
```

参数含义：

| 参数 | 含义 |
|---|---|
| SkillTimer | 定时器句柄 |
| this | 回调对象 |
| SkillReady | 回调函数 |
| 3.0f | 时间间隔 |
| false | 是否循环 |

### 循环定时器

```cpp
// 每秒恢复一次生命值
GetWorldTimerManager().SetTimer(
    RecoverTimer,
    this,
    &AMyCharacter::RecoverHealth,
    1.0f,
    true
);
```

### 清除定时器

```cpp
GetWorldTimerManager().ClearTimer(
    RecoverTimer
);
```

### 获取技能剩余冷却时间

```cpp
float RemainTime =
    GetWorldTimerManager()
    .GetTimerRemaining(SkillTimer);

RemainTime = FMath::Max(0.0f, RemainTime);
```

通过对象成员函数绑定的定时器，会在对应对象销毁后自动失效。捕获裸 `this` 的普通 Lambda 需要额外注意生命周期。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/gameplay-timers-in-unreal-engine?utm_source=chatgpt.com)

## 10.3 Tick 和 Timer 如何选择？

| 游戏需求 | 推荐方式 |
|---|---|
| 摄像机平滑跟随 | Tick |
| 武器轨迹检测 | 按攻击窗口逐帧更新 |
| 技能冷却结束 | Timer 或 GAS 冷却机制 |
| 每秒恢复生命值 | Timer |
| 每隔0.5秒搜索敌人 | Timer |
| 每帧角色旋转 | Tick |
| 攻击动画命中窗口 | AnimNotifyState |
| 延迟销毁 Actor | SetLifeSpan |

Timer 的实际回调仍然受引擎帧调度影响，不适合当成独立的高精度物理模拟线程。

---

# 十一、动画系统常用函数

## 11.1 获取动画实例

```cpp
UAnimInstance* AnimInstance =
    GetMesh()->GetAnimInstance();
```

如果项目中有自己的动画实例类：

```cpp
UMyAnimInstance* Anim =
    Cast<UMyAnimInstance>(
        GetMesh()->GetAnimInstance()
    );
```

## 11.2 Montage 常用函数

| 函数 | 作用 |
|---|---|
| Montage_Play | 播放蒙太奇 |
| Montage_Stop | 停止蒙太奇 |
| Montage_Pause | 暂停蒙太奇 |
| Montage_Resume | 恢复蒙太奇 |
| Montage_IsPlaying | 判断是否正在播放 |
| Montage_IsActive | 判断是否处于激活状态 |
| Montage_GetPosition | 获取当前播放位置 |
| Montage_SetPosition | 设置播放位置 |
| Montage_SetPlayRate | 设置播放速度 |
| Montage_JumpToSection | 立即跳转到指定段落 |
| Montage_SetNextSection | 设置下一播放段落 |
| Montage_GetCurrentSection | 获取当前段落 |
| Montage_SetEndDelegate | 设置结束回调 |
| Montage_SetBlendingOutDelegate | 设置淡出回调 |

---

## 11.3 Montage_Play()

```cpp
void AMyCharacter::PlayAttack()
{
    UAnimInstance* Anim =
        GetMesh()->GetAnimInstance();

    if (!Anim || !AttackMontage)
    {
        return;
    }

    float Duration = Anim->Montage_Play(
        AttackMontage,
        1.0f
    );

    if (Duration <= 0.0f)
    {
        return;
    }

    bIsAttacking = true;
}
```

如果默认调用方式下返回 0，表示播放失败。

蒙太奇已经成功播放但角色画面没有变化时，应检查动画蓝图中的 Slot（插槽）节点是否正确连接到最终输出姿势。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Animation/UAnimInstance/Montage_Play?application_version=5.5\&utm_source=chatgpt.com)

---

## 11.4 Montage_JumpToSection 和 Montage_SetNextSection

这是动作游戏连招系统的重点。

假设攻击蒙太奇中有三个 Section。

```mermaid
flowchart LR
    A["Attack01 第一段"] --> B["Attack02 第二段"]
    B --> C["Attack03 第三段"]
    C --> D["结束"]
```

### Montage_JumpToSection()

立即跳转。

```cpp
Anim->Montage_JumpToSection(
    TEXT("Attack02"),
    AttackMontage
);
```

### Montage_SetNextSection()

设置当前段落播放完成后的下一段落。

```cpp
Anim->Montage_SetNextSection(
    TEXT("Attack01"),
    TEXT("Attack02"),
    AttackMontage
);
```

| 对比项 | JumpToSection | SetNextSection |
|---|---|---|
| 执行时机 | 立即跳转 | 当前段落结束时 |
| 当前动画 | 可能被跳过 | 继续播放到段落结束 |
| 常见用途 | 立即切换、特殊分支 | 普攻连招 |
| 连招表现 | 需要注意动作突变 | 容易保持动作连续 |

`Montage_SetNextSection()` 会修改当前播放实例的段落连接关系。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UAnimInstance/Montage_SetNextSection?lang=en-US\&utm_source=chatgpt.com)

---

## 11.5 监听动画结束

```cpp
void AMyCharacter::PlayAttack()
{
    UAnimInstance* Anim =
        GetMesh()->GetAnimInstance();

    if (!Anim || !AttackMontage)
    {
        return;
    }

    if (Anim->Montage_Play(AttackMontage) <= 0)
    {
        return;
    }

    // 创建结束委托
    FOnMontageEnded EndDelegate;

    EndDelegate.BindUObject(
        this,
        &AMyCharacter::OnAttackEnded
    );

    // 注册蒙太奇结束回调
    Anim->Montage_SetEndDelegate(
        EndDelegate,
        AttackMontage
    );
}
```

```cpp
void AMyCharacter::OnAttackEnded(
    UAnimMontage* Montage,
    bool bInterrupted)
{
    // 关闭攻击状态
    bIsAttacking = false;

    // 关闭伤害检测
    bCanAttackTrace = false;

    // 清空命中记录
    HitActors.Reset();

    if (bInterrupted)
    {
        // 动画被受击、闪避等行为打断
    }
}
```

商业项目中一定要考虑技能的打断逻辑。

否则容易出现：

- 攻击被打断后无法移动。
- 武器持续造成伤害。
- 无敌状态未关闭。
- 连招输入缓存未清空。
- 技能状态无法恢复。

---

# 十二、委托与事件常用函数

委托用于解耦不同模块之间的通信。

例如角色受到伤害，需要通知 UI、音效系统和受击表现系统。

```mermaid
flowchart TD
    A["角色受到伤害"] --> B["HealthComponent 修改血量"]
    B --> C["OnHealthChanged.Broadcast"]
    C --> D["UI 更新血条"]
    C --> E["音效系统"]
    C --> F["受击表现"]
    C --> G["低血量提示"]
```

## 12.1 常用委托函数

| 函数 | 作用 |
|---|---|
| BindUObject | 绑定 UObject 成员函数 |
| BindLambda | 绑定 Lambda |
| Execute | 执行单播委托 |
| ExecuteIfBound | 已绑定时执行 |
| AddUObject | 添加原生多播监听 |
| AddDynamic | 添加动态多播监听 |
| AddUniqueDynamic | 避免重复添加动态监听 |
| RemoveDynamic | 解除动态绑定 |
| RemoveAll | 移除指定对象的绑定 |
| Broadcast | 广播多播委托 |
| IsBound | 检查是否绑定 |

## 12.2 声明血量变化事件

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float, CurrentHealth,
    float, MaxHealth
);
```

```cpp
UPROPERTY(BlueprintAssignable)
FOnHealthChanged OnHealthChanged;
```

## 12.3 绑定事件

```cpp
HealthComponent->OnHealthChanged.AddDynamic(
    this,
    &UMyHealthWidget::UpdateHealth
);
```

接收函数需要符合委托签名。

```cpp
UFUNCTION()
void UpdateHealth(
    float CurrentHealth,
    float MaxHealth
);
```

## 12.4 广播事件

```cpp
Health = FMath::Clamp(
    Health - Damage,
    0.0f,
    MaxHealth
);

// 通知监听者更新
OnHealthChanged.Broadcast(
    Health,
    MaxHealth
);
```

## 12.5 解除事件

```cpp
HealthComponent->OnHealthChanged.RemoveDynamic(
    this,
    &UMyHealthWidget::UpdateHealth
);
```

动态委托支持 UE 反射机制，因此可以与蓝图协作。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/dynamic-delegates-in-unreal-engine?utm_source=chatgpt.com)

需要注意，`Broadcast()` 本身只在当前机器执行，跨网络同步需要配合属性复制或者 RPC。

---

# 十三、网络同步常用函数

## 13.1 常见方法

| 函数或机制 | 中文含义 |
|---|---|
| HasAuthority | 是否具有该 Actor 的权威 |
| IsLocallyControlled | 是否由本机控制 |
| IsLocalController | 是否为本地控制器 |
| GetLocalRole | 获取本地网络角色 |
| GetRemoteRole | 获取远端网络角色 |
| GetNetMode | 获取网络运行模式 |
| SetReplicates | 设置 Actor 复制 |
| SetReplicateMovement | 设置移动复制 |
| ForceNetUpdate | 请求提前进行网络更新 |
| GetLifetimeReplicatedProps | 注册复制属性 |
| OnRep | 属性复制通知回调 |
| Server RPC | 客户端请求服务器执行 |
| Client RPC | 服务器请求所属客户端执行 |
| NetMulticast RPC | 从服务器向相关客户端广播 |

---

## 13.2 HasAuthority()

```cpp
if (HasAuthority())
{
    // 权威端执行伤害结算
    CalculateDamage();
}
```

对于正常由服务器生成并复制的游戏角色，服务器通常具有权威。

需要注意，`HasAuthority()` 判断的是当前 Actor 的权威角色。

客户端自行生成的非复制 Actor 也可能具有 Authority。

如果需要明确判断当前是否运行在网络客户端：

```cpp
if (GetNetMode() == NM_Client)
{
    // 当前是网络客户端
}
```

---

## 13.3 IsLocallyControlled()

```cpp
if (IsLocallyControlled())
{
    // 本地控制角色相关逻辑
}
```

### HasAuthority 和 IsLocallyControlled 区别

假设采用专用服务器，玩家 A 和玩家 B 联机。

观察玩家 A 所控制的同一个复制角色。

| 所在机器 | HasAuthority | IsLocallyControlled |
|---|---|---|
| Dedicated Server | true | false |
| 玩家 A 客户端 | false | true |
| 玩家 B 客户端 | false | false |

如果是监听服务器主机自己的角色，则两者可以同时为 true。

另外，服务器控制的 AI 也可能满足 `IsLocallyControlled()`，因此创建玩家 UI 时还需要确认是本地玩家控制器。

---

## 13.4 属性复制及 OnRep

头文件：

```cpp
UPROPERTY(ReplicatedUsing = OnRep_Health)
float Health = 100.0f;

UFUNCTION()
void OnRep_Health();
```

构造函数：

```cpp
AMyCharacter::AMyCharacter()
{
    bReplicates = true;
}
```

注册复制属性：

```cpp
#include "Net/UnrealNetwork.h"

void AMyCharacter::GetLifetimeReplicatedProps(
    TArray<FLifetimeProperty>& OutLifetimeProps
) const
{
    Super::GetLifetimeReplicatedProps(
        OutLifetimeProps
    );

    DOREPLIFETIME(AMyCharacter, Health);
}
```

客户端回调：

```cpp
void AMyCharacter::OnRep_Health()
{
    // 通知UI刷新
    OnHealthChanged.Broadcast(
        Health,
        MaxHealth
    );
}
```

### 网络同步执行流程

```mermaid
sequenceDiagram
    participant A as 玩家客户端
    participant S as 服务器
    participant B as 其他客户端

    A->>S: 请求攻击
    S->>S: 校验攻击条件
    S->>S: 计算命中和伤害
    S->>S: 修改Health
    S-->>A: 复制Health
    S-->>B: 复制Health
    A->>A: OnRep_Health更新UI
    B->>B: OnRep_Health更新UI
```

C++ 中服务器直接修改复制属性时，一般不会因此自动执行对应的客户端 RepNotify 回调。

监听服务器需要刷新本地表现时，可以将公共更新逻辑抽取为单独函数。

另外，属性复制关注状态变化，连续多次修改可能合并，客户端不一定收到所有中间值。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/replicate-actor-properties-in-unreal-engine?utm_source=chatgpt.com)

---

## 13.5 RPC

```cpp
// 请求服务器执行
UFUNCTION(Server, Reliable)
void ServerAttack();
```

```cpp
void AMyCharacter::ServerAttack_Implementation()
{
    // 校验技能冷却、状态等
    if (!CanAttack())
    {
        return;
    }

    // 服务器执行攻击
    ExecuteAttack();
}
```

```cpp
// 向相关客户端广播表现
UFUNCTION(NetMulticast, Unreliable)
void MulticastPlayAttackFX();
```

```cpp
void AMyCharacter::MulticastPlayAttackFX_Implementation()
{
    PlayAttackEffect();
}
```

### Reliable 和 Unreliable

| 类型 | 特点 | 应用场景 |
|---|---|---|
| Reliable | 可靠传输、丢包重传 | 低频重要请求 |
| Unreliable | 可能丢失 | 高频、可丢弃表现 |

RPC 的实际执行位置受到调用端、Actor 是否复制以及网络所有权的影响。例如客户端通常需要通过自己拥有的复制 Actor 发送 Server RPC。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/remote-procedure-calls-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 十四、资源加载相关函数

## 14.1 常用方法

| 函数 | 作用 |
|---|---|
| LoadObject | 按路径同步加载对象 |
| LoadClass | 按路径同步加载类 |
| LoadSynchronous | 软引用同步加载 |
| RequestAsyncLoad | 异步加载资源 |
| GetStreamableManager | 获取流式资源管理器 |
| LoadPrimaryAsset | 加载主资源 |
| UnloadPrimaryAsset | 释放主资源加载管理 |
| ToSoftObjectPath | 获取软引用路径 |
| IsNull | 是否未配置路径 |
| IsValid | 是否已经指向有效加载对象 |
| Get | 获取当前已加载对象 |

---

## 14.2 同步加载

```cpp
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> AttackMontage;
```

```cpp
UAnimMontage* Montage =
    AttackMontage.LoadSynchronous();
```

如果资源尚未加载，同步加载可能造成游戏线程等待。

例如玩家第一次释放技能时，需要加载：

- 攻击动画。
- Niagara 特效。
- 音效。
- 材质。
- 武器模型。

所有资源都在释放瞬间同步加载，容易造成卡顿。

---

## 14.3 异步加载 RequestAsyncLoad()

```cpp
#include "Engine/AssetManager.h"
#include "Engine/StreamableManager.h"
```

```cpp
// 头文件成员
TSharedPtr<FStreamableHandle> LoadHandle;

UPROPERTY()
TObjectPtr<UAnimMontage> LoadedMontage;
```

```cpp
void AMyCharacter::LoadAttackResource()
{
    if (AttackMontage.IsNull())
    {
        return;
    }

    FStreamableManager& Manager =
        UAssetManager::GetStreamableManager();

    LoadHandle = Manager.RequestAsyncLoad(
        AttackMontage.ToSoftObjectPath(),

        FStreamableDelegate::CreateUObject(
            this,
            &AMyCharacter::OnAttackLoaded
        )
    );
}
```

```cpp
void AMyCharacter::OnAttackLoaded()
{
    // 获取加载完成的动画资源
    LoadedMontage = AttackMontage.Get();

    if (!LoadedMontage)
    {
        return;
    }

    // 标记资源准备完成
    bAttackResourceReady = true;
}
```

### 商业项目中的资源加载策略

```mermaid
flowchart TD
    A["加载角色配置"] --> B["读取技能软引用"]
    B --> C["角色进入战斗前"]
    C --> D["异步预加载常用技能"]
    D --> E["保存资源引用"]
    E --> F["技能释放时直接使用"]
    F --> G["角色退出或切换"]
    G --> H["按需释放资源引用"]
    H --> I["后续GC回收无引用资源"]
```

异步加载完成后还要考虑引用保活、请求取消、角色切换和过期回调。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/asynchronous-asset-loading-in-unreal-engine?utm_source=chatgpt.com)

---

# 十五、TArray、TMap、TSet 常用函数

## 15.1 TArray 动态数组

```cpp
TArray<int32> Numbers;
```

| 函数 | 作用 |
|---|---|
| Add | 添加元素 |
| Emplace | 原地构造元素 |
| AddUnique | 添加不重复元素 |
| Append | 追加数组 |
| Insert | 指定位置插入 |
| Remove | 删除匹配元素 |
| RemoveAt | 按下标删除 |
| RemoveAtSwap | 快速删除，不保证顺序 |
| RemoveAll | 按条件删除 |
| Num | 元素数量 |
| IsEmpty | 是否为空 |
| IsValidIndex | 下标是否合法 |
| Contains | 是否包含 |
| Find | 获取元素下标 |
| Sort | 排序 |
| Reserve | 预留容量 |
| SetNum | 设置元素数量 |
| Reset | 清空元素，通常保留已有容量 |
| Empty | 清空并调整分配空间 |
| Shrink | 收缩多余容量 |

```cpp
TArray<int32> Array;

// 预留100个元素的空间
Array.Reserve(100);

Array.Add(10);
Array.Add(20);
Array.Add(30);

// 安全访问
if (Array.IsValidIndex(1))
{
    int32 Value = Array[1];
}
```

### RemoveAt 和 RemoveAtSwap 区别

原数组：

```cpp
[10, 20, 30, 40, 50]
```

删除下标 1。

```cpp
Array.RemoveAt(1);
```

结果：

```cpp
[10, 30, 40, 50]
```

如果使用：

```cpp
Array.RemoveAtSwap(1);
```

结果：

```cpp
[10, 50, 30, 40]
```

| 对比项 | RemoveAt | RemoveAtSwap |
|---|---|---|
| 保持顺序 | 是 | 否 |
| 删除单个元素的搬移成本 | 最坏 O(n) | 通常 O(1)，不计缩容 |
| 适合场景 | 背包顺序、连招列表 | 怪物集合、临时目标列表 |

---

## 15.2 TMap 键值映射

```cpp
TMap<int32, float> SkillCooldowns;
```

```cpp
// 添加技能冷却
SkillCooldowns.Add(1001, 5.0f);
SkillCooldowns.Add(1002, 10.0f);

// 查找技能
if (float* Cooldown =
    SkillCooldowns.Find(1001))
{
    *Cooldown -= 1.0f;
}

// 判断是否存在
if (SkillCooldowns.Contains(1002))
{
}

// 删除
SkillCooldowns.Remove(1002);
```

### 高频函数 FindOrAdd()

```cpp
TMap<int32, int32> KillCounts;

// 没有对应的键就创建默认值
KillCounts.FindOrAdd(EnemyId)++;
```

适合：

- 技能 ID 与技能实例映射。
- 道具 ID 与数量映射。
- Buff ID 与 Buff 对象映射。
- 怪物类型与击杀数量映射。

---

## 15.3 TSet 集合

```cpp
TSet<int32> HitEnemyIds;

HitEnemyIds.Add(1001);
HitEnemyIds.Add(1001);
HitEnemyIds.Add(1002);
```

最终：

```cpp
HitEnemyIds.Num(); // 2
```

TSet 默认不允许重复元素。

常用场景：

- 攻击命中去重。
- 已学习技能记录。
- 已触发机关记录。
- 已加载资源 ID。
- 已处理对象集合。

## 15.4 三种容器的区别

| 对比项 | TArray | TMap | TSet |
|---|---|---|---|
| 数据结构 | 动态数组 | 哈希映射 | 哈希集合 |
| 按连续下标访问 | 支持 | 不支持 | 不支持 |
| 是否维护插入顺序 | 通常维护 | 不保证 | 不保证 |
| 是否允许重复 | 允许 | 默认 Key 唯一 | 默认唯一 |
| 常规查找 | O(n) | 平均 O(1) | 平均 O(1) |
| 内存局部性 | 较好 | 相对较弱 | 相对较弱 |
| 常见用途 | 顺序列表 | 键值查找 | 去重 |

---

# 十六、GAS 技能系统常用函数

GAS 全称 Gameplay Ability System，游戏技能系统。

## 16.1 ASC 常用函数

ASC 即 `UAbilitySystemComponent`，技能系统组件。

| 函数 | 中文含义 |
|---|---|
| InitAbilityActorInfo | 初始化技能系统所属对象和执行角色 |
| GiveAbility | 授予技能 |
| ClearAbility | 移除指定技能 |
| ClearAllAbilities | 移除全部技能 |
| TryActivateAbility | 根据 Handle 尝试激活技能 |
| TryActivateAbilityByClass | 根据类尝试激活技能 |
| TryActivateAbilitiesByTag | 根据标签尝试激活技能 |
| FindAbilitySpecFromHandle | 根据句柄查找 AbilitySpec |
| FindAbilitySpecFromClass | 根据类查找 AbilitySpec |
| CancelAbility | 取消指定技能 |
| CancelAllAbilities | 取消全部相关技能 |
| HasMatchingGameplayTag | 判断是否拥有标签 |
| AddLooseGameplayTag | 添加松散标签 |
| RemoveLooseGameplayTag | 移除松散标签 |
| MakeEffectContext | 创建效果上下文 |
| MakeOutgoingSpec | 创建 GameplayEffect 规格 |
| ApplyGameplayEffectSpecToSelf | 对自身应用效果 |
| ApplyGameplayEffectSpecToTarget | 对目标应用效果 |
| RemoveActiveGameplayEffect | 移除持续效果 |
| GetNumericAttribute | 获取属性数值 |

---

## 16.2 GiveAbility() 授予技能

```cpp
if (HasAuthority() && AttackAbilityClass)
{
    FGameplayAbilitySpec Spec(
        AttackAbilityClass, // 技能类
        1,                  // 技能等级
        INDEX_NONE,         // 输入ID
        this                // 技能来源
    );

    AttackHandle = ASC->GiveAbility(Spec);
}
```

GiveAbility 的主要作用是将技能对应的 AbilitySpec 加入 ASC 管理的技能集合。

授予技能后，还需要激活才能执行对应的技能逻辑。

---

## 16.3 TryActivateAbility()

```cpp
bool bSuccess =
    ASC->TryActivateAbility(AttackHandle);
```

也可以根据技能类激活。

```cpp
ASC->TryActivateAbilityByClass(
    AttackAbilityClass
);
```

简化调用流程：

```mermaid
flowchart TD
    A["TryActivateAbility"] --> B["查找AbilitySpec"]
    B --> C["CanActivateAbility"]
    C --> D{"标签、消耗、冷却等条件满足"}
    D -->|否| E["激活失败"]
    D -->|是| F["ActivateAbility"]
    F --> G["按设计调用CommitAbility"]
    G --> H["播放动画与执行战斗逻辑"]
    H --> I["EndAbility"]
```

GAS 中还会涉及网络执行策略、实例化策略和预测机制。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-gameplay-abilities-in-unreal-engine?utm_source=chatgpt.com)

---

## 16.4 CommitAbility()

```cpp
if (!CommitAbility(
        Handle,
        ActorInfo,
        ActivationInfo))
{
    EndAbility(
        Handle,
        ActorInfo,
        ActivationInfo,
        true,
        true
    );

    return;
}
```

主要负责按照技能配置提交：

- 技能消耗。
- 技能冷却。
- 提交阶段的条件检查。

### 为什么技能激活和技能提交需要分开？

例如一个蓄力攻击：

1. 按下攻击键开始蓄力。
2. 持续播放蓄力动画。
3. 玩家可能主动取消。
4. 达到释放条件。
5. 正式消耗能量。
6. 进入技能冷却。

如果项目希望蓄力取消时不扣除能量，就可以将提交时机安排在实际释放阶段。

---

## 16.5 HasMatchingGameplayTag()

```cpp
if (ASC->HasMatchingGameplayTag(
    StunTag))
{
    // 眩晕期间禁止攻击
    return;
}
```

常见战斗标签设计：

| GameplayTag | 含义 |
|---|---|
| State.Attacking | 攻击中 |
| State.Stun | 眩晕 |
| State.Dead | 死亡 |
| State.Invincible | 无敌 |
| State.SuperArmor | 霸体 |
| State.Dodging | 闪避中 |
| State.Parrying | 弹反中 |
| Ability.Attack | 普通攻击技能 |
| Ability.Dodge | 闪避技能 |
| Cooldown.Skill | 技能冷却 |

标签适合管理多种并存状态以及技能之间的阻止、取消关系。

---

# 十七、UI 常用函数

## 17.1 常见 UI 函数

| 函数 | 作用 |
|---|---|
| CreateWidget | 创建界面 |
| AddToViewport | 添加到视口 |
| AddToPlayerScreen | 添加到所属玩家屏幕 |
| RemoveFromParent | 从父级移除 |
| SetVisibility | 设置显隐 |
| SetIsEnabled | 设置是否可操作 |
| SetText | 设置文本 |
| SetPercent | 设置进度条 |
| PlayAnimation | 播放 UI 动画 |
| StopAnimation | 停止 UI 动画 |
| NativeOnInitialized | 初始化回调 |
| NativeConstruct | 构建回调 |
| NativeDestruct | 界面移除相关回调 |
| NativeTick | 每帧更新 |

## 17.2 创建 HUD

```cpp
if (APlayerController* PC =
    Cast<APlayerController>(GetController()))
{
    if (PC->IsLocalController() && HUDClass)
    {
        HUDWidget = CreateWidget<UMyHUDWidget>(
            PC,
            HUDClass
        );

        if (HUDWidget)
        {
            HUDWidget->AddToViewport();
        }
    }
}
```

## 17.3 更新血条

```cpp
void UMyHUDWidget::UpdateHealth(
    float Health,
    float MaxHealth)
{
    if (!HealthBar || MaxHealth <= 0.0f)
    {
        return;
    }

    float Percent = FMath::Clamp(
        Health / MaxHealth,
        0.0f,
        1.0f
    );

    HealthBar->SetPercent(Percent);
}
```

项目中推荐采用事件驱动进行血条更新。

```mermaid
flowchart LR
    A["角色血量变化"] --> B["属性变化事件"]
    B --> C["UI回调"]
    C --> D["SetPercent"]
```

避免每个 UI 控件都在 Tick 中持续查询角色状态。

---

# 十八、数据配置常用函数

## 18.1 DataTable 的 FindRow()

假设存在技能配置表。

| RowName | 技能名称 | 伤害 | 冷却 |
|---|---|---:|---:|
| Skill_1001 | 普通攻击 | 100 | 0 |
| Skill_1002 | 重击 | 250 | 3 |
| Skill_1003 | 大招 | 1200 | 20 |

定义结构体：

```cpp
USTRUCT(BlueprintType)
struct FSkillRow : public FTableRowBase
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere)
    float Damage = 0;

    UPROPERTY(EditAnywhere)
    float Cooldown = 0;

    // 动画使用软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UAnimMontage> Montage;
};
```

读取配置：

```cpp
if (!SkillTable)
{
    return;
}

const FSkillRow* Row =
    SkillTable->FindRow<FSkillRow>(
        TEXT("Skill_1002"),
        TEXT("FindSkillConfig")
    );

if (Row)
{
    float Damage = Row->Damage;

    float Cooldown = Row->Cooldown;
}
```

### 常用 DataTable 方法

| 函数 | 作用 |
|---|---|
| FindRow | 根据行名查询 |
| GetAllRows | 获取全部配置行 |
| GetRowNames | 获取所有行名 |
| GetRowMap | 获取底层行映射 |
| GetRowStruct | 获取配置结构类型 |

如果配置数据包含大量动画和特效资源，建议根据加载需求使用软引用，避免加载配置时连带加载大量高成本资源。

---

# 十九、开发调试常用函数和宏

## 19.1 UE_LOG

```cpp
UE_LOG(
    LogTemp,
    Warning,
    TEXT("当前生命值：%f"),
    Health
);
```

### 常见输出格式

```cpp
// 整数
UE_LOG(LogTemp, Log,
    TEXT("ID = %d"), ID);

// 浮点数
UE_LOG(LogTemp, Log,
    TEXT("Health = %.2f"), Health);

// 字符串
UE_LOG(LogTemp, Log,
    TEXT("Name = %s"), *PlayerName);

// FVector
UE_LOG(LogTemp, Log,
    TEXT("Location = %s"),
    *GetActorLocation().ToString());

// UObject名称
UE_LOG(LogTemp, Log,
    TEXT("Target = %s"),
    *GetNameSafe(Target));

// 布尔值
UE_LOG(LogTemp, Log,
    TEXT("IsDead = %s"),
    bIsDead ? TEXT("True") : TEXT("False"));
```

## 19.2 屏幕打印

```cpp
if (GEngine)
{
    GEngine->AddOnScreenDebugMessage(
        -1,
        3.0f,
        FColor::Red,
        TEXT("技能释放成功")
    );
}
```

## 19.3 DrawDebug 调试绘制

```cpp
#include "DrawDebugHelpers.h"
```

绘制射线：

```cpp
DrawDebugLine(
    GetWorld(),
    Start,
    End,
    FColor::Green,
    false,
    2.0f,
    0,
    2.0f
);
```

绘制攻击范围：

```cpp
DrawDebugSphere(
    GetWorld(),
    GetActorLocation(),
    300.0f,        // 半径
    32,            // 分段数量
    FColor::Red,
    false,
    2.0f
);
```

| 函数 | 作用 |
|---|---|
| DrawDebugLine | 绘制线段 |
| DrawDebugSphere | 绘制球体 |
| DrawDebugBox | 绘制盒体 |
| DrawDebugCapsule | 绘制胶囊体 |
| DrawDebugDirectionalArrow | 绘制方向箭头 |
| DrawDebugPoint | 绘制点 |
| DrawDebugString | 绘制调试文字 |
| DrawDebugCoordinateSystem | 绘制坐标系 |
| DrawDebugCone | 绘制圆锥范围 |

## 19.4 check、ensure、verify

```cpp
check(CombatComponent != nullptr);
```

```cpp
if (!ensure(IsValid(Target)))
{
    return;
}
```

```cpp
ensureMsgf(
    IsValid(WeaponMesh),
    TEXT("武器组件初始化失败")
);
```

| 宏 | 作用 | 失败后的典型行为 |
|---|---|---|
| check | 强制断言 | 在启用检查的构建中中止 |
| checkf | 带信息的强制断言 | 中止并输出信息 |
| ensure | 非致命断言 | 记录错误，允许继续运行 |
| ensureMsgf | 带信息的非致命断言 | 记录自定义错误 |
| verify | 验证表达式 | 即使关闭检查也会执行表达式 |

具体诊断行为与构建配置有关。

---

# 二十、综合实战：一次普通攻击涉及哪些函数？

以类似鸣潮的第三人称动作游戏为例，假设玩家按下鼠标左键进行普通攻击。

## 20.1 完整调用流程

```mermaid
flowchart TD
    A["玩家按下攻击键"] --> B["Enhanced Input · BindAction"]
    B --> C["ASC · TryActivateAbility"]
    C --> D["CanActivateAbility 条件检查"]
    D --> E["ActivateAbility 激活技能"]
    E --> F["CommitAbility 提交消耗"]
    F --> G["Montage_Play 播放攻击动画"]
    G --> H["AnimNotifyState 开启攻击窗口"]
    H --> I["GetSocketLocation 获取武器位置"]
    I --> J["SweepMultiByChannel 武器扫掠"]
    J --> K["TSet 命中去重"]
    K --> L["服务器校验与伤害计算"]
    L --> M["GameplayEffect 修改生命值"]
    M --> N["属性复制"]
    N --> O["属性变化委托通知UI"]
    O --> P["SetPercent 更新血条"]
    G --> Q["动画结束或被打断"]
    Q --> R["EndAbility 清理技能"]
```

## 20.2 每个阶段涉及的方法

| 阶段 | 核心函数 | 主要职责 |
|---|---|---|
| 输入 | BindAction | 接收攻击输入 |
| 技能请求 | TryActivateAbility | 请求激活技能 |
| 状态判断 | HasMatchingGameplayTag | 判断眩晕、死亡等状态 |
| 资源消耗 | CommitAbility | 扣除体力、提交冷却 |
| 自动转向 | RInterpTo | 朝向敌人 |
| 播放动作 | Montage_Play | 播放普通攻击动画 |
| 连招处理 | Montage_SetNextSection | 设置下一段攻击 |
| 攻击窗口 | NotifyBegin | 开启伤害检测 |
| 武器轨迹 | GetSocketLocation | 获取武器世界位置 |
| 命中判断 | SweepMultiByChannel | 检测攻击目标 |
| 去重 | TSet::Contains | 防止重复命中 |
| 伤害结算 | ApplyGameplayEffectSpecToTarget | 应用伤害效果 |
| 击退 | LaunchCharacter | 受击位移 |
| 网络同步 | RepNotify | 同步属性变化 |
| UI 更新 | Broadcast、SetPercent | 更新生命值显示 |
| 技能结束 | EndAbility | 清理技能运行状态 |

上面采用 GAS 伤害流程。前文 `ApplyDamage()` 示例展示的是 UE 通用伤害事件流程，实际项目应统一伤害结算入口，避免两个系统重复扣血。

---

# 二十一、UE5 高频面试问题及答案

## 1. CreateDefaultSubobject、NewObject、SpawnActor 有什么区别？

- `CreateDefaultSubobject` 用于构造阶段创建默认子对象。
- `NewObject` 用于运行时创建 UObject。
- `SpawnActor` 用于生成并初始化世界中的 Actor。

Actor 生成还涉及世界注册、组件初始化、构造脚本和游戏生命周期。

---

## 2. 构造函数和 BeginPlay 有什么区别？

构造函数负责对象默认结构、组件及默认属性的建立，创建 CDO 时也会执行。

BeginPlay 负责进入游戏运行阶段后的初始化，可以访问更多运行时上下文，但仍需处理依赖对象尚未准备完成的情况。

---

## 3. 为什么不建议在 Tick 中频繁调用 GetAllActorsOfClass？

主要成本包括：

- 遍历符合条件的 Actor。
- 收集大量匹配结果。
- 输出数组的内存操作。
- 多个对象重复执行相同查询。

可以改为：

- 使用 Subsystem 维护怪物注册表。
- 使用 Overlap 进行局部空间查询。
- 缓存对象引用。
- 降低查询频率。
- 使用事件在对象生成、销毁时更新集合。

---

## 4. AddMovementInput 和 SetActorLocation 有什么区别？

| 对比项 | AddMovementInput | SetActorLocation |
|---|---|---|
| 作用 | 提供移动输入 | 直接请求修改位置 |
| 速度计算 | 移动组件负责 | 调用者负责 |
| 加速度 | 支持移动组件逻辑 | 不自动计算 |
| 地面检测 | 角色移动组件处理 | 不自动执行完整角色移动逻辑 |
| 网络预测 | CharacterMovement 支持 | 普通手动位置修改不能自动获得相同预测 |
| 常见用途 | 角色行走 | 传送、机关移动、特殊定位 |

---

## 5. 如何判断敌人是否在角色前方 120° 范围内？

计算角色前方向量与指向敌人的单位方向向量的点积。

\[
Dot\geq\cos(60^\circ)=0.5
\]

再结合距离、高度差和障碍物检测判断目标是否有效。

---

## 6. 如何判断敌人在角色左边还是右边？

可以使用叉积的 Z 分量，或者计算角色右方向量与目标方向的点积。

```cpp
double Side = FVector::DotProduct(
    GetActorRightVector(),
    TargetDirection
);
```

- 大于 0 表示右侧。
- 小于 0 表示左侧。
- 等于 0 表示没有左右方向分量。

---

## 7. 为什么高速武器攻击会出现漏判？

因为相邻帧的武器位置可能相距很远，仅检查当前帧位置无法覆盖中间经过的区域。

解决方案：

- 使用上一帧到当前帧的 Sweep。
- 沿武器长度进行多点采样。
- 高速旋转时增加轨迹子步。
- 合理设置检测半径。
- 确保动画骨骼更新时机正确。
- 使用 TSet 对攻击目标去重。

---

## 8. Timer 和 Tick 哪个性能更好？

取决于更新频率、对象数量和实际执行内容。

低频、延迟、一次性逻辑通常适合 Timer。

连续移动、动画相关位置检测、摄像机跟随通常适合 Tick。

大量高频 Timer 同样会产生调度成本。

---

## 9. 为什么 NewObject 创建的对象可能被 GC 回收？

因为 UObject 的生命周期由 UE 垃圾回收系统管理。

如果对象没有通过可达的强引用链被 GC 追踪，即使局部裸指针仍然保存其地址，也可能被回收。

常用解决方式：

```cpp
UPROPERTY()
TObjectPtr<USkillInstance> CurrentSkill;
```

---

## 10. HasAuthority 和 IsLocallyControlled 有什么区别？

- HasAuthority 判断当前对象是否具有权威角色。
- IsLocallyControlled 判断当前 Pawn 是否被当前机器上的本地控制器控制。

前者常用于权威游戏逻辑，后者常用于本地输入、摄像机和预测表现。

---

## 11. 为什么不能只靠客户端 ApplyDamage 扣血？

客户端数据可能不可信，而且本地修改无法自动保证服务器与其他客户端一致。

常见流程为：

1. 客户端预测攻击表现。
2. 向服务器发送攻击请求或必要的目标数据。
3. 服务器校验技能状态、时间、距离和命中条件。
4. 服务器计算伤害。
5. 复制最终属性状态。
6. 客户端更新 UI 和表现。

---

## 12. 如何避免技能第一次释放时卡顿？

- 使用软引用管理技能资源。
- 角色进入战斗前进行异步预加载。
- 按需保留已经加载的资源。
- 对高频技能进行常驻管理。
- 提前准备相关特效和 PSO。
- 避免技能释放时同步加载大量资源。
- 使用 Unreal Insights 排查实际卡顿来源。

---

# 二十二、最值得优先掌握的 40 个函数和接口

如果目标是应聘中高级 UE5 动作游戏客户端开发岗位，我建议先熟练掌握下面这些。

| 模块 | 必须掌握 |
|---|---|
| 生命周期 | BeginPlay、Tick、EndPlay、Destroy |
| 对象创建 | CreateDefaultSubobject、NewObject、SpawnActor、SpawnActorDeferred |
| 对象获取 | GetWorld、GetOwner、GetController、FindComponentByClass |
| 类型判断 | Cast、IsValid、IsA |
| 数学 | DistSquared、GetSafeNormal、DotProduct、CrossProduct、Lerp、RInterpTo |
| 移动 | AddMovementInput、GetCharacterMovement、LaunchCharacter、SetMovementMode |
| 碰撞 | LineTraceSingleByChannel、SweepMultiByChannel、OverlapMultiByObjectType |
| 动画 | GetAnimInstance、Montage_Play、Montage_SetNextSection、GetSocketLocation |
| 定时器 | SetTimer、ClearTimer |
| 网络 | HasAuthority、IsLocallyControlled、GetLifetimeReplicatedProps |
| 资源 | RequestAsyncLoad |
| GAS | GiveAbility、TryActivateAbility |

对于鸣潮类动作游戏开发，尤其建议深入研究以下六组函数背后的引擎实现。

1. **SpawnActor** —— Actor 生命周期、组件注册、对象初始化。
2. **AddMovementInput** —— CharacterMovement、移动模拟、客户端预测。
3. **SweepMultiByChannel** —— Chaos 碰撞查询、武器轨迹检测。
4. **Montage_Play** —— 动画更新、蒙太奇实例、Slot 和动画混合。
5. **TryActivateAbility** —— GAS 技能生命周期、AbilitySpec、网络预测。
6. **RequestAsyncLoad** —— 异步加载、资源依赖和 GC 生命周期。

掌握这些函数的调用条件、内部执行流程、性能成本和网络行为，能够覆盖相当多的 UE5 游戏客户端实际开发与技术面试场景。
