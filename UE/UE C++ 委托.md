# **UE C++ 委托（Delegate）详解**

在 Unreal Engine 中，**委托（Delegate）是一种对函数进行绑定、存储和间接调用的机制**，可以理解为 UE 对 C++ 函数指针、回调机制以及观察者模式的一种封装。

委托在 UE 游戏客户端开发中非常常见，例如：

- 战斗系统：角色受伤、死亡、技能释放结束。
- UI 系统：血量变化、金币变化、背包数据更新。
- GAS 系统：属性变化、GameplayTag 变化、Ability 结束。
- 动画系统：Montage 播放结束、动画混合结束。
- 资源管理：异步资源加载完成。
- 输入系统：按键事件回调。
- 定时器系统：Timer 到期后执行指定函数。

下面从基本原理、委托分类、绑定方式、底层实现、生命周期管理、项目应用以及高频面试题几个方面进行讲解。

# **一、为什么需要委托？**

## **1. 不使用委托的情况**

假设角色受到伤害后，需要通知其他模块。

```
void AMyCharacter::TakeDamageInternal(float Damage)
{
    Health -= Damage;

    // 更新血量UI
    HealthWidget->UpdateHealth(Health);

    // 通知音效系统
    AudioManager->PlayDamageSound();

    // 通知特效系统
    EffectManager->PlayDamageEffect();

    // 通知任务系统
    QuestManager->OnCharacterDamaged();
}
```

这种设计存在以下问题：

- 角色必须知道 UI、音效、特效、任务系统的存在。
- 模块之间耦合度过高。
- 每增加一个监听伤害事件的模块，就需要修改角色代码。
- 不利于功能扩展和模块复用。

## **2. 使用委托的情况**

```
void AMyCharacter::TakeDamageInternal(float Damage)
{
    Health -= Damage;

    // 广播血量变化事件
    OnHealthChanged.Broadcast(Health);
}
```

其他模块只需要提前绑定 `OnHealthChanged` 委托，就可以在血量变化时收到通知。

<img width="735" height="608" alt="image" src="https://github.com/user-attachments/assets/ffb2f193-4c30-44f3-b85c-4d4b5c16d708" />

这就是委托的核心作用：**将事件的触发者与事件的处理者解耦。**

多播委托尤其适合实现观察者模式（Observer Pattern）。

# **二、UE 委托的四种类型**

UE 委托可以从两个维度进行分类：

- **单播与多播**：能够绑定一个函数，还是多个函数。
- **普通与动态**：是否支持 UE 反射系统和序列化。

<img width="741" height="484" alt="image" src="https://github.com/user-attachments/assets/ded583ed-2ae4-443e-a68e-9a2f09adf294" />

|特性|普通单播|普通多播|动态单播|动态多播|
|---|---|---|---|---|
|绑定函数数量|1|多个|1|多个|
|支持返回值|是|否|是|否|
|支持反射|否|否|是|是|
|蓝图交互|否|否|支持|支持|
|支持序列化绑定|否|否|是|是|
|支持 Lambda 直接绑定|是|是|否|否|
|相对调用开销|较低|较低|较高|较高|
|执行方式|Execute|Broadcast|Execute|Broadcast|

动态委托可以通过函数名称定位函数，并支持反射和序列化，但调用开销通常高于普通委托。

# **三、单播委托（Single-cast Delegate）**

单播委托最多只能绑定一个函数，适用于一对一的回调机制。

## **1. 声明单播委托**

```
// 无参数、无返回值
DECLARE_DELEGATE(FMyDelegate);

// 一个参数
DECLARE_DELEGATE_OneParam(FDamageDelegate, float);

// 两个参数
DECLARE_DELEGATE_TwoParams(
    FHealthDelegate,
    float,
    float
);

// 有返回值、无参数
DECLARE_DELEGATE_RetVal(bool, FCanAttackDelegate);

// 有返回值、一个参数
DECLARE_DELEGATE_RetVal_OneParam(
    bool,
    FCheckDamageDelegate,
    float
);
```

注意：这些宏声明的是一个**委托类型**，并不是委托对象。

```
// 声明委托类型
DECLARE_DELEGATE_OneParam(FDamageDelegate, float);

// 创建委托对象
FDamageDelegate DamageDelegate;
```

类似于：

```
class FDamageDelegate
{
    // ...
};

// 创建类的实例
FDamageDelegate DamageDelegate;
```

## **2. 单播委托完整使用流程**

```
DECLARE_DELEGATE_OneParam(FDamageDelegate, float);

class AMyCharacter : public ACharacter
{
    GENERATED_BODY()

public:

    // 委托对象
    FDamageDelegate DamageDelegate;

    // 被绑定的回调函数
    void HandleDamage(float Damage);

    virtual void BeginPlay() override;
};
```

```
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    // ① 绑定委托
    DamageDelegate.BindUObject(
        this,
        &AMyCharacter::HandleDamage
    );

    // ② 执行委托
    DamageDelegate.ExecuteIfBound(100.0f);

    // ③ 解除绑定
    DamageDelegate.Unbind();
}

void AMyCharacter::HandleDamage(float Damage)
{
    UE_LOG(LogTemp, Warning,
        TEXT("受到伤害：%f"), Damage);
}
```

输出：

```
受到伤害：100.000000
```

## **3. BindUObject 中的两个参数是什么？**

```
DamageDelegate.BindUObject(
    this,
    &AMyCharacter::HandleDamage
);
```

|参数|含义|
|---|---|
|`this`|指向当前 AMyCharacter 对象的指针|
|`&AMyCharacter::HandleDamage`|AMyCharacter 类的成员函数指针|

为什么既需要对象指针，又需要成员函数指针？

因为同一个类可以创建多个对象，而成员函数指针并不指定具体调用哪个对象。

```
AMyCharacter* CharacterA;
AMyCharacter* CharacterB;

// 调用A角色的函数
Delegate.BindUObject(
    CharacterA,
    &AMyCharacter::HandleDamage
);

// 改为调用B角色的函数
Delegate.BindUObject(
    CharacterB,
    &AMyCharacter::HandleDamage
);
```

<img width="734" height="458" alt="image" src="https://github.com/user-attachments/assets/098c5cee-a1e3-4f82-a0ef-2f7943523924" />

## **4. Execute 和 ExecuteIfBound 的区别**

```
// 直接执行，要求委托已经有效绑定
DamageDelegate.Execute(100.0f);

// 判断是否存在有效绑定
if (DamageDelegate.IsBound())
{
    DamageDelegate.Execute(100.0f);
}

// 检查有效绑定后再执行
DamageDelegate.ExecuteIfBound(100.0f);
```

