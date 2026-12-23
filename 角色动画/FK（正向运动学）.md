# 一、什么是 FK（正向运动学）

FK（Forward Kinematics，正向运动学），也称为前向运动学，是游戏骨骼动画系统中最基础、最核心的技术之一。

首先区分几个容易混淆的概念。

| 英文 | 中文名称 | 核心原理 |
|---|---|---|
| **FK（Forward Kinematics）** | 正向运动学 | 已知关节变换，计算末端位置和朝向 |
| **IK（Inverse Kinematics）** | 逆向运动学 | 已知末端目标，反推关节变换 |
| FD（Forward Dynamics） | 正向动力学 | 已知作用力、力矩和当前运动状态，计算加速度 |
| ID（Inverse Dynamics） | 逆向动力学 | 已知运动状态和期望加速度，计算所需作用力与力矩 |

严格来说，FK 属于运动学范畴，不涉及质量、重力、摩擦力、惯性等物理因素。正向动力学才涉及这些因素。[Modern Robotics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-1-lagrangian-formulation-of-dynamics-part-1-of-2/?utm_source=chatgpt.com)

下面主要结合 **UE5 骨骼动画、动作游戏战斗系统、数学原理和底层 C++ 实现**，详细讲解 FK。

---

# 二、FK 的基本原理

## 2.1 人体骨骼的父子关系

假设一个角色的骨骼层级如下。

```mermaid
flowchart TD
    A["Root 根骨骼"] --> B["Pelvis 骨盆"]
    B --> C["Spine 脊柱"]
    B --> D["Thigh 大腿"]
    C --> E["Clavicle 锁骨"]
    E --> F["UpperArm 上臂"]
    F --> G["LowerArm 前臂"]
    G --> H["Hand 手掌"]
    H --> I["Weapon 武器"]
    I --> J["SwordTip 剑尖"]
    D --> K["Calf 小腿"]
    K --> L["Foot 脚掌"]

    style F fill:#2869aa,color:#fff
    style G fill:#2869aa,color:#fff
    style H fill:#2869aa,color:#fff
    style I fill:#ab6920,color:#fff
    style J fill:#ab6920,color:#fff
```

骨骼系统本质上是一棵具有父子关系的树。

每根骨骼一般都保存着相对于父骨骼的局部变换（Local Transform）。

当父骨骼发生变化时，其所有子孙骨骼都会受到影响。

例如角色挥剑时。

| 操作 | 产生的影响 |
|---|---|
| 旋转腰部 | 肩膀、手臂、手掌、武器全部跟着移动 |
| 旋转肩膀 | 前臂、手掌、武器跟着移动 |
| 旋转肘部 | 手掌、武器跟着移动 |
| 旋转手腕 | 武器跟着旋转 |
| 旋转武器 | 不会反过来影响手腕和肩膀（纯 FK 情况下） |

**FK 的核心就是沿着骨骼父子层级，从父骨骼向子骨骼逐级传递变换。**

---

## 2.2 FK 交互演示

下面模拟角色手持武器的骨骼链。

- 上臂长度为 30 cm。
- 前臂长度为 25 cm。
- 武器长度为 40 cm。
- 肩膀固定在坐标原点。

可以分别拖动肩膀、肘部、手腕的角度，观察剑尖的位置变化。



建议重点观察三个现象。

1. **只旋转肩膀**，整条手臂和武器都会发生移动。
2. **只旋转肘部**，肩膀和肘关节自身的位置保持不变，手腕和武器发生移动。
3. **只旋转手腕**，手腕的位置保持不变，剑尖绕手腕做圆周运动。

这就是 FK 最直观的表现。

---

# 三、FK 的数学原理（重点）

理解 FK，需要先理解三个概念。

| 概念 | 中文名称 | 作用 |
|---|---|---|
| Translation | 平移 | 决定骨骼的位置 |
| Rotation | 旋转 | 决定骨骼的朝向 |
| Scale | 缩放 | 决定骨骼的缩放比例 |

UE5 使用 `FTransform` 来表示这三种变换。

```cpp
// 简化结构，便于理解
struct FTransform
{
    // 旋转，使用四元数表示
    FQuat Rotation;

    // 平移
    FVector Translation;

    // 缩放
    FVector Scale3D;
};
```

FK 的计算本质就是这些变换的逐级组合。

## 3.1 二维 FK 推导

先忽略复杂的三维旋转，只考虑二维平面。

假设：

- 肩膀坐标为 \( (0,0) \)
- 上臂长度 \(L_1=30\)
- 前臂长度 \(L_2=25\)
- 肩膀旋转角度 \(\theta_1=30^\circ\)
- 肘部相对于上臂旋转 \(\theta_2=60^\circ\)

### 第一步：计算肘部位置

根据三角函数。

\[
X_1=L_1\cos\theta_1
\]

\[
Y_1=L_1\sin\theta_1
\]

代入数值。

\[
X_1=30\times\cos30^\circ=25.98
\]

\[
Y_1=30\times\sin30^\circ=15
\]

因此肘部位置为：

\[
P_{Elbow}=(25.98,15)
\]

### 第二步：计算手腕位置

这里就是 FK 最关键的地方。

