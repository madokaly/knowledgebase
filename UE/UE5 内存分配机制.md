# UE5 内存分配机制详解

UE5 的内存分配机制是中高级 UE 游戏客户端开发的高频面试知识点，涉及 C++ 底层、内存池、内存对齐、多线程、虚拟内存、UObject、GC 和性能优化等多个方面。

尤其是在《鸣潮》这类大型开放世界动作游戏中，大量角色、技能、特效、碰撞检测、动画计算都会产生内存分配需求。如果管理不合理，很容易出现帧率波动、内存碎片、GC 卡顿甚至 OOM（内存不足导致的崩溃）。

下面以 **UE5.6 附近的经典 Binned2 实现为主要源码分析对象，同时讲解 Binned3**。不同 UE5 版本、目标平台、编辑器和打包配置可能使用不同的分配器，具体参数需要结合对应版本源码确认。

---

# 一、UE5 内存分配整体架构

首先从整体架构理解 UE 是如何管理内存的。

```mermaid
flowchart TD
    A["普通 C++ 对象<br>new / delete"]
    B["UE 容器<br>TArray / TMap / TSet"]
    C["UObject 对象<br>NewObject / SpawnActor"]
    D["手动内存管理<br>FMemory::Malloc"]

    B --> E["容器分配器<br>Allocator"]
    C --> F["FUObjectAllocator<br>UObject 内存分配器"]

    A --> G["FMemory<br>统一内存操作接口"]
    E --> G
    F -->|"普通动态分配"| G
    D --> G

    G --> H["GMalloc<br>全局内存分配器"]
    H --> I["FMalloc<br>内存分配抽象接口"]

    I --> J["Binned2<br>分桶内存分配"]
    I --> K["Binned3<br>虚拟地址分区"]
    I --> L["Mimalloc<br>通用高性能分配器"]
    I --> M["Ansi / Stomp<br>系统分配或调试"]

    J --> N["平台内存管理层"]
    K --> N
    L --> N
    M --> N

    N --> O["操作系统<br>虚拟内存与物理内存"]

    style G fill:#2473a6,color:#fff
    style H fill:#2473a6,color:#fff
    style J fill:#16866c,color:#fff
    style K fill:#16866c,color:#fff
```

这里展示的是主要 CPU 动态内存分配路径。第三方库、GPU 显存、部分特殊内存池可能拥有独立的分配机制。

## 1.1 核心类及其作用

| 类或结构 | 中文含义 | 主要作用 | 重要程度 |
|---|---|---|---|
| `FMemory` | 统一内存操作接口 | 分配、释放、复制、清零 | ★★★★★ |
| `GMalloc` | 全局内存分配器 | 保存当前使用的分配器 | ★★★★★ |
| `FMalloc` | 内存分配器基类 | 定义统一分配接口 | ★★★★★ |
| `FMallocBinned2` | 第二代分桶分配器 | 内存池、分桶、线程缓存 | ★★★★★ |
| `FMallocBinned3` | 第三代分桶分配器 | 利用虚拟地址空间优化分配 | ★★★★★ |
| `FMallocMimalloc` | Mimalloc 分配器 | 通用高性能内存分配 | ★★★ |
| `FPlatformMemory` | 平台内存管理 | 封装操作系统内存接口 | ★★★★ |
| `FUObjectAllocator` | UObject 内存分配器 | 管理 UObject 原始内存 | ★★★★★ |
| `FMemStack` | 线性内存栈 | 高频临时内存分配 | ★★★★ |
| `TInlineAllocator` | 内联分配器 | 减少小型容器的堆分配 | ★★★★★ |
| `LLM` | 底层内存追踪器 | 统计各模块的内存使用 | ★★★★ |

学习时重点掌握以下五个问题。

- UE 如何接管普通 C++ 的 `new` 和 `delete`？
- UE 如何实现小块内存的快速分配？
- 多线程环境下如何减少内存分配的锁竞争？
- UObject 内存分配与 GC 有什么关系？
- 为什么调用 `Free` 后进程内存不一定下降？

---

# 二、为什么 UE 要自己实现内存分配器？

## 2.1 普通 C++ 内存分配

例如：

```cpp
struct FDamageInfo
{
    float Damage;        // 伤害值
    float CriticalRate;  // 暴击率
    int32 SkillID;       // 技能ID
};

void Test()
{
    FDamageInfo* Info = new FDamageInfo();

    Info->Damage = 100.0f;

    delete Info;
}
```

普通 C++ 的 `new` 表达式主要完成两个操作。

1. 调用 `operator new` 申请原始内存。
2. 在申请到的内存上执行构造函数。

`delete` 则执行相反的操作。

1. 调用对象的析构函数。
2. 调用 `operator delete` 归还内存。

一般情况下，底层由 C++ 运行库对应的堆分配器处理。

现代运行库本身也有内存池和缓存机制，但游戏引擎对分配行为、跨平台一致性、性能追踪以及调试能力有更多定制需求。

## 2.2 游戏中的内存分配特点

假设一个动作游戏战斗场景中存在：

| 对象 | 数量 | 特点 |
|---|---:|---|
| 怪物 | 1,000 | 生命周期较长 |
| 技能实例 | 500 | 频繁创建和释放 |
| 伤害计算数据 | 5,000 | 生命周期很短 |
| 碰撞检测结果 | 10,000 | 每帧大量产生 |
| 特效实例 | 2,000 | 短时间集中产生 |
| 动画临时数据 | 大量 | 多线程、高频分配 |

如果每帧动态分配 10,000 次内存，在 60 FPS 下就是：

\[
10000\times60=600000
\]

每秒 60 万次内存分配，还没有计算对应的释放操作。

可能产生以下问题。

- 内存分配和释放的 CPU 开销。
- 多线程访问共享堆产生的锁竞争。
- 内存碎片。
- CPU Cache（高速缓存）命中率下降。
- 大量分配集中在某一帧造成卡顿。
- 难以追踪不同业务模块的内存消耗。

UE 因此建立了统一的内存管理接口，并允许底层使用针对不同场景优化的分配器。

---

# 三、FMemory 内存操作接口

## 3.1 FMemory 是什么？

`FMemory` 是 UE 提供的统一内存操作接口。

源码重点查看：

```text
Engine/Source/Runtime/Core/Public/HAL/UnrealMemory.h
Engine/Source/Runtime/Core/Private/HAL/UnrealMemory.cpp
```

常用方法如下。

| 方法 | 中文作用 | 类似标准 C 接口 |
|---|---|---|
| `FMemory::Malloc` | 申请内存 | malloc |
| `FMemory::MallocZeroed` | 申请并清零 | calloc 的部分用途 |
| `FMemory::Realloc` | 重新调整内存大小 | realloc |
| `FMemory::Free` | 释放内存 | free |
| `FMemory::Memcpy` | 内存复制 | memcpy |
| `FMemory::Memmove` | 支持区域重叠的内存移动 | memmove |
| `FMemory::Memzero` | 内存清零 | memset(...,0,...) |
| `FMemory::Memset` | 按字节设置内存 | memset |
| `FMemory::Memcmp` | 内存比较 | memcmp |
| `FMemory::GetAllocSize` | 查询分配器报告的内存大小 | — |
| `FMemory::QuantizeSize` | 查询分配器建议的规格大小 | — |
| `FMemory::Trim` | 尝试归还缓存内存 | — |

这些操作可以在 UE 的 `FMemory` API 中找到。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FMemory?application_version=5.8\&utm_source=chatgpt.com)

## 3.2 Malloc 和 Free

```cpp
// 申请100字节原始内存
void* Memory = FMemory::Malloc(100);

// 清零这100字节
FMemory::Memzero(Memory, 100);

// 使用内存
uint8* Data = static_cast<uint8*>(Memory);

Data[0] = 10;
Data[1] = 20;

// 释放内存
FMemory::Free(Memory);

// 避免留下悬空指针
Memory = nullptr;
Data = nullptr;
```

需要注意：

**`FMemory::Malloc` 只负责申请原始内存，不会自动调用构造函数。**

同样，`FMemory::Free` 也不会主动调用普通 C++ 对象的析构函数。

---

## 3.3 Malloc 和 new 的区别

假设有以下类。

```cpp
class FSkillData
{
public:

    FString SkillName;

    FSkillData()
    {
        UE_LOG(LogTemp, Warning, TEXT("构造函数执行"));
    }

    ~FSkillData()
    {
        UE_LOG(LogTemp, Warning, TEXT("析构函数执行"));
    }
};
```

### 方式一：使用 new

```cpp
FSkillData* Skill = new FSkillData();

// 自动执行构造函数

delete Skill;

// 自动执行析构函数并释放内存
```

### 方式二：使用 FMemory

```cpp
// 第一步：申请原始内存
void* Memory = FMemory::Malloc(
    sizeof(FSkillData),
    alignof(FSkillData)
);

// 第二步：定位 new，在已有内存上构造对象
FSkillData* Skill = new (Memory) FSkillData();

// 使用对象
Skill->SkillName = TEXT("重击");

// 第三步：手动执行析构函数
Skill->~FSkillData();

// 第四步：释放原始内存
FMemory::Free(Memory);
```

这里使用了 **Placement New（定位 new）**。

它允许在已经申请好的内存上构造对象，不需要再次申请对象本身的存储空间。

这是理解 UE 内存池、容器和 UObject 分配的重要基础。

| 操作 | new/delete | Malloc/Free |
|---|---|---|
| 申请原始内存 | 支持 | 支持 |
| 自动调用构造函数 | 是 | 否 |
| 自动调用析构函数 | 是 | 否 |
| 手动控制存储位置 | 可通过定位 new 实现 | 支持 |
| 适合普通业务对象 | 是 | 通常不推荐直接使用 |
| 适合底层内存管理 | 可以 | 非常适合 |

普通业务中的非 UObject 独占对象，通常优先考虑 `TUniquePtr` 和 `MakeUnique`。

---

# 四、UE 如何接管 C++ 的 new 和 delete？

这是一个非常经典的面试问题。

假设在 UE 项目中执行：

```cpp
FSkillData* Skill = new FSkillData();
```

这部分内存会不会经过 UE 自己的分配器？

**在正常使用 UE 模块构建机制的代码中，通常会。**

UE 通过替换全局 `operator new` 和 `operator delete`，将普通 C++ 的动态内存分配接入自己的内存管理体系。

源码重点搜索：

```cpp
REPLACEMENT_OPERATOR_NEW_AND_DELETE
```

以及：

```cpp
PER_MODULE_BOILERPLATE
```

