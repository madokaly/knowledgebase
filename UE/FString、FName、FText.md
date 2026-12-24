# UE5 详解 FString、FName、FText

`FString`、`FName`、`FText` 是 UE5 游戏客户端开发中最常用的三种字符串相关类型，也是 UE C++ 面试中的高频考点。

它们涉及多个底层知识点，包括动态数组、内存分配、字符串池、哈希查找、引用计数以及游戏本地化。

以《鸣潮》这类大型动作游戏为例，一个技能系统中可能同时使用这三种类型。

```cpp
// 技能唯一标识，用于程序逻辑判断
FName SkillID = TEXT("Skill_FireBall");

// 技能显示名称，支持多语言
FText SkillName = NSLOCTEXT("Skill", "FireBall", "火球术");

// 技能调试日志，支持动态拼接
FString DebugInfo = FString::Printf(
    TEXT("SkillID = %s, Damage = %d"),
    *SkillID.ToString(),
    1000
);
```

最简单的记忆方式：

> **FString 用于字符串处理，FName 用于逻辑标识，FText 用于用户显示。**

---

# 一、三者核心区别 ★★★★★

| 对比项 | FString | FName | FText |
|---|---|---|---|
| 中文名称 | 动态字符串 | 名称标识符 | 本地化文本 |
| 核心用途 | 字符串操作 | 标识、查找、比较 | UI、国际化 |
| 底层实现 | TArray\<TCHAR\> | 全局名称池、索引、编号 | 共享文本数据、文本历史 |
| 是否独立持有字符数组 | 是 | 否 | 通常共享内部数据 |
| 是否支持直接修改字符内容 | 支持 | 不支持 | 不支持 |
| 是否支持字符串拼接 | 支持 | 不直接支持 | 使用 Format |
| 是否支持本地化 | 否 | 否 | 支持 |
| 拷贝开销 | 与字符串长度有关 | 很低 | 较低，共享数据 |
| 相等比较 | 字符内容比较 | 标识和编号比较 | 文本比较规则 |
| 默认大小写行为 | `==` 忽略大小写 | 忽略大小写 | 取决于比较规则 |
| 相等比较复杂度 | 最坏 O(n) | 通常 O(1) | 与文本及比较规则有关 |
| 是否适合作为 TMap 的 Key | 可以 | 非常适合 | 通常不推荐 |
| 蓝图类型 | String | Name | Text |
| 常见应用 | 日志、路径、解析 | 技能ID、骨骼名 | 技能名称、剧情 |

Epic 官方将三者分别用于可操作字符串、共享名称标识以及支持本地化的文本。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/string-handling-in-unreal-engine?utm_source=chatgpt.com)

## 实际项目中的选择

| 业务需求 | 推荐类型 |
|---|---|
| 技能 ID | FName |
| 技能显示名称 | FText |
| 技能描述 | FText |
| 骨骼名称 | FName |
| Socket 插槽名称 | FName |
| Montage 的 Section 名称 | FName |
| DataTable 行名称 | FName |
| 材质参数名称 | FName |
| 玩家输入的昵称 | FString |
| UI 上显示的玩家昵称 | FText |
| 聊天消息原始内容 | FString |
| NPC 对话 | FText |
| 文件路径字符串 | FString |
| JSON 数据解析 | FString |
| 调试日志 | FString |
| 伤害飘字 | FText |
| 技能状态标签 | FGameplayTag |
| UE 资产软引用路径 | FSoftObjectPath 等专用类型 |

---

# 二、FString 详解 ★★★★★

## 2.1 什么是 FString

`FString` 是 UE 提供的动态字符串类型，功能类似于 C++ 中的 `std::string`、`std::wstring`。

主要支持：

- 字符串拼接
- 字符串查找
- 字符串截取
- 字符串替换
- 字符串分割
- 数值转换
- 格式化输出
- 大小写转换

```cpp
FString PlayerName = TEXT("Player");

PlayerName += TEXT("_001");

// 最终结果为 Player_001
```

它最大的特点是**字符串内容可以直接修改，并且拥有自己的字符存储空间**。

---

## 2.2 FString 底层实现原理

### 相关引擎源码

```cpp
Engine/Source/Runtime/Core/Public/Containers/UnrealString.h

Engine/Source/Runtime/Core/Public/Containers/Array.h
```

不同 UE5 版本可能将部分实现拆分到其他头文件中。

FString 底层建立在 `TArray<TCHAR>` 之上。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/fstring-in-unreal-engine?utm_source=chatgpt.com)

简化源码如下，主要用于理解内存结构。

```cpp
class FString
{
private:

    // 动态字符数组
    TArray<TCHAR> Data;

public:

    // 获取字符串长度
    int32 Len() const
    {
        // 排除字符串末尾的 '\0'
        return Data.Num() > 0 ? Data.Num() - 1 : 0;
    }

    // 获取底层字符指针
    const TCHAR* operator*() const
    {
        return Data.Num() > 0
            ? Data.GetData()
            : TEXT("");
    }
};
```

而 TArray 的典型内存结构又可以简化为：

```cpp
template<typename T>
class TArray
{
private:

    // 指向动态分配的内存
    T* Data;

    // 实际存储的元素数量
    int32 ArrayNum;

    // 当前最大容量
    int32 ArrayMax;
};
```

实际 TArray 通过分配器管理内存，上述代码只展示核心概念。

### 内存结构示意图

```mermaid
flowchart TD
    A["FString 对象"] --> B["TArray&lt;TCHAR&gt;"]
    B --> C["Data 内存指针"]
    B --> D["ArrayNum = 6"]
    B --> E["ArrayMax ≥ 6"]
    C --> F["动态分配的字符数组"]
    F --> G["H　e　l　l　o　\\0"]
```

例如：

```cpp
FString Str = TEXT("Hello");
```

底层字符数组如下。

| 数组下标 | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 字符 | H | e | l | l | o | \0 |

```cpp
Str.Len();                 // 5
Str.GetCharArray().Num();  // 6
```

最后一个 `\0` 是字符串结束符。

注意，`Len()` 统计的是 TCHAR 代码单元数量，遇到 Emoji 等复杂 Unicode 字符时，可能与玩家看到的字符数量不同。

---

## 2.3 FString 内存占用

在常见的 64 位 UE5 默认配置下，FString 对象本身通常为 16 字节。

| 成员 | 常见大小 |
|---|---:|
| 内存指针 | 8 字节 |
| ArrayNum | 4 字节 |
| ArrayMax | 4 字节 |
| 合计 | 16 字节 |

但是，这 16 字节只表示 FString 对象本身，字符数组还需要另外占用内存。

以 `TCHAR` 为 2 字节的平台为例：

```cpp
FString Str = TEXT("Hello");
```

理论上的基本存储需求：

```cpp
FString 对象 = 16 字节

字符内容 = 5 × 2 = 10 字节

结束符 = 2 字节

总计 = 28 字节
```

实际内存占用还会受到数组预留容量、内存对齐和分配器的影响。

可以在自己的 UE 项目中验证。

```cpp
FString Str = TEXT("Hello");

UE_LOG(LogTemp, Log,
    TEXT("FString对象大小 = %d"),
    static_cast<int32>(sizeof(FString)));

UE_LOG(LogTemp, Log,
    TEXT("TCHAR大小 = %d"),
    static_cast<int32>(sizeof(TCHAR)));

UE_LOG(LogTemp, Log,
    TEXT("动态分配内存 = %llu"),
    static_cast<uint64>(Str.GetAllocatedSize()));
```

### 面试常问

**为什么 sizeof(FString) 不随字符串长度变化？**

因为 `sizeof` 统计的是对象自身的内存大小。

字符串内容存储在动态分配的内存中，字符串长度变化通常影响的是底层字符数组的容量。

---

## 2.4 FString 的拷贝原理

FString 普通拷贝采用深拷贝语义。

```cpp
FString A = TEXT("Attack");

FString B = A;

B[0] = TEXT('C');
```

最终结果：

```cpp
A = "Attack"

B = "Cttack"
```

### 内存示意图

```mermaid
flowchart LR
    A["FString A"] --> C["字符数组 Attack"]
    B["FString B"] --> D["字符数组 Cttack"]
```

