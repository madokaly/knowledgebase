# UE5 万能引用（Universal Reference）详解

万能引用是 UE5 C++ 中非常重要的底层知识，涉及**模板类型推导、引用折叠、移动语义、完美转发、容器性能优化**等内容。

在阅读 UE5 引擎源码时，经常可以看到这样的代码：

```cpp
template<typename T>
void Func(T&& Value)
{
    OtherFunc(Forward<T>(Value));
}
```

以及：

```cpp
template<typename... ArgsType>
SizeType Emplace(ArgsType&&... Args);
```

这里的 `T&&` 和 `ArgsType&&...` 就涉及万能引用。

尤其是以下 UE5 功能，大量使用了相关技术。

| UE5 功能 | 作用 |
|---|---|
| `Forward<T>()` | 完美转发 |
| `MoveTemp()` | 移动语义转换 |
| `MoveTempIfPossible()` | 更宽松的移动语义转换 |
| `TArray::Emplace()` | 数组原地构造 |
| `TMap::Emplace()` | 键值对原地构造 |
| `MakeShared()` | 创建共享智能指针 |
| `MakeUnique()` | 创建独占智能指针 |
| `TFunction` | 泛型可调用对象封装 |
| `auto&&` | 自动类型推导与引用绑定 |
| `Lambda` | 泛型参数转发 |

---

# 一、什么是万能引用

## 1.1 定义

**万能引用（Universal Reference）**是 C++11 引入的一种特殊引用形式，可以根据传入参数的类型，自动推导为左值引用或者右值引用。

其正式名称是：

**Forwarding Reference（转发引用）**

最典型的写法：

```cpp
template<typename T>
void Test(T&& Value)
{
}
```

它既可以接收左值，也可以接收右值。

```cpp
FString Name = TEXT("Player");

// 传入左值
Test(Name);

// 传入右值
Test(FString(TEXT("Enemy")));

// 传入转换后的右值
Test(MoveTemp(Name));
```

以上三种调用都可以通过编译。

万能引用是 C++ 语言本身提供的机制，UE5 在此基础上封装了自己的 `Forward`、`MoveTemp` 等工具。

---

## 1.2 普通引用、右值引用、万能引用的区别

```cpp
// 普通左值引用
void Test1(FString& Value);

// 常量左值引用
void Test2(const FString& Value);

// 普通右值引用
void Test3(FString&& Value);

// 万能引用
template<typename T>
void Test4(T&& Value);
```

假设存在以下变量：

```cpp
FString A = TEXT("Player");

const FString B = TEXT("Enemy");
```

| 参数类型 | 普通左值 A | 常量左值 B | 临时 FString | MoveTemp(A) |
|---|---|---|---|---|
| `FString&` | ✅ | ❌ | ❌ | ❌ |
| `const FString&` | ✅ | ✅ | ✅ | ✅ |
| `FString&&` | ❌ | ❌ | ✅ | ✅ |
| `T&&` 万能引用 | ✅ | ✅ | ✅ | ✅ |

这里有一个非常重要的面试问题：

**既然 `const FString&` 也可以接收左值和右值，为什么还需要万能引用？**

因为 `const FString&` 会统一将参数视为只读左值，无法直接保留调用者原来的移动意图。

万能引用配合完美转发，则能够保留：

- 参数原来的类型。
- 参数的 `const` 属性。
- 参数的左值、右值属性。
- 参数是否允许被移动。

这也是万能引用最核心的价值。

---

# 二、前置知识：左值与右值

理解万能引用之前，需要先理解左值和右值。

## 2.1 左值（Lvalue）

可以简单理解为具有明确对象身份、能够被持续访问的表达式。

```cpp
int32 A = 100;

FString Name = TEXT("Player");

TArray<int32> Numbers;

FVector Location(100, 200, 300);
```

这里的：

```cpp
A
Name
Numbers
Location
```

都是左值表达式。

通常可以对它们取地址：

```cpp
int32* Ptr = &A;

FString* NamePtr = &Name;
```

注意，常量也可以是左值。

```cpp
const int32 HP = 100;

// HP 仍然是左值
```

因此，能否被修改并不能用来准确区分左值和右值。

---

## 2.2 右值（Rvalue）

右值通常包括临时对象、计算结果以及允许被移动的对象表达式。

```cpp
100

10 + 20

FString(TEXT("Player"))

FVector(100, 200, 300)

MoveTemp(Name)
```

这些都是右值表达式。

现代 C++ 将表达式进一步划分为：

```mermaid
flowchart TD
    A["表达式 Expression"]
    A --> B["泛左值 glvalue"]
    A --> C["右值 rvalue"]
    B --> D["左值 lvalue"]
    B --> E["将亡值 xvalue"]
    C --> E
    C --> F["纯右值 prvalue"]
```

| 类型 | 英文 | 示例 |
|---|---|---|
| 左值 | Lvalue | `Name` |
| 纯右值 | Prvalue | `FString(TEXT("A"))` |
| 将亡值 | Xvalue | `MoveTemp(Name)` |
| 泛左值 | Glvalue | 左值和将亡值 |
| 右值 | Rvalue | 纯右值和将亡值 |

在 UE5 日常开发中，重点理解左值、右值、将亡值即可。

---

## 2.3 右值引用变量本身是左值 ★★★★★

这是理解完美转发的关键，也是非常高频的面试题。

```cpp
FString&& Name = FString(TEXT("Player"));
```

虽然 `Name` 的声明类型是右值引用，但在普通表达式中使用 `Name` 时，它是左值。

例如：

```cpp
void Test(FString& Value)
{
    UE_LOG(LogTemp, Warning, TEXT("左值引用"));
}

void Test(FString&& Value)
{
    UE_LOG(LogTemp, Warning, TEXT("右值引用"));
}
```

调用：

```cpp
FString&& Name = FString(TEXT("Player"));

Test(Name);

Test(MoveTemp(Name));
```

输出：

```text
左值引用
右值引用
```

为什么？

因为需要区分两个概念。

| 概念 | Name 对应的结果 |
|---|---|
| 变量声明类型 | `FString&&` |
| 表达式值类别 | 左值 |