在非整体链接构建中，UE 的构建工具还会参与生成模块对应的内存操作符代码。[Raw Source Code](https://www.rawsourcecode.io/posts/illustrated-overview-mb2-allocator-part-2?utm_source=chatgpt.com)

## 4.1 底层简化实现

下面是原理等价的伪代码，省略了数组版本、对齐版本、异常处理和不同构建配置。

```cpp
// 重载全局 new
void* operator new(size_t Size)
{
    // 转交给UE内存管理体系
    return FMemory::Malloc(Size);
}

// 重载全局 delete
void operator delete(void* Ptr) noexcept
{
    FMemory::Free(Ptr);
}
```

因此执行：

```cpp
FSkillData* Skill = new FSkillData();
```

大致经过：

```mermaid
flowchart TD
    A["new FSkillData()"]
    B["operator new(sizeof(FSkillData))"]
    C["FMemory::Malloc"]
    D["当前全局分配器"]
    E["取得原始内存"]
    F["执行 FSkillData 构造函数"]
    G["返回对象指针"]

    A --> B --> C --> D --> E --> F --> G

    style C fill:#2473a6,color:#fff
    style F fill:#16866c,color:#fff
```

## 4.2 为什么需要统一接管 new 和 delete？

主要有以下几个原因。

- 统一内存分配策略。
- 支持内存统计和调用栈追踪。
- 支持内存越界、释放后访问等问题的调试。
- 减少不同模块间的内存管理差异。
- 根据目标平台选择合适的分配器。

### 特别注意第三方库

第三方 DLL 或静态库可能使用自己的 CRT（C 运行库）或专用内存分配器。

```cpp
// 第三方SDK内部申请内存
void* Data = ThirdPartySDK_Alloc(1024);

// 错误：分配器可能不匹配
FMemory::Free(Data);
```

应该使用对应 SDK 提供的释放接口。

```cpp
ThirdPartySDK_Free(Data);
```

**谁申请，谁提供匹配的释放方式。**

跨 DLL、跨模块开发时尤其要注意这个问题。

---

# 五、GMalloc 和 FMalloc 底层原理

## 5.1 FMalloc 是什么？

`FMalloc` 是 UE 内存分配器的抽象基类。

源码位置：

```text
Engine/Source/Runtime/Core/Public/HAL/MemoryBase.h
```

简化后的核心结构如下。

```cpp
class FMalloc
{
public:

    // 申请内存
    virtual void* Malloc(
        SIZE_T Size,
        uint32 Alignment = DEFAULT_ALIGNMENT
    ) = 0;

    // 重新调整内存大小
    virtual void* Realloc(
        void* Ptr,
        SIZE_T NewSize,
        uint32 Alignment = DEFAULT_ALIGNMENT
    ) = 0;

    // 释放内存
    virtual void Free(void* Ptr) = 0;

    // 查询分配大小
    virtual bool GetAllocationSize(
        void* Ptr,
        SIZE_T& OutSize
    ) = 0;

    // 获取分配器名称
    virtual const TCHAR* GetDescriptiveName() = 0;
};
```

以上为教学简化版本，实际基类还包含统计、调试、线程缓存和其他接口。

你可以将其理解为一套策略模式。

```mermaid
classDiagram
    class FMalloc {
        +Malloc()
        +Free()
        +Realloc()
        +GetAllocationSize()
        +Trim()
    }

    FMalloc <|-- FMallocBinned2
    FMalloc <|-- FMallocBinned3
    FMalloc <|-- FMallocMimalloc
    FMalloc <|-- FMallocAnsi
    FMalloc <|-- FMallocStomp
```

图中省略了 Binned 分配器之间的公共中间基类。

## 5.2 GMalloc 是什么？

`GMalloc` 表示当前引擎使用的全局内存分配器。

概念上可以理解为：

```cpp
FMalloc* GMalloc;
```

假设当前使用 Binned2 分配器，那么逻辑上相当于：

```cpp
GMalloc = new FMallocBinned2();
```

随后普通内存分配逻辑可以简化为：

```cpp
void* FMemory::Malloc(
    SIZE_T Size,
    uint32 Alignment)
{
    // 转交给当前分配器
    return GMalloc->Malloc(Size, Alignment);
}
```

实际源码还可能包含内联快速路径、初始化、LLM 内存追踪、代理分配器等处理，不能认为所有分配都严格执行一次虚函数调用。

Epic 的 API 也建议业务代码优先使用 `FMemory` 接口，因为它还负责额外的内存追踪等工作。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/UE__Private__ERefCountIsQueryabl-?utm_source=chatgpt.com)

---

## 5.3 GMalloc 在什么时候初始化？

引擎启动阶段或者首次需要分配内存时，会初始化全局分配器。

重点关注以下调用关系。

```mermaid
flowchart TD
    A["引擎启动或首次分配"]
    B["FMemory::GCreateMalloc"]
    C["FPlatformMemory::BaseAllocator"]
    D{"平台与构建配置"}
    E["Binned2"]
    F["Binned3"]
    G["Mimalloc"]
    H["其他分配器"]
    I["按需添加调试、统计代理"]
    J["设置 GMalloc"]

    A --> B --> C --> D
    D --> E
    D --> F
    D --> G
    D --> H
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J
```

例如 Windows 平台重点查看：

```text
Engine/Source/Runtime/Core/Private/Windows/
WindowsPlatformMemory.cpp
```

核心方法：

```cpp
FWindowsPlatformMemory::BaseAllocator()
```

部分 UE5 配置中，编辑器默认使用 Mimalloc，游戏使用 Binned2。其他版本、平台以及编译选项可能不同，不能直接认定 UE5 一定使用 Binned2 或 Binned3。[Epic Developer Community Forums](https://forums.unrealengine.com/t/why-stat-llmfull-not-work-when-use-ansimalloc-or-other-malloc/2599314?utm_source=chatgpt.com)

### 如何查看当前项目使用的分配器？

可以在引擎初始化完成后打印：

```cpp
#include "CoreMinimal.h"
#include "HAL/MemoryBase.h"

if (GMalloc)
{
    UE_LOG(
        LogTemp,
        Warning,
        TEXT("当前内存分配器: %s"),
        GMalloc->GetDescriptiveName()
    );
}
```

如果启用了某些代理分配器，显示的可能是代理或其转发的名称。

### 一个底层面试追问

**既然 new 会调用 GMalloc，那么创建 GMalloc 自己时不会无限递归吗？**

UE 提供了 `FUseSystemMallocForNew`。

`FMalloc` 自身使用这类机制，使分配器对象可以通过系统分配路径创建，避免初始化过程再次依赖尚未完成初始化的全局分配器。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FUseSystemMallocForNew?utm_source=chatgpt.com)

---

# 六、理解内存对齐与内存碎片

在深入 Binned2 之前，需要掌握两个非常重要的概念。

## 6.1 内存对齐（Memory Alignment）

要求某个变量或者内存块的起始地址满足特定的倍数关系。

例如 16 字节对齐：

```cpp
void* Ptr = FMemory::Malloc(100, 16);
```

返回的地址应该满足：

```cpp
reinterpret_cast<UPTRINT>(Ptr) % 16 == 0
```

| 内存地址 | 是否满足16字节对齐 |
|---|---|
| `0x1000` | 是 |
| `0x1004` | 否 |
| `0x1008` | 否 |
| `0x1010` | 是 |
| `0x1020` | 是 |

内存对齐主要用于满足 CPU 和特定指令的访问要求，也有助于避免部分跨边界访问带来的额外开销。

### 结构体内存对齐

```cpp
struct FData
{
    uint8 A;   // 1字节
    int32 B;   // 4字节
    uint8 C;   // 1字节
};
```

在常见的 4 字节自然对齐规则下，其内存布局为：

| 偏移地址 | 内容 | 大小 |
|---|---|---:|
| 0 | A | 1 B |
| 1～3 | Padding（填充） | 3 B |
| 4～7 | B | 4 B |
| 8 | C | 1 B |
| 9～11 | Padding（填充） | 3 B |

最终：

```cpp
sizeof(FData) == 12
```

调整成员顺序：

```cpp
struct FOptimizedData
{
    int32 B;   // 4字节
    uint8 A;   // 1字节
    uint8 C;   // 1字节
};
```

此时常见结果为：

```cpp
sizeof(FOptimizedData) == 8
```

如果使用连续数组保存 100 万个这样的数据，就可以减少约 3.81 MiB 内存。

但如果每个对象独立进行堆分配，而 8 字节和 12 字节请求恰好都进入 16 字节规格的内存池，那么实际分配器占用可能没有变化。

这就是结构体对齐和分配器规格之间的区别。

---

## 6.2 内部碎片（Internal Fragmentation）

假设内存分配器只支持以下几种内存规格。

- 16 B
- 32 B
- 48 B
- 64 B

当用户申请 33 字节时，分配器会选择能容纳它的 48 字节规格。

| 请求大小 | 分配规格 | 内部浪费 |
|---:|---:|---:|
| 10 B | 16 B | 6 B |
| 17 B | 32 B | 15 B |
| 30 B | 32 B | 2 B |
| 33 B | 48 B | 15 B |
| 60 B | 64 B | 4 B |

例如申请 33 字节：

\[
内部碎片率=\frac{48-33}{48}=31.25\%
\]

已经分配出去的内存块内部存在未使用的空间，这就是内部碎片。

## 6.3 外部碎片（External Fragmentation）

假设内存中存在三个不连续的空闲区域。

| 区域 | 大小 | 状态 |
|---|---:|---|
| A | 32 KB | 空闲 |
| B | 64 KB | 使用中 |
| C | 32 KB | 空闲 |
| D | 64 KB | 使用中 |
| E | 32 KB | 空闲 |

总空闲内存为：

\[
32+32+32=96KB
\]

如果现在需要一块连续的 64 KB 内存，在这个管理区域中就无法直接满足。

这就是典型的外部碎片问题。

分桶内存池可以显著减少同一规格内存块之间的外部碎片，但依然可能出现不同规格的池之间无法互相利用空间，以及页面被少量存活对象占用的问题。

---

# 七、FMallocBinned2 底层原理（重点）

这是 UE 内存分配机制中最值得深入掌握的部分。

## 7.1 什么是 Binned2？

Binned 的意思是分桶、分类存放。

Binned2 的核心思想是：

**提前建立多个不同大小的内存池，根据申请的内存大小选择合适的内存池，从中取出一个固定大小的内存块。**

源码位置：

```text
Engine/Source/Runtime/Core/Public/HAL/MallocBinned2.h

Engine/Source/Runtime/Core/Private/HAL/MallocBinned2.cpp

Engine/Source/Runtime/Core/Public/HAL/MallocBinnedCommon.h
```

核心技术包括：

- Size Class（内存尺寸分类）
- Memory Pool（内存池）
- Free List（空闲链表）
- TLS（线程本地存储）
- Global Recycler（全局回收缓存）
- Cached OS Page Allocator（操作系统页面缓存）

---

## 7.2 Binned2 分桶机制

假设存在如下内存池。

```mermaid
flowchart TD
    A["FMemory::Malloc(Size)"]
    B["根据大小和对齐要求查表"]

    A --> B

    B --> C["16 B 内存池"]
    B --> D["32 B 内存池"]
    B --> E["48 B 内存池"]
    B --> F["64 B 内存池"]
    B --> G["其他规格内存池"]

    C --> C1["多个16 B空闲块"]
    D --> D1["多个32 B空闲块"]
    E --> E1["多个48 B空闲块"]
    F --> F1["多个64 B空闲块"]

    style E fill:#16866c,color:#fff
    style E1 fill:#16866c,color:#fff
```

执行：

```cpp
void* Ptr = FMemory::Malloc(40);
```

在上述规格、默认对齐要求下，分配器将选择 48 字节内存池。

对应关系为：

| 申请大小 | 对应内存池 |
|---:|---:|
| 1～16 B | 16 B |
| 17～32 B | 32 B |
| 33～48 B | 48 B |
| 49～64 B | 64 B |
| 65～80 B | 80 B |
| 81～96 B | 96 B |

实际 Binned2 还有大量更大的非等间隔规格，并且会考虑对齐要求。

源码中重点关注以下字段：

```cpp
SmallBinSizesInternal
MemSizeToPoolIndex
SmallPoolTables
```

其中 `MemSizeToPoolIndex` 用于从申请大小快速映射到对应内存池索引。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/FMallocBinned2?utm_source=chatgpt.com)

### 为什么使用查表？

假设每次分配内存都这样处理：

```cpp
// 低效的教学示例
for (int32 Index = 0; Index < PoolCount; ++Index)
{
    if (PoolSizes[Index] >= Size)
    {
        return Index;
    }
}
```

每次都要遍历查找合适的内存池。

Binned2 可以提前建立映射表。

```cpp
// 原理伪代码，省略实际索引压缩和对齐处理

uint32 PoolIndex = SizeToPoolIndex[Size];

FPoolTable& Pool = SmallPoolTables[PoolIndex];
```

通过数组查表直接得到目标规格，查找时间复杂度为：

\[
O(1)
\]

这里的 O(1) 指规格映射等快速操作，发生缓存未命中、申请新页面或等待锁时，实际分配耗时仍然会变化。

