# UE5 多线程详解（原理、底层架构、C++ 实战、性能优化、面试题）

在 UE5 中，多线程是游戏性能优化非常核心的一部分，尤其是《鸣潮》这类大型开放世界动作游戏，涉及大量角色、怪物 AI、骨骼动画、物理碰撞、技能计算、资源加载以及场景渲染。

如果全部放在游戏主线程中执行，很容易造成帧率下降、战斗卡顿、加载卡顿等问题。

下面以 **UE5 中高级游戏客户端开发、动作游戏战斗开发以及技术面试** 为背景，从基础原理一直讲到底层实现。

---

# 一、UE5 多线程核心知识点

建议优先掌握以下内容。

| 知识点 | 中文解释 | 面试重要程度 |
|---|---|---|
| Game Thread | 游戏主线程 | ★★★★★ |
| Render Thread | 渲染线程 | ★★★★★ |
| RHI Thread | 渲染硬件接口线程 | ★★★★★ |
| Worker Thread | 工作线程 | ★★★★★ |
| TaskGraph | 任务图系统 | ★★★★★ |
| UE::Tasks | UE5 新任务系统 | ★★★★★ |
| AsyncTask | 异步任务与线程切换 | ★★★★★ |
| Async | 异步执行与结果获取 | ★★★★★ |
| ParallelFor | 并行循环 | ★★★★★ |
| FRunnable | 自定义线程 | ★★★★ |
| Thread Pool | 线程池 | ★★★★★ |
| Mutex | 互斥锁 | ★★★★★ |
| Atomic | 原子操作 | ★★★★★ |
| Deadlock | 死锁 | ★★★★★ |
| Race Condition | 竞态条件 | ★★★★★ |
| UObject 线程安全 | UObject 生命周期与并发访问 | ★★★★★ |
| 异步资源加载 | AssetManager、StreamableManager | ★★★★★ |
| 动画多线程 | 动画更新与骨骼求值 | ★★★★★ |
| Unreal Insights | 多线程性能分析 | ★★★★★ |
| False Sharing | 伪共享 | ★★★★ |

其中最重要的是理解三个问题。

- **哪些工作可以放到其他线程执行？**
- **多个线程之间如何安全地传递数据？**
- **如何避免主线程等待其他线程，从而真正提升性能？**

---

# 二、为什么游戏需要多线程？

## 2.1 单线程执行的问题

假设一款动作游戏，每帧需要执行以下逻辑。

| 游戏模块 | 假设耗时 |
|---|---:|
| 玩家输入处理 | 0.5 ms |
| 角色移动 | 1.5 ms |
| 怪物 AI | 4 ms |
| 技能与战斗计算 | 3 ms |
| 骨骼动画 | 5 ms |
| 物理计算 | 3 ms |
| 渲染准备 | 6 ms |
| 合计 | 23 ms |

假设这些工作全部串行执行，并且没有其他瓶颈。

那么帧率为：

\[
FPS=\frac{1000}{23}\approx43.48
\]

想达到不同帧率，每帧能够使用的时间为：

| 目标帧率 | 每帧时间预算 |
|---|---:|
| 30 FPS | 33.33 ms |
| 60 FPS | 16.67 ms |
| 90 FPS | 11.11 ms |
| 120 FPS | 8.33 ms |
| 144 FPS | 6.94 ms |

如果目标是 60 FPS，23 ms 显然已经超出预算。

---

## 2.2 多线程如何优化？

可以将相互独立的计算分配给不同的 CPU 核心。

例如：

```mermaid
flowchart TD
    A["游戏主线程收集数据"] --> B["工作线程 1<br/>怪物 AI 计算"]
    A --> C["工作线程 2<br/>骨骼动画计算"]
    A --> D["工作线程 3<br/>战斗目标筛选"]
    A --> E["游戏主线程<br/>其他游戏逻辑"]
    B --> F["汇总计算结果"]
    C --> F
    D --> F
    E --> F
    F --> G["应用结果并继续执行"]
```

假设存在三个独立任务。

- AI 计算 4 ms
- 动画计算 5 ms
- 战斗计算 3 ms

串行执行需要：

\[
T_{串行}=4+5+3=12ms
\]

理想并行执行需要：

\[
T_{并行}=\max(4,5,3)=5ms
\]

实际执行还需要考虑任务创建、线程调度、数据复制、线程同步以及 CPU 资源竞争。

因此不一定能达到理论上的 5 ms。

---

## 2.3 多线程、并发、并行、异步的区别

这是非常常见的面试基础题。

| 名词 | 英文 | 含义 |
|---|---|---|
| 多线程 | Multithreading | 程序中存在多个执行线程 |
| 并发 | Concurrency | 多个任务在一段时间内交替或同时推进 |
| 并行 | Parallelism | 多个任务在同一时刻真正同时执行 |
| 异步 | Asynchronous | 发起工作后，调用方可以继续执行其他逻辑 |
| 同步 | Synchronous | 调用方需要在当前流程中获得执行结果 |
| 阻塞 | Blocking | 当前执行线程等待某个条件满足 |

### 多线程就一定是并行吗？

不一定。

假设 CPU 只有一个核心，它也可以运行多个线程。

操作系统通过时间片轮转，在不同线程之间不断切换执行。

这种情况下存在并发，但没有真正的多核并行。

### 异步就一定是多线程吗？

也不一定。

例如：

```cpp
GetWorldTimerManager().SetTimer(
    TimerHandle,
    this,
    &AMyCharacter::ExecuteSkill,
    1.0f,
    false
);
```

这个函数会延迟 1 秒执行。

它具备异步延迟执行的效果，但回调通常仍然在游戏主线程中执行。

同理，蓝图中的 `Delay` 节点也不会因此创建一个新的操作系统线程。

**异步描述任务的执行和结果获取方式，多线程描述程序的执行资源。**

---

# 三、UE5 整体线程架构

这是 UE5 多线程中最重要的一张架构图。

```mermaid
flowchart TD
    A["UE5 引擎"] --> B["Game Thread<br/>游戏主线程"]
    A --> C["Render Thread<br/>渲染线程"]
    A --> D["任务调度系统"]
    A --> E["资源加载与 I/O 系统"]
    A --> F["音频系统"]

    B --> G["Actor、Component、Gameplay"]
    B --> H["输入、技能、网络逻辑"]
    B --> D

    D --> I["Worker Thread 1"]
    D --> J["Worker Thread 2"]
    D --> K["Worker Thread N"]

    I --> L["AI、动画、物理、批量计算"]
    J --> L
    K --> L

    B -->|"提交渲染数据"| C
    C --> M["RHI Thread<br/>渲染硬件接口线程"]
    M --> N["GPU"]
```

这里是逻辑架构示意。实际线程数量、任务分配、物理及资源加载方式会受到平台、引擎版本和运行配置影响。

## 3.1 常见线程及职责

| 线程 | 中文名称 | 主要职责 |
|---|---|---|
| Game Thread | 游戏主线程 | 游戏逻辑、Actor、组件、蓝图、输入 |
| Render Thread | 渲染线程 | 场景渲染、组织绘制命令 |
| RHI Thread | 渲染硬件接口线程 | 处理底层图形 API 命令 |
| Worker Thread | 工作线程 | 执行各种并行计算任务 |
| Async Loading Thread | 异步加载线程 | 资源包加载、反序列化等工作 |
| Audio Thread | 音频逻辑线程 | 音频相关逻辑 |
| Audio Render Thread | 音频渲染线程 | 音频混合与输出计算 |
| Physics 相关线程或任务 | 物理计算 | Chaos 物理模拟与相关任务 |
| I/O 相关线程 | 输入输出线程 | 文件读取、资源数据传输 |

需要注意，UE5 中的 AI、动画、物理等系统不一定各自拥有固定的独立线程。大量计算会通过任务系统提交给共享的工作线程执行。

---

# 四、Game Thread 游戏主线程

## 4.1 Game Thread 负责什么？

Game Thread，简称 GT，是 UE 游戏运行过程中最核心的线程。

常见职责包括：

- 玩家输入处理
- Actor 生命周期管理
- Actor 和 Component 的常规 Tick
- 蓝图事件执行
- Gameplay 游戏逻辑
- GAS 技能激活与属性修改
- 角色移动逻辑
- AI 决策结果应用
- 网络复制与 RPC 的游戏逻辑处理
- UI 更新
- 向渲染系统提交数据

例如：

```cpp
void AMyCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    // 更新角色状态
    UpdateCharacterState();

    // 更新技能逻辑
    UpdateSkill();

    // 更新战斗状态
    UpdateCombat();
}
```

默认情况下，这些逻辑在 Game Thread 执行。

---

## 4.2 游戏主线程底层调用过程

下面是简化后的主循环调用链，省略了编辑器、平台和其他模块的分支。

```mermaid
flowchart TD
    A["GuardedMain"] --> B["FEngineLoop::Tick"]
    B --> C["UGameEngine::Tick"]
    C --> D["UWorld::Tick"]
    D --> E["FTickTaskManager"]
    E --> F["执行各个 Tick Group"]
    F --> G["Actor Tick"]
    F --> H["Component Tick"]
    F --> I["物理及其他系统更新"]
    G --> J["游戏逻辑执行"]
    H --> J
```

建议重点阅读以下引擎源码文件。

| 源码文件 | 主要内容 |
|---|---|
| `LaunchEngineLoop.cpp` | 引擎主循环 |
| `GameEngine.cpp` | 游戏引擎更新 |
| `LevelTick.cpp` | World 更新与 Tick 流程 |
| `TickTaskManager.cpp` | Tick 任务调度 |
| `Actor.cpp` | Actor 生命周期与更新 |
| `ActorComponent.cpp` | 组件生命周期与更新 |

这些文件通常位于 `Engine/Source/Runtime` 下相应模块的 `Private` 目录中。

---

## 4.3 为什么很多操作必须在 Game Thread 执行？

因为游戏世界存在大量相互关联的可变数据。

例如角色释放技能时：

```cpp
void AMyCharacter::ReleaseSkill()
{
    // 修改角色状态
    CurrentState = ECharacterState::Attack;

    // 扣除体力
    Stamina -= 20;

    // 播放攻击动画
    PlayAnimMontage(AttackMontage);

    // 创建技能特效
    SpawnSkillEffect();

    // 开启攻击判定
    EnableAttackCollision();
}
```

如果多个线程同时操作这个角色，可能产生以下问题。

| 线程 A | 线程 B | 可能的问题 |
|---|---|---|
| 播放攻击动画 | 播放死亡动画 | 状态冲突 |
| 扣除体力 | 恢复体力 | 数据竞争 |
| 查询 Actor | 销毁 Actor | 访问失效对象 |
| 遍历组件 | 删除组件 | 容器失效 |
| 修改角色位置 | 进行移动更新 | 位置错误 |

因此，在普通 Gameplay 开发中，推荐明确划分数据所有权。

**Game Thread 管理游戏对象和游戏状态，Worker Thread 负责可以独立执行的数据计算。**

---

# 五、Render Thread 和 RHI Thread

## 5.1 Render Thread 渲染线程

Render Thread，简称 RT。

主要负责将游戏世界中的可渲染信息组织成绘制工作。

包括：

- 场景可见性处理
- 渲染对象管理
- 阴影渲染
- Base Pass
- 光照计算的命令组织
- 后处理
- Mesh Draw Command
- 渲染资源管理
- 向 RHI 提交命令

部分渲染准备工作也会继续并行分发给 Worker Thread。

---

## 5.2 RHI Thread 渲染硬件接口线程

RHI 全称为：

**Rendering Hardware Interface（渲染硬件接口）**

它对不同平台的图形 API 进行抽象。

例如：

- DirectX 12
- Vulkan
- Metal

```mermaid
flowchart TD
    A["Game Thread<br/>更新游戏世界"] --> B["Render Thread<br/>构建渲染命令"]
    B --> C["RHI 命令列表"]
    C --> D["RHI Thread<br/>转换与执行命令"]
    D --> E["DirectX 12 / Vulkan / Metal"]
    E --> F["GPU 执行渲染"]
```

RHI Thread 是否独立启用，取决于具体平台、图形后端及运行配置。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/graphics-programming-overview-for-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 5.3 游戏线程和渲染线程为什么可以同时执行？

因为它们可以采用流水线方式工作。

假设：

- 游戏线程耗时 6 ms
- 渲染线程耗时 5 ms
- RHI 线程耗时 2 ms
- GPU 耗时 8 ms

理想情况下，不同线程可以处理不同帧的数据。

| 时间阶段 | Game Thread | Render Thread | RHI Thread | GPU |
|---|---|---|---|---|
| 阶段 1 | 第 1 帧 | — | — | — |
| 阶段 2 | 第 2 帧 | 第 1 帧 | — | — |
| 阶段 3 | 第 3 帧 | 第 2 帧 | 第 1 帧 | — |
| 阶段 4 | 第 4 帧 | 第 3 帧 | 第 2 帧 | 第 1 帧 |
| 阶段 5 | 第 5 帧 | 第 4 帧 | 第 3 帧 | 第 2 帧 |

这是理想流水线示意，实际引擎并不强制每个阶段恰好落后一整帧。

在流水线稳定运行、没有额外同步开销的情况下，吞吐量对应的帧时间近似为：

