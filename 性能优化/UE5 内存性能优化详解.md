# UE5 内存性能优化详解

在 UE5 大型开放世界、动作类游戏中，例如《鸣潮》这类需要支持高速移动、无缝地图、多角色切换、大量怪物和复杂技能特效的游戏，内存优化是客户端性能优化的核心内容之一。

内存优化不仅影响游戏能够占用多少内存，还会直接影响：

- 游戏帧率（FPS）
- 游戏卡顿（Hitch）
- 场景加载速度
- CPU 缓存命中率
- GC（垃圾回收）耗时
- 资源加载与卸载速度
- 移动端发热与稳定性
- OOM（Out Of Memory，内存不足）崩溃

下面以 **UE5 中高级游戏客户端开发、商业项目实践、底层原理及高频面试题** 为重点进行讲解。

---

# 一、内存性能优化知识体系

| 优化方向 | 核心技术 | 面试优先级 |
|---|---|---|
| 内存分配优化 | 内存池、分桶分配、预分配 | ★★★★★ |
| 内存碎片优化 | 内部碎片、外部碎片、生命周期管理 | ★★★★★ |
| CPU 缓存优化 | Cache Line、空间局部性、数据连续性 | ★★★★★ |
| 数据结构优化 | 内存对齐、AoS、SoA | ★★★★★ |
| 容器优化 | TArray、TMap、TSet、Reserve | ★★★★★ |
| 对象池优化 | Object Pool、对象复用 | ★★★★★ |
| UObject 优化 | UObject 数量、生命周期管理 | ★★★★★ |
| GC 优化 | 可达性分析、增量 GC、GC Cluster | ★★★★★ |
| 资源引用优化 | 硬引用、软引用、弱引用 | ★★★★★ |
| 资源加载优化 | 异步加载、分组加载、按需卸载 | ★★★★★ |
| 纹理内存优化 | Mipmap、纹理压缩、Texture Streaming | ★★★★★ |
| 模型内存优化 | LOD、顶点数据、骨骼数据 | ★★★★ |
| 动画内存优化 | 动画压缩、共享、按需加载 | ★★★★ |
| 渲染内存优化 | Render Target、显存、临时资源复用 | ★★★★ |
| 内存泄漏排查 | Memory Insights、Memreport、LLM | ★★★★★ |
| 内存峰值优化 | 分帧加载、控制并发、错峰释放 | ★★★★★ |

以上星级是针对 UE 游戏客户端社招的建议复习优先级。

---

# 二、游戏中的内存主要有哪些

## 2.1 游戏内存组成

```mermaid
flowchart TD
    A["游戏运行时内存"] --> B["CPU 系统内存 RAM"]
    A --> C["GPU 显存 VRAM"]
    B --> D["游戏逻辑"]
    B --> E["UObject 与资源数据"]
    B --> F["物理、AI、动画"]
    B --> G["临时内存与加载缓存"]
    C --> H["纹理 Texture"]
    C --> I["顶点与索引缓冲"]
    C --> J["渲染目标与深度缓冲"]
    C --> K["阴影与其他 GPU 缓冲"]
```

| 内存类型 | 中文解释 | 常见内容 |
|---|---|---|
| Stack | 栈内存 | 局部变量、函数调用信息 |
| Heap | 堆内存 | 动态数组、动态创建的对象 |
| Static Memory | 静态存储区 | 全局变量、静态变量 |
| UObject Memory | UE 对象内存 | Actor、Component、Ability |
| Texture Memory | 纹理内存 | 角色贴图、场景贴图、UI |
| Mesh Memory | 模型内存 | 顶点、索引、骨骼权重 |
| Animation Memory | 动画内存 | 动画轨道、压缩数据 |
| Physics Memory | 物理内存 | 碰撞体、物理场景、空间加速结构 |
| Audio Memory | 音频内存 | 音频数据、解码缓存 |
| Render Target | 渲染目标内存 | GBuffer、深度图、后处理 |
| Streaming Memory | 流送内存 | 动态加载的资源、临时缓存 |

需要注意，这些分类存在交叉。例如 UObject 本身占用堆内存，它引用的纹理还可能占用显存。

PC 独立显卡通常有独立显存，手机及部分主机采用统一内存架构（UMA），CPU 和 GPU 可能共享物理内存。因此不能简单地把所有统计数字直接相加。

---

## 2.2 内存优化的四个核心目标

| 目标 | 典型问题 | 优化方式 |
|---|---|---|
| 减少内存占用 | 游戏启动占用过高 | 资源压缩、按需加载 |
| 减少内存分配 | 战斗过程中频繁卡顿 | 对象池、容器复用 |
| 提高内存访问效率 | 大量怪物更新耗时 | 数据连续、缓存优化 |
| 降低内存峰值 | 切换场景时 OOM | 分批加载、及时释放 |

例如，下面是一个假设的项目情况。

| 指标 | 优化前 | 优化后 |
|---|---:|---:|
| 常驻内存 | 3.5 GB | 2.4 GB |
| 战斗峰值内存 | 5.2 GB | 3.1 GB |
| 每帧动态分配次数 | 10000 | 500 |
| GC 峰值耗时 | 35 ms | 6 ms |
| 场景切换峰值 | 6.5 GB | 3.8 GB |

这些数值仅用于说明优化目标，实际收益需要通过目标设备测试获得。

---

# 三、栈内存与堆内存优化

## 3.1 栈内存（Stack）

栈内存主要用于存储函数调用期间的局部数据。

```cpp
void CalculateDamage()
{
    int32 Damage = 100;                 // 局部变量
    float DamageRate = 1.5f;            // 局部变量
    FVector Position(100, 200, 300);    // 局部对象
}
```

在通常情况下，编译器通过调整栈指针管理这些局部变量，也可能直接将它们放进 CPU 寄存器。

### 优点

- 分配和释放成本低。
- 生命周期明确。
- 相邻数据通常具有良好的局部性。
- 不需要通用堆分配器管理。

### 缺点

- 容量有限。
- 不适合非常大的局部数组。
- 生命周期受到函数作用域限制。
- 递归过深可能出现栈溢出。

```cpp
void Test()
{
    // 不推荐，大型局部数组可能导致栈溢出
    int32 Data[1000000];
}
```

这个数组本身就需要约 3.81 MiB 的空间。

---

## 3.2 堆内存（Heap）

堆内存适用于动态大小、动态生命周期的数据。

```cpp
void Test()
{
    int32* Data = new int32[1000];

    // 使用数据

    delete[] Data;
}
```

动态分配可能涉及：

1. 根据申请大小寻找合适的内存块。
2. 访问分配器的管理数据。
3. 必要时申请新的内存页。
4. 更新空闲列表。
5. 在部分路径上进行线程同步。
6. 释放时重新管理内存块。

这些操作都有 CPU 成本。

### 常见错误认识

```cpp
void Test()
{
    TArray<int32> Values;

    Values.Add(100);
    Values.Add(200);
}
```

这里的 `Values` 是局部变量，但默认情况下，`TArray` 的元素缓冲区通过动态内存分配获得。

| 内容 | 通常所在位置 |
|---|---|
| TArray 容器本身 | 栈 |
| 数组数据指针 | 容器内部 |
| Num 元素数量 | 容器内部 |
| Max 容器容量 | 容器内部 |
| 实际元素数据 | 堆 |

因此，**局部变量不代表没有动态内存分配。**

---

# 四、UE5 底层内存分配器

## 4.1 UE5 的内存分配调用关系

UE 提供了一套统一的内存管理接口。

```mermaid
flowchart TD
    A["TArray / TMap / C++ 动态分配"] --> B["FMemory"]
    B --> C["GMalloc"]
    C --> D["FMallocBinned2"]
    C --> E["FMallocBinned3"]
    C --> F["其他平台分配器"]
    D --> G["平台虚拟内存接口"]
    E --> G
    F --> G
    G --> H["操作系统"]
```

这是简化后的典型调用关系，实际分配器由平台、引擎版本和构建配置决定。

| 类或变量 | 作用 |
|---|---|
| FMemory | UE 统一内存操作接口 |
| GMalloc | 当前使用的全局内存分配器指针 |
| FMalloc | 内存分配器基类 |
| FMallocBinned2 | 分桶内存分配器 |
| FMallocBinned3 | 基于虚拟地址空间管理的分桶分配器 |
| FPlatformMemory | 平台相关内存操作 |
| FMemStack | 适合短生命周期数据的栈式内存分配器 |

### 常用源码位置

```text
Engine/Source/Runtime/Core/
```

| 源码文件 | 作用 |
|---|---|
| Public/HAL/UnrealMemory.h | FMemory 接口 |
| Public/HAL/MemoryBase.h | FMalloc 基类 |
| Public/HAL/MallocBinned2.h | Binned2 分配器 |
| Public/HAL/MallocBinned3.h | Binned3 分配器 |
| Public/Misc/MemStack.h | 栈式临时内存 |
| Public/Containers/Array.h | TArray 实现 |
| Public/Containers/ContainerAllocationPolicies.h | 容器分配策略 |

---

## 4.2 FMemory 常用方法

```cpp
// 分配1024字节原始内存
void* Data = FMemory::Malloc(1024);

// 将内存初始化为0
FMemory::Memzero(Data, 1024);

// 调整内存大小
Data = FMemory::Realloc(Data, 2048);

// 释放内存
FMemory::Free(Data);

Data = nullptr;
```

| 方法 | 中文作用 |
|---|---|
| Malloc | 分配内存 |
| Realloc | 重新调整内存大小 |
| Free | 释放内存 |
| Memcpy | 复制不重叠的内存 |
| Memmove | 复制可能重叠的内存 |
| Memzero | 将内存清零 |
| Memset | 设置指定字节值 |
| Memcmp | 按字节比较内存 |

注意：

- `FMemory::Malloc` 不会自动调用对象构造函数。
- `FMemory::Free` 不会自动调用对象析构函数。
- 不要直接用 `Memzero` 清空包含 FString、TArray 等非平凡成员的对象。
- 普通业务代码优先使用容器、RAII 和智能指针管理生命周期。
- UObject 应当通过 `NewObject`、`SpawnActor` 等 UE 对象创建接口进行管理。

---

# 五、内存池与分桶分配原理

**面试频率：★★★★★**

## 5.1 为什么需要内存池

假设战斗过程中每秒创建大量临时数据：

- 伤害计算对象。
- Buff 数据。
- 碰撞检测结果。
- 技能事件。
- 子弹数据。
- AI 临时查询结果。

如果每次都重新申请、释放内存，会产生大量分配器操作。

内存池（Memory Pool）的核心思想是预先获取较大的内存区域，再从中分配小块内存供业务使用，释放后可以继续复用。

---

## 5.2 分桶分配（Binned Allocation）

假设有以下大小的内存桶。

| 内存桶 | 单个内存块大小 |
|---|---:|
| Bin 1 | 16 B |
| Bin 2 | 32 B |
| Bin 3 | 48 B |
| Bin 4 | 64 B |
| Bin 5 | 80 B |
| Bin 6 | 96 B |
| Bin 7 | 128 B |

这里使用简化的桶大小说明原理，实际 UE 分桶规格取决于分配器实现。

当业务申请内存时：

| 申请大小 | 实际分配大小 | 浪费空间 |
|---|---:|---:|
| 12 B | 16 B | 4 B |
| 27 B | 32 B | 5 B |
| 40 B | 48 B | 8 B |
| 60 B | 64 B | 4 B |
| 100 B | 128 B | 28 B |

```mermaid
flowchart TD
    A["申请 40 字节"] --> B["匹配 48 字节内存桶"]
    B --> C{"是否存在空闲块"}
    C -->|有| D["取出空闲块"]
    C -->|没有| E["获取新的内存区域"]
    E --> F["划分为多个 48 字节块"]
    F --> D
    D --> G["返回内存地址"]
    G --> H["使用结束后归还空闲块"]
```

### 优点

- 小块内存分配速度快。
- 相同大小的内存可以反复复用。
- 降低频繁向操作系统申请内存的成本。
- 减少部分外部碎片。
- 可以配合线程缓存降低锁竞争。

### 缺点

- 可能产生内部碎片。
- 空闲内存可能暂时保留在分配器中。
- 不同规格的内存桶之间无法直接复用所有空闲空间。

UE 的 `FMallocBinned3` 对小块分配采用按规格划分虚拟地址空间的方式，并按 Block 提交和回收内存。这里要区分保留虚拟地址空间与实际占用物理内存。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FMallocBinned3?utm_source=chatgpt.com)

---

# 六、内存碎片优化

**面试频率：★★★★★**

内存碎片（Memory Fragmentation）主要分为两种。

## 6.1 内部碎片（Internal Fragmentation）

