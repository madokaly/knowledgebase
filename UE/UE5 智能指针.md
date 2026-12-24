# UE5 智能指针详解

UE5 智能指针是 **C++ 内存管理、UObject 垃圾回收、资源异步加载、多线程编程**中的核心知识，也是 UE 游戏客户端开发的高频面试内容。

尤其在大型动作游戏中，技能系统、Buff 系统、角色锁定、资源管理、异步任务等模块都会大量使用智能指针。

我制作了一个交互式实验，可以逐步观察引用计数、GC、角色销毁、技能资源加载过程中指针的变化。

**交互式演示：UE5-Smart-Pointer-Lab.html[UE5-Smart-Pointer-Lab.html](sandbox:/mnt/data/UE5-Smart-Pointer-Lab.html)**

包含四个实验和四道面试自测题。实验采用简化的生命周期模型，已验证全部 20 个步骤的交互逻辑，未在 UE 工程中实际编译运行。

---

# 一、UE5 智能指针体系

UE5 的智能指针首先要分成两大类。

- **普通 C++ 对象智能指针**，主要依靠 RAII 和引用计数管理生命周期。
- **UObject 对象指针**，主要配合 UE 的 GC（Garbage Collection，垃圾回收）系统管理生命周期。

这两套体系的底层原理完全不同。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/object-pointers-in-unreal-engine?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["UE5 智能指针体系"]
    A --> B["普通 C++ 对象"]
    A --> C["UObject 对象"]

    B --> D["TUniquePtr 独占指针"]
    B --> E["TSharedPtr 共享指针"]
    B --> F["TSharedRef 共享引用"]
    B --> G["TWeakPtr 弱指针"]

    C --> H["TObjectPtr 对象指针"]
    C --> I["TWeakObjectPtr 弱对象指针"]
    C --> J["TSoftObjectPtr 软对象指针"]
    C --> K["TStrongObjectPtr 强对象指针"]
    C --> L["TSoftClassPtr 软类指针"]
```

## 1.1 常用智能指针汇总

| 智能指针 | 中文名称 | 管理对象 | 是否延长生命周期 | 重要程度 |
|---|---|---|---|---|
| `TUniquePtr` | 独占指针 | 普通 C++ | 是 | ★★★★★ |
| `TSharedPtr` | 共享指针 | 普通 C++ | 是 | ★★★★★ |
| `TSharedRef` | 共享引用 | 普通 C++ | 是 | ★★★★★ |
| `TWeakPtr` | 弱指针 | 普通 C++ | 否 | ★★★★★ |
| `TObjectPtr` | 对象指针 | UObject | GC 可追踪时是 | ★★★★★ |
| `TWeakObjectPtr` | 弱对象指针 | UObject | 否 | ★★★★★ |
| `TSoftObjectPtr` | 软对象指针 | UObject | 否 | ★★★★★ |
| `TSoftClassPtr` | 软类指针 | UClass | 否 | ★★★★★ |
| `TStrongObjectPtr` | 强对象指针 | UObject | 是 | ★★★★ |

其中，`TObjectPtr` 通常需要配合 `UPROPERTY()`，并且持有者本身能够被 GC 追踪。

## 1.2 与标准 C++ 智能指针对比

| UE5 | 标准 C++ | 作用 |
|---|---|---|
| `TUniquePtr` | `std::unique_ptr` | 独占所有权 |
| `TSharedPtr` | `std::shared_ptr` | 共享所有权 |
| `TWeakPtr` | `std::weak_ptr` | 弱引用 |
| `TSharedRef` | 无直接对应类型 | 不允许为空的共享引用 |
| `TSharedFromThis` | `std::enable_shared_from_this` | 获取自身共享引用 |
| `MakeUnique` | `std::make_unique` | 创建独占指针 |
| `MakeShared` | `std::make_shared` | 创建共享对象 |
| `MoveTemp` | `std::move` | 转换为右值，支持移动语义 |

---

# 二、为什么需要智能指针

## 2.1 内存泄漏（Memory Leak）

传统 C++ 需要手动管理堆内存。

```cpp
void ExecuteSkill()
{
    FSkillData* Skill = new FSkillData();

    if (!Skill->CanExecute())
    {
        return; // 提前返回，忘记释放内存
    }

    delete Skill;
}
```

当技能无法执行时，函数直接返回，导致内存泄漏。

使用智能指针。

```cpp
void ExecuteSkill()
{
    TUniquePtr<FSkillData> Skill = MakeUnique<FSkillData>();

    if (!Skill->CanExecute())
    {
        return; // 离开作用域，自动释放
    }

    // 函数结束时同样自动释放
}
```

这就是 RAII 的应用。

## 2.2 RAII 原理

**RAII（Resource Acquisition Is Initialization，资源获取即初始化）**

核心思想是将资源的生命周期绑定到 C++ 对象的生命周期。

```mermaid
flowchart TD
    A["进入作用域"] --> B["创建智能指针"]
    B --> C["获取并管理资源"]
    C --> D["使用资源"]
    D --> E["离开作用域"]
    E --> F["智能指针执行析构函数"]
    F --> G["按所有权规则释放资源"]
```

RAII 可以管理的资源包括：

- 堆内存
- 文件句柄
- 互斥锁
- 网络连接
- 第三方 SDK 资源
- 部分渲染资源

UE 中的 `FScopeLock` 同样运用了 RAII 思想。

---

## 2.3 悬空指针（Dangling Pointer）

```cpp
FSkillData* A = new FSkillData();

FSkillData* B = A;

delete A;

B->Execute(); // 访问已经释放的内存
```

虽然 A 指向的对象已经释放，但 B 仍保留原来的内存地址。

此时即使判断：

```cpp
if (B != nullptr)
{
    B->Execute(); // 仍然可能崩溃
}
```

也无法保证安全。

因为：

**指针地址非空，不代表指向的对象仍然有效。**

这也是 UE 中弱指针非常重要的原因。

---

# 三、TUniquePtr 独占智能指针

**面试频率：★★★★★**

## 3.1 核心原理

`TUniquePtr` 表示一个对象只能有一个所有者。

特点：

- 独占所有权。
- 不允许复制。
- 允许移动。
- 不需要引用计数。
- 自身析构时自动销毁持有的对象。
- 默认删除器下通常与普通指针大小相同。

```mermaid
flowchart LR
    A["TUniquePtr"] -->|"独占所有权"| B["FSkillData"]
    C["普通裸指针"] -.->|"临时观察"| B
```

允许其他裸指针临时访问对象，但资源释放责任只有一个。

## 3.2 基本使用

```cpp
struct FSkillData
{
    int32 Damage = 100;

    FSkillData()
    {
        UE_LOG(LogTemp, Warning, TEXT("技能数据创建"));
    }

    ~FSkillData()
    {
        UE_LOG(LogTemp, Warning, TEXT("技能数据销毁"));
    }
};
```

```cpp
void TestUniquePtr()
{
    // 创建独占指针
    TUniquePtr<FSkillData> Skill = MakeUnique<FSkillData>();

    // 访问成员
    Skill->Damage = 200;

    // 获取原始指针，不转移所有权
    FSkillData* RawPtr = Skill.Get();

    // 判断是否有效
    if (Skill.IsValid())
    {
        UE_LOG(LogTemp, Warning, TEXT("%d"), Skill->Damage);
    }

    // 离开作用域自动释放
}
```

输出结果：

```text
技能数据创建
200
技能数据销毁
```

---

## 3.3 为什么不能复制

```cpp
TUniquePtr<FSkillData> A = MakeUnique<FSkillData>();

TUniquePtr<FSkillData> B = A; // 编译错误
```

假如允许复制，就会出现两个独占指针管理同一块内存。

两个指针分别析构时，都可能执行 `delete`，从而造成重复释放。

因此其底层禁止了拷贝构造和拷贝赋值。

简化原理如下。

```cpp
template<typename T>
class TMyUniquePtr
{
private:

    T* Ptr = nullptr;

public:

    explicit TMyUniquePtr(T* InPtr)
        : Ptr(InPtr)
    {
    }

    // 禁止复制
    TMyUniquePtr(const TMyUniquePtr&) = delete;

    TMyUniquePtr& operator=(const TMyUniquePtr&) = delete;

    // 析构时释放资源
    ~TMyUniquePtr()
    {
        delete Ptr;
    }
};
```

以上是教学简化实现，省略了删除器、类型转换等细节。

---

## 3.4 MoveTemp 转移所有权

```cpp
TUniquePtr<FSkillData> A = MakeUnique<FSkillData>();

