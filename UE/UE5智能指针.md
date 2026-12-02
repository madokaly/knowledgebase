# **UE5 智能指针详解（底层原理、GC、使用场景及面试题）**

UE 中的智能指针和标准 C++ 中的 `std::shared_ptr`、`std::unique_ptr`、`std::weak_ptr` 有一定相似性，但由于 UE 自身拥有 **UObject 对象体系、反射系统、GC（垃圾回收机制）以及异步资源加载机制**，因此 UE 实际上存在两套不同的指针管理体系。

这是理解 UE 智能指针最重要的知识点。

# **一、UE 智能指针分类**

<img width="737" height="463" alt="image" src="https://github.com/user-attachments/assets/2417bbe4-d2a8-452d-a5a4-366f0b8b0054" />

## **1. 普通 C++ 智能指针**

用于管理不继承自 `UObject` 的普通 C++ 对象，例如 Slate UI、普通数据结构、战斗逻辑辅助类、算法对象等。

|指针类型|中文名称|可为空|所有权|
|---|---|---|---|
|`TSharedPtr`|共享指针|是|共享所有权|
|`TSharedRef`|共享引用|否|共享所有权|
|`TWeakPtr`|弱指针|是|无所有权|
|`TUniquePtr`|独占指针|是|独占所有权|

## **2. UObject 对象指针**

用于管理 Actor、Character、Component、DataAsset、Texture、AnimationMontage 等 UObject 派生对象。

|指针类型|中文名称|主要作用|
|---|---|---|
|`TObjectPtr`|对象指针|配合 GC 追踪对象引用|
|`TWeakObjectPtr`|弱对象指针|观察对象，不阻止 GC 回收|
|`TSoftObjectPtr`|软对象指针|通过资源路径进行按需加载|
|`TStrongObjectPtr`|强对象指针|主动保持 UObject 存活|
|`TSubclassOf`|类型安全的类引用|限制 UClass 类型|
|`TSoftClassPtr`|软类引用|按需加载类资源|

**注意：普通 C++ 智能指针不能用于接管 UObject 的生命周期。** UObject 由 UE 的对象系统和 GC 统一管理，不能通过普通引用计数归零后直接 `delete`。

下面分别从使用方式、底层原理和实际游戏开发场景展开。

# **二、TSharedPtr（共享智能指针）**

## **2.1 基本原理**

`TSharedPtr` 类似标准 C++ 中的 `std::shared_ptr`。

它通过 **Reference Counting（引用计数）** 管理普通 C++ 对象的生命周期。

核心规则：

- 多个 `TSharedPtr` 可以共同管理同一个对象。
- 拷贝共享指针，强引用计数增加。
- 指针销毁或解除引用，强引用计数减少。
- 最后一个强引用消失时，销毁被管理的对象。
- 指针本身可以为空。

## **2.2 基本使用**

```
#include "Templates/SharedPointer.h"

class FSkillData
{
public:
    float Damage = 100.0f;

    FSkillData()
    {
        UE_LOG(LogTemp, Warning, TEXT("构造技能数据"));
    }

    ~FSkillData()
    {
        UE_LOG(LogTemp, Warning, TEXT("销毁技能数据"));
    }
};

void TestSharedPtr()
{
    // 创建对象，强引用计数为 1
    TSharedPtr<FSkillData> PtrA = MakeShared<FSkillData>();

    // 共享同一个对象，强引用计数为 2
    TSharedPtr<FSkillData> PtrB = PtrA;

    // 强引用计数为 3
    TSharedPtr<FSkillData> PtrC = PtrB;

    // 访问对象
    if (PtrA.IsValid())
    {
        PtrA->Damage = 200.0f;
    }

    // 强引用计数：3 -> 2
    PtrA.Reset();

    // 强引用计数：2 -> 1
    PtrB.Reset();

    // 强引用计数：1 -> 0
    // 自动执行 FSkillData 的析构函数
    PtrC.Reset();
}
```

这里创建了三个智能指针，但是只创建了一个 `FSkillData` 对象。

## **2.3 引用计数变化过程**

<img width="739" height="561" alt="image" src="https://github.com/user-attachments/assets/65f30ff0-af99-472a-b7ba-e264bd3caded" />

## **2.4 TSharedPtr 底层数据结构**

相关源码位置：

```
Engine/Source/Runtime/Core/Public/Templates/
    ├── SharedPointer.h
    └── SharedPointerInternals.h
```

核心数据结构包括：

|数据结构|作用|
|---|---|
|`TSharedPtr`|对外提供共享指针接口|
|`FSharedReferencer`|管理强引用计数操作|
|`FWeakReferencer`|管理弱引用计数操作|
|`TReferenceControllerBase`|引用计数控制块基类|
|`SharedReferenceCount`|强引用计数|
|`WeakReferenceCount`|弱引用计数|

源码核心思想可以简化为：

```
// 原理演示，并非 UE 完整源码
template<typename T>
class MySharedPtr
{
private:
    // 指向实际对象
    T* Object;

    // 指向引用计数控制块
    ReferenceController* Controller;
};
```

引用计数控制块：

```
// 简化后的原理代码
class ReferenceController
{
public:
    // 强引用计数
    int32 SharedReferenceCount = 1;

    // 弱引用计数
    int32 WeakReferenceCount = 1;

    // 销毁被管理的对象
    virtual void DestroyObject() = 0;
};
```

实际 UE 还包含模板参数、删除器、线程安全模式、引用计数操作等实现。

<img width="735" height="639" alt="image" src="https://github.com/user-attachments/assets/5863bb52-1f2f-4e62-9db9-42c88243b801" />

### **为什么需要两个引用计数？**

强引用计数负责管理**对象的生命周期**。

弱引用计数负责管理**引用计数控制块的生命周期**。

例如存在：

```
TSharedPtr<FSkillData> Shared = MakeShared<FSkillData>();
TWeakPtr<FSkillData> Weak = Shared;
```

此时强引用计数为 1，底层弱引用计数通常为 2：

- 1 个来自真正的弱指针。
- 1 个来自强引用体系的内部保活计数。

当 `Shared.Reset()` 后，对象已经析构，但是 `Weak` 仍然需要通过控制块判断对象是否存活，所以控制块不能立即销毁。

只有弱引用计数也归零后，控制块才会被释放。

## **2.5 MakeShared 和 MakeShareable 的区别（高频面试题）**

### **MakeShared**

```
TSharedPtr<FSkillData> Ptr = MakeShared<FSkillData>();
```

### **MakeShareable**

```
TSharedPtr<FSkillData> Ptr =
    MakeShareable(new FSkillData());
```

两者都可以创建共享指针，但内存分配方式不同。

<img width="738" height="430" alt="image" src="https://github.com/user-attachments/assets/e0b70348-ecad-42dc-86e1-ceae20171de2" />

