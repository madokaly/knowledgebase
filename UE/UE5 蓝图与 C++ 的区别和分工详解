# UE5 蓝图与 C++ 的区别和分工详解

在 UE5 的商业游戏开发中，尤其是类似《鸣潮》这种大型开放世界动作游戏，蓝图（Blueprint）和 C++ 通常会混合使用。

**C++ 负责构建底层框架、核心逻辑和高性能模块，蓝图负责配置资源、组织玩法、实现差异化表现和快速迭代。**

但实际项目中，分工远比这句话复杂。例如技能系统应该用谁实现、伤害计算能不能放在蓝图里、动画蓝图有没有性能问题、为什么蓝图能调用 C++、蓝图和 C++ 是否共用一套对象体系，这些都是 UE 客户端开发中需要掌握的知识。

下面从底层原理、实际开发、性能优化、架构设计和面试问题几个方面详细讲解。

---

# 一、蓝图和 C++ 的整体区别

## 1.1 核心区别

| 对比项 | 蓝图 Blueprint | UE C++ |
|---|---|---|
| 编程方式 | 可视化节点编程 | 文本代码编程 |
| 编译结果 | 主要生成字节码 | 原生机器码 |
| 执行方式 | 蓝图虚拟机解释执行 | CPU 直接执行原生指令 |
| 执行性能 | 相对较低 | 较高 |
| 开发效率 | 快速搭建、调试和验证 | 复杂系统开发效率高 |
| 学习成本 | 相对较低 | 相对较高 |
| 底层控制能力 | 受暴露接口限制 | 可以深入引擎底层 |
| 内存管理 | 主要依赖 UE 对象系统 | GC、RAII、智能指针等 |
| 多线程 | 普通玩法蓝图主要运行在游戏线程 | 可以使用多种多线程机制 |
| 数据结构 | 常用容器和反射类型 | 支持复杂容器、模板和自定义结构 |
| 版本管理 | `.uasset` 二进制资产 | `.h`、`.cpp` 文本文件 |
| 多人协作 | 同一资产合并困难 | 方便代码审查和合并 |
| 调试方式 | 节点断点、执行流、变量观察 | IDE 断点、调用栈、内存调试 |
| 网络同步 | 支持 RPC 和属性复制 | 支持更深入的定制 |
| 引擎源码修改 | 无法直接修改 | 可以修改 |
| 常见使用者 | 策划、技术策划、TA、程序 | 客户端、引擎、图形程序 |

Epic 官方也推荐以 C++ 建立基础系统，再通过蓝图继承和扩展具体内容。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/coding-in-unreal-engine-blueprint-vs-cplusplus?utm_source=chatgpt.com)

## 1.2 在商业动作游戏中的整体分工

```mermaid
flowchart TB
    A["游戏内容层<br/>角色、技能、怪物、关卡、UI"]
    B["蓝图表现与玩法层<br/>动画、特效、音效、事件编排"]
    C["数据配置层<br/>DataAsset、DataTable、Curve"]
    D["C++ 游戏框架层<br/>战斗、移动、AI、资源、网络"]
    E["UE 引擎层<br/>UObject、渲染、物理、GC、线程"]
    F["操作系统与硬件<br/>CPU、GPU、内存、文件系统"]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E
    E --> F

    style B fill:#2866a8,color:#fff
    style C fill:#277b62,color:#fff
    style D fill:#a65b25,color:#fff
    style E fill:#68469a,color:#fff
```

假设开发一个角色的闪避技能。

| 功能 | 推荐实现 |
|---|---|
| 闪避输入检测框架 | C++ |
| 输入映射配置 | Input Mapping Context 资产 |
| 闪避条件判断 | C++ |
| 闪避体力消耗 | C++ / GAS |
| 闪避冷却管理 | C++ / GAS |
| 闪避位移计算 | C++ |
| 闪避无敌判定 | C++ / GAS |
| 完美闪避判定 | C++ |
| 闪避动画选择 | 蓝图或数据资产 |
| 闪避特效 | 蓝图 / Niagara |
| 闪避音效 | 蓝图 |
| 闪避残影 | 蓝图调用底层表现组件 |
| 闪避镜头震动 | 蓝图或相机资产 |
| 闪避距离、持续时间 | 数据配置 |
| 闪避网络预测 | C++ / GAS / CMC |
| 服务器合法性校验 | C++ |

这里还有一个很重要的概念。

**大型项目除了 C++ 和蓝图，还需要单独考虑数据配置层。**

例如技能伤害倍率、消耗体力和冷却时间等参数，通常适合放在 DataAsset 或 DataTable 中，方便多个角色和技能共享、调整与校验。

---

# 二、蓝图和 C++ 的底层执行原理

这是面试中非常重要的一部分。

## 2.1 C++ 是如何执行的

普通 C++ 的主要过程是编译、链接，最后生成原生机器码。

UE C++ 在此基础上增加了自己的构建系统和反射代码生成机制。

### C++ 编译流程

```mermaid
flowchart TD
    A["C++ 源代码<br/>.h / .cpp"]
    B["UBT<br/>Unreal Build Tool<br/>虚幻构建工具"]
    C["UHT<br/>Unreal Header Tool<br/>虚幻头文件工具"]
    D["生成反射相关代码<br/>.generated.h / .gen.cpp"]
    E["C++ 编译器<br/>MSVC / Clang"]
    F["目标文件<br/>.obj / .o"]
    G["链接器 Linker"]
    H["可执行文件或动态库<br/>EXE / DLL / SO"]
    I["CPU 执行机器码"]

    A --> B
    B --> C
    C --> D
    D --> E
    A --> E
    E --> F
    F --> G
    G --> H
    H --> I
```

### UBT（Unreal Build Tool，虚幻构建工具）

主要负责：

- 解析模块依赖。
- 读取 `Build.cs`。
- 读取 `Target.cs`。
- 管理编译参数。
- 调用 UHT。
- 调用编译器和链接器。
- 管理增量编译。

### UHT（Unreal Header Tool，虚幻头文件工具）

主要负责解析 UE 的反射声明。

例如：

```cpp
UCLASS()
class ACombatCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    UPROPERTY(BlueprintReadWrite)
    float Health;

    UFUNCTION(BlueprintCallable)
    void Attack();
};
```

UHT 会识别这些声明。

| 宏 | 作用 |
|---|---|
| `UCLASS()` | 声明反射类 |
| `USTRUCT()` | 声明反射结构体 |
| `UENUM()` | 声明反射枚举 |
| `UPROPERTY()` | 声明反射属性 |
| `UFUNCTION()` | 声明反射函数 |
| `GENERATED_BODY()` | 引入自动生成的相关声明 |

UHT 会生成 UObject 系统所需要的注册和调用等辅助代码，再交给 C++ 编译器进行编译。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-header-tool-for-unreal-engine?utm_source=chatgpt.com)

这些机制为以下功能提供基础：

- 蓝图调用 C++。
- C++ 调用蓝图。
- 属性序列化。
- 编辑器属性面板。
- UObject 垃圾回收。
- 网络属性复制。
- RPC 远程调用。
- 运行时类型查询。

所以 UE C++ 相比普通 C++，增加了一套较完整的对象系统和反射机制。

---

## 2.2 蓝图是如何执行的

很多人认为蓝图在运行时会直接读取节点，然后沿着连线逐个执行。

实际上，普通玩法蓝图在运行之前，也需要经历编译过程。

### 蓝图编译流程

```mermaid
flowchart TD
    A["蓝图节点与连线<br/>Blueprint Graph"]
    B["Kismet 蓝图编译器"]
    C["节点展开及合法性检查"]
    D["中间语句<br/>FKismetCompiledStatement"]
    E["生成蓝图字节码<br/>Bytecode"]
    F["蓝图生成类<br/>UBlueprintGeneratedClass"]
    G["蓝图虚拟机<br/>Blueprint VM"]
    H["执行字节码指令"]
    I["调用原生 C++ 函数"]

    A --> B
    B --> C
    C --> D
    D --> E
    B --> F
    E --> G
    F --> G
    G --> H
    H --> I
```

蓝图编译器会将节点转换成中间语句，再由后端生成字节码，并完成类、属性、函数以及默认对象等相关数据的构建。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/compiler-overview-for-blueprints-visual-scripting-in-unreal-engine?utm_source=chatgpt.com)

### 举个例子

假设蓝图实现了以下逻辑：

```mermaid
flowchart LR
    A["受到伤害"] --> B["读取当前血量"]
    B --> C["Health - Damage"]
    C --> D["设置血量"]
    D --> E{"血量 ≤ 0"}
    E -->|是| F["执行死亡"]
    E -->|否| G["播放受击"]
```

对应的 C++ 代码：

```cpp
void ACombatCharacter::TakeCombatDamage(float Damage)
{
    // 扣除生命值
    Health -= Damage;

    // 判断是否死亡
    if (Health <= 0.0f)
    {
        Die();
    }
    else
    {
        PlayHitReaction();
    }
}
```

蓝图经过编译后，可以抽象理解为以下字节码操作。

```cpp
// 示意伪代码，非 UE 实际生成结果

LoadProperty Health        // 获取生命值
LoadProperty Damage        // 获取伤害值

Subtract                   // 执行减法

StoreProperty Health       // 写回血量

CompareLessEqual 0         // 判断是否小于等于0

JumpIfFalse HitReaction    // 条件跳转

CallFunction Die           // 调用死亡函数

Jump End

HitReaction:
CallFunction PlayHitReaction

End:
Return
```

运行时，蓝图虚拟机会读取这些指令，并执行对应操作。

---

## 2.3 蓝图虚拟机底层核心类

如果后续准备深入阅读 UE 源码，建议重点关注以下类型。

| 类或结构体 | 中文解释 | 作用 |
|---|---|---|
| `UBlueprint` | 蓝图资产 | 保存蓝图编辑和编译相关信息 |
| `UBlueprintGeneratedClass` | 蓝图生成类 | 描述蓝图编译后的运行时类 |
| `UClass` | 类描述对象 | 保存类的反射信息 |
| `UFunction` | 函数描述对象 | 保存函数参数、标记和执行信息 |
| `FProperty` | 属性描述 | 描述属性类型、偏移等信息 |
| `FFrame` | 脚本执行栈帧 | 保存当前函数的执行上下文 |
| `EExprToken` | 字节码操作码 | 表示虚拟机指令 |
| `FKismetCompilerContext` | 蓝图编译上下文 | 负责蓝图编译过程 |
| `FKismetCompiledStatement` | 蓝图中间语句 | 表示编译过程中的中间操作 |

### FFrame 重点解释

可以将 `FFrame` 理解为蓝图虚拟机执行函数时的一个栈帧。

简化结构如下：

```cpp
// 简化示意，省略了大量引擎实现

struct FFrame
{
    // 当前执行的函数
    UFunction* Node;

    // 当前执行函数所属的对象
    UObject* Object;

    // 当前字节码指令位置
    uint8* Code;

    // 当前函数局部变量
    uint8* Locals;

    // 上一级调用栈
    FFrame* PreviousFrame;

    // 执行下一条字节码
    void Step(UObject* Context, void* Result);
};
```

`FFrame` 中记录了当前脚本执行层级的信息，相关声明位于 `UObject/Stack.h`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/FFrame?lang=en-US\&utm_source=chatgpt.com)

### 虚拟机如何执行指令

可以简化理解为：

