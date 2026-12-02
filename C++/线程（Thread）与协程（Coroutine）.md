# **线程（Thread）与协程（Coroutine）详解**

线程和协程都是实现**并发执行（Concurrency）**的重要方式，但它们的调度机制、执行原理、内存开销以及适用场景存在很大区别。

结合 C++、UE5 游戏客户端开发，以及 Unity 中常见的协程机制，重点讲解以下内容：线程底层原理、协程挂起与恢复机制、上下文切换、C++20 协程、UE 多线程任务系统，以及高频面试问题。

# **一、进程、线程、协程的关系**

在理解线程和协程之前，首先要理解进程（Process）。

- **进程（Process）：** 操作系统进行资源分配和隔离的基本单位，拥有独立的虚拟地址空间。
- **线程（Thread）：** 操作系统进行 CPU 调度和执行的基本单位。
- **协程（Coroutine）：** 可以主动挂起、保留执行状态，并在之后恢复执行的程序执行单元，通常由应用程序或运行时管理。

<img width="739" height="602" alt="image" src="https://github.com/user-attachments/assets/11ae50ba-6c5d-401b-a644-adb1bada54b5" />

例如，一个 UE 游戏进程中可能存在：

|线程|主要职责|
|---|---|
|Game Thread（游戏线程）|游戏逻辑、Actor 更新|
|Render Thread（渲染线程）|渲染数据处理、渲染命令生成|
|RHI Thread（渲染接口线程）|底层图形 API 相关工作|
|Audio Thread（音频线程）|音频相关逻辑|
|Worker Thread（工作线程）|动画计算、异步任务等|

每个线程又可以通过任务调度器或者协程框架管理多个任务。

# **二、线程（Thread）详解**

## **2.1 什么是线程？**

线程是操作系统调度执行程序代码的基本单位。

一个进程中的多个线程共享进程资源，但各自拥有独立的执行上下文。

**线程私有资源：**

- Stack（线程栈）：保存函数调用信息、局部变量等。
- Program Counter，PC（程序计数器）：记录下一条需要执行的指令。
- Registers（CPU 寄存器）：保存当前计算状态。
- TLS（线程局部存储）：每个线程独立拥有的数据。
- Thread ID（线程 ID）：线程的标识。

**线程共享资源：** 堆内存、全局变量、静态变量、代码段、进程打开的文件等。

<img width="740" height="520" alt="image" src="https://github.com/user-attachments/assets/20146a07-0e36-448b-8c0e-699cbde3f615" />

这也是多线程为什么会出现数据竞争（Data Race）的原因：多个线程可能同时访问并修改同一块共享内存。

## **2.2 线程如何实现并发与并行？**

首先区分两个非常重要的概念。

- **Concurrency（并发）：** 多个任务在同一时间段内交替推进。
- **Parallelism（并行）：** 多个任务在同一时刻真正同时执行。

<img width="734" height="451" alt="image" src="https://github.com/user-attachments/assets/1427d324-4a53-466c-8a3e-b68081dda430" />

单核 CPU 通过快速切换线程实现并发，多核 CPU 则可以让多个线程真正并行执行。

因此，多线程非常适合游戏中大量可并行的计算工作，例如骨骼动画计算、寻路、物理计算和资源解压。

## **2.3 线程的生命周期**

<img width="741" height="559" alt="image" src="https://github.com/user-attachments/assets/28ad6780-73ff-4834-9728-7bfef968a3b6" />

其中最重要的是 Ready（就绪）、Running（运行）和 Blocked（阻塞）。

线程进入阻塞状态后，通常不会继续占用 CPU 执行时间，操作系统可以调度其他就绪线程运行。

## **2.4 线程上下文切换（Context Switch）**

线程切换时，操作系统需要保存当前线程的执行现场，然后恢复另一个线程的执行现场。

例如：

```
// 线程 A
int a = 10;
int b = 20;

// 假设此处发生线程切换
int c = a + b;
```

CPU 执行线程 A 时被操作系统暂停，切换到线程 B。之后再次切换回线程 A 时，需要保证线程 A 能够从原来暂停的位置继续执行。

<img width="741" height="542" alt="image" src="https://github.com/user-attachments/assets/a256a858-ee58-4564-8247-c06089a47258" />

线程切换通常涉及：

1. 保存当前 CPU 寄存器。
2. 保存程序计数器 PC。
3. 保存栈指针 SP（Stack Pointer）。
4. 更新线程调度状态。
5. 选择下一个需要运行的线程。
6. 恢复目标线程的执行上下文。
7. 从目标线程之前暂停的位置继续执行。

除此之外，还可能影响 CPU Cache（CPU 缓存）的命中率。

同一进程内的线程切换通常不需要切换整个虚拟地址空间，因此一般比不同进程之间的上下文切换开销小。

## **2.5 抢占式调度（Preemptive Scheduling）**

操作系统线程通常采用抢占式调度。

即使线程没有执行完，操作系统也可以暂停当前线程，将 CPU 分配给其他线程。

