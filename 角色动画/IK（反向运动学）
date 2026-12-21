# 一、什么是 IK（反向运动学）

IK（Inverse Kinematics，逆向运动学），游戏开发中也经常称为反向动力学。

它是骨骼动画系统中非常重要的一项技术，主要用于解决**预先制作好的动画无法完全适应游戏运行时环境的问题**。

例如在《鸣潮》这类动作游戏中，有很多适合使用 IK 的场景。

| 应用场景 | IK 的作用 |
|---|---|
| 角色站在斜坡上 | 调整脚掌角度，使脚掌贴合地面 |
| 角色站在楼梯上 | 调整双腿高度，避免脚部悬空 |
| 角色双手持剑 | 保证副手始终握住剑柄 |
| 角色持枪瞄准 | 调整手臂、肩膀和脊柱 |
| 角色攀爬 | 使手脚准确接触攀爬点 |
| 角色注视敌人 | 调整头部和脊柱朝向 |
| 角色攻击敌人 | 调整攻击末端的位置 |
| 角色移动滑步 | 在脚部支撑阶段锁定落脚点 |
| 不同身高角色交互 | 动态调整双方的接触位置 |
| 多足怪物移动 | 根据地形动态调整每条腿 |

严格来说，IK 属于运动学，主要计算骨骼的位置和旋转，不涉及质量、受力、力矩等动力学计算。

---

# 二、FK 和 IK 的区别（★★★★★）

想要理解 IK，必须先理解 FK。

## 2.1 FK（Forward Kinematics，正向运动学）

假设角色拥有以下手臂骨骼。

```mermaid
flowchart TD
    A["锁骨 Clavicle"] --> B["上臂 UpperArm"]
    B --> C["前臂 LowerArm"]
    C --> D["手掌 Hand"]
    D --> E["手指 Fingers"]
```

当我们旋转上臂骨骼时，前臂、手掌、手指都会跟着运动。

当我们旋转前臂骨骼时，手掌、手指也会跟着运动。

这就是 FK。

**已知父骨骼和各级骨骼的局部变换，逐级计算子骨骼的最终变换。**

例如动画师制作挥剑动画时，可以分别调整：

- 肩膀旋转 30°。
- 上臂旋转 45°。
- 前臂旋转 60°。
- 手腕旋转 15°。

最终手掌的位置由这些旋转共同决定。

### FK 的数学原理

使用列向量的数学记法：

\[
M_{child}^{world}
=
M_{parent}^{world}
M_{child}^{local}
\]

其中：

- \(M_{child}^{world}\)：子骨骼世界变换。
- \(M_{parent}^{world}\)：父骨骼世界变换。
- \(M_{child}^{local}\)：子骨骼相对于父骨骼的局部变换。

那么手掌的世界变换就是：

\[
M_{Hand}^{world}
=
M_{Shoulder}^{world}
M_{UpperArm}^{local}
M_{LowerArm}^{local}
M_{Hand}^{local}
\]

在 UE 中，使用 `FTransform` 的乘法约定，代码可以写成：

```cpp
// 上臂世界变换
FTransform UpperArmWorld =
    UpperArmLocal * ShoulderWorld;

// 前臂世界变换
FTransform LowerArmWorld =
    LowerArmLocal * UpperArmWorld;

// 手掌世界变换
FTransform HandWorld =
    HandLocal * LowerArmWorld;
```

这也是普通骨骼动画层级变换的基础。

### FK 存在的问题

假设现在桌子上有一个杯子，角色需要伸手去拿。

杯子的位置是动态变化的。

如果完全使用 FK，就需要计算：

- 肩膀应该旋转多少度？
- 上臂应该旋转多少度？
- 前臂应该旋转多少度？
- 手腕应该旋转多少度？

并且这些旋转之间还会互相影响。

这时候就非常适合使用 IK。

---

## 2.2 IK（Inverse Kinematics，逆向运动学）

IK 的思路正好相反。

我们直接告诉骨骼系统：

> 我希望角色的手掌到达杯子所在的位置，至于手臂应该怎么弯曲，由算法计算。

```mermaid
flowchart TD
    A["杯子所在的位置"] --> B["设置手掌目标位置"]
    B --> C["IK 求解器"]
    D["上臂与前臂长度"] --> C
    E["关节旋转限制"] --> C
    F["肘部弯曲方向"] --> C
    C --> G["计算上臂旋转"]
    C --> H["计算前臂旋转"]
    C --> I["调整手掌姿态"]
    G --> J["最终骨骼姿势"]
    H --> J
    I --> J
```

下面可以直接拖动距离，观察 IK 如何改变手臂姿势。尤其注意目标距离超过 80 cm 时的情况，以及反转肘部弯曲方向后的变化。



这就是最常见的 Two Bone IK（双骨骼逆向运动学）。

---

## 2.3 FK 和 IK 对比

| 对比项 | FK 正向运动学 | IK 逆向运动学 |
|---|---|---|
| 已知条件 | 骨骼旋转、局部变换 | 末端目标位置、约束 |
| 求解结果 | 末端位置 | 骨骼姿势 |
| 控制方式 | 逐级控制骨骼 | 直接控制目标 |
| 计算复杂度 | 较低 | 取决于求解算法 |
| 动画表现力 | 容易精细控制 | 依赖约束和目标设置 |
| 环境适应性 | 较弱 | 较强 |
| 是否可能存在多解 | 给定完整变换后结果确定 | 可能存在多个解 |
| 常见应用 | 跑步、攻击、受击动画 | 脚部贴地、握持、攀爬 |

实际商业游戏通常采用：

**基础动画（FK）+ 运行时 IK 修正 + 动画混合。**

这样既能保留动画师设计的动作表现，又能适应动态环境。

---

# 三、IK 的核心概念（★★★★★）

以 UE5 中的手臂骨骼为例。

| 英文 | 中文 | 对应实例 |
|---|---|---|
| Root | 骨骼链根节点 | 肩关节 |
| Joint | 中间关节 | 肘关节 |
| End Effector | 末端执行器 | 手腕 |
| Effector Target | 末端目标 | 武器握持点 |
| Pole Vector | 极向量、弯曲参考方向 | 肘部朝向 |
| Joint Target | 关节参考目标 | 控制肘部弯曲的参考点 |
| Bone Chain | 骨骼链 | 上臂、前臂、手掌 |
| Solver | 求解器 | Two Bone IK、FABRIK |
| Constraint | 约束 | 关节旋转限制 |
| Alpha | 混合权重 | IK 生效程度 |
| Iteration | 迭代次数 | 最大求解次数 |
| Precision | 求解精度 | 允许的末端误差 |

其中最重要的是 **Effector Target 和 Joint Target**。

## 3.1 Effector Target（末端目标）

决定手掌或者脚掌希望到达什么位置。

例如：

```cpp
// 获取武器左手握持点的世界位置
FVector TargetLocation =
    WeaponMesh->GetSocketLocation(
        TEXT("LeftHandSocket")
    );
```

随后将这个位置作为左手 IK 的目标。

---

## 3.2 Joint Target（关节参考目标）

这是很多初学者最容易忽略的参数。

假设肩膀位置固定，手掌位置也固定。

那么肘部位置是否唯一？

**不唯一。**

你的手掌保持在同一个位置，肘部仍然可以向外、向内或者向上移动。

在三维空间中，如果只考虑两段骨骼长度，肘关节的可选位置通常会形成一个圆。

因此，仅仅告诉 IK 手掌应该到达哪里，还不足以确定整条手臂的姿势。

需要额外提供一个弯曲参考方向。

例如：

```cpp
// 角色右方
FVector Right = Character->GetActorRightVector();

// 左手肘部向角色左侧弯曲
FVector JointTarget =
    ShoulderLocation - Right * 50.0f;
```

Joint Target 并不要求肘关节必须到达这个坐标，它主要用于确定关节弯曲的方向。

在 UE5 的 Two Bone IK 节点中，Effector Location 控制末端位置，Joint Target Location 控制中间关节的弯曲方向。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/animation-blueprint-two-bone-ik-in-unreal-engine?utm_source=chatgpt.com)

如果设置不合理，就可能出现：

- 膝盖向后弯曲。
- 手肘突然翻转。
- 手臂穿过身体。
- 角色转身时膝盖抖动。

---

# 四、Two Bone IK 双骨骼 IK 数学原理（★★★★★）

这是游戏客户端开发中最值得深入掌握的 IK 算法。

它非常适合人形角色的四肢。

| 骨骼链 | 根节点 A | 中间关节 B | 末端 C |
|---|---|---|---|
| 手臂 | 肩膀 | 肘关节 | 手腕 |
| 腿部 | 髋关节 | 膝关节 | 脚踝 |

