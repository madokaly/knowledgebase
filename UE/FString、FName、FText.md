# **UE5 中 FString、FName、FText 详解及底层原理**

在 UE（Unreal Engine）中，`FString`、`FName`、`FText` 是三种最核心的字符串类型。

它们虽然都可以表示字符串，但底层的数据存储结构、内存管理方式、比较效率、设计目的和使用场景存在很大的区别。

尤其是在大型动作类游戏中，技能系统、GAS、角色属性、资源管理、UI 系统、数据配置等模块都会大量使用这三种类型。

# **一、三种字符串类型的核心区别**

|对比项|FString|FName|FText|
|---|---|---|---|
|中文含义|普通字符串|名称标识符|本地化文本|
|底层结构|`TArray<TCHAR>`|全局名称池 + ID + 编号|共享文本数据 + 文本历史|
|主要设计目的|字符串处理|高效标识和查找|文本显示与国际化|
|内容修改|支持|不直接修改名称池内容|通常通过重新构造实现|
|比较方式|字符内容比较|ID 和编号比较|文本内容或身份比较|
|比较效率|与字符串长度有关|极高，通常 O(1)|取决于比较方式|
|大小写敏感|可指定，`==` 默认不敏感|默认不敏感|取决于比较方式|
|内存复用|普通情况下不共享字符数组|相同名称共享存储|支持共享文本数据|
|本地化支持|不支持完整本地化机制|不支持|支持|
|字符串拼接|方便|不适合|推荐使用 Format|
|常见用途|日志、路径、字符串处理|骨骼名、技能ID、资源标识|UI、角色名称、技能描述|

可以简单理解为：

- **FString：用于处理字符串。**
- **FName：用于标识和查找对象。**
- **FText：用于向玩家展示文本。**

<img width="736" height="1050" alt="image" src="https://github.com/user-attachments/assets/2e6dcb8e-8b3e-40e9-8d3e-35bd7cb454c1" />

以下以 UE5 的常见源码实现为基础进行讲解。不同 UE5 小版本、编译宏和平台可能会影响具体成员布局，但核心设计原理基本一致。

# **二、FString 详解**

## **2.1 FString 是什么？**

`FString` 是 UE 中支持动态修改的字符串类型，类似于 C++ 标准库中的 `std::string` 和 `std::wstring`。

它具有自己的字符存储空间，支持字符串的拼接、查找、替换、截取、格式化等操作。

```
FString Str = TEXT("Attack");

// 字符串拼接
Str += TEXT("_01");

// 字符串替换
Str = Str.Replace(TEXT("Attack"), TEXT("Skill"));

// 输出：Skill_01
UE_LOG(LogTemp, Log, TEXT("%s"), *Str);
```

## **2.2 FString 的底层数据结构**

FString 底层基于 `TArray<TCHAR>` 实现。

简化后的源码结构如下：

```
class FString
{
private:

    // 动态数组，用于存储字符
    TArray<TCHAR> Data;

public:

    // 获取字符串长度，不包含末尾的 '\0'
    int32 Len() const;

    // 获取底层字符指针
    const TCHAR* operator*() const;

    // 获取字符数组
    TArray<TCHAR>& GetCharArray();
};
```

而 `TArray` 的结构又可以简化为：

```
template<typename T>
class TArray
{
private:

    T* Data;       // 指向实际的数据内存
    int32 Num;     // 当前元素数量
    int32 Max;     // 当前分配的容量
};
```

实际的 TArray 还包含分配器等设计，这里省略无关部分。

例如：

```
FString Str = TEXT("Hello");
```

<img width="738" height="474" alt="image" src="https://github.com/user-attachments/assets/e51cd223-abc6-4617-8f4e-ccccf1c1c934" />

这里需要区分三个概念：

|属性|示例值|含义|
|---|---|---|
|`Len()`|5|字符串长度，不包含结束符|
|`Data.Num()`|6|数组元素数量，包含结束符|
|`Data.Max()`|≥6|当前分配的数组容量|

空字符串的底层数组也可能没有任何元素，因此不能认为所有 FString 的 `Num()` 都一定等于 `Len() + 1`。

`Len()` 的底层逻辑可以简化为：

```
int32 FString::Len() const
{
    // 非空数组需要排除末尾的 '\0'
    return Data.Num() > 0 ? Data.Num() - 1 : 0;
}
```

因此，**FString 获取字符串长度的时间复杂度为 O(1)**，不需要遍历整个字符串。

## **2.3 TCHAR 和 TEXT() 宏是什么？**

UE 中经常会看到：

```
FString Name = TEXT("Player");
```

而不是：

```
FString Name = "Player";
```

这是因为 UE 的 FString 使用的是 `TCHAR` 字符类型。

### **TCHAR**

`TCHAR` 是 UE 使用的平台原生字符类型。在常见的 Windows UE5 环境中，通常是 16 位字符编码单元。

```
char      // 通常占用 1 字节
TCHAR     // Windows UE5 中通常占用 2 字节
```

例如：

```
FString Str = TEXT("你好");
```

在 16 位 TCHAR 环境下，其字符数组大致为：

|数组下标|内容|Unicode|
|---|---|---|
|0|你|U+4F60|
|1|好|U+597D|
|2|`\0`|U+0000|

需要注意，`Len()` 返回的是编码单元数量，不一定等于玩家实际看到的字符数量。例如部分 Emoji 在 UTF-16 中需要两个编码单元。

### **TEXT() 宏**

`TEXT()` 的作用是将字符串字面量转换为适合 UE 原生字符类型的字面量。

在常见 Windows 环境中，可以近似理解为：

```
#define TEXT(x) L##x
```

因此：

```
TEXT("Hello")

// 可以近似理解为
L"Hello"
```

这属于编译期字面量处理，不是运行时字符串转换函数。

## **2.4 为什么 FString 输出时需要加 *？**

这是非常经典的 UE C++ 面试问题。

```
FString Name = TEXT("Player");

UE_LOG(LogTemp, Log, TEXT("%s"), *Name);
```

为什么是 `*Name`，而不是 `Name`？

因为 `%s` 需要的是字符指针，而 FString 本身是一个 C++ 对象。

FString 重载了 `operator*()`。

简化实现如下：

```
const TCHAR* FString::operator*() const
{
    // 如果存在字符数据，返回底层数组指针
    // 否则返回一个合法的空字符串指针
    return Data.Num() > 0
        ? Data.GetData()
        : TEXT("");
}
```

所以：

```
const TCHAR* Ptr = *Name;
```

得到的是指向 FString 内部字符数组的指针。

<img width="739" height="256" alt="image" src="https://github.com/user-attachments/assets/28387d08-4dda-445c-905f-4d6b8abc3991" />

这里的 `*` 并不是普通的指针解引用，而是调用 FString 重载的一元运算符。

另外，需要注意指针生命周期：

```
FString Name = TEXT("Player");

const TCHAR* Ptr = *Name;

// 如果发生扩容，旧的 Ptr 可能失效
Name += TEXT("_Character_001");

// 此时不能保证 Ptr 仍然有效
```

