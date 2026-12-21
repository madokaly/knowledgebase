# UE5 动作位移与滑步问题详解

在《鸣潮》《原神》《鬼泣》这类第三人称动作游戏中，**动作位移（Motion Displacement）** 是连接动画系统、角色移动系统、战斗系统和网络同步系统的核心技术之一。

例如以下场景都涉及动作位移问题。

- 角色奔跑时，脚底像踩在冰面上一样滑动。
- 角色停止移动后，身体还在向前滑行。
- 角色释放攻击技能时，双脚没有迈步，身体却向前移动。
- 角色攻击敌人时，距离过远打不到，距离过近又穿过敌人。
- 角色原地转身时，双脚绕着身体旋转。
- 角色播放翻滚动画后，突然被拉回原来的位置。
- 多人游戏中，其他玩家移动时出现明显滑步。

下面以 **UE5 商业动作游戏客户端开发** 为背景，从数学原理、底层实现、解决方案、战斗系统设计和面试问题几个方面深入讲解。

---

# 一、滑步问题的本质

## 1. 什么是滑步（Foot Sliding）

现实生活中，人在向前行走时，一只脚踩在地面上，在另一只脚迈出的过程中，支撑脚相对于地面的位置基本保持不变。

游戏中，如果角色的脚已经踩在地面上，却仍然相对于地面发生非预期移动，就会产生滑步。

**滑步的本质是动画中脚部的运动，与角色在游戏世界中的实际运动不匹配。**

先通过下面的交互演示观察这个现象。

可以切换身体移动速度，拖动时间进度，观察脚底相对于初始落脚点的位置变化。特别注意“先慢后快”的情况。



即使最终移动距离完全一致，只要中间过程的速度不匹配，仍然会发生滑步。

## 2. UE5 中角色的两套运动

在 UE5 的 `ACharacter` 中，角色通常由以下几个重要部分组成。

```mermaid
flowchart TD
    A["ACharacter<br/>游戏角色"] --> B["CapsuleComponent<br/>胶囊体"]
    A --> C["CharacterMovementComponent<br/>角色移动组件"]
    B --> D["SkeletalMeshComponent<br/>骨骼网格体"]
    D --> E["AnimInstance<br/>动画实例"]
    E --> F["Root Bone<br/>根骨骼"]
    F --> G["Pelvis<br/>骨盆"]
    G --> H["Left Leg<br/>左腿"]
    G --> I["Right Leg<br/>右腿"]
    C -->|"移动与碰撞"| B
    E -.->|"提取根运动"| C
```

| 组件 | 中文名称 | 主要职责 |
|---|---|---|
| CapsuleComponent | 胶囊体组件 | 角色碰撞、逻辑位置 |
| CharacterMovementComponent | 角色移动组件，简称 CMC | 速度、加速度、重力、碰撞、网络预测 |
| SkeletalMeshComponent | 骨骼网格体组件 | 角色模型的视觉表现 |
| AnimInstance | 动画实例 | 动画播放、混合、姿势计算 |
| Root Bone | 根骨骼 | 记录动画整体位移及旋转 |
| Pelvis | 骨盆骨骼 | 身体重心、上下起伏、扭转 |
| Foot Bone | 脚部骨骼 | 脚部最终姿势 |
| IK Foot Bone | 足部 IK 骨骼 | 为脚部位置修正提供目标 |

这里需要重点理解两种运动。

### ① 逻辑位移

由角色移动组件等游戏逻辑驱动胶囊体移动。

```cpp
// 添加向前移动的输入
AddMovementInput(GetActorForwardVector(), 1.0f);
```

最终由 CMC 计算速度和实际位移。

```cpp
// 简化后的移动计算
FVector DeltaLocation = Velocity * DeltaTime;
```

### ② 动画位移

骨骼动画改变每一根骨骼相对于模型的位置。

例如角色向前奔跑时，支撑脚相对于身体向后移动。

如果身体向前移动的速度与支撑脚向后移动的速度恰好抵消，那么脚底就能稳定踩在地面上。

---

# 二、滑步的数学原理

这是理解所有滑步解决方案的基础。

## 1. 脚部世界坐标如何计算

先忽略旋转与缩放。

脚部的世界坐标可以表示为：

$$
P_{Foot}=P_{Mesh}+P_{FootLocal}
$$

其中：

- \(P_{Foot}\) 为脚部世界坐标。
- \(P_{Mesh}\) 为模型组件世界坐标。
- \(P_{FootLocal}\) 为脚部相对于模型组件的位置，即组件空间位置。

对时间求导得到速度：

$$
V_{Foot}=V_{Mesh}+V_{FootLocal}
$$

在静止地面上，支撑脚不发生滑动的条件为：

$$
\boxed{V_{Foot}=0}
$$

因此：

$$
\boxed{V_{Mesh}=-V_{FootLocal}}
$$

也就是说，角色身体向前移动的速度，需要与支撑脚相对于身体向后运动的速度相互抵消。

## 2. 举一个具体例子

假设角色奔跑动画的设计速度为 `400 cm/s`。

即支撑阶段，脚部相对于角色身体的平均后移速度为 `400 cm/s`。

| 实际移动速度 | 脚部相对速度 | 脚部世界速度 | 表现 |
|---:|---:|---:|---|
| 400 | -400 | 0 | 正常 |
| 500 | -400 | +100 | 向前滑步 |
| 600 | -400 | +200 | 严重向前滑步 |
| 300 | -400 | -100 | 向后滑步 |
| 200 | -400 | -200 | 严重向后滑步 |
| 0 | -400 | -400 | 原地跑步 |

假设角色实际移动速度为 `600 cm/s`，动画设计速度为 `400 cm/s`，支撑脚接触地面的时间为 `0.2s`。

滑动距离为：

$$
D_{Slide}=(600-400)\times0.2
$$

$$
\boxed{D_{Slide}=40cm}
$$

一只脚每次踩地都会向前滑动 40 厘米，视觉上会非常明显。

## 3. 为什么速度完全一致，仍然可能滑步？

因为上面的公式只考虑了平均速度和直线运动。

实际的脚部世界坐标还受到角色旋转的影响。

$$
P_{Foot}=P_{Mesh}+R P_{Local}
$$

进一步求导：

$$
V_{Foot}=V_{Mesh}
+\omega\times(RP_{Local})
+RV_{Local}
$$

其中：

- \(R\) 为模型旋转矩阵。
- \(\omega\) 为模型角速度。
- \(\times\) 为向量叉乘。
- \(V_{Local}\) 为脚部在组件空间中的速度。

因此以下情况都会影响脚部最终的位置。

- 角色整体移动。
- 角色整体旋转。
- 骨骼动画播放。
- 动画混合。
- IK 修正。
- 网络平滑造成的模型偏移。

如果站在移动平台上，还需要考虑平台接触点的速度。

最终更通用的约束是：

$$
\boxed{V_{Foot}-V_{Ground}\approx0}
$$

该约束主要针对脚部实际接触地面的阶段，以及接触面的切向运动。

---

# 三、动作位移的四种主要实现方式

UE5 动作游戏中，常见的位移实现方式有以下几种。

| 实现方式 | 中文名称 | 主要控制方 | 常见应用 | 重要程度 |
|---|---|---|---|---|
| In-Place | 原地动画 | 游戏逻辑 | 行走、奔跑、八方向移动 | ★★★★★ |
| Root Motion | 根运动 | 动画数据 | 攻击、翻滚、处决 | ★★★★★ |
| Curve Driven Movement | 曲线驱动位移 | 程序与动画配置 | 冲刺、突进、击退 | ★★★★★ |
| Root Motion Source | 根运动源 | CMC 程序化运动 | GAS 技能位移、跳跃、拉拽 | ★★★★★ |

另外还有两个非常重要的动画适配技术。

- **Motion Warping（运动扭曲）**，负责调整动作整体位移和朝向。
- **Pose Warping（姿势扭曲）**，负责调整骨骼姿势、步幅和运动方向。

两者后面会重点讲解。

---

# 四、In-Place 原地动画

## 1. 什么是原地动画

原地动画就是角色播放跑步、行走等动画时，根骨骼没有持续向前的位移。

角色看起来像在跑步机上跑步。

实际的角色移动由程序控制。

例如：

```cpp
void AMyCharacter::MoveForward(float Value)
{
    if (Controller && Value != 0.0f)
    {
        // 获取角色前进方向
        FVector Direction = GetActorForwardVector();

        // 向移动组件提供输入
        AddMovementInput(Direction, Value);
    }
}
```

动画蓝图根据角色当前速度播放对应动画。

```cpp
void UMyAnimInstance::NativeUpdateAnimation(float DeltaSeconds)
{
    Super::NativeUpdateAnimation(DeltaSeconds);

    APawn* Pawn = TryGetPawnOwner();

    if (!Pawn)
    {
        return;
    }

    // 获取角色实际速度
    const FVector Velocity = Pawn->GetVelocity();

    // 只计算水平速度，排除跳跃和下落速度
    GroundSpeed = Velocity.Size2D();
}
```

整体流程如下。

```mermaid
flowchart TD
    A["玩家输入"] --> B["AddMovementInput"]
    B --> C["CharacterMovementComponent"]
    C --> D["计算加速度和速度"]
    D --> E["碰撞检测及胶囊体移动"]
    E --> F["获取实际移动速度"]
    F --> G["动画蓝图"]
    G --> H["Blend Space<br/>混合空间"]
    H --> I["输出骨骼姿势"]
```

这种方案的主要特点是游戏逻辑控制角色移动，动画根据移动状态进行适配。

## 2. 为什么原地动画容易滑步？

假设美术提供了以下三套动画。

| 动画 | 设计速度 |
|---|---:|
| Idle（待机） | 0 cm/s |
| Walk（行走） | 150 cm/s |
| Run（奔跑） | 400 cm/s |

程序中设置：

```cpp
GetCharacterMovement()->MaxWalkSpeed = 600.0f;
```

当角色达到最大速度时：

- 胶囊体每秒移动 600 cm。
- 奔跑动画只表现出每秒移动 400 cm 的步伐。

自然会出现滑步。

即使在 Blend Space 中把 Run 动画放在 600 的位置，也不会自动改变动画自身的步幅和步频。

