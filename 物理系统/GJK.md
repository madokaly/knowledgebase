# GJK 碰撞检测算法详解

GJK（Gilbert–Johnson–Keerthi Algorithm）是游戏物理引擎中非常重要的**凸体碰撞检测与距离计算算法**。

结合你之前学习的 **BVH、Dynamic AABB Tree、EPA、UE5 Chaos 物理系统**，GJK 是理解物理引擎窄相碰撞检测的核心算法之一。

对于 UE5 动作游戏客户端开发面试，建议重点掌握以下知识点。

| 知识点 | 重要程度 |
|---|---|
| GJK 的核心思想 | ★★★★★ |
| Minkowski Difference（闵可夫斯基差） | ★★★★★ |
| Support Function（支撑函数） | ★★★★★ |
| Simplex（单纯形） | ★★★★★ |
| GJK 如何确定下一次搜索方向 | ★★★★★ |
| GJK 如何判断两个物体不相交 | ★★★★★ |
| GJK 与 EPA 的关系 | ★★★★★ |
| 三维空间中的 GJK | ★★★★ |
| GJK 最近距离计算 | ★★★★ |
| GJK 性能优化与数值稳定性 | ★★★★ |
| UE5 Chaos 中的 GJK | ★★★★ |

---

# 一、GJK 在物理引擎中的位置

假设我们正在开发一款类似《鸣潮》的动作游戏。

玩家挥舞长剑攻击怪物，场景中存在大量怪物、建筑物、地形和其他碰撞体。

物理引擎通常会经过以下几个阶段。

```mermaid
flowchart TD
    A[场景中的所有碰撞体] --> B[粗略检测 Broad Phase]
    B --> C[BVH / Dynamic AABB Tree]
    C --> D[筛选可能碰撞的物体对]
    D --> E[精确检测 Narrow Phase]
    E --> F[GJK / SAT / 特定形状算法]
    F --> G{是否发生碰撞}
    G -->|没有碰撞| H[结束或计算最近距离]
    G -->|发生穿透| I[EPA 等穿透求解算法]
    I --> J[穿透深度与碰撞法线]
    J --> K[生成接触点]
    K --> L[碰撞响应与约束求解]
```

这是典型的物理模拟流程。游戏中的攻击查询可以在得到命中结果后直接进入伤害逻辑，无须执行物理约束求解。

| 算法 | 中文解释 | 主要作用 |
|---|---|---|
| AABB | 轴对齐包围盒 | 快速排除不可能碰撞的物体 |
| BVH | 层次包围体结构 | 加速空间查询 |
| Dynamic AABB Tree | 动态包围盒树 | 管理动态物体 |
| SAT | 分离轴定理 | 判断凸体是否相交 |
| **GJK** | 凸体距离与相交检测算法 | 判断相交、计算最近距离 |
| **EPA** | 扩展多面体算法 | 计算穿透深度与法线 |
| CCD | 连续碰撞检测 | 解决高速运动穿透问题 |

可以先这样记忆。

- **BVH** 负责找到可能相撞的物体。
- **GJK** 负责判断两个凸体是否相撞，以及相距多远。
- **EPA** 负责求解已经相交的凸体穿透了多深、沿哪个方向分离。

---

# 二、GJK 到底解决了什么问题

假设存在两个形状完全不同的物体。

- 物体 A 是一个旋转的长方体。
- 物体 B 是一个胶囊体。

现在需要判断两个物体是否发生碰撞。

如果针对每一种形状组合单独编写算法，就需要处理大量情况。

| 物体 A | 物体 B |
|---|---|
| Sphere 球体 | Sphere 球体 |
| Sphere 球体 | Box 盒体 |
| Sphere 球体 | Capsule 胶囊体 |
| Box 盒体 | Capsule 胶囊体 |
| Box 盒体 | Convex 凸包 |
| Capsule 胶囊体 | Convex 凸包 |
| Convex 凸包 | Convex 凸包 |

随着碰撞体类型增加，组合数量也会增加。

GJK 提供了一套通用的凸体检测方法。

**只要一个凸体能够提供指定方向上的最远点，就可以参与 GJK 检测。**

这也是 GJK 非常强大的地方。

## 2.1 GJK 支持哪些形状

| 碰撞形状 | 是否支持 |
|---|---|
| Sphere（球体） | ✅ |
| Box（盒体） | ✅ |
| OBB（有向包围盒） | ✅ |
| Capsule（胶囊体） | ✅ |
| Cylinder（圆柱体） | ✅ |
| Convex Hull（凸包） | ✅ |
| Triangle（三角形） | ✅ |
| 凹多边形 | ❌ 需要额外处理 |
| 整个凹形三角网格 | ❌ 需要额外处理 |

## 2.2 什么是凸体

凸体（Convex Shape）具有一个非常重要的性质。

**任意选择物体内部的两个点，将它们连接起来，整条线段都在物体内部或边界上。**

例如球体、长方体、胶囊体都属于凸体。

而 U 型建筑、月牙形物体、带有凹槽的模型可能属于凹体。

对于凹体，一般采用以下方式处理。

```mermaid
flowchart TD
    A[复杂凹形物体] --> B[凸分解 Convex Decomposition]
    A --> C[三角网格与 BVH]
    B --> D[多个独立凸包]
    C --> E[候选三角形]
    D --> F[分别进行凸体碰撞检测]
    E --> F
```

为什么 GJK 要求凸体，后面讲完闵可夫斯基差和单纯形就很容易理解了。

---

# 三、GJK 核心思想

GJK 最重要的思想只有一句话。

> 将两个凸体是否相交的问题，转化为一个新的凸体是否包含坐标原点的问题。

这个新凸体就叫作 **Minkowski Difference（闵可夫斯基差）**。

假设存在两个凸体 A 和 B。

将 A 中的每一个点，分别减去 B 中的每一个点，就可以得到一个新的集合。

数学表达式为：

\[
\boxed{
M=A-B=\{a-b\mid a\in A,b\in B\}
}
\]

这里的减法是向量减法。

GJK 的核心判断条件为：

\[
\boxed{
A\cap B\neq\varnothing
\iff
(0,0,0)\in A-B
}
\]

也就是说，只要判断闵可夫斯基差是否包含原点，就可以判断两个物体是否相交。

---

# 四、Minkowski Difference（闵可夫斯基差）

这是理解 GJK 的第一道难关。

我们从最简单的一维空间开始。

## 4.1 一维空间中的闵可夫斯基差

假设有两条线段。

\[
A=[1,4]
\]

\[
B=[3,6]
\]

两条线段存在重叠区域。

\[
A\cap B=[3,4]
\]

计算它们的闵可夫斯基差。

最小值为：

\[
1-6=-5
\]

最大值为：

\[
4-3=1
\]

因此：

\[
A-B=[-5,1]
\]

可以发现：

\[
0\in[-5,1]
\]

说明两个物体相交。

---

再看另外一种情况。

\[
A=[1,4]
\]

\[
B=[6,9]
\]

计算闵可夫斯基差。

\[
A-B=[1-9,4-6]
\]

\[
A-B=[-8,-2]
\]

此时：

\[
0\notin[-8,-2]
\]

说明两个物体没有相交。

而且还能发现一个非常有意思的规律。

**原点到闵可夫斯基差的最近距离，恰好就是两个物体之间的最近距离。**

上面的例子中，原点距离区间最近的点是 -2，因此距离为 2。

原始物体之间的距离也是：

\[
6-4=2
\]

这就是 GJK 可以同时用于碰撞检测和距离计算的数学基础。

---

## 4.2 二维空间中的闵可夫斯基差

假设存在两个矩形。

矩形 A 的范围为：

\[
A=[-1,1]\times[-1,1]
\]

矩形 B 的范围为：

\[
B=[0,2]\times[-1,1]
\]

分别计算 X 轴和 Y 轴上的范围。

### X 轴

\[
[-1-2,\ 1-0]=[-3,1]
\]

### Y 轴

\[
[-1-1,\ 1-(-1)]=[-2,2]
\]

最终得到：

\[
M=[-3,1]\times[-2,2]
\]

