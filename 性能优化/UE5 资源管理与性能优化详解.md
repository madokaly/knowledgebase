# UE5 资源管理与性能优化详解

以《鸣潮》这类开放世界动作游戏为背景，从 **UE5 游戏客户端开发、中高级社招面试、引擎底层原理、商业项目实践** 四个方面，详细讲解资源管理与优化。

资源管理是大型游戏客户端开发中非常重要的模块，直接影响游戏的启动速度、内存占用、切换角色速度、战斗流畅度、安装包大小以及崩溃率。

例如，一个游戏中存在：

- 100 个可操作角色。
- 500 个怪物。
- 3000 个技能。
- 10000 个动画资源。
- 数万张纹理贴图。
- 大量特效、音频、UI、场景资源。

如果在游戏启动时全部加载，内存很快就会超出设备限制。如果全部等到使用时再加载，又会出现释放技能卡顿、角色切换卡顿、怪物突然出现等问题。

因此，资源管理的核心是解决以下问题。

> **加载什么资源、什么时候加载、通过什么方式加载、由谁持有、什么时候释放，以及如何控制资源占用。**

---

# 一、资源管理核心知识点

以下星级代表建议的面试复习优先级。

| 知识点 | 核心内容 | 面试重要程度 |
|---|---|---|
| 硬引用与软引用 | 资源依赖、按需加载 | ★★★★★ |
| 同步加载与异步加载 | 加载阻塞、异步回调 | ★★★★★ |
| AssetManager | 资源管理器 | ★★★★★ |
| StreamableManager | 异步资源加载管理器 | ★★★★★ |
| StreamableHandle | 加载句柄与生命周期 | ★★★★★ |
| GC 垃圾回收 | 资源释放与引用关系 | ★★★★★ |
| 资源预加载 | 避免运行时卡顿 | ★★★★★ |
| 资源依赖管理 | 蓝图、CDO、配置表依赖 | ★★★★★ |
| 资源缓存与淘汰 | LRU、引用计数、内存预算 | ★★★★★ |
| 内存分析 | Memory Insights、MemReport | ★★★★★ |
| Texture Streaming | 纹理流送、显存优化 | ★★★★★ |
| World Partition | 开放世界资源加载 | ★★★★★ |
| 对象池 | 避免频繁创建销毁 | ★★★★★ |
| Asset Registry | 资源注册表与元数据 | ★★★★ |
| Asset Bundle | 资源分组加载 | ★★★★ |
| Cook、Chunk | 资源烘焙与分包 | ★★★★ |
| IoStore | 底层资源存储与读取 | ★★★★ |
| PSO 预缓存 | 首次渲染卡顿优化 | ★★★★ |
| 资源热更新 | 资源版本、增量更新 | ★★★★ |

---

# 二、UE5 资源管理整体架构

首先了解 UE5 中各个资源管理模块之间的关系。

```mermaid
flowchart TD
    A["Gameplay 游戏业务层"] --> B["项目资源管理模块"]
    B --> C["AssetManager<br/>资源管理器"]
    C --> D["Asset Registry<br/>资源注册表"]
    C --> E["StreamableManager<br/>异步加载管理器"]
    D --> F["资源路径、类型、依赖、元数据"]
    E --> G["Async Loading<br/>异步包加载"]
    G --> H["IoDispatcher<br/>底层 IO 调度"]
    H --> I["IoStore / Pak<br/>资源存储"]
    G --> J["UObject 对象创建与初始化"]
    J --> K["CPU 内存"]
    J --> L["Render Thread / RHI<br/>渲染资源初始化"]
    L --> M["GPU 显存"]
    J --> N["GC 垃圾回收"]
```

## 2.1 各个模块的职责

| 模块 | 中文名称 | 主要职责 |
|---|---|---|
| UAssetManager | 资源管理器 | 资源分类、加载策略、生命周期、分包规则 |
| FAssetRegistryModule | 资源注册表模块 | 查询资源信息和依赖关系 |
| FStreamableManager | 流式加载管理器 | 发起同步、异步资源加载 |
| FStreamableHandle | 资源加载句柄 | 查询进度、取消加载、持有资源 |
| AsyncLoading2 | 异步加载系统 | 包加载、对象创建、序列化 |
| FIoDispatcher | IO 调度器 | 底层数据读取与请求调度 |
| IoStore | 资源存储系统 | 存储打包后的资源数据 |
| GC | 垃圾回收系统 | 回收不可达 UObject |
| Texture Streaming | 纹理流送系统 | 控制纹理分辨率和显存占用 |
| World Partition | 世界分区 | 控制开放世界场景加载与卸载 |

其中，`UAssetManager` 内部包含 `FStreamableManager`，由后者负责具体的资源加载请求和资源持有。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/asset-management-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

---

# 三、硬引用与软引用（★★★★★）

这是 UE5 资源管理中最基础、最重要的知识点。

## 3.1 什么是硬引用（Hard Reference）

硬引用是指一个资源直接引用另一个资源。

当资源 A 被加载时，如果资源 A 对资源 B 存在序列化的硬引用，那么通常资源 B 也会被加载。

例如：

```cpp
UPROPERTY(EditDefaultsOnly)
TObjectPtr<USkeletalMesh> CharacterMesh;

UPROPERTY(EditDefaultsOnly)
TObjectPtr<UAnimMontage> AttackMontage;

UPROPERTY(EditDefaultsOnly)
TObjectPtr<UNiagaraSystem> AttackEffect;
```

如果在角色蓝图默认属性中配置了这些资源，那么加载该角色蓝图类时，就可能将对应的模型、动画、特效及其依赖一起加载。

### 资源依赖关系

```mermaid
flowchart TD
    A["BP_PlayerCharacter<br/>角色蓝图"] --> B["角色模型"]
    A --> C["攻击动画"]
    A --> D["攻击特效"]
    A --> E["武器蓝图"]
    B --> F["角色材质"]
    F --> G["角色贴图"]
    D --> H["特效材质"]
    H --> I["特效贴图"]
    E --> J["武器模型"]
    J --> K["武器材质"]
    K --> L["武器贴图"]
```

假设各资源独占的内存如下。

| 资源 | 示例内存 |
|---|---:|
| 角色蓝图 | 2 MB |
| 角色模型 | 30 MB |
| 角色贴图 | 80 MB |
| 动画资源 | 50 MB |
| 特效资源 | 60 MB |
| 武器资源 | 40 MB |
| 音频资源 | 20 MB |
| 合计 | 282 MB |

你可能只是想获取角色蓝图中的一个属性，却间接引入了大量资源。

这种现象通常称为**引用链导致的资源连带加载**。

以上数据仅用于说明问题，真实内存需要考虑资源共享、纹理流送和目标平台压缩格式。

---

## 3.2 硬引用的优缺点

### 优点

- 使用方便。
- 加载完成后可以直接访问。
- 依赖关系明确。
- 可以通过 GC 可追踪的强引用维持资源生命周期。
- 适合必定使用的资源。

### 缺点

- 容易造成大量资源连带加载。
- 增加启动时间。
- 增加内存占用。
- 容易导致资源无法按预期释放。
- 复杂蓝图容易形成庞大的依赖关系。

### 适合使用硬引用的场景

- 全局通用的小型资源。
- 角色必定使用的基础资源。
- 常驻 HUD 的基础元素。
- 高频使用且生命周期一致的资源。
- 已加载后需要明确持有的资源。

注意，**硬引用本身没有问题，真正需要优化的是不合理的生命周期绑定。**

---

## 3.3 什么是软引用（Soft Reference）

软引用主要保存资源路径，可以在资源尚未加载时引用它。

```cpp
UPROPERTY(EditDefaultsOnly)
TSoftObjectPtr<USkeletalMesh> CharacterMesh;

UPROPERTY(EditDefaultsOnly)
TSoftObjectPtr<UAnimMontage> AttackMontage;

UPROPERTY(EditDefaultsOnly)
TSoftObjectPtr<UNiagaraSystem> AttackEffect;
```

加载当前对象时，这些字段不会仅仅因为保存了软引用，就强制加载对应资源。需要使用时，可以主动发起加载请求。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/referencing-assets-in-unreal-engine?utm_source=chatgpt.com)

例如：

```cpp
// 判断是否配置了资源路径
if (!AttackMontage.IsNull())
{
    // 获取已经加载到内存中的资源
    UAnimMontage* Montage = AttackMontage.Get();

    if (Montage)
    {
        // 资源已经加载，可以直接使用
        PlayAnimMontage(Montage);
    }
}
```

这里需要特别注意：

```cpp
AttackMontage.Get();
```

**Get() 不会主动加载资源。**

如果资源没有加载，它通常会返回 `nullptr`。

---

## 3.4 TSoftObjectPtr 的常用方法

| 方法 | 作用 | 是否触发加载 |
|---|---|---|
| `IsNull()` | 是否没有配置资源路径 | 否 |
| `IsValid()` | 当前是否能获取有效对象 | 否 |
| `IsPending()` | 存在路径但当前未解析到有效对象 | 否 |
| `Get()` | 获取已加载对象 | 否 |
| `LoadSynchronous()` | 同步加载资源 | 是 |
| `ToSoftObjectPath()` | 获取软引用路径 | 否 |
| `Reset()` | 清空软引用 | 否 |

例如：

```cpp
if (AttackMontage.IsNull())
{
    // 没有配置资源
}
else if (AttackMontage.IsValid())
{
    // 资源已经加载
}
else if (AttackMontage.IsPending())
{
    // 存在资源路径，但当前没有有效对象
    // 不代表一定正在异步加载
}
```

`IsPending()` 是面试中比较容易回答错误的地方。

---

## 3.5 UE5 常见资源引用类型对比

| 类型 | 中文含义 | 可保存未加载资源路径 | 能否阻止 GC |
|---|---|---|---|
| `UObject*` | 原始对象指针 | 否 | 取决于是否被 GC 追踪 |
| `TObjectPtr<T>` | UObject 对象指针 | 否 | 作为可达对象的反射属性时可以 |
| `TSoftObjectPtr<T>` | 对象软引用 | 是 | 否 |
| `TSoftClassPtr<T>` | 类软引用 | 是 | 否 |
| `TWeakObjectPtr<T>` | 对象弱引用 | 否 | 否 |
| `TStrongObjectPtr<T>` | UObject 强引用 | 否 | 是 |
| `TSubclassOf<T>` | 受类型约束的类引用 | 否 | 作为可达对象的反射属性时可以 |
| `FSoftObjectPath` | 软对象路径 | 是 | 否 |

### TSoftClassPtr 与 TSoftObjectPtr 的区别

```cpp
// 引用一个资源对象，例如动画、模型、贴图
UPROPERTY(EditDefaultsOnly)
TSoftObjectPtr<UAnimMontage> AttackMontage;

// 引用一个类，例如怪物蓝图生成的类
UPROPERTY(EditDefaultsOnly)
TSoftClassPtr<ACharacter> MonsterClass;
```

如果需要动态生成怪物，通常使用：

```cpp
TSoftClassPtr<ACharacter>
```

如果需要动态加载动画、特效和模型，通常使用：

```cpp
TSoftObjectPtr<UAnimMontage>
TSoftObjectPtr<UNiagaraSystem>
TSoftObjectPtr<USkeletalMesh>
```

### TWeakObjectPtr 和 TSoftObjectPtr 的区别

这是一个高频面试题。

| 对比项 | TWeakObjectPtr | TSoftObjectPtr |
|---|---|---|
| 核心用途 | 观察运行时对象 | 引用可加载的资源 |
| 是否阻止 GC | 否 | 否 |
| 是否保留资源路径 | 否 | 是 |
| 对象回收后能否通过自身重新加载 | 否 | 可以，前提是资源仍然存在 |
| 常见用途 | 锁定目标、缓存 Actor | 动画、模型、特效、贴图 |