```cpp
// 原理示意，非完整引擎源码

void FFrame::Step(UObject* Context, void* Result)
{
    // 1. 获取当前字节码操作码
    uint8 OpCode = *Code++;

    // 2. 根据操作码找到对应的原生处理函数
    auto Handler = GNatives[OpCode];

    // 3. 执行对应的处理函数
    (Context->*Handler)(*this, Result);
}
```

例如不同操作码可能代表：

| 字节码 | 含义 |
|---|---|
| `EX_LocalVariable` | 访问局部变量 |
| `EX_InstanceVariable` | 访问实例成员变量 |
| `EX_Let` | 赋值 |
| `EX_Jump` | 无条件跳转 |
| `EX_JumpIfNot` | 条件跳转 |
| `EX_VirtualFunction` | 调用需要动态查找的函数 |
| `EX_FinalFunction` | 调用已确定目标的函数 |
| `EX_Return` | 函数返回 |
| `EX_EndOfScript` | 脚本结束 |

因此蓝图在执行过程中会增加一系列字节码解释、指令分发和函数调用等开销。

这也是蓝图性能通常低于原生 C++ 的重要原因。

---

# 三、为什么蓝图比 C++ 慢

这是 UE 客户端面试的高频问题。

## 3.1 两者执行路径不同

假设调用一个计算伤害的函数。

### C++ 调用

```cpp
float Damage = CalculateDamage(Attack, Defense);
```

编译器可以对这段代码进行优化，包括：

- 函数内联。
- 寄存器分配。
- 常量折叠。
- 消除冗余计算。
- 循环优化。
- SIMD 向量化。

### 蓝图调用 C++ 函数

```mermaid
flowchart TD
    A["蓝图节点调用"]
    B["虚拟机读取字节码"]
    C["指令分发"]
    D["准备参数与返回值"]
    E["UFunction 原生调用入口"]
    F["execCalculateDamage<br/>自动生成的桥接函数"]
    G["C++ CalculateDamage"]
    H["返回计算结果"]

    A --> B --> C --> D --> E --> F --> G --> H
```

这是典型的调用路径示意，不同节点和函数标记会存在差异。

蓝图相比直接调用原生 C++，可能产生额外的：

- 虚拟机解释开销。
- 字节码指令分发开销。
- 参数解析和传递开销。
- 函数调用开销。
- 数据复制开销。
- 动态函数查找开销。

## 3.2 蓝图的性能究竟比 C++ 慢多少

**没有固定倍数。**

不同类型的操作，性能差异非常大。

| 操作 | 潜在性能差异 |
|---|---|
| 偶尔播放一次音效 | 很小 |
| 偶尔播放一次动画 | 很小 |
| 创建一个 Niagara 特效 | 通常主要取决于特效本身 |
| 调用一次射线检测 | 通常主要取决于物理查询 |
| 每帧执行大量浮点运算 | 可能非常明显 |
| 每帧遍历大量数组 | 可能非常明显 |
| 每帧进行大量函数调用 | 可能非常明显 |
| 大量 AI 同时进行逻辑计算 | 可能非常明显 |
| 高频复杂数学运算 | 可能非常明显 |

原因在于，很多蓝图节点内部本身就是 C++ 实现的。

例如：

```cpp
UGameplayStatics::PlaySoundAtLocation(...);

UKismetSystemLibrary::LineTraceSingle(...);

AActor::SetActorLocation(...);

UAnimInstance::Montage_Play(...);
```

蓝图调用这些节点时，真正的物理检测、动画播放、音频处理等工作仍然由底层原生代码完成。

Epic 的优化建议也强调，应优先关注持续运行、高频计算的蓝图逻辑，并通过性能分析决定迁移范围。[Epic Developer Community](https://dev.epicgames.com/community/learning/tutorials/oP0B/unreal-engine-optimizing-projects-with-blueprints-and-c?utm_source=chatgpt.com)

---

## 3.3 举例：1000 只怪物寻找最近的敌人

假设有：

- 1000 只怪物。
- 每只怪物需要检查 100 个候选目标。
- 游戏运行在 60 FPS。
- 每帧都重新寻找目标。

那么每秒需要执行：

\[
1000 \times 100 \times 60
=6,000,000
\]

即每秒 600 万次距离比较。

### 不推荐的蓝图实现

```mermaid
flowchart TD
    A["Event Tick"] --> B["获取所有候选目标"]
    B --> C["For Each Loop"]
    C --> D["获取自身位置"]
    D --> E["获取目标位置"]
    E --> F["计算距离"]
    F --> G["比较当前最小距离"]
    G --> H["更新最近目标"]
    H --> C
    C -->|完成| I["设置攻击目标"]
```

每次循环都需要执行多个蓝图节点，虚拟机开销会随着循环次数不断累积。

### 更合适的 C++ 实现

```cpp
AActor* FindNearestTarget(
    const FVector& Origin,
    const TArray<AActor*>& Targets)
{
    // 当前最近目标
    AActor* NearestTarget = nullptr;

    // 当前最小距离的平方
    double MinDistanceSq = TNumericLimits<double>::Max();

    for (AActor* Target : Targets)
    {
        // 判断目标是否合法
        if (!IsValid(Target))
        {
            continue;
        }

        // 使用距离平方，避免不必要的开平方运算
        const double DistanceSq = FVector::DistSquared(
            Origin,
            Target->GetActorLocation()
        );

        if (DistanceSq < MinDistanceSq)
        {
            MinDistanceSq = DistanceSq;
            NearestTarget = Target;
        }
    }

    return NearestTarget;
}
```

然后将整个查找函数封装成一个蓝图节点。

```cpp
UFUNCTION(BlueprintCallable, Category = "Combat|Target")
AActor* FindNearestTarget(
    const FVector& Origin,
    const TArray<AActor*>& Targets);
```

蓝图只需要调用一次。

```mermaid
flowchart LR
    A["AI 请求目标"] --> B["Find Nearest Target<br/>C++ 批量计算"]
    B --> C["获得最近目标"]
    C --> D["执行攻击行为"]
```

### 进一步优化

真正的大型项目还需要考虑算法层面的优化。

| 优化方式 | 作用 |
|---|---|
| 空间网格划分 | 减少候选目标数量 |
| 四叉树 / 八叉树 | 加速空间查询 |
| 感知系统 | 避免持续全量遍历 |
| 分帧计算 | 降低单帧 CPU 峰值 |
| 降频更新 | 避免每帧重新寻找目标 |
| 距离平方 | 减少数学计算 |
| 数据缓存 | 减少重复访问 |
| 多线程 | 并行处理可安全独立计算的数据 |
| Mass Entity | 大规模实体的数据驱动处理 |

例如将更新频率从 60Hz 降到 5Hz，候选目标从 100 个减少到 10 个。

\[
1000 \times 10 \times 5=50,000
\]

理论距离比较次数从每秒 600 万次下降到 5 万次，减少了 120 倍。

这说明实际性能优化中，**算法、数据结构和更新频率往往比单纯把蓝图翻译成 C++ 更重要。**

---

# 四、蓝图与 C++ 的类继承关系

蓝图和 C++ 共用 UE 的 UObject 对象体系。

## 4.1 蓝图可以继承 C++ 类

例如创建一个 C++ 角色基类。

```cpp
UCLASS(Blueprintable)
class ACombatCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    // 最大生命值
    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)
    float MaxHealth = 100.0f;

    // 基础攻击力
    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)
    float AttackPower = 20.0f;

    // 攻击接口
    UFUNCTION(BlueprintCallable)
    void Attack();
};
```

然后在编辑器中创建多个继承自 `ACombatCharacter` 的蓝图。

```mermaid
flowchart TD
    A["UObject"] --> B["AActor"]
    B --> C["APawn"]
    C --> D["ACharacter"]
    D --> E["ACombatCharacter<br/>C++ 战斗角色基类"]

    E --> F["APlayerCombatCharacter<br/>C++ 玩家角色"]
    E --> G["AEnemyCombatCharacter<br/>C++ 敌人角色"]

    F --> H["BP_SwordHero<br/>剑士蓝图"]
    F --> I["BP_GunnerHero<br/>枪手蓝图"]
    F --> J["BP_MageHero<br/>法师蓝图"]

    G --> K["BP_Wolf<br/>普通怪物"]
    G --> L["BP_Boss<br/>首领怪物"]

    style E fill:#a65b25,color:#fff
    style F fill:#a65b25,color:#fff
    style G fill:#a65b25,color:#fff
    style H fill:#2866a8,color:#fff
    style I fill:#2866a8,color:#fff
    style J fill:#2866a8,color:#fff
    style K fill:#2866a8,color:#fff
    style L fill:#2866a8,color:#fff
```

### C++ 基类负责

- 角色公共属性。
- 移动系统。
- 战斗系统。
- 技能系统。
- 伤害系统。
- 状态管理。
- 网络同步。
- 生命周期管理。

### 蓝图子类负责

- 角色模型。
- 骨骼资源。
- 动画蓝图。
- 技能资源。
- 特效资源。
- 音效资源。
- 属性默认值。
- 特殊表现逻辑。

---

## 4.2 蓝图类在运行时到底是什么

假设创建了一个蓝图：

```cpp
BP_SwordHero
```

它继承自：

```cpp
ACombatCharacter
```

编译蓝图之后，引擎会生成对应的蓝图类，通常可以看到这样的名称：

```cpp
BP_SwordHero_C
```

它的类描述对象是 `UBlueprintGeneratedClass`，而 `UBlueprintGeneratedClass` 继承自 `UClass`。

需要区分以下几个概念。

| 对象 | 含义 |
|---|---|
| `ACombatCharacter` | C++ 定义的角色类型 |
| `ACombatCharacter::StaticClass()` | C++ 角色类型对应的类描述对象 |
| `BP_SwordHero` | 蓝图资产 |
| `BP_SwordHero_C` | 蓝图编译生成的类 |
| `Default__BP_SwordHero_C` | 蓝图类默认对象 |
| `BP_SwordHero_C_0` | 可能出现的运行时实例名称 |

### 类与实例的关系

```mermaid
flowchart TD
    A["ACombatCharacter<br/>C++ 类"] -->|被继承| B["BP_SwordHero_C<br/>蓝图生成类"]
    C["BP_SwordHero<br/>蓝图资产"] -->|编译生成| B

    B --> D["CDO<br/>类默认对象"]

    D -->|提供默认值| E["角色实例 1"]
    D -->|提供默认值| F["角色实例 2"]
    D -->|提供默认值| G["角色实例 3"]
```

## 4.3 为什么蓝图可以修改 C++ 的默认值

这里就涉及之前讲过的 CDO（Class Default Object，类默认对象）。

假设 C++ 定义：

```cpp
UPROPERTY(EditDefaultsOnly, BlueprintReadOnly)
float MaxHealth = 100.0f;
```

然后创建两个蓝图。

| 类 | MaxHealth 默认值 |
|---|---:|
| ACombatCharacter | 100 |
| BP_SwordHero | 500 |
| BP_Boss | 10000 |

每个 `UClass` 都有自己的 CDO，用来提供该类的默认属性模板。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/objects-in-unreal-engine?utm_source=chatgpt.com)

因此可以在 C++ 中读取蓝图类的默认数据。

```cpp
// 在编辑器中指定某个蓝图角色类
UPROPERTY(EditDefaultsOnly)
TSubclassOf<ACombatCharacter> CharacterClass;
```