原点位于这个矩形内部，因此 A 和 B 相交。

下面的交互图可以切换 GJK 的前三次支撑点采样过程。重点观察左侧两个原始物体上的点，如何通过相减得到右侧单纯形的顶点。







---

## 4.3 为什么包含原点就说明发生碰撞

假设两个物体 A 和 B 发生了碰撞。

那么它们一定存在一个公共点 P。

\[
P\in A
\]

\[
P\in B
\]

根据闵可夫斯基差的定义：

\[
P-P=(0,0,0)
\]

因此原点一定属于闵可夫斯基差。

反过来也成立。

如果：

\[
a-b=0
\]

那么：

\[
a=b
\]

说明 A 和 B 中至少存在一个位置完全相同的点。

因此两个物体一定相交或接触。

**这个证明就是整个 GJK 算法成立的数学依据。**

---

## 4.4 为什么不直接生成闵可夫斯基差

假设存在两个复杂凸包。

- 凸包 A 有 1000 个顶点。
- 凸包 B 有 1000 个顶点。

如果直接将所有顶点两两相减，就会产生：

\[
1000\times1000=1000000
\]

一百万个候选点。

之后还需要构建这些点的凸包，再判断原点是否在凸包内部。

朴素枚举的计算量为：

\[
O(NM)
\]

实际游戏中，每帧可能存在大量碰撞物体对，显然不能轻易承担这样的开销。

GJK 的解决方式非常巧妙。

**无需构建完整的闵可夫斯基差，只需要根据当前搜索方向，计算其中的一个最远点。**

这就引出了第二个核心概念 Support Function。

---

# 五、Support Function（支撑函数）

严格来说，返回最远点的函数称为 Support Mapping（支撑映射），游戏开发中也经常直接叫 Support Function。

## 5.1 什么是支撑函数

给定一个方向 D。

找到物体在这个方向上投影最大的点。

数学表达式为：

\[
\boxed{
S_A(D)=\arg\max_{a\in A}(a\cdot D)
}
\]

其中：

| 符号 | 含义 |
|---|---|
| \(A\) | 当前凸体 |
| \(D\) | 搜索方向 |
| \(a\) | 凸体内的候选点 |
| \(\cdot\) | 向量点乘 |
| \(\arg\max\) | 取得最大值时对应的点 |
| \(S_A(D)\) | 指定方向上的一个最远点 |

## 5.2 为什么使用点乘

两个向量的点乘公式为：

\[
A\cdot B=|A||B|\cos\theta
\]

假设方向 D 已经归一化。

那么：

\[
P\cdot D
\]

就表示点 P 在方向 D 上的有符号投影长度。

例如一个正方形有四个顶点。

| 顶点 | 坐标 |
|---|---|
| P1 | (-1,-1) |
| P2 | (1,-1) |
| P3 | (1,1) |
| P4 | (-1,1) |

搜索方向为：

\[
D=(1,2)
\]

分别进行点乘。

| 顶点 | 点乘计算 | 结果 |
|---|---|---:|
| P1 | -1×1 + -1×2 | -3 |
| P2 | 1×1 + -1×2 | -1 |
| P3 | 1×1 + 1×2 | **3** |
| P4 | -1×1 + 1×2 | 1 |

因此：

\[
S_A(D)=(1,1)
\]

注意，这里的 D 没有归一化。

对于比较投影大小而言，只要方向向量非零，其长度不会改变最大值对应的顶点。

---

## 5.3 UE5 C++ 实现凸包的支撑函数

```cpp
// 在一个凸包中，寻找指定方向上的最远点
FVector GetFarthestPoint(
    TConstArrayView<FVector> Vertices,
    const FVector& Direction)
{
    check(Vertices.Num() > 0);

    // 默认第一个顶点是最远点
    FVector FarthestPoint = Vertices[0];

    // 当前最大投影值
    double MaxDot = FVector::DotProduct(
        FarthestPoint,
        Direction
    );

    // 遍历剩余顶点
    for (int32 i = 1; i < Vertices.Num(); ++i)
    {
        const FVector& Vertex = Vertices[i];

        // 计算顶点在搜索方向上的投影
        const double Dot = FVector::DotProduct(
            Vertex,
            Direction
        );

        // 找到更远的点
        if (Dot > MaxDot)
        {
            MaxDot = Dot;
            FarthestPoint = Vertex;
        }
    }

    return FarthestPoint;
}
```

时间复杂度为：

\[
O(N)
\]

这里假设顶点和搜索方向处于同一个坐标空间。

---

## 5.4 不同形状的支撑函数

简单几何体通常有解析解，不需要遍历顶点。

### ① Sphere（球体）

球体最远点等于球心加上单位方向乘以半径。

\[
S(D)=C+r\frac{D}{|D|}
\]

```cpp
FVector SupportSphere(
    const FVector& Center,
    double Radius,
    const FVector& Direction)
{
    // 球心 + 单位方向 × 半径
    return Center
        + Direction.GetSafeNormal() * Radius;
}
```

时间复杂度：

\[
O(1)
\]

### ② Box（轴对齐盒体）

根据搜索方向每个分量的正负，就可以直接确定最远顶点。

```cpp
FVector SupportBox(
    const FVector& Center,
    const FVector& HalfExtent,
    const FVector& Direction)
{
    return Center + FVector(
        Direction.X >= 0
            ? HalfExtent.X : -HalfExtent.X,

        Direction.Y >= 0
            ? HalfExtent.Y : -HalfExtent.Y,

        Direction.Z >= 0
            ? HalfExtent.Z : -HalfExtent.Z
    );
}
```

例如：

```cpp
Center     = (0, 0, 0);
HalfExtent = (2, 3, 4);
Direction  = (1, -1, 1);
```

得到：

```cpp
SupportPoint = (2, -3, 4);
```

时间复杂度也是：

\[
O(1)
\]

### ③ Capsule（胶囊体）

胶囊体可以理解为一条线段沿各个方向膨胀一个球体半径。

因此先找到中心线段上投影最大的端点，然后加上球体半径。

```cpp
FVector SupportCapsule(
    const FVector& Start,
    const FVector& End,
    double Radius,
    const FVector& Direction)
{
    // 比较中心线段两个端点的投影
    const double DotA =
        FVector::DotProduct(Start, Direction);

    const double DotB =
        FVector::DotProduct(End, Direction);

    // 获取方向上更远的端点
    const FVector BasePoint =
        DotA > DotB ? Start : End;

    // 沿搜索方向扩展球体半径
    return BasePoint
        + Direction.GetSafeNormal() * Radius;
}
```

注意，Start 和 End 表示两个半球的球心位置。

### 支撑函数性能对比

| 形状 | 支撑函数实现 | 时间复杂度 |
|---|---|---|
| Sphere | 球心加方向乘半径 | O(1) |
| Box | 判断各轴方向正负 | O(1) |
| OBB | 转换方向到局部空间后计算 | O(1) |
| Capsule | 比较两个端点再扩展半径 | O(1) |
| Convex Hull | 遍历所有顶点 | O(N) |
| Triangle | 比较三个顶点 | O(1) |

---

# 六、如何直接找到闵可夫斯基差上的最远点

这是 GJK 最关键的公式之一。

\[
\boxed{
S_{A-B}(D)=S_A(D)-S_B(-D)
}
\]

中文解释：

1. 在物体 A 上找到 D 方向的最远点。
2. 在物体 B 上找到 -D 方向的最远点。
3. 将两个点相减。
4. 得到闵可夫斯基差在 D 方向上的最远点。

## 6.1 为什么 B 要使用反方向

因为我们需要最大化：

\[
(a-b)\cdot D
\]

根据点乘分配律：

\[
=a\cdot D-b\cdot D
\]

进一步变换：

\[
=a\cdot D+b\cdot(-D)
\]

因此要使整个结果最大，就需要：

- A 在 D 方向上的投影最大。
- B 在 -D 方向上的投影最大。

所以：

\[
S_{A-B}(D)=S_A(D)-S_B(-D)
\]

这也是面试中特别容易被追问的地方。

## 6.2 UE5 C++ 实现

