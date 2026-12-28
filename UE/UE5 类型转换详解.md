# UE5 类型转换详解

UE5 类型转换是游戏客户端开发中非常高频的知识点，尤其涉及 **UObject、反射系统、蓝图、角色控制、GAS、组件、智能指针以及引擎源码**。

面试中除了问 `Cast<>` 怎么使用，还经常追问以下问题。

- UE 为什么要自己实现 Cast？
- Cast 和 C++ 的 dynamic_cast 有什么区别？
- Cast 底层是如何判断类型的？
- Cast 是否需要遍历继承链？
- Cast 的性能开销大不大？
- CastChecked 在 Shipping 下是否安全？
- IsA、IsChildOf、StaticClass、GetClass 有什么区别？
- 为什么蓝图实现了接口，C++ Cast 却失败？
- Cast 成功是否意味着对象一定有效？

下面结合 UE5 动作游戏客户端开发，从基础使用一直讲到底层实现。

---

# 一、UE5 类型转换总览

## 1.1 常用类型转换方法

| 转换方法 | 中文含义 | 主要用途 | 面试频率 |
|---|---|---|---|
| `Cast<T>()` | 安全类型转换 | UObject 对象转换 | ★★★★★ |
| `CastChecked<T>()` | 带断言的类型转换 | 确定类型正确的场景 | ★★★★★ |
| `ExactCast<T>()` | 精确类型转换 | 要求类型完全一致 | ★★★★ |
| `IsA<T>()` | 对象类型判断 | 判断对象是否属于某个类 | ★★★★★ |
| `IsChildOf()` | 类继承关系判断 | 判断两个类之间的关系 | ★★★★★ |
| `static_cast` | 静态类型转换 | 普通 C++ 类型、数值转换 | ★★★★★ |
| `dynamic_cast` | 动态类型转换 | 标准 C++ 多态类型转换 | ★★★★★ |
| `reinterpret_cast` | 重新解释类型 | 底层内存操作 | ★★★★ |
| `const_cast` | 常量属性转换 | 修改 const 限定 | ★★★ |
| `CastField<T>()` | 反射字段转换 | FProperty 等反射字段 | ★★★★ |
| `StaticCastSharedPtr` | 智能指针静态转换 | TSharedPtr 类型转换 | ★★★ |
| `ImplementsInterface` | 接口实现判断 | C++、蓝图接口调用 | ★★★★★ |

其中最重要的是前五个，以及 UE 的接口转换。

`IsA`、`IsChildOf`、`ImplementsInterface` 属于类型判断方法，本身不返回转换后的对象。

---

# 二、为什么需要类型转换？

假设我们正在开发一款类似鸣潮的动作游戏，有以下角色继承关系。

```mermaid
flowchart TD
    A["UObject<br/>UE 对象基类"] --> B["AActor<br/>场景对象"]
    B --> C["APawn<br/>可被控制的对象"]
    C --> D["ACharacter<br/>角色"]
    D --> E["ACombatCharacter<br/>战斗角色基类"]
    E --> F["APlayerCharacter<br/>玩家角色"]
    E --> G["AEnemyCharacter<br/>敌人角色"]
    G --> H["ABossCharacter<br/>Boss 角色"]
    B --> I["AWeapon<br/>武器"]
    B --> J["AProjectile<br/>投射物"]
    B --> K["AController<br/>控制器"]
    K --> L["APlayerController<br/>玩家控制器"]
```

假设武器进行攻击碰撞检测。

```cpp
FHitResult HitResult;

// 获取攻击命中的对象
AActor* HitActor = HitResult.GetActor();
```

此时，我们只知道命中的是一个 `AActor`。

但它实际上可能是：

- 玩家角色
- 普通怪物
- Boss
- 武器
- 地面
- 可破坏物体
- 场景中的石头

假设敌人类有一个专属方法。

```cpp
class AEnemyCharacter : public ACombatCharacter
{
public:

    // 播放受击动画
    void PlayHitReaction();

    // 减少韧性
    void ReducePoise(float Value);
};
```

直接调用会发生编译错误。

```cpp
AActor* HitActor = HitResult.GetActor();

// 编译错误，AActor 中没有这个方法
HitActor->ReducePoise(100.f);
```

这时候就需要类型转换。

```cpp
AEnemyCharacter* Enemy = Cast<AEnemyCharacter>(HitActor);

if (Enemy)
{
    // 减少敌人韧性
    Enemy->ReducePoise(100.f);

    // 播放受击动画
    Enemy->PlayHitReaction();
}
```

这就是游戏开发中最常见的类型转换场景。

## 2.1 静态类型和动态类型

理解类型转换，需要先理解这两个概念。

```cpp
AActor* Actor = GetWorld()->SpawnActor<ABossCharacter>();
```

假设生成成功。

| 类型 | 当前值 | 含义 |
|---|---|---|
| 静态类型（Static Type） | `AActor*` | 编译器看到的指针类型 |
| 动态类型（Dynamic Type） | `ABossCharacter` | 运行时对象的真实类型 |

虽然变量声明为 `AActor*`，但它实际指向一个 Boss 对象。

```cpp
AActor* Actor = GetWorld()->SpawnActor<ABossCharacter>();

AEnemyCharacter* Enemy = Cast<AEnemyCharacter>(Actor);

ABossCharacter* Boss = Cast<ABossCharacter>(Actor);
```

转换成功后，三个指针都指向同一个对象。

```mermaid
flowchart LR
    A["AActor* Actor"] --> D
    B["AEnemyCharacter* Enemy"] --> D
    C["ABossCharacter* Boss"] --> D

    D["内存中的 ABossCharacter 对象<br/>位置、血量、韧性、技能、阶段"]
```

**Cast 不会创建新对象，不会复制原对象，也不会改变对象的真实类型。**

它只是检查已有对象是否可以通过目标类型进行访问，并返回对应指针。

涉及多重继承和接口时，返回的指针地址可能需要调整，但仍然属于同一个完整对象。

---

# 三、向上转型和向下转型

这是所有类型转换的基础。

## 3.1 向上转型（Upcasting）

子类转换为父类。

```cpp
ABossCharacter* Boss = GetBoss();

// 子类转换为父类
AEnemyCharacter* Enemy = Boss;

ACharacter* Character = Boss;

APawn* Pawn = Boss;

AActor* Actor = Boss;

UObject* Object = Boss;
```

全部可以通过隐式转换完成。

因为 Boss 本身就属于这些父类型。

```mermaid
flowchart BT
    A["ABossCharacter"] --> B["AEnemyCharacter"]
    B --> C["ACombatCharacter"]
    C --> D["ACharacter"]
    D --> E["APawn"]
    E --> F["AActor"]
    F --> G["UObject"]
```

特点如下。

- 编译期间可以确定继承关系。
- 正常的公开、无歧义继承可以直接转换。
- 无须运行时类型检查。
- 不需要使用 Cast。

下面这种写法通常是多余的。

```cpp
ABossCharacter* Boss = GetBoss();

// 没有必要进行运行时类型检查
AActor* Actor = Cast<AActor>(Boss);
```

直接赋值即可。

```cpp
AActor* Actor = Boss;
```

---

## 3.2 向下转型（Downcasting）

父类指针转换为子类指针。

```cpp
AActor* Actor = GetTargetActor();

ABossCharacter* Boss = Cast<ABossCharacter>(Actor);
```

此时需要判断 `Actor` 实际是不是 Boss。

```mermaid
flowchart TD
    A["AActor* Actor"] --> B{"真实对象属于<br/>ABossCharacter 吗？"}
    B -->|是| C["返回 ABossCharacter*"]
    B -->|否| D["返回 nullptr"]
    C --> E["调用 Boss 专属功能"]
    D --> F["跳过 Boss 逻辑"]
```

使用示例。

```cpp
if (ABossCharacter* Boss = Cast<ABossCharacter>(Actor))
{
    // 进入 Boss 第二阶段
    Boss->EnterSecondPhase();
}
```

向下转型是 UE 项目中使用 `Cast` 最主要的场景。

---

## 3.3 横向转换（Cross Casting）

例如两个角色继承同一个父类。

```mermaid
flowchart TD
    A["ACombatCharacter"] --> B["APlayerCharacter"]
    A --> C["AEnemyCharacter"]
```

玩家角色和敌人角色虽然有共同父类，但彼此没有继承关系。

```cpp
ACombatCharacter* Character = GetPlayerCharacter();

AEnemyCharacter* Enemy = Cast<AEnemyCharacter>(Character);
```

如果真实对象是玩家角色，转换就会失败。

```cpp
Enemy == nullptr;
```

如果直接对编译期已知互不兼容的类型进行 Cast，部分 UE5 版本还会给出编译警告或错误。

接口转换是横向转换中常见的应用，后面会单独讲解。

---

# 四、Cast<T> 安全类型转换 ★★★★★

这是 UE5 开发中最重要的类型转换方法。

## 4.1 基本语法

```cpp
目标类型* Result = Cast<目标类型>(源对象指针);
```

例如。

```cpp
AActor* Actor = GetTargetActor();

ACharacter* Character = Cast<ACharacter>(Actor);
```

注意模板参数中不需要写 `*`。

```cpp
// 正确
Cast<ACharacter>(Actor);

// 错误
Cast<ACharacter*>(Actor);
```

`Cast` 会返回目标类型的指针。

官方 API 提供了裸指针、`TObjectPtr`、`TWeakObjectPtr` 等多种重载。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/Cast?lang=en-US\&utm_source=chatgpt.com)

---

## 4.2 Cast 的返回结果

假设有以下继承关系。

```cpp
AActor
    // APawn
    // ACharacter
    // AEnemyCharacter
    // ABossCharacter
```

现在创建一个 Boss。

```cpp
AActor* Actor = GetWorld()->SpawnActor<ABossCharacter>();
```

假设生成成功，执行以下转换。

| 转换操作 | 结果 | 原因 |
|---|---|---|
| `Cast<UObject>(Actor)` | 成功 | 属于 UObject |
| `Cast<AActor>(Actor)` | 成功 | 属于 Actor |
| `Cast<APawn>(Actor)` | 成功 | 继承 Pawn |
| `Cast<ACharacter>(Actor)` | 成功 | 继承 Character |
| `Cast<AEnemyCharacter>(Actor)` | 成功 | 继承 EnemyCharacter |
| `Cast<ABossCharacter>(Actor)` | 成功 | 真实类型 |
| `Cast<APlayerCharacter>(Actor)` | nullptr | 不属于玩家角色 |
| `Cast<AWeapon>(Actor)` | nullptr | 不属于武器 |
| `Cast<APlayerController>(Actor)` | nullptr | 不属于控制器 |

可以总结为：

**只要对象的真实类型是目标类型本身，或者是目标类型的子类，普通 UObject 类之间的 Cast 就可以成功。**

---

## 4.3 Cast 空指针会不会崩溃？

不会。

```cpp
AActor* Actor = nullptr;

ACharacter* Character = Cast<ACharacter>(Actor);
```

结果为：

