# UE5 卡顿的性能优化详解

在 UE5 游戏客户端开发中，尤其是《鸣潮》这类开放世界、多人战斗、高速移动的动作游戏，**卡顿优化（Hitch Optimization）** 是非常重要的性能优化专项，也是中高级客户端开发岗位常见的面试方向。

相比普通的 CPU、GPU 性能优化，卡顿优化更加关注**单帧耗时的突然增加、帧时间的稳定性以及玩家操作的连续性**。

例如：

- 第一次释放角色大招时突然卡顿。
- 第一次遇到某种怪物时卡顿。
- 高速移动进入新区域时卡顿。
- 每隔几十秒出现一次卡顿。
- 大量怪物同时死亡时卡顿。
- 打开背包、角色界面时卡顿。
- 游戏运行半小时之后越来越卡。
- FPS 显示 60，但是画面依然不流畅。

这些现象背后的原因可能完全不同。

下面结合 UE5 引擎底层、动作游戏实际业务、C++ 代码以及高频面试题进行讲解。涉及的性能数据均为教学示例，不代表具体商业游戏的实测结果。

---

# 一、卡顿优化知识体系

## 1.1 常见卡顿原因汇总

| 卡顿类型 | 常见原因 | 核心优化方案 | 面试重点 |
|---|---|---|---|
| 资源加载卡顿 | 同步加载资源 | 异步加载、资源预加载 | ★★★★★ |
| PSO 编译卡顿 | 首次创建图形管线 | PSO 预缓存 | ★★★★★ |
| GC 卡顿 | 大量 UObject 垃圾回收 | 对象池、减少临时对象、增量 GC | ★★★★★ |
| Actor 创建卡顿 | 大量 SpawnActor | 对象池、分帧创建 | ★★★★★ |
| 场景加载卡顿 | 地图切块加载、组件注册 | 异步流送、分帧初始化 | ★★★★★ |
| CPU 逻辑卡顿 | 单帧执行大量逻辑 | 分帧、多线程、错峰执行 | ★★★★★ |
| 线程同步卡顿 | 主线程等待其他线程 | 减少同步点、优化任务依赖 | ★★★★★ |
| GPU 卡顿 | 特效、透明物体、阴影突增 | 特效分级、降低峰值负载 | ★★★★★ |
| 内存卡顿 | 频繁分配、扩容、换页 | 内存复用、控制内存峰值 | ★★★★★ |
| 动画卡顿 | 大量角色同时更新骨骼 | 动画并行、动画预算 | ★★★★ |
| UI 卡顿 | 大量 Widget 创建和布局重建 | 虚拟列表、缓存、分帧创建 | ★★★★ |
| IO 卡顿 | 文件读取、解压、存档 | 异步 IO、后台处理 | ★★★★ |
| 网络卡顿 | 数据包堆积、集中处理、位置纠正 | 控制处理峰值、网络平滑 | ★★★★ |
| 帧节奏卡顿 | 帧呈现间隔不均匀 | Frame Pacing、合理锁帧 | ★★★★ |
| 移动端卡顿 | 发热降频、内存压力 | 动态画质、持续性能控制 | ★★★★ |

星级表示建议的面试复习优先级，并非实际面试统计数据。

---

# 二、卡顿的本质是什么

## 2.1 FPS 与 Frame Time

首先需要理解两个概念。

| 名词 | 中文解释 |
|---|---|
| FPS（Frames Per Second） | 每秒生成的帧数 |
| Frame Time | 单帧耗时 |
| Frame Budget | 单帧时间预算 |
| Hitch | 突发性长帧、明显卡顿 |
| Stutter | 画面不连续、抖动感 |
| Frame Pacing | 帧间隔控制、帧节奏 |
| Frame Spike | 帧耗时尖峰 |

帧率和平均帧耗时之间的关系为：

\[
FPS=\frac{1000}{平均帧耗时(ms)}
\]

不同目标帧率对应的时间预算如下。

| 目标帧率 | 单帧预算 |
|---:|---:|
| 30 FPS | 33.33 ms |
| 45 FPS | 22.22 ms |
| 60 FPS | 16.67 ms |
| 90 FPS | 11.11 ms |
| 120 FPS | 8.33 ms |
| 144 FPS | 6.94 ms |

假设我们的动作游戏目标是 60 FPS。

那么在稳定运行时，每隔约 16.67 ms 就需要完成并呈现一帧。

---

## 2.2 持续掉帧和瞬间卡顿的区别

假设有以下三组帧耗时。

| 帧编号 | 正常运行 | 持续掉帧 | 瞬间卡顿 |
|---|---:|---:|---:|
| 第1帧 | 16 ms | 25 ms | 16 ms |
| 第2帧 | 16 ms | 25 ms | 16 ms |
| 第3帧 | 16 ms | 26 ms | 16 ms |
| 第4帧 | 16 ms | 25 ms | **100 ms** |
| 第5帧 | 16 ms | 25 ms | 16 ms |
| 第6帧 | 16 ms | 26 ms | 16 ms |
| 第7帧 | 16 ms | 25 ms | 16 ms |
| 第8帧 | 16 ms | 25 ms | 16 ms |

```mermaid
xychart-beta
    title "三种情况下的单帧耗时"
    x-axis "帧编号" [1,2,3,4,5,6,7,8]
    y-axis "耗时（ms）" 0 --> 110
    line [16,16,16,16,16,16,16,16]
    line [25,25,26,25,25,26,25,25]
    line [16,16,16,100,16,16,16,16]
```

图中的三条曲线分别对应正常运行、持续掉帧和瞬间卡顿。

### 持续掉帧

每一帧都需要约 25 ms。

\[
FPS=\frac{1000}{25}=40
\]

通常说明某个模块长期超过性能预算。

例如：

- 场景面数过多。
- Draw Call 过多。
- AI 数量过多。
- GPU 光照计算过于复杂。
- 每帧 Tick 逻辑过重。

### 瞬间卡顿

大部分帧正常，某一帧突然需要 100 ms。

这一帧相当于占用了约 6 个正常帧的时间。

常见原因包括：

- 同步加载一个大型资源。
- 执行一次垃圾回收。
- 首次创建某个 PSO。
- 同时生成大量怪物。
- 主线程等待异步任务完成。

**持续掉帧重点优化长期负载，瞬间卡顿重点优化峰值负载和阻塞等待。**

---

## 2.3 为什么平均 FPS 很高，游戏依然卡顿？

假设一段游戏过程中：

- 599 帧耗时约 16.67 ms。
- 1 帧耗时 100 ms。

平均帧率依然约为 59.5 FPS。

但是玩家能够明显感受到那一次 100 ms 的停顿。

因此商业项目中通常需要关注以下指标。

| 指标 | 中文解释 | 作用 |
|---|---|---|
| Average FPS | 平均帧率 | 衡量整体性能 |
| Max Frame Time | 最大帧耗时 | 找到最严重的卡顿 |
| P95 Frame Time | 95% 帧耗时不超过该值 | 衡量整体稳定性 |
| P99 Frame Time | 99% 帧耗时不超过该值 | 衡量长帧情况 |
| P99.9 Frame Time | 99.9% 帧耗时不超过该值 | 捕捉低频卡顿 |
| 1% Low FPS | 最慢一部分帧对应的帧率指标 | 衡量低帧体验 |
| Hitch Count | 卡顿次数 | 衡量卡顿频率 |
| Frame Time Variance | 帧时间方差 | 衡量帧间波动 |

注意，1% Low FPS 在不同工具中的统计方法可能不同。

### 项目中如何制定卡顿标准？

以目标 60 FPS 为例，可以制定一套测试标准。

| 单帧耗时 | 性能表现 |
|---|---|
| ≤16.67 ms | 达到目标预算 |
| 16.67～25 ms | 轻微超出预算 |
| 25～33.33 ms | 明显波动 |
| 33.33～50 ms | 可能出现明显卡顿 |
| 50～100 ms | 严重长帧 |
| >100 ms | 非常明显的停顿 |

实际阈值需要结合设备、刷新率、游戏类型和项目要求制定。

---

# 三、UE5 一帧的执行流程与卡顿原理

★★★★★

要理解 UE5 为什么发生卡顿，必须知道一帧涉及哪些线程。

## 3.1 UE5 核心线程

| 线程 | 中文名称 | 主要工作 |
|---|---|---|
| Game Thread | 游戏线程、主线程 | 游戏逻辑、Actor、AI、技能、部分动画和物理 |
| Render Thread | 渲染线程 | 场景渲染组织、可见性处理、生成渲染命令 |
| RHI Thread | 渲染硬件接口线程 | 转换并提交底层图形 API 命令 |
| GPU | 图形处理器 | 顶点处理、光栅化、光照、后处理 |
| Worker Thread | 工作线程 | 并行任务、动画求值、异步计算 |
| Async Loading Thread | 异步加载线程 | 资源包加载、部分反序列化与对象处理 |
| IO Dispatcher | IO 调度系统 | 调度资源读取请求 |

简化后的执行关系如下。

```mermaid
flowchart TD
    A[玩家输入] --> B[游戏线程 Game Thread]
    B --> C[游戏逻辑与战斗计算]
    C --> D[渲染线程 Render Thread]
    D --> E[RHI线程]
    E --> F[GPU执行]
    F --> G[Present 画面呈现]

    B --> H[Worker工作线程]
    H --> C

    I[异步资源加载] --> J[资源初始化]
    J --> B
```

这个图展示的是主要的数据依赖关系。

UE5 实际采用流水线并行执行，不同线程可以同时处理不同帧的工作。游戏线程处理第 N+1 帧时，渲染线程可能仍在处理第 N 帧。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/parallel-rendering-overview-for-unreal-engine?utm_source=chatgpt.com)

---

## 3.2 为什么各个线程的耗时不能直接相加？

假设某一段稳定运行期间，各线程耗时如下。

| 线程 | 耗时 |
|---|---:|
| Game Thread | 8 ms |
| Render Thread | 10 ms |
| RHI Thread | 4 ms |
| GPU | 14 ms |

简单相加得到 36 ms，并不能代表实际稳定帧耗时。

由于多个线程之间存在流水线并行，在没有额外严重同步阻塞的情况下，可以粗略理解为：

\[
T_{Frame}\approx\max(T_{Game},T_{Render},T_{RHI},T_{GPU})
\]

即约 14 ms。

这个公式适合初步分析稳定吞吐量。具体某一帧的卡顿仍然需要分析线程依赖、等待时间、任务调度以及画面呈现过程。

---

## 3.3 主线程耗时高，一定是游戏逻辑太重吗？

**不一定，这是面试中非常容易被追问的问题。**

假设 Unreal Insights 抓到一帧 80 ms。

| Game Thread 中的事件 | 耗时 |
|---|---:|
| 输入处理 | 1 ms |
| 角色移动 | 2 ms |
| 技能逻辑 | 3 ms |
| AI 更新 | 3 ms |
| 其他逻辑 | 1 ms |
| 等待渲染线程 | **70 ms** |
| 总耗时 | 80 ms |

虽然主线程显示 80 ms，但自身实际执行逻辑只用了 10 ms。

继续分析发现：

```mermaid
flowchart TD
    A[游戏线程耗时80ms] --> B[实际逻辑执行10ms]
    A --> C[等待渲染线程70ms]
    C --> D[渲染线程等待RHI]
    D --> E[RHI等待图形管线创建]
    E --> F[首次创建PSO耗时过长]
```

真正需要优化的是图形管线创建过程。