---

# 四、隐藏的资源硬引用问题（★★★★★）

商业项目中，很多内存问题来自开发人员没有意识到的硬引用。

## 4.1 DataTable 导致所有技能资源被加载

假设有一张技能配置表。

```cpp
USTRUCT(BlueprintType)
struct FSkillConfig : public FTableRowBase
{
    GENERATED_BODY()

    // 技能ID
    UPROPERTY(EditAnywhere)
    int32 SkillID;

    // 技能伤害
    UPROPERTY(EditAnywhere)
    float Damage;

    // 攻击动画，硬引用
    UPROPERTY(EditAnywhere)
    TObjectPtr<UAnimMontage> AttackMontage;

    // 攻击特效，硬引用
    UPROPERTY(EditAnywhere)
    TObjectPtr<UNiagaraSystem> AttackEffect;

    // 攻击音效，硬引用
    UPROPERTY(EditAnywhere)
    TObjectPtr<USoundBase> AttackSound;
};
```

假设表中有 3000 个技能。

当这张 DataTable 被加载时，表中各行的硬引用可能将大量动画、特效和音频一起带入内存。

即使当前角色只拥有 10 个技能，也可能承担其他角色的资源成本。

### 优化后的写法

```cpp
USTRUCT(BlueprintType)
struct FSkillConfig : public FTableRowBase
{
    GENERATED_BODY()

    // 技能ID
    UPROPERTY(EditAnywhere)
    int32 SkillID = 0;

    // 技能伤害
    UPROPERTY(EditAnywhere)
    float Damage = 0.0f;

    // 动画软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UAnimMontage> AttackMontage;

    // 特效软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UNiagaraSystem> AttackEffect;

    // 音效软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<USoundBase> AttackSound;
};
```

这样就实现了：

- 技能配置可以提前加载。
- 技能表现资源可以按需加载。
- 不同角色可以使用不同的加载策略。
- 角色离队后可以独立释放表现资源。

### 推荐的技能配置结构

```mermaid
flowchart TD
    A["全局技能配置表"] --> B["技能ID"]
    A --> C["伤害、冷却、消耗"]
    A --> D["GameplayTag"]
    A --> E["表现资源软引用"]
    E -.按需加载.-> F["动画 Montage"]
    E -.按需加载.-> G["Niagara 特效"]
    E -.按需加载.-> H["技能音频"]
    E -.按需加载.-> I["技能镜头资源"]
```

**数值配置和表现资源分离，是大型动作游戏非常重要的资源管理原则。**

如果配置表自身已经非常庞大，还需要按角色、玩法、关卡等维度拆表。

---

## 4.2 蓝图 Cast To 导致硬引用

假设在一个通用 UI 蓝图中使用：

```text
Cast To BP_PlayerCharacter_A
```

该蓝图通常会对目标具体蓝图类产生硬依赖。

如果目标角色蓝图还引用了模型、动画和技能资源，那么打开 UI 时就有可能间接加载大量角色资源。

### 优化方式

优先考虑：

- C++ 父类。
- Blueprint Interface（蓝图接口）。
- ActorComponent（组件）。
- 委托与事件。
- 独立的数据对象。
- MVVM 的 ViewModel。

例如：

```cpp
// 使用公共的C++父类
ACombatCharacter* Character =
    Cast<ACombatCharacter>(TargetActor);

if (Character)
{
    float HP = Character->GetCurrentHP();
}
```

这里需要区分两件事：

- `Cast<>` 本身的运行时类型判断开销。
- 蓝图中引用具体资源类形成的资源依赖。

很多时候，后者造成的资源问题更加严重。

---

## 4.3 CDO 导致资源常驻

你之前学习过 CDO（Class Default Object，类默认对象），它与资源管理有非常直接的关系。

例如：

```cpp
AMyCharacter::AMyCharacter()
{
    static ConstructorHelpers::FObjectFinder<
        USkeletalMesh> MeshAsset(
            TEXT("/Game/Characters/Hero/SK_Hero.SK_Hero")
        );

    if (MeshAsset.Succeeded())
    {
        GetMesh()->SetSkeletalMesh(MeshAsset.Object);
    }
}
```

构造函数在创建 CDO 时也会执行。

如果一个长期存在的类在构造函数或默认属性中直接引用大量资源，那么即使当前没有创建该角色实例，资源也可能已经被加载并长期持有。

### 优化方式

```cpp
UPROPERTY(EditDefaultsOnly)
TSoftObjectPtr<USkeletalMesh> CharacterMesh;
```

将资源加载时机交给角色资源管理模块。

### 高频面试题

**为什么没有 SpawnActor，角色模型和动画却已经加载了？**

可能的原因包括：

1. 角色蓝图类已经加载。
2. CDO 的默认属性持有资源。
3. 其他蓝图引用了该角色类。
4. DataTable 存在硬引用。
5. GameInstance 保存了资源引用。
6. AssetManager 正在持有该资源。
7. 编辑器已经打开或预览过相关资源。

---

## 4.4 GAS 中的资源硬引用

例如，一个技能类中存在：

```cpp
UCLASS()
class UGA_Attack : public UGameplayAbility
{
    GENERATED_BODY()

public:

    UPROPERTY(EditDefaultsOnly)
    TObjectPtr<UAnimMontage> AttackMontage;

    UPROPERTY(EditDefaultsOnly)
    TObjectPtr<UNiagaraSystem> HitEffect;
};
```

GAS 在授予技能时会使用 `FGameplayAbilitySpec`，其中的 `Ability` 字段保存技能 CDO。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/FGameplayAbilitySpec?utm_source=chatgpt.com)

因此，如果技能 CDO 硬引用了大量表现资源，就可能在技能激活之前加载这些资源。

```mermaid
flowchart TD
    A["ASC 能力系统组件"] --> B["GameplayAbilitySpec"]
    B --> C["GameplayAbility CDO"]
    C --> D["攻击动画"]
    C --> E["命中特效"]
    C --> F["技能音效"]
    C --> G["技能相关蓝图类"]
```

### 项目建议

技能逻辑和技能表现分离。

| 技能逻辑 | 技能表现 |
|---|---|
| 技能伤害 | 动画 Montage |
| 冷却时间 | Niagara 特效 |
| 消耗 | 音效 |
| GameplayTag | 镜头震动 |
| 激活条件 | 角色残影 |
| 网络预测规则 | 特殊材质 |

技能逻辑可以提前准备，技能表现根据角色阵容和战斗场景预加载。

对于能够随时释放的技能，应在进入战斗前保证必要资源已经就绪。

---

# 五、同步加载与异步加载（★★★★★）

## 5.1 同步加载（Synchronous Loading）

同步加载需要等待资源加载完成后，才能继续执行后续逻辑。

### 常用方法

```cpp
// 方法一
UAnimMontage* Montage =
    AttackMontage.LoadSynchronous();
```

```cpp
// 方法二
UAnimMontage* Montage = LoadObject<UAnimMontage>(
    nullptr,
    TEXT("/Game/Animation/AM_Attack.AM_Attack")
);
```

```cpp
// 方法三
FStreamableManager& Manager =
    UAssetManager::GetStreamableManager();

TSharedPtr<FStreamableHandle> Handle =
    Manager.RequestSyncLoad(
        AttackMontage.ToSoftObjectPath()
    );
```

### 为什么同步加载会卡顿？

假设游戏目标帧率为 60 FPS。

每帧的时间预算：

\[
T=\frac{1000}{60}\approx16.67ms
\]

如果当前帧发生以下工作：

| 工作 | 示例耗时 |
|---|---:|
| 游戏逻辑 | 5 ms |
| 动画更新 | 3 ms |
| 物理计算 | 2 ms |
| 同步加载技能资源 | 80 ms |
| 合计 | 90 ms |

假设这些工作在同一条关键执行路径上，那么这帧将持续约 90 ms。

玩家会明显感受到卡顿。

### 同步加载适用场景

- 加载界面。
- 游戏启动初始化阶段。
- 必须立即获得且成本已经验证很小的资源。
- 编辑器工具。
- 可接受阻塞的流程。

### 不建议使用的场景

- 技能释放。
- Tick。
- 攻击命中。
- 角色切换瞬间。
- 怪物生成瞬间。
- 高频 UI 刷新。

---

## 5.2 异步加载（Asynchronous Loading）

异步加载可以将资源请求提交给加载系统，游戏线程继续执行其他逻辑。

资源加载完成后，再通过回调进行处理。

```mermaid
sequenceDiagram
    participant GT as Game Thread 游戏线程
    participant SM as StreamableManager
    participant AL as 异步加载系统
    participant IO as IO 读取
    GT->>SM: 请求加载动画
    SM->>AL: 提交资源请求
    AL->>IO: 请求读取数据
    Note over GT: 继续执行游戏逻辑
    IO-->>AL: 返回资源数据
    AL->>AL: 反序列化与对象初始化
    AL-->>SM: 加载完成
    SM-->>GT: 执行完成回调
    GT->>GT: 使用动画资源
```

---

## 5.3 异步加载 C++ 示例

下面以角色攻击动画为例。

建议在进入战斗前调用预加载函数。

### 头文件

```cpp
// 动画软引用
UPROPERTY(EditDefaultsOnly)
TSoftObjectPtr<UAnimMontage> AttackMontage;

// 加载完成后，由角色持有资源
UPROPERTY(Transient)
TObjectPtr<UAnimMontage> LoadedMontage;

// 异步加载句柄
TSharedPtr<FStreamableHandle> LoadHandle;

// 资源加载请求版本
uint64 LoadVersion = 0;

// 预加载资源
void PreloadAttackMontage();

// 释放资源
void ReleaseAttackMontage();
```

### 加载实现

```cpp
#include "Engine/AssetManager.h"
#include "Engine/StreamableManager.h"

void ACombatCharacter::PreloadAttackMontage()
{
    // 没有配置动画资源
    if (AttackMontage.IsNull())
    {
        return;
    }

    // 已经持有正确的动画
    if (LoadedMontage &&
        LoadedMontage == AttackMontage.Get())
    {
        return;
    }

    // 取消之前的请求，清理旧资源
    ReleaseAttackMontage();

    const uint64 Version = LoadVersion;

    // 如果资源已经被其他系统加载
    if (UAnimMontage* Existing = AttackMontage.Get())
    {
        LoadedMontage = Existing;
        return;
    }

    FStreamableManager& Manager =
        UAssetManager::GetStreamableManager();

    // 发起异步加载
    LoadHandle = Manager.RequestAsyncLoad(
        AttackMontage.ToSoftObjectPath(),

        FStreamableDelegate::CreateWeakLambda(
            this,
            [this, Version]()
            {
                // 请求已经失效
                if (Version != LoadVersion)
                {
                    return;
                }

                // 保存强引用，防止资源被GC
                LoadedMontage = AttackMontage.Get();

                if (!LoadedMontage)
                {
                    UE_LOG(
                        LogTemp,
                        Error,
                        TEXT("攻击动画加载失败")
                    );
                }

                // 已经由LoadedMontage持有
                LoadHandle.Reset();
            }
        )
    );
}
```

### 释放资源

```cpp
void ACombatCharacter::ReleaseAttackMontage()
{
    // 使之前的回调失效
    ++LoadVersion;

    if (LoadHandle.IsValid())
    {
        // 取消旧请求
        LoadHandle->CancelHandle();

        LoadHandle.Reset();
    }

    // 清除角色对动画的强引用
    LoadedMontage = nullptr;
}
```

### 释放技能时

```cpp
void ACombatCharacter::Attack()
{
    if (LoadedMontage)
    {
        PlayAnimMontage(LoadedMontage);
    }
    else
    {
        // 资源未就绪
        // 记录异常或使用预先准备的降级表现
        UE_LOG(
            LogTemp,
            Warning,
            TEXT("攻击动画尚未准备完成")
        );
    }
}
```

