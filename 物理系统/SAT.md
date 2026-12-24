# 一、什么是 SAT？

SAT（Separating Axis Theorem，**分离轴定理**）是一种用于判断两个凸几何体是否发生碰撞的数学定理，也是游戏物理引擎中非常经典的碰撞检测算法。

主要应用于：

- AABB（轴对齐包围盒）碰撞检测。
- OBB（有向包围盒）碰撞检测。
- 凸多边形碰撞检测。
- 凸多面体碰撞检测。
- 三角形与包围盒碰撞检测。
- 碰撞法线、穿透深度计算。
- 动作游戏中的攻击盒与受击盒检测。

结合前面学习的 GJK、EPA、BVH 等知识，SAT 在物理引擎中的位置如下。

```mermaid
flowchart TD
    A["场景中的物体"] --> B["Broad Phase<br>宽阶段碰撞检测"]
    B --> C["BVH / Dynamic AABB Tree<br>筛选可能碰撞的物体"]
    C --> D["Narrow Phase<br>窄阶段精确检测"]
    D --> E["SAT<br>分离轴检测"]
    D --> F["GJK<br>凸体相交与距离检测"]
    D --> G["特殊几何体检测<br>球体、胶囊体等"]
    F --> H["EPA<br>计算穿透信息"]
    E --> I["接触点与接触流形"]
    H --> I
    G --> I
    I --> J["Solver<br>物理解算器"]
```

其中 SAT 和 GJK 都是非常重要的窄阶段碰撞检测算法。

---

# 二、SAT 的核心原理

## 2.1 什么是分离轴？

SAT 的核心定理非常简单。

**对于两个互不相交的凸几何体，一定存在一个方向，使得两个几何体在该方向上的投影完全分离。**

这个方向就叫作：

**Separating Axis（分离轴）。**

换句话说：

- 只要找到一个投影不重叠的方向，就能证明两个物体没有碰撞。
- 如果所有必要候选轴上的投影都重叠，就能证明两个凸几何体发生相交。

这里约定刚好接触也算相交，穿透深度为 0。

## 2.2 交互演示

下面有两个矩形碰撞盒 A 和 B，可以切换四个候选轴，并移动 B。

观察下方两个物体的投影区间。切换投影轴时，画面会旋转，使当前投影方向始终朝右，方便观察。







建议按以下顺序观察：

1. 保持初始位置，依次选择 Aₓ、Aᵧ、Bₓ，可以看到投影均有重叠。
2. 选择 Bᵧ，可以找到一条分离轴。
3. 将滑块移动到 0.5，两个矩形刚好接触。
4. 继续移动到 1.0，两个矩形产生穿透。

这就是 SAT 最核心的思想。

**将二维、三维空间中的碰撞问题，转换成若干个一维区间的重叠判断。**

---

# 三、为什么 SAT 能判断碰撞？

## 3.1 从数学上理解

假设有两个凸多边形 A 和 B。

选择一个单位向量：

\[
\vec n=(n_x,n_y)
\]

将两个物体分别投影到这个方向上。

得到两个一维区间：

\[
I_A=[A_{min},A_{max}]
\]

\[
I_B=[B_{min},B_{max}]
\]

如果满足：

\[
A_{max}<B_{min}
\]

或者：

\[
B_{max}<A_{min}
\]

那么两个物体一定没有发生碰撞。

对应 C++ 代码非常简单：

```cpp
// 判断两个投影区间是否分离
bool IsSeparated =
    AMax < BMin ||
    BMax < AMin;

if (IsSeparated)
{
    // 找到分离轴，两个物体一定没有碰撞
    return false;
}
```

## 3.2 为什么一个方向分离就足够？

假设 A 和 B 存在一个公共点 P。

那么 P 投影到任意方向后的结果，都必须同时属于 A 和 B 的投影区间。

即：

\[
P\cdot n\in I_A
\]

\[
P\cdot n\in I_B
\]

所以只要两个物体相交，它们在任意方向上的投影就一定存在公共部分。

反过来，如果找到一个方向，两个投影没有公共部分，就说明不存在这样的公共点 P。

这就证明了找到分离轴可以直接排除碰撞。

## 3.3 为什么一个方向重叠却不能证明碰撞？

因为投影会丢失其他维度的信息。

例如：

| 物体 | X 轴投影 | Y 轴投影 |
|---|---|---|
| A | [0, 5] | [0, 3] |
| B | [3, 8] | [5, 8] |

X 轴存在重叠：

\[
[3,5]
\]

但是 Y 轴完全分离。

所以两个物体没有碰撞。

这也是 SAT 的判断逻辑存在明显不对称性的原因。

| 检测结果 | 能否得出最终结论 |
|---|---|
| 一个轴分离 | 一定没有碰撞 |
| 一个轴重叠 | 无法确定 |
| 多个轴重叠 | 无法确定 |
| 完整候选轴集合全部重叠 | 凸几何体相交 |

---

# 四、如何计算物体在轴上的投影？

这一部分主要使用向量点积（Dot Product）。

## 4.1 点积的几何意义

两个向量：

\[
\vec A=(x_1,y_1)
\]

\[
\vec B=(x_2,y_2)
\]

点积为：

\[
\vec A\cdot\vec B=x_1x_2+y_1y_2
\]

也可以表示为：

\[
\vec A\cdot\vec B=|\vec A||\vec B|\cos\theta
\]

如果 B 是单位向量：

\[
|\vec B|=1
\]

那么：

\[
\vec A\cdot\vec B=|\vec A|\cos\theta
\]

这个结果就是 A 在 B 方向上的**有符号投影长度**。

在 UE 中：

```cpp
FVector Point(3, 4, 0);

FVector Axis(1, 0, 0);

// 将 Point 投影到 X 轴
double Projection = FVector::DotProduct(Point, Axis);

// Projection = 3
```

## 4.2 将一个点投影到任意方向

假设有一个点：

\[
P=(3,4)
\]

投影轴为：

\[
N=(0.6,0.8)
\]

计算：

\[
P\cdot N
\]

\[
=3\times0.6+4\times0.8
\]

\[
=5
\]

说明该点在这个单位方向上的投影坐标为 5。

## 4.3 将整个多边形投影到一个方向

假设矩形有四个顶点：

| 顶点 | 坐标 |
|---|---|
| P0 | (1, 1) |
| P1 | (5, 1) |
| P2 | (5, 4) |
| P3 | (1, 4) |

投影轴：

\[
N=(0.6,0.8)
\]

分别计算点积。

| 顶点 | 计算过程 | 投影值 |
|---|---|---:|
| P0 | 1×0.6 + 1×0.8 | 1.4 |
| P1 | 5×0.6 + 1×0.8 | 3.8 |
| P2 | 5×0.6 + 4×0.8 | 6.2 |
| P3 | 1×0.6 + 4×0.8 | 3.8 |