TUniquePtr<FSkillData> B = MoveTemp(A);
```

移动前后：

| 状态 | A | B | 实际对象 |
|---|---|---|---|
| 移动前 | 持有对象 | 空 | 存活 |
| 移动后 | 空 | 持有对象 | 存活 |
| B 析构后 | 空 | 已析构 | 已销毁 |

底层移动构造原理：

```cpp
TMyUniquePtr(TMyUniquePtr&& Other)
{
    // 接管原指针
    Ptr = Other.Ptr;

    // 原对象放弃所有权
    Other.Ptr = nullptr;
}
```

注意：

`MoveTemp()` 本身主要负责右值转换，真正转移所有权的是移动构造函数或移动赋值运算符。

整个过程通常不会复制 `FSkillData` 对象。

---

## 3.5 Get、Reset、Release 的区别

这是常见面试题。

| 方法 | 返回裸指针 | 放弃所有权 | 销毁原对象 |
|---|---|---|---|
| `Get()` | 是 | 否 | 否 |
| `Reset()` | 否 | 是 | 是 |
| `Release()` | 是 | 是 | 否 |

```cpp
TUniquePtr<FSkillData> Skill = MakeUnique<FSkillData>();

// 仅获取地址
FSkillData* A = Skill.Get();

// 放弃管理，将释放责任交给调用方
FSkillData* B = Skill.Release();

// 此时 Skill 为空
// 对象依然存活

delete B;
```

使用 `Release()` 后，如果没有其他所有者接管，就需要自己负责释放资源。

---

## 3.6 游戏开发实际应用

例如角色的战斗状态机。

```cpp
class FCombatStateMachine
{
public:

    void Update(float DeltaTime)
    {
        // 更新战斗状态
    }
};
```

```cpp
class FCombatManager
{
private:

    // 战斗管理器独占状态机
    TUniquePtr<FCombatStateMachine> StateMachine;

public:

    FCombatManager()
    {
        StateMachine = MakeUnique<FCombatStateMachine>();
    }

    void Tick(float DeltaTime)
    {
        StateMachine->Update(DeltaTime);
    }
};
```

适合以下场景：

- 战斗状态机
- 自定义算法对象
- 物理计算辅助对象
- 第三方 SDK 封装
- 需要动态创建和切换的策略对象

如果一个普通 C++ 对象可以直接作为成员存储，且不需要动态生命周期或多态，也可以直接使用值成员，避免额外堆分配。

---

# 四、TSharedPtr 共享智能指针

**面试频率：★★★★★**

这是普通 C++ 智能指针中最需要深入理解的部分。

## 4.1 核心原理

`TSharedPtr` 允许多个智能指针共同拥有一个对象。

底层通过 **Reference Counting（引用计数）** 管理对象生命周期。

当最后一个共享所有者释放时，对象执行析构。

```mermaid
flowchart TD
    A["技能系统 TSharedPtr"]
    B["伤害系统 TSharedPtr"]
    C["战斗日志 TSharedPtr"]

    A --> D["引用控制块"]
    B --> D
    C --> D

    D --> E["强引用计数 = 3"]
    D --> F["FHitData 命中数据"]
```

## 4.2 基本使用

```cpp
struct FHitData
{
    float Damage = 100.f;

    ~FHitData()
    {
        UE_LOG(LogTemp, Warning, TEXT("命中数据销毁"));
    }
};
```

```cpp
void TestSharedPtr()
{
    // 强引用计数 = 1
    TSharedPtr<FHitData> A = MakeShared<FHitData>();

    // 强引用计数 = 2
    TSharedPtr<FHitData> B = A;

    {
        // 强引用计数 = 3
        TSharedPtr<FHitData> C = B;

        C->Damage = 500.f;

    } // C 析构，强引用计数 = 2

    // 强引用计数 = 1
    A.Reset();

    // B 仍然有效
    UE_LOG(LogTemp, Warning, TEXT("%f"), B->Damage);

    // 强引用计数 = 0
    // 触发 FHitData 析构
    B.Reset();
}
```

引用计数变化：

| 操作 | 强引用计数 | 对象状态 |
|---|---:|---|
| 创建 A | 1 | 存活 |
| B = A | 2 | 存活 |
| C = B | 3 | 存活 |
| C 离开作用域 | 2 | 存活 |
| A.Reset() | 1 | 存活 |
| B.Reset() | 0 | 析构 |

## 4.3 TSharedPtr 底层源码结构

主要源码位置：

```text
Engine/Source/Runtime/Core/Public/Templates/
    SharedPointer.h
    SharedPointerInternals.h
    UniquePtr.h
```

从概念上看，一个 `TSharedPtr` 主要包含两个部分。

```cpp
template<typename T>
class TSharedPtr
{
private:

    // 实际对象地址
    T* Object;

    // 引用控制器
    FSharedReferencer SharedReferenceCount;
};
```

引用控制器内部还会关联一个引用控制块。

简化结构如下。

```cpp
class FReferenceController
{
public:

    // 强引用计数
    int32 SharedReferenceCount;

    // 弱引用计数
    int32 WeakReferenceCount;

    // 销毁管理的实际对象
    virtual void DestroyObject() = 0;
};
```

真实引擎还包含线程安全模式、删除器、模板特化等实现。

```mermaid
flowchart TD
    A["TSharedPtr A"] --> B["对象地址"]
    A --> C["控制块地址"]

    D["TSharedPtr B"] --> B
    D --> C

    B --> E["实际对象 FHitData"]

    C --> F["Reference Controller"]
    F --> G["强引用计数"]
    F --> H["弱引用计数"]
    F --> I["对象销毁逻辑"]
```

### 为什么需要控制块

因为实际对象可能只是一个普通结构体。

```cpp
struct FHitData
{
    float Damage;
};
```

它内部没有任何引用计数成员。

UE 通过额外的控制块管理生命周期，这种方式叫做：

**Non-Intrusive Reference Counting（非侵入式引用计数）。**

对象本身不需要继承特定基类。

---

## 4.4 强引用计数和弱引用计数

理解它们的区别是面试重点。

| 计数 | 控制内容 |
|---|---|
| 强引用计数 | 实际对象是否继续存活 |
| 弱引用计数 | 引用控制块是否仍需要保留 |

例如：

```cpp
TSharedPtr<FHitData> A = MakeShared<FHitData>();

TWeakPtr<FHitData> W = A;

A.Reset();
```

此时：

- 强引用计数归零。
- `FHitData` 执行析构。
- W 仍然存在。
- 控制块仍然需要保留。
- W 可以判断对象是否已经失效。

继续执行：

```cpp
W.Reset();
```

当不再需要控制块时，控制块才会释放。

```mermaid
flowchart TD
    A["创建共享对象"] --> B["强引用存在"]
    B --> C["最后一个强引用释放"]
    C --> D["实际对象执行析构"]
    D --> E{"是否仍存在弱引用"}
    E -->|"是"| F["保留控制块"]
    F --> G["最后一个弱引用释放"]
    G --> H["释放控制块"]
    E -->|"否"| H
```

需要注意，具体实现可能在弱引用计数中包含一个内部隐式计数，因此底层数值不一定等于代码中显式创建的 `TWeakPtr` 数量。

---

# 五、MakeShared 和 MakeShareable 的区别

**面试频率：★★★★★**

## 5.1 MakeShared

```cpp
TSharedPtr<FHitData> Data = MakeShared<FHitData>();
```

通常将实际对象与引用控制块放在同一次内存分配中。

## 5.2 MakeShareable

```cpp
TSharedPtr<FHitData> Data = MakeShareable(new FHitData());
```

实际对象先通过 `new` 分配，然后额外创建引用控制块。

| 对比项 | MakeShared | MakeShareable |
|---|---|---|
| 通常的内存分配次数 | 1 次 | 2 次 |
| 对象与控制块 | 同一块分配 | 分开分配 |
| 缓存局部性 | 通常更好 | 相对较差 |
| 接管已有裸指针 | 不适合 | 支持 |
| 自定义删除器 | 常规接口不支持 | 支持 |
| 常规推荐程度 | 优先 | 特定场景 |

Epic 官方也建议在适用时优先使用 `MakeShared`。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/smart-pointers-in-unreal-engine?utm_source=chatgpt.com)

### 一个容易忽略的细节

使用 `MakeShared` 时，对象和控制块位于同一块内存中。

假如对象非常大，而且存在长期存活的弱引用，那么强引用归零后：

- 对象已经析构。
- 对象内部管理的资源可以释放。
- 对象与控制块共用的那块内存可能仍需等待弱引用释放。

因此，对超大对象和长期弱引用缓存，需要考虑实际内存占用。

---

# 六、TSharedRef 共享引用

**面试频率：★★★★★**

## 6.1 核心原理

`TSharedRef` 可以理解为不允许为空的共享智能指针。

它与 `TSharedPtr` 使用相同的共享所有权机制。

```cpp
TSharedRef<FHitData> Data = MakeShared<FHitData>();
```

下面的写法不允许：

```cpp
TSharedRef<FHitData> Data;           // 无法默认构造