```cpp
if (CharacterClass)
{
    // 获取所指定类的默认对象
    const ACombatCharacter* DefaultCharacter =
        CharacterClass->GetDefaultObject<ACombatCharacter>();

    // 如果指定的是 BP_Boss，这里就可能读取到10000
    float DefaultHealth = DefaultCharacter->MaxHealth;
}
```

### 一个常见开发问题

为什么修改了 C++ 中的默认值，蓝图里面的值没有变化？

例如：

```cpp
// 原来的默认值
float MaxHealth = 100.0f;

// 修改后的默认值
float MaxHealth = 200.0f;
```

如果蓝图子类已经将它覆盖为 500，那么修改父类默认值后，蓝图仍然可能保持 500。

原因是蓝图保存了自己的属性覆盖值。

这时可以在蓝图属性面板中使用重置为默认值功能，恢复对父类默认值的继承，并检查蓝图是否需要重新编译。

---

# 五、C++ 和蓝图如何相互调用

这是实际开发中最常用的部分，也是面试高频知识点。

主要有六种方式。

| 方式 | 调用方向 | 使用场景 |
|---|---|---|
| `BlueprintCallable` | 蓝图 → C++ | 执行功能 |
| `BlueprintPure` | 蓝图 → C++ | 获取数据、简单计算 |
| `BlueprintImplementableEvent` | C++ → 蓝图 | 表现事件 |
| `BlueprintNativeEvent` | C++ → 蓝图或原生实现 | 支持重写的功能 |
| 动态多播委托 | 事件发布者 → 多个监听者 | UI、事件通知 |
| Interface | 双向 | 模块解耦 |

## 5.1 BlueprintCallable

允许蓝图调用 C++ 函数。

```cpp
UFUNCTION(BlueprintCallable, Category = "Combat")
void Attack();
```

```cpp
void ACombatCharacter::Attack()
{
    // 判断角色是否死亡
    if (bIsDead)
    {
        return;
    }

    // 判断是否正在攻击
    if (bIsAttacking)
    {
        return;
    }

    // 修改攻击状态
    bIsAttacking = true;

    // 执行攻击逻辑
    StartAttack();
}
```

蓝图中可以直接调用 `Attack` 节点。

```mermaid
flowchart LR
    A["鼠标左键按下"] --> B["Attack<br/>调用 C++"]
    B --> C["后续蓝图逻辑"]
```

适用于：

- 释放技能。
- 切换武器。
- 发起闪避。
- 执行交互。
- 请求打开背包。
- 执行角色移动。

建议将完整的业务操作封装成一个接口，避免让蓝图重复维护内部状态。

---

## 5.2 BlueprintPure

表示蓝图纯函数，通常没有白色执行引脚。

```cpp
UFUNCTION(BlueprintPure, Category = "Combat")
float GetHealthPercent() const;
```

```cpp
float ACombatCharacter::GetHealthPercent() const
{
    // 避免除以0
    if (MaxHealth <= 0.0f)
    {
        return 0.0f;
    }

    return Health / MaxHealth;
}
```

适用于：

- 获取当前生命值。
- 获取攻击力。
- 获取血量百分比。
- 判断是否死亡。
- 判断是否满足简单条件。

### BlueprintPure 的性能陷阱

```cpp
UFUNCTION(BlueprintPure)
TArray<AActor*> FindAllEnemies() const;
```

这种写法需要谨慎。

由于纯函数按数据需求进行求值，当它连接到不同执行节点或被循环反复使用时，可能多次执行。

```mermaid
flowchart TD
    A["FindAllEnemies<br/>昂贵的纯函数"]
    A --> B["获取数组长度"]
    A --> C["遍历敌人"]
    A --> D["获取第一个敌人"]
```

不能假设纯函数的结果始终会被缓存。

对于昂贵查询，建议使用显式的 `BlueprintCallable` 函数，并缓存结果。

```cpp
UFUNCTION(BlueprintCallable)
void RefreshEnemyList();
```

**BlueprintPure 代表函数设计上不应产生副作用，不代表它计算成本低，也不保证只执行一次。**

---

## 5.3 BlueprintImplementableEvent

允许 C++ 声明事件，由蓝图负责实现。

这是 C++ 与蓝图分工中非常重要的一种机制。

### C++ 声明

```cpp
// 角色受击表现
UFUNCTION(BlueprintImplementableEvent, Category = "Combat")
void OnHitEffect(float Damage);
```

### C++ 调用

```cpp
void ACombatCharacter::ReceiveDamage(float Damage)
{
    // 已经死亡，不能继续受伤
    if (bIsDead)
    {
        return;
    }

    // C++ 负责扣血
    Health = FMath::Max(0.0f, Health - Damage);

    // 通知蓝图播放受击表现
    OnHitEffect(Damage);

    // C++ 负责死亡判定
    if (Health <= 0.0f)
    {
        Die();
    }
}
```

### 蓝图实现

在蓝图子类中实现 `Event On Hit Effect`。

```mermaid
flowchart TD
    A["C++ ReceiveDamage"] --> B["计算并扣除生命值"]
    B --> C["OnHitEffect"]
    C --> D["蓝图受击事件"]

    D --> E["播放受击特效"]
    D --> F["播放受击音效"]
    D --> G["角色闪红"]
    D --> H["显示伤害数字"]
```

优点是不同角色可以拥有不同的表现。

| 角色 | 受击表现 |
|---|---|
| 普通角色 | 受击闪红 |
| 机械怪物 | 火花特效 |
| 冰属性怪物 | 冰晶碎裂 |
| 护盾角色 | 护盾波纹 |
| Boss | 特殊受击反馈 |

C++ 不需要认识每一种角色的具体表现资源。

### 注意事项

`BlueprintImplementableEvent` 没有普通的 C++ 默认实现。如果蓝图没有实现一个无返回值事件，调用通常不会产生任何效果。

因此不要把必须执行的扣血、死亡、资源释放等逻辑完全依赖于这种可选事件。

---

## 5.4 BlueprintNativeEvent

既允许 C++ 提供默认实现，又允许蓝图重写。

### C++ 声明

```cpp
UFUNCTION(BlueprintNativeEvent, BlueprintCallable,
          Category = "Combat")
float GetDamageMultiplier() const;

virtual float GetDamageMultiplier_Implementation() const;
```

### C++ 默认实现

```cpp
float ACombatCharacter::GetDamageMultiplier_Implementation() const
{
    // 默认伤害倍率为1
    return 1.0f;
}
```

### C++ 调用

```cpp
float FinalDamage = BaseDamage * GetDamageMultiplier();
```

不同蓝图可以重写它。

| 角色 | 伤害倍率 |
|---|---:|
| 普通角色 | 1.0 |
| 狂暴角色 | 1.5 |
| 虚弱角色 | 0.5 |
| 特殊 Boss | 2.0 |

### 执行流程

```mermaid
flowchart TD
    A["调用 GetDamageMultiplier"] --> B{"蓝图是否重写？"}

    B -->|是| C["执行蓝图实现"]
    B -->|否| D["执行 C++ 默认实现"]

    C --> E{"是否调用父类实现？"}
    E -->|是| D
    E -->|否| F["返回蓝图结果"]

    D --> G["返回原生结果"]
```

### 高频面试问题

为什么调用时不能直接写：

```cpp
GetDamageMultiplier_Implementation();
```

因为直接调用 `_Implementation()` 会绕过蓝图的事件分发入口。

正常调用应该是：

```cpp
GetDamageMultiplier();
```

这样才能根据实际对象类型决定是否执行蓝图覆盖版本。

如果蓝图重写后需要保留父类实现，还需要在蓝图中主动添加 `Call to Parent Function`。

Epic 官方对 `BlueprintImplementableEvent` 和 `BlueprintNativeEvent` 的语义也做了明确区分。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/exposing-gameplay-elements-to-blueprints-visual-scripting-in-unreal-engine?utm_source=chatgpt.com)

---

## 5.5 四种常用 UFUNCTION 对比

| 特性 | BlueprintCallable | BlueprintPure | BlueprintImplementableEvent | BlueprintNativeEvent |
|---|---|---|---|---|
| 蓝图主动调用 | 支持 | 支持 | 需要额外声明 Callable | 需要额外声明 Callable |
| C++ 主动调用 | 支持 | 支持 | 支持 | 支持 |
| 蓝图重写 | 单独使用时不支持 | 单独使用时不支持 | 支持 | 支持 |
| C++ 默认实现 | 有 | 有 | 无 | 有 |
| 典型用途 | 执行业务 | 数据查询 | 事件表现 | 可扩展行为 |
| 常见示例 | TryDodge | GetHealth | OnDodgeEffect | GetDamageMultiplier |

---

# 六、C++ 和蓝图的底层调用原理

前面介绍了怎么使用，这里继续分析底层是如何实现的。

## 6.1 蓝图是如何调用 C++ 的

假设定义：

```cpp
UFUNCTION(BlueprintCallable)
void AddHealth(float Value);
```

UHT 会生成一个对应的桥接函数，通常以 `exec` 开头。

可以简化理解为：

```cpp
// UHT 生成代码的简化示意

DEFINE_FUNCTION(ACombatCharacter::execAddHealth)
{
    // 从脚本执行栈中解析参数
    P_GET_PROPERTY(FFloatProperty, Z_Param_Value);

    // 参数解析结束
    P_FINISH;

    // 开始原生函数调用
    P_NATIVE_BEGIN;

    // 调用真正的 C++ 函数
    P_THIS->AddHealth(Z_Param_Value);

    P_NATIVE_END;
}
```

其中：

| 宏 | 作用 |
|---|---|
| `DEFINE_FUNCTION` | 定义原生函数桥接入口 |
| `P_GET_PROPERTY` | 解析函数参数 |
| `P_FINISH` | 完成参数解析 |
| `P_THIS` | 获取当前调用对象 |
| `P_NATIVE_BEGIN` | 进入原生调用部分 |
| `P_NATIVE_END` | 结束原生调用部分 |

同时生成相关注册逻辑。

```cpp
// 简化示意

static const FNameNativePtrPair Functions[] =
{
    { "AddHealth", &ACombatCharacter::execAddHealth }
};

FNativeFunctionRegistrar::RegisterFunctions(
    Class,
    Functions,
    UE_ARRAY_COUNT(Functions)
);
```

这样反射系统就可以找到对应的原生函数调用入口。

### 调用链

```mermaid
flowchart TD
    A["蓝图 AddHealth 节点"]
    B["蓝图 VM 执行函数调用指令"]
    C["找到对应 UFunction"]
    D["UFunction::Invoke"]
    E["execAddHealth"]
    F["解析函数参数"]
    G["ACombatCharacter::AddHealth"]
    H["执行原生 C++ 逻辑"]

    A --> B --> C --> D --> E --> F --> G --> H
```