即使一个变量的类型是右值引用，只要在普通表达式中通过变量名访问它，它就是左值表达式。[en.cppreference.com](https://en.cppreference.com/cpp/language/reference?utm_source=chatgpt.com)

这直接导致了后面需要解决的完美转发问题。

---

# 三、万能引用的底层原理 ★★★★★

万能引用主要依赖两个 C++ 机制：

1. Template Type Deduction（模板类型推导）。
2. Reference Collapsing（引用折叠）。

这两个过程都发生在编译期。

## 3.1 模板类型推导

先看代码：

```cpp
template<typename T>
void Test(T&& Value)
{
}
```

分别传入不同类型的参数。

### 情况一：传入普通左值

```cpp
FString Name = TEXT("Player");

Test(Name);
```

编译器推导：

```cpp
T = FString&
```

将其代入：

```cpp
T&&
```

得到概念上的：

```cpp
FString& &&
```

经过引用折叠：

```cpp
FString&
```

最终实例化后的函数相当于：

```cpp
void Test(FString& Value)
{
}
```

---

### 情况二：传入右值

```cpp
Test(FString(TEXT("Player")));
```

编译器推导：

```cpp
T = FString
```

注意这里，**T 推导为 `FString`，而非 `FString&&`。**

将其代入：

```cpp
T&&
```

得到：

```cpp
FString&&
```

最终实例化后的函数：

```cpp
void Test(FString&& Value)
{
}
```

---

### 情况三：传入 const 左值

```cpp
const FString Name = TEXT("Player");

Test(Name);
```

编译器推导：

```cpp
T = const FString&
```

代入：

```cpp
const FString& &&
```

引用折叠后：

```cpp
const FString&
```

最终实例化：

```cpp
void Test(const FString& Value)
{
}
```

---

### 情况四：传入 MoveTemp

```cpp
FString Name = TEXT("Player");

Test(MoveTemp(Name));
```

`MoveTemp(Name)` 产生右值表达式。

编译器推导：

```cpp
T = FString
```

最终参数类型：

```cpp
FString&&
```

上述推导依赖于 C++ 针对转发引用专门规定的左值推导规则。[eel.is](https://eel.is/c%2B%2Bdraft/temp.deduct.call?utm_source=chatgpt.com)

---

## 3.2 模板推导结果汇总

这张表建议直接记住。

| 传入参数 | 参数值类别 | 推导出的 T | 最终 T&& |
|---|---|---|---|
| `Name` | 左值 | `FString&` | `FString&` |
| `ConstName` | const 左值 | `const FString&` | `const FString&` |
| `FString()` | 右值 | `FString` | `FString&&` |
| `MoveTemp(Name)` | 将亡值 | `FString` | `FString&&` |
| `100` | 纯右值 | `int32` | `int32&&` |
| `int32` 变量 | 左值 | `int32&` | `int32&` |

完整流程：

```mermaid
flowchart TD
    A["调用 Test(T&& Value)"]
    A --> B{"传入参数的值类别"}
    B -->|左值| C["T 推导为 FString&"]
    B -->|右值| D["T 推导为 FString"]
    B -->|常量左值| E["T 推导为 const FString&"]

    C --> F["FString& &&"]
    D --> G["FString&&"]
    E --> H["const FString& &&"]

    F --> I["引用折叠为 FString&"]
    G --> J["保持 FString&&"]
    H --> K["引用折叠为 const FString&"]
```

---

# 四、引用折叠（Reference Collapsing）★★★★★

## 4.1 什么是引用折叠

C++ 不允许直接声明引用的引用。

例如：

```cpp
int32& & A;    // 错误

int32&& & B;   // 错误

int32& && C;   // 错误
```

但是在模板、`using`、`typedef`、`decltype` 等类型推导过程中，可能间接产生引用叠加。

这时编译器会按照引用折叠规则，将它们合并成一个引用。

---

## 4.2 引用折叠的四条规则

| 原始类型 | 叠加引用 | 最终结果 |
|---|---|---|
| `T&` | `&` | `T&` |
| `T&` | `&&` | `T&` |
| `T&&` | `&` | `T&` |
| `T&&` | `&&` | `T&&` |

记忆口诀：

**有左则左，全右才右。**

也就是只要参与折叠的引用中存在一个左值引用，最终结果就是左值引用。

---

## 4.3 实际代码验证

```cpp
using LeftRef = FString&;

using RightRef = FString&&;

FString Name = TEXT("Player");

// FString& &
LeftRef& A = Name;

// FString& &&
LeftRef&& B = Name;

// FString&& &
RightRef& C = Name;

// FString&& &&
RightRef&& D = FString(TEXT("Enemy"));
```

最终结果：

```cpp
FString& A = Name;

FString& B = Name;

FString& C = Name;

FString&& D = FString(TEXT("Enemy"));
```

引用折叠是万能引用能够同时接收左值和右值的基础。

---

# 五、什么情况下 T&& 才是万能引用 ★★★★★

这是面试中非常容易答错的问题。

**看到 `&&`，不能直接判断它是万能引用。**

对于函数模板，关键是参数是否直接使用当前函数模板中可推导的、没有额外 `const` 或 `volatile` 修饰的类型参数 `T&&`。

## 5.1 标准万能引用

```cpp
template<typename T>
void Test(T&& Value)
{
}
```

✅ 万能引用。

因为 `T` 根据调用者传入的参数进行推导。

---

## 5.2 普通右值引用

```cpp
void Test(FString&& Value)
{
}
```

❌ 不是万能引用。

因为类型已经确定为 `FString`。

```cpp
FString Name;

Test(Name);             // 编译失败

Test(MoveTemp(Name));   // 正确
```

---

## 5.3 const T&&

```cpp
template<typename T>
void Test(const T&& Value)
{
}
```

❌ 不是万能引用。

这里是常量右值引用。

```cpp
FString Name;

Test(Name);       // 编译失败

Test(FString());  // 正确
```

需要注意：

```cpp
T&&
```

允许推导出带 `const` 的类型。

而：

```cpp
const T&&
```

是提前限定了 `const`，不再满足转发引用的特殊推导条件。

---

## 5.4 TArray<T>&&

```cpp
template<typename T>
void Test(TArray<T>&& Array)
{
}
```

❌ 不是万能引用。

虽然 `T` 依然需要推导，但 `&&` 直接作用于整个 `TArray<T>` 类型。

```cpp
TArray<int32> Numbers;

Test(Numbers);             // 编译失败

Test(MoveTemp(Numbers));   // 正确
```

---

## 5.5 类模板中的 T&&

```cpp
template<typename T>
class TMyContainer
{
public:

    void Add(T&& Value)
    {
    }
};
```

这里的 `T&&` 也是普通右值引用。

原因是：

```cpp
TMyContainer<FString> Container;
```

创建对象时，`T` 就已经确定为 `FString`。

因此成员函数相当于：

```cpp
void Add(FString&& Value);
```

如果想让成员函数支持万能引用，需要额外定义函数模板参数。

```cpp
template<typename T>
class TMyContainer
{
public:

    template<typename U>
    void Add(U&& Value)
    {
        Data.Emplace(Forward<U>(Value));
    }

private:

    TArray<T> Data;
};
```

这里的 `U&&` 才是万能引用。

---

## 5.6 auto&&

```cpp
FString Name = TEXT("Player");

auto&& A = Name;

auto&& B = FString(TEXT("Enemy"));

auto&& C = MoveTemp(Name);
```

推导结果：

```cpp
FString& A = Name;

FString&& B = FString(TEXT("Enemy"));

FString&& C = MoveTemp(Name);
```

`auto&&` 在通常的类型推导场景下也是转发引用。

存在特殊情况，例如：

```cpp
auto&& Numbers = {1, 2, 3};
```

这种花括号初始化列表推导不属于转发引用。[eel.is](https://eel.is/c%2B%2Bdraft/temp.deduct.call?utm_source=chatgpt.com)

---

## 5.7 判断总结

| 写法 | 是否为万能引用 | 原因 |
|---|---|---|
| `template<typename T> void F(T&&)` | ✅ | 当前函数模板直接推导 |
| `void F(FString&&)` | ❌ | 类型已确定 |
| `template<typename T> void F(const T&&)` | ❌ | 存在额外 const 限定 |
| `template<typename T> void F(TArray<T>&&)` | ❌ | 引用作用于复合类型 |
| 类模板中的 `void F(T&&)` | ❌ | T 已由类模板确定 |
| `auto&& Value = Name` | ✅ | 自动类型推导 |
| `[](auto&& Value){}` | ✅ | 泛型 Lambda |
| `ArgsType&&... Args` | ✅ | 可变参数模板分别推导 |

---

# 六、为什么需要完美转发（Perfect Forwarding）★★★★★

这是万能引用最重要的应用。

## 6.1 一个实际问题

假设我们有两个技能数据处理函数。

```cpp
void ProcessSkill(const FString& SkillName)
{
    UE_LOG(LogTemp, Warning, TEXT("调用左值版本"));
}

void ProcessSkill(FString&& SkillName)
{
    UE_LOG(LogTemp, Warning, TEXT("调用右值版本"));
}
```

直接调用：

```cpp
FString Name = TEXT("Fireball");

ProcessSkill(Name);

ProcessSkill(FString(TEXT("Ice")));
```

输出：

```text
调用左值版本
调用右值版本
```

符合预期。

---

## 6.2 增加一层万能引用包装

```cpp
template<typename T>
void ExecuteSkill(T&& Value)
{
    ProcessSkill(Value);
}
```

调用：

```cpp
FString Name = TEXT("Fireball");

ExecuteSkill(Name);

ExecuteSkill(FString(TEXT("Ice")));
```

你可能认为输出是：

```text
调用左值版本
调用右值版本
```

实际输出却是：

```text
调用左值版本
调用左值版本
```

为什么？

因为即使传入右值，实例化后的代码为：

```cpp
void ExecuteSkill(FString&& Value)
{
    ProcessSkill(Value);
}
```

`Value` 是一个具名变量。

所以在：

```cpp
ProcessSkill(Value);
```

这里，`Value` 是左值表达式，导致调用了左值版本。

### 参数传递流程

```mermaid
flowchart TD
    A["传入临时 FString 右值"]
    A --> B["ExecuteSkill 接收 FString&&"]
    B --> C["通过变量名访问 Value"]
    C --> D["Value 表达式是左值"]
    D --> E["ProcessSkill 选择 const FString&"]
    E --> F["原来的右值属性丢失"]
```

这就是转发过程中值类别丢失的问题。

---

## 6.3 使用 Forward 实现完美转发

UE5 提供了 `Forward<T>()` 来解决这个问题。

```cpp
template<typename T>
void ExecuteSkill(T&& Value)
{
    ProcessSkill(Forward<T>(Value));
}
```

再次调用：

```cpp
FString Name = TEXT("Fireball");

// 左值
ExecuteSkill(Name);

// 右值
ExecuteSkill(FString(TEXT("Ice")));

// 将亡值
ExecuteSkill(MoveTemp(Name));
```

输出：

```text
调用左值版本
调用右值版本
调用右值版本
```

这就是完美转发。

**完美转发的核心目标是让中间函数尽可能保留调用者传入参数的类型属性和左值、右值属性，使下游函数能够选择正确的重载。**

```mermaid
flowchart TD
    A["调用 ExecuteSkill"]
    A --> B{"传入参数"}

    B -->|左值| C["T = FString&"]
    B -->|右值| D["T = FString"]

    C --> E["Forward&lt;FString&amp;&gt;"]
    D --> F["Forward&lt;FString&gt;"]

    E --> G["恢复为左值表达式"]
    F --> H["恢复为右值表达式"]

    G --> I["调用左值版本"]
    H --> J["调用右值版本"]
```

---

# 七、UE5 Forward 底层源码详解 ★★★★★

## 7.1 源码位置

```text
Engine/Source/Runtime/Core/Public/Templates/UnrealTemplate.h
```

对应头文件：

```cpp
#include "Templates/UnrealTemplate.h"
```

UE5 的 `Forward` 对应标准 C++ 的 `std::forward`，提供两个主要重载。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Core/Forward?utm_source=chatgpt.com)

下面使用简化的等价实现讲解，省略不同 UE5 版本之间的宏、属性及部分检查。

```cpp
template<typename T>
constexpr T&& MyForward(
    std::remove_reference_t<T>& Obj)
{
    return static_cast<T&&>(Obj);
}

template<typename T>
constexpr T&& MyForward(
    std::remove_reference_t<T>&& Obj)
{
    return static_cast<T&&>(Obj);
}
```

最核心的一行：

```cpp
return static_cast<T&&>(Obj);
```

这里利用的就是引用折叠。

---

## 7.2 std::remove_reference_t 的作用

`remove_reference` 表示移除引用修饰。

| 原始类型 | 移除引用后 |
|---|---|
| `FString` | `FString` |
| `FString&` | `FString` |
| `FString&&` | `FString` |
| `const FString&` | `const FString` |
| `const FString&&` | `const FString` |

注意，它只移除引用，保留 `const`。

在一些 UE5 版本或相关源码中，也可能看到：

```cpp
typename TRemoveReference<T>::Type
```

其用途相同。

同时，这种参数写法让 `T` 处于非推导上下文，使调用者需要明确提供外层推导出的类型。

因此通常写成：

```cpp
Forward<T>(Value);
```

而不是：

```cpp
Forward(Value);
```

---

## 7.3 传入左值时的源码展开

```cpp
FString Name = TEXT("Player");

ExecuteSkill(Name);
```

外层函数：

```cpp
template<typename T>
void ExecuteSkill(T&& Value)
{
    ProcessSkill(Forward<T>(Value));
}
```

第一步，推导：

```cpp
T = FString&
```

第二步，调用：

```cpp
Forward<FString&>(Value);
```

第三步，进入 `Forward`：

```cpp
return static_cast<T&&>(Obj);
```

代入：

```cpp
return static_cast<FString& &&>(Obj);
```

引用折叠后相当于：

```cpp
return static_cast<FString&>(Obj);
```

最终返回左值表达式。

因此调用：

```cpp
ProcessSkill(const FString& SkillName);
```

---

## 7.4 传入右值时的源码展开

```cpp
ExecuteSkill(FString(TEXT("Player")));
```

第一步，推导：

```cpp
T = FString
```

第二步，调用：

```cpp
Forward<FString>(Value);
```

第三步：

```cpp
return static_cast<T&&>(Obj);
```

代入：

```cpp
return static_cast<FString&&>(Obj);
```

最终返回右值表达式。

因此调用：

```cpp
ProcessSkill(FString&& SkillName);
```

---

## 7.5 为什么 Forward 需要两个重载

```cpp
template<typename T>
T&& Forward(std::remove_reference_t<T>& Obj);

template<typename T>
T&& Forward(std::remove_reference_t<T>&& Obj);
```

| 重载 | 接收的表达式 |
|---|---|
| 第一个 | 左值表达式 |
| 第二个 | 右值表达式 |

这里有一个非常容易忽略的细节。

对于经典写法：

```cpp
template<typename T>
void Test(T&& Value)
{
    Forward<T>(Value);
}
```

无论调用者最初传入的是左值还是右值，由于 `Value` 是具名变量，通常都会进入 `Forward` 的第一个重载。

**最终恢复成左值还是右值，由外层传入的模板参数 `T` 和返回类型 `T&&` 决定。**

第二个重载主要用于直接转发右值表达式，例如转发某个成员函数的返回结果。

---

# 八、Forward 和 MoveTemp 的区别 ★★★★★

这是 UE5 客户端开发面试中非常重要的问题。

## 8.1 MoveTemp 的作用

UE5 中：

```cpp
MoveTemp(Value);
```

对应标准 C++：

```cpp
std::move(Value);
```

它的作用是将对象表达式转换为右值表达式，使后续代码可以使用移动语义。

UE5 的 `MoveTemp` 相比 `std::move` 增加了编译期检查，直接传入右值或 `const` 对象通常会触发编译错误。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/MoveTemp?utm_source=chatgpt.com)

简化源码：

```cpp
template<typename T>
constexpr std::remove_reference_t<T>&&
MyMoveTemp(T&& Obj)
{
    using CastType = std::remove_reference_t<T>;

    // UE 的 MoveTemp 要求传入左值
    static_assert(std::is_lvalue_reference_v<T>);

    // 禁止移动 const 对象
    static_assert(!std::is_const_v<CastType>);

    return static_cast<CastType&&>(Obj);
}
```

注意这里：

```cpp
T&& Obj
```

它本身也使用了万能引用。

只是通过编译期检查限制了允许的调用方式。

---

## 8.2 MoveTemp 为什么一定转换为右值

假设：

```cpp
FString Name = TEXT("Player");

MoveTemp(Name);
```

推导：

```cpp
T = FString&
```

移除引用：

```cpp
std::remove_reference_t<T> = FString
```

最终：

```cpp
static_cast<FString&&>(Obj);
```

因此原本的左值被转换为右值表达式。

---

## 8.3 Forward 为什么可以保留左值

```cpp
Forward<T>(Value);
```

核心实现：

```cpp
static_cast<T&&>(Value);
```

当：

```cpp
T = FString&
```

引用折叠：

```cpp
FString& && → FString&
```

当：

```cpp
T = FString
```

得到：

```cpp
FString&&
```

所以 `Forward` 能保留传进来的左值、右值属性。

---

## 8.4 源码本质区别

```cpp
// Forward
static_cast<T&&>(Obj);
```

```cpp
// MoveTemp
static_cast<std::remove_reference_t<T>&&>(Obj);
```

最关键的区别是：

**MoveTemp 在转换之前移除了原来的引用类型，Forward 保留原来的模板类型信息参与引用折叠。**

| 对比项 | Forward | MoveTemp |
|---|---|---|
| 标准库对应 | `std::forward` | `std::move` |
| 主要作用 | 完美转发 | 允许移动 |
| 传入左值 | 保持左值 | 转换为右值 |
| 原始参数为右值 | 保持右值转发 | 直接传右值会触发检查 |
| const 对象 | 保留 const | 编译期拒绝 |
| 是否需要显式指定 T | 通常需要 | 通常不需要 |
| 是否真正移动数据 | 否 | 否 |
| 常见场景 | 模板中间层 | 转移已有对象的资源 |

---

## 8.5 错误使用 MoveTemp 的后果

假设我们正在开发一个技能缓存系统。

```cpp
TArray<FString> SkillNames;
```

错误写法：

```cpp
template<typename T>
void AddSkill(T&& Name)
{
    SkillNames.Add(MoveTemp(Name));
}
```

调用：

```cpp
FString Skill = TEXT("Fireball");

AddSkill(Skill);
```

虽然调用者传入的是普通左值，但函数内部强行执行了：

```cpp
MoveTemp(Name);
```

最终可能将调用者的 `Skill` 内部资源转移到数组中。

```cpp
UE_LOG(LogTemp, Warning, TEXT("%s"), *Skill);
```

此时不能继续假设 `Skill` 仍然保存原来的 `"Fireball"`。

如果传入的是 `const FString`，这里还会触发 `MoveTemp` 的编译期检查。

正确写法：

```cpp
template<typename T>
void AddSkill(T&& Name)
{
    SkillNames.Add(Forward<T>(Name));
}
```

调用：

```cpp
FString Skill = TEXT("Fireball");

// 左值，执行拷贝
AddSkill(Skill);

// 右值，允许移动
AddSkill(FString(TEXT("Ice")));

// 调用者明确允许移动
AddSkill(MoveTemp(Skill));
```

这样移动意图由调用者决定。

---

## 8.6 MoveTempIfPossible 是什么

UE5 还提供了：

```cpp
MoveTempIfPossible(Value);
```

它与 `MoveTemp` 都会进行右值转换，但没有 `MoveTemp` 那些严格的静态断言。

适用于某些模板或宏中无法提前确定参数类型的场景。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/MoveTempIfPossible?utm_source=chatgpt.com)