肘部的局部旋转角度为 60°，由于它继承了上臂的旋转，因此前臂在当前平面中的实际朝向为：

\[
\theta_{Forearm}=30^\circ+60^\circ=90^\circ
\]

手腕位置为：

\[
X_2=X_1+L_2\cos(\theta_1+\theta_2)
\]

\[
Y_2=Y_1+L_2\sin(\theta_1+\theta_2)
\]

代入数值。

\[
X_2=25.98+25\times\cos90^\circ=25.98
\]

\[
Y_2=15+25\times\sin90^\circ=40
\]

因此：

\[
P_{Hand}=(25.98,40)
\]

### 第三步：计算剑尖位置

假设手腕的局部旋转角度为 -30°，武器长度为 40 cm，武器与手掌的局部朝向一致。

剑身最终朝向：

\[
\theta_{Sword}=30^\circ+60^\circ-30^\circ=60^\circ
\]

剑尖位置：

\[
X_3=25.98+40\cos60^\circ=45.98
\]

\[
Y_3=40+40\sin60^\circ=74.64
\]

最终结果：

\[
\boxed{P_{SwordTip}=(45.98,74.64)}
\]

通过这个过程可以发现：

**末端骨骼的位置由整条父骨骼链共同决定。**

---

## 3.2 为什么不能直接把局部位置相加？

这是一个非常重要的面试知识点。

假设上臂长度为 30 cm，沿局部 X 轴延伸。

```cpp
// 上臂相对于肩膀的方向为 90 度
ShoulderRotation = 90;

// 肘部相对于肩膀的局部位置
ElbowLocalPosition = FVector(30, 0, 0);
```

如果直接相加。

```cpp
// 错误做法，忽略了父节点的旋转
ElbowWorldPosition =
    ShoulderWorldPosition + ElbowLocalPosition;
```

得到：

\[
(30,0,0)
\]

实际上肩膀已经旋转了 90°，因此肘部的局部坐标轴也跟着旋转了。

正确结果应该是：

\[
(0,30,0)
\]

正确做法：

```cpp
// 先将子骨骼的局部偏移旋转到父骨骼所在空间
FVector RotatedOffset =
    ShoulderRotation.RotateVector(ElbowLocalPosition);

// 然后加上父骨骼的位置
FVector ElbowWorldPosition =
    ShoulderWorldPosition + RotatedOffset;
```

因此，在忽略缩放的情况下：

\[
\boxed{P_{child}=P_{parent}+R_{parent}P_{local}}
\]

其中：

- \(P_{child}\) 为子骨骼的全局位置。
- \(P_{parent}\) 为父骨骼的全局位置。
- \(R_{parent}\) 为父骨骼的全局旋转。
- \(P_{local}\) 为子骨骼相对于父骨骼的位置。

注意，子骨骼自身的旋转通常不会改变自身关节原点的位置，但是会改变其后代骨骼的位置。

---

# 四、三维空间中的 FK 实现

实际游戏使用的是三维空间，需要通过矩阵或者四元数进行计算。

## 4.1 使用矩阵实现 FK

一个标准的三维齐次变换矩阵可以表示为：

\[
M=
\begin{bmatrix}
R_{00}&R_{01}&R_{02}&T_x\\
R_{10}&R_{11}&R_{12}&T_y\\
R_{20}&R_{21}&R_{22}&T_z\\
0&0&0&1
\end{bmatrix}
\]

这里采用数学中常见的列向量约定，并暂时忽略缩放。

- 左上角的 3×3 矩阵表示旋转。
- 最右侧一列表示平移。

假设有一条骨骼链。

```mermaid
flowchart LR
    A["肩膀 M₁"] --> B["肘部 M₂"]
    B --> C["手腕 M₃"]
    C --> D["武器 M₄"]
```

则肩膀变换为：

\[
G_1=M_1
\]

肘部变换为：

\[
G_2=M_1M_2
\]

手腕变换为：

\[
G_3=M_1M_2M_3
\]

武器变换为：

\[
G_4=M_1M_2M_3M_4
\]

通用公式为：

\[
\boxed{G_i=G_{parent(i)}M_i}
\]

最终可以得到任意一个局部点的全局位置。

\[
P_{global}=G_iP_{local}
\]

**这就是 FK 的矩阵计算原理。**

注意，UE 的 `FTransform` 乘法书写顺序与这里采用的列向量公式不同，后面会详细说明。

---

## 4.2 使用四元数实现 FK

UE 中骨骼旋转主要使用四元数（Quaternion）表示。

假设父骨骼已经计算出全局变换。

```cpp
FQuat ParentRotation;       // 父骨骼全局旋转
FVector ParentPosition;     // 父骨骼全局位置

FQuat LocalRotation;        // 子骨骼局部旋转
FVector LocalPosition;      // 子骨骼局部位置
```

计算子骨骼的全局旋转：

```cpp
FQuat GlobalRotation =
    ParentRotation * LocalRotation;
```

计算子骨骼的全局位置：

```cpp
FVector GlobalPosition =
    ParentPosition +
    ParentRotation.RotateVector(LocalPosition);
```

对应数学公式：

\[
Q_{global}=Q_{parent}Q_{local}
\]

\[
P_{global}=P_{parent}+Q_{parent}(P_{local})
\]