TSharedRef<FHitData> Data = nullptr; // 不允许为空
```

## 6.2 TSharedRef 与 TSharedPtr 的区别

| 对比项 | TSharedPtr | TSharedRef |
|---|---|---|
| 是否允许为空 | 是 | 否 |
| 是否可以默认构造 | 是 | 否 |
| 是否使用引用计数 | 是 | 是 |
| 是否可以共享所有权 | 是 | 是 |
| 是否支持 Reset() 置空 | 是 | 否 |
| 使用前是否通常需要判空 | 是 | 否 |

## 6.3 相互转换

### TSharedRef 转 TSharedPtr

```cpp
TSharedRef<FHitData> Ref = MakeShared<FHitData>();

TSharedPtr<FHitData> Ptr = Ref;
```

可以隐式转换。

### TSharedPtr 转 TSharedRef

```cpp
TSharedPtr<FHitData> Ptr = MakeShared<FHitData>();

if (Ptr.IsValid())
{
    TSharedRef<FHitData> Ref = Ptr.ToSharedRef();
}
```

必须确保 `Ptr` 有效。

否则 `ToSharedRef()` 可能触发断言。

### 高频面试细节

`MakeShared()` 的返回类型实际上是：

```cpp
TSharedRef<FHitData>
```

所以以下代码成立。

```cpp
auto Data = MakeShared<FHitData>();

// Data 的类型为 TSharedRef<FHitData>
```

`auto` 推导出的类型并非 `TSharedPtr`。

## 6.4 实际使用场景

UE 的 Slate UI 系统大量使用 `TSharedRef`。

```cpp
TSharedRef<SButton> Button =
    SNew(SButton)
    .Text(FText::FromString(TEXT("释放技能")));
```

原因是很多 UI 构建接口要求调用者必须提供一个有效的控件对象。

---

# 七、TWeakPtr 弱智能指针

**面试频率：★★★★★**

## 7.1 核心原理

`TWeakPtr` 用于观察共享对象。

特点：

- 不增加强引用计数。
- 不延长实际对象生命周期。
- 可以判断对象是否已经销毁。
- 可以通过 `Pin()` 获取临时共享指针。
- 可以解决循环引用。

## 7.2 基本使用

```cpp
TSharedPtr<FHitData> StrongPtr = MakeShared<FHitData>();

// 创建弱引用
TWeakPtr<FHitData> WeakPtr = StrongPtr;

// 弱引用不增加强引用计数
```

访问对象时：

```cpp
if (TSharedPtr<FHitData> PinnedPtr = WeakPtr.Pin())
{
    // Pin 成功，临时获得强引用
    PinnedPtr->Damage = 300.f;

} // PinnedPtr 析构，强引用计数减一
```

释放原始对象：

```cpp
StrongPtr.Reset();

if (!WeakPtr.IsValid())
{
    UE_LOG(LogTemp, Warning, TEXT("对象已经销毁"));
}
```

---

## 7.3 Pin() 的底层原理

`Pin()` 尝试将弱引用转换为强引用。

```mermaid
flowchart TD
    A["WeakPtr.Pin()"] --> B{"强引用计数是否大于 0"}
    B -->|"是"| C["尝试增加强引用计数"]
    C --> D["返回有效 TSharedPtr"]
    B -->|"否"| E["返回空 TSharedPtr"]
    D --> F["临时保证对象存活"]
```

线程安全模式下，判断和增加强引用计数需要通过原子操作协调，避免对象在检查与获取之间被销毁。

推荐写法：

```cpp
if (TSharedPtr<FHitData> Data = WeakPtr.Pin())
{
    Data->Damage = 100.f;
}
```

不推荐：

```cpp
if (WeakPtr.IsValid())
{
    WeakPtr.Pin()->Damage = 100.f;
}
```

因为在多线程情况下，`IsValid()` 成功之后，原来的强引用可能被另一个线程释放，随后 `Pin()` 仍有可能失败。

---

# 八、循环引用问题

**面试频率：★★★★★**

这是 `TSharedPtr` 最经典的面试题。

## 8.1 循环引用如何产生

假设有两个对象。

```cpp
class FSkill;

class FCharacterData
{
public:

    TSharedPtr<FSkill> Skill;
};

class FSkill
{
public:

    TSharedPtr<FCharacterData> Owner;
};
```

创建对象：

```cpp
TSharedPtr<FCharacterData> Character =
    MakeShared<FCharacterData>();

TSharedPtr<FSkill> Skill =
    MakeShared<FSkill>();

Character->Skill = Skill;

Skill->Owner = Character;
```

此时的引用关系：

```mermaid
flowchart TD
    A["外部 Character"] --> B["FCharacterData 强计数 2"]
    C["外部 Skill"] --> D["FSkill 强计数 2"]
    B -->|"强引用"| D
    D -->|"强引用"| B
```

执行：

```cpp
Character.Reset();

Skill.Reset();
```

结果：

```mermaid
flowchart LR
    A["FCharacterData 强计数 1"] -->|"强引用"| B["FSkill 强计数 1"]
    B -->|"强引用"| A
```

| 对象 | 初始计数 | 外部引用释放后 |
|---|---:|---:|
| Character | 2 | 1 |
| Skill | 2 | 1 |

两个对象都无法析构。

从而产生内存泄漏。

---

## 8.2 使用 TWeakPtr 解决

角色拥有技能，技能只需要知道自己的所属角色。

```cpp
class FCharacterData
{
public:

    TSharedPtr<FSkill> Skill;
};

class FSkill
{
public:

    // 不延长角色生命周期
    TWeakPtr<FCharacterData> Owner;
};
```

```mermaid
flowchart LR
    A["FCharacterData"] -->|"强引用，拥有技能"| B["FSkill"]
    B -.->|"弱引用，观察角色"| A
```

当外部强引用全部释放后，就能正常销毁。

### 游戏开发中的常见设计

| 对象关系 | 推荐方式 |
|---|---|
| 父节点持有子节点 | 强引用 |
| 子节点访问父节点 | 弱引用 |
| 管理器持有任务 | 强引用 |
| 任务访问管理器 | 弱引用 |
| UI 观察战斗数据 | 弱引用或事件通知 |
| 普通 C++ 技能访问角色 Actor | `TWeakObjectPtr` |

---

## 8.3 Lambda 引起的隐藏循环引用

实际项目中，这种问题更容易出现。

```cpp
class FSkillTask : public TSharedFromThis<FSkillTask>
{
public:

    TFunction<void()> Callback;

    void Init()
    {
        Callback = [Self = AsShared()]()
        {
            Self->Execute();
        };
    }

    void Execute()
    {
    }
};
```

这里出现的关系：

```mermaid
flowchart LR
    A["FSkillTask"] --> B["Callback"]
    B --> C["捕获的共享引用 Self"]
    C --> A
```

对象持有回调，回调又强引用对象自身。

解决方式：

```cpp
void Init()
{
    TWeakPtr<FSkillTask> WeakSelf = AsShared();

    Callback = [WeakSelf]()
    {
        if (TSharedPtr<FSkillTask> Self = WeakSelf.Pin())
        {
            Self->Execute();
        }
    };
}
```

这是异步任务、委托、事件系统中的高频内存泄漏原因。

---

# 九、TSharedFromThis 原理

**面试频率：★★★★**

假设一个普通 C++ 对象需要在自身成员函数中获取自己的共享指针。

错误写法：

```cpp
class FSkillTask
{
public:

    void Start()
    {
        TSharedPtr<FSkillTask> Self = MakeShareable(this);
    }
};
```

假设外部已经使用了：

```cpp
TSharedPtr<FSkillTask> Task = MakeShared<FSkillTask>();
```

此时 `MakeShareable(this)` 会为同一个对象建立新的独立控制块。

```mermaid
flowchart TD
    A["外部 TSharedPtr"] --> B["控制块 A"]
    C["内部 TSharedPtr"] --> D["控制块 B"]

    B --> E["同一个 FSkillTask"]
    D --> E
```

两个控制块分别认为自己拥有对象，容易导致非法释放或重复释放。

## 正确使用方式

```cpp
class FSkillTask : public TSharedFromThis<FSkillTask>
{
public:

    void Start()
    {
        // 复用原来的引用控制块
        TSharedRef<FSkillTask> Self = AsShared();
    }
};
```

```cpp
TSharedPtr<FSkillTask> Task = MakeShared<FSkillTask>();

Task->Start();
```

`TSharedFromThis` 内部维护与现有共享控制块关联的弱引用信息，从而能够获取自身的共享引用。

### 为什么构造函数中不能调用 AsShared()

```cpp
FSkillTask()
{
    auto Self = AsShared(); // 错误
}
```

因为构造函数执行时，共享所有权与对象自身的关联还没有完成。

推荐使用两阶段初始化。

```cpp
TSharedRef<FSkillTask> Task = MakeShared<FSkillTask>();

