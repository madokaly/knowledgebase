# UE5 GC 垃圾回收机制详解

GC（Garbage Collection，垃圾回收）是 UE5 中非常重要的底层机制，也是 **UE 游戏客户端中高级岗位的高频面试知识点**。

在大型动作游戏中，技能实例、Buff、怪物、动画资源、特效、UI、装备对象等，都可能涉及 GC。

如果对 GC 理解不够深入，很容易出现以下问题。

- 技能释放过程中，技能对象突然被回收，导致崩溃。
- Boss 已经死亡，但相关资源一直占用内存。
- 切换地图后，旧地图资源无法释放。
- 战斗过程中周期性出现明显卡顿。
- 异步加载完成后，回调访问了已经销毁的对象。
- UObject 循环引用、野指针、对象生命周期管理错误。

本文以 UE5 动作游戏客户端开发为背景，从底层原理、源码结构、实际开发和面试四个角度讲解。

---

# 一、GC 核心知识点总览

| 知识点 | 中文解释 | 面试重要程度 |
|---|---|---|
| Mark and Sweep | 标记清除算法 | ★★★★★ |
| Root Set | 根集合 | ★★★★★ |
| Reachability Analysis | 可达性分析 | ★★★★★ |
| UPROPERTY | 反射属性与引用追踪 | ★★★★★ |
| TObjectPtr | UObject 对象指针 | ★★★★★ |
| TWeakObjectPtr | 弱引用指针 | ★★★★★ |
| TSoftObjectPtr | 软引用指针 | ★★★★★ |
| AddToRoot | 添加到根集合 | ★★★★★ |
| FGCObject | 普通 C++ 类参与 GC | ★★★★★ |
| UObject 生命周期 | 创建、销毁、释放 | ★★★★★ |
| Outer | 对象所属关系 | ★★★★★ |
| 循环引用 | 相互引用是否可以回收 | ★★★★★ |
| GUObjectArray | 全局 UObject 对象数组 | ★★★★ |
| Reference Token Stream / Schema | GC 引用描述信息 | ★★★★ |
| GC Cluster | GC 对象簇 | ★★★★ |
| Incremental GC | 增量垃圾回收 | ★★★★★ |
| Write Barrier | 写屏障 | ★★★★ |
| Parallel GC | 并行垃圾回收 | ★★★★ |
| GC 性能优化 | 降低回收卡顿 | ★★★★★ |
| GC 问题排查 | 内存泄漏、错误回收 | ★★★★★ |

---

# 二、什么是 GC？

## 2.1 传统 C++ 的内存管理

普通 C++ 可以通过 `new` 和 `delete` 管理堆内存。

```cpp
// 创建一个普通 C++ 对象
FSkillData* Skill = new FSkillData();

// 使用对象
Skill->Execute();

// 手动释放内存
delete Skill;

// 防止当前指针继续指向已经释放的内存
Skill = nullptr;
```

这种方式存在几个常见问题。

### ① 内存泄漏（Memory Leak）

```cpp
void CreateSkill()
{
    FSkillData* Skill = new FSkillData();

    // 函数结束，忘记 delete
}
```

局部指针消失了，但是堆内存依然存在。

### ② 野指针（Dangling Pointer）

```cpp
FSkillData* A = new FSkillData();

FSkillData* B = A;

delete A;

// B 仍然指向已经被释放的内存
B->Execute();
```

可能发生崩溃或者未定义行为。

### ③ 重复释放（Double Free）

```cpp
FSkillData* A = new FSkillData();

FSkillData* B = A;

delete A;
delete B;  // 错误，重复释放
```

因此，现代 C++ 通常使用 RAII 和智能指针管理资源生命周期。

---

## 2.2 UE5 的 UObject 内存管理

对于继承自 `UObject` 的对象，UE 提供了自动垃圾回收机制。

```cpp
// 创建一个受到 GC 管理的技能对象
USkillInstance* Skill = NewObject<USkillInstance>(this);
```

开发者通常不需要手动执行：

```cpp
delete Skill; // 错误！不要这样释放 UObject
```

引擎会在垃圾回收过程中，自动识别不再需要的 UObject，并在适当的时候释放其内存。

---

## 2.3 哪些对象受到 GC 管理？

| 类型 | 是否由 UObject GC 管理 | 推荐管理方式 |
|---|---|---|
| UObject | 是 | NewObject |
| AActor | 是 | SpawnActor / Destroy |
| ACharacter | 是 | SpawnActor / Destroy |
| UActorComponent | 是 | 创建组件 / DestroyComponent |
| UUserWidget | 是 | CreateWidget |
| UTexture2D | 是 | 资源系统 + GC |
| UAnimMontage | 是 | 资源系统 + GC |
| UGameplayAbility | 是 | GAS + GC |
| UDataAsset | 是 | 资源系统 + GC |
| USTRUCT 实例 | 否，不能独立回收 | 值语义、所属对象管理 |
| FVector | 否 | 值语义 |
| 普通 C++ 类 | 否 | RAII、智能指针 |
| TSharedPtr 管理的普通对象 | 否 | 引用计数 |
| malloc 分配的内存 | 否 | free 或对应分配器 |

注意，`USTRUCT` 自身虽然不会作为独立的 UObject 被 GC 回收，但是它内部符合条件的 UObject 引用可以被 GC 扫描。

**面试重点：UE 的 UObject GC 只负责 UObject 体系的对象生命周期，普通 C++ 内存依然需要开发者管理。**

---

# 三、GC 核心算法——标记清除算法

UE 使用的是以 **Mark and Sweep（标记清除）** 为基础的垃圾回收机制。

主要分为两个逻辑阶段。

- Mark（标记）：找出仍然存活的对象。
- Sweep（清除）：回收已经不可达的对象。

实际引擎实现还包含不可达对象收集、异步资源清理、分阶段销毁等步骤。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/incremental-garbage-collection-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

## 3.1 什么是可达性分析？

Reachability Analysis（可达性分析）是 GC 最核心的部分。

引擎从一组确定需要保留的对象出发，沿着 GC 能识别的强引用关系，不断查找其他对象。

能够被找到的对象称为：

**Reachable Object（可达对象）**

无法被找到的对象称为：

**Unreachable Object（不可达对象）**

假设当前游戏存在以下对象关系。

```mermaid
flowchart TD
    R["Root Set 根集合"] --> A["GameInstance"]
    R --> B["World 世界"]
    A --> C["背包管理器"]
    C --> D["装备数据"]
    B --> E["玩家角色"]
    E --> F["战斗组件"]
    F --> G["技能实例"]
    G --> H["技能特效资源"]

    I["过期 Buff"] --> J["过期 Buff 数据"]
    J --> I

    K["废弃技能对象"]

    classDef root fill:#1e40af,color:#fff,stroke:#1e3a8a
    classDef live fill:#dcfce7,color:#166534,stroke:#16a34a
    classDef dead fill:#fee2e2,color:#991b1b,stroke:#dc2626

    class R root
    class A,B,C,D,E,F,G,H live
    class I,J,K dead
```

- 🔵 蓝色代表根集合。
- 🟢 绿色代表可达对象。
- 🔴 红色代表不可达对象。

图中省略了部分引擎内部引用关系。

GC 执行后，结果如下。

| 对象 | 是否可达 | 处理结果 |
|---|---|---|
| GameInstance | 是 | 保留 |
| World | 是 | 保留 |
| 背包管理器 | 是 | 保留 |
| 装备数据 | 是 | 保留 |
| 玩家角色 | 是 | 保留 |
| 战斗组件 | 是 | 保留 |
| 技能实例 | 是 | 保留 |
| 技能特效资源 | 是 | 保留 |
| 过期 Buff | 否 | 回收 |
| 过期 Buff 数据 | 否 | 回收 |
| 废弃技能对象 | 否 | 回收 |

这里有一个非常重要的细节。

即使过期 Buff 和过期 Buff 数据相互引用，它们仍然可以被回收，因为从根集合出发，找不到它们。

---

## 3.2 标记清除算法的执行流程

```mermaid
flowchart TD
    A["触发 GC"] --> B["准备对象标记状态"]
    B --> C["收集根对象及其他保留对象"]
    C --> D["遍历对象的强引用"]
    D --> E{"发现新的可达对象？"}
    E -->|是| F["标记为可达并加入待处理队列"]
    F --> D
    E -->|否| G["收集不可达对象"]
    G --> H["BeginDestroy 开始销毁"]
    H --> I{"资源清理完成？"}
    I -->|否| J["等待后续清理"]
    J --> I
    I -->|是| K["FinishDestroy"]
    K --> L["析构并释放对象内存"]
```

可以将其理解成一次对象引用图遍历。

---

## 3.3 手写一个简化版 GC

以下是为了理解原理而编写的伪代码，省略了 UE 的并行任务、对象簇、特殊标记和分阶段销毁。

```cpp
class FSimpleObject
{
public:

    // 是否已经被标记为可达
    bool bReachable = false;

    // 当前对象持有的强引用
    TArray<FSimpleObject*> References;
};
```

### 第一步：重置所有对象的标记状态

```cpp
void ResetMarks()
{
    for (FSimpleObject* Object : AllObjects)
    {
        // 假设所有对象都不可达
        Object->bReachable = false;
    }
}
```

### 第二步：从根集合开始遍历

```cpp
void MarkReachableObjects()
{
    TArray<FSimpleObject*> PendingObjects;

    // 首先将所有根对象加入待处理队列
    for (FSimpleObject* Root : RootObjects)
    {
        Root->bReachable = true;

        PendingObjects.Add(Root);
    }

    // 不断处理待遍历的对象
    while (!PendingObjects.IsEmpty())
    {
        FSimpleObject* Current = PendingObjects.Pop();

        // 遍历当前对象引用的其他对象
        for (FSimpleObject* Ref : Current->References)
        {
            if (Ref == nullptr)
            {
                continue;
            }

            // 已经访问过，避免重复处理和循环引用
            if (Ref->bReachable)
            {
                continue;
            }

            // 标记为可达
            Ref->bReachable = true;

            // 后续继续检查它引用的对象
            PendingObjects.Add(Ref);
        }
    }
}
```

### 第三步：回收不可达对象

```cpp
void Sweep()
{
    for (int32 Index = AllObjects.Num() - 1;
         Index >= 0;
         --Index)
    {
        FSimpleObject* Object = AllObjects[Index];

        if (!Object->bReachable)
        {
            AllObjects.RemoveAtSwap(Index);

            // 此处仅演示普通模拟对象
            // 真正的 UObject 不能这样手动 delete
            delete Object;
        }
    }
}
```

### 时间复杂度

假设：

- N 为需要检查的对象数量。
- E 为需要遍历的引用关系数量。

简化模型的时间复杂度为：

\[
O(N+E)
\]

这也是为什么大量 UObject 和复杂的对象引用关系可能造成 GC 卡顿。

即使某次 GC 最终只回收了 10 个对象，也可能需要检查几十万个存活对象以及大量引用关系。

---