这就涉及一个非常重要的概念。

### Critical Path（关键路径）

指决定某一帧何时能够完成的任务依赖链。

如果一个后台任务执行了 100 ms，但是当前帧完全不依赖它，那么它可能不会造成当前帧卡顿。

反过来，一个只执行了 10 ms 的任务，如果主线程必须等待它完成，也可能导致帧时间超出预算。

**卡顿分析的核心就是找到关键路径上真正耗时的操作。**

---

# 四、如何定位 UE5 卡顿

★★★★★

这是实际工作和面试中最重要的部分。

## 4.1 常用性能分析工具

| 工具或命令 | 主要用途 |
|---|---|
| `stat fps` | 查看实时帧率 |
| `stat unit` | 查看主要线程耗时 |
| `stat unitgraph` | 查看帧耗时变化曲线 |
| `stat game` | 查看游戏线程各模块耗时 |
| `stat gpu` | 查看 GPU 各渲染阶段耗时 |
| `stat scenerendering` | 查看场景渲染开销 |
| `stat rhi` | 查看 RHI 资源与渲染统计 |
| `stat memory` | 查看内存统计 |
| `stat streaming` | 查看纹理流送情况 |
| `stat dumphitches` | 将超过阈值的卡顿信息输出到日志 |
| `stat PSOPrecache` | 查看 PSO 预缓存统计 |
| `ProfileGPU` | 分析单帧 GPU 开销 |
| `MemReport -full` | 输出详细内存报告 |
| Unreal Insights | 分析 CPU、GPU、任务和资源加载时间线 |
| Memory Insights | 分析内存分配、释放和生命周期 |

其中重点掌握：

> `stat unit` + `stat unitgraph` + Unreal Insights

部分命令和统计项受 UE 版本、构建配置、平台及 RHI 支持情况影响。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/stat-commands-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

---

## 4.2 使用 stat unit 初步定位

在控制台输入：

```cpp
stat unit
stat unitgraph
```

可能看到以下数据。

| Frame | Game | Draw | RHIT | GPU |
|---:|---:|---:|---:|---:|
| 65 ms | 63 ms | 8 ms | 5 ms | 12 ms |

初步判断游戏线程存在耗时尖峰。

重点排查：

- 同步加载。
- GC。
- SpawnActor。
- AI 和技能逻辑。
- 线程等待。
- 大量对象初始化。

再看另外一种情况。

| Frame | Game | Draw | RHIT | GPU |
|---:|---:|---:|---:|---:|
| 55 ms | 10 ms | 12 ms | 8 ms | 53 ms |

重点排查 GPU。

- 大量透明特效。
- 动态阴影。
- 屏幕后处理。
- 大范围粒子。
- 屏幕分辨率。
- 资源上传或显存压力。

需要注意，`stat unit` 更适合快速判断方向。对于偶发性的单帧尖峰，需要使用 Unreal Insights 记录完整时间线。

---

## 4.3 使用 Unreal Insights 抓取卡顿

Unreal Insights 是 UE5 中定位卡顿非常重要的工具。

建议优先使用目标设备上的 Development 打包版本进行分析。

启动参数示例：

```text
MyGame.exe -trace=default,task,loadtime,file,AssetLoadTime -statnamedevents
```

各个参数的作用如下。

| 参数 | 中文解释 |
|---|---|
| `default` | 默认追踪通道，通常包含 CPU、GPU、帧和书签等 |
| `task` | 追踪任务执行和依赖关系 |
| `loadtime` | 追踪资源包加载 |
| `file` | 追踪文件读写活动 |
| `AssetLoadTime` | 获取更详细的资源序列化计时信息 |
| `-statnamedevents` | 启用更多具名性能事件 |

也可以在运行过程中使用控制台录制。

```text
Trace.File CombatHitch.utrace default,task,loadtime,file,AssetLoadTime
```

复现卡顿后执行：

```text
Trace.Stop
```

随后使用 Unreal Insights 打开生成的 `.utrace` 文件。追踪通道和录制方式可以参考 Epic 的官方说明。[Epic Developer Community](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/unreal-insights-reference-in-unreal-engine-5?utm_source=chatgpt.com)

### 实际分析步骤

```mermaid
flowchart TD
    A[记录性能数据] --> B[复现卡顿场景]
    B --> C[Frames中找到长帧]
    C --> D[放大长帧及前后时间线]
    D --> E{主要耗时在哪里}
    E --> F[游戏线程]
    E --> G[渲染或RHI线程]
    E --> H[GPU]
    E --> I[线程等待]
    F --> J[展开函数调用层级]
    G --> J
    H --> K[分析GPU渲染阶段]
    I --> L[追踪任务依赖与阻塞源]
    J --> M[修改并重新测试]
    K --> M
    L --> M
```

### 分析时重点关注哪些函数？

| 函数或事件 | 可能的原因 |
|---|---|
| `LoadPackage` | 加载资源包 |
| `FlushAsyncLoading` | 等待异步资源加载完成 |
| `StaticLoadObject` | 同步加载对象 |
| `CollectGarbageInternal` | 垃圾回收 |
| `UWorld::SpawnActor` | 创建 Actor |
| `RegisterComponentWithWorld` | 组件注册 |
| `UWorld::AddToWorld` | 将流送关卡加入世界 |
| `WaitUntilTasksComplete` | 等待任务完成 |
| `FlushRenderingCommands` | 等待渲染命令处理完成 |
| `FFrameEndSync::Sync` | 帧末线程同步 |
| `CreateGraphicsPipelineState` | 创建图形管线 |
| `Present` | 提交画面、等待呈现或驱动处理 |

具体名称可能随着 UE5 版本和追踪配置变化。

### 必须理解 Inclusive Time 和 Exclusive Time

| 名称 | 中文解释 |
|---|---|
| Inclusive Time | 包含所有子函数的总耗时 |
| Exclusive Time | 扣除已记录子函数后的自身耗时 |

例如：

| 函数 | Inclusive | Exclusive |
|---|---:|---:|
| ActivateAbility | 60 ms | 2 ms |
| PlaySkillEffect | 55 ms | 3 ms |
| LoadSkillAsset | 50 ms | 50 ms |

三个函数存在嵌套调用关系。

真正应该优先检查的是 `LoadSkillAsset`，同时还要检查它内部是否存在尚未细分的等待过程。

---

## 4.4 C++ 自定义性能埋点

实际项目中，UE 自带的性能事件可能无法直接定位到具体业务逻辑。

可以手动添加性能埋点。

```cpp
#include "ProfilingDebugging/CpuProfilerTrace.h"
#include "ProfilingDebugging/MiscTrace.h"

void UCombatComponent::ExecuteSkill(int32 SkillID)
{
    // 记录整个技能执行函数的耗时
    TRACE_CPUPROFILER_EVENT_SCOPE(Combat_ExecuteSkill);

    // 为技能开始添加时间线标记
    TRACE_BOOKMARK(TEXT("SkillStart ID=%d"), SkillID);

    {
        // 检查技能释放条件
        TRACE_CPUPROFILER_EVENT_SCOPE(Combat_CheckCondition);

        CheckSkillCondition(SkillID);
    }

    {
        // 加载或获取技能资源
        TRACE_CPUPROFILER_EVENT_SCOPE(Combat_GetSkillAsset);

        GetSkillAsset(SkillID);
    }

    {
        // 创建技能特效
        TRACE_CPUPROFILER_EVENT_SCOPE(Combat_CreateEffect);

        CreateSkillEffect(SkillID);
    }

    {
        // 执行攻击判定
        TRACE_CPUPROFILER_EVENT_SCOPE(Combat_HitDetection);

        ExecuteHitDetection(SkillID);
    }
}
```

这样就可以在 Unreal Insights 中直接看到每个业务阶段的耗时。

`TRACE_CPUPROFILER_EVENT_SCOPE` 适合记录代码作用域，`TRACE_BOOKMARK` 适合标记技能释放、Boss 转阶段等低频关键事件。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/developer-guide-to-tracing-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 五、资源同步加载导致的卡顿

★★★★★

这是动作游戏非常常见的卡顿原因。

## 5.1 为什么同步加载会卡顿？

假设玩家第一次释放一个角色大招。

大招可能需要使用以下资源：

- 动画蒙太奇 AnimMontage。
- Niagara 粒子特效。
- 技能音效。
- 材质 Material。
- 纹理 Texture。
- 镜头震动 CameraShake。
- 技能生成物蓝图。
- GameplayCue 表现资源。

如果直到玩家按下技能键才加载这些资源，就可能发生严重卡顿。

```mermaid
flowchart TD
    A[玩家按下大招键] --> B[ActivateAbility]
    B --> C[发现技能资源未加载]
    C --> D[同步读取资源包]
    D --> E[资源解压与反序列化]
    E --> F[创建UObject]
    F --> G[PostLoad及资源初始化]
    G --> H[播放技能]
```

在同步加载过程中，游戏线程可能需要等待相关工作完成。

例如：

| 操作 | 示例耗时 |
|---|---:|
| 游戏正常逻辑 | 8 ms |
| 文件读取等待 | 15 ms |
| 资源解压 | 8 ms |
| 反序列化 | 10 ms |
| 对象初始化 | 12 ms |
| 其他串行工作 | 7 ms |
| 合计 | **60 ms** |

如果这些工作都处于同一条串行关键路径，就会出现明显卡顿。

---

## 5.2 容易导致卡顿的同步加载代码

```cpp
// 资源配置
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> SkillMontage;
```

```cpp
void UCombatComponent::PlaySkill()
{
    // 资源尚未加载时，可能阻塞当前线程
    UAnimMontage* Montage =
        SkillMontage.LoadSynchronous();

    if (Montage)
    {
        AnimInstance->Montage_Play(Montage);
    }
}
```

其他常见同步加载方法：

```cpp
LoadObject<>()

LoadClass<>()

StaticLoadObject()

LoadPackage()

TryLoad()

LoadSynchronous()

RequestSyncLoad()
```

### 面试重点

**使用软引用就一定不会卡顿吗？**

不一定。

软引用只解决资源的引用和加载时机问题。

```cpp
TSoftObjectPtr<UTexture2D> Texture;
```

如果调用：

```cpp
Texture.LoadSynchronous();
```

依然可能发生同步加载卡顿。Epic 官方文档也明确说明，同步加载资源可能长时间阻塞游戏线程。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/asynchronous-asset-loading-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 5.3 优化方案一：异步加载

使用 `FStreamableManager`。

```cpp
// 软引用，只记录资源路径
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> SkillMontage;

// 保存加载完成后的资源强引用，防止被GC回收
UPROPERTY(Transient)
TObjectPtr<UAnimMontage> LoadedMontage;

// 保存异步加载句柄
TSharedPtr<FStreamableHandle> LoadHandle;
```

```cpp
#include "Engine/AssetManager.h"
#include "Engine/StreamableManager.h"

void UCombatComponent::PreloadSkill()
{
    // 没有配置资源
    if (SkillMontage.IsNull())
    {
        return;
    }

    // 已经加载或正在请求
    if (LoadedMontage || LoadHandle.IsValid())
    {
        return;
    }

    FStreamableManager& Manager =
        UAssetManager::GetStreamableManager();

    // 提交异步加载任务
    LoadHandle = Manager.RequestAsyncLoad(
        SkillMontage.ToSoftObjectPath(),
        FStreamableDelegate::CreateUObject(
            this,
            &UCombatComponent::OnSkillLoaded
        )
    );
}
```

