# 详解线程（Thread）和协程（Coroutine）

线程和协程是 **C++、UE5 游戏客户端开发以及性能优化中非常重要的知识点**，也是中高级游戏客户端面试中常见的考察内容。

下面结合操作系统、CPU、内存、C++ 底层实现以及 UE5 动作游戏开发场景进行讲解。

重点理解以下几个问题：

- 线程和协程的本质是什么？
- CPU 是如何执行线程和协程的？
- 为什么线程切换的开销通常比协程大？
- 协程是如何暂停和恢复执行的？
- 协程能否实现真正的并行计算？
- 为什么使用协程依然可能导致游戏卡顿？
- UE5 中的异步任务、蓝图 Delay、GAS AbilityTask 和协程有什么关系？

---

# 一、进程、线程、协程的关系

在理解线程和协程之前，首先需要了解进程。

## 1.1 三者的基本概念

| 名称 | 英文 | 主要作用 | 调度方式 |
|---|---|---|---|
| 进程 | Process | 资源分配与隔离 | 操作系统管理 |
| 线程 | Thread | 执行代码，参与 CPU 调度 | 操作系统调度 |
| 协程 | Coroutine | 控制任务的暂停和恢复 | 程序或运行时调度 |

以一个 UE5 动作游戏为例。

```mermaid
flowchart TD
    A["游戏进程 Game.exe"]

    A --> B["游戏线程 Game Thread"]
    A --> C["渲染线程 Render Thread"]
    A --> D["RHI 线程"]
    A --> E["工作线程 Worker Thread"]

    B --> F["协程 A<br/>技能蓄力"]
    B --> G["协程 B<br/>等待受击结束"]
    B --> H["协程 C<br/>等待剧情结束"]

    E --> I["AI 计算任务"]
    E --> J["数据处理任务"]
```

一个进程可以包含多个线程，一个线程可以承载多个协程。

协程最终也需要在线程上执行，CPU 并不会直接识别 C++ 协程。

> **进程提供资源环境，线程负责执行代码，协程负责组织可以暂停和恢复的执行流程。**

---

## 1.2 进程（Process）

当我们启动一个游戏时，操作系统会为游戏创建进程，并提供相应的资源。

例如：

- 虚拟内存空间
- 可执行代码
- 堆内存（Heap）
- 全局变量和静态变量
- 文件句柄
- 系统资源
- 一个或多个线程

同一进程中的线程通常共享虚拟地址空间和进程资源，每个线程拥有自己的执行上下文。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/about-processes-and-threads?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["游戏进程"]

    A --> B["线程共享资源"]
    A --> C["线程独立资源"]

    B --> D["代码区"]
    B --> E["堆内存"]
    B --> F["全局变量和静态变量"]

    C --> G["游戏线程"]
    C --> H["渲染线程"]

    G --> I["独立调用栈<br/>寄存器上下文"]
    H --> J["独立调用栈<br/>寄存器上下文"]
```

例如：

```cpp
// 全局变量，多个线程可以访问
int32 GlobalHP = 100;

void ThreadA()
{
    // 当前函数调用的局部变量
    int32 Damage = 10;
}

void ThreadB()
{
    // 当前函数调用的局部变量
    int32 Damage = 20;
}
```

两个 `Damage` 是不同的局部变量。

而两个线程访问的 `GlobalHP` 是同一个变量，因此可能出现线程安全问题。

---

# 二、线程（Thread）详解

## 2.1 什么是线程？

线程是操作系统调度 CPU 执行的基本单位之一。

每个普通操作系统线程通常拥有：

| 数据 | 中文含义 | 作用 |
|---|---|---|
| PC | 程序计数器 | 记录下一条需要执行的指令位置 |
| SP | 栈指针 | 指向当前调用栈的位置 |
| Registers | CPU 寄存器 | 保存当前计算的临时数据 |
| Stack | 调用栈 | 保存函数调用信息、部分局部变量等 |
| TLS | 线程局部存储 | 保存线程独立的数据 |
| Thread ID | 线程 ID | 标识当前线程 |
| Priority | 线程优先级 | 影响操作系统调度 |

假设游戏线程正在执行下面的代码。

```cpp
void UpdateCharacter()
{
    UpdateMovement();  // 更新移动

    UpdateSkill();     // 更新技能

    UpdateAnimation(); // 更新动画
}
```

当执行到 `UpdateSkill()` 的过程中，操作系统可能暂停这个线程，转而执行其他线程。

之后再恢复游戏线程，继续执行之前尚未完成的指令。

这个过程称为：

**上下文切换（Context Switch）。**

---

## 2.2 CPU 是如何执行多线程的？

这里需要区分两个非常重要的概念。

### 并发（Concurrency）

多个任务在一段时间内交替推进。

### 并行（Parallelism）

多个任务在同一时刻真正执行。

### 单个逻辑处理器执行多个线程

| 时间 | 0~2ms | 2~4ms | 4~6ms | 6~8ms |
|---|---|---|---|---|
| CPU 0 | 线程 A | 线程 B | 线程 A | 线程 B |

虽然线程 A 和线程 B 都在推进，但是同一时刻只有一个线程在这个逻辑处理器上执行。

这属于并发。

### 多个 CPU 核心执行多个线程

| 时间 | 0~2ms | 2~4ms | 4~6ms | 6~8ms |
|---|---|---|---|---|
| CPU 核心 0 | 线程 A | 线程 A | 线程 A | 线程 A |
| CPU 核心 1 | 线程 B | 线程 B | 线程 B | 线程 B |
| CPU 核心 2 | 线程 C | 线程 C | 线程 C | 线程 C |
| CPU 核心 3 | 线程 D | 线程 D | 线程 D | 线程 D |

此时多个任务可以真正同时执行。

这属于并行。

### 游戏开发中的例子

假设当前游戏需要执行以下工作。

| 任务 | 执行时间 |
|---|---:|
| 角色逻辑 | 4ms |
| AI 计算 | 6ms |
| 动画计算 | 5ms |
| 数据处理 | 3ms |
| 总计 | 18ms |

如果全部串行执行，需要 18ms。

60 FPS 的每帧预算为：

\[
T=\frac{1000}{60}\approx16.67ms
\]

18ms 已经超过了每帧预算。

如果这四项任务完全独立，并且拥有足够的 CPU 核心，就可以并行处理。

理想情况下：

\[
T=\max(4,6,5,3)=6ms
\]

实际项目中还需要考虑任务依赖、线程同步、缓存命中率、调度开销等因素。

**这也是多线程能够提升游戏性能的重要原因。**

---

## 2.3 线程的生命周期

```mermaid
stateDiagram-v2
    state "创建 New" as New
    state "就绪 Ready" as Ready
    state "运行 Running" as Running
    state "阻塞 Blocked" as Blocked
    state "结束 Terminated" as End

    [*] --> New
    New --> Ready
    Ready --> Running: 获得CPU执行机会
    Running --> Ready: 时间片耗尽或被抢占
    Running --> Blocked: 等待锁、IO或休眠
    Blocked --> Ready: 等待条件满足
    Running --> End: 执行完成
    End --> [*]
```

| 状态 | 含义 |
|---|---|
| New | 线程正在创建 |
| Ready | 已经具备执行条件，等待 CPU |
| Running | 正在使用 CPU 执行代码 |
| Blocked | 等待某个条件，暂时无法执行 |
| Terminated | 线程执行结束 |

### 例如调用 Sleep

```cpp
void UpdateSkill()
{
    // 播放蓄力动画
    PlayChargeAnimation();

    // 当前线程休眠两秒
    std::this_thread::sleep_for(
        std::chrono::seconds(2)
    );

    // 释放技能
    ReleaseSkill();
}
```

如果这段代码运行在游戏线程上，游戏线程将在这两秒内无法正常推进游戏逻辑。

可能导致：

- 玩家输入得不到处理
- 角色移动停止更新
- 游戏逻辑停止
- 动画更新受到影响
- 新的渲染数据无法及时提交

最终表现为游戏卡顿甚至假死。

注意，休眠期间线程通常不会持续消耗 CPU 进行计算，操作系统可以让其他就绪线程运行。

但是，**休眠线程本身无法继续处理其他任务。**

---

# 三、线程上下文切换的底层原理

这是线程相关的高频面试知识点。

## 3.1 什么是上下文（Context）？

假设线程 A 正在执行：

```cpp
int32 A = 10;
int32 B = 20;

