# UE5 函数指针详解

在 UE5 游戏客户端开发中，函数指针（Function Pointer）是非常重要的 C++ 基础知识，也是理解 **委托（Delegate）、事件系统、定时器、输入绑定、异步回调、Lambda 表达式** 等机制的基础。

例如，在 UE5 中经常看到以下代码。

```cpp
// 定时器绑定
GetWorldTimerManager().SetTimer(
    TimerHandle,
    this,
    &AMyCharacter::Attack,
    1.0f,
    false
);

// 委托绑定
OnDamage.BindUObject(
    this,
    &AMyCharacter::HandleDamage
);

// 动态多播委托绑定
OnDeath.AddDynamic(
    this,
    &AMyCharacter::HandleDeath
);

// 增强输入绑定
EnhancedInputComponent->BindAction(
    AttackAction,
    ETriggerEvent::Started,
    this,
    &AMyCharacter::Attack
);
```

其中最关键的两个参数就是：

```cpp
this
&AMyCharacter::Attack
```

- `this`：指定哪个对象执行函数。
- `&AMyCharacter::Attack`：指定执行哪个成员函数。

理解了这两个参数，就能够理解 UE5 中大量回调机制的设计原理。

本文以 **UE5 动作游戏客户端开发和中高级 C++ 面试** 为背景，逐步深入底层实现。

---

# 一、核心知识点汇总

以下星级代表建议掌握的优先级。

| 知识点 | 中文解释 | 重要程度 |
|---|---|---|
| Function Pointer | 普通函数指针 | ★★★★★ |
| Member Function Pointer | 成员函数指针 | ★★★★★ |
| Static Function Pointer | 静态成员函数指针 | ★★★★★ |
| this | 当前对象指针 | ★★★★★ |
| Callback | 回调函数 | ★★★★★ |
| using / typedef | 函数指针类型别名 | ★★★★★ |
| Delegate | UE 委托 | ★★★★★ |
| Multicast Delegate | 多播委托 | ★★★★★ |
| Dynamic Delegate | 动态委托 | ★★★★★ |
| Lambda | 匿名函数表达式 | ★★★★★ |
| TFunction | UE 可调用对象封装 | ★★★★★ |
| TFunctionRef | 非拥有型可调用对象引用 | ★★★★ |
| TUniqueFunction | 仅支持移动的可调用对象封装 | ★★★★ |
| Virtual Function Pointer | 虚函数与成员函数指针 | ★★★★★ |
| Function Dispatch Table | 函数分发表 | ★★★★ |
| UFunction | UE 反射函数对象 | ★★★★★ |

---

# 二、什么是函数指针

## 2.1 普通指针回顾

普通指针可以保存变量的地址。

```cpp
int32 Health = 100;

// 保存 Health 的地址
int32* HealthPtr = &Health;

// 通过指针修改变量
*HealthPtr = 50;
```

此时：

```cpp
Health == 50;
```

那么函数能不能也通过指针保存？

可以。

函数编译后通常对应一段可执行机器指令，函数指针能够指向相应的函数，并通过指针调用它。

```cpp
void Attack()
{
    UE_LOG(LogTemp, Warning, TEXT("执行普通攻击"));
}
```

定义一个函数指针：

```cpp
void (*FuncPtr)() = &Attack;
```

通过函数指针调用：

```cpp
FuncPtr();
```

等价于：

```cpp
Attack();
```

## 2.2 内存原理

假设程序运行时的内存布局如下，地址仅用于示意。

```mermaid
flowchart LR
    subgraph Stack["栈内存"]
        A["Health = 100<br/>地址 0x1000"]
        B["HealthPtr<br/>保存 0x1000"]
        C["FuncPtr<br/>保存 0x5000"]
    end

    subgraph Code["代码段"]
        D["Attack 函数<br/>入口 0x5000"]
        E["Dodge 函数<br/>入口 0x6000"]
    end

    B --> A
    C --> D
```

普通数据指针指向数据对象，普通函数指针指向函数。

| 对比项 | 普通数据指针 | 普通函数指针 |
|---|---|---|
| 定义 | `int32* Ptr` | `void (*Ptr)()` |
| 指向内容 | 数据对象 | 函数 |
| 获取地址 | `&Health` | `&Attack` |
| 使用方式 | `*Ptr` | `Ptr()` |
| 能否重新赋值 | 可以 | 可以 |
| 能否为空 | 可以 | 可以 |
| 能否进行指针算术 | 有条件支持 | 不支持 |

需要注意，C++ 标准并没有规定所有平台上函数指针都必须是一个简单的机器代码地址。尤其是后面讲到的成员函数指针，其内部结构可能更加复杂。

---

# 三、普通函数指针的语法

## 3.1 基本定义

```cpp
返回值类型 (*指针名称)(参数类型列表);
```

例如：

```cpp
void (*FuncPtr)();
```

拆开理解：

| 部分 | 含义 |
|---|---|
| `void` | 函数返回值为 void |
| `*` | 指针 |
| `FuncPtr` | 指针变量名称 |
| `()` | 函数没有参数 |

完整示例：

```cpp
void Attack()
{
    UE_LOG(LogTemp, Warning, TEXT("普通攻击"));
}

void Dodge()
{
    UE_LOG(LogTemp, Warning, TEXT("闪避"));
}

void TestFunctionPointer()
{
    // 定义函数指针，指向 Attack
    void (*FuncPtr)() = &Attack;

    FuncPtr(); // 普通攻击

    // 修改函数指针的指向
    FuncPtr = &Dodge;

    FuncPtr(); // 闪避
}
```

这就是函数指针最重要的能力之一。

**运行时动态决定执行哪个函数。**

---

## 3.2 带参数的函数指针

```cpp
void TakeDamageValue(float Damage)
{
    UE_LOG(LogTemp, Warning,
        TEXT("受到伤害：%f"), Damage);
}
```

定义：

```cpp
void (*FuncPtr)(float) = &TakeDamageValue;
```

调用：

```cpp
FuncPtr(100.0f);
```

输出：

```text
受到伤害：100.000000
```

---

## 3.3 带返回值的函数指针

例如动作游戏中的伤害计算。

```cpp
float CalculateDamage(float ATK, float DEF)
{
    return FMath::Max(ATK - DEF, 0.0f);
}
```

定义：

```cpp
float (*DamageFunc)(float, float) = &CalculateDamage;
```

调用：

```cpp
float Damage = DamageFunc(200.0f, 50.0f);

// Damage = 150
```

---

## 3.4 函数指针的常见写法

| 函数定义 | 函数指针定义 |
|---|---|
| `void Attack()` | `void (*Ptr)()` |
| `void Attack(int32 ID)` | `void (*Ptr)(int32)` |
| `bool CanAttack()` | `bool (*Ptr)()` |
| `float Damage(float ATK)` | `float (*Ptr)(float)` |
| `void Hit(AActor* Target)` | `void (*Ptr)(AActor*)` |
| `void Move(const FVector& Dir)` | `void (*Ptr)(const FVector&)` |
| `AActor* GetTarget()` | `AActor* (*Ptr)()` |

函数指针的返回值、参数类型等必须符合对应的函数类型要求。

---

# 四、为什么函数指针必须加括号

这是 C++ 面试常见问题。

观察下面两行代码：

```cpp
int32* Func();
```

```cpp
int32 (*Func)();
```

虽然只差一对括号，但含义完全不同。

## 4.1 指针函数

```cpp
int32* Func();
```

表示定义了一个函数，其返回值是 `int32*`。

```cpp
int32 Health = 100;

int32* GetHealth()
{
    return &Health;
}
```

调用：

```cpp
int32* Ptr = GetHealth();
```

## 4.2 函数指针

```cpp
int32 (*Func)();
```

表示定义了一个指针变量，可以指向返回 `int32` 的无参函数。

```cpp
int32 GetHealthValue()
{
    return 100;
}

int32 (*Func)() = &GetHealthValue;
```

调用：