|对比项|MakeShared|MakeShareable|
|---|---|---|
|内存分配|合并分配|通常分别分配|
|缓存局部性|较好|相对较弱|
|接管已有裸指针|不支持|支持|
|自定义删除器|不直接支持|支持|
|构造函数访问|需要可访问|可在有权限的位置创建对象|
|推荐程度|默认优先|特殊场景使用|

`MakeShared` 可以节省一次堆内存分配。

但也有一个细节：如果对象已经析构，而弱引用仍存在，`MakeShared` 合并分配的内存块仍需保留到控制块释放。

## **2.6 TSharedPtr 常用 API**

|API|作用|
|---|---|
|`Get()`|获取裸指针|
|`IsValid()`|判断指针是否有效|
|`Reset()`|解除当前强引用|
|`operator->`|访问对象成员|
|`operator*`|解引用|
|`GetSharedReferenceCount()`|获取强引用数量|
|`IsUnique()`|是否只有一个强引用|
|`ToSharedRef()`|转换为非空共享引用|
|`MoveTemp()`|移动智能指针|

注意：

```
TSharedPtr<FSkillData> Ptr = MakeShared<FSkillData>();

FSkillData* Raw = Ptr.Get();

// 不能这样做
// delete Raw;

// 也不能给同一个对象重新建立一个独立控制块
// TSharedPtr<FSkillData> Other = MakeShareable(Raw);
```

否则可能发生重复释放（Double Free）。

# **三、TSharedRef（非空共享引用）**

`TSharedRef` 与 `TSharedPtr` 共用同一套引用计数体系，最大的区别是：

**TSharedRef 必须引用有效对象，不允许为空。**

## **3.1 基本使用**

```
TSharedRef<FSkillData> Ref = MakeShared<FSkillData>();

Ref->Damage = 100.0f;

// 共享同一个对象
TSharedRef<FSkillData> RefB = Ref;

// 不允许默认构造为空
// TSharedRef<FSkillData> EmptyRef;

// 不允许重置为 nullptr
// Ref = nullptr;
```

## **3.2 TSharedRef 与 TSharedPtr 相互转换**

```
// SharedRef -> SharedPtr
TSharedRef<FSkillData> Ref = MakeShared<FSkillData>();

TSharedPtr<FSkillData> Ptr = Ref;

// SharedPtr -> SharedRef
if (Ptr.IsValid())
{
    TSharedRef<FSkillData> NewRef = Ptr.ToSharedRef();
}
```

如果 `Ptr` 为空却直接调用 `ToSharedRef()`，违反了非空约定，可能触发断言或产生错误行为。

## **3.3 两者的区别**

|对比项|TSharedPtr|TSharedRef|
|---|---|---|
|是否允许为空|是|否|
|是否允许默认构造为空|是|否|
|是否提供 Reset|是|否|
|引用计数|有|有|
|是否需要判空|通常需要|正常使用时不需要|
|是否共享所有权|是|是|
|类似标准 C++|`std::shared_ptr`|无直接对应类型|

## **3.4 为什么 Slate UI 大量使用 TSharedRef？**

例如：

```
TSharedRef<STextBlock> TextWidget =
    SNew(STextBlock)
    .Text(FText::FromString(TEXT("生命值")));
```

Slate 的 `SWidget` 并不是 UObject，而是普通 C++ 对象。

UI 框架中的很多接口要求传入一个必然存在的 Widget，因此 `TSharedRef` 可以从接口层面表达非空约束。

```
// 明确表示：必须传入有效的 Widget
void AddWidget(TSharedRef<SWidget> Widget);
```

但如果函数只是临时使用对象，并不需要共享所有权，直接使用 C++ 引用往往更合适：

```
void CalculateDamage(const FSkillData& Data);
```

这样可以避免不必要的引用计数操作。

# **四、TWeakPtr（弱智能指针）**

## **4.1 什么是弱引用？**

`TWeakPtr` 用于观察一个由共享指针管理的普通 C++ 对象，但是不拥有该对象。

它不会增加强引用计数，也不会阻止对象析构。

```
TSharedPtr<FSkillData> Shared =
    MakeShared<FSkillData>();

// 不增加强引用计数
TWeakPtr<FSkillData> Weak = Shared;

// 临时获取强引用
if (TSharedPtr<FSkillData> Locked = Weak.Pin())
{
    Locked->Damage = 300.0f;
}

// 销毁最后一个强引用
Shared.Reset();

// 此时对象已析构
bool bValid = Weak.IsValid(); // false
```

## **4.2 Pin() 的作用**

`Pin()` 可以尝试将弱指针转换为共享指针。

<img width="738" height="550" alt="image" src="https://github.com/user-attachments/assets/b7e5b7e1-90f0-4b54-a60a-ebe448367ced" />

在 `ESPMode::ThreadSafe` 模式下，尝试增加强引用的过程需要使用原子操作，防止另一个线程恰好释放最后一个强引用。

推荐直接获取一个局部强引用：

```
if (TSharedPtr<FSkillData> Ptr = Weak.Pin())
{
    // 在 Ptr 的生命周期内，对象不会因引用计数归零而析构
    Ptr->Damage = 100.0f;
}
```

而不是只调用 `IsValid()` 就认为后续一定有效。

## **4.3 解决循环引用问题（必考）**

假设战斗系统中存在技能节点和连招节点：

```
class FComboNode;

class FSkillNode
{
public:
    TSharedPtr<FComboNode> Combo;
};

class FComboNode
{
public:
    TSharedPtr<FSkillNode> Skill;
};
```

创建对象：

```
TSharedPtr<FSkillNode> Skill = MakeShared<FSkillNode>();

TSharedPtr<FComboNode> Combo = MakeShared<FComboNode>();

// 相互持有强引用
Skill->Combo = Combo;
Combo->Skill = Skill;

// 释放外部引用
Skill.Reset();
Combo.Reset();
```

虽然两个外部指针都已经释放，但是两个对象仍然相互引用，强引用计数均为 1，因此无法析构。

<img width="736" height="659" alt="image" src="https://github.com/user-attachments/assets/ca0b0ae3-fbbd-49fd-8c64-d17b98f90f67" />

修改代码：

```
class FComboNode
{
public:
    // 仅观察技能节点，不拥有技能节点
    TWeakPtr<FSkillNode> Skill;
};
```

这样就可以打破引用环。

这也是 `TWeakPtr` 最经典的应用场景。

# **五、TUniquePtr（独占智能指针）**

`TUniquePtr` 类似标准 C++ 中的 `std::unique_ptr`。

它表示一个对象只能有一个独占所有者。

## **5.1 基本使用**

