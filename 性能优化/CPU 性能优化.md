# **CPU 性能优化详解（结合 UE5 游戏客户端）**

对于 UE5 动作类游戏，例如鸣潮这类开放世界动作游戏，CPU 优化不仅仅是减少代码执行时间，还涉及角色战斗、AI、动画、物理碰撞、场景管理、UI、渲染提交、资源加载、内存管理以及多线程调度等多个模块。

CPU 优化的核心目标可以归纳为：

- **减少计算量**：避免执行不必要的逻辑。
- **降低执行频率**：不需要每帧执行的逻辑降低更新频率。
- **提高执行效率**：优化算法、数据结构、CPU Cache 命中率。
- **提高并行能力**：利用多线程、任务系统分摊计算压力。
- **减少等待时间**：减少锁竞争、同步等待、阻塞式 IO。
- **降低帧时间波动**：避免 GC、资源加载等导致的瞬间卡顿。

# **一、CPU 性能优化的核心知识点**

以下主要保留游戏开发中常用、高频以及面试常问的内容。

|优化方向|核心优化技术|重要程度|
|---|---|---|
|游戏逻辑|Tick 优化、事件驱动、分帧更新|★★★★★|
|算法优化|时间复杂度、空间划分、减少重复计算|★★★★★|
|内存访问|CPU Cache、内存连续性、数据局部性|★★★★★|
|多线程|任务系统、并行计算、锁竞争优化|★★★★★|
|渲染提交|Draw Call、实例化、渲染线程优化|★★★★★|
|内存管理|对象池、减少内存分配、GC 优化|★★★★★|
|动画系统|动画 LOD、URO、多线程动画|★★★★★|
|物理系统|碰撞过滤、Broad Phase、查询优化|★★★★★|
|AI 系统|AI LOD、行为树、寻路优化|★★★★|
|资源管理|异步加载、预加载、分帧初始化|★★★★★|
|UI 系统|Slate、UMG、失效缓存、减少重建|★★★★|
|指令执行|SIMD、分支预测、编译器优化|★★★★|
|性能分析|Unreal Insights、Stat 命令|★★★★★|

# **二、CPU 性能瓶颈的基本原理**

## **1. FPS 与帧时间**

游戏是否流畅，主要取决于每一帧的执行时间（Frame Time）。

$$
FPS \approx \frac{1000}{FrameTime(ms)}
$$

|目标帧率|每帧时间预算|
|---|---|
|30 FPS|33.33 ms|
|60 FPS|16.67 ms|
|90 FPS|11.11 ms|
|120 FPS|8.33 ms|
|144 FPS|6.94 ms|
|240 FPS|4.17 ms|

例如，要让游戏稳定运行在 60 FPS，通常需要将关键流水线阶段的帧时间控制在 16.67 ms 以内，并预留一定性能余量。

## **2. UE 中的主要线程**

<img width="740" height="752" alt="image" src="https://github.com/user-attachments/assets/8cffe7a4-a1c2-40ec-9cf6-e9367e0d0342" />

|线程|主要职责|
|---|---|
|Game Thread（游戏线程）|Actor Tick、战斗逻辑、输入、玩法逻辑、部分 AI 和 UI|
|Render Thread（渲染线程）|场景渲染数据处理、可见性相关工作、渲染命令构建|
|RHI Thread（渲染硬件接口线程）|处理底层图形命令，与图形 API 交互|
|Worker Thread（工作线程）|动画、物理、任务系统等并行计算|
|Async Loading Thread（异步加载线程）|支持异步包加载及相关资源处理|
|Audio Thread（音频线程）|音频相关任务处理|

## **3. 如何判断 CPU 瓶颈还是 GPU 瓶颈？**

UE 中可以使用：

```
stat unit
```

假设得到以下数据：

<img width="744" height="457" alt="image" src="https://github.com/user-attachments/assets/ae103523-4075-42db-999d-23c9d0b9f314" />

此时应该优先排查 Game Thread，而不是降低阴影质量、纹理分辨率等主要影响 GPU 的设置。

由于 CPU 和 GPU 可以流水线并行工作，理想情况下：

$$
T_{Frame}\approx \max(T_{Game},T_{Render},T_{RHI},T_{GPU})
$$

注意，这只是简化估算，实际还受到线程同步、任务依赖、帧率限制、垂直同步等因素影响。

**各线程的执行时间不能直接相加作为最终帧时间，也不能仅凭 CPU 总使用率判断是否存在 CPU 瓶颈。**

# **三、Tick 优化（游戏逻辑优化）**

Tick 优化是 UE 游戏客户端 CPU 优化中最常见的手段之一。

## **1. 减少不必要的 Tick**

假设场景中存在 1000 个 Actor，每个 Actor 都在 Tick 中执行逻辑，那么在 60 FPS 下，每秒就会产生 60000 次 Actor Tick 调用。

即使每个 Tick 执行的逻辑非常简单，也会产生任务调度、函数调用、对象访问等开销。

**优化前：**

```
void AEnemy::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    CheckPlayerDistance();   // 检测玩家距离
    CheckHealth();           // 检测生命值
    CheckSkillCooldown();    // 检测技能冷却
    CheckEnemyState();       // 检测敌人状态
}
```

实际上，生命值、敌人状态发生变化时才需要处理，没必要每帧检查。

**优化后：**

```
AEnemy::AEnemy()
{
    // 禁止 Actor 注册常规 Tick
    PrimaryActorTick.bCanEverTick = false;
}
```

如果 Actor 确实需要 Tick，但只在特定情况下使用：

```
// 进入战斗时开启 Tick
SetActorTickEnabled(true);

// 脱离战斗时关闭 Tick
SetActorTickEnabled(false);
```

注意：关闭 Actor 的 Tick 并不代表其所有 Component 的 Tick 都会关闭，组件拥有独立的 Tick 配置。

## **2. 事件驱动（Event Driven）**

事件驱动指的是数据或者状态发生变化时，才通知相关模块进行处理。

<img width="744" height="457" alt="image" src="https://github.com/user-attachments/assets/54816afe-da31-417e-9459-270dab57b262" />