|方法|作用|
|---|---|
|`Execute()`|直接执行委托|
|`ExecuteIfBound()`|存在有效绑定才执行|
|`IsBound()`|检查委托是否存在有效绑定|
|`Unbind()`|解除当前绑定|

注意，`ExecuteIfBound()` 并不能检测 `BindRaw` 绑定的裸指针是否已经成为悬空指针。

## **5. 带返回值的单播委托**

例如，攻击系统需要询问当前角色能否攻击。

```
// 返回值为bool，参数为float
DECLARE_DELEGATE_RetVal_OneParam(
    bool,
    FCanAttackDelegate,
    float
);

FCanAttackDelegate CanAttackDelegate;
```

```
bool AMyCharacter::CheckCanAttack(float Cost)
{
    // 判断当前体力是否满足消耗要求
    return Stamina >= Cost;
}
```

```
CanAttackDelegate.BindUObject(
    this,
    &AMyCharacter::CheckCanAttack
);

// 带返回值的委托通常先判断IsBound
bool bCanAttack = false;

if (CanAttackDelegate.IsBound())
{
    bCanAttack = CanAttackDelegate.Execute(20.0f);
}
```

## **6. 重复绑定会怎样？**

```
Delegate.BindUObject(this, &AMyCharacter::FuncA);
Delegate.BindUObject(this, &AMyCharacter::FuncB);
Delegate.BindUObject(this, &AMyCharacter::FuncC);

Delegate.Execute();
```

最终只会执行 `FuncC`。

因为单播委托只能保存一个绑定，后一次绑定会替换前一次绑定。

# **四、单播委托的各种绑定方式（重点）**

这是 UE C++ 委托中最重要、也是面试经常考察的内容。

|绑定方法|绑定目标|生命周期检测|
|---|---|---|
|`BindStatic`|全局函数、静态成员函数|不需要对象|
|`BindRaw`|普通 C++ 对象成员函数|不支持|
|`BindUObject`|UObject 对象成员函数|UObject 弱引用|
|`BindSP`|共享指针管理的对象|共享指针弱引用|
|`BindLambda`|Lambda 表达式|不自动检测捕获对象|
|`BindWeakLambda`|与 UObject 关联的 Lambda|UObject 弱引用|
|`BindSPLambda`|与共享指针对象关联的 Lambda|共享指针弱引用|
|`BindUFunction`|通过名称绑定 UFUNCTION|UObject 弱引用|
|`BindDynamic`|动态委托绑定 UFUNCTION|UObject 弱引用|

## **1. BindStatic —— 绑定静态函数**

用于绑定：

- 全局函数。
- 静态成员函数。

```
DECLARE_DELEGATE_OneParam(FDamageDelegate, float);

// 全局函数
void HandleDamage(float Damage)
{
    UE_LOG(LogTemp, Warning,
        TEXT("Damage: %f"), Damage);
}

FDamageDelegate Delegate;

// 绑定全局函数
Delegate.BindStatic(&HandleDamage);

Delegate.ExecuteIfBound(100.0f);
```

也可以绑定静态成员函数。

```
class FDamageHelper
{
public:

    static void HandleDamage(float Damage)
    {
        // 处理伤害
    }
};

Delegate.BindStatic(&FDamageHelper::HandleDamage);
```

### **BindStatic 可以省略 & 吗？**

可以，对于能够明确匹配的普通函数或静态成员函数：

```
Delegate.BindStatic(&HandleDamage);

// 等价写法
Delegate.BindStatic(HandleDamage);
```

因为普通函数名可以隐式转换为函数指针。

但是非静态成员函数指针不同：

```
// 正确
Delegate.BindUObject(
    this,
    &AMyCharacter::HandleDamage
);

// 错误：非静态成员函数不能这样省略&
Delegate.BindUObject(
    this,
    AMyCharacter::HandleDamage
);
```

## **2. BindRaw —— 绑定普通 C++ 对象**

Raw 表示 Raw Pointer（原始指针、裸指针）。

```
class FDamageCalculator
{
public:

    void HandleDamage(float Damage)
    {
        UE_LOG(LogTemp, Warning,
            TEXT("Damage: %f"), Damage);
    }
};
```

```
FDamageCalculator* Calculator =
    new FDamageCalculator();

FDamageDelegate Delegate;

// 使用裸指针绑定
Delegate.BindRaw(
    Calculator,
    &FDamageCalculator::HandleDamage
);

Delegate.ExecuteIfBound(100.0f);

// 必须保证解除绑定后再释放对象
Delegate.Unbind();

delete Calculator;
Calculator = nullptr;
```

### **BindRaw 的危险之处**

```
Delegate.BindRaw(
    Calculator,
    &FDamageCalculator::HandleDamage
);

// 销毁对象
delete Calculator;
Calculator = nullptr;

// 危险：委托内部仍然保存原来的地址
Delegate.ExecuteIfBound(100.0f);
```

<img width="739" height="417" alt="image" src="https://github.com/user-attachments/assets/6490576a-c9cd-4226-ac56-b583943e3ef7" />

BindRaw 不具备生命周期管理能力，委托不知道对象是否已经销毁。

即使使用：

```
Delegate.IsBound();
Delegate.ExecuteIfBound();
```

也无法保证该裸指针指向的对象仍然有效。

**适用场景：** 普通 C++ 对象，并且能够明确保证对象生命周期覆盖委托的使用周期。

## **3. BindUObject —— 绑定 UObject 对象**

UE 游戏客户端开发中非常常用的绑定方式。

适用于 `UObject` 及其派生类，例如：

`AActor`、`APawn`、`ACharacter`、`UActorComponent`、`UUserWidget`。

```
Delegate.BindUObject(
    this,
    &AMyCharacter::HandleDamage
);
```

其特点是委托内部保存对 UObject 的弱引用，而不是通过强引用阻止对象被销毁。

可以将其原理理解为：

```
// 简化的内部结构，并非UE实际源码
TWeakObjectPtr<AMyCharacter> WeakObject;

void (AMyCharacter::*FunctionPtr)(float);
```

执行时类似于：

```
void ExecuteIfBound(float Damage)
{
    // 尝试获取有效对象
    AMyCharacter* Object = WeakObject.Get();

    if (Object != nullptr)
    {
        // 执行成员函数
        (Object->*FunctionPtr)(Damage);
    }
}
```

<img width="738" height="462" alt="image" src="https://github.com/user-attachments/assets/d73769b0-de60-4b6c-882a-3ac6c7f841cd" />

需要注意：