两个 FString 拥有独立的字符内容。

因此，拷贝较长的 FString 时，通常涉及：

1. 分配新的内存空间。
2. 复制字符数据。
3. 更新数组长度以及容量。
4. 在对象销毁时释放对应内存。

字符串越长，普通拷贝的成本通常越高。

### 函数传参优化

不推荐在只读场景中频繁按值传递：

```cpp
// 会产生一次潜在的字符串拷贝
void SetPlayerInfo(FString PlayerName)
{
}
```

推荐：

```cpp
// 常量引用，避免不必要的深拷贝
void SetPlayerInfo(const FString& PlayerName)
{
}
```

如果函数需要取得字符串的所有权，可以考虑移动语义。

```cpp
void SetPlayerName(FString InName)
{
    // 转移底层资源所有权
    PlayerName = MoveTemp(InName);
}
```

---

## 2.5 为什么 UE_LOG 打印 FString 需要加 `*`？

这是非常高频的 UE C++ 面试题。

```cpp
FString PlayerName = TEXT("Player_001");

UE_LOG(LogTemp, Log, TEXT("Name = %s"), *PlayerName);
```

这里的 `*PlayerName` 调用了 FString 重载的 `operator*()`。

简化实现如下：

```cpp
const TCHAR* operator*() const
{
    return Data.Num() > 0
        ? Data.GetData()
        : TEXT("");
}
```

由于 `%s` 需要字符指针，因此需要将 FString 转换为 `const TCHAR*`。

```cpp
const TCHAR* Ptr = *PlayerName;
```

相当于获取 FString 内部字符数组的地址。

### 注意指针生命周期

```cpp
FString Str = TEXT("Hello");

const TCHAR* Ptr = *Str;

// 可能触发扩容和内存重新分配
Str += TEXT(" Unreal Engine 5");

// Ptr 此时可能已经失效
```

另一个容易出现的错误：

```cpp
// 错误，临时 FString 在本条语句结束后被销毁
const TCHAR* Ptr = *SkillID.ToString();
```

正确写法：

```cpp
FString Temp = SkillID.ToString();

const TCHAR* Ptr = *Temp;
```

直接在日志函数中使用临时对象则没有这个生命周期问题。

```cpp
UE_LOG(LogTemp, Log, TEXT("%s"), *SkillID.ToString());
```

---

## 2.6 TEXT() 宏有什么作用？

```cpp
FString Str = TEXT("Hello");
```

`TEXT()` 是 UE 提供的字符串字面量宏，用于生成与引擎 `TCHAR` 类型匹配的字符串字面量。

在某些平台和配置下，可以近似理解为：

```cpp
#define TEXT(x) L##x
```

于是：

```cpp
TEXT("Hello")
```

近似展开为：

```cpp
L"Hello"
```

具体定义取决于引擎和平台。

### 常见字符类型

| 类型 | 含义 |
|---|---|
| char | C++ 普通字符类型 |
| ANSICHAR | UE 窄字符类型 |
| WIDECHAR | UE 宽字符类型 |
| UTF8CHAR | UTF-8 代码单元类型 |
| TCHAR | UE 使用的通用字符类型 |
| FString | UE 动态字符串类型 |

特别注意：

**TEXT() 只处理字符串字面量类型，不具有多语言翻译功能。**

```cpp
TEXT("火球术")
```

不会自动翻译成：

```cpp
"Fireball"
```

本地化需要使用 FText 及对应的本地化资源。

---

## 2.7 FString 常用方法

### ① 字符串拼接

```cpp
FString A = TEXT("Skill");
FString B = TEXT("Attack");

FString Result = A + TEXT("_") + B;

// Skill_Attack
```

```cpp
A.Append(TEXT("_Attack"));

A += TEXT("_001");
```

### ② 格式化字符串

```cpp
int32 Damage = 1000;
float CriticalRate = 0.35f;

FString Result = FString::Printf(
    TEXT("伤害：%d，暴击率：%.2f%%"),
    Damage,
    CriticalRate * 100.0f
);

// 伤害：1000，暴击率：35.00%
```

常用格式符：

| 格式符 | 含义 |
|---|---|
| `%d` | 有符号整数 |
| `%u` | 无符号整数 |
| `%f` | 浮点数 |
| `%.2f` | 保留两位小数 |
| `%s` | 字符串指针 |
| `%p` | 指针地址 |
| `%%` | 百分号 |

### ③ 查找字符串

```cpp
FString Str = TEXT("Skill_Attack_001");

// 是否包含 Attack
bool bContains = Str.Contains(TEXT("Attack"));

// 查找所在下标
int32 Index = Str.Find(TEXT("Attack"));

// 是否以 Skill 开头
bool bStart = Str.StartsWith(TEXT("Skill"));

// 是否以 001 结尾
bool bEnd = Str.EndsWith(TEXT("001"));
```

查找失败通常返回 `INDEX_NONE`，即 `-1`。

### ④ 字符串截取

```cpp
FString Str = TEXT("Skill_Attack_001");

FString A = Str.Left(5);    // Skill

FString B = Str.Right(3);   // 001

FString C = Str.Mid(6, 6);  // Attack
```

### ⑤ 字符串分割

```cpp
FString Str = TEXT("Skill_Attack_001");

TArray<FString> Results;

Str.ParseIntoArray(
    Results,
    TEXT("_"),
    true       // 忽略空字符串
);

// Results[0] = Skill
// Results[1] = Attack
// Results[2] = 001
```

### ⑥ 字符串替换

```cpp
FString Str = TEXT("Skill_Attack");

// 返回新的字符串
FString Result = Str.Replace(
    TEXT("Attack"),
    TEXT("Dodge")
);

// 直接修改原字符串
Str.ReplaceInline(
    TEXT("Attack"),
    TEXT("Dodge")
);
```

### ⑦ 数值转换

```cpp
// int32 转 FString
FString A = FString::FromInt(1000);

// float 转 FString
FString B = FString::SanitizeFloat(3.14f);

// FString 转 int32
int32 Value = FCString::Atoi(*A);

// FString 转 float
float Number = FCString::Atof(*B);
```

对于外部输入，更推荐使用能够判断转换是否成功的接口。

```cpp
int32 Damage = 0;

if (LexTryParseString(Damage, *InputString))
{
    // 转换成功，再校验业务范围
}
```

---

## 2.8 FString 比较是否区分大小写？★★★★★

这是一个容易答错的问题。

```cpp
FString A = TEXT("Attack");
FString B = TEXT("attack");

bool bEqual = (A == B);
```

结果为：

```cpp
true
```

UE 的 FString `operator==` 默认忽略大小写。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FString/UEOpEquals?application_version=5.8\&utm_source=chatgpt.com)

需要区分大小写时，应明确指定：

```cpp
bool bEqual = A.Equals(
    B,
    ESearchCase::CaseSensitive
);

// false
```

忽略大小写：

```cpp
bool bEqual = A.Equals(
    B,
    ESearchCase::IgnoreCase
);

// true
```

| 比较方式 | 结果 |
|---|---|
| `"Attack" == "attack"`，两个 FString | true |
| Equals + IgnoreCase | true |
| Equals + CaseSensitive | false |

这也意味着，如果业务中的字符串 ID 对大小写敏感，需要特别注意默认比较行为，以及 TMap 使用的相等和哈希规则。

---

## 2.9 FString 性能优化

### 问题一：频繁拼接导致内存分配

```cpp
FString Result;

for (int32 i = 0; i < 10000; ++i)
{
    Result = Result + TEXT("Attack");
}
```

这种写法可能不断生成临时字符串，并重复复制已有内容。

优化：

```cpp
FString Result;

// 提前预留字符容量
Result.Reserve(60000);

for (int32 i = 0; i < 10000; ++i)
{
    Result.Append(TEXT("Attack"));
}
```

### 问题二：大量临时字符串

可以考虑 `TStringBuilder`。

```cpp
#include "Misc/StringBuilder.h"

TStringBuilder<256> Builder;

Builder << TEXT("Damage=")
        << 1000
        << TEXT(", Skill=")
        << TEXT("Attack");

UE_LOG(LogTemp, Log, TEXT("%s"), Builder.ToString());
```