UE 中常用 Delegate（委托）实现事件驱动：

```
// 声明生命值变化委托
DECLARE_MULTICAST_DELEGATE_OneParam(
    FOnHealthChanged, float
);

FOnHealthChanged OnHealthChanged;

void AMyCharacter::SetHealth(float NewHealth)
{
    if (Health != NewHealth)
    {
        Health = NewHealth;

        // 通知 UI、战斗状态等监听模块
        OnHealthChanged.Broadcast(Health);
    }
}
```

在 GAS 中，也可以使用 Attribute 变化委托监听生命值、攻击力、体力等属性变化。

适合事件驱动的逻辑：

|功能|优化方案|
|---|---|
|血条刷新|生命值变化事件|
|背包更新|道具增删事件|
|Buff 状态|GameplayEffect 添加、移除事件|
|技能冷却结束|Timer、GameplayEffect 相关事件|
|敌人死亡|死亡事件|
|任务进度|任务目标完成事件|

## **3. 降低 Tick 更新频率**

不是所有逻辑都需要每秒执行 60 次。

```
// 每隔约 0.2 秒执行一次 Tick
PrimaryActorTick.TickInterval = 0.2f;
```

或者使用 Timer（定时器）：

```
GetWorldTimerManager().SetTimer(
    DetectionTimer,
    this,
    &AEnemy::CheckPlayerDistance,
    0.2f,    // 检测间隔
    true     // 循环执行
);
```

不同系统可以采用不同更新频率：

|模块|示例更新频率|
|---|---|
|玩家输入|每帧|
|玩家移动|每帧或固定逻辑步|
|关键攻击检测|攻击有效期间高频更新|
|近距离敌人决策|10～30 Hz|
|远距离敌人决策|1～5 Hz|
|非关键环境检测|2～5 Hz|
|自动存档|数十秒或按事件触发|

以上是示例配置，不是 UE 的默认频率。

Timer 也有管理和回调开销，并且通常由游戏线程处理，并不是一个 Timer 就创建一个线程。

## **4. 分帧更新（Time Slicing）**

假设有 1000 个 NPC，每个 NPC 的检测逻辑消耗 0.01 ms。

如果同时执行检测，一帧就需要 10 ms。可以将这些 NPC 分组，在不同帧执行。

<img width="738" height="598" alt="image" src="https://github.com/user-attachments/assets/f4dfb0de-2765-4a17-a120-f151d0d8a827" />

示例代码：

```
void UEnemyManager::TickEnemies()
{
    constexpr int32 BatchSize = 200;

    // 简化示例：假设遍历期间数组不发生增删
    const int32 End = FMath::Min(
        CurrentIndex + BatchSize,
        Enemies.Num()
    );

    // 每帧只处理一批敌人
    for (int32 i = CurrentIndex; i < End; ++i)
    {
        Enemies[i]->UpdateDetection();
    }

    CurrentIndex = End;

    if (CurrentIndex >= Enemies.Num())
    {
        CurrentIndex = 0;
    }
}
```

更高级的做法不是限制每帧处理数量，而是限制每帧消耗的时间，即 Time Budget（时间预算）。

例如给 NPC 检测系统每帧分配 1 ms，超过预算的任务延迟到下一帧。

**分帧的主要作用是降低单帧峰值，代价是增加逻辑更新延迟，并不必然减少完成一次全部任务所需要的计算量。**

# **四、算法与数据结构优化**

算法优化通常比单纯的代码级优化收益更大。

## **1. 降低时间复杂度**

<img width="737" height="453" alt="image" src="https://github.com/user-attachments/assets/9f35ffbe-6f89-41a6-8a47-c2dbc8659073" />

例如碰撞检测、AOE 范围检测、敌人索敌等功能，如果采用暴力遍历，在对象数量增加后，CPU 开销可能迅速增长。

假设 1000 个角色需要进行两两检测：

$$
C_{1000}^{2}=499500
$$

优化的关键是通过空间划分减少候选对象数量，而不是优化每一次碰撞检测的代码。

## **2. 空间划分（Spatial Partitioning）**

<img width="760" height="421" alt="image" src="https://github.com/user-attachments/assets/adaf7c9f-c933-4dfc-b984-951983f2d656" />

常用空间划分算法：

|算法|中文名称|适用场景|
|---|---|---|
|Spatial Grid|空间网格|NPC 索敌、范围查询|
|Spatial Hash|空间哈希|大量动态单位|
|Quadtree|四叉树|地面场景、二维空间|
|Octree|八叉树|三维场景管理|
|BVH|层次包围盒|碰撞查询、场景剔除|
|Dynamic AABB Tree|动态 AABB 树|动态物体碰撞检测|

这些算法的核心都是快速排除不可能命中的对象，减少后续精确检测。

## **3. 选择合适的数据结构**

|数据结构|特点|使用场景|
|---|---|---|
|TArray|元素连续存储，遍历效率高|大量对象顺序更新|
|TMap|哈希查找，平均 O(1)|根据 ID 查询对象|
|TSet|哈希集合|去重、快速成员判断|
|BitSet / Bitmask|位运算、存储紧凑|状态标记、集合过滤|
|Heap|堆结构|优先级队列、任务调度|

例如，每帧遍历一万个元素时，TArray 通常比链表更容易利用 CPU Cache。

但是 TArray 的中间插入、删除可能需要移动大量元素，而 TMap 的平均 O(1) 查询也不意味着它一定比小型数组的线性查找更快。

## **4. 减少不必要的数学运算**

例如判断两个角色是否在攻击范围内。

优化前：

```
float Distance = FVector::Dist(A, B);

if (Distance < AttackRange)
{
    Attack();
}
```

`Dist()` 需要计算平方根。

优化后：

```
// 使用距离平方进行比较，避免开平方
const double DistanceSq = FVector::DistSquared(A, B);

if (DistanceSq < FMath::Square(AttackRange))
{
    Attack();
}
```

类似的优化还有：