---

## 7.3 内存池如何向操作系统申请内存？

假设持续申请大量 32 字节的内存。

分配器可以一次性申请一块较大的内存区域，再将其切分成大量相同大小的小块。

经典 Binned2 的小块内存池采用 64 KiB 对齐的管理页。

```mermaid
flowchart TD
    A["操作系统内存"]
    B["64 KiB 内存管理页<br>65536 字节"]
    C["PoolHeader<br>页面管理信息"]
    D["32 B 内存块"]
    E["32 B 内存块"]
    F["32 B 内存块"]
    G["其余32 B内存块"]

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G

    style C fill:#b97722,color:#fff
    style B fill:#2473a6,color:#fff
```

理论上：

\[
65536\div32=2048
\]

如果页头需要占用第一个 32 字节规格的位置，那么实际可以分配给业务的内存块为 2047 个。

以这种布局举例：

| 内存块规格 | 理论可切分数量 | 考虑页头后可用数量 |
|---:|---:|---:|
| 16 B | 4096 | 4095 |
| 32 B | 2048 | 2047 |
| 48 B | 1365 | 1365 |
| 64 B | 1024 | 1023 |
| 128 B | 512 | 511 |

48 字节规格切分后剩余 16 字节，可以用于存放该实现中的页头。

这种管理页与操作系统的基础内存页是两个不同层次的概念。例如 Windows 平台常见的基础页大小为 4 KiB，而 Binned2 可以以 64 KiB 为一个池管理单元。[Raw Source Code](https://www.rawsourcecode.io/posts/illustrated-overview-mb2-allocator-part-1?utm_source=chatgpt.com)

### 这样做的好处

假设申请 2,000 个 32 字节对象。

在已有合适管理页的情况下，大部分操作只需要在分配器内部取得空闲块，无需逐个向操作系统申请内存。

---

# 八、Binned2 的核心数据结构

这一部分是面试中区分是否真正了解底层实现的关键。

## 8.1 核心结构关系

```mermaid
flowchart TD
    A["SmallPoolTables<br>所有小块内存池"]
    A --> B["FPoolTable<br>32 B规格"]
    A --> C["FPoolTable<br>48 B规格"]
    A --> D["FPoolTable<br>64 B规格"]

    B --> E["ActivePools<br>还有空闲块的页面"]
    B --> F["ExhaustedPools<br>已耗尽的页面"]

    E --> G["FPoolInfo 1"]
    E --> H["FPoolInfo 2"]

    G --> I["FirstFreeBlock"]
    I --> J["FFreeBlock"]
    J --> K["FFreeBlock"]
    K --> L["FFreeBlock"]

    style B fill:#2473a6,color:#fff
    style E fill:#16866c,color:#fff
    style F fill:#ad5a4a,color:#fff
```

## 8.2 FPoolTable

`FPoolTable` 管理某一种固定大小的内存池。

简化结构：

```cpp
struct FPoolTable
{
    // 当前内存池的单个内存块大小
    uint32 BinSize;

    // 仍然有空闲内存块的页面
    FPoolList ActivePools;

    // 已经没有可直接分配内存块的页面
    FPoolList ExhaustedPools;
};
```

例如：

```cpp
PoolTable.BinSize = 32;
```

表示这个表管理 32 字节规格的内存。

申请内存时优先从 `ActivePools` 取得可用的页面。

当一个页面的空闲块耗尽时，将其移动到 `ExhaustedPools`。

当空闲块真正返回该页面的池管理结构后，如果页面重新具备可分配空间，就可以重新进入 `ActivePools`。

Epic API 中可以看到这两个成员。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FMallocBinned2/FPoolTable?application_version=5.8\&utm_source=chatgpt.com)

---

## 8.3 FPoolInfo

`FPoolInfo` 用于记录某个内存管理页或者大块内存分配的元数据。

简化结构：

```cpp
struct FPoolInfo
{
    // 从页面中已经取出的内存块数量
    uint16 Taken;

    // 指向空闲内存块
    FFreeBlock* FirstFreeBlock;

    // 链表关系
    FPoolInfo* Next;

    // 其他状态与校验信息
};
```

需要注意，`Taken` 不一定等于当前业务中存活的对象数量。

因为部分内存块可能已经被业务释放，但仍留在线程缓存、全局缓存中，尚未返回页面自己的空闲链表。

这也是理解内存为什么没有下降的一个重要细节。

---

## 8.4 FFreeBlock（空闲内存块）

内存池需要知道哪些位置可以继续分配。

一种非常高效的方法是使用空闲链表。

假设一个简化的内存池中只有 5 个内存块。

```mermaid
flowchart LR
    A["FreeList"] --> B["Block A"]
    B --> C["Block B"]
    C --> D["Block C"]
    D --> E["Block D"]
    E --> F["Block E"]
```

申请一个对象时，从链表头部取出一个内存块。

```cpp
// 教学版空闲链表节点
struct FFreeBlock
{
    FFreeBlock* Next;
};

FFreeBlock* FreeList = nullptr;

// 申请内存
void* Allocate()
{
    if (!FreeList)
    {
        // 没有空闲块，需要补充内存池
        return nullptr;
    }

    FFreeBlock* Result = FreeList;

    // 链表头移动到下一个节点
    FreeList = FreeList->Next;

    return Result;
}
```

释放时将内存块重新插入链表头。

```cpp
void Free(void* Ptr)
{
    if (!Ptr)
    {
        return;
    }

    FFreeBlock* Block =
        static_cast<FFreeBlock*>(Ptr);

    // 将释放的内存块插入链表头
    Block->Next = FreeList;

    FreeList = Block;
}
```

分配与释放通常都可以在 O(1) 时间内完成。

实际 Binned2 的 `FFreeBlock` 还可以描述连续的多个空闲块，支持更加高效的批量管理。

### 为什么空闲链表不需要额外分配节点？

因为对象释放后，原来的对象内容已经失效，可以直接使用这块空闲内存存储链表节点信息。

| 内存块状态 | 内存中存放的内容 |
|---|---|
| 被业务占用 | 对象或业务数据 |
| 空闲状态 | 下一个空闲块地址等管理信息 |
| 线程缓存状态 | Bundle 节点相关信息 |

同一块内存在不同生命周期承担不同用途。

这也解释了为什么释放后继续访问对象非常危险，原来的对象内容可能已经被分配器改写。

---

# 九、Free 时为什么不需要传入内存大小？

这是一个非常好的底层面试题。

申请内存时：

```cpp
void* Ptr = FMemory::Malloc(48);
```

释放内存时：

```cpp
FMemory::Free(Ptr);
```

为什么没有传入 48？

分配器如何知道这个指针属于哪个内存池？

## 9.1 Binned2 利用地址对齐寻找页头

假设内存管理页大小为：

```cpp
64 * 1024 = 65536
```

十六进制为：

```cpp
0x10000
```

如果页面起始地址满足 64 KiB 对齐，假设页面地址为：

```cpp
0x12340000
```

当前对象地址为：

```cpp
0x12340520
```

将地址低 16 位清零，就能得到所在管理页的起始地址。

```cpp
// 教学示例，仅适用于这里假设的管理页布局
UPTRINT Address = reinterpret_cast<UPTRINT>(Ptr);

constexpr UPTRINT PageSize = 65536;

UPTRINT PageBase = Address & ~(PageSize - 1);
```

计算结果：

```cpp
PageBase == 0x12340000
```

随后分配器可以通过页面头信息查询对应的内存规格。

```cpp
// 原理伪代码
FPoolHeader* Header =
    reinterpret_cast<FPoolHeader*>(PageBase);

uint32 PoolIndex = Header->PoolIndex;

uint32 BinSize = Header->BinSize;
```

实际 `FPoolHeader` 包含 `BinSize`、`PoolIndex` 和用于检测异常内存状态的 Canary 等字段。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FMallocBinned2/FPoolHeader?lang=en-US\&utm_source=chatgpt.com)

整个过程如下：

```mermaid
flowchart TD
    A["FMemory::Free(Ptr)"]
    B{"判断小块或大块分配"}
    C["地址向下对齐<br>找到管理页起始位置"]
    D["读取 FPoolHeader"]
    E["获得 PoolIndex 和 BinSize"]
    F["归还线程缓存或对应内存池"]
    G["查询大块分配元数据"]
    H["归还页面缓存或操作系统"]

    A --> B
    B -->|"小块"| C
    C --> D --> E --> F
    B -->|"大块"| G --> H

    style D fill:#2473a6,color:#fff
```

大块分配则可以通过对应的地址映射与 `FPoolInfo` 元数据获得分配大小。

因此，业务层只需要提供正确的原始分配指针即可。

---

# 十、Binned2 多线程内存分配机制（重点）

UE 有大量线程，例如：

- Game Thread（游戏线程）
- Render Thread（渲染线程）
- RHI Thread（图形接口线程）
- Worker Thread（工作线程）
- Async Loading Thread（异步加载线程）

如果所有线程共同操作一个内存池，就可能产生大量锁竞争。

## 10.1 为什么需要加锁？

假设两个线程同时执行：

```cpp
FFreeBlock* Result = FreeList;

FreeList = FreeList->Next;
```

两个线程可能同时读取到同一个空闲块。

最终出现两个对象使用同一块内存的问题。

最简单的解决方案：

```cpp
FCriticalSection Mutex;

void* Allocate()
{
    FScopeLock Lock(&Mutex);

    return AllocateFromPool();
}
```

这种方式可以保证安全，但每次分配都需要竞争共享锁。

当大量线程频繁分配时，就会影响性能。

---

## 10.2 TLS（Thread Local Storage，线程本地存储）

Binned2 使用线程本地缓存优化这一问题。

核心思想是：

**每个启用缓存的线程都维护自己的空闲内存块列表，优先从本线程缓存取得内存。**

```mermaid
flowchart TD
    A["Game Thread"]
    B["Render Thread"]
    C["Worker Thread"]

    A --> D["线程本地缓存 A"]
    B --> E["线程本地缓存 B"]
    C --> F["线程本地缓存 C"]

    D <-->|"批量交换"| G["Global Recycler<br>全局共享缓存"]
    E <-->|"批量交换"| G
    F <-->|"批量交换"| G

    G --> H["共享内存池"]
    H --> I["页面分配器"]
    I --> J["操作系统"]

    style D fill:#16866c,color:#fff
    style E fill:#16866c,color:#fff
    style F fill:#16866c,color:#fff
    style G fill:#2473a6,color:#fff
```

例如游戏线程释放了一个 32 字节内存块。

这个内存块可以优先存入游戏线程自己的缓存。

下一次游戏线程再次申请 32 字节时，就可以直接复用。

在快速路径命中时，通常不需要竞争共享内存池的锁。

---

## 10.3 FPerThreadFreeBlockLists

Binned2 中重要的线程缓存结构：

```cpp
FPerThreadFreeBlockLists
```

其概念结构如下。

```cpp
struct FPerThreadFreeBlockLists
{
    // 按内存规格分别保存空闲列表
    FFreeBlockList FreeLists[PoolCount];

    // 当前线程缓存相关状态
};
```

每一个规格都有对应的空闲列表。

```cpp
struct FFreeBlockList
{
    // 尚未装满的内存块集合
    FBundle PartialBundle;

    // 已经装满的内存块集合
    FBundle FullBundle;
};
```

实际 API 中还可以看到 `Malloc`、`Free`、`ObtainRecycledPartial`、`RecycleFullBundle` 等方法。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TMallocBinnedCommon/FPerThreadFreeBlockLists?application_version=5.8\&utm_source=chatgpt.com)

---

## 10.4 Bundle（内存块集合）

为什么需要 Bundle？

假设线程一次向全局内存池申请一个内存块。

申请 1,000 次可能会产生大量共享结构访问。

如果一次取得一批空闲块，后续分配就可以直接由本线程处理。