Task->Init();
```

---

# 十、UObject 为什么不能直接使用 TSharedPtr

**面试频率：★★★★★**

这是 UE5 智能指针体系最重要的分界点。

以下类型都属于 UObject 体系。

```cpp
UObject
AActor
APawn
ACharacter
UActorComponent
UAnimMontage
UTexture2D
UGameplayAbility
UAbilitySystemComponent
```

不应该这样管理：

```cpp
TSharedPtr<AActor> Actor;

TUniquePtr<UObject> Object;

TSharedPtr<UAnimMontage> Montage;
```

原因是 UE 的 UObject 有独立的对象管理和垃圾回收体系。

| 对比项 | 普通 C++ 对象 | UObject |
|---|---|---|
| 创建 | `new`、`MakeShared` | `NewObject` 等 |
| Actor 创建 | 不适用 | `SpawnActor` |
| 默认子对象创建 | 不适用 | `CreateDefaultSubobject` |
| 生命周期 | RAII、引用计数 | GC、引擎生命周期 |
| 销毁 | `delete`、智能指针析构 | 引擎销毁流程 |
| 反射 | 默认不支持 | 支持 |
| 蓝图 | 默认不支持 | 支持相应反射类型 |

如果使用普通共享指针接管 UObject，很可能同时存在两套互不协调的生命周期管理机制。

- 共享计数归零时，智能指针可能尝试错误地删除对象。
- GC 无法通过普通共享指针发现对应的 UObject 引用。
- UObject 可能已经被引擎销毁，而共享指针仍然认为对象有效。

Epic 官方明确说明普通智能指针库不适用于 UObject 体系。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/smart-pointers-in-unreal-engine?utm_source=chatgpt.com)

---

# 十一、TObjectPtr 对象指针

**面试频率：★★★★★**

这是 UE5 最常用的对象成员指针之一。

## 11.1 基本使用

UE4 项目中经常看到：

```cpp
UPROPERTY()
UStaticMeshComponent* Mesh;
```

UE5 推荐使用：

```cpp
UPROPERTY()
TObjectPtr<UStaticMeshComponent> Mesh;
```

例如：

```cpp
UCLASS()
class ACombatCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    ACombatCharacter();

private:

    UPROPERTY(VisibleAnywhere)
    TObjectPtr<UStaticMeshComponent> WeaponMesh;

    UPROPERTY()
    TObjectPtr<UAbilitySystemComponent> ASC;
};
```

```cpp
ACombatCharacter::ACombatCharacter()
{
    WeaponMesh =
        CreateDefaultSubobject<UStaticMeshComponent>(
            TEXT("WeaponMesh")
        );

    ASC =
        CreateDefaultSubobject<UAbilitySystemComponent>(
            TEXT("ASC")
        );
}
```

`TObjectPtr` 可以像普通对象指针一样访问成员。

```cpp
WeaponMesh->SetVisibility(true);

UStaticMeshComponent* RawMesh = WeaponMesh.Get();
```

---

## 11.2 TObjectPtr 的底层原理

`TObjectPtr` 与 `TSharedPtr` 最大的区别在于生命周期管理方式。

`TObjectPtr` 不依靠普通共享引用计数管理对象生命周期。

它封装了引擎的对象指针表示，并支持：

- UObject 引用追踪。
- GC 引用收集。
- 增量 GC 写屏障。
- 编辑器和资源依赖追踪。
- 序列化。
- 配合属性系统进行网络复制。

主要源码位置：

```text
Engine/Source/Runtime/CoreUObject/Public/UObject/
    ObjectPtr.h
    ObjectHandle.h
```

简化概念结构：

```cpp
template<typename T>
class TObjectPtr
{
private:

    FObjectPtr ObjectPtr;

public:

    T* Get() const;

    T* operator->() const;
};
```

具体对象句柄表示和解析行为会受到引擎版本、编译配置影响。

---

## 11.3 UE5 GC 如何判断对象是否应该回收

UE 的 UObject GC 核心思想是：

**Mark and Sweep（标记清除）与 Reachability Analysis（可达性分析）。**

从 GC Root（垃圾回收根集合）出发，沿着 GC 能识别的引用关系遍历对象。

```mermaid
flowchart TD
    A["GC Root 根集合"] --> B["World 等可达对象"]
    B --> C["Character"]
    C -->|"UPROPERTY"| D["SkillComponent"]
    D -->|"UPROPERTY"| E["SkillData"]
    D -->|"UPROPERTY"| F["AnimMontage"]

    G["临时 Buff 对象"] --> H["Buff 数据"]

    style G fill:#ffdddd,stroke:#c44,color:#222
    style H fill:#ffdddd,stroke:#c44,color:#222
```

图中的 `Character`、`SkillComponent`、`SkillData` 和 `AnimMontage` 都能够通过根集合到达。

临时 Buff 对象与 Buff 数据没有根引用路径，因此可以被 GC 回收。

简化流程：

```mermaid
flowchart TD
    A["开始 GC"] --> B["获取根集合"]
    B --> C["遍历可追踪的强引用"]
    C --> D["标记可达对象"]
    D --> E["收集不可达对象"]
    E --> F["执行对象销毁流程"]
    F --> G["释放内存"]
```

---

## 11.4 TObjectPtr 不加 UPROPERTY 会怎么样

这是非常常见的面试题。

```cpp
class FSkillManager
{
public:

    TObjectPtr<USkillData> SkillData;
};
```

仅仅使用 `TObjectPtr`，并不能保证 GC 自动发现这个成员。

因为 `FSkillManager` 是普通 C++ 类，默认不会被 UObject GC 遍历。

即使写在 UObject 中：

```cpp
UCLASS()
class USkillManager : public UObject
{
    GENERATED_BODY()

    TObjectPtr<USkillData> SkillData;
};
```

没有使用 `UPROPERTY()`，也没有手动上报引用时，不能依赖这个字段保证对象存活。

推荐写法：

```cpp
UCLASS()
class USkillManager : public UObject
{
    GENERATED_BODY()

    UPROPERTY()
    TObjectPtr<USkillData> SkillData;
};
```

前提是 `USkillManager` 自身也从根集合可达。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/object-pointers-in-unreal-engine?utm_source=chatgpt.com)

### 容器也一样

```cpp
// GC 可以通过反射追踪容器中的对象
UPROPERTY()
TArray<TObjectPtr<USkillData>> SkillList;
```

```cpp
// 默认无法依赖 GC 自动扫描
TArray<TObjectPtr<USkillData>> SkillList;
```

同理，一个 `USTRUCT` 内部即使存在 `UPROPERTY`，如果结构体实例本身没有被 GC 追踪，也不能自动建立完整的引用链。

---

## 11.5 UE5 为什么要引入 TObjectPtr

一个非常重要的原因是支持：

**Incremental GC（增量垃圾回收）。**

传统的一次性可达性分析可能在一帧内遍历大量 UObject，导致游戏卡顿。

增量 GC 可以将可达性分析拆分到多帧执行。

但是这会产生一个问题。

假设：

- 第 1 帧，GC 已经扫描角色 A。
- 第 2 帧，角色 A 新增了对技能对象 B 的强引用。
- 第 3 帧，GC 继续扫描其他对象。

如果 GC 不知道引用发生了变化，就可能漏掉 B。

为了解决这个问题，引入了：

**Write Barrier（写屏障）。**

```cpp
UPROPERTY()
TObjectPtr<USkillData> SkillData;
```

```cpp
SkillData = NewSkillData;
```

在增量可达性分析过程中，`TObjectPtr` 的赋值能够使引擎追踪新增引用，避免新引用的对象被错误回收。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/incremental-garbage-collection-in-unreal-engine?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["GC 已扫描角色 A"] --> B["游戏逻辑修改 A 的引用"]
    B --> C["TObjectPtr 赋值"]
    C --> D["触发 GC 写屏障"]
    D --> E["新对象 B 被标记为可达"]
    E --> F["继续增量 GC"]
```

这也是 UE5 项目推荐逐步将反射中的 UObject 裸指针成员迁移到 `TObjectPtr` 的重要原因。

---

# 十二、TWeakObjectPtr 弱对象指针

**面试频率：★★★★★**

这是动作游戏战斗开发中最常用的指针之一。

## 12.1 核心原理

`TWeakObjectPtr` 用来观察 UObject。

特点：

- 不阻止对象被 GC 回收。
- 可以检测对象是否失效。
- 不需要 `UPROPERTY()` 也能进行弱引用有效性判断。
- 适用于随时可能销毁的对象。
- 不负责重新加载资源。

例如角色锁定敌人。

```cpp
TWeakObjectPtr<AActor> LockTarget;
```

```cpp
void SetLockTarget(AActor* Target)
{
    LockTarget = Target;
}
```

```cpp
void UpdateLockTarget()
{
    // 获取有效对象
    if (AActor* Target = LockTarget.Get())
    {
        FVector Location = Target->GetActorLocation();

        // 更新角色朝向
    }
    else
    {
        // 目标已经失效，取消锁定
        LockTarget.Reset();
    }
}
```