```cpp
Character == nullptr;
```

但是下面的代码可能崩溃。

```cpp
AActor* Actor = nullptr;

// 转换结果是空指针，继续访问就会出问题
Cast<ACharacter>(Actor)->Jump();
```

推荐直接在 if 中进行转换。

```cpp
if (ACharacter* Character = Cast<ACharacter>(Actor))
{
    Character->Jump();
}
```

注意，空指针和已经释放的悬空指针是两种情况，`Cast` 无法保证安全处理悬空指针。

---

## 4.4 实际项目应用

### 场景一：PlayerController 获取玩家角色

```cpp
void AMyPlayerController::OnAttack()
{
    // 获取当前控制的 Pawn
    APawn* ControlledPawn = GetPawn();

    // 转换成项目中的玩家角色
    APlayerCharacter* Player =
        Cast<APlayerCharacter>(ControlledPawn);

    if (!Player)
    {
        return;
    }

    // 执行普通攻击
    Player->NormalAttack();
}
```

也可以使用 UE 提供的模板方法。

```cpp
if (APlayerCharacter* Player = GetPawn<APlayerCharacter>())
{
    Player->NormalAttack();
}
```

`GetPawn<T>()` 封装了获取 Pawn 和类型转换的操作。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/AController/GetPawn?lang=en-US\&utm_source=chatgpt.com)

### 场景二：组件获取所属角色

```cpp
void UCombatComponent::BeginPlay()
{
    Super::BeginPlay();

    // 获取组件所属 Actor
    AActor* Owner = GetOwner();

    // 判断是否属于战斗角色
    ACombatCharacter* Character =
        Cast<ACombatCharacter>(Owner);

    if (Character)
    {
        // 初始化战斗属性
        Character->InitializeCombat();
    }
}
```

### 场景三：动画蓝图获取角色

```cpp
void UMyAnimInstance::NativeInitializeAnimation()
{
    Super::NativeInitializeAnimation();

    // 获取当前动画实例对应的 Pawn
    APawn* Pawn = TryGetPawnOwner();

    // 缓存角色引用
    OwnerCharacter = Cast<ACombatCharacter>(Pawn);
}
```

成员变量可以定义为：

```cpp
UPROPERTY(Transient)
TObjectPtr<ACombatCharacter> OwnerCharacter;
```

后续在游戏线程更新动画数据时，就可以使用缓存的角色引用。

```cpp
void UMyAnimInstance::NativeUpdateAnimation(float DeltaSeconds)
{
    Super::NativeUpdateAnimation(DeltaSeconds);

    if (!IsValid(OwnerCharacter))
    {
        return;
    }

    // 获取水平移动速度
    Speed = OwnerCharacter->GetVelocity().Size2D();

    // 获取是否处于空中
    bIsInAir =
        OwnerCharacter->GetCharacterMovement()->IsFalling();
}
```

如果使用并行动画更新，则需要通过线程安全的数据传递机制获取角色数据，不能因为 Cast 成功就随意在工作线程访问 Actor。

---

# 五、Cast 底层源码原理 ★★★★★

这是中高级 UE 客户端面试的重点。

## 5.1 Cast 为什么能够知道对象的真实类型？

因为 UE 实现了自己的反射系统（Reflection System）。

每一个 UObject 对象都关联着描述自身类型的 `UClass`。

例如：

```cpp
AActor* Actor = GetWorld()->SpawnActor<ABossCharacter>();
```

内存中的逻辑关系如下。

```mermaid
flowchart LR
    A["Actor 指针<br/>静态类型 AActor*"] --> B["ABossCharacter 实例"]

    B -->|"ClassPrivate"| C["UClass<br/>ABossCharacter"]

    C -->|"SuperStruct"| D["UClass<br/>AEnemyCharacter"]
    D -->|"SuperStruct"| E["UClass<br/>ACombatCharacter"]
    E -->|"SuperStruct"| F["UClass<br/>ACharacter"]
    F -->|"SuperStruct"| G["UClass<br/>APawn"]
    G -->|"SuperStruct"| H["UClass<br/>AActor"]
    H -->|"SuperStruct"| I["UClass<br/>UObject"]
```

UE 可以通过对象关联的 `UClass` 获取以下信息。

- 当前对象属于什么类。
- 当前类继承自哪个父类。
- 当前类有哪些反射属性。
- 当前类有哪些反射函数。
- 当前类实现了哪些接口。
- 当前类有哪些类型标记。

因此 UE 可以基于反射系统完成运行时类型判断。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-object-handling-in-unreal-engine?utm_source=chatgpt.com)

---

## 5.2 UObject 内部的重要成员

源码位置：

```text
Engine/Source/Runtime/CoreUObject/Public/UObject/UObjectBase.h
```

下面是便于理解的简化结构，省略了版本相关的实现细节。

```cpp
class UObjectBase
{
private:

    // 对象标记
    // 例如是否属于 CDO、是否正在销毁等
    EObjectFlags ObjectFlags;

    // 对象在全局 UObject 数组中的索引
    int32 InternalIndex;

    // 当前对象所属的类
    UClass* ClassPrivate;

    // 对象名称
    FName NamePrivate;

    // 对象的 Outer
    UObject* OuterPrivate;

public:

    // 获取对象真实类型
    UClass* GetClass() const
    {
        return ClassPrivate;
    }
};
```

其中与类型转换关系最大的成员就是：

```cpp
UClass* ClassPrivate;
```

假设有两个 Boss 对象。

```cpp
ABossCharacter* Boss1 = SpawnBoss();
ABossCharacter* Boss2 = SpawnBoss();
```

它们分别有自己的血量、位置、技能状态，但如果属于同一个类，就共享同一个 `UClass`。

```mermaid
flowchart TD
    A["Boss1 实例<br/>HP = 1000"] --> C
    B["Boss2 实例<br/>HP = 5000"] --> C
    C["ABossCharacter 的 UClass<br/>类元数据"]
    C --> D["父类信息"]
    C --> E["反射属性"]
    C --> F["反射函数"]
    C --> G["接口信息"]
    C --> H["CDO 类默认对象"]
```

因此：

```cpp
Boss1 != Boss2;

// 如果属于完全相同的运行时类，则为 true
Boss1->GetClass() == Boss2->GetClass();
```

---

## 5.3 Cast 源码入口

主要源码位置：

```text
Engine/Source/Runtime/CoreUObject/Public/Templates/Casts.h
```

相关源码文件如下。

| 源码文件 | 主要作用 |
|---|---|
| `Templates/Casts.h` | Cast、CastChecked、ExactCast |
| `UObject/UObjectBase.h` | UObject 基础成员、GetClass |
| `UObject/UObjectBaseUtility.h` | IsA 等对象类型判断 |
| `UObject/Class.h` | UClass、UStruct、IsChildOf |
| `UObject/Class.cpp` | 类继承关系相关实现 |
| `UObject/ScriptInterface.h` | UE 接口指针 |
| `UObject/Field.h` | 反射字段及字段转换 |

不同 UE5 小版本的模板实现存在差异。以下通过等价的简化代码说明核心原理，方便理解实际源码。

---

## 5.4 Cast 的核心实现

对于普通 UObject 到 UObject 的转换，可以将其核心语义理解成下面这样。

```cpp
template<typename To, typename From>
To* SimpleCast(From* Src)
{
    // 第一步，判断源对象是否为空
    if (Src == nullptr)
    {
        return nullptr;
    }

    // 第二步，获取目标类型的 UClass
    UClass* TargetClass = To::StaticClass();

    // 第三步，判断真实对象是否属于目标类型
    if (Src->IsA(TargetClass))
    {
        // 第四步，已确认继承关系，返回目标类型指针
        return static_cast<To*>(Src);
    }

    // 类型不符合
    return nullptr;
}
```

这个示例适用于具有合法静态转换关系的普通 UObject 类，完整引擎模板还需要处理接口、const、特殊指针等情况。

假设执行：

```cpp
ACharacter* Character = Cast<ACharacter>(Actor);
```

概念上的执行流程如下。

```mermaid
flowchart TD
    A["Cast&lt;ACharacter&gt;(Actor)"] --> B{"Actor 是否为空？"}
    B -->|是| C["返回 nullptr"]
    B -->|否| D["获取目标类<br/>ACharacter::StaticClass()"]
    D --> E["获取真实类<br/>Actor->GetClass()"]
    E --> F{"真实类是目标类<br/>或其子类吗？"}
    F -->|是| G["转换并返回 ACharacter*"]
    F -->|否| C
```

所以 Cast 的关键开销主要来自类型判断。

---

## 5.5 IsA 底层实现

```cpp
Actor->IsA<ACharacter>();
```

在语义上等价于：

```cpp
Actor->IsA(ACharacter::StaticClass());
```

简化实现如下。

```cpp
template<typename T>
bool IsA() const
{
    // 获取目标类描述
    return IsA(T::StaticClass());
}

bool IsA(const UClass* TargetClass) const
{
    // 获取对象的运行时类型
    UClass* ActualClass = GetClass();

    // 判断当前类是否属于目标类的继承体系
    return ActualClass->IsChildOf(TargetClass);
}
```

因此在普通 UObject 类型判断中，可以这样理解调用关系。

```mermaid
flowchart TD
    A["Cast&lt;ACharacter&gt;(Actor)"]
    --> B["Actor->IsA&lt;ACharacter&gt;()"]
    --> C["Actor->GetClass()"]
    C --> D["ActualClass->IsChildOf(TargetClass)"]
    D --> E{"继承关系是否成立？"}
    E -->|成立| F["返回目标类型指针"]
    E -->|不成立| G["返回 nullptr"]
```

完整源码会根据版本、模板类型和编译配置选择具体实现路径。

---

# 六、IsChildOf 底层如何判断继承关系？★★★★★

这里经常会被面试官追问。

假设有以下继承关系。

```cpp
UObject
    // AActor
    // APawn
    // ACharacter
    // ACombatCharacter
    // AEnemyCharacter
    // ABossCharacter
```

现在需要判断：

```cpp
ABossCharacter::StaticClass()->IsChildOf(
    ACharacter::StaticClass()
);
```

引擎中存在两种值得重点理解的继承关系检查思路。

## 6.1 方式一：遍历父类继承链（Outer Walk）

这是比较直观的实现方法。

```cpp
bool IsChildOf(const UStruct* Target) const
{
    // 从当前类开始，不断查找父类
    for (const UStruct* Current = this;
         Current != nullptr;
         Current = Current->GetSuperStruct())
    {
        // 找到目标类型
        if (Current == Target)
        {
            return true;
        }
    }

    // 遍历完所有父类仍然没有找到
    return false;
}
```

执行过程如下。

```mermaid
flowchart TD
    A["ABossCharacter"] -->|"不匹配"| B["AEnemyCharacter"]
    B -->|"不匹配"| C["ACombatCharacter"]
    C -->|"不匹配"| D["ACharacter"]
    D -->|"匹配成功"| E["返回 true"]
    D -.-> F["APawn"]
    F -.-> G["AActor"]
    G -.-> H["UObject"]
```