```cpp
// 闵可夫斯基差上的支撑点
struct FSupportPoint
{
    // 物体 A 上的原始支撑点
    FVector PointA;

    // 物体 B 上的原始支撑点
    FVector PointB;

    // 闵可夫斯基差上的点
    FVector Point;
};

FSupportPoint Support(
    TConstArrayView<FVector> ShapeA,
    TConstArrayView<FVector> ShapeB,
    const FVector& Direction)
{
    FSupportPoint Result;

    // A 沿正方向搜索
    Result.PointA = GetFarthestPoint(
        ShapeA,
        Direction
    );

    // B 沿反方向搜索
    Result.PointB = GetFarthestPoint(
        ShapeB,
        -Direction
    );

    // 得到闵可夫斯基差中的一个点
    Result.Point =
        Result.PointA - Result.PointB;

    return Result;
}
```

为什么需要同时保存三个点？

因为后续可能需要计算：

- 两个物体上的最近点。
- 碰撞接触位置。
- 穿透法线。
- EPA 的接触信息。

如果只保存两个点相减的结果，就会丢失原始支撑点之间的对应关系。

---

# 七、Simplex（单纯形）

这是理解 GJK 的第三个核心概念，也是整个算法中最难的部分。

## 7.1 什么是单纯形

单纯形可以理解为由最少数量的仿射无关顶点组成的几何体。

| 维度 | 单纯形 | 顶点数量 |
|---|---|---:|
| 0 维 | 点 Point | 1 |
| 1 维 | 线段 Line Segment | 2 |
| 2 维 | 三角形 Triangle | 3 |
| 3 维 | 四面体 Tetrahedron | 4 |

在二维空间中，GJK 最多需要维护三个支撑点。

在三维空间中，GJK 最多需要维护四个支撑点。

```mermaid
flowchart TD
    A[一个支撑点] --> B[两个支撑点形成线段]
    B --> C[三个支撑点形成三角形]
    C --> D[四个支撑点形成四面体]
    D --> E{四面体包含原点吗}
    E -->|包含| F[确定相交]
    E -->|不包含| G[保留距离原点最近的特征]
    G --> B
    G --> C
```

实际迭代中还可能退化到单点，也可能提前判定分离。

## 7.2 为什么只需要几个点

因为闵可夫斯基差是凸体。

从凸体中任意选取几个点，这几个点形成的凸包一定包含在原凸体内部。

假设：

\[
P_1,P_2,P_3,P_4\in M
\]

就一定有：

\[
Conv(P_1,P_2,P_3,P_4)\subseteq M
\]

如果四个点形成的四面体包含原点，那么整个闵可夫斯基差一定包含原点。

\[
O\in Simplex\Rightarrow O\in M
\]

因此我们无需生成完整的闵可夫斯基差。

只需要不断寻找合适的支撑点，尝试构造一个包含原点的单纯形。