| 函数 | 左值 | 右值 | const 左值 |
|---|---|---|---|
| `MoveTemp` | 转为右值 | 编译报错 | 编译报错 |
| `MoveTempIfPossible` | 转为右值 | 允许 | 转为 const 右值 |
| `Forward<T>` | 按 T 保留 | 按 T 保留 | 保留 const |

需要注意，`MoveTempIfPossible` 即使可以接受 `const` 对象，也不保证最终调用移动构造函数，很多类型依然会选择拷贝构造。

它也不能直接替代完美转发。

---

# 九、万能引用与移动构造的关系

## 9.1 拷贝构造和移动构造

假设存在一个技能数据类：

```cpp
struct FSkillData
{
    FString SkillName;

    TArray<float> DamageList;

    // 普通构造
    FSkillData()
    {
        UE_LOG(LogTemp, Warning, TEXT("普通构造"));
    }

    // 拷贝构造
    FSkillData(const FSkillData& Other)
        : SkillName(Other.SkillName)
        , DamageList(Other.DamageList)
    {
        UE_LOG(LogTemp, Warning, TEXT("拷贝构造"));
    }

    // 移动构造
    FSkillData(FSkillData&& Other) noexcept
        : SkillName(MoveTemp(Other.SkillName))
        , DamageList(MoveTemp(Other.DamageList))
    {
        UE_LOG(LogTemp, Warning, TEXT("移动构造"));
    }
};
```