\[
T_{Frame}\approx\max(T_{GT},T_{RT},T_{RHI},T_{GPU})
\]

因此：

\[
T_{Frame}\approx8ms
\]

理论吞吐量约为：

\[
FPS\approx125
\]

但输入到最终显示的端到端延迟，还受到流水线深度、帧同步、显示刷新以及 GPU 排队的影响。

### 高频面试题

**为什么 Game Thread 10 ms、Render Thread 8 ms、GPU 12 ms，最终不是 30 ms？**

因为它们可以重叠执行。在稳定流水线且没有其他限制的条件下，帧率通常主要受最慢阶段和关键依赖路径影响。

---

## 5.4 游戏线程和渲染线程如何保证数据安全？

这是非常重要的 UE 底层设计。

假设游戏线程中存在：

```cpp
UStaticMeshComponent
```

渲染线程需要读取它的位置、模型、材质等信息。

如果渲染线程直接操作正在被游戏线程修改的组件，就可能出现数据竞争，甚至访问已经被销毁的 UObject。

UE 使用了非常重要的设计机制。

### Scene Proxy（场景代理）

| 游戏线程对象 | 渲染线程对应对象 |
|---|---|
| `UPrimitiveComponent` | `FPrimitiveSceneProxy` |
| `UStaticMeshComponent` | `FStaticMeshSceneProxy` |
| `USkeletalMeshComponent` | `FSkeletalMeshSceneProxy` |
| `ULightComponent` | `FLightSceneProxy` |

```mermaid
flowchart TD
    subgraph GT["Game Thread"]
        A["UStaticMeshComponent"]
        B["位置、材质、模型等游戏数据"]
        A --> B
    end

    subgraph RT["Render Thread"]
        C["FStaticMeshSceneProxy"]
        D["渲染线程需要的数据"]
        C --> D
    end

    B -->|"复制数据或提交渲染命令"| C
    D --> E["生成绘制命令"]
```

两个线程分别管理各自的数据，通过明确的数据传递机制进行通信。

Epic 在多线程渲染文档中也专门以 Scene Proxy 持有 Actor 并跨线程读取数据为例，说明了竞态与 GC 风险。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/threaded-rendering-in-unreal-engine?utm_source=chatgpt.com)

这种设计同样非常适合战斗系统、AI 系统和动画系统。

---

## 5.5 如何向渲染线程发送任务？

使用：

```cpp
ENQUEUE_RENDER_COMMAND
```

例如：

```cpp
#include "RenderingThread.h"

void UpdateRenderData()
{
    // 在游戏线程准备数据
    const FVector Position(100, 200, 300);

    // 将任务加入渲染命令队列
    ENQUEUE_RENDER_COMMAND(UpdateMyRenderData)(
        [Position](FRHICommandListImmediate& RHICmdList)
        {
            // 在渲染线程上下文中执行
            check(IsInRenderingThread());

            // 使用复制过来的数据
            // 在这里更新对应的渲染资源
        }
    );

    // 游戏线程可以继续执行后续逻辑
}
```

这里最重要的是：

```cpp
[Position]
```

使用值捕获，把需要的数据复制到任务中。

如果捕获的是指针，即使采用值捕获，也只是复制了指针地址，仍然需要保证指针指向对象的生命周期。

### FlushRenderingCommands

```cpp
FlushRenderingCommands();
```

这个函数用于等待此前提交的相关渲染命令被渲染线程处理。

频繁调用会破坏游戏线程和渲染线程之间的并行执行。

通常用于某些特殊资源销毁、编辑器操作、初始化或必须同步的场景。

它也不等同于等待 GPU 完成全部工作。

---

# 六、Worker Thread 与线程池

## 6.1 什么是 Worker Thread？

Worker Thread 即工作线程。

它专门用于执行调度系统分配的任务。

例如：

- 怪物 AI 评分
- 大量距离计算
- 动画骨骼求值
- 部分物理计算
- 数据解析
- 大批量数学运算
- 程序化地形计算
- 部分渲染准备工作

---

## 6.2 为什么需要线程池？

假设一款游戏中有 1000 只怪物。

如果每只怪物都创建一个线程：

```cpp
for (int32 i = 0; i < 1000; ++i)
{
    // 每只怪物创建一个线程
    CreateThreadForMonster(i);
}
```

会带来很大的额外开销。

包括：

- 创建线程的系统调用开销
- 销毁线程的开销
- 每个线程的栈内存
- 操作系统调度开销
- CPU 上下文切换
- CPU 缓存命中率下降

因此，通常使用线程池。

### Thread Pool（线程池）

提前创建一定数量的工作线程，反复利用这些线程执行任务。

```mermaid
flowchart TD
    A["1000 只怪物"] --> B["生成若干批次计算任务"]
    B --> C["任务队列与调度器"]
    C --> D["Worker 1"]
    C --> E["Worker 2"]
    C --> F["Worker 3"]
    C --> G["Worker N"]
    D --> H["汇总计算结果"]
    E --> H
    F --> H
    G --> H
    H --> I["游戏线程应用结果"]
```

例如将 1000 只怪物分成 20 批，每批处理 50 只。

由多个工作线程不断领取任务。

实际批次数量需要结合单个任务耗时以及目标设备测试决定。

---

## 6.3 线程与任务的区别

这是理解 UE 多线程架构的关键。

| 对比 | Thread 线程 | Task 任务 |
|---|---|---|
| 本质 | 操作系统执行单元 | 一段需要执行的工作 |
| 创建成本 | 相对较高 | 相对较低 |
| 生命周期 | 通常较长 | 通常较短 |
| 数量 | 通常有限 | 可以很多 |
| 调度 | 主要由操作系统负责 | UE 任务调度器负责分配 |
| 典型用途 | 持续运行的后台服务 | AI、动画、批量计算 |

可以将线程理解为工人，任务理解为工人需要完成的工作。

1000 个任务完全可以由 8 个工作线程依次完成。

---

## 6.4 UE 中的线程池有哪些？

需要区分以下两类执行体系。

| 执行体系 | 典型 API | 特点 |
|---|---|---|
| 任务调度系统 | `UE::Tasks`、TaskGraph、`ParallelFor` | 适合大量短任务与任务依赖 |
| 队列线程池 | `GThreadPool`、`FQueuedThreadPool` | 适合一般后台异步工作 |
| 独立线程 | `FRunnableThread` | 适合长生命周期的专用工作 |

**UE::Tasks 和 TaskGraph 共用底层调度器及工作线程。** `Async(EAsyncExecution::ThreadPool, ...)` 则使用全局队列线程池。不要简单地将这些 API 理解成同一个任务队列。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/tasks-systems-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 七、TaskGraph 任务图系统

这是 UE 多线程面试的核心内容之一。

## 7.1 什么是 TaskGraph？

TaskGraph 通过任务之间的依赖关系，将复杂工作拆分成多个可以并行执行的小任务。

其核心数据结构可以理解为：

**DAG（Directed Acyclic Graph，有向无环图）**

例如，角色进行一次攻击。

需要执行：

1. 获取攻击者数据。
2. 获取敌人数据。
3. 计算距离。
4. 计算攻击角度。
5. 计算目标优先级。
6. 汇总结果。
7. 应用攻击结果。

其中部分任务可以同时执行。

```mermaid
flowchart TD
    A["收集战斗数据"] --> B["距离计算"]
    A --> C["攻击角度计算"]
    A --> D["目标优先级计算"]
    B --> E["汇总候选目标"]
    C --> E
    D --> E
    E --> F["游戏线程复核与应用"]
```

B、C、D 三个任务相互独立，可以并行。

E 必须等待 B、C、D 都完成。

F 必须在 E 完成后执行。

这就是任务图的基本思想。

---

## 7.2 TaskGraph 相关核心类

| 类型 | 中文解释 |
|---|---|
| `FTaskGraphInterface` | TaskGraph 调度系统接口 |
| `TGraphTask` | 图任务模板 |
| `FGraphEvent` | 任务完成事件 |
| `FGraphEventRef` | 任务完成事件的引用 |
| `FGraphEventArray` | 多个任务事件组成的数组 |
| `FFunctionGraphTask` | 使用函数或 Lambda 创建的任务 |
| `ENamedThreads` | 指定任务执行的线程类型 |

---

## 7.3 使用 TaskGraph 创建任务

```cpp
#include "Async/TaskGraphInterfaces.h"

void ExecuteTaskGraph()
{
    // 创建一个后台计算任务
    FGraphEventRef Task =
        FFunctionGraphTask::CreateAndDispatchWhenReady(
            []()
            {
                // 执行数学运算
                double Result = 0;

                for (int32 i = 0; i < 100000; ++i)
                {
                    Result += FMath::Sqrt(double(i));
                }

                UE_LOG(
                    LogTemp,
                    Log,
                    TEXT("Result = %f"),
                    Result
                );
            },
            TStatId(),
            nullptr,
            ENamedThreads::AnyBackgroundThreadNormalTask
        );

    // 当前线程可继续执行其他工作
}
```

这里的：

```cpp
FGraphEventRef Task
```

保存的是任务完成事件的引用，可以用于判断任务是否完成、建立依赖或等待任务。

---

## 7.4 TaskGraph 如何处理任务依赖？

```cpp
void ExecuteCombatTasks()
{
    // 任务 A：距离计算
    FGraphEventRef DistanceTask =
        FFunctionGraphTask::CreateAndDispatchWhenReady(
            []()
            {
                // 计算所有候选目标的距离
            },
            TStatId(),
            nullptr,
            ENamedThreads::AnyNormalThreadNormalTask
        );

    // 任务 B：角度计算
    FGraphEventRef AngleTask =
        FFunctionGraphTask::CreateAndDispatchWhenReady(
            []()
            {
                // 计算所有候选目标的攻击角度
            },
            TStatId(),
            nullptr,
            ENamedThreads::AnyNormalThreadNormalTask
        );

    // 收集前置任务
    FGraphEventArray Prerequisites;

    Prerequisites.Add(DistanceTask);
    Prerequisites.Add(AngleTask);

    // 任务 C：等 A 和 B 都完成后执行
    FGraphEventRef FinishTask =
        FFunctionGraphTask::CreateAndDispatchWhenReady(
            []()
            {
                // 在游戏线程汇总结果
                check(IsInGameThread());
            },
            TStatId(),
            &Prerequisites,
            ENamedThreads::GameThread
        );
}
```

这里最重要的地方是：

```cpp
&Prerequisites
```

它告诉任务调度器，最后一个任务必须等前置任务执行完成才能开始。

Game Thread 不需要主动停下来等待。

---

# 八、UE::Tasks —— UE5 新任务系统

在现代 UE5 C++ 开发中，建议重点掌握 `UE::Tasks`。

它提供了更方便的任务创建、任务依赖、结果返回和任务组合机制。

Epic 官方说明，Tasks System 在 TaskGraph 的基础上改进了任务编程接口，并且两者共享底层调度系统。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/tasks-systems-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

## 8.1 核心 API

| API | 作用 |
|---|---|
| `UE::Tasks::Launch` | 创建并启动任务 |
| `UE::Tasks::FTask` | 无返回值任务句柄 |
| `UE::Tasks::TTask<T>` | 带返回值任务句柄 |
| `IsCompleted()` | 判断任务是否完成 |
| `Wait()` | 等待任务完成 |
| `GetResult()` | 获取任务返回值 |
| `Prerequisites()` | 设置多个前置任务 |
| `AddNested()` | 添加嵌套任务 |
| `FTaskEvent` | 任务事件 |
| `FPipe` | 让多个任务串行执行 |
| `ETaskPriority` | 任务调度优先级 |

---

## 8.2 创建一个普通异步任务

```cpp
#include "Tasks/Task.h"

void StartMyTask()
{
    UE::Tasks::FTask Task =
        UE::Tasks::Launch(
            UE_SOURCE_LOCATION,
            []()
            {
                // 执行后台计算
                UE_LOG(
                    LogTemp,
                    Log,
                    TEXT("Task Running")
                );
            }
        );

    // 继续执行其他逻辑
}
```

其中：

```cpp
UE_SOURCE_LOCATION
```

用于提供任务调试信息，方便定位任务来源和性能分析。

注意，即使局部变量 `Task` 离开作用域，也不代表任务会被取消。任务系统会持有执行任务所需要的内部引用。

---

## 8.3 创建带返回值的任务

```cpp
#include "Tasks/Task.h"

void CalculateDistance()
{
    const FVector PlayerPos(0, 0, 0);
    const FVector EnemyPos(300, 400, 0);

    UE::Tasks::TTask<double> DistanceTask =
        UE::Tasks::Launch(
            UE_SOURCE_LOCATION,
            [PlayerPos, EnemyPos]()
            {
                // 使用复制过来的位置进行计算
                return FVector::Dist(PlayerPos, EnemyPos);
            }
        );

    // 主线程执行其他不依赖结果的逻辑
    UpdateOtherLogic();

    // 获取最终结果
    const double Distance = DistanceTask.GetResult();

    // 此时 Distance 为 500
}
```

这里有一个非常重要的问题。

```cpp
DistanceTask.GetResult();
```

如果此时任务尚未完成，当前调用流程需要等待任务完成。

因此，如果刚提交任务就立即获取结果，可能会失去大部分异步收益。