时间复杂度：

\[
O(H)
\]

其中 \(H\) 是类继承链的深度。

如果目标类型距离当前类型比较远，就可能需要进行多次指针访问和比较。

优点：

- 实现简单。
- 容易维护。
- 可以适应类继承信息发生变化的情况。

缺点：

- 继承层级越深，最坏情况下检查次数越多。
- 存在多次间接内存访问。

---

## 6.2 方式二：继承链数组（Struct Base Chain）

UE 还可以通过预先保存类继承信息，将类型判断优化为常数时间。

相关结构是 `FStructBaseChain`。实际选择哪种实现由引擎版本和编译配置决定，常见配置中编辑器与非编辑器构建可能采用不同路径。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/FStructBaseChain?utm_source=chatgpt.com)

假设 Boss 类提前保存了以下继承链数组。

| 数组下标 | 对应类型 |
|---:|---|
| 0 | UObject |
| 1 | AActor |
| 2 | APawn |
| 3 | ACharacter |
| 4 | ACombatCharacter |
| 5 | AEnemyCharacter |
| 6 | ABossCharacter |

而 ACharacter 的继承深度对应下标 3。

现在判断 Boss 是否继承自 ACharacter。

只需要检查：

```cpp
BossClass->BaseChain[3] == CharacterClass;
```

简化源码如下。

```cpp
bool IsChildOfFast(const FBaseChain& Target) const
{
    // 获取目标类在继承链中的深度
    int32 TargetDepth = Target.Depth;

    // 自己的继承层级不够深，不可能继承目标类
    if (Depth < TargetDepth)
    {
        return false;
    }

    // 直接通过下标判断类型
    return BaseChain[TargetDepth] == &Target;
}
```

图示如下。

```mermaid
flowchart TD
    A["目标类型 ACharacter<br/>继承深度 = 3"]
    B["ABossCharacter 的继承链数组"]
    A --> C["直接访问下标 3"]
    B --> C
    C --> D{"BaseChain[3]<br/>是否等于 ACharacter？"}
    D -->|是| E["返回 true"]
    D -->|否| F["返回 false"]
```

时间复杂度：

\[
O(1)
\]

这里的优化本质上是空间换时间。

提前保存继承信息，减少运行时遍历。

## 6.3 两种方法对比

| 对比项 | 遍历父类链 | 继承链数组 |
|---|---|---|
| 核心原理 | 逐级获取父类 | 按继承深度访问数组 |
| 时间复杂度 | O(H) | O(1) |
| 额外空间 | 较少 | 需要保存祖先信息 |
| 多层继承开销 | 相对更高 | 基本固定 |
| 典型适用环境 | 部分编辑器配置 | 常见非编辑器构建配置 |

因此，面试时不能简单地说 UE 的 Cast 一定会遍历整个继承链，也不能认为所有 Cast 都一定是 O(1)。

---

## 6.4 ClassCastFlags 类型标记优化

UE 反射系统中还有一套常见的快速类型判断机制。

```cpp
EClassCastFlags
```

可以理解为使用二进制位标记一些已知类型。

例如下面是教学用的简化示意。

```cpp
enum EMyCastFlags : uint64
{
    None         = 0,

    Actor        = 1ULL << 0,

    Pawn         = 1ULL << 1,

    Character    = 1ULL << 2,

    Component    = 1ULL << 3,
};
```

假设一个 Character 同时具备以下标记。

```cpp
uint64 Flags = Actor | Pawn | Character;
```

那么判断其是否为 Pawn，只需要：

```cpp
bool bIsPawn = (Flags & Pawn) != 0;
```

对应的核心思想是：

```cpp
bool HasAnyCastFlag(EClassCastFlags Flags) const
{
    return (ClassCastFlags & Flags) != 0;
}
```

UE 的 `UClass` 确实提供了 `HasAnyCastFlag` 方法。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/UObject/UClass/HasAnyCastFlag?application_version=5.5\&utm_source=chatgpt.com)

不过这里需要注意：

- 实际引擎中的标记与上述示例不同。
- 并非每个自定义游戏类都有独立的 CastFlag。
- 并非每次 UObject Cast 都一定通过位运算完成。
- 具体实现取决于目标类型和引擎版本。

---

# 七、CastChecked<T> 带检查的类型转换 ★★★★★

## 7.1 基本用法

```cpp
ACharacter* Character =
    CastChecked<ACharacter>(Actor);
```

它表达了一个很强的程序约束。

**开发者认为这个对象必须属于目标类型，如果不符合，就说明程序出现了逻辑错误。**

例如战斗组件按照设计只能挂载在战斗角色身上。

```cpp
void UCombatComponent::BeginPlay()
{
    Super::BeginPlay();

    // 根据组件设计，Owner 必须是战斗角色
    OwnerCharacter =
        CastChecked<ACombatCharacter>(GetOwner());
}
```

如果策划误将这个组件挂在普通场景 Actor 上，在开启检查的构建中，就会触发错误检查，帮助开发者定位问题。

---

## 7.2 CastChecked 的底层原理

简化逻辑如下。

```cpp
template<typename To, typename From>
To* SimpleCastChecked(From* Src)
{
#if DO_CHECK

    // 在开启检查的构建中验证类型
    To* Result = Cast<To>(Src);

    // 转换失败触发断言
    checkf(Result != nullptr, TEXT("类型转换失败"));

    return Result;

#else

    // 关闭检查时，可能直接执行未经验证的转换
    return static_cast<To*>(Src);

#endif
}
```

这是针对普通继承关系的教学简化代码。

核心区别在于 `DO_CHECK`。

| 构建配置 | 一般情况下的检查行为 |
|---|---|
| Debug | 开启 |
| Development | 开启 |
| Test | 通常关闭 |
| Shipping | 通常关闭 |

项目可以通过构建配置改变检查行为。

**在关闭检查的构建中，不能依赖 CastChecked 帮你拦截错误类型。**

---

## 7.3 NullAllowed 和 NullChecked

`CastChecked` 支持指定是否允许源对象为空。

```cpp
enum ECastCheckedType
{
    NullAllowed,
    NullChecked
};
```

实际调用使用 `ECastCheckedType::` 命名空间限定。

### NullChecked

```cpp
ACharacter* Character =
    CastChecked<ACharacter>(
        Actor,
        ECastCheckedType::NullChecked
    );
```

语义上要求：

- Actor 不能为空。
- Actor 必须符合目标类型。

### NullAllowed

```cpp
ACharacter* Character =
    CastChecked<ACharacter>(
        Actor,
        ECastCheckedType::NullAllowed
    );
```

语义上允许：

- Actor 为空。
- 如果 Actor 非空，就必须符合目标类型。

官方通过这一枚举区分空指针是否允许。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/UObject/ECastCheckedType__Type?application_version=5.5\&utm_source=chatgpt.com)

| 输入情况 | Cast | CastChecked 默认 | CastChecked NullAllowed |
|---|---|---|---|
| 正确类型 | 成功 | 成功 | 成功 |
| 子类类型 | 成功 | 成功 | 成功 |
| 空指针 | nullptr | 触发检查 | 允许为空 |
| 错误类型 | nullptr | 触发检查 | 触发检查 |

上表描述的是开启检查时的正常语义。

另外，Epic 的 UE-297173 记录了 UE5.5～5.7 中关闭检查后，`CastChecked` 配合 `NullAllowed` 在接口转换场景可能崩溃的问题，该问题标记为已修复，目标修复版本为 5.8。使用相关版本时建议提前处理空指针。[issues.unrealengine.com](https://issues.unrealengine.com/issue/UE-297173?utm_source=chatgpt.com)

---

## 7.4 哪些场景适合 CastChecked？

### 适合使用

明确的程序内部约束。

```cpp
// 该技能按照设计只能由 Boss 使用
ABossCharacter* Boss =
    CastChecked<ABossCharacter>(AvatarActor);
```

前提是系统已经保证技能与角色的匹配关系。

### 不适合使用

碰撞检测返回的对象。

```cpp
// 危险，攻击可能打到墙壁或者地面
AEnemyCharacter* Enemy =
    CastChecked<AEnemyCharacter>(HitResult.GetActor());
```

应该使用：

```cpp
if (AEnemyCharacter* Enemy =
    Cast<AEnemyCharacter>(HitResult.GetActor()))
{
    Enemy->PlayHitReaction();
}
```

其他需要谨慎使用的场景包括：

- 网络同步过来的可选对象。
- 尚未初始化完成的 Pawn。
- 玩家锁定目标。
- 场景搜索结果。
- 异步加载结果。
- 策划配置的可变类型资源。

---

# 八、ExactCast<T> 精确类型转换 ★★★★

## 8.1 基本用法

```cpp
ACharacter* Character =
    ExactCast<ACharacter>(Actor);
```

`ExactCast` 要求对象的实际类型与目标类型完全一致。

它不接受目标类型的子类。

这是它与普通 Cast 最大的区别。

---

## 8.2 原理

简化实现如下。

```cpp
template<typename To, typename From>
To* SimpleExactCast(From* Src)
{
    // 空指针检查
    if (!Src)
    {
        return nullptr;
    }

    // 直接比较 UClass 指针
    if (Src->GetClass() == To::StaticClass())
    {
        return static_cast<To*>(Src);
    }

    return nullptr;
}
```

核心就是这一句。

```cpp
Src->GetClass() == To::StaticClass()
```

不需要判断整个继承关系。

官方 `ExactCast` 同样包含裸指针、弱指针和对象指针等重载。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/ExactCast?lang=en-US\&utm_source=chatgpt.com)

---

## 8.3 Cast 和 ExactCast 对比

假设：

```cpp
AActor* Actor = GetWorld()->SpawnActor<ABossCharacter>();
```

执行以下操作。

```cpp
// 成功
Cast<ACharacter>(Actor);

// 成功
Cast<AEnemyCharacter>(Actor);

// 成功
Cast<ABossCharacter>(Actor);

// 失败，因为真实类型是 ABossCharacter
ExactCast<ACharacter>(Actor);

// 失败
ExactCast<AEnemyCharacter>(Actor);

// 成功
ExactCast<ABossCharacter>(Actor);
```

| 目标类型 | Cast | ExactCast |
|---|---|---|
| UObject | 成功 | 失败 |
| AActor | 成功 | 失败 |
| APawn | 成功 | 失败 |
| ACharacter | 成功 | 失败 |
| AEnemyCharacter | 成功 | 失败 |
| ABossCharacter | 成功 | 成功 |

---

## 8.4 ExactCast 最容易踩的蓝图问题

假设有以下继承关系。

```mermaid
flowchart TD
    A["ACharacter<br/>C++"] --> B["AEnemyCharacter<br/>C++"]
    B --> C["ABossCharacter<br/>C++"]
    C --> D["BP_FireBoss_C<br/>蓝图生成类"]
```

现在场景中放置的是一个 `BP_FireBoss`。

```cpp
AActor* Actor = GetBossActor();
```

执行转换。