int32 C = A + B;

int32 D = C * 2;
```

当执行完 `C = A + B` 时，操作系统需要切换到线程 B。

操作系统必须保存足够的信息，保证线程 A 未来可以继续执行。

可能包括：

- 当前指令位置
- CPU 寄存器
- 栈指针
- 标志寄存器
- 其他与处理器架构相关的执行状态

这些信息组成了线程上下文。

## 3.2 上下文切换过程

```mermaid
flowchart TD
    A["CPU 正在执行线程 A"]
    B["发生抢占或主动阻塞"]
    C["保存线程 A 的执行上下文"]
    D["操作系统调度器选择线程 B"]
    E["恢复线程 B 的执行上下文"]
    F["CPU 开始执行线程 B"]
    G["线程 B 被切换出去"]
    H["恢复线程 A 的执行上下文"]
    I["线程 A 从之前的位置继续执行"]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I
```

操作系统通过保存和恢复线程上下文，在不同线程之间分配处理器执行时间。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/procthread/context-switches?utm_source=chatgpt.com)

## 3.3 为什么线程切换开销比较大？

主要包含以下几个方面。

### ① CPU 寄存器保存与恢复

切换线程需要保存旧线程、恢复新线程的相关执行状态。

### ② 操作系统调度开销

操作系统需要维护线程状态、就绪队列、优先级，并选择下一个运行的线程。

### ③ CPU Cache 缓存命中率下降

假设线程 A 正在进行角色移动计算，CPU 缓存中可能存在大量角色数据。

切换到线程 B 后，线程 B 开始进行纹理解压，大量新的数据进入缓存。

当恢复线程 A 时，原来的部分缓存数据可能已经被替换。

```mermaid
flowchart LR
    A["线程 A<br/>角色移动数据"] --> B["CPU Cache"]
    C["线程 B<br/>纹理解压数据"] --> B
    B --> D["部分角色数据被替换"]
    D --> E["恢复线程 A<br/>可能重新访问内存"]
```

这也是多线程程序中容易被忽略的性能损耗。

### ④ 内存资源开销

每个普通线程都需要独立的调用栈和相关系统管理数据。

例如，假设某个平台为每个线程预留 1MB 栈地址空间。

| 线程数量 | 预留栈地址空间 |
|---|---:|
| 10 | 10MB |
| 100 | 100MB |
| 1000 | 约 1GB |
| 10000 | 约 10GB |

这里是举例，实际大小由平台和线程配置决定，预留虚拟地址空间也不等于实际占用同等大小的物理内存。

因此，大型游戏通常不会为每个怪物、技能、子弹分别创建一个操作系统线程。

---

# 四、线程池（Thread Pool）

## 4.1 为什么需要线程池？

假设场景中有 1000 个怪物，每个怪物都需要进行 AI 计算。

一种低效的设计是：

```cpp
for (int32 i = 0; i < 1000; ++i)
{
    // 每个怪物都创建一个线程
    CreateNewThread(UpdateMonsterAI);
}
```

存在的问题：

- 频繁创建和销毁线程
- 大量线程占用内存
- 线程数量远超 CPU 并行处理能力
- 上下文切换频繁
- 调度成本增加

更常见的方案是使用线程池。

## 4.2 线程池的实现原理

提前创建一定数量的工作线程，之后将需要执行的工作封装为任务，放入任务队列。

```mermaid
flowchart TD
    A["游戏线程提交任务"]

    A --> B["任务队列<br/>Task Queue"]

    B --> C["工作线程 1"]
    B --> D["工作线程 2"]
    B --> E["工作线程 3"]
    B --> F["工作线程 4"]

    C --> G["计算结果"]
    D --> G
    E --> G
    F --> G

    G --> H["游戏线程应用结果"]
```

简化实现原理：

```cpp
// 工作线程执行逻辑，示意代码
void WorkerThread()
{
    while (true)
    {
        Task CurrentTask;

        {
            // 获取互斥锁
            std::unique_lock<std::mutex> Lock(Mutex);

            // 没有任务时进入等待，避免空转消耗 CPU
            Condition.wait(Lock, []()
            {
                return bStop || !TaskQueue.empty();
            });

            // 线程池关闭，并且没有剩余任务
            if (bStop && TaskQueue.empty())
            {
                return;
            }

            // 获取一个任务
            CurrentTask = std::move(TaskQueue.front());

            TaskQueue.pop();

        } // 离开作用域，自动释放锁

        // 在锁外执行任务
        CurrentTask();
    }
}
```

### 线程池的优点

- 复用已经创建的线程。
- 减少线程创建和销毁开销。
- 控制线程数量。
- 提高 CPU 利用率。
- 可以统一管理任务优先级和依赖关系。

### 线程和任务有什么区别？

| 线程 Thread | 任务 Task |
|---|---|
| 代码的执行载体 | 需要执行的工作内容 |
| 创建成本相对较高 | 创建成本通常较低 |
| 可以反复执行不同任务 | 通常完成一次工作后结束 |
| 数量相对有限 | 可以创建大量任务 |
| 操作系统调度 | 任务调度器分配 |

例如，8 个工作线程可以处理 10000 个计算任务。

UE5 的 TaskGraph 和 `UE::Tasks` 就采用了类似的任务调度思想，两者共享底层调度器和工作线程。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/tasks-systems-in-unreal-engine?utm_source=chatgpt.com)

---

# 五、协程（Coroutine）详解

## 5.1 什么是协程？

协程是一种可以在执行过程中暂停，并且在之后从暂停位置继续执行的程序控制机制。

首先看普通函数。

```cpp
void Attack()
{
    PlayAnimation();

    CheckHit();

    ApplyDamage();

    EndAttack();
}
```

普通函数在正常情况下从入口开始执行，直到返回。

现在假设我们希望实现一个技能：

1. 播放蓄力动画。
2. 等待 0.5 秒。
3. 产生攻击判定。
4. 等待 0.3 秒。
5. 播放收招动画。
6. 技能结束。

使用协程可以写成下面的形式。

```cpp
// C++20 协程示意代码
// SkillTask 和 WaitSeconds 需要由协程框架提供

SkillTask Attack()
{
    // 播放蓄力动画
    PlayChargeAnimation();

    // 暂停当前协程，等待 0.5 秒
    co_await WaitSeconds(0.5f);

    // 进行攻击检测
    CheckHit();

    // 造成伤害
    ApplyDamage();

    // 再次暂停当前协程
    co_await WaitSeconds(0.3f);

    // 播放收招动画
    PlayRecoveryAnimation();

    // 技能结束
    co_return;
}
```

在等待的过程中，游戏线程依然可以执行其他任务。

- 处理玩家输入
- 更新角色移动
- 更新 AI
- 更新动画
- 处理其他技能

这里假设 `WaitSeconds` 使用非阻塞等待机制，并安排协程在游戏线程恢复。

**协程最重要的能力就是保存当前执行状态，主动让出执行权，之后再恢复执行。**

---

## 5.2 协程的执行流程

假设游戏运行在 60 FPS，并且帧时间稳定。

每帧约为 16.67ms。

| 帧数 | 技能协程 | 游戏线程其他逻辑 |
|---|---|---|
| 第 0 帧 | 播放蓄力动画，挂起 | 正常执行 |
| 第 1 帧 | 等待 | 正常执行 |
| 第 2 帧 | 等待 | 正常执行 |
| …… | 等待 | 正常执行 |
| 第 30 帧左右 | 恢复，执行攻击判定，再次挂起 | 正常执行 |
| 第 31 帧 | 等待 | 正常执行 |
| …… | 等待 | 正常执行 |
| 第 48 帧左右 | 恢复，播放收招动画 | 正常执行 |

```mermaid
sequenceDiagram
    participant G as 游戏线程
    participant C as 技能协程
    participant S as 协程调度器

    G->>C: 开始执行技能
    C->>C: 播放蓄力动画
    C->>S: 注册等待0.5秒
    C-->>G: 挂起并交还执行权

    loop 后续游戏帧
        G->>G: 更新输入、移动和AI
        G->>S: 检查等待条件
    end

    S->>C: 时间到达，恢复执行
    C->>C: 攻击检测和伤害计算
    C->>S: 注册等待0.3秒
    C-->>G: 再次挂起

    S->>C: 时间到达，恢复执行
    C->>C: 播放收招动画
    C-->>G: 协程结束