**Blend Space 的采样坐标与动画本身的运动速度是两个不同的概念。**

---

# 五、解决方案一：动态调整动画播放速率（Play Rate）

这是最简单、最常见的解决方案之一。

## 1. 实现原理

假设动画原始速度为 `400 cm/s`。

如果将动画播放速度调整为两倍，那么相同的步幅会在一半的时间内完成，等效运动速度就变成了 `800 cm/s`。

计算公式为：

$$
\boxed{PlayRate=\frac{ActualSpeed}{AnimationSpeed}}
$$

| 实际移动速度 | 动画设计速度 | 播放倍率 |
|---:|---:|---:|
| 200 | 400 | 0.5 |
| 300 | 400 | 0.75 |
| 400 | 400 | 1.0 |
| 500 | 400 | 1.25 |
| 600 | 400 | 1.5 |
| 800 | 400 | 2.0 |

## 2. C++ 实现

```cpp
// 动画的原始设计速度
UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)
float RunAnimationSpeed = 400.0f;

// 当前动画播放倍率
UPROPERTY(BlueprintReadOnly)
float RunPlayRate = 1.0f;
```

```cpp
void UMyAnimInstance::UpdateRunPlayRate(float DeltaTime)
{
    // 防止除零
    if (RunAnimationSpeed <= KINDA_SMALL_NUMBER)
    {
        RunPlayRate = 1.0f;
        return;
    }

    // 根据实际速度计算目标动画倍率
    float TargetRate = GroundSpeed / RunAnimationSpeed;

    // 限制播放倍率，避免动作过慢或过快
    TargetRate = FMath::Clamp(TargetRate, 0.85f, 1.2f);

    // 平滑调整动画播放速度
    RunPlayRate = FMath::FInterpTo(
        RunPlayRate,
        TargetRate,
        DeltaTime,
        12.0f
    );
}
```

然后将 `RunPlayRate` 连接到动画蓝图中对应的 Sequence Player 或 Blend Space Player 的 `Play Rate` 输入。

这里的倍率范围和平滑参数都是示例，需要根据项目动画进行调整。

## 3. 如何获得动画的设计速度？

这是面试中经常被忽略的一个问题。

### 方法一：通过原始 Root Motion 动画计算

假设美术制作的原始动画包含根骨骼位移。

动画长度为 0.8 秒，根骨骼向前移动 320 cm。

那么：

$$
AnimationSpeed=\frac{320}{0.8}=400cm/s
$$

可以在动画导入或离线处理阶段计算并保存。

```cpp
// 提取整段动画的根运动
const float Length = Sequence->GetPlayLength();

if (Length > KINDA_SMALL_NUMBER)
{
    const FTransform RootMotion =
        Sequence->ExtractRootMotion(
            0.0f,
            Length,
            false
        );

    // 适用于直线、稳定运动的循环动画
    const float AnimationSpeed =
        RootMotion.GetTranslation().Size2D() / Length;
}
```

对于转弯、折返动画，应分段累计实际路径长度或沿指定方向计算，不能简单使用首尾位置之差。

### 方法二：通过脚部骨骼推算

对于已经去掉根运动的原地动画，可以分析支撑阶段脚部的组件空间位置。

假设：

- 0.1 秒时，左脚 X 坐标为 40 cm。
- 0.3 秒时，左脚 X 坐标为 -40 cm。

那么对应的设计速度约为：

$$
V=\frac{40-(-40)}{0.3-0.1}=400cm/s
$$

实际项目中可以采样多个接触区间，降低单帧噪声和脚部滚动的影响。

## 4. Play Rate 的缺点

如果角色获得一个增加 100% 移动速度的 Buff，那么动画可能需要两倍速播放。

这会导致：

- 腿部摆动过快。
- 手臂摆动过快。
- 身体上下起伏频率异常。
- 脚步音效频率异常。
- 角色动作显得轻飘，缺乏重量感。

并且，一旦对倍率进行限制或平滑，就会留下部分速度误差。

所以商业项目通常会结合下面的步幅调整技术。

---

# 六、解决方案二：Stride Warping（步幅扭曲）

这是 UE5 角色移动动画非常重要的技术。

## 1. 什么是 Stride Warping

Stride Warping 可以根据角色实际移动速度，动态调整动画中左右脚之间的距离，从而改变步幅。

Epic 官方提供的 Stride Warping 节点可以根据角色移动速度与动画根运动速度之间的比例调整步幅。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/pose-warping-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

先理解两个概念。

| 名称 | 含义 |
|---|---|
| 步幅（Stride Length） | 一个完整步态周期前进的距离 |
| 步频（Stride Frequency） | 每秒完成的步态周期数量 |

移动速度可以表示为：

$$
V=StrideLength\times StrideFrequency
$$

因此：

- Play Rate 主要调整步频。
- Stride Warping 主要调整步幅。

## 2. 数学原理

假设角色原始动画速度为 `400 cm/s`，实际移动速度为 `500 cm/s`。

步幅缩放比例为：

$$
\boxed{StrideScale=\frac{500}{400}=1.25}
$$

意味着将动画的步幅扩大到原来的 1.25 倍。

例如原始动画中：

| 骨骼 | 原始前后位置 | 调整后位置 |
|---|---:|---:|
| 左脚 | +40 cm | +50 cm |
| 右脚 | -40 cm | -50 cm |
| 双脚间距 | 80 cm | 100 cm |

在动画播放时间不变的情况下，角色可以表现出更快的移动速度。

### 简化的向量计算

假设：

- \(P\) 为原始脚部位置。
- \(O\) 为步幅缩放参考点。
- \(D\) 为单位移动方向。
- \(S\) 为步幅缩放比例。

首先计算脚部位置在移动方向上的投影：

$$
L=(P-O)\cdot D
$$

然后调整该方向上的距离：

$$
\boxed{P'=P+D\times L\times(S-1)}
$$

这样可以只修改移动方向上的步幅，尽量保留侧向间距。

对应的简化 C++ 实现：

```cpp
FVector CalculateStrideWarping(
    const FVector& FootPosition,
    const FVector& PivotPosition,
    const FVector& MoveDirection,
    float StrideScale)
{
    // 获取归一化移动方向
    const FVector Dir = MoveDirection.GetSafeNormal();

    // 计算脚部相对于参考点的位置
    const FVector Offset = FootPosition - PivotPosition;

    // 计算移动方向上的投影长度
    const float ProjectedLength =
        FVector::DotProduct(Offset, Dir);

    // 计算新的脚部目标位置
    return FootPosition
        + Dir * ProjectedLength * (StrideScale - 1.0f);
}
```

这是几何原理示例。UE 实际节点还需要处理 IK 骨骼、骨盆补偿、腿长限制、地面法线等问题。

## 3. 为什么需要 IK？

假设角色腿长只有 90 cm。

如果直接将脚部向前移动 50 cm，可能会导致：

- 腿部被过度拉伸。
- 膝盖反向弯曲。
- 脚部无法到达目标位置。
- 脚底离开地面。

因此需要通过 IK（Inverse Kinematics，逆向运动学）重新计算大腿、小腿和脚部的姿势。

```mermaid
flowchart TD
    A["原始奔跑动画"] --> B["获取实际移动速度"]
    B --> C["计算步幅缩放比例"]
    C --> D["调整左右脚 IK 目标"]
    D --> E["检查腿部可达范围"]
    E --> F["调整骨盆位置"]
    F --> G["IK 求解大腿和小腿"]
    G --> H["输出修正后的动画姿势"]
```

## 4. UE5 中如何配置

启用相关插件。

- Animation Warping（动画扭曲）
- IK Rig（IK 骨骼绑定，按项目需要）

在动画蓝图的 AnimGraph 中使用 `Stride Warping` 节点。

常见参数如下。

| 参数 | 中文含义 |
|---|---|
| Evaluation Mode | 计算模式 |
| Locomotion Speed | 角色实际移动速度 |
| Stride Scale | 步幅缩放比例 |
| Stride Direction | 步幅调整方向 |
| Pelvis Bone | 骨盆骨骼 |
| IK Foot Root Bone | 足部 IK 根骨骼 |
| Foot Definitions | 左右脚骨骼定义 |
| Pelvis IK Foot Solver | 骨盆补偿求解器 |
| Min Root Motion Speed Threshold | 最小根运动速度阈值 |

需要注意两种计算方式。

- **Graph 模式**可以利用动画图中的根运动数据计算步幅比例。
- **Manual 模式**由程序主动提供步幅比例和方向，适合没有可用根运动数据的纯原地动画。

如果动画已经完全删除根运动数据，就需要额外提供参考速度等信息。

## 5. Play Rate 与 Stride Warping 结合

这是更适合商业项目的方案。

假设：

- 原始动画速度为 400 cm/s。
- 实际移动速度为 600 cm/s。
- 最大允许动画倍率为 1.2。

首先计算：

$$
PlayRate=1.2
$$

调整后的动画速度为：

$$
400\times1.2=480cm/s
$$

剩余的速度差通过步幅调整。

$$
StrideScale=\frac{600}{480}=1.25
$$

最终：

$$
400\times1.2\times1.25=600cm/s
$$

对应代码：

```cpp
// 当前动画设计速度
const float BaseSpeed = 400.0f;

// 角色实际速度
const float ActualSpeed = GroundSpeed;

// 计算速度比例
const float SpeedRatio = ActualSpeed / BaseSpeed;

// 优先适度调整动画播放速率
const float PlayRate = FMath::Clamp(
    SpeedRatio,
    0.85f,
    1.2f
);

// 剩余速度差交给步幅调整
const float StrideScale = FMath::Clamp(
    ActualSpeed / (BaseSpeed * PlayRate),
    0.8f,
    1.3f
);
```

如果两种调整都达到上限，仍然无法匹配实际速度，就应该切换到更合适的冲刺动画。

**不要试图依靠一套奔跑动画覆盖从缓慢行走到高速冲刺的全部速度区间。**

---

# 七、解决方案三：Root Motion（根运动）

这是动作战斗游戏中最重要的位移技术之一。

## 1. 什么是 Root Motion

Root Motion 指从动画的根骨骼中提取位移和旋转信息，将其应用到角色移动组件上，从而驱动角色整体移动。

例如美术制作了一段向前挥刀的动画。

| 动画时间 | 根骨骼累计位移 |
|---:|---:|
| 0.0s | 0 cm |
| 0.1s | 5 cm |
| 0.2s | 20 cm |
| 0.3s | 70 cm |
| 0.4s | 150 cm |
| 0.5s | 190 cm |
| 0.6s | 200 cm |

整个挥刀过程前进 200 cm。

使用 Root Motion 后，角色胶囊体会根据动画提供的位移增量移动。

这样角色什么时候抬脚、什么时候蹬地、什么时候爆发前冲，就可以由美术制作的动画节奏决定。

## 2. 为什么不开启 Root Motion 会被拉回原地？

这是一个非常经典的问题。

当动画包含根骨骼位移，但未正确提取并应用时：

```mermaid
flowchart TD
    A["开始播放攻击动画"] --> B["根骨骼向前移动"]
    B --> C["角色模型向前移动 200 cm"]
    C --> D["胶囊体仍停留在原地"]
    D --> E["攻击动画结束"]
    E --> F["切换回待机动画"]
    F --> G["根骨骼恢复默认位置"]
    G --> H["模型突然被拉回胶囊体"]
```

此时会出现两个问题。

1. 视觉模型已经向前移动，逻辑碰撞体仍在原地。
2. 动画结束后，模型突然回退。

正确使用 Root Motion 后，UE 会提取根骨骼运动，将位移交给移动组件处理，使胶囊体与角色的整体运动保持一致。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/root-motion-in-unreal-engine?utm_source=chatgpt.com)

