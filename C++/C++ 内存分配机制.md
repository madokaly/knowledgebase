# C++ 内存分配机制详解

对于 UE5 游戏客户端开发，尤其是动作游戏、战斗系统、大量怪物同屏等场景，内存分配是非常重要的底层知识，也是中高级 C++ 面试的高频考点。

例如以下问题都与内存分配机制有关。

- 为什么栈内存分配比堆内存分配快？
- `new` 一个对象，底层到底执行了什么？
- `malloc` 每次都会向操作系统申请内存吗？
- `free` 只传入一个指针，怎么知道释放多大的内存？
- 为什么释放内存后，任务管理器中的内存占用没有下降？
- 为什么频繁创建和销毁对象会导致游戏卡顿？
- 内存池和对象池有什么区别？
- UE5 为什么要实现自己的内存分配器？
- `TArray` 扩容为什么可能导致指针失效？
- `UObject` 的内存分配和普通 C++ 对象有什么区别？

下面从操作系统、C++ 底层实现到 UE5 商业项目应用，逐层讲解。

# 一、C++ 内存整体架构

首先建立一个完整的知识体系。

```mermaid
flowchart TD
    A["C++ 游戏业务代码"]
    A --> B["局部变量<br/>自动存储期"]
    A --> C["动态内存分配<br/>new / malloc"]
    A --> D["全局变量 / static"]
    A --> E["thread_local<br/>线程局部变量"]

    B --> F["线程栈 Stack"]
    C --> G["内存分配器 Allocator"]
    D --> H["静态存储区"]
    E --> I["线程局部存储 TLS"]

    G --> J["内存池 / 空闲链表<br/>线程缓存 / 大块分配"]
    J --> K["操作系统虚拟内存管理"]

    F --> K
    H --> K
    I --> K

    K --> L["页表与地址映射"]
    L --> M["物理内存 RAM"]

    style G fill:#ffda91,color:#222
    style J fill:#ffda91,color:#222
    style K fill:#a6d6ff,color:#222
    style M fill:#a9e5b5,color:#222
```

整个过程可以分成四层。

| 层级 | 主要职责 | 相关技术 |
|---|---|---|
| 业务层 | 创建、使用、销毁对象 | new、delete、智能指针 |
| 分配器层 | 管理和复用内存块 | malloc、内存池、FMalloc |
| 操作系统层 | 管理进程的虚拟地址空间 | VirtualAlloc、mmap |
| 硬件层 | 地址转换、实际数据存储 | MMU、TLB、RAM、Cache |

**理解内存分配机制最重要的一点，就是区分对象生命周期、内存块生命周期和物理内存生命周期。**

这三者可以完全不同。

---

# 二、C++ 程序的内存分区

面试中经常会问，C++ 程序的内存分为哪几个区域？

常见的工程划分如下。

| 内存区域 | 英文 | 存储内容 | 管理方式 |
|---|---|---|---|
| 栈区 | Stack | 局部变量、函数调用信息 | 编译器生成的代码自动管理 |
| 堆区 | Heap | 动态分配的内存 | 分配器、程序或 RAII 管理 |
| 全局初始化区 | Data | 已初始化的全局、静态变量 | 程序运行时管理 |
| 全局未初始化区 | BSS | 零初始化的全局、静态变量 | 程序运行时管理 |
| 只读数据区 | ROData | 字符串字面量、部分常量 | 系统和程序管理 |
| 代码区 | Text | 编译后的机器指令 | 系统管理 |
| 线程局部存储区 | TLS | thread_local 变量 | 每个线程独立管理 |

