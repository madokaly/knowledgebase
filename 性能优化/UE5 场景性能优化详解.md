# UE5 场景性能优化详解

以《鸣潮》这类**开放世界、第三人称、多人联机、动作战斗游戏**为背景，详细讲解 UE5 场景性能优化，包括底层原理、实际项目优化方案、性能分析工具、C++ 示例以及高频面试题。

以下以 UE5 PC 和主机端的延迟渲染路径为主，同时补充移动端优化。商业项目案例均为模拟分析，不代表某款游戏的实际内部实现。

---

# 一、场景性能优化知识体系

场景性能优化主要涉及 CPU、GPU、内存、磁盘 IO 四个方面。

```mermaid
flowchart TD
    A["场景性能优化"] --> B["CPU 优化"]
    A --> C["GPU 优化"]
    A --> D["内存优化"]
    A --> E["资源加载优化"]

    B --> B1["可见性剔除"]
    B --> B2["Draw Call 与批处理"]
    B --> B3["Actor、Tick、碰撞"]

    C --> C1["LOD 与 Nanite"]
    C --> C2["材质与 Overdraw"]
    C --> C3["光照、阴影、反射"]

    D --> D1["纹理与显存"]
    D --> D2["资源引用与生命周期"]
    D --> D3["资源复用"]

    E --> E1["World Partition"]
    E --> E2["异步加载与预加载"]
    E --> E3["PSO 预缓存"]
```

## 核心知识点及面试优先级

以下星级代表建议复习优先级。

| 优化技术 | 中文名称 | 主要优化对象 | 优先级 |
|---|---|---|---|
| Frustum Culling | 视锥剔除 | CPU、GPU | ★★★★★ |
| Occlusion Culling | 遮挡剔除 | CPU、GPU | ★★★★★ |
| Distance Culling | 距离剔除 | CPU、GPU | ★★★★★ |
| LOD | 多层次细节 | GPU | ★★★★★ |
| HLOD | 层次化细节模型 | CPU、GPU | ★★★★★ |
| ISM / HISM | 实例化渲染 | CPU | ★★★★★ |
| Mesh Merge | 网格合并 | CPU | ★★★★★ |
| World Partition | 世界分区 | 内存、CPU、IO | ★★★★★ |
| Texture Streaming | 纹理流送 | 显存、IO | ★★★★★ |
| Overdraw | 过度绘制 | GPU | ★★★★★ |
| Material Optimization | 材质优化 | GPU | ★★★★★ |
| Shadow Optimization | 阴影优化 | CPU、GPU | ★★★★★ |
| Nanite | 虚拟化几何体 | GPU、CPU | ★★★★★ |
| Lumen | 动态全局光照与反射 | GPU | ★★★★ |
| Landscape | 地形优化 | CPU、GPU | ★★★★ |
| Foliage | 植被优化 | CPU、GPU | ★★★★★ |
| PSO Precaching | 管线状态对象预缓存 | 卡顿 | ★★★★ |
| Collision Optimization | 碰撞优化 | CPU、内存 | ★★★★ |

---

# 二、首先定位性能瓶颈

这是实际项目中最重要的一步。

假设一个开放世界场景存在以下问题。

- 野外运行 60 FPS。
- 进入主城下降到 35 FPS。
- 进入森林下降到 40 FPS。
- 高速移动时偶尔卡顿。
- 第一次释放技能时卡顿。
- 长时间游玩后显存不足。

这些问题的原因可能完全不同，需要分别定位。

## 2.1 帧时间预算

性能分析时应该优先关注毫秒数（ms）。

\[
FrameTime=\frac{1000}{FPS}
\]

| 目标帧率 | 每帧时间预算 |
|---|---:|
| 30 FPS | 33.33 ms |
| 45 FPS | 22.22 ms |
| 60 FPS | 16.67 ms |
| 90 FPS | 11.11 ms |
| 120 FPS | 8.33 ms |
| 144 FPS | 6.94 ms |

假设一个项目要求稳定 60 FPS，那么游戏线程、渲染线程和 GPU 都需要满足对应的时间预算，还需要给战斗和突发负载预留余量。

## 2.2 UE5 常用性能分析命令

```cpp
// 查看帧率
stat fps

// 查看各线程耗时
stat unit

// 查看各线程耗时曲线
stat unitgraph

// 查看 GPU 各阶段耗时
stat gpu

// 查看渲染统计信息
stat scenerendering

// 查看可见性剔除相关信息
stat initviews

// 查看 RHI、Draw Call 等信息
stat rhi

// 查看游戏线程相关统计
stat game

// 查看纹理流送情况
stat streaming

// 查看内存使用情况
stat memory

// 输出详细内存报告
memreport -full

// GPU 性能分析（具体输出形式取决于引擎版本）
ProfileGPU
```

对于复杂的性能问题，还需要使用 Unreal Insights 分析线程执行、任务调度、资源加载和卡顿。`stat initviews` 尤其适合检查可见的网格分段数量和剔除效果。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/stat-commands-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

## 2.3 如何判断 CPU 瓶颈还是 GPU 瓶颈？

执行：

```cpp
stat unit
```

假设得到以下数据。

| 指标 | 耗时 | 含义 |
|---|---:|---|
| Frame | 25.0 ms | 整帧耗时 |
| Game | 6.2 ms | 游戏线程 |
| Draw | 9.5 ms | 渲染线程 |
| RHIT | 5.1 ms | RHI 线程 |
| GPU | 24.8 ms | GPU 执行时间 |

这种情况下明显优先排查 GPU。

由于各线程存在流水线并行，在稳定运行且没有额外限帧、同步等待等影响时，可以粗略理解为：

\[
T_{Frame}\approx\max(T_{Game},T_{Draw},T_{RHI},T_{GPU})
\]

不能直接把所有线程的耗时相加。

### 不同瓶颈的优化方向

| 瓶颈 | 可能原因 | 优化方向 |
|---|---|---|
| Game Thread 高 | Actor、Tick、AI、物理 | 降频、休眠、分区管理 |
| Render Thread 高 | 可见物体多、绘制命令多 | ISM、HLOD、剔除 |
| RHI Thread 高 | 绘制提交、状态切换 | 批处理、减少提交 |
| GPU 高 | 阴影、材质、光照、Overdraw | 分析具体渲染阶段 |
| 内存高 | 资源常驻、引用链过长 | 流送、软引用、卸载 |
| 偶发卡顿 | IO、GC、PSO、组件注册 | 异步加载、预缓存、分帧 |

### 快速验证 GPU 像素开销

```cpp
// 将内部渲染分辨率比例降低
r.ScreenPercentage 50
```

假设原本是 1920×1080，降低到 50% 后，内部渲染分辨率约为 960×540。

像素数量变为原来的：

\[
0.5\times0.5=25\%
\]

如果帧率大幅提升，说明对分辨率敏感的 GPU 开销很可能较高，例如：

- 像素着色器。
- 半透明叠加。
- 后处理。
- 屏幕空间反射。
- 部分光照计算。

如果帧率变化不明显，仍需检查 CPU、几何处理、阴影、显存带宽等问题。

**降低分辨率没有提升，也不能直接断定一定是 CPU 瓶颈。**

---

# 三、可见性剔除（Culling）★★★★★

场景优化最直接的方法，就是尽早排除没有必要参与渲染的物体。

假设一个城市中有 10 万个场景物体，玩家当前只能看到其中 2000 个。

如果所有物体都完整参与渲染，性能开销会非常大。

## 3.1 常见剔除方式

| 剔除方法 | 判断依据 | 典型应用 |
|---|---|---|
| Distance Culling | 与摄像机的距离 | 小石头、杂草 |
| Frustum Culling | 是否位于摄像机视锥内 | 摄像机背后的物体 |
| Occlusion Culling | 是否被其他物体遮挡 | 建筑背后的物体 |
| Precomputed Visibility | 预计算可见性数据 | 静态室内场景 |
| Back-Face Culling | 三角形朝向 | 背向摄像机的三角形 |

## 3.2 整体剔除流程

下面是便于理解的逻辑流程，具体执行顺序和并行方式会随渲染路径变化。

```mermaid
flowchart TD
    A["当前已加载的场景对象"] --> B{"是否超过绘制距离"}
    B -->|是| X["跳过当前视图的绘制"]
    B -->|否| C{"是否在视锥内"}
    C -->|否| X
    C -->|是| D{"是否被完全遮挡"}
    D -->|是| X
    D -->|否| E["选择 LOD 或几何细节"]
    E --> F["生成或选取绘制命令"]
    F --> G["GPU 渲染"]
```

注意，主摄像机不可见的物体，仍可能参与阴影、反射、场景捕获等其他渲染任务。

---

## 3.3 视锥剔除（Frustum Culling）

### ① 基本原理

摄像机可见空间由六个平面组成。

- Near Plane（近平面）
- Far Plane（远平面）
- Left Plane（左平面）
- Right Plane（右平面）
- Top Plane（上平面）
- Bottom Plane（下平面）

如果一个物体完全位于任意一个视锥平面的外侧，就可以将其剔除。

### ② 为什么使用包围盒？

一个模型可能拥有几十万个三角形。

如果逐个顶点判断是否位于视锥内，CPU 开销很高。

通常使用简单包围体进行快速判断。

| 包围体 | 中文名称 | 特点 |
|---|---|---|
| Bounding Sphere | 包围球 | 计算简单，可能比较宽松 |
| AABB | 轴对齐包围盒 | 判断较快，应用广泛 |
| OBB | 有向包围盒 | 更紧密，计算复杂 |

UE 的场景图元通常具有包围球和包围盒信息，可用于可见性判断。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/visibility-and-occlusion-culling-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

### ③ 数学原理

假设视锥平面方程为：

\[
Ax+By+Cz+D=0
\]

物体包围球中心为 \(P\)，半径为 \(R\)。

假设平面法线已经归一化，并且朝向视锥内部。

