# **UE5 多线程机制详解（底层原理 + C++ 实战 + 高频面试题）**

在 UE5 中，多线程不仅仅是创建一个子线程执行任务，而是一套涉及**线程管理、任务调度、线程同步、异步加载、并行渲染、动画求值、物理模拟和内存管理**的完整体系。

以鸣潮类大型商业动作游戏客户端开发为背景，多线程主要用于降低游戏主线程压力、充分利用 CPU 多核性能，以及减少资源加载和复杂计算导致的掉帧。

下面以 UE5 为主进行讲解，兼顾 UE4 中仍然大量使用的多线程接口。不同 UE5 小版本的底层调度实现会有所差异，源码调用链主要展示核心流程。

# **一、UE 多线程整体架构**

## **1. UE 中有哪些线程？**

<img width="739" height="793" alt="image" src="https://github.com/user-attachments/assets/68df1eb1-10da-48a9-9737-05d00d2c2d23" />

|线程名称|中文名称|主要职责|
|---|---|---|
|Game Thread（GT）|游戏主线程|Actor、Tick、蓝图、战斗逻辑|
|Render Thread（RT）|渲染线程|场景渲染准备、渲染指令生成|
|RHI Thread|渲染硬件接口线程|执行、转换及提交底层渲染指令|
|Worker Thread|工作线程|执行任务系统分配的任务|
|Async Loading Thread|异步加载线程|资产加载、反序列化等|
|Physics Thread / Tasks|物理线程或任务|Chaos 物理模拟|
|Audio Thread|音频线程|音频逻辑处理|
|Audio Render Thread|音频渲染线程|音频混合和输出|
|IO Thread|输入输出线程|文件读取、IO 请求处理|
|Custom Thread|自定义线程|项目自定义后台工作|

需要注意，以上是职责划分，并不代表 UE 在所有平台上都会为每一种职责创建一个独立的操作系统线程。

# **二、多线程基础概念**

## **1. 进程、线程、任务的区别**

|概念|英文|解释|
|---|---|---|
|进程|Process|操作系统资源分配的基本单位|
|线程|Thread|操作系统调度执行的基本单位|
|任务|Task|一段等待执行的工作逻辑|
|线程池|Thread Pool|一组可重复利用的线程|
|调度器|Scheduler|决定任务由哪个工作线程执行|
|上下文切换|Context Switch|CPU 保存当前线程状态并切换到其他线程|

UE Tasks 中的一个 Task 并不等于一个 Thread。

例如创建 1000 个任务，不代表 UE 会创建 1000 个线程。

<img width="737" height="445" alt="image" src="https://github.com/user-attachments/assets/2a2f0e85-9459-462b-abe0-3b2ab887951e" />

这样可以避免频繁创建、销毁线程，以及过多的线程上下文切换。

## **2. 并发、并行、异步的区别**

|概念|含义|
|---|---|
|并发（Concurrency）|多个任务在同一时间段内交替或同时推进|
|并行（Parallelism）|多个任务在同一时刻真正执行|
|异步（Asynchronous）|提交任务后，不必阻塞等待任务完成|
|同步（Synchronous）|当前操作需要等待相关操作完成才能继续|

<img width="735" height="455" alt="image" src="https://github.com/user-attachments/assets/0ac68c9f-9285-4edd-b2f1-6363b93ee9fc" />

异步不一定是多线程。例如 UE 将一个任务提交给 Game Thread，在之后的调度时机执行，也属于异步执行，但并没有真正并行计算。

# **三、UE 核心线程详解**

## **1. Game Thread（游戏主线程）**

Game Thread 是游戏客户端开发最常接触的线程。

主要负责：

- Actor、Component 的生命周期。
- Actor Tick、Component Tick。
- 蓝图逻辑执行。
- 玩家输入、角色移动和常规战斗逻辑。
- GAS 技能激活、GameplayEffect、属性修改。
- 常规网络 RPC、属性复制和游戏状态更新。
- UObject、World 等对象的常规管理。
- UMG UI 更新。

### **Game Thread 源码调用链**

```
GuardedMain()
    └── FEngineLoop::Tick()
            └── GEngine->Tick()
                    └── UGameEngine::Tick()
                            └── UWorld::Tick()
                                    ├── TickGroup 调度
                                    ├── Actor Tick
                                    ├── Component Tick
                                    ├── TimerManager
                                    ├── 网络处理
                                    └── 其他世界逻辑
```

以上是简化的调用关系，并非严格的逐行执行顺序。

相关源码：

```
Runtime/Launch/Private/LaunchEngineLoop.cpp
Runtime/Engine/Private/GameEngine.cpp
Runtime/Engine/Private/LevelTick.cpp
Runtime/Engine/Private/TickTaskManager.cpp
```

### **如何判断当前是否处于 Game Thread？**

```
if (IsInGameThread())
{
    UE_LOG(LogTemp, Log, TEXT("当前是游戏主线程"));
}
```

也可以使用：

```
check(IsInGameThread());
```

用于约束某个方法必须在主线程执行。

例如：

```
void AMyCharacter::ApplyDamage(float Damage)
{
    // 保证角色属性只能在游戏主线程修改
    check(IsInGameThread());

    Health -= Damage;
}
```

## **2. Render Thread（渲染线程）**

渲染线程主要负责 CPU 侧的渲染工作，而不是直接代替 GPU 完成渲染。

例如场景渲染准备、可见性处理、构建渲染 Pass、生成渲染指令等。这些工作的一部分还可以通过任务系统进一步并行化。

Game Thread 中的 `UPrimitiveComponent` 与 Render Thread 中的 `FPrimitiveSceneProxy` 是典型的跨线程数据隔离设计。

<img width="737" height="393" alt="image" src="https://github.com/user-attachments/assets/61ed531a-0038-4b0f-8d8a-b0dd51a16337" />

为什么不直接让渲染线程访问 Actor？

因为 Game Thread 可能正在修改 Actor 的属性，甚至销毁 Actor。Render Thread 直接访问这些数据会造成数据竞争或悬空指针问题。

因此 UE 通常采用：

**主线程准备数据 → 提交渲染命令 → 渲染线程消费自己的数据。**

### **提交渲染线程任务**

```
#include "RenderingThread.h"

void SubmitRenderTask()
{
    int32 Value = 100;

    ENQUEUE_RENDER_COMMAND(MyRenderCommand)(
        [Value](FRHICommandListImmediate& RHICmdList)
        {
            // 在渲染命令执行上下文中处理数据
            // 正常多线程渲染模式下由渲染线程执行

            UE_LOG(LogTemp, Log, TEXT("%d"), Value);
        }
    );
}
```

这里使用值捕获 `[Value]`，防止原函数执行结束后，渲染命令访问已经失效的局部变量。

## **3. RHI Thread（渲染硬件接口线程）**

RHI 全称 Rendering Hardware Interface，即渲染硬件接口。

UE 通过 RHI 屏蔽不同图形 API 之间的差异，例如 DirectX 12、Vulkan、Metal。

典型流程：

```
Game Thread
    ↓ 提交场景数据

Render Thread
    ↓ 生成渲染命令列表

RHI Thread（启用时）
    ↓ 转换并提交底层图形指令

DirectX / Vulkan / Metal
    ↓

GPU 执行
```

RHI Thread 能进一步降低 Render Thread 的压力，但是否使用独立的 RHI Thread 取决于平台、RHI 后端及引擎配置。

## **4. Game Thread、Render Thread、GPU 如何并行？**

<img width="738" height="457" alt="image" src="https://github.com/user-attachments/assets/e74446a3-07ee-4478-bc2f-2c95db573aeb" />

当 Game Thread 正在计算下一帧的战斗逻辑时，Render Thread 可能正在准备上一帧的渲染，而 GPU 正在执行更早提交的命令。

这种流水线并行能够提高吞吐量，但也可能增加输入到画面显示的延迟。

# **四、UE 多线程的六种常用实现方式**

这是 UE 客户端开发及面试中最核心的部分。

|方式|主要用途|推荐程度|
|---|---|---|
|`AsyncTask`|简单异步任务、切回主线程|很常用|
|`Async`|异步计算、获取返回值|很常用|
|`UE::Tasks`|UE5 任务依赖和并行调度|推荐优先掌握|
|`TaskGraph`|引擎任务图、线程调度|源码必学|
|`ParallelFor`|大量独立数据并行计算|很常用|
|`FRunnable`|自定义长期运行线程|特定场景使用|

