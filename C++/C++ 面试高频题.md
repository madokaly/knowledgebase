# C++ 面试高频题详解（UE5 游戏客户端方向）

结合你目前的 **UE5 游戏客户端、动作战斗系统、引擎底层开发** 方向，整理一套适合初中高级客户端岗位的 C++ 高频面试题。

重点讲解底层原理、内存结构、代码执行过程、游戏开发中的实际应用，以及面试官容易继续追问的问题。

以 **C++17 / C++20** 为主，过滤过于冷门的语法细节。

---

# 一、C++ 面试知识体系

| 知识模块 | 核心知识点 | 推荐优先级 |
|---|---|---|
| 内存管理 | 栈、堆、内存对齐、内存泄漏 | ★★★★★ |
| 面向对象 | 继承、多态、虚函数、虚表 | ★★★★★ |
| 指针与引用 | 指针、引用、const、悬空指针 | ★★★★★ |
| 智能指针 | shared_ptr、weak_ptr、unique_ptr | ★★★★★ |
| 对象生命周期 | 构造、析构、深浅拷贝、RAII | ★★★★★ |
| 移动语义 | 左值、右值、move、forward | ★★★★★ |
| STL 容器 | vector、map、unordered_map | ★★★★★ |
| 多线程 | 原子操作、互斥锁、死锁、内存序 | ★★★★★ |
| 模板 | 模板实例化、万能引用、完美转发 | ★★★★ |
| 函数机制 | 函数指针、Lambda、回调 | ★★★★★ |
| 编译原理 | 预处理、编译、链接、前向声明 | ★★★★ |
| 性能优化 | CPU Cache、对象池、内存碎片 | ★★★★★ |

星级表示针对游戏客户端岗位的复习优先级，并非实际面试频率统计。

---

# 二、内存管理篇

## 1. C++ 程序的内存是如何分布的？★★★★★

在常见操作系统和编译器实现下，一个程序的内存通常可以划分为以下区域。

| 内存区域 | 英文名称 | 存储内容 | 管理方式 |
|---|---|---|---|
| 栈区 | Stack | 局部变量、函数调用信息 | 自动管理 |
| 堆区 | Heap | 动态分配的内存 | 分配器管理 |
| 全局静态区 | Data / BSS | 全局变量、静态变量 | 程序运行时管理 |
| 只读数据区 | Read-only Data | 字符串字面量、部分常量 | 系统管理 |
| 代码区 | Text | 编译后的机器指令 | 系统管理 |
| 线程局部存储区 | TLS | 每个线程独立的变量 | 线程生命周期管理 |

### 代码示例

```cpp
// 全局静态区，通常位于已初始化数据段
int GlobalHP = 100;

// 全局静态区，通常位于 BSS 段
int GlobalMP;

// 静态存储期
static int MonsterCount = 0;

// 每个线程各自拥有一份
thread_local int ThreadID = 0;

void Test()
{
    // 自动存储期，通常位于栈或寄存器
    int HP = 100;

    // 静态存储期
    static int Count = 0;

    // Ptr 本身通常位于栈或寄存器
    // new 出来的 int 通常位于堆区
    int* Ptr = new int(100);

    // Name 指针本身通常位于栈或寄存器
    // 字符串字面量通常位于只读数据区
    const char* Name = "Player";

    delete Ptr;
}
```

### 一个非常容易被追问的问题

```cpp
std::vector<int> Numbers;

Numbers.push_back(100);
```

`Numbers` 在栈上还是堆上？

需要拆分来看。

```mermaid
flowchart TD
    subgraph A["栈区（常见实现）"]
        B["vector 对象"]
        C["Begin 起始指针"]
        D["End 元素结束指针"]
        E["CapacityEnd 容量结束指针"]
        B --> C
        B --> D
        B --> E
    end

    subgraph F["堆区"]
        G["100"]
        H["预留空间"]
    end

    C --> G
    D --> H
    E --> I["分配空间末尾"]
```

- `vector` 对象本身是局部变量，通常位于栈上。
- `vector` 内部动态申请的元素存储空间通常位于堆上。
- 不同标准库实现的内部结构可能不同。

UE 中的 `TArray` 默认情况下也有类似的特点，但使用 `TInlineAllocator` 等分配器时，部分元素可以直接存放在容器对象内部。

### 面试回答

> C++ 从语言层面主要区分自动、静态、线程和动态四种存储期。栈、堆、数据段属于常见的底层实现。分析一个对象的内存时，需要区分对象自身的存储位置和对象内部资源的存储位置。

---

## 2. 栈和堆有什么区别？为什么栈通常更快？★★★★★

| 对比项 | 栈 Stack | 堆 Heap |
|---|---|---|
| 分配方式 | 通常自动分配 | 动态申请 |
| 释放方式 | 离开作用域自动处理 | 手动或 RAII 管理 |
| 分配速度 | 通常较快 | 通常较慢 |
| 空间大小 | 相对有限 | 通常较大 |
| 内存碎片 | 一般较少 | 可能产生 |
| 生命周期 | 通常与作用域相关 | 可以跨越函数作用域 |
| 线程关系 | 每个线程通常有独立栈 | 多个线程可访问 |
| 主要风险 | 栈溢出 | 泄漏、碎片、悬空指针 |

### 为什么栈分配快？

例如：

```cpp
void Attack()
{
    int Damage = 100;
    float Ratio = 1.5f;
    int Result = Damage * Ratio;
}
```

在典型的机器码实现中，函数进入时可能只需要调整栈指针。

```asm
; 示意汇编，实际结果取决于编译器

sub rsp, 32    ; 预留栈空间

; 执行函数逻辑

add rsp, 32    ; 恢复栈指针
ret
```

主要特点：

- 内存分配通常只需要移动栈指针。
- 不需要查找合适的空闲内存块。
- 不需要维护复杂的空闲链表。
- 通常具有较好的缓存局部性。

经过编译优化，一些局部变量甚至会直接保存在寄存器中。

### 为什么堆分配通常更慢？

```cpp
Monster* Enemy = new Monster();
```

底层分配器可能需要执行：

```mermaid
flowchart TD
    A["申请内存"] --> B["计算大小和对齐要求"]
    B --> C["查找对应的空闲内存块"]
    C --> D{"存在可用空间？"}
    D -->|是| E["取出内存块"]
    D -->|否| F["申请或扩展内存区域"]
    F --> E
    E --> G["更新分配器管理信息"]
    G --> H["执行对象构造"]
    H --> I["返回对象指针"]
```

现代内存分配器会通过线程缓存、分级内存池等方式减少这些开销，因此堆分配也可能非常快。

### 游戏开发中的应用

假设战斗系统每帧产生 1000 个伤害事件。

```cpp
// 不推荐
void Tick()
{
    for (int i = 0; i < 1000; ++i)
    {
        DamageEvent* Event = new DamageEvent();

        ProcessDamage(*Event);

        delete Event;
    }
}
```

60 FPS 下，每秒将产生约 6 万次分配和 6 万次释放。

如果对象只在当前循环中使用，可以直接使用局部对象。

```cpp
void Tick()
{
    for (int i = 0; i < 1000; ++i)
    {
        DamageEvent Event;

        ProcessDamage(Event);
    }
}
```

需要批量存储时，可以预分配容器空间并重复利用。

---

## 3. new、delete 和 malloc、free 有什么区别？★★★★★

| 对比项 | new / delete | malloc / free |
|---|---|---|
| 类型 | C++ 表达式 | C 标准库函数 |
| 返回值 | 对应类型的指针 | `void*` |
| 构造函数 | 自动执行相应初始化 | 不调用构造函数 |
| 析构函数 | delete 时执行 | 不调用析构函数 |
| 分配失败 | 普通 new 通常抛出 `bad_alloc` | 返回空指针 |
| 内存大小 | 根据类型自动计算 | 手动指定 |
| 自定义分配 | 可重载分配函数 | 不能像 operator new 一样重载 |

### new 的底层原理

```cpp
Monster* Enemy = new Monster();
```

可以近似理解成：

```cpp
// 第一步：申请原始内存
void* Memory = ::operator new(sizeof(Monster));

// 第二步：在指定内存上构造对象
Monster* Enemy = new (Memory) Monster();
```

### delete 的底层原理

```cpp
delete Enemy;
```

可以近似理解成：

```cpp
// 第一步：执行析构函数
Enemy->~Monster();

// 第二步：归还原始内存
::operator delete(Enemy);
```