球心到平面的有符号距离：

\[
d=\vec N\cdot P+D
\]

判断条件：

| 条件 | 结果 |
|---|---|
| \(d<-R\) | 完全位于平面外侧 |
| \(-R\leq d\leq R\) | 与平面相交 |
| \(d>R\) | 完全位于平面内侧 |

### ④ C++ 原理示例

```cpp
// 教学示例：判断包围球是否可能位于视锥内
// 假设所有平面法线已归一化，并指向视锥内部
bool IsSphereVisible(
    const FVector& Center,
    double Radius,
    const TArray<FPlane>& FrustumPlanes)
{
    for (const FPlane& Plane : FrustumPlanes)
    {
        // 计算球心到平面的有符号距离
        const double Distance = Plane.PlaneDot(Center);

        // 在任意一个平面外侧即可剔除
        if (Distance < -Radius)
        {
            return false;
        }
    }

    // 可能可见，继续后续判断
    return true;
}
```

这是算法原理示例。实际 UE 场景渲染已经实现相关剔除，无须给每个 Actor 再写一套 Tick 判断。

### ⑤ 实际项目优化

假设一个大型建筑由以下部分组成。

- 一层大厅。
- 二层房间。
- 三层房间。
- 地下室。
- 外墙。
- 屋顶。

如果将整个建筑合并成一个巨大模型，只要其中一部分进入摄像机视锥，传统模型的整体包围盒就可能通过剔除。

这会导致不需要的几何体参与后续处理。

优化方案：

- 室内和室外模型分离。
- 不同楼层适当拆分。
- 按照房间或空间区域划分。
- 避免大量相距很远的物体合并到一个模型。
- 检查异常扩大的 Bounds（包围范围）。

这也是为什么**Mesh 合并并非越多越好**。

---

## 3.4 距离剔除（Distance Culling）

### ① 基本原理

当物体距离摄像机超过指定距离时，停止绘制该物体。

例如，一块很小的石头在 300 米之外可能只占一个像素，完全可以提前剔除。

### ② 不同物体设置不同距离

以下为示例配置，需要结合摄像机 FOV、分辨率、美术风格和目标设备调整。

| 场景物体 | 示例剔除距离 |
|---|---:|
| 地面碎石 | 30 m |
| 小型杂草 | 40 m |
| 花朵 | 50 m |
| 小型装饰物 | 80 m |
| 路边木箱 | 120 m |
| 路灯模型 | 200 m |
| 普通树木 | 500 m |
| 大型建筑 | 使用 HLOD |
| 远景山脉 | 远景代理或持续显示 |

### ③ UE5 如何实现？

#### 方法一：设置 Max Draw Distance

在静态网格组件的 Details 面板中设置：

```cpp
Rendering
    Desired Max Draw Distance
```

通过 C++ 设置：

```cpp
// UE 默认距离单位为厘米

// 超过 50 米停止绘制
MeshComponent->SetCullDistance(5000.0f);
```

#### 方法二：Cull Distance Volume（距离剔除体积）

可以根据物体包围范围的大小，统一设置不同的绘制距离。

例如：

| Size（尺寸） | Cull Distance（剔除距离） |
|---:|---:|
| 50 cm | 3000 cm |
| 100 cm | 5000 cm |
| 300 cm | 10000 cm |
| 1000 cm | 30000 cm |
| 5000 cm | 0 |

这里的 0 表示该匹配规则不设置距离剔除限制。引擎根据物体尺寸寻找匹配的配置，并非简单地对所有配置进行线性插值。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/visibility-and-occlusion-culling-reference-in-unreal-engine?utm_source=chatgpt.com)

### ④ 如何解决突然消失的问题？

距离剔除容易造成 Popping（突然出现或消失）。

常见解决方式：

- 提前切换低级 LOD。
- 使用 Dither（抖动渐隐）。
- 使用植被实例渐隐。
- 使用远景代理模型。
- 将切换位置安排在视觉不敏感区域。

例如，草的显示设置：

| 距离 | 表现 |
|---|---|
| 0～30 米 | 完整显示 |
| 30～40 米 | 逐渐淡出 |
| 超过 40 米 | 完全剔除 |

对于支持实例渐隐的传统植被材质，可以使用 `PerInstanceFadeAmount` 节点配合遮罩实现渐隐。

---

## 3.5 遮挡剔除（Occlusion Culling）

### ① 基本原理

假设摄像机前面有一栋大型建筑，建筑后面存在：

- 100 棵树。
- 200 个箱子。
- 50 个 NPC。
- 20 栋房屋。

它们虽然位于摄像机视锥内，但已经被前面的建筑完全遮挡。

可以利用遮挡剔除减少这些物体的渲染开销。

### ② 常用实现方法

| 方法 | 原理 | 特点 |
|---|---|---|
| Hardware Occlusion Query | 硬件遮挡查询 | GPU 判断包围体是否有可见采样 |
| HZB Occlusion | 层次化深度缓冲 | 批量进行保守遮挡测试 |
| Precomputed Visibility | 预计算可见性 | 离线计算特定区域的可见集合 |

### ③ Hardware Occlusion Query（硬件遮挡查询）

大致过程如下。

1. 利用已有深度缓冲。
2. 提交物体的简化包围体进行深度测试。
3. 统计通过深度测试的采样数量。
4. 如果没有采样通过，则判断物体被遮挡。
5. 在结果可用时用于后续可见性决策。

这里存在一个重要问题。

**CPU 如果立即等待 GPU 返回查询结果，就可能产生 CPU 和 GPU 同步阻塞。**

因此实际引擎通常使用延迟读取、历史可见性结果等机制来减少等待。

代价是摄像机快速转动时可能出现短暂的可见性延迟。

### ④ HZB（Hierarchical Z-Buffer，层次化深度缓冲）

这个技术与你之前学习的 Hi-Z 有直接关系。

将深度缓冲构建为不同分辨率的深度金字塔。

```mermaid
flowchart TD
    A["Mip 0 原始深度<br/>1920 × 1080"] --> B["Mip 1<br/>960 × 540"]
    B --> C["Mip 2<br/>480 × 270"]
    C --> D["Mip 3<br/>240 × 135"]
    D --> E["更低分辨率层级"]
```

测试时：

1. 将物体包围盒投影到屏幕空间。
2. 获取它在屏幕上的覆盖区域。
3. 根据区域大小选择合适的 Mip 层级。
4. 获取对应区域的保守深度信息。
5. 判断物体最近位置是否仍然被遮挡。
6. 如果能够确定完全被遮挡，则剔除。

普通 Z 和 Reversed-Z（反向深度）的深度大小关系不同，构建保守深度时使用的 Min、Max 操作也需要对应调整。

### ⑤ 遮挡剔除和 Early-Z 的区别

这是高频面试题。

| 对比项 | 遮挡剔除 | Early-Z |
|---|---|---|
| 判断粒度 | 物体、实例、几何簇等 | 片元或采样 |
| 判断时机 | 尽可能在完整绘制前 | 光栅化之后、像素着色之前 |
| 能否减少物体绘制 | 可以 | 通常不能 |
| 能否减少顶点处理 | 可以 | 通常不能 |
| 能否减少像素着色 | 可以 | 可以 |
| 判断依据 | 包围体、深度层级等 | 深度测试结果 |

两者可以同时使用。

### ⑥ 关卡设计也能优化遮挡

对于主城场景，可以采用：

- 弯曲街道。
- 高低错落的建筑。
- 城墙和山体遮挡。
- 分区的建筑群。
- 避免过长的无阻挡视线。
- 合理设计城门、走廊和转角。

例如两种城市设计。

| 场景设计 | 性能表现 |
|---|---|
| 一条 2 公里的直线大道 | 可能同时看到大量建筑 |
| 多段弯曲街道 | 建筑能够自然遮挡远处区域 |
| 巨大的开放广场 | 可见物体较多 |
| 分层、分区的城区 | 更容易控制可见集合 |

当然，开放世界中的飞行、滑翔、攀爬会使玩家获得俯视视角，需要专门测试高空情况下的性能。

---

# 四、LOD 多层次细节优化 ★★★★★

LOD（Level of Detail）根据物体的重要程度选择不同复杂度的模型。

## 4.1 基本原理

假设一棵树具有以下模型。

| LOD | 三角形数量 | 示例使用距离 |
|---|---:|---|
| LOD0 | 50,000 | 0～10 m |
| LOD1 | 20,000 | 10～30 m |
| LOD2 | 5,000 | 30～80 m |
| LOD3 | 500 | 80～150 m |
| Billboard | 2～数十个 | 150～300 m |
| Cull | 0 | 超过 300 m |

Billboard（公告板）使用朝向摄像机的面片模拟远处物体。

假设场景中有 1000 棵树。

全部使用 LOD0：

\[
1000\times50000=5000万
\]

使用 LOD 后：

| 数量 | LOD | 三角形数量 |
|---:|---|---:|
| 20 | LOD0 | 100 万 |
| 80 | LOD1 | 160 万 |
| 300 | LOD2 | 150 万 |
| 600 | LOD3 | 30 万 |
| 合计 | | 440 万 |

三角形数量减少了约 91.2%。

实际 GPU 耗时不会严格按照这个比例降低，因为还存在像素着色、材质、带宽等开销。

## 4.2 UE 如何决定切换 LOD？

UE 传统静态网格的自动 LOD 选择主要依据 Screen Size（屏幕占比）。

粗略理解为：

\[
ScreenSize\propto
\frac{R}{D\tan(FOV/2)}
\]

其中：

- \(R\) 为物体包围球半径。
- \(D\) 为摄像机到物体的距离。
- \(FOV\) 为摄像机视野角。

因此：

- 物体越大，越倾向于使用高精度 LOD。
- 摄像机越远，越倾向于使用低精度 LOD。
- 摄像机放大时，物体可能重新切换为高精度 LOD。

这也是为什么只按照固定距离选择 LOD 不够合理。