虽然名字叫 Two Bone IK，但它涉及三个关节位置、两段骨骼。

## 4.1 已知条件

假设：

- A 为肩膀位置。
- B 为需要求解的肘关节位置。
- C 为手腕位置。
- T 为目标位置。
- P 为肘部参考目标。
- \(L_1\) 为上臂长度。
- \(L_2\) 为前臂长度。

目标是让：

\[
C=T
\]

并且保持骨骼长度：

\[
|B-A|=L_1
\]

\[
|C-B|=L_2
\]

那么问题就转换成了一个三角形求解问题。

---

## 4.2 第一步：计算目标距离

\[
D=|T-A|
\]

对应 C++：

```cpp
// 肩膀指向目标的向量
FVector ToTarget = Target - Root;

// 肩膀到目标的距离
float Distance = ToTarget.Size();

// 肩膀指向目标的单位方向
FVector Direction = ToTarget.GetSafeNormal();
```

---

## 4.3 第二步：判断目标是否可达

假设：

- 上臂长度 40 cm。
- 前臂长度 40 cm。

那么手臂最大长度就是：

\[
D_{max}=40+40=80
\]

如果目标距离是 100 cm，就算手臂完全伸直也够不到。

对于一般情况，目标距离必须满足：

\[
|L_1-L_2|\leq D\leq L_1+L_2
\]

例如：

| 上臂长度 | 前臂长度 | 目标距离 | 是否可达 |
|---:|---:|---:|---|
| 40 | 40 | 60 | 可以 |
| 40 | 40 | 80 | 可以，完全伸直 |
| 40 | 40 | 100 | 不可以 |
| 50 | 30 | 10 | 不可以，无法完全折叠 |
| 50 | 30 | 30 | 可以 |

当目标不可达时，可以选择：

- 将目标限制在最大可达范围内。
- 允许骨骼适当拉伸。
- 移动肩膀或者骨盆。
- 使用全身 IK。
- 让角色移动到更合适的位置。

UE 的 Two Bone IK 节点提供了 `Allow Stretching` 等参数控制骨骼拉伸。

---

## 4.4 第三步：利用余弦定理求解

已知三角形的三条边：

\[
L_1,\quad L_2,\quad D
\]

假设肩膀处，上臂与目标方向的夹角为 \(\theta\)。

根据余弦定理：

\[
L_2^2=L_1^2+D^2-2L_1D\cos\theta
\]

整理得到：

\[
\boxed{
\cos\theta=
\frac{L_1^2+D^2-L_2^2}{2L_1D}
}
\]

所以：

\[
\theta=
\arccos\left(
\frac{L_1^2+D^2-L_2^2}{2L_1D}
\right)
\]

同理，肘关节的三角形内角为：

\[
\beta=
\arccos\left(
\frac{L_1^2+L_2^2-D^2}{2L_1L_2}
\right)
\]

注意，三角形内角与动画骨骼实际需要施加的局部旋转角度并不完全相同，还需要考虑骨骼初始姿势和局部坐标轴。

---

## 4.5 第四步：计算肘关节的位置

实际编程时，可以直接计算肘部的位置，减少反三角函数的使用。

将肘关节 B 投影到肩膀与目标的连线上。

设投影距离为 \(X\)，垂直距离为 \(H\)。

那么：

\[
X=L_1\cos\theta
\]

代入前面的公式：

\[
\boxed{
X=\frac{L_1^2+D^2-L_2^2}{2D}
}
\]

根据勾股定理：

\[
\boxed{
H=\sqrt{L_1^2-X^2}
}
\]

例如：

- 上臂长度 40 cm。
- 前臂长度 40 cm。
- 目标距离 64 cm。

计算得到：

\[
X=\frac{40^2+64^2-40^2}{2\times64}=32
\]

\[
H=\sqrt{40^2-32^2}=24
\]

也就是说，肘关节沿目标方向前进 32 cm，再沿弯曲方向移动 24 cm。

如果目标方向为 X 轴、弯曲方向为 Y 轴，则最终结果为：

| 关节 | 坐标 |
|---|---|
| 肩膀 A | (0, 0, 0) |
| 肘部 B | (32, 24, 0) |
| 手腕 C | (64, 0, 0) |

反向弯曲时，肘部还可以位于 `(32, -24, 0)`。

这就是 IK 多解问题的一个直观例子。

---

## 4.6 第五步：确定三维空间中的弯曲方向

前面求出了距离，现在需要确定方向。

首先计算目标方向：

\[
\vec{D}=\operatorname{Normalize}(T-A)
\]

然后计算关节参考向量：

\[
\vec{P}=P-A
\]

将参考向量在目标方向上的分量去掉：

\[
\vec{U}=
\vec{P}-(\vec{P}\cdot\vec{D})\vec{D}
\]

归一化得到弯曲方向：

\[
\vec{Bend}=\operatorname{Normalize}(\vec{U})
\]

最终肘关节位置为：

\[
\boxed{
B=A+\vec{D}X+\vec{Bend}H
}
\]

这就是 Two Bone IK 最核心的计算公式。

其本质利用了：

- 余弦定理。
- 勾股定理。
- 向量点乘。
- 向量投影。
- 向量归一化。

---

# 五、手写一个 Two Bone IK（C++ 实现）

下面使用 UE5 风格的 C++ 实现一个简化版求解器，方便理解底层原理。

该示例负责求解关节位置，暂不处理完整的骨骼扭转、关节角度限制和动画节点集成。

```cpp
struct FSimpleIKResult
{
    // 求解后的中间关节位置
    FVector JointLocation = FVector::ZeroVector;

    // 求解后的末端位置
    FVector EndLocation = FVector::ZeroVector;

    // 目标在几何上是否可达
    bool bReachable = false;
};

FSimpleIKResult SolveTwoBoneIKSimple(
    const FVector& Root,        // 肩膀位置
    const FVector& Joint,       // 原始肘部位置
    const FVector& End,         // 原始手腕位置
    const FVector& Target,      // 手腕目标位置
    const FVector& PoleTarget)  // 肘部弯曲参考点
{
    FSimpleIKResult Result;

    // 1. 计算两段骨骼的长度
    double L1 = FVector::Distance(Root, Joint);
    double L2 = FVector::Distance(Joint, End);

    // 防止骨骼长度为0
    if (L1 < KINDA_SMALL_NUMBER ||
        L2 < KINDA_SMALL_NUMBER)
    {
        Result.JointLocation = Joint;
        Result.EndLocation = End;
        return Result;
    }

    // 2. 计算根节点到目标的方向
    FVector ToTarget = Target - Root;

    double Distance = ToTarget.Size();

    FVector Direction = ToTarget.GetSafeNormal();

    // 如果目标与根节点重合，尝试使用原始方向
    if (Direction.IsNearlyZero())
    {
        Direction = (End - Root).GetSafeNormal();

        if (Direction.IsNearlyZero())
        {
            Direction = FVector::ForwardVector;
        }
    }

    // 3. 计算骨骼能够到达的距离范围
    double MaxReach = L1 + L2;

    double MinReach = FMath::Abs(L1 - L2);

    Result.bReachable =
        Distance >= MinReach &&
        Distance <= MaxReach;

    // 限制距离，避免除0和目标超出范围
    double D = FMath::Clamp(
        Distance,
        FMath::Max(MinReach, 0.0001),
        MaxReach
    );

    // 4. 利用余弦定理计算投影长度
    double X =
        (L1 * L1 + D * D - L2 * L2)
        / (2.0 * D);

    // 5. 利用勾股定理计算垂直高度
    // 防止浮点误差导致根号内出现负数
    double H = FMath::Sqrt(
        FMath::Max(0.0, L1 * L1 - X * X)
    );

    // 6. 获取肘关节的参考方向
    FVector PoleDirection = PoleTarget - Root;

    // 7. 去掉参考方向在目标方向上的投影
    // 得到与目标方向垂直的弯曲方向
    FVector BendDirection =
        PoleDirection -
        FVector::DotProduct(
            PoleDirection,
            Direction
        ) * Direction;

    // 8. 如果两个方向共线，使用原始肘部方向
    if (!BendDirection.Normalize())
    {
        FVector OriginalJoint = Joint - Root;

        BendDirection =
            OriginalJoint -
            FVector::DotProduct(
                OriginalJoint,
                Direction
            ) * Direction;

        // 原始骨骼也完全伸直时，构造备用方向
        if (!BendDirection.Normalize())
        {
            FVector OtherAxis;

            Direction.FindBestAxisVectors(
                BendDirection,
                OtherAxis
            );
        }
    }

    // 9. 计算最终肘关节位置
    Result.JointLocation =
        Root +
        Direction * X +
        BendDirection * H;

    // 10. 计算最终手腕位置
    Result.EndLocation =
        Root + Direction * D;

    return Result;
}
```