```cpp
void UCombatComponent::OnSkillLoaded()
{
    // 获取已经加载完成的资源
    LoadedMontage = SkillMontage.Get();

    // 资源由UPROPERTY强引用持有
    LoadHandle.Reset();

    if (!LoadedMontage)
    {
        UE_LOG(LogTemp, Warning,
            TEXT("技能动画加载失败"));
    }
}
```

技能播放时：

```cpp
void UCombatComponent::PlaySkill()
{
    // 只使用已经就绪的资源
    if (LoadedMontage && AnimInstance)
    {
        AnimInstance->Montage_Play(LoadedMontage);
    }
}
```

这里演示的是加载与播放逻辑的分离。正式项目还需要处理切换角色、请求取消、资源加载失败和旧请求回调等情况。

---

## 5.4 优化方案二：资源预加载

对于动作游戏，异步加载的时机非常重要。

如果玩家已经按下大招键，才开始异步加载，虽然可能避免主线程阻塞，但技能也可能延迟播放。

因此通常需要提前准备资源。

| 游戏阶段 | 推荐预加载资源 |
|---|---|
| 登录界面 | 基础 UI、公用资源 |
| 进入主城 | 主城角色、场景资源、通用特效 |
| 角色加入队伍 | 角色模型、基础动作、常用技能 |
| 进入战斗区域 | 怪物、受击表现、战斗 UI |
| 接近 Boss | Boss 技能、特效、动画 |
| Boss 转阶段前 | 下一阶段技能与场景表现 |
| 副本加载界面 | 本次关卡高概率使用的资源 |

例如 Boss 拥有三个阶段。

```mermaid
flowchart TD
    A[进入Boss区域] --> B[加载第一阶段资源]
    B --> C[第一阶段战斗]
    C --> D[提前异步加载第二阶段资源]
    D --> E[第二阶段战斗]
    E --> F[提前异步加载第三阶段资源]
    F --> G[第三阶段战斗]
    G --> H[战斗结束释放不再使用的资源]
```

实际还需要考虑玩家爆发伤害过高、快速跳阶段等情况，避免资源尚未准备完成就发生状态切换。

---

## 5.5 为什么已经异步加载，仍然会卡顿？

★★★★★

这是非常高频的进阶面试题。

因为资源加载涉及多个阶段。

| 加载阶段 | 可能产生的开销 |
|---|---|
| 文件 IO | 磁盘读取 |
| 解压 | CPU 计算 |
| Deserialize | 反序列化 |
| UObject 创建 | 对象初始化 |
| PostLoad | 加载后的初始化 |
| Component Register | 组件注册 |
| Render Resource Init | 渲染资源初始化 |
| GPU Upload | GPU 资源上传 |
| PSO 创建 | 图形管线初始化 |
| 加载完成回调 | 业务逻辑执行 |

具体阶段的执行线程与资源类型、引擎版本及线程安全能力有关，部分工作仍然需要游戏线程或渲染线程参与。

例如异步加载完成后：

```cpp
void UMonsterManager::OnMonsterLoaded()
{
    // 虽然资源异步加载完成了
    // 但是这里仍然可能在同一帧创建100个怪物
    for (int32 i = 0; i < 100; ++i)
    {
        GetWorld()->SpawnActor<AMonster>(
            MonsterClass,
            SpawnTransforms[i]
        );
    }
}
```

这依然会造成主线程尖峰。

解决方案需要组合使用：

- 异步资源加载。
- 提前预加载。
- 分帧对象创建。
- 分帧组件注册。
- PSO 预缓存。
- 控制加载完成回调的工作量。

**资源加载完成、游戏对象初始化完成、资源可以流畅地参与渲染，是三个需要分别检查的状态。**

---

# 六、PSO 编译导致的卡顿

★★★★★

这是 UE5 项目中首次释放技能、第一次看到某种材质时需要重点排查的问题。

## 6.1 什么是 PSO？

PSO 全称为：

**Pipeline State Object，管线状态对象。**

GPU 绘制一个物体时，需要知道使用哪些着色器、顶点数据格式、深度测试规则、混合方式等。

在 DirectX 12、Vulkan 等现代图形 API 中，许多相关状态会组合成图形管线对象。

一个典型的图形 PSO 包括：

| 组成部分 | 中文解释 |
|---|---|
| Vertex Shader | 顶点着色器 |
| Pixel Shader | 像素着色器 |
| Vertex Declaration | 顶点输入格式 |
| Blend State | 混合状态 |
| Rasterizer State | 光栅化状态 |
| Depth Stencil State | 深度模板状态 |
| Render Target Format | 渲染目标格式 |
| Primitive Topology Type | 图元拓扑类型等相关状态 |

```mermaid
flowchart TD
    A[顶点与像素着色器] --> F[图形PSO]
    B[顶点输入格式] --> F
    C[混合与光栅化状态] --> F
    D[深度模板状态] --> F
    E[渲染目标格式] --> F
    F --> G[GPU绘制物体]
```

---

## 6.2 为什么 Shader 已经编译了，还需要创建 PSO？

这是非常重要的面试问题。

### Shader 编译

通常在 Cook 和打包阶段，将对应平台的 Shader 编译为目标平台所需的着色器代码。

### PSO 创建

将 Shader 和其他渲染状态组合起来，交给图形 API 和驱动创建可以执行的管线对象。

驱动可能还需要针对具体 GPU 完成进一步编译和优化。

因此即使项目已经提前编译 Shader，首次使用某种渲染状态组合时仍可能发生卡顿。

| 对比项 | Shader 编译 | PSO 创建 |
|---|---|---|
| 处理对象 | 着色器程序 | 着色器与渲染状态组合 |
| 常见处理时机 | Cook、打包阶段 | 预缓存或运行阶段 |
| 是否依赖渲染状态组合 | 部分依赖 | 依赖 |
| 是否可能导致首次使用卡顿 | 可能 | 可能 |
| 主要优化方式 | 提前编译、减少变体 | PSO 预缓存、管线缓存 |

---

## 6.3 为什么第一次释放技能卡顿，第二次就正常？

假设某个技能第一次释放使用了新的粒子材质。

```mermaid
flowchart TD
    A[第一次释放技能] --> B[渲染Niagara粒子]
    B --> C[查找对应PSO]
    C --> D{PSO是否已经就绪}
    D -->|是| E[直接绘制]
    D -->|否| F[请求创建PSO]
    F --> G[驱动编译与初始化]
    G --> H[等待或延迟绘制]
    H --> I[缓存PSO]
    I --> E
```

第一次释放：

- 查找缓存失败。
- 创建图形管线。
- 驱动编译和初始化。
- 可能发生等待。

第二次释放：

- 对应管线已经创建或存在缓存。
- 直接复用。
- 卡顿消失。

当然，第一次卡顿也可能来自同步加载、Niagara 初始化、对象创建等，需要结合追踪数据确认。

---

## 6.4 PSO 优化方案

### 方案一：PSO Precaching（PSO 预缓存）

UE5 提供了 PSO 自动预缓存机制。

根据材质、组件、顶点工厂以及渲染 Pass 等信息，提前收集可能使用的 PSO，并发起后台编译。

相关配置示例：

```ini
[SystemSettings]

; 启用PSO预缓存，具体支持情况取决于平台与RHI
r.PSOPrecaching=1

; 开启详细预缓存验证，建议用于排查阶段
r.PSOPrecache.Validation=2
```

运行时使用：

```text
stat PSOPrecache
```

重点查看以下指标。

| 指标 | 中文解释 |
|---|---|
| Hit | PSO 已经提前准备完成 |
| Missed | 使用的 PSO 未被正确预缓存 |
| Too Late | 已经请求预缓存，但使用时尚未完成 |
| Untracked | 当前未纳入预缓存追踪的 PSO |

Epic 官方文档还提供了 `PSOPrecache: Missed` 和 `PSOPrecache: Too Late` 等 Insights 计时事件，可用于定位运行时管线创建问题。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine?utm_source=chatgpt.com)

### 方案二：Bundled PSO Cache（随包发布的 PSO 缓存）

通过运行游戏收集实际使用到的管线组合，构建缓存数据，并随游戏发布。

典型流程：

1. 使用测试版本运行游戏。
2. 覆盖不同地图、角色、技能和画质。
3. 收集运行过程中使用的 PSO。
4. 合并、去重并生成管线缓存数据。
5. 在正式版本中提前创建对应管线。
6. 回归测试遗漏的 PSO。

### 方案三：减少 PSO 组合数量

例如：

- 减少不必要的材质静态开关。
- 统一同类技能的材质结构。
- 合理复用材质实例。
- 减少不必要的混合模式和渲染状态变化。
- 控制 Shader Permutation（着色器排列组合）数量。

### 方案四：在合适的阶段预热

例如在以下阶段完成高频使用管线的准备：

- 游戏启动。
- 副本加载界面。
- 角色选择界面。
- Boss 登场演出。
- 战斗开始倒计时。

预热本身也需要限制 CPU 和内存使用，避免把游戏中的卡顿全部转移到启动阶段。

---

## 6.5 PSO 优化最容易忽略的问题

### 开发机器不卡，玩家机器却卡

开发人员经常重复运行游戏，显卡驱动可能已经缓存了大量管线。

因此开发环境无法准确模拟玩家第一次运行游戏的体验。

在支持该参数的平台上，可以使用 Epic 提供的测试参数：

```text
-clearPSODriverCache
```

该参数用于清理相关驱动管线缓存以测试首次运行体验，应当在专门的冷缓存测试环境中使用。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine?utm_source=chatgpt.com)

正式项目需要分别测试：

- 冷缓存首次运行。
- 热缓存重复运行。
- 更新后的运行表现。
- 不同 GPU 和驱动。
- 不同画质配置。

---

# 七、GC 垃圾回收导致的卡顿

★★★★★

## 7.1 为什么 GC 会造成卡顿？

UE 使用垃圾回收机制管理 UObject 的生命周期。

常见 UObject 包括：

```cpp
AActor

UActorComponent

UUserWidget

UGameplayAbility

UGameplayEffect

UObject
```

GC 需要判断哪些 UObject 仍然能够被有效引用。

简化流程如下。

```mermaid
flowchart TD
    A[触发垃圾回收] --> B[确定根对象]
    B --> C[遍历对象引用关系]
    C --> D[标记可达对象]
    D --> E[识别不可达对象]
    E --> F[执行对象销毁流程]
    F --> G[释放相关内存]
```

传统的同步可达性分析可能需要在较短时间内集中遍历大量对象及其引用关系，造成游戏线程停顿。

垃圾回收的开销主要受到以下因素影响：

- UObject 总数量。
- 对象之间的引用数量。
- 对象引用关系复杂度。
- 本次需要销毁的对象数量。
- 对象销毁时需要执行的逻辑。
- GC Cluster 的组织方式。

---

## 7.2 动作游戏中常见的 GC 卡顿场景

假设一次战斗过程中：

| 对象类型 | 创建数量 |
|---|---:|
| 子弹 Actor | 2,000 |
| 临时技能对象 | 5,000 |
| 伤害数字 Widget | 3,000 |
| 特效组件 | 4,000 |
| 怪物及其组件 | 2,000 |
| 其他临时 UObject | 5,000 |

大量对象被创建和销毁，最终可能造成 GC 峰值。

典型现象：

- 平时运行正常。
- 每隔一段时间卡顿一次。
- 战斗结束后出现一次明显停顿。
- 战斗规模越大，卡顿越严重。

