# 库洛游戏 UE 客户端开发面试题与答案

结合你之前一直在准备的 **UE5、C++、GAS、动作战斗系统、网络同步、引擎源码和性能优化**，这次主要以库洛《鸣潮》这类开放世界动作游戏的客户端开发岗位为目标进行整理。

我查阅了牛客公开面经、库洛招聘岗位要求、虚幻引擎官方技术采访以及 Epic 技术文档，按照以下优先级组织题目。

| 招聘类型 | 题目数量 | 复习优先级 | 主要考察内容 |
|---|---:|---|---|
| 社招 | 32 道 | ★★★★★ | 项目经验、系统架构、引擎底层、战斗、性能优化 |
| 校招 | 18 道 | ★★★★☆ | C++、数据结构、算法、数学、UE基础 |
| 实习 | 10 道 | ★★★☆☆ | 编程基础、引擎使用、基础图形学 |
| **合计** | **60 道** | | |

题目使用以下标记，方便区分来源。

- **【面经】** 公开库洛面经中出现过的问题，经过归纳转述。
- **【面经延伸】** 根据公开面经进一步扩展的社招深度问题。
- **【岗位推演】** 根据库洛招聘要求、公开技术分享及实际项目需求设计的问题。

目前能够明确核实的库洛 UE 客户端公开面经以校招为主，因此社招部分会大量采用岗位推演和面经延伸。星级代表我建议的复习优先级，不代表库洛官方出题频率。

---

# 一、库洛 UE 客户端面试重点分析

## 1. 库洛实际招聘要求