另外还有 `FAsyncTask`、`FAutoDeleteAsyncTask` 和底层的 `FQueuedThreadPool`，后面也会介绍。

## **1. AsyncTask —— 简单异步任务**

头文件：

```
#include "Async/Async.h"
```

`AsyncTask` 可以将一个 Lambda 提交到指定线程或工作线程中执行。

### **基本用法**

```
AsyncTask(ENamedThreads::AnyBackgroundThreadNormalTask, []()
{
    // 工作线程：执行耗时计算
    int32 Result = 0;

    for (int32 i = 0; i < 10000; ++i)
    {
        Result += i;
    }

    // 将计算结果提交回游戏主线程
    AsyncTask(ENamedThreads::GameThread, [Result]()
    {
        // Game Thread：安全地处理游戏逻辑
        UE_LOG(LogTemp, Log, TEXT("结果：%d"), Result);
    });
});
```

### **执行过程**

<img width="737" height="574" alt="image" src="https://github.com/user-attachments/assets/408c38f6-ea1a-4eb9-8d5f-929b275e9105" />

### **常用线程类型**

|枚举|作用|
|---|---|
|`ENamedThreads::GameThread`|游戏主线程|
|`ENamedThreads::AnyThread`|由任务系统选择执行线程|
|`ENamedThreads::AnyNormalThreadNormalTask`|普通优先级工作线程任务|
|`ENamedThreads::AnyBackgroundThreadNormalTask`|后台优先级工作线程任务|
|`ENamedThreads::AnyHiPriThreadNormalTask`|高优先级工作线程任务|

这些枚举表达的是任务调度目标或优先级类别，不意味着每次调用都会创建一个新线程。

### **底层原理**

典型调用关系：

```
AsyncTask()
    ↓
FFunctionGraphTask::CreateAndDispatchWhenReady()
    ↓
创建 TaskGraph 任务
    ↓
检查前置依赖
    ↓
提交到调度系统
    ↓
目标线程执行 Lambda
```

`AsyncTask` 本质上是对任务图相关接口的便捷封装。

优点是使用简单，缺点是没有直接返回用于获取结果的 Future，也不适合构建复杂的任务依赖关系。

## **2. Async —— 支持异步返回值**

`Async` 可以通过 `TFuture` 获取异步任务的执行结果。

```
#include "Async/Async.h"

TFuture<int32> Future = Async(
    EAsyncExecution::ThreadPool,
    []() -> int32
    {
        // 在线程池中执行
        int32 Result = 0;

        for (int32 i = 0; i < 10000; ++i)
        {
            Result += i;
        }

        return Result;
    }
);
```

### **获取执行结果**

```
// 判断任务是否已经执行完成
if (Future.IsReady())
{
    int32 Result = Future.Get();

    UE_LOG(LogTemp, Log, TEXT("%d"), Result);
}
```

也可以直接调用：

```
int32 Result = Future.Get();
```

但如果任务尚未完成，`Get()` 将阻塞当前线程。

如果在 Game Thread 上立即调用 `Get()`，就可能导致主线程等待，失去异步处理的意义。

### **EAsyncExecution 常用类型**

|类型|执行方式|适用场景|
|---|---|---|
|`TaskGraph`|任务系统|短时间计算|
|`ThreadPool`|通用线程池|相对较重的后台工作|
|`LargeThreadPool`|大型线程池（视环境而定）|特定的大量后台任务|
|`Thread`|创建独立线程|较长时间运行的任务|
|`TaskGraphMainThread`|游戏主线程任务|返回主线程处理|
|`TaskGraphMainTick`|主线程合适的 Tick 调度时机|需要避开不合适执行上下文的任务|

具体枚举及支持情况与 UE 版本有关。

### **TPromise 和 TFuture 的关系**

- `TPromise`：负责设置异步结果。
- `TFuture`：负责获取异步结果。
- Shared State：Promise 和 Future 共同关联的结果状态。

```
TPromise<int32> Promise;

// 获取与 Promise 对应的 Future
TFuture<int32> Future = Promise.GetFuture();

AsyncTask(
    ENamedThreads::AnyBackgroundThreadNormalTask,
    [Promise = MoveTemp(Promise)]() mutable
    {
        // 生产结果
        Promise.SetValue(100);
    }
);

// 后续检查结果是否准备完成
if (Future.IsReady())
{
    int32 Result = Future.Get();
}
```

`Async` 内部就会使用类似的结果传递机制。

## **3. UE::Tasks —— UE5 新任务系统（重点）**

`UE::Tasks` 是 UE5 提供的现代任务系统，适合构建复杂的异步计算和任务依赖关系。

它与传统 TaskGraph 在现代 UE5 中共享底层调度器和工作线程，并不是两套完全独立的线程池。

### **基本用法**

```
#include "Tasks/Task.h"

using namespace UE::Tasks;

FTask Task = Launch(
    UE_SOURCE_LOCATION,
    []()
    {
        // 执行异步任务
        UE_LOG(LogTemp, Log, TEXT("执行 Task"));
    }
);
```

其中：

|名词|中文解释|
|---|---|
|`FTask`|无返回值任务的句柄|
|`TTask<T>`|带返回值的任务句柄|
|`Launch`|创建并调度任务|
|`UE_SOURCE_LOCATION`|提供源码位置等调试信息|
|`ETaskPriority`|任务优先级|
|Prerequisite|前置依赖任务|
|Nested Task|嵌套任务|

### **带返回值的任务**

```
TTask<int32> Task = Launch(
    UE_SOURCE_LOCATION,
    []() -> int32
    {
        return 100 + 200;
    }
);

if (Task.IsCompleted())
{
    int32 Result = Task.GetResult();
}
```

`GetResult()` 在任务尚未完成时也可能产生等待。

### **任务依赖（Prerequisites）**

例如战斗系统中有三个计算任务：

- A：计算基础攻击伤害。
- B：计算属性加成。
- C：等待 A、B 完成后，计算最终伤害。

<img width="737" height="407" alt="image" src="https://github.com/user-attachments/assets/d1f542c2-096d-42f3-bc38-8f8b74412f30" />

```
using namespace UE::Tasks;

TTask<float> TaskA = Launch(
    UE_SOURCE_LOCATION,
    []()
    {
        return 100.0f;
    }
);

TTask<float> TaskB = Launch(
    UE_SOURCE_LOCATION,
    []()
    {
        return 1.5f;
    }
);

// TaskC 依赖 TaskA 和 TaskB
TTask<float> TaskC = Launch(
    UE_SOURCE_LOCATION,
    [TaskA, TaskB]()
    {
        // 前置任务已经完成，因此可以获取结果
        return TaskA.GetResult() * TaskB.GetResult();
    },
    Prerequisites(TaskA, TaskB)
);
```

任务 C 在前置任务完成之前不会进入正常的可执行状态，因此不需要占用一个 Worker Thread 不断等待 A 和 B。

这里用伤害计算演示任务依赖，并不意味着实际项目中应该为每一次简单的伤害乘法创建三个任务。任务粒度太小反而会降低性能。

### **Nested Task（嵌套任务）**

父任务的完成可以依赖其内部创建的子任务。

```
FTask ParentTask = Launch(
    UE_SOURCE_LOCATION,
    []()
    {
        FTask ChildTask = Launch(
            UE_SOURCE_LOCATION,
            []()
            {
                // 子任务
            }
        );

        // 将子任务加入当前任务的完成依赖
        AddNested(ChildTask);
    }
);
```

这样，父任务函数体即使已经执行完毕，父任务的完成状态仍然会等待嵌套子任务。

相比在父任务内部直接调用 `ChildTask.Wait()`，这种方式通常能减少不必要的阻塞。

### **FPipe（任务管道）**

`FPipe` 可以让同一管道内的任务互斥、串行执行，适合保护一份共享的数据。

```
#include "Tasks/Pipe.h"

// Pipe 的生命周期必须覆盖相关任务
FPipe Pipe(TEXT("CombatDataPipe"));

FTask TaskA = Pipe.Launch(
    UE_SOURCE_LOCATION,
    []()
    {
        // 修改共享数据
    }
);

FTask TaskB = Pipe.Launch(
    UE_SOURCE_LOCATION,
    []()
    {
        // 处理同一份共享数据
    }
);
```