不过周期性卡顿还可能来源于自动存档、定时任务、日志写入等，因此需要查看 Insights 时间线确认。

---

## 7.3 优化方案一：减少临时 UObject

不推荐为了保存简单的临时计算数据频繁创建 UObject。

```cpp
// 每次攻击创建一个临时伤害对象
UDamageContext* Context =
    NewObject<UDamageContext>(this);

Context->Damage = 100;
Context->Critical = true;

CalculateDamage(Context);
```

如果数据只用于本次计算，可以改用结构体。

```cpp
// 临时伤害计算数据
struct FDamageContext
{
    float Damage = 0.f;

    bool bCritical = false;

    FVector HitLocation = FVector::ZeroVector;
};
```

```cpp
void UCombatComponent::ExecuteDamage()
{
    // 简单局部结构体，不进入UObject垃圾回收体系
    FDamageContext Context;

    Context.Damage = 100.f;
    Context.bCritical = true;

    CalculateDamage(Context);
}
```

优点：

- 减少 UObject 创建。
- 减少 GC 遍历压力。
- 减少对象管理成本。
- 对简单数据有利于缓存局部性。

如果结构体内部包含 `TArray`、`FString` 等动态数据，仍然可能产生堆内存分配。

---

## 7.4 优化方案二：对象池

对象池适合频繁创建和销毁的对象。

例如：

- 子弹。
- 投射物。
- 伤害数字。
- 命中特效。
- 地面预警圈。
- 临时怪物。
- 掉落物。

```mermaid
flowchart TD
    A[请求使用对象] --> B{对象池是否有空闲对象}
    B -->|有| C[取出并重置]
    B -->|无| D[按预算创建新对象]
    D --> C
    C --> E[激活对象]
    E --> F[完成使用]
    F --> G[清理运行状态]
    G --> H[关闭Tick碰撞及表现]
    H --> I[归还对象池]
    I --> B
```

核心思想是重复使用已经初始化完成的对象。

对象池的具体实现会在下一节详细介绍。

---

## 7.5 优化方案三：增量 GC

Incremental GC，增量垃圾回收。

假设原本一次垃圾回收中的某项工作需要 20 ms。

可以尝试将允许拆分的工作分散到多个帧中。

| 帧 | 集中执行 | 分帧执行示例 |
|---|---:|---:|
| 第1帧 | 20 ms | 4 ms |
| 第2帧 | 0 ms | 4 ms |
| 第3帧 | 0 ms | 4 ms |
| 第4帧 | 0 ms | 4 ms |
| 第5帧 | 0 ms | 4 ms |

UE5 中相关机制包括：

- Incremental BeginDestroy，增量执行对象销毁。
- Multithreaded Destruction，多线程销毁。
- Parallel GC，并行垃圾回收。
- Incremental Reachability Analysis，增量可达性分析。
- GC Cluster，垃圾回收集群。

需要注意，Epic 文档仍将增量可达性分析相关功能标注为实验性功能，使用时要检查目标引擎版本，并确保相关 UObject 引用符合 `TObjectPtr` 等写屏障要求。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/incremental-garbage-collection-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 面试追问：为什么增量 GC 需要写屏障？

假设 GC 已经扫描完对象 A。

此时游戏逻辑又执行：

```cpp
A->TargetObject = B;
```

如果 B 尚未被正确标记，GC 就可能遗漏这条新建立的引用。

写屏障（Write Barrier）用于在引用发生变化时通知垃圾回收系统，维护增量标记过程的正确性。

---

## 7.6 优化方案四：选择合适的 GC 时机

可以在玩家不敏感的时机安排垃圾回收，例如：

- 关卡加载界面。
- 副本结算界面。
- 大型地图切换。
- 战斗结束。
- 黑屏过场。

```cpp
// 示例：在经过性能验证的加载阶段执行GC
CollectGarbage(RF_NoFlags);
```

主动 GC 本身也可能产生明显停顿，因此不应该在普通战斗过程中频繁调用。

同样，单纯延长 GC 间隔会增加内存占用，并可能导致下一次回收更慢。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/common-memory-and-cpu-performance-considerations-in-unreal-engine?utm_source=chatgpt.com)

---

# 八、大量 SpawnActor 导致的卡顿

★★★★★

## 8.1 为什么 SpawnActor 开销很大？

很多人认为创建 Actor 只是分配一块内存。

实际上 UE 创建 Actor 涉及大量初始化过程。

简化后的典型调用关系如下。

```mermaid
flowchart TD
    A[UWorld::SpawnActor] --> B[NewObject创建Actor]
    B --> C[构造及默认属性初始化]
    C --> D[PostSpawnInitialize]
    D --> E[FinishSpawning]
    E --> F[ExecuteConstruction]
    F --> G[蓝图Construction Script]
    G --> H[组件注册及初始化]
    H --> I[PostInitializeComponents]
    I --> J[满足条件后BeginPlay]
```

组件注册可能分布在不同阶段，具体顺序受组件类型、延迟生成和世界状态影响。

创建一个怪物可能涉及：

- SkeletalMeshComponent。
- CharacterMovementComponent。
- CapsuleComponent。
- AbilitySystemComponent。
- AIController。
- AnimationInstance。
- 行为树。
- Blackboard。
- 碰撞体。
- 物理状态。
- 渲染状态。
- 网络复制初始化。

假设创建一个怪物需要 0.6 ms。

同时创建 100 个怪物：

\[
100\times0.6=60ms
\]

仅创建怪物就可能引起一帧严重卡顿。

---

## 8.2 分帧创建 Actor

### 普通实现

```cpp
void AMonsterSpawner::SpawnMonsters()
{
    for (int32 i = 0; i < 100; ++i)
    {
        GetWorld()->SpawnActor<AMonster>(
            MonsterClass,
            SpawnTransforms[i]
        );
    }
}
```

所有工作集中在一帧完成。

### 优化实现

```cpp
// 等待创建的怪物位置
TArray<FTransform> PendingSpawns;

// 当前处理索引
int32 SpawnIndex = 0;

// 每帧最多生成5个怪物
int32 MaxSpawnPerFrame = 5;
```

```cpp
void AMonsterSpawner::Tick(float DeltaSeconds)
{
    Super::Tick(DeltaSeconds);

    int32 Count = 0;

    // 每帧限制最大生成数量
    while (SpawnIndex < PendingSpawns.Num()
        && Count < MaxSpawnPerFrame)
    {
        GetWorld()->SpawnActor<AMonster>(
            MonsterClass,
            PendingSpawns[SpawnIndex]
        );

        ++SpawnIndex;
        ++Count;
    }

    // 所有怪物创建完成
    if (SpawnIndex >= PendingSpawns.Num())
    {
        PendingSpawns.Reset();

        SpawnIndex = 0;

        // 关闭无意义的Tick
        SetActorTickEnabled(false);
    }
}
```

当有新生成请求时重新开启 Tick。

对于每个怪物创建耗时 0.6 ms 的情况：

| 创建方式 | 单帧额外耗时 | 完成时间 |
|---|---:|---:|
| 一帧创建100个 | 60 ms | 1帧 |
| 每帧创建10个 | 6 ms | 10帧 |
| 每帧创建5个 | 3 ms | 20帧 |
| 每帧创建2个 | 1.2 ms | 50帧 |

分帧处理降低了峰值，但增加了全部任务完成的时间。

---

## 8.3 更好的方案：基于时间预算的分帧

固定每帧创建 5 个怪物存在一个问题。

不同怪物的创建成本可能差异很大。

| 怪物类型 | 单个创建耗时示例 |
|---|---:|
| 普通小怪 | 0.2 ms |
| 精英怪 | 0.8 ms |
| 大型怪物 | 2 ms |
| Boss | 6 ms |

因此可以根据实际消耗的时间控制分帧任务。

```cpp
void AMonsterSpawner::ProcessSpawnQueue()
{
    // 每帧允许使用2毫秒
    constexpr double BudgetMs = 2.0;

    // 记录开始时间
    const double StartTime = FPlatformTime::Seconds();

    while (SpawnIndex < PendingSpawns.Num())
    {
        const double ElapsedMs =
            (FPlatformTime::Seconds() - StartTime) * 1000.0;

        // 当前帧已经达到预算
        if (ElapsedMs >= BudgetMs)
        {
            break;
        }

        GetWorld()->SpawnActor<AMonster>(
            MonsterClass,
            PendingSpawns[SpawnIndex]
        );

        ++SpawnIndex;
    }
}
```

这种方式叫做：

**Time Slicing，时间切片。**

需要注意，时间预算只能在两个任务之间进行检查。

如果单次创建 Boss 就需要 6 ms，即使预算为 2 ms，仍然会超出预算。因此高成本对象还需要提前创建，或者拆分其初始化过程。

---

## 8.4 使用对象池优化 SpawnActor

以投射物为例。

```cpp
// 空闲投射物
UPROPERTY(Transient)
TArray<TObjectPtr<AProjectile>> FreeProjectiles;
```

### 从对象池获取

```cpp
AProjectile* UProjectilePool::Acquire(
    const FTransform& Transform)
{
    AProjectile* Projectile = nullptr;

    // 优先获取池中的有效对象
    while (!FreeProjectiles.IsEmpty())
    {
        Projectile =
            FreeProjectiles.Pop(EAllowShrinking::No);

        if (IsValid(Projectile))
        {
            break;
        }

        Projectile = nullptr;
    }

    // 池中没有可复用对象
    if (!Projectile)
    {
        Projectile =
            GetWorld()->SpawnActor<AProjectile>(
                ProjectileClass,
                Transform
            );
    }

    if (Projectile)
    {
        // 自定义方法，负责完整重置并激活对象
        Projectile->ActivateFromPool(Transform);
    }

    return Projectile;
}
```

### 归还对象池

```cpp
void UProjectilePool::Release(AProjectile* Projectile)
{
    if (!IsValid(Projectile)
        || Projectile->IsInPool())
    {
        return;
    }

    // 清除计时器、运动状态、命中记录等
    Projectile->DeactivateToPool();

    // 隐藏对象
    Projectile->SetActorHiddenInGame(true);

    // 关闭碰撞
    Projectile->SetActorEnableCollision(false);

    // 关闭Actor自身Tick
    Projectile->SetActorTickEnabled(false);

    // 放入空闲对象列表
    FreeProjectiles.Add(Projectile);
}
```

以上为核心逻辑示例，其中激活、回收及池状态方法由项目自行实现。

### 对象池需要重置哪些数据？

这是面试中常见的追问。

| 数据 | 重置内容 |
|---|---|
| Transform | 位置、旋转、缩放 |
| Movement | 速度、加速度、运动组件状态 |
| Collision | 碰撞状态、碰撞过滤 |
| Tick | Actor 和组件 Tick |
| Timer | 上一次使用的计时器 |
| Delegate | 上一次绑定的事件 |
| Owner | 所属角色 |
| Instigator | 伤害来源 |
| GameplayTag | 临时状态标签 |
| Effect | 特效、粒子、音效 |
| HitRecord | 已命中的目标记录 |
| LifeSpan | 生命周期计时 |
| Network | 网络休眠、复制状态、客户端旧状态 |

### 对象池的缺点

- 增加常驻内存。
- 增加生命周期管理复杂度。
- 重置遗漏容易出现逻辑错误。
- 池中 UObject 仍然可能增加 GC 遍历成本。
- 峰值时对象池耗尽，仍然可能集中创建对象。
- 多人游戏中复用复制 Actor 需要额外保证网络状态正确。