- BindUObject 不会阻止 UObject 被 GC 回收。
- 不需要被绑定的函数添加 `UFUNCTION()`。
- 对象失效后，`ExecuteIfBound()` 可以跳过调用。
- 不代表任何生命周期阶段都适合继续接收事件，例如 Actor 的 EndPlay 阶段仍应主动处理解绑。

## **4. BindSP —— 绑定共享指针对象**

SP 是 Shared Pointer（共享指针）的缩写。

适用于通过 `TSharedPtr`、`TSharedRef` 管理的普通 C++ 对象。

```
class FDamageManager
{
public:

    void HandleDamage(float Damage)
    {
        // 处理伤害
    }
};
```

```
TSharedPtr<FDamageManager> Manager =
    MakeShared<FDamageManager>();

FDamageDelegate Delegate;

Delegate.BindSP(
    Manager.ToSharedRef(),
    &FDamageManager::HandleDamage
);

Delegate.ExecuteIfBound(100.0f);

// 释放共享指针
Manager.Reset();

// 如果不存在其他强引用，对象已经销毁
// 此时委托不会继续调用失效对象
Delegate.ExecuteIfBound(100.0f);
```

BindSP 的核心机制可以理解为内部保存 `TWeakPtr`，在执行过程中尝试获取有效的共享引用。

```
// 简化原理
TWeakPtr<FDamageManager> WeakPtr;

void ExecuteIfBound(float Damage)
{
    // 尝试升级为共享指针
    TSharedPtr<FDamageManager> SharedPtr =
        WeakPtr.Pin();

    if (SharedPtr.IsValid())
    {
        SharedPtr->HandleDamage(Damage);
    }
}
```

BindSP 不会长期增加目标对象的强引用计数。

### **BindSP 和 BindUObject 的区别**

|特性|BindSP|BindUObject|
|---|---|---|
|对象类型|普通 C++ 对象|UObject 对象|
|生命周期体系|引用计数|UE GC|
|弱引用机制|TWeakPtr|UObject 弱引用|
|保持对象存活|否|否|
|常见应用|Slate、编辑器工具、普通 C++ 管理类|Actor、组件、UMG、GAS|

不要使用 `TSharedPtr` 管理 UObject 的生命周期，因为共享指针的引用计数体系与 UObject 的 GC 体系不同。

## **5. BindLambda —— 绑定 Lambda 表达式**

适合编写一些简单的临时回调函数。

```
FDamageDelegate Delegate;

Delegate.BindLambda([](float Damage)
{
    UE_LOG(LogTemp, Warning,
        TEXT("Damage: %f"), Damage);
});

Delegate.ExecuteIfBound(100.0f);
```

Lambda 可以捕获外部变量。

```
float DamageMultiplier = 1.5f;

Delegate.BindLambda(
    [DamageMultiplier](float Damage)
    {
        float FinalDamage =
            Damage * DamageMultiplier;
    }
);
```

常见捕获方式：

|捕获方式|含义|
|---|---|
|`[]`|不捕获外部变量|
|`[=]`|按值隐式捕获|
|`[&]`|按引用隐式捕获|
|`[this]`|捕获当前对象指针|
|`[Value]`|按值捕获指定变量|
|`[&Value]`|按引用捕获指定变量|

### **BindLambda 的生命周期问题**

```
Delegate.BindLambda([this](float Damage)
{
    // 访问当前对象成员
    Health -= Damage;
});
```

这里的 `this` 本质上仍然是一个指针。

如果 UObject 已经销毁，但是委托仍然存在，那么执行 Lambda 时就可能访问无效对象。

**BindLambda 不会因为 Lambda 捕获了 UObject，就自动获得 BindUObject 的生命周期检测能力。**

## **6. BindWeakLambda —— 安全性更高的 UObject Lambda**

```
Delegate.BindWeakLambda(
    this,
    [this](float Damage)
    {
        Health -= Damage;
    }
);
```

它与普通 BindLambda 的区别在于：

```
// 不自动检查this是否有效
Delegate.BindLambda([this](float Damage)
{
    Health -= Damage;
});

// 调用前会检查关联的UObject是否有效
Delegate.BindWeakLambda(this, [this](float Damage)
{
    Health -= Damage;
});
```

如果关联的 UObject 已经失效，就不会执行这个 Lambda。

注意，它只负责检测传入的关联对象，并不会自动保护 Lambda 捕获的其他对象、裸指针或引用。

## **7. BindUFunction —— 根据函数名称绑定**

```
UFUNCTION()
void HandleDamage(float Damage);
```

```
Delegate.BindUFunction(
    this,
    FName(TEXT("HandleDamage"))
);
```

推荐避免手写字符串：

```
Delegate.BindUFunction(
    this,
    GET_FUNCTION_NAME_CHECKED(
        AMyCharacter,
        HandleDamage
    )
);
```

BindUFunction 通过 UE 的反射系统查找并执行对应的函数，因此被绑定的函数需要使用 `UFUNCTION()`。

如果普通 C++ 成员函数绑定已经能够满足需求，通常优先使用 `BindUObject`。

# **五、多播委托（Multicast Delegate）**

多播委托可以同时绑定多个函数。

适用于一个模块发生变化，需要通知多个其他模块的场景。

## **1. 声明多播委托**

```
// 无参数
DECLARE_MULTICAST_DELEGATE(FOnDeath);

// 一个参数
DECLARE_MULTICAST_DELEGATE_OneParam(
    FOnHealthChanged,
    float
);

// 两个参数
DECLARE_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float,  // OldHealth
    float   // NewHealth
);
```

以上同名声明仅用于分别展示不同宏，实际代码中选择其中一种即可。

创建委托对象：

```
FOnHealthChanged OnHealthChanged;
```

## **2. 绑定多个函数**

```
OnHealthChanged.AddUObject(
    HealthWidget,
    &UMyHealthWidget::UpdateHealth
);

OnHealthChanged.AddUObject(
    AudioComponent,
    &UMyAudioComponent::OnHealthChanged
);

OnHealthChanged.AddLambda(
    [](float OldHealth, float NewHealth)
    {
        // 记录血量变化日志
    }
);
```

执行：

```
OnHealthChanged.Broadcast(100.0f, 80.0f);
```

<img width="742" height="487" alt="image" src="https://github.com/user-attachments/assets/73ecefe0-6464-4675-ae7f-4fd32032e5dc" />

多播委托内部维护一个调用列表。当执行 `Broadcast()` 时，就会遍历列表并执行其中有效的回调。

## **3. 多播委托的绑定方法**

与单播委托非常类似，只需要将 Bind 换成 Add。

