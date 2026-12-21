# UE5 实时渲染流程详解

以一款类似《鸣潮》的第三人称开放世界动作游戏为背景。

假设玩家正在释放技能，画面中存在以下内容。

- 正在挥剑的角色，包括骨骼动画、头发、衣服和武器。
- 周围的怪物、建筑、地形、树木。
- 太阳光、角色阴影、建筑阴影。
- 技能产生的火焰、刀光、烟雾、粒子特效。
- 水面反射、环境光照、体积雾。
- 泛光、抗锯齿、动态模糊等后处理。
- 血条、技能按钮、伤害数字等 UI。

**UE5 是如何将这些数据最终转换为显示器上的一张画面的？**

下面以 **UE5 PC/主机端的延迟渲染路径（Deferred Rendering）** 为主线，从 CPU 到 GPU，从引擎底层源码到实际渲染过程进行讲解，同时介绍 Nanite、Lumen、虚拟阴影贴图等 UE5 特有技术。

不同 UE5 版本、渲染平台和项目配置会改变部分 Pass 的执行顺序，文中的源码调用链以核心职责为主。

---

# 一、UE5 实时渲染整体流程

首先从宏观上理解整个渲染过程。

```mermaid
flowchart TD
    A["游戏线程 Game Thread"] --> B["更新游戏世界"]
    B --> C["角色移动、动画、相机、特效"]
    C --> D["同步渲染数据"]

    D --> E["渲染线程 Render Thread"]
    E --> F["可见性判断与剔除"]
    F --> G["构建绘制命令"]
    G --> H["构建 RDG 渲染依赖图"]

    H --> I["RHI 线程及并行任务"]
    I --> J["DX12 / Vulkan 等图形 API"]

    J --> K["GPU 执行渲染命令"]
    K --> L["几何处理与深度计算"]
    L --> M["材质与 GBuffer"]
    M --> N["阴影、光照、反射"]
    N --> O["半透明与特效"]
    O --> P["后处理"]
    P --> Q["UI 合成"]
    Q --> R["交换链 Present"]
    R --> S["显示器"]

    style A fill:#28659b,color:#fff
    style E fill:#287c69,color:#fff
    style I fill:#936724,color:#fff
    style K fill:#80469c,color:#fff
    style S fill:#267443,color:#fff
```

整个过程可以划分为四个主要部分。

| 阶段 | 英文 | 主要职责 | 执行位置 |
|---|---|---|---|
| 游戏线程 | Game Thread | 计算游戏逻辑和场景状态 | CPU |
| 渲染线程 | Render Thread | 决定绘制什么、如何绘制 | CPU |
| RHI 线程 | RHI Thread | 将渲染命令转换为底层图形 API 命令 | CPU |
| GPU 渲染 | GPU Rendering | 执行几何、光栅化、光照和后处理计算 | GPU |

需要注意，UE5 还存在大量 Worker Thread（工作线程），负责并行执行动画求值、可见性计算、绘制命令生成、命令列表录制等任务。

---

# 二、UE5 多线程渲染架构 ⭐⭐⭐⭐⭐

这是 UE 游戏客户端面试非常重要的知识点。

## 2.1 为什么需要多个渲染相关线程？

假设一帧的各项工作耗时如下。

| 工作 | 耗时 |
|---|---:|
| 游戏逻辑 | 5 ms |
| 渲染数据处理 | 4 ms |
| RHI 命令处理 | 2 ms |
| GPU 实际渲染 | 10 ms |

如果完全串行执行，一帧耗时为：

\[
T=5+4+2+10=21ms
\]

对应帧率：

\[
FPS=\frac{1000}{21}\approx47.6
\]

为了提高 CPU 和 GPU 的利用率，UE 使用流水线并行处理不同帧的工作。

### 多线程流水线示意图

下表是便于理解的理想化示例。

| 执行单元 | 时间段 1 | 时间段 2 | 时间段 3 | 时间段 4 | 时间段 5 |
|---|---|---|---|---|---|
| Game Thread | 第1帧 | 第2帧 | 第3帧 | 第4帧 | 第5帧 |
| Render Thread | 等待 | 第1帧 | 第2帧 | 第3帧 | 第4帧 |
| RHI Thread | 等待 | 等待 | 第1帧 | 第2帧 | 第3帧 |
| GPU | 等待 | 等待 | 等待 | 第1帧 | 第2帧 |

实际引擎允许同一帧内不同阶段重叠，帧间距离也受线程同步、平台和交换链配置影响，并没有固定相差三帧的要求。

在理想稳定流水线下，帧耗时接近最慢阶段。

\[
T_{Frame}\approx\max(5,4,2,10)=10ms
\]

理论吞吐量约为 100 FPS。

这也解释了为什么 `stat unit` 中的 Game、Draw、GPU 时间不能直接相加。

Epic 的并行渲染架构允许渲染前端与图形 API 后端并行工作，并通过命令列表实现解耦。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/threaded-rendering-in-unreal-engine?utm_source=chatgpt.com)

### 并行渲染的缺点

- 增加线程同步复杂度。
- 增加部分数据的内存占用。
- 可能增加输入到画面显示之间的延迟。
- 需要处理跨线程对象生命周期。
- 某个阶段发生阻塞时，其他阶段可能被迫等待。

对于动作游戏而言，输入延迟尤其重要，因此需要控制 CPU 提前准备的帧数以及 GPU 排队深度。

---

## 2.2 各线程具体负责什么？

| 工作内容 | Game Thread | Render Thread / Worker | RHI Thread | GPU |
|---|:---:|:---:|:---:|:---:|
| 玩家输入 | ✓ | | | |
| Actor Tick | ✓ | | | |
| 游戏逻辑 | ✓ | | | |
| 动画状态更新与求值 | ✓ | ✓ | | |
| 相机计算 | ✓ | | | |
| 可见性判断 | | ✓ | | ✓ |
| 绘制命令生成 | | ✓ | | |
| RDG 构建 | | ✓ | | |
| 图形 API 命令处理 | | ✓ | ✓ | |
| 顶点变换 | | | | ✓ |
| 光栅化 | | | | ✓ |
| 材质计算 | | | | ✓ |
| 光照计算 | | | | ✓ |
| 后处理 | | | | ✓ |

RHI 线程可以根据平台和配置启用或关闭，部分后端工作也可以通过并行任务执行。

---

# 三、Game Thread 游戏线程

游戏线程负责维护整个游戏世界的逻辑状态。

## 3.1 游戏线程每帧做什么？

主要包括以下操作。

```mermaid
flowchart TD
    A["FEngineLoop::Tick"] --> B["UGameEngine::Tick"]
    B --> C["UWorld::Tick"]
    C --> D["Actor 与组件更新"]
    D --> E["角色移动、物理、动画更新"]
    E --> F["更新相机与场景数据"]
    F --> G["UGameViewportClient::Draw"]
    G --> H["构建视图信息"]
    H --> I["BeginRenderingViewFamily"]
    I --> J["提交给渲染线程"]
```

这是简化后的调用关系，实际过程中包含多个 TickGroup、并行任务、视口重绘和帧末组件更新。

### 关键源码入口

| 源码文件 | 核心方法 | 作用 |
|---|---|---|
| `LaunchEngineLoop.cpp` | `FEngineLoop::Tick()` | 引擎主循环 |
| `GameEngine.cpp` | `UGameEngine::Tick()` | 游戏引擎更新 |
| `LevelTick.cpp` | `UWorld::Tick()` | 世界更新 |
| `GameViewportClient.cpp` | `UGameViewportClient::Draw()` | 游戏视口绘制 |
| `LocalPlayer.cpp` | `ULocalPlayer::CalcSceneView()` | 计算玩家视图 |
| `SceneRendering.cpp` | `BeginRenderingViewFamily()` | 向渲染器提交视图族 |

---

## 3.2 游戏线程中的对象如何交给渲染线程？

假设场景中有一个角色。

```cpp
ACharacter
    ├── UCapsuleComponent
    ├── USkeletalMeshComponent
    ├── UCameraComponent
    └── UCharacterMovementComponent
```

游戏线程可以直接操作这些 UObject 对象。

```cpp
// 游戏线程中移动角色
Character->SetActorLocation(NewLocation);

// 更新角色网格的材质
Character->GetMesh()->SetMaterial(0, NewMaterial);
```

但是渲染线程不能随意读取这些正在被游戏线程修改的对象。

例如：

```cpp
// 错误示意：渲染线程直接读取游戏线程对象
ENQUEUE_RENDER_COMMAND(UpdateCharacter)(
    [Character](FRHICommandListImmediate& RHICmdList)
    {
        FVector Location = Character->GetActorLocation();
    }
);
```

可能出现以下问题。

- 游戏线程正在修改角色的位置。
- 角色已经被销毁。
- UObject 正在被垃圾回收。
- 渲染线程读取到不一致的数据。
- 产生数据竞争甚至崩溃。

UE 为此设计了 **Scene Proxy（场景代理）机制**。

---

# 四、Scene Proxy 场景代理机制 ⭐⭐⭐⭐⭐

## 4.1 什么是 Scene Proxy？

Scene Proxy 可以理解为游戏组件在渲染侧的表现对象。

```mermaid
flowchart LR
    subgraph GT["游戏线程"]
        A["UWorld"]
        B["UStaticMeshComponent"]
        C["USkeletalMeshComponent"]
        D["ULightComponent"]
    end

    subgraph RT["渲染侧"]
        E["FScene"]
        F["FStaticMeshSceneProxy"]
        G["FSkeletalMeshSceneProxy"]
        H["FLightSceneProxy"]
    end

    A --> E
    B --> F
    C --> G
    D --> H
```

常见对象对应关系如下。

| 游戏线程对象 | 渲染侧对象 | 中文解释 |
|---|---|---|
| `UWorld` | `FScene` | 渲染场景 |
| `UPrimitiveComponent` | `FPrimitiveSceneProxy` | 可渲染图元代理 |
| `UStaticMeshComponent` | `FStaticMeshSceneProxy` | 静态网格代理 |
| `USkeletalMeshComponent` | `FSkeletalMeshSceneProxy` | 骨骼网格代理 |
| `ULightComponent` | `FLightSceneProxy` | 灯光代理 |
| `UMaterialInterface` | `FMaterialRenderProxy` | 材质渲染代理 |

部分特殊渲染路径会使用其他类型的代理。

Scene Proxy 通常会保存或引用渲染所需的数据，例如：

- LocalToWorld 变换矩阵。
- Bounds 包围盒和包围球。
- 网格渲染资源。
- 材质渲染代理。
- 是否投射阴影。
- 是否需要绘制 CustomDepth。
- LOD 信息。
- 可见性相关标记。

这些数据由引擎通过受控方式同步到渲染侧。

## 4.2 Scene Proxy 的创建流程

当一个静态网格组件注册到世界时，典型流程如下。

```mermaid
flowchart TD
    A["RegisterComponent"] --> B["CreateRenderState_Concurrent"]
    B --> C["向 Scene 注册 Primitive"]
    C --> D["CreateSceneProxy"]
    D --> E["创建 FStaticMeshSceneProxy"]
    E --> F["提交渲染场景更新"]
    F --> G["渲染侧加入 FScene"]
    G --> H["建立渲染资源与缓存"]
```

简化源码如下。

```cpp
FPrimitiveSceneProxy*
UStaticMeshComponent::CreateSceneProxy()
{
    // 检查静态网格资源是否有效
    if (GetStaticMesh() == nullptr)
    {
        return nullptr;
    }

    // 创建静态网格的渲染代理
    return new FStaticMeshSceneProxy(this);
}
```

这里只展示普通静态网格的核心思想，实际源码还包含 Nanite、LOD、资源状态等判断。

注意，Scene Proxy 通常由游戏侧创建，随后交给渲染侧使用和管理。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/graphics-programming-overview-for-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 4.3 角色每帧移动都需要重新创建 Scene Proxy 吗？

**不需要。**

UE 将渲染状态变化划分为不同类型。

| 方法 | 作用 | 相对开销 |
|---|---|---|
| `MarkRenderTransformDirty()` | 标记位置、旋转、缩放发生变化 | 较低 |
| `MarkRenderDynamicDataDirty()` | 标记动态渲染数据变化 | 取决于数据量 |
| `MarkRenderStateDirty()` | 标记整个渲染状态需要更新，通常涉及重建代理 | 较高 |