因此对象池需要设置预热数量、容量上限、回收策略和超出容量后的处理方式。

---

# 九、场景加载与开放世界跑图卡顿

★★★★★

开放世界动作游戏中常见的情况：

- 玩家静止时非常流畅。
- 高速奔跑时出现卡顿。
- 转动镜头时突然卡顿。
- 进入城市时出现长帧。
- 传送落地瞬间卡顿。

---

## 9.1 World Partition 加载流程

World Partition，世界分区系统。

将大型世界划分为多个可以独立流送的 Cell（单元格），根据玩家等 Streaming Source（流送源）的位置决定加载范围。

```mermaid
flowchart TD
    A[玩家高速移动] --> B[更新Streaming Source]
    B --> C[计算需要加载的Cell]
    C --> D[异步加载资源包]
    D --> E[反序列化与对象创建]
    E --> F[将关卡加入世界]
    F --> G[Actor及组件注册]
    G --> H[创建物理和渲染状态]
    H --> I[场景可见并可交互]
```

World Partition 根据流送源控制空间单元的加载和卸载，并支持利用额外流送源提前准备目标区域。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/world-partition-in-unreal-engine?lang=es-MX\&utm_source=chatgpt.com)

---

## 9.2 跑图卡顿的主要来源

| 阶段 | 卡顿原因 |
|---|---|
| 加载 Cell | 大量 IO 和解压 |
| 创建 Actor | 大量对象初始化 |
| 注册组件 | 渲染、物理、碰撞状态创建 |
| 场景可见 | 大量 Primitive 加入渲染场景 |
| 纹理流送 | 新纹理 Mip 请求和上传 |
| 光照更新 | 阴影、Lumen 等渲染工作变化 |
| 场景卸载 | 批量组件注销、资源释放 |
| GC | 大量场景对象变成不可达 |

### 为什么资源已经异步读取，进入城市时依然会卡顿？

假设一个区域包含：

- 2,000 个 Actor。
- 5,000 个 StaticMeshComponent。
- 1,000 个碰撞组件。
- 100 个 NPC。

当资源读取完成后，场景还需要执行大量组件注册和初始化工作。

其中一些操作必须在游戏线程进行，另一些则可能增加渲染线程和物理系统峰值。

---

## 9.3 优化方案一：提前加载

根据玩家的移动速度和资源准备时间确定预加载距离。

\[
预加载距离\geq移动速度\times资源准备时间
\]

例如：

- 玩家高速移动速度为 30 m/s。
- 目标设备资源准备需要 2 秒。
- 额外预留 1 秒安全时间。

\[
30\times(2+1)=90m
\]

那么可以从至少约 90 米的提前量开始评估加载策略。

实际项目还需要考虑：

- 加速和瞬移。
- 玩家突然转向。
- 地图地形。
- 视野遮挡。
- 设备 IO 性能。
- 内存预算。
- 加载耗时的高分位数。

---

## 9.4 优化方案二：分帧注册组件

UE 提供了相关的流送时间预算设置。

| 参数 | 作用 |
|---|---|
| `s.AsyncLoadingTimeLimit` | 控制相关异步加载阶段每帧时间预算 |
| `s.LevelStreamingActorsUpdateTimeLimit` | 控制流送关卡 Actor 注册等阶段的时间预算 |
| `s.LevelStreamingComponentsRegistrationGranularity` | 控制组件注册批次粒度 |
| `s.LevelStreamingUnregisterComponentsTimeLimit` | 控制卸载时组件注销的时间预算 |
| `s.LevelStreamingComponentsUnregistrationGranularity` | 控制组件注销批次粒度 |

UE 的流送配置允许按时间预算以及处理批次控制部分初始化工作。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/streaming-settings-of-the-unreal-engine-project-settings?lang=en-US\&utm_source=chatgpt.com)

### 批次粒度是什么意思？

假设：

- 每帧注册预算为 2 ms。
- 每注册 100 个组件才检查一次时间。
- 每个组件注册耗时 0.05 ms。

那么第一次检查时间时：

\[
100\times0.05=5ms
\]

虽然设置了 2 ms 预算，实际上已经消耗 5 ms。

因此时间预算和检查粒度需要一起调节。

过大的粒度容易超过预算，过小的粒度则会增加调度和检查成本。

---

## 9.5 优化方案三：减少场景对象数量

| 技术 | 优化作用 |
|---|---|
| ISM | 实例化静态网格，减少独立组件和提交成本 |
| HISM | 对大量实例进行层级管理与剔除 |
| HLOD | 使用远距离代理模型降低场景复杂度 |
| Mesh Merge | 合并适合一起渲染的静态网格 |
| Data Layer | 按场景状态控制加载内容 |
| World Partition | 按空间控制资源流送 |
| Texture Streaming | 根据需求加载纹理 Mip |
| 碰撞简化 | 减少物理状态创建成本 |

例如大量相同的路灯、树木、石头，不一定需要每个都使用一个完整的独立 Actor。

---

## 9.6 优化方案四：传送预加载

玩家传送时可以执行以下流程。

```mermaid
flowchart TD
    A[玩家选择传送点] --> B[在目标位置创建流送源]
    B --> C[提前加载目标区域]
    C --> D[检查目标区域关键资源]
    D --> E{地面碰撞和必要内容是否就绪}
    E -->|否| F[保持过场并继续加载]
    F --> D
    E -->|是| G[移动玩家到目标位置]
    G --> H[恢复画面与操作]
    H --> I[移除临时流送源]
```

特别注意：

**必须保证玩家落地所需的地面碰撞已经准备完成。**

否则即使视觉场景已经出现，也可能发生角色掉入地下等问题。

---

# 十、CPU 单帧逻辑过多导致的卡顿

★★★★★

## 10.1 所有对象同时执行任务

假设场景中有 500 个怪物。

每个怪物每隔 0.5 秒执行一次目标搜索。

```cpp
GetWorldTimerManager().SetTimer(
    SearchTimer,
    this,
    &AMonster::SearchTarget,
    0.5f,
    true
);
```

如果这些怪物在同一帧创建，定时器可能集中在同一帧触发。

假设一次搜索需要 0.05 ms。

\[
500\times0.05=25ms
\]

那么每隔 0.5 秒就可能产生一次 25 ms 的额外计算。

这就是典型的**周期性任务集中执行**。

---

## 10.2 优化方案一：错峰执行

```cpp
void AMonster::BeginPlay()
{
    Super::BeginPlay();

    // AI搜索间隔
    constexpr float Interval = 0.5f;

    // 将首次执行时间打散
    const float FirstDelay =
        FMath::FRandRange(0.01f, Interval);

    GetWorldTimerManager().SetTimer(
        SearchTimer,
        this,
        &AMonster::SearchTarget,
        Interval,
        true,
        FirstDelay
    );
}
```

假设目标帧率 60 FPS。

0.5 秒约有 30 帧。

平均每帧处理怪物数量：

\[
500\div30\approx17
\]

平均额外耗时：

\[
17\times0.05=0.85ms
\]

| 优化方式 | 峰值特点 |
|---|---|
| 同时执行 | 可能集中产生25 ms额外耗时 |
| 随机错峰 | 平均约0.85 ms，仍可能波动 |
| 统一预算调度 | 可以进一步约束峰值 |

对于严格要求峰值的项目，可以使用统一 AI Manager 进行分组调度。

---

## 10.3 优化方案二：统一管理 Tick

传统模式：

```cpp
// 每个怪物都有自己的Tick
void AMonster::Tick(float DeltaTime)
{
    SearchTarget();

    UpdateAI();

    CalculateDistance();
}
```

每个 Actor 都存在独立的调度开销。

优化后可以由管理器分批更新。

```cpp
void UMonsterManager::UpdateMonsters()
{
    // 每帧最多更新30个怪物
    constexpr int32 MaxCount = 30;

    const int32 Num = Monsters.Num();

    const int32 Count = FMath::Min(MaxCount, Num);

    for (int32 i = 0; i < Count; ++i)
    {
        // 循环处理
        CurrentIndex %= Num;

        AMonster* Monster = Monsters[CurrentIndex];

        ++CurrentIndex;

        if (IsValid(Monster))
        {
            Monster->UpdateLowFrequencyAI();
        }
    }
}
```

示例假设遍历期间列表不发生结构修改，正式项目需要处理动态增删。

适合低频执行的逻辑包括：

- 远距离 AI 搜索。
- 仇恨列表重新排序。
- 环境检测。
- NPC 行为决策。
- 非关键路径规划请求。

不适合随意降低频率的逻辑包括：

- 玩家输入。
- 当前攻击判定。
- 高速投射物碰撞。
- 完美闪避窗口。
- 关键角色移动。
- 当前帧具有严格时序要求的战斗状态。

---

## 10.4 优化方案三：重要性分级

Significance Manager，重要性管理系统。

根据角色对玩家的重要程度动态调整更新频率。

| 对象类型 | AI 更新频率示例 | 动画更新频率示例 |
|---|---:|---:|
| 当前战斗 Boss | 30～60 Hz | 60 Hz |
| 玩家附近怪物 | 15～30 Hz | 30～60 Hz |
| 中距离怪物 | 5～10 Hz | 15～30 Hz |
| 远距离怪物 | 1～5 Hz | 5～15 Hz |
| 不可见非战斗怪物 | 按需更新 | 暂停或降低更新 |

这些是示例策略，并非引擎默认值。

重要性不应该只按照距离判断。

还需要考虑：

- 是否正在攻击玩家。
- 是否处于镜头内。
- 是否为当前锁定目标。
- 是否正在释放关键技能。
- 是否会影响玩家的下一次输入和判定。

---

# 十一、多线程与线程同步卡顿

★★★★★

## 11.1 为什么使用多线程仍然会卡顿？

多线程任务存在以下成本：

- 任务创建。
- 任务调度。
- 数据准备。
- CPU 缓存访问。
- 线程之间竞争。
- 等待结果。
- 结果合并。

例如：

```cpp
auto Future = Async(
    EAsyncExecution::ThreadPool,
    []()
    {
        return HeavyCalculation();
    }
);

// 刚提交异步任务就等待结果
auto Result = Future.Get();
```

如果任务需要执行 30 ms，当前线程仍然可能等待接近 30 ms。

```mermaid
flowchart TD
    A[游戏线程提交任务] --> B[工作线程开始计算]
    A --> C[游戏线程立即调用Get]
    C --> D[等待工作线程]
    B --> E[计算完成]
    E --> D
    D --> F[游戏线程继续执行]
```

这种方式没有充分利用并行执行机会。

---

## 11.2 优化方案：异步计算，稍后消费结果

```cpp
void UCombatComponent::StartAsyncCalculation()
{
    // 在游戏线程提取纯数据快照
    TArray<FVector> Positions = CollectPositions();

    // 使用弱引用，防止回调访问已销毁对象
    TWeakObjectPtr<UCombatComponent> WeakThis(this);

    Async(
        EAsyncExecution::ThreadPool,
        [
            WeakThis,
            Positions = MoveTemp(Positions)
        ]()
        {
            // 后台线程只访问独立数据
            TArray<int32> Results;

            for (int32 i = 0; i < Positions.Num(); ++i)
            {
                if (Positions[i].SizeSquared() < 1000000.f)
                {
                    Results.Add(i);
                }
            }

            // 将结果提交回游戏线程
            AsyncTask(
                ENamedThreads::GameThread,
                [
                    WeakThis,
                    Results = MoveTemp(Results)
                ]()
                {
                    if (UCombatComponent* Self =
                        WeakThis.Get())
                    {
                        Self->ApplyResults(Results);
                    }
                }
            );
        }
    );
}
```