`GetResult()` 返回任务内部结果的引用，使用时也要注意任务句柄及结果的生命周期。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/tasks-system-references-in-unreal-engine?utm_source=chatgpt.com)

---

## 8.4 为什么创建了多线程却没有提升性能？

假设存在一批怪物目标评分工作。

- 收集数据需要 1 ms。
- 单线程完成评分需要 8 ms。
- 其他独立逻辑需要 4 ms。
- 应用结果需要 1 ms。
- 派发任务额外需要 0.4 ms。

下面可以调整任务并行份数和工作线程排队时间，观察主线程的等待变化。这里使用理想均分任务的教学模型，数值并非真实 UE 项目的实测数据。







关键在于尽量让工作线程的计算与游戏主线程的其他工作重叠，并且在真正需要计算结果时再进行汇合。

---

## 8.5 使用任务依赖代替主动等待

```cpp
#include "Tasks/Task.h"

void ExecuteTaskDependency()
{
    using namespace UE::Tasks;

    // 任务 A：计算距离评分
    TTask<int32> TaskA = Launch(
        UE_SOURCE_LOCATION,
        []()
        {
            return 100;
        }
    );

    // 任务 B：计算仇恨评分
    TTask<int32> TaskB = Launch(
        UE_SOURCE_LOCATION,
        []()
        {
            return 200;
        }
    );

    // 任务 C：依赖任务 A 和任务 B
    TTask<int32> TaskC = Launch(
        UE_SOURCE_LOCATION,
        [TaskA, TaskB]() mutable
        {
            // 此任务开始执行时，
            // 前置任务已经完成
            return TaskA.GetResult()
                + TaskB.GetResult();
        },
        Prerequisites(TaskA, TaskB)
    );

    // 此处没有主动等待
    // 实际项目可以将 TaskC 保存为成员变量
    // 在之后需要结果时进行检查
}
```

相比在任务 C 中主动等待 A、B，使用前置依赖可以让调度器先执行其他就绪任务。

---

## 8.6 AddNested 嵌套任务

假设任务 A 在执行过程中创建了任务 B。

如果没有额外设置，任务 A 的任务体执行结束时，B 可能还没有完成。

```cpp
using namespace UE::Tasks;

FTask ParentTask = Launch(
    UE_SOURCE_LOCATION,
    []()
    {
        FTask ChildTask = Launch(
            UE_SOURCE_LOCATION,
            []()
            {
                // 子任务执行复杂计算
            }
        );

        // 将子任务加入父任务的完成依赖
        AddNested(ChildTask);
    }
);
```

此时父任务的任务体可以提前结束，但只有嵌套任务也完成，父任务才会被标记为整体完成。

适合动态拆分任务。

例如：

- 一个怪物管理任务动态创建多个区域更新任务。
- 一个地形生成任务动态生成多个区块计算任务。
- 一个动画处理任务进一步拆分多个计算阶段。

---

## 8.7 FPipe 串行任务管道

假设有三个任务需要修改同一个普通 C++ 数据对象。

直接并行执行会产生数据竞争。

可以通过 `FPipe` 限制同一批任务之间的并发。

```cpp
#include "Tasks/Pipe.h"

// 实际项目中通常作为长期存活的成员变量
UE::Tasks::FPipe DataPipe{ UE_SOURCE_LOCATION };

void UpdateData()
{
    DataPipe.Launch(
        UE_SOURCE_LOCATION,
        []()
        {
            // 修改共享数据
        }
    );

    DataPipe.Launch(
        UE_SOURCE_LOCATION,
        []()
        {
            // 修改同一份共享数据
        }
    );
}
```

同一个 Pipe 内的任务不会同时执行。

需要注意：

- Pipe 不保证所有任务始终在同一个操作系统线程执行。
- 存在前置依赖时，实际执行顺序可能与提交顺序不同。
- 共享数据的其他访问也需要遵守相同的同步规则。

因此，它适合需要串行访问的普通数据处理，不适合直接替代要求在 Game Thread 上执行的操作。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/tasks-systems-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 九、UE5 任务调度系统底层原理

这一部分是中高级 UE 客户端开发比较重要的知识。

## 9.1 任务提交之后发生了什么？

当调用：

```cpp
UE::Tasks::Launch(...)
```

底层可以简化理解为以下过程。

```mermaid
flowchart TD
    A["Launch 创建任务"] --> B["分配任务对象并保存 Lambda"]
    B --> C["注册前置任务依赖"]
    C --> D{"前置任务是否完成"}
    D -->|"否"| E["等待依赖解除"]
    E --> D
    D -->|"是"| F["提交给底层调度器"]
    F --> G["工作线程获取任务"]
    G --> H["执行任务体"]
    H --> I["保存返回结果"]
    I --> J["处理嵌套任务与完成状态"]
    J --> K["通知后续依赖任务"]
    K --> L["释放相应任务引用"]
```

上图描述的是概念执行流程，等待依赖通常由任务完成通知驱动，无须持续轮询。具体实现与函数调用细节会随 UE5 小版本变化。

---

## 9.2 引擎源码主要位置

以现代 UE5 源码目录为例。

| 源码路径，相对于 `Runtime/Core` | 主要作用 |
|---|---|
| `Public/Tasks/Task.h` | 新任务系统的公开接口 |
| `Public/Tasks/TaskPrivate.h` | 任务内部数据结构 |
| `Public/Tasks/Pipe.h` | 串行任务管道 |
| `Public/Async/TaskGraphInterfaces.h` | TaskGraph 接口 |
| `Private/Async/TaskGraph.cpp` | TaskGraph 实现 |
| `Public/Async/Fundamental/Scheduler.h` | 底层调度器 |
| `Private/Async/Fundamental/Scheduler.cpp` | 调度器实现 |
| `Public/Async/ParallelFor.h` | 并行循环 |
| `Public/Async/Async.h` | Async 与 AsyncTask |
| `Public/HAL/Runnable.h` | 自定义线程执行接口 |
| `Public/HAL/RunnableThread.h` | 底层线程封装 |

重点关注以下类型。

```cpp
UE::Tasks::FTask
UE::Tasks::TTask
UE::Tasks::Private::FTaskBase

LowLevelTasks::FTask
LowLevelTasks::FScheduler
```

`FTaskBase` 管理任务相关的依赖、引用和执行状态，`FScheduler` 属于底层调度系统。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FTaskBase_1?utm_source=chatgpt.com)

---

## 9.3 Work Stealing 工作窃取

这是现代任务调度系统常用的负载均衡思想。

假设存在 4 个工作线程。

| 工作线程 | 待执行任务数量 |
|---|---:|
| Worker 1 | 20 |
| Worker 2 | 10 |
| Worker 3 | 0 |
| Worker 4 | 0 |

如果任务只能由原来的线程执行，那么 Worker 3 和 Worker 4 就会处于空闲状态。

工作窃取允许空闲线程从其他线程可共享的任务队列中获取任务。

```mermaid
flowchart TD
    A["Worker 1<br/>大量待执行任务"] --> B["本地任务队列"]
    C["Worker 2<br/>部分待执行任务"] --> D["本地任务队列"]
    E["Worker 3<br/>当前空闲"] -->|"获取可执行任务"| B
    F["Worker 4<br/>当前空闲"] -->|"获取可执行任务"| D
```

收益包括：

- 提高 CPU 利用率。
- 减少工作线程空闲时间。
- 降低任务分配不均造成的性能损失。
- 减少所有线程竞争单一全局队列的压力。

但具有明确线程亲和性限制的任务，例如指定 Game Thread 的任务，不能随意交给普通 Worker 执行。

---

## 9.4 为什么不建议在任务中大量 Wait？

假设 8 个工作线程全部执行以下逻辑。

```cpp
// 示意代码
void WorkerTask()
{
    auto ChildTask = CreateAnotherTask();

    ChildTask.Wait();
}
```

如果所有工作线程都占用着执行资源，并且同时等待其他尚未执行的任务，就可能产生任务饥饿、严重等待，甚至在特定依赖结构下导致死锁。

UE 的调度器具有相应的等待处理机制。

特别需要注意版本差异，Epic 从 UE5.5 开始弃用了原有的 Busy Waiting（忙等待）机制，引入 Oversubscription（超额调度）机制，在等待期间可以唤醒其他线程继续处理工作。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/tasks-systems-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

但调度器的改进无法解决所有循环依赖问题。

实际项目仍然应该优先使用任务依赖。

---

# 十、AsyncTask 异步任务与线程切换

`AsyncTask` 是日常 UE Gameplay 开发中非常常用的接口。

## 10.1 将任务切换到后台线程

```cpp
#include "Async/Async.h"

void StartAsyncCalculation()
{
    AsyncTask(
        ENamedThreads::AnyBackgroundThreadNormalTask,
        []()
        {
            // 后台计算

            double Value = 0;

            for (int32 i = 0; i < 100000; ++i)
            {
                Value += FMath::Sqrt(double(i));
            }
        }
    );
}
```

---

## 10.2 将计算结果切换回游戏主线程

这是实际项目中最常用的写法之一。

```cpp
void AMyCharacter::CalculatePowerAsync()
{
    // 游戏线程复制需要的属性
    const float AttackSnapshot = Attack;

    const float CritSnapshot = CritRate;

    // 使用弱引用保存当前角色
    TWeakObjectPtr<AMyCharacter> WeakThis(this);

    AsyncTask(
        ENamedThreads::AnyBackgroundThreadNormalTask,

        [WeakThis, AttackSnapshot, CritSnapshot]()
        {
            // 工作线程只使用普通数据
            const float Result =
                AttackSnapshot * (1.0f + CritSnapshot);

            // 计算完成后切回游戏线程
            AsyncTask(
                ENamedThreads::GameThread,

                [WeakThis, Result]()
                {
                    // 在游戏线程检查对象是否仍然有效
                    if (AMyCharacter* Character =
                            WeakThis.Get())
                    {
                        // 在游戏线程应用计算结果
                        Character->CombatPower = Result;
                    }
                }
            );
        }
    );
}
```

执行流程：

```mermaid
sequenceDiagram
    participant GT as Game Thread
    participant WT as Worker Thread

    GT->>GT: 复制角色攻击力与暴击率
    GT->>WT: 提交异步任务

    par 并行执行
        WT->>WT: 计算战斗力
        GT->>GT: 执行其他游戏逻辑
    end

    WT->>GT: 提交结果回调
    GT->>GT: 检查角色是否有效
    GT->>GT: 更新战斗力
```

这里示例中的数学运算非常简单，实际没有必要专门异步化，主要用于说明线程切换方法。高频更新还需要增加请求版本校验，避免旧结果覆盖新结果。

---

## 10.3 ENamedThreads 常用类型

| 类型 | 作用 |
|---|---|
| `GameThread` | 游戏主线程 |
| `ActualRenderingThread` | 实际渲染线程 |
| `RHIThread` | RHI 线程 |
| `AnyNormalThreadNormalTask` | 普通优先级工作任务 |
| `AnyBackgroundThreadNormalTask` | 后台优先级工作任务 |
| `AnyHiPriThreadNormalTask` | 高优先级工作线程相关任务 |

需要注意，给一个任务设置高优先级，并不保证它马上执行，也无法消除其前置依赖。

---

# 十一、Async、TFuture 和 TPromise

## 11.1 Async 是什么？

`Async` 可以指定异步执行方式，并且返回一个 `TFuture`，用于之后获取任务结果。

```cpp
#include "Async/Async.h"

TFuture<int32> Future = Async(
    EAsyncExecution::ThreadPool,
    []()
    {
        int32 Result = 0;

        for (int32 i = 0; i < 1000; ++i)
        {
            Result += i;
        }

        return Result;
    }
);
```

这里：

```cpp
TFuture<int32>
```

表示未来可以获得一个 `int32` 类型的结果。

---

## 11.2 如何获取结果？

```cpp
// 判断异步任务是否已经完成
if (Future.IsReady())
{
    // 获取计算结果
    const int32 Result = Future.Get();

    UE_LOG(
        LogTemp,
        Log,
        TEXT("Result = %d"),
        Result
    );
}
```

如果直接调用：

```cpp
Future.Get();
```

任务没有完成时会发生等待。

---

## 11.3 EAsyncExecution 常用类型

| 类型 | 作用 |
|---|---|
| `TaskGraph` | 使用任务图系统执行短任务 |
| `TaskGraphMainThread` | 在主线程任务系统中执行 |
| `TaskGraphMainTick` | 在主线程 Tick 的相应执行位置执行 |
| `Thread` | 在受支持的平台创建独立线程 |
| `ThreadPool` | 使用全局队列线程池 |
| `LargeThreadPool` | 使用大型线程池，受构建环境等条件影响 |

具体枚举及可用性以当前引擎版本为准。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/EAsyncExecution?lang=en-US\&utm_source=chatgpt.com)

---

## 11.4 TPromise 是什么？

`TPromise` 可以理解为结果提供者。

`TFuture` 是结果获取者。

```cpp
#include "Async/Future.h"

TPromise<int32> Promise;

// 获取对应的 Future
TFuture<int32> Future = Promise.GetFuture();

// 将 Promise 所有权移动给后台任务
AsyncTask(
    ENamedThreads::AnyBackgroundThreadNormalTask,

    [Promise = MoveTemp(Promise)]() mutable
    {
        // 后台计算
        int32 Result = 999;

        // 将结果写入 Promise
        Promise.SetValue(Result);
    }
);
```