## 3. Root Motion 底层实现原理

假设当前动画播放时间为 \(t_1\)，上一帧为 \(t_0\)。

根骨骼在两个时间点的变换分别为：

$$
T_0=T_{Root}(t_0)
$$

$$
T_1=T_{Root}(t_1)
$$

使用列向量矩阵表示，相对根运动变换为：

$$
\Delta T=T_0^{-1}T_1
$$

其中包含：

- Translation（位移）
- Rotation（旋转）

单纯考虑直线位移时，可以简化为：

$$
\Delta P=P_{Current}-P_{Previous}
$$

例如：

```cpp
// 上一帧根骨骼的位置
FVector PreviousRootLocation(100, 0, 0);

// 当前帧根骨骼的位置
FVector CurrentRootLocation(115, 0, 0);

// 当前帧需要提取的位移
FVector DeltaRootMotion =
    CurrentRootLocation - PreviousRootLocation;

// 当前帧前进 15 cm
```

然后根据本帧时间计算移动速度。

```cpp
FVector RootMotionVelocity =
    DeltaRootMotion / DeltaTime;
```

实际引擎还需要处理旋转变换、动画循环、Montage 段落切换、混合权重以及局部空间到世界空间的转换。

## 4. UE5 底层源码调用链

重点关注以下源码文件。

| 文件 | 主要作用 |
|---|---|
| `CharacterMovementComponent.cpp` | 根运动消费、移动、碰撞 |
| `Character.cpp` | Character 根运动与网络处理 |
| `AnimInstance.cpp` | 动画更新、根运动管理 |
| `AnimMontage.cpp` | 蒙太奇推进、根运动提取 |
| `AnimSequence.cpp` | 动画序列根运动计算 |
| `SkeletalMeshComponent.cpp` | 骨骼组件更新和根运动转换 |

以传统 `ACharacter + CharacterMovementComponent` 的 Montage 根运动路径为例，主要调用关系可以简化为：

```mermaid
flowchart TD
    A["CMC TickComponent"] --> B["PerformMovement"]
    B --> C["TickCharacterPose<br/>推进角色动画"]
    C --> D["推进 Montage"]
    D --> E["提取 Root Motion"]
    E --> F["ConsumeRootMotion<br/>消费根运动"]
    F --> G["ConvertLocalRootMotionToWorld<br/>转换到世界空间"]
    G --> H["CalcAnimRootMotionVelocity<br/>计算根运动速度"]
    H --> I["StartNewPhysics"]
    I --> J["PhysWalking / PhysFalling"]
    J --> K["移动胶囊体并处理碰撞"]
```

这是用于理解核心职责的简化调用链，具体执行顺序会受到 UE5 小版本、移动模式和网络角色影响。

### 关键函数

```cpp
UCharacterMovementComponent::PerformMovement()
```

负责执行角色本次移动。

```cpp
UCharacterMovementComponent::TickCharacterPose()
```

负责在需要时推进角色动画并获取根运动。

```cpp
UAnimSequence::ExtractRootMotion()
```

负责提取指定时间区间的根运动。

```cpp
USkeletalMeshComponent::ConsumeRootMotion()
```

负责获取并消费积累的根运动数据。

```cpp
UCharacterMovementComponent::CalcAnimRootMotionVelocity()
```

负责根据根运动位移与时间计算速度。

```cpp
UCharacterMovementComponent::ConstrainAnimRootMotionVelocity()
```

根据移动状态对根运动速度进行约束。

## 5. 如何开启 Root Motion

### 第一步：动画资源设置

打开 Animation Sequence，找到 Root Motion 设置。

| 参数 | 作用 |
|---|---|
| Enable Root Motion | 启用根运动提取 |
| Root Motion Root Lock | 设置根骨骼锁定参考位置 |
| Force Root Lock | 强制锁定根骨骼 |
| Use Normalized Root Motion Scale | 使用归一化根运动缩放 |

Root Lock 常见选项：

- Ref Pose，参考姿势。
- Anim First Frame，动画第一帧。
- Zero，原点。

### 第二步：动画蓝图设置

打开 Animation Blueprint → Class Defaults → Root Motion Mode。

| 模式 | 作用 |
|---|---|
| No Root Motion Extraction | 保留动画中的根运动，不进行提取 |
| Ignore Root Motion | 提取根运动，但不应用到角色移动 |
| Root Motion from Everything | 从参与最终姿势的动画中提取并混合根运动 |
| Root Motion from Montages Only | 仅从符合条件的 Montage 中提取根运动 |

对于传统 UE5 多人动作游戏，通常优先选择：

```cpp
RootMotionFromMontagesOnly
```

这样可以使基础移动采用原地动画，攻击、翻滚等一次性动作通过 Montage 使用根运动。Epic 也将该模式列为适合网络多人游戏的模式。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/Animation/ERootMotionMode__Type?application_version=5.5\&utm_source=chatgpt.com)

## 6. 开启 Root Motion 就一定不会滑步吗？

不一定。

例如美术制作的攻击动作前进 200 cm，但角色前方 100 cm 有一堵墙。

| 项目 | 位移 |
|---|---:|
| 动画期望移动距离 | 200 cm |
| 胶囊体实际移动距离 | 100 cm |
| 无法完成的移动距离 | 100 cm |

CMC 受到碰撞限制，无法继续前进，但动画仍然可能继续播放。

就会出现角色顶着墙壁滑步的现象。

其他原因还包括：

- 动画本身存在脚底漂移。
- 根骨骼位移曲线制作不准确。
- 动画混合导致支撑脚偏移。
- Motion Warping 调整幅度过大。
- 动画重定向改变腿长和步幅。
- 网络纠正造成模型位置变化。

此外，Walking、Falling 等移动模式会对根运动的垂直位移进行约束，不能简单假设动画中存在 Z 轴位移，角色就一定能按照动画飞起来。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/root-motion-in-unreal-engine?utm_source=chatgpt.com)

---

# 八、解决方案四：曲线驱动位移（Curve Driven Movement）

这是动作战斗系统中非常实用的一种方案。

## 1. 为什么需要曲线驱动位移？

假设策划设计一个冲刺攻击技能。

- 技能总时长 0.8 秒。
- 前摇 0.2 秒。
- 突进 0.3 秒。
- 后摇 0.3 秒。
- 突进距离 300 cm。
- 突进过程先加速再减速。

如果使用简单的匀速移动：

```cpp
float Speed = 300.0f / 0.3f;
```

角色会以固定的 `1000 cm/s` 进行移动。

但是动画中的身体发力通常具有明显的加速和减速过程，匀速运动很容易破坏动作的力量感。

这时可以使用位移曲线。

## 2. 使用累计距离曲线

例如，美术或策划提供以下曲线。

| 时间 | 累计移动距离 | 当前区间移动距离 |
|---:|---:|---:|
| 0.0s | 0 cm | 0 cm |
| 0.2s | 0 cm | 0 cm |
| 0.25s | 20 cm | 20 cm |
| 0.3s | 80 cm | 60 cm |
| 0.35s | 180 cm | 100 cm |
| 0.4s | 260 cm | 80 cm |
| 0.45s | 290 cm | 30 cm |
| 0.5s | 300 cm | 10 cm |
| 0.8s | 300 cm | 0 cm |

每帧需要移动的距离为：

$$
\boxed{\Delta D=Curve(t_{Current})-Curve(t_{Previous})}
$$

例如从 0.3 秒推进到 0.35 秒。

$$
\Delta D=180-80=100cm
$$

本帧就需要请求向前移动 100 cm。

## 3. C++ 实现

```cpp
// 位移曲线，记录累计移动距离
UPROPERTY(EditDefaultsOnly)
TObjectPtr<UCurveFloat> MovementCurve;

// 技能已经执行的时间
float ElapsedTime = 0.0f;

// 技能持续时间
float Duration = 0.8f;

// 技能开始时确定的移动方向
FVector DashDirection;
```

下面是在自定义 CMC 中执行的简化示例。