如果考虑父骨骼缩放：

```cpp
// 先缩放，再旋转，最后平移
FVector GlobalPosition =
    ParentPosition +
    ParentRotation.RotateVector(
        ParentScale * LocalPosition
    );
```

### 为什么骨骼动画经常使用四元数？

| 特性 | 欧拉角 | 四元数 |
|---|---|---|
| 表示方式 | Pitch、Yaw、Roll | X、Y、Z、W |
| 是否直观 | 直观 | 不直观 |
| 万向节死锁 | 可能出现 | 四元数表示本身可以避免 |
| 旋转组合 | 需要考虑旋转轴顺序 | 四元数乘法 |
| 动画插值 | 直接插值容易出现异常 | 可使用 Slerp、Nlerp |
| 常见用途 | 编辑器参数、调试 | 骨骼动画、旋转计算 |

二维同平面旋转可以直接累加角度，三维空间中的旋转通常不能通过逐分量相加欧拉角来正确组合。

---

# 五、UE5 中 FK 的底层实现（核心）

## 5.1 骨骼动画的三个坐标空间

UE5 动画系统中，必须理解以下三个空间。

| 空间 | 中文名称 | 参考对象 |
|---|---|---|
| Local Space | 局部空间 | 父骨骼 |
| Component Space | 组件空间 | SkeletalMeshComponent |
| World Space | 世界空间 | 游戏世界原点 |

Epic 的动画文档明确区分了 Local Space 和 Component Space，前者相对于父骨骼，后者相对于骨骼网格组件。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-blueprint-component-space-conversion-in-unreal-engine?utm_source=chatgpt.com)

例如一个角色站在世界坐标 `(1000, 500, 0)`。

为了方便理解，暂时假设角色 Mesh 与 Actor 的世界变换一致，所有旋转均为零。

| 骨骼 | Local Space | Component Space | World Space |
|---|---|---|---|
| Root | (0,0,0) | (0,0,0) | (1000,500,0) |
| Pelvis | (0,0,90) | (0,0,90) | (1000,500,90) |
| Spine | (0,0,40) | (0,0,130) | (1000,500,130) |
| Shoulder | (0,20,15) | (0,20,145) | (1000,520,145) |

一旦某个父骨骼旋转，就需要进行完整的变换组合。

整个转换过程如下。

```mermaid
flowchart TD
    A["动画资源采样"] --> B["Local Space Pose<br/>局部空间姿势"]
    B --> C["FK 父子骨骼变换累积"]
    C --> D["Component Space Pose<br/>组件空间姿势"]
    D --> E["组合 Mesh 的世界变换"]
    E --> F["World Space<br/>骨骼世界位置与朝向"]
    F --> G["武器挂载"]
    F --> H["攻击检测"]
    F --> I["特效生成"]

    style C fill:#2869aa,color:#fff
    style D fill:#257b58,color:#fff
```

其中 **Local Space 转换为 Component Space，就是 UE 骨骼 FK 的典型应用。**

---

## 5.2 UE5 的 FTransform 乘法顺序

这是 UE 动画开发中特别容易写错的地方。

UE 中：

```cpp
FTransform C = A * B;
```

其逻辑含义是先执行 A，再执行 B。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TTransform/Multiply?lang=en-US\&utm_source=chatgpt.com)

因此计算子骨骼的组件空间变换时，应当这样写：

```cpp
// 正确
FTransform ChildComponentTransform =
    ChildLocalTransform * ParentComponentTransform;
```

而下面这种写法通常是错误的：

```cpp
// 错误，变换顺序反了
FTransform ChildComponentTransform =
    ParentComponentTransform * ChildLocalTransform;
```

接着计算骨骼的世界空间变换。

```cpp
FTransform ChildWorldTransform =
    ChildComponentTransform *
    MeshComponent->GetComponentTransform();
```

完整公式：

```cpp
// 子骨骼局部空间 → 父骨骼空间 → 世界空间
ChildWorld =
    ChildLocal *
    ParentComponent *
    ComponentToWorld;
```

### 特别注意 FQuat 和 FTransform 的区别

UE 的四元数乘法中，`A * B` 表示先应用 B，再应用 A。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TQuat/op_mul?lang=en-US\&utm_source=chatgpt.com)

```cpp
// FTransform 组合
ChildTransform = LocalTransform * ParentTransform;

// FQuat 组合
ChildRotation = ParentRotation * LocalRotation;
```

| 数据类型 | 正确组合方式 |
|---|---|
| `FTransform` | Local * Parent |
| `FQuat` | Parent * Local |
| 常见数学列向量矩阵 | Parent * Local |

**这三种写法表达的是相同的父子变换关系，区别在于各自的运算约定。**

另外，旋转与非均匀缩放组合可能产生剪切（Shear），普通 `FTransform` 无法精确表示所有这类仿射变换，骨骼层级中需要特别注意非均匀缩放。

---

# 六、手写一个 UE5 FK 系统

下面通过简化的 C++ 实现，理解 UE 底层如何计算骨骼姿势。

## 6.1 定义骨骼数据结构