调用：

```cpp
FSkillData A;

// 拷贝构造
FSkillData B(A);

// 移动构造
FSkillData C(MoveTemp(A));
```

输出：

```text
普通构造
拷贝构造
移动构造
```

---

## 9.2 拷贝与移动的内存区别

假设 `DamageList` 中保存了 10000 个伤害数据。

### 拷贝构造

```cpp
FSkillData B(A);
```

```mermaid
flowchart TD
    A["对象 A"] --> B["原始堆内存"]
    B --> C["10000 个伤害数据"]
    D["对象 B"] --> E["新分配的堆内存"]
    E --> F["复制的 10000 个伤害数据"]
    C -.复制内容.-> F
```

通常需要：

- 申请新的堆内存。
- 复制数组中的元素。
- 分别管理两个对象的资源。

对于普通动态数组，时间复杂度通常为 `O(N)`。

### 移动构造

```cpp
FSkillData B(MoveTemp(A));
```

```mermaid
flowchart TD
    A["移动前的 A"] --> B["原始堆内存"]
    B --> C["10000 个伤害数据"]
    A --> D["移动构造"]
    D --> E["移动后的 A"]
    D --> F["对象 B"]
    E --> G["不再拥有原来的缓冲区"]
    F --> B
```

对于支持直接接管堆内存的容器，通常只需要转移：

- 数据指针。
- 元素数量。
- 容量信息。
- 资源所有权。

这种情况下时间复杂度通常为 `O(1)`。

具体成本仍取决于类型、分配器以及移动构造函数的实现。

---

## 9.3 万能引用如何自动选择拷贝和移动

```cpp
template<typename T>
FSkillData CreateSkill(T&& Data)
{
    return FSkillData(Forward<T>(Data));
}
```

调用：

```cpp
FSkillData A;

// 传入左值
FSkillData B = CreateSkill(A);

// 传入右值
FSkillData C = CreateSkill(MoveTemp(A));
```

第一种情况：

```cpp
Forward<FSkillData&>(Data);
```