# 四、Root Set（根集合）详解

## 4.1 什么是 Root Set？

Root Set 是 GC 进行可达性分析的重要起点。

只要一个对象能够通过 GC 可识别的强引用链，从根集合或其他引擎保留对象访问到，它通常就不会因为失去引用而被回收。

在游戏运行期间，许多重要对象会通过引擎内部引用关系持续存活。

| 对象 | 存活原因 |
|---|---|
| UEngine | 引擎持有的重要对象 |
| UWorld | 引擎及世界上下文持有 |
| UGameInstance | 游戏运行期间由引擎相关结构持有 |
| ULevel | 通常由 World 持有 |
| AActor | 通常由 Level 等结构持有 |
| UActorComponent | 通常由 Actor 持有 |
| 显式 AddToRoot 的对象 | 直接进入根集合 |

这里需要区分两个概念。

- Root Object：自身就是根对象。
- Reachable Object：可以从根对象沿着引用链找到的对象。

例如，一个正在运行的玩家角色可以是可达对象，但它未必调用过 `AddToRoot()`。

---

## 4.2 AddToRoot 的作用

```cpp
USkillManager* Manager =
    NewObject<USkillManager>();

// 将对象添加到根集合
Manager->AddToRoot();
```

即使后续没有其他普通强引用，该对象也会受到根集合保护。

```cpp
Manager->RemoveFromRoot();
```

调用 `RemoveFromRoot()` 后，对象恢复正常的 GC 可达性判断。

如果其他地方仍然存在强引用，它依旧可以存活。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/UObjectBaseUtility/AddToRoot?lang=en-US\&utm_source=chatgpt.com)

### 引用关系变化

```mermaid
flowchart TD
    R["Root Set"] --> A["SkillManager"]
    A --> B["技能配置"]
    A --> C["技能动画"]
    A --> D["技能特效"]
    D --> E["材质"]
    D --> F["纹理"]

    classDef root fill:#1e40af,color:#fff
    classDef live fill:#dcfce7,color:#166534,stroke:#16a34a
    class R root
    class A,B,C,D,E,F live
```

假设 SkillManager 被添加到根集合，那么通过它持有的强引用，相关技能、动画、特效和纹理也可能被长期保留。

---

## 4.3 AddToRoot 有什么缺点？

```cpp
void CreateManager()
{
    USkillManager* Manager =
        NewObject<USkillManager>();

    Manager->AddToRoot();

    // 函数结束后，局部指针消失
    // 但 Manager 仍然处于根集合
    // 如果没有其他访问入口，后续很难主动解除保护
}
```

可能导致：

- 对象永久驻留内存。
- 关联资源无法释放。
- 切换关卡后仍然引用旧世界对象。
- 游戏退出时产生生命周期清理问题。

### 项目中推荐如何管理？

| 需求 | 推荐方案 |
|---|---|
| 全局管理器 | UGameInstanceSubsystem |
| 世界级管理器 | UWorldSubsystem |
| 玩家管理器 | ULocalPlayerSubsystem |
| 角色技能对象 | UPROPERTY + TObjectPtr |
| 普通 C++ 管理器持有 UObject | FGCObject |
| 短期强制保活 | TStrongObjectPtr |
| 特殊底层生命周期需求 | AddToRoot |

**面试重点：AddToRoot 可以直接阻止对象被正常 GC 回收，但需要明确管理 RemoveFromRoot 的时机，业务层应谨慎使用。**

---

# 五、UPROPERTY 为什么能够防止 GC？

这是 UE 面试中最常见的问题之一。

## 5.1 没有 UPROPERTY 的情况

```cpp
UCLASS()
class UCombatComponent : public UActorComponent
{
    GENERATED_BODY()

public:

    // 普通裸指针，GC 默认无法追踪
    USkillInstance* CurrentSkill = nullptr;

    void CreateSkill()
    {
        CurrentSkill = NewObject<USkillInstance>(this);
    }
};
```

假设没有其他 GC 可识别的强引用。

虽然 `CurrentSkill` 保存着技能对象地址，但是 GC 不知道这个成员需要作为强引用进行扫描。

```mermaid
flowchart TD
    A["Root Set"] --> B["Character"]
    B --> C["CombatComponent"]
    C -.->|"普通裸指针，GC 未追踪"| D["SkillInstance"]

    classDef live fill:#dcfce7,color:#166534,stroke:#16a34a
    classDef dead fill:#fee2e2,color:#991b1b,stroke:#dc2626
    class A,B,C live
    class D dead
```

当 GC 执行后，技能对象可能被回收。

```cpp
// 此时 CurrentSkill 可能已经变成悬空指针
CurrentSkill->Execute();
```

可能直接造成崩溃。

---

## 5.2 正确写法

```cpp
UCLASS()
class UCombatComponent : public UActorComponent
{
    GENERATED_BODY()

public:

    // 将成员纳入反射系统，形成 GC 可以识别的强引用
    UPROPERTY(Transient)
    TObjectPtr<USkillInstance> CurrentSkill;

    void CreateSkill()
    {
        CurrentSkill = NewObject<USkillInstance>(this);
    }

    void ClearSkill()
    {
        // 主动解除强引用
        CurrentSkill = nullptr;
    }
};
```

```mermaid
flowchart TD
    A["Root Set"] --> B["Character"]
    B --> C["CombatComponent"]
    C -->|"UPROPERTY 强引用"| D["SkillInstance"]

    classDef live fill:#dcfce7,color:#166534,stroke:#16a34a
    class A,B,C,D live
```

只要 `CombatComponent` 仍然可达，且 `CurrentSkill` 仍然指向有效的技能对象，GC 就可以通过这个引用找到它。

`Transient` 表示该字段通常不参与持久化保存，不影响这里的 GC 强引用关系。

---

## 5.3 UPROPERTY 底层是怎么实现的？

首先要了解 UE 的反射系统（Reflection）。

假设存在以下代码。

```cpp
UCLASS()
class USkillInstance : public UObject
{
    GENERATED_BODY()

public:

    UPROPERTY()
    TObjectPtr<UAnimMontage> Montage;

    UPROPERTY()
    TObjectPtr<UNiagaraSystem> Effect;

    UPROPERTY()
    float Damage;

    UPROPERTY()
    int32 SkillID;
};
```

编译过程中，UHT（Unreal Header Tool，虚幻头文件工具）会解析这些反射声明，并生成对应的注册代码。

引擎随后建立属性描述信息。

| 成员变量 | 反射属性类型 | 是否包含需要追踪的强引用 |
|---|---|---|
| Montage | FObjectProperty 等对象属性 | 是 |
| Effect | FObjectProperty 等对象属性 | 是 |
| Damage | FFloatProperty | 否 |
| SkillID | FIntProperty | 否 |

GC 可以根据这些元数据，知道一个对象内部哪些位置存放了需要追踪的 UObject 引用。

```mermaid
flowchart TD
    A["C++ UCLASS / UPROPERTY"] --> B["UHT 解析"]
    B --> C["生成反射注册代码"]
    C --> D["UClass / FProperty"]
    D --> E["生成 GC 引用描述信息"]
    E --> F["GC 扫描对象成员"]
    F --> G["找到被引用的 UObject"]
    G --> H["标记为可达"]
```

### 重要结论

`UPROPERTY` 的作用是让相应成员进入 UE 反射体系。

GC 可以利用反射信息找到其中的强引用。

它并不意味着被引用对象永久存活，也不会自动将对象添加到根集合。

如果持有它的对象本身不可达，这条引用链仍然可能整体被回收。

---

# 六、Reference Token Stream 和 GC Schema 底层原理

这是中高级 UE 面试的进阶问题。

## 6.1 为什么需要引用描述信息？

假设一个游戏有 20 万个 UObject。

每个 UObject 平均拥有 50 个属性。

如果 GC 每次都动态分析全部属性类型，那么可能需要处理：

\[
200000\times50=10000000
\]

即 1000 万个属性。

但这些属性中，可能只有少量属性包含 UObject 强引用。

因此引擎会提前整理 GC 所需的引用描述信息。

在 UE 源码和不同版本资料中，经常可以看到以下名称。

| 名称 | 作用 |
|---|---|
| Reference Token Stream | 引用令牌流 |
| GC Schema | GC 引用结构描述 |
| FSchemaBuilder | 构建引用描述信息 |
| EmitReferenceInfo | 输出属性的 GC 引用信息 |
| AssembleReferenceTokenStream | 组装类的 GC 引用信息 |

较新的 UE5 源码中，可以在 `FProperty::EmitReferenceInfo` 的接口中看到 `UE::GC::FSchemaBuilder`，部分旧的函数名称仍然保留了 Token Stream 的命名。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/FProperty/EmitReferenceInfo?utm_source=chatgpt.com)

---

## 6.2 如何通过偏移量查找对象？

例如：

```cpp
UCLASS()
class USkillInstance : public UObject
{
    GENERATED_BODY()

public:

    UPROPERTY()
    int32 SkillID;

    UPROPERTY()
    float Damage;

    UPROPERTY()
    TObjectPtr<UAnimMontage> Montage;

    UPROPERTY()
    TObjectPtr<UNiagaraSystem> Effect;
};
```

假设该对象的内存布局如下，偏移量仅用于举例。

| 内存偏移量 | 成员变量 | 类型 | GC 是否关注 |
|---|---|---|---|
| 0～39 | UObject 基础数据 | 引擎内部数据 | 由引擎处理 |
| 40 | SkillID | int32 | 否 |
| 44 | Damage | float | 否 |
| 48 | Montage | TObjectPtr | 是 |
| 56 | Effect | TObjectPtr | 是 |

那么 GC 可以预先记录：

| 引用类型 | 偏移量 |
|---|---|
| UObject 引用 | 48 |
| UObject 引用 | 56 |

执行 GC 时，根据引用描述定位对应的成员。

简化伪代码如下。

```cpp
for (const FReferenceInfo& Info : ClassReferenceInfo)
{
    // 获取当前对象的起始地址
    uint8* BaseAddress =
        reinterpret_cast<uint8*>(Object);

    // 根据偏移量找到引用字段
    uint8* MemberAddress =
        BaseAddress + Info.Offset;

    // 根据字段类型读取 UObject 引用
    UObject* ReferencedObject =
        ReadObjectReference(MemberAddress, Info.Type);

    // 如果引用有效，继续标记
    if (ReferencedObject)
    {
        MarkReachable(ReferencedObject);
    }
}
```

同一个类的多个实例可以共享类级别的引用描述信息。

实际引擎还需要处理数组、Map、Set、嵌套结构体、原生引用收集回调等情况。

### 这样做有什么好处？

- 避免每次 GC 都重新分析全部属性。
- 跳过与 UObject 引用无关的数据。
- 减少反射类型判断。
- 提高引用遍历效率。

---

# 七、GUObjectArray 全局对象数组

## 7.1 什么是 GUObjectArray？

UE 内部会维护一个全局 UObject 对象注册表。

```cpp
FUObjectArray GUObjectArray;
```

