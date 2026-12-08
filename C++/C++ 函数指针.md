# **C++ 函数指针（Function Pointer）详解**

函数指针是 C++ 中非常重要的知识点，在游戏客户端开发中经常用于回调函数（Callback）、事件系统、状态机、任务调度、委托（Delegate）等。

尤其是 UE C++ 中的 `BindStatic`、`BindUObject`、`AddUObject` 等委托绑定方法，其底层实现就涉及函数指针、成员函数指针、模板以及对象生命周期管理。

下面从基础语法、底层原理、成员函数指针、实际应用以及高频面试问题几个方面进行讲解。

# **一、什么是函数指针？**

## **1. 普通指针与函数指针**

普通指针指向数据，函数指针指向函数，可以通过它间接调用函数。

```
int Num = 10;

// 普通指针：指向 int 类型的数据
int* Ptr = &Num;
```

```
int Add(int A, int B)
{
    return A + B;
}

// 函数指针：指向 Add 函数
int (*FuncPtr)(int, int) = &Add;

// 通过函数指针调用 Add
int Result = FuncPtr(10, 20);  // 30
```

<img width="742" height="542" alt="image" src="https://github.com/user-attachments/assets/e80d0ee7-24b0-4fc8-8655-bd7d2a6da8e8" />

|对比项|普通指针|普通函数指针|
|---|---|---|
|指向对象|数据对象|函数|
|示例|`int* Ptr`|`int (*Ptr)(int, int)`|
|主要用途|访问、修改数据|间接调用函数|
|解引用|获取所指向的数据|得到所指向的函数|
|指针算术|满足条件时支持|不支持|
|是否可以为空|可以|可以|

在常见平台上，可以将普通函数指针理解为保存了函数的入口地址，但 C++ 标准并不要求所有平台都使用这种具体表示方式。

# **二、函数指针的基本语法**

## **1. 声明函数指针**

基本格式：

```
返回值类型 (*指针变量名)(参数类型列表);
```

例如：

```
int (*FuncPtr)(int, float);
```

逐部分解释：

<img width="737" height="325" alt="image" src="https://github.com/user-attachments/assets/7cb6d658-a156-43f5-a2cc-b3188ec6fdc6" />

这表示 `FuncPtr` 是一个函数指针，它可以指向返回值为 `int`，第一个参数为 `int`，第二个参数为 `float` 的兼容函数。

## **2. 为什么必须加括号？**

这是非常经典的 C++ 面试问题。

```
// 函数指针
int (*FuncPtr)(int, int);

// 函数声明：返回值是 int*
int* Func(int, int);
```

因为在声明语法中，函数后缀 `()` 比指针声明符 `*` 结合得更紧。

```
int (*FuncPtr)(int, int);
```

先看 `(*FuncPtr)`，说明 `FuncPtr` 是一个指针，再看后面的参数列表，说明它指向函数。

而下面的声明：

```
int* Func(int, int);
```

先看 `Func(int, int)`，说明 `Func` 是一个函数，该函数的返回值是 `int*`。

|声明|含义|
|---|---|
|`int (*P)(int)`|函数指针|
|`int* P(int)`|返回指针的函数|
|`int* (*P)(int)`|指向返回指针的函数的指针|
|`void (*P)()`|无参数、无返回值的函数指针|

## **3. 函数指针的赋值**

```
int Add(int A, int B)
{
    return A + B;
}

int Sub(int A, int B)
{
    return A - B;
}

int main()
{
    // 指向 Add 函数
    int (*FuncPtr)(int, int) = &Add;

    FuncPtr(10, 5);  // 15

    // 修改指针，使其指向 Sub 函数
    FuncPtr = &Sub;

    FuncPtr(10, 5);  // 5
}
```

函数指针可以在运行时改变指向的函数，这也是实现回调机制和动态行为切换的基础。

## **4. 函数名前面的** `&` **可以省略吗？**

**对于普通函数和静态成员函数，可以省略。**

```
int (*Ptr1)(int, int) = &Add;
int (*Ptr2)(int, int) = Add;
```

这两种写法的效果相同。

原因是函数名在需要普通函数指针的上下文中，可以发生：

**Function-to-Pointer Conversion（函数到指针的隐式转换）。**

```
// 显式获取函数地址
&Add;

// 在相应上下文中隐式转换为函数指针
Add;
```

但不能简单地认为函数名本身就是指针。函数类型与函数指针类型是不同的。

例如：

```
// 函数类型
decltype(Add)

// 函数指针类型
decltype(&Add)
```

对应到 UE 委托：

```
// 显式取地址
Delegate.BindStatic(&HandleDamage);

// 隐式转换为函数指针
Delegate.BindStatic(HandleDamage);
```

如果 `HandleDamage` 是签名匹配、无歧义的普通函数或静态成员函数，那么这两种写法都可以。

但对于非静态成员函数，规则不同，通常必须使用 `&类名::函数名`。

## **5. 函数指针的调用**

函数指针有两种常见调用方式：

```
int (*FuncPtr)(int, int) = &Add;

// 方式一：直接调用（推荐）
FuncPtr(10, 20);

// 方式二：显式解引用后调用
(*FuncPtr)(10, 20);
```

两种方式效果相同。

函数指针还可以为空：

```
int (*FuncPtr)(int, int) = nullptr;

// 调用前判断是否有效
if (FuncPtr)
{
    FuncPtr(10, 20);
}
```