```
#include "Templates/UniquePtr.h"

TUniquePtr<FSkillData> Ptr = MakeUnique<FSkillData>();

Ptr->Damage = 200.0f;

// 不允许复制
// TUniquePtr<FSkillData> PtrB = Ptr;

// 允许转移所有权
TUniquePtr<FSkillData> PtrB = MoveTemp(Ptr);

// 此时 Ptr 为空
check(!Ptr.IsValid());

// PtrB 持有对象
check(PtrB.IsValid());

// 销毁对象
PtrB.Reset();
```

<img width="738" height="487" alt="image" src="https://github.com/user-attachments/assets/9fd29971-c0a4-4b12-8fd6-5e8e47aa2cdf" />

## **5.2 Reset 和 Release 的区别**

```
TUniquePtr<FSkillData> Ptr = MakeUnique<FSkillData>();

// 销毁对象，同时将智能指针置空
Ptr.Reset();
```

而：

```
TUniquePtr<FSkillData> Ptr = MakeUnique<FSkillData>();

// 放弃所有权，但不销毁对象
FSkillData* Raw = Ptr.Release();

// 此时需要自行管理 Raw 的生命周期
delete Raw;
```

|API|是否销毁原对象|是否放弃所有权|
|---|---|---|
|`Reset()`|是|是|
|`Release()`|否|是|
|`Get()`|否|否|
|`MoveTemp()` 转移|否（被转移对象）|是|

`Release()` 使用不当容易造成内存泄漏。

## **5.3 底层原理**

```
// 简化后的底层实现
template<typename T>
class MyUniquePtr
{
private:
    T* Object = nullptr;

public:
    // 禁止拷贝构造
    MyUniquePtr(const MyUniquePtr&) = delete;

    // 禁止拷贝赋值
    MyUniquePtr& operator=(const MyUniquePtr&) = delete;

    // 支持移动构造
    MyUniquePtr(MyUniquePtr&& Other)
    {
        Object = Other.Object;
        Other.Object = nullptr;
    }

    ~MyUniquePtr()
    {
        delete Object;
    }
};
```

实际 `TUniquePtr` 还支持自定义删除器等功能。

因为它不需要共享所有权，所以不需要引用计数控制块。

## **5.4 游戏开发中的应用**

例如战斗管理器独占一个伤害计算器：

```
class FDamageCalculator
{
public:
    float Calculate(float Attack, float Defense);
};

class FCombatManager
{
private:
    TUniquePtr<FDamageCalculator> Calculator;

public:
    FCombatManager()
    {
        Calculator = MakeUnique<FDamageCalculator>();
    }
};
```

当 `FCombatManager` 被销毁时，`Calculator` 自动销毁。

如果明确只有一个对象负责生命周期管理，应优先考虑 `TUniquePtr`，而不是无条件使用 `TSharedPtr`。

# **六、TSharedFromThis（从 this 获取共享指针）**

`TSharedFromThis` 类似标准 C++ 的 `std::enable_shared_from_this`。

假设一个普通 C++ 对象希望将自身注册到其他管理器中。

错误写法：

```
class FSkillTask
{
public:
    TSharedPtr<FSkillTask> GetSelf()
    {
        // 错误：可能创建第二个独立控制块
        return MakeShareable(this);
    }
};
```

这可能让两个控制块分别管理同一块对象内存，最终重复析构。

正确写法：

```
class FSkillTask
    : public TSharedFromThis<FSkillTask>
{
public:
    TSharedRef<FSkillTask> GetSelf()
    {
        // 复用已有的引用计数控制块
        return AsShared();
    }
};

TSharedPtr<FSkillTask> Task =
    MakeShared<FSkillTask>();

TSharedRef<FSkillTask> Self = Task->GetSelf();
```

底层思想是对象内部记录一个指向原有共享控制块的弱引用，调用 `AsShared()` 时从该弱引用获取共享所有权。

注意：不能在对象尚未建立共享所有权时调用 `AsShared()`，例如通常不能在构造函数中调用它。

# **七、TObjectPtr（UE5 UObject 对象指针）**

这是 UE5 游戏客户端开发中最重要的指针类型之一。

## **7.1 基本使用**

UE4 常见写法：

```
UPROPERTY()
UAnimMontage* AttackMontage;
```

UE5 推荐写法：

```
UPROPERTY()
TObjectPtr<UAnimMontage> AttackMontage = nullptr;
```

例如角色类：

```
UCLASS()
class AMyCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    // 持有技能组件
    UPROPERTY(VisibleAnywhere)
    TObjectPtr<UAbilitySystemComponent> ASC;

    // 持有攻击动画资源
    UPROPERTY(EditDefaultsOnly)
    TObjectPtr<UAnimMontage> AttackMontage;

    // 持有武器对象
    UPROPERTY()
    TObjectPtr<AActor> Weapon;
};
```

## **7.2 TObjectPtr 是引用计数指针吗？**

**不是。**

`TObjectPtr` 不会像 `TSharedPtr` 那样在每次拷贝时增加共享引用计数，也不会在指针离开作用域时直接析构 UObject。

它需要与 UE 的 GC 引用追踪机制配合使用。

```
UPROPERTY()
TObjectPtr<UMyObject> Object;
```

这里形成的是一个可被 GC 识别的强引用关系。

只要持有者本身仍然可达，正常情况下，被引用的 UObject 也会被标记为可达。

## **7.3 GC 如何识别 TObjectPtr？**

UE 的垃圾回收可以从可达性分析（Reachability Analysis）的角度理解。



GC 大致流程：

1. 确定根对象及其他需要保留的对象。
2. 遍历对象的可追踪引用。
3. 标记所有可达对象。
4. 识别不可达对象。
5. 执行对象销毁和内存回收流程。

因此，即使两个 UObject 相互引用，只要它们整体无法从 GC 根对象到达，也可以被垃圾回收。

这一点与 `TSharedPtr` 的引用计数机制有本质区别。

## **7.4 TObjectPtr 不加 UPROPERTY 可以吗？**

从 C++ 语法角度，可以。

但是从 GC 角度，单独声明一个 `TObjectPtr` 并不意味着 GC 一定会追踪它。

```
// 推荐：由反射系统提供 GC 引用追踪
UPROPERTY()
TObjectPtr<UMyObject> ObjectA;

// 不会仅因为使用 TObjectPtr 就自动成为 GC 强引用
TObjectPtr<UMyObject> ObjectB;
```

除非 `ObjectB` 通过 `AddReferencedObjects` 等其他机制显式加入 GC 引用收集，否则不能依赖它保持对象存活。

同样：

```
void Test()
{
    TObjectPtr<UMyObject> Temp =
        NewObject<UMyObject>();

    // Temp 不会仅因为是 TObjectPtr，
    // 就成为 GC 根引用
}
```

**TObjectPtr 不是 TStrongObjectPtr，也不是 AddToRoot 的替代品。**

## **7.5 为什么 UE5 引入 TObjectPtr？**