实际分配的内存大于业务需要的内存，多余的空间无法被其他对象使用。

例如申请 33 字节，分配器实际分配了 48 字节。

| 内存区域 | 大小 |
|---|---:|
| 实际使用 | 33 B |
| 内部浪费 | 15 B |
| 总分配 | 48 B |

如果存在 100 万个这样的对象：

\[
15\times1,000,000=15,000,000\text{ Bytes}
\]

大约浪费 14.3 MiB。

### 优化方式

- 优化结构体大小。
- 调整成员变量顺序。
- 批量分配同类型数据。
- 根据实际分配器的规格优化高频对象大小。
- 减少大量独立的小对象。

---

## 6.2 外部碎片（External Fragmentation）

空闲内存总量足够，但是分布在多个不连续的区域中，无法满足特定的连续分配需求。

假设当前有一块 500 MB 的内存区域。

| 区域 | 大小 | 状态 |
|---|---:|---|
| A | 100 MB | 已使用 |
| B | 100 MB | 空闲 |
| C | 100 MB | 已使用 |
| D | 100 MB | 空闲 |
| E | 100 MB | 已使用 |

当前总空闲内存为 200 MB。

但是，如果限定在该区域内申请一块连续的 150 MB 内存，就无法直接满足要求。

现代操作系统还可以利用虚拟内存映射、新的内存区域等机制处理这种情况，因此实际进程中的分配行为比这个例子更复杂。

### 为什么游戏中容易产生内存碎片

假设以下对象混合分配：

| 对象 | 生命周期 |
|---|---|
| 玩家角色 | 30 分钟 |
| Boss | 5 分钟 |
| 技能特效 | 2 秒 |
| 子弹 | 1 秒 |
| 伤害事件 | 1 帧 |

短生命周期对象不断创建和销毁，长生命周期对象长期保留。

部分内存页即使只剩下几个存活对象，也可能无法整体归还。

### 优化方案

1. 使用固定大小的内存池。
2. 长生命周期和短生命周期对象分开管理。
3. 临时数据使用线性分配器。
4. 减少动态数组反复扩容、缩容。
5. 同类型对象批量分配和释放。
6. 控制缓存和对象池的最大容量。

**按照生命周期组织内存，是减少碎片非常重要的工程手段。**

---

# 七、CPU Cache 缓存优化

**面试频率：★★★★★**

内存性能优化中非常容易被忽略的一部分。

即使游戏只占用了很少的内存，也可能因为访问方式不合理导致 CPU 耗时很高。

## 7.1 CPU 内存层级

```mermaid
flowchart TD
    A["CPU 寄存器"] --> B["L1 Cache 一级缓存"]
    B --> C["L2 Cache 二级缓存"]
    C --> D["L3 Cache 三级缓存"]
    D --> E["RAM 系统内存"]
    E --> F["SSD 磁盘存储"]
```

| 存储层级 | 访问速度 | 容量 |
|---|---|---|
| CPU 寄存器 | 极快 | 极小 |
| L1 Cache | 非常快 | 小 |
| L2 Cache | 快 | 较小 |
| L3 Cache | 较快 | 较大 |
| RAM | 相对较慢 | 大 |
| SSD | 慢 | 非常大 |

CPU 从内存读取数据时，通常会以 Cache Line（缓存行）为单位读取。

常见平台的缓存行大小为 64 字节，实际大小与硬件架构有关。

---

## 7.2 Cache Hit 和 Cache Miss

| 名词 | 中文解释 |
|---|---|
| Cache Hit | 缓存命中，需要的数据已经存在于缓存中 |
| Cache Miss | 缓存未命中，需要访问更低一级存储 |
| Temporal Locality | 时间局部性，刚访问的数据很可能再次被访问 |
| Spatial Locality | 空间局部性，相邻数据很可能被连续访问 |
| Prefetch | 预取，提前将可能访问的数据加载到缓存 |

假设一个 `float` 占用 4 字节，一条 64 字节缓存行可以容纳 16 个 `float`。

连续遍历数组时，一次缓存行读取能够为接下来多次访问提供数据。

---

## 7.3 连续内存和离散内存的区别

### 方式一：大量指针对象

```cpp
TArray<FMonsterData*> Monsters;

for (FMonsterData* Monster : Monsters)
{
    Monster->Position += Monster->Velocity * DeltaTime;
}
```

虽然数组中的指针连续存储，但每个 `FMonsterData` 对象可能分散在不同内存区域。

CPU 需要：

1. 读取数组中的指针。
2. 根据指针找到对象地址。
3. 读取对象数据。
4. 执行计算。

这会增加指针追踪（Pointer Chasing）和缓存未命中的风险。

### 方式二：连续结构体数组

```cpp
TArray<FMonsterData> Monsters;

for (FMonsterData& Monster : Monsters)
{
    Monster.Position += Monster.Velocity * DeltaTime;
}
```

结构体数据直接连续存储，更适合批量顺序访问。

| 对比 | 指针数组 | 结构体数组 |
|---|---|---|
| 实际对象连续性 | 不一定连续 | 连续 |
| 指针间接寻址 | 有 | 少 |
| 缓存利用率 | 可能较低 | 通常较高 |
| 独立对象地址稳定性 | 较好 | 扩容时可能失效 |
| 独立动态分配 | 可能很多 | 通常较少 |
| 批量计算 | 一般 | 更适合 |

在大量怪物、弹幕、Buff、群体 AI 等系统中，这类优化经常具有较高价值。

---

# 八、AoS 与 SoA 数据布局优化

**面试频率：★★★★★**

这是数据导向设计（Data-Oriented Design）的核心知识点。

## 8.1 AoS（Array of Structures，结构体数组）

```cpp
struct FMonsterData
{
    FVector3f Position;      // 位置，12字节
    FVector3f Velocity;      // 速度，12字节

    float HP;                // 血量
    float MaxHP;             // 最大血量

    int32 MonsterID;         // 怪物ID
    int32 State;             // 状态
};

TArray<FMonsterData> Monsters;
```

内存排列方式：

| 怪物 | 数据内容 |
|---|---|
| Monster 1 | Position、Velocity、HP、MaxHP、ID、State |
| Monster 2 | Position、Velocity、HP、MaxHP、ID、State |
| Monster 3 | Position、Velocity、HP、MaxHP、ID、State |

假设现在只需要更新怪物血量。

```cpp
for (FMonsterData& Monster : Monsters)
{
    Monster.HP -= Damage;
}
```

CPU 读取缓存行时，也会带入相邻的位置、速度等数据。

其中部分数据在本次计算中并不会被使用。

---

## 8.2 SoA（Structure of Arrays，数组结构体）

```cpp
struct FMonsterDataContainer
{
    TArray<FVector3f> Positions;     // 所有怪物位置
    TArray<FVector3f> Velocities;    // 所有怪物速度

    TArray<float> HPs;               // 所有怪物血量
    TArray<float> MaxHPs;            // 所有怪物最大血量

    TArray<int32> IDs;               // 所有怪物ID
    TArray<int32> States;            // 所有怪物状态
};
```

内存排列方式：

| 数组 | 元素排列 |
|---|---|
| Positions | P1、P2、P3、P4…… |
| Velocities | V1、V2、V3、V4…… |
| HPs | HP1、HP2、HP3、HP4…… |
| States | S1、S2、S3、S4…… |

更新血量：

```cpp
for (float& HP : MonsterData.HPs)
{
    HP -= Damage;
}
```

此时血量数据连续存储，CPU 可以更加高效地访问。

### 举例计算

假设：

- 每个怪物结构体占用 40 字节。
- 血量占用 4 字节。
- 总共有 10000 个怪物。
- 当前只更新血量。

| 数据布局 | 遍历覆盖的数据范围 |
|---|---:|
| AoS | 约 400 KB |
| SoA | 约 40 KB |

SoA 能够显著减少本次遍历需要覆盖的内存范围。实际性能提升还受到缓存、编译器优化、CPU 架构等因素影响。

---

## 8.3 AoS 和 SoA 如何选择

| 对比 | AoS | SoA |
|---|---|---|
| 代码可读性 | 高 | 相对较低 |
| 单个对象完整访问 | 方便 | 较复杂 |
| 大量同字段计算 | 一般 | 优秀 |
| SIMD 向量化 | 相对困难 | 更容易 |
| 数据管理 | 简单 | 需要维护索引一致性 |
| 适用场景 | 玩家、Boss、复杂角色 | 弹幕、群体怪物、大量属性计算 |

实际项目中还可以使用冷热数据分离。

```cpp
// 热数据，每帧都可能访问
struct FMonsterHotData
{
    FVector3f Position;
    FVector3f Velocity;

    float HP;
    int32 State;
};

// 冷数据，低频访问
struct FMonsterColdData
{
    FString MonsterName;

    int32 DropID;
    int32 ConfigID;

    TArray<int32> SkillIDs;
};
```

移动计算只遍历热数据，避免怪物名称、掉落配置和技能列表进入高频计算路径。

UE5 的 MassEntity 也是理解数据导向设计、批量处理和数据分块管理的重要参考。

---

# 九、内存对齐优化

**面试频率：★★★★★**

## 9.1 什么是内存对齐

CPU 和编译器对不同类型数据的存储地址存在对齐要求。

编译器为了满足这些要求，会在结构体成员之间插入 Padding（填充字节）。

例如：

```cpp
struct FBadData
{
    bool bDead;       // 1字节
    int32 HP;         // 4字节
    bool bAttack;     // 1字节
    float Speed;      // 4字节
};
```

在常见 ABI、默认对齐规则下：

| 偏移地址 | 数据 | 大小 |
|---|---|---:|
| 0 | bDead | 1 B |
| 1～3 | 填充 | 3 B |
| 4～7 | HP | 4 B |
| 8 | bAttack | 1 B |
| 9～11 | 填充 | 3 B |
| 12～15 | Speed | 4 B |

实际数据只有 10 字节，结构体却占用了 16 字节。

---

## 9.2 调整成员顺序

```cpp
struct FGoodData
{
    int32 HP;         // 4字节
    float Speed;      // 4字节

    bool bDead;       // 1字节
    bool bAttack;     // 1字节
};
```

| 偏移地址 | 数据 | 大小 |
|---|---|---:|
| 0～3 | HP | 4 B |
| 4～7 | Speed | 4 B |
| 8 | bDead | 1 B |
| 9 | bAttack | 1 B |
| 10～11 | 尾部填充 | 2 B |

优化后通常只需要 12 字节。

| 对象数量 | 优化前 | 优化后 |
|---|---:|---:|
| 1000 | 16 KB | 12 KB |
| 100000 | 1.6 MB | 1.2 MB |
| 1000000 | 16 MB | 12 MB |

可以使用代码检查：

```cpp
UE_LOG(LogTemp, Warning,
    TEXT("BadData Size = %llu"),
    static_cast<uint64>(sizeof(FBadData)));

UE_LOG(LogTemp, Warning,
    TEXT("GoodData Size = %llu"),
    static_cast<uint64>(sizeof(FGoodData)));
```

### 优化原则

- 将对齐要求相近的变量放在一起。
- 通常优先排列对齐要求较大的成员。
- 高频访问的数据尽可能靠近。
- 使用 `sizeof` 和 `alignof` 检查实际布局。
- 不要随意使用 `#pragma pack(1)` 强制取消正常对齐。

强制紧凑排列有可能增加非对齐访问成本，甚至引入平台兼容问题。

---

## 9.3 UE5 中 FVector 的内存问题

UE5 引入了 LWC（Large World Coordinates，大世界坐标）。

UE5 常见向量类型：

| 类型 | 单个分量 | 通常大小 |
|---|---|---:|
| FVector3f | float | 12 B |
| FVector3d | double | 24 B |
| FVector | UE5 默认 double | 24 B |
| FVector2f | float | 8 B |
| FVector2D | UE5 默认 double | 16 B |
| FTransform3f | float 版本 | 通常 48 B |
| FTransform | double 版本 | 通常 96 B |

实际大小以目标平台的 `sizeof` 为准。

例如存储 100 万个向量：

| 类型 | 占用 |
|---|---:|
| FVector | 24 MB |
| FVector3f | 12 MB |

对于以下数据，在计算精度允许的情况下，可以考虑使用浮点版本：

- 局部空间位置。
- 大量粒子数据。
- 相对坐标。
- 弹幕速度。
- 大量临时方向向量。
- 部分群体模拟数据。

大世界中的绝对世界坐标需要考虑浮点精度，不能为了节省内存直接全部替换成 `FVector3f`。

---

## 9.4 bool 与位标记优化

假设角色有十几个状态：

```cpp
bool bDead;
bool bAttack;
bool bStun;
bool bInvincible;
bool bInAir;
bool bDodge;
bool bBlock;
bool bFrozen;
```