调用空函数指针属于未定义行为（Undefined Behavior，UB），可能导致程序崩溃。

# **三、使用 typedef、using 和 auto 简化函数指针**

函数指针的原始声明语法比较复杂，因此实际开发中通常使用类型别名。

## **1. typedef（传统写法）**

```
// 定义函数指针类型别名
typedef int (*CalculateFunc)(int, int);

// 声明函数指针变量
CalculateFunc FuncPtr = &Add;

// 调用
int Result = FuncPtr(10, 20);
```

注意，`CalculateFunc` 是一个类型，而不是一个函数指针变量。

## **2. using（现代 C++ 推荐）**

```
// C++11 类型别名
using CalculateFunc = int (*)(int, int);

CalculateFunc FuncPtr = &Add;

int Result = FuncPtr(10, 20);
```

在 UE 游戏开发中，例如定义伤害回调：

```
// 定义伤害回调函数指针类型
// 参数：伤害值、是否暴击
using DamageCallback = void (*)(float, bool);

void HandleDamage(float Damage, bool bCritical)
{
    // 处理伤害逻辑
}

DamageCallback Callback = &HandleDamage;
```

还可以先定义函数类型，再定义指针类型：

```
// 函数类型
using DamageFunc = void(float, bool);

// 函数指针类型
using DamageCallback = DamageFunc*;
```

## **3. auto 自动推导**

```
auto FuncPtr = &Add;

// 自动推导为 int (*)(int, int)
```

或者：

```
auto FuncPtr = Add;
```

`auto` 在这里也会推导出普通函数指针类型。

|方式|示例|使用场景|
|---|---|---|
|原始声明|`int (*P)(int, int)`|基础语法、面试|
|typedef|`typedef int (*Func)(int, int)`|旧项目代码|
|using|`using Func = int (*)(int, int)`|现代 C++、接口定义|
|auto|`auto P = &Add`|局部变量、类型明确时|

# **四、函数指针的底层原理**

## **1. 函数在内存中如何存储？**

在典型的 C++ 程序中，进程的虚拟地址空间包含以下区域：

<img width="738" height="692" alt="image" src="https://github.com/user-attachments/assets/4b2f328d-c072-4be5-a445-969598b97504" />

典型进程内存布局的简化示意，实际布局由操作系统、编译器、链接器等决定。

例如：

```
int Add(int A, int B)
{
    return A + B;
}

int main()
{
    int (*FuncPtr)(int, int) = &Add;

    FuncPtr(10, 20);
}
```

通常情况下：

- `Add` 函数编译后的机器指令存放在代码段（Text Segment）。
- `FuncPtr` 是局部变量，未被优化掉时可能存放在栈或寄存器中。
- `FuncPtr` 保存了用于定位和调用 `Add` 函数的信息。
- CPU 执行间接调用指令，进入对应函数执行代码。

**函数指针并不是把整个函数复制到指针变量中，而是保存用于调用该函数的信息。**

## **2. 直接调用与间接调用**

### **直接调用（Direct Call）**

```
Add(10, 20);
```

编译器通常可以直接确定调用目标。

简化后的 x86-64 汇编示意：

```
call Add
```

### **间接调用（Indirect Call）**

```
FuncPtr(10, 20);
```

如果编译器无法在编译期间确定 `FuncPtr` 的具体指向，就需要在运行时获取调用目标。

```
mov rax, [FuncPtr]  ; 读取函数指针
call rax           ; 间接调用目标函数
```

<img width="740" height="512" alt="image" src="https://github.com/user-attachments/assets/456eb1c8-f6c2-4877-a5b8-f047ecbdd929" />

## **3. 函数指针调用会影响性能吗？**

可能会，但并不意味着一定比普通函数调用慢。

|对比项|直接调用|函数指针间接调用|
|---|---|---|
|调用目标|通常提前确定|可能在运行时确定|
|函数内联|相对容易|目标未知时较困难|
|分支预测|相对容易|与目标变化频率有关|
|灵活性|较低|较高|
|调用开销|通常较低|可能存在额外开销|

主要性能影响来自：

- **Indirect Branch Prediction（间接分支预测）**：如果函数指针频繁指向不同函数，CPU 可能更难预测目标。
- **Inline（函数内联）**：如果编译器无法确定实际调用哪个函数，就难以进行内联优化。
- **其他编译器优化受限**：例如跨函数常量传播。

如果编译器能够确定函数指针的目标，也可能将间接调用优化为直接调用，甚至进行内联。

在游戏开发中，不需要因为这些开销就避免使用函数指针和委托。只有在大量对象每帧高频调用的热点路径中，才需要结合性能分析工具进行判断。

# **五、函数指针的三种常见形式**

这是理解 UE C++ 委托绑定的核心。

|类型|英文名称|是否需要对象实例|
|---|---|---|
|普通函数指针|Function Pointer|不需要|
|静态成员函数指针|Static Member Function Pointer|不需要|
|非静态成员函数指针|Pointer to Member Function|需要|

严格来说，静态成员函数的指针仍然属于普通函数指针类型，而非静态成员函数指针是另一种不同的类型。

## **1. 普通函数指针**

```
void HandleDamage(float Damage)
{
    // 处理伤害
}

using DamageFunc = void (*)(float);

DamageFunc Ptr = &HandleDamage;

Ptr(100.0f);
```