敌人销毁后，弱引用会失效，默认 `Get()` 返回空指针。

---

## 12.2 TWeakObjectPtr 底层如何判断对象被销毁

这是中高级 UE 面试非常喜欢问的问题。

`TWeakObjectPtr` 底层主要依赖 `FWeakObjectPtr`。

主要源码：

```text
Engine/Source/Runtime/CoreUObject/Public/UObject/
    WeakObjectPtr.h
    WeakObjectPtrTemplates.h
    UObjectArray.h
```

其关键数据结构包含：

```cpp
struct FWeakObjectPtr
{
    // UObject 在全局对象数组中的索引
    int32 ObjectIndex;

    // 对象序列号
    int32 ObjectSerialNumber;
};
```

Epic 官方 API 也列出了这两个核心成员。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/FWeakObjectPtr?utm_source=chatgpt.com)

UE 内部维护着全局 UObject 对象数组。

```cpp
GUObjectArray
```

可以将它简化理解为如下结构。

| ObjectIndex | 对象 | SerialNumber | 状态 |
|---:|---|---:|---|
| 100 | Player | 501 | 有效 |
| 101 | Enemy A | 502 | 有效 |
| 102 | Enemy B | 503 | 有效 |
| 103 | Weapon | 504 | 有效 |

假设当前锁定 Enemy A：

```cpp
TWeakObjectPtr<AActor> Target = EnemyA;
```

内部记录：

```cpp
ObjectIndex = 101;

ObjectSerialNumber = 502;
```

当访问弱指针时，会通过索引找到对象槽位，并校验序列号及对象状态。

---

## 12.3 为什么只有 ObjectIndex 不够

假设 Enemy A 已经被销毁，对应的对象槽位被复用。

| ObjectIndex | 对象 | SerialNumber |
|---:|---|---:|
| 100 | Player | 501 |
| 101 | Enemy C | 820 |
| 102 | Enemy B | 503 |

原来的弱指针仍然记录：

```cpp
ObjectIndex = 101;

ObjectSerialNumber = 502;
```

当前槽位的数据：

```cpp
ObjectIndex = 101;

ObjectSerialNumber = 820;
```

虽然索引相同，但序列号不同。

因此可以判断原对象已经失效。

```mermaid
flowchart TD
    A["WeakObjectPtr.Get()"] --> B["根据 ObjectIndex 查询对象槽位"]
    B --> C{"槽位是否存在"}
    C -->|"否"| D["返回 nullptr"]
    C -->|"是"| E{"SerialNumber 是否一致"}
    E -->|"否"| D
    E -->|"是"| F{"对象状态是否有效"}
    F -->|"否"| D
    F -->|"是"| G["返回 UObject 指针"]
```

简化源码逻辑：

```cpp
// 教学伪代码
UObject* GetObject()
{
    FUObjectItem* Item =
        GUObjectArray.IndexToObject(ObjectIndex);

    // 检查槽位
    if (!Item)
    {
        return nullptr;
    }

    // 检查对象是否被替换
    if (Item->SerialNumber != ObjectSerialNumber)
    {
        return nullptr;
    }

    // 检查垃圾回收和对象状态
    if (!IsObjectUsable(Item))
    {
        return nullptr;
    }

    return Item->Object;
}
```

这就是弱对象指针能够解决对象槽位复用问题的核心原理。

---

## 12.4 TWeakPtr 与 TWeakObjectPtr 的区别

| 对比项 | TWeakPtr | TWeakObjectPtr |
|---|---|---|
| 管理对象 | 普通 C++ 对象 | UObject |
| 底层原理 | 引用控制块 | 对象索引和序列号 |
| 是否增加强引用 | 否 | 否 |
| 是否依赖共享控制块 | 是 | 否 |
| 判断有效性 | 强引用是否仍存在 | 对象身份及状态 |
| 常用访问方法 | `Pin()` | `Get()` |
| 典型场景 | 普通任务、数据对象 | Actor、组件、UObject |

较新的 UE5 版本还提供了 `TWeakObjectPtr::Pin()`，可以尝试获得 `TStrongObjectPtr`，具体以项目所用引擎版本为准。

---

# 十三、TSoftObjectPtr 软对象指针

**面试频率：★★★★★**

这个知识点与大型游戏的资源管理密切相关。

## 13.1 为什么需要软引用

假设一个角色拥有 100 个技能。

每个技能包含：

- 动画蒙太奇。
- Niagara 特效。
- 音效。
- 技能图标。
- 武器模型。

如果直接使用硬引用：

```cpp
UPROPERTY(EditAnywhere)
TObjectPtr<UAnimMontage> SkillMontage;

UPROPERTY(EditAnywhere)
TObjectPtr<UNiagaraSystem> SkillEffect;

UPROPERTY(EditAnywhere)
TObjectPtr<UTexture2D> SkillIcon;
```

当这些属性配置了具体资产时，加载配置可能沿着硬依赖关系加载大量资源。

```mermaid
flowchart TD
    A["角色配置"] --> B["技能配置 1"]
    A --> C["技能配置 2"]
    A --> D["技能配置 100"]

    B --> E["动画资源"]
    B --> F["特效资源"]
    C --> G["动画资源"]
    C --> H["特效资源"]
    D --> I["其他资源"]
```

可能带来的问题：

- 游戏启动时间变长。
- 角色切换卡顿。
- 内存占用过高。
- 加载大量当前用不到的技能资源。
- 资源依赖关系复杂。

解决方案之一就是软引用。

---

## 13.2 基本使用

```cpp
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> SkillMontage;

UPROPERTY(EditAnywhere)
TSoftObjectPtr<UNiagaraSystem> SkillEffect;

UPROPERTY(EditAnywhere)
TSoftObjectPtr<UTexture2D> SkillIcon;
```

`TSoftObjectPtr` 可以记录资源路径。

例如：

```text
/Game/Characters/Hero/Animations/AM_Attack.AM_Attack
```

即使资源没有加载到内存，也可以保存这条引用信息。

## 13.3 底层结构

主要源码位置：

```text
Engine/Source/Runtime/CoreUObject/Public/UObject/
    SoftObjectPtr.h
    SoftObjectPath.h
    PersistentObjectPtr.h
```

概念结构：

```cpp
struct FSoftObjectPtr
{
    // 已加载对象的弱引用缓存
    FWeakObjectPtr WeakPtr;

    // 资源路径
    FSoftObjectPath ObjectPath;

    // 其他缓存状态等信息
};
```

核心思想是将资源路径和弱对象缓存结合起来。

```mermaid
flowchart TD
    A["TSoftObjectPtr"] --> B["FSoftObjectPath 资源路径"]
    A --> C["弱对象缓存"]
    B --> D["磁盘资源"]
    C -.-> E["已加载的 UObject"]
    D -->|"请求加载"| E
```

---

## 13.4 常用方法

| 方法 | 作用 |
|---|---|
| `IsNull()` | 是否没有配置有效引用路径 |
| `IsValid()` | 当前是否能解析到有效的已加载对象 |
| `IsPending()` | 存在引用信息，但当前尚未解析为有效对象 |
| `Get()` | 获取已加载对象，不主动加载 |
| `LoadSynchronous()` | 同步加载资源 |
| `ToSoftObjectPath()` | 获取资源路径 |
| `Reset()` | 清除软引用 |

### 三种典型状态

| 状态 | IsNull | IsPending | IsValid |
|---|---|---|---|
| 没有配置资源 | true | false | false |
| 配置了路径但未加载 | false | true | false |
| 已成功加载 | false | false | true |

注意，`IsPending()` 不代表后台一定正在执行异步加载，也不保证资源路径一定能够成功加载。

---

## 13.5 同步加载

```cpp
UAnimMontage* Montage = SkillMontage.LoadSynchronous();

if (IsValid(Montage))
{
    PlayAnimMontage(Montage);
}
```

同步加载可能阻塞当前线程。

如果在战斗过程中首次释放大招时才同步加载动画和特效，就可能发生明显卡顿。

---

## 13.6 异步加载

商业项目通常使用 `UAssetManager` 和 `FStreamableManager`。

```cpp
// 技能配置中的软引用
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> SkillMontage;

// 加载完成后的强引用缓存
UPROPERTY(Transient)
TObjectPtr<UAnimMontage> LoadedMontage;

// 异步加载句柄
TSharedPtr<FStreamableHandle> LoadHandle;
```

```cpp
void UCombatComponent::LoadSkillMontage()
{
    // 检查是否配置资源路径
    if (SkillMontage.IsNull())
    {
        return;
    }

    // 已经加载，直接缓存
    if (UAnimMontage* Montage = SkillMontage.Get())
    {
        LoadedMontage = Montage;
        return;
    }

    FStreamableManager& Streamable =
        UAssetManager::GetStreamableManager();

    // 请求异步加载
    LoadHandle = Streamable.RequestAsyncLoad(
        SkillMontage.ToSoftObjectPath(),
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
    // 加载可能失败，需要判断
    if (UAnimMontage* Montage = SkillMontage.Get())
    {
        // 建立 GC 可追踪的强引用
        LoadedMontage = Montage;
    }

    // 释放当前持有的加载句柄
    LoadHandle.Reset();
}
```