普通 C++ 的这些独立 `bool` 成员通常需要 8 字节。

可以考虑使用位标记。

```cpp
enum class ECombatState : uint8
{
    None       = 0,
    Dead       = 1 << 0,
    Attack     = 1 << 1,
    Stun       = 1 << 2,
    Invincible = 1 << 3,
    InAir      = 1 << 4,
    Dodge      = 1 << 5,
    Block      = 1 << 6,
    Frozen     = 1 << 7
};

ENUM_CLASS_FLAGS(ECombatState);
```

使用：

```cpp
ECombatState State = ECombatState::None;

// 添加无敌状态
State |= ECombatState::Invincible;

// 判断是否处于无敌状态
if (EnumHasAnyFlags(State, ECombatState::Invincible))
{
    // 忽略伤害
}

// 移除无敌状态
State &= ~ECombatState::Invincible;
```

8 个独立的二值状态可以存储到一个 `uint8` 中。

对于大量怪物的简单高频状态非常有用。

如果涉及 GAS 状态计数、多个来源叠加、网络复制和复杂状态关系，则还需要考虑 GameplayTag 等系统提供的语义。

---

# 十、TArray 容器内存优化

**面试频率：★★★★★**

这是 UE 客户端开发中最常用、最容易直接落地的优化。

## 10.1 TArray 底层结构

简化理解：

```cpp
template<typename T>
class TArray
{
    T* Data;        // 元素数据地址
    int32 Num;      // 当前元素数量
    int32 Max;      // 当前可容纳的元素数量
};
```

实际引擎通过分配策略等机制管理底层数据。

例如：

```cpp
TArray<int32> Values;

Values.Reserve(100);

Values.Add(1);
Values.Add(2);
Values.Add(3);
```

此时：

| 属性 | 数值 |
|---|---:|
| Num() | 3 |
| Max() | 至少 100 |
| 实际有效元素 | 3 |
| 空闲容量 | 至少 97 |

`Reserve()` 负责预留容量，不会创建对应数量的有效元素。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TArray/Reserve?utm_source=chatgpt.com)

---

## 10.2 为什么数组扩容会影响性能

```cpp
TArray<int32> Values;

for (int32 i = 0; i < 10000; ++i)
{
    Values.Add(i);
}
```

当数组容量不足时，可能发生：

```mermaid
flowchart TD
    A["Add 新元素"] --> B{"Num 是否达到 Max"}
    B -->|否| C["直接构造新元素"]
    B -->|是| D["计算更大的容量"]
    D --> E["重新分配缓冲区"]
    E --> F["必要时迁移原有数据"]
    F --> G["更新数据地址和容量"]
    G --> C
```

可能产生：

- 动态分配开销。
- 数据迁移和复制。
- 缓存失效。
- 临时内存峰值。
- 原有指针、引用和迭代器失效。

UE 会使用容量增长策略减少扩容次数，具体增长比例由分配器及引擎实现决定。

---

## 10.3 Reserve 预分配

```cpp
TArray<int32> Values;

// 提前申请足够的空间
Values.Reserve(10000);

for (int32 i = 0; i < 10000; ++i)
{
    Values.Add(i);
}
```

适用场景：

- 已知怪物数量。
- 已知技能配置数量。
- 已知需要加载的资源数量。
- 可以预估碰撞检测结果上限。
- 批量生成伤害事件。

---

## 10.4 Reset、Empty、Shrink 的区别

这是非常常见的面试题。

| 方法 | 清除元素 | 保留原容量 | 主要作用 |
|---|---|---|---|
| Reset() | 是 | 通常保留 | 高频复用 |
| Empty() | 是 | 默认释放缓冲区 | 不再需要数据 |
| Empty(N) | 是 | 按指定容量调整 | 重设预留空间 |
| Shrink() | 否 | 尝试缩减 | 释放多余容量 |
| Reserve(N) | 否 | 不主动缩小 | 提前扩容 |
| SetNum(N) | 调整数量 | 可能调整 | 创建或销毁有效元素 |

其中 `Reset()` 默认保留已有分配。如果传入的预期容量超过现有容量，则可能重新分配。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TArray/Reset?utm_source=chatgpt.com)

### 错误示例

```cpp
void UCombatComponent::TickCombat()
{
    TArray<FHitResult> HitResults;

    // 每帧重新申请数组空间
    HitResults.Reserve(64);

    PerformWeaponTrace(HitResults);
}
```

虽然使用了 `Reserve`，但是数组在每次函数结束时都会析构。

下一帧仍然需要重新申请空间。

### 优化示例

```cpp
// CombatComponent.h

// 将临时数组作为组件成员进行复用
TArray<FHitResult> CachedHitResults;
```

```cpp
void UCombatComponent::BeginPlay()
{
    Super::BeginPlay();

    // 初始化时预分配
    CachedHitResults.Reserve(64);
}

void UCombatComponent::TickCombat()
{
    // 清除上帧结果，保留数组缓冲区
    CachedHitResults.Reset();

    PerformWeaponTrace(CachedHitResults);

    for (const FHitResult& Hit : CachedHitResults)
    {
        ProcessHit(Hit);
    }
}
```

这样可以避免大量重复分配。

当然，如果一次极端战斗导致数组扩容到 10000 个元素，之后一直只有几十个元素，应考虑在战斗结束等低频时机主动回收多余容量。

---

## 10.5 RemoveAt 和 RemoveAtSwap

假设当前数组为：

| 索引 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 元素 | A | B | C | D | E |

删除索引 1 的元素 B。

### RemoveAt

```cpp
Values.RemoveAt(1);
```

结果：

| 索引 | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 元素 | A | C | D | E |

需要移动后面的 C、D、E，保持原有顺序。

### RemoveAtSwap

```cpp
Values.RemoveAtSwap(
    1,
    1,
    EAllowShrinking::No
);
```

结果：

| 索引 | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 元素 | A | E | C | D |

直接使用末尾元素 E 填补空缺。

| 对比 | RemoveAt | RemoveAtSwap |
|---|---|---|
| 保持顺序 | 是 | 否 |
| 删除单个已知索引 | 最坏 O(n) | 不缩容时通常 O(1) |
| 数据移动 | 可能大量移动 | 通常只移动末尾元素 |
| 高频删除 | 视情况使用 | 更适合 |

刚才代码中的 `EAllowShrinking::No` 用于避免高频删除过程中反复缩容。部分较早 UE5 版本使用布尔参数。

适合：

- 怪物列表。
- 子弹列表。
- 临时命中列表。
- 无顺序要求的 Buff 列表。
- 对象池空闲列表。

注意，如果其他地方记录了元素索引，交换删除后需要同步修正被移动元素的索引。

---

## 10.6 TInlineAllocator 内联分配器

适合数量少、频繁创建的小数组。

```cpp
TArray<int32, TInlineAllocator<8>> SkillIDs;
```

数组可以在容器内部直接容纳 8 个元素。

只有超过内联容量后，才需要额外动态分配并迁移数据。

```cpp
void CalculateTargets()
{
    // 大部分情况下命中目标不会超过8个
    TArray<AActor*, TInlineAllocator<8>> Targets;

    Targets.Add(TargetA);
    Targets.Add(TargetB);
}
```

| 对比 | 默认 TArray | TInlineAllocator |
|---|---|---|
| 少量元素动态分配 | 可能发生 | 内联容量内无需额外分配 |
| 容器本身大小 | 小 | 较大 |
| 超过预设数量 | 自动扩容 | 转为外部分配 |
| 适用场景 | 通用数组 | 高频、小规模临时数组 |

注意：

- 内联数据位于容器内部，容器在栈上时才相应位于栈上。
- 不适合给大量长期存在的对象设置很大的内联容量。
- 不同分配器的 TArray 是不同的 C++ 类型。
- UE 反射属性和部分引擎接口对自定义分配器存在限制。

---

## 10.7 如何查看 TArray 占用多少内存

```cpp
TArray<int32> Values;

Values.Reserve(1000);

UE_LOG(LogTemp, Warning,
    TEXT("Num=%d Max=%d Allocated=%llu"),
    Values.Num(),
    Values.Max(),
    static_cast<uint64>(Values.GetAllocatedSize()));
```

需要区分三个概念。

```cpp
sizeof(Values);
```

获得容器自身大小。

```cpp
Values.Num() * sizeof(int32);
```

获得有效元素的理论数据大小。

```cpp
Values.GetAllocatedSize();
```

获得容器自身直接分配的缓冲区大小。

对于 `TArray<FString>`，字符串内部额外分配的字符缓冲区不会自动全部统计进数组的 `GetAllocatedSize()`。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/TArray/GetAllocatedSize?utm_source=chatgpt.com)

---

# 十一、TArray、TMap、TSet 的内存优化

| 容器 | 底层特点 | 内存开销 | 适用场景 |
|---|---|---|---|
| TArray | 连续数组 | 较低 | 高频遍历 |
| TMap | 哈希表、键值对 | 较高 | 根据 Key 查找 |
| TSet | 哈希集合 | 较高 | 去重和查找 |
| TSparseArray | 稀疏数组 | 存在空洞管理开销 | 频繁增删、保留其他元素索引 |
| TBitArray | 位数组 | 很低 | 大量二值状态 |

## 11.1 为什么 TMap 比 TArray 更占内存

TMap 需要维护：

- Key。
- Value。
- 哈希桶。
- 哈希冲突相关索引。
- 稀疏存储及空闲位置管理信息。
- 预留容量。

因此，对于只有几个元素的集合，TArray 的线性查找可能比 TMap 更快，同时占用更少内存。

例如，一个角色只有 4～8 个技能槽位。

```cpp
TArray<FSkillSlot> SkillSlots;
```

如果槽位编号连续，可以直接通过索引访问：

```cpp
if (SkillSlots.IsValidIndex(SlotIndex))
{
    FSkillSlot& Slot = SkillSlots[SlotIndex];
}
```

没有必要为这种连续索引专门维护哈希表。

---

## 11.2 避免容器值拷贝

### 不推荐

```cpp
void ProcessMonsters(TArray<FMonsterData> Monsters)
{
    // 按值传递可能复制整个数组
}
```

### 推荐

```cpp
void ProcessMonsters(const TArray<FMonsterData>& Monsters)
{
    // 只读引用，不复制数组
}
```

遍历同理。

```cpp
// 每次迭代复制一个元素
for (FMonsterData Data : Monsters)
{
}
```

优化：

```cpp
// 使用只读引用
for (const FMonsterData& Data : Monsters)
{
}
```

需要修改元素时：

```cpp
for (FMonsterData& Data : Monsters)
{
    Data.HP -= 10.0f;
}
```

对于明确需要转移所有权的临时数组，可以考虑：

```cpp
CachedData = MoveTemp(TempData);
```

普通兼容分配器下，移动操作通常可以转移底层缓冲区，避免复制全部元素。

---

# 十二、对象池优化（Object Pool）

**面试频率：★★★★★**

动作游戏中非常重要的优化方式。

## 12.1 为什么 SpawnActor 和 Destroy 比较耗时

创建一个 Actor，可能涉及：

1. UObject 内存分配。
2. 对象初始化。
3. 从 CDO 初始化默认属性。
4. 创建组件。
5. 执行构造脚本。
6. 组件注册。
7. 创建物理状态。
8. 创建渲染状态。
9. BeginPlay。
10. 网络相关初始化。

销毁时还需要：

- 停止业务逻辑。
- 注销组件。
- 清理物理状态和渲染状态。
- 清理引用。
- 等待后续垃圾回收等流程。

因此，高频创建、销毁复杂 Actor 可能同时给 CPU、内存分配和 GC 带来压力。

Epic 也将对象池列为降低高频对象创建和销毁成本的重要措施。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-memory-and-cpu-performance-considerations-in-unreal-engine?utm_source=chatgpt.com)

---

## 12.2 对象池基本原理

```mermaid
flowchart TD
    A["初始化对象池"] --> B["预创建部分对象"]
    B --> C["空闲对象列表"]
    C --> D["技能请求对象"]
    D --> E{"存在空闲对象"}
    E -->|是| F["取出并重置状态"]
    E -->|否| G["按容量策略扩容"]
    G --> F
    F --> H["激活并使用"]
    H --> I["使用结束"]
    I --> J["清理状态并停用"]
    J --> C
```

---

## 12.3 UE5 对象池 C++ 示例

以下是一个本地非复制投射物的简化对象池示例。

```cpp
// 空闲子弹列表
UPROPERTY(Transient)
TArray<TObjectPtr<AProjectile>> FreeProjectiles;

// 对象池管理的全部子弹
UPROPERTY(Transient)
TArray<TObjectPtr<AProjectile>> AllProjectiles;

// 最大池容量
int32 MaxPoolSize = 200;
```

