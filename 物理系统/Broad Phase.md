# 一、什么是 Broad Phase（碰撞粗检测）

**Broad Phase（碰撞粗检测、碰撞粗筛阶段）是物理引擎中用于快速排除不可能发生碰撞的物体，从而减少后续精确碰撞检测计算量的过程。**

它是游戏物理引擎中非常核心的性能优化技术，也是 UE5 游戏客户端开发、物理引擎、战斗系统开发的高频面试知识点。

在类似《鸣潮》的大型动作游戏中，以下功能都会涉及空间加速结构和碰撞粗筛。

- 角色移动碰撞检测。
- 武器攻击判定。
- Boss 技能范围检测。
- 子弹、投射物碰撞检测。
- 大量怪物之间的碰撞检测。
- 地形和场景碰撞检测。
- 射线检测。
- 物理刚体模拟。
- 角色与环境交互。

建议重点掌握以下知识。

| 知识点 | 中文名称 | 面试重要程度 |
|---|---|---|
| Broad Phase | 碰撞粗检测 | ★★★★★ |
| Narrow Phase | 碰撞精检测 | ★★★★★ |
| AABB | 轴对齐包围盒 | ★★★★★ |
| BVH | 层次包围盒 | ★★★★★ |
| Dynamic AABB Tree | 动态轴对齐包围盒树 | ★★★★★ |
| Spatial Hashing | 空间哈希 | ★★★★★ |
| Uniform Grid | 均匀网格 | ★★★★★ |
| Sweep and Prune | 扫描裁剪算法 | ★★★★★ |
| Octree | 八叉树 | ★★★★ |
| Fat AABB | 扩大包围盒 | ★★★★ |
| Temporal Coherence | 时间相干性 | ★★★★ |
| CCD | 连续碰撞检测 | ★★★★★ |

以上星级是针对游戏客户端面试的学习优先级建议。

---

# 二、为什么需要 Broad Phase？

## 2.1 暴力碰撞检测

假设一个开放世界场景中存在以下物体。

- 1000 个怪物。
- 100 个玩家及 NPC。
- 500 个投射物。
- 大量场景碰撞体。
- 大量可破坏物体。

假设总共存在 10000 个需要参与检测的碰撞对象。

最简单的碰撞检测方式是遍历所有物体，两两进行碰撞检测。

```cpp
// 暴力碰撞检测

for (int32 i = 0; i < Objects.Num(); ++i)
{
    for (int32 j = i + 1; j < Objects.Num(); ++j)
    {
        // 对两个物体进行精确碰撞检测
        CheckCollision(Objects[i], Objects[j]);
    }
}
```

计算次数为

\[
C_n^2=\frac{n(n-1)}{2}
\]

时间复杂度为

\[
O(n^2)
\]

| 物体数量 | 每次全量检测的物体对数 |
|---:|---:|
| 10 | 45 |
| 100 | 4,950 |
| 1,000 | 499,500 |
| 5,000 | 12,497,500 |
| 10,000 | 49,995,000 |
| 100,000 | 4,999,950,000 |

如果有 10000 个物体，每秒进行 60 次全量检测。

\[
49,995,000\times60
=2,999,700,000
\]

也就是每秒接近 **30 亿次物体对检测**。

如果每一对都执行 GJK、SAT、凸包检测、三角形检测等精确算法，性能开销会非常大。

但实际上，地图东边的怪物和地图西边的玩家，在当前时刻根本不可能接触。

因此我们需要先通过一些计算成本较低的方式，将这些物体排除。

这就是 Broad Phase 的作用。

---

# 三、完整的碰撞检测流程

现代物理引擎中的碰撞检测通常可以划分为以下几个阶段。

```mermaid
flowchart TD
    A["场景中的所有碰撞对象"] --> B["更新包围盒"]
    B --> C["维护空间加速结构"]
    C --> D["Broad Phase<br/>碰撞粗检测"]
    D --> E{"可能发生碰撞？"}
    E -->|否| F["直接排除"]
    E -->|是| G["候选碰撞对"]
    G --> H["Mid Phase<br/>中间检测"]
    H --> I["Narrow Phase<br/>精确碰撞检测"]
    I --> J{"实际接触？"}
    J -->|否| K["排除"]
    J -->|是| L["生成接触信息"]
    L --> M["Solver<br/>物理解算"]
    L --> N["碰撞事件等后续处理"]
```

不同物理引擎会合并或拆分其中的一些步骤。

## 3.1 各个阶段的职责

| 阶段 | 中文名称 | 主要作用 | 常用技术 |
|---|---|---|---|
| Broad Phase | 粗检测 | 找出可能碰撞的物体对 | AABB、BVH、SAP、空间哈希 |
| Mid Phase | 中间检测 | 筛选子形状、三角形等 | 局部 BVH、形状层次结构 |
| Narrow Phase | 精检测 | 判断具体形状是否接触 | GJK、SAT、解析几何 |
| Contact Generation | 接触信息生成 | 计算接触点、法线、穿透深度等 | EPA、裁剪、接触流形 |
| Solver | 物理解算 | 处理碰撞响应、摩擦、约束 | 迭代约束求解 |