```mermaid
flowchart TD
    A["线程本地32 B缓存"]
    A --> B["PartialBundle<br>当前使用的集合"]
    A --> C["FullBundle<br>备用的完整集合"]

    B --> D["空闲块1"]
    D --> E["空闲块2"]
    E --> F["空闲块3"]

    C --> G["一批备用空闲块"]

    style B fill:#16866c,color:#fff
    style C fill:#2473a6,color:#fff
```

分配时：

1. 尝试从 `PartialBundle` 获取。
2. 如果为空，尝试使用 `FullBundle`。
3. 本地缓存耗尽后，尝试从全局缓存获取。
4. 全局缓存也没有时，进入共享内存池分配路径。

释放时：

1. 优先放入 `PartialBundle`。
2. 集合装满后转换为完整集合。
3. 本地可容纳的集合都满时，尝试将完整集合放入全局缓存。
4. 全局缓存无法接收时，批量归还到对应内存池。

全局缓存使用原子操作等机制减少线程竞争。Bundle 的数量和容量受到具体版本、平台配置的影响。[Raw Source Code](https://www.rawsourcecode.io/posts/illustrated-overview-mb2-allocator-part-1?utm_source=chatgpt.com)

---

## 10.5 完整的小块内存分配流程

```mermaid
flowchart TD
    A["Malloc 申请内存"]
    B{"满足小块分配条件？"}
    C["计算 PoolIndex"]
    D{"启用了线程缓存<br>且缓存命中？"}
    E["直接返回缓存内存块"]
    F{"全局缓存存在可用集合？"}
    G["批量补充线程缓存"]
    H["进入共享内存池"]
    I{"存在可用管理页？"}
    J["从页面取出空闲块"]
    K["申请并初始化新管理页"]
    L["返回指针"]
    M["大块内存分配路径"]

    A --> B
    B -->|"是"| C --> D
    B -->|"否"| M --> L
    D -->|"是"| E --> L
    D -->|"缓存未命中"| F
    D -->|"未启用缓存"| H
    F -->|"是"| G --> E
    F -->|"否"| H --> I
    I -->|"是"| J --> L
    I -->|"否"| K --> J

    style E fill:#16866c,color:#fff
    style H fill:#b97722,color:#fff
    style K fill:#ad5a4a,color:#fff
```

可以将内存分配路径按照开销进行理解。

| 分配路径 | 性能开销 | 原因 |
|---|---|---|
| 线程缓存命中 | 很低 | 操作本地空闲列表 |
| 全局缓存命中 | 较低 | 原子操作和批量交换 |
| 共享内存池 | 中等 | 可能涉及共享锁及元数据操作 |
| 申请新页面 | 较高 | 需要页面管理及初始化 |
| 向操作系统申请内存 | 通常更高 | 涉及系统虚拟内存管理 |

### TLS 机制有什么缺点？

线程缓存本质上是使用额外内存换取分配效率。

可能出现：

- 多个线程分别缓存大量空闲内存。
- 空闲内存暂时无法被其他线程直接使用。
- 业务对象已经释放，但页面仍被缓存占用。
- 线程数量增加时，缓存总量增大。

另外，分配器支持多线程安全，并不代表 `TArray` 等业务容器就支持多个线程同时修改。

---

# 十一、Binned2 如何处理大块内存？

小块内存适合使用固定规格的内存池。

但如果申请：

```cpp
void* Ptr = FMemory::Malloc(
    10 * 1024 * 1024
);
```

即 10 MiB 内存，就不适合从几十字节的分桶中获取。

当请求大小超过小块池支持的范围，或者对齐要求无法由小块池满足时，Binned2 会进入大块分配路径。

```mermaid
flowchart TD
    A["大块内存申请"]
    B["按平台页面粒度处理大小"]
    C{"页面缓存是否命中？"}
    D["复用已缓存的大块内存"]
    E["FPlatformMemory<br>BinnedAllocFromOS"]
    F["创建或更新 FPoolInfo"]
    G["返回内存地址"]

    A --> B --> C
    C -->|"是"| D --> F
    C -->|"否"| E --> F
    F --> G
```

大块内存释放时，也可能先进入页面缓存。

源码重点关注：

```cpp
TCachedOSPageAllocator
```

以及：

```cpp
FPlatformMemory::BinnedAllocFromOS()

FPlatformMemory::BinnedFreeToOS()
```

Binned2 的公开结构中包含 `CachedOSPageAllocator` 和查询可立即释放缓存大小的相关接口。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/FMallocBinned2?utm_source=chatgpt.com)

具体的小块最大分配阈值，建议查看对应版本的 `SmallBinSizesInternal`、`UE_MB2_MAX_SMALL_POOL_SIZE` 等定义。网上经常出现的固定 32 KB 阈值不适用于所有 UE5 分支。

---

# 十二、FMallocBinned3 底层原理

Binned3 是理解 UE5 内存机制的另一个重点。

它进一步利用了现代 64 位系统拥有较大虚拟地址空间的特点。

## 12.1 首先理解虚拟内存和物理内存

假设电脑只有 16 GB 物理内存。

一个进程能不能预留 100 GB 的虚拟地址空间？

在支持的 64 位系统上，可以。

因为存在三个不同的概念。

| 概念 | 中文含义 | 作用 |
|---|---|---|
| Reserve | 预留虚拟地址空间 | 保留一段可供后续使用的地址 |
| Commit | 提交内存 | 使地址范围具备可用的内存后备保证 |
| Resident | 驻留物理内存 | 当前实际驻留在物理内存中的页面 |
| Decommit | 取消提交 | 释放对应的提交资源，保留地址预留 |
| Release | 释放地址空间 | 取消原有地址预留 |

以 Windows 为例，提交内存后实际物理页面通常在首次访问时才按需建立，Working Set（工作集）反映当前驻留在物理内存中的页面集合。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["Reserve<br>预留1 GiB虚拟地址空间"]
    A --> B["已提交区域<br>16 MiB"]
    A --> C["尚未提交区域<br>1008 MiB"]

    B --> D["当前驻留的物理页面"]
    B --> E["其他已提交页面"]

    style A fill:#2473a6,color:#fff
    style B fill:#16866c,color:#fff
```

所以看到一个进程的虚拟地址预留量很大，并不意味着它实际使用了同样大小的物理内存。

---

## 12.2 Binned3 的核心设计

Binned3 为每种小块分配规格预留一段连续的虚拟地址空间。

Epic 官方文档描述的默认配置为每个内存池预留 1 GB 地址空间，也可以通过相关配置使用其他大小。

随着内存需求增加，按 Block（管理块）提交内存。

随着内存释放，可以按 Block 取消提交。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FMallocBinned3?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["连续虚拟地址空间"]

    A --> B["16 B Pool<br>预留1 GiB"]
    A --> C["32 B Pool<br>预留1 GiB"]
    A --> D["48 B Pool<br>预留1 GiB"]
    A --> E["64 B Pool<br>预留1 GiB"]

    C --> F["Block 0<br>已提交"]
    C --> G["Block 1<br>已提交"]
    C --> H["Block 2<br>未提交"]
    C --> I["剩余预留空间"]

    F --> J["多个32 B内存块"]

    style F fill:#16866c,color:#fff
    style G fill:#16866c,color:#fff
```

假设有 50 种内存规格，每种预留 1 GiB 地址空间。

那么总共预留：

\[
50\times1GiB=50GiB
\]

这 50 GiB 只是虚拟地址空间的预留规模，实际提交的内存可以远小于这个数值。

---

## 12.3 Binned3 如何根据地址找到内存池？

假设虚拟地址空间按照固定大小进行分区。

| 虚拟地址范围（示意） | 内存池 |
|---|---|
| 0～1 GiB | 16 B |
| 1～2 GiB | 32 B |
| 2～3 GiB | 48 B |
| 3～4 GiB | 64 B |

如果某个指针位于第 2～3 GiB 之间，就可以快速判断这个指针属于 48 字节内存池。

原理伪代码：

```cpp
// 计算当前地址距离整个小块内存区域的偏移
uint64 Offset = Address - BaseAddress;

// 每个内存池保留1GiB地址空间
uint64 PoolSize = 1ull << 30;

// 计算所属内存池索引
uint32 PoolIndex = Offset / PoolSize;
```

由于 1 GiB 是 2 的整数次幂，还可以等价地使用位移：

```cpp
uint32 PoolIndex = Offset >> 30;
```

这里忽略了范围检查、配置差异和实际平台地址布局。

这种设计使得 Binned3 可以利用地址所属范围识别小块内存规格，减少部分元数据查找。

---

## 12.4 Binned3 如何管理内存块？

以 16 字节内存池为例。

假设一个 Block 为 4 KiB，那么：

\[
4096\div16=256
\]

一个 Block 可以容纳 256 个 16 字节内存块。

但不同规格的 Block 并不一定都是一个基础页。

例如 736 字节的内存块：

使用一个 4 KiB 页面：

\[
4096=736\times5+416
\]

剩余 416 字节。

如果使用两个 4 KiB 页面：

\[
8192=736\times11+96
\]

剩余空间降低到 96 字节。

Binned3 可以通过调整每个 Block 包含的连续页面数量来降低尾部浪费。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FMallocBinned3?utm_source=chatgpt.com)

### 交互演示：为什么释放了大量对象，内存依然降不下来？

下面模拟 4 个 Binned3 管理块。可以调整存活对象数量，并切换集中存活和分散存活，观察页面的利用率变化。







关键在于，只要每个 Block 中仍然存在一个有效分配，整个 Block 就不能直接取消提交。演示比较的是两种分配分布，分配器不会自动搬迁这些仍在使用的普通 C++ 对象。

实际运行中还需要考虑线程缓存和其他管理信息，因此完全空闲的 Block 也未必立即归还。

---

## 12.5 Bit Tree（位树）

Binned3 使用位树管理 Block 的使用状态。

核心成员：

```cpp
BlocksAllocatedBits

BlocksExhaustedBits
```

| 成员 | 作用 |
|---|---|
| `BlocksAllocatedBits` | 记录哪些 Block 已经分配 |
| `BlocksExhaustedBits` | 记录哪些 Block 已经耗尽 |
| `FPoolInfoSmall` | 管理单个小块池 Block 的信息 |
| `FFreeBlock` | 管理 Block 内部的空闲分配单元 |

假设有 8 个管理块。

| Block | 是否已分配 | 是否耗尽 | 当前状态 |
|---|---:|---:|---|
| 0 | 1 | 1 | 已满 |
| 1 | 1 | 0 | 可以继续使用 |
| 2 | 1 | 1 | 已满 |
| 3 | 1 | 0 | 可以继续使用 |
| 4 | 0 | 0 | 尚未启用 |
| 5 | 0 | 0 | 尚未启用 |
| 6 | 0 | 0 | 尚未启用 |
| 7 | 0 | 0 | 尚未启用 |

利用位运算和多层索引，分配器可以快速寻找符合条件的 Block，减少对整个内存池的线性扫描。

---

# 十三、Binned2 和 Binned3 的区别

这是高频面试对比题。

| 对比项目 | Binned2 | Binned3 |
|---|---|---|
| 核心思想 | 固定规格内存池 | 固定规格内存池与虚拟地址分区 |
| 小块管理方式 | 对齐内存管理页 | 按规格划分虚拟地址区间 |
| 常见管理单元 | 64 KiB 管理页 | 一个或多个平台内存页组成的 Block |
| 判断分配规格 | 页头、地址特征等 | 小块地址所属区间等 |
| 内存管理结构 | PoolTable、PoolInfo、空闲链表 | PoolTable、BitTree、PoolInfoSmall |
| 虚拟地址空间需求 | 相对较低 | 较高 |
| 按需提交与取消提交 | 依赖底层页面分配机制 | 按 Pool 内的 Block 管理 |
| 线程缓存 | 支持 | 支持 |
| 内部碎片 | 存在 | 存在 |
| 是否适用于所有平台 | 取决于平台 | 更依赖充足的虚拟地址空间 |