|单播委托|多播委托|
|---|---|
|BindStatic|AddStatic|
|BindRaw|AddRaw|
|BindUObject|AddUObject|
|BindSP|AddSP|
|BindLambda|AddLambda|
|BindWeakLambda|AddWeakLambda|
|BindSPLambda|AddSPLambda|
|BindUFunction|AddUFunction|
|BindDynamic|AddDynamic|

## **4. 多播委托的解绑方式**

### **Remove —— 根据句柄移除**

普通多播委托添加绑定时，会返回一个 `FDelegateHandle`。

```
FDelegateHandle HealthChangedHandle;

HealthChangedHandle = OnHealthChanged.AddUObject(
    this,
    &AMyCharacter::HandleHealthChanged
);
```

解除指定绑定：

```
OnHealthChanged.Remove(HealthChangedHandle);

// 重置本地保存的句柄
HealthChangedHandle.Reset();
```

`FDelegateHandle` 可以理解为某一次委托绑定的标识符。

同一个对象、同一个函数绑定多次，也可以得到不同的绑定句柄。

注意，`Handle.Reset()` 只是重置句柄本身，并不会自动解除委托绑定。

### **RemoveAll —— 移除指定对象的绑定**

```
OnHealthChanged.RemoveAll(this);
```

移除该委托中所有能够识别为绑定到 `this` 的回调。

例如：

```
OnHealthChanged.AddUObject(this, &AMyCharacter::FuncA);
OnHealthChanged.AddUObject(this, &AMyCharacter::FuncB);

// FuncA和FuncB的绑定都会被移除
OnHealthChanged.RemoveAll(this);
```

普通 `AddLambda([this] {...})` 并没有显式注册关联对象，不能指望 `RemoveAll(this)` 将它移除，应保存句柄解绑。

### **Clear —— 清空所有绑定**

```
OnHealthChanged.Clear();
```

这会清除所有监听者，因此监听方一般不应该随意调用发布方的 `Clear()`。

## **5. 多播委托的执行顺序**

```
Delegate.AddUObject(this, &AMyCharacter::FuncA);
Delegate.AddUObject(this, &AMyCharacter::FuncB);
Delegate.AddUObject(this, &AMyCharacter::FuncC);

Delegate.Broadcast();
```

是否一定按照 A、B、C 的顺序执行？

**不一定。UE 不保证多播委托的执行顺序。**

尤其是在删除绑定、整理调用列表等操作后，顺序可能发生变化。

另外，普通多播委托允许重复添加绑定，因此同一个函数可能被执行多次。多播委托不支持返回值，并且可以在没有任何监听者时直接广播。

## **6. 为什么多播委托不支持返回值？**

假设绑定了三个函数：

```
bool FuncA();  // 返回true
bool FuncB();  // 返回false
bool FuncC();  // 返回true
```

当执行广播时，应该返回哪个函数的结果？

UE 没有为多播委托定义返回值聚合规则，因此不支持返回值。

如果需要多个模块共同决定某个结果，例如角色是否能够释放技能，应该显式设计条件检测和结果聚合机制，而不是依赖多播委托。

# **六、动态委托（Dynamic Delegate）**

动态委托最大的特点是：

**支持 UE 反射系统、序列化以及蓝图交互。**

普通委托主要通过 C++ 函数指针或者可调用对象执行回调，而动态委托主要通过 UObject 和函数名称定位反射函数。

## **1. 动态单播委托**

声明方式：

```
DECLARE_DYNAMIC_DELEGATE(FMyDynamicDelegate);

DECLARE_DYNAMIC_DELEGATE_OneParam(
    FDamageDynamicDelegate,
    float,
    Damage
);
```

注意动态委托与普通委托声明参数的区别。

```
// 普通委托：只需要参数类型
DECLARE_DELEGATE_OneParam(
    FDamageDelegate,
    float
);

// 动态委托：需要参数类型和参数名称
DECLARE_DYNAMIC_DELEGATE_OneParam(
    FDamageDynamicDelegate,
    float,
    Damage
);
```

绑定的函数必须添加 `UFUNCTION()`。

```
UFUNCTION()
void HandleDamage(float Damage);
```

绑定与执行：

```
FDamageDynamicDelegate DamageDelegate;

// 绑定
DamageDelegate.BindDynamic(
    this,
    &AMyCharacter::HandleDamage
);

// 执行
DamageDelegate.ExecuteIfBound(100.0f);

// 解绑
DamageDelegate.Unbind();
```

## **2. 动态多播委托**

在需要向蓝图暴露事件的 UE 项目中非常常用。

```
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float, OldHealth,
    float, NewHealth
);
```

```
UPROPERTY(BlueprintAssignable, Category = "Combat")
FOnHealthChanged OnHealthChanged;
```

C++ 绑定：

```
// 必须是UFUNCTION
UFUNCTION()
void HandleHealthChanged(
    float OldHealth,
    float NewHealth
);
```

```
OnHealthChanged.AddDynamic(
    this,
    &AMyCharacter::HandleHealthChanged
);
```

广播：

```
OnHealthChanged.Broadcast(100.0f, 80.0f);
```

解除绑定：

```
OnHealthChanged.RemoveDynamic(
    this,
    &AMyCharacter::HandleHealthChanged
);
```

防止同一个对象和函数重复绑定：

```
OnHealthChanged.AddUniqueDynamic(
    this,
    &AMyCharacter::HandleHealthChanged
);
```

## **3. BlueprintAssignable 和 BlueprintCallable**

```
UPROPERTY(BlueprintAssignable)
FOnHealthChanged OnHealthChanged;
```

表示允许蓝图绑定和解除绑定这个动态多播委托。

```
UPROPERTY(BlueprintAssignable, BlueprintCallable)
FOnHealthChanged OnHealthChanged;
```

还允许蓝图调用该多播委托。

对于角色死亡、属性变化等核心战斗事件，一般只开放 `BlueprintAssignable`，由业务逻辑控制事件触发，避免其他模块随意广播事件。

## **4. 蓝图中如何使用动态多播委托？**

动态多播委托对应蓝图中的 Event Dispatcher（事件分发器）。

<img width="741" height="550" alt="image" src="https://github.com/user-attachments/assets/6c4ace40-2cfe-42fb-b6ea-e06396fa26c3" />

当 C++ 执行：

```
OnHealthChanged.Broadcast(100.0f, 80.0f);
```

蓝图绑定的 Custom Event 就会被触发，并接收到相应参数。

这样可以让 C++ 负责核心战斗逻辑，蓝图负责 UI、音效、特效等表现层逻辑。

# **七、普通委托和动态委托的底层原理（重点）**

## **1. 普通委托的底层实现**

普通委托主要基于：