该示例演示线程之间的数据传递。实际业务还要处理目标列表变化、结果过期、请求版本号以及任务积压问题。

### 多线程优化重点

1. 游戏线程准备数据快照。
2. 后台线程处理独立数据。
3. 游戏线程继续执行其他工作。
4. 任务完成后提交结果。
5. 在正确线程检查对象有效性和结果时效性。
6. 避免立即同步等待。

### 哪些工作适合多线程？

| 任务 | 是否适合 |
|---|---|
| 大量数学计算 | 适合 |
| 距离筛选 | 适合 |
| 纯数据排序 | 适合 |
| 数据解析 | 适合 |
| 独立路径计算 | 适合 |
| 引擎支持的并行动画求值 | 适合 |
| 直接修改 Actor Transform | 通常不适合 |
| 直接 SpawnActor | 通常不适合 |
| 任意访问 UObject | 通常不适合 |
| 直接创建和修改 UMG | 通常不适合 |

---

## 11.3 常见线程同步卡顿

| 操作 | 可能的问题 |
|---|---|
| `Future.Get()` | 等待后台计算 |
| `Task.Wait()` | 当前线程等待任务 |
| `WaitUntilTasksComplete` | 等待任务图完成 |
| `FlushRenderingCommands()` | 等待渲染命令 |
| `FlushAsyncLoading()` | 等待资源加载 |
| `FCriticalSection` | 锁竞争 |
| GPU Readback | CPU 等待 GPU 数据回读 |
| Fence Wait | 等待指定任务或图形命令完成 |

### 如何进一步定位？

Unreal Insights 中开启 `task` 通道后，可以检查任务依赖、前置任务、后续任务和关键路径，并查看任务的创建、调度及执行时间。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/task-graph-insights-in-unreal-engine-5?lang=en-US\&utm_source=chatgpt.com)

重点区分三种情况：

- 任务本身执行太慢。
- 工作线程繁忙，任务长时间得不到调度。
- 任务依赖关系导致本可以并行的工作串行执行。

---

# 十二、GPU 峰值导致的卡顿

★★★★★

GPU 卡顿在战斗游戏中非常常见。

典型场景：

- 多个角色同时释放大招。
- 大量半透明特效覆盖屏幕。
- 镜头突然拉近特效。
- Boss 释放全屏技能。
- 多个动态光源同时出现。
- 突然出现大量阴影投射物。

---

## 12.1 Overdraw 过度绘制

Overdraw 指同一个屏幕位置被重复处理和绘制。

假设屏幕分辨率为：

\[
1920\times1080=2073600
\]

约为 207 万像素。

如果有 10 层全屏半透明特效重叠，在简化估算下就可能产生约：

\[
207万\times10=2070万
\]

次像素覆盖处理。

实际开销还取决于深度测试、材质复杂度、采样数量、混合方式和 GPU 架构。

透明物体通常不能像普通不透明物体那样充分利用深度写入来消除后续重叠绘制。

因此技能特效非常容易造成 GPU 峰值。

### 优化方法

- 减少大面积透明粒子。
- 减少透明特效重叠层数。
- 简化粒子材质。
- 减少昂贵的纹理采样。
- 缩小粒子实际覆盖面积。
- 优化带有大量透明区域的粒子贴图和网格。
- 限制同屏高成本特效数量。
- 根据设备性能动态降低非关键特效质量。

---

## 12.2 Niagara 粒子卡顿

Niagara 的开销主要包括：

| 开销 | 说明 |
|---|---|
| System Instance | 粒子系统实例管理 |
| Emitter | 发射器初始化与更新 |
| Particle Spawn | 粒子生成 |
| Particle Update | 粒子更新 |
| Collision | 粒子碰撞 |
| Renderer | 粒子渲染 |
| Material | 粒子材质计算 |
| Overdraw | 透明过度绘制 |
| Component Creation | 组件创建与注册 |

### 常用优化方案

#### ① 限制单帧生成粒子数量

例如将瞬间生成 10,000 个粒子，调整为分多个时间段生成。

需要保证爆发特效的视觉冲击力仍然符合要求。

#### ② 使用 Niagara 对象池

```cpp
UNiagaraFunctionLibrary::SpawnSystemAtLocation(
    GetWorld(),
    HitEffect,
    HitLocation,
    FRotator::ZeroRotator,
    FVector::OneVector,
    true,
    true,
    ENCPoolMethod::AutoRelease
);
```

使用 Niagara 自带的组件池机制，减少频繁创建销毁产生的开销。

#### ③ 使用 GPU Simulation

将适合并行处理的大规模粒子模拟转移到 GPU。

需要注意 GPU Simulation 主要改变粒子模拟脚本的执行位置，系统和发射器管理等工作仍然可能产生 CPU 开销，同时 GPU 负载也会增加。Niagara 对象池的首次预热同样可能造成尖峰。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/scalability-and-best-practices-for-niagara?lang=en-US\&utm_source=chatgpt.com)

#### ④ 使用 Effect Type 控制特效预算

可以根据重要性进行分级管理。

| 特效 | 优先级 |
|---|---|
| Boss 攻击范围预警 | 最高 |
| 玩家自身技能主要表现 | 高 |
| 当前目标受击反馈 | 高 |
| 队友大招核心轮廓 | 中高 |
| 普通怪物受击火花 | 中低 |
| 环境装饰粒子 | 低 |
| 远距离非关键特效 | 最低 |

多人战斗中，即使需要降低表现质量，也要保留危险区域、敌人攻击方向以及玩家操作反馈。

---

## 12.3 如何快速判断 GPU 卡顿是否与像素开销有关？

可以在支持的桌面渲染路径和测试配置中尝试：

```text
r.ScreenPercentage 70
```

如果降低内部渲染分辨率后，GPU 耗时明显下降，说明瓶颈可能与以下项目有关：

- 像素着色器。
- 透明过度绘制。
- 屏幕后处理。
- 屏幕空间效果。
- 显存带宽。

如果没有明显改善，则需要继续分析：

- 顶点处理。
- 阴影绘制。
- GPU 粒子计算。
- 几何体开销。
- CPU 提交开销。
- 资源等待。

这是用于缩小排查范围的对照实验，最终仍需要结合 `stat gpu` 和 GPU 时间线验证。

---

# 十三、内存分配导致的卡顿

★★★★★

## 13.1 TArray 频繁扩容

假设每帧执行大量攻击判定。

```cpp
void UCombatComponent::FindTargets()
{
    TArray<AActor*> Targets;

    for (AActor* Enemy : Enemies)
    {
        if (IsTargetValid(Enemy))
        {
            Targets.Add(Enemy);
        }
    }

    ProcessTargets(Targets);
}
```

每次调用都可能经历：

- 分配内存。
- 容量不足。
- 重新分配更大的内存。
- 搬移或复制旧元素。
- 释放旧内存。

如果有大量角色同时执行该操作，就可能出现分配尖峰。

---

## 13.2 优化方案一：Reserve

```cpp
TArray<AActor*> Targets;

// 提前预留容量
Targets.Reserve(128);
```

相比逐渐扩容，可以减少分配和元素搬移次数。

---

## 13.3 优化方案二：Reset 复用内存

将数组作为成员变量保留。

```cpp
// 作为组件成员保存
TArray<AActor*> CachedTargets;
```

```cpp
void UCombatComponent::BeginPlay()
{
    Super::BeginPlay();

    // 提前申请常用容量
    CachedTargets.Reserve(128);
}
```

```cpp
void UCombatComponent::FindTargets()
{
    // 清空元素，通常保留原有容量
    CachedTargets.Reset();

    for (AActor* Enemy : Enemies)
    {
        if (IsTargetValid(Enemy))
        {
            CachedTargets.Add(Enemy);
        }
    }

    ProcessTargets(CachedTargets);

    // 不跨帧持有本次临时目标
    CachedTargets.Reset();
}
```

### TArray 常用方法区别

| 方法 | 作用 |
|---|---|
| `Reserve()` | 预留容量 |
| `Reset()` | 清空元素，通常保留原有容量 |
| `Empty()` | 清空并按指定剩余容量调整内存 |
| `Shrink()` | 尝试将容量收缩到实际元素数量 |
| `RemoveAt()` | 删除并保持顺序，可能移动元素 |
| `RemoveAtSwap()` | 交换删除，允许改变顺序 |
| `SetNum()` | 调整有效元素数量 |

高频业务中需要避免反复申请和释放相同规模的内存。

---

## 13.4 优化方案三：TInlineAllocator

对于高频、小规模的临时数组，可以使用内联分配器。

```cpp
// 前16个元素使用数组对象内部的存储空间
TArray<AActor*, TInlineAllocator<16>> Targets;
```

当数组元素数量不超过内联容量时，可以避免额外的堆内存分配。

适合：

- 单次攻击命中目标。
- 临时技能候选目标。
- 小规模排序数据。
- 短生命周期的计算结果。

如果设置过大的内联容量，会增加数组对象本身的体积，作为局部变量时还可能增加栈空间压力。

---

## 13.5 内存不足为什么会造成卡顿？

当内存压力过大时，可能出现：

- 操作系统内存回收。
- 内存压缩。
- 页面换入换出。
- 显存资源迁移。
- 纹理频繁加载和卸载。
- 更频繁的垃圾回收。
- 严重时发生 OOM。

例如：

```mermaid
flowchart TD
    A[资源持续加载] --> B[内存和显存占用升高]
    B --> C[触及实际可用预算]
    C --> D[系统回收或迁移内存]
    D --> E[资源重新读取或重新上传]
    E --> F[产生阻塞和长帧]
    F --> G[游戏出现卡顿]
```

### 游戏刚启动不卡，玩半小时之后越来越卡

需要重点排查：

- 内存泄漏。
- 资源硬引用未释放。
- 对象池无限增长。
- 动态材质实例持续创建。
- Texture Streaming Pool 压力。
- 未卸载的地图资源。
- 持续增长的 Timer、Delegate、Actor 或组件。
- 移动设备发热降频。

---

# 十四、UI 打开卡顿

★★★★

例如第一次打开背包时需要展示 1,000 件物品。

## 14.1 常见的错误实现

```cpp
for (const FItemData& Item : Items)
{
    UItemWidget* Widget =
        CreateWidget<UItemWidget>(
            GetWorld(),
            ItemWidgetClass
        );

    Widget->Init(Item);

    ScrollBox->AddChild(Widget);
}
```

一次性创建大量 Widget 可能引发：

- UObject 创建。
- 蓝图初始化。
- Slate Widget 构建。
- 图标资源加载。
- 布局计算。
- 绘制数据生成。
- 后续的 GC 压力。

---

## 14.2 优化方案

### 使用虚拟列表

UE 中常用：

- `UListView`
- `UTileView`
- `UTreeView`

假设背包有 1,000 个物品，屏幕一次显示 20 个。

虚拟列表只维护可见区域附近需要使用的 Entry Widget，并在滚动过程中复用。

| 实现方式 | 数据数量 | 实际条目 Widget 数量示例 |
|---|---:|---:|
| ScrollBox 全部创建 | 1,000 | 1,000 |
| ListView 虚拟列表 | 1,000 | 约20～30 |

其他优化方案：

- UI 界面缓存。
- 图标异步加载。
- 分帧创建非关键区域。
- 减少重复布局计算。
- 使用事件驱动刷新。
- 合理使用 Invalidation。
- 避免高频创建动态材质实例。
- 避免每帧重新构建整个列表。