例如：

```
void ThreadA()
{
    while (true)
    {
        // 即使线程 A 没有主动让出 CPU，
        // 操作系统通常仍然可以抢占线程 A，
        // 让其他线程获得执行机会。
    }
}
```

发生线程切换的常见原因：

- 时间片耗尽。
- 更高优先级线程进入就绪状态。
- 当前线程等待锁或者 I/O。
- 当前线程主动休眠或让出 CPU。

这与普通协程的协作式调度有很大区别。

## **2.6 C++ 线程的使用**

```
#include <iostream>
#include <thread>

void Calculate()
{
    // 在工作线程执行计算
    int Result = 100 + 200;

    std::cout << Result << std::endl;
}

int main()
{
    // 创建并启动一个新的线程
    std::thread Worker(Calculate);

    // 主线程可以继续执行其他逻辑
    std::cout << "Main Thread" << std::endl;

    // 阻塞当前线程，等待工作线程执行结束
    Worker.join();

    return 0;
}
```

常见的线程相关接口：

|接口|作用|
|---|---|
|`std::thread`|创建线程|
|`join()`|等待线程执行结束|
|`detach()`|解除线程对象与执行线程的关联|
|`std::mutex`|互斥锁|
|`std::atomic`|原子操作|
|`std::condition_variable`|条件变量|
|`std::this_thread::sleep_for()`|让当前线程休眠|
|`std::this_thread::yield()`|提示调度器让出执行机会|
|`std::jthread`|C++20 支持自动 join 和协作式停止的线程|

# **三、协程（Coroutine）详解**

## **3.1 什么是协程？**

协程是一种**能够暂停执行、保存当前状态，并在未来从暂停位置继续执行**的程序结构。

普通函数与协程最大的区别在于：

普通函数调用后，正常情况下需要执行到 `return` 才会将控制权交还给调用者；而协程可以在执行过程中主动挂起（Suspend），之后再恢复（Resume）。

<img width="739" height="585" alt="image" src="https://github.com/user-attachments/assets/38c9f31d-a64d-46e6-9102-6f6073f2b26a" />

例如，游戏中有一个技能释放流程：

```
// 协程伪代码，并非 UE 原生接口
Coroutine ReleaseSkill()
{
    PlayAnimation("Attack_Start");

    // 挂起当前协程，等待前摇结束
    co_await WaitSeconds(0.3f);

    // 执行攻击判定
    PerformHitDetection();

    // 挂起当前协程，等待后摇结束
    co_await WaitSeconds(0.5f);

    EndSkill();
}
```

整个技能流程跨越多个游戏帧，但是不需要阻塞游戏线程。

在等待技能前摇结束时，游戏线程仍然可以执行角色移动、摄像机更新、输入处理等其他逻辑。

这里的 `WaitSeconds()` 必须由协程框架实现，C++20 本身没有提供该函数。

## **3.2 协程是如何运行的？**

假设只有一个游戏线程，其中存在三个协程：

- 协程 A：释放技能。
- 协程 B：加载资源。
- 协程 C：执行 Boss AI 行为。

<img width="737" height="485" alt="image" src="https://github.com/user-attachments/assets/8b7ba3d6-75aa-4b71-be0b-4086e7e98d52" />

需要注意：

**同一个线程中的多个协程，在同一时刻只能有一个正在执行。**

因此，单线程协程实现的是并发，而不是多核并行。

如果希望多个协程真正并行执行，仍然需要多个线程作为底层执行载体。

## **3.3 协程的生命周期**

<img width="737" height="504" alt="image" src="https://github.com/user-attachments/assets/38ccf27d-25b0-45a0-8882-ac1e15669f1a" />

协程挂起期间不执行代码，但必须保存后续执行所需的状态。

协程完成后，这些状态需要根据其生命周期管理机制进行释放。

## **3.4 协程的两种实现方式**

协程按照是否拥有独立调用栈，可以分为两种。

|对比|Stackful（有栈协程）|Stackless（无栈协程）|
|---|---|---|
|独立调用栈|有|没有独立的完整调用栈|
|状态保存|独立栈、寄存器等|协程帧、状态变量|
|切换原理|切换栈和执行上下文|恢复状态机执行|
|内存开销|通常较大|通常较小|
|挂起位置|可支持深层嵌套函数挂起|需要通过协程挂起机制传递|
|常见实现|Boost.Context、Boost.Coroutine2、Fiber|C++20 Coroutine、Unity IEnumerator|

### **1. Stackful Coroutine（有栈协程）**

每个协程拥有独立的调用栈。

挂起时，可以保存：

- Stack Pointer（栈指针）。
- 必要的 CPU 寄存器。
- 恢复执行所需的指令位置。
- 独立调用栈中的函数调用信息。

恢复时，重新切换到该协程的栈与执行上下文。

它与线程的上下文切换比较相似，但典型的有栈协程切换可以在用户态完成，不需要每次都经过操作系统线程调度器。