FString 销毁、重新分配内存或者发生某些修改时，之前获得的字符指针可能失效。

## **2.5 FString 的内存分配和扩容机制**

FString 的内存管理主要继承自 TArray。

```
FString Str = TEXT("ABC");

Str += TEXT("DEF");

Str += TEXT("GHI");
```

当字符串不断增长时：

1. 检查当前数组剩余容量。
2. 如果容量足够，直接追加字符。
3. 如果容量不足，申请更大的内存空间。
4. 必要时搬迁原有字符数据。
5. 更新数组指针、元素数量和容量。
6. 保证字符串以 `\0` 结尾。

<img width="736" height="478" alt="image" src="https://github.com/user-attachments/assets/9aba0564-c6b2-4524-b561-963968956bea" />

### **如何减少频繁扩容？**

可以提前调用 `Reserve()`。

```
FString Result;

// 提前预留字符空间
Result.Reserve(1024);

for (int32 i = 0; i < 100; ++i)
{
    Result += TEXT("Attack");
}
```

这样可以减少重复的内存分配和搬迁。

对于更加频繁的字符串构建操作，还可以使用 `TStringBuilder`。

```
TStringBuilder<256> Builder;

Builder.Append(TEXT("Player_"));
Builder.Append(TEXT("Attack_"));
Builder.Append(TEXT("001"));

FString Result(Builder.ToString());
```

`TStringBuilder` 可以利用内联缓冲区，在内容较小时避免额外的堆分配。

## **2.6 FString 的拷贝和移动**

### **拷贝构造：深拷贝**

```
FString A = TEXT("Attack");

FString B = A;

B += TEXT("_01");
```

此时：

```
A = "Attack"
B = "Attack_01"
```

两个字符串分别拥有自己的字符数据，修改 B 不会影响 A。

对于长度为 N 的字符串，普通拷贝通常需要 O(N) 的字符复制。

### **移动构造：转移内存所有权**

```
FString A = TEXT("Attack");

FString B = MoveTemp(A);
```

移动操作一般不需要重新复制所有字符，而是转移底层数组的所有权。

<img width="741" height="341" alt="image" src="https://github.com/user-attachments/assets/b75e5033-035c-46a3-bbdf-b7ff3ca03b05" />

移动操作对于普通 FString 通常为 O(1)。移动后的 A 仍是有效对象，但业务逻辑不应该依赖它保留原有内容。

所以在函数传参时，如果不需要修改或保存字符串，通常推荐：

```
void PrintName(const FString& Name)
{
    // 避免不必要的字符串拷贝
    UE_LOG(LogTemp, Log, TEXT("%s"), *Name);
}
```

## **2.7 FString 的比较原理**

```
FString A = TEXT("Attack");
FString B = TEXT("attack");

bool bSame = (A == B);

// true，FString 的 == 默认忽略大小写
```

如果需要区分大小写：

```
bool bSame = A.Equals(
    B,
    ESearchCase::CaseSensitive
);

// false
```

比较过程需要检查字符内容。

例如：

```
A: A t t a c k
B: A t t a c k
   ↓ ↓ ↓ ↓ ↓ ↓
   = = = = = =
```

如果两个字符串很长，而且前面的字符全部相同，就需要继续检查后续字符。

因此最坏时间复杂度为 O(N)。

这也是频繁使用 FString 作为技能 ID、骨骼名称、状态名称时，不如 FName 合适的原因之一。

## **2.8 FString 常用 API**

|API|作用|
|---|---|
|`Len()`|获取长度|
|`IsEmpty()`|判断是否为空|
|`Empty()`|清空字符串|
|`Reset()`|清空并尽量复用容量|
|`Reserve()`|预留内存|
|`Append()`|追加字符串|
|`Find()`|查找子字符串位置|
|`Contains()`|判断是否包含子字符串|
|`StartsWith()`|判断字符串开头|
|`EndsWith()`|判断字符串结尾|
|`Replace()`|替换并返回新字符串|
|`ReplaceInline()`|在原对象上替换|
|`Left()`|截取左侧字符串|
|`Right()`|截取右侧字符串|
|`Mid()`|截取指定位置字符串|
|`Split()`|分割字符串|
|`ParseIntoArray()`|将字符串分割为数组|
|`Printf()`|格式化字符串|
|`FromInt()` / `Itoa()`|整数转换为字符串|

例如：

```
FString Config = TEXT("Attack,100,1.5");

TArray<FString> Values;

// 根据逗号分割字符串
Config.ParseIntoArray(Values, TEXT(","));

if (Values.Num() == 3)
{
    FString SkillName = Values[0];

    // 字符串转换为整数
    int32 Damage = FCString::Atoi(*Values[1]);

    // 字符串转换为浮点数
    float Cooldown = FCString::Atof(*Values[2]);
}
```

# **三、FName 详解**

## **3.1 FName 是什么？**

FName 是 UE 中专门用于表示名称、标识符的轻量级类型。

它的设计核心是：

**String Interning（字符串驻留）：将相同名称集中存储，使用整数标识代替重复的字符串存储和比较。**

例如：

```
FName SkillName = TEXT("Attack");

FName BoneName = TEXT("hand_r");

FName SocketName = TEXT("WeaponSocket");

FName StateName = TEXT("Idle");
```

UE 中大量底层系统都使用 FName：

|系统|使用场景|
|---|---|
|UObject|对象名称|
|反射系统|函数名、属性名|
|骨骼系统|骨骼名称|
|动画系统|Montage Section 名称|
|Socket 系统|插槽名称|
|DataTable|数据表 RowName|
|GameplayTag|Tag 的底层名称标识|
|战斗系统|技能 ID、状态 ID|
|资源系统|资源名称、类型标识|
|Material|材质参数名称|

## **3.2 为什么需要 FName？**

假设游戏中存在 10000 个技能实例，其中很多技能拥有相同的名称：

```
FString SkillName = TEXT("NormalAttack");
```

如果每个实例都保存独立的 FString，那么通常需要为每个实例保存一份字符数据。

而使用：

```
FName SkillName = TEXT("NormalAttack");
```

名称池只需要保存可以复用的名称条目，每个 FName 实例只保存对应标识以及必要的编号信息。

<img width="736" height="636" alt="image" src="https://github.com/user-attachments/assets/327fb3f6-85ef-4ae8-b504-8ebeee796e49" />

## **3.3 FName 的底层数据结构**

UE5 中 FName 涉及以下几个核心类型：

|类型|中文解释|作用|
|---|---|---|
|`FName`|名称对象|保存名称标识与编号|
|`FNamePool`|全局名称池|统一管理名称的查找和存储|
|`FNameEntry`|名称条目|存储实际的名称字符|
|`FNameEntryId`|名称条目标识|用于定位名称条目|
|`FNameEntryAllocator`|名称条目分配器|管理名称池的内存|
|`FNamePoolShard`|名称池分片|负责部分名称的哈希查找|