Broad Phase 使用保守的包围体测试快速排除物体对，Narrow Phase 对剩余候选执行更精确的形状检测。[NVIDIA Developer](https://developer.nvidia.com/gpugems/gpugems3/part-v-physics-simulation/chapter-32-broad-phase-collision-detection-cuda?utm_source=chatgpt.com)

## 3.2 举一个动作游戏的例子

假设玩家释放一个半径为 5 米的范围攻击。

整个场景存在 10000 个怪物。

经过不同阶段的筛选，可能得到以下结果。数字仅用于说明流程。

| 阶段 | 剩余对象数量 |
|---|---:|
| 场景全部怪物 | 10000 |
| 空间加速结构筛选 | 80 |
| 包围盒检测 | 35 |
| 精确球体与胶囊体检测 | 23 |
| 阵营、无敌、死亡状态等过滤 | 18 |

最终对 18 个目标结算伤害。

其中，空间结构筛选和包围盒检测都属于广义上的 Broad Phase 工作。

实际项目中，部分碰撞过滤还可以提前执行。

---

# 四、Broad Phase 最核心的原则

## 4.1 允许误判，不能漏判

这是面试中非常重要的一点。

Broad Phase 通常采用 Conservative Test（保守检测）。

| 情况 | 是否允许 |
|---|---|
| 两个物体实际碰撞，粗检测认为可能碰撞 | ✅ |
| 两个物体实际没有碰撞，粗检测认为可能碰撞 | ✅ |
| 两个物体实际没有碰撞，粗检测认为不碰撞 | ✅ |
| 两个物体实际发生碰撞，粗检测认为不碰撞 | ❌ |

专业术语如下。

- **False Positive（假阳性、误判）**：实际没有碰撞，但被放入候选列表。
- **False Negative（假阴性、漏判）**：实际发生了碰撞，却被提前排除。

在约定的碰撞过滤规则和检测时间范围内，Broad Phase 必须避免漏判。

因为被粗检测排除的物体，后面通常没有机会再进行精确碰撞检测。

从集合的角度理解：

\[
真实碰撞集合\subseteq候选碰撞集合
\]

---

## 4.2 为什么包围盒相交，物体却未必相交？

下面通过两个圆形碰撞体进行演示。

虚线表示 AABB，实线表示真实碰撞形状。

拖动滑块，可以观察粗检测和精检测的结果变化。







当两个包围盒已经相交，但两个圆仍然存在间隔时，就产生了一次 False Positive。

后续 Narrow Phase 会将它排除。

---

# 五、AABB（轴对齐包围盒）原理

## 5.1 什么是 AABB？

AABB 全称为 **Axis-Aligned Bounding Box（轴对齐包围盒）**。

它是一种各个边始终与坐标轴平行的包围盒。

在三维空间中，可以使用两个向量描述一个 AABB。

- Min：最小坐标点。
- Max：最大坐标点。

```cpp
struct FAABB
{
    FVector Min; // 最小坐标
    FVector Max; // 最大坐标
};
```

例如一个包围盒：

```cpp
Min = FVector(0, 0, 0);

Max = FVector(100, 100, 200);
```

那么它的中心点为

\[
Center=\frac{Min+Max}{2}
\]

半尺寸为

\[
Extent=\frac{Max-Min}{2}
\]

UE 中常见的 `FBox` 就用于表示这种轴对齐包围盒。

```cpp
FBox Box(
    FVector(0, 0, 0),
    FVector(100, 100, 200)
);

// 中心点
FVector Center = Box.GetCenter();

// 半尺寸
FVector Extent = Box.GetExtent();

// 完整尺寸
FVector Size = Box.GetSize();
```

---

## 5.2 AABB 碰撞检测原理

两个 AABB 如果发生重叠，那么它们在 X、Y、Z 三个坐标轴上的投影区间必须全部重叠。

假设有两个包围盒 A 和 B。

X 轴重叠条件：

\[
A_{minX}\leq B_{maxX}
\]

\[
A_{maxX}\geq B_{minX}
\]

Y、Z 轴同理。

只要任何一个轴存在间隔，就可以直接排除。

### C++ 实现

```cpp
bool IntersectAABB(const FBox& A, const FBox& B)
{
    // X轴存在间隔
    if (A.Max.X < B.Min.X ||
        A.Min.X > B.Max.X)
    {
        return false;
    }

    // Y轴存在间隔
    if (A.Max.Y < B.Min.Y ||
        A.Min.Y > B.Max.Y)
    {
        return false;
    }

    // Z轴存在间隔
    if (A.Max.Z < B.Min.Z ||
        A.Min.Z > B.Max.Z)
    {
        return false;
    }

    // 三个坐标轴均存在重叠
    // 两个AABB相交或者接触
    return true;
}
```

UE 中也可以直接调用：

```cpp
bool bOverlap = BoxA.Intersect(BoxB);
```

单次检测时间复杂度为

\[
O(1)
\]

主要是浮点数比较，不需要矩阵求逆、三角函数或者开平方运算。

---

## 5.3 为什么 Broad Phase 经常使用 AABB？

| 包围体 | 中文名称 | 检测成本 | 包裹紧密程度 |
|---|---|---|---|
| Bounding Sphere | 包围球 | 很低 | 对细长物体较差 |
| AABB | 轴对齐包围盒 | 很低 | 一般 |
| OBB | 有向包围盒 | 较高 | 较好 |
| Capsule | 胶囊体 | 中等 | 适合角色 |
| Convex Hull | 凸包 | 较高 | 较好 |
| Triangle Mesh | 三角网格 | 很高 | 取决于网格精度 |

AABB 的优势：

- 检测速度快。
- 数据结构简单。
- 容易计算两个包围盒的合并结果。
- 容易构建 BVH。
- 适合 SIMD 向量化。
- 方便进行射线检测与空间范围查询。

缺点是当细长物体发生旋转时，AABB 可能包含大量空白区域，导致误判增多。

例如一把很长的武器旋转到 45° 时，其世界空间 AABB 可能远大于武器本身。

---

## 5.4 物体旋转后，如何计算新的 AABB？

这也是一个比较常见的面试追问。

最直接的方法是：

1. 获取原始包围盒的 8 个顶点。
2. 将 8 个顶点变换到世界空间。
3. 重新计算所有顶点的最小值和最大值。

还有一种更高效的数学方式。

设局部包围盒中心为 \(C\)，半尺寸为 \(E\)，线性变换矩阵为 \(M\)，平移为 \(T\)。

那么世界空间包围盒：

\[
C'=MC+T
\]

\[
E'=|M|E
\]

其中 \(|M|\) 表示矩阵每个元素分别取绝对值。

最后得到：

\[
Min'=C'-E'
\]

\[
Max'=C'+E'
\]

这样可以避免逐个变换 8 个顶点。

---

# 六、只使用 AABB 就足够了吗？

**不够。**

假设有 10000 个物体，仍然执行两两 AABB 检测。

```cpp
for (int32 i = 0; i < Objects.Num(); ++i)
{
    for (int32 j = i + 1; j < Objects.Num(); ++j)
    {
        if (Objects[i].Bounds.Intersect(
                Objects[j].Bounds))
        {
            // 加入候选碰撞列表
            AddCollisionPair(i, j);
        }
    }
}
```

虽然单次 AABB 检测很快，但总检测次数依然是：

\[
O(n^2)
\]

因此 Broad Phase 实际需要解决两个问题。

1. 如何降低每一次检测的计算成本。
2. 如何减少需要进行检测的物体对数量。

AABB 主要解决第一个问题。

空间加速结构主要解决第二个问题。

---

# 七、Broad Phase 常用算法汇总

这是整篇最重要的部分。

```mermaid
flowchart TD
    A["Broad Phase"] --> B["基于空间划分"]
    A --> C["基于包围体层次"]
    A --> D["基于坐标轴排序"]

    B --> E["Uniform Grid<br/>均匀网格"]
    B --> F["Spatial Hashing<br/>空间哈希"]
    B --> G["Octree<br/>八叉树"]

    C --> H["BVH<br/>层次包围体"]
    H --> I["Dynamic AABB Tree<br/>动态包围盒树"]

    D --> J["Sweep and Prune<br/>扫描裁剪"]
```

| 算法 | 核心思想 | 适用场景 |
|---|---|---|
| Uniform Grid | 将空间划分为固定大小的格子 | 大量尺寸接近的物体 |
| Spatial Hashing | 使用哈希表管理空间格子 | 大范围、稀疏场景 |
| SAP | 对包围盒投影区间排序 | 运动连续、排序变化较小的物体 |
| BVH | 使用层次包围盒进行剪枝 | 静态场景、复杂几何 |
| Dynamic AABB Tree | 动态维护包围盒层次 | 大量动态、不同尺寸的物体 |
| Octree | 递归划分三维空间 | 空间查询、静态或低频移动对象 |

---

# 八、Uniform Grid（均匀网格）

## 8.1 核心原理

均匀网格是最容易理解的 Broad Phase 算法之一。

将整个游戏世界划分成大小相同的格子。

物体根据自己的空间位置或者 AABB 覆盖范围，注册到对应的格子中。

之后只需要检测可能共享空间的物体。

例如，一个场景有 10000 个物体，将场景划分为 1000 个格子。

假设每个物体只注册到一个格子，每个格子正好有 10 个物体，仅计算格子内部的物体对数量。

\[
1000\times\frac{10\times9}{2}
=45000
\]

相比暴力检测的 49995000 对，数量已经明显减少。

实际还要考虑跨格子检测、重复物体对等问题。

---

## 8.2 网格大小对性能的影响

下面的演示中，每个圆都会根据自己的 AABB 注册到所有覆盖的格子中。

调整网格大小，观察入格记录数、格内枚举次数和精确碰撞数量的变化。







网格过大容易产生大量无效候选，网格过小则会增加跨格注册以及重复检测的开销。合适的尺寸需要结合实际物体分布测试。

---

## 8.3 如何计算物体所在的格子？

假设每个网格的边长为 500 cm。

一个怪物的位置为：

```cpp
FVector Location(1250, 780, 120);
```

网格坐标计算公式为：

\[
GridX=\left\lfloor\frac{PositionX}{CellSize}\right\rfloor
\]

其他坐标轴同理。

```cpp
FIntVector GetCellIndex(
    const FVector& Position,
    float CellSize)
{
    return FIntVector(
        FMath::FloorToInt(Position.X / CellSize),
        FMath::FloorToInt(Position.Y / CellSize),
        FMath::FloorToInt(Position.Z / CellSize)
    );
}
```

最终得到：

```cpp
GridIndex = (2, 1, 0);
```

### 为什么使用 FloorToInt？

因为游戏世界中存在负数坐标。

例如：

```cpp
Position.X = -100;

CellSize = 500;
```

直接转换为整数：

```cpp
(int32)(-100.0f / 500.0f)

// 结果为 0
```

向下取整：

```cpp
FMath::FloorToInt(-100.0f / 500.0f)

// 结果为 -1
```

如果直接截断，负坐标区域的网格划分就可能出现错误。

---

## 8.4 一个物体跨越多个格子怎么办？

这是均匀网格的高频面试问题。

假设一个 Boss 的碰撞盒同时覆盖了 9 个格子。

如果只将 Boss 注册到中心点所在的格子，其他格子中的玩家可能无法发现它。

常见有两种解决方案。

### 方案一：物体注册到所有覆盖的格子

通过 AABB 的 Min 和 Max，计算覆盖的网格范围。

```cpp
// 网格结构
TMap<FIntVector, TArray<int32>> Grid;

// 将碰撞体注册到覆盖的所有格子
void InsertObject(
    int32 ObjectID,
    const FBox& Bounds,
    float CellSize)
{
    FIntVector MinCell =
        GetCellIndex(Bounds.Min, CellSize);

    FIntVector MaxCell =
        GetCellIndex(Bounds.Max, CellSize);

    for (int32 X = MinCell.X; X <= MaxCell.X; ++X)
    {
        for (int32 Y = MinCell.Y; Y <= MaxCell.Y; ++Y)
        {
            for (int32 Z = MinCell.Z; Z <= MaxCell.Z; ++Z)
            {
                FIntVector CellKey(X, Y, Z);

                // 找到格子，不存在则创建
                Grid.FindOrAdd(CellKey).Add(ObjectID);
            }
        }
    }
}
```

优点：

- 实现简单。
- 能够处理跨格物体。
- 只枚举同格对象即可发现包围盒重叠对。

缺点：

- 大物体可能覆盖大量格子。
- 同一个物体对可能被重复检测。
- 移动时需要维护格子注册关系。

### 方案二：只注册中心点，检测相邻格子

在二维空间中查询周围 9 个格子。

在三维空间中查询周围 27 个格子。

包括自身所在格子。

这种方法需要满足物体尺寸限制，或者根据物体大小动态扩展查询范围。

否则超大型 Boss 与小型角色之间仍然可能发生漏判。

---

## 8.5 如何避免重复碰撞检测？

假设物体 A、B 同时存在于三个相同格子中。

那么它们可能被枚举三次。

可以使用唯一 PairKey（碰撞对标识）进行去重。

```cpp
uint64 MakePairKey(uint32 A, uint32 B)
{
    // 保证(A,B)和(B,A)生成相同的Key
    uint32 MinID = FMath::Min(A, B);
    uint32 MaxID = FMath::Max(A, B);

    // 将两个32位ID合并为64位
    return (uint64(MinID) << 32) | uint64(MaxID);
}
```

检测时：

```cpp
TSet<uint64> CheckedPairs;

void TryCheckPair(uint32 A, uint32 B)
{
    // 排除自身
    if (A == B)
    {
        return;
    }

    uint64 Key = MakePairKey(A, B);

    // 当前轮次已经检测过
    if (CheckedPairs.Contains(Key))
    {
        return;
    }

    CheckedPairs.Add(Key);

    // 执行后续检测
    CheckCollision(A, B);
}
```

这里假设每个碰撞代理拥有独立的 32 位 ID，并在每轮全量检测前清空 `CheckedPairs`。

商业项目中还可以使用排序去重、固定归属格子、线程局部缓存等方式减少哈希操作。

---

# 九、Spatial Hashing（空间哈希）

## 9.1 为什么需要空间哈希？

均匀网格有一个很大的问题。

假设一个开放世界地图大小为：

- 长度 10000 米。
- 宽度 10000 米。
- 高度 1000 米。
- 网格边长 1 米。

那么理论网格数量为：

\[
10000\times10000\times1000
=1000亿
\]

如果给每个格子提前分配内存，即使场景中大部分区域什么都没有，也会造成非常大的空间浪费。

因此可以只存储实际存在物体的格子。

这就是空间哈希的一种常见实现方式。

---

## 9.2 空间哈希的数据结构

```cpp
// Key：空间网格坐标
// Value：该网格内的物体ID

TMap<FIntVector, TArray<int32>> SpatialHash;
```

存储关系如下。

```mermaid
flowchart TD
    A["空间哈希表"] --> B["网格 2,1,0"]
    A --> C["网格 5,3,0"]
    A --> D["网格 8,6,1"]

    B --> E["玩家A、怪物B"]
    C --> F["怪物C、怪物D"]
    D --> G["Boss、投射物"]
```

前面使用 `TMap` 实现的均匀网格，实际上已经属于一种使用空间哈希管理的稀疏网格。

---

## 9.3 哈希冲突怎么办？

不同空间坐标计算出的哈希值可能相同。

例如：

```cpp
Hash(CellA) == Hash(CellB);
```

但两个格子实际上相距很远。

常见处理方案：

- 使用完整网格坐标作为 Key。
- 哈希冲突后继续比较真实坐标。
- 使用链式存储或开放寻址等方式解决冲突。

UE 的 `TMap<FIntVector, ...>` 会结合哈希值与 Key 相等比较来区分不同坐标。

如果自行实现固定大小的哈希桶，也可以允许不同格子的物体进入同一个桶，再通过后续检测排除误判。

但必须保证哈希冲突不会覆盖或丢失已有物体。

---

## 9.4 适用场景

空间哈希特别适合：

- 大量怪物的附近目标搜索。
- 群体 AI 邻居查询。
- 大量小型投射物。
- 战斗系统范围检测。
- MMO 玩家 AOI（Area of Interest，兴趣区域）管理。
- 大量相近尺寸的动态单位。

如果只是处理地面怪物的附近目标查询，很多项目还会使用二维 XY 网格，再额外检查高度差。

这样可以减少三维网格的维护成本。

---

# 十、Sweep and Prune（SAP，扫描裁剪算法）

## 10.1 核心思想

Sweep and Prune 又叫 Sort and Sweep（排序扫描）。

核心思想是：

**将三维包围盒投影到某一个坐标轴上，通过排序快速排除区间不重叠的物体。**

因为两个物体如果在三维空间发生碰撞，那么它们在 X、Y、Z 三个轴上的投影一定全部重叠。

反过来说，只要其中一个轴不重叠，就一定不会碰撞。[NVIDIA Developer](https://developer.nvidia.com/gpugems/gpugems3/part-v-physics-simulation/chapter-32-broad-phase-collision-detection-cuda?utm_source=chatgpt.com)

---

## 10.2 具体算法示例

假设存在 4 个物体。

| 物体 | MinX | MaxX |
|---|---:|---:|
| A | 1 | 5 |
| B | 3 | 7 |
| C | 6 | 9 |
| D | 10 | 12 |

将每个包围盒的起点和终点进行排序。

| 排序位置 | 端点 | 操作 |
|---:|---|---|
| 1 | A.Min | A 进入活动集合 |
| 3 | B.Min | B 与 A 形成候选对 |
| 5 | A.Max | A 离开活动集合 |
| 6 | C.Min | C 与 B 形成候选对 |
| 7 | B.Max | B 离开活动集合 |
| 9 | C.Max | C 离开活动集合 |
| 10 | D.Min | D 进入活动集合 |
| 12 | D.Max | D 离开活动集合 |

最终，在 X 轴上只产生两个候选对：

- A 与 B。
- B 与 C。

A 与 C、A 与 D、B 与 D、C 与 D 都被直接排除。

之后再对候选对进行 Y、Z 轴检测。

---

## 10.3 SAP 的 C++ 简化实现

下面采用按 `Min.X` 排序的简化版本。

```cpp
struct FCollisionProxy
{
    int32 ID;

    // 世界空间包围盒
    FBox Bounds;
};

void SweepAndPrune(
    TArray<FCollisionProxy>& Objects)
{
    // 第一步：根据包围盒最小X坐标排序
    Objects.Sort(
        [](const FCollisionProxy& A,
           const FCollisionProxy& B)
        {
            return A.Bounds.Min.X < B.Bounds.Min.X;
        });

    // 第二步：从左向右扫描
    for (int32 i = 0; i < Objects.Num(); ++i)
    {
        const FCollisionProxy& A = Objects[i];

        for (int32 j = i + 1; j < Objects.Num(); ++j)
        {
            const FCollisionProxy& B = Objects[j];

            // 已经按照Min.X排序
            // 如果B的起点超过A的终点
            // 后面的物体也不可能与A重叠
            if (B.Bounds.Min.X > A.Bounds.Max.X)
            {
                break;
            }

            // 检查Y轴
            if (A.Bounds.Max.Y < B.Bounds.Min.Y ||
                A.Bounds.Min.Y > B.Bounds.Max.Y)
            {
                continue;
            }

            // 检查Z轴
            if (A.Bounds.Max.Z < B.Bounds.Min.Z ||
                A.Bounds.Min.Z > B.Bounds.Max.Z)
            {
                continue;
            }

            // 三个轴全部重叠
            AddCandidatePair(A.ID, B.ID);
        }
    }
}
```

这里最重要的是：

```cpp
if (B.Bounds.Min.X > A.Bounds.Max.X)
{
    break;
}
```

为什么可以直接 `break`？

因为后续物体的 `Min.X` 只会更大或相等。

因此后面的物体全部不可能与 A 在 X 轴上发生重叠。

---

## 10.4 SAP 的时间复杂度

假设 X 轴重叠的物体对数为 \(k_x\)。

完整排序和扫描的复杂度通常可以写成：

\[
O(n\log n+k_x)
\]

最坏情况：

\[
O(n^2)
\]

例如所有怪物在 X 轴排成非常狭窄的一列，但在 Y 轴上分布很远。

这时，X 轴上的包围盒大量重叠，SAP 就需要检查大量候选。

可以通过选择更合适的扫描轴、多轴维护等方式进行优化。

---

## 10.5 Temporal Coherence（时间相干性）

这是 SAP 非常重要的优化思想。

游戏中的物体通常不会每一帧都发生巨大变化。

上一帧：

```text
A → B → C → D → E
```

下一帧：

```text
A → B → D → C → E
```

可能只有少数物体改变了排序顺序。

因此可以保留上一帧的排序结果，通过插入排序等增量方式维护端点顺序。

插入排序在接近有序的情况下表现很好。

设逆序对数量为 \(I\)，插入排序复杂度为：

\[
O(n+I)
\]

当逆序对非常少时，可以接近线性时间。

注意，这里优化的是排序维护成本，候选碰撞对的处理仍然需要额外计算。

---

## 10.6 SAP 优缺点

| 优点 | 缺点 |
|---|---|
| 实现相对简单 | 单轴投影密集时容易退化 |
| 连续数组缓存友好 | 大量瞬移会破坏排序结果 |
| 可以利用时间相干性 | 频繁增删对象可能增加维护成本 |
| 适合运动变化平缓的场景 | 最坏仍然是平方复杂度 |

---

# 十一、BVH（层次包围体）

BVH 全称为 **Bounding Volume Hierarchy（层次包围体）**。

之前你学习过 BVH，这里重点结合 Broad Phase 理解它的作用。

## 11.1 核心思想

将空间中的物体按照一定规则进行分组。

每组使用一个较大的包围盒进行包裹，然后继续向上合并，最终形成树形结构。

```mermaid
flowchart TD
    R["Root<br/>包围全部物体"]

    R --> A["节点A<br/>包围物体1～4"]
    R --> B["节点B<br/>包围物体5～8"]

    A --> C["节点C<br/>物体1、2"]
    A --> D["节点D<br/>物体3、4"]

    B --> E["节点E<br/>物体5、6"]
    B --> F["节点F<br/>物体7、8"]

    style B fill:#d5d5d5,color:#333
    style E fill:#d5d5d5,color:#333
    style F fill:#d5d5d5,color:#333
    style C fill:#b9eacb,color:#163d27
```

假设玩家的攻击范围与节点 A 相交，与节点 B 不相交。

那么节点 B 下的所有物体都可以直接排除。

不需要继续访问节点 E、F。

这种操作称为 **Pruning（剪枝）**。

---

## 11.2 BVH 查询代码

```cpp
struct FBVHNode
{
    FBox Bounds;

    FBVHNode* Left = nullptr;
    FBVHNode* Right = nullptr;

    int32 ObjectID = INDEX_NONE;

    bool IsLeaf() const
    {
        return Left == nullptr &&
               Right == nullptr;
    }
};
```

查询与指定 AABB 重叠的对象：

```cpp
void QueryBVH(
    FBVHNode* Node,
    const FBox& QueryBox,
    TArray<int32>& Results)
{
    if (Node == nullptr)
    {
        return;
    }

    // 当前节点包围盒不相交
    // 整棵子树都可以排除
    if (!Node->Bounds.Intersect(QueryBox))
    {
        return;
    }

    // 到达叶子节点
    if (Node->IsLeaf())
    {
        Results.Add(Node->ObjectID);
        return;
    }

    // 继续递归访问子节点
    QueryBVH(Node->Left, QueryBox, Results);
    QueryBVH(Node->Right, QueryBox, Results);
}
```

核心优化在于：

```cpp
if (!Node->Bounds.Intersect(QueryBox))
{
    return;
}
```

一次包围盒检测，可能排除几百甚至几千个物体。

---

## 11.3 BVH 为什么适合场景碰撞？

例如一个复杂建筑模型拥有 100 万个三角形。

当玩家向建筑发射一条射线时，没有必要对全部三角形进行检测。

可以先通过场景级 BVH 找到可能相交的建筑，再通过建筑内部的三角形 BVH 找到少量候选三角形。

这体现了两个层次。

- **场景级 BVH**：筛选可能相交的对象。
- **几何级 BVH**：筛选对象内部可能相交的三角形。

前者通常属于 Broad Phase，后者通常属于 Mid Phase。

同一种数据结构可以服务于不同的碰撞检测阶段。

---

# 十二、Dynamic AABB Tree（动态包围盒树）⭐⭐⭐⭐⭐

这是建议你重点掌握的 Broad Phase 算法。

Dynamic AABB Tree 可以理解为一种支持动态插入、删除、移动和调整的 AABB BVH。

典型实现中，叶节点存储碰撞代理，内部节点存储子节点的合并包围盒。Box2D 的动态树就是一种经典实现。[box2d.org](https://box2d.org/documentation/group__tree.html?utm_source=chatgpt.com)

---

## 12.1 为什么需要 Dynamic AABB Tree？

普通静态 BVH 适合物体位置变化较少的场景。

但动作游戏中的以下物体不断移动：

- 玩家。
- 怪物。
- Boss。
- 武器。
- 投射物。
- 可移动机关。
- 物理碎片。

如果每个物体移动后，都重新构建整棵 BVH，维护成本可能非常高。

Dynamic AABB Tree 通过局部更新来解决这个问题。

---

## 12.2 节点数据结构

```cpp
struct FDynamicTreeNode
{
    // 当前节点包围盒
    FBox Bounds;

    // 父节点索引
    int32 Parent = INDEX_NONE;

    // 左右子节点索引
    int32 Left = INDEX_NONE;
    int32 Right = INDEX_NONE;

    // 树高
    int32 Height = 0;

    // 碰撞代理ID
    int32 ProxyID = INDEX_NONE;

    bool IsLeaf() const
    {
        return Left == INDEX_NONE;
    }
};
```

实际实现中经常使用节点池和索引。

```cpp
TArray<FDynamicTreeNode> Nodes;

int32 RootIndex = INDEX_NONE;
```

这样可以减少频繁申请、释放内存的成本，也方便节点池扩容和复用。

---

## 12.3 插入一个新物体

假设当前树存在 A、B、C 三个物体。

现在需要插入 D。

假设 D 与 C 在空间中非常接近。

```mermaid
flowchart TD
    R["Root"] --> N1["AB包围盒"]
    R --> N2["CD包围盒"]

    N1 --> A["物体A"]
    N1 --> B["物体B"]

    N2 --> C["物体C"]
    N2 --> D["新物体D"]

    style D fill:#b9eacb,color:#163d27
    style N2 fill:#b9eacb,color:#163d27
```

典型插入步骤：

1. 从根节点开始寻找合适的兄弟节点。
2. 计算插入不同子树所产生的包围盒扩大成本。
3. 选择成本较低的插入位置。
4. 创建新的父节点。
5. 连接原有节点和新节点。
6. 向上更新祖先包围盒。
7. 必要时执行树旋转或局部重构。

### 如何选择合适的兄弟节点？

常见方法是使用 SAH（Surface Area Heuristic，表面积启发式）或其简化版本。

三维 AABB 的表面积：

\[
S=2(xy+xz+yz)
\]

简单的局部插入成本：

\[
Cost=S(Merge(A,D))-S(A)
\]

如果插入某个节点导致其包围盒表面积增长较小，就可能是更好的插入位置。

```cpp
double GetSurfaceArea(const FBox& Box)
{
    FVector Size = Box.GetSize();

    return 2.0 * (
        Size.X * Size.Y +
        Size.X * Size.Z +
        Size.Y * Size.Z
    );
}

double GetInsertCost(
    const FBox& OldBox,
    const FBox& NewBox)
{
    // 合并两个包围盒
    FBox Combined = OldBox + NewBox;

    // 计算表面积增量
    return GetSurfaceArea(Combined)
         - GetSurfaceArea(OldBox);
}
```

完整的插入策略还会考虑祖先节点的扩大成本以及是否应该停止向下搜索。

---

## 12.4 删除一个物体

假设删除 D。

```mermaid
flowchart TD
    R["Root"] --> N["AB包围盒"]
    R --> C["物体C"]

    N --> A["物体A"]
    N --> B["物体B"]
```

处理流程：

1. 找到 D 的叶子节点。
2. 找到它的父节点。
3. 找到兄弟节点 C。
4. 将 C 直接连接到原来的祖父节点。
5. 移除 D 和不再需要的父节点。
6. 向上更新包围盒与树高。
7. 必要时进行平衡调整。

删除操作通常只需要修改局部节点和祖先路径。

---

## 12.5 物体移动后怎么办？

最简单的处理方式：

```cpp
void MoveProxy(
    int32 ProxyID,
    const FBox& NewBounds)
{
    RemoveLeaf(ProxyID);

    UpdateBounds(ProxyID, NewBounds);

    InsertLeaf(ProxyID);
}
```

先删除物体，再将物体重新插入合适的位置。

但如果 10000 个怪物每帧都进行删除和重新插入，依然会产生大量开销。

因此引入一个非常重要的优化技术。

---

# 十三、Fat AABB（扩大包围盒）

## 13.1 核心原理

Fat AABB 的核心思想是，给真实包围盒额外增加一定的活动空间。

例如：

```cpp
// 真实包围盒
FBox TightBounds;

// 向各个方向扩大20cm
FBox FatBounds = TightBounds.ExpandBy(20.0);
```

假设真实包围盒在 X 轴上的范围为：

\[
[100,200]
\]

扩大后的包围盒为：

\[
[80,220]
\]

当物体移动 5 cm 后：

\[
[105,205]
\]

仍然位于扩大包围盒内部。

此时可以不调整树的结构。

当物体移动 30 cm 后：

\[
[130,230]
\]

超出了原本的扩大包围盒。

此时才需要重新调整节点。

这是一种经典的动态树优化策略。[reactphysics3d.com](https://reactphysics3d.com/documentation/classreactphysics3d_1_1_dynamic_a_a_b_b_tree.html?utm_source=chatgpt.com)

---

## 13.2 C++ 实现

```cpp
bool MoveProxy(
    int32 ProxyID,
    const FBox& NewBounds)
{
    FDynamicTreeNode& Node = Nodes[ProxyID];

    // 如果真实包围盒仍被扩大包围盒包含
    if (Node.Bounds.IsInsideOrOn(NewBounds.Min) &&
        Node.Bounds.IsInsideOrOn(NewBounds.Max))
    {
        // 不需要重新插入树
        return false;
    }

    // 已经超出扩大包围盒
    RemoveLeaf(ProxyID);

    // 重新生成扩大包围盒
    Nodes[ProxyID].Bounds = NewBounds.ExpandBy(20.0);

    // 重新插入树
    InsertLeaf(ProxyID);

    return true;
}
```

这里的 20 cm 仅为教学示例，实际值需要根据物体速度、尺寸和更新频率调整。

---

## 13.3 根据速度扩大包围盒

如果一个角色正在高速冲刺，可以根据速度方向进行额外扩展。

假设：

\[
Velocity=(1000,0,0)
\]

预测时间为：

\[
\Delta t=0.1s
\]

那么预计位移：

\[
Displacement=Velocity\times\Delta t
\]

得到：

\[
(100,0,0)
\]

可以沿着正 X 方向额外扩大 100 cm。

```cpp
FBox CreateFatAABB(
    const FBox& Bounds,
    const FVector& Velocity,
    float PredictionTime)
{
    // 基础安全边距
    FBox FatBox = Bounds.ExpandBy(10.0);

    // 预测未来位移
    FVector Offset = Velocity * PredictionTime;

    // 当前包围盒平移到预测位置
    FBox PredictedBox = FatBox.ShiftBy(Offset);

    // 合并当前位置和预测位置
    return FatBox + PredictedBox;
}
```

### Fat AABB 的优缺点

| 优点 | 缺点 |
|---|---|
| 减少树节点更新次数 | 增加误判 |
| 减少删除和重新插入 | 增加候选碰撞对 |
| 利用物体运动连续性 | 包围盒扩大过多会降低剪枝效果 |
| 提升小幅移动时的性能 | 需要合理选择扩展距离 |

本质上是在树维护成本与候选检测成本之间进行权衡。

---

## 13.4 高频追问：物体在 Fat AABB 内移动，会不会漏判？

这是一个特别容易被忽略的问题。

假设两个物体 A、B：

- 扩大包围盒已经重叠。
- 真实包围盒没有重叠。
- 下一帧两个物体向对方移动。
- 两者均未超出自己的扩大包围盒。
- 真实碰撞形状已经发生接触。

此时树没有更新。

如果程序只对重新插入树的物体执行碰撞查询，又在上一帧发现真实形状未接触时直接丢弃候选对，那么就会发生漏判。

常见解决方式：

1. 缓存扩大包围盒重叠的候选对。
2. 对仍然有效的候选对持续进行必要的精确检测。
3. 当扩大包围盒分离时，再移除对应候选关系。

另一种方式是，即使树结构没有更新，也对移动物体主动发起必要的空间查询。

**树节点无需更新，并不意味着碰撞检测也可以停止。**

---

# 十四、Octree（八叉树）

## 14.1 核心思想

八叉树通过递归的方式，将三维空间划分成 8 个子空间。

每一个子空间可以继续划分成 8 个更小的子空间。

二维版本称为 Quadtree（四叉树）。

| 数据结构 | 每个节点最多子节点数量 | 空间维度 |
|---|---:|---|
| Binary Tree | 2 | 通用 |
| Quadtree | 4 | 二维 |
| Octree | 8 | 三维 |

典型划分规则：

- 当前节点包含的物体数量超过阈值。
- 当前节点深度未超过最大深度。
- 当前节点空间大小仍然允许继续划分。

满足条件后继续划分。

---

## 14.2 八叉树如何处理跨区域物体？

例如一个大型 Boss 横跨多个子节点。

常见方案：

### 方案一：存储在能够完整容纳它的父节点

优点是不会重复存储。

缺点是大量跨区域物体可能堆积在高层节点。

### 方案二：存储在所有相交的子节点

优点是查询简单。

缺点是需要处理重复存储和重复检测。

### 方案三：Loose Octree（松散八叉树）

适当扩大每个子节点的管理区域。

减少物体小幅移动时频繁跨节点的问题。

其思想与 Fat AABB 有一定相似性。

---

## 14.3 八叉树和 BVH 有什么区别？

这是高频面试题。

| 对比项 | Octree | BVH |
|---|---|---|
| 划分对象 | 空间 | 物体集合 |
| 划分方式 | 通常规则等分 | 根据物体分布组织 |
| 子节点数量 | 最多 8 个 | 常见为 2 个，也可以更多 |
| 子节点区域 | 标准八叉树空间互不重叠 | 包围盒允许重叠 |
| 空白区域 | 可能产生较多空节点 | 通常围绕物体建立 |
| 物体尺寸差异 | 大物体可能难处理 | 通常适应性较好 |
| 动态物体 | 跨区域需要调整 | 可使用动态 BVH |
| 常见用途 | 空间管理、范围查询 | 碰撞检测、射线检测 |

一句话记忆：

**八叉树划分空间，BVH 组织物体。**

---

# 十五、如何通过 Dynamic AABB Tree 找出所有碰撞对？

前面讲解的 BVH 查询主要是单个范围查询。

物理引擎还需要处理整个场景的碰撞对生成。

常见方式之一是维护移动对象列表。

```cpp
TArray<int32> MovedProxies;
```

当碰撞代理新增，或者其树中包围盒需要更新时，将它记录下来。

然后使用该代理查询空间结构。

```cpp
void UpdateBroadPhase()
{
    // 本轮新发现的候选对
    TSet<uint64> NewPairs;

    for (int32 ProxyID : MovedProxies)
    {
        const FBox& Bounds = Nodes[ProxyID].Bounds;

        TArray<int32> Overlaps;

        // 在树中查找可能相交的碰撞体
        QueryTree(Bounds, Overlaps);

        for (int32 OtherID : Overlaps)
        {
            // 排除自身
            if (ProxyID == OtherID)
            {
                continue;
            }

            // 碰撞规则过滤
            if (!ShouldCollide(ProxyID, OtherID))
            {
                continue;
            }

            // 碰撞对去重
            uint64 Key =
                MakePairKey(ProxyID, OtherID);

            NewPairs.Add(Key);
        }
    }

    // 将新增候选对加入持久缓存
    AddPairsToCache(NewPairs);

    // 移除失效或者已分离的候选对
    RemoveInvalidPairs();

    MovedProxies.Reset();
}
```

这里需要注意，`NewPairs` 只是本轮新发现的候选关系。

完整的碰撞检测还需要正确维护已有候选关系，并处理对象销毁、碰撞过滤改变、休眠和唤醒。

---

# 十六、Broad Phase 常用性能优化

## 16.1 Dynamic 和 Static 分离

将碰撞对象按照运动性质进行分类。

```mermaid
flowchart TD
    A["场景碰撞对象"] --> B["Static<br/>静态对象"]
    A --> C["Dynamic<br/>动态对象"]
    A --> D["Kinematic<br/>运动学对象"]

    B --> E["地形、建筑、墙体"]
    C --> F["物理刚体、碎片"]
    D --> G["移动平台、脚本控制物体"]

    C --> H["需要检查的物体对"]
    D --> H
    B --> H
```

通常不需要反复检测两个完全静止的静态物体之间的碰撞。

| 物体组合 | 刚体模拟中是否通常需要检测 |
|---|---|
| Static × Static | 不需要 |
| Dynamic × Static | 需要 |
| Dynamic × Dynamic | 需要 |
| Dynamic × Kinematic | 需要 |
| Kinematic × Kinematic | 取决于引擎和事件需求 |
| Kinematic × Static | 取决于查询、事件和模拟需求 |

假设场景中：

- 9000 个静态对象。
- 1000 个动态对象。

全部暴力检测：

\[
49,995,000
\]

排除静态与静态：

\[
1000\times9000+
\frac{1000\times999}{2}
\]

\[
=9,499,500
\]

仅仅通过对象分类就能排除大量无效检测。

---

## 16.2 Collision Filtering（碰撞过滤）

即使两个对象空间上发生重叠，也可能完全不需要进行碰撞。

例如：

- 队友攻击不检测队友。
- 投射物忽略发射者。
- 怪物感知区域忽略场景装饰物。
- 玩家武器忽略不参与战斗的特效。
- 子弹之间不需要互相碰撞。

可以通过位掩码快速进行过滤。

```cpp
struct FCollisionFilter
{
    uint32 Category; // 自身所属类别
    uint32 Mask;     // 允许碰撞的类别
};

bool ShouldCollide(
    const FCollisionFilter& A,
    const FCollisionFilter& B)
{
    return (A.Category & B.Mask) != 0 &&
           (B.Category & A.Mask) != 0;
}
```

这是简化的双向碰撞过滤模型。

UE 中还提供了以下机制。

- Object Channel（对象通道）。
- Trace Channel（检测通道）。
- Collision Profile（碰撞预设）。
- Block（阻挡）。
- Overlap（重叠）。
- Ignore（忽略）。

过滤可以在空间结构遍历期间、候选生成阶段或后续形状检测前执行，具体取决于引擎实现。

---

## 16.3 Sleeping（物体休眠）

假设一个场景中有大量已经掉落并停止运动的箱子。

它们之间的相对位置保持不变。

物理引擎可以让这些物体进入休眠状态，减少重复的模拟和碰撞处理。

当以下情况出现时，再将其唤醒：

- 受到外力。
- 被其他动态物体撞击。
- 外部修改其位置。
- 相关物理约束发生变化。

但休眠物体仍然需要能够被其他活动物体和场景查询发现。

不能简单地将所有休眠对象从碰撞空间结构中移除。

---

## 16.4 Pair Cache（碰撞对缓存）

假设玩家站在地面上，连续 100 帧都与地面接触。

可以缓存以下信息：

- 物体对 ID。
- 形状对关系。
- 上一帧接触点。
- 接触法线。
- 接触流形。
- 解算器的历史冲量。

其中物体对缓存主要服务于候选关系维护，接触点和冲量缓存则更多服务于精检测和物理解算。

这些缓存都可以利用时间相干性。

---

## 16.5 多线程与数据布局优化

面对大量碰撞对象时，还可以结合：

- SIMD 向量化。
- SoA（Structure of Arrays，数组结构布局）。
- 多线程空间查询。
- 分块任务调度。
- 碰撞代理对象池。
- 每线程独立候选列表。
- 批量合并、排序、去重。

例如常规 AoS 数据布局：

```cpp
struct FBounds
{
    FVector Min;
    FVector Max;
};

TArray<FBounds> BoundsArray;
```

SoA 数据布局：

```cpp
struct FBoundsSOA
{
    TArray<float> MinX;
    TArray<float> MinY;
    TArray<float> MinZ;

    TArray<float> MaxX;
    TArray<float> MaxY;
    TArray<float> MaxZ;
};
```

当大量对象需要进行同一种坐标比较时，SoA 有利于连续访问和 SIMD 批处理。

具体性能仍需结合数据访问模式测试。

---

# 十七、Broad Phase 与 CCD 连续碰撞检测

这是动作游戏、射击游戏面试中的重点。

## 17.1 高速物体为什么会穿透？

假设一个投射物：

- 上一帧位置为 0 cm。
- 当前帧位置为 1000 cm。
- 墙壁位于 500 cm。

如果只检测两个时刻的物体位置：

上一帧没有撞到墙。

当前帧也没有撞到墙。

但投射物在运动过程中已经穿过墙壁。

这种现象叫作 Tunneling（隧穿）。

---

## 17.2 Swept AABB（扫掠包围盒）

对于形状和朝向保持不变、进行直线平移的物体，可以将上一帧和当前帧的 AABB 合并。

```cpp
FBox PreviousBounds;

FBox CurrentBounds;

// 覆盖整个直线运动范围
FBox SweptBounds =
    PreviousBounds + CurrentBounds;
```

例如：

上一帧：

\[
[-10,10]
\]

当前帧：

\[
[990,1010]
\]

合并后：

\[
[-10,1010]
\]

此时位于 500 cm 的墙壁就会进入候选列表。

后续再使用连续形状检测计算碰撞时间。

TOI（Time of Impact）表示首次接触时间。

```mermaid
flowchart TD
    A["上一帧位置与当前帧位置"] --> B["构建运动范围包围盒"]
    B --> C["Broad Phase<br/>筛选路径上的候选对象"]
    C --> D["连续形状检测"]
    D --> E{"运动过程中接触？"}
    E -->|是| F["计算首次接触时间 TOI"]
    E -->|否| G["正常移动"]
    F --> H["碰撞响应"]
```

### 注意

Swept AABB 只能帮助筛选运动路径上的候选对象。

它本身不能确定实际碰撞时间，也无法独立解决所有穿透问题。

---

## 17.3 武器高速旋转时，合并两帧 AABB 是否足够？

**不一定。**

例如角色挥舞一把长剑，武器在两帧之间旋转了 180°。

起始位置和结束位置的剑身可能都处于水平方向。

但旋转过程中，剑尖会经过上方或者下方的大片区域。

仅合并起始和结束包围盒，可能无法覆盖完整旋转轨迹。

常见解决方案：

- 根据旋转角度增加运动子步。
- 对武器骨骼 Socket 进行多点采样。
- 使用多个 Sphere Sweep（球形扫掠）。
- 根据旋转半径构建保守的运动包围体。
- 使用支持旋转的连续碰撞检测算法。

这也是为什么动作游戏的武器攻击判定，经常采用武器多 Socket 加轨迹扫掠。

---

# 十八、UE5 Chaos 中的 Broad Phase

UE5 的 Chaos 物理系统中，存在专门负责粗检测、空间加速和物体对管理的相关类。

以下结合 UE5.8 的公开 API 和源码头文件进行讲解。具体实现细节可能随引擎版本及物理配置变化。

## 18.1 关键源码类

| UE 类名 | 中文作用 |
|---|---|
| `FSpatialAccelerationBroadPhase` | 基于空间加速结构的粗检测 |
| `ISpatialAcceleration` | 空间加速结构接口 |
| `TAABBTree` | AABB 树 |
| `FAccelerationStructureHandle` | 空间加速结构中的对象句柄 |
| `FParticlePairMidPhase` | 物理对象对的中间检测 |
| `FCollisionConstraintAllocator` | 碰撞约束与物体对管理 |
| `FPBDCollisionConstraint` | 碰撞约束数据 |
| `FPBDRigidsEvolutionGBF` | 刚体模拟演化相关逻辑 |

Epic 官方文档中，`FSpatialAccelerationBroadPhase` 负责遍历物理粒子，利用空间加速结构找出可能重叠的对象。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Chaos/FSpatialAccelerationBroadPhase?lang=en-US\&utm_source=chatgpt.com)

这里 Chaos 中的 Particle（粒子）可以理解为物理系统管理的物理对象数据，并非 Niagara 中的特效粒子。

---

## 18.2 重点源码路径

建议在 UE5 引擎源码中搜索以下文件。

```cpp
Engine/Source/Runtime/Experimental/Chaos/
```

### Broad Phase

```cpp
Public/Chaos/Collision/SpatialAccelerationBroadPhase.h
```

重点关注：

```cpp
FSpatialAccelerationBroadPhase

ProduceOverlaps()

ComputeParticlesOverlaps()
```

### 空间加速结构接口

```cpp
Public/Chaos/ISpatialAcceleration.h
```

### AABB 树

```cpp
Public/Chaos/AABBTree.h
```

重点搜索：

```cpp
TAABBTree

Overlap()

Raycast()

Sweep()
```

### Mid Phase

```cpp
Public/Chaos/Collision/ParticlePairMidPhase.h
```

### 碰撞约束管理

```cpp
Public/Chaos/Collision/CollisionConstraintAllocator.h
```

---

## 18.3 Chaos 碰撞检测逻辑流程

下面是便于理解职责划分的简化流程，并非逐行源码调用栈。

```mermaid
flowchart TD
    A["刚体模拟更新"] --> B["更新物理对象与包围盒"]
    B --> C["维护空间加速结构"]
    C --> D["FSpatialAccelerationBroadPhase"]
    D --> E["ProduceOverlaps"]
    E --> F["产生潜在物理对象对"]
    F --> G["FCollisionConstraintAllocator"]
    G --> H["创建或复用 FParticlePairMidPhase"]
    H --> I["筛选具体 Shape Pair"]
    I --> J["Narrow Phase"]
    J --> K["生成或更新碰撞约束"]
    K --> L["Solver 物理解算"]
```

其中 `ProduceOverlaps` 会生成潜在重叠对并为对应对象对安排 Mid Phase 处理。

`FParticlePairMidPhase` 负责管理潜在形状对并执行后续碰撞检测，`FCollisionConstraintAllocator` 负责相关对象对及约束的管理与复用。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Chaos/FSpatialAccelerationBroadPhase/ProduceOverlaps?utm_source=chatgpt.com)

### 为什么还需要 Mid Phase？

假设一个 Boss 的 Physics Asset（物理资产）中包含：

- 头部球体。
- 身体胶囊体。
- 左手胶囊体。
- 右手胶囊体。
- 左腿胶囊体。
- 右腿胶囊体。
- 尾巴多个胶囊体。

一个物理对象可能包含多个碰撞形状，整个骨骼资产也可能包含多个独立物理 Body。

Broad Phase 找到了可能重叠的物理对象对后，还需要进一步判断哪些具体形状值得进行精确检测。

这就是 Mid Phase 的价值。

---

# 十九、UE5 中的 Sweep、Overlap 和 Broad Phase 的关系

这是 UE 客户端开发尤其需要区分的知识点。

UE 中的碰撞相关操作可以大致分为两类。

| 类型 | 英文 | 作用 |
|---|---|---|
| 物理模拟 | Physics Simulation | 刚体运动、接触、碰撞响应 |
| 场景查询 | Scene Query | 射线、扫掠、区域重叠查询 |

两者都可以使用空间加速结构减少检测数量。

但它们有各自的查询入口和处理流程。

调用 `SweepMultiByChannel` 时，不应简单理解为主动执行了一次完整的世界刚体碰撞模拟。

Chaos 的 AABB 树相关接口也提供了 Raycast、Sweep、Overlap 查询支持。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Chaos/TAABBTreeIntersectionHelper?utm_source=chatgpt.com)

---

## 19.1 UE5 球形攻击范围查询

```cpp
void ACombatCharacter::FindAttackTargets()
{
    // 攻击中心位置
    FVector Center = GetActorLocation();

    // 攻击半径5米
    float Radius = 500.0f;

    // 保存查询结果
    TArray<FOverlapResult> Results;

    // 只查询Pawn类型
    FCollisionObjectQueryParams ObjectParams;
    ObjectParams.AddObjectTypesToQuery(ECC_Pawn);

    // 查询参数
    FCollisionQueryParams QueryParams;

    // 忽略攻击者自身
    QueryParams.AddIgnoredActor(this);

    // 创建球形检测范围
    FCollisionShape Shape =
        FCollisionShape::MakeSphere(Radius);

    GetWorld()->OverlapMultiByObjectType(
        Results,
        Center,
        FQuat::Identity,
        ObjectParams,
        Shape,
        QueryParams
    );

    // 避免同一个Actor存在多个碰撞组件而重复处理
    TSet<AActor*> UniqueTargets;

    for (const FOverlapResult& Result : Results)
    {
        AActor* Target = Result.GetActor();

        if (!IsValid(Target))
        {
            continue;
        }

        if (UniqueTargets.Contains(Target))
        {
            continue;
        }

        UniqueTargets.Add(Target);

        // 后续处理
        // 1. 阵营判断
        // 2. 无敌状态判断
        // 3. 技能伤害结算
    }
}
```

其内部逻辑可以概括为：

```mermaid
flowchart TD
    A["OverlapMultiByObjectType"] --> B["构建球形查询"]
    B --> C["访问空间加速结构"]
    C --> D["包围盒粗筛与碰撞过滤"]
    D --> E["候选碰撞形状"]
    E --> F["真实形状重叠检测"]
    F --> G["FOverlapResult"]
    G --> H["游戏层目标过滤与伤害结算"]
```

通常不需要先遍历所有 Actor，再手动进行球体距离检测。

---

## 19.2 UE5 武器 Sphere Sweep

```cpp
void ACombatCharacter::TraceWeapon(
    const FVector& PreviousLocation,
    const FVector& CurrentLocation)
{
    TArray<FHitResult> Hits;

    FCollisionQueryParams Params;

    // 忽略自身
    Params.AddIgnoredActor(this);

    // 使用简单碰撞
    Params.bTraceComplex = false;

    // 创建半径10cm的扫掠球
    FCollisionShape Shape =
        FCollisionShape::MakeSphere(10.0f);

    GetWorld()->SweepMultiByChannel(
        Hits,
        PreviousLocation,
        CurrentLocation,
        FQuat::Identity,
        ECC_GameTraceChannel1, // 假设项目配置为武器检测通道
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

        // 根据命中组件、骨骼等处理攻击
    }
}
```

这里有两个非常重要的细节。

### 细节一：Multi 不代表返回路径上的所有阻挡对象

`SweepMultiByChannel` 通常返回沿途的重叠结果以及最近的阻挡结果，不会继续检测最近阻挡点之后的目标。

如果希望一刀攻击多个敌人，可以根据玩法将敌人设置为 Overlap，将需要阻挡攻击的墙壁设置为 Block。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/UWorld/SweepMultiByChannel?application_version=5.5\&utm_source=chatgpt.com)