## 4.3 LOD 应该优化哪些内容？

很多人认为 LOD 只需要减少三角形数量，实际上还可以优化：

| 优化对象 | 高 LOD | 低 LOD |
|---|---|---|
| 三角形 | 高精度 | 大幅简化 |
| 材质槽 | 多个 | 减少或合并 |
| 材质计算 | 完整效果 | 简化着色 |
| 风吹动画 | 完整 | 简化或关闭 |
| 阴影 | 高质量 | 简化或关闭 |
| 小型附件 | 完整 | 移除 |
| 骨骼数量 | 完整 | 减少参与计算的骨骼 |

这些策略部分需要独立的资产配置和渲染设置，切换 LOD 不会自动完成所有优化。

---

# 五、HLOD 层次化细节模型 ★★★★★

HLOD（Hierarchical Level of Detail）是大型场景非常重要的优化技术。

## 5.1 为什么有了 LOD 还需要 HLOD？

假设远处有一栋建筑。

这栋建筑由以下部分组成：

- 100 个墙体模块。
- 80 个窗户。
- 30 个阳台。
- 50 个装饰物。
- 20 个管道。

合计 280 个物体。

即使所有物体都使用最低级 LOD，仍然可能存在大量独立组件、可见性判断和绘制命令。

HLOD 可以将这些物体生成更简单的整体代理。

```mermaid
flowchart TD
    A["近景完整建筑"] --> B["墙体 100 个"]
    A --> C["窗户 80 个"]
    A --> D["阳台 30 个"]
    A --> E["其他装饰 70 个"]
    B --> F["生成 HLOD 代理模型"]
    C --> F
    D --> F
    E --> F
    F --> G["远景使用少量模型与简化材质"]
```

## 5.2 优化效果举例

以下为假设数据。

| 指标 | 普通 LOD | HLOD |
|---|---:|---:|
| 场景组件 | 280 | 1 |
| 三角形 | 30 万 | 2 万 |
| 材质分段 | 400 | 2 |
| 包围体数量 | 280 | 1 |
| CPU 提交开销 | 较高 | 较低 |

## 5.3 UE5 World Partition 中的 HLOD

UE5 可以通过 HLOD Layer（HLOD 层）管理代理模型。

常见生成方式包括：

| 类型 | 中文含义 | 应用场景 |
|---|---|---|
| Instancing | 实例化 | 重复树木、重复建筑构件 |
| Merged Mesh | 合并网格 | 建筑群、工业设施 |
| Simplified Mesh | 合并并简化网格 | 远景城市、山体建筑 |

World Partition 的 HLOD 还可以在原始世界分区单元已经卸载时，继续提供远景视觉表现。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/world-partition-hierarchical-level-of-detail-in-unreal-engine?lang=de\&utm_source=chatgpt.com)

## 5.4 LOD 和 HLOD 的区别

| 对比项 | LOD | HLOD |
|---|---|---|
| 优化对象 | 单个模型 | 一组场景物体 |
| 主要目标 | 减少几何复杂度 | 减少场景对象和绘制开销 |
| 是否合并物体 | 通常不会 | 可以 |
| 是否减少 Draw Call | 不一定 | 通常可以 |
| 是否支持远景代理 | 单体模型 | 整体建筑或区域 |
| 典型对象 | 单棵树 | 一整片树林 |

### 实际项目中的组合方式

| 距离 | 场景表现 |
|---|---|
| 0～50 m | 完整建筑与交互物 |
| 50～150 m | 建筑低级 LOD |
| 150～500 m | 单栋建筑 HLOD |
| 500～1500 m | 建筑群 HLOD |
| 更远 | 城市天际线代理 |

---

# 六、Draw Call 与场景批处理优化 ★★★★★

这一部分与之前讲过的场景批处理直接相关。

## 6.1 为什么 Draw Call 太多会导致性能下降？

一个传统静态网格参与绘制时，可能涉及以下过程。

```mermaid
flowchart TD
    A["场景中的 MeshComponent"] --> B["FPrimitiveSceneProxy<br/>渲染线程代理"]
    B --> C["可见性判断"]
    C --> D["FMeshBatch<br/>网格绘制信息"]
    D --> E["FMeshDrawCommand<br/>网格绘制命令"]
    E --> F["RHI 提交绘制"]
    F --> G["GPU 执行"]
```

这里是简化的传统 Mesh 绘制路径，静态绘制命令可以预先缓存。

每次绘制可能涉及：

- 顶点缓冲绑定。
- 索引缓冲绑定。
- Shader 绑定。
- 纹理资源绑定。
- PSO 状态设置。
- 常量数据更新。
- 绘制命令提交。

大量小物体容易导致 CPU 渲染线程和 RHI 线程出现瓶颈。

UE 的 `FMeshDrawCommand` 保存绘制所需的状态，兼容的绘制命令可以通过动态实例化等方式进行合并。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/mesh-drawing-pipeline-in-unreal-engine?utm_source=chatgpt.com)

## 6.2 一个模型一定只有一个 Draw Call 吗？

不一定。

假设一个模型拥有 4 个实际绘制的材质分段。

- 木材。
- 金属。
- 玻璃。
- 布料。

传统渲染路径中，单个 Base Pass 就可能需要 4 次绘制。

此外还可能存在：

- Depth Prepass（深度预处理）。
- Shadow Depth（阴影深度）。
- Custom Depth（自定义深度）。
- 透明渲染。
- 其他视图和渲染任务。

因而模型数量不能直接等同于 Draw Call 数量。

---

## 6.3 ISM（Instanced Static Mesh，实例化静态网格）

适用于大量相同的模型。

例如场景中有：

- 1000 个相同木箱。
- 3000 个相同路灯。
- 5000 个相同石头。

普通渲染方式可能需要大量独立的绘制提交。

实例化方式允许大量物体共享网格和材质资源，并为每个实例提供不同的变换数据。

```mermaid
flowchart TD
    A["共享网格与材质"] --> B["实例化渲染"]
    C["实例 1 的位置旋转缩放"] --> B
    D["实例 2 的位置旋转缩放"] --> B
    E["其他实例数据"] --> B
    B --> F["批量向 GPU 提交"]
```

### C++ 示例

```cpp
#include "Components/InstancedStaticMeshComponent.h"

// 在 Actor 构造函数中创建组件
AStoneGroup::AStoneGroup()
{
    // 纯场景装饰物不需要逐帧更新
    PrimaryActorTick.bCanEverTick = false;

    StoneISM = CreateDefaultSubobject<
        UInstancedStaticMeshComponent>(
            TEXT("StoneISM"));

    SetRootComponent(StoneISM);

    // 静态物体
    StoneISM->SetMobility(EComponentMobility::Static);

    // 小型装饰石头不参与碰撞
    StoneISM->SetCollisionEnabled(
        ECollisionEnabled::NoCollision);

    // 关闭无必要的阴影
    StoneISM->SetCastShadow(false);

    // 30 米开始渐隐，50 米剔除
    // 渐隐需要相应材质和渲染路径支持
    StoneISM->SetCullDistances(3000, 5000);
}
```

批量添加实例。

```cpp
void AStoneGroup::BuildStones(
    const TArray<FTransform>& LocalTransforms)
{
    if (!StoneISM || LocalTransforms.IsEmpty())
    {
        return;
    }

    // 批量添加实例，使用组件局部空间
    StoneISM->AddInstances(
        LocalTransforms,
        false,  // 不需要返回实例索引
        false,  // 使用局部空间
        false   // 无碰撞装饰物无需更新导航
    );
}
```

示例假设已在头文件声明组件，并在构建前配置好静态网格。

实际项目应尽量在编辑器构建或适当的初始化阶段完成静态实例生成，避免运行时反复重建。

## 6.4 HISM（Hierarchical Instanced Static Mesh）

HISM 在实例化的基础上增加层次化空间结构。

例如 10000 棵树可以被划分到多个空间节点中。

```mermaid
flowchart TD
    A["10000 棵树"] --> B["区域 A"]
    A --> C["区域 B"]
    A --> D["区域 C"]
    B --> E["A1 可见"]
    B --> F["A2 不可见"]
    C --> G["整体不可见"]
    D --> H["部分可见"]
```

当一个空间节点完全不可见时，可以跳过该节点下的大量实例。

### ISM 和 HISM 的区别

| 对比项 | ISM | HISM |
|---|---|---|
| 实例化 | 支持 | 支持 |
| 静态层次结构 | 无 HISM 式层次树 | 有 |
| 实例频繁移动 | 相对适合 | 可能产生树更新成本 |
| 大量静态植被 | 需要测试 | 传统渲染下通常适合 |
| 每实例 LOD | 现代 UE5 支持 | 支持分层、分组处理 |
| 纯 Nanite 场景 | 通常优先 | 一般无需额外层次树 |

**面试注意：不能再简单回答 ISM 不支持每实例 LOD。**

