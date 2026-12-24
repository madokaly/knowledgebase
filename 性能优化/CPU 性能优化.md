# CPU 性能优化详解（UE5 游戏客户端开发）

结合 UE5、C++、大型开放世界及《鸣潮》这类动作游戏的开发场景，CPU 性能优化可以从硬件原理、数据结构、算法、多线程、引擎机制和业务逻辑六个层面理解。

对于中高级游戏客户端开发岗位，除了掌握常见的优化手段，还需要能够解释三个问题。

- **为什么这段代码执行效率低？**
- **如何定位真正的性能瓶颈？**
- **优化之后为什么会变快，付出了什么代价？**

本文会重点讲解底层原理、实际项目应用、C++ 示例以及高频面试题。

另外，我编写并实际运行了一个包含 10000 个目标的战斗范围检测性能实验，后面会结合实测数据分析。

CombatCpuBench.cpp[CombatCpuBench.cpp](sandbox:/mnt/data/CombatCpuBench.cpp)（完整中文注释，可独立编译运行）

---

# 一、CPU 性能优化知识体系

| 优化方向 | 核心知识点 | 面试重要程度 |
|---|---|---|
| 性能分析 | Unreal Insights、CPU Profiling、帧耗时 | ★★★★★ |
| CPU 缓存 | Cache、Cache Miss、缓存行、局部性 | ★★★★★ |
| 内存布局 | AoS、SoA、数据导向设计 | ★★★★★ |
| 算法优化 | 时间复杂度、空间划分、减少遍历 | ★★★★★ |
| 内存分配 | 内存池、对象池、预分配 | ★★★★★ |
| 多线程 | TaskGraph、UE Tasks、ParallelFor | ★★★★★ |
| 线程同步 | 锁竞争、原子操作、伪共享 | ★★★★★ |
| Tick 优化 | 降频、分帧、事件驱动 | ★★★★★ |
| 动画优化 | 并行动画、动画 LOD、骨骼优化 | ★★★★★ |
| 物理优化 | Broad Phase、碰撞过滤、休眠 | ★★★★★ |
| 分支预测 | Branch Prediction、流水线 | ★★★★ |
| SIMD | 向量化、并行计算 | ★★★★ |
| GC 优化 | UObject 数量、引用遍历、增量 GC | ★★★★★ |
| 渲染线程 | Draw Call、剔除、渲染指令提交 | ★★★★★ |
| UI 优化 | Slate、UMG、失效缓存 | ★★★★ |
| 编译器优化 | 内联、LTO、PGO | ★★★ |

可以先记住 CPU 优化的六个核心思路。

1. **减少需要执行的任务数量。**
2. **降低任务执行频率。**
3. **降低单次任务的计算量。**
4. **提高 CPU 访问数据的效率。**
5. **提高多核 CPU 的利用效率。**
6. **减少线程等待和同步开销。**

---

# 二、首先理解 CPU 的性能瓶颈

## 2.1 FPS 与帧耗时

游戏开发过程中，建议重点关注帧耗时（Frame Time），单位为毫秒。

计算公式为：

\[
FPS=\frac{1000}{FrameTime(ms)}
\]

| 目标帧率 | 每帧允许的最大耗时 |
|---|---:|
| 30 FPS | 33.33 ms |
| 45 FPS | 22.22 ms |
| 60 FPS | 16.67 ms |
| 90 FPS | 11.11 ms |
| 120 FPS | 8.33 ms |
| 144 FPS | 6.94 ms |
| 240 FPS | 4.17 ms |

假设一个动作游戏需要稳定运行在 60 FPS。

意味着每隔约 16.67 ms 就需要完成一帧的输出。

如果某次 Boss 释放技能时，帧耗时突然增加到 50 ms，那么这一帧对应的瞬时帧率只有 20 FPS，玩家就可能感觉到明显卡顿。

### 为什么性能分析更关注毫秒？

| 优化前 | 优化后 | 实际节省时间 |
|---|---|---:|
| 30 FPS | 40 FPS | 8.33 ms |
| 60 FPS | 70 FPS | 2.38 ms |
| 120 FPS | 130 FPS | 0.64 ms |

虽然都是提高 10 FPS，但实际节省的计算时间差距非常大。

因此商业项目通常使用毫秒来制定性能预算。

---

## 2.2 UE5 一帧中有哪些 CPU 线程？

UE5 中常见的重要线程如下。

| 线程 | 中文名称 | 主要职责 |
|---|---|---|
| Game Thread | 游戏线程 | 游戏逻辑、Actor、技能、AI、部分动画和物理调度 |
| Render Thread | 渲染线程 | 场景处理、可见性计算、生成渲染指令 |
| RHI Thread | 硬件接口线程 | 处理底层图形 API 指令提交 |
| Worker Thread | 工作线程 | 并行动画、物理、任务计算等 |
| Async Loading Thread | 异步加载线程 | 资源加载相关工作 |
| Audio Thread | 音频线程 | 音频逻辑和相关处理 |

简化后的执行关系如下。

```mermaid
flowchart TD
    A["Game Thread 游戏线程"] --> B["角色、技能、AI、UI"]
    A --> C["派发并行任务"]
    C --> D["Worker 1 动画计算"]
    C --> E["Worker 2 物理计算"]
    C --> F["Worker 3 批量逻辑"]
    B --> G["同步并收集必要结果"]
    D --> G
    E --> G
    F --> G
    G --> H["Render Thread 渲染线程"]
    H --> I["RHI Thread 指令提交"]
    I --> J["GPU 执行渲染"]
```

这张图描述的是简化依赖关系。实际引擎会通过流水线让不同线程处理不同帧的工作，也可以在帧内并行执行多个任务。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/threaded-rendering-in-unreal-engine?utm_source=chatgpt.com)

例如：

| 时间阶段 | Game Thread | Render Thread | GPU |
|---|---|---|---|
| 阶段 1 | 第 1 帧 | — | — |
| 阶段 2 | 第 2 帧 | 第 1 帧 | — |
| 阶段 3 | 第 3 帧 | 第 2 帧 | 第 1 帧 |
| 阶段 4 | 第 4 帧 | 第 3 帧 | 第 2 帧 |

在流水线充分重叠、没有额外同步阻塞的理想情况下，稳定输出的帧间隔近似为：

\[
T_{Frame}\approx \max(T_{Game},T_{Render},T_{RHI},T_{GPU})
\]

假设：

| 模块 | 耗时 |
|---|---:|
| Game Thread | 20 ms |
| Render Thread | 12 ms |
| RHI Thread | 8 ms |
| GPU | 10 ms |

那么理论稳定帧率约为：

\[
FPS=\frac{1000}{20}=50
\]

此时即使将 GPU 耗时从 10 ms 优化到 5 ms，整体帧率也可能没有明显变化。

因为当前瓶颈在游戏线程。

实际分析还需要考虑线程等待、任务依赖、垂直同步、帧率限制和 GPU 阻塞。

---

## 2.3 为什么 CPU 使用率只有 20%，游戏还是很卡？

这是一个非常高频的面试问题。

假设 CPU 有 8 个逻辑核心。

| 核心 | 使用率 |
|---|---:|
| Core 0 | 100% |
| Core 1 | 30% |
| Core 2 | 20% |
| Core 3 | 10% |
| Core 4 | 0% |
| Core 5 | 0% |
| Core 6 | 0% |
| Core 7 | 0% |

总使用率：

\[
\frac{100+30+20+10}{8}=20\%
\]

假设 Game Thread 的串行逻辑已经占满一个核心，其他线程又必须等待它完成，那么整个游戏仍然会受到 CPU 限制。

此外，线程可能在核心之间迁移，所以甚至不一定能够观察到某个固定核心持续占满。

**CPU 总使用率低，并不能排除 CPU 瓶颈。**

需要重点检查的是：

- 单线程耗时。
- 关键任务的依赖关系。
- 各线程等待时间。
- 工作线程负载是否均衡。
- CPU 和 GPU 之间是否存在同步等待。

---

# 三、CPU Cache 缓存优化（重点）

这是 C++ 游戏客户端面试非常常见的底层知识点。

## 3.1 为什么 CPU 需要 Cache？

CPU 的计算速度远高于访问主内存的速度。

假设 CPU 每执行一次加法，都需要等待数据从内存读取，那么大量时间都会浪费在等待数据上。

因此现代 CPU 设计了多级缓存系统。

```mermaid
flowchart TD
    A["CPU 寄存器 Register"] --> B["L1 Cache 一级缓存"]
    B --> C["L2 Cache 二级缓存"]
    C --> D["L3 Cache 三级缓存"]
    D --> E["RAM 主内存"]
```

| 存储层级 | 特点 | 典型访问延迟量级 |
|---|---|---:|
| Register | 寄存器，容量极小 | 约 1 个周期 |
| L1 Cache | 一级缓存，通常核心私有 | 约 3～5 个周期 |
| L2 Cache | 二级缓存 | 约 10～20 个周期 |
| L3 Cache | 三级缓存，常由多个核心共享 | 数十个周期 |
| RAM | 主内存 | 上百甚至数百个周期 |

以上是帮助理解的典型数量级，具体结果取决于 CPU 架构、频率、内存和访问模式。

CPU 查找数据时，如果数据已经存在缓存中，就可以快速读取。

### Cache Hit（缓存命中）

CPU 需要的数据已经存在对应缓存中。

### Cache Miss（缓存未命中）

CPU 需要的数据没有存在当前缓存层级中，需要继续访问下一级缓存或内存。

大量 Cache Miss 可能导致 CPU 流水线等待数据，降低执行效率。

---

## 3.2 Cache Line（缓存行）

CPU 通常以缓存行为单位加载数据。

常见 x86-64 CPU 的缓存行大小为 **64 字节**，其他平台可能不同。

假设有一个数组：

```cpp
int32 Numbers[1000];
```

每个 `int32` 占用 4 字节。

那么一个 64 字节的缓存行可以容纳：

\[
64 \div 4=16
\]

即 16 个整数。

在数组起始位置对齐的情况下：

| Cache Line | 包含的数组元素 |
|---|---|
| 缓存行 0 | Numbers[0] ～ Numbers[15] |
| 缓存行 1 | Numbers[16] ～ Numbers[31] |
| 缓存行 2 | Numbers[32] ～ Numbers[47] |
| 缓存行 3 | Numbers[48] ～ Numbers[63] |

当 CPU 读取 `Numbers[0]` 所在的缓存行后，接下来读取 `Numbers[1]`、`Numbers[2]` 等元素时就有很大概率直接命中缓存。

这也是为什么连续内存访问通常具有较好的性能。

---

## 3.3 空间局部性与时间局部性

### 空间局部性（Spatial Locality）

如果访问了某个内存地址，接下来很可能访问它附近的地址。

例如：

```cpp
// 顺序访问，空间局部性较好
for (int32 i = 0; i < Num; ++i)
{
    Sum += Numbers[i];
}
```

相比之下：

```cpp
// 通过随机下标访问
for (int32 i = 0; i < Num; ++i)
{
    Sum += Numbers[RandomIndices[i]];
}
```

当数组较大时，随机访问更容易产生缓存未命中，也更难发挥硬件预取器的作用。