这是单次、配置不变的加载示例。实际项目还需要处理重复请求、取消加载、切换角色和过期回调。

---

## 13.7 软引用加载完成后，资源会不会被 GC 回收

**会有这种可能。**

因为：

```cpp
TSoftObjectPtr<UAnimMontage> SkillMontage;
```

本身不会阻止资源被 GC 回收。

如果希望资源持续驻留内存，常用两种方式。

### 方式一：保留 GC 强引用

```cpp
UPROPERTY()
TObjectPtr<UAnimMontage> LoadedMontage;
```

### 方式二：保留活动的资源加载句柄

```cpp
TSharedPtr<FStreamableHandle> LoadHandle;
```

只要对应的 `FStreamableHandle` 仍然处于 Active（活动）状态，已加载资源就会被保留。普通一次性加载请求的临时资源引用则可能在完成回调结束后释放。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/asynchronous-asset-loading-in-unreal-engine?utm_source=chatgpt.com)

这里非常有意思，同一个资源加载系统使用了两套智能指针体系。

| 类型 | 使用的指针 |
|---|---|
| FStreamableHandle | `TSharedPtr` |
| UAnimMontage | `TObjectPtr` |
| 未加载的动画路径 | `TSoftObjectPtr` |
| 发起加载的角色 | `TWeakObjectPtr` 或 UObject 弱绑定委托 |

这也是实际项目中两套体系协同工作的典型案例。

---

# 十四、TSoftClassPtr 软类指针

**面试频率：★★★★★**

## 14.1 与 TSubclassOf 的区别

```cpp
UPROPERTY(EditAnywhere)
TSubclassOf<AActor> EnemyClass;
```

表示一个受类型约束的 Actor 类硬引用。

```cpp
UPROPERTY(EditAnywhere)
TSoftClassPtr<AActor> EnemyClass;
```

表示一个受类型约束的 Actor 类软引用。

| 对比项 | TSubclassOf | TSoftClassPtr |
|---|---|---|
| 引用内容 | 类 | 类 |
| 依赖类型 | 硬引用 | 软引用 |
| 支持蓝图类 | 是 | 是 |
| 支持按需加载 | 本身不提供 | 是 |
| 常用场景 | 常驻类型 | 大量可选类型 |

## 14.2 实际使用

假设关卡配置了上百种怪物。

```cpp
UPROPERTY(EditAnywhere)
TSoftClassPtr<AEnemyCharacter> EnemyClass;
```

需要生成时：

```cpp
UClass* LoadedClass = EnemyClass.LoadSynchronous();

if (LoadedClass)
{
    GetWorld()->SpawnActor<AEnemyCharacter>(
        LoadedClass,
        SpawnLocation,
        SpawnRotation
    );
}
```

实际大型项目一般会提前异步加载怪物蓝图类，避免刷怪瞬间同步加载。

## 14.3 TObjectPtr、TSoftObjectPtr、TSoftClassPtr 区别

```cpp
// 一个已经存在的角色实例
TObjectPtr<ACharacter> Character;

// 一个动画资产
TSoftObjectPtr<UAnimMontage> Montage;

// 一个可以用来创建角色实例的类
TSoftClassPtr<ACharacter> CharacterClass;
```

需要明确区分：

- Object：对象实例。
- Class：用于创建对象的类型。
- Asset：可以加载的资产对象。

---

# 十五、TStrongObjectPtr 强对象指针

**面试频率：★★★★**

## 15.1 为什么需要 TStrongObjectPtr

假设现在有一个普通 C++ 管理器。

```cpp
class FSkillManager
{
public:

    TObjectPtr<USkillData> SkillData;
};
```

因为它没有自动接入 UObject GC 引用收集，所以不能依赖上述成员保活技能对象。

可以改成：

```cpp
class FSkillManager
{
public:

    TStrongObjectPtr<USkillData> SkillData;
};
```

使用方式：

```cpp
TStrongObjectPtr<USkillData> Data(
    NewObject<USkillData>()
);
```

只要这个强对象指针仍然持有目标，它就能够阻止目标因普通不可达 GC 而被回收。

```cpp
Data.Reset();
```

解除保活后，如果不存在其他强引用路径，目标可以在后续 GC 中被回收。

## 15.2 TObjectPtr 与 TStrongObjectPtr 的区别

| 对比项 | TObjectPtr | TStrongObjectPtr |
|---|---|---|
| 配合 UPROPERTY | 支持 | 不支持 |
| 普通 C++ 类中自动保活 | 否 | 是 |
| 局部变量自动保活 | 不能依赖 | 是 |
| GC 追踪 | 依赖反射或引用上报 | 主动建立保活关系 |
| 使用成本 | 通常较低 | 相对较高 |
| 常见用途 | UObject 成员 | 非 UObject 持有 UObject |

注意，`TStrongObjectPtr` 如果在 UObject 中使用不当，可能形成无法回收的引用关系。

例如一个 UObject 通过 `TStrongObjectPtr` 强行保活自己，就可能导致永久存活。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/object-pointers-in-unreal-engine?utm_source=chatgpt.com)

---

# 十六、FGCObject 如何让普通 C++ 类管理 UObject

**中高级面试重点：★★★★**

如果普通 C++ 管理器需要持有大量 UObject，可以考虑使用 `FGCObject`。

```cpp
#include "UObject/GCObject.h"

class FSkillManager : public FGCObject
{
public:

    TArray<TObjectPtr<USkillData>> SkillList;

    virtual void AddReferencedObjects(
        FReferenceCollector& Collector
    ) override
    {
        // 主动向 GC 上报管理器持有的 UObject
        for (TObjectPtr<USkillData>& Skill : SkillList)
        {
            Collector.AddReferencedObject(Skill);
        }
    }

    virtual FString GetReferencerName() const override
    {
        return TEXT("FSkillManager");
    }
};
```

工作流程：

```mermaid
flowchart TD
    A["UE 执行 GC"] --> B["调用 FGCObject 引用收集"]
    B --> C["AddReferencedObjects"]
    C --> D["上报 SkillList 中的对象"]
    D --> E["GC 标记这些对象为可达"]
```

`FGCObject` 为普通 C++ 类提供参与 GC 引用收集的机制。它的实例还需要保持合适的地址稳定性，不应直接按值存放到可能重新分配内存的 `TArray` 中。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/FGCObject?utm_source=chatgpt.com)

### 实际选型

| 需求 | 推荐方式 |
|---|---|
| UObject 持有 UObject | `UPROPERTY + TObjectPtr` |
| 普通 C++ 类观察 UObject | `TWeakObjectPtr` |
| 普通 C++ 类保活少量 UObject | `TStrongObjectPtr` |
| 普通 C++ 管理器批量管理 UObject | `FGCObject` |
| 延迟加载 UObject 资源 | `TSoftObjectPtr` |

---

# 十七、TSharedPtr 的线程安全原理

**面试频率：★★★★★**

## 17.1 ESPMode

UE 的共享智能指针支持线程安全模式。

```cpp
TSharedPtr<FHitData, ESPMode::ThreadSafe> Data =
    MakeShared<FHitData, ESPMode::ThreadSafe>();
```

显式指定非线程安全模式：

```cpp
TSharedPtr<FHitData, ESPMode::NotThreadSafe> Data =
    MakeShared<FHitData, ESPMode::NotThreadSafe>();
```

涉及跨线程共享所有权时，建议明确指定 `ESPMode::ThreadSafe`，避免依赖不同版本和配置中的默认模式。

## 17.2 引用计数为什么需要原子操作

假设引用计数为 1。

线程 A 和线程 B 同时复制共享指针。

普通的自增操作：

```cpp
Count++;
```

概念上可以拆成：

```cpp
int32 Temp = Count;

Temp = Temp + 1;

Count = Temp;
```

如果两个线程同时读取 1，然后分别写入 2，就会丢失一次计数。

| 操作 | 线程 A | 线程 B | 实际计数 |
|---|---|---|---:|
| 初始 | — | — | 1 |
| 读取 | 1 | 1 | 1 |
| 计算 | 2 | 2 | 1 |
| 写入 | 2 | 2 | 2 |

正确结果应该为 3。

线程安全版本使用原子引用计数，避免这种竞争。

---

## 17.3 ThreadSafe 是否意味着对象本身线程安全

**不意味着。**

```cpp
TSharedPtr<FHitData, ESPMode::ThreadSafe> Data =
    MakeShared<FHitData, ESPMode::ThreadSafe>();
```

假设两个线程分别持有共享指针的副本。

```cpp
// 线程 A
DataA->Damage += 100;

// 线程 B
DataB->Damage += 200;
```