这就是 GJK 的核心搜索过程。[box2d.org](https://box2d.org/files/ErinCatto_GJK_GDC2010.pdf?utm_source=chatgpt.com#page=95)

---

# 八、GJK 完整执行流程

GJK 的主要流程可以概括为以下几个步骤。

```mermaid
flowchart TD
    A[选择初始搜索方向 D] --> B[获得第一个支撑点]
    B --> C[加入单纯形]
    C --> D[求单纯形上距离原点最近的点 Q]
    D --> E{Q 是否为原点}
    E -->|是| F[发生相交或接触]
    E -->|否| G[更新搜索方向 D = -Q]
    G --> H[获取新的支撑点 P]
    H --> I{P 与 D 的点乘小于 0}
    I -->|是| J[确定分离]
    I -->|否| K[加入新支撑点]
    K --> L[更新并缩减单纯形]
    L --> D
```

上图是布尔相交检测的理想数学流程，实际实现还需要处理重复支撑点、浮点误差和迭代上限。

---

# 九、手算一次完整的 GJK 碰撞过程

继续使用前面的两个矩形。

\[
A=[-1,1]\times[-1,1]
\]

\[
B=[0,2]\times[-1,1]
\]

我们已经知道它们实际是相交的。

现在模拟 GJK 如何在不构建完整差集的情况下证明这一点。

## 9.1 第一次迭代：获取一个点

选择一个初始方向：

\[
D_1=(1,1)
\]

在 A 上寻找这个方向的最远点：

\[
S_A(D_1)=(1,1)
\]

在 B 上寻找反方向的最远点：

\[
S_B(-D_1)=(0,-1)
\]

相减得到：

\[
P_1=(1,1)-(0,-1)
\]

\[
P_1=(1,2)
\]

目前单纯形只有一个点。

所以距离原点最近的点就是它自己。

\[
Q=P_1=(1,2)
\]

下一次搜索方向从 P1 指向原点。

\[
D_2=O-P_1
\]

\[
\boxed{D_2=(-1,-2)}
\]

---

## 9.2 第二次迭代：形成线段

使用新的搜索方向：

\[
D_2=(-1,-2)
\]

分别获取支撑点。

\[
S_A(D_2)=(-1,-1)
\]

\[
S_B(-D_2)=(2,1)
\]

因此：

\[
P_2=(-1,-1)-(2,1)
\]

\[
P_2=(-3,-2)
\]

进行点乘判断：

\[
P_2\cdot D_2
\]

\[
=(-3)\times(-1)+(-2)\times(-2)
\]

\[
=7>0
\]

说明暂时无法证明两个物体分离，可以继续搜索。

此时单纯形包含两个点。

\[
P_1=(1,2)
\]

\[
P_2=(-3,-2)
\]

形成一条线段。

接下来需要找到这条线段上距离原点最近的点 Q。

计算得到：

\[
Q=(-0.5,0.5)
\]

因此下一次搜索方向为：

\[
D_3=-Q
\]

\[
\boxed{D_3=(0.5,-0.5)}
\]

---

## 9.3 第三次迭代：形成三角形

继续获取新方向上的支撑点。

\[
S_A(D_3)=(1,-1)
\]

\[
S_B(-D_3)=(0,1)
\]

得到：

\[
P_3=(1,-1)-(0,1)
\]

\[
P_3=(1,-2)
\]

现在单纯形有三个顶点。

\[
P_1=(1,2)
\]

\[
P_2=(-3,-2)
\]

\[
P_3=(1,-2)
\]

可以验证：

\[
0.5P_1+0.25P_2+0.25P_3=(0,0)
\]

三个权重均为正数，并且总和为 1。

说明原点位于三角形内部。

因此：

\[
\boxed{A\cap B\neq\varnothing}
\]

碰撞检测成功。

整个过程中，GJK 只进行了三次支撑映射查询，就证明了两个矩形相交。

---

# 十、GJK 如何确定下一次搜索方向

**这是 GJK 最核心、也最值得深入理解的部分。**

很多人学习 GJK 时，只记住了各种叉乘公式，却不知道为什么需要这样计算。

实际上，可以统一成一个原则。

> 找到当前单纯形上距离原点最近的点 Q，然后从 Q 朝原点搜索。

数学表达式为：

\[
Q=\arg\min_{X\in Simplex}|X|
\]

\[
\boxed{D=-Q}
\]

为什么这样搜索？

因为当前单纯形只是完整闵可夫斯基差的一小部分。

我们希望找到新的支撑点，使单纯形朝原点方向扩展，从而逐渐逼近原点。

---

## 10.1 单纯形只有一个点

假设只有顶点 A。

那么最近点就是 A。

\[
D=AO=O-A=-A
\]

```cpp
// A 是闵可夫斯基差中的点
FVector AO = -A;

// 朝原点方向继续搜索
Direction = AO;
```

这是最简单的情况。

---

## 10.2 单纯形是一条线段

假设存在两个顶点 A 和 B。

定义：

\[
AB=B-A
\]

\[
AO=-A
\]

需要计算原点在线段 AB 上的最近点。

### 方法一：向量投影法

线段上的任意一点可以表示为：

\[
Q=A+t(B-A)
\]

其中：

\[
0\leq t\leq1
\]

根据向量投影公式：

\[
\boxed{
t=\frac{AO\cdot AB}{AB\cdot AB}
}
\]

根据 t 的取值可以分为三种情况。

| 条件 | 最近点 | 单纯形处理 |
|---|---|---|
| \(t\leq0\) | A | 删除 B |
| \(0<t<1\) | 线段内部 | 保留 A、B |
| \(t\geq1\) | B | 删除 A |

最后得到：

\[
D=-Q
\]

### UE5 C++ 实现

```cpp
// 计算原点在线段 AB 上的最近点
FVector ClosestPointOnSegment(
    const FVector& A,
    const FVector& B)
{
    const FVector AB = B - A;
    const FVector AO = -A;

    // 线段长度平方
    const double LengthSq = AB.SizeSquared();

    // 两个点几乎重合，退化为一个点
    if (LengthSq <= 1e-12)
    {
        return A;
    }

    // 原点在线段方向上的投影比例
    double T =
        FVector::DotProduct(AO, AB)
        / LengthSq;

    // 限制在线段内部
    T = FMath::Clamp(T, 0.0, 1.0);

    // 返回线段上的最近点
    return A + AB * T;
}
```

使用：

```cpp
FVector Q = ClosestPointOnSegment(A, B);

// 下一次搜索方向
FVector Direction = -Q;
```

这里的容差仅用于演示，实际项目需要结合模型尺寸设置。

### 用前面的例子验证

\[
A=(1,2)
\]

\[
B=(-3,-2)
\]

得到：

\[
AB=(-4,-4)
\]

\[
AO=(-1,-2)
\]

计算投影：

\[
t=\frac{(-1)(-4)+(-2)(-4)}
{(-4)^2+(-4)^2}
\]

\[
t=\frac{12}{32}=0.375
\]

最近点：

\[
Q=(1,2)+0.375(-4,-4)
\]

\[
Q=(-0.5,0.5)
\]

所以：

\[
D=(0.5,-0.5)
\]

---

## 10.3 方法二：三重叉乘法

很多 GJK 源码中会看到下面这样的代码。

```cpp
Direction = FVector::CrossProduct(
    FVector::CrossProduct(AB, AO),
    AB
);
```

对应数学公式：

\[
\boxed{
D=(AB\times AO)\times AB
}
\]

为什么连续进行两次叉乘？

### 第一次叉乘

\[
N=AB\times AO
\]

得到一个同时垂直于 AB 和 AO 的向量。

也就是线段和原点所在平面的法线。

### 第二次叉乘

\[
D=N\times AB
\]

得到一个满足以下条件的方向。

- 位于 AB 和 AO 构成的平面中。
- 垂直于 AB。
- 指向原点所在的一侧。

利用向量三重积公式展开：

\[
(AB\times AO)\times AB
\]

\[
=AO(AB\cdot AB)-AB(AO\cdot AB)
\]

整理得到：

\[
=|AB|^2
\left(
AO-AB\frac{AO\cdot AB}{|AB|^2}
\right)
\]

当投影落在线段内部时，括号中的部分就是最近点指向原点的向量。

因此：

\[
\boxed{
D=|AB|^2(-Q)
}
\]

可以发现，三重叉乘法和投影法得到的方向完全一致，只是向量长度不同。

**使用三重叉乘可以避免除法，但需要先正确判断原点所在的特征区域，并处理共线退化情况。**

---

# 十一、三角形单纯形的处理

当单纯形拥有三个顶点 A、B、C 时，就形成了一个三角形。

此时需要判断原点距离三角形的哪个部分最近。

这涉及一个非常重要的数学概念。

## 11.1 Voronoi Region（沃罗诺伊区域）

一个非退化三角形可以对应七种最近特征。

| 区域 | 最近特征 | 保留顶点 |
|---|---|---|
| A 顶点区域 | A | A |
| B 顶点区域 | B | B |
| C 顶点区域 | C | C |
| AB 边区域 | AB | A、B |
| AC 边区域 | AC | A、C |
| BC 边区域 | BC | B、C |
| ABC 面区域 | 三角形面 | A、B、C |

GJK 每次加入新的支撑点后，都需要判断最近特征，并删除当前最近点不需要的顶点。

这个过程称为 **Simplex Reduction（单纯形缩减）**。

```mermaid
flowchart TD
    A[三角形 ABC] --> B{原点最近特征}
    B --> C[顶点区域]
    B --> D[边区域]
    B --> E[面区域]
    C --> F[缩减为一个点]
    D --> G[缩减为一条线段]
    E --> H{二维还是三维}
    H -->|二维| I[原点位于三角形内]
    H -->|三维| J[继续沿面法线搜索或判定接触]
```

## 11.2 如何计算三角形法线

定义：

\[
AB=B-A
\]

\[
AC=C-A
\]

\[
AO=-A
\]

利用叉乘计算法线：

\[
N=AB\times AC
\]

UE5 C++：

```cpp
FVector AB = B - A;
FVector AC = C - A;
FVector AO = -A;

// 三角形法线
FVector ABC = FVector::CrossProduct(AB, AC);
```

---

## 11.3 如何判断原点位于哪条边的外侧

以 AB 边为例。

三角形法线为：

\[
N=AB\times AC
\]

计算 AB 边在三角形平面内的外法线：

\[
N_{AB}=AB\times N
\]

然后判断：

\[
N_{AB}\cdot AO>0
\]

如果成立，说明原点投影位于 AB 边的外侧。

类似地：

\[
N_{AC}=N\times AC
\]

如果：

\[
N_{AC}\cdot AO>0
\]

说明原点投影位于 AC 边的外侧。

```cpp
FVector Normal =
    FVector::CrossProduct(AB, AC);

// AB 边的外法线
FVector ABOutside =
    FVector::CrossProduct(AB, Normal);

// AC 边的外法线
FVector ACOutside =
    FVector::CrossProduct(Normal, AC);

// 判断原点投影是否位于 AB 外侧
bool bOutsideAB =
    FVector::DotProduct(ABOutside, AO) > 0;

// 判断原点投影是否位于 AC 外侧
bool bOutsideAC =
    FVector::DotProduct(ACOutside, AO) > 0;
```

这里展示的是两条边的外侧测试。完整的通用最近点算法还需要处理 BC 边和各个顶点区域。

尤其要注意，原点位于某条边外侧，并不意味着最近点一定落在这条边的内部，还可能落在它的端点。

---

## 11.4 二维与三维的区别

这是一个常见的面试陷阱。

在二维中，如果原点位于三角形内部，就可以直接确定碰撞。

但在三维中，三角形可能悬浮在原点上方。

即使原点在三角形平面上的投影位于三角形内部，原点本身仍可能不在三角形上。

因此还需要判断原点位于三角形的哪一侧。

\[
N\cdot AO
\]

| 判断结果 | 下一步操作 |
|---|---|
| 大于 0 | 沿 N 搜索 |
| 小于 0 | 沿 -N 搜索 |
| 等于 0 | 若投影在三角形内，原点已在单纯形上 |

```cpp
// 前提是原点的平面投影位于三角形内部
double Side = FVector::DotProduct(ABC, AO);

if (Side > 0)
{
    Direction = ABC;
}
else if (Side < 0)
{
    Direction = -ABC;
}
else
{
    // 原点位于三角形上
    // 闭集相交检测可返回相交
}
```

---

# 十二、三维 GJK：四面体处理

在三维空间中，单纯形最多包含四个顶点。

分别为：

\[
A,B,C,D
\]

构成四面体。

四面体拥有四个三角形面。

| 面 | 对应的对侧顶点 |
|---|---|
| ABC | D |
| ACD | B |
| ADB | C |
| BCD | A |

现在需要判断原点是否在四面体内部。

## 12.1 核心思路

对于四面体的任意一个面，判断原点和对侧顶点是否位于该面的同一侧。

如果原点与每个面的对侧顶点均位于同一侧，或者恰好在面上，原点就位于非退化四面体内部或边界。

## 12.2 以 ABC 面为例

首先计算法线。

\[
N=(B-A)\times(C-A)
\]

判断对侧顶点 D 的位置。

\[
Side_D=N\cdot(D-A)
\]

判断原点的位置。

\[
Side_O=N\cdot(-A)
\]

如果：

\[
Side_D\times Side_O<0
\]

说明原点和 D 位于 ABC 面的不同侧。

原点位于该面的外侧。

## 12.3 UE5 C++ 示例

```cpp
// 判断原点是否位于三角形 ABC 的外侧
// Opposite 是四面体中该面的对侧顶点
// 这里假设四面体非退化
bool IsOriginOutsideFace(
    const FVector& A,
    const FVector& B,
    const FVector& C,
    const FVector& Opposite)
{
    // 计算三角形法线
    FVector Normal = FVector::CrossProduct(
        B - A,
        C - A
    );

    // 原点位于平面的哪一侧
    double OriginSide =
        FVector::DotProduct(Normal, -A);

    // 对侧顶点位于平面的哪一侧
    double OppositeSide =
        FVector::DotProduct(Normal, Opposite - A);

    // 原点和对侧顶点位于不同侧
    return OriginSide * OppositeSide < 0.0;
}
```

四个面分别判断。

```cpp
bool OutsideABC =
    IsOriginOutsideFace(A, B, C, D);

bool OutsideACD =
    IsOriginOutsideFace(A, C, D, B);

bool OutsideADB =
    IsOriginOutsideFace(A, D, B, C);

bool OutsideBCD =
    IsOriginOutsideFace(B, C, D, A);

// 原点没有位于任何一个面的外侧
if (!OutsideABC &&
    !OutsideACD &&
    !OutsideADB &&
    !OutsideBCD)
{
    // 原点位于四面体内部或边界
    return true;
}
```

如果原点位于一个或多个面的外侧，就对这些候选面进行最近点计算，选择距离原点最近的特征，缩减单纯形并继续迭代。

### 为什么有些 GJK 源码只检测三个面？

因为一些优化后的布尔 GJK 实现能够利用上一次迭代的信息。

假设 A 是刚加入的新顶点，BCD 是上一轮保留的三角形。在满足特定搜索方向和单纯形维护条件时，可以排除 BCD 面的外侧区域。

因此只需要检测包含新顶点 A 的三个面。

- ABC
- ACD
- ADB

这种优化依赖算法维护的不变量。通用四面体包含测试仍然需要考虑四个面。

---

# 十三、为什么 Dot(SupportPoint, Direction) < 0 就可以判断没有碰撞

这是 GJK 面试中最经典的问题之一。

很多实现中都有类似的代码。

```cpp
FVector NewPoint = Support(Direction);

if (FVector::DotProduct(
        NewPoint,
        Direction) < 0.0)
{
    return false;
}
```

为什么这样就能直接判断没有碰撞？

## 13.1 数学原理

假设当前方向为 D。

通过支撑函数得到的点 P，已经是整个闵可夫斯基差在 D 方向上的最远点。

因此对于差集中的任意一点 X：

\[
X\cdot D\leq P\cdot D
\]

如果：

\[
P\cdot D<0
\]

那么一定有：

\[
X\cdot D<0
\]

而原点的点乘结果永远为 0。

\[
O\cdot D=0
\]

说明整个闵可夫斯基差都位于经过原点、法线为 D 的平面的负半空间。

因此原点不可能在这个凸体内部。

\[
\boxed{
P\cdot D<0\Rightarrow A\cap B=\varnothing
}
\]

实际上，这个搜索方向 D 就提供了一条分离轴。

---

## 13.2 举一个具体例子

假设：

\[
A=[-1,1]\times[-1,1]
\]

\[
B=[2,4]\times[-1,1]
\]

两个矩形之间存在 1 个单位的间隔。

选择搜索方向：

\[
D=(1,0)
\]

A 在右侧的最远点可以取：

\[
S_A(D)=(1,1)
\]

B 在左侧的最远点可以取：

\[
S_B(-D)=(2,1)
\]

所以：

\[
P=(1,1)-(2,1)
\]

\[
P=(-1,0)
\]

进行点乘：

\[
P\cdot D=(-1)\times1+0\times0
\]

\[
=-1<0
\]

直接确定两个物体没有碰撞。

---

## 13.3 为什么不能通过点乘大于 0 判断碰撞

因为点乘大于 0，只能说明在当前方向上找到了一个越过原点投影位置的点。

其他方向仍然可能存在分离轴。

| 判断条件 | 能得出什么结论 |
|---|---|
| \(P\cdot D<0\) | 一定分离 |
| \(P\cdot D>0\) | 暂时无法确定，需要继续搜索 |
| \(P\cdot D=0\) | 可能接触，也可能仍然分离 |
| 单纯形包含原点 | 一定相交或接触 |

尤其要注意，很多教程使用：

```cpp
if (Dot <= 0)
{
    return false;
}
```

这通常对应将边界接触排除的处理策略。

如果希望将刚好接触也算作碰撞，就不能直接照搬这个判断，还需要处理容差和退化情况。

---

# 十四、GJK 整体 C++ 实现框架

下面给出一份接近 UE5 编程风格的核心伪代码，将前面的知识串联起来。

其中 `ReduceAndGetClosestPoint` 对应前面介绍的点、线段、三角形和四面体最近特征计算。

```cpp
// GJK 查询结果
enum class EGJKResult : uint8
{
    Separated,      // 已经证明分离
    Intersecting,   // 相交或进入接触容差
    Indeterminate   // 数值退化或未收敛
};

// 单纯形结构
struct FGJKSimplex
{
    // 三维 GJK 最多四个顶点
    FSupportPoint Vertices[4];

    int32 Count = 0;

    void Add(const FSupportPoint& Point)
    {
        check(Count < 4);

        Vertices[Count++] = Point;
    }
};
```

核心循环：

```cpp
EGJKResult GJK(
    TConstArrayView<FVector> ShapeA,
    TConstArrayView<FVector> ShapeB,
    double Tolerance)
{
    // 最大迭代次数，避免死循环
    constexpr int32 MaxIterations = 32;

    FGJKSimplex Simplex;

    // 1. 选择初始方向
    FVector Direction = FVector::ForwardVector;

    // 2. 获取第一个支撑点
    FSupportPoint FirstPoint = Support(
        ShapeA,
        ShapeB,
        Direction
    );

    Simplex.Add(FirstPoint);

    FVector ClosestPoint = FirstPoint.Point;

    // 3. 开始迭代
    for (int32 Iteration = 0;
         Iteration < MaxIterations;
         ++Iteration)
    {
        // 当前单纯形已经足够接近原点
        if (ClosestPoint.SizeSquared()
            <= Tolerance * Tolerance)
        {
            return EGJKResult::Intersecting;
        }

        // 4. 从最近点朝原点搜索
        Direction = -ClosestPoint;

        // 5. 获取新的支撑点
        FSupportPoint NewPoint = Support(
            ShapeA,
            ShapeB,
            Direction
        );

        // 6. 是否找到分离轴
        double Projection = FVector::DotProduct(
            NewPoint.Point,
            Direction
        );

        if (Projection < -Tolerance * Direction.Size())
        {
            return EGJKResult::Separated;
        }

        // 7. 检测重复支撑点
        if (IsDuplicate(Simplex, NewPoint, Tolerance))
        {
            // 无法继续可靠推进
            return EGJKResult::Indeterminate;
        }

        // 8. 加入新支撑点
        Simplex.Add(NewPoint);

        // 9. 计算最近特征，并删除不需要的点
        // 如果包含原点，返回零向量
        ClosestPoint =
            ReduceAndGetClosestPoint(Simplex);
    }

    // 超过最大迭代次数
    return EGJKResult::Indeterminate;
}
```

这里有三个值得注意的地方。

### ① 为什么需要限制迭代次数？

浮点误差、几何退化和支撑点重复都可能导致算法无法继续有效推进。

### ② 为什么不能在超过最大次数后直接返回碰撞？

因为未收敛无法证明发生碰撞，也无法证明两个物体分离。

实际物理引擎通常会结合距离上下界、容差、备用算法和具体业务需求进行处理。

### ③ 为什么需要缩减单纯形？

如果每次都只加入新点，单纯形就会无限增长。

而 GJK 只需要保留当前最近特征所属的顶点，从而持续维护最多四个点。

---

# 十五、GJK 如何计算两个物体之间的最近距离

实际上，GJK 最初就是为凸体之间的距离计算而设计的。

前面介绍的布尔碰撞检测，只关注是否发生相交。

距离版本的 GJK 还需要继续寻找精确的最近点。

## 15.1 数学原理

两个物体之间的最近距离为：

\[
Distance(A,B)=
\min_{a\in A,b\in B}|a-b|
\]

因为：

\[
M=A-B
\]

所以：

\[
\boxed{
Distance(A,B)=\min_{P\in M}|P|
}
\]

也就是求原点到闵可夫斯基差的最近距离。

## 15.2 如何判断已经足够接近真实距离

假设当前单纯形上的最近点为 Q。

那么：

\[
UpperBound=|Q|
\]

它是实际距离的上界。

再沿：

\[
D=-Q
\]

获取新的支撑点 P。

当 \(Q\neq0\) 时，可以计算距离下界：

\[
LowerBound=
\max\left(0,\frac{Q\cdot P}{|Q|}\right)
\]

真实距离一定满足：

\[
LowerBound\leq Distance\leq UpperBound
\]

如果：

\[
UpperBound-LowerBound<\varepsilon
\]

就可以认为距离已经达到需要的精度。

这也是距离版本 GJK 与简单布尔版本的重要区别。

**布尔版本找到分离轴就可以提前退出，距离版本通常还需要继续迭代。**

---

## 15.3 如何还原两个原始物体上的最近点

假设最终单纯形是一条线段，由两个支撑点组成。

\[
P_1=A_1-B_1
\]

\[
P_2=A_2-B_2
\]

最近点为：

\[
Q=(1-t)P_1+tP_2
\]

代入：

\[
Q=(1-t)(A_1-B_1)+t(A_2-B_2)
\]

整理得到：

\[
Q=[(1-t)A_1+tA_2]
-
[(1-t)B_1+tB_2]
\]

因此可以还原原始物体上的点。

\[
ClosestA=(1-t)A_1+tA_2
\]

\[
ClosestB=(1-t)B_1+tB_2
\]

对应 C++：

```cpp
// 使用相同的插值权重
// 分别还原物体 A 和 B 上的最近点

FVector ClosestA = FMath::Lerp(
    P1.PointA,
    P2.PointA,
    T
);

FVector ClosestB = FMath::Lerp(
    P1.PointB,
    P2.PointB,
    T
);

// 两个物体之间的距离
double Distance = FVector::Distance(
    ClosestA,
    ClosestB
);

// 从 A 指向 B 的分离方向
FVector Normal =
    (ClosestB - ClosestA).GetSafeNormal();
```

如果最终最近特征是三角形，就使用 Barycentric Coordinates（重心坐标）进行相同的插值。

这就是前面支撑函数需要保存原始 PointA 和 PointB 的原因。

---

# 十六、GJK 和 EPA 的关系

你之前学习过 EPA，现在就可以把两个算法完全串起来了。

## 16.1 GJK 为什么不能直接得到穿透深度

假设两个物体已经发生了严重重叠。

此时：

\[
O\in A-B
\]

原点位于闵可夫斯基差内部。

所以原点到这个集合的最近距离一定是：

\[
Distance=0
\]

无论两个物体穿透了 1 厘米，还是穿透了 100 厘米，普通距离 GJK 对重叠实体得到的集合距离都是 0。

此时需要解决一个新的问题。

**原点距离闵可夫斯基差的边界有多远？**

这就是 EPA 要解决的问题。

## 16.2 两者的搜索过程

```mermaid
flowchart TD
    A[两个凸体 A 与 B] --> B[执行 GJK]
    B --> C{原点是否在差集内部}
    C -->|否| D[计算最近距离与最近点]
    C -->|是| E[获得包含原点的单纯形]
    E --> F[构造或补全初始多面体]
    F --> G[执行 EPA]
    G --> H[找到离原点最近的面]
    H --> I[沿面外法线查询新的支撑点]
    I --> J{距离增量是否足够小}
    J -->|否| K[扩展多面体]
    K --> H
    J -->|是| L[输出穿透深度与法线]
```

EPA 使用 GJK 得到的单纯形作为起点，逐渐扩展多面体，逼近完整闵可夫斯基差的边界。[winter.dev](https://winter.dev/articles/epa-algorithm/?utm_source=chatgpt.com)

如果 GJK 在点、线段或三角形阶段就检测到原点，需要先处理退化情况，必要时补全 EPA 所需的初始多面体。

## 16.3 使用前面的矩形例子

我们已经知道：

\[
M=[-3,1]\times[-2,2]
\]

原点在内部。

计算原点到四条边的距离。

| 边界 | 距离 |
|---|---:|
| 左边界 X = -3 | 3 |
| 右边界 X = 1 | 1 |
| 上边界 Y = 2 | 2 |
| 下边界 Y = -2 | 2 |

最近的边界是右边界。

因此：

\[
PenetrationDepth=1
\]

该边界的外法线为：

\[
N=(1,0)
\]

对于这里采用的 \(A-B\) 定义，可以将 B 向右移动 1 个单位，或者将 A 向左移动 1 个单位，使两个物体刚好接触。

这就是最小平移向量 MTV（Minimum Translation Vector）的含义。

## 16.4 GJK 与 EPA 对比

| 对比项 | GJK | EPA |
|---|---|---|
| 中文理解 | 凸体相交与距离检测 | 扩展多面体穿透求解 |
| 核心目标 | 让单纯形逼近原点 | 让多面体逼近差集边界 |
| 基础数学 | 闵可夫斯基差 | 闵可夫斯基差 |
| 使用支撑函数 | 是 | 是 |
| 主要数据结构 | 单纯形 | 凸多面体 |
| 三维顶点数量 | 最多 4 个 | 可以持续增加 |
| 判断是否碰撞 | 可以 | 通常依赖已有相交结果 |
| 计算分离距离 | 可以 | 通常不负责 |
| 计算穿透深度 | 普通距离版本无法直接获得 | 可以 |
| 计算法线 | 可计算分离法线 | 可计算穿透法线 |

---

# 十七、GJK 的时间复杂度与性能优化

## 17.1 时间复杂度

假设：

- 物体 A 有 N 个顶点。
- 物体 B 有 M 个顶点。
- GJK 执行 K 次迭代。

每次迭代需要进行两次支撑点搜索。

朴素实现的复杂度为：

\[
\boxed{O(K(N+M))}
\]

如果两个物体都是球体、盒体、胶囊体等具有常数时间支撑映射的几何体，则为：

\[
O(K)
\]

实际迭代次数与形状、初始方向、距离、精度和退化情况有关，不能简单认定为固定常数。

单纯形本身只需要固定数量的存储空间，因此基本 GJK 的额外空间复杂度为：

\[
O(1)
\]

---

## 17.2 Warm Start（热启动）

这是物理引擎非常重要的优化方式。

假设上一帧两个角色之间已经进行过碰撞检测。

上一帧计算出来的分离方向为：

```cpp
Direction = (0.98, 0.1, 0.05);
```

下一帧角色只移动了很小的距离。

那么这一帧的最佳搜索方向很可能与上一帧接近。

因此可以缓存上一帧的信息。

```cpp
struct FGJKCache
{
    // 上一次分离方向
    FVector LastDirection =
        FVector::ForwardVector;

    // 上一次单纯形使用的顶点索引
    int32 VertexIndicesA[4];
    int32 VertexIndicesB[4];

    int32 Count = 0;
};
```

下一帧可以使用：

```cpp
Direction = Cache.LastDirection;
```

也可以利用缓存的顶点索引，在当前帧的坐标变换下重建上一次单纯形。

这利用了 Temporal Coherence（时间相干性）。

UE5 Chaos 的 `TGJKSimplexData` 就提供了可用于后续热启动的单纯形数据。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Chaos/TGJKSimplexData?utm_source=chatgpt.com)

---

## 17.3 Hill Climbing（爬山搜索）

传统凸包支撑函数需要遍历所有顶点。

对于顶点数量较多的凸包，可以提前构建顶点邻接关系。

搜索时：

1. 从上一次最远顶点开始。
2. 比较当前顶点与相邻顶点的点乘结果。
3. 如果邻居投影更大，就移动到该邻居。
4. 继续搜索，直到不存在更优邻居。

由于凸包上的线性目标具有良好的凸性性质，可以沿凸多面体边寻找最优顶点。

对于具有时间相干性的连续查询，通常能够减少顶点访问次数。

---

## 17.4 在局部空间计算支撑点

假设一个凸包有 1000 个顶点，并且角色每帧都在旋转。

如果每次检测都把 1000 个顶点转换到世界空间，开销会非常明显。

更好的方式是把搜索方向转换到物体的局部空间。

```cpp
// 适用于刚体旋转和平移，不考虑缩放
FVector GetWorldSupportPoint(
    TConstArrayView<FVector> LocalVertices,
    const FTransform& Transform,
    const FVector& WorldDirection)
{
    // 1. 将世界方向转换到局部空间
    FVector LocalDirection =
        Transform.InverseTransformVectorNoScale(
            WorldDirection
        );

    // 2. 在局部空间寻找最远顶点
    FVector LocalPoint = GetFarthestPoint(
        LocalVertices,
        LocalDirection
    );

    // 3. 只将找到的一个顶点变换回世界空间
    return Transform.TransformPositionNoScale(
        LocalPoint
    );
}
```

如果存在非均匀缩放，则需要根据完整的线性变换处理。

对于：

\[
X_{world}=MX_{local}+T
\]

对应的局部搜索方向为：

\[
D_{local}=M^TD_{world}
\]

这个细节很容易在实际引擎开发中出现错误。

---

# 十八、GJK 中常见的数值问题

实际物理引擎中的 GJK 比教学版本复杂很多，主要原因就是数值稳定性。

| 问题 | 产生原因 | 常用处理方式 |
|---|---|---|
| 搜索方向为零 | 最近点已经位于原点附近 | 判断接触容差 |
| 重复支撑点 | 搜索无法继续推进 | 检测重复索引或坐标 |
| 两个顶点重合 | 线段退化 | 缩减为点 |
| 三点共线 | 三角形法线为零 | 降维到线段 |
| 四点共面 | 四面体体积为零 | 降维到三角形 |
| 无限循环 | 浮点误差或重复状态 | 设置最大迭代次数 |
| 接触时抖动 | 分离与相交结果反复变化 | 接触容差、碰撞裕量 |
| 大世界精度误差 | 坐标过大导致相减精度损失 | 使用相对坐标或局部空间 |

## 18.1 为什么不能直接判断浮点数等于零

例如数学上的原点：

\[
Q=(0,0,0)
\]

计算机实际结果可能为：

\[
Q=(0.0000001,-0.0000002,0)
\]

如果直接使用：

```cpp
if (Q == FVector::ZeroVector)
{
    return true;
}
```

可能无法正确识别接触状态。

通常采用：

```cpp
// 示例容差，需要根据物理尺度确定
constexpr double Epsilon = 1e-5;

if (Q.SizeSquared() <= Epsilon * Epsilon)
{
    // 认为已经足够接近原点
}
```

## 18.2 Collision Margin（碰撞裕量）

很多物理引擎会在核心几何体外部保留一定的碰撞裕量。

假设两个核心形状之间的距离为：

\[
d=3
\]

两个物体的碰撞裕量分别为：

\[
r_A=2
\]

\[
r_B=2
\]

那么外层碰撞形状之间的有符号间距为：

\[
Separation=d-r_A-r_B
\]

\[
=3-2-2=-1
\]

虽然核心凸体还没有相交，但外层碰撞形状已经发生了 1 个单位的穿透。

这种情况下，使用距离 GJK 配合 Margin 就可能直接得到浅层穿透信息，无须进入完整 EPA。

---

# 十九、UE5 Chaos 中的 GJK

UE5 的 Chaos 物理系统中具有专门的 GJK 实现。

可以重点查看以下头文件。

```cpp
#include "Chaos/GJK.h"
```

常见源码位置：

```text
Engine/Source/Runtime/Experimental/Chaos/Public/Chaos/GJK.h
```

不同 UE5 版本的接口和内部细节可能存在变化。

## 19.1 重点关注的函数与数据结构

| 名称 | 作用 |
|---|---|
| `Chaos::GJKDistance` | 计算凸体距离和最近点 |
| `Chaos::GJKPenetration` | 计算穿透深度或分离距离 |
| `Chaos::GJKPenetrationSameSpace` | 对处于相同空间的几何体进行穿透查询 |
| `TGJKSimplexData` | 保存单纯形和热启动信息 |
| `EGJKDistanceResult` | 表示 GJK 距离查询结果 |
| `TGJKShape` | GJK 使用的几何体包装类型 |
| `TGJKCoreShape` | 核心几何体查询相关包装类型 |

Epic 官方文档中，`GJKDistance` 可以计算凸几何体之间的距离和最近点，并支持在 A 的局部空间内执行计算。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Chaos/Chaos__GJKDistance?lang=en-US\&utm_source=chatgpt.com)