普通函数不属于某个对象，因此调用时不需要提供对象实例。

## **2. 静态成员函数指针**

```
class Character
{
public:

    // 静态成员函数
    static void HandleDamage(float Damage)
    {
        // 静态函数没有 this 指针
    }
};
```

绑定静态成员函数：

```
using DamageFunc = void (*)(float);

DamageFunc Ptr = &Character::HandleDamage;

// 调用，不需要 Character 对象
Ptr(100.0f);
```

也可以省略 `&`：

```
DamageFunc Ptr = Character::HandleDamage;
```

静态成员函数虽然定义在类中，但没有隐含的 `this` 指针，因此可以使用普通函数指针。

## **3. 非静态成员函数指针**

非静态成员函数必须结合对象才能调用。

```
class Character
{
public:

    float Health = 100.0f;

    // 非静态成员函数
    void TakeDamage(float Damage)
    {
        Health -= Damage;
    }
};
```

如果这样写：

```
// 错误：类型不匹配
void (*Ptr)(float) = &Character::TakeDamage;
```

会编译失败。

因为 `TakeDamage` 是非静态成员函数，不属于普通函数指针类型。

正确写法：

```
// 声明成员函数指针
void (Character::*FuncPtr)(float)
    = &Character::TakeDamage;
```

基本格式为：

```
返回值类型 (类名::*指针变量名)(参数类型列表);
```

<img width="735" height="302" alt="image" src="https://github.com/user-attachments/assets/eaf7bde1-cecb-4dd7-bbb3-e2e8141807a2" />

也可以使用 `using`：

```
using DamageFunc = void (Character::*)(float);

DamageFunc FuncPtr = &Character::TakeDamage;
```

## **4. 如何调用非静态成员函数指针？**

非静态成员函数指针需要使用两个专门的运算符：

|运算符|使用对象|
|---|---|
|`.*`|对象或对象引用|
|`->*`|对象指针|

### **通过对象调用：**`.*`

```
Character Player;

// 绑定成员函数
DamageFunc FuncPtr = &Character::TakeDamage;

// 使用对象调用成员函数指针
(Player.*FuncPtr)(30.0f);

// Player.Health = 70.0f
```

### **通过对象指针调用：**`->*`

```
Character Player;

Character* PlayerPtr = &Player;

DamageFunc FuncPtr = &Character::TakeDamage;

// 使用对象指针调用成员函数指针
(PlayerPtr->*FuncPtr)(30.0f);

// Player.Health = 70.0f
```

注意外层的括号不能省略。

也可以使用 C++17 的 `std::invoke` 统一调用：

```
#include <functional>

std::invoke(FuncPtr, Player, 30.0f);

// 或传入对象指针
std::invoke(FuncPtr, PlayerPtr, 30.0f);
```

## **5. 为什么非静态成员函数需要对象？**

因为非静态成员函数可以访问当前对象的成员变量，它具有隐含的 `this` 指针。

例如：

```
void Character::TakeDamage(float Damage)
{
    Health -= Damage;
}
```

实际上访问的是：

```
void Character::TakeDamage(float Damage)
{
    this->Health -= Damage;
}
```

从常见 ABI（Application Binary Interface，应用二进制接口）的实现角度，可以将普通非静态成员函数的调用机制近似理解为：

```
// 仅用于理解底层原理的伪代码
// 并不是 C++ 实际的成员函数声明方式

void TakeDamage_Internal(Character* This, float Damage)
{
    This->Health -= Damage;
}
```

因此，单独知道调用哪个成员函数还不够，还需要知道是哪个对象执行该函数。

<img width="739" height="628" alt="image" src="https://github.com/user-attachments/assets/fe8234e0-92ea-4e7e-b1ee-f8c46ecb1897" />

同一个成员函数指针，可以对不同的对象进行调用：

```
Character PlayerA;
Character PlayerB;

DamageFunc FuncPtr = &Character::TakeDamage;

(PlayerA.*FuncPtr)(10.0f);
(PlayerB.*FuncPtr)(30.0f);

// PlayerA.Health = 90
// PlayerB.Health = 70
```

函数代码是共享的，但是对象的数据是独立的。

## **6. 成员函数指针的大小**

这是一个比较容易答错的面试问题。

```
sizeof(void (*)(float));

sizeof(void (Character::*)(float));
```

这两个大小不一定相同。

普通函数指针在常见 64 位平台上通常为 8 字节。

而成员函数指针可能还需要保存：

- 函数地址或虚函数表定位信息。
    
- `this` 指针偏移量。
    
- 与多重继承、虚继承相关的调整信息。

例如：

```
class A
{
public:
    void FuncA();
};

class B
{
public:
    void FuncB();
};

class C : public A, public B
{
};
```

如果通过 `C` 对象调用 `B` 的成员函数，可能需要调整 `this` 指针，使其指向 `C` 中的 `B` 基类子对象。

所以成员函数指针并不一定只是一个函数地址。

在不同编译器、继承结构和 ABI 下，其大小和内部表示可能有所不同。

**不能简单地把成员函数指针当作** `void*` **或普通函数指针使用。**

# **六、函数指针与虚函数**

成员函数指针同样可以指向虚函数（Virtual Function）。