需要注意，`FPipe` 保证的是管道内任务不会并发执行，不保证它们一定在同一条操作系统线程上运行；存在额外前置依赖时，也不能简单地把它理解为严格的提交顺序 FIFO 队列。

### **FTaskEvent（任务事件）**

```
FTaskEvent Event{UE_SOURCE_LOCATION};

// 等待 Event 被触发
FTask Task = Launch(
    UE_SOURCE_LOCATION,
    []()
    {
        // 事件触发后才能执行
    },
    Event
);

// 解除任务的事件依赖
Event.Trigger();
```

这适合等待数据准备、其他模块完成初始化等场景。

### **Wait 的重要底层细节**

UE Tasks 的 `Wait()` 不一定只是让调用线程进入休眠。对于尚未开始执行的任务，调度系统在满足条件时可能尝试直接在等待线程上执行相关任务（Task Retraction，任务撤回执行）。

此外，UE5.5 起引入的 Oversubscription（超额线程调度）机制可以在部分等待场景中唤醒备用线程，缓解工作线程被阻塞导致的调度问题。

因此：

**使用** `UE::Tasks::Launch()` **不代表任务必然在某个固定的子线程上运行。**

## **4. TaskGraph —— 传统任务图系统（底层重点）**

TaskGraph 是 UE 大量引擎模块使用的任务调度接口。

核心类型：

|类型|作用|
|---|---|
|`FTaskGraphInterface`|任务图系统接口|
|`TGraphTask`|模板化的任务对象|
|`FGraphEvent`|任务完成及依赖管理|
|`FGraphEventRef`|任务完成事件句柄|
|`FGraphEventArray`|多个任务完成事件集合|
|`FFunctionGraphTask`|基于函数或 Lambda 的图任务|
|`ENamedThreads`|目标线程及优先级描述|

### **创建任务**

```
#include "Async/TaskGraphInterfaces.h"

FGraphEventRef TaskA =
    FFunctionGraphTask::CreateAndDispatchWhenReady(
        []()
        {
            UE_LOG(LogTemp, Log, TEXT("TaskA"));
        },
        TStatId(),
        nullptr,
        ENamedThreads::AnyThread
    );
```

### **创建有依赖关系的任务**

```
FGraphEventArray Prerequisites;
Prerequisites.Add(TaskA);

FGraphEventRef TaskB =
    FFunctionGraphTask::CreateAndDispatchWhenReady(
        []()
        {
            // TaskA 完成之后才执行
            UE_LOG(LogTemp, Log, TEXT("TaskB"));
        },
        TStatId(),
        &Prerequisites,
        ENamedThreads::GameThread
    );
```

这里 TaskB 不仅依赖 TaskA，还被指定到 Game Thread 执行。

### **TaskGraph 与 UE::Tasks 的区别**

|对比|TaskGraph|UE::Tasks|
|---|---|---|
|历史|UE4 已广泛使用|UE5 现代任务接口|
|API|相对复杂|更简洁|
|返回值|通常自行管理|原生支持 `TTask<T>`|
|前置依赖|支持|支持|
|嵌套任务|支持相应完成依赖机制|`AddNested`|
|指定命名线程|常用|有相应扩展优先级及调度方式|
|串行任务管道|通常自行组织|`FPipe`|
|新项目选择|兼容现有引擎模块|优先考虑纯计算任务|

## **5. ParallelFor —— 并行循环**

`ParallelFor` 是将一个循环拆分给多个工作线程处理的工具。

头文件：

```
#include "Async/ParallelFor.h"
```

普通循环：

```
for (int32 i = 0; i < Count; ++i)
{
    Results[i] = Calculate(i);
}
```

并行循环：

```
ParallelFor(Count, [&](int32 Index)
{
    Results[Index] = Calculate(Index);
});
```

### **实战示例：批量计算敌人与玩家的距离**

```
TArray<FVector> EnemyPositions;
TArray<float> Distances;

// 假设已经在主线程收集敌人坐标
const FVector PlayerPosition = FVector(100, 200, 0);

// 提前分配结果数组
Distances.SetNum(EnemyPositions.Num());

ParallelFor(EnemyPositions.Num(), [&](int32 Index)
{
    // 每个任务写入不同的数组元素
    // 不修改数组容量，也不直接访问 Actor

    Distances[Index] = FVector::DistSquared(
        PlayerPosition,
        EnemyPositions[Index]
    );
});

// ParallelFor 返回后，所有循环任务已经完成
```

<img width="740" height="396" alt="image" src="https://github.com/user-attachments/assets/3eae6e64-f2f4-46fc-a46c-aa0043902ac6" />

### **错误用法**

```
TArray<int32> Results;

ParallelFor(1000, [&](int32 Index)
{
    // 错误：多个线程同时修改 TArray
    Results.Add(Index);
});
```

原因是 `TArray::Add()` 可能修改数组长度、容量并触发内存重新分配。

正确写法：

```
TArray<int32> Results;
Results.SetNum(1000);

ParallelFor(1000, [&](int32 Index)
{
    // 每个线程处理独立元素
    Results[Index] = Index * 2;
});
```

前提是元素之间独立，并且其他线程不会同时调整数组结构。

### **ParallelFor 是异步还是同步？**

这是非常经典的面试问题。

**ParallelFor 内部是并行执行的，但对于调用者来说是同步接口。**

调用线程通常也可以参与计算，并且必须等待整个循环结束后才能继续执行后面的代码。

### **适用场景**

适合批量距离计算、AI 评分、空间数据处理、顶点计算、纯数学运算等相互独立的 CPU 任务。

不适合直接遍历并修改 Actor、批量执行 GAS 技能、执行存在复杂数据依赖的逻辑，或者每个元素计算量非常小的循环。

## **6. FRunnable + FRunnableThread —— 自定义线程**

前面的接口主要是向现有调度系统提交任务。

`FRunnableThread` 则可以创建独立线程，`FRunnable` 定义该线程具体执行什么工作。

### **FRunnable 生命周期**

<img width="740" height="577" alt="image" src="https://github.com/user-attachments/assets/999c92d1-e9ac-4ed4-84a9-dfe385c36fa8" />

|方法|作用|
|---|---|
|`Init()`|线程初始化，返回 false 表示初始化失败|
|`Run()`|线程真正执行的逻辑|
|`Stop()`|请求线程停止|
|`Exit()`|正常退出时的清理工作|
|`WaitForCompletion()`|等待线程彻底结束|

### **完整 C++ 示例**

下面创建一个带事件唤醒机制的长期工作线程，避免使用无限循环持续占用 CPU。

```
#include "CoreMinimal.h"
#include "HAL/Runnable.h"
#include "HAL/RunnableThread.h"
#include "HAL/PlatformProcess.h"
#include "HAL/Event.h"
#include "Templates/Atomic.h"

class FMyWorker final : public FRunnable
{
private:

    // 操作系统线程的 UE 封装
    FRunnableThread* Thread = nullptr;

    // 用于线程停止与跨线程通信
    TAtomic<bool> bRunning{true};

    // 自动重置事件：没有工作时让线程等待
    FEvent* WakeEvent = nullptr;

public:

    FMyWorker()
    {
        WakeEvent =
            FPlatformProcess::GetSynchEventFromPool(false);
    }

    bool Start()
    {
        // 防止重复创建线程
        if (Thread != nullptr)
        {
            return false;
        }

        bRunning.Store(true);

        Thread = FRunnableThread::Create(
            this,
            TEXT("MyCustomWorker")
        );

        return Thread != nullptr;
    }

    virtual bool Init() override
    {
        // 初始化线程相关资源
        return true;
    }

    virtual uint32 Run() override
    {
        while (bRunning.Load())
        {
            // 无工作时进入等待状态
            WakeEvent->Wait();

            if (!bRunning.Load())
            {
                break;
            }

            // 被唤醒后执行后台工作
            DoWork();
        }

        return 0;
    }

    void NotifyWork()
    {
        // 通知后台线程有工作需要处理
        WakeEvent->Trigger();
    }

    virtual void Stop() override
    {
        // 设置退出标记
        bRunning.Store(false);

        // 防止线程还阻塞在 Wait 中
        WakeEvent->Trigger();
    }

    virtual void Exit() override
    {
        // 清理工作线程内部资源
    }

    void DoWork()
    {
        // 执行后台计算
        // 不直接修改 Actor、Component、UI
    }

    virtual ~FMyWorker() override
    {
        // 由拥有者线程调用析构
        Stop();

        if (Thread)
        {
            // 确保 Run 已经结束
            Thread->WaitForCompletion();

            delete Thread;
            Thread = nullptr;
        }

        // 此时线程已不再访问 Event
        FPlatformProcess::ReturnSynchEventToPool(WakeEvent);
        WakeEvent = nullptr;
    }
};
```