### 时间局部性（Temporal Locality）

如果访问了某个数据，那么短时间内很可能再次访问它。

例如：

```cpp
// 将本轮计算反复使用的数据保存在局部变量中
const FVector PlayerLocation = Player->GetActorLocation();

for (AEnemy* Enemy : Enemies)
{
    const double DistSq = FVector::DistSquared(
        PlayerLocation,
        Enemy->GetActorLocation()
    );
}
```

这里还减少了循环内部重复获取玩家位置的工作，并且明确了这一轮检测使用相同的位置快照。

---

## 3.4 为什么数组通常比链表遍历更快？

假设有 10000 个怪物的数据需要更新。

### 数组

```cpp
TArray<FEnemyData> Enemies;

for (FEnemyData& Enemy : Enemies)
{
    Enemy.HP -= 10;
}
```

数组中的元素连续存储。

### 链表

```cpp
FEnemyNode* Node = Head;

while (Node)
{
    Node->HP -= 10;

    Node = Node->Next;
}
```

链表节点可能分散在不同的内存区域中。

| 对比项 | 数组 | 链表 |
|---|---|---|
| 遍历时间复杂度 | O(N) | O(N) |
| 内存布局 | 连续 | 通常分散 |
| 缓存命中率 | 通常较高 | 通常较低 |
| 硬件预取 | 容易 | 较困难 |
| 指针依赖 | 少 | 多 |
| SIMD 向量化 | 容易 | 较困难 |
| 中间插入 | 通常需要移动元素 | 已知节点时可以很快 |

链表还有一个重要的问题，称为 **Pointer Chasing（指针追逐）**。

```cpp
Node = Node->Next;
```

CPU 必须先获得当前节点中的 `Next` 指针，才能确定下一个节点的地址。

这种数据依赖限制了 CPU 提前并行读取后续数据的能力。

因此，即使两者的时间复杂度都是 O(N)，真实执行效率也可能存在很大差距。

### UE5 中一个容易忽略的问题

```cpp
TArray<AEnemy*> Enemies;
```

这里连续存储的是指针。

指针指向的 `AEnemy` 对象仍然可能分散在不同的内存位置。

而下面这种结构的数据本身就是连续存储的。

```cpp
TArray<FEnemyData> Enemies;
```

对于需要大规模批量计算的怪物、子弹、粒子和战斗目标，可以考虑将高频计算数据单独提取出来。

---

# 四、数据布局优化 AoS 和 SoA

这是大型游戏中非常重要的 CPU 优化手段，也是 ECS、UE Mass 等数据导向架构的重要基础。

## 4.1 AoS（Array of Structures，结构体数组）

传统面向对象开发经常采用这种布局。

```cpp
struct FEnemyData
{
    FVector3f Position;  // 位置
    FVector3f Velocity;  // 速度

    float HP;            // 生命值
    float Attack;        // 攻击力
    float Defense;       // 防御力

    int32 SkillID;       // 技能ID
    int32 State;         // 当前状态
};

TArray<FEnemyData> Enemies;
```

内存逻辑布局如下。

| 怪物 | Position | Velocity | HP | Attack | Defense | SkillID | State |
|---|---|---|---|---|---|---|---|
| Enemy 0 | P0 | V0 | H0 | A0 | D0 | S0 | T0 |
| Enemy 1 | P1 | V1 | H1 | A1 | D1 | S1 | T1 |
| Enemy 2 | P2 | V2 | H2 | A2 | D2 | S2 | T2 |

假设当前只需要计算怪物与玩家之间的距离。

```cpp
for (const FEnemyData& Enemy : Enemies)
{
    const float DistSq = FVector3f::DistSquared(
        Enemy.Position,
        PlayerPosition
    );
}
```

当前逻辑只读取 `Position`。

但是缓存行中还可能包含 HP、Attack、Defense 等无关数据，从而浪费缓存容量和内存带宽。

---

## 4.2 SoA（Structure of Arrays，数组结构体）

将不同类型的数据分别存储。

```cpp
struct FEnemyData
{
    TArray<FVector3f> Positions;
    TArray<FVector3f> Velocities;

    TArray<float> HPs;
    TArray<float> Attacks;
    TArray<float> Defenses;

    TArray<int32> SkillIDs;
    TArray<int32> States;
};
```

内存逻辑布局如下。

| 数组 | 连续存储的数据 |
|---|---|
| Positions | P0、P1、P2、P3、P4 |
| Velocities | V0、V1、V2、V3、V4 |
| HPs | H0、H1、H2、H3、H4 |
| Attacks | A0、A1、A2、A3、A4 |
| Defenses | D0、D1、D2、D3、D4 |

现在进行距离检测：

```cpp
for (const FVector3f& Position : EnemyData.Positions)
{
    const float DistSq = FVector3f::DistSquared(
        Position,
        PlayerPosition
    );
}
```

CPU 可以连续读取位置数据。

优点包括：

- 减少无关数据加载。
- 提高缓存利用率。
- 更容易发挥硬件预取效果。
- 更有利于批量计算。
- 更容易进行 SIMD 向量化。

---

## 4.3 AoS 和 SoA 的区别

| 对比项 | AoS | SoA |
|---|---|---|
| 单个对象的完整操作 | 方便 | 相对麻烦 |
| 批量访问单一属性 | 一般 | 优秀 |
| 缓存利用率 | 取决于访问模式 | 单字段批量访问时较高 |
| SIMD 优化 | 相对困难 | 相对容易 |
| 数据增删 | 简单 | 需要维护多个数组的一致性 |
| 开发维护成本 | 较低 | 较高 |
| 典型应用 | 普通角色、复杂对象 | 大量怪物、粒子、弹幕 |

SoA 并非在所有情况下都更快。

如果每次处理一个对象都需要读取它的大部分字段，AoS 也可能具有很好的缓存利用率。

---

## 4.4 冷热数据分离（Hot/Cold Data Splitting）

商业项目中非常实用的一种折中方案。

将每帧频繁访问的数据称为热数据，将低频访问的数据称为冷数据。

```cpp
// 热数据，每帧参与计算
struct FEnemyHotData
{
    FVector3f Position;
    FVector3f Velocity;

    float HP;
    int32 State;
};

// 冷数据，仅在特定时机读取
struct FEnemyColdData
{
    FText EnemyName;

    TSoftObjectPtr<USkeletalMesh> Mesh;

    TArray<int32> SkillIDs;

    int32 DropTableID;
};
```

分别存储：

```cpp
TArray<FEnemyHotData> HotData;
TArray<FEnemyColdData> ColdData;
```

移动和战斗检测时只访问热数据。

```cpp
for (FEnemyHotData& Enemy : HotData)
{
    Enemy.Position += Enemy.Velocity * DeltaTime;
}
```

假设一个怪物原本的数据结构占用 512 字节，热数据只有 32 字节。

10000 个怪物对应的数据规模为：

| 数据布局 | 数据规模 |
|---|---:|
| 完整数据 | 5.12 MB |
| 热数据 | 0.32 MB |

高频计算所需要覆盖的数据范围缩小了 16 倍。

这并不意味着运行速度一定提高 16 倍，但通常有利于改善工作集大小和缓存利用率。

---

# 五、算法优化（通常应该优先考虑）

CPU 优化过程中，算法层面的优化经常能够获得最大的收益。

## 5.1 减少时间复杂度

假设场景中存在 10000 个怪物，每个怪物都需要检测附近其他怪物。

### 暴力遍历

```cpp
for (int32 i = 0; i < Enemies.Num(); ++i)
{
    for (int32 j = i + 1; j < Enemies.Num(); ++j)
    {
        CheckCollision(Enemies[i], Enemies[j]);
    }
}
```

时间复杂度：

\[
O(N^2)
\]

10000 个对象需要执行：

\[
\frac{10000\times9999}{2}
=49,995,000
\]

接近 5000 万次检测。

如果每秒执行 60 次，就接近 30 亿次检测。

此时即使将单次检测优化一倍，剩下的计算量依然十分庞大。

---

## 5.2 使用空间划分算法

结合你之前学习过的 BVH、KD-Tree、GJK、EPA 和 SAT，可以把它们放到完整的碰撞检测流程中理解。

```mermaid
flowchart TD
    A["场景中的全部对象"] --> B["Broad Phase 粗检测"]
    B --> C["空间网格 / BVH / Dynamic AABB Tree"]
    C --> D["筛选潜在碰撞对象"]
    D --> E["Narrow Phase 精检测"]
    E --> F["SAT / GJK / 专用几何检测"]
    F --> G{"是否相交"}
    G -->|否| H["结束"]
    G -->|是| I["按需计算接触信息或 EPA 穿透深度"]
    I --> J["碰撞响应或战斗结算"]
```

主要目的是尽早排除不可能发生碰撞的对象。

| 算法 | 适用场景 |
|---|---|
| Uniform Grid（均匀网格） | 大量尺寸接近、分布相对均匀的对象 |
| Spatial Hash（空间哈希） | 大范围、稀疏空间 |
| QuadTree（四叉树） | 二维空间管理 |
| Octree（八叉树） | 三维空间管理 |
| BVH（包围体层次结构） | 空间查询、碰撞检测、场景加速 |
| Dynamic AABB Tree | 大量动态运动物体 |
| KD-Tree | 点集搜索、最近邻查询 |

假设使用空间网格划分后，每个怪物只需要检查附近约 20 个对象。

候选检测次数就可以从近 5000 万次降低到约 20 万次有向候选检查，之后还可以继续处理重复对象对。

这类优化直接减少了需要执行的工作量。

---

## 5.3 实际性能实验

我编写了一个独立 C++17 性能测试程序，模拟战斗系统中的范围攻击检测。

测试条件如下。

- 10000 个目标。
- 二维场景大小为 200 米 × 200 米。
- 范围攻击半径为 5 米。
- 分别测试均匀分布和密集分布。
- GCC 14.2，开启 `-O3`。
- AMD EPYC 9V74 测试环境。
- 预热 4 轮，正式测试 31 轮，取中位数。
- 每轮检查各种实现的逐次命中数量是否一致。

比较以下四种实现。

| 方案 | 实现方式 |
|---|---|
| 大结构体遍历 | 每个对象占 128 字节 |
| 紧凑数组 | 每个位置占 8 字节 |
| 临时复制后遍历 | 先提取位置，再进行批量查询 |
| 空间网格 | 每批重建一次网格，然后查询 |

### 实测结果

以下是一轮实际运行的结果，单位为每批查询的微秒（μs），越低越好。

| 实现方式 | 均匀分布，1 次查询 | 均匀分布，128 次查询 | 密集分布，128 次查询 |
|---|---:|---:|---:|
| 大结构体遍历 | 16.82 | 603.16 | 644.81 |
| 紧凑数组 | **12.79** | 558.12 | **605.95** |
| 临时复制后遍历 | 20.55 | 559.68 | 690.79 |
| 每批重建空间网格 | 14.05 | **32.19** | 2720.53 |

### 为什么均匀分布时空间网格这么快？

128 次查询的检测次数如下。

| 方案 | 距离检测次数 |
|---|---:|
| 暴力遍历 | 1,280,000 |
| 空间网格 | 6,721 |