典型 UE5 内联编号实现中，FName 的结构可以简化为：

```
class FName
{
private:

    // 用于名称比较的索引
    FNameEntryId ComparisonIndex;

#if WITH_CASE_PRESERVING_NAME

    // 用于保留原始大小写的显示索引
    FNameEntryId DisplayIndex;

#endif

    // 名称的数字后缀，采用内部编号形式
    uint32 Number;
};
```

不同 UE5 版本还可能通过 `UE_FNAME_OUTLINE_NUMBER` 将编号信息放入名称池条目，因此不能将上述结构当成所有版本的固定内存布局。

主要关注三个概念即可。

### **ComparisonIndex（比较索引）**

用于判断两个 FName 的基础名称是否相同。

例如：

```
FName A = TEXT("Attack");

FName B = TEXT("attack");

FName C = TEXT("Jump");
```

假设名称池分配的 ID 如下：

|FName|ComparisonIndex|
|---|---|
|Attack|100|
|attack|100|
|Jump|101|

由于 FName 默认忽略大小写：

```
A == B; // true

A == C; // false
```

### **DisplayIndex（显示索引）**

用于保留名称原始的大小写形式。

在启用了大小写保留的构建环境中：

|FName|ComparisonIndex|DisplayIndex|
|---|---|---|
|Attack|100|100|
|attack|100|102|
|ATTACK|100|103|

虽然显示索引不同，但比较索引相同，所以它们仍然相等。

```
FName A(TEXT("Attack"));
FName B(TEXT("ATTACK"));

bool bSame = (A == B); // true
```

而 `ToString()` 可以在支持大小写保留的配置中恢复各自的显示形式。

**大小写保留和大小写敏感是两个不同的概念。**

FName 可以保留大小写形式，但默认比较仍然忽略大小写。

### **Number（数字后缀编号）**

FName 还支持名称中的数字后缀。

例如：

```
FName A(TEXT("Enemy"));

FName B(TEXT("Enemy_0"));

FName C(TEXT("Enemy_1"));

FName D(TEXT("Enemy_2"));
```

典型内联编号实现可以将其表示为：

|FName|基础名称|ComparisonIndex|内部 Number|
|---|---|---|---|
|Enemy|Enemy|200|0|
|Enemy_0|Enemy|200|1|
|Enemy_1|Enemy|200|2|
|Enemy_2|Enemy|200|3|

内部编号之所以比显示编号大 1，是为了使用 0 表示没有数字后缀。

<img width="739" height="434" alt="image" src="https://github.com/user-attachments/assets/e3fec6a7-3785-4113-8df6-85b3f047ef4f" />

因此：

```
FName A(TEXT("Enemy_0"));

FName B(TEXT("Enemy_1"));

bool bSame = (A == B); // false
```

这对于 UObject 的名称管理非常有用。

需要注意，并非所有带下划线和数字的字符串都会被拆分，例如带多余前导零的后缀可能作为完整名称处理。

## **3.4 FNamePool（全局名称池）底层原理**

FName 最核心的部分就是全局名称池。

它不仅是一个字符串数组，而是由名称条目存储、哈希查找结构、分配器等共同组成的系统。

可以将其划分为两部分：

- **哈希查找系统：** 负责根据输入字符串找到对应的 FNameEntryId。
- **名称内存存储系统：** 负责根据 FNameEntryId 找到实际字符数据。

<img width="722" height="658" alt="image" src="https://github.com/user-attachments/assets/9aa2e744-2295-430a-9f4f-578b36088006" />

### **为什么要使用分块内存？**

假设名称池中存在几十万个名称。

如果每个名称都单独进行一次堆内存申请，会带来较高的分配成本和内存碎片。

UE 使用分块分配的方式管理名称条目，可以近似理解为：

```
class FNameEntryAllocator
{
private:

    // 已经分配的内存块
    uint8* Blocks[MaxBlocks];

    // 当前正在使用的内存块
    uint32 CurrentBlock;

    // 当前内存块中的字节偏移
    uint32 CurrentByteCursor;
};
```

申请新的名称条目时，如果当前内存块剩余空间足够，就继续在当前块中分配；否则申请新的块。

FNameEntryId 可以编码块编号和块内偏移。

```
FNameEntryId
    │
    ├── Block（块编号）
    │
    └── Offset（块内偏移）
```

<img width="738" height="397" alt="image" src="https://github.com/user-attachments/assets/2fd1d6fe-deb4-48ff-81cc-99aed4bbde67" />

实际名称条目通常还包含名称长度、字符宽度标记等信息，并采用紧凑的变长存储方式。

例如，纯 ASCII 名称可以使用较窄的字符形式存储，不必为每个名称都使用完整的 TCHAR 数组。

## **3.5 FName 的构造流程**

例如：

```
FName Name(TEXT("Attack_3"));
```

其底层过程可以简化为：

<img width="740" height="533" alt="image" src="https://github.com/user-attachments/assets/9f303e52-5d7a-4b33-9791-ea3d5ed3b458" />

简化的伪代码：

```
FName::FName(const TCHAR* InName)
{
    // 1. 分离基础名称与数字后缀
    ParseName(InName, BaseName, Number);

    // 2. 根据字符串计算哈希并查找名称池
    FNameEntryId Id = NamePool.Find(BaseName);

    // 3. 不存在则插入新的名称
    if (!Id.IsValid())
    {
        Id = NamePool.Store(BaseName);
    }

    // 4. 保存比较标识
    ComparisonIndex = Id;
}
```

以上是用于理解原理的伪代码，并不是可以直接替换 UE 源码的实现。

实际流程还包括哈希冲突处理、大小写保留、线程同步、名称条目编码等逻辑。

### **哈希冲突如何处理？**

假设两个不同的字符串产生了相同的哈希值：

```
Hash("Attack") == Hash("Jump");
```

这并不意味着两个 FName 就相等。

名称池查找时仍需要核对真实字符内容，确认是否为相同名称。

所以要注意：

**FNameEntryId 不等于字符串哈希值。**

哈希值用于定位和加速查找，而 FNameEntryId 用于标识已经确定的名称条目。

## **3.6 FName 为什么比较速度快？**

FName 比较时不需要重新计算字符串哈希，也通常不需要访问实际的字符内容。

简化实现：

```
bool FName::operator==(const FName& Other) const
{
    return ComparisonIndex == Other.ComparisonIndex
        && Number == Other.Number;
}
```

部分版本可以进一步将内部比较数据作为一个整数进行比较。

假设需要比较：

```
FName A(TEXT("Character_NormalAttack"));

FName B(TEXT("Character_NormalAttack"));
```

FString 与 FName 的比较过程如下：

<img width="740" height="554" alt="image" src="https://github.com/user-attachments/assets/e256a878-d09b-4f17-a25a-414a2656ca7d" />

但要特别注意：

**FName 的比较快，不代表 FString 转换为 FName 也没有开销。**