例如：

```cpp
// 角色发生位移
SetWorldLocation(NewLocation);

// 引擎内部通常会触发变换更新
MarkRenderTransformDirty();
```

骨骼动画更新时，则需要同步新的骨骼变换等动态数据。

```cpp
// 标记动态数据需要更新
MarkRenderDynamicDataDirty();
```

如果组件的某些基础渲染属性发生改变，可能需要重新创建渲染状态。

```cpp
MarkRenderStateDirty();
```

### 高频面试题

**为什么不建议每帧调用 MarkRenderStateDirty？**

因为可能导致：

- 旧 Scene Proxy 被移除。
- 新 Scene Proxy 被创建。
- 渲染场景中的数据重新注册。
- 部分缓存的绘制命令失效。
- 增加 CPU 和渲染线程开销。

对于每帧变化的材质参数，通常优先考虑动态材质实例、Custom Primitive Data 等适合动态更新的方式。

---

# 五、相机与视图构建

游戏世界建立完成后，需要确定从什么位置、什么方向绘制场景。

## 5.1 相关核心类

| 类 | 中文解释 | 作用 |
|---|---|---|
| `APlayerCameraManager` | 玩家相机管理器 | 管理最终相机状态 |
| `FMinimalViewInfo` | 基础相机信息 | 保存位置、旋转、FOV 等 |
| `FSceneView` | 场景视图 | 描述一个观察视角 |
| `FSceneViewFamily` | 场景视图族 | 管理一组共享渲染设置的视图 |
| `FViewInfo` | 渲染器内部视图 | 保存更多渲染阶段的数据 |
| `FSceneRenderer` | 场景渲染器 | 组织场景的渲染流程 |

`BeginRenderingViewFamily()` 是游戏线程向渲染器提交视图族的重要入口。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/RenderCore/IRendererModule/BeginRenderingViewFamily?application_version=5.5\&utm_source=chatgpt.com)

例如普通单人游戏通常只有一个主要玩家视图。

VR 游戏可能需要左右眼两个视图，分屏游戏也可能包含多个玩家视图。

---

## 5.2 MVP 矩阵变换

这是图形学面试必问的基础内容。

一个模型顶点最终如何变成屏幕上的位置？

```mermaid
flowchart TD
    A["模型空间 Local Space"]
    B["世界空间 World Space"]
    C["观察空间 View Space"]
    D["裁剪空间 Clip Space"]
    E["标准化设备坐标 NDC"]
    F["屏幕空间 Screen Space"]

    A -->|"Model 模型矩阵"| B
    B -->|"View 观察矩阵"| C
    C -->|"Projection 投影矩阵"| D
    D -->|"透视除法"| E
    E -->|"视口映射"| F
```

采用列向量的数学表达形式：

\[
P_{clip}=P\cdot V\cdot M\cdot P_{local}
\]

其中：

- M（Model Matrix）将模型空间转换到世界空间。
- V（View Matrix）将世界空间转换到相机空间。
- P（Projection Matrix）将相机空间转换到裁剪空间。

UE 的部分 C++ 和 Shader 代码使用行向量形式，矩阵书写顺序会有所不同。

### 第一步：模型空间到世界空间

假设角色模型中的一个顶点为：

\[
P_{local}=(1,2,3)
\]

角色世界位置为：

\[
Position=(100,200,300)
\]

忽略旋转和缩放。

\[
P_{world}=(101,202,303)
\]

### 第二步：世界空间到观察空间

将顶点转换成相对于摄像机的位置。

这样 GPU 就可以判断物体相对于摄像机的方向和距离。

### 第三步：投影变换

透视投影产生近大远小的效果。

### 第四步：透视除法

裁剪空间坐标为：

\[
P_{clip}=(x,y,z,w)
\]

透视除法得到：

\[
P_{ndc}=
\left(
\frac{x}{w},
\frac{y}{w},
\frac{z}{w}
\right)
\]

### 第五步：屏幕映射

以宽度 1920、高度 1080 的屏幕为例，若 NDC 坐标为 `(0,0)`，则对应屏幕中心 `(960,540)`。

---

# 六、Render Thread 渲染线程 ⭐⭐⭐⭐⭐

渲染线程获得场景数据和相机信息后，开始组织本帧渲染工作。

UE5 中桌面延迟渲染非常重要的源码入口为：

```cpp
FDeferredShadingSceneRenderer::Render()
```

主要位于：

```text
Engine/Source/Runtime/Renderer/Private/
DeferredShadingRenderer.cpp
```

可以将其核心职责理解为以下伪代码。

```cpp
// 教学伪代码，省略实际参数和版本差异
void FDeferredShadingSceneRenderer::Render(
    FRDGBuilder& GraphBuilder)
{
    // 1. 初始化视图，执行可见性判断
    InitViews();

    // 2. 准备深度信息
    RenderPrePass();

    // 3. Nanite 几何可见性处理
    RenderNanite();

    // 4. 准备材质与几何缓冲
    RenderBasePass();

    // 5. 阴影相关处理
    RenderShadowDepthMaps();

    // 6. 直接光照
    RenderLights();

    // 7. 间接光照和反射
    RenderIndirectLightingAndReflections();

    // 8. 天空、大气、雾
    RenderAtmosphereAndFog();

    // 9. 半透明物体
    RenderTranslucency();

    // 10. 后处理
    RenderPostProcessing();
}
```

这里用于说明各阶段的职责。实际 UE5 中，阴影、Nanite、Lumen、HZB 等会拆分为多个 Pass，并根据资源依赖交错执行。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/graphics-programming-overview-for-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 七、InitViews 可见性判断与剔除 ⭐⭐⭐⭐⭐

假设游戏世界中存在以下对象。

- 10000 棵树。
- 5000 块石头。
- 2000 栋建筑。
- 1000 只怪物。

玩家当前只能看到其中一部分。

如果将所有对象都提交给 GPU，会造成大量不必要的计算。

因此 UE 会尽可能提前剔除不可见对象。

```mermaid
flowchart TD
    A["场景中的全部物体"] --> B["距离剔除"]
    B --> C["视锥体剔除"]
    C --> D["预计算可见性"]
    D --> E["动态遮挡剔除"]
    E --> F["确定可见物体"]
    F --> G["选择 LOD"]
    G --> H["准备绘制命令"]
```

这是常见的逻辑划分，部分工作可以并行，GPU 驱动渲染还会继续执行更细粒度的剔除。

## 7.1 距离剔除（Distance Culling）

根据物体与相机之间的距离决定是否渲染。

```cpp
// 使用距离平方，避免开平方运算
float DistanceSquared =
    FVector::DistSquared(CameraLocation, ObjectLocation);

if (DistanceSquared > MaxDistance * MaxDistance)
{
    // 超出最大绘制距离
    return false;
}
```

例如：

| 物体 | 示例最大渲染距离 |
|---|---:|
| 小草 | 50 米 |
| 小石头 | 100 米 |
| 普通怪物 | 200 米 |
| 建筑 | 1000 米 |
| 远处山脉 | 5000 米 |

UE 中可通过组件的 Max Draw Distance、Cull Distance Volume 等进行控制。

---

## 7.2 视锥体剔除（Frustum Culling）

摄像机可以看到的空间形成一个视锥体。

视锥体通常由六个平面组成。

- 左平面。
- 右平面。
- 上平面。
- 下平面。
- 近平面。
- 远平面。

实际使用无限远投影时，远平面的处理可能不同。

UE 通常使用物体的 Bounds（包围体）进行测试。

常见包围体包括：

- AABB（轴对齐包围盒）。
- Bounding Sphere（包围球）。

### 数学原理

假设一个平面方程为：

\[
Ax+By+Cz+D=0
\]

物体的包围球中心为 C，半径为 R。

当平面法线归一化且朝向视锥体内部时：

\[
d=N\cdot C+D
\]

如果：

\[
d<-R
\]

说明整个包围球位于该平面外侧，可以直接剔除。

```cpp
// 简化的包围球视锥体检测
bool IsVisible(
    const FVector& Center,
    float Radius,
    const TArray<FPlane>& Planes)
{
    for (const FPlane& Plane : Planes)
    {
        // 假设平面法线已经归一化且朝内
        float Distance = Plane.PlaneDot(Center);

        if (Distance < -Radius)
        {
            return false;
        }
    }

    return true;
}
```

UE 中相关数据结构为：

```cpp
FConvexVolume
FBoxSphereBounds
FSceneView::ViewFrustum
```

### 注意

视锥体剔除只能判断物体是否落在摄像机观察范围内。

即使物体被墙壁完全挡住，它仍然可能通过视锥体测试。

这时就需要遮挡剔除。

---

## 7.3 遮挡剔除（Occlusion Culling）

假设玩家面前有一栋大楼，大楼后面有 100 只怪物。

这些怪物都位于摄像机视锥体内部，但实际上完全不可见。

遮挡剔除可以减少这些物体的渲染开销。

UE 常见的手段有：

### 方式一：硬件遮挡查询（Hardware Occlusion Query）

基本流程：

1. 绘制遮挡物并建立深度缓冲。
2. 将待检测物体的包围盒提交给 GPU。
3. 对包围盒进行深度测试。
4. 统计通过深度测试的样本。
5. 根据查询结果决定后续是否绘制物体。

如果没有任何样本通过深度测试，说明物体可能被完全遮挡。

为了避免 CPU 阻塞等待 GPU，通常会利用前面帧返回的查询结果。

因此高速转动摄像机时，可能出现物体延迟显示的问题。

### 方式二：HZB 遮挡剔除

HZB（Hierarchical Z-Buffer，层次深度缓冲）。

其核心思想是利用深度缓冲建立多级分辨率的深度金字塔。

| 层级 | 示例分辨率 |
|---|---:|
| Mip 0 | 1024 × 1024 |
| Mip 1 | 512 × 512 |
| Mip 2 | 256 × 256 |
| Mip 3 | 128 × 128 |
| Mip 4 | 64 × 64 |
| Mip 5 | 32 × 32 |
| … | … |
| 最后一层 | 1 × 1 |

每层保存对应区域的保守深度信息。

假设物体在屏幕上占据了 `128 × 128` 的区域。

通过选择适当的 Mip 层级，可以使用少量深度采样判断整个物体是否被遮挡。

```mermaid
flowchart TD
    A["原始深度缓冲"] --> B["构建 HZB 深度金字塔"]
    B --> C["将物体包围盒投影到屏幕"]
    C --> D["选择合适的 Mip 层级"]
    D --> E["比较物体深度与区域深度"]
    E --> F{"确定完全被遮挡？"}
    F -->|"是"| G["剔除"]
    F -->|"否或不确定"| H["保留"]
```

UE 常见的 Reversed-Z（反向深度）下，近处深度值更大，远处深度值更小，因此保存区域最远深度时通常使用 Min 操作。

HZB 还可以用于 Nanite 剔除、屏幕空间效果等。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/visibility-and-occlusion-culling-in-unreal-engine?utm_source=chatgpt.com)

---

## 7.4 LOD（Level of Detail，细节层级）

LOD 根据物体的屏幕占比等因素，选择不同复杂度的模型。

| LOD | 示例三角形数量 | 使用场景 |
|---|---:|---|
| LOD0 | 100000 | 近距离 |
| LOD1 | 50000 | 中近距离 |
| LOD2 | 10000 | 中远距离 |
| LOD3 | 2000 | 远距离 |

对于骨骼网格，还可以减少：

- 骨骼数量。
- 蒙皮影响数量。
- 材质 Section 数量。
- 动画更新频率，需要结合动画优化机制。
- 布料模拟开销。

**剔除决定要不要画，LOD 决定用多少细节画。**

另外，主摄像机不可见的物体仍然可能参与阴影、反射和其他视图的渲染。

---

# 八、Mesh Drawing Pipeline 网格绘制管线 ⭐⭐⭐⭐⭐

这部分是 UE 渲染底层源码的重点。

一个 `UStaticMeshComponent` 如何最终变成 GPU 的 Draw Call？

```mermaid
flowchart TD
    A["UPrimitiveComponent"] --> B["FPrimitiveSceneProxy"]
    B --> C["FMeshBatch"]
    C --> D["FMeshPassProcessor"]
    D --> E["FMeshDrawCommand"]
    E --> F["排序、缓存、合并"]
    F --> G["FRHICommandList"]
    G --> H["DX12 / Vulkan"]
    H --> I["GPU Draw Call"]
```