## 5.1 得到位置后，如何计算骨骼旋转？

这是一个非常重要的问题。

骨骼动画系统最终需要得到骨骼 Transform（变换），包括位置、旋转和缩放。

假设已经计算好了新的肘关节位置，那么：

```cpp
// 原来的上臂方向
FVector OldUpperDirection =
    (OldJoint - Root).GetSafeNormal();

// 新的上臂方向
FVector NewUpperDirection =
    (NewJoint - Root).GetSafeNormal();

// 计算从旧方向旋转到新方向的四元数
FQuat DeltaRotation =
    FQuat::FindBetweenNormals(
        OldUpperDirection,
        NewUpperDirection
    );

// 在同一组件空间中更新上臂旋转
FQuat NewUpperRotation =
    DeltaRotation * OldUpperRotation;
```

前臂也可以采用类似的方式。

```cpp
// 原来的前臂方向
FVector OldLowerDirection =
    (OldEnd - OldJoint).GetSafeNormal();

// 新的前臂方向
FVector NewLowerDirection =
    (NewEnd - NewJoint).GetSafeNormal();

// 计算前臂旋转差值
FQuat LowerDelta =
    FQuat::FindBetweenNormals(
        OldLowerDirection,
        NewLowerDirection
    );

// 更新组件空间中的前臂旋转
FQuat NewLowerRotation =
    LowerDelta * OldLowerRotation;
```

这里假设新旧骨骼方向都在同一个组件空间内计算。

如果最终需要局部空间旋转，还要根据更新后的父骨骼变换重新转换。

另外，仅凭骨骼方向无法唯一确定绕骨骼自身轴线的旋转，因此商业项目还需要处理 Twist（扭转）问题。

---

# 六、常见的 IK 求解算法（★★★★★）

游戏开发中重点掌握以下四种。

| 算法 | 中文名称 | 推荐掌握程度 | 适用场景 |
|---|---|---|---|
| Two Bone IK | 双骨骼 IK | ★★★★★ | 手臂、腿部 |
| FABRIK | 前后迭代逆向运动学 | ★★★★★ | 脊柱、尾巴、多节骨骼 |
| CCDIK | 循环坐标下降 IK | ★★★★☆ | 手指、机械臂、触手 |
| Full Body IK | 全身逆向运动学 | ★★★★★ | 攀爬、全身交互、多目标 |

---

## 6.1 Two Bone IK（解析法）

前面介绍的算法。

通过三角形几何关系直接求出结果。

### 优点

- 不需要反复迭代。
- 计算复杂度为 \(O(1)\)。
- 性能开销小。
- 可以明确控制关节弯曲方向。
- 非常适合人形角色四肢。

### 缺点

- 只能直接处理两段骨骼。
- 无法自然解决全身多个目标之间的相互影响。
- 接近完全伸直时容易出现关节方向不稳定。

---

## 6.2 CCDIK（Cyclic Coordinate Descent IK）

循环坐标下降逆向运动学。

核心思想是：

**从靠近末端的关节开始，逐个旋转骨骼，让末端逐渐靠近目标。**

假设有一条骨骼链：

```mermaid
flowchart LR
    A["根节点 A"] --> B["关节 B"]
    B --> C["关节 C"]
    C --> D["关节 D"]
    D --> E["末端 E"]
```

目标位置为 T。

### 第一次迭代

1. 旋转 D，使 E 向 T 靠近。
2. 旋转 C，使 E 进一步向 T 靠近。
3. 旋转 B，使 E 继续靠近 T。
4. 旋转 A，使 E 更接近 T。
5. 检查末端误差。

如果误差仍然较大，就继续下一轮。

### 核心数学原理

对于某一个关节 J：

计算关节指向末端的方向：

\[
V_1=\operatorname{Normalize}(E-J)
\]

计算关节指向目标的方向：

\[
V_2=\operatorname{Normalize}(T-J)
\]

通过点乘计算夹角：

\[
\theta=\arccos(V_1\cdot V_2)
\]

通过叉乘计算旋转轴：

\[
Axis=V_1\times V_2
\]

然后将当前关节旋转一定角度。

### 简化伪代码

```cpp
// 最大迭代次数
for (int32 Iter = 0; Iter < MaxIterations; ++Iter)
{
    // 从末端的父骨骼开始向根骨骼遍历
    for (int32 i = BoneCount - 2; i >= 0; --i)
    {
        FVector JointPos = GetBonePosition(i);

        // 获取当前末端位置
        FVector EndPos = GetEndPosition();

        FVector ToEnd =
            (EndPos - JointPos).GetSafeNormal();

        FVector ToTarget =
            (Target - JointPos).GetSafeNormal();

        // 计算旋转差值
        FQuat Delta =
            FQuat::FindBetweenNormals(
                ToEnd,
                ToTarget
            );

        // 限制关节旋转范围
        Delta = ApplyJointLimit(i, Delta);

        // 旋转当前骨骼，并更新受影响的子骨骼
        RotateBoneAndChildren(i, Delta);

        // 判断是否达到目标精度
        if (FVector::Distance(
                GetEndPosition(),
                Target
            ) < Precision)
        {
            return;
        }
    }
}
```

### CCDIK 的优缺点

优点：

- 算法容易理解和实现。
- 支持多节骨骼。
- 方便添加单个关节的旋转限制。

缺点：

- 需要多次迭代。
- 可能陷入局部最优。
- 容易出现不自然的骨骼弯曲。
- 如果每次旋转都重新计算全部子骨骼，计算开销会增加。

---

## 6.3 FABRIK（★★★★★）

FABRIK 全称：

**Forward And Backward Reaching Inverse Kinematics。**

中文通常称为前后迭代逆向运动学。

它是 UE5 中非常常用的多骨骼 IK 算法。

其核心思想是直接调整关节位置，并在调整过程中保持相邻骨骼之间的长度，最后再通过关节位置恢复旋转。[Andreas Aristidou](https://www.andreasaristidou.com/FABRIK.html?utm_source=chatgpt.com)

### 第一步：从末端向根节点求解

假设存在四个关节：

\[
P_0,\ P_1,\ P_2,\ P_3
\]

其中 \(P_0\) 是根节点，\(P_3\) 是末端。

首先直接把末端移动到目标：

\[
P_3=T
\]

随后依次调整：

- \(P_2\)，使其与 \(P_3\) 保持原来的骨骼长度。
- \(P_1\)，使其与 \(P_2\) 保持原来的骨骼长度。
- \(P_0\)，使其与 \(P_1\) 保持原来的骨骼长度。

此时末端已经到达目标，但是根节点可能偏离了原来的位置。

### 第二步：从根节点向末端求解

将根节点恢复到原来的位置。

然后依次调整：

- \(P_1\)。
- \(P_2\)。
- \(P_3\)。

保证每段骨骼长度保持不变。

此时根节点正确，但末端可能又偏离目标。

### 第三步：不断重复

```mermaid
flowchart TD
    A["初始化骨骼链"] --> B["固定末端到目标位置"]
    B --> C["从末端向根节点调整"]
    C --> D["恢复根节点原始位置"]
    D --> E["从根节点向末端调整"]
    E --> F{"误差小于阈值？"}
    F -->|是| G["输出骨骼姿势"]
    F -->|否| H{"达到最大迭代次数？"}
    H -->|否| B
    H -->|是| G
```

### FABRIK 的核心公式

假设已知关节 \(P_{i+1}\) 的新位置，需要调整 \(P_i\)。

那么：

\[
P_i=
P_{i+1}
+
\frac{P_i-P_{i+1}}
{|P_i-P_{i+1}|}
L_i
\]

其中 \(L_i\) 为两关节之间的原始骨骼长度。

本质上，就是沿着两关节之间的方向，重新放置骨骼的位置。

### FABRIK 核心 C++ 伪代码

```cpp
// 保存原始根节点位置
FVector RootPosition = Positions[0];

// 末端索引
int32 LastIndex = Positions.Num() - 1;

for (int32 Iter = 0; Iter < MaxIterations; ++Iter)
{
    // ==========================
    // 第一阶段：末端向根节点调整
    // ==========================

    // 固定末端到目标
    Positions[LastIndex] = Target;

    for (int32 i = LastIndex - 1; i >= 0; --i)
    {
        FVector Direction =
            (Positions[i] - Positions[i + 1])
            .GetSafeNormal();

        // 保持原始骨骼长度
        Positions[i] =
            Positions[i + 1]
            + Direction * BoneLengths[i];
    }

    // ==========================
    // 第二阶段：根节点向末端调整
    // ==========================

    // 恢复根节点位置
    Positions[0] = RootPosition;

    for (int32 i = 0; i < LastIndex; ++i)
    {
        FVector Direction =
            (Positions[i + 1] - Positions[i])
            .GetSafeNormal();

        Positions[i + 1] =
            Positions[i]
            + Direction * BoneLengths[i];
    }

    // ==========================
    // 第三阶段：检查求解误差
    // ==========================

    if (FVector::DistSquared(
            Positions[LastIndex],
            Target
        ) < Precision * Precision)
    {
        break;
    }
}
```

实际实现还需要预先处理目标不可达、相邻关节重合、关节角度限制等情况。

### FABRIK 的优缺点

优点：

- 适合任意长度的骨骼链。
- 主要使用向量运算。
- 每轮基础求解复杂度为 \(O(N)\)。
- 容易控制迭代次数和精度。

缺点：

- 需要多轮迭代。
- 基础算法不直接处理复杂旋转约束。
- 求出位置后还需恢复骨骼旋转。
- 可能产生不符合人体结构的姿势。

UE 的 FABRIK 动画节点支持指定 Root Bone、Tip Bone、Effector Transform、Precision 和迭代次数等参数。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/fabrik-animation-blueprint-in-unreal-engine?utm_source=chatgpt.com)