使用方式：

```
TUniquePtr<FMyWorker> Worker = MakeUnique<FMyWorker>();

if (Worker->Start())
{
    Worker->NotifyWork();
}

// 不再使用时，由拥有者线程释放
Worker.Reset();
```

这个示例演示的是事件通知和安全退出。如果每次通知都代表一条必须执行的独立工作，还需要搭配任务队列，因为多次 `Trigger()` 可能合并为一次唤醒。

### **FRunnable 的适用场景**

例如长期 Socket 接收、外部硬件通信、持续数据流处理、独立文件服务，以及需要专用线程上下文的第三方 SDK。

如果只是计算一次敌人距离或者执行一次资源处理，通常没有必要创建 FRunnableThread，直接使用任务系统或线程池更合适。

# **五、UE 线程池（Thread Pool）底层原理**

## **1. 为什么需要线程池？**

假设有 1000 个敌人需要进行 AI 计算。

如果为每个敌人创建一个操作系统线程，会产生大量的线程栈内存开销、线程创建和销毁开销、上下文切换开销。

线程池则提前创建一定数量的工作线程，并让这些线程重复执行不同的任务。

<img width="737" height="530" alt="image" src="https://github.com/user-attachments/assets/5d38f3b7-9d0f-407f-a157-7ace103d4f8f" />

## **2. UE 线程池核心类型**

|类型|中文解释|
|---|---|
|`FQueuedThreadPool`|线程池抽象接口|
|`FQueuedThreadPoolBase`|常见线程池实现|
|`FQueuedThread`|线程池中的工作线程封装|
|`IQueuedWork`|等待执行的工作接口|
|`GThreadPool`|全局通用线程池|
|`FEvent`|用于等待与唤醒的同步事件|

典型源码位置：

```
Runtime/Core/Public/Misc/QueuedThreadPool.h
Runtime/Core/Private/HAL/ThreadingBase.cpp
Runtime/Core/Public/Async/AsyncWork.h
```

## **3. 线程池执行过程**

以传统 `FQueuedThreadPool` 实现为例：

```
AddQueuedWork()
    │
    ├── 存在空闲线程
    │       ├── 将工作交给空闲线程
    │       └── 触发事件唤醒线程
    │
    └── 不存在空闲线程
            └── 将任务加入等待队列

Worker Thread
    │
    ├── FEvent::Wait()
    ├── 被唤醒
    ├── IQueuedWork::DoThreadedWork()
    ├── 尝试获取下一个工作
    └── 无工作时重新进入等待状态
```

线程池核心思想是：

**生产者负责提交任务，消费者负责执行任务，没有任务时休眠，有任务时唤醒。**

## **4. FAsyncTask**

`FAsyncTask` 是基于传统后台工作和线程池的任务封装。

```
#include "Async/AsyncWork.h"

class FCalculateTask : public FNonAbandonableTask
{
    friend class FAsyncTask<FCalculateTask>;

private:

    int32 Result = 0;

public:

    void DoWork()
    {
        // 后台线程执行的工作
        for (int32 i = 0; i < 10000; ++i)
        {
            Result += i;
        }
    }

    int32 GetResult() const
    {
        return Result;
    }

    FORCEINLINE TStatId GetStatId() const
    {
        RETURN_QUICK_DECLARE_CYCLE_STAT(
            FCalculateTask,
            STATGROUP_ThreadPoolAsyncTasks
        );
    }
};
```

启动任务：

```
FAsyncTask<FCalculateTask>* Task =
    new FAsyncTask<FCalculateTask>();

// 提交到后台线程池
Task->StartBackgroundTask();
```

后续检查任务：

```
if (Task && Task->IsDone())
{
    Task->EnsureCompletion();

    int32 Result = Task->GetTask().GetResult();

    delete Task;
    Task = nullptr;
}
```

如果对象即将销毁而任务尚未完成，需要先确保任务结束，再释放任务对象。

## **5. FAutoDeleteAsyncTask**

与 `FAsyncTask` 类似，但是任务完成后自动销毁自身。

```
(new FAutoDeleteAsyncTask<FMyTask>())
    ->StartBackgroundTask();
```

|对比|FAsyncTask|FAutoDeleteAsyncTask|
|---|---|---|
|生命周期|手动管理|完成后自动销毁|
|获取结果|可以|需要额外结果传递机制|
|完成状态查询|可以|不应持有对象指针进行查询|
|适用场景|需要管理任务状态|提交后无需管理任务对象|

# **六、UE5 任务调度器底层原理**

这是中高级 UE 客户端面试的重要内容。

## **1. 为什么任务系统比普通线程池更复杂？**

普通线程池主要解决：

```
有任务 → 分配线程 → 执行任务
```

任务系统还需要处理：

任务优先级、任务依赖、命名线程、嵌套任务、负载均衡、工作窃取和线程等待。

现代 UE5 的任务调度可以重点关注以下源码：

```
Runtime/Core/Public/Tasks/Task.h
Runtime/Core/Public/Tasks/TaskPrivate.h
Runtime/Core/Public/Tasks/Pipe.h

Runtime/Core/Public/Async/TaskGraphInterfaces.h
Runtime/Core/Private/Async/TaskGraph.cpp

Runtime/Core/Public/Async/Fundamental/Task.h
Runtime/Core/Public/Async/Fundamental/Scheduler.h
Runtime/Core/Private/Async/Fundamental/Scheduler.cpp
```

## **2. LowLevelTasks（底层任务系统）**

现代 UE5 的任务系统可以从逻辑上分为三层。

<img width="737" height="511" alt="image" src="https://github.com/user-attachments/assets/f30842af-f427-488f-a87f-2e93c641d4e0" />

其中：

`LowLevelTasks::FTask` 表示底层可执行任务，`LowLevelTasks::FScheduler` 负责底层任务调度及工作线程管理。

上层 `UE::Tasks` 负责组织更丰富的任务依赖、完成状态和结果。

## **3. DAG 有向无环图**

DAG 全称 Directed Acyclic Graph。

任务系统通过 DAG 表达任务之间的执行依赖。

<img width="737" height="470" alt="image" src="https://github.com/user-attachments/assets/7760ec98-2e94-47e9-9cd8-bf8695a1bb40" />

在概念上，可以通过依赖计数来理解调度过程：

```
// 伪代码，不是 UE 实际源码
struct FTaskNode
{
    // 尚未完成的前置任务数量
    Atomic<int> PendingDependencies;

    // 当前任务完成后可以尝试调度的后续任务
    Array<FTaskNode*> SubsequentTasks;
};
```

任务 A 完成：

```
// 伪代码
for (FTaskNode* Next : SubsequentTasks)
{
    // 原子操作减少依赖数量
    if (--Next->PendingDependencies == 0)
    {
        // 所有依赖都已完成
        Scheduler.Enqueue(Next);
    }
}
```

实际 UE 实现还涉及任务状态、原子操作、任务生命周期和竞争条件处理，但核心思想相同：只有依赖满足后，任务才能进入可执行状态。

## **4. Work Stealing（工作窃取）**

如果每个线程只处理自己的任务队列，可能导致负载不均衡。

<img width="737" height="381" alt="image" src="https://github.com/user-attachments/assets/6bd2e8d8-86bd-43f0-9118-1fb1b82510eb" />

工作窃取的作用主要是减少线程空闲、改善负载均衡、降低所有线程竞争同一个中央队列的压力。

需要注意，并不是 UE 所有线程池都采用完全相同的工作窃取实现。传统 `FQueuedThreadPool` 和现代 `LowLevelTasks` 调度器应当区分理解。

# **七、UE 线程安全与线程同步（面试重点）**

多线程开发中，最困难的不是如何创建线程，而是如何保证多个线程正确访问数据。

## **1. Race Condition（竞态条件）**

例如：

```
int32 Health = 100;
```

线程 A：

```
Health -= 20;
```

线程 B：

```
Health -= 30;
```

预期结果是 50，但实际可能出现错误。

因为 `Health -= 20` 通常包含读取、计算、写回三个逻辑步骤。