```cpp
int32 Health = Func();
```

## 4.3 两者区别

| 对比项 | 指针函数 | 函数指针 |
|---|---|---|
| 英文 | Function Returning a Pointer | Function Pointer |
| 定义 | `int32* Func()` | `int32 (*Func)()` |
| 本质 | 函数 | 指针变量 |
| 返回值 | 指针 | 取决于目标函数 |
| 能否重新赋值 | 不可以 | 可以 |

原因是 C++ 中函数声明里的 `()` 优先结合，必须使用括号让 `*` 先与变量名结合。

---

# 五、使用 using 和 typedef 简化函数指针

实际项目中，函数指针的原始语法可读性比较差。

```cpp
float (*DamageFunc)(float, float);
```

如果参数较多：

```cpp
float (*DamageFunc)(
    AActor*,
    AActor*,
    float,
    float,
    const FVector&
);
```

维护起来会比较麻烦。

## 5.1 typedef 写法

```cpp
typedef float (*FDamageFunc)(float, float);
```

使用：

```cpp
FDamageFunc Func = &CalculateDamage;

float Damage = Func(200.0f, 50.0f);
```

## 5.2 using 写法（推荐）

```cpp
using FDamageFunc = float (*)(float, float);
```

使用：

```cpp
FDamageFunc Func = &CalculateDamage;

float Damage = Func(200.0f, 50.0f);
```

两种写法定义了相同的类型别名。

UE5 项目中推荐使用 `using`，特别是在模板和成员函数指针场景下。

## 5.3 auto 自动推导

```cpp
auto Func = &CalculateDamage;
```

编译器自动推导为：

```cpp
float (*Func)(float, float);
```

不过，如果存在函数重载，`auto` 可能无法确定目标函数。

```cpp
void Attack();
void Attack(int32 SkillID);

// 错误：无法确定要选择哪个重载
// auto Func = &Attack;

// 正确：明确指定函数类型
using FAttackFunc = void (*)(int32);

FAttackFunc Func = &Attack;
```

---

# 六、成员函数指针（UE5 最重要的部分）

UE5 开发中使用最多的函数指针形式之一，就是成员函数指针。

例如：

```cpp
&AMyCharacter::Attack
```

## 6.1 为什么普通函数指针不能直接指向非静态成员函数

假设有一个角色类。

```cpp
class FCharacter
{
public:

    int32 AttackPower = 100;

    void Attack()
    {
        UE_LOG(LogTemp, Warning,
            TEXT("攻击力：%d"), AttackPower);
    }
};
```

尝试使用普通函数指针：

```cpp
// 编译错误
void (*FuncPtr)() = &FCharacter::Attack;
```

为什么？

因为非静态成员函数需要一个具体对象。

```cpp
FCharacter Player1;
FCharacter Player2;

Player1.AttackPower = 100;
Player2.AttackPower = 200;
```

两个角色调用相同的函数：

```cpp
Player1.Attack(); // 100
Player2.Attack(); // 200
```

那么 `Attack()` 如何知道应该读取哪个角色的 `AttackPower`？

答案就是 `this` 指针。

---

## 6.2 this 指针的底层原理

源代码：

```cpp
class FCharacter
{
public:

    int32 AttackPower = 100;

    void Attack()
    {
        AttackPower += 10;
    }
};
```

可以从概念上理解为：

```cpp
void Attack(FCharacter* This)
{
    This->AttackPower += 10;
}
```

调用：

```cpp
Player1.Attack();
```

可以概念性地理解为：

```cpp
Attack(&Player1);
```

这是帮助理解隐式对象参数的简化模型，实际调用约定由编译器和平台决定。

```mermaid
flowchart TD
    A["Player1<br/>AttackPower = 100"]
    B["Player2<br/>AttackPower = 200"]

    C["共享的 Attack 函数代码"]

    A -->|"this 指向 Player1"| C
    B -->|"this 指向 Player2"| C

    C --> D["通过 this 访问成员变量"]
```

每个对象拥有自己独立的普通成员变量，而相同成员函数的机器代码通常可以共享。

**创建一万个角色对象，并不意味着需要创建一万份 Attack 函数代码。**

---

## 6.3 成员函数指针的定义

基本语法：

```cpp
返回值类型 (类名::*指针名称)(参数类型列表);
```

例如：

```cpp
void (FCharacter::*FuncPtr)() = &FCharacter::Attack;
```

拆开理解：

| 部分 | 含义 |
|---|---|
| `void` | 返回值 |
| `FCharacter::` | 所属类 |
| `*FuncPtr` | 成员函数指针变量 |
| `()` | 参数列表 |
| `&FCharacter::Attack` | 获取成员函数指针 |

推荐使用 `using`：

```cpp
using FAttackFunc = void (FCharacter::*)();

FAttackFunc FuncPtr = &FCharacter::Attack;
```

---

## 6.4 如何调用成员函数指针

成员函数指针需要配合对象进行调用。

### 方式一：通过对象调用 `.*`

```cpp
FCharacter Player;

using FAttackFunc = void (FCharacter::*)();

FAttackFunc FuncPtr = &FCharacter::Attack;

// 通过对象调用成员函数
(Player.*FuncPtr)();
```

等价于：

```cpp
Player.Attack();
```

### 方式二：通过对象指针调用 `->*`

```cpp
FCharacter Player;

FCharacter* PlayerPtr = &Player;

using FAttackFunc = void (FCharacter::*)();

FAttackFunc FuncPtr = &FCharacter::Attack;

// 通过对象指针调用成员函数
(PlayerPtr->*FuncPtr)();
```

等价于：

```cpp
PlayerPtr->Attack();
```

### 方式三：通过 this 调用

```cpp
class FCharacter
{
public:

    void Attack()
    {
        UE_LOG(LogTemp, Warning, TEXT("执行攻击"));
    }

    void Test()
    {
        using FAttackFunc = void (FCharacter::*)();

        FAttackFunc FuncPtr = &FCharacter::Attack;

        // 当前对象执行 Attack
        (this->*FuncPtr)();
    }
};
```

