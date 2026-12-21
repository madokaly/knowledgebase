# UE5 类默认对象（CDO）详解

CDO（Class Default Object，类默认对象）是 UE5 UObject 对象系统中非常核心的机制，涉及**对象创建、C++ 构造函数、蓝图继承、属性初始化、序列化、资源加载、垃圾回收以及 GAS 技能系统**。

对于 UE5 游戏客户端开发，尤其是中高级岗位面试，CDO 是一个非常值得深入理解的知识点。

本文结合 UE5 底层实现和动作游戏开发场景进行讲解。

---

# 一、什么是 CDO？

## 1.1 基本概念

**CDO 是 UE 为每一个 UClass 维护的一个特殊 UObject 实例，用于保存该类的默认属性值，并作为对象初始化和差量序列化的重要依据。**

例如，我们定义一个角色类。

```cpp
UCLASS()
class AHeroCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    AHeroCharacter();

    // 最大生命值
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float MaxHP;

    // 攻击力
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float Attack;

    // 防御力
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float Defense;
};
```

构造函数中设置默认属性。

```cpp
AHeroCharacter::AHeroCharacter()
{
    MaxHP = 1000.0f;
    Attack = 100.0f;
    Defense = 50.0f;
}
```

UE 会为 `AHeroCharacter` 创建一个特殊对象，名称通常为：

```cpp
Default__HeroCharacter
```

这个对象就是 CDO。

它保存着该类的默认属性。

| 属性 | CDO 默认值 |
|---|---:|
| MaxHP | 1000 |
| Attack | 100 |
| Defense | 50 |

当我们创建多个角色实例时，在没有其他覆盖的情况下，这些实例会获得相同的初始属性值。

```mermaid
flowchart TD
    A["AHeroCharacter 的 UClass"]
    B["CDO<br/>Default__HeroCharacter<br/>生命值 1000<br/>攻击力 100<br/>防御力 50"]

    C["角色实例 A<br/>生命值 1000<br/>攻击力 100"]
    D["角色实例 B<br/>生命值 1000<br/>攻击力 100"]
    E["角色实例 C<br/>生命值 1000<br/>攻击力 100"]

    A -->|持有| B
    B -->|提供默认值| C
    B -->|提供默认值| D
    B -->|提供默认值| E

    style B fill:#ffe3a3,stroke:#c58a22,color:#222
    style C fill:#d6edff,stroke:#3985be,color:#222
    style D fill:#d6edff,stroke:#3985be,color:#222
    style E fill:#d6edff,stroke:#3985be,color:#222
```

每个实例都拥有自己独立的属性存储空间。

例如：

```cpp
HeroA->MaxHP = 2000.0f;
```

结果为：

| 对象 | MaxHP |
|---|---:|
| CDO | 1000 |
| HeroA | 2000 |
| HeroB | 1000 |
| HeroC | 1000 |

修改普通实例的属性，不会改变 CDO 的属性。

Epic 官方也将 CDO 定义为每个 UClass 维护的默认模板对象，通常应当将其视为只读对象。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/objects-in-unreal-engine?utm_source=chatgpt.com)

---

## 1.2 CDO 有哪些特点？

| 特点 | 说明 |
|---|---|
| 唯一性 | 正常情况下，每个有效的 UClass 对应一个 CDO |
| 真实对象 | CDO 是真实存在于内存中的 UObject 实例 |
| 默认属性 | 保存当前类的默认属性值 |
| 支持继承 | 父类和子类拥有各自的 CDO |
| 支持蓝图 | 蓝图生成类也有自己的 CDO |
| 可以访问 | 可以通过 GetDefaultObject 等接口获取 |
| 通常只读 | 游戏运行过程中一般不应修改 |
| 生命周期长 | 通常跟随对应 UClass 存在 |
| 不参与正常游戏逻辑 | Actor 的 CDO 不会像场景 Actor 一样执行正常游戏生命周期 |

注意，编辑器中重新编译蓝图、类重实例化等操作可能重新生成 CDO，因此不能假设它的内存地址永远不变。

---

# 二、UClass、CDO、UObject 实例的关系

这是理解 CDO 最重要的部分。

## 2.1 三者的区别

| 对象 | 中文含义 | 作用 |
|---|---|---|
| UClass | 类对象 | 描述一个类的类型、属性、函数和继承关系 |
| CDO | 类默认对象 | 保存这个类的默认属性值 |
| UObject Instance | 普通对象实例 | 保存具体对象的运行时数据 |

假设存在一个武器类。

```cpp
UCLASS()
class AWeapon : public AActor
{
    GENERATED_BODY()

public:

    UPROPERTY(EditAnywhere)
    float Damage = 100.0f;

    UPROPERTY(EditAnywhere)
    float AttackRange = 200.0f;
};
```

### UClass 保存什么？

它负责描述：

- 类名是 AWeapon。
- 父类是 AActor。
- 存在 Damage 属性。
- Damage 的类型是 float。
- Damage 在对象内存中的偏移量。
- 存在哪些反射函数。
- 类的构造函数入口。
- 对应的 CDO 在哪里。

### CDO 保存什么？

它保存：

```cpp
Damage = 100.0f;
AttackRange = 200.0f;
```

### 普通实例保存什么？

例如玩家手中的一把强化武器。

```cpp
Damage = 350.0f;
AttackRange = 250.0f;
```

## 2.2 内存关系示意图

```mermaid
flowchart TD
    A["UClass<br/>描述 AWeapon 类型"]

    B["CDO<br/>Default__Weapon<br/>Damage = 100"]

    C["Weapon_0<br/>Damage = 150"]

    D["Weapon_1<br/>Damage = 350"]

    E["Weapon_2<br/>Damage = 500"]

    A -->|ClassDefaultObject| B

    B -.->|GetClass| A
    C -->|GetClass| A
    D -->|GetClass| A
    E -->|GetClass| A

    style A fill:#d9d2ff,stroke:#765ac4,color:#222
    style B fill:#ffe3a3,stroke:#c58a22,color:#222
    style C fill:#d6edff,stroke:#3985be,color:#222
    style D fill:#d6edff,stroke:#3985be,color:#222
    style E fill:#d6edff,stroke:#3985be,color:#222
```

可以理解为：

- **UClass 决定对象拥有哪些属性。**
- **CDO 决定这些属性默认是多少。**
- **普通实例决定这些属性当前是多少。**

---

# 三、CDO 的底层数据结构

## 3.1 UClass 中如何保存 CDO？

相关源码位置：

```cpp
Engine/Source/Runtime/CoreUObject/Public/UObject/Class.h
```

`UClass` 的核心结构可以简化为：

```cpp
// 教学简化，省略大量引擎实现

class UClass : public UStruct
{
public:

    // 类构造函数入口
    ClassConstructorType ClassConstructor;

    // 类默认对象
    TObjectPtr<UObject> ClassDefaultObject;

    // 类标记
    EClassFlags ClassFlags;

    // 获取默认对象
    UObject* GetDefaultObject(
        bool bCreateIfNeeded = true
    ) const;

protected:

    // 创建默认对象
    virtual UObject* CreateDefaultObject();
};
```

其中最关键的成员变量是：

```cpp
TObjectPtr<UObject> ClassDefaultObject;
```

该变量保存当前类对应的 CDO。

Epic 官方源码 API 文档中也明确标注了这个成员的两个主要用途。

- Object Initialization，对象初始化。
- Delta Serialization，差量序列化。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/UClass?utm_source=chatgpt.com)

---

## 3.2 GetDefaultObject 的底层原理

我们通常通过下面的方式获取 CDO。

```cpp
AWeapon* WeaponCDO =
    AWeapon::StaticClass()->GetDefaultObject<AWeapon>();
```

其核心逻辑可以简化为：

```cpp
// 教学伪代码

UObject* UClass::GetDefaultObject(
    bool bCreateIfNeeded
) const
{
    // 如果当前类还没有创建 CDO
    if (ClassDefaultObject == nullptr
        && bCreateIfNeeded)
    {
        // 创建当前类的默认对象
        const_cast<UClass*>(this)->CreateDefaultObject();
    }

    // 返回已经存在的 CDO
    return ClassDefaultObject;
}
```

这意味着：

```cpp
const AWeapon* A =
    GetDefault<AWeapon>();

const AWeapon* B =
    GetDefault<AWeapon>();

const AWeapon* C =
    GetDefault<AWeapon>();
```