```
#include <iostream>

class Character
{
public:

    virtual void Attack()
    {
        std::cout << "普通角色攻击\n";
    }
};

class Boss : public Character
{
public:

    void Attack() override
    {
        std::cout << "Boss攻击\n";
    }
};
```

调用：

```
using AttackFunc = void (Character::*)();

// 指向基类虚函数
AttackFunc FuncPtr = &Character::Attack;

Boss BossActor;

Character* Ptr = &BossActor;

// 通过成员函数指针调用虚函数
(Ptr->*FuncPtr)();
```

输出：

```
Boss攻击
```

虽然成员函数指针绑定的是 `Character::Attack`，但是调用时仍然遵循虚函数的动态分派规则，最终执行 `Boss::Attack`。

<img width="739" height="502" alt="image" src="https://github.com/user-attachments/assets/d13374d9-f188-4502-afd2-fd9fa2d4e15e" />

因此，成员函数指针和虚函数机制并不冲突。

# **七、函数指针作为函数参数：回调函数**

Callback（回调函数）是函数指针最经典的应用。

所谓回调，就是将一个函数交给其他模块，让其他模块在合适的时机调用它。

## **1. 基本回调机制**

```
#include <iostream>

// 定义回调函数类型
using Callback = void (*)(int);

// 接收函数指针作为参数
void Execute(int Value, Callback Func)
{
    // 执行一些业务逻辑
    Value *= 2;

    // 调用外部传入的函数
    if (Func)
    {
        Func(Value);
    }
}

void OnFinished(int Result)
{
    std::cout << "执行结果：" << Result << '\n';
}

int main()
{
    Execute(10, &OnFinished);
}
```

输出：

```
执行结果：20
```

回调函数不一定是异步执行的。上面的例子就是同步回调。

<img width="736" height="395" alt="image" src="https://github.com/user-attachments/assets/1dde6d2b-521b-438e-9ea4-a9251547c38c" />

## **2. 游戏中的伤害回调**

例如角色受到伤害后，需要通知其他模块更新 UI 或播放受击特效。

```
#include <iostream>

using DamageCallback = void (*)(float);

class Character
{
public:

    float Health = 100.0f;

    // 保存外部绑定的回调函数
    DamageCallback OnDamaged = nullptr;

    void TakeDamage(float Damage)
    {
        Health -= Damage;

        // 触发伤害事件
        if (OnDamaged)
        {
            OnDamaged(Damage);
        }
    }
};

// UI模块
void UpdateDamageUI(float Damage)
{
    std::cout << "显示伤害数字：" << Damage << '\n';
}

// 特效模块
void PlayHitEffect(float Damage)
{
    std::cout << "播放受击特效\n";
}

int main()
{
    Character Player;

    // 绑定 UI 回调
    Player.OnDamaged = &UpdateDamageUI;

    Player.TakeDamage(20.0f);

    // 切换回调
    Player.OnDamaged = &PlayHitEffect;

    Player.TakeDamage(30.0f);
}
```

这样 `Character` 不需要直接依赖 UI 模块或特效模块。

它只负责在发生伤害时通知已绑定的函数，实现一定程度的模块解耦（Decoupling）。

但普通函数指针有两个明显的局限：

- 单个函数指针变量只能保存一个调用目标。
- 不能直接绑定某个对象的非静态成员函数及其对象实例。

这也是为什么游戏引擎通常会进一步封装出委托系统和事件系统。

# **八、函数指针数组**

函数指针也可以存放在数组中，从而形成 Function Table（函数表）或 Dispatch Table（分发表）。

## **1. 基本用法**

```
#include <iostream>

void Idle()
{
    std::cout << "待机\n";
}

void Move()
{
    std::cout << "移动\n";
}

void Attack()
{
    std::cout << "攻击\n";
}

// 定义函数指针类型
using StateFunc = void (*)();

// 函数指针数组
StateFunc StateTable[] =
{
    &Idle,
    &Move,
    &Attack
};

int main()
{
    StateTable[0]();  // 待机
    StateTable[1]();  // 移动
    StateTable[2]();  // 攻击
}
```

原始声明语法：

```
void (*StateTable[3])();
```

## **2. 游戏状态机中的应用**

使用成员函数指针数组实现简单角色状态的逻辑分派。

```
#include <cstddef>

enum class EState
{
    Idle,
    Move,
    Attack
};

class Character
{
public:

    void UpdateIdle(float DeltaTime)
    {
        // 待机状态逻辑
    }

    void UpdateMove(float DeltaTime)
    {
        // 移动状态逻辑
    }

    void UpdateAttack(float DeltaTime)
    {
        // 攻击状态逻辑
    }

    // 成员函数指针类型
    using StateFunc = void (Character::*)(float);

    // 当前状态
    EState CurrentState = EState::Idle;

    void Tick(float DeltaTime)
    {
        // 状态与处理函数的映射表
        static constexpr StateFunc StateTable[] =
        {
            &Character::UpdateIdle,
            &Character::UpdateMove,
            &Character::UpdateAttack
        };

        // 获取当前状态对应的索引
        auto Index = static_cast<std::size_t>(CurrentState);

        // 防止数组越界
        if (Index >= 3)
        {
            return;
        }

        // 调用当前状态对应的成员函数
        (this->*StateTable[Index])(DeltaTime);
    }
};
```