`.*` 和 `->*` 是 C++ 专门为成员指针提供的运算符。[cppreference.com](https://en.cppreference.com/cpp/language/pointer%23Pointers_to_member_functions?utm_source=chatgpt.com)

### 总结

| 使用场景 | 调用方式 |
|---|---|
| 普通函数指针 | `FuncPtr()` |
| 普通函数指针显式解引用 | `(*FuncPtr)()` |
| 对象调用成员函数指针 | `(Object.*FuncPtr)()` |
| 对象指针调用成员函数指针 | `(ObjectPtr->*FuncPtr)()` |
| 当前对象调用成员函数指针 | `(this->*FuncPtr)()` |

---

## 6.5 带参数的成员函数指针

```cpp
class FCharacter
{
public:

    float Health = 1000.0f;

    void ReceiveDamage(float Damage)
    {
        Health -= Damage;

        UE_LOG(LogTemp, Warning,
            TEXT("剩余血量：%f"), Health);
    }
};
```

定义并调用：

```cpp
FCharacter Player;

// 定义成员函数指针类型
using FDamageFunc = void (FCharacter::*)(float);

// 保存成员函数
FDamageFunc Func = &FCharacter::ReceiveDamage;

// 执行成员函数
(Player.*Func)(200.0f);

// 剩余血量 800
```

---

## 6.6 const 成员函数指针

```cpp
class FCharacter
{
public:

    float Health = 100.0f;

    float GetHealth() const
    {
        return Health;
    }
};
```

函数指针也需要声明对应的 `const`。

```cpp
using FGetHealthFunc = float (FCharacter::*)() const;

FGetHealthFunc Func = &FCharacter::GetHealth;
```

调用：

```cpp
const FCharacter Player;

float Health = (Player.*Func)();
```

下面两种类型不同：

```cpp
float (FCharacter::*)();

float (FCharacter::*)() const;
```

这也是 UE5 中绑定委托时容易遇到编译错误的原因之一。

---

# 七、静态成员函数指针

## 7.1 静态函数为什么可以使用普通函数指针

```cpp
class FDamageCalculator
{
public:

    static float Calculate(float ATK, float DEF)
    {
        return ATK - DEF;
    }
};
```

静态成员函数不需要依赖某个具体对象，没有隐式 `this` 指针。

因此可以直接使用普通函数指针。

```cpp
using FDamageFunc = float (*)(float, float);

FDamageFunc Func = &FDamageCalculator::Calculate;

float Damage = Func(200.0f, 50.0f);
```

不需要创建 `FDamageCalculator` 对象。

## 7.2 三种函数的区别

| 对比项 | 全局函数 | 静态成员函数 | 非静态成员函数 |
|---|---|---|---|
| 是否属于类 | 否 | 是 | 是 |
| 是否需要对象 | 否 | 否 | 是 |
| 是否有 this | 否 | 否 | 是 |
| 能否直接访问普通成员变量 | 否 | 否 | 可以 |
| 普通函数指针能否保存 | 可以 | 可以 | 不可以 |
| 成员函数指针能否保存 | 不可以 | 不可以 | 可以 |
| UE 原生委托常用绑定方式 | `BindStatic` | `BindStatic` | `BindUObject` 等 |

例如：

```cpp
// 静态成员函数
Delegate.BindStatic(&FDamageCalculator::Calculate);

// UObject 非静态成员函数
Delegate.BindUObject(this, &AMyCharacter::Attack);
```

---

# 八、回调函数 Callback 的原理

## 8.1 什么是回调函数

回调函数（Callback）指的是将一个可调用对象交给其他模块，由其他模块在合适的时机调用。

例如：

- 技能释放结束后通知角色。
- 资源加载完成后创建怪物。
- 角色受到伤害后刷新 UI。
- 定时器到期后解除无敌。
- 动画播放结束后进入待机状态。
- 网络请求完成后处理结果。

## 8.2 使用普通函数指针实现回调

```cpp
// 定义回调函数类型
using FCallback = void (*)();

// 技能结束后的回调
void OnSkillFinished()
{
    UE_LOG(LogTemp, Warning, TEXT("技能执行结束"));
}

// 执行技能
void ExecuteSkill(FCallback Callback)
{
    UE_LOG(LogTemp, Warning, TEXT("开始执行技能"));

    // 模拟技能执行
    // ...

    // 执行回调
    if (Callback)
    {
        Callback();
    }
}
```

使用：

```cpp
ExecuteSkill(&OnSkillFinished);
```

执行流程：

```mermaid
sequenceDiagram
    participant A as 角色模块
    participant B as 技能模块

    A->>B: ExecuteSkill(OnSkillFinished)
    B->>B: 执行技能逻辑
    B->>B: 技能执行完成
    B->>A: 调用 OnSkillFinished()
    A->>A: 恢复角色状态
```

回调的核心价值是降低模块之间的耦合。

技能模块只需要知道回调函数的类型，无需了解回调函数内部具体做了什么。

另外，**回调不一定是异步的**。上面的例子就是同步回调。

---

# 九、手写一个简易 UE 委托

理解这一部分，就能真正理解 UE5 为什么需要传递 `this` 和成员函数指针。

假设需要实现角色受伤回调。

## 9.1 最简单的成员函数回调

```cpp
class FCharacter
{
public:

    void OnDamage(float Damage)
    {
        UE_LOG(LogTemp, Warning,
            TEXT("受到伤害：%f"), Damage);
    }
};
```

实现一个简易委托：

```cpp
class FSimpleDamageDelegate
{
public:

    // 定义成员函数指针类型
    using FFuncPtr = void (FCharacter::*)(float);

private:

    // 保存执行函数的对象
    FCharacter* Object = nullptr;

    // 保存需要执行的成员函数
    FFuncPtr Function = nullptr;

public:

    // 绑定对象和成员函数
    void Bind(FCharacter* InObject, FFuncPtr InFunction)
    {
        Object = InObject;
        Function = InFunction;
    }

    // 执行回调
    void ExecuteIfBound(float Damage)
    {
        if (Object && Function)
        {
            (Object->*Function)(Damage);
        }
    }

    // 解除绑定
    void Unbind()
    {
        Object = nullptr;
        Function = nullptr;
    }
};
```

使用：

```cpp
FCharacter Player;

FSimpleDamageDelegate Delegate;

// 绑定
Delegate.Bind(&Player, &FCharacter::OnDamage);

// 执行
Delegate.ExecuteIfBound(100.0f);

// 解除绑定
Delegate.Unbind();
```

## 9.2 内部结构

```mermaid
flowchart TD
    A["FSimpleDamageDelegate"]

    A --> B["Object<br/>对象指针"]
    A --> C["Function<br/>成员函数指针"]

    B --> D["Player 对象"]
    C --> E["FCharacter::OnDamage"]

    D --> F["执行成员函数"]
    E --> F

    F --> G["Player.OnDamage(100)"]
```

核心代码只有一行：

```cpp
(Object->*Function)(Damage);
```

再对比 UE5 的写法：

```cpp
OnDamage.BindUObject(this, &AMyCharacter::HandleDamage);
```

是不是就很容易理解了？

UE 原生委托在这个基础上进一步提供了模板类型推导、不同绑定方式、弱引用、额外参数、生命周期检查等功能。

上面的手写版本仅用于演示原理，直接保存裸指针无法判断对象是否已经销毁。

---

# 十、UE5 委托 Delegate 的底层原理

## 10.1 UE5 常用委托分类

| 委托类型 | 声明宏 | 支持多个监听者 | 支持返回值 | 反射支持 |
|---|---|---|---|---|
| 单播委托 | `DECLARE_DELEGATE` | 否 | 可以 | 否 |
| 多播委托 | `DECLARE_MULTICAST_DELEGATE` | 是 | 否 | 否 |
| 动态单播委托 | `DECLARE_DYNAMIC_DELEGATE` | 否 | 可以 | 是 |
| 动态多播委托 | `DECLARE_DYNAMIC_MULTICAST_DELEGATE` | 是 | 否 | 是 |

支持返回值的单播委托需要使用相应的 `RetVal` 宏。

---

## 10.2 单播委托

单播委托同一时间保存一个绑定目标。

```cpp
// 声明一个参数为 float 的单播委托
DECLARE_DELEGATE_OneParam(FOnDamage, float);
```

定义委托变量：

```cpp
FOnDamage OnDamage;
```

定义回调函数：

```cpp
void AMyCharacter::HandleDamage(float Damage)
{
    UE_LOG(LogTemp, Warning,
        TEXT("受到伤害：%f"), Damage);
}
```

绑定：

```cpp
OnDamage.BindUObject(
    this,
    &AMyCharacter::HandleDamage
);
```

执行：

```cpp
OnDamage.ExecuteIfBound(100.0f);
```

解除绑定：

```cpp
OnDamage.Unbind();
```

### 常用方法

| 方法 | 作用 |
|---|---|
| `BindUObject()` | 绑定 UObject 成员函数 |
| `BindStatic()` | 绑定全局函数或静态函数 |
| `BindRaw()` | 绑定普通 C++ 对象裸指针 |
| `BindSP()` | 绑定共享指针管理的对象 |
| `BindLambda()` | 绑定 Lambda |
| `BindWeakLambda()` | 绑定带 UObject 弱引用检查的 Lambda |
| `BindUFunction()` | 通过反射函数名称绑定 |
| `IsBound()` | 判断是否可执行 |
| `Execute()` | 执行委托 |
| `ExecuteIfBound()` | 有效时执行，适用于无返回值委托 |
| `Unbind()` | 解除绑定 |

Epic 官方文档说明了不同绑定方式对应的对象管理机制，其中 `BindUObject` 和 `BindSP` 会使用弱引用，而 `BindRaw` 不提供相应的生命周期保护。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/delegates-and-lambda-functions-in-unreal-engine?utm_source=chatgpt.com)