这类由 UHT 自动生成的桥接函数通常称为 Thunk（桥接函数）。[Unreal Engine](https://www.unrealengine.com/tech-blog/debugging-ufunction-invoke?utm_source=chatgpt.com)

---

## 6.2 C++ 是如何调用蓝图的

假设定义：

```cpp
UFUNCTION(BlueprintImplementableEvent)
void OnAttackEffect(float Damage);
```

UHT 会为事件生成一个调用入口。

简化之后类似：

```cpp
// 自动生成代码的简化示意

void ACombatCharacter::OnAttackEffect(float Damage)
{
    // 定义参数结构
    struct FEventParams
    {
        float Damage;
    };

    FEventParams Params;

    // 填充参数
    Params.Damage = Damage;

    // 查找对应的反射函数
    UFunction* Function = FindFunctionChecked(
        FName(TEXT("OnAttackEffect"))
    );

    // 通过反射系统进行事件分发
    ProcessEvent(Function, &Params);
}
```

### ProcessEvent 是什么

`UObject::ProcessEvent` 是 UE 反射函数调用的重要入口。

```cpp
virtual void ProcessEvent(
    UFunction* Function,
    void* Parms
);
```

参数含义：

| 参数 | 作用 |
|---|---|
| `Function` | 需要执行的反射函数 |
| `Parms` | 参数及返回值内存 |

执行过程可以简化为：

```mermaid
flowchart TD
    A["C++ 调用 OnAttackEffect"]
    B["UHT 生成的事件入口"]
    C["查找 UFunction"]
    D["UObject::ProcessEvent"]
    E{"目标函数类型"}

    F["原生函数入口"]
    G["执行 C++ 实现"]

    H["构建脚本执行上下文"]
    I["执行蓝图字节码"]
    J["蓝图事件逻辑"]

    A --> B --> C --> D --> E
    E -->|Native| F --> G
    E -->|Script| H --> I --> J
```

实际引擎还会处理函数标记、网络调用空间、参数构造与销毁等细节。

### 一个容易混淆的面试问题

所有带 `UFUNCTION()` 的 C++ 函数调用都要经过 `ProcessEvent` 吗？

**不需要。**

例如：

```cpp
UFUNCTION(BlueprintCallable)
void Attack();
```

在普通 C++ 中直接调用：

```cpp
Attack();
```

这仍然可以是正常的原生 C++ 函数调用。

`UFUNCTION` 让函数具备反射能力。普通 C++ 直接调用、蓝图调用、反射事件调用和 RPC 调用，执行路径可以不同。

---

# 七、C++ 如何向蓝图暴露变量

这是实际项目中非常常用的知识点。

## 7.1 常用 UPROPERTY 参数

| 参数 | 中文含义 |
|---|---|
| `EditAnywhere` | 类默认值和实例均可编辑 |
| `EditDefaultsOnly` | 仅允许编辑类默认值 |
| `EditInstanceOnly` | 仅允许编辑实例属性 |
| `VisibleAnywhere` | 属性面板可见、不可直接修改该属性 |
| `VisibleDefaultsOnly` | 仅在类默认值中可见 |
| `VisibleInstanceOnly` | 仅在实例中可见 |
| `BlueprintReadOnly` | 蓝图可以读取 |
| `BlueprintReadWrite` | 蓝图可以读取和写入 |
| `BlueprintAssignable` | 蓝图可以绑定多播委托 |
| `Category` | 属性分类 |
| `Transient` | 不作为普通持久化属性保存 |
| `Replicated` | 网络复制属性 |
| `ReplicatedUsing` | 网络复制并指定通知函数 |

## 7.2 EditAnywhere 和 BlueprintReadWrite 的区别

这是一个特别容易混淆的问题。

### EditAnywhere

控制属性能否在编辑器的 Details（细节面板）中修改。

```cpp
UPROPERTY(EditAnywhere)
float AttackPower;
```

### BlueprintReadWrite

控制属性能否在蓝图图表中通过 Get、Set 节点读写。

```cpp
UPROPERTY(BlueprintReadWrite)
float AttackPower;
```

它们属于两个不同维度。

| 声明方式 | 类默认值编辑 | 实例面板编辑 | 蓝图 Get | 蓝图 Set |
|---|---|---|---|---|
| `EditAnywhere` | ✅ | ✅ | ❌ | ❌ |
| `BlueprintReadWrite` | ❌ | ❌ | ✅ | ✅ |
| `EditAnywhere, BlueprintReadWrite` | ✅ | ✅ | ✅ | ✅ |
| `EditDefaultsOnly, BlueprintReadOnly` | ✅ | ❌ | ✅ | ❌ |
| `VisibleAnywhere, BlueprintReadOnly` | 只读 | 只读 | ✅ | ❌ |

表格按照普通标量属性、无额外访问限制的情况说明。

---

## 7.3 商业项目中如何设计属性访问权限

### 不推荐

```cpp
UPROPERTY(EditAnywhere, BlueprintReadWrite)
float Health;

UPROPERTY(EditAnywhere, BlueprintReadWrite)
bool bIsDead;

UPROPERTY(EditAnywhere, BlueprintReadWrite)
bool bIsInvincible;
```

假设蓝图直接修改：

```cpp
Health = 0;
```

可能导致：

- 没有触发死亡流程。
- 没有刷新血条。
- 没有播放死亡动画。
- 没有取消技能。
- 没有执行网络权限校验。
- 没有更新角色状态。

### 推荐

```cpp
UCLASS()
class ACombatCharacter : public ACharacter
{
    GENERATED_BODY()

protected:

    // 策划可以在蓝图类默认值中配置
    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly,
              Category = "Combat|Attribute")
    float MaxHealth = 100.0f;

    // 蓝图只能读取当前生命值
    UPROPERTY(VisibleInstanceOnly, BlueprintReadOnly,
              Category = "Combat|Attribute")
    float Health = 100.0f;

public:

    // 统一通过接口修改血量
    UFUNCTION(BlueprintCallable, Category = "Combat")
    void ApplyCombatDamage(float Damage);

    // 提供查询接口
    UFUNCTION(BlueprintPure, Category = "Combat")
    bool IsDead() const
    {
        return Health <= 0.0f;
    }
};
```

如果 `MaxHealth` 可以由蓝图配置，还应该在合适的初始化阶段设置当前血量，例如普通单机角色生成时使用 `Health = MaxHealth`。

对于联机游戏，则应由权威端初始化，并根据需要复制。

核心原则是：

**配置参数允许修改，运行时关键状态限制写入，通过统一接口保证业务逻辑完整。**

---

# 八、蓝图与 C++ 如何通过委托进行通信

大型项目中经常需要处理多个系统之间的通知。

例如角色受到伤害之后：

- 血条需要刷新。
- HUD 需要更新。
- 角色需要播放受击表现。
- 音效系统需要播放声音。
- 成就系统需要记录受伤。
- AI 系统需要更新仇恨。

如果全部写在角色类里面，会导致耦合严重。

## 8.1 使用动态多播委托

Dynamic Multicast Delegate（动态多播委托）支持蓝图绑定。

### C++ 声明委托

```cpp
// 声明一个包含两个参数的动态多播委托
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float, CurrentHealth,
    float, MaxHealth
);
```

### 在角色中定义委托

```cpp
UPROPERTY(BlueprintAssignable, Category = "Combat|Event")
FOnHealthChanged OnHealthChanged;
```

### C++ 广播事件

```cpp
void ACombatCharacter::ApplyCombatDamage(float Damage)
{
    // 扣除血量
    Health = FMath::Clamp(
        Health - Damage,
        0.0f,
        MaxHealth
    );

    // 广播生命值变化
    OnHealthChanged.Broadcast(Health, MaxHealth);
}
```

### 蓝图中绑定事件

```mermaid
flowchart TD
    A["角色受到伤害"] --> B["C++ 修改 Health"]
    B --> C["OnHealthChanged.Broadcast"]

    C --> D["WBP_HealthBar<br/>刷新血条"]
    C --> E["WBP_HUD<br/>更新HUD"]
    C --> F["角色表现组件<br/>低血量特效"]
    C --> G["音效管理器<br/>播放警告音"]
```

C++ 角色类不需要直接持有所有 UI 和表现对象。

## 8.2 委托与 BlueprintImplementableEvent 的区别

| 对比项 | 蓝图事件 | 动态多播委托 |
|---|---|---|
| 通信方式 | 类继承与事件重写 | 发布订阅 |
| 接收对象 | 当前对象的事件实现 | 多个监听对象 |
| 是否需要绑定 | 不需要额外绑定 | 需要绑定 |
| 是否适合跨系统 | 一般 | 非常适合 |
| 常见使用场景 | 角色独有表现 | UI、任务、事件通知 |
| 运行时调整监听者 | 较困难 | 方便 |

例如：

```cpp
OnAttackEffect();
```

适合通知当前角色播放自己的攻击表现。

```cpp
OnHealthChanged.Broadcast(...);
```

适合通知所有关心血量变化的外部系统。

需要注意，委托广播本身不会自动跨网络传播。客户端 UI 通常需要在属性复制通知或本地预测更新后触发对应的本地事件。

---

# 九、实际项目案例：完整的闪避技能如何分工

下面以商业动作游戏的闪避技能为例，完整分析一次 C++ 和蓝图的合作。

## 9.1 功能需求

假设闪避技能具有以下规则。

| 属性 | 数值 |
|---|---:|
| 消耗体力 | 20 |
| 持续时间 | 0.6 秒 |
| 冷却时间 | 1 秒 |
| 闪避距离 | 450 cm |
| 无敌开始时间 | 0.1 秒 |
| 无敌结束时间 | 0.35 秒 |
| 完美闪避窗口 | 由战斗规则配置 |
| 闪避动画 | 不同角色不同 |
| 闪避特效 | 不同角色不同 |

### 技能执行流程

```mermaid
flowchart TD
    A["玩家按下闪避键"]
    B["C++ TryDodge"]
    C{"检查死亡、硬直、体力、冷却"}

    D["拒绝闪避"]
    E["扣除体力并进入闪避状态"]

    F["C++ 处理位移"]
    G["C++ 维护无敌窗口"]
    H["蓝图播放动画"]
    I["蓝图播放特效及音效"]

    J["结束闪避"]
    K["清理状态及临时效果"]

    A --> B --> C
    C -->|失败| D
    C -->|成功| E

    E --> F
    E --> G
    E --> H
    E --> I

    F --> J
    G --> J
    J --> K

    style B fill:#a65b25,color:#fff
    style E fill:#a65b25,color:#fff
    style F fill:#a65b25,color:#fff
    style G fill:#a65b25,color:#fff
    style H fill:#2866a8,color:#fff
    style I fill:#2866a8,color:#fff
```

---

## 9.2 C++ 负责定义数据结构

```cpp
USTRUCT(BlueprintType)
struct FDodgeConfig
{
    GENERATED_BODY()

    // 闪避消耗体力
    UPROPERTY(EditAnywhere, BlueprintReadOnly,
              meta = (ClampMin = "0"))
    float StaminaCost = 20.0f;

    // 闪避持续时间
    UPROPERTY(EditAnywhere, BlueprintReadOnly,
              meta = (ClampMin = "0.01"))
    float Duration = 0.6f;

    // 闪避冷却时间
    UPROPERTY(EditAnywhere, BlueprintReadOnly,
              meta = (ClampMin = "0"))
    float Cooldown = 1.0f;

    // 闪避距离，UE 默认单位为厘米
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    float Distance = 450.0f;

    // 无敌开始时间
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    float InvincibleStart = 0.1f;

    // 无敌结束时间
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    float InvincibleEnd = 0.35f;
};
```

这样的配置结构可以继续放入：

- 蓝图类默认值。
- DataAsset（数据资产）。
- DataTable（数据表）。
- 技能配置资产。

---

## 9.3 C++ 负责定义闪避接口

下面是一个用于说明职责划分的单机简化示例，省略了位移实现、网络预测和完整的角色状态系统。

```cpp
UCLASS()
class ACombatCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    // 请求闪避
    UFUNCTION(BlueprintCallable, Category = "Combat|Dodge")
    bool TryDodge();

    // 是否可以闪避
    UFUNCTION(BlueprintPure, Category = "Combat|Dodge")
    bool CanDodge() const;

    // 当前是否处于无敌窗口
    UFUNCTION(BlueprintPure, Category = "Combat|Dodge")
    bool IsDodgeInvincible() const;

protected:

    // 闪避配置，由蓝图或配置资产提供
    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly,
              Category = "Combat|Dodge")
    FDodgeConfig DodgeConfig;

    // 当前体力
    UPROPERTY(VisibleInstanceOnly, BlueprintReadOnly)
    float Stamina = 100.0f;

    // 当前是否正在闪避
    UPROPERTY(VisibleInstanceOnly, BlueprintReadOnly)
    bool bIsDodging = false;

    // 蓝图负责闪避开始表现
    UFUNCTION(BlueprintImplementableEvent)
    void OnDodgeStarted();

    // 蓝图负责闪避结束表现
    UFUNCTION(BlueprintImplementableEvent)
    void OnDodgeEnded();

    // C++ 统一结束闪避
    void EndDodge();

private:

    bool bIsDead = false;
    bool bIsStunned = false;

    // 闪避开始时间
    double DodgeStartTime = 0.0;

    // 下次允许闪避的时间
    double NextDodgeTime = 0.0;

    // 闪避结束定时器
    FTimerHandle DodgeTimerHandle;
};
```

---

## 9.4 C++ 判断是否能够闪避

```cpp
bool ACombatCharacter::CanDodge() const
{
    // 死亡状态不能闪避
    if (bIsDead)
    {
        return false;
    }

    // 眩晕状态不能闪避
    if (bIsStunned)
    {
        return false;
    }

    // 正在闪避，禁止重复进入
    if (bIsDodging)
    {
        return false;
    }

    // 体力不足
    if (Stamina < DodgeConfig.StaminaCost)
    {
        return false;
    }

    // 检查冷却时间
    if (GetWorld()->GetTimeSeconds() < NextDodgeTime)
    {
        return false;
    }

    return true;
}
```

## 9.5 C++ 执行闪避

```cpp
bool ACombatCharacter::TryDodge()
{
    // 统一执行条件检查
    if (!CanDodge())
    {
        return false;
    }

    // 扣除体力
    Stamina -= DodgeConfig.StaminaCost;

    // 记录闪避状态
    bIsDodging = true;

    // 记录闪避开始时间
    DodgeStartTime = GetWorld()->GetTimeSeconds();

    // 记录下一次允许闪避的时间
    NextDodgeTime =
        DodgeStartTime + DodgeConfig.Cooldown;

    // 实际项目在这里启动闪避位移
    // 可以使用 Root Motion、Root Motion Source
    // 或定制 CharacterMovementComponent

    // 设置闪避结束定时器
    GetWorldTimerManager().SetTimer(
        DodgeTimerHandle,
        this,
        &ACombatCharacter::EndDodge,
        DodgeConfig.Duration,
        false
    );

    // 通知蓝图播放闪避表现
    OnDodgeStarted();

    return true;
}
```

## 9.6 C++ 判断闪避无敌时间

```cpp
bool ACombatCharacter::IsDodgeInvincible() const
{
    if (!bIsDodging)
    {
        return false;
    }

    // 计算已经闪避了多长时间
    const double ElapsedTime =
        GetWorld()->GetTimeSeconds() - DodgeStartTime;

    // 判断是否处于无敌窗口内
    return ElapsedTime >= DodgeConfig.InvincibleStart
        && ElapsedTime < DodgeConfig.InvincibleEnd;
}
```

时间窗口如下：

| 闪避时间 | 状态 | 是否无敌 |
|---|---|---|
| 0 ～ 0.1 秒 | 闪避前摇 | ❌ |
| 0.1 ～ 0.35 秒 | 闪避无敌阶段 | ✅ |
| 0.35 ～ 0.6 秒 | 闪避后摇 | ❌ |
| 0.6 秒以后 | 闪避结束 | ❌ |

在伤害计算时调用：

```cpp
void ACombatCharacter::ReceiveDamage(float Damage)
{
    // 检查闪避无敌
    if (IsDodgeInvincible())
    {
        // 免疫此次可闪避的伤害
        return;
    }

    // 正常伤害结算
    ApplyCombatDamage(Damage);
}
```

正式项目还需要区分普通伤害、不可闪避伤害、环境伤害等类型。

## 9.7 C++ 结束闪避

```cpp
void ACombatCharacter::EndDodge()
{
    // 避免重复结束
    if (!bIsDodging)
    {
        return;
    }

    // 清理定时器
    GetWorldTimerManager().ClearTimer(DodgeTimerHandle);

    // 解除闪避状态
    bIsDodging = false;

    // 此处还应清理位移和其他临时状态

    // 通知蓝图结束表现
    OnDodgeEnded();
}
```

如果角色在闪避中死亡、被特殊技能打断或切换角色，也需要经过统一的结束或取消流程，避免残留状态。

---

## 9.8 蓝图负责闪避表现

在不同角色蓝图中实现 `OnDodgeStarted`。

```mermaid
flowchart TD
    A["Event OnDodgeStarted"]
    A --> B["播放闪避 Montage"]
    A --> C["生成 Niagara 特效"]
    A --> D["播放闪避音效"]
    A --> E["开启角色残影"]
    A --> F["触发镜头反馈"]
```

实现 `OnDodgeEnded`。

```mermaid
flowchart TD
    A["Event OnDodgeEnded"]
    A --> B["关闭残影"]
    A --> C["停止持续特效"]
    A --> D["恢复镜头参数"]
```

不同角色可以采用完全不同的表现。

| 角色 | 闪避表现 |
|---|---|
| 剑士 | 翻滚、剑气残影 |
| 枪手 | 侧滑、地面烟尘 |
| 法师 | 瞬移、空间扭曲 |
| 冰系角色 | 冰晶碎裂 |
| 雷系角色 | 闪电残影 |

只要底层规则保持相同，新增角色时主要调整资源和表现即可。

---

# 十、结合 GAS，蓝图和 C++ 应该如何分工

对于类似《鸣潮》的动作游戏客户端岗位，这部分非常重要。

GAS（Gameplay Ability System，游戏能力系统）本身就非常适合使用 C++ 与蓝图混合开发。

## 10.1 GAS 各模块分工

| GAS 模块 | 推荐方式 | 主要职责 |
|---|---|---|
| ASC | C++ | 能力、标签、效果统一管理 |
| AttributeSet | C++ | 属性定义、修改、复制 |
| GameplayAbility 基类 | C++ | 技能生命周期和公共规则 |
| 具体 GameplayAbility | C++ + 蓝图 | 技能差异化流程 |
| GameplayEffect | 数据配置 + C++ | 属性修改、状态效果 |
| GameplayTag | 配置 + C++ | 状态标记、技能互斥 |
| GameplayCue | 蓝图 + C++ | 特效、音效、表现 |
| AbilityTask | C++ | 异步技能任务 |
| ExecutionCalculation | C++ | 复杂伤害计算 |
| MMC | C++ 或蓝图 | 效果幅度计算 |
| PredictionKey | C++ | 网络预测关联 |
| TargetData | C++ | 技能目标数据 |
| 技能 Montage | 动画资产 | 技能动作 |
| 技能参数 | DataAsset / DataTable | 伤害、消耗、冷却等 |

Epic 的 Lyra 示例项目也使用 GAS 组织了大量玩法能力，可以作为研究混合架构的参考。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/abilities-in-lyra-in-unreal-engine?utm_source=chatgpt.com)