<img width="738" height="622" alt="image" src="https://github.com/user-attachments/assets/7ac34cf7-1fb4-47f7-ba99-edde31e9cc5d" />

这种方案可以用来实现状态逻辑的快速分派，避免编写大量 `if-else` 或 `switch-case`。

但需要注意，它只是实现了状态对应函数的分派，并不等于完整的有限状态机。完整状态机还需要状态进入、退出、转换条件、优先级等机制。

另外，编译器也可能将 `switch` 优化成跳转表，所以函数指针数组不一定比 `switch` 更快。

# **九、函数指针作为返回值**

函数不仅可以接收函数指针，也可以返回函数指针。

例如，根据攻击类型返回不同的伤害计算函数。

```
float NormalDamage(float Attack)
{
    return Attack * 1.0f;
}

float CriticalDamage(float Attack)
{
    return Attack * 2.0f;
}

// 定义伤害计算函数指针类型
using DamageFunc = float (*)(float);

// 根据是否暴击，返回不同的函数指针
DamageFunc GetDamageFunc(bool bCritical)
{
    if (bCritical)
    {
        return &CriticalDamage;
    }

    return &NormalDamage;
}
```

调用：

```
// 获取暴击伤害计算函数
DamageFunc FuncPtr = GetDamageFunc(true);

// 计算伤害
float Damage = FuncPtr(100.0f);

// Damage = 200.0f
```

这种方式具有策略模式（Strategy Pattern）的部分特点：可以在运行时选择不同的算法。

如果不使用 `using`，原始声明会比较复杂：

```
float (*GetDamageFunc(bool bCritical))(float);
```

因此推荐使用 `using` 定义函数指针类型。

# **十、函数指针的类型匹配**

函数指针不能随意指向任意函数，必须满足相应的函数类型兼容规则。

## **1. 返回值与参数类型**

```
int Add(int A, int B)
{
    return A + B;
}

// 正确
int (*Ptr1)(int, int) = &Add;

// 错误：返回值类型不匹配
float (*Ptr2)(int, int) = &Add;

// 错误：参数类型不匹配
int (*Ptr3)(float, float) = &Add;

// 错误：参数数量不匹配
int (*Ptr4)(int) = &Add;
```

即使 `int` 和 `float` 之间可以进行隐式转换，也不意味着对应的函数指针类型可以进行隐式转换。

## **2. const 成员函数指针**

成员函数是否具有 `const` 修饰，也会影响成员函数指针的类型。

```
class Character
{
public:

    int Health = 100;

    int GetHealth() const
    {
        return Health;
    }
};
```

正确绑定：

```
// 注意最后面的 const
using GetHealthFunc = int (Character::*)() const;

GetHealthFunc Ptr = &Character::GetHealth;
```

错误写法：

```
// 缺少 const，类型不匹配
int (Character::*Ptr)() = &Character::GetHealth;
```

这里的 `const` 修饰的是成员函数，而不是函数指针变量。

对比：

```
// 指向 const 成员函数的指针
int (Character::*Ptr1)() const;

// 指针本身为 const，不能修改指向
int (*const Ptr2)(int, int) = &Add;
```

此外，成员函数的引用限定符 `&`、`&&`，以及 C++17 起的 `noexcept` 也会影响函数类型。

`noexcept` 函数指针可以隐式转换为对应的可能抛出异常的函数指针，反过来则不可以。

## **3. 重载函数如何绑定？**

例如：

```
void Attack(int Damage)
{
}

void Attack(float Damage)
{
}
```

可以通过函数指针类型来选择对应的重载版本：

```
// 绑定 int 版本
void (*Ptr1)(int) = &Attack;

// 绑定 float 版本
void (*Ptr2)(float) = &Attack;
```

如果直接使用 `auto`：

```
// 错误：无法确定绑定哪个重载函数
auto Ptr = &Attack;
```

可以使用 `static_cast` 消除歧义：

```
auto Ptr = static_cast<void (*)(int)>(&Attack);
```

UE C++ 中绑定重载的成员函数时，如果遇到模板推导歧义，也可以使用类似方式明确函数指针类型。

# **十一、函数指针与 Lambda 表达式**

Lambda Expression（Lambda 表达式）是现代 C++ 中常见的可调用对象。

## **1. 无捕获 Lambda 可以转换为普通函数指针**

```
using CalculateFunc = int (*)(int, int);

// 无捕获 Lambda
CalculateFunc FuncPtr = [](int A, int B)
{
    return A + B;
};

int Result = FuncPtr(10, 20);  // 30
```

因为这个 Lambda 不需要保存外部变量，因此可以转换为签名兼容的普通函数指针。

## **2. 有捕获 Lambda 不能转换为普通函数指针**

```
int Bonus = 100;

// 错误：有捕获的 Lambda 无法转换
int (*FuncPtr)(int) = [Bonus](int Damage)
{
    return Damage + Bonus;
};
```

为什么？

因为捕获变量的 Lambda 不仅需要保存执行逻辑，还需要保存捕获的数据。

例如：

```
int Bonus = 100;

auto Func = [Bonus](int Damage)
{
    return Damage + Bonus;
};
```

其行为可以近似理解为编译器生成了一个闭包类型（Closure Type）：

```
// 近似实现，仅用于理解 Lambda 原理
class LambdaClosure
{
private:

    int Bonus;

public:

    LambdaClosure(int InBonus)
        : Bonus(InBonus)
    {
    }

    int operator()(int Damage) const
    {
        return Damage + Bonus;
    }
};
```