<img width="737" height="234" alt="image" src="https://github.com/user-attachments/assets/853e395d-74f8-4699-927d-e87820d5547b" />

这是典型的丢失更新问题。从 C++ 内存模型角度来说，这种未同步的并发读写属于 Data Race（数据竞争），会导致未定义行为，实际结果不局限于图中的两种情况。

## **2. UE 常用线程同步工具**

|类型|中文名称|用途|
|---|---|---|
|`FCriticalSection`|临界区 / 互斥锁|保护共享数据|
|`FScopeLock`|作用域锁|自动加锁、解锁|
|`FRWLock`|读写锁|多线程读、独占写|
|`FReadScopeLock`|读作用域锁|共享读取|
|`FWriteScopeLock`|写作用域锁|独占修改|
|`TAtomic`|原子变量|原子读写及修改|
|`FEvent`|同步事件|等待和唤醒线程|
|`TQueue`|队列|支持特定模式的线程通信|
|`FPlatformAtomics`|平台原子操作|底层原子指令封装|
|`thread_local`|线程局部存储|每个线程拥有独立数据|

## **3. FCriticalSection（互斥锁）**

```
#include "HAL/CriticalSection.h"

FCriticalSection Mutex;
int32 Health = 100;
```

线程安全地修改：

```
Mutex.Lock();

Health -= 20;

Mutex.Unlock();
```

当线程 A 获得锁后，线程 B 如果也尝试获得该锁，必须等待线程 A 释放锁。

### **更推荐 FScopeLock**

```
#include "Misc/ScopeLock.h"

void ModifyHealth(int32 Damage)
{
    // 构造时自动加锁
    FScopeLock Lock(&Mutex);

    Health -= Damage;

    // 函数退出时自动解锁
}
```

这属于 RAII（Resource Acquisition Is Initialization，资源获取即初始化）思想。

```
{
    FScopeLock Lock(&Mutex);

    // 临界区
    ModifySharedData();

} // Lock 对象析构，自动解锁
```

优点是即使函数提前 `return`，锁对象也会正常析构，不容易发生忘记解锁的问题。

### **锁粒度**

错误设计：

```
void Process()
{
    FScopeLock Lock(&Mutex);

    // 整个耗时计算都在锁内
    HeavyCalculation();

    SharedResult = 100;
}
```

更合理的设计：

```
void Process()
{
    // 假设计算不依赖共享可变数据
    int32 Result = HeavyCalculation();

    {
        // 只对共享数据写入进行保护
        FScopeLock Lock(&Mutex);

        SharedResult = Result;
    }
}
```

锁保护的范围越大，其他线程等待的时间通常就越长。

## **4. FRWLock（读写锁）**

普通互斥锁同一时刻只允许一个线程进入。

读写锁允许多个线程同时读，但是写入必须独占。

<img width="737" height="218" alt="image" src="https://github.com/user-attachments/assets/96f1225a-c034-4f59-8192-675703bd696d" />

代码：

```
#include "HAL/PlatformRWLock.h"
#include "Misc/ScopeRWLock.h"

FRWLock RWLock;
TMap<int32, float> SkillData;
```

读取数据：

```
float GetDamage(int32 SkillID)
{
    FReadScopeLock Lock(RWLock);

    // 多个线程可以同时读取
    return SkillData.FindRef(SkillID);
}
```

修改数据：

```
void SetDamage(int32 SkillID, float Damage)
{
    FWriteScopeLock Lock(RWLock);

    // 写入操作独占
    SkillData.Add(SkillID, Damage);
}
```

比较适合读多写少的数据，例如技能数值查询表、AI 配置缓存等。

但是读写锁不一定比互斥锁快。数据量很小、锁持有时间很短或读写竞争严重时，读写锁自身的管理成本可能更高。

## **5. TAtomic（原子变量）**

原子操作是从其他线程观察时不可分割的操作。

```
#include "Templates/Atomic.h"

TAtomic<int32> Counter{0};
```

多个线程执行：

```
Counter.FetchAdd(1);
```

读取：

```
int32 Value = Counter.Load();
```

设置：

```
Counter.Store(100);
```

### **原子操作的底层原理**

CPU 通常通过硬件提供的原子读改写指令及缓存一致性机制实现原子操作。

常见概念：

|名词|中文解释|
|---|---|
|CAS|Compare And Swap，比较并交换|
|RMW|Read Modify Write，读改写操作|
|Memory Barrier|内存屏障|
|Cache Coherence|缓存一致性|
|Memory Ordering|内存顺序|
|Acquire|获取语义|
|Release|释放语义|

CAS 可以理解为：

```
// 逻辑伪代码，实际过程由原子操作完成

if (CurrentValue == ExpectedValue)
{
    CurrentValue = NewValue;
    return true;
}

return false;
```

### **原子变量能代替锁吗？**

不能完全代替。

例如：

```
TAtomic<int32> Health{100};
TAtomic<int32> Shield{50};
```

虽然两个变量各自是原子的，但下面的组合逻辑不是一个整体原子操作：

```
// 检查护盾
if (Shield.Load() >= 20)
{
    Shield.FetchSub(20);
}
else
{
    Health.FetchSub(20);
}
```

多个线程可能同时通过护盾判断，导致扣除结果错误。

因此原子变量适合简单计数、状态标记等场景；涉及多个变量的一致性或复杂业务逻辑，通常需要锁或专门的并发算法。

## **6. FEvent（线程事件）**

`FEvent` 主要用于线程间的等待和通知。

```
FEvent* Event =
    FPlatformProcess::GetSynchEventFromPool(false);
```

线程 A：

```
// 阻塞当前线程，直到事件被触发
Event->Wait();
```

线程 B：

```
// 唤醒等待事件的线程
Event->Trigger();
```

使用完毕，并确保没有线程继续访问事件后：

```
FPlatformProcess::ReturnSynchEventToPool(Event);
```

### **自动重置与手动重置**

|类型|行为|
|---|---|
|Auto Reset|通常释放一个等待者后自动恢复未触发状态|
|Manual Reset|触发后保持有信号状态，直到主动调用 Reset|

```
// 自动重置
FEvent* AutoEvent =
    FPlatformProcess::GetSynchEventFromPool(false);

// 手动重置
FEvent* ManualEvent =
    FPlatformProcess::GetSynchEventFromPool(true);
```

相比下面这种不断轮询的写法：

```
while (!bHasWork.Load())
{
    // 持续占用 CPU
}
```

使用 `FEvent` 能让没有工作可做的线程进入等待状态。

## **7. TQueue（线程安全队列）**

`TQueue` 非常适合在工作线程和 Game Thread 之间传递计算结果。

```
#include "Containers/Queue.h"

TQueue<int32, EQueueMode::Mpsc> ResultQueue;
```

工作线程：

```
ResultQueue.Enqueue(100);
ResultQueue.Enqueue(200);
```

主线程：

```
int32 Result;

while (ResultQueue.Dequeue(Result))
{
    // 处理后台线程计算结果
    UE_LOG(LogTemp, Log, TEXT("%d"), Result);
}
```

### **SPSC 和 MPSC**

|模式|英文|含义|
|---|---|---|
|SPSC|Single Producer Single Consumer|单生产者、单消费者|
|MPSC|Multiple Producers Single Consumer|多生产者、单消费者|
|MPMC|Multiple Producers Multiple Consumers|多生产者、多消费者|

UE 的 `TQueue` 支持 SPSC、MPSC 等模式，但不能直接将 MPSC 当成 MPMC 使用。

<img width="738" height="405" alt="image" src="https://github.com/user-attachments/assets/b093c7b8-8234-493d-a14f-594140b80668" />

这种设计非常适合大型动作游戏，将数据计算和游戏状态修改分离。

# **八、多线程常见问题**

## **1. Deadlock（死锁）**

线程 A 持有锁 A，等待锁 B。

线程 B 持有锁 B，等待锁 A。

<img width="740" height="404" alt="image" src="https://github.com/user-attachments/assets/f70ff4be-b30e-4487-863e-abaaf41d19cc" />

错误代码：

```
// 线程 A
{
    FScopeLock LockA(&MutexA);
    FScopeLock LockB(&MutexB);
}
```

```
// 线程 B
{
    FScopeLock LockB(&MutexB);
    FScopeLock LockA(&MutexA);
}
```

解决办法之一是统一锁的获取顺序：

```
// 所有线程都按照 A -> B 的顺序加锁

FScopeLock LockA(&MutexA);
FScopeLock LockB(&MutexB);
```

