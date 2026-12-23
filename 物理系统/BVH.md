# 详解 BVH（包围体层次结构）

BVH（Bounding Volume Hierarchy，包围体层次结构）是游戏引擎中非常重要的**空间加速数据结构**，广泛应用于物理碰撞检测、光线追踪、射线检测、空间查询等领域。

在 UE5 游戏客户端开发中，特别是大型开放世界、动作游戏、物理系统以及渲染相关岗位，BVH 是值得重点掌握的知识点。

你之前学习过的 **Dynamic AABB Tree（动态轴对齐包围盒树），实际上就是 BVH 的一种具体实现。**

---

# 一、为什么需要 BVH？

## 1. 暴力碰撞检测的问题

假设在一个类似鸣潮的开放世界动作游戏中，当前场景存在以下对象。

| 对象 | 数量 |
|---|---:|
| 怪物 | 1,000 |
| NPC | 500 |
| 建筑物 | 2,000 |
| 树木、岩石 | 5,000 |
| 其他碰撞体 | 1,500 |
| 合计 | 10,000 |

此时玩家释放一次范围攻击，需要检测哪些物体被击中。

最简单的实现方式就是遍历所有对象。

```cpp
// 遍历场景中所有碰撞体
for (const FCollider& Collider : AllColliders)
{
    // 对每个碰撞体进行精确碰撞检测
    if (CheckCollision(AttackShape, Collider))
    {
        // 处理攻击命中
        OnHit(Collider);
    }
}
```

一次攻击需要进行 10,000 次碰撞检测。

时间复杂度为：

\[
O(N)
\]

如果场景中所有物体还需要进行两两碰撞检测，那么检测次数为：

\[
\frac{N(N-1)}{2}
\]

当 \(N=10000\) 时：

\[
\frac{10000\times9999}{2}
=49,995,000
\]

接近 **5000 万次碰撞检测**。

时间复杂度达到：

\[
O(N^2)
\]

显然，大量检测都是没有意义的。

例如玩家正在攻击面前的怪物，几百米之外的建筑、树木、其他怪物，完全可以提前排除。

这就是 BVH 要解决的问题。

---

## 2. BVH 的核心思想

**将空间上相近的物体组织到同一个包围体中，再将多个包围体组织到更大的包围体中，最终形成一棵树。**

查询时，从最大的包围体开始检测。

- 如果与当前包围体不相交，直接跳过整个子树。
- 如果与当前包围体相交，继续检测其子节点。
- 如果到达叶子节点，再检测具体物体。

这种提前排除整组对象的操作叫作 **Pruning（剪枝）**。