仍然会产生数据竞争。

因为 `ThreadSafe` 主要保护共享所有权的引用计数。

| 操作 | 是否由线程安全引用计数保证 |
|---|---|
| 不同指针副本的引用计数增减 | 是 |
| 不同副本分别 Reset | 是 |
| 同一个指针变量同时读写 | 否 |
| 同一个指针变量同时赋值 | 否 |
| 多线程修改对象成员 | 否 |
| UObject 游戏逻辑跨线程访问 | 否 |

Epic 文档也强调写入和重置同一个智能指针变量需要进行同步。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/smart-pointers-in-unreal-engine?utm_source=chatgpt.com)

对象内部数据仍然需要使用：

- `FCriticalSection`（临界区）
- `FScopeLock`（作用域锁）
- `FRWLock`（读写锁）
- 原子变量
- 线程任务调度
- 不可变数据快照

另外，最后一个共享指针可能在工作线程释放，对象析构函数也可能在该线程执行。因此，析构函数涉及游戏线程资源时，需要额外设计释放流程。

---

# 十八、动作游戏项目中的实际应用

以鸣潮类动作游戏的战斗架构为例，下面是一种可行的设计，不代表具体商业项目的内部实现。

## 18.1 战斗组件

```cpp
UCLASS()
class UCombatComponent : public UActorComponent
{
    GENERATED_BODY()

private:

    // 1. 角色的技能系统组件
    UPROPERTY()
    TObjectPtr<UAbilitySystemComponent> ASC;

    // 2. 当前锁定的敌人
    TWeakObjectPtr<AActor> LockTarget;

    // 3. 当前技能的动画路径
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UAnimMontage> SkillMontage;

    // 4. 已经加载的技能动画
    UPROPERTY(Transient)
    TObjectPtr<UAnimMontage> LoadedMontage;

    // 5. 异步加载任务
    TSharedPtr<FStreamableHandle> LoadHandle;

    // 6. 独占战斗状态机
    TUniquePtr<FCombatStateMachine> StateMachine;

    // 7. 多系统共享的伤害上下文
    TSharedPtr<FDamageContext> DamageContext;

    // 8. 观察其他普通 C++ 战斗任务
    TWeakPtr<FCombatTask> ObservedTask;
};
```

这里的普通 C++ 类型假设已提供相应声明、定义及需要的头文件。

## 18.2 整体架构

```mermaid
flowchart TD
    A["UCombatComponent 战斗组件"]

    A --> B["TObjectPtr"]
    A --> C["TWeakObjectPtr"]
    A --> D["TSoftObjectPtr"]
    A --> E["普通 C++ 智能指针"]

    B --> F["ASC 和已加载动画"]
    C -.-> G["锁定敌人"]
    D -.-> H["技能资源路径"]

    E --> I["TUniquePtr 状态机"]
    E --> J["TSharedPtr 伤害上下文"]
    E --> K["TSharedPtr 加载句柄"]
```

## 18.3 延迟攻击判定

假设角色释放技能，0.5 秒后对敌人造成伤害。

错误写法：

```cpp
AActor* Enemy = GetCurrentEnemy();

FTimerHandle Handle;

GetWorld()->GetTimerManager().SetTimer(
    Handle,
    [Enemy]()
    {
        // 0.5 秒后，Enemy 可能已经被销毁
        Enemy->TakeDamage(
            100.f,
            FDamageEvent(),
            nullptr,
            nullptr
        );
    },
    0.5f,
    false
);
```

正确做法之一：

```cpp
TWeakObjectPtr<AActor> WeakEnemy = GetCurrentEnemy();

TWeakObjectPtr<UCombatComponent> WeakThis(this);

FTimerHandle Handle;

GetWorld()->GetTimerManager().SetTimer(
    Handle,
    [WeakThis, WeakEnemy]()
    {
        UCombatComponent* Self = WeakThis.Get();

        AActor* Enemy = WeakEnemy.Get();

        // 检查攻击方和受击方是否仍然有效
        if (!Self || !Enemy)
        {
            return;
        }

        // 还应检查技能是否被打断、目标是否可受击等
        Self->ApplySkillDamage(Enemy);
    },
    0.5f,
    false
);
```

实际项目一般还会保存定时器句柄，并在技能取消、角色退出等阶段主动清理。

### 一个更深入的问题

如果敌人没有销毁，只是进入了对象池呢？

```cpp
Enemy->SetActorHiddenInGame(true);
```

这时：

```cpp
WeakEnemy.IsValid()
```

仍可能返回 `true`。

如果 0.5 秒内该 Actor 被对象池复用成了另一只怪物，就可能造成错误伤害。

因此商业项目还应该增加：

- SpawnID（生成实例编号）。
- LifeVersion（生命周期版本号）。
- 技能执行实例 ID。
- 死亡状态检查。
- 阵营检查。
- 无敌与受击状态检查。

**对象有效性和战斗逻辑有效性是两个不同的问题。**

---

# 十九、UE5 智能指针性能对比

## 19.1 内存开销

以下为常见 64 位环境下的典型情况，实际以项目引擎版本和 `sizeof` 结果为准。

| 指针类型 | 典型自身大小 | 额外成本 |
|---|---:|---|
| 裸指针 | 8 字节 | 无 |
| TUniquePtr | 8 字节 | 自定义删除器可能增加大小 |
| TSharedPtr | 16 字节 | 引用控制块 |
| TSharedRef | 16 字节 | 引用控制块 |
| TWeakPtr | 16 字节 | 共享控制块 |
| TObjectPtr | 通常 8 字节 | 对象句柄与 GC 相关机制 |
| TWeakObjectPtr | 通常 8 字节 | 对象索引和序列号 |
| TSoftObjectPtr | 取决于版本 | 路径及弱引用缓存 |

可以在项目中实际打印。

```cpp
UE_LOG(LogTemp, Warning, TEXT("RawPtr: %d"),
    static_cast<int32>(sizeof(UObject*)));

UE_LOG(LogTemp, Warning, TEXT("TObjectPtr: %d"),
    static_cast<int32>(sizeof(TObjectPtr<UObject>)));

UE_LOG(LogTemp, Warning, TEXT("TWeakObjectPtr: %d"),
    static_cast<int32>(sizeof(TWeakObjectPtr<UObject>)));

UE_LOG(LogTemp, Warning, TEXT("TSharedPtr: %d"),
    static_cast<int32>(sizeof(TSharedPtr<int32>)));

UE_LOG(LogTemp, Warning, TEXT("TSoftObjectPtr: %d"),
    static_cast<int32>(sizeof(TSoftObjectPtr<UObject>)));
```

## 19.2 高频函数避免不必要的共享指针复制

不推荐：

```cpp
void CalculateDamage(TSharedPtr<FDamageContext> Context)
{
    // 每次按值复制通常需要操作引用计数
}
```

如果函数需要观察智能指针本身：

```cpp
void CalculateDamage(
    const TSharedPtr<FDamageContext>& Context)
{
}
```

如果只需要读取对象内容：

```cpp
void CalculateDamage(const FDamageContext& Context)
{
}
```

调用：

```cpp
if (Context.IsValid())
{
    CalculateDamage(*Context);
}
```

对于每帧执行数万次的战斗计算，可以减少很多不必要的引用计数操作。

## 19.3 避免重复解析弱对象指针

不推荐：

```cpp
if (Target.IsValid())
{
    FVector Pos = Target.Get()->GetActorLocation();

    FRotator Rot = Target.Get()->GetActorRotation();
}
```

推荐：

```cpp
if (AActor* Actor = Target.Get())
{
    FVector Pos = Actor->GetActorLocation();

    FRotator Rot = Actor->GetActorRotation();
}
```

在游戏线程的一段同步逻辑内，保存一次解析结果，可以减少重复的对象索引和有效性检查。

如果中途调用可能销毁对象的外部逻辑，则仍需要重新验证。

---

# 二十、UE5 智能指针高频面试题及答案

## 1. UE5 有哪些智能指针？

★★★★★

分为两套体系。

普通 C++ 对象：

- `TUniquePtr`
- `TSharedPtr`
- `TSharedRef`
- `TWeakPtr`

UObject 对象：

- `TObjectPtr`
- `TWeakObjectPtr`
- `TSoftObjectPtr`
- `TSoftClassPtr`
- `TStrongObjectPtr`

前者主要依赖 RAII 与引用计数，后者主要配合 UObject GC、对象身份系统与资源加载系统。

---

## 2. TSharedPtr 的底层实现是什么？

★★★★★

采用非侵入式引用计数。

智能指针内部保存对象地址和引用控制块相关信息，控制块维护强引用计数、弱引用计数以及对象销毁逻辑。

强引用归零时销毁实际对象，控制块在不再被需要时释放。

---

## 3. TSharedPtr 为什么会产生循环引用？

★★★★★

因为两个对象互相持有强引用，外部引用释放后，双方的引用计数仍然大于零。