### Binned3 一定比 Binned2 快吗？

不一定。

实际性能受到以下因素影响。

- 游戏内存申请规格分布。
- 大块和小块分配比例。
- 目标平台的虚拟内存实现。
- 线程数量及线程缓存命中率。
- 内存提交和取消提交成本。
- 缓存局部性。
- 具体 UE 版本实现。

商业项目应根据目标设备上的性能测试决定分配器策略。

---

# 十四、Realloc 重新分配内存的原理

## 14.1 什么是 Realloc？

```cpp
void* Ptr = FMemory::Malloc(32);

// 将原来的32字节扩展到128字节
Ptr = FMemory::Realloc(Ptr, 128);

FMemory::Free(Ptr);
```

`Realloc` 可能原地完成，也可能重新申请一块内存。

## 14.2 情况一：新大小仍然属于同一个分桶

例如：

```cpp
void* Ptr = FMemory::Malloc(33);

// 假设33字节对应48字节规格
Ptr = FMemory::Realloc(Ptr, 40);
```

由于原来的 48 字节内存块已经能够容纳 40 字节，新对齐条件也满足，因此分配器可能直接返回原地址。

无需重新复制数据。

## 14.3 情况二：新大小超过原有内存块

```cpp
void* Ptr = FMemory::Malloc(32);

Ptr = FMemory::Realloc(Ptr, 128);
```

可能发生：

```mermaid
flowchart TD
    A["原始32 B内存块"]
    B["申请新的128 B内存块"]
    C["复制原有数据"]
    D["释放原始32 B内存块"]
    E["返回新地址"]

    A --> B --> C --> D --> E
```

简化原理：

```cpp
// 仅演示需要迁移时的原理
void* Reallocate(
    void* OldPtr,
    SIZE_T OldSize,
    SIZE_T NewSize)
{
    // 申请新内存
    void* NewPtr = FMemory::Malloc(NewSize);

    // 保留原有数据
    FMemory::Memcpy(
        NewPtr,
        OldPtr,
        FMath::Min(OldSize, NewSize)
    );

    // 释放旧内存
    FMemory::Free(OldPtr);

    return NewPtr;
}
```

这段代码只用于说明原始字节缓冲区的迁移过程，不能直接用来迁移任意包含复杂资源所有权的 C++ 对象。

### Realloc 的主要开销

- 申请新内存。
- 复制旧数据。
- 释放旧内存。
- 短时间内新旧内存同时存在，引起内存峰值。
- 原先保存的内存地址可能失效。

这直接关系到下面的 `TArray` 扩容机制。

---

# 十五、TArray 底层内存分配机制（高频重点）

## 15.1 TArray 内存结构

```cpp
TArray<int32> Numbers;
```

可以将默认分配器下的 `TArray` 概念性理解为：

```cpp
template<typename T>
class TArray
{
    // 分配器，内部管理元素存储
    AllocatorType AllocatorInstance;

    // 当前有效元素数量
    int32 ArrayNum;

    // 当前能够容纳的元素数量
    int32 ArrayMax;
};
```

例如：

```cpp
TArray<int32> Numbers;

Numbers.Reserve(8);

Numbers.Add(10);
Numbers.Add(20);
Numbers.Add(30);
```

假设实际容量为 8：

```mermaid
flowchart TD
    A["TArray 对象"]
    A --> B["Data<br>元素存储地址"]
    A --> C["ArrayNum = 3"]
    A --> D["ArrayMax = 8"]
    B --> E["连续内存区域"]
    E --> F["已使用<br>10、20、30"]
    E --> G["预留空间<br>5个元素"]

    style F fill:#16866c,color:#fff
```

相关接口：

| 方法 | 含义 |
|---|---|
| `Num()` | 当前有效元素数量 |
| `Max()` | 当前数组容量 |
| `GetSlack()` | 剩余可用容量 |
| `GetData()` | 元素存储地址 |
| `GetAllocatedSize()` | 容器分配器管理的动态存储大小 |

其中：

\[
Slack=Max-Num
\]

---

## 15.2 TArray::Add 如何触发内存分配？

源码重点查看：

```text
Engine/Source/Runtime/Core/Public/Containers/Array.h

Engine/Source/Runtime/Core/Public/Containers/
ContainerAllocationPolicies.h
```

典型的简化调用关系：

```mermaid
flowchart TD
    A["TArray::Add"]
    B["Emplace"]
    C["AddUninitialized"]
    D{"新元素数量超过容量？"}
    E["ResizeGrow"]
    F["CalculateSlackGrow<br>计算新容量"]
    G["ResizeAllocation"]
    H["FMemory::Realloc"]
    I["在目标位置构造元素"]
    J["返回元素索引"]

    A --> B --> C --> D
    D -->|"是"| E --> F --> G --> H --> I
    D -->|"否"| I
    I --> J

    style H fill:#b97722,color:#fff
    style I fill:#16866c,color:#fff
```

默认堆分配器相关的 `TSizedHeapAllocator` 从 `FMemory` 取得存储，并提供 `CalculateSlackGrow`、`ResizeAllocation` 等容器分配接口。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TSizedHeapAllocator?application_version=5.8\&utm_source=chatgpt.com)

简化实现：

```cpp
int32 AddUninitialized(int32 Count)
{
    int32 OldNum = ArrayNum;

    // 增加数组有效元素数量
    ArrayNum += Count;

    // 如果容量不足
    if (ArrayNum > ArrayMax)
    {
        ResizeGrow(OldNum);
    }

    return OldNum;
}
```

扩容逻辑：

```cpp
// 原理伪代码
void ResizeGrow(int32 OldNum)
{
    // 计算增长后的容量
    ArrayMax =
        AllocatorInstance.CalculateSlackGrow(
            ArrayNum,
            ArrayMax,
            sizeof(ElementType)
        );

    // 重新分配底层内存
    AllocatorInstance.ResizeAllocation(
        OldNum,
        ArrayMax,
        sizeof(ElementType)
    );
}
```

---

## 15.3 TArray 为什么不每次只扩容一个元素？

假设我们不断添加元素：

```cpp
TArray<int32> Data;

for (int32 i = 0; i < 10000; ++i)
{
    Data.Add(i);
}
```

如果每次容量不足都只扩容一个元素，同时每次扩容都需要迁移原有数据，则总复制量接近：

\[
1+2+3+\cdots+(n-1)
\]

即：

\[
\frac{n(n-1)}{2}
\]

总复杂度为：

\[
O(n^2)
\]

因此 `TArray` 会根据增长策略额外预留一些空间，减少后续扩容。

实际增长公式受到 UE 版本、容器分配器、元素大小以及内存分配器规格取整等因素影响，不应依赖一个固定倍数。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/array-containers-in-unreal-engine?utm_source=chatgpt.com)

---

## 15.4 Reserve、Reset、Empty、Shrink 的区别

这是 UE 面试非常常问的一组问题。

| 方法 | 是否改变有效元素 | 对容量的影响 |
|---|---|---|
| `Reserve(N)` | 不改变 | 不足时扩容至至少 N |
| `Reset()` | 清空并析构元素 | 保留已有容量 |
| `Reset(N)` | 清空并析构元素 | 容量不足时可扩容 |
| `Empty()` | 清空并析构元素 | 默认堆分配器下释放元素存储 |
| `Empty(N)` | 清空并析构元素 | 按请求重新安排预留空间 |
| `Shrink()` | 保留有效元素 | 尽量收缩多余容量 |
| `SetNum(N)` | 调整有效元素数量 | 根据需要增长或收缩 |

### 实际战斗项目案例

假设每帧进行一次技能范围检测。

不推荐在每次调用时重复创建临时动态数组：

```cpp
void UCombatComponent::UpdateAttack()
{
    TArray<FHitResult> HitResults;

    // 多次添加碰撞结果
    // 可能触发多次扩容

    PerformAttackTrace(HitResults);
}
```

函数结束后数组析构，下一帧又要重新申请。

可以改为复用成员数组：

```cpp
// CombatComponent.h

// 复用碰撞检测结果存储
TArray<FHitResult> CachedHitResults;
```

```cpp
void UCombatComponent::BeginPlay()
{
    Super::BeginPlay();

    // 提前预留常见的碰撞结果数量
    CachedHitResults.Reserve(32);
}
```

```cpp
void UCombatComponent::UpdateAttack()
{
    // 清空旧结果，保留底层容量
    CachedHitResults.Reset();

    PerformAttackTrace(CachedHitResults);

    for (const FHitResult& Hit : CachedHitResults)
    {
        ProcessHit(Hit);
    }
}
```

这样在通常命中数量没有超过预留容量时，数组本身就不需要不断重新分配。

实际项目还要确保这个缓存不会被递归调用、并发任务或者尚未完成的异步检测重复使用。

---

## 15.5 为什么 TArray 扩容以后指针可能失效？

```cpp
TArray<int32> Numbers;

Numbers.Add(100);

int32* Ptr = &Numbers[0];

// 持续添加元素，引发扩容
for (int32 i = 0; i < 10000; ++i)
{
    Numbers.Add(i);
}

// 危险：Ptr可能已经成为悬空指针
UE_LOG(LogTemp, Warning, TEXT("%d"), *Ptr);
```

原因是扩容过程中可能发生 `Realloc`，元素整体迁移到了新的内存地址。

UE 官方文档也明确说明，数组添加和删除操作可能导致已有元素指针失效。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TArray?application_version=5.8\&utm_source=chatgpt.com)

如果确定只有尾部添加，可以保存索引，并在使用时重新获取元素。

```cpp
int32 Index = Numbers.Add(100);

// 后续添加操作

if (Numbers.IsValidIndex(Index))
{
    int32 Value = Numbers[Index];
}
```

如果数组还会排序、删除或者使用 `RemoveAtSwap`，原来的索引也可能不再代表同一个对象。

---

# 十六、TInlineAllocator 内联内存分配器

这是游戏客户端中非常实用的优化手段。

## 16.1 普通 TArray 的问题

```cpp
void CheckTargets()
{
    TArray<int32> TargetIDs;

    TargetIDs.Add(100);
    TargetIDs.Add(200);
}
```

虽然这个数组只有两个元素，但默认情况下，元素存储通常仍需要动态内存分配。

## 16.2 使用 TInlineAllocator

```cpp
TArray<int32, TInlineAllocator<8>> TargetIDs;
```

表示 `TArray` 对象内部直接预留容纳 8 个 `int32` 的空间。

当元素数量不超过内联容量，并且当前仍使用内联存储时，就可以避免额外的堆分配。

```mermaid
flowchart TD
    A["普通 TArray"]
    A --> B["数组管理信息"]
    B --> C["独立的堆内存<br>存储元素"]

    D["TArray + TInlineAllocator"]
    D --> E["数组管理信息"]
    D --> F["对象内部预留8个元素空间"]
    F -->|"超过内联容量"| G["迁移到外部动态内存"]

    style F fill:#16866c,color:#fff
```

例如：

```cpp
void CheckSkillTargets()
{
    // 常见情况下仅命中几个敌人
    TArray<int32, TInlineAllocator<8>> TargetIDs;

    TargetIDs.Add(101);
    TargetIDs.Add(102);
    TargetIDs.Add(103);

    // 当前元素直接存储在数组对象内部
}
```

超过容量时，元素会整体迁移到辅助分配器管理的存储中。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/Containers/TSizedInlineAllocator?application_version=5.5\&utm_source=chatgpt.com)

### 一个容易答错的面试题

**TInlineAllocator 一定将元素放在栈上吗？**

不一定。

准确来说，内联空间位于容器对象内部。

```cpp
void Test()
{
    // 局部对象通常位于线程调用栈
    TArray<int32, TInlineAllocator<8>> Data;
}
```