`TStringBuilder<256>` 提供内联存储，在容量足够时可以减少堆内存分配。

### 问题三：只读字符串切片

可以考虑 `FStringView`。

```cpp
FString Source = TEXT("Skill_Attack_001");

// 仅引用已有字符数据
FStringView View(Source);

// 获取局部视图
FStringView SubView = View.Mid(6, 6);
```

FStringView 的特点：

- 不拥有原始字符串内存。
- 创建视图通常不需要复制字符。
- 适合解析、查找、只读操作。
- 原字符串销毁或者重新分配内存后，视图可能失效。
- 子视图末尾不保证存在 `\0`。

---

# 三、FName 详解 ★★★★★

FName 是三者中非常值得深入学习的类型，涉及 UE 底层名称系统以及大量性能优化设计。

## 3.1 什么是 FName

FName 是 UE 提供的轻量级名称标识符。

```cpp
FName SkillID = TEXT("Skill_Attack");

FName BoneName = TEXT("head");

FName SocketName = TEXT("WeaponSocket");

FName SectionName = TEXT("Attack_01");
```

它广泛应用于：

- UObject 对象名称
- 反射系统的属性名称
- UFunction 函数名称
- 骨骼名称
- Socket 名称
- 动画曲线名称
- Montage Section 名称
- DataTable 行名称
- 材质参数名称
- 游戏配置 ID

FName 的核心设计是：

**将重复的名称内容存储到全局名称池中，每个 FName 持有对应的轻量级标识。**

---

## 3.2 为什么需要 FName？

假设游戏中有 10000 个怪物，每个怪物都需要存储一个相同的攻击状态名称。

```cpp
FString StateName = TEXT("Monster_Normal_Attack");
```

如果全部使用独立的 FString：

```mermaid
flowchart LR
    A["怪物 1"] --> A1["Monster_Normal_Attack"]
    B["怪物 2"] --> B1["Monster_Normal_Attack"]
    C["怪物 3"] --> C1["Monster_Normal_Attack"]
    D["怪物 10000"] --> D1["Monster_Normal_Attack"]
```

每个 FString 通常拥有自己的字符数组，存在大量重复存储。

如果使用 FName：

```mermaid
flowchart LR
    A["怪物 1 · ID 125"] --> P
    B["怪物 2 · ID 125"] --> P
    C["怪物 3 · ID 125"] --> P
    D["怪物 10000 · ID 125"] --> P

    subgraph Pool["全局名称池 FNamePool"]
        P["125 → Monster_Normal_Attack"]
    end
```

相同名称可以共享底层名称数据。

这里的 125 是为了演示而假设的内部标识。

### 优势

- 减少重复字符串存储。
- 避免每个对象单独分配名称字符数组。
- 提高名称相等比较效率。
- 降低名称拷贝开销。
- 适合作为哈希容器的 Key。

---

## 3.3 FName 底层源码结构

### 相关源码位置

```cpp
Engine/Source/Runtime/Core/Public/UObject/NameTypes.h

Engine/Source/Runtime/Core/Private/UObject/UnrealNames.cpp
```

FName 的经典简化结构如下：

```cpp
class FName
{
private:

    // 用于名称比较的标识
    FNameEntryId ComparisonIndex;

#if WITH_CASE_PRESERVING_NAME

    // 用于保留名称显示大小写
    FNameEntryId DisplayIndex;

#endif

    // 名称数字后缀
    // 部分配置下数字信息可以存储在名称池中
    uint32 Number;
};
```

实际字段布局会受到 UE5 版本以及 `WITH_CASE_PRESERVING_NAME`、`UE_FNAME_OUTLINE_NUMBER` 等编译配置影响。

| 成员 | 作用 |
|---|---|
| ComparisonIndex | 用于名称身份比较 |
| DisplayIndex | 保留用于显示的大小写形式 |
| Number | 记录名称数字后缀信息 |
| FNameEntryId | 名称池条目的标识类型 |
| FNameEntry | 实际存储名称数据的条目 |
| FNamePool | 全局名称池 |

FName 的内部结构并非所有平台、版本都固定为 8 字节。Epic 的 API 也区分了保留大小写以及数字后缀的不同存储形式。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FMinimalName?application_version=5.8\&utm_source=chatgpt.com)

---

## 3.4 FNamePool 全局名称池原理

UE5 中可以将名称系统简化理解为以下结构。

```mermaid
flowchart TD
    A["FName 对象"] --> B["FNameEntryId"]
    B --> C["FNamePool 全局名称池"]

    C --> D["哈希查找结构"]
    C --> E["名称条目存储区"]

    D --> F["根据字符串查找名称 ID"]

    E --> G["FNameEntry 0 · None"]
    E --> H["FNameEntry 1 · Attack"]
    E --> I["FNameEntry 2 · Dodge"]
    E --> J["FNameEntry 3 · Jump"]
```

UE5 的实际实现涉及分片哈希表、名称条目分配器和分块存储。

主要结构：

| 类型 | 作用 |
|---|---|
| FNamePool | 管理全局名称数据 |
| FNamePoolShard | 分片管理名称的查找和插入 |
| FNameEntryAllocator | 分配名称条目内存 |
| FNameEntry | 存储具体名称内容 |
| FNameEntryId | 定位名称条目 |

### 为什么采用分块存储？

如果把所有字符串放入一个不断扩容的普通连续数组中，当数组扩容时可能需要移动大量数据。

分块存储可以减少这类整体搬迁，并便于管理大量长度不同的名称。

```mermaid
flowchart TD
    A["FNamePool"] --> B["Block 0"]
    A --> C["Block 1"]
    A --> D["Block 2"]

    B --> E["None"]
    B --> F["Attack"]
    B --> G["Jump"]

    C --> H["Skill_Fire"]
    C --> I["Skill_Ice"]

    D --> J["其他名称"]
```

FNameEntryId 在典型实现中可以通过块标识和块内偏移定位名称数据。

业务代码应当将 FNameEntryId 视为不透明的内部标识，避免依赖其具体位布局。

---

## 3.5 FName 的创建过程

```cpp
FName Name = TEXT("Attack");
```

其核心流程如下。

```mermaid
flowchart TD
    A["输入 Attack"] --> B["解析名称和数字后缀"]
    B --> C["计算名称哈希"]
    C --> D["查询名称池"]
    D --> E{"名称是否已存在"}

    E -->|"是"| F["复用已有名称条目"]
    E -->|"否"| G["分配并写入新名称条目"]

    G --> H["更新哈希查找结构"]
    F --> I["获得名称 ID"]
    H --> I

    I --> J["构造 FName"]
```

简化伪代码：

```cpp
FName CreateName(const TCHAR* Str)
{
    // 1. 解析字符串和数字后缀
    ParsedName Parsed = ParseName(Str);

    // 2. 计算哈希值
    uint32 Hash = CalculateHash(Parsed.BaseName);

    // 3. 从名称池查找
    FNameEntryId ID = NamePool.Find(
        Hash,
        Parsed.BaseName
    );

    // 4. 不存在则创建
    if (!ID.IsValid())
    {
        ID = NamePool.Add(Parsed.BaseName);
    }

    // 5. 返回轻量级名称对象
    return MakeName(ID, Parsed.Number);
}
```

以上是原理伪代码，并非可以直接编译的引擎源码。

### 一个重要的性能结论

**FName 构造和 FName 比较是两个不同的性能问题。**

已经存在的 FName 之间比较非常快。

但是从原始字符串构造 FName 时，仍然需要处理字符串、计算哈希、查找名称池，必要时还需要分配内存。

---

## 3.6 FName 比较为什么快？★★★★★

假设有两个 FString。

```cpp
FString A = TEXT("Monster_Normal_Attack");

FString B = TEXT("Monster_Normal_Attack");

bool bEqual = A == B;
```

FString 通常需要比较长度及字符内容。

最坏情况下时间复杂度为：

\[
O(n)
\]

其中 n 是字符串长度。

而 FName：

```cpp
FName A = TEXT("Monster_Normal_Attack");

FName B = TEXT("Monster_Normal_Attack");

bool bEqual = A == B;
```

经典布局下可以简化理解为：

