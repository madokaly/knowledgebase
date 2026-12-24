# 一、KD-Tree 是什么？

**KD-Tree（K-Dimensional Tree，K 维树）是一种通过递归划分多维空间，加速空间查询的二叉树数据结构。**

它的核心思想是：

> 每次选择一个坐标轴，将当前空间划分成两个子空间，递归进行划分。查询时，根据空间位置和距离关系，排除不可能包含目标的子空间，从而减少计算量。

KD-Tree 在游戏开发、计算机图形学、物理引擎、机器人导航、机器学习中都有应用。

结合你之前学习的 BVH、Dynamic AABB Tree、碰撞检测等知识，KD-Tree 也是非常值得掌握的一种空间加速结构。

## 1.1 常见应用场景

| 应用场景 | 具体用途 | 掌握优先级 |
|---|---|---|
| 最近邻查询 | 查找距离玩家最近的敌人 | ★★★★★ |
| K 近邻查询 | 查找距离玩家最近的 5 个敌人 | ★★★★★ |
| 范围查询 | 查询技能范围内的目标 | ★★★★★ |
| Motion Matching（运动匹配） | 查找最匹配的动画姿势 | ★★★★★ |
| AI 系统 | 查找附近单位、掩体、导航采样点 | ★★★★ |
| 点云处理 | 查找相邻空间采样点 | ★★★★ |
| Ray Tracing（光线追踪） | 加速射线与几何体求交 | ★★★★ |
| 碰撞检测 | 空间粗筛，减少精确碰撞计算 | ★★★★ |

其中，**最近邻查询是 KD-Tree 最经典的应用，也是面试中最值得重点掌握的部分。**

---

# 二、为什么需要 KD-Tree？

假设在一个大型动作游戏中，场景存在 10000 个怪物。

现在玩家使用一个自动索敌技能，需要找到距离自己最近的怪物。

## 2.1 暴力遍历

最简单的实现方式如下。

```cpp
AActor* FindNearestEnemy(
    const FVector& PlayerLocation,
    const TArray<AActor*>& Enemies)
{
    AActor* NearestEnemy = nullptr;

    // 当前最小距离平方
    double MinDistanceSq = TNumericLimits<double>::Max();

    for (AActor* Enemy : Enemies)
    {
        if (!IsValid(Enemy))
        {
            continue;
        }

        // 计算玩家与怪物之间的距离平方
        double DistanceSq = FVector::DistSquared(
            PlayerLocation,
            Enemy->GetActorLocation()
        );

        // 更新最近目标
        if (DistanceSq < MinDistanceSq)
        {
            MinDistanceSq = DistanceSq;
            NearestEnemy = Enemy;
        }
    }

    return NearestEnemy;
}
```

时间复杂度为：

\[
O(N)
\]

如果所有怪物都需要寻找附近的其他怪物，例如群体避障、仇恨搜索。

那么每帧需要进行的距离计算次数约为：

\[
10000\times9999=99990000
\]

接近一亿次。

整体复杂度为：

\[
O(N^2)
\]

如果按照 60 FPS 执行，计算量会非常大。

## 2.2 KD-Tree 的解决思路

假设玩家位于地图左下角，并且已经找到一个距离自己只有 2 米的怪物。

那么距离玩家至少 100 米的地图右半部分，可以直接排除。

甚至不需要知道右半部分具体有哪些怪物。

这就是：

**Pruning（剪枝）——通过空间距离的下界，一次性排除大量不可能满足条件的对象。**

| 查询方式 | 单次最近邻查询 | N 次最近邻查询 |
|---|---:|---:|
| 暴力遍历 | O(N) | O(N²) |
| 平衡 KD-Tree，低维且分布良好 | 通常接近 O(log N) | 通常接近 O(N log N) |
| KD-Tree 最坏情况 | O(N) | O(N²) |

这里暂时不包含建树和更新成本。

---

# 三、KD-Tree 的基本结构

## 3.1 从普通二叉搜索树理解

普通的 BST（Binary Search Tree，二叉搜索树）通常根据一个数值划分。

例如：

```mermaid
graph TD
    A["50"] --> B["30"]
    A --> C["70"]
    B --> D["20"]
    B --> E["40"]
    C --> F["60"]
    C --> G["80"]
```

满足：

- 左子树数值小于当前节点。
- 右子树数值大于当前节点。

但是游戏中的物体位置通常是三维的。

```cpp
struct FVector
{
    double X;
    double Y;
    double Z;
};
```

现在有两个点：

\[
A=(10,20,30)
\]

\[
B=(20,10,40)
\]

A 的 X 比 B 小，但是 Y 比 B 大。

那么应该将 A 放在 B 的左边还是右边？

KD-Tree 的解决方法非常简单。

**在不同的树深度，使用不同的坐标轴进行比较。**

## 3.2 二维 KD-Tree

对于二维空间，可以交替选择 X、Y 轴。

| 树的深度 | 比较坐标轴 | 空间划分方式 |
|---|---|---|
| 第 0 层 | X | 垂直切割 |
| 第 1 层 | Y | 水平切割 |
| 第 2 层 | X | 垂直切割 |
| 第 3 层 | Y | 水平切割 |
| 第 4 层 | X | 垂直切割 |

计算公式：

\[
Axis=Depth\bmod 2
\]

对应代码：

```cpp
// 0 表示 X，1 表示 Y
int Axis = Depth % 2;
```

## 3.3 三维 KD-Tree

对于 UE5 的三维游戏场景，可以依次选择 X、Y、Z 轴。

| 树的深度 | 比较坐标轴 | 分割平面 |
|---|---|---|
| 0 | X | 平行于 YZ 平面 |
| 1 | Y | 平行于 XZ 平面 |
| 2 | Z | 平行于 XY 平面 |
| 3 | X | 平行于 YZ 平面 |
| 4 | Y | 平行于 XZ 平面 |
| 5 | Z | 平行于 XY 平面 |

计算公式：

\[
Axis=Depth\bmod 3
\]

```cpp
int Axis = Depth % 3;

// 获取当前划分轴对应的坐标值
double Value = Location[Axis];
```

推广到 K 维空间：

\[
\boxed{Axis=Depth\bmod K}
\]

这也是 KD-Tree 中 K 的含义。

需要注意，**KD-Tree 无论处理多少维空间，依然是一棵二叉树。**

另外，循环选择坐标轴只是最经典的实现方式，实际工程中也可以动态选择划分轴。

---

# 四、KD-Tree 的构建过程（核心）

下面通过一个完整的二维例子进行讲解。

假设场景中存在 7 个怪物。

| 怪物 | X | Y |
|---|---:|---:|
| A | 2 | 2 |
| B | 3 | 7 |
| C | 4 | 9 |
| D | 6 | 9 |
| E | 7 | 3 |
| F | 9 | 6 |
| G | 11 | 8 |

我们使用这 7 个点构建 KD-Tree。

## 4.1 第一步：选择 X 轴进行划分

首先按照 X 坐标排序。

| 点 | A | B | C | **D** | E | F | G |
|---|---:|---:|---:|---:|---:|---:|---:|
| X | 2 | 3 | 4 | **6** | 7 | 9 | 11 |

选择中位数：

\[
D=(6,9)
\]

作为根节点。

以：

\[
X=6
\]

作为空间分割线。

得到两个子空间。

- 左子空间包含 A、B、C。
- 右子空间包含 E、F、G。