现代 UE5 的 ISM 已支持每实例 LOD。Epic 也建议在纯 Nanite 场景中优先使用 ISM，因为 Nanite 已有自己的剔除和细节管理系统。[Epic Developer Community](https://dev.epicgames.com/documentation/es-mx/unreal-engine/instanced-static-mesh-component-in-unreal-engine?utm_source=chatgpt.com)

## 6.5 实例化能否使用不同颜色？

可以。

推荐使用：

- Per Instance Custom Data（每实例自定义数据）。
- Per Instance Random（每实例随机数）。
- 材质参数计算。

例如同一种树木，可以让每棵树具有不同的颜色、风吹幅度、湿润程度。

```cpp
// 为每个实例预留一个自定义浮点参数
// 应在添加实例前配置
TreeISM->SetNumCustomDataFloats(1);

// 设置第 5 个实例的颜色变化参数
TreeISM->SetCustomDataValue(
    5,      // 实例索引
    0,      // 自定义数据索引
    0.8f,   // 参数数值
    true    // 更新渲染状态
);
```

不建议为每个相同模型都创建独立的动态材质实例，这可能破坏绘制兼容性，并增加资源管理开销。

---

# 七、Mesh Merge 网格合并优化 ★★★★★

## 7.1 基本原理

将多个静态网格合并成一个网格。

例如一个房间中存在：

- 10 个墙体。
- 6 个地板。
- 8 个天花板。
- 20 个装饰物。

可以根据空间关系合并成少量模型。

同时通过材质烘焙、纹理图集等方式进一步减少材质分段。

## 7.2 网格合并的优缺点

| 优点 | 缺点 |
|---|---|
| 减少组件数量 | 剔除粒度变粗 |
| 减少绘制命令 | 包围盒变大 |
| 降低渲染线程开销 | 可能增加资源重复 |
| 减少状态切换 | 单独修改困难 |
| 降低对象管理成本 | 可能增加纹理和网格内存 |

## 7.3 哪些物体适合合并？

| 场景 | 推荐方法 |
|---|---|
| 1000 个相同石头 | ISM / HISM |
| 单个房间的静态装饰 | Mesh Merge |
| 大量相同路灯杆 | ISM |
| 远处建筑群 | HLOD |
| 可破坏木箱 | 独立 Actor 或按需实例转换 |
| 可以打开的门 | 独立组件或 Actor |
| 大量重复树木 | ISM / HISM |
| 不同楼层的建筑 | 分区域合并 |

核心原则是：

**优先合并空间接近、经常同时可见、材质兼容、生命周期一致的物体。**

---

# 八、材质优化（Material Optimization）★★★★★

材质决定了大量 GPU 着色计算的成本。

一个只有几百个三角形的模型，如果覆盖整个屏幕并使用复杂材质，也可能非常消耗性能。

## 8.1 材质性能主要受什么影响？

- Shader 指令数量。
- 纹理采样次数。
- 纹理缓存命中率。
- 屏幕覆盖面积。
- 动态分支。
- 材质混合模式。
- 顶点动画。
- 光照计算复杂度。
- 显存带宽。

可以粗略理解为：

\[
GPU成本\approx
着色次数\times单次着色成本
\]

## 8.2 减少纹理采样

假设一个石头材质使用：

| 纹理 | 作用 |
|---|---|
| BaseColor | 基础颜色 |
| Normal | 法线 |
| Roughness | 粗糙度 |
| Metallic | 金属度 |
| AO | 环境光遮蔽 |

原本需要 5 次独立采样。

可以将后三张纹理合并成一张 ORM 纹理。

| 通道 | 存储数据 |
|---|---|
| R | AO |
| G | Roughness |
| B | Metallic |

优化后：

```cpp
// 伪 HLSL 示例

// 一次采样获取三个材质参数
float3 ORM = TextureSample(ORMTexture, UV).rgb;

float AO        = ORM.r;
float Roughness = ORM.g;
float Metallic  = ORM.b;
```

由 5 次采样减少为 3 次。

注意：

- 数据纹理一般关闭 sRGB。
- 需要考虑纹理压缩格式。
- 不同数据的分辨率需求可能不同。
- 合并采样不会保证 GPU 时间按相同比例下降。

## 8.3 减少复杂材质运算

| 高开销操作 | 常见优化策略 |
|---|---|
| 多层材质混合 | 减少同时参与计算的层数 |
| 多次噪声计算 | 使用预计算噪声纹理 |
| 大量三角函数 | 简化或预计算 |
| 复杂视差效果 | 远距离关闭 |
| 多层细节法线 | 根据质量等级减少 |
| 大量动态分支 | 根据实际 Shader 分析调整 |
| 高复杂度 WPO | 降频、简化、距离关闭 |

## 8.4 将部分像素计算移动到顶点阶段

例如某些 UV 变换、颜色渐变可以在顶点着色器阶段完成，再通过插值传递给像素着色器。

UE 中可以考虑：

- Customized UVs。
- Vertex Interpolator。

假设模型具有 1000 个顶点，但覆盖了 50 万个像素。

如果某段计算适合通过顶点插值完成，就可能显著减少重复计算。

但需要注意：

- 插值可能引入误差。
- 非线性计算可能导致结果不同。
- 高密度模型不一定能获得明显收益。
- 插值器本身也占用资源。

## 8.5 材质实例优化

建议建立统一的 Master Material（主材质）。

```mermaid
flowchart TD
    A["M_Scene_Master<br/>场景主材质"] --> B["MI_Stone<br/>石头"]
    A --> C["MI_Wood<br/>木材"]
    A --> D["MI_Metal<br/>金属"]
    A --> E["MI_Brick<br/>砖墙"]
```

材质实例可以提高复用性和管理效率。

但需要注意：

**使用同一个主材质，并不保证一定能够合批。**

如果材质实例使用不同纹理、不同 Shader 资源绑定或不同静态开关，仍可能导致独立绘制。

另外，大量 Static Switch（静态开关）可能造成 Shader Permutation（着色器变体）膨胀。

---

# 九、Overdraw 过度绘制优化 ★★★★★

## 9.1 什么是 Overdraw？

同一个屏幕位置被重复绘制和着色。

例如摄像机前依次存在：

- 一层雾。
- 两层技能特效。
- 三层玻璃。
- 多层草叶。
- 地面。

这些物体可能导致同一个屏幕区域反复执行着色计算。

假设屏幕分辨率为：

\[
1920\times1080=2073600
\]

如果平均每个位置发生 5 次完整像素着色：

\[
2073600\times5=10368000
\]

每帧约有 1037 万次像素着色。

## 9.2 哪些材质最容易出现 Overdraw？

| 材质类型 | 中文 | 特点 |
|---|---|---|
| Opaque | 不透明 | 通常可以有效利用深度测试 |
| Masked | 遮罩 | 需要判断透明区域，存在额外成本 |
| Translucent | 半透明 | 多层叠加容易产生大量着色 |
| Additive | 加法混合 | 特效中常用，容易重复绘制 |

半透明物体通常需要与已有颜色进行混合，层数增加会显著提高渲染成本。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-transparency-in-unreal-engine-materials?application_version=5.9\&utm_source=chatgpt.com)

## 9.3 为什么草丛特别消耗性能？

假设一棵草由 6 个交叉面片组成。

这些面片上的纹理可能只有 20% 的区域真正是草叶。

剩余 80% 的区域虽然最终被透明遮罩裁掉，但仍可能需要执行部分像素计算和纹理采样。

当场景中有几十万棵草时，开销非常明显。

### 优化方案

- 减少面片的透明空白区域。
- 使用更贴合草叶轮廓的几何体。
- 降低草丛密度。
- 减少交叉面片数量。
- 设置合理的剔除距离。
- 简化远处草的材质。
- 避免所有草都使用复杂动态阴影。
- 降低远处风吹动画成本。

## 9.4 UE 常用调试视图

| 视图模式 | 作用 |
|---|---|
| Shader Complexity | 查看着色器复杂程度 |
| Quad Overdraw | 查看小三角形等导致的着色浪费 |
| Shader Complexity & Quads | 综合查看 |
| Light Complexity | 查看动态光照重叠 |
| Nanite Overdraw | 查看 Nanite 几何过度绘制 |

这些视图适合定位问题区域，最终优化收益仍应使用实际 GPU 耗时验证。

---

# 十、光照优化（Lighting Optimization）★★★★★

开放世界场景中，光源数量和影响范围非常重要。

## 10.1 UE 常见光源移动性

| 类型 | 中文 | 特点 |
|---|---|---|
| Static | 静态光 | 可使用预计算光照 |
| Stationary | 固定光 | 部分预计算，部分动态 |
| Movable | 可移动光 | 动态计算，灵活性高 |

具体性能取决于渲染路径以及是否启用了预计算光照、Lumen 等功能。

## 10.2 为什么大量点光源消耗性能？

假设一个主城夜景中存在 500 盏路灯。

如果每盏灯都：

- 使用大范围动态点光源。
- 开启动态阴影。
- 影响大量建筑和植被。
- 参与体积雾。

GPU 开销会非常高。

特别是多个光源影响范围大量重叠时，同一个屏幕区域可能需要计算多个光源的贡献。

## 10.3 光照优化方案

### ① 减少光源影响范围

通过设置：

```cpp
Attenuation Radius
```

即光源衰减半径。

将一个点光源的半径从 20 米降低到 10 米。

其理论影响球体体积减少为：

\[
\frac{10^3}{20^3}=\frac18
\]

虽然实际 GPU 成本不会严格降低到八分之一，但通常能够减少受影响的区域和物体数量。

### ② 使用自发光模拟远处灯光

例如：

- 远处建筑窗户。
- 夜景招牌。
- 城市路灯。
- 远景灯塔。

可以分级表现。

| 距离 | 光照策略 |
|---|---|
| 近距离 | 真实光源，必要时开启阴影 |
| 中距离 | 真实光源，关闭阴影 |
| 远距离 | 自发光材质 |
| 极远距离 | HLOD 烘焙表现 |

启用 Lumen 时，自发光材质还可能参与间接光照，需要注意高亮小面积自发光产生的噪声和成本。

### ③ 优先使用合适类型的光源

例如手电筒、路灯适合使用 Spotlight（聚光灯）。

点光源通常需要覆盖多个方向，而聚光灯可以限制光照和阴影区域。

### ④ 控制体积光

重点检查：

- Volumetric Fog（体积雾）。
- Volumetric Scattering Intensity（体积散射强度）。
- Cast Volumetric Shadow（投射体积阴影）。

不要让每一个装饰光源都参与高质量体积光计算。

---

# 十一、阴影优化（Shadow Optimization）★★★★★

阴影通常是大型户外场景中开销非常高的渲染任务。

## 11.1 为什么阴影消耗性能？

以 Shadow Map（阴影贴图）为例。

需要从光源视角绘制场景深度，再在光照阶段进行阴影判断。