---

## 6.4 Full Body IK（全身 IK）

前面几种算法大多针对单条骨骼链。

但是实际游戏中，经常需要多个骨骼链同时满足约束。

例如角色攀爬：

- 左手抓住左侧岩石。
- 右手抓住右侧岩石。
- 左脚踩在下方平台。
- 右脚踩在上方平台。
- 脊柱需要适当弯曲。
- 骨盆需要调整位置。

如果分别对四肢执行 Two Bone IK，就可能出现手脚够不到目标、身体姿势僵硬的问题。

这时候就适合使用 Full Body IK。

```mermaid
flowchart TD
    A["左手目标"] --> E["Full Body IK 求解器"]
    B["右手目标"] --> E
    C["左脚目标"] --> E
    D["右脚目标"] --> E
    F["关节限制与骨骼刚度"] --> E
    E --> G["调整骨盆"]
    E --> H["调整脊柱"]
    E --> I["调整四肢"]
    G --> J["最终全身姿势"]
    H --> J
    I --> J
```

### 底层实现思路

UE5 的 Control Rig Full Body IK 使用基于位置的 IK 求解思路，通过迭代协调各个关节和目标约束。

可以从以下优化目标理解它的工作方式：

\[
E=
\sum_i w_i\|P_i-T_i\|^2
+
\sum_j \lambda_j E_{constraint,j}
\]

其中：

- \(P_i\)：当前末端位置。
- \(T_i\)：期望目标位置。
- \(w_i\)：目标权重。
- \(E_{constraint}\)：骨骼约束误差。

这个公式用于解释多目标求解的思路，并非 UE 引擎内部直接使用的完整公式。

### UE5 Full Body IK 重要参数

| 参数 | 中文解释 | 作用 |
|---|---|---|
| Root | 根骨骼 | 通常选择骨盆 |
| Effectors | 末端目标 | 设置手脚目标 |
| Position Alpha | 位置权重 | 控制位置目标影响 |
| Rotation Alpha | 旋转权重 | 控制旋转目标影响 |
| Rotation Stiffness | 旋转刚度 | 控制骨骼旋转自由度 |
| Position Stiffness | 位置刚度 | 控制骨骼位置自由度 |
| Preferred Angles | 偏好角度 | 引导膝盖、手肘弯曲 |
| Limits | 关节限制 | 限制各轴旋转 |
| Excluded Bones | 排除骨骼 | 指定不参与求解的骨骼 |
| Iterations | 迭代次数 | 控制精度和性能 |

例如，提高脊柱的旋转刚度，可以减少伸手时身体产生的弯曲。设置膝盖 Preferred Angles，可以引导腿部朝合理的方向弯曲。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/ik-rig-solvers-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 七、UE5 中的 IK 系统架构（★★★★★）

UE5 中有多个与 IK 相关的系统，很容易混淆。

| 系统 | 中文解释 | 主要用途 |
|---|---|---|
| Two Bone IK | 双骨骼 IK | 四肢求解 |
| FABRIK | 多节骨骼 IK | 多骨骼链求解 |
| CCDIK | 循环坐标下降 IK | 多关节旋转控制 |
| Leg IK | 腿部 IK | 腿部骨骼调整 |
| Foot Placement | 脚部放置 | 贴地、锁脚、骨盆调整 |
| Control Rig | 骨骼控制系统 | 程序化骨骼控制 |
| IK Rig | IK 绑定系统 | 配置骨骼链和求解器 |
| IK Retargeter | IK 动画重定向 | 不同骨架之间的动画迁移 |
| Full Body IK | 全身 IK | 多目标全身协调 |
| Stride Warping | 步幅扭曲 | 调整步幅以适应移动速度 |
| Motion Warping | 运动扭曲 | 调整根运动以匹配目标 |

## 7.1 IK 在整个动画流程中的位置

一个典型的动作游戏动画流程如下。

```mermaid
flowchart TD
    A["Locomotion 移动状态机"] --> C["基础姿势混合"]
    B["BlendSpace 混合空间"] --> C
    C --> D["Montage 技能动画"]
    D --> E["Aim Offset 瞄准偏移"]
    E --> F["骨盆与脊柱调整"]
    F --> G["脚部 IK"]
    G --> H["手部 IK"]
    H --> I["最终骨骼姿势"]
    I --> J["蒙皮与渲染"]
```

这里的顺序是一种常见设计，具体项目会根据骨骼依赖关系调整。

### 为什么 IK 通常放在动画混合之后？

例如左手需要握住武器。

如果先执行 IK，再播放攻击 Montage，那么 Montage 可能覆盖左手的旋转，导致左手再次脱离武器。

因此，一般会先得到基础动画姿势，再执行最终的 IK 修正。

同时，还需要通过动画曲线控制某些动作是否允许 IK 生效。

---

## 7.2 UE5 动画蓝图中的坐标空间

这是使用 IK 时最容易出错的地方之一。

| 空间 | 中文 | 参照对象 |
|---|---|---|
| World Space | 世界空间 | 世界原点 |
| Component Space | 组件空间 | SkeletalMeshComponent |
| Parent Bone Space | 父骨骼空间 | 指定骨骼的父骨骼 |
| Bone Space | 骨骼空间 | 指定骨骼自身 |
| Local Space | 局部空间 | 骨骼相对于其父骨骼 |

例如角色的 Mesh 相对于胶囊体可能存在：

```cpp
// 示意配置
MeshRelativeLocation = FVector(0, 0, -90);

MeshRelativeRotation = FRotator(0, -90, 0);
```

此时 Actor 空间和 Mesh 组件空间并不一致。

如果直接将世界坐标传入要求组件空间的 IK 求解器，骨骼就可能出现严重偏移。

### 世界空间转换到组件空间

```cpp
// 获取骨骼网格体的世界变换
FTransform MeshTransform =
    GetMesh()->GetComponentTransform();

// 世界空间位置转换到组件空间
FVector TargetCS =
    MeshTransform.InverseTransformPosition(
        TargetWS
    );
```

### 组件空间转换到世界空间

```cpp
FVector TargetWS =
    MeshTransform.TransformPosition(
        TargetCS
    );
```

### 世界方向转换到组件空间

```cpp
// 方向向量不应该受到平移影响
FVector DirectionCS =
    MeshTransform.InverseTransformVectorNoScale(
        DirectionWS
    );
```

需要特别注意：

- 位置使用 `TransformPosition`。
- 方向使用 `TransformVectorNoScale` 等方向变换方法。
- 旋转使用 `TransformRotation` 或对应的逆变换方法。
- IK 的目标、关节位置和参考方向必须正确对齐坐标空间。

---

# 八、实战一：UE5 脚部 IK 贴地系统（★★★★★）

这是游戏客户端面试中非常经典的一道题。

## 8.1 为什么需要脚部 IK？

假设角色播放的是在平地上制作的站立动画。

当角色走到楼梯上时：

- 胶囊体可能已经站在较高位置。
- 左脚下方存在台阶。
- 右脚下方没有台阶。
- 动画仍然让双脚处于相同高度。

最终就会出现：

- 一只脚穿入地面。
- 一只脚悬空。
- 脚掌无法贴合斜坡。

解决这个问题通常包含以下步骤。