实际项目还需要在 `EndPlay()`、角色切换、资源配置变化时处理旧请求。

这里使用 `CreateWeakLambda` 避免回调访问已经失效的 UObject，通过请求版本避免过期结果覆盖新的加载请求。

---

# 六、异步加载底层原理（★★★★★）

## 6.1 主要源码位置

不同 UE5 小版本的目录和具体函数可能存在变化，重点关注以下文件。

| 源码文件 | 作用 |
|---|---|
| `AssetManager.h/.cpp` | 上层资源管理 |
| `StreamableManager.h/.cpp` | 资源加载请求管理 |
| `AsyncLoading2.cpp` | 异步包加载核心实现 |
| `UObjectGlobals.cpp` | UObject 和 Package 加载入口 |
| `IoDispatcher.cpp` | 底层 IO 请求调度 |
| `GarbageCollection.cpp` | UObject 垃圾回收 |
| `SoftObjectPath.cpp` | 软引用路径解析 |

## 6.2 简化的源码调用过程

以常见 UE5 Cook 后的运行环境为例，以下是逻辑调用关系，省略了缓存命中、请求合并以及不同加载后端的分支。

```mermaid
flowchart TD
    A["RequestAsyncLoad"] --> B{"目标对象已加载？"}
    B -->|是| C["安排完成回调"]
    B -->|否| D["创建或复用加载请求"]
    D --> E["LoadPackageAsync"]
    E --> F["FAsyncLoadingThread2"]
    F --> G["FAsyncPackage2"]
    G --> H["解析包依赖"]
    H --> I["IO 读取与解压"]
    I --> J["创建 UObject"]
    J --> K["Serialize 反序列化"]
    K --> L["PostLoad 后处理"]
    L --> M["完成资源请求"]
    M --> C
```

### 第一阶段：资源路径解析

例如：

```cpp
/Game/Characters/Hero/AM_Attack.AM_Attack
```

引擎需要找到资源对应的 Package（资源包）。

同时检查：

- 资源是否已经加载。
- 是否已有相同资源的加载请求。
- 是否存在其他依赖资源。
- 对应的资源包是否可用。

### 第二阶段：IO 读取

通过底层 IO 系统读取资源数据。

常见工作包括：

- IO 请求排队。
- 请求优先级调度。
- 磁盘读取。
- 数据解压。
- 读取依赖包。

### 第三阶段：创建 UObject

磁盘中的资产数据需要被实例化为对应的 UObject 对象。

例如：

```cpp
UTexture2D
USkeletalMesh
UAnimMontage
UMaterial
UNiagaraSystem
```

这个阶段涉及内存分配、对象初始化等操作。

### 第四阶段：Serialize（序列化与反序列化）

将磁盘中的数据恢复为内存中的对象属性。

例如：

- 动画数据。
- 材质参数。
- 模型顶点信息。
- 对其他 UObject 的引用。
- 资源内部配置信息。

### 第五阶段：PostLoad（加载后处理）

资源完成基本反序列化以后，还需要进行后续初始化工作。

例如：

- 修复对象之间的依赖。
- 初始化运行时数据。
- 创建部分渲染资源。
- 执行资源自身的加载后处理逻辑。

具体工作在哪个线程执行，取决于资源类型、线程安全能力和引擎版本。

### 第六阶段：完成回调

通知业务逻辑资源已经加载完成。

之后业务层还可能执行：

```cpp
SpawnActor()
SetSkeletalMesh()
SetAnimInstanceClass()
Activate()
```

这些操作同样可能产生明显开销。

---

## 6.3 为什么使用了异步加载，游戏仍然会卡顿？

**这是中高级 UE 客户端面试中非常重要的问题。**

异步加载只能分摊和并行执行部分加载工作。

| 卡顿原因 | 具体表现 |
|---|---|
| IO 带宽不足 | 大量资源同时读取 |
| 解压成本过高 | CPU 工作线程繁忙 |
| 资源依赖过多 | 一个请求引入大量关联资源 |
| PostLoad 开销 | 游戏线程执行部分初始化 |
| 同步等待 | 业务代码等待异步结果 |
| 大量 SpawnActor | 集中创建大量 Actor |
| 组件注册 | 创建物理、渲染和场景状态 |
| GPU 资源上传 | 模型和纹理数据上传 |
| PSO 创建 | 首次使用材质或特效卡顿 |
| GC | 大量临时资源引起垃圾回收 |
| 回调集中执行 | 大量加载完成逻辑挤在同一帧 |

UE 的 Streaming Settings 中也提供了异步加载时间预算、Actor 初始化和组件注册等相关设置。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/streaming-settings-of-the-unreal-engine-project-settings?lang=en-US\&utm_source=chatgpt.com)

### 优化思路

将资源加载拆分成多个阶段。

| 阶段 | 工作 |
|---|---|
| 第一阶段 | 异步读取资源 |
| 第二阶段 | 完成资源初始化 |
| 第三阶段 | 分帧创建角色 |
| 第四阶段 | 分帧注册组件 |
| 第五阶段 | 准备渲染状态和 PSO |
| 第六阶段 | 激活角色进入战斗 |

例如，一次需要生成 100 个怪物。

假设每个怪物创建需要 0.5 ms。

一次全部创建：

\[
100\times0.5=50ms
\]

如果每帧只创建 5 个：

\[
5\times0.5=2.5ms
\]

将创建开销分摊到 20 帧。

实际项目更推荐使用**每帧时间预算**，因为不同怪物的初始化成本并不相同。

---

# 七、FStreamableHandle 加载句柄详解（★★★★★）

`FStreamableHandle` 是资源加载请求的重要管理对象。

```cpp
TSharedPtr<FStreamableHandle> LoadHandle;
```

它有以下几个主要作用：

- 查询资源加载进度。
- 判断资源是否加载完成。
- 持有已经加载的资源。
- 取消加载请求。
- 释放资源持有关系。

## 7.1 常用 API

| API | 作用 |
|---|---|
| `HasLoadCompleted()` | 判断请求是否已经完成 |
| `GetProgress()` | 获取加载进度 |
| `GetLoadedAsset()` | 获取加载的资源 |
| `GetLoadedAssets()` | 获取批量加载的资源 |
| `CancelHandle()` | 取消该请求 |
| `ReleaseHandle()` | 释放该句柄的资源持有关系 |
| `IsActive()` | 判断句柄是否处于活动状态 |
| `WaitUntilComplete()` | 阻塞等待加载完成 |

### 获取进度

```cpp
if (LoadHandle.IsValid())
{
    float Progress = LoadHandle->GetProgress();

    UE_LOG(
        LogTemp,
        Log,
        TEXT("资源加载进度: %.2f%%"),
        Progress * 100.0f
    );
}
```

注意，加载进度不一定等于真实的剩余等待时间。

---

## 7.2 CancelHandle 和 ReleaseHandle 有什么区别？

| 对比项 | CancelHandle | ReleaseHandle |
|---|---|---|
| 主要目的 | 取消请求 | 放弃资源持有权 |
| 加载过程中调用 | 立即取消该句柄的请求关系 | 延迟到完成回调后释放 |
| 完成回调 | 阻止尚未执行的完成回调 | 可以正常执行 |
| 底层 IO | 不保证停止全部底层读取 | 不主动取消加载 |
| 常见用途 | 角色切换、UI 关闭 | 资源不再使用 |

同一个资源可能存在多个加载请求，所以取消其中一个句柄并不意味着底层读取一定停止。活动句柄能够维持资源在内存中的存活。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/FStreamableHandle?application_version=5.5\&utm_source=chatgpt.com)

---

## 7.3 不保存 Handle 会发生什么？

```cpp
void LoadResource()
{
    UAssetManager::GetStreamableManager()
        .RequestAsyncLoad(
            AssetPath,
            CompleteDelegate
        );
}
```

默认情况下，即使没有将返回值保存为成员变量，请求仍然可以继续执行。

但加载完成并执行回调后，如果没有其他强引用或活动句柄持有资源，资源就可能在之后的 GC 中被回收。

### 常见错误

```cpp
// 只有软引用
TSoftObjectPtr<UAnimMontage> Montage;
```

加载完成后没有保存其他强引用，过了一段时间：

```cpp
Montage.Get(); // 可能重新变成 nullptr
```

### 正确的持有方式

方式一，保存活动句柄。

```cpp
TSharedPtr<FStreamableHandle> ResourceHandle;
```

方式二，使用可被 GC 追踪的强引用。

```cpp
UPROPERTY(Transient)
TObjectPtr<UAnimMontage> LoadedMontage;
```

方式三，交给 AssetManager 的主资源加载机制管理。

还可以通过 `bManageActiveHandle` 让 StreamableManager 管理活动句柄，但需要明确后续释放路径。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/asynchronous-asset-loading-in-unreal-engine?utm_source=chatgpt.com)

---

# 八、AssetManager 资源管理器（★★★★★）

当项目拥有大量角色、武器、道具、技能和关卡时，如果所有资源都由各个业务模块自行管理，很容易出现：

- 重复发起加载请求。
- 生命周期混乱。
- 资源无法释放。
- 不知道资源被谁持有。
- 分包规则难以维护。
- 内存预算难以控制。

UE5 提供了 `UAssetManager` 来统一管理资源。

## 8.1 Primary Asset 与 Secondary Asset

### Primary Asset（主资源）

具有主资源 ID，可以由 AssetManager 独立识别、加载和卸载的资源。

例如项目中定义的：

- 角色数据资产。
- 武器数据资产。
- 技能数据资产。
- 怪物数据资产。
- 关卡。
- 道具配置资产。

### Secondary Asset（次级资源）

由主资源或其他资源关联、加载的资源。

例如：

- 模型。
- 材质。
- 动画。
- 贴图。
- 音效。
- Niagara 特效。

主资源和次级资源主要体现资源管理方式，同一种资源类型也可以根据项目设计成为主资源。

---

## 8.2 FPrimaryAssetId

一个主资源 ID 通常由两个部分组成。

```cpp
FPrimaryAssetId(
    PrimaryAssetType,
    PrimaryAssetName
);
```

例如：

```cpp
FPrimaryAssetId HeroId(
    FPrimaryAssetType(TEXT("Hero")),
    FName(TEXT("DA_Hero_1001"))
);
```

对应的字符串形式：

```text
Hero:DA_Hero_1001
```

| 部分 | 含义 |
|---|---|
| Hero | 资源类型 |
| DA_Hero_1001 | 资源名称 |

与直接在业务中到处使用资源路径相比，统一 ID 更方便管理、查询和建立加载策略。

---

## 8.3 使用 UPrimaryDataAsset 管理角色资源

以一个动作游戏角色为例。

```cpp
UCLASS(BlueprintType)
class UHeroDataAsset : public UPrimaryDataAsset
{
    GENERATED_BODY()

public:

    // 角色ID
    UPROPERTY(EditDefaultsOnly)
    int32 HeroID = 0;

    // 角色名称
    UPROPERTY(EditDefaultsOnly)
    FText HeroName;

    // 角色头像
    UPROPERTY(EditDefaultsOnly,
        meta = (AssetBundles = "UI"))
    TSoftObjectPtr<UTexture2D> Icon;

    // 角色模型
    UPROPERTY(EditDefaultsOnly,
        meta = (AssetBundles = "Base"))
    TSoftObjectPtr<USkeletalMesh> CharacterMesh;

    // 基础动画蓝图
    UPROPERTY(EditDefaultsOnly,
        meta = (AssetBundles = "Base"))
    TSoftClassPtr<UAnimInstance> AnimClass;

    // 普通攻击动画
    UPROPERTY(EditDefaultsOnly,
        meta = (AssetBundles = "Combat"))
    TArray<TSoftObjectPtr<UAnimMontage>> AttackMontages;

    // 技能特效
    UPROPERTY(EditDefaultsOnly,
        meta = (AssetBundles = "Combat"))
    TArray<TSoftObjectPtr<UNiagaraSystem>> SkillEffects;

    // 大招动画
    UPROPERTY(EditDefaultsOnly,
        meta = (AssetBundles = "Ultimate"))
    TSoftObjectPtr<UAnimMontage> UltimateMontage;

    // 自定义主资源ID
    virtual FPrimaryAssetId GetPrimaryAssetId()
        const override
    {
        return FPrimaryAssetId(
            FPrimaryAssetType(TEXT("Hero")),
            GetFName()
        );
    }
};
```