## 10.2 推荐的技能架构

```mermaid
flowchart TD
    A["UGameplayAbility<br/>引擎能力基类"]

    A --> B["UCombatGameplayAbility<br/>C++ 项目技能基类"]

    B --> C["UAttackAbility<br/>攻击技能基类"]
    B --> D["UDodgeAbility<br/>闪避技能基类"]
    B --> E["USpecialAbility<br/>特殊技能基类"]

    C --> F["GA_SwordAttack<br/>剑士普攻蓝图"]
    C --> G["GA_GunAttack<br/>枪手普攻蓝图"]

    D --> H["GA_Roll<br/>翻滚蓝图"]
    D --> I["GA_Teleport<br/>瞬移蓝图"]

    E --> J["GA_Ultimate<br/>大招蓝图"]

    style B fill:#a65b25,color:#fff
    style C fill:#a65b25,color:#fff
    style D fill:#a65b25,color:#fff
    style E fill:#a65b25,color:#fff
    style F fill:#2866a8,color:#fff
    style G fill:#2866a8,color:#fff
    style H fill:#2866a8,color:#fff
    style I fill:#2866a8,color:#fff
    style J fill:#2866a8,color:#fff
```

如果多个技能只有参数和资源不同，还可以直接使用同一个能力类配合不同数据资产，减少蓝图子类数量。

## 10.3 C++ 技能基类负责什么

```cpp
// 简化示例

void UCombatGameplayAbility::ActivateAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo,
    const FGameplayEventData* TriggerEventData)
{
    // 提交技能
    // 根据技能配置检查并应用消耗与冷却
    if (!CommitAbility(Handle, ActorInfo, ActivationInfo))
    {
        // 提交失败，结束技能
        EndAbility(
            Handle,
            ActorInfo,
            ActivationInfo,
            true,
            true
        );

        return;
    }

    // 执行项目自身的公共技能初始化逻辑
    InitializeCombatState();

    // 调用项目定义的蓝图扩展事件
    OnCombatAbilityStarted();
}
```

其中：

```cpp
UFUNCTION(BlueprintImplementableEvent)
void OnCombatAbilityStarted();
```

用于具体技能的扩展。

C++ 负责：

- 技能激活条件。
- 技能消耗。
- 技能冷却。
- 技能互斥。
- 技能取消。
- GameplayTag 管理。
- 伤害计算。
- 网络预测。
- 服务器校验。
- 技能结束与资源清理。

蓝图负责：

- 选择技能动画。
- 组织具体技能流程。
- 调用已经封装好的 AbilityTask。
- 指定命中特效。
- 指定摄像机变化。
- 指定音效。
- 特殊技能表现。

正式实现中，还需要保证技能成功、失败、取消、动画中断等所有路径都能正确结束，且不能将 `EndAbility` 的执行完全依赖于可选表现事件。

---

# 十一、动画系统中蓝图和 C++ 的分工

动画蓝图（Animation Blueprint）是另一个非常典型的混合开发场景。

## 11.1 推荐架构

```mermaid
flowchart TD
    A["Character<br/>C++ 角色"]
    B["CharacterMovementComponent<br/>角色移动组件"]
    C["CombatComponent<br/>战斗组件"]
    D["UCombatAnimInstance<br/>C++ 动画实例"]
    E["ABP_Character<br/>动画蓝图"]

    F["State Machine<br/>动画状态机"]
    G["Blend Space<br/>混合空间"]
    H["Slot<br/>蒙太奇插槽"]
    I["IK<br/>反向动力学"]

    J["最终骨骼姿势"]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E

    E --> F
    E --> G
    E --> H
    E --> I

    F --> J
    G --> J
    H --> J
    I --> J
```