|原操作|优化方式|
|---|---|
|计算两个向量的夹角|使用点积与预计算的余弦阈值比较|
|每帧查找相同组件|缓存有效组件引用|
|每帧重复计算配置参数|初始化时预计算|
|大量字符串比较|使用 FName、枚举或整数 ID|
|重复查找全场景 Actor|使用注册表或局部空间查询|

这些属于局部优化，应该优先应用于性能热点，而不是盲目修改所有代码。

# **五、CPU Cache 优化（高频底层面试题）**

CPU 优化中非常重要的一点是：**CPU 不一定慢在计算，而可能慢在等待数据。**

## **1. CPU 的多级缓存**

<img width="740" height="585" alt="image" src="https://github.com/user-attachments/assets/55256f2a-4618-4bee-994f-4ab652d33db4" />

CPU 通常不会每次都直接从主内存读取数据，而是先检查缓存。

|存储层级|典型访问延迟（仅供理解）|
|---|---|
|L1 Cache|约 1 ns|
|L2 Cache|约 3～5 ns|
|L3 Cache|约 10～30 ns|
|RAM|约 60～150 ns|

如果 CPU 频繁发生 Cache Miss（缓存未命中），就可能花费大量时间等待下一级缓存或主内存返回数据。

## **2. Cache Line（缓存行）**

CPU 通常以 Cache Line 为单位加载缓存数据，而不是只加载单个变量。

现代桌面 CPU 常见的 Cache Line 大小为 64 字节。

<img width="737" height="308" alt="image" src="https://github.com/user-attachments/assets/1256d9e0-41af-4a8c-93b9-6b354138d3b4" />

假设数组起始地址与缓存行对齐，读取 `Array[0]` 时，相邻的 15 个 int 也可以随缓存行一起加载。

所以：

```
// 顺序访问，通常具有良好的空间局部性
for (int32 i = 0; i < Count; ++i)
{
    Sum += Array[i];
}
```

通常比随机访问更高效：

```
// 随机访问，容易产生 Cache Miss
for (int32 i = 0; i < Count; ++i)
{
    Sum += Array[RandomIndices[i]];
}
```

## **3. 空间局部性与时间局部性**

- **Spatial Locality（空间局部性）**：访问某个地址后，附近地址很可能也会被访问。
- **Temporal Locality（时间局部性）**：刚访问过的数据，短时间内很可能再次被访问。

例如连续遍历敌人位置是利用空间局部性，短时间内多次使用相同配置数据是利用时间局部性。

## **4. AoS 与 SoA**

这是游戏引擎、ECS、CPU Cache 优化中非常常见的面试问题。

### **AoS（Array of Structures，结构体数组）**

```
struct FEnemyData
{
    FVector Position;
    FVector Velocity;

    float Health;
    float Attack;
    float Defense;
};

TArray<FEnemyData> Enemies;
```

内存按照敌人为单位组织。

### **SoA（Structure of Arrays，数组结构体）**

```
struct FEnemyData
{
    TArray<FVector> Positions;
    TArray<FVector> Velocities;

    TArray<float> Healths;
    TArray<float> Attacks;
    TArray<float> Defenses;
};
```

内存按照属性为单位组织。

<img width="742" height="586" alt="image" src="https://github.com/user-attachments/assets/05dbfe3a-c5c1-49c2-8963-cc2925ac4a97" />

假设现在要更新 10000 个敌人的位置，但是完全不需要血量、攻击力等信息。

AoS 会更容易将暂时不需要的属性一并加载到缓存中，而 SoA 可以集中读取位置和速度数据。

|对比项|AoS|SoA|
|---|---|---|
|单个对象的完整访问|更方便|需要访问多个数组|
|批量处理相同属性|相对较弱|通常更高效|
|Cache 利用率|取决于访问模式|适合批量计算|
|SIMD 向量化|相对困难|通常更容易|
|代码维护|较直观|管理复杂度较高|

UE 的 Mass Entity（海量实体框架）也体现了类似的数据导向设计思想，将数据分片组织在 Chunk（数据块）中，方便批量处理。

## **5. 减少 Pointer Chasing（指针追逐）**

```
TArray<AEnemy*> Enemies;
```

需要注意，这个 TArray 中连续存储的是指针，而不是 AEnemy 对象本身。

```
for (AEnemy* Enemy : Enemies)
{
    Enemy->Update();
}
```

每个 Enemy 对象可能位于内存中的不同位置，访问对象时容易发生缓存未命中。

对于大量 NPC、子弹、伤害数字等高数量对象，可以考虑将高频计算数据单独集中存储：

```
TArray<FVector> Positions;
TArray<FVector> Velocities;
```

这种思想称为 DOD（Data-Oriented Design，数据导向设计）。

OOP（面向对象编程）关注对象如何组织，DOD 则更加关注 CPU 如何高效访问和处理数据。

# **六、多线程与任务系统优化**

多线程的核心是将可以独立执行的计算任务分配给多个 CPU 核心，从而缩短关键路径的执行时间。

## **1. 串行执行与并行执行**

<img width="739" height="626" alt="image" src="https://github.com/user-attachments/assets/2a1d53e2-06b2-4560-bb5e-31687f055050" />

## **2. UE 常见的多线程方案**

|技术|作用|
|---|---|
|FRunnable|实现独立线程及长期运行任务|
|FQueuedThreadPool|线程池，复用已有线程|
|Async / AsyncTask|异步执行任务或切换执行线程|
|TaskGraph|基于任务依赖的任务调度|
|UE::Tasks|UE5 任务系统|
|ParallelFor|并行执行循环任务|

UE5 的 Tasks System 可以通过任务依赖组织异步工作，而不是频繁阻塞当前线程等待结果。

Epic Developer Community+1

## **3. ParallelFor（并行循环）**

假设有大量敌人需要进行距离计算，可以将纯数据计算放到工作线程执行。