---

# 十五、网络导致的卡顿

★★★★

网络问题需要区分两类情况。

## 15.1 网络不同步造成的视觉卡顿

例如：

- 其他玩家移动一顿一顿。
- 角色突然位置回拉。
- 怪物瞬移。
- 技能表现延迟。
- 命中反馈延迟。

这类情况下本地渲染帧率可能始终正常。

主要原因：

- 网络延迟。
- 网络抖动。
- 丢包。
- 状态同步频率不足。
- 客户端预测失败。
- 服务器位置纠正。
- 插值和平滑策略不足。

优化方式：

- 客户端预测。
- Snapshot Interpolation，快照插值。
- Network Smoothing，网络平滑。
- 合理的外推。
- 服务器纠正后重新模拟必要的本地移动。
- 调整复制频率与数据优先级。

---

## 15.2 网络数据处理造成的真实长帧

假设某一帧客户端收到大量网络数据：

- 100 个角色进入相关范围。
- 200 个属性发生变化。
- 100 个 RPC 到达。
- 50 个战斗特效事件。
- 大量 Actor 初始复制。

客户端可能需要在一个帧周期内集中处理：

```mermaid
flowchart TD
    A[接收网络数据] --> B[解析与反序列化]
    B --> C[Actor创建或属性更新]
    C --> D[OnRep与RPC业务处理]
    D --> E[动画特效和UI更新]
    E --> F[游戏线程耗时增加]
```

优化方案：

- 限制无关 Actor 的网络复制。
- 使用网络相关性过滤。
- 使用 Dormancy（网络休眠）。
- 合理设置 `NetUpdateFrequency`。
- 大量 Actor 进入相关区域时控制复制峰值。
- 合并可合并的表现事件。
- 对非关键表现进行分帧处理。
- 避免在 `OnRep` 中执行同步资源加载。

不能随意延迟关键伤害、技能状态和服务器纠正，否则可能破坏战斗逻辑一致性。

---

# 十六、FPS 很高但画面依然卡顿

★★★★★

这是容易被忽略的性能问题。

## 16.1 Frame Pacing（帧节奏）

假设存在两组画面呈现间隔。

| 帧间隔 | 稳定情况 | 不稳定情况 |
|---|---:|---:|
| 第1帧 | 16 ms | 8 ms |
| 第2帧 | 16 ms | 24 ms |
| 第3帧 | 16 ms | 8 ms |
| 第4帧 | 16 ms | 24 ms |
| 第5帧 | 16 ms | 8 ms |
| 第6帧 | 16 ms | 24 ms |
| 平均间隔 | 16 ms | 16 ms |

二者平均帧率相同。

但是第二种情况画面更新间隔不均匀，玩家更容易感受到运动抖动。

### 原因

- CPU 与 GPU 节奏不一致。
- VSync 垂直同步等待。
- 帧率限制与屏幕刷新率不匹配。
- 系统调度抖动。
- GPU 提交时间不稳定。
- 移动端显示调度问题。

---

## 16.2 VSync 垂直同步导致的卡顿

以固定刷新率 60 Hz 的显示器为例。

显示器刷新周期约为：

\[
1000\div60=16.67ms
\]

在某些传统的双缓冲垂直同步模式下，如果一帧需要 17 ms 才完成，就可能错过本次刷新时机。

画面可能需要等待到下一个刷新周期，最终两次画面更新间隔达到约 33.33 ms。

实际结果受交换链模式、缓冲数量、可变刷新率和平台合成器影响。

---

## 16.3 优化方案

- 合理设置目标帧率。
- 保留一定的 CPU、GPU 性能余量。
- 使用平台适配的 Frame Pacing 机制。
- 根据需要使用动态分辨率。
- 控制渲染队列深度。
- 平衡帧率、流畅度和输入延迟。
- 在实际显示设备上检测画面呈现间隔。

UE 在 Android 平台集成了 Swappy 帧节奏库，也支持通过 Device Profiles 进行设备级配置。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/frame-pacing-for-mobile-devices-in-unreal-engine?utm_source=chatgpt.com)

---

# 十七、卡顿又引发更多卡顿的问题

★★★★

这是一个比较重要的进阶问题。

## 17.1 Spiral of Death（死亡螺旋）

假设游戏本来每帧运行 16 ms。

某一帧因为同步加载突然耗时 100 ms。

下一帧可能出现：

- 物理模拟需要补算多个子步。
- 定时器集中触发。
- AI 执行积压任务。
- 动画事件集中处理。
- 网络数据集中处理。
- 特效系统尝试追赶模拟时间。

```mermaid
flowchart TD
    A[某一帧发生长时间卡顿] --> B[下一帧DeltaTime增大]
    B --> C[物理和逻辑需要补算]
    C --> D[下一帧工作量增加]
    D --> E[再次出现长帧]
    E --> B
```

如果系统补算速度始终低于新任务产生速度，就可能进入持续积压状态。

### 优化方法

- 限制物理最大子步数量。
- 控制非关键任务单帧补算次数。
- 对重复 UI 刷新进行合并。
- 对过期的装饰表现事件直接丢弃。
- 为异步任务设置队列容量。
- 对低优先级任务进行降级。
- 防止已经失效的任务继续执行。

但是不能简单地将整个战斗系统的 `DeltaTime` 强制限制为 16.67 ms，否则可能导致技能时间、移动距离、网络预测和服务器逻辑产生偏差。

---

# 十八、动作游戏实际项目中的卡顿优化案例

下面给出几个典型的项目排查案例，数据用于说明分析方法。

## 案例一：第一次释放角色大招卡顿

### 问题表现

- 平时稳定 60 FPS。
- 第一次释放大招出现约 120 ms 长帧。
- 第二次释放完全正常。

### 性能分析

| 模块 | 发现的问题 |
|---|---|
| GAS | ActivateAbility 本身开销较低 |
| 资源加载 | GameplayCue 中存在同步加载 |
| Niagara | 首次创建多个特效组件 |
| RHI | 存在 PSO 创建等待 |
| UI | 大招界面首次创建 |

### 优化方案

1. 角色加入队伍时异步加载高频技能资源。
2. 在战斗前准备对应 GameplayCue 资源。
3. 提前创建高频 Niagara 组件池。
4. 使用 PSO Precaching。
5. 预先构建大招所需的关键 UI。
6. 在冷缓存设备上重新测试。

### 验收目标示例

| 指标 | 优化前 | 优化目标 |
|---|---:|---:|
| 首次释放大招 | 120 ms | <25 ms |
| 资源同步加载 | 存在 | 消除关键路径上的同步加载 |
| PSO 等待 | 明显 | 高频管线及时完成预缓存 |
| 大量组件创建 | 集中创建 | 预热与复用 |

---

## 案例二：大量怪物同时死亡卡顿

### 问题表现

角色释放大范围技能，瞬间击杀 50 只怪物，出现严重卡顿。

### 原因分析

```mermaid
flowchart TD
    A[技能击杀50只怪物] --> B[50次死亡逻辑]
    A --> C[50个死亡特效]
    A --> D[大量伤害数字]
    A --> E[大量掉落物]
    A --> F[AI停止与组件清理]
    B --> G[CPU和GPU峰值]
    C --> G
    D --> G
    E --> G
    F --> G
```

### 优化方案

| 模块 | 优化措施 |
|---|---|
| 死亡逻辑 | 立即更新死亡状态，延后非关键清理 |
| AI | 立即停止必要行为，分批处理昂贵的清理 |
| 死亡特效 | 按重要性分级和限制数量 |
| 伤害数字 | 对象池、合并显示 |
| 掉落物 | 合并掉落表现、分帧创建 |
| 尸体 | 统一管理数量和回收时间 |
| 碰撞 | 立即关闭不再需要的战斗碰撞 |
| GC | 减少临时 UObject 和集中销毁压力 |

### 核心设计思想

将战斗结果与表现清理拆开。

必须立即完成：

- HP 归零。
- 死亡状态。
- 取消战斗能力。
- 停止攻击判定。
- 必要碰撞变更。
- 权威战斗结果的计算。

允许延迟处理：

- 尸体消失。
- 非关键死亡粒子。
- 装饰性掉落表现。
- 无关组件清理。
- 池对象回收。
- 部分 UI 表现。

---

## 案例三：每隔几十秒卡顿一次

### 初步排查方向

| 可能原因 | 验证方法 |
|---|---|
| GC | 查看 CollectGarbage 相关事件 |
| 自动存档 | 查看文件写入与序列化 |
| 定时 AI 更新 | 检查 Timer 触发时间 |
| 数据统计上报 | 查看打包数据及发送前处理 |
| 资源集中卸载 | 查看关卡卸载、组件注销 |
| 日志写入 | 检查日志输出和文件 IO |
| 定时刷新排行榜等 UI | 查看 Widget 和数据更新 |

如果发现每次长帧都与 GC 重合，再进一步排查：

- UObject 数量是否持续增加。
- 是否存在频繁的 NewObject。
- 是否创建和销毁大量 Widget。
- 对象引用关系是否过于复杂。
- 是否有定时主动触发 GC 的业务代码。

---

## 案例四：高速跑图进入主城卡顿

### 问题表现

玩家以普通速度移动没有异常，高速冲刺进入主城时发生 80 ms 长帧。

### 原因分析

- 主城流送范围设置不足。
- 玩家到达时资源仍未准备完成。
- 大量建筑组件同时注册。
- NPC 同时生成并启动行为树。
- 新材质首次使用产生 PSO 创建。
- 高分辨率纹理集中请求。

### 优化方案

1. 根据移动速度提前加载主城区域。
2. 调整 World Partition 的 Cell 和加载范围。
3. 控制场景组件注册时间预算。
4. 使用 HLOD、ISM、HISM。
5. NPC 分批创建并错峰启动 AI。
6. 提前准备高频 PSO。
7. 控制纹理流送和显存预算。
8. 同时验证低端设备上的加载延迟和内存峰值。

---

# 十九、UE5 卡顿优化的核心设计思想

如果从架构角度进行总结，常见的卡顿优化可以归纳为以下八种方案。

| 优化思想 | 核心原理 | 典型应用 |
|---|---|---|
| **提前执行** | 将工作移动到使用之前 | 资源预加载、PSO 预缓存 |
| **异步执行** | 将可独立执行的工作交给其他线程 | IO、数据解析、并行计算 |
| **分帧执行** | 将大量工作拆分到多帧 | SpawnActor、组件注册 |
| **错峰执行** | 避免大量任务同时触发 | AI、Timer、定时刷新 |
| **缓存复用** | 避免重复创建和计算 | 对象池、资源缓存、内存复用 |
| **减少工作量** | 删除不必要的计算 | 剔除、LOD、事件驱动 |
| **动态降级** | 根据当前负载降低非关键工作质量 | 特效、阴影、动画 |
| **减少等待** | 降低线程之间的同步阻塞 | 异步回调、任务依赖优化 |

每一种方案都有相应代价。

| 优化方案 | 可能产生的代价 |
|---|---|
| 预加载 | 常驻内存增加 |
| 异步加载 | 生命周期和状态管理复杂 |
| 分帧 | 完成时间延长 |
| 对象池 | 常驻内存和重置复杂度增加 |
| 多线程 | 同步、调度及线程安全成本 |
| PSO 预缓存 | 启动时间和编译资源消耗增加 |
| 动态降级 | 视觉质量下降 |
| 降低更新频率 | 响应速度下降 |