之后可以使用 `Future` 获取结果。

```mermaid
flowchart LR
    A["后台计算"] --> B["TPromise<br/>设置结果"]
    B --> C["共享结果状态"]
    C --> D["TFuture<br/>获取结果"]
```

适合需要自己控制结果产生时间的异步流程，例如将已有回调式接口包装成 Future 接口。

---

# 十二、ParallelFor 并行循环

这是动作游戏中非常实用的多线程优化方法。

## 12.1 普通 For 循环

假设需要计算 10000 只怪物与玩家之间的距离。

```cpp
for (int32 i = 0; i < MonsterPositions.Num(); ++i)
{
    Distances[i] = FVector::DistSquared(
        PlayerPosition,
        MonsterPositions[i]
    );
}
```

普通循环会依次执行每一个元素。

如果计算量很大，就会占用较多主线程时间。

---

## 12.2 使用 ParallelFor 优化

```cpp
#include "Async/ParallelFor.h"

void CalculateMonsterDistances(
    const FVector& PlayerPosition,
    const TArray<FVector>& MonsterPositions,
    TArray<double>& OutDistances)
{
    const int32 Count = MonsterPositions.Num();

    // 提前分配数组空间
    OutDistances.SetNumUninitialized(Count);

    ParallelFor(
        Count,

        [&](int32 Index)
        {
            // 每个任务处理独立的数据位置
            OutDistances[Index] =
                FVector::DistSquared(
                    PlayerPosition,
                    MonsterPositions[Index]
                );
        }
    );

    // ParallelFor 返回时，
    // 本次循环计算已经全部完成
}
```

执行原理：

```mermaid
flowchart TD
    A["10000 个怪物位置"] --> B["ParallelFor 拆分工作"]
    B --> C["批次 1"]
    B --> D["批次 2"]
    B --> E["批次 3"]
    B --> F["批次 N"]
    C --> G["等待全部批次完成"]
    D --> G
    E --> G
    F --> G
    G --> H["继续后续逻辑"]
```

`ParallelFor` 使用任务系统分发循环工作，引擎可以动态调整实际分块及执行线程。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/ParallelFor?utm_source=chatgpt.com)

---

## 12.3 ParallelFor 是同步还是异步？

**对于调用者，普通 ParallelFor 是同步汇合的并行接口。**

例如：

```cpp
ParallelFor(10000, [](int32 Index)
{
    // 复杂计算
});

// 必须等上面的并行循环结束
ApplyResult();
```

虽然内部可能由多个线程同时计算，但执行到 `ApplyResult()` 时，前面的循环已经全部完成。

调用线程本身也可能参与部分计算。

这是非常高频的面试题。

---

## 12.4 ParallelFor 常见错误

### 错误一：多个线程同时 Add

```cpp
TArray<int32> Results;

ParallelFor(10000, [&](int32 Index)
{
    // 错误！多个线程同时修改数组结构
    Results.Add(Index);
});
```

原因：

`TArray::Add()` 可能涉及：

- 修改元素数量。
- 分配新的内存。
- 扩容。
- 移动原有元素。
- 释放旧内存。

多个线程同时执行这些操作会产生数据竞争。

即使提前调用 `Reserve()`，也没有解决多个线程同时修改元素数量的问题。

### 正确写法

```cpp
TArray<int32> Results;

// 提前创建固定数量的元素
Results.SetNumUninitialized(10000);

ParallelFor(10000, [&](int32 Index)
{
    // 每个任务只写自己的独立元素
    Results[Index] = Index;
});
```

前提是执行期间数组不会扩容、缩容或被其他线程修改相同元素，各个元素自身也不存在共享可变状态。

---

### 错误二：直接修改 Actor

```cpp
ParallelFor(Monsters.Num(), [&](int32 Index)
{
    // 危险！直接跨线程修改 Actor
    Monsters[Index]->SetActorLocation(
        FVector::ZeroVector
    );
});
```

推荐分成三个阶段。

```mermaid
flowchart TD
    A["Game Thread<br/>获取所有怪物位置"] --> B["普通 FVector 数据数组"]
    B --> C["ParallelFor<br/>计算新的目标位置"]
    C --> D["结果数组"]
    D --> E["Game Thread<br/>应用移动结果"]
```

实际角色移动还需要遵守碰撞和 CharacterMovementComponent 的更新规则。

---

## 12.5 什么情况下适合 ParallelFor？

| 场景 | 推荐程度 |
|---|---|
| 大量怪物距离计算 | ★★★★★ |
| 大量目标角度筛选 | ★★★★★ |
| 大量 AI 效用评分 | ★★★★★ |
| 大量独立数学运算 | ★★★★★ |
| 批量顶点或位置计算 | ★★★★★ |
| 批量数据解码 | ★★★★ |
| 只有几个简单对象 | 不推荐 |
| 每个循环都需要加同一把锁 | 不推荐 |
| 直接调用 Actor 修改接口 | 不推荐 |
| 循环中进行长时间阻塞 I/O | 不推荐 |

---

# 十三、FRunnable 自定义线程

## 13.1 什么是 FRunnable？

`FRunnable` 是 UE 对自定义线程执行逻辑的抽象接口。

`FRunnableThread` 负责创建和管理真正的线程执行环境。

适合以下场景：

- 长时间运行的后台计算。
- 持续监听专用设备。
- 自定义网络数据处理服务。
- 持续消费后台任务队列。
- 第三方 SDK 的线程接入。
- 有特殊线程亲和性要求的工作。

---

## 13.2 FRunnable 生命周期

| 函数 | 作用 |
|---|---|
| `Init()` | 在线程中初始化 |
| `Run()` | 执行线程主要逻辑 |
| `Stop()` | 请求线程停止 |
| `Exit()` | 退出前清理 |
| `WaitForCompletion()` | 等待线程真正执行完毕 |

```mermaid
flowchart TD
    A["创建 FRunnable 对象"] --> B["FRunnableThread::Create"]
    B --> C["Init 初始化"]
    C --> D{"初始化成功"}
    D -->|"是"| E["Run 执行线程循环"]
    D -->|"否"| I["结束线程"]
    F["外部调用 Stop"] --> G["设置停止标记并唤醒"]
    G --> E
    E --> H["Run 返回"]
    H --> J["Exit 清理"]
    J --> I
    I --> K["等待完成并释放对象"]
```

正常初始化成功时，线程按 `Init → Run → Exit` 的流程执行。`Stop()` 一般由外部请求停止，并不代表线程已经退出。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/FRunnable?utm_source=chatgpt.com)

---

## 13.3 完整 C++ 示例

以下实现一个能够接收任务、休眠等待和安全退出的后台工作线程。

```cpp
#include "CoreMinimal.h"
#include "HAL/Runnable.h"
#include "HAL/RunnableThread.h"
#include "HAL/PlatformProcess.h"
#include "HAL/Event.h"
#include "Containers/Queue.h"
#include <atomic>

class FCombatWorker : public FRunnable
{
public:

    // 控制线程是否需要停止
    std::atomic<bool> bStopRequested{false};

    // 底层线程对象
    FRunnableThread* Thread = nullptr;

    // 用于唤醒线程
    FEvent* WakeEvent = nullptr;

    // 多生产者，单消费者任务队列
    TQueue<int32, EQueueMode::Mpsc> JobQueue;

public:

    FCombatWorker()
    {
        // 创建自动重置事件
        WakeEvent =
            FPlatformProcess::GetSynchEventFromPool(false);
    }

    bool Start()
    {
        if (Thread || bStopRequested.load())
        {
            return false;
        }

        // 创建工作线程
        Thread = FRunnableThread::Create(
            this,
            TEXT("CombatWorker")
        );

        return Thread != nullptr;
    }

    virtual bool Init() override
    {
        // 初始化线程内部需要的数据
        return true;
    }

    virtual uint32 Run() override
    {
        while (!bStopRequested.load())
        {
            // 没有任务时阻塞等待
            // 避免空循环占满 CPU
            WakeEvent->Wait();

            int32 Job;

            // 取出队列中的任务
            while (!bStopRequested.load()
                && JobQueue.Dequeue(Job))
            {
                ProcessJob(Job);
            }
        }

        return 0;
    }

    void ProcessJob(int32 Job)
    {
        // 使用普通数据进行计算
        // 不直接操作游戏世界中的 UObject

        const int64 Result =
            int64(Job) * int64(Job);

        UE_LOG(
            LogTemp,
            Log,
            TEXT("Result = %lld"),
            static_cast<long long>(Result)
        );
    }

    void AddJob(int32 Job)
    {
        // 放入线程安全队列
        JobQueue.Enqueue(Job);

        // 唤醒工作线程
        WakeEvent->Trigger();
    }

    virtual void Stop() override
    {
        // 发出停止请求
        bStopRequested.store(true);

        // 防止线程仍阻塞在 Wait 中
        WakeEvent->Trigger();
    }

    virtual void Exit() override
    {
        // 清理线程内部资源
    }

    virtual ~FCombatWorker() override
    {
        Stop();

        if (Thread)
        {
            // 等待 Run 完全退出
            Thread->WaitForCompletion();

            // 释放线程
            delete Thread;
            Thread = nullptr;
        }

        if (WakeEvent)
        {
            // 归还事件对象
            FPlatformProcess::ReturnSynchEventToPool(
                WakeEvent
            );

            WakeEvent = nullptr;
        }
    }
};
```

使用方式：

```cpp
// 通常作为管理器的成员变量长期保存
TUniquePtr<FCombatWorker> Worker;

// 创建后台线程
Worker = MakeUnique<FCombatWorker>();

if (Worker->Start())
{
    // 提交任务
    Worker->AddJob(100);
    Worker->AddJob(200);
}

// 在系统关闭时执行
// 先确保其他生产者已经停止提交任务
Worker.Reset();
```

这个示例采用停止时允许丢弃积压任务的策略。实际项目如果要求所有任务必须完成，需要增加停止接收、清空队列和退出确认机制。

此外，销毁操作应由外部所有者执行，避免工作线程等待自己退出。

---

## 13.4 为什么不直接使用 while 死循环？

错误写法：

```cpp
while (!bStopRequested)
{
    if (HasTask())
    {
        ExecuteTask();
    }
}
```

即使没有任务，它仍然会不停地查询。

这会浪费 CPU 时间。

更好的方式是使用：

```cpp
WakeEvent->Wait();
```

没有任务时让线程进入等待状态。

当任务到来时：

```cpp
WakeEvent->Trigger();
```

唤醒线程继续执行。

---

# 十四、多线程同步机制

多线程开发中，最麻烦的问题通常是多个线程共同访问一份数据。

## 14.1 常见同步方式

| 同步方式 | UE / C++ 类型 | 主要用途 |
|---|---|---|
| 互斥锁 | `FCriticalSection` | 保护共享资源 |
| 作用域锁 | `FScopeLock` | 自动加锁和解锁 |
| 读写锁 | `FRWLock` | 多读少写场景 |
| 原子操作 | `std::atomic` | 计数器、停止标记 |
| 事件 | `FEvent` | 线程等待与唤醒 |
| 线程安全队列 | `TQueue` | 多线程消息传递 |
| 任务依赖 | `Prerequisites` | 控制任务执行顺序 |
| 任务管道 | `FPipe` | 避免多个任务同时访问资源 |
| 双缓冲 | Double Buffer | 隔离读写数据 |

---

# 十五、Race Condition 竞态条件

## 15.1 什么是竞态条件？

当多个线程的执行先后顺序影响程序最终结果时，就可能产生竞态条件。

例如：

```cpp
int32 KillCount = 0;
```

两个线程同时执行：

```cpp
KillCount++;
```

很多人认为执行完后必然等于 2。

实际上，普通自增操作通常涉及：

1. 从内存读取数据。
2. 加 1。
3. 将结果写回内存。

可以用下面的交错过程理解丢失更新的现象。

| 步骤 | 线程 A | 线程 B | KillCount |
|---|---|---|---:|
| 1 | 读取 0 | — | 0 |
| 2 | — | 读取 0 | 0 |
| 3 | 计算 0+1 | — | 0 |
| 4 | — | 计算 0+1 | 0 |
| 5 | 写入 1 | — | 1 |
| 6 | — | 写入 1 | 1 |

最终可能只得到 1。

更严格地说，C++ 中没有同步保护的并发读写普通变量构成 **Data Race（数据竞争）**，属于未定义行为，实际结果并不限于上面的情况。

---

# 十六、Mutex 互斥锁与 FScopeLock

## 16.1 FCriticalSection

互斥锁能够确保同一时间只有一个线程进入受保护的临界区。

```cpp
#include "HAL/CriticalSection.h"
#include "Misc/ScopeLock.h"

class FCombatStatistics
{
private:

    int32 KillCount = 0;

    mutable FCriticalSection Mutex;

public:

    void AddKill()
    {
        // 加锁
        FScopeLock Lock(&Mutex);

        ++KillCount;

        // 函数结束自动解锁
    }

    int32 GetKillCount() const
    {
        // 读取同样需要遵守加锁规则
        FScopeLock Lock(&Mutex);

        return KillCount;
    }
};
```

---