```
#include "Async/ParallelFor.h"

// 输入、输出数组提前准备完成
TArray<FVector> Positions;
TArray<double> Distances;

Distances.SetNumUninitialized(Positions.Num());

// 提前在游戏线程获取玩家位置
const FVector PlayerPosition = Player->GetActorLocation();

ParallelFor(Positions.Num(), [&](int32 Index)
{
    // 每个任务读取独立数据
    // 每个任务写入独立数组元素
    Distances[Index] = FVector::DistSquared(
        Positions[Index],
        PlayerPosition
    );
});

// ParallelFor 返回时，本次计算已完成
// 后续可以在游戏线程使用结果
```

注意，`ParallelFor` 本身通常是等待所有迭代完成后才返回的，并不是启动任务后立即返回的异步接口。

## **4. 为什么多线程不能随意操作 UObject？**

以下写法存在潜在问题：

```
ParallelFor(Enemies.Num(), [&](int32 Index)
{
    // 不安全：随意在工作线程修改 Actor 状态
    Enemies[Index]->SetActorLocation(NewLocation);
});
```

因为 UE 中很多 Actor、Component、UObject 相关 API 并不保证线程安全。

正确的常用设计是：

<img width="743" height="519" alt="image" src="https://github.com/user-attachments/assets/f7516373-3c26-43b3-b94c-bc6869784c5e" />

这种模式可以用于索敌评分、效用 AI、批量数学计算、部分寻路数据处理等场景。

异步结果返回时，还需要检查对象是否已经销毁，以及计算时使用的数据是否仍然有效。

## **5. 锁竞争（Lock Contention）**

多个线程访问共享资源时，可能需要通过 Mutex（互斥锁）保证线程安全。

```
FCriticalSection Mutex;

void UpdateData()
{
    // 加锁，其他线程可能需要等待
    FScopeLock Lock(&Mutex);

    SharedData++;
}
```

如果多个线程频繁争夺同一把锁，原本的并行计算可能退化为串行执行。

常用优化：

|优化方案|原理|
|---|---|
|缩小锁范围|减少持有锁的时间|
|减少共享数据|每个线程使用独立数据|
|局部计算后合并|避免每次计算都加锁|
|Double Buffer|通过双缓冲及同步隔离读写|
|Atomic|对适合的简单共享操作使用原子变量|
|Task Dependency|使用任务依赖代替部分显式等待|

## **6. False Sharing（伪共享）**

即使两个线程修改的是不同变量，也可能产生性能问题。

<img width="738" height="360" alt="image" src="https://github.com/user-attachments/assets/e6472057-9b39-4a42-8407-e0adf34ed23b" />

CPU 缓存一致性协议通常以缓存行为粒度维护多核之间的数据一致性。

当线程 A 修改变量 A，线程 B 修改变量 B，而两个变量位于同一个 Cache Line 中，缓存行就可能在不同核心之间反复转移所有权。

解决方案之一：

```
// 假设目标平台缓存行大小为 64 字节
struct alignas(64) FThreadCounter
{
    int64 Count = 0;
};
```

通过内存对齐、Padding（填充）等方式，避免不同线程频繁写入的数据落在同一缓存行中。

但填充会增加内存占用，不应该无差别应用。

## **7. 阿姆达尔定律（Amdahl's Law）**

多线程的加速上限取决于程序中不能并行的部分。

$$
S=\frac{1}{(1-P)+\frac{P}{N}}
$$

其中 P 为可以并行的比例，N 为处理器数量。

<img width="743" height="425" alt="image" src="https://github.com/user-attachments/assets/86361452-0e25-40e4-84e9-b0d0f92a626a" />

这也是为什么 CPU 核心数量增加一倍，游戏帧率不一定增加一倍。

# **七、内存管理优化**

内存管理优化不仅可以降低内存占用，还可以降低 CPU 分配、释放、构造、析构和 GC 的开销。

## **1. 减少频繁的内存分配**

优化前：

```
void Update()
{
    TArray<int32> Results;

    // 高频调用时可能反复申请、释放内存
    for (int32 i = 0; i < 1000; ++i)
    {
        Results.Add(i);
    }
}
```

优化后：

```
// 成员变量：缓存数组
TArray<int32> Results;

void Init()
{
    // 提前预留内存
    Results.Reserve(1000);
}

void Update()
{
    // 清空元素，通常保留已分配容量
    Results.Reset();

    for (int32 i = 0; i < 1000; ++i)
    {
        Results.Add(i);
    }
}
```

常见优化方法包括 `Reserve()`、`Reset()`、`TInlineAllocator`（内联分配器）、临时缓冲区复用、内存池等。

## **2. Object Pool（对象池）**

适用于子弹、飞行道具、伤害数字、特效、临时战斗对象等频繁创建销毁的对象。

<img width="744" height="417" alt="image" src="https://github.com/user-attachments/assets/b9ab6bf0-9ab6-4208-ad91-03e45dca575b" />

UE 中 `SpawnActor` 的开销不仅是分配内存，还可能涉及对象构造、组件初始化、组件注册、物理对象创建、渲染状态创建等操作。

对象池可以减少这些反复创建和销毁的开销。

但是回收对象时必须清理：

- Timer、Delegate、异步任务。
- GameplayTag、Buff、技能状态。
- Collision、Tick、移动状态。
- 特效、音效以及残留对象引用。
- 网络同步相关状态（如果是网络对象）。

对象池也会占用常驻内存，需要根据实际使用峰值限制容量。

## **3. GC（垃圾回收）优化**

UE 的 UObject 使用垃圾回收机制进行生命周期管理。

当大量 UObject 被频繁创建、销毁时，可能增加 GC 的扫描、引用遍历、清理等开销。

|优化方案|原理|
|---|---|
|减少 UObject 数量|降低对象管理和 GC 压力|
|对象池|减少高频创建和销毁|
|使用 UStruct|纯数据不一定需要 UObject|
|减少不必要的强引用|避免对象长期无法回收|
|GC Cluster|对适合的对象进行聚类管理|
|增量式 GC|在支持且正确配置的版本中分摊部分 GC 工作|
|合理安排 GC 时机|避免在激烈战斗期间主动触发高成本回收|