### **UE 中另一种常见死锁**

```
Game Thread
    ↓
等待 Worker 完成

Worker Thread
    ↓
等待 Game Thread 执行回调

双方互相等待
    ↓
游戏卡死
```

例如主线程调用 Future.Get()，而后台任务必须等待主线程处理某个任务后才能返回结果。

这种问题即使没有显式互斥锁，也可能发生。

## **2. Thread Starvation（线程饥饿）**

某些任务因为优先级、资源竞争等原因，长时间得不到执行机会。

例如大量高优先级计算持续进入调度器，低优先级任务一直无法及时执行。

## **3. Priority Inversion（优先级反转）**

高优先级线程需要等待低优先级线程持有的锁，而低优先级线程又没有及时获得 CPU 执行机会。

所以不能单纯通过提高任务优先级来解决所有性能问题。

## **4. False Sharing（伪共享）**

这是多线程性能优化中的经典问题。

假设两个线程分别修改不同变量：

```
struct FThreadCounters
{
    TAtomic<int32> CounterA{0};
    TAtomic<int32> CounterB{0};
};
```

两个变量虽然没有直接发生数据竞争，却可能处在同一条 CPU Cache Line（缓存行）中。

<img width="737" height="470" alt="image" src="https://github.com/user-attachments/assets/d8edbbaa-6e6a-47df-a13d-cfda9e454cf4" />

可以根据平台缓存行大小进行对齐：

```
// 假设目标平台缓存行大小为 64 字节
struct alignas(64) FThreadCounter
{
    TAtomic<int32> Counter{0};
};

FThreadCounter CounterA;
FThreadCounter CounterB;
```

缓存行常见大小为 64 字节，但具体应以目标硬件为准。

另外，优先考虑让每个线程维护自己的局部计数，最后统一汇总，往往比频繁执行共享原子操作更高效。

# **九、UObject 与多线程（UE 面试必问）**

## **1. 为什么不能随意在子线程访问 UObject？**

因为 UE 大量 Gameplay API 是围绕 Game Thread 设计的。

例如：

```
AsyncTask(ENamedThreads::AnyThread, [this]()
{
    // 不推荐：在任意工作线程直接修改 Actor
    SetActorLocation(FVector(100, 200, 300));

    // 不推荐：可能涉及多个游戏系统
    Destroy();

    // 不推荐：可能访问非线程安全数据
    GetWorld()->SpawnActor<AActor>();
});
```

主要存在以下风险：

|风险|原因|
|---|---|
|数据竞争|主线程可能同时读写对象|
|生命周期问题|Actor 可能在任务执行期间被销毁|
|GC 竞争|对象引用及回收需要遵守引擎规则|
|容器竞争|UObject 内部可能使用非线程安全容器|
|系统状态不一致|Transform、碰撞、渲染、网络可能相互关联|

并不是所有 UObject 操作都绝对禁止在工作线程执行。引擎内部存在专门支持多线程的 UObject 加载、动画及其他接口。

但对于普通 Gameplay 开发，应遵循：

**除非 API 明确支持线程安全访问，否则将 Actor、Component、World 和 UI 的常规操作放在 Game Thread。**

## **2. Lambda 捕获 this 的危险**

```
AsyncTask(ENamedThreads::AnyThread, [this]()
{
    HeavyCalculation();

    Health = 100;
});
```

问题在于：

```
提交异步任务
    ↓
角色被销毁或关卡切换
    ↓
异步任务开始执行
    ↓
访问已经失效的 this
    ↓
可能崩溃
```

`[this]` 捕获的是当前对象指针，不会自动延长 UObject 的生命周期。

## **3. 正确使用 TWeakObjectPtr**

```
void AMyCharacter::StartAsyncCalculation()
{
    // 必须从主线程获取所需的数据
    check(IsInGameThread());

    TWeakObjectPtr<AMyCharacter> WeakThis(this);

    // 创建数据快照
    const FVector Position = GetActorLocation();

    AsyncTask(
        ENamedThreads::AnyBackgroundThreadNormalTask,
        [WeakThis, Position]()
        {
            // 工作线程只使用快照数据
            const float Result = Position.SizeSquared();

            AsyncTask(
                ENamedThreads::GameThread,
                [WeakThis, Result]()
                {
                    // 回到主线程后检查对象是否仍然有效
                    if (AMyCharacter* Character = WeakThis.Get())
                    {
                        Character->ApplyCalculationResult(Result);
                    }
                }
            );
        }
    );
}
```

这个设计解决了两个问题：

第一，后台任务不需要直接访问角色对象；第二，角色销毁后，回到主线程的任务不会再使用失效对象。

但是 `TWeakObjectPtr` 本身并不会让 UObject 的成员和方法变成线程安全的。

## **4. TSharedPtr 的线程安全**

```
TSharedPtr<FMyData, ESPMode::ThreadSafe> Data =
    MakeShared<FMyData, ESPMode::ThreadSafe>();
```

`ESPMode::ThreadSafe` 主要保证共享指针控制块的引用计数操作具备线程安全性。

它并不保证：

```
Data->Health -= 10;
```

这类对象成员操作是线程安全的，也不意味着可以无同步地并发修改同一个 `TSharedPtr` 变量。

另外，`TSharedPtr` 一般用于普通 C++ 对象，不应用来管理 UObject 的生命周期。

# **十、UE 引擎内部多线程应用**

## **1. Tick 多线程调度**

UE 中的 Tick 不是简单地将所有 Actor 依次调用 Tick。

引擎通过 TickTaskManager 对 Tick 进行分组、依赖管理和任务调度。

常见 Tick Group：

|Tick Group|中文解释|
|---|---|
|`TG_PrePhysics`|物理模拟前|
|`TG_DuringPhysics`|物理模拟期间|
|`TG_PostPhysics`|物理模拟后|
|`TG_PostUpdateWork`|后续更新工作|

<img width="740" height="481" alt="image" src="https://github.com/user-attachments/assets/a2c6cb48-ffa7-4fe3-9f2b-98c30da2f462" />

### **Tick 依赖**

```
PrimaryActorTick.AddPrerequisite(
    OtherActor,
    OtherActor->PrimaryActorTick
);
```

表示当前 Actor 的 Tick 依赖 OtherActor 的 Tick。

### **并行 Tick**

`FTickFunction` 提供：

```
bRunOnAnyThread = true;
```

用于允许适合的 TickFunction 在非游戏主线程执行。

但不能简单给所有 Actor 的 Tick 打开这个选项，因为其中大量逻辑依赖主线程 API。

## **2. 动画多线程**

大型动作游戏中，骨骼动画是 CPU 性能的重要消耗来源。

UE 支持 Parallel Animation Update（并行动画更新）和 Parallel Animation Evaluation（并行动画求值）。

<img width="738" height="577" alt="image" src="https://github.com/user-attachments/assets/4be6551e-008b-4545-985d-4c7ce6c939a5" />

重点源码类型和方法：

```
USkeletalMeshComponent
UAnimInstance
FAnimInstanceProxy

FParallelAnimationEvaluationTask
FParallelAnimationCompletionTask

NativeThreadSafeUpdateAnimation()
```

`FAnimInstanceProxy` 是理解 UE 动画多线程设计的核心之一。

游戏对象提供动画需要的数据，工作线程在受控的数据访问规则下进行动画计算，然后由主线程完成结果处理。并不是所有动画更新都可以并行，例如某些 Root Motion 需求可能要求立即更新。

Epic Developer Community+1

## **3. 物理多线程**

UE5 Chaos 物理系统可以通过物理任务、异步物理模拟等方式利用多核 CPU。

典型流程：

```
Game Thread
    ↓
提交物理输入、位置、作用力等

Chaos Physics
    ├── Broad Phase（粗检测）
    ├── Narrow Phase（精细检测）
    ├── Contact Generation（接触生成）
    ├── Constraint Solver（约束求解）
    └── Integration（积分更新）
    ↓

物理结果同步至游戏逻辑
```

异步物理模拟可能使用独立时间步长，与 Game Thread 不完全同步。

所以在异步物理回调中不能随意读写普通游戏对象，需要使用物理系统提供的线程安全接口和数据同步机制。

## **4. 异步资源加载**

UE5 的资源加载涉及 Async Loading、IoDispatcher、Package Loader、AssetManager 等系统。

常见接口：