```cpp
struct FMyBone
{
    // 骨骼名称
    FName BoneName;

    // 父骨骼索引
    // INDEX_NONE 表示没有父骨骼
    int32 ParentIndex = INDEX_NONE;

    // 相对于父骨骼的局部变换
    FTransform LocalTransform = FTransform::Identity;

    // FK 计算后的组件空间变换
    FTransform ComponentTransform = FTransform::Identity;
};
```

假设骨骼数组如下。

| Index | BoneName | ParentIndex |
|---|---|---|
| 0 | Root | -1 |
| 1 | Spine | 0 |
| 2 | UpperArm | 1 |
| 3 | LowerArm | 2 |
| 4 | Hand | 3 |
| 5 | Weapon | 4 |

父骨骼始终排在子骨骼之前。

这么设计可以避免大量递归计算。

---

## 6.2 实现 FK 计算

```cpp
void CalculateFK(TArray<FMyBone>& Bones)
{
    // 按照父骨骼在前、子骨骼在后的顺序遍历
    for (int32 Index = 0; Index < Bones.Num(); ++Index)
    {
        FMyBone& Bone = Bones[Index];

        // 根骨骼没有父节点
        if (Bone.ParentIndex == INDEX_NONE)
        {
            Bone.ComponentTransform =
                Bone.LocalTransform;

            continue;
        }

        // 确保父骨骼已经完成计算
        check(Bone.ParentIndex >= 0);
        check(Bone.ParentIndex < Index);

        const FMyBone& ParentBone =
            Bones[Bone.ParentIndex];

        // 核心 FK 计算
        // 子骨骼局部变换 × 父骨骼组件空间变换
        Bone.ComponentTransform =
            Bone.LocalTransform *
            ParentBone.ComponentTransform;

        // 防止浮点误差积累导致四元数偏离单位长度
        Bone.ComponentTransform.NormalizeRotation();
    }
}
```

整个 FK 系统最关键的代码只有这一句：

```cpp
Bone.ComponentTransform =
    Bone.LocalTransform * ParentBone.ComponentTransform;
```

### 时间复杂度分析

假设角色拥有 N 根需要计算的骨骼。

- 每根骨骼只计算一次。
- 每次变换组合为常数级操作。
- 整体时间复杂度为 **O(N)**。
- 缓存所有骨骼变换需要 **O(N)** 空间。

如果一个角色具有 150 根参与计算的骨骼，100 个角色全部更新一次，就需要处理约 15000 根骨骼的变换。

这还没有计算动画解压、混合、IK、物理动画和蒙皮的开销。

---

## 6.3 UE5 源码对应实现

在 UE5 源码中，可以重点查看以下类和函数。

| 类或函数 | 作用 |
|---|---|
| `FReferenceSkeleton` | 保存参考骨骼层级及参考姿势 |
| `FCompactPose` | 保存动画求值使用的紧凑骨骼姿势 |
| `FComponentSpacePose` | 处理组件空间骨骼姿势 |
| `FCSPose<FCompactPose>` | 组件空间姿势的常见模板形式 |
| `USkinnedAsset::FillComponentSpaceTransforms` | 从局部空间计算组件空间变换 |
| `USkeletalMeshComponent::RefreshBoneTransforms` | 刷新骨骼变换 |
| `USkinnedMeshComponent::GetSocketTransform` | 获取骨骼或插槽变换 |

其中尤其值得关注的是：

```cpp
USkinnedAsset::FillComponentSpaceTransforms()
```

Epic 对这个函数的描述就是沿骨骼层级，将子骨骼相对变换与父骨骼组件空间变换进行组合。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/USkinnedAsset/FillComponentSpaceTransforms?application_version=5.8\&utm_source=chatgpt.com)

其核心逻辑可以简化为下面这样。

```cpp
// 教学伪代码，省略引擎中的检查和优化
void FillComponentSpaceTransforms(
    const TArray<FTransform>& LocalPose,
    const TArray<int32>& RequiredBones,
    TArray<FTransform>& ComponentPose)
{
    // 根骨骼直接使用局部变换
    ComponentPose[0] = LocalPose[0];

    // 遍历当前需要计算的骨骼
    for (int32 BoneIndex : RequiredBones)
    {
        if (BoneIndex == 0)
        {
            continue;
        }

        // 获取父骨骼索引
        const int32 ParentIndex =
            RefSkeleton.GetParentIndex(BoneIndex);

        // 执行 FK
        ComponentPose[BoneIndex] =
            LocalPose[BoneIndex] *
            ComponentPose[ParentIndex];

        ComponentPose[BoneIndex].NormalizeRotation();
    }
}
```

实际引擎实现还涉及骨骼索引映射、LOD、RequiredBones、并行求值、数据缓存和数学运算优化等。

---

# 七、UE5 动画系统什么时候执行 FK？

## 7.1 动画系统的整体流程

```mermaid
flowchart TD
    A["游戏线程 Tick"] --> B["动画更新 Update"]
    B --> C["状态机、BlendSpace、Montage"]
    C --> D["动画求值 Evaluate"]
    D --> E["动画采样与姿势混合"]
    E --> F["Local Space Pose"]
    F --> G["FK 转换到组件空间"]
    G --> H["IK、骨骼控制等节点"]
    H --> I["转换回局部空间"]
    I --> J["最终局部姿势"]
    F --> J
    J --> K["生成最终组件空间骨骼变换"]
    K --> L["骨骼附件与 Socket 更新"]
    K --> M["生成蒙皮所需数据"]
    M --> N["GPU 蒙皮与渲染"]

    style G fill:#2869aa,color:#fff
    style K fill:#2869aa,color:#fff
    style H fill:#ab6920,color:#fff
```