```cpp
void UMyMovementComponent::PhysSkillDash(float DeltaTime)
{
    if (!MovementCurve || DeltaTime <= SMALL_NUMBER)
    {
        return;
    }

    // 保存上一帧时间
    const float PreviousTime = ElapsedTime;

    // 推进技能时间
    ElapsedTime = FMath::Min(
        ElapsedTime + DeltaTime,
        Duration
    );

    // 上一帧的累计移动距离
    const float PreviousDistance =
        MovementCurve->GetFloatValue(PreviousTime);

    // 当前帧的累计移动距离
    const float CurrentDistance =
        MovementCurve->GetFloatValue(ElapsedTime);

    // 计算本帧应移动的距离
    const float DeltaDistance =
        CurrentDistance - PreviousDistance;

    // 转换成世界空间位移
    const FVector DeltaMove =
        DashDirection.GetSafeNormal() * DeltaDistance;

    const FVector OldLocation =
        UpdatedComponent->GetComponentLocation();

    FHitResult Hit;

    // 使用移动组件执行带碰撞检测的移动
    SafeMoveUpdatedComponent(
        DeltaMove,
        UpdatedComponent->GetComponentQuat(),
        true,
        Hit
    );

    // 根据实际位移更新速度
    Velocity =
        (UpdatedComponent->GetComponentLocation() - OldLocation)
        / DeltaTime;

    // 如果撞到障碍物
    if (Hit.IsValidBlockingHit())
    {
        // 可以停止突进、进入撞墙动作或沿墙滑动
        EndSkillDash();
        return;
    }

    // 技能位移结束
    if (ElapsedTime >= Duration)
    {
        EndSkillDash();
    }
}
```

这是移动核心逻辑示例。正式项目还需要补充地面检测、斜坡处理、移动子步、剩余时间处理和网络预测。

## 4. 为什么推荐累计距离曲线？

假设使用速度曲线：

```cpp
DeltaDistance = SpeedCurve->GetFloatValue(Time) * DeltaTime;
```

这属于数值积分。

在不同帧率下，如果速度变化很快，可能出现不同程度的积分误差。

使用累计距离曲线：

```cpp
DeltaDistance = CurrentDistance - PreviousDistance;
```

各帧位移相加可以抵消中间项。

$$
(D_1-D_0)+(D_2-D_1)+\cdots+(D_n-D_{n-1})
$$

最终得到：

$$
D_n-D_0
$$

只要到达相同的结束时间，在方向不变、没有碰撞等额外约束的情况下，总请求距离就能保持一致。

这是解决低帧率下技能位移不一致的一种常用思路。

---

# 九、解决方案五：Motion Warping（运动扭曲）

这是动作游戏中解决攻击距离适配、攻击吸附、处决对位等问题的核心技术。

## 1. 为什么需要 Motion Warping？

假设角色有一个固定向前移动 200 cm 的攻击动画。

现在敌人可能出现在任意距离。

| 敌人距离 | 动画固定位移 | 结果 |
|---:|---:|---|
| 100 cm | 200 cm | 可能穿过敌人 |
| 200 cm | 200 cm | 可能与敌人重叠 |
| 300 cm | 200 cm | 可能刚好进入攻击距离 |
| 500 cm | 200 cm | 距离不足 |

如果为每一种距离单独制作动画，成本会非常高。

Motion Warping 可以根据动态目标位置，在指定的动画时间窗口内修改根运动，使角色尽可能到达期望位置和朝向。

Epic 官方文档也提供了攻击目标的 Motion Warping 示例。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/motion-warping-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

## 2. 攻击目标位置如何计算？

假设：

- 玩家位置为 \(A\)。
- 敌人位置为 \(B\)。
- 希望玩家与敌人保持 100 cm 距离。

计算攻击方向：

$$
Dir=\frac{B-A}{|B-A|}
$$

计算期望落点：

$$
\boxed{Target=B-Dir\times100}
$$

例如：

- 玩家位置 X = 0。
- 敌人位置 X = 350。
- 期望间距为 100 cm。

最终目标位置为：

$$
350-100=250cm
$$

原始攻击动画移动 200 cm，现在期望移动 250 cm。

等效位移缩放比例为：

$$
Scale=\frac{250}{200}=1.25
$$

实际的 Skew Warp 还会根据剩余根运动、目标方向和旋转等信息调整运动轨迹。

## 3. 为什么必须设置 Warp Window？

假设一个挥刀动画长度为 1 秒。

| 时间 | 动作阶段 | 是否适合调整位移 |
|---|---|---|
| 0～0.2s | 蓄力、压低重心 | 通常不适合 |
| 0.2～0.4s | 后脚蹬地 | 适合 |
| 0.4～0.6s | 身体前冲、挥刀 | 适合，结合命中时机控制 |
| 0.6～0.8s | 前脚落地 | 应逐渐结束 |
| 0.8～1.0s | 收招 | 通常不适合 |

如果整个动画从头到尾都进行位移修正，就可能出现角色明明已经双脚站稳，却继续向敌人滑行的情况。

因此一般只在适合移动的阶段进行 Motion Warping。

```mermaid
flowchart LR
    A["蓄力<br/>0～0.2s"] --> B["蹬地<br/>0.2～0.4s"]
    B --> C["突进挥刀<br/>0.4～0.6s"]
    C --> D["落地<br/>0.6～0.8s"]
    D --> E["收招<br/>0.8～1.0s"]
    B -.-> F["Motion Warping<br/>位移修正窗口"]
    C -.-> F
```

## 4. UE5 中实现 Motion Warping

### 第一步：启用插件

启用 `Motion Warping` 插件。

### 第二步：添加组件

```cpp
#include "MotionWarpingComponent.h"
```

```cpp
UPROPERTY(VisibleAnywhere)
TObjectPtr<UMotionWarpingComponent> MotionWarpingComponent;
```

```cpp
AMyCharacter::AMyCharacter()
{
    MotionWarpingComponent =
        CreateDefaultSubobject<UMotionWarpingComponent>(
            TEXT("MotionWarpingComponent")
        );
}
```

在 `Build.cs` 中添加模块依赖。

```cpp
PrivateDependencyModuleNames.Add("MotionWarping");
```

### 第三步：配置 Montage

在攻击 Montage 的通知轨道中添加：

`Anim Notify State → Motion Warping`

常见配置如下。

| 参数 | 示例 | 含义 |
|---|---|---|
| Root Motion Modifier | Skew Warp | 动态调整运动轨迹 |
| Warp Target Name | AttackTarget | 目标名称 |
| Warp Translation | True | 调整位移 |
| Ignore Z Axis | True | 地面攻击忽略垂直修正 |
| Warp Rotation | True | 调整朝向 |
| Rotation Type | Facing | 朝向目标方向 |

### 第四步：设置攻击目标

```cpp
void AMyCharacter::SetupAttackWarpTarget(AActor* Enemy)
{
    if (!IsValid(Enemy) || !MotionWarpingComponent)
    {
        return;
    }

    // 获取角色和敌人位置
    const FVector MyLocation = GetActorLocation();
    const FVector EnemyLocation = Enemy->GetActorLocation();

    // 获取水平攻击方向
    const FVector ToEnemy = EnemyLocation - MyLocation;

    if (ToEnemy.IsNearlyZero() || ToEnemy.Size2D() < 1.0f)
    {
        return;
    }

    const FVector Direction = ToEnemy.GetSafeNormal2D();

    // 希望攻击结束后保持的中心距离
    const float DesiredDistance = 100.0f;

    // 限制最大追击距离
    const float MaxWarpDistance = 300.0f;

    // 避免目标过近导致角色反向移动
    const float MoveDistance = FMath::Clamp(
        ToEnemy.Size2D() - DesiredDistance,
        0.0f,
        MaxWarpDistance
    );

    // 计算目标位置
    const FVector TargetLocation =
        MyLocation + Direction * MoveDistance;

    // 计算目标朝向
    const FRotator TargetRotation = Direction.Rotation();

    // 构造目标变换
    const FTransform TargetTransform(
        TargetRotation,
        TargetLocation
    );

    // 名称必须与 Montage 中的 Warp Target Name 一致
    MotionWarpingComponent->AddOrUpdateWarpTargetFromTransform(
        TEXT("AttackTarget"),
        TargetTransform
    );
}
```

然后播放攻击 Montage。

```cpp
SetupAttackWarpTarget(Enemy);

PlayAnimMontage(AttackMontage);
```

正式项目中还应根据双方胶囊体半径、攻击武器长度、地形以及技能配置确定目标间距。

## 5. Motion Warping 为什么也可能导致滑步？

假设原始动画只前进 100 cm，程序强行调整为 500 cm。

角色的身体移动了原来的五倍，但美术制作的腿部动作仍然只有原来的幅度。

自然会出现非常明显的滑行。

我的建议是为每个技能配置合理的伸缩范围。

| 原始动画距离 | 允许最小距离 | 允许最大距离 |
|---:|---:|---:|
| 100 cm | 70 cm | 130 cm |
| 200 cm | 140 cm | 260 cm |
| 300 cm | 210 cm | 390 cm |

这里只是示例参数，实际范围需要结合动画质量测试。

如果敌人距离过远，可以采取以下策略。

- 切换到长距离突进攻击。
- 先播放追击动作，再播放挥刀动作。
- 限制最大吸附距离，允许攻击落空。
- 使用专门的远距离攻击动画。

动作游戏中，过强的攻击吸附还会影响玩家对攻击距离的判断。

---

# 十、解决方案六：Distance Matching（距离匹配）

这是解决角色起步、急停、转向时滑步的重要技术。

## 1. 为什么角色停止时容易滑步？

假设角色正在以 `600 cm/s` 奔跑。

玩家松开移动按键。

角色通常会经历以下过程：

```mermaid
flowchart TD
    A["松开移动按键"] --> B["CMC 开始执行减速"]
    B --> C["速度从 600 降低到 0"]
    A --> D["动画状态机进入 Stop 状态"]
    D --> E["播放急停动画"]
    C --> F{"实际停止距离与动画匹配？"}
    E --> F
    F -->|"匹配"| G["自然停止"]
    F -->|"不匹配"| H["滑步或原地踏步"]
```

例如：

- 动画原始停止距离为 150 cm。
- 角色实际停止距离为 80 cm。

如果按照正常时间播放停止动画，角色可能已经停下来了，但动画中的腿还在继续向后移动。

反过来，如果角色实际需要 200 cm 才能停下来，动画已经站稳，角色却仍然会向前滑动。

## 2. Distance Matching 的原理

传统动画主要由时间驱动。

$$
Pose=Animation(Time)
$$

距离匹配通过运动距离确定应该播放到动画的哪个位置。

$$
\boxed{Pose=Animation(Curve^{-1}(Distance))}
$$

假设急停动画提供一条剩余停止距离曲线。