```mermaid
graph TD
    D["D (6,9)<br/>按 X 轴划分"]
    D -->|"X < 6"| L["A、B、C"]
    D -->|"X > 6"| R["E、F、G"]

    style D fill:#dbeafe,stroke:#2563eb,color:#172554
```

### 为什么选择中位数？

选择中位数，可以使左右子树的节点数量尽可能接近。

假设有 10000 个节点。

选择中位数后，左右子树分别大约包含 5000 个节点。

再进行一次划分：

\[
10000\rightarrow5000\rightarrow2500
\rightarrow1250\rightarrow625\rightarrow\cdots
\]

树的高度约为：

\[
\log_2 10000\approx13.29
\]

也就是约 14 层。

但注意，树高约 14 层，并不意味着最近邻查询只需要访问 14 个节点，因为查询过程中可能发生回溯。

---

## 4.2 第二步：左子树使用 Y 轴划分

左子树包含：

| 点 | X | Y |
|---|---:|---:|
| A | 2 | 2 |
| B | 3 | 7 |
| C | 4 | 9 |

按照 Y 坐标排序。

\[
2,\quad7,\quad9
\]

选择中位数：

\[
B=(3,7)
\]

使用：

\[
Y=7
\]

划分左侧空间。

- 下方包含 A。
- 上方包含 C。

注意，这条分割线**只在父节点划分出来的左侧空间内有效**。

不会延伸到右侧空间。

---

## 4.3 第三步：右子树使用 Y 轴划分

右子树包含：

| 点 | X | Y |
|---|---:|---:|
| E | 7 | 3 |
| F | 9 | 6 |
| G | 11 | 8 |

选择中位数：

\[
F=(9,6)
\]

使用：

\[
Y=6
\]

划分右侧空间。

- 下方包含 E。
- 上方包含 G。

---

## 4.4 最终得到的 KD-Tree

```mermaid
graph TD
    D["D (6,9)<br/>X = 6"]

    D -->|"X < 6"| B["B (3,7)<br/>Y = 7"]
    D -->|"X > 6"| F["F (9,6)<br/>Y = 6"]

    B -->|"Y < 7"| A["A (2,2)"]
    B -->|"Y > 7"| C["C (4,9)"]

    F -->|"Y < 6"| E["E (7,3)"]
    F -->|"Y > 6"| G["G (11,8)"]

    style D fill:#dbeafe,stroke:#2563eb,color:#172554
    style B fill:#dcfce7,stroke:#16a34a,color:#14532d
    style F fill:#dcfce7,stroke:#16a34a,color:#14532d
```

整个构建过程可以总结为：

1. 选择当前划分坐标轴。
2. 找到当前坐标轴上的中位数。
3. 创建当前节点。
4. 将剩余数据划分为左右两部分。
5. 递归构建左右子树。
6. 直到没有剩余数据，或者达到叶节点容量限制。

这里采用的是每个节点存储一个数据点的实现，工程中也常将多个数据点集中存储在叶节点中。

---

# 五、KD-Tree 最近邻查询原理（最重要）

Nearest Neighbor Search，简称 NN Search，即最近邻搜索。

这是 KD-Tree 的核心。

假设玩家的位置为：

\[
Q=(5,3)
\]

现在需要查询距离玩家最近的怪物。

## 5.1 交互式查询演示

可以点击上一步、下一步，观察搜索圆、空间分割线、树节点访问以及剪枝过程。重点观察第 5 步为什么需要进入右子树。







## 5.2 第一步：访问根节点 D

当前节点：

\[
D=(6,9)
\]

玩家：

\[
Q=(5,3)
\]

计算距离平方：

\[
d^2(Q,D)=(5-6)^2+(3-9)^2
\]

\[
=1+36=37
\]

因此，当前最近点为 D。

```cpp
BestPoint = D;
BestDistanceSq = 37;
```

由于根节点使用 X 轴划分：

\[
Q_x=5<6
\]

因此优先进入左子树。

---

## 5.3 第二步：访问节点 B

\[
B=(3,7)
\]

计算距离平方：

\[
d^2(Q,B)=(5-3)^2+(3-7)^2
\]

\[
=4+16=20
\]

由于：

\[
20<37
\]

更新当前最近点。

```cpp
BestPoint = B;
BestDistanceSq = 20;
```

B 节点使用 Y 轴划分。

由于：

\[
Q_y=3<7
\]

继续进入 B 的左子树。

---

## 5.4 第三步：访问节点 A

\[
A=(2,2)
\]

计算距离平方：

\[
d^2(Q,A)=(5-2)^2+(3-2)^2
\]

\[
=9+1=10
\]

更新最近点。

```cpp
BestPoint = A;
BestDistanceSq = 10;
```

此时 A 是叶节点，没有子节点。

目前的访问路径为：

```mermaid
graph TD
    D["D<br/>距离平方 37"] --> B["B<br/>距离平方 20"]
    D --> F["F"]
    B --> A["A<br/>距离平方 10"]
    B --> C["C"]
    F --> E["E"]
    F --> G["G"]

    style D fill:#dbeafe,stroke:#2563eb,color:#172554
    style B fill:#dbeafe,stroke:#2563eb,color:#172554
    style A fill:#fef3c7,stroke:#d97706,color:#78350f
```

那么现在是否可以直接返回 A？

**不可以。**

因为其他子空间仍然可能存在距离更近的点。

这也是 KD-Tree 和普通二叉搜索树查询过程的重要区别。

接下来需要进行：

**Backtracking（回溯）。**

---

# 六、KD-Tree 的回溯与剪枝原理（核心中的核心）

## 6.1 回溯到 B 节点

当前最近点为 A，距离为：

\[
R=\sqrt{10}\approx3.16
\]

以玩家 Q 为圆心，3.16 为半径画一个圆。

这个圆称为当前搜索圆。

任何能够替代 A 成为更近目标的点，都必须位于这个圆的内部。

B 的空间分割线为：

\[
Y=7
\]

查询点到分割线的垂直距离为：

\[
D_{plane}=|3-7|=4
\]

而当前最近距离为：

\[
R=3.16
\]

由于：

\[
4>3.16
\]

说明搜索圆无法接触到分割线另一侧的空间。

因此另一侧的 C，以及以 C 为根的整个子树，都可以直接跳过。

这就是剪枝。

即使 C 子树中有 10000 个节点，也不需要逐一进行距离计算。

---

## 6.2 回溯到根节点 D

根节点的分割线：

\[
X=6
\]

查询点到分割线的距离：

\[
D_{plane}=|5-6|=1
\]

当前最近距离：

\[
R=\sqrt{10}\approx3.16
\]

由于：

\[
1<3.16
\]

搜索圆与右侧空间存在相交部分。

说明右子树仍然可能存在更近的目标。

**因此必须进入右子树进行查询。**

这一步非常关键。

虽然玩家位于左侧空间，但是距离玩家最近的怪物完全可能位于右侧空间。

---

## 6.3 访问右子树 F

\[
F=(9,6)
\]

计算距离平方：

\[
d^2(Q,F)=(5-9)^2+(3-6)^2
\]

\[
=16+9=25
\]

由于：

\[
25>10
\]

因此不更新最近点。

但仍然需要继续查询 F 的子节点。

因为 F 本身距离较远，不能说明它的所有子节点也距离较远。

由于：

\[
Q_y=3<6
\]

优先访问 E。

---

## 6.4 访问 E 节点