### 获取对象

```cpp
AProjectile* UProjectilePool::AcquireProjectile(
    const FTransform& SpawnTransform)
{
    AProjectile* Projectile = nullptr;

    // 优先复用已有对象
    while (!FreeProjectiles.IsEmpty())
    {
        Projectile = FreeProjectiles.Pop(
            EAllowShrinking::No);

        if (IsValid(Projectile))
        {
            break;
        }

        Projectile = nullptr;
    }

    // 没有可用对象时，按需创建
    if (!Projectile)
    {
        AllProjectiles.RemoveAllSwap(
            [](const TObjectPtr<AProjectile>& Item)
            {
                return !IsValid(Item.Get());
            },
            EAllowShrinking::No);

        if (AllProjectiles.Num() >= MaxPoolSize)
        {
            return nullptr;
        }

        Projectile = GetWorld()->SpawnActor<AProjectile>(
            ProjectileClass,
            SpawnTransform);

        if (!Projectile)
        {
            return nullptr;
        }

        AllProjectiles.Add(Projectile);
    }

    // 重新激活，业务函数负责完整恢复状态
    Projectile->ActivateFromPool(SpawnTransform);

    return Projectile;
}
```

### 回收对象

```cpp
void UProjectilePool::ReleaseProjectile(
    AProjectile* Projectile)
{
    if (!IsValid(Projectile))
    {
        return;
    }

    // 防止重复归还或者归还其他池的对象
    if (!AllProjectiles.Contains(Projectile) ||
        Projectile->IsInPool())
    {
        return;
    }

    // 清理子弹状态
    Projectile->DeactivateToPool();

    // 重新加入空闲列表
    FreeProjectiles.Add(Projectile);
}
```

### 子弹停用

```cpp
void AProjectile::DeactivateToPool()
{
    bInPool = true;

    // 关闭显示
    SetActorHiddenInGame(true);

    // 关闭碰撞
    SetActorEnableCollision(false);

    // 停止Actor Tick
    SetActorTickEnabled(false);

    // 停止移动
    if (ProjectileMovement)
    {
        ProjectileMovement->StopMovementImmediately();
        ProjectileMovement->Deactivate();
    }

    // 清理绑定到当前对象的定时器
    GetWorldTimerManager().ClearAllTimersForObject(this);

    // 清理上一次发射来源
    SetOwner(nullptr);
    SetInstigator(nullptr);

    // 消除自动销毁倒计时
    SetLifeSpan(0.0f);

    // 清除之前命中的目标
    HitActors.Reset();
}
```

以上省略了类声明、池初始化、激活函数和项目特有的组件处理逻辑。

---

## 12.4 对象池需要重置哪些数据

| 数据 | 是否需要处理 |
|---|---|
| Actor Transform | 需要 |
| Actor Tick | 需要 |
| Component Tick | 需要 |
| 碰撞状态 | 需要 |
| 移动速度 | 需要 |
| 移动组件 UpdatedComponent | 根据情况恢复 |
| Timer | 需要 |
| Delegate 委托 | 防止残留和重复绑定 |
| Owner / Instigator | 需要 |
| 已命中目标列表 | 需要 |
| Niagara 特效状态 | 需要 |
| 音频播放 | 需要 |
| GAS Buff 和状态 | 根据业务清理 |
| 异步任务和回调 | 取消或隔离旧请求 |

尤其需要注意，`SetActorTickEnabled(false)` 并不会自动关闭所有独立组件的 Tick。

---

## 12.5 哪些对象适合使用对象池

| 对象 | 推荐程度 |
|---|---|
| 高频子弹 | ★★★★★ |
| 伤害飘字 | ★★★★★ |
| 技能特效 | ★★★★★ |
| 命中特效 | ★★★★★ |
| 弹壳和碎片 | ★★★★★ |
| 大量普通小怪 | ★★★★ |
| UI 列表元素 | ★★★★★ |
| Boss | 根据创建成本和复用频率决定 |
| 主角 | 通常不需要通用对象池 |
| 复杂网络复制 Actor | 需要专门设计 |

### 对象池的缺点

对象池通过增加一定的常驻内存，换取更低的创建、销毁和分配开销。

如果一场战斗最多需要 100 个子弹，却预创建了 10000 个，就可能造成严重浪费。

商业项目通常需要：

- 初始容量。
- 最大容量。
- 动态扩容。
- 空闲超时回收。
- 场景切换清理。
- 高水位统计。
- 不同平台差异化配置。

对于纯逻辑弹幕，还可以直接使用连续结构体数组进行批量模拟，进一步减少 Actor 和 Component 成本。

---

# 十三、UObject 内存优化

**面试频率：★★★★★**

## 13.1 为什么 UObject 比普通结构体重

UObject 需要支持：

- 反射系统。
- 对象类型信息。
- UObject 全局对象管理。
- GC 垃圾回收。
- 对象名称。
- Outer 所属关系。
- 对象标记。
- 序列化。

因此，不应该将所有游戏数据都设计为 UObject。

例如，伤害事件：

```cpp
UCLASS()
class UDamageEventData : public UObject
{
    GENERATED_BODY()

public:

    float Damage;

    bool bCritical;

    FVector HitPosition;
};
```

如果每次攻击、每次命中都创建一个 UObject，战斗过程中可能产生大量小对象。

更轻量的设计：

```cpp
USTRUCT(BlueprintType)
struct FDamageEventData
{
    GENERATED_BODY()

    UPROPERTY()
    float Damage = 0.0f;

    UPROPERTY()
    bool bCritical = false;

    UPROPERTY()
    FVector HitPosition = FVector::ZeroVector;

    // 弱引用，不阻止目标被正常回收
    UPROPERTY()
    TWeakObjectPtr<AActor> Target;
};
```

使用连续数组管理：

```cpp
TArray<FDamageEventData> DamageEvents;

DamageEvents.Reserve(256);
```

### UObject 和 USTRUCT 的选择

| 对比 | UObject | USTRUCT |
|---|---|---|
| 可独立参与 UObject GC | 是 | 否 |
| 可以作为值直接连续存储 | 通常存储对象指针 | 是 |
| 独立对象管理成本 | 较高 | 较低 |
| 蓝图支持 | 支持 | 支持 |
| 独立身份和生命周期 | 强 | 通常依附于所属数据 |
| 适合 | 复杂行为对象 | 高频纯数据 |

注意，USTRUCT 中的 UObject 引用仍然需要通过反射可达的成员、容器或其他正确的引用收集方式，才能被 GC 正确识别。

---

# 十四、UE5 GC 垃圾回收优化

**面试频率：★★★★★**

## 14.1 GC 的基本原理

UE 的 UObject 垃圾回收主要基于可达性分析（Reachability Analysis）。

```mermaid
flowchart TD
    A["GC Root 根对象"] --> B["GameInstance"]
    A --> C["World"]
    B --> D["角色资源管理器"]
    D --> E["角色资源"]
    C --> F["场景 Actor"]
    F --> G["Actor Component"]
    H["无外部可达引用的对象 A"] --> I["对象 B"]
    I --> H
    H -.-> J["可以被 GC 回收"]
    I -.-> J
```

基本过程：

1. 找到根对象及其他被引擎保活的对象。
2. 遍历可被 GC 识别的对象引用。
3. 标记所有可达对象。
4. 找出不可达对象。
5. 执行销毁和内存清理流程。

---

## 14.2 为什么 GC 会造成卡顿

假设当前存在：

- 10000 个怪物相关 UObject。
- 50000 个组件。
- 大量 GameplayAbility。
- 大量 UI 对象。
- 大量动态材质实例。
- 大量临时技能对象。

GC 可能花费较多时间进行：

- UObject 可达性分析。
- 引用遍历。
- 不可达对象收集。
- BeginDestroy。
- FinishDestroy。
- 内存回收。

当这些工作集中发生时，就可能导致明显的帧时间尖峰。

例如：

| 帧 | 耗时 |
|---|---:|
| 第 1 帧 | 13 ms |
| 第 2 帧 | 15 ms |
| 第 3 帧 | 14 ms |
| 第 4 帧，发生 GC | 52 ms |
| 第 5 帧 | 14 ms |

虽然平均帧率看起来不错，但是玩家仍然能够明显感受到卡顿。

---

## 14.3 GC 优化方案

### 方案一：减少 UObject 总数量

- 纯数据使用 USTRUCT。
- 大量简单子弹使用数据驱动模拟。
- 减少没有必要的 ActorComponent。
- 避免每个 Buff 都创建多个独立 UObject。
- 减少高频临时 UObject 创建。

### 方案二：对象池复用

减少 UObject 高频创建和销毁。

需要注意，池中保留的 UObject 依然可能参与 GC 引用分析，因此对象池容量仍然需要限制。

### 方案三：选择合适的 GC 时机

适合在以下阶段评估主动 GC：

- Loading 界面。
- 大型副本结束。
- 返回主城。
- 大批量资源卸载完成。
- 即将进行高峰值加载之前。

```cpp
#include "UObject/UObjectGlobals.h"

// 仅在明确需要的低频时机调用
CollectGarbage(RF_NoFlags);
```

主动 GC 本身可能造成卡顿，应该通过性能分析决定是否使用。Epic 也建议优先依赖自动 GC，将手动回收用于能够容忍卡顿的阶段或经测试存在内存峰值风险的场景。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-memory-and-cpu-performance-considerations-in-unreal-engine?utm_source=chatgpt.com)

### 方案四：GC Cluster（垃圾回收簇）

将存在密切引用关系的一组 UObject 组织为一个 GC Cluster。

普通情况下，GC 可能需要分别分析大量对象的引用关系。

启用簇机制后，在适用的情况下，可以将一组对象作为整体进行部分可达性处理，减少重复遍历成本。

优点：

- 降低部分可达性分析开销。
- 适合生命周期接近、引用关系密集的对象群。

缺点：

- 一个对象被保活可能导致整个簇继续存活。
- 大型对象簇集中释放也可能产生峰值。
- 需要评估资源生命周期是否适合聚类。

### 方案五：Incremental GC（增量垃圾回收）

传统的一次性可达性分析可能在某一帧集中执行。

增量可达性分析尝试将工作拆分到多帧。

| 帧 | 集中分析示意 | 分帧分析示意 |
|---|---:|---:|
| 第 1 帧 | 20 ms | 5 ms |
| 第 2 帧 | 0 ms | 5 ms |
| 第 3 帧 | 0 ms | 5 ms |
| 第 4 帧 | 0 ms | 5 ms |

UE 增量可达性分析依赖 `TObjectPtr` 等机制跟踪分析期间发生的引用修改。

Epic 目前的相关文档仍将这一功能标记为 Experimental（实验性功能），时间限制属于软限制，商业项目需要检查具体引擎分支、引用写入方式及多线程兼容性。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/incremental-garbage-collection-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 十五、资源引用导致的内存问题

**面试频率：★★★★★**

这是 UE 大型商业项目非常容易出现的内存问题。

## 15.1 硬引用（Hard Reference）

```cpp
UPROPERTY(EditDefaultsOnly)
TObjectPtr<UAnimMontage> AttackMontage;

UPROPERTY(EditDefaultsOnly)
TObjectPtr<UNiagaraSystem> AttackEffect;

UPROPERTY(EditDefaultsOnly)
TObjectPtr<USoundBase> AttackSound;
```

当这些属性在资产中被配置为直接资源引用时，加载所属资产可能同时加载它依赖的其他资产。

假设一个技能配置表包含全部角色。

```mermaid
flowchart TD
    A["GameInstance"] --> B["所有角色技能配置"]
    B --> C["角色 A"]
    B --> D["角色 B"]
    B --> E["角色 C"]
    C --> F["动画、特效、音效"]
    D --> G["动画、特效、音效"]
    E --> H["动画、特效、音效"]
```

即使玩家当前只使用角色 A，也可能将角色 B、角色 C 的资源一起加载。

假设有 50 个角色，每个角色独占资源 100 MB。

\[
50\times100MB=5000MB
\]

理论上可能产生约 5 GB 的资源需求，实际还需要考虑共享资源、流送和平台压缩等因素。

---

## 15.2 软引用（Soft Reference）

```cpp
USTRUCT(BlueprintType)
struct FSkillConfig
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere)
    int32 SkillID = 0;

    // 动画资源软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UAnimMontage> AttackMontage;

    // 特效资源软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UNiagaraSystem> AttackEffect;

    // 音效资源软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<USoundBase> AttackSound;
};
```

软引用可以记录资源路径，允许资源延迟加载，同时不会仅凭该软引用阻止已经加载的对象被 GC 回收。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

优化后：