```
TSoftObjectPtr<UStaticMesh> MeshAsset;

FStreamableManager& Streamable =
    UAssetManager::GetStreamableManager();

TSharedPtr<FStreamableHandle> Handle =
    Streamable.RequestAsyncLoad(
        MeshAsset.ToSoftObjectPath(),
        FStreamableDelegate::CreateLambda([]()
        {
            // 加载完成后的处理逻辑
        })
    );
```

典型过程：

```
Game Thread 发起资源加载请求
    ↓
IoDispatcher / IO 系统读取文件
    ↓
异步 Package 加载
    ↓
资源反序列化、对象构建等
    ↓
必要的主线程初始化和渲染资源创建
    ↓
加载完成回调
```

需要注意：

**异步加载并不意味着所有资源加载过程都在子线程完成，也不意味着异步加载一定不会引起主线程卡顿。**

某些 UObject 初始化、PostLoad、渲染资源创建以及 GPU 上传仍可能产生明显的性能开销。

# **十一、大型动作游戏如何设计多线程战斗系统？**

以鸣潮类动作游戏的通用架构为例（并非鸣潮实际内部源码）。

## **1. 哪些战斗模块适合多线程？**

|模块|是否适合|原因|
|---|---|---|
|批量距离计算|适合|数据之间独立|
|目标筛选与排序|适合|可以使用数据快照|
|AI 效用评分|适合|大量纯数学计算|
|自定义空间查询预处理|适合|可设计独立数据结构|
|大批量伤害预计算|视情况|必须保证状态依赖正确|
|动画姿态求值|适合|UE 已有并行动画体系|
|技能资源预加载|适合异步|减少加载阻塞|
|GAS 技能激活|通常不适合自行并行|涉及 ASC 和游戏状态|
|GameplayEffect 应用|通常放主线程|属性、标签、委托等相互关联|
|Actor 生成和销毁|通常放主线程|涉及 UObject、World|
|实际扣血、死亡判定|通常放主线程|需要维护战斗状态一致性|

## **2. 推荐的三阶段设计**

<img width="738" height="640" alt="image" src="https://github.com/user-attachments/assets/4118deec-5d4b-4f15-abad-125c6e76dcf8" />

这种架构可以概括为：

**主线程收集数据，工作线程进行纯计算，主线程校验并提交结果。**

## **3. C++ 实战：异步目标筛选**

先定义独立于 UObject 的数据：

```
struct FTargetSnapshot
{
    int32 TargetID;
    FVector Position;
    float Health;
    bool bIsEnemy;
};

struct FTargetResult
{
    int32 TargetID;
    float DistanceSquared;
};
```

异步计算：

```
void UMyCombatComponent::StartTargetSearch(
    TArray<FTargetSnapshot> Targets,
    FVector PlayerPosition,
    float SearchRadius)
{
    check(IsInGameThread());

    // 用于判断结果是否属于当前请求
    const uint64 RequestID = ++CurrentRequestID;

    TWeakObjectPtr<UMyCombatComponent> WeakThis(this);

    AsyncTask(
        ENamedThreads::AnyBackgroundThreadNormalTask,
        [
            WeakThis,
            Targets = MoveTemp(Targets),
            PlayerPosition,
            SearchRadius,
            RequestID
        ]()
        {
            TArray<FTargetResult> Results;

            const float RadiusSquared =
                FMath::Square(SearchRadius);

            for (const FTargetSnapshot& Target : Targets)
            {
                // 纯数据筛选，不访问 Actor
                if (!Target.bIsEnemy || Target.Health <= 0)
                {
                    continue;
                }

                const float DistanceSquared =
                    FVector::DistSquared(
                        PlayerPosition,
                        Target.Position
                    );

                if (DistanceSquared <= RadiusSquared)
                {
                    Results.Add({
                        Target.TargetID,
                        DistanceSquared
                    });
                }
            }

            // 按照距离从近到远排序
            Results.Sort(
                [](const FTargetResult& A,
                   const FTargetResult& B)
                {
                    return A.DistanceSquared <
                           B.DistanceSquared;
                }
            );

            // 返回主线程
            AsyncTask(
                ENamedThreads::GameThread,
                [
                    WeakThis,
                    Results = MoveTemp(Results),
                    RequestID
                ]()
                {
                    if (UMyCombatComponent* Component =
                        WeakThis.Get())
                    {
                        // 丢弃已经过期的计算结果
                        if (Component->CurrentRequestID !=
                            RequestID)
                        {
                            return;
                        }

                        // 内部还需校验目标是否存活等
                        Component->ApplyTargetResults(Results);
                    }
                }
            );
        }
    );
}
```

其中 `CurrentRequestID` 是该组件由主线程管理的 `uint64` 成员变量。

### **为什么需要 RequestID？**

假设连续发起两次锁敌请求：

```
请求 A：第 100 帧发起
请求 B：第 101 帧发起

请求 B 先完成
请求 A 后完成
```

如果没有版本校验，后完成的 A 可能覆盖更新的 B，导致角色突然锁定到过时的敌人。

因此商业项目中的异步任务除了考虑线程安全，还要考虑：

**结果时效性、任务取消、对象生命周期、场景切换、请求顺序和数据版本。**

对于需要同帧完成的攻击判定，不能直接用无时限保证的后台计算替代正常判定流程。

## **4. Double Buffer（双缓冲）**

如果每帧都需要向工作线程传递大量数据，可以考虑双缓冲设计。

### **双缓冲读写演示**

<img width="738" height="510" alt="image" src="https://github.com/user-attachments/assets/6f802a85-460a-4aea-a666-6e9458fe57db" />

<img width="737" height="513" alt="image" src="https://github.com/user-attachments/assets/80209e8d-de03-4325-83fc-94762974c5c0" />

双缓冲的优点是减少锁竞争，避免工作线程读取到更新一半的数据。

缺点是增加内存占用，并且可能使工作线程使用上一帧的数据。如果工作线程无法及时完成，还需要等待、丢帧策略或者采用更多缓冲区。

# **十二、多线程一定能提高性能吗？**

不一定。

## **1. Amdahl's Law（阿姆达尔定律）**

假设程序中有一部分代码必须串行执行，那么无论 CPU 有多少核心，理论加速比都存在上限。

公式：

$$
S(N)=\frac{1}{(1-P)+\frac{P}{N}}
$$

其中：

- \(P\)：可以并行执行的代码比例。
- \(N\)：并行执行单元数量。
- \(S(N)\)：理想情况下的加速比。

<img width="737" height="639" alt="image" src="https://github.com/user-attachments/assets/41ae8926-764b-4ae1-b165-5571038ce0c1" />

## **2. 任务粒度（Task Granularity）**

假设一个计算任务本身只需要很少的时间，但是任务创建、入队、调度和同步的成本超过了计算本身，那么多线程反而会降低性能。

错误设计：

```
for (int32 i = 0; i < 10000; ++i)
{
    AsyncTask(ENamedThreads::AnyThread, [i]()
    {
        // 任务计算量太小
        int32 Result = i * 2;
    });
}
```

更好的设计是批量处理，使用适当的任务分块或者 `ParallelFor`。

## **3. 多线程优化前后对比**

以下是假设的战斗系统优化案例，不是实际项目测量数据。

<img width="738" height="324" alt="image" src="https://github.com/user-attachments/assets/6f461f58-b5fa-4581-ab2c-7a7b94dbcdd2" />

即使主线程从 22ms 降到 13ms，也不代表游戏一定能够稳定运行在 60 FPS。

还要检查工作线程的关键依赖路径、Render Thread、RHI Thread 和 GPU 耗时。

如果 Game Thread 最后仍要等待一个执行 20ms 的 Worker Task，帧时间就仍然可能超过 20ms。

# **十三、如何使用 Unreal Insights 分析多线程？**

## **1. 常用性能命令**

|命令|作用|
|---|---|
|`stat unit`|查看 Game、Draw、GPU 等耗时|
|`stat unitgraph`|查看帧耗时曲线|
|`stat game`|查看游戏逻辑耗时|
|`stat taskgraph`|查看相关任务图统计，视构建配置而定|
|`stat anim`|查看动画性能|
|`stat streaming`|查看资源流送情况|
|`stat gpu`|查看 GPU 各模块耗时|

## **2. Unreal Insights**

Unreal Insights 的线程时间轴，可以观察主线程、渲染线程和工作线程的执行及等待情况。

可以重点查看：