## 11.2 C++ 负责动画数据计算

```cpp
UCLASS()
class UCombatAnimInstance : public UAnimInstance
{
    GENERATED_BODY()

public:

    virtual void NativeUpdateAnimation(
        float DeltaSeconds
    ) override;

protected:

    // 水平移动速度
    UPROPERTY(BlueprintReadOnly, Category = "Movement")
    float GroundSpeed = 0.0f;

    // 是否在空中
    UPROPERTY(BlueprintReadOnly, Category = "Movement")
    bool bIsFalling = false;

    // 是否存在移动加速度
    UPROPERTY(BlueprintReadOnly, Category = "Movement")
    bool bHasAcceleration = false;
};
```

```cpp
void UCombatAnimInstance::NativeUpdateAnimation(
    float DeltaSeconds)
{
    Super::NativeUpdateAnimation(DeltaSeconds);

    ACharacter* Character =
        Cast<ACharacter>(TryGetPawnOwner());

    if (!Character)
    {
        return;
    }

    UCharacterMovementComponent* Movement =
        Character->GetCharacterMovement();

    if (!Movement)
    {
        return;
    }

    // 获取水平速度，排除Z轴速度
    GroundSpeed = Character->GetVelocity().Size2D();

    // 获取是否处于空中
    bIsFalling = Movement->IsFalling();

    // 判断当前是否有移动加速度
    bHasAcceleration =
        !Movement->GetCurrentAcceleration().IsNearlyZero();
}
```

## 11.3 动画蓝图负责姿势组织

蓝图直接使用 C++ 已经计算好的变量。

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Run: GroundSpeed > 10
    Run --> Idle: GroundSpeed ≤ 10
    Idle --> Jump: 开始跳跃
    Run --> Jump: 开始跳跃
    Jump --> FallLoop: 进入下落阶段
    FallLoop --> Land: bIsFalling 为 false
    Land --> Idle: 静止
    Land --> Run: 正在移动
```

可以在蓝图中灵活调整：

- 动画状态机。
- 混合时间。
- BlendSpace。
- AimOffset。
- 上下半身分层混合。
- Montage Slot。
- IK。
- 动画重定向相关资源。

## 11.4 动画蓝图是否一定很慢

需要区分动画蓝图中的不同部分。

| 模块 | 执行特点 |
|---|---|
| Event Graph | 主要在游戏线程执行 |
| AnimGraph | 满足条件时支持并行动画求值 |
| Blueprint Thread Safe Update Animation | 支持线程安全更新 |
| Property Access | 支持更高效、安全地获取属性数据 |
| Animation Fast Path | 在符合条件时绕过部分蓝图 VM 操作 |
| NativeThreadSafeUpdateAnimation | C++ 线程安全动画更新入口 |

Epic 官方建议优化动画蓝图时，重点减少 Event Graph 的复杂计算，并利用线程安全更新、Property Access 和 Fast Path 等机制。[Epic Developer Community](https://dev.epicgames.com/documentation/de-de/unreal-engine/animation-optimization-in-unreal-engine?utm_source=chatgpt.com)

因此不能简单地认为动画蓝图所有逻辑都只能在主线程运行。

同样，将代码写到 C++ 的 `NativeUpdateAnimation()` 中，也不会自动变成多线程执行。

---

# 十二、UI 系统中蓝图和 C++ 的分工

以角色血条和背包系统为例。

## 12.1 推荐分工

| 功能 | 推荐方式 |
|---|---|
| UI 管理器 | C++ |
| UI 层级管理 | C++ |
| UI 创建与销毁策略 | C++ |
| 数据绑定 | C++ / MVVM |
| 背包数据 | C++ |
| 物品排序 | C++ |
| 物品筛选 | C++ |
| 列表虚拟化 | UMG 组件 + C++ |
| UI 布局 | Widget Blueprint |
| 图片资源 | Widget Blueprint |
| 按钮样式 | Widget Blueprint |
| UI 动画 | Widget Blueprint |
| 界面过渡效果 | 蓝图 |

## 12.2 C++ 使用 BindWidget 获取蓝图控件

```cpp
UCLASS()
class UCombatHUDWidget : public UUserWidget
{
    GENERATED_BODY()

protected:

    // 绑定 Widget Blueprint 中同名的进度条
    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UProgressBar> HealthBar;

    // 绑定蓝图中的文本控件
    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UTextBlock> HealthText;

public:

    UFUNCTION()
    void RefreshHealth(float Current, float Max);
};
```

```cpp
void UCombatHUDWidget::RefreshHealth(
    float Current,
    float Max)
{
    if (Max <= 0.0f)
    {
        return;
    }

    // 更新血条
    HealthBar->SetPercent(
        FMath::Clamp(Current / Max, 0.0f, 1.0f)
    );

    // 更新血量文本
    HealthText->SetText(
        FText::AsNumber(FMath::RoundToInt(Current))
    );
}
```

蓝图子类负责创建名字相同、类型匹配的控件以及设计布局。

### 不推荐的 UI 更新方式

每帧执行：

```cpp
Event Tick
{
    // 获取玩家
    // 获取角色
    // 获取当前血量
    // 获取最大血量
    // 刷新血条
}
```

### 推荐的方式

```mermaid
flowchart TD
    A["角色血量变化"]
    B["C++ 广播 OnHealthChanged"]
    C["UI 监听生命值变化"]
    D["RefreshHealth"]
    E["更新血条和文本"]
    F["蓝图播放血量变化动画"]

    A --> B --> C --> D --> E --> F
```

这就是事件驱动的设计思想，也可以进一步结合 MVVM 架构。

---

# 十三、网络同步中蓝图和 C++ 的区别

蓝图支持网络同步。

例如：

- Replicated（属性复制）。
- RepNotify（复制通知）。
- Run On Server（服务器 RPC）。
- Run On Owning Client（所属客户端 RPC）。
- Multicast（多播 RPC）。
- Switch Has Authority（权限判断）。

这些功能最终都依赖 UE 的底层网络框架。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-overview-for-unreal-engine?utm_source=chatgpt.com)

但复杂的商业动作游戏一般会将网络核心逻辑放在 C++。

## 13.1 网络模块推荐分工

| 网络功能 | 推荐实现 |
|---|---|
| 简单 RPC | 蓝图、C++ 均可 |
| 交互门开关同步 | 蓝图、C++ 均可 |
| 普通属性复制 | 蓝图、C++ 均可 |
| 自定义属性序列化 | C++ |
| FastArraySerializer | C++ |
| CharacterMovement 网络预测 | C++ |
| SavedMove | C++ |
| 自定义移动模式预测 | C++ |
| GAS PredictionKey | C++ |
| 服务器伤害校验 | C++ |
| 历史碰撞回溯 | C++ |
| 延迟补偿 | C++ |
| 网络带宽优化 | C++ |
| 同步后的动画表现 | 蓝图 |
| 同步后的特效表现 | 蓝图 |

## 13.2 多人闪避技能的分工

```mermaid
sequenceDiagram
    participant P as 本地玩家
    participant C as 客户端 C++
    participant B as 客户端蓝图
    participant S as 服务器 C++
    participant O as 其他客户端

    P->>C: 按下闪避键
    C->>C: 本地条件检查与预测
    C->>B: 播放预测闪避表现
    C->>S: 发送闪避请求

    S->>S: 校验体力、状态和冷却

    alt 校验成功
        S->>S: 执行权威闪避
        S-->>C: 确认预测
        S-->>O: 同步相关状态
        O->>O: 播放远端表现
    else 校验失败
        S-->>C: 拒绝预测
        C->>C: 修正预测状态
        C->>B: 取消或修正表现
    end
```

GAS 中的 `Local Predicted`（本地预测）执行策略就允许客户端先预测执行，再由服务器处理权威结果。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-gameplay-abilities-in-unreal-engine?utm_source=chatgpt.com)

### 一个重要问题

蓝图能不能决定玩家当前是否无敌？

技术上可以，但在服务器权威的多人游戏中，最终判定必须由服务器的可信逻辑完成。

即使客户端使用 C++，也不能直接相信客户端提交的无敌状态。

**网络权威性和编程语言是两个独立的问题。**

---

# 十四、蓝图和 C++ 的内存管理区别

## 14.1 两者是否使用相同的 GC

对于 UObject 对象，两者都使用 UE 的垃圾回收系统。

例如：

```cpp
UCLASS()
class UCombatComponent : public UActorComponent
{
    GENERATED_BODY()
};
```

无论通过 C++ 还是蓝图创建这个组件，都属于 UObject 体系。

| 对象类型 | 内存管理方式 |
|---|---|
| C++ UObject | UE GC |
| 蓝图 UObject 实例 | UE GC |
| C++ Actor | World 生命周期管理 + UE GC |
| 蓝图 Actor | World 生命周期管理 + UE GC |
| 普通 C++ 类 | RAII、智能指针等 |
| 普通 C++ 结构体 | 栈、容器或显式内存管理 |
| Slate 对象 | 常见为共享指针管理 |

## 14.2 C++ 的优势

可以精细控制数据布局和生命周期。

```cpp
// 普通 C++ 数据结构
struct FMonsterRuntimeData
{
    FVector Position;
    FVector Velocity;

    float Health;
    float AttackPower;
};
```

```cpp
// 连续内存存储大量怪物数据
TArray<FMonsterRuntimeData> MonsterData;

MonsterData.Reserve(10000);
```

这种方式可以减少：

- 大量 UObject 的创建成本。
- 复杂对象引用带来的访问开销。
- GC 需要遍历的对象数量。
- 内存碎片。
- CPU Cache Miss（缓存未命中）。

特别适合上万只怪物同屏、弹幕计算、大规模移动和批量碰撞处理等场景。

## 14.3 蓝图可能产生的额外内存开销

蓝图可能包含：

- 蓝图运行时类数据。
- 蓝图函数字节码。
- 蓝图定义的额外属性。
- 事件图持久化执行帧。
- 蓝图引用的资源。
- 蓝图添加的组件。

其中需要特别注意 Ubergraph Frame（事件图执行帧）。

蓝图事件图中的部分临时数据可能保存在实例相关的持久化内存中，用于支持 `Delay` 等潜在操作以及事件图跨帧执行。

当蓝图类非常复杂且实例数量很多时，这部分内存需要纳入分析。

不过，大量实际项目中的内存问题来自资源依赖，需要结合资产引用关系一起检查。

---

# 十五、蓝图资源引用与 C++ 资源管理

这是大型商业项目非常重要的工程问题。

## 15.1 蓝图硬引用问题

假设玩家蓝图直接引用了多个角色和技能蓝图。

```mermaid
flowchart TD
    A["BP_Player"]
    A --> B["BP_Skill_Fire"]
    A --> C["BP_Skill_Ice"]
    A --> D["BP_Skill_Thunder"]

    B --> E["火焰特效与贴图"]
    B --> F["火焰动画与音效"]

    C --> G["冰冻特效与贴图"]
    C --> H["冰冻动画与音效"]

    D --> I["雷电特效与贴图"]
    D --> J["雷电动画与音效"]