这种情况下，内联元素通常也位于栈上。

但如果是：

```cpp
class FCombatData
{
public:

    TArray<int32, TInlineAllocator<8>> Targets;
};

FCombatData* Data = new FCombatData();
```

那么 `Targets` 的内联空间就是堆上 `FCombatData` 对象的一部分。

### 适合使用的场景

- 技能少量命中目标。
- 少量碰撞候选对象。
- 临时路径节点。
- 小规模动画计算数据。
- 少量 Buff 或状态查询结果。

### 不适合使用的场景

如果每个怪物都包含：

```cpp
TArray<FHitResult, TInlineAllocator<128>> Hits;
```

即使绝大多数怪物没有进行攻击，也要为 128 个 `FHitResult` 预留对象内部空间。

大量实例下，可能造成严重的常驻内存浪费。

因此内联容量应根据实际数量分布确定。

---

# 十七、FMemStack 线性内存分配机制

`FMemStack` 非常适合引擎底层临时数据的管理。

## 17.1 什么是线性内存分配器？

假设提前申请一大块连续内存，并维护一个当前位置指针 `Top`。

每次申请内存，只需要进行对齐判断，然后向后移动 `Top`。

```mermaid
flowchart LR
    A["起始地址"]
    B["数据 A<br>32 B"]
    C["数据 B<br>64 B"]
    D["数据 C<br>128 B"]
    E["Top<br>剩余空闲区域"]

    A --> B --> C --> D --> E

    style E fill:#16866c,color:#fff
```

简化实现：

```cpp
class FLinearAllocator
{
public:

    uint8* Top;
    uint8* End;

    void* Allocate(
        SIZE_T Size,
        uint32 Alignment)
    {
        // 将当前地址对齐
        uint8* Result = Align(Top, Alignment);

        // 检查剩余空间
        if (Result > End ||
            Size > static_cast<SIZE_T>(End - Result))
        {
            return nullptr;
        }

        // 移动栈顶指针
        Top = Result + Size;

        return Result;
    }
};
```

这种方式的分配操作主要只有：

- 地址对齐。
- 空间检查。
- 指针移动。

不需要为每个对象维护独立的空闲链表。

---

## 17.2 FMemMark 的作用

`FMemMark` 用于记录某个时刻的内存栈顶位置。

当标记离开作用域或者调用 `Pop()` 时，批量回收标记之后申请的所有内存。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FMemStackBase?utm_source=chatgpt.com)

```cpp
#include "Misc/MemStack.h"

void CalculateTemporaryData()
{
    // 获取当前线程的内存栈
    FMemStack& MemStack = FMemStack::Get();

    // 记录当前栈顶位置
    FMemMark Mark(MemStack);

    // 分配临时数据
    uint8* Buffer = MemStack.PushBytes(
        1024,
        16
    );

    FMemory::Memzero(Buffer, 1024);

    // 在这里使用临时数据

} // Mark析构，批量回收之后的临时内存
```

整个生命周期为：

```mermaid
flowchart TD
    A["创建 FMemMark<br>记录 Top"]
    B["申请临时数据 A"]
    C["申请临时数据 B"]
    D["申请临时数据 C"]
    E["FMemMark 析构"]
    F["恢复原来的 Top<br>批量回收 A、B、C"]

    A --> B --> C --> D --> E --> F

    style F fill:#16866c,color:#fff
```

### FMemStack 和普通线程栈的区别

| 对比 | 普通 C++ 调用栈 | FMemStack |
|---|---|---|
| 管理者 | 编译器、运行时、操作系统 | UE |
| 内存申请 | 局部变量、函数调用 | 手动线性申请 |
| 回收方式 | 作用域结束、函数返回 | FMemMark、Pop |
| 空间扩展 | 受线程栈限制 | 可以通过额外内存块扩展 |
| 对象析构 | 自动处理正常局部对象 | 原始分配需要自行管理析构 |
| 使用场景 | 一般局部变量 | 大量同生命周期临时数据 |

### 使用限制

- 不能任意顺序单独释放中间某个分配。
- 不能在 Mark 回收后继续访问对应内存。
- 不能随意将临时内存指针交给跨帧异步任务。
- 对于非平凡析构对象，需要额外管理对象生命周期。

---

# 十八、UObject 内存分配机制（重点）

这是 UE 开发与普通 C++ 开发区别很大的一部分。

## 18.1 NewObject 是如何分配内存的？

假设创建一个技能对象：

```cpp
USkillInstance* Skill =
    NewObject<USkillInstance>(this);
```

典型创建主体调用关系如下。

```mermaid
flowchart TD
    A["NewObject"]
    B["StaticConstructObject_Internal"]
    C["StaticAllocateObject"]
    D["GUObjectAllocator<br>AllocateUObject"]
    E{"是否允许使用永久对象池？"}
    F["永久对象池"]
    G["普通动态内存分配<br>通常进入 FMemory"]
    H["初始化 UObjectBase<br>注册全局对象信息"]
    I["ClassConstructor"]
    J["构造派生类对象<br>执行属性初始化流程"]
    K["返回 UObject 指针"]

    A --> B --> C --> D --> E
    E -->|"符合条件"| F --> H
    E -->|"普通运行时对象"| G --> H
    H --> I --> J --> K

    style D fill:#2473a6,color:#fff
    style I fill:#16866c,color:#fff
```

这是普通新建对象的简化路径，省略已有对象复用、加载、原型对象、特殊初始化等分支。

源码主要查看：

```text
CoreUObject/Public/UObject/UObjectGlobals.h

CoreUObject/Private/UObject/UObjectGlobals.cpp

CoreUObject/Private/UObject/UObjectAllocator.cpp

CoreUObject/Private/UObject/UObjectBase.cpp
```

`StaticConstructObject_Internal` 负责完整的对象构造流程，`FUObjectAllocator` 则提供普通动态内存和永久对象池两种来源。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/StaticConstructObject_Internal?lang=en-US\&utm_source=chatgpt.com)

---

## 18.2 FUObjectAllocator

简化代码：

```cpp
// 原理伪代码
UObjectBase* FUObjectAllocator::AllocateUObject(
    int32 Size,
    int32 Alignment,
    bool bAllowPermanent)
{
    void* Memory = nullptr;

    if (bAllowPermanent &&
        PermanentPoolHasEnoughSpace())
    {
        // 从永久对象池分配
        Memory = AllocateFromPermanentPool(
            Size,
            Alignment
        );
    }
    else
    {
        // 从普通动态内存分配器申请
        Memory = FMemory::Malloc(
            Size,
            Alignment
        );
    }

    return static_cast<UObjectBase*>(Memory);
}
```

实际 UE5 版本可能还会传入对象偏移等参数。

### Permanent Object Pool（永久对象池）

它主要用于满足特定初始化阶段、长生命周期对象的分配需求。

特点包括：

- 可以提前预留一块内存。
- 减少部分启动期对象的独立分配。
- 符合条件的对象可以直接从永久池获得内存。
- 释放时具有特殊处理逻辑。

普通运行时动态创建的技能对象、Buff 对象并不会因此全部进入永久对象池。

---

## 18.3 GUObjectArray 和 UObject 内存池的区别

很多人容易将这两个概念混淆。

| 对比 | GUObjectAllocator | GUObjectArray |
|---|---|---|
| 中文含义 | UObject 内存分配器 | 全局 UObject 管理数组 |
| 核心职责 | 申请和归还对象原始内存 | 管理已注册的 UObject 信息 |
| 管理内容 | 内存地址及相关分配信息 | UObject 指针、标记、序列号等 |
| 与 GC 的关系 | 最终负责相关存储回收 | 为对象遍历、索引、GC 等提供信息 |

全局对象数组可以概念性理解为：

```cpp
struct FUObjectItem
{
    UObjectBase* Object; // 或对应编码后的对象指针

    int32 Flags;         // 对象内部状态

    int32 ClusterRootIndex;

    int32 SerialNumber;  // 序列号
};
```

实际字段布局可能随版本和指针压缩配置变化。

```mermaid
flowchart TD
    A["GUObjectArray"]
    A --> B["FUObjectItem 0"]
    A --> C["FUObjectItem 1"]
    A --> D["FUObjectItem 2"]

    B --> E["角色 UObject"]
    C --> F["技能 UObject"]
    D --> G["Buff UObject"]

    H["GUObjectAllocator"]
    H -->|"提供对象存储"| E
    H -->|"提供对象存储"| F
    H -->|"提供对象存储"| G
```

`GUObjectArray` 主要保存对象管理信息。

真正的对象实例可以位于不同的内存区域。

---

# 十九、UObject 内存释放与 GC 的关系

## 19.1 普通 C++ 对象释放

```cpp
FSkillData* Data = new FSkillData();

delete Data;
```

由程序员或者 RAII 智能指针控制对象生命周期。

## 19.2 UObject 对象释放

```cpp
USkillInstance* Skill =
    NewObject<USkillInstance>(this);
```

不能这样释放：

```cpp
// 错误
delete Skill;
```

也不能这样释放：

```cpp
// 错误
FMemory::Free(Skill);
```

因为 UObject 还涉及：

- 全局对象注册信息。
- 反射系统。
- GC 引用关系。
- 对象标记。
- 弱指针关联信息。
- 资源释放流程。

## 19.3 GC 回收流程

```mermaid
flowchart TD
    A["GC 开始"]
    B["从 Root Set 等保活来源出发"]
    C["遍历可追踪的 UObject 引用关系"]
    D["识别不可达对象"]
    E["BeginDestroy"]
    F{"IsReadyForFinishDestroy？"}
    G["FinishDestroy"]
    H["执行对象析构及注销流程"]
    I["GUObjectAllocator::FreeUObject"]
    J["归还普通内存分配器"]

    A --> B --> C --> D --> E --> F
    F -->|"暂未完成"| F
    F -->|"可以完成"| G --> H --> I
    I -->|"普通动态对象"| J

    style D fill:#b97722,color:#fff
    style I fill:#16866c,color:#fff
```

UE 的垃圾回收会基于引擎可识别的对象引用关系判断可达性，并通过销毁生命周期分阶段处理资源释放。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-object-handling-in-unreal-engine?utm_source=chatgpt.com)

### 为什么需要 IsReadyForFinishDestroy？

例如一个 UObject 持有渲染资源。

游戏线程已经准备销毁对象，但渲染线程可能还没有完成对应资源的使用。

那么对象可以通过 `BeginDestroy` 启动资源释放，并在后续检查资源是否可以安全完成销毁。

这也是为什么调用销毁接口以后，内存不一定立刻释放。

---

## 19.4 UPROPERTY 为什么能够防止 UObject 被回收？

```cpp
UPROPERTY()
TObjectPtr<USkillInstance> CurrentSkill;
```

当持有这个属性的对象本身仍然可达时，GC 可以通过反射信息追踪到 `CurrentSkill` 引用的对象。

```mermaid
flowchart TD
    A["GC Root"]
    B["角色 Character"]
    C["战斗组件 CombatComponent"]
    D["UPROPERTY CurrentSkill"]
    E["技能 UObject"]

    A --> B --> C --> D --> E

    style E fill:#16866c,color:#fff
```

如果执行：

```cpp
CurrentSkill = nullptr;
```

并且没有其他保活引用，那么该技能对象就可能在之后的 GC 中被回收。

需要注意：

```cpp
USkillInstance* Skill;
```

普通未登记的裸指针不能单独保证 UObject 的 GC 存活。

现代 UE5 中，持久化 UObject 成员引用通常推荐使用反射可见的 `UPROPERTY()` 配合 `TObjectPtr`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

另外，设置 `Outer` 本身通常也不能替代从持有者指向子对象的有效保活引用。

---

# 二十、为什么内存 Free 或 GC 以后没有下降？

这是商业项目内存优化中非常常见的问题。

假设执行技能时创建了 100 MB 的临时数据。

战斗结束后：