这是传统网格绘制路径的核心结构。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/mesh-drawing-pipeline-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

## 8.1 FMeshBatch 是什么？

`FMeshBatch` 可以理解为一份描述网格如何参与绘制的数据。

简化结构如下。

```cpp
struct FMeshBatch
{
    // 顶点工厂
    const FVertexFactory* VertexFactory;

    // 材质代理
    const FMaterialRenderProxy* MaterialRenderProxy;

    // 网格绘制元素
    TArray<FMeshBatchElement> Elements;

    // 是否投射阴影
    bool CastShadow;

    // 是否参与材质绘制
    bool bUseForMaterial;

    // 是否参与深度绘制
    bool bUseForDepthPass;
};
```

其中 `FMeshBatchElement` 包含的信息主要有：

```cpp
struct FMeshBatchElement
{
    // 索引缓冲
    const FIndexBuffer* IndexBuffer;

    // 起始索引
    uint32 FirstIndex;

    // 图元数量
    uint32 NumPrimitives;

    // 顶点范围
    uint32 MinVertexIndex;
    uint32 MaxVertexIndex;
};
```

### Vertex Factory（顶点工厂）

顶点工厂负责描述顶点数据的组织和获取方式。

例如：

| 顶点工厂 | 用途 |
|---|---|
| `FLocalVertexFactory` | 普通静态网格 |
| `FGPUBaseSkinVertexFactory` | GPU 骨骼蒙皮相关路径 |
| `FInstancedStaticMeshVertexFactory` | 实例化静态网格 |

静态网格和骨骼网格的顶点数据处理方式不同，因此使用不同的 Vertex Factory。

---

## 8.2 静态绘制和动态绘制

Scene Proxy 提供两类经典的网格收集方法。

### 静态路径

```cpp
DrawStaticElements()
```

特点：

- 可以预先收集网格数据。
- 满足条件时可以缓存绘制命令。
- 减少每帧重复生成命令的 CPU 开销。

### 动态路径

```cpp
GetDynamicMeshElements()
```

特点：

- 根据当前视图动态收集网格数据。
- 可以根据当前状态改变绘制内容。
- 通常需要更多的每帧 CPU 工作。

| 对比 | 静态路径 | 动态路径 |
|---|---|---|
| 收集频率 | 注册或缓存更新时 | 按帧、按视图需要收集 |
| 命令缓存 | 更容易 | 相对受限 |
| 灵活性 | 较低 | 较高 |
| CPU 开销 | 通常较低 | 通常较高 |

注意，这里的静态和动态指绘制数据的生成方式，与组件的 `Mobility` 属性并不完全等价。

---

## 8.3 FMeshPassProcessor 是什么？

同一个角色需要参与多个渲染阶段。

例如：

- 深度绘制。
- 基础材质绘制。
- 阴影绘制。
- 运动矢量绘制。
- 自定义深度绘制。

这些阶段需要不同的 Shader 和渲染状态。

因此 UE 使用不同的 `FMeshPassProcessor` 将 `FMeshBatch` 转换成对应阶段的绘制命令。

```mermaid
flowchart TD
    A["角色 FMeshBatch"]
    A --> B["Depth Pass Processor"]
    A --> C["Base Pass Processor"]
    A --> D["Shadow Pass Processor"]
    A --> E["Velocity Pass Processor"]

    B --> F["深度绘制命令"]
    C --> G["材质绘制命令"]
    D --> H["阴影绘制命令"]
    E --> I["运动矢量绘制命令"]
```

常见处理器有：

```cpp
FDepthPassMeshProcessor
FBasePassMeshProcessor
FShadowDepthPassMeshProcessor
FVelocityMeshProcessor
```

---

## 8.4 FMeshDrawCommand 是什么？

`FMeshDrawCommand` 描述某个 Mesh 在某个 Pass 中如何绘制。

包含的主要信息有：

- Vertex Shader（顶点着色器）。
- Pixel Shader（像素着色器）。
- Shader 参数及资源绑定。
- 顶点缓冲和索引缓冲。
- 深度模板状态。
- 混合状态。
- 光栅化状态。
- 绘制参数。
- PSO 相关信息。

可以理解为一份准备提交给 RHI 的具体绘制描述。

UE 可以在这一层执行缓存、排序和兼容网格的动态实例化合并。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Renderer/FMeshDrawCommand?application_version=5.8\&utm_source=chatgpt.com)

---

## 8.5 一个角色需要多少个 Draw Call？

假设一个角色包含以下内容。

| 部位 | Mesh Section 数量 |
|---|---:|
| 身体 | 1 |
| 头部 | 1 |
| 头发 | 2 |
| 衣服 | 3 |
| 武器 | 1 |
| 合计 | 8 |

假设这些 Section 均参与以下绘制，且没有合并。

| Pass | Draw Call |
|---|---:|
| Depth PrePass | 8 |
| Base Pass | 8 |
| Shadow Depth | 8 |
| Velocity Pass | 8 |
| Custom Depth | 8 |
| 合计 | 40 |

因此一个角色完全可能产生几十个 Draw Call。

如果同屏有 100 个类似角色，理论上就可能达到 4000 个 Draw Call。

实际数量还会受到以下因素影响：

- 是否需要独立的 Velocity Pass。
- 阴影灯光和阴影视图数量。
- 是否开启自定义深度。
- 是否存在实例化和绘制合并。
- LOD 与 Section 的数量。
- 是否使用 Nanite 等特殊路径。

**一个 Actor 不等于一个 Draw Call，一个材质也不一定只产生一个 Draw Call。**

---

# 九、RDG 渲染依赖图 ⭐⭐⭐⭐⭐

RDG（Render Dependency Graph，渲染依赖图）是理解现代 UE5 渲染架构的核心。

## 9.1 为什么需要 RDG？

假设一个场景存在以下渲染任务。

- 深度绘制。
- GBuffer 绘制。
- 阴影绘制。
- 环境光遮蔽。
- 延迟光照。
- 反射。
- 泛光。
- 色调映射。

这些任务之间存在大量资源依赖。

例如，延迟光照需要读取 GBuffer，环境光遮蔽需要读取深度，Bloom 需要读取场景颜色。

```mermaid
flowchart TD
    A["Depth Pass"] --> B["Scene Depth"]
    B --> C["Base Pass"]
    B --> D["环境光遮蔽 AO"]
    C --> E["GBuffer"]

    F["Shadow Pass"] --> G["Shadow Map"]

    E --> H["延迟光照"]
    D --> H
    G --> H

    H --> I["HDR Scene Color"]
    I --> J["Bloom"]
    I --> K["色调映射"]
    J --> K
    K --> L["最终颜色"]
```

如果全部依靠开发者手动管理，就需要处理大量问题。

- 纹理什么时候创建？
- 纹理什么时候释放？
- 一个 Pass 能否读取某张纹理？
- 哪些任务可以并行？
- 哪些资源需要 GPU 同步？
- 哪些 Pass 最终没有产生有效结果？

RDG 负责统一管理这些资源和依赖。

---

## 9.2 RDG 工作流程

```mermaid
flowchart TD
    A["Setup 构建阶段"] --> B["声明纹理和缓冲区"]
    B --> C["添加渲染 Pass"]
    C --> D["Compile 编译依赖图"]
    D --> E["分析资源生命周期"]
    E --> F["剔除无用 Pass"]
    F --> G["安排资源屏障和并行执行"]
    G --> H["Execute 执行阶段"]
    H --> I["录制 RHI 命令"]
```

### 第一阶段：Setup

声明资源及 Pass 的读写关系。

### 第二阶段：Compile

分析整个渲染依赖图，确定资源生命周期、资源状态转换、异步计算同步等。

### 第三阶段：Execute

调用各 Pass 的执行函数，录制底层 RHI 命令。

RDG 可以自动处理临时资源复用、无用 Pass 剔除、资源屏障和并行命令录制等工作。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/render-dependency-graph-in-unreal-engine?utm_source=chatgpt.com)

---

## 9.3 RDG 简化代码示例

```cpp
// 创建 RDG 构建器
FRDGBuilder GraphBuilder(RHICmdList);

// 定义纹理描述
FRDGTextureDesc TextureDesc =
    FRDGTextureDesc::Create2D(
        FIntPoint(1920, 1080),
        PF_FloatRGBA,
        FClearValueBinding::Black,
        TexCreate_RenderTargetable |
        TexCreate_ShaderResource
    );

// 声明临时渲染纹理
FRDGTextureRef SceneTexture =
    GraphBuilder.CreateTexture(
        TextureDesc,
        TEXT("MySceneTexture")
    );

// 添加清空纹理的 Pass
AddClearRenderTargetPass(
    GraphBuilder,
    SceneTexture,
    FLinearColor::Black
);

// 后续 Pass 读取 SceneTexture，或将其提取到图外使用
// ...

// 编译并执行渲染图
GraphBuilder.Execute();
```

如果这张纹理最终没有被任何有效输出使用，那么相关 Pass 可能被 RDG 自动剔除。

### RDG 的内存优化

假设存在三张临时纹理。

| 纹理 | 大小 | 使用阶段 |
|---|---:|---|
| Texture A | 100 MB | Pass 1～3 |
| Texture B | 100 MB | Pass 4～6 |
| Texture C | 100 MB | Pass 7～9 |

如果全部独立分配：

\[
100+100+100=300MB
\]

由于它们的生命周期没有重叠，在资源兼容且平台支持的情况下，RDG 可以让它们复用同一块显存。

理论上只需要 100 MB。

这个技术叫：

**Memory Aliasing（内存别名复用）。**

这是 UE5 渲染资源管理中非常重要的优化手段。

---

# 十、RHI 线程与底层图形 API

RHI（Render Hardware Interface，渲染硬件接口）是 UE 对不同图形 API 的抽象层。

```mermaid
flowchart TD
    A["UE Renderer"]
    A --> B["RHI 通用接口"]
    B --> C["D3D12RHI"]
    B --> D["VulkanRHI"]
    B --> E["MetalRHI"]
    B --> F["D3D11RHI"]

    C --> G["GPU"]
    D --> G
    E --> G
    F --> G
```

例如渲染器可以通过统一接口提交绘制命令。

```cpp
RHICmdList.DrawIndexedPrimitive(
    IndexBuffer,       // 索引缓冲区
    0,                 // 基础顶点偏移
    0,                 // 最小顶点索引
    NumVertices,       // 顶点数量
    0,                 // 起始索引
    NumPrimitives,     // 图元数量
    1                  // 实例数量
);
```

RHI 后端会将其转换为对应平台的图形 API 调用。

| 图形 API | 对应绘制接口 |
|---|---|
| DirectX 12 | `DrawIndexedInstanced()` |
| Vulkan | `vkCmdDrawIndexed()` |
| Metal | `drawIndexedPrimitives()` |

## 10.1 PSO 是什么？

PSO（Pipeline State Object，管线状态对象）。

它将一次绘制所需的多种管线状态组合在一起。

```mermaid
flowchart TD
    A["顶点及像素着色器"] --> F["Graphics PSO"]
    B["深度模板状态"] --> F
    C["颜色混合状态"] --> F
    D["光栅化状态"] --> F
    E["顶点布局与目标格式"] --> F
    F --> G["绑定并执行绘制"]
```

### 为什么首次释放技能可能发生卡顿？

假设某个技能使用了之前没有创建过的材质和渲染状态组合。

第一次绘制时可能发生：

1. 加载 Shader 字节码。
2. 查找对应的 PSO。
3. PSO 缓存未命中。
4. 驱动创建或编译底层管线。
5. 渲染工作等待管线准备完成。
6. 出现帧时间尖峰。

商业游戏通常需要进行 PSO Precache（管线状态预缓存）等工作。

当然，首次技能卡顿也可能来自资源同步加载、Niagara 初始化、动画资源初始化等，需要结合性能工具确认。

---

# 十一、GPU 硬件渲染流水线 ⭐⭐⭐⭐⭐

前面的内容主要解释了 CPU 如何组织和提交渲染工作。

接下来进入 GPU 内部。

传统光栅化绘制的核心流程如下。