`TObjectPtr` 不仅是对裸指针的包装，还为引擎提供了更多对象引用管理能力。

主要包括资源依赖跟踪、对象访问相关的内部机制，以及 Incremental GC（增量垃圾回收）所需要的 Write Barrier（写屏障）。

### **什么是 GC 写屏障？**

假设增量 GC 将对象标记过程拆分到多个帧执行。

第一帧，GC 已经扫描了对象 A，但是尚未完成全部对象的扫描。

在后续帧中，游戏逻辑给 A 新增了一个指向 B 的引用。

<img width="737" height="417" alt="image" src="https://github.com/user-attachments/assets/1d339b00-5d7d-428a-b3c0-92fa1fae2e02" />

```
// 假设 A 已经在本轮增量 GC 中被扫描

A->Object = B;
```

如果 GC 无法感知这个引用关系发生变化，就可能错误地回收 B。

`TObjectPtr` 可以通过赋值相关机制配合 GC 处理这种新增引用，从而降低增量标记过程中漏标的风险。

具体是否启用相关机制，取决于 UE 版本和项目配置。

## **7.6 TObjectPtr 与 UObject* 的区别**

|对比项|UObject*|TObjectPtr|
|---|---|---|
|可访问 UObject|是|是|
|配合 UPROPERTY 参与传统 GC|是|是|
|不加 UPROPERTY 自动保活|否|否|
|增量 GC 写屏障支持|不具备相应包装机制|支持|
|资源依赖追踪能力|基础|更完善|
|UE5 持久成员变量|兼容旧代码|推荐|
|临时变量、函数参数|常用|通常不必要|

推荐的工程写法：

```
// 长期持有的 UObject 成员变量
UPROPERTY()
TObjectPtr<AActor> Weapon;

// 函数参数使用裸指针即可
void AttackTarget(AActor* Target);

// 局部临时变量使用裸指针
AActor* Owner = GetOwner();
```

并不是所有 UObject 裸指针都需要改成 `TObjectPtr`。

# **八、TWeakObjectPtr（UObject 弱引用指针）**

这是动作游戏战斗系统中非常常用的指针类型。

适用于锁定目标、仇恨目标、交互目标、攻击命中记录，以及可能在后续帧被销毁的 Actor。

## **8.1 基本使用**

```
#include "UObject/WeakObjectPtrTemplates.h"

UPROPERTY()
TWeakObjectPtr<AActor> LockOnTarget;
```

设置目标：

```
void SetLockOnTarget(AActor* Target)
{
    LockOnTarget = Target;
}
```

使用目标：

```
void UpdateLockOn()
{
    if (AActor* Target = LockOnTarget.Get())
    {
        // 目标仍然有效
        FVector TargetLocation = Target->GetActorLocation();
    }
    else
    {
        // 目标已经失效，取消锁定
        LockOnTarget.Reset();
    }
}
```

当敌人执行 `Destroy()` 并进入相应的销毁状态后，弱指针可以识别对象失效，不需要自己根据内存地址猜测对象是否存在。

## **8.2 为什么不直接使用裸指针？**

例如：

```
AActor* Target = Enemy;

// 敌人死亡
Enemy->Destroy();
```

如果这个裸指针没有被 GC 或其他系统追踪和清理，它可能继续保存旧地址。

后续：

```
if (Target != nullptr)
{
    // 非空不代表对象仍然有效
    Target->GetActorLocation();
}
```

这可能访问已销毁的对象。

这类问题称为 Dangling Pointer（悬空指针）。

## **8.3 TWeakObjectPtr 底层原理（重点）**

`TWeakObjectPtr` 并不是简单地保存一个 UObject 裸指针。

其底层核心是 `FWeakObjectPtr`，其中包含两个重要数据：

```
// 原理简化
struct FWeakObjectPtr
{
    // UObject 在全局对象数组中的索引
    int32 ObjectIndex;

    // 对象的序列号
    int32 ObjectSerialNumber;
};
```

UE 使用全局 UObject 对象管理结构 `GUObjectArray` 来管理 UObject 的登记信息。

可以将弱指针的查找过程理解为：

<img width="737" height="494" alt="image" src="https://github.com/user-attachments/assets/1ca24a48-f013-4eae-bb25-e694ba874abf" />

核心校验过程可以简化为：

```
// 仅用于解释底层原理
UObject* GetWeakObject()
{
    // 1. 根据索引查找对象记录
    FUObjectItem* Item =
        FindObjectItem(ObjectIndex);

    if (Item == nullptr)
    {
        return nullptr;
    }

    // 2. 校验对象序列号
    if (Item->SerialNumber != ObjectSerialNumber)
    {
        return nullptr;
    }

    // 3. 判断对象是否处于有效状态
    if (!IsObjectAlive(Item))
    {
        return nullptr;
    }

    // 4. 返回实际对象
    return Item->Object;
}
```

## **8.4 为什么需要 SerialNumber（序列号）？**

因为 UObject 对象数组的索引可以被复用。

假设：

- 敌人 A 的对象索引为 102，序列号为 15。
- 敌人 A 被销毁。
- 新生成的敌人 B 恰好复用了索引 102。
- 敌人 B 获得新的序列号 16。

<img width="738" height="437" alt="image" src="https://github.com/user-attachments/assets/8ccaf277-0880-49db-9169-df35c8ebd767" />

<img width="738" height="436" alt="image" src="https://github.com/user-attachments/assets/c399146d-3f6d-4dfe-8931-6094b9532dff" />

这也是 `TWeakObjectPtr` 能够可靠识别旧对象失效的关键原因。

## **8.5 TWeakObjectPtr 与 TWeakPtr 的区别**

|对比项|TWeakPtr|TWeakObjectPtr|
|---|---|---|
|管理对象|普通 C++ 对象|UObject|
|底层机制|引用计数控制块|对象索引和序列号|
|阻止对象回收|否|否|
|获取对象|`Pin()`|`Get()`|
|GC 参与|无|可识别对象失效|
|常用场景|Slate、任务、普通逻辑类|Actor、Component、技能目标|

新版 UE5 的 `TWeakObjectPtr` 也提供了 `Pin()`，用于尝试获取 `TStrongObjectPtr`，这一 API 与普通 `Get()` 的生命周期保证不同。

# **九、TSoftObjectPtr（软对象指针）**

## **9.1 为什么需要软引用？**

假设一个动作游戏有大量角色，每个角色拥有几十个技能，每个技能包含：

- 攻击动画 Montage。
- Niagara 特效。
- 技能音效。
- 子弹或特效资源。
- 技能图标。

如果技能配置全部使用硬资源引用：

