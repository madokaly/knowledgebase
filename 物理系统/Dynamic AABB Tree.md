# Dynamic AABB Tree（动态轴对齐包围盒树）详解

Dynamic AABB Tree 是游戏物理引擎中非常重要的一种**动态空间加速结构**，主要应用于 Broad Phase（碰撞粗检测阶段），也可以用来加速射线检测、范围查询、形状扫掠等操作。

它本质上是 **BVH（Bounding Volume Hierarchy，层次包围体）的一种动态实现**，使用 AABB 作为包围体，并且支持运行时快速插入、删除和更新物体。

结合 UE5 动作游戏客户端开发，重点需要掌握以下内容。

| 核心知识点 | 主要作用 | 面试重要性 |
|---|---|---|
| AABB 相交检测 | 快速排除不可能碰撞的物体 | ★★★★★ |
| 树的层次结构 | 一次排除大量物体 | ★★★★★ |
| Query 查询与剪枝 | 提高碰撞查询效率 | ★★★★★ |
| Fat AABB（膨胀包围盒） | 减少物体移动导致的树更新 | ★★★★★ |
| 插入与删除 | 动态维护空间结构 | ★★★★★ |
| SAH（表面积启发式） | 选择合适的插入位置 | ★★★★ |
| Tree Rotation（树旋转） | 避免树退化，优化空间分组 | ★★★★ |
| 碰撞对管理 | 避免重复检测和漏检 | ★★★★★ |
| Raycast / Sweep | 射线与武器攻击检测 | ★★★★★ |

下面以三维游戏为背景讲解，部分示意图使用二维或者单轴投影来降低理解难度。

---

# 一、为什么需要 Dynamic AABB Tree？

假设一个开放世界动作游戏的场景中有以下物体。

- 1 个玩家
- 1,000 个怪物
- 5,000 个场景障碍物
- 2,000 个可破坏物体
- 1,999 个其他碰撞体

总计 10,000 个碰撞体。

## 1.1 暴力碰撞检测

最简单的实现就是两两遍历。

```cpp
for (int i = 0; i < ObjectCount; ++i)
{
    for (int j = i + 1; j < ObjectCount; ++j)
    {
        // 检测两个物体是否发生碰撞
        CheckCollision(Objects[i], Objects[j]);
    }
}
```

需要检测的次数为：

\[
C_n^2=\frac{n(n-1)}{2}
\]

当物体数量达到 10,000 时：

\[
\frac{10000\times9999}{2}
=49,995,000
\]

假设每秒执行 60 次物理模拟，每秒接近 **30 亿次碰撞检测**。

这还是没有考虑复杂碰撞体的情况下。

时间复杂度为：

\[
O(N^2)
\]

显然，大部分碰撞检测都是没有意义的。

例如玩家在地图东边攻击怪物，完全没有必要检测地图西边的一棵树。

## 1.2 引入 Broad Phase 和 Narrow Phase

现代物理引擎通常将碰撞检测分为两个主要阶段。

```mermaid
flowchart TD
    A["场景中的全部碰撞体"] --> B["Broad Phase<br/>粗检测"]
    B --> C["筛选可能碰撞的物体对"]
    C --> D["Narrow Phase<br/>精检测"]
    D --> E["确认实际接触情况"]
    E --> F["接触点、法线、穿透深度"]
    F --> G["物理求解或游戏逻辑"]
```

| 阶段 | 中文名称 | 常用算法 | 主要目标 |
|---|---|---|---|
| Broad Phase | 粗检测 | Dynamic AABB Tree、SAP、空间哈希 | 快速排除 |
| Narrow Phase | 精检测 | GJK、SAT、解析几何检测 | 精确判断相交 |
| 接触信息计算 | 接触生成 | EPA、裁剪算法等 | 计算接触信息 |
| Solver | 物理解算 | 约束求解、冲量求解 | 处理物理响应 |

Dynamic AABB Tree 主要负责第一阶段。

**它允许产生误判候选，但在包围盒正确维护、查询条件正确的前提下，不能漏掉真正可能碰撞的物体。**

---

# 二、什么是 AABB？

AABB 全称为 Axis-Aligned Bounding Box，中文叫做**轴对齐包围盒**。

它的所有边都平行于当前坐标系的坐标轴。

在三维世界中，一个 AABB 只需要两个三维向量就可以表示。

```cpp
struct FAABB
{
    FVector Min;  // 最小坐标点
    FVector Max;  // 最大坐标点
};
```

例如：

```cpp
Min = FVector(0, 0, 0);
Max = FVector(100, 80, 200);
```

表示一个长 100、宽 80、高 200 的长方体。

UE 中可以使用 `FBox` 表示这种包围盒。

## 2.1 AABB 为什么适合粗检测？

| 包围体 | 中文名称 | 检测成本 | 包裹紧密程度 |
|---|---|---|---|
| Sphere | 包围球 | 很低 | 取决于物体形状 |
| AABB | 轴对齐包围盒 | 很低 | 较好 |
| OBB | 有向包围盒 | 较高 | 通常更紧密 |
| Convex Hull | 凸包 | 高 | 通常很紧密 |
| Triangle Mesh | 三角网格 | 很高 | 取决于网格精度 |

AABB 的优点主要有：

- 相交检测简单。
- 合并两个包围盒非常简单。
- 容易计算表面积。
- 容易进行 SIMD 向量化优化。
- 容易构建层次包围结构。

缺点是物体旋转后，世界空间 AABB 可能发生明显变化，产生较多空白区域。

例如一把细长的剑旋转 45° 后，轴对齐包围盒可能包含大量剑身以外的空间。

## 2.2 两个 AABB 如何判断相交？

假设存在包围盒 A 和 B。

只要它们在 X、Y、Z 三个坐标轴上的投影全部存在重叠，就说明两个 AABB 相交。

```cpp
bool Intersects(const FAABB& A, const FAABB& B)
{
    // X 轴完全分离
    if (A.Max.X < B.Min.X || A.Min.X > B.Max.X)
        return false;

    // Y 轴完全分离
    if (A.Max.Y < B.Min.Y || A.Min.Y > B.Max.Y)
        return false;

    // Z 轴完全分离
    if (A.Max.Z < B.Min.Z || A.Min.Z > B.Max.Z)
        return false;

    // 三个轴都没有分离
    return true;
}
```

这里将边界接触也视为相交。

时间复杂度为：

\[
O(1)
\]

不需要开方，也不需要复杂的几何运算。

## 2.3 如何合并两个 AABB？

这是 Dynamic AABB Tree 最核心的基础操作之一。

假设两个包围盒分别为：

```cpp
A.Min = (0, 0, 0);
A.Max = (2, 2, 2);

B.Min = (5, 1, 0);
B.Max = (8, 4, 3);
```

合并后的包围盒为：

```cpp
C.Min = (0, 0, 0);
C.Max = (8, 4, 3);
```

计算公式：

\[
C_{min}=\min(A_{min},B_{min})
\]

\[
C_{max}=\max(A_{max},B_{max})
\]

其中 Min 和 Max 分别对每个坐标分量进行计算。

```cpp
FAABB Merge(const FAABB& A, const FAABB& B)
{
    FAABB Result;

    // 分别计算 XYZ 的最小值
    Result.Min = A.Min.ComponentMin(B.Min);

    // 分别计算 XYZ 的最大值
    Result.Max = A.Max.ComponentMax(B.Max);

    return Result;
}
```

合并出来的结果是能够同时包裹 A 和 B 的最小轴对齐包围盒。

**整棵 Dynamic AABB Tree 就是通过不断合并 AABB 构建出来的。**

---

# 三、Dynamic AABB Tree 的数据结构

## 3.1 树的基本结构

假设场景中有 8 个物体，分别为 A、B、C、D、E、F、G、H。

将空间位置相近的物体进行分组。

```mermaid
flowchart TD
    R["Root<br/>ABCDEFGH"] --> N1["ABCD"]
    R --> N2["EFGH"]

    N1 --> N3["AB"]
    N1 --> N4["CD"]

    N2 --> N5["EF"]
    N2 --> N6["GH"]

    N3 --> A["A"]
    N3 --> B["B"]
    N4 --> C["C"]
    N4 --> D["D"]

    N5 --> E["E"]
    N5 --> F["F"]
    N6 --> G["G"]
    N6 --> H["H"]

    style R fill:#7456ae,color:#fff
    style N1 fill:#387cb4,color:#fff
    style N2 fill:#387cb4,color:#fff
    style A fill:#23866b,color:#fff
    style B fill:#23866b,color:#fff
    style C fill:#23866b,color:#fff
    style D fill:#23866b,color:#fff
    style E fill:#23866b,color:#fff
    style F fill:#23866b,color:#fff
    style G fill:#23866b,color:#fff
    style H fill:#23866b,color:#fff
```