## 16.2 FScopeLock 原理

`FScopeLock` 使用 C++ 的 RAII 机制。

RAII：

**Resource Acquisition Is Initialization（资源获取即初始化）**

简化理解：

```cpp
class FSimpleScopeLock
{
private:

    FCriticalSection* Mutex;

public:

    FSimpleScopeLock(FCriticalSection* InMutex)
        : Mutex(InMutex)
    {
        // 构造时加锁
        Mutex->Lock();
    }

    ~FSimpleScopeLock()
    {
        // 析构时解锁
        Mutex->Unlock();
    }
};
```

即使函数中途 `return`，作用域结束时也会自动解锁。

---

## 16.3 如何降低锁竞争？

错误写法：

```cpp
FScopeLock Lock(&Mutex);

// 持有锁期间执行大量计算
CalculateAllMonsterAI();

SharedResults.Add(Result);
```

其他线程在此期间无法进入相同的临界区。

优化写法：

```cpp
// 先计算自己的数据
FResult Result = CalculateMonsterAI();

// 只在提交共享数据时加锁
{
    FScopeLock Lock(&Mutex);

    SharedResults.Add(MoveTemp(Result));
}
```

核心原则：

**尽量缩小临界区，避免持有锁时进行耗时计算、等待其他任务和执行未知回调。**

---

# 十七、Atomic 原子操作

## 17.1 什么是原子操作？

原子操作确保其他线程不会观察到该原子操作执行一半的中间状态。

例如多个线程同时累加击杀数量。

```cpp
#include <atomic>

std::atomic<int32> KillCount{0};

void AddKill()
{
    KillCount.fetch_add(
        1,
        std::memory_order_relaxed
    );
}
```

在单纯统计数量的场景下，`relaxed` 可以满足需求。

读取：

```cpp
int32 Count = KillCount.load(
    std::memory_order_relaxed
);
```

UE 历史项目中也经常见到 `TAtomic`、`FThreadSafeCounter` 等类型。现代 C++ 代码可以优先考虑 `std::atomic`，并根据项目引擎版本及编码规范选择。

---

## 17.2 原子操作和互斥锁有什么区别？

| 对比 | Atomic 原子操作 | Mutex 互斥锁 |
|---|---|---|
| 保护范围 | 单个原子对象的操作 | 一整段临界区 |
| 使用场景 | 计数器、标记 | 多变量、复杂数据结构 |
| 线程阻塞 | 常见基础类型可无锁实现 | 竞争时可能阻塞 |
| 使用复杂度 | 简单操作容易，复杂协议困难 | 临界区相对直观 |
| 典型应用 | 任务计数、停止信号 | 共享数组、共享配置更新 |

### 原子变量也可能产生逻辑错误

```cpp
std::atomic<int32> Ammo{1};

if (Ammo.load() > 0)
{
    Ammo.fetch_sub(1);
}
```

两个线程可能同时判断弹药大于 0，然后都执行扣减。

最终得到 -1。

原因是“检查”和“扣除”是两次独立操作。

可以使用 CAS。

```cpp
bool TryConsumeAmmo()
{
    int32 Expected = Ammo.load();

    while (Expected > 0)
    {
        // 只有当前值仍等于 Expected 时
        // 才将它修改为 Expected - 1
        if (Ammo.compare_exchange_weak(
                Expected,
                Expected - 1))
        {
            return true;
        }

        // 失败后 Expected 会更新为当前值
    }

    return false;
}
```

CAS：

**Compare And Swap（比较并交换）**

---

## 17.3 内存可见性与内存序

原子操作除了保护变量自身，也可以用于在线程之间建立数据发布顺序。

```cpp
struct FSharedResult
{
    int32 Result = 0;

    std::atomic<bool> bReady{false};
};
```

生产者线程：

```cpp
// 先写入普通数据
Data.Result = 100;

// 发布计算完成的信号
Data.bReady.store(
    true,
    std::memory_order_release
);
```

消费者线程：

```cpp
if (Data.bReady.load(
        std::memory_order_acquire))
{
    // 可以读取发布前写入的结果
    int32 Value = Data.Result;
}
```

这里假设数据只发布一次，发布后生产者不会继续并发修改 `Result`。

| 内存序 | 中文解释 |
|---|---|
| `relaxed` | 只要求当前操作具有原子性 |
| `acquire` | 获取其他线程发布的数据 |
| `release` | 发布此前完成的数据修改 |
| `acq_rel` | 同时具备获取与发布语义 |
| `seq_cst` | 提供更强的全局顺序约束 |

### 高频误区

```cpp
volatile bool bFinished;
```

C++ 的 `volatile` 不能代替原子操作、锁或正确的线程同步。

---

# 十八、FRWLock 读写锁

假设有一份技能配置数据。

- 大量线程需要读取。
- 极少数时候需要热更新修改。

普通互斥锁会限制多个读线程同时读取。

读写锁允许多个读取者同时进入，但写入时需要独占访问。

```cpp
#include "Misc/ScopeRWLock.h"

class FSkillConfigManager
{
private:

    mutable FRWLock ConfigLock;

    TMap<int32, float> DamageMap;

public:

    float GetDamage(int32 SkillID) const
    {
        // 获取读锁
        FReadScopeLock Lock(ConfigLock);

        return DamageMap.FindRef(SkillID);
    }

    void UpdateDamage(
        int32 SkillID,
        float Damage)
    {
        // 获取写锁
        FWriteScopeLock Lock(ConfigLock);

        DamageMap.Add(SkillID, Damage);
    }
};
```

锁的兼容关系：

| 当前操作 | 其他线程读取 | 其他线程写入 |
|---|---|---|
| 读取 | 允许 | 等待 |
| 写入 | 等待 | 等待 |

适合：

- 技能配置管理。
- 战斗数值配置。
- 大量只读缓存。
- AI 查询数据。

如果配置几乎不发生变化，还可以考虑使用不可变数据快照，进一步降低读取时的同步成本。

---

# 十九、Deadlock 死锁

## 19.1 死锁如何产生？

假设存在两把锁。

```cpp
FCriticalSection LockA;
FCriticalSection LockB;
```

线程 1：

```cpp
FScopeLock A(&LockA);

FScopeLock B(&LockB);
```

线程 2：

```cpp
FScopeLock B(&LockB);

FScopeLock A(&LockA);
```

如果线程 1 已经获得 A，线程 2 已经获得 B。

那么：

```mermaid
flowchart TD
    A["线程 1"] -->|"持有"| B["锁 A"]
    B -->|"线程 2 正在等待"| C["线程 2"]
    C -->|"持有"| D["锁 B"]
    D -->|"线程 1 正在等待"| A
```

双方都无法继续执行。

这就是死锁。

---

## 19.2 死锁产生的四个必要条件

| 条件 | 解释 |
|---|---|
| 互斥条件 | 资源同时只能由一个执行者占有 |
| 请求与保持 | 持有已有资源的同时请求新的资源 |
| 不可抢占 | 资源不能被随意强制夺走 |
| 循环等待 | 多个执行者形成循环依赖 |

常见解决方案：

- 保证所有线程使用相同的加锁顺序。
- 缩小锁的作用域。
- 避免嵌套持有多把锁。
- 避免持锁等待其他线程。
- 使用消息队列传递数据。
- 使用任务依赖组织执行顺序。

---

## 19.3 UE 中非常常见的另一种死锁

主线程：

```cpp
// 游戏线程等待后台线程完成
WorkerThread->WaitForCompletion();
```

后台线程：

```cpp
// 请求游戏线程完成一项操作
AsyncTask(
    ENamedThreads::GameThread,
    []()
    {
        // 完成某个操作并发出信号
    }
);

// 等待游戏线程发出信号
Event->Wait();
```

此时：

```mermaid
flowchart LR
    A["Game Thread"] -->|"等待后台线程退出"| B["Worker Thread"]
    B -->|"等待主线程执行回调"| A
```

最终游戏可能永久卡住。

这种问题在以下场景很常见：

- 退出游戏。
- 切换地图。
- 销毁后台管理器。
- 第三方 SDK 关闭。
- 停止网络服务。
- Android 应用切换后台。

尤其是 Android 游戏中，如果应用退出流程长期阻塞，也可能出现 ANR（应用无响应）。

---

# 二十、线程安全队列 TQueue

在游戏开发中，消息传递通常比大量共享可变数据更容易维护。

## 20.1 TQueue 两种常用模式

| 类型 | 中文解释 |
|---|---|
| `EQueueMode::Spsc` | 单生产者、单消费者 |
| `EQueueMode::Mpsc` | 多生产者、单消费者 |

MPSC：

**Multiple Producer Single Consumer（多生产者单消费者）**

特别适合多个后台线程提交计算结果，由游戏主线程统一处理。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TQueue?lang=en-US\&utm_source=chatgpt.com)

---

## 20.2 战斗结果队列示例

```cpp
#include "Containers/Queue.h"

struct FCombatResult
{
    int32 AttackerID;

    int32 TargetID;

    float Damage;

    uint64 AttackSequence;
};

// 多个线程生产数据
// 游戏主线程消费数据
TQueue<FCombatResult, EQueueMode::Mpsc>
    CombatResultQueue;
```

后台线程：

```cpp
void CalculateDamage()
{
    FCombatResult Result;

    Result.AttackerID = 1001;
    Result.TargetID = 2001;
    Result.Damage = 500;
    Result.AttackSequence = 10;

    // 线程安全地提交结果
    CombatResultQueue.Enqueue(Result);
}
```

游戏主线程：

```cpp
void UCombatManager::Tick(float DeltaTime)
{
    check(IsInGameThread());

    FCombatResult Result;

    // 限制每帧消费数量
    int32 Budget = 100;

    while (Budget-- > 0 &&
           CombatResultQueue.Dequeue(Result))
    {
        // 检查结果对应的攻击是否仍有效
        if (ValidateCombatResult(Result))
        {
            ApplyCombatResult(Result);
        }
    }
}
```

```mermaid
flowchart TD
    A["Worker 1"] --> D["MPSC 线程安全队列"]
    B["Worker 2"] --> D
    C["Worker 3"] --> D
    D --> E["Game Thread"]
    E --> F["结果校验"]
    F --> G["修改属性与游戏状态"]
```

实际项目还需要处理：

- 队列积压与容量控制。
- 同一场战斗内的结果执行顺序。
- 过期任务结果。
- 重复结果。
- 地图切换时的清理。
- 权威服务器的结算规则。

涉及当前帧必须生效的伤害时，不能直接采用可能无限延后的普通预算队列。

---

# 二十一、UE 多线程最重要的问题——UObject 线程安全

这是 UE 游戏客户端岗位非常高频的面试题。

## 21.1 子线程可以访问 UObject 吗？

建议这样回答：

**普通 Gameplay 开发中，应默认 UObject、Actor、Component 及其游戏逻辑由 Game Thread 管理。只有明确保证生命周期、并发访问安全，并且 API 支持对应线程上下文时，才考虑在其他线程访问。**

不能笼统地认为所有 UObject 在任何情况下都绝对无法跨线程访问，因为 UE 引擎内部本身存在异步加载、动画代理、并行 GC 等专门机制。

但对于日常战斗开发，直接从后台线程操作 UObject 风险很高。

---

## 21.2 常见危险操作

| 操作 | 普通后台计算线程是否建议直接执行 |
|---|---|
| `SpawnActor` | ❌ |
| `Destroy()` | ❌ |
| `SetActorLocation()` | ❌ |
| `PlayAnimMontage()` | ❌ |
| 修改 Widget | ❌ |
| 激活 GAS 技能 | ❌ |
| 修改 GAS Attribute | ❌ |
| 调用普通蓝图事件 | ❌ |
| 直接读取正在变化的 Actor 属性 | ❌ |
| 调用普通同步 World 查询 | 不应假设支持 |
| `FVector` 独立数学计算 | ✅ |
| 读取不可变普通结构体 | ✅ |
| 修改线程独占的数组 | ✅ |
| 使用线程安全队列 | ✅ |
| 执行独立的纯 C++ 算法 | ✅ |

---

## 21.3 为什么 UObject 会发生崩溃？

例如：

```cpp
void AMyCharacter::StartAsyncTask()
{
    AsyncTask(
        ENamedThreads::AnyBackgroundThreadNormalTask,

        [this]()
        {
            // 模拟耗时计算
            CalculateDamage();

            // 危险
            Health -= 100;
        }
    );
}
```

可能发生以下情况。

```mermaid
sequenceDiagram
    participant GT as Game Thread
    participant WT as Worker Thread

    GT->>WT: 提交任务并捕获 this
    WT->>WT: 开始计算
    GT->>GT: 角色死亡
    GT->>GT: 销毁角色并进入回收流程
    WT->>WT: 计算结束
    WT->>WT: 使用已失效的 this
    WT->>WT: 可能崩溃或破坏内存
```

即使没有执行 GC，也可能存在两个线程同时读取和修改同一属性的问题。

这里需要解决三个完全不同的问题。

| 问题 | 对应含义 | 常见解决方案 |
|---|---|---|
| 生命周期安全 | 对象是否仍然存在 | 弱引用、正确的强引用管理 |
| 数据访问安全 | 是否发生并发读写 | 数据快照、锁、任务依赖 |
| 业务状态有效性 | 结果是否仍适用 | 请求 ID、版本号、重新验证 |