正常情况下：

```cpp
A == B;  // true
B == C;  // true
A == C;  // true
```

重复获取 CDO 并不会反复创建新的默认对象。

还可以传入 `false`。

```cpp
UObject* CDO =
    AWeapon::StaticClass()->GetDefaultObject(false);
```

如果 CDO 尚未创建，该调用允许返回空指针，避免主动触发创建。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/UObject/UClass/GetDefaultObject/2?application_version=5.5\&utm_source=chatgpt.com)

---

# 四、CDO 是什么时候创建的？

## 4.1 CDO 的创建时机

通常分为以下几种情况。

| 类的类型 | 常见创建时机 |
|---|---|
| 引擎原生 C++ 类 | 引擎启动、类注册和初始化阶段 |
| 游戏模块 C++ 类 | 游戏模块加载及类初始化阶段 |
| 蓝图生成类 | 蓝图类加载、编译阶段 |
| 尚未初始化默认对象的类 | 首次需要默认对象时 |
| 重新编译的蓝图类 | 编译、重实例化过程中可能重新生成 |

所以，即使你没有在场景中放置任何角色，也可能看到角色构造函数已经执行。

例如：

```cpp
AHeroCharacter::AHeroCharacter()
{
    UE_LOG(
        LogTemp,
        Warning,
        TEXT("角色构造函数执行")
    );
}
```

启动编辑器时，可能就会打印日志。

其中一个常见原因就是引擎正在创建 CDO。

---

## 4.2 CDO 创建流程

主要涉及以下函数。

```cpp
UClass::GetDefaultObject()

UClass::CreateDefaultObject()

StaticAllocateObject()

UClass::ClassConstructor

FObjectInitializer
```

对应源码主要集中在：

```cpp
CoreUObject/Private/UObject/Class.cpp

CoreUObject/Private/UObject/UObjectGlobals.cpp
```

下面是原生类 CDO 创建的核心流程，省略了加载器、蓝图延迟初始化等特殊分支。

```mermaid
flowchart TD
    A["注册或加载 UClass"]
    B["GetDefaultObject"]
    C{"CDO 是否存在"}
    D["返回已有 CDO"]
    E["CreateDefaultObject"]
    F["确保父类 CDO 已准备好"]
    G["StaticAllocateObject<br/>分配对象内存"]
    H["设置 CDO 相关标记"]
    I["调用 C++ 构造函数"]
    J["FObjectInitializer<br/>完成属性初始化"]
    K["PostCDOContruct 等后续处理"]
    L["返回 CDO"]

    A --> B --> C
    C -->|存在| D
    C -->|不存在| E
    E --> F --> G --> H --> I --> J --> K --> L

    style C fill:#ffe3a3,stroke:#c58a22,color:#222
    style I fill:#d6edff,stroke:#3985be,color:#222
    style J fill:#d6edff,stroke:#3985be,color:#222
```

其中后续处理涉及 `PostCDOContruct()` 这一引擎接口，具体调用细节会随 UE5 版本和类类型有所不同。

---

## 4.3 CreateDefaultObject 底层逻辑

下面通过伪代码理解核心原理。

```cpp
// 教学伪代码，省略引擎内部特殊处理

UObject* UClass::CreateDefaultObject()
{
    // 已经存在则直接返回
    if (ClassDefaultObject)
    {
        return ClassDefaultObject;
    }

    // 获取父类
    UClass* ParentClass = GetSuperClass();

    UObject* ParentCDO = nullptr;

    if (ParentClass)
    {
        // 确保父类默认对象已经创建
        ParentCDO = ParentClass->GetDefaultObject();
    }

    // 分配当前类默认对象的内存
    ClassDefaultObject = StaticAllocateObject(
        this,
        GetOuter(),
        NAME_None,
        RF_Public |
        RF_ClassDefaultObject |
        RF_ArchetypeObject
        // 省略其他参数
    );

    // 创建对象初始化器
    FObjectInitializer Initializer(
        ClassDefaultObject,
        ParentCDO
        // 省略初始化选项
    );

    // 调用该类的构造函数入口
    ClassConstructor(Initializer);

    // 初始化器随后完成属性等初始化工作

    return ClassDefaultObject;
}
```

这里有三个重点。

1. 父类 CDO 通常需要先准备好。
2. CDO 拥有特殊的 UObject 标记。
3. CDO 也需要执行 C++ 构造函数。

---

# 五、CDO 和普通对象的构造函数有什么关系？

**这是面试中非常容易回答错误的地方。**

## 5.1 普通实例会执行构造函数吗？

会。

很多人对 CDO 存在一个误解，认为构造函数只在创建 CDO 时执行一次，以后创建对象都是直接复制 CDO。

实际上，正常创建 UObject 实例时，同样会调用对应的 C++ 构造函数。

例如：

```cpp
AHeroCharacter::AHeroCharacter()
{
    UE_LOG(
        LogTemp,
        Warning,
        TEXT("构造对象：%s"),
        *GetName()
    );
}
```

创建两个角色。

```cpp
AHeroCharacter* HeroA =
    GetWorld()->SpawnActor<AHeroCharacter>();

AHeroCharacter* HeroB =
    GetWorld()->SpawnActor<AHeroCharacter>();
```

可能得到类似日志：

```text
构造对象：Default__HeroCharacter
构造对象：HeroCharacter_0
构造对象：HeroCharacter_1
```

实际日志次数还会受到编辑器预览、加载和重实例化等影响。

Epic 对 `StaticConstructObject_Internal` 的说明也明确指出了它会调用类构造函数并处理组件实例化。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/StaticConstructObject_Internal?lang=en-US\&utm_source=chatgpt.com)

---

## 5.2 普通对象创建的底层流程

对于普通 UObject：

```cpp
UMyObject* Obj = NewObject<UMyObject>(this);
```

核心调用关系如下。

```mermaid
flowchart TD
    A["NewObject"]
    B["StaticConstructObject_Internal"]
    C["StaticAllocateObject"]
    D["分配并初始化内存"]
    E["调用 ClassConstructor"]
    F["执行 C++ 构造函数"]
    G["FObjectInitializer 完成构造后初始化"]
    H["InitProperties<br/>按需应用模板属性"]
    I["处理子对象及引用"]
    J["PostInitProperties"]
    K["返回对象"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K

    style F fill:#ffe3a3,stroke:#c58a22,color:#222
    style H fill:#d6edff,stroke:#3985be,color:#222
    style J fill:#d4f2db,stroke:#41935b,color:#222
```

其中需要重点理解的是：

```cpp
FObjectInitializer
```

它的职责之一，就是在真正的 C++ 构造函数执行后完成 UObject 的属性初始化。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/FObjectInitializer?utm_source=chatgpt.com)

因此，一个对象的最终初始属性值，可能与其 C++ 构造函数刚执行完成时的值不同。

---

## 5.3 为什么构造函数已经赋值，还需要 CDO？

假设 C++ 父类定义如下。

```cpp
AHeroCharacter::AHeroCharacter()
{
    MaxHP = 1000.0f;
    Attack = 100.0f;
}
```

然后策划基于这个 C++ 类创建了蓝图：

```cpp
BP_FireHero
```

在蓝图中修改：

```cpp
MaxHP = 2000.0f;
Attack = 300.0f;
```

现在通过蓝图类生成角色。

```cpp
AHeroCharacter* Hero =
    GetWorld()->SpawnActor<AHeroCharacter>(
        FireHeroClass
    );
```

角色的 C++ 构造函数依然会执行。

但是最终属性应该是：

```cpp
MaxHP = 2000.0f;
Attack = 300.0f;
```

其原因就是蓝图生成类拥有自己的 CDO，后续属性初始化会应用蓝图覆盖的默认值。

| 初始化阶段 | MaxHP | Attack |
|---|---:|---:|
| UObject 内存初始清零 | 0 | 0 |
| 执行 C++ 构造函数 | 1000 | 100 |
| 应用蓝图默认属性 | 2000 | 300 |
| 进入正常游戏逻辑 | 2000 | 300 |

以上假设没有其他初始化逻辑继续修改这些属性。

---

# 六、CDO 是如何复制属性的？

## 6.1 是否直接 memcpy 整个 CDO？

不会直接将整个 CDO 的内存无条件复制到新对象中。

假设对象包含以下成员。