```cpp
bool operator==(const FName& Other) const
{
    return ComparisonIndex == Other.ComparisonIndex
        && Number == Other.Number;
}
```

因此，已经构造完成的 FName 相等比较通常为：

\[
O(1)
\]

### 对比

| 操作 | FString | FName |
|---|---|---|
| 原始字符串构造 | O(n) | 通常需要 O(n) 的字符串处理 |
| 已有对象拷贝 | O(n) | O(1) |
| 已有对象相等比较 | 最坏 O(n) | O(1) |
| 转换为完整字符串 | 已有内容 | 通常 O(n) |
| 按字典顺序比较 | 与字符有关 | 可能需要读取名称字符 |

这里需要区分**相等比较**与**字典序比较**。

```cpp
A == B;
```

可以快速比较内部标识。

```cpp
A.LexicalLess(B);
```

需要按照名称内容进行有确定性的排序，成本通常更高。

---

## 3.7 FName 的 Number 数字后缀机制 ★★★★★

这是 FName 的一个重要底层设计。

游戏中经常会出现以下名称：

```cpp
Enemy_0

Enemy_1

Enemy_2

Enemy_3
```

如果每一个名称都完整存储字符串，会产生大量重复内容。

FName 对符合规则的数字后缀进行专门处理。

```cpp
FName A = TEXT("Enemy_1");

FName B = TEXT("Enemy_2");

FName C = TEXT("Enemy_3");
```

在经典的数字内联存储模型中，可以理解为：

| 名称 | 基础名称 | 内部 Number |
|---|---|---:|
| Enemy | Enemy | 0 |
| Enemy_0 | Enemy | 1 |
| Enemy_1 | Enemy | 2 |
| Enemy_2 | Enemy | 3 |
| Enemy_3 | Enemy | 4 |

### 为什么内部 Number 要加 1？

因为引擎需要区分：

```cpp
Enemy
```

以及：

```cpp
Enemy_0
```

因此经典的内部表示采用：

\[
InternalNumber = ExternalNumber + 1
\]

内部编号 0 留给没有数字后缀的情况。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FMinimalName?application_version=5.8\&utm_source=chatgpt.com)

```cpp
FName Name = TEXT("Enemy_5");

// 获取不带数字后缀的名称
FString BaseName = Name.GetPlainNameString();

// 获取内部编号
int32 Number = Name.GetNumber();

// 获取完整名称
FString FullName = Name.ToString();
```

对于该示例，典型结果如下。

```cpp
BaseName = "Enemy"

Number = 6

FullName = "Enemy_5"
```

需要注意：

```cpp
Enemy_001
```

带有前导零的多位数字后缀通常不会按照上述普通编号规则拆分，以保留原始名称形式。

另外，部分 UE5 配置会将编号相关数据存储在名称池中，因此不能假设所有版本中这些名称都直接持有同一个 ComparisonIndex。

---

## 3.8 FName 是否区分大小写？★★★★★

默认相等比较不区分大小写。

```cpp
FName A = TEXT("Attack");

FName B = TEXT("attack");

FName C = TEXT("ATTACK");

bool Result1 = A == B;  // true
bool Result2 = B == C;  // true
```

那么为什么编辑器中有时候仍然可以看到不同大小写？

因为部分构建配置会启用：

```cpp
WITH_CASE_PRESERVING_NAME
```

此时可以分别维护用于比较和用于显示的名称标识。

### 简化示意

| 名称 | ComparisonIndex | DisplayIndex |
|---|---:|---:|
| Attack | 100 | 200 |
| attack | 100 | 201 |
| ATTACK | 100 | 202 |

这些编号是示意值。

```mermaid
flowchart TD
    A["Attack"] --> D["ComparisonIndex 100"]
    B["attack"] --> D
    C["ATTACK"] --> D

    A --> E["DisplayIndex 200"]
    B --> F["DisplayIndex 201"]
    C --> G["DisplayIndex 202"]

    D --> H["相等比较结果为 true"]
```

### 实际项目注意事项

不要创建两个仅大小写不同的技能 ID。

```cpp
FName SkillA = TEXT("Skill_Attack");

FName SkillB = TEXT("skill_attack");
```

在逻辑上它们是相同的 FName。

也不要依赖 FString 转换为 FName 再转换回来能够始终保留原始大小写。

---

## 3.9 NAME_None 是什么？

`NAME_None` 是 UE 中表示无名称的特殊值。

```cpp
FName Name;

if (Name == NAME_None)
{
    // 当前没有有效的业务名称
}
```

也可以使用：

```cpp
if (Name.IsNone())
{
}
```

常见情况：

```cpp
FName A;

FName B = NAME_None;

FName C = TEXT("None");

FName D = TEXT("");
```

这些都表示 None。

需要注意 `NAME_None` 对应的是特殊名称语义。

```cpp
FName Name = NAME_None;

FString Str = Name.ToString();

// 通常得到 "None"
```

因此判断 FName 是否为空应该使用：

```cpp
Name.IsNone();
```

不要依赖转换为 FString 后的 `IsEmpty()`。

---

## 3.10 FNAME_Find 和默认构造的区别

```cpp
FName Name = FName(TEXT("Attack"));
```

默认行为相当于查找名称，找不到时允许添加新的名称条目。

而：

```cpp
FName Name = FName(
    TEXT("Attack"),
    FNAME_Find
);
```

只进行名称查找。

如果不存在，则返回 `NAME_None`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/fname-in-unreal-engine?utm_source=chatgpt.com)

| 模式 | 名称存在 | 名称不存在 |
|---|---|---|
| FNAME_Add | 返回已有名称 | 添加新名称 |
| FNAME_Find | 返回已有名称 | 返回 NAME_None |

例如，处理大量外部传入的字符串时：

```cpp
FName SkillID(*InputString, FNAME_Find);

if (!SkillID.IsNone())
{
    // 还需要继续查询自己的技能配置表
    const FSkillConfig* Config =
        SkillMap.Find(SkillID);
}
```

**存在于全局名称池，不代表一定存在于当前技能配置表中。**

---

## 3.11 FName 最大的性能陷阱 ★★★★★

### 陷阱一：在 Tick 中反复构造 FName

```cpp
void AEnemy::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    if (CurrentState == FName(TEXT("Attack")))
    {
        // 执行攻击逻辑
    }
}
```

虽然名称已经存在，但每帧仍可能产生名称解析和名称池查找开销。

推荐：

```cpp
void AEnemy::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    // 仅首次运行时完成初始化
    static const FName AttackName(TEXT("Attack"));

    if (CurrentState == AttackName)
    {
        // 执行攻击逻辑
    }
}
```

或者统一管理：

```cpp
namespace CombatNames
{
    const FName Attack(TEXT("Attack"));
    const FName Dodge(TEXT("Dodge"));
    const FName Hit(TEXT("Hit"));
    const FName Dead(TEXT("Dead"));
}
```

使用：

```cpp
if (CurrentState == CombatNames::Attack)
{
}
```

### 陷阱二：将大量动态字符串转换为 FName

例如：

```cpp
void AEnemy::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    FString UniqueString =
        FGuid::NewGuid().ToString();

    FName TempName(*UniqueString);
}
```

这里每帧都生成一个不同的 GUID 名称。

名称池中的普通名称条目通常会长期保留，不会随着某个局部 FName 变量销毁而自动删除。

```mermaid
flowchart TD
    A["第 1 帧生成唯一名称"] --> B["名称池新增条目"]
    B --> C["第 2 帧生成唯一名称"]
    C --> D["名称池继续增长"]
    D --> E["持续运行"]
    E --> F["大量长期驻留的名称数据"]
```

因此以下内容通常不适合直接使用 FName：

- 玩家聊天消息
- 大量随机 GUID
- 每帧变化的日志
- 时间戳字符串
- 不受控制的用户输入
- 大量动态生成的 URL

这类问题表现为名称池持续增长，普通 UObject GC 无法解决。

### 陷阱三：频繁执行 ToString()

```cpp
// 不推荐
if (CurrentState.ToString() == TEXT("Attack"))
{
}
```

这样会重新构造字符串，浪费 FName 相等比较的优势。

推荐：

```cpp
static const FName AttackName(TEXT("Attack"));

if (CurrentState == AttackName)
{
}
```