然后在编辑器中配置：

`Project Settings → Game → Asset Manager → Primary Asset Types to Scan`

主要配置：

- Primary Asset Type。
- Asset Base Class。
- Directories。
- Cook Rule。
- Chunk ID 等规则。

确保配置中的资源类型与 `GetPrimaryAssetId()` 返回的类型一致。

`UPrimaryDataAsset` 自带主资源 ID 和 Asset Bundle 支持，可以通过 AssetManager 管理。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/data-assets-in-unreal-engine?utm_source=chatgpt.com)

---

# 九、Asset Bundle 资源分组管理（★★★★★）

这是大型项目中非常实用的资源管理方式。

同一个角色在不同场景中需要的资源并不相同。

```mermaid
flowchart TD
    A["DA_Hero_1001<br/>角色主资源"] --> B["UI 资源组"]
    A --> C["Base 基础资源组"]
    A --> D["Combat 战斗资源组"]
    A --> E["Ultimate 大招资源组"]
    A --> F["Story 剧情资源组"]
    B --> B1["头像、立绘"]
    C --> C1["模型、基础动画"]
    D --> D1["普攻、闪避、技能特效"]
    E --> E1["大招动画、镜头、特效"]
    F --> F1["表情、剧情语音"]
```

## 9.1 不同场景加载不同资源

| 场景 | UI | Base | Combat | Ultimate | Story |
|---|---|---|---|---|---|
| 角色列表 | √ | | | | |
| 角色展示界面 | √ | √ | | | |
| 战斗准备 | √ | √ | √ | 视情况 | |
| 正式战斗 | √ | √ | √ | √ | |
| 剧情演出 | | √ | | | √ |

假设角色完整资源需要 300 MB，但头像只需要 1 MB。

打开角色列表时，只加载 UI 组，就可以避免为了展示角色头像而加载完整角色。

---

## 9.2 加载指定资源组

```cpp
UAssetManager& Manager = UAssetManager::Get();

FPrimaryAssetId HeroId(
    FPrimaryAssetType(TEXT("Hero")),
    FName(TEXT("DA_Hero_1001"))
);

// 指定需要加载的资源组
TArray<FName> Bundles;

Bundles.Add(TEXT("Base"));
Bundles.Add(TEXT("Combat"));

// 异步加载主资源和对应资源组
Manager.LoadPrimaryAsset(
    HeroId,
    Bundles,
    FStreamableDelegate::CreateUObject(
        this,
        &UMyResourceManager::OnHeroLoaded
    )
);
```

加载完成后：

```cpp
void UMyResourceManager::OnHeroLoaded()
{
    UAssetManager& Manager = UAssetManager::Get();

    UHeroDataAsset* HeroData =
        Manager.GetPrimaryAssetObject<UHeroDataAsset>(
            CurrentHeroId
        );

    if (HeroData)
    {
        USkeletalMesh* Mesh =
            HeroData->CharacterMesh.Get();

        // 使用已经加载的模型
    }
}
```

示例假设 `CurrentHeroId` 在本次请求期间保持不变。商业项目中建议将 ID 和请求版本一起绑定到回调，防止快速切换角色时使用错误的数据。

---

## 9.3 动态增加和移除资源组

例如角色进入战斗后增加大招资源组：

```cpp
TArray<FPrimaryAssetId> AssetIds;
AssetIds.Add(HeroId);

TArray<FName> AddBundles;
AddBundles.Add(TEXT("Ultimate"));

TArray<FName> RemoveBundles;

UAssetManager::Get()
    .ChangeBundleStateForPrimaryAssets(
        AssetIds,
        AddBundles,
        RemoveBundles,
        false,
        FStreamableDelegate()
    );
```

退出战斗时可以移除 `Combat` 和 `Ultimate` 资源组，保留 `Base` 和 `UI`。

`ChangeBundleStateForPrimaryAssets()` 可以改变已经加载的主资源所关联的资源组状态。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UAssetManager/ChangeBundleStateForPrimaryAsset-?utm_source=chatgpt.com)

## 9.4 卸载角色资源

```cpp
UAssetManager::Get().UnloadPrimaryAsset(HeroId);
```

注意以下两个区别。

| 加载方式 | 资源持有策略 |
|---|---|
| `RequestAsyncLoad()` | 通常由活动 Handle 或业务强引用管理 |
| `LoadPrimaryAsset()` | AssetManager 管理主资源的加载状态，直到显式卸载 |

调用 `UnloadPrimaryAsset()` 后，如果还有其他对象持有资源，资源仍然可以继续存在。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/asset-management-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

另外，多个业务模块同时使用同一个主资源时，建议由项目资源管理层统一合并需求，避免某个 UI 关闭时误卸载战斗系统仍然需要的资源。

---

# 十、Asset Registry 资源注册表（★★★★）

## 10.1 Asset Registry 有什么用？

假设游戏中有 1000 个角色数据资产。

你需要查询：

- 有哪些角色。
- 角色资源路径。
- 角色类型。
- 角色所属阵营。
- 角色稀有度。
- 资源依赖信息。

如果为了获得这些信息而加载全部角色资产，成本非常高。

Asset Registry 可以通过资源元数据进行查询，避免为了查询信息而加载完整 UObject。

## 10.2 FAssetData

`FAssetData` 可以理解为资源的描述信息。

常见内容包括：

| 字段 | 含义 |
|---|---|
| AssetName | 资源名称 |
| AssetClassPath | 资源类型路径 |
| PackageName | 资源包名称 |
| PackagePath | 资源包目录 |
| TagsAndValues | 可查询的资源标签及属性 |
| ChunkIDs | 所属资源分包信息 |

### 查询指定目录下的资源

```cpp
#include "AssetRegistry/AssetRegistryModule.h"

FAssetRegistryModule& Module =
    FModuleManager::LoadModuleChecked<
        FAssetRegistryModule
    >("AssetRegistry");

IAssetRegistry& Registry = Module.Get();

TArray<FAssetData> Assets;

// 查询指定目录
Registry.GetAssetsByPath(
    FName(TEXT("/Game/Characters")),
    Assets,
    true
);

for (const FAssetData& Asset : Assets)
{
    UE_LOG(
        LogTemp,
        Log,
        TEXT("资源名称: %s"),
        *Asset.AssetName.ToString()
    );
}
```

这里仅查询资源信息。

但是如果调用：

```cpp
UObject* Object = Asset.GetAsset();
```

当资源尚未加载时，就可能触发实际加载。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/FAssetData/GetAsset?utm_source=chatgpt.com)

### Asset Registry 和 AssetManager 的区别

| 对比项 | Asset Registry | AssetManager |
|---|---|---|
| 核心职责 | 查找资源信息 | 管理资源生命周期 |
| 元数据查询 | 支持 | 可以借助注册表 |
| 异步加载管理 | 不负责 | 支持 |
| 资源分组 | 不负责加载策略 | 支持 Asset Bundle |
| 分包管理 | 提供相关信息 | 支持资源规则 |
| 典型用途 | 查找有哪些资源 | 决定加载哪些资源 |

可以简单记忆为：

**Asset Registry 负责查找，AssetManager 负责管理，StreamableManager 负责具体加载。**

---

# 十一、资源预加载策略（★★★★★）

对于动作游戏来说，预加载是解决战斗卡顿最重要的手段之一。

## 11.1 为什么需要预加载？

假设玩家释放技能时：

| 操作 | 示例耗时 |
|---|---:|
| 加载动画 | 30 ms |
| 加载特效 | 40 ms |
| 加载音效 | 10 ms |
| 初始化特效组件 | 5 ms |
| 创建 PSO | 20 ms |

如果这些成本全部集中在技能触发之后，玩家会明显感觉技能响应迟缓。

即使使用异步加载，也可能出现：

- 技能已经造成伤害，动画还没播放。
- 动画已经播放，特效还没出现。
- 攻击已经结束，音效才加载完成。
- 本地预测技能表现延迟。

因此，核心战斗资源必须提前准备。

---

## 11.2 按生命周期进行资源分层

这是我比较推荐的商业项目资源管理方案。

| 资源层级 | 资源内容 | 加载时机 | 释放时机 |
|---|---|---|---|
| 全局常驻 | 基础配置、通用 UI、公共材质 | 游戏启动 | 游戏退出 |
| 登录阶段 | 登录背景、登录音乐 | 进入登录界面 | 登录结束 |
| 大厅资源 | 大厅角色、场景、界面 | 进入大厅 | 离开大厅 |
| 世界资源 | 地形、建筑、植被 | 接近对应区域 | 离开区域 |
| 队伍资源 | 当前队伍角色 | 组队或进入关卡 | 角色离队 |
| 战斗资源 | 普攻、闪避、技能、受击 | 战斗前 | 战斗结束后按需释放 |
| Boss 资源 | Boss 模型、动画、技能 | 接近 Boss 区域 | Boss 战结束 |
| 临时资源 | 剧情、特殊演出、过场 | 演出前 | 演出结束 |
| 缓存资源 | 最近使用的角色和界面 | 使用后保留 | 超时或预算不足 |

---

## 11.3 类鸣潮三角色切换如何管理资源？

假设当前队伍有三个角色。

- 角色 A，当前操作角色。
- 角色 B，后台角色。
- 角色 C，后台角色。

玩家可以随时切换角色。

### 不推荐的方案

玩家按下切换键后才开始加载角色 B。

这会产生明显的切换延迟。

### 推荐的方案

进入游戏或队伍变化时，提前准备三名角色的必要战斗资源。

| 资源 | 当前角色 A | 后台角色 B | 后台角色 C |
|---|---|---|---|
| 基础模型 | 已加载 | 已加载 | 已加载 |
| 基础动画 | 已加载 | 已加载 | 已加载 |
| 普攻动画 | 已加载 | 已加载 | 已加载 |
| 闪避动画 | 已加载 | 已加载 | 已加载 |
| 切人动画 | 已加载 | 已加载 | 已加载 |
| 核心技能 | 已加载 | 已加载 | 已加载 |
| 高分辨率纹理 | 优先保证 | 按需求流送 | 按需求流送 |
| 剧情表情 | 按需 | 按需 | 按需 |
| 特殊演出 | 按需 | 按需 | 按需 |

角色切换时，尽量只进行：

- 切换控制权。
- 激活角色逻辑。
- 更新角色位置。
- 更新动画状态。
- 切换相机。
- 更新 UI。
- 激活已经准备好的特效。

避免在切换瞬间进行大量 IO 和对象创建。

---

## 11.4 Boss 战资源预加载

玩家在开放世界中接近 Boss 时，可以按照距离进行分阶段加载。

以下距离仅作为项目设计示例。

```mermaid
flowchart TD
    A["距离 Boss 300m"] --> B["加载基础配置和依赖信息"]
    B --> C["距离 Boss 200m"]
    C --> D["加载模型、材质、基础动画"]
    D --> E["距离 Boss 100m"]
    E --> F["加载战斗技能、音频、特效"]
    F --> G["距离 Boss 50m"]
    G --> H["创建必要组件与渲染预热"]
    H --> I["进入战斗"]
    I --> J["资源就绪，激活战斗"]
```

### 如何确定预加载距离？

可以通过玩家最大移动速度和资源加载耗时估算。