```mermaid
flowchart TD
    A["GameInstance"] --> B["轻量技能配置"]
    B --> C["角色 A 资源路径"]
    B --> D["角色 B 资源路径"]
    B --> E["角色 C 资源路径"]
    C --> F["当前使用角色 A"]
    F --> G["异步加载动画、特效、音效"]
    D -.-> H["尚未请求加载"]
    E -.-> I["尚未请求加载"]
```

---

## 15.3 UE 常用指针和内存关系

| 类型 | 作用 | 是否保活 UObject |
|---|---|---|
| `UObject*` 裸指针 | 临时访问 | 未被 GC 跟踪时不保活 |
| `UPROPERTY TObjectPtr<T>` | UE 对象强引用 | 是，前提是持有者可达 |
| `TWeakObjectPtr<T>` | 弱引用 | 否 |
| `TSoftObjectPtr<T>` | 资源软引用 | 否 |
| `TSoftClassPtr<T>` | 类资源软引用 | 否 |
| `TStrongObjectPtr<T>` | 显式保活 UObject | 是 |
| `TSharedPtr<T>` | 普通 C++ 共享所有权 | 不用于管理 UObject 生命周期 |
| `TUniquePtr<T>` | 普通 C++ 独占所有权 | 不用于管理 UObject 生命周期 |

### 高频面试问题：软引用和弱引用有什么区别？

| 对比 | TSoftObjectPtr | TWeakObjectPtr |
|---|---|---|
| 主要作用 | 资源引用与延迟加载 | 安全观察现有对象 |
| 保存资源路径 | 是 | 否 |
| 支持根据引用重新加载资产 | 是 | 否 |
| 阻止 GC | 否 | 否 |
| 常用场景 | 技能动画、特效、角色模型 | 攻击目标、临时 Actor 引用 |

---

# 十六、异步资源加载与卸载优化

## 16.1 同步加载的问题

```cpp
UAnimMontage* Montage =
    Config.AttackMontage.LoadSynchronous();
```

如果资源尚未加载，可能需要执行：

- 磁盘读取。
- 数据解压。
- UObject 创建。
- 反序列化。
- PostLoad。
- 渲染资源初始化。

在战斗过程中执行同步加载，可能直接产生卡顿。

---

## 16.2 异步加载

```cpp
#include "Engine/AssetManager.h"
#include "Engine/StreamableManager.h"
```

成员变量：

```cpp
// 保存加载句柄
TSharedPtr<FStreamableHandle> SkillLoadHandle;

// 加载完成后用于实际使用的强引用
UPROPERTY(Transient)
TObjectPtr<UAnimMontage> LoadedMontage;
```

加载：

```cpp
void UCombatComponent::LoadSkillMontage(
    TSoftObjectPtr<UAnimMontage> MontageAsset)
{
    // 取消旧请求，避免旧回调覆盖新状态
    if (SkillLoadHandle.IsValid())
    {
        SkillLoadHandle->CancelHandle();
        SkillLoadHandle.Reset();
    }

    LoadedMontage = nullptr;

    if (MontageAsset.IsNull())
    {
        return;
    }

    FStreamableManager& Manager =
        UAssetManager::GetStreamableManager();

    SkillLoadHandle = Manager.RequestAsyncLoad(
        MontageAsset.ToSoftObjectPath(),

        FStreamableDelegate::CreateWeakLambda(
            this,
            [this, MontageAsset]()
            {
                // 加载完成后获取对象
                LoadedMontage = MontageAsset.Get();

                if (LoadedMontage)
                {
                    // 技能资源准备完成
                    OnSkillResourceReady();
                }
            }
        )
    );
}
```

卸载：

```cpp
void UCombatComponent::UnloadSkillMontage()
{
    // 清除业务强引用
    LoadedMontage = nullptr;

    if (SkillLoadHandle.IsValid())
    {
        if (SkillLoadHandle->HasLoadCompleted())
        {
            SkillLoadHandle->ReleaseHandle();
        }
        else
        {
            SkillLoadHandle->CancelHandle();
        }

        SkillLoadHandle.Reset();
    }
}
```

这是单个资源槽位的简化示例。商业项目还需要处理共享资源、多请求、失败重试、角色切换和资源预热。

---

## 16.3 为什么释放 Handle 之后内存没有下降

这是非常高频的项目问题。

```cpp
SkillLoadHandle->ReleaseHandle();
SkillLoadHandle.Reset();
```

说明当前加载句柄不再要求保留对应资源。

资源真正释放还需要满足：

1. 没有其他强引用。
2. 没有其他有效加载句柄继续保活资源。
3. AssetManager 没有继续持有相关加载状态。
4. 没有 CDO、组件、UI 或缓存间接引用。
5. GC 已经执行相应的回收流程。
6. 渲染线程完成相关资源释放。
7. 分配器决定是否将空闲内存归还操作系统。

`ReleaseHandle()` 的职责是通知流送系统当前句柄不再需要资源，不能保证调用后立刻回收全部内存。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/FStreamableHandle/ReleaseHandle?utm_source=chatgpt.com)

---

# 十七、AssetManager 资源分组管理优化

针对大型动作游戏，建议按照生命周期管理资源。

| 资源组 | 加载时机 | 卸载时机 |
|---|---|---|
| 全局公共资源 | 游戏启动 | 游戏关闭 |
| 主角基础资源 | 登录或进入世界 | 角色退出 |
| 当前队伍资源 | 队伍确定 | 角色离队且不再需要 |
| 技能战斗资源 | 战斗前预加载 | 离开相关玩法 |
| Boss 资源 | 接近关卡或触发区域 | 离开副本 |
| 场景资源 | 接近对应区域 | 远离区域 |
| UI 资源 | 打开界面前 | 界面关闭或缓存到期 |
| 过场动画 | 播放前 | 播放结束后 |
| 角色预览资源 | 打开角色界面 | 关闭预览界面 |

UE 可以使用：

- UAssetManager。
- UPrimaryDataAsset。
- FPrimaryAssetId。
- Asset Bundle（资源包分组）。
- FStreamableManager。
- TSoftObjectPtr。
- TSoftClassPtr。

例如：

```cpp
UCLASS()
class UCharacterAssetData : public UPrimaryDataAsset
{
    GENERATED_BODY()

public:

    // 角色预览所需资源
    UPROPERTY(EditDefaultsOnly,
        meta = (AssetBundles = "Preview"))
    TSoftObjectPtr<UTexture2D> Portrait;

    // 战斗时所需模型
    UPROPERTY(EditDefaultsOnly,
        meta = (AssetBundles = "Combat"))
    TSoftObjectPtr<USkeletalMesh> CharacterMesh;

    // 战斗动画
    UPROPERTY(EditDefaultsOnly,
        meta = (AssetBundles = "Combat"))
    TSoftObjectPtr<UAnimMontage> AttackMontage;

    // 大招演出资源
    UPROPERTY(EditDefaultsOnly,
        meta = (AssetBundles = "Ultimate"))
    TSoftObjectPtr<UNiagaraSystem> UltimateEffect;
};
```

Asset Bundle 可以将同一个主资源中的不同软引用按用途分组，配合 AssetManager 实现选择性加载。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/asset-management-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

这样打开角色列表时，可以只加载头像及必要的展示资源。

进入战斗时，再预加载模型、动画、技能特效。

---

# 十八、纹理内存优化

**面试频率：★★★★★**

纹理通常是大型游戏显存占用的重要来源。

## 18.1 如何计算一张纹理占用多少内存

对于未压缩纹理：

\[
内存大小=宽度\times高度\times每像素字节数
\]

例如，一张 RGBA8 纹理。

- R 通道 8 bit。
- G 通道 8 bit。
- B 通道 8 bit。
- A 通道 8 bit。

总共 32 bit，也就是 4 字节。

一张 2048 × 2048 的纹理：

\[
2048\times2048\times4=16MiB
\]

### 不同尺寸纹理占用

| 分辨率 | RGBA8 无 Mipmap | 包含完整 Mipmap |
|---|---:|---:|
| 256 × 256 | 0.25 MiB | 0.33 MiB |
| 512 × 512 | 1 MiB | 1.33 MiB |
| 1024 × 1024 | 4 MiB | 5.33 MiB |
| 2048 × 2048 | 16 MiB | 21.33 MiB |
| 4096 × 4096 | 64 MiB | 85.33 MiB |

**纹理宽高分别降低一半，基础纹理内存通常减少 75%。**

---

## 18.2 Mipmap 为什么增加约 33% 的内存

假设原始纹理占用为 \(S\)。

每一级 Mipmap 的宽高都减半，面积变为原来的四分之一。

\[
S+\frac{S}{4}+\frac{S}{16}+\frac{S}{64}+\cdots
\]

根据等比数列求和：

\[
S_{total}\approx\frac{4}{3}S
\]

额外增加约 33.3%。

| Mip 等级 | 分辨率 | RGBA8 内存 |
|---|---|---:|
| Mip 0 | 2048 × 2048 | 16 MiB |
| Mip 1 | 1024 × 1024 | 4 MiB |
| Mip 2 | 512 × 512 | 1 MiB |
| Mip 3 | 256 × 256 | 0.25 MiB |
| Mip 4 | 128 × 128 | 0.0625 MiB |
| 后续等级 | 更小 | 约 0.021 MiB |

### 为什么增加内存还需要 Mipmap

- 降低远距离纹理采样带宽。
- 提高 GPU 纹理缓存命中率。
- 减少远距离闪烁和锯齿。
- 支持传统 Texture Streaming 按需加载不同精度的纹理。

完整 Mipmap 链增加了数据总量，但流送系统可以根据实际情况只保留其中一部分等级。

---

## 18.3 纹理压缩格式优化

以 2048 × 2048 纹理、只计算最高一级 Mip 的理论数据量为例。

| 格式 | 每像素平均位数 | 内存 | 常见用途 |
|---|---:|---:|---|
| RGBA8 | 32 bit | 16 MiB | 未压缩颜色 |
| BC1 / DXT1 | 4 bit | 2 MiB | 常规不透明颜色 |
| BC3 / DXT5 | 8 bit | 4 MiB | 带 Alpha 的颜色 |
| BC5 | 8 bit | 4 MiB | 双通道法线 |
| BC7 | 8 bit | 4 MiB | 高质量颜色 |
| ASTC 4×4 | 8 bit | 4 MiB | 移动端高质量纹理 |
| ASTC 6×6 | 约 3.56 bit | 约 1.78 MiB | 移动端常规纹理 |
| ASTC 8×8 | 2 bit | 1 MiB | 移动端低精度需求纹理 |

实际占用还受到块对齐、平台资源布局和 Mipmap 的影响。

纹理压缩格式的选择需要结合目标设备支持情况和视觉质量。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/texture-format-support-and-settings-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 18.4 纹理通道合并

可以将多个单通道数据存储到同一张纹理。

例如 ORM 纹理：

| 通道 | 存储内容 |
|---|---|
| R | Ambient Occlusion，环境光遮蔽 |
| G | Roughness，粗糙度 |
| B | Metallic，金属度 |

原本需要采样三张纹理，现在一次采样即可获得三个通道。

可能带来的收益：

- 减少纹理资源数量。
- 减少纹理采样次数。
- 降低部分材质计算成本。
- 在合适压缩格式下节省显存。

但需要保证这些数据适合同样的分辨率、UV、流送需求和压缩精度。

---

# 十九、Texture Streaming 纹理流送优化

## 19.1 基本原理

根据物体在屏幕中的大小、距离、可见性、纹理密度和当前内存预算，动态决定需要加载哪些 Mip 等级。

例如，一张 4096 × 4096 的纹理。

| 场景 | 当前需要的最高分辨率 |
|---|---|
| 角色贴近镜头 | 4096 |
| 角色正常战斗距离 | 2048 |
| 中远距离 | 1024 |
| 远距离 | 512 |
| 极远距离 | 256 |

实际流送选择由屏幕占比等因素共同决定。

```mermaid
flowchart TD
    A["计算物体屏幕占比和纹理需求"] --> B["确定目标 Mip"]
    B --> C["检查纹理流送预算"]
    C --> D{"预算是否充足"}
    D -->|是| E["加载目标 Mip"]
    D -->|否| F["调整资源优先级"]
    F --> G["降低部分纹理精度"]
    G --> E
    E --> H["更新 GPU 纹理资源"]
```

---

## 19.2 常用命令

```text
stat streaming
```

查看纹理流送状态。

```text
r.Streaming.PoolSize
```

查看纹理池预算。

```text
r.Streaming.PoolSize 1500
```

测试设置纹理池为 1500 MB。

```text
r.Streaming.MipBias 1
```

测试调整纹理 Mip 偏移。具体影响受到纹理类型及项目配置限制。

### stat streaming 主要指标