---

## 3.12 FName 的内部索引能否用于网络同步？

不能直接将内部索引当作稳定的网络 ID 或存档 ID。

假设服务器加载名称的顺序如下：

| 名称 | 服务器内部 ID |
|---|---:|
| Attack | 100 |
| Dodge | 101 |
| Jump | 102 |

客户端加载顺序可能不同。

| 名称 | 客户端内部 ID |
|---|---:|
| Jump | 100 |
| Attack | 101 |
| Dodge | 102 |

如果服务器直接发送内部 ID `100`，客户端可能错误解释为 Jump。

Epic 明确说明 FNameEntryId 的内部整数表示与当前进程有关。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Core/FNameEntryId?utm_source=chatgpt.com)

错误思路：

```cpp
// 不要直接发送内部索引
uint32 ID =
    SkillName.GetComparisonIndex().ToUnstableInt();
```

正确方案包括：

- 使用 UE 对 FName 的标准网络序列化。
- 使用双方约定的稳定技能 ID。
- 使用统一配置表中的数值 ID。
- 使用配置一致的 GameplayTag 网络序列化机制。

FName 本身可以作为复制属性。

```cpp
UPROPERTY(Replicated)
FName CurrentSkillID;
```

需要按照正常 UE 属性复制流程注册并启用复制。

**FName 可以网络同步，但不能自行假设其名称池内部索引在不同进程中相同。**

---

# 四、FText 详解 ★★★★★

## 4.1 什么是 FText

FText 是 UE 专门为用户可见文本和本地化系统设计的数据类型。

主要用于：

- UI 按钮
- 技能名称
- 技能描述
- 道具名称
- NPC 对话
- 剧情字幕
- 系统提示
- 任务描述
- 数字、货币和时间显示

例如：

```cpp
FText SkillName =
    NSLOCTEXT("Skill", "FireBall", "火球术");
```

当游戏切换语言并且对应翻译资源已经正确配置时，可以得到：

| 语言 | 显示结果 |
|---|---|
| 简体中文 | 火球术 |
| 英语 | Fireball |
| 日语 | ファイアボール |
| 韩语 | 파이어볼 |

---

## 4.2 为什么 FString 无法替代 FText？

假设我们使用 FString 存储技能名称。

```cpp
FString SkillName = TEXT("火球术");
```

当玩家切换到英语时，这个 FString 自身没有记录：

- 该文本属于哪个本地化命名空间。
- 该文本对应哪个翻译 Key。
- 翻译资源中的目标内容。
- 当前文本是由哪些参数格式化生成的。

FText 则可以保留相关文本信息。

```cpp
FText SkillName =
    NSLOCTEXT("Skill", "FireBall", "火球术");
```

这使 UE 的本地化系统能够查找翻译资源，并在语言变化后重新生成显示文本。

---

## 4.3 FText 底层实现原理

### 相关源码

```cpp
Engine/Source/Runtime/Core/Public/Internationalization/Text.h

Engine/Source/Runtime/Core/Private/Internationalization/Text.cpp

Engine/Source/Runtime/Core/Private/Internationalization/TextHistory.h
```

FText 的核心是通过共享引用持有 `ITextData`，并通过 `FTextHistory` 保存文本的生成信息。

Epic 官方文档说明，FText 使用共享文本数据，因此拷贝成本较低，文本历史则支持按照当前语言环境重建文本。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/text-localization-in-unreal-engine?utm_source=chatgpt.com)

简化结构如下：

```cpp
class FText
{
private:

    // 共享文本数据
    TSharedRef<ITextData> TextData;

    // 文本相关标记
    uint32 Flags;
};
```

而内部文本数据可以概念化理解为：

```cpp
class ITextData
{
    // 当前显示文本

    // 文本历史信息

    // 本地化身份或生成参数

    // 文本版本与缓存相关数据
};
```

具体成员由不同的文本实现和历史类型负责管理。

### 结构示意图

```mermaid
flowchart TD
    A["FText A"] --> C["共享文本数据 ITextData"]
    B["FText B"] --> C

    C --> D["当前显示内容"]
    C --> E["FTextHistory 文本历史"]

    E --> F["本地化文本身份"]
    E --> G["格式化模板与参数"]
    E --> H["数字、日期等生成信息"]
```

---

## 4.4 FText 拷贝为什么比较快？

```cpp
FText A = NSLOCTEXT(
    "Skill",
    "Attack",
    "普通攻击"
);

FText B = A;
```

此时通常共享内部文本数据。

```mermaid
flowchart LR
    A["FText A"] --> C["共享文本数据"]
    B["FText B"] --> C
    C --> D["普通攻击"]
    C --> E["引用计数"]
```

拷贝 FText 主要涉及：

- 拷贝共享引用。
- 更新引用计数。
- 拷贝相关标记。

并不需要像普通 FString 深拷贝那样复制完整字符内容。

但需要区分：

**FText 的拷贝成本较低，创建、格式化以及本地化处理仍然可能产生较高开销。**

---

## 4.5 FText 本地化三要素 ★★★★★

对于本地化文本字面量，核心包括以下三部分。

| 参数 | 中文含义 | 作用 |
|---|---|---|
| Namespace | 命名空间 | 对文本进行逻辑分组 |
| Key | 文本键 | 标识具体文本 |
| SourceString | 原始文本 | 翻译源内容，也用于校验翻译是否过期 |

例如：

```cpp
FText Text = NSLOCTEXT(
    "CombatSkill",
    "FireBall",
    "火球术"
);
```

对应关系：

```cpp
Namespace    = "CombatSkill"

Key          = "FireBall"

SourceString = "火球术"
```

本地化身份主要由 `Namespace + Key` 确定。

### 本地化资源示例

| Namespace | Key | 中文 | 英文 | 日文 |
|---|---|---|---|---|
| CombatSkill | FireBall | 火球术 | Fireball | ファイアボール |
| CombatSkill | Dodge | 闪避 | Dodge | 回避 |
| CombatSkill | Attack | 普通攻击 | Normal Attack | 通常攻撃 |
| CombatUI | Attack | 攻击 | Attack | 攻撃 |

即使 Key 相同，也可以利用不同 Namespace 区分文本。

### 本地化查找流程

```mermaid
flowchart TD
    A["创建 FText"] --> B["Namespace + Key"]
    B --> C["文本本地化管理器"]

    D["当前语言环境"] --> C
    E["已加载的翻译资源"] --> C

    C --> F{"是否存在可用翻译"}

    F -->|"是"| G["使用目标语言文本"]
    F -->|"否"| H["使用回退文本"]

    G --> I["UMG / Slate 显示"]
    H --> I
```

---

## 4.6 LOCTEXT 和 NSLOCTEXT 的区别

### NSLOCTEXT

每次明确指定命名空间。

```cpp
FText AttackText =
    NSLOCTEXT("CombatUI", "Attack", "攻击");

FText DodgeText =
    NSLOCTEXT("CombatUI", "Dodge", "闪避");
```

### LOCTEXT

先定义当前文件使用的命名空间。

```cpp
#define LOCTEXT_NAMESPACE "CombatUI"

FText AttackText =
    LOCTEXT("Attack", "攻击");

FText DodgeText =
    LOCTEXT("Dodge", "闪避");

FText JumpText =
    LOCTEXT("Jump", "跳跃");

#undef LOCTEXT_NAMESPACE
```

| 对比 | LOCTEXT | NSLOCTEXT |
|---|---|---|
| 参数数量 | 2 | 3 |
| 命名空间 | 通过宏预定义 | 调用时指定 |
| 本地化 | 支持 | 支持 |
| 适用场景 | 同一个文件大量文本 | 单独指定不同命名空间 |

注意在源文件结束前使用：

```cpp
#undef LOCTEXT_NAMESPACE
```

避免命名空间宏影响其他代码。

---

## 4.7 FText::FromString 是否支持自动本地化？★★★★★

```cpp
FString Str = TEXT("火球术");

FText Text = FText::FromString(Str);
```

这段代码可以正常显示中文，但是不会自动获得对应的英文、日文翻译。

因为运行时转换本身没有提供稳定的本地化身份。

### 三种创建方法对比