最终调用：

```cpp
FSkillData(const FSkillData& Other);
```

第二种情况：

```cpp
Forward<FSkillData>(Data);
```

最终调用：

```cpp
FSkillData(FSkillData&& Other);
```

整个过程由编译器进行重载决议，不需要运行时判断参数是否为右值。

---

# 十、UE5 TArray::Emplace 底层原理 ★★★★★

这是万能引用在 UE5 中最经典的应用之一。

## 10.1 TArray::Add

源码位置：

```text
Engine/Source/Runtime/Core/Public/Containers/Array.h
```

`Add` 主要提供两个重载：

```cpp
SizeType Add(const ElementType& Item);

SizeType Add(ElementType&& Item);
```

`ElementType` 已经由 `TArray` 的类模板确定，因此第二个参数属于普通右值引用。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TArray/Add?application_version=5.8\&utm_source=chatgpt.com)

例如：

```cpp
TArray<FString> Names;
```

相当于：

```cpp
int32 Add(const FString& Item);

int32 Add(FString&& Item);
```

调用：

```cpp
FString Name = TEXT("Player");

// 拷贝
Names.Add(Name);

// 移动
Names.Add(MoveTemp(Name));

// 临时对象移动
Names.Add(FString(TEXT("Enemy")));
```

---

## 10.2 TArray::Emplace

声明：

```cpp
template<typename... ArgsType>
SizeType Emplace(ArgsType&&... Args);
```

这里同时使用了：

- Variadic Templates（可变参数模板）。
- Forwarding Reference（万能引用）。
- Perfect Forwarding（完美转发）。
- Placement New（定位构造）。

Epic 的 API 文档也明确说明了 `Emplace` 会将传入参数转发给新元素的构造函数，并且可能引起数组重新分配。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/Containers/TArray/Emplace?application_version=5.3\&utm_source=chatgpt.com)

简化源码如下：

```cpp
template<typename... ArgsType>
SizeType Emplace(ArgsType&&... Args)
{
    // 1. 在数组尾部分配一个未构造的元素位置
    const SizeType Index = AddUninitialized(1);

    // 2. 获取新元素的内存地址
    ElementType* Ptr = GetData() + Index;

    // 3. 在指定地址原地构造对象
    new (Ptr) ElementType(
        Forward<ArgsType>(Args)...
    );

    // 4. 返回元素下标
    return Index;
}
```

重点是：

```cpp
new (Ptr) ElementType(
    Forward<ArgsType>(Args)...
);
```

---

## 10.3 什么是 Placement New

普通 `new`：

```cpp
FSkillData* Skill = new FSkillData();
```

通常包含两个步骤：

1. 申请内存。
2. 调用构造函数。

Placement New：

```cpp
new (Ptr) FSkillData();
```

在一块已经准备好的内存地址上直接构造对象。

因此 `Emplace` 可以先通过数组自身的内存管理机制准备空间，再直接在数组内部构造元素。

---

## 10.4 Add 与 Emplace 对比

定义一个技能结构体：

```cpp
struct FSkill
{
    int32 SkillID;

    FString SkillName;

    float Damage;

    FSkill(
        int32 InID,
        const FString& InName,
        float InDamage)
        : SkillID(InID)
        , SkillName(InName)
        , Damage(InDamage)
    {
    }
};
```

使用 `Add`：

```cpp
TArray<FSkill> Skills;

Skills.Add(
    FSkill(1001, TEXT("Fireball"), 500.f)
);
```

典型流程：

```mermaid
flowchart TD
    A["构造临时 FSkill"]
    A --> B["调用 Add 右值重载"]
    B --> C["准备数组内存"]
    C --> D["移动构造数组元素"]
    D --> E["析构临时 FSkill"]
```

使用 `Emplace`：

```cpp
Skills.Emplace(
    1001,
    TEXT("Fireball"),
    500.f
);
```

流程：

```mermaid
flowchart TD
    A["传入构造函数参数"]
    A --> B["万能引用接收参数"]
    B --> C["准备数组内存"]
    C --> D["Forward 完美转发"]
    D --> E["数组内部直接构造 FSkill"]
```

`Emplace` 可以避免额外创建一个完整的临时 `FSkill` 对象。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/array-containers-in-unreal-engine?utm_source=chatgpt.com)

| 对比项 | Add 创建临时对象 | Emplace 传构造参数 |
|---|---|---|
| 完整临时元素 | 通常需要 | 不需要 |
| 临时元素移动构造 | 通常需要 | 不需要 |
| 数组内部构造 | 有 | 有 |
| 支持多参数构造 | 先构造对象 | 直接传参 |
| 可能触发扩容 | 是 | 是 |

注意，`Emplace` 只避免不必要的外层临时对象，元素内部成员仍然可能发生拷贝。

例如上面的：

```cpp
SkillName(InName)
```

依然会拷贝 `FString`。

---

## 10.5 Emplace 一定比 Add 快吗

不一定。

例如：

```cpp
FSkill Skill(1001, TEXT("Fireball"), 500.f);

Skills.Add(Skill);

Skills.Emplace(Skill);
```

这两种写法通常都会调用拷贝构造。

同样：

```cpp
Skills.Add(MoveTemp(Skill));

Skills.Emplace(MoveTemp(AnotherSkill));
```

两者通常都会调用移动构造。

`Emplace` 的主要优势体现在可以直接使用构造参数创建对象时。

另外，大量添加元素时，减少扩容往往同样重要。

```cpp
TArray<FSkill> Skills;

// 提前预留容量
Skills.Reserve(1000);

for (int32 i = 0; i < 1000; ++i)
{
    Skills.Emplace(
        i,
        TEXT("NormalAttack"),
        100.f
    );
}
```

---

# 十一、可变参数模板与万能引用

UE5 源码经常可以看到：

```cpp
template<typename... ArgsType>
void Test(ArgsType&&... Args)
{
    OtherFunction(Forward<ArgsType>(Args)...);
}
```

这里有三处 `...` 需要理解。

## 11.1 typename... ArgsType

```cpp
template<typename... ArgsType>
```

表示模板参数包，可以接收任意数量的类型。

例如：

```cpp
Test(100, 3.14f, FString(TEXT("Player")));
```

概念上：

```cpp
ArgsType = <int32, float, FString>
```

---

## 11.2 ArgsType&&... Args

表示每一个参数都独立地使用万能引用进行类型推导。

```cpp
FString Name = TEXT("Player");

Test(100, Name, 3.14f);
```

推导结果：

| 参数 | ArgsType | 最终参数类型 |
|---|---|---|
| `100` | `int32` | `int32&&` |
| `Name` | `FString&` | `FString&` |
| `3.14f` | `float` | `float&&` |

概念上展开：

```cpp
void Test(
    int32&& Arg1,
    FString& Arg2,
    float&& Arg3)
{
}
```

---

## 11.3 Forward<ArgsType>(Args)...

表示对参数包中的每一个参数分别进行完美转发。

```cpp
OtherFunction(Forward<ArgsType>(Args)...);
```

相当于：

```cpp
OtherFunction(
    Forward<int32>(Arg1),
    Forward<FString&>(Arg2),
    Forward<float>(Arg3)
);
```

这样就能同时保留所有参数各自的左值和右值属性。

如果没有可变参数模板与完美转发，为了处理多个参数的不同引用组合，可能需要编写大量重载。

---

# 十二、UE5 MakeUnique 与 MakeShared 中的万能引用