### 细节二：返回 false 不代表 Hits 一定为空

这个 API 的布尔返回值表示是否存在 Blocking Hit（阻挡命中）。

如果结果全部为 Overlap，仍然可能获得有效的 `Hits` 数组。

战斗开发中需要特别注意这一点。

---

## 19.3 Query Only 对性能有什么帮助？

UE 中常用的碰撞启用方式如下。

| Collision Enabled | 场景查询 | 刚体物理碰撞 |
|---|---|---|
| No Collision | ❌ | ❌ |
| Query Only | ✅ | ❌ |
| Physics Only | ❌ | ✅ |
| Query And Physics | ✅ | ✅ |

UE5 还提供与 Probe（探测）相关的其他模式，此处只列举最常用的四种。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/ECollisionEnabled__Type?application_version=5.8\&utm_source=chatgpt.com)

在动作游戏中：

- 攻击判定盒可以使用 Query Only。
- 受击判定盒可以使用 Query Only。
- 纯视觉装饰可以使用 No Collision。
- 需要物理模拟并且需要被射线命中的物体，可以使用 Query And Physics。

合理配置可以减少不必要的碰撞表示和模拟工作。

---

# 二十、商业动作游戏案例：上万只怪物如何优化碰撞？

假设开发一个大型动作游戏。