空间网格排除了约 99.47% 的候选检测。

即使包含重建网格的开销，也比紧凑数组遍历快约 17 倍。

### 为什么怪物扎堆时，空间网格反而更慢？

密集分布情况下，目标全部集中在附近几个格子中。

| 方案 | 距离检测次数 |
|---|---:|
| 暴力遍历 | 1,280,000 |
| 空间网格 | 1,280,000 |

空间网格失去了筛选效果，同时还增加了：

- 网格重建。
- 格子索引计算。
- 链式桶遍历。
- 非连续内存访问。

最终比紧凑数组慢了约 4.49 倍。

### 这个实验说明了什么？

1. 算法优化的收益取决于真实的数据分布。
2. 空间划分结构本身存在维护成本。
3. 当查询次数很少时，直接连续遍历可能更加划算。
4. 临时提取热数据也存在复制成本。
5. 需要在最坏场景下进行性能验证。

以上属于独立 C++ 微基准测试，测量的是二维点范围查询，不能直接当作 UE5 Chaos 或实际商业项目的性能数据。

---

# 六、减少不必要的数学计算

## 6.1 使用距离平方代替开平方

动作游戏中经常需要进行距离检测。

例如：

- 怪物是否进入攻击范围。
- 玩家是否进入锁定范围。
- 技能是否命中。
- 是否触发交互。
- 是否需要更新远距离 AI。

### 普通写法

```cpp
const double Distance = FVector::Dist(
    PlayerLocation,
    EnemyLocation
);

if (Distance < AttackRadius)
{
    Attack();
}
```

距离公式为：

\[
D=\sqrt{(x_1-x_2)^2+(y_1-y_2)^2+(z_1-z_2)^2}
\]

### 优化写法

```cpp
// 如果半径不变，可以提前缓存
const double RadiusSq = AttackRadius * AttackRadius;

const double DistanceSq = FVector::DistSquared(
    PlayerLocation,
    EnemyLocation
);

if (DistanceSq < RadiusSq)
{
    Attack();
}
```

公式变为：

\[
D^2 < R^2
\]

在半径非负的前提下，两者判断结果一致。

省去了开平方运算。

这个优化非常适合高频批量判断。

---

## 6.2 使用点积代替反三角函数

假设需要判断怪物是否处于玩家前方 120° 的扇形攻击范围内。

普通写法：

```cpp
const FVector Dir =
    (EnemyLocation - PlayerLocation).GetSafeNormal();

// 点积
const double Dot =
    FVector::DotProduct(PlayerForward, Dir);

// 求夹角，避免浮点误差导致超出合法范围
const double Angle = FMath::RadiansToDegrees(
    FMath::Acos(FMath::Clamp(Dot, -1.0, 1.0))
);

if (Angle <= 60.0)
{
    Attack();
}
```

根据点积公式：

\[
A\cdot B=|A||B|\cos\theta
\]

当两个向量均已归一化时：

\[
A\cdot B=\cos\theta
\]

因为：

\[
\cos60^\circ=0.5
\]

可以直接写成：

```cpp
const FVector Dir =
    (EnemyLocation - PlayerLocation).GetSafeNormal();

const double Dot =
    FVector::DotProduct(PlayerForward, Dir);

if (Dot >= 0.5)
{
    Attack();
}
```

这样就避免了 `Acos` 和角度转换。

---

## 6.3 进一步优化，去掉归一化的开平方

假设前方向量已经归一化，半角为 60°。

设：

\[
V=EnemyPosition-PlayerPosition
\]

那么：

\[
Forward\cdot V\geq |V|\cos60^\circ
\]

先判断点积非负，再对两边平方。

\[
(Forward\cdot V)^2\geq |V|^2\times0.25
\]

对应 C++ 实现：

```cpp
bool IsInAttackRange(
    const FVector& Origin,
    const FVector& Forward,
    const FVector& Target,
    double RadiusSq)
{
    // Forward 必须是单位向量
    const FVector ToTarget = Target - Origin;

    const double DistSq = ToTarget.SizeSquared();

    // 1. 距离检测，提前排除远处目标
    if (DistSq > RadiusSq)
    {
        return false;
    }

    // 2. 判断目标是否在前方
    const double Dot = FVector::DotProduct(
        Forward,
        ToTarget
    );

    if (Dot < 0.0)
    {
        return false;
    }

    // 3. 半角60度，cos²(60°) = 0.25
    return Dot * Dot >= DistSq * 0.25;
}
```

整个过程无需显式开平方、归一化和反三角函数。

需要注意：

- 这里默认中心重合时判定命中。
- 这种平方判断适用于半角不超过 90° 的情况。
- 如果是地面扇形攻击，还需要根据设计决定是否忽略 Z 轴，并单独判断高度差。

---

# 七、Tick 优化（UE5 项目高频重点）

大量 Actor 和 Component 的 Tick 是游戏线程常见的性能开销来源。

## 7.1 Tick 为什么消耗性能？

假设场景中有 10000 个 Actor，每个 Actor 每帧只执行 2 微秒逻辑。

\[
10000\times2\mu s=20ms
\]

仅这部分串行计算就超过了 60 FPS 的整帧预算。

此外，Tick 还可能涉及：

- Tick 任务调度。
- Tick Group 分组。
- 前置依赖关系。
- 虚函数调用。
- 蓝图虚拟机执行。
- 对象访问产生的缓存未命中。

UE5 中 Actor 和 Component 可以分别设置自己的 Tick，也可以分别开启和关闭。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/actor-ticking-in-unreal-engine?utm_source=chatgpt.com)

---

## 7.2 优化方式一，关闭无用 Tick

如果一个 Actor 根本不需要 Tick：

```cpp
AMyActor::AMyActor()
{
    PrimaryActorTick.bCanEverTick = false;
}
```

如果某些阶段需要 Tick：

```cpp
AMyActor::AMyActor()
{
    PrimaryActorTick.bCanEverTick = true;

    // 默认不执行Tick
    PrimaryActorTick.bStartWithTickEnabled = false;
}
```

技能开始时：

```cpp
void AMyActor::StartSkill()
{
    SetActorTickEnabled(true);
}
```

技能结束时：

```cpp
void AMyActor::EndSkill()
{
    SetActorTickEnabled(false);
}
```

注意，关闭 Actor Tick 不会自动关闭其所有 Component 的独立 Tick。

组件需要单独处理：

```cpp
MyComponent->SetComponentTickEnabled(false);
```

---

## 7.3 优化方式二，降低 Tick 频率

部分业务逻辑无需每帧更新。

```cpp
PrimaryActorTick.TickInterval = 0.2f;
```

表示大约每 0.2 秒执行一次 Tick，实际触发时机受游戏帧影响。

运行时也可以设置：

```cpp
SetActorTickInterval(0.2f);
```

### 动作游戏中的更新频率设计示例

| 系统 | 建议更新频率示例 |
|---|---|
| 玩家输入 | 每帧 |
| 玩家移动 | 每帧 |
| 战斗中的 Boss | 每帧或根据子系统处理 |
| 近距离怪物移动 | 每帧 |
| 普通怪物 AI 决策 | 5～20 Hz |
| 远距离怪物决策 | 1～5 Hz |
| 非战斗 NPC 环境判断 | 1～5 Hz |
| 任务条件检测 | 事件驱动或低频 |
| 隐藏且无逻辑需求的对象 | 停止更新 |

这些频率是项目设计示例，需要结合游戏手感和实际性能确定。

尤其需要区分 AI 决策频率与移动、攻击判定频率。

怪物可以每 0.2 秒重新选择一次目标，同时每帧执行移动。

---

## 7.4 优化方式三，事件驱动

### 优化前

每帧检查是否死亡。

```cpp
void AEnemy::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    if (HP <= 0 && !bDead)
    {
        Die();
    }
}
```

即使怪物没有受到任何伤害，也要执行判断。

### 优化后

在生命值发生变化时处理。

```cpp
void AEnemy::ApplyDamage(float Damage)
{
    if (bDead)
    {
        return;
    }

    HP = FMath::Max(0.0f, HP - Damage);

    // 通知UI更新血量
    OnHealthChanged.Broadcast(HP);

    if (HP <= 0.0f)
    {
        bDead = true;

        Die();
    }
}
```

常见的事件驱动应用如下。

| 功能 | 事件来源 |
|---|---|
| 血条更新 | 属性变化事件 |
| 技能释放 | Enhanced Input |
| 技能命中窗口 | 动画通知、战斗时间轴 |
| Buff 到期 | 定时器、GAS GameplayEffect |
| 任务完成 | 目标状态变化 |
| 怪物死亡 | 生命值变化 |
| 装备属性刷新 | 装备变化事件 |

在 GAS 中，也可以监听属性变化：

```cpp
ASC->GetGameplayAttributeValueChangeDelegate(
    UMyAttributeSet::GetHealthAttribute()
).AddUObject(
    this,
    &AMyCharacter::OnHealthChanged
);
```

这样可以减少每帧主动轮询。

---

## 7.5 优化方式四，分帧处理

假设有 10000 个怪物需要执行一次 AI 决策，每个怪物耗时 2 微秒。

一次执行全部逻辑需要 20 ms。

如果分成 10 帧执行：

\[
20ms\div10=2ms
\]

| 帧 | 更新对象 |
|---|---|
| 第 1 帧 | 0～999 |
| 第 2 帧 | 1000～1999 |
| 第 3 帧 | 2000～2999 |
| …… | …… |
| 第 10 帧 | 9000～9999 |

示例：

```cpp
void UEnemyManager::UpdateAI()
{
    const int32 Num = Enemies.Num();

    if (Num == 0)
    {
        CurrentIndex = 0;
        return;
    }

    // 每帧最多处理1000个对象
    const int32 Budget = FMath::Min(1000, Num);

    CurrentIndex %= Num;

    for (int32 i = 0; i < Budget; ++i)
    {
        if (AEnemy* Enemy = Enemies[CurrentIndex].Get())
        {
            Enemy->UpdateDecision();
        }

        CurrentIndex = (CurrentIndex + 1) % Num;
    }
}
```

示例假设 `Enemies` 为弱指针数组，并且遍历过程中不会直接修改数组结构。实际项目可以将新增和删除操作延迟到本轮更新结束后统一处理。

### 分帧的缺点

- 增加逻辑响应延迟。
- 不同对象的状态更新时间不一致。
- 需要使用实际累计时间处理时间相关逻辑。
- 单个任务成本差异较大时，固定数量预算仍可能产生尖峰。

对于成本波动明显的任务，还可以使用毫秒预算，或者优先级队列。

**弹反、完美闪避、关键攻击判定等对时序敏感的逻辑，需要保证其时序精度。**

---

## 7.6 优化方式五，集中管理

假设每个怪物都有自己的 Tick。

```cpp
void AEnemy::Tick(float DeltaTime)
{
    UpdateAI();
    UpdateMovement();
    UpdateBuff();
}
```

可以考虑通过一个管理器集中处理部分批量逻辑。

```cpp
void UEnemyManager::UpdateEnemies(float DeltaTime)
{
    UpdateMovementBatch(DeltaTime);

    UpdateAIBatch(DeltaTime);

    UpdateBuffBatch(DeltaTime);
}
```