---

## 10.3 BindUObject 源码原理

重点关注以下引擎源码文件：

| 源码文件 | 主要作用 |
|---|---|
| `Delegate.h` | 委托声明及基础接口 |
| `DelegateSignatureImpl.inl` | 委托绑定、执行相关实现 |
| `DelegateInstancesImpl.h` | 不同委托实例的实现 |
| `DelegateInstanceInterface.h` | 委托实例接口及成员函数类型辅助模板 |
| `MulticastDelegateBase.h` | 多播委托管理 |
| `ScriptDelegates.h` | 动态委托与反射调用 |

不同 UE5 版本的具体实现可能存在差异。

以这行代码为例：

```cpp
OnDamage.BindUObject(
    this,
    &AMyCharacter::HandleDamage
);
```

UE 中 `BindUObject` 的模板接口会使用 `TMemFunPtrType` 构造成员函数指针类型。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TDelegateRegistration_InRetValTy-/BindUObject?lang=en-US\&utm_source=chatgpt.com)

简化后的源码结构如下，主要用于展示类型推导过程。

```cpp
template<typename UserClass>
void BindUObject(
    UserClass* InObject,
    typename TMemFunPtrType<
        false,
        UserClass,
        void(float)
    >::Type InFunction
);
```

这里最难理解的是：

```cpp
TMemFunPtrType<
    false,
    UserClass,
    void(float)
>::Type
```

它的作用就是根据模板参数生成对应的成员函数指针类型。

简化实现：

```cpp
// 主模板
template<
    bool bConst,
    typename Class,
    typename FuncType
>
struct TMemFunPtrType;


// 普通成员函数版本
template<
    typename Class,
    typename RetType,
    typename... Args
>
struct TMemFunPtrType<
    false,
    Class,
    RetType(Args...)
>
{
    using Type = RetType (Class::*)(Args...);
};


// const 成员函数版本
template<
    typename Class,
    typename RetType,
    typename... Args
>
struct TMemFunPtrType<
    true,
    Class,
    RetType(Args...)
>
{
    using Type = RetType (Class::*)(Args...) const;
};
```

当传入：

```cpp
TMemFunPtrType<
    false,
    AMyCharacter,
    void(float)
>::Type
```

最终得到：

```cpp
void (AMyCharacter::*)(float)
```

因此可以将本例中的 `BindUObject` 理解为：

```cpp
void BindUObject(
    AMyCharacter* Object,
    void (AMyCharacter::*Function)(float)
);
```

这就是 UE 委托背后的 C++ 模板和成员函数指针原理。

---

## 10.4 BindUObject 如何保证对象安全

假设委托内部直接保存裸指针：

```cpp
AMyCharacter* Object;
```

如果角色被销毁，指针可能变成悬空指针。

```cpp
(Object->*Function)(Damage);
```

此时继续调用就可能崩溃。

UE 的 `BindUObject` 会对绑定目标使用弱引用。

可以用下面的伪代码理解其核心机制：

```cpp
template<typename UserClass>
class TSimpleUObjectDelegate
{
public:

    using FMethodPtr = void (UserClass::*)(float);

private:

    // 弱对象指针，不阻止 UObject 被 GC
    TWeakObjectPtr<UserClass> Object;

    // 成员函数指针
    FMethodPtr Method = nullptr;

public:

    void Bind(UserClass* InObject, FMethodPtr InMethod)
    {
        Object = InObject;
        Method = InMethod;
    }

    void ExecuteIfBound(float Damage)
    {
        // 获取仍然有效的 UObject
        UserClass* ValidObject = Object.Get();

        if (ValidObject && Method)
        {
            (ValidObject->*Method)(Damage);
        }
    }
};
```

执行流程：

```mermaid
flowchart TD
    A["ExecuteIfBound"] --> B["获取弱引用对象"]
    B --> C{"对象仍然有效？"}
    C -->|否| D["跳过执行"]
    C -->|是| E{"成员函数是否有效？"}
    E -->|否| D
    E -->|是| F["调用成员函数"]
```

需要重点记住：

- `BindUObject` 不会阻止 UObject 被 GC。
- UObject 被销毁后，弱引用能够检测到失效。
- `ExecuteIfBound()` 可以避免对失效绑定执行回调。
- `BindRaw()` 无法自动检测普通 C++ 对象是否已经被释放。
- 弱引用检查不能替代线程安全管理。

### 面试重点

**委托绑定一个 UObject 后，会导致这个 UObject 无法被 GC 回收吗？**

通过 `BindUObject` 进行绑定时不会，因为其对目标对象保存的是弱引用。

---

## 10.5 委托的额外绑定参数 Payload

这是 UE 委托非常实用的功能。

```cpp
DECLARE_DELEGATE_OneParam(FOnHit, float);

FOnHit OnHit;
```

定义回调函数：

```cpp
void AMyCharacter::HandleHit(
    float Damage,
    int32 SkillID,
    bool bCritical
)
{
    UE_LOG(LogTemp, Warning,
        TEXT("技能ID：%d，伤害：%f，暴击：%d"),
        SkillID,
        Damage,
        bCritical);
}
```

绑定时提前传入部分参数：

```cpp
OnHit.BindUObject(
    this,
    &AMyCharacter::HandleHit,
    1001,   // 提前绑定技能ID
    true    // 提前绑定暴击状态
);
```

执行时只需要传入委托声明的参数：

```cpp
OnHit.ExecuteIfBound(200.0f);
```

最终相当于执行：

```cpp
HandleHit(200.0f, 1001, true);
```

| 参数 | 来源 |
|---|---|
| `Damage` | 执行委托时传入 |
| `SkillID` | 绑定委托时保存 |
| `bCritical` | 绑定委托时保存 |

UE 原生委托支持这种 Payload（额外绑定参数）机制，额外参数放在委托执行参数之后，动态委托不支持这一自动机制。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/delegates-and-lambda-functions-in-unreal-engine?utm_source=chatgpt.com)

---

# 十一、多播委托 Multicast Delegate

普通函数指针一次只能保存一个目标函数。

但是动作游戏中，角色死亡可能需要同时通知多个模块。

- UI 更新血条。
- 任务系统更新击杀数量。
- 掉落系统生成奖励。
- 音效系统播放死亡音效。
- 特效系统播放死亡特效。

此时适合使用多播委托。

```mermaid
flowchart TD
    A["角色死亡"] --> B["OnDeath.Broadcast()"]

    B --> C["UI 系统"]
    B --> D["任务系统"]
    B --> E["掉落系统"]
    B --> F["音效系统"]
    B --> G["特效系统"]
```

## 11.1 使用示例

```cpp
// 声明多播委托
DECLARE_MULTICAST_DELEGATE_OneParam(
    FOnCharacterDeath,
    AActor*
);
```

定义：

```cpp
FOnCharacterDeath OnDeath;
```

不同模块监听：

```cpp
OnDeath.AddUObject(
    UIManager,
    &UUIManager::HandleDeath
);

OnDeath.AddUObject(
    QuestManager,
    &UQuestManager::HandleDeath
);

OnDeath.AddUObject(
    DropManager,
    &UDropManager::HandleDeath
);
```

角色死亡时广播：

```cpp
OnDeath.Broadcast(this);
```

---

## 11.2 多播委托的底层原理

从概念上可以理解为维护一个委托实例列表。

```cpp
// 教学用简化模型
TArray<FOnDamage> InvocationList;
```

广播时：

```cpp
void Broadcast(float Damage)
{
    for (FOnDamage& Delegate : InvocationList)
    {
        Delegate.ExecuteIfBound(Damage);
    }
}
```

实际 UE 源码还需要处理：

- 已失效的对象。
- 委托实例的存储。
- 广播过程中增加、移除监听者。
- 调用列表锁定。
- 无效绑定的清理。

## 11.3 FDelegateHandle

多播委托注册后通常会返回一个句柄，用于精确解除绑定。