```mermaid
flowchart TD
    A["顶点缓冲与索引缓冲"] --> B["输入装配 Input Assembler"]
    B --> C["顶点着色器 Vertex Shader"]
    C --> D["图元装配、裁剪与背面剔除"]
    D --> E["透视除法与视口变换"]
    E --> F["光栅化 Rasterization"]
    F --> G["提前深度测试 Early-Z"]
    G --> H["像素着色器 Pixel Shader"]
    H --> I["深度模板测试与写入"]
    I --> J["颜色混合 Blending"]
    J --> K["Render Target 渲染目标"]
```

这里省略了可选的几何着色器、曲面细分、Mesh Shader 等阶段。GPU 还可以运行独立的 Compute Shader（计算着色器）和光线追踪任务。

---

## 11.1 输入装配（Input Assembler）

GPU 从 Vertex Buffer（顶点缓冲）和 Index Buffer（索引缓冲）中读取模型几何数据。

一个顶点可能包含：

```cpp
struct FVertex
{
    FVector Position;    // 顶点位置
    FVector Normal;      // 法线
    FVector Tangent;     // 切线
    FVector2D UV;        // 纹理坐标
    FColor Color;        // 顶点颜色
};
```

例如一个正方形由四个顶点组成。

```cpp
// 四个顶点
VertexBuffer =
{
    V0, V1, V2, V3
};

// 两个三角形
IndexBuffer =
{
    0, 1, 2,
    0, 2, 3
};
```

索引缓冲可以让多个三角形共享顶点，减少重复存储和部分顶点计算。

---

## 11.2 顶点着色器（Vertex Shader）

顶点着色器主要负责：

- 顶点坐标变换。
- 骨骼蒙皮。
- 顶点动画。
- WPO（World Position Offset，世界位置偏移）。
- 法线和切线变换。
- 将 UV 等属性传递给后续阶段。

简化 HLSL 代码如下。

```hlsl
VSOutput MainVS(VSInput Input)
{
    VSOutput Output;

    // 模型空间转世界空间
    float4 WorldPosition = mul(
        float4(Input.Position, 1.0),
        LocalToWorld
    );

    // 世界空间转裁剪空间
    Output.Position = mul(
        WorldPosition,
        ViewProjection
    );

    // 将 UV 传递给像素着色器
    Output.UV = Input.UV;

    return Output;
}
```

---

## 11.3 骨骼动画是如何参与渲染的？

以角色挥剑为例。

CPU 通过动画系统计算出当前帧每根骨骼的变换。

GPU 根据骨骼矩阵和顶点权重计算顶点的新位置。

线性混合蒙皮公式：

\[
P'=\sum_{i=1}^{n}w_iM_iP
\]

其中：

- \(P\) 为初始顶点位置。
- \(M_i\) 为第 i 根骨骼的蒙皮矩阵，包含相对于绑定姿势的变换。
- \(w_i\) 为对应骨骼的权重。

例如一个顶点受两根骨骼影响。

| 骨骼 | 权重 |
|---|---:|
| 上臂 | 0.7 |
| 前臂 | 0.3 |

则：

\[
P'=0.7M_1P+0.3M_2P
\]

UE5 常见 GPU 蒙皮路径有两种。

| 方式 | 原理 |
|---|---|
| GPU Skin Vertex Factory | 顶点着色器执行蒙皮 |
| Compute Skin Cache | 使用计算着色器计算蒙皮，并缓存变形后的顶点数据 |

Skin Cache 可以让多个渲染 Pass 复用已计算的顶点结果，减少重复蒙皮计算，但会增加显存和带宽需求。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/skeletal-mesh-rendering-paths-in-unreal-engine?utm_source=chatgpt.com)

---

## 11.4 图元装配与裁剪

GPU 根据顶点组成三角形。

假设一个三角形部分超出视锥体，GPU 会对其进行裁剪，只保留裁剪空间内的部分。

如果整个三角形都在范围外，则直接丢弃。

### 背面剔除（Back-face Culling）

对于普通封闭模型，背向相机的三角形通常不需要绘制。

GPU 可以根据投影后的三角形顶点绕序进行判断。

例如：

- 顺时针为正面。
- 逆时针为背面。

具体规则由图形 API 和渲染状态决定。

开启材质的 `Two Sided` 后，通常会关闭背面剔除，使正反两面都能参与绘制。

这也是双面植被、头发等材质容易增加渲染开销的原因之一。

---

## 11.5 光栅化（Rasterization）

光栅化负责计算三角形覆盖了屏幕上的哪些采样位置。

假设一个三角形投影到屏幕上覆盖了 10000 个像素。

那么它可能产生约 10000 个片元，后续还会受 MSAA、遮挡、着色频率、GPU 四像素分组等因素影响。

光栅化还需要在三角形内部插值：

- UV。
- 法线。
- 顶点颜色。
- 深度。
- 世界空间相关属性。

### 重心坐标插值

三角形三个顶点分别为 A、B、C。

内部某一点 P 满足：

\[
P=\alpha A+\beta B+\gamma C
\]

其中：

\[
\alpha+\beta+\gamma=1
\]

可以利用类似的权重插值 UV。

\[
UV_P=\alpha UV_A+\beta UV_B+\gamma UV_C
\]

实际透视投影下，GPU 对 UV 等属性通常还会进行透视校正插值。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/desktop/direct3d11/d3d10-graphics-programming-guide-rasterizer-stage?utm_source=chatgpt.com)

---

## 11.6 Early-Z 提前深度测试

假设一个角色被墙挡住。

如果先执行复杂的像素着色器，再发现角色不可见，那么之前的材质计算就浪费了。

Early-Z 会在条件允许时提前执行深度测试。

```mermaid
flowchart TD
    A["光栅化生成片元"] --> B{"提前深度测试通过？"}
    B -->|"否"| C["提前丢弃"]
    B -->|"是"| D["像素着色器"]
    D --> E["后续测试与输出"]
```

例如：

| 物体 | 普通 Z 示例深度 |
|---|---:|
| 墙壁 | 0.3 |
| 角色 | 0.8 |

墙壁已经写入深度 0.3。

角色深度 0.8 大于 0.3，因此被墙遮挡，可以提前丢弃。

UE5 常用 Reversed-Z，实际比较方向会反过来。

### Early-Z 剔除的是片元还是像素？

更准确地说，Early-Z 会提前拒绝不满足深度条件的片元覆盖样本，尽可能避免执行对应的像素着色器工作。

由于 GPU 通常按像素组执行 Shader，因此拒绝某个样本也不保证一定节省一次完整的 Shader 调用。

### 哪些操作可能影响 Early-Z？

- `discard` 或 `clip`。
- Shader 修改深度。
- 部分 UAV 写入和副作用。
- 特殊深度模板状态。

具体能否提前测试或提前写入深度，由硬件和 Shader 行为决定。

---

## 11.7 像素着色器（Pixel Shader）

像素着色器负责计算片元需要输出的数据。

例如：

```hlsl
float4 MainPS(PSInput Input) : SV_Target0
{
    // 采样基础颜色纹理
    float4 BaseColor =
        BaseColorTexture.Sample(
            TextureSampler,
            Input.UV
        );

    return BaseColor;
}
```

复杂材质可能包含：

- 基础颜色纹理采样。
- 法线贴图。
- 金属度。
- 粗糙度。
- 自发光。
- 溶解。
- 菲涅耳。
- 多层纹理混合。
- 光照计算。

在延迟渲染中，基础材质阶段的像素着色器通常会输出多份材质属性，供后面的光照阶段读取。

---

# 十二、UE5 GPU 一帧的主要渲染 Pass ⭐⭐⭐⭐⭐

前面讲的是一次传统 Draw Call 在 GPU 内部如何执行。

接下来讲的是 **UE5 如何组织大量 Draw Call 和 Compute Dispatch，最终完成整张画面**。

这两个层级一定要区分清楚。

| 层级 | 关注内容 |
|---|---|
| GPU 硬件流水线 | 一次绘制如何处理顶点、生成片元并写入目标 |
| UE 渲染 Pass | 一帧为什么需要多次绘制和计算，分别生成什么结果 |

UE5 的典型延迟渲染数据流如下。

```mermaid
flowchart TD
    A["PrePass 深度预通过"] --> B["Scene Depth"]
    N["Nanite 可见性与光栅化"] --> B
    B --> C["HZB / DBuffer"]
    C --> D["Base Pass 基础材质"]
    N --> D
    D --> E["GBuffer"]
    D --> F["Scene Color 初始颜色"]

    G["阴影贴图 / VSM"] --> H["直接光照"]
    E --> H
    B --> H

    E --> I["Lumen 间接光照与反射"]

    F --> J["HDR 场景颜色合成"]
    H --> J
    I --> J

    J --> K["天空、大气、雾"]
    K --> L["半透明与粒子特效"]
    L --> M["后处理与输出"]

    style B fill:#32679d,color:#fff
    style E fill:#287460,color:#fff
    style J fill:#8b572e,color:#fff
    style M fill:#79439c,color:#fff
```

图中主要表示数据依赖。下面逐个讲解。

---

# 十三、PrePass 深度预通过 ⭐⭐⭐⭐⭐

又称：

- Depth PrePass。
- Depth Only Pass。
- Early Z Pass。

## 13.1 主要作用

提前绘制场景深度，为后面昂贵的材质计算提供遮挡信息。

这个阶段通常不会输出完整的材质颜色。

只关注物体的深度。

假设摄像机前面存在：

| 物体 | 距离 |
|---|---:|
| 墙壁 | 5 米 |
| 角色 | 10 米 |
| 树木 | 20 米 |
| 建筑 | 50 米 |

如果这些物体覆盖同一个屏幕位置，最终深度缓冲中应该保存最近的墙壁深度。

当后续绘制角色、树木、建筑时，就可以利用这个深度提前拒绝被遮挡的片元。

## 13.2 为什么 PrePass 会提升性能？

假设一个屏幕区域存在五层不透明物体。

每层拥有 100 万个片元。

复杂材质计算成本为 100 个单位。

假设原本由于绘制顺序不利，没有提前避免重复着色。

### 不使用 PrePass

\[
5\times100万\times100=5亿
\]

### 使用 PrePass

假设深度计算成本为 5 个单位。

深度预通过：

\[
5\times100万\times5=2500万
\]

最终可见材质计算：

\[
100万\times100=1亿
\]

总计：

\[
1.25亿
\]

这个简化例子体现了 PrePass 在高遮挡、高材质复杂度场景中的价值。

## 13.3 PrePass 的缺点

- 增加一次几何处理。
- 增加 Draw Call。
- 增加顶点着色器开销。
- Masked 材质可能仍需要采样透明度纹理。
- 对于遮挡较少的简单场景，收益可能有限。

### PrePass、Early-Z、HZB 的区别

这是非常高频的面试问题。

| 对比 | PrePass | Early-Z | HZB |
|---|---|---|---|
| 中文 | 深度预通过 | 提前深度测试 | 层次深度缓冲 |
| 本质 | 一个渲染阶段 | GPU 深度测试优化机制 | 多级深度数据结构 |
| 主要作用 | 提前生成深度 | 减少无效片元着色 | 快速进行区域深度判断 |
| 处理粒度 | 网格和片元 | 片元、样本或硬件块 | 屏幕区域、物体、Cluster 等 |
| 是否额外绘制网格 | 通常需要 | 不需要 | 构建金字塔本身通常不需要 |
| 是否依赖已有深度 | 用来建立深度 | 是 | 是 |

三者可以同时使用，互相配合。

---

# 十四、Nanite 虚拟化几何体 ⭐⭐⭐⭐⭐

Nanite 是 UE5 中非常重要的几何渲染技术。

## 14.1 传统模型存在什么问题？

假设一个建筑拥有 1000 万个三角形。

传统渲染通常需要：

- 制作多个 LOD。
- 选择一个合适的整体 LOD。
- 提交网格绘制命令。
- 处理大量可能只有几个像素大小的三角形。

对于超高精度场景，CPU 和 GPU 都可能承受很大压力。

## 14.2 Nanite 的核心原理

### 第一步：Cluster 几何分簇

在资源构建阶段，将高精度模型划分为大量小型三角形簇。

Cluster 通常包含约百个三角形，经典实现中常以最多约 128 个三角形为一个簇。

### 第二步：构建层次化 LOD

Nanite 为这些 Cluster 构建多层次的简化结构。

同一栋建筑可以出现以下情况：

- 离摄像机近的部分使用高精度 Cluster。
- 离摄像机远的部分使用低精度 Cluster。
- 被遮挡的部分直接剔除。