## 19.2 Chaos 为什么不直接返回 bool

Chaos 中存在这样的结果类型。

```cpp
enum EGJKDistanceResult
{
    Separated,
    Contact,
    DeepContact
};
```

对应含义如下。

| 结果 | 中文解释 |
|---|---|
| `Separated` | 两个形状分离，距离为正 |
| `Contact` | 存在小于总碰撞裕量的浅层穿透，输出有效 |
| `DeepContact` | 穿透超过总碰撞裕量，该距离查询的输出无效 |

`DeepContact` 状态下需要额外的穿透求解处理，不能继续直接使用本次距离查询的最近点和法线输出。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Chaos/Chaos__EGJKDistanceResult?utm_source=chatgpt.com)

这也说明实际物理引擎会综合使用 GJK、Margin 和穿透求解算法。

---

# 二十、动作游戏中的实际应用

## 20.1 武器攻击检测

假设角色挥舞一把长剑。

武器可以使用多个简单碰撞形状表示。

- 剑柄使用一个球体。
- 剑身使用一个胶囊体。
- 剑尖使用一个球体。
- 特殊武器使用凸包。

怪物则可能使用物理资产中的多个碰撞体。

```mermaid
flowchart TD
    A[动画更新武器骨骼位置] --> B[获取武器 Socket]
    B --> C[构建攻击检测轨迹]
    C --> D[空间查询筛选候选怪物]
    D --> E[精确形状检测]
    E --> F{是否命中}
    F -->|是| G[命中去重]
    G --> H[伤害与受击判定]
    H --> I[特效 音效 顿帧]
```