不要为了减少卡顿直接关闭 GC，也不要无条件使用 `AddToRoot()` 防止对象被回收。

# **八、渲染相关 CPU 优化**

很多人认为渲染优化只属于 GPU 优化，实际上渲染系统也会消耗大量 CPU 时间。

## **1. Draw Call（绘制调用）**

Draw Call 对 CPU 的开销主要来自渲染命令组织、资源绑定、渲染状态设置、底层 API 提交等过程。

<img width="741" height="383" alt="image" src="https://github.com/user-attachments/assets/c9a52a9b-42f4-406a-aeb9-7f25a51bc87a" />

实际 Draw Call 数量还会受到材质 Section、LOD、渲染 Pass、阴影等因素影响。

UE 常用优化：

|技术|原理|
|---|---|
|ISM（实例化静态网格）|批量渲染相同网格的实例|
|HISM（层级实例化静态网格）|支持层级空间组织与实例剔除|
|Merge Actors（合并 Actor）|减少独立网格及提交数量|
|HLOD（层级细节层次）|远距离使用合并或代理网格|
|Dynamic Instancing（动态实例化）|合并兼容的网格绘制命令|
|减少 Material Slot|减少网格 Section 对应的绘制开销|
|Mesh Draw Command 缓存|减少可复用绘制命令的重复构建|

## **2. 场景剔除（Culling）**

渲染线程需要处理场景中的大量对象，可以尽早剔除不需要渲染的物体。

|剔除方式|作用|
|---|---|
|Distance Culling|距离剔除|
|Frustum Culling|视锥体剔除|
|Occlusion Culling|遮挡剔除|
|Precomputed Visibility|预计算可见性|

需要注意，剔除本身也有 CPU 或 GPU 开销，不能只关注最终可见对象数量。

而且**一个物体被渲染剔除，不代表它的 Actor Tick、动画、碰撞、AI 会自动停止。** 逻辑层需要单独设计休眠及重要性管理机制。

## **3. 控制组件数量**

例如场景中存在数万个独立 StaticMeshComponent，会增加场景管理、变换更新、渲染代理管理等开销。

对于大量相同的草木、路灯、建筑装饰等对象，使用实例化组件通常比创建大量独立 Actor 更合适。

# **九、骨骼动画 CPU 优化**

骨骼动画往往是动作类游戏中重要的 CPU 性能开销来源。

一个角色的动画开销可能包括：

<img width="747" height="706" alt="image" src="https://github.com/user-attachments/assets/1bf0cbfc-3722-441e-9e93-6ba1ea2ea7e7" />

## **1. Animation LOD（动画细节层次）**

根据距离、屏幕大小、角色重要性调整动画计算复杂度。

|角色级别|示例优化策略|
|---|---|
|玩家角色|完整动画、高频 IK、完整骨骼|
|近处敌人|正常动画，保留关键骨骼|
|中距离敌人|减少 IK、降低动画更新频率|
|远距离 NPC|简化动画节点、减少骨骼|
|极远角色|暂停非必要姿势更新|

骨骼 LOD 不仅可以减少 GPU 蒙皮计算量，还可能减少 CPU 侧骨骼姿势计算量。

## **2. URO（Update Rate Optimization，更新频率优化）**

不需要所有角色每帧都重新计算动画。

<img width="742" height="341" alt="image" src="https://github.com/user-attachments/assets/6369fe2b-954c-433f-b93d-16f548582d14" />

UE 中可以通过 URO 控制动画更新频率，也可以使用 Animation Budget Allocator（动画预算分配器），根据角色重要性和分配的时间预算动态调整更新质量。

## **3. 多线程动画优化**

常用技术包括：

|技术|作用|
|---|---|
|Parallel Animation Evaluation|并行动画求值|
|Thread Safe Update Animation|线程安全的动画逻辑更新|
|Property Access|优化动画蓝图中的属性访问|
|Animation Fast Path|减少部分动画蓝图 VM 执行开销|
|Cached Pose|避免重复求值相同姿势|
|Animation Sharing|适合大量共享动画状态的角色|

对于动作游戏，需要特别注意：

**不能因为降低动画更新频率，导致攻击判定、Root Motion、AnimNotify、骨骼挂点等关键战斗逻辑出现错误。**

需要区分动画 Update（状态更新）、Evaluation（姿势求值）与最终视觉表现。如果攻击检测依赖骨骼姿势，则必须保证攻击有效期间所需要的骨骼数据正确更新。

# **十、物理与碰撞检测 CPU 优化**

## **1. 碰撞检测的基本流程**

<img width="743" height="554" alt="image" src="https://github.com/user-attachments/assets/7051e844-8fe4-4e6f-9aa1-a78ec9006295" />

优化的重点是减少进入后续阶段的物体数量，以及降低精检测、物理解算的复杂度。

## **2. 使用简单碰撞体**

<img width="736" height="261" alt="image" src="https://github.com/user-attachments/assets/a87d25e9-dd34-4063-aa42-80bc5c8e2745" />

通常简单几何碰撞体的检测成本低于复杂三角网格碰撞。

角色一般使用 Capsule Collision（胶囊体碰撞），而不是直接使用角色的完整三角网格。

## **3. Collision Channel（碰撞通道）过滤**

例如玩家攻击只需要检测敌人，没有必要检测树木、建筑、友方角色和装饰物。

```
// 不需要任何碰撞时彻底关闭
CollisionComponent->SetCollisionEnabled(
    ECollisionEnabled::NoCollision
);
```

```
// 只参与查询，不参与刚体物理碰撞
CollisionComponent->SetCollisionEnabled(
    ECollisionEnabled::QueryOnly
);
```

|碰撞模式|含义|
|---|---|
|NoCollision|不参与碰撞|
|QueryOnly|参与射线、Sweep、Overlap 等查询|
|PhysicsOnly|参与物理碰撞解算，不参与常规场景查询|
|QueryAndPhysics|同时参与查询和物理碰撞|

## **4. 减少物理查询次数**

例如动作游戏中的刀剑攻击：

不应该让武器在非攻击状态下仍然每帧执行多次 Sweep（形状扫掠检测）。

