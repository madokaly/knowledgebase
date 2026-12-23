# 详解 C++ 类型萃取（Type Traits）与 SFINAE

类型萃取和 SFINAE 是 **C++ 模板元编程（Template Metaprogramming，TMP）** 中非常核心的知识，也是阅读 UE5 引擎源码、STL 容器源码、智能指针源码时经常遇到的技术。

尤其是在 UE5 中，你经常会看到类似下面的代码。

```cpp
template<typename T>
typename TEnableIf<
    TIsDerivedFrom<T, UObject>::Value,
    void
>::Type
ProcessObject(T* Object)
{
    // 处理 UObject 对象
}
```

或者标准 C++ 中的写法。

```cpp
template<typename T>
std::enable_if_t<std::is_integral_v<T>, void>
PrintValue(T Value)
{
    // 只允许整数类型调用
}
```

第一次看到这些代码，很容易产生几个疑问。

- `TIsDerivedFrom` 是怎么判断继承关系的？
- `::Value` 和 `::Type` 分别是什么？
- 为什么返回值前面还有一个 `typename`？
- `enable_if` 是怎么限制模板参数类型的？
- 类型不满足条件时，为什么有时候不会编译报错？
- `if constexpr` 与 SFINAE 有什么区别？
- C++20 的 Concepts 又解决了什么问题？

下面从基础原理一直讲到 UE5 实际应用，并结合游戏客户端开发中的常见面试题进行分析。

---

# 一、核心概念总览

| 技术 | 中文名称 | 核心作用 | 学习优先级 |
|---|---|---|---|
| Type Traits | 类型萃取、类型特征 | 编译期获取类型信息 | ★★★★★ |
| Template Specialization | 模板特化 | 针对特定类型提供特殊实现 | ★★★★★ |
| Partial Specialization | 模板偏特化 | 针对某一类类型提供特殊实现 | ★★★★★ |
| SFINAE | 替换失败并非错误 | 编译期筛选模板候选 | ★★★★★ |
| `std::enable_if` | 条件启用 | 控制模板是否参与重载决议 | ★★★★★ |
| `std::void_t` | 类型检测辅助工具 | 检测类型或表达式是否合法 | ★★★★ |
| `decltype` | 类型推导 | 获取表达式对应的类型 | ★★★★★ |
| `std::declval` | 表达式构造工具 | 无须构造对象即可进行类型检测 | ★★★★ |
| `if constexpr` | 编译期条件分支 | 根据编译期条件选择实现 | ★★★★★ |
| `static_assert` | 编译期断言 | 编译期检查条件 | ★★★★★ |
| Concepts | 概念、模板约束 | 更直观地约束模板参数 | ★★★★ |
| `requires` | 约束关键字 | 描述模板需要满足的条件 | ★★★★ |

它们之间的关系如下。

```mermaid
flowchart TD
    A["C++ 模板元编程"] --> B["Type Traits<br/>获取类型信息"]
    A --> C["SFINAE<br/>筛选模板候选"]
    A --> D["编译期分支与检查"]
    A --> E["C++20 Concepts<br/>声明模板约束"]

    B --> B1["is_pointer<br/>是否为指针"]
    B --> B2["is_base_of<br/>是否存在继承关系"]
    B --> B3["remove_reference<br/>移除引用"]

    C --> C1["enable_if<br/>条件启用"]
    C --> C2["void_t<br/>检测表达式"]

    D --> D1["if constexpr<br/>选择实现"]
    D --> D2["static_assert<br/>检查合法性"]

    B --> C1
    B --> D1
    B --> E
```

先记住三个最核心的区别。

- **Type Traits 负责判断类型有什么特征。**
- **SFINAE 负责在模板替换失败时淘汰候选。**
- **if constexpr 负责在模板内部选择需要实例化的代码。**

---

# 二、什么是类型萃取（Type Traits）

## 2.1 基本概念

类型萃取是一种在**编译期间获取、判断、提取或者转换类型信息**的技术。

例如，假设我们有以下类型。

```cpp
int
float
int*
const int
int&
ACharacter
UObject
```

我们希望在编译期间知道以下信息。

- 当前类型是不是整数？
- 当前类型是不是指针？
- 当前类型是不是引用？
- 当前类型有没有 `const` 修饰？
- 当前类型是否继承自 `UObject`？
- 当前类型是否支持移动构造？
- 当前类型是否可以安全地按字节复制？
- 如何移除当前类型的引用和 `const`？

C++ 标准库提供了专门的头文件。

```cpp
#include <type_traits>
```

例如下面的代码。

```cpp
#include <type_traits>

int main()
{
    // 判断是否为整数类型
    static_assert(std::is_integral_v<int>);

    // 判断是否为浮点类型
    static_assert(std::is_floating_point_v<float>);

    // 判断是否为指针
    static_assert(std::is_pointer_v<int*>);

    // 判断是否为引用
    static_assert(std::is_reference_v<int&>);

    // 判断是否具有 const 修饰
    static_assert(std::is_const_v<const int>);

    // 判断两个类型是否完全相同
    static_assert(std::is_same_v<int, int>);

    // float 不是整数
    static_assert(!std::is_integral_v<float>);
}
```

这些判断在编译期间就已经完成。

例如以下表达式。

```cpp
std::is_pointer_v<int*>
```

在编译期间就可以得到。

```cpp
true
```

而下面的表达式。

```cpp
std::is_pointer_v<float>
```

得到的结果为。

```cpp
false
```

类型萃取本身通常不需要运行时类型查询，也不需要在运行时遍历继承关系。

---

## 2.2 为什么需要类型萃取？

假设我们正在开发一款 UE5 动作游戏，需要实现一个通用的数据复制函数。

```cpp
template<typename T>
void CopyData(T* Dest, const T* Src, int Count)
{
    // 如何高效复制任意类型的数据？
}
```

可能传入不同的数据类型。

```cpp
int
float
FString
TArray<int32>
FSkillData
```

不同类型有不同的复制要求。

| 类型 | 复制方式 |
|---|---|
| `int` | 满足条件时可以使用 memcpy |
| `float` | 满足条件时可以使用 memcpy |
| 简单数值结构体 | 可以根据类型特征判断 |
| `FString` | 需要遵守自身复制语义 |
| `TArray` | 需要遵守容器复制语义 |
| 管理动态内存的对象 | 通常需要调用复制操作 |

如果直接对所有类型使用 `memcpy`，可能导致资源重复释放、悬空指针、内存泄漏等问题。

此时可以使用类型萃取。

```cpp
#include <cstring>
#include <type_traits>
#include <cstddef>

template<typename T>
void CopyData(T* Dest, const T* Src, std::size_t Count)
{
    // 假设源和目标均为有效、已构造且互不重叠的对象数组
    if constexpr (std::is_trivially_copyable_v<T>)
    {
        // 平凡可复制类型，可以直接复制对象字节
        std::memcpy(Dest, Src, sizeof(T) * Count);
    }
    else
    {
        // 非平凡类型，调用复制赋值运算符
        for (std::size_t i = 0; i < Count; ++i)
        {
            Dest[i] = Src[i];
        }
    }
}
```

编译器会根据传入的类型，选择相应的实现。

```mermaid
flowchart TD
    A["CopyData&lt;T&gt;"] --> B{"编译期判断<br/>是否平凡可复制"}

    B -->|"是"| C["实例化 memcpy 分支"]
    B -->|"否"| D["实例化复制赋值分支"]

    C --> E["int、float 等"]
    D --> F["FString 等非平凡类型"]
```

这就是类型萃取在游戏引擎中的重要价值。

**让同一套泛型代码，根据不同类型的特征，在编译期间选择正确且高效的实现。**

注意，平凡可复制也不意味着可以直接用于网络序列化，还需要考虑字节序、内存对齐、填充字节和指针等问题。

---

# 三、类型萃取的底层实现原理

理解类型萃取之前，需要先掌握模板特化与模板偏特化。

## 3.1 普通模板（主模板）

```cpp
template<typename T>
struct TMyType
{
    static constexpr bool Value = false;
};
```

这里定义了一个类模板，其中包含一个静态编译期常量。

```cpp
TMyType<int>::Value;     // false
TMyType<float>::Value;   // false
TMyType<int*>::Value;    // false
```

因为所有类型都使用同一份主模板。

---

## 3.2 模板全特化（Full Specialization）

针对某个具体类型，提供专门的实现。

```cpp
// 主模板
template<typename T>
struct TIsInt
{
    static constexpr bool Value = false;
};

// 全特化
// 当 T 为 int 时使用该版本
template<>
struct TIsInt<int>
{
    static constexpr bool Value = true;
};
```

使用方式如下。

```cpp
static_assert(TIsInt<int>::Value);
static_assert(!TIsInt<float>::Value);
static_assert(!TIsInt<double>::Value);
static_assert(!TIsInt<int*>::Value);
```

编译器的匹配过程如下。

| 传入类型 | 匹配版本 | Value |
|---|---|---|
| `int` | 全特化版本 | true |
| `float` | 主模板 | false |
| `double` | 主模板 | false |
| `int*` | 主模板 | false |
| `const int` | 主模板 | false |

这就是一个最简单的自定义类型萃取。

---

## 3.3 模板偏特化（Partial Specialization）

偏特化可以匹配一类具有共同结构的类型。

例如，我们希望判断一个类型是不是指针。

### 手写一个 `is_pointer`