| 动画时间 | 剩余停止距离 |
|---:|---:|
| 0.0s | 150 cm |
| 0.1s | 100 cm |
| 0.2s | 60 cm |
| 0.3s | 30 cm |
| 0.4s | 10 cm |
| 0.5s | 0 cm |

这里使用正数表示剩余距离，实际 UE 资源和节点需要遵循相应曲线的符号约定。

当程序预测角色还有 60 cm 才能停止，就从曲线中查询对应姿势，即动画的 0.2 秒位置。

当剩余距离为 10 cm 时，使用动画 0.4 秒位置的姿势。

这样最终停止动作就能够与角色实际停止过程相匹配。

## 3. 如何预测角色停止距离？

最简单的情况是匀减速运动。

根据运动学公式：

$$
v^2=v_0^2+2as
$$

最终速度为 0，则：

$$
\boxed{s=\frac{v_0^2}{2a}}
$$

假设：

- 当前速度为 `600 cm/s`。
- 减速度大小为 `1200 cm/s²`。

那么：

$$
s=\frac{600^2}{2\times1200}=150cm
$$

但是 UE5 CMC 中的停止过程还会受到摩擦力影响。

常见参数如下。

| 参数 | 含义 |
|---|---|
| Velocity | 当前速度 |
| GroundFriction | 地面摩擦力 |
| BrakingFriction | 刹车摩擦力 |
| BrakingFrictionFactor | 刹车摩擦倍率 |
| BrakingDecelerationWalking | 行走刹车减速度 |
| bUseSeparateBrakingFriction | 是否使用独立刹车摩擦力 |

UE 提供了 `PredictGroundMovementStopLocation` 来预测停止位置，其计算逻辑与 CMC 的移动参数相关。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/AnimationCharacterMovement/PredictGroundMovementStopLocatio-?lang=en-US\&utm_source=chatgpt.com)

```cpp
const FVector StopLocation =
    UAnimCharacterMovementLibrary::
    PredictGroundMovementStopLocation(
        Movement->Velocity,
        Movement->bUseSeparateBrakingFriction,
        Movement->BrakingFriction,
        Movement->GroundFriction,
        Movement->BrakingFrictionFactor,
        Movement->BrakingDecelerationWalking
    );

// 获取预测的停止距离
const float DistanceToStop = StopLocation.Size2D();
```

## 4. 动画蓝图实现

启用 `Animation Locomotion Library` 插件。

常见节点如下。

| 节点 | 作用 |
|---|---|
| Predict Ground Movement Stop Location | 预测停止位置 |
| Predict Ground Movement Pivot Location | 预测反向转折位置 |
| Distance Match to Target | 根据剩余距离查找动画时间 |
| Advance Time by Distance Matching | 根据实际移动距离推进动画 |
| Sequence Evaluator | 根据指定时间采样动画 |

`Distance Match to Target` 可以直接调整 Sequence Evaluator 的采样时间，使动画距离曲线与输入的目标剩余距离对应。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimationLocomotionLibraryRuntim-/UAnimDistanceMatchingLibrary/DistanceMatchToT-?application_version=5.8\&utm_source=chatgpt.com)

实际应用：

- 起步动画常根据已经移动的距离推进。
- 急停动画常根据剩余停止距离采样。
- 反向移动常根据预计转折位置进行匹配。
- 落地动画可以根据距离地面的高度进行适配。

---

# 十一、解决方案七：Foot Lock（脚部锁定）与 Foot IK

这是进一步消除脚部残余滑动的重要技术。

## 1. Foot IK 和 Foot Lock 的区别

这两个概念经常被混淆。

| 对比项 | Foot IK（足部逆向运动学） | Foot Lock（脚部锁定） |
|---|---|---|
| 核心目标 | 调整腿部姿势，使脚到达指定位置 | 保持支撑脚相对于地面的位置 |
| 主要解决 | 悬空、穿地、坡面适配 | 水平滑步、转身滑动 |
| 是否需要记录落脚点 | 不一定 | 通常需要 |
| 是否需要地面检测 | 地形适配时通常需要 | 根据实现决定 |
| 是否可以结合 | 可以 | 可以 |

IK 本身是一种求解技术。

Foot Lock 则定义了脚部应该保持的位置约束，最终可以通过 IK 求解实现。

## 2. Foot Lock 实现原理

当角色左脚落地时，记录左脚的世界坐标。

之后，只要左脚仍处于支撑阶段，就尽量保持该位置不变。

直到角色抬脚，再释放锁定。

```mermaid
flowchart TD
    A["检测脚部接触状态"] --> B{"是否刚刚落地？"}
    B -->|"是"| C["记录脚部世界坐标"]
    B -->|"否"| D{"是否仍处于支撑阶段？"}
    C --> E["保持锁定位置"]
    D -->|"是"| E
    D -->|"否"| F["逐渐释放锁定"]
    E --> G["转换到当前组件空间"]
    G --> H["IK 求解腿部姿势"]
    F --> I["恢复原始动画"]
```

## 3. 如何判断脚部是否落地？

### 方法一：动画曲线

在动画中制作以下曲线。

```cpp
FootLock_L
FootLock_R
```

例如：

| 动画时间 | 左脚锁定权重 | 右脚锁定权重 |
|---:|---:|---:|
| 0.0s | 1.0 | 0.0 |
| 0.1s | 1.0 | 0.0 |
| 0.2s | 0.8 | 0.2 |
| 0.3s | 0.0 | 1.0 |
| 0.4s | 0.0 | 1.0 |
| 0.5s | 0.2 | 0.8 |

这种方式便于动画师精确控制脚部支撑阶段。

### 方法二：根据脚部速度和高度判断

综合考虑：

- 脚部距离地面的高度。
- 脚部相对于地面的移动速度。
- 当前动作状态。
- 当前是否处于地面移动模式。

```cpp
bool bShouldPlant =
    FootHeight < HeightThreshold &&
    FootSpeed < SpeedThreshold &&
    bIsGrounded;
```

如果动画已经严重滑步，单纯使用实际世界速度作为落地条件可能导致永远无法锁定，因此可以结合源动画预计算速度曲线。

## 4. Foot Lock 的 C++ 原理实现

```cpp
struct FFootLockData
{
    // 当前是否已经锁定
    bool bLocked = false;

    // 脚部落地时的世界坐标
    FVector LockedWorldPosition = FVector::ZeroVector;

    // 当前 IK 锁定权重
    float LockAlpha = 0.0f;
};
```

更新单只脚的锁定状态。

```cpp
FVector UpdateFootLock(
    FFootLockData& FootData,
    const FTransform& MeshTransform,
    const FVector& AnimatedFootCS,
    float LockCurve,
    float DeltaTime)
{
    // 动画脚部组件空间坐标转换为世界坐标
    const FVector FootWorldPosition =
        MeshTransform.TransformPosition(AnimatedFootCS);

    // 进入锁定状态
    if (!FootData.bLocked && LockCurve >= 0.9f)
    {
        FootData.bLocked = true;

        // 只在刚落地时记录一次
        FootData.LockedWorldPosition = FootWorldPosition;
    }

    // 离开锁定状态
    if (FootData.bLocked && LockCurve <= 0.1f)
    {
        FootData.bLocked = false;
    }

    const float TargetAlpha =
        FootData.bLocked
        ? FMath::Clamp(LockCurve, 0.0f, 1.0f)
        : 0.0f;

    // 平滑调整锁定权重
    FootData.LockAlpha = FMath::FInterpTo(
        FootData.LockAlpha,
        TargetAlpha,
        DeltaTime,
        25.0f
    );

    // 锁定点从世界空间转回当前组件空间
    const FVector LockedFootCS =
        MeshTransform.InverseTransformPosition(
            FootData.LockedWorldPosition
        );

    // 混合原始动画位置和锁定位置
    return FMath::Lerp(
        AnimatedFootCS,
        LockedFootCS,
        FootData.LockAlpha
    );
}
```

最后将返回值作为 `Two Bone IK`、`Full Body IK` 或 Control Rig 的脚部目标。

正式实现中应尽量使用当前动画求值阶段的姿势和正确的组件变换，避免读取上一帧 Socket 造成延迟。动画并行计算时还要注意线程安全。

## 5. 为什么要记录世界坐标？

假设：

- 角色位置 X = 100。
- 左脚相对角色 X = 30。
- 左脚世界位置 X = 130。

下一帧角色移动到 X = 110。

为了让左脚世界坐标保持在 130，此时左脚的相对位置应该为：

$$
130-110=20
$$

下一帧角色移动到 X = 120。

左脚的相对位置应该为：

$$
130-120=10
$$

这就是脚部锁定的核心原理。

## 6. 移动平台上如何处理？

如果角色站在一艘移动的船上，船向前移动了 100 cm。

如果仍然锁定脚部世界坐标，角色的脚就会相对于船板向后滑动。

正确做法是记录脚部相对于移动平台的坐标。

```cpp
// 脚部落地时，记录相对于平台的位置
LockedPlatformLocalPosition =
    PlatformTransform.InverseTransformPosition(
        FootWorldPosition
    );
```

每一帧重新计算世界坐标。

```cpp
// 根据平台当前变换恢复脚部世界坐标
LockedWorldPosition =
    PlatformTransform.TransformPosition(
        LockedPlatformLocalPosition
    );
```

这样即使平台发生平移和旋转，脚仍然能够跟随平台。

## 7. 为什么不能一直锁脚？

如果身体持续向前移动，而脚部一直固定在原地，就会导致腿部超出最大可达范围。

因此需要设置：

- 最大锁定距离。
- 最大锁定时间。
- 最大腿部伸展比例。
- 最大允许旋转角度。
- 锁定进入与释放权重。
- 瞬移、翻滚、击飞等状态下的重置逻辑。

UE5 的 `Foot Placement` 节点也提供了多种锁定方式，包括绕脚掌旋转、绕脚踝旋转和锁定旋转等。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimationWarpingRuntime/EFootPlacementLockType?utm_source=chatgpt.com)

---

# 十二、解决方案八：Orientation Warping（方向扭曲）

在锁定敌人的战斗移动中，这个技术非常重要。

## 1. 为什么斜向移动容易滑步？