\[
E=(7,3)
\]

计算距离平方：

\[
d^2(Q,E)=(5-7)^2+(3-3)^2
\]

\[
=4
\]

由于：

\[
4<10
\]

更新当前最近点。

```cpp
BestPoint = E;
BestDistanceSq = 4;
```

当前搜索圆半径缩小为：

\[
R=2
\]

**搜索过程中，随着找到越来越近的点，搜索半径会不断缩小，后续剪枝能力也会提高。**

---

## 6.5 回溯到 F，判断是否访问 G

F 的分割线为：

\[
Y=6
\]

玩家到分割线的距离：

\[
|3-6|=3
\]

当前最近距离为：

\[
R=2
\]

由于：

\[
3>2
\]

因此 G 所在的子树可以直接剪枝。

最终查询结果为：

\[
\boxed{E=(7,3)}
\]

最近距离为：

\[
\boxed{2}
\]

整个查询过程中，实际计算了 5 个节点的距离，另外两个节点通过空间关系直接排除。

---

# 七、为什么剪枝算法一定正确？

这是面试中非常容易被追问的问题。

假设当前节点使用 X 轴进行划分，分割线为：

\[
X=S
\]

查询点为：

\[
Q=(Q_x,Q_y)
\]

假设查询点位于分割线左侧，那么右侧任意一点：

\[
P=(P_x,P_y)
\]

都满足：

\[
P_x\geq S
\]

两点之间的欧氏距离为：

\[
d(Q,P)=\sqrt{(P_x-Q_x)^2+(P_y-Q_y)^2}
\]

由于：

\[
(P_y-Q_y)^2\geq0
\]

因此：

\[
d(Q,P)\geq|P_x-Q_x|
\]

进一步得到：

\[
d(Q,P)\geq|S-Q_x|
\]

也就是说：

**查询点到分割面的垂直距离，是查询点到另一侧所有数据点距离的一个下界。**

只要这个下界已经大于当前最近距离，另一侧就不可能存在更近的点。

## 7.1 剪枝公式

设当前划分轴为 Axis。

```cpp
double Diff =
    QueryPoint[Axis] - NodePoint[Axis];
```

判断条件为：

\[
\boxed{Diff^2>BestDistanceSq}
\]

满足条件时，可以剪枝。

```cpp
// 查询点到分割面的距离平方
double PlaneDistanceSq = Diff * Diff;

// 搜索球仍可能触及另一侧空间
if (PlaneDistanceSq <= BestDistanceSq)
{
    Search(FarChild);
}
```

### 为什么使用距离平方？

因为平方根函数在非负区间单调递增。

\[
a<b\Longleftrightarrow a^2<b^2
\]

因此在只需要比较距离大小的时候，可以避免开平方运算。

UE5 中也可以直接使用：

```cpp
FVector::DistSquared(A, B);
```

如果只关心水平距离：

```cpp
FVector::DistSquared2D(A, B);
```

### 为什么这里使用小于等于？

如果两边存在距离完全相同的点，并且需要按照怪物 ID、优先级等规则破除平局，就必须保留等号。

如果只要求返回任意一个最近点，且不关心等距候选，使用严格小于也可以。

---

# 八、KD-Tree 的 C++ 实现

我准备了一份可独立编译运行的 C++17 示例，包含中文注释、建树、最近邻搜索、回溯剪枝、访问过程输出和自动化测试。

**:chatgpt-content-reference{index="8"}[KDTree2D.cpp](sandbox:/mnt/data/KDTree2D.cpp)**

已使用 GCC 编译运行，通过 10 万次与暴力遍历的结果对照测试，覆盖空树、重复坐标和等距候选。该文件使用标准 C++，不依赖 UE。

下面使用 UE5 风格的代码讲解核心实现逻辑。

## 8.1 定义 KD-Tree 节点

```cpp
struct FKDTreeNode
{
    // 当前节点对应的空间位置
    FVector Position;

    // 对应的游戏对象
    TWeakObjectPtr<AActor> Actor;

    // 当前节点使用的划分轴
    // 0 = X
    // 1 = Y
    // 2 = Z
    int32 Axis = 0;

    // 左子树
    FKDTreeNode* Left = nullptr;

    // 右子树
    FKDTreeNode* Right = nullptr;
};
```

这是为了方便理解而使用的节点结构，实际项目中还需要明确节点内存的所有权和释放方式。

## 8.2 构建 KD-Tree

```cpp
FKDTreeNode* BuildKDTree(
    TArray<FKDTreeNode*>& Nodes,
    int32 Start,
    int32 End,
    int32 Depth)
{
    // 左闭右开区间 [Start, End)
    if (Start >= End)
    {
        return nullptr;
    }

    // 三维空间轮流使用 X、Y、Z
    int32 Axis = Depth % 3;

    // 计算中位数下标
    int32 Mid = Start + (End - Start) / 2;

    // 将中位数放到正确的位置
    // 左侧坐标不大于中位数
    // 右侧坐标不小于中位数
    std::nth_element(
        Nodes.GetData() + Start,
        Nodes.GetData() + Mid,
        Nodes.GetData() + End,

        [Axis](const FKDTreeNode* A,
               const FKDTreeNode* B)
        {
            return A->Position[Axis]
                 < B->Position[Axis];
        }
    );

    // 获取当前根节点
    FKDTreeNode* Root = Nodes[Mid];

    Root->Axis = Axis;

    // 递归构建左子树
    Root->Left = BuildKDTree(
        Nodes,
        Start,
        Mid,
        Depth + 1
    );

    // 递归构建右子树
    Root->Right = BuildKDTree(
        Nodes,
        Mid + 1,
        End,
        Depth + 1
    );

    return Root;
}
```

使用 `std::nth_element` 时需要包含 `<algorithm>`。

### 为什么使用 nth_element，而不使用 Sort？

如果直接排序：

```cpp
std::sort(...);
```

需要保证整个数组完全有序。

但是 KD-Tree 构建过程中，我们只关心：

- 中位数的位置。
- 左侧元素不大于中位数。
- 右侧元素不小于中位数。

至于左右两侧内部的具体顺序，并不重要。

因此可以使用 `std::nth_element`，它通常可以在线性时间内完成一次划分。

| 建树方式 | 建树复杂度 |
|---|---|
| 每层递归完整排序 | O(N log² N) |
| 平均线性时间的中位数选择 | 平均 O(N log N) |
| 预排序并维护划分结果，固定维度 | O(N log N) |

---

## 8.3 最近邻查询代码

```cpp
void FindNearest(
    const FKDTreeNode* Node,
    const FVector& QueryPoint,
    const FKDTreeNode*& BestNode,
    double& BestDistanceSq)
{
    // 递归终止条件
    if (Node == nullptr)
    {
        return;
    }

    // =====================================
    // 1. 计算当前节点距离
    // =====================================

    double DistanceSq = FVector::DistSquared(
        QueryPoint,
        Node->Position
    );

    // 更新当前最近目标
    if (Node->Actor.IsValid() &&
        DistanceSq < BestDistanceSq)
    {
        BestDistanceSq = DistanceSq;
        BestNode = Node;
    }

    // =====================================
    // 2. 判断查询点位于分割面的哪一侧
    // =====================================

    int32 Axis = Node->Axis;

    double Diff =
        QueryPoint[Axis]
        - Node->Position[Axis];

    const FKDTreeNode* NearChild;
    const FKDTreeNode* FarChild;

    if (Diff < 0)
    {
        NearChild = Node->Left;
        FarChild = Node->Right;
    }
    else
    {
        NearChild = Node->Right;
        FarChild = Node->Left;
    }

    // =====================================
    // 3. 优先搜索查询点所在的一侧
    // =====================================

    FindNearest(
        NearChild,
        QueryPoint,
        BestNode,
        BestDistanceSq
    );

    // =====================================
    // 4. 回溯和剪枝
    // =====================================

    // 注意，这里的 BestDistanceSq
    // 已经可能被前面的递归搜索更新
    if (Diff * Diff <= BestDistanceSq)
    {
        // 另一侧仍然可能存在更近的点
        FindNearest(
            FarChild,
            QueryPoint,
            BestNode,
            BestDistanceSq
        );
    }
}
```