```

需要特别注意，等待 0.5 秒不一定会精确地在 0.500 秒时恢复。

如果调度器每帧检查一次等待条件，那么协程通常会在达到目标时间后的某次调度中恢复。

---

# 六、协程为什么能够暂停和恢复？

这是理解协程底层实现的核心。

## 6.1 普通函数的调用栈

假设有以下函数：

```cpp
void FunctionA()
{
    int32 A = 10;

    FunctionB();
}

void FunctionB()
{
    int32 B = 20;

    FunctionC();
}

void FunctionC()
{
    int32 C = 30;
}
```

执行到 `FunctionC()` 时，逻辑上的调用栈如下。

| 调用栈位置 | 保存的内容 |
|---|---|
| 栈顶 | FunctionC，局部变量 C |
| 中间 | FunctionB，局部变量 B，返回位置 |
| 中间 | FunctionA，局部变量 A，返回位置 |
| 栈底 | 上层调用函数 |

当普通函数返回时，对应的栈帧被释放，其自动存储期局部对象的生命周期结束。

那么问题来了。

**如果协程暂停并交还执行权，原来的局部变量保存在哪里？下一次如何知道从哪一行继续执行？**

---

## 6.2 协程帧（Coroutine Frame）

以 C++20 无栈协程为例。

```cpp
SkillTask Attack()
{
    int32 Damage = 100;

    PlayAnimation();

    co_await WaitSeconds(1.0f);

    Damage += 50;

    ApplyDamage(Damage);

    co_return;
}
```

暂停之后，`Damage` 仍然需要在恢复时使用，所以必须保存下来。

编译器会生成相应的协程状态存储结构，也就是协程帧。

协程帧通常包含：

| 数据 | 作用 |
|---|---|
| 恢复位置或状态信息 | 记录下一次从哪里继续执行 |
| 跨挂起点存活的局部变量 | 保存 Damage 等数据 |
| 参数副本 | 保存协程函数需要的参数 |
| Promise 对象 | 管理返回值、异常、挂起行为等 |
| Awaiter 对象 | 管理当前等待操作所需的状态 |

C++20 协程属于无栈协程，其恢复所需要的数据独立于普通函数调用栈保存。协程帧通常动态分配，满足条件时编译器可以消除这次分配。[en.cppreference.com](https://en.cppreference.com/cpp/language/coroutines?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["游戏线程调用栈"]

    A --> B["执行 Attack 协程"]
    B --> C["遇到 co_await"]
    C --> D["协程帧 Coroutine Frame"]

    D --> E["Damage = 100"]
    D --> F["恢复状态 = 1"]
    D --> G["等待操作相关数据"]

    C --> H["交还执行权"]
    H --> I["游戏线程继续其他逻辑"]

    I --> J["等待条件满足"]
    J --> K["恢复协程"]
    D --> K

    K --> L["Damage += 50"]
    L --> M["造成 150 点伤害"]
```

---

## 6.3 协程本质上如何实现？——状态机

对于 C++20 无栈协程，可以通过编译器生成状态机的方式理解。

原始代码：

```cpp
SkillTask Attack()
{
    int32 Damage = 100;

    PlayAnimation();

    co_await WaitSeconds(0.5f);

    ApplyDamage(Damage);

    co_await WaitSeconds(0.3f);

    EndAttack();

    co_return;
}
```

可以近似理解为编译器生成了以下结构。

```cpp
// 简化的协程帧
struct FAttackCoroutine
{
    // 当前执行状态
    int32 State = 0;

    // 需要跨挂起点保存的局部变量
    int32 Damage = 0;

    // 目标恢复时间
    double ResumeTime = 0.0;

    // 是否执行完成
    bool bFinished = false;

    void Resume(double CurrentTime)
    {
        switch (State)
        {
        case 0:
        {
            // 第一次进入协程
            Damage = 100;

            PlayAnimation();

            // 记录下一次恢复位置
            State = 1;

            // 等待0.5秒
            ResumeTime = CurrentTime + 0.5;

            // 暂停执行
            return;
        }

        case 1:
        {
            // 第一次恢复
            ApplyDamage(Damage);

            State = 2;

            // 等待0.3秒
            ResumeTime = CurrentTime + 0.3;

            return;
        }

        case 2:
        {
            // 第二次恢复
            EndAttack();

            bFinished = true;

            return;
        }
        }
    }
};
```

然后由调度器负责恢复协程。

```cpp
// 每帧检查协程是否可以恢复
// 简化示意，实际还需处理增删、取消和生命周期

void UpdateCoroutines(double CurrentTime)
{
    for (FAttackCoroutine& Coroutine : Coroutines)
    {
        // 已经完成的协程不再执行
        if (Coroutine.bFinished)
        {
            continue;
        }

        // 等待条件满足
        if (CurrentTime >= Coroutine.ResumeTime)
        {
            // 从之前的位置继续执行
            Coroutine.Resume(CurrentTime);
        }
    }
}
```

这就是协程能够暂停、保存状态、恢复执行的基本原理。

实际编译器生成的代码更加复杂，还需要处理对象析构、异常、最终挂起、协程帧释放等问题。

### 协程和状态机的关系

| 手写状态机 | 协程 |
|---|---|
| 手动定义状态枚举 | 编译器或运行时管理恢复状态 |
| 手动记录执行位置 | 自动记录恢复位置 |
| 手动保存跨帧变量 | 自动保存需要跨挂起点存活的变量 |
| 手动编写状态转换 | 使用 `co_await` 等语法 |
| 适合复杂分支和显式状态管理 | 适合具有明确先后顺序的异步流程 |

对于技能流程、剧情流程、引导流程，协程可以明显降低代码组织的复杂度。

---

# 七、C++20 协程底层机制

C++20 提供了三个核心协程关键字。

| 关键字 | 中文理解 | 作用 |
|---|---|---|
| `co_await` | 等待 | 等待某个操作，必要时挂起协程 |
| `co_yield` | 产出 | 向外提供一个值，通常同时挂起 |
| `co_return` | 协程返回 | 完成协程主体，提交返回结果 |

## 7.1 co_await

```cpp
co_await WaitSeconds(1.0f);
```

其底层主要涉及三个方法。

```cpp
await_ready();

await_suspend();

await_resume();
```

| 方法 | 作用 |
|---|---|
| `await_ready()` | 判断等待条件是否已经满足 |
| `await_suspend()` | 协程挂起后，安排后续恢复方式 |
| `await_resume()` | 获取等待结果或处理恢复逻辑 |

```mermaid
flowchart TD
    A["执行 co_await"]
    B{"await_ready<br/>是否已经完成？"}

    A --> B

    B -->|是| F["await_resume"]
    B -->|否| C["保存协程状态并挂起"]

    C --> D["await_suspend<br/>注册后续恢复操作"]
    D --> E["等待事件或时间到达"]
    E --> G["调用 Handle.resume"]
    G --> F

    F --> H["继续执行后续代码"]
```