```cpp
// 主模板
// 默认认为不是指针
template<typename T>
struct TMyIsPointer
{
    static constexpr bool Value = false;
};

// 偏特化
// 只要满足 T* 这种形式，就匹配该版本
template<typename T>
struct TMyIsPointer<T*>
{
    static constexpr bool Value = true;
};
```

测试代码。

```cpp
static_assert(!TMyIsPointer<int>::Value);

static_assert(TMyIsPointer<int*>::Value);

static_assert(TMyIsPointer<float*>::Value);

static_assert(TMyIsPointer<int**>::Value);

static_assert(TMyIsPointer<const int*>::Value);
```

### 编译器是如何匹配的？

以 `int*` 为例。

```cpp
TMyIsPointer<int*>
```

编译器发现它可以匹配下面的偏特化。

```cpp
TMyIsPointer<T*>
```

此时推导出。

```cpp
T = int
```

所以得到。

```cpp
Value = true;
```

再看二级指针。

```cpp
TMyIsPointer<int**>
```

仍然可以匹配。

```cpp
TMyIsPointer<T*>
```

此时。

```cpp
T = int*
```

因此结果仍然是 `true`。

```mermaid
flowchart TD
    A["输入类型"] --> B{"能否匹配 T* 偏特化"}

    B -->|"int*"| C["T = int"]
    B -->|"float*"| D["T = float"]
    B -->|"int**"| E["T = int*"]
    B -->|"int"| F["使用主模板"]

    C --> G["Value = true"]
    D --> G
    E --> G
    F --> H["Value = false"]
```

### 这里有一个容易忽略的问题

```cpp
TMyIsPointer<int* const>::Value
```

上面的简化版本将返回 `false`。

因为 `int* const` 是一个自身带有 `const` 修饰的指针。

完整一些的实现可以先移除顶层限定符。

```cpp
template<typename T>
struct TMyIsPointerImpl
{
    static constexpr bool Value = false;
};

template<typename T>
struct TMyIsPointerImpl<T*>
{
    static constexpr bool Value = true;
};

// 先移除顶层 const 和 volatile，再判断
template<typename T>
struct TMyIsPointer
    : TMyIsPointerImpl<std::remove_cv_t<T>>
{
};
```

现在就可以正确处理。

```cpp
static_assert(TMyIsPointer<int* const>::Value);
static_assert(TMyIsPointer<const int*>::Value);
```

实际开发中直接使用 `std::is_pointer_v<T>` 即可。

---

## 3.4 手写一个 `is_same`

这也是 C++ 模板面试中非常经典的一道题。

要求判断两个类型是否完全相同。

```cpp
// 主模板
template<typename T, typename U>
struct TMyIsSame
{
    static constexpr bool Value = false;
};

// 偏特化
// 两个模板参数必须能够匹配成同一个 T
template<typename T>
struct TMyIsSame<T, T>
{
    static constexpr bool Value = true;
};
```

测试代码。

```cpp
static_assert(TMyIsSame<int, int>::Value);

static_assert(!TMyIsSame<int, float>::Value);

static_assert(!TMyIsSame<int, const int>::Value);

static_assert(!TMyIsSame<int, int&>::Value);

static_assert(TMyIsSame<int*, int*>::Value);
```

原理非常简单。

```cpp
TMyIsSame<int, int>
```

可以匹配。

```cpp
TMyIsSame<T, T>
```

而下面的类型。

```cpp
TMyIsSame<int, float>
```

无法找到同一个 `T` 同时匹配 `int` 和 `float`，所以使用主模板。

---

## 3.5 手写一个 `remove_reference`

类型萃取除了判断类型，还可以转换类型。

例如将以下类型进行转换。

| 原类型 | 结果类型 |
|---|---|
| `int&` | `int` |
| `int&&` | `int` |
| `const int&` | `const int` |
| `float` | `float` |

实现方式如下。

```cpp
// 主模板
// 普通类型保持不变
template<typename T>
struct TMyRemoveReference
{
    using Type = T;
};

// 左值引用偏特化
template<typename T>
struct TMyRemoveReference<T&>
{
    using Type = T;
};

// 右值引用偏特化
template<typename T>
struct TMyRemoveReference<T&&>
{
    using Type = T;
};
```

使用方式。

```cpp
using A = TMyRemoveReference<int&>::Type;
// A = int

using B = TMyRemoveReference<float&&>::Type;
// B = float

using C = TMyRemoveReference<const int&>::Type;
// C = const int
```

注意这里使用的是 `Type`，因为我们需要得到一种类型。

而之前使用的是 `Value`，因为需要得到一个布尔值。

---

# 四、深入理解 `::value`、`::type`、`_v`、`_t`

这是阅读 STL 和 UE 源码必须掌握的知识。

## 4.1 `::value` 表示编译期数值

```cpp
std::is_pointer<int*>::value
```

近似于访问下面的静态成员。

```cpp
struct Example
{
    static constexpr bool value = true;
};
```

因此可以直接使用。

```cpp
constexpr bool bIsPointer =
    std::is_pointer<int*>::value;
```

---

## 4.2 `::type` 表示类型别名

```cpp
std::remove_reference<int&>::type
```

近似于访问下面的类型别名。

```cpp
struct Example
{
    using type = int;
};
```

因此可以用它声明变量。

```cpp
std::remove_reference<int&>::type A = 100;

// 相当于
int B = 100;
```

---

## 4.3 `_v` 和 `_t` 是什么？

为了减少模板代码的复杂程度，标准库提供了简写形式。

| 完整写法 | 简写 | 引入版本 |
|---|---|---|
| `std::is_pointer<T>::value` | `std::is_pointer_v<T>` | C++17 |
| `std::is_same<T,U>::value` | `std::is_same_v<T,U>` | C++17 |
| `std::is_integral<T>::value` | `std::is_integral_v<T>` | C++17 |
| `typename std::remove_reference<T>::type` | `std::remove_reference_t<T>` | C++14 |
| `typename std::remove_const<T>::type` | `std::remove_const_t<T>` | C++14 |
| `typename std::enable_if<B,T>::type` | `std::enable_if_t<B,T>` | C++14 |

它们的简化实现如下。

```cpp
// _v 本质上是变量模板
template<typename T>
inline constexpr bool MyIsPointer_v =
    TMyIsPointer<T>::Value;

// _t 本质上是别名模板
template<typename T>
using MyRemoveReference_t =
    typename TMyRemoveReference<T>::Type;
```

记忆方法。

- **v = value，得到一个值。**
- **t = type，得到一种类型。**

---

## 4.4 为什么前面需要 `typename`？

例如。

```cpp
template<typename T>
void Test()
{
    typename TMyRemoveReference<T>::Type Value{};
}
```

这里的 `TMyRemoveReference<T>::Type` 依赖模板参数 `T`。

编译器在解析模板定义时，通常无法确定 `Type` 到底是一个类型成员，还是一个静态数据成员。

例如下面两个结构体。

```cpp
struct A
{
    using Type = int;
};

struct B
{
    static constexpr int Type = 100;
};
```

虽然都叫 `Type`，含义完全不同。

因此，在需要消除这种歧义的上下文中，我们使用 `typename` 告诉编译器。

```cpp
typename T::Type
```

这里的 `Type` 应该按照类型进行解析。

这种名称称为 **Dependent Name（依赖名称）**。

使用 `_t` 可以减少这种写法。

```cpp
template<typename T>
void Test()
{
    std::remove_reference_t<T> Value{};
}
```

C++20 在部分明确要求类型的上下文中允许省略 `typename`，但依赖名称消歧义的规则仍然值得掌握。

---

# 五、`integral_constant`、`true_type`、`false_type`

在标准库类型萃取源码中，经常能够看到以下写法。

```cpp
template<typename T>
struct IsPointer : std::false_type
{
};

template<typename T>
struct IsPointer<T*> : std::true_type
{
};
```

为什么继承一个 `true_type` 就能表示 `true`？

## 5.1 integral_constant

`std::integral_constant` 可以把一个编译期常量封装成一种类型。

简化实现如下。

```cpp
template<typename T, T V>
struct TIntegralConstant
{
    // 编译期常量
    static constexpr T value = V;

    // 常量的类型
    using value_type = T;

    // 当前类型自身
    using type = TIntegralConstant<T, V>;

    // 支持隐式转换为对应的值
    constexpr operator T() const noexcept
    {
        return value;
    }
};
```

例如。

```cpp
using Five = TIntegralConstant<int, 5>;

static_assert(Five::value == 5);
```

这里把整数 `5` 包装成了一个类型。

---

## 5.2 true_type 与 false_type

标准库中的定义可以理解为。

```cpp
using true_type =
    std::integral_constant<bool, true>;

using false_type =
    std::integral_constant<bool, false>;
```

因此下面两种写法在获取 `value` 这件事上效果相同。

```cpp
struct A
{
    static constexpr bool value = true;
};
```

```cpp
struct A : std::true_type
{
};
```