它用于管理引擎中注册的 UObject。

例如：

| ObjectIndex | UObject | SerialNumber | 状态 |
|---|---|---|---|
| 100 | PlayerCharacter | 501 | 有效 |
| 101 | CombatComponent | 502 | 有效 |
| 102 | SkillInstance | 503 | 有效 |
| 103 | BuffInstance | 504 | 待回收 |
| 104 | BossCharacter | 505 | 有效 |

这里的数值仅用于示意。

GC 可以利用这些对象注册信息，管理对象状态、查找对象和执行垃圾回收。

需要注意，**一个对象存在于 GUObjectArray 中，不代表它在 GC 中一定可达。**

否则所有注册进来的对象都无法被回收。

---

## 7.2 FUObjectItem

全局对象数组中的对象槽位使用 `FUObjectItem` 等内部结构进行管理。

简化理解如下。

```cpp
struct FSimpleObjectItem
{
    // UObject 对象地址
    UObject* Object;

    // 内部状态标记
    uint32 Flags;

    // 所属对象簇相关信息
    int32 ClusterRootIndex;

    // 对象序列号
    int32 SerialNumber;
};
```

实际版本可能使用压缩指针、组合标记、原子操作和额外引用计数等优化。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/FUObjectItem?utm_source=chatgpt.com)

这里最重要的两个数据是：

- ObjectIndex（对象索引）。
- SerialNumber（对象序列号）。

它们也是理解 `TWeakObjectPtr` 的关键。

---

# 八、UE5 各种对象指针详解

这是实际开发中最需要掌握的部分。

## 8.1 常用指针对比

| 指针类型 | 是否阻止正常 GC | 是否支持按路径加载 | 主要用途 |
|---|---|---|---|
| `UObject*` | 默认否 | 否 | 临时变量、函数参数 |
| `UPROPERTY() UObject*` | 是，需 UHT 支持 | 否 | 旧版反射强引用 |
| `TObjectPtr<T>` | 单独使用不保证 | 否 | UObject 成员引用 |
| `UPROPERTY() TObjectPtr<T>` | 是 | 否 | UE5 推荐强引用 |
| `TWeakObjectPtr<T>` | 否 | 否 | 目标、缓存、异步回调 |
| `TSoftObjectPtr<T>` | 否 | 是 | 资源按需加载 |
| `TSoftClassPtr<T>` | 否 | 是 | 蓝图类按需加载 |
| `TStrongObjectPtr<T>` | 是 | 否 | 普通 C++ 环境强制保活 |
| `TSharedPtr<T>` | 不适用于管理 UObject | 否 | 普通 C++ 共享所有权 |
| `TUniquePtr<T>` | 不适用于管理 UObject | 否 | 普通 C++ 独占所有权 |

对于普通 UObject 成员，Epic 推荐使用 `UPROPERTY` 配合 `TObjectPtr`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 8.2 TObjectPtr——对象强引用

```cpp
UPROPERTY()
TObjectPtr<USkillInstance> CurrentSkill;
```

适合用于：

- 当前技能实例。
- 角色组件。
- 当前装备对象。
- 正在使用的动画资源。
- 运行中的 Buff 对象。

```cpp
void UCombatComponent::StartSkill()
{
    CurrentSkill = NewObject<USkillInstance>(this);

    CurrentSkill->Execute();
}

void UCombatComponent::EndSkill()
{
    // 解除强引用
    CurrentSkill = nullptr;
}
```

如果没有其他强引用，对象之后就可以被 GC 回收。

### 为什么 UE5 推荐 TObjectPtr？

与传统裸 UObject 指针相比，它能够支持更多引擎功能。

- GC 写屏障。
- 增量可达性分析。
- 编辑器对象访问追踪。
- 对象句柄相关机制。
- Cook 阶段的依赖追踪。

### 高频面试题：TObjectPtr 不加 UPROPERTY 可以防止 GC 吗？

```cpp
TObjectPtr<USkillInstance> Skill;
```

**不能仅凭这个声明保证对象存活。**

GC 需要知道这个成员应该被扫描。

通常应当使用：

```cpp
UPROPERTY()
TObjectPtr<USkillInstance> Skill;
```

或者通过 `AddReferencedObjects` 等机制手动向 GC 报告该引用。

---

## 8.3 TWeakObjectPtr——弱引用

弱引用不会阻止目标对象被 GC 回收。

```cpp
TWeakObjectPtr<AActor> TargetActor;
```

非常适合动作游戏中的锁定目标系统。

```cpp
void UCombatComponent::SetTarget(AActor* Target)
{
    TargetActor = Target;
}

void UCombatComponent::AttackTarget()
{
    // 尝试取得仍然有效的目标
    if (AActor* Target = TargetActor.Get())
    {
        // 对目标执行攻击逻辑
        Attack(Target);
    }
}
```

假设 Boss 已经销毁，弱引用会在解析时识别出目标已经失效。

此时 `Get()` 返回 `nullptr`。

---

## 8.4 TWeakObjectPtr 底层原理

弱引用的核心可以理解为保存两个整数。

```cpp
struct FSimpleWeakObjectPtr
{
    // 对象在全局数组中的索引
    int32 ObjectIndex;

    // 当前对象对应的序列号
    int32 ObjectSerialNumber;
};
```

为什么需要序列号？

因为对象数组的槽位可以被复用。

### 第一阶段：Boss 存活

| 索引 | 对象 | 序列号 |
|---|---|---|
| 100 | Boss_A | 501 |
| 101 | Player | 502 |

弱引用保存：

```cpp
ObjectIndex = 100;
ObjectSerialNumber = 501;
```

### 第二阶段：Boss 死亡并被回收

| 索引 | 对象 | 序列号 |
|---|---|---|
| 100 | 空闲 | 已失效 |
| 101 | Player | 502 |

### 第三阶段：新怪物复用了这个槽位

| 索引 | 对象 | 序列号 |
|---|---|---|
| 100 | Monster_B | 600 |
| 101 | Player | 502 |

虽然索引依旧是 100，但是序列号已经不同。

旧的弱引用就不会错误地访问新怪物。

简化实现如下。

```cpp
UObject* Get() const
{
    // 检查索引是否合法
    if (!IsValidIndex(ObjectIndex))
    {
        return nullptr;
    }

    // 获取对象槽位
    const FSimpleObjectItem& Item =
        ObjectArray[ObjectIndex];

    // 检查是否仍然是原来的对象
    if (Item.SerialNumber != ObjectSerialNumber)
    {
        return nullptr;
    }

    // 检查对象是否已经失效
    if (IsGarbage(Item))
    {
        return nullptr;
    }

    return Item.Object;
}
```

这也是弱指针能够处理对象销毁和槽位复用的原因。

---

## 8.5 TSoftObjectPtr——软引用

`TSoftObjectPtr` 主要用于资源管理。

```cpp
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> AttackMontage;

UPROPERTY(EditAnywhere)
TSoftObjectPtr<UNiagaraSystem> AttackEffect;
```

软引用会记录资源路径等信息。

即使资源尚未加载，也可以保存引用。

```cpp
// 获取已经加载的资源
UAnimMontage* Montage = AttackMontage.Get();
```

如果资源没有加载，返回 `nullptr`。

```cpp
// 同步加载资源，可能造成游戏线程卡顿
UAnimMontage* Montage =
    AttackMontage.LoadSynchronous();
```

大型动作游戏一般更倾向于提前异步加载资源。

### 硬引用与软引用的区别

假设一个角色拥有 100 个技能。

每个技能包括：

- 动画蒙太奇。
- Niagara 特效。
- 音效。
- 材质。
- 贴图。

如果技能配置全部使用硬引用，加载配置时可能连带加载大量依赖资源。

```mermaid
flowchart TD
    A["角色技能配置"] --> B["技能 1"]
    A --> C["技能 2"]
    A --> D["技能 100"]
    B --> E["动画与特效"]
    C --> F["动画与特效"]
    D --> G["动画与特效"]

    classDef heavy fill:#fee2e2,color:#991b1b,stroke:#dc2626
    class E,F,G heavy
```

使用软引用后：

```mermaid
flowchart TD
    A["角色技能配置"] --> B["技能 1 资源路径"]
    A --> C["技能 2 资源路径"]
    A --> D["技能 100 资源路径"]

    B -->|"当前需要，异步加载"| E["动画与特效"]
    C -.->|"暂未加载"| F["磁盘资源"]
    D -.->|"暂未加载"| G["磁盘资源"]

    classDef loaded fill:#dcfce7,color:#166534,stroke:#16a34a
    classDef disk fill:#f1f5f9,color:#475569,stroke:#94a3b8
    class E loaded
    class F,G disk
```

### 软引用加载完成后，会阻止资源被 GC 吗？

**不会。**

如果只保留 `TSoftObjectPtr`，已经加载的资源在失去其他强引用后，仍然可能被回收。

可以通过以下方式保持资源存活。

```cpp
// 配置阶段保存软引用
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> MontageAsset;

// 运行阶段保存强引用
UPROPERTY(Transient)
TObjectPtr<UAnimMontage> LoadedMontage;
```

```cpp
void UCombatComponent::OnMontageLoaded()
{
    // 将已经加载的资源保存为强引用
    LoadedMontage = MontageAsset.Get();
}

void UCombatComponent::ReleaseMontage()
{
    // 不再需要时解除强引用
    LoadedMontage = nullptr;
}
```

也可以维护有效的 `FStreamableHandle`（资源流式加载句柄）。活跃的加载句柄能够保持对应资源驻留。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/FStreamableHandle?application_version=5.5\&utm_source=chatgpt.com)

---

## 8.6 TStrongObjectPtr——显式强引用

适用于普通 C++ 类或某些临时作用域需要保活 UObject 的情况。

```cpp
TStrongObjectPtr<USkillInstance> StrongSkill(
    NewObject<USkillInstance>()
);
```

只要该强引用仍然有效，对象就受到 GC 保护。

```cpp
// 解除强引用
StrongSkill.Reset();
```

它和 `TObjectPtr` 的区别如下。

| 对比项 | TObjectPtr | TStrongObjectPtr |
|---|---|---|
| 是否依赖反射字段或手动引用收集 | 通常需要 | 不需要 |
| 能否使用 UPROPERTY | 可以 | 不可以 |
| 是否适合 UObject 普通成员 | 推荐 | 谨慎使用 |
| 是否适合普通 C++ 类 | 需额外收集机制 | 可以 |
| 是否适合频繁创建销毁 | 相对适合 | 有额外管理开销 |
| 是否可能造成难以回收的引用环 | 普通不可达引用环可回收 | 可能 |

特别要注意，`TStrongObjectPtr` 即使被 Lambda 捕获，仍然可能让对象继续存活。

---

# 九、Outer 详解

这是非常容易答错的面试题。

## 9.1 Outer 是什么？

创建 UObject 时经常会这样写。

```cpp
USkillInstance* Skill =
    NewObject<USkillInstance>(this);
```

这里的 `this` 就是 Outer。