```mermaid
flowchart TD
    A["获取左右脚位置"] --> B["分别向下进行地面检测"]
    B --> C["获取碰撞点和地面法线"]
    C --> D["计算左右脚位置偏移"]
    C --> E["计算脚掌旋转"]
    D --> F["计算骨盆高度偏移"]
    F --> G["调整骨盆"]
    G --> H["左右腿执行 Two Bone IK"]
    E --> I["调整脚掌朝向"]
    H --> I
    I --> J["平滑混合最终姿势"]
```

---

## 8.2 第一步：检测脚底地面

通过 LineTrace（射线检测）或者 SphereTrace（球形扫掠检测），检测脚下地面位置。

```cpp
bool AMyCharacter::TraceFootGround(
    FName FootBone,
    FHitResult& OutHit)
{
    // 获取脚踝骨骼的世界位置
    FVector FootLocation =
        GetMesh()->GetSocketLocation(FootBone);

    // 从脚踝上方开始检测
    FVector Start =
        FootLocation + FVector::UpVector * 50.0f;

    // 向下检测
    FVector End =
        FootLocation - FVector::UpVector * 80.0f;

    FCollisionQueryParams Params;

    // 忽略角色自身
    Params.AddIgnoredActor(this);

    return GetWorld()->LineTraceSingleByChannel(
        OutHit,
        Start,
        End,
        ECC_Visibility,
        Params
    );
}
```

这里的 50 cm、80 cm 都是示例参数，需要根据角色身高、台阶高度调整。

实际项目通常会配置专用碰撞通道，并过滤不可站立表面，避免检测到其他角色、特效碰撞体等对象。

---

## 8.3 第二步：计算脚部目标位置

获取地面碰撞点：

```cpp
FVector GroundLocation = Hit.ImpactPoint;

// 地面法线
FVector GroundNormal = Hit.ImpactNormal;
```

但是，不能直接将脚踝移动到碰撞点。

因为脚踝骨骼通常位于脚底上方。

假设脚踝距鞋底有 12 cm。

```cpp
// 脚踝到鞋底的距离
float FootHeight = 12.0f;

// 计算期望脚踝位置
FVector TargetFootLocation =
    GroundLocation + GroundNormal * FootHeight;
```

更加精确的实现可以通过鞋底 Socket 和脚掌目标旋转计算脚踝偏移。

---

## 8.4 第三步：根据地面法线调整脚掌旋转

假设地面法线是：

\[
N=(0,0,1)
\]

说明地面水平。

如果地面法线是：

\[
N=(0,0.5,0.866)
\]

说明地面发生了倾斜。

我们需要让脚掌的上方向与地面法线对齐。

```cpp
// 世界向上方向
FVector Up = FVector::UpVector;

// 计算从竖直方向到地面法线的旋转
FQuat GroundRotation =
    FQuat::FindBetweenNormals(
        Up,
        Hit.ImpactNormal.GetSafeNormal()
    );

// 在原始脚掌姿势基础上叠加旋转
FQuat TargetFootRotation =
    GroundRotation * OriginalFootRotation;
```

这里假设原始脚掌以水平站立姿势为参考，计算均在世界空间完成。

实际项目还要考虑：

- 骨骼自身的坐标轴方向。
- 当前动画脚掌的旋转。
- 鞋底的实际朝向。
- 最大坡度限制。
- 脚尖和脚跟是否处于同一平面。

更加精确的实现可以分别对脚尖、脚跟进行检测。

---

## 8.5 第四步：调整骨盆高度（非常重要）

**为什么脚部 IK 还需要调整骨盆？**

假设角色站在楼梯边缘：

| 部位 | 目标高度偏移 |
|---|---:|
| 左脚 | +15 cm |
| 右脚 | -20 cm |

此时，如果只让右脚向下移动 20 cm，而角色的腿已经接近伸直状态，那么右脚可能根本够不到地面。

因此需要降低骨盆。

一种入门级处理方法：

```cpp
// 两只脚相对于基础站立面的高度偏移
float LeftOffset = 15.0f;
float RightOffset = -20.0f;

// 取更低的一侧，并限制只向下调整
float PelvisOffset = FMath::Min(
    0.0f,
    FMath::Min(LeftOffset, RightOffset)
);

// 限制骨盆最大下降距离
PelvisOffset = FMath::Clamp(
    PelvisOffset,
    -35.0f,
    0.0f
);
```

最终骨盆下降 20 cm。

右腿可以接近伸直，左腿通过弯曲适应较高的台阶。

不过，这种取最小值的方法只适合作为简化方案。更完整的实现还应该根据两条腿的实际可达范围、支撑状态、最大弯曲角度共同计算骨盆目标。

### 一个重要区别

这里调整的是 `pelvis` 骨骼的位置。

通常不会直接修改：

- Actor 世界位置。
- CapsuleComponent 胶囊体位置。
- CharacterMovementComponent 移动逻辑。

否则可能影响角色碰撞、网络同步和移动预测。

---

## 8.6 第五步：进行平滑处理

如果地面高度从 0 cm 突然变成 20 cm，直接修改脚部位置会产生明显跳变。

可以使用插值。

```cpp
// 平滑脚部偏移
CurrentFootOffset = FMath::FInterpTo(
    CurrentFootOffset,
    TargetFootOffset,
    DeltaTime,
    15.0f
);

// 平滑骨盆高度
CurrentPelvisOffset = FMath::FInterpTo(
    CurrentPelvisOffset,
    TargetPelvisOffset,
    DeltaTime,
    10.0f
);

// 平滑脚部旋转
CurrentFootRotation = FMath::RInterpTo(
    CurrentFootRotation,
    TargetFootRotation,
    DeltaTime,
    15.0f
);
```

实际游戏还可以使用弹簧插值、阻尼系统等方式。

注意，平滑会带来一定的响应延迟。脚部锁定后，应避免持续对世界锁定点进行滞后插值，否则仍然可能产生滑步。

---

## 8.7 第六步：动画蓝图中执行 IK

典型的 AnimGraph 节点顺序如下：

```mermaid
flowchart TD
    A["State Machine 移动状态机"] --> B["Slot 技能动画"]
    B --> C["Local To Component"]
    C --> D["Transform Modify Bone 修改骨盆"]
    D --> E["Two Bone IK 左腿"]
    E --> F["Two Bone IK 右腿"]
    F --> G["Transform Modify Bone 调整脚掌旋转"]
    G --> H["Component To Local"]
    H --> I["Output Pose"]
```

以左腿为例：

| Two Bone IK 参数 | 示例配置 |
|---|---|
| IK Bone | `foot_l` |
| Effector Location | 左脚目标位置 |
| Effector Location Space | Component Space |
| Joint Target Location | 左膝盖前方参考点 |
| Joint Target Location Space | Component Space |
| Allow Stretching | 默认关闭 |
| Alpha | 左脚 IK 权重 |

对于典型的人形骨架，指定 `foot_l` 后，节点会向上查找两级父骨骼，形成大腿、小腿、脚踝的求解链。

---

# 九、实战二：IK 如何解决角色滑步（★★★★★）

这个问题和你之前关注的动作位移、滑步问题直接相关。

## 9.1 为什么角色会滑步？

假设角色跑步动画的设计速度是：

\[
V_{anim}=400\text{ cm/s}
\]

但是 CharacterMovementComponent 的实际移动速度为：

\[
V_{move}=600\text{ cm/s}
\]

假设脚部支撑阶段持续 0.2 秒，在简化为匀速的情况下，脚部产生的滑动距离约为：

\[
S=(600-400)\times0.2
\]

\[
S=40\text{ cm}
\]

角色的脚明明应该踩在地面上，却向前滑动了 40 cm。

这就产生了明显的滑步。

---

## 9.2 Foot Lock（脚部锁定）

核心思想：

**当脚踩到地面时，记录脚部的世界空间位置。在脚离开地面前，持续让 IK 追踪这个位置。**

### 第一步：通过动画曲线判断脚是否处于支撑阶段

例如创建两条动画曲线：

```cpp
FootLock_L
FootLock_R
```

| 动画阶段 | 左脚锁定权重 | 右脚锁定权重 |
|---|---:|---:|
| 左脚落地 | 1 | 0 |
| 左脚支撑 | 1 | 0 |
| 左脚抬起 | 0 | 1 |
| 右脚支撑 | 0 | 1 |

实际曲线应该在接触和离地阶段平滑过渡。

### 第二步：记录锁定位置

```cpp
// 刚进入左脚锁定状态
if (FootLockAlpha >= 0.95f && !bFootLocked)
{
    bFootLocked = true;

    // 记录脚落地时的世界空间变换
    LockedFootTransformWS =
        GetMesh()->GetSocketTransform(
            TEXT("foot_l"),
            RTS_World
        );
}
```

