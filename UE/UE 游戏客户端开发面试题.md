# UE5 游戏客户端开发面试题详解

以**《鸣潮》这类开放世界、多人联机、动作战斗游戏的 UE5 中高级客户端开发岗位**为背景，整理一套系统的面试题。

重点覆盖 C++ 基础、UE5 引擎底层、Gameplay 框架、GAS、战斗系统、动画、网络同步、物理碰撞、渲染、性能优化和项目架构。

每道题尽量从以下几个角度讲解。

- **面试答案**：面试时可以如何回答。
- **底层原理**：为什么这样实现。
- **项目应用**：实际商业游戏中如何使用。
- **面试追问**：面试官可能进一步考察的内容。

星级代表建议复习优先级，根据岗位相关性和知识点的重要程度划分，并非招聘统计数据。

---

# 一、面试知识体系总览

| 模块 | 核心知识点 | 优先级 |
|---|---|---|
| C++ 基础 | 虚函数、内存、智能指针、移动语义 | ★★★★★ |
| UE5 内存管理 | UObject、GC、对象引用、对象池 | ★★★★★ |
| UE5 反射 | UHT、UClass、CDO、UProperty | ★★★★★ |
| Gameplay 框架 | Actor、Pawn、Controller、GameMode | ★★★★★ |
| UE5 容器 | TArray、TMap、TSet | ★★★★★ |
| 委托系统 | Delegate、多播委托、动态委托 | ★★★★★ |
| 资源管理 | 软引用、异步加载、AssetManager | ★★★★★ |
| GAS | ASC、GA、GE、属性、预测 | ★★★★★ |
| 战斗系统 | 连招、霸体、闪避、攻击检测 | ★★★★★ |
| 动画系统 | Montage、Root Motion、动画融合 | ★★★★★ |
| 网络同步 | RPC、属性复制、预测、回滚 | ★★★★★ |
| 角色移动 | CMC、碰撞滑动、移动模式 | ★★★★★ |
| 物理碰撞 | Sweep、AABB、GJK、EPA | ★★★★ |
| 性能优化 | CPU、GPU、内存、Unreal Insights | ★★★★★ |
| 多线程 | Game Thread、Render Thread、TaskGraph | ★★★★ |
| 图形学 | PBR、深度测试、延迟渲染 | ★★★★ |
| UI 系统 | UMG、Slate、MVVM | ★★★★ |
| AI 系统 | 行为树、状态机、寻路 | ★★★★ |
| 项目架构 | 模块化、数据驱动、设计模式 | ★★★★★ |
| 工程实践 | 崩溃分析、打包、热更新 | ★★★★ |

下面整理 **60 道核心面试题**。

---

# 二、C++ 基础与底层原理

## 1. C++ 多态是如何实现的？★★★★★

### 面试答案

C++ 多态主要分为两种。

| 类型 | 实现方式 | 确定时间 |
|---|---|---|
| 静态多态 | 函数重载、模板 | 编译期间 |
| 动态多态 | 继承、虚函数、重写 | 运行期间 |

动态多态通常通过虚函数表（VTable）和虚函数表指针（VPtr）实现。

### 示例

```cpp
class FWeapon
{
public:
    virtual ~FWeapon() = default;

    virtual void Attack()
    {
        UE_LOG(LogTemp, Log, TEXT("普通攻击"));
    }
};

class FSword : public FWeapon
{
public:
    virtual void Attack() override
    {
        UE_LOG(LogTemp, Log, TEXT("长剑攻击"));
    }
};

class FBow : public FWeapon
{
public:
    virtual void Attack() override
    {
        UE_LOG(LogTemp, Log, TEXT("弓箭攻击"));
    }
};
```

调用代码。

```cpp
FSword Sword;

FWeapon* Weapon = &Sword;

// 实际调用 FSword::Attack
Weapon->Attack();
```

### 底层原理

```mermaid
flowchart TD
    A["FWeapon* Weapon"] --> B["FSword 对象"]
    B --> C["VPtr 虚函数表指针"]
    B --> D["普通成员变量"]
    C --> E["FSword 虚函数表"]
    E --> F["FSword::Attack"]
    E --> G["析构函数等虚函数入口"]
```

常见编译器实现中，调用虚函数时会通过对象的虚表指针找到对应函数入口。

C++ 标准并未强制规定必须使用虚函数表，编译器也可能通过去虚化优化直接调用。

### 面试追问

**虚函数有什么性能开销？**

- 对象通常需要额外存储虚表指针。
- 可能产生间接函数调用。
- 可能影响 CPU 分支预测。
- 某些情况下不利于函数内联。
- 大量离散对象访问可能导致缓存命中率下降。

普通 Gameplay 开发中通常不需要刻意避免虚函数，在上万个单位的高频计算中才需要重点评估。

---

## 2. 为什么基类析构函数要声明为虚函数？★★★★★

当通过基类指针删除派生类对象时，如果基类析构函数不是虚函数，常规多态删除会产生未定义行为。

```cpp
class FBase
{
public:
    virtual ~FBase()
    {
        // 释放基类资源
    }
};

class FDerived : public FBase
{
public:
    ~FDerived() override
    {
        // 释放派生类资源
    }
};

FBase* Object = new FDerived();

delete Object;
```

正常析构顺序为：

1. `FDerived` 析构。
2. `FBase` 析构。
3. 释放对象内存。

### UE5 中有什么特殊之处？

普通 C++ 对象可以通过 `delete` 释放。

UObject 体系中的对象由 UE 对象系统管理。

```cpp
// 普通 C++ 对象
FMyData* Data = new FMyData();
delete Data;

// UObject 对象
UMyObject* Object = NewObject<UMyObject>();

// Actor 对象
AMyActor* Actor =
    GetWorld()->SpawnActor<AMyActor>();

Actor->Destroy();
```

不要对 UObject 手动调用 `delete`。

---

## 3. C++ 栈和堆有什么区别？★★★★★

| 对比项 | 栈 Stack | 堆 Heap |
|---|---|---|
| 分配方式 | 通常自动分配 | 动态分配 |
| 生命周期 | 通常随作用域结束 | 由所有权和释放逻辑决定 |
| 分配速度 | 通常较快 | 取决于分配器 |
| 容量 | 相对有限 | 相对较大 |
| 内存碎片 | 通常较少 | 可能出现 |
| 常见用途 | 局部变量、调用栈 | 动态对象、容器数据 |

```cpp
void Test()
{
    // 局部变量，通常在栈上
    int32 Damage = 100;

    // 指针变量通常在栈上
    // 指向的数据在堆上
    int32* HP = new int32(1000);

    delete HP;
}
```

### 面试追问

下面的 `TArray` 数据存放在哪里？

```cpp
void Test()
{
    TArray<int32> Numbers;

    Numbers.Add(100);
    Numbers.Add(200);
}
```

默认分配器下：

- `Numbers` 容器对象通常位于栈上。
- 数组动态分配的元素内存位于堆上。
- 容器内部保存数据地址、元素数量、容量等信息。

如果使用 `TInlineAllocator`（内联分配器），少量元素可以直接存储在容器内部。

```cpp
// 前8个元素可使用容器内部存储
TArray<int32, TInlineAllocator<8>> Numbers;
```

适用于战斗过程中数量较少、频繁创建的临时数组。

---

## 4. 智能指针有哪些？UE 中如何选择？★★★★★

| 标准 C++ | UE 对应类型 | 作用 |
|---|---|---|
| `std::unique_ptr` | `TUniquePtr` | 独占所有权 |
| `std::shared_ptr` | `TSharedPtr` | 共享所有权 |
| `std::weak_ptr` | `TWeakPtr` | 弱引用 |
| 无完全对应类型 | `TSharedRef` | 非空共享引用 |

### TUniquePtr

```cpp
// 创建独占所有权对象
TUniquePtr<FCombatData> Data =
    MakeUnique<FCombatData>();

// 转移所有权
TUniquePtr<FCombatData> Other =
    MoveTemp(Data);
```

适合：

- 独立管理器内部数据。
- 临时计算对象。
- 明确只有一个所有者的数据结构。

### TSharedPtr

```cpp
TSharedPtr<FCombatData> A =
    MakeShared<FCombatData>();

TSharedPtr<FCombatData> B = A;
```

两个共享指针共同持有同一个对象。

最后一个强引用释放时，对象被销毁。

### TWeakPtr

```cpp
TWeakPtr<FCombatData> WeakData = A;

if (TSharedPtr<FCombatData> Data = WeakData.Pin())
{
    // 临时获得强引用，安全访问
}
```

### 面试追问

**为什么不能使用 TSharedPtr 管理 UObject？**

UObject 已经由 UE 的 GC（垃圾回收）系统管理，而 `TSharedPtr` 采用引用计数管理对象生命周期，两套所有权机制可能发生冲突。

UObject 应使用对应的对象指针体系。

| 类型 | 用途 |
|---|---|
| `TObjectPtr` | 反射字段中的常规对象引用 |
| `TWeakObjectPtr` | UObject 弱引用 |
| `TSoftObjectPtr` | 可延迟加载的对象引用 |
| `TSoftClassPtr` | 可延迟加载的类引用 |
| `TStrongObjectPtr` | 显式阻止对象被 GC 回收 |

---

## 5. 左值、右值、移动语义和万能引用是什么？★★★★★

### 左值

通常可以标识具有身份的对象。

```cpp
int32 A = 10;

// A 表达式是左值
int32& Ref = A;
```

### 右值引用

```cpp
int32&& Ref = 100;
```

### 移动语义

移动语义允许对象将内部资源的所有权转移给另一个对象，减少深拷贝。

```cpp
TArray<int32> Source;

Source.Add(1);
Source.Add(2);
Source.Add(3);

// 转移数组资源
TArray<int32> Target = MoveTemp(Source);
```

对于兼容的动态分配器，移动通常可以直接转移底层内存。

### 万能引用（转发引用）

```cpp
template<typename T>
void Execute(T&& Value)
{
    // 保留参数原本的值类别
    Process(Forward<T>(Value));
}
```

| 传入参数 | T 推导结果 | 最终参数类型 |
|---|---|---|
| `int32` 左值 | `int32&` | `int32&` |
| `int32` 右值 | `int32` | `int32&&` |
| const 左值 | `const int32&` | `const int32&` |

### 面试易错点

- `MoveTemp` 本身执行的是类型转换。
- 真正的资源转移发生在移动构造或移动赋值中。
- 有名字的右值引用变量，在表达式中是左值。
- `T&&` 只有在满足相应模板推导条件时才是转发引用。

---

## 6. TArray、TMap、TSet 底层是怎样实现的？★★★★★

| 容器 | 底层结构 | 查找 | 尾部添加 |
|---|---|---|---|
| TArray | 动态连续数组 | O(n)，下标 O(1) | 均摊 O(1) |
| TMap | 哈希结构 | 平均 O(1) | 平均 O(1) |
| TSet | 哈希结构 | 平均 O(1) | 平均 O(1) |

UE 的 `TMap`、`TSet` 在常见实现中使用稀疏数组配合哈希索引组织元素。

### TArray 为什么可能导致指针失效？

```cpp
TArray<int32> Values;

Values.Add(100);

int32* Ptr = &Values[0];

for (int32 i = 0; i < 10000; ++i)
{
    Values.Add(i);
}

// Ptr 可能已经失效
// 因为数组扩容可能重新分配内存
```

数组扩容时可能发生：

1. 分配更大的连续内存。
2. 将原来的元素迁移到新内存。
3. 释放旧内存。
4. 更新数据地址。

因此，长期保存数组元素的地址或引用具有风险。Epic 的 API 文档也明确说明增删元素可能使指针失效。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/Containers/TArray?application_version=5.3\&utm_source=chatgpt.com)

### 项目优化

```cpp
// 提前预留容量
Enemies.Reserve(100);

// 不要求顺序时，使用末尾元素填补空位
Enemies.RemoveAtSwap(Index);

// 清空数组，通常保留已有容量
Enemies.Reset();
```