### **2. Stackless Coroutine（无栈协程）**

无栈协程没有独立的完整线程式调用栈，而是通过**状态机（State Machine）和协程帧（Coroutine Frame）**保存执行状态。

C++20 协程属于这种类型。

例如：

```
// 协程伪代码
Coroutine Test()
{
    int Value = 10;

    co_await WaitA();

    Value += 20;

    co_await WaitB();

    Print(Value);
}
```

编译器可以将它转换为概念上类似下面的状态机：

```
// 用于说明底层原理，并非编译器实际生成的代码

struct CoroutineFrame
{
    int State = 0;  // 当前执行到了哪个阶段
    int Value = 0;  // 跨挂起点保存的局部变量

    void Resume()
    {
        switch (State)
        {
        case 0:
            Value = 10;

            State = 1;
            return;  // 第一次挂起

        case 1:
            Value += 20;

            State = 2;
            return;  // 第二次挂起

        case 2:
            Print(Value);

            State = 3;
            return;  // 执行完成
        }
    }
};
```

每次调用 `Resume()`，都可以根据 `State` 恢复执行。

因此，无栈协程不需要像线程那样，每次挂起都保存整个线程执行上下文。

# **四、协程底层原理：C++20 Coroutine**

## **4.1 C++20 的三个关键字**

|关键字|作用|
|---|---|
|`co_await`|等待某个对象，根据条件决定是否挂起|
|`co_yield`|向外部产生一个值，并通过等待机制实现挂起等行为|
|`co_return`|结束协程，并将结果交给 Promise 对象|

一个函数体中包含这些协程关键字之一，就可以成为 C++ 协程函数（需要满足相应的返回类型等要求）。

C++20 提供的是协程语言机制和基础库设施，并没有直接提供完整的异步任务调度器。

## **4.2 协程的核心组成**

<img width="738" height="582" alt="image" src="https://github.com/user-attachments/assets/965c78fb-1617-46b0-bb30-9f400e9ba2dd" />

|核心组件|中文解释|
|---|---|
|Coroutine Frame|协程帧，保存协程执行状态|
|Promise Type|承诺类型，控制协程与外部的交互|
|Coroutine Handle|协程句柄，用于恢复和销毁协程|
|Awaitable|可等待对象，能够用于 `co_await`|
|Awaiter|等待器，决定是否挂起以及如何恢复|
|Scheduler|调度器，负责安排协程何时及在哪个线程恢复|

其中 Scheduler 并不是 C++20 协程强制提供的组件，而是实际协程框架通常需要实现的功能。

## **4.3** `co_await` **的执行原理**

`co_await` 最核心的三个接口：

```
struct MyAwaiter
{
    bool await_ready();

    void await_suspend(std::coroutine_handle<> Handle);

    void await_resume();
};
```

|接口|作用|
|---|---|
|`await_ready()`|判断等待条件是否已经满足|
|`await_suspend()`|决定如何处理挂起的协程|
|`await_resume()`|恢复执行时获取等待结果|

<img width="738" height="685" alt="image" src="https://github.com/user-attachments/assets/70a67a2f-08f9-4670-8385-1cfdfef833ae" />

执行过程如下：

1. 如果 `await_ready()` 返回 `true`，说明结果已经就绪，不需要挂起。
2. 如果返回 `false`，协程进入挂起流程，并调用 `await_suspend()`。
3. `await_suspend()` 可以将协程句柄交给定时器、I/O 系统或任务调度器。
4. 当等待条件满足时，由相应机制恢复协程。
5. 调用 `await_resume()` 获取结果，然后继续执行后续代码。

实际上，`await_suspend()` 还可以返回 `bool` 或其他协程句柄，用于取消本次挂起或者转移执行控制权。

cppreference.com+1

## **4.4 一个完整的 C++20 协程示例**

下面通过手动调用 `Resume()`，理解协程的暂停和恢复过程。

```
#include <coroutine>
#include <iostream>
#include <exception>
#include <utility>

struct Task
{
    struct promise_type;

    using HandleType =
        std::coroutine_handle<promise_type>;

    // 保存协程句柄
    HandleType Handle;

    explicit Task(HandleType InHandle)
        : Handle(InHandle)
    {
    }

    // 禁止拷贝，避免重复销毁协程
    Task(const Task&) = delete;
    Task& operator=(const Task&) = delete;

    // 转移协程句柄的所有权
    Task(Task&& Other) noexcept
        : Handle(std::exchange(Other.Handle, {}))
    {
    }

    struct promise_type
    {
        // 创建返回给调用者的 Task 对象
        Task get_return_object()
        {
            return Task{
                HandleType::from_promise(*this)
            };
        }

        // 创建后立即挂起，等待手动启动
        std::suspend_always initial_suspend() noexcept
        {
            return {};
        }

        // 执行结束后保留协程帧，等待外部销毁
        std::suspend_always final_suspend() noexcept
        {
            return {};
        }

        // 处理 co_return
        void return_void()
        {
        }

        // 处理未捕获异常
        void unhandled_exception()
        {
            std::terminate();
        }
    };

    void Resume()
    {
        // 防止恢复已经结束的协程
        if (Handle && !Handle.done())
        {
            Handle.resume();
        }
    }

    ~Task()
    {
        // 释放协程帧
        if (Handle)
        {
            Handle.destroy();
        }
    }
};

Task TestCoroutine()
{
    int Value = 10;

    std::cout << "Step 1: " << Value << '\n';

    // 主动挂起协程
    co_await std::suspend_always{};

    Value += 20;

    std::cout << "Step 2: " << Value << '\n';

    // 再次挂起协程
    co_await std::suspend_always{};

    Value += 30;

    std::cout << "Step 3: " << Value << '\n';

    co_return;
}

int main()
{
    Task MyTask = TestCoroutine();

    MyTask.Resume();

    std::cout << "Main A\n";

    MyTask.Resume();

    std::cout << "Main B\n";

    MyTask.Resume();
}
```