Outer 可以理解为 UObject 的所属对象或者外层对象。

主要用于：

- 对象所属关系。
- 对象命名和路径。
- 查找外层对象。
- 包和序列化上下文。
- 某些引擎内部生命周期管理。

例如：

```cpp
UObject* OuterObject = Skill->GetOuter();
```

可以获得创建时指定的外层对象。

也可以查找指定类型的外层对象。

```cpp
ACharacter* Character =
    Skill->GetTypedOuter<ACharacter>();
```

---

## 9.2 指定 Outer 可以防止子对象被 GC 吗？

```cpp
void UCombatComponent::CreateSkill()
{
    USkillInstance* Skill =
        NewObject<USkillInstance>(this);
}
```

假设 CombatComponent 仍然存活。

Skill 是否一定存活？

**答案是不能保证。**

普通 UObject 的 Outer 关系主要是子对象指向外层对象，指定 Outer 本身不会自动让外层对象强引用所有内部对象。[Epic Developer Community Forums](https://forums.unrealengine.com/t/can-obj-newobject-outer-be-garbage-collected-before-outer/450739?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["Root Set"] --> B["CombatComponent"]
    C["SkillInstance"] -->|"Outer"| B

    classDef live fill:#dcfce7,color:#166534,stroke:#16a34a
    classDef dead fill:#fee2e2,color:#991b1b,stroke:#dc2626
    class A,B live
    class C dead
```

从根集合出发，只能找到 CombatComponent，无法沿着这条 Outer 关系反向找到 SkillInstance。

正确做法：

```cpp
UPROPERTY(Transient)
TObjectPtr<USkillInstance> CurrentSkill;
```

```cpp
CurrentSkill = NewObject<USkillInstance>(this);
```

```mermaid
flowchart TD
    A["Root Set"] --> B["CombatComponent"]
    B -->|"UPROPERTY 强引用"| C["SkillInstance"]
    C -->|"Outer"| B

    classDef live fill:#dcfce7,color:#166534,stroke:#16a34a
    class A,B,C live
```

### 面试总结

| 机制 | 主要作用 |
|---|---|
| Outer | 确定对象所属关系 |
| UPROPERTY 强引用 | 建立 GC 可追踪的引用 |
| AddToRoot | 将对象直接加入根集合 |
| TWeakObjectPtr | 观察对象，不延长其生命周期 |

对于 Actor、Component 和默认子对象，引擎通常还有额外的引用管理机制，需要结合具体实现判断。

---

# 十、循环引用会导致 GC 内存泄漏吗？

## 10.1 普通 C++ 引用计数的循环引用

```cpp
class FObjectB;

class FObjectA
{
public:
    TSharedPtr<FObjectB> B;
};

class FObjectB
{
public:
    TSharedPtr<FObjectA> A;
};
```

```cpp
TSharedPtr<FObjectA> A = MakeShared<FObjectA>();
TSharedPtr<FObjectB> B = MakeShared<FObjectB>();

A->B = B;
B->A = A;

A.Reset();
B.Reset();
```

虽然外部引用已经释放，但是 A 和 B 互相持有共享引用。

双方引用计数都无法归零。

```mermaid
flowchart LR
    A["A 引用计数 1"] --> B["B 引用计数 1"]
    B --> A

    classDef dead fill:#fee2e2,color:#991b1b,stroke:#dc2626
    class A,B dead
```

解决方案通常是将其中一方改为 `TWeakPtr`。

---

## 10.2 UObject GC 的循环引用

```cpp
UCLASS()
class UBuffA : public UObject
{
    GENERATED_BODY()

public:

    UPROPERTY()
    TObjectPtr<UBuffB> B;
};
```

```cpp
UCLASS()
class UBuffB : public UObject
{
    GENERATED_BODY()

public:

    UPROPERTY()
    TObjectPtr<UBuffA> A;
};
```

两个对象互相引用。

```cpp
BuffA->B = BuffB;
BuffB->A = BuffA;
```

当外部强引用全部解除后：

```mermaid
flowchart TD
    R["Root Set"] --> C["角色"]
    C --> D["战斗组件"]

    A["Buff A"] --> B["Buff B"]
    B --> A

    classDef live fill:#dcfce7,color:#166534,stroke:#16a34a
    classDef dead fill:#fee2e2,color:#991b1b,stroke:#dc2626
    class R,C,D live
    class A,B dead
```

虽然 A 和 B 相互引用，但是从根集合无法找到它们，因此可以被 GC 回收。

---

## 10.3 两者对比

| 对比项 | 引用计数 | UE UObject GC |
|---|---|---|
| 判断依据 | 强引用计数是否归零 | 是否存在可达路径 |
| 释放时机 | 通常在最后一个强引用释放时 | GC 执行期间 |
| 普通循环引用 | 可能导致泄漏 | 不可达的引用环可回收 |
| 运行开销 | 引用增减 | 对象图遍历和回收 |
| 卡顿特点 | 分散在引用变更和析构时 | 可能集中产生卡顿 |

需要注意，如果循环引用中存在 `AddToRoot`、`TStrongObjectPtr` 或外部长期持有者，仍然可能导致对象无法回收。

---

# 十一、普通 C++ 类如何参与 GC？——FGCObject

假设我们编写一个普通 C++ 技能管理器。

```cpp
class FSkillManager
{
public:

    TObjectPtr<USkillInstance> CurrentSkill;
};
```

它没有继承 `UObject`，没有经过 UObject 反射属性系统。

GC 默认无法自动扫描其中的成员引用。

这时可以使用 `FGCObject`。

## 11.1 FGCObject 实现示例

```cpp
#include "UObject/GCObject.h"

class FSkillManager : public FGCObject
{
public:

    // 普通 C++ 类持有的 UObject
    TObjectPtr<USkillInstance> CurrentSkill;

    // 技能对象集合
    TArray<TObjectPtr<USkillInstance>> Skills;

    // GC 执行时，引擎会通过注册机制调用此函数
    virtual void AddReferencedObjects(
        FReferenceCollector& Collector) override
    {
        // 将单个对象引用报告给 GC
        Collector.AddReferencedObject(CurrentSkill);

        // 将数组内的所有对象引用报告给 GC
        for (TObjectPtr<USkillInstance>& Skill : Skills)
        {
            Collector.AddReferencedObject(Skill);
        }
    }

    // 调试时显示引用来源
    virtual FString GetReferencerName() const override
    {
        return TEXT("FSkillManager");
    }
};
```

## 11.2 底层原理

`FGCObject` 会通过注册机制参与 GC 引用收集。

```mermaid
flowchart TD
    A["GC 可达性分析"] --> B["GC 引用收集机制"]
    B --> C["已注册的 FGCObject"]
    C --> D["FSkillManager"]
    D --> E["AddReferencedObjects"]
    E --> F["CurrentSkill"]
    E --> G["Skills 数组"]
    F --> H["标记对应 UObject 可达"]
    G --> H
```

只要管理器仍然注册，并通过 Collector 正确报告其引用，就能够保护对应的 UObject。

`FGCObject` 本身依旧由普通 C++ 生命周期机制管理。

### 注意事项

`FGCObject` 实例不适合直接按值存储在可能搬移元素的 UE 容器中。Epic 官方文档明确说明了这种限制。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/FGCObject?utm_source=chatgpt.com)

```cpp
// 不推荐，数组扩容时可能搬移 FGCObject 实例
TArray<FSkillManager> Managers;
```

可以改为：

```cpp
// 管理器本身地址保持稳定
TArray<TUniquePtr<FSkillManager>> Managers;
```

---

# 十二、USTRUCT 和容器中的 GC 引用

## 12.1 TArray 中的对象会被 GC 扫描吗？

正确写法：

```cpp
UPROPERTY()
TArray<TObjectPtr<USkillInstance>> Skills;
```

只要所属对象可达，GC 就会根据反射描述扫描数组中的对象引用。

错误示例：

```cpp
// 默认没有进入 GC 引用收集体系
TArray<TObjectPtr<USkillInstance>> Skills;
```

即使使用了 `TObjectPtr`，也不能仅靠该声明保证数组内对象存活。

---

## 12.2 嵌套 USTRUCT

```cpp
USTRUCT()
struct FSkillRuntimeData
{
    GENERATED_BODY()

    UPROPERTY()
    TObjectPtr<USkillInstance> Skill;

    UPROPERTY()
    TObjectPtr<UAnimMontage> Montage;
};
```

正确使用：

```cpp
UCLASS()
class UCombatComponent : public UActorComponent
{
    GENERATED_BODY()

public:

    UPROPERTY()
    FSkillRuntimeData RuntimeData;

    UPROPERTY()
    TArray<FSkillRuntimeData> SkillList;
};
```

引用链如下。

```mermaid
flowchart TD
    A["CombatComponent"] --> B["RuntimeData"]
    A --> C["SkillList"]
    B --> D["SkillInstance"]
    B --> E["Montage"]
    C --> F["结构体元素"]
    F --> G["SkillInstance"]
```

如果外层结构体变量没有被反射系统追踪：

```cpp
// 缺少外层 UPROPERTY
FSkillRuntimeData RuntimeData;
```

即使结构体内部使用了 `UPROPERTY`，GC 默认也无法通过该外层成员发现内部引用。

**核心原则是从可达对象出发，整个引用访问路径都必须能够被 GC 识别。**

---

# 十三、UObject 的完整生命周期

## 13.1 创建到销毁的整体流程

```mermaid
flowchart TD
    A["NewObject"] --> B["StaticConstructObject_Internal"]
    B --> C["分配内存并注册 UObject"]
    C --> D["构造与属性初始化"]
    D --> E["PostInitProperties"]
    E --> F["正常使用"]
    F --> G["失去最后一条可达强引用"]
    G --> H["GC 判定不可达"]
    H --> I["BeginDestroy"]
    I --> J["IsReadyForFinishDestroy"]
    J -->|"尚未完成"| J
    J -->|"完成"| K["FinishDestroy"]
    K --> L["C++ 析构"]
    L --> M["释放内存及对象槽位"]
```

这是常见运行时创建对象的简化生命周期，加载资产还涉及 `PostLoad` 等流程。

---

## 13.2 BeginDestroy

当对象进入销毁流程时，引擎调用 `BeginDestroy()`。

```cpp
void USkillInstance::BeginDestroy()
{
    // 清理当前对象持有的底层资源

    Super::BeginDestroy();
}
```

主要用于：

- 开始释放底层资源。
- 提交渲染资源释放任务。
- 启动异步资源清理。
- 处理对象销毁阶段的内部清理工作。

为什么不能直接释放？

因为游戏线程认为对象已经不再需要时，渲染线程或者其他底层系统可能仍然在使用对应资源。

---

## 13.3 IsReadyForFinishDestroy

用于判断对象是否已经满足最终销毁条件。

```cpp
bool UMyResource::IsReadyForFinishDestroy()
{
    // 示例：等待渲染线程完成资源释放
    return Super::IsReadyForFinishDestroy()
        && ReleaseFence.IsFenceComplete();
}
```

如果返回 `false`，引擎需要继续等待。

例如：

```mermaid
sequenceDiagram
    participant G as 游戏线程
    participant C as GC
    participant R as 渲染线程

    C->>G: BeginDestroy
    G->>R: 提交资源释放命令
    C->>G: IsReadyForFinishDestroy
    G-->>C: false
    R->>R: 完成资源释放
    C->>G: 再次检查
    G-->>C: true
    C->>G: FinishDestroy
```

---

## 13.4 FinishDestroy

当资源清理完成后，调用：

```cpp
void UMyResource::FinishDestroy()
{
    // 完成最后的内部清理工作

    Super::FinishDestroy();
}
```

之后进入最终析构和内存释放过程。

这些函数共同构成分阶段销毁机制。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-actor-lifecycle?utm_source=chatgpt.com)

---

# 十四、Actor 的 Destroy 和 GC 有什么区别？

这是另一个非常高频的面试问题。

## 14.1 Destroy 是否立即释放内存？

```cpp
Enemy->Destroy();
```

答案是：

**Destroy 不会立即释放 Actor 的 UObject 内存。**

`Destroy()` 发起 Actor 的销毁流程，使其退出正常游戏逻辑。官方 API 将该过程描述为延迟销毁，最终内存释放由后续 GC 完成。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/AActor/Destroy?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["Boss 正常存活"] --> B["生命值归零"]
    B --> C["播放死亡动画"]
    C --> D["调用 Destroy"]
    D --> E["Actor 销毁及 EndPlay 相关流程"]
    E --> F["退出世界中的正常游戏逻辑"]
    F --> G["等待 GC 处理"]
    G --> H["BeginDestroy"]
    H --> I["FinishDestroy"]
    I --> J["释放内存"]
```

---

## 14.2 EndPlay 和 BeginDestroy 的区别

| 对比项 | EndPlay | BeginDestroy |
|---|---|---|
| 所属体系 | Actor、Component 等游戏生命周期 | UObject 销毁生命周期 |
| 主要作用 | 结束游戏逻辑 | 开始底层资源清理 |
| 触发时机 | Destroy、关卡卸载、结束游戏等 | 对象进入实际销毁流程 |
| 是否适合清理战斗逻辑 | 适合 | 通常太晚 |
| 是否适合释放底层渲染资源 | 通常不负责 | 适合 |
| 是否意味着立即释放内存 | 否 | 否 |

对于动作游戏中的 Boss，建议在 `EndPlay` 中处理游戏逻辑清理。

```cpp
void ABossCharacter::EndPlay(
    const EEndPlayReason::Type EndPlayReason)
{
    // 终止技能逻辑
    StopAllSkills();

    // 移除战斗状态
    ClearAllBuffs();

    // 清理绑定到当前对象的定时器
    GetWorldTimerManager().ClearAllTimersForObject(this);

    // 解除事件监听
    UnbindCombatEvents();

    // 释放项目维护的资源引用
    ReleaseCombatAssets();

    Super::EndPlay(EndPlayReason);
}
```

注意，`EndPlay` 也可能由流送关卡卸载触发，某些情况下同一个 Actor 之后还可能重新进入游戏，因此不能将 `EndPlay` 完全等同于对象永久销毁。

---

## 14.3 UPROPERTY 强引用能阻止 Actor 被 Destroy 吗？

```cpp
UPROPERTY()
TObjectPtr<AActor> Target;
```

```cpp
Target->Destroy();
```

即使存在 `UPROPERTY` 强引用，也不能阻止 Actor 被显式销毁。

强引用保护的是正常的可达性回收。

Actor 的显式销毁具有独立的生命周期语义。

因此使用 Actor 前，推荐检查有效性。

```cpp
if (IsValid(Target))
{
    Target->TakeDamage(...);
}
```

---

# 十五、IsValid 与 nullptr 的区别

## 15.1 只检查 nullptr

```cpp
if (Target != nullptr)
{
    Target->Attack();
}
```

只判断指针是否为空。

如果对象已经进入销毁状态，但对应引用尚未被清空，仍然可能得到非空指针。

## 15.2 IsValid

```cpp
if (IsValid(Target))
{
    Target->Attack();
}
```

可以理解为同时检查：

- 指针是否为空。
- UObject 是否已经进入垃圾或无效状态。

简化伪代码：

```cpp
bool IsValid(const UObject* Object)
{
    return Object != nullptr
        && !Object->IsGarbage();
}
```

具体实现会随 UE5 版本变化。

| 对象状态 | `!= nullptr` | `IsValid()` |
|---|---|---|
| 正常对象 | true | true |
| 空指针 | false | false |
| 已被标记为垃圾但地址仍存在 | true | false |
| 已释放内存的悬空裸指针 | 可能为 true | 调用本身可能不安全 |

最后一条非常重要。

**IsValid 无法安全修复已经悬空的任意 C++ 裸指针。**

如果一个成员可能长期保存已经被销毁的对象地址，应当从引用管理上解决问题。

```cpp
TWeakObjectPtr<AActor> Target;
```

```cpp
if (AActor* ValidTarget = Target.Get())
{
    // 使用有效的对象
}
```

---

# 十六、UE5 GC 底层源码调用流程

不同 UE5 小版本在函数拆分、任务调度和内部算法上存在差异，下面列出适合阅读源码的核心入口和逻辑关系。

## 16.1 重要源码文件

主要位于：

`Engine/Source/Runtime/CoreUObject/`

| 源码文件 | 作用 |
|---|---|
| `Private/UObject/GarbageCollection.cpp` | GC 核心算法 |
| `Private/UObject/UObjectGlobals.cpp` | UObject 创建等全局函数 |
| `Private/UObject/UObjectArray.cpp` | 全局对象数组 |
| `Private/UObject/Obj.cpp` | UObject 基础生命周期 |
| `Private/UObject/WeakObjectPtr.cpp` | 弱指针实现 |
| `Public/UObject/UObjectArray.h` | 对象数组结构 |
| `Public/UObject/GCObject.h` | FGCObject |
| `Public/UObject/ObjectPtr.h` | TObjectPtr 相关实现 |
| `Public/UObject/WeakObjectPtr.h` | 弱指针底层结构 |
| `Public/UObject/UObjectGlobals.h` | GC 全局接口 |

---

## 16.2 核心调用关系

```mermaid
flowchart TD
    A["引擎 Tick / 地图切换 / 主动请求"] --> B["CollectGarbage 或 TryCollectGarbage"]
    B --> C["CollectGarbageInternal 等内部入口"]
    C --> D["准备 GC 状态"]
    D --> E["Reachability Analysis 可达性分析"]
    E --> F["遍历反射引用与原生引用"]
    F --> G["Gather Unreachable Objects"]
    G --> H["不可达对象销毁准备"]
    H --> I["IncrementalPurgeGarbage 等清理逻辑"]
    I --> J["FinishDestroy 和内存释放"]
```

这是源码阅读用的逻辑调用图，不同版本下不一定是完全一致的直接函数调用栈。

## 16.3 CollectGarbage

常见接口：

```cpp
void CollectGarbage(
    EObjectFlags KeepFlags,
    bool bPerformFullPurge
);
```

参数含义如下。

| 参数 | 作用 |
|---|---|
| KeepFlags | 具有指定保留标记的对象额外受到保护 |
| bPerformFullPurge | 是否要求执行完整清理 |

测试环境中可以使用：

```cpp
// 触发完整垃圾回收
CollectGarbage(GARBAGE_COLLECTION_KEEPFLAGS, true);
```

完整 GC 可能造成明显卡顿，不建议在实时战斗技能逻辑中频繁调用。

`CollectGarbage` 在其他线程持有 GC 相关锁时还可能等待。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/CollectGarbage?utm_source=chatgpt.com)