### 面试追问

**为什么有时 TArray 比 TMap 查找更快？**

即使 `TArray` 的线性查找复杂度更高，小规模数据仍可能受益于：

- 连续内存访问。
- CPU Cache 命中率高。
- 无需计算哈希。
- 更少的间接寻址。

需要结合实际数据规模进行性能测试。

---

## 7. 函数指针、Lambda、委托有什么区别？★★★★

| 类型 | 特点 | 使用场景 |
|---|---|---|
| 函数指针 | 直接保存函数入口 | 简单回调 |
| 成员函数指针 | 需要对象配合调用 | 成员方法回调 |
| Lambda | 可以捕获上下文 | 临时逻辑 |
| Delegate | 提供绑定和生命周期相关机制 | UE 事件系统 |

```cpp
// 普通函数指针
using FDamageFunc = float(*)(float, float);

float CalculateDamage(float Attack, float Defense)
{
    return FMath::Max(Attack - Defense, 0.f);
}

FDamageFunc Func = &CalculateDamage;

float Result = Func(100.f, 30.f);
```

Lambda 示例。

```cpp
float Rate = 1.5f;

// 按值捕获倍率
auto Calculate = [Rate](float Damage)
{
    return Damage * Rate;
};
```

面试重点是理解回调对象的生命周期，尤其是异步 Lambda 捕获 `this` 时的悬空指针问题。

---

# 三、UE5 UObject、反射与垃圾回收

这是 UE5 客户端面试的核心部分。

## 8. UObject 是什么？为什么 UE 要设计 UObject？★★★★★

UObject 是 UE 对象系统的基础类。

它为游戏对象提供统一的引擎能力。

| 功能 | 作用 |
|---|---|
| Reflection 反射 | 运行时查询类、属性和函数 |
| GC 垃圾回收 | 自动管理 UObject 内存 |
| Serialization 序列化 | 保存和加载对象数据 |
| Blueprint 蓝图 | C++ 与蓝图交互 |
| Editor 编辑器支持 | 属性编辑、对象管理 |
| Networking 网络 | 为对象复制提供基础支持 |
| CDO | 管理类默认属性 |

### 常见继承关系

```mermaid
flowchart TD
    A["UObject"] --> B["AActor"]
    A --> C["UActorComponent"]
    A --> D["UDataAsset"]
    A --> E["UGameInstance"]

    B --> F["APawn"]
    B --> G["AController"]

    F --> H["ACharacter"]

    C --> I["USceneComponent"]
    I --> J["UPrimitiveComponent"]
    J --> K["UMeshComponent"]
```

### 什么情况下不需要继承 UObject？

例如伤害计算、几何算法和临时战斗数据。

```cpp
struct FDamageResult
{
    float FinalDamage = 0.f;
    bool bCritical = false;
};
```

如果不需要反射、GC、编辑器等能力，使用普通 C++ 类型往往更加轻量。

---

## 9. UE5 反射系统是如何实现的？★★★★★

### 面试答案

UE 使用 UHT（Unreal Header Tool，虚幻头文件工具）在编译前解析带有反射标记的 C++ 声明，生成额外的注册代码，在运行时构建类、属性和函数的元数据信息。

### 示例

```cpp
UCLASS()
class AHeroCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float HP = 100.f;

    UFUNCTION(BlueprintCallable)
    void Attack();
};
```

### 编译流程

```mermaid
flowchart TD
    A["C++ 头文件"] --> B["UBT 构建工具"]
    B --> C["UHT 解析反射声明"]
    C --> D["生成 .generated.h"]
    C --> E["生成 .gen.cpp 等代码"]
    D --> F["C++ 编译与链接"]
    E --> F
    F --> G["运行时注册反射信息"]
    G --> H["蓝图、GC、序列化、RPC"]
```

UBT 会调用 UHT 完成头文件解析及相关代码生成。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-header-tool-for-unreal-engine?utm_source=chatgpt.com)

### 核心数据结构

| 类型 | 中文解释 |
|---|---|
| UClass | 类的运行时描述信息 |
| UStruct | 反射结构的基础描述 |
| UScriptStruct | 反射结构体描述 |
| UFunction | 反射函数描述 |
| FProperty | 反射属性描述 |
| UEnum | 枚举描述 |

注意，现代 UE5 中通常讨论 `FProperty`，旧版本资料中经常出现 `UProperty`。

### 如何通过反射访问变量？

```cpp
FProperty* Property =
    GetClass()->FindPropertyByName(TEXT("HP"));

if (FFloatProperty* FloatProperty =
    CastField<FFloatProperty>(Property))
{
    // 根据属性描述和对象地址读取 HP
    float Value =
        FloatProperty->GetPropertyValue_InContainer(this);
}
```

### 面试追问

**为什么蓝图能够调用 C++ 函数？**

因为 `UFUNCTION` 标记的函数可以被注册到 UE 反射系统中，蓝图虚拟机可以通过对应的 `UFunction` 和生成的调用入口执行 C++ 方法。

---

## 10. CDO 是什么？什么时候创建？★★★★★

CDO（Class Default Object，类默认对象）是每个 `UClass` 对应的默认对象。

它保存该类的默认属性值，并为实例初始化提供模板。

```cpp
UCLASS()
class AHero : public ACharacter
{
    GENERATED_BODY()

public:

    UPROPERTY(EditAnywhere)
    float MaxHP = 100.f;
};
```

假设创建蓝图子类 `BP_Hero`，并将最大生命值修改为 500。

```mermaid
flowchart TD
    A["AHero 原生类"] --> B["AHero CDO<br/>MaxHP = 100"]
    A --> C["BP_Hero 蓝图生成类"]
    C --> D["BP_Hero CDO<br/>MaxHP = 500"]
    D --> E["角色实例 A<br/>初始 MaxHP = 500"]
    D --> F["角色实例 B<br/>初始 MaxHP = 500"]
```

### 获取 CDO

```cpp
const AHero* DefaultHero = GetDefault<AHero>();

float DefaultHP = DefaultHero->MaxHP;
```

### 高频追问

**编辑器启动时，会调用 C++ Actor 构造函数吗？**

会。原生类注册、加载并创建 CDO 时，可能执行构造函数。

**编辑器启动时，会创建所有蓝图的 CDO 吗？**

通常不会。蓝图生成类在被加载、编译或其他需要默认对象的流程中创建对应 CDO。

**创建角色实例时，还会执行 C++ 构造函数吗？**

会。对象实例仍然经过 C++ 构造及引擎属性初始化流程，CDO 为默认属性初始化提供依据。

### 构造函数应该做什么？

```cpp
AHero::AHero()
{
    // 设置默认值
    MaxHP = 100.f;

    // 创建默认子对象
    CombatComponent =
        CreateDefaultSubobject<UCombatComponent>(
            TEXT("CombatComponent")
        );
}
```

一般避免在构造函数中执行：

- 获取当前玩家。
- 访问正在运行的关卡。
- 生成敌人。
- 启动战斗逻辑。
- 发起依赖运行时世界的操作。

---

## 11. UE5 的 GC 垃圾回收原理是什么？★★★★★

### 面试答案

UE 的 UObject GC 采用基于可达性分析的标记清除机制。

从一组根对象出发，通过 GC 能够识别的引用关系遍历对象，找出仍然存活的对象，再处理不可达对象。

### 示意图

```mermaid
flowchart TD
    A["Root Set 根集合"] --> B["可达的世界对象"]
    B --> C["角色 Actor"]
    C --> D["战斗组件"]
    D --> E["技能运行时对象"]

    F["不可达对象 A"] --> G["不可达对象 B"]
    G --> F

    H["不可达临时对象"]

    style A fill:#28644e,color:#fff
    style B fill:#28644e,color:#fff
    style C fill:#28644e,color:#fff
    style D fill:#28644e,color:#fff
    style E fill:#28644e,color:#fff
    style F fill:#a43737,color:#fff
    style G fill:#a43737,color:#fff
    style H fill:#a43737,color:#fff
```

绿色代表可达对象，红色代表可能被回收的对象。

### 主要阶段

1. 确定根集合。
2. 遍历有效的强引用关系。
3. 判断哪些对象不可达。
4. 启动对象销毁流程。
5. 完成资源清理并释放内存。

常见相关函数包括：

```cpp
CollectGarbage()
BeginDestroy()
IsReadyForFinishDestroy()
FinishDestroy()
```

具体执行阶段会受到 UE 版本、增量处理、并行 GC 和对象集群等机制影响。

### 面试追问

**循环引用会导致 UE GC 无法回收吗？**

如果两个 UObject 互相强引用，但从任何根对象都无法到达它们，通常仍可以被 GC 回收。

这也是可达性分析与普通引用计数的重要区别。

**什么是增量 GC？**

增量可达性分析可以将部分遍历工作分散到多个帧中，降低单帧停顿。启用相关机制时，需要特别关注 `TObjectPtr` 的写屏障和跨线程修改引用的问题。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/incremental-garbage-collection-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 12. 为什么 UObject 指针需要 UPROPERTY？★★★★★

错误示例。

```cpp
class UCombatComponent : public UActorComponent
{
    GENERATED_BODY()

private:

    // 普通裸指针，GC 无法通过该字段发现引用
    USkillObject* Skill;
};
```

```cpp
Skill = NewObject<USkillObject>(this);
```

如果没有其他有效强引用，`Skill` 指向的对象可能被回收。

推荐写法。

```cpp
UPROPERTY()
TObjectPtr<USkillObject> Skill;
```

当持有者可达时，GC 能够沿着这个字段发现技能对象。

### 非常容易答错的问题

**设置 Outer 后，子对象就一定不会被 GC 吗？**

不一定。

```cpp
Skill = NewObject<USkillObject>(this);
```

`Outer` 主要描述对象所属关系、命名路径等信息。单纯设置 Outer，不能保证外部对象一定通过强引用持有该对象。

**TObjectPtr 不写 UPROPERTY 是否安全？**

普通成员中的 `TObjectPtr` 本身不能保证被 GC 遍历，需要通过反射字段或其他 GC 引用收集机制建立有效引用。

**UPROPERTY 能阻止 Actor 被 Destroy 吗？**

不能。显式销毁 Actor 与普通 UObject 因不可达被 GC 回收属于不同流程。

---

## 13. 普通 C++ 类如何持有 UObject？★★★★

普通 C++ 类没有 UObject 自带的反射字段收集能力，可以使用 `FGCObject`。

```cpp
class FSkillManager : public FGCObject
{
public:

    TObjectPtr<USkillObject> Skill = nullptr;

    virtual void AddReferencedObjects(
        FReferenceCollector& Collector) override
    {
        // 主动告诉 GC 需要保留该对象
        Collector.AddReferencedObject(Skill);
    }

    virtual FString GetReferencerName() const override
    {
        return TEXT("FSkillManager");
    }
};
```

其他选择包括：

- `TStrongObjectPtr`。
- 由一个可达的 UObject 统一管理资源。
- 只观察对象时使用 `TWeakObjectPtr`。
- 特殊场景下使用 `AddToRoot`，并正确配对 `RemoveFromRoot`。

不建议大量使用 `AddToRoot` 管理普通业务对象，容易造成对象长期无法释放。

---

## 14. NewObject、SpawnActor、CreateDefaultSubobject 有什么区别？★★★★★

| 方法 | 用途 | 常见调用位置 |
|---|---|---|
| `NewObject` | 创建 UObject、运行时组件 | 游戏运行期间 |
| `SpawnActor` | 在世界中创建 Actor | 游戏运行期间 |
| `CreateDefaultSubobject` | 创建默认子对象 | UObject 构造函数 |
| `SpawnActorDeferred` | 延迟完成 Actor 构造流程 | 需要提前传入初始化参数时 |