```mermaid
flowchart TD
    A["场景几何体"] --> B["摄像机视角渲染"]
    A --> C["光源视角深度渲染"]
    C --> D["Shadow Map"]
    B --> E["光照计算"]
    D --> E
    E --> F["带阴影的最终画面"]
```

如果存在大量投射阴影的物体，就会增加：

- 阴影场景剔除。
- 阴影绘制提交。
- 顶点处理。
- 深度写入。
- 阴影采样和过滤。

## 11.2 优化阴影投射物体

| 物体 | 推荐策略 |
|---|---|
| 玩家角色 | 高质量动态阴影 |
| Boss | 高质量动态阴影 |
| 大型建筑 | 保留主要阴影 |
| 大型树木 | 按距离控制 |
| 小型杂草 | 远距离关闭 |
| 碎石 | 视效果关闭 |
| 小型装饰 | 关闭或简化 |
| 远景建筑 | 使用简化阴影方案 |

小石头关闭阴影：

```cpp
MeshComponent->SetCastShadow(false);
```

需要注意，关闭接收阴影和关闭投射阴影是不同概念。

`SetCastShadow(false)` 控制的是该组件是否投射阴影。

## 11.3 CSM 优化

CSM（Cascaded Shadow Maps，级联阴影贴图）将摄像机可见范围划分为多个区域。

| 级联 | 示例范围 | 精度 |
|---|---|---|
| Cascade 0 | 0～10 m | 很高 |
| Cascade 1 | 10～40 m | 高 |
| Cascade 2 | 40～100 m | 中 |
| Cascade 3 | 100～300 m | 低 |

优化方式：

- 减少级联数量。
- 降低动态阴影距离。
- 降低阴影贴图分辨率。
- 优化级联分布。
- 简化远距离阴影投射物。

---

## 11.4 UE5 Virtual Shadow Maps 优化

VSM（Virtual Shadow Maps，虚拟阴影贴图）是 UE5 重要的阴影方案。

### 工作原理

传统高分辨率阴影贴图可能需要分配大量连续空间。

VSM 将虚拟阴影贴图划分为很多 Page（页面），根据实际需要分配和更新物理页面。

同时可以缓存上一帧已经渲染的阴影页面。

```mermaid
flowchart TD
    A["当前视图需要阴影"] --> B["确定需要的虚拟页面"]
    B --> C{"缓存是否有效"}
    C -->|有效| D["复用阴影页面"]
    C -->|失效| E["重新渲染对应页面"]
    E --> F["更新缓存"]
    D --> G["阴影采样"]
    F --> G
```

### 为什么开启 VSM 后森林很卡？

可能是因为植被大量使用 WPO。

WPO（World Position Offset，世界位置偏移）通常用于：

- 树叶摆动。
- 草随风摇摆。
- 旗帜飘动。
- 建筑装饰动画。

这些顶点位置变化可能导致阴影缓存失效。

如果森林中有几十万棵草每帧都触发相关区域的阴影更新，VSM 的缓存收益就会显著下降。

Epic 文档也指出，光源移动、投影物体变动和渲染状态变化都可能造成阴影页面失效。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

### VSM 优化方案

1. 限制远距离植被的 WPO。
2. 减少小型植被的动态投影。
3. 避免无意义地修改静态组件的渲染状态。
4. 控制光源移动和旋转频率。
5. 检查异常扩大的模型包围盒。
6. 合理使用 Nanite 支持的投影几何体。
7. 检查阴影页面缓存失效情况。

调试时可以使用 Virtual Shadow Map 相关视图中的 Cached Page 和 Shadow Casters，定位频繁更新的区域。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/debugging-shadows-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

---

# 十二、Nanite 虚拟化几何体优化 ★★★★★

## 12.1 Nanite 解决什么问题？

传统模型需要人工制作多个 LOD。

Nanite 会将几何体组织成层次化的 Cluster（几何簇），根据屏幕误差、可见性等条件动态选择需要渲染的几何细节。

```mermaid
flowchart TD
    A["高精度原始模型"] --> B["划分几何簇 Cluster"]
    B --> C["构建层次化简化结构"]
    C --> D["运行时 GPU 可见性判断"]
    D --> E["选择合适几何细节"]
    E --> F["按需加载和光栅化"]
```

Nanite 支持细粒度几何体剔除和自动细节选择，并使用按需流送的网格数据。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/nanite-virtualized-geometry-in-unreal-engine?pubDate=20260322\&utm_source=chatgpt.com)

## 12.2 哪些模型适合使用 Nanite？

| 模型 | 推荐程度 |
|---|---|
| 高精度岩石 | 很适合 |
| 大型建筑 | 很适合 |
| 山体 | 很适合 |
| 雕像 | 很适合 |
| 高密度地形 | 适合评估 |
| 高精度树干 | 适合 |
| 密集树叶 | 需要专项测试 |
| 多层镂空草丛 | 需要谨慎评估 |
| 半透明玻璃 | 采用适合透明材质的渲染路径 |

## 12.3 开启 Nanite 后是否还需要优化？

仍然需要。

Nanite 无法自动解决以下所有问题：

- 复杂材质产生的像素着色成本。
- 大量重叠植被的 Overdraw。
- 动态阴影缓存失效。
- Lumen 光照与反射开销。
- Actor 和组件的 CPU 开销。
- 碰撞和 AI。
- 纹理显存。
- 资源加载。

尤其是树叶、草丛等 Aggregate Geometry（聚集几何体），由于存在大量孔洞和层叠，其简化和遮挡效果可能弱于连续实体表面。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/working-with-naniteenabled-content?utm_source=chatgpt.com)

## 12.4 开启 Nanite 后还需要 HLOD 吗？

需要根据场景情况决定。

| 技术 | 主要解决的问题 |
|---|---|
| Nanite | 几何细节选择和细粒度剔除 |
| HLOD | 大量场景对象和远景代理 |
| World Partition | 世界资源加载与卸载 |
| ISM | 重复实例及组件开销 |
| Texture Streaming | 纹理显存和流送 |

它们可以结合使用。

---

# 十三、Lumen 全局光照与反射优化 ★★★★

Lumen 主要负责动态全局光照和反射。

其成本主要与以下因素相关：

- 内部渲染分辨率。
- Lumen 场景更新。
- 光线追踪方式。
- 场景几何复杂度。
- 反射表面覆盖面积。
- 动态物体数量。
- 光照变化。

## 13.1 优化 Lumen Reflection

假设主城下雨后，整片道路都变得非常光滑。

此时：

- 地面 Roughness 降低。
- 需要高质量反射的像素增加。
- 反射追踪成本提高。

Lumen 会对低粗糙度表面执行专门的反射追踪，高粗糙度表面则可以使用来自全局光照的近似结果。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-performance-guide-for-unreal-engine?utm_source=chatgpt.com)

优化方案：

- 控制高质量反射区域。
- 避免所有材质都具有极低粗糙度。
- 降低不重要场景的反射质量。
- 根据设备性能使用 SSR 等替代方案。
- 调整 Max Roughness To Trace。

## 13.2 Lumen 常见质量配置

```cpp
// 全局光照质量
sg.GlobalIlluminationQuality 2

// 反射质量
sg.ReflectionQuality 2
```

具体对应效果取决于引擎版本、平台和项目的 Scalability 配置。

---

# 十四、植被优化（Foliage）★★★★★

开放世界项目中，森林、草原是非常容易出现性能问题的场景。

原因是植被可能同时涉及：

- 大量实例。
- 高几何复杂度。
- Masked 材质。
- 双面渲染。
- Overdraw。
- WPO 风吹动画。
- 动态阴影。
- 碰撞。
- 光照与反射。

## 14.1 植被分级策略

以下是示例方案。

| 距离 | 模型 | 风吹 | 阴影 | 碰撞 |
|---|---|---|---|---|
| 0～10 m | 高精度 | 完整 | 开启 | 重要物体开启 |
| 10～30 m | 中精度 | 简化 | 部分开启 | 按玩法需要 |
| 30～80 m | 低精度 | 简单 | 大幅减少 | 保留必要碰撞 |
| 80～200 m | 简化模型 | 关闭 | 关闭细节阴影 | 按玩法需要 |
| 更远 | HLOD 或远景代理 | 关闭 | 简化 | 由玩法系统决定 |

## 14.2 草地优化

### 错误做法

每根草都是一个独立的 Actor，并且：

- 单独 Tick。
- 单独碰撞。
- 单独材质实例。
- 单独更新风吹效果。

### 推荐做法

- Foliage Tool 批量布置。
- Landscape Grass 管理草地。
- ISM / HISM 实例化。
- 材质统一计算风吹动画。
- 使用实例参数控制颜色差异。
- 通过距离和质量等级控制密度。

```cpp
// 植被密度比例
foliage.DensityScale 0.7

// Landscape Grass 密度
grass.DensityScale 0.7
```

需要相应植被类型和系统支持密度缩放。

## 14.3 玩家与草的交互如何优化？

例如玩家走进草丛，草向两边倒伏。

如果每根草都与玩家进行碰撞检测，会消耗大量 CPU。

可以将玩家位置传入 MPC（Material Parameter Collection，材质参数集合）。

```cpp
// 将玩家位置传递给材质参数集合
UKismetMaterialLibrary::SetVectorParameterValue(
    GetWorld(),
    GrassMPC,
    TEXT("PlayerPosition"),
    FLinearColor(
        PlayerLocation.X,
        PlayerLocation.Y,
        PlayerLocation.Z,
        1.0f
    )
);
```

材质中根据草的位置和玩家位置计算偏移。

\[
Dir=Normalize(GrassPos-PlayerPos)
\]

\[
Weight=1-Saturate\left(\frac{Distance}{Radius}\right)
\]

\[
Offset=Dir\times Weight\times Strength
\]

最终将偏移传递给 WPO。

这样可以减少 CPU 逐草处理的开销。