结合热数据数组进行处理：

```cpp
for (FEnemyHotData& Data : EnemyHotData)
{
    Data.Position += Data.Velocity * DeltaTime;
}
```

这样能够更方便地实现：

- 批量计算。
- 分帧更新。
- 优先级调度。
- 连续内存访问。
- SIMD 优化。
- 多线程并行。

需要注意，如果集中管理器依然逐个访问大量分散的 Actor 并执行完全相同的工作，那么收益主要局限在调度层面。

---

# 八、内存分配优化

## 8.1 为什么频繁申请内存会影响 CPU 性能？

例如：

```cpp
void AEnemy::Tick(float DeltaTime)
{
    TArray<AActor*> Targets;

    FindTargets(Targets);
}
```

如果 `FindTargets` 每次都向数组添加大量元素，就可能引发：

- 动态内存申请。
- 数组扩容。
- 元素移动或复制。
- 内存释放。
- 分配器管理开销。
- 缓存局部性下降。
- 多线程下的分配竞争。

注意，仅创建一个默认的空 `TArray`，通常不会立即申请元素存储内存。

真正的开销往往来自后面的添加、扩容和释放操作。

---

## 8.2 使用 Reserve 预分配

```cpp
TArray<AActor*> Targets;

// 提前预留足够的容量
Targets.Reserve(1000);

for (AActor* Actor : Actors)
{
    Targets.Add(Actor);
}
```

预分配可以减少动态扩容次数。

注意：

```cpp
Targets.Reserve(1000);
```

只保证容量，不会创建 1000 个有效元素。

如果需要直接通过下标访问：

```cpp
Targets.SetNum(1000);
```

---

## 8.3 使用 Reset 重用内存

将临时数组改为可重用的成员变量。

```cpp
// 成员变量，仅作为本次同步查询的工作缓冲
TArray<AActor*> CachedTargets;
```

```cpp
void AEnemy::FindNearbyEnemies()
{
    // 清除已有元素，保留可复用容量
    CachedTargets.Reset();

    CollectTargets(CachedTargets);

    ProcessTargets(CachedTargets);
}
```

### 常见方法对比

| 方法 | 功能 |
|---|---|
| Reserve | 预留容量 |
| SetNum | 修改有效元素数量 |
| Reset | 清空有效元素，通常保留已有容量 |
| Empty | 清空元素，根据参数调整预留容量 |
| Shrink | 尝试释放多余容量 |
| RemoveAt | 删除元素并保持相对顺序 |
| RemoveAtSwap | 使用末尾元素填补空位，不保证顺序 |

如果缓存的对象引用需要跨帧持有，还需要根据生命周期采用合适的 `UPROPERTY`、`TObjectPtr` 或 `TWeakObjectPtr` 管理方式。

---

## 8.4 RemoveAtSwap 优化删除操作

假设数组中存在 6 个元素。

| 下标 | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 原数组 | A | B | C | D | E | F |

删除 B。

### RemoveAt

```cpp
Enemies.RemoveAt(1);
```

| 下标 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 删除后 | A | C | D | E | F |

后面的元素需要向前移动。

单个中间元素删除通常是 O(N)。

### RemoveAtSwap

```cpp
Enemies.RemoveAtSwap(
    1,
    1,
    EAllowShrinking::No
);
```

| 下标 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 删除后 | A | F | C | D | E |

使用最后一个元素填充空缺位置。

不考虑收缩和元素本身析构成本时，删除一个已知下标的元素通常为 O(1)。

适合：

- 怪物管理数组。
- 子弹列表。
- 活跃对象列表。
- 临时战斗目标列表。

缺点是会改变元素顺序。如果使用数组下标作为对象映射，还需要修正被移动元素对应的索引。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/TArray/RemoveSwap?utm_source=chatgpt.com)

---

# 九、对象池优化（Object Pool）

## 9.1 为什么 SpawnActor 和 Destroy 有开销？

动作游戏中可能频繁创建：

- 子弹。
- 技能投射物。
- 伤害飘字。
- 命中特效。
- 临时碰撞体。
- 掉落物。

普通实现：

```cpp
AProjectile* Projectile =
    GetWorld()->SpawnActor<AProjectile>(
        ProjectileClass,
        SpawnTransform
    );
```

命中后：

```cpp
Projectile->Destroy();
```

Actor 的创建可能涉及：

1. UObject 内存分配与初始化。
2. 属性初始化。
3. 组件创建与注册。
4. 碰撞和物理状态创建。
5. 渲染状态创建。
6. Construction Script。
7. BeginPlay 等生命周期逻辑。

销毁也可能涉及组件注销、物理和渲染状态移除，以及后续 GC 工作。

---

## 9.2 对象池原理

提前创建一批对象，使用时激活，使用结束后回收到池中。

```mermaid
flowchart TD
    A["初始化对象池"] --> B["空闲对象列表"]
    B --> C{"需要发射子弹"}
    C --> D["取出空闲对象"]
    D --> E["重置状态并激活"]
    E --> F["飞行与命中"]
    F --> G["关闭相关功能"]
    G --> H["回收到对象池"]
    H --> B
```

### 简化 C++ 示例

```cpp
UPROPERTY()
TArray<TObjectPtr<AProjectile>> FreeProjectiles;
```

获取对象：

```cpp
AProjectile* UProjectilePool::Acquire(
    const FTransform& Transform)
{
    AProjectile* Projectile = nullptr;

    while (!FreeProjectiles.IsEmpty())
    {
        Projectile = FreeProjectiles.Pop(
            EAllowShrinking::No
        );

        if (IsValid(Projectile))
        {
            break;
        }
    }

    if (!IsValid(Projectile))
    {
        Projectile =
            GetWorld()->SpawnActor<AProjectile>(
                ProjectileClass,
                Transform
            );
    }

    if (IsValid(Projectile))
    {
        // 项目自定义方法，负责重置位置、速度和生命周期
        Projectile->ActivateProjectile(Transform);
    }

    return Projectile;
}
```

回收对象：

```cpp
void UProjectilePool::Release(AProjectile* Projectile)
{
    if (!IsValid(Projectile) || Projectile->IsInPool())
    {
        return;
    }

    // 项目自定义方法，清理上一次使用的状态
    Projectile->DeactivateProjectile();

    FreeProjectiles.Add(Projectile);
}
```

### 对象回收时需要清理哪些状态？

| 状态 | 处理方式 |
|---|---|
| Actor 显示 | SetActorHiddenInGame |
| Actor Tick | SetActorTickEnabled |
| 组件 Tick | 单独关闭 |
| 碰撞 | SetActorEnableCollision |
| 移动速度 | 清零并停止移动组件 |
| 定时器 | 清理相关 TimerHandle |
| 委托 | 解除上一次绑定 |
| 命中记录 | 清空历史命中对象 |
| 生命周期 | 重置 LifeSpan |
| 特效 | 停止并重置 |
| 网络状态 | 根据复制和休眠设计重置 |

### 对象池的缺点

- 增加常驻内存。
- 增加状态管理复杂度。
- 容易出现历史状态残留。
- 池中 UObject 仍然可能增加 GC 引用管理成本。
- 联机游戏中复用复制 Actor 更加复杂。

对象池适合创建销毁频繁、初始化成本较高且容易重置的对象。

---

# 十、CPU 分支预测优化

## 10.1 CPU 流水线（Pipeline）

现代 CPU 会将指令执行拆分成多个阶段。

简化模型：

```mermaid
flowchart LR
    A["取指"] --> B["译码"]
    B --> C["执行"]
    C --> D["访存"]
    D --> E["写回"]
```

CPU 可以让不同指令同时处于不同的执行阶段，提高吞吐量。

但是遇到条件分支时：

```cpp
if (HP > 0)
{
    UpdateEnemy();
}
```

CPU 在条件最终计算出来之前，可能还无法确定下一步应该执行哪一段指令。

因此会使用 Branch Prediction（分支预测）。

---

## 10.2 什么是分支预测？

CPU 根据历史执行情况，提前预测条件是否成立，并推测执行后续指令。

如果预测正确，就可以继续高效执行。

如果预测错误，则需要丢弃错误路径上的推测结果，并从正确路径继续执行，产生额外开销。