```cpp
// 创建技能对象
USkillObject* Skill =
    NewObject<USkillObject>(this);

// 生成投射物
AProjectile* Projectile =
    GetWorld()->SpawnActor<AProjectile>(
        ProjectileClass,
        SpawnTransform
    );
```

运行时创建组件时，通常还需要处理组件注册。

```cpp
UBoxComponent* Box =
    NewObject<UBoxComponent>(this);

Box->SetupAttachment(GetRootComponent());

Box->RegisterComponent();
```

---

# 四、Gameplay 框架

## 15. Actor、Pawn、Character、Controller 有什么关系？★★★★★

| 类型 | 职责 |
|---|---|
| AActor | 世界中的基础对象 |
| APawn | 可以被控制的实体 |
| ACharacter | 带角色移动与骨骼网格等能力的 Pawn |
| AController | 控制 Pawn |
| APlayerController | 处理玩家控制相关逻辑 |
| AAIController | 处理 AI 控制相关逻辑 |
| APlayerState | 保存玩家相关状态 |

```mermaid
flowchart TD
    A["玩家输入"] --> B["PlayerController"]
    B -->|"Possess 控制"| C["Character"]
    B --> D["PlayerState"]
    C --> E["CharacterMovement"]
    C --> F["SkeletalMesh"]
    C --> G["CombatComponent"]
    C --> H["CapsuleComponent"]
```

### 为什么要将 Controller 和 Pawn 分开？

例如动作游戏中：

- 玩家控制角色 A。
- 角色 A 死亡。
- 玩家切换到角色 B。
- 玩家进入载具。
- 玩家进入观战模式。

Controller 可以继续存在，并改变所控制的实体。

```cpp
PlayerController->UnPossess();

PlayerController->Possess(NewCharacter);
```

多人游戏中的控制权切换通常由服务器执行。

---

## 16. GameMode、GameState、GameInstance 有什么区别？★★★★★

| 对比项 | GameMode | GameState | GameInstance |
|---|---|---|---|
| 主要职责 | 游戏规则 | 对局公共状态 | 游戏实例级管理 |
| 服务器 | 有 | 有 | 有 |
| 普通客户端 | 无 | 有 | 有 |
| 网络复制 | 不直接复制 | 支持 | 不自动复制 |
| 普通切换地图 | 通常重建 | 通常重建 | 通常保留 |

### 实际项目如何分配？

| 数据 | 推荐位置 |
|---|---|
| Boss 出生规则 | GameMode |
| 副本胜负判断 | GameMode |
| 副本剩余时间 | GameState |
| 当前副本阶段 | GameState |
| 玩家昵称 | PlayerState |
| 玩家对局积分 | PlayerState |
| 本地账号会话 | GameInstance 或其子系统 |
| 本地用户设置 | LocalPlayerSubsystem 等 |
| 当前角色受击状态 | Character 或战斗组件 |

### 面试追问

**客户端如何获取 GameMode 中的副本规则状态？**

由服务器 GameMode 管理规则，将客户端需要的数据写入 GameState 等可复制对象，再复制到客户端。

客户端无法直接访问服务器的 GameMode 实例。

---

## 17. Actor 生命周期是什么？★★★★★

运行时正常生成 Actor 的简化流程。

```mermaid
flowchart TD
    A["SpawnActor"] --> B["C++ 构造及属性初始化"]
    B --> C["PostActorCreated"]
    C --> D["OnConstruction / 构造脚本"]
    D --> E["PreInitializeComponents"]
    E --> F["组件初始化"]
    F --> G["PostInitializeComponents"]
    G --> H["BeginPlay"]
    H --> I["Tick"]
    I --> J["Destroy 或关卡卸载"]
    J --> K["EndPlay"]
    K --> L["后续 GC 与内存释放"]
```

从磁盘加载和 PIE 复制创建的 Actor 存在不同的初始化分支，例如 `PostLoad`。

### 每个阶段适合做什么？

| 阶段 | 推荐工作 |
|---|---|
| Constructor | 默认属性、默认组件 |
| OnConstruction | 根据编辑器配置调整外观 |
| PostInitializeComponents | 组件之间的初始化 |
| BeginPlay | 启动游戏逻辑 |
| Tick | 必要的持续更新 |
| EndPlay | 解绑事件、停止任务、释放业务资源 |
| BeginDestroy | 底层对象资源清理 |

### 面试追问

**Destroy 后是否立即释放内存？**

不会。Actor 会进入销毁流程，之后在垃圾回收等阶段完成内存释放。

**为什么推荐在 EndPlay 清理资源？**

因为关卡卸载、结束游戏和显式销毁等情况都可能触发 EndPlay，覆盖的场景更加完整。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-actor-lifecycle?utm_source=chatgpt.com)

---

## 18. UE5 Subsystem 是什么？★★★★

Subsystem（子系统）是 UE 提供的、具有自动生命周期管理能力的模块化功能对象。

| 类型 | 生命周期 | 项目应用 |
|---|---|---|
| UEngineSubsystem | 引擎级 | 全局引擎服务 |
| UGameInstanceSubsystem | 游戏实例级 | 账号、配置、资源管理 |
| UWorldSubsystem | 世界级 | 战斗管理、怪物管理 |
| ULocalPlayerSubsystem | 本地玩家级 | 输入、UI、本地玩家服务 |
| UEditorSubsystem | 编辑器级 | 编辑器工具 |

```cpp
UCLASS()
class UCombatSubsystem : public UWorldSubsystem
{
    GENERATED_BODY()

public:

    virtual void Initialize(
        FSubsystemCollectionBase& Collection) override;

    virtual void Deinitialize() override;
};
```

获取子系统。

```cpp
UCombatSubsystem* CombatSystem =
    GetWorld()->GetSubsystem<UCombatSubsystem>();
```

### 为什么不直接使用全局单例？

Subsystem 可以自动匹配世界和游戏实例的生命周期，更容易处理：

- 多世界环境。
- 多人 PIE 测试。
- 地图切换。
- 实例隔离。
- 资源释放。

---

## 19. UE 委托有哪些类型？★★★★★

| 类型 | 声明宏 | 特点 |
|---|---|---|
| 单播委托 | `DECLARE_DELEGATE` | 一个回调 |
| 多播委托 | `DECLARE_MULTICAST_DELEGATE` | 多个监听者 |
| 动态单播 | `DECLARE_DYNAMIC_DELEGATE` | 支持反射 |
| 动态多播 | `DECLARE_DYNAMIC_MULTICAST_DELEGATE` | 蓝图事件分发常用 |

### 战斗系统示例

```cpp
DECLARE_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float, // 当前生命值
    float  // 最大生命值
);
```

```cpp
FOnHealthChanged OnHealthChanged;

void UHealthComponent::SetHealth(float NewHealth)
{
    Health = FMath::Clamp(NewHealth, 0.f, MaxHealth);

    // 通知所有监听者
    OnHealthChanged.Broadcast(Health, MaxHealth);
}
```

UI 监听。

```cpp
HealthComponent->OnHealthChanged.AddUObject(
    this,
    &UMyHealthWidget::RefreshHealth
);
```

### 面试追问

| 绑定方式 | 特点 |
|---|---|
| BindRaw / AddRaw | 不跟踪普通对象生命周期 |
| BindUObject / AddUObject | 使用 UObject 弱引用机制 |
| BindSP / AddSP | 适合共享指针管理的对象 |
| BindLambda / AddLambda | 支持捕获上下文 |
| AddDynamic | 动态多播委托，目标函数需要反射支持 |

动态委托支持反射及序列化相关能力，通常比原生委托开销更大。高频纯 C++ 事件优先考虑原生委托。

---

# 五、资源管理与异步加载

## 20. 硬引用和软引用有什么区别？★★★★★

### 硬引用

```cpp
UPROPERTY(EditAnywhere)
TObjectPtr<UAnimMontage> AttackMontage;
```

持有该资源引用的资产被加载时，通常会建立相应的加载依赖。

### 软引用

```cpp
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> AttackMontage;
```

软引用能够保存资源路径，并允许按需加载，不会单凭该引用让目标资源一直驻留内存。

### 实际项目问题

假设有：

- 100 个角色。
- 每个角色 20 个技能。
- 每个技能关联动画、音效、特效。
- 每套技能资源假设为 5 MB，且互不共享。

如果全部加载：

\[
100 \times 20 \times 5 = 10000\text{ MB}
\]

约为 10 GB。

因此，在大型动作游戏中，技能配置与实际表现资源通常需要分离管理。

---

## 21. 如何实现 UE5 异步资源加载？★★★★★

使用 `FStreamableManager` 和软引用。

```cpp
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> AttackMontage;

// 保存异步加载句柄
TSharedPtr<FStreamableHandle> LoadHandle;

// 加载完成后持有资源
UPROPERTY()
TObjectPtr<UAnimMontage> LoadedMontage;
```

```cpp
void UCombatComponent::LoadAttackMontage()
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
            &UCombatComponent::OnMontageLoaded
        )
    );
}
```

```cpp
void UCombatComponent::OnMontageLoaded()
{
    // 异步完成后仍然需要检查加载是否成功
    LoadedMontage = AttackMontage.Get();

    if (IsValid(LoadedMontage))
    {
        UE_LOG(LogTemp, Log, TEXT("攻击动画加载成功"));
    }

    LoadHandle.Reset();
}
```

### 异步加载流程

```mermaid
flowchart TD
    A["读取技能配置"] --> B["获取资源软引用路径"]
    B --> C["RequestAsyncLoad"]
    C --> D["异步资源读取与加载"]
    D --> E["完成回调"]
    E --> F{"对象和请求是否仍有效"}
    F -->|是| G["持有资源并使用"]
    F -->|否| H["放弃结果或释放句柄"]
```

### 面试追问

**异步加载一定不会卡顿吗？**

仍然可能卡顿。

例如：

- UObject 创建与初始化。
- PostLoad 执行。
- 大量资源集中完成加载。
- GPU 资源上传。
- 着色器或 PSO 首次创建。
- 回调中执行大量业务逻辑。
- 某处触发同步加载或等待。

商业项目还需要处理请求取消、重复请求合并、资源切换和过期回调。

---

## 22. AssetManager 和 StreamableManager 有什么区别？★★★★★

| 对比项 | AssetManager | StreamableManager |
|---|---|---|
| 中文 | 资产管理器 | 流式加载管理器 |
| 职责 | 资产组织与加载策略 | 具体资源加载请求 |
| PrimaryAssetId | 支持 | 主要按路径请求 |
| Asset Bundle | 支持 | 执行底层加载 |
| Cook 规则 | 参与管理 | 非主要职责 |
| 异步加载 | 支持 | 支持 |

### 大型动作游戏资源设计

```mermaid
flowchart TD
    A["AssetManager"] --> B["角色主资产"]
    A --> C["关卡主资产"]
    A --> D["玩法主资产"]

    B --> E["UI 资源包"]
    B --> F["战斗资源包"]
    B --> G["展示资源包"]

    F --> H["技能动画"]
    F --> I["Niagara 特效"]
    F --> J["战斗音效"]
```

实际项目可以根据使用场景组织资源。

| 场景 | 加载资源 |
|---|---|
| 角色列表 | 头像、基础配置 |
| 角色展示 | 模型、材质、待机动画 |
| 进入战斗 | 技能动画、特效、音效 |
| 进入副本 | Boss、场景、机关 |
| 离开副本 | 释放不再使用的副本资源 |

### 面试追问

**使用软引用后，为什么打包版本仍然找不到资源？**

软引用解决的是引用与加载问题，还需要确保资产被正确 Cook（烘焙）、打包并随对应内容包发布。

---

## 23. 游戏数据配置什么时候加载？★★★★

推荐按使用范围分层。

| 阶段 | 加载内容 |
|---|---|
| 启动阶段 | 基础配置、版本信息、全局规则 |
| 登录阶段 | 玩家角色、背包、任务数据 |
| 进入地图 | 地图、怪物、掉落配置 |
| 战斗准备 | 技能参数、Buff、攻击判定 |
| 运行期间 | 非关键表现资源按需加载 |