上图是最常见的挂起路径。实际上 `await_suspend()` 还可以决定立即继续执行，或者将控制权转移给另一个协程。[eel.is](https://eel.is/c%2B%2Bdraft/expr.await?utm_source=chatgpt.com)

### 实现一个等待时间的 Awaiter

```cpp
#include <coroutine>

// 等待对象
struct FWaitSeconds
{
    float Duration;

    // 1. 判断是否需要等待
    bool await_ready() const noexcept
    {
        // 时间小于等于0，直接继续执行
        return Duration <= 0.0f;
    }

    // 2. 协程已经挂起，注册恢复操作
    void await_suspend(
        std::coroutine_handle<> Handle) const
    {
        // 将当前协程句柄交给自定义调度器
        Scheduler::AddTimer(Duration, Handle);
    }

    // 3. 恢复执行时调用
    void await_resume() const noexcept
    {
        // 单纯等待时间，无须返回结果
    }
};
```

调用：

```cpp
SkillTask Attack()
{
    PlayAnimation();

    // 挂起协程
    co_await FWaitSeconds{ 0.5f };

    ApplyDamage();

    co_return;
}
```

调度器在时间到达时执行：

```cpp
// 假设调度器仍然合法持有该协程句柄，
// 并且已经保证不会发生重复恢复或销毁
Handle.resume();
```

这里的 `Scheduler` 和 `SkillTask` 是自定义框架类型，用于展示原理。

**C++20 提供协程语言机制，具体的计时器、任务队列、线程切换和生命周期管理需要由框架或业务代码实现。**

---

## 7.2 coroutine_handle（协程句柄）

协程句柄用于访问和控制协程。

```cpp
std::coroutine_handle<> Handle;
```

常见方法：

| 方法 | 作用 |
|---|---|
| `resume()` | 恢复执行 |
| `done()` | 判断已挂起的协程是否处于最终挂起点 |
| `destroy()` | 销毁处于挂起状态的协程及其协程帧 |
| `promise()` | 通过带类型的句柄访问 Promise 对象 |

可以将它理解为操作某个协程执行状态的句柄。

注意它本身通常不负责自动管理协程帧的所有权。

重复恢复、重复销毁、访问已经销毁的协程，都可能产生未定义行为。

---

## 7.3 promise_type（协程承诺对象）

`promise_type` 负责定义协程的行为。

```cpp
struct SkillTask
{
    struct promise_type
    {
        // 创建返回给调用者的对象
        SkillTask get_return_object();

        // 决定协程创建后是否立即执行
        std::suspend_never initial_suspend();

        // 决定协程完成后是否保留协程帧
        std::suspend_always final_suspend() noexcept;

        // 处理 co_return
        void return_void();

        // 处理未捕获的异常
        void unhandled_exception();
    };
};
```

| 方法 | 作用 |
|---|---|
| `get_return_object()` | 创建外部持有的协程返回对象 |
| `initial_suspend()` | 控制初始挂起行为 |
| `final_suspend()` | 控制最终挂起行为 |
| `return_void()` | 处理无返回值的协程结束 |
| `return_value()` | 处理带返回值的协程结束 |
| `yield_value()` | 处理 `co_yield` |
| `unhandled_exception()` | 处理未捕获异常 |

例如：

```cpp
std::suspend_never
```

表示不在这个挂起点暂停。

```cpp
std::suspend_always
```

表示在这个挂起点暂停。

如果 `final_suspend()` 保留了协程帧，那么所有者需要在适当时机负责销毁它。

---

# 八、有栈协程和无栈协程

协程根据实现方式，可以分为两类。

## 8.1 有栈协程（Stackful Coroutine）

每个协程拥有独立的调用栈或独立的栈保存机制。

可以在多层函数调用过程中挂起，之后恢复整个调用关系。

例如：

```cpp
void Attack()
{
    PlaySkill();
}

void PlaySkill()
{
    CalculateDamage();
}

void CalculateDamage()
{
    // 支持有栈协程的运行时中，
    // 可以在深层调用位置挂起
    Yield();
}
```

暂停时，需要保留相应的调用栈状态。

常见实现包括：

- Windows Fiber（纤程）
- Boost.Context 支持的有栈协程
- Lua 协程所维护的独立 Lua 执行栈

## 8.2 无栈协程（Stackless Coroutine）

无栈协程没有为每个协程单独配置一整套原生线程调用栈。

编译器将需要保存的数据转换为协程帧。

典型代表：

- C++20 Coroutine
- C# async/await
- Unity 中基于 IEnumerator 的协程

### 两者对比

| 对比项 | 有栈协程 | 无栈协程 |
|---|---|---|
| 英文 | Stackful | Stackless |
| 独立调用栈 | 通常有 | 没有独立的完整原生调用栈 |
| 状态保存 | 栈及执行上下文 | 协程帧、状态机 |
| 内存开销 | 通常较高 | 通常较低 |
| 深层调用直接挂起 | 支持 | 普通函数不能直接挂起外层协程 |
| 实现方式 | 运行时上下文切换 | 通常由编译器转换 |
| 典型应用 | Fiber | C++20 协程 |

需要注意，无栈协程运行时依然会使用当前线程的调用栈，只是在挂起期间不需要保留一套完整的独立线程栈。

---

# 九、线程和协程的核心区别

这是最需要掌握的一张表。

| 对比项 | 线程 Thread | 协程 Coroutine |
|---|---|---|
| 本质 | CPU 调度执行单位 | 可暂停、可恢复的执行流程 |
| 管理者 | 操作系统 | 程序、编译器和运行时 |
| 调度方式 | 通常为抢占式 | 通常为协作式 |
| 切换时机 | 操作系统可以主动切换 | 通常在挂起点主动让出 |
| 独立调用栈 | 有 | 取决于实现 |
| 创建开销 | 相对较大 | 通常较小 |
| 切换开销 | 相对较大 | 通常较小 |
| 内存占用 | 相对较大 | 无栈协程通常较小 |
| 多核并行 | 支持 | 需要多个底层线程支持 |
| 阻塞影响 | 阻塞当前线程 | 非阻塞挂起只暂停当前协程 |
| 数据竞争 | 可能存在 | 跨线程执行时也可能存在 |
| 典型用途 | CPU 密集型计算、并行处理 | 等待、异步流程、跨帧逻辑 |
| UE5 应用 | 渲染、AI、动画、任务系统 | 技能流程、剧情、异步等待 |

---

# 十、抢占式调度和协作式调度

## 10.1 抢占式调度（Preemptive Scheduling）

普通操作系统线程通常采用抢占式调度。

即使线程自己没有主动让出执行权，操作系统也可以将其暂停。

```cpp
void ThreadA()
{
    while (true)
    {
        DoSomething();
    }
}
```

即使线程 A 持续执行循环，操作系统仍然可以调度其他就绪线程。

当然，这个循环依然可能持续占用大量 CPU 资源。

## 10.2 协作式调度（Cooperative Scheduling）

协程通常需要主动挂起，才能让同一线程上的其他协程通过该调度器获得执行机会。

```cpp
SkillTask CoroutineA()
{
    while (true)
    {
        DoSomething();

        // 主动让出执行权
        co_await NextFrame();
    }
}
```

如果忘记让出执行权：

```cpp
SkillTask CoroutineA()
{
    while (true)
    {
        DoSomething();

        // 没有任何挂起操作
    }

    co_return;
}
```

假设该协程运行在游戏线程，那么整个游戏线程都会被持续占用。

虽然操作系统仍然可以抢占这个游戏线程，运行其他系统线程，但是游戏线程内部的其他游戏逻辑无法正常推进。

---

# 十一、为什么协程切换比线程切换快？

以同一线程内的 C++20 无栈协程切换为例。

## 11.1 线程切换

通常涉及：

1. 进入操作系统调度流程。
2. 保存当前线程执行上下文。
3. 更新线程状态。
4. 选择下一个线程。
5. 恢复目标线程执行上下文。
6. 继续执行。

## 11.2 协程切换

通常涉及：

1. 保存需要跨挂起点存活的数据。
2. 记录恢复状态。
3. 交还执行权。
4. 调度其他协程。
5. 调用目标协程的恢复函数。

| 开销来源 | 线程切换 | 同线程无栈协程切换 |
|---|---|---|
| 操作系统调度 | 通常需要 | 通常不需要 |
| 完整线程上下文切换 | 需要 | 不需要 |
| 独立线程栈 | 需要 | 不需要 |
| 保存协程状态 | 无此要求 | 需要 |
| 用户态调度 | 可能有 | 通常有 |
| CPU Cache 影响 | 可能较大 | 通常较小 |

协程切换在许多情况下可以完全在用户态完成，因此通常具有更低的切换成本。

但协程也存在内存分配、调度、队列操作、缓存访问等开销。如果协程需要跨线程恢复，依然会涉及线程间通信及同步成本。

---

# 十二、协程能不能提高游戏性能？

**协程不会自动提高 CPU 的计算能力，但可以改善任务等待方式、分散单帧计算压力。**

这里非常容易混淆。

## 12.1 CPU 密集型任务

例如计算大量怪物之间的距离。

```cpp
SkillTask CalculateAI()
{
    for (int32 i = 0; i < 100000; ++i)
    {
        CalculateMonsterAI(i);
    }

    co_return;
}
```

假设这段代码需要 30ms。

即使它是协程，只要中间没有挂起，并且运行在游戏线程上，依然会占用游戏线程 30ms。

游戏仍然会卡顿。

---

## 12.2 使用协程进行分帧计算（Time Slicing）

可以将任务拆分到多个游戏帧中执行。

```cpp
SkillTask CalculateAI()
{
    for (int32 i = 0; i < 100000; ++i)
    {
        CalculateMonsterAI(i);

        // 每计算10000个怪物，等待下一帧
        if ((i + 1) % 10000 == 0)
        {
            co_await NextFrame();
        }
    }

    co_return;
}
```

假设每个怪物计算成本相同。

| 方案 | 单帧计算开销 | 完成所需帧数 | 总计算量 |
|---|---:|---:|---:|
| 普通串行计算 | 30ms | 1 帧 | 30ms |
| 协程分帧计算 | 约 3ms | 10 帧 | 约 30ms |
| 4 核并行计算 | 理想约 7.5ms | 有机会在 1 帧完成 | 约 30ms 的 CPU 工作量 |

协程分帧的代价是任务完成延迟增加。

例如，在 60 FPS 下分散到 10 帧，整个处理过程会跨越约 150~167ms。

因此需要根据业务能否接受延迟来决定。

### 适合分帧的场景

- 大量远距离怪物 AI 更新
- 大规模对象初始化
- 大地图植被生成
- 非紧急资源数据解析
- 大量 UI 列表创建
- 非实时的寻路请求处理

### 不适合随意分帧的场景

- 当前帧的攻击命中判定
- 完美闪避判定
- 弹反判定
- 当前帧的角色移动碰撞
- 必须及时提交的网络输入

这些场景对实时性和结果一致性的要求更高。

---

## 12.3 IO 密集型任务

IO（Input/Output，输入输出）密集型任务包括：

- 网络请求
- 文件读取
- 异步资源加载
- 数据库查询

假设需要等待服务器返回数据。

```cpp
// 协程示意代码
SkillTask RequestPlayerData()
{
    // 发起异步网络请求，并挂起当前协程
    auto Result = co_await RequestServerAsync();

    // 请求完成后恢复执行
    UpdatePlayerData(Result);

    co_return;
}
```

等待网络返回的过程中，线程能够继续执行其他工作。

这类具有大量等待过程的业务非常适合协程。

前提是底层网络请求本身支持异步执行。如果 `RequestServerAsync()` 内部仍然进行了同步阻塞，那么协程同样会阻塞当前线程。

---

# 十三、线程安全问题

在游戏客户端开发中，多线程最难处理的问题之一就是线程安全。

## 13.1 数据竞争（Data Race）

假设两个线程同时对一个怪物造成伤害。

```cpp
int32 HP = 100;

// 线程A
HP -= 10;

// 线程B
HP -= 20;
```

从概念上，可以将减法拆分为：

```cpp
// 1. 读取数据
int32 Temp = HP;

// 2. 计算
Temp = Temp - Damage;

// 3. 写回内存
HP = Temp;
```

可能出现下面的交错执行过程。

| 执行顺序 | 线程 A | 线程 B | HP |
|---|---|---|---:|
| 1 | 读取 100 | | 100 |
| 2 | | 读取 100 | 100 |
| 3 | 计算 90 | | 100 |
| 4 | | 计算 80 | 100 |
| 5 | 写入 90 | | 90 |
| 6 | | 写入 80 | 80 |

期望结果是：

\[
100-10-20=70
\]

上述交错执行却可能得到 80。

这是为了便于理解而做的示意。严格按照 C++ 内存模型，这种未同步的非原子并发读写构成数据竞争，行为未定义，不能保证只会出现上述结果。[eel.is](https://eel.is/c%2B%2Bdraft/intro.races?utm_source=chatgpt.com)

---

## 13.2 互斥锁（Mutex）

UE5 可以使用 `FCriticalSection` 和 `FScopeLock`。

```cpp
// 临界区对象
FCriticalSection HealthMutex;

// 共享血量
int32 HP = 100;

void ApplyDamage(int32 Damage)
{
    // 加锁
    FScopeLock Lock(&HealthMutex);

    // 同一时刻只有一个持有该锁的线程
    // 可以进入这段受保护的逻辑
    HP -= Damage;

    // 离开作用域自动解锁
}
```

涉及同一个共享数据的其他并发访问，也必须遵守相同的同步规则。

### 常见同步工具

| 工具 | 中文名称 | 使用场景 |
|---|---|---|
| `FCriticalSection` | 临界区、互斥锁 | 保护共享数据 |
| `FScopeLock` | 作用域锁 | 自动加锁和解锁 |
| `FRWLock` | 读写锁 | 读多写少的数据 |
| `std::atomic` | 原子变量 | 计数器、标志位 |
| `FEvent` | 同步事件 | 线程间等待和通知 |
| `TQueue` | 队列 | 使用适当并发模式传递数据 |

---

## 13.3 原子操作（Atomic）

如果只是简单的计数操作，可以考虑原子变量。

```cpp
#include <atomic>

std::atomic<int32> HP{100};

void ApplyDamage(int32 Damage)
{
    // 原子减法
    HP.fetch_sub(Damage);
}
```

原子操作可以保证这个读、改、写操作作为一个不可分割的原子操作完成。

但复杂业务逻辑仍然可能需要其他同步机制。

例如：

```cpp
if (HP > 0)
{
    HP -= Damage;

    PlayHitAnimation();

    CheckDeath();
}
```

即使 HP 是原子变量，也没有保证整个逻辑的原子性，更无法让游戏对象和动画接口自动变得线程安全。

---

## 13.4 死锁（Deadlock）

两个线程互相等待对方持有的资源，导致无法继续执行。

```mermaid
flowchart LR
    A["线程 A"] -->|持有| B["锁 1"]
    B -->|线程 B 等待| C["线程 B"]
    C -->|持有| D["锁 2"]
    D -->|线程 A 等待| A
```

例如：

```cpp
// 线程A
Lock1.Lock();
Lock2.Lock();

// 线程B
Lock2.Lock();
Lock1.Lock();
```

当线程 A 拿到锁 1，线程 B 拿到锁 2，之后双方互相等待，就可能形成死锁。

常见解决方法：

- 统一加锁顺序。
- 减少嵌套锁。
- 缩小锁的作用范围。
- 避免持锁等待耗时任务。
- 优先采用数据快照和消息队列减少共享状态。

---

# 十四、单线程协程是否存在线程安全问题？

这是一个非常常见的面试陷阱。

如果所有协程都严格运行在同一个线程上，并且没有其他线程访问相关数据，就不会产生由多线程同时访问造成的 C++ 数据竞争。

但是仍然可能发生**逻辑竞争（Race Condition）**。

例如，角色有 100 点能量，每次技能消耗 80 点。

```cpp
int32 Energy = 100;

SkillTask CastSkill()
{
    // 检查能量是否足够
    if (Energy >= 80)
    {
        // 播放技能前摇，挂起协程
        co_await WaitSeconds(0.5f);

        // 扣除能量
        Energy -= 80;

        ReleaseSkill();
    }

    co_return;
}
```

假设连续调用两次该协程。

| 时间 | 协程 A | 协程 B | 能量 |
|---|---|---|---:|
| 0s | 检查通过，挂起 | | 100 |
| 0.1s | | 检查通过，挂起 | 100 |
| 0.5s | 扣除 80 | | 20 |
| 0.6s | | 扣除 80 | -60 |

整个过程完全可以发生在同一个游戏线程中。

解决方法之一是在挂起前完成资源预扣。

```cpp
SkillTask CastSkill()
{
    if (Energy < 80)
    {
        co_return;
    }

    // 在挂起前预扣资源
    Energy -= 80;

    co_await WaitSeconds(0.5f);

    ReleaseSkill();

    co_return;
}
```

实际项目还需要处理技能取消、资源返还、死亡、服务器校验等情况。

**协程挂起期间，外部世界依然在发生变化。**

挂起前成立的条件，恢复后可能已经不成立。

这一点在动作游戏技能系统中尤其重要。

---

# 十五、UE5 中的线程体系

结合 UE5 游戏客户端开发，需要重点掌握以下线程。

| 线程 | 中文名称 | 主要职责 | 重要程度 |
|---|---|---|---|
| Game Thread | 游戏线程 | Actor、Gameplay、输入、技能逻辑 | ★★★★★ |
| Render Thread | 渲染线程 | 场景渲染数据处理、组织渲染工作 | ★★★★★ |
| RHI Thread | 渲染硬件接口线程 | 底层图形 API 命令处理和提交 | ★★★★★ |
| Worker Thread | 工作线程 | 执行异步任务、并行计算 | ★★★★★ |
| Async Loading Thread | 异步加载线程 | 资源包异步加载相关工作 | ★★★★★ |
| Physics Thread | 物理线程 | Chaos 物理模拟相关工作 | ★★★★ |
| Audio Thread | 音频线程 | 音频逻辑相关工作 | ★★★ |

实际线程布局会受到 UE5 版本、平台和项目配置影响，部分工作也可能由任务系统中的工作线程执行。

```mermaid
flowchart TD
    A["Game Thread<br/>游戏线程"]

    A --> B["角色与战斗逻辑"]
    A --> C["提交异步计算任务"]
    A --> D["提交渲染数据"]
    A --> E["发起异步加载"]

    C --> F["Worker Threads<br/>AI、动画、数据计算"]
    F -->|计算结果| A

    D --> G["Render Thread<br/>渲染线程"]
    G --> H["RHI Thread<br/>图形接口线程"]
    H --> I["GPU"]

    E --> J["异步加载系统"]
    J -->|加载完成通知| A
```

---

# 十六、UE5 中如何使用多线程？

## 16.1 AsyncTask

常见用法是将计算任务提交给工作线程，然后将计算结果提交回游戏线程。

```cpp
#include "Async/Async.h"

void AMyCharacter::CalculateAsync()
{
    // 游戏线程中先获取数据快照
    const FVector StartPosition = GetActorLocation();

    // 使用弱引用，避免异步执行期间角色已经销毁
    TWeakObjectPtr<AMyCharacter> WeakThis(this);

    // 提交到工作线程
    AsyncTask(
        ENamedThreads::AnyBackgroundThreadNormalTask,
        [WeakThis, StartPosition]()
        {
            // 工作线程中只处理独立的数值数据
            const FVector Result =
                StartPosition + FVector(100, 0, 0);

            // 将结果提交回游戏线程
            AsyncTask(
                ENamedThreads::GameThread,
                [WeakThis, Result]()
                {
                    // 检查角色是否仍然有效
                    if (AMyCharacter* Character = WeakThis.Get())
                    {
                        Character->SetActorLocation(Result);
                    }
                }
            );
        }
    );
}
```

这里的计算非常简单，仅用于展示线程切换流程。实际开发中没有必要为一次简单的向量加法创建异步任务，还需要防止旧的异步结果覆盖角色的新位置。

### 为什么需要切回游戏线程？

因为 UE5 中大量 Gameplay 接口和 UObject 操作具有游戏线程访问要求。

例如，通常应在游戏线程执行：

```cpp
SetActorLocation();

SpawnActor();

Destroy();

PlayAnimMontage();

ApplyDamage();
```

随意在工作线程访问 Actor、组件及其可变数据，可能导致：

- 数据竞争
- UObject 生命周期问题
- 访问已经销毁的对象
- 游戏线程断言
- 偶发崩溃

Epic 的多线程渲染文档也通过跨线程访问 Actor 数据的例子说明了此类风险。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/threaded-rendering-in-unreal-engine?utm_source=chatgpt.com)

推荐工作流程：

**游戏线程采集数据快照 → 工作线程计算 → 游戏线程校验并应用结果。**

---

## 16.2 UE::Tasks

UE5 提供的任务系统。

```cpp
#include "Tasks/Task.h"

void StartCalculation()
{
    UE::Tasks::FTask Task = UE::Tasks::Launch(
        UE_SOURCE_LOCATION,
        []()
        {
            // 执行独立的计算任务
            CalculateAIData();
        }
    );
}
```

带有返回值的任务：

```cpp
UE::Tasks::TTask<int32> Task =
    UE::Tasks::Launch(
        UE_SOURCE_LOCATION,
        []()
        {
            int32 Result = 0;

            for (int32 i = 0; i < 10000; ++i)
            {
                Result += i;
            }

            return Result;
        }
    );
```

任务系统还支持：

- 任务依赖（Prerequisites）
- 任务优先级（Priority）
- 嵌套任务（Nested Tasks）
- 任务完成事件
- 返回值管理

例如，一个怪物 AI 系统可以拆分为：

```mermaid
flowchart TD
    A["采集怪物与玩家数据"]

    A --> B["计算目标距离"]
    A --> C["计算威胁值"]
    A --> D["计算攻击方向"]

    B --> E["选择最优攻击目标"]
    C --> E
    D --> E

    E --> F["游戏线程应用决策"]
```

这些任务可以根据依赖关系进行调度。

需要注意，如果提交异步任务后立即调用等待接口，游戏线程依然可能因等待任务完成而延迟，失去大量并行收益。

---

## 16.3 ParallelFor

适合处理大量彼此独立、计算过程相似的数据。

例如计算 10000 个怪物和玩家之间的距离。

```cpp
#include "Async/ParallelFor.h"

void CalculateDistances(
    const TArray<FVector>& MonsterPositions,
    const FVector& PlayerPosition,
    TArray<double>& OutDistances)
{
    const int32 Count = MonsterPositions.Num();

    // 提前分配结果数组
    OutDistances.SetNumUninitialized(Count);

    ParallelFor(Count, [&](int32 Index)
    {
        // 不同任务只写入各自负责的下标
        OutDistances[Index] =
            FVector::DistSquared(
                MonsterPositions[Index],
                PlayerPosition
            );
    });
}
```

注意事项：

- 输入数据在并行计算期间不能被其他代码修改。
- 提前分配好输出数组。
- 避免多个线程同时调用 `TArray::Add()`。
- 每个任务尽量写入独立的内存区域。
- 避免直接在循环中读取可变 Actor 数据。

**普通 `ParallelFor` 会在返回前完成所有迭代，因此它属于并行计算接口，调用者仍然需要等待整体计算完成。**

这是面试中很容易被追问的知识点。

---

## 16.4 UE5 常用多线程方案对比

| 方案 | 用途 | 典型应用 |
|---|---|---|
| `AsyncTask` | 提交任务到指定类型的线程 | 切回游戏线程 |
| `Async` | 异步执行并返回 Future | 获取异步计算结果 |
| `UE::Tasks` | 任务调度与依赖管理 | 大型并行计算 |
| `ParallelFor` | 并行遍历数据 | 大规模怪物、数学计算 |
| `FRunnable` | 自定义线程执行逻辑 | 长期运行的专用工作 |
| `FRunnableThread` | 创建和管理线程 | 自定义后台线程 |
| `FQueuedThreadPool` | 线程池 | 管理可排队工作任务 |

---

# 十七、UE5 中如何实现类似协程的功能？

UE5 中有多种机制可以实现跨帧等待和异步流程。

| 机制 | 中文名称 | 是否等同于 C++20 协程 |
|---|---|---|
| TimerManager | 定时器管理器 | 否 |
| 蓝图 Delay | 延迟节点 | 否 |
| Latent Action | 潜在动作、延迟执行动作 | 否 |
| GAS AbilityTask | 技能异步任务 | 否 |
| C++20 Coroutine | C++ 原生协程机制 | 是 |
| 第三方协程框架 | 封装协程调度和等待 | 取决于实现 |

它们在业务层都能实现一定程度的暂停、等待和后续执行。

---

## 17.1 TimerManager（定时器）

例如 0.5 秒后造成伤害。

```cpp
// 成员变量
FTimerHandle AttackTimerHandle;
```

```cpp
void AMyCharacter::StartAttack()
{
    // 播放攻击动画
    PlayAttackAnimation();

    // 0.5秒后执行攻击判定
    GetWorldTimerManager().SetTimer(
        AttackTimerHandle,
        this,
        &AMyCharacter::CheckAttackHit,
        0.5f,
        false // 不循环
    );
}

void AMyCharacter::CheckAttackHit()
{
    // 执行攻击检测
    PerformAttackTrace();
}
```

取消定时器：

```cpp
GetWorldTimerManager().ClearTimer(
    AttackTimerHandle
);
```

其基本原理是保存定时器信息，在游戏世界推进时检查到期条件，之后调用对应的函数。

Gameplay Timer 的管理接口具有游戏线程要求。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/gameplay-timers-in-unreal-engine?utm_source=chatgpt.com)