构造 FName 时仍然需要计算哈希、查找名称池、检查字符内容，必要时还需要分配内存。

## **3.7 FName 的性能优化**

下面这种写法很常见：

```
void AMyCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    // 每帧重新从字符串构造 FName
    FVector Position = GetMesh()->GetSocketLocation(
        FName(TEXT("WeaponSocket"))
    );
}
```

虽然不会每帧都向名称池添加相同的名称，但是每次构造仍可能产生哈希和查找开销。

推荐改为：

```
void AMyCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    // 只初始化一次
    static const FName WeaponSocketName(
        TEXT("WeaponSocket")
    );

    FVector Position = GetMesh()->GetSocketLocation(
        WeaponSocketName
    );
}
```

在骨骼查询、动画系统、战斗检测等高频调用场景中，这种优化尤其有意义。

## **3.8 FName 的内存是否会被 GC 回收？**

一般不会。

FName 本身不是 UObject，因此不参与 UObject 的 GC（Garbage Collection，垃圾回收）机制。

普通 FName 对象销毁后，它所使用的名称池条目通常仍然保留，并不会因为没有 FName 引用而立即删除。

这也是 FName 的一个潜在风险。

例如：

```
for (int32 i = 0; i < 1000000; ++i)
{
    FName TempName(
        *FGuid::NewGuid().ToString()
    );
}
```

这里生成了大量不同的 GUID，并将它们注册进全局名称池。

即使 TempName 被销毁，名称池仍可能持续增长。

因此，以下内容通常不应该大量转换为 FName：

- 玩家聊天内容。
- HTTP 返回的任意字符串。
- 随机生成的 GUID。
- 数量无限增长的动态文本。
- 每帧生成的调试信息。
- 未经校验的外部输入。

FName 适合数量相对可控、能够重复使用的名称标识。

## **3.9 FNAME_Add 和 FNAME_Find**

FName 支持不同的名称查找方式。

### **FNAME_Add**

默认行为：如果名称不存在，就添加到名称池。

```
FName Name(
    TEXT("NewSkill"),
    FNAME_Add
);
```

### **FNAME_Find**

只查找名称，不添加新的条目。

```
FName Name(
    TEXT("UnknownSkill"),
    FNAME_Find
);

if (Name.IsNone())
{
    // 没有找到有效的名称
}
```

如果只是检查某个名称是否已经注册，可以使用 `FNAME_Find`，从而避免不必要的名称池增长。

Epic Developer Community+1

但名称存在于全局名称池中，并不意味着它一定是一个合法的技能 ID，也不意味着对应资源一定存在。业务有效性仍然需要通过配置表或其他系统验证。

## **3.10 FName 能否直接进行网络同步和持久化？**

可以同步 FName，但不能直接将内部的 ComparisonIndex 当作跨进程的唯一 ID。

例如：

|名称|客户端内部 ID|服务器内部 ID|
|---|---|---|
|Attack|100|350|
|Jump|101|280|

不同进程的名称加载顺序可能不同，因此相同名称的内部 ID 可能不同。

错误做法：

```
// 不应该将进程内部名称标识直接作为网络协议ID
uint32 NetworkId =
    Name.GetComparisonIndex().ToUnstableInt();
```

正确做法是使用 UE 支持的 FName 序列化机制，或者使用双方约定好的稳定业务 ID。

例如：

```
UPROPERTY(Replicated)
FName CurrentSkillName;
```

通过 UE 的属性复制系统同步名称，而不是自行发送名称池内部索引。

对于高频战斗同步，也可以通过版本一致的技能配置，将技能映射成稳定的整数 ID，以减少网络数据量。

## **3.11 FName 常用 API**

|API|作用|
|---|---|
|`IsNone()`|判断是否为 None|
|`ToString()`|转换为 FString|
|`GetPlainNameString()`|获取不带数字后缀的基础名称|
|`GetComparisonIndex()`|获取比较索引|
|`GetDisplayIndex()`|获取显示索引|
|`GetNumber()`|获取内部编号|
|`Compare()`|按名称进行比较|
|`LexicalLess()`|按名称字典序比较|
|`GetTypeHash()`|获取用于哈希容器的哈希值|

常见空值：

```
FName Name = NAME_None;

if (Name.IsNone())
{
    // 当前没有设置有效名称
}
```

# **四、FText 详解**

## **4.1 FText 是什么？**

FText 是 UE 中专门用于处理国际化（Internationalization，I18N）和本地化（Localization，L10N）的文本类型。

它主要用于所有面向玩家显示的文本。

例如：

```
// 技能名称
FText SkillName = NSLOCTEXT(
    "Combat",
    "NormalAttack",
    "Normal Attack"
);

// 技能描述
FText SkillDescription = NSLOCTEXT(
    "Combat",
    "NormalAttackDesc",
    "Deal physical damage to enemies."
);
```

常见使用场景：

|系统|使用场景|
|---|---|
|UMG|按钮、标题、提示信息|
|战斗系统|技能名称、技能描述|
|道具系统|道具名称、道具介绍|
|任务系统|任务名称、任务内容|
|剧情系统|对话、字幕|
|角色系统|角色显示名称|
|商城系统|商品介绍、货币显示|
|设置系统|菜单选项|

为什么这些内容不直接使用 FString？

因为 FString 只保存字符串本身，无法完整表达文本的本地化身份及生成方式。

而 FText 可以支持：

- 多语言翻译。
- 运行时语言切换。
- 不同语言的文本格式。
- 不同地区的数字、货币格式。
- 本地化资源的更新。
- 文本格式化与重建。

## **4.2 FString 与 FText 的本质区别**

假设游戏中有一个攻击按钮。

使用 FString：

```
FString ButtonName = TEXT("Attack");
```

使用 FText：

```
FText ButtonName = NSLOCTEXT(
    "UI",
    "AttackButton",
    "Attack"
);
```

两者虽然当前显示结果都是 Attack，但底层保存的信息不同。

<img width="737" height="401" alt="image" src="https://github.com/user-attachments/assets/e8bb3486-35cd-4d29-835b-0ee07f450a8a" />

FText 不仅关心字符串是什么，还关心这个文本是如何生成的，以及在不同文化环境下应该如何显示。

## **4.3 FText 的底层数据结构**

FText 涉及以下核心类型：

|类型|中文解释|作用|
|---|---|---|
|`FText`|文本对象|对外提供文本接口|
|`ITextData`|文本数据接口|管理内部文本数据|
|`FTextHistory`|文本生成历史|记录文本的来源和生成方式|
|`FTextLocalizationManager`|文本本地化管理器|管理本地化文本和显示数据|
|`FTextLocalizationResource`|本地化资源|保存翻译资源|
|`FInternationalization`|国际化管理器|管理当前语言和文化环境|
|`FTextSnapshot`|文本快照|辅助检测文本是否发生变化|

在不少 UE5 版本中，FText 的底层结构可以简化为：