### 如何保证客户端和服务器配置一致？

- 配置使用统一的数据源和生成流程。
- 配置具有版本号及内容摘要。
- 登录或进入副本时校验版本。
- 关键战斗计算由服务器进行。
- 热更新配置进行字段、范围、引用完整性校验。
- 已开始的战斗可以固定使用对应的配置版本。

避免战斗过程中突然修改伤害公式，使客户端预测与服务器结算产生差异。

---

# 六、GAS 与战斗系统

这是动作游戏客户端岗位最值得深入准备的部分。

## 24. GAS 是什么？有哪些核心组件？★★★★★

GAS（Gameplay Ability System，游戏能力系统）用于组织技能、属性、效果、状态标签、异步任务及网络预测等功能。

| 模块 | 全称 | 作用 |
|---|---|---|
| ASC | AbilitySystemComponent | 能力系统组件 |
| GA | GameplayAbility | 技能执行逻辑 |
| GE | GameplayEffect | 属性修改、Buff、Debuff |
| AS | AttributeSet | 属性集合 |
| GC | GameplayCue | 技能表现 |
| GameplayTag | 游戏标签 | 状态表达、条件判断 |
| AbilityTask | 能力任务 | 异步执行、事件监听 |
| AbilitySpec | 能力规格 | 已授予技能的记录 |
| PredictionKey | 预测键 | 关联客户端预测与服务器处理 |

这里的 GameplayCue 与垃圾回收 Garbage Collection 是不同概念。

### 攻击技能执行架构

```mermaid
flowchart TD
    A["玩家攻击输入"] --> B["ASC"]
    B --> C["GameplayAbility"]
    C --> D["检查标签和技能条件"]
    D --> E["提交消耗与冷却"]
    E --> F["AbilityTask 播放动画"]
    F --> G["攻击窗口与命中检测"]
    G --> H["GameplayEffect"]
    H --> I["AttributeSet 修改生命值"]
    H --> J["GameplayCue 播放表现"]
```

GAS 将技能执行、属性变化和表现进行了职责划分。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/understanding-the-unreal-engine-gameplay-ability-system?lang=en-US\&utm_source=chatgpt.com)

---

## 25. AbilitySpec 是什么？和 GameplayAbility 有什么区别？★★★★★

`FGameplayAbilitySpec` 是 ASC 中记录一项已授予技能的数据结构。

```cpp
FGameplayAbilitySpec Spec(
    AttackAbilityClass,
    5,  // 技能等级
    1,  // 输入ID
    this
);

FGameplayAbilitySpecHandle Handle =
    ASC->GiveAbility(Spec);
```

授予技能通常由服务器执行。

### AbilitySpec 保存什么？

| 字段 | 作用 |
|---|---|
| Ability | 技能定义对象，通常是技能 CDO |
| Handle | 当前授予记录的唯一句柄 |
| Level | 技能等级 |
| InputID | 输入标识 |
| SourceObject | 技能来源 |
| ActiveCount | 当前激活计数 |
| InputPressed | 输入按下状态 |

### 三者关系

```mermaid
flowchart TD
    A["GA_Attack 技能类"] --> B["技能 CDO"]
    C["角色 A 的 ASC"] --> D["AbilitySpec<br/>等级 5"]
    E["角色 B 的 ASC"] --> F["AbilitySpec<br/>等级 10"]
    D --> B
    F --> B
    D --> G["角色 A 的技能实例"]
    F --> H["角色 B 的技能实例"]
```

是否创建技能实例以及实例数量，由实例化策略决定。

### 面试追问

**为什么不直接在 GameplayAbility 的 CDO 中保存技能等级？**

因为同一个技能定义可能被多个角色共享，而每个角色的技能等级、来源、输入和激活状态可以不同。

AbilitySpec 就是用来保存这些授予层面的独立数据。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/FGameplayAbilitySpec?utm_source=chatgpt.com)

---

## 26. GAS 技能的完整生命周期是什么？★★★★★

典型调用链可以概括为：

```mermaid
flowchart TD
    A["GiveAbility 授予技能"] --> B["TryActivateAbility"]
    B --> C["InternalTryActivateAbility"]
    C --> D{"CanActivateAbility"}
    D -->|失败| E["结束激活请求"]
    D -->|成功| F["ActivateAbility"]
    F --> G["CommitAbility"]
    G --> H["AbilityTask 或技能逻辑"]
    H --> I{"正常完成或被打断"}
    I -->|正常| J["EndAbility"]
    I -->|打断| K["CancelAbility"]
    K --> J
```

### 示例

```cpp
void UGA_Attack::ActivateAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo,
    const FGameplayEventData* TriggerEventData)
{
    // 检查并提交技能消耗、冷却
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

    // 后续创建动画任务
    // 监听命中事件
    // 动画结束或中断时结束技能
}
```

### 高频追问

**CanActivateAbility 和 CommitAbility 有什么区别？**

| 方法 | 职责 |
|---|---|
| CanActivateAbility | 判断能否激活技能 |
| ActivateAbility | 执行技能逻辑 |
| CommitAbility | 再次检查并提交消耗、冷却 |
| EndAbility | 结束技能并清理相关状态 |

`CommitAbility` 需要由技能实现根据设计调用，提交时间也可以根据技能需求调整。

例如蓄力技能可以在释放成功时才结算消耗。

**忘记调用 EndAbility 会发生什么？**

- 技能可能一直处于激活状态。
- 阻塞其他技能。
- 激活期间添加的状态标签无法正常清理。
- 异步任务或事件监听可能继续存在。
- 后续技能无法正常执行。

---

## 27. ASC 放在 Character 还是 PlayerState？★★★★★

| 对比项 | Character | PlayerState |
|---|---|---|
| 生命周期 | 通常随角色实例 | 可以跨 Pawn 重生保留 |
| 实现难度 | 较低 | 较高 |
| 角色切换 | 需要转移或重建 | 更方便保留玩家状态 |
| 适用对象 | 普通怪物、独立角色 | 重生、换人、跨 Pawn 状态 |

Epic 的 Lyra 示例使用 PlayerState 持有玩家 ASC，以便处理角色重生及切换控制对象等需求。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/abilities-in-lyra-in-unreal-engine?utm_source=chatgpt.com)

### 初始化方式

```cpp
ASC->InitAbilityActorInfo(
    PlayerState, // OwnerActor，能力系统所属对象
    Character    // AvatarActor，实际执行技能的角色
);
```

### 换人动作游戏如何设计？

可以根据保留范围进行拆分。

- 玩家公共状态由 PlayerState 管理。
- 每个角色独立属性和技能由角色数据或独立 ASC 管理。
- 当前控制角色作为 Avatar。
- 换人时重新绑定输入、动画、属性监听。
- 明确区分需要保留和需要取消的技能、Buff。

如果多个角色需要同时在场独立战斗，通常需要分别维护对应角色的能力运行状态。

---

## 28. 如何设计一套完整的伤害计算系统？★★★★★

### 伤害流程

```mermaid
flowchart TD
    A["攻击命中"] --> B["检查目标有效性"]
    B --> C["无敌、闪避、格挡判断"]
    C --> D["获取攻击方和防御方属性"]
    D --> E["基础伤害计算"]
    E --> F["暴击、增伤和减伤"]
    F --> G["护盾与生命值结算"]
    G --> H["受击、削韧、死亡"]
    H --> I["飘字与受击特效"]
```

### 示例伤害公式

以下为教学公式，不代表某款商业游戏的实际公式。

\[
基础伤害=攻击力\times 技能倍率
\]

\[
防御系数=\frac{100}{100+防御力}
\]

\[
最终伤害=基础伤害\times 防御系数
\times 暴击倍率\times 增伤倍率
\]

假设：

| 属性 | 数值 |
|---|---:|
| 攻击力 | 1000 |
| 技能倍率 | 200% |
| 防御力 | 100 |
| 暴击倍率 | 150% |
| 增伤倍率 | 120% |

最终结果：

\[
1000\times2\times0.5\times1.5\times1.2
=1800
\]

### GAS 中如何实现？

- GA 负责发起攻击。
- GameplayEffectSpec 携带伤害参数。
- `SetByCaller` 传递运行时数值。
- `ExecutionCalculation` 处理复杂伤害计算。
- AttributeSet 处理生命值、护盾等属性。
- GameplayCue 触发命中表现。
- 服务器负责最终伤害结算。

---

## 29. 如何实现连招系统？★★★★★

核心机制：

- 输入缓存。
- 连招窗口。
- 取消窗口。
- 动画 Section。
- 技能状态。
- 连招关系配置。

### 连招关系

```mermaid
flowchart LR
    A["待机"] --> B["普攻一段"]
    B --> C["普攻二段"]
    C --> D["普攻三段"]
    D --> E["终结攻击"]
    B --> F["重攻击"]
    C --> F
    C --> G["闪避取消"]
    D --> G
```

### 输入缓存原理

假设普通攻击一段持续 0.8 秒。

| 时间 | 状态 |
|---|---|
| 0.00～0.20s | 攻击前摇 |
| 0.20～0.35s | 攻击生效 |
| 0.35～0.50s | 接受提前输入 |
| 0.50～0.70s | 可衔接下一段 |
| 0.70～0.80s | 攻击恢复 |

玩家在 0.4 秒按下攻击时，先记录输入，到 0.5 秒进入连招窗口后消费该输入。

```cpp
void UCombatComponent::OnAttackPressed()
{
    const double Now = GetWorld()->GetTimeSeconds();

    // 缓存本次输入
    LastAttackInputTime = Now;
    bHasAttackInput = true;

    TryConsumeAttackInput();
}
```

```cpp
void UCombatComponent::TryConsumeAttackInput()
{
    if (!bHasAttackInput || !bComboWindowOpen)
    {
        return;
    }

    const double Now = GetWorld()->GetTimeSeconds();

    if (Now - LastAttackInputTime <= 0.2)
    {
        // 消费输入，避免重复执行
        bHasAttackInput = false;

        ExecuteNextCombo();
    }
    else
    {
        bHasAttackInput = false;
    }
}
```

连招窗口打开时，也需要再次调用 `TryConsumeAttackInput()`。

### 面试追问

**为什么需要输入缓存？**

玩家很难精确地在某一动画帧按下按钮，输入缓存可以提高操作容错率，使连招更加流畅。

进一步还要考虑：

- 多种输入的优先级。
- 输入过期。
- 连招被打断。
- 闪避取消。
- 攻击速度变化。
- 网络预测失败。

---

## 30. 如何实现霸体、无敌、格挡和完美闪避？★★★★★

可以通过 GameplayTag 表达角色状态。

```cpp
State.SuperArmor     // 霸体
State.Invincible     // 无敌
State.Blocking       // 格挡
State.Dodging        // 闪避
State.Parry          // 弹反
State.Stunned        // 眩晕
State.Dead           // 死亡
```

| 状态 | 是否受伤 | 是否受击硬直 |
|---|---|---|
| 普通 | 是 | 是 |
| 霸体 | 通常是 | 通常否 |
| 无敌 | 通常否 | 通常否 |
| 格挡 | 减免或免伤 | 根据设计 |
| 完美闪避 | 通常否 | 否 |
| 弹反 | 根据设计 | 可反制攻击者 |

### 完美闪避原理

1. 玩家输入闪避。
2. 开启闪避技能。
3. 在特定时间区间添加完美闪避标签。
4. 检测到敌方攻击原本可以命中。
5. 判断是否处于有效闪避窗口。
6. 免除本次伤害。
7. 触发慢动作、反击或资源奖励。

### 面试难点

**如果角色进入无敌状态后直接关闭碰撞，还怎么判断完美闪避？**

需要保留攻击感知能力。

可以将攻击检测与最终伤害结算分离。