```cpp
// 成功
ABossCharacter* Boss1 =
    Cast<ABossCharacter>(Actor);

// 失败，返回 nullptr
ABossCharacter* Boss2 =
    ExactCast<ABossCharacter>(Actor);
```

因为：

```cpp
Actor->GetClass();
```

得到的是：

```cpp
BP_FireBoss_C
```

而：

```cpp
ABossCharacter::StaticClass();
```

得到的是：

```cpp
ABossCharacter
```

它们属于两个不同的 `UClass`。

所以对于大量使用蓝图派生类的商业项目，普通 Gameplay 业务很少需要使用 `ExactCast`。

---

# 九、IsA、IsChildOf、GetClass、StaticClass 的区别 ★★★★★

这几个方法是 UE 面试中的高频组合题。

## 9.1 StaticClass()

获取指定类型对应的 `UClass`。

```cpp
UClass* Class1 = AActor::StaticClass();

UClass* Class2 = ACharacter::StaticClass();

UClass* Class3 = ABossCharacter::StaticClass();
```

特点：

- 属于静态方法。
- 不需要对象实例。
- 获取指定类型对应的类描述。
- 常用于类型判断、对象创建和反射。

```cpp
ACharacter::StaticClass();
```

返回类型为：

```cpp
UClass*
```

---

## 9.2 GetClass()

获取某个实例的真实运行时类型。

```cpp
AActor* Actor = GetBossActor();

UClass* ActualClass = Actor->GetClass();
```

假设实际对象为 `BP_FireBoss`。

```cpp
UE_LOG(
    LogTemp,
    Warning,
    TEXT("真实类型 = %s"),
    *Actor->GetClass()->GetName()
);
```

输出可能是：

```text
真实类型 = BP_FireBoss_C
```

### StaticClass 和 GetClass 的区别

```cpp
AActor* Actor = GetWorld()->SpawnActor<ABossCharacter>();
```

| 表达式 | 返回的类型描述 |
|---|---|
| `AActor::StaticClass()` | AActor |
| `ACharacter::StaticClass()` | ACharacter |
| `ABossCharacter::StaticClass()` | ABossCharacter |
| `Actor->GetClass()` | ABossCharacter |
| `Actor->StaticClass()` | AActor |

最后一个非常容易出现在面试中。

```cpp
Actor->StaticClass();
```

虽然通过对象指针调用，但 `StaticClass()` 是静态方法，因此这里由指针的静态类型决定。

推荐始终使用类名调用。

```cpp
AActor::StaticClass();
```

---

## 9.3 IsA()

判断某个对象是否属于指定类型或其子类。

```cpp
if (Actor && Actor->IsA<ACharacter>())
{
    // Actor 属于角色类型
}
```

也可以写成：

```cpp
if (Actor && Actor->IsA(ACharacter::StaticClass()))
{
}
```

返回值为：

```cpp
bool
```

适合只关心对象类型，不需要访问子类专属成员的场景。

例如：

```cpp
// 普通攻击不能对友方玩家生效的简化示例
if (HitActor && HitActor->IsA<APlayerCharacter>())
{
    return;
}
```

实际多人项目通常还需要结合阵营和队伍关系进行判断。

---

## 9.4 IsChildOf()

判断一个类是否为另一个类本身或其子类。

```cpp
UClass* BossClass = ABossCharacter::StaticClass();

bool bResult = BossClass->IsChildOf(
    ACharacter::StaticClass()
);
```

结果为：

```cpp
true
```

注意它包含类型本身。

```cpp
ACharacter::StaticClass()->IsChildOf(
    ACharacter::StaticClass()
);

// true
```

官方 API 对 `IsA` 和 `IsChildOf` 的用途进行了明确区分。针对类之间的继承关系，应当使用 `IsChildOf`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/UObjectBaseUtility/IsA?utm_source=chatgpt.com)

### 实际应用：验证技能配置

```cpp
UClass* SkillClass = GetConfiguredSkillClass();

// 判断配置的类是否属于 GameplayAbility
if (SkillClass &&
    SkillClass->IsChildOf(UGameplayAbility::StaticClass()))
{
    // 配置的技能类型合法
}
```

---

## 9.5 UClass 本身也是 UObject

这是比较容易混淆的地方。

```mermaid
flowchart TD
    A["UObject"] --> B["UField"]
    B --> C["UStruct"]
    C --> D["UClass"]
    D --> E["UBlueprintGeneratedClass"]

    A --> F["AActor"]
    F --> G["APawn"]
    G --> H["ACharacter"]
```

一个 `UClass` 对象描述了某个类，但它自身也属于 UObject 体系。

例如：

```cpp
UClass* CharacterClass = ACharacter::StaticClass();
```

这里的 `CharacterClass` 描述的是角色类型，它本身属于类描述对象。

```cpp
// 获取类描述对象自身的类型
UClass* MetaClass = CharacterClass->GetClass();
```

对于原生 `ACharacter` 的类描述，通常得到的是 `UClass` 对应的类型描述。

所以要判断配置的类是否能够生成 Character，应使用：

```cpp
CharacterClass->IsChildOf(ACharacter::StaticClass());
```

不能把类描述对象当作角色实例使用。

---

## 9.6 五种方法总结

| 方法 | 操作对象 | 返回值 | 是否包含子类 |
|---|---|---|---|
| `Cast<T>(Obj)` | 对象实例 | T* | 是 |
| `ExactCast<T>(Obj)` | 对象实例 | T* | 否 |
| `Obj->IsA<T>()` | 对象实例 | bool | 是 |
| `Class->IsChildOf()` | 类描述 | bool | 是 |
| `Obj->GetClass()` | 对象实例 | UClass* | 获取真实类型 |
| `T::StaticClass()` | 指定类型 | UClass* | 获取指定类型 |

可以这样记忆。

- 想拿到子类指针，使用 `Cast`。
- 只想知道是不是某种对象，使用 `IsA`。
- 想判断两个类的继承关系，使用 `IsChildOf`。
- 想获取实例的真实类型，使用 `GetClass`。
- 想获取指定类型的信息，使用 `StaticClass`。
- 想判断类型是否完全相同，使用 `ExactCast` 或比较 `UClass` 指针。

---

# 十、UE5 Cast 和 C++ 四种强制类型转换 ★★★★★

标准 C++ 主要提供四种显式类型转换运算符。

```cpp
static_cast
dynamic_cast
reinterpret_cast
const_cast
```

UE 的 `Cast` 是引擎基于自身类型系统实现的模板工具。

---

## 10.1 static_cast 静态类型转换

`static_cast` 主要依赖编译期类型关系进行转换。

### 数值类型转换

```cpp
float Damage = 123.89f;

// 转换成整数，小数部分被截断
int32 FinalDamage = static_cast<int32>(Damage);

// 结果为 123
```

### 枚举类型转换

```cpp
enum class ECombatState : uint8
{
    Idle,
    Attack,
    Dodge,
    Hit,
    Dead
};
```

```cpp
ECombatState State = ECombatState::Attack;

// 枚举转整数
uint8 Value = static_cast<uint8>(State);

// 整数转枚举
ECombatState NewState =
    static_cast<ECombatState>(Value);
```

需要注意，整数转换成枚举时，不会自动验证该值是否对应已定义的枚举项。

### 父子类转换

```cpp
AActor* Actor = GetTargetActor();

ACharacter* Character =
    static_cast<ACharacter*>(Actor);
```

这段代码具有风险。

因为编译器只知道 `ACharacter` 继承自 `AActor`，无法保证 Actor 当前真的指向一个 Character。

假设真实对象是武器。

```cpp
AActor* Actor = GetWeaponActor();

// 错误的向下转型，产生未定义行为
ACharacter* Character =
    static_cast<ACharacter*>(Actor);
```

`static_cast` 不会自动帮你返回 nullptr。

### Cast 和 static_cast 对比

| 对比项 | Cast | static_cast |
|---|---|---|
| 运行时类型检查 | 有 | 普通向下转型没有 |
| 类型错误 | 返回 nullptr | 可能产生未定义行为 |
| 支持蓝图派生类判断 | 支持 | 无反射类型判断 |
| 支持数值转换 | 不适用 | 支持 |
| 支持普通 C++ 类型 | 有限 | 支持 |
| 典型用途 | UObject 类型转换 | 明确的静态转换 |

对于类型不确定的 UObject 向下转型，优先使用 `Cast`。

---

## 10.2 dynamic_cast 动态类型转换

标准 C++ 提供的运行时多态类型转换。

依赖 RTTI。

RTTI 的全称是：

**Run-Time Type Information（运行时类型信息）**

普通 C++ 示例：

```cpp
class Animal
{
public:

    // 提供虚函数，使其成为多态类型
    virtual ~Animal() = default;
};

class Dog : public Animal
{
public:

    void Bark()
    {
    }
};

class Cat : public Animal
{
};
```

```cpp
Cat CatObject;

Animal* AnimalPtr = &CatObject;

// 检查真实对象是否为 Dog
Dog* DogPtr = dynamic_cast<Dog*>(AnimalPtr);

// 类型不匹配，返回 nullptr
```

### UE 为什么不直接使用 dynamic_cast？

UE 项目通常默认关闭标准 C++ RTTI，同时引擎具有自己的反射系统。

UE 还需要处理：

- UObject 的运行时类型。
- 蓝图生成的类。
- UE 接口。
- 编辑器反射信息。
- 引擎自身的类型判断与构建机制。

这些需求已经可以通过 `UClass` 等机制完成。

此外，UE 的部分版本和头文件环境会对 UObject 的 `dynamic_cast` 进行重定向，使其使用引擎反射机制。对于普通 C++ 多态类型，关闭 RTTI 时依然可能无法使用标准动态向下转换。[Epic Developer Community](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/integrating-third-party-libraries-into-unreal-engine?utm_source=chatgpt.com)

### Cast 和 dynamic_cast 对比

| 对比项 | UE Cast | 标准 dynamic_cast |
|---|---|---|
| 类型信息来源 | UE 反射系统 | C++ RTTI |
| 核心依赖 | UClass 等元数据 | 编译器运行时类型信息 |
| UObject | 推荐使用 | UE 中通常不直接使用 |
| 普通 C++ 多态类 | 一般不支持 | 支持 |
| 蓝图派生类型信息 | 支持 | 原生 C++ RTTI 无法完整表达 |
| 指针转换失败 | nullptr | nullptr |
| 引用转换失败 | 常规 Cast 返回指针 | 抛出 std::bad_cast |
| 运行时开销 | 取决于反射检查路径 | 取决于编译器与继承结构 |

不要简单回答 UE Cast 一定比所有 dynamic_cast 更快，性能还与具体类型、编译器实现和运行环境有关。

---

## 10.3 reinterpret_cast 重新解释类型

`reinterpret_cast` 通常用于底层内存操作。

例如查看整数的字节表示。

```cpp
uint32 Value = 0x12345678;

// 将整数地址视为字节地址
const uint8* Data =
    reinterpret_cast<const uint8*>(&Value);

// 查看内存中的第一个字节
uint8 FirstByte = Data[0];
```