可以利用 AnimNotifyState（动画通知状态）或者独立的战斗时间轴管理攻击有效窗口。

<img width="740" height="256" alt="image" src="https://github.com/user-attachments/assets/b12cf60a-2d7c-4b05-8c2a-8d0c46dce536" />

另外还可以进行命中去重，避免同一次攻击反复对同一敌人执行伤害计算。

## **5. 物理系统其他常见优化**

|优化方案|原理|
|---|---|
|Sleeping（休眠）|静止刚体停止活跃物理解算|
|减少动态刚体|不需要模拟的物体使用静态或运动学方案|
|减少 Overlap 事件|避免大量重叠检测和事件分发|
|控制 Physics Substepping|避免不必要的物理子步进|
|按需开启 CCD|仅为需要连续碰撞检测的物体开启|
|简化布娃娃|降低刚体和约束数量|

# **十一、AI 系统 CPU 优化**

对于开放世界动作游戏，大量敌人和 NPC 如果同时进行高频 AI 决策、感知、寻路，就容易导致 Game Thread 压力过大。

## **1. AI LOD（AI 细节层次）**

<img width="738" height="592" alt="image" src="https://github.com/user-attachments/assets/48ee683c-e1c1-4c3c-ab6f-32266801061a" />

AI LOD 可以控制行为树更新频率、感知频率、寻路频率、动画复杂度和物理模拟等级。

## **2. 行为树（Behavior Tree）优化**

UE 的行为树本身支持事件驱动机制，并不是必须每帧完整遍历整棵树。

常见优化包括减少高频 Service（服务节点）、使用 Blackboard Observer（黑板观察者）监听状态变化、避免复杂条件重复判断、减少频繁中断和重新执行行为。

例如索敌 Service 每隔 0.2 秒执行一次，并设置合理的随机偏差，避免大量敌人在同一帧进行索敌。

## **3. 寻路优化**

寻路通常涉及 NavMesh（导航网格）、A* 搜索、路径平滑等过程。

不应该每帧调用 `MoveTo` 或重新计算完整路径。

```
// 目标移动超过一定距离后，才考虑重新寻路
if (FVector::DistSquared(
        TargetPosition,
        LastPathTarget
    ) > FMath::Square(RepathThreshold))
{
    RequestNewPath();

    LastPathTarget = TargetPosition;
}
```

常见方案包括异步寻路、路径缓存、寻路请求限流、分帧寻路、局部避障与全局寻路分离，以及减少运行时 NavMesh 重建范围。

# **十二、UI 系统 CPU 优化**

UE 的 UI 系统主要包括 Slate 和 UMG。

CPU 开销主要来自：

- Widget Tick 和属性绑定。
- Layout（布局计算）。
- Prepass（布局预处理）。
- Paint（绘制元素生成）。
- Invalidation（缓存失效）。
- UI 绘制批次构建。

## **1. 减少高频属性绑定**

例如血条 Percent 绑定一个函数：

```
float GetHealthPercent()
{
    return Health / MaxHealth;
}
```

大量血条的传统属性绑定可能在 UI 更新过程中反复执行。

更适合的做法是在生命值发生变化时调用：

```
HealthBar->SetPercent(Health / MaxHealth);
```

## **2. Invalidation Box（失效缓存容器）**

将不经常变化的 UI 内容进行缓存，避免反复执行相关布局和绘制元素生成工作。

<img width="740" height="380" alt="image" src="https://github.com/user-attachments/assets/ee0a6557-8caf-46bb-b960-14ea616b1cf5" />

UE 的 Invalidation 可以降低不经常变化的 Widget 的 CPU 开销，而 Retainer Box（保留框）可以通过渲染目标缓存 UI 输出、控制重绘频率，但会增加额外显存和渲染目标相关成本。

## **3. UI 其他优化**

|技术|原理|
|---|---|
|ListView / TileView|列表虚拟化，只生成需要显示的条目|
|Widget 对象池|复用伤害数字、聊天条目等|
|Event Driven|事件驱动刷新|
|Global Invalidation|全局失效缓存|
|减少 Widget 层级|降低布局与遍历成本|
|减少属性重复设置|避免不必要的失效和重建|
|按需创建复杂界面|减少常驻 UI 数量|

# **十三、资源加载 CPU 优化**

资源加载卡顿不一定是磁盘读取慢，也可能是反序列化、数据解压、UObject 创建、组件注册、资源初始化等过程消耗过多 CPU 时间。

## **1. 同步加载与异步加载**

<img width="739" height="404" alt="image" src="https://github.com/user-attachments/assets/005bb16a-ff09-4d3b-8d7c-d9415c083f64" />

UE 常见方案是通过软引用配合 Asset Manager 和 Streamable Manager 进行按需加载。

```
// 软引用，不会仅因该引用就立即加载目标资源
UPROPERTY(EditAnywhere)
TSoftObjectPtr<USkeletalMesh> CharacterMesh;
```

```
FStreamableManager& Manager =
    UAssetManager::GetStreamableManager();

// 请求异步加载
Manager.RequestAsyncLoad(
    CharacterMesh.ToSoftObjectPath(),
    FStreamableDelegate::CreateUObject(
        this,
        &AMyCharacter::OnMeshLoaded
    )
);
```

异步加载并不意味着完全没有 Game Thread 开销，部分对象初始化、组件注册以及资源应用仍然可能造成卡顿。

## **2. 预加载（Preloading）**

例如即将进入 Boss 战时，提前加载 Boss 的骨骼网格、动画蒙太奇、技能特效、音效、战斗 UI 和相关配置。

不要等到 Boss 第一次释放技能时才同步加载所有技能资源。

## **3. 分帧初始化**

假设进入新场景时需要创建 500 个 Actor，即使这些 Actor 所需资源已经异步加载完成，一次性创建并注册所有组件也可能产生明显卡顿。

可以将 Actor 创建、组件注册、AI 激活等工作按时间预算分散到多个帧中。

World Partition（世界分区）、Level Streaming（关卡流送）、资源预加载和分帧初始化通常需要配合使用。