```
USTRUCT(BlueprintType)
struct FSkillConfig
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere)
    TObjectPtr<UAnimMontage> Montage;

    UPROPERTY(EditAnywhere)
    TObjectPtr<UNiagaraSystem> Effect;

    UPROPERTY(EditAnywhere)
    TObjectPtr<USoundBase> Sound;
};
```

那么加载包含这些配置的资产时，就可能通过硬依赖链带入大量技能资源，导致启动时间增加、内存占用过高。

更适合按需加载的方案是：

```
USTRUCT(BlueprintType)
struct FSkillConfig
{
    GENERATED_BODY()

    // 技能动画资源软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UAnimMontage> Montage;

    // 技能特效资源软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UNiagaraSystem> Effect;

    // 技能音效资源软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<USoundBase> Sound;
};
```

## **9.2 硬引用与软引用区别**

<img width="737" height="564" alt="image" src="https://github.com/user-attachments/assets/64c8c166-ade1-4fca-adfa-89fbc83cd649" />

## **9.3 TSoftObjectPtr 底层原理**

核心相关结构：

```
TSoftObjectPtr<T>
    └── FSoftObjectPtr
          └── TPersistentObjectPtr<FSoftObjectPath>
                ├── FSoftObjectPath
                └── FWeakObjectPtr 等缓存信息
```

从功能角度理解，它保存两类信息：

|信息|作用|
|---|---|
|`FSoftObjectPath`|记录资产路径，用于查找和加载资源|
|弱对象缓存|记录已经加载的对象，方便后续访问|

例如：

```
/Game/Characters/Hero01/Animations/AM_Attack.AM_Attack
```

即使资源还没有加载进内存，软指针仍然可以记录其路径。

即使原对象被 GC 回收，只要资源路径仍有效，后续仍然可以重新加载资产。

## **9.4 三种状态**

|状态|IsNull|IsValid|IsPending|
|---|---|---|---|
|没有设置资源|true|false|false|
|设置了路径，但当前无法解析到有效对象|false|false|true|
|对象已加载且有效|false|true|false|

其中 `IsPending()` 并不表示异步加载任务一定正在运行，只表示软引用非空，但目前没有解析到有效对象。

## **9.5 同步加载**

```
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> AttackMontage;

// 同步加载资源
UAnimMontage* Montage = AttackMontage.LoadSynchronous();

if (Montage)
{
    PlayAnimMontage(Montage);
}
```

缺点是如果资源尚未加载，同步加载可能阻塞游戏线程，造成战斗卡顿。

## **9.6 异步加载（商业项目常用）**

```
#include "Engine/AssetManager.h"
#include "Engine/StreamableManager.h"

// 配置中的软引用
UPROPERTY(EditDefaultsOnly)
TSoftObjectPtr<UAnimMontage> AttackMontage;

// 加载完成后，使用硬引用持有动画
UPROPERTY(Transient)
TObjectPtr<UAnimMontage> LoadedMontage;

// 普通 C++ 共享指针，保存加载句柄
TSharedPtr<FStreamableHandle> LoadHandle;
```

异步加载实现：

```
void AMyCharacter::PreloadAttackMontage()
{
    // 获取全局资源加载管理器
    FStreamableManager& Manager =
        UAssetManager::GetStreamableManager();

    // 避免异步回调访问已经销毁的角色
    TWeakObjectPtr<AMyCharacter> WeakThis(this);

    // 保存本次加载的资源路径
    TSoftObjectPtr<UAnimMontage> RequestedAsset =
        AttackMontage;

    LoadHandle = Manager.RequestAsyncLoad(
        RequestedAsset.ToSoftObjectPath(),

        FStreamableDelegate::CreateLambda(
            [WeakThis, RequestedAsset]()
            {
                AMyCharacter* Character = WeakThis.Get();

                if (!Character)
                {
                    // 角色已经失效
                    return;
                }

                // 避免配置变化后使用过期的加载结果
                if (Character->AttackMontage != RequestedAsset)
                {
                    return;
                }

                // 获取已经加载完成的对象
                Character->LoadedMontage =
                    RequestedAsset.Get();
            }
        )
    );
}
```

这里同时使用了四种指针。

|指针|作用|
|---|---|
|`TSoftObjectPtr`|保存动画资源路径|
|`TWeakObjectPtr`|避免异步回调访问已销毁角色|
|`TSharedPtr`|管理普通 C++ 加载句柄|
|`TObjectPtr`|在加载后保持动画资源可达|

这是 UE 资源管理中非常典型的指针组合。

`FStreamableManager` 提供异步加载接口，加载句柄也可用于管理加载请求及资源保留。

## **9.7 软引用加载完成后会阻止 GC 吗？**

**不会。**

软引用本身不负责保持已加载资产存活。

如果需要技能资源在当前角色战斗期间持续存在，可以使用可被 GC 追踪的硬引用，或者保留有效的资源加载句柄等方式管理其生命周期。

例如：

```
// 仅记录路径
UPROPERTY()
TSoftObjectPtr<UAnimMontage> SoftMontage;

// 保持已加载对象可达
UPROPERTY()
TObjectPtr<UAnimMontage> LoadedMontage;
```

进入关卡时预加载，离开关卡时解除相关强引用、释放加载句柄，让不再可达的资源有机会在后续 GC 中被回收。

# **十、TStrongObjectPtr（UObject 强引用指针）**

## **10.1 为什么需要 TStrongObjectPtr？**

假设有一个普通 C++ 类：

```
class FSkillRuntime
{
public:
    TObjectPtr<UAnimMontage> Montage;
};
```

因为 `FSkillRuntime` 不是 UObject，也不是由反射体系追踪的结构体实例，所以不能依赖这个成员自动保持资源存活。

这种情况下，可以考虑使用 `TStrongObjectPtr`。

```
#include "UObject/StrongObjectPtr.h"

class FSkillRuntime
{
private:
    TStrongObjectPtr<UAnimMontage> Montage;

public:
    explicit FSkillRuntime(UAnimMontage* InMontage)
        : Montage(InMontage)
    {
    }

    void Clear()
    {
        Montage.Reset();
    }
};
```

只要该强指针仍然有效，它就能够保持正常的目标 UObject 不被普通 GC 回收。

## **10.2 TObjectPtr 与 TStrongObjectPtr 的区别**

|对比项|TObjectPtr|TStrongObjectPtr|
|---|---|---|
|用于 UObject|是|是|
|依赖 UPROPERTY 等追踪机制|是|否|
|普通 C++ 类中主动保活|不自动支持|支持|
|局部变量中主动保活|不自动支持|支持|
|可以标记 UPROPERTY|是|否|
|创建销毁成本|通常较低|相对较高|
|常见使用频率|很高|特定场景|

`TStrongObjectPtr` 应谨慎使用，尤其不建议把它当作所有 UObject 成员变量的默认类型。

例如，一个 UObject 使用 `TStrongObjectPtr` 持有自身，可能形成无法正常回收的自引用关系。

