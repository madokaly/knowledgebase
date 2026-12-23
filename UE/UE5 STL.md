# UE5 STL 详解（游戏客户端开发与面试）

在 UE5 游戏客户端开发中，所谓的 **UE STL**，通常指 UE 自己实现的一套泛型容器、算法、迭代器、内存分配器以及智能指针等基础工具。

严格来说，STL（Standard Template Library，标准模板库）属于标准 C++，而 UE5 提供了自己的容器体系，例如 `TArray`、`TMap`、`TSet`，同时也允许使用标准 C++ 库。

对于 UE5 动作游戏客户端开发，尤其是类似《鸣潮》的战斗系统、技能系统、怪物 AI、资源管理和对象池，容器的选择直接影响性能、内存占用以及程序稳定性。

本文按照**使用方法 → 底层实现 → 内存管理 → 性能优化 → 商业项目应用 → 高频面试题**的顺序讲解。

---

# 一、UE5 STL 整体知识体系

## 1.1 UE5 容器和标准 STL 对照表

以下星级代表建议的面试复习优先级。

| UE5 | 标准 C++ STL 近似对应 | 中文名称 | 优先级 |
|---|---|---|---|
| `TArray` | `std::vector` | 动态数组 | ★★★★★ |
| `TMap` | `std::unordered_map` | 哈希映射表 | ★★★★★ |
| `TSet` | `std::unordered_set` | 哈希集合 | ★★★★★ |
| `TQueue` | `std::queue` | 队列 | ★★★★ |
| `TArray` 的 Push/Pop | `std::stack` | 栈 | ★★★★ |
| `TArray` 的 Heap 系列 | `std::priority_queue` | 优先队列 | ★★★★ |
| `TArrayView` | `std::span` | 数组视图 | ★★★★ |
| `TStaticArray` | `std::array` | 定长数组 | ★★★ |
| `TDoubleLinkedList` | `std::list` | 双向链表 | ★★★ |
| `TMultiMap` | `std::unordered_multimap` | 多值哈希映射 | ★★★ |
| `TSparseArray` | 无直接对应 | 稀疏数组 | ★★★★ |
| `TBitArray` | `std::vector<bool>` | 位数组 | ★★★ |
| `TPair` | `std::pair` | 键值对 | ★★★★ |
| `TTuple` | `std::tuple` | 元组 | ★★★ |
| `TOptional` | `std::optional` | 可选值 | ★★★★ |
| `TSharedPtr` | `std::shared_ptr` | 共享智能指针 | ★★★★★ |
| `TWeakPtr` | `std::weak_ptr` | 弱智能指针 | ★★★★★ |
| `TUniquePtr` | `std::unique_ptr` | 独占智能指针 | ★★★★★ |
| `TFunction` | `std::function` | 函数包装器 | ★★★★ |
| `MoveTemp` | `std::move` | 移动语义转换 | ★★★★★ |
| `Forward` | `std::forward` | 完美转发 | ★★★★ |
| `Algo::Sort` | `std::sort` | 排序算法 | ★★★★★ |

注意这些类型是功能上的近似对应，底层实现、内存布局和接口行为可能不同。

**最重要的是 TArray、TMap、TSet，建议优先彻底掌握这三个容器。**

---

## 1.2 STL 的六大组成部分

```mermaid
flowchart TD
    A["泛型编程体系"]
    A --> B["容器 Container"]
    A --> C["算法 Algorithm"]
    A --> D["迭代器 Iterator"]
    A --> E["仿函数 Functor"]
    A --> F["适配器 Adapter"]
    A --> G["分配器 Allocator"]

    B --> B1["TArray / TMap / TSet"]
    C --> C1["Sort / Find / Remove"]
    D --> D1["CreateIterator"]
    E --> E1["Lambda / operator()"]
    F --> F1["栈 / 队列 / 堆"]
    G --> G1["TInlineAllocator 等"]
```

| 组成部分 | 作用 |
|---|---|
| Container（容器） | 负责存储和组织数据 |
| Algorithm（算法） | 负责排序、查找、删除等操作 |
| Iterator（迭代器） | 提供统一的数据访问方式 |
| Functor（仿函数） | 自定义排序、比较、筛选规则 |
| Adapter（适配器） | 对已有结构进行封装，提供特定操作方式 |
| Allocator（分配器） | 决定容器如何申请、释放和管理内存 |

---

# 二、为什么 UE5 要自己实现一套 STL？

这是 UE 客户端面试中非常常见的问题。

## 2.1 与 UE 的反射系统结合

标准 C++ 可以这样写。

```cpp
#include <vector>

std::vector<int32> SkillIDs;
```

但是下面这种写法无法直接通过 UE 的反射处理。

```cpp
// 错误：UHT 不支持将 std::vector 直接声明为反射属性
UPROPERTY(EditAnywhere, BlueprintReadWrite)
std::vector<int32> SkillIDs;
```

UE 提供的容器可以这样使用。

```cpp
// 可以通过编辑器配置，也可以暴露给蓝图
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Combat")
TArray<int32> SkillIDs;
```

UE 的 UHT（Unreal Header Tool，虚幻头文件工具）会解析反射相关声明，生成支持 UObject 系统的代码。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-header-tool-for-unreal-engine?utm_source=chatgpt.com)

在满足类型和属性要求的情况下，UE 容器可以参与：

- Reflection（反射系统）
- Blueprint（蓝图系统）
- Garbage Collection（垃圾回收）
- Serialization（序列化）
- Editor（编辑器属性编辑）
- Network Replication（网络复制，具体支持取决于容器和复制方案）

---

## 2.2 与 GC 垃圾回收系统结合

假设角色拥有多个运行时技能对象。

```cpp
UPROPERTY()
TArray<TObjectPtr<UMySkill>> Skills;
```

只要角色处于 GC 可达的引用链中，GC 就可以通过该属性找到技能对象。

```mermaid
flowchart TD
    A["GC Root 根对象"] --> B["可达的角色对象"]
    B --> C["UPROPERTY Skills"]
    C --> D["技能对象 A"]
    C --> E["技能对象 B"]
    C --> F["技能对象 C"]
```

如果改成下面的形式。

```cpp
std::vector<UMySkill*> Skills;
```

默认情况下，GC 不会自动扫描这个标准容器中的 UObject 引用。

同样需要注意，普通的 UE 容器成员也不会因为使用了 `TArray` 就自动加入 GC 引用链。

```cpp
// 没有反射标记，也没有显式向 GC 报告引用
TArray<TObjectPtr<UMySkill>> Skills;
```

**容器类型、反射属性和对象引用类型需要结合起来考虑。**

---

## 2.3 更方便控制内存分配

UE 提供了多种内存分配策略。

```cpp
// 默认分配器
TArray<int32> A;

// 内联分配器
TArray<int32, TInlineAllocator<16>> B;
```

例如一次近战攻击通常只命中几个敌人，可以通过内联存储减少临时数组的堆内存分配。

这在高频执行的战斗逻辑、动画更新、物理检测中非常有用。

---

## 2.4 UE 项目能否使用标准 STL？

**完全可以。**

Epic 的 C++ 编码规范允许使用标准库，并且对 `std::atomic`、`std::type_traits` 等功能有明确的使用建议，同时强调接口风格的一致性。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine?utm_source=chatgpt.com)

实际项目可以按照下面的原则选择。

| 使用场景 | 推荐选择 |
|---|---|
| UE Gameplay 业务代码 | UE 容器 |
| 蓝图交互 | UE 容器 |
| UObject 引用管理 | UE 对象指针体系 |
| 第三方 SDK | 标准 STL 或 SDK 指定类型 |
| 独立数学算法库 | 标准 STL |
| 跨引擎共享模块 | 标准 STL |
| 原子变量 | `std::atomic` |
| 标准类型萃取 | `std::type_traits` |
| 需要有序键遍历、范围查找 | 可考虑 `std::map` |

UE 容器和标准 STL 的性能没有绝对的高低之分，需要根据数据规模、访问方式、分配策略和目标平台进行测试。

---

# 三、TArray 动态数组 ★★★★★

`TArray` 是 UE5 游戏开发中最常用的容器。

对应标准 STL 的 `std::vector`。

## 3.1 基本使用

```cpp
// 创建一个存储技能 ID 的动态数组
TArray<int32> SkillIDs;

// 添加元素
SkillIDs.Add(1001);
SkillIDs.Add(1002);
SkillIDs.Add(1003);

// 获取元素数量
int32 Count = SkillIDs.Num();

// 获取第一个元素
int32 FirstID = SkillIDs[0];

// 获取最后一个元素
int32 LastID = SkillIDs.Last();

// 判断是否为空
bool bEmpty = SkillIDs.IsEmpty();

// 判断是否存在
bool bContains = SkillIDs.Contains(1002);

// 判断索引是否合法
if (SkillIDs.IsValidIndex(1))
{
    int32 ID = SkillIDs[1];
}
```

初始化也可以直接使用列表。

```cpp
TArray<int32> SkillIDs = {1001, 1002, 1003};
```

---

## 3.2 TArray 底层原理

TArray 的核心特点是**连续内存存储**。

假设数组中有五个 `int32`，当前容量为八。

| 下标 | 内存地址（示意） | 数据 |
|---|---|---|
| 0 | 0x1000 | 10 |
| 1 | 0x1004 | 20 |
| 2 | 0x1008 | 30 |
| 3 | 0x100C | 40 |
| 4 | 0x1010 | 50 |
| 5 | 0x1014 | 空闲 |
| 6 | 0x1018 | 空闲 |
| 7 | 0x101C | 空闲 |

底层可以简化理解为下面的结构。

```cpp
// 教学简化模型，非 UE 完整源码
template<typename ElementType>
class TArray
{
private:

    // 指向元素存储区域
    ElementType* Data;

    // 当前有效元素数量
    int32 ArrayNum;

    // 当前分配容量
    int32 ArrayMax;
};
```

实际 UE 源码通过分配器实例管理存储空间，不同分配器的内部布局可能不同。

核心源码位于：

```text
Engine/Source/Runtime/Core/Public/Containers/Array.h
```

### 三个重要概念

| 方法 | 含义 | 示例 |
|---|---|---|
| `Num()` | 当前有效元素数量 | 5 |
| `Max()` | 当前可容纳的元素数量 | 8 |
| `GetSlack()` | 空闲容量 | 3 |
| `GetData()` | 获取底层数据地址 | 0x1000 |
| `GetAllocatedSize()` | 查询容器分配的内存字节数 | 取决于分配器 |