这类开销可以通过硬件性能分析工具中的分支预测失败指标进行分析。[intel.com](https://www.intel.com/content/www/us/en/docs/vtune-profiler/user-guide/2025-1/cpu-metrics-reference.html?utm_source=chatgpt.com)

---

## 10.3 哪种分支容易预测？

### 情况一，状态变化具有规律

| 顺序 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| 是否存活 | 是 | 是 | 是 | 是 | 是 | 是 | 否 | 否 |

### 情况二，状态随机分布

| 顺序 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| 是否存活 | 是 | 否 | 是 | 是 | 否 | 否 | 是 | 否 |

当分支结果缺少可学习的规律时，预测失败概率通常会提高。

---

## 10.4 如何优化分支？

### 优化方式一，按照状态分组

原始代码：

```cpp
for (FEnemyData& Enemy : Enemies)
{
    if (Enemy.bDead)
    {
        continue;
    }

    if (Enemy.bInCombat)
    {
        UpdateCombat(Enemy);
    }
    else
    {
        UpdateIdle(Enemy);
    }
}
```

优化后：

```cpp
// 战斗怪物集中更新
for (FEnemyData& Enemy : CombatEnemies)
{
    UpdateCombat(Enemy);
}

// 待机怪物集中更新
for (FEnemyData& Enemy : IdleEnemies)
{
    UpdateIdle(Enemy);
}
```

这样既减少了重复状态判断，也使同一批数据执行相近的逻辑。

特别适合状态变化频率低于遍历频率的场景。

### 优化方式二，提前返回

```cpp
void UpdateEnemy(FEnemyData& Enemy)
{
    if (Enemy.bDead)
    {
        return;
    }

    if (!Enemy.bActive)
    {
        return;
    }

    if (!Enemy.bInRange)
    {
        return;
    }

    // 最后执行昂贵逻辑
    UpdateComplexAI(Enemy);
}
```

将廉价且排除率高的条件放在昂贵操作之前。

### 优化方式三，适当使用无分支计算

```cpp
HP = FMath::Max(0.0f, HP - Damage);
```

编译器有机会将其转换为高效的最大值指令或条件选择指令。

不过，频繁出现 `if` 不一定意味着性能差。如果一个分支能够跳过昂贵计算，保留它通常更加划算。

---

# 十一、SIMD 向量化优化

## 11.1 什么是 SIMD？

SIMD 全称为：

**Single Instruction Multiple Data，单指令多数据。**

一条指令同时处理多个数据。

常见 SIMD 指令集：

| 指令集 | 常见平台 | 向量宽度 |
|---|---|---:|
| SSE | x86 | 128 bit |
| AVX | x86 | 256 bit |
| AVX2 | x86 | 256 bit |
| AVX-512 | 部分 x86 | 512 bit |
| NEON | ARM | 128 bit |

一个 float 占用 32 bit。

因此一条 256 bit 的浮点向量指令理论上可以同时处理 8 个 float。

---

## 11.2 普通计算与 SIMD 计算

假设需要更新 8 个对象的位置。

普通标量计算的逻辑为：

\[
P_i=P_i+V_i\times\Delta t
\]

向量化之后，一组多个位置可以一起参与计算。

\[
\begin{bmatrix}
P_0\\P_1\\P_2\\P_3
\end{bmatrix}
=
\begin{bmatrix}
P_0\\P_1\\P_2\\P_3
\end{bmatrix}
+
\begin{bmatrix}
V_0\\V_1\\V_2\\V_3
\end{bmatrix}
\times\Delta t
\]

适合 SIMD 的代码：

```cpp
void UpdatePositions(
    float* Positions,
    const float* Velocities,
    int32 Count,
    float DeltaTime)
{
    for (int32 i = 0; i < Count; ++i)
    {
        Positions[i] += Velocities[i] * DeltaTime;
    }
}
```

如果数据布局、内存别名关系和编译选项满足条件，编译器可以自动完成向量化。

---

## 11.3 游戏中哪些模块适合 SIMD？

| 模块 | 适合的计算 |
|---|---|
| 骨骼动画 | 批量骨骼矩阵和变换 |
| 物理系统 | 向量运算、约束求解 |
| 碰撞检测 | 批量 AABB 检测 |
| 粒子系统 | 位置与速度更新 |
| 弹幕系统 | 大量轨迹计算 |
| AI | 批量距离和方向判断 |
| 渲染系统 | 视锥体剔除 |
| 战斗系统 | 大规模范围目标筛选 |

### SIMD 与多线程有什么区别？

| 对比项 | SIMD | 多线程 |
|---|---|---|
| 并行层级 | 单核心中的数据并行 | 多核心任务并行 |
| 并行单位 | 多个数据 | 多个任务 |
| 典型场景 | 批量数学运算 | 动画、AI、物理任务 |
| 主要限制 | 数据布局、分支、带宽 | 同步、调度、任务依赖 |

两种技术可以结合使用。

例如多个工作线程分别负责一部分怪物，每个线程内部再通过 SIMD 批量计算距离。

---

# 十二、多线程优化（重点）

## 12.1 为什么需要多线程？

假设游戏线程需要串行执行以下任务。

| 任务 | 耗时 |
|---|---:|
| AI 计算 | 4 ms |
| 动画计算 | 5 ms |
| 物理计算 | 3 ms |
| 战斗计算 | 4 ms |
| 其他逻辑 | 4 ms |
| 总计 | 20 ms |

如果这些任务中的部分工作可以独立并行执行，就有机会缩短关键路径。

```mermaid
flowchart TD
    A["游戏线程准备数据"] --> B["Worker 1 AI 计算 4 ms"]
    A --> C["Worker 2 动画计算 5 ms"]
    A --> D["Worker 3 物理计算 3 ms"]
    A --> E["游戏线程战斗计算 4 ms"]
    B --> F["同步结果"]
    C --> F
    D --> F
    E --> F
    F --> G["后续逻辑 4 ms"]
```

在这个理想示例中，不考虑准备数据及同步开销：

\[
T=\max(4,5,3,4)+4=9ms
\]

实际项目中物理、移动、动画和战斗往往存在依赖，需要先拆分出能够独立执行的计算阶段。

---

## 12.2 UE5 常用多线程方案

| 技术 | 适用场景 |
|---|---|
| FRunnable | 长时间运行的独立线程 |
| FQueuedThreadPool | 线程池任务 |
| Async | 异步任务 |
| AsyncTask | 向指定线程派发任务 |
| TaskGraph | 任务调度和依赖关系 |
| UE::Tasks | 任务系统、任务依赖 |
| ParallelFor | 大量独立循环计算 |

---

## 12.3 ParallelFor 并行计算

假设需要计算 10000 个怪物与玩家之间的距离。

### 单线程版本

```cpp
for (int32 i = 0; i < Positions.Num(); ++i)
{
    Distances[i] = FVector3f::DistSquared(
        Positions[i],
        PlayerLocation
    );
}
```

### 多线程版本

```cpp
#include "Async/ParallelFor.h"

void CalculateDistances(
    const TArray<FVector3f>& Positions,
    const FVector3f& PlayerLocation,
    TArray<float>& OutDistances)
{
    // 提前分配输出空间
    OutDistances.SetNumUninitialized(Positions.Num());

    ParallelFor(
        Positions.Num(),
        [&Positions, &OutDistances, PlayerLocation](int32 Index)
        {
            // 每个任务只写入自己的下标
            OutDistances[Index] =
                FVector3f::DistSquared(
                    Positions[Index],
                    PlayerLocation
                );
        }
    );

    // ParallelFor返回时，本轮循环任务已经完成
}
```

### 为什么这段代码可以并行？

- 输入数组只读。
- 输出数组提前分配。
- 每个任务写入独立位置。
- 循环迭代之间没有数据依赖。
- 计算过程中没有修改数组结构。

### 错误写法

```cpp
ParallelFor(
    Positions.Num(),
    [&](int32 Index)
    {
        // 错误！多个线程同时修改TArray结构
        Results.Add(Positions[Index]);
    }
);
```

`Add` 可能修改数组长度、容量以及底层内存地址，产生数据竞争。

更合理的方式是预分配后按索引写入，或者每个任务维护自己的局部结果，最后统一合并。

此外，10000 次简单距离计算未必足够覆盖并行调度成本，需要实测单线程和并行版本的分界点。

---

## 12.4 为什么不能在工作线程中随意操作 Actor？

错误示例：

```cpp
ParallelFor(
    Enemies.Num(),
    [&](int32 Index)
    {
        Enemies[Index]->SetActorLocation(NewLocation);

        Enemies[Index]->Destroy();
    }
);
```

这些操作可能涉及：

- UObject 生命周期。
- World 对象管理。
- 组件注册状态。
- 碰撞状态。
- 渲染状态。
- 与其他游戏线程逻辑共享的数据。

绝大多数常规 Gameplay API 应当在游戏线程调用，除非相关接口明确支持其他线程。

### 推荐架构

```mermaid
flowchart TD
    A["Game Thread 收集位置、速度、状态快照"]
    A --> B["Worker Threads 批量计算"]
    B --> C["输出纯数据结果"]
    C --> D["Game Thread 检查对象有效性"]
    D --> E["更新 Actor 与游戏状态"]
```

例如：

```cpp
struct FEnemyInput
{
    FVector3f Position;
    FVector3f Velocity;
};

struct FEnemyOutput
{
    FVector3f NewPosition;
};
```

工作线程：

```cpp
ParallelFor(
    Inputs.Num(),
    [&](int32 Index)
    {
        const FEnemyInput& Input = Inputs[Index];

        Outputs[Index].NewPosition =
            Input.Position +
            Input.Velocity * DeltaTime;
    }
);
```

游戏线程：

```cpp
for (int32 i = 0; i < Outputs.Num(); ++i)
{
    if (AEnemy* Enemy = EnemyRefs[i].Get())
    {
        Enemy->SetActorLocation(
            FVector(Outputs[i].NewPosition)
        );
    }
}
```

这里仅用于说明数据并行与结果提交的分工。实际使用 `CharacterMovementComponent` 的角色还需要遵守移动、碰撞及网络预测流程。

如果任务跨帧执行，还需要处理对象销毁、数据过期和任务结果版本问题。

---

## 12.5 Amdahl 定律（阿姆达尔定律）

为什么 CPU 有 8 个核心，性能不能提高 8 倍？

假设程序中可以并行的部分占比为 \(P\)，处理核心数量为 \(N\)。

理论最大加速比：

\[
S=\frac{1}{(1-P)+\frac{P}{N}}
\]

假设：

- 80% 的逻辑可以并行。
- 20% 的逻辑必须串行。
- CPU 有 8 个核心。

那么：

\[
S=\frac{1}{0.2+\frac{0.8}{8}}
\]

\[
S\approx3.33
\]

即使核心数量无限增加：

\[
S_{max}=\frac{1}{0.2}=5
\]

| CPU 核心数量 | 理论加速比 |
|---|---:|
| 1 | 1 倍 |
| 2 | 1.67 倍 |
| 4 | 2.5 倍 |
| 8 | 3.33 倍 |
| 16 | 4 倍 |
| 无限 | 5 倍 |

这说明减少串行逻辑、缩短任务依赖链非常重要。

---

# 十三、多线程同步优化

## 13.1 锁竞争（Lock Contention）

假设多个工作线程需要将计算结果写入同一个数组。

```cpp
FCriticalSection Mutex;

ParallelFor(
    Num,
    [&](int32 Index)
    {
        const FResult Result = Calculate(Index);

        FScopeLock Lock(&Mutex);

        Results.Add(Result);
    }
);
```

虽然锁保证了访问安全，但同一时刻只有一个线程能够进入临界区。

如果每次循环都需要加锁，就会产生大量同步开销。

### 优化方案

每个任务使用自己的局部数组。

```cpp
TArray<TArray<FResult>> LocalResults;

LocalResults.SetNum(BatchCount);

ParallelFor(
    BatchCount,
    [&](int32 BatchIndex)
    {
        TArray<FResult>& Local = LocalResults[BatchIndex];

        const int32 Start = BatchIndex * BatchSize;

        const int32 End = FMath::Min(
            Start + BatchSize,
            Num
        );

        Local.Reserve(End - Start);

        for (int32 i = Start; i < End; ++i)
        {
            Local.Add(Calculate(i));
        }
    }
);

// 并行计算完成后统一合并
for (const TArray<FResult>& Local : LocalResults)
{
    Results.Append(Local);
}
```

这样可以将大量细粒度锁竞争转换为批量结果合并。

---

## 13.2 False Sharing（伪共享）

这是中高级 C++ 性能优化面试的重点。

假设存在：

```cpp
struct FThreadCounters
{
    int32 CountA;
    int32 CountB;
};
```

线程 A 不断修改 `CountA`。

线程 B 不断修改 `CountB`。

从逻辑上看，两者操作的是不同变量。

但是两个变量可能位于同一个 CPU 缓存行中。

| 同一个 64 字节缓存行 |
|---|
| CountA · CountB · 其他数据 |

当 CPU 核心 A 修改 CountA 时，缓存一致性机制可能使核心 B 中对应缓存行失效。

核心 B 修改 CountB 时，又需要重新获得该缓存行的写权限。

这样缓存行在多个核心之间频繁转移，造成性能损耗。

这就是伪共享。Intel 的性能分析工具也提供了针对 False Sharing 的诊断方法。[intel.com](https://www.intel.com/content/www/us/en/docs/vtune-profiler/cookbook/2023-0/tuning-recipes.html?utm_source=chatgpt.com)

### 优化方式一，使用缓存行对齐

假设目标平台缓存行为 64 字节：

```cpp
struct alignas(64) FThreadCounter
{
    int64 Count = 0;
};

FThreadCounter Counters[8];
```

每个计数器占用独立的对齐区域，降低伪共享风险。

### 优化方式二，局部计算后统一写回

```cpp
int64 LocalCount = 0;

for (int32 i = Start; i < End; ++i)
{
    if (Check(i))
    {
        ++LocalCount;
    }
}

// 最后只写入一次
Counters[ThreadIndex].Count = LocalCount;
```

这样可以进一步减少跨核心缓存一致性开销。

---

## 13.3 原子操作一定比锁快吗？

不一定。

```cpp
std::atomic<int32> Counter;

Counter.fetch_add(
    1,
    std::memory_order_relaxed
);
```

虽然不需要显式互斥锁，但如果几十个线程同时修改同一个原子变量，这个变量对应的缓存行依然可能在核心间频繁转移。

原子操作依然存在竞争和同步成本。

对于批量统计任务，通常优先考虑：

1. 每个线程局部统计。
2. 最后统一汇总。
3. 尽量减少共享写入次数。

---

## 13.4 避免立即等待异步任务

```cpp
auto Task = UE::Tasks::Launch(
    UE_SOURCE_LOCATION,
    []()
    {
        return CalculateAI();
    }
);

// 立即等待
Task.Wait();
```

如果主线程派发任务后马上等待，就很难发挥异步重叠的优势。

更合理的设计是先派发任务，然后执行其他独立工作，在真正需要结果的时候再同步。

Epic 的任务系统文档也建议尽可能通过任务依赖关系组织工作，减少主动等待。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/tasks-systems-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 十四、UE5 动画系统 CPU 优化

动作游戏中，骨骼动画往往是非常重要的 CPU 开销来源。

## 14.1 骨骼动画主要消耗在哪里？

简化流程：

```mermaid
flowchart TD
    A["Animation Update 动画更新"] --> B["状态机与动画参数"]
    B --> C["Animation Evaluation 动画求值"]
    C --> D["动画采样与解压"]
    D --> E["姿势混合"]
    E --> F["IK 与骨骼控制"]
    F --> G["生成最终骨骼变换"]
    G --> H["提交蒙皮等后续处理"]
```

常见的开销包括：

- 动画蓝图 Event Graph。
- 状态机转换判断。
- 动画序列采样与解压。
- BlendSpace 多动画混合。
- Montage 和 Slot。
- Layered Blend Per Bone。
- IK。
- Control Rig。
- 骨骼变换计算。
- 动画通知和后处理。

假设场景中有 500 个角色，每个角色有 150 根骨骼。

\[
500\times150=75000
\]

每帧可能涉及数万根骨骼的变换及多层动画计算。

---

## 14.2 动画并行计算

尽量将符合线程安全要求的动画更新与求值逻辑放到工作线程。

UE5 常见优化手段：

- Multi-Threaded Animation Update。
- Blueprint Thread Safe Update Animation。
- Property Access。
- Animation Fast Path。
- 减少动画蓝图 Event Graph 中的复杂操作。

动画蓝图 Event Graph 通常运行在游戏线程，而符合条件的线程安全函数可以利用并行动画更新。[Epic Developer Community](https://dev.epicgames.com/documentation/de-de/unreal-engine/animation-optimization-in-unreal-engine?utm_source=chatgpt.com)

需要注意，Root Motion、特定动画节点和游戏线程依赖可能限制部分并行能力，需要通过 Insights 确认实际执行位置。

---

## 14.3 Animation LOD（动画细节层级）

可以根据角色重要程度调整动画复杂度。

| 角色类型 | 动画更新 | IK | 骨骼复杂度 |
|---|---|---|---|
| 玩家角色 | 全频率 | 完整 | 高 |
| 当前战斗 Boss | 全频率 | 完整或按需 | 高 |
| 近距离怪物 | 高频 | 部分 | 中高 |
| 中距离怪物 | 降频 | 简化 | 中 |
| 远距离怪物 | 低频 | 关闭非必要 IK | 低 |
| 不可见且无逻辑需求的怪物 | 按需停止 | 关闭 | 最低 |

常用机制包括：

- Skeletal Mesh LOD。
- Bone Reduction，骨骼裁剪。
- URO，Update Rate Optimization，更新频率优化。
- Animation Budget Allocator，动画预算分配器。
- Visibility Based Anim Tick Option，基于可见性的动画更新设置。

Animation Budget Allocator 可以根据角色重要程度与预算动态调整骨骼网格的动画更新工作量。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-budget-allocator-in-unreal-engine?utm_source=chatgpt.com)

### 动作游戏特别需要注意

假设武器攻击检测依赖手部骨骼 Socket。

```cpp
const FVector SwordTip =
    Mesh->GetSocketLocation(TEXT("SwordTip"));
```

如果动画降频后，骨骼变换没有及时刷新，那么武器轨迹检测可能出现：

- 轨迹位置错误。
- 攻击漏判。
- 武器穿透。
- 客户端与服务器判定不一致。

专用服务器没有正常的可见性渲染过程，更需要明确配置骨骼姿势与骨骼变换刷新策略。

对于关键战斗角色，可以在攻击窗口中保证必要的骨骼刷新频率，或者使用独立烘焙的战斗轨迹数据。

---

# 十五、UE5 物理系统 CPU 优化

## 15.1 物理系统的主要开销

| 模块 | 开销来源 |
|---|---|
| Broad Phase | 粗检测、空间结构维护 |
| Narrow Phase | 精确几何相交检测 |
| Contact Generation | 接触点生成 |
| Solver | 刚体约束求解 |
| CCD | 连续碰撞检测 |
| Overlap | 重叠检测和事件维护 |
| Scene Query | Raycast、Sweep、Overlap |
| Sub-Stepping | 多个物理子步 |

---

## 15.2 减少碰撞体复杂度

通常在相近条件下，简单几何体的检测成本更低。

| 碰撞体 | 一般计算成本 |
|---|---|
| Sphere 球体 | 低 |
| Capsule 胶囊体 | 较低 |
| Box 盒体 | 较低 |
| Convex 凸包 | 较高 |
| Triangle Mesh 三角网格 | 取决于候选三角形和加速结构 |

常见项目做法：

- 角色移动使用胶囊体。
- 技能范围使用球体、盒体或胶囊体。
- 受击判定使用精简的骨骼碰撞体。
- 静态复杂场景按需使用复杂碰撞。
- 避免所有骨骼都开启完整物理模拟。

---

## 15.3 使用碰撞过滤

UE5 中可以根据实际需求设置：

```cpp
CollisionComponent->SetCollisionEnabled(
    ECollisionEnabled::QueryOnly
);
```

只需要查询、无需参与刚体物理模拟的组件，可以使用 `QueryOnly`。

完全不需要碰撞时：

```cpp
CollisionComponent->SetCollisionEnabled(
    ECollisionEnabled::NoCollision
);
```

还可以配置 Collision Channel 和 Response。

```cpp
CollisionComponent->SetCollisionResponseToAllChannels(
    ECR_Ignore
);

CollisionComponent->SetCollisionResponseToChannel(
    ECC_Pawn,
    ECR_Overlap
);
```

尽量在碰撞系统的过滤阶段排除无关对象。

---

## 15.4 动作游戏中的武器检测优化

低效方案是每个角色每一帧都进行完整武器轨迹检测，即使当前处于待机状态。

更合理的方案：

```mermaid
flowchart TD
    A["技能开始"] --> B["播放攻击动画"]
    B --> C["进入攻击有效窗口"]
    C --> D["采集武器 Socket"]
    D --> E["执行 Sweep 轨迹检测"]
    E --> F["过滤无效目标与重复命中"]
    F --> G{"攻击窗口结束"}
    G -->|否| D
    G -->|是| H["关闭检测并清理记录"]
```

具体优化包括：

- 仅在攻击有效窗口执行查询。
- 通过碰撞通道过滤目标。
- 根据武器速度决定采样密度。
- 使用合适的 Sphere Sweep 或 Capsule Sweep。
- 对单次攻击进行目标去重。
- 避免在正式版本中开启大量调试绘制。
- 根据需要选择单命中或多命中查询。

对于高速旋转武器，过度降低检测频率可能导致漏判，应结合轨迹插值和子步采样处理。

---

# 十六、AI 系统 CPU 优化

假设动作游戏场景中有大量怪物。

每个怪物都可能执行：

- 玩家感知。
- 目标选择。
- 视线检测。
- 行为树。
- 寻路。
- 避障。
- 技能决策。
- 战斗状态判断。

如果所有逻辑都每帧执行，CPU 开销会非常高。

## 16.1 AI LOD（AI 分级更新）

根据怪物重要程度分配计算预算。

| 等级 | 场景 | 更新策略示例 |
|---|---|---|
| LOD 0 | 当前战斗 Boss | 高精度决策、完整战斗逻辑 |
| LOD 1 | 近距离战斗怪物 | 高频决策、正常移动 |
| LOD 2 | 中距离怪物 | 降低感知与寻路频率 |
| LOD 3 | 远距离怪物 | 简化状态模拟 |
| LOD 4 | 极远且无交互需求 | 休眠或抽象模拟 |

UE5 中可以结合 Significance Manager（重要性管理器）实现类似的分级策略。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/significance-manager-in-unreal-engine?utm_source=chatgpt.com)

---

## 16.2 减少寻路次数

低效实现：

```cpp
void AEnemyAIController::Tick(float DeltaTime)
{
    MoveToActor(Player);
}
```

每帧重复提交移动请求，可能产生不必要的路径更新、中断和状态处理。

优化思路：

```cpp
// 目标位置发生明显变化时重新提交路径请求
if (FVector::DistSquared(
        LastRequestLocation,
        TargetLocation) > RepathDistanceSq)
{
    RequestNewPath(TargetLocation);

    LastRequestLocation = TargetLocation;
}
```

同时还需要处理路径失效、目标变化、阻挡和寻路失败等情况。

其他常用手段：

- 使用导航系统已有的目标跟踪能力。
- 限制每帧寻路请求数量。
- 异步寻路。
- 避免大量怪物同时重新寻路。
- 大规模群体移动时考虑流场等方案。

---

## 16.3 视线检测分层过滤

低效方案是所有怪物直接对所有目标执行射线检测。

更合理的检测顺序：

1. 阵营判断。
2. 存活状态判断。
3. 距离平方判断。
4. 视野角度点积判断。
5. 对剩余候选执行 Line Trace。
6. 根据结果更新感知状态。

将物理射线查询放到必要的候选筛选之后，通常能够明显减少昂贵的场景查询。

---

# 十七、GC 与 UObject 优化

## 17.1 GC 为什么会消耗 CPU？

UE 的 UObject 使用垃圾回收机制管理生命周期。

简化流程：

```mermaid
flowchart TD
    A["Root Set 根对象集合"] --> B["遍历可达引用"]
    B --> C["标记可达 UObject"]
    C --> D["识别不可达对象"]
    D --> E["执行销毁与资源清理"]
    E --> F["回收相关内存"]
```

GC 开销可能受到以下因素影响：

- UObject 总数量。
- UObject 之间的引用关系。
- 根对象和可达对象数量。
- 被销毁对象数量。
- 对象销毁阶段的资源清理工作。
- GC Cluster 和增量处理配置。

---

## 17.2 如何优化 GC？

### 减少不必要的 UObject

例如大量临时战斗数据：

```cpp
UCLASS()
class UDamageData : public UObject
{
    GENERATED_BODY()
};
```

如果只是保存一次伤害数据，可以考虑使用轻量值类型：

```cpp
USTRUCT()
struct FDamageData
{
    GENERATED_BODY()

    float Damage = 0.0f;

    bool bCritical = false;

    FVector HitLocation = FVector::ZeroVector;
};
```

普通结构体自身不会独立成为一个需要 GC 管理的 UObject。

但如果结构体中包含需要追踪的 UObject 引用，仍然需要正确设置引用管理。

### 常见 GC 优化策略

- 减少战斗过程中频繁 `NewObject`。
- 合理使用对象池。
- 减少无意义的长生命周期强引用。
- 避免在关键战斗阶段主动触发完整 GC。
- 根据引擎版本和项目情况评估增量 GC。
- 利用加载界面等合适时机处理集中清理。
- 使用 Unreal Insights 分析 GC 各阶段的具体开销。

需要注意，GC 优化不能以破坏对象生命周期安全为代价。

---

# 十八、渲染线程 CPU 优化

很多人认为渲染优化全部属于 GPU 优化，实际上 CPU 在渲染过程中也承担了大量工作。

## 18.1 Draw Call 为什么消耗 CPU？

CPU 需要参与：

- 可见性判断。
- 材质与渲染状态处理。
- Mesh Draw Command 的生成与管理。
- 排序和批次组织。
- 渲染资源绑定。
- 图形 API 指令录制与提交。

即使 GPU 绘制某个物体本身非常快，大量独立物体依然可能导致渲染线程压力增加。

---

## 18.2 常用优化方式

| 优化手段 | CPU 优化原理 |
|---|---|
| ISM | 批量管理相同静态网格实例 |
| HISM | 利用层次结构管理大量实例 |
| Mesh Merge | 减少独立组件和提交工作 |
| 材质合并 | 减少部分批次及状态变化 |
| HLOD | 远距离使用代理资源 |
| 距离剔除 | 减少需要处理的场景对象 |
| 视锥体剔除 | 排除视野外对象 |
| 遮挡剔除 | 减少被遮挡物体的后续渲染工作 |
| 减少动态组件 | 减少场景更新与渲染状态变化 |

例如场景中有 10000 块相同的石头。

如果每块石头都是独立 Actor 和独立 StaticMeshComponent，就可能产生大量对象和组件管理开销。

使用 ISM 或 HISM 可以将它们以实例方式管理，从而减少部分 CPU 工作。

实际 Draw Call 数量还会受到材质槽、LOD、阴影、渲染 Pass 和具体渲染路径影响。

---

# 十九、UI 系统 CPU 优化

UE5 中 UI 主要涉及 UMG 和底层 Slate。

常见开销包括：

- Widget Tick。
- 属性绑定。
- Layout 布局计算。
- Prepass。
- Paint 绘制。
- Widget 树遍历。
- 大量 Widget 创建销毁。

## 19.1 避免每帧属性轮询

低效做法：

```cpp
float UHealthWidget::GetHealthPercent() const
{
    return Character->GetHP() /
           Character->GetMaxHP();
}
```

如果作为频繁求值的绑定函数，即使血量没有变化，也可能反复执行。

优化后：

```cpp
void UHealthWidget::OnHealthChanged(
    float HP,
    float MaxHP)
{
    const float Percent =
        MaxHP > 0.0f ? HP / MaxHP : 0.0f;

    HealthBar->SetPercent(Percent);
}
```

只在血量发生变化时更新。

---

## 19.2 Invalidation（失效缓存）

对于长期保持不变的 UI，可以缓存布局和绘制信息。

当相关属性发生变化时，再使对应缓存失效并重新计算。

适合：

- 静态背景。
- 固定图标。
- 菜单框架。
- 长时间不变化的文本。

频繁变化的部分需要合理拆分，避免导致大范围失效。Epic 的 UMG 优化指南也建议将缓存重点放在不经常变化的 Widget 上。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/optimization-guidelines-for-umg-in-unreal-engine?utm_source=chatgpt.com)