### 第三步：GPU 驱动剔除

GPU 根据以下条件决定哪些 Cluster 需要渲染。

- 视锥体。
- 屏幕空间误差。
- HZB 遮挡。
- 实例可见性。
- 几何细节需求。

### 第四步：硬件和软件光栅化

Nanite 可以根据三角形特征选择不同的光栅化方式。

- 较大的三角形适合硬件光栅化。
- 非常小的三角形可以使用计算着色器软件光栅化。

### 第五步：生成 Visibility Buffer

Visibility Buffer（可见性缓冲）记录屏幕位置对应的可见几何信息。

概念上包括：

- 可见实例或 Cluster 标识。
- 三角形标识。
- 深度信息。

随后根据这些可见性数据执行材质求值，生成延迟渲染所需要的 GBuffer 等数据。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/nanite-virtualized-geometry-in-unreal-engine?pubDate=20260322\&utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["高精度模型"] --> B["构建 Cluster 层次结构"]
    B --> C["GPU 实例与 Cluster 剔除"]
    C --> D["选择屏幕所需几何精度"]
    D --> E["硬件光栅化"]
    D --> F["软件光栅化"]
    E --> G["Visibility Buffer"]
    F --> G
    G --> H["可见表面材质求值"]
    H --> I["GBuffer"]
```

## 14.3 Nanite 与传统渲染区别

| 对比 | 传统网格渲染 | Nanite |
|---|---|---|
| LOD | 通常按整个网格或 Section | Cluster 级别 |
| 几何剔除 | 物体、实例等 | 更细粒度的 Cluster |
| 几何调度 | 大量 CPU 绘制组织 | GPU 驱动 |
| 光栅化 | 传统硬件光栅化为主 | 硬件和软件混合 |
| 材质处理 | 常在几何绘制时求值 | 可见性确定后求值 |
| 高面数模型 | 成本容易升高 | 更适合处理 |

### Nanite 可以解决所有性能问题吗？

不能。

它仍然可能受到以下因素限制：

- 材质复杂度。
- Masked 材质。
- 大量重叠几何体。
- WPO 顶点变形。
- 显存带宽。
- 资源流送。
- 阴影绘制。
- 像素覆盖率。

Nanite 的主要优势集中在几何管理和几何渲染领域。

---

# 十五、Base Pass 基础渲染阶段 ⭐⭐⭐⭐⭐

Base Pass 是延迟渲染中极其重要的一个阶段。

它主要绘制 Opaque（不透明）和 Masked（遮罩）材质。

主要工作包括：

- 执行材质 Shader。
- 采样材质纹理。
- 计算法线。
- 计算粗糙度。
- 计算金属度。
- 处理材质自发光。
- 写入 GBuffer。
- 根据配置写入深度、速度和部分场景颜色。

---

## 15.1 GBuffer 是什么？

GBuffer（Geometry Buffer，几何缓冲区）。

它由多张屏幕空间纹理组成，保存可见表面的材质和几何属性。

假设角色身上有一个金属护甲像素。

它可能包含以下数据。

| 属性 | 示例值 | 作用 |
|---|---|---|
| Base Color | (0.8, 0.7, 0.5) | 基础颜色 |
| Normal | (0, 0, 1) | 表面法线 |
| Metallic | 1.0 | 金属度 |
| Roughness | 0.2 | 粗糙度 |
| Specular | 0.5 | 高光参数 |
| AO | 0.9 | 环境遮蔽 |
| Shading Model | Default Lit | 着色模型 |

这些属性会被编码到多张 GBuffer 纹理中。

### UE 常见传统 GBuffer 布局示意

| 缓冲区 | 常见存储内容 |
|---|---|
| GBuffer A | 世界空间法线等 |
| GBuffer B | 金属度、高光、粗糙度、着色模型等 |
| GBuffer C | 基础颜色、AO 或其他编码数据 |
| GBuffer D | 着色模型相关的自定义数据 |
| GBuffer E | 部分预计算光照或阴影相关数据，按配置存在 |
| SceneDepth | 场景深度 |
| Velocity | 屏幕运动矢量 |
| SceneColor | 场景颜色 |

UE5 的具体布局会受到版本、平台、GBuffer 格式、静态光照配置、Substrate 等因素影响，不能将某种布局视为所有项目固定不变的格式。

---

## 15.2 如何一次写入多张纹理？

使用 MRT（Multiple Render Targets，多渲染目标）。

```mermaid
flowchart TD
    A["材质像素着色器"] --> B["GBuffer A 法线"]
    A --> C["GBuffer B 材质参数"]
    A --> D["GBuffer C 基础颜色"]
    A --> E["GBuffer D 自定义属性"]
    A --> F["Scene Color"]
```

简化 HLSL 示例：

```hlsl
struct PSOutput
{
    float4 Normal     : SV_Target0;
    float4 Material   : SV_Target1;
    float4 BaseColor  : SV_Target2;
};

PSOutput MainPS(PSInput Input)
{
    PSOutput Output;

    // 采样基础颜色
    float3 Color = BaseColorTexture.Sample(
        MaterialSampler,
        Input.UV
    ).rgb;

    // 编码世界空间法线
    Output.Normal = float4(
        WorldNormal * 0.5 + 0.5,
        1.0
    );

    // 保存材质属性
    Output.Material = float4(
        Metallic,
        Specular,
        Roughness,
        1.0
    );

    // 保存基础颜色
    Output.BaseColor = float4(Color, AO);

    return Output;
}
```

这是用于理解 MRT 的简化示例，实际 UE 的编码方式更加复杂。

---

## 15.3 为什么 GBuffer 通常不直接存储世界坐标？

因为世界坐标可以通过以下数据重建。

- 屏幕 UV。
- Scene Depth。
- 逆投影视图矩阵。

公式：

\[
P_{world}=(VP)^{-1}P_{clip}
\]

再进行齐次除法即可获得对应位置。

简化代码如下。

```hlsl
float3 ReconstructWorldPosition(
    float2 UV,
    float DeviceDepth)
{
    // 屏幕 UV 转换到 NDC
    float2 NDC = UV * 2.0 - 1.0;

    // 根据所使用的坐标约定处理 Y 轴
    NDC.y = -NDC.y;

    float4 ClipPosition =
        float4(NDC, DeviceDepth, 1.0);

    // 逆变换到世界空间
    float4 WorldPosition = mul(
        ClipPosition,
        InvViewProjection
    );

    return WorldPosition.xyz / WorldPosition.w;
}
```

这样可以减少额外的位置缓冲存储和带宽消耗。

---

## 15.4 GBuffer 的显存开销有多大？

假设有 4 张 RGBA8 纹理。

每张纹理每个像素占用 4 字节。

1080P 下：

\[
1920\times1080\times4\times4
\]

约为 31.64 MiB。

4K 下：

\[
3840\times2160\times4\times4
\]

约为 126.56 MiB。

这还没有包括：

- 深度缓冲。
- HDR SceneColor。
- 运动矢量。
- 阴影贴图。
- 后处理资源。
- 历史帧纹理。
- Lumen 相关资源。

因此延迟渲染的重要缺点之一就是显存占用和带宽压力。

---

# 十六、Decal 贴花与 DBuffer

例如角色使用技能攻击地面后出现裂痕、弹孔、污渍等效果。

这些通常可以使用 Decal（贴花）实现。

## 16.1 基本原理

将一个空间中的投影体积与已有场景表面求交，根据深度重建表面位置，再计算贴花纹理的采样坐标。

贴花可以改变：

- Base Color。
- Normal。
- Roughness。
- 其他受支持的材质属性。

## 16.2 DBuffer Decal

DBuffer 可以在 Base Pass 之前保存贴花对表面属性的影响。

```mermaid
flowchart TD
    A["Depth PrePass"] --> B["DBuffer Decal"]
    B --> C["保存贴花属性"]
    C --> D["Base Pass 读取并混合"]
    D --> E["GBuffer"]
    E --> F["后续光照"]
```

例如地面原本粗糙度为 0.8，技能攻击留下湿润痕迹后，贴花可以将对应区域的粗糙度调整到 0.2。

后续光照和反射便会产生不同的视觉效果。

DBuffer 路径需要可用的场景深度，通常依赖深度预通过。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/decal-materials-in-unreal-engine?utm_source=chatgpt.com)

---

# 十七、Shadow Pass 阴影渲染 ⭐⭐⭐⭐⭐

## 17.1 Shadow Map 阴影贴图原理

阴影的核心问题是：

**某个物体表面能否直接看到光源？**

如果中间被其他物体挡住，那么该位置就处于阴影中。

```mermaid
flowchart TD
    A["从光源视角观察场景"] --> B["生成光源深度贴图"]
    B --> C["Shadow Map"]
    D["从相机视角获得表面位置"] --> E["变换到光源空间"]
    E --> F["比较当前光源深度"]
    C --> F
    F --> G{"是否被遮挡？"}
    G -->|"是"| H["阴影区域"]
    G -->|"否"| I["接受直接光照"]
```

假设使用普通正向深度。

光源观察到最近的遮挡物距离为 5 米。

当前地面位置距离光源为 8 米。

\[
8>5
\]

说明光源到该位置之间存在遮挡物。

简化 Shader 如下。

```hlsl
float ShadowDepth =
    ShadowMap.Sample(ShadowSampler, UV).r;

// 使用 Bias 减少自阴影问题
float Visibility =
    CurrentDepth - Bias > ShadowDepth
    ? 0.0
    : 1.0;
```

实际实现还需要考虑投影、深度编码、过滤和反向深度等问题。

---

## 17.2 VSM 虚拟阴影贴图

UE5 中重要的阴影技术是：

Virtual Shadow Maps（虚拟阴影贴图）。

传统高分辨率阴影贴图可能需要分配和更新非常大的纹理。

VSM 将虚拟阴影纹理划分为许多小页面。

只为实际需要的区域分配和渲染物理页面，同时尽量复用前面帧的结果。

### 工作流程

```mermaid
flowchart TD
    A["分析当前画面所需阴影"] --> B["标记虚拟页面"]
    B --> C["查找物理页面缓存"]
    C --> D{"缓存有效？"}
    D -->|"是"| E["复用缓存"]
    D -->|"否"| F["分配并绘制页面"]
    E --> G["阴影采样"]
    F --> G
    G --> H["参与光照计算"]
```

### 为什么大量动态怪物会导致阴影开销上升？

假设场景本身静止。

大量建筑和地形的阴影页面可以持续复用。

当 100 只怪物同时移动时：

- 怪物位置发生变化。
- 骨骼动画改变投影形状。
- 原有阴影页面可能失效。
- 对应页面需要重新绘制。
- Shadow Depth 阶段耗时增加。

移动的投影物、WPO 变形等都是 VSM 缓存失效的重要原因。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

因此商业项目中经常会对远距离怪物使用阴影降级策略。

---

# 十八、Lighting 延迟光照计算 ⭐⭐⭐⭐⭐

Base Pass 已经生成了 GBuffer，接下来就可以根据每个像素的表面属性计算光照。

## 18.1 延迟光照如何执行？

假设屏幕中的某个像素属于角色的金属护甲。

从 GBuffer 中读取：

```hlsl
float3 BaseColor;
float3 Normal;
float Metallic;
float Roughness;
float Specular;
```

再通过深度重建：

```hlsl
float3 WorldPosition;
```

根据灯光和相机位置计算：

```hlsl
// 当前点指向光源的方向
float3 L = normalize(
    LightPosition - WorldPosition
);

// 当前点指向相机的方向
float3 V = normalize(
    CameraPosition - WorldPosition
);

// 表面法线
float3 N = normalize(Normal);

// 半程向量
float3 H = normalize(L + V);
```

随后执行光照模型计算。

---

## 18.2 UE5 PBR 光照模型

PBR（Physically Based Rendering，基于物理的渲染）。

常见直接光照可以简化表示为：

\[
L_o=(f_d+f_s)L_i
\max(N\cdot L,0)
\]

其中：

- \(f_d\) 为漫反射 BRDF。
- \(f_s\) 为镜面反射 BRDF。
- \(L_i\) 为入射光。
- N 为法线。
- L 为光照方向。

### 漫反射

常见 Lambert 漫反射：

\[
f_d=\frac{C_{diffuse}}{\pi}
\]

### 镜面反射

常见 Cook-Torrance 微表面模型：

\[
f_s=
\frac{DFG}
{4(N\cdot V)(N\cdot L)}
\]

| 参数 | 英文 | 中文作用 |
|---|---|---|
| D | Normal Distribution Function | 法线分布函数，控制高光分布 |
| F | Fresnel | 菲涅耳项，控制视角相关反射 |
| G | Geometry Function | 几何遮蔽项，描述微表面的遮挡 |

给定多个光源时，场景表面需要累积各个相关光源的贡献。

```hlsl
// 简化示意
float3 DirectLighting = 0;