---

## 21.4 TWeakObjectPtr 能保证线程安全吗？

不能。

```cpp
TWeakObjectPtr<AActor> WeakActor;
```

它主要用于跟踪 UObject 的有效性，不会让 Actor 的全部成员函数自动具备线程安全性。

即使对象仍然存活，也不能因此随意在 Worker Thread 上调用：

```cpp
Actor->SetActorLocation(...);
```

较新 UE5 版本还提供了 `TWeakObjectPtr::Pin()`，用于在对象仍然有效时取得 `TStrongObjectPtr`，帮助管理访问期间的 GC 生命周期。

这依然需要单独保证所访问数据和 API 的线程安全性。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 21.5 TSharedPtr 的 ThreadSafe 是什么意思？

```cpp
TSharedPtr<FCombatData, ESPMode::ThreadSafe> Data;
```

这里的 `ThreadSafe` 主要保证共享引用计数相关操作具有线程安全性。

并不自动保证：

```cpp
Data->Damage += 100;
```

这类成员访问具备线程安全性。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/smart-pointers-in-unreal-engine?utm_source=chatgpt.com)

另外：

**不要使用普通 `TSharedPtr` 管理 UObject 的生命周期。**

UObject 由 UE 的对象系统及垃圾回收机制管理。

---

# 二十二、动作游戏实战——多线程怪物索敌系统

下面以一款类似《鸣潮》的动作游戏为背景，设计一个多线程目标筛选系统。

这是通用的工程设计示例，不代表某款商业游戏已公开的内部实现。

## 22.1 需求分析

假设场景中存在 3000 只怪物。

玩家需要根据以下条件进行自动锁敌：

- 距离。
- 是否在攻击方向。
- 当前目标优先级。
- 怪物威胁值。
- 是否在攻击范围内。
- 是否存活。

如果每帧直接遍历所有 Actor，并查询各种组件，会出现大量主线程开销。

推荐先通过空间分区进行候选筛选，再使用后台任务进行复杂评分。

---

## 22.2 整体架构

```mermaid
flowchart TD
    A["Game Thread"] --> B["空间查询得到候选怪物"]
    B --> C["生成只读数据快照"]
    C --> D["UE::Tasks 后台任务"]
    D --> E["距离计算"]
    D --> F["目标方向计算"]
    D --> G["仇恨与优先级计算"]
    E --> H["得到最佳目标 ID"]
    F --> H
    G --> H
    H --> I["游戏线程获取结果"]
    I --> J{"目标与请求仍然有效"}
    J -->|"是"| K["更新锁定目标"]
    J -->|"否"| L["丢弃过期结果"]
```

---

## 22.3 第一步，定义线程使用的数据快照

```cpp
// 不包含 UObject 指针
struct FTargetSnapshot
{
    // 怪物唯一标识
    int32 TargetID = INDEX_NONE;

    // 对象池复用版本
    uint32 Generation = 0;

    // 怪物的位置快照
    FVector Position = FVector::ZeroVector;

    // 威胁评分，约定范围为 0~1
    float Threat = 0.0f;

    // 收集数据时是否存活
    bool bAlive = false;
};
```

定义请求数据：

```cpp
struct FTargetSearchInput
{
    FVector PlayerPosition = FVector::ZeroVector;

    FVector PlayerForward = FVector::ForwardVector;

    // 搜索半径，UE 默认长度单位为厘米
    double SearchRadius = 2000.0;

    // 请求版本号
    uint64 RequestID = 0;

    // 所有候选目标的快照
    TArray<FTargetSnapshot> Targets;
};
```

定义结果数据：

```cpp
struct FTargetSearchResult
{
    int32 TargetID = INDEX_NONE;

    uint32 Generation = 0;

    uint64 RequestID = 0;

    double Score = -DBL_MAX;
};
```

这些结构体可以独立交给工作线程使用，无须直接读取游戏世界中的 Actor。

---

## 22.4 第二步，后台线程计算目标评分

```cpp
FTargetSearchResult FindBestTarget(
    const FTargetSearchInput& Input)
{
    FTargetSearchResult Best;

    Best.RequestID = Input.RequestID;

    const double RadiusSq =
        FMath::Square(Input.SearchRadius);

    if (RadiusSq <= 0.0)
    {
        return Best;
    }

    for (const FTargetSnapshot& Target : Input.Targets)
    {
        // 过滤死亡目标
        if (!Target.bAlive)
        {
            continue;
        }

        // 计算指向怪物的方向向量
        FVector ToTarget =
            Target.Position - Input.PlayerPosition;

        // 使用距离平方进行范围过滤
        double DistanceSq = ToTarget.SizeSquared();

        if (DistanceSq > RadiusSq)
        {
            continue;
        }

        // 获得单位方向
        FVector Direction =
            ToTarget.GetSafeNormal();

        // 点乘计算目标与玩家朝向的关系
        double Dot = FVector::DotProduct(
            Input.PlayerForward,
            Direction
        );

        // 忽略玩家身后的目标
        if (Dot < 0.0)
        {
            continue;
        }

        // 距离越近，评分越高
        double DistanceScore =
            1.0 - DistanceSq / RadiusSq;

        // 最终综合评分
        double Score =
            DistanceScore * 0.5
            + Dot * 0.3
            + Target.Threat * 0.2;

        // 记录最佳目标
        if (Score > Best.Score)
        {
            Best.Score = Score;
            Best.TargetID = Target.TargetID;
            Best.Generation = Target.Generation;
        }
    }

    return Best;
}
```

评分公式：

\[
Score=0.5D+0.3A+0.2T
\]

其中：

- \(D\) 为距离评分。
- \(A\) 为方向评分。
- \(T\) 为威胁评分。

权重由游戏策划需求决定。这里使用示例权重，并假设传入的玩家朝向已归一化。

---

## 22.5 第三步，提交异步任务

```cpp
#include "Tasks/Task.h"

// 以下变量作为目标管理器成员保存

UE::Tasks::TTask<FTargetSearchResult> SearchTask;

bool bSearching = false;

uint64 CurrentRequestID = 0;
```

提交任务：

```cpp
void UTargetManager::StartSearch(
    FTargetSearchInput Input)
{
    check(IsInGameThread());

    // 防止每帧无限重复创建任务
    if (bSearching)
    {
        return;
    }

    bSearching = true;

    // 生成本次查询的版本号
    Input.RequestID = ++CurrentRequestID;

    SearchTask = UE::Tasks::Launch(
        UE_SOURCE_LOCATION,

        [Input = MoveTemp(Input)]()
        {
            // 后台线程只访问任务独占的数据
            // FindBestTarget 为普通独立函数
            return FindBestTarget(Input);
        }
    );
}
```

这里有两个关键点。

### 第一，MoveTemp

```cpp
[Input = MoveTemp(Input)]
```

将数组所持有的数据移动到异步任务中。

对于大型数组，可以避免一次不必要的深拷贝。

### 第二，没有捕获 this

后台任务不需要知道 `UTargetManager` 是否仍然存在。

即使管理器已经结束生命周期，后台任务仍然可以安全地完成自己的普通数据计算。

---

## 22.6 第四步，主线程获取任务结果

```cpp
void UTargetManager::UpdateSearch()
{
    check(IsInGameThread());

    if (!bSearching)
    {
        return;
    }

    // 任务没完成，当前帧直接返回
    // 不主动阻塞主线程
    if (!SearchTask.IsCompleted())
    {
        return;
    }

    // 将结果复制出来
    FTargetSearchResult Result =
        SearchTask.GetResult();

    bSearching = false;

    // 检查请求是否已经失效
    if (Result.RequestID != CurrentRequestID)
    {
        return;
    }

    // 没有筛选出有效目标
    if (Result.TargetID == INDEX_NONE)
    {
        return;
    }

    // 在游戏线程中通过 ID 找到 Actor
    AMonster* Target =
        FindMonsterByID(Result.TargetID);

    if (!IsValid(Target))
    {
        return;
    }

    // 检查对象池是否已经复用该对象
    if (Target->GetGeneration() != Result.Generation)
    {
        return;
    }

    // 检查怪物是否已经死亡
    if (Target->IsDead())
    {
        return;
    }

    // 重新检查当前是否允许锁定
    if (!CanLockTarget(Target))
    {
        return;
    }

    // 应用锁定结果
    SetLockedTarget(Target);
}
```

当角色切换、退出战斗或锁定请求被取消时：

```cpp
void UTargetManager::InvalidateSearch()
{
    check(IsInGameThread());

    // 让此前正在执行的任务结果失效
    ++CurrentRequestID;
}
```

这种方式属于逻辑取消。已经启动的计算仍然可能继续运行，但不会错误应用失效结果。

这里采用一次只允许一个任务执行的策略。如果游戏要求及时处理最新请求，还可以保存一份待处理的最新输入，在旧任务结束后立即调度。

以上 C++ 为工程设计示例，`FindMonsterByID`、`CanLockTarget` 等函数需要由具体项目提供，未在实际 UE 工程中编译验证。

---

## 22.7 为什么需要版本号？

假设发生以下事件。

| 时间 | 事件 |
|---|---|
| 第 100 帧 | 玩家开始锁敌，提交请求 10 |
| 第 101 帧 | 玩家主动取消锁敌 |
| 第 102 帧 | 玩家切换角色，请求版本变为 11 |
| 第 103 帧 | 后台任务 10 完成 |

如果没有版本检查，旧任务就可能把当前角色重新锁定到一个已经不需要的目标。

即使整个过程中没有任何数据竞争，也依然存在游戏逻辑错误。

这就是多线程项目中非常容易忽略的**异步结果过期问题**。

---

# 二十三、动作游戏哪些模块适合多线程？

| 游戏模块 | 是否适合多线程 | 具体方案 |
|---|---|---|
| 怪物索敌 | 非常适合 | 数据快照、并行评分 |
| AI 效用计算 | 非常适合 | 批量任务 |
| 大规模怪物更新 | 非常适合 | 分区、批处理、并行计算 |
| 技能数值预计算 | 适合 | 纯数据计算 |
| 自动瞄准 | 适合 | 候选目标评分 |
| 骨骼动画 | 非常适合 | 引擎并行动画机制 |
| 物理模拟 | 非常适合 | Chaos 任务系统 |
| 武器轨迹数学计算 | 适合 | 快照、轨迹插值、几何计算 |
| 最终攻击命中结算 | 谨慎 | 保证时序与权威判定 |
| GAS 技能激活 | 通常主线程 | ASC、Ability、GameplayEffect |
| 角色状态机切换 | 通常主线程 | 保证状态一致性 |
| Actor 创建和销毁 | 主线程 | 管理 UObject 生命周期 |
| UI 更新 | 主线程 | UMG 与游戏逻辑 |
| 资源加载 | 非常适合 | UE 异步加载系统 |
| 网络数据解析 | 适合 | 独立数据包解析 |
| 网络状态应用 | 通常主线程 | 更新游戏世界 |

特别需要注意动作游戏对于帧时序的要求。

---

## 23.1 为什么攻击判定不能随意异步化？

假设：

| 帧 | 战斗事件 |
|---|---|
| 第 100 帧 | 玩家攻击进入有效窗口 |
| 第 101 帧 | 怪物进入无敌状态 |
| 第 102 帧 | 攻击计算任务完成 |

如果第 102 帧才读取怪物当前无敌状态，可能把第 100 帧本应命中的攻击判定成未命中。

反过来也可能出现原本无敌的目标受到伤害。

因此战斗判定需要确定：

- 攻击属于哪个模拟帧。
- 使用哪个时间点的位置。
- 使用哪个时间点的无敌状态。
- 伤害结算的先后顺序。
- 是否存在服务器回溯。
- 技能实例是否已经被取消。
- 当前结果是否允许跨帧返回。

### 推荐设计

将攻击检测拆分成多个阶段。

```mermaid
flowchart TD
    A["攻击有效窗口开启"] --> B["记录攻击序号与模拟时间"]
    B --> C["采集武器与目标数据"]
    C --> D["并行执行允许的几何计算"]
    D --> E["在指定战斗阶段汇合"]
    E --> F["按对应模拟时间复核"]
    F --> G["权威伤害结算"]
    G --> H["受击、特效与属性更新"]
```

如果必须当前模拟帧结算，就要设计明确的汇合点，或者保留必要的同步计算。

UE 自带的 `UWorld::AsyncLineTraceByChannel()` 也有明确的跨帧语义。官方文档说明，第 X 帧发起查询，在第 X+1 帧获取结果。因此需要根据玩法对时效性的要求选择。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UWorld/AsyncLineTraceByChannel?application_version=5.8\&utm_source=chatgpt.com)

---

# 二十四、UE5 动画多线程原理

骨骼动画是动作游戏 CPU 消耗的重要来源。

尤其涉及：

- 动画状态机。
- Blend Space 混合空间。
- Montage 动画蒙太奇。
- 动画混合。
- IK 逆向动力学。
- 骨骼变换计算。
- 动画曲线。
- Control Rig。

## 24.1 动画系统主要执行过程