常见用途：

- 网络数据处理。
- 二进制文件处理。
- 底层内存操作。
- 第三方 SDK 接口。
- 平台相关代码。

绝对不要使用它处理普通 UObject 类型转换。

```cpp
AActor* Actor = GetWeaponActor();

// 极其危险，无类型检查
ACharacter* Character =
    reinterpret_cast<ACharacter*>(Actor);
```

即使编译成功，对象的内存布局也可能完全不符合目标类型。

尤其在涉及多重继承和接口时，还可能丢失必要的指针偏移调整。

对于简单的数据位模式复制，通常可以考虑使用符合类型规则的 `FMemory::Memcpy` 等方法。

---

## 10.4 const_cast 常量属性转换

用于添加或移除类型的 const、volatile 限定。

```cpp
int32 Value = 100;

const int32* ReadOnlyPtr = &Value;

// 移除指针指向类型的 const 限定
int32* WritablePtr =
    const_cast<int32*>(ReadOnlyPtr);

*WritablePtr = 200;
```

因为原始对象本身不是 const，所以这里允许修改。

但下面的行为是错误的。

```cpp
const int32 Value = 100;

int32* Ptr = const_cast<int32*>(&Value);

// 原对象本身是 const，修改它产生未定义行为
*Ptr = 200;
```

### UE 开发中的 const 转换

```cpp
const AActor* Actor = GetTargetActor();

// 保留 const 属性
const ACharacter* Character =
    Cast<ACharacter>(Actor);
```

现代 UE5 的 Cast 模板会保留相应的 const 限定。

不要为了调用非 const 方法而随意移除 const，优先检查接口设计是否合理。

---

## 10.5 五种转换方法综合对比

| 方法 | 运行时类型检查 | 主要使用场景 | 风险 |
|---|---|---|---|
| `Cast` | 有 | UE 对象类型转换 | 低，需处理失败 |
| `static_cast` | 通常无 | 数值、明确的继承转换 | 中 |
| `dynamic_cast` | 动态向下转换有 | C++ 多态类型 | 较低 |
| `reinterpret_cast` | 无 | 内存解释 | 极高 |
| `const_cast` | 无 | 修改 cv 限定 | 较高 |

---

# 十一、UE5 接口类型转换 ★★★★★

接口转换在商业动作游戏开发中非常重要。

尤其是伤害系统、交互系统、锁定系统和 GAS。

## 11.1 为什么需要接口？

假设玩家的一次攻击可能命中：

- 普通怪物。
- Boss。
- 可破坏木箱。
- 可破坏石墙。
- 场景机关。

如果使用大量 Cast：

```cpp
if (AEnemyCharacter* Enemy =
    Cast<AEnemyCharacter>(Target))
{
    Enemy->ReceiveDamage(100.f);
}
else if (ADestructibleBox* Box =
    Cast<ADestructibleBox>(Target))
{
    Box->ReceiveDamage(100.f);
}
else if (ADestructibleWall* Wall =
    Cast<ADestructibleWall>(Target))
{
    Wall->ReceiveDamage(100.f);
}
```

每增加一种受击对象，就可能需要修改攻击逻辑。

更合理的设计是提供统一受击接口。

```mermaid
flowchart TD
    A["攻击系统"] --> B["IDamageable<br/>可受伤接口"]

    B --> C["普通怪物"]
    B --> D["Boss"]
    B --> E["可破坏木箱"]
    B --> F["可破坏石墙"]

    C --> G["扣血、播放受击动画"]
    D --> H["扣血、削韧、阶段判断"]
    E --> I["破碎、掉落物品"]
    F --> J["破坏场景结构"]
```

---

## 11.2 定义 UE 接口

```cpp
#pragma once

#include "CoreMinimal.h"
#include "UObject/Interface.h"
#include "Damageable.generated.h"

// 提供 UE 反射信息
UINTERFACE(BlueprintType, Blueprintable)
class UDamageable : public UInterface
{
    GENERATED_BODY()
};

// 定义实际接口方法
class IDamageable
{
    GENERATED_BODY()

public:

    // 允许 C++ 实现，同时允许蓝图重写
    UFUNCTION(BlueprintNativeEvent, BlueprintCallable)
    void ReceiveDamage(float Damage);
};
```

这里有两个类型。

| 类型 | 作用 |
|---|---|
| `UDamageable` | 提供 UE 反射和接口类型描述 |
| `IDamageable` | 定义 C++ 接口方法 |

注意，对于接口的 Cast，一般使用 `I` 开头的类型。

---

## 11.3 C++ 类实现接口

```cpp
UCLASS()
class AEnemyCharacter
    : public ACharacter
    , public IDamageable
{
    GENERATED_BODY()

public:

    virtual void ReceiveDamage_Implementation(
        float Damage
    ) override;

private:

    float Health = 1000.f;
};
```

```cpp
void AEnemyCharacter::ReceiveDamage_Implementation(
    float Damage)
{
    // 扣除血量
    Health = FMath::Max(0.f, Health - Damage);

    UE_LOG(
        LogTemp,
        Log,
        TEXT("受到伤害 = %.2f"),
        Damage
    );
}
```

现在可以进行接口转换。

```cpp
IDamageable* Damageable =
    Cast<IDamageable>(Target);
```

如果目标类在 C++ 继承体系中实现了这个接口，则可以获得对应的原生接口指针。

---

## 11.4 为什么接口转换可能需要调整指针地址？

因为 C++ 类可以通过多重继承实现多个接口。

```cpp
class AEnemyCharacter
    : public ACharacter
    , public IDamageable
    , public ILockable
{
};
```

一个对象的内存布局可以简化理解成这样。

| 示例内存地址 | 内存区域 |
|---|---|
| 0x1000 | ACharacter 基类部分 |
| 0x1600 | IDamageable 接口子对象 |
| 0x1608 | ILockable 接口子对象 |
| 0x1610 | AEnemyCharacter 自定义成员 |

上述地址仅用于示意，实际布局由编译器和类定义决定。

执行：

```cpp
AEnemyCharacter* Enemy = GetEnemy();

IDamageable* Damageable =
    Cast<IDamageable>(Enemy);

ILockable* Lockable =
    Cast<ILockable>(Enemy);
```

三个指针可能对应不同的内存地址，但都属于同一个完整对象。

UE 的原生接口转换可以根据接口元数据、指针偏移等信息找到正确的接口地址。

这也是不能随意使用 `reinterpret_cast` 转换接口的重要原因。

---

## 11.5 为什么蓝图实现接口后 Cast 可能失败？

这是非常高频的 UE 面试题。

假设存在下面两种实现方式。

### 情况一：C++ 继承接口

```cpp
class AEnemyCharacter
    : public ACharacter
    , public IDamageable
{
};
```

执行：

```cpp
Cast<IDamageable>(Enemy);
```

可以成功获取原生接口指针。

### 情况二：只在蓝图中添加接口

假设：

```cpp
class ADestructibleBox : public AActor
{
};
```

C++ 类没有继承 `IDamageable`。

策划在 `BP_DestructibleBox` 的 Class Settings（类设置）中添加了 `Damageable` 接口。

此时：

```cpp
Target->GetClass()->ImplementsInterface(
    UDamageable::StaticClass()
);

// true
```

但是：

```cpp
Cast<IDamageable>(Target);

// nullptr
```

原因是蓝图能够通过反射系统实现接口行为，但原生 C++ 对象布局中没有对应的 `IDamageable` 子对象，因此无法返回有效的 C++ 接口指针。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/interfaces-in-unreal-engine?utm_source=chatgpt.com)

---

## 11.6 同时兼容蓝图和 C++ 的正确写法

对于 `BlueprintNativeEvent` 或 `BlueprintImplementableEvent` 接口方法，推荐使用以下方式。

```cpp
void ApplyDamageToTarget(AActor* Target, float Damage)
{
    // 检查对象生命周期
    if (!IsValid(Target))
    {
        return;
    }

    // 判断是否实现了受伤接口
    if (Target->GetClass()->ImplementsInterface(
        UDamageable::StaticClass()))
    {
        // 调用 UHT 生成的接口分发函数
        IDamageable::Execute_ReceiveDamage(
            Target,
            Damage
        );
    }
}
```

也可以简写成：

```cpp
if (IsValid(Target) &&
    Target->Implements<UDamageable>())
{
    IDamageable::Execute_ReceiveDamage(
        Target,
        100.f
    );
}
```

`Execute_XXX` 能够正确分发到 C++ 实现或蓝图实现。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/interfaces-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

| 方法 | C++ 实现接口 | 仅蓝图实现接口 |
|---|---|---|
| `Cast<IDamageable>` | 支持 | 失败 |
| `ImplementsInterface` | 支持 | 支持 |
| `Implements<UDamageable>` | 支持 | 支持 |
| `Execute_ReceiveDamage` | 支持 | 支持 |

这部分建议重点掌握。

---

# 十二、TObjectPtr、TWeakObjectPtr、TSoftObjectPtr 类型转换

UE5 大量使用对象指针包装类型。

不同指针有不同的生命周期管理方式。

## 12.1 TObjectPtr 类型转换

```cpp
UPROPERTY()
TObjectPtr<AActor> TargetActor;
```

可以直接转换。

```cpp
ACharacter* Character =
    Cast<ACharacter>(TargetActor);
```

也可以显式获取裸指针。

```cpp
ACharacter* Character =
    Cast<ACharacter>(TargetActor.Get());
```

一般情况下，两种写法都可以使用。

`TObjectPtr` 配合 `UPROPERTY`，适合保存需要由 GC 追踪的 UObject 成员引用。

---

## 12.2 TWeakObjectPtr 类型转换

弱引用常用于：

- 战斗锁定目标。
- AI 仇恨目标。
- 临时攻击目标。
- 异步回调中的对象引用。
- 不希望延长生命周期的对象。

```cpp
TWeakObjectPtr<AActor> LockTarget;
```

使用时：

```cpp
if (AEnemyCharacter* Enemy =
    Cast<AEnemyCharacter>(LockTarget.Get()))
{
    // 当前锁定目标仍然有效，并且属于敌人
    Enemy->ShowTargetIndicator();
}
```

也可以在支持对应重载的版本中直接写：

```cpp
AEnemyCharacter* Enemy =
    Cast<AEnemyCharacter>(LockTarget);
```

弱指针的 `.Get()` 会检查它所引用的对象是否仍然有效。

### 为什么弱指针能够判断对象是否被销毁？

概念上，弱指针保存类似下面的信息。

```cpp
struct FWeakObjectPtr
{
    // UObject 在全局对象数组中的索引
    int32 ObjectIndex;

    // 对象序列号
    int32 ObjectSerialNumber;
};
```

当某个 UObject 被释放后，即使对象数组位置被新对象复用，也可以通过序列号判断其是否还是原来的对象。

---

## 12.3 TSoftObjectPtr 类型转换

软引用通常用于资源管理。

```cpp
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UObject> SkillAsset;
```