定时器不会为每一个等待操作创建独立的操作系统线程。

---

## 17.2 蓝图 Delay 的底层原理

蓝图中的：

```text
Event BeginPlay
    → Delay(2.0)
    → Print String
```

其底层涉及：

- `FLatentActionManager`
- `FPendingLatentAction`
- `FDelayAction`
- `FLatentActionInfo`

`FDelayAction` 继承自 `FPendingLatentAction`，负责倒计时，并在剩余时间耗尽时触发后续执行。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/FDelayAction?utm_source=chatgpt.com)

可以近似理解为以下代码：

```cpp
// 简化原理代码
class FDelayAction : public FPendingLatentAction
{
public:

    // 剩余等待时间
    float TimeRemaining;

    virtual void UpdateOperation(
        FLatentResponse& Response) override
    {
        // 减去经过的游戏时间
        TimeRemaining -= Response.ElapsedTime();

        // 到达目标时间后完成等待，
        // 并触发蓝图后续执行引脚
        Response.FinishAndTriggerIf(
            TimeRemaining <= 0.0f,
            ExecutionFunction,
            OutputLink,
            CallbackTarget
        );
    }
};
```

流程如下：

```mermaid
flowchart TD
    A["蓝图执行到 Delay"]

    A --> B["创建或查找 FDelayAction"]
    B --> C["交给 LatentActionManager 管理"]
    C --> D["当前蓝图执行流程暂停"]

    D --> E["后续帧更新剩余时间"]
    E --> F{"剩余时间是否小于等于0？"}

    F -->|否| E
    F -->|是| G["触发蓝图后续执行引脚"]
    G --> H["移除已完成动作"]
```