\[
D_{\text{预加载}}
\geq V_{\max}\times T_{\text{准备}}+D_{\text{安全余量}}
\]

假设：

- 玩家最大移动速度为 30 m/s。
- 资源准备耗时为 3 秒。
- 安全余量为 30 米。

那么：

\[
D=30\times3+30=120m
\]

至少应该在玩家距离 Boss 120 米左右开始准备。

实际项目建议使用低端目标设备的 P95 或 P99 准备耗时，并考虑滑翔、传送、载具和网络提前通知等情况。

---

## 11.5 防止资源频繁加载与卸载

假设：

```text
进入100米加载
离开100米卸载
```

玩家在 100 米附近来回移动，就会不断触发加载和卸载。

### 优化方案：迟滞机制（Hysteresis）

设置不同的加载距离和卸载距离。

| 条件 | 行为 |
|---|---|
| 距离小于 100 米 | 开始加载 |
| 距离处于 100～150 米 | 保持当前状态 |
| 距离大于 150 米 | 允许卸载 |
| 离开超过一定时间 | 实际释放 |

还可以结合延迟释放：

```cpp
// 示例伪代码
if (Distance < LoadDistance)
{
    RequestLoad();
}
else if (Distance > UnloadDistance)
{
    RequestDelayedUnload();
}
```

加载距离和卸载距离之间留出缓冲区，可以显著减少资源反复加载。

---

# 十二、资源缓存与引用计数（★★★★★）

## 12.1 为什么需要资源缓存？

假设玩家：

1. 打开背包。
2. 关闭背包。
3. 两秒后重新打开背包。
4. 再次关闭背包。

如果每次关闭都立即释放资源，再次打开又重新加载，会造成不必要的 IO 和初始化开销。

因此，常见做法是保留一段时间。

---

## 12.2 项目层资源引用计数

假设有一个通用命中特效。

```mermaid
flowchart TD
    A["角色 A"] --> D["通用命中特效"]
    B["角色 B"] --> D
    C["怪物 C"] --> D
    D --> E["业务引用计数 = 3"]
```

三个对象共同使用该特效。

| 操作 | 使用计数 |
|---|---:|
| 角色 A 申请 | 1 |
| 角色 B 申请 | 2 |
| 怪物 C 申请 | 3 |
| 角色 A 释放 | 2 |
| 角色 B 释放 | 1 |
| 怪物 C 释放 | 0 |

当使用计数为 0 时，资源进入可淘汰状态。

这里需要特别区分：

**业务资源引用计数和 UE UObject GC 是两个不同层面的机制。**

- 业务计数负责判断是否还有系统需要该资源。
- UE GC 负责判断 UObject 是否仍然可达。
- StreamableHandle 或 GC 强引用负责实际维持资源存活。

UE 的 UObject 垃圾回收主要基于可达性分析。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-object-handling-in-unreal-engine?utm_source=chatgpt.com)

---

## 12.3 资源缓存结构设计

```cpp
enum class EResourceState : uint8
{
    Unloaded,  // 未加载
    Loading,   // 加载中
    Loaded,    // 已加载
    Failed,    // 加载失败
    Cached     // 无业务使用，保留在缓存中
};

struct FResourceEntry
{
    // 资源路径
    FSoftObjectPath AssetPath;

    // 业务引用计数
    int32 RefCount = 0;

    // 最后一次使用时间
    double LastAccessTime = 0.0;

    // 资源加载状态
    EResourceState State = EResourceState::Unloaded;

    // 估算的资源内存大小
    int64 EstimatedMemory = 0;

    // 通过活动句柄持有资源
    TSharedPtr<FStreamableHandle> Handle;
};
```

资源管理器：

```cpp
TMap<FSoftObjectPath, FResourceEntry> ResourceMap;
```

获取资源时：

```cpp
// 简化伪代码
void AcquireResource(const FSoftObjectPath& Path)
{
    FResourceEntry& Entry = ResourceMap.FindOrAdd(Path);

    Entry.AssetPath = Path;
    Entry.RefCount++;

    Entry.LastAccessTime = FPlatformTime::Seconds();

    if (Entry.State == EResourceState::Cached)
    {
        // 缓存命中
        Entry.State = EResourceState::Loaded;
        return;
    }

    if (Entry.State == EResourceState::Unloaded ||
        Entry.State == EResourceState::Failed)
    {
        // 发起实际加载
        StartAsyncLoad(Entry);
    }

    // 如果已经在加载中，复用当前请求
}
```

释放资源时：

```cpp
// 简化伪代码
void ReleaseResource(const FSoftObjectPath& Path)
{
    FResourceEntry* Entry = ResourceMap.Find(Path);

    if (!Entry || Entry->RefCount <= 0)
    {
        return;
    }

    Entry->RefCount--;

    if (Entry->RefCount == 0 &&
        Entry->State == EResourceState::Loaded)
    {
        // 暂时进入缓存
        Entry->State = EResourceState::Cached;

        Entry->LastAccessTime =
            FPlatformTime::Seconds();
    }
}
```

完整项目还需要处理加载期间引用计数归零、重复回调、请求失败、取消、线程同步以及等待者通知等情况。

---

# 十三、LRU 资源淘汰算法（★★★★★）

LRU 全称为 Least Recently Used，最近最少使用算法。

其核心思想是：

> 最近使用过的资源，接下来可能再次使用。长时间没有使用的资源，可以优先淘汰。

## 13.1 示例

假设资源缓存只能保存 3 个资源。

依次访问 A、B、C、A、D。

| 操作 | 缓存内容，从最旧到最新 | 淘汰资源 |
|---|---|---|
| 加载 A | A | 无 |
| 加载 B | A、B | 无 |
| 加载 C | A、B、C | 无 |
| 再次使用 A | B、C、A | 无 |
| 加载 D | C、A、D | B |

B 最久没有被访问，所以优先淘汰 B。

## 13.2 底层数据结构

LRU 通常使用：

- HashMap（哈希表）。
- Double Linked List（双向链表）。

| 操作 | 平均时间复杂度 |
|---|---|
| 查找资源 | O(1) |
| 更新访问顺序 | O(1) |
| 插入资源 | O(1) |
| 淘汰最旧资源 | O(1) |

## 13.3 游戏项目如何改进 LRU？

单纯按照时间淘汰资源存在局限。

例如：

| 资源 | 内存 | 重新加载成本 |
|---|---:|---|
| UI 图标 | 100 KB | 很低 |
| 角色模型 | 80 MB | 高 |
| Boss 特效 | 100 MB | 高 |
| 普通音效 | 1 MB | 较低 |

商业项目中通常综合考虑：

- 最近访问时间。
- 资源占用大小。
- 重新加载成本。
- 资源使用频率。
- 当前游戏阶段。
- 是否存在业务引用。
- 当前内存压力。
- 资源优先级。

例如：

```cpp
// 简化的示例淘汰策略
if (Entry.RefCount == 0 &&
    Entry.State == EResourceState::Cached &&
    IdleTime > CacheTimeout)
{
    if (Entry.Handle.IsValid())
    {
        Entry.Handle->ReleaseHandle();
        Entry.Handle.Reset();
    }

    Entry.State = EResourceState::Unloaded;
}
```

只有没有业务使用的资源才允许进入淘汰候选集合。

---

# 十四、资源卸载与 GC 垃圾回收（★★★★★）

## 14.1 UE5 如何判断资源是否应该释放？

UE 的 GC 会从根集合出发，查找所有仍然可达的 UObject。

```mermaid
flowchart TD
    A["Root Set 根集合"] --> B["GameInstance"]
    A --> C["World"]
    B --> D["资源管理子系统"]
    D --> E["角色数据资产"]
    E --> F["角色模型"]
    F --> G["材质和贴图"]
    C --> H["Character"]
    H --> I["SkeletalMeshComponent"]
    I --> F
    J["已失去所有可达引用的资源"] --> K["等待 GC 回收"]
```

假设销毁了 Character，但 GameInstance 中的资源管理器仍然持有角色模型。

那么模型还存在一条可达引用链，因此不会被 GC 回收。

---

## 14.2 常见的资源释放误区

### 误区一：Destroy Actor 就会释放所有资源

```cpp
Character->Destroy();
```

这只会启动 Actor 的销毁流程。

模型、材质、动画、特效等资源是否释放，取决于是否还有其他引用。

### 误区二：软引用 Reset 就能卸载资源

```cpp
SoftMesh.Reset();
```

这只是清空软引用路径。

软引用本身不会阻止 GC，因此清空软引用也不会强制释放资源。

### 误区三：ReleaseHandle 会立即释放内存

```cpp
Handle->ReleaseHandle();
```

这会解除该句柄的持有关系。

资源还需要满足：

1. 没有其他有效强引用。
2. 没有其他活动句柄持有。
3. GC 判定对象不可达。
4. 完成对象销毁和底层资源释放流程。

### 误区四：内存没有下降就是内存泄漏

即使 UObject 已被销毁，进程内存也可能不会立即下降。

原因包括：

- 内存分配器保留空闲内存。
- 内存池缓存。
- 纹理流送池。
- GPU 资源延迟销毁。
- 其他资源仍然共享底层数据。
- 内存碎片。

因此，排查时需要同时观察对象数量、实际存活分配、资源引用链以及 CPU/GPU 内存统计。

---

## 14.3 哪些地方容易导致资源无法释放？

| 原因 | 典型场景 |
|---|---|
| GameInstance 强引用 | 全局保存角色资源 |
| Subsystem 缓存 | 缓存未清理 |
| CDO 默认属性 | 蓝图默认引用大量资源 |
| DataTable 硬引用 | 配置表一直常驻 |
| StreamableHandle | 活动句柄未释放 |
| AssetManager | 主资源没有卸载 |
| AddToRoot | 手动加入根集合后未移除 |
| 对象池 | 隐藏 Actor 仍然持有模型 |
| UI 缓存 | Widget 被长期保存 |
| 动画实例 | 仍然引用动画资源 |
| 材质实例 | 动态材质引用纹理 |
| 异步任务 | 闭包持有强引用或句柄 |

---

## 14.4 能否主动调用 GC？

可以。

```cpp
// 请求引擎安排一次垃圾回收
GEngine->ForceGarbageCollection(true);
```

也可以在适当的引擎上下文中调用：

```cpp
CollectGarbage(RF_NoFlags);
```

但不建议在正常战斗过程中频繁主动触发完整 GC。

因为可能涉及：

- UObject 可达性分析。
- 对象销毁。
- 组件清理。
- 内存回收。
- 与其他线程协调。

### 更合适的 GC 时机

- 切换关卡期间。
- 加载界面期间。
- 大型副本结束。
- 大规模资源卸载后。
- 玩家处于黑屏过渡阶段。

应根据 Unreal Insights 的实际结果确定是否需要额外触发 GC。

---

# 十五、纹理资源优化 Texture Streaming（★★★★★）

纹理通常是大型游戏显存消耗的主要来源之一。

## 15.1 一张 4K 贴图占多少内存？

假设使用 RGBA8 格式。

每个像素占用 4 字节。

\[
4096\times4096\times4=64MiB
\]

不同分辨率对应的内存：

| 分辨率 | RGBA8 最高级 Mip | 包含完整 Mip 链 |
|---|---:|---:|
| 512 × 512 | 1 MiB | 1.33 MiB |
| 1024 × 1024 | 4 MiB | 5.33 MiB |
| 2048 × 2048 | 16 MiB | 21.33 MiB |
| 4096 × 4096 | 64 MiB | 85.33 MiB |
| 8192 × 8192 | 256 MiB | 341.33 MiB |

完整 Mip 链的理论大小约为最高级纹理的：

\[
1+\frac14+\frac1{16}+\cdots=\frac43
\]

实际项目使用 GPU 压缩格式后，占用会下降。

例如一张 4096 × 4096 的贴图。