- C++ 模板（Template）。
- 函数指针（Function Pointer）。
- 成员函数指针（Member Function Pointer）。
- 类型擦除（Type Erasure）。
- 可调用对象（Callable Object）。
- 弱引用机制（Weak Reference）。

例如：

```
DECLARE_DELEGATE_OneParam(FDamageDelegate, float);
```

经过宏展开后，可以概念性地理解为：

```
using FDamageDelegate = TDelegate<void(float)>;
```

其中 `void(float)` 表示函数签名：

```
// 返回值类型：void
// 参数类型：float
void Function(float Damage);
```

## **2. 类型擦除（Type Erasure）**

为什么同一个委托类型能够绑定全局函数、成员函数和 Lambda？

```
Delegate.BindStatic(&GlobalFunction);

Delegate.BindUObject(this, &AMyCharacter::Func);

Delegate.BindLambda([](float Damage)
{
    // ...
});
```

这些可调用对象的实际类型完全不同，但它们具有相同的调用签名。

UE 通过模板和类型擦除机制，将不同类型的回调包装为具有统一执行接口的委托实例。

<img width="737" height="590" alt="image" src="https://github.com/user-attachments/assets/28458011-5be2-4edd-af60-d04f52eb99eb" />

## **3. 简化实现一个普通委托**

以下代码用于理解原理，并不是 UE 的实际源码。

```
// 统一的委托实例接口
class IDelegateInstance
{
public:

    virtual ~IDelegateInstance() = default;

    virtual void Execute(float Damage) = 0;
};
```

针对普通 C++ 对象的委托实例：

```
template<typename ObjectType>
class TRawDelegateInstance : public IDelegateInstance
{
public:

    using FunctionType =
        void (ObjectType::*)(float);

private:

    // 保存目标对象指针
    ObjectType* Object;

    // 保存成员函数指针
    FunctionType Function;

public:

    TRawDelegateInstance(
        ObjectType* InObject,
        FunctionType InFunction)
        : Object(InObject)
        , Function(InFunction)
    {
    }

    virtual void Execute(float Damage) override
    {
        // 通过成员函数指针执行
        (Object->*Function)(Damage);
    }
};
```

委托类：

```
class FSimpleDelegate
{
private:

    TUniquePtr<IDelegateInstance> Instance;

public:

    template<typename ObjectType>
    void BindRaw(
        ObjectType* Object,
        void (ObjectType::*Function)(float))
    {
        Instance =
            MakeUnique<TRawDelegateInstance<ObjectType>>(
                Object,
                Function
            );
    }

    void ExecuteIfBound(float Damage)
    {
        if (Instance)
        {
            Instance->Execute(Damage);
        }
    }

    void Unbind()
    {
        Instance.Reset();
    }
};
```

这就是一个简化的委托框架：

```
BindRaw
    ↓
创建对应的 DelegateInstance
    ↓
保存对象指针和成员函数指针
    ↓
ExecuteIfBound
    ↓
调用 DelegateInstance::Execute
    ↓
执行目标成员函数
```

UE 的真实实现还包含更复杂的内存分配策略、可变参数模板、Payload、线程安全策略和生命周期检测。

## **4. 多播委托的底层原理**

可以概念性地理解为：

```
class FMulticastDelegate
{
private:

    // 委托调用列表
    TArray<FSingleDelegate> InvocationList;

public:

    void Broadcast(float Damage)
    {
        // 简化：遍历调用列表
        for (FSingleDelegate& Delegate : InvocationList)
        {
            Delegate.ExecuteIfBound(Damage);
        }
    }
};
```

真实实现还需要处理：

- 回调已经失效的情况。
- 添加、删除绑定。
- 调用列表的压缩与整理。
- 广播期间修改委托列表。
- 委托句柄管理。
- 相应的访问与线程安全策略。

假设存在 N 个监听者，多播委托一次广播的遍历复杂度通常为 \(O(N)\)，实际耗时还取决于各个回调函数的执行成本。

## **5. 动态委托的底层原理**

动态委托可以概念性地理解为保存：

```
// 简化结构
struct FScriptDelegate
{
    // UObject弱引用
    FWeakObjectPtr Object;

    // 函数名称
    FName FunctionName;
};
```

执行时，利用 UObject 反射系统获取对应的 `UFunction`，再通过 `ProcessEvent()` 调用。

<img width="736" height="404" alt="image" src="https://github.com/user-attachments/assets/c9d3eec2-3547-48ab-b518-b53ad8df872e" />

动态委托之所以能够序列化，是因为 UObject 引用与函数名称可以通过 UE 的序列化机制进行处理，而普通 C++ 函数指针的内存地址不适合作为持久化的函数标识。

### **为什么动态委托性能较低？**

因为动态委托一般涉及额外的函数查找、反射调用以及参数封装等过程。

普通委托的原生绑定则能够通过模板实例和函数指针直接完成调用。

不过这不代表动态委托不能用于战斗系统。对于低频的血量变化、角色死亡、技能结束等事件，其开销通常不是主要性能瓶颈。

# **八、Payload（委托绑定时的附加参数）**

Payload 是普通委托一个非常实用的功能。

可以在绑定函数时提前存储部分参数，执行委托时再传入剩余参数。

```
DECLARE_DELEGATE_OneParam(FDamageDelegate, float);
```

实际回调函数具有三个参数：

```
void AMyCharacter::HandleDamage(
    float Damage,
    int32 SkillID,
    bool bCritical
)
{
    // Damage：执行时传入
    // SkillID：绑定时传入
    // bCritical：绑定时传入
}
```

绑定：

```
DamageDelegate.BindUObject(
    this,
    &AMyCharacter::HandleDamage,
    1001,
    true
);
```

执行：

```
DamageDelegate.ExecuteIfBound(50.0f);
```

实际相当于：

```
HandleDamage(50.0f, 1001, true);
```

<img width="737" height="240" alt="image" src="https://github.com/user-attachments/assets/3bd5e898-b1e3-4dfa-a310-850bf369abc0" />

注意：Payload 参数必须放在委托声明参数的后面，动态委托不支持普通委托这种绑定时附加参数机制。

适合技能 ID、资源 ID、任务 ID、异步请求上下文等场景。

# **九、委托的生命周期与 GC（重点）**

不同绑定方式对目标对象生命周期的处理完全不同。

|绑定方式|内部持有方式（概念）|阻止对象销毁|检测对象失效|
|---|---|---|---|
|BindStatic|函数指针|不涉及|不涉及|
|BindRaw|裸指针|否|否|
|BindUObject|UObject 弱引用|否|是|
|BindSP|TWeakPtr|否|是|
|BindLambda|Lambda 闭包对象|取决于捕获内容|不自动检测|
|BindWeakLambda|弱引用 + 闭包|通常否|检测关联对象|
|BindDynamic|UObject 弱引用 + 函数名|否|是|