场景中存在：

- 10000 只普通怪物。
- 10 个大型 Boss。
- 2000 个投射物。
- 大量建筑和场景物件。

可以根据不同需求设计不同的空间管理方案。

```mermaid
flowchart TD
    A["游戏世界"] --> B["静态场景"]
    A --> C["动态战斗对象"]
    A --> D["大规模单位管理"]

    B --> E["静态空间加速结构"]
    E --> F["建筑、地形、复杂网格"]

    C --> G["动态空间加速结构"]
    G --> H["角色、Boss、动态物体"]

    D --> I["二维空间哈希"]
    I --> J["怪物邻居、AI、索敌"]

    H --> K["精确战斗判定"]
    J --> K
```

这是可选的项目架构示例，并不代表某款商业游戏的实际内部实现。

## 20.1 根据业务选择不同方案

| 业务功能 | 推荐方案 |
|---|---|
| 地形碰撞 | 静态 BVH、地形专用结构 |
| 玩家移动 | UE CharacterMovement + Sweep |
| 怪物附近目标查询 | Spatial Hashing |
| 大规模怪物避让 | 网格邻居查询 + 简化避让算法 |
| Boss 攻击 | Sphere Sweep、Capsule Sweep |
| 高速投射物 | Sweep、CCD |
| 物理碎片 | Chaos + 休眠 |
| 大型技能范围 | 空间查询 + 精确形状检测 |
| 远距离低优先级怪物 | 降频更新、简化碰撞代理 |