```mermaid
flowchart TD
    A["Game Thread<br/>收集角色与移动数据"] --> B["动画代理与输入数据"]
    B --> C["Worker Thread<br/>动画 Update"]
    C --> D["Worker Thread<br/>动画 Evaluate"]
    D --> E["骨骼姿势与曲线结果"]
    E --> F["Game Thread<br/>完成动画更新与事件处理"]
    F --> G["提交渲染相关数据"]
```

这里描述的是满足并行动画条件时的常见执行方式。

---

## 24.2 Update 和 Evaluate 有什么区别？

| 阶段 | 中文 | 主要职责 |
|---|---|---|
| Update | 动画更新 | 状态机转换、播放时间、混合权重 |
| Evaluate | 动画求值 | 采样动画、计算最终骨骼姿势 |
| Completion | 动画完成处理 | 应用结果、处理相关事件 |

例如角色从 Idle 切换到 Run。

### Update

负责判断：

```cpp
Speed > 100.0f
```

决定是否进入跑步状态，并计算动作混合权重。

### Evaluate

负责根据跑步动画、待机动画以及混合权重，计算最终每根骨骼的位置、旋转与缩放。

---

## 24.3 为什么需要 FAnimInstanceProxy？

`UAnimInstance` 属于 UObject，包含大量与角色和动画相关的状态。

为了安全进行并行动画计算，UE 使用 `FAnimInstanceProxy` 等机制隔离和传递动画计算所需的数据。

| 类型 | 作用 |
|---|---|
| `UAnimInstance` | 动画实例与游戏侧接口 |
| `FAnimInstanceProxy` | 动画并行更新及数据代理 |
| `FAnimNode_Base` | 动画节点基类 |
| `FAnimNode_StateMachine` | 动画状态机节点 |
| `FAnimNode_BlendSpacePlayer` | 混合空间节点 |

常见源码关注点：

```cpp
UAnimInstance::UpdateAnimation()

UAnimInstance::NativeUpdateAnimation()

UAnimInstance::NativeThreadSafeUpdateAnimation()

UAnimInstance::NeedsImmediateUpdate()

FAnimInstanceProxy::PreUpdate()

FAnimInstanceProxy::Update()

FAnimInstanceProxy::PostUpdate()
```

这些属于源码阅读入口，不代表每次动画更新都严格按上述列表顺序调用。

---

## 24.4 Thread Safe Update Animation

动画蓝图中可以使用：

- `Blueprint Thread Safe Update Animation`
- Thread Safe Function（线程安全函数）
- Property Access（属性访问）

Property Access 可以帮助动画系统在适当阶段采集所需属性快照，减少动画蓝图对游戏线程的直接依赖。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/property-access-in-unreal-engine?utm_source=chatgpt.com)

例如收集：

```cpp
struct FCharacterAnimData
{
    FVector Velocity;

    float Speed;

    bool bIsFalling;

    bool bIsAttacking;
};
```

然后在动画并行计算中使用这些数据判断：

- 当前速度。
- 是否落地。
- 是否播放移动动画。
- 是否进入攻击姿势。

---

## 24.5 为什么开启了动画多线程，主线程还是很慢？

可能存在以下原因：

1. 动画蓝图 Event Graph 中包含大量逻辑。
2. 大量动画仍然需要立即更新。
3. 动画访问了不适合并行的游戏数据。
4. Root Motion 需要及时参与角色移动。
5. 大量动画通知需要在主线程进行处理。
6. 骨骼结果完成与应用阶段耗时很高。
7. 游戏线程过早请求骨骼数据，导致等待并行动画完成。

Epic 官方动画优化文档明确提到，角色移动需要 Root Motion 时，动画 Update 阶段的并行执行会受到限制。动画工作线程完成后，`FParallelAnimationCompletionTask` 等收尾处理也可能仍然占用较多主线程时间。[Epic Developer Community](https://dev.epicgames.com/documentation/de-de/unreal-engine/animation-optimization-in-unreal-engine?utm_source=chatgpt.com)

这对大量使用 Root Motion 的动作游戏非常重要。

---

# 二十五、Tick 系统与多线程

## 25.1 Tick 一定在 Game Thread 中运行吗？

默认的 Actor 和 Component Tick 通常在 Game Thread 执行。

但是 UE 的 `FTickFunction` 支持允许 Tick 在其他线程上执行。

```cpp
PrimaryComponentTick.bCanEverTick = true;

PrimaryComponentTick.bRunOnAnyThread = true;
```

设置后，满足调度条件的 Tick 可以与游戏线程及其他异步 Tick 并行执行。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Engine/FTickFunction?application_version=5.5\&utm_source=chatgpt.com)

但这不会自动让 Tick 内部的所有代码具备线程安全性。

例如下面的组合存在风险。

```cpp
PrimaryComponentTick.bRunOnAnyThread = true;
```

然后在 Tick 中：

```cpp
GetOwner()->SetActorLocation(NewLocation);
```

普通游戏组件不建议未经检查就直接打开该选项。

---

## 25.2 Tick Group 与线程有什么关系？

UE 中常见的 Tick Group：

| Tick Group | 中文解释 |
|---|---|
| `TG_PrePhysics` | 物理模拟前 |
| `TG_DuringPhysics` | 物理模拟期间 |
| `TG_PostPhysics` | 物理模拟结束后 |
| `TG_PostUpdateWork` | 后期更新工作 |

执行阶段示意：

```mermaid
flowchart TD
    A["TG_PrePhysics"] --> B["开始物理模拟"]
    B --> C["TG_DuringPhysics"]
    B --> D["Chaos 物理计算"]
    C --> E["同步物理结果"]
    D --> E
    E --> F["TG_PostPhysics"]
    F --> G["TG_PostUpdateWork"]
```

`TG_DuringPhysics` 阶段读取物理状态时，需要注意物理计算可能尚未完成。

对于依赖本帧最终物理结果的某些射线检测，可以考虑安排在 `TG_PostPhysics`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/actor-ticking-in-unreal-engine?utm_source=chatgpt.com)

---

## 25.3 Tick Prerequisite 前置依赖

例如武器检测需要在角色骨骼组件更新之后执行。

```cpp
WeaponTraceComponent->AddTickPrerequisiteComponent(
    CharacterMesh
);
```

这表示武器检测组件的 Tick 依赖于角色骨骼组件的 Tick。

还可以使用：

```cpp
AddTickPrerequisiteActor(OtherActor);
```

建立 Actor 级别的更新依赖。

需要注意，Tick 前置依赖解决的是对应 Tick 之间的调度关系。若相关系统另外启动了跨阶段异步工作，还要确认所需数据的真正完成时机。

### 高频面试题

**Tick Group 与 Tick Prerequisite 有什么区别？**

- Tick Group 控制整体更新阶段。
- Tick Prerequisite 控制具体对象之间的局部执行依赖。

只需要等待某个特定组件时，局部依赖通常能保留更多并行执行机会。

---

# 二十六、资源异步加载与多线程

## 26.1 同步加载为什么会卡顿？

```cpp
UAnimMontage* Montage =
    LoadObject<UAnimMontage>(
        nullptr,
        TEXT("/Game/Animation/AM_Attack.AM_Attack")
    );
```

如果资源尚未加载，当前调用可能需要等待：

- 文件读取。
- 数据解压。
- 包解析。
- UObject 创建。
- 数据反序列化。
- 依赖资源加载。
- 部分初始化流程。

这就可能卡住当前帧。

---

## 26.2 UE 异步加载应该怎么做？

使用：

```cpp
FStreamableManager
```

或者：

```cpp
UAssetManager
```

示例：

```cpp
#include "Engine/AssetManager.h"
#include "Engine/StreamableManager.h"

void AMyCharacter::LoadSkillAsync()
{
    FStreamableManager& Manager =
        UAssetManager::GetStreamableManager();

    // 技能动画软引用
    FSoftObjectPath Path =
        SkillMontage.ToSoftObjectPath();

    // 保存加载句柄，便于管理资源生命周期
    LoadHandle = Manager.RequestAsyncLoad(
        Path,

        FStreamableDelegate::CreateUObject(
            this,
            &AMyCharacter::OnSkillLoaded
        )
    );
}
```

加载完成：

```cpp
void AMyCharacter::OnSkillLoaded()
{
    // 获取已经加载完成的资源
    UAnimMontage* Montage = SkillMontage.Get();

    if (IsValid(Montage))
    {
        // 更新技能资源状态
        bSkillResourceReady = true;
    }
}
```

更完整的项目还应考虑加载失败、请求取消、角色切换、重复请求和资源释放。

`RequestAsyncLoad` 的完成回调可能在之后的 Tick 执行，也可能在较长时间之后才执行，因此必须管理异步请求的生命周期。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/Engine/FStreamableManager/RequestAsyncLoad?application_version=5.5\&utm_source=chatgpt.com)

---

## 26.3 为什么不直接把 LoadObject 放到子线程？

例如：

```cpp
AsyncTask(
    ENamedThreads::AnyBackgroundThreadNormalTask,
    []()
    {
        // 不应随意这样实现异步资源加载
        LoadObject<UAnimMontage>(...);
    }
);
```

UE 资源加载涉及复杂的 UObject 管理、包依赖、加载线程协调和初始化过程。

引擎提供的异步资源加载系统已经针对这些过程进行了专门的设计。

即使使用 `RequestAsyncLoad()`，也不代表所有资源初始化工作都会完全脱离游戏线程。

大型角色资源集中完成加载、PostLoad、组件注册或渲染资源初始化，仍有可能造成卡顿。

因此商业项目中还会配合：

- 资源预加载。
- 分批加载。
- 分帧初始化。
- 软引用。
- Asset Bundle。
- 常用资源缓存。
- 资源生命周期管理。

---

# 二十七、多线程性能优化进阶

## 27.1 任务粒度 Task Granularity

假设需要执行 10000 次距离计算。

错误方案：

```cpp
for (int32 i = 0; i < 10000; ++i)
{
    UE::Tasks::Launch(
        UE_SOURCE_LOCATION,
        [i]()
        {
            // 仅仅计算一次简单距离
        }
    );
}
```

每个任务计算量太小，创建任务和调度任务的成本可能超过任务本身的计算成本。

更好的方式：

- 使用 `ParallelFor`。
- 批量处理多个对象。
- 根据目标平台测试批次大小。
- 使用空间分区减少计算总量。

**任务太小会增加调度开销，任务太大又容易造成负载不均衡。**

---

## 27.2 False Sharing 伪共享

这是中高级 C++ 和 UE 性能优化面试中比较常见的知识点。

CPU 读取内存时，通常以 Cache Line（缓存行）为单位。

很多现代 CPU 的缓存行大小为 64 字节，具体需要看硬件平台。

假设：

```cpp
struct FCounter
{
    std::atomic<int32> CountA{0};

    std::atomic<int32> CountB{0};
};
```

线程 A 不断修改 `CountA`。

线程 B 不断修改 `CountB`。

它们修改的是两个不同的变量，但这两个变量可能位于同一个缓存行。

```mermaid
flowchart TD
    A["CPU 核心 1"] --> B["修改 CountA"]
    C["CPU 核心 2"] --> D["修改 CountB"]
    B --> E["同一个 Cache Line"]
    D --> E
    E --> F["缓存一致性通信与缓存行争用"]
    F --> G["多线程性能下降"]
```

优化示例：

```cpp
// 假设目标平台缓存行是 64 字节

struct alignas(64) FThreadCounter
{
    std::atomic<int32> Count{0};
};

FThreadCounter Counters[8];
```

将高频独立写入的数据分隔到不同缓存行。

另一种更好的办法是每个任务使用独立的局部计数器，在任务结束后统一合并，减少共享写入。

---

## 27.3 Cache Locality 数据局部性

假设怪物数据如下。

```cpp
struct FMonsterData
{
    FVector Position;

    FVector Velocity;

    float Health;

    float Attack;

    float Defense;

    // 其他大量数据
};

TArray<FMonsterData> Monsters;
```

当只需要计算怪物距离时，CPU 可能顺便读取大量当前无用的数据。

这种结构叫：

**AoS（Array of Structures，结构数组）**

可以根据访问特点拆分为：

```cpp
struct FMonsterBatch
{
    TArray<FVector> Positions;

    TArray<FVector> Velocities;

    TArray<float> Healths;

    TArray<float> Attacks;
};
```

这种组织方式称为：

**SoA（Structure of Arrays，数组结构）**

| 对比 | AoS | SoA |
|---|---|---|
| 单个对象完整访问 | 方便 | 相对分散 |
| 大批量相同属性访问 | 可能读取较多无关数据 | 通常更高效 |
| SIMD 优化 | 相对困难 | 通常更方便 |
| 大规模并行计算 | 依赖具体布局 | 经常具有优势 |

这也是为什么大量单位同屏优化会涉及：

- Data-Oriented Design（面向数据设计）。
- ECS（实体组件系统）。
- UE Mass Entity。
- CPU Cache。
- SIMD。
- 批量任务调度。

---

## 27.4 Amdahl's Law 阿姆达尔定律

假设一个游戏模块：

- 80% 的计算可以并行。
- 20% 的计算必须串行。

那么使用 \(N\) 个核心后，理论加速比为：

\[
S(N)=\frac{1}{(1-P)+\frac{P}{N}}
\]

其中：

- \(P\) 为可以并行的工作比例。
- \(N\) 为处理核心数量。

取 \(P=0.8\)。