多人或持续踩踏效果还可以使用局部 Render Target（渲染目标纹理）记录交互区域，但需要额外评估 GPU 和阴影成本。

---

# 十五、地形优化（Landscape）★★★★

大型开放世界中的 Landscape 通常包含：

- 高度图。
- 多层地表材质。
- 地形组件。
- 地形碰撞。
- 草地生成。
- 虚拟纹理。

## 15.1 Landscape Component 大小

地形组件大小存在取舍。

| 小组件 | 大组件 |
|---|---|
| 剔除更精确 | 剔除粒度较粗 |
| 组件数量多 | 组件数量少 |
| CPU 管理成本高 | CPU 管理成本低 |
| LOD 调整更加细致 | LOD 调整粒度较粗 |

传统 Landscape 渲染中，每个 Component 会产生渲染线程处理成本，每个 Section 也会产生绘制开销。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/landscape-technical-guide-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

## 15.2 地形材质优化

假设地形包含：

- 草地。
- 泥土。
- 岩石。
- 沙地。
- 积雪。
- 水渍。
- 苔藓。
- 道路。

如果同一地形组件同时使用大量复杂图层，可能造成大量纹理采样和混合计算。

优化方式：

- 限制单个地形组件实际使用的混合层数。
- 合并 ORM 纹理。
- 远处关闭细节法线。
- 简化远距离地表材质。
- 使用距离分层的纹理采样策略。
- 评估 Runtime Virtual Texture。

## 15.3 RVT（Runtime Virtual Texture，运行时虚拟纹理）

RVT 可以将部分场景材质结果写入虚拟纹理，并在后续材质中采样。

常见应用：

- 地形与岩石颜色融合。
- 道路与地形融合。
- 地表静态复杂材质缓存。
- 地形信息共享。

优点是可以减少部分重复材质计算。

代价包括：

- 虚拟纹理物理页面占用。
- 页面生成与更新。
- 缓存失效。
- 动态变化频繁时的额外开销。

---

# 十六、World Partition 世界分区优化 ★★★★★

这是开放世界场景优化的核心技术之一。

## 16.1 为什么需要世界分区？

假设游戏地图大小为：

\[
16km\times16km=256km^2
\]

场景中拥有：

- 数百万个场景物体。
- 数十万棵树。
- 大量建筑和地形。
- 不同城市和副本区域。

如果启动游戏时全部加载，会导致：

- 启动时间长。
- 内存不足。
- 组件注册开销高。
- GC 压力大。
- 场景管理成本高。

World Partition 将世界划分为可独立流送的 Cell（单元），根据 Streaming Source（流送源）动态加载和卸载。

```mermaid
flowchart TD
    A["玩家位置与其他流送源"] --> B["确定需要的世界分区"]
    B --> C["近处区域加载并激活"]
    B --> D["即将进入的区域提前加载"]
    B --> E["远处区域卸载"]
    E --> F["通过 HLOD 保留远景"]
    C --> G["完整模型、碰撞和玩法"]
```

## 16.2 关键参数

| 参数 | 含义 |
|---|---|
| Cell Size | 分区单元尺寸 |
| Loading Range | 加载范围 |
| Streaming Source | 流送源 |
| Runtime Grid | 运行时网格 |
| Is Spatially Loaded | 是否按照空间关系加载 |
| Data Layer | 数据层 |
| HLOD Layer | 远景代理层 |

## 16.3 Cell Size 越小越好吗？

不一定。

| 小 Cell | 大 Cell |
|---|---|
| 加载更精确 | 可能加载无关区域 |
| 单次加载数据少 | 单次加载数据多 |
| 加载卸载次数多 | 加载卸载次数少 |
| 管理开销较高 | 管理开销较低 |
| 容易频繁切换 | 可能产生大规模注册峰值 |

需要根据实际场景密度、玩家移动速度和 IO 性能确定。

例如：

- 主城密度高，可以考虑更细的空间划分。
- 普通野外区域，可以考虑较大的单元。
- 高速飞行区域，需要考虑提前加载。

## 16.4 高速移动如何避免加载不及时？

例如玩家乘坐高速载具或者进行空中滑翔。

玩家移动速度为：

\[
V=40m/s
\]

实测资源加载、反序列化、组件注册等过程需要：

\[
T=2s
\]

那么提前加载的安全距离至少需要考虑：

\[
D=V\times T=80m
\]

再加入额外安全余量：

\[
D_{Preload}=V\times T_{Load}+Margin
\]

实际项目应该参考较差情况下的加载耗时，例如 P95、P99，并考虑玩家转向以及瞬时加速。

### 可以采用的方案

- 在玩家前进方向设置额外流送源。
- 根据移动速度动态调整预加载范围。
- 使用 HLOD 保证远景表现。
- 提前加载关键碰撞和地形。
- 分帧处理场景组件注册。
- 优先加载玩家即将经过的区域。

## 16.5 传送时如何避免掉到地图下面？

传送流程可以设计为：

```mermaid
sequenceDiagram
    participant P as 玩家
    participant M as 传送管理器
    participant W as 世界分区
    participant S as 目标场景

    P->>M: 请求传送
    M->>W: 在目标位置创建流送源
    W->>S: 加载并激活目标区域
    S-->>M: 报告加载状态
    M->>S: 检查地面碰撞和玩法就绪
    S-->>M: 确认就绪
    M->>P: 执行传送并恢复控制
    M->>W: 移除临时流送源
```

Epic 官方也给出了先在传送目标位置激活流送源、完成加载后再执行传送的使用方式。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/world-partition-in-unreal-engine?lang=es-MX\&utm_source=chatgpt.com)

## 16.6 为什么使用 World Partition 后内存仍然很高？

可能原因：

- 大量 Actor 未启用空间加载。
- Loading Range 设置过大。
- 存在多个大范围 Streaming Source。
- Data Layer 使用不合理。
- HLOD 资源过大。
- 跨区域硬引用。
- 全局管理器长期持有资源。
- 资源卸载后仍有其他对象引用。

特别需要注意跨区域 Actor 的引用。World Partition 可能将互相引用的对象捆绑到一起加载，从而影响原本设计的流送粒度。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/world-partition-in-unreal-engine?lang=es-MX\&utm_source=chatgpt.com)

---

# 十七、纹理与显存优化 ★★★★★

## 17.1 纹理为什么占用大量显存？

假设一张 4096×4096 的 RGBA8 未压缩纹理。

每个像素占 4 字节。

\[
4096\times4096\times4=64MiB
\]

如果包含完整 Mipmap（多级渐远纹理）：

\[
64\times\frac43\approx85.33MiB
\]

| 分辨率 | RGBA8 基础层 | 包含完整 Mipmap |
|---|---:|---:|
| 512×512 | 1 MiB | 1.33 MiB |
| 1024×1024 | 4 MiB | 5.33 MiB |
| 2048×2048 | 16 MiB | 21.33 MiB |
| 4096×4096 | 64 MiB | 85.33 MiB |
| 8192×8192 | 256 MiB | 341.33 MiB |

实际游戏通常使用 GPU 压缩纹理，显存开销会有明显差异。

例如 4K BC7 纹理的基础层约为 16 MiB。

## 17.2 为什么纹理降低一级能显著减少内存？

从 4K 降到 2K：

\[
\frac{2048^2}{4096^2}=\frac14
\]

在相同压缩格式下，尺寸降低一级，基础层理论内存减少 75%。

因此，检查不必要的高分辨率纹理通常非常有效。

## 17.3 Texture Streaming（纹理流送）

根据物体屏幕覆盖范围等信息，动态决定纹理需要加载到哪个 Mip。

| 距离 | 可能需要的纹理层级 |
|---|---|
| 近距离 | 4096×4096 |
| 中距离 | 2048×2048 |
| 远距离 | 512×512 |
| 极远距离 | 128×128 |

这些尺寸仅用于说明原理。

常用命令：

```cpp
// 查看纹理流送状态
stat streaming

// 设置纹理流送池预算，单位 MB
// 仅为调试示例
r.Streaming.PoolSize 2048
```

重点查看：

- Streaming Pool。
- Required Pool。
- Wanted Mips。
- NonStreaming Mips。
- 内存是否持续超出预算。

UE 官方提供了 `stat streaming` 对纹理流送的资源需求、内存使用及更新时间进行分析。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/texture-streaming-metrics-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 出现 Texture Streaming Pool Over Budget 怎么办？

不建议直接无限增大 PoolSize。

应该依次排查：

1. 是否存在大量不必要的 4K、8K 纹理。
2. 是否大量设置 Never Stream。
3. 是否有资源被意外常驻。
4. 纹理压缩格式是否合理。
5. 纹理流送数据是否正确。
6. 场景加载范围是否过大。
7. 目标设备是否还有真实显存余量。

---

# 十八、CPU 场景逻辑优化 ★★★★★

场景性能还包括大量与渲染无关的 CPU 开销。

即使 GPU 完全没有压力，CPU 仍然可能因为场景对象过多而掉帧。

## 18.1 减少 Actor 和 Component 数量

假设一个场景包含 10000 个装饰物。

如果每个装饰物都是独立 Actor，可能产生：

- UObject 管理成本。
- Actor 生命周期成本。
- Component 注册成本。
- Transform 更新。
- Tick 调度。
- GC 扫描。
- 内存占用。

可以根据需求进行替换。

| 对象 | 推荐方案 |
|---|---|
| 大量石头 | ISM |
| 草丛 | Foliage |
| 普通建筑模块 | 静态网格组件或实例化 |
| 可交互宝箱 | Actor |
| 可破坏物体 | 按需激活 Actor |
| 远景建筑 | HLOD |

## 18.2 关闭无意义 Tick

```cpp
ADecorationActor::ADecorationActor()
{
    // 静态装饰物不需要 Tick
    PrimaryActorTick.bCanEverTick = false;
}
```

降低更新频率：

```cpp
// 每 0.2 秒执行一次 Tick
SetActorTickInterval(0.2f);
```