## 12.1 MakeUnique

例如创建一个普通 C++ 战斗对象：

```cpp
class FCombatSystem
{
public:

    FCombatSystem(
        int32 InLevel,
        FString InName)
        : Level(InLevel)
        , Name(MoveTemp(InName))
    {
    }

private:

    int32 Level;

    FString Name;
};
```

调用：

```cpp
TUniquePtr<FCombatSystem> Combat =
    MakeUnique<FCombatSystem>(
        10,
        TEXT("BossCombat")
    );
```

`MakeUnique` 的核心逻辑可以简化理解为：

```cpp
template<typename T, typename... ArgsType>
TUniquePtr<T> MyMakeUnique(ArgsType&&... Args)
{
    return TUniquePtr<T>(
        new T(Forward<ArgsType>(Args)...)
    );
}
```

执行流程：

```mermaid
flowchart TD
    A["MakeUnique"]
    A --> B["万能引用接收构造参数"]
    B --> C["Forward 完美转发"]
    C --> D["调用 FCombatSystem 构造函数"]
    D --> E["TUniquePtr 接管对象"]
```

其中：

```cpp
FString InName
```

是按值传递的局部参数，所以构造成员时使用：

```cpp
Name(MoveTemp(InName))
```

是合理的，因为后续不再需要使用该局部参数的原始内容。

---

## 12.2 MakeShared

类似地：

```cpp
TSharedPtr<FCombatSystem> Combat =
    MakeShared<FCombatSystem>(
        10,
        TEXT("BossCombat")
    );
```

也需要将任意数量的构造参数转发给目标类型。

需要注意，UE 的 `MakeShared` 通常返回 `TSharedRef`，可以转换为 `TSharedPtr`。其内部还涉及共享引用控制块的构造与管理。

这些智能指针主要用于普通 C++ 对象。

对于 `UObject` 派生对象，应使用 UE 对应的对象创建与 GC 管理机制，例如：

```cpp
UObject* Obj = NewObject<UObject>();
```

对于 `Actor`，通常使用：

```cpp
GetWorld()->SpawnActor<AMyActor>();
```

万能引用与 C++ 对象转发并不会替代 UE 的 UObject 生命周期管理机制。

---

# 十三、auto&& 与万能引用

## 13.1 auto&& 自动推导

```cpp
FString Name = TEXT("Player");

const FString ConstName = TEXT("Enemy");

auto&& A = Name;

auto&& B = ConstName;

auto&& C = FString(TEXT("Boss"));

auto&& D = MoveTemp(Name);
```

结果：

| 变量 | 推导结果 |
|---|---|
| A | `FString&` |
| B | `const FString&` |
| C | `FString&&` |
| D | `FString&&` |

---

## 13.2 范围 for 循环中的 auto&&

```cpp
TArray<FString> Names;

for (auto&& Name : Names)
{
    UE_LOG(LogTemp, Warning, TEXT("%s"), *Name);
}
```

对于普通的 `TArray<FString>`，迭代器解引用返回左值，因此这里：

```cpp
auto&& Name
```

最终推导为：

```cpp
FString& Name
```

常见遍历方式对比：

| 写法 | 行为 |
|---|---|
| `auto Item` | 按值获取，通常发生拷贝 |
| `auto& Item` | 引用访问，可修改非 const 元素 |
| `const auto& Item` | 只读引用访问 |
| `auto&& Item` | 根据迭代器解引用结果推导 |

日常 UE5 业务代码中，如果只需要读取元素，推荐：

```cpp
for (const auto& Skill : Skills)
{
}
```

如果需要修改：

```cpp
for (auto& Skill : Skills)
{
    Skill.Damage += 100.f;
}
```

`auto&&` 更适合不知道迭代器解引用结果具体类型的泛型代码。

---

## 13.3 泛型 Lambda 中的完美转发

```cpp
auto Execute = [](auto&& Value)
{
    ProcessSkill(
        Forward<decltype(Value)>(Value)
    );
};
```

调用：

```cpp
FString Name = TEXT("Player");

Execute(Name);

Execute(FString(TEXT("Enemy")));
```

这里看不到显式的模板参数 `T`，所以需要使用：

```cpp
decltype(Value)
```

获得参数的声明类型。

泛型 Lambda 可以近似理解为编译器生成了如下结构：

```cpp
struct FExecuteLambda
{
    template<typename T>
    void operator()(T&& Value) const
    {
        ProcessSkill(Forward<T>(Value));
    }
};
```

---

# 十四、decltype 与万能引用的关系 ★★★★

## 14.1 decltype(Value) 和 decltype((Value))

这是一个经典的 C++ 面试细节。

```cpp
FString&& Value = FString(TEXT("Player"));
```

```cpp
decltype(Value)
```

得到：

```cpp
FString&&
```

而：

```cpp
decltype((Value))
```

得到：

```cpp
FString&
```

因为：

- `decltype(Value)` 对未加额外括号的变量名获取其声明类型。
- `decltype((Value))` 根据表达式的值类别推导类型。
- `(Value)` 在这里是左值表达式。