输出结果：

```
Step 1: 10
Main A
Step 2: 30
Main B
Step 3: 60
```

下面可以交互式地观察每次恢复时协程状态的变化。

<img width="739" height="521" alt="image" src="https://github.com/user-attachments/assets/194f1333-d55b-480f-b243-6a7c9518876b" />

这个示例中最重要的几个细节：

- 整个程序没有创建任何额外线程。
- `Value` 在协程挂起后仍然保留。
- `Resume()` 可以让协程从之前挂起的位置继续执行。
- 协程结束后，由 `Task` 的析构函数释放协程帧。
- 协程帧通常需要动态分配内存，但满足一定条件时，编译器可以消除这次分配。

这个示例只用于说明协程机制，没有实现异步调度器、自动恢复、线程安全或任务取消等生产环境功能。

# **五、线程和协程的核心区别**

## **5.1 抢占式调度与协作式调度**

这是线程与协程最核心的区别之一。

<img width="743" height="452" alt="image" src="https://github.com/user-attachments/assets/191b6fc2-216b-44f8-be49-3b03956d0cf3" />

假设有两个任务：

```
void TaskA()
{
    while (true)
    {
        // 大量计算，没有主动挂起
    }
}

void TaskB()
{
    // 其他任务
}
```

如果使用线程，操作系统通常可以抢占线程 A，让线程 B 获得执行机会。

如果使用同一个线程中的协作式协程，协程 A 一直不主动挂起，那么协程 B 就可能一直得不到执行机会。

这也是为什么 Unity 中即使使用了协程，如果在协程中执行大量计算，依然会导致游戏卡顿。

## **5.2 阻塞线程与挂起协程的区别**

假设需要等待一个网络请求返回。

### **使用阻塞式线程**

```
void LoadData()
{
    // 阻塞当前线程，直到请求完成
    Data Result = BlockingHttpRequest();

    ProcessData(Result);
}
```

### **使用异步协程**

```
// 伪代码
Task LoadData()
{
    // 挂起协程，不阻塞底层线程
    Data Result = co_await AsyncHttpRequest();

    ProcessData(Result);
}
```

<img width="740" height="518" alt="image" src="https://github.com/user-attachments/assets/c39dc77f-f90c-4542-b1c0-669ed8cb6bb5" />

这里需要特别注意：

**阻塞的线程通常也不消耗 CPU 执行时间，但是它无法继续处理其他工作。**

协程挂起则可以释放底层线程的执行机会，让同一个线程继续执行其他任务。

这就是协程非常适合高并发 I/O 密集型任务的原因。

不过，如果协程内部调用的仍然是阻塞式 I/O，那么底层线程依然会被阻塞。

## **5.3 内存开销区别**

线程通常需要独立的线程栈、操作系统线程管理结构以及线程局部存储。

无栈协程通常只需要保存跨挂起点存活的数据、执行状态和框架管理信息。

|内存资源|线程|无栈协程|
|---|---|---|
|独立完整调用栈|需要|不需要|
|操作系统线程管理结构|需要|不单独需要|
|CPU 寄存器上下文|需要|通常不需要完整保存|
|执行状态|需要|需要|
|局部变量|保存在线程栈等位置|跨挂起点的数据保存在协程帧|
|内存开销|通常较大|通常较小|

线程的栈空间通常是数百 KB 到数 MB 的预留空间，但不一定全部占用实际物理内存。

小型无栈协程的协程帧可能只有几十到几百字节，也可能因为局部变量、等待器、框架设计等原因变得很大。

因此，一个线程可以承载大量轻量级协程。

## **5.4 线程与协程完整对比**