这是常见操作系统和编译器的实现方式。严格来说，C++ 标准定义的是四种存储期，分别是自动存储期、静态存储期、线程存储期和动态存储期，并没有强制要求这些内存区域必须如何布局。[eel.is](https://eel.is/c%2B%2Bdraft/basic.stc?utm_source=chatgpt.com)

## 2.1 通过代码理解内存分区

```cpp
#include <vector>

// 全局初始化区 Data
int GPlayerLevel = 10;

// 全局零初始化区 BSS
int GMonsterCount;

// 静态存储区
static int GDamage = 100;

// 每个线程拥有独立的一份
thread_local int GThreadIndex = 0;

void Attack()
{
    // 通常位于栈上，也可能被优化到寄存器
    int Damage = 100;

    // 局部静态变量
    // 生命周期持续到程序结束阶段
    static int AttackCount = 0;

    // Ptr 指针变量通常位于栈上
    // new 出来的 int 位于动态分配的内存中
    int* Ptr = new int(100);

    // Name 指针通常位于栈上
    // "Boss" 字符串字面量通常位于只读数据区
    const char* Name = "Boss";

    // 容器对象本身通常位于栈上
    // 元素缓冲区由默认分配器动态申请
    std::vector<int> Targets;

    Targets.push_back(100);

    delete Ptr;
}
```

### 实际内存归属

| 变量 | 通常所在区域 |
|---|---|
| GPlayerLevel | Data |
| GMonsterCount | BSS |
| GDamage | Data |
| GThreadIndex | TLS |
| Damage | 栈或寄存器 |
| AttackCount | BSS |
| Ptr | 栈或寄存器 |
| `*Ptr` | 堆 |
| Name | 栈或寄存器 |
| `"Boss"` | 只读数据区 |
| Targets 对象 | 栈 |
| Targets 元素缓冲区 | 堆 |

### 高频面试题：指针存放在堆上还是栈上？

取决于指针变量自身的存储方式，以及它所指向对象的存储方式。

```cpp
int* Ptr = new int(100);
```

```mermaid
flowchart LR
    subgraph A["栈区"]
        B["Ptr 指针变量<br/>0x2000"]
    end

    subgraph C["堆区"]
        D["地址 0x2000<br/>int = 100"]
    end

    B -->|保存目标地址| D

    style B fill:#a6d6ff,color:#222
    style D fill:#ffda91,color:#222
```

再看一个例子。

```cpp
struct FSkill
{
    int Damage;
    int* TargetID;
};

FSkill* Skill = new FSkill();

Skill->TargetID = new int(100);
```

此时：

- `Skill` 指针变量通常在栈上。
- `FSkill` 对象在堆上。
- `Damage` 作为对象成员，也在堆上。
- `TargetID` 指针作为对象成员，同样在堆上。
- `TargetID` 指向的 `int` 位于另一块堆内存。

**成员变量通常跟随所属对象存储。指针本身和指针指向的数据需要分别判断。**

上述代码还需要先释放 `TargetID`，再释放 `Skill`，或者使用智能指针管理成员资源。

---

# 三、栈内存分配机制（Stack）

**面试频率 ★★★★★**

## 3.1 什么是栈内存？

栈是一种具有后进先出特点的内存管理结构。

LIFO（Last In First Out，后进先出）。

每个线程通常都有自己的调用栈，用来保存：

- 函数局部变量。
- 函数返回地址。
- 需要保存的寄存器。
- 部分函数参数。
- 临时计算数据。
- 函数调用所需的其他信息。

## 3.2 函数调用过程中如何分配栈内存？

```cpp
void CalculateDamage()
{
    int Damage = 100;
    float CritRate = 0.5f;
}

void Attack()
{
    int SkillID = 1001;

    CalculateDamage();
}

int main()
{
    int PlayerID = 1;

    Attack();

    return 0;
}
```

执行过程如下。

```mermaid
sequenceDiagram
    participant M as main
    participant A as Attack
    participant D as CalculateDamage
    participant S as 线程栈

    M->>S: 建立 main 栈帧
    M->>A: 调用 Attack
    A->>S: 建立 Attack 栈帧
    A->>D: 调用 CalculateDamage
    D->>S: 建立 CalculateDamage 栈帧
    D->>S: 撤销当前栈帧
    D-->>A: 返回
    A->>S: 撤销 Attack 栈帧
    A-->>M: 返回
    M->>S: 撤销 main 栈帧
```

### 什么是栈帧？

Stack Frame（栈帧），可以理解为一次函数调用占用和管理的一组栈空间。

在 `CalculateDamage()` 执行期间，逻辑上的调用栈如下。

| 栈帧 | 存储内容 |
|---|---|
| CalculateDamage 栈帧，栈顶 | Damage、CritRate、调用信息 |
| Attack 栈帧 | SkillID、调用信息 |
| main 栈帧 | PlayerID、调用信息 |

当 `CalculateDamage()` 返回时，其使用的栈空间可以被后续函数调用复用。

实际编译时，函数内联、寄存器分配等优化可能消除部分栈帧。

---

## 3.3 栈内存分配底层原理

CPU 中有一个重要的寄存器。

**SP（Stack Pointer，栈指针）**

在 x86-64 架构中通常称为 `RSP`。

对于常见的向低地址增长的栈，分配栈空间通常只需要调整栈指针。

例如：

```cpp
void Test()
{
    int A = 10;
    int B = 20;
    int C = 30;
}
```

简化后的 x86-64 汇编示意如下。

```asm
; 为当前函数预留 32 字节的栈空间
sub rsp, 32

; 初始化局部变量
mov DWORD PTR [rsp], 10
mov DWORD PTR [rsp+4], 20
mov DWORD PTR [rsp+8], 30

; 恢复栈指针，释放栈空间
add rsp, 32

; 函数返回
ret
```

这里的 32 字节仅用于演示，具体大小取决于 ABI（应用程序二进制接口）、内存对齐以及编译器优化。

假设原来的栈指针地址是 `0x1000`。

| 操作 | RSP 地址 |
|---|---|
| 初始状态 | 0x1000 |
| 分配 32 字节 | 0x0FE0 |
| 释放 32 字节 | 0x1000 |

整个分配过程通常不需要寻找空闲内存块，也不需要维护复杂的空闲链表。

这就是栈分配速度通常非常快的原因。

## 3.4 栈内存释放会清空数据吗？

一般不会。

```cpp
void Test()
{
    int Damage = 100;
}
```

函数结束后，这块内存里的数据可能暂时仍然是 `100`。

但变量的生命周期已经结束，后续函数可以覆盖这段内存。

```cpp
int* GetDamage()
{
    int Damage = 100;

    // 错误！返回局部变量地址
    return &Damage;
}

void Attack()
{
    int* Ptr = GetDamage();

    // 未定义行为
    int Value = *Ptr;
}
```

这种情况叫作：

**Dangling Pointer（悬空指针）**。

即使某一次运行能够正确读出 `100`，代码仍然存在错误。

---

## 3.5 栈溢出（Stack Overflow）

栈空间通常存在大小限制。

### 情况一：无限递归

```cpp
void Attack()
{
    Attack();
}
```

如果编译器没有将递归优化掉，每次调用都会继续消耗栈空间，最终可能发生栈溢出。

### 情况二：局部变量过大

```cpp
void Calculate()
{
    // 常见平台上约 40 MB
    int Data[10000000];

    // 使用 Data ...
}
```

如此大的局部数组很容易超过线程栈的容量。

游戏开发中更适合使用动态容器。

```cpp
void Calculate()
{
    TArray<int32> Data;

    Data.SetNum(10000000);
}
```

这仍然需要大量内存，但默认情况下元素缓冲区通过动态分配获得。

还要注意，工作线程的栈大小可能与游戏主线程不同。

---

# 四、堆内存分配机制（Heap）

**面试频率 ★★★★★**

## 4.1 什么是堆内存？

堆内存主要用于动态分配，可以让内存的使用时间跨越函数调用和作用域。

```cpp
struct FMonster
{
    int HP;
    int Attack;
};

FMonster* CreateMonster()
{
    FMonster* Monster = new FMonster();

    Monster->HP = 1000;
    Monster->Attack = 100;

    return Monster;
}
```

即使 `CreateMonster()` 执行结束，动态创建的 `FMonster` 对象仍然存在。

直到执行：

```cpp
delete Monster;
```

或者由拥有该对象的智能指针负责销毁。

## 4.2 堆内存为什么比栈内存分配慢？

因为堆需要支持：

- 任意大小的内存申请。
- 任意顺序的内存释放。
- 多线程同时分配。
- 不同的内存对齐要求。
- 空闲内存复用。
- 内存碎片管理。
- 必要时向操作系统申请更多内存。

例如：

```cpp
int* A = new int(10);
int* B = new int(20);
int* C = new int(30);

delete B;

int* D = new int(40);
```

分配器需要记录 `B` 原先占用的空间已经可以复用。

后续申请的 `D` 有可能直接复用这块内存。

```mermaid
flowchart TB
    subgraph S1["第一次分配"]
        direction LR
        A1["A 已使用"] --- B1["B 已使用"] --- C1["C 已使用"]
    end

    subgraph S2["释放 B"]
        direction LR
        A2["A 已使用"] --- B2["空闲内存"] --- C2["C 已使用"]
    end

    subgraph S3["分配 D"]
        direction LR
        A3["A 已使用"] --- D3["D 复用空间"] --- C3["C 已使用"]
    end

    S1 --> S2 --> S3

    style B2 fill:#b9e7bc,color:#222
    style D3 fill:#ffda91,color:#222
```

这是简化示意，实际分配地址和复用顺序由分配器决定。

## 4.3 栈和堆的区别总结

| 对比项 | 栈 Stack | 堆 Heap |
|---|---|---|
| 分配方式 | 通常调整栈指针 | 内存分配器管理 |
| 分配速度 | 通常非常快 | 取决于分配器及缓存 |
| 释放方式 | 离开作用域时自动管理 | 手动释放或 RAII |
| 生命周期 | 通常受作用域限制 | 可独立于创建它的作用域 |
| 空间大小 | 单个线程通常较小 | 可使用较大的进程地址空间 |
| 内存碎片 | 通常没有外部碎片问题 | 可能存在 |
| 多线程 | 每个线程通常独立 | 通常共享地址空间 |
| 访问局部性 | 通常较好 | 取决于数据布局 |
| 常见问题 | 栈溢出、返回局部地址 | 泄漏、重复释放、悬空指针 |

### 高频面试题：栈上的数据访问一定比堆上的数据快吗？

不一定。

CPU 访问内存时，主要受到以下因素影响：

- CPU Cache 命中率。
- 数据是否连续。
- 地址转换缓存 TLB 是否命中。
- 是否发生缺页。
- 是否存在多线程缓存竞争。

如果堆上的数据连续存储，并且已经进入 CPU Cache，访问速度同样可以非常快。

**栈通常具有明显优势的是分配和回收成本。数据访问速度主要取决于内存布局和缓存命中率。**

---

# 五、new 和 delete 的底层实现

**面试频率 ★★★★★**

这是 C++ 内存管理中最核心的知识点之一。

## 5.1 new 到底做了什么？

```cpp
class FSkill
{
public:
    int Damage;

    FSkill(int InDamage)
        : Damage(InDamage)
    {
        // 构造函数
    }

    ~FSkill()
    {
        // 析构函数
    }
};

FSkill* Skill = new FSkill(100);
```

一次普通的 `new` 表达式可以分为三个主要步骤。

```mermaid
flowchart TD
    A["new FSkill(100)"]
    A --> B["计算对象大小和对齐要求"]
    B --> C["调用 operator new<br/>申请原始内存"]
    C --> D{"分配成功？"}
    D -->|失败| E["通常抛出 std::bad_alloc"]
    D -->|成功| F["调用构造函数<br/>初始化对象"]
    F --> G{"构造成功？"}
    G -->|成功| H["返回对象指针"]
    G -->|异常| I["调用匹配的释放函数<br/>并继续传播异常"]

    style C fill:#ffda91,color:#222
    style F fill:#a6d6ff,color:#222
    style H fill:#ace7b8,color:#222
    style I fill:#ffb8b8,color:#222
```

简化后的等价逻辑如下，针对普通对齐、使用全局分配函数的类型。

```cpp
// 第一步，申请一块原始内存
void* Memory = ::operator new(sizeof(FSkill));

FSkill* Skill = nullptr;

try
{
    // 第二步，在指定内存上构造对象
    Skill = ::new (Memory) FSkill(100);
}
catch (...)
{
    // 如果构造函数抛出异常，释放原始内存
    ::operator delete(Memory);

    throw;
}
```

这里有两个非常重要的概念。

| 名称 | 作用 |
|---|---|
| `new` 表达式 | 分配内存并初始化对象 |
| `operator new` | 分配原始内存 |
| Placement New | 在指定内存地址构造对象 |

普通 `new` 分配失败时通常抛出 `std::bad_alloc`。如果初始化过程中抛出异常，并且能够找到匹配的释放函数，语言会负责调用该释放函数。[eel.is](https://eel.is/c%2B%2Bdraft/new.delete.single?utm_source=chatgpt.com)

---

## 5.2 delete 到底做了什么？

```cpp
delete Skill;
```

通常分为两个步骤。

```cpp
// 第一步，调用析构函数
Skill->~FSkill();

// 第二步，归还原始内存
::operator delete(Skill);
```

这是普通非空对象的简化逻辑。

```mermaid
flowchart TD
    A["delete Skill"]
    A --> B{"是否为空指针？"}
    B -->|是| C["安全结束"]
    B -->|否| D["执行析构函数"]
    D --> E["释放对象持有的资源"]
    E --> F["调用 operator delete"]
    F --> G["内存归还分配器"]
    G --> H["缓存复用或归还操作系统"]

    style D fill:#a6d6ff,color:#222
    style F fill:#ffda91,color:#222
```

### 为什么析构函数和释放内存必须分开理解？

```cpp
class FSkill
{
public:
    int* DamageList;

    FSkill()
    {
        DamageList = new int[100];
    }

    ~FSkill()
    {
        delete[] DamageList;
    }
};
```

执行：

```cpp
FSkill* Skill = new FSkill();

delete Skill;
```

实际上需要处理两块独立的内存。

```mermaid
flowchart LR
    A["Skill 指针"]
    A --> B["FSkill 对象内存"]
    B --> C["DamageList<br/>100 个 int"]
    
    D["析构函数"] -->|释放数组| C
    E["operator delete"] -->|释放对象内存| B

    style B fill:#a6d6ff,color:#222
    style C fill:#ffda91,color:#222
```

如果只释放 `FSkill` 自身的内存，没有正确执行析构函数，内部申请的资源就可能泄漏。

实际项目中，这类成员优先使用 `std::vector`、`TArray` 或智能指针管理。

---

# 六、new、malloc、delete、free 的区别

**面试频率 ★★★★★**

## 6.1 malloc 的使用

```cpp
#include <cstdlib>

// 申请能够容纳 100 个 int 的内存
int* Data = static_cast<int*>(
    std::malloc(sizeof(int) * 100)
);

// 检查分配是否成功
if (Data != nullptr)
{
    Data[0] = 100;

    // 释放内存
    std::free(Data);
}
```

`malloc` 主要负责申请指定字节大小的内存。

它不会主动调用用户定义的构造函数。

`free` 负责归还对应的内存，也不会主动调用析构函数。

## 6.2 核心区别

| 对比项 | new | malloc |
|---|---|---|
| 所属体系 | C++ 语言表达式 | C 标准库函数 |
| 参数 | 类型和初始化参数 | 字节大小 |
| 返回值 | 对应类型的指针 | `void*` |
| 调用构造函数 | 会按初始化规则执行 | 不会 |
| 分配失败 | 默认抛出 `bad_alloc` | 返回空指针 |
| 自定义分配 | 可以重载 operator new | 不能通过 C++ 运算符重载 |
| 释放方式 | delete | free |
| 释放时调用析构函数 | 会 | 不会 |
| 超对齐类型 | 现代 C++ 支持对齐分配 | 通常需要专用对齐接口 |

需要额外注意，现代 C++ 对 `malloc` 等函数存在隐式生命周期对象创建规则，但它仍然不会替你执行 `std::string`、`std::vector` 等类型所需的构造逻辑。[eel.is](https://eel.is/c%2B%2Bdraft/c.malloc?utm_source=chatgpt.com)

## 6.3 new 和 malloc 可以混用吗？

不能混用不匹配的分配和释放接口。

```cpp
// 错误
int* A = new int(10);

free(A);
```

```cpp
// 错误
int* B = static_cast<int*>(malloc(sizeof(int)));

delete B;
```

即使某个平台的 `operator new` 内部恰好使用 `malloc`，这种混用仍然是未定义行为。

正确配对如下。

| 申请方式 | 对应释放方式 |
|---|---|
| new | delete |
| new[] | delete[] |
| malloc | free |
| calloc | free |
| realloc 成功返回的内存 | free |
| `::operator new` | `::operator delete` |
| `FMemory::Malloc` | `FMemory::Free` |

## 6.4 new 和 new[] 有什么区别？

```cpp
FSkill* Skill = new FSkill(100);

delete Skill;
```

创建单个对象。

```cpp
struct FMonster
{
    int HP = 100;
};

FMonster* Monsters = new FMonster[100];

delete[] Monsters;
```

创建 100 个对象。

对于具有非平凡析构函数的类型，`delete[]` 需要知道有多少个对象需要析构，并按逆序执行析构。

一种常见实现是在数组前面存储额外信息。

| 数组额外信息 | 元素 0 | 元素 1 | 元素 2 | … | 元素 99 |
|---|---|---|---|---|---|
| 数量等信息 | Monster | Monster | Monster | … | Monster |

这种额外信息通常称为 **Array Cookie（数组元数据）**。

具体是否存在、保存哪些信息、占用多少字节取决于编译器和 ABI，C++ 标准允许数组分配具有额外开销。[eel.is](https://eel.is/c%2B%2Bdraft/expr.new?utm_source=chatgpt.com)

```cpp
// 错误，即使元素是 int 也不能这样做
int* Data = new int[100];

delete Data;
```

必须使用：

```cpp
delete[] Data;
```

---

# 七、malloc 底层是如何分配内存的？

**面试频率 ★★★★★**

这一部分是区分普通 C++ 开发和深入理解内存管理的重要知识点。

## 7.1 malloc 每次都会向操作系统申请内存吗？

通常不会。

如果每次申请几十字节的对象都需要进入操作系统进行内存映射，成本会非常高。

因此现代内存分配器通常会提前获取较大的内存区域，然后自行切分管理。

```mermaid
flowchart TD
    A["malloc(32)"]
    A --> B{"本地缓存有空闲块？"}
    B -->|有| C["取出空闲块"]
    B -->|没有| D{"共享内存池有空闲块？"}
    D -->|有| E["批量补充本地缓存"]
    D -->|没有| F["向后端页分配器申请内存"]
    F --> G{"已有可复用页面？"}
    G -->|没有| H["向操作系统申请更多页面"]
    G -->|有| I["切分内存块"]
    H --> I
    I --> E
    E --> C
    C --> J["返回内存地址"]

    style C fill:#b9e7bc,color:#222
    style E fill:#ffda91,color:#222
    style H fill:#ffb8b8,color:#222
```

这是现代分级分配器的典型结构。

例如 Google 的 TCMalloc 使用线程或逻辑 CPU 缓存、中央空闲链表和后端页面管理等机制，尽可能减少锁竞争和昂贵的系统操作。[tcmalloc](https://google.github.io/tcmalloc/design.html?utm_source=chatgpt.com)

---

## 7.2 实例：申请 24 字节内存

```cpp
void* Ptr = malloc(24);
```

假设某个分配器具有以下内存规格。

| 内存池 | 每块大小 |
|---|---:|
| Pool 1 | 8 Byte |
| Pool 2 | 16 Byte |
| Pool 3 | 32 Byte |
| Pool 4 | 64 Byte |
| Pool 5 | 128 Byte |
| Pool 6 | 256 Byte |

由于没有 24 字节的规格，分配器可能选择 32 字节的内存池。

```mermaid
flowchart LR
    A["申请 24 Byte"]
    A --> B["匹配 32 Byte 内存池"]
    B --> C["实际使用 24 Byte"]
    B --> D["额外空间 8 Byte"]

    style C fill:#b9e7bc,color:#222
    style D fill:#ffb8b8,color:#222
```

这个过程叫作：

**Size Class（内存大小分级）**。

优点是可以快速找到合适的空闲内存块。

缺点是可能产生内部碎片。

这里的分级仅用于说明算法，实际分配器也可能直接提供 24 字节规格。

---

## 7.3 空闲链表（Free List）

这是内存池底层最经典的实现方式之一。

假设有一块 128 字节的内存，将其切分为四个 32 字节的内存块。

每个空闲内存块可以利用自身的空间保存下一个空闲块的地址。

```mermaid
flowchart LR
    A["FreeList Head"]
    A --> B["Block 1<br/>32 Byte"]
    B --> C["Block 2<br/>32 Byte"]
    C --> D["Block 3<br/>32 Byte"]
    D --> E["Block 4<br/>32 Byte"]
    E --> F["nullptr"]

    style B fill:#b9e7bc,color:#222
    style C fill:#b9e7bc,color:#222
    style D fill:#b9e7bc,color:#222
    style E fill:#b9e7bc,color:#222
```

### 分配内存

从链表头部取出一个节点。

```cpp
struct FreeNode
{
    FreeNode* Next;
};

FreeNode* Head = nullptr;

void* Allocate()
{
    if (Head == nullptr)
    {
        return nullptr;
    }

    // 取出第一个空闲内存块
    FreeNode* Node = Head;

    // 链表头指向下一个节点
    Head = Head->Next;

    return Node;
}
```

### 释放内存

将空闲内存块重新插入链表头部。

```cpp
#include <new>

void Deallocate(void* Memory)
{
    if (Memory == nullptr)
    {
        return;
    }

    // 假设原对象已经正确析构
    // 在原来的内存上构造一个空闲节点
    FreeNode* Node = ::new (Memory) FreeNode{Head};

    // 插入链表头部
    Head = Node;
}
```

分配和释放都是 O(1)。

上述代码用于演示核心算法，实际使用还需要保证内存块大小、对齐、所属内存池、线程安全以及重复释放检查等条件。

---

# 八、free 只传一个指针，怎么知道释放多大的内存？

**面试频率 ★★★★★**

```cpp
void* Ptr = malloc(100);

free(Ptr);
```

为什么 `free` 不需要传入 100？

因为分配器在分配内存时已经保存了管理信息。

常见方案有三种。

## 8.1 方案一：内存块头部信息（Header）

分配器在用户内存前面保存元数据。

假设用户申请 100 字节内存。

| Header 管理信息 | 用户可使用空间 | 对齐等额外空间 |
|---|---|---|
| 16 Byte | 100 Byte | 12 Byte |

其中 Header 可能保存：

```cpp
struct MemoryHeader
{
    size_t BlockSize;  // 内存块总大小
    bool IsFree;       // 是否空闲

    // 其他分配器管理信息
};
```

分配器内部可以通过用户指针向前定位管理信息。

```cpp
// 简化的分配器内部逻辑
MemoryHeader* Header =
    reinterpret_cast<MemoryHeader*>(Ptr) - 1;

// 获得当前内存块大小
size_t Size = Header->BlockSize;
```

这里只是某类自定义分配器的示意。

业务代码不能假设系统 `malloc` 一定采用这种布局，也不能自行读取返回地址之前的内存。

## 8.2 方案二：通过内存池地址判断

假设不同规格的内存池使用不同的虚拟地址范围。

| 地址范围（示意） | 内存块大小 |
|---|---:|
| 0x100000 ～ 0x1FFFFF | 16 Byte |
| 0x200000 ～ 0x2FFFFF | 32 Byte |
| 0x300000 ～ 0x3FFFFF | 64 Byte |
| 0x400000 ～ 0x4FFFFF | 128 Byte |

当释放：

```cpp
free(Ptr);
```

假设：

```cpp
Ptr = 0x200080;
```

分配器可以通过地址范围判断它属于 32 字节内存池。

然后将这块内存归还对应的空闲链表。

这种思路与 UE5 的部分分桶式内存分配器设计有关。

## 8.3 方案三：页映射表（Page Map）

分配器通过地址查找所属内存页，再获取该页关联的管理信息。

```mermaid
flowchart LR
    A["用户指针 Ptr"]
    A --> B["计算所属页号"]
    B --> C["查询 Page Map"]
    C --> D["获取所属 Span<br/>连续页区域"]
    D --> E["确定大小规格"]
    E --> F["归还对应内存池"]
```

TCMalloc 就使用了类似的管理结构。对于部分 C++ 释放操作，编译器还可能直接提供已知的对象大小。[tcmalloc](https://google.github.io/tcmalloc/design.html?utm_source=chatgpt.com)

### 面试回答

`free` 能够确定内存大小，是因为分配器在分配阶段维护了相关元数据。常见实现包括内存块头部、页映射表和按地址范围划分的内存池。

---

# 九、操作系统如何分配内存？

**面试频率 ★★★★☆**

理解这一层，才能真正理解为什么游戏释放了资源，内存占用仍然很高。

## 9.1 虚拟内存和物理内存

我们在 C++ 中使用的指针，在常见桌面和移动操作系统中通常保存的是虚拟地址。

```cpp
int* Ptr = new int(100);
```

假设：

```cpp
Ptr = 0x000001A020001000;
```

CPU 访问这个地址时，需要经过地址转换。

```mermaid
flowchart TD
    A["C++ 指针<br/>虚拟地址"]
    A --> B["CPU 内存访问"]
    B --> C{"TLB 地址转换缓存命中？"}
    C -->|命中| D["获得物理页地址"]
    C -->|未命中| E["查询页表"]
    E --> F{"页面当前可访问？"}
    F -->|是| D
    F -->|否| G["触发缺页异常"]
    G --> H["操作系统处理<br/>建立映射或报告错误"]
    H -->|处理成功后重试| B
    D --> I["访问目标数据"]

    style C fill:#ffda91,color:#222
    style G fill:#ffb8b8,color:#222
    style I fill:#b9e7bc,color:#222
```

相关概念如下。

| 名词 | 中文解释 | 作用 |
|---|---|---|
| Virtual Memory | 虚拟内存 | 为进程提供独立的地址空间 |
| Physical Memory | 物理内存 | 实际的 RAM |
| MMU | 内存管理单元 | 进行地址转换和访问权限检查 |
| Page | 内存页 | 虚拟内存管理的基本单位之一 |
| Page Table | 页表 | 保存虚拟页和物理页的映射关系 |
| TLB | 地址转换后备缓冲器 | 缓存最近使用的地址映射 |
| Page Fault | 缺页异常 | 页面缺失或访问权限异常时触发 |

## 9.2 什么是内存页？

操作系统通常以页为粒度管理内存。

常见的页面大小为：

```cpp
4 KB = 4096 Byte
```

部分平台采用 16 KB 等其他页面大小，也可能支持大页。

假设有一块 16 KB 的连续虚拟内存。

| 虚拟页 | 映射到的物理页 |
|---|---|
| Virtual Page 0 | Physical Page 100 |
| Virtual Page 1 | Physical Page 25 |
| Virtual Page 2 | Physical Page 78 |
| Virtual Page 3 | Physical Page 12 |

**虚拟地址连续，不代表物理地址连续。**

所以即使物理内存中没有一块足够大的连续区域，操作系统仍可能通过页表映射提供连续的虚拟地址空间。

---

## 9.3 Windows 的 Reserve 和 Commit

这是理解 UE5 内存分配器非常重要的知识。

Windows 提供了 `VirtualAlloc` 等底层接口。

### 第一步：Reserve（预留虚拟地址空间）

```cpp
void* Memory = VirtualAlloc(
    nullptr,
    1024ull * 1024 * 1024,  // 预留 1 GB 地址空间
    MEM_RESERVE,
    PAGE_NOACCESS
);
```

这时候主要是预留一段虚拟地址空间。

并没有立即占用 1 GB 的物理内存。

### 第二步：Commit（提交内存）

```cpp
void* Committed = VirtualAlloc(
    Memory,
    64ull * 1024 * 1024,   // 提交其中的 64 MB
    MEM_COMMIT,
    PAGE_READWRITE
);
```

操作系统为这些页面承担提交额度，并允许程序进行相应访问。

### 第三步：实际访问

```cpp
if (Committed)
{
    // 实际写入内存
    memset(Committed, 0, 64ull * 1024 * 1024);
}
```

普通私有页面通常在实际访问时才按需获得物理页。微软的 `VirtualAlloc` 文档明确区分了预留地址空间、提交额度以及实际物理页分配。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc?utm_source=chatgpt.com)

### 第四步：释放

```cpp
// 退回已提交的页面，保留虚拟地址范围
VirtualFree(
    Memory,
    64ull * 1024 * 1024,
    MEM_DECOMMIT
);

// 释放整个预留地址范围
VirtualFree(
    Memory,
    0,
    MEM_RELEASE
);
```

完整项目代码需要分别检查这些 API 的返回结果。

### 三个容易混淆的内存指标

| 指标 | 中文含义 | 示例 |
|---|---|---:|
| Reserved | 预留虚拟地址空间 | 1 GB |
| Committed | 已提交内存 | 64 MB |
| Resident / Working Set | 当前驻留物理内存 | 例如 32 MB |

三个数字可以完全不同。

这也是为什么看到某个内存池预留了几 GB 地址空间时，不能直接认定它消耗了同等大小的物理内存。

---

# 十、为什么 free 后内存占用没有下降？

**面试频率 ★★★★★**

假设进入一个 Boss 战斗关卡后，游戏申请了大量内存。

```cpp
for (int i = 0; i < 10000; ++i)
{
    // 创建大量战斗临时对象
}
```

战斗结束后，所有对象都执行了 `delete`。

任务管理器中的进程内存仍然可能没有明显下降。

为什么？

## 10.1 内存被归还给了分配器

```mermaid
flowchart TD
    A["游戏对象执行 delete"]
    A --> B["调用析构函数"]
    B --> C["内存归还分配器"]
    C --> D{"分配器如何处理？"}
    D --> E["保留在线程缓存"]
    D --> F["归还共享内存池"]
    D --> G["释放或退交空闲页面"]
    E --> H["供下一次分配复用"]
    F --> H
    G --> I["操作系统可进一步回收"]

    style E fill:#ffda91,color:#222
    style F fill:#ffda91,color:#222
    style I fill:#b9e7bc,color:#222
```

分配器可能保留空闲内存，以便下一次战斗直接复用。

## 10.2 内存页中仍然存在存活对象

假设一个内存页被划分为 8 个内存块。

| 块1 | 块2 | 块3 | 块4 | 块5 | 块6 | 块7 | 块8 |
|---|---|---|---|---|---|---|---|
| 空闲 | 空闲 | 空闲 | 使用中 | 空闲 | 空闲 | 空闲 | 空闲 |

虽然已经释放了 87.5% 的对象空间，但整个页面仍然包含存活对象。

在不能移动该对象的情况下，分配器通常无法退交整个页面。

## 10.3 如何区分内存缓存和内存泄漏？

假设重复进行同一场 Boss 战斗。

| 战斗次数 | 正常缓存，战斗结束后 | 疑似泄漏，战斗结束后 |
|---|---:|---:|
| 第一次 | 800 MB | 800 MB |
| 第二次 | 820 MB | 1000 MB |
| 第三次 | 825 MB | 1200 MB |
| 第四次 | 825 MB | 1400 MB |
| 第五次 | 825 MB | 1600 MB |

正常缓存通常在预热后逐渐稳定。

内存泄漏则可能表现为重复同样的操作后，仍有越来越多不需要的分配存活。

不过，仅凭曲线不能最终确定泄漏。还需要结合分配调用栈、存活对象数量、缓存策略和 GC 状态进行分析。

---

# 十一、内存对齐（Memory Alignment）

**面试频率 ★★★★★**

## 11.1 什么是内存对齐？

不同类型对存储地址有不同的对齐要求。

例如在常见的 64 位平台中：

| 类型 | 常见大小 | 常见对齐要求 |
|---|---:|---:|
| char | 1 Byte | 1 Byte |
| short | 2 Byte | 2 Byte |
| int | 4 Byte | 4 Byte |
| float | 4 Byte | 4 Byte |
| double | 8 Byte | 8 Byte |
| 指针 | 8 Byte | 8 Byte |

具体结果以目标平台和 `alignof` 为准。

假设 `int` 的对齐要求为 4 字节，那么它的正常存储地址需要满足：

```cpp
Address % 4 == 0
```

## 11.2 为什么需要内存对齐？

主要原因包括：

- 满足 CPU 和 ABI 的访问要求。
- 降低部分跨边界内存访问的开销。
- 支持 SIMD 向量化计算。
- 满足某些原子操作的要求。
- 让数组中的每个元素都满足类型对齐要求。

在不满足类型对齐要求的地址上创建普通 C++ 对象，可能产生未定义行为。[eel.is](https://eel.is/c%2B%2Bdraft/basic.align?utm_source=chatgpt.com)

## 11.3 经典面试题：下面的结构体占多少字节？

```cpp
struct FData
{
    char A;     // 1
    int B;      // 4
    char C;     // 1
};
```

很多人第一反应是：

```cpp
1 + 4 + 1 = 6 Byte
```

但在常见的 4 字节 `int` 对齐规则下：

```cpp
sizeof(FData) == 12
```

内存布局如下。

| 偏移量 | 内容 | 大小 |
|---|---|---:|
| 0 | A | 1 Byte |
| 1～3 | Padding 填充 | 3 Byte |
| 4～7 | B | 4 Byte |
| 8 | C | 1 Byte |
| 9～11 | 尾部填充 | 3 Byte |

总计 12 字节。

### 为什么最后还需要填充三个字节？

因为需要保证结构体数组中的下一个元素也满足对齐要求。

```cpp
FData Data[100];
```

如果每个结构体只占用 9 字节，下一个结构体起始地址就可能无法满足要求。

## 11.4 如何优化内存对齐？

调整成员的排列顺序。

```cpp
struct FData
{
    int B;      // 4
    char A;     // 1
    char C;     // 1
};
```

| 偏移量 | 内容 | 大小 |
|---|---|---:|
| 0～3 | B | 4 Byte |
| 4 | A | 1 Byte |
| 5 | C | 1 Byte |
| 6～7 | Padding | 2 Byte |

此时通常：

```cpp
sizeof(FData) == 8
```

从 12 字节下降到了 8 字节。

假设有 100 万个对象，连续数组中就可以节省约 4 MB 的内存，还能提高 CPU Cache 的利用率。

### UE5 战斗开发实例

```cpp
struct FMonsterState
{
    bool bDead;
    double Distance;
    bool bAttacking;
    int32 HP;
};
```

在常见 64 位对齐规则下，可能占用 24 字节。

优化后：

```cpp
struct FMonsterState
{
    double Distance;    // 8
    int32 HP;           // 4
    bool bDead;         // 1
    bool bAttacking;    // 1
                        // 2 字节填充
};
```

通常只需要 16 字节。

工程中可以直接通过以下方式验证。

```cpp
UE_LOG(
    LogTemp,
    Warning,
    TEXT("Size = %llu, Alignment = %llu"),
    static_cast<uint64>(sizeof(FMonsterState)),
    static_cast<uint64>(alignof(FMonsterState))
);
```

不要为了节省少量空间就随意使用 `#pragma pack(1)`，它可能导致不对齐访问，并影响性能和二进制兼容性。

---

# 十二、内存碎片（Memory Fragmentation）

**面试频率 ★★★★★**

内存碎片主要分为两种。

- Internal Fragmentation（内部碎片）。
- External Fragmentation（外部碎片）。

## 12.1 内部碎片

申请的内存小于分配器实际提供的内存块。

例如：

```cpp
void* Ptr = malloc(25);
```

分配器实际使用了 32 字节规格。

| 实际使用 | 浪费的空间 |
|---|---:|
| 25 Byte | 7 Byte |

内部碎片率为：

\[
\frac{32-25}{32}\times100\%=21.875\%
\]

如果申请 100 万次，就可能额外占用约 7 MB 的块内空间，还没有计算分配器本身的其他管理开销。

## 12.2 外部碎片

总空闲内存足够，但找不到满足要求的连续空闲区域。

假设当前某个分配区域如下。

| 空闲 | 已使用 | 空闲 | 已使用 | 空闲 |
|---:|---:|---:|---:|---:|
| 100 KB | 50 KB | 100 KB | 50 KB | 100 KB |

总空闲内存为：

```cpp
100 + 100 + 100 = 300 KB
```

现在需要申请连续的 250 KB 空间。

虽然总空闲空间有 300 KB，但最大的连续空闲块只有 100 KB。

当前分配区域无法满足这次申请，只能尝试其他区域或者向系统获取更多内存。

## 12.3 如何减少内存碎片？

| 优化方案 | 原理 |
|---|---|
| 固定大小内存池 | 统一内存块规格 |
| Size Class | 根据大小分组管理 |
| 空闲块合并 | 合并相邻的空闲区域 |
| 对象池 | 减少重复分配和释放 |
| 线性分配器 | 同生命周期对象批量释放 |
| 预分配 | 减少运行时反复扩容 |
| 按生命周期分组 | 避免长期对象阻碍短期内存回收 |

### 动作游戏中的典型情况

长时间存活的对象：

- 玩家角色。
- Boss 配置。
- 常驻技能数据。
- 全局管理器。

短时间存活的对象：

- 伤害计算数据。
- 临时碰撞检测结果。
- 投射物。
- 飘字。
- 命中特效。

如果这两类对象频繁交叉分配，部分内存页面可能因为少量长期存活对象而无法整体释放。

因此商业项目经常根据对象大小和生命周期设计不同的分配策略。

---

# 十三、Placement New（定位 new）

**面试频率 ★★★★★**

这是理解自定义内存池和 UE 底层容器的重要基础。

## 13.1 普通 new

```cpp
FSkill* Skill = new FSkill(100);
```

完成两件事情。

1. 获取内存。
2. 构造对象。

## 13.2 Placement New

```cpp
#include <new>
#include <cstddef>

// 提前准备原始内存
// 保证大小和对齐都满足 FSkill 的要求
alignas(FSkill) std::byte Buffer[sizeof(FSkill)];

// 在指定地址上构造对象
FSkill* Skill = ::new (Buffer) FSkill(100);

// 使用对象
Skill->Damage = 200;

// 手动调用析构函数
Skill->~FSkill();
```

这里的 `Buffer` 是已有内存。

标准 Placement New 使用该地址作为构造位置，不额外申请一块对象内存。[eel.is](https://eel.is/c%2B%2Bdraft/new.delete.placement?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["提前准备原始内存"]
    A --> B["Placement New"]
    B --> C["在原始内存上构造 FSkill"]
    C --> D["使用对象"]
    D --> E["显式调用析构函数"]
    E --> F["原始内存仍然存在"]
    F --> B

    style A fill:#ffda91,color:#222
    style C fill:#a6d6ff,color:#222
    style F fill:#b9e7bc,color:#222
```

这就是一块内存可以反复创建多个不同生命周期对象的基础。

## 13.3 为什么不能直接 delete？

```cpp
alignas(FSkill) std::byte Buffer[sizeof(FSkill)];

FSkill* Skill = ::new (Buffer) FSkill(100);

// 错误
delete Skill;
```

因为这块空间来自局部数组，并非普通 `new` 所申请。

正确做法是：

```cpp
// 结束对象生命周期
Skill->~FSkill();

// Buffer 自身由其原有的存储方式管理
```

### 普通 new 和 Placement New 区别

| 对比项 | 普通 new | 标准 Placement New |
|---|---|---|
| 申请对象内存 | 是 | 否 |
| 调用构造函数 | 是 | 是 |
| 内存地址 | 分配器选择 | 调用者提供 |
| 对象析构 | delete | 通常显式析构 |
| 原始内存释放 | 匹配的释放函数 | 原始内存拥有者负责 |
| 典型应用 | 普通对象创建 | 内存池、容器、自定义分配器 |

---

# 十四、内存池（Memory Pool）

**面试频率 ★★★★★**

## 14.1 为什么游戏开发需要内存池？

假设一个动作游戏中，每秒需要处理：

- 5000 次伤害事件。
- 3000 次碰撞检测。
- 1000 个投射物数据。
- 2000 个临时战斗事件。

如果每个事件都独立执行一次 `new` 和 `delete`，很容易产生大量分配器调用、缓存失效和内存管理开销。

内存池的核心思想是：

**提前申请大块内存，切分成多个可重复利用的小块，从而降低频繁动态分配的成本。**

## 14.2 固定大小内存池

假设提前分配 1 MB 内存，每个内存块为 64 字节。

可以获得：

\[
\frac{1024\times1024}{64}=16384
\]

个内存块，暂时忽略管理开销。

后面创建对象时，直接从空闲链表中获取一个内存块即可。

## 14.3 C++ 手写一个简单的固定大小内存池

下面是一个单线程教学版本，使用 C++17。

```cpp
#include <cstddef>
#include <new>
#include <utility>
#include <cassert>

template<typename T, std::size_t Capacity>
class TObjectMemoryPool
{
private:

    static_assert(Capacity > 0);

    // 同一块内存在不同时间用于保存对象或空闲节点
    union Slot
    {
        T Object;
        Slot* Next;

        Slot() : Next(nullptr) {}
        ~Slot() {}
    };

    // 提前准备固定数量的内存块
    Slot Slots[Capacity];

    // 空闲链表头
    Slot* FreeHead = nullptr;

    // 当前存活的对象数量
    std::size_t ActiveCount = 0;

public:

    TObjectMemoryPool()
    {
        // 将所有空闲内存块连接起来
        for (std::size_t i = 0; i < Capacity; ++i)
        {
            Slots[i].Next = FreeHead;
            FreeHead = &Slots[i];
        }
    }

    ~TObjectMemoryPool()
    {
        // 要求外部在销毁内存池前归还所有对象
        assert(ActiveCount == 0);
    }

    // 禁止拷贝，避免内部指针指向另一个池
    TObjectMemoryPool(const TObjectMemoryPool&) = delete;

    TObjectMemoryPool& operator=(
        const TObjectMemoryPool&) = delete;

    template<typename... Args>
    T* Create(Args&&... InArgs)
    {
        // 内存池已经用完
        if (FreeHead == nullptr)
        {
            return nullptr;
        }

        // 获取一个空闲内存块
        Slot* Current = FreeHead;

        // 更新空闲链表
        FreeHead = Current->Next;

        try
        {
            // 在指定内存块上构造对象
            T* Result = ::new (
                static_cast<void*>(&Current->Object)
            ) T(std::forward<Args>(InArgs)...);

            ++ActiveCount;

            return Result;
        }
        catch (...)
        {
            // 构造失败，归还内存块
            Current->Next = FreeHead;
            FreeHead = Current;

            throw;
        }
    }

    void Destroy(T* Object)
    {
        if (Object == nullptr)
        {
            return;
        }

        // 获取对象对应的内存槽
        Slot* Current = reinterpret_cast<Slot*>(Object);

        // 调用析构函数
        Object->~T();

        // 重新放回空闲链表
        Current->Next = FreeHead;
        FreeHead = Current;

        --ActiveCount;
    }
};
```

### 使用方式

```cpp
struct FDamageEvent
{
    int Damage;
    int TargetID;

    FDamageEvent(int InDamage, int InTargetID)
        : Damage(InDamage)
        , TargetID(InTargetID)
    {
    }
};

// 提前准备 1000 个对象的空间
TObjectMemoryPool<FDamageEvent, 1000> Pool;

// 从内存池获取空间并构造对象
FDamageEvent* Event = Pool.Create(100, 2001);

if (Event)
{
    // 使用对象
    Event->Damage += 50;

    // 析构对象，并归还内存块
    Pool.Destroy(Event);
}
```

这个例子中使用了你之前学习过的两个知识点。

```cpp
Args&&... InArgs
```

万能引用（转发引用），可以接收不同类型以及不同值类别的构造参数。

```cpp
std::forward<Args>(InArgs)...
```

完美转发，保留参数原本的左值、右值属性。

这个内存池仍然是教学实现，生产环境还需要考虑：

- 多线程同步。
- 重复归还检测。
- 非法指针检测。
- 内存池耗尽后的扩容策略。
- 池销毁时仍存活的对象。
- 池自身的存储位置，避免大型池导致栈溢出。

此外，该示例使用标准 C++ 异常机制。迁移到默认关闭 C++ 异常的 UE 模块时，需要按引擎的错误处理方式调整。

---

# 十五、内存池和对象池的区别

**面试频率 ★★★★★**

这是游戏开发面试中非常常见的问题。

## 15.1 内存池

内存池复用的是原始内存空间。

```cpp
// 获取内存
void* Memory = Pool.Allocate();

// 构造对象
FSkill* Skill = ::new (Memory) FSkill(100);

// 使用对象

// 析构对象
Skill->~FSkill();

// 归还内存
Pool.Free(Memory);
```

每次使用仍然需要执行相应的构造和析构。

## 15.2 对象池

对象池通常复用已经构造完成的对象。

例如 UE5 中的投射物。

```cpp
// 获取一个已经存在的投射物
AProjectile* Projectile = ProjectilePool.Acquire();

// 重置状态并激活
Projectile->ActivateProjectile();

// 飞行、碰撞、造成伤害

// 停止并重置状态
Projectile->DeactivateProjectile();

// 归还对象池
ProjectilePool.Release(Projectile);
```

上述函数是项目自定义接口。

对象归还时通常不会执行真正的 `Destroy()`，而是停止相关功能，等待下一次激活。

## 15.3 生命周期对比

```mermaid
flowchart TD
    subgraph A["内存池"]
        A1["获取原始内存"] --> A2["构造对象"]
        A2 --> A3["使用对象"]
        A3 --> A4["析构对象"]
        A4 --> A5["归还内存"]
        A5 --> A1
    end

    subgraph B["对象池"]
        B1["预先创建对象"] --> B2["获取已有对象"]
        B2 --> B3["激活并使用"]
        B3 --> B4["重置对象状态"]
        B4 --> B5["归还对象"]
        B5 --> B2
    end

    style A2 fill:#ffda91,color:#222
    style A4 fill:#ffda91,color:#222
    style B4 fill:#b9e7bc,color:#222
```

| 对比项 | 内存池 | 对象池 |
|---|---|---|
| 复用内容 | 原始内存 | 已构造对象 |
| 每次构造 | 通常需要 | 通常不需要 |
| 每次析构 | 通常需要 | 通常不需要 |
| 状态重置 | 通过重新构造完成 | 需要主动重置 |
| 主要优化 | 内存分配成本 | 创建、销毁及初始化成本 |
| 适合场景 | 临时数据、固定大小结构体 | 子弹、特效、怪物、飘字 |
| 主要风险 | 内存管理错误 | 上一次使用的状态残留 |

### UE5 对象池需要重置哪些内容？

以投射物为例。

- 位置和旋转。
- 速度和加速度。
- 碰撞检测状态。
- Tick 状态。
- 定时器。
- 委托绑定。
- 已命中目标集合。
- Owner 和 Instigator。
- 伤害参数。
- 粒子特效。
- 音效。
- 网络复制相关状态。

只隐藏 Actor 而没有关闭碰撞、Tick 或清理历史命中记录，很容易产生逻辑错误。

---

# 十六、游戏开发常用的内存分配算法

这一部分是中高级客户端面试的重点。

| 分配算法 | 中文名称 | 特点 | 典型场景 |
|---|---|---|---|
| Linear Allocator | 线性分配器 | 指针递增，批量释放 | 每帧临时数据 |
| Stack Allocator | 栈式分配器 | 后进先出 | 嵌套临时计算 |
| Pool Allocator | 固定大小内存池 | 固定规格，快速复用 | 事件、粒子数据 |
| Free List Allocator | 空闲链表分配器 | 管理可复用空闲块 | 通用动态分配 |
| Buddy Allocator | 伙伴分配器 | 按 2 的幂拆分与合并 | 页面、大块内存 |
| Binned Allocator | 分桶分配器 | 根据大小规格分类管理 | UE 引擎内存管理 |
| Thread Cache | 线程缓存 | 降低多线程锁竞争 | 多线程任务系统 |

其中游戏开发最值得重点掌握的是线性分配器、固定大小内存池、分桶分配器和线程缓存。

## 16.1 线性分配器（Linear Allocator）

核心思想是预先申请一大块连续内存，用一个偏移量记录下一次可用的位置。

每次分配只移动偏移量。

| 已使用区域 | 已使用区域 | 已使用区域 | 剩余空间 |
|---|---|---|---|
| 对象 A | 对象 B | 对象 C | 空闲 |

分配新对象 D 后：

| 已使用区域 | 已使用区域 | 已使用区域 | 已使用区域 | 剩余空间 |
|---|---|---|---|---|
| 对象 A | 对象 B | 对象 C | 对象 D | 空闲 |

### C++ 简化实现

```cpp
#include <cstddef>
#include <memory>

class FLinearAllocator
{
private:

    std::byte* Buffer = nullptr;

    std::size_t Capacity = 0;
    std::size_t Offset = 0;

public:

    FLinearAllocator(
        std::byte* InBuffer,
        std::size_t InCapacity)
        : Buffer(InBuffer)
        , Capacity(InCapacity)
    {
    }

    void* Allocate(
        std::size_t Size,
        std::size_t Alignment)
    {
        // 当前可用的起始地址
        void* Current = Buffer + Offset;

        // 剩余可用空间
        std::size_t Space = Capacity - Offset;

        // 按照指定要求进行内存对齐
        if (!std::align(
            Alignment,
            Size,
            Current,
            Space))
        {
            return nullptr;
        }

        // 更新偏移量
        Offset = Capacity - Space + Size;

        return Current;
    }

    void Reset()
    {
        // 一次性回收所有空间
        Offset = 0;
    }
};
```

假设传入有效的缓冲区和合法的对齐值，例如 `alignof(T)`。

分配复杂度：

\[
O(1)
\]

整体重置复杂度：

\[
O(1)
\]

注意，`Reset()` 只重置内存分配位置，不会自动调用其中对象的析构函数。

### 动作游戏中的应用

假设每帧需要计算：

- 技能候选目标。
- 临时伤害结果。
- AI 感知结果。
- 碰撞检测中间数据。
- 动画求值中间数据。

如果这些数据都不会跨帧存活，可以采用每帧统一回收的机制。

```mermaid
flowchart LR
    A["帧开始"]
    A --> B["分配临时数据"]
    B --> C["战斗与动画计算"]
    C --> D["确认所有任务完成"]
    D --> E["统一 Reset"]
    E --> A

    style E fill:#b9e7bc,color:#222
```

需要特别注意，异步任务还在读取数据时不能提前重置。

---

## 16.2 伙伴分配器（Buddy Allocator）

伙伴分配器通常按照 2 的幂次方拆分空间。

假设初始有 1024 KB 内存，现在申请 100 KB。

```mermaid
flowchart TD
    A["1024 KB"]
    A --> B["512 KB"]
    A --> C["512 KB 空闲"]
    B --> D["256 KB"]
    B --> E["256 KB 空闲"]
    D --> F["128 KB 已分配"]
    D --> G["128 KB 空闲"]

    style F fill:#ffda91,color:#222
    style G fill:#b9e7bc,color:#222
    style E fill:#b9e7bc,color:#222
    style C fill:#b9e7bc,color:#222
```

100 KB 最终使用一个 128 KB 内存块。

释放时，如果对应的伙伴块也空闲，就可以合并。

```mermaid
flowchart LR
    A["128 KB"] --> C["256 KB"]
    B["128 KB"] --> C
    C --> E["512 KB"]
    D["256 KB"] --> E
    E --> G["1024 KB"]
    F["512 KB"] --> G
```

优点：

- 拆分和合并规则简单。
- 容易定位对应的伙伴块。
- 可以缓解部分外部碎片问题。

缺点：

- 容易存在内部碎片。
- 对大量尺寸相近的小对象，空间利用率未必理想。

---

## 16.3 多线程内存分配与 TLS

假设游戏同时有多个线程申请内存。

```mermaid
flowchart TD
    A["Game Thread"] --> E["全局分配器锁"]
    B["Render Thread"] --> E
    C["Worker Thread 1"] --> E
    D["Worker Thread 2"] --> E

    E --> F["共享内存池"]

    style E fill:#ffb8b8,color:#222
```

如果每次分配都需要争抢同一把锁，就会形成性能瓶颈。

解决方案之一是使用 TLS（Thread Local Storage，线程局部存储）缓存。

```mermaid
flowchart TD
    A["Game Thread"] --> E["本地缓存 A"]
    B["Render Thread"] --> F["本地缓存 B"]
    C["Worker Thread 1"] --> G["本地缓存 C"]
    D["Worker Thread 2"] --> H["本地缓存 D"]

    E -->|不足时补充| I["共享内存池"]
    F -->|不足时补充| I
    G -->|不足时补充| I
    H -->|不足时补充| I

    I --> J["操作系统"]

    style E fill:#b9e7bc,color:#222
    style F fill:#b9e7bc,color:#222
    style G fill:#b9e7bc,color:#222
    style H fill:#b9e7bc,color:#222
```

线程优先从自己的缓存中取出小块内存。

本地内存不足时，才从共享内存池中批量获取。

优点是减少锁竞争，提高多线程吞吐量。

缺点是每个线程都可能保留部分空闲内存，导致整体内存占用增加。跨线程释放还需要额外的管理机制。

---

# 十七、UE5 的内存分配机制

**UE5 客户端面试重点 ★★★★★**

UE5 实现了自己的跨平台内存管理体系。

## 17.1 UE5 内存分配整体架构

```mermaid
flowchart TD
    A["UE5 游戏代码"]
    A --> B["普通 C++ new / delete"]
    A --> C["TArray / TMap / TSet"]
    A --> D["FMemory::Malloc"]
    A --> E["UObject 创建体系"]

    B -->|常见 UE 模块路径| F["FMemory"]
    C -->|默认动态分配路径| F
    D --> F
    E --> G["UObject 专用分配与管理"]
    G --> F

    F --> H["GMalloc / FMalloc"]

    H --> I["FMallocBinned2"]
    H --> J["FMallocBinned3"]
    H --> K["其他平台或配置分配器"]

    I --> L["平台内存管理"]
    J --> L
    K --> L

    L --> M["操作系统虚拟内存"]

    style F fill:#a6d6ff,color:#222
    style H fill:#ffda91,color:#222
    style J fill:#b9e7bc,color:#222
```

以上是概念调用关系。实际路径会受到引擎版本、平台、模块、分配器配置以及性能分析包装层的影响。

## 17.2 FMemory

`FMemory` 是 UE 提供的底层内存操作接口。

常见头文件：

```cpp
#include "HAL/UnrealMemory.h"
```

常用方法如下。

| 方法 | 作用 |
|---|---|
| `FMemory::Malloc` | 分配原始内存 |
| `FMemory::Free` | 释放内存 |
| `FMemory::Realloc` | 重新分配内存 |
| `FMemory::Memcpy` | 复制不重叠的内存 |
| `FMemory::Memmove` | 支持重叠区域的内存移动 |
| `FMemory::Memzero` | 将内存字节清零 |
| `FMemory::Memset` | 将内存填充为指定字节 |
| `FMemory::Memcmp` | 按字节比较内存 |

官方 API 还提供了线程缓存操作和内存修剪等相关接口。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/FMemory?utm_source=chatgpt.com)

### 使用示例

```cpp
// 申请 1024 字节内存
// 要求 16 字节对齐
void* Memory = FMemory::Malloc(1024, 16);

// 将内存清零
FMemory::Memzero(Memory, 1024);

// 扩大到 2048 字节
Memory = FMemory::Realloc(Memory, 2048, 16);

// 释放内存
FMemory::Free(Memory);

Memory = nullptr;
```

`Realloc` 可能会改变内存地址，因此之前保存的指针可能失效。

同时要注意：

```cpp
// 错误用法
FString Name = TEXT("Player");

FMemory::Memzero(&Name, sizeof(FString));
```

`FString` 内部具有自己的资源管理逻辑。

直接覆盖其内存可能丢失内部资源地址或破坏对象状态。

正确做法：

```cpp
Name.Reset();
```

`TArray`、`TMap`、智能指针等复杂对象同样不能随意使用 `Memzero` 或 `Memcpy` 代替正常的构造、赋值和析构操作。

---

## 17.3 GMalloc 和 FMalloc

`FMalloc` 可以理解为 UE 内存分配器的抽象接口。

简化结构如下。

```cpp
class FMalloc
{
public:

    virtual void* Malloc(
        SIZE_T Size,
        uint32 Alignment) = 0;

    virtual void Free(
        void* Ptr) = 0;

    virtual void* Realloc(
        void* Ptr,
        SIZE_T NewSize,
        uint32 Alignment) = 0;

    virtual ~FMalloc() = default;
};
```

`GMalloc` 是指向当前全局内存分配体系的指针。

```cpp
extern FMalloc* GMalloc;
```

可以用以下伪代码理解 `FMemory` 和它的关系。

```cpp
void* FMemory::Malloc(
    SIZE_T Size,
    uint32 Alignment)
{
    return GMalloc->Malloc(Size, Alignment);
}
```

实际引擎还包括初始化、统计、追踪、代理和平台特化逻辑。

这种设计的好处是游戏业务层使用统一的接口，底层可以根据平台和运行配置选择不同的分配器。

---

## 17.4 FMallocBinned2 和 FMallocBinned3

Binned 的意思是按照不同内存大小进行分桶管理。

假设有以下规格。

| Bin | 管理的内存大小 |
|---|---:|
| Bin 0 | 16 Byte |
| Bin 1 | 32 Byte |
| Bin 2 | 48 Byte |
| Bin 3 | 64 Byte |
| Bin 4 | 80 Byte |
| Bin 5 | 96 Byte |

这是示意规格，具体分桶表需要查看对应版本源码。

当申请：

```cpp
FMemory::Malloc(45);
```

分配器可能选择 48 字节内存池。

```mermaid
flowchart TD
    A["申请 45 字节"]
    A --> B["查询大小映射表"]
    B --> C["匹配 48 字节 Bin"]
    C --> D{"存在空闲内存块？"}
    D -->|存在| E["直接返回内存块"]
    D -->|不存在| F["获取新的内存 Block"]
    F --> G["初始化多个同规格 Bin"]
    G --> E

    style C fill:#ffda91,color:#222
    style E fill:#b9e7bc,color:#222
```

### FMallocBinned3 的核心原理

根据 Epic 官方文档，`FMallocBinned3` 将内存分配主要划分为小内存池分配和大内存分配。

对于小块内存，它为不同大小规格的内存池预留连续虚拟地址范围，并以 Block 为单位进行提交和退交。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/FMallocBinned3?utm_source=chatgpt.com)

```mermaid
flowchart TD
    A["虚拟地址空间"]

    A --> B["16B 内存池"]
    A --> C["32B 内存池"]
    A --> D["64B 内存池"]

    B --> E["Block 0"]
    B --> F["Block 1"]
    B --> G["未提交的预留空间"]

    E --> H["多个 16B Bin"]
    F --> I["多个 16B Bin"]

    style G fill:#ddd,color:#222
    style H fill:#b9e7bc,color:#222
    style I fill:#b9e7bc,color:#222
```

例如一个 4 KB 的 Block，按照 16 字节规格进行切分。

\[
4096 / 16 = 256
\]

可以容纳 256 个 16 字节规格的槽位。

这里有几个优势：

- 快速确定目标内存池。
- 可以利用地址范围辅助识别内存规格。
- 按需提交实际使用的内存。
- 减少频繁向操作系统申请小块内存。
- 便于批量管理空闲空间。

### 为什么 UE 要自己实现分配器？

游戏引擎具有非常明显的内存访问特点。

- 高频小对象分配。
- 大量多线程任务。
- 大型资源连续内存申请。
- 每帧大量临时数据。
- 严格的帧时间限制。
- 多平台内存预算限制。
- 需要记录调用栈和内存分类统计。

自定义分配体系可以针对这些需求进行优化，同时提供统一的跨平台分析能力。

---

# 十八、UE5 的 TArray 是如何分配内存的？

**面试频率 ★★★★★**

## 18.1 TArray 内部数据结构

可以将默认动态分配的 `TArray` 简化理解为：

```cpp
template<typename T>
class TArray
{
private:

    // 元素存储空间，由分配器管理
    T* Data;

    // 当前实际元素数量
    int32 ArrayNum;

    // 当前分配容量
    int32 ArrayMax;
};
```

真实源码中，元素内存由分配器实例管理，具体成员布局和类型取决于 Allocator 配置。

```cpp
TArray<int32> Numbers;

Numbers.Reserve(8);

Numbers.Add(10);
Numbers.Add(20);
Numbers.Add(30);
```

此时逻辑结构如下。

| 下标 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| 数据 | 10 | 20 | 30 | 空闲 | 空闲 | 空闲 | 空闲 | 空闲 |

假设分配器本次提供的容量正好是 8。

```cpp
Numbers.Num();       // 3，当前元素数量
Numbers.Max();       // 8，当前容量
Numbers.GetSlack();  // 5，剩余容量
```

## 18.2 TArray 扩容底层原理

```cpp
TArray<int32> Numbers;

for (int32 i = 0; i < 1000; ++i)
{
    Numbers.Add(i);
}
```

当：

```cpp
ArrayNum == ArrayMax
```

继续添加元素就需要增加存储容量。

一种典型扩容过程如下。

```mermaid
flowchart TD
    A["TArray::Add"]
    A --> B{"容量是否足够？"}
    B -->|足够| C["构造新元素"]
    B -->|不足| D["计算新容量"]
    D --> E["调整底层内存分配"]
    E --> F{"是否需要更换地址？"}
    F -->|需要| G["迁移已有元素"]
    G --> H["释放旧内存"]
    H --> C
    F -->|不需要| C
    C --> I["更新 Num"]

    style D fill:#ffda91,color:#222
    style G fill:#ffb8b8,color:#222
    style C fill:#b9e7bc,color:#222
```

具体扩容倍率由引擎版本和分配器策略决定，不能简单认为永远是两倍。

### 为什么扩容会导致指针失效？

```cpp
TArray<int32> Numbers;

Numbers.Add(100);

// 保存第一个元素的地址
int32* Ptr = &Numbers[0];

for (int32 i = 0; i < 10000; ++i)
{
    Numbers.Add(i);
}

// 危险！原来的地址可能已经失效
int32 Value = *Ptr;
```

扩容前：

```cpp
Data = 0x1000;
Ptr  = 0x1000;
```

扩容后可能变成：

```cpp
Data = 0x5000;
Ptr  = 0x1000;  // 仍然保存旧地址
```

此时再次访问 `Ptr` 就可能出现 Use After Free（释放后使用）。

标准 C++ 的 `std::vector` 发生重新分配时，也会使指向原元素的指针、引用和迭代器失效。[eel.is](https://eel.is/c%2B%2Bdraft/vector.capacity?utm_source=chatgpt.com)

## 18.3 Reserve、Reset、Empty、Shrink 的区别

这是 UE5 容器面试的高频题。

| 方法 | 是否移除元素 | 对容量的影响 |
|---|---|---|
| `Reserve(100)` | 否 | 确保容量至少为 100 |
| `Reset()` | 是 | 通常保留当前容量 |
| `Empty()` | 是 | 默认请求释放元素缓冲区 |
| `Empty(100)` | 是 | 清空后预留指定空间 |
| `Shrink()` | 否 | 请求缩减多余容量 |
| `SetNum(100)` | 调整数量 | 必要时重新分配 |

对于使用内联分配器的容器，释放动态缓冲区后仍可能保留对象内置的存储空间。`Reset` 和 `Reserve` 的行为可参考 Epic 官方 API。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TArray/Reset?lang=en-US\&utm_source=chatgpt.com)

## 18.4 战斗系统中的实际优化

### 优化前

```cpp
void UCombatComponent::CheckAttack()
{
    // 每次调用都创建新的临时数组
    TArray<FHitResult> HitResults;

    GetWorld()->SweepMultiByChannel(
        HitResults,
        Start,
        End,
        FQuat::Identity,
        ECC_Pawn,
        FCollisionShape::MakeSphere(50.f)
    );

    // 处理命中结果
}
```

当函数高频执行且经常产生检测结果时，局部数组可能反复申请和释放内存。

### 优化后

```cpp
// 在组件中定义成员变量
TArray<FHitResult> CachedHitResults;
```

```cpp
void UCombatComponent::BeginPlay()
{
    Super::BeginPlay();

    // 根据常见命中数量提前预留空间
    CachedHitResults.Reserve(32);
}
```

```cpp
void UCombatComponent::CheckAttack()
{
    // 清空旧元素，保留内存容量
    CachedHitResults.Reset();

    GetWorld()->SweepMultiByChannel(
        CachedHitResults,
        Start,
        End,
        FQuat::Identity,
        ECC_Pawn,
        FCollisionShape::MakeSphere(50.f)
    );

    // 处理本次命中结果
}
```

这样可以减少容器缓冲区的重复分配。

前提是该缓冲区不会被其他并发任务或嵌套调用同时使用，而且本次结果不需要在下一次检测后继续保留。

---

## 18.5 TInlineAllocator 内联分配器

UE5 中还有一个非常常用的优化方式。

```cpp
TArray<int32, TInlineAllocator<16>> Targets;
```

表示容器对象内部拥有可容纳 16 个 `int32` 的内联空间。

当元素数量没有超过内联容量时，可以避免额外的堆内存分配。

```cpp
void FindTargets()
{
    TArray<int32, TInlineAllocator<16>> Targets;

    Targets.Add(1001);
    Targets.Add(1002);
    Targets.Add(1003);
}
```

当元素超过内联容量时，便可能转向动态分配。

注意，内联空间属于容器对象自身。

- 容器对象在栈上，内联空间通常也在栈上。
- 容器作为堆对象成员，内联空间也随所属对象存储。

适合应用于：

- 技能目标列表。
- 临时排序数据。
- 少量候选怪物。
- AI 查询结果。
- 小规模临时计算。

缺点是无论是否实际使用，都增加了容器对象自身的大小，而且不同 Allocator 的 `TArray` 属于不同类型，需要注意函数接口兼容性。

---

# 十九、UObject 和普通 C++ 对象的内存分配区别

**UE5 面试频率 ★★★★★**

## 19.1 普通 C++ 对象

```cpp
FSkill* Skill = new FSkill(100);

delete Skill;
```

普通 C++ 对象由对应的 C++ 生命周期管理方式负责。

例如：

```cpp
TUniquePtr<FSkill> Skill = MakeUnique<FSkill>(100);
```

当智能指针释放所拥有的对象时，会执行对象析构和对应的内存释放。

## 19.2 UObject 对象

```cpp
USkillObject* Skill =
    NewObject<USkillObject>(this);
```

UE 的 `UObject` 需要经过引擎提供的对象创建体系。

典型过程可以概括为：

```mermaid
flowchart TD
    A["NewObject"]
    A --> B["StaticConstructObject_Internal"]
    B --> C["StaticAllocateObject"]
    C --> D["分配 UObject 内存"]
    D --> E["建立对象标识与注册信息"]
    E --> F["执行类构造与属性初始化"]
    F --> G["PostInitProperties 等初始化"]
    G --> H["交给 UObject 生命周期体系管理"]

    style D fill:#ffda91,color:#222
    style H fill:#b9e7bc,color:#222
```

这里是常见源码路径的概括，具体初始化和注册细节受对象类型、模板、加载方式及引擎版本影响。

UE 官方要求运行时普通 UObject 使用 `NewObject` 创建，构造函数中创建默认子对象使用 `CreateDefaultSubobject`。Actor 的运行时生成则通常使用 `SpawnActor`。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/objects-in-unreal-engine?utm_source=chatgpt.com)

```cpp
// UObject
USkillObject* Skill =
    NewObject<USkillObject>(this);

// Actor
AMonster* Monster =
    GetWorld()->SpawnActor<AMonster>(
        MonsterClass,
        Location,
        Rotation
    );

// 构造函数中的默认组件
WeaponMesh =
    CreateDefaultSubobject<USkeletalMeshComponent>(
        TEXT("WeaponMesh")
    );
```

## 19.3 为什么 UObject 不能直接 delete？

因为 UE 需要处理：

- 全局对象注册信息。
- 对象索引和名称。
- 反射系统。
- GC 可达性分析。
- 弱引用有效性。
- 对象销毁回调。
- 可能存在的异步资源清理。
- 引擎内部生命周期状态。

普通 `delete` 无法完整处理这些机制。

## 19.4 UObject 如何防止被 GC 回收？

```cpp
UPROPERTY()
TObjectPtr<USkillObject> CurrentSkill;
```

```cpp
CurrentSkill = NewObject<USkillObject>(this);
```

当持有该属性的 UObject 仍然可达，并且该属性保持有效强引用时，GC 能够沿着反射引用链找到这个技能对象。

仅仅写成：

```cpp
USkillObject* CurrentSkill;
```

或者仅依赖创建时指定的 `Outer`，通常不足以保证对象存活。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-object-handling-in-unreal-engine?utm_source=chatgpt.com)

## 19.5 两者区别总结

| 对比项 | 普通 C++ 对象 | UObject |
|---|---|---|
| 创建 | new、MakeUnique 等 | NewObject 等 |
| 销毁 | delete、RAII | UE 对象生命周期和 GC |
| 反射 | 默认不支持 | 支持 |
| GC 管理 | 不自动参与 | 参与 |
| 构造成本 | 通常较低 | 通常较高 |
| 内存管理 | C++ 所有权体系 | UE 对象管理体系 |
| 典型用途 | 算法、临时数据、战斗结构体 | 技能对象、资源、蓝图对象 |

### 商业项目中的选择

例如设计一个伤害计算系统。

每秒可能发生数千次伤害事件。

这种高频、短生命周期、纯数据的对象通常更适合设计为：

```cpp
struct FDamageContext
{
    float BaseDamage;
    float CritRate;
    float Defense;

    int32 AttackerID;
    int32 TargetID;

    bool bCritical;
};
```

只有确实需要独立反射对象身份、蓝图能力、GC 管理或者其他 UObject 功能时，再采用 UObject 类型。

---

# 二十、C++ 常见内存错误

**面试频率 ★★★★★**

## 20.1 内存泄漏（Memory Leak）

```cpp
void Attack()
{
    int* Damage = new int(100);

    // 忘记 delete
}
```

函数结束后，指针变量消失，但动态内存没有被释放。

解决方案：

```cpp
void Attack()
{
    auto Damage = std::make_unique<int>(100);
}
```

## 20.2 悬空指针（Dangling Pointer）

```cpp
int* A = new int(100);

int* B = A;

delete A;

A = nullptr;

// B 仍然指向已释放的内存
int Value = *B;
```

`A = nullptr` 只修改了 A 自己保存的地址，无法同步修改其他别名指针。

## 20.3 重复释放（Double Free）

```cpp
int* Ptr = new int(100);

delete Ptr;

delete Ptr;  // 错误
```

可能破坏分配器内部管理结构，导致当前调用或者后续其他分配操作崩溃。

## 20.4 释放后使用（Use After Free）

```cpp
FSkill* Skill = new FSkill(100);

delete Skill;

// 错误，访问已释放的对象
Skill->Damage = 200;
```

在游戏中非常容易出现在：

- 异步加载回调。
- 延迟执行任务。
- 定时器。
- 委托。
- 网络回调。
- 容器扩容。

## 20.5 内存越界（Buffer Overflow）

```cpp
int* Data = new int[10];

Data[10] = 100;  // 错误，下标越界

delete[] Data;
```

合法下标为 0～9。

越界写入可能破坏相邻对象，甚至破坏内存分配器的元数据。

因此有时真正的错误发生在战斗逻辑中，最终却崩溃在 `FMemory::Free` 或 `FMallocBinned2` 内部。

## 20.6 基类析构函数没有声明为 virtual

```cpp
class FBaseSkill
{
public:
    ~FBaseSkill()
    {
    }
};

class FFireSkill : public FBaseSkill
{
public:
    ~FFireSkill()
    {
        // 释放火焰技能资源
    }
};
```

```cpp
FBaseSkill* Skill = new FFireSkill();

delete Skill;  // 常规情况下属于未定义行为
```

如果需要通过基类指针多态删除派生类对象，应提供虚析构函数。

```cpp
class FBaseSkill
{
public:
    virtual ~FBaseSkill() = default;
};
```

---

# 二十一、RAII 与智能指针

**面试频率 ★★★★★**

RAII（Resource Acquisition Is Initialization，资源获取即初始化）。

核心思想是把资源的生命周期绑定到管理对象的生命周期上。

```cpp
void Attack()
{
    auto Skill = std::make_unique<FSkill>(100);

    if (Skill->Damage <= 0)
    {
        return;
    }

    // 使用技能

} // 自动析构并释放所拥有的对象
```

无论函数正常返回、提前返回，还是在标准异常展开过程中退出作用域，管理对象都能够负责回收资源。

## 21.1 常用智能指针

| 标准 C++ | UE 对应类型 | 作用 |
|---|---|---|
| `std::unique_ptr` | `TUniquePtr` | 独占所有权 |
| `std::shared_ptr` | `TSharedPtr` | 共享所有权 |
| `std::weak_ptr` | `TWeakPtr` | 弱引用，避免增加强引用计数 |
| — | `TObjectPtr` | UObject 指针包装 |
| — | `TWeakObjectPtr` | UObject 弱引用 |
| — | `TSoftObjectPtr` | UObject 软引用，可用于资源按需加载 |

### unique_ptr

```cpp
TUniquePtr<FSkill> Skill =
    MakeUnique<FSkill>(100);
```

适合所有权明确的普通 C++ 对象。

### shared_ptr

```cpp
TSharedPtr<FSkill> SkillA =
    MakeShared<FSkill>(100);

TSharedPtr<FSkill> SkillB = SkillA;
```

当最后一个强引用释放时，对象被销毁。

### weak_ptr

```cpp
TWeakPtr<FSkill> WeakSkill = SkillA;

// 尝试获取有效的强引用
if (TSharedPtr<FSkill> Skill = WeakSkill.Pin())
{
    Skill->Damage = 200;
}
```

弱引用经常用于解决循环引用问题。

```mermaid
flowchart LR
    A["对象 A"] -->|强引用| B["对象 B"]
    B -.->|弱引用| A
```

特别注意，UE 的 `TSharedPtr`、`TUniquePtr` 等普通智能指针通常用于非 UObject 类型，不应直接接管 UObject 的销毁权。

---

# 二十二、内存分配与 CPU Cache 的关系

**中高级游戏客户端高频考点。**

很多游戏性能问题，其根源是数据布局导致 CPU 等待内存访问。

## 22.1 连续内存和离散内存

### 方案一：存储对象指针

```cpp
TArray<FMonster*> Monsters;

for (int32 i = 0; i < 10000; ++i)
{
    Monsters.Add(new FMonster());
}
```

指针数组本身连续，但是每个对象可能分散在不同位置。

```mermaid
flowchart LR
    A["指针 0"] --> E["Monster<br/>0x9800"]
    B["指针 1"] --> F["Monster<br/>0x2000"]
    C["指针 2"] --> G["Monster<br/>0x7200"]
    D["指针 3"] --> H["Monster<br/>0x3600"]

    style E fill:#ffda91,color:#222
    style F fill:#ffda91,color:#222
    style G fill:#ffda91,color:#222
    style H fill:#ffda91,color:#222
```

遍历这些对象时，需要额外进行指针间接访问。

此外，这段示例还需要显式管理每个对象的释放。

### 方案二：连续存储对象

```cpp
TArray<FMonster> Monsters;

Monsters.Reserve(10000);

for (int32 i = 0; i < 10000; ++i)
{
    Monsters.Emplace();
}
```

所有元素连续存储。

| Monster 0 | Monster 1 | Monster 2 | Monster 3 |
|---|---|---|---|
| 0x1000 | 0x1010 | 0x1020 | 0x1030 |

假设每个对象占 16 字节，且 Cache Line（缓存行）大小为常见的 64 字节。

那么在理想对齐情况下，一个缓存行可以容纳四个对象。

\[
64 / 16 = 4
\]

CPU 可以更有效地利用空间局部性和硬件预取。

## 22.2 AoS 和 SoA

### AoS（Array of Structures，结构体数组）

```cpp
struct FMonster
{
    FVector Position;
    FVector Velocity;
    float HP;
    float Attack;
};

TArray<FMonster> Monsters;
```

| 怪物0 | 怪物1 | 怪物2 |
|---|---|---|
| 位置、速度、血量、攻击力 | 位置、速度、血量、攻击力 | 位置、速度、血量、攻击力 |

### SoA（Structure of Arrays，数组结构体）

```cpp
struct FMonsterData
{
    TArray<FVector> Positions;
    TArray<FVector> Velocities;
    TArray<float> HPs;
    TArray<float> Attacks;
};
```

| 数据类型 | 连续存储内容 |
|---|---|
| Positions | P0、P1、P2、P3 |
| Velocities | V0、V1、V2、V3 |
| HPs | HP0、HP1、HP2、HP3 |
| Attacks | A0、A1、A2、A3 |

如果当前任务只需要更新所有怪物的位置：

```cpp
for (int32 i = 0; i < Positions.Num(); ++i)
{
    Positions[i] += Velocities[i] * DeltaTime;
}
```

SoA 可以避免同时加载大量无关的血量和攻击数据，有利于缓存利用和 SIMD 优化。

这也是你之前关注的上万只怪物同屏优化、ECS 和 UE Mass Entity 中非常重要的设计思想。

对于需要频繁访问单个对象全部属性的逻辑，AoS 也可能更合适。

---

# 二十三、UE5 商业项目内存优化实战

假设开发一个类似《鸣潮》的动作战斗游戏。

以下是可采用的工程设计方案，不代表特定商业游戏的内部实现。

| 场景 | 常见问题 | 推荐方案 |
|---|---|---|
| 武器轨迹检测 | 每帧申请临时数组 | Reserve + Reset |
| 技能目标筛选 | 少量元素频繁分配 | TInlineAllocator |
| 伤害计算 | 大量短生命周期数据 | 栈对象、线性分配器 |
| 子弹 | 频繁创建和销毁 Actor | 对象池 |
| 飘字 | 频繁创建 Widget | Widget 对象池 |
| 技能特效 | 创建和初始化成本高 | Niagara 池化和预热 |
| 大量怪物 | 数据离散、缓存命中率低 | 连续存储、SoA、Mass |
| AI 感知 | 大量临时查询数据 | 缓冲区复用、分批计算 |
| 技能资源 | 大量非必要资源常驻 | 软引用、异步加载 |
| UObject | 创建过多、GC 压力大 | 区分对象与纯数据 |
| 多线程任务 | 分配器锁竞争 | 线程缓存、任务局部内存 |
| 超大容器 | 容量长期保留 | 合理时机 Shrink 或 Empty |

## 23.1 一个非常重要的性能优化原则

假设游戏目标为 60 FPS。

每帧预算：

\[
1000 / 60 \approx 16.67ms
\]

如果某一帧发生大量内存重新分配、对象构造和 GC，就可能产生明显的帧时间尖峰。

游戏开发既要关注：

- 内存峰值。
- 常驻内存。
- 每秒分配次数。
- 每帧分配字节数。
- 内存碎片。
- GC 时间。
- 内存访问局部性。
- 突发分配导致的卡顿。

也要避免为了完全消除分配而设计过大的对象池，使大量不必要的内存长期常驻。

## 23.2 UE5 如何排查内存问题？

### Unreal Insights — Memory Insights

UE5 提供了 Memory Insights 内存分析功能。

启动参数示例：

```text
MyGame.exe -trace=default,memory
```

可以分析：

- 内存分配事件。
- 内存释放事件。
- 分配调用栈。
- 不同时间点的内存差异。
- 分配持续时间。
- 内存分类和标签。
- 长时间存活的分配。

Epic 官方文档提供了对应的启动参数和分配调用栈分析方法。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/memory-insights-in-unreal-engine?utm_source=chatgpt.com)

实际项目中可以按照以下流程排查。

```mermaid
flowchart TD
    A["进入战斗前记录内存 A"]
    A --> B["执行完整 Boss 战"]
    B --> C["退出战斗并完成预期清理"]
    C --> D["记录内存 B"]
    D --> E["重复相同战斗流程"]
    E --> F["比较存活分配和调用栈"]
    F --> G{"是否持续增长？"}
    G -->|是| H["检查引用链、对象池<br/>资源和分配泄漏"]
    G -->|否| I["检查缓存保留<br/>碎片和峰值是否合理"]
```

---

# 二十四、C++ 内存管理高频面试题及答案

## 1. 为什么栈内存分配比堆快？

栈内存分配通常只需要调整栈指针，释放时恢复栈指针。

堆内存分配需要经过分配器，可能涉及查找空闲块、对齐、管理元数据、多线程同步以及向操作系统申请内存。

现代分配器具有线程缓存等优化，小块堆分配同样可以非常快。

## 2. new 一个对象底层做了什么？

主要步骤：

1. 获取对象大小和对齐要求。
2. 调用对应的 `operator new` 获取原始内存。
3. 在原始内存上初始化对象。
4. 返回对象指针。

如果构造过程中抛出异常，通常会调用匹配的释放函数回收内存。

## 3. new 和 malloc 有什么区别？

`new` 是 C++ 表达式，负责内存分配和对象初始化。

`malloc` 是库函数，负责按字节申请原始内存，不调用用户定义的构造函数。

普通 `new` 失败通常抛出异常，`malloc` 失败返回空指针。

## 4. new 的底层一定调用 malloc 吗？

不一定。

C++ 标准并没有要求 `operator new` 必须使用 `malloc`。

它可以使用：

- 系统 malloc。
- 自定义内存池。
- TCMalloc。
- mimalloc。
- UE 的 FMemory。
- 其他分配器。

## 5. free 怎么知道需要释放的内存大小？

分配器在申请内存时维护相关元数据。

可能通过内存块头部、页映射表、内存池地址范围等方式确定当前内存块的大小和归属。

## 6. delete 后指针会自动变成 nullptr 吗？

不会。

```cpp
delete Ptr;

Ptr = nullptr;
```

`delete` 结束对象生命周期并执行相应的内存释放，不负责修改原指针变量保存的值。

## 7. delete nullptr 会崩溃吗？

不会。

```cpp
int* Ptr = nullptr;

delete Ptr;
```

这是合法操作。

但重复删除一个已经释放的非空指针属于未定义行为。

## 8. 为什么释放内存后，进程内存占用没有下降？

可能原因：

- 内存被分配器缓存。
- 线程缓存仍然保留空闲块。
- 页面中还有其他存活对象。
- 容器容量没有释放。
- 内存碎片。
- UObject 尚未被 GC 回收。
- 资源仍然被其他对象引用。

需要结合实际存活分配和调用栈判断是否泄漏。

## 9. 什么是 Placement New？

Placement New 是在指定的已有内存上构造对象的方式。

它可以将对象构造与内存申请分离，常用于内存池、容器和自定义分配器。

## 10. 内存池和对象池有什么区别？

内存池主要复用原始内存，通常仍需要构造和析构对象。

对象池复用已经存在的对象，通过状态重置和重新激活实现重复使用。

## 11. 什么是内存碎片？

内部碎片是已经分配的内存块中存在未使用空间。

外部碎片是可用空间被分散成多个小块，难以满足较大的连续内存申请。

## 12. 为什么 TArray 扩容会导致指针失效？

扩容时可能重新分配底层缓冲区，将元素迁移到新地址并释放旧缓冲区。

原先保存的元素地址将不再有效。

可以通过提前 `Reserve`、避免长期保存元素地址、使用合适的索引或稳定句柄等方式处理。

## 13. sizeof 一个对象是否等于它实际占用的内存？

不一定。

例如：

```cpp
struct FData
{
    int* Data;
};

FData Object;

Object.Data = new int[1000];
```

在常见 64 位平台上：

```cpp
sizeof(FData) == 8;
```

但它还关联了约 4000 字节的动态数组。

此外还有可能存在：

- 分配器元数据。
- 内存规格向上取整。
- 空闲容量。
- 页面管理开销。

`sizeof` 只计算对象自身所占的字节数，包括其内部的对齐填充，不会递归统计指针指向的动态资源。

## 14. 堆内存访问一定比栈慢吗？

不一定。

访问速度主要受 CPU Cache、数据布局、TLB 和内存带宽等因素影响。

连续存储的堆内存可以具有非常好的访问性能。

## 15. UE5 为什么需要自己的内存分配器？

为了适应游戏引擎高频小对象分配、多线程、跨平台、大型资源和严格帧时间预算等要求。

通过内存分桶、线程缓存、页面管理、虚拟地址预留和内存追踪等机制，降低分配成本，控制内存碎片并提升性能分析能力。

---

# 二十五、面试复习优先级

如果以中高级 UE5 游戏客户端开发岗位为目标，建议优先掌握以下内容。

| 优先级 | 知识点 | 面试重要程度 |
|---|---|---|
| 1 | 栈和堆的区别及底层实现 | ★★★★★ |
| 2 | new、delete 底层实现 | ★★★★★ |
| 3 | malloc、free 分配原理 | ★★★★★ |
| 4 | 内存对齐、sizeof | ★★★★★ |
| 5 | 内存泄漏、悬空指针、越界 | ★★★★★ |
| 6 | RAII、智能指针 | ★★★★★ |
| 7 | 内存池和对象池 | ★★★★★ |
| 8 | Placement New | ★★★★★ |
| 9 | 内存碎片 | ★★★★★ |
| 10 | TArray 扩容和内存复用 | ★★★★★ |
| 11 | UObject 内存管理与 GC | ★★★★★ |
| 12 | CPU Cache、AoS、SoA | ★★★★★ |
| 13 | UE FMemory、FMallocBinned | ★★★★☆ |
| 14 | 虚拟内存、页表、缺页异常 | ★★★★☆ |
| 15 | TLS、线性分配器、伙伴算法 | ★★★★☆ |

最后记住内存管理最核心的四个概念。

| 阶段 | 核心职责 |
|---|---|
| Allocation（分配） | 获取满足大小和对齐要求的内存 |
| Construction（构造） | 在内存中初始化对象 |
| Destruction（析构） | 结束对象生命周期并清理资源 |
| Deallocation（释放） | 将原始内存归还给分配器 |

**C++ 的对象生命周期与内存生命周期是可以分离的。**

理解了这一点，后续学习 Placement New、内存池、对象池、容器扩容、移动语义以及 UE5 的 UObject 和 GC 底层机制都会容易很多。