---

## 16.4 GC 各阶段作用

| 阶段 | 中文含义 | 核心工作 |
|---|---|---|
| GC Preparation | 回收准备 | 同步状态、准备标记 |
| Mark Objects | 对象标记准备 | 建立本轮可达性判断状态 |
| Reachability Analysis | 可达性分析 | 遍历强引用关系 |
| Gather Unreachable Objects | 收集不可达对象 | 找出需要回收的对象 |
| Unhash Objects | 移除哈希索引 | 使待销毁对象退出相关查找结构 |
| BeginDestroy | 开始销毁 | 启动资源清理 |
| FinishDestroy | 完成销毁 | 完成最终清理 |
| Purge | 清除 | 析构、释放内存及对象槽位 |

源码中的标记实现可能通过交换标记含义等方式优化，未必每轮都物理重置全部对象标志。

---

# 十七、为什么 GC 会造成游戏卡顿？

假设我们开发一款大型开放世界动作游戏。

当前场景有：

| 对象类型 | UObject 数量（假设） |
|---|---:|
| 角色与怪物 | 2,000 |
| ActorComponent | 20,000 |
| 技能对象 | 10,000 |
| Buff 对象 | 15,000 |
| UI 对象 | 5,000 |
| 动画相关对象 | 8,000 |
| 材质与纹理 | 50,000 |
| 其他引擎与场景对象 | 90,000 |
| 总计 | 200,000 |

GC 执行时可能需要进行以下操作。

1. 检查大量 UObject 状态。
2. 遍历大量对象之间的强引用。
3. 收集失去引用的对象。
4. 调用大量对象的销毁函数。
5. 清理资源。
6. 释放内存。
7. 等待其他线程完成相关工作。

---

## 17.1 对帧率的影响

60 FPS 的单帧时间预算为：

\[
\frac{1000}{60}\approx16.67ms
\]

120 FPS 的单帧时间预算为：

\[
\frac{1000}{120}\approx8.33ms
\]

假设正常游戏线程耗时为 10ms，某一帧 GC 额外消耗了 20ms。

| 帧 | 正常逻辑 | GC 耗时 | 总耗时 | 对应瞬时帧率 |
|---|---:|---:|---:|---:|
| 第 1 帧 | 10ms | 0ms | 10ms | 100 FPS |
| 第 2 帧 | 10ms | 0ms | 10ms | 100 FPS |
| 第 3 帧 | 10ms | 20ms | 30ms | 33 FPS |
| 第 4 帧 | 10ms | 0ms | 10ms | 100 FPS |
| 第 5 帧 | 10ms | 0ms | 10ms | 100 FPS |

玩家会感觉到一次明显的顿挫。

在动作游戏中，如果恰好发生在：

- 完美闪避。
- 弹反判定。
- Boss 攻击。
- 高速冲刺。
- 连招输入窗口。

就会严重影响游戏手感。

传统单帧可达性分析需要暂停相关 UObject 处理，尤其容易形成游戏线程耗时尖峰。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/incremental-garbage-collection-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 十八、Parallel GC（并行垃圾回收）

## 18.1 基本原理

传统单线程 GC 中，大量对象引用由一个线程遍历。

并行 GC 会将部分工作分配给多个工作线程。