|对比项|Thread（线程）|Coroutine（协程）|
|---|---|---|
|本质|CPU 调度执行单元|可挂起恢复的执行结构|
|调度者|操作系统|应用程序或运行时|
|常见调度方式|抢占式|协作式|
|切换位置|可以在非主动让出点切换|通常在显式挂起点|
|切换开销|通常较高|通常较低|
|内存开销|通常较大|通常较小|
|是否能够独立执行|可以作为系统调度单位|必须依赖线程执行|
|是否支持多核并行|支持|需要多个底层线程|
|等待时|可能阻塞线程|可以挂起协程|
|数据竞争|容易发生|多线程运行时也可能发生|
|CPU 密集型任务|非常适合|单线程协程无法提高计算吞吐量|
|I/O 密集型任务|可以处理|非常适合|
|跨帧游戏逻辑|通常不直接使用|非常适合|

# **六、协程与多线程如何配合？**

协程与线程并不是互相替代的关系。

实际的大型软件通常采用：

**Thread Pool（线程池）+ Coroutine Scheduler（协程调度器）+ Asynchronous I/O（异步 I/O）**

<img width="739" height="612" alt="image" src="https://github.com/user-attachments/assets/f2c6dc08-998c-4aee-b14f-1ebffa53f60a" />

例如，使用 8 个工作线程管理大量协程：

当一个协程需要等待资源加载时，将该协程挂起。工作线程继续执行其他协程。资源加载完成后，协程重新进入调度队列，可以由原线程或其他工作线程恢复。

这种模型通常称为 M:N 调度模型，即 M 个用户态执行单元映射到 N 个操作系统线程。

但并不是所有协程框架都支持跨线程恢复。

例如，Unity 的普通协程主要在主线程中调度，不能自动使用多个 CPU 核心。

# **七、Unity 协程的实现原理**

## **7.1 Unity Coroutine 示例**

```
IEnumerator ReleaseSkill()
{
    // 播放攻击前摇
    PlayAttackAnimation();

    // 挂起协程，等待 0.3 秒
    yield return new WaitForSeconds(0.3f);

    // 执行攻击检测
    PerformHitDetection();

    // 等待攻击后摇
    yield return new WaitForSeconds(0.5f);

    // 技能结束
    EndSkill();
}

void Start()
{
    StartCoroutine(ReleaseSkill());
}
```

Unity 的协程主要基于 C# 的 `IEnumerator` 迭代器机制以及 Unity 引擎自身的调度系统。

C# 编译器将包含 `yield return` 的函数转换为状态机对象，Unity 根据等待条件决定何时调用迭代器的 `MoveNext()`。

## **7.2 Unity 常用协程挂起方式**

|使用方式|作用|
|---|---|
|`yield return null`|等待下一帧恢复|
|`WaitForSeconds`|等待指定的游戏时间|
|`WaitForSecondsRealtime`|等待指定的非缩放时间|
|`WaitUntil`|等待条件成立|
|`WaitWhile`|等待条件不再成立|
|`WaitForEndOfFrame`|等待帧末相关阶段|
|`WaitForFixedUpdate`|等待固定更新相关阶段|
|`AsyncOperation`|等待异步操作完成|

## **7.3 Unity 协程为什么仍然会卡顿？**

```
IEnumerator Test()
{
    // 大量计算发生在主线程
    for (int i = 0; i < 100000000; i++)
    {
        Calculate();
    }

    yield return null;
}
```

虽然它是一个协程，但在执行到 `yield return null` 之前，所有计算仍然发生在主线程中。

如果计算耗时过长，就会导致当前帧超出帧时间预算。

可以通过分帧执行缓解：

```
IEnumerator Test()
{
    for (int i = 0; i < 100000000; i++)
    {
        Calculate();

        // 每处理一定数量后，主动挂起协程
        if ((i + 1) % 1000 == 0)
        {
            yield return null;
        }
    }
}
```

这种方式没有减少总计算量，而是将计算分散到多帧，降低单帧压力。

如果计算任务本身可以并行化，通常应该考虑 Unity Job System 或工作线程。

# **八、UE5 中的线程与协程相关机制**

UE5 中常用的线程、异步任务和跨帧逻辑机制如下。

|UE 机制|中文解释|主要用途|
|---|---|---|
|`FRunnable`|可运行任务接口|自定义线程执行逻辑|
|`FRunnableThread`|线程封装|创建独立线程|
|`FQueuedThreadPool`|线程池|复用工作线程|
|`Async`|异步执行接口|后台任务|
|`AsyncTask`|异步任务接口|向指定线程等提交任务|
|`TaskGraph`|任务图系统|并行任务与依赖管理|
|`UE::Tasks`|UE 任务系统|任务调度与依赖关系|
|`ParallelFor`|并行循环|批量并行计算|
|`FTimerManager`|定时器管理器|延时和周期性逻辑|
|`Latent Action`|潜伏动作|蓝图跨帧流程|
|`GameplayTask`|游戏玩法任务|玩法异步流程管理|
|`AbilityTask`|技能任务|GAS 技能异步流程管理|
|C++20 Coroutine|C++ 协程|自定义协程框架|

注意，**UE Tasks、Timer、Latent Action 和 AbilityTask 并不等于 C++20 协程**，只是它们都能在各自的使用场景中实现异步执行或者跨帧流程。