| 格式 | 每像素位数 | 包含完整 Mip 链的理论大小 |
|---|---:|---:|
| RGBA8 | 32 bit | 85.33 MiB |
| BC1 | 4 bit | 10.67 MiB |
| BC3 | 8 bit | 21.33 MiB |
| BC5 | 8 bit | 21.33 MiB |
| BC7 | 8 bit | 21.33 MiB |

以上忽略了块对齐、平台分配和其他附加开销。

移动端还需要根据设备支持情况使用 ASTC 等压缩格式。

---

## 15.2 Mipmap 原理

一张 4096 × 4096 的贴图可以生成多级分辨率。

| Mip 等级 | 分辨率 | RGBA8 内存 |
|---|---|---:|
| Mip 0 | 4096 × 4096 | 64 MiB |
| Mip 1 | 2048 × 2048 | 16 MiB |
| Mip 2 | 1024 × 1024 | 4 MiB |
| Mip 3 | 512 × 512 | 1 MiB |
| Mip 4 | 256 × 256 | 0.25 MiB |

角色距离相机越远，屏幕覆盖面积通常越小，需要的纹理分辨率也就越低。

---

## 15.3 Texture Streaming 工作原理

Texture Streaming 会根据场景和视角需求，动态调整纹理实际驻留的 Mip 等级。

```mermaid
flowchart TD
    A["更新相机和场景信息"] --> B["计算物体屏幕覆盖与纹理需求"]
    B --> C["计算目标 Mip 等级"]
    C --> D{"纹理池预算是否足够？"}
    D -->|足够| E["请求更高分辨率 Mip"]
    D -->|不足| F["降低部分纹理的目标分辨率"]
    E --> G["异步读取纹理数据"]
    F --> H["释放部分高分辨率 Mip"]
    G --> I["更新 GPU 纹理资源"]
    H --> I
```

UE 的纹理流送系统会根据可见性、纹理需求以及内存预算调整纹理分辨率。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/texture-streaming-metrics-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 常用控制台命令

```text
stat streaming
```

查看纹理流送状态。

```text
r.Streaming.PoolSize 1000
```

将纹理流送池预算设置为约 1000 MB，具体值需要根据平台确定。

```text
ListTextures
```

查看已加载的纹理信息。

### 常见问题

```text
TEXTURE STREAMING POOL OVER BUDGET
```

表示纹理流送池需求超过当前预算。

不应该只通过增大纹理池解决。

优先检查：

- 是否存在大量不必要的 4K 贴图。
- 是否错误设置 Never Stream。
- 是否存在大量常驻 UI 纹理。
- 是否存在重复贴图。
- 纹理压缩格式是否合理。
- LOD Group 是否合理。
- 场景是否同时加载了过多区域。

---

## 15.4 Texture Streaming 与普通异步资源加载的区别

| 对比项 | 异步资源加载 | Texture Streaming |
|---|---|---|
| 管理粒度 | 资源对象、Package | 纹理 Mip |
| 主要目的 | 解决资源加载与生命周期 | 控制纹理显存 |
| 加载依据 | 业务需求 | 屏幕需求和内存预算 |
| 常用模块 | StreamableManager | Texture Streaming Manager |
| 示例 | 加载一个角色模型 | 将角色贴图从 1K 提升到 4K |

一个 `UTexture2D` 已经加载到内存，不代表它的所有高分辨率 Mip 都已经驻留显存。

这是一个非常重要的区别。

---

# 十六、开放世界场景资源管理 World Partition（★★★★★）

World Partition（世界分区）是 UE5 管理大型开放世界的重要系统。

## 16.1 基本原理

将大型世界划分为多个可独立流送的 Cell（单元格）。

根据 Streaming Source（流送源）的位置和范围加载对应区域。

```mermaid
flowchart TD
    A["玩家或其他 Streaming Source"] --> B["计算需要覆盖的空间范围"]
    B --> C["查询世界分区 Cell"]
    C --> D["结合 Runtime Data Layer 状态"]
    D --> E["加载附近 Cell"]
    D --> F["激活目标 Cell"]
    D --> G["卸载远距离 Cell"]
    E --> H["准备 Actor 和相关资源"]
    F --> I["场景参与运行"]
```

## 16.2 重要概念

| 概念 | 中文解释 |
|---|---|
| Cell | 世界被划分后的空间单元 |
| Runtime Grid | 运行时空间网格 |
| Streaming Source | 控制资源流送的来源 |
| Loading Range | 加载范围 |
| Data Layer | 数据层，用于管理特定内容状态 |
| HLOD | 分层细节层次，用低成本代理表示远景 |
| Spatially Loaded | 是否根据空间流送条件加载 |

World Partition 的空间流送还会结合运行时数据层状态决定实际内容是否加载和激活。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/world-partition-data-layers-in-unreal-engine?utm_source=chatgpt.com)

---

## 16.3 玩家传送如何避免卡顿？

假设玩家从城市 A 传送到城市 B。

如果先直接设置角色位置，再等待目标场景加载，可能产生：

- 角色掉入地下。
- 地表没有碰撞。
- 建筑突然出现。
- 材质模糊。
- 怪物未初始化。
- 大量资源集中加载。

### 推荐流程

1. 创建目标位置的 Streaming Source。
2. 提前请求目标区域加载。
3. 加载目标区域相关 NPC 和玩法资源。
4. 显示传送过渡界面。
5. 等待必要 Cell 激活。
6. 确认落点碰撞和关键玩法资源就绪。
7. 移动玩家。
8. 移除临时流送源。
9. 逐步释放原区域资源。

### World Partition 是否能够管理全部游戏资源？

不能。

World Partition 主要负责世界空间内容的流送。

以下资源通常仍然需要业务系统管理：

- 当前队伍角色。
- 技能表现资源。
- 全局 UI。
- GAS 技能类。
- 跨区域任务资源。
- 非空间相关的数据资产。

---

# 十七、对象池与资源池（★★★★★）

## 17.1 什么是对象池？

对象池（Object Pool）通过复用已经创建的对象，减少频繁创建和销毁带来的开销。

动作游戏常见对象池：

- 子弹。
- 投射物。
- 怪物。
- Niagara 特效组件。
- 飘字 UI。
- 伤害数字。
- 残影。
- 音频组件。

例如：

```cpp
// 每次攻击都创建
AProjectile* Projectile =
    GetWorld()->SpawnActor<AProjectile>(
        ProjectileClass
    );
```

高频创建 Actor 可能产生：

- UObject 分配。
- 构造函数执行。
- 组件创建与注册。
- 碰撞初始化。
- 渲染状态初始化。
- 后续垃圾回收。

使用对象池后可以复用对象。

```cpp
// 从对象池获取
AProjectile* Projectile =
    ProjectilePool->Acquire();

// 设置新的位置
Projectile->SetActorTransform(SpawnTransform);

// 激活投射物
Projectile->ActivateProjectile();
```

释放时：

```cpp
Projectile->DeactivateProjectile();

ProjectilePool->Release(Projectile);
```

## 17.2 对象池回收需要注意什么？

对象回收时通常需要：

```cpp
SetActorHiddenInGame(true);

SetActorEnableCollision(false);

SetActorTickEnabled(false);
```

除此之外还需要清理：

- 组件 Tick。
- 定时器。
- 委托绑定。
- 移动速度。
- 物理状态。
- 目标引用。
- 特效和音频。
- GAS 状态。
- 网络复制状态。
- 上一次使用留下的业务数据。

仅仅隐藏 Actor 不会自动停止所有逻辑。

## 17.3 对象池与资源池区别

| 对比项 | 对象池 | 资源池 |
|---|---|---|
| 管理对象 | Actor、Component、Widget | 模型、动画、材质、贴图 |
| 核心目标 | 减少创建销毁开销 | 减少重复加载与卸载 |
| 主要优化 | CPU、GC | IO、内存、加载时间 |
| 生命周期 | 激活与回收 | 加载与释放 |
| 典型场景 | 子弹复用 | 技能特效资源缓存 |

## 17.4 对象池的缺点

对象池会增加资源常驻时间。

例如，怪物被放回对象池后，仍然可能通过 SkeletalMeshComponent 持有：

- 模型。
- 动画蓝图。
- 材质。
- 贴图。
- 物理资产。

因此对象池需要设定：

- 最大容量。
- 最小保留数量。
- 空闲回收时间。
- 场景切换清理策略。
- 内存压力下的缩容策略。

---

# 十八、PSO 预缓存与首次技能卡顿（★★★★）

## 18.1 什么是 PSO？

PSO 全称为 Pipeline State Object，管线状态对象。

现代图形 API 中，一个图形 PSO 通常包含：

- 顶点着色器。
- 像素着色器。
- 混合状态。
- 深度测试状态。
- 光栅化状态。
- 渲染目标格式。
- 顶点输入布局等。

## 18.2 为什么第一次释放技能会卡，第二次就不卡？

可能是因为：

1. 第一次加载 Niagara 特效。
2. 第一次创建特效组件。
3. 第一次上传纹理和模型。
4. 第一次初始化 GPU 发射器。
5. 第一次使用对应渲染管线。
6. 驱动程序创建或编译 PSO。

即使所有 UObject 都已经异步加载完成，首次绘制也可能出现 PSO 创建开销。

UE5 提供了 PSO Precaching（管线状态预缓存），可以提前收集和异步编译所需的 PSO。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine?utm_source=chatgpt.com)

## 18.3 优化方案

- 提前加载技能特效。
- 提前准备必要的渲染组件。
- 使用 PSO Precaching。
- 根据目标平台补充 Bundled PSO Cache。
- 控制材质静态开关组合。
- 减少不必要的材质变体。
- 在加载界面完成必要的管线准备。
- 在目标设备上验证首次使用的耗时。

**资源加载完成、对象初始化完成、GPU 渲染准备完成，是三个需要分别验证的阶段。**

---

# 十九、Cook、Pak、IoStore 与资源分包（★★★★）

## 19.1 Cook 是什么？

Cook（资源烘焙）是将编辑器中的资源转换为目标平台运行时所需数据的过程。

例如：

- 将纹理转换为目标平台压缩格式。
- 处理目标平台 Shader 数据。
- 生成运行时模型和动画数据。
- 移除部分编辑器专用数据。
- 处理资源依赖和打包规则。

```mermaid
flowchart TD
    A["编辑器资源"] --> B["Cook 资源烘焙"]
    B --> C["目标平台资源数据"]
    C --> D["Chunk 资源分组"]
    D --> E["Pak / IoStore 容器"]
    E --> F["安装包、补丁、可下载内容"]
```

## 19.2 Pak 与 IoStore

| 对比项 | Pak | IoStore |
|---|---|---|
| 常见文件 | `.pak` | `.utoc`、`.ucas` |
| 主要访问方式 | 文件路径和文件偏移 | 数据块与 IO 请求 |
| 数据组织 | 文件归档 | 面向引擎运行时的数据容器 |
| IO 调度 | 文件系统与归档读取 | 与 IoDispatcher 集成 |
| 使用场景 | 传统 UE 资源归档 | UE5 常见 Cook 后资源存储 |

IoStore 中：

- `.utoc` 保存容器目录和定位等信息。
- `.ucas` 保存主要容器数据。

项目也可能同时存在 Pak 和 IoStore 文件。

---

## 19.3 Chunk 资源分包

Chunk 用于将资源组织成可以独立分发、安装或更新的资源集合。

例如：

| Chunk ID | 资源内容 |
|---|---|
| 0 | 启动必需资源、基础配置 |
| 1 | 新手关卡 |
| 2 | 主城 |
| 3 | 第一张开放世界地图 |
| 4 | 第二张开放世界地图 |
| 10 | 角色资源组 A |
| 11 | 角色资源组 B |
| 20 | 剧情动画 |
| 30 | 可选高清资源 |
| 40 | 可选语言资源 |