其中：

\[
Slack = Max - Num
\]

UE 会保留一定的空闲容量，减少每次添加元素都重新申请内存的情况。具体扩容比例由分配器和引擎实现决定。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/array-containers-in-unreal-engine?utm_source=chatgpt.com)

---

## 3.3 为什么 TArray 随机访问是 O(1)？

因为元素连续存储，可以通过地址计算直接定位。

\[
Address(i)=BaseAddress+i\times sizeof(T)
\]

例如：

```cpp
TArray<int32> Numbers = {10, 20, 30, 40, 50};

int32 Value = Numbers[3];
```

可以简化理解为：

```cpp
int32 Value = *(Numbers.GetData() + 3);
```

CPU 可以直接计算目标地址，无须从第一个元素开始遍历。

### 时间复杂度

| 操作 | 时间复杂度 |
|---|---|
| 下标访问 | O(1) |
| 尾部添加 | 均摊 O(1) |
| 扩容搬迁 | O(n) |
| 头部插入 | O(n) |
| 中间插入 | O(n) |
| 按值查找 | O(n) |
| 按下标有序删除 | O(n) |
| 已知下标的交换删除 | 通常 O(1)，不考虑缩容 |
| 二分查找 | O(log n)，要求有序 |
| 常规比较排序 | 通常 O(n log n) |

---

## 3.4 TArray 扩容机制详解

假设当前数组已经填满。

```cpp
Num = 4;
Max = 4;
```

继续执行：

```cpp
Array.Add(50);
```

此时需要扩容。

```mermaid
flowchart TD
    A["调用 Add"] --> B{"剩余容量足够？"}
    B -->|是| C["在末尾构造新元素"]
    B -->|否| D["计算新的容量"]
    D --> E["分配器调整存储空间"]
    E --> F{"需要更换地址？"}
    F -->|是| G["搬迁已有元素并释放旧存储"]
    F -->|否| H["继续使用原地址"]
    G --> C
    H --> C
    C --> I["完成添加"]
```

扩容的主要性能开销包括：

1. 申请或调整内存。
2. 搬迁原有数据。
3. 回收旧内存。
4. 可能造成 CPU Cache（高速缓存）失效。
5. 可能导致之前保存的指针和引用失效。

### 高频面试题：为什么尾部添加是均摊 O(1)？

因为动态数组通常会一次申请超过当前需求的容量。

假设使用一个简化的两倍扩容模型。

| 添加数量 | 容量 | 是否扩容 |
|---|---|---|
| 1 | 1 | 是 |
| 2 | 2 | 是 |
| 3 | 4 | 是 |
| 4 | 4 | 否 |
| 5 | 8 | 是 |
| 6 | 8 | 否 |
| 7 | 8 | 否 |
| 8 | 8 | 否 |

虽然某一次扩容可能需要搬迁大量元素，但是大量连续添加操作的平均成本仍然为常数级。

这里的两倍扩容仅用于解释均摊复杂度，UE 实际扩容策略不能假定为固定两倍。

---

## 3.5 Reserve 和 SetNum 的区别

这是非常容易考到的知识点。

### Reserve：预申请容量

```cpp
TArray<int32> Array;

// 提前申请至少容纳 100 个元素的空间
Array.Reserve(100);

UE_LOG(LogTemp, Warning, TEXT("Num = %d"), Array.Num());
// Num = 0
```

此时不能直接访问：

```cpp
// 错误！当前有效元素数量为 0
Array[0] = 100;
```

正确写法：

```cpp
Array.Add(100);
```

### SetNum：修改有效元素数量

```cpp
TArray<int32> Array;

Array.SetNum(100);

// 合法
Array[0] = 100;
Array[99] = 200;
```

### 对比

| 方法 | 是否改变 Num | 是否可能分配内存 | 新增元素处理 |
|---|---|---|---|
| `Reserve(100)` | 否 | 是 | 不创建元素 |
| `SetNum(100)` | 是 | 是 | 默认构造或初始化 |
| `SetNumZeroed(100)` | 是 | 是 | 新增区域按字节清零 |
| `SetNumUninitialized(100)` | 是 | 是 | 新增区域不执行常规初始化 |
| `Init(10, 100)` | 是 | 是 | 创建 100 个值为 10 的元素 |

`SetNumUninitialized` 常用于能够安全覆盖写入的简单数据。

```cpp
TArray<float> DamageValues;

DamageValues.SetNumUninitialized(100);

for (int32 i = 0; i < DamageValues.Num(); ++i)
{
    DamageValues[i] = CalculateDamage(i);
}
```

对于 `FString` 或带有复杂构造、析构行为的类型，不能随意使用未初始化或按字节清零的接口。

---

## 3.6 Add 和 Emplace 的区别

### Add：添加已有对象

```cpp
struct FSkillData
{
    int32 SkillID;
    FString SkillName;

    FSkillData(int32 InID, const FString& InName)
        : SkillID(InID)
        , SkillName(InName)
    {
    }
};
```

```cpp
TArray<FSkillData> Skills;

FSkillData Skill(1001, TEXT("普通攻击"));

// 拷贝到数组中
Skills.Add(Skill);
```

也可以传入临时对象。

```cpp
// 通常可以使用移动构造
Skills.Add(FSkillData(1002, TEXT("重击")));
```

### Emplace：原地构造

```cpp
// 直接在数组的元素位置上构造对象
Skills.Emplace(1003, TEXT("闪避"));
```

```mermaid
flowchart TD
    A["Add 已有左值"] --> B["已有对象"]
    B --> C["拷贝构造数组元素"]

    D["Add 临时对象"] --> E["构造临时对象"]
    E --> F["移动构造数组元素"]

    G["Emplace 构造参数"] --> H["直接构造数组元素"]
```

Epic 文档明确区分了 `Add` 的复制或移动行为，以及 `Emplace` 使用构造参数直接创建元素的行为。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/array-containers-in-unreal-engine?utm_source=chatgpt.com)

### 对比

| 方法 | 行为 |
|---|---|
| `Add(Object)` | 通常拷贝构造 |
| `Add(MoveTemp(Object))` | 通常移动构造 |
| `Add(临时对象)` | 通常移动构造 |
| `Emplace(构造参数)` | 原地构造 |
| `AddDefaulted()` | 添加默认构造的元素 |
| `AddUnique()` | 不存在相同元素时添加 |

**Emplace 可以减少临时对象构造，但无法消除数组扩容产生的数据搬迁。**

对于 `int32`、`float` 等简单类型，使用 Add 和 Emplace 的性能差异通常可以忽略。

---

## 3.7 RemoveAt 和 RemoveAtSwap 的区别

这是动作游戏开发中非常重要的优化点。

假设当前存在六个攻击目标。

```cpp
TArray<int32> Targets = {101, 102, 103, 104, 105, 106};
```

### RemoveAt：保持顺序删除

```cpp
Targets.RemoveAt(1);
```

删除后，后面的元素依次向前移动。

### RemoveAtSwap：交换删除

```cpp
Targets.RemoveAtSwap(1);
```

删除后，使用尾部元素填补被删除的位置。

可以拖动下面的删除下标，观察两种方法的数据搬迁数量以及下标变化。



`RemoveAtSwap` 在单元素删除且没有发生缩容时，只需要至多搬动一个元素，非常适合无需维护顺序的集合。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TArray/RemoveAtSwap?lang=en-US\&utm_source=chatgpt.com)

### 游戏开发中如何选择？

| 使用场景 | 推荐方法 | 原因 |
|---|---|---|
| 连招序列 | RemoveAt | 需要保持顺序 |
| 输入缓存 | RemoveAt 或环形队列 | 需要保持时间顺序 |
| 任务执行列表 | RemoveAt | 可能存在执行顺序 |
| 怪物列表 | RemoveAtSwap | 通常无需顺序 |
| 子弹对象池 | RemoveAtSwap | 高频删除 |
| 临时攻击目标 | RemoveAtSwap | 通常无需顺序 |
| 特效实例列表 | RemoveAtSwap | 减少数据搬迁 |

### 项目优化示例

```cpp
// 逆序清理失效的敌人
for (int32 i = Enemies.Num() - 1; i >= 0; --i)
{
    if (!IsValid(Enemies[i]))
    {
        // 不保持顺序，同时禁止此次删除触发缩容
        Enemies.RemoveAtSwap(i, 1, EAllowShrinking::No);
    }
}
```

部分较早的 UE5 小版本使用 `false` 作为禁止缩容的参数。

注意 `RemoveAtSwap` 会改变元素下标，维护了“对象 ID 到数组下标”的映射时，也必须更新该映射。

---

## 3.8 Reset、Empty 和 Shrink 的区别

假设当前数组：

```cpp
Num = 50;
Max = 100;
```

### Reset

```cpp
Array.Reset();
```

- 销毁已有元素。
- 有效元素数量归零。
- 通常保留当前容量。
- 适合下一帧继续使用。

### Empty

```cpp
Array.Empty();
```

- 销毁已有元素。
- 有效元素数量归零。
- 默认分配器下通常释放元素存储空间。

也可以指定预留容量。

```cpp
Array.Empty(100);
```

### Shrink

```cpp
Array.Shrink();
```

- 保留有效元素。
- 尝试减少多余容量。
- 可能重新分配内存。

| 操作 | Num | Max（典型结果） | 适用场景 |
|---|---:|---:|---|
| 初始状态 | 50 | 100 | 正常使用 |
| `Reset()` | 0 | 100 | 每帧复用 |
| `Empty()` | 0 | 0 | 长期不再使用 |
| `Empty(100)` | 0 | 至少满足预留需求 | 清空并预留 |
| `Shrink()` | 50 | 接近 50 | 减少闲置内存 |

具体容量受分配器影响。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TArray/Reset?lang=en-US\&utm_source=chatgpt.com)

### 商业项目中的常见优化

不推荐在高频检测中反复创建并释放临时数组。

```cpp
void UCombatComponent::TickCombat()
{
    // 每次调用都重新创建数组
    TArray<FHitResult> HitResults;

    PerformAttackTrace(HitResults);
}
```

可以将其作为组件成员变量复用。

```cpp
// 头文件
TArray<FHitResult> CachedHitResults;
```