## **1. BindUObject 是否会阻止 GC？**

不会。

```
UMyObject* Object = NewObject<UMyObject>();

Delegate.BindUObject(
    Object,
    &UMyObject::HandleEvent
);
```

如果这个 UObject 没有其他能够被 GC 正确追踪的强引用，那么即使已经绑定委托，它仍然可能被 GC 回收。

如果需要保持对象存活，可以在适当的 UObject 所有者中使用：

```
UPROPERTY()
TObjectPtr<UMyObject> StrongObject;
```

这与委托的弱引用是两套不同的机制。

## **2. UObject 委托是否还需要手动解绑？**

**建议在业务生命周期结束时主动解绑。**

虽然弱引用能避免某些无效对象调用问题，但并不能解决以下问题：

- 对象没有销毁，却不应该继续监听事件。
- UI 重复打开，导致委托重复绑定。
- 角色切换后仍然监听旧角色。
- 委托列表中积累无效绑定。
- Lambda 捕获的数据或共享资源没有及时释放。

常见的绑定与解绑位置：

|对象类型|绑定时机|解绑时机|
|---|---|---|
|Actor|BeginPlay|EndPlay|
|ActorComponent|BeginPlay|EndPlay|
|UserWidget|NativeConstruct|NativeDestruct|
|GameplayAbility|ActivateAbility|EndAbility|
|Subsystem|Initialize|Deinitialize|
|普通 C++ 对象|初始化阶段|Shutdown 或析构阶段|

具体位置应与实际监听周期一致。

## **3. Lambda 捕获也可能造成循环引用**

```
TSharedPtr<FMyManager> Manager =
    MakeShared<FMyManager>();

Manager->Delegate.BindLambda([Manager]()
{
    Manager->DoSomething();
});
```

引用关系：

<img width="743" height="323" alt="image" src="https://github.com/user-attachments/assets/ce530b84-903c-4d6a-a6a2-7642cfd0b788" />

可以通过捕获弱引用来解决：

```
TWeakPtr<FMyManager> WeakManager = Manager;

Manager->Delegate.BindLambda([WeakManager]()
{
    if (TSharedPtr<FMyManager> Pinned = WeakManager.Pin())
    {
        Pinned->DoSomething();
    }
});
```

或者直接使用适合该对象的 `BindSP` / `BindSPLambda`。

# **十、委托是同步执行还是异步执行？**

**普通 UE 委托本身是同步执行的。**

```
UE_LOG(LogTemp, Warning, TEXT("A"));

Delegate.Broadcast();

UE_LOG(LogTemp, Warning, TEXT("B"));
```

假设绑定了两个回调函数：

```
void Func1()
{
    UE_LOG(LogTemp, Warning, TEXT("Func1"));
}

void Func2()
{
    UE_LOG(LogTemp, Warning, TEXT("Func2"));
}
```

可能的执行结果如下：

<img width="739" height="570" alt="image" src="https://github.com/user-attachments/assets/56fb4752-15ab-41e5-81e1-175c4f3593ea" />

因此：

- 在 GameThread 执行 Broadcast，回调就在 GameThread 执行。
- 在工作线程执行 Broadcast，回调通常就在该工作线程执行。
- 委托本身不会创建新线程。
- 委托不会自动切换回 GameThread。
- 某个监听函数执行耗时过长，会阻塞当前线程。

如果需要从异步线程切换到游戏线程：

```
AsyncTask(
    ENamedThreads::GameThread,
    [WeakThis = TWeakObjectPtr<AMyCharacter>(this)]()
    {
        if (AMyCharacter* Character = WeakThis.Get())
        {
            Character->OnLoadCompleted.Broadcast();
        }
    }
);
```

UE 的异步加载完成回调之所以表现为异步，原因是资源加载系统进行了异步任务调度，而不是委托本身具有异步能力。

同样，线程安全的共享指针也不代表委托列表和回调业务逻辑天然线程安全。

# **十一、委托在 UE 战斗系统中的实际应用**

以鸣潮类动作游戏中的角色生命值组件为例。

## **1. 整体架构**

<img width="738" height="718" alt="image" src="https://github.com/user-attachments/assets/c0ef9d73-0781-4fea-b680-376d1c533eae" />

## **2. HealthComponent.h**

```
#pragma once

#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "HealthComponent.generated.h"

// 血量变化事件
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float, OldHealth,
    float, NewHealth
);

// 死亡事件
DECLARE_DYNAMIC_MULTICAST_DELEGATE(FOnDeath);

UCLASS(ClassGroup = (Combat),
       meta = (BlueprintSpawnableComponent))
class UHealthComponent : public UActorComponent
{
    GENERATED_BODY()

public:

    // 允许C++和蓝图监听血量变化
    UPROPERTY(BlueprintAssignable, Category = "Health")
    FOnHealthChanged OnHealthChanged;

    // 允许C++和蓝图监听死亡事件
    UPROPERTY(BlueprintAssignable, Category = "Health")
    FOnDeath OnDeath;

    // 受到伤害
    UFUNCTION(BlueprintCallable)
    void ApplyDamage(float Damage);

    // 获取当前血量
    UFUNCTION(BlueprintPure)
    float GetHealth() const
    {
        return Health;
    }

private:

    UPROPERTY(VisibleAnywhere)
    float Health = 100.0f;

    UPROPERTY(EditDefaultsOnly)
    float MaxHealth = 100.0f;
};
```

## **3. HealthComponent.cpp**

```
#include "HealthComponent.h"

void UHealthComponent::ApplyDamage(float Damage)
{
    // 已经死亡或者伤害非法
    if (Health <= 0.0f || Damage <= 0.0f)
    {
        return;
    }

    const float OldHealth = Health;

    // 计算新的血量
    Health = FMath::Clamp(
        Health - Damage,
        0.0f,
        MaxHealth
    );

    const float NewHealth = Health;

    // 记录是否发生死亡状态转换
    const bool bJustDied =
        OldHealth > 0.0f && NewHealth <= 0.0f;

    // 血量发生变化
    if (OldHealth != NewHealth)
    {
        OnHealthChanged.Broadcast(
            OldHealth,
            NewHealth
        );
    }

    // 从存活状态转换为死亡状态
    if (bJustDied)
    {
        OnDeath.Broadcast();
    }
}
```

这个示例重点展示委托使用方式。实际多人战斗项目还需要服务器权威校验、属性同步以及死亡状态管理，并考虑回调重入问题。