如果资源已经加载，可以直接获取并转换。

```cpp
UAnimMontage* Montage =
    Cast<UAnimMontage>(SkillAsset.Get());
```

但如果资源还未加载：

```cpp
SkillAsset.Get();
```

可能返回空指针。

此时 Cast 也会返回 nullptr。

```cpp
// 同步加载资源，可能阻塞游戏线程
UObject* Asset = SkillAsset.LoadSynchronous();

UAnimMontage* Montage =
    Cast<UAnimMontage>(Asset);
```

商业项目一般会在角色创建、技能预加载或者战斗准备阶段使用异步加载，避免战斗过程中同步加载造成卡顿。

如果已知资源类型，可以直接定义：

```cpp
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UAnimMontage> AttackMontage;
```

这样加载后就无须额外转换。

```cpp
UAnimMontage* Montage = AttackMontage.Get();
```

UE 官方对象指针指南也区分了强引用、弱引用和按需加载的软引用用途。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 12.4 TSharedPtr 类型转换

`TSharedPtr` 主要用于普通 C++ 对象，例如 Slate、编辑器工具、非 UObject 数据结构。

```cpp
class FCombatData
{
public:

    virtual ~FCombatData() = default;
};

class FAttackData : public FCombatData
{
public:

    float Damage = 100.f;
};
```

创建智能指针。

```cpp
TSharedPtr<FCombatData> Data =
    MakeShared<FAttackData>();
```

转换：

```cpp
TSharedPtr<FAttackData> AttackData =
    StaticCastSharedPtr<FAttackData>(Data);
```

常见方法：

| 方法 | 用途 |
|---|---|
| `StaticCastSharedPtr` | TSharedPtr 静态类型转换 |
| `StaticCastSharedRef` | TSharedRef 静态类型转换 |
| `ConstCastSharedPtr` | 修改智能指针的 const 限定 |
| `ConstCastSharedRef` | 修改共享引用的 const 限定 |

这些静态转换不会替你验证对象的动态类型，使用前需要确保转换关系成立。

UE 的一般智能指针库与 UObject 的 GC 管理体系有各自的使用范围。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/smart-pointers-in-unreal-engine?utm_source=chatgpt.com)

不要使用以下方式管理 UObject。

```cpp
// 错误的生命周期管理方式
TSharedPtr<ACharacter> Character;
```

UObject 通常使用其专用的对象引用类型管理。

---

# 十三、UClass、TSubclassOf 和对象实例的转换

这部分与技能系统、角色配置、资源加载关系非常密切。

## 13.1 TSubclassOf 是什么？

```cpp
UPROPERTY(EditAnywhere)
TSubclassOf<AEnemyCharacter> EnemyClass;
```

表示可以配置一个：

- `AEnemyCharacter` 类型。
- 继承自 AEnemyCharacter 的其他 C++ 类型。
- 继承自 AEnemyCharacter 的蓝图生成类。

它保存的是类引用。

```mermaid
flowchart TD
    A["TSubclassOf&lt;AEnemyCharacter&gt;"] --> B["UClass<br/>BP_FireBoss_C"]
    B --> C["CDO<br/>默认血量、默认属性"]
    B --> D["SpawnActor"]
    D --> E["Boss 实例 1"]
    D --> F["Boss 实例 2"]
```

---

## 13.2 如何获取 UClass？

```cpp
UClass* Class = EnemyClass.Get();
```

判断配置是否合法：

```cpp
if (Class &&
    Class->IsChildOf(AEnemyCharacter::StaticClass()))
{
}
```

如果已经正确使用 `TSubclassOf<AEnemyCharacter>`，其本身就提供了相应的类型约束，正常业务往往只需判断是否为空。

---

## 13.3 如何从类获取对象？

需要生成实例。

```cpp
if (EnemyClass)
{
    AEnemyCharacter* Enemy =
        GetWorld()->SpawnActor<AEnemyCharacter>(
            EnemyClass,
            SpawnLocation,
            SpawnRotation
        );
}
```

对于普通 UObject，可以使用 `NewObject`。

```cpp
UMySkillData* SkillData =
    NewObject<UMySkillData>(this);
```

---

## 13.4 如何获取 CDO？

CDO 的全称是 Class Default Object（类默认对象）。

```cpp
if (EnemyClass)
{
    const AEnemyCharacter* DefaultEnemy =
        EnemyClass.GetDefaultObject();

    if (DefaultEnemy)
    {
        // 读取类默认配置
        float DefaultHealth =
            DefaultEnemy->GetMaxHealth();
    }
}
```

如果是确定的 C++ 类型：

```cpp
const AEnemyCharacter* CDO =
    GetDefault<AEnemyCharacter>();
```

CDO 用于保存类默认属性，不应将其当作场景中正在战斗的角色实例。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/GetDefault?utm_source=chatgpt.com)

| 类型 | 表示的内容 |
|---|---|
| `AEnemyCharacter*` | 一个角色对象 |
| `UClass*` | 一个类的描述信息 |
| `TSubclassOf<AEnemyCharacter>` | 受类型约束的类引用 |
| `TSoftClassPtr<AEnemyCharacter>` | 可延迟加载的类引用 |
| `GetDefaultObject()` | 获取类默认对象 |
| `SpawnActor()` | 创建场景 Actor 实例 |
| `Cast()` | 转换已有对象的访问类型 |

---

# 十四、CastField<T> 反射字段转换

这是阅读 UE5 引擎源码时经常碰到的转换方式。

## 14.1 为什么 FProperty 不能直接使用 Cast？

UE5 中的大部分反射属性已经使用 `FField` 类型体系。

```mermaid
flowchart TD
    A["FField"] --> B["FProperty"]
    B --> C["FNumericProperty"]
    C --> D["FIntProperty"]
    C --> E["FFloatProperty"]
    B --> F["FBoolProperty"]
    B --> G["FStructProperty"]
    B --> H["FObjectPropertyBase"]
    H --> I["FObjectProperty"]
```

例如：

```cpp
UPROPERTY(EditAnywhere)
float Health;
```

反射系统使用 `FFloatProperty` 等类型描述该属性。

由于 `FProperty` 属于 `FField` 体系，应该使用对应的字段转换方法。

```cpp
CastField<FFloatProperty>(Property);
```

---

## 14.2 实际应用：获取角色血量属性

```cpp
void PrintHealth(UObject* Object)
{
    if (!IsValid(Object))
    {
        return;
    }

    // 获取名为 Health 的反射属性
    FProperty* Property =
        Object->GetClass()->FindPropertyByName(
            TEXT("Health")
        );

    // 判断该属性是否为 float 类型
    FFloatProperty* FloatProperty =
        CastField<FFloatProperty>(Property);

    if (FloatProperty)
    {
        // 从对象实例中读取实际属性值
        float Health =
            FloatProperty->GetPropertyValue_InContainer(
                Object
            );

        UE_LOG(
            LogTemp,
            Log,
            TEXT("当前生命值 = %.2f"),
            Health
        );
    }
}
```

常用反射属性转换如下。

| 属性类型 | 转换方法 |
|---|---|
| int32 | `CastField<FIntProperty>` |
| float | `CastField<FFloatProperty>` |
| double | `CastField<FDoubleProperty>` |
| bool | `CastField<FBoolProperty>` |
| FString | `CastField<FStrProperty>` |
| FName | `CastField<FNameProperty>` |
| FText | `CastField<FTextProperty>` |
| 结构体 | `CastField<FStructProperty>` |
| UObject 引用 | `CastField<FObjectPropertyBase>` |
| 数组 | `CastField<FArrayProperty>` |
| Map | `CastField<FMapProperty>` |

同样还有带检查的 `CastFieldChecked`。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/CastFieldChecked?utm_source=chatgpt.com)

---

# 十五、USTRUCT 能不能使用 Cast？

一般不能。

例如：

```cpp
USTRUCT()
struct FAttackData
{
    GENERATED_BODY()

    UPROPERTY()
    float Damage;
};
```

虽然 `FAttackData` 具有 UE 反射信息，但它并不继承 UObject。

因此下面的写法不成立。

```cpp
FAttackData* Data = nullptr;

// 错误，普通 USTRUCT 实例不属于 UObject
Cast<FAttackData>(Data);
```

## 15.1 UCLASS 和 USTRUCT 类型信息区别

| 对比项 | UCLASS | USTRUCT |
|---|---|---|
| 类型描述 | UClass | UScriptStruct |
| 静态获取方法 | `StaticClass()` | `StaticStruct()` |
| UObject 基类 | 有 | 普通结构体没有 |
| 实例 GetClass | 支持 | 普通结构体没有 |
| Cast | 支持 | 普通结构体不支持 |
| 生命周期 | UObject 管理体系 | 由其使用方式决定 |

```cpp
UClass* CharacterClass =
    ACharacter::StaticClass();

UScriptStruct* AttackStruct =
    FAttackData::StaticStruct();
```

## 15.2 FInstancedStruct 类型转换

如果需要在数据驱动系统中存储不同类型的结构体，可以考虑 `FInstancedStruct`。

例如攻击配置、Buff 配置、技能效果参数。

```cpp
FInstancedStruct SkillData;

// 初始化为攻击配置
SkillData.InitializeAs<FAttackData>();
```

获取具体类型：

```cpp
const FAttackData* AttackData =
    SkillData.GetPtr<FAttackData>();

if (AttackData)
{
    float Damage = AttackData->Damage;
}
```

类型不符合时，`GetPtr` 会返回 nullptr。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/StructUtils/FInstancedStruct/GetPtr?application_version=5.5\&utm_source=chatgpt.com)

这种方式比较适合具有多种派生数据类型的技能配置系统。

---

# 十六、Cast 成功是否意味着对象有效？★★★★★

**不一定。**

这是 UObject 生命周期与类型系统结合的高频面试题。

## 16.1 Cast 主要检查类型

```cpp
ACharacter* Character =
    Cast<ACharacter>(Actor);
```

它主要关心：

- 源对象指针是否为空。
- 真实类型是否满足目标类型要求。

它不能全面保证：

- 对象没有进入销毁流程。
- 对象没有被标记为垃圾。
- 对象已经完成初始化。
- 对象仍然处于正常游戏状态。
- 对象可以被当前线程安全访问。

---

## 16.2 nullptr 和 IsValid 的区别

```cpp
if (Actor)
{
}
```

这里只检查指针是否为空。

```cpp
if (IsValid(Actor))
{
}
```

UE 的全局 `IsValid` 会进一步判断该 UObject 是否处于可用状态，包括是否为空以及是否被标记为待销毁或垃圾。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/UObject/IsValid?application_version=5.5\&utm_source=chatgpt.com)

例如：

```cpp
ACharacter* Character = GetEnemyCharacter();

Character->Destroy();
```

执行 `Destroy()` 后，外部持有的指针不一定立即变成 nullptr。

```cpp
if (Character)
{
    // 指针有可能仍然非空
}
```

这也是游戏开发中经常出现的问题。

---

## 16.3 推荐写法