此外，保持 UObject 内存存活并不等于可以阻止 Actor 的 `Destroy()` 逻辑，也不保证对象的游戏业务状态仍然有效。

## **10.3 FGCObject：另一种 GC 引用管理方式**

如果一个普通 C++ 管理器需要长期持有大量 UObject，还可以通过继承 `FGCObject`，实现 `AddReferencedObjects()`，显式将这些引用交给 GC。

```
class FSkillAssetCache : public FGCObject
{
public:
    TArray<TObjectPtr<UObject>> Assets;

    virtual void AddReferencedObjects(
        FReferenceCollector& Collector) override
    {
        // 将缓存资源交给 GC 引用收集器
        Collector.AddReferencedObjects(Assets);
    }

    virtual FString GetReferencerName() const override
    {
        return TEXT("FSkillAssetCache");
    }
};
```

这种方式适合普通 C++ 资源管理器、资源缓存系统等需要集中管理 UObject 引用的场景。

`FGCObject` 本身不是智能指针，而是让非 UObject 类接入 GC 引用收集的一种机制。

# **十一、TSubclassOf 与 TSoftClassPtr（类引用）**

严格来说，这两种是类引用包装类型，但在 UE 游戏开发中经常和智能指针一起使用。

## **11.1 TSubclassOf**

```
UPROPERTY(EditAnywhere)
TSubclassOf<ACharacter> EnemyClass;
```

它保存的是一个受到类型约束的 `UClass` 引用，而不是某个敌人实例。

```
ACharacter* Enemy = GetWorld()->SpawnActor<ACharacter>(
    EnemyClass,
    SpawnLocation,
    SpawnRotation
);
```

它只能接受 `ACharacter` 及其子类对应的类对象。

同样，在 GAS 中经常使用：

```
UPROPERTY(EditDefaultsOnly)
TSubclassOf<UGameplayAbility> AbilityClass;
```

用于指定某个 GameplayAbility 类。

## **11.2 TSoftClassPtr**

```
UPROPERTY(EditAnywhere)
TSoftClassPtr<ACharacter> EnemyClass;
```

它记录的是类资源的软引用，可以延迟加载类。

```
UClass* LoadedClass = EnemyClass.LoadSynchronous();

if (LoadedClass)
{
    GetWorld()->SpawnActor<ACharacter>(
        LoadedClass,
        SpawnLocation,
        SpawnRotation
    );
}
```

|类型|引用内容|引用方式|
|---|---|---|
|`TObjectPtr<AActor>`|Actor 实例|强对象引用（被 GC 追踪时）|
|`TSoftObjectPtr<UAnimMontage>`|动画资产|软对象引用|
|`TSubclassOf<AActor>`|Actor 类|类型安全的硬类引用属性|
|`TSoftClassPtr<AActor>`|Actor 类资源|软类引用|

对于大型项目中数量庞大的蓝图角色、武器、GameplayAbility 类，可以根据资源依赖管理需求选择软类引用，避免加载配置时将所有蓝图类及其依赖资源全部加载。

# **十二、UE 智能指针的线程安全问题**

## **12.1 ESPMode::ThreadSafe**

普通 C++ 共享智能指针支持两种显式线程安全模式：

```
// 非线程安全引用计数
TSharedPtr<FSkillData, ESPMode::NotThreadSafe> PtrA;

// 线程安全引用计数
TSharedPtr<FSkillData, ESPMode::ThreadSafe> PtrB;
```

创建线程安全共享指针：

```
TSharedPtr<FSkillData, ESPMode::ThreadSafe> Ptr =
    MakeShared<FSkillData, ESPMode::ThreadSafe>();
```

实际项目中如果涉及跨线程共享，建议显式指定模式，不要依赖不同引擎版本中的默认配置。

## **12.2 底层原理**

非线程安全模式下，可以使用普通整数操作管理引用计数。

```
// 原理演示
++SharedReferenceCount;
--SharedReferenceCount;
```

线程安全模式下，需要使用 Atomic（原子操作）保证多个线程修改引用计数时不会发生竞争错误。

<img width="738" height="822" alt="image" src="https://github.com/user-attachments/assets/df1ecf2c-c4cc-4bfa-be1a-337c95d1ce72" />

## **12.3 线程安全指针不代表对象线程安全（必考）**

例如：

```
TSharedPtr<FSkillData, ESPMode::ThreadSafe> Ptr =
    MakeShared<FSkillData, ESPMode::ThreadSafe>();
```

线程 A：

```
Ptr->Damage += 100.0f;
```

线程 B：

```
Ptr->Damage -= 50.0f;
```

依然可能出现数据竞争。

因为 `ESPMode::ThreadSafe` 保护的是引用计数操作，而不是 `FSkillData` 内部的数据。

另外，多个线程同时对同一个 `TSharedPtr` 变量执行 `Reset()`、赋值等操作，也需要额外同步。

|操作|是否由 ThreadSafe 模式保证|
|---|---|
|多线程通过不同指针增加共享计数|是|
|多线程通过不同指针减少共享计数|是|
|线程安全模式下弱指针 Pin|是|
|多线程同时修改对象成员|否|
|多线程同时修改同一个智能指针变量|否|

必要时仍然需要 `FCriticalSection`、`FRWLock`、`TAtomic` 等线程同步机制。

## **12.4 UObject 指针的线程安全**

`TObjectPtr`、`TWeakObjectPtr` 和 `TStrongObjectPtr` 也不能保证 UObject 本身的成员操作线程安全。

较新版本 UE5 支持：

```
TStrongObjectPtr<AMyCharacter> StrongTarget =
    WeakTarget.Pin();
```

这可以尝试建立临时的 GC 强引用，但并不意味着可以在工作线程中随意修改 Actor 的位置、组件或动画状态。

通常更推荐：

```
Game Thread（游戏线程）
    ↓
提取 UObject 中需要的数据
    ↓
Worker Thread（工作线程）
    ↓
计算普通 C++ 数据
    ↓
返回 Game Thread
    ↓
校验 UObject 是否有效并应用结果
```

# **十三、UE 智能指针的性能对比**

以下是常规 64 位平台、常见实现下的大致情况，并不是所有 UE 版本和平台的固定 ABI 保证。

|指针类型|常见大小|主要额外开销|
|---|---|---|
|裸指针|8 字节|无额外管理|
|`TUniquePtr`|8 字节|析构时调用删除器|
|`TSharedPtr`|16 字节|强引用计数|
|`TSharedRef`|16 字节|强引用计数|
|`TWeakPtr`|16 字节|弱引用计数及 Pin|
|`TObjectPtr`|通常 8 字节|对象引用包装及相关机制|
|`TWeakObjectPtr`|通常 8 字节|对象索引查询、序列号校验|
|`TSoftObjectPtr`|依版本而异|路径存储、对象查询|
|`TStrongObjectPtr`|依版本而异|GC 强引用管理|