```

如果这些都属于硬引用，加载玩家蓝图时就可能沿着依赖链将大量相关资源一起加载。

结果可能导致：

- 登录时间过长。
- 切换角色卡顿。
- 内存占用过高。
- 不需要的技能资源提前加载。
- 大量资源无法及时释放。

## 15.2 C++ 中的硬引用

```cpp
UPROPERTY(EditDefaultsOnly)
TObjectPtr<UAnimMontage> AttackMontage;
```

```cpp
UPROPERTY(EditDefaultsOnly)
TSubclassOf<UGameplayAbility> SkillClass;
```

这些属性配置了相应资产后，同样可能建立硬引用。

所以硬引用问题并非蓝图独有。

## 15.3 使用软引用

```cpp
// 动画资源软引用
UPROPERTY(EditDefaultsOnly)
TSoftObjectPtr<UAnimMontage> AttackMontage;

// 技能类软引用
UPROPERTY(EditDefaultsOnly)
TSoftClassPtr<UGameplayAbility> SkillClass;
```

软引用记录资源路径等信息，允许项目在需要时再显式加载资源。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/referencing-assets-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 推荐资源管理架构

```mermaid
flowchart TD
    A["角色配置 DataAsset"]
    A --> B["技能资源软引用"]
    A --> C["动画资源软引用"]
    A --> D["特效资源软引用"]

    B --> E["C++ AssetManager"]
    C --> E
    D --> E

    E --> F["异步加载当前角色资源"]
    F --> G["资源加载完成"]
    G --> H["蓝图组装和播放表现"]
```

蓝图负责选择资源，C++ 负责统一加载策略、优先级、预加载、句柄和资源释放。

当然，蓝图同样可以使用软引用和异步加载节点。

实际项目中也无需将所有资源都改成软引用。角色必备且使用频繁的基础资源可以保留硬引用，低频和可选资源再按需加载。

---

# 十六、蓝图和 C++ 的多人协作区别

## 16.1 蓝图的协作问题

蓝图通常保存为：

```text
BP_Player.uasset
BP_Enemy.uasset
GA_Attack.uasset
WBP_Backpack.uasset
```

这些都是二进制资产。

假设两个程序员同时修改 `BP_Player`。

- 程序员 A 修改攻击逻辑。
- 程序员 B 修改闪避逻辑。

即使修改不同区域，也可能产生资产合并问题。

UE 提供蓝图 Diff 等工具，但复杂蓝图的自动合并与文本代码相比仍然困难。

商业项目中常见处理方式：

- Perforce 文件锁。
- Git LFS 文件锁。
- 拆分 ActorComponent。
- 拆分技能蓝图。
- 拆分函数库。
- 数据配置独立管理。
- 避免所有逻辑集中在一个角色蓝图。

## 16.2 C++ 的协作优势

可以将系统拆成多个独立模块和组件。

例如：

```text
Source/
└── ActionGame/
    ├── Character/
    │   ├── CombatCharacter.h
    │   └── CombatCharacter.cpp
    ├── Combat/
    │   ├── CombatComponent.h
    │   ├── DamageCalculator.h
    │   └── HitDetectionComponent.h
    ├── Ability/
    │   ├── CombatAbilitySystemComponent.h
    │   ├── CombatGameplayAbility.h
    │   └── DodgeAbility.h
    ├── Movement/
    │   └── CombatMovementComponent.h
    ├── Animation/
    │   └── CombatAnimInstance.h
    ├── AI/
    ├── UI/
    └── Resource/
```

不同程序员可以分别维护自己的系统。

C++ 更方便：

- Git Diff。
- Code Review（代码审查）。
- 自动化测试。
- 批量重构。
- 静态代码分析。
- 模块依赖管理。
- 持续集成与编译检查。

---

# 十七、大型商业动作游戏中的推荐分工

以下是针对类似《鸣潮》玩法规模的 UE5 项目给出的架构建议，具体商业项目的内部实现可能不同。

| 系统 | C++ 负责 | 蓝图负责 |
|---|---|---|
| 角色系统 | 角色基类、生命周期、公共逻辑 | 模型、组件、属性配置 |
| 输入系统 | 输入处理、输入缓存、指令识别 | 输入资产配置、特殊交互 |
| 移动系统 | 移动算法、碰撞、预测、纠正 | 移动参数、动作表现 |
| 战斗系统 | 战斗规则、状态和生命周期 | 战斗表现与差异化流程 |
| 技能系统 | GAS、技能框架、公共任务 | 具体技能编排 |
| 普攻系统 | 连招窗口、输入缓存、取消规则 | 动画、音效、技能配置 |
| 伤害系统 | 伤害公式、暴击、减伤 | 伤害表现、飘字 |
| 受击系统 | 硬直、霸体、击飞计算 | 受击动画与特效 |
| 闪避系统 | 无敌窗口、消耗、位移 | 闪避残影和表现 |
| 弹反系统 | 判定时间、攻击类型检查 | 弹反动画和镜头 |
| 碰撞系统 | 武器扫掠、命中筛选 | 检测参数、Socket 配置 |
| 动画系统 | 动画数据、复杂计算 | 状态机、AnimGraph |
| AI 系统 | 感知、复杂决策、自定义任务 | 行为树组织、参数配置 |
| Boss 系统 | 阶段规则、技能选择框架 | 特殊阶段演出 |
| 相机系统 | 相机框架、碰撞、跟随算法 | 镜头参数、震动、演出 |
| UI 系统 | 数据、逻辑、界面管理 | 布局、动画、美术 |
| 背包系统 | 物品管理、排序、存档 | 界面和交互表现 |
| 任务系统 | 任务框架、条件、存档 | 特殊任务和剧情事件 |
| 关卡系统 | 流送、资源管理、公共机制 | 关卡事件、机关、演出 |
| 网络系统 | 复制、预测、回滚、校验 | 同步后的表现 |
| 资源系统 | AssetManager、异步加载 | 指定资源 |
| 存档系统 | 序列化、版本兼容 | 存档界面 |
| 性能优化 | 多线程、内存、算法 | 减少高频节点与资源依赖 |

---

# 十八、哪些逻辑不建议大量使用蓝图

以下场景值得优先考虑 C++。

## 18.1 高频 Tick 逻辑

例如：

- 每帧计算所有敌人距离。
- 每帧检测大量技能状态。
- 每帧执行复杂数学计算。
- 每个 UI 每帧重新获取数据。
- 大量角色每帧遍历其他 Actor。

## 18.2 大量循环

例如：

```cpp
for (int32 i = 0; i < 10000; ++i)
{
    UpdateMonster(i);
}
```

尤其是循环内部还存在大量函数调用、数组复制和对象访问的情况。

## 18.3 复杂数据结构

例如：

- 八叉树。
- 动态 AABB Tree。
- 空间哈希。
- 优先队列。
- 自定义内存池。
- ECS 数据管理。
- 自定义网络序列化。

## 18.4 多线程任务

例如：

- 大规模 AI 计算。
- 批量路径规划。
- 大规模位置预测。
- 数据解压。
- 批量数据处理。

C++ 可以使用：

```cpp
ParallelFor(...);

UE::Tasks::Launch(...);

Async(...);
```

不过 C++ 多线程代码也不能随意读写 Actor 和 UObject，需要合理划分线程安全数据和游戏线程操作。

## 18.5 核心业务规则

例如：

- 伤害最终结算。
- 技能资源消耗。
- 角色死亡。
- 状态互斥。
- 网络校验。
- 存档版本迁移。

这些逻辑通常需要较好的可测试性、可维护性和统一入口。

---

# 十九、哪些逻辑非常适合蓝图

| 场景 | 适合原因 |
|---|---|
| 角色差异化配置 | 直观、易修改 |
| 特效和音效 | 方便调试与预览 |
| UI 布局 | 所见即所得 |
| 技能表现编排 | 迭代速度快 |
| 动画状态机 | 图形化表达清晰 |
| 关卡机关 | 事件驱动、逻辑局部 |
| 剧情演出 | 资源组合方便 |
| 原型验证 | 快速验证玩法 |
| 临时调试工具 | 开发成本低 |
| Data-Only Blueprint | 只覆盖默认属性，维护成本低 |

### Data-Only Blueprint（纯数据蓝图）

这是非常值得掌握的一种开发方式。

假设整个火球技能已经由 C++ 实现。

```cpp
UCLASS(Blueprintable)
class UFireBallAbility : public UGameplayAbility
{
    GENERATED_BODY()

protected:

    UPROPERTY(EditDefaultsOnly)
    float Damage = 100.0f;

    UPROPERTY(EditDefaultsOnly)
    float Speed = 1500.0f;

    UPROPERTY(EditDefaultsOnly)
    float ExplosionRadius = 300.0f;

    UPROPERTY(EditDefaultsOnly)
    TObjectPtr<UNiagaraSystem> ExplosionEffect;
};
```

可以创建多个蓝图子类，只修改参数。

| 蓝图 | 伤害 | 飞行速度 | 爆炸范围 |
|---|---:|---:|---:|
| GA_FireBall_Lv1 | 100 | 1500 | 300 |
| GA_FireBall_Lv2 | 200 | 1800 | 400 |
| GA_FireBall_Lv3 | 350 | 2000 | 500 |

这些蓝图不需要编写事件图逻辑。

运行时主要执行继承而来的 C++ 代码，因此不会因为存在蓝图子类，就让整套技能逻辑都经过蓝图虚拟机。

如果只有数值和资源差异，使用普通 DataAsset 也可能更方便。

---

# 二十、蓝图和 C++ 混合开发的常见错误

## 错误一：把所有逻辑写在角色蓝图中

例如：

```text
BP_Player
    攻击
    技能
    移动
    背包
    装备
    任务
    网络
    存档
    UI
    音效
```

容易形成巨型蓝图，维护成本不断增加。

推荐使用组件化设计：

```mermaid
flowchart TD
    A["ACombatCharacter"]

    A --> B["CombatComponent<br/>战斗组件"]
    A --> C["AbilitySystemComponent<br/>能力系统组件"]
    A --> D["MovementComponent<br/>移动组件"]
    A --> E["EquipmentComponent<br/>装备组件"]
    A --> F["InteractionComponent<br/>交互组件"]
    A --> G["TargetingComponent<br/>目标选择组件"]