```cpp
void UCombatComponent::BeginPlay()
{
    Super::BeginPlay();

    // 根据常见命中数量预留容量
    CachedHitResults.Reserve(16);
}

void UCombatComponent::TickCombat()
{
    // 保留已申请的内存
    CachedHitResults.Reset();

    PerformAttackTrace(CachedHitResults);
}
```

这样可以减少反复堆分配造成的性能波动。复用时还要避免多个并发检测或者回调重入共用同一个临时数组。

---

## 3.9 TArray 指针和引用失效问题

**这是 TArray 最重要的安全问题之一。**

```cpp
TArray<int32> Numbers = {10, 20, 30};

// 保存第一个元素的地址
int32* Ptr = &Numbers[0];

// 添加大量元素
for (int32 i = 0; i < 10000; ++i)
{
    Numbers.Add(i);
}

// 危险！Ptr 可能已经成为悬空指针
UE_LOG(LogTemp, Warning, TEXT("%d"), *Ptr);
```

扩容后，原来的内存有可能已经被释放。

```mermaid
flowchart TD
    A["原始内存 0x1000"] --> B["10 / 20 / 30"]
    C["保存的 Ptr"] --> A

    B --> D["添加元素并触发扩容"]
    D --> E["新内存 0x5000"]
    E --> F["10 / 20 / 30 / ..."]

    D --> G["释放原始内存"]
    C --> H["可能成为悬空指针"]
```

### 哪些操作可能造成失效？

| 操作 | 风险 |
|---|---|
| Add | 扩容可能使全部元素地址失效 |
| Emplace | 扩容可能使全部元素地址失效 |
| Insert | 插入位置及后续元素可能移动 |
| RemoveAt | 删除位置及后续元素发生变化 |
| RemoveAtSwap | 删除位置与尾部元素发生变化 |
| Sort | 地址可能仍合法，但对应的对象发生变化 |
| Reserve | 增加容量时可能重新分配 |
| Shrink | 可能重新分配 |
| Reset | 原有元素生命周期结束 |
| Empty | 元素生命周期结束，存储也可能被释放 |

### 正确处理方案

如果只有尾部添加，可以保存索引，并在需要时重新取值。

```cpp
int32 SavedIndex = 0;

Numbers.Add(100);

if (Numbers.IsValidIndex(SavedIndex))
{
    int32 Value = Numbers[SavedIndex];
}
```

但是发生删除、插入或者排序后，索引对应的数据也可能发生变化。

长期标识战斗对象，更适合使用：

- 稳定的业务 ID。
- Handle（句柄）。
- `TWeakObjectPtr`。
- 带有版本号的索引。
- 独立分配且具有明确生命周期的对象。

### 特别注意：数组元素地址和 UObject 地址

```cpp
TArray<AActor*> Enemies;

Enemies.Add(Enemy);

// 保存 Actor 本身的地址
AActor* ActorPtr = Enemies[0];

// 保存数组中指针槽位的地址
AActor** SlotPtr = &Enemies[0];
```

数组发生扩容后：

- `ActorPtr` 不会仅仅因为数组搬迁而失效。
- `SlotPtr` 可能失效。
- `ActorPtr` 仍可能因 Actor 被销毁而失效。

这三个概念在面试中非常容易混淆。

---

# 四、TMap 哈希映射表 ★★★★★

TMap 用来存储 Key（键）和 Value（值）之间的映射关系。

例如：

| SkillID | SkillData |
|---|---|
| 1001 | 普通攻击 |
| 1002 | 重击 |
| 1003 | 闪避 |
| 1004 | 终结技 |

## 4.1 基本使用

```cpp
TMap<int32, FString> SkillMap;

// 添加
SkillMap.Add(1001, TEXT("普通攻击"));
SkillMap.Add(1002, TEXT("重击"));
SkillMap.Add(1003, TEXT("闪避"));

// 修改已有 Key 对应的 Value
SkillMap.Add(1001, TEXT("强化普通攻击"));

// 查询是否存在
bool bHasSkill = SkillMap.Contains(1001);

// 获取数量
int32 Count = SkillMap.Num();

// 删除
SkillMap.Remove(1002);
```

---

## 4.2 TMap 的查找方式

### Find：推荐使用

```cpp
if (const FString* SkillName = SkillMap.Find(1001))
{
    UE_LOG(LogTemp, Log, TEXT("%s"), **SkillName);
}
```

查找成功返回 Value 的指针，失败返回 `nullptr`。

### FindRef：返回值副本

```cpp
FString SkillName = SkillMap.FindRef(1001);
```

如果找不到，会返回相应类型的默认值，且不会插入新元素。

注意它的名字虽然带有 Ref，但常用的此重载返回的是值副本。

### FindOrAdd：不存在则添加

```cpp
TMap<int32, int32> SkillUseCounts;

// 如果不存在，就创建对应的计数
int32& Count = SkillUseCounts.FindOrAdd(1001);

Count++;
```

适合：

- 技能使用次数。
- 伤害统计。
- Buff 层数。
- 怪物仇恨值。
- 道具数量。

### operator[]：已知存在时使用

```cpp
FString Name = SkillMap[1001];
```

**注意 UE TMap 和标准 STL 在这里存在非常重要的区别。**

```cpp
std::unordered_map<int, int> StdMap;

// 不存在则插入默认值
int Value = StdMap[100];
```

```cpp
TMap<int32, int32> UEMap;

// 错误！Key 不存在时违反访问前提
int32 Value = UEMap[100];
```

UE 的 `TMap::operator[]` 要求键已经存在，开启断言检查时会触发断言。标准库非 const 的 `operator[]` 则可以插入缺失的键。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/map-containers-in-unreal-engine?utm_source=chatgpt.com)

| 方法 | 找不到时 | 是否插入 | 返回类型 |
|---|---|---|---|
| `Find` | nullptr | 否 | Value 指针 |
| `FindRef` | 默认值 | 否 | Value 副本 |
| `FindOrAdd` | 创建默认值 | 是 | Value 引用 |
| `Contains` | false | 否 | bool |
| `operator[]` | 违反访问前提 | 否 | Value 引用 |
| `FindChecked` | 违反访问前提 | 否 | Value 引用 |

### 不推荐重复查找

```cpp
// 查询了两次哈希表
if (SkillMap.Contains(SkillID))
{
    FString Name = SkillMap[SkillID];
}
```

推荐：

```cpp
// 查询一次
if (const FString* Name = SkillMap.Find(SkillID))
{
    // 使用 Name
}
```

---

## 4.3 TMap 底层原理

TMap 底层使用哈希映射结构，保存的基本元素是 `TPair<KeyType, ValueType>`。

经典 UE5 实现可以从以下几个层次理解。

```mermaid
flowchart TD
    A["TMap 键值映射"] --> B["TSet 集合结构"]
    B --> C["稀疏元素存储"]
    B --> D["哈希桶索引"]
    C --> E["TPair 键值对"]
    C --> F["空闲槽位管理"]
    D --> G["哈希冲突处理"]
```

简化的教学模型：

```cpp
// 教学模型，省略模板参数和版本差异
template<typename KeyType, typename ValueType>
class TMap
{
private:

    // 使用键值对作为集合元素
    TSet<TPair<KeyType, ValueType>> Pairs;
};
```

真实实现还需要通过 KeyFuncs 等机制指定如何从键值对中提取 Key、比较 Key 和计算哈希值。不同 UE5 小版本的具体类型组织可能有所变化。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/map-containers-in-unreal-engine?utm_source=chatgpt.com)

核心源码可以查看：

```text
Engine/Source/Runtime/Core/Public/Containers/Map.h
Engine/Source/Runtime/Core/Public/Containers/Set.h
Engine/Source/Runtime/Core/Public/Containers/SparseArray.h
```

---

## 4.4 哈希表 Hash Table 的原理

假设有以下数据。

```cpp
SkillMap.Add(1001, TEXT("普攻"));
SkillMap.Add(1002, TEXT("重击"));
SkillMap.Add(1003, TEXT("闪避"));
SkillMap.Add(1009, TEXT("大招"));
```

假设存在八个哈希桶，使用一个简化的哈希算法演示。

\[
BucketIndex = Key \bmod 8
\]

| Key | 计算结果 | 哈希桶 |
|---|---|---|
| 1001 | 1001 % 8 | 1 |
| 1002 | 1002 % 8 | 2 |
| 1003 | 1003 % 8 | 3 |
| 1009 | 1009 % 8 | 1 |

可以发现 1001 和 1009 得到了相同的桶索引。

这就是 **Hash Collision（哈希冲突）**。

```mermaid
flowchart LR
    A["桶 0"] --> A1["空"]
    B["桶 1"] --> B1["1001 普攻"]
    B1 --> B2["1009 大招"]
    C["桶 2"] --> C1["1002 重击"]
    D["桶 3"] --> D1["1003 闪避"]
    E["桶 4～7"] --> E1["空"]
```

图中使用链式冲突处理来说明哈希查找，具体哈希函数和存储布局以对应引擎版本为准。

### 查找 1009 的过程

1. 调用 `GetTypeHash(1009)`。
2. 根据哈希值计算对应的桶。
3. 找到桶中的候选元素。
4. 判断 Key 是否相等。
5. 如果不相等，继续检查冲突链中的其他元素。
6. 找到 Key 后返回 Value。

### 为什么 TMap 平均查询是 O(1)？

哈希函数能够将元素分散到多个桶中。当哈希分布良好且负载合理时，每次查询只需要检查少量候选元素。

如果大量 Key 发生冲突，查询性能可能退化到 O(n)。

| 操作 | 平均复杂度 | 最坏复杂度 |
|---|---|---|
| Find | O(1) | O(n) |
| Add | 均摊 O(1) | O(n) |
| Remove | O(1) | O(n) |
| Contains | O(1) | O(n) |

这里假设 Key 的哈希计算和相等比较成本为常数量级。

---

## 4.5 自定义结构体作为 TMap 的 Key

这是一个非常经典的 UE C++ 面试题。

假设需要按照角色 ID 和技能 ID 查找技能冷却时间。

```cpp
struct FSkillKey
{
    int32 CharacterID;
    int32 SkillID;

    // 判断两个 Key 是否相同
    bool operator==(const FSkillKey& Other) const
    {
        return CharacterID == Other.CharacterID
            && SkillID == Other.SkillID;
    }

    // 计算哈希值
    friend uint32 GetTypeHash(const FSkillKey& Key)
    {
        return HashCombine(
            ::GetTypeHash(Key.CharacterID),
            ::GetTypeHash(Key.SkillID)
        );
    }
};
```