`TSharedPtr`、`TSharedRef` 和 `TWeakPtr` 还需要额外的共享控制块。

## **13.1 避免频繁拷贝 TSharedPtr**

例如：

```
// 按值传递，可能产生引用计数增减
void Calculate(TSharedPtr<FSkillData> Data);
```

如果函数并不需要获得所有权，可以改为：

```
// 避免复制智能指针
void Calculate(const TSharedPtr<FSkillData>& Data);
```

如果只是使用实际对象，通常进一步简化为：

```
// 对象必然存在
void Calculate(const FSkillData& Data);

// 对象可能不存在
void Calculate(const FSkillData* Data);
```

需要异步保存对象时，则应该根据生命周期需求复制强引用或弱引用，而不能直接保存可能失效的裸指针。

## **13.2 避免重复解析弱对象指针**

不推荐：

```
if (Target.IsValid())
{
    FVector Location = Target.Get()->GetActorLocation();

    FRotator Rotation = Target.Get()->GetActorRotation();
}
```

推荐：

```
if (AActor* Actor = Target.Get())
{
    FVector Location = Actor->GetActorLocation();

    FRotator Rotation = Actor->GetActorRotation();
}
```

这样可以减少重复的弱指针解析操作。

这里假设代码运行在游戏线程的正常同步执行过程中。

# **十四、结合鸣潮类动作游戏的实际应用**

假设设计一个角色战斗系统，可以采用以下指针管理架构。这是通用 UE5 商业动作游戏的设计示例，并非鸣潮实际项目源码。

<img width="739" height="503" alt="image" src="https://github.com/user-attachments/assets/e1b9d576-1530-40e2-af3d-17b951bcb55e" />

对应代码：

```
UCLASS()
class ACombatCharacter : public ACharacter
{
    GENERATED_BODY()

private:

    // ==================================
    // UObject 对象管理
    // ==================================

    // 角色技能系统组件
    UPROPERTY()
    TObjectPtr<UAbilitySystemComponent> ASC;

    // 当前装备武器
    UPROPERTY()
    TObjectPtr<AActor> Weapon;

    // 锁定目标，不负责敌人的生命周期
    UPROPERTY()
    TWeakObjectPtr<AActor> LockOnTarget;

    // ==================================
    // 资源管理
    // ==================================

    // 按需加载技能动画
    UPROPERTY(EditDefaultsOnly)
    TSoftObjectPtr<UAnimMontage> AttackMontage;

    // 按需加载技能蓝图类
    UPROPERTY(EditDefaultsOnly)
    TSoftClassPtr<UGameplayAbility> AbilityClass;

    // 已经加载的技能动画
    UPROPERTY(Transient)
    TObjectPtr<UAnimMontage> LoadedMontage;

    // ==================================
    // 普通 C++ 对象管理
    // ==================================

    // 独占伤害计算器
    TUniquePtr<FDamageCalculator> DamageCalculator;

    // 共享战斗上下文
    TSharedPtr<FCombatContext> CombatContext;

    // 异步加载句柄
    TSharedPtr<FStreamableHandle> LoadHandle;
};
```

其中 `FDamageCalculator` 和 `FCombatContext` 是自定义普通 C++ 类。

## **14.1 攻击命中记录为什么适合弱引用？**

例如一个范围攻击技能，为了避免对同一个敌人重复造成伤害，需要记录已经命中的目标。

```
TArray<TWeakObjectPtr<AActor>> HitTargets;
```

这些目标可能在技能释放过程中死亡或销毁。

弱引用不要求攻击技能持有敌人的生命周期，同时还可以在后续逻辑中判断目标是否失效。

## **14.2 异步 Lambda 为什么不能随意捕获 this？**

危险写法：

```
AsyncTask(ENamedThreads::GameThread, [this]()
{
    // 执行时 this 可能已经失效
    UpdateCombatState();
});
```

安全性更好的写法：

```
TWeakObjectPtr<ACombatCharacter> WeakThis(this);

AsyncTask(ENamedThreads::GameThread, [WeakThis]()
{
    if (ACombatCharacter* Character = WeakThis.Get())
    {
        Character->UpdateCombatState();
    }
});
```

同样，定时器、资源加载回调、延迟任务、技能结束回调等跨帧逻辑，都需要考虑对象是否可能提前销毁。

# **十五、UE 智能指针选择指南**

<img width="734" height="957" alt="image" src="https://github.com/user-attachments/assets/9ef756a7-6501-43fe-a53e-c4d567e1c696" />

# **十六、UE 智能指针高频面试题及答案**

## **面试题 1：UE 有哪些常见智能指针？**

普通 C++ 对象使用 `TSharedPtr`、`TSharedRef`、`TWeakPtr`、`TUniquePtr`。

UObject 对象主要使用 `TObjectPtr`、`TWeakObjectPtr`、`TSoftObjectPtr`、`TStrongObjectPtr`。

两套体系的核心区别是引用计数管理和 GC 对象管理。

## **面试题 2：为什么 UObject 不能使用 TSharedPtr？**

UObject 的创建、登记、引用追踪、销毁都由 UE 对象系统负责。

如果使用 `TSharedPtr` 接管 UObject，当强引用计数归零时，可能通过普通 C++ 删除器直接释放对象，破坏 GC 和对象注册体系。

UObject 应通过 `NewObject`、`SpawnActor`、`CreateDefaultSubobject` 等适当的引擎接口创建。

## **面试题 3：TSharedPtr 和 TSharedRef 有什么区别？**

两者都是引用计数型共享指针，并且可以共享同一个控制块。

`TSharedPtr` 可以为空，`TSharedRef` 不允许为空。

`TSharedRef` 常用于必须传入有效对象的接口，例如 Slate UI。

## **面试题 4：TSharedPtr 的底层原理是什么？**

通常包含一个实际对象指针和一个用于访问引用计数控制块的成员。

控制块中保存强引用计数和弱引用计数。

强引用计数归零时销毁对象；弱引用计数归零时释放控制块。

## **面试题 5：MakeShared 和 MakeShareable 有什么区别？**

`MakeShared` 通常将对象和控制块合并在一次内存分配中，具有更好的内存局部性。

`MakeShareable` 可以接管已有的裸指针，并支持自定义删除器，通常需要独立分配控制块。

## **面试题 6：如何解决共享智能指针的循环引用？**

将引用环中的一个或多个非所有权关系改为 `TWeakPtr`。

例如父节点拥有子节点，子节点只使用弱指针观察父节点。

这样在外部强引用消失后，引用计数可以正常归零。

## **面试题 7：为什么 TWeakPtr 不能直接访问对象？**

弱指针不具有所有权，目标可能已经析构。