- 攻击检测仍然能够发现角色。
- 伤害结算检查无敌状态。
- 完美闪避系统检查攻击时间与闪避窗口。
- 根据攻击实例 ID 防止重复触发奖励。

---

# 七、动画系统与角色移动

## 31. UE5 动画系统的更新流程是什么？★★★★★

动画系统主要包含两个概念。

| 阶段 | 中文 | 作用 |
|---|---|---|
| Update | 更新 | 更新动画时间、状态机、混合权重 |
| Evaluate | 求值 | 根据动画节点计算最终骨骼姿势 |

```mermaid
flowchart TD
    A["角色移动与战斗状态"] --> B["AnimInstance 更新"]
    B --> C["状态机更新"]
    C --> D["动画节点权重计算"]
    D --> E["动画姿势求值"]
    E --> F["Pose 混合"]
    F --> G["骨骼变换更新"]
    G --> H["蒙皮与渲染"]
```

### 多线程动画

UE5 可以将满足要求的动画更新与求值工作放到工作线程。

常见优化方式：

- Thread Safe Update Animation。
- Property Access。
- Animation Fast Path。
- 减少动画蓝图 Event Graph 的复杂逻辑。
- 减少不必要的跨对象访问。
- 使用动画预算及更新频率优化。

动画蓝图事件图通常在游戏线程执行，因此大量角色的复杂事件图可能成为 CPU 瓶颈。[Epic Developer Community](https://dev.epicgames.com/documentation/de-de/unreal-engine/animation-optimization-in-unreal-engine?utm_source=chatgpt.com)

---

## 32. AnimMontage、Slot、Section、Notify 有什么区别？★★★★★

| 概念 | 中文 | 功能 |
|---|---|---|
| AnimSequence | 动画序列 | 原始骨骼动画 |
| Montage | 动画蒙太奇 | 组织和控制角色动作 |
| Slot | 插槽 | 将 Montage 接入动画图 |
| Section | 动画区段 | 控制动画段落和跳转 |
| Notify | 动画通知 | 某个时间点触发事件 |
| NotifyState | 动画通知状态 | 某段时间内维持逻辑 |

### 典型动作游戏应用

```cpp
// 播放攻击动画
AnimInstance->Montage_Play(AttackMontage);

// 跳转到第二段攻击
AnimInstance->Montage_JumpToSection(
    TEXT("Attack_02"),
    AttackMontage
);
```

### 面试追问

**Montage 播放成功，为什么角色没有表现？**

检查以下内容：

- AnimGraph 是否连接对应 Slot。
- Slot 名称和 Group 是否正确。
- 是否被其他 Montage 打断。
- 后续动画节点是否覆盖了该姿势。
- 骨骼资源是否兼容。
- 动画实例是否正确。
- 动画权重是否接近零。

---

## 33. Root Motion 是什么？如何解决滑步？★★★★★

Root Motion（根运动）通过提取动画根骨骼的位移和旋转，驱动角色运动。

### 普通移动和根运动对比

| 对比项 | 原地动画移动 | Root Motion |
|---|---|---|
| 位移来源 | 移动组件 | 动画根骨骼 |
| 适合场景 | 跑步、自由移动 | 攻击、翻滚、处决 |
| 动作匹配 | 需要速度匹配 | 动画与位移关联更直接 |
| 网络处理 | 常规移动预测 | 需要考虑根运动同步 |

### 为什么出现滑步？

假设动画原本的移动速度为：

\[
V_{Animation}=400\text{ cm/s}
\]

实际角色移动速度为：

\[
V_{Character}=600\text{ cm/s}
\]

角色实际移动得更快，脚部可能发生滑动。

解决方式包括：

- 调整动画播放倍率。
- 使用 BlendSpace 匹配速度。
- 使用 Root Motion。
- 使用 Stride Warping（步幅扭曲）。
- 使用 Foot IK（脚部逆向运动学）。
- 处理网络平滑造成的视觉误差。

示例播放倍率：

\[
PlayRate=\frac{600}{400}=1.5
\]

实际项目通常会限制倍率范围，避免动作节奏失真。

---

## 34. Motion Warping 是什么？★★★★

Motion Warping（运动扭曲）允许在指定动画窗口中调整根运动，使角色更准确地到达目标位置或朝向。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/motion-warping-in-unreal-engine?utm_source=chatgpt.com)

例如：

- 原始突刺动画移动 200 cm。
- 敌人距离角色 300 cm。
- 期望攻击结束时距离敌人 50 cm。
- 实际期望移动 250 cm。

需要在动画窗口中匹配额外的 50 cm 位移。

```cpp
MotionWarpingComponent
    ->AddOrUpdateWarpTargetFromLocation(
        TEXT("AttackTarget"),
        TargetLocation
    );
```

### 项目应用

- 近战吸附。
- 翻越障碍物。
- 处决动画对齐。
- 抓取技能。
- 双人交互动画。

### 面试追问

**目标突然移动怎么办？**

常见策略包括：

- 在技能开始时锁定目标位置。
- 在允许追踪的窗口内更新目标。
- 限制最大扭曲距离和旋转角度。
- 接近命中阶段时停止追踪。
- 保留碰撞检测，避免穿墙。

---

## 35. CharacterMovementComponent 的底层原理是什么？★★★★★

CMC（CharacterMovementComponent，角色移动组件）负责角色移动模拟、碰撞响应、移动模式及网络预测。

典型移动调用链如下，具体分支取决于网络角色与移动模式。

```mermaid
flowchart TD
    A["TickComponent"] --> B["PerformMovement"]
    B --> C["StartNewPhysics"]
    C --> D["PhysWalking"]
    C --> E["PhysFalling"]
    C --> F["PhysFlying"]
    C --> G["PhysCustom"]

    D --> H["CalcVelocity"]
    H --> I["MoveAlongFloor"]
    I --> J["碰撞与台阶处理"]
    J --> K["FindFloor"]
```

### 常用方法

| 函数 | 作用 |
|---|---|
| TickComponent | 每帧更新入口 |
| PerformMovement | 执行移动模拟 |
| StartNewPhysics | 根据移动模式执行不同逻辑 |
| PhysWalking | 地面移动 |
| PhysFalling | 空中与下落移动 |
| CalcVelocity | 计算速度 |
| FindFloor | 地面检测 |
| StepUp | 尝试跨越台阶 |
| SlideAlongSurface | 沿碰撞表面滑动 |
| PhysCustom | 自定义移动 |

### 面试追问

**为什么碰到墙壁后角色仍然可以沿墙移动？**

因为碰撞发生后，可以将剩余位移投影到碰撞平面上。

假设：

- 原始位移为 \(V\)。
- 墙面单位法线为 \(N\)。

则切向位移为：

\[
V_{slide}=V-(V\cdot N)N
\]

```cpp
FVector Slide =
    Delta - FVector::DotProduct(Delta, Normal) * Normal;
```

CMC 还会处理剩余移动时间、多次碰撞、坡面限制、两墙夹角等情况。

---

## 36. 如何实现冲刺、攀爬、滑翔等自定义移动？★★★★

常见方式有：

| 方案 | 适合场景 |
|---|---|
| 修改速度 | 简单加速 |
| LaunchCharacter | 击飞、跳跃 |
| Root Motion | 固定攻击位移 |
| Root Motion Source | 程序控制的特殊位移 |
| MOVE_Custom | 攀爬、滑翔、特殊运动模式 |

### 自定义移动模式

```cpp
enum class ECustomMovementMode : uint8
{
    Climbing,
    Gliding,
    Dash
};
```

```cpp
void UMyMovementComponent::PhysCustom(
    float DeltaTime,
    int32 Iterations)
{
    switch (
        static_cast<ECustomMovementMode>(
            CustomMovementMode))
    {
        case ECustomMovementMode::Climbing:
            PhysClimbing(DeltaTime, Iterations);
            break;

        case ECustomMovementMode::Gliding:
            PhysGliding(DeltaTime, Iterations);
            break;

        default:
            Super::PhysCustom(DeltaTime, Iterations);
            break;
    }
}
```

多人游戏中还要考虑：

- 自定义移动输入的网络传输。
- SavedMove 是否保存相关状态。
- 客户端预测。
- 服务器重新模拟。
- 纠正后的移动回放。
- 移动合并条件。

---

# 八、物理碰撞与攻击检测

## 37. Trace、Sweep、Overlap 有什么区别？★★★★★

| 类型 | 中文解释 | 使用场景 |
|---|---|---|
| LineTrace | 射线检测 | 射击、视线检测 |
| SphereSweep | 球体扫掠 | 武器轨迹、攻击检测 |
| BoxSweep | 盒体扫掠 | 范围攻击 |
| CapsuleSweep | 胶囊体扫掠 | 角色移动检测 |
| Overlap | 重叠查询 | 范围技能、AOE |

### Sweep 与 Overlap 的区别

Overlap 判断某个位置是否存在重叠对象。

Sweep 检测一个形状沿路径移动过程中是否与其他物体接触。

高速物体通常需要考虑连续路径检测。

---

## 38. 如何避免高速武器攻击漏判？★★★★★

假设一把剑的剑尖速度为 3000 cm/s。

游戏帧率为 30 FPS。

每帧剑尖移动：

\[
3000 \div 30 =100\text{ cm}
\]

如果只检测当前帧剑尖位置，可能直接穿过宽度只有几十厘米的敌人。

### 推荐方案

- 在刀柄、刀身、刀尖设置多个 Socket。
- 保存上一帧各采样点的位置。
- 对上一帧和当前帧执行 Sphere Sweep。
- 高速旋转时增加中间姿势采样。
- 按攻击实例和目标进行去重。

```cpp
TArray<FHitResult> Hits;

FCollisionQueryParams Params;
Params.AddIgnoredActor(GetOwner());

// 从上一帧剑尖位置扫掠到当前帧位置
GetWorld()->SweepMultiByChannel(
    Hits,
    PreviousTipLocation,
    CurrentTipLocation,
    FQuat::Identity,
    ECC_GameTraceChannel1,
    FCollisionShape::MakeSphere(8.f),
    Params
);

for (const FHitResult& Hit : Hits)
{
    AActor* Target = Hit.GetActor();

    if (!IsValid(Target))
    {
        continue;
    }

    if (HitActors.Contains(Target))
    {
        continue;
    }

    // 本次攻击已经命中过该目标
    HitActors.Add(Target);

    ApplyHit(Target);
}
```

### 高频易错点

`SweepMultiByChannel` 通常只返回第一个阻挡命中之前的重叠结果，以及最近的阻挡结果。

同时，其返回值表示是否存在阻挡命中。如果所有目标都配置为 Overlap，返回值可能为 false，而结果数组中依然存在有效目标。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/UWorld/SweepMultiByChannel?application_version=5.5\&utm_source=chatgpt.com)

所以实现一刀命中多个敌人时，必须设计好碰撞通道及响应规则。

### 进一步追问

**剑尖从左侧旋转到右侧，直接连接两个位置做 Sweep 就一定准确吗？**

不能保证。

剑尖实际经过的是弧线，前后两帧位置直接连接形成弦，会遗漏弧线与弦之间覆盖的区域。

可以根据旋转角度、武器长度、移动距离进行自适应子步采样。

---

## 39. 如何避免一次攻击重复命中敌人？★★★★★

为每个攻击窗口维护命中记录。

```cpp
TSet<TWeakObjectPtr<AActor>> HitActors;
```

```cpp
void UCombatComponent::BeginAttackWindow()
{
    HitActors.Reset();
}
```

在单段攻击中，已命中的敌人不再重复结算。

对于多段技能，可以使用更细粒度的记录。

| AttackID | HitIndex | TargetID |
|---|---|---|
| 1001 | 1 | EnemyA |
| 1001 | 1 | EnemyB |
| 1001 | 2 | EnemyA |

实际项目需要区分：