## **8.1 FRunnable：独立线程**

适用于需要长期运行、拥有独立生命周期的线程。

```
class FMyWorker : public FRunnable
{
public:

    // 线程初始化
    virtual bool Init() override
    {
        return true;
    }

    // 线程主要执行逻辑
    virtual uint32 Run() override
    {
        while (!bStopRequested.Load())
        {
            // 执行后台工作
            DoWork();

            // 避免空转占用 CPU
            FPlatformProcess::Sleep(0.01f);
        }

        return 0;
    }

    // 请求停止线程
    virtual void Stop() override
    {
        bStopRequested.Store(true);
    }

    // Run 结束后的清理逻辑
    virtual void Exit() override
    {
    }

private:

    // 原子变量，避免跨线程访问的数据竞争
    TAtomic<bool> bStopRequested{false};

    void DoWork();
};
```

创建线程：

```
FMyWorker* Worker = new FMyWorker();

FRunnableThread* Thread =
    FRunnableThread::Create(
        Worker,
        TEXT("MyWorkerThread")
    );
```

正常关闭：

```
Worker->Stop();

// 等待工作线程退出
Thread->WaitForCompletion();

delete Thread;
delete Worker;
```

在实际项目中，长期等待任务的线程一般更适合使用 `FEvent` 等同步机制唤醒，而不是持续使用 Sleep 轮询。上述示例也省略了线程创建失败等异常路径。

## **8.2 UE::Tasks：任务调度系统**

大型游戏不应该为了每个小任务都创建一个独立线程。

更常见的是将任务提交给 UE 的任务调度器，由工作线程池负责执行。

```
#include "Tasks/Task.h"

void StartTask()
{
    using namespace UE::Tasks;

    FTask Task = Launch(
        UE_SOURCE_LOCATION,
        []()
        {
            // 在任务调度系统中执行计算
            DoHeavyCalculation();
        }
    );
}
```

UE Tasks 支持任务依赖、任务链、嵌套任务和任务事件，并与 TaskGraph 使用共同的底层调度体系。

例如：

<img width="742" height="449" alt="image" src="https://github.com/user-attachments/assets/23ec7e6b-ff28-4d32-9f6c-92f5fc562339" />

## **8.3 AsyncTask：工作线程与游戏线程切换**

UE 中一个非常重要的问题是：

**后台线程不能随意访问和修改 Actor、Component、UObject、UMG 等游戏对象。**

常见处理方式是将纯数据计算放在后台线程，计算完成后将结果提交给 Game Thread。

```
// 假设当前在游戏线程
TWeakObjectPtr<AActor> WeakActor = TargetActor;

// 将数据快照复制给后台线程
TArray<FVector> InputData = GetInputData();

Async(
    EAsyncExecution::ThreadPool,
    [WeakActor, InputData = MoveTemp(InputData)]()
    {
        // 1. 后台线程只处理纯数据
        FVector Result = CalculateResult(InputData);

        // 2. 将结果提交给游戏线程
        AsyncTask(
            ENamedThreads::GameThread,
            [WeakActor, Result]()
            {
                // 3. 在游戏线程检查对象是否仍然有效
                if (AActor* Actor = WeakActor.Get())
                {
                    // 4. 更新游戏对象
                    Actor->SetActorLocation(Result);
                }
            }
        );
    }
);
```

这里有三个重要的面试知识点：

- 后台线程不要直接操作要求游戏线程访问的对象。
    
- 使用 `TWeakObjectPtr` 避免异步回调执行时目标对象已经销毁。
    
- 弱引用有效不代表对象的所有操作都是线程安全的。
    

此外，结果返回时还需要考虑关卡是否切换、请求是否取消、结果是否过期等问题。

## **8.4 Latent Action（潜伏动作）**

UE 蓝图中的 Delay 节点和协程的跨帧执行效果比较相似。

<img width="740" height="259" alt="image" src="https://github.com/user-attachments/assets/6e68c318-4485-4a58-835c-d4cfd914a923" />

其底层相关组件：

|组件|作用|
|---|---|
|`FLatentActionManager`|管理 World 中的潜伏动作|
|`FPendingLatentAction`|潜伏动作基类|
|`FLatentActionInfo`|保存恢复执行所需要的信息|
|`FDelayAction`|Delay 对应的潜伏动作实现|
|`UpdateOperation()`|更新潜伏动作执行状态|

Delay 节点的概念实现原理：

```
// 简化伪代码
void FDelayAction::UpdateOperation(
    FLatentResponse& Response)
{
    // 根据经过的时间更新剩余等待时间
    RemainingTime -= Response.ElapsedTime();

    // 时间到达后，触发后续蓝图逻辑
    Response.FinishAndTriggerIf(
        RemainingTime <= 0.0f,
        ExecutionFunction,
        OutputLink,
        CallbackTarget
    );
}
```