可以通过 AssetManager 规则和 `PrimaryAssetLabel` 等方式组织 Cook 和 Chunk 分配。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/preparing-assets-for-chunking-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

### Asset Bundle 和 Chunk 的区别

这是一个非常值得注意的面试题。

| 对比项 | Asset Bundle | Chunk |
|---|---|---|
| 所属阶段 | 运行时加载管理 | Cook、安装、更新、分发 |
| 管理目的 | 决定加载哪些资源 | 决定资源打到哪个分包 |
| 示例 | UI、Combat、Ultimate | Chunk 0、Chunk 1 |
| 能否直接降低运行时内存 | 合理使用可以 | 单纯分包不会 |
| 能否实现按需下载 | 本身不负责下载 | 可以作为内容分发单位 |

---

## 19.4 为什么编辑器正常，打包后资源加载失败？

常见原因有：

1. 资源没有被 Cook。
2. AssetManager 扫描目录配置错误。
3. 使用字符串动态拼接资源路径，Cook 阶段没有发现依赖。
4. 资源所在 Chunk 尚未下载。
5. 对应容器尚未挂载。
6. 使用了编辑器专用资源。
7. 资源重命名后路径没有正确更新。
8. 蓝图类路径与资源对象路径混淆。
9. 目标平台资源配置错误。

尤其注意动态拼接路径。

```cpp
FString Path = FString::Printf(
    TEXT("/Game/Hero/Hero_%d.Hero_%d"),
    HeroID,
    HeroID
);
```

Cook 系统未必能够识别这种运行时才生成的依赖。

建议使用明确的软引用、主资源注册、Cook 规则或 PrimaryAssetLabel，并通过目标平台打包结果验证资源是否包含在内。

---

# 二十、资源热更新与版本管理（★★★★）

大型商业项目还需要考虑资源的增量更新。

一种常见的项目设计如下。

```mermaid
flowchart TD
    A["启动游戏"] --> B["获取远端资源清单"]
    B --> C["对比本地版本"]
    C --> D{"是否需要更新？"}
    D -->|否| E["进入游戏"]
    D -->|是| F["下载差异资源"]
    F --> G["校验大小、完整性和签名"]
    G --> H{"校验通过？"}
    H -->|否| I["重试或恢复旧版本"]
    H -->|是| J["安装并挂载新内容"]
    J --> K["更新资源注册和版本状态"]
    K --> E
```

资源清单通常包含：

| 字段 | 作用 |
|---|---|
| ResourceID | 资源标识 |
| Version | 资源版本 |
| ChunkID | 资源分包 |
| FileSize | 文件大小 |
| Hash | 文件完整性校验 |
| Signature | 验证内容来源 |
| Dependencies | 依赖关系 |
| MinClientVersion | 最低客户端版本 |

### 热更新时需要注意

- 已加载的 UObject 不会因为替换磁盘文件就自动变成新版本。
- 需要处理旧资源引用。
- 需要考虑存量缓存与新版本资源的冲突。
- 需要处理更新失败后的恢复。
- 需要保证配置与资源版本兼容。
- 多人战斗需要保证关键战斗配置与服务器版本匹配。
- 原生 C++ 代码和资源热更新有不同的发布限制。

---

# 二十一、资源内存预算管理（★★★★★）

大型项目不能等到内存溢出才开始优化。

需要针对不同平台制定资源预算。

以下是一个假设的移动端资源预算示例，并非 UE 官方推荐值，也不是某款商业游戏的真实数据。

| 模块 | 示例预算 |
|---|---:|
| 引擎及基础系统 | 400 MB |
| 世界场景 | 500 MB |
| 纹理资源 | 650 MB |
| 当前队伍角色 | 300 MB |
| 怪物与 Boss | 250 MB |
| 动画与特效 | 200 MB |
| UI | 100 MB |
| 音频 | 100 MB |
| 临时加载及安全余量 | 300 MB |
| 合计 | 2800 MB |

实际建立预算时，各分类需要使用一致的统计口径，避免角色纹理、场景纹理等重复计入。

## 21.1 不仅要关注常驻内存，还要关注峰值内存

假设切换地图时：

| 内存组成 | 示例占用 |
|---|---:|
| 旧地图 | 1000 MB |
| 新地图 | 1200 MB |
| 全局常驻资源 | 500 MB |
| IO、解压、临时数据 | 300 MB |
| 峰值 | 3000 MB |

虽然新地图稳定运行时只需要约 1700 MB，但切换过程中可能达到 3000 MB。

这就是为什么有些游戏正常运行没有问题，却在：

- 切换关卡。
- 地图传送。
- 切换角色。
- 进入大型副本。
- 返回主城。

这些阶段发生 OOM（Out Of Memory，内存不足）。

### 优化方案

- 提前释放旧场景非必要资源。
- 控制新场景加载批次。
- 降低资源并发加载量。
- 控制解压和上传过程的临时内存。
- 使用过渡场景。
- 逐步升级纹理分辨率。
- 在合适的时机执行垃圾回收。

---

# 二十二、资源管理性能分析工具（★★★★★）

这是实际工作和社招面试中非常重要的一部分。

面试官可能直接问：

> 现在项目内存占用过高，你怎么定位问题？

## 22.1 常用工具汇总

| 工具 | 中文作用 | 推荐程度 |
|---|---|---|
| Reference Viewer | 查看资源引用关系 | ★★★★★ |
| Size Map | 查看资源及依赖的体积 | ★★★★★ |
| Unreal Insights | 分析 CPU、加载和线程耗时 | ★★★★★ |
| Memory Insights | 分析内存分配和释放 | ★★★★★ |
| MemReport | 导出内存报告 | ★★★★★ |
| Stat Streaming | 分析纹理流送 | ★★★★★ |
| Asset Audit | 资源审计和分包分析 | ★★★★ |
| LLM | Low Level Memory Tracker，底层内存追踪 | ★★★★ |
| Obj List | 查看 UObject 数量 | ★★★★ |
| Reference Chain Search | 查找运行时引用链 | ★★★★ |

---

## 22.2 Reference Viewer 引用查看器

操作方式：

在 Content Browser 中右键资源，选择 `Reference Viewer`。

它能够查看：

- 当前资源引用了哪些资源。
- 哪些资源引用了当前资源。
- 硬引用关系。
- 软引用关系。
- 管理依赖关系。
- 资源依赖深度。

例如，游戏启动时发现加载了某个 Boss 的模型。

通过引用查看器分析：

```mermaid
flowchart TD
    A["BP_GameInstance"] --> B["全局怪物配置表"]
    B --> C["BP_Boss_01"]
    C --> D["Boss 模型"]
    C --> E["Boss 动画蓝图"]
    C --> F["Boss 技能特效"]
    D --> G["Boss 高清纹理"]
```

最终发现全局怪物配置表使用了具体怪物蓝图类的硬引用。

优化后：

```cpp
UPROPERTY(EditAnywhere)
TSoftClassPtr<ACharacter> MonsterClass;
```

这样就可以解除该字段产生的直接硬依赖。

注意，Reference Viewer 主要用来分析资产依赖，运行时动态产生的引用还需要结合对象引用链排查。

---

## 22.3 Size Map

在 Content Browser 中右键资源，选择 `Size Map`。

主要用于分析：

- 一个蓝图可能引入多少关联资源。
- 哪些资源占用较大。
- 是否存在不合理的纹理和模型依赖。
- 一个 UI 是否意外依赖大量角色资源。

例如：

| 资源 | 示例体积 |
|---|---:|
| WBP_Backpack | 2 MB |
| 角色预览蓝图 | 80 MB |
| 角色高清贴图 | 200 MB |
| 角色动画 | 100 MB |
| 技能特效 | 120 MB |

一个背包 UI 通过角色预览功能引入了大量资源。

此时可以考虑将角色预览模块独立出来，在真正打开预览面板时再加载。

Size Map 在编辑器中显示的资源占用与最终打包后的实际设备内存存在差异，需要使用目标设备上的测试结果进行确认。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/guidelines-for-optimizing-rendering-for-realtime-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

---

## 22.4 MemReport

控制台执行：

```text
memreport -full
```

通常生成在：

```text
Saved/Profiling/MemReports/
```

可以查看：

- UObject 数量。
- Texture 内存。
- SkeletalMesh 内存。
- StaticMesh 内存。
- 动画资源内存。
- 音频内存。
- RHI 资源统计。
- RenderTarget 占用。
- 已加载的关卡。

### 实际排查方法

分别在以下阶段导出报告：

- A，进入副本前。
- B，副本战斗中。
- C，退出副本并等待资源回收后。

假设观察结果如下。

| 资源 | A | B | C |
|---|---:|---:|---:|
| SkeletalMesh | 100 MB | 400 MB | 380 MB |
| Animation | 80 MB | 300 MB | 290 MB |
| Texture | 500 MB | 900 MB | 850 MB |
| Niagara | 30 MB | 150 MB | 130 MB |

如果退出副本后，相关资源仍然长期保留，就需要检查：

- Boss Actor 是否仍然存在。
- 怪物对象池是否清理。
- AssetManager 是否卸载。
- 加载 Handle 是否释放。
- 全局资源缓存是否仍在持有。
- 是否发生过 GC。
- 是否属于正常的资源缓存策略。

---

## 22.5 Unreal Insights 分析加载卡顿

启动参数示例：

```text
MyGame.exe -trace=default,cpu,loadtime,file -tracefile=Loading.utrace
```

重点分析：

- Game Thread。
- Async Loading Thread。
- Worker Thread。
- Render Thread。
- RHI Thread。
- File Activity。
- Asset Loading。

`LoadTime` 通道负责资源包加载相关事件，`File` 通道负责文件 IO 活动，具体可用性受平台和编译配置影响。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-insights-reference-in-unreal-engine-5?utm_source=chatgpt.com)

发现卡顿帧之后，重点搜索：

```text
LoadPackage
LoadObject
FlushAsyncLoading
PostLoad
Serialize
CreateExport
SpawnActor
RegisterComponent
CollectGarbage
```

例如，发现攻击时调用了：

```cpp
AttackMontage.LoadSynchronous();
```

就可以追踪到某个战斗逻辑中存在同步加载。

---

## 22.6 Memory Insights 分析内存

启动参数示例：

```text
MyGame.exe -trace=default,memory,metadata,assetmetadata
```

Memory Insights 可以追踪：

- 内存分配时间。
- 内存释放时间。
- 分配调用栈。
- 不同时间段的存活分配。
- 资源名称。
- 资源类型。
- 长时间没有释放的内存。