```cpp
// 方式一：显式提供本地化身份
FText A = NSLOCTEXT(
    "Skill",
    "FireBall",
    "火球术"
);

// 方式二：从普通字符串创建
FText B = FText::FromString(
    TEXT("火球术")
);

// 方式三：明确指定内容不参与翻译
FText C = FText::AsCultureInvariant(
    TEXT("Player_001")
);
```

| 创建方式 | 用途 |
|---|---|
| LOCTEXT | 可本地化文本字面量 |
| NSLOCTEXT | 指定命名空间的可本地化文本 |
| FromString | 从已有字符串创建文本 |
| FromName | 从名称创建文本 |
| AsCultureInvariant | 明确不参与翻译的文本 |
| INVTEXT | 不参与翻译的文本字面量 |
| FromStringTable | 从字符串表获取文本 |

补充一个比较细的面试知识点。

在非编辑器构建中，`FromString` 与 `AsCultureInvariant` 的语义相同。在编辑器构建中，`FromString` 创建的文本仍有可能在保存到资产的 FText 属性后成为可本地化文本。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/ftext-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 玩家昵称应该怎么处理？

```cpp
FString PlayerName = TEXT("Player_001");

FText DisplayName =
    FText::AsCultureInvariant(PlayerName);

NameTextBlock->SetText(DisplayName);
```

玩家输入的昵称通常应该保持原样，不参与翻译。

---

## 4.8 FText::Format 格式化文本 ★★★★★

假设需要显示技能描述：

> 对目标造成 1500 点伤害。

不推荐这样实现：

```cpp
FString Desc = FString::Printf(
    TEXT("对目标造成 %d 点伤害"),
    Damage
);

FText Result = FText::FromString(Desc);
```

这种写法将中文语序和参数直接拼接到一起，难以处理其他语言的语序变化。

推荐使用：

```cpp
FText Result = FText::Format(
    NSLOCTEXT(
        "CombatSkill",
        "DamageDesc",
        "对目标造成 {0} 点伤害"
    ),
    FText::AsNumber(Damage)
);
```

更推荐大型项目使用命名参数。

```cpp
FFormatNamedArguments Args;

// 技能显示名称
Args.Add(
    TEXT("SkillName"),
    NSLOCTEXT("Skill", "FireBall", "火球术")
);

// 技能伤害
Args.Add(
    TEXT("Damage"),
    FText::AsNumber(1500)
);

// 格式化文本
FText Result = FText::Format(
    NSLOCTEXT(
        "Combat",
        "SkillDamage",
        "{SkillName}对目标造成{Damage}点伤害"
    ),
    Args
);
```

### 不同语言可以使用不同的模板

中文：

```text
{SkillName}对目标造成{Damage}点伤害
```

英文：

```text
{SkillName} deals {Damage} damage to the target.
```

日文：

```text
{SkillName}で対象に{Damage}のダメージを与える。
```

参数的排列顺序可以由翻译人员决定。

---

## 4.9 FText::AsNumber 数字本地化

不同地区的数字格式可能不同。

```cpp
FText Number = FText::AsNumber(1234567);
```

可能得到：

| 语言环境 | 显示结果 |
|---|---|
| en-US | 1,234,567 |
| zh-CN | 1,234,567 |
| de-DE | 1.234.567 |
| fr-FR | 1 234 567 |

### 百分比

```cpp
FText CriticalRate =
    FText::AsPercent(0.35);
```

显示效果类似：

```text
35%
```

### 时间日期

```cpp
FText CurrentTime =
    FText::AsDateTime(FDateTime::Now());
```

### 控制小数位数

```cpp
FNumberFormattingOptions Options;

// 最少保留一位小数
Options.SetMinimumFractionalDigits(1);

// 最多保留两位小数
Options.SetMaximumFractionalDigits(2);

FText Result = FText::AsNumber(
    3.1415926,
    &Options
);

// 在常见中文环境下显示 3.14
```

---

## 4.10 FTextHistory 文本历史机制 ★★★★★

这是中高级 UE 面试可以深入回答的内容。

FTextHistory 用于记录一段文本是如何生成的，从而支持在语言环境发生变化后重建文本。

例如：

```cpp
FText Result = FText::Format(
    NSLOCTEXT(
        "Combat",
        "DamageTip",
        "造成{0}点伤害"
    ),
    FText::AsNumber(1000)
);
```

内部需要保留与以下信息对应的数据。

```mermaid
flowchart TD
    A["FText 结果"] --> B["格式化历史"]
    B --> C["模板 · 造成{0}点伤害"]
    B --> D["参数 0 · 1000"]

    C --> E["本地化身份"]
    D --> F["数字格式化信息"]

    E --> G["根据当前语言重新生成"]
    F --> G

    G --> H["造成1,000点伤害"]
    G --> I["Deals 1,000 damage"]
```

代表性的文本历史类型包括：

| 类型 | 作用 |
|---|---|
| FTextHistory_Base | 基础文本 |
| FTextHistory_NamedFormat | 命名参数格式化 |
| FTextHistory_OrderedFormat | 顺序参数格式化 |
| FTextHistory_AsNumber | 数字格式化 |
| FTextHistory_AsPercent | 百分比格式化 |
| FTextHistory_AsDate | 日期格式化 |
| FTextHistory_StringTableEntry | 字符串表文本 |

具体实现名称可能随引擎版本变化。

### 为什么 FText 转 FString 会丢失本地化信息？

```cpp
FText Original =
    NSLOCTEXT("Skill", "FireBall", "火球术");

// 提取当前显示结果
FString Temp = Original.ToString();

// 重新创建普通文本
FText NewText = FText::FromString(Temp);
```

此时 `NewText` 通常已经失去了原始文本的本地化身份和生成历史。

```mermaid
flowchart TD
    A["原始 FText"] --> B["Namespace / Key"]
    A --> C["文本历史"]
    A --> D["当前显示内容 · 火球术"]

    D --> E["ToString"]
    E --> F["FString · 火球术"]
    F --> G["FromString"]
    G --> H["新 FText · 缺少原始本地化身份"]
```

原始 FText 本身依然保留原有信息，丢失的是转换后新建对象与原始信息的关联。

Epic 官方明确将 `FText` 转换为 `FString` 描述为通常有损的转换。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/text-localization-in-unreal-engine?utm_source=chatgpt.com)

---

## 4.11 FText 如何比较？

FText 文本内容比较可以使用：

```cpp
FText A = FText::FromString(TEXT("Attack"));

FText B = FText::FromString(TEXT("attack"));

// 按文本比较规则比较
bool Result1 = A.EqualTo(B);

// 忽略大小写
bool Result2 = A.EqualToCaseIgnored(B);
```

常用方法：

| 方法 | 作用 |
|---|---|
| EqualTo | 按文本比较规则判断是否相等 |
| EqualToCaseIgnored | 忽略大小写比较 |
| CompareTo | 比较文本排序关系 |
| IsEmpty | 是否为空 |
| IsEmptyOrWhitespace | 是否为空或只包含空白字符 |

不建议根据玩家看到的文本控制游戏逻辑。

```cpp
// 错误的设计
if (SkillName.ToString() == TEXT("火球术"))
{
    CastFireBall();
}
```

一旦游戏切换为英语，这个判断就可能失效。

应该使用：

```cpp
static const FName FireBallID(TEXT("Skill_FireBall"));

if (SkillID == FireBallID)
{
    CastFireBall();
}
```

---

# 五、FString、FName、FText 相互转换 ★★★★★

## 5.1 转换关系

```mermaid
flowchart TD
    A["FString 动态字符串"]
    B["FName 名称标识"]
    C["FText 本地化文本"]

    A -->|"FName(*Str)"| B
    B -->|"ToString()"| A

    A -->|"FText::FromString"| C
    C -->|"ToString()"| A

    B -->|"FText::FromName"| C
```

## 5.2 转换代码汇总

```cpp
// ============================
// FString → FName
// ============================

FString Str = TEXT("Attack");

FName Name(*Str);


// ============================
// FName → FString
// ============================

FString Str2 = Name.ToString();


// ============================
// FString → FText
// ============================

FText Text = FText::FromString(Str);


// ============================
// FText → FString
// ============================

FString Str3 = Text.ToString();


// ============================
// FName → FText
// ============================

FText Text2 = FText::FromName(Name);


// ============================
// FText → FName
// ============================

// 需要通过 FString 中转
FName Name2(*Text.ToString());
```