它不需要单独创建线程，也不会让游戏线程 Sleep，而是由 Latent Action Manager 管理等待中的动作并推进其执行状态。

# **九、动作游戏中哪些地方应该使用线程或协程？**

对于鸣潮这类动作游戏的客户端架构设计，两者适合解决不同的问题。下面是通用设计方案，并非该游戏内部源码的实际实现。

|游戏模块|推荐方式|原因|
|---|---|---|
|大量骨骼动画计算|多线程任务|CPU 密集型计算|
|大规模寻路|多线程任务|减少游戏线程压力|
|物理模拟|多线程任务|利用多核计算能力|
|大量碰撞候选计算|多线程任务|可以对数据进行并行处理|
|资源解压|工作线程|耗时计算|
|文件、网络等待|异步 I/O、协程|避免阻塞线程|
|技能前摇、后摇|AbilityTask、协程式流程|跨帧执行|
|Boss 连招流程|状态机、行为树、异步任务|行为编排|
|UI 延时显示|Timer、协程|时间等待|
|新手引导|协程式流程、事件|多阶段顺序执行|
|Buff 到期|Timer、GAS GE|生命周期管理|
|场景加载|引擎异步加载系统|避免阻塞主线程|

## **9.1 CPU 密集型与 I/O 密集型**

### **CPU Bound（CPU 密集型）**

主要耗时来自 CPU 计算。

例如动画计算、寻路、物理模拟、网格生成等。

这种任务优先考虑多线程并行化，而不是单线程协程。

### **I/O Bound（I/O 密集型）**

主要耗时来自等待外部操作。

例如等待网络响应、等待文件读取、等待数据库返回。

这种任务非常适合异步 I/O 与协程配合。

<img width="742" height="255" alt="image" src="https://github.com/user-attachments/assets/8c408fb1-9282-4f44-b932-04fe29059854" />

# **十、线程与协程高频面试问题**

## **1. 线程与协程最大的区别是什么？**

线程是操作系统调度的执行单元，通常采用抢占式调度，能够利用多核 CPU 实现并行计算。

协程是可以挂起和恢复的程序执行结构，通常由用户态程序管理，采用协作式调度。

协程必须依赖线程执行，通常拥有更低的切换和内存开销。

## **2. 为什么协程比线程轻量？**

主要有三个原因：

- 典型协程挂起和恢复不需要操作系统线程调度。
- 无栈协程不需要为每个协程分配独立的完整线程栈。
- 无栈协程只需要保存恢复执行所需的状态。

不过，协程也存在调度、内存分配、事件处理等开销，并不是完全没有成本。

## **3. 协程能够实现多核并行吗？**

单线程内的多个协程不能实现多核并行。

如果协程调度器拥有多个工作线程，并且支持将不同协程分配给不同线程，那么多个协程可以并行执行。

本质上，多核并行仍然由底层线程实现。

## **4. 协程是否需要进行上下文切换？**

需要保存和恢复执行状态，但具体方式取决于协程类型。

有栈协程通常需要切换栈指针、寄存器等执行上下文。

无栈协程主要通过协程帧保存局部变量和恢复位置，不需要像操作系统线程那样保存完整的线程上下文。

## **5. 协程为什么能够在挂起之后恢复局部变量？**

因为跨挂起点仍然存活的局部变量不会随着协程挂起而丢失。

有栈协程可以通过独立调用栈保存这些变量，无栈协程通过协程帧保存这些变量。

例如：

```
int Value = 10;

co_await WaitEvent();

// 恢复后 Value 仍然有效
Value += 20;
```

## **6. 协程是否会阻塞线程？**

协程挂起本身通常不阻塞底层线程，但协程内部执行的阻塞操作仍然会阻塞线程。

```
Task Test()
{
    // 阻塞当前线程，而不是挂起协程
    std::this_thread::sleep_for(
        std::chrono::seconds(1)
    );

    co_return;
}
```

正确的协程式等待通常类似：

```
// 伪代码，需要异步定时器支持
co_await AsyncSleep(1.0f);
```

**使用协程不代表所有代码都会自动变成非阻塞代码。**

## **7. 单线程协程是否一定线程安全？**

在所有相关代码都只在同一线程执行的情况下，不存在这些协程之间的多线程 Data Race（数据竞争）。

但仍然可能存在 Race Condition（竞态条件）。

例如两个协程同时处理扣款逻辑：

```
// 协程 A 和 B 都执行该逻辑
if (Money >= 100)
{
    // 挂起，其他协程可能修改 Money
    co_await WaitEvent();

    Money -= 100;
}
```

假设初始 Money 为 100，两个协程都通过检查后挂起，随后分别恢复，就可能导致 Money 变成 -100。

<img width="742" height="290" alt="image" src="https://github.com/user-attachments/assets/299f642a-cc20-4b2f-b3f2-b15cf4c51c7f" />

虽然不存在两个协程同时执行代码的情况，但是业务逻辑仍然发生错误。