```cpp
UCLASS()
class UWeaponData : public UObject
{
    GENERATED_BODY()

public:

    UPROPERTY()
    float Damage;

    UPROPERTY()
    FString WeaponName;

    UPROPERTY()
    TArray<int32> SkillIDs;

    UPROPERTY()
    TObjectPtr<UTexture2D> Icon;
};
```

如果直接执行：

```cpp
// 严重错误的做法
FMemory::Memcpy(
    NewObjectPtr,
    CDO,
    sizeof(UWeaponData)
);
```

将导致大量问题。

- 两个 FString 可能错误共享内部内存。
- 两个 TArray 可能错误共享堆内存。
- 对象名称和 Outer 可能被错误覆盖。
- UObject 内部索引可能被破坏。
- 默认子对象引用可能错误共享。
- 对象销毁时可能重复释放内存。

因此 UE 需要结合反射系统、属性类型和子对象实例化规则进行处理。

---

## 6.2 FProperty 在属性初始化中的作用

UE5 的反射系统通过 `FProperty` 描述属性。

| 属性类型 | 对应反射类型 |
|---|---|
| int32 | FIntProperty |
| float | FFloatProperty |
| bool | FBoolProperty |
| FString | FStrProperty |
| TArray | FArrayProperty |
| UObject 对象引用 | FObjectProperty 等 |
| USTRUCT 结构体 | FStructProperty |
| TMap | FMapProperty |

属性复制的概念性实现如下。

```cpp
// 教学伪代码
// 用于理解反射属性如何复制

for (TFieldIterator<FProperty> It(Class); It; ++It)
{
    FProperty* Property = *It;

    // 根据属性标记和初始化策略
    // 判断当前属性是否需要复制
    if (!ShouldCopyProperty(Property))
    {
        continue;
    }

    // 获取新对象中的属性地址
    void* DestAddress =
        Property->ContainerPtrToValuePtr<void>(
            NewObj
        );

    // 获取模板对象中的属性地址
    const void* SrcAddress =
        Property->ContainerPtrToValuePtr<void>(
            Defaults
        );

    // 根据实际属性类型执行复制
    Property->CopyCompleteValue(
        DestAddress,
        SrcAddress
    );
}
```

这里的重点是：

```cpp
Property->CopyCompleteValue()
```

不同属性类型拥有不同的复制行为。

| 属性 | 常见复制行为 |
|---|---|
| float | 复制数值 |
| FVector | 复制向量数据 |
| FString | 按字符串的复制语义处理 |
| TArray | 复制容器及其元素 |
| 普通 UObject 引用 | 通常复制对象引用 |
| Instanced 对象 | 按实例化规则创建或映射独立子对象 |
| 默认组件 | 根据组件模板和子对象规则处理 |

### UE5 的初始化优化

实际引擎不会在每次创建对象时都无条件遍历全部反射属性。

例如：

- 原生类构造函数已完成部分默认初始化。
- 部分原生属性可以跳过重复复制。
- 蓝图生成类可以缓存与父类默认值不同的属性列表。
- 特殊模板、配置属性和子对象具有独立的初始化处理。

`UBlueprintGeneratedClass` 提供的 `GetCustomPropertyListForPostConstruction()` 就用于获取与父类默认对象存在默认值差异的属性列表。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UBlueprintGeneratedClass/GetCustomPropert-?lang=en-US\&utm_source=chatgpt.com)

因此，面试中更严谨的说法是：

> UE 创建对象时，会执行 C++ 构造函数，并通过 FObjectInitializer 根据 CDO 或其他 Archetype 完成必要的属性初始化，同时处理默认子对象和实例化引用。具体复制范围存在优化。

---

## 6.3 没有 UPROPERTY 的成员变量会怎样？

```cpp
UCLASS()
class UTestObject : public UObject
{
    GENERATED_BODY()

public:

    UPROPERTY(EditAnywhere)
    int32 Damage = 100;

    int32 ComboCount = 5;
};
```

两个成员都会执行正常的 C++ 成员初始化。

但是 `ComboCount` 没有进入 UE 的属性反射系统。

| 功能 | Damage | ComboCount |
|---|---|---|
| C++ 初始化 | 支持 | 支持 |
| 对象实例独立存储 | 支持 | 支持 |
| UE 反射 | 支持 | 不支持 |
| 默认反射序列化 | 支持 | 不支持 |
| 蓝图默认值覆盖 | 支持 | 不支持 |
| 自动参与反射属性复制 | 支持 | 不支持 |
| 编辑器属性编辑 | 支持 | 不支持 |

所以普通 C++ 成员变量仍然可以正常使用，但不能依赖 UE 的反射属性初始化机制来管理它。

---

# 七、蓝图继承与 CDO 的关系

这是 CDO 在实际项目中最常见的应用。

## 7.1 不同蓝图拥有独立的 CDO

假设有以下继承结构。

```mermaid
flowchart TD
    A["AHeroCharacter<br/>C++ 基类"]
    B["BP_FireHero<br/>火属性角色"]
    C["BP_IceHero<br/>冰属性角色"]
    D["BP_ThunderHero<br/>雷属性角色"]

    E["BP_FireHero_Elite<br/>精英火属性角色"]

    A --> B
    A --> C
    A --> D
    B --> E

    style A fill:#d9d2ff,stroke:#765ac4,color:#222
    style B fill:#ffd8d8,stroke:#ce5555,color:#222
    style C fill:#d6edff,stroke:#3985be,color:#222
    style D fill:#eee1ff,stroke:#9252cb,color:#222
    style E fill:#ffe3a3,stroke:#c58a22,color:#222
```

每个类都有自己的 CDO。

| 类 | 对应 CDO 名称示例 | MaxHP | Attack |
|---|---|---:|---:|
| AHeroCharacter | Default__HeroCharacter | 1000 | 100 |
| BP_FireHero_C | Default__BP_FireHero_C | 2000 | 300 |
| BP_IceHero_C | Default__BP_IceHero_C | 1500 | 250 |
| BP_ThunderHero_C | Default__BP_ThunderHero_C | 1800 | 350 |
| BP_FireHero_Elite_C | Default__BP_FireHero_Elite_C | 5000 | 300 |

这里假设精英火属性角色只覆盖了 MaxHP，于是 Attack 继续继承父蓝图的默认值。

---

## 7.2 蓝图 Class Defaults 到底修改了什么？

在蓝图编辑器中点击：

**Class Defaults（类默认值）**

然后修改：

```cpp
MaxHP = 3000;
```

修改的是蓝图类的默认属性配置，这些默认值会体现在编译、加载完成后的蓝图 CDO 中。

如果你在场景中直接选中某个角色，然后修改 Details 面板中的 MaxHP，那么修改的是这个具体实例的属性。

两者有明显区别。

| 操作位置 | 修改对象 | 影响范围 |
|---|---|---|
| C++ 构造函数 | 原生类默认初始化逻辑 | 原生类及未覆盖该值的派生类 |
| 蓝图 Class Defaults | 蓝图类默认属性 | 使用该默认值的相关实例 |
| 关卡 Details 面板 | 关卡中的某个实例 | 当前实例 |
| 运行时修改实例 | 运行时对象 | 当前对象 |
| 运行时修改 CDO | 内存中的类默认对象 | 后续读取及部分初始化行为 |

---

## 7.3 为什么修改了 C++ 默认值，蓝图却没有变化？

假设最初 C++ 中：

```cpp
AHeroCharacter::AHeroCharacter()
{
    MaxHP = 1000;
}
```

后来蓝图手动修改为：

```cpp
MaxHP = 2000;
```

之后程序员修改 C++：

```cpp
AHeroCharacter::AHeroCharacter()
{
    MaxHP = 5000;
}
```

最终可能得到：

| 对象 | MaxHP |
|---|---:|
| C++ 父类 CDO | 5000 |
| 蓝图子类 CDO | 2000 |
| 蓝图普通实例 | 2000 |

原因在于蓝图已经保存了自己的属性覆盖值。

### 如何解决？

在蓝图 Class Defaults 中找到对应属性，点击属性旁边的：

**Reset to Default（重置为默认值）**

让该属性重新继承父类默认值。

另一个常见原因是 Live Coding。Epic 官方明确说明，修改 `.cpp` 构造函数中的默认值时，Live Coding 不会自动更新已有对象实例。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-live-coding-to-recompile-unreal-engine-applications-at-runtime?lang=en-US\&utm_source=chatgpt.com)