精确形状检测阶段可以使用 GJK，也可能采用针对球体、胶囊体等形状的专用算法，具体取决于查询类型与引擎实现。

---

## 20.2 GJK 能解决高速武器穿透吗

**单次静态 GJK 无法解决高速穿透问题。**

假设游戏运行在 30 FPS。

| 时间 | 剑尖 X 位置 |
|---|---:|
| 第 1 帧 | 0 cm |
| 怪物位置 | 100 cm |
| 第 2 帧 | 200 cm |

如果只在两帧分别执行一次 GJK。

- 第 1 帧没有碰撞。
- 第 2 帧没有碰撞。

但武器实际上已经穿过了怪物。

解决方案包括：

- Sweep（形状扫掠）。
- CCD（连续碰撞检测）。
- Substep（子步检测）。
- Conservative Advancement（保守推进）。

其中，保守推进可以使用 GJK 计算当前最近距离，再结合运动速度估算安全推进时间。

对于纯平移情况，可以使用如下思路：

\[
\Delta t=\frac{Distance}{ClosingSpeed}
\]

当存在旋转时，还需要考虑角速度带来的边界运动。

UE5 游戏逻辑中常用类似的接口：

```cpp
TArray<FHitResult> HitResults;

FCollisionQueryParams Params;
Params.AddIgnoredActor(GetOwner());

// 使用球体沿上一帧到当前帧的位置进行扫掠
GetWorld()->SweepMultiByChannel(
    HitResults,
    LastSocketLocation,
    CurrentSocketLocation,
    FQuat::Identity,
    ECC_GameTraceChannel1,
    FCollisionShape::MakeSphere(8.0f),
    Params
);
```