根据状态开启或者关闭：

```cpp
SetActorTickEnabled(false);

SetActorTickEnabled(true);
```

注意，关闭 Actor Tick 不会自动关闭其所有组件的独立 Tick。

## 18.3 场景逻辑 LOD

逻辑也可以根据重要程度进行分级。

例如 500 个城市 NPC。

| 距离 | AI | 动画 | 移动 |
|---|---|---|---|
| 0～20 m | 完整行为树 | 完整动画 | 正常移动 |
| 20～50 m | 降低决策频率 | 降低更新频率 | 简化 |
| 50～100 m | 简化状态机 | 单一循环动画 | 路径模拟 |
| 更远 | 数据模拟 | 关闭 | 数据模拟 |

UE 中可以考虑：

- Significance Manager（重要性管理器）。
- Animation Budget Allocator（动画预算分配器）。
- Mass Entity（大规模实体系统）。
- 自定义空间管理器。

### 面试注意

判断重要程度不能只依靠摄像机距离。

例如摄像机背后的 Boss 正在释放攻击，即使玩家看不到它，也需要保证攻击、碰撞和网络逻辑正常执行。

---

# 十九、场景碰撞优化 ★★★★

## 19.1 简单碰撞和复杂碰撞

| 类型 | 中文 | 特点 |
|---|---|---|
| Simple Collision | 简单碰撞 | 球体、盒体、胶囊体、凸包 |
| Complex Collision | 复杂碰撞 | 使用三角网格进行精细查询 |

常见原则：

- 普通建筑使用简单碰撞组合。
- 树干使用胶囊体或凸包。
- 石块使用简化凸包。
- 草叶通常关闭碰撞。
- 精确射线检测按需使用复杂碰撞。
- 不需要物理模拟的对象关闭模拟。

## 19.2 碰撞模式

```cpp
// 不参与碰撞
Mesh->SetCollisionEnabled(
    ECollisionEnabled::NoCollision);

// 只参与查询，例如射线检测
Mesh->SetCollisionEnabled(
    ECollisionEnabled::QueryOnly);

// 只参与物理模拟相关碰撞
Mesh->SetCollisionEnabled(
    ECollisionEnabled::PhysicsOnly);

// 同时参与查询和物理
Mesh->SetCollisionEnabled(
    ECollisionEnabled::QueryAndPhysics);
```

### 其他优化

- 关闭无用的 Generate Overlap Events。
- 优化 Collision Channel（碰撞通道）。
- 避免大量动态碰撞体频繁移动。
- 减少每帧全场景射线检测。
- 使用空间查询筛选附近交互物。
- 控制动态导航网格更新范围。

**渲染剔除与碰撞关闭是两个独立问题。**

一个物体即使完全不可见，仍可能参与碰撞查询。

---

# 二十、场景加载卡顿优化 ★★★★★

## 20.1 为什么已经异步加载了，仍然会卡顿？

异步加载只能将一部分资源加载工作放到后台执行。

一个场景从磁盘加载到最终显示，大致涉及：

```mermaid
flowchart TD
    A["磁盘 IO"] --> B["解压与反序列化"]
    B --> C["对象创建与资源初始化"]
    C --> D["Actor 和组件注册"]
    D --> E["创建物理与渲染状态"]
    E --> F["GPU 资源准备和 PSO"]
    F --> G["场景正常显示"]
```

不同步骤可能分布在异步加载线程、工作线程、游戏线程和渲染线程中。

其中部分操作仍然需要在指定线程完成。

例如：

- Actor 初始化。
- 部分 PostLoad。
- RegisterComponent。
- 创建物理状态。
- 创建渲染代理。
- BeginPlay。
- PSO 编译或创建。

UE 也提供了关卡流送期间的 Actor 注册时间预算等相关配置。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/UStreamingSettings/ConsoleVariable?application_version=5.5\&utm_source=chatgpt.com)

## 20.2 分帧注册

假设一次进入主城需要激活 5000 个对象。

每个对象平均初始化需要 0.02 ms。

\[
5000\times0.02=100ms
\]

如果集中在一帧完成，就可能出现严重卡顿。

假设每帧处理 100 个对象：

\[
100\times0.02=2ms
\]

总共需要 50 帧完成。

### C++ 时间预算示例

```cpp
void USceneManager::ProcessPendingObjects()
{
    // 本帧最多分配 2 毫秒给场景初始化
    constexpr double BudgetMs = 2.0;

    const double StartTime = FPlatformTime::Seconds();

    TWeakObjectPtr<AActor> PendingActor;

    while (PendingActors.Dequeue(PendingActor))
    {
        // 对象可能已经被卸载或销毁
        if (AActor* Actor = PendingActor.Get())
        {
            // 自定义初始化逻辑
            InitializeSceneActor(Actor);
        }

        // 计算本帧消耗的时间
        const double ElapsedMs =
            (FPlatformTime::Seconds() - StartTime) * 1000.0;

        // 超出预算，剩余对象留到下一帧
        if (ElapsedMs >= BudgetMs)
        {
            break;
        }
    }
}
```

这是自定义场景初始化队列的示例，单个任务本身仍然需要足够小，否则一次任务就可能超过预算。

实际项目应优先处理：

1. 地面和关键碰撞。
2. 玩家附近场景。
3. 关键敌人和交互物。
4. 普通场景模型。
5. 远处装饰和细节。

## 20.3 PSO 卡顿优化

PSO（Pipeline State Object，管线状态对象）包含绘制时所需的多种管线状态，例如：

- Vertex Shader。
- Pixel Shader。
- Blend State。
- Rasterizer State。
- Depth Stencil State。
- Render Target Format。

当某种材质、特效或者渲染状态组合第一次出现时，如果对应 PSO 尚未准备好，就可能产生卡顿。

优化方式：

- PSO Precaching（PSO 预缓存）。
- Bundled PSO Cache（打包 PSO 缓存）。
- 加载界面期间预编译。
- 减少无意义的 Shader 变体。
- 提前加载即将出现的场景和技能资源。

UE 的 PSO Precaching 支持自动收集并异步编译可能需要的 PSO。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine?utm_source=chatgpt.com)

---

# 二十一、实际项目综合优化案例

## 案例一：开放世界主城掉帧

假设要求稳定 60 FPS。

进入主城后只有 35 FPS。

### 第一步：分析线程

| 指标 | 优化前 |
|---|---:|
| Game Thread | 12 ms |
| Render Thread | 26 ms |
| RHI Thread | 19 ms |
| GPU | 21 ms |
| Frame | 28.5 ms |

首先排查渲染线程，同时 GPU 也超过了预算。

### 第二步：检查场景

发现：

- 大量独立建筑零件。
- 5000 个独立路灯 Actor。
- 远处建筑没有 HLOD。
- 室内物体在室外仍然大量参与渲染。
- 材质分段过多。
- 大量动态点光源开启阴影。

### 第三步：制定优化方案

| 问题 | 优化方案 |
|---|---|
| 重复建筑零件 | ISM 实例化 |
| 独立路灯 | 灯杆实例化，光源按需管理 |
| 远景建筑 | HLOD |
| 房间装饰 | 分区域合并 |
| 大量小物体 | Cull Distance Volume |
| 材质分段多 | 合并材质与纹理复用 |
| 夜景光源多 | 距离分级与自发光 |
| 阴影成本高 | 减少非关键投影物 |

### 第四步：验证

以下为模拟优化目标，非实测数据。

| 指标 | 优化前 | 优化后目标 |
|---|---:|---:|
| 可见组件数 | 18000 | 4500 |
| Draw Call | 8500 | 2500 |
| Render Thread | 26 ms | 10 ms |
| GPU | 21 ms | 14 ms |
| Frame | 28.5 ms | 15.5 ms |
| FPS | 35 | 64.5 |

---

## 案例二：进入森林后 GPU 耗时暴涨

### 性能数据

| GPU 阶段 | 耗时 |
|---|---:|
| Shadow Depths | 9 ms |
| Base Pass | 6 ms |
| Lumen | 4 ms |
| Translucency | 2 ms |
| 其他 | 5 ms |

优先检查阴影和 Base Pass。

### 发现问题

- 草地全部开启动态阴影。
- 大量植被 WPO 持续执行。
- VSM 页面频繁失效。
- 草叶面片透明区域过大。
- 草地绘制距离达到 300 米。
- 远处树叶仍使用高复杂度材质。

### 优化方案

- 限制草的绘制距离。
- 远距离关闭 WPO。
- 减少草叶透明空白区域。
- 降低非关键植被密度。
- 关闭远距离小型植被投影。
- 按目标设备评估 Nanite 与传统 LOD。
- 检查 VSM 缓存失效。

---

## 案例三：高速移动进入新区域时卡顿

表现：

- 平时稳定 60 FPS。
- 高速移动时偶尔出现 100 ms 卡顿。
- 返回已经访问过的区域时明显改善。

重点检查：

| 可能原因 | 排查方式 |
|---|---|
| 资源首次加载 | Unreal Insights 加载时间线 |
| 同步加载 | 检查 LoadObject、LoadSynchronous 等调用 |
| 大量组件注册 | 检查 AddToWorld、RegisterComponent |
| PSO 首次创建 | 检查 PSO 相关事件与日志 |
| 纹理流送不足 | stat streaming |
| GC 峰值 | Insights 的 GC 事件 |
| 世界分区范围不足 | 检查流送源和加载范围 |

优先优化加载过程中的耗时峰值，并检查 P95、P99 帧时间。

---

# 二十二、移动端场景优化重点

如果是类似《鸣潮》的多平台项目，需要特别关注移动端 GPU 性能、内存带宽和持续发热。