遇到这种情况，可以关闭编辑器、完整编译并重新打开项目，再检查蓝图覆盖值。

---

# 八、CDO 与序列化的关系

这是 CDO 在引擎底层非常重要的用途。

## 8.1 什么是 Delta Serialization？

Delta Serialization（差量序列化）是指保存对象时，系统可以根据默认模板判断哪些属性发生了变化，从而减少重复保存的数据。

假设某个怪物类 CDO 有以下属性。

| 属性 | 默认值 |
|---|---:|
| MaxHP | 1000 |
| Attack | 100 |
| Defense | 50 |
| MoveSpeed | 600 |
| AttackRange | 200 |

场景中放置一只精英怪，修改其属性。

| 属性 | CDO | 精英怪 | 是否不同 |
|---|---:|---:|---|
| MaxHP | 1000 | 5000 | 是 |
| Attack | 100 | 300 | 是 |
| Defense | 50 | 50 | 否 |
| MoveSpeed | 600 | 600 | 否 |
| AttackRange | 200 | 200 | 否 |

对于常规差量序列化，可以只保存发生变化的属性。

```cpp
MaxHP = 5000;
Attack = 300;
```

其他属性加载时可以从默认模板获得。

```mermaid
flowchart TD
    A["CDO 默认值<br/>HP 1000<br/>攻击 100<br/>防御 50<br/>移速 600"]

    B["关卡保存的差异值<br/>HP 5000<br/>攻击 300"]

    C["加载完成的精英怪<br/>HP 5000<br/>攻击 300<br/>防御 50<br/>移速 600"]

    A -->|提供默认属性| C
    B -->|应用实例覆盖值| C

    style A fill:#ffe3a3,stroke:#c58a22,color:#222
    style B fill:#ffd8d8,stroke:#ce5555,color:#222
    style C fill:#d4f2db,stroke:#41935b,color:#222
```

具体是否进行差量保存，还要取决于 Archive、属性标记、序列化路径和自定义 Serialize 实现。

---

## 8.2 修改 CDO 后，已经保存的对象会如何变化？

假设你在关卡中放置了三只怪物。

初始默认生命值：

```cpp
MaxHP = 1000;
```

| 对象 | 当前 MaxHP |
|---|---:|
| 怪物 A | 1000 |
| 怪物 B | 1000 |
| 怪物 C | 5000 |

其中怪物 C 被策划单独修改过。

后来将类默认生命值修改为：

```cpp
MaxHP = 2000;
```

在正常重新加载并沿用默认值的情况下，结果通常为：

| 对象 | 修改前 | 修改后 |
|---|---:|---:|
| 怪物 A | 1000 | 2000 |
| 怪物 B | 1000 | 2000 |
| 怪物 C | 5000 | 5000 |

UE 会尝试保留用户明确设置的实例差异，并让仍然使用旧默认值的属性获得新默认值。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-object-handling-in-unreal-engine?utm_source=chatgpt.com)

这是大型游戏项目中可以批量调整默认参数的重要基础。

需要注意，这里讨论的是资产、关卡加载及默认值传播机制。直接在运行时修改 CDO 不会自动遍历并更新所有已存在的实例。

---

# 九、如何获取 CDO？

## 9.1 GetDefault（推荐）

```cpp
const AHeroCharacter* HeroCDO =
    GetDefault<AHeroCharacter>();

float DefaultHP = HeroCDO->MaxHP;
```

返回：

```cpp
const AHeroCharacter*
```

具有只读语义，可以防止直接修改默认对象。

这是读取原生类默认属性时非常推荐的方式。

---

## 9.2 GetDefaultObject

```cpp
const AHeroCharacter* HeroCDO =
    AHeroCharacter::StaticClass()
        ->GetDefaultObject<AHeroCharacter>();
```

完整写法：

```cpp
UClass* HeroClass =
    AHeroCharacter::StaticClass();

const AHeroCharacter* HeroCDO =
    HeroClass->GetDefaultObject<AHeroCharacter>();
```

这样非常适合处理动态类型。

---

## 9.3 通过实例获取其所属类的 CDO

```cpp
const AHeroCharacter* HeroCDO =
    Hero->GetClass()
        ->GetDefaultObject<AHeroCharacter>();
```

这个方法非常重要，因为它能够获得实例实际类型对应的默认对象。

假设：

```cpp
AHeroCharacter* Hero;
```

其真实类型为：

```cpp
BP_FireHero_C
```

那么：

```cpp
// 获取 C++ 父类 CDO
const AHeroCharacter* A =
    GetDefault<AHeroCharacter>();

// 获取实际蓝图类 CDO
const AHeroCharacter* B =
    Hero->GetClass()
        ->GetDefaultObject<AHeroCharacter>();
```

结果可能是：

```cpp
A->MaxHP;  // 1000

B->MaxHP;  // 2000
```

**GetDefault 的模板类型和 GetClass 返回的实际类型可能不同。**

这是实际开发中非常容易写错的地方。

---

## 9.4 TSubclassOf 获取 CDO

这是动作游戏技能系统、道具系统、武器系统中非常常用的方式。

```cpp
UPROPERTY(EditDefaultsOnly)
TSubclassOf<AWeapon> WeaponClass;
```

策划在蓝图中选择：

```cpp
BP_FireSword
```

直接读取武器默认属性。

```cpp
if (WeaponClass)
{
    const AWeapon* WeaponCDO =
        WeaponClass.GetDefaultObject();

    if (WeaponCDO)
    {
        float Damage = WeaponCDO->Damage;
    }
}
```

整个过程不需要在场景中真正生成武器 Actor。

例如，背包 UI 想展示某把武器的基础攻击力，就可以通过这种方式读取。

---

## 9.5 GetMutableDefault

```cpp
AHeroCharacter* HeroCDO =
    GetMutableDefault<AHeroCharacter>();

HeroCDO->MaxHP = 99999.0f;
```

这个接口允许修改 CDO。

但普通游戏业务逻辑中应当谨慎使用。

其合理使用场景之一是配置类。

```cpp
UCLASS(Config = Game, DefaultConfig)
class UCombatSettings : public UObject
{
    GENERATED_BODY()

public:

    UPROPERTY(Config, EditAnywhere)
    float DamageMultiplier = 1.0f;
};
```

读取配置：

```cpp
const UCombatSettings* Settings =
    GetDefault<UCombatSettings>();

float Rate = Settings->DamageMultiplier;
```

修改配置：

```cpp
UCombatSettings* Settings =
    GetMutableDefault<UCombatSettings>();

Settings->DamageMultiplier = 1.5f;

// 根据配置类和目标配置文件进行持久化
Settings->SaveConfig();
```

具体写入哪个 INI 文件，还取决于类的配置标记、运行环境和文件权限。

`GetDefault` 与 `GetMutableDefault` 的区别就是前者提供只读访问，后者允许修改。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/GetDefault?lang=en-US\&utm_source=chatgpt.com)

---

## 9.6 蓝图如何获取 CDO 属性？

蓝图中有一个节点：

**Get Class Defaults（获取类默认值）**

使用过程：

1. 创建一个 Class Reference 类型的变量，例如 WeaponClass。
2. 设置为目标武器蓝图类。
3. 连接到 Get Class Defaults 节点。
4. 读取 Damage、AttackRange 等暴露的属性。

这个节点适合获取类的默认数据，无需生成真实对象。

需要注意，蓝图节点对属性访问存在限制，例如默认对象引用、组件模板引用通常不会直接暴露。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/blueprint-editor-defaults-tab?lang=en-US\&utm_source=chatgpt.com)

---

## 9.7 常用接口总结

| 接口 | 作用 | 推荐程度 |
|---|---|---|
| `GetDefault<T>()` | 读取指定类默认对象 | ★★★★★ |
| `GetMutableDefault<T>()` | 获取可修改默认对象 | ★★★ |
| `StaticClass()->GetDefaultObject<T>()` | 获取指定原生类 CDO | ★★★★★ |
| `GetClass()->GetDefaultObject<T>()` | 获取实际运行时类型 CDO | ★★★★★ |
| `TSubclassOf<T>.GetDefaultObject()` | 获取配置类的 CDO | ★★★★★ |
| `Get Class Defaults` | 蓝图读取默认属性 | ★★★★★ |
| `GetArchetype()` | 获取对象的原型模板 | ★★★★ |