```
class FText
{
private:

    // 指向共享的文本数据
    TSharedRef<ITextData, ESPMode::ThreadSafe> TextData;

    // 文本相关标志
    uint32 Flags;
};
```

不过需要注意版本差异：UE5.8 的官方 API 已经将 `TextData` 列为 `TRefCountPtr<ITextData>`，因此阅读不同版本源码时可能会看到不同的引用计数实现。核心思想仍然是共享内部文本数据，而不是每次复制完整字符串。

<img width="739" height="741" alt="image" src="https://github.com/user-attachments/assets/a3744924-011c-41b6-a34a-7f2d5d66048c" />

## **4.4 FText 的引用计数机制**

例如：

```
FText A = NSLOCTEXT(
    "Combat",
    "AttackName",
    "Attack"
);

FText B = A;

FText C = A;
```

FText 在进行拷贝时，通常共享底层文本数据，而不是分别复制一份字符串内容和文本历史。

<img width="737" height="327" alt="image" src="https://github.com/user-attachments/assets/dda535d5-e6fb-4432-ba34-afc655527aeb" />

当 B 被销毁时，对共享数据的引用计数相应减少。

当所有持有者释放引用后，如果没有其他引用，相关共享数据便可以被释放。

因此 FText 与 FString 相比，复制已有对象通常比较轻量。

需要注意两点：

1. FText 创建、格式化和本地化处理本身仍然可能产生较大的开销。
2. FText 的引用计数机制与 UObject 的 GC 是不同的机制。

## **4.5 FTextHistory（文本历史）**

这是 FText 底层最核心的设计之一。

FTextHistory 不仅记录某个文本当前显示的字符串，还记录这个文本是通过什么方式生成的。

为什么需要记录生成方式？

例如：

```
FText DamageText = FText::Format(
    NSLOCTEXT(
        "Combat",
        "DamageFormat",
        "Deal {0} damage"
    ),
    FText::AsNumber(100)
);
```

如果只保存最终结果：

```
Deal 100 damage
```

切换成中文时，引擎无法仅通过这个字符串可靠地知道原始模板是什么、100 是什么参数，以及参数应该放在哪里。

但 FTextHistory 可以保留模板和格式化参数。

```
原始模板：Deal {0} damage

格式化参数：
    参数0 = 100

生成结果：
    Deal 100 damage
```

切换成中文后，可以使用中文模板重新构建：

```
中文模板：造成 {0} 点伤害

格式化参数：
    参数0 = 100

生成结果：
    造成 100 点伤害
```

<img width="737" height="471" alt="image" src="https://github.com/user-attachments/assets/03a62094-830b-4909-a298-d527f978a0e5" />

### **常见的 FTextHistory 类型**

|类型|作用|
|---|---|
|`FTextHistory_Base`|基础文本及本地化身份|
|`FTextHistory_OrderedFormat`|按顺序进行文本格式化|
|`FTextHistory_NamedFormat`|根据参数名称格式化|
|`FTextHistory_AsNumber`|数字格式化|
|`FTextHistory_AsPercent`|百分比格式化|
|`FTextHistory_AsCurrency`|货币格式化|
|`FTextHistory_AsDate`|日期格式化|
|`FTextHistory_AsTime`|时间格式化|
|`FTextHistory_Transform`|文本转换|
|`FTextHistory_StringTableEntry`|引用字符串表中的文本|

具体内部类型和类名可能随引擎版本调整。

这就是 FText 与普通字符串最大的底层区别：

**FString 保存字符串结果，FText 还可以保存生成这个结果所需要的信息。**

## **4.6 FText 的本地化原理**

一个典型的可本地化文本具有三个重要信息。

```
FText Text = NSLOCTEXT(
    "Combat",         // Namespace
    "AttackName",     // Key
    "Normal Attack"   // Source String
);
```

### **Namespace（命名空间）**

用于对文本进行逻辑分类，避免不同模块发生名称冲突。

例如：

```
Combat
Inventory
Quest
MainMenu
Settings
```

### **Key（文本键）**

用于标识命名空间中的具体文本。

例如：

```
AttackName
AttackDescription
SkillCooldown
```

### **Source String（源文本）**

开发时提供的原始文本，可以作为翻译来源以及缺少翻译时的默认显示内容。

在本地化系统中，Namespace 和 Key 共同构成文本的本地化身份，源文本也用于辅助判断翻译是否已经过期。

<img width="737" height="338" alt="image" src="https://github.com/user-attachments/assets/d88ee168-7bee-48d5-985f-cb8bf5136fd9" />

这里并不是每个 FText 都保存了所有语言的字符串，而是由本地化资源及本地化管理器负责提供对应语言的数据。

### **UE 本地化资源生成流程**

<img width="676" height="887" alt="image" src="https://github.com/user-attachments/assets/a2e0562f-2d77-4bde-bc6e-cdb0fe0c42a0" />

常见的资源文件：

|文件|作用|
|---|---|
|`.manifest`|收集到的源文本及身份信息|
|`.archive`|对应语言的翻译档案|
|`.po`|用于导入、导出翻译|
|`.locres`|编译后的运行时本地化资源|
|`.locmeta`|本地化目标相关元数据|

## **4.7 运行时切换语言的底层原理**

例如：

```
#include "Internationalization/Internationalization.h"

// 设置语言和文化环境
FInternationalization::Get().SetCurrentCulture(
    TEXT("ja-JP")
);
```

对于支持本地化的 FText，底层过程可以简化为：

1. 修改当前 Culture（文化环境）。
2. 本地化管理器接收文化环境变化通知。
3. 加载目标语言的本地化资源。
4. 更新相关文本显示数据和文本修订版本。
5. 必要时根据 FTextHistory 重建文本。
6. Slate、UMG 等显示系统在检测变化后刷新文本。

UE 可以通过文本修订版本（Text Revision）及文本快照等机制，避免每帧无条件重新格式化全部文本。

需要注意，语言切换成功还依赖于对应翻译资源已经正确打包和加载。

## **4.8 LOCTEXT 与 NSLOCTEXT**

这是 UE C++ 创建可本地化文本的两种常见方式。

### **NSLOCTEXT**

每次显式指定 Namespace。

```
FText SkillName = NSLOCTEXT(
    "Combat",
    "AttackName",
    "Normal Attack"
);
```

参数：

```
NSLOCTEXT(
    Namespace,
    Key,
    SourceString
);
```

### **LOCTEXT**

通过 `LOCTEXT_NAMESPACE` 统一指定命名空间。

```
#define LOCTEXT_NAMESPACE "Combat"

FText SkillName =
    LOCTEXT("AttackName", "Normal Attack");

FText SkillDescription =
    LOCTEXT("AttackDesc", "Deal physical damage.");

FText DodgeName =
    LOCTEXT("DodgeName", "Dodge");

#undef LOCTEXT_NAMESPACE
```

这种方式适合同一 CPP 文件内存在多个相同命名空间的文本。