优秀的性能优化需要在 CPU、GPU、内存、加载时间和玩家体验之间取得平衡。

---

# 二十、UE5 卡顿优化高频面试题及答案

## 1. 游戏平均帧率有 60 FPS，但是玩家反馈卡顿，怎么排查？

★★★★★

首先查看帧时间分布，包括最大帧耗时、P99、P99.9、长帧次数和画面呈现间隔。

使用 `stat unitgraph` 查看帧耗时曲线，再使用 Unreal Insights 捕获出现卡顿的前后若干帧。

分别分析游戏线程、渲染线程、RHI、GPU 和异步任务的耗时及等待关系。

如果 CPU、GPU 的帧耗时均正常，则继续排查 Frame Pacing、垂直同步、网络平滑和相机更新时序。

---

## 2. 为什么第一次释放技能卡顿，第二次就正常？

★★★★★

主要考虑以下原因：

- 技能资源首次同步加载。
- GameplayCue 资源首次加载。
- 首次创建 Niagara 组件。
- 首次创建动态材质实例。
- 首次创建 PSO。
- 动画、音频和 UI 首次初始化。
- 对象池首次扩容。

优化时使用技能资源预加载、PSO 预缓存、对象池预热以及关键 UI 缓存，并通过冷缓存测试确认优化效果。

---

## 3. 异步加载为什么仍然会卡顿？

★★★★★

异步加载可以将部分文件读取、解压和资源处理移出游戏线程，但部分对象初始化、PostLoad、组件注册、渲染资源准备及业务回调仍然可能产生昂贵的串行工作。

如果异步加载完成后一次性初始化大量对象，依然会引起长帧。

因此需要同时优化异步加载、预加载时机、初始化预算和资源首次使用成本。

---

## 4. 如何优化 GC 导致的卡顿？

★★★★★

主要从以下几个方面入手：

1. 减少临时 UObject。
2. 使用结构体保存简单临时数据。
3. 使用对象池复用高频对象。
4. 减少无效引用与 UObject 数量。
5. 合理使用 GC Cluster。
6. 使用适合目标 UE 版本的增量和并行回收机制。
7. 在加载界面等合理阶段安排回收。
8. 控制单次集中销毁的对象数量。

最后使用 Unreal Insights 和 Memory Insights 分析具体 GC 阶段及内存变化。

---

## 5. Shader 已经提前编译了，为什么还会发生 PSO 卡顿？

★★★★★

Shader 编译主要生成着色器代码，PSO 还需要组合顶点格式、深度模板状态、混合状态、渲染目标格式等信息，并由驱动创建实际可执行的图形管线。

首次使用新的组合时仍可能产生运行时创建等待。

可以通过 PSO Precaching、Bundled PSO Cache 和减少不必要的材质变体进行优化。

---

## 6. 同一帧需要生成 1,000 个怪物，应该怎么优化？

★★★★★

首先确认是否真的需要 1,000 个完整的 Character Actor。

可以采用：

- 资源异步预加载。
- 对象池预热。
- 基于时间预算的分帧创建。
- AI 和动画错峰启动。
- 组件延迟初始化。
- 远距离怪物使用简化表现。
- 大规模怪物采用数据驱动或 Mass Entity 等方案。

如果游戏规则要求 1,000 个怪物在同一时刻出现，可以提前创建并准备对象，在指定时机激活，同时控制激活阶段的组件和表现开销。

---

## 7. 分帧处理和异步处理的区别是什么？

★★★★★

| 对比项 | 分帧处理 | 异步处理 |
|---|---|---|
| 核心思想 | 将工作拆到多个帧 | 将工作与当前流程解耦 |
| 执行线程 | 可以始终在游戏线程 | 可以使用后台线程或异步系统 |
| 是否降低单帧峰值 | 可以 | 取决于等待和结果处理 |
| 是否减少总工作量 | 通常不会 | 通常不会 |
| 是否需要线程安全处理 | 同线程时通常不需要 | 跨线程时需要 |
| 典型场景 | 创建 Actor、注册组件 | 文件读取、数学计算、数据解析 |

实际项目中经常组合使用。

例如先异步加载怪物资源，再在游戏线程分帧创建怪物。

---

## 8. 为什么主线程耗时很高，但 CPU 使用率很低？

★★★★★

可能存在：

- 主线程被锁阻塞。
- 等待工作线程。
- 等待资源 IO。
- 等待渲染线程。
- 等待 GPU。
- 垂直同步。
- 单线程瓶颈，而其他 CPU 核心较空闲。

需要区分线程的实际执行时间和等待时间，再通过 Insights 追踪关键路径。

---

## 9. 对象池是否能够完全解决 GC 卡顿？

★★★★

不能。

对象池可以减少重复创建和销毁对象的成本，但池中的 UObject 依然存在。

如果对象池规模过大，还会增加：

- 常驻内存。
- GC 引用遍历压力。
- 对象管理成本。
- 重置逻辑成本。

因此需要控制对象池容量，结合实际峰值进行预热，并在合适阶段缩减长期闲置的对象。

---

## 10. 如何避免大量 AI 在同一帧执行逻辑？

★★★★

可以采用：

- 随机化首次 Timer 触发时间。
- 将怪物划分为多个更新组。
- 使用统一 AI Manager。
- 设置每帧最大更新数量和时间预算。
- 按照重要性动态调整更新频率。
- 对可以独立计算的任务进行并行处理。
- 将轮询改为事件驱动。

对于 Boss 和正在攻击玩家的怪物，需要保证关键决策和战斗判定的及时性。

---

## 11. 如何区分 CPU 卡顿和 GPU 卡顿？

★★★★★

先使用 `stat unit` 判断 Game、Draw、RHIT、GPU 的耗时变化。

CPU 卡顿重点查看 Unreal Insights 的线程时间线、任务依赖和函数调用。

GPU 卡顿重点查看 GPU 各渲染 Pass 的耗时，例如：

- BasePass。
- ShadowDepths。
- Translucency。
- Lighting。
- Niagara。
- PostProcessing。

还可以通过降低渲染分辨率、关闭特定特效等对照实验缩小问题范围。

---

## 12. 为什么做了多线程优化，性能反而更差？

★★★★★

常见原因：

- 任务粒度过小，调度开销超过计算收益。
- 频繁获取锁。
- 主线程立即等待后台任务。
- 数据复制开销过大。
- CPU Cache 命中率下降。
- False Sharing，伪共享。
- 工作线程过度竞争。
- 多线程任务完成后仍需集中合并大量结果。

需要通过 Unreal Insights 分析任务执行时间、调度延迟和依赖关系，判断是否真正缩短了关键路径。

---

## 13. 如何优化大量怪物同时死亡产生的卡顿？

★★★★★

将核心战斗结果与非关键表现处理拆分。

死亡状态、攻击取消和必要碰撞变更立即执行。

伤害数字、死亡特效、掉落物、尸体清理及对象回收采用对象池、分帧、表现合并和重要性分级。

同时避免大量重复广播、重复查询和同步资源加载。

---

## 14. 如何验证卡顿优化是否真正有效？

★★★★★

固定以下测试条件：

- 相同设备。
- 相同画质。
- 相同分辨率。
- 相同玩法流程。
- 相同怪物数量。
- 相同技能组合。
- 相同缓存条件。
- 相近温度和电源状态。

分别记录：

| 指标 | 优化前 | 优化后示例 |
|---|---:|---:|
| 平均 FPS | 58 | 59 |
| P99 帧耗时 | 42 ms | 20 ms |
| P99.9 帧耗时 | 105 ms | 29 ms |
| 最大帧耗时 | 180 ms | 38 ms |
| 每10分钟超过50 ms的帧数 | 32 | 0 |
| 内存峰值 | 3.2 GB | 3.5 GB |

这组假设数据中，平均 FPS 只提升了 1 帧，但长帧数量大幅下降，玩家体验可能明显改善。

同时内存增加了 300 MB，需要确认是否仍符合目标设备的内存预算。

---

# 二十一、面试时如何完整回答卡顿优化问题

如果面试官直接问：

> 你在 UE5 项目中是如何进行卡顿优化的？

可以按照下面的思路回答。

**第一，定位问题。**

我会先区分持续低帧率、偶发长帧和画面呈现不均匀的问题。使用 `stat unit` 和 `stat unitgraph` 初步判断，再通过 Unreal Insights 抓取长帧前后的 CPU、GPU、资源加载和任务时间线，定位关键路径，区分实际计算耗时与线程等待。

**第二，针对资源加载进行优化。**

通过 Asset Manager、软引用和异步加载管理资源，在进入战斗区域、角色加入队伍以及 Boss 转阶段之前提前准备资源，同时控制资源初始化和组件注册的单帧开销。

**第三，解决首次使用卡顿。**

重点检查 PSO 创建、Niagara 初始化、动态材质创建和技能表现资源加载，通过 PSO 预缓存、对象池预热以及冷缓存测试解决首次使用问题。

**第四，控制 CPU 和 GC 峰值。**

减少临时 UObject，复用容器内存，对高频创建销毁的对象使用对象池，对大量 Actor 创建和 AI 更新使用时间切片、错峰执行及重要性分级，对独立计算任务使用多线程，并避免主线程同步等待。

**第五，控制 GPU 峰值。**

针对动作游戏多人同时释放技能的情况，重点优化透明过度绘制、Niagara 粒子数量、动态阴影和后处理，通过特效预算和动态画质控制 GPU 峰值。

**第六，验证优化效果。**

在目标设备上对比优化前后的 P99、P99.9、最大帧耗时、卡顿次数以及内存峰值，同时进行首次运行、重复运行和长时间运行测试，确保优化没有引入新的加载延迟、内存问题或战斗逻辑错误。

---

# 二十二、最终总结

UE5 卡顿优化最值得掌握的内容，可以浓缩为下面这张表。

| 卡顿现象 | 优先排查方向 |
|---|---|
| 第一次释放技能卡顿 | 同步加载、PSO、特效初始化 |
| 每隔几十秒卡顿 | GC、Timer、自动存档 |
| 大量怪物出现卡顿 | SpawnActor、组件注册、AI 初始化 |
| 大量怪物死亡卡顿 | 对象销毁、死亡特效、掉落物 |
| 高速跑图卡顿 | World Partition、IO、组件注册 |
| 镜头快速旋转卡顿 | 资源流送、渲染负载、PSO |
| 多人释放大招卡顿 | Niagara、Overdraw、动态光影 |
| 打开背包卡顿 | Widget 创建、图标加载、布局重建 |
| 主线程很慢但 CPU 使用率低 | 同步等待、锁、IO、GPU |
| 游戏运行越久越卡 | 内存增长、资源泄漏、发热降频 |
| FPS 很高但画面不流畅 | Frame Pacing、VSync、相机更新 |
| 其他玩家移动卡顿 | 网络抖动、插值、位置纠正 |

**记住卡顿优化最核心的一句话：尽量避免在玩家进行关键操作的某一帧，集中执行大量昂贵工作，或者等待某项尚未准备完成的工作。**

对于 UE5 动作游戏客户端社招面试，建议优先深入掌握以下六个专项：

1. **Unreal Insights 卡顿定位与关键路径分析。**
2. **资源异步加载、预加载与分帧初始化。**
3. **Shader、PSO 编译与首次使用卡顿。**
4. **UObject、GC、对象池与内存分配。**
5. **World Partition 场景流送与组件注册。**
6. **战斗峰值控制、任务调度与多线程同步。**