| 优化内容 | PC / 主机 | 移动端 |
|---|---|---|
| 三角形数量 | 根据平台使用 Nanite 等技术 | 更严格控制 |
| 材质复杂度 | 可以使用较复杂材质 | 尽量简化 |
| Overdraw | 重要 | 非常重要 |
| 动态光源 | 根据预算控制 | 严格控制影响范围 |
| 动态阴影 | VSM、CSM 等 | 简化阴影方案 |
| 全局光照 | Lumen 等 | 优先评估低成本方案 |
| 后处理 | 根据画质分级 | 控制全屏 Pass |
| 纹理 | BC 系列等 | 根据设备使用 ASTC 等 |
| 分辨率 | TSR、动态分辨率等 | 动态分辨率与画质分级 |
| 持续性能 | GPU 和 CPU 预算 | 额外关注温度、功耗 |

许多移动 GPU 使用基于分块的渲染架构，移动端的渲染路径选择还需要考虑片上存储、带宽和目标设备特性。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-mobile-deferred-shading-mode-in-unreal-engine?utm_source=chatgpt.com)

移动端测试不能只测试刚进入游戏的 1 分钟，还应该测试持续运行 15～30 分钟之后的稳定性能。

---

# 二十三、UE5 场景优化高频面试题及答案

## 1. 一个开放世界场景非常卡，你会如何优化？★★★★★

**参考回答：**

首先在目标设备的打包版本中使用 `stat unit` 和 Unreal Insights 定位瓶颈。

- 如果是游戏线程，分析 Actor、Tick、AI、动画和碰撞。
- 如果是渲染线程，分析可见组件、绘制命令、材质分段和 Draw Call。
- 如果是 GPU，分析 Base Pass、阴影、Lumen、透明和后处理。
- 如果是内存问题，检查纹理、世界分区和资源引用。
- 如果是偶发卡顿，检查异步加载、组件注册、GC 和 PSO。

定位完成后再使用距离剔除、遮挡剔除、LOD、HLOD、ISM、材质简化等针对性方案，并在相同场景下进行优化前后的数据对比。

---

## 2. Draw Call 越少越好吗？★★★★★

不一定。

减少 Draw Call 可以降低 CPU 提交开销，但是过度合并模型可能导致：

- 包围盒过大。
- 剔除效率下降。
- 不可见几何体增加。
- 材质纹理过大。
- 资源加载粒度变粗。
- GPU 开销增加。

应该同时衡量 CPU 提交成本、GPU 绘制成本和内存开销。

---

## 3. 为什么将整个城市合并成一个模型反而可能更卡？★★★★★

因为传统网格合并后，整个城市可能共用一个很大的包围盒。

只要其中一部分可见，就难以按照原来的单体模型粒度进行剔除。

此外还可能导致：

- 远近模型无法独立选择传统 LOD。
- 资源无法按区域独立加载。
- 大量不必要的几何体参与渲染。
- 内存峰值增加。

因此更适合按街区、建筑、房间和可见性关系进行合并，远处使用 HLOD。

---

## 4. LOD、HLOD、ISM、Nanite 有什么区别？★★★★★

| 技术 | 核心作用 |
|---|---|
| LOD | 降低单个模型的复杂度 |
| HLOD | 将大量场景物体替换为远景代理 |
| ISM | 批量渲染重复网格实例 |
| HISM | 在实例化基础上增加层次空间管理 |
| Nanite | 自动管理几何细节与几何簇剔除 |

这些技术分别解决不同层面的性能问题，可以组合使用。

---

## 5. 为什么场景中有大量相同模型，却没有自动合批？★★★★★

可能原因：

- 使用了不同材质实例和资源绑定。
- 使用了不同静态材质开关。
- 网格资源不同。
- LOD 或材质分段不同。
- 渲染状态不同。
- 不满足当前渲染路径的动态实例化条件。
- 每个物体存在独立的绘制参数。

可以通过 ISM、HISM、统一材质、每实例自定义数据等方案提高批处理效率。

---

## 6. 视锥剔除、遮挡剔除、Early-Z 有什么区别？★★★★★

- 视锥剔除判断物体是否位于摄像机可见空间内。
- 遮挡剔除判断物体是否被其他几何体完全遮挡。
- Early-Z 在像素着色之前利用深度测试减少无效片元着色。

三者分别在不同粒度和阶段减少工作量。

---

## 7. 为什么三角形数量已经很少，GPU 仍然很高？★★★★★

可能存在：

- 材质像素着色器过于复杂。
- 半透明 Overdraw。
- 高分辨率后处理。
- 大量动态光源。
- 高质量动态阴影。
- Lumen 全局光照和反射。
- 显存带宽瓶颈。
- 多次 Scene Capture。

GPU 性能受到几何处理、像素着色、光照、带宽和计算任务共同影响。

---

## 8. 为什么大量草丛会导致性能下降？★★★★★

主要原因：

- 大量实例和几何体。
- Masked 材质产生额外遮罩测试。
- 双面渲染。
- 多层面片产生 Overdraw。
- 风吹 WPO 增加顶点处理。
- VSM 阴影缓存频繁失效。
- 碰撞和组件管理成本。

可以通过实例化、密度控制、距离剔除、优化草叶轮廓、简化远处材质和减少投影等方式优化。

---

## 9. 开启 Nanite 后，为什么还需要 ISM？★★★★★

Nanite 主要解决几何细节管理和几何簇剔除。

如果场景中存在大量独立 Actor 和组件，它们仍然可能产生：

- UObject 管理成本。
- 组件注册成本。
- Transform 更新成本。
- 场景代理管理成本。
- 内存开销。

ISM 能够减少重复场景物体的管理开销，因此两者可以结合。

---

## 10. World Partition 和 HLOD 有什么区别？★★★★★

World Partition 负责决定世界中的哪些区域应该加载、激活或卸载。

HLOD 负责在远距离使用简化代理表现大量场景对象。

例如玩家距离城市 2 公里时，可以卸载城市中的原始建筑和装饰物，同时通过 HLOD 保留城市天际线。

---

## 11. 为什么资源已经不可见了，内存却没有下降？★★★★★

因为以下几个状态是独立的。

| 状态 | 作用 |
|---|---|
| Hidden | 隐藏显示 |
| Culled | 当前视图跳过绘制 |
| Tick Disabled | 停止逐帧更新 |
| Collision Disabled | 停止相关碰撞 |
| Unloaded | 卸载相应场景或资源 |
| Garbage Collected | 回收无有效引用的 UObject |

隐藏、剔除通常不会自动释放物体所引用的网格和纹理资源。

还需要检查资源引用关系、流送状态和资源生命周期。

---

## 12. 为什么异步加载仍然会导致游戏卡顿？★★★★★

异步 IO 和反序列化只是加载流程的一部分。

最终可能还需要进行：

- UObject 初始化。
- Actor 生命周期处理。
- Component 注册。
- 物理状态创建。
- 渲染代理创建。
- GPU 资源初始化。
- PSO 编译。

应该通过提前加载、分帧处理、限制单帧注册预算和 PSO 预缓存等手段优化。

---

## 13. 为什么开启 VSM 后，树木和草地会特别卡？★★★★★

因为 VSM 依赖阴影页面缓存来减少重复渲染。

大量树叶和草地使用 WPO 风吹动画时，可能造成相关页面持续失效，导致阴影每帧重新绘制。

优化重点包括限制 WPO 距离、减少远处动态投影、检查包围盒和阴影缓存失效区域。

---

## 14. 如何设计一个拥有十万棵树的开放世界森林？★★★★★

**参考回答：**

我会将森林划分为多个空间区域，通过 World Partition 管理加载范围。

对于重复树木，使用 ISM 或 HISM 管理实例，根据目标平台选择 Nanite 或传统 LOD。

植被材质使用实例自定义数据实现颜色和形态变化，避免创建大量独立动态材质实例。

近处保留完整风吹、阴影和必要碰撞，中远距离逐步简化材质、动画及阴影，极远距离使用 HLOD 或远景代理。

同时重点分析植被 Overdraw、WPO、VSM 缓存、纹理显存和组件注册成本。

---

## 15. 如何保证开放世界场景进入战斗后仍然稳定 60 帧？★★★★★

首先需要为战斗预留性能预算。

假设整帧目标为 16.67 ms，以下为一个示例 GPU 预算。

| 模块 | GPU 预算 |
|---|---:|
| 场景基础渲染 | 4.0 ms |
| 场景光照与阴影 | 3.0 ms |
| 全局光照与反射 | 2.0 ms |
| 角色渲染 | 2.0 ms |
| 战斗技能特效 | 2.5 ms |
| 后处理与 UI | 1.5 ms |
| 预留余量 | 1.67 ms |
| 合计 | 16.67 ms |

这个预算需要结合实际硬件和 GPU 并行执行情况调整。

进入战斗后可以动态调整：

- 远处场景细节。
- 非关键 NPC 更新频率。
- 远处植被密度。
- 非关键阴影质量。
- 环境装饰特效。
- 内部渲染分辨率。

优先保证角色动作、Boss 技能预警、命中反馈和战斗交互的视觉质量。

---

# 二十四、最终总结

对于 UE5 中高级游戏客户端岗位，建议优先掌握以下五个层面的场景优化。

| 层面 | 核心优化技术 |
|---|---|
| 减少加载 | World Partition、异步加载、软引用 |
| 减少可见对象 | 视锥剔除、遮挡剔除、距离剔除 |
| 减少绘制提交 | ISM、HISM、Mesh Merge、HLOD |
| 降低单次绘制成本 | LOD、Nanite、材质、光照、阴影 |
| 降低运行和加载峰值 | Tick 分级、碰撞优化、纹理流送、PSO 预缓存 |

**面试时最重要的是讲清楚每种技术优化了哪个阶段、为什么能优化、可能带来什么副作用，以及如何通过性能工具验证收益。**

例如，面试官问如何优化一个拥有数十万物体的开放世界，能够从世界分区、可见性、绘制提交、GPU 着色、资源生命周期以及战斗预算这几个方面完整回答，就能体现出对整个游戏运行流程的理解。