### 第三步：每帧重新转换到组件空间

```cpp
if (bFootLocked)
{
    // 锁定位置在静态地面上保持不变
    FVector LockedLocationWS =
        LockedFootTransformWS.GetLocation();

    // 由于角色本身不断移动
    // 所以目标的组件空间坐标每帧都在变化
    FVector TargetLocationCS =
        GetMesh()->GetComponentTransform()
        .InverseTransformPosition(
            LockedLocationWS
        );

    LeftFootIKTarget = TargetLocationCS;
}
```

### 第四步：脚离地时解除锁定

```cpp
if (FootLockAlpha <= 0.05f)
{
    bFootLocked = false;
}
```

将 `FootLockAlpha` 用于控制锁定目标的混合权重。

这样就能实现：

- 角色胶囊体向前移动。
- 角色身体向前移动。
- 支撑脚仍固定在原来的地面位置。
- 腿部自动弯曲或者伸展。
- 抬脚时重新恢复动画控制。

### 为什么必须使用世界空间锁脚？

假设初始时：

- 角色世界位置为 100。
- 脚相对于角色的位置为 20。
- 脚世界位置为 120。

忽略旋转和缩放后，可以得到：

| 角色世界位置 | 不锁脚时的脚世界位置 | 锁脚时的脚局部位置 | 锁脚后世界位置 |
|---:|---:|---:|---:|
| 100 | 120 | 20 | 120 |
| 110 | 130 | 10 | 120 |
| 120 | 140 | 0 | 120 |
| 130 | 150 | -10 | 120 |
| 140 | 160 | -20 | 120 |

可以看到，角色不断向前移动，但是脚的世界位置始终保持为 120。

这才是真正的脚部锁定。

### 如果角色站在移动平台上怎么办？

此时应该将锁定位置保存在平台局部空间。

```cpp
// 锁定时保存脚相对于平台的位置
FVector FootLocalPosition =
    PlatformTransform.InverseTransformPosition(
        FootWorldPosition
    );

// 每帧根据平台最新变换恢复世界位置
FVector NewFootWorldPosition =
    CurrentPlatformTransform.TransformPosition(
        FootLocalPosition
    );
```

这样脚就能够跟随移动平台一起运动。

UE5 的 Foot Placement 系统也提供了不同形式的脚部锁定方式，包括绕脚掌、脚踝旋转，以及完整旋转锁定等。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimationWarpingRuntime/EFootPlacementLockType?utm_source=chatgpt.com)

---

## 9.3 只使用 IK 可以完全解决滑步吗？

不能。

假设动画速度是 400 cm/s，实际移动速度是 1000 cm/s。

即使 IK 将脚锁在地面上，身体也会快速远离支撑脚，最终导致：

- 腿部过度拉伸。
- 骨盆位置异常。
- 脚部突然弹回。
- 角色动作不自然。

因此滑步需要结合多个系统处理。

| 技术 | 主要解决的问题 |
|---|---|
| Play Rate | 动画播放速度与移动速度不匹配 |
| BlendSpace | 不同速度下的动画选择 |
| Stride Warping | 角色步幅与实际速度不匹配 |
| Distance Matching | 根据目标距离匹配动画播放进度 |
| Foot IK | 脚部贴合地形 |
| Foot Lock | 支撑阶段脚部滑动 |
| Root Motion | 动画与角色整体位移的匹配 |
| Motion Warping | 攻击、处决等动作的目标位置匹配 |
| Motion Matching | 根据当前姿势和未来轨迹选择动画 |

UE 的 Stride Warping 就是通过动态调整脚之间的步幅，使其适应胶囊体的移动速度。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/pose-warping-in-unreal-engine?utm_source=chatgpt.com)

---

# 十、实战三：双手持剑、持枪 IK（★★★★★）

假设角色使用双手大剑。

通常会将武器绑定到右手 Socket，然后通过 IK 让左手握住剑柄。

## 10.1 骨骼依赖关系

```mermaid
flowchart TD
    A["右手 hand_r"] --> B["武器 Weapon"]
    B --> C["左手握持点 LeftHandSocket"]
    C --> D["左手 IK 目标"]
    D --> E["左臂 Two Bone IK"]
    E --> F["左手 hand_l"]
```

这样右手负责驱动武器，左手跟随武器。

避免左右手同时驱动武器产生循环依赖。

---

## 10.2 获取武器握持位置

```cpp
// 获取武器上左手握持点的世界变换
FTransform GripTransformWS =
    WeaponMesh->GetSocketTransform(
        TEXT("LeftHandSocket"),
        RTS_World
    );
```

## 10.3 转换到右手骨骼空间

```cpp
// 获取角色右手的世界变换
FTransform RightHandWS =
    CharacterMesh->GetSocketTransform(
        TEXT("hand_r"),
        RTS_World
    );

// 计算握持点相对于右手的位置和旋转
FTransform GripRelativeToRightHand =
    GripTransformWS.GetRelativeTransform(
        RightHandWS
    );
```

然后在动画蓝图中配置左手 IK：

| 参数 | 配置 |
|---|---|
| IK Bone | `hand_l` |
| Effector Location Space | Bone Space |
| Effector Target | `hand_r` |
| Effector Location | 相对于右手的握持点位置 |
| Joint Target | 左肘外侧参考点 |
| Alpha | 左手握持权重 |

### 为什么推荐使用右手骨骼空间？

如果武器刚性绑定在右手上，那么武器上的握持点相对于右手通常是固定的。

即使右手进行：

- 挥剑。
- 转身。
- 瞄准。
- 受击。
- 上下移动。

左手仍然可以使用当前动画姿势中的右手变换计算目标。

这样可以减少使用上一帧武器世界位置造成的延迟和抖动。

如果武器自身还有骨骼动画，例如枪械换弹、伸缩武器，则需要额外同步握持点的动态变化。

---

## 10.4 如何控制攻击时左手是否握住武器？

通过动画曲线：

```cpp
float LeftHandIKAlpha =
    GetCurveValue(TEXT("LeftHandIK"));
```

例如：

| 动作阶段 | IK 权重 |
|---|---:|
| 双手持剑待机 | 1 |
| 双手挥剑 | 1 |
| 单手攻击 | 0 |
| 左手释放技能 | 0 |
| 恢复握剑 | 0 → 1 |
| 武器收起 | 0 |

动画师可以直接通过曲线决定 IK 的生效时机。

这种做法比在 C++ 中为每一个技能编写大量条件判断更容易维护。

---

# 十一、UE5 IK 底层源码执行流程（★★★★★）

以 Two Bone IK 为例。

## 11.1 核心源码位置

```text
Engine/Source/Runtime/AnimGraphRuntime/
```

重点关注以下文件和类。

| 文件或类 | 作用 |
|---|---|
| `AnimNode_TwoBoneIK.h/.cpp` | 双骨骼 IK 动画节点 |
| `AnimNode_Fabrik.h/.cpp` | FABRIK 动画节点 |
| `AnimNode_SkeletalControlBase.h/.cpp` | 骨骼控制节点基类 |
| `FAnimNode_TwoBoneIK` | Two Bone IK 运行时结构体 |
| `FAnimNode_SkeletalControlBase` | 骨骼控制基类 |
| `FComponentSpacePoseContext` | 组件空间姿势上下文 |
| `FBoneTransform` | 骨骼索引和变换 |
| `FCompactPoseBoneIndex` | 紧凑姿势骨骼索引 |

具体实现细节和辅助函数可能随 UE5 小版本不同而变化。

---

## 11.2 核心调用流程

以下是简化后的求值流程：

```mermaid
flowchart TD
    A["动画图开始求值"] --> B["计算输入动画姿势"]
    B --> C["转换到 Component Space"]
    C --> D["SkeletalControlBase"]
    D --> E["TwoBoneIK 求值"]
    E --> F["读取三根骨骼变换"]
    F --> G["转换目标与关节参考空间"]
    G --> H["执行双骨骼数学求解"]
    H --> I["生成新的 BoneTransforms"]
    I --> J["按照 Alpha 混合"]
    J --> K["输出修正后的姿势"]
```

其中最值得关注的函数为：

```cpp
FAnimNode_TwoBoneIK::
EvaluateSkeletalControl_AnyThread()
```

骨骼控制节点通过该类接口计算受影响骨骼的新组件空间变换。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/AnimGraphRuntime/BoneControllers/FAnimNode_SkeletalControlBase/EvaluateSkeletal-?application_version=5.5\&utm_source=chatgpt.com)