## 20.2 为什么不让所有怪物都使用完整物理模拟？

因为远处怪物可能只需要：

- 更新逻辑位置。
- 执行低频 AI。
- 检查附近目标。
- 进行简单距离判断。

没有必要为每个远距离对象都执行：

- 完整刚体模拟。
- 高精度骨骼碰撞。
- 每帧复杂扫掠。
- 高频物理接触解算。

可以根据距离、可见性、战斗状态和玩法重要程度进行分级。

但对能够直接影响玩家的攻击、投射物和网络权威判定，必须保证检测范围和更新频率满足玩法正确性。

---

# 二十一、Broad Phase 算法复杂度对比

| 算法 | 典型开销 | 最坏情况 | 空间特点 |
|---|---|---|---|
| 暴力检测 | \(O(n^2)\) | \(O(n^2)\) | 简单 |
| Uniform Grid | 分布均匀时接近线性加候选处理 | \(O(n^2)\) 或更高的重复枚举成本 | 依赖网格数量 |
| Spatial Hashing | 合理分布时接近线性加候选处理 | 大量聚集时可退化 | 依赖实际占用格子 |
| SAP | \(O(n\log n+k_x)\) | \(O(n^2)\) | 连续数组 |
| BVH 单次查询 | 良好分布时常接近 \(O(\log n+k)\) | \(O(n)\) | 树节点 |
| Dynamic AABB Tree 单次更新 | 树质量良好时常接近 \(O(\log n)\) | \(O(n)\) | 树节点和代理 |
| Octree 单次查询 | 取决于访问节点数及结果数 | 可能遍历大量节点 | 空间层次 |