解决方法包括恢复后重新校验、使用事务式操作、保证关键操作不跨挂起点，或者使用适合协程的同步机制。

## **8. 协程中可以使用互斥锁吗？**

可以，但需要非常谨慎。

例如：

```
Task Test()
{
    std::lock_guard<std::mutex> Lock(Mutex);

    // 危险：持有互斥锁时挂起协程
    co_await WaitEvent();
}
```

如果协程挂起后，同一个线程中的另一个协程尝试获取该互斥锁，可能阻塞整个线程。

原来的协程无法恢复执行，也就无法释放锁，可能造成死锁。

如果协程跨线程恢复，还可能违反普通互斥锁必须由持有它的线程解锁的要求。

通常应该避免持有普通互斥锁跨越 `co_await`，必要时使用协程感知的异步锁。

## **9. 协程可以替代线程池吗？**

不能。

线程池负责复用线程、降低线程创建和销毁的成本，并提供多核执行能力。

协程负责挂起、恢复以及异步流程编排。

两者通常配合使用。

## **10. 协程为什么适合高并发服务器？**

假设有大量网络连接，每个连接都需要等待网络消息。

如果每个连接都创建一个线程，就可能产生大量线程栈开销和调度开销。

如果采用异步 I/O 与协程，可以使用少量工作线程管理大量连接。

当连接没有数据到达时，相关协程挂起；有数据到达时，再恢复执行。

但线程池配合事件循环同样可以实现高并发，协程的额外优势是能以接近同步代码的方式组织异步逻辑。

## **11. 协程、异步和并行有什么区别？**

|概念|解决的问题|
|---|---|
|Coroutine（协程）|如何暂停和恢复执行|
|Asynchronous（异步）|如何发起操作而不必同步等待其完成|
|Concurrency（并发）|如何让多个任务在同一时间段推进|
|Parallelism（并行）|如何让多个任务同时执行|
|Thread（线程）|使用什么系统执行单元运行代码|

它们不是同一层面的概念。

异步不一定需要多线程，协程也不一定是异步的，而多线程也可以执行同步阻塞操作。

## **12. 协程会不会造成内存泄漏？**

会。

常见原因：

- 创建协程帧后没有正确销毁。
- 协程永久挂起且没有取消机制。
- 协程和回调之间形成循环引用。
- 协程等待的事件永远没有触发。
- 技能取消或关卡销毁后，没有清理相关协程。

对于 C++20，还需要特别注意协程参数、引用捕获以及对象生命周期。

## **13. C++20 的** `co_await` **会自动创建线程吗？**

不会。

`co_await` 只定义等待与挂起恢复机制。

是否创建线程、是否在后台线程执行、是否切换到游戏线程，全部取决于 Awaiter 和协程调度器的具体实现。

甚至当等待对象已经就绪时，`co_await` 都不一定会发生挂起。

## **14. UE 中为什么不为每个技能创建一个线程？**

因为技能流程通常是跨帧等待型任务，而不是需要独立线程长期执行的 CPU 密集型任务。

每个技能创建线程会增加线程创建、调度、同步和对象生命周期管理的成本，还容易引发 UObject 线程安全问题。

在 GAS 中，更常见的是使用 AbilityTask、GameplayEvent、动画通知和定时器等机制管理技能流程。

## **15. 如何保证异步技能任务在技能取消后不再执行？**

在动作游戏中，这是非常重要的工程问题。

例如角色正在释放技能，等待 0.5 秒后造成伤害，但等待期间角色死亡或者技能被打断。

如果异步任务没有取消机制，就可能导致技能已经结束，却仍然执行攻击判定。

常用方案包括 Cancellation Token（取消令牌）、技能实例 ID、弱引用、生命周期绑定、主动取消等待任务以及恢复执行前重新校验技能状态。

在 GAS 中，还应正确管理 AbilityTask 的生命周期，并在任务结束时清理相关委托、定时器和回调。

# **十一、核心知识总结**

|核心概念|必须掌握的知识点|
|---|---|
|线程|操作系统调度、线程栈、抢占式调度|
|协程|主动挂起、状态保存、恢复执行|
|上下文切换|寄存器、栈指针、程序计数器|
|有栈协程|独立调用栈、用户态上下文切换|
|无栈协程|状态机、Coroutine Frame|
|C++20 协程|Promise、Handle、Awaiter|
|多线程安全|Mutex、Atomic、数据竞争、死锁|
|协程安全|跨挂起点竞态、生命周期、任务取消|
|UE 多线程|FRunnable、UE Tasks、AsyncTask|
|UE 跨帧逻辑|Timer、Latent Action、AbilityTask|

对于 UE 游戏客户端面试，最需要理解的是下面这三句话：

**线程解决的是如何利用 CPU 执行任务，尤其是利用多核 CPU 进行并行计算。**

**协程解决的是如何暂停和恢复任务，以较低的成本管理等待和异步执行流程。**

**线程用于计算并行化，协程用于异步流程编排，两者配合使用，而不是互相替代。**