调用方式：

```cpp
const FKDTreeNode* BestNode = nullptr;

double BestDistanceSq =
    TNumericLimits<double>::Max();

FindNearest(
    Root,
    PlayerLocation,
    BestNode,
    BestDistanceSq
);

if (BestNode)
{
    AActor* Target = BestNode->Actor.Get();
}
```

上述 UE 风格代码用于说明算法，未在 UE 工程中编译。实际接入时需要保证节点地址稳定、坐标数据有效，以及查询期间树结构不会被修改。

## 8.4 整体查询流程

```mermaid
flowchart TD
    A["访问当前节点"] --> B{"节点是否为空"}
    B -->|是| Z["返回父节点"]
    B -->|否| C["计算当前点距离"]
    C --> D{"是否找到更近的有效目标"}
    D -->|是| E["更新最近点和搜索半径"]
    D -->|否| F["判断查询点所在空间"]
    E --> F
    F --> G["递归搜索近侧子树"]
    G --> H["回溯并计算到分割面的距离"]
    H --> I{"分割距离 ≤ 当前最近距离"}
    I -->|是| J["递归搜索远侧子树"]
    I -->|否| K["剪枝，跳过远侧子树"]
    J --> Z
    K --> Z
```

整个算法最核心的代码其实只有下面几行：

```cpp
// 先搜索近侧
Search(NearChild);

// 再判断是否有必要搜索远侧
if (Diff * Diff <= BestDistanceSq)
{
    Search(FarChild);
}
```

---

# 九、KD-Tree 如何进行范围查询？

Range Search，范围查询。

这是游戏战斗系统中非常常见的需求。

例如：

- 玩家释放半径 500 cm 的范围技能。
- Boss 搜索 2000 cm 内所有玩家。
- AI 搜索附近的其他单位。
- 群体系统查找周围邻居。

## 9.1 球形范围查询

假设技能半径为 R。

只需要判断：

\[
\|P-Q\|^2\leq R^2
\]

满足条件的点加入结果集合。

与最近邻查询的主要区别是，范围查询的搜索半径固定，不会随着查询过程而缩小。

```cpp
void RadiusSearch(
    const FKDTreeNode* Node,
    const FVector& Center,
    double RadiusSq,
    TArray<AActor*>& Results)
{
    if (!Node)
    {
        return;
    }

    // 判断当前节点是否在技能范围内
    double DistanceSq = FVector::DistSquared(
        Center,
        Node->Position
    );

    if (DistanceSq <= RadiusSq)
    {
        if (AActor* Actor = Node->Actor.Get())
        {
            Results.Add(Actor);
        }
    }

    int32 Axis = Node->Axis;

    double Diff =
        Center[Axis] - Node->Position[Axis];

    const FKDTreeNode* NearChild =
        Diff < 0 ? Node->Left : Node->Right;

    const FKDTreeNode* FarChild =
        Diff < 0 ? Node->Right : Node->Left;

    // 查询球心所在的一侧
    RadiusSearch(
        NearChild,
        Center,
        RadiusSq,
        Results
    );

    // 查询球与分割面是否相交
    if (Diff * Diff <= RadiusSq)
    {
        RadiusSearch(
            FarChild,
            Center,
            RadiusSq,
            Results
        );
    }
}
```

调用：

```cpp
TArray<AActor*> Enemies;

double Radius = 500.0;

RadiusSearch(
    Root,
    PlayerLocation,
    Radius * Radius,
    Enemies
);
```

## 9.2 矩形范围查询

如果查询区域是一个 AABB（Axis-Aligned Bounding Box，轴对齐包围盒）。

假设当前划分轴为 X，分割位置为 S。

可以直接判断：

```cpp
// 查询范围延伸到了左侧
if (QueryBox.Min.X <= S)
{
    Search(LeftChild);
}

// 查询范围延伸到了右侧
if (QueryBox.Max.X >= S)
{
    Search(RightChild);
}
```

如果额外维护每个子树的包围盒，还可以进行更完整的判断。

| 空间关系 | 处理方式 |
|---|---|
| 子树包围盒与查询区域完全分离 | 直接剪枝 |
| 子树包围盒完全位于查询区域内 | 整体收集符合其他条件的数据 |
| 子树包围盒与查询区域部分相交 | 继续递归检测 |

---

# 十、KD-Tree 如何查找最近的 K 个目标？

KNN（K-Nearest Neighbors，K 近邻查询）。

例如一个技能需要同时攻击距离玩家最近的 5 个怪物。

如果直接调用 5 次最近邻查询，就需要额外处理重复目标，并且可能重复访问大量节点。

更常用的方式是：

**KD-Tree + Max Heap（大顶堆）。**

## 10.1 为什么使用大顶堆？

假设需要查找最近的 3 个目标。

当前已经找到：

| 怪物 | 距离 |
|---|---:|
| A | 2 |
| B | 5 |
| C | 8 |

建立大顶堆：

```mermaid
graph TD
    C["C 距离 8"] --> A["A 距离 2"]
    C --> B["B 距离 5"]
    style C fill:#fef3c7,stroke:#d97706,color:#78350f
```

堆顶是当前候选中最远的目标。

此时，如果找到一个新的怪物 D，距离为 4。

由于：

\[
4<8
\]

因此移除 C，加入 D。

```mermaid
graph TD
    B["B 距离 5"] --> A["A 距离 2"]
    B --> D["D 距离 4"]
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
```

现在最近的 3 个怪物为：

\[
2,\quad4,\quad5
\]

搜索半径由 8 缩小到 5。

## 10.2 核心代码

```cpp
// 伪代码，Heap 为大顶堆

if (Heap.Size() < K)
{
    // 候选数量还不够
    Heap.Push(CurrentPoint);
}
else if (CurrentDistanceSq < Heap.Top().DistanceSq)
{
    // 移除当前最远的候选
    Heap.Pop();

    // 加入更近的目标
    Heap.Push(CurrentPoint);
}
```

剪枝条件：

```cpp
// 候选不足 K 个，必须继续搜索
// 候选已满，则使用第 K 近目标的距离进行剪枝

if (Heap.Size() < K ||
    Diff * Diff <= Heap.Top().DistanceSq)
{
    Search(FarChild);
}
```

## 10.3 三种查询方式总结

| 查询类型 | 搜索半径 | 结果存储 |
|---|---|---|
| 最近邻 NN | 当前最近距离 | 一个目标 |
| K 近邻 KNN | 当前第 K 近目标的距离 | 大顶堆 |
| 半径查询 Radius Search | 固定查询半径 | 数组 |

它们使用的是同一套空间剪枝思想。

---