其中：

- \(n\) 为碰撞代理数量。
- \(k\) 为查询输出对象数量。
- \(k_x\) 为指定轴上的重叠对数。

需要注意单次查询和整个场景所有碰撞对生成的复杂度区别。

## 为什么所有 Broad Phase 算法都可能退化？

假设有 10000 个物体，它们全部集中在同一个位置，而且每个物体的包围盒都相互重叠。

那么合法候选对数量本身就达到：

\[
\frac{10000\times9999}{2}
\]

即使空间加速结构非常优秀，也无法在显式输出全部碰撞对的情况下消除这些输出成本。

因此，Broad Phase 的性能不仅取决于算法，还取决于：

- 场景密度。
- 物体尺寸。
- 物体分布。
- 运动速度。
- 碰撞过滤规则。
- 候选碰撞对数量。
- 空间结构维护成本。

---

# 二十二、Broad Phase 高频面试题及答案

## 1. Broad Phase 和 Narrow Phase 的区别是什么？

★★★★★

Broad Phase 负责使用包围盒、空间加速结构等低成本方法排除不可能碰撞的物体，输出可能发生碰撞的候选对。

Narrow Phase 负责对具体碰撞形状进行精确检测，判断是否发生接触，并根据需要生成接触信息。

Broad Phase 允许误判，但在约定检测范围内不能漏判。