|对比|LOCTEXT|NSLOCTEXT|
|---|---|---|
|Namespace|通过宏定义|显式指定|
|参数数量|2|3|
|支持本地化|支持|支持|
|适用场景|同一模块多个文本|单独创建文本|

## **4.9 FText::FromString 是否支持本地化？**

这是一个非常容易答错的面试问题。

```
FString Str = TEXT("Attack");

FText Text = FText::FromString(Str);
```

虽然得到了 FText，但这个操作不会自动为普通字符串建立完整、稳定的本地化身份，也不会凭空生成其他语言的翻译。

它不能等价替代：

```
FText Text = NSLOCTEXT(
    "Combat",
    "AttackName",
    "Attack"
);
```

`FromString()` 在编辑器和非编辑器构建中的处理存在差异，例如编辑器内生成的文本在赋值给资产属性后仍可能进入后续本地化流程。

如果明确知道文本不需要翻译，例如玩家输入的昵称，推荐使用：

```
FString PlayerName = TEXT("Player_001");

FText DisplayName =
    FText::AsCultureInvariant(PlayerName);
```

`AsCultureInvariant` 表示该文本不随文化环境改变而被翻译。

Epic Developer Community+1

## **4.10 FText 为什么不推荐进行普通字符串拼接？**

假设需要显示技能伤害：

```
FText SkillName = NSLOCTEXT(
    "Combat",
    "AttackName",
    "Normal Attack"
);
```

不推荐：

```
FString Result =
    SkillName.ToString()
    + TEXT(" Damage: ")
    + FString::FromInt(100);

// 常用的整数转换接口是 FString::FromInt
// 或 FString::FromInt 所对应版本中的 FString::FromInt 实现

FText DisplayText = FText::FromString(Result);
```

问题在于：

- 文本转换为 FString 后丢失了原有文本身份及生成历史。
- 不同语言的语序可能不同。
- 拼接后的内容无法直接使用原来的翻译模板。
- 切换语言时难以自动重建。

推荐使用 `FText::Format()`。

```
FFormatNamedArguments Args;

// 设置格式化参数
Args.Add(TEXT("SkillName"), SkillName);

Args.Add(
    TEXT("Damage"),
    FText::AsNumber(100)
);

// 使用支持本地化的格式化模板
FText DisplayText = FText::Format(
    NSLOCTEXT(
        "Combat",
        "SkillDamageFormat",
        "{SkillName}: Deal {Damage} damage"
    ),
    Args
);
```

这样可以根据不同语言自由调整语序。

|语言|显示结果|
|---|---|
|中文|普通攻击：造成100点伤害|
|英文|Normal Attack: Deal 100 damage|
|日文|通常攻撃：100ダメージを与える|

## **4.11 FText 常用 API**

|API|作用|
|---|---|
|`FromString()`|FString 转为 FText|
|`FromName()`|FName 转为 FText|
|`ToString()`|获取当前显示字符串|
|`AsCultureInvariant()`|创建不参与翻译的文本|
|`Format()`|本地化文本格式化|
|`AsNumber()`|本地化数字格式化|
|`AsPercent()`|本地化百分比格式化|
|`AsCurrency()`|本地化货币格式化|
|`AsDate()`|日期格式化|
|`AsTime()`|时间格式化|
|`FromStringTable()`|从字符串表获取文本|
|`IsEmpty()`|判断文本是否为空|
|`EqualTo()`|按文本内容比较|
|`IdenticalTo()`|判断文本是否具有相同身份等内部特征|

例如：

```
// 数字格式化
FText Damage = FText::AsNumber(1000000);

// 百分比格式化：0.25 -> 25%
FText CritRate = FText::AsPercent(0.25f);

// 当前日期
FText Date = FText::AsDate(
    FDateTime::Now()
);
```

不同文化环境下，数字格式可能不同：

|地区|1234567.89 的显示|
|---|---|
|美国|1,234,567.89|
|德国|1.234.567,89|
|法国|1 234 567,89|
|日本|1,234,567.89|

FText 的本地化和国际化处理会利用 UE 的国际化系统，通常涉及 ICU（International Components for Unicode，Unicode 国际化组件）。

# **五、FString、FName、FText 的相互转换**

<img width="738" height="517" alt="image" src="https://github.com/user-attachments/assets/2a3cd622-9272-4aaa-b1f8-f9704925fbc5" />

## **5.1 FString 转 FName**

```
FString Str = TEXT("Attack");

FName Name(*Str);
```

底层会执行名称解析和名称池查找，必要时添加新条目。

## **5.2 FName 转 FString**

```
FName Name = TEXT("Attack");

FString Str = Name.ToString();
```

底层根据名称标识定位名称条目，再构建 FString，并处理数字后缀。

## **5.3 FString 转 FText**

```
FString Str = TEXT("Attack");

FText Text = FText::FromString(Str);
```

不会自动获得已有翻译。

## **5.4 FText 转 FString**

```
FText Text = NSLOCTEXT(
    "Combat",
    "AttackName",
    "Attack"
);

FString Str = Text.ToString();
```

获取的是当前显示字符串。

例如当前语言是中文，Str 可能为：

```
TEXT("攻击")
```

转换过程中会丢失 FText 的本地化身份和文本历史。

## **5.5 FName 转 FText**

```
FName Name = TEXT("Attack");

FText Text = FText::FromName(Name);
```

不会自动成为带有翻译资源的本地化文本。

## **5.6 FText 转 FName**

```
FName Name(*Text.ToString());
```

通常不推荐这样使用。

因为不同语言的 FText 可能生成不同的 FName。

```
中文：攻击
英文：Attack
日文：攻撃
```

如果将它们作为技能 ID，就会导致不同语言环境下的业务标识不一致。

**业务 ID 与玩家显示文本应该始终分离。**

# **六、三种字符串的内存与性能对比**

## **6.1 内存占用**

以常见 64 位 UE5 构建为例：

|类型|常见对象本身大小|额外内存|
|---|---|---|
|FString|16 字节|独立字符数组|
|FName|8 或 12 字节|全局名称池|
|FText|部分版本为 24 字节|共享文本数据、文本历史|

这些大小并非 UE 的固定 ABI，尤其 FName 和 FText 的成员布局可能随版本、平台、编译配置变化。

可以直接在自己的项目中验证：

```
UE_LOG(
    LogTemp,
    Log,
    TEXT("FString: %d"),
    static_cast<int32>(sizeof(FString))
);

UE_LOG(
    LogTemp,
    Log,
    TEXT("FName: %d"),
    static_cast<int32>(sizeof(FName))
);

UE_LOG(
    LogTemp,
    Log,
    TEXT("FText: %d"),
    static_cast<int32>(sizeof(FText))
);

UE_LOG(
    LogTemp,
    Log,
    TEXT("TCHAR: %d"),
    static_cast<int32>(sizeof(TCHAR))
);
```

注意：`sizeof()` 只统计对象本身的大小，不统计其指向的堆内存和共享内存。

## **6.2 大量重复字符串的内存对比**