---

# 十、如何判断一个对象是否是 CDO？

## 10.1 RF_ClassDefaultObject

UE 为 CDO 设置特殊标记。

```cpp
RF_ClassDefaultObject
```

判断方式：

```cpp
if (HasAnyFlags(RF_ClassDefaultObject))
{
    UE_LOG(
        LogTemp,
        Warning,
        TEXT("当前对象是 CDO")
    );
}
```

在构造函数中进行实验。

```cpp
AHeroCharacter::AHeroCharacter()
{
    if (HasAnyFlags(RF_ClassDefaultObject))
    {
        UE_LOG(
            LogTemp,
            Warning,
            TEXT("正在创建类默认对象")
        );
    }
    else
    {
        UE_LOG(
            LogTemp,
            Warning,
            TEXT("正在创建非 CDO 对象")
        );
    }
}
```

也可以将信息打印完整。

```cpp
AHeroCharacter::AHeroCharacter()
{
    UE_LOG(
        LogTemp,
        Warning,
        TEXT("Name=%s, Class=%s, IsCDO=%d"),
        *GetName(),
        *GetClass()->GetName(),
        HasAnyFlags(RF_ClassDefaultObject)
    );
}
```

---

## 10.2 IsTemplate()

```cpp
if (IsTemplate())
{
    return;
}
```

`IsTemplate()` 的判断范围更大，它还会检查对象及其 Outer 链上的模板标记。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/UObjectBaseUtility/IsTemplate?utm_source=chatgpt.com)

| 判断方式 | 判断范围 |
|---|---|
| `HasAnyFlags(RF_ClassDefaultObject)` | 当前对象自身是否是 CDO |
| `HasAnyFlags(RF_ArchetypeObject)` | 当前对象是否带有原型标记 |
| `IsTemplate()` | 当前对象或其 Outer 链是否属于模板 |

例如 CDO 内部的默认组件模板，也可能满足 `IsTemplate()`。

另外，排除 CDO 并不能保证对象已经进入游戏世界。编辑器预览对象等同样可能通过这个判断。

---

# 十一、为什么 UE 构造函数中不能随意执行游戏逻辑？

因为构造函数可能在创建 CDO 时执行，也可能运行于编辑器、资源加载、预览等环境。

此时：

- 游戏世界可能尚未创建。
- 玩家控制器可能不存在。
- GameMode 可能不存在。
- 组件可能尚未注册。
- 蓝图覆盖的属性可能尚未应用。
- 网络角色信息可能尚未准备完成。

## 11.1 错误示例

```cpp
AHeroCharacter::AHeroCharacter()
{
    // 危险：World 可能为空
    GetWorld()->SpawnActor<AWeapon>();

    // 危险：玩家可能不存在
    APlayerController* PC =
        GetWorld()->GetFirstPlayerController();

    // 危险：游戏逻辑过早执行
    InitializeCombatSystem();
}
```

这种代码甚至可能导致编辑器启动崩溃。

## 11.2 推荐写法

```cpp
AHeroCharacter::AHeroCharacter()
{
    // 设置默认属性
    MaxHP = 1000.0f;

    Attack = 100.0f;

    // 设置 Tick
    PrimaryActorTick.bCanEverTick = true;

    // 创建默认组件
    CombatComponent =
        CreateDefaultSubobject<UCombatComponent>(
            TEXT("CombatComponent")
        );
}
```

在合适的生命周期中执行游戏逻辑。

```cpp
void AHeroCharacter::BeginPlay()
{
    Super::BeginPlay();

    // 使用已经应用蓝图配置的最大生命值
    CurrentHP = MaxHP;

    // 初始化战斗逻辑
    InitializeCombatSystem();

    // 根据实际业务需求生成武器
    SpawnDefaultWeapon();
}
```

### 各生命周期适合做什么？

| 生命周期 | 适合进行的操作 |
|---|---|
| Constructor | 默认值、默认组件创建 |
| PostInitProperties | 构造后属性初始化处理 |
| PostLoad | 对象加载后的数据修正、版本兼容 |
| OnConstruction | 根据编辑器参数构建 Actor |
| PostInitializeComponents | 组件初始化完成后的处理 |
| BeginPlay | 游戏运行时初始化 |
| Tick | 每帧运行逻辑 |
| EndPlay | 停止游戏逻辑、解除绑定 |

其中 `PostInitProperties` 发生在 C++ 构造函数及属性初始化之后，但对于磁盘加载对象，此时序列化数据仍可能尚未读取。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/UObject/PostInitProperties?lang=en-US\&utm_source=chatgpt.com)

---

# 十二、CDO 与 CreateDefaultSubobject 的关系

**这是 UE 面试中另一个非常高频的问题。**

假设角色构造函数中创建了一个战斗组件。

```cpp
AHeroCharacter::AHeroCharacter()
{
    CombatComponent =
        CreateDefaultSubobject<UCombatComponent>(
            TEXT("CombatComponent")
        );
}
```

那么问题来了：

既然存在 CDO，所有角色是否共享同一个 CombatComponent？

答案是不会。

## 12.1 默认子对象机制

CDO 在构造期间会创建相应的默认子对象模板。

普通角色也会拥有自己的组件实例。

```mermaid
flowchart TD
    A["角色 CDO"]
    B["CombatComponent<br/>默认组件模板"]

    C["角色实例 A"]
    D["CombatComponent A<br/>当前连击数 3"]

    E["角色实例 B"]
    F["CombatComponent B<br/>当前连击数 0"]

    A -->|拥有| B
    C -->|拥有| D
    E -->|拥有| F

    B -.->|默认属性| D
    B -.->|默认属性| F

    style A fill:#ffe3a3,stroke:#c58a22,color:#222
    style B fill:#ffe3a3,stroke:#c58a22,color:#222
    style C fill:#d6edff,stroke:#3985be,color:#222
    style D fill:#d6edff,stroke:#3985be,color:#222
    style E fill:#d4f2db,stroke:#41935b,color:#222
    style F fill:#d4f2db,stroke:#41935b,color:#222
```

例如：

```cpp
HeroA->CombatComponent->ComboCount = 3;
```

不会影响：

```cpp
HeroB->CombatComponent->ComboCount;
```

验证方式：

```cpp
const bool bSame =
    HeroA->CombatComponent ==
    HeroB->CombatComponent;

// false
```

`CreateDefaultSubobject` 的设计目的就是创建一个会在类的各个实例中分别实例化的组件或子对象。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/UObject/CreateDefaultSubobject?utm_source=chatgpt.com)

---

## 12.2 为什么普通 UObject 指针可能共享？

假设角色中还有一个攻击动画资源。

```cpp
UPROPERTY(EditDefaultsOnly)
TObjectPtr<UAnimMontage> AttackMontage;
```

蓝图中配置：

```cpp
AM_NormalAttack
```

那么不同角色通常会引用同一个动画资源对象。

```cpp
HeroA->AttackMontage ==
HeroB->AttackMontage;

// 通常为 true
```

两种情况对比如下。

| 成员类型 | 不同角色是否共享对象 |
|---|---|
| MaxHP | 不共享数值存储 |
| CurrentHP | 不共享数值存储 |
| 默认创建的 CombatComponent | 不共享 |
| 默认创建的 CameraComponent | 不共享 |
| UAnimMontage 资源引用 | 通常共享 |
| UTexture2D 资源引用 | 通常共享 |
| UDataAsset 资源引用 | 通常共享 |
| 普通 UObject 引用 | 默认可能共享 |
| 正确配置的 Instanced 子对象 | 通常独立实例化 |

因此，**复制 UObject 引用和复制 UObject 本身是两个不同的操作。**

---

## 12.3 CreateDefaultSubobject 和 NewObject 的区别

| 对比项 | CreateDefaultSubobject | NewObject |
|---|---|---|
| 常用时机 | UObject 构造函数 | 对象构造完成后的动态创建 |
| 主要用途 | 类固有组件、默认子对象 | 动态对象、运行时组件 |
| 默认子对象模板 | 支持 | 普通调用不建立这套默认子对象关系 |
| 蓝图继承配置 | 适合 | 需要额外管理 |
| 实例化关系 | 引擎管理默认子对象映射 | 根据创建参数处理 |
| 示例 | 角色固定战斗组件 | 动态 Buff 对象 |

例如运行时创建一个 Buff。