## 5.3 转换成本和风险

| 转换 | 主要开销 | 潜在风险 |
|---|---|---|
| FString → FName | 哈希、名称池查找、可能新增条目 | 大小写身份合并、名称池增长 |
| FName → FString | 生成字符内容 | 可能分配内存 |
| FString → FText | 创建文本数据 | 无法自动获得翻译身份 |
| FText → FString | 提取当前显示文本 | 丢失文本历史和本地化关联 |
| FName → FText | 生成显示文本 | 不会自动获得翻译 |
| FText → FName | 字符串转换、名称池查找 | 本地化信息丢失、逻辑不稳定 |

实际项目中，应尽量避免频繁来回转换。

---

# 六、三者内存和性能对比 ★★★★★

## 6.1 对象大小

在常见的 64 位 UE5 构建中，可以见到以下典型大小。

| 类型 | 常见对象大小 | 额外内存 |
|---|---:|---|
| FString | 16 字节 | 动态字符数组 |
| FName | 8 或 12 字节 | 共享名称池 |
| FText | 常见 24 字节 | 共享文本数据、历史等 |

以上是常见实现示例，不是所有 UE5 版本和构建配置的固定结果。

可以在自己的 UE5 工程中直接验证：

```cpp
UE_LOG(LogTemp, Log,
    TEXT("sizeof(FString) = %d"),
    static_cast<int32>(sizeof(FString)));

UE_LOG(LogTemp, Log,
    TEXT("sizeof(FName) = %d"),
    static_cast<int32>(sizeof(FName)));

UE_LOG(LogTemp, Log,
    TEXT("sizeof(FText) = %d"),
    static_cast<int32>(sizeof(FText)));
```

---

## 6.2 大量重复名称的内存对比

假设有 10000 个对象，均存储相同的 20 个 TCHAR 的名称。

为便于计算，假设：

- `sizeof(TCHAR) = 2`
- `sizeof(FString) = 16`
- `sizeof(FName) = 8`
- 忽略内存对齐、预留容量和分配器开销。

### FString

每个对象：

\[
16+(20+1)\times2=58\text{ Bytes}
\]

10000 个对象：

\[
58\times10000=580000\text{ Bytes}
\]

约 566.4 KiB。

### FName

10000 个对象：

\[
8\times10000=80000\text{ Bytes}
\]

约 78.1 KiB，另外还有共享名称条目和名称池管理开销。

| 类型 | 示例估算内存 |
|---|---:|
| FString | 566.4 KiB |
| FName | 78.1 KiB + 共享名称池开销 |

这是一组理论估算，并非实际性能测试结果。

名称重复程度越高，FName 共享存储的优势通常越明显。

---

## 6.3 不同操作的性能对比

| 操作 | FString | FName | FText |
|---|---|---|---|
| 创建普通动态字符串 | 适合 | 需要名称池处理 | 需要文本数据 |
| 大量重复存储 | 较高 | 低 | 可共享 |
| 拷贝已有对象 | 较高 | 很低 | 较低 |
| 高频相等比较 | 一般 | 非常适合 | 不推荐用作逻辑比较 |
| 字符串拼接 | 适合 | 不适合 | 使用 Format |
| 字符串解析 | 适合 | 不适合 | 不适合 |
| 多语言显示 | 不支持 | 不支持 | 非常适合 |
| 动态唯一字符串 | 适合 | 不推荐 | 视显示需求而定 |
| 大量逻辑查找 | 可以 | 非常适合 | 不推荐 |

不存在适合所有操作的绝对性能排名。

例如：

- 高频名称比较优先使用 FName。
- 高频字符串解析优先使用 FString 或 FStringView。
- 多语言 UI 优先使用 FText。
- 高频临时字符串构造可以考虑 TStringBuilder。

---

# 七、商业动作游戏项目中的实际应用 ★★★★★

下面以一个 RPG 动作游戏的技能配置系统为例。

## 7.1 技能配置设计

```cpp
USTRUCT(BlueprintType)
struct FSkillConfig : public FTableRowBase
{
    GENERATED_BODY()

    // 技能逻辑标识
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    FName SkillID;

    // 技能显示名称，支持多语言
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    FText SkillName;

    // 技能描述，支持多语言
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    FText SkillDescription;

    // 技能伤害
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    float Damage = 0.0f;

    // 技能冷却时间
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    float Cooldown = 0.0f;

    // 动画蒙太奇，使用软引用
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    TSoftObjectPtr<UAnimMontage> Montage;

    // 蒙太奇播放片段
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    FName MontageSection;

    // 武器挂载点
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    FName WeaponSocket;

    // 仅用于开发调试的备注
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    FString DebugComment;
};
```

配置示例：

| 字段 | 类型 | 示例 |
|---|---|---|
| SkillID | FName | Skill_FireBall |
| SkillName | FText | 火球术 |
| SkillDescription | FText | 发射火球造成伤害 |
| Damage | float | 1500 |
| Cooldown | float | 8 |
| MontageSection | FName | Cast |
| WeaponSocket | FName | Weapon_R |
| DebugComment | FString | 第一段伤害测试 |

如果 DataTable 的 RowName 已经作为唯一技能 ID，可以省略重复的 SkillID 字段，避免两套标识不一致。

---

## 7.2 技能查找

```cpp
// 使用 FName 作为 Key
TMap<FName, FSkillConfig> SkillMap;
```

```cpp
const FSkillConfig* FindSkill(FName SkillID)
{
    // 哈希查找
    return SkillMap.Find(SkillID);
}
```

使用：

```cpp
static const FName FireBallID(TEXT("Skill_FireBall"));

const FSkillConfig* Config =
    FindSkill(FireBallID);

if (Config)
{
    // 获取技能伤害
    float Damage = Config->Damage;
}
```

FName 适合作为 Key 的原因：

- 对象较小。
- 拷贝成本低。
- 哈希计算通常很快。
- 相等比较开销低。
- 同名数据可共享存储。

---

## 7.3 动画系统

```cpp
static const FName AttackSection(TEXT("Attack_01"));

// 跳转到蒙太奇指定片段
AnimInstance->Montage_JumpToSection(
    AttackSection,
    AttackMontage
);
```

```cpp
static const FName WeaponSocket(TEXT("Weapon_R"));

// 获取武器挂载点位置
FVector Location =
    CharacterMesh->GetSocketLocation(WeaponSocket);
```

```cpp
static const FName HeadBone(TEXT("head"));

// 查找头部骨骼索引
int32 BoneIndex =
    CharacterMesh->GetBoneIndex(HeadBone);
```

进一步优化时，如果骨骼集合稳定并且调用频率很高，可以考虑缓存合适的骨骼索引。

需要在更换 SkeletalMesh 等情况下重新建立缓存，避免索引失效。

---

## 7.4 UI 技能显示

```cpp
void USkillWidget::UpdateSkill(
    const FSkillConfig& Config)
{
    // 技能显示名称
    SkillNameText->SetText(Config.SkillName);

    // 技能描述
    SkillDescText->SetText(Config.SkillDescription);

    // 技能伤害
    DamageText->SetText(
        FText::AsNumber(Config.Damage)
    );
}
```

### UI 性能优化

不推荐每帧重复创建相同的 FText。

```cpp
void UpdateHealthEveryFrame()
{
    HPText->SetText(
        FText::AsNumber(CurrentHP)
    );
}
```

推荐采用事件驱动的刷新方式。

```cpp
void UHealthWidget::OnHealthChanged(int32 NewHP)
{
    // 数值没有变化，无需重新生成文本
    if (CachedHP == NewHP)
    {
        return;
    }

    CachedHP = NewHP;

    HPText->SetText(
        FText::AsNumber(NewHP)
    );
}
```

其中 `CachedHP` 应初始化为适当的无效值，确保首次刷新能够执行。

如果角色使用 GAS，可以监听 Attribute 属性变化事件，在生命值变化时刷新 UI。