---

## 2. 为什么使用 AABB 作为粗检测包围体？

★★★★★

因为 AABB：

- 数据结构简单。
- 相交检测只需要坐标比较。
- 合并操作便宜。
- 易于构建层次包围盒。
- 方便进行 SIMD 优化。
- 方便进行射线和范围查询。

缺点是对倾斜、细长物体包裹不够紧密，可能产生较多误判。

---

## 3. AABB 检测已经是 O(1)，为什么还需要 BVH？

★★★★★

因为 \(O(1)\) 只是单次 AABB 检测的复杂度。

如果场景中有 \(n\) 个物体，两两检测依然需要 \(O(n^2)\) 次比较。

BVH 可以通过父节点包围盒剪枝，一次排除整组物体，从而减少实际检测次数。

---

## 4. Dynamic AABB Tree 如何处理物体移动？

★★★★★

常见流程：

1. 计算物体最新的真实 AABB。
2. 判断是否仍然处于 Fat AABB 内。
3. 如果仍然包含，可以跳过树结构调整。
4. 如果已经超出，重新计算扩大包围盒。
5. 删除旧叶子并重新插入。
6. 更新祖先节点包围盒，必要时执行平衡调整。

同时需要持续维护有效的候选碰撞关系。

---

## 5. Fat AABB 为什么可以提高性能？