所以蓝图 Delay：

- 不需要创建新线程。
- 不需要让游戏线程休眠。
- 可以跨帧等待。
- 通过 Latent Action 机制继续执行后续逻辑。
- 具有类似协程的使用效果。

---

## 17.3 GAS 中的 AbilityTask

在 UE5 动作游戏开发中，这是非常值得掌握的内容。

例如一个技能需要：

1. 等待角色蓄力。
2. 等待玩家松开按键。
3. 等待攻击动画事件。
4. 等待攻击动作结束。
5. 结束技能。

GAS 提供了大量 AbilityTask。

| AbilityTask | 作用 |
|---|---|
| `WaitDelay` | 等待指定时间 |
| `WaitInputPress` | 等待按键按下 |
| `WaitInputRelease` | 等待按键松开 |
| `WaitGameplayEvent` | 等待 Gameplay 事件 |
| `WaitGameplayTagAdded` | 等待 Tag 添加 |
| `WaitGameplayTagRemoved` | 等待 Tag 移除 |
| `PlayMontageAndWait` | 播放蒙太奇并等待相关结束事件 |
| `WaitTargetData` | 等待目标数据 |

例如：

```cpp
#include "Abilities/Tasks/AbilityTask_WaitDelay.h"

void UGA_Attack::StartCharge()
{
    // 创建等待任务
    UAbilityTask_WaitDelay* Task =
        UAbilityTask_WaitDelay::WaitDelay(
            this,
            0.5f
        );

    // 注册等待完成回调
    Task->OnFinish.AddDynamic(
        this,
        &UGA_Attack::OnChargeFinished
    );

    // 激活任务
    Task->ReadyForActivation();
}

// 对应声明需要标记 UFUNCTION()
void UGA_Attack::OnChargeFinished()
{
    // 蓄力完成
    ReleaseAttack();
}
```