## **4. UI 模块绑定血量组件**

```
void UMyHealthWidget::NativeConstruct()
{
    Super::NativeConstruct();

    if (IsValid(HealthComponent))
    {
        // 防止UI重复构建时重复绑定
        HealthComponent->OnHealthChanged.AddUniqueDynamic(
            this,
            &UMyHealthWidget::HandleHealthChanged
        );

        // 首次初始化UI
        const float CurrentHealth =
            HealthComponent->GetHealth();

        HandleHealthChanged(
            CurrentHealth,
            CurrentHealth
        );
    }
}
```

```
void UMyHealthWidget::NativeDestruct()
{
    if (IsValid(HealthComponent))
    {
        // UI不再显示时解除绑定
        HealthComponent->OnHealthChanged.RemoveDynamic(
            this,
            &UMyHealthWidget::HandleHealthChanged
        );
    }

    Super::NativeDestruct();
}
```

```
// 头文件中需要添加UFUNCTION()
void UMyHealthWidget::HandleHealthChanged(
    float OldHealth,
    float NewHealth)
{
    // 根据NewHealth更新血条
}
```

## **5. 为什么绑定时还需要主动获取一次血量？**

因为委托只负责通知事件，不会自动重放过去已经发生的事件。

例如：

```
角色初始血量：100
    ↓
角色受到伤害：血量变成80
    ↓
广播 OnHealthChanged
    ↓
此时UI尚未创建
    ↓
UI创建并绑定委托
```

UI 绑定时不会自动收到之前的 80 点血量。

因此合理的流程是：

**绑定变化事件 + 主动获取当前状态 + 后续通过委托增量更新。**

这也是 UI 与数据层交互时非常重要的设计方式。

# **十二、委托在 GAS 中的应用**

GAS（Gameplay Ability System，游戏能力系统）中大量使用了委托。

|委托或注册方法|用途|
|---|---|
|GetGameplayAttributeValueChangeDelegate|属性数值变化|
|RegisterGameplayTagEvent|GameplayTag 数量变化|
|OnActiveGameplayEffectAddedDelegateToSelf|GameplayEffect 添加|
|OnAnyGameplayEffectRemovedDelegate()|GameplayEffect 移除|
|OnAbilityEnded|Ability 结束|
|AbilityTask 的各种回调委托|动画完成、等待事件、目标选择等|

例如监听 GAS 中的生命值变化。

```
FDelegateHandle HealthChangedHandle;

// 获取ASC中生命值属性对应的委托
HealthChangedHandle =
    AbilitySystemComponent
        ->GetGameplayAttributeValueChangeDelegate(
            UMyAttributeSet::GetHealthAttribute()
        )
        .AddUObject(
            this,
            &UMyHealthWidget::OnHealthChanged
        );
```

回调：

```
void UMyHealthWidget::OnHealthChanged(
    const FOnAttributeChangeData& Data)
{
    // 旧血量
    float OldHealth = Data.OldValue;

    // 新血量
    float NewHealth = Data.NewValue;

    // 更新血条
}
```

这样 UI 不需要在 Tick 中每帧查询角色的 Health。

只有属性发生变化时，相关委托才触发 UI 更新。

解除绑定：

```
AbilitySystemComponent
    ->GetGameplayAttributeValueChangeDelegate(
        UMyAttributeSet::GetHealthAttribute()
    )
    .Remove(HealthChangedHandle);
```

实际使用时还需要确认 ASC 有效，并在切换监听目标时从旧 ASC 解除绑定。

# **十三、委托与 Tick 的区别（性能优化）**

假设 UI 需要显示玩家血量。

## **1. 使用 Tick 轮询**

```
void UMyHealthWidget::NativeTick(
    const FGeometry& MyGeometry,
    float DeltaTime)
{
    Super::NativeTick(MyGeometry, DeltaTime);

    // 每帧查询角色血量
    float Health = Character->GetHealth();

    // 更新UI
    UpdateHealthBar(Health);
}
```

即使血量没有发生任何变化，也会持续执行。

## **2. 使用委托进行事件驱动**

```
void UMyHealthWidget::OnHealthChanged(
    float OldHealth,
    float NewHealth)
{
    // 只有血量发生变化才更新UI
    UpdateHealthBar(NewHealth);
}
```

<img width="737" height="649" alt="image" src="https://github.com/user-attachments/assets/24676e3f-6f61-4284-98f8-eafc032d0de2" />

事件驱动非常适合不连续变化的数据，例如血量、金币、背包、任务、装备、技能冷却结束等。

但是角色移动、摄像机平滑、连续动画计算等每帧都需要更新的逻辑，仍然需要 Tick 或其他持续更新机制。

# **十四、委托、函数指针、接口、虚函数的区别**

|特性|函数指针|UE 委托|Interface 接口|Virtual 虚函数|
|---|---|---|---|---|
|核心用途|间接调用函数|回调、事件通知|定义行为契约|运行时多态|
|多个监听者|需自行实现|多播支持|需自行实现|不直接支持|
|生命周期检测|无|部分绑定方式支持|不由接口负责|不由虚函数负责|
|蓝图交互|不支持|动态委托支持|UE 接口支持|需反射封装|
|典型场景|简单回调|状态变化通知|通用交互行为|子类行为重写|

例如攻击系统中：

```
// 接口：主动要求目标执行某项行为
IDamageable::Execute_ReceiveDamage(Target, Damage);

// 虚函数：不同角色具有不同伤害计算方式
Character->CalculateDamage();

// 委托：通知其他模块伤害已经发生
OnDamageApplied.Broadcast(Damage);
```

三者并不冲突，可以在同一套战斗系统中同时使用。

# **十五、委托在项目中应该如何选择？**

常见业务场景的选择：

|项目场景|推荐委托方式|
|---|---|
|C++ 战斗事件通知|普通多播|
|C++ 与蓝图交互|动态多播|
|一次性函数回调|普通单播|
|需要获取返回值|单播委托|
|UI 监听角色状态|普通多播或动态多播|
|异步资源加载回调|单播、WeakLambda|
|Slate UI|BindSP / AddSP|
|技能结束事件|多播委托|
|静态工具函数|BindStatic|
|UObject 成员函数|BindUObject / AddUObject|

# **十六、UE 委托高频面试题及答案**

## **1. UE 委托的作用是什么？**

委托是一种类型安全的函数间接调用机制，可以保存目标函数及其调用上下文，实现回调、事件通知和模块解耦。多播委托可以用于实现观察者模式。

## **2. UE 委托分为哪几种？**