for (int i = 0; i < LightCount; ++i)
{
    float3 BRDF =
        EvaluateDiffuse() +
        EvaluateSpecular();

    DirectLighting +=
        BRDF *
        LightColor *
        LightIntensity *
        Attenuation *
        ShadowVisibility *
        saturate(dot(N, L));
}
```

实际 UE 会利用灯光体积、分块光照等方式限制受影响的屏幕区域，避免每个像素无条件遍历所有灯光。

---

## 18.3 为什么延迟渲染适合很多动态光源？

假设场景中存在：

- 1000 个物体。
- 100 个动态灯光。

延迟渲染可以先统一保存可见表面信息，再针对灯光影响的像素进行计算。

增加灯光时，通常不需要为每盏灯重新执行所有物体的完整基础材质计算。

| 对比 | 前向渲染 | 延迟渲染 |
|---|---|---|
| 材质计算 | 绘制物体时执行 | Base Pass 执行 |
| 主要直接光照 | 绘制物体时计算 | 后续光照阶段计算 |
| GBuffer | 通常不需要完整 GBuffer | 需要 |
| 大量动态光源 | 依赖灯光剔除和分组能力 | 通常管理更方便 |
| 显存带宽 | 相对较低 | 相对较高 |
| 半透明 | 更自然 | 通常需要额外路径 |
| MSAA | 支持更方便 | UE 桌面延迟路径不提供常规 MSAA |

现代 Forward+、Clustered Forward 也可以高效处理许多光源，具体性能需要结合项目测试。

---

# 十九、Lumen 全局光照与反射 ⭐⭐⭐⭐⭐

Lumen 是 UE5 的动态全局光照与反射系统。

## 19.1 什么是间接光照？

假设太阳光照射到一面红色墙壁。

墙壁将部分红色光反射到旁边白色角色身上。

此时角色即使没有被太阳直接照射，也可能受到红色环境光影响。

```mermaid
flowchart LR
    A["太阳光"] --> B["红色墙壁"]
    B -->|"红色反射光"| C["白色角色"]
    A -->|"直接光照"| D["地面"]
    D -->|"间接光照"| C
```

直接光照主要描述光源直接照射表面的结果。

间接光照还需要考虑光线在其他表面反弹后的贡献。

---

## 19.2 Lumen 核心组成

| 技术 | 中文 | 作用 |
|---|---|---|
| Screen Traces | 屏幕空间追踪 | 利用当前屏幕已有信息 |
| Lumen Scene | Lumen 场景 | 为追踪和光照提供场景表示 |
| Surface Cache | 表面缓存 | 缓存场景表面的材质和光照相关信息 |
| Mesh Distance Fields | 网格距离场 | 支持软件光线追踪 |
| Global Distance Field | 全局距离场 | 支持较大范围的距离场追踪 |
| Hardware Ray Tracing | 硬件光线追踪 | 使用硬件加速结构进行几何求交 |
| Screen Probe Gather | 屏幕探针收集 | 估计并整合间接漫反射光照 |

---

## 19.3 Lumen 的基本执行流程

```mermaid
flowchart TD
    A["准备 Lumen 场景与缓存"] --> B["屏幕空间追踪"]
    B --> C{"命中有效表面？"}
    C -->|"是"| D["利用屏幕信息"]
    C -->|"否"| E["补充场景追踪"]
    E --> F["软件距离场追踪"]
    E --> G["硬件光线追踪"]
    F --> H["获取命中点光照"]
    G --> H
    D --> I["整合追踪结果"]
    H --> I
    I --> J["空间与时间滤波"]
    J --> K["间接光照或反射结果"]
```

Lumen 通常优先尝试屏幕空间追踪，在屏幕信息不足时利用其他场景表示补充追踪。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/lumen-technical-details-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

### 为什么 Lumen 不需要每个像素都进行大量完整光线追踪？

因为它结合了：

- 屏幕空间信息复用。
- 表面缓存。
- 探针采样。
- 不同分辨率的计算。
- 时间累积。
- 空间滤波。

这种方式可以大幅降低实时全局光照的计算成本。

### 为什么 Lumen 有时候会拖影？

可能与以下因素相关：

- 历史帧信息累积。
- 光照缓存更新存在时间差。
- 快速移动的物体。
- 新显露区域缺少历史信息。
- 运动矢量不准确。
- 每帧追踪预算有限。

---

# 二十、AO 环境光遮蔽

AO（Ambient Occlusion，环境光遮蔽）。

主要用于增强物体接触区域和缝隙处的明暗关系。

例如：

- 角色脚底与地面接触处。
- 墙壁与地面交界处。
- 衣服褶皱。
- 石头之间的缝隙。
- 物体之间的狭小空间。

## SSAO 基本原理

SSAO（Screen Space Ambient Occlusion，屏幕空间环境光遮蔽）。

1. 从深度缓冲重建当前像素位置。
2. 读取当前像素法线。
3. 在表面周围生成采样点。
4. 将采样点投影回屏幕。
5. 比较采样位置与场景深度。
6. 估计周围几何体的遮挡程度。
7. 对结果进行降噪和平滑。

简化公式：

\[
AO=1-\frac{遮挡采样数量}{总采样数量}
\]

AO 主要影响间接光照相关贡献。

开启 Lumen 时，短距离环境遮蔽可能通过 Lumen 内部的相关机制处理，因此传统 SSAO 不一定作为独立 Pass 出现。

---

# 二十一、天空、大气和体积雾

此阶段可能涉及以下系统。

| 系统 | 中文解释 |
|---|---|
| Sky Atmosphere | 天空大气 |
| Sky Light | 天光 |
| Exponential Height Fog | 指数高度雾 |
| Volumetric Fog | 体积雾 |
| Volumetric Cloud | 体积云 |

## 21.1 体积雾原理

传统雾可以根据物体距离计算雾的强度。

体积雾则需要考虑空间中不同位置的介质密度和光照。

UE 可以将摄像机视锥体划分为三维网格，通常称为 Froxel（视锥体体素）。

对每个网格单元计算：

- 雾密度。
- 光照强度。
- 光照散射。
- 阴影影响。

沿观察方向积分后得到最终的体积雾效果。

例如树林中穿过树叶的太阳光柱，就可以通过体积光照、阴影和雾介质共同表现。

---

# 二十二、Translucency 半透明渲染 ⭐⭐⭐⭐⭐

动作游戏中的大量技能特效都属于这个阶段。

例如：

- 火焰。
- 烟雾。
- 能量护盾。
- 透明刀光。
- 法术粒子。
- 半透明玻璃。

## 22.1 为什么半透明通常不能直接使用普通 GBuffer？

假设一个屏幕位置从近到远存在：

| 物体 | 透明度 Alpha |
|---|---:|
| 蓝色护盾 | 0.3 |
| 红色烟雾 | 0.5 |
| 角色 | 1.0 |

最终颜色需要综合多个深度层的结果。

普通 GBuffer 通常只保存一个可见表面的材质信息，无法直接保留全部半透明层。

因此传统延迟渲染中，半透明物体通常采用额外的前向着色或专用渲染路径。

---

## 22.2 Alpha Blending 透明混合

常见透明混合公式：

\[
C_{out}=C_{src}\alpha+
C_{dst}(1-\alpha)
\]

例如：

红色半透明火焰：

\[
C_{src}=(1,0,0)
\]

蓝色背景：

\[
C_{dst}=(0,0,1)
\]

透明度：

\[
\alpha=0.5
\]

最终结果：

\[
C_{out}=(0.5,0,0.5)
\]

也就是紫色。

### Additive 加法混合

技能发光特效还经常使用加法混合。

\[
C_{out}=C_{src}+C_{dst}
\]

具体是否乘以 Alpha 由材质和混合状态决定。

---

## 22.3 为什么半透明通常从后往前绘制？

假设场景中存在：

- 最远的蓝色背景。
- 中间的绿色玻璃。
- 最近的红色玻璃。

应先绘制绿色玻璃，再绘制红色玻璃，才能正确计算普通 Alpha 混合结果。

```mermaid
flowchart LR
    A["蓝色背景"] --> B["混合绿色玻璃"]
    B --> C["混合红色玻璃"]
    C --> D["最终颜色"]
```

传统透明混合具有顺序依赖性。

UE 通常会根据透明物体的排序策略执行排序，但物体相交等复杂情况仍可能出现排序问题。

---

## 22.4 为什么大量技能特效非常耗 GPU？

核心原因之一是 Overdraw（过度绘制）。

假设一个火焰特效由 100 张半透明面片组成。

100 张面片全部覆盖同一个屏幕区域。

半透明通常会进行深度测试，但不会像普通不透明物体一样将自身深度写入主深度缓冲。

因此这些面片可能需要反复执行像素着色器和颜色混合。

假设每张面片覆盖 50 万像素。

\[
100\times500000=5000万
\]

单个特效便可能产生数千万次片元级工作。

这也是为什么某些游戏平时 120 FPS，释放大招后突然降到 50 FPS。

### 商业项目优化方式

- 减少粒子覆盖屏幕的面积。
- 减少半透明层数。
- 裁剪大量完全透明的面片区域。
- 降低特效材质复杂度。
- 对部分半透明效果使用低分辨率渲染。
- 使用 Niagara Effect Type 和可扩展性配置。
- 远距离降低粒子生成数量。
- 对适合的效果使用 Masked 材质。
- 限制同时存在的高开销特效数量。

---

# 二十三、Post Processing 后处理 ⭐⭐⭐⭐⭐

经过前面的阶段，基本已经得到场景的 HDR 颜色。

接下来需要进行各种屏幕空间处理。

常见处理过程如下。

```mermaid
flowchart TD
    A["HDR Scene Color"] --> B["景深 DOF"]
    B --> C["部分半透明合成"]
    C --> D["TSR / TAA"]
    D --> E["动态模糊"]
    E --> F["泛光 Bloom"]
    F --> G["曝光与色调映射"]
    G --> H["颜色分级"]
    H --> I["输出颜色"]
```

这是概念上的常见顺序，实际 UE5 会将部分效果合并、提前或拆分。半透明也可以配置在景深前、景深后或动态模糊后绘制。TSR 通常位于后处理链中间。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/temporal-super-resolution-in-unreal-engine?utm_source=chatgpt.com)

---

## 23.1 Motion Vector 运动矢量

Velocity Buffer（速度缓冲）记录表面在屏幕空间中的运动信息。

例如：

角色头部上一帧位置：

\[
P_{prev}=(500,300)
\]

当前帧位置：

\[
P_{current}=(520,310)
\]

简单表示：

\[
Velocity=(20,10)
\]

实际 Shader 中通常通过当前帧、上一帧的裁剪空间位置计算，具体单位、方向和编码由实现决定。

运动矢量可以用于：

- TAA。
- TSR。
- Motion Blur。
- 历史帧重投影。
- 部分光照降噪。
- 反射历史累积。

运动矢量可以在深度阶段、Base Pass 或额外的 Velocity Pass 中生成，取决于配置。

---

## 23.2 TAA 时间抗锯齿

TAA（Temporal Anti-Aliasing）。

主要利用当前帧和历史帧的信息消除锯齿。

基本流程：

1. 每帧对投影矩阵施加微小抖动。
2. 获得不同的亚像素采样位置。
3. 使用运动矢量找到对应的历史像素。
4. 判断历史数据是否有效。
5. 对历史数据进行限制和过滤。
6. 混合当前帧与历史帧。

简化公式：

\[
C_{final}=\alpha C_{current}
+(1-\alpha)C_{history}
\]

### 为什么会出现拖影？

如果角色移动后，当前像素错误地混入上一帧的角色颜色，就会出现残影。

常见原因：

- 运动矢量错误。
- 透明材质缺少有效速度。
- 物体快速移动。
- WPO 动画缺少正确的上一帧位置。
- 历史帧权重过高。

---

## 23.3 TSR 时间超级分辨率

TSR（Temporal Super Resolution）是 UE5 的时间上采样技术。

例如最终游戏输出分辨率为：

```text
3840 × 2160
```

内部渲染分辨率为：

```text
1920 × 1080
```

通过历史帧、运动矢量、深度和当前颜色等数据重建高分辨率画面。

| 分辨率 | 像素数量 |
|---|---:|
| 1080P | 207.36 万 |
| 1440P | 368.64 万 |
| 4K | 829.44 万 |

1080P 只有 4K 四分之一的像素数量。

因此可以显著降低内部依赖分辨率的部分渲染开销。

不过 TSR 自身以及运行在输出分辨率上的后处理仍然需要计算，所以实际性能提升不会直接达到四倍。

---

## 23.4 Bloom 泛光

技能发光、太阳光晕、发光武器等常见效果。

基本流程：

```mermaid
flowchart TD
    A["HDR 高亮场景"] --> B["提取或加权高亮区域"]
    B --> C["多级降采样"]
    C --> D["模糊处理"]
    D --> E["逐级上采样"]
    E --> F["与原始场景颜色合成"]