使用：

```cpp
TMap<FSkillKey, float> SkillCooldowns;

FSkillKey Key{100, 1001};

SkillCooldowns.Add(Key, 5.0f);

if (const float* Cooldown = SkillCooldowns.Find(Key))
{
    UE_LOG(LogTemp, Log, TEXT("CD = %f"), *Cooldown);
}
```

### 为什么需要同时实现两个函数？

| 函数 | 作用 |
|---|---|
| `GetTypeHash()` | 快速定位候选元素 |
| `operator==()` | 确认是否是目标元素 |

必须保证：

\[
A == B \Rightarrow Hash(A) == Hash(B)
\]

反过来不一定成立。

两个对象的哈希值相同，仍然可能是两个不同的对象。

### 常见错误

不要在 Key 已经存入哈希容器后，直接修改参与哈希计算的字段。

否则元素实际存储的位置与新哈希值不匹配，可能导致查找失败。

正确做法是先删除旧 Key，再使用新 Key 插入。

---

## 4.6 TMap 指针失效问题

```cpp
TMap<int32, float> Cooldowns;

Cooldowns.Add(1001, 5.f);

float* CD = Cooldowns.Find(1001);

// 大量插入数据
for (int32 i = 2000; i < 5000; ++i)
{
    Cooldowns.Add(i, 10.f);
}

// 危险！之前的指针可能失效
*CD -= 1.f;
```

UE 的 TMap 在插入元素时，底层存储可能重新分配，导致之前获取的指针、引用失效。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/map-containers-in-unreal-engine?utm_source=chatgpt.com)

推荐重新查找。

```cpp
if (float* CurrentCD = Cooldowns.Find(1001))
{
    *CurrentCD -= 1.f;
}
```

### 和标准 STL 的重要区别

标准 `std::unordered_map` 在 Rehash（重新分桶）后，迭代器可能失效，但已有元素的指针、引用仍然有效。UE 的 TMap 无法直接套用这一保证。[eel.is](https://eel.is/c%2B%2Bdraft/unord.req?utm_source=chatgpt.com)

---

# 五、TSet 哈希集合 ★★★★★

TSet 用于保存唯一元素，默认情况下不允许重复。

对应 `std::unordered_set`。

## 5.1 基本使用

```cpp
TSet<int32> EnemyIDs;

EnemyIDs.Add(1001);
EnemyIDs.Add(1002);
EnemyIDs.Add(1001);

// 结果为 2
int32 Count = EnemyIDs.Num();

// 判断是否存在
bool bExists = EnemyIDs.Contains(1002);

// 删除
EnemyIDs.Remove(1002);

// 清空并保留存储
EnemyIDs.Reset();
```

TSet 与 TMap 的核心区别在于，TSet 默认直接使用元素本身作为 Key。其底层通过哈希结构加速查找，并利用稀疏存储管理元素。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/set-containers-in-unreal-engine?utm_source=chatgpt.com)

---

## 5.2 TSet 在动作游戏中的实际应用

### 场景：攻击命中去重

假设一次挥剑持续 0.3 秒。

游戏运行在 60 FPS 下，这次挥剑可能进行约 18 帧的碰撞检测。

如果同一个敌人连续多帧被检测到，而没有去重机制，就可能造成多次伤害。

```mermaid
flowchart TD
    A["武器轨迹检测"] --> B["命中敌人"]
    B --> C{"本段攻击已经命中？"}
    C -->|是| D["跳过本次伤害"]
    C -->|否| E["加入命中集合"]
    E --> F["执行伤害结算"]
    F --> G["播放受击表现"]
```

### C++ 实现

```cpp
#include "UObject/ObjectKey.h"

// 使用对象身份作为集合的 Key
TSet<TObjectKey<AActor>> HitActors;
```

攻击开始：

```cpp
void UCombatComponent::BeginAttack()
{
    // 清空上一段攻击的命中记录
    HitActors.Reset();
}
```

攻击命中：

```cpp
void UCombatComponent::OnAttackHit(AActor* Target)
{
    if (!IsValid(Target))
    {
        return;
    }

    bool bAlreadyHit = false;

    // 添加目标，同时获取是否已经存在
    HitActors.Add(TObjectKey<AActor>(Target), &bAlreadyHit);

    if (bAlreadyHit)
    {
        // 本段攻击已经命中过该目标
        return;
    }

    // 第一次命中，执行伤害逻辑
    ApplyAttackDamage(Target);
}
```

`TSet::Add` 可以通过输出参数报告元素之前是否已经存在。对于 UObject 身份作为哈希键的情况，Epic 文档推荐使用 `TObjectKey`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/Containers/TSet/Add/1?application_version=5.5\&utm_source=chatgpt.com)

### 多段攻击怎么办？

假设一个技能有三段伤害。

| 时间 | 攻击阶段 | 命中集合 |
|---|---|---|
| 0.0 秒 | 第一段开始 | Reset |
| 0.1 秒 | 命中敌人 A | 加入 A |
| 0.2 秒 | 再次命中 A | 跳过 |
| 0.3 秒 | 第二段开始 | Reset |
| 0.4 秒 | 再次命中 A | 允许伤害 |
| 0.6 秒 | 第三段开始 | Reset |

去重集合的生命周期应该与伤害段绑定。

如果同一角色允许多个技能并行执行，还应当为不同攻击实例分别维护命中记录。多人游戏中的最终伤害去重应由服务器权威逻辑保证。

---

## 5.3 TArray 的 AddUnique 和 TSet 有什么区别？

```cpp
TArray<int32> IDs;

IDs.AddUnique(1001);
```

AddUnique 需要先判断数组中是否存在相同元素。

通常需要线性遍历。

```cpp
TSet<int32> IDs;

IDs.Add(1001);
```

TSet 通过哈希进行查找。

| 对比项 | TArray + AddUnique | TSet |
|---|---|---|
| 查询复杂度 | O(n) | 平均 O(1) |
| 去重添加 | O(n) | 平均 O(1) |
| 内存占用 | 通常较低 | 通常较高 |
| 连续内存遍历 | 优秀 | 通常较弱 |
| 顺序 | 支持维护顺序 | 无稳定顺序保证 |
| 少量数据 | 很适合 | 存在额外管理成本 |
| 大量频繁去重 | 成本较高 | 很适合 |

### 面试进阶：只有五个敌人时，TSet 一定更快吗？

不一定。

TArray 遍历五个连续存储的元素可能非常快。

而 TSet 需要：

- 计算哈希值。
- 定位哈希桶。
- 访问候选元素。
- 判断相等。
- 管理额外的内存结构。

因此小规模数据场景下，TArray 的性能完全可能优于 TSet。

实际项目需要结合性能分析结果选择。

---

# 六、TSparseArray 稀疏数组 ★★★★

理解 TSparseArray 有助于理解 TMap、TSet 的底层设计。

## 6.1 什么是稀疏数组？

普通 TArray 删除元素后，需要保证有效元素连续。

初始数据：

| 下标 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 元素 | A | B | C | D | E |

删除 B 后：

| 下标 | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 元素 | A | C | D | E |

C、D、E 的索引都发生了变化。

TSparseArray 允许存在空洞。

删除 B 后：

| 下标 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 元素 | A | 空闲 | C | D | E |
| 是否有效 | 1 | 0 | 1 | 1 | 1 |

当添加新的元素 F 时，可以复用已有的空闲槽位。

| 下标 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 元素 | A | F | C | D | E |
| 是否有效 | 1 | 1 | 1 | 1 | 1 |

---

## 6.2 TSparseArray 底层结构

简化理解：

```cpp
template<typename T>
class TSparseArray
{
private:

    // 元素存储槽位
    TArray<FElementOrFreeListLink> Data;

    // 标记每个槽位是否有效
    TBitArray<> AllocationFlags;

    // 空闲链表头部
    int32 FirstFreeIndex;

    // 空闲槽位数量
    int32 NumFreeIndices;
};
```

核心组成部分：

| 数据结构 | 作用 |
|---|---|
| Data | 保存元素或空闲链表信息 |
| AllocationFlags | 标记槽位是否有效 |
| FreeList | 记录可以重复使用的槽位 |
| FirstFreeIndex | 快速找到空闲位置 |

### 优点

- 删除元素通常不需要搬迁其他元素。
- 可以快速复用已经释放的槽位。
- 普通增删过程中其他存活元素的索引通常保持稳定。
- 适合频繁增删的数据结构。

### 缺点

- 存在内存空洞。
- 需要额外管理有效状态。
- 遍历局部性可能弱于紧凑数组。
- 压缩操作可能改变元素索引。
- 扩容依然可能改变元素地址。

### 一个非常重要的问题

旧索引是否可以作为永久有效的对象 ID？

不可以。

假设敌人 A 使用索引 5，敌人 A 被删除后，敌人 B 可能复用索引 5。

如果旧逻辑再次访问索引 5，就可能错误地操作敌人 B。

因此对象池或实体系统经常采用：

```cpp
struct FObjectHandle
{
    // 存储槽位
    int32 Index;

    // 槽位版本号
    uint32 Generation;
};
```

每次复用槽位时改变版本号，使用句柄前同时校验 Index 与 Generation。

这种设计能够减少旧句柄错误引用新对象的问题。

---

# 七、TQueue 队列与栈 ★★★★

## 7.1 TQueue 队列

队列遵循 FIFO。

**First In First Out，先进先出。**

```cpp
TQueue<int32> CommandQueue;

CommandQueue.Enqueue(1001);
CommandQueue.Enqueue(1002);
CommandQueue.Enqueue(1003);

int32 Command;

if (CommandQueue.Dequeue(Command))
{
    // Command = 1001
}
```

### 常用方法

| 方法 | 作用 |
|---|---|
| Enqueue | 入队 |
| Dequeue | 出队并获取元素 |
| Peek | 查看队首 |
| Pop | 移除队首 |
| IsEmpty | 判断队列是否为空 |
| Empty | 清空队列 |

### 多线程队列

UE 提供不同的队列并发模式。

```cpp
TQueue<FCombatEvent, EQueueMode::Mpsc> EventQueue;
```

| 模式 | 中文解释 |
|---|---|
| Spsc | 单生产者、单消费者 |
| Mpsc | 多生产者、单消费者 |
| SingleThreaded | 单线程模式，部分较新版本提供 |