取最小值和最大值：

\[
Min=1.4
\]

\[
Max=6.2
\]

因此该矩形的投影区间为：

\[
\boxed{[1.4,6.2]}
\]

### UE C++ 实现

```cpp
// 一维投影区间
struct FProjection
{
    double Min;
    double Max;
};

// 将凸多边形投影到指定方向
FProjection ProjectPolygon(
    const TArray<FVector2D>& Vertices,
    const FVector2D& Axis)
{
    // 要求顶点数组非空
    check(Vertices.Num() > 0);

    // 使用第一个顶点初始化
    const double First =
        FVector2D::DotProduct(Vertices[0], Axis);

    FProjection Result{First, First};

    // 遍历剩余顶点
    for (int32 i = 1; i < Vertices.Num(); ++i)
    {
        // 计算顶点在当前轴上的投影
        const double Projection =
            FVector2D::DotProduct(Vertices[i], Axis);

        // 更新投影区间
        Result.Min = FMath::Min(Result.Min, Projection);
        Result.Max = FMath::Max(Result.Max, Projection);
    }

    return Result;
}
```

注意，整个过程只需要点积和最大值、最小值比较，无须对投影结果排序。

---

# 五、SAT 最关键的问题，如何寻找分离轴？

理论上，空间中存在无数个方向。

如果每一个方向都需要检测，那么 SAT 就没有实际使用价值。

SAT 在凸多边形和凸多面体上的重要优势，就是只需要检查有限数量的候选轴。

## 5.1 二维凸多边形

对于两个二维凸多边形：

**只需要检测两个多边形所有边的法线方向。**