```cpp
UBuffObject* Buff =
    NewObject<UBuffObject>(this);
```

如果动态创建的是 ActorComponent，还需要根据使用场景进行组件注册等操作。

```cpp
UCombatComponent* Component =
    NewObject<UCombatComponent>(this);

Component->RegisterComponent();
```

---

# 十三、CDO 与 Archetype 的区别

Archetype（原型对象、模板对象）是一个比 CDO 更广泛的概念。

通常情况下，普通 UObject 默认使用所属类的 CDO 作为初始化模板。

但 UE 也允许使用其他对象作为模板。

## 13.1 使用其他对象创建 UObject

```cpp
UWeaponData* TemplateWeapon =
    NewObject<UWeaponData>(this);

TemplateWeapon->Damage = 999.0f;
```

然后指定它作为新对象的模板。

```cpp
UWeaponData* NewWeapon =
    NewObject<UWeaponData>(
        this,
        UWeaponData::StaticClass(),
        NAME_None,
        RF_NoFlags,
        TemplateWeapon
    );
```

假设 Damage 是正常参与模板复制的反射属性。

```cpp
NewWeapon->Damage; // 999
```

这时初始化属性来自显式提供的模板对象。

`NewObject` 的 Template 参数在没有指定时默认使用类默认对象。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/CoreUObject/NewObject?utm_source=chatgpt.com)

---

## 13.2 SpawnActor 同样支持模板

```cpp
FActorSpawnParameters Params;

// 使用现有武器作为模板
Params.Template = ExistingWeapon;

AWeapon* NewWeapon =
    GetWorld()->SpawnActor<AWeapon>(
        ExistingWeapon->GetClass(),
        SpawnLocation,
        SpawnRotation,
        Params
    );
```

`FActorSpawnParameters::Template` 允许指定生成 Actor 时使用的模板 Actor。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FActorSpawnParameters?application_version=5.8\&utm_source=chatgpt.com)

### CDO 与 Archetype 总结

| 对比项 | CDO | Archetype |
|---|---|---|
| 中文 | 类默认对象 | 原型对象 |
| 职责 | 提供类级别默认值 | 提供对象初始化模板 |
| 数量 | 每个 UClass 通常一个 | 可以存在多个 |
| 可以是普通对象 | 否 | 可以作为显式初始化模板 |
| 获取方式 | GetDefaultObject | GetArchetype 等 |

可以理解为：

**CDO 是一种特殊的 Archetype，Archetype 的范围更大。**

---

# 十四、CDO 与 GAS 技能系统的关系

对于动作游戏客户端开发，这部分尤其重要。

假设我们正在开发一款类似鸣潮的动作游戏。

角色拥有以下技能。

- 普通攻击。
- 重击。
- 闪避。
- 共鸣技能。
- 共鸣解放。

每种技能可以定义成一个 `UGameplayAbility` 派生类。

## 14.1 技能 CDO 保存什么？

```cpp
UCLASS()
class UGA_FireSlash : public UGameplayAbility
{
    GENERATED_BODY()

public:

    // 基础伤害倍率
    UPROPERTY(EditDefaultsOnly)
    float DamageRate = 2.5f;

    // 技能基础冷却时间
    UPROPERTY(EditDefaultsOnly)
    float CooldownTime = 8.0f;

    // 技能动画
    UPROPERTY(EditDefaultsOnly)
    TObjectPtr<UAnimMontage> AttackMontage;
};
```

该类的 CDO 中就保存这些技能默认配置。

读取技能配置：

```cpp
const UGA_FireSlash* AbilityCDO =
    GetDefault<UGA_FireSlash>();

float DamageRate =
    AbilityCDO->DamageRate;
```

不需要激活技能，就能读取基础配置。

---

## 14.2 GameplayAbilitySpec 为什么保存 CDO？

我们给角色授予一个技能。

```cpp
FGameplayAbilitySpec Spec(
    UGA_FireSlash::StaticClass(),
    1,
    0
);

AbilitySystemComponent->GiveAbility(Spec);
```

`FGameplayAbilitySpec` 可以简化理解为：

```cpp
// 教学简化

struct FGameplayAbilitySpec
{
    // 技能默认对象
    TObjectPtr<UGameplayAbility> Ability;

    // 技能等级
    int32 Level;

    // 输入编号
    int32 InputID;

    // 激活计数
    uint8 ActiveCount;

    // 技能唯一句柄
    FGameplayAbilitySpecHandle Handle;

    // 技能实例集合等
};
```

这里非常重要：

```cpp
Spec.Ability
```

指向的是技能 CDO。

Epic 官方 `FGameplayAbilitySpec` 文档明确标注该字段始终为 CDO。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/FGameplayAbilitySpec?utm_source=chatgpt.com)

整体关系如下。

```mermaid
flowchart TD
    A["UGA_FireSlash 的 CDO<br/>基础倍率 250%<br/>基础冷却 8 秒"]

    B["玩家 A 的 ASC"]
    C["玩家 B 的 ASC"]

    D["AbilitySpec A<br/>技能等级 5"]
    E["AbilitySpec B<br/>技能等级 10"]

    F["技能实例 A<br/>当前目标 Boss"]
    G["技能实例 B<br/>当前目标 小怪"]

    B --> D
    C --> E

    D -->|Ability| A
    E -->|Ability| A

    D -->|管理实例| F
    E -->|管理实例| G

    style A fill:#ffe3a3,stroke:#c58a22,color:#222
    style D fill:#d6edff,stroke:#3985be,color:#222
    style E fill:#d6edff,stroke:#3985be,color:#222
    style F fill:#d4f2db,stroke:#41935b,color:#222
    style G fill:#d4f2db,stroke:#41935b,color:#222
```

上图以 `InstancedPerActor` 为例。

| 数据 | 推荐存储位置 |
|---|---|
| 技能基础倍率 | Ability CDO 或配置资产 |
| 技能默认动画 | Ability CDO 或配置资产 |
| 技能基础冷却 | Ability CDO 或 GameplayEffect |
| 角色技能等级 | AbilitySpec |
| 技能输入编号 | AbilitySpec |
| 当前攻击目标 | 技能实例或激活上下文 |
| 当前连击阶段 | 技能实例或战斗组件 |
| 剩余冷却时间 | ASC 中的生效 GameplayEffect 等 |
| 当前生命值 | AttributeSet |

---

## 14.3 GAS 的三种实例化策略

```cpp
EGameplayAbilityInstancingPolicy
```

| 实例化策略 | 中文含义 | 对象使用方式 |
|---|---|---|
| NonInstanced | 不实例化 | 直接在 CDO 上执行 |
| InstancedPerActor | 每个持有者实例化 | 通常每个持有者的对应 Spec 使用一个实例 |
| InstancedPerExecution | 每次执行实例化 | 每次激活创建独立实例 |

这些策略决定技能激活时使用哪个对象。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/EGameplayAbilityInstancingPolicy-?application_version=5.8\&utm_source=chatgpt.com)

### NonInstanced

```cpp
InstancingPolicy =
    EGameplayAbilityInstancingPolicy::NonInstanced;
```

这种策略下，技能逻辑直接运行于 CDO。

因此不能通过技能对象的普通成员变量保存某个玩家的独立运行状态。

例如以下设计存在严重问题。

```cpp
UPROPERTY()
TObjectPtr<AActor> CurrentTarget;
```

假设玩家 A 和玩家 B 同时使用这个技能。

```cpp
// 玩家 A 激活
CurrentTarget = Boss;

// 玩家 B 激活
CurrentTarget = Monster;
```

因为两人操作同一个 CDO，玩家 A 的目标就可能被玩家 B 覆盖。

### InstancedPerActor

```cpp
InstancingPolicy =
    EGameplayAbilityInstancingPolicy::InstancedPerActor;
```

适合需要维护独立运行状态的复杂技能。

例如：

- 连招。
- 蓄力攻击。
- 闪避。
- 弹反。
- 技能阶段控制。
- AbilityTask。

同一个实例可能被重复激活，因此需要在每次激活或结束时清理上一轮状态。

### InstancedPerExecution

```cpp
InstancingPolicy =
    EGameplayAbilityInstancingPolicy::InstancedPerExecution;
```

每次执行拥有独立对象，适合需要多次执行状态相互隔离的情况，但同时会增加对象创建和垃圾回收成本。

---

# 十五、CDO 与资源加载的关系