```mermaid
flowchart TD
    A["GC 任务调度"] --> B["Worker 1"]
    A --> C["Worker 2"]
    A --> D["Worker 3"]
    A --> E["Worker 4"]

    B --> F["处理引用任务"]
    C --> G["处理引用任务"]
    D --> H["处理引用任务"]
    E --> I["处理引用任务"]

    F --> J["同步与完成分析"]
    G --> J
    H --> J
    I --> J
```

例如，假设单线程引用分析需要 20ms。

| 模式 | 假设耗时 |
|---|---:|
| 单线程 | 20ms |
| 双线程 | 12ms |
| 四线程 | 7ms |
| 八线程 | 5ms |

这些数字仅用于演示，实际收益取决于对象图、CPU、缓存和任务同步成本。

## 18.2 为什么不能无限加速？

多个线程可能同时发现同一个对象。

```mermaid
flowchart TD
    A["Worker 1"] --> B["技能对象 A"]
    C["Worker 2"] --> D["技能对象 B"]
    B --> E["共享动画资源"]
    D --> E
```

如果两个线程同时尝试标记共享动画资源，需要确保：

- 对象状态写入是安全的。
- 不会重复执行大量遍历。
- 不会遗漏引用。
- 工作队列正确同步。

因此，并行 GC 需要一定的原子操作和线程同步成本。

### 并行 GC 是否意味着游戏线程完全不卡？

不能保证。

并行 GC 的主要作用是缩短相关阶段的总耗时，游戏线程仍然可能需要等待 GC 工作任务完成。

这涉及两个不同的概念。

| 技术 | 含义 |
|---|---|
| Parallel GC | 多线程同时执行 GC 工作 |
| Incremental GC | 将 GC 工作拆分到多个时间片 |
| Concurrent GC | GC 与程序逻辑在时间上并发执行 |

UE 的并行 GC 不能直接等同于完整的并发 GC。

---

# 十九、Incremental GC（增量垃圾回收）

这是 UE5 中值得重点掌握的进阶知识。

## 19.1 什么是增量 GC？

假设某次 GC 的可达性分析总共需要 20ms。

如果一次性完成，可能造成明显的单帧卡顿。

如果将工作拆分到多帧执行，每帧只处理约 2ms，就能降低单帧压力。

| 帧 | 单帧集中回收 | 增量回收示意 |
|---|---:|---:|
| 第 1 帧 | 20ms | 2ms |
| 第 2 帧 | 0ms | 2ms |
| 第 3 帧 | 0ms | 2ms |
| 第 4 帧 | 0ms | 2ms |
| 第 5 帧 | 0ms | 2ms |
| 第 6 帧 | 0ms | 2ms |
| 第 7 帧 | 0ms | 2ms |
| 第 8 帧 | 0ms | 2ms |
| 第 9 帧 | 0ms | 2ms |
| 第 10 帧 | 0ms | 2ms |

主要目标是降低单帧耗时尖峰。

总工作量还有可能因为额外状态维护略有增加。

---

## 19.2 UE5 增量 GC 的不同阶段

很多人会把下面这些概念混在一起。

| 技术 | 拆分的工作 |
|---|---|
| Incremental Reachability Analysis | 增量可达性分析 |
| Incremental Gather | 增量收集不可达对象 |
| Incremental BeginDestroy | 增量执行开始销毁 |
| Incremental Purge | 增量清理、释放对象 |

早期 UE 就已经包含分阶段销毁、增量清理等机制。

较新 UE5 进一步提供了增量可达性分析，使引用图遍历也可以跨帧执行。

---

## 19.3 UE5 如何开启增量可达性分析？

Epic 官方文档给出了以下配置示例。

```ini
[ConsoleVariables]

gc.AllowIncrementalReachability=1

gc.AllowIncrementalGather=1

gc.IncrementalReachabilityTimeLimit=0.002
```

| 配置项 | 作用 |
|---|---|
| gc.AllowIncrementalReachability | 开启增量可达性分析 |
| gc.AllowIncrementalGather | 开启增量收集 |
| gc.IncrementalReachabilityTimeLimit | 单帧可达性分析的软时间预算，单位为秒 |

`0.002` 即 2ms。

**这里的 2ms 是软时间限制，实际执行可能超出预算。**

需要特别注意，当前 Epic 官方文档仍将增量可达性分析标为实验性功能，并说明其存在多线程安全限制，建议仅在单线程构建中启用。大型多线程商业客户端应结合实际引擎版本、源码修改和压力测试进行评估，不能直接照搬配置上线。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/incremental-garbage-collection-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 二十、Write Barrier（写屏障）详解

这是增量 GC 最重要的技术难点之一。

## 20.1 为什么增量 GC 需要写屏障？

假设存在三个对象。

- A 是已经被扫描的可达对象。
- B 是尚未被标记的对象。
- C 是尚未被扫描的可达对象。

第一帧 GC 开始时：

```mermaid
flowchart TD
    R["Root Set"] --> A["A 已扫描"]
    R --> C["C 等待扫描"]
    C --> B["B 尚未标记"]

    classDef done fill:#dcfce7,color:#166534,stroke:#16a34a
    classDef waiting fill:#fef3c7,color:#92400e,stroke:#d97706
    classDef unknown fill:#f1f5f9,color:#334155,stroke:#64748b
    class A done
    class C waiting
    class B unknown
```

GC 已经检查完 A，但还没有检查 C。

此时第一帧 GC 时间预算耗尽，游戏逻辑继续运行。

假设游戏代码执行：

```cpp
A->Skill = B;

C->Skill = nullptr;
```

引用关系变成：

```mermaid
flowchart TD
    R["Root Set"] --> A["A 已扫描"]
    R --> C["C 等待扫描"]
    A -->|"新增强引用"| B["B 尚未标记"]

    classDef done fill:#dcfce7,color:#166534,stroke:#16a34a
    classDef waiting fill:#fef3c7,color:#92400e,stroke:#d97706
    classDef danger fill:#fee2e2,color:#991b1b,stroke:#dc2626
    class A done
    class C waiting
    class B danger
```

下一帧 GC 继续扫描 C。

发现 C 已经没有引用 B。

而 A 在上一帧已经扫描过，如果不重新扫描，就可能遗漏 B。

最终出现：

- A 正在使用 B。
- GC 却认为 B 不可达。
- B 被错误回收。

这就是跨帧修改对象引用关系产生的问题。

---

## 20.2 写屏障如何解决？

当对象引用发生赋值时，通知正在进行的 GC。

例如：

```cpp
A->Skill = B;
```

简化原理如下。

```cpp
void AssignObject(UObject* NewObject)
{
    // 更新对象引用
    Object = NewObject;

    // 如果当前正在进行增量可达性分析
    if (IsIncrementalGCInProgress())
    {
        // 通知 GC 新引用的对象需要受到保护
        MarkAsReachable(NewObject);
    }
}
```

这就是 Write Barrier（写屏障）。

```mermaid
flowchart TD
    A["TObjectPtr 发生赋值"] --> B{"正在进行增量可达性分析？"}
    B -->|否| C["正常完成赋值"]
    B -->|是| D["触发写屏障"]
    D --> E["标记新引用对象可达"]
    E --> F["确保后续引用得到处理"]
```

UE5 使用 `TObjectPtr` 为增量可达性分析提供相应的写屏障支持。

这也是为什么启用增量可达性分析之前，Epic 要求将相关反射裸指针迁移为 `TObjectPtr`，同时检查手动引用收集逻辑。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/incremental-garbage-collection-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 20.3 三色标记法

为了更容易理解增量 GC，可以使用 Tri-Color Marking（三色标记）模型。

| 颜色 | 含义 |
|---|---|
| 白色 White | 尚未发现的对象 |
| 灰色 Gray | 已经发现，但内部引用尚未扫描完成 |
| 黑色 Black | 已经扫描完成的对象 |

正常流程：

```mermaid
flowchart LR
    A["白色 未发现"] -->|"发现引用"| B["灰色 等待扫描"]
    B -->|"扫描完成"| C["黑色 已完成"]

    classDef white fill:#fff,color:#334155,stroke:#64748b
    classDef gray fill:#94a3b8,color:#111827,stroke:#475569
    classDef black fill:#1e293b,color:#fff,stroke:#0f172a
    class A white
    class B gray
    class C black
```

GC 最终会回收仍然未被发现的白色对象。

写屏障要解决的关键问题之一，就是避免已经扫描完成的对象新增指向未被发现对象的引用，却没有通知 GC。

三色标记是理解算法的概念模型，UE 的实际内部实现不一定使用三个直接命名的颜色字段。

---

# 二十一、GC Cluster（GC 对象簇）

## 21.1 什么是对象簇？

假设一个角色包含以下对象引用关系。

```mermaid
flowchart TD
    A["角色"] --> B["Mesh"]
    A --> C["动画对象"]
    A --> D["武器"]
    B --> E["材质"]
    E --> F["纹理"]
    C --> G["动画资源"]
    D --> H["武器材质"]
```

如果每次 GC 都逐个检查大量长期一起存活的对象，会产生额外开销。

GC Cluster 的思路是将一组符合条件、生命周期高度相关的对象组织成一个整体，从而减少重复的可达性分析工作。

```mermaid
flowchart TD
    R["Root Set"] --> A["Cluster Root 对象簇根"]

    subgraph G["GC Cluster"]
        A --> B["对象 1"]
        A --> C["对象 2"]
        A --> D["对象 3"]
        A --> E["对象 4"]
    end

    A --> F["簇外部引用"]
```

这里用角色结构帮助理解。实际引擎不会自动把任意运行时角色的全部组件和资源都组织成一个 Cluster。

---

## 21.2 GC Cluster 的优缺点

| 优点 | 缺点 |
|---|---|
| 减少重复引用扫描 | 对象生命周期可能被绑定 |
| 降低可达性分析开销 | 部分对象可能延迟释放 |
| 适合大量稳定对象 | 对象簇过大可能造成集中清理卡顿 |
| 减少细粒度标记工作 | 动态引用关系需要额外维护 |

例如，某个对象簇拥有 1000 个对象。

即使其中只有少量对象仍需要使用，整个对象簇也可能继续驻留内存。

Epic 官方文档同样指出，大型 Cluster 虽然可以降低可达性分析成本，但可能带来集中销毁的耗时尖峰。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-object-handling-in-unreal-engine?utm_source=chatgpt.com)

## 21.3 哪些对象适合 Cluster？

| 场景 | 适合程度 |
|---|---|
| 生命周期稳定的静态场景资源 | 高 |
| 蓝图生成类及相关元数据 | 高 |
| 随关卡整体加载卸载的对象 | 高 |
| 生命周期高度一致的资源集合 | 高 |
| 每秒大量创建销毁的技能实例 | 低 |
| 高频变化的 Buff 对象 | 低 |
| 动态生成、频繁死亡的怪物 | 需要专门评估 |

---

# 二十二、动作游戏项目如何优化 GC？

以下是针对类似鸣潮的大型动作游戏给出的工程设计方案，不代表具体商业游戏的实际源码实现。