以上属于原理示意，实际还涉及构造异常清理、对齐、类型专属分配函数等规则。[en.cppreference.com](https://en.cppreference.com/cpp/language/new?utm_source=chatgpt.com)

### 必须区分的三个概念

| 名称 | 作用 |
|---|---|
| `new` | 申请内存并初始化对象 |
| `operator new` | 负责获得原始存储空间 |
| `placement new` | 在指定地址构造对象 |

### Placement New（定位构造）

对象池中经常使用。

```cpp
#include <new>

struct Bullet
{
    int Damage;

    Bullet(int InDamage)
        : Damage(InDamage)
    {
    }
};

// 提前准备满足大小和对齐要求的空间
alignas(Bullet) unsigned char Buffer[sizeof(Bullet)];

// 在已有内存上构造对象
Bullet* B = new (Buffer) Bullet(100);

// 使用对象
B->Damage = 200;

// 手动结束对象生命周期
B->~Bullet();

// Buffer 本身由作用域管理
// 不能对 B 执行 delete
```

### 面试追问：new 和 free 可以混用吗？

不可以。

```cpp
int* A = new int(10);
free(A);                 // 未定义行为

int* B = new int[10];
delete B;                // 未定义行为

int* C = new int[10];
delete[] C;              // 正确
```

**内存申请和释放方式必须匹配。**

---

## 4. 什么是内存对齐？为什么要进行内存对齐？★★★★★

内存对齐（Memory Alignment）是指对象的起始地址需要满足一定的地址倍数要求。

在常见的 64 位平台上：

| 数据类型 | 常见大小 | 常见对齐要求 |
|---|---:|---:|
| char | 1 字节 | 1 |
| short | 2 字节 | 2 |
| int | 4 字节 | 4 |
| float | 4 字节 | 4 |
| double | 8 字节 | 8 |
| 指针 | 8 字节 | 8 |

具体结果取决于平台及 ABI（应用程序二进制接口）。

### 经典面试题

```cpp
struct A
{
    char  A1;
    int   A2;
    char  A3;
};
```

`sizeof(A)` 等于多少？

在常见的默认对齐规则下，答案是 **12 字节**。

| 偏移地址 | 内容 | 占用 |
|---|---|---:|
| 0 | A1 | 1 字节 |
| 1～3 | Padding（填充） | 3 字节 |
| 4～7 | A2 | 4 字节 |
| 8 | A3 | 1 字节 |
| 9～11 | 尾部填充 | 3 字节 |

实际有效数据只有 6 字节，另外 6 字节用于对齐。

### 调整成员顺序

```cpp
struct B
{
    int  A2;
    char A1;
    char A3;
};
```

在相同平台下：

```cpp
sizeof(B);  // 8
alignof(B); // 4
```

| 偏移地址 | 内容 |
|---|---|
| 0～3 | A2 |
| 4 | A1 |
| 5 | A3 |
| 6～7 | 填充 |

### 为什么需要内存对齐？

1. 某些 CPU 对非对齐访问有限制。
2. 非对齐访问可能需要额外的内存操作。
3. 减少数据跨越缓存行的可能性。
4. 满足 SIMD 指令及硬件访问要求。

### 游戏开发中的实际应用

```cpp
struct MonsterData
{
    bool IsDead;       // 1
    double Distance;   // 8
    bool IsAttacking;  // 1
    int HP;            // 4
};
```

在常见 8 字节对齐环境下，通常占用 24 字节。

调整后：

```cpp
struct MonsterData
{
    double Distance;   // 8
    int HP;            // 4
    bool IsDead;       // 1
    bool IsAttacking;  // 1
};
```

通常占用 16 字节。

如果有 100 万个对象，就可以减少约 8 MB 的存储空间，同时提高缓存利用率。

### 面试追问：为什么结构体末尾也要填充？

为了保证结构体数组中，每一个对象的成员都能满足对齐要求。

```cpp
MonsterData Monsters[100];
```

数组中相邻元素的地址差是 `sizeof(MonsterData)`，因此这个大小必须满足对象自身的对齐要求。

---

## 5. 什么是内存泄漏、野指针、悬空指针？★★★★★

### ① 内存泄漏（Memory Leak）

申请了内存，却丢失了释放资源的途径。

```cpp
void Test()
{
    int* Ptr = new int(100);

    // 函数结束，没有释放内存
}
```

### ② 野指针（Wild Pointer）

通常指没有被正确初始化、指向不确定地址的指针。

```cpp
int* Ptr;

*Ptr = 100; // 错误
```

正确做法：

```cpp
int* Ptr = nullptr;
```

### ③ 悬空指针（Dangling Pointer）

指向生命周期已经结束的对象。

```cpp
int* A = new int(100);

int* B = A;

delete A;

A = nullptr;

*B = 200; // B 仍然是悬空指针
```

### ④ 重复释放（Double Free）

```cpp
int* Ptr = new int(100);

delete Ptr;
delete Ptr; // 未定义行为
```

### 游戏开发中非常常见的场景

```cpp
Monster* Target = FindEnemy();

// 怪物被销毁
DestroyMonster(Target);

// 延迟回调继续访问
Target->TakeDamage(100);
```

可能产生 UAF（Use After Free，释放后使用）。

UE 中追踪可能被销毁的 Actor，通常使用弱对象指针。

```cpp
TWeakObjectPtr<AActor> TargetActor;

if (AActor* Target = TargetActor.Get())
{
    // 当前对象仍然有效
}
```

### 面试追问：delete 后置 nullptr 就安全吗？

只能保护当前这个指针变量。

其他持有同一地址的指针仍然可能悬空。

解决问题的关键在于明确对象的所有权和生命周期。

---

# 三、指针、引用与关键字篇

## 6. 指针和引用有什么区别？★★★★★

| 对比项 | 指针 `*` | 引用 `&` |
|---|---|---|
| 本质 | 保存地址的对象 | 已有对象的别名 |
| 初始化 | 可以暂不初始化 | 普通引用定义时必须初始化 |
| 能否为空 | 可以 | 合法引用必须绑定有效对象 |
| 能否重新指向 | 可以 | 不可以重新绑定 |
| 多级形式 | 支持 | 不存在直接的引用的引用类型 |
| 访问方式 | `*`、`->` | 与原对象相同 |
| 是否可能悬空 | 可以 | 可以 |

```cpp
int A = 100;
int B = 200;

int* Ptr = &A;

int& Ref = A;

Ptr = &B; // Ptr 改为指向 B

Ref = B;  // 将 B 的值赋给 A
```

执行之后：

```cpp
A == 200;
B == 200;
```

### 面试追问：引用的底层是不是指针？

编译器经常使用地址实现引用，尤其是跨函数传递时。

但是 C++ 标准没有规定引用必须以指针的形式存储，编译器也可以完全优化掉引用本身。

```cpp
int A = 100;
int& Ref = A;

sizeof(Ref); // 等于 sizeof(int)
```

这里查询的是被引用类型的大小。

### 游戏开发中如何选择？

```cpp
// 必须提供目标，只读
void CalculateDamage(const Character& Target);

// 必须提供目标，需要修改
void ApplyDamage(Character& Target);

// 目标可以不存在
void SetTarget(Character* Target);

// 小型基础数据直接按值传递
void SetDamage(float Damage);
```

### 面试回答

> 引用适合表达必须存在的对象，指针适合表达可选对象以及需要重新指向的关系。两者都不能自动保证对象的生命周期。

---

## 7. const 有哪些作用？★★★★★

### ① 修饰普通变量

```cpp
const int MaxHP = 100;

// MaxHP = 200; // 编译错误
```

### ② 修饰指针

这是非常经典的面试题。

```cpp
int A = 10;
int B = 20;
```

#### 指向常量的指针

```cpp
const int* Ptr = &A;

Ptr = &B;     // 正确，可以修改指向

// *Ptr = 30; // 错误，不能通过 Ptr 修改数据
```

#### 指针常量

```cpp
int* const Ptr = &A;

*Ptr = 30;    // 正确，可以修改数据

// Ptr = &B;  // 错误，不能修改指向
```

#### 两者都限制

```cpp
const int* const Ptr = &A;

// Ptr = &B;  // 错误
// *Ptr = 30; // 错误
```

| 写法 | 修改指向 | 通过指针修改数据 |
|---|---|---|
| `int* P` | 可以 | 可以 |
| `const int* P` | 可以 | 不可以 |
| `int* const P` | 不可以 | 可以 |
| `const int* const P` | 不可以 | 不可以 |

记忆方法：

**const 在 `*` 左边，限制数据；const 在 `*` 右边，限制指针本身。**

### ③ const 修饰成员函数

```cpp
class Character
{
private:
    int HP = 100;

public:
    int GetHP() const
    {
        // HP = 200; // 编译错误

        return HP;
    }
};
```

`const` 成员函数限制通过当前 `this` 修改普通成员。

下面两个函数可以构成重载。

```cpp
Weapon& GetWeapon();

const Weapon& GetWeapon() const;
```

### ④ mutable 关键字

允许某个成员在 `const` 成员函数中被修改。

```cpp
class Character
{
private:
    int HP = 100;

    mutable int QueryCount = 0;

public:
    int GetHP() const
    {
        ++QueryCount;

        return HP;
    }
};
```

常用于缓存、统计和互斥锁。

---

## 8. static 有哪些作用？★★★★★

`static` 的含义取决于使用位置。

### ① 修饰局部变量

```cpp
void Attack()
{
    static int AttackCount = 0;

    ++AttackCount;
}
```

连续调用三次，`AttackCount` 依次为 1、2、3。

它不会在每次函数结束后销毁。

### ② 修饰全局变量或普通函数

```cpp
static int MonsterCount = 0;

static void UpdateMonster()
{
}
```

在命名空间作用域下，使名称具有内部链接属性，其他翻译单元无法直接通过外部链接访问它。

### ③ 修饰类成员变量

```cpp
class Monster
{
public:
    inline static int Count = 0;

    Monster()
    {
        ++Count;
    }

    ~Monster()
    {
        --Count;
    }

    // 示例中禁止复制，避免统计失真
    Monster(const Monster&) = delete;
    Monster& operator=(const Monster&) = delete;
};
```

每个对象共享同一份 `Count`。

```cpp
Monster A;
Monster B;
Monster C;

Monster::Count; // 3
```

### ④ 修饰成员函数

```cpp
class DamageLibrary
{
public:
    static float Calculate(float Attack, float Defense)
    {
        return Attack - Defense;
    }
};
```

调用：

```cpp
float Damage = DamageLibrary::Calculate(100, 30);
```

静态成员函数：

- 没有隐式 `this` 指针。
- 可以直接访问静态成员。
- 访问非静态成员需要提供具体对象。
- 不能声明为虚函数。

### 面试追问：局部 static 是线程安全的吗？

C++11 开始，函数局部静态变量的首次动态初始化具有线程安全保证。

```cpp
Manager& GetInstance()
{
    static Manager Instance;

    return Instance;
}
```

但是初始化完成后，多个线程同时修改 `Instance` 内部数据，仍然需要同步。[en.cppreference.com](https://en.cppreference.com/cpp/language/storage_duration?utm_source=chatgpt.com)

---

## 9. const、constexpr、inline 有什么区别？★★★★

| 关键字 | 主要作用 |
|---|---|
| const | 限制修改 |
| constexpr | 支持常量表达式求值 |
| inline | 允许满足规则的相同定义出现在多个翻译单元 |
| consteval | C++20，要求调用在编译期求值 |

```cpp
int GetRuntimeValue();

const int A = GetRuntimeValue(); // 可以运行时确定

constexpr int B = 100;          // 编译期常量
```

### constexpr 函数

```cpp
constexpr int CalculateDamage(int Attack, int Defense)
{
    return Attack - Defense;
}

constexpr int Damage = CalculateDamage(100, 30);
```

编译期就可以得到 70。

如果传入运行时数据：

```cpp
int Attack = GetRuntimeValue();

int Damage = CalculateDamage(Attack, 30);
```

仍然可以在运行时执行。

### inline 一定会内联吗？

不会。

```cpp
inline int Add(int A, int B)
{
    return A + B;
}
```

编译器最终可以选择展开函数，也可以保留函数调用。

显式的 `inline` 在现代 C++ 中还有一个重要作用，就是支持在头文件中提供符合 ODR（单一定义规则）的函数定义。

---

# 四、面向对象与虚函数篇

## 10. C++ 面向对象的三大特性是什么？★★★★★

### ① 封装（Encapsulation）

隐藏内部实现，通过接口控制数据访问。

```cpp
class Character
{
private:
    int HP = 100;

public:
    void TakeDamage(int Damage)
    {
        HP = std::max(0, HP - std::max(0, Damage));
    }

    int GetHP() const
    {
        return HP;
    }
};
```

外部不能随意修改角色生命值，可以统一处理死亡、护盾、无敌等逻辑。

### ② 继承（Inheritance）

派生类复用和扩展基类的功能。

```cpp
class Character
{
public:
    void Move()
    {
    }
};

class Player : public Character
{
};

class Monster : public Character
{
};
```

### ③ 多态（Polymorphism）

不同类型的对象通过统一接口表现出不同行为。

```cpp
class Character
{
public:
    virtual ~Character() = default;

    virtual void Attack()
    {
        std::cout << "普通攻击";
    }
};

class Boss : public Character
{
public:
    void Attack() override
    {
        std::cout << "Boss释放技能";
    }
};
```

调用：

```cpp
Boss Enemy;

Character* Target = &Enemy;

Target->Attack();
```

输出：

```cpp
Boss释放技能
```

### C++ 多态分为两类

| 类型 | 实现方式 | 确定调用目标的时机 |
|---|---|---|
| 静态多态 | 函数重载、模板 | 编译期 |
| 动态多态 | 虚函数 | 通常运行期 |

---

## 11. 虚函数的底层实现原理是什么？★★★★★

这是 C++ 客户端面试最值得重点掌握的题目之一。

主流编译器通常通过两种结构实现动态多态。

- **Virtual Table（虚函数表，vtable）**
- **Virtual Table Pointer（虚表指针，vptr）**

### 示例

```cpp
class Character
{
public:
    virtual void Attack() {}
    virtual void Move() {}

    int HP = 100;
};

class Boss : public Character
{
public:
    void Attack() override {}

    int Rage = 50;
};
```

### 常见内存结构

```mermaid
flowchart TD
    subgraph A["Character 对象"]
        A1["vptr 虚表指针"]
        A2["HP = 100"]
    end

    subgraph B["Boss 对象"]
        B1["vptr 虚表指针"]
        B2["HP = 100"]
        B3["Rage = 50"]
    end

    subgraph C["Character 虚函数表"]
        C1["Attack → Character::Attack"]
        C2["Move → Character::Move"]
    end

    subgraph D["Boss 虚函数表"]
        D1["Attack → Boss::Attack"]
        D2["Move → Character::Move"]
    end

    A1 --> C1
    B1 --> D1
```

### 调用过程

```cpp
Boss Enemy;

Character* Ptr = &Enemy;

Ptr->Attack();
```

典型的底层执行过程：

1. 通过 `Ptr` 找到对象。
2. 从对象中读取虚表指针。
3. 找到对应的虚函数表。
4. 根据虚函数槽位读取函数地址。
5. 调用 `Boss::Attack()`，并传入相应的 `this`。

可以近似理解为以下伪代码。

```cpp
// 原理示意，不是实际 C++ 语法

VTable = Ptr->vptr;

Function = VTable[AttackIndex];

Function(Ptr);
```

虚表属于常见 ABI 实现，C++ 标准规定的是虚函数的调用行为，并未强制规定具体的内存布局。

### 高频追问一：虚函数表什么时候创建？

通常由编译器生成，由链接器处理相关定义和地址。

程序运行时，对象构造过程中会设置相应的虚表指针。

### 高频追问二：每个对象都有一张虚函数表吗？

通常情况下：

- 同一动态类型的对象共享相应的虚函数表。
- 每个多态对象内部通常具有虚表指针。
- 多重继承、虚继承可能导致一个对象包含多个虚表指针。

### 高频追问三：增加虚函数会增加对象大小吗？

```cpp
class A
{
    virtual void F1() {}
};

class B
{
    virtual void F1() {}
    virtual void F2() {}
    virtual void F3() {}
};
```

在常见的 64 位单继承实现中：

```cpp
sizeof(A); // 通常为 8
sizeof(B); // 通常为 8
```

增加虚函数通常增加虚表的内容，对象本身仍然只需要一个虚表指针。

### 高频追问四：虚函数为什么有性能开销？

主要来自：

- 虚表指针读取。
- 间接函数调用。
- 分支预测失败的可能性。
- 对编译器内联优化的限制。
- 对象分散时产生的缓存未命中。

如果编译器能够推断出真实类型，也可能执行去虚拟化（Devirtualization），直接调用目标函数。

在大量怪物每帧更新的场景中，需要结合数据布局、缓存命中率和实际性能分析结果判断瓶颈。

---

## 12. 为什么基类析构函数通常要声明为虚函数？★★★★★

来看下面的代码。

```cpp
class Character
{
public:
    ~Character()
    {
        std::cout << "Character析构";
    }
};

class Boss : public Character
{
private:
    int* SkillData = new int[100];

public:
    ~Boss()
    {
        delete[] SkillData;

        std::cout << "Boss析构";
    }
};
```

调用：

```cpp
Character* Enemy = new Boss();

delete Enemy;
```

这里通过基类指针删除派生类对象，而基类析构函数没有声明为虚函数。

在普通 `delete` 的场景下，这属于**未定义行为（Undefined Behavior，UB）**。

常见表现是派生类析构函数没有正常执行，导致资源泄漏，也可能造成其他错误。[eel.is](https://eel.is/c%2B%2Bdraft/expr.delete?utm_source=chatgpt.com)

### 正确写法

```cpp
class Character
{
public:
    virtual ~Character()
    {
        std::cout << "Character析构";
    }
};

class Boss : public Character
{
public:
    ~Boss() override
    {
        std::cout << "Boss析构";
    }
};
```

执行顺序：

```cpp
Boss析构
Character析构
```

### 面试追问：所有类都需要虚析构函数吗？

不需要。

| 场景 | 建议 |
|---|---|
| 允许通过基类指针删除派生对象 | public 虚析构 |
| 普通数据结构 | 一般不需要 |
| 明确禁止外部通过基类删除 | 可使用 protected 非虚析构 |
| 没有多态需求的普通类 | 一般不需要 |

---

## 13. 构造函数为什么不能是虚函数？构造函数中能调用虚函数吗？★★★★★

### 为什么构造函数不能是虚函数？

创建对象时，调用方已经需要确定要构造的具体类型、对象的大小和初始化过程。

虚函数的动态分派依赖对象当前所处的构造状态，而构造函数负责建立这个状态。

因此 C++ 语法不允许虚构造函数。

```cpp
class Character
{
public:
    // virtual Character(); // 编译错误
};
```

需要根据运行时类型创建对象时，通常使用工厂模式。

```cpp
std::unique_ptr<Character> CreateCharacter(int Type)
{
    if (Type == 1)
    {
        return std::make_unique<Boss>();
    }

    return std::make_unique<Character>();
}
```

### 构造函数能调用虚函数吗？

可以，但是分派范围受到限制。

```cpp
class Base
{
public:
    Base()
    {
        Print();
    }

    virtual void Print()
    {
        std::cout << "Base";
    }

    virtual ~Base() = default;
};

class Derived : public Base
{
public:
    Derived()
    {
        Print();
    }

    void Print() override
    {
        std::cout << "Derived";
    }
};
```

执行：

```cpp
Derived Obj;
```

输出：

```cpp
Base
Derived
```

原因是：

- 执行 `Base` 构造函数时，派生类部分尚未构造完成。
- 执行 `Derived` 构造函数体时，派生类成员已经完成初始化。
- 析构过程也遵守相应的动态分派限制。[eel.is](https://eel.is/c%2B%2Bdraft/class.cdtor?utm_source=chatgpt.com)

### 构造和析构顺序

```mermaid
flowchart TD
    A["虚基类构造"] --> B["直接基类构造"]
    B --> C["成员变量按照声明顺序构造"]
    C --> D["派生类构造函数体"]
    D --> E["对象正常使用"]
    E --> F["派生类析构函数体"]
    F --> G["成员变量逆序析构"]
    G --> H["直接基类逆序析构"]
    H --> I["虚基类逆序析构"]
```

### 经典陷阱

```cpp
class Test
{
    int A;
    int B;

public:
    Test()
        : B(100)
        , A(B)
    {
    }
};
```

`A` 能得到 100 吗？

不能保证。

成员初始化顺序取决于成员在类中的声明顺序。这里先初始化 `A`，此时 `B` 还没有完成初始化，读取它会产生错误。[en.cppreference.com](https://en.cppreference.com/cpp/language/initializer_list?utm_source=chatgpt.com)

---

## 14. 重载、重写、隐藏有什么区别？★★★★★

| 对比项 | 重载 Overload | 重写 Override | 隐藏 Hiding |
|---|---|---|---|
| 作用域 | 通常相同 | 基类与派生类 | 基类与派生类 |
| 函数名称 | 相同 | 相同 | 相同 |
| 参数 | 有区别 | 需要匹配 | 可以不同 |
| 是否需要 virtual | 不需要 | 基类需要 | 不需要 |
| 核心机制 | 重载决议 | 虚函数分派 | 名称查找 |

### ① 重载

```cpp
void Attack(int Damage);

void Attack(float Damage);

void Attack(int Damage, bool Critical);
```

只修改返回值不能构成重载。

```cpp
int GetHP();

// float GetHP(); // 编译错误
```

### ② 重写

```cpp
class Base
{
public:
    virtual void Attack(int Damage) {}
};

class Boss : public Base
{
public:
    void Attack(int Damage) override {}
};
```

推荐始终使用 `override`，让编译器检查函数签名。

### ③ 隐藏

```cpp
class Base
{
public:
    void Attack() {}

    void Attack(int Damage) {}
};

class Boss : public Base
{
public:
    void Attack(float Ratio) {}
};
```

调用：

```cpp
Boss Enemy;

// Enemy.Attack(); // 编译错误
```

派生类声明的同名函数隐藏了基类中的整个同名重载集合。

解决方法：

```cpp
class Boss : public Base
{
public:
    using Base::Attack;

    void Attack(float Ratio) {}
};
```

---

## 15. 什么是纯虚函数、抽象类和对象切片？★★★★

### 纯虚函数

```cpp
class IAttack
{
public:
    virtual void Attack() = 0;

    virtual ~IAttack() = default;
};
```

具有未被实现的纯虚函数的类是抽象类，不能直接实例化。

```cpp
class Boss : public IAttack
{
public:
    void Attack() override
    {
        std::cout << "Boss攻击";
    }
};
```

### 对象切片（Object Slicing）

```cpp
class Character
{
public:
    virtual void Attack()
    {
        std::cout << "Character";
    }

    virtual ~Character() = default;
};

class Boss : public Character
{
public:
    int Rage = 100;

    void Attack() override
    {
        std::cout << "Boss";
    }
};
```

```cpp
Boss Enemy;

Character Obj = Enemy;

Obj.Attack(); // Character
```

这里产生了一个独立的 `Character` 对象，只复制了基类部分，派生类独有数据和动态类型信息没有被保留。

正确保留多态的方式：

```cpp
Character& Ref = Enemy;

Ref.Attack(); // Boss
```

同样需要警惕：

```cpp
std::vector<Character> Enemies;
```

如果要保存不同类型的角色，可以使用：

```cpp
std::vector<std::unique_ptr<Character>> Enemies;
```

---

# 五、对象生命周期、拷贝和移动语义篇

## 16. 什么是深拷贝和浅拷贝？★★★★★

### 浅拷贝（Shallow Copy）

只复制成员变量本身。如果成员是原始指针，复制的是地址。

```cpp
class Weapon
{
public:
    int* Damage = new int(100);

    ~Weapon()
    {
        delete Damage;
    }
};
```

```cpp
Weapon A;

Weapon B = A;
```

内存关系：

```mermaid
flowchart LR
    A["Weapon A"] --> C["堆内存 Damage = 100"]
    B["Weapon B"] --> C
```

危险：

```cpp
*B.Damage = 200;

// A 的数据也被修改
```

两个对象析构时，还会尝试释放同一块内存。

### 深拷贝（Deep Copy）

为新对象创建独立资源。

```cpp
class Weapon
{
public:
    int* Damage;

    Weapon()
        : Damage(new int(100))
    {
    }

    // 拷贝构造
    Weapon(const Weapon& Other)
        : Damage(new int(*Other.Damage))
    {
    }

    // 拷贝赋值
    Weapon& operator=(const Weapon& Other)
    {
        if (this != &Other)
        {
            *Damage = *Other.Damage;
        }

        return *this;
    }

    ~Weapon()
    {
        delete Damage;
    }
};
```

```mermaid
flowchart LR
    A["Weapon A"] --> C["独立内存 100"]
    B["Weapon B"] --> D["独立内存 100"]
```

实际开发中，如果只是保存一个整数，直接使用 `int` 更合适。以上代码用于演示资源管理原理。

### 高频追问：拷贝构造和拷贝赋值有什么区别？

```cpp
Weapon A;

Weapon B = A; // 拷贝构造，B 正在创建

Weapon C;

C = A;        // 拷贝赋值，C 已经存在
```

---

## 17. 什么是 RAII？什么是三法则、五法则、零法则？★★★★★

### RAII

Resource Acquisition Is Initialization。

中文通常翻译为**资源获取即初始化**。

核心思想：

- 构造对象时获取资源。
- 对象持有资源的所有权。
- 析构对象时释放资源。
- 使用对象生命周期管理资源生命周期。

### 错误示例

```cpp
void Update()
{
    int* Data = new int[100];

    if (HasError())
    {
        return; // 内存泄漏
    }

    delete[] Data;
}
```

### 使用 RAII

```cpp
void Update()
{
    auto Data = std::make_unique<int[]>(100);

    if (HasError())
    {
        return; // 自动释放
    }
}
```

RAII 同样适用于线程锁。

```cpp
std::mutex Mutex;

void Update()
{
    std::lock_guard<std::mutex> Lock(Mutex);

    // 构造时自动加锁

    if (HasError())
    {
        return; // 自动解锁
    }
}
```

RAII 可以处理内存、锁、文件句柄、网络连接等资源。[en.cppreference.com](https://en.cppreference.com/cpp/language/raii?utm_source=chatgpt.com)

### 三法则（Rule of Three）

当类需要自行管理资源时，通常需要一起考虑：

```cpp
~Object();                            // 析构函数

Object(const Object&);                // 拷贝构造

Object& operator=(const Object&);     // 拷贝赋值
```

### 五法则（Rule of Five）

C++11 增加移动语义后，还需要考虑：

```cpp
Object(Object&&) noexcept;            // 移动构造

Object& operator=(Object&&) noexcept; // 移动赋值
```

### 零法则（Rule of Zero）

尽量使用已有的 RAII 类型管理资源，让编译器生成特殊成员函数。

```cpp
class Weapon
{
public:
    std::string Name;

    std::vector<int> DamageList;
};
```

此时通常不需要自己实现上述五个函数。

### 隐藏的高频考点

```cpp
class Test
{
public:
    ~Test() = default;

    std::vector<int> Data;
};
```

即使析构函数写的是 `= default`，它仍然是用户声明的析构函数，会阻止编译器隐式声明移动构造函数和移动赋值运算符。

此时某些原本希望移动的操作可能退化为复制。[eel.is](https://eel.is/c%2B%2Bdraft/class.copy.ctor?utm_source=chatgpt.com)

---

## 18. 左值、右值、左值引用、右值引用有什么区别？★★★★★

### 值类别

现代 C++ 将表达式分为三种基本值类别。

| 类型 | 英文 | 示例 |
|---|---|---|
| 左值 | lvalue | `A`、`*Ptr` |
| 纯右值 | prvalue | `100`、`Weapon{}` |
| 将亡值 | xvalue | `std::move(A)` |

其中纯右值和将亡值都属于右值。

```cpp
int A = 100;

int& B = A;       // 左值引用

int&& C = 200;    // 右值引用

const int& D = 300; // const 左值引用可以绑定临时对象
```

### 引用绑定关系

| 引用类型 | 普通左值 | const 左值 | 非 const 右值 |
|---|---|---|---|
| `T&` | 可以 | 不可以 | 不可以 |
| `const T&` | 可以 | 可以 | 可以 |
| `T&&` | 不可以 | 不可以 | 可以 |
| `const T&&` | 不可以 | 不可以 | 可以 |

这里假设 `T` 是已经确定的普通非 const 类型。

### 极高频陷阱

```cpp
int&& A = 100;
```

请问 `A` 是左值还是右值？

**表达式 `A` 是左值，它的声明类型是右值引用。**

```cpp
void Test(int&)
{
    std::cout << "左值";
}

void Test(int&&)
{
    std::cout << "右值";
}
```

```cpp
int&& A = 100;

Test(A);            // 左值

Test(std::move(A)); // 右值

Test(100);          // 右值
```

一定要区分变量的声明类型与表达式的值类别。

---

## 19. std::move 的底层原理是什么？★★★★★

这是现代 C++ 最核心的面试题之一。

### std::move 的简化实现

```cpp
template<typename T>
constexpr std::remove_reference_t<T>&&
Move(T&& Obj) noexcept
{
    return static_cast<
        std::remove_reference_t<T>&&
    >(Obj);
}
```

它的主要作用是将表达式转换为将亡值，允许后续操作选择移动构造或移动赋值。

```cpp
std::string A = "Player";

std::string B = std::move(A);
```

真正执行资源转移的是 `std::string` 的移动构造函数。[en.cppreference.com](https://en.cppreference.com/cpp/utility/move?utm_source=chatgpt.com)

### 拷贝与移动的区别

假设对象内部管理了一块 10 MB 的数据。

#### 拷贝

```mermaid
flowchart LR
    A["对象 A"] --> C["原始数据 10 MB"]
    B["对象 B"] --> D["复制数据 10 MB"]
    C -.复制内容.-> D
```

通常需要：

- 申请新的内存。
- 复制数据。
- 分别管理两份资源。

#### 移动

```mermaid
flowchart LR
    A["对象 A"] --> C["空状态"]
    B["对象 B"] --> D["原始数据 10 MB"]
```

对于可直接转移底层缓冲区的类型，移动只需要转移指针及相关信息。

### 手写移动构造函数

```cpp
class Buffer
{
private:
    int* Data = nullptr;
    size_t Size = 0;

public:
    explicit Buffer(size_t InSize)
        : Data(new int[InSize])
        , Size(InSize)
    {
    }

    // 禁止拷贝
    Buffer(const Buffer&) = delete;

    Buffer& operator=(const Buffer&) = delete;

    // 移动构造
    Buffer(Buffer&& Other) noexcept
        : Data(std::exchange(Other.Data, nullptr))
        , Size(std::exchange(Other.Size, 0))
    {
    }

    // 移动赋值
    Buffer& operator=(Buffer&& Other) noexcept
    {
        if (this != &Other)
        {
            // 释放自己原本管理的资源
            delete[] Data;

            // 接管对方的资源
            Data = std::exchange(Other.Data, nullptr);
            Size = std::exchange(Other.Size, 0);
        }

        return *this;
    }

    ~Buffer()
    {
        delete[] Data;
    }
};
```

### 高频追问一：move 后原对象一定为空吗？

不一定。

对于大部分标准库类型，移动后对象处于有效但状态未指定的状态，除非该类型提供了更明确的保证。

可以安全析构、重新赋值，也可以执行满足其前置条件的操作。

### 高频追问二：move 一定比拷贝快吗？

不一定。

对于 `int`、`float` 等基础类型，移动与复制通常没有区别。

小字符串优化（SSO）、固定长度数组等场景，也可能需要复制内部数据。

### 高频追问三：const 对象可以移动吗？

```cpp
const std::string A = "Player";

std::string B = std::move(A);
```

这里通常执行拷贝构造。

因为 `std::move(A)` 的结果是：

```cpp
const std::string&&
```

普通移动构造函数需要：

```cpp
std::string&&
```

无法移除原对象的 const 限制。

### UE 中对应方法

```cpp
TArray<int32> A;

A.Add(100);

TArray<int32> B = MoveTemp(A);
```

`MoveTemp` 与 `std::move` 的用途相似，UE 还增加了部分编译期使用检查。

---

## 20. 万能引用和完美转发是什么？★★★★★

万能引用也称转发引用（Forwarding Reference）。

```cpp
template<typename T>
void Test(T&& Value)
{
}
```

当 `T` 需要通过当前函数调用进行模板类型推导，并且符合相应条件时，`T&&` 可以接收左值和右值。

```cpp
int A = 100;

Test(A);   // T 推导为 int&

Test(200); // T 推导为 int
```

### 引用折叠规则

| 原始组合 | 最终类型 |
|---|---|
| `T& &` | `T&` |
| `T& &&` | `T&` |
| `T&& &` | `T&` |
| `T&& &&` | `T&&` |

记忆方法：

**只要组合中出现左值引用，折叠结果就是左值引用。**

### 为什么需要完美转发？

```cpp
void Process(int&)
{
    std::cout << "处理左值";
}

void Process(int&&)
{
    std::cout << "处理右值";
}
```

错误的转发：

```cpp
template<typename T>
void Wrapper(T&& Value)
{
    Process(Value);
}
```

```cpp
Wrapper(100);
```

输出：

```cpp
处理左值
```

因为函数内部有名字的 `Value` 是左值表达式。

正确方式：

```cpp
template<typename T>
void Wrapper(T&& Value)
{
    Process(std::forward<T>(Value));
}
```

```cpp
int A = 100;

Wrapper(A);   // 处理左值

Wrapper(100); // 处理右值
```

`std::forward` 利用类型推导和引用折叠，恢复调用者传入参数的值类别。[eel.is](https://eel.is/c%2B%2Bdraft/temp.deduct.call?utm_source=chatgpt.com)

### move 和 forward 的区别

| 对比项 | std::move | std::forward |
|---|---|---|
| 主要作用 | 转换为将亡值 | 保留原始值类别 |
| 传入左值 | 转换为将亡值 | 按推导类型保留左值 |
| 传入右值 | 保持右值语义 | 保留右值语义 |
| 常用场景 | 转移资源 | 模板参数转发 |
| UE 对应方法 | MoveTemp | Forward |

---

## 21. 什么是 RVO、NRVO？为什么返回局部对象不需要 move？★★★★

### RVO（返回值优化）

```cpp
Weapon CreateWeapon()
{
    return Weapon{};
}
```

C++17 开始，此类同类型纯右值返回可以直接构造最终结果对象，不需要中间的拷贝或移动。

### NRVO（具名返回值优化）

```cpp
Weapon CreateWeapon()
{
    Weapon Result;

    return Result;
}
```

编译器可以直接在调用者提供的结果存储空间中构造 `Result`。

```cpp
Weapon A = CreateWeapon();
```

可能只执行一次对象构造。

### 常见错误

```cpp
Weapon CreateWeapon()
{
    Weapon Result;

    return std::move(Result);
}
```

显式使用 `std::move` 会使这里不再满足通常的 NRVO 条件。

推荐：

```cpp
return Result;
```

如果编译器没有执行 NRVO，满足条件的局部变量通常也会优先尝试隐式移动。[eel.is](https://eel.is/c%2B%2Bdraft/class.copy.elision?utm_source=chatgpt.com)

### 为什么移动构造函数经常加 noexcept？

```cpp
Weapon(Weapon&& Other) noexcept;
```

当 `vector` 扩容时，如果移动构造可能抛出异常，同时又能够执行拷贝，标准库实现通常会优先拷贝，以便维持异常安全保证。[en.cppreference.com](https://en.cppreference.com/cpp/utility/move_if_noexcept?utm_source=chatgpt.com)

因此，在移动操作确实不会抛出异常时，建议正确标记 `noexcept`。

---

# 六、智能指针篇

## 22. unique_ptr、shared_ptr、weak_ptr 有什么区别？★★★★★

| 对比项 | unique_ptr | shared_ptr | weak_ptr |
|---|---|---|---|
| 中文 | 独占智能指针 | 共享智能指针 | 弱智能指针 |
| 所有权 | 独占 | 共享 | 不拥有 |
| 能否复制 | 不可以 | 可以 | 可以 |
| 能否移动 | 可以 | 可以 | 可以 |
| 增加强引用计数 | 无强引用计数 | 是 | 否 |
| 是否延长对象生命周期 | 是 | 是 | 否 |
| 常用场景 | 唯一所有者 | 多方拥有 | 观察对象 |

### unique_ptr

```cpp
auto Skill = std::make_unique<Weapon>();

// auto B = Skill; // 编译错误

auto B = std::move(Skill);
```

移动之后：

```cpp
Skill == nullptr;
```

适合具有明确唯一所有者的对象。

### shared_ptr

```cpp
auto A = std::make_shared<Weapon>();

auto B = A;

auto C = B;
```

此时：

```cpp
A.use_count(); // 3
```

### weak_ptr

```cpp
std::weak_ptr<Weapon> WeakWeapon = A;

if (auto WeaponPtr = WeakWeapon.lock())
{
    // 成功获得临时共享所有权
}
```

`lock()` 会尝试安全地获取强引用。对象已经销毁时返回空的 `shared_ptr`。[en.cppreference.com](https://en.cppreference.com/cpp/memory/weak_ptr/lock?utm_source=chatgpt.com)

---

## 23. shared_ptr 的底层原理是什么？★★★★★

主流实现中的 `shared_ptr` 通常包含两个指针。

```cpp
// 简化结构

template<typename T>
class SharedPtr
{
    T* ObjectPtr;               // 对象地址

    ControlBlock* Controller;   // 控制块地址
};
```

控制块通常包含：

```cpp
struct ControlBlock
{
    // 强引用计数
    std::atomic<long> StrongCount;

    // 弱引用相关计数
    std::atomic<long> WeakCount;

    // 删除器、分配器等信息
};
```

### 内存关系

```mermaid
flowchart TD
    A["shared_ptr A"] --> D["Weapon 对象"]
    B["shared_ptr B"] --> D
    A --> E["控制块"]
    B --> E
    C["weak_ptr C"] --> E
    E --> F["强引用数 = 2"]
    E --> G["弱引用相关计数"]
    E --> H["删除器与分配信息"]
```

### 生命周期

```cpp
auto A = std::make_shared<Weapon>();

auto B = A;

std::weak_ptr<Weapon> C = A;
```

| 操作 | 强引用数量 | 对象状态 | 控制块状态 |
|---|---:|---|---|
| 创建 A | 1 | 存活 | 存活 |
| B = A | 2 | 存活 | 存活 |
| C = A | 2 | 存活 | 存活 |
| A.reset() | 1 | 存活 | 存活 |
| B.reset() | 0 | 已析构 | 存活 |
| C.reset() | 0 | 已析构 | 可释放 |

核心知识点：

**强引用归零时销毁被管理对象，控制块需要等待相关弱引用也释放后才能回收。**

### make_shared 和直接 new 有什么区别？

```cpp
auto A = std::make_shared<Weapon>();
```

通常能够将对象和控制块合并为一次内存分配。

```cpp
std::shared_ptr<Weapon> B(new Weapon());
```

通常需要分别分配对象和控制块。

| 对比 | make_shared | shared_ptr(new T) |
|---|---|---|
| 常见分配次数 | 1 次 | 2 次 |
| 缓存局部性 | 通常较好 | 相对分散 |
| 自定义删除器 | 不直接支持 | 支持 |
| 弱引用长期存在 | 可能延迟整块内存释放 | 对象存储通常可先释放 |

### 面试追问：下面的代码有什么问题？

```cpp
Weapon* Raw = new Weapon();

std::shared_ptr<Weapon> A(Raw);

std::shared_ptr<Weapon> B(Raw);
```

两个智能指针分别创建了独立的控制块。

最终可能导致重复释放。

正确方式：

```cpp
auto A = std::make_shared<Weapon>();

auto B = A;
```

---

## 24. shared_ptr 为什么会发生循环引用？怎么解决？★★★★★

```cpp
class B;

class A
{
public:
    std::shared_ptr<B> PtrB;
};

class B
{
public:
    std::shared_ptr<A> PtrA;
};
```

```cpp
auto ObjA = std::make_shared<A>();

auto ObjB = std::make_shared<B>();

ObjA->PtrB = ObjB;

ObjB->PtrA = ObjA;
```

关系如下：

```mermaid
flowchart LR
    A["外部 ObjA"] --> B["对象 A"]
    C["外部 ObjB"] --> D["对象 B"]
    B -->|强引用| D
    D -->|强引用| B
```

函数结束后，外部智能指针释放。

但是：

- 对象 A 仍然被 B 强引用。
- 对象 B 仍然被 A 强引用。
- 双方强引用计数都无法归零。

### 解决方法

将没有所有权的一方改为弱引用。

```cpp
class B
{
public:
    std::weak_ptr<A> PtrA;
};
```

```mermaid
flowchart LR
    A["对象 A"] -->|强引用| B["对象 B"]
    B -.弱引用.-> A
```

### 游戏开发中的应用

例如：

- 管理器拥有技能实例。
- 技能实例需要访问管理器。
- 父节点拥有子节点。
- 子节点记录父节点。
- UI 观察业务数据。
- 延迟回调观察目标对象。

这些场景都需要明确谁负责拥有资源，谁只是访问资源。

---

## 25. shared_ptr 是线程安全的吗？★★★★★

这个问题需要从三个层面回答。

### ① 控制块的引用计数

不同的 `shared_ptr` 实例共享同一个控制块，可以在不同线程中分别执行拷贝、销毁等操作。

### ② shared_ptr 变量本身

多个线程同时读写同一个 `shared_ptr` 变量，需要同步。

```cpp
std::shared_ptr<Weapon> Ptr;
```

```cpp
// 线程 A
Ptr.reset();

// 线程 B
auto Copy = Ptr;
```

这里可能产生数据竞争。

C++20 可以使用：

```cpp
std::atomic<std::shared_ptr<Weapon>> Ptr;
```

### ③ 指向的对象

```cpp
auto Player = std::make_shared<Character>();
```

```cpp
// 线程 A
Player->HP -= 10;

// 线程 B
Player->HP -= 20;
```

即使智能指针的引用计数安全，`HP` 仍然可能发生数据竞争。

共享所有权与对象内部的数据同步属于两个独立问题。[eel.is](https://eel.is/c%2B%2Bdraft/util.smartptr.shared?utm_source=chatgpt.com)

### 面试标准回答

> shared_ptr 的共享控制块提供线程安全的引用计数操作。不同智能指针实例可以并发管理同一资源，但同一个智能指针变量的并发修改需要同步，被管理对象的线程安全也需要单独保证。

---

## 26. UE 的智能指针和 C++ 智能指针有什么区别？★★★★★

这是 UE 客户端岗位非常重要的专项题。

UE 有两套需要区分的对象管理体系。

### 普通 C++ 对象

| 标准 C++ | UE | 用途 |
|---|---|---|
| `std::unique_ptr` | `TUniquePtr` | 独占资源 |
| `std::shared_ptr` | `TSharedPtr` | 共享资源 |
| `std::weak_ptr` | `TWeakPtr` | 弱引用 |
| 无直接对应类型 | `TSharedRef` | 非空共享引用 |
| `std::make_shared` | `MakeShared` | 创建共享对象 |

```cpp
struct FDamageData
{
    float Damage = 100.f;
};

TSharedPtr<FDamageData> Data =
    MakeShared<FDamageData>();
```

### UObject 对象

| 类型 | 作用 | 是否阻止正常 GC 回收 |
|---|---|---|
| `TObjectPtr` | UObject 成员引用 | 在有效反射引用链中可以 |
| `TWeakObjectPtr` | 弱对象引用 | 否 |
| `TSoftObjectPtr` | 软对象引用、资源路径 | 否 |
| `TSoftClassPtr` | 软类引用 | 否 |
| `TStrongObjectPtr` | 强持有 UObject | 是 |
| 普通裸指针 | 临时访问对象 | 单独使用通常不能 |

### 正确示例

```cpp
// GC 能追踪到的成员引用
UPROPERTY()
TObjectPtr<ACharacter> OwnerCharacter;

// 临时攻击目标
TWeakObjectPtr<AActor> AttackTarget;

// 技能动画资源路径
UPROPERTY(EditDefaultsOnly)
TSoftObjectPtr<UAnimMontage> AttackMontage;
```

### 错误示例

```cpp
// 错误的资源管理方式
TSharedPtr<AActor> ActorPtr;
```

UE 的普通共享智能指针与 `UObject` 的 GC 体系不兼容，不应使用 `TSharedPtr` 接管 `UObject` 的生命周期。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 高频追问：GC 如何处理循环引用？

引用计数机制可能无法自动处理强引用环。

UE 的 UObject GC 主要通过可达性分析判断对象是否还被有效引用。

```mermaid
flowchart TD
    R["GC Root 根集合"] --> A["角色对象"]
    A --> B["技能组件"]
    B --> C["技能配置"]

    D["对象 D"] --> E["对象 E"]
    E --> D
```

上图中：

- A、B、C 可以从根集合到达，因此保持存活。
- D、E 虽然相互引用，但如果没有其他保活机制且无法从根集合到达，就可以被 GC 回收。

另外，强引用也不能保证 Actor 永远不会被显式 `Destroy()`。

---

# 七、STL 容器篇

## 27. vector 的底层原理是什么？如何扩容？★★★★★

`std::vector` 是动态连续数组。

典型实现：

```cpp
template<typename T>
class Vector
{
private:
    T* Begin;       // 元素起始地址

    T* End;         // 已构造元素末尾

    T* CapacityEnd; // 已申请内存末尾
};
```

通常可以通过指针差计算：

```cpp
Size = End - Begin;

Capacity = CapacityEnd - Begin;
```

### size 和 capacity 的区别

```cpp
std::vector<int> Numbers;

Numbers.reserve(10);

Numbers.push_back(100);

Numbers.push_back(200);
```

此时：

```cpp
Numbers.size();     // 2

Numbers.capacity(); // 至少为 10
```

| 存储位置 | 0 | 1 | 2 | 3 | 4 | ... | 9 |
|---|---|---|---|---|---|---|---|
| 内容 | 100 | 200 | 未使用 | 未使用 | 未使用 | ... | 未使用 |

### 扩容过程

假设原容量为 4，当前已存储 4 个元素。

继续插入第 5 个元素。

```mermaid
flowchart TD
    A["原容量 4，元素数量 4"] --> B["执行 push_back"]
    B --> C["检测容量不足"]
    C --> D["申请更大的连续内存"]
    D --> E["构造新增元素并搬迁旧元素"]
    E --> F["销毁旧空间中的元素"]
    F --> G["释放旧内存"]
    G --> H["更新内部指针"]
```

旧元素可能通过移动构造、拷贝构造或等价的底层优化完成搬迁。

### 高频追问：vector 每次扩容多少倍？

C++ 标准没有规定必须为 1.5 倍或 2 倍。

不同标准库实现和版本可能采用不同增长策略，常见的是几何增长。

### 为什么通常采用几何增长？

如果每次只增加一个元素的容量，连续插入 N 个元素可能需要搬迁：

\[
1+2+3+\cdots+(N-1)
=\frac{N(N-1)}{2}
\]

整体复杂度为：

\[
O(N^2)
\]

假设使用倍增策略，累计搬迁量大致为：

\[
1+2+4+8+\cdots < 2N
\]

因此尾部插入具有均摊 \(O(1)\) 的复杂度。

---

## 28. reserve、resize、push_back、emplace_back 有什么区别？★★★★★

### reserve

```cpp
std::vector<int> V;

V.reserve(100);
```

- 提前申请能够容纳至少 100 个元素的空间。
- 不改变现有元素数量。
- 不会构造 100 个新元素。

```cpp
V[0] = 100; // 错误，此时 size 仍然为 0
```

### resize

```cpp
V.resize(100);
```

- 将元素数量调整为 100。
- 扩大时创建新增元素。
- 缩小时销毁多余元素。

### push_back

```cpp
V.push_back(100);
```

向尾部插入一个元素。

### emplace_back

```cpp
class Monster
{
public:
    Monster(int HP, float Speed)
    {
    }
};

std::vector<Monster> Monsters;

Monsters.emplace_back(100, 3.5f);
```

直接使用参数在容器内构造对象。

对比：

```cpp
Monsters.push_back(Monster(100, 3.5f));
```

后者通常会先创建临时对象，再移动到容器中，实际也可能被优化。

### UE 对应方法

| C++ vector | UE TArray |
|---|---|
| `size()` | `Num()` |
| `capacity()` | `Max()` |
| `reserve()` | `Reserve()` |
| `resize()` | `SetNum()` |
| `push_back()` | `Add()` |
| `emplace_back()` | `Emplace()` |
| `clear()` | `Reset()` 的常见使用方式 |
| `erase()` | `RemoveAt()` |

`emplace_back` 仍可能触发扩容，因此它不能消除旧元素搬迁的开销。

---

## 29. 什么是迭代器失效？为什么 vector 扩容会导致崩溃？★★★★★

```cpp
std::vector<int> V;

V.push_back(100);

int* Ptr = &V[0];

V.push_back(200);

// 如果发生扩容，Ptr 就已经失效
std::cout << *Ptr;
```

原因是发生重新分配后，原来的元素存储空间已经被释放。

### vector 失效规则

| 操作 | 失效范围 |
|---|---|
| push_back 发生扩容 | 所有原有指针、引用、迭代器 |
| push_back 未扩容 | 原 end() 失效，已有元素引用通常仍有效 |
| insert 未扩容 | 插入位置及其之后 |
| erase | 删除位置及其之后 |
| clear | 所有元素 |
| reserve 发生重新分配 | 所有原有元素引用等 |

这些规则在容器相关标准条款中有明确规定。[eel.is](https://eel.is/c%2B%2Bdraft/vector.modifiers?utm_source=chatgpt.com)

### 经典面试题：遍历过程中删除元素

错误写法：

```cpp
for (auto It = V.begin(); It != V.end(); ++It)
{
    if (*It == 0)
    {
        V.erase(It);

        // It 已经失效
    }
}
```

正确写法：

```cpp
for (auto It = V.begin(); It != V.end();)
{
    if (*It == 0)
    {
        // 获取删除后的下一个有效迭代器
        It = V.erase(It);
    }
    else
    {
        ++It;
    }
}
```

C++20 可以直接使用：

```cpp
std::erase_if(V, [](int Value)
{
    return Value == 0;
});
```

### UE 中的真实场景

```cpp
TArray<FDamageData> DamageList;

DamageList.AddDefaulted();

FDamageData* Current = &DamageList[0];

DamageList.AddDefaulted();

// 如果发生重新分配，Current 可能已经失效
Current->Damage = 100.f;
```

解决方式包括：

- 提前 `Reserve`。
- 使用索引并在需要时重新获取元素。
- 将添加操作延迟至遍历结束。
- 使用具有稳定身份的对象 ID 或句柄。

需要注意，索引只能解决部分地址失效问题。删除、插入、排序后，同一个索引也可能对应另一个对象。

---

## 30. vector 和 list 有什么区别？为什么游戏开发更常使用数组？★★★★★

| 对比项 | vector | list |
|---|---|---|
| 底层结构 | 连续数组 | 双向链表 |
| 随机访问 | O(1) | O(N) |
| 尾部插入 | 均摊 O(1) | O(1) |
| 已知位置中间插入 | O(N) | O(1) |
| 已知位置删除 | O(N) | O(1) |
| 缓存命中率 | 通常较高 | 通常较低 |
| 额外内存 | 预留容量 | 前后节点指针等 |
| 元素地址稳定性 | 较低 | 较高 |

### 为什么 list 删除是 O(1)，游戏中还经常选择 vector？

因为真实 CPU 性能不只取决于时间复杂度。

CPU 在读取内存时，通常会以 Cache Line（缓存行）为单位加载数据，常见缓存行大小为 64 字节。

假设一个怪物的数据占用 16 字节。

一个缓存行就可能包含 4 个连续怪物的数据。

```mermaid
flowchart TD
    A["CPU 请求第一个怪物数据"] --> B["加载一个 64 字节缓存行"]
    B --> C["怪物 1"]
    B --> D["怪物 2"]
    B --> E["怪物 3"]
    B --> F["怪物 4"]
```

顺序处理时，后续数据可能已经在缓存中。

链表节点可能分散在不同内存区域。

```mermaid
flowchart TD
    A["节点 1"] --> B["读取 Next 指针"]
    B --> C["访问其他内存区域的节点 2"]
    C --> D["读取 Next 指针"]
    D --> E["访问其他内存区域的节点 3"]
```

可能产生更多 Cache Miss（缓存未命中），并形成依赖前一次读取结果的访存过程。

### UE 中如何快速删除数组元素？

当元素顺序不重要时，可以使用：

```cpp
Monsters.RemoveAtSwap(Index);
```

假设当前元素为：

| 下标 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 删除前 | A | B | C | D | E |
| 删除 B 后 | A | E | C | D | — |

将末尾元素移动到被删除的位置，避免后续所有元素整体前移。

不考虑可能发生的缩容时，单个元素删除可以做到常数级搬迁开销，但不会保持原始顺序。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TArray/RemoveAtSwap?lang=en-US\&utm_source=chatgpt.com)

---

## 31. map 和 unordered_map 的底层原理有什么区别？★★★★★

| 对比项 | map | unordered_map |
|---|---|---|
| 底层实现 | 通常为红黑树 | 哈希表 |
| 查找复杂度 | O(log N) | 平均 O(1) |
| 最坏查找复杂度 | O(log N) | O(N) |
| 元素有序 | 是 | 否 |
| 范围查找 | 适合 | 不适合 |
| 哈希计算 | 不需要 | 需要 |
| 主要问题 | 节点分配、树遍历 | 哈希冲突、扩容 |

### map：红黑树

```mermaid
flowchart TD
    A["20 黑"] --> B["10 黑"]
    A --> C["30 黑"]
    B --> D["5 红"]
    B --> E["15 红"]
    C --> F["25 红"]
    C --> G["40 红"]
```

红黑树通过颜色规则、旋转和重新着色保持相对平衡，使查找、插入和删除维持对数复杂度。

### unordered_map：哈希表

```cpp
std::unordered_map<int, SkillData> SkillMap;
```

查找：

```cpp
auto It = SkillMap.find(1001);
```

典型过程：

1. 调用哈希函数计算 Key 的哈希值。
2. 将哈希值映射到对应的桶（Bucket）。
3. 在桶中比较实际 Key。
4. 找到对应的 Value。

### 什么是哈希冲突？

假设示意使用：

```cpp
Bucket = Key % 10;
```

那么：

```cpp
1001 % 10 == 1;
1011 % 10 == 1;
1021 % 10 == 1;
```

三个 Key 被映射到同一个位置。

常见解决方式：

- 链地址法（Separate Chaining）。
- 开放寻址法（Open Addressing）。

### 什么是负载因子？

\[
LoadFactor=\frac{元素数量}{桶数量}
\]

负载因子过高时，冲突概率可能增加，从而触发 Rehash（重新哈希）。

重新哈希会重新组织桶，并使 `unordered_map` 的迭代器失效，但通常不会使已有元素的引用和指针失效。[en.cppreference.com](https://en.cppreference.com/cpp/container/unordered_map?utm_source=chatgpt.com)

### 面试陷阱

```cpp
std::unordered_map<int, int> SkillMap;

int Damage = SkillMap[1001];
```

如果找不到 1001，会插入一个默认值。

只查询时建议：

```cpp
auto It = SkillMap.find(1001);

if (It != SkillMap.end())
{
    int Damage = It->second;
}
```

UE 中：

```cpp
if (const FSkillData* Data = SkillMap.Find(1001))
{
    // 使用技能配置
}
```

UE 的 `TMap` 通常基于哈希机制，但其内存布局、扩容和失效规则不能完全照搬 `std::unordered_map`。

---

# 八、函数指针、Lambda 和模板篇

## 32. 函数指针和成员函数指针有什么区别？★★★★★

### 普通函数指针

```cpp
float CalculateDamage(float Attack, float Defense)
{
    return Attack - Defense;
}
```

声明：

```cpp
using DamageFunc = float(*)(float, float);

DamageFunc Func = &CalculateDamage;

float Result = Func(100, 30);
```

### 成员函数指针

```cpp
class Character
{
public:
    void Attack(int Damage)
    {
        std::cout << Damage;
    }
};
```

```cpp
using AttackFunc = void(Character::*)(int);

AttackFunc Func = &Character::Attack;

Character Player;

// 通过对象调用
(Player.*Func)(100);

// 通过指针调用
Character* Ptr = &Player;

(Ptr->*Func)(200);
```

现代写法：

```cpp
std::invoke(Func, Player, 100);
```

### 为什么成员函数指针需要对象？

非静态成员函数调用需要隐式的 `this`。

```cpp
Player.Attack(100);
```

可以抽象理解为：

```cpp
Attack(&Player, 100);
```

成员函数指针在复杂继承关系下，还可能需要保存 `this` 调整信息或虚函数槽位信息，因此其大小不一定等于普通函数指针。

### UE 中的应用

```cpp
GetWorldTimerManager().SetTimer(
    TimerHandle,
    this,
    &AMyCharacter::Attack,
    1.0f,
    false
);
```

TimerManager 保存了回调所需的对象与函数绑定信息，在定时器到期后执行。

---

## 33. Lambda 表达式的底层原理是什么？★★★★★

```cpp
int Damage = 100;

auto Func = [Damage](int Defense)
{
    return Damage - Defense;
};
```

编译器会生成一个匿名的闭包类型（Closure Type）。

可以近似理解为：

```cpp
class AnonymousLambda
{
private:
    int Damage;

public:
    AnonymousLambda(int InDamage)
        : Damage(InDamage)
    {
    }

    int operator()(int Defense) const
    {
        return Damage - Defense;
    }
};
```

### 常用捕获方式

| 写法 | 含义 |
|---|---|
| `[]` | 不捕获局部变量 |
| `[A]` | 按值捕获 A |
| `[&A]` | 按引用捕获 A |
| `[=]` | 默认按值捕获需要的局部变量 |
| `[&]` | 默认按引用捕获需要的局部变量 |
| `[this]` | 捕获当前对象指针 |
| `[*this]` | C++17，捕获当前对象副本 |
| `[A = std::move(A)]` | 移动捕获 |

### 面试追问：为什么异步回调中使用 Lambda 容易崩溃？

```cpp
void StartTask()
{
    int Damage = 100;

    RegisterCallback([&]()
    {
        std::cout << Damage;
    });
}
```

如果回调被保存并在 `StartTask` 返回后执行，`Damage` 已经销毁。

Lambda 中的引用就会悬空。

正确做法：

```cpp
RegisterCallback([Damage]()
{
    std::cout << Damage;
});
```

### UE 中更危险的问题

```cpp
RegisterCallback([this]()
{
    PlayAttackMontage();
});
```

如果角色已经销毁，回调执行时就可能访问无效对象。

更安全的游戏线程回调：

```cpp
TWeakObjectPtr<AMyCharacter> WeakThis(this);

RegisterCallback([WeakThis]()
{
    if (AMyCharacter* Character = WeakThis.Get())
    {
        Character->PlayAttackMontage();
    }
});
```

如果回调运行在工作线程，还需要安排回到游戏线程，再访问要求游戏线程操作的 UObject 和动画系统。

**Lambda 按值捕获 `this`，复制的是指针，无法自动延长目标对象的生命周期。**

---

## 34. 模板的底层原理是什么？为什么模板通常写在头文件？★★★★

```cpp
template<typename T>
T MaxValue(T A, T B)
{
    return A > B ? A : B;
}
```

调用：

```cpp
MaxValue<int>(10, 20);

MaxValue<float>(1.5f, 2.5f);
```

编译器会根据具体类型进行模板实例化（Template Instantiation）。

可以近似理解为生成：

```cpp
int MaxValue(int A, int B)
{
    return A > B ? A : B;
}

float MaxValue(float A, float B)
{
    return A > B ? A : B;
}
```

### 为什么模板通常写在头文件？

普通函数在调用点知道声明即可。

模板隐式实例化时，编译器通常需要看到完整的模板定义，才能针对具体类型生成代码。

```cpp
// MaxValue.h

template<typename T>
T MaxValue(T A, T B);
```

如果定义单独放到 `.cpp` 文件中，并且没有为需要的类型显式实例化，就可能出现链接错误。

### 解决方法

- 将模板定义直接放在头文件。
- 使用 `.inl` 文件，并在头文件中包含。
- 在 `.cpp` 文件中为指定类型显式实例化。

```cpp
template int MaxValue<int>(int, int);
```

### 模板的优缺点

| 优点 | 缺点 |
|---|---|
| 类型安全 | 编译时间可能增加 |
| 减少重复代码 | 编译错误信息可能复杂 |
| 静态多态 | 可能造成代码体积增长 |
| 有利于编译优化 | 头文件依赖增加 |

UE 中的 `TArray`、`TMap`、`TSharedPtr` 都大量使用模板。

---

# 九、多线程与并发篇

## 35. 什么是线程安全、数据竞争和原子操作？★★★★★

```cpp
int Count = 0;
```

两个线程同时执行：

```cpp
Count++;
```

这个操作在逻辑上可以拆分为：

```cpp
int Temp = Count;

Temp = Temp + 1;

Count = Temp;
```

假设初始值为 0。

| 执行步骤 | 线程 A | 线程 B |
|---|---|---|
| 1 | 读取 Count = 0 | |
| 2 | | 读取 Count = 0 |
| 3 | 计算结果 1 | |
| 4 | | 计算结果 1 |
| 5 | 写入 1 | |
| 6 | | 写入 1 |

可能只得到 1。

严格来说，C++ 中对普通变量发生无同步的数据竞争属于未定义行为，因此实际结果也可能更加不可预测。[eel.is](https://eel.is/c%2B%2Bdraft/intro.races?utm_source=chatgpt.com)

### 解决方案一：互斥锁

```cpp
std::mutex Mutex;

int Count = 0;

void Add()
{
    std::lock_guard<std::mutex> Lock(Mutex);

    ++Count;
}
```

### 解决方案二：原子操作

```cpp
std::atomic<int> Count{0};

void Add()
{
    Count.fetch_add(1);
}
```

### atomic 和 mutex 的区别

| 对比项 | atomic | mutex |
|---|---|---|
| 保护范围 | 特定原子操作 | 一段临界区 |
| 适用场景 | 计数器、状态标志 | 复杂共享数据 |
| 是否阻塞 | 无锁实现通常不阻塞 | 可能阻塞线程 |
| 能否保护多个变量的不变量 | 通常不能直接保证 | 可以 |
| 性能 | 简单操作通常较好 | 与竞争程度有关 |

注意，`std::atomic<T>` 并不保证对所有类型都采用无锁实现。

### 高频陷阱

```cpp
std::atomic<int> HP{100};

if (HP.load() >= 80)
{
    HP.fetch_sub(80);
}
```

这段逻辑仍然可能有问题。

因为检查和扣除是两个独立操作，两个线程可能同时检查成功。

可以使用 CAS（Compare And Swap，比较并交换）。

```cpp
bool TryConsume(std::atomic<int>& Value, int Cost)
{
    if (Cost < 0)
    {
        return false;
    }

    int OldValue = Value.load();

    while (OldValue >= Cost)
    {
        if (Value.compare_exchange_weak(
                OldValue,
                OldValue - Cost))
        {
            return true;
        }

        // 失败时，OldValue 会更新为观察到的当前值
        // 下一轮重新判断资源是否足够
    }

    return false;
}
```

游戏中涉及多个状态关联修改的战斗逻辑，通常可以优先考虑单线程提交或使用锁保护完整事务。

---

## 36. 什么是死锁？如何避免死锁？★★★★★

死锁（Deadlock）是多个线程互相等待对方持有的资源，导致无法继续执行。

```cpp
std::mutex MutexA;
std::mutex MutexB;
```

线程 A：

```cpp
void ThreadA()
{
    std::lock_guard<std::mutex> LockA(MutexA);

    std::lock_guard<std::mutex> LockB(MutexB);
}
```

线程 B：

```cpp
void ThreadB()
{
    std::lock_guard<std::mutex> LockB(MutexB);

    std::lock_guard<std::mutex> LockA(MutexA);
}
```

可能产生以下关系：

```mermaid
flowchart TD
    A["线程 A"] -->|持有| B["锁 A"]
    B -->|线程 B 等待| C["线程 B"]
    C -->|持有| D["锁 B"]
    D -->|线程 A 等待| A
```

### 死锁产生的四个必要条件

| 条件 | 含义 |
|---|---|
| 互斥 | 资源同一时间只能被一个线程独占 |
| 请求与保持 | 持有资源时继续申请其他资源 |
| 不可抢占 | 已拥有的资源不能被随意强制剥夺 |
| 循环等待 | 多个线程形成等待环 |

### 解决方法

#### 方法一：统一加锁顺序

所有线程都按照 A → B 的顺序申请锁。

#### 方法二：使用 scoped_lock

```cpp
void Update()
{
    std::scoped_lock Lock(MutexA, MutexB);

    // 同时持有两把锁
}
```

C++17 的 `std::scoped_lock` 支持一次管理多个互斥量，并使用避免死锁的加锁算法。[en.cppreference.com](https://en.cppreference.com/cpp/thread/scoped_lock?utm_source=chatgpt.com)

#### 方法三：缩小锁的作用范围

尽量避免：

- 持锁执行耗时操作。
- 持锁等待其他线程完成。
- 持锁调用未知回调。
- 持锁进行同步资源加载。

### UE 中的典型死锁

- Game Thread（游戏线程）等待工作线程返回结果。
- 工作线程又等待游戏线程执行某个任务。
- 两个线程互相等待。

因此异步系统通常应采用任务依赖、消息队列或异步回调组织执行流程。

---

## 37. 什么是内存序？volatile 可以保证线程安全吗？★★★★

### volatile

```cpp
volatile bool IsReady = false;
```

`volatile` 主要用于具有特殊访问语义的对象，例如部分硬件寄存器访问。

它不能保证：

- 操作的原子性。
- 线程间的同步关系。
- 共享数据的正确发布。
- 复合操作的线程安全。

### 常用内存序

| 内存序 | 中文含义 | 常用场景 |
|---|---|---|
| `memory_order_relaxed` | 宽松顺序 | 单纯原子统计 |
| `memory_order_acquire` | 获取语义 | 读取已发布的数据 |
| `memory_order_release` | 释放语义 | 发布之前写入的数据 |
| `memory_order_acq_rel` | 获取与释放 | 原子读改写操作 |
| `memory_order_seq_cst` | 顺序一致性 | 默认原子操作 |

### 经典生产者消费者场景

```cpp
int Damage = 0;

std::atomic<bool> Ready{false};
```

生产线程：

```cpp
void WorkerThread()
{
    // 先写入数据
    Damage = 100;

    // 发布数据
    Ready.store(
        true,
        std::memory_order_release
    );
}
```

消费线程：

```cpp
void GameThread()
{
    if (Ready.load(std::memory_order_acquire))
    {
        // 可以观察到发布之前对 Damage 的写入
        std::cout << Damage;
    }
}
```

在这个一次性发布场景中，获取操作读取到对应释放操作写入的值后，可以建立 Happens-Before（先发生）关系。[en.cppreference.com](https://en.cppreference.com/cpp/atomic/memory_order?utm_source=chatgpt.com)

```mermaid
sequenceDiagram
    participant W as 工作线程
    participant A as 原子变量 Ready
    participant G as 游戏线程
    W->>W: 写入 Damage = 100
    W->>A: Release 写入 true
    G->>A: Acquire 读取状态
    A-->>G: 返回 true
    G->>G: 安全读取 Damage
```

如果生产线程后续继续修改 `Damage`，则需要额外的同步机制。

---

# 十、编译原理篇

## 38. C++ 从源代码到可执行程序经历了什么？★★★★

```mermaid
flowchart TD
    A["C++ 源文件 .cpp"] --> B["预处理 Preprocessing"]
    B --> C["编译 Compilation"]
    C --> D["汇编 Assembly"]
    D --> E["目标文件 .obj / .o"]
    E --> F["链接 Linking"]
    F --> G["可执行文件或动态库"]
```

| 阶段 | 主要工作 |
|---|---|
| 预处理 | 展开 include、宏替换、条件编译 |
| 编译 | 语法检查、类型检查、中间表示与优化 |
| 汇编 | 生成机器码目标文件 |
| 链接 | 解析外部符号、地址重定位、合并目标文件 |

### 编译错误

```cpp
int A = UndefinedValue;
```

编译器不知道 `UndefinedValue` 是什么。

### 链接错误

```cpp
// 声明
void Attack();

int main()
{
    Attack();
}
```

如果没有提供 `Attack` 的定义，可能产生：

```text
LNK2019 unresolved external symbol
```

### UE 中常见链接错误原因

- `.h` 中声明函数，`.cpp` 中没有实现。
- 函数声明和定义不匹配。
- 缺少模块依赖。
- 缺少必要的模块导出宏。
- 模板实现不可见且没有显式实例化。
- 静态成员缺少需要的定义。

---

## 39. 前向声明和 include 有什么区别？★★★★★

### include

```cpp
#include "Weapon.h"
```

预处理阶段将对应头文件内容引入当前翻译单元。

### 前向声明

```cpp
class Weapon;
```

告诉编译器存在一个名为 `Weapon` 的类，但此时该类仍然是一个不完整类型。

### 可以使用前向声明的情况

```cpp
class Weapon;

class Character
{
private:
    Weapon* CurrentWeapon;

public:
    void SetWeapon(Weapon* NewWeapon);

    void EquipWeapon(Weapon& NewWeapon);
};
```

编译器知道如何处理指针和引用，无需知道完整的 `Weapon` 对象布局。

### 必须知道完整类型的情况

```cpp
class Weapon;

class Character
{
    Weapon CurrentWeapon; // 错误
};
```

因为编译器需要计算 `Character` 的完整大小。

| 操作 | 仅前向声明通常是否足够 |
|---|---|
| 创建对象指针 | 可以 |
| 声明引用参数 | 可以 |
| 声明按值参数的函数 | 可以 |
| 定义按值成员对象 | 不可以 |
| 访问成员函数 | 不可以 |
| sizeof | 不可以 |
| 继承该类型 | 不可以 |

### UE 中的使用方式

```cpp
// MyCharacter.h

#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "MyCharacter.generated.h"

class UWeaponComponent;

UCLASS()
class AMyCharacter : public ACharacter
{
    GENERATED_BODY()

private:
    UPROPERTY()
    TObjectPtr<UWeaponComponent> WeaponComponent;
};
```

在 `.cpp` 中包含完整定义。

```cpp
#include "MyCharacter.h"
#include "WeaponComponent.h"
```

主要收益：

- 减少头文件依赖。
- 减少编译时间。
- 降低循环包含的风险。
- 减少修改头文件引发的大范围重新编译。

---

# 十一、游戏客户端性能优化篇

## 40. 什么是 CPU Cache？如何通过数据布局优化性能？★★★★★

CPU 执行速度通常远高于主内存访问速度，因此 CPU 使用多级缓存。

| 层级 | 名称 | 特点 |
|---|---|---|
| Register | 寄存器 | 容量很小，访问极快 |
| L1 Cache | 一级缓存 | 容量较小，速度快 |
| L2 Cache | 二级缓存 | 容量更大 |
| L3 Cache | 三级缓存 | 通常在多个核心间共享 |
| RAM | 主内存 | 容量大，访问延迟较高 |

### 时间局部性

最近使用过的数据，很可能马上再次使用。

### 空间局部性

访问某个地址后，接下来很可能访问附近地址。

### AoS 和 SoA

这是大型游戏性能优化中非常重要的知识点。

#### AoS（Array of Structures，结构体数组）

```cpp
struct Monster
{
    float X;
    float Y;
    float Z;

    float HP;

    int SkillID;

    int State;
};

std::vector<Monster> Monsters;
```

如果只需要更新位置：

```cpp
for (Monster& M : Monsters)
{
    M.X += 1.f;
}
```

CPU 加载缓存行时，还可能将 HP、SkillID、State 等暂时不需要的数据一起加载。

#### SoA（Structure of Arrays，数组结构）

```cpp
struct MonsterData
{
    std::vector<float> X;

    std::vector<float> Y;

    std::vector<float> Z;

    std::vector<float> HP;

    std::vector<int> SkillID;

    std::vector<int> State;
};
```

更新位置：

```cpp
for (float& PositionX : Data.X)
{
    PositionX += 1.f;
}
```

### 内存布局对比

| AoS | 数据排列 |
|---|---|
| 怪物 1 | X、Y、Z、HP、SkillID、State |
| 怪物 2 | X、Y、Z、HP、SkillID、State |
| 怪物 3 | X、Y、Z、HP、SkillID、State |

| SoA | 数据排列 |
|---|---|
| X 数组 | X1、X2、X3…… |
| Y 数组 | Y1、Y2、Y3…… |
| HP 数组 | HP1、HP2、HP3…… |

### SoA 的优势

- 提高特定批处理场景下的缓存利用率。
- 减少无关数据加载。
- 有利于 SIMD 向量化。
- 有利于批量处理和任务拆分。

如果每次处理都需要读取单个对象的大部分字段，AoS 也可能更合适。

### UE 中的实际应用

对于上万只怪物同屏，可以考虑：

- 热数据与冷数据分离。
- 位置、速度、状态等数据批量存储。
- 避免每个怪物都独立执行复杂 Tick。
- 批量执行 AI 和移动计算。
- 降低大量 UObject 的管理开销。
- 结合 Mass Entity 等数据导向架构。

---

## 41. 什么是内存碎片？对象池怎么实现？★★★★★

### 内部碎片（Internal Fragmentation）

申请了 20 字节，分配器实际提供了 32 字节。

剩余的 12 字节属于内部浪费。

### 外部碎片（External Fragmentation）

| 内存块 | 状态 |
|---|---|
| 20 MB | 空闲 |
| 10 MB | 已使用 |
| 30 MB | 空闲 |
| 10 MB | 已使用 |
| 20 MB | 空闲 |

总空闲空间为 70 MB。

在必须从这个内存区域找到单块连续空间的前提下，申请 50 MB 仍然可能失败。

### 对象池（Object Pool）

提前创建或分配一定数量的对象，使用时取出，使用结束后归还复用。

```mermaid
flowchart TD
    A["初始化对象池"] --> B["空闲对象集合"]
    B --> C["申请对象"]
    C --> D["初始化业务状态"]
    D --> E["参与游戏逻辑"]
    E --> F["结束使用"]
    F --> G["清理状态和外部绑定"]
    G --> B
```

### 简化实现

```cpp
class BulletPool
{
private:
    // 负责拥有所有子弹对象
    std::vector<std::unique_ptr<Bullet>> Storage;

    // 记录当前空闲的对象
    std::vector<Bullet*> FreeList;

public:
    void Init(int Count)
    {
        Storage.reserve(Count);

        FreeList.reserve(Count);

        for (int i = 0; i < Count; ++i)
        {
            auto Obj = std::make_unique<Bullet>();

            FreeList.push_back(Obj.get());

            Storage.push_back(std::move(Obj));
        }
    }

    Bullet* Acquire()
    {
        if (FreeList.empty())
        {
            return nullptr;
        }

        Bullet* Obj = FreeList.back();

        FreeList.pop_back();

        Obj->Activate();

        return Obj;
    }

    void Release(Bullet* Obj)
    {
        if (Obj == nullptr)
        {
            return;
        }

        Obj->Reset();

        FreeList.push_back(Obj);
    }
};
```

这个简化实现假设单线程使用、对象只归还一次且属于当前池。商业项目还需要增加归属检查、重复归还检测和过期句柄管理。

### UE 中哪些对象适合池化？

- 子弹和投射物。
- 高频产生的伤害飘字。
- 短生命周期战斗特效。
- 高频创建的 UI 列表项。
- 部分召唤物和临时战斗对象。
- 高频申请的计算数据缓冲区。

### 面试官容易继续追问

**对象池归还对象时需要清理哪些状态？**

| 系统 | 需要清理的内容 |
|---|---|
| Transform | 位置、旋转、缩放 |
| Actor | 隐藏、Tick 状态 |
| Collision | 碰撞开关、碰撞响应 |
| Movement | 速度、加速度 |
| Animation | Montage、动画状态 |
| Timer | 定时器 |
| Delegate | 委托和事件绑定 |
| GAS | 临时效果、标签、技能状态 |
| Resource | 临时资源引用 |
| Async | 异步回调和任务标记 |
| Network | 网络复制状态和归属关系 |

对象池还会增加常驻内存占用和生命周期管理复杂度，应当根据性能分析结果决定是否使用。

---

# 十二、C++ 高频代码判断题

下面这些题建议做到看到代码就能判断结果，并解释原因。

## 第 1 题：输出什么？

```cpp
int A = 10;

int& B = A;

int C = 20;

B = C;

std::cout << A;
```

**答案：20。**

`B` 始终引用 `A`，对 `B` 赋值会修改 `A`。

---

## 第 2 题：下面代码有什么问题？

```cpp
int& GetValue()
{
    int Value = 100;

    return Value;
}
```

**答案：返回局部变量引用，产生悬空引用。**

正确写法：

```cpp
int GetValue()
{
    return 100;
}
```

---

## 第 3 题：sizeof 等于多少？

```cpp
class A
{
};

class B
{
    virtual void Test() {}
};
```

在常见的 64 位实现中：

```cpp
sizeof(A); // 通常为 1

sizeof(B); // 通常为 8
```

完整的空类对象需要具有非零大小，虚函数类通常包含虚表指针。

---

## 第 4 题：执行哪个函数？

```cpp
class Base
{
public:
    virtual void Test()
    {
        std::cout << "Base";
    }
};

class Derived : public Base
{
public:
    void Test() override
    {
        std::cout << "Derived";
    }
};

Derived D;

Base* A = &D;

Base B = D;

A->Test();

B.Test();
```

**答案：**

```text
Derived
Base
```

第一次使用动态多态，第二次发生对象切片。

---

## 第 5 题：下面发生了几次移动？

```cpp
std::string A = "Hello";

std::move(A);
```

**答案：0 次。**

这里只执行了值类别转换，没有任何对象接管资源。

---

## 第 6 题：下面代码安全吗？

```cpp
std::vector<int> V;

V.reserve(10);

V[0] = 100;
```

**答案：不安全。**

`reserve` 只预留容量，并没有创建元素，当前 `size()` 仍然为 0。

---

## 第 7 题：下面代码会调用哪个重载？

```cpp
void Test(int&)
{
    std::cout << "L";
}

void Test(int&&)
{
    std::cout << "R";
}

int&& A = 100;

Test(A);

Test(std::move(A));
```

**答案：LR。**

有名字的右值引用变量作为表达式使用时是左值。

---

## 第 8 题：下面代码是否存在线程安全问题？

```cpp
std::atomic<int> Count{0};

Count = Count + 1;
```

**答案：存在并发丢失更新的风险。**

读取和写入分别具有原子性，但是整个读取、计算、写回过程没有组成一个不可分割的操作。

应使用：

```cpp
Count.fetch_add(1);

// 或
++Count;
```

---

# 十三、中高级 UE 客户端面试重点追问

以下问题更能区分是否真正理解底层原理。

| 面试题 | 考察知识点 |
|---|---|
| 为什么虚函数不能在构造阶段分派到更深层派生类？ | 对象生命周期、虚表 |
| 多重继承为什么可能存在多个虚表指针？ | 对象布局、this 调整 |
| 为什么基类指针删除派生对象需要虚析构？ | 动态析构、未定义行为 |
| 为什么移动构造函数建议加 noexcept？ | 异常安全、容器扩容 |
| 为什么 std::move 有时会执行拷贝？ | const、重载决议 |
| 万能引用为什么能够接收左值？ | 类型推导、引用折叠 |
| 为什么 shared_ptr 不直接管理 UObject？ | 引用计数与 GC |
| 为什么 shared_ptr 的引用计数安全，对象却不安全？ | 并发访问、数据竞争 |
| 为什么 TArray 添加数据后原指针会失效？ | 连续存储、重新分配 |
| 为什么链表删除是 O(1)，实际可能比数组慢？ | CPU Cache、内存局部性 |
| 如何避免 Lambda 延迟执行时访问已销毁对象？ | 捕获方式、弱引用 |
| 为什么对象池仍然可能访问到错误对象？ | 对象复用、过期句柄 |
| 上万只怪物如何优化内存和遍历效率？ | SoA、SIMD、数据导向设计 |
| 多线程如何安全提交战斗计算结果？ | 数据快照、任务依赖、同步 |
| 如何定位游戏中的内存泄漏和随机崩溃？ | ASan、调用栈、内存分析 |

---

# 十四、建议优先掌握的 15 道核心题

如果近期准备的是 UE5 中高级游戏客户端面试，建议优先把下面 15 道题掌握到能够独立讲解底层实现、手写代码并回答追问的程度。

| 排名 | 题目 | 重要程度 |
|---:|---|---|
| 1 | 虚函数、虚表、虚表指针底层实现 | ★★★★★ |
| 2 | shared_ptr 引用计数与控制块原理 | ★★★★★ |
| 3 | 左右值、移动语义、std::move | ★★★★★ |
| 4 | 万能引用、引用折叠、完美转发 | ★★★★★ |
| 5 | vector 扩容与迭代器失效 | ★★★★★ |
| 6 | 内存分配、内存对齐与内存碎片 | ★★★★★ |
| 7 | 构造析构顺序、虚析构函数 | ★★★★★ |
| 8 | RAII、深浅拷贝、五法则 | ★★★★★ |
| 9 | map、unordered_map 与哈希冲突 | ★★★★★ |
| 10 | 多线程、原子操作、锁与死锁 | ★★★★★ |
| 11 | Lambda、函数指针与异步生命周期 | ★★★★★ |
| 12 | CPU Cache、AoS、SoA | ★★★★★ |
| 13 | UE 智能指针与 UObject GC | ★★★★★ |
| 14 | 对象池与游戏内存优化 | ★★★★★ |
| 15 | 编译链接、模板、前向声明 | ★★★★ |

对于你准备的动作游戏客户端岗位，尤其要重视 **对象生命周期、虚函数底层、移动语义、智能指针、容器内存布局、多线程和 CPU 缓存优化**。这些知识会直接贯穿 UE5 的 GAS、动画系统、战斗系统、资源管理、网络同步和性能优化。