- 一次技能只能命中一次。
- 每个攻击段可以命中一次。
- 每隔 0.2 秒可以命中一次。
- 每个身体部位独立命中。
- 网络重发造成的重复结算。

---

## 40. 物理碰撞检测有哪些阶段？★★★★

通常可以分为三个主要阶段。

```mermaid
flowchart TD
    A["场景中的所有碰撞体"] --> B["Broad Phase 粗检测"]
    B --> C["潜在碰撞对象对"]
    C --> D["Narrow Phase 精检测"]
    D --> E["接触点与法线"]
    E --> F["Solver 约束求解"]
    F --> G["速度和位置更新"]
```

| 阶段 | 常见算法 | 作用 |
|---|---|---|
| Broad Phase | AABB Tree、空间哈希、SAP | 快速排除不可能碰撞的对象 |
| Narrow Phase | SAT、GJK、EPA | 精确判断相交、距离和穿透 |
| Solver | 迭代约束求解 | 处理物理响应 |

### 面试追问

**为什么不能让所有物体两两进行精确碰撞检测？**

假设有一万个物体。

需要检测的组合数量为：

\[
\frac{10000\times9999}{2}
=49,995,000
\]

每帧接近 5000 万对，因此需要通过空间加速结构减少候选对象数量。

---

# 九、网络同步

## 41. 帧同步和状态同步有什么区别？★★★★★

| 对比项 | 帧同步 | 状态同步 |
|---|---|---|
| 主要同步内容 | 输入、操作指令 | 位置、属性、状态等 |
| 客户端模拟 | 通常要求一致 | 可以存在差异 |
| 确定性要求 | 高 | 相对较低 |
| 网络带宽 | 输入规模小时较低 | 取决于状态数量及压缩策略 |
| 误差处理 | 校验、回滚、重新模拟 | 纠正、插值、重新模拟 |
| 常见场景 | RTS、格斗等 | MMO、射击、多人动作 |

### 动作游戏为什么经常使用状态同步？

- 复杂物理模拟较难保证跨平台完全确定性。
- 开放世界对象数量较多。
- 不同客户端的相关对象集合不同。
- 服务器需要掌握重要战斗状态。
- 玩家可能中途加入。

UE 常规 Actor 网络复制和 CMC 属于服务器权威状态同步体系，同时结合客户端预测等技术。

---

## 42. UE5 Actor 网络复制原理是什么？★★★★★

传统 Actor 复制架构可以简化为：

```mermaid
flowchart TD
    A["服务器 World"] --> B["NetDriver 网络驱动"]
    B --> C["NetConnection 玩家连接"]
    C --> D["ActorChannel 对象通道"]
    D --> E["属性变化与序列化"]
    E --> F["网络数据包"]
    F --> G["客户端接收"]
    G --> H["更新对象与 OnRep"]
```

### 核心概念

| 类型 | 职责 |
|---|---|
| NetDriver | 管理网络通信和复制 |
| NetConnection | 表示网络连接 |
| ActorChannel | 传统复制中管理 Actor 相关数据 |
| Replication | 属性及对象状态复制 |
| Relevancy | 判断对象对连接是否相关 |
| Dormancy | 降低不活跃对象的复制开销 |
| Replication Graph | 优化大规模 Actor 复制筛选 |
| Iris | UE 提供的另一套复制系统 |

上图描述传统复制路径，启用 Iris 后不能完全套用传统 ActorChannel 的内部流程。

---

## 43. RPC 和属性复制有什么区别？★★★★★

| 对比项 | RPC | 属性复制 |
|---|---|---|
| 主要用途 | 传递操作或事件 | 同步持续状态 |
| 示例 | 请求释放技能 | 当前生命值 |
| 中途加入 | 通常不会收到历史事件 | 可以获得当前可复制状态 |
| 调用方向 | Server、Client、Multicast | 常规情况下服务器到客户端 |
| 中间变化 | 每次调用独立处理 | 中间值可能被合并 |

### 属性复制示例

```cpp
UPROPERTY(ReplicatedUsing = OnRep_Health)
float Health = 100.f;

UFUNCTION()
void OnRep_Health();
```

```cpp
void AMyCharacter::GetLifetimeReplicatedProps(
    TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);

    DOREPLIFETIME(AMyCharacter, Health);
}
```

```cpp
void AMyCharacter::OnRep_Health()
{
    // 客户端刷新血条
    RefreshHealthUI();
}
```

还需要确保 Actor 开启复制。

### RPC 示例

```cpp
UFUNCTION(Server, Reliable)
void ServerRequestAttack(int32 SkillID);
```

```cpp
void AMyCharacter::ServerRequestAttack_Implementation(
    int32 SkillID)
{
    // 服务器校验技能合法性
    if (!CanUseSkill(SkillID))
    {
        return;
    }

    ExecuteSkill(SkillID);
}
```

### 高频追问

**服务器把 HP 从 100 改为 90，再改为 80，客户端一定会收到两次变化吗？**

不一定。两次变化可能发生在同一个复制周期，客户端只收到最终的 80。

**不同属性的 OnRep 调用顺序是否固定？**

不应该依赖不同属性通知的固定执行顺序。如果多个属性必须作为整体使用，可以封装在同一个复制结构体中，或设计统一的状态处理机制。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/replicated-object-execution-order-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 44. Reliable 和 Unreliable RPC 有什么区别？★★★★★

| 类型 | 特点 | 使用场景 |
|---|---|---|
| Reliable | 提供可靠传输和相应顺序保证 | 低频重要请求 |
| Unreliable | 允许丢失 | 高频、可被后续数据覆盖的事件 |

### 为什么不能全部使用 Reliable？

- 丢包时需要重传。
- 可能造成可靠消息队列积压。
- 后续可靠消息可能被阻塞。
- 高频调用可能导致连接异常。
- 已经过期的数据仍然消耗带宽。

### 面试追问

**客户端可以直接调用敌人 Actor 上的 Server RPC 吗？**

一般不可以。

客户端通常需要通过自己拥有的 Actor 或其符合复制要求的组件发送 Server RPC。

例如通过自己的 Character 或 PlayerController 发送攻击请求，然后由服务器验证目标及执行结果。

---

## 45. UE5 客户端移动预测原理是什么？★★★★★

这是中高级 UE5 网络面试重点。

### 完整流程

```mermaid
sequenceDiagram
    participant C as 本地客户端
    participant S as 服务器
    participant O as 其他客户端

    C->>C: 获取输入并预测移动
    C->>C: 保存 FSavedMove
    C->>S: ServerMovePacked
    S->>S: 重新模拟并校验移动

    alt 结果在允许误差内
        S-->>C: 确认移动
    else 误差超过阈值
        S-->>C: 返回权威纠正
        C->>C: 恢复到纠正状态
        C->>C: 回放未确认移动
    end

    S-->>O: 复制角色状态
    O->>O: 网络平滑
```

### 核心数据结构

| 类型或方法 | 作用 |
|---|---|
| FSavedMove_Character | 保存预测移动 |
| FNetworkPredictionData_Client_Character | 客户端移动预测数据 |
| ReplicateMoveToServer | 执行并发送预测移动 |
| ServerMovePacked | 传输打包后的移动信息 |
| PerformMovement | 执行移动模拟 |
| ClientUpdatePositionAfterServerUpdate | 处理服务器更新后的重新模拟 |
| SmoothCorrection | 处理网络平滑相关纠正 |

### 数值示例

假设客户端已执行三次移动。

| 移动编号 | 客户端预测位置 |
|---|---:|
| Move1 | 8 |
| Move2 | 10 |
| Move3 | 12 |

服务器发现 Move2 实际应该为 9.5。

客户端收到纠正后：

1. 恢复到 Move2 的权威状态 9.5。
2. 删除已经确认的历史移动。
3. 重新执行尚未确认的 Move3。
4. 假设 Move3 依然移动 2，最终位置为 11.5。

因此，当前位置不会简单地一直停留在 9.5。