需要使用 `Pin()` 尝试获得一个有效的 `TSharedPtr`。转换成功后，局部强引用可以在使用期间保持对象存活。

## **面试题 8：TObjectPtr 会增加 UObject 的引用计数吗？**

不会像 `TSharedPtr` 那样增加共享引用计数。

它配合 UE GC 引用追踪机制管理对象的可达性，同时支持 UE5 增量 GC 所需要的写屏障机制。

## **面试题 9：TObjectPtr 不加 UPROPERTY 能防止 GC 吗？**

不能仅凭 `TObjectPtr` 类型就防止 GC。

通常需要 `UPROPERTY`，或者通过 `AddReferencedObjects` 等机制显式报告引用。

## **面试题 10：TWeakObjectPtr 为什么能识别对象已经销毁？**

因为它使用对象索引和序列号标识 UObject。

访问时通过全局对象管理结构查找记录，校验序列号和对象有效状态。

即使对象索引被复用，也不会错误地把新对象当作旧对象。

## **面试题 11：TWeakObjectPtr 和裸指针的区别是什么？**

裸指针仅保存内存地址，非空不代表对象有效。

`TWeakObjectPtr` 可以识别目标对象失效，并且不会阻止目标被正常 GC 回收。

因此跨帧保存战斗目标时，通常优先考虑弱对象指针。

## **面试题 12：TSoftObjectPtr 是弱引用吗？**

它具有弱对象引用的特性，但还保存资源路径。

普通 `TWeakObjectPtr` 主要用于观察某个具体 UObject 实例，而 `TSoftObjectPtr` 可以根据路径重新解析或加载资源。

软引用本身不会阻止对象被 GC。

## **面试题 13：如何避免加载技能配置时将所有资源一起加载？**

将技能配置中的动画、特效、音效等资源字段改为 `TSoftObjectPtr`，类资源可使用 `TSoftClassPtr`。

配合 AssetManager 和 StreamableManager，在角色选择、关卡加载或进入战斗之前按需预加载。

资源使用期间再通过硬引用或有效的加载句柄管理其生命周期。

## **面试题 14：TObjectPtr 是否能解决 Actor Destroy 后的访问问题？**

不能直接这样理解。

`TObjectPtr` 的强引用主要影响 GC 可达性，而 Actor 的 `Destroy()` 属于 Actor 生命周期管理。

即使存在强引用，Actor 也可能已经进入销毁流程。因此访问 Actor 时仍然需要考虑 `IsValid()` 和业务状态。

## **面试题 15：TSharedPtr 的 ThreadSafe 模式是否意味着对象线程安全？**

不是。

它保证的是共享控制块的引用计数操作安全，不保证被引用对象的数据安全，也不保证同一个智能指针变量可以被多个线程同时修改。

对象内部的数据竞争仍需通过锁、原子操作或线程隔离解决。

## **面试题 16：两个 UObject 互相强引用，会造成内存泄漏吗？**

普通可追踪的 UObject 强引用环并不会必然造成内存泄漏。

UE GC 使用的是可达性分析，而不是单纯的引用计数。如果整个引用环无法从根对象到达，就可以被回收。

但如果其中存在 `AddToRoot`、`TStrongObjectPtr` 等额外保活关系，则需要具体分析。

## **面试题 17：TUniquePtr 为什么比 TSharedPtr 开销低？**

因为 `TUniquePtr` 只允许一个所有者，不需要引用计数控制块，也不需要引用计数增减操作。

默认删除器下，它的大小通常与裸指针相同。

## **面试题 18：TStrongObjectPtr 和 AddToRoot 有什么区别？**

`AddToRoot()` 将对象加入根集合，需要注意配对调用 `RemoveFromRoot()`。

`TStrongObjectPtr` 使用 RAII（资源获取即初始化）的思想，通过指针自身的生命周期管理 GC 强引用，更适合具有明确作用域的普通 C++ 对象。

# **十七、相关引擎源码位置**

建议阅读以下源码文件：

|源码文件|重点研究内容|
|---|---|
|`Templates/SharedPointer.h`|TSharedPtr、TSharedRef、TWeakPtr|
|`Templates/SharedPointerInternals.h`|控制块、强弱引用计数|
|`Templates/UniquePtr.h`|独占所有权、移动语义|
|`UObject/ObjectPtr.h`|TObjectPtr、对象指针包装|
|`UObject/WeakObjectPtr.h`|FWeakObjectPtr|
|`UObject/WeakObjectPtrTemplates.h`|TWeakObjectPtr|
|`UObject/UObjectArray.h`|全局 UObject 对象数组|
|`UObject/SoftObjectPtr.h`|软对象引用|
|`UObject/SoftObjectPath.h`|资源路径管理|
|`UObject/StrongObjectPtrTemplates.h`|强对象指针|
|`UObject/GCObject.h`|非 UObject 类的 GC 引用收集|
|`UObject/GarbageCollection.cpp`|GC 核心实现|
|`Engine/StreamableManager.h`|异步资源加载|


本文中的底层实现代码主要用于说明原理，并非完整引擎源码；部分 API 和内部实现会随 UE5 小版本变化，实际使用时应以项目对应的引擎源码为准。

# **十八、核心知识点总结**

|指针|底层核心机制|主要用途|
|---|---|---|
|`TSharedPtr`|强引用计数|共享普通对象|
|`TSharedRef`|强引用计数 + 非空约束|必须存在的共享对象|
|`TWeakPtr`|弱引用计数|观察对象、解决循环引用|
|`TUniquePtr`|独占所有权 + RAII|独占普通对象|
|`TObjectPtr`|GC 引用追踪、对象指针包装|长期持有 UObject|
|`TWeakObjectPtr`|对象索引 + 序列号|观察可能销毁的 UObject|
|`TSoftObjectPtr`|资源路径 + 弱对象缓存|资源按需加载|
|`TStrongObjectPtr`|GC 强引用管理|主动保持 UObject 存活|
|`TSubclassOf`|类型约束的 UClass 引用|类配置|
|`TSoftClassPtr`|类资源路径|类资源按需加载|

对于中高级 UE 游戏客户端开发岗位，最值得深入掌握的是以下五个底层知识点：

- **TSharedPtr 的控制块、强弱引用计数及线程安全。**
- **TObjectPtr 与 GC 可达性分析、增量 GC 写屏障的关系。**
- **TWeakObjectPtr 的对象索引与序列号校验机制。**
- **TSoftObjectPtr 与异步资源加载、硬软引用管理。**
- **异步任务、Lambda 回调、Actor 销毁过程中的对象生命周期安全。**

理解这些内容，就不仅能够回答智能指针的面试问题，还能够解决战斗系统、资源管理、多线程和 GC 中常见的内存泄漏、悬空指针、重复释放及资源加载卡顿问题。