以上是常见流程的简化示意，实际调用顺序会受到动画蓝图、并行求值、物理混合等设置影响。

需要注意以下几点。

### ① 动画采样

动画资源中一般保存的是骨骼局部变换轨道。

例如某一帧：

```cpp
UpperArm.LocalRotation = 30度;
LowerArm.LocalRotation = 60度;
Hand.LocalRotation     = -30度;
```

运行时采样这些数据，生成当前时刻的骨骼姿势。

### ② 动画混合

例如角色同时进行：

- 下半身奔跑。
- 上半身挥剑。
- 头部看向敌人。

动画系统会依据权重、骨骼遮罩等规则混合姿势。

常规动画混合大量使用局部空间，也存在 Mesh Space 等其他混合方式。

### ③ FK 计算

根据混合结果，从父骨骼到子骨骼计算组件空间变换。

### ④ IK 和骨骼控制

如果需要脚底贴地、双手持枪、头部瞄准等操作，可能需要在组件空间进一步修改骨骼。

### ⑤ 最终骨骼变换与蒙皮

最终骨骼姿势用于计算蒙皮数据、更新武器挂载和获取 Socket 位置。

因此，**一次动画求值可能包含多次局部空间与组件空间转换，FK 并不一定只在每帧执行一次。**

---

## 7.2 动画蓝图中的 FK

UE5 动画蓝图中常见以下节点。

| 节点 | 中文作用 |
|---|---|
| Local To Component | 局部空间转换为组件空间 |
| Component To Local | 组件空间转换为局部空间 |
| Transform (Modify) Bone | 修改指定骨骼变换 |
| Two Bone IK | 两段式逆向运动学 |
| FABRIK | 多骨骼链逆向运动学 |
| Control Rig | 程序化骨骼控制 |

例如希望角色在攻击时额外旋转上臂。

```mermaid
flowchart LR
    A["基础攻击动画"] --> B["Local To Component"]
    B --> C["Transform Modify Bone<br/>修改上臂旋转"]
    C --> D["Component To Local"]
    D --> E["输出动画姿势"]
```

`Transform (Modify) Bone` 可以配置：

```cpp
Bone To Modify = upperarm_r

Rotation Mode = Add to Existing

Rotation Space = Bone Space

Rotation = (0, 30, 0)

Alpha = 1.0
```

实际旋转轴需要根据模型的骨骼局部坐标轴确定。

当上臂旋转后，前臂、手掌以及手中武器都会受到影响。

这里利用的就是 FK 层级传递关系。

UE 的 `Transform (Modify) Bone` 节点操作组件空间姿势，其内部参数可以选择不同的控制空间。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/animation-blueprint-transform-bone-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 八、FK 与 IK 的区别（面试高频）

## 8.1 工作方向不同

### FK 正向运动学

```mermaid
flowchart TD
    A["已知肩膀旋转角度"] --> B["计算肘部位置"]
    B --> C["已知肘部旋转角度"]
    C --> D["计算手腕位置"]
    D --> E["计算武器位置"]
    E --> F["得到剑尖位置"]

    style A fill:#2869aa,color:#fff
    style F fill:#257b58,color:#fff
```

### IK 逆向运动学

```mermaid
flowchart TD
    A["已知手掌目标位置"] --> B["读取肩膀位置与骨骼长度"]
    B --> C["IK 求解器"]
    D["肘部弯曲方向约束"] --> C
    C --> E["求解肩膀旋转"]
    C --> F["求解肘部旋转"]
    E --> G["更新骨骼姿势并验证末端位置"]
    F --> G

    style A fill:#2869aa,color:#fff
    style C fill:#ab6920,color:#fff
```

例如角色要伸手触摸墙壁。

**使用 FK：**

动画师需要调整肩膀、肘部、手腕，使手掌恰好触碰墙面。如果墙壁的位置改变，就需要重新调整关节姿势。

**使用 IK：**

直接指定手掌目标位置，由 IK 求解器计算肩膀和肘部应该如何旋转。

UE 的 Two Bone IK 节点还可以通过 Joint Target Location 控制中间关节的弯曲方向。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/animation-blueprint-two-bone-ik-in-unreal-engine?utm_source=chatgpt.com)

---

## 8.2 FK 与 IK 对比

| 对比项 | FK 正向运动学 | IK 逆向运动学 |
|---|---|---|
| 输入 | 骨骼局部变换 | 末端目标及约束 |
| 输出 | 全局骨骼姿势 | 满足目标的关节变换 |
| 计算方式 | 层级变换组合 | 解析求解或迭代求解 |
| 计算复杂度 | 完整骨架 O(N) | 与算法、链长、迭代次数有关 |
| 动画控制 | 便于控制运动过程和节奏 | 便于控制末端接触位置 |
| 解的数量 | 给定完整变换后结果确定 | 可能多解、无解 |
| 环境适应能力 | 单独使用时较弱 | 较强 |
| 性能开销 | 通常较低 | 通常更高，解析解可以很便宜 |
| 典型应用 | 跑步、挥剑、翻滚 | 脚底贴地、攀爬、双手持枪 |