Epic 对 `WaitDelay` 的定义也是等待指定时间，功能上与普通 Delay 节点相同。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/Abilities/Tasks/UAbilityTask_WaitDelay/WaitDelay?application_version=5.5\&utm_source=chatgpt.com)

AbilityTask 通常通过任务对象、委托、事件及生命周期管理实现异步流程。

它与 `UE::Tasks` 虽然都包含 Task 这个单词，但是用途有明显区别。

| Gameplay AbilityTask | UE::Tasks |
|---|---|
| 技能流程管理 | CPU 任务调度 |
| 等待输入、动画、Tag 等 | 并行计算、任务依赖 |
| 通常与技能生命周期绑定 | 与计算任务生命周期相关 |
| 通常在游戏线程处理 Gameplay 事件 | 可以使用工作线程 |
| 强调异步业务流程 | 强调异步和并行执行 |

---

# 十八、动作游戏中线程和协程如何结合？

以鸣潮类动作游戏的战斗系统为例，以下是一种可行的工程设计。

假设角色释放一个大范围技能，需要执行：

- 播放技能动画
- 等待攻击窗口
- 计算范围内的敌人
- 计算目标距离和夹角
- 进行碰撞检测
- 造成伤害
- 播放受击动画
- 等待技能结束

可以将不同类型的任务分配给适合的机制。

| 功能 | 推荐方案 |
|---|---|
| 技能生命周期 | GAS Ability |
| 等待技能输入 | AbilityTask |
| 等待攻击窗口 | AnimNotify 或战斗时间轴事件 |
| 大量目标距离计算 | Worker Thread / ParallelFor |
| 大量目标夹角计算 | UE::Tasks |
| 碰撞查询 | 游戏线程或引擎支持的异步查询 |
| 最终伤害结算 | 权威 Gameplay 逻辑 |
| 播放技能特效 | 游戏线程提交相关操作 |
| 等待动作结束 | AbilityTask |
| 技能取消 | GAS 生命周期管理 |

```mermaid
sequenceDiagram
    participant G as 游戏线程
    participant A as GAS技能流程
    participant W as 工作线程

    G->>A: 激活技能
    A->>G: 播放技能动画
    A->>A: 等待攻击窗口

    G->>G: 更新其他角色和游戏逻辑

    G->>A: 收到攻击事件
    A->>G: 获取候选目标数据快照
    G->>W: 提交批量目标计算

    W->>W: 距离、角度、优先级计算

    W-->>G: 返回计算结果
    G->>G: 校验目标与技能状态
    G->>G: 命中确认与伤害结算

    G->>A: 通知攻击完成
    A->>A: 等待收招结束
    A-->>G: EndAbility
```