如果获取的是一个正常受管理，但可能处于销毁状态的对象引用：

```cpp
void AttackTarget(AActor* Target)
{
    // 检查对象是否可用
    if (!IsValid(Target))
    {
        return;
    }

    // 检查是否为敌人
    AEnemyCharacter* Enemy =
        Cast<AEnemyCharacter>(Target);

    if (!Enemy)
    {
        return;
    }

    // 判断业务状态
    if (Enemy->IsDead())
    {
        return;
    }

    Enemy->PlayHitReaction();
}
```

这里包含三层检查。

| 检查 | 负责解决的问题 |
|---|---|
| `IsValid` | 对象生命周期是否允许访问 |
| `Cast` | 目标类型是否正确 |
| `IsDead` | 游戏业务状态是否允许受击 |

另外，`IsValid` 也无法安全修复一个已经释放、来源不可靠的悬空裸指针。

长期保存的对象引用应当通过合适的 `UPROPERTY`、`TObjectPtr`、`TWeakObjectPtr` 等方式管理。

---

# 十七、蓝图 Cast To 的底层原理

蓝图中的：

```text
Cast To BP_PlayerCharacter
```

与 C++ 的 `Cast<APlayerCharacter>` 在使用语义上非常接近。

## 17.1 蓝图执行流程

```mermaid
flowchart TD
    A["Get Player Pawn"] --> B["Cast To BP_PlayerCharacter"]
    B -->|"转换成功"| C["As BP Player Character"]
    B -->|"Cast Failed"| D["执行失败分支"]
    C --> E["调用玩家攻击方法"]
```

对应 C++ 逻辑：

```cpp
APawn* Pawn =
    UGameplayStatics::GetPlayerPawn(this, 0);

if (APlayerCharacter* Player =
    Cast<APlayerCharacter>(Pawn))
{
    // 转换成功
    Player->NormalAttack();
}
else
{
    // Cast Failed
}
```

两者目标类可能不同，蓝图节点可以针对具体蓝图生成类进行检查，而上述 C++ 示例检查的是原生玩家角色类。

蓝图的动态转换节点对应 `UK2Node_DynamicCast`，经过蓝图编译后由相应的运行时机制执行类型判断。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/casting-quick-start-guide-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

---

## 17.2 为什么蓝图中大量 Cast 可能导致资源加载问题？

这是商业项目性能优化中的重点。

假设有一个普通 UI 蓝图。

```mermaid
flowchart TD
    A["WBP_MainHUD"] -->|"Cast To"| B["BP_PlayerCharacter"]

    B --> C["角色骨骼模型"]
    B --> D["角色动画蓝图"]
    B --> E["武器蓝图"]
    B --> F["技能资源"]

    F --> G["技能特效"]
    F --> H["技能音效"]
    F --> I["技能 Montage"]
```

如果 `WBP_MainHUD` 直接包含了针对 `BP_PlayerCharacter` 的 Cast 节点，就可能形成对该蓝图类资产的硬引用。

如果该角色蓝图还硬引用了大量其他资源，那么加载 HUD 时可能产生连锁加载。

Epic 官方接口指南也明确提到了蓝图类转换可能带来的额外资源加载依赖。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/interface-quick-start-guide-in-unreal-engine?utm_source=chatgpt.com)

这里需要区分两种性能开销。

| 开销 | 原因 |
|---|---|
| CPU 类型判断开销 | 运行时执行类型检查 |
| 内存、加载开销 | 蓝图之间形成硬引用依赖 |

很多时候，更值得关注的是资源依赖关系。

### 优化方式

- 转换成轻量级 C++ 基类。
- 使用蓝图接口。
- 通过组件提供功能。
- 使用事件委托。
- 使用软引用管理大型资产。
- 使用 Reference Viewer（引用查看器）检查依赖。
- 使用 Size Map（资源大小映射）分析资源占用。

接口本身也需要合理设计。如果接口参数直接引用了很重的蓝图资源，同样可能引入依赖。

---

# 十八、Cast 性能开销大不大？★★★★★

## 18.1 单次 Cast 的主要成本

对于常见 UObject 转换，主要涉及：

1. 判断源对象是否为空。
2. 获取对象所属的 UClass。
3. 获取目标类的类型信息。
4. 进行继承关系或类型标记判断。
5. 返回对应类型指针。

普通 Cast 通常不会：

- 创建 UObject。
- 分配新的角色实例。
- 复制整个对象。
- 主动进行 GC。
- 搜索整个场景。
- 自动加载软引用资源。

所以正常 Gameplay 业务中的偶尔 Cast，一般没有必要刻意优化。

---

## 18.2 每帧执行大量 Cast

假设有 1000 个怪物。

每个怪物每帧进行 10 次类型转换。

游戏运行在 60 FPS。

那么每秒会进行：

\[
1000\times10\times60=600000
\]

即每秒 60 万次类型转换。

如果这些转换还伴随着：

- 查找组件。
- 查找控制器。
- 蓝图虚拟机执行。
- 获取属性。
- 多次访问不连续内存。

就可能产生值得优化的累计开销。

例如下面这种代码。

```cpp
void UCombatComponent::TickComponent(
    float DeltaTime,
    ELevelTick TickType,
    FActorComponentTickFunction* ThisTickFunction)
{
    Super::TickComponent(
        DeltaTime,
        TickType,
        ThisTickFunction
    );

    // 每一帧重复转换
    ACombatCharacter* Character =
        Cast<ACombatCharacter>(GetOwner());

    if (Character)
    {
        Character->UpdateCombat();
    }
}
```

如果 Owner 生命周期内不会变化，就可以考虑缓存。

---

## 18.3 优化方案一：缓存转换结果

头文件：

```cpp
UPROPERTY(Transient)
TObjectPtr<ACombatCharacter> OwnerCharacter;
```

初始化时：

```cpp
void UCombatComponent::BeginPlay()
{
    Super::BeginPlay();

    // 只在初始化时转换一次
    OwnerCharacter =
        Cast<ACombatCharacter>(GetOwner());
}
```

后续使用：

```cpp
if (IsValid(OwnerCharacter))
{
    OwnerCharacter->UpdateCombat();
}
```

适合缓存的对象通常包括：

- 组件所属角色。
- 稳定的战斗组件。
- 角色移动组件。
- 生命周期稳定的属性组件。
- 已完成初始化的角色专属对象。

对于可能发生变化的引用，需要在适当时机重新获取。

例如：

- PlayerController 切换 Pawn。
- 玩家角色死亡重生。
- 玩家切换角色。
- GAS 的 AvatarActor 发生变化。
- 动画实例重新初始化。

---

## 18.4 优化方案二：避免先 IsA 再 Cast

不推荐：

```cpp
if (Actor && Actor->IsA<ACharacter>())
{
    ACharacter* Character =
        Cast<ACharacter>(Actor);

    Character->Jump();
}
```

这里表达了两次重复的类型判断，虽然编译器有机会优化。

推荐：

```cpp
if (ACharacter* Character =
    Cast<ACharacter>(Actor))
{
    Character->Jump();
}
```

如果只需要判断类型：

```cpp
if (Actor && Actor->IsA<ACharacter>())
{
    ++CharacterCount;
}
```

---

## 18.5 优化方案三：通过架构减少类型转换

假设技能系统设计成这样。

```cpp
if (APlayerCharacter* Player = Cast<APlayerCharacter>(Target))
{
    Player->ApplyDamage(Damage);
}
else if (AEnemyCharacter* Enemy = Cast<AEnemyCharacter>(Target))
{
    Enemy->ApplyDamage(Damage);
}
else if (ADestructibleBox* Box = Cast<ADestructibleBox>(Target))
{
    Box->ApplyDamage(Damage);
}
```

可以考虑采用：

| 方案 | 适合场景 |
|---|---|
| 公共父类 | 有共同继承关系的角色 |
| Interface 接口 | 不同类型对象具有相同行为 |
| ActorComponent | 可复用功能模块 |
| Delegate 委托 | 状态变化、事件通知 |
| GAS | 技能、属性和效果管理 |
| GameplayTag | 战斗状态、行为条件判断 |

最终是否需要优化，应通过 Unreal Insights 等工具进行实际测量。

---

# 十九、结合 GAS 讲解类型转换

这是 UE 动作游戏客户端开发中非常常见的实际应用。

## 19.1 从 GameplayAbility 获取角色

```cpp
void UGA_NormalAttack::StartAttack()
{
    // 获取技能实际作用的角色
    AActor* AvatarActor =
        GetAvatarActorFromActorInfo();

    // 转换为战斗角色
    ACombatCharacter* Character =
        Cast<ACombatCharacter>(AvatarActor);

    if (!IsValid(Character))
    {
        return;
    }

    Character->PlayAttackMontage();
}
```

这里的 `AvatarActor` 可能是玩家角色，也可能是怪物角色。

使用公共战斗基类，就可以复用技能逻辑。

---

## 19.2 OwnerActor 和 AvatarActor 的转换区别

假设将 ASC（AbilitySystemComponent，能力系统组件）挂载在 PlayerState 上。

```mermaid
flowchart TD
    A["APlayerState<br/>OwnerActor"] --> B["AbilitySystemComponent"]
    B --> C["GameplayAbility"]
    B --> D["AttributeSet"]
    B --> E["APlayerCharacter<br/>AvatarActor"]
```

此时：

```cpp
AActor* OwnerActor =
    GetOwningActorFromActorInfo();

AActor* AvatarActor =
    GetAvatarActorFromActorInfo();
```

获取玩家状态：

```cpp
AMyPlayerState* PS =
    Cast<AMyPlayerState>(OwnerActor);
```

获取实际执行技能的角色：

```cpp
APlayerCharacter* Player =
    Cast<APlayerCharacter>(AvatarActor);
```

如果错误地写成：

```cpp
APlayerCharacter* Player =
    Cast<APlayerCharacter>(OwnerActor);
```

那么在 OwnerActor 是 PlayerState 的架构下，就会转换失败。

这是 GAS 开发中非常常见的问题。

---

## 19.3 获取目标身上的 ASC

不能直接这样写：

```cpp
// 错误，Actor 和 Component 没有对应的继承关系
Cast<UAbilitySystemComponent>(TargetActor);
```

因为 ASC 是组件，Actor 持有组件属于组合关系。

```mermaid
flowchart TD
    A["ACharacter"] -->|"拥有组件"| B["UAbilitySystemComponent"]
    A -->|"拥有组件"| C["UCharacterMovementComponent"]
    A -->|"拥有组件"| D["USkeletalMeshComponent"]
```

可以使用：

```cpp
UAbilitySystemComponent* ASC =
    TargetActor->FindComponentByClass<
        UAbilitySystemComponent
    >();
```

但如果 ASC 挂在 PlayerState，这种查找方式就可能找不到。

更通用的 GAS 写法是：

```cpp
UAbilitySystemComponent* ASC =
    UAbilitySystemBlueprintLibrary::
        GetAbilitySystemComponent(TargetActor);
```