| CPU 核心数 | 理论加速比 |
|---|---:|
| 1 | 1.00 倍 |
| 2 | 1.67 倍 |
| 4 | 2.50 倍 |
| 8 | 3.33 倍 |
| 16 | 4.00 倍 |
| 32 | 4.44 倍 |
| 无限 | 5.00 倍 |

即使拥有无限数量的 CPU 核心，理论加速上限仍然是 5 倍。

这还没有考虑额外的线程调度和同步开销。

所以在 UE 项目中，主线程的串行逻辑、同步点、数据复制以及任务之间的依赖关系，都需要重点优化。

---

# 二十八、如何使用 Unreal Insights 分析多线程？

## 28.1 首先使用 stat unit

控制台输入：

```text
stat unit
```

主要观察：

| 指标 | 含义 |
|---|---|
| Frame | 整体帧时间 |
| Game | 游戏线程耗时 |
| Draw | 渲染线程耗时 |
| RHIT | RHI 线程耗时 |
| GPU | GPU 执行耗时 |

这是 Epic 官方推荐用于初步定位帧率瓶颈的命令之一。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/stat-commands-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

例如：

| 指标 | 耗时 |
|---|---:|
| Frame | 23 ms |
| Game | 22 ms |
| Draw | 8 ms |
| RHIT | 4 ms |
| GPU | 10 ms |

说明应该优先调查游戏线程。

但 Game 数值较高也可能包含等待时间，所以还需要继续查看具体执行轨迹。

---

## 28.2 开启任务追踪

启动参数：

```text
-trace=default,task
```

例如：

```text
MyGame.exe -trace=default,task
```

在 Unreal Insights 中打开 Timing Insights，查看：

- Game Thread。
- Render Thread。
- RHI Thread。
- Worker Thread。
- 任务前置依赖。
- 任务执行时间。
- 任务等待时间。
- Task Critical Path（任务关键路径）。

Epic 官方的 Task Graph Insights 支持查看任务关系及关键依赖路径。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/task-graph-insights-in-unreal-engine-5?lang=en-US\&utm_source=chatgpt.com)

---

## 28.3 给自己的代码添加性能标记

```cpp
#include "ProfilingDebugging/CpuProfilerTrace.h"

void UCombatManager::UpdateCombat()
{
    TRACE_CPUPROFILER_EVENT_SCOPE(
        CombatManager_UpdateCombat
    );

    CollectCombatData();

    CalculateCombat();

    ApplyCombatResult();
}
```

也可以对后台任务单独添加标记。

```cpp
UE::Tasks::Launch(
    UE_SOURCE_LOCATION,
    []()
    {
        TRACE_CPUPROFILER_EVENT_SCOPE(
            Combat_TargetScoring
        );

        // 大批量目标评分
    }
);
```

建议将一个复杂系统拆成三个独立统计范围。

```cpp
TRACE_CPUPROFILER_EVENT_SCOPE(Combat_CollectData);

TRACE_CPUPROFILER_EVENT_SCOPE(Combat_Calculate);

TRACE_CPUPROFILER_EVENT_SCOPE(Combat_ApplyResult);
```

实际使用时放到三个不同的函数或独立作用域中。

这样才能知道真正耗时的是：

- 收集数据。
- 工作线程计算。
- 等待任务完成。
- 汇总结果。
- 应用游戏状态。

---

## 28.4 如何判断多线程优化是否有效？

| Insights 中观察到的现象 | 可能原因 | 优化方案 |
|---|---|---|
| Game Thread 很忙，Worker 空闲 | 并行度不足 | 拆分独立计算任务 |
| Game Thread 长时间等待 | 结果获取过早 | 推迟汇合或调整依赖 |
| 所有 Worker 都很忙 | CPU 计算负载高 | 降低计算量、优化算法 |
| 部分 Worker 忙，其他空闲 | 工作量分配不均 | 调整任务粒度 |
| 大量极短任务 | 调度成本占比高 | 批量处理 |
| 大量锁等待 | 共享数据竞争 | 拆分数据、减少共享写入 |
| 某个任务特别长 | 关键路径过长 | 继续拆分或优化该任务 |
| 任务完成但应用结果很慢 | 主线程收尾过重 | 预计算、批量提交、合理分帧 |

注意：CPU 总利用率提升不一定代表优化成功。

最终应该观察：

- 整体帧时间是否下降。
- Game Thread 的关键路径是否缩短。
- 战斗峰值卡顿是否改善。
- P95、P99 帧时间是否改善。
- 输入响应是否变慢。
- 移动端功耗和发热是否增加。

---

# 二十九、UE5 常用多线程 API 总结

这是最值得记忆的一张表。

| API | 主要用途 | 调用方是否必须立即等待 | 推荐场景 |
|---|---|---|---|
| `AsyncTask` | 指定线程执行任务 | 否 | 后台任务、切回主线程 |
| `Async` | 异步执行并返回 Future | 否 | 独立后台工作 |
| `UE::Tasks::Launch` | 创建任务 | 否 | 短任务、计算任务 |
| `Prerequisites` | 建立任务依赖 | 否 | 多阶段任务 |
| `ParallelFor` | 并行循环 | 是，返回前汇合 | 大量独立数据计算 |
| `TaskGraph` | 图任务调度 | 否 | 引擎任务与传统任务代码 |
| `FRunnable` | 独立线程执行逻辑 | 否 | 长生命周期后台服务 |
| `FQueuedThreadPool` | 队列线程池 | 否 | 批量后台工作 |
| `FPipe` | 串行执行任务 | 否 | 有共享状态的串行处理 |
| `FEvent::Wait` | 等待线程事件 | 是 | 线程休眠与通知 |
| `TFuture::Get` | 获取结果 | 未完成时等待 | 异步返回值 |
| `TTask::GetResult` | 获取任务结果 | 未完成时等待 | 新任务系统返回值 |
| `RequestAsyncLoad` | 异步资源加载 | 否 | 技能、模型、动画加载 |
| `ENQUEUE_RENDER_COMMAND` | 提交渲染命令 | 通常否 | 渲染资源更新 |

---

# 三十、UE5 多线程高频面试题与标准答案

## 1. UE5 中有哪些主要线程？

**★★★★★**

主要包括 Game Thread、Render Thread、RHI Thread、Worker Thread，以及资源加载、音频、I/O 和物理相关线程或任务。

游戏线程负责游戏逻辑与世界状态，渲染线程组织绘制命令，RHI 线程负责底层图形接口相关工作，Worker Thread 通过任务系统执行可并行的计算。

---

## 2. TaskGraph 和线程池有什么区别？

**★★★★★**

线程池提供可重复利用的线程执行资源。

TaskGraph 在任务调度层支持任务依赖、执行顺序、线程选择、任务完成通知等机制，可以将多个相互依赖的任务组织成有向无环图。

UE5 的现代 Tasks System 与 TaskGraph 共用底层调度器和工作线程。

---

## 3. UE::Tasks 和 TaskGraph 有什么区别？

**★★★★★**

UE::Tasks 提供更现代的 C++ 任务接口，支持类型化返回值、任务依赖、嵌套任务、任务事件和 Pipe 等机制。

TaskGraph 在引擎历史代码、Tick 调度和大量现有系统中仍然非常常见。

新编写的独立计算任务可以优先考虑 UE::Tasks。

---

## 4. AsyncTask、Async、ParallelFor、FRunnable 如何选择？

**★★★★★**

- 指定线程执行简单任务，使用 `AsyncTask`。
- 异步执行后需要获取 Future，使用 `Async`。
- 大量独立循环计算，使用 `ParallelFor`。
- 复杂任务依赖，使用 `UE::Tasks`。
- 长期持续运行的专用线程，使用 `FRunnable`。

---

## 5. ParallelFor 是异步执行的吗？

**★★★★★**

其内部可以并行执行，但普通 `ParallelFor` 会在所有循环任务完成后才返回。

所以从调用者的角度看，它是具有同步汇合点的并行循环。

---

## 6. 子线程可以操作 Actor 吗？

**★★★★★**

普通 Gameplay 代码不应直接在后台线程操作 Actor。

主要原因包括 UObject 生命周期、GC、共享数据竞争、组件和 World 状态一致性。

推荐主线程收集数据快照，工作线程计算，在游戏线程复核并应用结果。

---

## 7. TWeakObjectPtr 是否能够保证 UObject 线程安全？

**★★★★★**

不能。

弱引用能够用于检查对象是否仍然有效，但不能保证对象内部数据访问安全，也不能让原本要求在游戏线程执行的 API 支持多线程调用。

---

## 8. TArray 是线程安全的吗？

**★★★★★**

普通 `TArray` 不提供通用的并发修改保护。

多个线程不能直接同时执行 `Add`、`Remove`、`SetNum` 等结构修改操作。

如果提前分配好数组，执行期间数组结构稳定，多个线程分别写入互不重叠的独立元素，通常可以安全并行计算。

---

## 9. Mutex 和 Atomic 有什么区别？

**★★★★★**

Mutex 用于保护完整的临界区，可以保护多个变量和复杂的数据结构。

Atomic 用于单个原子对象的读写、自增和比较交换等操作。

简单计数器和停止标记适合 Atomic，需要保证多个字段一致性的操作通常更适合互斥锁或明确的数据所有权设计。

---

## 10. 如何避免多线程死锁？

**★★★★★**

保证加锁顺序一致、减少嵌套锁、避免持有锁时等待其他任务，并且检查游戏线程与工作线程之间是否存在循环依赖。

在 UE 中尽量使用任务前置依赖和数据队列，减少主动阻塞等待。

---

## 11. 为什么使用多线程后性能反而下降？

**★★★★★**

常见原因包括：

- 任务创建成本高于实际计算成本。
- 任务拆分过细。
- 主线程频繁等待。
- 大量共享数据加锁。
- CPU 上下文切换。
- 数据复制开销。
- 内存带宽不足。
- CPU 缓存伪共享。
- 工作线程过多导致 CPU 争用。

需要通过 Unreal Insights 确定实际瓶颈。

---

## 12. 为什么游戏线程和渲染线程不会产生数据竞争？

**★★★★★**

UE 使用 Scene Proxy、渲染命令队列、数据复制、资源生命周期管理和 Fence 等机制，让游戏线程和渲染线程分别管理各自的数据。

跨线程更新通过明确的命令或同步机制完成。

如果开发者错误地跨线程读取共享对象，依然可能产生数据竞争。

---

## 13. 什么是工作窃取？

**★★★★**

当某个工作线程没有可执行任务时，可以从其他工作线程的可共享任务队列中获取任务，减少线程闲置，提高工作负载的均衡性。

---

## 14. 什么是伪共享？

**★★★★**

多个线程分别修改不同变量，但变量处于同一个 CPU 缓存行中，导致缓存一致性机制频繁传递或失效缓存行，从而降低性能。

常见解决方案包括缓存行对齐、分离高频写入数据和线程局部统计后统一合并。

---

## 15. 如何设计一个多线程战斗系统？

**★★★★★**

可以直接按照下面的思路回答。

> 我会先根据游戏逻辑划分必须在 Game Thread 上执行的操作，以及允许独立计算的任务。
>
> 主线程负责维护 Actor、Component、GAS、角色状态机及战斗时序，并收集角色位置、属性、攻击序号等数据快照。
>
> 对于大量怪物索敌、距离计算、角度筛选和 AI 评分，使用 UE::Tasks 或 ParallelFor 进行批量并行计算。
>
> 工作线程尽量只访问普通数据，通过任务返回值、独立结果数组或者线程安全队列提交结果。
>
> 游戏线程在指定阶段获取结果，检查对象生命周期、请求版本、技能实例和目标状态，再进行伤害结算与状态修改。
>
> 对于攻击判定、弹反、完美闪避等时序敏感逻辑，需要明确模拟时间和同步点，防止跨帧计算改变战斗结果。
>
> 最后使用 Unreal Insights 分析任务调度、工作线程负载、主线程等待及关键路径，确认优化收益。

---

# 三十一、最终总结

对于 UE5 动作游戏客户端开发，建议将整个多线程体系归纳成五层。

```mermaid
flowchart TD
    A["第一层：游戏逻辑<br/>Game Thread"] --> B["第二层：任务组织<br/>UE::Tasks、TaskGraph"]
    B --> C["第三层：任务执行<br/>Worker Thread、线程池"]
    C --> D["第四层：数据同步<br/>锁、原子操作、队列、依赖"]
    D --> E["第五层：结果应用<br/>状态复核、生命周期、性能分析"]
```

实际开发中，最值得掌握的设计模式是：

**主线程采集数据 → 工作线程并行计算 → 主线程校验并应用结果。**

对于中高级 UE5 游戏客户端岗位，除了会使用各种多线程 API，还应重点掌握以下五个核心能力。

1. **能够判断哪些工作可以安全并行。**
2. **能够正确处理 UObject 生命周期和数据竞争。**
3. **能够使用任务依赖减少不必要的等待。**
4. **能够保证多线程环境下战斗逻辑的时序正确性。**
5. **能够使用 Unreal Insights 找到真正的性能瓶颈。**

其中，建议将 **UE::Tasks 底层调度、TaskGraph、ParallelFor、UObject 线程安全、动画并行更新、Unreal Insights** 作为下一阶段深入阅读引擎源码的重点。