`SweepMultiByChannel` 支持球体、盒体和胶囊体等形状查询。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/UWorld/SweepMultiByChannel?application_version=5.5\&utm_source=chatgpt.com)

对于高速旋转的长剑，还需要注意剑尖真实轨迹是圆弧，单次直线 Sweep 仍可能漏判，通常结合多个 Socket 和旋转子步采样。

---

# 二十一、GJK 与 SAT 的区别

SAT（Separating Axis Theorem），中文叫作分离轴定理。

它的核心思想是寻找一条轴，使两个凸体在该轴上的投影区间完全分离。

| 对比项 | GJK | SAT |
|---|---|---|
| 核心原理 | 闵可夫斯基差与单纯形 | 分离轴投影 |
| 搜索方式 | 迭代寻找有用方向 | 测试候选分离轴 |
| 几何体要求 | 能够提供凸体支撑映射 | 需要能够构造充分的候选轴 |
| 球体、胶囊体 | 容易统一支持 | 通常需要形状相关处理 |
| 复杂凸包 | 适合 | 候选轴可能非常多 |
| OBB 相交 | 支持 | 非常适合 |
| 最近距离计算 | 支持 | 简单 SAT 无法直接得到精确欧氏距离 |
| 穿透深度 | 通常结合 EPA | 可通过最小分离平移求解 |
| 实现复杂度 | 较高 | 简单形状下较低 |