|指标|含义|
|---|---|
|Game Thread|主线程耗时|
|Render Thread|CPU 侧渲染耗时|
|Worker Thread|工作线程利用率|
|Task Dependency|任务依赖关系|
|Task Critical Path|任务关键路径|
|Wait|线程等待时间|
|Context Switch|上下文切换|
|CPU Utilization|CPU 利用率|

可以使用启动参数：

```
-trace=default,cpu,task,ContextSwitch
```

具体 Trace Channel 支持情况取决于平台及构建设置。

## **3. 自定义性能统计**

```
#include "ProfilingDebugging/CpuProfilingTrace.h"

void CalculateTargetScores()
{
    TRACE_CPUPROFILER_EVENT_SCOPE(
        CalculateTargetScores
    );

    // 需要分析的计算逻辑
}
```

之后可以在 Unreal Insights 中查找对应的耗时事件。

## **4. 常见多线程性能瓶颈**

|表现|可能原因|优化方法|
|---|---|---|
|主线程大量 Wait|同步依赖过多|提前启动任务、调整依赖|
|Worker 大量空闲|并行度不足|拆分独立任务|
|Worker 全部繁忙|任务过多或计算过重|合理分块、减少工作量|
|大量极短任务|任务粒度过小|合并任务|
|锁等待严重|共享数据竞争|缩小锁范围、数据隔离|
|CPU 使用率高但帧率低|缓存竞争、线程切换|减少共享写入及线程数量|
|异步加载仍然卡顿|主线程初始化等开销|分帧处理、提前预加载|
|主线程等待动画|动画任务完成过晚|动画 LOD、减少求值开销|

# **十四、UE 多线程高频面试题及答案**

## **1. UE 有哪些主要线程？**

Game Thread、Render Thread、RHI Thread、Worker Thread、Async Loading Thread、音频相关线程、IO 线程等。

其中 Game Thread 负责游戏逻辑，Render Thread 负责渲染准备，RHI Thread 负责底层图形指令相关处理，Worker Thread 负责并行任务。

## **2. AsyncTask、Async、FRunnable 有什么区别？**

`AsyncTask` 适合轻量任务及线程切换；`Async` 支持 Future 返回值及不同的执行策略；`FRunnable` 配合 `FRunnableThread` 用于管理专用线程及其生命周期。

## **3. TaskGraph 和 UE::Tasks 有什么区别？**

TaskGraph 是传统任务图接口，UE::Tasks 是 UE5 更现代的任务接口，原生支持任务返回值、前置依赖、嵌套任务和 Pipe 等功能。

现代 UE5 中两者共享底层任务调度基础设施。

## **4. ParallelFor 是异步的吗？**

对于调用者而言不是。它内部并行执行，但调用者需要等全部循环工作完成才能继续。

## **5. UE 的 TArray 是线程安全的吗？**

默认不是。

多个线程同时调用 `Add`、`Remove` 等操作可能造成数据竞争和内存错误。

对于提前分配好空间的数组，如果每个线程独立访问不同元素，并且不修改数组结构，则可以安全地进行适当的并行处理。

## **6. UE 子线程能直接调用 SpawnActor 吗？**

普通 Gameplay 开发中不应该这样做。

应在工作线程准备生成所需的数据，然后使用：

```
AsyncTask(ENamedThreads::GameThread, []()
{
    // 在主线程生成 Actor
});
```

## **7. 子线程如何更新 UI？**

通过 `AsyncTask(ENamedThreads::GameThread, ...)` 将结果提交到主线程，再修改 UMG 或相关 UI 状态。

## **8. TWeakObjectPtr 能保证线程安全吗？**

不能。

它主要用于弱引用和对象有效性管理，不保证 UObject 成员访问的线程安全，也不会阻止对象被销毁。

## **9. ESPMode::ThreadSafe 能保证对象线程安全吗？**

不能。

它主要保证共享指针引用计数的线程安全，不保证被管理对象内部数据的线程安全。

## **10. FCriticalSection 与 FRWLock 的区别？**

FCriticalSection 通常同一时间只允许一个线程进入临界区。

FRWLock 允许多个线程并发读取，但修改数据必须独占，适合读多写少的场景。

## **11. Atomic 与 Mutex 有什么区别？**

Atomic 适用于单变量的原子操作或者专门设计的并发算法。

Mutex 可以保护多个变量和任意复杂的临界区逻辑。

Atomic 不一定比 Mutex 快，尤其是在多个 CPU 核心频繁修改同一原子变量时。

## **12. 如何避免死锁？**

统一加锁顺序、减少嵌套锁、缩短锁持有时间、避免持锁等待异步任务，并且避免线程之间互相等待对方完成回调。

## **13. FRunnable 的 Stop 为什么不能直接销毁线程？**

因为 `Stop()` 通常只是发出停止请求，线程可能还在执行 `Run()`。

正确流程是：

```
Runnable->Stop();

Thread->WaitForCompletion();

delete Thread;
delete Runnable;
```

如果线程阻塞在事件等待中，还需要在停止时唤醒它。

## **14. 为什么多线程任务不能直接捕获 this？**

可以捕获，但必须有可靠的生命周期保证。

如果任务尚未执行，对象就被销毁，捕获的 `this` 会成为悬空指针。

UObject 的异步任务通常采用弱引用、数据快照，并在回到主线程后重新检查有效性。

## **15. 如何优化大型游戏中的多线程任务？**

通过 Unreal Insights 找到真正的瓶颈，将计算与状态修改分离，合理拆分任务，减少同步等待和共享数据竞争，使用线程池及任务调度系统，而不是盲目增加线程数量。

## **16. 多线程如何保证战斗逻辑一致性？**

主线程或权威游戏逻辑维护最终战斗状态，工作线程只对快照进行计算。

返回结果时检查目标状态、请求版本、技能生命周期等，再按照确定的顺序提交结果。

多人游戏中还需要遵守服务器权威和网络预测规则。

## **17. 为什么异步加载仍然会导致掉帧？**

因为异步读取文件只是资源加载的一部分。

对象初始化、资源反序列化、某些 PostLoad 操作、渲染资源创建和 GPU 数据上传都可能产生额外开销。

## **18. Game Thread 和 Render Thread 如何保证数据安全？**

通过渲染代理、数据复制、渲染命令队列、Fence（栅栏）和资源生命周期管理实现跨线程的数据隔离及同步。

## **19. 无锁队列一定比有锁队列快吗？**

不一定。

无锁队列仍然需要原子操作、内存顺序控制及缓存一致性通信。在低竞争场景下，普通锁可能更简单且性能足够好。

Lock-Free（无锁）也不等于 Wait-Free（无等待），两者的进度保证不同。

## **20. UE 多线程优化最核心的思想是什么？**

不是尽可能多地创建线程，而是减少关键路径中的串行工作和等待，把能够独立执行的任务分配给合适的线程，并尽量避免多个线程同时修改同一份数据。

# **十五、UE 多线程学习重点总结**

针对中高级 UE 动作游戏客户端岗位，建议按照以下优先级掌握：

|知识点|重要程度|
|---|---|
|Game Thread、Render Thread、RHI Thread|★★★★★|
|AsyncTask、Async|★★★★★|
|UE::Tasks、TaskGraph|★★★★★|
|FCriticalSection、FScopeLock|★★★★★|
|UObject 线程安全及生命周期|★★★★★|
|数据竞争、死锁|★★★★★|
|ParallelFor|★★★★★|
|TAtomic、CAS|★★★★★|
|Unreal Insights|★★★★★|
|FRunnable、FRunnableThread|★★★★☆|
|FEvent、线程唤醒|★★★★☆|
|TQueue、生产者消费者模型|★★★★☆|
|线程池底层实现|★★★★☆|
|动画并行更新与求值|★★★★☆|
|Work Stealing 工作窃取|★★★★☆|
|双缓冲与数据快照|★★★★☆|
|内存屏障、内存顺序|★★★★☆|
|False Sharing 伪共享|★★★★☆|

本文源码调用关系进行了教学性简化，C++ 示例未在特定 UE 小版本的工程中实际编译验证，接入项目时需要结合对应版本头文件及模块依赖调整。

**最终需要形成的工程思想：能不共享的数据就不共享，能通过任务依赖解决的问题就尽量不阻塞等待，能使用现有任务系统就不额外创建线程，所有涉及游戏对象的结果提交都必须遵守对应系统的线程安全规则。**