然后构造一个对象：

```
LambdaClosure Func(100);

Func(20);  // 120
```

<img width="735" height="269" alt="image" src="https://github.com/user-attachments/assets/a9f8c891-509a-411f-a45a-16b1230d1140" />

普通函数指针无法携带这些额外的对象状态，因此无法直接保存有捕获的 Lambda。

# **十二、函数指针与 std::function**

`std::function` 是 C++11 提供的通用可调用对象包装器（Callable Wrapper）。

它可以统一保存具有兼容调用签名的不同类型的可调用对象。

## **1. 保存普通函数**

```
#include <functional>

int Add(int A, int B)
{
    return A + B;
}

std::function<int(int, int)> Func = &Add;

Func(10, 20);  // 30
```

## **2. 保存有捕获的 Lambda**

```
int Bonus = 100;

std::function<int(int)> Func =
    [Bonus](int Damage)
    {
        return Damage + Bonus;
    };

Func(20);  // 120
```

这解决了普通函数指针无法保存捕获 Lambda 的问题。

## **3. 绑定对象与成员函数**

```
class Character
{
public:

    float Health = 100.0f;

    void TakeDamage(float Damage)
    {
        Health -= Damage;
    }
};

Character Player;

// 使用 Lambda 包装对象和成员函数
std::function<void(float)> Callback =
    [&Player](float Damage)
    {
        Player.TakeDamage(Damage);
    };

Callback(20.0f);

// Player.Health = 80
```

也可以使用 `std::bind`：

```
using namespace std::placeholders;

std::function<void(float)> Callback =
    std::bind(
        &Character::TakeDamage,  // 成员函数指针
        &Player,                 // 对象指针
        _1                       // 第一个调用参数
    );

Callback(20.0f);
```

现代 C++ 中，这类场景通常更推荐 Lambda，因为更直观、易读。

注意，如果 `Player` 已经销毁，那么上面保存其引用或裸指针的回调就不能继续安全调用。`std::function` 不会自动管理被引用对象的生命周期。

## **4. std::function 的底层原理**

`std::function` 主要使用：

**Type Erasure（类型擦除）**

它将不同类型的可调用对象封装在统一的调用接口下，使调用者不需要知道具体保存的是普通函数指针、Lambda 还是仿函数。

<img width="734" height="512" alt="image" src="https://github.com/user-attachments/assets/bf812a49-9cf4-401e-9b20-e7f389c68622" />

它通常还会使用 SBO（Small Buffer Optimization，小缓冲区优化），将满足条件的小型可调用对象直接存储在内部缓冲区，减少堆内存分配。

较大的可调用对象则可能需要动态内存分配。

## **5. 函数指针与 std::function 对比**

|对比项|函数指针|std::function|
|---|---|---|
|普通函数|支持|支持|
|静态成员函数|支持|支持|
|无捕获 Lambda|支持|支持|
|有捕获 Lambda|不支持|支持|
|仿函数|不直接支持|支持|
|绑定对象及成员函数|需要额外机制|可以包装|
|动态内存分配|本身不需要|可能需要|
|内存占用|通常较小|通常较大|
|调用开销|通常较低|可能有额外开销|
|类型擦除|无通用类型擦除|有|
|空对象调用|未定义行为|抛出 `std::bad_function_call`|

# **十三、UE C++ 委托与函数指针的关系（重点）**

UE 的 Delegate（委托）可以理解为对不同可调用对象进行封装，并根据委托类型提供对象绑定、参数传递、生命周期检查、多播等功能的机制。

## **1. BindStatic**

用于绑定普通函数或者静态成员函数。

```
DECLARE_DELEGATE_OneParam(FDamageDelegate, float);

void HandleDamage(float Damage)
{
    UE_LOG(LogTemp, Warning, TEXT("Damage: %f"), Damage);
}

FDamageDelegate DamageDelegate;

// 绑定普通函数指针
DamageDelegate.BindStatic(&HandleDamage);

// 安全执行
DamageDelegate.ExecuteIfBound(100.0f);
```

对应的函数指针类型：

```
using DamageFunc = void (*)(float);
```

概念上可以理解为委托内部保存了：

```
// 简化伪代码
class SimpleDelegate
{
private:

    using FuncType = void (*)(float);

    FuncType FuncPtr = nullptr;

public:

    void BindStatic(FuncType InFunc)
    {
        FuncPtr = InFunc;
    }

    void ExecuteIfBound(float Damage)
    {
        if (FuncPtr)
        {
            FuncPtr(Damage);
        }
    }
};
```

真正的 UE 委托实现比这个更加复杂。

## **2. BindUObject**

用于绑定 UObject 体系对象的成员函数。

```
void AMyCharacter::InitDelegate()
{
    DamageDelegate.BindUObject(
        this,
        &AMyCharacter::HandleDamage
    );
}
```

这两个参数分别是：

```
this
```

当前对象的指针，通常在这里具有 `AMyCharacter*` 类型。

```
&AMyCharacter::HandleDamage
```

非静态成员函数指针，例如：

```
void (AMyCharacter::*)(float)
```

UE 委托需要同时记录对象信息与成员函数信息，才能正确调用对应对象的成员函数。