UE 的 TQueue 使用链式队列结构，并针对不同并发模式提供相应保证。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TQueue?lang=en-US\&utm_source=chatgpt.com)

例如多个工作线程计算战斗结果，由游戏线程统一消费。

```mermaid
flowchart TD
    A["工作线程 A"] --> D["MPSC 队列"]
    B["工作线程 B"] --> D
    C["工作线程 C"] --> D
    D --> E["Game Thread 游戏线程"]
    E --> F["更新战斗状态和表现"]
```

工作线程：

```cpp
void SubmitResult(const FCombatEvent& Event)
{
    EventQueue.Enqueue(Event);
}
```

游戏线程：

```cpp
void UCombatComponent::ProcessEvents()
{
    FCombatEvent Event;

    while (EventQueue.Dequeue(Event))
    {
        HandleCombatEvent(Event);
    }
}
```

特别注意：

- MPSC 只允许一个消费者。
- 队列支持并发不意味着队列中的对象可以任意跨线程访问。
- UObject 和绝大多数 Gameplay 操作应遵守游戏线程访问要求。
- 高频事件还需要考虑积压、每帧消费预算和内存分配成本。

---

## 7.2 使用 TArray 实现栈

栈遵循 LIFO。

**Last In First Out，后进先出。**

```cpp
TArray<int32> StateStack;

// 入栈
StateStack.Push(1);
StateStack.Push(2);
StateStack.Push(3);

if (!StateStack.IsEmpty())
{
    // 查看栈顶，得到 3
    int32 CurrentState = StateStack.Top();

    // 出栈，得到 3
    int32 PreviousState = StateStack.Pop();
}
```

### 游戏中的应用

- UI 界面堆栈。
- 状态机历史状态。
- AI 行为执行上下文。
- 撤销与重做。
- 对象池空闲对象管理。
- 深度优先搜索。

例如一个角色原来处于战斗状态，被剧情临时接管，剧情结束后恢复之前的状态，就可以考虑使用状态栈。

---

## 7.3 TArray 实现优先队列

UE 的 TArray 内置堆操作。

```cpp
TArray<int32> PriorityHeap;

PriorityHeap.HeapPush(30);
PriorityHeap.HeapPush(10);
PriorityHeap.HeapPush(50);
PriorityHeap.HeapPush(20);

int32 Value;

PriorityHeap.HeapPop(Value);

// 默认比较规则下，得到 10
```

| 方法 | 作用 | 复杂度 |
|---|---|---|
| Heapify | 将数组构造成堆 | O(n) |
| HeapPush | 插入元素 | O(log n) |
| HeapPop | 弹出堆顶 | O(log n)，忽略可能的缩容 |
| HeapTop | 获取堆顶 | O(1) |

常见应用：

- A* 寻路。
- AI 任务优先级。
- 技能事件调度。
- 定时器系统。
- 优先级资源加载。

注意默认比较规则下，UE 的 TArray 堆通常是小顶堆，而 `std::priority_queue` 默认是大顶堆。

---

# 八、其他常用容器

## 8.1 TStaticArray 定长数组

```cpp
TStaticArray<float, 4> SkillCooldowns;

SkillCooldowns[0] = 1.0f;
SkillCooldowns[1] = 2.0f;
SkillCooldowns[2] = 3.0f;
SkillCooldowns[3] = 4.0f;
```

特点：

- 编译期确定元素数量。
- 元素内联存储。
- 不需要动态扩容。
- 无法动态增加元素数量。

适合固定数量的数据，例如固定技能槽、固定装备槽以及固定数量的采样点。

---

## 8.2 TBitArray 位数组

普通数组保存布尔状态时，可能为每个状态使用一个或多个字节。

TBitArray 使用位进行存储。

```cpp
// 创建 10000 个初始化为 false 的状态
TBitArray<> Flags(false, 10000);

Flags[10] = true;
Flags[100] = true;

if (Flags[10])
{
    // 当前状态已激活
}
```

假设需要存储十万个布尔状态。

| 数据结构 | 理论数据区大小 |
|---|---:|
| 每个状态使用 int32 | 约 400 KB |
| 每个状态使用 1 字节 | 约 100 KB |
| TBitArray | 约 12.5 KB |

以上忽略容器管理信息和分配对齐。

适合：

- 地图探索状态。
- 大量对象是否激活。
- 任务完成标记。
- 可见性标记。
- 内存槽位占用标记。

---

## 8.3 TArrayView 数组视图

TArrayView 是一个非常值得掌握的性能优化工具。

它可以理解为：

```cpp
// 教学模型
template<typename T>
struct TArrayView
{
    T* Data;
    int32 Num;
};
```

主要提供对已有连续内存的访问，不拥有底层数据。

### 普通传参

```cpp
// 按值传递，会复制整个数组
void CalculateDamage(TArray<float> Damages);
```

### 使用 const 引用

```cpp
// 避免复制数组
void CalculateDamage(const TArray<float>& Damages);
```

### 使用 TConstArrayView

```cpp
float CalculateDamage(TConstArrayView<float> Damages)
{
    float TotalDamage = 0.f;

    for (float Damage : Damages)
    {
        TotalDamage += Damage;
    }

    return TotalDamage;
}
```

调用：

```cpp
TArray<float> Damages = {10.f, 20.f, 30.f};

float Total = CalculateDamage(Damages);
```

也可以接受使用不同分配器的数组。

```cpp
TArray<float, TInlineAllocator<8>> SmallDamages;

SmallDamages.Add(10.f);
SmallDamages.Add(20.f);

float Total = CalculateDamage(SmallDamages);
```

### 优势

- 避免复制元素。
- 不需要拥有数据。
- 可以接受不同分配器的 TArray。
- 可以接受兼容的原生连续数组。
- 适合算法接口设计。

### 注意生命周期

```cpp
TArrayView<int32> GetView()
{
    TArray<int32> LocalArray = {1, 2, 3};

    // 错误！函数返回后 LocalArray 被销毁
    return MakeArrayView(LocalArray);
}
```

还要注意 `const TArrayView<T>` 与 `TArrayView<const T>` 的区别，只有后者限制通过视图修改元素。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TArrayView?utm_source=chatgpt.com)

---

## 8.4 TOptional 可选值

用于表示一个值可能存在，也可能不存在。

```cpp
TOptional<float> GetSkillDamage(int32 SkillID)
{
    if (SkillID == 1001)
    {
        return 100.f;
    }

    return TOptional<float>();
}
```

使用：

```cpp
TOptional<float> Damage = GetSkillDamage(1001);

if (Damage.IsSet())
{
    float Value = Damage.GetValue();
}
```

相比返回 `-1` 等特殊值，可选值能够更明确地表达查询失败，并区分合法的零伤害与没有查询结果。

---

# 九、UE5 迭代器 Iterator ★★★★★

迭代器用于访问和遍历容器中的元素。

## 9.1 普通下标遍历

```cpp
for (int32 i = 0; i < Skills.Num(); ++i)
{
    FSkillData& Skill = Skills[i];
}
```

适合：

- 需要获取下标。
- 需要控制遍历顺序。
- 需要逆序遍历。

---

## 9.2 范围 for 循环

```cpp
for (const FSkillData& Skill : Skills)
{
    // 只读取，不产生完整元素拷贝
}
```

不同写法的区别：

| 写法 | 是否复制元素 | 是否可以修改原元素 |
|---|---|---|
| `auto Skill` | 是 | 否 |
| `auto& Skill` | 否 | 是 |
| `const auto& Skill` | 否 | 否 |
| `const FSkillData& Skill` | 否 | 否 |

对于较大的结构体，推荐使用 const 引用读取。

---

## 9.3 CreateIterator

```cpp
for (auto It = Skills.CreateIterator(); It; ++It)
{
    FSkillData& Skill = *It;
}
```

TMap 遍历：

```cpp
for (const TPair<int32, FString>& Pair : SkillMap)
{
    int32 ID = Pair.Key;

    const FString& Name = Pair.Value;
}
```

也可以：

```cpp
for (auto It = SkillMap.CreateIterator(); It; ++It)
{
    int32 Key = It.Key();

    FString& Value = It.Value();
}
```

---

## 9.4 如何在遍历过程中删除元素？

错误示例：

```cpp
for (const FSkillData& Skill : Skills)
{
    if (Skill.SkillID == 1001)
    {
        // 危险！改变正在遍历的数组结构
        Skills.RemoveAt(0);
    }
}
```

可能导致：

- 迭代器失效。
- 跳过元素。
- 访问无效内存。
- 触发引擎检查。

### 方法一：逆序遍历

```cpp
for (int32 i = Skills.Num() - 1; i >= 0; --i)
{
    if (Skills[i].SkillID == 1001)
    {
        Skills.RemoveAtSwap(i);
    }
}
```

### 方法二：RemoveAll

```cpp
Skills.RemoveAll(
    [](const FSkillData& Skill)
    {
        return Skill.SkillID == 1001;
    }
);
```

无需保留顺序时，也可以使用 `RemoveAllSwap`。

### 方法三：迭代器删除

```cpp
for (auto It = SkillMap.CreateIterator(); It; ++It)
{
    if (It.Key() == 1001)
    {
        It.RemoveCurrent();
    }
}
```

这也是清理 TMap 过期数据的常见写法。

---

# 十、UE5 常用算法 Algorithm ★★★★★

UE 提供了大量通用算法，主要位于：

```text
Engine/Source/Runtime/Core/Public/Algo/
```

## 10.1 常用方法对照

| UE5 | 标准 STL | 作用 |
|---|---|---|
| Sort | std::sort | 排序 |
| StableSort | std::stable_sort | 稳定排序 |
| Find | std::find | 查找 |
| FindByPredicate | std::find_if | 条件查找 |
| Contains | std::find 等 | 判断存在 |
| ContainsByPredicate | std::any_of | 条件判断 |
| RemoveAll | std::erase_if 等 | 条件删除 |
| Algo::BinarySearch | std::lower_bound 等 | 二分查找相关操作 |
| Algo::Reverse | std::reverse | 反转 |
| Algo::Transform | std::transform | 数据转换 |
| Algo::Accumulate | std::accumulate | 累加 |
| Algo::SortBy | ranges::sort 投影等 | 按字段排序 |

---

## 10.2 Sort 排序

```cpp
TArray<int32> Numbers = {50, 10, 30, 20};

Numbers.Sort();

// 10, 20, 30, 50
```

降序：

```cpp
Numbers.Sort(
    [](int32 A, int32 B)
    {
        return A > B;
    }
);
```