```cpp
FDelegateHandle DeathHandle;
```

绑定：

```cpp
DeathHandle = OnDeath.AddUObject(
    this,
    &AMyCharacter::HandleDeath
);
```

解除：

```cpp
OnDeath.Remove(DeathHandle);

DeathHandle.Reset();
```

也可以移除与指定对象关联的绑定：

```cpp
OnDeath.RemoveAll(this);
```

注意，普通 `AddLambda([this]...)` 不会因为捕获了 `this` 就自动成为与该对象关联的绑定。

### 多播委托的三个重要特点

1. 不支持返回值。
2. 可以在没有监听者的情况下调用 `Broadcast()`。
3. 不保证回调执行顺序。

这些行为在 Epic 的多播委托文档中有明确说明。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/multicast-delegates-in-unreal-engine?utm_source=chatgpt.com)

因此，对于需要严格执行顺序的伤害计算过程，例如先计算防御、再计算暴击、最后扣除生命值，建议使用明确的计算流程。完成伤害结算后，再通过多播委托通知其他系统。

---

# 十二、动态委托与函数指针的关系

这是 UE5 面试中非常值得深入掌握的部分。

## 12.1 动态多播委托

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(
    FOnHealthChanged,
    float,
    NewHealth
);
```

在角色类中定义：

```cpp
UPROPERTY(BlueprintAssignable)
FOnHealthChanged OnHealthChanged;
```

定义回调函数：

```cpp
UFUNCTION()
void HandleHealthChanged(float NewHealth);
```

绑定：

```cpp
OnHealthChanged.AddDynamic(
    this,
    &AMyCharacter::HandleHealthChanged
);
```

广播：

```cpp
OnHealthChanged.Broadcast(80.0f);
```

解除绑定：

```cpp
OnHealthChanged.RemoveDynamic(
    this,
    &AMyCharacter::HandleHealthChanged
);
```

---

## 12.2 为什么 AddDynamic 必须使用 UFUNCTION

观察：

```cpp
OnHealthChanged.AddDynamic(
    this,
    &AMyCharacter::HandleHealthChanged
);
```

表面看起来它同样传递了成员函数指针。

但动态委托还需要支持：

- 蓝图绑定。
- UE 反射。
- 按函数名称查找。
- 序列化。

因此，其核心调用信息包含对象弱引用和函数名称。

```cpp
// 简化的动态委托结构
struct FSimpleScriptDelegate
{
    FWeakObjectPtr Object;