# **十四、CPU 指令级优化**

这一部分更偏底层 C++ 和游戏引擎面试。

## **1. SIMD（Single Instruction Multiple Data，单指令多数据）**

传统标量计算每条相关计算指令处理一个数据元素，而 SIMD 可以使用一条向量指令同时处理多个元素。

<img width="742" height="426" alt="image" src="https://github.com/user-attachments/assets/697301a7-687a-472a-b34f-c47046713f9b" />

常见指令集：

|指令集|平台|常见向量宽度|
|---|---|---|
|SSE|x86 / x64|128 bit|
|AVX / AVX2|x86 / x64|256 bit|
|AVX-512|部分 x86 / x64|512 bit|
|NEON|ARM|128 bit|

常用于骨骼动画、向量矩阵计算、物理检测、粒子模拟等。

SIMD 的实际加速效果还会受到数据布局、内存带宽、指令吞吐量等因素影响。

## **2. Branch Prediction（分支预测）**

CPU 为了提高流水线效率，会提前预测条件分支的执行方向。

```
for (int32 i = 0; i < Count; ++i)
{
    if (Enemies[i].bIsAlive)
    {
        UpdateEnemy(Enemies[i]);
    }
}
```

如果分支结果高度随机，CPU 可能频繁发生 Branch Misprediction（分支预测失败），导致错误的推测执行结果被丢弃，并重新取指执行。

常见优化方案是按状态分组数据、减少热点循环中的复杂条件、使用提前返回减少无效计算。

但并不是所有 `if` 都需要消除，现代编译器可能已经进行了条件移动、自动向量化等优化。

## **3. 其他底层优化**

|技术|原理|
|---|---|
|Inline（内联）|减少部分函数调用开销，促进编译器优化|
|Loop Unrolling（循环展开）|减少循环控制开销|
|Move Semantics（移动语义）|减少不必要的数据复制|
|Const Reference（常量引用）|避免大型对象按值复制|
|Hot/Cold Data Separation|分离高频和低频访问数据|
|Prefetch（预取）|提前准备可能访问的数据|
|LTO（链接时优化）|跨编译单元优化|
|PGO（性能引导优化）|根据实际运行数据指导编译优化|

这些优化通常应该在算法、系统架构、数据布局优化之后，再针对明确的热点执行。

# **十五、UE CPU 性能分析工具**

**性能优化必须以实际性能数据为依据，而不是根据代码看起来是否复杂来判断。**

## **1. Stat 命令**

|命令|作用|
|---|---|
|`stat fps`|查看当前帧率|
|`stat unit`|查看主要线程和 GPU 耗时|
|`stat unitgraph`|查看帧时间变化曲线|
|`stat game`|查看游戏线程相关统计|
|`stat tickgroups`|查看 Tick Group 相关统计|
|`stat anim`|查看动画系统开销|
|`stat physics`|查看物理相关统计|
|`stat slate`|查看 Slate UI 开销|
|`stat scenerendering`|查看场景渲染相关统计|
|`stat rhi`|查看底层渲染相关统计|
|`stat memory`|查看内存使用情况|

部分统计项可能随引擎版本、平台、构建配置发生变化。

## **2. Unreal Insights**

Unreal Insights 是 UE 中非常重要的性能分析工具，可以查看 CPU 各线程的执行时间线、函数耗时、任务依赖、线程等待等数据。

#### **Unreal Insights CPU 时间线原理示意**

<img width="741" height="581" alt="image" src="https://github.com/user-attachments/assets/30f8b053-fbb8-424c-938c-35488adce67d" />

重点关注以下指标：

|指标|含义|
|---|---|
|Inclusive Time|包含子函数在内的总耗时|
|Exclusive Time|当前函数自身执行耗时|
|Call Count|函数调用次数|
|Wait Time|线程等待时间|
|Critical Path|决定最终完成时间的关键路径|
|Frame Time|整帧耗时|
|P95 / P99 Frame Time|帧时间分位数，衡量卡顿和长尾开销|

也可以给自己的 C++ 函数添加性能分析标记：

```
#include "ProfilingDebugging/CpuProfilerTrace.h"

void UCombatSystem::UpdateCombat()
{
    // 在 Unreal Insights 中标记该函数的耗时
    TRACE_CPUPROFILER_EVENT_SCOPE(UpdateCombat);

    UpdateSkills();
    UpdateBuffs();
    UpdateHitDetection();
}
```

## **3. 标准性能优化流程**

<img width="713" height="683" alt="image" src="https://github.com/user-attachments/assets/8164f2eb-831d-451c-a9ec-a36e6e50e395" />

应该尽量在目标设备的打包版本中测试，而不是只看 PIE（编辑器内运行）性能。移动端还需要关注长时间运行后的温度、功耗和 CPU 降频。

# **十六、实际案例：开放世界动作游戏 CPU 优化**

假设一个场景中存在 100 个敌人、200 个 NPC、大量场景物体，以及玩家战斗技能和 UI。

目标为稳定 60 FPS。

以下是一个模拟优化案例。

|Game Thread 模块|优化前|优化后|主要方案|
|---|---|---|---|
|Actor Tick|5.0 ms|1.5 ms|事件驱动、集中更新|
|AI|6.0 ms|2.0 ms|AI LOD、分帧决策|
|动画|4.0 ms|2.0 ms|URO、并行求值|
|碰撞查询|3.0 ms|1.0 ms|碰撞过滤、攻击窗口|
|UI|2.0 ms|0.8 ms|事件驱动、缓存|
|对象与内存管理|2.0 ms|0.7 ms|对象池、减少分配|
|其他|4.0 ms|4.0 ms|暂未优化|
|**合计**|**26.0 ms**|**12.0 ms**||

<img width="743" height="587" alt="image" src="https://github.com/user-attachments/assets/6f73a6d2-5575-40a2-9587-61b4f936d01d" />

在这个示例中，Game Thread 已经低于 60 FPS 的时间预算。但是如果 Render Thread 或 GPU 仍然超过 16.67 ms，游戏依然无法稳定达到 60 FPS。