假设角色始终面朝 Boss。

玩家按下 W+D，角色向右前方 45° 移动。

但当前播放的是正前方奔跑动画。

此时：

- 角色实际移动方向为右前方。
- 动画中腿部运动方向为正前方。

即使移动速度完全匹配，脚部也会出现侧向滑动。

假设移动速度为 400 cm/s，则实际速度向量为：

$$
V_{Character}=(282.8,282.8)
$$

而动画中的支撑脚速度为：

$$
V_{FootLocal}=(-400,0)
$$

最终：

$$
V_{Foot}=(-117.2,282.8)
$$

显然脚部仍然具有很大的水平速度。

## 2. Orientation Warping 的原理

Orientation Warping 可以根据实际移动方向，调整下半身及腿部骨骼方向，同时通过脊柱等骨骼补偿上半身朝向。

Epic 官方说明中，该节点可针对腿部 IK 骨骼进行方向补偿，使动画适配动态变化的移动方向。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/pose-warping-in-unreal-engine?utm_source=chatgpt.com)

例如：

| 身体朝向 | 实际移动方向 | 下半身调整方向 |
|---:|---:|---:|
| 0° | 0° | 0° |
| 0° | 30° | 向右调整 30° |
| 0° | 45° | 向右调整 45° |
| 0° | -30° | 向左调整 30° |

计算移动方向与角色朝向之间的夹角：

```cpp
// 世界空间速度
FVector Velocity = Character->GetVelocity();

// 转换到角色局部空间
FVector LocalVelocity =
    Character->GetActorTransform()
    .InverseTransformVectorNoScale(Velocity);

// 计算移动方向相对于角色前方的角度
float DirectionAngle =
    FMath::RadiansToDegrees(
        FMath::Atan2(
            LocalVelocity.Y,
            LocalVelocity.X
        )
    );
```

对于接近 90° 或 180° 的移动，通常应切换到侧移、后退等专用动画，再对剩余角度进行小范围修正，避免腿部过度扭曲。

---

# 十三、原地转身为什么会滑步？

这是第三人称动作游戏中另一个非常常见的问题。

## 1. 问题产生原因

假设角色处于 Idle 待机状态。

玩家旋转鼠标，角色直接跟随控制器旋转。

```cpp
SetActorRotation(TargetRotation);
```

如果角色模型跟随胶囊体一起旋转，而双脚没有播放对应的转身动作，那么双脚就会绕着胶囊体中心画圆。

假设某只脚距离角色中心 30 cm，角色原地旋转 90°。

脚部沿圆周移动的距离为：

$$
S=r\theta
$$

$$
S=30\times\frac{\pi}{2}
$$

$$
\boxed{S\approx47.1cm}
$$

即使角色的线速度为 0，脚部仍然会滑动将近半米。

## 2. 解决方案：Turn In Place（原地转身）

常见实现方式是结合：

- Root Yaw Offset（根骨骼偏航偏移）
- Rotate Root Bone（旋转根骨骼）
- Turn In Place Animation（原地转身动画）
- Foot Lock（脚步锁定）

### 实现过程

```mermaid
flowchart TD
    A["玩家旋转镜头"] --> B["胶囊体朝向发生变化"]
    B --> C["累计 Root Yaw Offset"]
    C --> D["模型反向补偿旋转"]
    D --> E{"偏转角度超过阈值？"}
    E -->|"否"| F["保持脚部朝向"]
    E -->|"是"| G["播放原地转身动画"]
    G --> H["根据动画逐渐消耗偏转角"]
    H --> I["模型与胶囊体重新对齐"]
```

例如：

| 时间 | 胶囊体朝向 | Root Yaw Offset | 模型最终朝向 |
|---|---:|---:|---:|
| 初始 | 0° | 0° | 0° |
| 旋转后 | 30° | -30° | 0° |
| 继续旋转 | 60° | -60° | 0° |
| 开始转身 | 90° | -90° | 0° |
| 转身中 | 90° | -45° | 45° |
| 转身完成 | 90° | 0° | 90° |

Epic 官方 Lyra 示例就使用了 Root Yaw Offset 和 Rotate Root Bone 等技术来减少原地旋转时的滑步。[Epic Developer Community](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/animation-in-lyra-sample-game-in-unreal-engine?utm_source=chatgpt.com)

---

# 十四、动画混合导致的滑步问题

即使每个动画单独播放时都没有滑步，动画之间混合也可能产生滑步。

## 1. 步态相位不一致

假设有两套动画。

| 播放进度 | Walk | Run |
|---|---|---|
| 0% | 左脚落地 | 右脚落地 |
| 25% | 左脚支撑 | 右脚支撑 |
| 50% | 右脚落地 | 左脚落地 |
| 75% | 右脚支撑 | 左脚支撑 |

如果两个动画直接进行 50% 的权重混合，就可能出现一只脚准备落地，另一套动画却正在抬起同一只脚的情况。

最终表现为：

- 双脚交叉。
- 脚底漂移。
- 步伐不自然。
- 双脚同时悬空或者同时拖地。

## 2. 解决方案：Sync Group 与 Sync Marker

### Sync Group（同步组）

把需要同步播放的动画设置到同一个动画同步组。

例如：

```text
Locomotion
```

### Sync Marker（同步标记）

在各个动画中标记相同的步态事件。

例如：

- `LeftFootDown`，左脚落地。
- `RightFootDown`，右脚落地。

| 动画 | 左脚落地 | 右脚落地 |
|---|---:|---:|
| Walk | 0.0s | 0.5s |
| Run | 0.1s | 0.4s |
| Sprint | 0.05s | 0.3s |

同步系统根据标记之间的相对进度匹配动画，使参与混合的动画尽量处于相同的步态阶段。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/animation-sync-groups-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

需要注意，Sync Marker 主要解决相位问题，步幅和移动速度仍然需要单独匹配。

---

# 十五、动画重定向导致的滑步

这和你之前学习的动画重定向也有直接关系。

假设两个角色使用同一套奔跑动画。

| 参数 | 角色 A | 角色 B |
|---|---:|---:|
| 身高 | 180 cm | 150 cm |
| 腿长 | 90 cm | 75 cm |
| 游戏移动速度 | 500 cm/s | 500 cm/s |
| 动画播放倍率 | 1.0 | 1.0 |

如果直接复制关节旋转数据，由于角色 B 的腿更短，同样的关节旋转角度会产生不同的脚部位移。

假设腿部近似为一根长度为 \(L\) 的杆。

脚部摆动距离近似为：

$$
D=2L\sin\theta
$$

腿越短，相同摆动角度所产生的步幅越小。

因此会出现重定向后的动画滑步。

### 常见解决方式

1. 在 IK Retargeter 中正确设置 Retarget Root（重定向根骨骼）。
2. 正确配置腿部骨骼链。
3. 调整目标角色的 Retarget Pose（重定向姿势）。
4. 使用 Speed Planting（基于速度的脚部固定）。
5. 重新计算目标角色动画的设计速度。
6. 运行时结合 Stride Warping 和 Foot Lock。

UE5 的 IK Retargeter 提供了 Speed Planting 机制，可利用脚部速度曲线识别需要保持稳定的接触阶段。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/fix-foot-sliding-with-ik-retargeter-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 十六、多人游戏中的滑步问题

这个问题和你之前学习的客户端预测、服务器纠正、网络平滑密切相关。

## 1. 为什么单机正常，联机后却出现滑步？

在多人游戏中，角色可能同时存在以下几种位置。

| 位置 | 作用 |
|---|---|
| Server Location | 服务器权威位置 |
| Predicted Location | 本地客户端预测位置 |
| Capsule Location | 当前客户端逻辑碰撞位置 |
| Mesh Location | 当前视觉模型位置 |
| Foot Location | 最终脚部骨骼世界位置 |

由于网络平滑，Mesh 的运动速度可能暂时与胶囊体的逻辑速度不一致。

例如：

- CMC 当前逻辑速度为 500 cm/s。
- 网络平滑额外让模型向前移动 100 cm/s。
- 模型实际视觉速度为 600 cm/s。
- 动画仍然根据 500 cm/s 播放。

最终就会出现脚底向前滑动。

```mermaid
flowchart TD
    A["服务器权威位置"] --> B["客户端接收位置更新"]
    B --> C["纠正胶囊体位置"]
    C --> D["网络平滑 Mesh 偏移"]
    D --> E["模型实际视觉位移"]
    F["CMC Velocity"] --> G["动画播放速度"]
    E --> H{"视觉速度与动画匹配？"}
    G --> H
    H -->|"不匹配"| I["出现滑步"]
    H -->|"匹配"| J["正常移动"]
```

## 2. 如何优化？

### 方法一：计算视觉移动速度

可以根据模型的实际世界位移计算视觉速度。

```cpp
const FVector CurrentLocation =
    Mesh->GetComponentLocation();

const FVector VisualVelocity =
    (CurrentLocation - PreviousLocation)
    / DeltaTime;

PreviousLocation = CurrentLocation;

const float VisualSpeed = VisualVelocity.Size2D();
```

但这个值不能无条件拿来驱动动画。

因为位置纠正、瞬移、移动平台和网络抖动都可能造成异常速度。

通常需要：

- 过滤瞬移。
- 排除平台运动。
- 对异常速度进行限制。
- 使用适度的时间平滑。
- 将视觉速度作为有限的动画补偿量。

### 方法二：保证技能位移具有正确的网络预测

不要在客户端随意使用每帧设置位置的方式实现联机冲刺。

```cpp
// 联机预测移动中直接这样修改位置
// 容易与 CMC 的移动预测和服务器校验发生冲突
SetActorLocation(NewLocation);
```

更加适合的实现方式包括：

- Root Motion Montage。
- Root Motion Source。
- 支持预测的自定义 MovementMode。
- GAS 中的 Apply Root Motion 系列 AbilityTask。

UE 的 CMC 会在 `FSavedMove_Character` 等预测数据中处理部分根运动相关信息，但各端仍然需要正确触发对应技能和 Montage。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine?utm_source=chatgpt.com)

### 方法三：保证 Motion Warping 的目标一致

假设客户端与服务器看到的敌人位置不同。