```

## 错误二：所有变量都 BlueprintReadWrite

容易绕过业务规则。

推荐使用：

```cpp
UPROPERTY(BlueprintReadOnly)
float Health;
```

配合：

```cpp
UFUNCTION(BlueprintCallable)
void ApplyCombatDamage(float Damage);
```

## 错误三：C++ 和蓝图各维护一份状态

例如：

```cpp
// C++
bool bIsAttacking;
```

蓝图中又定义：

```cpp
// 蓝图独立变量
bool IsPlayingAttack;
```

如果两者都被用于判断角色能否攻击，就可能出现状态不一致。

推荐让战斗组件或 GAS 维护统一的战斗状态，动画与表现系统读取或监听该状态。

## 错误四：使用 Delay 管理关键战斗状态

例如：

```text
开始闪避
设置无敌
Delay 0.3 秒
取消无敌
```

如果中间发生技能取消、死亡、对象销毁或状态重新进入，就可能产生生命周期问题。

更适合使用：

- 统一的状态生命周期。
- GameplayEffect 持续时间。
- AbilityTask。
- 可取消的 Timer。
- 基于时间戳的判定。

## 错误五：频繁使用 Cast 到具体蓝图类

例如在多个系统中依赖：

```cpp
Cast To BP_Player
Cast To BP_Boss
Cast To BP_Weapon
```

除了形成较强的模块耦合，还可能引入具体蓝图资产的硬依赖。

建议根据场景使用：

- C++ 基类。
- `UInterface`。
- ActorComponent。
- GameplayTag。
- 委托。
- 缓存已获取的对象引用。

需要注意，单次类型转换本身通常并不昂贵，真正需要警惕的是高频调用和不必要的资源依赖。

---

# 二十一、如何判断一个功能应该用蓝图还是 C++

可以按照下面的流程进行判断。

```mermaid
flowchart TD
    A["新增游戏功能"]
    B{"涉及引擎底层、多线程<br/>或复杂网络机制？"}
    C{"高频、大规模计算？"}
    D{"属于多个系统共享的<br/>核心业务规则？"}
    E{"主要是资源、数值配置？"}
    F{"需要频繁调整表现<br/>或快速验证玩法？"}

    G["优先使用 C++"]
    H["C++ 框架加蓝图扩展"]
    I["DataAsset / DataTable<br/>或纯数据蓝图"]
    J["优先使用蓝图"]
    K["结合复杂度和团队情况选择"]

    A --> B
    B -->|是| G
    B -->|否| C
    C -->|是| G
    C -->|否| D
    D -->|是| H
    D -->|否| E
    E -->|是| I
    E -->|否| F
    F -->|是| J
    F -->|否| K

    style G fill:#a65b25,color:#fff
    style H fill:#68469a,color:#fff
    style I fill:#277b62,color:#fff
    style J fill:#2866a8,color:#fff
```

一个实用的判断方法是：

| 问题 | 优先选择 |
|---|---|
| 需要大量计算吗？ | C++ |
| 需要复杂数据结构吗？ | C++ |
| 需要深入控制网络预测吗？ | C++ |
| 需要多个系统复用吗？ | C++ 框架 |
| 需要策划频繁调整吗？ | 蓝图或数据配置 |
| 只是参数不同吗？ | 数据配置 |
| 只是表现不同吗？ | 蓝图 |
| 需要快速验证一个玩法吗？ | 蓝图 |
| 已经确定是 CPU 性能瓶颈吗？ | 分析后迁移或优化 C++ |

---

# 二十二、蓝图和 C++ 高频面试题及答案

## 面试题 1：蓝图和 C++ 有什么区别？项目中如何分工？

**参考回答：**

蓝图是 UE 提供的可视化脚本系统，普通玩法蓝图经过编译后主要生成字节码，由蓝图虚拟机执行。C++ 则经过编译器生成原生机器码，具有更高的执行效率和底层控制能力。

实际项目中，我会使用 C++ 构建角色、战斗、技能、移动、网络和资源管理等核心框架，再通过反射系统向蓝图暴露接口。

蓝图主要负责具体角色的差异化表现、动画、特效、音效和玩法编排。对于纯数值和资源差异，还会单独使用 DataAsset 或 DataTable 进行管理。

---

## 面试题 2：为什么蓝图比 C++ 慢？

蓝图需要经过虚拟机解释执行，存在字节码解析、指令分发、函数桥接、参数传递以及部分数据复制等额外开销。

同时，蓝图字节码难以享受原生编译器提供的函数内联、寄存器分配、自动向量化等优化。

在大量循环、高频数学计算和大量实体更新场景中，这些额外成本会比较明显。

---

## 面试题 3：蓝图调用 C++ 的底层原理是什么？

UHT 会为可反射的原生函数生成桥接代码，并将其注册到 UE 反射系统中。

蓝图编译后生成相应的函数调用字节码。

运行时虚拟机执行调用指令，找到目标 `UFunction`，通过对应的原生调用入口解析参数，最终调用真实的 C++ 函数，并返回执行结果。

关键类型包括：

- `UFunction`
- `FFrame`
- `FProperty`
- `FNativeFunctionRegistrar`
- `execXXX`

---

## 面试题 4：C++ 如何调用蓝图？

主要通过：

- `BlueprintImplementableEvent`
- `BlueprintNativeEvent`
- 动态委托。
- 蓝图接口。
- `ProcessEvent` 反射调用。

其中前两种是最常见的继承式扩展方式。

UHT 会生成对应的事件入口，运行时通过反射系统找到实际对象上的目标函数，并进行分发。

---

## 面试题 5：BlueprintNativeEvent 和 BlueprintImplementableEvent 有什么区别？

`BlueprintImplementableEvent` 由蓝图提供实现，没有普通的 C++ 默认函数体。

`BlueprintNativeEvent` 允许 C++ 通过 `_Implementation()` 提供默认实现，同时允许蓝图重写。

如果蓝图没有重写，执行 C++ 默认实现。如果蓝图进行了重写，通常执行蓝图版本，也可以显式调用父类版本。

---

## 面试题 6：蓝图继承 C++ 后，继承的 C++ 函数也会变慢吗？

不会因为继承关系本身就变成蓝图字节码。

蓝图子类继承的原生函数仍然是 C++ 机器码。

如果由蓝图发起调用，会存在额外的虚拟机调用开销。如果 C++ 直接调用普通原生函数，则可以保持正常的原生调用路径。

---

## 面试题 7：蓝图能不能使用多线程？

普通玩法蓝图的事件逻辑主要在游戏线程运行。

部分引擎系统提供了线程安全的蓝图执行能力，例如动画蓝图的线程安全更新。

另外，可以使用 C++ 封装异步任务、线程池或 UE Tasks，再向蓝图暴露异步节点。

蓝图发起一个异步任务，并不意味着整个蓝图事件图都进入了工作线程。

---

## 面试题 8：蓝图 Tick 一定比 C++ Tick 慢很多吗？

不一定。

如果 Tick 只是偶尔调用少量原生函数，性能差异可能较小。

如果 Tick 中存在大量蓝图循环、复杂计算和大量小节点调用，差异可能非常明显。

还需要考虑 Actor 数量、Tick 调度成本和实际底层业务开销。

优化时通常先使用 Unreal Insights、`stat game` 等工具定位瓶颈，再考虑事件驱动、降频、批量处理或迁移 C++。

---

## 面试题 9：蓝图是否也使用垃圾回收？

是的。

蓝图生成类的实例仍然属于 UObject 体系，受到 UE GC 和对象生命周期机制管理。

C++ 中的 UObject 同样使用 GC，而普通 C++ 对象还可以通过 RAII、智能指针等方式管理生命周期。

---

## 面试题 10：为什么项目中的核心变量通常设置为 BlueprintReadOnly？

为了保证状态修改入口统一。

例如生命值修改可能同时涉及：

- 伤害计算。
- 网络权限。
- 死亡判定。
- 属性复制。
- UI 通知。
- 技能取消。

如果蓝图直接 Set Health，就可能绕过这些必要流程。

因此通常只允许蓝图读取当前生命值，通过 `ApplyDamage`、`Heal` 等接口进行修改。

---

## 面试题 11：如何优化一个非常复杂的蓝图？

我一般按照以下顺序处理：

1. 使用 Unreal Insights 确认真正的性能瓶颈。
2. 检查不必要的 Tick。
3. 将轮询改为事件驱动。
4. 缓存重复查询的数据。
5. 检查复杂纯函数的重复求值。
6. 减少大数组和复杂结构体复制。
7. 优化循环和算法。
8. 将高频计算封装为批量 C++ 接口。
9. 使用组件和接口降低耦合。
10. 检查硬引用、资源依赖和加载情况。
11. 在相同场景下重新测试性能。

---

## 面试题 12：如果让你设计一套战斗系统，你会如何划分蓝图和 C++？

**建议重点掌握这道题。**

参考回答：

> 我会使用 C++ 实现战斗系统的公共框架，包括 GAS 能力系统组件、AttributeSet、技能生命周期、输入缓存、连招窗口、技能互斥、伤害计算、碰撞检测和网络预测。
>
> 通过 BlueprintCallable 向蓝图暴露完整的业务操作，通过 BlueprintImplementableEvent、BlueprintNativeEvent 和动态多播委托提供表现与扩展入口。
>
> 蓝图主要负责具体技能的动画、特效、音效、镜头和差异化流程。技能倍率、冷却时间、攻击范围等参数使用 DataAsset 或 DataTable 管理。
>
> 对于大量怪物、高频碰撞检测和复杂数学运算，我会优先使用 C++ 批量计算，并结合空间划分、分帧更新和多线程等方式进行优化。多人游戏中的最终战斗判定由服务器负责。

---

# 二十三、建议重点阅读的引擎源码

如果准备中高级 UE5 客户端面试，建议继续阅读以下文件。

| 源码文件或目录 | 重点关注 |
|---|---|
| `CoreUObject/Public/UObject/Object.h` | UObject、ProcessEvent |
| `CoreUObject/Public/UObject/Class.h` | UClass、UFunction |
| `CoreUObject/Public/UObject/Stack.h` | FFrame 执行栈 |
| `CoreUObject/Public/UObject/Script.h` | 字节码相关定义 |
| `CoreUObject/Private/UObject/ScriptCore.cpp` | 蓝图虚拟机、函数分发 |
| `CoreUObject/Private/UObject/Class.cpp` | UClass、UFunction 实现 |
| `Engine/Classes/Engine/Blueprint.h` | UBlueprint |
| `Engine/Classes/Engine/BlueprintGeneratedClass.h` | 蓝图生成类 |
| `Editor/KismetCompiler/` | 蓝图编译器 |
| `Editor/BlueprintGraph/` | 蓝图节点相关实现 |
| `Intermediate/Build/` | UHT 自动生成的反射代码 |

不同 UE5 小版本的具体目录和实现可能存在调整。

建议重点跟踪以下函数：

```cpp
UObject::ProcessEvent()

UFunction::Invoke()

FFrame::Step()

UObject::ProcessInternal()

UObject::CallFunction()

UObject::FindFunction()

UObject::FindFunctionChecked()

FKismetCompilerContext::Compile()
```

同时可以直接打开项目生成的 `.gen.cpp` 文件，搜索自己定义的 `execAttack`、`execTryDodge` 等函数，这是理解蓝图与 C++ 桥接机制非常直观的方法。

---

# 二十四、最终总结

对于 UE5 商业游戏客户端开发，可以将整体架构归纳为四层。

| 层级 | 核心职责 | 技术选择 |
|---|---|---|
| 引擎底层 | 渲染、物理、线程、GC、网络 | C++ |
| 游戏框架层 | 战斗、移动、技能、AI、资源管理 | C++ |
| 数据配置层 | 属性、技能倍率、资源路径、曲线 | DataAsset、DataTable |
| 游戏内容层 | 动画、特效、音效、UI、玩法编排 | 蓝图 |

**最值得记住的六条原则：**

1. **C++ 定义规则，蓝图扩展具体行为。**
2. **C++ 管理关键状态，蓝图监听状态变化。**
3. **C++ 处理高频计算，蓝图组织低频事件。**
4. **C++ 定义数据结构，配置资产提供具体数据。**
5. **C++ 提供统一接口，蓝图尽量避免直接修改内部状态。**
6. **性能优化以实际分析结果为依据，优先解决高频调用和算法问题。**

对于你准备的 UE 动作游戏客户端岗位，尤其建议掌握 **蓝图虚拟机、UHT 反射代码生成、ProcessEvent、UFunction、FFrame、蓝图与 C++ 双向调用、GAS 混合架构以及蓝图性能优化**。这些知识能够把蓝图的日常使用与 UE 引擎底层原理真正联系起来。