重新模拟时还需要使用对应历史移动的必要状态，否则速度 Buff、冲刺参数等发生变化后，回放结果可能产生新的误差。[Epic Developer Community](https://dev.epicgames.com/community/learning/tutorials/ywD1/unreal-engine-best-practices-for-networked-movement-abilities?utm_source=chatgpt.com)

---

## 46. 逻辑位置和视觉位置不一致时，攻击判定使用哪个？★★★★★

例如：

- 服务器权威位置为 9.5。
- 客户端视觉模型仍然显示在 10。
- 客户端经过移动回放后，当前预测位置还可能进一步变化。

应当根据功能区分数据来源。

| 功能 | 使用数据 |
|---|---|
| 服务器移动碰撞 | 服务器权威碰撞体 |
| 本地移动预测 | 客户端预测碰撞体 |
| 角色渲染 | 平滑后的视觉模型 |
| 本地攻击特效 | 视觉骨骼位置 |
| 最终伤害结算 | 服务器认可的战斗判定状态 |
| 延迟补偿 | 服务器验证后的历史状态 |

### 面试重点

视觉模型的平滑偏移不能直接作为最终权威攻击依据。

如果要求武器骨骼命中，还需要确保服务器具备有效的骨骼姿势数据、攻击轨迹数据或相应的简化判定模型。

---

## 47. GAS PredictionKey 是什么？★★★★★

PredictionKey（预测键）用于关联客户端预测操作与服务器处理结果。

```mermaid
sequenceDiagram
    participant C as 客户端 GAS
    participant S as 服务器 GAS

    C->>C: 生成 PredictionKey
    C->>C: 预测激活技能
    C->>C: 播放动画和预测表现
    C->>S: 发送激活请求与预测键
    S->>S: 检查冷却、消耗、状态

    alt 激活成功
        S-->>C: 确认及复制权威结果
        C->>C: 协调预测效果与权威效果
    else 激活失败
        S-->>C: 拒绝预测
        C->>C: 清理相关预测效果
    end
```

### 和 CMC 的移动预测有什么区别？

| 对比项 | GAS 预测 | CMC 预测 |
|---|---|---|
| 预测对象 | 技能和支持的相关效果 | 角色移动 |
| 核心标识 | PredictionKey | 移动时间戳等 |
| 历史记录 | 预测操作与关联效果 | SavedMove |
| 纠正方式 | 确认、拒绝、协调效果 | 恢复状态并重新模拟 |

PredictionKey 无法自动撤销所有业务代码。

例如预测过程中生成的普通 Actor、任意修改的变量、手动播放且未纳入预测管理的特效，仍需要自行设计清理机制。

---

## 48. 如何实现服务器延迟补偿？★★★★

假设某玩家 RTT（往返延迟）为 100 ms。

客户端攻击时看到敌人在位置 A，服务器收到请求时，敌人已经移动到了 B。

一种常见方案是服务器历史状态回溯。

1. 服务器定期保存角色碰撞体历史。
2. 客户端发送攻击请求及相关时间信息。
3. 服务器结合时间同步与延迟估计确定判定时刻。
4. 在允许的历史时间范围内恢复或查询历史碰撞状态。
5. 执行命中检测。
6. 恢复当前状态或使用独立历史查询场景。
7. 服务器结算结果。

### 需要保存什么？

- 角色位置。
- 旋转。
- 胶囊体尺寸。
- 身体部位碰撞盒。
- 必要的无敌、闪避及防御状态。
- 时间戳。

### 面试难点

不能完全信任客户端提交的攻击时间，需要限制回溯范围，并考虑网络抖动、客户端插值延迟、移动障碍物以及攻击者与防守者之间的公平性。

---

# 十、渲染与图形学

## 49. UE5 一帧画面是如何渲染出来的？★★★★★

简化的传统栅格化渲染流程如下。

```mermaid
flowchart TD
    A["Game Thread 游戏逻辑"] --> B["Render Thread 渲染组织"]
    B --> C["可见性判断和绘制准备"]
    C --> D["深度预处理等 Pass"]
    D --> E["Base Pass"]
    E --> F["光照与阴影处理"]
    F --> G["透明物体"]
    G --> H["后处理与抗锯齿"]
    H --> I["UI 合成"]
    I --> J["Present 显示"]
```

实际 UE5 渲染还涉及 RDG、Nanite、Lumen、Virtual Shadow Maps 等系统，每个渲染路径和项目配置会改变具体 Pass 顺序。

### 常见线程

| 线程 | 职责 |
|---|---|
| Game Thread | 游戏逻辑、Actor、组件更新 |
| Render Thread | 构建和组织渲染工作 |
| RHI Thread | 在启用时处理底层图形接口命令 |
| GPU | 执行图形及计算任务 |

---

## 50. 前向渲染和延迟渲染有什么区别？★★★★★

| 对比项 | 前向渲染 | 延迟渲染 |
|---|---|---|
| 光照计算 | 几何绘制着色时计算 | 先写 GBuffer，再进行光照计算 |
| GBuffer | 通常不依赖完整 GBuffer | 通常需要 |
| 多动态光源 | 取决于光源筛选方案 | 通常更易组织 |
| 显存带宽 | 通常较低 | GBuffer 开销较大 |
| MSAA | 支持较好 | 常规延迟路径较难支持 |
| 透明物体 | 适合 | 通常需要额外前向处理 |

### GBuffer 存储什么？

典型内容包括：

- BaseColor，基础颜色。
- Normal，法线。
- Roughness，粗糙度。
- Metallic，金属度。
- Specular，镜面反射参数。
- Shading Model，着色模型信息。

具体布局根据平台和引擎版本变化。

### 面试追问

**为什么延迟渲染适合大量动态光源？**

因为几何表面信息已经写入 GBuffer，可以在后续光照阶段对可见表面进行光照计算，并结合屏幕分块、光源范围等机制减少无关计算。

---

## 51. Early-Z 和 Hi-Z 有什么区别？★★★★

| 类型 | 中文 | 原理 |
|---|---|---|
| Early-Z | 提前深度测试 | 尽可能在昂贵的片元着色前进行深度判断 |
| Late-Z | 后期深度测试 | 在片元着色之后进行深度测试 |
| Hi-Z | 层次深度 | 利用分层深度信息批量排除不可见区域 |

### Early-Z 的作用

假设一面墙完全挡住了后面的怪物。

如果深度条件和渲染状态允许，怪物被遮挡的片元可以提前被排除，从而减少着色器计算。

### Hi-Z 的作用

通过构建层次化深度数据，可以对大块区域或物体进行保守遮挡判断，减少逐个样本测试的开销。

### 面试追问

**Early-Z 剔除的是像素还是片元？**

更严谨的表达是对光栅化产生的片元或覆盖样本执行提前深度测试，可能避免对应的片元着色工作。

硬件内部还可能以 Quad、Tile 等粒度进行处理。

---

## 52. PBR 的基本原理是什么？★★★★

PBR（Physically Based Rendering，基于物理的渲染）使用物理启发的材质和光照模型模拟光与表面的交互。

常用微表面 BRDF 模型中，镜面反射项为：

\[
f_s=
\frac{D\cdot F\cdot G}
{4(N\cdot L)(N\cdot V)}
\]

| 参数 | 中文 | 作用 |
|---|---|---|
| D | 法线分布函数 | 描述微表面法线分布 |
| F | 菲涅尔项 | 描述不同角度的反射比例 |
| G | 几何遮蔽项 | 描述微表面遮挡 |
| N | 法线 | 表面朝向 |
| L | 光照方向 | 指向光源 |
| V | 观察方向 | 指向观察者 |

### 高频追问

**粗糙度越高为什么高光越模糊？**

因为微表面法线分布更加分散，反射能量分布到更大的方向范围内，高光区域变宽。

**为什么纯金属通常没有普通漫反射项？**

可见光与导体表面交互时，主要表现为带有材料颜色特征的镜面反射，进入材料内部的光通常会被较快吸收。

---

# 十一、多线程与性能优化

## 53. UE5 有哪些主要线程？★★★★★

| 线程 | 主要职责 |
|---|---|
| Game Thread | Gameplay、蓝图、对象逻辑 |
| Render Thread | 渲染数据准备 |
| RHI Thread | 图形 API 命令处理 |
| Worker Thread | 并行任务 |
| Async Loading Thread | 异步资源加载相关工作 |
| Audio Thread | 音频相关工作 |

### 为什么需要多线程？

假设：

- 游戏逻辑需要 8 ms。
- 渲染准备需要 6 ms。
- GPU 绘制需要 10 ms。

串行执行可能需要：

\[
8+6+10=24\text{ ms}
\]

流水线并行后，在没有额外同步瓶颈的理想情况下，稳定吞吐量更接近最慢的阶段：

\[
\max(8,6,10)=10\text{ ms}
\]

这里描述的是吞吐量，输入到画面显示的总延迟仍可能跨越多个阶段。

---

## 54. 为什么不能随意在子线程操作 UObject？★★★★★

因为大量 UObject 及 Gameplay API 默认依赖游戏线程环境。

子线程直接操作可能遇到：

- 数据竞争。
- UObject 正在被销毁。
- GC 引用关系变化。
- 容器同时读写。
- 世界状态正在更新。
- 组件注册和渲染状态不一致。

### 推荐模式

```cpp
// 游戏线程准备纯数据快照
TArray<float> InputData = DamageValues;

TWeakObjectPtr<UCombatComponent> WeakThis(this);

Async(EAsyncExecution::ThreadPool,
    [InputData = MoveTemp(InputData), WeakThis]()
    {
        float Result = 0.f;

        // 子线程只计算独立数据
        for (float Value : InputData)
        {
            Result += Value;
        }

        AsyncTask(ENamedThreads::GameThread,
            [WeakThis, Result]()
            {
                if (UCombatComponent* Component =
                    WeakThis.Get())
                {
                    // 回到游戏线程提交结果
                    Component->ApplyResult(Result);
                }
            });
    });
```

实际项目还需要检查任务版本，避免旧计算结果覆盖新的业务状态。

---

## 55. UE5 游戏卡顿如何定位？★★★★★

这是性能优化面试最常问的问题之一。

### 第一步，确定瓶颈

```text
stat fps
stat unit
stat game
stat gpu
stat rhi
stat memory
```

`stat unit` 可以查看 Frame、Game、Draw、GPU 等关键耗时。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/stat-commands-in-unreal-engine?utm_source=chatgpt.com)

假设结果如下。

| 指标 | 场景 A | 场景 B | 场景 C |
|---|---:|---:|---:|
| Game | 25 ms | 7 ms | 8 ms |
| Draw | 8 ms | 23 ms | 8 ms |
| GPU | 10 ms | 10 ms | 28 ms |
| 初步判断 | 游戏线程 | 渲染线程 | GPU |

### 第二步，使用专业工具

| 工具 | 用途 |
|---|---|
| Unreal Insights | CPU、线程、任务与加载分析 |
| GPU Visualizer | GPU 各渲染阶段耗时 |
| RenderDoc | 渲染帧分析 |
| Memory Insights | 内存分配与调用栈 |
| MemReport | 内存分类统计 |
| Reference Viewer | 资产依赖关系 |
| Size Map | 资产及依赖大小分析 |

### 第三步，定位具体原因

```mermaid
flowchart TD
    A["帧率下降或卡顿"] --> B["stat unit"]
    B --> C["Game 高"]
    B --> D["Draw 高"]
    B --> E["GPU 高"]
    B --> F["偶发尖峰"]

    C --> G["Tick、AI、动画、碰撞"]
    D --> H["绘制准备、可见性、提交"]
    E --> I["阴影、材质、透明、后处理"]
    F --> J["GC、加载、PSO、线程等待"]
```

还需要排除锁帧、垂直同步以及跨线程等待造成的统计误导。

---

## 56. 上万只怪物同屏如何优化？★★★★★

核心思路是根据重要性对怪物进行分级模拟。

### 逻辑分级

以下参数仅作为设计示例。

| 级别 | 距离 | 更新策略 |
|---|---|---|
| L0 | 0～15 m | 完整战斗逻辑 |
| L1 | 15～40 m | 降低 AI 决策频率 |
| L2 | 40～80 m | 简化移动与动画 |
| L3 | 80～150 m | 群体模拟、低频更新 |
| L4 | 更远 | 休眠或数据化管理 |

### 各模块优化方案

| 模块 | 优化方式 |
|---|---|
| Actor | 减少完整 Actor 数量 |
| AI | 分帧决策、降低感知频率 |
| 移动 | 简化 CMC、群体移动 |
| 动画 | URO、动画预算、动画共享 |
| 渲染 | LOD、实例化、VAT |
| 碰撞 | 关闭无关碰撞、简化碰撞体 |
| 寻路 | 分批请求、流场寻路 |
| 数据 | Mass Entity、连续数据布局 |
| 网络 | 相关性筛选、降低复制频率 |
| 特效 | 数量预算、距离裁剪 |

### 面试加分点

把单位按表现与逻辑需求拆开。

```mermaid
flowchart TD
    A["10000 个逻辑单位"] --> B["近距离战斗单位"]
    A --> C["中距离简化单位"]
    A --> D["远距离群体单位"]

    B --> E["完整 Actor 和技能系统"]
    C --> F["简化移动与低频动画"]
    D --> G["数据模拟和实例化表现"]
```

避免让全部一万个单位同时运行完整 Character、CMC、行为树、骨骼动画和复杂碰撞。

---

## 57. 如何实现对象池？有哪些问题？★★★★★

对象池通过复用已有对象，降低重复创建、销毁和垃圾回收开销。

适合高频出现的：

- 子弹。
- 投射物。
- 伤害飘字。
- 临时特效。
- 部分重复生成的怪物。

### 回收示例

```cpp
void AProjectile::ReturnToPool()
{
    // 隐藏对象
    SetActorHiddenInGame(true);

    // 关闭碰撞
    SetActorEnableCollision(false);

    // 关闭 Actor Tick
    SetActorTickEnabled(false);

    // 停止移动
    ProjectileMovement->StopMovementImmediately();
    ProjectileMovement->Deactivate();

    // 清理计时器
    GetWorldTimerManager().ClearAllTimersForObject(this);

    // 清理命中记录
    HitActors.Reset();
}
```

重新激活时还需要恢复组件状态、初始速度、位置、寿命、所有者和业务数据。

### 面试追问

**对象池一定能提高性能吗？**

不一定。

对象池可能产生：

- 长期内存占用。
- 隐藏对象仍然执行组件 Tick。
- 上一次使用的状态没有清理。
- 委托重复绑定。
- 异步回调作用到已复用对象。
- 网络对象复用时产生旧状态问题。

需要通过性能分析确认创建销毁确实是瓶颈。

---

## 58. 为什么技能第一次释放会卡顿？★★★★★

这是动作游戏中非常典型的实际项目问题。

| 原因 | 解决方式 |
|---|---|
| 动画首次加载 | 战斗前异步预加载 |
| Niagara 首次初始化 | 预热、复用、预算控制 |
| 材质和纹理首次加载 | 资源预加载 |
| PSO 首次创建 | PSO Precaching、缓存 |
| 大量 Actor 生成 | 对象池、提前初始化 |
| 同步加载依赖 | 排查硬引用和加载调用栈 |
| 音效资源首次使用 | 音频资源预加载 |
| GC 恰好触发 | 降低对象分配压力 |

### PSO 是什么？

PSO（Pipeline State Object，图形管线状态对象）描述一组 GPU 图形管线状态，例如：

- Shader 着色器。
- 混合状态。
- 深度模板状态。
- 光栅化状态。
- 渲染目标格式。

即使资源已经加载，在部分图形 API 和平台上，首次创建特定管线组合仍可能造成卡顿。

Unreal Insights 可以辅助排查 PSO 预缓存遗漏或完成过晚的问题。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine?utm_source=chatgpt.com)

---