下面以 FString 对象为 16 字节、FName 对象为 8 字节、TCHAR 为 2 字节作为演示条件。

<img width="736" height="619" alt="image" src="https://github.com/user-attachments/assets/d6a04a83-5f06-4354-84b8-dedb43bf8910" />

可以看到，对于大量重复名称，FName 的优势非常明显。

但是如果每个名称都完全不同，名称池本身也需要额外保存大量名称，此时内存优势会下降，甚至可能因为名称池长期保留而产生更高的累计成本。

## **6.3 时间复杂度对比**

假设字符串长度为 N。

|操作|FString|FName|FText|
|---|---|---|---|
|从字符串构造|O(N)|通常与 N 有关|与创建方式有关|
|普通拷贝|O(N)|O(1)|通常 O(1)|
|移动|通常 O(1)|O(1)|通常 O(1)|
|相等比较|最坏 O(N)|通常 O(1)|与比较方式有关|
|哈希计算|通常 O(N)|通常 O(1)|不适合作为普通标识键|
|获取长度|O(1)|依赖条目及后缀|依赖显示数据状态|
|字符串拼接|支持|需要转换|推荐 Format|
|本地化重建|不支持|不支持|支持|

性能优化时应该特别关注：

**FName 的优势主要在于重复使用、比较、复制及哈希查找，而不是首次构造。**

# **七、在 UE 战斗系统中的实际应用**

以一个类似鸣潮的动作游戏技能系统为例，合理的数据配置可以同时使用这三种字符串类型。

```
USTRUCT(BlueprintType)
struct FSkillConfig : public FTableRowBase
{
    GENERATED_BODY()

    // 技能唯一标识
    // 用于逻辑查找、配置索引
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    FName SkillId;

    // 技能显示名称
    // 支持多语言翻译
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    FText SkillName;

    // 技能描述
    // 支持多语言翻译
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    FText SkillDescription;

    // 策划备注，不需要参与本地化
    UPROPERTY(EditAnywhere)
    FString DeveloperNote;

    // Montage 中的动画段名称
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    FName MontageSection;

    // 武器碰撞检测插槽名称
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    FName WeaponSocket;

    // 技能伤害
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    float Damage = 100.0f;

    // 技能冷却时间
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    float Cooldown = 1.0f;

    // 技能动画资源，使用软引用避免强制加载
    UPROPERTY(EditAnywhere, BlueprintReadOnly)
    TSoftObjectPtr<UAnimMontage> SkillMontage;
};
```

对应的数据配置：

|字段|类型|示例|
|---|---|---|
|SkillId|FName|Character01_Attack01|
|SkillName|FText|普通攻击|
|SkillDescription|FText|对前方敌人造成物理伤害|
|DeveloperNote|FString|第一段普攻，支持闪避取消|
|MontageSection|FName|Attack_1|
|WeaponSocket|FName|WeaponTip|
|Damage|float|100|
|Cooldown|float|1.0|
|SkillMontage|TSoftObjectPtr|攻击动画资源|

## **7.1 技能查找为什么使用 FName？**

```
TMap<FName, FSkillConfig> SkillMap;
```

获取技能：

```
static const FName AttackId(
    TEXT("Character01_Attack01")
);

const FSkillConfig* Config =
    SkillMap.Find(AttackId);

if (Config)
{
    // 执行技能逻辑
}
```

TMap 底层需要执行哈希计算和键值比较。

使用 FString：

```
字符串内容
    ↓
计算字符串哈希
    ↓
定位哈希桶
    ↓
比较字符串内容
```

使用 FName：

```
名称标识
    ↓
计算固定大小标识的哈希
    ↓
定位哈希桶
    ↓
比较名称标识
```

因此，对于频繁进行技能查找的系统，FName 通常更加合适。

## **7.2 动画系统为什么使用 FName？**

```
static const FName AttackSection(
    TEXT("Attack_1")
);

AnimInstance->Montage_JumpToSection(
    AttackSection,
    AttackMontage
);
```

动画系统中存在大量名称标识：

- 骨骼名称。
- Socket 名称。
- Montage Section 名称。
- 动画曲线名称。
- 动画相关状态和参数名称。

这些名称数量相对固定，且需要频繁进行查找和比较，因此非常适合使用 FName。

## **7.3 GAS 为什么大量使用 FName？**

GameplayTag 的核心名称成员就是 FName。

可以近似理解为：

```
struct FGameplayTag
{
private:

    FName TagName;
};
```

例如：

```
State.Combat.Attacking

State.Combat.Dodging

State.Combat.Stunned

Ability.Character.NormalAttack

Event.Combat.Hit
```

FName 提供高效的基础名称存储，而 GameplayTag 系统进一步提供：

- 标签注册与合法性管理。
- 层级关系。
- 父标签匹配。
- 标签容器。
- 标签查询。
- 网络复制相关优化。

不过，GameplayTag 的父子关系匹配并不是单纯依靠 FName 的相等比较，而是依靠 GameplayTag 系统自己的层级管理机制。

## **7.4 UI 为什么使用 FText？**

```
void USkillWidget::UpdateSkill(
    const FSkillConfig& Config
)
{
    // 更新技能名称
    SkillNameTextBlock->SetText(
        Config.SkillName
    );

    // 更新技能描述
    SkillDescTextBlock->SetText(
        Config.SkillDescription
    );

    // 更新冷却显示
    CooldownTextBlock->SetText(
        FText::AsNumber(Config.Cooldown)
    );
}
```

UI 系统不关心技能内部 ID，而只关心玩家应该看到什么内容。

<img width="744" height="290" alt="image" src="https://github.com/user-attachments/assets/c8b6bb15-0c79-4102-8532-90ee0b62e609" />

# **八、常见性能问题及优化方案**

|错误用法|推荐做法|
|---|---|
|每帧从字面量构造相同 FName|缓存为 `static const FName`|
|使用 FString 作为高频技能 ID|使用 FName 或稳定整数 ID|
|将大量随机字符串转换为 FName|保留 FString 或使用 FGuid|
|UI 文本全部使用 FString|使用 FText|
|UI 文本通过 FString 拼接|使用 FText::Format|
|每帧重新格式化相同 FText|数据变化时再更新|
|大量 FString 逐次拼接|Reserve 或 TStringBuilder|
|不必要的 FString 按值传参|使用 const FString&|
|长期保存 FString 内部字符指针|保证生命周期和内存稳定性|
|直接同步 FName 内部索引|使用正式序列化机制|

例如，血量 UI 不推荐每帧无条件生成新的文本。

```
void UHealthWidget::NativeTick(
    const FGeometry& MyGeometry,
    float DeltaTime
)
{
    Super::NativeTick(MyGeometry, DeltaTime);

    // 每帧生成文本，可能产生不必要的开销
    HealthText->SetText(
        FText::AsNumber(CurrentHealth)
    );
}
```

推荐使用事件驱动方式。

```
void UHealthWidget::OnHealthChanged(
    float NewHealth
)
{
    // 只有血量发生变化时才更新文本
    HealthText->SetText(
        FText::AsNumber(NewHealth)
    );
}
```