| 指标 | 中文含义 |
|---|---|
| Texture Pool | 纹理资源相关总预算 |
| Streaming Pool | 可用于流送纹理的预算 |
| Required Pool | 根据当前画面理想情况所需的 Mip 数据 |
| Wanted Mips | 目标数据中已经流送到位的部分 |
| NonStreaming Mips | 非流送分配所占用的内存 |
| Temporary Pool | 调整纹理 Mip 时使用的临时预算 |
| Cached Mips | 暂时保留但当前不再必须的 Mip 数据 |

这些指标之间存在包含和预算关系，不能直接全部相加。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/texture-streaming-metrics-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 19.3 Texture Streaming Pool Over Budget 怎么处理

出现类似警告：

```text
TEXTURE STREAMING POOL OVER 500 MiB BUDGET
```

说明当前纹理流送预算存在压力。

### 推荐排查顺序

1. 检查是否存在大量不必要的 4K、8K 纹理。
2. 检查纹理是否错误设置为 Never Stream。
3. 检查 UI 纹理是否过大。
4. 检查纹理压缩格式是否正确。
5. 检查是否大量强制驻留高等级 Mip。
6. 检查场景中是否存在超出预期的资源引用。
7. 检查非流送纹理和 Render Target 占用。
8. 根据目标平台实际剩余预算调整纹理池。

单纯调大 `r.Streaming.PoolSize` 可能消除警告，同时增加整机内存压力，甚至导致其他资源创建失败。

---

# 二十、模型内存优化

## 20.1 模型内存主要包含什么

| 数据 | 作用 |
|---|---|
| Position | 顶点位置 |
| Normal | 法线 |
| Tangent | 切线 |
| UV | 纹理坐标 |
| Vertex Color | 顶点颜色 |
| Index Buffer | 三角形顶点索引 |
| Bone Index | 骨骼索引 |
| Bone Weight | 骨骼权重 |
| Morph Target | 形变数据 |
| Collision | 碰撞数据 |
| LOD | 不同精度模型数据 |

假设一个模型：

- 100000 个顶点。
- 每个顶点平均占用 48 字节。
- 150000 个三角形。
- 每个索引使用 4 字节。

顶点缓冲：

\[
100000\times48=4.8MB
\]

索引缓冲：

\[
150000\times3\times4=1.8MB
\]

合计约 6.6 MB。

还没有计算骨骼、其他 LOD、碰撞和 CPU 侧数据。

---

## 20.2 常用模型内存优化方案

| 优化方法 | 原理 |
|---|---|
| 减少顶点数量 | 降低顶点缓冲大小 |
| 减少多余 UV 通道 | 减少每个顶点的数据 |
| 关闭不必要的高精度 UV | 降低 UV 数据精度 |
| 减少无用顶点颜色 | 降低额外顶点属性 |
| 减少骨骼影响数量 | 减少蒙皮权重数据 |
| 删除无用 Morph Target | 降低形变数据 |
| 简化碰撞 | 减少物理碰撞数据 |
| 关闭不必要的 Allow CPU Access | 允许释放部分 CPU 侧模型数据 |
| Mesh Streaming | 按需驻留相关模型数据 |
| 共享模型资源 | 避免重复资产 |

### 面试陷阱：增加 LOD 一定能减少内存吗？

不一定。

假设一个模型包含：

| LOD | 大小 |
|---|---:|
| LOD0 | 10 MB |
| LOD1 | 5 MB |
| LOD2 | 2 MB |
| LOD3 | 1 MB |

如果这些 LOD 全部驻留，模型数据合计为 18 MB。

LOD 可以降低远距离渲染和顶点处理开销。要降低实际驻留内存，还需要配合 LOD Streaming、平台裁剪或 Minimum LOD 等策略。

---

# 二十一、动画内存优化

动作游戏通常拥有大量：

- 普通攻击动画。
- 连招动画。
- 闪避动画。
- 受击动画。
- 技能动画。
- Boss 动画。
- 过场动画。
- 表情动画。

## 21.1 骨骼动画为什么占内存

骨骼动画可能需要记录：

- Translation，位移。
- Rotation，旋转。
- Scale，缩放。
- Animation Curve，动画曲线。

假设未压缩动画：

- 150 根骨骼。
- 30 FPS 采样。
- 动画长度 5 秒。
- 位移 12 字节。
- 旋转四元数 16 字节。
- 缩放 12 字节。

理论数据量：

\[
150\times30\times5\times(12+16+12)
\]

\[
=900000\text{ Bytes}
\]

约 879 KiB。

如果有 1000 个类似动画，未经压缩的数据量约为 858 MiB。

这是简化的原始采样估算，实际 Cook 后的动画通常会通过压缩、常量轨道处理等方式降低占用。

---

## 21.2 动画优化方案

| 优化方法 | 原理 |
|---|---|
| 动画压缩 | 降低轨道存储精度和冗余数据 |
| ACL | 使用动画压缩库降低数据量并兼顾解码性能 |
| 删除冗余关键帧 | 减少重复采样 |
| 常量轨道优化 | 不重复记录没有变化的变换数据 |
| 删除无用骨骼轨道 | 减少动画数据 |
| 删除无用曲线 | 减少动画曲线存储 |
| 按角色加载 | 避免加载全部角色动画 |
| 按武器加载 | 切换武器时加载对应动作集 |
| 共享通用动画 | 多个角色复用兼容资源 |
| 动画实例精简 | 减少每个角色的运行时状态 |

### 动作游戏需要特别注意

以下动画不能盲目降低精度：

- 武器挥砍动作。
- Root Motion 根运动。
- 弹反动作。
- 精准闪避动作。
- 手脚 IK 相关动作。
- 武器 Socket 参与攻击判定的动画。

例如，攻击检测依赖武器骨骼轨迹，如果动画压缩误差过大，可能造成武器位置偏差和命中判定异常。

动画压缩应该同时检查视觉误差、末端骨骼误差以及战斗逻辑误差。

---

# 二十二、渲染内存与 Render Target 优化

## 22.1 Render Target 为什么占用大量显存

UE 延迟渲染可能使用：

- SceneColor。
- SceneDepth。
- GBuffer。
- Velocity Buffer。
- Shadow Map。
- SSAO。
- SSR。
- 后处理缓冲。
- 时域历史缓冲。
- 自定义 SceneCapture 渲染目标。

假设一张 RGBA16F 格式的渲染目标，每个像素占用 8 字节。

| 分辨率 | 单张 Render Target 理论内存 |
|---|---:|
| 1280 × 720 | 7.03 MiB |
| 1920 × 1080 | 15.82 MiB |
| 2560 × 1440 | 28.13 MiB |
| 3840 × 2160 | 63.28 MiB |

如果同时存在 10 张 4K、RGBA16F 的独立缓冲：

\[
63.28\times10=632.8MiB
\]

实际项目中还会受到格式、采样数、资源别名、内存对齐、压缩和生命周期影响。

---

## 22.2 优化方法

### 方法一：降低不必要的分辨率

例如小地图：

```cpp
// 根据实际显示需求选择分辨率
RenderTarget->InitAutoFormat(512, 512);
```

如果小地图只在 UI 上显示 256 × 256，就需要评估是否有必要使用 2048 × 2048 的实时渲染目标。

### 方法二：选择合适的像素格式

| 格式 | 每像素大小 |
|---|---:|
| R8 | 1 B |
| RG8 | 2 B |
| RGBA8 | 4 B |
| R16F | 2 B |
| RG16F | 4 B |
| RGBA16F | 8 B |
| RGBA32F | 16 B |

例如，只存储一个遮罩值，通常不需要 RGBA32F。

### 方法三：复用临时渲染资源

UE5 的 RDG（Render Dependency Graph，渲染依赖图）可以分析资源在不同 Render Pass 中的使用生命周期。

```mermaid
flowchart TD
    A["Pass A 使用临时纹理 A"] --> B["Pass B 读取纹理 A"]
    B --> C["纹理 A 生命周期结束"]
    C --> D["Pass C 请求临时纹理 B"]
    D --> E["条件允许时复用底层内存"]
```

当两个资源的生命周期不重叠，并且满足平台和分配条件时，可以通过资源池或内存别名（Aliasing）降低峰值显存占用。

### 方法四：控制 SceneCapture2D

常见问题：

- 角色预览界面已经关闭，SceneCapture 仍在更新。
- 每个角色预览都创建独立的大尺寸 Render Target。
- 小地图每帧进行完整场景捕获。
- 多个隐藏 UI 持续持有渲染目标。

优化：

```cpp
SceneCapture->bCaptureEveryFrame = false;

SceneCapture->bCaptureOnMovement = false;

// 只在需要更新画面时主动捕获
SceneCapture->CaptureScene();
```

停止捕获主要降低渲染耗时。要降低内存占用，还要检查 Render Target 是否仍被引用或保留在资源池中。

---

# 二十三、内存峰值优化

**面试频率：★★★★★**

这是移动端大型游戏最需要重视的问题之一。

## 23.1 为什么切换场景容易 OOM

假设：

| 资源 | 内存 |
|---|---:|
| 全局公共资源 | 500 MB |
| 旧场景资源 | 1500 MB |
| 新场景资源 | 1800 MB |
| 加载解压临时缓存 | 400 MB |
| 其他临时资源 | 300 MB |

如果旧场景尚未卸载，新场景就开始完整加载：

\[
500+1500+1800+400+300=4500MB
\]

虽然新场景稳定运行时只需要约 2300 MB，但切换过程中可能达到 4500 MB。

这就是峰值内存（Peak Memory）。

---

## 23.2 不合理的场景加载流程

```mermaid
flowchart TD
    A["旧场景正常运行"] --> B["完整加载新场景"]
    B --> C["旧场景和新场景同时驻留"]
    C --> D["解压与创建渲染资源"]
    D --> E["内存峰值"]
    E --> F["旧场景开始卸载"]
    F --> G["GC 和资源释放"]
```

---

## 23.3 优化后的场景加载流程

```mermaid
flowchart TD
    A["进入 Loading 阶段"] --> B["停止旧场景业务逻辑"]
    B --> C["释放旧场景非必要资源"]
    C --> D["按需回收并确认释放进度"]
    D --> E["优先加载新场景核心资源"]
    E --> F["进入新场景"]
    F --> G["分批流送次要资源"]
```

| 阶段 | 优化前示意 | 优化后示意 |
|---|---:|---:|
| 旧场景运行 | 2000 MB | 2000 MB |
| 场景切换 | 3800 MB | 900 MB |
| 新场景加载 | 4500 MB | 2700 MB |
| 新场景稳定 | 2300 MB | 2300 MB |

对于无缝开放世界，旧场景和新场景通常必须部分重叠，需要通过流送范围、加载并发、优先级和卸载预算控制重叠规模。

### 特别注意

**异步加载同样可能导致内存峰值升高。**

因为异步加载可能同时存在：

- 压缩数据。
- 解压数据。
- 反序列化后的 UObject。
- CPU 侧资源数据。
- GPU 上传缓冲。
- GPU 最终资源。
- 尚未释放的旧资源。

所以异步加载还需要控制并发数量和临时内存预算。

---

# 二十四、内存泄漏及排查

**面试频率：★★★★★**

## 24.1 常见内存泄漏类型

| 类型 | 常见原因 |
|---|---|
| C++ 原生内存泄漏 | new 后没有 delete |
| FMemory 泄漏 | Malloc 后没有 Free |
| 智能指针循环引用 | 两个 TSharedPtr 相互持有 |
| UObject 意外常驻 | 长生命周期对象一直持有强引用 |
| 资源管理泄漏 | 加载句柄未释放 |
| 缓存增长 | TMap、TArray 不断添加数据 |
| 对象池增长 | 只扩容，不回收 |
| 委托和异步回调 | 闭包捕获强引用，生命周期异常 |
| UI 资源滞留 | Widget 被管理器持续引用 |
| 渲染资源滞留 | Render Target 或其他资源持续被引用 |

---

## 24.2 TSharedPtr 循环引用

```cpp
struct FB;

struct FA
{
    TSharedPtr<FB> B;
};

struct FB
{
    TSharedPtr<FA> A;
};
```

```cpp
TSharedPtr<FA> A = MakeShared<FA>();
TSharedPtr<FB> B = MakeShared<FB>();

A->B = B;
B->A = A;

A.Reset();
B.Reset();
```

即使外部引用被清除，两个对象依然互相持有，引用计数无法归零。

优化：

```cpp
struct FB
{
    // 使用弱引用打破循环
    TWeakPtr<FA> A;
};
```

使用时：

```cpp
if (TSharedPtr<FA> PinnedA = A.Pin())
{
    // 安全访问
}
```

---

## 24.3 UObject 循环引用一定会泄漏吗