```cpp
CachedData.Empty();

CurrentSkill = nullptr;
```

甚至等待了一次 GC。

为什么任务管理器中的进程内存依然没有明显下降？

## 20.1 原因一：容器仍然保留容量

```cpp
TArray<uint8> Data;

Data.SetNumUninitialized(100 * 1024 * 1024);

Data.Reset();
```

此时：

```cpp
Data.Num() == 0
```

但 `Max()` 依然可能维持在原来的规模。

因为 `Reset()` 保留了数组自身的底层存储。

需要释放该数组存储时，可以调用：

```cpp
Data.Empty();
```

但即使底层存储已经归还给分配器，进程内存也不一定立刻下降。

---

## 20.2 原因二：线程缓存

业务调用：

```cpp
FMemory::Free(Ptr);
```

内存可能只是进入：

```cpp
FPerThreadFreeBlockLists
```

仍然保留在分配器管理的内存中，等待后续复用。

## 20.3 原因三：内存池页面存在存活对象

假设有一个 64 KiB 管理页。

里面原本有大量对象。

即使大部分对象都已经释放，只要仍然存在某些有效分配，这个页面就无法整体归还。

这种情况在长生命周期对象和短生命周期对象混合分配时尤其明显。

## 20.4 原因四：操作系统页面缓存

即使已经完全空闲的页面，也可能进入：

```cpp
TCachedOSPageAllocator
```

等待下次复用。

这样可以避免频繁地向操作系统申请和归还页面。

## 20.5 原因五：UObject 仍然被引用

例如：

```cpp
UPROPERTY()
TArray<TObjectPtr<USkillInstance>> SkillHistory;
```

只要 `SkillHistory` 一直持有技能对象引用，而且持有者仍然可达，这些对象就可能持续存活。

常见的引用来源包括：

- GameInstance、Subsystem 中的缓存。
- 战斗管理器中的对象数组。
- 资源加载句柄。
- 强引用容器。
- Root Set。
- 没有正确清理的对象池。
- 持有资源对象的长期存活对象。

## 20.6 原因六：资源仍然处于异步释放流程

例如：

- Texture（纹理）
- SkeletalMesh（骨骼网格）
- Niagara（特效）
- GPU Buffer（图形缓冲）
- Render Target（渲染目标）

这些资源还可能涉及渲染线程、RHI、流送系统以及 GPU 的执行状态。

### 完整的内存释放层次

```mermaid
flowchart TD
    A["业务不再使用对象"]
    B["析构或 GC 完成"]
    C["FMemory::Free"]
    D["线程缓存"]
    E["全局缓存"]
    F["内存池空闲块"]
    G{"管理页是否完全空闲？"}
    H["保留页面继续复用"]
    I["页面缓存或取消提交"]
    J["操作系统更新内存状态"]

    A --> B --> C
    C --> D --> E --> F
    C -->|"其他释放路径"| F
    F --> G
    G -->|"否"| H
    G -->|"是"| I --> J
```

**业务对象释放、分配器回收、操作系统归还物理内存是三个不同阶段。**

因此，单独观察任务管理器无法判断是否发生了内存泄漏。

---

# 二十一、UE5 常见内存优化方案

## 21.1 预分配与复用

适合：

- 技能检测结果。
- AI 查询结果。
- 网络同步数据。
- 伤害计算缓存。
- 路径点列表。

```cpp
TArray<FDamageInfo> DamageBuffer;

// 初始化阶段预分配
DamageBuffer.Reserve(256);

// 每帧复用
DamageBuffer.Reset();
```

当短时间出现极端峰值时，也可以在阶段切换或者长时间低负载时适当收缩容量，避免永久保留异常峰值。

---

## 21.2 对象池（Object Pool）

分配器的内存池与业务对象池是两个不同的优化层次。

| 对比 | Binned 内存池 | 业务对象池 |
|---|---|---|
| 管理对象 | 原始内存块 | 已构造的完整对象 |
| 减少原始内存分配 | 是 | 是 |
| 减少构造与析构 | 通常不能 | 可以 |
| 减少 Actor 创建销毁 | 不能直接解决 | 可以 |
| 减少 GC 压力 | 间接影响 | 可以减少对象创建销毁 |
| 是否需要重置业务状态 | 否 | 是 |

例如子弹对象池。

```mermaid
flowchart TD
    A["释放射击技能"]
    B{"对象池存在空闲子弹？"}
    C["取出已有子弹"]
    D["SpawnActor 创建新子弹"]
    E["初始化位置、速度、伤害"]
    F["激活子弹"]
    G["命中或生命周期结束"]
    H["清理状态并关闭碰撞"]
    I["放回对象池"]

    A --> B
    B -->|"是"| C --> E
    B -->|"否"| D --> E
    E --> F --> G --> H --> I
    I -.-> B
```

示意实现：

```cpp
UPROPERTY()
TArray<TObjectPtr<ABulletActor>> FreeBullets;
```

```cpp
ABulletActor* UBulletPool::AcquireBullet()
{
    // 优先复用已有子弹
    while (!FreeBullets.IsEmpty())
    {
        ABulletActor* Bullet = FreeBullets.Pop();

        if (IsValid(Bullet))
        {
            return Bullet;
        }
    }

    // 对象池不足时创建新对象
    return GetWorld()->SpawnActor<ABulletActor>();
}
```

```cpp
void UBulletPool::ReleaseBullet(ABulletActor* Bullet)
{
    if (!IsValid(Bullet))
    {
        return;
    }

    // 隐藏对象
    Bullet->SetActorHiddenInGame(true);

    // 禁用碰撞
    Bullet->SetActorEnableCollision(false);

    // 禁用Tick
    Bullet->SetActorTickEnabled(false);

    // 清除速度、伤害、目标、定时器等状态
    Bullet->ResetBulletState();

    // 放回池中
    FreeBullets.Add(Bullet);
}
```

商业项目还需要处理重复归还、组件 Tick、特效、委托、对象池容量上限、网络复制状态等问题。

对象池适合创建和销毁频繁、初始化成本较高的对象。

如果所有对象都无限制地放入对象池，也可能导致常驻内存不断增加。

---

## 21.3 数据连续存储与 CPU Cache 优化

以下两种结构：

```cpp
TArray<FMonsterData*> Monsters;
```

以及：

```cpp
TArray<FMonsterData> Monsters;
```

第一种通常只有指针数组本身连续，各个对象可能分散在堆中。

第二种将所有结构体直接连续存储。

```mermaid
flowchart TD
    A["指针数组"]
    A --> B["指针1"]
    A --> C["指针2"]
    A --> D["指针3"]

    B --> E["分散对象 A"]
    C --> F["分散对象 B"]
    D --> G["分散对象 C"]

    H["结构体数组"]
    H --> I["连续存储的数据 A、B、C"]

    style I fill:#16866c,color:#fff
```

连续存储有以下优势：

- 减少大量独立的小块内存申请。
- 减少指针间接访问。
- 提高 CPU Cache 命中率。
- 有利于批量遍历和 SIMD 优化。
- 降低部分内存碎片。

例如上万只怪物同屏时，可以进一步采用 SoA（Structure of Arrays，数组结构）布局。

```cpp
struct FMonsterDataSet
{
    // 所有怪物的位置连续存储
    TArray<FVector> Positions;

    // 所有怪物的速度连续存储
    TArray<FVector> Velocities;

    // 所有怪物的血量连续存储
    TArray<float> HealthValues;
};
```

移动计算时：

```cpp
for (int32 i = 0; i < Positions.Num(); ++i)
{
    Positions[i] += Velocities[i] * DeltaTime;
}
```

CPU 可以集中读取位置和速度数据，避免同时加载当前逻辑不需要的大量角色属性。

这也是 ECS、Mass Entity 等数据导向设计的重要优化思路。

---

## 21.4 优化结构体大小

假设有一个高频实例化的战斗状态结构：

```cpp
struct FCombatState
{
    bool bAttacking;
    int32 SkillID;
    bool bInvincible;
    float HP;
    bool bDead;
};
```

可以根据实际对齐情况重新排列成员：

```cpp
struct FCombatState
{
    int32 SkillID;

    float HP;

    bool bAttacking;
    bool bInvincible;
    bool bDead;
};
```

也可以在合适场景下使用位标记：

```cpp
struct FCombatState
{
    int32 SkillID;

    float HP;

    uint8 bAttacking   : 1;
    uint8 bInvincible : 1;
    uint8 bDead       : 1;
};
```

不过位域共享存储单元，多线程同时修改不同位时可能产生数据竞争，而且减少成员大小不一定能跨越结构体或分配器的对齐边界。

优化后应该实际查看：

```cpp
sizeof(FCombatState)

alignof(FCombatState)
```

以及对应的实际分配规格。

---

# 二十二、如何实际验证内存分配大小？

下面这段代码适合放入 UE 项目的测试函数中观察。

```cpp
#include "CoreMinimal.h"
#include "HAL/UnrealMemory.h"
#include "HAL/MemoryBase.h"

void TestMemoryAllocation()
{
    if (GMalloc)
    {
        UE_LOG(
            LogTemp,
            Warning,
            TEXT("Allocator = %s"),
            GMalloc->GetDescriptiveName()
        );
    }

    const SIZE_T TestSizes[] =
    {
        1, 8, 16, 17,
        32, 33, 48, 49,
        64, 100, 128, 1024
    };

    for (SIZE_T Size : TestSizes)
    {
        // 查询当前分配器建议的规格
        SIZE_T QuantizedSize =
            FMemory::QuantizeSize(Size, 16);

        // 实际申请内存
        void* Ptr = FMemory::Malloc(Size, 16);

        // 查询当前分配器报告的大小
        SIZE_T AllocatedSize =
            FMemory::GetAllocSize(Ptr);

        UE_LOG(
            LogTemp,
            Warning,
            TEXT("请求=%llu 建议规格=%llu 实际报告=%llu 地址=%p"),
            static_cast<uint64>(Size),
            static_cast<uint64>(QuantizedSize),
            static_cast<uint64>(AllocatedSize),
            Ptr
        );

        // 释放
        FMemory::Free(Ptr);
    }
}
```

假设当前使用具有前述规格的 Binned2，可能得到类似结果：

| 申请大小 | 实际分配规格示例 |
|---:|---:|
| 1 B | 16 B |
| 8 B | 16 B |
| 16 B | 16 B |
| 17 B | 32 B |
| 32 B | 32 B |
| 33 B | 48 B |
| 48 B | 48 B |
| 49 B | 64 B |
| 100 B | 112 B |

这是根据分桶机制推导的示例，并非在你的工程中运行得到的实测结果。

`GetAllocSize()` 的结果也不能直接理解成该分配对整个进程造成的全部物理内存开销，因为它通常不包含所有共享页面、缓存和管理元数据成本。

---

# 二十三、UE5 内存分析工具

## 23.1 常用控制台命令

| 命令 | 作用 |
|---|---|
| `stat memory` | 查看整体内存相关统计 |
| `stat LLM` | 查看内存模块分类 |
| `stat LLMFull` | 查看详细内存分类 |
| `stat LLMPlatform` | 查看平台层内存跟踪 |
| `memreport` | 输出内存报告 |
| `memreport -full` | 输出更完整的内存报告 |
| `obj list` | 查看 UObject 对象信息 |
| `stat streaming` | 查看流送相关统计 |
| `stat RHI` | 查看部分图形资源统计 |

具体可用性取决于平台、编译配置以及是否启用相应统计功能。

---

## 23.2 LLM（Low Level Memory Tracker）

LLM 是 UE 的底层内存追踪系统。

可以使用启动参数：

```text
-LLM
```

进入游戏后执行：

```text
stat LLM
```

或者：

```text
stat LLMFull
```

LLM 主要存在两个统计层级。