## 11.3 自定义 IK 动画节点核心逻辑

下面为原理性伪代码。

```cpp
void FAnimNode_MyIK::EvaluateSkeletalControl_AnyThread(
    FComponentSpacePoseContext& Output,
    TArray<FBoneTransform>& OutBoneTransforms)
{
    // 1. 获取当前姿势使用的骨骼容器
    const FBoneContainer& BoneContainer =
        Output.Pose.GetPose().GetBoneContainer();

    // 2. 获取紧凑骨骼索引
    FCompactPoseBoneIndex RootIndex =
        RootBone.GetCompactPoseIndex(BoneContainer);

    FCompactPoseBoneIndex JointIndex =
        JointBone.GetCompactPoseIndex(BoneContainer);

    FCompactPoseBoneIndex EndIndex =
        EndBone.GetCompactPoseIndex(BoneContainer);

    // 实际代码需要检查索引是否有效

    // 3. 获取当前组件空间骨骼变换
    FTransform RootTransform =
        Output.Pose.GetComponentSpaceTransform(
            RootIndex
        );

    FTransform JointTransform =
        Output.Pose.GetComponentSpaceTransform(
            JointIndex
        );

    FTransform EndTransform =
        Output.Pose.GetComponentSpaceTransform(
            EndIndex
        );

    // 4. 调用自定义IK求解器
    FSimpleIKResult Result =
        SolveTwoBoneIKSimple(
            RootTransform.GetLocation(),
            JointTransform.GetLocation(),
            EndTransform.GetLocation(),
            TargetLocationCS,
            JointTargetCS
        );

    // 5. 根据新旧骨骼方向计算旋转
    // 此函数代表前面介绍的四元数旋转计算
    ApplySolvedRotations(
        RootTransform,
        JointTransform,
        EndTransform,
        Result
    );

    // 6. 设置新位置
    JointTransform.SetLocation(
        Result.JointLocation
    );

    EndTransform.SetLocation(
        Result.EndLocation
    );

    // 7. 按骨骼层级顺序输出变换
    OutBoneTransforms.Add(
        FBoneTransform(RootIndex, RootTransform)
    );

    OutBoneTransforms.Add(
        FBoneTransform(JointIndex, JointTransform)
    );

    OutBoneTransforms.Add(
        FBoneTransform(EndIndex, EndTransform)
    );
}
```

这里强调一个重要概念。

IK 节点在动画求值阶段修改当前姿势数据，最终由骨骼网格体应用求值结果。

它通常不会直接调用：

```cpp
SetActorLocation();
```

也不会直接修改角色移动组件的位置。

---

# 十二、IK 与多线程的关系（★★★★★）

UE5 的动画系统支持多线程更新和并行求值。

看到这个函数名称：

```cpp
EvaluateSkeletalControl_AnyThread()
```

就应该意识到，它可能运行在工作线程上。

## 12.1 不推荐的写法

```cpp
void EvaluateSkeletalControl_AnyThread(...)
{
    // 不应在这里随意访问角色对象
    ACharacter* Character = GetCharacter();

    // 不应直接在普通并行动画求值中
    // 随意调用世界碰撞查询
    GetWorld()->LineTraceSingleByChannel(...);

    // 也不应该直接修改Actor
    Character->SetActorLocation(...);
}
```

这些操作可能引发线程安全问题。

## 12.2 推荐的职责划分

```mermaid
flowchart TD
    subgraph GT["Game Thread 游戏线程"]
        A["脚部地面检测"] --> B["获取碰撞点和法线"]
        B --> C["准备 IK 输入数据"]
    end
    C --> D["线程安全的数据传递"]
    subgraph WT["Worker Thread 工作线程"]
        D --> E["读取 IK 输入快照"]
        E --> F["向量和四元数运算"]
        F --> G["IK 骨骼求解"]
        G --> H["输出动画姿势"]
    end
```

可以定义纯数据结构：

```cpp
struct FFootIKData
{
    // 左脚目标位置
    FVector LeftTargetCS;

    // 右脚目标位置
    FVector RightTargetCS;

    // 脚掌旋转
    FQuat LeftRotationCS;
    FQuat RightRotationCS;

    // 骨盆高度偏移
    float PelvisOffset;

    // IK 权重
    float LeftAlpha;
    float RightAlpha;
};
```

在游戏线程准备相关数据，通过 AnimInstance Proxy 或引擎提供的安全数据传递机制交给动画求值阶段。

工作线程主要负责数学计算和姿势修改。