其他常见优化：

- 长列表使用 ListView 等虚拟化控件。
- 伤害飘字使用对象池。
- 隐藏不需要更新的界面并停止相关业务逻辑。
- 减少深层 Widget 嵌套。
- 避免频繁修改会触发布局重算的属性。
- 按需使用 Retainer Box。

---

# 二十、如何使用 Unreal Insights 定位 CPU 瓶颈

这一部分是实际工作和面试中非常重要的内容。

## 20.1 第一步，使用 Stat 命令

### stat unit

```text
stat unit
```

显示主要线程和帧耗时。

| 指标 | 含义 |
|---|---|
| Frame | 整体帧耗时 |
| Game | 游戏线程耗时 |
| Draw | 渲染线程耗时 |
| GPU | GPU 耗时 |
| RHIT | RHI 线程耗时 |

Epic 官方也将其作为快速判断性能瓶颈的基本工具。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/stat-commands-in-unreal-engine?utm_source=chatgpt.com)

其他常用命令：

| 命令 | 作用 |
|---|---|
| `stat fps` | 显示帧率 |
| `stat unitgraph` | 显示各线程耗时曲线 |
| `stat game` | 游戏线程相关统计 |
| `stat anim` | 动画系统统计 |
| `stat physics` | 物理统计 |
| `stat collision` | 碰撞相关统计 |
| `stat slate` | UI 开销 |
| `stat scenerendering` | 场景渲染统计 |
| `stat rhi` | RHI 资源与绘制统计 |
| `stat memory` | 内存统计 |
| `stat startfile` | 开始录制 Stats 数据 |
| `stat stopfile` | 停止录制 Stats 数据 |