对于频繁使用的格式化模板，还可以缓存 `FTextFormat`，以减少重复解析模板的开销。引擎会在语言环境变化时重新编译对应的格式模板。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/text-localization-in-unreal-engine?utm_source=chatgpt.com)

---

## 7.5 FName 和 FGameplayTag 的选择

在 GAS 战斗系统中，这也是一个常见的问题。

```cpp
FName State = TEXT("State.Debuff.Stun");
```

以及：

```cpp
FGameplayTag StunTag =
    FGameplayTag::RequestGameplayTag(
        TEXT("State.Debuff.Stun")
    );
```

两者存在以下区别。

| 对比 | FName | FGameplayTag |
|---|---|---|
| 基础名称标识 | 支持 | 支持 |
| 层级关系 | 不直接支持 | 支持 |
| 父子标签匹配 | 不支持 | 支持 |
| 标签注册管理 | 无专用标签体系 | 支持 |
| 标签容器 | 普通 TSet、TArray | FGameplayTagContainer |
| GAS 状态判断 | 需要自己设计 | 原生支持 |
| 网络优化 | UE 名称序列化 | 支持标签专用序列化机制 |

例如：

```cpp
FGameplayTag StunTag =
    FGameplayTag::RequestGameplayTag(
        TEXT("State.Debuff.Stun")
    );

FGameplayTag DebuffTag =
    FGameplayTag::RequestGameplayTag(
        TEXT("State.Debuff")
    );

// 子标签能够匹配父标签
bool bResult = StunTag.MatchesTag(DebuffTag);

// true
```

实际动作游戏推荐：

| 业务 | 推荐类型 |
|---|---|
| 技能配置 ID | FName 或项目专用 ID |
| 骨骼名称 | FName |
| 动画 Section | FName |
| 眩晕状态 | FGameplayTag |
| 霸体状态 | FGameplayTag |
| 无敌状态 | FGameplayTag |
| 技能释放限制 | FGameplayTag |
| 技能显示名称 | FText |
| 技能调试日志 | FString |

---

# 八、高频面试题及参考答案

## 1. FString、FName、FText 有什么区别？

★★★★★

FString 是可修改的动态字符串，底层使用 TArray 管理字符数据，适用于拼接、解析、日志等操作。

FName 是基于全局名称池的轻量级名称标识，相同名称可以共享底层存储，已有名称之间可以通过内部标识快速比较，适用于骨骼名称、技能 ID 等场景。

FText 是 UE 本地化文本类型，通过共享文本数据以及文本历史支持多语言、格式化和语言切换，适用于 UI、技能描述和剧情对话。

---

## 2. 为什么 FName 比 FString 比较快？

★★★★★

FString 需要比较字符内容，最坏情况下时间复杂度为 O(n)。

FName 使用全局名称池对名称进行去重，已经构造完成的 FName 通常只需要比较内部名称标识和编号信息，时间复杂度为 O(1)。

但是从字符串构造 FName 仍然存在名称解析、哈希计算以及查找成本。

---

## 3. FString 是深拷贝还是浅拷贝？

★★★★★

普通拷贝采用深拷贝语义。

两个 FString 对象通常拥有独立的字符数组，修改其中一个不会影响另一个。

可以通过常量引用、移动语义和 FStringView 减少不必要的字符复制。

---

## 4. FName 为什么不支持直接修改字符内容？

★★★★★

因为名称池中的名称数据由多个 FName 共享。

如果允许直接修改底层字符内容，会影响其他引用相同名称的对象，同时破坏名称池的哈希查找和名称身份关系。

但 FName 变量本身可以重新赋值。

```cpp
FName Name = TEXT("Attack");

Name = TEXT("Dodge");
```

这个操作改变了当前 FName 所引用的名称。

---

## 5. FName 会被 GC 回收吗？

★★★★★

FName 是普通 C++ 值类型，不属于 UObject GC 管理的对象。

局部 FName 变量销毁后，其所引用的普通名称池条目通常仍然保留。

因此要避免将大量不可复用的动态字符串注册到名称池中。

---

## 6. FName 和 FString 是否区分大小写？

★★★★★

FName 默认相等比较忽略大小写。

FString 的 `operator==` 默认也忽略大小写，但是 FString 可以通过：

```cpp
StrA.Equals(StrB, ESearchCase::CaseSensitive);
```

显式进行区分大小写的比较。

FName 在部分配置下可以保留显示大小写，但默认名称身份仍然不区分大小写。

---

## 7. 为什么 FName 内部 Number 要加 1？

★★★★☆

为了区分无数字后缀的名称与数字后缀为 0 的名称。

```cpp
Enemy     // 内部 Number 为 0

Enemy_0   // 内部 Number 为 1

Enemy_1   // 内部 Number 为 2
```

这样也方便使用零初始化表示默认的无编号状态。

---

## 8. 为什么 FText 转 FString 会导致本地化失效？

★★★★★

因为 `ToString()` 提取的是当前显示结果。

FString 无法保留原始 FText 的 Namespace、Key、格式化参数和文本历史。

重新调用 `FromString()` 后，通常无法恢复原始本地化关联。

---

## 9. FText 拷贝性能为什么比较好？

★★★★☆

FText 内部通过共享引用管理文本数据。

拷贝已有的 FText 通常只需要复制引用、更新引用计数以及复制少量标记，无需完整复制字符串内容。

但是文本创建、格式化以及数字本地化仍然存在额外开销。

---

## 10. 为什么 UE_LOG 打印 FString 需要加星号？

★★★★★

因为 FString 重载了 `operator*()`，可以返回内部字符数组对应的 `const TCHAR*`。

而 UE_LOG 中的 `%s` 需要接收字符指针。

```cpp
UE_LOG(LogTemp, Log, TEXT("%s"), *Str);
```

---

## 11. FName 可以作为存档和网络传输的 ID 吗？

★★★★☆

可以将有稳定业务含义的 FName 通过 UE 的正常序列化机制保存和同步。

但是 FName 的内部名称池索引通常只在当前进程生命周期内有效，不能直接作为跨进程的稳定业务 ID。

大型多人游戏可以使用统一配置表定义的数值 ID，或者引擎支持的标准名称和标签序列化机制。

---

## 12. 为什么 TMap 经常使用 FName 作为 Key？

★★★★★

因为 FName 对象较小、拷贝开销低、哈希计算方便、相等比较快，并且名称能够共享底层存储。

对于技能配置、资源标识和对象名称等重复使用的标识符，非常适合作为 TMap 的 Key。

---

## 13. 如何优化大量字符串产生的性能问题？

★★★★★

主要从以下几个方面入手：

1. 高频使用的固定名称提前缓存为 FName。
2. 避免在 Tick 中反复从字符串构造 FName。
3. 避免向名称池注册大量动态唯一字符串。
4. FString 只读参数使用 `const FString&`。
5. 使用 `Reserve()` 减少动态扩容。
6. 使用 `TStringBuilder` 减少临时内存分配。
7. 使用 `FStringView` 减少只读字符串切片的复制。
8. UI 使用事件驱动更新 FText。
9. 缓存频繁使用的 FTextFormat。
10. 避免 FString、FName、FText 之间无意义的反复转换。

---

# 九、面试重点总结

建议重点掌握以下 10 个知识点。

| 知识点 | 重要程度 |
|---|---|
| 三种字符串类型的区别及应用场景 | ★★★★★ |
| FString 底层 TArray 原理 | ★★★★★ |
| FString 深拷贝、扩容和内存分配 | ★★★★★ |
| FName 全局名称池和去重原理 | ★★★★★ |
| FName 为什么比较快 | ★★★★★ |
| FName 大小写和数字后缀机制 | ★★★★★ |
| FName 动态创建导致名称池增长 | ★★★★★ |
| FText 本地化三要素 | ★★★★★ |
| FTextHistory 与共享引用机制 | ★★★★★ |
| 三种类型转换的开销与信息丢失 | ★★★★★ |

**最终记住三句话：**

- **FString 管理字符内容**，主要解决字符串修改、拼接和解析问题。
- **FName 管理名称身份**，主要解决重复存储、高频比较和快速查找问题。
- **FText 管理显示文本**，主要解决本地化、语言切换和文化相关的格式化问题。