后一种还继承了 `integral_constant` 提供的其他接口。这也是标准库构建大量类型萃取工具的基础。[eel.is](https://eel.is/c%2B%2Bdraft/meta.help?utm_source=chatgpt.com)

于是之前的 `is_same` 可以写得非常简洁。

```cpp
template<typename T, typename U>
struct MyIsSame : std::false_type
{
};

template<typename T>
struct MyIsSame<T, T> : std::true_type
{
};
```

---

# 六、最常用的类型萃取工具

以下重点保留 C++ 游戏客户端开发和面试里值得优先掌握的内容。

## 6.1 类型判断类

| 类型萃取 | 中文含义 | 示例结果 |
|---|---|---|
| `is_same_v<T,U>` | 两个类型是否完全相同 | `<int,int>` 为 true |
| `is_integral_v<T>` | 是否为整数类型 | `<int>` 为 true |
| `is_floating_point_v<T>` | 是否为浮点类型 | `<float>` 为 true |
| `is_arithmetic_v<T>` | 是否为算术类型 | `<double>` 为 true |
| `is_pointer_v<T>` | 是否为指针 | `<int*>` 为 true |
| `is_reference_v<T>` | 是否为引用 | `<int&>` 为 true |
| `is_lvalue_reference_v<T>` | 是否为左值引用 | `<int&>` 为 true |
| `is_rvalue_reference_v<T>` | 是否为右值引用 | `<int&&>` 为 true |
| `is_const_v<T>` | 是否具有顶层 const | `<const int>` 为 true |
| `is_array_v<T>` | 是否为数组 | `<int[10]>` 为 true |
| `is_class_v<T>` | 是否为非联合类类型 | `<FVector>` 为 true |
| `is_enum_v<T>` | 是否为枚举 | `<EMovementMode>` 为 true |
| `is_base_of_v<Base,T>` | 是否存在基类关系 | `<UObject,AActor>` 为 true |

---

## 6.2 类型转换类

| 类型萃取 | 作用 | 输入 | 输出 |
|---|---|---|---|
| `remove_reference_t` | 移除引用 | `int&` | `int` |
| `remove_const_t` | 移除顶层 const | `const int` | `int` |
| `remove_cv_t` | 移除顶层 const、volatile | `const volatile int` | `int` |
| `remove_cvref_t` | 移除引用和顶层限定符 | `const int&` | `int` |
| `remove_pointer_t` | 移除一层指针 | `int**` | `int*` |
| `add_pointer_t` | 添加指针 | `int` | `int*` |
| `add_lvalue_reference_t` | 添加左值引用 | `int` | `int&` |
| `add_rvalue_reference_t` | 添加右值引用 | `int` | `int&&` |
| `decay_t` | 模拟按值传参的类型退化 | `int[5]` | `int*` |
| `conditional_t` | 根据条件选择类型 | `true,int,float` | `int` |

其中 `remove_cvref_t` 在 C++20 引入。

---

## 6.3 构造、复制与移动能力判断

这些在容器、智能指针和内存管理源码中非常重要。

| 类型萃取 | 中文含义 |
|---|---|
| `is_default_constructible_v<T>` | 能否默认构造 |
| `is_constructible_v<T,Args...>` | 能否通过指定参数构造 |
| `is_copy_constructible_v<T>` | 能否复制构造 |
| `is_move_constructible_v<T>` | 能否使用右值构造 |
| `is_copy_assignable_v<T>` | 能否复制赋值 |
| `is_move_assignable_v<T>` | 能否使用右值赋值 |
| `is_trivially_copyable_v<T>` | 是否平凡可复制 |
| `is_trivially_destructible_v<T>` | 是否平凡析构 |
| `is_nothrow_move_constructible_v<T>` | 使用右值构造是否不会抛出异常 |
| `is_convertible_v<From,To>` | 能否隐式转换 |
| `is_invocable_v<F,Args...>` | 指定参数能否调用该对象 |

### 一个非常容易出错的面试题

```cpp
struct FTest
{
    FTest() = default;

    FTest(const FTest&)
    {
        // 复制构造
    }
};
```

这个类没有专门定义移动构造函数。

下面的结果是什么？

```cpp
std::is_move_constructible_v<FTest>
```

答案是。

```cpp
true
```

因为下面的代码合法。

```cpp
FTest A;

FTest B(std::move(A));
```

右值可以绑定到 `const FTest&`，所以仍然可以调用复制构造函数。

**`is_move_constructible` 判断的是能否使用右值完成构造，不能据此证明类型一定拥有独立的移动构造函数。**

这也与之前讲过的 `std::move` 有关，`std::move` 本身只负责进行类型转换。

---

# 七、类型萃取中最容易踩的坑

## 7.1 `const int&` 是不是 const 类型？

```cpp
std::is_const_v<const int&>
```

结果为。

```cpp
false
```

原因在于当前类型是引用，`const` 修饰的是被引用的对象。

如果希望判断被引用的类型是否具有 `const`，需要先移除引用。

```cpp
using T = const int&;

static_assert(
    std::is_const_v<
        std::remove_reference_t<T>
    >
);
```

执行过程如下。

```mermaid
flowchart LR
    A["const int&"] -->|"remove_reference"| B["const int"]
    B -->|"is_const"| C["true"]
```

---

## 7.2 `const int*` 与 `int* const`

```cpp
using A = const int*;

using B = int* const;
```

| 判断 | A | B |
|---|---|---|
| `is_pointer_v` | true | true |
| `is_const_v` | false | true |
| 指针自身能否修改 | 可以 | 不可以 |
| 能否通过该指针修改所指对象 | 不可以 | 可以 |

```cpp
static_assert(!std::is_const_v<const int*>);

static_assert(std::is_const_v<int* const>);
```

如果希望判断指向对象是否为 `const`。

```cpp
using T = const int*;

static_assert(
    std::is_const_v<
        std::remove_pointer_t<T>
    >
);
```

---

## 7.3 `remove_reference`、`remove_cvref`、`decay` 的区别

这是面试中非常值得掌握的一组对比。

| 原类型 | `remove_reference_t` | `remove_cvref_t` | `decay_t` |
|---|---|---|---|
| `int&` | `int` | `int` | `int` |
| `const int&` | `const int` | `int` | `int` |
| `int&&` | `int` | `int` | `int` |
| `int[5]` | `int[5]` | `int[5]` | `int*` |
| `const int(&)[5]` | `const int[5]` | `int[5]` | `const int*` |
| `void()` | `void()` | `void()` | `void(*)()` |

`std::decay_t` 除了移除引用和适当的限定符，还会进行数组到指针、函数到函数指针的类型退化。[eel.is](https://eel.is/c%2B%2Bdraft/meta.trans.other?utm_source=chatgpt.com)

### 在万能引用中的应用

```cpp
template<typename T>
void Process(T&& Value)
{
    // 获取去掉引用和顶层 const 后的实际类型
    using RawType = std::remove_cvref_t<T>;

    if constexpr (std::is_same_v<RawType, int>)
    {
        // 处理整数
    }
}
```

调用代码。

```cpp
int A = 10;
const int B = 20;

Process(A);
Process(B);
Process(30);
```

| 调用 | 推导出的 T | RawType |
|---|---|---|
| `Process(A)` | `int&` | `int` |
| `Process(B)` | `const int&` | `int` |
| `Process(30)` | `int` | `int` |

如果直接使用以下判断。

```cpp
std::is_same_v<T, int>
```

前两个调用都会得到 `false`。

这就是为什么很多泛型代码会先对类型进行标准化处理。

---

# 八、什么是 SFINAE？

## 8.1 基本概念

SFINAE 的全称为。

> Substitution Failure Is Not An Error  
> 替换失败并非错误。

这里的替换指的是，将模板参数替换为具体类型的过程。

例如。

```cpp
template<typename T>
void Test(T Value)
{
}
```

调用。

```cpp
Test(100);
```

编译器推导出。

```cpp
T = int
```

从而形成对应的函数模板特化。

```cpp
void Test(int Value)
{
}
```

如果在替换模板参数的过程中，函数类型或模板参数声明等直接上下文出现了不合法的类型或表达式，那么在适用 SFINAE 的场合，编译器会淘汰这个候选，并继续寻找其他可用候选。

这就是 SFINAE 的核心机制。[eel.is](https://eel.is/c%2B%2Bdraft/temp.deduct.general?utm_source=chatgpt.com)

---

## 8.2 最简单的 SFINAE 示例

先不使用 `enable_if`，直接观察编译器的行为。

```cpp
#include <iostream>

// 候选函数 1
template<typename T>
void Test(T Value, typename T::Type* = nullptr)
{
    std::cout << "存在嵌套类型 Type\n";
}

// 候选函数 2
void Test(...)
{
    std::cout << "进入备用版本\n";
}
```

定义一个结构体。

```cpp
struct FPlayer
{
    using Type = int;
};
```

调用代码。

```cpp
FPlayer Player;

Test(Player);
Test(100);
Test(3.14f);
```

输出结果为。

```text
存在嵌套类型 Type
进入备用版本
进入备用版本
```

### 情况一：传入 FPlayer

```cpp
Test(Player);
```

编译器推导出。

```cpp
T = FPlayer
```

将类型代入模板声明。

```cpp
void Test(
    FPlayer Value,
    FPlayer::Type* = nullptr
);
```

由于存在。

```cpp
using Type = int;
```

所以可以得到合法的函数声明。

```cpp
void Test(
    FPlayer Value,
    int* = nullptr
);
```

第一个候选匹配更好，因此被调用。

### 情况二：传入 int

```cpp
Test(100);
```

编译器推导出。

```cpp
T = int
```

尝试替换后，等价于要求存在以下类型。

```cpp
int::Type
```

显然 `int` 没有嵌套类型 `Type`。

因此第一个模板发生替换失败，被淘汰。

剩余的候选为。

```cpp
void Test(...)
```

最终调用备用版本。

---

## 8.3 SFINAE 的完整处理流程

```mermaid
flowchart TD
    A["调用 Test 参数"] --> B["查找同名候选函数"]
    B --> C["推导模板参数 T"]
    C --> D["将 T 替换到模板声明中"]

    D --> E{"直接上下文中的替换是否合法"}

    E -->|"合法"| F["保留模板候选"]
    E -->|"不合法"| G["SFINAE 淘汰该候选"]

    F --> H["进行重载决议"]
    G --> H

    H --> I{"是否存在唯一最佳候选"}

    I -->|"存在"| J["选择对应函数"]
    I -->|"不存在"| K["编译错误"]

    J --> L["按需实例化函数体"]
```

这是针对常见函数模板调用的简化流程。

**SFINAE 并不保证程序一定能编译成功。**

如果所有候选都被淘汰，或者存在多个同样优秀的候选，最终依然会编译失败。

---

# 九、SFINAE 的生效范围（面试重点）

这是整个 SFINAE 中最容易理解错误的地方。

## 9.1 返回值类型替换失败

```cpp
template<typename T>
typename T::Type GetValue(T Object)
{
    return {};
}

int GetValue(...)
{
    return -1;
}
```

调用。

```cpp
GetValue(100);
```

由于以下类型不存在。

```cpp
int::Type
```

第一个候选发生 SFINAE，最终调用备用函数。

返回 `-1`。

---

## 9.2 参数类型替换失败

```cpp
template<typename T>
void Test(T Object, typename T::Type* = nullptr)
{
}

void Test(...)
{
}
```

同样可以发生 SFINAE。

---

## 9.3 模板参数声明替换失败

```cpp
template<
    typename T,
    typename = typename T::Type
>
void Test(T Object)
{
}

void Test(...)
{
}
```

当 `T::Type` 不存在时，第一个候选被淘汰。

---

## 9.4 函数体内部发生错误

下面的代码就完全不同了。

```cpp
template<typename T>
void Test(T Object)
{
    // 错误出现在函数体内部
    typename T::Type Value{};
}

void Test(...)
{
}
```

调用。

```cpp
Test(100);
```

这次会直接编译失败。

为什么？

因为编译器最开始检查的函数声明是合法的。

```cpp
void Test(int Object);
```

它比省略号版本匹配得更好，所以被选中。

之后实例化函数体时才发现。

```cpp
int::Type
```

无法成立。

此时已经完成重载决议，不会重新回头寻找备用重载。

## 9.5 对比总结

| 错误出现的位置 | 是否可能触发 SFINAE |
|---|---|
| 依赖模板参数的返回值类型 | 可以 |
| 依赖模板参数的函数参数类型 | 可以 |
| 模板参数声明 | 可以 |
| 返回类型中的直接 `decltype` 表达式 | 可以 |
| 类模板偏特化匹配 | 可以 |
| 函数体内部 | 不可以 |
| 函数体中的 `static_assert` 失败 | 不可以 |
| 为推导 `auto` 返回值而实例化函数体时出错 | 通常为硬错误 |
| 替换过程中额外实例化其他模板，其内部发生错误 | 通常为硬错误 |

标准中将这个边界称为 **Immediate Context（直接上下文）**。由替换间接引发的其他模板实例化错误，也可能直接导致编译失败。[eel.is](https://eel.is/c%2B%2Bdraft/temp.deduct.general?utm_source=chatgpt.com)

**面试时一定要强调 SFINAE 的适用范围。**

---

# 十、`std::enable_if` 详解

`std::enable_if` 是利用 SFINAE 实现条件启用的经典工具。

## 10.1 基本语法

```cpp
std::enable_if<条件, 返回类型>::type
```

也可以简写成。

```cpp
std::enable_if_t<条件, 返回类型>
```

例如。

```cpp
std::enable_if_t<true, int>
```

结果为。

```cpp
int
```

而下面的写法。

```cpp
std::enable_if_t<false, int>
```

无法得到合法类型。

当这种失败发生在适用 SFINAE 的模板替换上下文中，就可以淘汰当前候选。

---

## 10.2 手写一个 enable_if

它的底层原理其实非常简单。

```cpp
// 主模板
// 默认情况下没有 type 成员
template<bool Condition, typename T = void>
struct MyEnableIf
{
};

// 当 Condition 为 true 时匹配偏特化
template<typename T>
struct MyEnableIf<true, T>
{
    using type = T;
};
```

使用方式。

```cpp
using A = MyEnableIf<true, int>::type;

// A 等于 int
```

再看下面的代码。

```cpp
using B = MyEnableIf<false, int>::type;

// 编译错误
```

因为主模板中根本没有 `type`。

把它简写成 `_t`。

```cpp
template<bool Condition, typename T = void>
using MyEnableIf_t =
    typename MyEnableIf<Condition, T>::type;
```

整个底层实现就完成了。

```mermaid
flowchart TD
    A["enable_if 条件与类型 T"] --> B{"Condition"}

    B -->|"true"| C["匹配偏特化"]
    B -->|"false"| D["匹配主模板"]

    C --> E["存在 type = T"]
    D --> F["不存在 type"]

    E --> G["替换成功"]
    F --> H{"是否处于 SFINAE 上下文"}

    H -->|"是"| I["淘汰候选"]
    H -->|"否"| J["编译错误"]
```

标准库对 `enable_if` 的要求也是在条件为真时提供 `type`，为假时不提供该成员。[eel.is](https://eel.is/c%2B%2Bdraft/meta.trans.other?utm_source=chatgpt.com)

---

# 十一、enable_if 的三种常用写法

## 11.1 写在返回值上

最直观的一种方式。

```cpp
#include <iostream>
#include <type_traits>

// 只接受整数类型
template<typename T>
std::enable_if_t<std::is_integral_v<T>, void>
Print(T Value)
{
    std::cout << "整数版本\n";
}

// 只接受浮点类型
template<typename T>
std::enable_if_t<std::is_floating_point_v<T>, void>
Print(T Value)
{
    std::cout << "浮点版本\n";
}
```

调用。

```cpp
Print(100);     // 整数版本
Print(3.14f);   // 浮点版本
Print(3.14);    // 浮点版本
```

### 当调用 `Print(100)` 时

第一个模板。

```cpp
std::enable_if_t<
    std::is_integral_v<int>,
    void
>
```

展开为。

```cpp
std::enable_if_t<true, void>
```

结果为。

```cpp
void
```

形成合法候选。

```cpp
void Print(int Value);
```

第二个模板。

```cpp
std::enable_if_t<
    std::is_floating_point_v<int>,
    void
>
```

展开为。

```cpp
std::enable_if_t<false, void>
```

找不到 `type`，发生替换失败，被淘汰。

最终调用整数版本。

---

## 11.2 写在模板参数上

实际工程中非常常见。

```cpp
template<
    typename T,
    std::enable_if_t<std::is_integral_v<T>, int> = 0
>
void Print(T Value)
{
    // 整数版本
}

template<
    typename T,
    std::enable_if_t<std::is_floating_point_v<T>, int> = 0
>
void Print(T Value)
{
    // 浮点版本
}
```

很多人第一次看到下面的语法会比较困惑。

```cpp
std::enable_if_t<std::is_integral_v<T>, int> = 0
```

当 `T` 为 `int` 时，展开为。

```cpp
int = 0
```

整个模板相当于。

```cpp
template<typename T, int = 0>
void Print(T Value);
```

这里的 `int = 0` 是一个带有默认值的**非类型模板参数（Non-Type Template Parameter）**。

它不需要作为函数参数传入，也不会给函数增加一个运行时参数。

这个参数主要用于触发类型检查。

当条件不满足时，非类型模板参数的类型无法形成，候选被淘汰。

这种写法还可以用于构造函数，因为构造函数没有返回值。

---

## 11.3 写在函数参数上

```cpp
template<typename T>
void Print(
    T Value,
    std::enable_if_t<std::is_integral_v<T>, int> = 0
)
{
    // 整数版本
}
```

调用时可以省略第二个参数。

```cpp
Print(100);
```

这种方法会改变函数参数列表，实际开发中通常优先考虑前两种。

---

## 11.4 三种写法对比

| 写法 | 优点 | 缺点 |
|---|---|---|
| 返回值 | 容易理解 | 不适用于构造函数 |
| 模板参数 | 不改变函数参数列表，适用范围广 | 语法稍复杂 |
| 函数参数 | 写法直观 | 会改变函数签名 |

---

# 十二、enable_if 的经典陷阱

## 12.1 为什么下面的代码会报重定义？

```cpp
template<
    typename T,
    typename = std::enable_if_t<std::is_integral_v<T>>
>
void Print(T Value)
{
}

template<
    typename T,
    typename = std::enable_if_t<std::is_floating_point_v<T>>
>
void Print(T Value)
{
}
```

两个函数的约束条件明明不同，为什么还会报错？

因为默认模板实参不参与函数模板等价性判断。

去掉默认实参之后，两者都是。

```cpp
template<typename T, typename>
void Print(T Value);
```

所以形成了重复定义。

### 正确写法

```cpp
template<
    typename T,
    std::enable_if_t<std::is_integral_v<T>, int> = 0
>
void Print(T Value)
{
}

template<
    typename T,
    std::enable_if_t<std::is_floating_point_v<T>, int> = 0
>
void Print(T Value)
{
}
```

这里将条件放入非类型模板参数的类型中，可以区分两个模板。

---

## 12.2 enable_if 条件同时成立怎么办？

```cpp
template<typename T>
std::enable_if_t<std::is_arithmetic_v<T>, void>
Test(T Value)
{
    // 算术类型
}

template<typename T>
std::enable_if_t<std::is_integral_v<T>, void>
Test(T Value)
{
    // 整数类型
}
```

调用。

```cpp
Test(100);
```

此时。

```cpp
std::is_arithmetic_v<int> == true

std::is_integral_v<int> == true
```

两个模板都能够通过检查。

由于它们的函数参数匹配程度相同，通常会产生二义性错误。

**普通 SFINAE 不会自动推理出整数条件比算术类型条件更加严格。**

解决方式之一是让条件互斥。

```cpp
template<typename T>
std::enable_if_t<
    std::is_arithmetic_v<T> &&
    !std::is_integral_v<T>,
    void
>
Test(T Value)
{
    // 非整数算术类型
}
```

C++20 Concepts 还可以通过合理复用命名概念建立约束之间的包含关系，帮助解决这类重载排序问题。

---

# 十三、`decltype` 与表达式 SFINAE

前面介绍的 SFINAE 主要根据类型成员是否合法进行判断。

实际上，我们还可以判断一个表达式是否合法。

例如以下需求。

> 在战斗系统中，判断一个对象是否支持调用 `GetArmor()` 获取护甲值。

定义两个类型。

```cpp
struct FWarrior
{
    float GetArmor() const
    {
        return 100.0f;
    }
};

struct FWoodenBox
{
    // 没有 GetArmor 方法
};
```

我们希望实现一个通用函数。

- 如果目标支持 `GetArmor()`，返回护甲值。
- 如果目标不支持，返回 `0.0f`。

## 13.1 使用 decltype 检测表达式

```cpp
// 优先版本
template<typename T>
auto GetArmorImpl(const T& Target, int)
    -> decltype(static_cast<float>(Target.GetArmor()))
{
    return static_cast<float>(Target.GetArmor());
}

// 备用版本
template<typename T>
float GetArmorImpl(const T& Target, long)
{
    return 0.0f;
}

// 对外提供统一接口
template<typename T>
float GetArmor(const T& Target)
{
    return GetArmorImpl(Target, 0);
}
```

调用。

```cpp
FWarrior Warrior;
FWoodenBox Box;

float A = GetArmor(Warrior);  // 100

float B = GetArmor(Box);      // 0
```

### 关键代码分析

```cpp
auto GetArmorImpl(const T& Target, int)
    -> decltype(static_cast<float>(Target.GetArmor()))
```

这里使用了尾置返回类型。

`decltype` 会检查表达式对应的类型，在这个位置不会真正执行 `GetArmor()`。

如果 `GetArmor()` 存在，并且其结果可以显式转换为 `float`，那么返回类型合法。

如果无法调用，或者无法转换成 `float`，就会发生替换失败。

### 为什么额外传入 int 和 long？

```cpp
GetArmorImpl(Target, 0);
```

这里的 `0` 是 `int` 类型。

- 第一个重载的第二个参数是 `int`，完全匹配。
- 第二个重载的第二个参数是 `long`，需要整数转换。

因此，只要第一个候选合法，就优先调用第一个。

如果第一个候选被淘汰，就使用第二个。

这种技术利用了重载决议中的匹配优先级。

---

# 十四、`std::declval` 详解

## 14.1 为什么需要 declval？

假设我们想获取一个类的成员函数返回类型。

```cpp
struct FPlayer
{
    float GetHealth() const
    {
        return 100.0f;
    }
};
```

可以这样写。

```cpp
using ReturnType =
    decltype(FPlayer().GetHealth());
```

但是如果这个类没有默认构造函数呢？

```cpp
class FPlayer
{
public:
    explicit FPlayer(int ID)
    {
    }

    float GetHealth() const
    {
        return 100.0f;
    }
};
```

下面的代码就无法通过编译。

```cpp
using ReturnType =
    decltype(FPlayer().GetHealth());
```

虽然 `decltype` 不会实际执行构造，但是表达式本身仍然需要合法。

此时就可以使用 `std::declval`。

---

## 14.2 declval 基本用法

```cpp
#include <utility>

using ReturnType =
    decltype(std::declval<const FPlayer&>().GetHealth());
```

结果为。

```cpp
float
```

`std::declval<T>()` 可以在不求值的上下文中提供一个具有指定类型和值类别的表达式，无须真正构造对象。[eel.is](https://eel.is/c%2B%2Bdraft/declval?utm_source=chatgpt.com)

其声明可以理解为。

```cpp
template<typename T>
std::add_rvalue_reference_t<T> declval() noexcept;
```

对于普通对象类型，有以下对应关系。

| 写法 | 表达式对应的引用形式 | 用途 |
|---|---|---|
| `std::declval<T>()` | `T&&` | 模拟右值 |
| `std::declval<T&>()` | `T&` | 模拟普通左值 |
| `std::declval<const T&>()` | `const T&` | 模拟只读左值 |

注意不能在运行时执行。

```cpp
// 错误用法
auto Object = std::declval<FPlayer>();
```

它主要用于 `decltype`、`noexcept` 等不求值上下文。

---

# 十五、`std::void_t` 详解

这是现代 C++ 中非常经典的类型检测技术，通常称为 **Detection Idiom（检测惯用法）**。

## 15.1 void_t 的底层实现

它的实现简单到只有一行。

```cpp
template<typename... Types>
using MyVoid_t = void;
```

无论传入多少个合法类型，最终都会得到 `void`。

```cpp
MyVoid_t<int>                // void

MyVoid_t<int, float>         // void

MyVoid_t<int*, double, char> // void
```

那么它有什么意义？

关键在于，虽然最终结果始终是 `void`，但是编译器仍然需要检查传入的模板实参是否合法。

我们就可以利用这一点进行检测。[cppreference.com](https://en.cppreference.com/cpp/experimental/void_t?utm_source=chatgpt.com)

---

## 15.2 检测一个类是否具有某个成员类型

```cpp
#include <type_traits>

// 主模板
// 默认不存在 ElementType
template<typename T, typename = void>
struct THasElementType : std::false_type
{
};

// 偏特化
// 如果 T::ElementType 合法，就可以匹配
template<typename T>
struct THasElementType<
    T,
    std::void_t<typename T::ElementType>
> : std::true_type
{
};
```

定义测试类型。

```cpp
struct FContainer
{
    using ElementType = int;
};

struct FPlayer
{
};
```

测试。

```cpp
static_assert(THasElementType<FContainer>::value);

static_assert(!THasElementType<FPlayer>::value);

static_assert(!THasElementType<int>::value);
```

### 当传入 FContainer 时

主模板的默认参数使其成为。

```cpp
THasElementType<FContainer, void>
```

编译器尝试匹配偏特化。

```cpp
std::void_t<typename FContainer::ElementType>
```

展开为。

```cpp
std::void_t<int>
```

得到。

```cpp
void
```

因此偏特化匹配成功，结果为 `true`。

### 当传入 FPlayer 时

编译器尝试形成。

```cpp
typename FPlayer::ElementType
```

由于这个类型不存在，偏特化替换失败。

最终使用主模板，结果为 `false`。

类模板偏特化的匹配规则允许在没有匹配偏特化时使用主模板。[eel.is](https://eel.is/c%2B%2Bdraft/temp.spec.partial.match?utm_source=chatgpt.com)

---

## 15.3 检测一个类是否支持某个成员函数

这是非常具有实际开发价值的一种写法。

```cpp
#include <type_traits>
#include <utility>

// 主模板
// 默认不支持获取护甲值
template<typename T, typename = void>
struct THasGetArmor : std::false_type
{
};

// 偏特化
// 检测能否通过 const T& 调用 GetArmor()
// 并且返回结果能否转换成 float
template<typename T>
struct THasGetArmor<
    T,
    std::void_t<
        decltype(
            static_cast<float>(
                std::declval<const T&>().GetArmor()
            )
        )
    >
> : std::true_type
{
};
```

使用之前的测试类型。

```cpp
static_assert(THasGetArmor<FWarrior>::value);

static_assert(!THasGetArmor<FWoodenBox>::value);

static_assert(!THasGetArmor<int>::value);
```

这段代码可以分成四层理解。

| 代码 | 作用 |
|---|---|
| `std::declval<const T&>()` | 模拟一个只读对象 |
| `.GetArmor()` | 尝试调用成员函数 |
| `decltype(...)` | 获取表达式类型，并检查是否合法 |
| `std::void_t<...>` | 将合法结果统一转换成 void，用于偏特化匹配 |

```mermaid
flowchart TD
    A["传入类型 T"] --> B["declval 模拟 const T&"]
    B --> C["尝试形成 GetArmor 调用表达式"]
    C --> D{"调用及 float 转换是否合法"}

    D -->|"合法"| E["decltype 得到 float"]
    E --> F["void_t 得到 void"]
    F --> G["匹配偏特化"]
    G --> H["value = true"]

    D -->|"不合法"| I["偏特化替换失败"]
    I --> J["匹配主模板"]
    J --> K["value = false"]
```

注意，它检测的是特定调用表达式是否合法。例如一个类只有非 `const` 的 `GetArmor()`，这里也会得到 `false`。

---

# 十六、`if constexpr` 与类型萃取

C++17 引入了 `if constexpr`，极大简化了模板内部的条件处理。

## 16.1 普通 if 存在的问题

```cpp
template<typename T>
float GetArmor(const T& Target)
{
    if (THasGetArmor<T>::value)
    {
        return static_cast<float>(Target.GetArmor());
    }
    else
    {
        return 0.0f;
    }
}
```

调用。

```cpp
FWoodenBox Box;

GetArmor(Box);
```

即使以下条件在编译期间可以确定为 `false`。

```cpp
THasGetArmor<FWoodenBox>::value
```

仍然可能编译失败，这里的 `Target.GetArmor()` 在实例化时必须合法，而 `FWoodenBox` 并没有该方法。

普通 `if` 的两个分支都需要满足相应的编译要求。

---

## 16.2 使用 if constexpr

```cpp
template<typename T>
float GetArmor(const T& Target)
{
    if constexpr (THasGetArmor<T>::value)
    {
        // 支持 GetArmor 的类型
        return static_cast<float>(Target.GetArmor());
    }
    else
    {
        // 不支持 GetArmor 的类型
        return 0.0f;
    }
}
```

现在就可以正常使用。

```cpp
FWarrior Warrior;
FWoodenBox Box;

GetArmor(Warrior); // 100

GetArmor(Box);     // 0
```

对于 `FWoodenBox`，编译器实例化时会丢弃不满足条件的分支，效果近似于。

```cpp
float GetArmor(const FWoodenBox& Target)
{
    return 0.0f;
}
```

对于 `FWarrior`，效果近似于。

```cpp
float GetArmor(const FWarrior& Target)
{
    return Target.GetArmor();
}
```

标准规定，在模板实例化过程中，当条件已经确定时，被丢弃的分支不会被实例化。这里仍然要求代码可以被正确解析，非依赖语义错误也不能随意忽略。[eel.is](https://eel.is/c%2B%2Bdraft/stmt.if?utm_source=chatgpt.com)

---

## 16.3 if 与 if constexpr 对比

| 对比项 | 普通 if | if constexpr |
|---|---|---|
| 引入时间 | C++ 基础语法 | C++17 |
| 条件 | 可以是运行时变量 | 必须满足编译期常量表达式要求 |
| 模板中未选中的依赖分支 | 通常仍需实例化 | 可以不实例化 |
| 能否根据类型选择实现 | 有限制 | 可以 |
| 能否直接控制模板是否参与重载 | 不能 | 不能 |
| 是否需要运行时条件判断 | 视条件和优化而定 | 该条件不需要运行时判断 |

---

# 十七、SFINAE、if constexpr、static_assert 的区别

这是一道非常重要的 C++ 面试题。

## 17.1 SFINAE

```cpp
template<typename T>
std::enable_if_t<std::is_integral_v<T>, void>
Process(T Value)
{
    // 处理整数
}
```

作用是限制哪些类型能够使用这个候选函数。

```cpp
Process(100);   // 可以

Process(3.14f); // 候选被淘汰
```

---

## 17.2 if constexpr

```cpp
template<typename T>
void Process(T Value)
{
    if constexpr (std::is_integral_v<T>)
    {
        // 整数处理逻辑
    }
    else
    {
        // 其他处理逻辑
    }
}
```

所有能够正常实例化该函数的类型都可以使用这个接口，只是内部执行不同的实现。

---

## 17.3 static_assert

```cpp
template<typename T>
void Process(T Value)
{
    static_assert(
        std::is_integral_v<T>,
        "Process requires an integral type"
    );

    // 处理整数
}
```

如果传入 `float`，在实例化函数体时会产生明确的编译错误。

---

## 17.4 核心区别

| 对比项 | SFINAE | if constexpr | static_assert |
|---|---|---|---|
| 核心作用 | 筛选候选 | 选择实现 | 强制检查 |
| 主要发生阶段 | 模板替换、候选形成 | 模板实例化 | 编译期断言检查 |
| 是否影响重载决议 | 是 | 否 | 函数体断言不影响 |
| 条件失败时 | 淘汰候选 | 使用其他分支 | 编译失败 |
| 能否选择其他重载 | 可以 | 不负责 | 函数体断言失败后不能 |
| 代码可读性 | 一般 | 较好 | 较好 |
| 适用场景 | 限制接口 | 实现不同逻辑 | 明确禁止错误用法 |

### 实际开发如何选择？

假设你正在设计 UE5 技能系统。

- 只允许继承 `UGameplayAbility` 的类注册技能，使用模板约束或 `static_assert`。
- 不同类型的技能参数使用不同处理方式，使用 `if constexpr`。
- 根据不同类型提供多套同名重载，使用 SFINAE 或 Concepts。
- 类型使用错误时，希望开发人员立即收到明确提示，使用 `static_assert`。

---

# 十八、UE5 中的类型萃取与 SFINAE

UE5 有自己的一套模板工具，同时也在广泛使用标准 C++ 类型萃取。

## 18.1 UE 与标准 C++ 对照

| UE 常见写法 | 标准 C++ 写法 | 作用 |
|---|---|---|
| `TIsSame<A,B>::Value` | `std::is_same_v<A,B>` | 判断类型是否相同 |
| `TIsPointer<T>::Value` | `std::is_pointer_v<T>` | 判断指针 |
| `TIsIntegral<T>::Value` | `std::is_integral_v<T>` | 判断整数类型 |
| `TIsFloatingPoint<T>::Value` | `std::is_floating_point_v<T>` | 判断浮点类型 |
| `TIsDerivedFrom<T,Base>::Value` | `std::is_base_of_v<Base,T>` | 判断继承关系 |
| `TRemoveReference<T>::Type` | `std::remove_reference_t<T>` | 移除引用 |
| `TRemovePointer<T>::Type` | `std::remove_pointer_t<T>` | 移除指针 |
| `TEnableIf<B,T>::Type` | `std::enable_if_t<B,T>` | 条件启用 |
| `TDecay<T>::Type` | `std::decay_t<T>` | 类型退化 |

不同 UE5 小版本中，部分传统类型工具可能逐步弃用或调整。表格表示常见用途对应关系，不保证全部边界语义完全一致。

尤其要注意继承判断的参数顺序。

```cpp
// UE
TIsDerivedFrom<ACharacter, UObject>::Value

// 标准 C++
std::is_base_of_v<UObject, ACharacter>
```

UE 的 `TIsDerivedFrom` 和 `TEnableIf` 分别可以在 `Templates/UnrealTypeTraits.h` 和 `Templates/EnableIf.h` 中找到。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/TIsDerivedFrom?utm_source=chatgpt.com)

---

## 18.2 UE5 实际引擎源码中的应用

以 UE5 的 `UE::StructUtils::GetAsUStruct` 某个重载为例，其官方 API 中可以看到以下声明形式。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/UE__StructUtils__GetAsUStruct?application_version=5.6\&utm_source=chatgpt.com)

```cpp
template<typename T>
TEnableIf<
    TIsDerivedFrom<T, UObject>::IsDerived,
    UClass*
>::Type
GetAsUStruct();
```

拆开理解。

第一步，判断当前类型是否满足 UObject 继承关系。

```cpp
TIsDerivedFrom<T, UObject>::IsDerived
```

第二步，根据结果确定是否提供返回类型。

```cpp
TEnableIf<true, UClass*>::Type
```

第三步，如果成立，形成对应的合法候选。

```cpp
UClass* GetAsUStruct();
```

如果条件不成立，该重载就会被淘汰。

这就是 SFINAE 在 UE 引擎接口中的典型应用。

---

# 十九、UE5 实战一：限制模板只能传入 UObject 类型

假设我们希望实现一个通用的对象名称打印工具。

## 19.1 未添加类型约束

```cpp
template<typename T>
void PrintObjectName(T* Object)
{
    if (Object)
    {
        UE_LOG(
            LogTemp,
            Log,
            TEXT("%s"),
            *Object->GetName()
        );
    }
}
```

如果调用。

```cpp
int32 Value = 100;

PrintObjectName(&Value);
```

问题会在函数体实例化时暴露。

因为 `int32` 没有 `GetName()` 方法。

---

## 19.2 使用 UE 的 TEnableIf

```cpp
template<typename T>
typename TEnableIf<
    TIsDerivedFrom<T, UObject>::Value,
    void
>::Type
PrintObjectName(T* Object)
{
    if (IsValid(Object))
    {
        UE_LOG(
            LogTemp,
            Log,
            TEXT("ObjectName = %s"),
            *Object->GetName()
        );
    }
}
```

使用方式。

```cpp
AActor* Actor = nullptr;

UObject* Object = nullptr;

int32 Value = 100;

PrintObjectName(Actor);    // 合法

PrintObjectName(Object);   // 合法

// PrintObjectName(&Value);
// 不符合模板约束
```

## 19.3 使用标准 C++ 写法

```cpp
template<
    typename T,
    std::enable_if_t<
        std::is_base_of_v<UObject, T>,
        int
    > = 0
>
void PrintObjectName(T* Object)
{
    if (IsValid(Object))
    {
        UE_LOG(
            LogTemp,
            Log,
            TEXT("%s"),
            *Object->GetName()
        );
    }
}
```

如果函数只需要调用 `UObject` 已经提供的方法，也可以直接使用 `UObject*` 形参。这里使用模板是为了演示类型约束机制。

---

# 二十、UE5 实战二：技能系统限制技能类型

假设正在开发一套基于 GAS 的技能系统。

希望注册技能时只能传入 `UGameplayAbility` 或它的派生类。

```cpp
template<typename TAbility>
void RegisterAbility(
    UAbilitySystemComponent* ASC,
    int32 Level
)
{
    static_assert(
        std::is_base_of_v<UGameplayAbility, TAbility>,
        "TAbility must derive from UGameplayAbility"
    );

    // GAS 授予技能通常由服务器执行
    if (!IsValid(ASC) || !ASC->IsOwnerActorAuthoritative())
    {
        return;
    }

    // 创建技能规格
    FGameplayAbilitySpec Spec(
        TAbility::StaticClass(),
        Level
    );

    // 将技能授予 ASC
    ASC->GiveAbility(Spec);
}
```

使用。

```cpp
RegisterAbility<UGA_NormalAttack>(ASC, 1);

RegisterAbility<UGA_Dodge>(ASC, 1);

RegisterAbility<UGA_Ultimate>(ASC, 3);
```

如果错误传入。

```cpp
RegisterAbility<ACharacter>(ASC, 1);
```

编译器会触发静态断言。

```text
TAbility must derive from UGameplayAbility
```

这里选择 `static_assert` 的原因是，我们希望开发人员传错技能类型时，能够立即看到明确的错误信息。

如果还需要限制抽象技能类、检查技能是否已授予，则需要进一步加入相应的工程逻辑。

---

# 二十一、UE5 实战三：万能引用与完美转发

结合之前讲过的万能引用知识。

假设我们要实现一个战斗事件队列，允许传入左值和右值。

```cpp
struct FDamageEventData
{
    FString SourceName;

    float Damage = 0.0f;
};
```

实现一个事件队列。

```cpp
class FCombatEventQueue
{
public:

    template<typename T>
    void Push(T&& Event)
    {
        // 移除引用和顶层 const
        using RawType = std::remove_cvref_t<T>;

        // 限定事件类型
        static_assert(
            std::is_same_v<RawType, FDamageEventData>,
            "Invalid combat event type"
        );

        // 保留调用者传入的值类别
        Events.Emplace(Forward<T>(Event));
    }

private:

    TArray<FDamageEventData> Events;
};
```

使用代码。

```cpp
FCombatEventQueue Queue;

FDamageEventData Event;

Event.SourceName = TEXT("Boss");
Event.Damage = 100.0f;

// 左值，通常复制构造
Queue.Push(Event);

// 右值，允许移动构造
Queue.Push(MoveTemp(Event));

// 临时对象
Queue.Push(FDamageEventData{});
```

整个过程如下。

```mermaid
flowchart TD
    A["Push T&&"] --> B["模板参数推导"]

    B --> C["左值 T = EventType&"]
    B --> D["右值 T = EventType"]

    C --> E["remove_cvref 获取原始类型"]
    D --> E

    E --> F["static_assert 检查类型"]
    F --> G["Forward 保留原始值类别"]

    G --> H["左值进入复制路径"]
    G --> I["右值允许移动路径"]
```

这里实际上结合了五个知识点。

- 万能引用。
- 引用折叠。
- 类型萃取。
- 编译期断言。
- 完美转发。

这是 UE 泛型容器和事件系统中很典型的一组技术组合。

---

# 二十二、UE5 实战四：TArray 为什么能够针对不同类型进行优化？

假设我们自己实现一个动态数组。

在清空数组时，需要析构里面的所有元素。

普通实现如下。

```cpp
template<typename T>
void DestroyItems(T* Data, int32 Count)
{
    for (int32 i = 0; i < Count; ++i)
    {
        Data[i].~T();
    }
}
```

如果数组中存储的是以下类型。

```cpp
int32
float
double
```

就没有必要逐个执行非平凡的析构逻辑。

于是可以通过类型萃取选择实现。

```cpp
template<typename T>
void DestroyItems(T* Data, int32 Count)
{
    // 只有非平凡析构类型才需要逐个调用析构
    if constexpr (!std::is_trivially_destructible_v<T>)
    {
        for (int32 i = 0; i < Count; ++i)
        {
            Data[i].~T();
        }
    }
}
```

当传入 `int32` 时，整个循环可以被编译期丢弃。

当传入 `FString` 时，需要调用对应的析构函数释放资源。

类似的思想也可以应用于容器的其他操作。

| 容器操作 | 需要判断的类型特征 | 优化目标 |
|---|---|---|
| 初始化 | 是否支持安全的零初始化 | 减少逐个构造 |
| 复制 | 是否满足按字节复制条件 | 批量复制 |
| 扩容迁移 | 是否满足按字节重定位条件 | 减少逐个移动构造 |
| 析构 | 是否平凡析构 | 跳过无意义的析构循环 |
| 插入 | 是否能够使用右值构造 | 减少深拷贝 |

注意这是容器优化原理示例，并非某个版本 `TArray` 的逐行源码。

UE 自身还有面向特定内存操作的类型约定。**平凡可复制、可按字节重定位、可零初始化是三个不同的性质，不能直接混用。**

---

# 二十三、编译期类型判断与 UE 运行时类型判断的区别

这是 UE5 面试中非常值得掌握的知识点。

## 23.1 编译期类型萃取

```cpp
std::is_base_of_v<UObject, AActor>
```

编译时已经知道具体类型。

因此可以直接得到。

```cpp
true
```

---

## 23.2 UE 运行时类型判断

```cpp
AActor* Actor = GetSomeActor();
```

此时它实际指向的对象可能是。

```cpp
ACharacter
APlayerController
AStaticMeshActor
ABossCharacter
```

需要在运行时判断。

```cpp
if (IsValid(Actor) && Actor->IsA<ACharacter>())
{
    // 当前对象实际是 ACharacter 或其派生类
}
```

或者使用 UE 的 `Cast`。

```cpp
ACharacter* Character = Cast<ACharacter>(Actor);

if (Character)
{
    // 转换成功
}
```

### 一个易错示例

```cpp
AActor* Actor = GetSomeCharacter();
```

即使 `Actor` 实际指向的是 `ACharacter`，下面的结果仍然是 `false`。

```cpp
std::is_same_v<
    decltype(Actor),
    ACharacter*
>
```

因为 `Actor` 的声明类型为 `AActor*`。

### 对比总结

| 对比项 | Type Traits | UE `IsA` / `Cast` |
|---|---|---|
| 判断时机 | 编译期 | 通常为运行时 |
| 判断依据 | 静态类型 | 对象实际类型信息 |
| 是否需要对象实例 | 不需要 | 通常需要 |
| 是否依赖 UE 反射系统 | 不需要 | UObject 类型检查会使用 |
| 能否用于模板约束 | 可以 | 不能直接用于编译期约束 |
| 主要用途 | 泛型程序设计 | 游戏运行时对象识别 |

---

# 二十四、C++20 Concepts 与 requires

SFINAE 的能力非常强大，但是传统写法比较复杂。

例如下面的代码。

```cpp
template<
    typename T,
    std::enable_if_t<
        std::is_base_of_v<UObject, T>,
        int
    > = 0
>
void Process(T* Object)
{
}
```

C++20 提供了更加清晰的模板约束方式。

---

## 24.1 requires 子句

```cpp
template<typename T>
requires std::is_base_of_v<UObject, T>
void Process(T* Object)
{
}
```

直接表达要求 `T` 满足指定继承关系。

还可以使用标准库的 Concept。

```cpp
#include <concepts>

template<typename T>
requires std::derived_from<T, UObject>
void Process(T* Object)
{
}
```

`std::derived_from` 要求相同类类型或者公开且无歧义的派生关系，比 `std::is_base_of` 更适合许多需要基类指针转换的接口。

---

## 24.2 自定义 Concept

```cpp
template<typename T>
concept CGameplayAbility =
    std::derived_from<T, UGameplayAbility>;
```

使用。

```cpp
template<CGameplayAbility T>
void RegisterAbility()
{
    // 只能传入满足约束的技能类型
}
```

调用。

```cpp
RegisterAbility<UGA_NormalAttack>();

// 无法满足约束
// RegisterAbility<AActor>();
```

---

## 24.3 使用 requires 检测成员函数

之前我们为了判断是否存在 `GetArmor()`，需要编写。

```cpp
template<typename T, typename = void>
struct THasGetArmor : std::false_type
{
};

template<typename T>
struct THasGetArmor<
    T,
    std::void_t<
        decltype(
            static_cast<float>(
                std::declval<const T&>().GetArmor()
            )
        )
    >
> : std::true_type
{
};
```

在 C++20 中可以写成。

```cpp
template<typename T>
concept CHasGetArmor = requires(const T& Target)
{
    static_cast<float>(Target.GetArmor());
};
```

如果希望明确要求返回值可以隐式转换为 `float`，可以使用复合要求。

```cpp
template<typename T>
concept CHasGetArmor = requires(const T& Target)
{
    { Target.GetArmor() } -> std::convertible_to<float>;
};
```

如果必须严格返回 `float`。

```cpp
template<typename T>
concept CHasGetArmor = requires(const T& Target)
{
    { Target.GetArmor() } -> std::same_as<float>;
};
```

这三种约束的严格程度有所区别。

`requires` 表达式允许直接描述需要满足的类型和表达式要求，并产生编译期布尔结果。[eel.is](https://eel.is/c%2B%2Bdraft/expr.prim.req?utm_source=chatgpt.com)

---

## 24.4 Concepts 结合 if constexpr

现代 C++ 可以将之前的护甲检测进一步简化。

```cpp
template<typename T>
float GetArmor(const T& Target)
{
    if constexpr (requires
    {
        static_cast<float>(Target.GetArmor());
    })
    {
        // 当前类型支持获取护甲
        return static_cast<float>(Target.GetArmor());
    }
    else
    {
        // 不支持获取护甲
        return 0.0f;
    }
}
```

整个过程不再需要自己定义 `void_t` 检测模板。

---

## 24.5 SFINAE 与 Concepts 的对比

| 对比项 | SFINAE | Concepts |
|---|---|---|
| 常见写法 | `enable_if`、`void_t` | `concept`、`requires` |
| 可读性 | 较低 | 较高 |
| 错误信息 | 通常比较复杂 | 通常更加清晰 |
| 条件复用 | 类型萃取、变量模板 | 命名概念 |
| 约束优先级 | 通常需要手动处理 | 支持约束包含关系 |
| 运行时判断开销 | 无须运行时判断 | 无须运行时判断 |
| 主要使用场景 | 旧项目、引擎源码、兼容代码 | 支持 C++20 的现代项目 |

对于 UE5 开发，如果项目和目标平台已经支持相应的 C++20 特性，新代码可以优先考虑 Concepts。

但阅读现有引擎源码时，仍然需要熟练掌握 SFINAE。

---

# 二十五、高频面试题与详细答案

## 面试题 1：什么是类型萃取？★★★★★

**参考答案**

类型萃取是 C++ 在编译期获取和转换类型信息的一种技术。

它通常通过模板特化、模板偏特化、编译期常量以及编译器内建能力实现。

例如。

```cpp
std::is_pointer_v<T>

std::is_base_of_v<Base, T>

std::remove_reference_t<T>
```

在游戏引擎中，可以用于容器内存优化、模板参数检查、智能指针转换、完美转发和泛型算法选择。

类型萃取能够将很多类型相关的判断提前到编译期间完成。

---

## 面试题 2：什么是 SFINAE？★★★★★

**参考答案**

SFINAE 的全称为 Substitution Failure Is Not An Error，意思是替换失败并非错误。

在函数模板参数替换过程中，如果直接上下文中产生了不合法的类型或者表达式，编译器可以淘汰当前候选，继续寻找其他合法重载。

常见实现方式包括。

```cpp
std::enable_if
std::void_t
decltype
```

如果错误发生在函数体内部，则通常不会触发 SFINAE，而会直接产生编译错误。

---

## 面试题 3：手写一个 enable_if。★★★★★

```cpp
template<bool B, typename T = void>
struct MyEnableIf
{
};

template<typename T>
struct MyEnableIf<true, T>
{
    using type = T;
};
```

当条件为 `true` 时，通过偏特化提供 `type` 成员。

当条件为 `false` 时，主模板没有 `type` 成员。

在模板替换的直接上下文中访问不存在的 `type`，就可以触发 SFINAE。

---

## 面试题 4：手写一个 is_same。★★★★★

```cpp
template<typename T, typename U>
struct MyIsSame : std::false_type
{
};

template<typename T>
struct MyIsSame<T, T> : std::true_type
{
};
```

利用模板偏特化，当两个参数可以匹配同一个类型时返回 `true`。

---

## 面试题 5：为什么 SFINAE 无法处理函数体内部的错误？★★★★★

因为 SFINAE 主要作用于模板参数替换过程中规定的直接上下文。

函数体通常是在重载决议完成、函数被选中后才进行实例化。

此时发生错误，编译器不会重新执行一次重载决议。

例如。

```cpp
template<typename T>
void Foo(T Value)
{
    Value.Test();
}
```

调用。

```cpp
Foo(100);
```

模板声明合法，但实例化函数体时 `int` 没有 `Test()` 方法，因此产生编译错误。

---

## 面试题 6：如何在编译期判断一个类是否具有某个成员函数？★★★★★

C++17 可以使用检测惯用法。

```cpp
template<typename T, typename = void>
struct HasUpdate : std::false_type
{
};

template<typename T>
struct HasUpdate<
    T,
    std::void_t<
        decltype(
            std::declval<T&>().Update(0.0f)
        )
    >
> : std::true_type
{
};
```

C++20 可以使用。

```cpp
template<typename T>
concept HasUpdate = requires(T& Obj)
{
    Obj.Update(0.0f);
};
```

这检测的是 `Update(0.0f)` 这个调用是否合法，允许重载决议和合法参数转换。

---

## 面试题 7：SFINAE 与 if constexpr 的区别？★★★★★

SFINAE 用于控制候选模板能否参与后续重载决议。

`if constexpr` 用于控制已经进入的模板内部，哪些分支需要被实例化。

例如。

```cpp
// 接口层面的约束
template<typename T>
std::enable_if_t<std::is_integral_v<T>, void>
Foo(T Value);
```

```cpp
// 实现层面的分支
template<typename T>
void Foo(T Value)
{
    if constexpr (std::is_integral_v<T>)
    {
    }
}
```

前者可以让某些类型无法调用这个重载，后者通常保留这个函数接口。

---

## 面试题 8：类型萃取是否有性能开销？★★★★

类型萃取的计算通常在编译期间完成，无须运行时查询类型信息。

不过，大量使用模板元编程可能增加以下成本。

- 编译时间。
- 编译器内存占用。
- 模板实例化数量。
- 最终可执行文件体积。
- 编译错误定位难度。

因此大型 UE 项目中也需要考虑模板泛滥造成的编译和维护成本。

---

## 面试题 9：如何判断一个类型是否可以使用 memcpy 复制？★★★★★

标准 C++ 中可以优先考虑。

```cpp
std::is_trivially_copyable_v<T>
```

但还需要保证源和目标内存合法，满足对象生命周期、内存范围以及不重叠等要求。

不能只看这个类是否定义了构造函数，也不能只判断它是否有虚函数。

对于 UE 容器扩容，还需要区分复制与重定位的语义。

---

## 面试题 10：为什么 `std::move` 需要 remove_reference？★★★★★

`std::move` 的简化实现如下。

```cpp
template<typename T>
constexpr std::remove_reference_t<T>&&
MyMove(T&& Value) noexcept
{
    using RawType =
        std::remove_reference_t<T>;

    return static_cast<RawType&&>(Value);
}
```

假设传入左值。

```cpp
int A = 100;

MyMove(A);
```

由于万能引用推导。

```cpp
T = int&
```

如果直接返回。

```cpp
T&&
```

根据引用折叠规则，最终仍然是。

```cpp
int& &&  -> int&
```

不能得到期望的右值引用。

所以需要先移除引用。

```cpp
std::remove_reference_t<int&>
```

得到 `int`，再添加 `&&`。

最终得到。

```cpp
int&&
```

这就是类型萃取在移动语义底层实现中的经典应用。

---

## 面试题 11：`is_base_of` 与 UE 的 Cast 有什么区别？★★★★★

`std::is_base_of` 判断编译期两个类型之间的继承关系。

```cpp
std::is_base_of_v<AActor, ACharacter>
```

UE 的 `Cast` 可以根据运行时对象类型判断能否进行相应转换。

```cpp
ACharacter* Character =
    Cast<ACharacter>(Actor);
```

前者适合模板约束，后者适合游戏运行时对象操作。

---

## 面试题 12：类型萃取都是通过模板偏特化实现的吗？★★★★

并非全部如此。

一些简单特征可以直接通过模板偏特化实现。

```cpp
is_same
is_pointer
remove_reference
remove_pointer
```

一些更加复杂的特征，标准库实现通常还会使用编译器提供的内建能力。

```cpp
is_base_of
is_trivially_copyable
is_trivially_constructible
```

例如某些编译器支持类似下面的内建表达式。

```cpp
__is_base_of(Base, Derived)

__is_trivially_copyable(T)
```

这些是编译器扩展，实现细节因平台而异。日常开发优先使用标准库提供的接口。

---

# 二十六、最终知识体系总结

```mermaid
flowchart TD
    A["模板基础"] --> B["模板全特化与偏特化"]

    B --> C["类型萃取 Type Traits"]

    C --> D["获取类型特征<br/>is_pointer / is_same"]
    C --> E["转换类型<br/>remove_reference / decay"]
    C --> F["判断类型能力<br/>is_constructible"]

    D --> G["SFINAE"]
    F --> G

    G --> H["enable_if<br/>控制候选资格"]
    G --> I["void_t 与 decltype<br/>检测表达式"]

    D --> J["if constexpr<br/>编译期选择实现"]
    E --> K["移动语义与完美转发"]

    H --> L["UE5 泛型接口"]
    I --> L
    J --> M["容器与内存优化"]
    K --> M

    L --> N["C++20 Concepts 与 requires"]
```

对于 **UE5 中高级游戏客户端开发岗位**，建议优先掌握以下内容。

| 优先级 | 知识点 | 掌握要求 |
|---|---|---|
| S | 模板偏特化 | 能手写 `is_same`、`remove_reference` |
| S | 类型萃取 | 熟悉常见判断与类型转换 |
| S | SFINAE | 理解替换过程和直接上下文 |
| S | enable_if | 能手写底层实现，理解重载筛选 |
| S | if constexpr | 能解释与普通 if、SFINAE 的区别 |
| S | 万能引用与类型萃取 | 能解释 `move`、`forward` 的实现 |
| A | void_t | 能检测成员函数和成员类型 |
| A | declval | 理解不求值上下文和值类别 |
| A | UE 类型萃取 | 能阅读 `TEnableIf`、`TIsDerivedFrom` |
| A | 容器内存优化 | 理解复制、重定位与析构的区别 |
| A | Concepts | 能将传统 SFINAE 重构为现代约束 |

**最后，用一句话记住它们的分工。**

> Type Traits 获取类型信息，SFINAE 筛选模板候选，enable_if 将布尔条件转化为候选资格，void_t 检测类型与表达式，if constexpr 选择具体实现，static_assert 检查强制要求，Concepts 则提供现代 C++ 的声明式模板约束机制。