法线（Normal）就是垂直于某条边的方向。[geometrictools.com](https://www.geometrictools.com/Documentation/MethodOfSeparatingAxes.pdf?utm_source=chatgpt.com)

假设一条边为：

\[
E=(x,y)
\]

那么它的两个垂直方向为：

\[
N_1=(-y,x)
\]

\[
N_2=(y,-x)
\]

通过点积验证：

\[
E\cdot N_1
\]

\[
=x(-y)+yx=0
\]

点积为 0，因此它们相互垂直。

### UE C++ 实现

```cpp
// 当前顶点
FVector2D P1 = Vertices[i];

// 下一个顶点，最后一个顶点连接第一个顶点
FVector2D P2 =
    Vertices[(i + 1) % Vertices.Num()];

// 计算边向量
FVector2D Edge = P2 - P1;

// 将边向量旋转 90 度，得到法线
FVector2D Normal(-Edge.Y, Edge.X);

// 归一化，便于计算真实穿透深度
Normal = Normal.GetSafeNormal();
```

## 5.2 为什么只检查边的法线？

可以想象两个分离的凸多边形逐渐靠近，直到首次接触。

它们可能形成以下接触情况：

- 顶点与边接触。
- 边与边接触。
- 顶点与顶点接触。

对于前两种情况，接触边所在的直线可以作为支撑线，其法线就是潜在分离方向。

对于顶点与顶点接触，可以从相邻边对应的候选方向中找到满足条件的方向。

更严格地说，两个凸多边形的闵可夫斯基差仍然是凸多边形，它的边方向来自原始两个多边形的边。

因此检查这些边的法线，就足以判断原点是否位于闵可夫斯基差内部。

这也是 SAT 与 GJK 在数学上的联系。

## 5.3 为什么要检测两个物体的边？

假设只检测 A 的边法线。

可能出现：

- A 的所有边法线投影都重叠。
- B 的某条边法线投影完全分离。

此时只检查 A 就会产生误判。

前面的交互演示正好展示了这种情况。

## 5.4 不同物体需要检测多少个轴？

| 碰撞组合 | 去重前或常用候选轴数量 |
|---|---:|
| 2D AABB 与 AABB | 2 |
| 2D OBB 与 OBB | 最多 4 |
| 两个三角形 | 最多 6 |
| 三角形与矩形 | 最多 5 |
| 两个正六边形 | 最多 6 个不同方向 |
| N 边形与 M 边形 | 最多 N+M |
| 3D AABB 与 AABB | 3 |
| 3D OBB 与 OBB | 最多 15 |
| 3D OBB 与三角形 | 最多 13 |

为什么矩形有四条边，却只需要两个方向？

因为相对的两条边互相平行。

而且：

\[
N
\]

与：

\[
-N
\]

在分离判断上完全等价，只需要检测其中一个方向。

---

# 六、完整的 SAT 算法流程

以两个二维凸多边形为例。

```mermaid
flowchart TD
    A["输入凸多边形 A、B"] --> B["获取双方所有边的法线"]
    B --> C["选择一条候选轴"]
    C --> D["将 A 和 B 投影到当前轴"]
    D --> E{"投影是否分离？"}
    E -->|是| F["立即返回<br>没有碰撞"]
    E -->|否| G["计算当前轴的推出距离"]
    G --> H["更新最小穿透深度与法线"]
    H --> I{"还有其他候选轴？"}
    I -->|有| C
    I -->|没有| J["发生相交<br>返回法线和穿透深度"]
```

主要分为五步：

1. 获取候选分离轴。
2. 将两个物体投影到当前轴。
3. 判断投影区间是否分离。
4. 如果分离，立即退出。
5. 如果全部重叠，返回碰撞结果。

---

# 七、SAT 如何计算穿透深度和碰撞法线？

这是 SAT 非常重要的能力，也是游戏客户端面试中值得重点掌握的部分。

碰撞检测通常需要获得以下信息。

| 英文 | 中文 | 作用 |
|---|---|---|
| Collision Normal | 碰撞法线 | 确定碰撞方向 |
| Penetration Depth | 穿透深度 | 确定需要推出多远 |
| MTV | 最小平移向量 | 消除物体穿透 |
| Contact Point | 接触点 | 计算接触位置、力矩 |
| Contact Manifold | 接触流形 | 维护多个接触点 |

SAT 可以直接求得前三项，接触点一般需要进一步计算。

## 7.1 计算普通区间的重叠长度

假设两个投影区间：

\[
A=[1,6]
\]

\[
B=[4,9]
\]

重叠部分为：

\[
[4,6]
\]

重叠长度为：

\[
Overlap=6-4=2
\]

普通区间交集长度公式：

\[
Overlap=
\min(A_{max},B_{max})
-
\max(A_{min},B_{min})
\]

对应代码：

```cpp
double Overlap =
    FMath::Min(A.Max, B.Max) -
    FMath::Max(A.Min, B.Min);
```

但是，这个公式存在一个非常容易忽略的问题。

**当一个投影区间完全包含另一个区间时，交集长度不能直接作为推出距离。**

## 7.2 包含情况为什么会出错？

假设：

\[
A=[0,10]
\]

\[
B=[3,5]
\]

B 完全位于 A 内部。

使用普通交集公式：

\[
Overlap=5-3=2
\]

如果将 B 向左移动 2：

\[
B'=[1,3]
\]

此时 B 依然位于 A 内部。

真正需要计算的是 B 向两个方向移动到刚好接触所需的距离。

| 移动方向 | 计算方式 | 移动距离 |
|---|---|---:|
| 向负方向移动 | BMax - AMin | 5 |
| 向正方向移动 | AMax - BMin | 7 |

因此最短推出距离为：

\[
\boxed{5}
\]

正确的通用公式为：

\[
D_+=A_{max}-B_{min}
\]

\[
D_-=B_{max}-A_{min}
\]

如果区间已经确认重叠：

\[
\boxed{Depth=\min(D_+,D_-)}
\]

同时可以根据哪个方向距离更短来确定法线方向。

```cpp
// 固定 A，尝试将 B 推出去

// B 沿正方向移动所需要的距离
double PushPositive = A.Max - B.Min;

// B 沿负方向移动所需要的距离
double PushNegative = B.Max - A.Min;

if (PushPositive < PushNegative)
{
    Depth = PushPositive;
    Normal = Axis;
}
else
{
    Depth = PushNegative;
    Normal = -Axis;
}
```

这个写法同时支持普通重叠与完全包含的情况。

## 7.3 为什么选择所有轴中最小的穿透深度？

假设两个旋转矩形经过四个方向检测，得到以下结果。

| 候选轴 | 推出距离 |
|---|---:|
| A 的 X 轴 | 3.5 |
| A 的 Y 轴 | 2.2 |
| B 的 X 轴 | 1.4 |
| B 的 Y 轴 | 4.0 |

所有方向都重叠，说明发生了穿透。

其中最小推出距离为：

\[
Depth=1.4
\]

对应的 B 的 X 轴方向就是最小平移方向。

在完整候选轴集合、单位轴和纯平移的前提下，这个方向对应闵可夫斯基差中距离原点最近的边界面。

因此沿这个方向移动，可以用最短的平移距离消除穿透。

## 7.4 MTV 最小平移向量

MTV（Minimum Translation Vector，最小平移向量）。

公式：

\[
\boxed{MTV=Normal\times Depth}
\]

假设：

\[
Normal=(0.6,0.8)
\]

\[
Depth=1.4
\]

则：

\[
MTV=(0.84,1.12)
\]

对应 UE C++：

```cpp
// 计算最小平移向量
FVector MTV = CollisionNormal * PenetrationDepth;

// 固定 A，将 B 推到刚好接触的位置
PositionB += MTV;
```

如果两个物体都可以移动，可以按照逆质量分配位置修正量。

```cpp
// 静态物体的逆质量为 0
double InvMassSum = InvMassA + InvMassB;

if (InvMassSum > 0.0)
{
    PositionA -= MTV * (InvMassA / InvMassSum);
    PositionB += MTV * (InvMassB / InvMassSum);
}
```

这是简化的位置修正示例。真正的刚体解算器还需要考虑旋转惯量、接触约束、速度、摩擦力等因素。

---

# 八、二维 SAT 完整 UE C++ 实现

下面实现一个能够返回碰撞法线、穿透深度和 MTV 的二维 SAT。

约定：

- 输入为有效的凸多边形。
- 顶点按照顺时针或逆时针排列。
- 顶点已经转换到同一个坐标空间。
- 固定 A，计算 B 的推出方向。
- 刚好接触算相交。

```cpp
#include "CoreMinimal.h"

// ================================
// SAT 碰撞结果
// ================================
struct FSATResult
{
    // 是否相交
    bool bHit = false;

    // 将 B 推出 A 的单位方向
    FVector2D Normal = FVector2D::ZeroVector;

    // 穿透深度
    double Depth = 0.0;

    // 最小平移向量
    FVector2D GetMTV() const
    {
        return Normal * Depth;
    }
};

// ================================
// 投影区间
// ================================
struct FSATProjection
{
    double Min;
    double Max;
};

// ================================
// 将多边形投影到指定轴
// ================================
static FSATProjection ProjectSAT(
    const TArray<FVector2D>& Polygon,
    const FVector2D& Axis)
{
    double First =
        FVector2D::DotProduct(Polygon[0], Axis);

    FSATProjection Result{First, First};

    for (int32 i = 1; i < Polygon.Num(); ++i)
    {
        double Value =
            FVector2D::DotProduct(Polygon[i], Axis);

        Result.Min = FMath::Min(Result.Min, Value);
        Result.Max = FMath::Max(Result.Max, Value);
    }

    return Result;
}

// ================================
// SAT 主函数
// ================================
static FSATResult CheckSAT(
    const TArray<FVector2D>& A,
    const TArray<FVector2D>& B)
{
    if (A.Num() < 3 || B.Num() < 3)
    {
        return {};
    }

    // 初始化最小穿透深度
    double MinDepth = TNumericLimits<double>::Max();

    FVector2D BestNormal = FVector2D::ZeroVector;

    bool bHasValidAxis = false;

    // 检测某个多边形提供的所有候选轴
    auto TestAxes = [&](const TArray<FVector2D>& Polygon)
    {
        for (int32 i = 0; i < Polygon.Num(); ++i)
        {
            const FVector2D& P1 = Polygon[i];

            const FVector2D& P2 =
                Polygon[(i + 1) % Polygon.Num()];

            // 1. 获取边向量
            FVector2D Edge = P2 - P1;

            // 2. 获取垂直于边的法线
            FVector2D Axis(-Edge.Y, Edge.X);

            // 3. 归一化，跳过零长度的边
            if (!Axis.Normalize())
            {
                continue;
            }

            bHasValidAxis = true;

            // 4. 分别计算两个物体的投影
            FSATProjection PA = ProjectSAT(A, Axis);
            FSATProjection PB = ProjectSAT(B, Axis);

            // 5. 找到分离轴，立即退出
            if (PA.Max < PB.Min || PB.Max < PA.Min)
            {
                return false;
            }

            // 6. 计算两个方向的推出距离
            const double Positive =
                PA.Max - PB.Min;

            const double Negative =
                PB.Max - PA.Min;

            const double Depth =
                FMath::Min(Positive, Negative);

            // 7. 保存最小穿透深度及其方向
            if (Depth < MinDepth)
            {
                MinDepth = Depth;

                BestNormal =
                    Positive <= Negative
                    ? Axis
                    : -Axis;
            }
        }

        return true;
    };

    // 8. 检测 A 和 B 提供的全部候选轴
    if (!TestAxes(A) || !TestAxes(B) || !bHasValidAxis)
    {
        return {};
    }

    // 9. 所有有效候选轴均重叠
    FSATResult Result;

    Result.bHit = true;
    Result.Normal = BestNormal;
    Result.Depth = MinDepth;

    return Result;
}
```

### 调用示例

```cpp
TArray<FVector2D> A =
{
    {0, 0},
    {4, 0},
    {4, 4},
    {0, 4}
};

TArray<FVector2D> B =
{
    {3, 1},
    {7, 1},
    {7, 5},
    {3, 5}
};

FSATResult Result = CheckSAT(A, B);

if (Result.bHit)
{
    UE_LOG(
        LogTemp,
        Warning,
        TEXT("碰撞法线：%s，穿透深度：%f"),
        *Result.Normal.ToString(),
        Result.Depth
    );

    // 消除穿透
    FVector2D MTV = Result.GetMTV();

    for (FVector2D& Vertex : B)
    {
        Vertex += MTV;
    }
}
```

计算结果：

| 属性 | 数值 |
|---|---|
| 是否碰撞 | true |
| 碰撞法线 | (1, 0) |
| 穿透深度 | 1 |
| MTV | (1, 0) |

---

# 九、三维 SAT 原理 ⭐⭐⭐⭐⭐

三维 SAT 是游戏开发中更加重要的部分，特别是 OBB 与 OBB 的碰撞检测。

## 9.1 三维空间需要检测哪些方向？

二维只需要检测边的法线。

三维需要检测三类方向：

1. 物体 A 所有面的法线。
2. 物体 B 所有面的法线。
3. 物体 A 的棱与物体 B 的棱两两叉积得到的方向。

第三类是三维 SAT 最容易被遗漏的部分。[geometrictools.com](https://www.geometrictools.com/Documentation/MethodOfSeparatingAxes.pdf?utm_source=chatgpt.com)

## 9.2 为什么三维还需要叉积？

因为三维空间中存在一种特殊的接触关系。

**Edge-Edge Contact（棱与棱接触）。**

二维空间中，两个不平行的无限延长直线必然相交。

但是三维空间中，两条直线可能：

- 平行。
- 相交。
- 异面。

异面直线既不平行，也不相交。

想象两根长方形木棍在空间中交错放置，一根从另一根上方经过，两者之间存在很小的空隙。

此时可能出现：

- A 的所有面法线投影均重叠。
- B 的所有面法线投影均重叠。
- 只有两条棱共同垂直的方向能够将它们分开。

而这个共同垂直方向可以通过叉积获得。

假设两条棱的方向分别为：

\[
E_A
\]

\[
E_B
\]

那么：

\[
\boxed{N=E_A\times E_B}
\]

叉积满足：

\[
N\cdot E_A=0
\]

\[
N\cdot E_B=0
\]

因此 N 同时垂直于两条棱。

```cpp
// 两条棱的方向
FVector EdgeA;
FVector EdgeB;

// 计算两条棱的共同垂直方向
FVector Axis =
    FVector::CrossProduct(EdgeA, EdgeB);

// 两条棱平行时，叉积为零
if (!Axis.IsNearlyZero())
{
    Axis.Normalize();

    // 使用该方向执行 SAT 检测
}
```

如果遗漏这些叉积方向，就可能把两个实际上分离的 OBB 误判为碰撞。

---

# 十、为什么 OBB 碰撞需要检测 15 个轴？

这是非常经典的游戏开发面试题。

## 10.1 OBB 的数据结构

OBB（Oriented Bounding Box，有向包围盒）。

一个三维 OBB 可以通过以下数据描述：

- Center，中心位置。
- AxisX，局部 X 轴方向。
- AxisY，局部 Y 轴方向。
- AxisZ，局部 Z 轴方向。
- HalfExtent，三个方向的半尺寸。

```cpp
struct FSATBox
{
    // 世界空间中心
    FVector Center;

    // 三个互相垂直的单位方向
    FVector Axis[3];

    // X、Y、Z 三个方向的半尺寸
    FVector HalfExtent;
};
```

需要注意，三个轴必须是正交单位向量，缩放应当体现在半尺寸中。

设两个盒子的方向分别为：

\[
A_0,A_1,A_2
\]

\[
B_0,B_1,B_2
\]

## 10.2 第一组，A 的三个面法线

一个长方体有六个面。

由于相对面的法线方向相反，去重后只保留三个方向。

\[
A_0,A_1,A_2
\]

共 3 个。

## 10.3 第二组，B 的三个面法线

同理：

\[
B_0,B_1,B_2
\]

共 3 个。

## 10.4 第三组，双方棱方向的叉积

OBB 虽然有十二条棱，但是只有三个不同的棱方向。

两两叉积：

|  | B₀ | B₁ | B₂ |
|---|---|---|---|
| A₀ | A₀×B₀ | A₀×B₁ | A₀×B₂ |
| A₁ | A₁×B₀ | A₁×B₁ | A₁×B₂ |
| A₂ | A₂×B₀ | A₂×B₁ | A₂×B₂ |

共：

\[
3\times3=9
\]

因此最终：

\[
\boxed{3+3+9=15}
\]

这就是 OBB 和 OBB 碰撞检测最多需要检查 15 个候选轴的原因。[geometrictools.com](https://www.geometrictools.com/Documentation/DynamicCollisionDetection.pdf?utm_source=chatgpt.com)

注意是**最多 15 个候选轴**。

实际检测过程中可能出现：

- 叉积为零。
- 多个方向相互平行。
- 提前找到分离轴。

因此不一定需要执行完整的 15 次有效投影检测。

---

# 十一、OBB 的投影优化 ⭐⭐⭐⭐⭐

上面介绍的通用方法需要遍历几何体所有顶点。

一个 OBB 有 8 个顶点，如果每个轴都遍历双方顶点，那么一次完整 SAT 可能需要：

\[
15\times8\times2=240
\]

次顶点点积运算。

实际上 OBB 具有非常规则的几何结构，可以直接计算投影半径。

## 11.1 OBB 的顶点公式

设：

- 中心点为 \(C\)。
- 三个单位方向为 \(U_0,U_1,U_2\)。
- 三个半尺寸为 \(e_0,e_1,e_2\)。

OBB 的任意顶点可以表示为：

\[
P=C\pm e_0U_0\pm e_1U_1\pm e_2U_2
\]

投影到方向 N：

\[
P\cdot N=C\cdot N
\pm e_0(U_0\cdot N)
\pm e_1(U_1\cdot N)
\pm e_2(U_2\cdot N)
\]

为了获得最大的投影值，只需要让三个分量都向正方向贡献。

因此可以直接得到投影半径：

\[
\boxed{
R=e_0|U_0\cdot N|
+e_1|U_1\cdot N|
+e_2|U_2\cdot N|
}
\]

中心投影为：

\[
C_p=C\cdot N
\]

最终投影区间：

\[
[C_p-R,C_p+R]
\]

这样就不需要生成八个顶点。

## 11.2 通过中心距离判断碰撞

假设 A 和 B 的中心分别为：

\[
C_A,C_B
\]

中心差：

\[
T=C_B-C_A
\]

它们在 N 方向上的投影中心距离为：

\[
D=|T\cdot N|
\]

双方投影半径：

\[
R_A,R_B
\]

那么判断公式为：

\[
\boxed{
D>R_A+R_B
}
\]

满足公式，说明找到了分离轴。

反之，当前轴上的推出距离为：

\[
\boxed{
Depth=R_A+R_B-D
}
\]

当 N 是单位轴时，Depth 就是当前方向上真实的最短推出距离。

这种计算方式同样支持一个盒子完全包含另一个盒子的情况。

### 数值示例

假设当前投影轴为 X 轴：

| 参数 | 数值 |
|---|---:|
| A 中心投影 | 2 |
| B 中心投影 | 7 |
| A 投影半径 | 3 |
| B 投影半径 | 4 |

中心距离：

\[
D=|7-2|=5
\]

半径之和：

\[
R_A+R_B=3+4=7
\]

穿透深度：

\[
Depth=7-5=2
\]

所以当前方向上两个物体重叠，需要继续检测其他方向。

---

# 十二、三维 OBB SAT 的 UE C++ 实现

下面是一个基于中心投影距离与投影半径的教学实现。

## 12.1 计算投影半径

```cpp
static double GetProjectionRadius(
    const FSATBox& Box,
    const FVector& Axis)
{
    // 局部 X 轴对投影半径的贡献
    double RX =
        Box.HalfExtent.X *
        FMath::Abs(
            FVector::DotProduct(Box.Axis[0], Axis));

    // 局部 Y 轴对投影半径的贡献
    double RY =
        Box.HalfExtent.Y *
        FMath::Abs(
            FVector::DotProduct(Box.Axis[1], Axis));

    // 局部 Z 轴对投影半径的贡献
    double RZ =
        Box.HalfExtent.Z *
        FMath::Abs(
            FVector::DotProduct(Box.Axis[2], Axis));

    return RX + RY + RZ;
}
```

## 12.2 完整 15 轴检测

```cpp
struct FSATResult3D
{
    bool bHit = false;

    FVector Normal = FVector::ZeroVector;

    double Depth = 0.0;

    FVector GetMTV() const
    {
        return Normal * Depth;
    }
};

static FSATResult3D CheckOBB(
    const FSATBox& A,
    const FSATBox& B)
{
    // 从 A 中心指向 B 中心
    const FVector Delta = B.Center - A.Center;

    double MinDepth = TNumericLimits<double>::Max();

    FVector BestNormal = FVector::ZeroVector;

    // 检测单个候选轴
    auto TestAxis = [&](FVector Axis)
    {
        const double LengthSq = Axis.SizeSquared();

        // 跳过平行或极度接近平行的棱产生的退化轴
        if (LengthSq < 1e-16)
        {
            return true;
        }

        // 归一化，保证不同轴的 Depth 可以直接比较
        Axis /= FMath::Sqrt(LengthSq);

        // 计算双方投影半径
        const double RA =
            GetProjectionRadius(A, Axis);

        const double RB =
            GetProjectionRadius(B, Axis);

        // 中心差在当前方向上的有符号投影
        const double SignedDistance =
            FVector::DotProduct(Delta, Axis);

        const double Distance =
            FMath::Abs(SignedDistance);

        // 当前方向的穿透深度
        const double Depth = RA + RB - Distance;

        // 找到分离轴
        if (Depth < 0.0)
        {
            return false;
        }

        // 保存最小穿透深度
        if (Depth < MinDepth)
        {
            MinDepth = Depth;

            // 保证法线对应将 B 推出 A 的方向
            BestNormal =
                SignedDistance >= 0.0
                ? Axis
                : -Axis;
        }

        return true;
    };

    // ================================
    // 第一组：A 的三个面法线
    // ================================
    for (int32 i = 0; i < 3; ++i)
    {
        if (!TestAxis(A.Axis[i]))
        {
            return {};
        }
    }

    // ================================
    // 第二组：B 的三个面法线
    // ================================
    for (int32 i = 0; i < 3; ++i)
    {
        if (!TestAxis(B.Axis[i]))
        {
            return {};
        }
    }

    // ================================
    // 第三组：9 个棱叉积方向
    // ================================
    for (int32 i = 0; i < 3; ++i)
    {
        for (int32 j = 0; j < 3; ++j)
        {
            FVector Axis =
                FVector::CrossProduct(
                    A.Axis[i],
                    B.Axis[j]
                );

            if (!TestAxis(Axis))
            {
                return {};
            }
        }
    }

    // 所有有效候选轴均重叠
    FSATResult3D Result;

    Result.bHit = true;
    Result.Normal = BestNormal;
    Result.Depth = MinDepth;

    return Result;
}
```

以上代码用于学习算法，未在 UE 工程中编译验证。实际项目还需要针对场景尺度处理浮点容差、近似平行轴、非法输入和接触法线稳定性。

## 12.3 从 UE Transform 构建 OBB

```cpp
static FSATBox MakeOBB(
    const FTransform& Transform,
    const FVector& LocalHalfExtent)
{
    FSATBox Box;

    // 假设局部碰撞盒中心位于局部原点
    Box.Center = Transform.GetLocation();

    // 获取旋转四元数
    const FQuat Rotation = Transform.GetRotation();

    // 获取三个世界空间单位方向
    Box.Axis[0] = Rotation.GetAxisX();
    Box.Axis[1] = Rotation.GetAxisY();
    Box.Axis[2] = Rotation.GetAxisZ();

    // 将缩放应用到半尺寸
    Box.HalfExtent =
        LocalHalfExtent.GetAbs() *
        Transform.GetScale3D().GetAbs();

    return Box;
}
```

如果碰撞盒存在局部中心偏移，还需要使用：

```cpp
Box.Center =
    Transform.TransformPosition(LocalCenter);
```

---

# 十三、SAT 如何计算碰撞接触点？

SAT 得到碰撞法线和穿透深度后，还需要考虑接触点。

假设一个箱子平放在地面上。

如果只使用一个接触点进行解算，可能导致：

- 箱子晃动。
- 不自然旋转。
- 堆叠不稳定。
- 接触位置不断变化。

因此物理引擎通常会生成 Contact Manifold（接触流形）。

## 13.1 面与面接触

常用方法为 Clipping（裁剪算法）。

```mermaid
flowchart TD
    A["SAT 得到最小穿透轴"] --> B["确定参考面 Reference Face"]
    B --> C["选择入射面 Incident Face"]
    C --> D["使用参考面的侧平面裁剪入射面"]
    D --> E["筛选有效接触点"]
    E --> F["生成 Contact Manifold"]
    F --> G["交给物理解算器"]
```

主要步骤：

1. 根据最小穿透轴选择参考面。
2. 在另一个物体上找到法线与参考面法线最相反的面。
3. 使用参考面的侧平面对入射面进行裁剪。
4. 根据参考面距离筛选接触点。
5. 必要时缩减接触点数量，保留具有代表性的接触点。

## 13.2 棱与棱接触

如果 SAT 返回的最小穿透轴来自两条棱的叉积，则通常需要：

1. 找到双方对应的支撑棱。
2. 计算两条线段上的最近点。
3. 根据最近点构建接触信息。

一般会得到一个主要接触点。

因此要记住：

**SAT 得到了碰撞法线和穿透深度，并不代表已经完成刚体碰撞解算。**

---

# 十四、SAT 与 GJK、EPA 的数学关系

这一部分建议和前面学习的 GJK、EPA 放在一起理解。

## 14.1 闵可夫斯基差

两个凸几何体 A 和 B 的闵可夫斯基差为：

\[
M=A-B
\]

即：

\[
M=\{a-b\mid a\in A,b\in B\}
\]

两个物体相交的充要条件为：

\[
\boxed{0\in A-B}
\]

也就是闵可夫斯基差包含原点。

## 14.2 SAT 如何理解这个问题？

假设 A 在某个方向上的投影为：

\[
[A_{min},A_{max}]
\]

B 的投影为：

\[
[B_{min},B_{max}]
\]

那么闵可夫斯基差在该方向上的投影为：

\[
[A_{min}-B_{max},A_{max}-B_{min}]
\]

如果这个区间不包含 0，就代表两个物体在当前方向上分离。

也就是说，SAT 的每一次投影检测，都可以理解为检查原点是否满足闵可夫斯基差在该方向上的区间约束。

## 14.3 三种算法的不同思路

```mermaid
flowchart TD
    A["两个凸几何体 A、B"] --> B["闵可夫斯基差 A-B"]
    B --> C["SAT"]
    B --> D["GJK"]
    C --> E["枚举候选方向<br>检查投影区间"]
    D --> F["通过 Support 支撑函数<br>迭代构造单纯形"]
    E --> G["判断相交并计算最小推出距离"]
    F --> H{"是否相交？"}
    H -->|否| I["可计算最近距离"]
    H -->|是| J["EPA 扩展多面体"]
    J --> K["寻找距离原点最近的边界"]
    K --> L["计算穿透深度与法线"]
```

GJK 通过支撑函数进行迭代搜索，EPA 通常在获得包围原点的有效初始多面体后，进一步获取穿透深度和方向。[dyn4j.org](https://dyn4j.org/2010/05/epa-expanding-polytope-algorithm/?utm_source=chatgpt.com)

## 14.4 SAT、GJK、EPA 对比

| 对比项 | SAT | GJK | EPA |
|---|---|---|---|
| 中文名称 | 分离轴定理 | GJK 距离与相交算法 | 扩展多面体算法 |
| 核心思想 | 投影区间检测 | 单纯形迭代逼近 | 扩展多面体寻找最近边界 |
| 判断是否相交 | 支持 | 支持 | 通常依赖已有相交结果 |
| 计算穿透深度 | 支持 | 基础版本通常不提供 | 支持 |
| 计算碰撞法线 | 支持 | 可求分离方向 | 支持 |
| 分离时最近距离 | 基础版本不直接提供 | 支持 | 不适用 |
| 是否需要显式候选轴 | 需要 | 不需要 | 不需要预先枚举 |
| 是否依赖支撑函数 | 可选 | 需要 | 需要 |
| 复杂凸多面体 | 候选轴可能很多 | 比较适合 | 常与 GJK 配合 |
| OBB 碰撞 | 非常适合 | 适合 | 按需求配合 |
| 实现难度 | 较低 | 较高 | 高 |
| 数值稳定性处理 | 退化轴、平行轴 | 单纯形退化、收敛 | 退化面、精度、收敛 |

一个重要结论：

- 规则盒子碰撞，SAT 非常具有优势。
- 复杂凸几何体碰撞，GJK 通常更容易构建统一接口。
- 已经确认发生穿透，需要进一步获取穿透信息，可以使用 EPA。

具体性能还需要结合几何体复杂度、缓存策略和实现进行测试。

---

# 十五、SAT 的时间复杂度

## 15.1 二维凸多边形

假设：

- A 有 N 个顶点。
- B 有 M 个顶点。

候选轴数量最多为：

\[
N+M
\]

每次投影需要遍历：

\[
N+M
\]

个顶点。

因此朴素实现的时间复杂度为：

\[
\boxed{O((N+M)^2)}
\]

如果两个多边形顶点数量相同，都为 N，则为：

\[
O(N^2)
\]

## 15.2 三维凸多面体

假设：

- \(F_A,F_B\) 为双方的面数量。
- \(E_A,E_B\) 为双方的棱数量。
- \(V_A,V_B\) 为双方的顶点数量。

朴素候选轴数量为：

\[
F_A+F_B+E_AE_B
\]

每个方向遍历双方顶点，因此总体复杂度为：

\[
O((F_A+F_B+E_AE_B)(V_A+V_B))
\]

对于复杂凸多面体，棱叉积的数量可能非常庞大。

这也是三维复杂凸体经常考虑 GJK 的原因之一。

## 15.3 OBB

OBB 最多检测 15 个轴，每个轴可以直接计算投影半径。

因此时间复杂度为：

\[
\boxed{O(1)}
\]

空间复杂度也可以做到：

\[
O(1)
\]

---

# 十六、SAT 常用性能优化

## 16.1 Early Out（提前退出）⭐⭐⭐⭐⭐

只要发现一个分离轴，立即退出。

```cpp
if (Distance > RadiusA + RadiusB)
{
    return false;
}
```

对于大量实际没有发生碰撞的物体，这种优化非常有效。

## 16.2 缓存上一帧的分离轴 ⭐⭐⭐⭐⭐

利用 Temporal Coherence（时间相干性）。

假设上一帧两个物体在某个方向上分离，相邻两帧的运动变化通常比较小。

那么下一帧优先检测上一帧的分离轴。

```cpp
// 优先检测上一帧的分离方向
if (HasCachedAxis)
{
    if (IsSeparatedOnAxis(A, B, CachedAxis))
    {
        return false;
    }
}

// 缓存轴无法排除碰撞时
// 再执行完整 SAT
return FullSAT(A, B);
```

即使物体发生了旋转，缓存的旧世界空间方向仍然可以用于快速排除碰撞。

如果该方向已经重叠，则必须继续检测当前完整候选轴集合。

## 16.3 避免重复方向

平行轴、反向轴在分离检测上具有相同作用。

对于单位方向，可以通过点积判断平行程度。

```cpp
double Dot = FMath::Abs(
    FVector::DotProduct(Axis1, Axis2)
);

if (Dot > 1.0 - Epsilon)
{
    // 两个轴非常接近平行
}
```

实际项目需要谨慎使用近似去重，因为两个接近平行的方向仍可能存在不同检测结果。

对于只有 15 个候选轴的 OBB，额外去重成本有时甚至高于直接执行检测。

## 16.4 仅判断碰撞时避免归一化

如果只判断是否发生碰撞，可以使用非单位轴。

假设：

\[
N'=kN
\]

那么双方投影都会按照相同的比例缩放，区间是否重叠不变。

因此：

```cpp
// 仅进行布尔碰撞检测
FVector Axis = FVector::CrossProduct(A, B);

// 不一定需要 Normalize
```

但是，如果需要比较不同方向的穿透深度，就必须考虑轴长度。

\[
Depth_{real}=\frac{Depth_{raw}}{|N|}
\]

否则不同尺度的轴无法正确比较。

还可以使用平方形式减少开方运算。

\[
Depth_{real}^2=
\frac{Depth_{raw}^2}{N\cdot N}
\]

先完成分离判断，再比较非负穿透深度的平方，最后只归一化最终选中的轴。

## 16.5 OBB 旋转矩阵优化

高性能 OBB SAT 实现经常预计算一个 3×3 的相对旋转矩阵。

\[
R_{ij}=A_i\cdot B_j
\]

即：

\[
R=
\begin{bmatrix}
A_0\cdot B_0&A_0\cdot B_1&A_0\cdot B_2\\
A_1\cdot B_0&A_1\cdot B_1&A_1\cdot B_2\\
A_2\cdot B_0&A_2\cdot B_1&A_2\cdot B_2
\end{bmatrix}
\]

然后将中心差转换到 A 的局部空间。

\[
T_i=(C_B-C_A)\cdot A_i
\]

检测 A 的第一个轴时：

\[
R_A=a_0
\]

\[
R_B=b_0|R_{00}|+
b_1|R_{01}|+
b_2|R_{02}|
\]

判断：

\[
|T_0|>R_A+R_B
\]

通过这种方式可以大量复用点积结果，并将另外九个叉积轴的检测展开成标量运算。

对于大量 OBB 检测，还可以结合 SIMD（单指令多数据）进一步优化。

---

# 十七、SAT 在 UE5 动作游戏中的应用

## 17.1 近战武器攻击检测

以鸣潮类动作游戏为例，假设角色挥动一把长剑。

武器可以绑定一个旋转盒子：

- 长度 150 cm。
- 宽度 12 cm。
- 厚度 5 cm。
- 方向随武器骨骼变化。

敌人身体可以配置多个受击盒。

| 身体部位 | 碰撞形状 |
|---|---|
| 头部 | Sphere |
| 胸部 | OBB |
| 手臂 | Capsule |
| 腿部 | Capsule |
| Boss 弱点 | OBB |

如果武器攻击盒和敌人受击盒都是 OBB，就可以使用 SAT 进行精确判断。

```mermaid
flowchart TD
    A["AnimNotifyState<br>开启攻击窗口"] --> B["获取武器 Socket 变换"]
    B --> C["更新攻击 OBB"]
    C --> D["宽阶段筛选附近敌人"]
    D --> E["获取敌人的受击盒"]
    E --> F["OBB SAT 精确检测"]
    F --> G{"是否命中？"}
    G -->|否| H["继续检测"]
    G -->|是| I["命中去重与战斗规则判断"]
    I --> J["伤害、受击、特效处理"]
```

这里是一个可选的商业项目架构示例，并不代表某款具体游戏的内部实现。

## 17.2 SAT 能否解决高速武器穿透？

普通静态 SAT 无法保证解决。

假设：

| 时间 | 武器位置 | 检测结果 |
|---|---:|---|
| 第 1 帧 | X=0 | 未碰撞 |
| 两帧之间 | X=50 | 穿过敌人 |
| 第 2 帧 | X=100 | 未碰撞 |

敌人位于 X=50。

由于普通 SAT 只检测当前时刻的几何体，两帧都可能返回没有碰撞。

这种现象称为：

**Tunneling（穿隧现象）。**

常用解决方案包括：

| 方案 | 原理 |
|---|---|
| Substep | 在两帧之间增加采样次数 |
| Sphere Sweep | 沿运动轨迹扫掠球体 |
| Capsule Sweep | 沿运动轨迹扫掠胶囊体 |
| Box Sweep | 沿运动轨迹扫掠盒子 |
| Swept SAT | 计算运动过程中各投影区间的重叠时间 |
| CCD | 连续碰撞检测 |

UE 提供了 `SweepMultiByChannel` 等查询接口，支持 Box、Sphere 和 Capsule 等形状。对于高速旋转武器，需要注意常规 Sweep 接口只传入一个旋转参数，无法直接描述完整的连续旋转轨迹。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/UWorld/SweepMultiByChannel?application_version=5.5\&utm_source=chatgpt.com)

## 17.3 UE5 Chaos 中的 SAT

UE5 的 Chaos 物理系统中存在与 SAT 相关的实现。

例如 Epic 官方公开的以下函数：

| 函数 | 作用 |
|---|---|
| `Chaos::Private::SATConvexTriangle` | 使用 SAT 计算凸体与三角形接触 |
| `Chaos::Private::ProjectOntoAxis` | 将几何体投影到指定轴 |
| `FSeparatingAxisPointCheck` | AABB 与凸多边形相交检测 |

可以重点阅读以下源码文件：

```cpp
Chaos/Collision/SATConvexTriangle.h

Chaos/Collision/ConvexContactPointUtilities.h
```

这些接口展示了 SAT 在 Chaos 中的实际应用。具体碰撞组合采用何种算法，需要结合对应引擎版本和调用路径分析。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Chaos/Chaos__Private__SATConvexTriangl-?lang=en-US\&utm_source=chatgpt.com)

---

# 十八、SAT 的局限性

## 18.1 无法直接准确处理任意凹多边形

SAT 的完整相交判定建立在凸几何体的性质之上。

例如一个 U 形凹多边形，另一个小矩形位于 U 形内部的空隙。

虽然两个物体实际上没有接触，但是它们在所有方向上的投影都可能重叠。

此时直接使用普通 SAT 会产生误判。

常见解决方式为 Convex Decomposition（凸分解）。

```mermaid
flowchart TD
    A["复杂凹形碰撞体"] --> B["凸分解"]
    B --> C["凸体 A"]
    B --> D["凸体 B"]
    B --> E["凸体 C"]
    C --> F["分别进行 SAT 或 GJK"]
    D --> F
    E --> F
    F --> G["合并碰撞结果"]
```

## 18.2 圆形和球体需要特殊处理

圆形不存在有限数量的边法线。

例如二维圆与凸多边形检测，除了多边形的边法线之外，还需要考虑圆心与最近顶点之间的方向，以处理顶点附近的分离情况。

对于球体与球体，直接比较中心距离通常更加简单。

\[
|C_A-C_B|^2\leq(R_A+R_B)^2
\]

```cpp
bool bHit =
    FVector::DistSquared(CenterA, CenterB)
    <= FMath::Square(RadiusA + RadiusB);
```

## 18.3 浮点精度问题

物体刚好接触时，浮点误差可能导致：

- 当前帧检测到碰撞。
- 下一帧检测不到碰撞。
- 碰撞法线反复变化。
- 物体出现轻微抖动。

可以引入一定的容差。

```cpp
// 示例容差，需要结合实际世界单位调整
constexpr double Tolerance = 0.001;

if (Distance > RA + RB + Tolerance)
{
    return false;
}

// 容差范围内按接触处理
Depth = FMath::Max(0.0, RA + RB - Distance);
```

这里假设投影轴已经归一化。

---

# 十九、SAT 高频面试题及答案

## 1. 什么是 SAT？⭐⭐⭐⭐⭐

SAT 是分离轴定理，用于判断两个凸几何体是否相交。

将两个物体投影到若干候选方向上，只要存在一个方向使投影区间完全分离，就说明两个物体没有碰撞。如果所有必要候选方向上的投影均重叠，则两个凸几何体相交。

---

## 2. 为什么二维 SAT 只需要检测边的法线？⭐⭐⭐⭐⭐

因为两个凸多边形的闵可夫斯基差仍然是凸多边形，其边方向来自原始多边形的边。

判断原点是否位于该凸多边形内部，只需要检查所有边对应的半空间约束，因此检测双方边的法线就足够。

---

## 3. 为什么三维 OBB 需要检测 15 个轴？⭐⭐⭐⭐⭐

分别为：

- A 的三个面法线。
- B 的三个面法线。
- 双方三个棱方向两两叉积产生的九个方向。

\[
3+3+3\times3=15
\]

---

## 4. 为什么三维不能只检测六个面法线？⭐⭐⭐⭐⭐

因为三维空间存在异面棱。

两个 OBB 可能在所有面法线上的投影均重叠，却在某两条棱共同垂直的方向上分离。

因此需要补充棱与棱的叉积方向。

---

## 5. SAT 如何计算穿透深度？⭐⭐⭐⭐⭐

对于每个单位候选轴，计算双方投影区间向正方向和负方向分离所需的距离。

取两者中较小的值，再从所有候选轴中选择最小值。

对应方向为碰撞法线，最小值为穿透深度。

需要特别处理投影区间完全包含的情况。

---

## 6. SAT 是否必须归一化？⭐⭐⭐⭐⭐

如果只判断布尔碰撞结果，可以不归一化。

如果需要比较不同方向的穿透深度，则必须归一化，或者在比较时除以对应轴的长度。

---

## 7. SAT 为什么不能直接处理凹多边形？⭐⭐⭐⭐

因为不相交的凹多边形之间不一定存在一条能够完全分开它们的直线或平面。

即使所有方向上的投影都重叠，凹多边形也可能没有实际接触。

通常通过凸分解解决。

---

## 8. SAT 和 GJK 应该如何选择？⭐⭐⭐⭐⭐

对于 AABB、OBB、简单凸多边形等候选轴数量较少的物体，SAT 实现简单，性能比较稳定。

对于复杂凸多面体，SAT 需要处理大量面法线和棱叉积方向，GJK 通过支撑函数进行迭代搜索，通常更适合构建通用凸体碰撞检测系统。

需要进一步获取穿透信息时，可以配合 EPA。

---

## 9. SAT 如何优化性能？⭐⭐⭐⭐⭐

主要方法包括：

- 找到分离轴立即退出。
- 优先检测上一帧的分离轴。
- 删除重复候选轴。
- 仅判断碰撞时避免归一化。
- 使用 OBB 投影半径公式。
- 预计算相对旋转矩阵。
- 使用 SIMD 并行计算。
- 配合 BVH、Dynamic AABB Tree 减少窄阶段检测次数。

---

## 10. SAT 能否计算两个物体的最近距离？⭐⭐⭐⭐

基础 SAT 可以计算物体在某个方向上的投影间隙。

但是该间隙不一定等于两个物体真正的欧氏最近距离。

例如两个沿对角线分离的 AABB，在 X、Y 轴上的间隙都是 3，而实际最近距离为：

\[
\sqrt{3^2+3^2}=3\sqrt2
\]

因此需要精确最近距离时，可以考虑 GJK Distance 等算法。

---

# 二十、总结

SAT 最需要掌握以下六个公式。

| 核心知识 | 公式 |
|---|---|
| 点在单位轴上的投影 | \(P\cdot N\) |
| 二维边法线 | \(N=(-E_y,E_x)\) |
| 三维棱叉积轴 | \(N=E_A\times E_B\) |
| 投影区间分离条件 | \(A_{max}<B_{min}\) 或 \(B_{max}<A_{min}\) |
| OBB 投影半径 | \(R=\sum e_i|U_i\cdot N|\) |
| 最小平移向量 | \(MTV=Normal\times Depth\) |

最后，将最近学习的碰撞检测算法串联起来。

| 算法 | 核心解决的问题 |
|---|---|
| KD-Tree | 空间划分、邻近查询 |
| BVH | 快速排除大量不相关物体 |
| Dynamic AABB Tree | 动态物体的宽阶段碰撞检测 |
| SAT | 通过分离轴判断凸体碰撞 |
| GJK | 通过单纯形判断凸体相交及距离 |
| EPA | 计算凸体穿透深度和方向 |
| Clipping | 生成碰撞接触点 |
| CCD | 解决高速运动漏检 |
| Sequential Impulse | 迭代求解刚体接触约束 |

**对于 UE5 动作游戏客户端面试，SAT 最值得重点掌握的是二维边法线、三维 15 个候选轴、叉积存在的原因、OBB 投影半径优化、MTV 的计算，以及 SAT 和 GJK、EPA 的区别。**