```

简化公式：

\[
C_{final}=C_{scene}+kC_{bloom}
\]

其中 k 表示泛光强度。

使用多级降采样可以在较低分辨率下获得较大半径的模糊效果。

---

## 23.5 Motion Blur 动态模糊

根据运动矢量确定像素的运动方向。

沿运动方向进行多次颜色采样，模拟摄像机曝光期间物体移动产生的模糊。

```hlsl
float3 Color = 0;

for (int i = 0; i < SampleCount; ++i)
{
    float T = i / float(SampleCount - 1);

    float2 SampleUV =
        UV + Velocity * (T - 0.5);

    Color += SceneTexture.Sample(
        SceneSampler,
        SampleUV
    ).rgb;
}

Color /= SampleCount;
```

实际实现还需要解决边界、深度不连续以及不同物体速度差异等问题。

---

## 23.6 Tone Mapping 色调映射

在 HDR 光照计算中，像素亮度可能远大于 1。

例如：

| 物体 | 示例 HDR 亮度 |
|---|---:|
| 普通墙壁 | 0.5 |
| 白色衣服 | 2 |
| 火焰 | 10 |
| 太阳 | 1000 |

如果直接限制到 0～1，大量高亮细节都会丢失。

色调映射负责将较大的场景亮度范围转换为适合目标显示设备的范围。

经典 Reinhard 色调映射公式：

\[
C_{out}=\frac{C_{in}}{1+C_{in}}
\]

| 输入 | 输出 |
|---:|---:|
| 0.5 | 0.333 |
| 1 | 0.5 |
| 10 | 0.909 |
| 100 | 0.990 |

UE 默认电影化色调映射采用更复杂的曲线，这里的公式用于理解动态范围压缩原理。

---

# 二十四、UI 渲染

UE 的常见 UI 层级包括：

- UMG。
- Slate。
- Slate Renderer。
- RHI。
- GPU。

```mermaid
flowchart TD
    A["UMG Widget"] --> B["Slate Widget"]
    B --> C["布局与绘制元素"]
    C --> D["Slate 批次合并"]
    D --> E["Slate Renderer"]
    E --> F["RHI 绘制命令"]
    F --> G["与游戏画面合成"]
```

例如：

- 血条。
- 小地图。
- 技能按钮。
- 背包。
- 屏幕空间伤害数字。

普通屏幕空间 UI 通常在主要场景后处理完成后合成，因此不会直接受到场景动态模糊、景深等效果的影响。

世界空间 Widget Component 则可能通过渲染目标和场景材质参与三维场景渲染。

---

# 二十五、Back Buffer 与 Present 最终显示

经过前面的所有处理，最终需要将画面提交给显示系统。

## 25.1 常见缓冲区

| 缓冲区 | 作用 |
|---|---|
| SceneColor | 保存场景计算过程中的颜色 |
| Back Buffer | 当前用于生成待显示图像的交换链缓冲 |
| Front Buffer | 概念上表示正在显示的图像 |
| Swap Chain | 管理多个可呈现缓冲区 |

流程如下。

```mermaid
flowchart TD
    A["场景 HDR 颜色"] --> B["后处理"]
    B --> C["输出到可呈现目标"]
    C --> D["合成 UI"]
    D --> E["Back Buffer"]
    E --> F["Present"]
    F --> G["操作系统与显示系统"]
    G --> H["显示器扫描输出"]