| 参数 | 客户端 | 服务器 |
|---|---:|---:|
| 敌人位置 | 500 cm | 450 cm |
| 攻击期望间距 | 100 cm | 100 cm |
| 计算出来的落点 | 400 cm | 350 cm |

两端最终可能产生 50 cm 的预测误差。

因此需要考虑：

- 攻击目标的网络标识。
- 技能激活时刻。
- 目标位置的计算方式。
- Warp Target 的更新策略。
- 服务器对攻击距离、方向和障碍物的校验。
- 目标死亡或消失时的回退策略。
- 客户端预测失败后的纠正。

对于短时间的攻击动作，可以在特定时刻确定目标位置，在进入关键攻击阶段后冻结目标，避免角色在攻击过程中持续追踪敌人而产生拖拽感。

---

# 十七、Root Motion Source 与 Root Motion 的区别

这是 UE5 战斗客户端岗位的高频知识点。

## 1. Root Motion Source 是什么？

Root Motion Source，简称 RMS，中文通常称为根运动源。

它允许程序向 CharacterMovementComponent 提交一段具有持续时间、方向、目标位置和优先级的运动。

常见类型包括：

| 类型 | 作用 |
|---|---|
| `FRootMotionSource_ConstantForce` | 持续施加指定方向的运动 |
| `FRootMotionSource_MoveToForce` | 移动到指定目标 |
| `FRootMotionSource_MoveToDynamicForce` | 移动到动态目标 |
| `FRootMotionSource_JumpForce` | 模拟跳跃轨迹 |
| `FRootMotionSource_RadialForce` | 径向推力或拉力 |

例如角色向前突进 300 cm，持续 0.3 秒。

```cpp
#include "GameFramework/RootMotionSource.h"
```

```cpp
TSharedPtr<FRootMotionSource_MoveToForce> Source =
    MakeShared<FRootMotionSource_MoveToForce>();

// 设置运动源名称
Source->InstanceName = TEXT("SkillDash");

// 设置优先级
Source->Priority = 500;

// 使用覆盖模式
Source->AccumulateMode =
    ERootMotionAccumulateMode::Override;

// 起始位置
Source->StartLocation = GetActorLocation();

// 目标位置
Source->TargetLocation =
    GetActorLocation() + GetActorForwardVector() * 300.0f;

// 持续时间
Source->Duration = 0.3f;

// 应用到角色移动组件
const uint16 SourceID =
    GetCharacterMovement()->ApplyRootMotionSource(Source);
```

需要提前终止时：

```cpp
GetCharacterMovement()->RemoveRootMotionSourceByID(SourceID);
```

正式项目还需要管理结束速度、技能取消、网络预测与各端运动源的一致性。

## 2. 三种位移方式的区别

| 对比项 | Root Motion | Root Motion Source | Motion Warping |
|---|---|---|---|
| 数据来源 | 动画根骨骼 | 程序计算 | 修改已有根运动 |
| 动作协调性 | 通常较高 | 取决于动画匹配 | 合理范围内较高 |
| 动态目标 | 原始轨迹固定 | 支持 | 支持 |
| 距离调整 | 有一定限制 | 灵活 | 灵活，但需要控制幅度 |
| 网络预测 | CMC 提供相关支持 | CMC 提供相关支持 | 依赖根运动及目标一致性 |
| 典型应用 | 挥刀、翻滚 | 冲刺、击退、拉拽 | 攻击吸附、处决、翻越 |

注意，RMS 同样需要匹配动画。如果程序驱动角色前进 500 cm，动画只表现出 200 cm 的动作，仍然可能滑步。

---

# 十八、商业动作游戏如何设计整套动作位移系统？

下面以类似《鸣潮》的高速第三人称动作游戏为背景，给出一套 UE5 可落地的架构设计，不代表该游戏实际采用的内部实现。

## 1. 按动作类型选择位移方案

| 动作 | 推荐位移方案 | 滑步优化 |
|---|---|---|
| 普通行走 | CMC + In-Place | Blend Space、Play Rate |
| 普通奔跑 | CMC + In-Place | Stride Warping |
| 高速冲刺 | CMC + 专用冲刺动画 | Play Rate、Stride Warping |
| 起步 | CMC | Distance Matching |
| 急停 | CMC | Distance Matching、Foot Lock |
| 180°反向移动 | CMC + Pivot 动画 | 距离匹配、方向适配 |
| 锁定敌人移动 | CMC + 八方向动画 | Orientation Warping |
| 原地转身 | 逻辑旋转 + 转身动画 | Root Yaw Offset |
| 普通攻击 | Root Motion Montage | Motion Warping |
| 重攻击 | Root Motion Montage | 位移窗口控制 |
| 闪避翻滚 | Root Motion 或 RMS | 匹配实际位移曲线 |
| 高速突进 | RMS 或自定义 CMC | 专用突进动画 |
| 击退 | RMS 或 CMC | 击退动作匹配 |
| 击飞 | CMC、RMS 或自定义移动 | 空中动作适配 |
| 处决 | Root Motion + Motion Warping | 双人对位 |
| 翻越障碍 | Root Motion + Motion Warping | 障碍物目标匹配 |
| 上下楼梯 | CMC + Foot IK | 地面检测、骨盆补偿 |

## 2. 整体系统架构

```mermaid
flowchart TD
    A["玩家输入 / AI 决策"] --> B["角色状态与 GAS 技能系统"]
    B --> C{"当前动作类型"}

    C --> D["基础移动"]
    C --> E["动画驱动技能"]
    C --> F["程序驱动技能"]

    D --> G["CMC 常规移动"]
    E --> H["Root Motion Montage"]
    H --> I["Motion Warping"]
    F --> J["Root Motion Source<br/>自定义移动"]

    G --> K["CMC 移动与碰撞处理"]
    I --> K
    J --> K

    K --> L["角色实际位置和速度"]
    L --> M["动画状态机与混合空间"]
    M --> N["步幅 / 方向 / 距离匹配"]
    N --> O["Foot Lock 与 Foot IK"]
    O --> P["最终骨骼姿势"]

    K --> Q["网络预测与服务器校验"]
    Q --> L
```

这是模块职责关系示意。实际动画更新、根运动提取和最终姿势求值会在不同阶段进行。

## 3. 技能位移数据驱动设计

实际项目中，可以将位移方式设计成数据配置。

```cpp
UENUM(BlueprintType)
enum class ESkillMovementType : uint8
{
    None,               // 无位移
    RootMotion,         // 动画根运动
    MotionWarping,      // 根运动目标适配
    RootMotionSource,   // 程序根运动源
    CurveMovement,      // 曲线驱动位移
    CustomMovement      // 自定义移动模式
};
```

```cpp
USTRUCT(BlueprintType)
struct FSkillMovementConfig
{
    GENERATED_BODY()

    // 位移方式
    UPROPERTY(EditAnywhere)
    ESkillMovementType MovementType =
        ESkillMovementType::None;

    // 最大移动距离
    UPROPERTY(EditAnywhere)
    float MaxDistance = 300.0f;

    // 位移持续时间
    UPROPERTY(EditAnywhere)
    float Duration = 0.3f;

    // 位移开始时间
    UPROPERTY(EditAnywhere)
    float StartTime = 0.0f;

    // 攻击结束时与目标保持的距离
    UPROPERTY(EditAnywhere)
    float TargetDistance = 100.0f;

    // 位移曲线，使用软引用避免配置加载全部资源
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UCurveFloat> DistanceCurve;

    // 是否允许追踪目标
    UPROPERTY(EditAnywhere)
    bool bFollowTarget = false;

    // 是否允许转向
    UPROPERTY(EditAnywhere)
    bool bAllowRotation = true;

    // 是否启用脚部锁定
    UPROPERTY(EditAnywhere)
    bool bEnableFootLock = true;
};
```

这样不同技能可以复用同一套移动系统，由配置决定具体行为。

## 4. 非常重要的设计原则：统一管理位移控制权

假设角色释放冲刺攻击时，同时存在：

- 玩家输入移动。
- Root Motion。
- RMS 突进。
- 技能位移曲线。
- 敌人的击退效果。

如果多个系统都独立修改角色位置，就很容易出现重复位移、速度异常、动画滑步以及网络纠正问题。

建议在技能系统中明确：

- 当前由哪个系统主导位移。
- 哪些位移允许叠加。
- 哪些位移具有覆盖优先级。
- 技能取消后如何清理运动源。
- 受击时是否打断当前位移。
- 技能结束后是否保留惯性速度。

例如冲刺技能使用 RMS 驱动整段移动时，配套动画通常应去掉重复的整体平移，或者显式协调动画根运动与程序运动的关系。

---

# 十九、项目中出现滑步如何排查？

实际开发中，建议按照以下顺序定位。

## 1. 根据现象判断原因

| 问题表现 | 优先检查 | 推荐解决方案 |
|---|---|---|
| 匀速奔跑持续向前滑 | 实际速度大于动画速度 | Play Rate、Stride Warping |
| 匀速奔跑持续向后滑 | 动画速度大于实际速度 | 降低倍率、缩小步幅 |
| 只有起步滑 | 加速过程与动画不匹配 | Distance Matching |
| 只有停止时滑 | 刹车距离不匹配 | Distance Matching |
| 左右移动时滑 | 动画方向不匹配 | Orientation Warping |
| 走跑切换时滑 | 步态相位不一致 | Sync Marker |
| 攻击时滑 | 位移时间曲线不匹配 | Root Motion、位移曲线 |
| 攻击靠近敌人时滑 | Warp 距离过大 | 限制扭曲范围 |
| 攻击结束回弹 | 根运动未正确提取 | 检查 Root Motion Mode |
| 转身时滑 | 胶囊体旋转带动双脚 | Turn In Place |
| 斜坡与台阶上滑 | 地形适配不正确 | Foot IK、Foot Placement |
| 换角色模型后滑 | 骨骼比例变化 | IK Retargeter |
| 低帧率时滑 | 动画更新、位移采样不足 | 检查 DeltaTime、曲线采样 |
| 只有联机时滑 | 网络平滑、位置纠正 | 检查预测与 Mesh 偏移 |
| 撞墙时原地滑 | 实际位移受到阻挡 | 停止位移或切换动作 |