这一部分在大型商业游戏中非常重要。

## 15.1 CDO 为什么可能造成大量资源加载？

假设一个角色拥有以下配置。

```cpp
UCLASS()
class AHeroCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    UPROPERTY(EditDefaultsOnly)
    TObjectPtr<UAnimMontage> AttackMontage;

    UPROPERTY(EditDefaultsOnly)
    TObjectPtr<UAnimMontage> SkillMontage;

    UPROPERTY(EditDefaultsOnly)
    TObjectPtr<UNiagaraSystem> SkillEffect;

    UPROPERTY(EditDefaultsOnly)
    TObjectPtr<USoundBase> SkillSound;
};
```

如果蓝图默认属性直接配置了这些资源，就形成硬引用。

当蓝图类及其默认数据加载时，其硬引用资源也可能被连带加载。

```mermaid
flowchart TD
    A["加载 BP_Hero 类"]
    B["加载类默认数据及 CDO"]

    C["攻击动画"]
    D["技能动画"]
    E["Niagara 特效"]
    F["音效资源"]

    G["骨骼与动画依赖"]
    H["材质与纹理依赖"]

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    D --> G
    E --> H

    style B fill:#ffe3a3,stroke:#c58a22,color:#222
    style C fill:#ffd8d8,stroke:#ce5555,color:#222
    style D fill:#ffd8d8,stroke:#ce5555,color:#222
    style E fill:#ffd8d8,stroke:#ce5555,color:#222
    style F fill:#ffd8d8,stroke:#ce5555,color:#222
```

即使还没有生成角色，相关资源也可能已经进入内存。

Epic 的异步资源加载文档也明确指出，硬引用可能导致被引用的资源随持有对象一起加载。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/asynchronous-asset-loading-in-unreal-engine?utm_source=chatgpt.com)

---

## 15.2 大型动作游戏如何优化？

可以将重量级资源改为软引用。

```cpp
UCLASS()
class AHeroCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    // 动画软引用
    UPROPERTY(EditDefaultsOnly)
    TSoftObjectPtr<UAnimMontage> AttackMontage;

    // 特效软引用
    UPROPERTY(EditDefaultsOnly)
    TSoftObjectPtr<UNiagaraSystem> SkillEffect;

    // 技能类软引用
    UPROPERTY(EditDefaultsOnly)
    TSoftClassPtr<UGameplayAbility> SkillClass;
};
```

软引用主要保存资源路径等信息，不要求引用目标立即加载。

然后在合适的时机使用：

```cpp
UAssetManager::GetStreamableManager()
```

进行异步预加载。

例如：

```cpp
FStreamableManager& Manager =
    UAssetManager::GetStreamableManager();

LoadHandle = Manager.RequestAsyncLoad(
    AttackMontage.ToSoftObjectPath(),

    FStreamableDelegate::CreateUObject(
        this,
        &AHeroCharacter::OnMontageLoaded
    )
);
```

### 动作游戏推荐方案

| 数据 | 推荐管理方式 |
|---|---|
| 技能 ID | 普通属性、配置表 |
| 技能基础倍率 | CDO、DataAsset、配置表 |
| 冷却时间 | CDO、GameplayEffect、配置表 |
| 技能动画 | 软引用 |
| 特效资源 | 软引用 |
| 音效资源 | 软引用 |
| 大型角色模型 | 软引用、AssetManager |
| 当前技能执行状态 | 技能实例 |
| 当前角色状态 | ASC、角色组件 |

特别注意：

```cpp
TSubclassOf<UGameplayAbility>
```

通常形成类硬引用。

即使技能列表中只保存了技能类，加载这些类也可能连带加载其 CDO 硬引用的动画、音效和特效资源。

---

# 十六、CDO 与垃圾回收 GC 的关系

CDO 本身也是 UObject，因此同样处于 UE 的对象管理体系中。

## 16.1 为什么 CDO 通常不会被垃圾回收？

因为 UClass 持有 CDO 的引用。

```cpp
TObjectPtr<UObject> ClassDefaultObject;
```

只要对应的类保持可达，并正常持有 CDO，它通常就会保持存活。

```mermaid
flowchart TD
    A["GC Root 或其他可达对象"]
    B["UClass"]
    C["CDO"]
    D["默认组件模板"]
    E["硬引用的动画资源"]
    F["硬引用的特效资源"]

    A --> B --> C
    C --> D
    C --> E
    C --> F

    style C fill:#ffe3a3,stroke:#c58a22,color:#222
```

不过 CDO 并不一定永远存活。

例如：

- 蓝图类卸载。
- 蓝图重新编译。
- 类重实例化。
- 编辑器热重载。
- 引擎关闭。

这些操作都可能涉及旧 CDO 的替换或者回收。

---

## 16.2 CDO 会导致资源无法释放吗？

可能。

例如：

```cpp
UPROPERTY()
TObjectPtr<UTexture2D> CachedTexture;
```

如果长生命周期的 CDO 持有这个纹理强引用，那么即使所有角色实例都已销毁，该纹理也可能继续保持可达。

因此游戏开发中一般应避免将以下内容保存在 CDO。

- 当前攻击目标。
- 当前玩家角色。
- 当前战斗场景中的怪物。
- 临时加载的大型资源。
- 运行时创建的 Buff。
- 当前关卡的对象引用。

否则可能造成资源长时间驻留，甚至导致世界对象无法正常释放。

---

# 十七、运行时修改 CDO 会发生什么？

例如：

```cpp
AHeroCharacter* CDO =
    GetMutableDefault<AHeroCharacter>();

CDO->MaxHP = 9999.0f;
```

需要分情况理解。

## 17.1 已经存在的实例

假设：

```cpp
HeroA->MaxHP = 1000;
HeroB->MaxHP = 1000;
```

修改 CDO 后：

```cpp
HeroA->MaxHP; // 仍然是 1000
HeroB->MaxHP; // 仍然是 1000
```

因为它们拥有自己的属性存储空间，普通的 C++ 赋值不会触发全局属性传播。

## 17.2 后续新创建的实例

很多人会认为新创建的对象一定是：

```cpp
MaxHP = 9999;
```

这里需要特别注意。

由于 UE 存在原生类初始化优化、蓝图差异属性列表、其他模板和构造逻辑等机制，**不能保证直接修改 CDO 后，所有后续创建的对象都会自动获得这个新值。**

如果业务需求是动态调整所有新怪物的血量，推荐明确使用运行时配置或生成参数。

```cpp
void AEnemy::InitializeEnemy(
    const FEnemyConfig& Config
)
{
    MaxHP = Config.MaxHP;
    Attack = Config.Attack;
    Defense = Config.Defense;

    CurrentHP = MaxHP;
}
```

这样的行为更加明确，也方便网络同步、动态难度调整和热更新管理。

## 17.3 修改是否永久保存？

普通运行时赋值：

```cpp
GetMutableDefault<AHeroCharacter>()
    ->MaxHP = 9999;
```

只修改当前内存中的对象。

不会自动修改：

- C++ 源代码。
- 蓝图资产。
- 配置文件。
- 已保存的关卡文件。
- 其他客户端或者服务器中的默认对象。

---

# 十八、CDO 与 Static 静态变量有什么区别？

这是比较经典的面试题。

```cpp
class AHeroCharacter : public ACharacter
{
public:

    static int32 HeroCount;

    UPROPERTY(EditAnywhere)
    float MaxHP = 1000.0f;
};
```

两者都有一定的类级别共享特征，但工作机制存在明显区别。

| 对比项 | CDO | Static 静态变量 |
|---|---|---|
| 本质 | UObject 实例 | C++ 静态存储对象或变量 |
| 所属体系 | UE 对象系统 | C++ 语言机制 |
| 每个蓝图子类独立 | 支持 | 继承同一静态成员时共享 |
| 反射属性 | 支持 | 普通静态变量不支持 UPROPERTY |
| 蓝图默认值编辑 | 支持 | 不直接支持 |
| 默认差量序列化 | 支持 | 不支持 |
| 自动参与 UObject GC 引用管理 | 可通过反射属性参与 | 普通静态裸指针不会自动参与 |
| 游戏运行时共享状态 | 不推荐 | 可用于合适的全局状态 |
| 对象初始化模板 | 支持 | 不支持 |

例如：

```cpp
AHeroCharacter::HeroCount = 100;
```