---

## 10.3 按照敌人距离排序

```cpp
struct FEnemyInfo
{
    int32 EnemyID;
    float DistanceSquared;
    float Threat;
};
```

```cpp
TArray<FEnemyInfo> Enemies;

Enemies.Sort(
    [](const FEnemyInfo& A, const FEnemyInfo& B)
    {
        // 距离近的排在前面
        return A.DistanceSquared < B.DistanceSquared;
    }
);
```

也可以使用 `Algo::SortBy`。

```cpp
#include "Algo/Sort.h"

Algo::SortBy(Enemies, &FEnemyInfo::DistanceSquared);
```

### 面试进阶：如果只需要找到最近的敌人，需要排序吗？

不需要。

排序通常需要 O(n log n)，而直接遍历求最小值只需要 O(n)。

```cpp
const FEnemyInfo* NearestEnemy = nullptr;

for (const FEnemyInfo& Enemy : Enemies)
{
    if (!NearestEnemy ||
        Enemy.DistanceSquared < NearestEnemy->DistanceSquared)
    {
        NearestEnemy = &Enemy;
    }
}
```

在动作游戏的自动锁敌、辅助瞄准中，这种优化非常常见。

同时可以使用距离平方，避免不必要的开平方运算。

---

## 10.4 Sort 和 StableSort 的区别

假设有三个敌人。

| 敌人 | 仇恨值 |
|---|---:|
| A | 100 |
| B | 100 |
| C | 200 |

按照仇恨值从高到低排序。

普通 Sort 可能得到：

```text
C、B、A
```

StableSort 可以保持相同仇恨值元素的原有顺序。

```text
C、A、B
```

```cpp
Enemies.StableSort(
    [](const FEnemyInfo& A, const FEnemyInfo& B)
    {
        return A.Threat > B.Threat;
    }
);
```

如果需要多端得到一致结果，建议增加明确且稳定的次级排序条件。

```cpp
Enemies.Sort(
    [](const FEnemyInfo& A, const FEnemyInfo& B)
    {
        // 假设仇恨值均为有效的有限数值
        if (A.Threat != B.Threat)
        {
            return A.Threat > B.Threat;
        }

        // 仇恨相同则比较稳定的敌人 ID
        return A.EnemyID < B.EnemyID;
    }
);
```

稳定排序只能保留原始输入顺序，如果多个客户端的原始输入顺序本身不同，仍然可能得到不同结果。

---

## 10.5 UE 裸指针数组排序的特殊行为

```cpp
TArray<AActor*> Enemies;
```

TArray 的成员 `Sort()` 对裸指针元素存在自动解引用行为。

```cpp
// 前提是数组中没有空指针或无效对象
Enemies.Sort(
    [PlayerLocation](const AActor& A, const AActor& B)
    {
        return FVector::DistSquared(
            A.GetActorLocation(), PlayerLocation)
            <
            FVector::DistSquared(
            B.GetActorLocation(), PlayerLocation);
    }
);
```

注意 Lambda 参数是 `const AActor&`。

如果需要直接处理指针，可以使用 `Algo::Sort`，并自行处理空指针情况。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/TArray/Sort?utm_source=chatgpt.com)

在性能敏感的代码中，更推荐提前计算距离并缓存，避免在排序比较函数中重复计算。

---

## 10.6 FindByPredicate 条件查找

```cpp
int32 TargetSkillID = 1001;

FSkillData* Result = Skills.FindByPredicate(
    [TargetSkillID](const FSkillData& Skill)
    {
        return Skill.SkillID == TargetSkillID;
    }
);

if (Result)
{
    // 找到目标技能
}
```

类似标准 STL 的 `std::find_if`。

如果只需要判断是否存在：

```cpp
bool bHasSkill = Skills.ContainsByPredicate(
    [](const FSkillData& Skill)
    {
        return Skill.SkillID == 1001;
    }
);
```

---

# 十一、MoveTemp 移动语义 ★★★★★

移动语义是 UE5 以及标准 C++ 面试中的核心知识点。

## 11.1 深拷贝

```cpp
TArray<int32> A = {1, 2, 3, 4, 5};

TArray<int32> B = A;
```

A 和 B 拥有独立的元素存储。

```mermaid
flowchart LR
    A["数组 A"] --> B["内存区域 1"]
    C["数组 B"] --> D["内存区域 2"]
    B --> E["1 / 2 / 3 / 4 / 5"]
    D --> F["1 / 2 / 3 / 4 / 5"]
```

需要申请新的内存，并复制元素。

时间复杂度通常为 O(n)。

如果数组元素本身是指针，数组复制会复制指针值，指向的对象不会自动深拷贝。

---

## 11.2 移动语义

```cpp
TArray<int32> A = {1, 2, 3, 4, 5};

TArray<int32> B = MoveTemp(A);
```

对于使用兼容默认分配器的普通 TArray，通常可以直接转移底层存储的所有权。

```mermaid
flowchart TD
    A["移动前的数组 A"] --> B["底层内存"]
    B --> C["1 / 2 / 3 / 4 / 5"]
    D["MoveTemp 与移动构造"] --> E["数组 B 接管存储"]
    E --> B
    D --> F["数组 A 进入移动后状态"]
```

这种情况通常为 O(1)。

但内联存储、不同分配器或其他不兼容情况可能仍然需要搬迁元素。

### 项目中的使用

```cpp
void UCombatComponent::SetAttackTargets(
    TArray<int32> InTargets)
{
    // 转移数组存储所有权
    AttackTargets = MoveTemp(InTargets);
}
```

调用：

```cpp
TArray<int32> TempTargets;

// 填充目标
TempTargets.Add(1001);
TempTargets.Add(1002);

// 调用后不再依赖 TempTargets 的旧内容
SetAttackTargets(MoveTemp(TempTargets));
```

---

## 11.3 MoveTemp 底层做了什么？

简化理解：

```cpp
template<typename T>
constexpr std::remove_reference_t<T>&& MyMove(T&& Value)
{
    return static_cast<
        std::remove_reference_t<T>&&
    >(Value);
}
```

`MoveTemp` 本身负责将表达式转换为右值。

真正的资源转移发生在：

- 移动构造函数。
- 移动赋值运算符。

### 高频面试题：MoveTemp 是否一定能避免拷贝？

不一定。

取决于目标类型是否支持移动构造、移动赋值，以及具体实现能否转移底层资源。

UE 的 `MoveTemp` 相比 `std::move` 还带有额外的编译期使用检查，例如避免对 const 对象进行无意义的移动转换。

---

## 11.4 TArray 的特殊要求：可重定位性

这是中高级 UE 面试值得重点掌握的知识。

UE 的许多容器假设元素满足 **Trivially Relocatable（可直接按字节重定位）** 的要求。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/array-containers-in-unreal-engine?utm_source=chatgpt.com)

例如下面的结构体。

```cpp
struct FBadData
{
    int32 Value = 100;

    // 指向自身成员
    int32* SelfPtr = &Value;
};
```

当它存入数组后：

```cpp
TArray<FBadData> Array;

Array.Emplace();
```

如果扩容时对象被直接搬迁到新的内存地址，`SelfPtr` 仍可能指向旧地址。

这个结构就存在安全风险。

类似问题还可能出现在：

- 内部保存自身地址的对象。
- 保存自身成员指针的对象。
- 依赖固定地址的第三方结构。
- 某些具有内部自引用机制的标准库类型。

可以考虑使用稳定的独立分配方式，例如：

```cpp
TArray<TUniquePtr<FBadData>> Array;

Array.Add(MakeUnique<FBadData>());
```

数组扩容时移动的是智能指针，独立分配的 FBadData 对象地址可以保持不变。

---

# 十二、Allocator 内存分配器 ★★★★★

## 12.1 默认分配器

```cpp
TArray<int32> Array;
```

TArray 默认使用引擎提供的分配策略管理动态存储。

可以将其理解为：

```cpp
TArray<int32, FDefaultAllocator> Array;
```

对于默认分配器，数组对象本身和元素存储通常位于不同的内存区域。

即使 TArray 是一个局部变量，其动态元素存储通常仍然位于堆中。

---

## 12.2 TInlineAllocator 内联分配器

属于动作游戏性能优化中非常实用的知识点。

```cpp
TArray<int32, TInlineAllocator<8>> EnemyIDs;
```

其含义是预留八个元素的内联存储空间。

```mermaid
flowchart TD
    A["添加新元素"] --> B{"内联容量是否足够？"}
    B -->|是| C["使用容器内部存储"]
    B -->|否| D["申请外部存储"]
    D --> E["搬迁已有元素"]
    E --> F["使用外部存储继续扩容"]
```

当元素数量没有超过内联容量，并且没有因预留等操作提前切换到外部存储时，可以避免额外的堆分配。

### 动作游戏应用

```cpp
void CollectNearbyEnemies()
{
    // 大部分情况下，附近敌人数量较少
    TArray<AActor*, TInlineAllocator<8>> NearbyEnemies;

    NearbyEnemies.Add(EnemyA);
    NearbyEnemies.Add(EnemyB);
}
```

适合：

- 小规模碰撞候选对象。
- 临时技能目标。
- 少量骨骼索引。
- AI 候选行为。
- 小规模计算中间结果。

### TInlineAllocator 一定存储在栈上吗？

不一定。

```cpp
class FCombatSystem
{
public:

    TArray<int32, TInlineAllocator<16>> IDs;
};
```

```cpp
FCombatSystem* System = new FCombatSystem();
```

此时数组内联存储跟随 `FCombatSystem` 对象一起分配在堆上。

**Inline 的含义是存储位于容器对象内部。对象自身位于哪里，内联存储就位于哪里。**

### 缺点

- 容器对象本身体积变大。
- 即使数组为空，内联空间仍然占用内存。
- 超过内联容量后依然需要堆分配。
- 不适合盲目应用于大量实例。
- 自定义分配器数组通常不能直接用作常规 UPROPERTY 容器。

例如：

```cpp
TArray<FHitResult, TInlineAllocator<128>> Results;
```

由于 `FHitResult` 本身体积较大，预留大量内联元素有可能产生明显的栈空间或对象体积压力。

---

# 十三、UE 智能指针与 STL 智能指针 ★★★★★

UE 存在两套需要区分的对象生命周期管理体系。