具体 Stat 分组的可用性取决于 UE5 版本与构建配置。

---

## 20.2 第二步，使用 Unreal Insights 采集数据

可以通过启动参数开启 Trace。

```text
MyGame.exe -trace=default,task -tracehost=127.0.0.1
```

其中 `task` 可以帮助观察任务调度和任务之间的依赖关系。

在 Timing Insights 中可以查看 CPU 各线程时间轴、GPU 轨道、计时器统计和调用关系。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/timing-insights-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

建议优先在接近正式发布环境的 Development 或 Test 包中验证，并在真实目标设备上进行测试。

编辑器中的性能数据可能受到编辑器自身逻辑、调试功能和资源处理的干扰。

---

## 20.3 第三步，添加自定义性能埋点

```cpp
#include "ProfilingDebugging/CpuProfilerTrace.h"
```

```cpp
void UCombatManager::UpdateCombat()
{
    TRACE_CPUPROFILER_EVENT_SCOPE(UpdateCombat);

    {
        TRACE_CPUPROFILER_EVENT_SCOPE(FindTargets);

        FindTargets();
    }

    {
        TRACE_CPUPROFILER_EVENT_SCOPE(CheckHit);

        CheckHit();
    }

    {
        TRACE_CPUPROFILER_EVENT_SCOPE(CalculateDamage);

        CalculateDamage();
    }

    {
        TRACE_CPUPROFILER_EVENT_SCOPE(ApplyDamage);

        ApplyDamage();
    }
}
```

在开启对应 Trace 通道并且构建支持 CPU 追踪时，就可以在 Unreal Insights 中查看这些作用域的耗时。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/developer-guide-to-tracing-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

假设得到以下分析结果。

| 函数 | 单帧累计耗时 |
|---|---:|
| UpdateCombat | 8.0 ms |
| ├ FindTargets | 4.5 ms |
| ├ CheckHit | 2.3 ms |
| ├ CalculateDamage | 0.3 ms |
| └ ApplyDamage | 0.9 ms |

此时优先排查目标搜索和碰撞判定。

即使将伤害计算完全优化掉，最多也只能节省 0.3 ms。

---

## 20.4 Inclusive Time 与 Exclusive Time

这是使用性能分析工具时必须掌握的概念。

假设函数调用如下：

```cpp
void UpdateCombat()
{
    FindTargets();

    CheckHit();

    CalculateDamage();

    // 自身逻辑
}
```

耗时为：

| 函数 | 耗时 |
|---|---:|
| FindTargets | 4 ms |
| CheckHit | 2 ms |
| CalculateDamage | 1 ms |
| UpdateCombat 自身 | 1 ms |

那么：

### Inclusive Time（包含子调用的耗时）

\[
4+2+1+1=8ms
\]

### Exclusive Time（自身独占耗时）

\[
8-4-2-1=1ms
\]

| 指标 | 含义 |
|---|---|
| Inclusive Time | 当前计时作用域及其中嵌套子作用域的总时间 |
| Exclusive Time | 扣除已记录嵌套子作用域后的时间 |
| Count | 作用域执行次数 |
| Average | 平均单次耗时 |
| Max | 最大单次耗时 |

Unreal Insights 的 Timers 面板可以对选定时间范围内的计时事件进行统计和排序。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-the-timers-and-counters-tabs-in-unreal-insights-for-unreal-engine?lang=zh-CN\&utm_source=chatgpt.com)

需要注意，独占耗时中也可能包含未埋点的函数以及等待时间。

---

## 20.5 第四步，区分计算耗时与等待耗时

假设在 Unreal Insights 中发现 Game Thread 耗时 20 ms。

进一步分析：

| 内容 | 耗时 |
|---|---:|
| 游戏逻辑计算 | 6 ms |
| 动画更新 | 2 ms |
| UI | 1 ms |
| 等待工作线程 | 8 ms |
| 等待渲染线程 | 3 ms |

此时真正值得优先调查的是等待的原因。

例如：

- 动画工作线程是否负载过高？
- 是否有某个任务执行时间特别长？
- 是否派发任务后立即等待？
- Render Thread 是否出现拥堵？
- GPU 是否通过流水线反向阻塞 CPU？
- 是否存在锁竞争或同步加载？

**性能分析的核心是找到决定这一帧完成时间的关键路径（Critical Path）。**

多个工作线程同时各执行 5 ms，累计 CPU 工作量可能达到几十毫秒，但对帧耗时的贡献取决于它们的重叠程度以及依赖关系。

---

# 二十一、CPU 卡顿尖峰优化（Hitch）

稳定低帧率和偶发卡顿通常需要采用不同的排查方法。

## 21.1 常见卡顿原因

| 卡顿场景 | 可能原因 |
|---|---|
| 第一次释放技能 | 同步加载、资源初始化、PSO 创建 |
| 第一次出现怪物 | Actor 创建、骨骼资源加载 |
| 怪物集中死亡 | 批量销毁、掉落物生成 |
| 大量技能同时释放 | 碰撞查询、特效创建、动画更新 |
| 每隔几秒卡顿 | GC、集中定时任务 |
| 高速移动经过新区域 | World Partition、资源流送、组件注册 |
| 打开背包 | UI 大量创建、同步加载图标 |
| Boss 转阶段 | 技能资源加载、AI 和特效集中初始化 |

## 21.2 为什么不能只关注平均 FPS？

假设两个游戏测试结果如下。

| 指标 | 游戏 A | 游戏 B |
|---|---:|---:|
| 平均 FPS | 60 | 60 |
| P95 帧耗时 | 17 ms | 23 ms |
| P99 帧耗时 | 18 ms | 45 ms |
| 最差帧耗时 | 20 ms | 150 ms |