**不会。**

例如：

```cpp
// 对象A
UPROPERTY()
TObjectPtr<UB> B;

// 对象B
UPROPERTY()
TObjectPtr<UA> A;
```

如果 A 和 B 相互引用，但从任何 GC Root 都不可达，UE 的可达性分析仍然能够将它们识别为垃圾。

| 内存管理机制 | 循环引用是否可能阻止释放 |
|---|---|
| TSharedPtr 引用计数 | 是 |
| UObject 可达性 GC | 单纯循环引用不会 |
| TWeakPtr | 不增加强引用计数 |
| TWeakObjectPtr | 不阻止 UObject GC |

这是引用计数和可达性垃圾回收的重要区别。

---

## 24.4 GameInstance 导致资源无法释放

例如：

```cpp
UCLASS()
class UMyGameInstance : public UGameInstance
{
    GENERATED_BODY()

public:

    UPROPERTY()
    TArray<TObjectPtr<UObject>> CachedResources;
};
```

如果每次进入副本都执行：

```cpp
CachedResources.Add(DungeonResource);
```

退出副本却没有清理。

由于 GameInstance 通常跨关卡存活，资源就可能一直保持可达。

```mermaid
flowchart TD
    A["GameInstance"] --> B["CachedResources"]
    B --> C["副本 A 资源"]
    B --> D["副本 B 资源"]
    B --> E["副本 C 资源"]
    C --> F["模型、动画、材质"]
    D --> G["模型、动画、材质"]
    E --> H["模型、动画、材质"]
```

即使执行 GC，这些仍然可达的资源也不会被正常回收。

优化思路：

- 将关卡资源放到生命周期更匹配的 WorldSubsystem。
- 退出副本时清理对应资源组。
- 释放不再需要的资源句柄。
- 观察性引用使用弱引用。
- 对长期缓存设置容量和淘汰策略。

---

# 二十五、UE5 内存分析工具详解

**面试频率：★★★★★**

商业项目优化需要先定位占用来源，再决定使用哪种技术。

## 25.1 常用命令汇总

| 命令 | 作用 |
|---|---|
| `stat memory` | 查看整体内存统计 |
| `stat RHI` | 查看图形硬件接口相关资源统计 |
| `stat streaming` | 查看纹理流送情况 |
| `stat game` | 查看游戏线程相关耗时 |
| `stat unit` | 查看主要线程及 GPU 帧时间 |
| `stat LLM` | 查看低层内存分类 |
| `stat LLMFULL` | 查看详细内存分类 |
| `memreport` | 导出内存报告 |
| `memreport -full` | 导出详细内存报告 |
| `obj list` | 查看当前 UObject |
| `obj list class=Texture2D` | 查看纹理对象 |
| `obj list class=StaticMesh` | 查看静态模型对象 |
| `obj list class=SkeletalMesh` | 查看骨骼模型对象 |
| `obj list class=AnimSequence` | 查看动画资源对象 |
| `obj refs name=资源路径` | 查看引用链 |
| `listtextures` | 查看已加载纹理信息 |

部分命令需要 Development 构建、统计功能或相应的启动参数支持。

---

## 25.2 Memreport

最常用的内存报告工具之一。

运行：

```text
memreport -full
```

报告一般生成在：

```text
项目目录/Saved/Profiling/MemReports/
```

实际位置根据平台及运行方式有所差异。

报告通常包含：

- 平台内存统计。
- 分配器统计。
- UObject 数量及大小。
- 纹理占用。
- 模型占用。
- RHI 资源统计。
- Render Target。
- 已加载关卡等信息。

Epic 推荐在目标设备上的 Development 构建执行完整报告，以观察 Cook 和打包后的实际资源情况。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/guidelines-for-optimizing-rendering-for-realtime-in-unreal-engine?utm_source=chatgpt.com)

### 实际排查流程

假设玩家反复进入副本，内存不断上涨。

| 测试阶段 | 操作 |
|---|---|
| A | 初次进入主城，导出报告 |
| B | 进入副本，导出报告 |
| C | 返回主城，等待正常卸载和 GC，导出报告 |
| D | 重复进入副本 10 次，再导出报告 |

对比 A 和 D。

假设得到以下示意数据：

| 对象类型 | 第一次主城 | 第十次返回 | 增长 |
|---|---:|---:|---:|
| Texture2D | 1200 | 1850 | +650 |
| SkeletalMesh | 40 | 110 | +70 |
| AnimSequence | 300 | 900 | +600 |
| NiagaraSystem | 80 | 220 | +140 |
| UserWidget | 30 | 130 | +100 |

此时需要重点检查副本资源、UI 缓存和资源引用链。

---

## 25.3 obj refs 引用链分析

假设发现某个 Boss 模型在离开副本后仍然存在。

```text
obj list class=SkeletalMesh
```

找到资源名称：

```text
/Game/Characters/Boss/SK_Boss.SK_Boss
```

查询：

```text
obj refs name=/Game/Characters/Boss/SK_Boss.SK_Boss shortest
```

假设分析发现：

```mermaid
flowchart TD
    A["GameInstance"] --> B["CharacterManager"]
    B --> C["BossResourceCache"]
    C --> D["BossDataAsset"]
    D --> E["SK_Boss"]
```

说明 Boss 的资源仍被角色管理器中的缓存持有。

此时需要修改缓存生命周期。

Epic 官方调试资料也提供了 `obj list` 和 `obj refs` 用于定位已加载对象及其引用链。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-shortcuts-and-tips-unreal-engine?utm_source=chatgpt.com)

---

## 25.4 Reference Viewer 和 Size Map

在内容浏览器中右键资源，可以打开相关资产分析工具。

### Reference Viewer（引用查看器）

用于查看：

- 当前资源引用了哪些资源。
- 哪些资源引用了当前资源。
- 硬引用和软引用关系。
- 是否存在不合理的资源依赖链。

### Size Map（资源大小映射）

用于查看：

- 当前资产及依赖资源的规模。
- 哪些依赖资源占用较大。
- 是否存在一个很小的蓝图间接引用大量模型、贴图和动画。

例如：

| 资源 | 资源规模示意 |
|---|---:|
| BP_Player | 100 KB |
| 角色模型 | 20 MB |
| 动画集合 | 150 MB |
| 技能特效 | 100 MB |
| 角色纹理 | 200 MB |

虽然蓝图本身只有 100 KB，其依赖资源可能达到数百 MB。

Size Map 适合分析资产依赖规模，不能直接等同于目标设备运行时的实际驻留内存。

---

# 二十六、LLM 低层内存跟踪

LLM 全称为 Low-Level Memory Tracker，低层内存跟踪器。

## 26.1 使用方式

启动参数：

```text
MyGame.exe -LLM
```

游戏控制台：

```text
stat LLM
```

或者：

```text
stat LLMFULL
```

LLM 通过作用域标签，将内存分配归类到不同模块。

常见分类包括：

- Textures。
- Meshes。
- Animation。
- Audio。
- Physics。
- UObject。
- Rendering。
- 其他引擎和项目模块。

---

## 26.2 LLM 底层原理

UE 中主要有两套 Tracker。

| 跟踪器 | 跟踪内容 |
|---|---|
| Default Tracker | 通过 FMemory 等引擎分配路径申请的内存 |
| Platform Tracker | 更底层的平台和操作系统分配路径 |

Default Tracker 的统计与 Platform Tracker 存在包含关系，因此不能直接相加。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-the-lowlevel-memory-tracker-in-unreal-engine?utm_source=chatgpt.com)

例如：

| 内存分类 | 示例占用 |
|---|---:|
| Texture | 1200 MB |
| StaticMesh | 350 MB |
| SkeletalMesh | 180 MB |
| Animation | 300 MB |
| Physics | 120 MB |
| Audio | 150 MB |
| 其他 | 500 MB |

可以先确定最大的模块，再进一步分析具体资源。

---

## 26.3 自定义内存标签

在支持 LLM 的构建中，可以为战斗模块添加自定义标签。

```cpp
#include "HAL/LowLevelMemTracker.h"

void UBattleManager::InitializeBattle()
{
    // 将当前作用域内相应的内存分配归类到战斗模块
    LLM_SCOPE_BYNAME(TEXT("Combat"));

    MonsterData.Reserve(10000);

    DamageEvents.Reserve(1024);

    SkillEvents.Reserve(512);
}
```

也可以进一步划分：

```cpp
LLM_SCOPE_BYNAME(TEXT("Combat/Monster"));
```

```cpp
LLM_SCOPE_BYNAME(TEXT("Combat/Skill"));
```

```cpp
LLM_SCOPE_BYNAME(TEXT("Combat/Projectile"));
```

注意，作用域标签主要影响当前执行路径中的分配。异步任务切换线程后，需要在实际分配发生的位置建立合适的作用域。

---

# 二十七、Unreal Insights 内存分析

**这是中高级 UE 客户端开发非常值得掌握的工具。**

## 27.1 开启 Memory Insights

在支持 Memory Trace 的 Development 包中，启动时添加：

```text
MyGame.exe -trace=default,memory
```

如果希望额外记录资产相关元数据：

```text
MyGame.exe -trace=default,memory,metadata,assetmetadata
```

建议保留对应版本的调试符号文件，方便解析调用栈。

Epic 文档要求从进程启动阶段开启 Memory Trace，后续才连接的会话无法补全此前的内存分配事件。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/memory-insights-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 27.2 可以分析哪些内容

- 某个时间点的存活内存。
- 每次内存分配大小。
- 内存分配调用栈。
- 内存释放调用栈。
- 高频小内存分配。
- 短生命周期内存。
- 长生命周期内存。
- 疑似内存泄漏。
- 指定时间段内的内存变化。

假设发现以下调用栈，这是一个示意案例：

```text
UCombatComponent::TickCombat
    PerformWeaponTrace
        BuildTargetList
            TArray::Add
                ResizeAllocation
                    FMemory::Realloc
```

统计结果：

| 指标 | 数值 |
|---|---:|
| 每帧分配次数 | 3000 |
| 单次平均分配 | 256 B |
| 每秒帧数 | 60 |
| 每秒累计申请量 | 46.08 MB |

即使这些内存每帧都被释放，长期占用没有增长，仍然可能存在明显的 CPU 分配开销。

优化方式：

- TArray 成员复用。
- Reserve 预分配。
- Reset 保留容量。
- 减少不必要的数组复制。
- 减少反复缩容。
- 使用合适的内联分配器。

---

## 27.3 Memory Insights 常用查询类型

| 查询类型 | 中文含义 | 使用场景 |
|---|---|---|
| Active Alloc | 某时刻仍存活的分配 | 查看当前内存 |
| Growth | A 到 B 之间新增且 B 时仍存活的分配 | 内存增长 |
| Decline | A 之前存在，A 到 B 之间释放的分配 | 内存回收 |
| Growth Vs Decline | 对比分配增长与释放 | 两个场景内存差异 |
| Short Living Allocs | 指定区间内申请并释放的分配 | 高频临时内存 |
| Memory Leaks | A 到 B 申请，直到 C 仍未释放的分配 | 疑似泄漏 |

这些查询条件可以帮助区分临时分配、长期保留和异常增长。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/memory-insights-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 实际内存泄漏分析

设置三个时间点：

- A：进入副本之前。
- B：副本加载完成。
- C：离开副本并完成卸载、GC 之后。

使用 `Memory Leaks` 查询，筛选在 A 到 B 期间创建，但在 C 时仍然存在的内存。

然后：

1. 按调用栈分组。
2. 按总大小排序。
3. 按分配数量排序。
4. 检查资源类型。
5. 分析资源持有者。
6. 检查是否为正常缓存。
7. 修改后重复测试。

注意，Memory Leaks 查询的结果属于疑似泄漏集合，正常长期缓存也可能符合这些条件。

---

# 二十八、为什么释放内存后任务管理器占用没有下降

**面试频率：★★★★★**

需要区分以下概念。

| 概念 | 中文含义 |
|---|---|
| Reserved Memory | 已保留的虚拟地址空间 |
| Committed Memory | 已提交、需要系统提供后备存储保障的内存 |
| Resident Memory | 当前驻留在物理内存中的页面 |
| Working Set | Windows 进程当前工作集 |
| Allocated Memory | 分配器已分配给业务的数据 |
| Cached Memory | 缓存的资源或空闲内存 |
| Peak Memory | 历史峰值内存 |

例如：

```cpp
TArray<int32> Values;

Values.SetNum(1000000);

Values.Empty();
```

业务数组的缓冲区已经被释放给分配器。

但是：

```mermaid
flowchart TD
    A["业务调用 Empty 或 Free"] --> B["内存归还 UE 分配器"]
    B --> C{"底层内存块能否回收"}
    C -->|不能| D["保留供后续分配复用"]
    C -->|可以| E["按策略归还或取消提交"]
    E --> F["操作系统内存统计可能下降"]
```