<img width="738" height="530" alt="image" src="https://github.com/user-attachments/assets/ee4baf6f-7526-4533-add6-0f6ee4b0cbc0" />

可以用下面的代码模拟其核心思想：

```
// 教学版 UObject 成员函数委托
template<typename UserClass>
class SimpleUObjectDelegate
{
private:

    // 成员函数指针类型
    using FuncType = void (UserClass::*)(float);

    // 使用 UObject 弱引用，不阻止 GC 回收
    TWeakObjectPtr<UserClass> Object;

    // 保存成员函数指针
    FuncType FuncPtr = nullptr;

public:

    void Bind(UserClass* InObject, FuncType InFunc)
    {
        Object = InObject;
        FuncPtr = InFunc;
    }

    void ExecuteIfBound(float Damage)
    {
        // 获取当前仍然有效的 UObject
        UserClass* Ptr = Object.Get();

        if (Ptr && FuncPtr)
        {
            // 通过对象调用成员函数指针
            (Ptr->*FuncPtr)(Damage);
        }
    }
};
```

使用：

```
SimpleUObjectDelegate<AMyCharacter> Delegate;

Delegate.Bind(
    this,
    &AMyCharacter::HandleDamage
);

Delegate.ExecuteIfBound(100.0f);
```

这里使用 `TWeakObjectPtr` 是为了避免将已失效的 UObject 当作有效对象调用，同时不会因为委托绑定而阻止对象被 GC 回收。

## **3. UE 常见委托绑定方式对比**

|绑定方法|绑定目标|生命周期管理|
|---|---|---|
|`BindStatic`|普通函数、静态成员函数|无对象实例|
|`BindRaw`|普通 C++ 对象成员函数|不自动检查对象生命周期|
|`BindUObject`|UObject 成员函数|UObject 弱引用|
|`BindSP`|共享指针管理的对象成员函数|共享指针体系的弱引用|
|`BindLambda`|Lambda 表达式|不自动保护捕获对象|
|`BindWeakLambda`|关联 UObject 的 Lambda|检查关联 UObject 的有效性|
|`BindDynamic`|支持反射的 UObject 成员函数|动态委托的 UObject 绑定机制|

其中 `BindDynamic` 与普通原生委托有所不同，它依赖 UE 的反射系统，动态委托会保存对象及函数名等信息，并通过反射机制找到和调用目标函数，而不只是直接保存并调用普通的成员函数指针。

多播委托则对应 `AddStatic`、`AddUObject`、`AddLambda`、`AddDynamic` 等方法，可以保存多个绑定目标。

# **十四、函数指针、虚函数、仿函数、Lambda、委托的区别**

这些都是游戏开发中常见的动态行为调用机制，但底层实现和使用场景不同。

|机制|核心原理|典型应用|
|---|---|---|
|Function Pointer（函数指针）|保存函数调用目标|轻量回调、函数表|
|Member Function Pointer（成员函数指针）|对象结合成员函数调用|对象成员函数回调|
|Virtual Function（虚函数）|根据实际对象类型动态分派|多态、武器系统、技能基类|
|Functor（仿函数）|重载 `operator()`|算法、带状态的策略|
|Lambda（匿名函数对象）|编译器生成闭包类型|局部回调、异步任务|
|`std::function`|类型擦除|通用回调接口|
|`TFunction`|UE 通用可调用对象包装|UE 通用任务、回调|
|`TFunctionRef`|非拥有型可调用对象引用|临时传入的同步回调|
|Delegate（委托）|可调用对象绑定及扩展管理|游戏事件、UI、GAS|

实际 UE 项目中的选择：

- 只需要保存一个无状态的普通函数：使用函数指针。
- 需要统一封装不同的可调用对象：使用 `TFunction`。
- 仅在当前调用过程中借用一个回调：使用 `TFunctionRef`，不应保存到其目标生命周期之外。
- 需要绑定 UObject 的事件处理函数：使用 Delegate。
- 需要通知多个系统：使用 Multicast Delegate（多播委托）。
- 需要支持蓝图绑定：根据需求使用 Dynamic Delegate（动态委托）。
- 根据不同角色或武器类型执行不同实现：使用虚函数、多态或其他适当的策略机制。

# **十五、C++ 函数指针高频面试问题**

以下主要整理 UE 游戏客户端面试中值得重点掌握的问题，去掉比较冷门的语法知识。

## **1. 什么是函数指针？**

函数指针是指向函数的指针，可以在运行时保存、修改调用目标，并通过该指针间接调用函数。

主要应用于回调函数、函数分发表、事件系统、策略切换等场景。

## **2. 函数指针和指针函数有什么区别？**

```
// 函数指针：本质是指针变量
int (*FuncPtr)(int);

// 指针函数：本质是函数，返回值为指针
int* Func(int);
```

一个是指向函数的指针，一个是返回指针的函数。

## **3. 函数名是否就是函数指针？**

不是。

函数名对应函数实体，在需要函数指针的上下文中，可以隐式转换为普通函数指针。

```
auto Ptr1 = Add;
auto Ptr2 = &Add;
```

这两者都可以推导出普通函数指针。

但是：

```
decltype(Add)   // 函数类型
decltype(&Add)  // 函数指针类型
```

它们并不是同一种类型。

## **4. 函数指针绑定时，为什么可以省略 &？**

因为普通函数和静态成员函数支持函数到指针的隐式转换。