UE 官方的动画优化文档也专门强调了多线程动画更新以及线程安全的数据访问方式。[Epic Developer Community](https://dev.epicgames.com/documentation/de-de/unreal-engine/animation-optimization-in-unreal-engine?utm_source=chatgpt.com)

---

# 十三、IK 常见问题及解决方案（★★★★★）

## 13.1 膝盖突然翻转

### 原因

当腿部完全伸直时：

\[
H\rightarrow0
\]

此时大腿、小腿接近共线，弯曲平面的方向变得不稳定。

数学上属于奇异位置（Singularity）。

如果下一帧目标方向发生微小变化，膝盖就可能突然向反方向弯曲。

### 解决方法

- 设置稳定的 Joint Target。
- 使用角色局部空间中的弯曲参考方向。
- 缓存上一帧有效的弯曲方向。
- 避免骨骼长期完全伸直。
- 设置膝关节角度限制。
- 使用 Preferred Angles 引导弯曲。

---

## 13.2 脚部不停抖动

| 原因 | 解决方法 |
|---|---|
| 地面碰撞法线变化频繁 | 平滑法线 |
| 射线检测到其他角色 | 使用专用碰撞通道 |
| 台阶边缘碰撞点跳变 | 多点采样或球形检测 |
| IK 目标每帧发生变化 | 支撑阶段使用 Foot Lock |
| 骨盆偏移频繁变化 | 插值和阈值过滤 |
| 使用错误的坐标空间 | 检查 World Space 和 Component Space |
| 重复采样上一帧 IK 修正结果 | 使用未修正参考姿势或稳定检测基准 |

最后一种情况非常值得注意。

例如：

1. 第一帧脚部向下偏移 10 cm。
2. 第二帧从已经偏移后的脚部位置计算新的相对偏移。
3. 第三帧再次根据修正结果计算偏移。

如果计算基准不统一，就可能形成反馈，导致脚部上下振荡。

---

## 13.3 IK 导致腿部过度拉伸

原因通常是目标超过骨骼最大可达距离。

解决方法：

- 限制目标距离。
- 限制最大拉伸比例。
- 调整骨盆位置。
- 降低 IK 权重。
- 在超过合理距离后解除脚部锁定。
- 匹配动画步幅与实际位移。

---

## 13.4 手掌位置正确，但是手腕扭曲

因为末端位置正确，并不意味着旋转正确。

假设前臂方向完全相同，手掌仍然可以绕前臂轴旋转。

这就是 Twist（扭转）自由度。

解决方法：

- 单独控制末端旋转。
- 保留原始动画中的部分扭转。
- 使用 Twist Bone（扭转辅助骨骼）。
- 将旋转分摊到多根辅助骨骼。
- 设置适当的关节旋转限制。

例如角色骨骼中常见的：

```text
upperarm_twist_01_l
lowerarm_twist_01_l
thigh_twist_01_l
calf_twist_01_l
```

这些辅助骨骼可以减少关节旋转时蒙皮产生的糖纸扭曲现象（Candy Wrapper Effect）。

---

# 十四、大型动作游戏中的 IK 性能优化

假设场景中存在 100 个角色。

每个角色都执行：

- 左脚检测。
- 右脚检测。
- 左手 IK。
- 右手 IK。
- 骨盆调整。
- 全身 IK。

如果以 60 FPS 运行，仅左右脚地面检测就可能达到：

\[
100\times2\times60=12000
\]

即每秒 12000 次碰撞检测。

如果再加入脚尖、脚跟采样，开销还会进一步增加。

## 14.1 根据 LOD 分级

下面是一种示例配置，实际距离需要通过性能测试决定。

| 角色距离 | IK 策略 |
|---|---|
| 0～10 米 | 完整脚部 IK、手部 IK、必要的全身 IK |
| 10～30 米 | 双腿 IK、简化手部 IK |
| 30～50 米 | 降低地面检测频率 |
| 50 米以上 | 关闭大部分表现型 IK |
| 屏幕外 | 根据玩法需求暂停或降低更新频率 |

## 14.2 降低地面检测频率

没有必要所有角色每帧都进行完整地面检测。

例如：

| 角色类型 | 地面检测频率示例 |
|---|---:|
| 本地玩家 | 60 Hz |
| 近距离队友 | 30 Hz |
| 普通怪物 | 15 Hz |
| 远距离怪物 | 5 Hz |

中间帧使用缓存结果和平滑插值。

## 14.3 其他优化方法

- 使用 Skeletal Control 的 LOD Threshold。
- IK 权重为零时跳过无效求解。
- 限制 FABRIK 和 Full Body IK 的迭代次数。
- 四肢优先使用 Two Bone IK。
- 使用平方距离判断误差，减少不必要的开方。
- 缓存骨骼索引。
- 避免频繁创建临时数组。
- 使用动画预算系统控制远距离角色更新。
- 对不影响战斗判定的服务器角色关闭表现型 IK。
- 通过 Unreal Insights 分析动画求值与碰撞查询开销。

---

# 十五、多人游戏中 IK 需要网络同步吗？

这是一个进阶面试问题。

通常情况下，纯视觉表现类型的 IK 可以由客户端本地计算。

| IK 类型 | 是否通常需要同步 |
|---|---|
| 脚部贴地 | 不需要 |
| 脚掌角度 | 不需要 |
| 骨盆视觉偏移 | 不需要 |
| 普通双手持枪 | 通常不需要 |
| 注视敌人 | 可同步目标对象 |
| 攀爬抓取 | 需要同步关键交互状态和目标 |
| 双人处决 | 需要同步双方状态和对齐目标 |
| 影响攻击判定的 IK | 需要保证服务器判定一致性 |

例如脚部贴地：

```mermaid
flowchart TD
    A["服务器同步角色位置和运动状态"] --> B["客户端 A"]
    A --> C["客户端 B"]
    B --> D["本地地面检测"]
    C --> E["本地地面检测"]
    D --> F["本地脚部 IK"]
    E --> G["本地脚部 IK"]
```

没有必要每帧同步膝盖、脚踝、骨盆等所有骨骼位置。

## 需要注意攻击判定问题

假设角色使用 IK 调整武器攻击方向。

客户端看到武器已经击中敌人，但是服务器没有执行对应的 IK，此时双方的武器轨迹就可能不一致。

常见的处理方式包括：

- 服务器使用独立的攻击判定数据。
- 服务器同步关键攻击目标和方向。
- 对关键技能进行服务器端骨骼求值。
- 使用统一的攻击轨迹曲线。
- 对客户端预测命中进行服务器校验。

关键原则是：

**凡是影响玩法判定的 IK，都需要明确服务器如何获得一致或可验证的判定结果。**

---

# 十六、IK 高频面试题及答案

## 1. 什么是 IK？与 FK 有什么区别？

★★★★★

FK 是根据各级骨骼局部变换，通过父子层级逐级计算末端位置。

IK 是根据末端目标位置和关节约束，反向求解骨骼链的姿势。

游戏中通常使用 FK 动画作为基础姿势，再通过 IK 解决脚部贴地、武器握持、攀爬等动态环境适配问题。

---

## 2. Two Bone IK 的底层原理是什么？

★★★★★

将两段骨骼与根节点到目标的连线构成三角形，通过余弦定理计算中间关节的投影距离，通过勾股定理计算垂直距离，再通过 Joint Target 确定关节弯曲方向，最终计算中间关节位置以及骨骼旋转。

它属于解析式求解，计算复杂度为 \(O(1)\)。

---

## 3. 为什么 Two Bone IK 需要 Joint Target？

★★★★★

因为只确定根节点和末端目标时，三维空间中的中间关节通常存在多个可选位置。

Joint Target 用于确定骨骼链的弯曲平面和弯曲方向，避免手肘、膝盖向错误方向弯曲。

---

## 4. FABRIK 和 CCDIK 有什么区别？

★★★★★

| 对比项 | FABRIK | CCDIK |
|---|---|---|
| 核心操作 | 调整关节位置 | 旋转关节 |
| 求解顺序 | 前后双向迭代 | 通常从末端向根节点 |
| 数学运算 | 向量和距离 | 方向、旋转和四元数 |
| 骨骼长度 | 显式保持 | 通过关节旋转自然保持 |
| 角度限制 | 需要额外处理 | 较容易添加 |
| 适用场景 | 多骨骼链 | 多关节旋转控制 |

---

## 5. 如何实现 UE5 角色上下楼梯时的脚部贴地？

★★★★★

1. 获取左右脚参考位置。
2. 向下进行地面碰撞检测。
3. 获取碰撞点和地面法线。
4. 计算脚踝目标位置。
5. 根据左右腿的可达范围调整骨盆。
6. 使用 Two Bone IK 求解双腿。
7. 根据地面法线调整脚掌旋转。
8. 使用插值和动画曲线控制平滑过渡。

---

## 6. 为什么脚部 IK 需要调整骨盆？

★★★★★

因为腿部长度有限，当地面低于脚部最大可达范围时，仅仅调整腿部无法让脚接触地面。

通过降低骨盆，可以使髋关节更靠近目标，同时让另一侧腿部弯曲，从而得到更加自然的站立姿势。

---

## 7. IK 如何解决角色滑步？

★★★★★

在脚部支撑阶段记录脚部世界空间位置，通过 Foot Lock 固定落脚点，并在每帧根据最新的 Mesh 变换将锁定点转换到组件空间，使用 IK 修正腿部姿势。

同时结合 Stride Warping、动画播放速度、Distance Matching 等技术解决位移与动画不匹配的问题。

---

## 8. 为什么 IK 在骨骼完全伸直时容易抖动？

★★★★☆

骨骼完全伸直时，中间关节的垂直距离接近零，弯曲方向变得不稳定，微小的浮点误差或者目标变化就可能导致关节翻转。

可以通过稳定的弯曲参考点、历史方向、关节约束和保留微小弯曲角度解决。

---

## 9. IK 和 Motion Warping 有什么区别？

★★★★★

| 对比项 | IK | Motion Warping |
|---|---|---|
| 主要控制对象 | 骨骼链 | Root Motion 根运动 |
| 调整内容 | 手脚、脊柱等骨骼姿势 | 角色整体位移和朝向 |
| 主要用途 | 局部接触匹配 | 整体动作目标匹配 |
| 典型场景 | 手抓住敌人 | 角色冲刺到敌人面前 |
| 是否通常直接影响胶囊体 | 否 | 根运动应用后可以影响 |

例如角色释放抓取技能：

- Motion Warping 负责让角色移动到敌人面前。
- IK 负责让角色的手准确抓住敌人的肩膀。
- Montage 负责播放完整抓取动作。
- CharacterMovementComponent 负责实际角色移动与碰撞处理。

这几套系统可以共同工作。

---

## 10. 为什么不能在 IK 动画求值过程中直接随意调用 LineTrace？

★★★★☆

因为 UE5 动画求值可能在工作线程执行，而世界查询、Actor 访问以及部分 UObject 操作存在特定的线程安全要求。

通常应将地面检测、游戏对象数据采集放到合适的游戏线程阶段，把计算所需的数据安全传递给动画工作线程，再进行 IK 数学求解。

---

# 十七、总结

对于 UE5 动作游戏客户端开发，建议重点掌握以下知识。

| 知识点 | 重要程度 |
|---|---|
| FK 与 IK 的区别 | ★★★★★ |
| Two Bone IK 数学推导 | ★★★★★ |
| Joint Target 弯曲方向 | ★★★★★ |
| 世界空间、组件空间、骨骼空间 | ★★★★★ |
| 脚部贴地与骨盆调整 | ★★★★★ |
| Foot Lock 滑步处理 | ★★★★★ |
| 双手武器握持 | ★★★★★ |
| FABRIK 求解原理 | ★★★★★ |
| Full Body IK | ★★★★★ |
| CCDIK 求解原理 | ★★★★☆ |
| IK 动画节点底层源码 | ★★★★★ |
| IK 多线程及性能优化 | ★★★★★ |
| IK 与网络同步 | ★★★★☆ |

**从动作游戏架构的角度，可以这样理解各个系统的分工：**

- **Animation** 决定角色做什么动作。
- **Root Motion** 提供动画中的整体移动。
- **CharacterMovementComponent** 负责角色实际移动和碰撞。
- **Motion Warping** 调整动作的整体位移目标。
- **Stride Warping** 调整角色的步幅。
- **IK** 调整手脚等骨骼，使其准确接触目标。
- **Foot Lock** 保证脚部在支撑阶段稳定。
- **Control Rig** 负责组织更加复杂的程序化骨骼控制逻辑。

这些技术组合起来，才能让动作游戏中的角色在复杂地形、不同敌人体型以及各种战斗动作下，依然保持自然、准确的动画表现。