```mermaid
flowchart TD
    A["UE 对象生命周期管理"]
    A --> B["普通 C++ 对象"]
    A --> C["UObject 对象"]

    B --> D["TSharedPtr"]
    B --> E["TWeakPtr"]
    B --> F["TUniquePtr"]

    C --> G["TObjectPtr"]
    C --> H["TWeakObjectPtr"]
    C --> I["TSoftObjectPtr"]
    C --> J["TStrongObjectPtr"]
```

## 13.1 TSharedPtr 共享智能指针

```cpp
TSharedPtr<FSkillData> Skill =
    MakeShared<FSkillData>(1001, TEXT("普通攻击"));

TSharedPtr<FSkillData> AnotherSkill = Skill;
```

多个共享指针通过引用计数共同管理对象。

| 操作 | 强引用计数 |
|---|---:|
| MakeShared | 1 |
| 复制一个 TSharedPtr | 2 |
| 一个指针 Reset | 1 |
| 最后一个指针 Reset | 0 |

当强引用计数变成零时，对象被销毁。

---

## 13.2 TWeakPtr 弱智能指针

用于观察对象生命周期，不增加强引用计数。

```cpp
TSharedPtr<FSkillData> SharedSkill =
    MakeShared<FSkillData>(1001, TEXT("普攻"));

TWeakPtr<FSkillData> WeakSkill = SharedSkill;

if (TSharedPtr<FSkillData> Skill = WeakSkill.Pin())
{
    // 对象仍然存在
}
```

主要用途是解决循环引用问题。

```mermaid
flowchart LR
    A["对象 A"] -->|"TSharedPtr 强引用"| B["对象 B"]
    B -.->|"TWeakPtr 弱引用"| A
```

如果两个对象互相持有强引用，即使外部引用全部消失，也可能因为引用计数无法归零而产生内存泄漏。

---

## 13.3 TUniquePtr 独占智能指针

```cpp
TUniquePtr<FSkillData> Skill =
    MakeUnique<FSkillData>(1001, TEXT("普攻"));
```

独占所有权，不允许直接复制。

```cpp
// 错误
TUniquePtr<FSkillData> Other = Skill;
```

可以移动：

```cpp
TUniquePtr<FSkillData> Other = MoveTemp(Skill);
```

适合：

- 单一所有者的运行时数据。
- 独立算法对象。
- 普通 C++ 管理器内部对象。
- 需要稳定对象地址的动态数组。

---

## 13.4 UObject 应该使用什么指针？

```cpp
// 错误的生命周期管理方式
TSharedPtr<AActor> Enemy;
```

UE 普通共享智能指针与 UObject 的 GC 生命周期管理机制不兼容，不能用它们接管 UObject 的销毁。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/smart-pointers-in-unreal-engine?utm_source=chatgpt.com)

正确的选择如下。

| 类型 | 主要用途 | 是否阻止正常 GC 回收 |
|---|---|---|
| `TObjectPtr` + UPROPERTY | 持久 UObject 强引用 | 可达引用链中可以 |
| `TWeakObjectPtr` | 临时目标、缓存 | 否 |
| `TSoftObjectPtr` | 资源软引用、异步加载 | 否 |
| `TStrongObjectPtr` | 非 UObject 所有者强引用 | 是 |
| `TObjectKey` | 对象身份哈希键 | 否 |
| 普通 UObject 裸指针 | 短期使用 | 默认否 |

例如：

```cpp
// 拥有的运行时技能对象
UPROPERTY()
TArray<TObjectPtr<UMySkill>> OwnedSkills;

// 当前锁定目标
TWeakObjectPtr<AActor> LockedTarget;

// 技能动画软引用
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> AttackMontage;
```

`TObjectPtr` 结合反射属性可以形成 GC 强引用，`TWeakObjectPtr` 适合不希望延长目标生命周期的场景。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

需要注意，GC 强引用也无法阻止 Actor 被主动调用 `Destroy()`。

---

# 十四、TArray、TMap、TSet 性能对比 ★★★★★

这是面试中最容易直接问到的一张表。

| 对比项 | TArray | TMap | TSet |
|---|---|---|---|
| 底层结构 | 连续动态数组 | 哈希键值映射 | 哈希集合 |
| 下标访问 | O(1) | 按 Key 查询 | 不提供普通顺序下标语义 |
| 按值或键查询 | O(n) | 平均 O(1) | 平均 O(1) |
| 添加 | 均摊 O(1) | 平均 O(1) | 平均 O(1) |
| 按值删除 | O(n) | 平均 O(1)，按键 | 平均 O(1) |
| 内存占用 | 通常较低 | 通常较高 | 通常较高 |
| CPU 缓存友好度 | 高 | 相对较低 | 相对较低 |
| 保持元素顺序 | 支持 | 无稳定保证 | 无稳定保证 |
| 允许重复 | 是 | Key 唯一 | 默认不允许 |
| 高频遍历 | 非常适合 | 视数据而定 | 视数据而定 |
| 高频查找 | 适合小规模数据 | 非常适合 | 非常适合 |
| 自动去重 | AddUnique | Key 唯一 | 支持 |

---

## 14.1 为什么 TArray 遍历效率高？

核心原因是 CPU Cache（高速缓存）和空间局部性。

现代 CPU 从内存读取数据时，一般会读取一个 Cache Line（缓存行）。

假设缓存行大小为 64 字节，一个 int32 占用 4 字节。

\[
64 \div 4 = 16
\]

理论上一个完整对齐的缓存行可以容纳 16 个 int32。

```mermaid
flowchart TD
    A["CPU 请求第一个元素"] --> B["读取一个缓存行"]
    B --> C["连续存储的多个元素进入缓存"]
    C --> D["后续遍历直接命中缓存"]
    D --> E["减少主内存访问"]
```

而哈希表查找可能需要访问：

1. 哈希桶。
2. 元素存储区域。
3. 冲突链中的其他元素。

这些访问的位置可能不连续，导致更多 Cache Miss（缓存未命中）。

因此游戏开发中的性能优化不能只比较大 O 时间复杂度。

还要考虑：

- Cache Hit（缓存命中）。
- Cache Miss（缓存未命中）。
- Memory Allocation（内存分配）。
- Branch Prediction（分支预测）。
- Data Locality（数据局部性）。
- 数据实际规模。

---

# 十五、商业动作游戏中的容器设计

下面以类似《鸣潮》的动作游戏架构为例，属于通用工程设计示例，不代表该游戏实际内部源码。

## 15.1 容器选择

| 游戏系统 | 推荐容器 | 原因 |
|---|---|---|
| 技能配置表 | TMap | 根据技能 ID 快速查找 |
| 当前技能列表 | TArray | 高频遍历 |
| 技能冷却管理 | TMap | 按技能 ID 查询 |
| Buff 管理 | TArray + TMap | 遍历和快速查询 |
| 命中去重 | TSet | 快速判断是否命中过 |
| 连招序列 | TArray | 保持顺序 |
| 输入缓存 | 环形缓冲区 | 高频写入和淘汰 |
| AI 仇恨表 | TMap | 按目标查询状态 |
| 自动锁敌 | TArray | 遍历评分 |
| 子弹对象池 | TArray | 快速遍历和交换删除 |
| 资源缓存 | TMap | 资源 ID 映射 |
| 异步任务结果 | TQueue | 跨线程传递 |
| UI 页面栈 | TArray | 后进先出 |
| 网络历史帧 | 环形缓冲区 | 固定数量历史记录 |
| A* 寻路 OpenList | TArray Heap | 快速寻找最高优先级节点 |

---

## 15.2 实战：高性能 Buff 管理系统

假设角色身上存在大量 Buff。

需要支持：

- 每帧更新 Buff 持续时间。
- 根据 Buff ID 快速查询。
- 快速添加 Buff。
- 快速删除 Buff。
- 尽量减少动态内存分配。

只使用 TArray，按 ID 查询需要 O(n)。

只使用 TMap，高频遍历的内存局部性可能不够理想。

可以结合两个容器的优势。

```cpp
struct FBuffRuntimeData
{
    int32 BuffID = 0;

    // 剩余持续时间
    float RemainingTime = 0.f;

    // 当前层数
    int32 StackCount = 1;
};
```

```cpp
// 连续存储所有 Buff 数据
TArray<FBuffRuntimeData> ActiveBuffs;

// BuffID 对应数组下标
TMap<int32, int32> BuffIndexMap;
```

假设当前数据：

| 数组下标 | BuffID | Buff 名称 |
|---|---|---|
| 0 | 1001 | 攻击强化 |
| 1 | 1002 | 移速提升 |
| 2 | 1003 | 燃烧 |
| 3 | 1004 | 冰冻 |

哈希表记录：

| BuffID | 数组下标 |
|---|---:|
| 1001 | 0 |
| 1002 | 1 |
| 1003 | 2 |
| 1004 | 3 |

### 添加 Buff

```cpp
void AddBuff(const FBuffRuntimeData& NewBuff)
{
    // 已经存在则刷新
    if (const int32* Index =
        BuffIndexMap.Find(NewBuff.BuffID))
    {
        FBuffRuntimeData& Existing = ActiveBuffs[*Index];

        Existing.RemainingTime = NewBuff.RemainingTime;
        Existing.StackCount++;

        return;
    }

    // 添加新 Buff，并记录下标
    const int32 NewIndex = ActiveBuffs.Add(NewBuff);

    BuffIndexMap.Add(NewBuff.BuffID, NewIndex);
}
```

这里假设每个 BuffID 对应一个可叠层的实例，且传入的 NewBuff 来自数组外部。

### 查找 Buff

```cpp
FBuffRuntimeData* FindBuff(int32 BuffID)
{
    if (const int32* Index = BuffIndexMap.Find(BuffID))
    {
        return &ActiveBuffs[*Index];
    }

    return nullptr;
}
```

平均查询复杂度 O(1)。

返回的指针只适合短期使用。

### 删除 Buff

```cpp
void RemoveBuff(int32 BuffID)
{
    const int32* FoundIndex = BuffIndexMap.Find(BuffID);

    if (!FoundIndex)
    {
        return;
    }

    // 先复制下标，避免后续修改 Map 导致指针失效
    const int32 RemoveIndex = *FoundIndex;

    // 获取最后一个元素的下标
    const int32 LastIndex = ActiveBuffs.Num() - 1;

    // 如果要删除的不是最后一个元素
    if (RemoveIndex != LastIndex)
    {
        // 尾部元素即将被交换到删除位置
        const int32 MovedBuffID =
            ActiveBuffs[LastIndex].BuffID;

        // 更新被移动元素的索引映射
        BuffIndexMap.FindChecked(MovedBuffID) = RemoveIndex;
    }

    // 使用交换删除，避免大量元素搬迁
    ActiveBuffs.RemoveAtSwap(
        RemoveIndex,
        1,
        EAllowShrinking::No
    );

    // 删除原 Buff 的映射
    BuffIndexMap.Remove(BuffID);
}
```