```
FuncPtr = Add;
FuncPtr = &Add;
```

两者效果相同。

而非静态成员函数指针需要采用：

```
&Character::TakeDamage
```

不能直接省略其中的 `&`。

## **5. 普通函数指针为什么不能指向非静态成员函数？**

因为非静态成员函数需要一个对象实例，并具有隐含的 `this` 参数。

同时，成员函数指针还可能包含虚函数定位以及继承结构中的 `this` 调整信息，因此其类型和底层表示都可能与普通函数指针不同。

## **6. 函数指针的大小是多少？**

C++ 标准没有规定固定大小。

在常见平台上：

|类型|常见大小|
|---|---|
|32 位普通函数指针|4 字节|
|64 位普通函数指针|8 字节|
|成员函数指针|取决于 ABI、编译器及继承结构|

成员函数指针可能比普通函数指针更大。

## **7. 函数指针调用比普通函数调用慢吗？**

不一定。

无法在编译期确定目标的间接调用，可能存在额外的分支预测开销，并限制函数内联。

但如果编译器能够确定目标，也可能将它优化为直接调用。

## **8. 函数指针和虚函数有什么区别？**

函数指针通过保存的调用目标选择执行哪个函数。

虚函数则根据对象的实际类型选择对应的虚函数实现，通常由虚函数表实现动态分派。

函数指针更适合回调和运行时策略切换；虚函数更适合面向对象的运行时多态。

## **9. 为什么有捕获的 Lambda 不能转换为函数指针？**

因为有捕获的 Lambda 本质上是带有状态的闭包对象，需要保存捕获的数据。

普通函数指针只保存函数调用目标，不携带闭包对象的状态，因此不能直接完成这种转换。

可以使用 `std::function`、`TFunction` 或委托进行包装。

## **10. std::function 的底层原理是什么？**

主要是类型擦除（Type Erasure），将不同类型的可调用对象封装为统一的调用接口。

标准库实现通常还会通过小缓冲区优化（SBO）减少部分动态内存分配。

与函数指针相比，它更加灵活，但可能带来额外的内存和运行时开销。

## **11. UE 委托为什么绑定成员函数时需要传入 this？**

```
Delegate.BindUObject(
    this,
    &AMyCharacter::HandleDamage
);
```

因为 UE 需要知道两个信息：

- `this`：在哪个对象上执行函数。
- `&AMyCharacter::HandleDamage`：执行哪个成员函数。

只有成员函数指针，并不知道具体应该操作哪个对象的数据。

## **12. BindRaw 和 BindUObject 有什么区别？**

两者都可以绑定成员函数。

`BindRaw` 保存裸对象指针，不会自动检测对象是否已经销毁。如果对象先销毁、委托仍然被调用，就可能出现悬空指针和非法内存访问。

`BindUObject` 使用 UObject 弱引用机制，可以在安全执行时判断 UObject 是否仍然有效。

因此对于 UObject 派生类，通常优先使用 `BindUObject`，而不是 `BindRaw`。

## **13. 函数指针可以指向虚函数吗？**

可以。

```
void (Character::*Ptr)() = &Character::Attack;

(Obj->*Ptr)();
```

如果 `Attack` 是虚函数，那么调用仍然遵循虚函数的动态分派规则，根据对象的实际类型执行对应的最终重写函数。

## **14. 回调函数是异步的吗？**

不一定。

回调描述的是一种调用关系，而不是线程执行方式。

函数可以立即同步调用回调，也可以保存回调，在异步任务完成后、下一帧或者事件发生时调用。

回调本身不意味着创建线程，也不意味着异步执行。

## **15. 函数指针强制转换成其他类型后，可以直接调用吗？**

不可以随意调用。

```
int Add(int A, int B)
{
    return A + B;
}

using WrongFunc = void (*)();

WrongFunc Ptr = reinterpret_cast<WrongFunc>(&Add);

// 未定义行为
Ptr();
```

虽然某些函数指针类型之间允许显式转换，但是如果最终通过不满足调用兼容规则的函数类型进行调用，就会产生未定义行为。

底层可能出现参数寄存器、返回值、调用约定等不匹配的问题。

# **十六、核心知识总结**

<img width="1155" height="1104" alt="image" src="https://github.com/user-attachments/assets/437f075f-da61-4581-b2ca-3ad79064b1bf" />

最后，对于 UE C++ 游戏客户端开发，最需要记住下面这几种写法：

```
// 1. 普通函数指针
void (*FuncPtr)(float) = &HandleDamage;

// 2. 静态成员函数指针
void (*StaticPtr)(float) = &Character::StaticFunc;

// 3. 非静态成员函数指针
void (Character::*MemberPtr)(float) = &Character::TakeDamage;

// 4. 通过对象调用
(Player.*MemberPtr)(100.0f);

// 5. 通过对象指针调用
(PlayerPtr->*MemberPtr)(100.0f);

// 6. UE 绑定普通函数
Delegate.BindStatic(&HandleDamage);

// 7. UE 绑定 UObject 成员函数
Delegate.BindUObject(this, &AMyCharacter::HandleDamage);
```

**普通函数指针解决的是调用哪个函数的问题；成员函数指针需要额外解决在哪个对象上调用的问题；UE 委托则进一步解决了统一绑定、对象有效性检查、事件通知和多播等工程问题。**