多个派生类如果使用同一个继承而来的静态变量，就会看到同一个数值。

但是不同蓝图类的 CDO：

```cpp
BP_FireHero_C  // MaxHP = 2000
BP_IceHero_C   // MaxHP = 1500
```

拥有各自的独立默认属性值。

---

# 十九、CDO 与 DataAsset、DataTable 的区别

实际项目开发中，经常需要考虑配置数据放在哪里。

| 对比项 | CDO | DataAsset | DataTable |
|---|---|---|---|
| 数据单位 | 类 | 独立资产对象 | 表中的一行 |
| 类继承 | 强 | 可通过类设计支持 | 通常不直接支持 |
| 适合行为绑定 | 非常适合 | 适合配置行为引用 | 一般 |
| 适合批量数值配置 | 一般 | 较好 | 非常适合 |
| 适合复杂资源配置 | 需要注意依赖 | 非常适合 | 可以 |
| 独立资源管理 | 依赖所属类 | 方便 | 通常按表管理 |
| 常见应用 | 技能类默认配置 | 角色、武器资产定义 | 数值成长表 |

例如设计一个大型动作游戏技能系统。

```mermaid
flowchart TD
    A["技能系统"]

    B["GameplayAbility CDO<br/>技能默认行为配置"]
    C["Skill DataAsset<br/>动画、特效、音效软引用"]
    D["Skill DataTable<br/>等级倍率、成长数值"]
    E["AbilitySpec<br/>角色技能等级及授予状态"]
    F["Ability Instance<br/>当前执行状态"]

    A --> B
    A --> C
    A --> D
    A --> E
    E --> F

    style B fill:#ffe3a3,stroke:#c58a22,color:#222
    style C fill:#d6edff,stroke:#3985be,color:#222
    style D fill:#d6edff,stroke:#3985be,color:#222
    style E fill:#d4f2db,stroke:#41935b,color:#222
    style F fill:#d4f2db,stroke:#41935b,color:#222
```

这是一种适用于大型动作游戏的架构设计参考，具体项目需要根据资源规模、数据驱动程度和热更新需求调整。

---

# 二十、CDO 相关高频面试题及答案

## 1. 什么是 CDO？★★★★★

CDO 是 Class Default Object，即类默认对象。

UE 为每个 UClass 维护一个特殊的 UObject 实例，用来保存该类的默认属性值，主要用于对象初始化、蓝图默认值继承和差量序列化。

CDO 可以通过 `GetDefault<T>()` 或 `UClass::GetDefaultObject()` 获取。

---

## 2. CDO 是什么时候创建的？★★★★★

原生 C++ 类通常在模块加载、类注册和初始化阶段创建默认对象。

蓝图生成类通常在蓝图类加载或者编译时创建、填充默认对象。

如果默认对象尚未创建，调用 `GetDefaultObject()` 也可以触发创建。

---

## 3. 创建普通 UObject 时还会调用构造函数吗？★★★★★

会。

正常创建对象时，会通过 `StaticConstructObject_Internal` 等底层流程分配对象内存，并通过 `ClassConstructor` 调用对应的 C++ 构造函数。

之后由 `FObjectInitializer` 完成必要的属性初始化、模板属性应用和子对象处理。

---

## 4. UE 是直接复制整个 CDO 来创建对象的吗？★★★★★

不会直接对整个 UObject 执行内存复制。

UE 会结合：

- C++ 构造函数。
- FObjectInitializer。
- FProperty 反射属性。
- 蓝图差异属性列表。
- 子对象实例化。
- Archetype 模板。

完成对象初始化。

这样能够正确处理 FString、TArray、对象引用和默认组件等复杂数据。

---

## 5. 为什么不能在构造函数中调用 GetWorld 生成 Actor？★★★★★

因为构造函数也会在创建 CDO、加载资产和编辑器预览时执行，此时可能不存在有效游戏世界，组件和游戏框架也可能尚未初始化。

构造函数适合设置默认值和创建默认组件，游戏逻辑一般放在 BeginPlay 或其他合适的生命周期中。

---

## 6. 修改 CDO 会影响已经创建的实例吗？★★★★★

直接在运行时修改 CDO 的普通属性，通常不会自动更新已经存在的普通实例。

因为普通实例拥有独立的属性存储空间。

在编辑器中更改默认值、重新加载关卡或者重新编译蓝图时，则可能通过引擎的属性传播和重实例化机制更新仍使用默认值的对象。

---

## 7. C++ 修改了默认属性，为什么蓝图没有生效？★★★★★

常见原因有：

- 蓝图已经覆盖了该属性。
- 关卡实例具有独立覆盖值。
- Live Coding 没有重新初始化已有对象。
- 蓝图 Construction Script 再次修改了属性。
- BeginPlay 或其他初始化逻辑覆盖了属性。

可以依次检查 C++ 父类 CDO、蓝图 CDO 和实际实例的属性值。

---

## 8. 所有角色是否共享 CDO 中的组件？★★★★★

不会。

通过 `CreateDefaultSubobject` 创建的固有组件，CDO 中保存的是相应的默认子对象模板。

普通角色在创建时会获得独立组件实例。

但普通动画、纹理、材质等资源引用通常指向共享资源。

---

## 9. CDO 和 UClass 有什么区别？★★★★★

UClass 描述类的结构，包含反射属性、函数、父类和构造函数等信息。

CDO 是该类的默认实例，保存具体默认属性值。

UClass 通过 `ClassDefaultObject` 成员持有对应 CDO。

---

## 10. CDO 为什么能优化序列化？★★★★☆

因为引擎可以将默认模板作为属性比较基准，在适用差量序列化的场景中，仅保存发生变化的属性。

加载对象时，再应用默认属性和保存的差异数据，从而减少重复数据，并支持默认值更新。

---

## 11. GAS 中 AbilitySpec 保存的是技能实例还是 CDO？★★★★★

`FGameplayAbilitySpec::Ability` 保存的是技能 CDO。

技能等级、输入编号等每次授予的状态保存在 AbilitySpec 中。

实际技能执行使用哪个对象，由 InstancingPolicy 决定。

- NonInstanced 直接使用 CDO。
- InstancedPerActor 使用持有者对应的技能实例。
- InstancedPerExecution 每次执行创建独立实例。

---

## 12. 为什么 CDO 可能导致游戏启动内存过高？★★★★★

因为 CDO 中可能存在大量硬引用资源。

加载蓝图类及默认数据时，动画、纹理、特效、音效等依赖资源也可能被连带加载。

可以通过以下方式优化：

- TSoftObjectPtr。
- TSoftClassPtr。
- AssetManager。
- StreamableManager。
- DataAsset 资源分组。
- 根据角色和玩法按需异步预加载。

---

# 二十一、最终总结

CDO 最重要的知识点可以归纳为下表。

| 核心知识点 | 需要掌握的内容 |
|---|---|
| 本质 | 每个 UClass 对应的默认 UObject 实例 |
| 存储位置 | UClass::ClassDefaultObject |
| 创建入口 | UClass::CreateDefaultObject |
| 对象构造 | CDO 和普通实例都会执行 C++ 构造函数 |
| 属性初始化 | FObjectInitializer、FProperty、模板对象 |
| 蓝图继承 | 每个蓝图生成类拥有自己的 CDO |
| 序列化 | 提供差量序列化的默认值基准 |
| 默认组件 | CreateDefaultSubobject 与子对象实例化 |
| GAS | AbilitySpec.Ability 指向技能 CDO |
| 资源管理 | CDO 硬引用可能造成资源连带加载 |
| GC | 通常由对应 UClass 保持可达 |
| 使用原则 | 保存类级别默认配置，避免保存角色运行状态 |

**面试时可以用下面这段话完整回答。**

> CDO 是 UE 对象系统为每个 UClass 维护的类默认对象，它是一个带有 RF_ClassDefaultObject 标记的真实 UObject 实例，由 UClass 的 ClassDefaultObject 成员持有。
>
> 在对象创建过程中，UE 会分配内存、调用 C++ 构造函数，并通过 FObjectInitializer 根据 CDO 或其他 Archetype 完成必要的反射属性初始化和子对象实例化。
>
> CDO 同时也是蓝图默认值继承、差量序列化、配置管理以及 GAS 技能系统的重要基础。游戏业务开发中通常将它视为只读对象，用于保存类的默认配置，具体角色的运行时状态则保存在独立实例中。