# 十一、KD-Tree 的高级优化

## 11.1 优化一：选择跨度最大的坐标轴

前面使用：

```cpp
Axis = Depth % 3;
```

这种方式实现简单，但是有明显的问题。

假设一个开放世界游戏中的怪物都分布在地面上。

空间分布如下：

| 坐标轴 | 坐标范围 |
|---|---|
| X | 0～100000 |
| Y | 0～100000 |
| Z | 0～100 |

如果每三层都选择一次 Z 轴划分，可能无法有效地区分不同区域的怪物。

虽然按中位数仍然可以得到节点数量平衡的树，但空间剪枝效果可能较差。

可以选择当前数据跨度最大的坐标轴。

\[
Extent_x=Max_x-Min_x
\]

\[
Extent_y=Max_y-Min_y
\]

\[
Extent_z=Max_z-Min_z
\]

```cpp
FVector Extent = Bounds.Max - Bounds.Min;

int32 Axis = 0;

if (Extent.Y > Extent.X)
{
    Axis = 1;
}

if (Extent.Z > Extent[Axis])
{
    Axis = 2;
}
```

这样能够优先划分空间跨度较大的方向。

也可以使用方差最大的坐标轴。

\[
Variance=\frac{1}{N}
\sum_{i=1}^{N}(x_i-\bar{x})^2
\]

| 划分策略 | 优点 | 缺点 |
|---|---|---|
| 循环坐标轴 | 简单、开销小 | 不考虑数据分布 |
| 最大跨度轴 | 适应狭长空间 | 容易受极端点影响 |
| 最大方差轴 | 考虑整体数据分布 | 计算成本增加 |
| SAH 表面积启发式 | 适合几何体射线查询优化 | 构建成本较高 |

---

## 11.2 优化二：使用子树 AABB 进行剪枝

这是非常值得重点掌握的优化，也可以和之前学习的 BVH 联系起来。

普通 KD-Tree 使用查询点到分割面的距离作为下界。

但是分割面距离只考虑一个维度的信息。

如果为每个子树额外保存一个 AABB：

```cpp
struct FKDTreeNode
{
    FVector Position;

    // 当前子树所有点的包围盒
    FBox Bounds;

    int32 Axis;

    FKDTreeNode* Left;
    FKDTreeNode* Right;
};
```

那么就可以计算查询点到整个子树包围盒的最短距离。

### 点到 AABB 最短距离的计算

对于每一个坐标轴：

\[
d_i=\max(Min_i-Q_i,\ 0,\ Q_i-Max_i)
\]

最终距离平方：

\[
\boxed{D^2=d_x^2+d_y^2+d_z^2}
\]

对应代码：

```cpp
double DistanceSqToAABB(
    const FVector& Point,
    const FBox& Box)
{
    double DistanceSq = 0.0;

    for (int32 Axis = 0; Axis < 3; ++Axis)
    {
        double Value = Point[Axis];

        if (Value < Box.Min[Axis])
        {
            double Diff = Box.Min[Axis] - Value;

            DistanceSq += Diff * Diff;
        }
        else if (Value > Box.Max[Axis])
        {
            double Diff = Value - Box.Max[Axis];

            DistanceSq += Diff * Diff;
        }

        // 当前坐标位于盒子内部时
        // 该轴距离为 0
    }

    return DistanceSq;
}
```

使用方式：

```cpp
// 如果整个子树的包围盒都太远
// 直接跳过整个子树

if (DistanceSqToAABB(
        QueryPoint,
        Node->Bounds) > BestDistanceSq)
{
    return;
}
```

### 为什么这种方式更有效？

假设：

- 查询点为 `(5, 5)`。
- 分割线为 `X = 6`。
- 当前最近距离为 3。
- 右子树所有点都集中在 `(10, 20)` 附近。

普通分割面判断：

\[
|5-6|=1<3
\]

需要进入右子树。

如果右子树的最小坐标为 `(10,20)`，使用 AABB 判断：

\[
D^2=(10-5)^2+(20-5)^2
\]

\[
=250>9
\]

因此可以直接剪枝。