虽然平均 FPS 相同，但游戏 B 的卡顿体验会更加明显。

建议同时统计：

- 平均帧耗时。
- P95 帧耗时。
- P99 帧耗时。
- 最大帧耗时。
- 超过 33.33 ms 和 50 ms 的帧数量。
- 关键战斗阶段的连续超预算帧数。

例如 P99 帧耗时为 25 ms，表示约 99% 的采样帧耗时不超过 25 ms，仍有约 1% 的帧可能更慢。

---

# 二十二、大型动作游戏 CPU 优化实战案例

假设开发一个类似《鸣潮》的开放世界动作游戏。

某次大型战斗中存在：

- 1 名玩家。
- 1 个 Boss。
- 100 个普通怪物。
- 大量技能特效。
- 大量武器扫掠与范围攻击。
- 伤害飘字和血条。
- 多人网络同步。

以下是用于演示分析方法的假设项目数据。

## 22.1 优化前

| 模块 | 游戏线程耗时 |
|---|---:|
| AI | 4.5 ms |
| 动画相关工作 | 5.2 ms |
| 物理和碰撞 | 4.0 ms |
| 技能与战斗逻辑 | 3.0 ms |
| Actor Tick | 2.5 ms |
| UI | 2.0 ms |
| 网络同步 | 1.0 ms |
| 其他 | 1.8 ms |
| 合计 | **24.0 ms** |

假设这些是同一线程上互不重复的统计区间，且游戏线程为瓶颈。

当前帧率约为：

\[
1000\div24=41.67FPS
\]

目标为 60 FPS。

至少需要节省：

\[
24-16.67=7.33ms
\]

---

## 22.2 制订优化方案

| 模块 | 优化方案 |
|---|---|
| AI | 距离分级、事件驱动、降低感知频率、寻路预算 |
| 动画 | 动画并行、URO、骨骼 LOD、关闭远距离 IK |
| 碰撞 | 碰撞通道过滤、减少无效 Sweep、空间查询 |
| 战斗 | 缓存热数据、批量计算、优化目标搜索 |
| Tick | 关闭无用 Tick、集中调度、分帧执行 |
| UI | 血条事件更新、飘字对象池、失效缓存 |
| 内存 | 数组预分配、对象池、减少临时分配 |
| 资源 | 技能资源异步预加载、减少同步加载 |

## 22.3 优化后的目标预算

| 模块 | 优化前 | 目标耗时 | 预期节省 |
|---|---:|---:|---:|
| AI | 4.5 ms | 1.5 ms | 3.0 ms |
| 动画 | 5.2 ms | 3.0 ms | 2.2 ms |
| 物理和碰撞 | 4.0 ms | 2.0 ms | 2.0 ms |
| 技能与战斗 | 3.0 ms | 1.8 ms | 1.2 ms |
| Actor Tick | 2.5 ms | 1.0 ms | 1.5 ms |
| UI | 2.0 ms | 0.8 ms | 1.2 ms |
| 网络同步 | 1.0 ms | 0.8 ms | 0.2 ms |
| 其他 | 1.8 ms | 1.5 ms | 0.3 ms |
| 合计 | **24 ms** | **12.4 ms** | **11.6 ms** |

如果 GPU 耗时为 15 ms，渲染线程耗时为 13 ms，并且流水线能够充分重叠，那么新的瓶颈将转移至 GPU。

此时理论稳定帧率约为：

\[
1000\div15=66.67FPS
\]

这个案例中的预算属于设计示例。实际项目必须通过优化前后的重复采样进行验证，同时检查工作线程是否过载、游戏手感是否变化，以及瓶颈是否发生转移。

---

# 二十三、CPU 性能优化高频面试题

## 1. CPU 性能优化通常有哪些手段？

**参考答案：**

首先通过 Unreal Insights 定位性能瓶颈。

然后从算法、计算频率、数据布局、内存管理和并行化几个方面优化。

例如使用空间划分减少遍历次数，通过事件驱动和分帧降低 Tick 开销，通过连续内存和冷热数据分离提高缓存命中率，使用对象池减少内存申请，最后将独立计算任务并行化，并减少锁竞争和线程等待。

---

## 2. 为什么 CPU 使用率很低，游戏仍然卡顿？

**参考答案：**

游戏性能受到关键线程和任务依赖关系的限制。

如果 Game Thread 的串行逻辑已经占满一个逻辑核心，即使其他 CPU 核心处于空闲状态，整个游戏依然可能受限于游戏线程。

此外，线程同步、锁竞争、GPU 等待和资源同步加载也可能造成低 CPU 使用率下的高帧耗时。

---

## 3. 为什么数组遍历通常比链表快？

**参考答案：**

数组具有连续的内存布局，可以充分利用缓存行、空间局部性和硬件预取机制。

链表节点可能分散存储，同时存在指针追逐的数据依赖，更容易产生缓存未命中和内存访问等待。

---

## 4. AoS 和 SoA 有什么区别？

**参考答案：**

AoS 将一个对象的多个属性存储在一起，适合按对象处理完整数据。

SoA 将相同属性的数据连续存储，适合大量对象的批量计算，能够减少无关数据加载，并且更加有利于 SIMD 向量化。

实际项目中可以通过冷热数据分离，在性能和维护成本之间取得平衡。

---

## 5. 什么是 CPU 缓存行？

**参考答案：**

缓存行是 CPU 缓存与下一级存储层之间常见的数据传输和一致性管理单位。

常见 x86-64 CPU 的缓存行为 64 字节。

当 CPU 读取一个整数时，其所在缓存行的相邻数据也可能被一起加载，因此连续内存访问通常拥有更好的缓存利用率。

---

## 6. 什么是伪共享？

**参考答案：**

多个线程虽然操作不同变量，但这些变量位于同一个缓存行中。

当不同核心频繁写入这些变量时，会导致缓存一致性协议不断转移缓存行的写权限，造成性能损失。

可以通过缓存行对齐、线程局部数据和批量汇总降低开销。

---

## 7. 为什么多线程反而可能比单线程慢？

**参考答案：**

多线程存在额外的成本。

- 任务创建和调度。
- 数据复制。
- 锁竞争。
- 缓存一致性开销。
- 线程同步等待。
- 负载不均衡。
- 内存带宽竞争。

如果任务本身计算量很小，这些额外开销就可能超过并行计算节省的时间。

---

## 8. 为什么不能所有计算都放到工作线程？

**参考答案：**

部分逻辑存在严格的执行顺序和数据依赖。

UE 中大量 Actor、UObject、World 和组件操作具有游戏线程访问约束。

常见做法是游戏线程收集纯数据快照，工作线程负责独立计算，最后由游戏线程校验并提交结果。

---

## 9. Tick 和 Timer 哪个性能更好？

**参考答案：**

取决于更新频率和任务规模。

每帧都需要执行的逻辑适合 Tick，需要间隔执行的逻辑可以使用定时器或低频 Tick。

Timer 本身依然存在调度、回调和管理成本。如果大量定时器都在同一帧到期，也可能造成 CPU 尖峰。

对于状态变化触发的业务，可以优先考虑事件驱动。

---

## 10. 如何优化大量怪物的 AI？

**参考答案：**

通过 AI LOD 和重要性管理划分怪物更新等级，近距离战斗怪物保持较高的更新频率，远距离怪物降低决策、感知和寻路频率。

结合空间划分、批量计算、事件驱动和分帧调度，同时限制每帧路径请求和射线检测数量。

---

## 11. 对象池能够优化什么？有什么缺点？

**参考答案：**

对象池通过复用已经创建的对象，减少频繁的内存申请、Actor 初始化、组件注册和销毁开销。

缺点包括增加常驻内存、状态重置复杂、历史状态残留，以及可能增加 UObject 引用管理成本。

---

## 12. 为什么不能只看平均 FPS？

**参考答案：**

平均 FPS 无法准确反映偶发卡顿。

游戏可能大部分时间运行流畅，却在释放技能、加载资源或执行 GC 时出现严重尖峰。

需要结合 P95、P99、最大帧耗时和超预算帧数量综合判断游戏流畅度。

---

## 13. 如何判断 CPU 瓶颈还是 GPU 瓶颈？

**参考答案：**

首先使用 `stat unit` 查看 Game、Draw、RHIT、GPU 和 Frame 时间。

然后通过 Unreal Insights 检查各线程的执行和等待关系。

可以辅助降低渲染分辨率或关闭部分 GPU 特效，观察帧耗时是否明显变化，并排除垂直同步、限帧和其他同步等待的影响。

---

## 14. 为什么将蓝图改为 C++ 后，性能提升不明显？

**参考答案：**

蓝图主要增加的是虚拟机执行、参数传递和节点调用等开销。

如果原有蓝图的大部分耗时来自底层物理查询、寻路、动画计算或者资源加载，那么迁移到 C++ 后，这部分底层计算依然存在。

对于高频循环、复杂数学计算和大量细粒度节点调用，C++ 通常具有更明显的优化价值。

---

## 15. 如果让你优化一个 UE5 动作游戏，你会按照什么顺序进行？

**参考答案：**

1. 确定目标设备、目标帧率以及各模块性能预算。
2. 构建可以重复测试的高负载战斗场景。
3. 使用 Stat 命令区分 Game、Render、RHI 和 GPU 瓶颈。
4. 使用 Unreal Insights 分析热点函数、任务依赖和等待时间。
5. 优先减少无效计算和高复杂度算法。
6. 优化 AI、动画、碰撞、Tick 等高频模块。
7. 优化数据布局、内存分配和 GC。
8. 对适合并行的任务进行多线程优化。
9. 在目标设备重复采样，对比平均帧耗时和 P99。
10. 验证战斗手感、命中精度、网络同步和功能正确性。

---

# 二十四、最终总结

CPU 优化可以按照以下优先级理解。

| 优先级 | 优化方向 | 典型手段 |
|---|---|---|
| P0 | 定位真实性能瓶颈 | Unreal Insights、关键路径分析 |
| P1 | 减少计算数量 | 空间划分、裁剪、碰撞过滤 |
| P1 | 降低计算频率 | Tick 降频、事件驱动、LOD |
| P1 | 避免卡顿尖峰 | 分帧、异步加载、资源预热 |
| P2 | 提高数据访问效率 | Cache、SoA、冷热分离 |
| P2 | 优化内存管理 | Reserve、对象池、GC |
| P2 | 提高多核利用率 | ParallelFor、UE Tasks |
| P2 | 减少同步开销 | 减少锁竞争、局部结果合并 |
| P3 | 优化单次计算 | 距离平方、点积、SIMD |
| P3 | 指令级优化 | 分支预测、内联、编译器优化 |

对于 UE5 中高级动作游戏客户端开发岗位，我建议重点掌握以下五个方向。

- **Unreal Insights 性能分析与关键路径定位。**
- **CPU Cache、内存布局、AoS、SoA 和伪共享。**
- **TaskGraph、UE Tasks、多线程并行与线程同步。**
- **大量怪物的 Tick、AI、动画和碰撞分级优化。**
- **对象池、UObject GC、异步加载与战斗卡顿治理。**

这五个方向基本覆盖了游戏客户端 CPU 性能优化的大部分核心面试知识点。