内存追踪应尽量从程序启动时开启，以便获得完整的分配历史。[Epic Developer Community](https://dev.epicgames.com/documentation/tr-tr/unreal-engine/memory-insights-in-unreal-engine?utm_source=chatgpt.com)

### 如何判断是否存在内存泄漏？

重复执行同一套流程：

```text
进入副本 → 战斗 → 离开副本 → 返回主城
```

重复多次，观察每次回到相同稳定状态时的内存。

| 次数 | 正常缓存示例 | 可疑增长示例 |
|---|---:|---:|
| 第 1 次 | 1500 MB | 1500 MB |
| 第 2 次 | 1650 MB | 1700 MB |
| 第 3 次 | 1680 MB | 1900 MB |
| 第 4 次 | 1685 MB | 2100 MB |
| 第 5 次 | 1680 MB | 2300 MB |

正常缓存可能在前几次进入时增长，之后趋于稳定。

如果每次执行相同流程都持续增长，就需要进一步分析未释放的分配及其引用关系。

---

# 二十三、商业动作游戏资源管理架构设计

如果面试官让你设计一套大型动作游戏的资源管理系统，可以按照以下思路回答。

```mermaid
flowchart TD
    A["游戏业务模块"] --> B["ResourceSubsystem<br/>资源管理子系统"]

    B --> C["资源请求管理"]
    B --> D["资源缓存管理"]
    B --> E["内存预算管理"]
    B --> F["资源生命周期管理"]

    C --> G["请求合并、优先级、取消"]
    D --> H["LRU、超时释放"]
    E --> I["平台预算、内存压力"]
    F --> J["全局、关卡、角色、战斗"]

    G --> K["UAssetManager"]
    H --> K
    I --> K
    J --> K

    K --> L["FStreamableManager"]
    L --> M["UE 异步加载系统"]
```

## 23.1 资源管理模块建议

| 模块 | 职责 |
|---|---|
| ResourceSubsystem | 统一资源请求入口 |
| HeroResourceManager | 角色资源生命周期 |
| SkillResourceManager | 技能表现资源管理 |
| UIResourceManager | 界面与图标管理 |
| WorldResourceManager | 场景玩法资源管理 |
| ResourceCache | 缓存与淘汰 |
| ResourceRequest | 请求合并、取消、回调 |
| MemoryBudgetManager | 内存预算、压力处理 |
| ResourceProfiler | 加载耗时、缓存命中率、内存统计 |

项目中可以使用 `UGameInstanceSubsystem` 作为跨关卡管理入口，使用 `UWorldSubsystem` 管理与当前世界绑定的资源。

这些是建议的项目层设计，并非 UE 原生提供的全部类名。

---

## 23.2 资源请求优先级

| 优先级 | 资源 |
|---|---|
| 最高 | 当前战斗必须使用的角色与资源 |
| 高 | 即将切换的角色、即将出现的 Boss |
| 中 | 附近怪物、即将进入的区域 |
| 低 | 背包预览、非关键 UI |
| 最低 | 推测未来可能使用的资源 |

当加载压力较大时：

- 暂停低优先级预加载。
- 控制同时进行的资源请求数量。
- 优先完成当前玩家必须使用的资源。
- 延迟无关资源的初始化。
- 根据内存压力减少缓存。

---

## 23.3 同一资源被多个系统请求如何处理？

假设有三个系统同时请求同一个特效。

```mermaid
sequenceDiagram
    participant A as 角色系统
    participant B as 技能系统
    participant C as UI系统
    participant RM as 资源管理器
    participant UE as UE加载系统

    A->>RM: 请求资源 X
    RM->>UE: 发起加载 X
    B->>RM: 请求资源 X
    RM->>RM: 加入等待列表
    C->>RM: 请求资源 X
    RM->>RM: 加入等待列表
    UE-->>RM: 资源 X 加载完成
    RM-->>A: 通知加载完成
    RM-->>B: 通知加载完成
    RM-->>C: 通知加载完成
```

UE 底层本身会处理许多相同 Package 和对象的加载复用问题，项目层依然有必要合并业务请求。

主要为了：

- 统一管理业务引用计数。
- 合并完成回调。
- 处理不同请求的取消。
- 控制优先级。
- 统计加载情况。
- 避免重复执行初始化逻辑。

如果 UI 系统提前关闭，只需要移除它自己的等待请求，不应该影响角色系统和技能系统。

---

# 二十四、资源管理高频面试题及答案

## 1. UE5 中硬引用和软引用有什么区别？★★★★★

硬引用会形成直接的资源加载依赖，可以通过反射系统中的强引用维持对象存活。

软引用主要保存资源路径，可以引用尚未加载的资源，通过同步或异步方式按需加载。

软引用不会阻止 GC，加载完成后需要使用强引用、活动 Handle 或 AssetManager 维持资源生命周期。

---

## 2. 如何避免所有技能资源随着配置一起加载？★★★★★

主要有以下几个方面：

1. 技能配置中的动画、特效、音频使用软引用。
2. 技能数值与表现资源分离。
3. 使用 PrimaryDataAsset 管理技能表现。
4. 通过 Asset Bundle 按角色和玩法分组。
5. 只预加载当前阵容实际需要的资源。
6. 检查 GameplayAbility CDO 是否存在额外硬引用。
7. 通过 Reference Viewer 验证依赖关系。

---

## 3. 异步加载为什么还会卡顿？★★★★★

可能存在：

- PostLoad 集中执行。
- 回调中大量 SpawnActor。
- 大量组件注册。
- GPU 资源上传。
- PSO 首次创建。
- 隐藏的同步加载。
- 等待异步加载完成。
- GC 集中回收。
- 资源依赖过多。

解决方案是提前预加载、限制加载并发、分帧初始化、控制依赖以及进行 PSO 预缓存，并通过 Unreal Insights 确认实际瓶颈。

---

## 4. AssetManager 和 StreamableManager 有什么区别？★★★★★

`AssetManager` 属于更高层的资源管理模块，负责主资源识别、资源分组、生命周期和 Cook 规则等。

`StreamableManager` 主要负责具体资源路径的加载请求、回调、加载进度和句柄管理。

AssetManager 内部使用 StreamableManager 完成实际加载。

---

## 5. 如何保证异步加载完成后资源不会被 GC？★★★★★

常见方案包括：

- 使用 `UPROPERTY()` 标记的 `TObjectPtr` 持有。
- 保留活动的 `FStreamableHandle`。
- 使用 `LoadPrimaryAsset()` 管理主资源。
- 非 UObject 管理对象中按需使用 `TStrongObjectPtr` 或合适的 GC 引用收集机制。

同时明确解除持有关系的时机。

---

## 6. Actor 已经销毁，为什么资源仍然没有释放？★★★★★

Actor 的销毁并不能保证它使用的资源立即销毁。

需要检查：

- 其他 Actor 是否共享资源。
- CDO 是否仍然持有资源。
- GameInstance 是否存在引用。
- 对象池是否缓存对象。
- 资源句柄是否释放。
- 主资源是否卸载。
- 是否完成 GC 和底层资源回收。

---

## 7. 如何设计一个资源缓存系统？★★★★★

使用哈希表保存资源记录，通过业务引用计数管理使用者数量。

对于正在加载的资源合并请求，对于已经加载的资源直接复用。

引用计数为零后进入缓存，根据 LRU、空闲时间、内存预算以及重新加载成本确定淘汰顺序。

淘汰时解除资源强引用和加载句柄，由引擎后续执行回收。

---

## 8. 如何解决角色切换卡顿？★★★★★

- 提前加载当前队伍的必要资源。
- 提前准备角色模型和动画。
- 缓存关键技能特效。
- 提前准备切换动画。
- 必要时复用角色实例。
- 提前进行 PSO 准备。
- 将非必要资源延迟加载。
- 避免切换瞬间调用同步加载。

---

## 9. 如何优化游戏启动速度？★★★★★

- 减少 GameInstance 和启动蓝图的硬引用。
- 减少 CDO 中的同步加载。
- 配置表使用软引用。
- 拆分大型配置表。
- 只加载启动阶段必要资源。
- 延迟初始化非关键系统。
- 使用 Asset Registry 获取资源信息。
- 通过 Unreal Insights 分析启动加载链。
- 将后续资源放在登录、大厅和进入关卡阶段准备。

---

## 10. 如何定位项目内存占用过高？★★★★★

建议按照以下顺序：

1. 明确是 CPU 内存、GPU 显存还是平台总内存超标。
2. 使用 MemReport 获取内存分布。
3. 使用 Memory Insights 查看分配和释放。
4. 使用 Size Map 查找体积较大的资源。
5. 使用 Reference Viewer 检查硬依赖。
6. 检查运行时 UObject 引用链。
7. 检查 AssetManager、Handle 和缓存。
8. 重复进出场景验证内存是否稳定。
9. 在目标设备的打包版本中验证优化结果。

---

## 11. 如何解决第一次释放技能卡顿？★★★★★

首先通过 Unreal Insights 和渲染相关统计确定卡顿原因。

如果是资源加载，提前进行异步预加载。

如果是特效初始化，提前创建或复用组件。

如果是 PSO 创建，使用 PSO Precaching 或相应的管线缓存方案。

如果是动画初始化，则将必要的动画资源和运行时状态准备提前。

---

## 12. 如何避免资源频繁加载和卸载？★★★★

- 延迟释放。
- LRU 缓存。
- 设置不同的加载和卸载距离。
- 资源引用计数。
- 根据内存压力动态调整缓存。
- 保留高频使用且重新加载成本较高的资源。

---

## 13. 资源已经加载完毕，能否保证马上流畅显示？★★★★★

不能完全保证。

仍然需要考虑：

- 纹理高分辨率 Mip 是否就绪。
- GPU 资源上传是否完成。
- 渲染状态是否创建。
- PSO 是否准备完成。
- 动画实例是否初始化。
- Niagara 系统是否需要初始化。
- 业务组件是否注册完成。

因此项目中可以分别维护资源加载就绪、对象初始化就绪和战斗表现就绪等状态。

---

## 14. 大量资源应该一起加载还是分批加载？★★★★

需要根据资源依赖、业务优先级、IO 带宽、内存峰值以及游戏线程预算确定。

一起加载有利于减少请求调度成本，方便管理整体完成状态。

分批加载有利于控制内存峰值、避免集中初始化，并保证高优先级资源及时完成。

商业项目通常采用分组请求、限制并发、分帧初始化的组合方案。

---

## 15. 如何保证资源管理系统自身不会产生内存泄漏？★★★★★

需要建立明确的资源所有权和生命周期。

- 每一次申请都有对应释放。
- 异步请求支持取消。
- 回调避免访问失效 UObject。
- 资源引用计数能够追踪申请来源。
- 缓存设置最大容量。
- 对象池支持缩容。
- 场景切换时清理该场景资源。
- 对长期未释放资源输出日志。
- 使用自动化压测重复进入和退出场景。

---

# 二十五、面试总结

如果面试官问你：

**“你在 UE5 大型动作游戏中会如何进行资源管理和优化？”**

可以按照下面的方式回答。

> 我会从资源依赖、加载时机、生命周期、内存预算和性能分析五个方面进行设计。
>
> 首先，在资源依赖方面，使用软引用拆分配置和表现资源，避免 DataTable、蓝图以及 CDO 产生不必要的硬引用。
>
> 其次，通过 AssetManager、PrimaryDataAsset 和 Asset Bundle 对角色、技能、场景资源进行分类管理，使用 StreamableManager 执行异步加载。
>
> 在加载策略方面，根据游戏流程提前预加载当前队伍、附近怪物和 Boss 的必要战斗资源，同时控制异步加载并发数量，将对象创建与组件注册分帧执行，并提前准备必要的 PSO。
>
> 在生命周期方面，通过业务引用计数、加载句柄、LRU 缓存和延迟释放管理资源，避免资源重复加载以及长期无法回收。
>
> 在内存方面，针对不同平台设置 CPU 内存、纹理显存、角色资源和场景资源预算，重点控制切换场景时的峰值内存，并结合 Texture Streaming、World Partition 和对象池进行优化。
>
> 最后，使用 Reference Viewer、Size Map、Unreal Insights、Memory Insights 和 MemReport 定位资源依赖、加载卡顿和内存泄漏问题，在目标设备的打包版本上验证优化效果。

---

**针对 UE5 中高级动作游戏客户端社招，建议优先深入掌握以下八个知识点：**

1. 硬引用、软引用与 CDO 隐藏依赖。
2. StreamableManager 异步加载底层原理。
3. StreamableHandle 持有与释放机制。
4. AssetManager、PrimaryDataAsset、Asset Bundle。
5. GC 可达性分析与资源卸载。
6. 角色、技能、Boss 资源预加载策略。
7. 引用计数、LRU 缓存与内存预算。
8. Unreal Insights、Memory Insights 实际问题排查。

以上项目架构和性能数据均为教学设计示例，不代表《鸣潮》的内部实现。C++ 示例以 UE5 常见接口为基础，未在具体引擎工程中编译验证，部分 API 重载可能随版本变化。