BVH 能够加速查询的数学基础是，父节点的包围体包含所有子节点的包围体。[pbr-book.org](https://pbr-book.org/4ed/Primitives_and_Intersection_Acceleration/Bounding_Volume_Hierarchies?utm_source=chatgpt.com)

---

# 二、直观理解 BVH 的工作原理

假设场景中有 A、B、C、D、E、F、G、H 八个怪物。

我们将它们按照空间位置分组，然后构建一棵二叉 BVH。

下面可以拖动扫掠中心的位置，观察攻击范围变化后，哪些节点被访问、哪些子树被直接剪枝，以及哪些怪物真正被命中。

上半部分表示游戏世界，下半部分表示对应的 BVH 数据结构。圆角长条表示武器采样球移动形成的扫掠区域。



在初始位置，可以看到攻击的包围盒与 A、B 都相交，但是实际的扫掠区域只命中了 A。

这个例子体现了碰撞检测中非常重要的两个阶段。

- **Broad Phase（粗检测）**：快速筛选可能发生碰撞的对象。
- **Narrow Phase（精检测）**：计算具体几何体是否真正发生碰撞。

BVH 通常承担粗检测的工作，也可以用于加速精检测内部的几何查询。

---

# 三、BVH 的基础——Bounding Volume（包围体）

在学习 BVH 之前，首先需要理解包围体。

包围体就是使用一个相对简单的几何体，将复杂的几何物体完全包裹起来。

例如一个拥有 10 万个三角形的 Boss 模型，可以使用一个简单的长方体将它包裹起来。

只有检测到这个长方体可能发生碰撞时，才需要进一步检测内部的几何结构。

## 1. 常用的包围体

| 包围体 | 英文全称 | 中文名称 | 检测成本 | 贴合程度 |
|---|---|---|---|---|
| AABB | Axis-Aligned Bounding Box | 轴对齐包围盒 | 很低 | 一般 |
| OBB | Oriented Bounding Box | 有向包围盒 | 较高 | 较好 |
| Sphere | Bounding Sphere | 包围球 | 很低 | 取决于形状 |
| Capsule | Capsule | 胶囊体 | 较低 | 适合角色 |
| k-DOP | Discrete Oriented Polytope | 离散方向包围多面体 | 较高 | 较好 |

其中，**AABB 是 BVH 中最常见的包围体之一。**

---

## 2. AABB（轴对齐包围盒）

AABB 的所有边始终平行于当前坐标系的 X、Y、Z 轴。

只需要两个三维向量就可以表示。

```cpp
struct FAABB
{
    FVector Min;  // X、Y、Z 三个方向的最小坐标
    FVector Max;  // X、Y、Z 三个方向的最大坐标
};
```

例如：

```cpp
Min = FVector(0, 0, 0);
Max = FVector(100, 200, 300);
```

那么包围盒的范围就是：

| 坐标轴 | 最小值 | 最大值 |
|---|---:|---:|
| X | 0 | 100 |
| Y | 0 | 200 |
| Z | 0 | 300 |

包围盒中心点：

\[
Center=\frac{Min+Max}{2}
\]

半尺寸（Extent）：

\[
Extent=\frac{Max-Min}{2}
\]

UE 中可以直接使用 `FBox` 表示 AABB。

```cpp
FBox Bounds(
    FVector(0, 0, 0),
    FVector(100, 200, 300)
);

// 获取中心点
FVector Center = Bounds.GetCenter();

// 获取半尺寸
FVector Extent = Bounds.GetExtent();

// 获取完整尺寸
FVector Size = Bounds.GetSize();
```

---

## 3. 两个 AABB 如何判断是否相交？

这是一个非常高频的面试问题。

两个 AABB 相交，要求它们在 X、Y、Z 三个坐标轴上的投影区间都存在重叠。

假设两个包围盒分别为 A 和 B。

X 轴相交条件：

\[
A_{minX}\le B_{maxX}
\]

并且：

\[
A_{maxX}\ge B_{minX}
\]

Y、Z 轴同理。

### C++ 实现

```cpp
bool IntersectAABB(const FBox& A, const FBox& B)
{
    // X 轴完全分离
    if (A.Max.X < B.Min.X || A.Min.X > B.Max.X)
    {
        return false;
    }

    // Y 轴完全分离
    if (A.Max.Y < B.Min.Y || A.Min.Y > B.Max.Y)
    {
        return false;
    }

    // Z 轴完全分离
    if (A.Max.Z < B.Min.Z || A.Min.Z > B.Max.Z)
    {
        return false;
    }

    // 三个轴都存在重叠
    return true;
}
```

UE 中可以直接使用：

```cpp
bool bIntersect = BoxA.Intersect(BoxB);
```

这里将边界接触也视为相交。

### 为什么 AABB 检测速度很快？

因为它只需要进行少量数值比较。

- 不需要开平方。
- 不需要计算旋转矩阵。
- 不需要遍历三角形。
- 不需要复杂的向量运算。
- 容易使用 SIMD（单指令多数据）优化。

时间复杂度为：

\[
O(1)
\]

---

## 4. 如何合并两个 AABB？

这是构建 BVH 的核心操作之一。

假设两个子节点分别拥有包围盒 A 和 B，那么父节点的包围盒需要同时包含它们。

计算方式如下。

\[
Parent_{min}=\min(A_{min},B_{min})
\]

\[
Parent_{max}=\max(A_{max},B_{max})
\]

这里的 Min 和 Max 都是逐分量计算。

```cpp
FBox MergeAABB(const FBox& A, const FBox& B)
{
    FBox Result;

    // 分别取各个坐标轴的最小值
    Result.Min = A.Min.ComponentMin(B.Min);

    // 分别取各个坐标轴的最大值
    Result.Max = A.Max.ComponentMax(B.Max);

    Result.IsValid = 1;

    return Result;
}
```

在 UE 中更加简单：

```cpp
FBox ParentBox = BoxA + BoxB;
```

举个例子。

| 包围盒 | Min | Max |
|---|---|---|
| A | (0, 0, 0) | (10, 10, 10) |
| B | (20, 5, 0) | (30, 20, 15) |
| 父节点 | (0, 0, 0) | (30, 20, 15) |

注意，父节点的包围盒内部可能存在大量空白区域，因此不同的分组方式会直接影响 BVH 的查询效率。

---

# 四、BVH 的底层数据结构

## 1. BVH 的树形结构

BVH 通常使用二叉树实现，也存在四叉 BVH、八叉 BVH 等实现。

```mermaid
flowchart TD
    R["Root 根节点<br/>包含所有物体"]

    R --> N1["内部节点 ABCD"]
    R --> N2["内部节点 EFGH"]

    N1 --> AB["包围盒 AB"]
    N1 --> CD["包围盒 CD"]

    N2 --> EF["包围盒 EF"]
    N2 --> GH["包围盒 GH"]

    AB --> A["怪物 A"]
    AB --> B["怪物 B"]
    CD --> C["怪物 C"]
    CD --> D["怪物 D"]

    EF --> E["怪物 E"]
    EF --> F["怪物 F"]
    GH --> G["怪物 G"]
    GH --> H["怪物 H"]

    style R fill:#dbeafe,stroke:#2563eb,color:#172554
    style N1 fill:#d1fae5,stroke:#059669,color:#064e3b
    style N2 fill:#d1fae5,stroke:#059669,color:#064e3b
```

BVH 主要包含三种节点。

| 节点 | 中文名称 | 作用 |
|---|---|---|
| Root Node | 根节点 | 包含整棵树的所有对象 |
| Internal Node | 内部节点 | 管理子节点以及它们的联合包围体 |
| Leaf Node | 叶子节点 | 保存一个或多个具体对象或图元 |

需要注意：

**BVH 的两个兄弟节点允许在空间上发生重叠。**

这也是 BVH 和传统空间划分结构之间的重要区别。

---

## 2. 使用 C++ 实现 BVH 节点

下面使用 UE5 风格的 C++ 编写一个教学版本。

```cpp
struct FBVHNode
{
    // 当前节点的包围盒
    FBox Bounds = FBox(ForceInit);

    // 左子节点
    FBVHNode* Left = nullptr;

    // 右子节点
    FBVHNode* Right = nullptr;

    // 父节点，方便动态更新时向上查找
    FBVHNode* Parent = nullptr;

    // 叶子节点中保存的物体编号
    int32 ObjectID = INDEX_NONE;

    // 判断是否为叶子节点
    bool IsLeaf() const
    {
        return Left == nullptr && Right == nullptr;
    }
};
```

例如一个内部节点：

```cpp
Node->Left = LeftChild;
Node->Right = RightChild;

// 根据两个子节点计算自身的包围盒
Node->Bounds =
    LeftChild->Bounds + RightChild->Bounds;
```

一个叶子节点：

```cpp
Node->ObjectID = 1001;
Node->Bounds = MonsterBounds;
```

---

## 3. 商业引擎中常见的数组式存储

实际项目中，如果每一个节点都通过 `new` 单独分配，可能产生大量问题。

- 内存碎片。
- 频繁的内存分配。
- Cache Miss（缓存未命中）。
- 指针跳转开销。
- 不利于并行计算。

因此经常使用连续数组存储节点，通过索引访问父子节点。

```cpp
struct FBVHNode
{
    // 当前节点包围盒
    FBox Bounds = FBox(ForceInit);

    // 父节点索引
    int32 ParentIndex = INDEX_NONE;

    // 左右子节点索引
    int32 LeftIndex = INDEX_NONE;
    int32 RightIndex = INDEX_NONE;

    // 物体编号
    int32 ObjectID = INDEX_NONE;

    bool IsLeaf() const
    {
        return LeftIndex == INDEX_NONE;
    }
};

// 连续内存存储
TArray<FBVHNode> Nodes;
```

对应的内存布局可以理解为：

| 数组索引 | 节点 | 左孩子 | 右孩子 | 物体 ID |
|---:|---|---:|---:|---:|
| 0 | Root | 1 | 2 | — |
| 1 | AB | 3 | 4 | — |
| 2 | CD | 5 | 6 | — |
| 3 | A | — | — | 1001 |
| 4 | B | — | — | 1002 |
| 5 | C | — | — | 1003 |
| 6 | D | — | — | 1004 |

访问左子节点：

```cpp
const FBVHNode& LeftNode =
    Nodes[Node.LeftIndex];
```

这种数据布局更有利于缓存局部性，也便于构建节点池。

### BVH 一共有多少个节点？

假设每个叶子节点只存储一个对象，并且每个内部节点都有两个子节点。

那么：

\[
叶子节点数量=N
\]

\[
内部节点数量=N-1
\]

\[
总节点数量=2N-1
\]

例如 10,000 个物体，需要 19,999 个节点。

空间复杂度为：

\[
O(N)
\]

---

# 五、BVH 是如何构建的？

这是 BVH 最核心的内容之一。

常见的构建方式有以下几种。

| 构建算法 | 中文名称 | 特点 | 掌握优先级 |
|---|---|---|---|
| Top-Down | 自顶向下构建 | 实现简单，应用广泛 | ★★★★★ |
| Bottom-Up | 自底向上构建 | 从局部对象逐渐合并 | ★★★★ |
| Median Split | 中位数划分 | 容易获得平衡树 | ★★★★★ |
| SAH | 表面积启发式 | 查询效率通常较好 | ★★★★★ |
| LBVH | 线性 BVH | 适合 GPU 并行构建 | ★★★★ |
| Incremental Insertion | 增量插入 | 适合动态场景 | ★★★★★ |

---

## 1. Top-Down（自顶向下构建）

这是最容易理解的一种方式。

首先计算所有物体的总包围盒，然后不断将物体划分为两组，分别构建左右子树。

```mermaid
flowchart TD
    A["输入所有物体"] --> B["计算总包围盒"]
    B --> C{"是否满足叶子节点条件？"}

    C -->|是| D["创建叶子节点"]

    C -->|否| E["选择划分坐标轴"]
    E --> F["计算划分位置"]
    F --> G["划分为左右两组"]

    G --> H["递归构建左子树"]
    G --> I["递归构建右子树"]

    H --> J["合并子节点包围盒"]
    I --> J
    J --> K["返回当前节点"]
```

### 第一步：计算总包围盒

```cpp
FBox TotalBounds(ForceInit);

for (const FBox& Box : ObjectBounds)
{
    TotalBounds += Box;
}
```

### 第二步：选择划分轴

一般可以选择物体包围盒中心点分布范围最大的坐标轴。

例如：

| 坐标轴 | 中心点分布范围 |
|---|---:|
| X | 1,000 cm |
| Y | 300 cm |
| Z | 100 cm |

优先选择 X 轴。

```cpp
FVector Size = CenterBounds.GetSize();

int32 Axis = 0;

// 判断 Y 轴是否更长
if (Size.Y > Size.X)
{
    Axis = 1;
}

// 判断 Z 轴是否更长
if (Size.Z > Size[Axis])
{
    Axis = 2;
}
```

### 第三步：按照中心点排序

假设有八个物体。

| 物体 | 中心点 X 坐标 |
|---|---:|
| A | 10 |
| B | 20 |
| C | 30 |
| D | 40 |
| E | 500 |
| F | 510 |
| G | 520 |
| H | 530 |

按照中位数进行划分。

- 左子树包含 A、B、C、D。
- 右子树包含 E、F、G、H。

随后递归处理左右子树，直到满足叶子节点条件。

---

## 2. C++ 实现简单的 BVH 构建

下面使用中位数划分，并通过数组索引保存节点。

```cpp
struct FBVHObject
{
    FBox Bounds;
    int32 ObjectID;
};

struct FBVHNode
{
    FBox Bounds = FBox(ForceInit);

    int32 Left = INDEX_NONE;
    int32 Right = INDEX_NONE;

    int32 ObjectID = INDEX_NONE;

    bool IsLeaf() const
    {
        return Left == INDEX_NONE;
    }
};
```

构建函数：

```cpp
TArray<FBVHNode> Nodes;

int32 BuildBVH(TArray<FBVHObject>& Objects)
{
    if (Objects.IsEmpty())
    {
        return INDEX_NONE;
    }

    // 创建当前节点
    const int32 NodeIndex = Nodes.AddDefaulted();

    // 只有一个对象，直接生成叶子节点
    if (Objects.Num() == 1)
    {
        Nodes[NodeIndex].Bounds = Objects[0].Bounds;
        Nodes[NodeIndex].ObjectID = Objects[0].ObjectID;

        return NodeIndex;
    }

    // 第一步：计算所有物体中心点的包围盒
    FBox CenterBounds(ForceInit);

    for (const FBVHObject& Object : Objects)
    {
        CenterBounds += Object.Bounds.GetCenter();
    }

    // 第二步：选择中心点分布最长的轴
    FVector Size = CenterBounds.GetSize();

    int32 Axis = 0;

    if (Size.Y > Size.X)
    {
        Axis = 1;
    }

    if (Size.Z > Size[Axis])
    {
        Axis = 2;
    }

    // 第三步：按照中心点排序
    Objects.Sort(
        [Axis](const FBVHObject& A, const FBVHObject& B)
        {
            return A.Bounds.GetCenter()[Axis]
                 < B.Bounds.GetCenter()[Axis];
        });

    // 第四步：按照中位数划分
    const int32 Mid = Objects.Num() / 2;

    TArray<FBVHObject> LeftObjects;
    TArray<FBVHObject> RightObjects;

    for (int32 i = 0; i < Objects.Num(); ++i)
    {
        if (i < Mid)
        {
            LeftObjects.Add(Objects[i]);
        }
        else
        {
            RightObjects.Add(Objects[i]);
        }
    }

    // 第五步：递归构建左右子树
    const int32 LeftIndex = BuildBVH(LeftObjects);
    const int32 RightIndex = BuildBVH(RightObjects);

    // 第六步：记录子节点索引
    Nodes[NodeIndex].Left = LeftIndex;
    Nodes[NodeIndex].Right = RightIndex;

    // 第七步：合并子节点包围盒
    Nodes[NodeIndex].Bounds =
        Nodes[LeftIndex].Bounds +
        Nodes[RightIndex].Bounds;

    return NodeIndex;
}
```

### 为什么这里使用 NodeIndex？

注意，不能随便写成：

```cpp
FBVHNode& Node = Nodes.AddDefaulted_GetRef();

// 递归过程中可能继续向 Nodes 添加元素
Node.Left = BuildBVH(LeftObjects);
```

因为递归过程中 `TArray` 可能发生扩容，导致之前保存的引用失效。

使用索引可以规避这个问题。

这也是 C++ 容器和内存管理相关的常见面试考点。

### 构建复杂度

上面的教学实现每一层都重新排序，因此在平衡划分条件下，构建复杂度为：

\[
O(N\log^2N)
\]

实际项目可以通过以下方式进一步优化：

- 使用 `std::nth_element` 进行中位数选择。
- 使用数组区间代替创建临时数组。
- 提前 `Reserve` 节点内存。
- 并行构建左右子树。
- 使用分桶划分。

采用平均线性时间的中位数选择后，平衡构建的平均复杂度可以达到：

\[
O(N\log N)
\]

---

# 六、SAH（表面积启发式算法）★★★★★

SAH 全称为 Surface Area Heuristic，中文叫作表面积启发式算法。

这是 BVH 构建过程中非常重要的一种优化算法，尤其常见于光线追踪。

## 1. 为什么需要 SAH？

使用中位数划分，可以让左右子树的物体数量比较均衡。

但是：

**树的高度平衡，并不代表空间查询效率高。**

例如有八个物体，其中七个物体集中在一起，一个物体距离其他物体非常远。

| 物体 | X 坐标 |
|---|---:|
| A | 0 |
| B | 5 |
| C | 10 |
| D | 15 |
| E | 20 |
| F | 25 |
| G | 30 |
| H | 10,000 |

按照中位数划分：

- 左子树包含 A、B、C、D。
- 右子树包含 E、F、G、H。

右子树的包围盒会非常大，其中包含大量空白区域。

更合理的划分方式很可能是：

- 左子树包含 A、B、C、D、E、F、G。
- 右子树只包含 H。

虽然物体数量不均衡，但是空间上的分组更合理，查询时更容易剪枝。

SAH 就是通过估算不同划分方式的查询成本，选择成本较低的划分方案。

---

## 2. 为什么使用表面积？

对于具有一定统计分布的随机射线，当射线已经穿过父包围盒时，可以使用子包围盒与父包围盒的表面积之比，估算射线继续穿过子包围盒的概率。

\[
P(L|P)\approx\frac{SA(L)}{SA(P)}
\]

\[
P(R|P)\approx\frac{SA(R)}{SA(P)}
\]

其中：

- \(SA(P)\) 表示父节点包围盒表面积。
- \(SA(L)\) 表示左子节点包围盒表面积。
- \(SA(R)\) 表示右子节点包围盒表面积。

左右子节点可能同时被射线穿过，所以这两个概率相加可以大于 1。

这是经典光线追踪 SAH 的成本模型。对于特定方向的射线、范围攻击、物理扫掠等查询，需要结合实际查询分布评估效果。[pbr-book.org](https://pbr-book.org/4ed/Primitives_and_Intersection_Acceleration/Bounding_Volume_Hierarchies?utm_source=chatgpt.com)

---

## 3. AABB 表面积计算

假设包围盒的长、宽、高分别为：

\[
x,y,z
\]

表面积为：

\[
SA=2(xy+xz+yz)
\]

C++ 实现：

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
```

---

## 4. SAH 成本公式

一个常用的简化公式为：

\[
\boxed{
C=C_T+
\frac{SA(L)}{SA(P)}N_LC_I+
\frac{SA(R)}{SA(P)}N_RC_I
}
\]

| 参数 | 含义 |
|---|---|
| \(C\) | 当前划分方案的预计成本 |
| \(C_T\) | 遍历内部节点的成本 |
| \(C_I\) | 检测一个具体图元的成本 |
| \(SA(P)\) | 父节点表面积 |
| \(SA(L)\) | 左子节点表面积 |
| \(SA(R)\) | 右子节点表面积 |
| \(N_L\) | 左子节点图元数量 |
| \(N_R\) | 右子节点图元数量 |

核心思想是同时考虑两个因素。

1. 进入该子节点的概率。
2. 进入该子节点后需要执行多少次检测。

---

## 5. 举例计算 SAH

假设：

\[
C_T=1,\quad C_I=1
\]

父节点表面积为 1000，共有 100 个图元。

现在有两种划分方案。

| 参数 | 方案 A | 方案 B |
|---|---:|---:|
| 左子节点表面积 | 800 | 200 |
| 右子节点表面积 | 700 | 300 |
| 左子节点物体数量 | 50 | 70 |
| 右子节点物体数量 | 50 | 30 |

### 方案 A

\[
C_A=1+\frac{800}{1000}\times50
+\frac{700}{1000}\times50
\]

\[
C_A=76
\]

### 方案 B

\[
C_B=1+\frac{200}{1000}\times70
+\frac{300}{1000}\times30
\]

\[
C_B=24
\]

虽然方案 B 的左右节点数量更加不均衡，但是预计查询成本明显更低。

因此 SAH 会优先选择方案 B。

---

## 6. SAH 如何决定停止划分？

如果不继续划分，直接创建叶子节点，预计成本为：

\[
C_{Leaf}=N\times C_I
\]

假设当前存在 8 个三角形。

直接检测成本：

\[
C_{Leaf}=8
\]

如果继续划分后的成本为：

\[
C_{Split}=10
\]

此时继续划分可能得不偿失，可以直接创建包含 8 个三角形的叶子节点。

```cpp
if (SplitCost >= LeafCost)
{
    // 继续划分没有收益
    CreateLeafNode();
}
else
{
    // 继续构建子树
    BuildChildNodes();
}
```

实际引擎还会结合最大叶子容量、最大树深度等限制。

---

## 7. Binned SAH（分桶 SAH）

如果每次都尝试所有可能的划分位置，构建成本会非常高。

因此实际项目经常使用分桶优化。

例如将 X 轴的中心点范围划分成 8 个桶。

| 桶编号 | 物体数量 |
|---|---:|
| Bucket 0 | 20 |
| Bucket 1 | 15 |
| Bucket 2 | 30 |
| Bucket 3 | 5 |
| Bucket 4 | 0 |
| Bucket 5 | 0 |
| Bucket 6 | 10 |
| Bucket 7 | 20 |

只需要在桶之间选择划分位置。

通过前缀、后缀累计计算左右包围盒以及物体数量，就可以快速得到每种划分方案的 SAH 成本。

```cpp
// 伪代码
for (int32 i = 0; i < BucketCount - 1; ++i)
{
    // 左侧所有桶合并后的包围盒
    FBox LeftBounds = PrefixBounds[i];

    // 右侧所有桶合并后的包围盒
    FBox RightBounds = SuffixBounds[i + 1];

    // 计算划分成本
    double Cost =
        GetSurfaceArea(LeftBounds) * LeftCount[i] +
        GetSurfaceArea(RightBounds) * RightCount[i + 1];

    // 保存成本最低的方案
    if (Cost < BestCost)
    {
        BestCost = Cost;
        BestSplit = i;
    }
}
```

这里比较的是同一个父节点下的划分方案，因此可以暂时省略相同的父节点表面积和固定成本。

---

# 七、BVH 如何进行碰撞查询？

## 1. AABB Overlap（包围盒重叠查询）

假设玩家释放一个范围攻击，首先生成一个攻击范围包围盒。

然后从 BVH 根节点开始查找。

```mermaid
flowchart TD
    A["攻击范围包围盒"] --> B["检测根节点"]
    B --> C{"包围盒是否相交？"}

    C -->|否| D["剪枝<br/>跳过整个子树"]
    C -->|是| E{"是否为叶子节点？"}

    E -->|是| F["加入候选物体列表"]
    E -->|否| G["访问左右子节点"]

    G --> C

    F --> H["执行精确碰撞检测"]
    H --> I{"实际命中？"}
    I -->|是| J["处理伤害"]
    I -->|否| K["忽略"]
```

### 递归版本

```cpp
void QueryBVH(
    int32 NodeIndex,
    const FBox& QueryBox,
    TArray<int32>& OutObjects)
{
    if (NodeIndex == INDEX_NONE)
    {
        return;
    }

    const FBVHNode& Node = Nodes[NodeIndex];

    // 当前节点不相交
    // 直接剪掉整个子树
    if (!Node.Bounds.Intersect(QueryBox))
    {
        return;
    }

    // 如果是叶子节点
    if (Node.IsLeaf())
    {
        // 保存候选物体
        OutObjects.Add(Node.ObjectID);
        return;
    }

    // 继续查询左右子节点
    QueryBVH(Node.Left, QueryBox, OutObjects);
    QueryBVH(Node.Right, QueryBox, OutObjects);
}
```

最关键的代码就是：

```cpp
if (!Node.Bounds.Intersect(QueryBox))
{
    return;
}
```

假设当前节点下面有 5000 个物体，只需要一次 AABB 检测，就有可能排除这 5000 个物体。

---

## 2. 非递归版本

实际引擎中，还可以使用显式栈进行遍历。

```cpp
void QueryBVH(
    int32 RootIndex,
    const FBox& QueryBox,
    TArray<int32>& OutObjects)
{
    if (RootIndex == INDEX_NONE)
    {
        return;
    }

    // 小规模遍历优先使用内联存储
    TArray<int32, TInlineAllocator<64>> Stack;

    Stack.Add(RootIndex);

    while (!Stack.IsEmpty())
    {
        // 取出栈顶节点
        const int32 NodeIndex = Stack.Pop();

        const FBVHNode& Node = Nodes[NodeIndex];

        // 包围盒不相交，直接剪枝
        if (!Node.Bounds.Intersect(QueryBox))
        {
            continue;
        }

        // 叶子节点
        if (Node.IsLeaf())
        {
            OutObjects.Add(Node.ObjectID);
            continue;
        }

        // 压入左右子节点
        Stack.Add(Node.Right);
        Stack.Add(Node.Left);
    }
}
```

这种方式属于 DFS（Depth First Search，深度优先搜索）。

优点包括：

- 避免深层递归带来的调用栈风险。
- 更容易控制遍历顺序。
- 方便提前终止。
- 便于复用临时内存。

---

# 八、BVH 如何加速射线检测？

这是物理系统和图形学共同的高频考点。

例如：

- 射击游戏子弹命中检测。
- 玩家与 NPC 的视线检测。
- 鼠标点击拾取。
- 角色地面检测。
- 光线追踪阴影。
- 光线追踪反射。

这些功能都可以利用 BVH 加速。

## 1. 射线的数学表达式

一条射线可以表示为：

\[
P(t)=O+tD
\]

其中：

| 参数 | 含义 |
|---|---|
| \(O\) | Origin，射线起点 |
| \(D\) | Direction，射线方向 |
| \(t\) | 射线参数 |
| \(P(t)\) | 射线上某一点 |

如果方向向量已经归一化，那么 \(t\) 就表示实际距离。

---

## 2. 射线与 AABB 相交——Slab Algorithm（平板法）

AABB 可以理解为三个方向的平板区域的交集。

- X 轴存在一个最小平面和最大平面。
- Y 轴存在一个最小平面和最大平面。
- Z 轴存在一个最小平面和最大平面。

先分别计算射线在三个方向上进入和离开包围盒的参数范围。

以 X 轴为例：

\[
t_1=\frac{Min_X-O_X}{D_X}
\]

\[
t_2=\frac{Max_X-O_X}{D_X}
\]

由于射线方向可能为负数，因此需要取：

\[
t_{XEnter}=\min(t_1,t_2)
\]

\[
t_{XExit}=\max(t_1,t_2)
\]

同理计算 Y、Z 轴。

最终进入时间：

\[
t_{Enter}=\max(t_{XEnter},t_{YEnter},t_{ZEnter})
\]

最终离开时间：

\[
t_{Exit}=\min(t_{XExit},t_{YExit},t_{ZExit})
\]

对于长度为 \(L\) 的射线段，相交条件为：

\[
\boxed{
\max(0,t_{Enter})\le \min(L,t_{Exit})
}
\]

### 举例

假设分别计算出了三个轴的有效区间。

| 坐标轴 | 进入距离 | 离开距离 |
|---|---:|---:|
| X | 2 | 8 |
| Y | 4 | 10 |
| Z | 3 | 6 |

最终：

\[
t_{Enter}=\max(2,4,3)=4
\]

\[
t_{Exit}=\min(8,10,6)=6
\]

有效区间为：

\[
[4,6]
\]

说明射线从距离 4 的位置进入包围盒，从距离 6 的位置离开包围盒。

---

## 3. C++ 实现射线与 AABB 检测

```cpp
bool RayIntersectAABB(
    const FVector& Origin,
    const FVector& Direction,
    const FBox& Box,
    double MaxDistance,
    double& OutDistance)
{
    double TMin = 0.0;
    double TMax = MaxDistance;

    // 分别处理 X、Y、Z 三个坐标轴
    for (int32 Axis = 0; Axis < 3; ++Axis)
    {
        // 射线与当前轴对应的平面平行
        if (Direction[Axis] == 0.0)
        {
            // 起点在该轴的包围盒范围之外
            if (Origin[Axis] < Box.Min[Axis] ||
                Origin[Axis] > Box.Max[Axis])
            {
                return false;
            }

            continue;
        }

        // 提前计算方向倒数
        const double InvDir = 1.0 / Direction[Axis];

        double T1 =
            (Box.Min[Axis] - Origin[Axis]) * InvDir;

        double T2 =
            (Box.Max[Axis] - Origin[Axis]) * InvDir;

        // 处理负方向
        if (T1 > T2)
        {
            Swap(T1, T2);
        }

        // 更新三个轴的公共区间
        TMin = FMath::Max(TMin, T1);
        TMax = FMath::Min(TMax, T2);

        // 公共区间不存在
        if (TMin > TMax)
        {
            return false;
        }
    }

    // 返回进入包围盒的距离
    OutDistance = TMin;

    return true;
}
```

这里假设方向已经归一化，最大检测距离非负。

实际引擎还会进一步优化浮点数精度、方向倒数缓存和 SIMD 并行检测。

---

## 4. Near First（优先遍历近节点）

假设一条射线同时穿过左右两个子节点。

| 节点 | 射线进入距离 |
|---|---:|
| 左子节点 | 10 米 |
| 右子节点 | 50 米 |

优先遍历左子节点。

如果在左子树中找到了一个距离 15 米的真实命中点，那么当前最近命中距离就可以更新为 15 米。

而右子节点最早也需要在 50 米处才会相交。

因此右子树可以直接剪枝。

```cpp
// 已经存在更近的真实命中点
if (NodeEnterDistance > ClosestHitDistance)
{
    return;
}
```

这对于寻找最近命中点的射线检测非常有效。

### 三种常见查询模式

| 查询模式 | 含义 | 优化方式 |
|---|---|---|
| Any Hit | 任意命中 | 找到一个有效命中即可退出 |
| Closest Hit | 最近命中 | 根据最近命中距离持续剪枝 |
| All Hits | 所有命中 | 保留所有满足查询要求的结果 |

例如：

- AI 视线是否被遮挡，可以使用 Any Hit。
- 子弹首先击中谁，可以使用 Closest Hit。
- 穿透攻击需要获取沿途目标，可以使用相应的多命中查询。

需要注意，**UE 的 `SweepMultiByChannel` 并不保证返回整条路径上所有阻挡对象**。它会返回符合条件的重叠命中以及最近的阻挡命中，并在该阻挡位置停止后续检测。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/UWorld/SweepMultiByChannel?application_version=5.5\&utm_source=chatgpt.com)

---

# 九、BVH 如何处理动态物体？★★★★★

这是游戏开发面试中非常重要的部分。

静态场景可以预先构建 BVH。

但是游戏中的角色、怪物、子弹、可移动物体，每一帧都可能发生位置变化。

难道每一帧都需要重新构建整棵 BVH？

通常有以下几种处理方式。

| 方式 | 中文名称 | 特点 |
|---|---|---|
| Refit | 自底向上更新包围盒 | 更新快，树结构不变 |
| Reinsert | 删除后重新插入 | 适合位置变化较大的对象 |
| Rotation | 树旋转 | 局部调整树结构 |
| Rebuild | 重新构建 | 恢复树的查询质量 |
| Fat AABB | 膨胀包围盒 | 降低频繁更新成本 |

---

## 1. Refit（重新拟合包围盒）

假设怪物 A 移动了。

```mermaid
flowchart TD
    R["Root<br/>③ 更新根节点"]

    R --> AB["AB<br/>② 重新合并"]
    R --> CD["CD<br/>保持不变"]

    AB --> A["A<br/>① 位置发生变化"]
    AB --> B["B"]

    CD --> C["C"]
    CD --> D["D"]

    style A fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    style AB fill:#fef3c7,stroke:#d97706,color:#78350f
    style R fill:#fef3c7,stroke:#d97706,color:#78350f
```

只需要执行三个步骤。

1. 更新 A 的包围盒。
2. 重新计算 A、B 的父节点包围盒。
3. 继续向上更新，直到根节点。

其他子树无需重新构建。

```cpp
void Refit(int32 LeafIndex, const FBox& NewBounds)
{
    // 更新叶子节点
    Nodes[LeafIndex].Bounds = NewBounds;

    int32 ParentIndex = Nodes[LeafIndex].ParentIndex;

    // 向上更新所有祖先节点
    while (ParentIndex != INDEX_NONE)
    {
        FBVHNode& Parent = Nodes[ParentIndex];

        const FBox& LeftBounds =
            Nodes[Parent.LeftIndex].Bounds;

        const FBox& RightBounds =
            Nodes[Parent.RightIndex].Bounds;

        // 重新合并包围盒
        Parent.Bounds = LeftBounds + RightBounds;

        ParentIndex = Parent.ParentIndex;
    }
}
```

假设树的高度为 \(H\)，单个叶子的更新时间复杂度为：

\[
O(H)
\]

平衡情况下约为：

\[
O(\log N)
\]

如果所有叶子节点同时发生变化，可以采用一次自底向上的整体 Refit，成本为 \(O(N)\)。

### Refit 有什么缺点？

假设 A 和 B 原本距离很近，所以被组织在同一个父节点下。

但是 A 经过一段时间的移动，跑到了距离 B 几千米的位置。

如果一直使用 Refit，那么：

- A 和 B 仍然属于同一个父节点。
- 父节点的包围盒变得非常大。
- 包围盒内部出现大量无效空间。
- 与其他节点的重叠增加。
- 剪枝效果逐渐变差。

这就是 **BVH 质量退化**。

Refit 保证了包围盒包含关系的正确性，但无法保证原来的空间分组仍然合理。

---

## 2. Reinsert（重新插入）

当物体移动较远时，可以先删除原有叶子节点，再根据新的空间位置重新加入 BVH。

流程如下。

```mermaid
flowchart TD
    A["物体位置变化"] --> B["计算新的 AABB"]
    B --> C["从原位置移除叶子节点"]
    C --> D["修复原来的父节点关系"]
    D --> E["寻找适合的新兄弟节点"]
    E --> F["创建新的父节点"]
    F --> G["向上更新包围盒"]
    G --> H["必要时执行局部平衡"]
```

### 如何寻找合适的兄弟节点？

通常可以根据插入后的包围盒增量成本选择。

\[
\Delta SA=SA(A\cup B)-SA(A)
\]

其中：

- \(A\) 表示已有节点。
- \(B\) 表示准备插入的新节点。
- \(A\cup B\) 表示同时包含两个节点的联合包围盒。

```cpp
double CalculateInsertCost(
    const FBox& ExistingBox,
    const FBox& NewBox)
{
    // 插入之前的表面积
    double OldArea = GetSurfaceArea(ExistingBox);

    // 插入之后的联合包围盒
    FBox MergedBox = ExistingBox + NewBox;

    // 插入之后的表面积
    double NewArea = GetSurfaceArea(MergedBox);

    return NewArea - OldArea;
}
```

倾向于选择表面积增加较小的节点。

更完整的实现还会考虑祖先节点的面积增长成本，以及是否应该直接与当前节点组成新的父节点。Box2D 的动态树就有专门的贪心插入成本算法。[box2d.org](https://box2d.org/posts/2025/03/dynamic-tree-improvements/?utm_source=chatgpt.com)

---

## 3. Fat AABB（膨胀包围盒）★★★★★

这是 Dynamic AABB Tree 中非常经典的优化手段。

假设一个角色每帧移动 2 cm。

如果每移动一次就更新树结构，会带来大量不必要的开销。

因此可以给真实 AABB 增加一定的冗余空间。

假设真实包围盒为：

```cpp
Min = FVector(0, 0, 0);
Max = FVector(100, 100, 200);
```

向四周增加 20 cm 的冗余空间。

```cpp
FBox FatBounds = RealBounds.ExpandBy(20.0);
```

得到：

```cpp
Min = FVector(-20, -20, -20);
Max = FVector(120, 120, 220);
```

只要真实包围盒仍然完全位于膨胀包围盒内部，就可以暂时不调整 BVH 中存储的包围盒。

```cpp
void UpdateObject(
    int32 NodeIndex,
    const FBox& NewRealBounds)
{
    const FBox& FatBounds = Nodes[NodeIndex].Bounds;

    // 新包围盒仍然位于旧膨胀包围盒内部
    if (FatBounds.IsInsideOrOn(NewRealBounds.Min) &&
        FatBounds.IsInsideOrOn(NewRealBounds.Max))
    {
        // 无需调整树结构
        return;
    }

    // 超出原有范围
    RemoveLeaf(NodeIndex);

    // 重新生成膨胀包围盒
    Nodes[NodeIndex].Bounds =
        NewRealBounds.ExpandBy(20.0);

    // 重新插入
    InsertLeaf(NodeIndex);
}
```

注意，这里省略的是 BVH 的结构更新，物体本身的真实位置和碰撞几何仍然需要更新。

### 进一步优化：根据速度膨胀

对于高速移动物体，可以根据速度和预计移动方向扩展包围盒。

```cpp
FVector Displacement = Velocity * DeltaTime;

FBox PredictedBounds =
    CurrentBounds.ShiftBy(Displacement);

// 合并当前位置和预测位置
FBox FatBounds =
    CurrentBounds + PredictedBounds;

// 增加额外安全边距
FatBounds = FatBounds.ExpandBy(10.0);
```

### Fat AABB 的优缺点

| 优点 | 缺点 |
|---|---|
| 减少树结构更新 | 增加误判候选 |
| 减少删除和重新插入 | 增加节点重叠 |
| 降低小幅移动成本 | 过度膨胀会降低查询效率 |

这种技术属于典型的更新成本与查询成本之间的权衡。[box2d.org](https://box2d.org/documentation/group__constants.html?utm_source=chatgpt.com)

**注意，Fat AABB 不能代替 CCD（连续碰撞检测），也不能单独解决高速物体穿透问题。**

---

## 4. Rotation（树旋转）

如果持续进行增量插入，可能导致 BVH 退化。

例如物体按照 X 坐标递增的顺序加入树中，某些简单插入算法可能不断向右侧添加节点。

最终树的高度可能接近：

\[
H=N
\]

此时查询和更新的成本都会明显增加。

因此动态 BVH 可以进行局部树旋转。

旋转时一般考虑：

- 左右子树高度。
- 节点包围盒表面积。
- 旋转后的空间重叠大小。
- 旋转后的预计查询成本。

BVH 的优化目标强调空间查询效率，所以旋转策略不一定与 AVL 平衡二叉搜索树完全相同。[box2d.org](https://box2d.org/posts/2014/08/balancing-dynamic-trees/?utm_source=chatgpt.com)

---

# 十、BVH 在物理碰撞系统中的位置

完整的物理碰撞流程可以分为以下几个阶段。

```mermaid
flowchart TD
    A["物体位置与旋转更新"]
    A --> B["更新世界空间 AABB"]

    B --> C["Broad Phase 粗检测<br/>BVH / Dynamic AABB Tree"]

    C --> D["生成潜在碰撞对"]

    D --> E["Narrow Phase 精检测"]

    E --> F["GJK / SAT / 专用几何检测"]

    F --> G{"是否发生碰撞？"}

    G -->|否| H["丢弃"]
    G -->|是| I["计算接触点、法线、穿透深度"]

    I --> J["碰撞约束求解"]
    J --> K["更新速度和位置"]

    style C fill:#dbeafe,stroke:#2563eb,color:#172554
    style E fill:#d1fae5,stroke:#059669,color:#064e3b
    style I fill:#fef3c7,stroke:#d97706,color:#78350f
```

结合你之前学习过的 GJK 和 EPA，可以建立完整的知识体系。

| 算法 | 所属阶段 | 作用 |
|---|---|---|
| BVH | 粗检测、几何查询加速 | 快速排除不可能碰撞的对象 |
| Dynamic AABB Tree | 粗检测 | 动态管理碰撞体 |
| SAP | 粗检测 | 通过坐标轴投影筛选碰撞对 |
| GJK | 精检测 | 检测凸体相交、计算距离 |
| EPA | 精检测 | 求解凸体穿透深度及方向 |
| SAT | 精检测 | 使用分离轴判断相交 |
| CCD | 连续碰撞检测 | 检测运动过程中是否发生碰撞 |
| Solver | 约束求解 | 计算碰撞之后的运动响应 |

实际物理引擎会根据几何体类型选择不同算法，例如球体与球体通常直接使用专门的距离公式。

---

## BVH 如何进行物体之间的两两碰撞检测？

前面介绍的是一个查询体与整棵 BVH 进行检测。

除此以外，BVH 还可以进行 **Tree vs Tree（树与树检测）**。

例如两批物体分别使用两棵 BVH 管理。

首先检测两个根节点。

- 根节点不相交，直接排除两棵树之间的所有物体组合。
- 根节点相交，继续选择子节点进行检测。
- 当两个节点都是叶子节点时，生成潜在碰撞对。

```cpp
// 教学伪代码
void CollideTrees(Node* A, Node* B)
{
    // 两个节点包围盒不相交
    if (!A->Bounds.Intersect(B->Bounds))
    {
        return;
    }

    // 两个节点都为叶子节点
    if (A->IsLeaf() && B->IsLeaf())
    {
        AddCollisionPair(A, B);
        return;
    }

    // 优先展开表面积较大的非叶子节点
    if (B->IsLeaf() ||
        (!A->IsLeaf() && Area(A) > Area(B)))
    {
        CollideTrees(A->Left, B);
        CollideTrees(A->Right, B);
    }
    else
    {
        CollideTrees(A, B->Left);
        CollideTrees(A, B->Right);
    }
}
```

如果用于同一棵树内部的自碰撞检测，还需要避免：

- 自己和自己检测。
- A、B 与 B、A 重复检测。
- 同一个碰撞对被重复添加。

---

# 十一、BVH 在 UE5 Chaos 中的应用

UE5 的 Chaos 物理系统包含 AABB Tree 等空间加速结构。

在 Epic 的公开 API 中，可以找到：

```cpp
Chaos::TAABBTree
```

相关头文件路径：

```cpp
Engine/Source/Runtime/Experimental/Chaos/
Public/Chaos/AABBTree.h
```

公开接口包含 `Raycast`、`Sweep`、`Overlap` 以及树重建相关功能。不同 UE5 版本和配置可能采用不同的空间加速结构组合。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Chaos/TAABBTree?utm_source=chatgpt.com)

## 1. UE5 常用碰撞查询

| UE5 API | 中文含义 | 常见应用 |
|---|---|---|
| `LineTraceSingleByChannel` | 单次射线检测 | 子弹、地面检测 |
| `LineTraceMultiByChannel` | 多命中射线检测 | 沿途目标检测 |
| `SweepSingleByChannel` | 单次形状扫掠 | 角色移动 |
| `SweepMultiByChannel` | 多命中形状扫掠 | 武器攻击 |
| `OverlapMultiByObjectType` | 多对象重叠查询 | AOE 范围攻击 |
| `OverlapBlockingTestByChannel` | 阻挡重叠检测 | 出生位置检测 |

这些场景查询的概念流程可以理解为：

```mermaid
flowchart TD
    A["游戏逻辑层<br/>UWorld 查询接口"]
    A --> B["Scene Query 场景查询"]
    B --> C["空间加速结构<br/>AABB Tree 等"]
    C --> D["快速筛选候选碰撞体"]
    D --> E["碰撞过滤与具体几何检测"]
    E --> F["生成 FHitResult 或 FOverlapResult"]
    F --> G["返回游戏逻辑层"]
```

实际源码中的过滤操作可能穿插在不同遍历阶段，具体调用链取决于查询类型和引擎版本。

---

## 2. 动作游戏武器攻击案例

假设玩家挥动一把长剑。

我们在剑身上布置多个 Socket（骨骼插槽）。

- SwordRoot，剑根。
- SwordMiddle，剑身。
- SwordTip，剑尖。

每帧获取这些 Socket 的位置，分别从上一帧的位置向当前帧的位置执行 Sphere Sweep（球体扫掠）。

```cpp
void ACombatCharacter::CheckWeaponHit(
    const FVector& PreviousPos,
    const FVector& CurrentPos)
{
    TArray<FHitResult> Hits;

    // 定义攻击检测球体
    FCollisionShape Shape =
        FCollisionShape::MakeSphere(12.0f);

    // 设置碰撞查询参数
    FCollisionQueryParams Params;

    // 忽略自身
    Params.AddIgnoredActor(this);

    // 使用简单碰撞
    Params.bTraceComplex = false;

    // 执行球体扫掠
    GetWorld()->SweepMultiByChannel(
        Hits,
        PreviousPos,
        CurrentPos,
        FQuat::Identity,
        ECC_GameTraceChannel1,
        Shape,
        Params
    );

    // 遍历命中结果
    for (const FHitResult& Hit : Hits)
    {
        AActor* Target = Hit.GetActor();

        if (!IsValid(Target))
        {
            continue;
        }

        // 同一次攻击避免重复命中
        if (HitActors.Contains(Target))
        {
            continue;
        }

        HitActors.Add(Target);

        // 执行项目自己的伤害逻辑
        ApplyAttackDamage(Target);
    }
}
```

这里假设项目已经配置了专用攻击通道，并在每次新攻击开始时清空 `HitActors`。

### 底层如何利用 BVH？

以剑尖的球体扫掠为例。

假设：

- 上一帧位置为 \(P_0\)。
- 当前帧位置为 \(P_1\)。
- 检测球半径为 \(r\)。

可以构造一个包含整段直线运动过程的 AABB。

\[
Min=\min(P_0,P_1)-(r,r,r)
\]

\[
Max=\max(P_0,P_1)+(r,r,r)
\]

```cpp
// 用于演示扫掠区域的保守包围盒
FBox SweepBounds(ForceInit);

SweepBounds += PreviousPos;
SweepBounds += CurrentPos;

// 向四周扩展球体半径
SweepBounds = SweepBounds.ExpandBy(Radius);
```

然后使用 BVH 筛选潜在目标，再执行实际球体与目标几何体的扫掠检测。

更高效的实现还可以直接使用扩展节点包围盒与运动线段进行相交测试，进一步减少候选数量。

### 为什么使用 BVH 仍然可能发生武器漏判？

因为 BVH 只能加速已经定义好的查询。

挥剑时剑尖实际走的是一条弧线，而两帧之间直接执行 Sphere Sweep 检测的是一条直线路径。

当两帧之间旋转角度过大时，真实弧线可能超出直线扫掠的覆盖范围。

因此仍然需要：

- 多 Socket 采样。
- 根据旋转角度增加子步。
- 根据武器长度设置采样间距。
- 设置合理的 Sweep 半径。
- 同一次攻击进行命中去重。
- 必要时进行服务器历史碰撞回溯。

这是动作游戏开发中需要特别注意的问题。

---

# 十二、BVH 在光线追踪中的应用

BVH 除了应用于物理碰撞检测，也是现代硬件光线追踪的核心加速结构。

假设一个场景拥有 1000 万个三角形。

如果一条光线需要遍历全部三角形，就需要进行 1000 万次射线与三角形检测。

使用 BVH 后，可以先检测包围盒，只对少量候选三角形执行精确求交。

## 1. TLAS 和 BLAS

现代硬件光线追踪通常采用两层加速结构。

| 名称 | 英文全称 | 中文名称 |
|---|---|---|
| BLAS | Bottom Level Acceleration Structure | 底层加速结构 |
| TLAS | Top Level Acceleration Structure | 顶层加速结构 |

UE5 硬件光线追踪也使用这种两层 BVH 架构。[Epic Developer Community](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/ray-tracing-performance-guide-in-unreal-engine?utm_source=chatgpt.com)

```mermaid
flowchart TD
    T["TLAS<br/>整个场景的实例"]

    T --> A["树木实例 A<br/>Transform A"]
    T --> B["树木实例 B<br/>Transform B"]
    T --> C["角色实例"]
    T --> D["建筑实例"]

    A --> BL1["树木 BLAS"]
    B --> BL1

    C --> BL2["角色 BLAS"]
    D --> BL3["建筑 BLAS"]

    BL1 --> M1["树木三角形"]
    BL2 --> M2["角色三角形"]
    BL3 --> M3["建筑三角形"]

    style T fill:#dbeafe,stroke:#2563eb,color:#172554
    style BL1 fill:#d1fae5,stroke:#059669,color:#064e3b
    style BL2 fill:#d1fae5,stroke:#059669,color:#064e3b
    style BL3 fill:#d1fae5,stroke:#059669,color:#064e3b
```

### BLAS（底层加速结构）

主要管理一个或一组几何资源内部的图元。

例如：

- 一个角色模型的三角形。
- 一棵树的三角形。
- 一栋建筑的三角形。

### TLAS（顶层加速结构）

主要管理场景中不同的几何实例。

例如：

- 场景中的第一个角色。
- 场景中的第二个角色。
- 不同位置、不同缩放的树木。
- 不同位置的建筑。

---

## 2. 为什么需要两层 BVH？

假设场景中存在 1000 棵使用相同模型的树木。

每棵树包含 10 万个三角形。

如果所有实例都独立保存完整的几何加速结构，就会造成大量重复数据。

使用 TLAS 和 BLAS 后，可以让：

- 树木模型只构建一份可共享的 BLAS。
- TLAS 管理 1000 个不同的实例。
- 每个实例拥有自己的 Transform（变换矩阵）。

这样可以有效减少重复存储。

---

## 3. 物体移动后需要重建 BLAS 吗？

需要根据物体的变化方式判断。

| 变化方式 | BLAS | TLAS |
|---|---|---|
| 静态建筑保持不动 | 通常可复用 | 保持实例有效 |
| 刚体位置发生变化 | 通常可复用 | 更新实例变换 |
| 刚体旋转 | 通常可复用 | 更新实例变换 |
| 骨骼动画导致顶点变化 | 可能更新或重建 | 相应更新 |
| WPO 顶点偏移 | 按配置更新或重建 | 相应更新 |
| 模型拓扑结构变化 | 通常需要重建 | 相应更新 |

这也是 UE5 中大量高面数骨骼网格开启硬件光线追踪后，可能产生显著 GPU 开销的原因之一。

Epic 的性能指南特别指出，动态变形网格的 BLAS 构建成本通常与参与变形的三角形数量有关。[Epic Developer Community](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/ray-tracing-performance-guide-in-unreal-engine?utm_source=chatgpt.com)

---

# 十三、LBVH（线性 BVH）

LBVH 全称 Linear Bounding Volume Hierarchy。

它的主要特点是构建速度快，适合 GPU 并行构建。

## 1. 为什么需要 LBVH？

传统 SAH 构建需要不断计算不同划分方案的成本。

虽然查询效果通常比较好，但是构建过程相对复杂。

对于每帧大量几何体发生变化的场景，构建成本可能成为瓶颈。

LBVH 通过 Morton Code（莫顿编码）将三维空间位置映射到一维整数，然后通过排序构建层次结构。

---

## 2. Morton Code（莫顿编码）

假设某个物体经过归一化和量化后，三维坐标为：

\[
X=5,\quad Y=3,\quad Z=6
\]

转换为二进制：

| 坐标 | 二进制 |
|---|---|
| X | 101 |
| Y | 011 |
| Z | 110 |

按照 XYZ 的顺序交错排列二进制位：

| 位序 | X | Y | Z |
|---|---:|---:|---:|
| 高位 | 1 | 0 | 1 |
| 中位 | 0 | 1 | 1 |
| 低位 | 1 | 1 | 0 |

得到：

\[
MortonCode=101011110_2
\]

Morton 编码具有一定的空间局部性。

空间上相近的物体通常有机会获得相近的编码，但由于空间曲线存在跳跃，并不保证所有相邻物体的编码都接近。

## 3. LBVH 构建流程

```mermaid
flowchart TD
    A["获取所有物体中心点"]
    A --> B["坐标归一化与量化"]
    B --> C["生成 Morton Code"]
    C --> D["Radix Sort 基数排序"]
    D --> E["根据相同二进制前缀构建层次"]
    E --> F["自底向上合并包围盒"]
    F --> G["生成 BVH"]
```

## 4. SAH 和 LBVH 的区别

| 对比项 | SAH | LBVH |
|---|---|---|
| 核心思想 | 最小化预计查询成本 | 根据空间编码组织物体 |
| 构建速度 | 相对较慢 | 较快 |
| 查询效率 | 通常较高 | 通常略低 |
| 并行构建 | 相对复杂 | 容易并行 |
| 适合场景 | 静态、高查询频率场景 | 大规模动态几何 |
| 主要优势 | 树的空间质量 | 构建吞吐量 |

还有一种 HLBVH（Hierarchical Linear BVH），可以先使用 Morton 编码构建局部子树，再使用 SAH 构建上层结构，兼顾构建速度和查询质量。[pbr-book.org](https://pbr-book.org/4ed/Primitives_and_Intersection_Acceleration/Bounding_Volume_Hierarchies?utm_source=chatgpt.com)

---

# 十四、BVH 和八叉树、KD-Tree、空间哈希的区别

这是游戏客户端面试中的高频对比题。

## 1. 最核心的区别

**BVH 主要划分物体集合，八叉树和传统 KD-Tree 主要划分空间。**

例如场景中存在 1000 个物体。

BVH 会考虑如何将这 1000 个物体组织成若干组。

八叉树会将整个空间划分成八个子空间，再管理落入其中的物体。

---

## 2. 数据结构对比

| 特性 | BVH | 八叉树 Octree | KD-Tree | 空间哈希 Spatial Hash |
|---|---|---|---|---|
| 核心划分对象 | 物体集合 | 三维空间 | 空间 | 网格单元 |
| 子节点数量 | 常见 2、4、8 | 8 | 2 | 无固定树结构 |
| 兄弟区域重叠 | 允许 | 标准版本不重叠 | 标准版本不重叠 | 网格通常不重叠 |
| 空间适应性 | 高 | 中等 | 高 | 依赖网格尺寸 |
| 动态更新 | 动态版本较好 | 中等 | 相对困难 | 很好 |
| 大小差异明显的物体 | 较适合 | 需要额外处理 | 较适合静态数据 | 容易产生问题 |
| 射线检测 | 很适合 | 较适合 | 很适合 | 依赖网格遍历 |
| 常见应用 | 物理、光追 | 场景管理 | 静态空间查询 | 大量动态单位 |

---

## 3. 游戏开发中应该如何选择？

| 游戏需求 | 推荐优先考虑 |
|---|---|
| 大量静态三角形射线检测 | SAH BVH |
| 动态角色物理碰撞 | Dynamic AABB Tree |
| 大量大小相近的小怪 | 空间哈希、均匀网格 |
| 开放世界区域查询 | 八叉树、分层网格 |
| GPU 大量动态几何构建 | LBVH |
| 硬件光线追踪 | TLAS + BLAS |
| AI 周围目标搜索 | 空间哈希、BVH、八叉树 |
| 大量尺寸不同的动态碰撞体 | Dynamic BVH |

没有一种空间加速结构在所有场景下都具有绝对优势。

需要结合查询频率、物体尺寸分布、运动速度和更新成本选择。

---

# 十五、BVH 时间复杂度与性能优化

## 1. 时间复杂度

| 操作 | 常见情况 | 最坏情况 |
|---|---|---|
| 遍历全部物体 | \(O(N)\) | \(O(N)\) |
| 平衡中位数构建 | 平均 \(O(N\log N)\) | 取决于选择算法 |
| 局部范围查询 | 理想情况下接近 \(O(\log N+K)\) | \(O(N)\) |
| 最近射线命中 | 良好分布下可接近 \(O(\log N)\) | \(O(N)\) |
| 单个叶子 Refit | \(O(\log N)\) | \(O(N)\) |
| 动态插入 | 常见 \(O(\log N)\) | \(O(N)\) |
| 全树 Refit | \(O(N)\) | \(O(N)\) |
| 所有碰撞对生成 | 取决于空间分布及输出数量 | \(O(N^2)\) |
| 内存消耗 | \(O(N)\) | \(O(N)\) |

其中 \(K\) 表示查询返回的候选对象数量。

### BVH 查询一定是 O(log N) 吗？

**不一定。**

这是非常容易回答错误的一道面试题。

假设有 10,000 个物体，并且每个物体的包围盒都与查询区域重叠。

此时 BVH 无法有效剪枝，仍然需要访问所有叶子节点。

即使树的高度只有 14 层，也可能访问接近 20,000 个节点。

树高决定了一条根到叶子路径的长度，查询过程中却可能同时访问大量不同路径。

---

## 2. 商业项目中常见的 BVH 性能优化

### 优化一：静态与动态物体分离

将静态建筑、地形与动态角色分开管理。

```mermaid
flowchart TD
    A["场景空间查询"]

    A --> B["静态 BVH"]
    A --> C["动态 BVH"]

    B --> D["地形"]
    B --> E["建筑"]
    B --> F["岩石"]

    C --> G["角色"]
    C --> H["怪物"]
    C --> I["可移动道具"]
```

静态结构可以投入更多构建成本，尽量提高查询效率。

动态结构则重点控制每帧的更新成本。

### 优化二：使用连续内存

```cpp
TArray<FBVHNode> Nodes;

// 每个叶子一个物体的二叉树
if (ObjectCount > 0)
{
    Nodes.Reserve(ObjectCount * 2 - 1);
}
```

提高缓存命中率，减少动态分配。

### 优化三：使用 SIMD

一次并行检测多个包围盒。

因此实际应用中还存在：

- BVH2，二叉 BVH。
- BVH4，四叉 BVH。
- BVH8，八叉 BVH。

宽 BVH 可以减少树的深度，并提高向量化检测的机会，但也会增加单节点的测试数量。

### 优化四：使用碰撞过滤

例如玩家攻击只检测怪物，忽略其他类型的对象。

可以在节点上保存子树内对象类型的合并掩码。

```cpp
// 当前子树不包含任何需要检测的物体类型
if ((Node.CategoryMask & QueryMask) == 0)
{
    // 整棵子树直接剪枝
    return;
}
```

这样甚至可以提前跳过部分空间相交测试。

### 优化五：根据树质量决定是否重建

监控以下指标。

| 指标 | 作用 |
|---|---|
| Tree Height | 判断树是否过深 |
| Surface Area Ratio | 判断包围盒总体质量 |
| Node Visits | 每次查询访问的节点数量 |
| Leaf Visits | 每次查询访问的叶子数量 |
| Candidate Count | 候选对象数量 |
| Reinsert Count | 每帧重新插入次数 |
| Query Time | 查询耗时 |
| Build Time | 构建和更新耗时 |

例如树高并没有明显变化，但是平均查询访问节点数量从 30 增加到了 300，就应该检查包围盒重叠和空间分组退化问题。

---

# 十六、BVH 高频面试题及答案

## 1. 什么是 BVH？★★★★★

BVH 是包围体层次结构，通过将空间上相近的物体组织成树形结构，每个父节点的包围体包含所有子节点。

在查询过程中，如果检测对象与当前节点的包围体不相交，就可以直接跳过整个子树，从而减少不必要的几何检测。

常用于物理碰撞检测、射线查询和光线追踪。

---

## 2. BVH 和 AABB 有什么区别？★★★★★

AABB 是一种几何包围体。

BVH 是一种组织和管理包围体的层次数据结构。

BVH 可以使用 AABB、OBB、Sphere 等不同的包围体。

使用 AABB 作为节点包围体的 BVH，通常称为 AABB Tree。

---

## 3. BVH 和 Dynamic AABB Tree 有什么区别？★★★★★

BVH 是一类数据结构的统称。

Dynamic AABB Tree 是其中一种面向动态场景的具体实现，节点使用 AABB，并支持：

- 动态插入。
- 动态删除。
- 包围盒更新。
- 局部树平衡。
- 膨胀包围盒优化。

---

## 4. BVH 为什么能够提高碰撞检测效率？★★★★★

因为父节点包围盒包含其所有子节点。

当查询体和父节点不相交时，就可以确定它不可能与该节点下的任何物体相交。

因此一次简单的包围盒检测可以排除大量复杂几何体的检测。

---

## 5. BVH 如何构建？★★★★★

常见方式是自顶向下递归构建。

1. 计算所有物体的包围盒。
2. 选择划分轴。
3. 使用中位数或者 SAH 确定划分位置。
4. 将物体分为左右两组。
5. 递归构建左右子树。
6. 满足终止条件后生成叶子节点。
7. 合并子节点包围盒。

---

## 6. 什么是 SAH？为什么要使用 SAH？★★★★★

SAH 是表面积启发式算法。

它通过父子包围盒的表面积比例估算射线进入子节点的概率，再结合子节点内部的图元数量，估算不同划分方案的查询成本。

选择预计成本较低的划分方案，可以减少无效遍历和图元检测。

---

## 7. BVH 是平衡二叉树吗？★★★★★

BVH 可以采用二叉树结构，但不要求满足严格的高度平衡。

BVH 更关注包围盒的空间分布、重叠程度以及预计查询成本。

某些情况下，一棵高度稍微不平衡的 BVH，反而拥有更好的查询效率。

---

## 8. 动态物体移动以后，BVH 如何更新？★★★★★

主要有四种处理方式。

- 小范围移动可以使用 Fat AABB，减少树结构调整。
- 普通位置变化可以使用 Refit，向上更新祖先包围盒。
- 大范围移动可以使用 Reinsert，重新寻找合适的空间分组。
- 树质量退化严重时，执行局部或者整体 Rebuild。

---

## 9. BVH 为什么使用 AABB，而不使用更加贴合的 OBB？★★★★★

主要考虑整体性能。

虽然 OBB 对旋转物体可能更加贴合，但是 AABB 在以下环节成本较低：

- 包围盒合并。
- 包围盒相交判断。
- 射线相交判断。
- 动态更新。
- SIMD 优化。

BVH 每次查询可能需要检测大量节点，因此单次节点检测的成本非常重要。

---

## 10. BVH 能否解决高速子弹穿透问题？★★★★★

不能单独解决。

BVH 负责加速空间查询。如果只检测子弹在当前帧的位置，即使使用 BVH，也可能因为离散采样而发生穿透。

需要配合：

- Raycast，射线检测。
- Sweep，形状扫掠。
- CCD，连续碰撞检测。
- Substep，物理子步。

---

## 11. BVH 和八叉树最大的区别是什么？★★★★★

BVH 根据物体集合进行划分，节点的包围盒通常根据物体实际分布生成，兄弟节点可以相互重叠。

标准八叉树根据空间进行划分，将三维空间递归划分成八个子空间。

BVH 对尺寸差异明显、空间分布不均匀的几何对象通常有较好的适应能力。

---

## 12. BVH 查询复杂度为什么可能退化到 O(N)？★★★★★

主要原因包括：

- 包围盒大量重叠。
- 查询范围过大。
- 树结构严重不平衡。
- 动态物体移动导致树质量退化。
- Fat AABB 膨胀范围过大。

这些情况都会降低剪枝效率，导致查询访问大量节点。

---

## 13. 光线追踪中的 TLAS 和 BLAS 有什么区别？★★★★

BLAS 管理几何体内部的三角形等图元。

TLAS 管理场景中的几何实例及其变换。

多个实例可以共享同一份 BLAS，从而减少重复数据。当物体只发生刚体变换时，通常可以复用 BLAS，只更新对应的实例信息和顶层结构。

---

## 14. 如何优化上万只怪物的 BVH 查询？★★★★★

可以从以下几个方面回答：

1. 根据怪物尺寸和分布决定使用动态 BVH 或空间哈希。
2. 将静态场景与动态怪物分离管理。
3. 使用 Fat AABB 降低小范围移动的更新成本。
4. 使用碰撞层和类型掩码提前过滤。
5. 使用连续内存和节点池。
6. 对查询结果进行距离、阵营和状态过滤。
7. 并行处理相互独立的查询任务。
8. 监控树的退化情况，必要时局部重建。
9. 降低远距离非关键怪物的感知查询频率。

对于上万只尺寸接近、频繁移动的怪物，均匀网格或空间哈希也可能比动态 BVH 更合适，需要通过实测决定。

---

# 十七、最后总结

建议按照下面的知识结构掌握 BVH。

```mermaid
flowchart TD
    A["BVH 包围体层次结构"]

    A --> B["基础几何"]
    A --> C["构建算法"]
    A --> D["查询算法"]
    A --> E["动态维护"]
    A --> F["引擎应用"]

    B --> B1["AABB 相交与合并"]
    B --> B2["射线与 AABB 求交"]

    C --> C1["中位数划分"]
    C --> C2["SAH 表面积启发式"]
    C --> C3["LBVH"]

    D --> D1["Overlap 重叠查询"]
    D --> D2["Raycast 射线查询"]
    D --> D3["Sweep 扫掠查询"]

    E --> E1["Refit 更新"]
    E --> E2["Reinsert 重新插入"]
    E --> E3["Fat AABB"]
    E --> E4["Rotation 与 Rebuild"]

    F --> F1["Chaos 物理系统"]
    F --> F2["武器攻击检测"]
    F --> F3["TLAS 与 BLAS"]
```

对于你准备的 **UE5 动作游戏客户端开发岗位**，建议优先掌握以下八个知识点。

| 优先级 | 核心知识点 |
|---|---|
| ★★★★★ | AABB 相交检测与合并 |
| ★★★★★ | BVH 的构建、遍历与剪枝 |
| ★★★★★ | Dynamic AABB Tree 动态更新 |
| ★★★★★ | Fat AABB 膨胀包围盒 |
| ★★★★★ | SAH 表面积启发式 |
| ★★★★★ | Broad Phase 与 Narrow Phase |
| ★★★★★ | 射线、武器扫掠与 BVH 的结合 |
| ★★★★ | 光线追踪 TLAS 与 BLAS |

**一句话记住 BVH 的本质：使用低成本的层次包围体检测，尽可能提前排除大量不可能相交的物体，减少昂贵的精确几何计算。**