常用的四种是普通单播委托、普通多播委托、动态单播委托和动态多播委托。

单播与多播的区别在于绑定函数的数量；普通与动态的区别主要在于是否支持反射和序列化。

## **3. 普通委托与动态委托有什么区别？**

普通委托通常通过 C++ 模板、函数指针和委托实例实现调用。

动态委托主要保存 UObject 弱引用和函数名称，通过 UE 反射系统调用函数，因此支持序列化及蓝图交互，但调用开销通常更高。

## **4. 为什么动态委托绑定的函数必须使用 UFUNCTION？**

因为动态委托需要通过反射系统定位对应的 UFunction。

没有使用 UFUNCTION 注册的普通 C++ 成员函数，不能通过这套反射机制进行调用。

## **5. BindRaw、BindUObject、BindSP 有什么区别？**

BindRaw 保存普通对象的裸指针，不负责生命周期检测。

BindUObject 使用 UObject 弱引用，能够检查 UObject 是否失效。

BindSP 使用共享指针弱引用，适用于引用计数管理的普通 C++ 对象。

## **6. BindUObject 会增加 UObject 的 GC 强引用吗？**

不会。它保存的是弱引用，不会阻止 UObject 被 GC 回收。

## **7. 多播委托可以有返回值吗？**

不可以。因为绑定的多个函数可能返回不同结果，UE 没有定义多播返回值的聚合机制。

## **8. 多播委托的执行顺序是否固定？**

不固定，不能依赖绑定顺序设计业务逻辑。

如果伤害结算要求依次计算护盾、生命值、死亡状态，应由明确的业务流程控制，而不是依赖委托监听顺序。

## **9. ExecuteIfBound 是否一定安全？**

不是。

它能检查委托是否存在有效绑定，但 BindRaw 无法检测目标裸指针是否已经悬空，普通 Lambda 也无法自动检测所有捕获对象的生命周期。

## **10. 委托是否是异步执行的？**

不是。普通委托调用是同步的，并在调用者所在线程执行。

异步任务、资源加载等系统可以在异步流程完成后通过委托通知其他模块，但异步能力由外部任务系统提供。

## **11. AddLambda 捕获 this 有什么风险？**

如果委托的生命周期比 this 指向的对象更长，那么对象销毁后，Lambda 可能访问无效内存。

可以使用 AddWeakLambda、TWeakObjectPtr 或在合适的时机主动解绑。

## **12. FDelegateHandle 有什么作用？**

用于标识一次具体的普通多播委托绑定，以便后续精确移除该绑定。

它不是拥有对象的智能指针，也不会在句柄析构时自动解绑。

## **13. 多播委托 Broadcast 前需要调用 IsBound 吗？**

通常不需要。

当没有任何监听者时，Broadcast 可以安全执行，不会因为列表为空而崩溃。

## **14. 委托是否可以用于网络同步？**

委托本身不提供网络同步功能。

服务器执行 Broadcast，并不会自动让客户端执行该委托。

多人游戏通常是：

```
服务器修改权威属性
    ↓
通过属性复制或RPC同步
    ↓
客户端收到属性变化
    ↓
OnRep 或 GAS 属性变化回调
    ↓
客户端本地广播委托
    ↓
更新UI、音效、特效
```

网络同步与本地事件通知属于不同层次的机制。

## **15. 广播委托过程中可以再次广播同一个委托吗？**

可能发生，这属于 Reentrancy（重入）。

例如：

```
OnHealthChanged.Broadcast();
```

其中一个回调再次修改生命值，并再次触发 OnHealthChanged，就可能造成递归广播、业务状态错乱甚至栈溢出。

核心业务系统应考虑重入保护、延迟处理、事件队列等机制。

## **16. 如何避免委托导致的性能问题？**

重点不是完全避免委托，而是控制广播频率和监听数量。

高频纯 C++ 事件可以优先使用普通委托；低频且需要蓝图交互的事件使用动态委托；避免每帧重复绑定、解除绑定和无效广播，并及时清理不需要的监听关系。

# **十七、UE 委托相关源码阅读**

如果想进一步深入 UE5 委托底层实现，可以重点阅读以下文件。

主要目录：

```
Engine/Source/Runtime/Core/Public/Delegates/
```

|源码文件|主要作用|
|---|---|
|`Delegate.h`|委托基础定义|
|`DelegateCombinations.h`|各种 DECLARE 委托声明宏|
|`DelegateSignatureImpl.inl`|委托绑定与执行接口的实现|
|`DelegateInstancesImpl.h`|不同类型委托实例的具体实现|
|`DelegateBase.h`|普通委托基础结构|
|`MulticastDelegateBase.h`|多播委托调用列表管理|

动态委托还可以阅读：

```
Engine/Source/Runtime/Core/Public/UObject/
    ScriptDelegates.h
```

重点关注的类型：

|类型|作用|
|---|---|
|TDelegate|普通单播委托|
|TMulticastDelegate|普通多播委托|
|IDelegateInstance|委托实例基础接口|
|TBaseRawMethodDelegateInstance|裸指针成员函数委托实例|
|TBaseUObjectMethodDelegateInstance|UObject 成员函数委托实例|
|TBaseFunctorDelegateInstance|Lambda 等可调用对象委托实例|
|FScriptDelegate|脚本委托|
|FMulticastScriptDelegate|多播脚本委托|
|FDelegateHandle|委托绑定句柄|

源码名称和内部实现可能随 UE5 小版本变化。本文底层示例是为了说明设计原理而简化的代码，未在具体 UE 工程中编译验证。

# **十八、核心知识总结**

|核心知识|必须掌握的内容|
|---|---|
|Delegate|函数回调与模块解耦|
|Single-cast|单个函数，允许返回值|
|Multicast|多个函数，不允许返回值|
|Dynamic|支持反射、序列化、蓝图|
|BindStatic|全局或静态函数|
|BindRaw|裸指针，无生命周期检测|
|BindUObject|UObject 弱引用|
|BindSP|共享指针弱引用|
|BindLambda|Lambda 闭包|
|BindWeakLambda|关联 UObject 生命周期检测|
|FDelegateHandle|精确管理多播绑定|
|Payload|绑定时存储附加参数|
|Broadcast|同步广播，不保证执行顺序|
|ProcessEvent|动态反射函数调用|
|GC|UObject 委托不会阻止 GC|
|事件驱动|减少不必要的 Tick 轮询|

对于 UE 游戏客户端开发和面试，最需要掌握的是：**四种委托类型、各绑定方式的区别、普通委托和动态委托的底层原理、生命周期与 GC 的关系，以及委托在战斗系统和 GAS 中的实际应用。**