以上为假设各模块统计互不重叠的模拟数据，并非鸣潮或其他商业项目的实测数据。

# **十七、CPU 优化高频面试题及答案**

## **1. 游戏掉帧了，如何判断是 CPU 瓶颈还是 GPU 瓶颈？**

使用 `stat unit` 初步查看 Game、Draw、RHIT、GPU 耗时，然后使用 Unreal Insights 分析真正的关键路径与等待关系。

如果 Game Thread 存在主要瓶颈，就排查 Tick、AI、动画、物理、UI 等模块；如果 Render Thread 存在主要瓶颈，就排查渲染命令构建、场景管理、Draw Call 等开销。

## **2. 为什么 CPU 使用率只有 30%，游戏依然会卡顿？**

CPU 总使用率代表多个核心的综合利用情况。

游戏可能存在严重的单线程瓶颈，例如 Game Thread 已经占满一个核心，而其他核心比较空闲。

也可能是线程等待锁、GPU、IO 或其他任务，导致 CPU 总利用率不高，但关键路径很长。

## **3. Tick 为什么会造成性能问题？**

大量 Actor 和 Component 的高频 Tick 会产生调度、遍历、函数调用以及实际业务逻辑开销。

应该使用事件驱动、按需开启 Tick、降低更新频率、集中式更新以及分帧调度。

## **4. Timer 一定比 Tick 更高效吗？**

不一定。

Timer 本身也需要管理和调度。如果 Timer 与 Tick 具有相同的执行频率，就不一定有性能优势。

Timer 的主要优势是更方便地实现低频更新和延迟执行。

## **5. 为什么 TArray 遍历通常比链表快？**

TArray 的元素连续存储，可以利用 CPU Cache 的空间局部性和硬件预取。

链表节点可能分散在内存中，遍历时需要不断访问指针，容易产生 Cache Miss。

两者遍历的时间复杂度都是 O(N)，但实际运行效率可能存在明显差异。

## **6. AoS 和 SoA 有什么区别？**

AoS 按对象存储数据，适合访问单个对象的多个属性。

SoA 按属性存储数据，适合大量对象的相同属性进行批量计算，通常具有更好的缓存利用率和 SIMD 向量化能力。

## **7. 多线程一定能够提高性能吗？**

不一定。

线程创建、任务调度、上下文切换、锁竞争、缓存一致性、同步等待都会带来额外开销。

对于计算量很小或者高度依赖前后执行顺序的任务，多线程反而可能更慢。

## **8. 多线程中的伪共享是什么？**

多个线程修改不同变量，但这些变量位于同一个 Cache Line 中，导致缓存行在不同 CPU 核心之间反复失效或转移。

可以通过内存对齐、数据分离、线程局部存储等方式优化。

## **9. 如何优化大量 NPC 的 CPU 开销？**

可以结合 AI LOD、动画 LOD、URO、空间划分、分帧更新、异步寻路、休眠机制以及数据导向设计。

核心思想是不让所有 NPC 始终保持完整的角色计算能力。

## **10. Draw Call 为什么会影响 CPU 性能？**

因为 CPU 需要组织绘制命令、处理渲染状态、资源绑定以及向底层图形 API 提交命令。

可以通过实例化、批处理、HLOD、减少材质 Section、缓存绘制命令等方式优化。

## **11. 对象池为什么能够提高性能？**

对象池通过复用对象，减少重复的内存分配、对象构造、组件注册、销毁与 GC 开销。

缺点是增加常驻内存占用和生命周期管理复杂度。

## **12. 为什么异步加载仍然会产生卡顿？**

因为异步加载不能保证所有流程都在后台线程完成。

对象初始化、组件注册、资源应用、渲染资源创建、Shader 或 PSO 相关工作等，仍然可能在关键线程产生开销。

需要配合预加载、分帧初始化和时间预算管理。

## **13. 如何优化 UE 的 GC 卡顿？**

减少 UObject 数量、避免频繁创建销毁、使用适合的对象池和 UStruct、管理强引用、合理使用 GC Cluster，以及在支持的版本和配置中利用增量式 GC。

## **14. 为什么平均 FPS 很高，游戏还是感觉卡？**

因为平均 FPS 无法充分反映帧时间波动。

<img width="734" height="559" alt="image" src="https://github.com/user-attachments/assets/d254de42-948a-4e3c-941c-69974c229301" />

即使平均帧率达到 60 FPS，只要部分帧出现 50 ms、100 ms 的耗时，玩家就会明显感受到卡顿。

所以性能优化还要关注 P95、P99、1% Low FPS 和帧时间尖峰。

## **15. CPU 优化应该优先做哪些事情？**

首先定位瓶颈，优先减少不必要的计算，再优化算法、数据结构、更新频率、缓存访问和任务并行，最后再针对热点执行 SIMD 等底层优化。

# **十八、CPU 优化重点总结**

如果是准备 UE 游戏客户端、动作战斗系统相关面试，建议优先掌握以下内容。

|优先级|知识点|
|---|---|
|S|Unreal Insights 性能分析|
|S|Tick、事件驱动、分帧更新|
|S|CPU Cache、Cache Line、内存局部性|
|S|多线程、任务系统、锁竞争|
|S|对象池、内存分配、GC|
|S|Draw Call 与渲染线程优化|
|A|AoS、SoA、DOD|
|A|动画 LOD、URO、多线程动画|
|A|AI LOD、寻路优化|
|A|碰撞检测与空间划分|
|A|异步加载、预加载、分帧初始化|
|A|UI 缓存与事件驱动|
|B|SIMD、分支预测、伪共享|
|B|LTO、PGO、指令级优化|

CPU 优化的本质可以浓缩为七句话：

**不需要计算的，不计算。**

**不需要每帧计算的，降低频率。**

**不能同时计算的，分帧处理。**

**重复计算的，缓存复用。**

**可以批量计算的，集中处理。**

**可以并行计算的，多线程处理。**

**必须计算的，提高算法和内存访问效率。**