## 2. 绘制脚部世界轨迹

可以使用 Debug Draw 检查脚部每帧的世界位置。

```cpp
#include "DrawDebugHelpers.h"
```

```cpp
void AMyCharacter::DebugFootSliding()
{
    USkeletalMeshComponent* MeshComp = GetMesh();

    if (!MeshComp)
    {
        return;
    }

    // 获取左脚骨骼世界坐标
    const FVector LeftFootLocation =
        MeshComp->GetSocketLocation(TEXT("foot_l"));

    // 获取右脚骨骼世界坐标
    const FVector RightFootLocation =
        MeshComp->GetSocketLocation(TEXT("foot_r"));

    // 绘制左脚位置
    DrawDebugSphere(
        GetWorld(),
        LeftFootLocation,
        3.0f,
        12,
        FColor::Green,
        false,
        0.5f
    );

    // 绘制右脚位置
    DrawDebugSphere(
        GetWorld(),
        RightFootLocation,
        3.0f,
        12,
        FColor::Red,
        false,
        0.5f
    );
}
```

如果脚部已经落地，但是调试球在地面上形成了一条明显的长线，就说明该阶段存在位置漂移。

建议在骨骼姿势已经更新后进行采样，并优先使用脚底接触点 Socket，避免脚踝自然旋转干扰分析。

## 3. 对滑步进行量化

可以记录支撑脚在接触阶段的累计切向移动距离。

$$
D_{Slide}=\sum_{i=1}^{n}
\left\|\Delta P_{Foot,i}^{Tangent}\right\|
$$

```cpp
// 当前脚部世界坐标
const FVector CurrentFootPosition =
    Mesh->GetSocketLocation(TEXT("foot_l"));

// 只统计连续处于支撑状态的帧
if (bFootPlanted && bPreviouslyPlanted)
{
    const FVector FootDelta =
        CurrentFootPosition - PreviousFootPosition;

    // 去除垂直于地面的位移
    const FVector TangentDelta =
        FVector::VectorPlaneProject(
            FootDelta,
            GroundNormal
        );

    // 累加脚底的切向滑动距离
    TotalSlidingDistance += TangentDelta.Size();
}

// 更新上一帧数据
PreviousFootPosition = CurrentFootPosition;
bPreviouslyPlanted = bFootPlanted;
```

对于移动平台，应在平台局部空间中计算，或者扣除平台接触点的运动。

比起只比较落地和抬脚时的两个位置，累计距离能够检测出中途先向前滑、随后又向后滑回来的情况。

## 4. 常用调试工具

| 工具或命令 | 作用 |
|---|---|
| `ShowDebug Animation` | 查看角色动画状态、权重等信息 |
| `ShowDebug Character` | 查看角色移动状态 |
| `Show Collision` | 检查碰撞体和模型位置 |
| `slomo 0.1` | 使用慢动作观察滑步 |
| `p.NetShowCorrections 1` | 查看网络位置纠正 |
| Animation Insights | 分析动画更新与求值 |
| Rewind Debugger | 回放角色运动和动画状态 |
| Pose Watch | 观察动画图不同阶段的姿势 |

部分调试命令的可用性受到引擎版本、构建配置和运行环境影响。

---

# 二十、高频面试题及参考答案

## 1. 什么是滑步？为什么会发生滑步？★★★★★

滑步是指角色脚部在应该保持地面接触的阶段，相对于地面产生非预期位移。

主要原因包括：

- 实际移动速度与动画设计速度不匹配。
- 动画运动方向与角色移动方向不匹配。
- 动画混合时步态相位不一致。
- 角色旋转造成脚部位置变化。
- 根运动受到碰撞限制。
- 网络平滑和位置纠正。
- 动画重定向导致骨骼比例变化。

从数学角度看，需要使支撑脚相对于接触面的切向速度尽量接近零。

---

## 2. 如何解决角色移动速度变化造成的滑步？★★★★★

首先测量动画的原始设计速度，根据实际移动速度计算速度比例。

小范围变化可以通过 Play Rate 调整步频，通过 Stride Warping 调整步幅。

速度变化较大时，应切换到对应的行走、奔跑、冲刺动画。

最后使用 Foot Lock 和 IK 消除剩余的脚部漂移。

---

## 3. Root Motion 和 In-Place 有什么区别？★★★★★

| 对比项 | In-Place | Root Motion |
|---|---|---|
| 位移来源 | 游戏逻辑 | 动画根骨骼 |
| 操作响应 | 容易精细控制 | 受动画轨迹影响 |
| 动画协调性 | 依赖运动匹配 | 通常较高 |
| 动态速度调整 | 灵活 | 需要调整根运动或播放倍率 |
| 常见应用 | 基础移动 | 攻击、翻滚、处决 |
| 网络同步 | 常规 CMC 预测 | 根运动专用同步与纠正 |

商业动作游戏通常采用混合方案。

---

## 4. 为什么开启 Root Motion 后仍然可能滑步？★★★★★

Root Motion 只能提供动画期望的运动轨迹。

角色最终实际运动还受到碰撞、地形、移动模式、网络纠正和动画混合的影响。

例如动画期望前进 200 cm，但角色受到墙壁阻挡，只能前进 100 cm，那么剩余动画就可能出现脚部滑动。

需要根据实际阻挡情况调整动画状态、运动窗口或终止技能位移。

---

## 5. Motion Warping 和 Stride Warping 有什么区别？★★★★★

| 对比项 | Motion Warping | Stride Warping |
|---|---|---|
| 修改对象 | 根运动轨迹 | 足部骨骼姿势 |
| 核心目标 | 到达指定位置和朝向 | 步幅与移动速度匹配 |
| 是否改变角色整体位移 | 会影响请求的整体位移 | 通常不会 |
| 是否依赖脚部 IK | 通常不依赖 | 通常依赖 |
| 主要场景 | 攻击吸附、处决、翻越 | 行走、奔跑、变速 |

两个技术可以配合使用。

---

## 6. 如何实现角色急停时不滑步？★★★★★

使用 Distance Matching。

先根据 CMC 当前速度、刹车减速度和摩擦力预测角色停止距离。

然后使用预先制作的动画距离曲线，从剩余停止距离反查对应动画播放时间。

使动画的身体减速、脚部支撑和角色实际停止过程尽量同步，最后结合 Foot Lock 修正脚部残差。

---

## 7. 如何解决攻击技能距离不固定的问题？★★★★★

对于具有根运动的技能，可以使用 Motion Warping。

根据玩家和敌人的位置、双方碰撞半径以及攻击期望间距计算落点。

在攻击动画的蹬地、前冲阶段设置 Warp Window，动态修改根运动位移和旋转。

同时限制最大吸附距离、最大转向角度和缩放比例，并处理碰撞、目标丢失以及服务器校验。

---

## 8. 为什么不能仅靠 Foot IK 解决所有滑步？★★★★☆

Foot IK 只能在骨骼允许的活动范围内调整腿部姿势。

如果身体位移与动画相差过大，脚部锁定会导致腿部拉伸、膝盖异常、骨盆抖动等问题。

因此应优先解决整体运动、步幅、步频和动画相位问题，再使用 IK 进行局部修正。

---

## 9. 如何解决联机游戏中的滑步？★★★★★

需要区分逻辑胶囊体位置、视觉模型位置和动画骨骼位置。

重点检查：

- 客户端预测是否正确。
- 服务器是否频繁发送位置纠正。
- Mesh 网络平滑是否产生较大额外速度。
- 技能位移参数与 Warp Target 是否一致。
- 动画播放速度是否匹配实际视觉移动。
- 远端角色动画是否因为降频更新而产生明显误差。

技能位移优先接入 CMC 的网络预测体系，而视觉层可以适当通过步幅和播放速度进行补偿。

---

# 二十一、最重要的知识点总结

对于中高级 UE5 动作游戏客户端岗位，建议重点掌握以下技术。

| 技术 | 中文名称 | 核心解决问题 | 面试重要度 |
|---|---|---|---|
| In-Place | 原地动画 | 逻辑控制移动 | ★★★★★ |
| Root Motion | 根运动 | 动画驱动角色位移 | ★★★★★ |
| Play Rate | 动画播放倍率 | 步频不匹配 | ★★★★★ |
| Stride Warping | 步幅扭曲 | 步幅不匹配 | ★★★★★ |
| Motion Warping | 运动扭曲 | 动态目标对位 | ★★★★★ |
| Distance Matching | 距离匹配 | 起步、急停、转折 | ★★★★★ |
| Root Motion Source | 根运动源 | 程序驱动特殊位移 | ★★★★★ |
| Foot IK | 足部逆向运动学 | 地形适配 |
| Foot Lock | 脚部锁定 | 支撑脚漂移 | ★★★★★ |
| Orientation Warping | 方向扭曲 | 侧向、斜向移动滑步 | ★★★★☆ |
| Sync Marker | 动画同步标记 | 步态相位不匹配 | ★★★★☆ |
| Turn In Place | 原地转身 | 旋转滑步 | ★★★★☆ |
| Root Yaw Offset | 根骨骼偏航偏移 | 身体旋转补偿 | ★★★★☆ |
| Network Smoothing | 网络平滑 | 联机视觉位置纠正 | ★★★★★ |

**最后记住一套完整的滑步治理思路。**

1. **整体位移匹配**，使用 CMC、Root Motion、RMS 管理角色运动。
2. **动作轨迹匹配**，使用 Motion Warping、位移曲线适配技能目标。
3. **运动速度匹配**，使用 Play Rate、Stride Warping 调整步频与步幅。
4. **运动时机匹配**，使用 Distance Matching、Sync Marker 对齐动作阶段。
5. **运动方向匹配**，使用 Orientation Warping、Turn In Place 处理方向变化。
6. **脚部接触修正**，使用 Foot Lock、Foot IK 消除剩余误差。
7. **网络一致性处理**，保证预测、纠正、视觉平滑和动画表现协调。

其中最值得深入掌握的是 **Root Motion、Motion Warping、Stride Warping、Distance Matching、Root Motion Source** 这五个技术，它们基本覆盖了动作游戏中角色基础移动和战斗位移的大部分核心问题。