```

### 双缓冲

通常使用两个缓冲区。

一个用于当前显示，另一个用于准备下一张图像。

### 三缓冲

使用更多的可用缓冲区，允许 GPU 和显示系统之间有更大的调度空间。

可能减少部分等待，但如果帧排队过多，也可能增加输入延迟。

### Present 是否意味着立刻显示？

不一定。

Present 主要是将已经渲染的图像提交给呈现系统。

最终显示时间还会受到以下因素影响：

- VSync 垂直同步。
- 显示器刷新率。
- 操作系统合成器。
- 交换链模式。
- GPU 命令排队。
- 可变刷新率。

现代 DXGI Flip Model 等机制还可能通过缓冲区所有权切换完成呈现。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/desktop/api/dxgi/nf-dxgi-idxgiswapchain-present?utm_source=chatgpt.com)

---

# 二十六、完整案例：玩家释放一次大招

现在把上述全部知识组合起来。

假设角色释放一个带有火焰刀光的大招。

| 步骤 | 执行阶段 | 具体操作 |
|---|---|---|
| 1 | Game Thread | 接收玩家技能输入 |
| 2 | Game Thread | GAS 激活 Gameplay Ability |
| 3 | Game Thread | 播放攻击 Montage |
| 4 | 动画任务 | 计算骨骼姿势 |
| 5 | Game Thread | 更新角色位移和相机 |
| 6 | Game Thread | 生成 Niagara 火焰特效 |
| 7 | 渲染数据同步 | 更新骨骼、材质和特效渲染数据 |
| 8 | Render Thread | 构建本帧视图 |
| 9 | InitViews | 判断角色和怪物是否可见 |
| 10 | Mesh Pipeline | 收集角色、武器和场景绘制命令 |
| 11 | RDG | 建立渲染资源和 Pass 依赖 |
| 12 | RHI | 录制和提交底层图形命令 |
| 13 | GPU Skinning | 计算角色顶点蒙皮 |
| 14 | Depth Pass | 生成场景深度 |
| 15 | Nanite | 处理支持 Nanite 的场景几何体 |
| 16 | Base Pass | 生成角色和场景材质属性 |
| 17 | Shadow Pass | 更新角色与环境阴影 |
| 18 | Lighting | 计算太阳、技能灯光等直接光照 |
| 19 | Lumen | 计算间接光照和反射 |
| 20 | Translucency | 绘制火焰、刀光和烟雾 |
| 21 | TSR | 抗锯齿和高分辨率重建 |
| 22 | Motion Blur | 生成快速挥剑的运动模糊 |
| 23 | Bloom | 生成火焰刀光的泛光 |
| 24 | Tone Mapping | 转换显示颜色 |
| 25 | Slate | 绘制技能冷却、血条等 UI |
| 26 | Present | 将最终画面提交显示 |

这些阶段存在并行、缓存和交错执行，表格展示的是这一帧的主要逻辑过程。

---

# 二十七、UE5 渲染性能分析与优化 ⭐⭐⭐⭐⭐

实际商业游戏开发中，理解渲染流程的最终目的之一，就是能够迅速找到性能瓶颈。

## 27.1 stat unit

控制台输入：

```text
stat unit
```

假设得到如下数据。

| 指标 | 耗时 |
|---|---:|
| Frame | 20 ms |
| Game | 6 ms |
| Draw | 8 ms |
| RHIT | 4 ms |
| GPU | 20 ms |

| 指标 | 含义 |
|---|---|
| Frame | 整体帧耗时 |
| Game | 游戏线程耗时 |
| Draw | 渲染线程耗时 |
| RHIT | RHI 线程耗时 |
| GPU | GPU 渲染耗时 |

这组数据说明应当优先排查 GPU。

### 情况一：Game 耗时过高

| Game | Draw | GPU |
|---:|---:|---:|
| 25 ms | 8 ms | 10 ms |

优先检查：

- Actor Tick。
- AI。
- GAS 技能逻辑。
- 动画更新。
- 物理碰撞。
- 蓝图执行。
- 同步资源加载。
- GC。

### 情况二：Draw 耗时过高

| Game | Draw | GPU |
|---:|---:|---:|
| 6 ms | 25 ms | 10 ms |

优先检查：

- Draw Call 数量。
- 可见 Primitive 数量。
- Mesh Section 数量。
- 动态网格收集。
- 可见性剔除。
- Scene Proxy 频繁重建。
- 绘制命令缓存失效。
- 渲染线程同步等待。

### 情况三：GPU 耗时过高

| Game | Draw | GPU |
|---:|---:|---:|
| 6 ms | 8 ms | 25 ms |

优先检查：

- 材质复杂度。
- 阴影。
- Lumen。
- 半透明过度绘制。
- 后处理。
- 分辨率。
- 几何处理。
- 显存带宽。

线程耗时也可能包含等待，因此这些数据用于初步定位，最终应结合 Unreal Insights 的时间轴确认。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/stat-commands-in-unreal-engine?utm_source=chatgpt.com)

---

## 27.2 常用性能分析命令

| 命令 | 用途 |
|---|---|
| `stat fps` | 查看帧率 |
| `stat unit` | 查看主要线程和 GPU 耗时 |
| `stat unitgraph` | 查看帧耗时变化曲线 |
| `stat game` | 查看游戏逻辑耗时 |
| `stat gpu` | 查看 GPU 各阶段耗时 |
| `stat rhi` | 查看 Draw Call、图元及资源统计 |
| `stat scenerendering` | 查看场景渲染统计 |
| `stat initviews` | 查看可见性和剔除开销 |
| `stat anim` | 查看动画相关统计 |
| `stat slate` | 查看 Slate UI 相关统计 |
| `ProfileGPU` | 分析单帧 GPU 渲染事件 |
| `r.ScreenPercentage 70` | 降低内部渲染分辨率进行对比测试 |
| `r.Shadow.Virtual.Stats 1` | 查看 VSM 页面统计 |

不同引擎版本的 GPU 分析结果展示方式可能有差异。

---

## 27.3 ProfileGPU 如何分析？

假设捕获一帧获得如下示例数据。

| GPU Pass | 耗时 | 占比 |
|---|---:|---:|
| PrePass | 0.8 ms | 4% |
| Nanite | 2.0 ms | 10% |
| BasePass | 3.0 ms | 15% |
| ShadowDepths | 4.0 ms | 20% |
| Lighting | 1.0 ms | 5% |
| Lumen | 3.0 ms | 15% |
| Translucency | 3.5 ms | 17.5% |
| PostProcessing | 2.0 ms | 10% |
| 其他 | 0.7 ms | 3.5% |
| **合计** | **20 ms** | **100%** |

这是为了说明分析方法而构造的数据，真实异步计算和嵌套事件的时间不能直接重复相加。

当前帧率为：

\[
FPS=\frac{1000}{20}=50
\]

如果需要稳定 60 FPS：

\[
T_{60FPS}=16.67ms
\]

至少需要优化约 3.33 ms。

优先考虑阴影、半透明和 Lumen。

| 高耗时阶段 | 常见原因 | 优化方向 |
|---|---|---|
| PrePass | 几何数量大、Masked 多 | 减少复杂遮罩和几何开销 |
| BasePass | 材质复杂、覆盖率大 | 简化材质、减少纹理采样 |
| ShadowDepths | 动态投影物多 | 降低阴影距离、减少缓存失效 |
| Nanite | 重叠几何、WPO、复杂材质 | 优化资产结构和材质 |
| Lighting | 动态光源过多 | 限制灯光数量和影响范围 |
| Lumen | 追踪及场景更新开销大 | 调整 GI 和反射质量 |
| Translucency | 粒子层数和覆盖面积过大 | 降低 Overdraw |
| PostProcessing | 分辨率高、效果复杂 | 调整 TSR、景深、Bloom 等 |
| Slate | Widget 数量、批次过多 | 减少无效更新和批次 |

---

## 27.4 常用渲染调试视图

在 UE 编辑器中建议重点掌握以下模式。

| 调试模式 | 作用 |
|---|---|
| Lit | 查看正常光照画面 |
| Unlit | 排除大部分光照影响 |
| Wireframe | 查看三角形结构 |
| Shader Complexity | 查看着色器复杂度 |
| Quad Overdraw | 查看小三角形与像素组利用率问题 |
| Light Complexity | 查看动态灯光重叠情况 |
| Buffer Visualization | 查看各种渲染缓冲 |
| Scene Depth | 查看场景深度 |
| World Normal | 查看世界空间法线 |
| Base Color | 查看基础颜色 |
| Roughness | 查看粗糙度 |
| Nanite Visualization | 查看 Nanite 的几何及材质相关统计 |
| Lumen Overview | 查看 Lumen 场景与追踪信息 |
| Virtual Shadow Map | 查看虚拟阴影页面及缓存 |

进阶工具包括：

- **Unreal Insights**，分析 CPU、GPU、任务以及线程等待。
- **RenderDoc**，逐 Draw Call 查看渲染资源、Shader 和管线状态。
- **PIX**，分析 DirectX 12 GPU 工作。
- **NVIDIA Nsight Graphics**，分析 GPU 着色器和硬件瓶颈。
- **RDG Insights**，分析渲染依赖、资源生命周期和异步任务重叠。

---

# 二十八、UE5 渲染相关核心源码目录

如果准备中高级 UE 客户端岗位，建议按照下面的顺序阅读源码。

以下是 UE 引擎源码树中的常见相对路径。

## 28.1 CPU 渲染流程

以 `Engine/Source/Runtime/` 为起点。

| 文件 | 主要内容 | 推荐程度 |
|---|---|---|
| `Launch/Private/LaunchEngineLoop.cpp` | 引擎主循环 | ⭐⭐⭐⭐⭐ |
| `Engine/Private/GameViewportClient.cpp` | 视口绘制 | ⭐⭐⭐⭐⭐ |
| `Engine/Private/PrimitiveSceneProxy.cpp` | 渲染代理 | ⭐⭐⭐⭐⭐ |
| `Renderer/Private/RendererScene.cpp` | 场景管理与更新 | ⭐⭐⭐⭐⭐ |
| `Renderer/Private/SceneRendering.cpp` | 场景渲染入口 | ⭐⭐⭐⭐⭐ |
| `Renderer/Private/SceneVisibility.cpp` | 可见性判断 | ⭐⭐⭐⭐⭐ |
| `Renderer/Private/DeferredShadingRenderer.cpp` | 延迟渲染主流程 | ⭐⭐⭐⭐⭐ |
| `Renderer/Private/MeshDrawCommands.cpp` | 网格绘制命令 | ⭐⭐⭐⭐⭐ |
| `RenderCore/Private/RenderGraphBuilder.cpp` | RDG | ⭐⭐⭐⭐⭐ |
| `RHI/Public/RHICommandList.h` | RHI 命令列表 | ⭐⭐⭐⭐ |

## 28.2 具体渲染阶段

以 `Engine/Source/Runtime/Renderer/Private/` 为起点。

| 文件或目录 | 作用 |
|---|---|
| `DepthRendering.cpp` | 深度绘制 |
| `BasePassRendering.cpp` | 基础材质绘制 |
| `ShadowDepthRendering.cpp` | 阴影深度绘制 |
| `ShadowRendering.cpp` | 阴影相关处理 |
| `LightRendering.cpp` | 灯光渲染 |
| `VelocityRendering.cpp` | 运动矢量 |
| `TranslucentRendering.cpp` | 半透明渲染 |
| `PostProcess/` | 后处理 |
| `Nanite/` | Nanite 渲染 |
| `Lumen/` | Lumen 渲染 |
| `VirtualShadowMaps/` | 虚拟阴影贴图 |

## 28.3 Shader 源码

以 `Engine/Shaders/Private/` 为起点。

| 文件 | 作用 |
|---|---|
| `BasePassVertexShader.usf` | Base Pass 顶点着色器 |
| `BasePassPixelShader.usf` | Base Pass 像素着色器 |
| `DeferredLightPixelShaders.usf` | 延迟光照 |
| `DeferredShadingCommon.ush` | 延迟渲染公共逻辑 |
| `ShadingModels.ush` | 光照模型 |
| `BRDF.ush` | BRDF 计算 |
| `MaterialTemplate.ush` | 材质 Shader 模板 |
| `Common.ush` | 通用 Shader 函数 |
| `PostProcessTonemap.usf` | 色调映射 |

具体文件名可能随 UE5 分支调整。

建议首先阅读 `DeferredShadingRenderer.cpp` 获得整体流程，再沿着感兴趣的 Pass 进入相应源码。

---

# 二十九、UE5 实时渲染高频面试题

## 1. UE 一帧的渲染流程是什么？

**参考回答：**

游戏线程首先更新输入、世界状态、角色动画和相机信息，通过 Scene Proxy 和渲染命令同步渲染数据。

渲染线程执行视图初始化、可见性判断、网格收集和绘制命令生成，并使用 RDG 管理渲染 Pass 和资源依赖。

RHI 层将引擎渲染命令转换为底层图形 API 命令。

GPU 执行深度预通过、几何处理、GBuffer、阴影、直接和间接光照、半透明、后处理等操作。

最后合成 UI，通过交换链 Present 提交画面。

---

## 2. 为什么游戏线程和渲染线程需要分离？

为了让游戏逻辑和渲染命令生成并行执行，提高 CPU 利用率和整体吞吐量。

代价是需要处理跨线程同步、资源生命周期和额外的帧延迟。

---

## 3. Scene Proxy 的作用是什么？

Scene Proxy 是游戏组件在渲染侧的表现对象，保存渲染所需要的数据和资源引用，避免渲染线程直接访问游戏线程中不断变化的 UObject。

---

## 4. 一个模型为什么可能产生多个 Draw Call？

主要原因包括：

- 多个 Mesh Section。
- 多个材质。
- 多个渲染 Pass。
- 多个阴影视图。
- 多个摄像机视图。
- 独立速度和自定义深度绘制。

---

## 5. 为什么 Draw Call 多会影响性能？

CPU 需要准备绘制参数、绑定资源、选择 PSO、记录和提交命令。

GPU 也需要处理命令、切换状态和调度工作。

大量小型 Draw Call 容易增加 CPU 提交压力，并降低 GPU 工作效率。

---

## 6. PrePass 为什么能够提高性能？

提前建立场景深度，使后续昂贵的材质着色可以利用 Early-Z 拒绝不可见片元。

但它会增加几何处理和绘制提交成本，需要结合场景特点评估收益。

---

## 7. Early-Z 和普通 Z-Test 有什么区别？

Early-Z 尽可能在像素着色器执行前进行深度判断。

通常所说的 Late-Z 则在像素着色器执行后完成深度判断。

两者都会拒绝未通过测试的覆盖样本，但 Early-Z 有机会省掉像素着色器计算。

---

## 8. 为什么 UE 使用 Reversed-Z？

透视投影下，深度精度通常在近处分布较密集，远处分布较稀疏。

Reversed-Z 将近处映射到较大的深度值，远处映射到较小的深度值。

结合浮点深度缓冲的精度分布，可以显著改善远距离深度精度，减少 Z-Fighting（深度冲突）。

---

## 9. 为什么延迟渲染不擅长半透明？

普通 GBuffer 主要保存一个可见表面的材质信息。

半透明需要多个不同深度表面的颜色和光照进行混合，因此通常需要额外的着色与合成路径。

---

## 10. 为什么半透明特效比不透明物体更容易出现性能问题？

主要原因：

- 通常不向主深度缓冲写入自身深度。
- 多层透明物体需要重复执行像素着色。
- 需要颜色混合。
- 可能涉及排序。
- 粒子面片往往占据很大的屏幕面积。

---

## 11. Nanite 和 Lumen 分别解决什么问题？

| 技术 | 核心解决的问题 |
|---|---|
| Nanite | 高精度几何体的管理、剔除与渲染 |
| Lumen | 动态全局光照和反射 |
| VSM | 高分辨率动态阴影 |
| TSR | 时间抗锯齿与高分辨率重建 |
| RDG | 渲染任务依赖、资源管理与调度 |

---

## 12. RDG 为什么能够节省显存？

RDG 知道临时纹理和缓冲区在各个 Pass 中的读写关系。

通过分析资源生命周期，可以让生命周期不重叠且兼容的资源复用底层内存，同时剔除没有有效输出的渲染任务。

---

## 13. 角色离开摄像机视锥体后，还会被渲染吗？

仍然有可能。

例如：

- 角色向画面内投射阴影。
- 角色出现在反射中。
- 角色被其他 Scene Capture 捕获。
- 角色参与其他独立视图的渲染。

主视图不可见只代表可以跳过相应的主视图绘制工作。

---

## 14. 为什么降低分辨率后帧率没有明显提升？

可能存在以下情况。

- CPU 游戏线程瓶颈。
- 渲染线程瓶颈。
- RHI 线程瓶颈。
- 顶点或几何处理瓶颈。
- 阴影等独立分辨率的渲染任务占比较高。
- 后处理仍然运行在输出分辨率。
- 帧率限制或垂直同步。

降低内部渲染分辨率主要减少与像素数量相关的 GPU 工作。

---

## 15. 大量怪物同屏时，如何从渲染角度优化？

建议按以下层次回答。

**CPU 侧**

- 减少可见 Primitive 和 Section 数量。
- 降低动态绘制命令生成开销。
- 减少 Scene Proxy 重建。
- 优化骨骼动画更新。
- 使用适用的实例化和批量绘制方案。

**GPU 几何侧**

- 骨骼网格 LOD。
- 简化远处模型。
- 减少骨骼影响数量。
- 合理使用 Skin Cache。
- 使用视锥和遮挡剔除。

**GPU 像素侧**

- 简化远距离材质。
- 降低阴影质量和可投影距离。
- 控制同时存在的特效。
- 降低半透明 Overdraw。
- 限制额外光源和后处理开销。

---

# 三十、最后总结

整个 UE5 实时渲染流程，建议重点记住下面三条链路。

## 第一条：CPU 渲染架构

```mermaid
flowchart LR
    A["游戏线程"] --> B["渲染线程"]
    B --> C["RHI"]
    C --> D["GPU"]
    D --> E["显示器"]
```

## 第二条：模型到 Draw Call 的过程

```mermaid
flowchart TD
    A["UPrimitiveComponent"] --> B["FPrimitiveSceneProxy"]
    B --> C["FMeshBatch"]
    C --> D["FMeshPassProcessor"]
    D --> E["FMeshDrawCommand"]
    E --> F["RHI Command List"]
    F --> G["GPU Draw Call"]
```

## 第三条：GPU 一帧画面的生成过程

```mermaid
flowchart TD
    A["可见性与几何处理"] --> B["深度缓冲"]
    B --> C["基础材质与 GBuffer"]
    C --> D["阴影和直接光照"]
    D --> E["间接光照与反射"]
    E --> F["天空、大气和雾"]
    F --> G["半透明与特效"]
    G --> H["抗锯齿与后处理"]
    H --> I["UI 合成"]
    I --> J["Present"]
```

对于 **UE5 中高级游戏客户端开发岗位**，建议按照以下优先级深入学习。

| 优先级 | 知识点 |
|---|---|
| S | Game Thread、Render Thread、RHI Thread |
| S | Scene Proxy 与跨线程数据同步 |
| S | GPU 硬件渲染流水线 |
| S | Draw Call、MeshBatch、MeshDrawCommand |
| S | 深度测试、Early-Z、PrePass、HZB |
| S | 前向渲染、延迟渲染、GBuffer |
| S | 渲染性能分析与优化 |
| A | RDG 底层原理 |
| A | Shadow Map、VSM |
| A | Nanite、Lumen |
| A | PBR 光照模型 |
| A | TAA、TSR、运动矢量 |
| A | 半透明和 Overdraw |
| A | PSO 缓存与卡顿优化 |
| B | 自定义 Mesh Pass |
| B | 自定义 Shading Model |
| B | RenderCore、RHI 后端具体实现 |

其中，**Game Thread → Scene Proxy → Render Thread → MeshDrawCommand → RDG → RHI → GPU** 这条链路尤其值得深入掌握。它能够将 UE 引擎源码、图形学原理、游戏性能优化三个方向真正联系起来。