★★★★★

利用物体运动的时间相干性，给物体预留一定移动空间，减少小幅移动导致的树节点删除和重新插入。

代价是包围盒变大后，可能产生更多候选碰撞对。

因此扩大距离需要通过实际性能测试确定。

---

## 6. SAP 为什么适合时间相干性较强的场景？

★★★★★

因为上一帧与当前帧之间，大部分物体的排序关系通常保持不变。

可以保留上一帧的端点顺序，通过增量排序维护当前帧的数据。

当物体大量瞬移、快速穿插或生成销毁时，排序维护成本会上升。

---

## 7. 空间哈希如何处理超大型 Boss？

★★★★★

可以采用：

- 将 Boss 注册到全部覆盖格子。
- 独立维护大型物体列表。
- 使用多层级网格。
- 小型物体使用空间哈希，大型物体使用 BVH。
- 根据查询对象尺寸动态扩大查询范围。

多种结构混合使用时，还需要处理不同结构之间的交叉查询，避免大型物体与小型物体之间漏判。

---

## 8. BVH 和八叉树有什么区别？

★★★★★

BVH 根据物体分布组织层次包围盒，子节点包围盒可以重叠。

八叉树通过规则递归的方式划分三维空间。

BVH 通常更适合不同尺寸物体和复杂几何的碰撞检测，八叉树适合规则空间管理和区域查询。

---

## 9. 如何避免碰撞对重复检测？

★★★★

常见方式：

- 统一物体 ID 顺序，例如始终让较小 ID 在前。
- 使用 64 位 PairKey。
- 使用哈希集合去重。
- 使用排序后去重。
- 规定共享格子中的唯一处理位置。
- 使用持久化碰撞对缓存。

对于战斗系统，还需要额外考虑一个技能伤害窗口内同一 Actor 的重复命中。

---

## 10. Broad Phase 能解决高速子弹穿透问题吗？

★★★★★

仅靠离散时刻的 Broad Phase 无法解决。

可以使用 Swept AABB 或其他保守运动包围体筛选运动路径上的候选对象，再结合 Shape Cast、CCD、TOI 等方法判断实际接触时间。

对于旋转物体，还需要考虑旋转产生的完整运动范围。

---

## 11. 如何判断 Broad Phase 是否存在性能瓶颈？

★★★★★

建议重点统计以下指标。

| 性能指标 | 反映的问题 |
|---|---|
| 碰撞代理总数 | 场景碰撞规模 |
| 活动物体数量 | 每帧需要处理的对象规模 |
| 树节点更新次数 | 动态维护成本 |
| 树节点访问次数 | 空间结构剪枝效果 |
| 候选碰撞对数量 | 粗筛效果 |
| 实际接触对数量 | 真实碰撞规模 |
| 重复候选对数量 | 网格或并行处理效率 |
| Broad Phase 耗时 | 粗检测性能 |
| Narrow Phase 耗时 | 精确形状检测成本 |

例如候选对非常多，但真实接触对很少，可能说明：

- 包围盒过大。
- Fat AABB 扩展过度。
- 空间树质量下降。
- 网格尺寸不合理。
- 碰撞过滤设置不合理。

可以结合 Unreal Insights、Chaos 相关性能统计和自定义计数器进一步定位。

---

## 12. GJK、EPA、SAT、BVH 分别属于什么阶段？

★★★★★

| 算法 | 主要用途 | 常见阶段 |
|---|---|---|
| AABB | 快速包围盒判断 | Broad Phase |
| BVH | 空间层次剪枝 | Broad Phase / Mid Phase |
| Dynamic AABB Tree | 动态空间加速 | Broad Phase |
| SAP | 投影排序筛选 | Broad Phase |
| Spatial Hashing | 空间分组 | Broad Phase |
| GJK | 凸形状距离、相交检测 | Narrow Phase |
| EPA | 求取凸形状穿透深度与方向 | Narrow Phase / 接触生成 |
| SAT | 分离轴相交检测 | Narrow Phase |
| CCD | 连续运动碰撞检测 | 可横跨多个阶段 |
| TOI | 首次碰撞时间计算 | 连续精检测 |

---

# 二十三、面试总结

如果面试官让你简单介绍一下 Broad Phase，可以这样回答：

> Broad Phase 是物理引擎中的碰撞粗检测阶段。由于场景中所有物体两两检测具有 O(n²) 的时间复杂度，因此通常会使用 AABB 等计算成本较低的包围体，结合空间加速结构，快速排除不可能发生碰撞的对象。
>
> 常见算法包括均匀网格、空间哈希、Sweep and Prune、BVH、Dynamic AABB Tree 和八叉树。
>
> 对于大量尺寸相近的动态单位，可以使用空间哈希。对于不同尺寸、频繁移动的碰撞对象，可以使用动态 AABB 树，并通过 Fat AABB、时间相干性、碰撞对缓存、动静分离和休眠机制降低维护成本。
>
> Broad Phase 输出候选碰撞对，允许误判，但不能漏判。随后由 Mid Phase 和 Narrow Phase 对具体碰撞形状进行检测，最终生成接触信息并交给物理解算器处理。

针对 **UE5 中高级动作游戏客户端开发面试**，建议优先深入掌握下面这条知识链：

```mermaid
flowchart TD
    A["AABB 包围盒数学原理"] --> B["Broad Phase 粗检测"]
    B --> C["空间哈希与 SAP"]
    B --> D["BVH 与 Dynamic AABB Tree"]
    D --> E["Fat AABB 与碰撞对缓存"]
    C --> F["Narrow Phase 精检测"]
    E --> F
    F --> G["GJK、SAT"]
    G --> H["EPA、接触流形"]
    H --> I["碰撞响应与物理解算"]
    F --> J["CCD、Sweep、TOI"]
    J --> K["高速武器与投射物判定"]
```

其中 **Dynamic AABB Tree 的插入、删除、移动、树旋转、Fat AABB、候选碰撞对维护，以及 Broad Phase 与 CCD 的关系**，尤其值得深入掌握。