## 22.1 减少不必要的 UObject

假设每一次攻击命中都会创建一个 UObject。

```cpp
UDamageInfo* DamageInfo =
    NewObject<UDamageInfo>();
```

如果每秒发生 5000 次命中，就会产生大量短生命周期 UObject。

如果伤害数据只需要保存数值，完全可以使用结构体。

```cpp
USTRUCT()
struct FDamageInfo
{
    GENERATED_BODY()

    // 基础伤害
    float Damage = 0.0f;

    // 是否暴击
    bool bCritical = false;

    // 命中位置
    FVector HitLocation = FVector::ZeroVector;

    // 攻击者，观察引用
    TWeakObjectPtr<AActor> Attacker;

    // 受击者，观察引用
    TWeakObjectPtr<AActor> Victim;
};
```

```cpp
FDamageInfo DamageInfo;

DamageInfo.Damage = 100.0f;
DamageInfo.bCritical = true;
DamageInfo.Attacker = Attacker;
DamageInfo.Victim = Victim;

ApplyDamageInfo(DamageInfo);
```

这种方式减少了独立 UObject 创建和 GC 管理开销。

### 推荐设计

| 数据类型 | 推荐实现 |
|---|---|
| 伤害计算参数 | USTRUCT / 普通结构体 |
| 命中检测结果 | FHitResult 等结构体 |
| 技能配置 | DataAsset / DataTable |
| 技能运行时简单数据 | USTRUCT |
| 复杂技能行为对象 | UObject / GameplayAbility |
| Buff 简单数值状态 | USTRUCT / GAS 效果数据 |
| 复杂独立行为 Buff | UObject 或对应 GAS 机制 |
| 输入缓存 | 结构体 + 环形队列 |

---

## 22.2 对象池（Object Pool）

高频创建销毁的对象，可以考虑使用对象池。

常见场景：

- 子弹。
- 投射物。
- 伤害飘字。
- 命中特效。
- 临时战斗对象。
- 可复用怪物。

```mermaid
flowchart TD
    A["需要投射物"] --> B{"对象池有空闲对象？"}
    B -->|有| C["取出已有对象"]
    B -->|无| D["创建新对象"]
    C --> E["初始化并激活"]
    D --> E
    E --> F["执行投射物逻辑"]
    F --> G["命中或超时"]
    G --> H["重置运行状态"]
    H --> I["归还对象池"]
    I --> B
```

### 简化版 UObject 对象池

```cpp
UCLASS()
class USkillObjectPool : public UObject
{
    GENERATED_BODY()

private:

    // 空闲对象，需要保持存活
    UPROPERTY(Transient)
    TArray<TObjectPtr<USkillInstance>> FreeObjects;

    // 使用中的对象，也需要明确保活
    UPROPERTY(Transient)
    TArray<TObjectPtr<USkillInstance>> ActiveObjects;

public:

    USkillInstance* Acquire()
    {
        USkillInstance* Skill = nullptr;

        if (!FreeObjects.IsEmpty())
        {
            // 尝试复用旧对象
            Skill = FreeObjects.Pop().Get();
        }

        if (!IsValid(Skill))
        {
            // 池中没有可复用对象
            Skill = NewObject<USkillInstance>(this);
        }

        ActiveObjects.Add(Skill);

        Skill->Activate();

        return Skill;
    }

    void Release(USkillInstance* Skill)
    {
        if (!IsValid(Skill))
        {
            return;
        }

        // 防止重复归还
        if (ActiveObjects.RemoveSingleSwap(Skill) == 0)
        {
            return;
        }

        // 清除上一次使用产生的状态
        Skill->ResetForPool();

        FreeObjects.Add(Skill);
    }
};
```

实际项目还需要考虑重入、异步回调、池容量以及销毁时机。

### 对象归还时需要重置什么？

| 状态 | 处理方式 |
|---|---|
| 目标对象 | 清空引用 |
| 定时器 | 清理 |
| 委托 | 解除绑定 |
| 技能状态 | 恢复初始值 |
| 异步加载 | 取消或使旧回调失效 |
| 特效 | 停止并回收 |
| 碰撞 | 禁用或重置 |
| Tick | 关闭 |
| 大型资源 | 按使用策略解除引用 |

### 对象池一定能降低 GC 耗时吗？

不一定。

对象池可以减少频繁创建、销毁和内存分配的开销，但池中的对象仍然存活，也可能增加可达性分析工作量。

因此对象池需要：

- 设置最大容量。
- 定期收缩。
- 根据使用频率决定保留数量。
- 清除不必要的资源引用。

---

## 22.3 避免全局管理器持有大量强引用

错误设计：

```cpp
UCLASS()
class UGameCombatSubsystem : public UGameInstanceSubsystem
{
    GENERATED_BODY()

public:

    UPROPERTY()
    TArray<TObjectPtr<USkillInstance>> AllSkills;

    UPROPERTY()
    TArray<TObjectPtr<UAnimMontage>> AllMontages;
};
```

由于 GameInstance 通常跨地图存在，如果数组没有主动清理，可能造成资源长期驻留。

```mermaid
flowchart TD
    A["GameInstance"] --> B["CombatSubsystem"]
    B --> C["旧角色技能对象"]
    B --> D["旧关卡资源缓存"]
    C --> E["技能动画"]
    C --> F["技能特效"]
    D --> G["旧场景材质和纹理"]

    classDef leak fill:#fee2e2,color:#991b1b,stroke:#dc2626
    class C,D,E,F,G leak
```

更合理的设计是根据生命周期划分管理层级。

| 生命周期 | 管理对象 |
|---|---|
| 整个游戏 | GameInstanceSubsystem |
| 当前世界 | WorldSubsystem |
| 当前关卡 | 关卡或对应资源管理模块 |
| 当前角色 | Character / ActorComponent |
| 当前技能 | 技能实例 |
| 单次攻击 | 临时结构体 |

对于仅需要查询的对象，可以使用弱引用。

```cpp
TArray<TWeakObjectPtr<AActor>> TrackedEnemies;
```

对于尚未使用的大型资源，可以使用软引用。

```cpp
UPROPERTY()
TArray<TSoftObjectPtr<UAnimMontage>> SkillMontages;
```

---

## 22.4 合理安排 GC 时机

适合执行较重清理工作的时机：

- 地图切换。
- 加载界面。
- 副本结束。
- 返回主城。
- 战斗结算。
- 大规模资源卸载完成后。

尽量避免：

- Boss 战斗高峰。
- 高速移动。
- 大量怪物同时生成。
- 技能集中释放。
- 高频输入判定阶段。

但也不能无限期推迟 GC，否则会增加内存峰值，并可能让下一次回收更加昂贵。

---

# 二十三、异步加载与 GC 的常见崩溃问题

假设角色请求异步加载技能动画。

```cpp
StreamableManager.RequestAsyncLoad(
    MontageAsset.ToSoftObjectPath(),
    FStreamableDelegate::CreateLambda(
        [this]()
        {
            PlaySkillMontage();
        }
    )
);
```

这个写法存在风险。

在等待加载完成期间，角色或者战斗组件可能已经被销毁。

```mermaid
sequenceDiagram
    participant C as 战斗组件
    participant L as 异步加载系统
    participant G as GC

    C->>L: 请求加载技能动画
    C->>C: 角色离开场景
    G->>C: 回收战斗组件
    L-->>C: 加载完成并执行回调
    Note over C,L: 原始 this 指针可能已经失效
```

### 推荐方案一：弱引用捕获

```cpp
TWeakObjectPtr<UCombatComponent> WeakThis(this);

StreamableManager.RequestAsyncLoad(
    MontageAsset.ToSoftObjectPath(),

    FStreamableDelegate::CreateLambda(
        [WeakThis]()
        {
            // 在游戏线程回调中检查组件是否仍然有效
            UCombatComponent* Self = WeakThis.Get();

            if (!Self)
            {
                return;
            }

            Self->OnMontageLoaded();
        }
    )
);
```

### 推荐方案二：CreateUObject

```cpp
StreamableManager.RequestAsyncLoad(
    MontageAsset.ToSoftObjectPath(),

    FStreamableDelegate::CreateUObject(
        this,
        &UCombatComponent::OnMontageLoaded
    )
);
```

UObject 感知的委托绑定能够避免对已失效的绑定对象直接执行普通成员调用。

### 进一步需要考虑的问题

即使对象仍然存在，技能本身也可能已经被取消。

因此商业项目中通常还会检查：

- 技能是否仍然处于激活状态。
- 当前加载请求是否已经过期。
- 角色是否仍处于当前关卡。
- 是否已经切换武器。
- 对象池中的对象是否已经被复用。

可以引入请求序列号。

```cpp
// 每次开始新请求时更新序列号
const uint64 RequestID = ++CurrentRequestID;

TWeakObjectPtr<UCombatComponent> WeakThis(this);

StreamableManager.RequestAsyncLoad(
    MontageAsset.ToSoftObjectPath(),

    FStreamableDelegate::CreateLambda(
        [WeakThis, RequestID]()
        {
            UCombatComponent* Self = WeakThis.Get();

            if (!Self)
            {
                return;
            }

            // 旧请求已经失效
            if (Self->CurrentRequestID != RequestID)
            {
                return;
            }

            Self->OnMontageLoaded();
        }
    )
);
```

**对象有效性和业务有效性需要分别检查。**

另外，弱引用解决的是对象生命周期检查问题，不能自动保证 UObject 成员函数在工作线程上访问安全。一般将 UObject 相关操作安排回游戏线程执行。

---

# 二十四、GC 问题如何排查？

## 24.1 常用控制台命令

以下命令适用于支持对应调试功能的编辑器或开发构建。

| 命令 | 作用 |
|---|---|
| `obj gc` | 手动触发垃圾回收 |
| `obj list` | 查看 UObject 列表和统计 |
| `obj list class=SkillInstance` | 查看指定类的对象 |
| `obj list class=Texture2D` | 查看纹理对象 |
| `obj refs name=对象名称 shortest` | 查找到对象的最短引用链 |
| `stat game` | 查看游戏线程相关耗时 |
| `stat memory` | 查看内存统计 |
| `memreport -full` | 输出完整内存报告 |
| `gc.CollectGarbageEveryFrame 1` | 每帧执行 GC，用于压力测试，视版本支持情况使用 |