因此，任务管理器中的数值没有立刻下降，可能是正常现象。

常见原因：

1. UE 内存分配器保留空闲内存块。
2. 内存页中仍然存在存活对象。
3. GC 尚未执行。
4. 资源仍然存在强引用。
5. 渲染线程尚未完成释放。
6. 纹理流送系统保留缓存。
7. 系统工作集统计尚未变化。
8. 存在实际内存泄漏。

### 如何区分缓存和泄漏

| 表现 | 可能原因 |
|---|---|
| 第一次进入副本增长，后续趋于稳定 | 缓存预热或内存池扩容 |
| 每次进入副本都稳定增长 | 疑似泄漏或无上限缓存 |
| UObject 数量持续增加 | 对象引用或生命周期异常 |
| 活跃分配下降，进程内存未下降 | 分配器缓存或内存碎片 |
| RHI 资源持续增长 | 渲染资源滞留 |
| GC 后大量资源仍然存在 | 强引用、句柄或缓存 |
| 内存稳定但频繁分配 | 分配抖动问题 |

---

# 二十九、商业动作游戏内存优化案例

以下均为模拟商业项目的工程案例，用于讲解优化思路，不代表《鸣潮》的实际内部实现或实测数据。

## 案例一：切换角色时内存不断上涨

### 问题现象

| 操作 | 内存 |
|---|---:|
| 初始角色 A | 2500 MB |
| 切换角色 B | 2850 MB |
| 切换角色 C | 3200 MB |
| 切换角色 D | 3550 MB |
| 切回角色 A | 3550 MB |

### 可能原因

- 所有角色加载句柄一直保留。
- CharacterManager 持有全部角色资源。
- 动态材质实例未清理。
- 动画实例或装备组件仍然持有旧资源。
- 角色预览界面缓存未释放。

### 优化方案

- 当前队伍资源常驻。
- 非队伍角色按需加载。
- 角色预览与战斗资源分组。
- 设置 LRU（最近最少使用）缓存淘汰策略。
- 保留有限数量的最近使用角色资源。
- 内存压力较高时主动释放低优先级缓存。

对于需要瞬间切换角色的动作游戏，当前战斗队伍的核心资源通常应提前加载完成，否则会影响切换手感。

---

## 案例二：Boss 释放大招时卡顿

### 问题现象

Boss 第一次释放大招时卡顿 100 ms，第二次释放基本正常。

### 可能原因

- 首次加载技能动画。
- 首次加载 Niagara 特效。
- 首次分配大量粒子缓冲。
- 首次创建动态材质实例。
- 首次创建大量子弹 Actor。
- 首次创建或准备 PSO（管线状态对象）。

### 优化方案

1. 进入 Boss 区域前异步加载技能资源。
2. 战斗前预创建部分特效组件。
3. 对高频子弹使用对象池。
4. 预分配伤害及碰撞结果数组。
5. 对部分特效进行受控预热。
6. 使用 PSO 预缓存机制。
7. 限制同一帧的资源创建数量。

需要使用 Timing Insights 和 Memory Insights 分别确认真正的耗时来源。第一次卡顿也可能来自 Shader、PSO、文件 IO 等路径。

---

## 案例三：大量怪物导致内存和 CPU 同时过高

假设存在 10000 个怪物，每个怪物都完整使用：

- ACharacter。
- CharacterMovementComponent。
- AIController。
- Blackboard。
- BehaviorTree。
- SkeletalMeshComponent。
- AnimInstance。
- AbilitySystemComponent。
- AttributeSet。
- 多个 Buff UObject。

此时会产生大量 UObject、组件、状态数据和独立动态分配。

### 优化方式

| 距离及重要程度 | 表现方式 |
|---|---|
| 近距离战斗怪物 | 完整 Character、AI、GAS |
| 中距离怪物 | 简化移动和动画逻辑 |
| 远距离怪物 | 轻量数据结构、批量更新 |
| 极远距离怪物 | 逻辑数据或生成记录 |
| 不影响玩法的背景怪物 | 实例化表现或简化模拟 |

远距离怪物的数据：

```cpp
struct FLiteMonster
{
    FVector3f LocalPosition;

    FVector3f Velocity;

    float HP;

    uint32 MonsterID;

    uint8 State;

    uint8 MonsterType;
};
```

使用：

```cpp
TArray<FLiteMonster> LiteMonsters;

LiteMonsters.Reserve(10000);
```

还可以根据实际批量计算需求采用 SoA 或 MassEntity。

这样能够同时降低：

- UObject 数量。
- GC 引用分析成本。
- 独立内存分配。
- CPU Cache Miss。
- Tick 调度。
- 动画实例内存。

---

# 三十、UE5 内存优化高频面试题与答案

## 1. UE5 内存优化一般从哪些方面入手？

先通过 Memreport、LLM、Memory Insights 确定内存主要占用来源。

然后从资源常驻量、动态分配频率、数据结构布局、UObject 数量、GC、资源生命周期、纹理流送、渲染资源和内存峰值等方面进行优化。

最后在目标设备上重复测试，验证稳定内存、峰值内存和帧时间是否改善。

---

## 2. 为什么频繁 new 和 delete 会影响性能？

因为动态内存分配可能涉及内存块查找、管理数据更新、线程同步、内存页申请等操作。

同时可能造成内存碎片、缓存利用率下降和分配时间波动。

解决方案包括内存池、对象池、批量分配、容器复用和预分配。

---

## 3. 内存池和对象池有什么区别？

| 对比 | 内存池 | 对象池 |
|---|---|---|
| 管理对象 | 原始内存块 | 已经创建的对象 |
| 关注点 | 分配和释放效率 | 对象创建、初始化和销毁成本 |
| 是否保留对象状态 | 通常不保留完整对象状态 | 对象存在，需要重置 |
| 常见用途 | 高频小块内存 | 子弹、特效、伤害飘字 |
| 实现层级 | 内存管理层 | 游戏业务层 |

---

## 4. TArray 的 Reset 和 Empty 有什么区别？

`Reset()` 清除有效元素，默认保留原有缓冲区，适合重复使用。

`Empty()` 清除有效元素，默认释放容器的缓冲区，适合后续不再使用或需要降低常驻容量的场景。

两者都需要处理已有元素的析构。

---

## 5. TArray 为什么提前 Reserve？

减少动态扩容次数、内存重新分配和元素迁移。

同时降低扩容造成的临时内存峰值，以及原有元素指针、引用失效的可能性。

---

## 6. 为什么连续数组比链表遍历快？

连续数组具有较好的空间局部性。

CPU 读取一条缓存行时可以同时获得多个相邻元素，硬件预取器也更容易预测后续访问地址。

链表节点通常分散在内存中，需要逐个读取指针，容易产生 Cache Miss 和数据依赖等待。

---

## 7. UObject 为什么不能直接 delete？

UObject 由 UE 对象系统统一管理，涉及全局对象注册、反射、GC、对象销毁通知以及资源清理。

直接 delete 会破坏引擎的生命周期管理。

Actor 通常使用 `Destroy()`，普通 UObject 通常解除强引用，交由 GC 回收。

---

## 8. UObject 相互引用会不会造成内存泄漏？

单纯的循环引用一般不会。

UE GC 使用可达性分析，只要这组对象从根对象不可达，就可以被回收。

如果其中一个对象仍然被 GameInstance、管理器、加载句柄等长期持有，则整个引用关系中的其他对象也可能继续存活。

---

## 9. 为什么执行 GC 后资源仍然没有释放？

重点排查：

- 硬引用。
- CDO 默认属性。
- GameInstance 和 Subsystem。
- AssetManager 加载状态。
- FStreamableHandle。
- UI 和对象池。
- Root 对象。
- 渲染资源延迟释放。
- 内存分配器缓存。

GC 只处理满足回收条件的 UObject，无法解决所有原生内存和 GPU 资源问题。

---

## 10. 如何避免所有技能资源随配置一起加载？

技能配置中只保留数值、资源 ID 和软引用。

使用 `TSoftObjectPtr`、`TSoftClassPtr` 保存动画、模型、特效和音效路径。

配合 AssetManager、Asset Bundle，根据当前角色、队伍、关卡和玩法进行异步加载与分组卸载。

---

## 11. 如何排查 UE 内存泄漏？

1. 设计稳定可重复的测试路径。
2. 在相同阶段记录内存基线。
3. 重复进入和退出玩法。
4. 使用 `memreport -full` 对比资源数量和大小。
5. 使用 LLM 判断增长模块。
6. 使用 Memory Insights 分析存活分配及调用栈。
7. 使用 `obj refs` 定位 UObject 引用链。
8. 修复后进行长时间重复测试。

---

## 12. 为什么释放内存后系统占用没有立即降低？

因为业务释放的内存可能只是归还给 UE 分配器，分配器会保留部分空闲块供后续分配使用。

此外还可能涉及内存碎片、GC 延迟、渲染线程延迟释放、资源缓存及操作系统统计口径。

需要结合活跃分配、UObject 数量、分配器统计和系统内存共同判断。

---

## 13. 为什么异步加载仍然会造成 OOM？

异步加载主要改变资源加载的调度方式。

如果同时请求过多资源，就可能让旧资源、新资源、压缩数据、解压数据、GPU 上传缓存同时存在，导致峰值内存过高。

需要限制并发、设置加载优先级、及时卸载旧资源，并控制临时内存预算。

---

## 14. 一张 4K 纹理占用多少内存？

4096 × 4096 纹理：

| 格式 | 无 Mipmap | 完整 Mipmap |
|---|---:|---:|
| RGBA8 | 64 MiB | 85.33 MiB |
| BC1 | 8 MiB | 约 10.67 MiB |
| BC3 | 16 MiB | 约 21.33 MiB |
| BC7 | 16 MiB | 约 21.33 MiB |

这是理论纹理数据大小。

实际驻留占用还需要考虑平台格式、Mip 流送等级和资源对齐。

---

## 15. 对象池是不是越大越好？

对象池过大会导致：

- 常驻内存过高。
- 初始化耗时增加。
- GC 引用分析压力增加。
- 资源长期无法释放。
- 部分组件仍然可能持续执行逻辑。

应该根据历史并发数量、峰值需求、创建成本、设备内存预算进行动态容量管理。

---

# 三十一、内存优化最终总结

## 实际项目中的优化优先顺序

```mermaid
flowchart TD
    A["建立内存预算与测试路径"] --> B["定位内存占用及峰值"]
    B --> C["排查泄漏和错误资源引用"]
    C --> D["优化纹理、模型、动画"]
    D --> E["优化加载与卸载生命周期"]
    E --> F["减少 UObject 与 GC 压力"]
    F --> G["减少高频动态分配"]
    G --> H["优化数据布局和 CPU 缓存"]
    H --> I["目标设备长时间回归测试"]
```

## 最值得掌握的十大技术

| 排名 | 技术 | 核心作用 |
|---|---|---|
| 1 | Memory Insights | 定位内存分配和泄漏 |
| 2 | Memreport、LLM | 定位内存占用模块 |
| 3 | 硬引用与软引用 | 控制资源加载范围 |
| 4 | AssetManager | 管理资源生命周期 |
| 5 | TArray 预分配与复用 | 减少动态内存分配 |
| 6 | 对象池与内存池 | 降低创建和销毁成本 |
| 7 | GC 优化 | 降低垃圾回收卡顿 |
| 8 | CPU Cache、AoS、SoA | 提高数据访问效率 |
| 9 | 纹理压缩与流送 | 减少纹理内存 |
| 10 | 峰值内存控制 | 防止场景切换和战斗 OOM |

---

**中高级 UE 客户端面试中，可以这样总结内存性能优化：**

> 我会将内存优化拆分为内存占用、内存分配、内存访问效率和内存峰值四个方面。
>
> 首先通过 Memreport、LLM 和 Memory Insights 确定主要内存消耗以及分配调用栈。资源方面通过软引用、AssetManager、异步加载、资源分组和纹理流送控制常驻内存。游戏逻辑方面通过对象池、容器预分配、数据复用减少频繁分配，并通过结构体对齐、冷热数据分离、SoA 提高 CPU 缓存命中率。
>
> 同时减少不必要的 UObject 数量，优化 GC 时机，排查强引用和资源句柄导致的异常常驻。对于开放世界和动作游戏，还需要重点控制高速移动、角色切换、Boss 战斗及场景加载期间的峰值内存。
>
> 最后通过目标设备上的循环测试和长时间运行测试，验证内存增长趋势、峰值占用、分配次数及帧时间，确保优化真正改善游戏的运行性能和稳定性。