在大量角色血条、伤害数字、技能冷却 UI 等场景下，可以减少不必要的文本构建及 UI 更新开销。

# **九、FString、FName、FText 高频面试题**

## **面试题1：三者有什么区别？**

**参考答案：**

FString 是基于 TArray 的可修改字符串，拥有自己的字符内存，适合字符串处理。

FName 使用全局名称池，通过名称标识和编号表示字符串，适合频繁查找和比较的名称标识。

FText 是支持国际化与本地化的文本类型，通过共享文本数据和文本历史保存文本身份、生成方式等信息，适合面向玩家显示的文本。

## **面试题2：为什么 FName 比 FString 比较速度快？**

FString 需要比较实际字符内容，最坏时间复杂度为 O(N)。

FName 在构造时已经通过名称池确定了唯一的比较标识，因此比较时只需要比较固定大小的名称标识及编号，通常为 O(1)。

## **面试题3：FName 是不是直接存储字符串的哈希值？**

不是。

FName 保存的是名称池条目标识等数据。

哈希值主要用于名称池的查找过程，哈希冲突时还需要核对真实字符串内容。

不能将字符串哈希值与 FNameEntryId 混为一谈。

## **面试题4：FName 的构造和比较都是 O(1) 吗？**

不是。

FName 的比较通常是 O(1)，但构造时可能需要执行字符串解析、哈希计算、名称查找、内存分配等操作，其开销与名称长度和名称池状态有关。

因此应该避免在高频逻辑中反复从字符串构造相同的 FName。

## **面试题5：FName 区分大小写吗？**

默认比较不区分大小写。

```
FName A(TEXT("Attack"));
FName B(TEXT("ATTACK"));

A == B; // true
```

但在支持大小写保留的构建中，FName 可以通过 DisplayIndex 保留显示形式。

## **面试题6：FName 为什么需要 Number？**

为了表示带数字后缀的不同名称，同时复用基础名称数据。

例如：

```
Enemy_0
Enemy_1
Enemy_2
```

可以复用基础名称 Enemy，通过不同的编号区分不同对象。

## **面试题7：FName 销毁后，名称池内存会立即释放吗？**

不会。

名称池条目通常具有进程生命周期，不会随着单个 FName 对象销毁而立即释放。

因此持续创建大量不重复的 FName 可能导致名称池内存不断增长。

## **面试题8：FString 为什么要使用 * 才能输出？**

因为 FString 重载了 `operator*()`，返回内部字符数组的 `const TCHAR*` 指针。

而 UE_LOG 的 `%s` 需要的是字符指针，不是 FString 对象。

```
UE_LOG(LogTemp, Log, TEXT("%s"), *Str);
```

## **面试题9：FString 的 Len() 为什么是 O(1)？**

FString 底层通过 TArray 保存字符数据，TArray 本身记录元素数量。

只需要获取元素数量并排除末尾的 `\0`，无需遍历字符串。

这与普通 C 字符串调用 `strlen()` 的方式不同。

## **面试题10：FString 拷贝是深拷贝还是浅拷贝？**

普通拷贝是深拷贝。

复制后的 FString 拥有独立的字符内存。

如果使用移动构造，则通常直接转移底层内存所有权，避免重复复制字符。

## **面试题11：FText 为什么支持运行时切换语言？**

因为 FText 不仅保存当前显示字符串，还可以保存本地化身份、文本生成历史、格式化参数等信息。

语言切换时，本地化管理器可以更新显示数据，必要时通过 FTextHistory 重建文本。

## **面试题12：FText::FromString 和 LOCTEXT 有什么区别？**

`FromString()` 主要用于将已有字符串包装成 FText，不会自动建立完整的本地化身份。

`LOCTEXT()` 则能够提供稳定的文本 Key、Namespace 和源文本，支持 UE 的本地化文本收集与翻译流程。

## **面试题13：FText 转 FString 会丢失什么信息？**

会丢失原本的本地化身份、文本历史、格式化生成信息等。

转换结果主要是当前显示字符串。

再次将这个 FString 转换为 FText，并不能自动恢复原始本地化信息。

## **面试题14：FName 的内部索引可以直接用于网络同步吗？**

不可以直接作为稳定网络 ID。

因为不同进程可能具有不同的名称池和加载顺序。

应当使用 UE 的名称序列化机制，或者通过统一版本配置生成稳定的业务 ID。

## **面试题15：为什么 DataTable 的 RowName 使用 FName？**

因为 RowName 本质上是数据行的唯一名称标识，需要频繁进行哈希查找和比较。

FName 具有较低的复制成本和比较成本，并且可以复用全局名称池，所以适合用作 DataTable 的行索引。

# **十、推荐阅读的 UE 源码**

如果想进一步深入引擎底层，可以重点阅读以下文件。

|源码文件|重点内容|
|---|---|
|`Containers/UnrealString.h`|FString 接口与相关定义|
|`Containers/UnrealString.h.inl`|较新版本的字符串实现|
|`Containers/Array.h`|TArray 内存管理、扩容机制|
|`UObject/NameTypes.h`|FName、FNameEntryId、FNameEntry|
|`Private/UObject/UnrealNames.cpp`|FNamePool、哈希查找、名称分配|
|`Internationalization/Text.h`|FText 数据结构与接口|
|`Internationalization/ITextData.h`|FText 共享文本数据|
|`Private/Internationalization/Text.cpp`|FText 实现|
|`Private/Internationalization/TextHistory.h`|文本历史|
|`Internationalization/TextLocalizationManager.h`|本地化管理器|
|`Internationalization/Internationalization.h`|国际化管理|


本文中的内部结构、构造过程和内存分配器均以理解核心原理为目的进行了简化，并非针对某个 UE 版本逐行复现的源码。具体成员布局建议以项目实际使用的引擎源码和 `sizeof()` 测量结果为准。

# **十一、核心知识点总结**

## **FString**

**动态数组 + 独立字符内存**

核心：TArray、深拷贝、移动语义、扩容、字符处理。

适合字符串操作、日志、路径和外部数据解析。

## **FName**

**全局名称池 + 字符串驻留 + 整数标识**

核心：FNamePool、哈希查找、分块分配、ComparisonIndex、Number。

适合技能 ID、骨骼名称、动画名称和配置表索引。

## **FText**

**共享文本数据 + 文本历史 + 本地化系统**

核心：ITextData、引用计数、FTextHistory、Namespace、Key、LocalizationManager。

适合 UI、技能描述、任务文本、剧情对话和多语言显示。

最终在商业 UE 游戏项目中，可以遵循三个选择原则：

- **需要处理字符串内容，使用 FString。**
- **需要标识、比较、查找某个对象，使用 FName。**
- **需要向玩家显示文本，使用 FText。**

这三种类型并不存在绝对的性能优劣，它们分别针对字符串处理、名称标识和本地化文本三个不同的问题进行了专门的底层设计。