其中 `obj list`、`obj refs` 和 `obj gc` 对于 UObject 生命周期排查尤其有用。[Epic Developer Community](https://dev.epicgames.com/community/learning/tutorials/3DKR/unreal-engine-debogage-avance-dans-l-unreal-engine?utm_source=chatgpt.com)

---

## 24.2 如何排查对象为什么没有被 GC？

假设玩家已经离开副本，但是大量技能实例仍然存在。

### 第一步：查看对象数量

```text
obj list class=SkillInstance
```

假设发现 3000 个技能对象。

### 第二步：手动执行 GC

```text
obj gc
```

### 第三步：再次查看数量

```text
obj list class=SkillInstance
```

如果依然存在大量本应释放的对象，说明可能存在持续引用。

### 第四步：查找引用链

```text
obj refs name=SkillInstance_123 shortest
```

实际排查时优先使用 `obj list` 中得到的完整对象路径，避免重名。

假设发现以下引用链。

```mermaid
flowchart TD
    A["Root Set"] --> B["GameInstance"]
    B --> C["SkillSubsystem"]
    C --> D["CachedSkills 数组"]
    D --> E["SkillInstance_123"]
    E --> F["技能特效资源"]
```

这时就可以定位到 `CachedSkills` 缓存数组没有被清理。

```cpp
// 副本退出时移除不再需要的缓存
CachedSkills.Reset();
```

然后继续检查是否还有其他强引用。

---

## 24.3 如何排查对象被错误回收？

假设某个技能在运行几分钟后随机崩溃。

常见原因包括：

- UObject 成员忘记添加 UPROPERTY。
- 普通 C++ 类没有实现 FGCObject。
- 异步回调捕获裸指针。
- 容器没有被 GC 追踪。
- 结构体外层成员缺少反射声明。
- 错误地认为 Outer 可以保证存活。
- 资源只使用软引用，没有运行时保活。

可以在测试环境中提高 GC 触发频率，尽量让问题稳定复现。

```text
gc.CollectGarbageEveryFrame 1
```

测试完成后关闭。

```text
gc.CollectGarbageEveryFrame 0
```

不要将这类压力测试配置用于正式发布版本。

---

## 24.4 如何使用 Unreal Insights 分析 GC 卡顿？

打开 Unreal Insights 的 Timing Insights，观察游戏线程和工作线程的耗时。

重点搜索以下关键词。

| 事件关键词 | 可能存在的问题 |
|---|---|
| CollectGarbage | 整体 GC 耗时过高 |
| Reachability Analysis | 存活对象和引用关系过多 |
| GatherUnreachableObjects | 不可达对象收集开销 |
| Unhash | 大量对象集中退出查找结构 |
| BeginDestroy | 对象销毁准备开销过高 |
| FinishDestroy | 最终销毁处理耗时 |
| IncrementalPurgeGarbage | 对象清理压力 |
| Wait | 等待其他线程或资源清理 |

事件名称可能随引擎版本变化。

同时可以使用 Memory Insights 分析内存分配、释放、调用栈和长期存活的分配记录。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/memory-insights-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 不同瓶颈对应的优化方向

| 性能问题 | 优化方式 |
|---|---|
| Reachability Analysis 耗时高 | 减少 UObject 数量、引用数量，评估 Cluster |
| BeginDestroy 耗时高 | 避免集中销毁，检查资源清理逻辑 |
| FinishDestroy 耗时高 | 排查底层资源释放及同步等待 |
| 大量临时对象 | 结构体替代、对象池 |
| GC 后内存仍然很高 | 排查强引用链、资源缓存、分配器保留内存 |
| 地图切换后对象不释放 | 排查 GameInstance、Subsystem、静态缓存 |
| 异步回调崩溃 | 弱引用、请求取消、请求序列号 |

还需要注意，GC 回收对象后，进程占用内存未必立即下降，因为内存分配器可能保留已经释放的内存块供后续复用。

---

# 二十五、GC 高频面试题及参考答案

## 1. UE5 的 GC 原理是什么？★★★★★

UE5 使用基于标记清除的垃圾回收机制管理 UObject。

引擎从根集合及其他保留对象出发，通过反射属性、原生引用收集机制等遍历对象引用图，标记所有可达对象。

遍历完成后，收集不可达对象，经过 BeginDestroy、IsReadyForFinishDestroy、FinishDestroy 等阶段，最终析构和释放内存。

为了降低性能开销，还支持并行 GC、GC Cluster、分阶段清理以及实验性的增量可达性分析等机制。

---

## 2. UPROPERTY 为什么可以防止 GC？★★★★★

UPROPERTY 使相应字段进入 UE 反射体系。

UHT 生成反射注册代码，引擎建立 FProperty 等属性描述，并整理 GC 所需的引用信息。

GC 执行可达性分析时，可以根据这些信息找到字段中的 UObject 强引用。

前提是持有该字段的对象本身可达。

---

## 3. TObjectPtr 和 UObject* 有什么区别？★★★★★

裸指针本身通常不提供 GC 引用追踪能力。

TObjectPtr 是 UE 提供的 UObject 指针包装类型，可以支持对象句柄、访问追踪和增量 GC 写屏障等机制。

UE5 中持久化 UObject 成员推荐使用 `UPROPERTY() TObjectPtr<T>`。

---

## 4. TObjectPtr 不加 UPROPERTY 能阻止 GC 吗？★★★★★

通常不能。

TObjectPtr 本身不会自动让一个普通成员进入 GC 引用扫描范围。

需要通过 UPROPERTY、AddReferencedObjects 或其他有效的引擎引用收集机制建立可追踪的强引用。

---

## 5. UE 的循环引用会导致内存泄漏吗？★★★★★

普通 UObject 强引用形成的不可达引用环可以被 GC 回收。

因为 UE 主要通过可达性分析判断对象存活。

如果引用环仍然能够从根集合访问到，或者具有显式保活引用，则依然无法正常回收。

---

## 6. Outer 可以防止对象被 GC 吗？★★★★★

不能仅通过指定 Outer 保证普通子对象存活。

Outer 主要描述对象所属关系，子对象可以通过 Outer 找到外层对象。

如果外层对象需要长期持有子对象，通常还需要使用 UPROPERTY 强引用或其他引用收集机制。

---

## 7. TWeakObjectPtr 的底层原理是什么？★★★★★

弱指针主要使用对象索引和序列号识别目标 UObject。

访问时通过全局对象数组找到对应槽位，检查序列号和对象状态。

当对象被回收，或者原来的槽位被其他对象复用时，旧弱指针能够识别目标失效。

---

## 8. TSoftObjectPtr 和 TWeakObjectPtr 有什么区别？★★★★★

| TWeakObjectPtr | TSoftObjectPtr |
|---|---|
| 观察运行时对象 | 记录资源路径 |
| 不阻止 GC | 不阻止 GC |
| 目标失效后无法通过它重新加载 | 可以根据资源路径重新加载 |
| 适合敌人、角色、运行时缓存 | 适合动画、特效、纹理等资源 |

---

## 9. Actor 调用 Destroy 后会立即释放内存吗？★★★★★

不会。

Destroy 会发起 Actor 的游戏生命周期销毁流程，使其退出正常游戏逻辑。

后续由 GC 处理 UObject 的实际销毁和内存回收。

---

## 10. 普通 C++ 类如何持有 UObject？★★★★★

常见方式有三种。

- 继承 FGCObject，实现 AddReferencedObjects。
- 使用 TStrongObjectPtr 显式保活。
- 如果只需要观察对象，使用 TWeakObjectPtr。

不应使用普通 TSharedPtr 或 TUniquePtr 接管 UObject 的销毁权。

---

## 11. AddToRoot 有什么风险？★★★★★

AddToRoot 会将对象直接加入根集合。

如果没有及时调用 RemoveFromRoot，对象以及它强引用的大量资源都可能长期驻留内存。

业务管理器通常优先使用 Subsystem 或与生命周期匹配的 UObject 引用管理方案。

---

## 12. GC 为什么会卡顿？★★★★★

GC 需要遍历大量 UObject 和对象引用关系，同时执行不可达对象收集、资源清理、对象析构和内存释放。

部分阶段可能要求暂停游戏线程相关工作，或者等待其他工作线程完成，因此会出现单帧耗时尖峰。

---

## 13. 如何优化 GC？★★★★★

- 减少不必要的 UObject。
- 高频临时数据使用结构体。
- 合理使用对象池。
- 减少全局长期强引用。
- 资源使用软引用和按需加载。
- 评估 GC Cluster 和并行 GC。
- 合理安排垃圾回收时机。
- 使用 Unreal Insights 定位具体耗时阶段。
- 根据引擎版本评估增量 GC。

---

## 14. 什么是增量 GC？★★★★★

增量 GC 将部分垃圾回收工作拆分到多个帧或者多个时间片执行，降低单帧回收耗时。

跨帧执行可达性分析时，游戏逻辑可能修改对象引用关系，因此需要写屏障等机制保证引用不会被遗漏。

---

## 15. 为什么增量 GC 需要写屏障？★★★★

因为已经扫描完成的对象，在后续帧中可能新增对未标记对象的强引用。

如果 GC 不知道这次引用变化，就有可能错误回收仍然需要使用的对象。

写屏障会在引用赋值时通知 GC，将相关对象纳入可达性处理流程。

---

## 16. 对象池一定可以优化 GC 吗？★★★★★

对象池能够减少频繁创建、销毁和内存分配的开销。

但是对象池长期持有大量 UObject，也会增加内存占用和可达性分析成本。

因此需要同时控制对象池容量、复用频率、空闲回收策略和资源引用。

---

## 17. 如何避免技能对象在战斗过程中被错误回收？★★★★★

将技能的生命周期与角色战斗组件、ASC 或对应的技能管理模块绑定。

运行中的 UObject 技能实例使用可被 GC 追踪的强引用保存，锁定目标等观察关系使用弱引用，技能资源配置使用软引用，加载完成后通过有效句柄或强引用保活。

技能结束后清理委托、定时器、异步请求以及不再需要的强引用。

---

# 二十六、最后总结

UE5 GC 的整个知识体系可以归纳为下面这张图。

```mermaid
flowchart TD
    A["UE5 GC 垃圾回收"]

    A --> B["对象管理"]
    A --> C["引用管理"]
    A --> D["回收算法"]
    A --> E["性能优化"]

    B --> B1["GUObjectArray"]
    B --> B2["UObject 生命周期"]
    B --> B3["Root Set"]

    C --> C1["UPROPERTY / TObjectPtr"]
    C --> C2["弱引用 / 软引用"]
    C --> C3["FGCObject"]
    C --> C4["AddToRoot"]

    D --> D1["可达性分析"]
    D --> D2["标记清除"]
    D --> D3["分阶段销毁"]

    E --> E1["并行 GC"]
    E --> E2["增量 GC 与写屏障"]
    E --> E3["GC Cluster"]
    E --> E4["对象池与资源管理"]
```

对于中高级 UE5 动作游戏客户端岗位，建议优先掌握以下五个核心问题。

1. **GC 如何判断一个 UObject 是否应该被回收？**
2. **UPROPERTY 如何通过反射系统建立 GC 引用关系？**
3. **TObjectPtr、TWeakObjectPtr、TSoftObjectPtr 底层有什么区别？**
4. **如何解决战斗对象错误回收、资源泄漏和异步回调崩溃？**
5. **如何通过 Unreal Insights 定位和优化 GC 卡顿？**

这五个问题掌握之后，再深入研究 `GarbageCollection.cpp`、GC Schema、并行引用遍历、对象簇和增量 GC 写屏障，就能够将日常业务开发与引擎底层原理联系起来。