    FName FunctionName;
};
```

UE 的 `TScriptDelegate` 中确实存在对应的 `Object` 和 `FunctionName` 成员。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/UObject/TScriptDelegate?application_version=5.5\&utm_source=chatgpt.com)

### AddDynamic 宏的原理

简化理解如下：

```cpp
#define AddDynamic(UserObject, FuncName) \
    __Internal_AddDynamic(               \
        UserObject,                      \
        FuncName,                        \
        STATIC_FUNCTION_FNAME(TEXT(#FuncName)) \
    )
```

该宏会帮助生成函数名称，同时借助成员函数指针进行编译期类型检查。

因此：

```cpp
OnDeath.AddDynamic(
    this,
    &AMyCharacter::HandleDeath
);
```

可以概念性地理解为：

```cpp
__Internal_AddDynamic(
    this,
    &AMyCharacter::HandleDeath,
    FName(TEXT("HandleDeath"))
);
```

动态委托执行时，可以简化理解为：

```cpp
// 反射调用示意代码
UObject* Target = Object.Get();

if (Target)
{
    UFunction* Function =
        Target->FindFunction(FunctionName);

    if (Function)
    {
        Target->ProcessEvent(Function, Params);
    }
}
```

其中 `Params` 必须符合目标函数的反射参数布局。

如果没有添加 `UFUNCTION()`，普通 C++ 函数通常不会被注册进 UE 反射系统，动态委托自然无法通过反射找到它。

---

## 12.3 普通委托与动态委托的调用流程

```mermaid
flowchart TD
    A["委托触发"] --> B["原生 UObject 成员绑定"]
    A --> C["动态委托"]

    B --> D["获取弱引用对象"]
    D --> E["通过成员函数指针调用"]

    C --> F["获取对象及函数名称"]
    F --> G["查找 UFunction"]
    G --> H["ProcessEvent"]
    H --> I["执行 C++ 或蓝图逻辑"]
```

| 对比项 | 原生委托 BindUObject | 动态委托 AddDynamic |
|---|---|---|
| 主要调用依据 | 成员函数指针 | 对象和函数名称 |
| 是否依赖反射 | 否 | 是 |
| 是否要求 UFUNCTION | 否 | 是 |
| 蓝图直接绑定 | 不支持 | 支持相应的蓝图暴露方式 |
| 序列化支持 | 通常不支持 | 支持 |
| 调用开销 | 通常较低 | 通常较高 |
| Lambda 直接绑定 | 支持相应接口 | 不支持 |
| 额外绑定参数 | 支持 | 不支持自动 Payload |

### 项目中的选择

- 高频战斗逻辑通知，优先考虑原生委托。
- 需要蓝图监听的 UI 事件，适合动态多播委托。
- 需要设计师进行蓝图配置的事件，可以使用动态委托。
- 单纯的 C++ 函数调用，无需额外引入反射。

---

# 十三、Lambda 与函数指针的关系

## 13.1 无捕获 Lambda

```cpp
auto Attack = []()
{
    UE_LOG(LogTemp, Warning, TEXT("执行攻击"));
};
```

调用：

```cpp
Attack();
```

无捕获 Lambda 可以转换为签名匹配的普通函数指针。

```cpp
using FAttackFunc = void (*)();

FAttackFunc Func = []()
{
    UE_LOG(LogTemp, Warning, TEXT("执行攻击"));
};

Func();
```

---

## 13.2 有捕获 Lambda

```cpp
float Damage = 100.0f;

auto Attack = [Damage]()
{
    UE_LOG(LogTemp, Warning,
        TEXT("伤害：%f"), Damage);
};
```

这种 Lambda 捕获了外部变量，需要存储额外状态。

因此无法直接转换为普通函数指针。[cppreference.com](https://en.cppreference.com/cpp/language/lambda%20?utm_source=chatgpt.com)

```cpp
using FAttackFunc = void (*)();

// 编译错误
// FAttackFunc Func = [Damage]()
// {
//     UE_LOG(LogTemp, Warning, TEXT("%f"), Damage);
// };
```

## 13.3 Lambda 的底层原理

例如：

```cpp
float Damage = 100.0f;

auto Attack = [Damage]()
{
    UE_LOG(LogTemp, Warning,
        TEXT("伤害：%f"), Damage);
};
```

编译器生成的闭包类型可以大致理解为：

```cpp
class FAttackLambda
{
private:

    // 捕获的变量
    float Damage;

public:

    FAttackLambda(float InDamage)
        : Damage(InDamage)
    {
    }

    // 重载函数调用运算符
    void operator()() const
    {
        UE_LOG(LogTemp, Warning,
            TEXT("伤害：%f"), Damage);
    }
};
```

使用：

```cpp
FAttackLambda Attack(100.0f);

Attack();
```

因此，Lambda 的本质可以理解为编译器生成的匿名闭包对象（Closure Object）。

---

# 十四、TFunction、TFunctionRef、TUniqueFunction

UE5 中经常使用这些类型来封装回调。

头文件：

```cpp
#include "Templates/Function.h"
```

## 14.1 TFunction

`TFunction` 是 UE 中类似 `std::function` 的可调用对象封装。

```cpp
TFunction<void(float)> DamageCallback;
```

绑定普通函数：

```cpp
DamageCallback = &TakeDamageValue;
```

绑定带捕获的 Lambda：

```cpp
float Multiplier = 2.0f;

DamageCallback = [Multiplier](float Damage)
{
    float FinalDamage = Damage * Multiplier;

    UE_LOG(LogTemp, Warning,
        TEXT("最终伤害：%f"), FinalDamage);
};
```

调用：

```cpp
if (DamageCallback)
{
    DamageCallback(100.0f);
}
```

输出：

```text
最终伤害：200.000000
```

### TFunction 的核心原理

主要使用类型擦除（Type Erasure）机制，将不同类型的可调用对象封装成统一的调用接口。

```mermaid
flowchart TD
    A["普通函数指针"] --> D["TFunction"]
    B["Lambda 闭包对象"] --> D
    C["仿函数对象"] --> D

    D --> E["统一函数签名"]
    E --> F["Callback(100.0f)"]
```

它可以拥有所保存的可调用对象，并支持拷贝。具体存储开销取决于可调用对象的类型和大小。

---

## 14.2 TFunctionRef

`TFunctionRef` 是非拥有型的可调用对象引用。

非常适合临时传递回调参数。

```cpp
void ForEachDamage(
    const TArray<float>& Damages,
    TFunctionRef<void(float)> Callback
)
{
    for (float Damage : Damages)
    {
        Callback(Damage);
    }
}
```

调用：

```cpp
TArray<float> Damages = {
    100.0f,
    200.0f,
    300.0f
};

float TotalDamage = 0.0f;

ForEachDamage(
    Damages,
    [&TotalDamage](float Damage)
    {
        TotalDamage += Damage;
    }
);
```

最终：

```cpp
TotalDamage == 600.0f;
```

`TFunctionRef` 不拥有目标对象，因此不应该随意将临时回调保存到成员变量中，等待后续异步执行。

---

## 14.3 TUniqueFunction

`TUniqueFunction` 可以保存仅支持移动、无法拷贝的可调用对象。

例如 Lambda 捕获了 `TUniquePtr`：

```cpp
TUniquePtr<int32> Data = MakeUnique<int32>(100);

TUniqueFunction<void()> Callback =
    [Data = MoveTemp(Data)]()
    {
        UE_LOG(LogTemp, Warning,
            TEXT("数据：%d"), *Data);
    };
```

可以执行：

```cpp
Callback();
```

可以移动：

```cpp
TUniqueFunction<void()> Other = MoveTemp(Callback);
```

不能拷贝：

```cpp
// 编译错误
// TUniqueFunction<void()> Other = Callback;
```

这些类型的所有权与拷贝语义是选型时最重要的区别。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TFunctionRef_Ret_ParamTypes?utm_source=chatgpt.com)

## 14.4 三者区别

| 对比项 | TFunction | TFunctionRef | TUniqueFunction |
|---|---|---|---|
| 是否拥有可调用对象 | 是 | 否 | 是 |
| 是否支持拷贝 | 是 | 是，仅复制引用 | 否 |
| 是否支持移动 | 是 | 无需转移所有权 | 是 |
| 支持捕获 Lambda | 是 | 是 | 是 |
| 可绑定仅移动对象 | 否 | 可以借用 | 是 |
| 适合长期保存 | 是 | 通常不适合 | 是 |
| 适合临时函数参数 | 可以 | 非常适合 | 视所有权需求而定 |
| 自动保护 UObject | 否 | 否 | 否 |

---

# 十五、UE5 实战：定时器中的函数指针

例如动作游戏中的闪避无敌帧。

## 15.1 常见写法

在角色类中定义：

```cpp
// 无敌状态
bool bInvincible = false;

// 定时器句柄
FTimerHandle InvincibleTimerHandle;

// 开始闪避
void StartDodge();

// 结束无敌
void EndInvincible();
```

实现：

```cpp
void AMyCharacter::StartDodge()
{
    // 开启无敌
    bInvincible = true;

    // 0.3 秒后关闭无敌
    GetWorldTimerManager().SetTimer(
        InvincibleTimerHandle,
        this,
        &AMyCharacter::EndInvincible,
        0.3f,
        false
    );
}

void AMyCharacter::EndInvincible()
{
    bInvincible = false;
}
```

## 15.2 参数分析

```cpp
GetWorldTimerManager().SetTimer(
    InvincibleTimerHandle,
    this,
    &AMyCharacter::EndInvincible,
    0.3f,
    false
);
```

| 参数 | 含义 |
|---|---|
| `InvincibleTimerHandle` | 定时器句柄 |
| `this` | 执行回调的对象 |
| `&AMyCharacter::EndInvincible` | 成员函数指针 |
| `0.3f` | 定时时间 |
| `false` | 是否循环 |

其成员函数指针类型为：

```cpp
void (AMyCharacter::*)()
```

## 15.3 底层执行流程

```mermaid
sequenceDiagram
    participant C as Character
    participant T as TimerManager
    participant D as TimerDelegate

    C->>T: SetTimer(this, EndInvincible, 0.3)
    T->>D: 保存对象绑定及成员函数
    T->>T: Tick 更新定时器
    T->>T: 到达触发时间
    T->>D: 执行回调
    D->>C: EndInvincible()
    C->>C: bInvincible = false
```

通过对象成员函数方式设置的 Gameplay Timer，在目标对象提前销毁时会自动取消。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-timers-in-unreal-engine?utm_source=chatgpt.com)

注意，实际触发时间仍然受游戏 Tick、帧率等因素影响。

对于要求严格对应动画帧的闪避无敌窗口，还需要考虑动画时间轴、技能状态以及服务器权威判定。

---

# 十六、UE5 实战：使用函数指针实现技能分发表

假设正在开发类似鸣潮的动作战斗系统。

角色拥有以下技能：

| 技能ID | 技能 |
|---|---|
| 1001 | 普通攻击 |
| 1002 | 重击 |
| 1003 | 闪避 |
| 1004 | 小技能 |
| 1005 | 大招 |

## 16.1 常规 switch 写法

```cpp
void AMyCharacter::ExecuteSkill(int32 SkillID)
{
    switch (SkillID)
    {
        case 1001:
            NormalAttack();
            break;

        case 1002:
            HeavyAttack();
            break;

        case 1003:
            Dodge();
            break;

        case 1004:
            Skill();
            break;

        case 1005:
            Ultimate();
            break;

        default:
            break;
    }
}
```

## 16.2 使用成员函数指针 + TMap

在角色类中定义：

```cpp
// 定义技能成员函数指针类型
using FSkillFunc = void (AMyCharacter::*)();

// 技能ID映射到成员函数
TMap<int32, FSkillFunc> SkillMap;
```

初始化：

```cpp
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    SkillMap.Add(1001, &AMyCharacter::NormalAttack);
    SkillMap.Add(1002, &AMyCharacter::HeavyAttack);
    SkillMap.Add(1003, &AMyCharacter::Dodge);
    SkillMap.Add(1004, &AMyCharacter::Skill);
    SkillMap.Add(1005, &AMyCharacter::Ultimate);
}
```

执行技能：

```cpp
void AMyCharacter::ExecuteSkill(int32 SkillID)
{
    // Find 返回指向 Value 的指针
    const FSkillFunc* FoundFunc = SkillMap.Find(SkillID);

    if (FoundFunc && *FoundFunc)
    {
        // 取出成员函数指针
        FSkillFunc Func = *FoundFunc;

        // 当前角色执行目标技能
        (this->*Func)();
    }
}
```

调用：

```cpp
ExecuteSkill(1001); // 普通攻击

ExecuteSkill(1003); // 闪避

ExecuteSkill(1005); // 大招
```

执行流程：

```mermaid
flowchart TD
    A["输入 SkillID = 1003"] --> B["SkillMap.Find"]
    B --> C{"找到对应函数？"}
    C -->|否| D["忽略或记录错误"]
    C -->|是| E["获取成员函数指针"]
    E --> F["通过 this 调用"]
    F --> G["Dodge 闪避"]
```

### 实际商业项目中的注意事项

- `TMap` 查询不一定比 `switch` 更快。
- 小型固定分支使用 `switch` 通常非常合理。
- 大量角色共用同一张函数表时，可以考虑共享只读函数表，减少重复存储。
- 普通 C++ 成员函数指针不能直接作为反射属性交给蓝图或 DataTable 配置。
- 大型技能系统通常还需要结合 GAS、GameplayTag、技能配置、资源加载和技能实例管理。

函数分发表更适合处理固定的底层行为分发，例如攻击类型、状态处理、协议消息处理等。

---

# 十七、函数指针与虚函数的关系

## 17.1 普通成员函数指针可以指向虚函数吗

可以。

```cpp
class FCharacter
{
public:

    virtual void Attack()
    {
        UE_LOG(LogTemp, Warning, TEXT("普通角色攻击"));
    }
};

class FBoss : public FCharacter
{
public:

    virtual void Attack() override
    {
        UE_LOG(LogTemp, Warning, TEXT("Boss 攻击"));
    }
};
```

定义成员函数指针：

```cpp
using FAttackFunc = void (FCharacter::*)();

FAttackFunc Func = &FCharacter::Attack;
```

调用：

```cpp
FBoss Boss;

FCharacter* Character = &Boss;

(Character->*Func)();
```

输出：

```text
Boss 攻击
```

虽然成员函数指针是从父类的 `Attack` 获取的，但虚函数仍然遵循动态多态机制。[Microsoft Learn](https://learn.microsoft.com/en-us/cpp/cpp/pointers-to-members?view=msvc-180\&utm_source=chatgpt.com)

## 17.2 常见底层实现

```mermaid
flowchart TD
    A["FCharacter* 指向 FBoss 对象"]
    B["成员函数指针<br/>FCharacter::Attack"]

    A --> C["获取对象中的虚表指针"]
    B --> D["确定虚函数对应的槽位"]

    C --> E["FBoss 虚函数表"]
    D --> E

    E --> F["FBoss::Attack"]
```

这是常见 ABI 下的概念模型，具体实现由编译器决定。

## 17.3 函数指针与虚函数的区别

| 对比项 | 函数指针 | 虚函数 |
|---|---|---|
| 核心目的 | 动态选择调用目标 | 实现运行时多态 |
| 是否需要继承 | 不需要 | 通常需要 |
| 是否可以运行时更换 | 可以重新赋值 | 由对象动态类型决定 |
| 常见底层机制 | 间接调用 | 虚函数表间接调用 |
| 典型应用 | 回调、事件、函数分发 | 角色行为重写、接口实现 |
| 是否能结合使用 | 可以 | 可以 |

---

# 十八、函数指针占用多少内存

这是一个非常容易答错的面试问题。

## 18.1 普通函数指针大小

在常见的 Windows x64 环境下：

```cpp
using FFunc = void (*)();

UE_LOG(LogTemp, Warning,
    TEXT("Size = %d"),
    static_cast<int32>(sizeof(FFunc)));
```

通常输出：

```text
Size = 8
```

## 18.2 成员函数指针大小

```cpp
using FMemberFunc = void (AMyCharacter::*)();

UE_LOG(LogTemp, Warning,
    TEXT("Size = %d"),
    static_cast<int32>(sizeof(FMemberFunc)));
```

成员函数指针的大小可能与普通指针不同。

原因包括：

- 多重继承。
- 虚继承。
- `this` 指针偏移调整。
- 虚函数定位信息。
- 编译器采用的 ABI 和编译选项。

某些实现中的成员函数指针可以概念性地理解为：

```cpp
// 仅用于理解，并非统一的真实内存布局
struct FMemberFunctionPointer
{
    // 函数定位信息
    uintptr_t FunctionInfo;

    // this 指针调整量
    intptr_t ThisAdjustment;
};
```

MSVC 的成员指针表示方式就可能受到继承模型和编译选项影响。[Microsoft Learn](https://learn.microsoft.com/en-us/cpp/preprocessor/pointers-to-members?view=msvc-180\&utm_source=chatgpt.com)

### 面试标准回答

64 位平台普通函数指针通常为 8 字节，但成员函数指针大小由编译器、ABI、继承结构等决定，不能一概而论，应通过 `sizeof` 验证。

---

# 十九、UE5 函数指针常见崩溃问题

## 19.1 调用空函数指针

错误：

```cpp
void (*Func)() = nullptr;

Func(); // 未定义行为，可能崩溃
```

正确：

```cpp
if (Func)
{
    Func();
}
```

---

## 19.2 成员函数绑定的对象已经销毁

```cpp
FCharacter* Character = new FCharacter();

auto Func = &FCharacter::Attack;

delete Character;

// 悬空指针，可能崩溃
(Character->*Func)();
```

这里的 `FCharacter` 是普通 C++ 类。

对于 UE 的 UObject，应遵循 UObject 创建及 GC 管理机制，避免使用普通 `new/delete` 管理其生命周期。

适合的解决方案包括：

- UObject 使用 `BindUObject`。
- 普通共享对象使用 `BindSP`。
- 普通裸指针对象在销毁前主动解除绑定。

---

## 19.3 Lambda 捕获 this 后发生崩溃

这是 UE5 异步开发中非常常见的问题。

危险写法：

```cpp
TFunction<void()> Callback = [this]()
{
    Attack();
};
```

如果回调延迟执行，而角色已经被销毁：

```cpp
Callback();
```

就可能访问已经失效的 `this`。

### 推荐写法

```cpp
// 保存当前角色的弱引用
TWeakObjectPtr<AMyCharacter> WeakThis(this);

TFunction<void()> Callback = [WeakThis]()
{
    // 获取仍然有效的对象
    if (AMyCharacter* Character = WeakThis.Get())
    {
        Character->Attack();
    }
};
```

或者使用 UE 委托：

```cpp
OnAttack.BindWeakLambda(
    this,
    [this]()
    {
        Attack();
    }
);
```

这里假设回调在游戏线程执行。异步工作线程访问 UObject 时，还要处理线程切换问题。

---

## 19.4 捕获局部变量引用

错误示例：

```cpp
TFunction<void()> CreateCallback()
{
    int32 Damage = 100;

    return [&Damage]()
    {
        UE_LOG(LogTemp, Warning,
            TEXT("%d"), Damage);
    };
}
```

函数返回之后，局部变量 `Damage` 已经被销毁。

Lambda 保存的引用失效。

正确写法：

```cpp
TFunction<void()> CreateCallback()
{
    int32 Damage = 100;

    // 按值捕获
    return [Damage]()
    {
        UE_LOG(LogTemp, Warning,
            TEXT("%d"), Damage);
    };
}
```

---

## 19.5 委托重复绑定

例如，每次进入战斗都执行：

```cpp
OnDeath.AddUObject(
    this,
    &AMyCharacter::HandleDeath
);
```

多次进入战斗后，就可能出现一次死亡事件执行多次回调的问题。

解决方法：

```cpp
// 移除之前的绑定
if (DeathHandle.IsValid())
{
    OnDeath.Remove(DeathHandle);
    DeathHandle.Reset();
}

// 重新绑定
DeathHandle = OnDeath.AddUObject(
    this,
    &AMyCharacter::HandleDeath
);
```

对于动态多播委托，可以使用：

```cpp
OnDeath.AddUniqueDynamic(
    this,
    &AMyCharacter::HandleDeath
);
```

如果监听对象仍然存活，但业务上已经不应该接收事件，也应主动解除绑定，例如 UI 关闭、角色退出战斗或者组件停用时。

---

# 二十、各种回调方式的性能对比

下面是常见情况下的定性分析，实际性能取决于编译优化、平台、调用目标和监听者数量。

| 调用方式 | 相对开销 | 主要原因 |
|---|---|---|
| 普通直接函数调用 | 很低 | 有机会直接内联 |
| 静态函数直接调用 | 很低 | 有机会直接内联 |
| 直接调用具体 Lambda | 很低 | 编译器知道闭包类型 |
| 普通函数指针 | 较低 | 可能发生间接调用 |
| 成员函数指针 | 较低 | 间接调用及可能的对象调整 |
| 虚函数 | 较低 | 可能需要查找虚表 |
| TFunctionRef | 较低 | 类型擦除后的间接调用 |
| TFunction | 视情况而定 | 类型擦除及对象存储管理 |
| 原生单播委托 | 视情况而定 | 绑定实例、有效性检查等 |
| 原生多播委托 | 随监听者增加 | 遍历调用列表 |
| 动态委托 | 通常较高 | 反射、参数封装及事件调用 |

## 20.1 为什么函数指针可能比直接调用慢

直接调用：

```cpp
Attack();
```

编译器明确知道目标函数，可能将其内联。

```cpp
FuncPtr();
```

如果运行时才能确定 `FuncPtr` 指向的函数，就需要进行间接调用。

可能产生：

- 间接分支预测开销。
- 函数内联受限。
- 指令缓存局部性下降。
- 编译器跨函数优化受限。

如果编译器能够确定函数指针的实际目标，也可能将其优化为直接调用甚至内联。

## 20.2 动作游戏中的优化建议

假设存在一万只怪物，每帧都需要进行状态更新。

```cpp
for (FMonster& Monster : Monsters)
{
    Monster.Update(DeltaTime);
}
```

如果每只怪物的每个简单计算都要通过动态委托和反射执行，额外开销可能会比较明显。

建议：

| 场景 | 推荐方案 |
|---|---|
| 每帧伤害公式计算 | 普通函数、静态函数或模板 |
| 高频状态更新 | 直接函数调用、批处理 |
| 固定行为分发表 | 函数指针 |
| 临时执行自定义逻辑 | `TFunctionRef` |
| 保存异步回调 | `TFunction`、`TUniqueFunction` 或 UE 委托 |
| 战斗事件通知 | 原生多播委托 |
| UI 蓝图事件通知 | 动态多播委托 |
| UObject 生命周期相关回调 | `BindUObject`、弱引用绑定 |

具体瓶颈应结合 Unreal Insights 和实际性能测试判断。

---

# 二十一、高频面试题及答案

## 1. 什么是函数指针？

函数指针是指向函数的指针变量，可以保存、传递和调用符合特定类型要求的函数。

主要用于回调机制、事件系统、策略切换和函数分发。

---

## 2. 普通函数指针和成员函数指针有什么区别？

普通函数指针：

```cpp
void (*Func)();
```

成员函数指针：

```cpp
void (AMyCharacter::*Func)();
```

非静态成员函数依赖具体对象，需要通过 `this` 访问成员数据，因此成员函数指针调用时需要提供对象。

---

## 3. 为什么静态成员函数可以使用普通函数指针？

因为静态成员函数没有隐式 `this` 参数，不依赖类的具体实例，其函数类型可以与普通函数指针匹配。

---

## 4. UE 委托为什么要传入 this？

```cpp
Delegate.BindUObject(
    this,
    &AMyCharacter::Attack
);
```

因为成员函数指针只描述执行哪个成员函数，没有指定具体实例。

`this` 用于指定执行函数的对象。

---

## 5. 函数指针和委托有什么区别？

函数指针是 C++ 语言提供的基础机制。

委托是 UE 对可调用对象和回调关系的封装，额外支持：

- 对象绑定。
- 生命周期检查。
- 多播事件。
- Lambda。
- 额外绑定参数。
- 动态反射。
- 蓝图交互。

---

## 6. BindRaw 和 BindUObject 有什么区别？

`BindRaw` 保存普通对象裸指针，无法自动判断目标对象是否已经释放。

`BindUObject` 使用 UObject 弱引用，可以识别对象失效，并配合 `ExecuteIfBound()` 安全地跳过无效绑定。

---

## 7. AddDynamic 为什么需要 UFUNCTION？

动态委托依赖 UE 反射系统，通过对象和函数名称定位目标函数。

`UFUNCTION()` 使函数进入 UE 反射系统，从而允许动态委托查找和调用。

---

## 8. 函数指针可以指向虚函数吗？

可以。

通过成员函数指针调用虚函数时，仍然遵循虚函数的动态分派机制，最终执行对象实际类型对应的重写函数。

---

## 9. Lambda 可以转换为函数指针吗？

无捕获 Lambda 可以转换为签名匹配的普通函数指针。

有捕获 Lambda 需要保存外部状态，因此不能直接转换为普通函数指针，可以使用 `TFunction`、模板或委托进行封装。

---

## 10. TFunction 和 TFunctionRef 有什么区别？

`TFunction` 拥有保存的可调用对象，支持拷贝，适合长期保存回调。

`TFunctionRef` 不拥有目标对象，适合在函数调用期间临时借用回调，必须保证被引用对象的生命周期有效。

---

## 11. 为什么成员函数指针可能大于 8 字节？

成员函数指针可能需要存储函数定位信息、`this` 调整量以及与虚函数调用相关的信息。

具体大小由编译器、ABI 和继承结构决定。

---

## 12. UE 多播委托为什么不支持返回值？

多播委托可以拥有多个监听者，每个监听者都可能返回不同的结果。

UE 多播委托没有提供统一的返回值合并规则，因此其签名不支持返回值。

---

## 13. UE 委托绑定对象后会阻止 GC 吗？

取决于绑定方式。

- `BindUObject` 使用弱引用，不会阻止目标 UObject 被 GC。
- 普通 Lambda 捕获裸 `this` 不会自动建立 GC 强引用。
- Lambda 显式捕获 `TStrongObjectPtr` 等强引用时，可能延长 UObject 生命周期。

---

## 14. 函数指针一定比 switch 快吗？

不一定。

编译器可以将连续的 `switch` 分支优化为跳转表。

函数指针存在间接调用开销，`TMap` 分发还存在哈希计算和查找开销。

应当根据分支数量、扩展需求和性能测试结果选择实现方案。

---

## 15. 如何设计一个安全的异步回调系统？

建议从以下几个方面考虑：

- 使用委托或适当的可调用对象封装。
- UObject 使用弱引用管理回调目标。
- 避免捕获生命周期不足的局部变量引用。
- 支持取消任务和解除绑定。
- 避免重复回调。
- 检查业务状态是否仍然有效。
- 涉及 UObject 操作时正确切换到游戏线程。

---

# 二十二、最终知识体系总结

```mermaid
flowchart TD
    A["C++ 函数调用机制"]

    A --> B["普通函数指针"]
    A --> C["成员函数指针"]
    A --> D["Lambda 闭包"]

    B --> E["静态函数与全局函数"]
    C --> F["对象 + 成员函数"]
    D --> G["捕获数据 + operator()"]

    E --> H["UE 原生委托"]
    F --> H
    G --> H

    H --> I["单播委托"]
    H --> J["多播委托"]

    F --> K["UE 反射机制"]
    K --> L["动态委托"]

    D --> M["TFunction 系列"]

    I --> N["定时器与异步回调"]
    J --> O["战斗事件系统"]
    L --> P["蓝图事件系统"]
```

对于 UE5 游戏客户端开发，建议优先彻底掌握下面这几行代码。

```cpp
// 1. 普通函数指针
using FFunc = void (*)();


// 2. 成员函数指针
using FMemberFunc = void (AMyCharacter::*)();


// 3. 获取成员函数指针
FMemberFunc Func = &AMyCharacter::Attack;


// 4. 调用成员函数指针
(this->*Func)();


// 5. 原生委托绑定
Delegate.BindUObject(this, &AMyCharacter::Attack);


// 6. 原生多播委托绑定
OnAttack.AddUObject(this, &AMyCharacter::Attack);


// 7. 动态多播委托绑定
OnAttackDynamic.AddDynamic(this, &AMyCharacter::Attack);


// 8. Lambda 回调
TFunction<void()> Callback = [this]()
{
    Attack();
};
```

其中第 8 种写法需要保证 `this` 在回调执行时仍然有效。

**最核心的理解是，成员函数指针决定执行哪个函数，`this` 决定由哪个对象执行，而 UE 委托进一步管理这两个信息以及相应的调用和生命周期机制。**