实际项目需要保证后台任务及时完成。对于必须在当前攻击窗口完成的判定，需要设计明确的完成期限，必要时在游戏线程直接计算或使用有完成屏障的并行方案。

另外，攻击判定窗口通常应与动画事件或明确的战斗时间轴关联，避免直接写死等待 0.5 秒，否则动画变速、受击打断、卡肉等情况可能导致技能表现与判定错位。

---

# 十九、线程和协程高频面试题及答案

## 1. 线程和协程有什么区别？★★★★★

**参考回答：**

线程是操作系统进行 CPU 调度的基本单位，拥有独立的调用栈和执行上下文，通常采用抢占式调度，可以借助多个 CPU 核心实现真正的并行计算。

协程是一种支持暂停和恢复的执行机制，通常采用协作式调度。以 C++20 为例，编译器会将协程转换为状态机，通过协程帧保存恢复位置和跨挂起点存活的局部变量。

线程适合进行并行计算，协程适合处理异步等待和跨帧业务流程，两者可以结合使用。

---

## 2. 协程为什么比线程轻量？★★★★★

主要有四个原因：

1. 同线程协程切换通常不需要操作系统介入调度。
2. 无栈协程不需要独立的完整线程调用栈。
3. 只需要保存恢复执行所需的状态。
4. 创建和销毁通常比操作系统线程更加简单。

具体性能取决于协程实现、内存分配策略和调度方式。

---

## 3. 协程能否利用多核 CPU？★★★★★

可以，但需要底层存在多个线程。

假设 1000 个协程全部运行在同一个游戏线程上，那么同一时刻只能有一个协程在该线程上执行。

如果协程调度器将不同协程分配给多个工作线程，就可以实现多核并行。

协程本身不会自动创建新的 CPU 执行资源。

---

## 4. 协程是否一定运行在主线程？★★★★★

不一定。

取决于协程的调度器和恢复机制。

例如：

```cpp
// 自定义协程框架示意

co_await SwitchToWorkerThread();

// 在工作线程计算
CalculateData();

co_await SwitchToGameThread();

// 回到游戏线程操作角色
UpdateCharacter();
```

C++20 协程允许在符合相关线程和同步要求的情况下，由不同线程恢复。

因此不能默认 `co_await` 之后一定回到原来的线程。

---

## 5. 协程为什么不会阻塞主线程？★★★★★

因为采用非阻塞等待时，协程在挂起点保存执行状态，然后将执行权交还给调用者或调度器。

游戏线程可以继续执行其他逻辑，等待条件满足后再恢复协程。

但是如果协程中执行了大量计算、同步文件读取、`Sleep()` 或长时间等待锁，仍然可能阻塞游戏线程。

---

## 6. 协程中的局部变量保存在哪里？★★★★★

对于 C++20 无栈协程，跨挂起点仍然需要使用的局部变量通常保存在协程帧中。

协程帧通常通过动态内存分配获得，也可能由编译器优化掉独立的内存分配。

不需要跨挂起点存活的变量，仍然可以使用寄存器或当前线程的普通调用栈。

还需要注意，协程保存引用参数时，并不会自动延长被引用对象的生命周期。

---

## 7. 协程和异步有什么区别？★★★★★

异步（Asynchronous）描述的是任务发起与任务完成之间的执行关系。

协程描述的是程序如何暂停和恢复执行。

异步可以通过多种方式实现：

- 回调函数
- Future / Promise
- 委托
- 事件
- 协程
- 消息队列

协程是一种组织异步代码的手段，也可以用于生成器等与异步 IO 无关的场景。

---

## 8. Sleep 和协程 Wait 有什么区别？★★★★★

| 对比项 | Sleep | 非阻塞协程 Wait |
|---|---|---|
| 暂停对象 | 当前线程 | 当前协程 |
| 当前线程能否处理其他任务 | 不能 | 可以 |
| 是否保存执行状态 | 线程上下文 | 协程状态 |
| 是否适合游戏线程等待 | 通常不适合 | 适合 |
| 是否自动创建新线程 | 否 | 否 |

---

## 9. 为什么不能为每个怪物创建一个线程？★★★★★

因为操作系统线程的创建、销毁、独立栈、上下文切换和调度都有开销。

当线程数量远超 CPU 核心的有效并行处理能力时，可能出现严重的调度竞争和缓存失效问题。

更合理的方式是：

- 使用线程池。
- 对怪物进行分组。
- 使用 `ParallelFor` 批量计算。
- 使用 `UE::Tasks` 管理任务依赖。
- 根据距离和重要性降低 AI 更新频率。
- 对非紧急逻辑采用分帧处理。

---

## 10. UE5 中能否在工作线程直接操作 UObject？★★★★★

通常不能随意操作。

大量 UObject、Actor 和 Gameplay 接口具有游戏线程访问要求，直接跨线程操作可能产生数据竞争和生命周期问题。

推荐使用以下流程：

1. 游戏线程提取所需数据。
2. 工作线程处理独立数据。
3. 将计算结果提交回游戏线程。
4. 检查对象有效性和数据版本。
5. 应用计算结果。

只有明确支持线程安全的引擎接口和数据结构，才能按照其约定在工作线程访问。

---

## 11. 协程暂停期间对象被销毁怎么办？★★★★★

例如角色释放技能：

```cpp
co_await WaitSeconds(2.0f);

// 两秒后角色可能已经死亡或被销毁
Character->ApplyDamage();
```

需要考虑：

- 使用弱引用跟踪对象。
- 在协程恢复后检查对象有效性。
- 在对象销毁时取消相关等待。
- 将协程生命周期与技能生命周期绑定。
- 防止过期协程继续操作新一轮技能。
- 防止协程帧销毁后仍被定时器恢复。

在 UE5 中，通常还需要正确处理 `EndPlay`、`EndAbility` 和技能取消等生命周期事件。

---

## 12. 多线程一定比单线程快吗？★★★★★

不一定。

多线程存在额外成本：

- 任务创建
- 任务分发
- 线程同步
- 锁竞争
- 上下文切换
- Cache Miss（缓存未命中）
- False Sharing（伪共享）
- 等待其他任务完成

如果一个任务本身只需要极少的计算时间，提交任务和同步结果的成本可能超过并行计算带来的收益。

实际项目应使用 Unreal Insights 分析 Game Thread、Worker Thread 的执行时间、任务依赖和等待情况，再决定是否进行并行化。

---

# 二十、最终总结

对于 UE5 动作游戏客户端开发，建议重点记住以下内容。

| 遇到的问题 | 优先考虑的技术 |
|---|---|
| 需要同时利用多个 CPU 核心 | 多线程 |
| 需要管理大量计算任务 | 线程池、UE::Tasks |
| 需要并行遍历大量数据 | ParallelFor |
| 需要等待 0.5 秒 | TimerManager、协程 |
| 需要等待玩家输入 | AbilityTask、事件 |
| 需要等待动画结束 | Montage 委托、AbilityTask |
| 需要组织复杂跨帧技能流程 | 协程、GAS、状态机 |
| 需要减少单帧计算压力 | 分帧处理、并行计算 |
| 需要等待网络返回 | 异步 IO、协程 |
| 需要长期运行独立服务 | 专用线程、FRunnable |
| 需要保证共享数据安全 | 锁、原子操作、数据隔离 |

**最后用四句话概括：**

- **线程解决的是代码由谁执行，以及如何利用 CPU 并行计算的问题。**
- **协程解决的是代码如何暂停、等待和恢复执行的问题。**
- **线程池解决的是如何复用线程、控制并发数量的问题。**
- **任务系统解决的是如何拆分、调度任务以及管理任务依赖的问题。**

在大型 UE5 动作游戏中，通常会将这几种技术结合使用，通过多线程提高计算吞吐量，通过协程或类似机制管理战斗流程，再通过任务系统统一调度计算工作。