例如两个三维 OBB 进行 SAT 检测，最多需要测试 15 条候选轴。

- A 的三个局部坐标轴。
- B 的三个局部坐标轴。
- 双方局部坐标轴两两叉乘产生的九条轴。

而对于复杂凸多面体，潜在的边与边叉乘组合会明显增加。

因此物理引擎通常会结合多种算法，根据具体形状选择更合适的实现。

---

# 二十二、GJK 高频面试题及答案

## 面试题 1：介绍一下 GJK 算法的原理 ★★★★★

**参考答案：**

GJK 是一种基于闵可夫斯基差的凸体碰撞检测与距离计算算法。

它将两个凸体是否相交的问题转化为它们的闵可夫斯基差是否包含原点的问题。

为了避免构建完整差集，GJK 使用支撑映射查询指定方向上的最远点，并通过这些点不断构建和更新单纯形。

每次迭代求出单纯形上距离原点最近的特征，朝原点方向继续搜索。如果单纯形包含原点，就说明两个物体相交。如果找到能够将整个差集与原点分开的方向，就说明两个物体分离。

---

## 面试题 2：为什么 GJK 要使用闵可夫斯基差？★★★★★

因为两个物体如果相交，那么一定存在一个公共点 P。

\[
P-P=0
\]

所以原点一定属于它们的闵可夫斯基差。

通过这种数学变换，可以将两个物体之间的碰撞问题转化成原点与一个凸体之间的位置关系问题。

---

## 面试题 3：为什么支撑函数需要使用相反方向？★★★★★

因为：

\[
(a-b)\cdot D=a\cdot D+b\cdot(-D)
\]

为了使闵可夫斯基差在 D 方向上的投影最大，需要分别获取 A 在 D 方向的最远点，以及 B 在 -D 方向的最远点。

最终将两个点相减即可。

---

## 面试题 4：GJK 为什么只能直接处理凸体？★★★★★

因为 GJK 会使用支撑点构造单纯形，并依赖单纯形始终位于原差集内部这一性质。

对于凹体，两个内部点之间的线段可能经过物体外部。

同时，最远点支撑映射无法区分一个凹体和它的凸包，因此直接使用 GJK 可能将凹陷区域错误地判定为实体。

通常需要先进行凸分解，或者使用 BVH 筛选三角形后分别检测。

---

## 面试题 5：GJK 为什么最多只需要四个顶点？★★★★★

因为三维空间中的任意凸包内部点，都可以使用最多四个顶点的凸组合表示。

这与 Carathéodory's Theorem（卡拉西奥多里定理）有关。

三维空间中四面体已经足以包含原点，因此不需要维护更多顶点。

每次迭代还会通过最近特征缩减单纯形。

---

## 面试题 6：GJK 如何选择下一次搜索方向？★★★★★

找到当前单纯形上距离原点最近的点 Q。

下一次搜索方向为：

\[
D=-Q
\]

对于线段可以使用向量投影或三重叉乘。

对于三角形需要判断顶点区域、边区域和面区域。

对于四面体需要判断原点是否位于某个面的外侧，然后继续寻找最近特征。

---

## 面试题 7：为什么支撑点与方向点乘小于零就能判断分离？★★★★★

因为支撑点已经是整个闵可夫斯基差在当前方向上投影最大的点。

如果最大投影仍然小于零，那么差集中所有点的投影都小于零。

而原点投影为零，所以原点不可能属于闵可夫斯基差。

这说明当前方向是一条有效的分离轴。

---

## 面试题 8：GJK 和 EPA 有什么区别？★★★★★

GJK 主要用于判断凸体是否相交和计算分离距离。

当两个凸体相交后，原点已经位于闵可夫斯基差内部，普通距离 GJK 得到的集合距离为零。

EPA 会利用 GJK 产生的单纯形构建初始多面体，不断扩展多面体，寻找离原点最近的真实边界，从而得到穿透深度和碰撞法线。

---

## 面试题 9：如何优化 GJK 的性能？★★★★

主要可以从以下方面优化。

1. 使用 BVH、Dynamic AABB Tree 减少需要精确检测的物体对。
2. 使用球体、胶囊体等解析支撑函数。
3. 利用上一帧分离方向或单纯形进行热启动。
4. 使用顶点邻接关系和爬山算法加速凸包搜索。
5. 在局部空间进行支撑点查询。
6. 使用 SIMD 加速点乘和向量运算。
7. 设置合理的误差容限和迭代终止条件。

---

## 面试题 10：GJK 可以解决高速运动物体的碰撞穿透问题吗？★★★★★

静态 GJK 只能判断给定时刻两个凸体的位置关系。

高速物体可能在两个离散帧之间穿过目标，因此需要结合 CCD、Sweep 或保守推进算法。

GJK 的距离计算能力可以作为连续碰撞检测算法中的基础几何查询。

---

# 二十三、最终总结

学习 GJK，最重要的是记住下面六个公式。

| 核心内容 | 数学公式 |
|---|---|
| 闵可夫斯基差 | \(M=A-B\) |
| 碰撞判定 | \(O\in M\) |
| 支撑点计算 | \(S_M(D)=S_A(D)-S_B(-D)\) |
| 下一次搜索方向 | \(D=-Q\) |
| 确定分离 | \(S_M(D)\cdot D<0\) |
| 最近距离 | \(Distance=\min_{P\in M}|P|\) |

再把整个算法的逻辑记住。

```mermaid
flowchart TD
    A[两个凸体] --> B[闵可夫斯基差]
    B --> C[支撑函数获取最远点]
    C --> D[构建单纯形]
    D --> E[计算距离原点最近的特征]
    E --> F{是否包含原点}
    F -->|是| G[发生碰撞]
    F -->|否| H[朝原点继续搜索]
    H --> I{是否找到分离轴}
    I -->|是| J[没有碰撞]
    I -->|否| C
    G --> K[EPA 求解穿透深度]
```

**GJK 的本质，就是通过少量支撑点构建一个不断逼近原点的单纯形，在无需显式生成完整闵可夫斯基差的情况下，完成凸体碰撞检测与距离计算。**

而 GJK 中最需要花时间理解的部分，是**单纯形的最近特征计算、搜索方向更新以及单纯形缩减**。这三部分理解透彻之后，再阅读 UE5 Chaos 的 GJK 源码就会容易很多。