# 十二、UI、AI 与项目架构

## 59. UMG 如何优化？MVC 和 MVVM 有什么区别？★★★★

### UMG 常见性能问题

- Widget 数量过多。
- 层级嵌套过深。
- 每帧执行复杂 Tick。
- 大量轮询式属性绑定。
- 频繁创建和销毁 Widget。
- 布局、绘制缓存频繁失效。
- 大量透明 UI 造成 Overdraw。

### 常见优化

| 方法 | 作用 |
|---|---|
| 事件驱动 | 数据变化时更新 UI |
| Invalidation | 缓存不经常变化的界面信息 |
| Retainer Box | 将部分 UI 渲染到纹理并控制更新 |
| ListView | 虚拟化列表，复用可见项 |
| Widget Pool | 复用高频创建的 Widget |
| MVVM | 分离显示数据和业务逻辑 |

Epic 官方也建议减少复杂属性绑定，并合理使用 UI 失效缓存。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/optimization-guidelines-for-umg-in-unreal-engine?utm_source=chatgpt.com)

### MVC 与 MVVM

| 对比项 | MVC | MVVM |
|---|---|---|
| Model | 数据模型 | 数据模型 |
| View | 用户界面 | 用户界面 |
| 中间层 | Controller | ViewModel |
| 更新方式 | 控制器协调 | 数据绑定和变更通知 |
| 适用场景 | 传统交互逻辑 | 数据驱动的复杂 UI |

### 战斗血条案例

```mermaid
flowchart LR
    A["AttributeSet 生命值变化"] --> B["属性变化事件"]
    B --> C["Health ViewModel"]
    C --> D["血条 Widget"]
    C --> E["生命值文本"]
```

角色生命值发生变化时通知 UI，无需每帧主动查询角色生命值。

---

## 60. 如何设计一套大型动作游戏的客户端战斗架构？★★★★★

这道题属于中高级岗位的综合架构题。

面试官通常希望了解你是否能够将各个系统组织起来，并处理模块之间的依赖。

### 推荐整体架构

```mermaid
flowchart TD
    A["玩家输入 / AI 决策"] --> B["战斗指令系统"]
    B --> C["技能与状态管理 GAS"]

    C --> D["动画系统"]
    C --> E["角色移动系统"]
    C --> F["攻击判定系统"]

    D --> G["攻击窗口与取消窗口"]
    G --> F

    F --> H["伤害结算系统"]
    H --> I["属性与状态系统"]
    H --> J["受击与死亡系统"]

    I --> K["UI 表现"]
    J --> L["动画、音效、特效"]

    M["数据配置与资源管理"] --> C
    N["网络预测与服务器校验"] --> C
    N --> H
```

### 模块职责划分

| 模块 | 推荐实现 | 主要职责 |
|---|---|---|
| 输入系统 | Enhanced Input | 输入采集、映射 |
| 输入缓存 | CombatInputComponent | 提前输入、指令消费 |
| 技能系统 | GAS | 技能生命周期 |
| 属性系统 | AttributeSet | 生命、攻击、防御 |
| 状态系统 | GameplayTag | 霸体、无敌、硬直 |
| 动画系统 | AnimInstance、Montage | 动作表现 |
| 位移系统 | CMC、Root Motion | 冲刺、击飞、移动 |
| 攻击检测 | HitDetectionComponent | 武器轨迹、范围检测 |
| 伤害系统 | GE、ExecutionCalculation | 数值计算 |
| 表现系统 | GameplayCue、Niagara | 特效、音效 |
| 资源系统 | AssetManager | 异步加载与释放 |
| 网络系统 | Replication、Prediction | 状态同步与校验 |
| AI 系统 | Behavior Tree、StateTree | 行为决策 |

### 实际战斗流程

假设玩家使用三段斩。

1. Enhanced Input 接收到攻击输入。
2. 输入缓存系统记录攻击指令。
3. ASC 判断当前是否能够使用攻击技能。
4. GA 激活，检查状态和资源消耗。
5. 客户端预测播放攻击 Montage。
6. CMC 处理攻击位移。
7. 动画进入攻击有效窗口。
8. 攻击检测系统执行武器扫掠。
9. 服务器校验命中目标、技能阶段和攻击合法性。
10. 伤害系统计算伤害、护盾和削韧。
11. 目标进入受击、霸体或死亡处理流程。
12. GameplayCue 播放命中特效与音效。
13. 属性复制通知客户端刷新血条。
14. 连招窗口消费下一次输入。
15. 技能结束，清理攻击状态和临时任务。

### 面试加分点

一个成熟的战斗系统还需要考虑：

- 技能被中断后所有状态能否正确恢复。
- 攻击窗口是否随动画倍速变化。
- 同一攻击是否会重复结算。
- 客户端预测失败是否能够恢复。
- 服务器没有渲染骨骼时如何检测攻击。
- 弱网环境下如何保证打击反馈。
- 技能资源加载失败如何降级。
- 配置修改后是否需要重新编译代码。
- 大量敌人同时战斗时的性能预算。
- 战斗日志、回放及问题定位能力。

---

# 十三、中高级岗位常见综合追问题

下面这些题目更容易区分初级与中高级开发人员。

| 面试题 | 核心考察点 |
|---|---|
| 为什么游戏运行半小时后内存持续增长？ | 引用链、资源句柄、对象池、内存分析 |
| 为什么角色偶尔无法释放技能？ | GAS 生命周期、标签、异步任务 |
| 为什么切换角色后还保留上一角色的 Buff？ | ASC 生命周期、Avatar 切换、效果清理 |
| 为什么客户端命中了敌人，服务器却没有？ | 网络延迟、骨骼刷新、历史回溯 |
| 为什么翻滚结束后角色突然拉回？ | CMC 预测、移动模式、SavedMove |
| 为什么服务器攻击检测位置不准确？ | 骨骼刷新、Socket、Tick 顺序 |
| 为什么低帧率下近战攻击容易漏判？ | 扫掠、弧形轨迹、子步采样 |
| 为什么动画播放速度越快越容易出现问题？ | 时间窗口、通知、采样精度 |
| 为什么技能首次释放卡顿，第二次正常？ | 资源加载、PSO、初始化 |
| 为什么关闭 Actor Tick 后仍然很耗性能？ | 组件 Tick、动画、物理、渲染 |
| 为什么异步加载完成后偶发崩溃？ | UObject 生命周期、悬空指针 |
| 为什么使用软引用后内存仍然降不下来？ | 其他硬引用、加载句柄、GC |
| 为什么 TMap 查找有时比 TArray 慢？ | Cache、哈希、数据规模 |
| 为什么服务器 CPU 很高但 GPU 很低？ | AI、网络、碰撞、骨骼更新 |
| 如何保证热更新后客户端与服务器一致？ | 配置版本、兼容性、权威校验 |

---

# 十四、建议重点阅读的 UE5 源码

如果目标是中高级动作游戏客户端岗位，建议重点阅读下面这些源码文件。

| 源码文件 | 主要内容 | 优先级 |
|---|---|---|
| `Object.h` | UObject 基础 | ★★★★★ |
| `Class.h` | UClass、反射、CDO | ★★★★★ |
| `UObjectGlobals.cpp` | UObject 创建流程 | ★★★★★ |
| `GarbageCollection.cpp` | GC 可达性分析 | ★★★★★ |
| `Actor.cpp` | Actor 生命周期 | ★★★★★ |
| `ActorComponent.cpp` | 组件注册和生命周期 | ★★★★★ |
| `Character.cpp` | 角色基础逻辑 | ★★★★★ |
| `CharacterMovementComponent.cpp` | 移动、预测、碰撞 | ★★★★★ |
| `AbilitySystemComponent_Abilities.cpp` | GAS 技能激活 | ★★★★★ |
| `GameplayAbility.cpp` | 技能生命周期 | ★★★★★ |
| `GameplayEffect.cpp` | GE、属性效果 | ★★★★★ |
| `GameplayPrediction.h` | GAS 网络预测 | ★★★★★ |
| `AnimInstance.cpp` | 动画更新 | ★★★★★ |
| `AnimMontage.cpp` | Montage、Section | ★★★★★ |
| `SkeletalMeshComponent.cpp` | 骨骼、姿势更新 | ★★★★★ |
| `NetDriver.cpp` | 网络复制 | ★★★★★ |
| `DataChannel.cpp` | 传统网络通道 | ★★★★ |
| `ActorReplication.cpp` | Actor 复制相关逻辑 | ★★★★ |
| `StreamableManager.cpp` | 异步加载 | ★★★★★ |
| `AssetManager.cpp` | 资产管理 | ★★★★★ |
| `Array.h` | TArray 实现 | ★★★★★ |
| `Map.h` | TMap 实现 | ★★★★ |
| `Set.h` | TSet 实现 | ★★★★ |

不同 UE5 版本的文件组织、函数名和内部实现可能有所变化，阅读时以项目实际使用的引擎分支为准。

---

# 十五、面试复习优先级

结合你目前准备的 **UE5 动作游戏客户端开发方向**，我建议按以下顺序深入复习。

## 第一梯队：必须熟练掌握

| 排名 | 专题 | 需要掌握的深度 |
|---|---|---|
| 1 | C++ 内存与多态 | 能解释底层实现和常见错误 |
| 2 | UObject、GC、反射、CDO | 能分析对象创建和回收 |
| 3 | GAS | 能独立实现完整技能 |
| 4 | 战斗系统 | 能独立设计连招、受击和伤害 |
| 5 | CharacterMovement | 能解释移动调用链和预测 |
| 6 | 网络同步 | 能解释预测、纠正、回放 |
| 7 | 动画系统 | 能分析 Montage、根运动、滑步 |
| 8 | 性能优化 | 能使用工具定位具体问题 |
| 9 | 资源管理 | 能设计异步加载与释放策略 |
| 10 | 攻击检测 | 能解决漏判、重复命中和网络误差 |

## 第二梯队：中高级岗位加分项

- 多线程与任务系统。
- 内存分配器与缓存优化。
- Replication Graph 和 Iris。
- GAS PredictionKey 底层实现。
- Root Motion Source 自定义位移。
- 动画并行和骨骼性能优化。
- 大规模 AI 与 Mass Entity。
- 渲染管线和 GPU 性能优化。
- 引擎源码修改与维护。
- 崩溃分析、Android ANR、线程死锁。

---

# 十六、面试回答技巧

以一道典型问题为例。

**面试官：如何解决高速武器攻击漏判？**

### 初级回答

使用 Sphere Trace，检测武器是否命中敌人。

### 中级回答

保存武器上一帧和当前帧的 Socket 位置，通过 Sphere Sweep 检测移动路径，使用 TSet 对已经命中的敌人进行去重。

### 高级回答

> 我会将攻击检测设计成独立组件，由技能或动画窗口控制检测生命周期。
>
> 在武器上配置多个采样点，保存相邻帧的骨骼位置，对每个采样点执行球体扫掠。
>
> 针对高速旋转导致的弧形轨迹误差，根据武器长度和旋转角度增加中间姿势采样。
>
> 命中结果通过攻击实例 ID、攻击段数和目标对象进行去重，并根据碰撞通道区分敌人、障碍物及其他可交互对象。
>
> 多人游戏中由客户端预测命中表现，服务器负责最终判定和伤害结算。同时检查服务器骨骼刷新策略，必要时使用预采样攻击轨迹或历史状态回溯。
>
> 最后通过可视化绘制和 Unreal Insights 验证不同帧率、网络延迟及大量单位场景下的准确性和性能。

**中高级 UE5 面试最重要的能力，是能够从基础原理讲到实际实现，再讲清楚异常情况、性能成本、网络一致性和方案取舍。**

尤其是动作游戏客户端岗位，建议把 **GAS、动画、角色移动、攻击检测、网络预测** 这五个模块串联起来学习。它们之间的交互往往是实际项目中最复杂、也最容易被面试官深入追问的部分。