```mermaid
flowchart TD
    A["游戏业务内存申请"]
    B["FMemory::Malloc"]
    C["Default Tracker<br>引擎分配层统计"]
    D["Binned2 等底层分配器"]
    E["平台页面分配"]
    F["Platform Tracker<br>平台分配层统计"]
    G["操作系统"]

    A --> B --> D --> E --> G
    B -.-> C
    E -.-> F

    style C fill:#16866c,color:#fff
    style F fill:#2473a6,color:#fff
```

| 类型 | 跟踪内容 |
|---|---|
| Default Tracker | 经过 FMemory 等受追踪入口的分配 |
| Platform Tracker | 平台层向操作系统进行的受追踪分配 |

例如业务申请了 100 MB 有效数据，但分配器为了管理这些数据，向操作系统申请了 140 MB 内存。

这里的差额可能包含空闲页面、内部碎片、线程缓存和其他分配器开销。

两个统计层级具有包含关系，不能将其直接相加。不同分配器的追踪覆盖情况也可能不同。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-the-low-level-memory-tracker-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 23.3 Memory Insights（非常重要）

这是 UE5 中分析底层内存分配非常有价值的工具。

启动游戏时添加：

```text
MyGame.exe -trace=default,memory
```

如果还需要资源元数据，可以使用：

```text
MyGame.exe -trace=default,memory,metadata,assetmetadata
```

Memory Insights 可以追踪：

- 每次内存申请。
- 每次内存释放。
- 内存重新分配。
- 分配调用栈。
- 内存大小。
- 内存存活时间。
- 资源和模块归属。

需要从进程启动时开启 memory trace 通道。分析打包游戏时，官方文档建议使用 Development 构建。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/memory-insights-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 常用查询

| 查询方式 | 中文含义 | 适合分析的问题 |
|---|---|---|
| Growth | 新增且仍然存活的分配 | 内存增长 |
| Decline | 已释放的历史分配 | 哪些内存被回收 |
| Growth Vs Decline | 内存增长与下降对比 | 不同阶段净变化 |
| Short Living Allocs | 短生命周期分配 | 每帧临时内存开销 |
| Long Living Allocs | 长生命周期分配 | 常驻内存 |
| Memory Leaks | 指定阶段创建且长时间未释放的分配 | 可疑泄漏 |
| Alloc Callstack | 内存分配调用栈 | 定位具体代码 |
| Free Callstack | 内存释放调用栈 | 验证释放路径 |

---

## 23.4 商业项目案例：反复释放技能导致内存持续增长

假设测试角色连续释放大招。

| 测试阶段 | 进程内存示例 |
|---|---:|
| 刚进入关卡 | 2.0 GB |
| 第一次释放大招 | 2.3 GB |
| 第二次释放大招 | 2.5 GB |
| 第三次释放大招 | 2.7 GB |
| 第四次释放大招 | 2.9 GB |
| 停止操作并等待回收 | 2.8 GB |

这些数字是排查场景的假设数据。

首先在 Memory Insights 中设置三个时间点。

```mermaid
flowchart LR
    A["A<br>释放技能之前"]
    B["B<br>技能效果全部生成"]
    C["C<br>技能结束并等待回收"]

    A -->|"加载资源、创建对象"| B
    B -->|"销毁特效、回收对象"| C
```

选择 `Memory Leaks` 查询，查找在 A 到 B 之间申请、到 C 之后仍然存活的分配。

然后通过 `Alloc Callstack` 分组。

可能发现以下几类问题。

### 情况一：对象池无限增长

```cpp
// 每次释放技能都创建新对象
Pool.Add(NewObject<USkillEffect>(this));
```

对象池只有增加，没有复用或容量限制。

### 情况二：数组只添加，没有清空

```cpp
DamageHistory.Add(DamageInfo);
```

技能结束后仍然保留历史记录，导致数组持续扩容。

### 情况三：长期持有资源引用

```cpp
UPROPERTY()
TArray<TObjectPtr<UObject>> LoadedAssets;
```

长期存活的管理器始终强引用已经加载的资产，资源无法回收。

### 情况四：分配器正常缓存

业务层的存活分配已经下降，但是平台层分配依然较高。

这种情况下需要继续查看分配器缓存、页面利用率和后续内存是否能够复用。

**判断内存泄漏的重要依据，是相同场景反复执行后，理应结束生命周期的分配是否持续累积。**

---

# 二十四、UE5 内存分配高频面试题及答案

## 面试题 1：UE5 的内存分配机制是怎样的？★★★★★

**参考回答**

UE5 通过 `FMemory` 提供统一的内存操作接口，底层由全局分配器 `GMalloc` 和 `FMalloc` 分配体系负责实际分配。

根据不同平台和构建配置，可以使用 Binned2、Binned3、Mimalloc 等分配器。

以 Binned2 为例，小块内存通过固定尺寸分桶、内存池、空闲链表和线程本地缓存实现快速分配，大块内存通过页面分配机制处理。

UObject 还会经过专门的对象分配和注册流程，并结合 GC 管理生命周期。

---

## 面试题 2：UE 中普通 C++ 的 new 会经过 FMemory 吗？★★★★★

正常 UE 模块中通常会。

UE 通过替换 `operator new` 和 `operator delete`，将普通 C++ 动态内存分配接入统一管理体系。

独立第三方库、类自定义的内存操作符、系统分配路径等需要单独判断。

---

## 面试题 3：Binned2 为什么分配内存很快？★★★★★

主要有五点。

1. 通过查表快速确定内存规格。
2. 固定大小的内存池能够减少复杂的空闲区域搜索。
3. 利用空闲链表快速获取和归还内存块。
4. 使用 TLS 线程本地缓存减少共享锁竞争。
5. 使用批量缓存和页面复用减少操作系统内存申请次数。

---

## 面试题 4：FMemory::Free 为什么不需要传入内存大小？★★★★★

因为分配器内部维护了分配元数据。

Binned2 的小块内存可以通过地址对齐找到所属管理页，再从页头查询 `PoolIndex` 和 `BinSize`。

大块内存则可以通过相应的地址映射和分配记录获取大小。

Binned3 还可以利用不同规格所处的虚拟地址范围帮助判断内存池归属。

---

## 面试题 5：Binned2 如何保证多线程分配性能？★★★★★

通过三级结构减少竞争：

- 线程本地缓存。
- 全局共享的 Bundle 回收缓存。
- 共享内存池。

线程优先从本地缓存获取内存，缓存不足时批量补充，以降低访问共享结构的频率。

---

## 面试题 6：Binned3 为什么可以预留几十 GB 的内存？★★★★★

因为它利用了 64 位进程的大型虚拟地址空间，为不同规格的内存池预留连续地址区域。

预留地址空间只占用虚拟地址范围，真正需要使用时才按 Block 提交内存，符合回收条件后还可以取消提交。

---

## 面试题 7：TArray 的 Reset 和 Empty 有什么区别？★★★★★

`Reset()` 清空元素并保留已有容量，适合频繁复用。

`Empty()` 清空元素，并在默认参数、默认堆分配器下释放数组元素存储。

但 `Empty()` 将内存归还分配器后，进程内存仍然可能保持不变。

---

## 面试题 8：TArray 为什么扩容后指针会失效？★★★★★

扩容可能触发 `Realloc`，重新申请更大的连续内存区域，并将旧元素迁移过去。

原有内存随后被释放，之前指向旧元素地址的指针和引用可能失效。

---

## 面试题 9：如何减少游戏每帧的内存分配？★★★★★

- 使用 `Reserve` 提前预留容器容量。
- 使用 `Reset` 复用数组存储。
- 使用 `TInlineAllocator` 管理小规模临时数组。
- 使用 `FMemStack` 管理同生命周期临时数据。
- 对高频创建销毁的复杂对象使用对象池。
- 使用连续存储和数据导向设计。
- 利用 Memory Insights 定位短生命周期分配调用栈。

---

## 面试题 10：GC 和内存分配器有什么区别？★★★★★

GC 主要负责判断 UObject 是否仍然需要存活，并组织对象销毁过程。

内存分配器负责原始内存块的申请、复用和归还。

GC 完成 UObject 销毁后，其存储通常还需要经过底层分配器进行回收，分配器可能继续缓存这些空间。

---

## 面试题 11：对象池和内存池有什么区别？★★★★

内存池复用原始内存块。

对象池复用已经构造完成的业务对象。

对象池能够进一步减少构造、析构、组件初始化、Actor 注册以及 GC 等开销，但需要正确重置业务状态并限制池容量。

---

## 面试题 12：为什么调用 Free 后内存没有下降？★★★★★

可能存在以下原因。

- 容器保留了容量。
- 线程缓存保留了空闲内存块。
- 管理页仍然存在存活对象。
- 分配器缓存了空闲页面。
- UObject 仍然被强引用。
- 渲染资源正在异步释放。
- 系统内存统计与引擎分配统计口径不同。

应结合 LLM、Memory Insights 和多轮相同场景测试判断。

---

## 面试题 13：如何排查 UE5 内存泄漏？★★★★★

首先使用 `memreport -full` 和 LLM 判断具体增长的业务模块。

然后通过 Memory Insights 对相同场景设置多个时间点，使用 Growth、Memory Leaks 等查询寻找持续存活的分配。

根据分配调用栈定位代码，同时检查 UObject 引用关系、资源加载句柄、缓存容器和对象池。

最后在相同设备和构建配置下重复执行测试，验证内存是否趋于稳定。

---

# 二十五、推荐阅读的 UE5 源码顺序

如果你准备的是中高级 UE 游戏客户端岗位，建议按照下面的顺序阅读源码。

| 顺序 | 源码文件 | 重点关注内容 |
|---:|---|---|
| 1 | `UnrealMemory.h` | Malloc、Free、Realloc |
| 2 | `UnrealMemory.cpp` | 全局分配器初始化 |
| 3 | `MemoryBase.h` | FMalloc、分配器抽象 |
| 4 | `WindowsPlatformMemory.cpp` | 平台分配器选择 |
| 5 | `MallocBinned2.h` | 内存池数据结构、快速路径 |
| 6 | `MallocBinned2.cpp` | 页面管理、分配与释放 |
| 7 | `MallocBinnedCommon.h` | TLS、Bundle、空闲列表 |
| 8 | `MallocBinned3.h/.cpp` | 虚拟地址分区、BitTree |
| 9 | `ContainerAllocationPolicies.h` | UE 容器分配策略 |
| 10 | `Array.h` | 数组扩容、收缩、迁移 |
| 11 | `MemStack.h` | 线性内存分配 |
| 12 | `UObjectAllocator.cpp` | UObject 原始内存分配 |
| 13 | `UObjectGlobals.cpp` | NewObject 创建流程 |
| 14 | `GarbageCollection.cpp` | UObject 回收过程 |
| 15 | `LowLevelMemTracker.cpp` | 内存追踪机制 |

---

# 二十六、最终总结

UE5 内存分配机制可以归纳为以下七个核心技术。

| 核心技术 | 解决的问题 |
|---|---|
| **统一内存接口 FMemory** | 统一分配、释放、统计与调试 |
| **分桶机制 Binned** | 提高不同规格小块内存的分配效率 |
| **内存池与空闲链表** | 降低重复申请和释放开销 |
| **TLS 线程缓存** | 减少多线程共享锁竞争 |
| **虚拟地址空间管理** | 支持高效的规格定位与按需提交 |
| **容器分配器与线性分配器** | 优化不同生命周期和数量的数据 |
| **UObject 与 GC** | 管理反射对象的生命周期及资源回收 |

对于类似《鸣潮》的大型动作游戏客户端开发，最值得重点掌握的是：

**Binned2 分桶原理、TLS 线程缓存、Binned3 虚拟内存管理、TArray 扩容、UObject 分配与 GC、对象池，以及 Memory Insights 内存泄漏分析。**

这几部分能够将 C++ 内存基础、UE 引擎底层实现和实际商业项目性能优化串联起来。