可以将其中一方改成 `TWeakPtr`，打破强引用环。

---

## 4. UObject 之间互相强引用会产生内存泄漏吗？

★★★★★

普通的 GC 可追踪强引用环，本身不会必然导致泄漏。

例如：

```cpp
// 对象 A
UPROPERTY()
TObjectPtr<UB> B;

// 对象 B
UPROPERTY()
TObjectPtr<UA> A;
```

只要整个引用环无法从 GC Root 到达，并且没有其他保活机制，就能够被 GC 回收。

| 场景 | 是否能够回收 |
|---|---|
| TSharedPtr 互相强引用，无外部引用 | 不能自动回收 |
| UObject 通过普通反射属性互相引用，无根路径 | 可以 |
| UObject 引用环仍被 GameInstance 持有 | 不能 |
| UObject 通过 TStrongObjectPtr 自我保活 | 可能无法回收 |

这是引用计数和可达性分析的核心区别。

---

## 5. TObjectPtr 和 TSharedPtr 有什么区别？

★★★★★

| TObjectPtr | TSharedPtr |
|---|---|
| 管理 UObject 引用 | 管理普通 C++ 对象 |
| 依赖 GC 引用追踪 | 依赖引用计数 |
| 可以配合 UPROPERTY | 不属于反射属性智能指针 |
| 不负责直接 delete | 最后一个所有者释放时销毁对象 |
| 支持增量 GC 写屏障 | 支持线程安全引用计数 |

---

## 6. TObjectPtr 不加 UPROPERTY 能防止 GC 吗？

★★★★★

通常不能依赖它防止 GC。

需要通过以下方式之一建立 GC 能追踪的保活关系：

- `UPROPERTY()`。
- `AddReferencedObjects()`。
- `FGCObject`。
- `TStrongObjectPtr`。
- 其他引擎提供的有效根引用机制。

---

## 7. TWeakObjectPtr 如何判断对象是否有效？

★★★★★

通过记录 UObject 在全局对象数组中的索引和序列号。

访问时查询对象槽位，检查序列号是否一致，并验证当前对象状态，从而避免访问已经销毁或被其他对象复用的槽位。

---

## 8. TSoftObjectPtr 和 TWeakObjectPtr 有什么区别？

★★★★★

| 对比项 | TSoftObjectPtr | TWeakObjectPtr |
|---|---|---|
| 引用依据 | 资源路径与缓存 | 对象身份 |
| 是否保活 | 否 | 否 |
| 支持按需加载 | 是 | 否 |
| 对象重新加载后能否重新解析 | 路径有效时可以 | 不能自动指向新实例 |
| 典型用途 | 动画、模型、特效 | 角色、敌人、组件 |

---

## 9. 强引用 Actor 后，Actor 还能被 Destroy 吗？

★★★★★

可以。

```cpp
UPROPERTY()
TObjectPtr<AActor> Target;
```

即使存在这个强引用：

```cpp
Target->Destroy();
```

Actor 仍然可以进入正常的销毁流程。

Actor 显式销毁、退出游戏逻辑和最终内存回收是不同的生命周期阶段。反射系统能够识别的引用会在相应流程中被清理，但不能假设 `Destroy()` 调用瞬间所有字段都已经置空。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-object-handling-in-unreal-engine?utm_source=chatgpt.com)

因此访问 Actor 时，经常需要：

```cpp
if (IsValid(Target.Get()))
{
    Target->GetActorLocation();
}
```

不过，不能依赖 `IsValid()` 安全检查任意已经悬空的裸指针。

---

## 10. 智能指针能完全避免内存泄漏吗？

★★★★★

不能。

常见泄漏原因包括：

- `TSharedPtr` 循环引用。
- Lambda 强引用自身。
- 全局管理器长期持有对象。
- 资源加载句柄未释放。
- `TStrongObjectPtr` 长期保活对象。
- `AddToRoot()` 后忘记 `RemoveFromRoot()`。
- `TUniquePtr::Release()` 后无人接管资源。
- 长生命周期缓存未清理。

---

## 11. 为什么 TSharedPtr 不能直接使用已有共享对象的 Get() 再创建？

★★★★★

```cpp
TSharedPtr<FHitData> A = MakeShared<FHitData>();

TSharedPtr<FHitData> B = MakeShareable(A.Get());
```

这样会产生两个独立控制块，分别管理同一个对象，从而导致错误释放。

正确写法：

```cpp
TSharedPtr<FHitData> B = A;
```

需要在对象内部获取共享引用时，使用 `TSharedFromThis`。

---

## 12. 多线程使用 TSharedPtr 是否安全？

★★★★★

应使用明确的 `ESPMode::ThreadSafe` 模式来保证跨线程共享所有权时的引用计数安全。

但它无法保证对象内部成员的数据安全，也无法保证同一个智能指针变量被多个线程同时读写时的安全。

---

## 13. 资源异步加载完成后如何避免被 GC？

★★★★★

常用方法：

- 保存到可达对象的 `UPROPERTY + TObjectPtr` 成员中。
- 保持对应的 `FStreamableHandle` 处于活动状态。
- 使用 AssetManager 管理主资产生命周期。
- 特定情况下使用 `TStrongObjectPtr`。

单独保存 `TSoftObjectPtr` 无法保证资源驻留内存。

---

## 14. 为什么函数参数经常使用 UObject 裸指针？

★★★★

例如：

```cpp
void ApplyDamage(AActor* Target);
```

因为函数通常只在当前同步调用期间借用对象，不负责管理它的生命周期。

如果需要跨帧保存目标，就应该根据需求改用：

```cpp
TWeakObjectPtr<AActor>
```

或者：

```cpp
UPROPERTY()
TObjectPtr<AActor>
```

---

## 15. TUniquePtr 和 TSharedPtr 应该怎么选择？

★★★★★

优先判断是否需要共享所有权。

- 只有一个明确所有者，使用 `TUniquePtr`。
- 多个模块共同决定对象生命周期，使用 `TSharedPtr`。
- 只需要观察共享对象，使用 `TWeakPtr`。
- 共享对象必须始终非空，使用 `TSharedRef`。
- 只需要短时间访问对象，使用裸指针或引用。
- 对象可以直接作为成员存在时，优先考虑值语义。

---

# 二十一、最终选型总结

实际开发中，可以按照下面的流程选择智能指针。

```mermaid
flowchart TD
    A["需要管理一个对象"] --> B{"是否继承 UObject"}

    B -->|"否"| C{"是否需要动态所有权"}
    C -->|"否"| D["值成员、引用或裸指针"]
    C -->|"是"| E{"所有权类型"}
    E -->|"独占"| F["TUniquePtr"]
    E -->|"共享可空"| G["TSharedPtr"]
    E -->|"共享非空"| H["TSharedRef"]
    E -->|"只观察"| I["TWeakPtr"]

    B -->|"是"| J{"使用需求"}
    J -->|"普通强属性"| K["UPROPERTY + TObjectPtr"]
    J -->|"观察对象"| L["TWeakObjectPtr"]
    J -->|"按需加载资源"| M["TSoftObjectPtr"]
    J -->|"按需加载类"| N["TSoftClassPtr"]
    J -->|"非 UObject 保活"| O["TStrongObjectPtr 或 FGCObject"]
```

## 动作游戏开发速查表

| 实际开发场景 | 推荐使用 |
|---|---|
| 角色武器组件 | `TObjectPtr` |
| GAS 的 ASC 组件 | `TObjectPtr` |
| 当前锁定敌人 | `TWeakObjectPtr` |
| Boss AI 仇恨目标 | `TWeakObjectPtr` |
| 延迟伤害目标 | `TWeakObjectPtr` |
| 技能动画配置 | `TSoftObjectPtr` |
| 技能特效配置 | `TSoftObjectPtr` |
| 怪物蓝图类型配置 | `TSoftClassPtr` |
| 已加载技能资源缓存 | `TObjectPtr` |
| 异步资源加载句柄 | `TSharedPtr` |
| 独占战斗状态机 | `TUniquePtr` |
| 普通 C++ 共享伤害数据 | `TSharedPtr` |
| 普通 C++ 异步任务观察者 | `TWeakPtr` |
| Slate 控件 | `TSharedRef`、`TSharedPtr` |
| 普通 C++ 类保活 UObject | `TStrongObjectPtr` |
| 函数临时访问 Actor | `AActor*` |

**最后重点记住以下五句话：**

1. **TUniquePtr 管独占，TSharedPtr 管共享，TWeakPtr 管观察。**
2. **普通 C++ 对象使用 RAII 和引用计数，UObject 由引擎 GC 管理。**
3. **TObjectPtr 配合 UPROPERTY 建立 GC 可以追踪的强引用。**
4. **TWeakObjectPtr 记录对象身份，TSoftObjectPtr 记录资源路径。**
5. **指针有效、对象存活、游戏逻辑有效，是三个需要分别判断的问题。**