删除 Buff 1002 后：

| 数组下标 | BuffID | Buff 名称 |
|---|---|---|
| 0 | 1001 | 攻击强化 |
| 1 | 1004 | 冰冻 |
| 2 | 1003 | 燃烧 |

这里最关键的操作是将 Buff 1004 的映射从 3 修改为 1。

否则后续查找就会访问错误的位置。

### 每帧更新

```cpp
void TickBuffs(float DeltaTime)
{
    for (int32 i = ActiveBuffs.Num() - 1; i >= 0; --i)
    {
        FBuffRuntimeData& Buff = ActiveBuffs[i];

        Buff.RemainingTime -= DeltaTime;

        if (Buff.RemainingTime <= 0.f)
        {
            RemoveBuff(Buff.BuffID);
        }
    }
}
```

如果 Buff 到期会触发复杂回调，回调中可能增删其他 Buff，建议先收集需要移除的 ID，在遍历结束后再统一执行删除和回调。

### 最终性能

| 操作 | 时间复杂度 |
|---|---|
| 添加 | 平均 O(1) |
| 查找 | 平均 O(1) |
| 删除 | 平均 O(1) |
| 遍历更新 | O(n) |

这种设计通常称为**稠密数组配合索引映射**，适用于 Buff 系统、实体管理、子弹管理以及对象池等高频更新场景。

---

# 十六、UE5 容器与多线程安全

## 16.1 TArray、TMap、TSet 是否线程安全？

默认情况下，这些容器没有提供通用的并发修改保护。

例如：

```cpp
// 工作线程 A
Enemies.Add(EnemyA);

// 工作线程 B
Enemies.Add(EnemyB);
```

可能发生：

- 两个线程同时修改 Num。
- 一个线程扩容，另一个线程访问旧地址。
- 元素覆盖。
- 数据竞争。
- 内存损坏。
- 随机崩溃。

### 常见并发场景

| 操作 | 是否通常安全 |
|---|---|
| 多线程只读，数据已经正确发布且无修改 | 可以 |
| 一个线程读取，另一个线程 Add | 不安全 |
| 两个线程同时 Add | 不安全 |
| 一个线程遍历，另一个线程删除 | 不安全 |
| 多线程修改已经预分配好的不同普通元素，且不改变容器结构 | 满足元素独立等条件时可以 |
| 使用锁保护共享容器 | 正确加锁时可以 |
| 使用符合模式的线程安全队列 | 可以 |

## 16.2 解决方案一：互斥锁

```cpp
FCriticalSection Mutex;

TArray<int32> Results;
```

```cpp
void AddResult(int32 Result)
{
    FScopeLock Lock(&Mutex);

    Results.Add(Result);
}
```

所有可能冲突的访问都必须遵循相同的同步规则。

---

## 16.3 解决方案二：预分配加 ParallelFor

```cpp
TArray<float> DamageResults;

// 提前确定数组大小
DamageResults.SetNum(1000);

ParallelFor(1000, [&DamageResults](int32 Index)
{
    // 每个线程只写自己负责的元素
    DamageResults[Index] = CalculateDamage(Index);
});
```

前提包括：

- 数组执行过程中不发生扩容、删除等结构变化。
- CalculateDamage 自身线程安全。
- 每个任务写入独立元素。
- 不直接访问线程不安全的 UObject 状态。

特别注意 `TBitArray` 这类压缩位存储，即使修改不同下标，也可能修改同一个底层机器字，需要额外处理并发冲突。

---

# 十七、UE5 STL 高频面试题及答案

## 1. TArray 和 std::vector 有什么区别？★★★★★

两者都采用连续动态数组结构，都支持 O(1) 随机访问和均摊 O(1) 尾部添加。

UE 的 TArray 额外提供：

- UE 反射与序列化相关支持。
- UE 分配器体系。
- RemoveAtSwap 等游戏开发常用接口。
- 内置堆操作。
- 与 UE 对象管理体系配合的能力。
- 特定的元素可重定位要求。

---

## 2. TMap 对应 std::map 吗？★★★★★

TMap 在功能和查询特性上更接近 `std::unordered_map`。

| 容器 | 常见底层实现 | 查找复杂度 | 是否有序 |
|---|---|---|---|
| std::map | 通常为红黑树 | O(log n) | 是 |
| std::unordered_map | 哈希表 | 平均 O(1) | 否 |
| TMap | 哈希映射 | 平均 O(1) | 无稳定顺序保证 |

标准只规定 `std::map` 的行为和复杂度要求，并不强制使用红黑树。

---

## 3. TArray 扩容为什么会导致指针失效？★★★★★

扩容时分配器可能申请新的内存，将原来的元素搬迁到新位置，并释放旧内存。

之前获取的元素地址可能指向已经释放的内存，从而成为悬空指针。

可以通过提前 Reserve、重新获取元素、稳定 ID 或句柄等方式规避。

---

## 4. Reserve 和 SetNum 有什么区别？★★★★★

Reserve 只预留容量，不改变有效元素数量。

SetNum 会改变有效元素数量，并根据需要构造或销毁元素。

---

## 5. RemoveAt 与 RemoveAtSwap 的区别？★★★★★

RemoveAt 保持数组顺序，需要搬迁后续元素。

RemoveAtSwap 使用末尾元素填补被删除的位置，无需保持原始顺序，单元素删除且不缩容时通常为 O(1)。

---

## 6. TMap 为什么需要 GetTypeHash 和 operator==？★★★★★

GetTypeHash 负责根据键计算哈希值，快速缩小查询范围。

operator== 负责处理哈希冲突，并确认两个键是否真正相等。

相等的键必须具有相同哈希值。

---

## 7. TMap 查询一定比 TArray 快吗？★★★★★

不一定。

小规模连续数组可能因为缓存局部性良好、计算开销小，反而拥有更好的查询性能。

大量频繁按键查询的场景，TMap 通常更合适。

---

## 8. Reset、Empty、Shrink 有什么区别？★★★★★

- Reset 清空元素并通常保留容量。
- Empty 清空元素，并默认释放动态存储。
- Shrink 保留元素并尝试减少闲置容量。

每帧复用的临时数组通常优先考虑 Reset。

---

## 9. Add 和 Emplace 有什么区别？★★★★★

Add 接收已有对象，通过复制或移动构造元素。

Emplace 接收构造参数，在容器内部直接构造对象，可以减少部分临时对象开销。

---

## 10. 如何避免遍历数组时删除元素导致的问题？★★★★★

使用：

- 逆序遍历。
- RemoveAll。
- RemoveAllSwap。
- 迭代器 RemoveCurrent。
- 延迟删除机制。

在存在复杂回调和重入问题时，延迟删除通常更容易维护。

---

## 11. TArray 中保存 UObject 指针是否会阻止 GC？★★★★★

取决于数组是否处于 GC 可以追踪的引用链中，以及元素采用什么引用类型。

常见的持久强引用写法是：

```cpp
UPROPERTY()
TArray<TObjectPtr<UObject>> Objects;
```

单纯使用 TArray 并不能保证对象不会被回收。

---

## 12. 为什么 UObject 不能使用 TSharedPtr 管理？★★★★★

UObject 使用引擎 GC 管理生命周期，TSharedPtr 则使用引用计数和普通 C++ 对象销毁机制。

两者具有不同的所有权与销毁规则，混用可能造成错误销毁和内存问题。

---

## 13. TArray、TMap 是否线程安全？★★★★★

默认不支持无保护的并发结构修改。

可以使用互斥锁、线程安全队列、线程本地容器、只读快照或预分配后的独立元素并行计算进行处理。

---

## 14. TInlineAllocator 的优缺点是什么？★★★★

优点是通过内联存储减少小规模数组的动态分配，提高高频临时容器的使用效率。

缺点是增加容器对象体积，内联容量设置过大可能造成内存浪费，超过容量仍然需要外部分配。

---

## 15. 如何设计既支持快速查找，又支持高效遍历的容器？★★★★★

使用：

```cpp
TArray<FData> DataArray;
TMap<int32, int32> IDToIndex;
```

TArray 负责连续存储和高效遍历，TMap 负责根据 ID 快速定位下标。

删除时采用 RemoveAtSwap，并同步更新被移动元素的索引映射。

该方案可以实现平均 O(1) 的查询、添加与删除，同时拥有良好的顺序遍历性能。

---

# 十八、面试重点总结

如果你的目标是中高级 UE5 动作游戏客户端岗位，建议按照下面的优先级复习。

| 优先级 | 必须掌握的知识 |
|---|---|
| P0 | TArray 连续内存与扩容机制 |
| P0 | TArray 指针、引用和迭代器失效 |
| P0 | TMap 哈希表与哈希冲突 |
| P0 | TSet 去重与攻击判定应用 |
| P0 | Reserve、SetNum、Reset、Empty |
| P0 | RemoveAt、RemoveAtSwap |
| P0 | UObject GC 与容器引用关系 |
| P0 | MoveTemp、复制构造与移动构造 |
| P1 | TSparseArray 稀疏数组 |
| P1 | TInlineAllocator 内联分配器 |
| P1 | CPU Cache 与数据局部性 |
| P1 | TArray + TMap 组合容器设计 |
| P1 | 迭代器安全删除 |
| P1 | 容器多线程安全 |
| P1 | TSharedPtr、TWeakPtr、TUniquePtr |
| P2 | TArrayView、TOptional、TBitArray |
| P2 | Heap、TQueue、环形缓冲区 |
| P2 | 自定义分配器与可重定位性 |

**对于商业动作游戏开发，最值得深入掌握的三个能力是容器选型、内存生命周期管理和高频逻辑性能优化。** 面试时如果能结合 Buff 管理、攻击命中去重、子弹对象池、输入缓存等实际场景解释设计取舍，会比单纯背诵 API 和时间复杂度更有说服力。

以上源码结构为便于理解而简化的教学模型，C++ 片段按常见 UE5 接口编写，未在特定版本的 UE 工程中编译验证。