整棵树由三种角色组成。

### ① Root Node（根节点）

包裹整棵树管理的所有碰撞体。

```cpp
Root.Bounds = Merge(ABCD.Bounds, EFGH.Bounds);
```

### ② Internal Node（内部节点）

负责包裹其子节点。

```cpp
AB.Bounds = Merge(A.Bounds, B.Bounds);

CD.Bounds = Merge(C.Bounds, D.Bounds);

ABCD.Bounds = Merge(AB.Bounds, CD.Bounds);
```

内部节点通常只负责管理空间范围。

### ③ Leaf Node（叶子节点）

保存具体物体对应的碰撞代理。

```cpp
A.Bounds = MonsterA.Bounds;
B.Bounds = MonsterB.Bounds;
```

在经典的二叉 Dynamic AABB Tree 实现中，一个叶子节点对应一个碰撞代理，一个内部节点拥有两个子节点。Box2D 的动态树就是这种典型结构。[GitHub](https://github.com/erincatto/box2d/blob/main/docs/collision.md?utm_source=chatgpt.com)

注意，一个碰撞代理不一定对应一个 Actor。

例如一个 Boss 可能拥有多个独立碰撞代理。

- 头部碰撞体
- 身体碰撞体
- 左手碰撞体
- 右手碰撞体
- 武器碰撞体

具体代理粒度由物理引擎和游戏系统决定。

---

## 3.2 节点的 C++ 数据结构

下面使用 UE 风格的 C++ 编写一个教学版数据结构。

```cpp
struct FTreeNode
{
    // 当前节点的包围盒
    FBox Bounds = FBox(ForceInit);

    // 父节点索引
    int32 Parent = INDEX_NONE;

    // 左子节点索引
    int32 Left = INDEX_NONE;

    // 右子节点索引
    int32 Right = INDEX_NONE;

    // 当前节点的高度
    // 叶子节点高度为 0
    int32 Height = 0;

    // 关联的碰撞代理ID
    // 内部节点不关联具体物体
    int32 ProxyID = INDEX_NONE;

    // 碰撞分类掩码
    uint32 CategoryBits = 0;

    // 判断是否为叶子节点
    bool IsLeaf() const
    {
        return Left == INDEX_NONE;
    }
};
```

树本身可以这样管理：

```cpp
class FDynamicAABBTree
{
private:

    // 所有节点存储在连续数组中
    TArray<FTreeNode> Nodes;

    // 根节点索引
    int32 Root = INDEX_NONE;

    // 空闲节点，用于节点复用
    TArray<int32> FreeNodes;

public:

    // 插入叶子
    void InsertLeaf(int32 LeafIndex);

    // 移除叶子
    void RemoveLeaf(int32 LeafIndex);

    // 更新物体包围盒
    bool UpdateProxy(int32 LeafIndex, const FBox& Bounds);

    // 范围查询
    void Query(const FBox& Bounds, TArray<int32>& Results);
};
```

### 为什么很多物理引擎使用数组索引，而不是直接使用指针？

```cpp
// 指针方式
FTreeNode* Left;
FTreeNode* Right;
```

```cpp
// 索引方式
int32 Left;
int32 Right;
```

使用索引有以下优势。

- 减少单独申请小块内存的次数。
- 方便使用对象池。
- 降低内存碎片。
- 连续存储有利于缓存访问。
- 数组扩容后，节点索引仍然有效。
- 在 64 位平台上，32 位索引通常比指针更节省空间。

不过，如果节点被回收并重新使用，还需要考虑旧索引失效问题。商业项目中可以通过 Generation（代数编号）验证句柄是否有效。

## 3.3 一棵树需要多少个节点？

经典的满二叉结构中，假设每个内部节点都有两个子节点。

当叶子数量为 \(N\) 时：

\[
内部节点数量=N-1
\]

\[
总节点数量=2N-1
\]

| 碰撞代理数量 | 内部节点数量 | 总节点数量 |
|---:|---:|---:|
| 8 | 7 | 15 |
| 100 | 99 | 199 |
| 1,000 | 999 | 1,999 |
| 10,000 | 9,999 | 19,999 |

空间复杂度为：

\[
O(N)
\]

---

# 四、核心原理一：Query 查询与剪枝

这是 Dynamic AABB Tree 能够提高碰撞检测效率的根本原因。

## 4.1 交互演示

下面将三维空间简化为 X 轴投影，假设所有物体在另外两个轴上都存在重叠。

拖动查询框 Q，观察哪些节点会被访问。再切换「相邻分组」和「交错分组」，比较两棵高度相同的树的查询效率。







可以看到，树的高度相同，空间分组方式不同，查询效率也可能相差很大。

## 4.2 查询过程详解

假设玩家释放一个范围技能，攻击范围只与物体 D 相交。

### 第一步：检测根节点

```cpp
Intersects(QueryBox, Root.Bounds);
```

如果相交，继续检测左右子树。

如果不相交，整棵树都不需要继续检测。

### 第二步：检测左右子树

```cpp
Intersects(QueryBox, ABCD.Bounds);  // true
Intersects(QueryBox, EFGH.Bounds);  // false
```

因为查询框与 EFGH 不相交，所以直接跳过 E、F、G、H 及其中间节点。

### 第三步：继续向下检测

```cpp
Intersects(QueryBox, AB.Bounds);  // false
Intersects(QueryBox, CD.Bounds);  // true
```

继续排除 A、B。

### 第四步：检测叶子节点

```cpp
Intersects(QueryBox, C.Bounds);  // false
Intersects(QueryBox, D.Bounds);  // true
```

最终得到候选物体 D。

## 4.3 为什么可以直接排除整棵子树？

因为 Dynamic AABB Tree 必须始终满足一个重要条件：

\[
Bounds_{Child}\subseteq Bounds_{Parent}
\]

也就是父节点必须完整包含子节点。

如果：

\[
Q\cap Parent=\varnothing
\]

一定可以推出：

\[
Q\cap Child=\varnothing
\]

因此一次父节点检测就可能排除成百上千个物体。

这种操作称为 **Pruning（剪枝）**。

反过来，查询框与父节点相交，并不能保证与任何子节点相交，因为父节点内部可能存在空白区域。

---

## 4.4 Query 的 C++ 实现

实际开发中经常使用显式栈进行 DFS（深度优先搜索）。

```cpp
void FDynamicAABBTree::Query(
    const FBox& QueryBox,
    TArray<int32>& Results)
{
    Results.Reset();

    // 空树直接返回
    if (Root == INDEX_NONE)
    {
        return;
    }

    // 使用栈进行深度优先遍历
    // 少量元素优先使用栈内内存
    TArray<int32, TInlineAllocator<64>> Stack;

    // 根节点入栈
    Stack.Add(Root);

    while (!Stack.IsEmpty())
    {
        // 取出栈顶节点
        const int32 NodeIndex = Stack.Pop();

        const FTreeNode& Node = Nodes[NodeIndex];

        // 关键优化：剪枝
        if (!Node.Bounds.Intersect(QueryBox))
        {
            // 当前节点不相交
            // 整棵子树都不需要检测
            continue;
        }

        if (Node.IsLeaf())
        {
            // 找到一个候选碰撞物体
            Results.Add(Node.ProxyID);
        }
        else
        {
            // 内部节点相交
            // 继续检测两个子节点
            Stack.Add(Node.Left);
            Stack.Add(Node.Right);
        }
    }
}
```

这里使用 `TInlineAllocator<64>`，可以减少常见查询过程中的堆内存申请。

如果树很深，数组仍然可以扩容。

## 4.5 查询时间复杂度

假设：

- \(N\) 为总物体数量。
- \(K\) 为返回的候选物体数量。

对于结构良好、空间重叠较少的树，局部查询通常可以接近：

\[
O(\log N+K)
\]

最坏情况下：

\[
O(N)
\]

例如：

- 所有物体都堆积在同一个位置。
- 查询范围覆盖整个地图。
- 大量内部节点的包围盒互相重叠。
- 树退化成链表。

**面试中不要简单回答 Dynamic AABB Tree 的查询复杂度一定是 \(O(\log N)\)。**

更准确地说，查询成本取决于实际访问的节点数量。

---

# 五、核心原理二：如何插入一个新物体？

假设当前已经有 A、B、C、D 四个物体。

```mermaid
flowchart TD
    R["Root"] --> AB["AB"]
    R --> CD["CD"]
    AB --> A["A"]
    AB --> B["B"]
    CD --> C["C"]
    CD --> D["D"]
```

现在场景中生成一个新的怪物 E，并且 E 的位置离 D 很近。

应该把 E 插入到哪个位置？

## 5.1 插入的基本过程

Dynamic AABB Tree 的插入一般分为三个步骤。

1. 寻找合适的兄弟节点（Sibling）。
2. 创建新的父节点，将新叶子和兄弟节点放在一起。
3. 从新父节点向根节点更新包围盒，并根据需要进行平衡调整。

假设选择 D 作为 E 的兄弟节点。

插入之后：

```mermaid
flowchart TD
    R["Root"] --> AB["AB"]
    R --> CD["CDE"]
    AB --> A["A"]
    AB --> B["B"]
    CD --> C["C"]
    CD --> DE["新父节点 DE"]
    DE --> D["D"]
    DE --> E["新物体 E"]

    style DE fill:#387cb4,color:#fff
    style E fill:#23866b,color:#fff
    style CD fill:#c88828,color:#fff
    style R fill:#c88828,color:#fff
```

此时需要重新计算：

```cpp
DE.Bounds = Merge(D.Bounds, E.Bounds);

CDE.Bounds = Merge(C.Bounds, DE.Bounds);

Root.Bounds = Merge(AB.Bounds, CDE.Bounds);
```

A、B 对应的整棵子树不需要修改。

这就是增量更新的优势。

---

# 六、核心原理三：SAH 表面积启发式

这是 Dynamic AABB Tree 中比较重要的进阶原理，也是中高级面试容易深入追问的内容。

## 6.1 为什么不能直接选择距离最近的物体？

最容易想到的方案是：

```cpp
Distance = FVector::Distance(
    NewObject.Center,
    ExistingObject.Center
);
```

选择中心点距离最近的物体作为兄弟节点。

但是中心点距离没有充分考虑：

- 物体自身大小。
- 物体的长宽比例。
- 新父节点增加的空间范围。
- 上层祖先节点增加的空间范围。
- 子树之间的空间重叠。

因此通常需要更合理的代价函数。

SAH 全称为 Surface Area Heuristic，即**表面积启发式算法**。

它通过估算插入后包围盒表面积的变化，寻找查询成本相对较低的树结构。

## 6.2 如何计算 AABB 的表面积？

假设一个包围盒的长宽高分别为：

\[
x,y,z
\]

表面积为：

\[
S=2(xy+xz+yz)
\]

代码实现：

```cpp
double GetSurfaceArea(const FBox& Box)
{
    // 计算包围盒长宽高
    const FVector Size = Box.Max - Box.Min;

    return 2.0 * (
        Size.X * Size.Y +
        Size.X * Size.Z +
        Size.Y * Size.Z
    );
}
```

在二维动态树中，类似的启发式通常使用矩形周长。

\[
P=2(w+h)
\]

## 6.3 为什么要使用表面积，而不是体积？

对于一定分布假设下的随机射线，包围盒被射线击中的概率与其表面积有关。

表面积越大，射线进入该包围盒并继续遍历子树的概率通常越高。

另外，某些物体非常扁平。

例如地板的尺寸为：

```cpp
(1000, 1000, 0)
```

体积为：

\[
V=0
\]

但它覆盖了非常大的空间范围。

表面积仍然为：

\[
S=2,000,000
\]

因此表面积可以为这类包围盒提供更有用的评价。

当然，SAH 仍然是一种启发式算法，对于特定方向的射线、大范围技能查询等负载，表面积最小的树不一定是实际性能最好的树。

## 6.4 插入代价如何计算？

假设需要插入新物体 E。

可以选择节点 A 或节点 B 作为兄弟节点。

### 方案一：插入 A

假设 A 和 E 合并后的尺寸为：

```cpp
(4, 2, 2)
```

表面积为：

\[
S=2(4\times2+4\times2+2\times2)=40
\]

### 方案二：插入 B

假设 B 和 E 合并后的尺寸为：

```cpp
(12, 2, 2)
```

表面积为：

\[
S=2(12\times2+12\times2+2\times2)=104
\]

在两个方案对祖先节点影响相同的情况下，应该选择 A。

因为产生的新父包围盒更小。

## 6.5 还需要考虑祖先节点的代价

只计算新父节点表面积仍然不够。

假设两个方案的代价为：

| 插入位置 | 新父节点表面积 | 祖先表面积增加量 | 总代价 |
|---|---:|---:|---:|
| A | 40 | 100 | 140 |
| B | 60 | 10 | 70 |

虽然 A 对应的新父节点更小，但是会导致整条祖先路径的包围盒显著扩大。

因此 B 才是更合适的选择。

一种经典的插入代价模型为：

\[
Cost=S(B\cup E)+
\sum_{i\in Ancestors(B)}
[S(i\cup E)-S(i)]
\]

其中：

- \(B\) 为候选兄弟节点。
- \(E\) 为新插入的包围盒。
- \(S\) 为表面积。
- 第一项为 Direct Cost（直接代价）。
- 第二项为 Inherited Cost（继承代价）。

Erin Catto 在 GDC 2019 的 Dynamic BVH 分享中详细介绍了这种代价模型，以及如何通过分支限界减少搜索开销。[box2d.org](https://box2d.org/files/ErinCatto_DynamicBVH_GDC2019.pdf?utm_source=chatgpt.com)

## 6.6 选择兄弟节点的简化代码

下面是一种便于理解的贪心实现。

```cpp
int32 FindSibling(const FBox& NewBox)
{
    int32 Index = Root;

    while (!Nodes[Index].IsLeaf())
    {
        const int32 Left = Nodes[Index].Left;
        const int32 Right = Nodes[Index].Right;

        const FBox& LeftBox = Nodes[Left].Bounds;
        const FBox& RightBox = Nodes[Right].Bounds;

        // 与左子树合并后，表面积增加多少
        double LeftCost =
            GetSurfaceArea(LeftBox + NewBox)
            - GetSurfaceArea(LeftBox);

        // 与右子树合并后，表面积增加多少
        double RightCost =
            GetSurfaceArea(RightBox + NewBox)
            - GetSurfaceArea(RightBox);

        // 选择增加量较小的子树
        if (LeftCost < RightCost)
        {
            Index = Left;
        }
        else
        {
            Index = Right;
        }
    }

    return Index;
}
```

这段代码只演示局部表面积增量的思路。

完整实现还可以加入：

- 祖先节点的继承代价。
- 当前节点直接成为兄弟节点的代价。
- 子树搜索的最低可能代价。
- 提前结束搜索。
- Branch and Bound（分支限界）。

**兄弟节点也可以是一个内部节点，不一定必须是叶子节点。**

Box2D 也介绍了能够在任意层级停止的单路径贪心插入策略。[box2d.org](https://box2d.org/posts/2025/03/dynamic-tree-improvements/?utm_source=chatgpt.com)

---

# 七、核心原理四：物体移动后如何更新？

这是 Dynamic AABB Tree 最重要的知识点之一。

假设现在存在 1,000 个正在移动的怪物。

每一帧它们的世界坐标都会变化，相应的 AABB 也会变化。

难道需要每一帧重新构建整棵树吗？

通常不需要。

常见方案有三种。

| 更新方案 | 原理 | 特点 |
|---|---|---|
| Refit | 保持树结构，更新包围盒 | 更新简单，长期可能降低树质量 |
| Remove + Reinsert | 移除后重新寻找插入位置 | 可以改善空间分组，更新成本较高 |
| Fat AABB | 预留一定移动空间 | 减少频繁更新 |

---

## 7.1 方案一：Refit（重新拟合）

假设 D 移动了一小段距离。

```mermaid
flowchart TD
    R["Root<br/>重新计算"] --> AB["AB<br/>保持不变"]
    R --> CD["CD<br/>重新计算"]
    AB --> A["A"]
    AB --> B["B"]
    CD --> C["C"]
    CD --> D["D<br/>发生移动"]

    style R fill:#c88828,color:#fff
    style CD fill:#c88828,color:#fff
    style D fill:#b84e46,color:#fff
```

只需要修改 D，然后逐层向上更新祖先节点。

```cpp
void Refit(int32 Index)
{
    while (Index != INDEX_NONE)
    {
        FTreeNode& Node = Nodes[Index];

        if (!Node.IsLeaf())
        {
            const FTreeNode& Left = Nodes[Node.Left];
            const FTreeNode& Right = Nodes[Node.Right];

            // 合并左右子节点的包围盒
            Node.Bounds = Left.Bounds + Right.Bounds;

            // 更新当前节点高度
            Node.Height = 1 + FMath::Max(
                Left.Height,
                Right.Height
            );

            // 合并碰撞分类
            Node.CategoryBits =
                Left.CategoryBits | Right.CategoryBits;
        }

        // 继续向父节点更新
        Index = Node.Parent;
    }
}
```

如果树高为 \(H\)，复杂度为：

\[
O(H)
\]

对于高度合理的树，通常接近：

\[
O(\log N)
\]

### Refit 的问题

假设 D 原本在地图东边，C 也在地图东边，所以它们被分到了一组。

此时 D 突然传送到了地图西边。

如果仅仅更新 CD 的包围盒，那么 CD 可能需要横跨整张地图。

这样任何位于地图中间的查询，都可能进入 CD 子树。

随着时间推移，树的空间结构会越来越差。

因此需要适时重新插入或者重建子树。

---

# 八、核心原理五：Fat AABB（膨胀包围盒）★★★★★

这是 Dynamic AABB Tree 最经典的优化技巧之一。

## 8.1 基本思想

物体实际的包围盒称为：

**Tight AABB（紧包围盒）**

在实际包围盒的基础上向外扩张一定距离，得到：

**Fat AABB（膨胀包围盒）**

例如一个角色当前的真实包围盒为：

```cpp
Min = (100, 100, 0);
Max = (200, 200, 200);
```

假设向外扩张 20 cm。

```cpp
FatMin = (80, 80, -20);
FatMax = (220, 220, 220);
```

代码非常简单。

```cpp
FBox FatBox = TightBox.ExpandBy(20.0);
```

然后将 Fat AABB 存储在树的叶子节点中。

只要真实包围盒仍然被原来的 Fat AABB 完整包含，就可以暂时不更新树。

这种方式利用了游戏物体运动的 Temporal Coherence（时间连续性）。Box2D 也使用类似的包围盒余量来减少小幅移动造成的树调整。[box2d.org](https://box2d.org/documentation/group__constants.html?utm_source=chatgpt.com)

## 8.2 实际移动过程

为了方便理解，只考虑 X 轴。

初始状态：

- Tight AABB 为 `[100, 200]`
- Fat AABB 为 `[80, 220]`

| 帧数 | 角色累计位移 | 当前真实 AABB | 是否超出原 Fat AABB | 是否需要更新树 |
|---|---:|---|---|---|
| 第 0 帧 | 0 cm | [100, 200] | 否 | 初始化 |
| 第 1 帧 | 5 cm | [105, 205] | 否 | 不需要 |
| 第 2 帧 | 10 cm | [110, 210] | 否 | 不需要 |
| 第 3 帧 | 15 cm | [115, 215] | 否 | 不需要 |
| 第 4 帧 | 20 cm | [120, 220] | 否 | 不需要 |
| 第 5 帧 | 25 cm | [125, 225] | 是 | 需要 |

第 5 帧时，真实包围盒的最大值为 225，已经超过旧包围盒的最大值 220。

于是重新计算 Fat AABB。

```cpp
NewFatMin = 125 - 20; // 105
NewFatMax = 225 + 20; // 245
```

新的 Fat AABB 为 `[105, 245]`。

在这个例子中，连续移动 5 帧，只触发了一次树更新。

## 8.3 如何判断有效包含？

```cpp
bool Contains(
    const FBox& Outer,
    const FBox& Inner)
{
    return
        Outer.Min.X <= Inner.Min.X &&
        Outer.Min.Y <= Inner.Min.Y &&
        Outer.Min.Z <= Inner.Min.Z &&

        Outer.Max.X >= Inner.Max.X &&
        Outer.Max.Y >= Inner.Max.Y &&
        Outer.Max.Z >= Inner.Max.Z;
}
```

注意，这里使用的是 **Contains（完全包含）**。

不能使用 `Intersect`（相交）代替。

因为即使两个包围盒仍然相交，真实包围盒也可能有一部分已经超出树中记录的范围，导致漏检。

## 8.4 Fat AABB 更新代码

下面采用经典的移除再插入方案。

```cpp
bool FDynamicAABBTree::UpdateProxy(
    int32 LeafIndex,
    const FBox& NewTightBox)
{
    const FBox& OldFatBox = Nodes[LeafIndex].Bounds;

    // 真实包围盒仍然在旧的膨胀包围盒内
    if (Contains(OldFatBox, NewTightBox))
    {
        // 不需要修改树结构
        return false;
    }

    // 只从树中摘除叶子
    // 保留叶子本身的存储和ID
    RemoveLeaf(LeafIndex);

    // 重新生成膨胀包围盒
    Nodes[LeafIndex].Bounds =
        NewTightBox.ExpandBy(20.0);

    // 重新寻找合适的插入位置
    InsertLeaf(LeafIndex);

    return true;
}
```

实际引擎也可能采用扩大祖先包围盒、批量 Refit、局部重建等方式，具体实现有所不同。

---

## 8.5 进一步优化：根据速度进行方向性扩张

假设一个角色正以 1,200 cm/s 的速度向 X 正方向冲刺。

每帧时间为：

\[
\Delta t=\frac{1}{60}s
\]

每帧位移为：

\[
d=v\Delta t=20cm
\]

如果固定扩张 20 cm，那么它可能仍然需要频繁更新树。

可以根据运动方向和预测位移扩张包围盒。

```cpp
FBox BuildFatBox(
    const FBox& TightBox,
    const FVector& Velocity,
    float DeltaTime)
{
    // 基础扩张距离
    constexpr double Margin = 10.0;

    // 预测未来两帧的位移
    constexpr double PredictionScale = 2.0;

    FVector Displacement =
        Velocity * DeltaTime * PredictionScale;

    FBox FatBox = TightBox.ExpandBy(Margin);

    // 根据速度方向进行单侧扩张
    for (int32 Axis = 0; Axis < 3; ++Axis)
    {
        if (Displacement[Axis] < 0)
        {
            FatBox.Min[Axis] += Displacement[Axis];
        }
        else
        {
            FatBox.Max[Axis] += Displacement[Axis];
        }
    }

    return FatBox;
}
```

假设物体原来的 X 轴范围为：

```cpp
[100, 200]
```

基础扩张距离为 10 cm，预测向右移动 40 cm。

最终范围为：

```cpp
[90, 250]
```

这样可以减少连续同方向运动带来的树更新。

不过，这里的预测倍数只是教学示例，需要根据实际场景调整。

## 8.6 Fat AABB 是不是越大越好？

当然不是。

| 扩张范围 | 树更新频率 | 候选碰撞数量 | 精检测压力 |
|---|---|---|---|
| 不扩张 | 高 | 少 | 小 |
| 适当扩张 | 较低 | 适中 | 适中 |
| 扩张过大 | 很低 | 很多 | 大 |
| 极端扩张 | 极低 | 极多 | 极大 |

假设某个怪物的真实半径只有 50 cm，但是人为扩张了 500 cm。

那么大量距离怪物很远的物体也可能成为候选碰撞对象。

最终导致大量无效精检测。

**Fat AABB 的本质是在树维护成本和碰撞查询成本之间进行权衡。**

还有一个容易忽略的问题。当高速移动的角色突然停止时，需要考虑收缩之前预测得到的巨大 Fat AABB，避免它长期占用过大的空间范围。

---

# 九、核心原理六：如何删除节点？

假设场景中的怪物 E 被击杀，需要移除其碰撞代理。

删除前：

```mermaid
flowchart TD
    R["Root"] --> AB["AB"]
    R --> CDE["CDE"]
    AB --> A["A"]
    AB --> B["B"]
    CDE --> C["C"]
    CDE --> DE["DE"]
    DE --> D["D"]
    DE --> E["E"]

    style E fill:#b84e46,color:#fff
    style DE fill:#b84e46,color:#fff
```

需要找到三个节点。

- Parent（父节点）为 DE。
- Sibling（兄弟节点）为 D。
- GrandParent（祖父节点）为 CDE。

删除过程：

1. 将 D 直接连接到祖父节点。
2. 删除原来的父节点 DE。
3. 摘除 E。
4. 从祖父节点向上重新计算包围盒。
5. 必要时执行平衡调整。

删除后：

```mermaid
flowchart TD
    R["Root"] --> AB["AB"]
    R --> CD["CD"]
    AB --> A["A"]
    AB --> B["B"]
    CD --> C["C"]
    CD --> D["D"]

    style CD fill:#387cb4,color:#fff
    style D fill:#23866b,color:#fff
```

核心代码如下。

```cpp
void FDynamicAABBTree::RemoveLeaf(int32 Leaf)
{
    // 特殊情况：删除的是根节点
    if (Leaf == Root)
    {
        Root = INDEX_NONE;
        Nodes[Leaf].Parent = INDEX_NONE;
        return;
    }

    int32 Parent = Nodes[Leaf].Parent;
    int32 GrandParent = Nodes[Parent].Parent;

    // 找到兄弟节点
    int32 Sibling =
        Nodes[Parent].Left == Leaf
        ? Nodes[Parent].Right
        : Nodes[Parent].Left;

    if (GrandParent != INDEX_NONE)
    {
        // 将兄弟节点提升到原父节点的位置
        if (Nodes[GrandParent].Left == Parent)
        {
            Nodes[GrandParent].Left = Sibling;
        }
        else
        {
            Nodes[GrandParent].Right = Sibling;
        }

        Nodes[Sibling].Parent = GrandParent;
    }
    else
    {
        // 父节点原来是根节点
        Root = Sibling;
        Nodes[Sibling].Parent = INDEX_NONE;
    }

    Nodes[Leaf].Parent = INDEX_NONE;

    // 回收已经无用的内部节点
    FreeNode(Parent);

    // 向上更新
    Refit(GrandParent);
}
```

这里需要区分两个操作。

| 操作 | 作用 |
|---|---|
| RemoveLeaf | 将叶子从树中摘除，可以继续复用 |
| DestroyProxy | 摘除叶子并回收叶子节点本身 |

物体移动时一般只需要摘除并重新插入。

物体彻底销毁时，还需要释放对应的碰撞代理并清理相关碰撞对。

---

# 十、核心原理七：Tree Rotation（树旋转）

## 10.1 为什么树会退化？

假设沿着 X 轴从左向右依次生成怪物。

```cpp
A = (0,   0, 0);
B = (100, 0, 0);
C = (200, 0, 0);
D = (300, 0, 0);
E = (400, 0, 0);
```

如果每次都直接选择最近的叶子作为兄弟节点，而不执行平衡操作，就可能形成如下结构。

```mermaid
flowchart TD
    R["ABCDE"] --> A["A"]
    R --> N1["BCDE"]
    N1 --> B["B"]
    N1 --> N2["CDE"]
    N2 --> C["C"]
    N2 --> N3["DE"]
    N3 --> D["D"]
    N3 --> E["E"]
```

此时整棵树已经接近链表。

如果有 10,000 个物体：

| 树的状态 | 树高 |
|---|---:|
| 理想平衡二叉树 | 约 14 |
| 严重退化的树 | 最高可达 9,999 |

顺序加载开放世界中的物体时，就可能出现类似问题。Box2D 的作者也专门讨论过这种输入顺序导致的树退化问题。[box2d.org](https://box2d.org/posts/2014/08/balancing-dynamic-trees/?utm_source=chatgpt.com)

## 10.2 如何通过旋转优化？

以四个物体为例。

旋转前：

```mermaid
flowchart TD
    R["ABCD"] --> A["A"]
    R --> N1["BCD"]
    N1 --> B["B"]
    N1 --> N2["CD"]
    N2 --> C["C"]
    N2 --> D["D"]
```

交换 A 和 CD 子树，并重新计算内部节点包围盒。

旋转后：

```mermaid
flowchart TD
    R["ABCD"] --> N1["AB"]
    R --> N2["CD"]
    N1 --> A["A"]
    N1 --> B["B"]
    N2 --> C["C"]
    N2 --> D["D"]

    style N1 fill:#387cb4,color:#fff
    style N2 fill:#387cb4,color:#fff
```

树高降低，同时空间分组也更加合理。

这里的旋转改变的是节点之间的父子关系，场景中真实物体的位置不会变化。

## 10.3 如何判断是否需要旋转？

### 方法一：根据树高差

类似 AVL 平衡树，计算左右子树的高度差：

```cpp
int32 Balance =
    Nodes[Right].Height -
    Nodes[Left].Height;

if (Balance > 1)
{
    // 右子树过高
    // 尝试进行旋转
}

if (Balance < -1)
{
    // 左子树过高
    // 尝试进行反方向旋转
}
```

### 方法二：根据表面积代价

比较旋转前后的受影响内部节点的总表面积。

```cpp
if (AreaAfterRotation < AreaBeforeRotation)
{
    // 旋转后预计查询成本更低
    ApplyRotation();
}
```

这种方法更加关注树的空间质量。

GDC 2019 的 Dynamic BVH 分享中，也介绍了通过局部旋转减小表面积、改善有序输入导致的退化问题。[box2d.org](https://box2d.org/files/ErinCatto_DynamicBVH_GDC2019.pdf?utm_source=chatgpt.com)

## 10.4 为什么树平衡了，查询仍然可能很慢？

普通二叉搜索树主要关注高度。

Dynamic AABB Tree 还需要关注空间重叠程度。

例如前面交互演示中的两种分组：

```cpp
// 空间上相邻的物体分组
(A, B), (C, D), (E, F), (G, H)

// 空间上相距很远的物体分组
(A, E), (B, F), (C, G), (D, H)
```

这两棵树完全可以拥有相同的高度。

但第二种分组生成的父包围盒更大，互相重叠更多，会降低剪枝效率。

因此一棵高质量的动态树需要同时考虑：

- 树的高度。
- 内部节点表面积。
- 子树之间的重叠程度。
- 实际查询访问节点数量。
- 更新与重建成本。

---

# 十一、Dynamic AABB Tree 如何生成碰撞对？

前面主要介绍了主动进行一次范围查询。

但是对于物理引擎，还需要解决另一个重要问题。

**如何找出场景中所有可能发生碰撞的物体对？**

## 11.1 最简单的方案

让每一个物体都查询一次动态树。

```cpp
for (const FProxy& Proxy : AllProxies)
{
    TArray<int32> Candidates;

    Tree.Query(Proxy.Bounds, Candidates);

    for (int32 OtherID : Candidates)
    {
        // 排除自己，同时消除对称重复
        if (Proxy.ID >= OtherID)
        {
            continue;
        }

        AddCollisionPair(Proxy.ID, OtherID);
    }
}
```

因为：

```cpp
A 查询到 B
B 查询到 A
```

实际上它们是同一组碰撞对。

所以当所有代理都参与查询时，可以使用 ID 大小关系去重。

## 11.2 优化方案：Move Buffer（移动代理缓冲区）

在实际场景中，大部分物体可能没有变化。

例如：

- 地板
- 墙壁
- 建筑物
- 静止的石头
- 休眠的刚体

如果每帧都重新查询所有物体，会造成大量浪费。

可以记录新增、包围盒发生变化或者需要重新检测的代理。

```cpp
TArray<int32> MoveBuffer;
```

当代理需要重新寻找候选碰撞对时：

```cpp
if (Tree.UpdateProxy(ProxyID, NewBounds))
{
    MoveBuffer.Add(ProxyID);
}
```

然后只查询这些代理。

```cpp
for (int32 ProxyID : MoveBuffer)
{
    // 使用树中维护的膨胀包围盒
    FBox QueryBox = Tree.GetFatBounds(ProxyID);

    TArray<int32> Candidates;

    Tree.Query(QueryBox, Candidates);

    for (int32 OtherID : Candidates)
    {
        if (ProxyID == OtherID)
        {
            continue;
        }

        // 将碰撞对统一为小ID在前
        int32 A = FMath::Min(ProxyID, OtherID);
        int32 B = FMath::Max(ProxyID, OtherID);

        // 使用集合去重
        PairSet.Add(FIntPoint(A, B));
    }
}

MoveBuffer.Reset();
```

这里不能直接使用之前的：

```cpp
if (ProxyID >= OtherID)
{
    continue;
}
```

因为现在只有部分代理会执行查询。

例如 ID 为 100 的物体发生移动，ID 为 10 的物体静止。如果直接跳过 `100 >= 10`，这一对碰撞就可能被遗漏。

---

# 十二、非常重要：Fat AABB 不更新，为什么不会漏掉碰撞？

这是一个非常有价值的中高级面试问题。

假设场景中存在 A 和 B 两个角色。

初始状态：

```cpp
A 的真实范围 = [0, 10]
B 的真实范围 = [18, 28]

A 的膨胀范围 = [-5, 15]
B 的膨胀范围 = [13, 33]
```

此时：

- 真实包围盒不相交。
- 膨胀包围盒已经相交。
- A、B 已经成为候选碰撞对。
- 当前精检测结果为没有接触。

下一帧，两个角色互相靠近。

```cpp
A 的真实范围 = [5, 15]
B 的真实范围 = [13, 23]
```

这时候：

- 两个真实包围盒已经相交。
- 两个真实包围盒都没有超出原来的 Fat AABB。
- Dynamic AABB Tree 不需要更新。
- Move Buffer 中可能没有 A 和 B。

那么这一帧的碰撞如何被发现？

## 12.1 核心答案：Pair Cache（碰撞对缓存）

物理引擎可以维护持续有效的候选碰撞对。

```cpp
struct FCollisionPair
{
    int32 ProxyA;
    int32 ProxyB;

    // 上一次是否发生实际接触
    bool bTouching;

    // 接触点等缓存信息
    FContactManifold Manifold;
};
```

虽然 A、B 在第一帧没有实际接触，但由于膨胀包围盒已经相交，可以保留该候选关系。

下一帧真实物体运动时，对现有候选碰撞对继续进行必要的精检测或接触更新。

```mermaid
flowchart TD
    A["Fat AABB 相交"] --> B["建立候选碰撞对"]
    B --> C["执行精检测"]
    C --> D{"真实形状相交？"}
    D -->|是| E["更新接触信息"]
    D -->|否| F["保留候选关系"]
    E --> G{"候选关系仍有效？"}
    F --> G
    G -->|是| H["后续物理步继续更新"]
    H --> C
    G -->|否| I["移除碰撞对"]
```

Box2D 中的 Contact（接触对象）也可以在两个形状尚未真实接触时存在，用来持续跟踪形状之间的碰撞状态。[box2d.org](https://box2d.org/documentation/index.html?utm_source=chatgpt.com)

当然，也可以采用其他策略，例如每个活跃物体使用真实包围盒重新查询树。

但如果采用的是 **仅在 Fat AABB 变化时生成新碰撞对** 的方案，就必须正确维护持续候选关系，或者提供等价的重新检测机制。

这是整个动态树实现中非常容易出现漏检的地方。

---

# 十三、Dynamic AABB Tree 如何进行 Raycast 射线检测？

例如射击游戏中的子弹射线、动作游戏中的视野检测。

射线可以表示为：

\[
P(t)=O+tD
\]

其中：

- \(O\) 为射线起点。
- \(D\) 为射线方向。
- \(t\) 为射线参数。

## 13.1 射线与 AABB 相交

通常可以使用 Slab Method（平板法）。

将 AABB 在 X、Y、Z 三个轴上分别看成一个区间。

以 X 轴为例：

\[
t_1=\frac{Min_x-O_x}{D_x}
\]

\[
t_2=\frac{Max_x-O_x}{D_x}
\]

计算射线进入和离开该轴区间的时间。

\[
t_{enterX}=\min(t_1,t_2)
\]

\[
t_{exitX}=\max(t_1,t_2)
\]

三个轴全部计算之后：

\[
t_{enter}=\max(t_{enterX},t_{enterY},t_{enterZ})
\]

\[
t_{exit}=\min(t_{exitX},t_{exitY},t_{exitZ})
\]

如果：

\[
t_{enter}\leq t_{exit}
\]

并且与有效射线参数范围存在交集，说明射线与 AABB 相交。

实际实现中还需要处理方向分量为 0 的平行情形。

## 13.2 射线如何遍历动态树？

```mermaid
flowchart TD
    A["射线检测根节点"] --> B{"射线与 AABB 相交？"}
    B -->|否| C["剪枝整棵子树"]
    B -->|是| D{"是否为叶子节点？"}
    D -->|否| E["检测两个子节点"]
    E --> B
    D -->|是| F["射线与真实碰撞形状检测"]
    F --> G["更新最近命中距离"]
```

## 13.3 最近命中的优化

假设射线最大检测距离为 1,000 cm。

首先检测到了一个距离 200 cm 的有效阻挡物。

那么如果只需要寻找最近阻挡命中，后续查询可以缩短为：

```cpp
MaxDistance = 200.0;
```

对于最早进入距离大于 200 cm 的子树，可以直接剪枝。

此外，还可以优先遍历射线更早进入的子节点。

```cpp
if (LeftEntryDistance < RightEntryDistance)
{
    // 显式栈后进先出
    Stack.Add(Right);
    Stack.Add(Left);
}
else
{
    Stack.Add(Left);
    Stack.Add(Right);
}
```

这种优化称为 Near-First Traversal（近端优先遍历）。

注意，缩短射线距离需要依据有效的真实命中结果。如果需要收集整条射线上的所有命中，则不能随意提前截断。

---

# 十四、Dynamic AABB Tree 如何应用于武器攻击检测？

结合鸣潮类动作游戏，假设角色挥动一把长剑攻击怪物。

## 14.1 武器攻击检测的整体流程

```mermaid
flowchart TD
    A["动画更新骨骼姿势"] --> B["获取武器 Socket 位置"]
    B --> C["上一帧位置与当前帧位置"]
    C --> D["构造扫掠范围"]
    D --> E["空间加速结构粗检测"]
    E --> F["候选角色与场景碰撞体"]
    F --> G["Sphere Sweep 等精确检测"]
    G --> H["阵营过滤与命中去重"]
    H --> I["伤害与受击处理"]
```

假设剑尖的位置为：

```cpp
上一帧位置 = (0, 0, 100);
当前帧位置 = (200, 50, 100);
```

检测球的半径为：

```cpp
Radius = 10.0f;
```

## 14.2 构造 Swept AABB（扫掠包围盒）

可以将上一帧和当前帧的位置包围起来，再向外扩张球体半径。

```cpp
FBox BuildSweptAABB(
    const FVector& Start,
    const FVector& End,
    float Radius)
{
    FBox SweptBox(ForceInit);

    // 包含起点
    SweptBox += Start;

    // 包含终点
    SweptBox += End;

    // 扩张球体半径
    return SweptBox.ExpandBy(Radius);
}
```

得到：

```cpp
Min = (-10, -10, 90);
Max = (210, 60, 110);
```

然后使用该包围盒查询动态树，得到可能发生碰撞的物体。

```cpp
Tree.Query(SweptBox, Candidates);
```

最后对候选碰撞体执行精确的球体扫掠检测。

## 14.3 为什么 Fat AABB 不能替代 CCD？

这是另一个高频问题。

| 技术 | 中文名称 | 主要目的 |
|---|---|---|
| Fat AABB | 膨胀包围盒 | 减少动态树更新 |
| Swept AABB | 扫掠包围盒 | 覆盖一段运动过程的空间范围 |
| CCD | 连续碰撞检测 | 检测时间区间内实际发生的碰撞 |
| TOI | 首次碰撞时间 | 计算首次接触时刻 |

假设一颗子弹一帧移动 1,000 cm，中间穿过一堵厚度只有 10 cm 的墙。

即使动态树成功将墙壁筛选为候选碰撞对象，如果精检测只判断子弹最终位置，仍然有可能穿墙。

需要结合 Sweep 或 CCD 才能解决。

此外，武器挥砍具有明显的旋转运动。

剑尖真实运动轨迹可能是一段圆弧，而上一帧到当前帧的两点连线只是一条弦。

因此高速挥剑通常还需要：

- 多个武器 Socket 采样点。
- 时间子步采样。
- 根据旋转角度自适应增加采样。
- 对相邻采样点执行 Sphere Sweep。
- 保证粗检测包围盒覆盖实际采样轨迹。
- 按攻击实例进行命中去重。

单纯合并旋转物体起始和结束时的 AABB，不能保证覆盖完整旋转轨迹。

---

# 十五、UE5 中的 Dynamic AABB Tree

UE5 使用 Chaos 物理系统，其中提供了 AABB Tree 等空间加速相关实现。

可以重点阅读以下源码文件。

```cpp
Engine/Source/Runtime/Experimental/Chaos/
    Public/Chaos/AABBTree.h
```

主要关注：

```cpp
Chaos::TAABBTree
```

以及：

```cpp
Chaos::ISpatialAcceleration
```

Chaos 的 `TAABBTree` 支持空间查询，相关查询类型包括 Raycast、Sweep 和 Overlap，同时也存在能够容纳多个元素的叶子结构。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Chaos/Chaos__EAABBQueryType?utm_source=chatgpt.com)

| 接口或类型 | 作用 |
|---|---|
| `TAABBTree` | AABB 树空间加速结构 |
| `ISpatialAcceleration` | 空间加速结构接口 |
| `TAABBTreeLeafArray` | 叶子元素存储结构 |
| `Raycast` | 射线查询 |
| `Sweep` | 形状扫掠查询 |
| `Overlap` | 重叠检测 |

需要注意，前面讲解的是经典动态二叉 AABB Tree 的算法模型。Chaos 的具体实现可能包含多元素叶子、不同更新策略及其他空间加速结构，不能直接将教学代码等同于 Chaos 源码。

## 15.1 UE5 中的实际调用

例如武器的球体扫掠：

```cpp
TArray<FHitResult> HitResults;

// 查询参数
FCollisionQueryParams Params;

// 忽略攻击者自己
Params.AddIgnoredActor(GetOwner());

// 使用简单碰撞
Params.bTraceComplex = false;

// 执行球体扫掠
GetWorld()->SweepMultiByChannel(
    HitResults,

    // 上一帧武器位置
    PreviousSocketLocation,

    // 当前帧武器位置
    CurrentSocketLocation,

    // 球体不需要考虑旋转
    FQuat::Identity,

    // 项目配置的攻击检测通道
    ECC_GameTraceChannel1,

    // 构造半径为10cm的球体
    FCollisionShape::MakeSphere(10.0f),

    Params
);

// 遍历有效命中结果
for (const FHitResult& Hit : HitResults)
{
    AActor* Target = Hit.GetActor();

    if (!IsValid(Target))
    {
        continue;
    }

    // 同一次攻击避免重复伤害
    if (HitActors.Contains(Target))
    {
        continue;
    }

    HitActors.Add(Target);

    // 执行项目中的伤害逻辑
    ApplyAttackDamage(Target);
}
```

其中 `HitActors` 应该根据攻击窗口或者攻击实例管理生命周期。

还有一个 UE 面试细节需要注意。

`SweepMultiByChannel` 会返回沿途的重叠命中以及最近的阻挡命中，到达该阻挡后停止继续检测。它的布尔返回值表示是否存在阻挡命中，因此即使返回 `false`，`HitResults` 中也可能存在有效的重叠结果。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/UWorld/SweepMultiByChannel?application_version=5.5\&utm_source=chatgpt.com)

因此在设计可以同时攻击多个敌人的技能时，必须正确配置敌人和墙壁的碰撞响应。

---

# 十六、Dynamic AABB Tree 与其他空间划分算法的区别

## 16.1 常用 Broad Phase 算法对比

| 对比项 | Dynamic AABB Tree | Octree | Uniform Grid | SAP |
|---|---|---|---|---|
| 中文名称 | 动态包围盒树 | 八叉树 | 均匀网格 | 扫描与裁剪 |
| 核心思想 | 对物体分层包围 | 对空间递归划分 | 空间划分成固定网格 | 对轴投影区间排序 |
| 动态物体 | 适合 | 取决于实现 | 适合 | 适合运动连续的场景 |
| 尺寸差异大 | 较适合 | 较适合 | 容易出现问题 | 取决于投影重叠 |
| 射线检测 | 高效 | 高效 | 可通过网格遍历实现 | 通常不占优势 |
| 大量均匀小物体 | 较好 | 较好 | 通常很好 | 取决于分布 |
| 空间分布不均匀 | 较适合 | 较适合 | 可能较差 | 取决于分布 |
| 主要问题 | 树维护和节点重叠 | 空间层级和跨区处理 | 网格尺寸选择 | 大量区间重叠和排序变化 |

## 16.2 Dynamic AABB Tree 和 Octree 的本质区别

### Octree（八叉树）

核心思想是划分空间。

一个立方体空间递归划分为 8 个子空间，然后将物体分配到合适的空间节点中。

需要考虑：

- 物体位于多个子空间怎么办？
- 物体超过子空间尺寸怎么办？
- 物体频繁跨越区域怎么办？

### Dynamic AABB Tree

核心思想是对物体进行层次分组。

假设附近有三个怪物，那么可以直接构建一个能够包裹这三个怪物的父 AABB。

父节点的大小由物体的位置和尺寸决定。

它没有必须均匀划分世界空间的要求，并且不同子树的空间范围允许相互重叠。

## 16.3 Dynamic AABB Tree 和普通 BVH 的区别

| 对比项 | 静态 BVH | Dynamic AABB Tree |
|---|---|---|
| 主要对象 | 静态几何、三角形 | 动态碰撞代理 |
| 构建方式 | 常见为批量构建 | 支持增量插入 |
| 插入和删除 | 通常不是重点 | 核心功能 |
| 物体移动 | Refit 或重建 | 增量更新、重新插入等 |
| 优化目标 | 查询效率和构建质量 | 查询效率与维护成本平衡 |
| 典型用途 | 静态网格查询、光线追踪 | 物理粗检测、动态场景查询 |

BVH 是更宽泛的数据结构类别，Dynamic AABB Tree 属于其中一种实现。

---

# 十七、商业动作游戏中如何优化 Dynamic AABB Tree？

## 17.1 静态物体和动态物体分离

可以分别维护不同的空间加速结构。

```mermaid
flowchart TD
    A["场景碰撞系统"] --> B["静态空间结构"]
    A --> C["动态空间结构"]

    B --> D["地形与建筑"]
    B --> E["固定障碍物"]

    C --> F["玩家与怪物"]
    C --> G["投射物"]
    C --> H["动态刚体"]

    I["场景查询"] --> B
    I --> C
```

静态物体可以使用构建质量更高、查询效率更好的静态 BVH。

动态物体使用更适合频繁更新的动态结构。

物理碰撞对生成时，通常也可以跳过没有必要的静态物体之间的相互检测。

## 17.2 使用碰撞分类提前剪枝

假设每个碰撞代理都拥有一个分类。

```cpp
enum ECollisionCategory : uint32
{
    Player     = 1 << 0,
    Monster    = 1 << 1,
    Weapon     = 1 << 2,
    World      = 1 << 3,
    Projectile = 1 << 4
};
```

内部节点保存所有子节点分类的按位或结果。

```cpp
Parent.CategoryBits =
    Left.CategoryBits |
    Right.CategoryBits;
```

假设玩家释放一个只攻击怪物的技能：

```cpp
uint32 QueryMask = Monster;
```

查询时：

```cpp
// 当前子树中不存在需要检测的分类
if ((Node.CategoryBits & QueryMask) == 0)
{
    // 整棵子树直接排除
    continue;
}
```

即使查询范围和该节点的包围盒相交，也可以直接排除。

这种方式可以显著减少不必要的遍历。

不过类别掩码只适合做保守过滤，复杂的双向碰撞响应、阵营关系等仍然需要进一步判断。

## 17.3 其他常用优化

| 优化方法 | 作用 |
|---|---|
| Fat AABB | 减少频繁更新 |
| 速度方向扩张 | 减少连续移动产生的更新 |
| 节点对象池 | 减少内存分配 |
| 数组索引 | 改善存储局部性 |
| SIMD | 加速 AABB 检测 |
| Move Buffer | 减少重复寻找碰撞对 |
| Pair Cache | 复用持续的候选关系 |
| Tree Rotation | 改善树结构 |
| Partial Rebuild | 重建质量较差的子树 |
| 静态动态分离 | 降低整体维护成本 |
| Collision Mask | 提前过滤无关子树 |
| Sleeping | 减少静止物体的模拟工作 |

## 17.4 如何判断动态树是否需要优化？

实际项目中，建议重点统计以下指标。

| 性能指标 | 意义 |
|---|---|
| Tree Height | 树是否出现严重退化 |
| Node Visits | 每次查询访问多少节点 |
| Leaf Visits | 每次查询检测多少叶子 |
| Area Ratio | 内部包围盒空间质量 |
| Reinsertion Count | 每帧重新插入多少物体 |
| Candidate Pairs | 产生多少候选碰撞对 |
| Actual Contacts | 实际发生多少接触 |
| Broad Phase Time | 粗检测耗时 |
| Narrow Phase Time | 精检测耗时 |

例如某个技能：

```cpp
场景总物体数量        = 10000
访问树节点数量        = 3000
返回候选碰撞体数量    = 1500
实际命中物体数量      = 5
```

这时就需要重点排查：

- Fat AABB 是否过大。
- 树的空间分组是否不合理。
- 查询框是否过大。
- 碰撞通道是否正确过滤。
- 是否存在大量巨型代理。

这些数据是说明问题的假设示例，并非实际 UE 性能测试结果。

---

# 十八、Dynamic AABB Tree 时间复杂度总结

设树高为 \(H\)，物体数量为 \(N\)，返回候选数量为 \(K\)。

| 操作 | 常见情况 | 最坏情况 |
|---|---|---|
| AABB 相交检测 | \(O(1)\) | \(O(1)\) |
| 合并 AABB | \(O(1)\) | \(O(1)\) |
| 判断 Fat AABB 包含 | \(O(1)\) | \(O(1)\) |
| 单路径贪心插入 | \(O(\log N)\) | \(O(N)\) |
| 已知叶子索引的删除 | \(O(\log N)\) | \(O(N)\) |
| 单个叶子 Refit | \(O(\log N)\) | \(O(N)\) |
| 未超出 Fat AABB 的维护 | \(O(1)\) | \(O(1)\) |
| 局部范围查询 | 接近 \(O(\log N+K)\) | \(O(N)\) |
| 射线查询 | 取决于访问节点数量 | \(O(N)\) |
| 单次局部旋转 | \(O(1)\) | \(O(1)\) |
| 全部碰撞对生成 | 受候选对数量影响 | \(O(N^2)\) |
| 空间复杂度，不含碰撞对缓存 | \(O(N)\) | \(O(N)\) |

如果所有物体全部相互重叠，那么真实候选碰撞对本身就有：

\[
\frac{N(N-1)}{2}
\]

任何需要显式输出所有碰撞对的算法，都无法避免这种二次方级别的输出成本。

---

# 十九、高频面试题及参考答案

## 1. 什么是 Dynamic AABB Tree？★★★★★

Dynamic AABB Tree 是一种支持动态更新的层次包围体结构，通常使用二叉树组织碰撞代理。

叶子节点保存物体的包围盒和代理信息，内部节点保存能够包裹其全部子节点的 AABB。

查询时从根节点开始，如果某个节点的包围盒与查询范围不相交，就可以直接排除整个子树，从而减少碰撞检测次数。

---

## 2. 为什么 Dynamic AABB Tree 比暴力检测快？★★★★★

因为它利用了空间局部性和包围盒的层次包含关系。

暴力检测需要逐个检查物体，动态树可以通过一次内部节点相交检测排除大量物体。

在空间分布合理的情况下，局部查询通常可以接近 \(O(\log N+K)\)。

---

## 3. 物体每帧都在移动，是否需要每帧重建树？★★★★★

通常不需要。

可以使用 Fat AABB 为物体预留一定移动空间。

当真实 AABB 仍然被膨胀包围盒包含时，不需要修改树结构。

当真实 AABB 超出范围时，可以通过重新插入、更新祖先包围盒或批量重建等方式维护树。

---

## 4. Fat AABB 为什么不能设置得特别大？★★★★★

因为膨胀范围过大会导致：

- 子树重叠增加。
- 剪枝效率降低。
- 候选碰撞对象增加。
- Narrow Phase 的计算压力增大。

需要在树更新成本与查询成本之间进行权衡。

---

## 5. 如何选择新物体的插入位置？★★★★

可以使用 SAH 表面积启发式算法，估算新物体与候选兄弟节点合并产生的新父节点表面积，以及祖先节点表面积的增加量。

优先选择总代价较小的位置，使树的包围盒更加紧密，提高后续查询的剪枝效率。

---

## 6. Dynamic AABB Tree 为什么需要旋转？★★★★

当物体按照一定顺序不断插入时，树可能退化成接近链表的结构。

通过局部交换子树，可以降低树高，减少内部节点包围盒表面积，改善查询性能。

动态树的平衡还需要考虑空间分组质量。

---

## 7. Fat AABB 没有更新，两个物体发生碰撞会不会漏检？★★★★★

如果系统只在 Fat AABB 发生更新时寻找新碰撞对，同时没有维护之前的候选碰撞关系，就可能漏检。

解决方法是维护持续有效的碰撞对缓存，对已经存在的候选碰撞对继续进行必要的精检测。

也可以采用对活跃物体重新查询等其他策略。

---

## 8. Dynamic AABB Tree 能否解决高速物体穿透？★★★★★

不能单独解决。

Dynamic AABB Tree 负责筛选潜在碰撞对象。

高速物体需要结合 Swept AABB 覆盖运动路径，并使用 Sweep、CCD、TOI 等技术进一步判断运动过程中是否发生碰撞。

对于高速旋转武器，还需要考虑实际旋转轨迹。

---

## 9. Dynamic AABB Tree 和八叉树有什么区别？★★★★★

八叉树以固定规则递归划分空间。

Dynamic AABB Tree 根据物体的实际包围盒进行层次分组，父节点的空间范围由子节点决定。

动态树通常更容易适应物体尺寸差异大、空间分布不均匀、频繁移动的场景。

---

## 10. 如果有上万只怪物同屏，是否应该全部使用 Dynamic AABB Tree？★★★★★

需要根据怪物的实际运动方式和碰撞需求选择。

如果怪物体型接近、数量巨大，并且主要进行邻域查询，那么 Uniform Grid（均匀网格）或者 Spatial Hash（空间哈希）可能具有更好的缓存效率和维护性能。

如果怪物体型差异大，需要复杂的范围查询、射线检测和形状扫掠，则动态树具有较好的通用性。

商业项目也可以组合使用多种空间结构：

- 大量普通怪物使用空间哈希。
- Boss、精英怪和复杂刚体使用动态树。
- 静态场景使用静态 BVH。
- 远距离怪物降低碰撞更新频率。

具体选择需要结合性能分析结果。

---

# 二十、面试时建议这样完整回答

> Dynamic AABB Tree 是一种用于碰撞粗检测和空间查询的动态 BVH 结构。
>
> 它通过二叉树组织碰撞代理，叶子节点存储物体的包围盒，内部节点存储能够包裹左右子树的 AABB。查询时利用父节点对子节点的包含关系进行剪枝，一次排除大量不可能发生碰撞的物体。
>
> 对于动态物体，可以使用 Fat AABB 预留一定移动空间，减少频繁更新。当真实包围盒超出原有范围时，可以重新插入叶子或者更新树的包围盒。
>
> 插入过程中可以通过 SAH 表面积启发式选择合适的兄弟节点，并结合树旋转和局部重建避免结构退化。
>
> 在碰撞对管理方面，可以结合 Move Buffer 和 Pair Cache 减少重复查询，同时保证持续候选碰撞关系得到正确更新。
>
> 最终筛选出的候选碰撞体还需要交给 Narrow Phase，使用 GJK、SAT、几何扫掠等算法进行实际碰撞判断。

**最需要理解的五个核心思想：**

1. **层次包围**，通过父节点管理大量子节点。
2. **空间剪枝**，一次排除大量不可能碰撞的物体。
3. **Fat AABB**，利用运动连续性减少更新。
4. **SAH 与树旋转**，维护树的空间质量。
5. **碰撞对缓存**，减少重复工作并保证检测正确性。