## 8.3 为什么 FK 和 IK 经常结合使用？

以角色双手持枪为例。

```mermaid
flowchart TD
    A["基础持枪动画 FK"] --> B["确定右手姿势"]
    B --> C["枪械挂载到右手"]
    C --> D["获取枪械左手握把 Socket"]
    D --> E["将握把位置作为 IK 目标"]
    E --> F["Two Bone IK 求解左手"]
    F --> G["最终双手持枪姿势"]
```

右手通过 FK 控制武器的主要运动。

左手通过 IK 保证始终握在枪械的前握把上。

这样即使更换不同长度的枪械，也可以复用大量基础动画。

---

# 九、FK 在鸣潮类动作游戏中的实际应用

以下采用同类动作游戏的常见工程设计进行说明，不代表《鸣潮》实际项目源码。

## 9.1 普通攻击与技能攻击

一个挥剑动作通常涉及多根骨骼依次发力。

| 时间 | 动作 | 主要控制骨骼 |
|---|---|---|
| 0～0.15s | 蓄力、扭腰 | Pelvis、Spine |
| 0.15～0.25s | 肩膀带动手臂 | Clavicle、UpperArm |
| 0.25～0.35s | 前臂伸展 | LowerArm |
| 0.35～0.40s | 手腕翻转 | Hand |
| 0.40～0.60s | 收刀 | 整条骨骼链 |

由于 FK 的层级传递，腰部旋转、肩膀旋转、肘部旋转都会影响最终的剑尖轨迹。

动画师可以通过不同骨骼启动时间的差异，表现出动作的力量感、惯性和节奏。

这里的惯性感来自动画设计，也可以叠加物理模拟。

---

## 9.2 武器挂载与攻击检测

角色手中的武器一般通过 Socket（骨骼插槽）挂载。

例如：

```mermaid
flowchart TD
    A["hand_r 右手骨骼"] --> B["WeaponSocket 武器插槽"]
    B --> C["WeaponMesh 武器模型"]
    C --> D["SwordBase 剑根"]
    C --> E["SwordMiddle 剑身"]
    C --> F["SwordTip 剑尖"]
```

Socket 可以保存相对于所属骨骼的额外位置、旋转和缩放偏移。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/skeletal-mesh-sockets-in-unreal-engine?utm_source=chatgpt.com)

其变换计算可以理解为：

```cpp
// 武器插槽的世界变换
FTransform WeaponSocketWorld =
    SocketLocalTransform *
    HandComponentTransform *
    MeshComponentTransform;
```

在实际游戏中，一般直接使用 UE 提供的接口。

```cpp
// 获取武器剑尖世界位置
const FVector SwordTip =
    WeaponMesh->GetSocketLocation(TEXT("SwordTip"));

// 获取武器剑根世界位置
const FVector SwordBase =
    WeaponMesh->GetSocketLocation(TEXT("SwordBase"));
```

或者：

```cpp
// 获取完整的世界空间变换
const FTransform SwordTipTransform =
    WeaponMesh->GetSocketTransform(
        TEXT("SwordTip"),
        RTS_World
    );
```

工程中应当提前检查 Socket 是否存在，否则查询失败时可能取得组件自身的变换。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/Components/USkinnedMeshComponent/GetSocketTransform?application_version=5.5\&utm_source=chatgpt.com)

### 为什么高速挥剑容易漏判？

假设剑尖距离旋转中心 120 cm，在一帧内旋转了 60°。

剑尖实际扫过的圆弧长度为：

\[
S=r\theta
\]

\[
S=120\times\frac{\pi}{3}
\]

\[
S\approx125.66cm
\]

也就是说，一帧内剑尖可能移动超过一米。

如果只检测当前帧位置，就很容易漏过敌人。

因此战斗系统通常需要结合：

- 上一帧与当前帧的骨骼位置。
- Sphere Sweep（球形扫掠）。
- 武器多点采样。
- 高速旋转时的中间姿势采样。
- 单次攻击命中去重。
- 多人游戏中的服务器权威判定。

还要注意，两个剑尖位置之间的直线扫掠覆盖的是弦，实际挥剑轨迹可能是一段圆弧，仅使用一次直线扫掠仍可能漏判。

**FK 决定武器在哪里，攻击检测系统决定武器是否命中了目标。**

---

## 9.3 FK 与角色滑步问题

这也和角色动作位移中的滑步问题直接相关。

假设角色处于跑步动画的脚掌支撑阶段。

- 脚掌相对于角色以 400 cm/s 向后运动。
- 角色胶囊体以 600 cm/s 向前运动。

假设当前没有额外旋转，那么脚掌的世界速度为：

\[
V_{FootWorld}=V_{Character}+V_{FootLocal}
\]

\[
V_{FootWorld}=600-400=200cm/s
\]

这意味着脚掌虽然处于踩地阶段，却仍然以 200 cm/s 的速度向前滑动。

这就产生了滑步。

解决方案包括：