公开收录的《鸣潮》战斗客户端社招岗位，涉及战斗逻辑、技能、Buff、子弹、通用战斗节点、策划工作流，以及 C++、网络编程和 UE4 源码阅读修改能力。[青巢招考](https://agreennest.com/dachang/job/2078f224/?utm_source=chatgpt.com)

库洛其他战斗客户端岗位还涉及角色移动同步、战斗镜头、打击感、寻路、行为树和调试工具。[库洛游戏招聘](https://kurogame.jobs.feishu.cn/index/position/7484179904063228171/detail?utm_source=chatgpt.com)

因此，如果目标是战斗或 Gameplay 社招，我建议按以下顺序准备。

| 知识模块 | 重要程度 | 重点 |
|---|---|---|
| 项目经验深挖 | ★★★★★ | 实际贡献、技术难点、方案取舍 |
| C++底层 | ★★★★★ | 内存、多态、容器、智能指针 |
| UE引擎底层 | ★★★★★ | UObject、反射、GC、生命周期 |
| 战斗系统 | ★★★★★ | 技能、Buff、连招、伤害、受击 |
| 动画系统 | ★★★★★ | Montage、Root Motion、动画更新 |
| 性能优化 | ★★★★★ | CPU、GPU、内存、卡顿 |
| 数学与碰撞 | ★★★★★ | 点乘、叉乘、空间划分、扫掠 |
| 网络同步 | ★★★★★ | 预测、矫正、延迟补偿 |
| 资源管理 | ★★★★☆ | 异步加载、资产依赖、生命周期 |
| 图形学 | ★★★★☆ | 渲染管线、光照、阴影、抗锯齿 |
| AI系统 | ★★★★☆ | 行为树、感知、寻路 |
| UI系统 | ★★★☆☆ | UMG、Slate、性能优化 |

## 2. 公开面经反映出的面试特点

| 公开面经 | 涉及的问题 |
|---|---|
| 2022 年库洛 UE4 客户端一面 | 多态、虚表、Actor、GC、Gameplay、单例、随机地图生成 [nowcoder.com](https://www.nowcoder.com/discuss/353159605586960384?utm_source=chatgpt.com) |
| 2022 年《鸣潮》项目组一面 | 对象池连续追问、内存分配、智能指针、随机采样、最短路径 [nowcoder.com](https://www.nowcoder.com/discuss/402937866072993792?utm_source=chatgpt.com) |
| 2022 年库洛游戏开发一面 | 碰撞检测、八叉树、AI感知、开放世界加载 [nowcoder.com](https://www.nowcoder.com/discuss/418550721412386816?utm_source=chatgpt.com) |
| 2025 年游戏客户端一面 | 连招、射击命中、帧率公平性、内存布局、网络、渲染、哈希表 [nowcoder.com](https://www.nowcoder.com/feed/main/detail/ee39c0f98def410d88844d01e6b61e4e?utm_source=chatgpt.com) |
| 2025 年9月客户端秋招 | Map、排序、UE网络同步、点乘叉乘、凸包 [nowcoder.com](https://www.nowcoder.com/feed/main/detail/c247a302b0a14a2ab621b4a28e642b34?utm_source=chatgpt.com) |
| 2026 年发布的春招经历总结 | 菱形继承、Lambda、A*、TCP/UDP、链表环入口、项目代码结构 [nowcoder.com](https://www.nowcoder.com/discuss/860341579272212480?utm_source=chatgpt.com) |

**尤其值得注意的是连续追问。**

例如，你在简历中写了对象池，面试官就可能沿着下面的方向一直问下去。

```mermaid
flowchart TD
    A["你是怎么实现对象池的？"] --> B["为什么使用这种数据结构？"]
    B --> C["队列和数组有什么区别？"]
    C --> D["如何回收长时间不用的对象？"]
    D --> E["如何避免频繁扩容和缩容？"]
    E --> F["如何处理UE对象的生命周期？"]
    F --> G["异步回调访问已复用对象怎么办？"]
    G --> H["如何证明对象池确实提升了性能？"]
```

其中前几项就是《鸣潮》公开面经中出现过的追问方向，后面是建议社招额外准备的内容。

---

# 二、社招篇（32 道，最重要）

# 第一部分：项目经验与系统架构

## 1. 介绍一下你负责过的最复杂的系统，你解决了什么技术难点？

**★★★★★【面经延伸】**

### 参考答案

建议按照以下五个维度回答。

| 维度 | 内容 |
|---|---|
| 项目背景 | 项目类型、平台、规模、技术栈 |
| 个人职责 | 自己具体负责哪些模块 |
| 技术难点 | 为什么原来的方案无法满足需求 |
| 解决方案 | 实现原理、技术选型、方案取舍 |
| 最终结果 | 性能数据、稳定性、开发效率 |

以战斗系统为例，可以这样组织回答。

> 我负责角色技能系统和战斗状态管理，主要涉及技能释放、连招、Buff、伤害计算以及受击处理。
>
> 最初的问题是技能逻辑分散在角色蓝图和动画通知中，随着角色数量增加，出现了大量重复代码，技能之间的取消关系也越来越复杂。
>
> 后续我将技能执行、状态管理和动画表现拆分，通过数据配置描述技能阶段、攻击窗口和取消条件，通过统一的战斗组件管理运行时状态。
>
> 对于高速攻击漏判的问题，我采用武器多采样点扫掠，并增加命中去重和低帧率补偿。
>
> 最后通过性能分析工具和自动化战斗测试，验证 CPU 开销、命中稳定性以及技能中断后的状态清理。

这是回答结构示例，实际面试时要替换成自己的项目经历和真实数据。

### 可能追问

- 哪些代码是你自己实现的？
- 为什么采用这种架构？
- 有没有考虑过其他方案？
- 如果重新设计，你会修改哪里？
- 如何证明优化有效？

---

## 2. 如何设计一个类似《鸣潮》的战斗系统？

**★★★★★【岗位推演】**

### 参考答案

我会将战斗系统拆分为输入、决策、执行、判定、结算和表现几个部分。

```mermaid
flowchart TD
    A["玩家输入 / AI决策"] --> B["输入缓存"]
    B --> C["战斗状态管理"]
    C --> D["技能系统"]
    D --> E["技能时间轴"]
    E --> F["攻击检测"]
    E --> G["动画与位移"]
    F --> H["命中与伤害计算"]
    H --> I["属性与Buff系统"]
    H --> J["受击与硬直"]
    I --> K["战斗事件"]
    J --> K
    K --> L["特效、音效、镜头、UI"]
```

| 模块 | 主要职责 |
|---|---|
| Input Buffer（输入缓存） | 保存提前输入的操作 |
| Combat State（战斗状态） | 管理攻击、闪避、死亡、硬直 |
| Ability（技能） | 技能释放及生命周期 |
| Attribute（属性） | 生命、攻击、防御、韧性 |
| Buff | 增益、减益、持续效果 |
| Hit Detection（命中检测） | 射线、扫掠、范围检测 |
| Damage（伤害） | 暴击、防御、抗性、增伤 |
| Hit Reaction（受击） | 击退、击飞、硬直 |
| Presentation（表现） | 动画、特效、音效、镜头 |

### 核心设计原则

1. 战斗逻辑和视觉表现解耦。
2. 技能配置和运行时数据分离。
3. 使用统一的状态和标签系统。
4. 支持技能中断、取消和状态恢复。
5. 支持服务器权威判定。
6. 提供策划可以使用的配置和调试工具。

可以采用 UE 的 GAS 实现其中一部分，也可以自研战斗框架。公开资料不足以确认《鸣潮》内部实际使用的战斗架构。

---

## 3. C++ 与蓝图如何分工？为什么不全部使用 C++？

**★★★★★【面经延伸】**

### 参考答案

| C++负责 | 蓝图负责 |
|---|---|
| 战斗核心框架 | 技能表现组合 |
| 高频计算 | 特效播放 |
| 网络同步 | 音效配置 |
| 属性和伤害计算 | 镜头表现 |
| 通用战斗节点 | 关卡事件 |
| 资源管理 | 低频玩法逻辑 |
| 底层性能优化 | 快速迭代验证 |

C++ 提供稳定、可复用的底层能力，通过反射系统暴露给蓝图。

```cpp
UFUNCTION(BlueprintCallable, Category = "Combat")
void ApplyDamage(
    AActor* Target,
    float Damage,
    FVector HitLocation
);
```

策划可以通过蓝图组合这些功能。

### 蓝图为什么通常比 C++ 慢？

- 蓝图通常通过虚拟机解释执行字节码。
- 存在节点调度和参数传递开销。
- 部分调用经过反射和 `ProcessEvent`。
- 大量循环及频繁跨越蓝图与原生代码边界会放大成本。

但是蓝图调用一个耗时主要集中在 C++ 内部的节点时，额外开销占比可能很小。

**社招加分点：** 说明如何减少跨语言调用次数，以及如何给策划提供易用、可调试、带参数校验的节点。

---

## 4. 如何设计一个对象池？为什么选择数组或队列？

**★★★★★【面经】**

《鸣潮》项目组公开面经中出现过多轮对象池相关追问。[nowcoder.com](https://www.nowcoder.com/discuss/402937866072993792?utm_source=chatgpt.com)

### 参考答案

对象池主要用于复用生命周期短、频繁创建销毁的对象，例如子弹、伤害数字、特效和临时碰撞体。

```cpp
// UE5 示例，属于一个可被GC追踪的 UObject
UPROPERTY()
TArray<TObjectPtr<AProjectile>> FreeObjects;
```

获取对象。

```cpp
AProjectile* UProjectilePool::Acquire()
{
    while (!FreeObjects.IsEmpty())
    {
        AProjectile* Object = FreeObjects.Pop();

        if (IsValid(Object))
        {
            // 恢复移动、碰撞及运行时状态
            Object->OnAcquire();
            return Object;
        }
    }

    // 池中没有可复用对象时再创建
    return CreateProjectile();
}
```

回收对象。

```cpp
void UProjectilePool::Release(AProjectile* Object)
{
    if (!IsValid(Object) || Object->IsInPool())
    {
        return;
    }

    // 停止计时器、移动、碰撞，清理上次使用的数据
    Object->OnRelease();

    FreeObjects.Add(Object);
}
```

### 数组、队列、链表如何选择？

| 数据结构 | 优点 | 缺点 |
|---|---|---|
| 数组栈 | 缓存友好，尾部取放均摊 O(1) | 扩容可能重新分配 |
| FIFO队列 | 对象使用顺序均衡 | 最近使用的对象可能无法立即复用 |
| 链表 | 已知节点时插入删除方便 | 缓存局部性较差，存在节点开销 |
| 哈希表 | 根据对象类型快速查找 | 额外空间和哈希计算 |

我通常使用 `TMap` 按类型查找池，再使用 `TArray` 管理空闲对象。

### 追问：如何避免对象池无限增长？

- 设置最小保留数量。
- 记录近期并发使用峰值。
- 设置最大容量。
- 空闲超过一定时间才释放。
- 分帧缩容，避免集中销毁造成卡顿。
- 扩容和缩容使用不同阈值，避免反复震荡。

### 追问：对象池最大的坑是什么？

**对象被复用以后，上一次使用留下的状态仍然存在。**

例如旧子弹的定时器将新子弹销毁。

解决方案是回收时清理所有状态，同时为每次使用分配独立的 `GenerationId`（复用代数），异步回调时检查代数是否一致。

---

# 第二部分：C++ 底层与 UE 引擎原理

## 5. C++调用 new 创建对象时，底层发生了什么？

**★★★★★【面经】**

### 参考答案

```cpp
FMonster* Monster = new FMonster();
```

主要经历以下过程。

1. 根据类型大小和对齐要求选择分配函数。
2. 调用 `operator new` 分配原始内存。
3. 在该内存上初始化对象。
4. 执行基类、成员和当前类的构造过程。
5. 返回对象指针。

如果构造函数抛出异常，通常会调用匹配的释放函数回收之前分配的内存。

### new 和 malloc 的区别

| 对比 | new | malloc |
|---|---|---|
| 类型 | C++表达式 | C库函数 |
| 返回值 | 对应对象指针 | `void*` |
| 构造函数 | 执行 | 不执行 |
| 失败处理 | 默认抛出异常 | 返回空指针 |
| 释放方式 | delete | free |

### new 和操作系统是什么关系？

```mermaid
flowchart TD
    A["new表达式"] --> B["operator new"]
    B --> C["内存分配器"]
    C --> D{"是否存在可用内存块"}
    D -->|有| E["复用已有内存"]
    D -->|没有| F["向操作系统申请更多内存"]
    E --> G["对象构造"]
    F --> G
```

并非每次 `new` 都会触发操作系统调用。

UE 中还可以进一步介绍 `FMemory`、`GMalloc`、`FMallocBinned2` 等内存分配体系。

---

## 6. 虚函数表是怎么实现的？多继承会有几个虚表？

**★★★★★【面经】**

### 参考答案

虚函数实现运行时多态。

```cpp
class Base
{
public:
    virtual void Attack() {}
    virtual ~Base() = default;
};

class Player : public Base
{
public:
    void Attack() override {}
};

Base* Object = new Player();
Object->Attack();  // 调用 Player::Attack
delete Object;
```

常见编译器会采用虚函数表实现。

- `vptr`（虚表指针）通常位于对象内部。
- `vtable`（虚函数表）保存虚函数入口等信息。
- 通过基类指针调用虚函数时，根据实际对象对应的虚表进行动态分派。

### 多继承情况

```cpp
class A
{
public:
    virtual void FuncA() {}
};

class B
{
public:
    virtual void FuncB() {}
};

class C : public A, public B
{
public:
    void FuncA() override {}
    void FuncB() override {}
};
```

常见实现中，C 的对象通常包含两个多态基类子对象，各自具有相应的虚表指针。

通过不同基类指针调用时，还可能需要调整 `this` 指针。

具体布局由编译器和 ABI（应用程序二进制接口）决定，C++标准不强制使用虚表。

### 追问：虚函数的性能损耗在哪里？

- 间接调用。
- 可能影响分支预测。
- 部分情况下难以内联。
- 分散对象造成缓存访问开销。

编译器能够确定具体类型时，也可能进行去虚拟化优化。

---

## 7. 智能指针和 UE 的垃圾回收有什么区别？

**★★★★★【面经】**

### 参考答案

| 类型 | 原理 | 使用场景 |
|---|---|---|
| `unique_ptr` | 独占所有权 | 单一所有者 |
| `shared_ptr` | 引用计数 | 多对象共享资源 |
| `weak_ptr` | 弱引用 | 避免循环引用 |
| `TUniquePtr` | UE独占所有权 | 普通C++对象 |
| `TSharedPtr` | UE引用计数 | Slate、普通C++对象 |
| `TWeakObjectPtr` | UObject弱引用 | 临时缓存Actor |
| `TObjectPtr` | UObject对象指针 | UE5反射成员引用 |

引用计数依靠强引用数量管理生命周期。

UE 的 UObject GC 主要根据对象可达性判断对象是否应该被回收。

### 为什么不能使用 TSharedPtr 管理 UObject？

因为 UObject 由引擎的垃圾回收和对象生命周期体系管理。直接用普通共享指针接管释放职责，可能和引擎的销毁流程冲突。

### 循环引用问题

两个使用强共享指针的普通 C++ 对象互相引用，可能导致计数永远无法归零。

两个 UObject 互相引用，只要整个引用环都无法从 GC 根集合到达，通常仍然可以被回收。

---

## 8. UE 的 GC 底层怎么实现？

**★★★★★【面经延伸】**

### 参考答案

UE 的 GC（Garbage Collection，垃圾回收）主要基于可达性分析。

```mermaid
flowchart TD
    A["GC Root 根集合"] --> B["GameInstance"]
    A --> C["World"]
    B --> D["Subsystem"]
    C --> E["角色Actor"]
    E --> F["技能组件"]
    F --> G["技能对象"]
    H["无外部引用的对象A"] --> I["对象B"]
    I --> H
    H --> J["不可达，可被回收"]
```

主要阶段包括：

1. 确定根集合及需要保留的对象。
2. 遍历引擎可识别的强引用。
3. 标记不可达对象。
4. 执行对象销毁流程。
5. 释放对象占用的内存。

### 如何避免技能对象被错误回收？

```cpp
// UE5 推荐的反射成员写法
UPROPERTY()
TObjectPtr<USkillObject> CurrentSkill;
```

UE4 常见写法：

```cpp
UPROPERTY()
USkillObject* CurrentSkill;
```

如果普通 C++ 类需要持有 UObject，还可以考虑使用 `FGCObject` 注册引用，或者选择适当的强对象指针。

Epic 文档也明确区分了 UObject 强引用、弱引用和软引用的用途。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 追问：只设置 Outer 能防止被 GC 吗？

不能普遍依赖这一点。

`Outer` 主要表达对象的归属和命名层级。创建对象后，应通过可被 GC 识别的引用链维持其生命周期。

### 追问：GC卡顿如何优化？

- 减少 UObject 数量。
- 避免短时间大量创建和销毁对象。
- 合理利用 GC Cluster（对象簇）。
- 分帧处理非必要工作。
- 在支持的引擎版本中评估增量可达性分析。
- 使用 Unreal Insights 确认具体耗时阶段。

---

## 9. UE反射系统是如何实现的？

**★★★★★【岗位推演】**

### 参考答案

UE 通过 UHT（Unreal Header Tool，虚幻头文件工具）解析反射宏并生成辅助代码。

```cpp
UCLASS()
class AMyCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float Health;

    UFUNCTION(BlueprintCallable)
    void Attack();
};
```

主要过程：

```mermaid
flowchart TD
    A["带反射宏的C++头文件"] --> B["UHT解析"]
    B --> C["生成 generated.h 和 gen.cpp"]
    C --> D["C++编译与链接"]
    D --> E["运行时注册类型信息"]
    E --> F["UClass / FProperty / UFunction"]
    F --> G["蓝图调用"]
    F --> H["序列化"]
    F --> I["垃圾回收"]
    F --> J["编辑器属性"]
```

| 类型 | 作用 |
|---|---|
| UClass | 描述类 |
| UScriptStruct | 描述结构体 |
| UEnum | 描述枚举 |
| FProperty | 描述属性 |
| UFunction | 描述函数 |
| ProcessEvent | 分派反射函数调用 |

### 追问：为什么不用 C++ RTTI？

C++ RTTI 主要提供运行时类型识别能力。

UE 还需要属性枚举、函数调用、编辑器元数据、蓝图访问、网络复制和序列化等更丰富的功能，因此建立了自己的反射体系。

---

## 10. CDO 是什么？为什么编辑器启动时会执行构造函数？

**★★★★★【岗位推演】**

CDO 即 Class Default Object，类默认对象。

每个已构建默认对象的 `UClass` 都会有对应的 CDO，用于提供该类的默认属性值。

```cpp
const AMyCharacter* DefaultCharacter =
    GetDefault<AMyCharacter>();
```

### 构造函数为什么会在编辑器启动时执行？

引擎加载并注册相关原生类时，可能需要创建 CDO，因此会执行构造函数。

蓝图类在加载、编译或重新实例化等情况下也可能创建自己的 CDO。

并非编辑器启动时一定会创建项目中所有蓝图的 CDO。

### 构造函数应该做什么？

```cpp
AMyCharacter::AMyCharacter()
{
    // 初始化默认属性
    MaxHealth = 100.0f;

    // 创建默认子对象
    CombatComponent =
        CreateDefaultSubobject<UCombatComponent>(
            TEXT("CombatComponent"));
}
```

### 不适合在构造函数中做什么？

- 查找运行中的玩家。
- 依赖当前游戏世界。
- 执行实际战斗逻辑。
- 发送网络请求。
- 创建依赖运行时环境的对象。

这些操作通常放在 `BeginPlay` 或专门的初始化阶段。

---

## 11. Actor 从创建到销毁经历了哪些阶段？

**★★★★★【面经延伸】**

以运行时动态生成的普通 Actor 为例，典型流程如下。

```mermaid
flowchart TD
    A["SpawnActor"] --> B["对象构造与属性初始化"]
    B --> C["PostActorCreated"]
    C --> D["Construction Script"]
    D --> E["PreInitializeComponents"]
    E --> F["InitializeComponent"]
    F --> G["PostInitializeComponents"]
    G --> H["BeginPlay"]
    H --> I["Tick"]
    I --> J["Destroy"]
    J --> K["EndPlay"]
    K --> L["后续GC与资源释放"]
```

### 常见追问

**Destroy 后会立即释放内存吗？**

不会。Actor 会进入销毁流程，并从正常游戏逻辑中移除，内存通常在后续 GC 中释放。

**BeginPlay 一定紧跟 SpawnActor 返回吗？**

不一定。在已经开始运行的世界中，普通生成流程可能在 `SpawnActor` 返回之前就调用 `BeginPlay`。

如果需要在构造流程完成前设置参数，可以使用延迟生成。

```cpp
AMonster* Monster =
    GetWorld()->SpawnActorDeferred<AMonster>(
        MonsterClass,
        SpawnTransform);

if (Monster)
{
    Monster->MonsterID = 1001;

    // 完成构造和后续初始化
    Monster->FinishSpawning(SpawnTransform);
}
```

---

# 第三部分：动作战斗系统

## 12. 如何实现动作游戏中的攻击连招？

**★★★★★【面经】**

### 参考答案

连招可以使用技能状态机或者连招图实现。

每个攻击节点包含：

- 动画资源。
- 攻击生效时间。
- 输入缓存时间。
- 下一段连招窗口。
- 可取消窗口。
- 体力消耗。
- 后续技能节点。

```mermaid
flowchart TD
    A["待机"] --> B["普攻第一段"]
    B --> C["普攻第二段"]
    C --> D["普攻第三段"]
    B --> E["闪避"]
    C --> E
    D --> F["重击终结"]
    D --> G["后摇"]
    F --> G
    G --> A
    E --> A
```

### 为什么需要输入缓存？

假设第一段普攻持续时间为 0.8 秒。

| 时间 | 状态 |
|---|---|
| 0～0.2秒 | 前摇 |
| 0.2～0.4秒 | 攻击判定 |
| 0.4～0.6秒 | 接受下一段输入 |
| 0.6～0.8秒 | 后摇 |

如果玩家在 0.35 秒按下攻击键，可以先缓存输入，在 0.4 秒连招窗口开启时消费。

```cpp
void UCombatComponent::OnAttackInput()
{
    // 记录输入时间
    LastAttackInputTime = GetWorld()->GetTimeSeconds();

    bHasBufferedAttack = true;

    TryConsumeAttackInput();
}
```

消费输入时需要判断缓存是否过期、当前节点是否允许转移，以及是否已经消费过该次输入。

### 追问：如何避免低帧率跳过连招窗口？

使用上一帧和当前帧的时间区间判断是否经过窗口。

```cpp
// 连续正向播放时判断是否经过窗口
bool bCrossedWindow =
    PreviousTime < WindowEnd &&
    CurrentTime >= WindowStart;
```

发生循环播放、跳转和倒放时，需要单独处理时间区间。

---

## 13. 如何实现技能取消、闪避取消和切人取消？

**★★★★★【岗位推演】**

### 参考答案

技能取消需要显式描述当前技能允许被哪些行为打断。

例如：

| 当前状态 | 普攻 | 闪避 | 切人 | 受击 |
|---|---|---|---|---|
| 普攻前摇 | 否 | 是 | 是 | 是 |
| 普攻生效 | 否 | 视配置 | 视配置 | 视霸体 |
| 普攻后摇 | 是 | 是 | 是 | 是 |
| 大招演出 | 否 | 否 | 否 | 视配置 |
| 死亡 | 否 | 否 | 否 | 否 |

可以通过 GameplayTag 和优先级系统表达。

```cpp
bool UCombatComponent::CanCancel(
    FGameplayTag NextAction) const
{
    if (bIsDead)
    {
        return false;
    }

    return AllowedCancelTags.HasTag(NextAction);
}
```

### 最重要的部分

技能取消必须执行统一清理流程。

- 关闭攻击碰撞。
- 移除临时状态标签。
- 结束位移。
- 清理动画委托。
- 清理定时器。
- 恢复角色移动权限。
- 处理已经消耗的资源。
- 结束相关异步任务。

否则很容易出现无限霸体、无法移动、攻击判定残留等问题。

---

## 14. GAS 底层由哪些部分组成？技能是如何激活的？

**★★★★★【岗位推演】**

| GAS组件 | 中文含义 | 作用 |
|---|---|---|
| ASC | 能力系统组件 | 管理技能、属性和效果 |
| GameplayAbility | 游戏能力 | 技能执行逻辑 |
| GameplayAbilitySpec | 技能授予记录 | 保存授予信息、等级、激活状态等 |
| GameplayEffect | 游戏效果 | 修改属性、实现Buff |
| GameplayEffectSpec | 效果运行时规格 | 保存实际效果参数 |
| AttributeSet | 属性集合 | 定义角色属性 |
| GameplayTag | 游戏标签 | 表达状态及条件 |
| GameplayCue | 游戏表现事件 | 特效、音效等 |
| AbilityTask | 技能异步任务 | 等待动画、事件和目标数据 |

### 典型激活流程

```mermaid
flowchart TD
    A["玩家输入"] --> B["TryActivateAbility"]
    B --> C["查找AbilitySpec"]
    C --> D["CanActivateAbility"]
    D --> E{"条件是否满足"}
    E -->|否| F["激活失败"]
    E -->|是| G["ActivateAbility"]
    G --> H["CommitAbility"]
    H --> I["执行技能任务"]
    I --> J["应用GameplayEffect"]
    J --> K["EndAbility"]
```

`CommitAbility` 的调用时机通常由技能实现决定，可以根据玩法设计调整。

### AbilitySpec 和 Ability 有什么区别？

- Ability 描述技能如何执行。
- AbilitySpec 描述某个 ASC 被授予的这项技能及其相关运行时信息。
- 同一个技能类可以被多个角色授予，每次授予都可以有各自的 Spec。
- Ability 的实际实例数量还受到实例化策略影响。

### 追问：GAS 如何预测？

本地预测策略允许客户端先执行可预测部分，再由服务器进行验证。预测键可以关联预测操作和服务器结果，但任意自定义业务逻辑都需要自行考虑拒绝后的恢复处理。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-gameplay-abilities-in-unreal-engine?utm_source=chatgpt.com)

---

## 15. 如何设计 Buff 系统？多个 Buff 如何叠加？

**★★★★★【岗位推演】**

### 参考答案

Buff 系统分为静态配置和运行时实例。

```cpp
struct FBuffInstance
{
    int32 BuffID;

    // 当前层数
    int32 StackCount;

    // 剩余时间
    float RemainingTime;

    // Buff来源
    TWeakObjectPtr<AActor> Source;
};
```

需要支持以下叠加策略。

| 策略 | 示例 |
|---|---|
| 刷新持续时间 | 再次中毒后刷新时间 |
| 增加层数 | 每层提升5%攻击力 |
| 独立存在 | 不同来源的持续伤害 |
| 覆盖 | 高级Buff覆盖低级Buff |
| 互斥 | 冰冻和某些特殊状态互斥 |

### 属性如何计算？

假设项目采用以下规则。

\[
最终攻击力=(基础攻击力+固定加成)
\times(1+百分比加成总和)
\times独立倍率
\]

例如：

- 基础攻击力 1000。
- 固定攻击力增加 200。
- 两个攻击加成分别为 20% 和 30%。
- 独立倍率 1.1。

最终结果：

\[
(1000+200)\times1.5\times1.1=1980
\]

### 追问：Buff 移除时直接减去原来的属性可以吗？

复杂系统中容易出错，尤其涉及百分比、覆盖、属性上限和计算顺序时。

更合理的方案是保存基础属性和修改器列表。当修改器变化时，标记相关属性需要重新计算。

---

## 16. 如何解决高速武器攻击穿透、漏判和重复命中？

**★★★★★【岗位推演】**

### 问题原因

假设武器移动速度为 30m/s。

在 30 FPS 下，每帧移动：

\[
30\times\frac{1}{30}=1m
\]

如果只检测当前帧武器位置，可能直接跳过敌人。

### 解决方案

1. 在武器上设置多个 Socket（骨骼挂点）。
2. 保存上一帧各个采样点的位置。
3. 对上一帧和当前帧之间进行 Sphere Sweep（球体扫掠）。
4. 高速旋转时进行额外时间采样。
5. 对本次攻击已命中的对象进行去重。

```cpp
TArray<FHitResult> Hits;

FCollisionQueryParams Params;
Params.AddIgnoredActor(GetOwner());

GetWorld()->SweepMultiByChannel(
    Hits,
    PreviousPosition,             // 上一次位置
    CurrentPosition,              // 当前位置
    FQuat::Identity,
    ECC_GameTraceChannel1,
    FCollisionShape::MakeSphere(10.f),
    Params
);
```

### 重复命中如何处理？

```cpp
TSet<TWeakObjectPtr<AActor>> HitActors;
```

以一次攻击的伤害段为单位管理命中集合。

多段技能应使用独立的伤害段编号，保证第二段可以再次命中。

### 追问：为什么扫掠仍然可能漏判？

武器旋转产生的是弧形轨迹，简单地连接前后两帧的刀尖位置得到的是直线。

因此需要根据旋转角度、刀刃长度或最大运动距离增加采样，并保证服务器判定所依赖的骨骼姿势得到正确更新，或者使用预烘焙的攻击轨迹。

---

## 17. 如何实现完美闪避、弹反、霸体和韧性？

**★★★★★【岗位推演】**

建议将它们设计为不同的战斗规则。

| 机制 | 原理 |
|---|---|
| 无敌帧 | 指定时间内拒绝特定伤害 |
| 完美闪避 | 攻击威胁与精准闪避窗口重合 |
| 弹反 | 可弹反攻击与格挡窗口匹配 |
| 霸体 | 抑制部分受击动作或打断 |
| 韧性 | 累积削韧并触发破韧 |
| 破韧 | 进入特殊硬直或虚弱状态 |

### 完美闪避示例

```cpp
if (bAttackWouldHit &&
    bInPerfectDodgeWindow &&
    !bPerfectDodgeTriggered)
{
    TriggerPerfectDodge();

    bPerfectDodgeTriggered = true;

    return;
}
```

### 追问：开启无敌帧后为什么还能检测到完美闪避？

因为可以保留攻击威胁检测，在伤害结算阶段拒绝伤害。

如果直接关闭所有碰撞，系统可能连攻击是否本应命中都无法获知。

---

## 18. 如何实现动作游戏的打击感？

**★★★★★【岗位推演】**

打击感通常由多个系统共同决定。

| 技术 | 作用 |
|---|---|
| Hit Stop（顿帧） | 强化命中瞬间的重量感 |
| Camera Shake（镜头震动） | 强化冲击 |
| Hit Reaction（受击反馈） | 表达攻击方向和力度 |
| 击退、击飞 | 表达物理作用 |
| 命中特效 | 表达攻击位置、类型 |
| 音效 | 强化材质和力量差异 |
| 动画速度调整 | 强化蓄力和爆发 |
| 手柄震动 | 提供触觉反馈 |

### 顿帧如何实现？

可以短时间调整攻击者和受击者的动画播放速度，或者控制特定对象的时间推进。

### 为什么多人游戏不建议随意使用全局时间膨胀？

全局时间膨胀会影响大量无关对象、技能计时和游戏模拟。

多人游戏通常需要区分：

- 本地视觉表现时间。
- 权威战斗逻辑时间。
- 网络同步时间。

顿帧还应设计最大持续时间和重复触发规则，避免多目标攻击导致长时间停顿。

---

# 第四部分：动画与角色移动

## 19. Root Motion 和普通角色移动有什么区别？

**★★★★★【岗位推演】**

| 对比 | Root Motion（根运动） | 普通角色移动 |
|---|---|---|
| 位移来源 | 动画根骨骼 | 代码、输入、速度计算 |
| 动画匹配 | 通常更自然 | 需要匹配播放速率 |
| 控制灵活性 | 相对受动画约束 | 较高 |
| 应用场景 | 突进、处决、攻击 | 行走、跑步、常规跳跃 |
| 网络处理 | 需要同步运动来源及状态 | 可使用常规移动预测 |

### Root Motion 原理

提取动画在两个时间点之间的根骨骼变换，将其转换成角色运动数据，再由移动组件处理位移与碰撞。

### 如何处理攻击滑步？

- 调整根运动距离。
- 使用 Motion Warping（运动扭曲）。
- 根据实际速度调整动画播放速率。
- 使用距离匹配。
- 使用脚部 IK 修正接地。
- 避免动画和代码重复施加同一段位移。

---

## 20. UE CharacterMovementComponent 底层移动流程是什么？

**★★★★★【岗位推演】**

典型的角色移动调用关系如下。

```mermaid
flowchart TD
    A["TickComponent"] --> B["PerformMovement"]
    B --> C["StartNewPhysics"]
    C --> D{"MovementMode"}
    D --> E["PhysWalking"]
    D --> F["PhysFalling"]
    D --> G["PhysCustom"]
    E --> H["CalcVelocity"]
    H --> I["MoveAlongFloor"]
    I --> J["碰撞处理与StepUp"]
    J --> K["FindFloor"]
```

实际调用路径会随网络角色、移动模式和根运动状态变化。

| 函数 | 作用 |
|---|---|
| `PerformMovement` | 执行移动模拟 |
| `StartNewPhysics` | 根据移动模式选择处理函数 |
| `PhysWalking` | 地面移动 |
| `PhysFalling` | 空中运动 |
| `CalcVelocity` | 速度计算 |
| `FindFloor` | 地面检测 |
| `StepUp` | 台阶跨越 |
| `SlideAlongSurface` | 沿碰撞面滑动 |

### 追问：为什么不直接使用 SetActorLocation 实现突进？

直接设置位置可能绕过部分常规移动模拟、速度计算及网络预测流程。

对于需要碰撞和网络同步的突进，可以考虑：

- 自定义 MovementMode。
- Root Motion。
- Root Motion Source。
- 扩展 CharacterMovement 的预测数据。

---

## 21. 动画蓝图每帧是如何更新的？如何优化大量角色动画？

**★★★★★【岗位推演】**

动画流程通常包含：

1. Update（更新动画状态和权重）。
2. Evaluate（求值生成骨骼姿势）。
3. 计算骨骼最终变换。
4. 更新蒙皮相关数据。
5. 提交渲染。

### 优化方案

| 方法 | 原理 |
|---|---|
| 多线程动画更新 | 将符合条件的计算放到工作线程 |
| URO | 降低部分角色动画更新频率 |
| Animation Budget Allocator | 按预算分配动画更新资源 |
| Animation Sharing | 多角色共享动画计算 |
| 骨骼LOD | 减少远距离参与计算的骨骼 |
| Fast Path | 减少部分动画蓝图虚拟机调用 |
| 可见性裁剪 | 降低不可见角色的更新成本 |

### 追问：角色不可见时直接停止骨骼更新可以吗？

要考虑游戏逻辑依赖。

如果服务器或客户端依赖骨骼 Socket 进行武器攻击检测，停止骨骼更新可能导致碰撞判定错误。

因此，需要区分纯表现动画和参与游戏逻辑的骨骼数据。

---

# 第五部分：网络同步

## 22. UE网络同步使用TCP还是UDP？为什么？

**★★★★★【面经】**

UE 传统 IP 游戏网络复制通常基于 UDP，并在引擎层提供所需的可靠传输能力。

| 对比 | TCP | UDP |
|---|---|---|
| 连接 | 面向连接 | 无连接数据报 |
| 可靠性 | 可靠有序字节流 | 默认无可靠保证 |
| 丢包 | 自动重传 | 应用层自行决定 |
| 数据边界 | 字节流 | 数据报 |
| 实时游戏 | 可能发生队头阻塞 | 方便定制实时传输策略 |

例如角色位置同步。

- 第一次发送位置 10。
- 第二次发送位置 12。
- 第三次发送位置 15。

如果位置 12 对应的数据丢失，很多情况下直接使用更新的位置 15 更有价值。

### UDP 如何实现可靠传输？

- 序列号。
- ACK（确认应答）。
- 超时重传。
- 重复包过滤。
- 必要的顺序控制。

### UE中如何选择？

| 数据 | 推荐方案 |
|---|---|
| 角色移动 | CharacterMovement网络预测及移动同步 |
| 血量 | 权威属性复制 |
| 持久Buff状态 | 状态复制 |
| 关键技能请求 | 根据协议选择可靠请求或带冗余的输入同步 |
| 普通命中特效 | 可丢失事件 |
| 登录、支付 | 通常使用可靠的业务协议 |

可靠 RPC 不宜每帧大量发送，否则可能造成可靠队列积压。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/networking-overview?application_version=4.27\&lang=en-US\&utm_source=chatgpt.com)

---

## 23. 客户端预测失败后，服务器如何进行矫正？

**★★★★★【面经延伸】**

假设客户端预测位置为 10，服务器确认对应时刻的位置为 9.5。

### 示例流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>C: 输入并预测移动到10
    C->>S: 发送移动输入
    C->>C: 保存后续移动记录
    S->>S: 模拟结果为9.5
    S-->>C: 返回对应时刻的权威状态
    C->>C: 恢复到9.5
    C->>C: 重放尚未确认的移动
    C->>C: 根据需要平滑视觉误差
```

### UE中的核心数据

- `FSavedMove_Character`：保存客户端历史移动。
- `FNetworkPredictionData_Client_Character`：客户端预测相关数据。
- `ServerMove` / `ServerMovePacked`：传递移动信息。
- `ClientAdjustPosition` 等路径：处理服务器位置调整。
- `ClientUpdatePositionAfterServerUpdate`：处理校正后的历史移动重放。

具体实现随引擎版本变化。Epic 的 Character Movement 文档中详细介绍了移动记录、服务器验证和网络平滑机制。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/character-movement-component?application_version=4.27\&utm_source=chatgpt.com)

### 追问：逻辑位置是9.5，视觉位置还是10，攻击检测用哪个？

权威攻击判定应使用服务器认可的逻辑状态或历史回溯状态。

本地客户端可以根据预测状态提前播放命中特效。

需要注意，重放后客户端的当前逻辑位置可能已经不再是 9.5；9.5 是服务器确认的历史时刻位置。

---

## 24. 如何保证30帧和120帧玩家的攻击判定公平？

**★★★★★【面经】**

这是库洛客户端公开面经出现过的玩法问题。[nowcoder.com](https://www.nowcoder.com/feed/main/detail/ee39c0f98def410d88844d01e6b61e4e?utm_source=chatgpt.com)

### 参考答案

1. 使用真实时间或固定模拟时间表达技能规则。
2. 服务器统一验证攻击频率、冷却和技能时间。
3. 高速运动使用扫掠检测。
4. 使用时间区间判断是否跨越攻击窗口。
5. 为低帧率进行必要的子步处理。
6. 对射击或特定近战攻击使用延迟补偿。

错误写法：

```cpp
// 每帧移动10单位
Position += Direction * 10.f;
```

正确的基础写法：

```cpp
// 根据实际经过的时间计算位移
Position += Direction * Speed * DeltaTime;
```

但仅仅乘以 `DeltaTime` 仍然无法解决碰撞离散误差、输入采样差异和数值积分误差，需要根据玩法进一步处理。

---

## 25. 多人动作游戏如何实现延迟补偿？

**★★★★★【岗位推演】**

服务器保存一段有限长度的历史记录。

```cpp
struct FHistoryFrame
{
    double ServerTime;

    FVector Location;
    FQuat Rotation;

    // 历史碰撞体数据
    TArray<FTransform> HitBoxTransforms;
};
```

攻击发生时：

1. 客户端发送攻击请求和时间信息。
2. 服务器校验请求是否合法。
3. 将攻击时间映射到服务器时间。
4. 找到相邻历史快照。
5. 插值得到目标历史碰撞体。
6. 在历史状态下执行命中检测。
7. 根据规则结算伤害。

### 为什么不能无限回溯？

- 增加服务器内存和计算开销。
- 造成被攻击者躲进掩体后仍被击中的问题。
- 客户端时间信息不能完全信任。
- 可能破坏闪避、弹反等时序规则。

因此需要限制最大回溯范围，并定义攻击和防御状态的统一判定规则。

---

# 第六部分：物理、碰撞与AI

## 26. 场景中有100个箱子，如何避免两两进行碰撞检测？

**★★★★★【面经】**

100个对象两两检测需要：

\[
\frac{100\times99}{2}=4950
\]

如果是10000个对象，将接近5000万次。

### 参考答案

碰撞检测一般分为以下几个阶段。

```mermaid
flowchart TD
    A["全部碰撞对象"] --> B["碰撞通道与规则过滤"]
    B --> C["Broad Phase 宽阶段"]
    C --> D["可能相交的候选对象"]
    D --> E["Narrow Phase 窄阶段"]
    E --> F["接触点和穿透信息"]
    F --> G["碰撞响应或事件"]
```

| 算法 | 作用 |
|---|---|
| Uniform Grid | 均匀网格划分 |
| Spatial Hash | 空间哈希 |
| Octree | 八叉树 |
| BVH | 包围体层次结构 |
| Dynamic AABB Tree | 动态包围盒树 |
| Sweep and Prune | 扫描裁剪 |

宽阶段快速排除不可能相交的对象。

窄阶段再使用具体几何检测、SAT、GJK 等算法判断是否真正相交。

需要区分这些通用算法和不同 UE 版本物理引擎的具体实现。

---

## 27. 一个物体同时跨越八叉树的多个节点，应该怎么办？

**★★★★★【面经】**

### 方案一：存储在能够完整容纳它的父节点

优点：

- 不需要重复存储。
- 更新和删除简单。

缺点：

- 大量跨区物体可能集中在上层。
- 查询时必须检查路径上的父节点对象。

### 方案二：同时存储在多个子节点

优点是局部查询比较直接。

缺点是需要额外内存、重复更新和查询结果去重。

### 方案三：松散八叉树 Loose Octree

适当扩大子节点的实际包围范围，让跨越边界的小物体仍然可以存放在一个节点中。

可以减少物体在边界附近频繁重新插入的情况，代价是节点重叠增加，候选对象可能增多。

### 社招加分回答

如果场景中大量对象持续运动，而且大小差异明显，我还会比较动态 AABB 树、空间哈希和松散八叉树的实际查询及更新成本。

---

## 28. 如何实现AI视觉感知？如何避免大量射线检测？

**★★★★★【面经】**

### 参考答案

采用分阶段过滤。

```mermaid
flowchart TD
    A["场景所有对象"] --> B["空间结构查询附近对象"]
    B --> C["阵营及存活状态过滤"]
    C --> D["距离平方判断"]
    D --> E["点乘判断视野角度"]
    E --> F["射线检测遮挡"]
    F --> G["更新AI感知结果"]
```

```cpp
FVector ToTarget =
    TargetLocation - AILocation;

// 距离平方，避免开平方
if (ToTarget.SizeSquared() > SightRadius * SightRadius)
{
    return false;
}

// 判断目标是否在视野角度内
float Dot = FVector::DotProduct(
    Forward.GetSafeNormal(),
    ToTarget.GetSafeNormal()
);

if (Dot < FMath::Cos(
    FMath::DegreesToRadians(HalfFOV)))
{
    return false;
}

// 最后才执行开销相对更高的遮挡检测
return CheckLineOfSight();
```

### 大量AI如何进一步优化？

- 怪物分帧感知。
- 根据距离调整感知频率。
- 同阵营共享部分感知结果。
- 限制每帧射线数量。
- 缓存近期视线结果。
- 对低优先级目标延迟处理。

---

# 第七部分：性能优化与资源管理

## 29. 游戏突然从60帧降到30帧，你如何定位？

**★★★★★【岗位推演】**

先将帧率转换成帧时间。

| FPS | 帧时间 |
|---|---:|
| 120 | 8.33ms |
| 60 | 16.67ms |
| 45 | 22.22ms |
| 30 | 33.33ms |

### 第一步：判断瓶颈

```text
stat unit
stat game
stat gpu
stat anim
stat scenerendering
```

| 指标 | 含义 |
|---|---|
| Game | 游戏线程 |
| Draw | 渲染线程 |
| RHIT | RHI线程，取决于运行环境 |
| GPU | GPU执行时间 |
| Frame | 整体帧时间 |

### 第二步：使用专业分析工具

| 工具 | 用途 |
|---|---|
| Unreal Insights | CPU、线程、任务、加载分析 |
| Memory Insights | 内存分配追踪 |
| ProfileGPU | GPU各阶段耗时 |
| RenderDoc | 渲染帧分析 |
| MemReport | 内存统计 |
| Android GPU Inspector | Android GPU分析 |

### 第三步：根据瓶颈优化

| 瓶颈 | 优化方向 |
|---|---|
| Game Thread | Tick、AI、动画、碰撞、GC |
| Render Thread | Draw Call、渲染状态、场景对象数量 |
| GPU | 阴影、透明、材质、后处理 |
| 内存 | 资源依赖、重复加载、对象生命周期 |
| 偶发卡顿 | 同步加载、PSO、GC、线程等待 |

### 追问：Game 10ms，Draw 8ms，GPU 20ms，多少帧？

在流水线正常重叠、没有其他限制的理想情况下：

\[
FPS\approx\frac{1000}{20}=50
\]

各线程耗时不能简单相加。

---

## 30. 为什么第一次释放技能会卡顿，第二次就不会？

**★★★★★【岗位推演】**

常见原因如下。

| 原因 | 解决方案 |
|---|---|
| 动画第一次加载 | 提前异步加载 |
| 特效第一次加载 | 预加载及预热 |
| 材质资源初始化 | 提前准备必要资源 |
| PSO首次创建 | PSO缓存或预缓存 |
| 首次创建大量对象 | 合理预创建 |
| Niagara首次激活 | 控制初始化开销 |
| 同步加载资源依赖 | 检查硬引用链 |

### PSO是什么？

PSO 即 Pipeline State Object，图形管线状态对象。

通常包含着色器、混合状态、深度模板状态、光栅化状态、顶点输入和渲染目标格式等信息。

即使 Shader 已经完成离线编译，运行时首次创建某种管线状态仍可能产生明显耗时。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/optimizing-rendering-with-pso-caches-in-unreal-engine?utm_source=chatgpt.com)

### 社招回答重点

用冷启动和重复释放技能两组测试数据进行对比，再在 Unreal Insights 中寻找卡顿帧对应的资源加载、线程等待和管线创建事件。

---

## 31. 如何设计大型游戏的技能资源异步加载系统？

**★★★★★【岗位推演】**

### 问题

如果技能配置直接硬引用动画、特效、音效，加载角色配置时可能将大量资源同时加载进内存。

### 解决方案

使用软引用。

```cpp
USTRUCT(BlueprintType)
struct FSkillConfig
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere)
    int32 SkillID;

    // 动画软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UAnimMontage> Montage;

    // 特效软引用
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UNiagaraSystem> Effect;
};
```

通过 `AssetManager` 和 `StreamableManager` 异步请求。

```cpp
FStreamableManager& Manager =
    UAssetManager::GetStreamableManager();

LoadHandle = Manager.RequestAsyncLoad(
    SkillConfig.Montage.ToSoftObjectPath(),
    FStreamableDelegate::CreateUObject(
        this,
        &USkillComponent::OnSkillLoaded)
);
```

### 资源分级

| 加载阶段 | 资源 |
|---|---|
| 游戏启动 | 通用配置、基础UI |
| 角色进入队伍 | 常用动作、基础技能 |
| 进入战斗 | 战斗技能、受击表现 |
| Boss接近 | Boss技能、动画及特效 |
| 离开区域 | 释放不再需要的持有关系 |

### 追问：异步加载完成后角色已经死亡怎么办？

- 使用弱引用检查目标。
- 检查请求是否已经取消。
- 比较请求编号或角色代数。
- 回调中再次检查业务状态。
- 正确管理加载 Handle 的生命周期。

软引用和异步加载不会自动解决资源被其他硬引用长期持有的问题。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/asynchronous-asset-loading?application_version=4.27\&utm_source=chatgpt.com)

---

## 32. 《鸣潮》这类开放世界游戏如何进行移动端渲染优化？

**★★★★★【岗位推演，结合官方技术分享】**

库洛在虚幻引擎官方采访中介绍过移动端单通道延迟渲染、植被分级、Imposter 管理、Niagara 和多线程优化等技术。[Unreal Engine](https://www.unrealengine.com/developer-interviews/exploring-the-post-apocalyptic-charm-of-asg-open-worlds-in-wuthering-waves?lang=zh-CN\&utm_source=chatgpt.com)

### 参考答案

| 优化方向 | 实现方案 |
|---|---|
| 渲染管线 | 移动端适配的延迟渲染 |
| 带宽 | 利用适用硬件的片上存储，减少GBuffer外部读写 |
| 场景 | HLOD、实例化、遮挡剔除 |
| 植被 | Billboard、Imposter、LOD |
| 阴影 | 降低更新频率、分辨率及投射距离 |
| 材质 | 控制纹理采样、指令数、Shader变体 |
| 特效 | 限制粒子数量及透明覆盖面积 |
| 抗锯齿 | TAA、TAAU等时域方案 |
| 分辨率 | 动态分辨率 |
| CPU | 动画分级、线程并行、对象裁剪 |

### 追问：为什么移动端延迟渲染可能有优势？

传统延迟渲染需要读写多张 GBuffer，可能带来较大显存带宽压力。

部分移动 GPU 使用 Tile-Based Rendering（分块渲染）。在硬件和图形 API 支持的情况下，可以利用片上存储完成几何和光照阶段，减少外部内存访问。

### 追问：Billboard 和 Imposter 有什么区别？

- Billboard（公告板）通常使用面向摄像机的平面模拟复杂模型。
- Imposter（替身渲染）通常预先烘焙多个观察方向的信息，再根据视角选择或混合结果。

库洛公开介绍过针对不同平台采用不同层级的树木模型、Billboard 和 Imposter 策略。[Unreal Engine](https://www.unrealengine.com/developer-interviews/exploring-the-post-apocalyptic-charm-of-asg-open-worlds-in-wuthering-waves?lang=zh-CN\&utm_source=chatgpt.com)

---

# 三、校招篇（18道）

这一部分大多来自公开库洛面经。即使准备社招，也建议全部掌握，尤其是内存布局、哈希表、数学和算法。

## 33. 一个类有5个char，再增加一个int和一个虚函数，大小是多少？

**★★★★★【面经】**

假设64位平台，指针8字节，`int` 为4字节，使用常见默认对齐规则。

```cpp
struct A
{
    char Data[5];
};
```

大小通常为5字节。

```cpp
struct B
{
    char Data[5];
    int Value;
};
```

大小通常为12字节。

```cpp
struct C
{
    char Data[5];
    int Value;

    virtual void Func() {}
};
```

大小通常为24字节。

| 内容 | 占用 |
|---|---:|
| 虚表指针 | 8 |
| char数组 | 5 |
| 对齐填充 | 3 |
| int | 4 |
| 尾部填充 | 4 |
| 合计 | 24 |

普通非虚成员函数通常不会增加对象大小。增加更多虚函数通常也不会为同一个多态子对象增加新的虚表指针。

---

## 34. Map 和 Unordered_map 底层有什么区别？

**★★★★★【面经】**

| 对比 | std::map | std::unordered_map | UE TMap |
|---|---|---|---|
| 底层 | 通常红黑树 | 哈希表 | 哈希结构，基于TSet等实现 |
| 有序 | 按比较器排序 | 无序 | 默认无序 |
| 查找 | O(log n) | 平均O(1) | 平均O(1) |
| 最坏查找 | O(log n) | O(n) | O(n) |
| 范围查询 | 适合 | 不适合 | 不适合有序范围查询 |

需要按照 Key 有序遍历，可以选择 `std::map`。

通过技能 ID 快速查找技能配置，通常更适合哈希结构。

---

## 35. 一个结构体包含ID和名称，如何作为Map的Key？

**★★★★★【面经】**

`std::map` 需要满足严格弱序的比较规则。

```cpp
struct FItemKey
{
    int ID;
    std::string Name;

    bool operator<(const FItemKey& Other) const
    {
        return std::tie(ID, Name) <
               std::tie(Other.ID, Other.Name);
    }
};
```

UE 的 `TMap` 可以提供相等比较和哈希函数。

```cpp
struct FItemKey
{
    int32 ID;
    FName Name;

    bool operator==(const FItemKey& Other) const
    {
        return ID == Other.ID &&
               Name == Other.Name;
    }

    friend uint32 GetTypeHash(
        const FItemKey& Key)
    {
        return HashCombine(
            GetTypeHash(Key.ID),
            GetTypeHash(Key.Name));
    }
};
```

**关键点：** 两个相等的 Key 必须拥有相同的哈希值。如果业务中 ID 已经唯一，可以直接使用 ID 作为 Key。

---

## 36. 哈希冲突如何解决？开放寻址法删除元素时为什么不能直接置空？

**★★★★★【面经】**

常见方法：

- 链地址法。
- 开放寻址法。
- 线性探测。
- 二次探测。
- 双重哈希。

假设 A、B、C 的哈希位置都是3，经过线性探测后：

| 下标 | 数据 |
|---|---|
| 3 | A |
| 4 | B |
| 5 | C |

如果直接将下标4置为空，查找 C 时可能在这里提前结束。

解决方案：

- 使用 Tombstone（删除标记）。
- 使用适合该探测策略的后移删除法。
- 在删除标记过多后重新构建哈希表。

---

## 37. 快速排序和堆排序有什么区别？

**★★★★★【面经】**

| 对比 | 快速排序 | 堆排序 |
|---|---|---|
| 平均时间 | O(n log n) | O(n log n) |
| 最坏时间 | O(n²) | O(n log n) |
| 额外空间 | 常规递归平均O(log n) | 迭代实现O(1) |
| 稳定性 | 不稳定 | 不稳定 |
| 缓存局部性 | 通常较好 | 通常较差 |

堆排序流程：

1. 将数组建立为最大堆。
2. 将堆顶和末尾元素交换。
3. 缩小有效堆范围。
4. 对新堆顶进行向下调整。
5. 重复直到排序完成。

建堆的时间复杂度为 **O(n)**。

---

## 38. 不考虑额外空间，最快的排序算法是什么？

**★★★★☆【面经】**

需要先明确数据类型和取值范围。

| 算法 | 时间复杂度 | 适用条件 |
|---|---|---|
| 计数排序 | O(n+k) | 整数取值范围较小 |
| 基数排序 | O(d(n+k)) | 可按固定数位拆分 |
| 桶排序 | 满足分布条件时平均可达线性 | 数据分布适合分桶 |
| 比较排序 | 一般情况下有Ω(n log n)比较下界 | 仅依靠元素比较 |

不能脱离数据范围直接断言某种排序永远最快。

---

## 39. 如何判断一个物体在角色前后左右？

**★★★★★【面经】**

### 前后使用点乘

\[
A\cdot B=|A||B|\cos\theta
\]

### 左右可以使用叉乘或右向量点乘

```cpp
FVector ToTarget =
    TargetLocation - ActorLocation;

// 水平面上判断方向
ToTarget.Z = 0.f;
ToTarget.Normalize();

float ForwardDot = FVector::DotProduct(
    GetActorForwardVector(),
    ToTarget);

float RightDot = FVector::DotProduct(
    GetActorRightVector(),
    ToTarget);
```

| 判断 | 结果 |
|---|---|
| ForwardDot > 0 | 前方 |
| ForwardDot < 0 | 后方 |
| RightDot > 0 | 右边 |
| RightDot < 0 | 左边 |

对于存在俯仰或翻滚的角色，需要根据玩法选择水平投影后的局部坐标轴。

---

## 40. 如何判断一个点是否在三角形内部？

**★★★★★【面经】**

可以使用叉乘同向法或者重心坐标法。

二维平面中依次计算：

\[
C_1=(B-A)\times(P-A)
\]

\[
C_2=(C-B)\times(P-B)
\]

\[
C_3=(A-C)\times(P-C)
\]

如果三个叉乘标量结果同号，点就在三角形内部。

允许边界时，可以接受接近零的结果。

还要考虑：

- 浮点精度误差。
- 三角形退化。
- 三维情况下点是否位于三角形平面上。

---

## 41. 如何求平面上一组点的最小凸包？

**★★★★☆【面经】**

可使用 Andrew 单调链算法。

1. 根据 X、Y 坐标排序。
2. 从左到右构造下凸包。
3. 使用叉乘判断转向。
4. 不满足凸性时弹出栈顶。
5. 从右到左构造上凸包。
6. 合并上下凸包。

时间复杂度：

\[
O(n\log n)
\]

空间复杂度：

\[
O(n)
\]

游戏中的用途包括简化碰撞轮廓、计算包围区域和生成导航相关几何数据。

---

## 42. 如何在角色周围5米圆形范围内均匀随机生成一个点？

**★★★★★【面经】**

直接在 `[0,R]` 均匀随机半径，会导致圆心附近的点更加密集。

因为圆形面积满足：

\[
S=\pi r^2
\]

正确的半径采样公式：

\[
r=R\sqrt{U}
\]

其中 \(U\) 为 `[0,1]` 上均匀分布的随机数。

```cpp
// UE默认长度单位为厘米
float Radius = 500.f;

float Angle =
    FMath::FRand() * 2.f * PI;

float Distance =
    Radius * FMath::Sqrt(FMath::FRand());

FVector Offset(
    Distance * FMath::Cos(Angle),
    Distance * FMath::Sin(Angle),
    0.f
);

FVector Result = ActorLocation + Offset;
```

如果用于怪物生成，还要额外检查地面、通行性、导航区域和碰撞。

---

## 43. A*寻路算法的原理是什么？

**★★★★★【面经】**

核心公式：

\[
F(n)=G(n)+H(n)
\]

| 参数 | 含义 |
|---|---|
| G | 起点到当前节点的实际累计成本 |
| H | 当前节点到终点的估计成本 |
| F | 经过当前节点到终点的估计总成本 |

主要流程：

1. 将起点加入 Open List（开放列表）。
2. 取出 F 值最小的节点。
3. 检查是否到达终点。
4. 遍历相邻节点。
5. 更新代价和父节点。
6. 重复处理。
7. 回溯生成路径。

### 追问：A*一定能找到最短路径吗？

需要满足相应条件。

例如启发函数不能高估真实剩余成本，使用不重新打开已关闭节点的常见图搜索实现时，还需要考虑启发函数的一致性。

当 `H=0` 时，A* 退化为 Dijkstra 算法。

---

## 44. 二维地图中有障碍，如何计算到达终点最少需要拆除多少个障碍？

**★★★★☆【面经】**

使用 **0-1 BFS（双端队列广度优先搜索）**。

- 进入普通格子的成本为0。
- 进入障碍格子的成本为1。
- 成本为0的节点加入队首。
- 成本为1的节点加入队尾。

```cpp
if (NewDistance < Distance[Next])
{
    Distance[Next] = NewDistance;

    if (Cost == 0)
    {
        Queue.push_front(Next);
    }
    else
    {
        Queue.push_back(Next);
    }
}
```

对于四方向的 \(M\times N\) 网格，时间复杂度为：

\[
O(MN)
\]

普通 BFS 主要适用于边权相同的情况，这道题存在两种不同权重。

---

## 45. 如何判断链表有环并找到环入口？

**★★★★★【面经】**

使用快慢指针。

```cpp
ListNode* DetectCycle(ListNode* Head)
{
    ListNode* Slow = Head;
    ListNode* Fast = Head;

    while (Fast && Fast->next)
    {
        Slow = Slow->next;
        Fast = Fast->next->next;

        if (Slow == Fast)
        {
            ListNode* P = Head;

            while (P != Slow)
            {
                P = P->next;
                Slow = Slow->next;
            }

            return P;
        }
    }

    return nullptr;
}
```

### 为什么能够找到入口？

假设：

- 起点到环入口的距离为 \(a\)。
- 环入口到相遇点的距离为 \(b\)。
- 环长度为 \(L\)。

相遇时快指针比慢指针多走整数圈。

\[
2(a+b)=a+b+kL
\]

所以：

\[
a=kL-b
\]

从链表头和相遇点同时每次移动一步，就会在环入口相遇。

时间复杂度 O(n)，额外空间复杂度 O(1)。

---

## 46. 菱形继承有什么问题？虚继承如何解决？

**★★★★☆【面经】**

```cpp
class A
{
public:
    int Value;
};

class B : public A {};
class C : public A {};

class D : public B, public C {};
```

D 中包含两份 A 子对象。

访问 `Value` 时存在二义性。

```cpp
class B : virtual public A {};
class C : virtual public A {};
class D : public B, public C {};
```

使用虚继承后，D 中共享同一份 A 虚基类子对象。

代价可能包括：

- 额外布局信息。
- 基类地址计算。
- 更复杂的对象构造过程。

UE 的 UObject 体系通常采用单一 UObject 继承链，并结合接口和组件实现扩展。

---

## 47. Lambda 捕获有哪些方式？异步回调有什么风险？

**★★★★★【面经】**

| 捕获方式 | 含义 |
|---|---|
| `[=]` | 默认按值捕获 |
| `[&]` | 默认按引用捕获 |
| `[this]` | 捕获当前对象指针 |
| `[Value]` | 指定变量按值捕获 |
| `[&Value]` | 指定变量按引用捕获 |
| `[*this]` | C++17复制当前对象 |

危险示例：

```cpp
void Test()
{
    int Value = 100;

    RegisterCallback([&Value]()
    {
        // 回调执行时Value可能已经失效
        Print(Value);
    });
}
```

UE中异步回调可以使用弱引用。

```cpp
TWeakObjectPtr<UMyObject> WeakThis(this);

RegisterCallback([WeakThis]()
{
    if (UMyObject* Object = WeakThis.Get())
    {
        Object->Execute();
    }
});
```

对于 UObject 业务操作，还需要确保回调运行在允许访问该对象的线程上。

---

## 48. TCP如何保证可靠传输？

**★★★★☆【面经】**

主要机制：

- 序列号。
- 确认应答。
- 超时重传。
- 快速重传。
- 校验和。
- 滑动窗口。
- 流量控制。
- 拥塞控制。

### 三次握手

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: SYN
    S-->>C: SYN + ACK
    C->>S: ACK
    Note over C,S: 连接建立
```

三次握手用于双方确认通信能力并同步初始序列号等连接信息。

UDP 本身没有 TCP 这样的握手建立连接过程，但游戏可以在 UDP 上实现自己的连接协议。

---

## 49. LOD、Mipmap、HDR分别是什么？

**★★★★☆【面经】**

| 技术 | 中文 | 作用 |
|---|---|---|
| LOD | 多细节层次 | 根据屏幕占用等条件选择模型复杂度 |
| Mipmap | 多级渐远纹理 | 根据纹理采样范围选择适当分辨率 |
| HDR | 高动态范围 | 保存和处理更宽的亮度范围 |
| Tone Mapping | 色调映射 | 将场景亮度映射到目标显示范围 |

### Mipmap为什么可以提高性能？

远处物体只覆盖少量屏幕像素。使用降低分辨率的纹理层级可以改善纹理缓存命中，降低采样时的高频闪烁。

完整二维 Mipmap 链通常会比原始纹理额外占用约三分之一的存储空间，具体取决于尺寸和格式。

---

## 50. 如何实现敏感词过滤系统？

**★★★★☆【面经】**

使用 Trie（前缀树）。

如果只有英文小写字母，每个节点可以使用长度26的数组保存子节点。

如果需要支持中文和其他字符，可以使用稀疏映射。

```cpp
struct FTrieNode
{
    // 字符到子节点的映射
    TMap<TCHAR, TUniquePtr<FTrieNode>> Children;

    // 是否为一个完整词的末尾
    bool bIsEnd = false;
};
```

大量词条和长文本匹配时，可以进一步使用 AC 自动机（Aho-Corasick）。

实际项目还要考虑 Unicode 编码、字符规范化、大小写和词库热更新。

---

# 四、实习篇（10道）

以下以公开面经中的基础知识和实习岗位通用问题为主。

| 编号 | 面试题 | 参考答案 |
|---|---|---|
| 51 | struct 和 class 有什么区别？ | C++中主要区别是默认成员访问权限和默认继承权限。struct 默认 public，class 默认 private。 |
| 52 | 重载和重写有什么区别？ | 重载是同一作用域中函数名相同、参数列表不同。重写是派生类覆盖基类虚函数。 |
| 53 | 栈和堆有什么区别？ | 栈通常管理函数调用及自动存储期的局部数据。堆用于动态分配，生命周期由程序或资源管理机制控制。 |
| 54 | 什么情况下会栈溢出？ | 无限递归、递归深度过大、局部数组过大或线程栈容量不足。 |
| 55 | `const int*` 和 `int* const` 有什么区别？ | 前者限制通过指针修改所指数据，后者限制指针自身重新指向。 |
| 56 | 单例的懒汉模式如何保证线程安全？ | C++11开始可利用函数内静态对象的线程安全初始化，或使用 `std::call_once`。对象后续操作仍需考虑线程安全。 |
| 57 | Actor、Pawn、Character 有什么区别？ | Actor是场景对象基类，Pawn可被Controller控制，Character在Pawn基础上提供胶囊体、骨骼网格和角色移动能力。 |
| 58 | SpawnActor 和 NewObject 有什么区别？ | SpawnActor负责世界中Actor的生成流程。NewObject用于创建普通UObject及其派生对象。 |
| 59 | Tick 和 Timer 有什么区别？ | Tick适合按帧持续更新，Timer适合延迟和定期任务。Timer仍然受游戏线程调度与帧率影响。 |
| 60 | 如何将模型顶点转换到屏幕坐标？ | 依次经过模型变换、视图变换、投影变换、透视除法和视口变换。 |

---

# 五、库洛社招最值得准备的连续追问

下面这些是根据公开面经中的追问风格，额外整理的模拟面试问题。建议你按照真实面试方式练习。

## 专项一：战斗系统

| 追问 | 核心回答 |
|---|---|
| 你的技能系统为什么这样设计？ | 说明需求、扩展性和技术取舍 |
| 为什么使用GAS？ | 属性、效果、标签、预测等通用能力 |
| GAS有哪些缺点？ | 学习成本、调试复杂度、定制成本 |
| 一个技能如何被另一个技能打断？ | 标签、优先级、取消窗口 |
| 技能被打断后如何清理？ | 统一结束流程和资源释放 |
| 动画通知没有触发怎么办？ | 关键逻辑时间轴和结束兜底 |
| 服务器没有播放动画怎么办？ | 权威时间轴、必要骨骼更新或烘焙轨迹 |
| 如何处理多段攻击？ | 攻击实例ID、伤害段ID、命中去重 |

## 专项二：性能优化

| 追问 | 核心回答 |
|---|---|
| 为什么会卡顿？ | 先获取性能数据并判断瓶颈 |
| 如何判断CPU还是GPU瓶颈？ | stat unit、Insights、GPU分析 |
| 大量Actor为什么慢？ | Tick、组件更新、动画、碰撞、渲染提交 |
| 对象池一定有用吗？ | 分析创建成本和常驻内存成本 |
| 为什么Draw Call多会慢？ | 渲染提交、状态切换和驱动开销 |
| 为什么第一次释放技能卡？ | 异步加载、PSO、初始化 |
| 如何验证优化效果？ | 固定场景、同机型、帧时间分布、内存峰值 |

## 专项三：UE内存管理

| 追问 | 核心回答 |
|---|---|
| UObject为什么需要GC？ | 统一管理反射对象的复杂引用关系 |
| UPROPERTY一定防止GC吗？ | 取决于引用类型以及持有者是否可达 |
| Outer可以防止GC吗？ | 不能普遍依赖Outer保活 |
| UObject循环引用怎么办？ | 不可达引用环可以被回收 |
| 普通C++如何持有UObject？ | FGCObject等机制 |
| TWeakObjectPtr底层原理？ | 对象索引与序列号等有效性信息 |
| 为什么不能在析构函数中处理全部业务？ | GC销毁时机和其他对象有效性不可随意假设 |

## 专项四：网络同步

| 追问 | 核心回答 |
|---|---|
| 为什么使用UDP？ | 灵活选择数据可靠性和时效性 |
| 如何保证技能只释放一次？ | 请求序列号、幂等处理和权威验证 |
| 客户端预测失败怎么办？ | 恢复权威状态并重放输入 |
| 视觉位置和逻辑位置不同怎么办？ | 分离表现和权威判定 |
| 玩家已经闪避为什么还被击中？ | 网络时间差、历史回溯及判定规则 |
| 服务器如何防止非法技能释放？ | 校验状态、距离、冷却、资源、时间 |
| 丢包导致技能结束消息丢失怎么办？ | 持久状态复制、超时恢复和状态校验 |

---

# 六、建议优先背熟的20道题

如果你现在主要准备的是**库洛中高级 UE 客户端社招，尤其是《鸣潮》战斗开发方向**，建议先集中攻克以下20道。

| 排名 | 面试题 | 优先级 |
|---:|---|---|
| 1 | 详细介绍自己的项目和技术难点 | ★★★★★ |
| 2 | 如何设计完整的战斗系统 | ★★★★★ |
| 3 | UE反射与GC底层原理 | ★★★★★ |
| 4 | 对象池设计及连续追问 | ★★★★★ |
| 5 | C++虚函数、虚表、多继承、内存布局 | ★★★★★ |
| 6 | 技能系统与GAS底层原理 | ★★★★★ |
| 7 | 连招、输入缓存和技能取消 | ★★★★★ |
| 8 | 高速攻击碰撞检测和漏判 | ★★★★★ |
| 9 | Buff系统设计及属性计算 | ★★★★★ |
| 10 | Root Motion与角色移动 | ★★★★★ |
| 11 | CharacterMovement底层源码 | ★★★★★ |
| 12 | 客户端预测、服务器矫正和重放 | ★★★★★ |
| 13 | 网络延迟补偿与攻击判定 | ★★★★★ |
| 14 | CPU、GPU性能瓶颈定位 | ★★★★★ |
| 15 | 资源异步加载及生命周期 | ★★★★★ |
| 16 | 大量怪物同屏优化 | ★★★★★ |
| 17 | 碰撞宽阶段及空间划分 | ★★★★★ |
| 18 | Map、哈希表、内存分配 | ★★★★★ |
| 19 | 点乘、叉乘、随机采样 | ★★★★★ |
| 20 | 引擎源码阅读、修改与维护经验 | ★★★★★ |

**我的建议是，你现在可以将复习时间的 65% 放在社招项目和系统设计，25% 放在 C++、数学及算法，10% 放在实习级基础知识查漏补缺。**

从公开面经来看，库洛既会考察基础知识，也存在围绕实际游戏问题进行多轮深入追问的情况。对于社招，尤其需要准备好每一个技术方案的实现原理、选择理由、缺点、异常情况和性能验证方法。