并在相应角色类中正确实现 `IAbilitySystemInterface`，返回该角色实际使用的 ASC。

官方文档也明确说明，角色使用的 ASC 可以存在于其他 Actor 上，例如 Pawn 使用 PlayerState 上的 ASC。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/IAbilitySystemInterface/GetAbilitySystemComponent?lang=en-US\&utm_source=chatgpt.com)

---

# 二十、UE 类型转换最容易出现的错误

## 错误一：把持有关系当成继承关系

```cpp
// 错误
Cast<ACharacter>(PlayerController);
```

PlayerController 控制着 Character，但它本身不属于 Character 类型。

正确写法：

```cpp
ACharacter* Character =
    Cast<ACharacter>(PlayerController->GetPawn());
```

类似地：

```cpp
// 获取角色移动组件
UCharacterMovementComponent* Movement =
    Character->GetCharacterMovement();

// 获取角色控制器
APlayerController* PC =
    Cast<APlayerController>(
        Character->GetController()
    );

// 获取角色 PlayerState
AMyPlayerState* PS =
    Character->GetPlayerState<AMyPlayerState>();
```

---

## 错误二：没有判断 Cast 返回值

```cpp
// 危险
Cast<AEnemyCharacter>(Actor)->Attack();
```

正确写法：

```cpp
if (AEnemyCharacter* Enemy =
    Cast<AEnemyCharacter>(Actor))
{
    Enemy->Attack();
}
```

---

## 错误三：头文件只有前向声明

```cpp
class AEnemyCharacter;
```

随后直接使用：

```cpp
AEnemyCharacter* Enemy =
    Cast<AEnemyCharacter>(Actor);
```

可能出现模板编译错误。

原因是 Cast 的模板实例化通常需要目标类型的完整定义，以获取类型信息和检查相关继承关系。

解决方法是在 `.cpp` 中包含对应头文件。

```cpp
#include "EnemyCharacter.h"
```

---

## 错误四：使用 Cast 判断对象是否已经死亡

```cpp
if (Cast<AEnemyCharacter>(Target))
{
    // 错误理解，能够转换不代表还活着
}
```

角色死亡后仍然可能保留完整的对象实例，例如继续播放死亡动画。

应该额外判断战斗状态。

```cpp
if (AEnemyCharacter* Enemy =
    Cast<AEnemyCharacter>(Target))
{
    if (IsValid(Enemy) && !Enemy->IsDead())
    {
        Enemy->Attack();
    }
}
```

---

## 错误五：期望 Cast 自动查找对象

```cpp
ACharacter* Character =
    Cast<ACharacter>(SomeOtherActor);
```

Cast 不会：

- 自动找到玩家角色。
- 自动查找 Owner。
- 自动获取 Pawn。
- 自动搜索某个组件。
- 自动根据名字寻找对象。

它只对传入的对象进行类型转换。

---

# 二十一、UE5 类型转换高频面试题及答案

## 1. UE 的 Cast 底层原理是什么？

**面试频率：★★★★★**

UE Cast 基于自身反射系统实现运行时类型判断。

每个 UObject 都持有对应的 UClass 类型信息。普通对象转换时，引擎可以通过 GetClass 获取实际类型，通过 StaticClass 获取目标类型，再利用 IsA、IsChildOf 等机制判断继承关系。

类型兼容时返回目标类型指针，否则返回 nullptr。

具体实现还可能使用继承链数组、类型标记以及接口相关的类型转换逻辑。

---

## 2. Cast 会不会创建新的对象？

**面试频率：★★★★★**

不会。

Cast 只是改变访问已有对象时使用的指针类型。

对象本身的内存、成员变量、运行时类型和生命周期均不会因为普通 Cast 而改变。

---

## 3. UE 为什么不直接使用 dynamic_cast？

**面试频率：★★★★★**

UE 一般默认关闭标准 C++ RTTI，引擎自身通过 UObject、UClass 等机制实现运行时类型识别。

UE Cast 可以与蓝图生成类、UE 接口和反射系统统一工作，因此在 UObject 类型转换中通常优先使用 Cast。

---

## 4. Cast 和 static_cast 的区别是什么？

**面试频率：★★★★★**

Cast 会进行 UE 运行时类型判断，类型不匹配时返回 nullptr。

static_cast 在普通父类向子类转换时不会检查对象的真实动态类型。如果实际对象不符合要求，就可能产生未定义行为。

在不确定 UObject 真实类型的情况下，应优先使用 Cast。

---

## 5. Cast 和 CastChecked 有什么区别？

**面试频率：★★★★★**

Cast 允许转换失败，通过 nullptr 告知调用者。

CastChecked 表示调用方认为转换必须成立，在开启检查时，错误类型会触发断言等失败检查。

Shipping 等关闭检查的构建中不能依赖 CastChecked 检查非法输入。

---

## 6. Cast 和 ExactCast 有什么区别？

**面试频率：★★★★**

Cast 允许目标类型及其子类。

ExactCast 要求对象的实际 UClass 与目标类型完全一致。

例如一个蓝图继承自 ACharacter，那么 Cast 到 ACharacter 可以成功，ExactCast 到 ACharacter 则会失败。

---

## 7. Cast 的时间复杂度是多少？

**面试频率：★★★★★**

取决于具体的类型判断实现。

- 父类链遍历通常为 O(H)。
- 基于继承链数组的判断通常为 O(1)。
- 类型标记检查通常为 O(1)。
- 精确类指针比较通常为 O(1)。

接口转换还可能涉及接口信息查询以及指针调整。

因此需要结合引擎版本、构建配置和转换类型进行分析。

---

## 8. IsA 和 IsChildOf 的区别是什么？

**面试频率：★★★★★**

IsA 用于判断对象实例是否属于某个类型。

IsChildOf 用于判断一个类是否等于或继承自另一个类。

```cpp
// 对象判断
Actor->IsA<ACharacter>();

// 类判断
Actor->GetClass()->IsChildOf(
    ACharacter::StaticClass()
);
```

---

## 9. GetClass 和 StaticClass 的区别是什么？

**面试频率：★★★★★**

GetClass 获取对象真实的运行时类型。

StaticClass 获取指定类型对应的 UClass。

前者需要对象实例，后者通过类名静态调用。

---

## 10. 为什么蓝图实现了接口，但 Cast 返回 nullptr？

**面试频率：★★★★★**

因为仅在蓝图中实现接口时，原生 C++ 对象布局中可能没有对应接口的子对象。

UE 可以通过反射系统识别该类实现了接口，但无法返回对应的原生 C++ 接口指针。

应使用：

```cpp
Target->Implements<UDamageable>();

IDamageable::Execute_ReceiveDamage(Target, Damage);
```

---

## 11. Cast 成功是否代表对象有效？

**面试频率：★★★★★**

不能保证。

Cast 主要负责类型兼容性判断，对象仍然可能处于销毁流程或业务无效状态。

需要根据需求结合 `IsValid`、弱引用以及具体的游戏状态判断。

---

## 12. USTRUCT 可以使用 Cast 吗？

**面试频率：★★★★**

一般不能。

USTRUCT 实例通常不继承 UObject，虽然具有 `UScriptStruct` 反射信息，但不具备 UObject 实例的类型转换机制。

如果使用 `FInstancedStruct` 保存结构体数据，可以通过 `GetPtr<T>()` 等方法进行带类型检查的访问。

---

## 13. Cast 会影响游戏性能吗？怎么优化？

**面试频率：★★★★★**

单次普通 Cast 的开销一般比较小。

大量怪物每帧重复执行 Cast 时，可能产生累计 CPU 开销。蓝图之间针对具体蓝图类的 Cast 还可能形成资源硬引用，引发额外加载。

常见优化手段包括：

- 缓存稳定的转换结果。
- 减少无意义的重复类型判断。
- 使用公共父类和接口。
- 使用组件化设计。
- 合理管理蓝图资源依赖。
- 通过 Unreal Insights 实测性能。

---

## 14. 为什么 Actor 不能 Cast 成自己的 Component？

**面试频率：★★★★**

因为 Actor 和 Component 属于组合关系。

Cast 只能处理兼容的类型关系以及受支持的接口转换，无法通过 Cast 获取一个对象内部持有的另一个对象。

需要使用 `FindComponentByClass` 或具体组件的 Getter。

---

## 15. Cast 后修改成员变量，原对象会发生变化吗？

**面试频率：★★★★**

会。

```cpp
AActor* Actor = GetEnemyActor();

AEnemyCharacter* Enemy =
    Cast<AEnemyCharacter>(Actor);

if (Enemy)
{
    Enemy->SetHealth(100.f);
}
```

Actor 和 Enemy 指向同一个完整对象，因此通过 Enemy 修改的数据就是原对象的数据。

---

# 二十二、最终总结：实际开发应该怎么选？

```mermaid
flowchart TD
    A["需要进行类型处理"] --> B{"处理的是什么？"}

    B -->|"UObject 实例"| C{"需要获取目标指针吗？"}
    B -->|"UClass"| D["IsChildOf"]
    B -->|"FProperty"| E["CastField"]
    B -->|"普通 C++ 类型"| F["选择 C++ 转换运算符"]
    B -->|"蓝图或 C++ 接口"| G["ImplementsInterface<br/>配合 Execute_"]

    C -->|"只需要判断"| H["IsA"]
    C -->|"需要指针"| I{"是否要求完全一致？"}

    I -->|"是"| J["ExactCast"]
    I -->|"否"| K{"类型是否由程序保证？"}

    K -->|"允许转换失败"| L["Cast"]
    K -->|"明确的内部约束"| M["CastChecked"]
```

最后记住下面这张表，基本能够覆盖绝大多数 UE5 客户端业务开发场景。

| 开发需求 | 推荐方法 |
|---|---|
| 子类转父类 | 直接赋值 |
| 父类转子类 | `Cast<T>()` |
| 确定类型必须正确 | `CastChecked<T>()` |
| 不允许任何子类 | `ExactCast<T>()` |
| 判断对象类型 | `IsA<T>()` |
| 判断类继承关系 | `IsChildOf()` |
| 获取真实类型 | `GetClass()` |
| 获取指定类型信息 | `StaticClass()` |
| 判断对象生命周期有效性 | `IsValid()` |
| C++ 原生接口指针 | `Cast<IXXX>()` |
| 兼容蓝图接口调用 | `Implements + Execute_` |
| 反射属性类型转换 | `CastField<T>()` |
| 普通枚举、数值转换 | `static_cast` |
| 智能指针静态转换 | `StaticCastSharedPtr` |
| 动态结构体数据访问 | `FInstancedStruct::GetPtr<T>()` |
| 获取 Actor 身上的组件 | `FindComponentByClass<T>()` |
| 获取控制器控制的角色 | `GetPawn<T>()` |

**对于中高级 UE5 游戏客户端岗位，最需要深入掌握的内容是 Cast 与反射系统的关系、IsChildOf 的底层优化、CastChecked 的构建差异、蓝图接口转换、UObject 生命周期，以及蓝图 Cast 产生的资源依赖问题。**