| 技术 | 作用 |
|---|---|
| Play Rate | 调整动画播放速度 |
| Stride Warping | 调整步幅 |
| Root Motion | 使用动画根骨骼位移驱动角色运动 |
| Distance Matching | 根据移动距离匹配动画进度 |
| Foot Lock | 支撑阶段锁定脚掌位置 |
| Foot IK | 调整脚掌位置与地面的接触关系 |

FK 可以正确计算动画所描述的脚掌位置，但它本身不会自动保证脚掌在世界空间中保持静止。

---

# 十、FK 和骨骼蒙皮是什么关系？

很多人学习 UE 动画时会把 FK 和蒙皮（Skinning）混为一谈。

两者处于骨骼动画系统的不同阶段。

```mermaid
flowchart TD
    A["动画关键帧"] --> B["动画采样与混合"]
    B --> C["FK 计算骨骼姿势"]
    C --> D["当前骨骼组件空间变换"]
    E["参考姿势逆矩阵"] --> F["计算蒙皮矩阵"]
    D --> F
    F --> G["根据骨骼权重变换顶点"]
    G --> H["最终角色模型"]

    style C fill:#2869aa,color:#fff
    style G fill:#257b58,color:#fff
```

## 10.1 FK 负责计算骨骼的位置和朝向

例如：

- 肩膀旋转了 30°。
- 肘部旋转了 60°。
- 手腕最终位于什么位置。

## 10.2 蒙皮负责让模型顶点跟随骨骼移动

以常见线性混合蒙皮 LBS（Linear Blend Skinning）为例。

使用列向量约定：

\[
V'=\sum_{i=1}^{n}w_iG_iB_i^{-1}V
\]

其中：

| 符号 | 含义 |
|---|---|
| \(V\) | 参考姿势下的原始顶点 |
| \(V'\) | 动画变形后的顶点 |
| \(w_i\) | 第 i 根骨骼对该顶点的权重 |
| \(G_i\) | FK 等处理得到的当前骨骼组件空间变换 |
| \(B_i^{-1}\) | 参考姿势骨骼变换的逆矩阵 |

例如肘部附近的一个模型顶点：

- 40% 受到上臂骨骼影响。
- 60% 受到前臂骨骼影响。

最终顶点位置就是两个骨骼变形结果的加权组合。

可以这样记忆：

**FK 决定骨架怎么动，蒙皮决定模型表面怎么跟着骨架动。**

---

# 十一、FK 的性能优化

在大型开放世界动作游戏中，大量怪物、NPC 同时存在时，骨骼变换也是需要关注的 CPU 开销之一。

## 11.1 骨骼 LOD

根据距离减少实际参与求值的骨骼数量。

| 距离 | 示例骨骼数量 | 处理方式 |
|---|---:|---|
| 近距离 | 150 | 完整身体、手指、面部骨骼 |
| 中距离 | 80 | 减少手指、面部、辅助骨骼 |
| 远距离 | 40 | 保留主要身体骨骼 |
| 极远距离 | 更少 | 简化动画或采用其他表现方案 |

这些数量仅为示例，具体需要根据模型与玩法确定。

注意保留必要的父骨骼链以及战斗、挂载所依赖的关键骨骼。

## 11.2 降低动画更新频率

例如：

- 主角每帧更新。
- 近距离怪物每帧更新。
- 中距离怪物每两帧更新一次。
- 远距离怪物每四帧更新一次。

UE 中可以结合 URO（Update Rate Optimization，更新频率优化）和 Animation Budget Allocator（动画预算分配器）。

对于依赖骨骼位置进行攻击判定的战斗对象，需要避免因降低更新频率导致判定数据过期。

## 11.3 减少空间转换次数

不推荐：

```mermaid
flowchart TD
    A["Local To Component"] --> B["修改上臂"]
    B --> C["Component To Local"]
    C --> D["Local To Component"]
    D --> E["修改手腕"]
    E --> F["Component To Local"]
```

推荐：

```mermaid
flowchart TD
    A["Local To Component"] --> B["修改上臂"]
    B --> C["修改手腕"]
    C --> D["执行 IK"]
    D --> E["Component To Local"]
```

在满足节点语义和求值顺序的前提下，将组件空间节点集中处理，可以减少不必要的空间转换。

这也是 Epic 官方文档给出的优化建议。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-blueprint-component-space-conversion-in-unreal-engine?utm_source=chatgpt.com)

## 11.4 多线程计算

FK 存在父子骨骼数据依赖。

```mermaid
flowchart TD
    A["Root"] --> B["Spine"]
    A --> C["左大腿"]
    A --> D["右大腿"]
    B --> E["左手臂"]
    B --> F["右手臂"]
    B --> G["头部"]
```

父骨骼没有计算完成之前，依赖它的子骨骼无法得到正确的最终变换。

但不同角色之间通常可以并行处理，已经获得共同父节点变换的不同骨骼分支也具备并行计算的条件。

实际项目中，通常优先采用角色级别的动画并行求值，避免对单个骨架拆分过多细小任务产生调度开销。

---

# 十二、FK 高频面试题及答案

## 问题一：什么是 FK？★★★★★

**回答：**

FK 是正向运动学，根据骨骼层级关系以及每根骨骼相对于父骨骼的局部变换，从根骨骼开始逐级计算所有子骨骼的最终位置和朝向。