包围盒能够提供更紧的距离下界，这是 KD-Tree 中常见的查询优化。[cs.princeton.edu](https://www.cs.princeton.edu/courses/archive/spring23/cos226/lectures/study/99GeometricSearch.html?utm_source=chatgpt.com)

代价是增加节点内存、建树成本和每次判断的计算量。

---

## 11.3 优化三：叶节点存储多个对象

假设有 100 万个点。

如果每个节点只存储一个点，会产生大量树节点访问和递归调用。

可以设置叶节点容量：

```cpp
constexpr int32 LeafSize = 16;
```

在构建过程中：

```cpp
if (PointCount <= LeafSize)
{
    // 不再继续划分

    Node->bIsLeaf = true;
    Node->StartIndex = Start;
    Node->PointCount = PointCount;

    return Node;
}
```

查询到叶节点后：

```cpp
for (int32 i = Start; i < End; ++i)
{
    // 在小规模连续数组中暴力计算距离
    CheckDistance(Points[i]);
}
```

优点：

- 减少树的高度。
- 减少递归调用。
- 减少指针跳转。
- 提高 CPU Cache（高速缓存）命中率。
- 方便进行 SIMD（单指令多数据）优化。

实际工程可以从 8、16、32 等容量开始进行性能测试，根据数据分布和硬件确定合适的数值。

---

## 11.4 优化四：使用连续数组代替指针树

传统写法：

```cpp
struct FNode
{
    FNode* Left;
    FNode* Right;
};
```

如果每个节点都单独进行内存分配，可能出现：

- 内存碎片。
- Cache Miss（缓存未命中）。
- 大量内存申请和释放。
- CPU 预取效果较差。

工程中可以使用数组和下标。

```cpp
struct FNode
{
    FVector Position;

    int32 LeftIndex = INDEX_NONE;
    int32 RightIndex = INDEX_NONE;

    uint8 Axis = 0;
};

TArray<FNode> Nodes;
```

还可以使用隐式树结构。

例如一个数组区间：

```cpp
[Start, End)
```

则：

```cpp
// 当前节点
Mid = Start + (End - Start) / 2;

// 左子树
[Start, Mid)

// 右子树
[Mid + 1, End)
```

通过数组区间直接计算子树的位置，甚至不需要显式存储左右子节点下标。

前面提供的 C++ 示例采用的就是这种实现。

---

# 十二、KD-Tree 的插入、删除与动态更新

## 12.1 插入操作

假设需要插入一个新点。

从根节点开始，根据当前节点的划分轴判断进入哪个子树。

```cpp
void Insert(
    FKDTreeNode*& Node,
    FKDTreeNode* NewNode,
    int32 Depth)
{
    if (!Node)
    {
        Node = NewNode;

        Node->Axis = Depth % 3;

        return;
    }

    int32 Axis = Node->Axis;

    if (NewNode->Position[Axis] <
        Node->Position[Axis])
    {
        Insert(
            Node->Left,
            NewNode,
            Depth + 1
        );
    }
    else
    {
        Insert(
            Node->Right,
            NewNode,
            Depth + 1
        );
    }
}
```

平衡情况下，插入时间复杂度通常为：

\[
O(\log N)
\]

但连续插入分布不好的数据可能造成树退化。

---

## 12.2 为什么 KD-Tree 不适合大量动态物体？

假设根节点分割位置为：

\[
X=50
\]

原本有一个怪物：

\[
A=(20,10)
\]

因此它位于左子树。

现在怪物移动到：

\[
A=(80,10)
\]

按照空间划分规则，它应该进入右子树。

如果仅仅修改：

```cpp
Node->Position = NewPosition;
```

就可能破坏原本的空间划分关系。

后续查询时，算法可能认为左子树不需要访问，最终导致这个怪物被漏掉。

**这是一个正确性问题，同时也会影响性能。**

尤其当移动的是内部节点时，其分割面也可能发生变化，影响整个子树。

## 12.3 常见动态更新方案

| 方案 | 原理 | 适用场景 |
|---|---|---|
| 删除后重新插入 | 恢复空间划分关系 | 少量对象移动 |
| 局部重建 | 重建失衡或变化较大的子树 | 局部频繁变化 |
| 定期整体重建 | 根据所有最新位置重新建树 | 批量更新 |
| 双缓冲 KD-Tree | 一棵用于查询，另一棵后台构建 | 多线程场景 |
| 静态与动态对象分离 | 静态使用 KD-Tree，动态使用其他结构 | 大型游戏场景 |

### 双缓冲方案

```mermaid
flowchart TD
    A["游戏线程收集位置快照"] --> B["工作线程构建 KD-Tree B"]
    C["游戏线程使用 KD-Tree A 查询"] --> D["等待安全交换时机"]
    B --> D
    D --> E["交换 A 与 B"]
    E --> F["使用新树进行查询"]
    E --> G["旧树等待所有读取结束后复用"]
    G --> A
```

使用这种方案时，需要考虑：

- 工作线程使用纯数据快照。
- 避免工作线程随意读取 UObject。
- 树交换期间保证并发访问安全。
- 查询时处理坐标快照滞后。
- 目标使用前再次验证对象和当前位置。

如果允许使用旧快照进行候选筛选，可以根据最大移动速度扩大查询范围。

例如最大移动速度为：

\[
V=1000\ cm/s
\]

快照滞后：

\[
\Delta t=0.1s
\]

那么最大位置偏差为：

\[
D=V\Delta t=100\ cm
\]

原本查询半径 500 cm，可以先使用 600 cm 搜索候选，再基于当前位置进行精确判断。

这个方法的前提是移动速度确实受到限制。如果存在瞬移、传送或高速突进，需要额外处理。

---

# 十三、KD-Tree、BVH、四叉树、八叉树有什么区别？

这部分建议和之前学习的 BVH、Dynamic AABB Tree 放在一起理解。

## 13.1 核心区别

| 对比项 | KD-Tree | BVH | 四叉树 | 八叉树 |
|---|---|---|---|---|
| 中文名称 | K 维树 | 包围体层次结构 | 四叉空间树 | 八叉空间树 |
| 划分对象 | 空间 | 物体集合 | 二维空间 | 三维空间 |
| 子节点数量 | 2 | 常见为 2，也有多叉 | 最多 4 | 最多 8 |
| 划分位置 | 可动态选择 | 根据物体分组决定 | 通常中心等分 | 通常中心等分 |
| 子空间重叠 | 基本单元内部不重叠 | 包围体可以重叠 | 标准实现不重叠 | 标准实现不重叠 |
| 适合点数据 | 很适合 | 适合 | 适合 | 适合 |
| 适合带体积物体 | 需要额外处理 | 很适合 | 适合 | 适合 |
| 最近邻搜索 | 很适合 | 可以实现 | 可以实现 | 可以实现 |
| 动态更新 | 相对麻烦 | 动态版本较方便 | 较方便 | 较方便 |
| 典型用途 | 最近邻、特征匹配 | 碰撞、射线检测 | 地面场景管理 | 三维场景管理 |

## 13.2 KD-Tree 和 BVH 的本质区别

### KD-Tree：划分空间

假设有一个空间，存在 A、B、C、D 四个物体。

KD-Tree 先选择一个分割平面，把空间分成两部分。

```mermaid
graph TD
    A["整个空间"] --> B["X < 50 的空间"]
    A --> C["X ≥ 50 的空间"]
    B --> D["Y < 30"]
    B --> E["Y ≥ 30"]
    C --> F["Y < 70"]
    C --> G["Y ≥ 70"]
```

如果一个三角形跨越分割面，在经典光线追踪 KD-Tree 中，它可能同时被引用在两个子空间中。

### BVH：划分物体集合

BVH 将物体进行分组，然后对每一组物体构建包围盒。

```mermaid
graph TD
    Root["包围全部物体的 AABB"]
    Root --> L["包围 A、B 的 AABB"]
    Root --> R["包围 C、D 的 AABB"]
    L --> A["物体 A"]
    L --> B["物体 B"]
    R --> C["物体 C"]
    R --> D["物体 D"]
```

BVH 的左右子树包围盒可以发生重叠。

经典物体划分 BVH 中，一个几何体通常只归属于一个子树。空间划分 KD-Tree 则可能需要重复引用跨越分割面的几何体。[pbr-book.org](https://pbr-book.org/3ed-2018/Primitives_and_Intersection_Acceleration/Kd-Tree_Accelerator?utm_source=chatgpt.com)

一句话记忆：

> KD-Tree 重点考虑如何切割空间，BVH 重点考虑如何组织物体并包围它们。

---

## 13.3 KD-Tree 和 Dynamic AABB Tree 的区别

Dynamic AABB Tree（动态轴对齐包围盒树）属于动态 BVH 的一种典型形式。

| 对比项 | KD-Tree | Dynamic AABB Tree |
|---|---|---|
| 主要存储数据 | 点、空间划分信息 | 物体包围盒 |
| 空间组织方式 | 分割面 | 层次包围盒 |
| 物体移动 | 可能需要重新插入或重建 | 更新包围盒、重新插入 |
| 树结构维护 | 通常依赖重建或专门的平衡算法 | 可进行局部旋转与重组 |
| 最近点查询 | 擅长 | 可以实现 |
| 碰撞粗检测 | 可以用于特定场景 | 非常适合 |
| 物体尺寸差异较大 | 需要专门处理 | 适配较自然 |

例如 Box2D 的 Dynamic Tree 使用二叉 AABB 树来管理几何对象，并提供代理创建、移动、重叠和射线查询等操作。[box2d.org](https://box2d.org/documentation/group__tree.html?utm_source=chatgpt.com)

---

# 十四、KD-Tree 在 UE5 动作游戏中的实际应用

## 14.1 自动索敌系统

假设设计一个类似鸣潮的动作游戏自动锁敌系统。

玩家释放技能时，需要根据以下条件选择目标：

- 距离。
- 玩家朝向。
- 摄像机朝向。
- 目标是否存活。
- 是否为敌对阵营。
- 是否被障碍物遮挡。
- 是否可被锁定。
- 当前目标锁定优先级。

可以设计如下流程。

```mermaid
flowchart TD
    A["玩家释放技能"] --> B["空间结构查询附近候选"]
    B --> C["阵营、死亡、无敌状态过滤"]
    C --> D["攻击范围与高度差检测"]
    D --> E["方向与视角筛选"]
    E --> F["按距离和角度综合评分"]
    F --> G["按优先级进行遮挡检测"]
    G --> H{"存在有效目标"}
    H -->|是| I["锁定目标"]
    H -->|否| J["执行无目标攻击"]
```

假设使用一个简单的评分公式：

\[
Score=
W_d\left(1-\frac{Distance}{MaxDistance}\right)
+W_a(Forward\cdot Direction)
\]

代码：

```cpp
// 玩家指向敌人的方向
FVector ToEnemy =
    EnemyLocation - PlayerLocation;

// 目标距离
double Distance = ToEnemy.Size();

// 归一化方向
FVector Direction = ToEnemy.GetSafeNormal();

// 与摄像机前方的夹角余弦
double Dot = FVector::DotProduct(
    CameraForward,
    Direction
);

// 距离评分
double DistanceScore =
    1.0 - Distance / MaxDistance;

// 综合评分
double Score =
    DistanceScore * 0.6 +
    Dot * 0.4;
```

这里需要注意一个容易犯的设计错误。

如果先用 KD-Tree 找到最近的一个敌人，然后判断它是否在摄像机前面，一旦判断失败就返回空，那么可能漏掉稍远但完全符合条件的目标。

更合理的方案是：

- 使用范围查询获得所有候选。
- 在搜索过程中加入有效性过滤。
- 或者使用经过验证的候选扩展策略。

尤其当最终评分同时考虑距离和角度时，单纯查找最近 K 个目标不一定能保证得到全局评分最高的目标。

---

## 14.2 技能范围攻击检测

假设角色释放一个半径 500 cm 的范围技能。

KD-Tree 存储的是怪物中心点。

现在存在一个大型 Boss：

- Boss 中心距离玩家 700 cm。
- Boss 碰撞体半径 300 cm。
- 技能半径 500 cm。

如果只进行中心点查询：

\[
700>500
\]

Boss 会被排除。

但根据两个球体是否相交的判断：

\[
700<500+300
\]

实际上技能能够命中 Boss。

因此，**基于中心点的 KD-Tree 查询可能漏掉具有较大体积的目标。**

可以采用以下方案：

1. 根据目标最大碰撞半径扩大初步查询范围。
2. 在子树中维护包含物体实际体积的包围盒。
3. 使用 BVH 或物理引擎的空间查询结构。
4. 对候选目标进行精确的碰撞检测。

在 UE5 项目中，普通技能碰撞查询通常可以优先考虑：

```cpp
OverlapMultiByObjectType()
```

```cpp
SphereTraceMulti()
```

```cpp
SweepMultiByChannel()
```

KD-Tree 更适合作为特定数据集的空间查询工具。

---

## 14.3 Motion Matching（运动匹配）

**这是 KD-Tree 在 UE5 动画系统中非常值得掌握的应用。**

UE5 Pose Search 插件中确实提供了 `FKDTree`，并且存在 `EPoseSearchMode::PCAKDTree` 搜索模式。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/PoseSearch/FKDTree?utm_source=chatgpt.com)

### 为什么动画系统需要 KD-Tree？

假设动画数据库包含：

- 走路。
- 跑步。
- 急停。
- 转身。
- 冲刺。
- 起步。
- 侧移。

整个动画数据库存在 100000 个采样姿势。

每一个姿势都可以提取出一个特征向量。

例如：

```cpp
struct FPoseFeature
{
    // 左脚位置
    FVector LeftFootPosition;

    // 右脚位置
    FVector RightFootPosition;

    // 左脚速度
    FVector LeftFootVelocity;

    // 右脚速度
    FVector RightFootVelocity;

    // 角色运动速度
    FVector RootVelocity;

    // 未来轨迹采样点
    FVector FutureTrajectory[3];
};
```

这些特征可以展开成一个多维向量。

\[
P=(x_1,x_2,x_3,\ldots,x_{24})
\]

当前角色的运动状态和期望轨迹也组成一个查询向量：

\[
Q=(q_1,q_2,q_3,\ldots,q_{24})
\]

然后计算它们的匹配代价，例如：

\[
Cost(P,Q)=
\sum_{i=1}^{K}w_i(P_i-Q_i)^2
\]

代价越小，说明动画姿势越匹配当前需求。

### Motion Matching 查询流程

```mermaid
flowchart TD
    A["动画资源数据库"] --> B["采样动画姿势"]
    B --> C["提取骨骼、速度、轨迹特征"]
    C --> D["特征预处理与 PCA 降维"]
    D --> E["构建 KD-Tree"]

    F["当前角色姿势"] --> H["生成查询特征向量"]
    G["未来运动轨迹"] --> H
    H --> I["投影到相同 PCA 空间"]
    I --> J["KD-Tree 搜索候选姿势"]
    E --> J
    J --> K["进一步计算匹配代价"]
    K --> L["选择动画姿势并进行过渡"]
```

这里涉及另一个重要知识点。

### 为什么需要 PCA 降维？

PCA（Principal Component Analysis，主成分分析）。

动画特征可能达到几十维甚至上百维，而 KD-Tree 在高维空间中的剪枝效率会明显下降。

因此可以将原始动画特征投影到较低维的主成分空间，然后构建 KD-Tree，加速候选搜索。

这也是 UE5 中 `PCAKDTree` 模式的核心思路。

需要注意，降维可能损失部分信息，因此低维空间中最接近的姿势不一定是原始完整特征空间中的最优姿势。候选数量、降维维度和最终评分需要综合调整。

---

# 十五、KD-Tree 的缺点：维度灾难

Curse of Dimensionality，维度灾难。

这是 KD-Tree 面试中的另一个重点。

## 15.1 为什么维度越高，查询效率越低？

假设每个维度都划分成两个部分。

| 维度 | 完成每个维度一次二分后的空间区域数量 |
|---|---:|
| 1 维 | 2 |
| 2 维 | 4 |
| 3 维 | 8 |
| 10 维 | 1024 |
| 20 维 | 1048576 |
| 30 维 | 1073741824 |

区域数量按照：

\[
2^K
\]

快速增长。

对于固定数量的数据点，随着维度提高，空间中的数据可能变得越来越稀疏。

同时，在许多高维数据分布中：

- 最近邻距离和普通点距离之间的相对差异减小。
- 单个分割面提供的距离下界相对较弱。
- 搜索球可能与大量子空间相交。
- 回溯次数增加。
- 大量子树无法被剪枝。

最终查询可能接近暴力遍历。

甚至由于树结构访问带来的额外成本，比连续数组遍历更慢。

SciPy 的 KDTree 文档也特别提醒，高维情况下 KD-Tree 可能无法显著优于暴力搜索，20 维就可能开始出现这种现象。这个数字并非固定的失效阈值，实际效果与数据分布和内在维度有关。[SciPy v1.18.0 Manual](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.KDTree.html?utm_source=chatgpt.com)

## 15.2 常见解决方案

| 方案 | 作用 |
|---|---|
| PCA | 降低数据维度 |
| 特征筛选 | 删除无关或冗余维度 |
| Approximate NN | 通过近似搜索减少访问量 |
| HNSW | 基于图结构进行近似最近邻搜索 |
| SIMD 暴力遍历 | 对连续数组并行计算距离 |
| GPU 并行计算 | 适合大规模批量距离计算 |

---

# 十六、KD-Tree 时间复杂度总结

设：

- N 为数据点数量。
- D 为空间维度。
- M 为查询返回的结果数量。

以下复杂度主要针对固定维度的经典 KD-Tree。

| 操作 | 常见复杂度 | 最坏情况或说明 |
|---|---|---|
| 构建 | O(N log N) | 取决于中位数选择方法 |
| 每层完整排序建树 | O(N log² N) | 可通过选择算法优化 |
| 存储空间 | O(N) | 固定维度 |
| 精确点查找 | O(log N) | 退化树可达 O(N) |
| 插入 | O(log N) | O(N) |
| 最近邻查询 | 低维良好分布下通常接近 O(log N) | O(N) |
| 半径查询 | 与半径、数据分布、输出量有关 | O(N) |
| 二维正交范围查询 | 经典平衡树 O(√N + M) | 固定循环划分等标准假设 |
| D 维正交范围查询 | O(N^(1-1/D) + M) | 经典平衡树理论界 |

最近邻查询即使在平衡树中，也可能需要访问几乎所有节点。正交范围查询的复杂度界不能直接套用到球形范围查询中。[cs.umd.edu](https://www.cs.umd.edu/class/spring2021/cmsc420-0101/Lects/lect13-kd-query.pdf?utm_source=chatgpt.com#page=6)

另外，每次完整的 D 维距离计算本身需要 O(D) 的计算量，高维场景还需要将该成本考虑进去。

---

# 十七、UE5 游戏开发中应该如何选择空间加速结构？

结合大型动作游戏客户端开发，可以按照下表进行初步选型。

| 实际需求 | 优先考虑的数据结构 |
|---|---|
| 静态场景最近点查询 | KD-Tree |
| 最近的导航采样点 | KD-Tree |
| 最近的掩体点 | KD-Tree |
| 动画姿势匹配 | PCA + KD-Tree |
| 大量动态怪物邻域查询 | Spatial Hash（空间哈希）、均匀网格 |
| 大量动态刚体碰撞 | Dynamic AABB Tree |
| 静态三角形网格碰撞 | BVH |
| 高速武器攻击检测 | Sweep + 物理空间加速结构 |
| 地面大规模单位管理 | 四叉树、空间哈希 |
| 三维场景空间管理 | 八叉树、BVH |
| 大量尺寸差异明显的物体 | BVH、动态 AABB 树 |
| 高维向量近似查询 | HNSW 等近似搜索结构 |

## 一个常见的面试场景

**面试官：场景中有 10000 个不断移动的怪物，需要每帧查询附近的怪物，你会使用 KD-Tree 吗？**

参考回答：

我会先分析怪物的移动频率、分布密度、查询半径、物体尺寸和查询次数。

如果所有怪物都在频繁移动，并且查询主要是固定半径的邻域查询，我会优先考虑均匀网格或者空间哈希，因为它们可以通过更新对象所在的格子来维护空间关系，更新成本比较容易控制。

如果对象尺寸差异较大，并且需要支持碰撞检测和射线查询，可以考虑动态 AABB 树。

如果数据基本静态，需要进行大量精确最近邻查询，那么 KD-Tree 是比较合适的选择。

最后需要通过 Unreal Insights 或专项性能测试，比较建树、更新、查询、内存占用和多线程同步的整体成本。

---

# 十八、KD-Tree 高频面试题及答案

## 1. KD-Tree 和普通二叉搜索树有什么区别？★★★★★

普通二叉搜索树通常围绕一个排序键组织数据。

KD-Tree 支持多维数据，每个节点选择一个坐标轴进行划分。不同层可以使用不同坐标轴，从而递归划分多维空间。

最近邻查询还需要进行回溯和空间剪枝。

---

## 2. 为什么 KD-Tree 要使用中位数划分？★★★★★

为了让左右子树的数据数量尽可能接近，控制树高，减少退化为链表的概率。

但节点数量平衡不代表空间划分一定合理，因此还需要考虑坐标轴选择和数据分布。

---

## 3. KD-Tree 最近邻查询为什么要回溯？★★★★★

因为距离查询点最近的目标可能位于分割面的另一侧。

搜索到叶节点后，需要比较查询点到分割面的距离与当前最近距离，判断另一侧是否可能存在更近目标。

---

## 4. KD-Tree 剪枝的数学依据是什么？★★★★★

查询点到分割面的垂直距离，是查询点到另一侧所有数据点距离的下界。

如果该下界大于当前最近距离，就可以直接排除整个远侧子树。

核心判断：

```cpp
if (Diff * Diff > BestDistanceSq)
{
    // 剪枝
}
```

---

## 5. KD-Tree 查询一定是 O(log N) 吗？★★★★★

不一定。

即使树本身是平衡的，最近邻查询也可能由于大量空间需要回溯而退化到 O(N)。

例如查询点位于一个圆的中心，大量数据点均匀分布在圆周上，各点到查询点的距离几乎相同，就可能导致剪枝效果很差。

---

## 6. KD-Tree 为什么不适合大量动态对象？★★★★★

对象移动可能破坏原来的空间划分关系，需要重新插入或重新构建部分树结构。

频繁更新还可能导致树失衡，增加维护开销。

可以使用局部重建、双缓冲整体重建，或者针对动态对象选择空间哈希、动态 AABB 树。

---

## 7. 如何使用 KD-Tree 查找最近的 K 个目标？★★★★★

维护一个容量为 K 的大顶堆。

堆顶保存当前候选中最远的目标。

当发现更近的目标时，移除堆顶并加入新目标。

候选达到 K 个后，使用堆顶距离作为搜索半径进行剪枝。

---

## 8. KD-Tree 和 BVH 有什么区别？★★★★★

KD-Tree 递归划分空间，BVH 递归组织物体集合并构造层次包围盒。

KD-Tree 擅长低维点数据的最近邻查询。

BVH 对带体积的几何体、三角形网格、碰撞检测和射线求交具有较好的适应性。

---

## 9. KD-Tree 如何防止相同坐标导致树退化？★★★★

可以采用：

- 按中位数下标划分。
- 坐标相同时使用唯一 ID 作为次级排序键。
- 使用叶节点桶存储重复坐标。
- 选择其他具有有效跨度的坐标轴。

如果相同坐标的数据被分配到分割面两侧，查询时也必须正确处理边界相等的情况。

---

## 10. UE5 Motion Matching 为什么使用 KD-Tree？★★★★★

Motion Matching 需要从大量动画采样姿势中查找与当前角色姿势和未来运动轨迹匹配的数据。

可以将动画姿势转换成多维特征向量，经过 PCA 降维后构建 KD-Tree，加速候选姿势搜索，再结合具体匹配代价选择最终动画。

---

# 十九、最终总结

KD-Tree 最重要的知识可以归纳为以下六点。

| 核心知识 | 需要掌握的内容 |
|---|---|
| 空间划分 | 每个节点选择一个坐标轴，将空间划分成两部分 |
| 树的构建 | 选择中位数，递归构建平衡二叉树 |
| 最近邻查询 | 优先搜索查询点所在的子空间 |
| 回溯 | 判断另一侧是否可能存在更近的目标 |
| 剪枝 | 利用分割面或包围盒距离下界排除整个子树 |
| 工程优化 | 连续数组、叶节点桶、AABB 剪枝、动态更新、降维 |

**面试时最值得记住的三行代码：**

```cpp
// 1. 优先搜索近侧子空间
Search(NearChild);

// 2. 判断搜索球是否可能触及远侧空间
if (Diff * Diff <= BestDistanceSq)
{
    // 3. 必要时搜索远侧子空间
    Search(FarChild);
}
```

从游戏引擎底层的角度来看，KD-Tree、BVH、四叉树、八叉树、Dynamic AABB Tree 都有一个共同的优化思想：

**通过层次化的空间组织，利用低成本的空间判断，提前排除大量不需要进行精确计算的对象。**