这是 C++ 对 `decltype` 的明确规定。[eel.is](https://eel.is/c%2B%2Bdraft/dcl.type.decltype?utm_source=chatgpt.com)

---

## 14.2 对完美转发的影响

正确写法：

```cpp
auto Func = [](auto&& Value)
{
    ProcessSkill(
        Forward<decltype(Value)>(Value)
    );
};
```

错误写法：

```cpp
auto Func = [](auto&& Value)
{
    ProcessSkill(
        Forward<decltype((Value))>(Value)
    );
};
```

第二种写法中的：

```cpp
decltype((Value))
```

会得到左值引用类型，导致原来的右值无法正确转发。

---

# 十五、万能引用在 UE5 战斗系统中的实际应用

假设我们正在开发一个类似鸣潮的动作游戏，需要实现一个战斗事件队列。

不同战斗事件包含不同参数，例如：

- 伤害数值。
- 技能名称。
- 命中目标列表。
- 攻击位置。
- Buff 数据。

希望在创建事件时尽量减少临时对象和大数组拷贝。

## 15.1 定义战斗事件

```cpp
struct FCombatEvent
{
    int32 SkillID;

    FString SkillName;

    TArray<int32> HitTargetIDs;

    float Damage;

    FCombatEvent(
        int32 InSkillID,
        FString InSkillName,
        TArray<int32> InHitTargetIDs,
        float InDamage)
        : SkillID(InSkillID)

        // 将局部字符串资源转移给成员
        , SkillName(MoveTemp(InSkillName))

        // 将命中数组资源转移给成员
        , HitTargetIDs(MoveTemp(InHitTargetIDs))

        , Damage(InDamage)
    {
    }
};
```

---

## 15.2 封装战斗事件队列

```cpp
class FCombatEventQueue
{
public:

    FCombatEventQueue()
    {
        // 预留容量，减少战斗过程中数组扩容
        Events.Reserve(128);
    }

    // 使用可变参数模板和万能引用
    template<typename... ArgsType>
    int32 AddEvent(ArgsType&&... Args)
    {
        // 完美转发给 Emplace
        return Events.Emplace(
            Forward<ArgsType>(Args)...
        );
    }

    void Clear()
    {
        // 清空元素，尽量保留已有容量
        Events.Reset();
    }

private:

    TArray<FCombatEvent> Events;
};
```

---

## 15.3 传入左值

```cpp
FCombatEventQueue Queue;

FString SkillName = TEXT("HeavyAttack");

TArray<int32> HitTargets = {1001, 1002, 1003};

Queue.AddEvent(
    101,
    SkillName,
    HitTargets,
    500.f
);
```

由于传入的是左值：

```cpp
SkillName
HitTargets
```

最终构造战斗事件时，会将它们拷贝到按值构造参数中，再移动给成员。

原始数据可以继续使用。

---

## 15.4 传入右值

```cpp
Queue.AddEvent(
    101,
    MoveTemp(SkillName),
    MoveTemp(HitTargets),
    500.f
);
```

此时允许将原来的字符串和数组资源移动给事件。

对于支持接管底层缓冲区的数组，可以避免复制大量命中数据。

完整流程：

```mermaid
flowchart TD
    A["战斗系统生成命中数据"]
    A --> B["AddEvent 万能引用"]
    B --> C["Forward 完美转发"]
    C --> D["TArray Emplace"]
    D --> E["准备数组元素内存"]
    E --> F["FCombatEvent 构造函数"]
    F --> G{"参数来源"}
    G -->|左值| H["拷贝到按值参数"]
    G -->|右值| I["移动到按值参数"]
    H --> J["MoveTemp 转移给成员"]
    I --> J
```

实际项目中，如果战斗事件的生产者已经不再使用命中列表，就可以明确通过 `MoveTemp` 转移资源。

---

# 十六、万能引用常见陷阱 ★★★★★

## 16.1 使用了万能引用却忘记 Forward

错误：

```cpp
template<typename T>
void Add(T&& Value)
{
    Array.Add(Value);
}
```

这样右值参数进入函数后，会以左值形式继续传递。

可能导致：

- 不必要的拷贝。
- 无法传递独占智能指针。
- 无法正确调用右值重载。

正确：

```cpp
template<typename T>
void Add(T&& Value)
{
    Array.Add(Forward<T>(Value));
}
```

---

## 16.2 对万能引用直接使用 MoveTemp

错误：

```cpp
template<typename T>
void Add(T&& Value)
{
    Array.Add(MoveTemp(Value));
}
```

这可能意外移动调用者的左值。

正确：

```cpp
template<typename T>
void Add(T&& Value)
{
    Array.Add(Forward<T>(Value));
}
```

如果函数本来就明确要消耗参数，则应该通过接口设计体现这一点，例如使用普通右值引用：

```cpp
void Consume(FString&& Value)
{
    Array.Add(MoveTemp(Value));
}
```

---

## 16.3 对同一个参数重复完美转发

错误：

```cpp
template<typename T>
void Add(T&& Value)
{
    ArrayA.Add(Forward<T>(Value));

    ArrayB.Add(Forward<T>(Value));
}
```

如果调用者传入右值，第一次操作可能已经移动了对象内部资源。

第二次得到的可能是移动后的对象。

更合理的做法：

```cpp
template<typename T>
void Add(T&& Value)
{
    // 第一份明确拷贝
    ArrayA.Add(Value);

    // 最后一次使用才允许移动
    ArrayB.Add(Forward<T>(Value));
}
```

前提是对象本身支持拷贝。

---

## 16.4 万能引用导致悬空引用

```cpp
template<typename T>
T&& ReturnValue(T&& Value)
{
    return Forward<T>(Value);
}
```

调用：

```cpp
auto&& Ref = ReturnValue(
    FString(TEXT("Player"))
);
```

当前完整表达式结束后，临时 `FString` 被销毁。

随后再访问：

```cpp
UE_LOG(LogTemp, Warning, TEXT("%s"), *Ref);
```

会产生未定义行为。

因为 `Forward` 只能转发引用，无法让经过函数参数转发的临时对象继续存活。

如果需要独立保存对象，可以按值返回。

```cpp
template<typename T>
auto CreateValue(T&& Value)
{
    return Forward<T>(Value);
}
```

对于 `FString`，这里的 `auto` 返回类型会推导为值类型，从而通过拷贝或移动创建返回对象。

---

## 16.5 异步任务中捕获万能引用

UE5 异步加载、异步战斗计算中尤其需要注意。

错误示例：

```cpp
template<typename T>
void ExecuteAsync(T&& Data)
{
    AsyncTask(
        ENamedThreads::GameThread,
        [&Data]()
        {
            Process(Data);
        }
    );
}
```

当异步任务真正执行时，原来的对象可能已经销毁。

可以通过初始化捕获保存独立数据：

```cpp
template<typename T>
void ExecuteAsync(T&& Data)
{
    AsyncTask(
        ENamedThreads::GameThread,

        // 左值拷贝，右值移动
        [SavedData = Forward<T>(Data)]() mutable
        {
            Process(SavedData);
        }
    );
}
```

需要注意，如果 `Data` 是 `UObject*`，按值捕获只复制指针，不会自动保证 UObject 在异步任务执行时仍然有效。

根据需求还需要考虑：

- `TWeakObjectPtr`。
- UObject 的 GC 生命周期。
- 线程安全。
- Actor 是否已销毁。

---

## 16.6 万能引用构造函数抢占拷贝构造

这是中高级面试中可能出现的问题。

```cpp
class FSkill
{
public:

    FSkill() = default;

    FSkill(const FSkill& Other)
    {
        UE_LOG(LogTemp, Warning, TEXT("拷贝构造"));
    }

    template<typename T>
    FSkill(T&& Value)
    {
        UE_LOG(LogTemp, Warning, TEXT("万能引用构造"));
    }
};
```

调用：

```cpp
FSkill A;

FSkill B(A);
```

可能输出：

```text
万能引用构造
```

为什么？

因为此时万能引用推导为：

```cpp
FSkill(FSkill& Value);
```

而拷贝构造是：

```cpp
FSkill(const FSkill& Other);
```

对于普通非 const 左值，前者匹配得更精确。

因此万能引用模板可能抢占原有的拷贝构造函数。

在支持 C++20 的工程中，可以通过约束排除自身类型：

```cpp
template<typename T>
requires (!std::is_same_v<
    std::remove_cvref_t<T>,
    FSkill>)
FSkill(T&& Value)
{
}
```

实际项目中，还应根据构造需求进一步限制允许传入的类型。

---

# 十七、万能引用是否存在性能开销

## 17.1 运行时开销

万能引用的以下机制主要发生在编译期：

- 模板类型推导。
- 引用折叠。
- 重载决议。
- `static_cast` 类型转换。
- 模板实例化。

因此通常不会产生额外的运行时类型判断。

例如：

```cpp
Forward<T>(Value);
```

不需要在运行时执行类似下面的逻辑：

```cpp
if (IsLeftValue)
{
    // 拷贝
}
else
{
    // 移动
}
```

编译器会根据具体模板实例选择对应代码。

---

## 17.2 编译期开销

万能引用也有成本。

例如：

```cpp
template<typename T>
void Test(T&& Value);
```

被不同类型调用：

```cpp
Test(100);

Test(100.f);

Test(FString());

Test(FVector());
```

可能产生多个模板实例。

大量使用后可能增加：

- 编译时间。
- 模板错误信息复杂度。
- 二进制代码体积。
- 头文件依赖。
- 调试难度。

因此在 UE5 项目中，没有必要把所有函数都设计成万能引用。

---

# 十八、UE5 实际开发如何选择参数类型

这是业务开发中最有实用价值的部分。

| 使用需求 | 推荐参数类型 |
|---|---|
| 传递 int32、float 等小型数据 | `T` |
| 只读取大型对象 | `const T&` |
| 修改调用者原始对象 | `T&` |
| 明确消耗调用者对象 | 普通 `T&&` |
| 函数需要保存一份独立数据 | 按值传递后 `MoveTemp` |
| 泛型中间层转发参数 | 万能引用 + `Forward<T>` |
| 泛型工厂创建任意对象 | `Args&&...` |
| 泛型 Lambda | `auto&&` |

### 场景一：只读访问

```cpp
void CalculateDamage(const FSkillData& Data);
```

### 场景二：修改数据

```cpp
void ModifyDamage(FSkillData& Data);
```

### 场景三：接管数组

```cpp
void SetHitTargets(TArray<int32>&& Targets)
{
    HitTargets = MoveTemp(Targets);
}
```

### 场景四：保存一份字符串

```cpp
void SetSkillName(FString InName)
{
    SkillName = MoveTemp(InName);
}
```

### 场景五：泛型事件转发

```cpp
template<typename T>
void DispatchEvent(T&& Event)
{
    EventQueue.Emplace(Forward<T>(Event));
}
```

### 场景六：泛型对象工厂

```cpp
template<typename T, typename... Args>
TUniquePtr<T> CreateObject(Args&&... Params)
{
    return MakeUnique<T>(
        Forward<Args>(Params)...
    );
}
```

万能引用最适合引擎基础设施、容器、对象工厂、泛型事件分发等需要透明传递参数的代码。普通业务函数通常优先使用语义明确的参数类型。

---

# 十九、UE5 C++ 高频面试题及答案

## 1. 什么是万能引用？★★★★★

万能引用又称转发引用，是一种依赖模板类型推导和引用折叠机制的特殊引用形式。

```cpp
template<typename T>
void Func(T&& Value);
```

传入左值时，`T` 推导为左值引用类型，经过引用折叠得到左值引用。

传入右值时，`T` 推导为非引用类型，最终得到右值引用。

通常配合 `Forward<T>` 实现完美转发。

---

## 2. 万能引用和右值引用有什么区别？★★★★★

普通右值引用：

```cpp
void Test(FString&& Value);
```

类型已经确定，只能直接绑定合适的右值。

万能引用：

```cpp
template<typename T>
void Test(T&& Value);
```

类型参与推导，可以根据实参推导为左值引用或者右值引用。

核心判断依据是是否满足转发引用的模板推导条件。

---

## 3. 引用折叠规则是什么？★★★★★

```cpp
T&  + &   → T&
T&  + &&  → T&
T&& + &   → T&
T&& + &&  → T&&
```

有左则左，全右才右。

---

## 4. 为什么万能引用需要配合 Forward？★★★★★

因为具名右值引用变量在普通表达式中是左值。

直接将参数传递给下游函数，会丢失调用者原来的右值属性。

`Forward<T>` 利用模板推导结果和引用折叠恢复正确的值类别。

---

## 5. Forward 和 MoveTemp 的区别？★★★★★

核心实现：

```cpp
// Forward
static_cast<T&&>(Value);

// MoveTemp
static_cast<std::remove_reference_t<T>&&>(Value);
```

`Forward` 保留模板参数中的引用信息，根据原始参数进行转发。

`MoveTemp` 移除引用后再转换为右值，明确表达当前对象允许被移动。

---

## 6. MoveTemp 是否真正移动了数据？★★★★★

没有。

`MoveTemp` 本身只进行类型转换。

```cpp
FString B = MoveTemp(A);
```

真正转移内部资源的是 `FString` 的移动构造函数。

同理：

```cpp
B = MoveTemp(A);
```

真正执行资源转移的是移动赋值运算符。

---

## 7. 为什么 const 对象通常不能被移动？★★★★

典型移动构造函数声明为：

```cpp
FSkillData(FSkillData&& Other);
```

移动通常需要修改源对象的内部资源状态。

而：

```cpp
const FSkillData&&
```

不能直接绑定到上述非 const 右值引用参数。

因此使用标准库 `std::move` 转换 const 对象后，可能依然选择拷贝构造。

UE 的 `MoveTemp` 则通过编译期检查直接拒绝这种调用。

---

## 8. TArray::Add 中的 ElementType&& 是万能引用吗？★★★★★

不是。

因为 `ElementType` 已经由类模板确定。

```cpp
TArray<FString> Array;
```

此时：

```cpp
Add(ElementType&& Item);
```

相当于：

```cpp
Add(FString&& Item);
```

属于普通右值引用。

而：

```cpp
template<typename... ArgsType>
SizeType Emplace(ArgsType&&... Args);
```

其中的 `ArgsType` 属于当前成员函数模板，每个参数独立推导，所以属于万能引用。

---

## 9. Emplace 为什么能够减少拷贝？★★★★★

`Emplace` 使用：

- 可变参数模板接收任意构造参数。
- 万能引用绑定不同值类别。
- `Forward` 实现完美转发。
- Placement New 在数组内部直接构造对象。

因此可以避免先创建一个完整的临时元素，再将其移动或拷贝进数组。

---

## 10. 万能引用会延长对象生命周期吗？★★★★

不能依赖万能引用或完美转发来延长传入临时对象的生命周期。

临时对象绑定到函数引用参数时，通常存活到包含该函数调用的完整表达式结束。

如果将参数引用保存到成员变量、异步任务或者通过函数返回，就可能产生悬空引用。

---

## 11. 为什么不全部使用万能引用代替 const T&？★★★★

原因包括：

- 接口语义不够明确。
- 产生额外模板实例。
- 增加编译开销。
- 容易抢占已有函数重载。
- 容易错误移动调用者的数据。
- 增加生命周期管理难度。

对于只读业务逻辑，`const T&` 通常更加合理。

---

## 12. 万能引用和完美转发的关系是什么？★★★★★

万能引用负责接收不同值类别的参数，并通过模板类型推导保存原始引用信息。

完美转发负责利用这些信息，将参数以正确的值类别继续传递给下游函数。

两者配合，即可实现泛型参数的高效传递。

---

# 二十、最终知识体系总结

```mermaid
flowchart TD
    A["C++ 左值与右值"]

    A --> B["左值引用 T&"]
    A --> C["右值引用 T&&"]

    B --> D["模板类型推导"]
    C --> D
    D --> E["引用折叠"]

    E --> F["万能引用 T&&"]

    F --> G["Forward 完美转发"]
    F --> H["MoveTemp 移动转换"]

    G --> I["保留参数值类别"]
    H --> J["允许资源转移"]

    I --> K["拷贝或移动构造"]
    J --> K

    K --> L["TArray Emplace"]
    K --> M["智能指针工厂"]
    K --> N["泛型事件系统"]
```

最后，面试前重点记住下面五句话：

1. **万能引用 = 模板类型推导 + 引用折叠。**
2. **引用折叠规则是有左则左，全右才右。**
3. **具名右值引用变量在普通表达式中是左值。**
4. **Forward 保留原始参数的左值、右值属性，MoveTemp 将允许的对象转换为右值。**
5. **Forward 和 MoveTemp 本身都不移动资源，真正执行资源转移的是后续的移动构造、移动赋值等操作。**

对于 UE5 中高级游戏客户端岗位，尤其建议掌握 `Forward` 和 `MoveTemp` 的源码区别，以及 `TArray::Add` 和 `TArray::Emplace` 如何利用这些机制减少对象构造与数据拷贝。这几个知识点经常会被串联起来考察。