在 UE 中，核心计算方式为：

```cpp
ComponentTransform =
    LocalTransform * ParentComponentTransform;
```

按照父骨骼优先的顺序遍历，整棵骨骼树的时间复杂度为 O(N)。

---

## 问题二：为什么父骨骼旋转会导致子骨骼位置变化？★★★★★

因为子骨骼的局部位置使用父骨骼的坐标系表示。

当父骨骼发生旋转时，其局部坐标轴也会随之旋转，因此子骨骼相对于父骨骼的偏移向量也会被旋转。

```cpp
ChildPosition =
    ParentPosition +
    ParentRotation.RotateVector(LocalPosition);
```

---

## 问题三：为什么动画数据通常保存局部空间变换？★★★★★

主要有以下原因：

1. 便于维护骨骼之间的父子关系。
2. 修改父骨骼时，子骨骼可以自然继承变化。
3. 有利于动画混合和分层动画。
4. 角色整体移动时不需要修改全部动画轨道。
5. 有利于动画复用、重定向与数据压缩。

例如角色从世界原点移动到一万米之外，同一份挥剑动画仍然可以继续使用。

---

## 问题四：FK 和 IK 哪个性能更好？★★★★★

一般情况下 FK 开销更低，因为每根骨骼只需要进行变换组合。

IK 可能需要进行：

- 三角函数求解。
- 方向计算。
- 关节约束处理。
- 多轮迭代。
- 收敛判断。

不过 Two Bone IK 可以通过解析方法求解，固定长度的两段骨骼计算量很小。

FABRIK、CCD 等迭代算法的复杂度通常可以表示为：

\[
O(N\times K)
\]

其中 N 表示骨骼链长度，K 表示迭代次数。

---

## 问题五：FK 为什么无法自动解决脚底贴地？★★★★★

因为 FK 根据已知的局部姿势推导脚掌位置，不会主动查询地形高度，也不会自动根据地面位置调整腿部角度。

通常的解决流程为：

1. 播放基础 FK 动画。
2. 对脚掌附近进行射线或形状检测。
3. 获取地面位置与法线。
4. 计算脚掌目标位置和旋转。
5. 调整骨盆高度。
6. 使用 Two Bone IK 修正腿部。
7. 必要时结合 Foot Lock 消除支撑阶段滑动。

---

## 问题六：如果只修改一根骨骼，是否需要重新计算全部骨骼？★★★★☆

从数学上来说不需要。

只需要重新计算：

- 当前骨骼。
- 当前骨骼的所有子孙骨骼。

例如修改右手腕，不需要重新计算左腿和头部。

可以通过 Dirty Flag（脏标记）、子树更新、姿势缓存等方式优化。

但 UE 实际动画求值是否只更新这些骨骼，需要根据具体节点和求值流程判断，完整姿势刷新仍然可能遍历全部 RequiredBones。

---

## 问题七：服务器没有渲染角色，是否还需要计算 FK？★★★★★

需要根据服务器的战斗判定方案决定。

如果服务器依赖以下数据：

- 武器 Socket 世界位置。
- 手部骨骼攻击位置。
- 骨骼碰撞体。
- 精确的动画驱动攻击轨迹。

那么服务器就需要维护足够及时的骨骼姿势，即使它不进行画面渲染。

如果服务器使用独立的配置化攻击轨迹、简化碰撞体和逻辑时间轴，则可以减少对完整骨骼动画求值的依赖。

这是多人动作游戏服务器性能优化中的重要设计点。

---

# 十三、最终总结

UE5 骨骼动画中，FK 最重要的知识可以归纳为以下五点。

| 核心知识 | 内容 |
|---|---|
| 本质 | 骨骼父子层级变换的逐级累积 |
| 输入 | 每根骨骼的局部变换 |
| 输出 | 组件空间或世界空间骨骼变换 |
| 核心算法 | 父骨骼优先遍历，组合变换 |
| 时间复杂度 | O(N) |

最需要记住的三行 UE C++ 代码：

```cpp
// 1. 计算骨骼组件空间变换
BoneCS = BoneLocal * ParentCS;

// 2. 计算骨骼世界空间变换
BoneWorld = BoneCS * ComponentToWorld;

// 3. 单独使用四元数组合旋转
BoneRotation = ParentRotation * LocalRotation;
```

对于 UE5 动作游戏客户端开发，建议将以下知识点串联起来学习。

```mermaid
flowchart TD
    A["骨骼层级与坐标空间"] --> B["FK 正向运动学"]
    B --> C["IK 逆向运动学"]
    B --> D["骨骼蒙皮"]
    B --> E["Socket 武器挂载"]
    C --> F["脚底贴地与双手持枪"]
    C --> G["Two Bone IK、FABRIK、CCD"]
    E --> H["武器轨迹与攻击判定"]
    D --> I["GPU 蒙皮与动画性能优化"]

    style B fill:#2869aa,color:#fff
    style C fill:#257b58,color:#fff
```

**FK 是理解 UE5 骨骼动画系统的基础。掌握 FK 之后，再学习 Two Bone IK 的余弦定理推导、FABRIK 前后迭代求解、CCD 逐关节旋转以及 Full Body IK，会容易很多。**
