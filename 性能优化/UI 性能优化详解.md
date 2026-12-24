# UE5 UI 性能优化详解（UMG / Slate）

以《鸣潮》这类开放世界动作游戏的客户端开发为背景，UI 性能优化涉及战斗 HUD、怪物血条、伤害飘字、背包、商城、小地图、技能冷却、任务追踪等多个系统。

很多时候，即使场景中的模型数量、特效数量没有发生变化，仅仅打开一个背包界面，也可能导致帧率从 60 FPS 降低到 40 FPS。

原因是 **UI 本身也有一套完整的逻辑更新、布局计算、绘制、渲染和资源管理流程。**

下面从 UE5 底层原理、工程实践、C++ 实现以及高频面试题几个方面详细讲解。

---

# 一、UI 性能优化知识体系

## 1. 核心优化方向

| 优化方向 | 核心技术 | 主要影响 | 面试重要程度 |
|---|---|---|---|
| 减少每帧更新 | Tick、事件驱动 | CPU | ★★★★★ |
| 减少属性绑定 | Delegate、MVVM | CPU | ★★★★★ |
| 减少 UI 重建 | Invalidation Box | CPU | ★★★★★ |
| UI 渲染缓存 | Retainer Box | CPU、GPU、显存 | ★★★★★ |
| 减少 Draw Call | Batch、Layer、图集 | CPU、GPU | ★★★★★ |
| 减少重复绘制 | Overdraw | GPU | ★★★★★ |
| 列表虚拟化 | ListView、TileView | CPU、内存 | ★★★★★ |
| 对象池 | Widget Pool | CPU、GC | ★★★★★ |
| 减少布局计算 | Layout、Prepass | CPU | ★★★★★ |
| UI 层级优化 | Canvas Panel、Overlay | CPU | ★★★★★ |
| UI 资源管理 | 软引用、异步加载 | CPU、内存 | ★★★★★ |
| UI 动画优化 | 材质动画、局部更新 | CPU、GPU | ★★★★ |
| 文本优化 | TextBlock、字体缓存 | CPU、GPU | ★★★★ |
| 可见性优化 | Visibility、Hit Test | CPU、GPU | ★★★★ |
| 血条与飘字优化 | 裁剪、LOD、集中管理 | CPU、GPU | ★★★★★ |
| 性能分析 | Unreal Insights、Slate Insights | 性能定位 | ★★★★★ |

星级表示面向中高级 UE 游戏客户端岗位的建议复习优先级。

---

## 2. UI 的性能消耗主要来自哪里？

```mermaid
flowchart TD
    A["UI 性能消耗"] --> B["CPU 消耗"]
    A --> C["GPU 消耗"]
    A --> D["内存消耗"]

    B --> B1["Tick 与数据绑定"]
    B --> B2["布局计算与重建"]
    B --> B3["绘制元素生成与合批"]
    B --> B4["控件创建与销毁"]

    C --> C1["透明混合与 Overdraw"]
    C --> C2["UI 材质计算"]
    C --> C3["模糊与离屏渲染"]
    C --> C4["大量绘制命令"]

    D --> D1["Widget 对象"]
    D --> D2["纹理与字体"]
    D --> D3["Render Target"]
    D --> D4["缓存与对象池"]
```

例如一个战斗界面中存在：

- 100 个怪物血条。
- 200 个伤害飘字。
- 10 个技能图标。
- 30 个 Buff 图标。
- 实时更新的小地图。
- 全屏受击特效。
- 实时更新的任务追踪。

这些内容可能同时给 CPU、GPU 和内存带来压力。

---

# 二、UE5 UI 底层渲染原理 ★★★★★

理解 UI 性能优化之前，需要先理解 UMG 和 Slate 的关系。

## 1. UMG 和 Slate 的关系

| 名称 | 中文含义 | 主要职责 |
|---|---|---|
| UMG | Unreal Motion Graphics | 可视化 UI 制作、蓝图和 UObject 接口 |
| Slate | UE 底层 UI 框架 | 布局、输入、绘制、控件管理 |
| SlateCore | Slate 核心模块 | 基础控件、几何信息、绘制数据 |
| SlateRHIRenderer | Slate 渲染模块 | 将 Slate 绘制数据提交给渲染系统 |
| RHI | 渲染硬件接口 | 封装底层图形 API |

UMG 建立在 Slate 之上。

例如：

| UMG 控件 | 底层 Slate 控件 |
|---|---|
| UButton | SButton |
| UTextBlock | STextBlock |
| UImage | SImage |
| UProgressBar | SProgressBar |
| UCanvasPanel | SConstraintCanvas |
| UHorizontalBox | SHorizontalBox |
| UScrollBox | SScrollBox |
| UInvalidationBox | SInvalidationPanel |
| URetainerBox | SRetainerWidget |

```mermaid
flowchart TD
    A["UMG 蓝图 / C++"] --> B["UUserWidget"]
    B --> C["UWidget 控件树"]

    C --> D["RebuildWidget"]
    D --> E["Slate 控件树 SWidget"]

    E --> F["布局计算 Layout"]
    F --> G["绘制 OnPaint"]
    G --> H["FSlateDrawElement"]
    H --> I["批次处理 Batching"]
    I --> J["Slate Renderer"]
    J --> K["RHI"]
    K --> L["GPU"]
```

当我们在蓝图中创建一个 Button 时，通常涉及 UObject 层的 UButton，以及底层真正参与布局和绘制的 SButton。

因此，大量创建复杂的 UMG 控件会带来对象、布局、绘制等多方面的成本。

---

## 2. UI 每帧执行了哪些操作？

可以将主要工作概括为以下几个阶段。

| 阶段 | 中文含义 | 主要工作 |
|---|---|---|
| Tick | 逻辑更新 | 更新数据、运行脚本和动画 |
| Prepass | 布局预计算 | 计算控件期望尺寸 |
| Arrange | 布局排列 | 确定控件实际尺寸和位置 |
| Paint | 绘制 | 生成绘制元素 |
| Batch | 合批 | 合并兼容的绘制元素 |
| Render | 渲染 | 提交绘制命令 |
| GPU Execution | GPU 执行 | 光栅化、采样、透明混合 |

这是便于理解的工作划分。实际引擎中的 Tick、布局和绘制可能交错执行，缓存也会跳过部分步骤。

---

## 3. Prepass（布局预计算）

### 什么是 Prepass？

Prepass 主要用于计算每个控件的 **Desired Size（期望尺寸）**。

例如：

```mermaid
flowchart TD
    A["VerticalBox"] --> B["TextBlock"]
    A --> C["Image"]
    A --> D["Button"]

    B --> E["期望尺寸 100 × 30"]
    C --> F["期望尺寸 200 × 200"]
    D --> G["期望尺寸 120 × 50"]
```

假设暂时忽略 Padding（内边距）。

VerticalBox 垂直排列子控件，因此：

\[
Width=\max(100,200,120)=200
\]

\[
Height=30+200+50=280
\]

最终父控件期望尺寸为：

\[
200\times280
\]

这个过程通常从叶子节点向父节点计算。

```cpp
// 简化伪代码，展示期望尺寸计算原理
void Widget::Prepass()
{
    // 先计算所有子控件的期望尺寸
    for (Widget* Child : Children)
    {
        Child->Prepass();
    }

    // 根据自身内容以及子控件尺寸
    // 计算当前控件的期望尺寸
    DesiredSize = ComputeDesiredSize();
}
```

### 为什么会消耗性能？

假设一个背包拥有 1000 个格子，每个格子有 10 个控件。

理论上就有约 10000 个子控件。

如果存在大量布局失效，相关控件可能需要重新计算：

- 文本宽度和高度。
- 图片尺寸。
- 子控件间距。
- 父控件尺寸。
- 自动换行。
- 对齐方式。

这会造成大量 CPU 工作。

---

## 4. Arrange（布局排列）

Prepass 负责计算控件希望获得多大的空间。

Arrange 负责计算父控件实际分配给子控件多大的空间，以及它们放在哪里。

例如：

父控件宽度为 600，内部有三个等比例填充的按钮。

每个按钮最终分配到：

\[
600/3=200
\]

即使按钮的期望宽度只有 100，最终也可能得到 200 的实际宽度。

| 阶段 | 计算方向 | 计算内容 |
|---|---|---|
| Prepass | 从子到父 | 希望获得多少空间 |
| Arrange | 从父到子 | 实际分配多少空间 |

这就是 Slate 布局中非常重要的双向计算过程。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/understanding-the-slate-ui-architecture-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 5. Paint（绘制）

Slate 的 Paint 阶段会生成绘制元素。

核心函数包括：

```cpp
SWidget::Paint()

SWidget::OnPaint()

FSlateDrawElement::MakeBox()

FSlateDrawElement::MakeText()
```

例如一个按钮包含：

- 背景图片。
- 图标。
- 按钮文字。
- 高亮边框。

它可能生成多个 `FSlateDrawElement`。

```cpp
// 简化伪代码

int32 SMyButton::OnPaint(...)
{
    // 绘制背景
    FSlateDrawElement::MakeBox(...);

    // 绘制图标
    FSlateDrawElement::MakeBox(...);

    // 绘制文字
    FSlateDrawElement::MakeText(...);

    // 绘制边框
    FSlateDrawElement::MakeBox(...);

    return LayerId;
}
```

需要注意：

**OnPaint 主要负责生成绘制描述，GPU 的实际渲染发生在后续阶段。**

一个绘制元素也不一定对应一次 Draw Call，Slate 还会进行合批处理。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/SlateCore/SWidget/OnPaint?utm_source=chatgpt.com)

---

# 三、减少 Tick 和属性绑定 ★★★★★

这是 UI 逻辑优化最基础、最常见的部分。

## 1. 为什么 Widget Tick 容易产生性能问题？

假设怪物血条在每一帧执行下面的逻辑。

```cpp
void UEnemyHealthWidget::NativeTick(
    const FGeometry& MyGeometry,
    float DeltaTime)
{
    Super::NativeTick(MyGeometry, DeltaTime);

    if (!IsValid(Enemy))
    {
        return;
    }

    // 每帧获取当前生命值
    float HP = Enemy->GetHealth();

    // 每帧获取最大生命值
    float MaxHP = Enemy->GetMaxHealth();

    // 每帧更新血条
    HealthBar->SetPercent(
        MaxHP > 0.f ? HP / MaxHP : 0.f
    );

    // 每帧格式化文本
    HealthText->SetText(
        FText::AsNumber(FMath::RoundToInt(HP))
    );
}
```

即使怪物没有受到任何伤害，这些逻辑依然持续执行。

假设：

- 200 个怪物。
- 每个怪物一个血条。
- 游戏运行在 60 FPS。

每秒执行：

\[
200\times60=12000
\]

也就是每秒执行 12000 次血条更新逻辑。

如果每个控件包含 5 个独立的轮询字段，每秒可能达到 60000 次字段查询。

即使某些 Setter 内部会判断新旧值是否相同，外围的数据读取、函数调用、格式化等开销依然存在。

---

## 2. 优化方案：事件驱动

当生命值发生变化时主动通知 UI。

```mermaid
flowchart TD
    A["怪物受到伤害"] --> B["生命值发生变化"]
    B --> C["广播 OnHealthChanged"]
    C --> D["血条接收事件"]
    D --> E["更新进度条"]
    D --> F["更新生命值文本"]

    G["生命值没有变化"] --> H["无需更新血量 UI"]
```

### 定义委托

```cpp
// 定义生命值变化事件
DECLARE_MULTICAST_DELEGATE_TwoParams(
    FOnHealthChanged,
    float,   // 当前生命值
    float    // 最大生命值
);

class UHealthComponent : public UActorComponent
{
    GENERATED_BODY()

public:
    FOnHealthChanged OnHealthChanged;

    void SetHealth(float NewHealth)
    {
        float ClampedHealth =
            FMath::Clamp(NewHealth, 0.f, MaxHealth);

        // 数据没有变化，直接返回
        if (Health == ClampedHealth)
        {
            return;
        }

        Health = ClampedHealth;

        // 通知所有监听者
        OnHealthChanged.Broadcast(Health, MaxHealth);
    }

private:
    float Health = 100.f;
    float MaxHealth = 100.f;
};
```

### UI 响应事件

```cpp
void UEnemyHealthWidget::UpdateHealth(
    float CurrentHP,
    float MaxHP)
{
    const float Percent = MaxHP > 0.f
        ? FMath::Clamp(CurrentHP / MaxHP, 0.f, 1.f)
        : 0.f;

    // 更新血条
    HealthBar->SetPercent(Percent);

    // 只有显示的整数变化时才更新文本
    const int32 DisplayHP =
        FMath::RoundToInt(CurrentHP);

    if (CachedDisplayHP != DisplayHP)
    {
        CachedDisplayHP = DisplayHP;

        HealthText->SetText(
            FText::AsNumber(DisplayHP)
        );
    }
}
```

注册监听：

```cpp
HealthChangedHandle =
    HealthComponent->OnHealthChanged.AddUObject(
        this,
        &UEnemyHealthWidget::UpdateHealth
    );
```

解除监听：

```cpp
HealthComponent->OnHealthChanged.Remove(
    HealthChangedHandle
);
```

实际项目还需要在绑定时主动同步一次初始数据，在切换目标、关闭界面、回收控件时解绑，同时处理最大生命值变化。

---

## 3. 结合 GAS 实现事件驱动

如果战斗系统使用 GAS，可以直接监听 ASC 的属性变化事件。

```cpp
// 监听生命值属性变化
HealthHandle = ASC
    ->GetGameplayAttributeValueChangeDelegate(
        UCombatAttributeSet::GetHealthAttribute()
    )
    .AddUObject(
        this,
        &UCombatHUDWidget::OnHealthChanged
    );
```

```cpp
void UCombatHUDWidget::OnHealthChanged(
    const FOnAttributeChangeData& Data)
{
    // 变化前的生命值
    const float OldHP = Data.OldValue;

    // 变化后的生命值
    const float NewHP = Data.NewValue;

    // 更新显示
    RefreshHealth(NewHP, CachedMaxHP);
}
```

还需要对 `MaxHealth` 单独注册监听。

这样可以形成完整的数据传递流程。

```mermaid
flowchart TD
    A["GameplayEffect 伤害效果"] --> B["AttributeSet 属性变化"]
    B --> C["ASC 属性变化委托"]
    C --> D["HUD / ViewModel"]
    D --> E["血条更新"]
    D --> F["血量文字更新"]
    D --> G["受击反馈动画"]
```

`GetGameplayAttributeValueChangeDelegate` 是 GAS 提供的属性变化监听接口。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GameplayAbilities/UAbilitySystemComponent/GetGameplayAttri-?application_version=5.3\&utm_source=chatgpt.com)

多人游戏中，UI 可以监听本地 ASC 的属性变化，包括适用的预测和服务器同步结果。

---

## 4. 为什么不推荐使用 UMG 传统属性绑定？

例如在蓝图中给 ProgressBar 的 Percent 点击 Bind，然后在绑定函数中执行：

```text
GetPlayerCharacter
→ Cast To BP_Player
→ GetHealth
→ GetMaxHealth
→ 返回当前血量比例
```

这类传统绑定可能被每帧求值，并产生：

- 蓝图虚拟机执行成本。
- 函数调用成本。
- 对象查询成本。
- 数据类型转换成本。
- 重复的数据计算。

Epic 官方的 UMG 优化指南也建议使用事件驱动更新来替代传统轮询绑定。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/optimization-guidelines-for-umg-in-unreal-engine?utm_source=chatgpt.com)

---

## 5. MVVM 能否解决这个问题？

可以。

UE5 的 MVVM（Model-View-ViewModel，模型－视图－视图模型）可以通过 `FieldNotify` 实现属性变化通知。

```mermaid
flowchart LR
    A["Model<br/>角色属性与背包数据"] --> B["ViewModel<br/>界面展示数据"]
    B --> C["FieldNotify<br/>字段变化通知"]
    C --> D["View<br/>UMG 界面"]
```

简化示例：

```cpp
UPROPERTY(
    BlueprintReadOnly,
    FieldNotify,
    Setter,
    Getter
)
float HealthPercent = 0.f;
```

```cpp
void UCombatViewModel::SetHealthPercent(
    float NewValue)
{
    // 值发生变化时赋值并发送字段通知
    UE_MVVM_SET_PROPERTY_VALUE(
        HealthPercent,
        NewValue
    );
}
```

UE 的 ViewModel 支持通过 FieldNotify 广播字段变化，C++ 实现需要正确触发通知。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/umg-viewmodel-for-unreal-engine?utm_source=chatgpt.com)

| 方式 | 更新机制 | 适用场景 |
|---|---|---|
| Widget Tick | 每帧主动查询 | 必须持续更新的表现 |
| 传统属性 Bind | 轮询求值 | 简单原型 |
| Delegate | 数据变化通知 | 血条、技能、Buff |
| MVVM | 字段变化通知 | 大型复杂业务 UI |

---

# 四、Invalidation Box（失效缓存）★★★★★

这是 UE UI 性能优化中非常重要的知识点。

## 1. 什么是 Invalidation？

Invalidation 翻译为失效。

当一个 UI 控件的数据发生变化，导致之前缓存的布局信息、绘制信息不再有效时，就需要将其标记为失效。

例如：

- 修改文本。
- 修改颜色。
- 修改控件大小。
- 修改控件位置。
- 添加子控件。
- 删除子控件。

Slate 可以根据失效类型决定需要重新执行哪些工作。

---

## 2. Invalidation Box 的原理

假设一个角色属性界面包含：

- 角色头像。
- 背景。
- 装饰边框。
- 属性名称。
- 属性数值。
- 固定图标。

其中大部分内容长期保持不变。

如果没有利用有效缓存，就可能重复进行大量布局和绘制计算。

使用 Invalidation Box 后：

```mermaid
flowchart TD
    A["Invalidation Box"] --> B{"缓存是否有效"}

    B -->|"有效"| C["复用缓存的布局和绘制数据"]

    B -->|"失效"| D["检查失效原因"]
    D --> E["重新计算受影响的控件"]
    E --> F["更新缓存"]

    C --> G["提交绘制"]
    F --> G
```

它可以缓存的内容包括：

- 控件层级相关信息。
- 控件几何信息。
- 布局计算结果。
- 绘制元素等绘制数据。

**Invalidation Box 主要节省 CPU 开销。它不会直接把整棵 UI 树合成为一张纹理。**

即使 UI 没有重新执行 OnPaint，GPU 仍然可能需要绘制这些缓存的内容。

---

## 3. UI 失效类型

UE5 中可以关注 `EInvalidateWidgetReason`。

| 失效类型 | 中文含义 | 常见触发原因 | 典型影响 |
|---|---|---|---|
| Paint | 绘制失效 | 改变颜色 | 重新生成绘制数据 |
| Layout | 布局失效 | 修改尺寸、改变文本尺寸 | 更新布局和绘制 |
| ChildOrder | 子控件顺序失效 | 添加、删除子控件 | 更新层级、布局和绘制 |
| RenderTransform | 渲染变换失效 | 平移、旋转、缩放 | 更新变换及相关绘制数据 |
| Visibility | 可见性失效 | 修改显示状态 | 更新可见性，可能影响布局 |
| Volatility | 易变性失效 | 修改 Volatile | 调整缓存与更新策略 |

一般而言：

**单纯绘制失效的代价通常低于布局失效，频繁修改控件树结构的代价往往更高。**

实际影响范围还取决于父子控件的布局依赖、引擎版本以及缓存路径。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/invalidation-in-slate-and-umg-for-unreal-engine?utm_source=chatgpt.com)

---

## 4. 举例理解不同类型的失效

### 情况一：修改血条颜色

```cpp
HealthBar->SetFillColorAndOpacity(
    FLinearColor::Red
);
```

通常主要影响绘制。

控件尺寸没有发生变化，父控件一般无需重新计算布局。

### 情况二：修改文字内容

```cpp
HealthText->SetText(
    FText::FromString(TEXT("100000"))
);
```

假设原来的文字是：

```text
999
```

现在变成：

```text
100000
```

文字宽度发生变化，可能导致：

- TextBlock 的期望尺寸发生变化。
- 父 HorizontalBox 重新计算尺寸。
- 其他兄弟控件位置发生变化。
- 相关控件重新绘制。

### 情况三：反复添加和删除子控件

```cpp
BuffPanel->ClearChildren();

for (const auto& Buff : BuffList)
{
    UBuffWidget* Widget =
        CreateWidget<UBuffWidget>(...);

    BuffPanel->AddChild(Widget);
}
```

即使只有一个 Buff 的层数发生变化，也重新创建整个 Buff 列表。

这会同时引入：

- UObject 创建成本。
- Slate 控件创建成本。
- 控件树结构变化。
- 布局失效。
- 绘制失效。
- 后续 GC 压力。

更好的做法是根据 Buff ID 找到对应控件，仅更新发生变化的部分。

---

## 5. 动静分离

### 不合理的结构

```mermaid
flowchart TD
    A["Invalidation Box"] --> B["背景"]
    A --> C["角色头像"]
    A --> D["持续变化的倒计时"]
    A --> E["每帧变化的血条动画"]
    A --> F["装饰边框"]
```

动态内容持续产生失效，可能降低缓存收益。

### 推荐的结构

```mermaid
flowchart TD
    A["战斗 HUD"] --> B["静态区域"]
    A --> C["动态区域"]

    B --> D["Invalidation Box"]
    D --> E["背景与边框"]
    D --> F["固定图标"]

    C --> G["生命值"]
    C --> H["技能倒计时"]
    C --> I["伤害反馈"]
```

核心思想是让变化频率相近的内容集中管理，减少高频变化对大型静态区域的影响。

---

## 6. Global Invalidation（全局失效缓存）

UE5 支持全局失效缓存。

控制变量：

```ini
Slate.EnableGlobalInvalidation=1
```

启用后，`SWindow` 作为整个窗口的失效缓存根节点。

此时窗口内部的普通 Invalidation Box 会被停用，由窗口统一管理缓存。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/invalidation-in-slate-and-umg-for-unreal-engine?utm_source=chatgpt.com)

因此项目使用了 Global Invalidation 后，需要先确认当前缓存机制，再决定如何调整控件结构。

---

## 7. Volatile（易变控件）

如果某个控件每帧都需要更新，例如：

- 持续旋转的图标。
- 实时变化的波形。
- 持续移动的指示器。
- 高频变化的自定义绘制内容。

可以考虑将其设置为 Volatile。

```cpp
MyWidget->ForceVolatile(true);
```

Volatile 控件及其相关子控件的 Paint 数据不会按照普通静态控件的方式缓存，会持续重绘，布局仍然可以在条件允许时复用。

这样能够降低反复维护无效绘制缓存的成本。

**Volatile 应尽量设置在较小的动态子树上。** 如果整个 HUD 都设置为 Volatile，可能失去大量缓存收益。

---

# 五、Retainer Box（离屏渲染缓存）★★★★★

## 1. Retainer Box 的原理

Retainer Box 会先将子控件渲染到一张 Render Target（渲染目标纹理）上。

然后在最终 UI 中绘制这张纹理。

```mermaid
flowchart TD
    A["Retainer Box"] --> B["背景"]
    A --> C["图标"]
    A --> D["文字"]
    A --> E["边框"]

    B --> F["离屏渲染"]
    C --> F
    D --> F
    E --> F

    F --> G["Render Target 纹理"]
    G --> H["最终 UI 合成"]
```

例如一个复杂的小地图 UI 原本需要多次绘制。

使用 Retainer Box 后，在无需刷新纹理的帧中，可以直接复用之前生成的纹理。

最终合成时通常只需要绘制该纹理对应的少量批次。

---

## 2. 降低 UI 刷新频率

Retainer Box 有两个非常重要的参数。

| 参数 | 含义 |
|---|---|
| Phase | 当前控件在哪个阶段刷新 |
| Phase Count | 刷新周期包含多少帧 |

假设游戏运行在 60 FPS，并且按 Phase 调度刷新。

| Phase | Phase Count | 理论刷新频率 |
|---|---|---|
| 0 | 1 | 60 FPS |
| 0 | 2 | 30 FPS |
| 0 | 3 | 20 FPS |
| 0 | 4 | 15 FPS |
| 0 | 6 | 10 FPS |

例如：

```cpp
// 每隔三帧刷新一次
RetainerBox->SetRenderingPhase(0, 3);
```

其刷新规律可理解为：

```cpp
if (FrameNumber % PhaseCount == Phase)
{
    // 更新离屏渲染纹理
    RenderToTexture();
}
```

还需要结合 `RenderOnPhase`、`RenderOnInvalidation` 等设置判断实际刷新时机。[Unreal Python 5.4 (Experimental) documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/RetainerBox?application_version=5.4\&utm_source=chatgpt.com)

---

## 3. 分帧刷新

假设存在三个复杂 UI：

- 小地图。
- 任务面板。
- 队伍信息。

如果全部设置为每三帧同时更新，就会产生周期性性能尖峰。

可以使用不同 Phase 错开更新。

| 游戏帧 | 小地图 Phase 0 | 任务面板 Phase 1 | 队伍信息 Phase 2 |
|---|---|---|---|
| 第 0 帧 | 刷新 | 缓存 | 缓存 |
| 第 1 帧 | 缓存 | 刷新 | 缓存 |
| 第 2 帧 | 缓存 | 缓存 | 刷新 |
| 第 3 帧 | 刷新 | 缓存 | 缓存 |
| 第 4 帧 | 缓存 | 刷新 | 缓存 |
| 第 5 帧 | 缓存 | 缓存 | 刷新 |

```cpp
MiniMap->SetRenderingPhase(0, 3);

QuestPanel->SetRenderingPhase(1, 3);

TeamPanel->SetRenderingPhase(2, 3);
```

这样可以将集中在某一帧的大量更新成本分摊到不同帧。

注意，降低 Retainer Box 的绘制频率不会自动降低外部业务逻辑的执行频率。小地图数据查询、SceneCapture 等仍然需要分别优化。

---

## 4. Retainer Box 的缺点

### 额外显存消耗

假设一张纹理为 RGBA8 格式。

每个像素占用 4 字节。

一张 1920 × 1080 的 Render Target：

\[
1920\times1080\times4
\]

约为：

\[
7.91\text{ MiB}
\]

| 分辨率 | 单张 RGBA8 纹理理论大小 |
|---|---:|
| 512 × 512 | 1 MiB |
| 1024 × 1024 | 4 MiB |
| 1920 × 1080 | 7.91 MiB |
| 2560 × 1440 | 14.06 MiB |
| 3840 × 2160 | 31.64 MiB |

实际分配还可能受到纹理格式、对齐和额外缓冲等因素影响。

### 其他缺点

- 重绘时存在额外的离屏渲染成本。
- 最终合成还需要采样纹理。
- 降频可能造成视觉延迟。
- 缩放时可能出现清晰度问题。
- 每帧重绘复杂 Retainer Box 可能比直接绘制更慢。

Epic 官方也指出 Retainer Panel 在重绘时具有较高成本，同时需要额外的渲染目标内存。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/invalidation-in-slate-and-umg-for-unreal-engine?utm_source=chatgpt.com)

---

## 5. Invalidation Box 和 Retainer Box 的区别

**这道题非常适合 UE 客户端面试。**

| 对比项 | Invalidation Box | Retainer Box |
|---|---|---|
| 中文 | 失效缓存 | 离屏渲染缓存 |
| 缓存内容 | 布局、几何、绘制数据 | 渲染后的纹理及相关缓存 |
| 核心优化目标 | 减少 CPU 重复计算 | 管理重绘频率和最终绘制批次 |
| 额外 Render Target | 不需要 | 需要 |
| 能否降低最终 Draw Call | 通常不直接降低 | 通常可以 |
| 能否设置分帧刷新 | 不直接提供 Phase 调度 | 可以 |
| 内存成本 | 相对较低 | 相对较高 |
| 视觉延迟 | 通常没有额外降频延迟 | 降频时可能存在 |
| 适用场景 | 静态复杂界面 | 可接受低频刷新的复杂界面 |

---

# 六、Draw Call 与 UI 合批优化 ★★★★★

## 1. 什么是 Draw Call？

Draw Call 是 CPU 向图形渲染系统提交的一次绘制命令。

每次绘制可能涉及：

- 设置纹理。
- 设置 Shader（着色器）。
- 设置混合状态。
- 设置裁剪状态。
- 绑定顶点和索引数据。
- 提交绘制命令。

即使 UI 只有简单的矩形，大量独立的 Draw Call 依然会增加渲染线程和 RHI 的压力。

---

## 2. Slate 如何合批？

Slate 会把兼容的绘制元素合并为绘制批次。

相关源码类型：

```cpp
FSlateDrawElement

FSlateElementBatcher

FSlateElementBatch

FSlateRenderBatch

FSlateBatchData
```

基本过程：

```mermaid
flowchart TD
    A["多个 UI 绘制元素"] --> B["检查绘制层级"]
    B --> C["检查纹理与材质"]
    C --> D["检查裁剪与渲染状态"]
    D --> E{"是否满足合批条件"}

    E -->|"满足"| F["合并至兼容批次"]
    E -->|"不满足"| G["建立独立批次"]

    F --> H["提交绘制命令"]
    G --> H
```

影响合批的主要因素：

| 因素 | 原因 |
|---|---|
| Layer ID | 绘制层级需要保证正确遮挡关系 |
| Texture | 使用不同纹理资源 |
| Material | 使用不同材质资源或状态 |
| Shader Type | 使用不同着色器路径 |
| Clipping | 裁剪区域不同 |
| Draw Effects | 绘制效果和渲染状态不同 |
| Scene Index | 所属渲染场景不同 |

Slate 的批次结构及兼容性判断可以从 `FSlateRenderBatchParams::IsBatchableWith` 等接口入手分析。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/SlateCore/FSlateRenderBatchParams?utm_source=chatgpt.com)

---

## 3. 使用图集（Texture Atlas）

假设有四个技能图标。

### 独立纹理

| 控件 | 使用纹理 |
|---|---|
| 普通攻击 | Texture A |
| 闪避 | Texture B |
| 技能 | Texture C |
| 大招 | Texture D |

如果每个控件使用不同的纹理资源，通常需要分开处理绘制批次。

### 使用图集

```mermaid
flowchart TD
    A["技能图标图集"] --> B["普通攻击 UV 区域"]
    A --> C["闪避 UV 区域"]
    A --> D["技能 UV 区域"]
    A --> E["大招 UV 区域"]

    B --> F["共享纹理资源"]
    C --> F
    D --> F
    E --> F

    F --> G["满足其他条件时合批"]
```

不同图标使用同一张纹理，通过不同的 UV 坐标采样不同区域。

优点：

- 减少纹理切换。
- 增加合批机会。
- 减少部分绘制提交成本。

但是需要注意，UE 的普通 UMG Texture2D 资源不能一概假定会自动合成图集。项目需要使用合适的 Atlas 资源、Brush UV 或自定义绘制方案。

图集也不宜无限增大，否则可能导致一个小图标引用了整张大型纹理，增加资源驻留成本。

推荐根据使用场景划分：

- 战斗 HUD 图集。
- 通用按钮图集。
- 背包图集。
- 商城图集。
- 特定活动图集。

---

## 4. 为什么 Canvas Panel 容易增加 Draw Call？

Canvas Panel 支持：

- 自由定位。
- 锚点。
- ZOrder。
- 控件重叠。
- 独立尺寸。

为了保证控件之间的绘制顺序，它可能产生更多 Layer。

例如：

| 控件 | Layer ID |
|---|---:|
| 背景 | 0 |
| 图片 A | 1 |
| 图片 B | 2 |
| 图片 C | 3 |
| 图片 D | 4 |

即使这些图片共享纹理，当它们位于不同层级时，通常也无法合并为同一个普通绘制批次。

实际 Layer 分配还会受到 Canvas 的 ZOrder、子控件实现和引擎配置影响。

Epic 官方建议减少不必要的 Canvas Panel 嵌套，并指出 Overlay 也可能增加绘制层级。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/optimization-guidelines-for-umg-in-unreal-engine?utm_source=chatgpt.com)

### 常见容器的选择

| 容器 | 适用场景 |
|---|---|
| Canvas Panel | HUD 根节点、自由定位 |
| Horizontal Box | 横向排列 |
| Vertical Box | 纵向排列 |
| Grid Panel | 网格布局 |
| Uniform Grid Panel | 等尺寸网格 |
| Overlay | 图片、边框、文字叠加 |
| Size Box | 约束控件尺寸 |
| Spacer | 简单占位和间距 |

### 不合理设计

一个背包格子的内部层级：

```text
Canvas Panel
    Canvas Panel
        Overlay
            Canvas Panel
                Image
                TextBlock
                Border
```

可以简化为：

```text
Overlay
    Image
    Border
    TextBlock
```

如果有 500 个格子，每个格子减少 3 个不必要的容器，就可以减少约 1500 个控件节点。

---

## 5. 减少 Clipping（裁剪）

例如每一个背包格子都开启：

```text
Clip To Bounds
```

不同裁剪区域会限制 Slate 的批次合并。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/SlateCore/EWidgetClipping?utm_source=chatgpt.com)

优化方案：

- 在列表父容器统一裁剪。
- 普通子控件尽量继承父控件裁剪。
- 确实存在内容溢出时才开启额外裁剪。
- 避免大量嵌套复杂裁剪。

---

# 七、Overdraw（重复绘制）优化 ★★★★★

这是 UI GPU 优化的核心。

## 1. 什么是 Overdraw？

同一个屏幕像素被多次绘制，就会产生重复绘制。

例如角色属性界面：

```mermaid
flowchart TD
    A["3D 游戏场景"] --> B["全屏黑色遮罩"]
    B --> C["全屏半透明背景"]
    C --> D["半透明装饰图片"]
    D --> E["角色立绘"]
    E --> F["发光叠加效果"]
    F --> G["最终画面"]
```

某个屏幕位置可能经历多次：

- 纹理采样。
- 像素着色。
- 透明混合。
- 颜色缓冲读写。

---

## 2. 为什么 UI 容易产生 Overdraw？

大量 UI 使用透明混合。

普通 Alpha Blend 的颜色计算为：

\[
C_{out}=\alpha C_{src}+(1-\alpha)C_{dst}
\]

其中：

| 参数 | 含义 |
|---|---|
| \(C_{src}\) | 当前 UI 的颜色 |
| \(C_{dst}\) | 原有背景颜色 |
| \(\alpha\) | 当前 UI 透明度 |
| \(C_{out}\) | 最终输出颜色 |

因为最终颜色依赖背景颜色，透明 UI 通常无法像具有有效深度遮挡的不透明场景物体一样，充分利用深度剔除来避免所有底层绘制。

---

## 3. 举例计算 Overdraw 成本

假设游戏分辨率为 1920 × 1080。

屏幕像素数：

\[
1920\times1080=2073600
\]

如果有 5 层完整覆盖屏幕的 UI：

\[
2073600\times5=10368000
\]

每帧理论上产生约 1037 万次像素覆盖。

在 60 FPS 下：

\[
10368000\times60\approx6.22亿
\]

每秒约 6.22 亿次像素覆盖。

这是简化的覆盖量估算，实际 GPU 执行成本还与裁剪、材质、采样次数、硬件架构等有关。

---

## 4. 如何优化 Overdraw？

### ① 减少全屏背景叠加

例如原本有：

- 全屏黑色遮罩。
- 全屏渐变背景。
- 全屏装饰纹理。
- 全屏暗角。
- 全屏噪声。

可以考虑将固定视觉效果预先合并到同一张纹理，或者通过一个成本合理的材质完成。

### ② 减少透明图片的空白区域

假设一张 1024 × 1024 的图片，实际只有中心 128 × 128 的区域存在内容。

即使其他位置的 Alpha 为 0，这些区域依然可能产生像素着色和采样工作。

可以采取：

- 裁剪图片透明边缘。
- 缩小实际绘制矩形。
- 为特殊形状使用合适的自定义几何。
- 减少过大的发光贴图。

### ③ 减少全屏模糊

`Background Blur` 背景模糊可能需要额外采样和渲染处理。

优化方式：

- 缩小模糊区域。
- 降低模糊强度和半径。
- 限制同时存在的模糊控件。
- 低画质设备使用静态背景或半透明遮罩。

### ④ 全屏 UI 覆盖场景时减少场景成本

例如进入：

- 背包。
- 商城。
- 角色养成。
- 地图。
- 剧情图鉴。

如果 UI 完全覆盖了 3D 世界，可以根据业务需求：

- 降低不必要的场景渲染成本。
- 使用缓存的场景截图。
- 降低背景场景更新频率。
- 暂停非必要视觉特效。
- 限制角色预览 SceneCapture 的更新。

多人游戏需要保留必要的网络和游戏逻辑更新，不能因为打开菜单就随意暂停整个世界。

---

# 八、列表虚拟化优化 ★★★★★

这是大型游戏背包、商城、好友列表、邮件系统中最重要的优化之一。

## 1. 普通 ScrollBox 的问题

假设背包中有 10000 个道具。

如果使用普通 ScrollBox：

```cpp
for (const FItemData& Item : InventoryItems)
{
    UItemWidget* Widget =
        CreateWidget<UItemWidget>(
            GetWorld(),
            ItemWidgetClass
        );

    Widget->SetItemData(Item);

    ScrollBox->AddChild(Widget);
}
```

将创建 10000 个道具控件。

即使屏幕中只能显示 20 个道具，其余控件仍然已经被创建，并占用内存。

如果每个格子包含 8 个子控件，就可能产生约 80000 个子控件。

由此带来：

- 创建卡顿。
- 大量 UObject。
- 大量 Slate 控件。
- 布局计算成本。
- 资源引用。
- GC 压力。

---

## 2. ListView（虚拟列表）的原理

ListView 将数据和显示控件分离。

```mermaid
flowchart TD
    A["10000 条背包数据"] --> B["ListView"]

    B --> C["当前可视范围"]
    B --> D["屏幕外数据"]

    C --> E["创建少量 Entry 控件"]
    D --> F["保留数据"]

    E --> G["滚动列表"]
    G --> H["回收离开可视范围的控件"]
    H --> I["复用控件显示新数据"]
```

例如：

| 数据数量 | 10000 |
|---|---:|
| 屏幕可见数量 | 20 |
| 示例预留数量 | 4 |
| 示例实际显示控件数量 | 24 |

这里的 24 是示意值，实际数量由视口大小、列表实现和当前滚动状态决定。

UE 官方文档明确区分了 Item（列表数据）和 Entry（显示控件），ListView 支持虚拟化，而 ScrollBox 本身不支持虚拟化。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/UMG/UListView?application_version=5.8\&utm_source=chatgpt.com)

---

## 3. 控件复用过程

假设屏幕只显示 5 个道具。

初始状态：

| 控件实例 | 显示数据 |
|---|---|
| Widget A | 道具 1 |
| Widget B | 道具 2 |
| Widget C | 道具 3 |
| Widget D | 道具 4 |
| Widget E | 道具 5 |

向下滚动一行：

| 控件实例 | 显示数据 |
|---|---|
| Widget B | 道具 2 |
| Widget C | 道具 3 |
| Widget D | 道具 4 |
| Widget E | 道具 5 |
| Widget A | 道具 6 |

Widget A 被复用，用于展示道具 6。

这个过程避免了每次滚动都创建和销毁新的控件。

---

## 4. UE5 C++ 实现

定义列表数据对象：

```cpp
UCLASS()
class UItemData : public UObject
{
    GENERATED_BODY()

public:

    UPROPERTY()
    int32 ItemID = 0;

    UPROPERTY()
    FText ItemName;

    UPROPERTY()
    int32 Count = 0;

    UPROPERTY()
    TSoftObjectPtr<UTexture2D> Icon;
};
```

定义列表控件：

```cpp
UCLASS()
class UInventoryEntry
    : public UUserWidget
    , public IUserObjectListEntry
{
    GENERATED_BODY()

protected:

    virtual void NativeOnListItemObjectSet(
        UObject* ListItemObject
    ) override;

    virtual void NativeOnEntryReleased() override;

    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UTextBlock> ItemNameText;

    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UTextBlock> CountText;
};
```

设置显示数据：

```cpp
void UInventoryEntry::NativeOnListItemObjectSet(
    UObject* ListItemObject)
{
    IUserObjectListEntry::NativeOnListItemObjectSet(
        ListItemObject
    );

    UItemData* Data =
        Cast<UItemData>(ListItemObject);

    if (!Data)
    {
        return;
    }

    // 更新物品名称
    ItemNameText->SetText(Data->ItemName);

    // 更新数量
    CountText->SetText(
        FText::AsNumber(Data->Count)
    );

    // 此处应重置其他复用状态
    // 并按需异步加载对应图标
}
```

控件被释放时：

```cpp
void UInventoryEntry::NativeOnEntryReleased()
{
    // 解除旧数据事件绑定

    // 取消或作废旧的异步加载请求

    // 停止旧动画

    // 清除之前的显示状态

    IUserListEntry::NativeOnEntryReleased();
}
```

### 非常重要的注意事项

虚拟列表控件会被反复复用，因此：

**不要将每次道具数据更新仅仅写在 Construct 或 NativeConstruct 中。**

应该在 `NativeOnListItemObjectSet()` 中处理新的数据绑定。

控件复用时通常不会重新执行完整的创建和销毁生命周期。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/UMG/IUserObjectListEntry?utm_source=chatgpt.com)

---

## 5. 列表复用导致图片错乱怎么办？

这是非常常见的商业项目问题。

假设：

1. Widget A 用于显示道具 1001。
2. 开始异步加载道具 1001 的图标。
3. 玩家快速滚动列表。
4. Widget A 被复用，开始显示道具 2002。
5. 道具 1001 的图标异步加载完成。
6. 旧回调将错误图片设置到当前 Widget A。

解决方式是使用请求版本号。

```cpp
// 每次更换显示数据时递增
const uint64 CurrentVersion = ++RequestVersion;

// 使用弱引用，防止异步回调访问已销毁控件
TWeakObjectPtr<UInventoryEntry> WeakThis(this);

// 异步完成回调示意
auto OnLoaded = [WeakThis, CurrentVersion]()
{
    if (!WeakThis.IsValid())
    {
        return;
    }

    // 当前控件已经用于其他数据
    if (WeakThis->RequestVersion != CurrentVersion)
    {
        return;
    }

    // 只有最新请求可以更新图片
    WeakThis->ApplyLoadedIcon();
};
```

在控件回收时同样递增版本号，必要时取消旧请求。

---

## 6. ScrollBox、ListView、TileView 的区别

| 控件 | 虚拟化 | 适用场景 |
|---|---|---|
| ScrollBox | 不支持 | 少量设置选项、简单滚动内容 |
| ListView | 支持 | 邮件、好友、任务列表 |
| TileView | 支持 | 背包、商城、角色图鉴 |
| TreeView | 支持 | 树形目录、分类列表 |

另外应避免将虚拟列表嵌套在同方向、没有合理尺寸约束的 ScrollBox 中，这可能导致可视范围异常扩大，削弱虚拟化收益。

---

# 九、UI 对象池优化 ★★★★★

## 1. 为什么 UI 需要对象池？

动作游戏中大量 UI 会被频繁创建和销毁。

例如：

- 伤害飘字。
- 暴击提示。
- 怪物血条。
- Buff 图标。
- 拾取提示。
- 连击数字。
- 系统通知。

假设一次范围攻击命中 100 个怪物。

```cpp
for (const FHitResult& Hit : Hits)
{
    UDamageWidget* Widget =
        CreateWidget<UDamageWidget>(
            GetWorld(),
            DamageWidgetClass
        );

    Widget->AddToViewport();

    Widget->PlayDamageAnimation();
}
```

动画结束后：

```cpp
Widget->RemoveFromParent();
```

如果攻击持续发生，就会不断创建新的 UObject 和 Slate 控件。

`RemoveFromParent()` 仅负责从父级或视口移除控件，对象在没有有效强引用后，才可能在后续 GC 中被回收。

---

## 2. 对象池原理

```mermaid
flowchart TD
    A["需要显示伤害数字"] --> B{"对象池是否有空闲控件"}

    B -->|"有"| C["复用空闲控件"]
    B -->|"没有"| D["创建新控件"]

    C --> E["初始化伤害数据"]
    D --> E

    E --> F["播放飘字动画"]
    F --> G["动画结束"]
    G --> H["重置控件状态"]
    H --> I["归还对象池"]
    I --> B
```

---

## 3. C++ 简化实现

```cpp
// 空闲控件
UPROPERTY(Transient)
TArray<TObjectPtr<UDamageWidget>> FreeWidgets;

// 使用中的控件
UPROPERTY(Transient)
TArray<TObjectPtr<UDamageWidget>> ActiveWidgets;
```

获取控件：

```cpp
UDamageWidget* UDamageWidgetManager::Acquire()
{
    UDamageWidget* Widget = nullptr;

    if (!FreeWidgets.IsEmpty())
    {
        // 优先复用
        Widget = FreeWidgets.Pop();
    }
    else
    {
        // 对象池不足时创建
        Widget = CreateWidget<UDamageWidget>(
            GetWorld(),
            DamageWidgetClass
        );
    }

    if (!Widget)
    {
        return nullptr;
    }

    ActiveWidgets.Add(Widget);

    Widget->SetVisibility(
        ESlateVisibility::HitTestInvisible
    );

    return Widget;
}
```

回收控件：

```cpp
void UDamageWidgetManager::Release(
    UDamageWidget* Widget)
{
    if (!IsValid(Widget))
    {
        return;
    }

    // 避免重复回收
    if (ActiveWidgets.RemoveSingleSwap(Widget) == 0)
    {
        return;
    }

    // 停止所有动画
    Widget->StopAllAnimations();

    // 清理之前的状态
    Widget->ResetDamageData();

    // 隐藏，避免参与正常布局和绘制
    Widget->SetVisibility(
        ESlateVisibility::Collapsed
    );

    FreeWidgets.Add(Widget);
}
```

上述代码展示对象池核心逻辑，实际项目还需要处理父容器挂载、容量限制、世界切换及无效控件清理。

---

## 4. UE 本身是否有 Widget 对象池？

有。

```cpp
FUserWidgetPool
```

主要用于管理 UUserWidget 的复用。

常见接口包括：

```cpp
GetOrCreateInstance()

Release()

ReleaseAll()

ReleaseAllSlateResources()

ResetPool()
```

使用时需要特别关注 Slate 资源释放以及 UObject 引用关系，避免界面已经关闭，池中的控件和相关资源仍长期驻留。

---

## 5. 对象池的缺点

对象池通过增加一定常驻内存，使创建和销毁成本更加稳定。

需要防止：

- 对象池无限增长。
- 旧委托未解除。
- 旧动画继续播放。
- 异步加载回调污染新数据。
- 控件引用已经无效的目标。
- 跨关卡持有旧世界对象。

可以设置合理的容量上限，并在场景切换或者低负载阶段释放多余对象。

---

# 十、UI 布局重建优化 ★★★★★

## 1. 避免频繁修改布局属性

下面这些操作可能导致布局或相关绘制数据更新：

```cpp
SizeBox->SetWidthOverride(NewWidth);

CanvasSlot->SetSize(NewSize);

CanvasSlot->SetPosition(NewPosition);

TextBlock->SetText(NewText);

Widget->SetVisibility(...);
```

尤其要注意在 Tick 中持续修改这些属性。

例如实现一个血条：

```cpp
// 每帧修改控件实际宽度
SizeBox->SetWidthOverride(
    MaxWidth * HealthPercent
);
```

这种方式可能导致布局重新计算。

可以考虑使用：

```cpp
HealthBar->SetPercent(HealthPercent);
```

或者在固定尺寸的 UI 材质中使用参数控制填充比例。

这样可以让血条的外部布局保持稳定。

---

## 2. Layout Transform 和 Render Transform

| 对比 | Layout Transform | Render Transform |
|---|---|---|
| 中文 | 布局变换 | 渲染变换 |
| 主要作用 | 参与实际布局排列 | 对布局结果进行视觉变换 |
| 影响兄弟控件位置 | 可能 | 通常不会改变兄弟控件的布局分配 |
| 影响父控件尺寸 | 可能 | 通常不改变期望尺寸 |
| 适用场景 | 界面排版 | 飘字、抖动、视觉位移 |

例如伤害飘字：

```cpp
// 修改视觉偏移
DamageText->SetRenderTranslation(
    FVector2D(0.f, -OffsetY)
);
```

可以减少改变父子布局关系的需求。

不过 Render Transform 本身仍可能产生失效、几何更新和重新绘制开销，不能理解为零成本。

---

## 3. 避免频繁调用 ForceLayoutPrepass

```cpp
Widget->ForceLayoutPrepass();
```

该函数会强制执行布局预计算。

例如：

```cpp
for (int32 i = 0; i < 100; ++i)
{
    Panel->AddChild(CreateEntry());

    // 每加入一个就重新计算
    Panel->ForceLayoutPrepass();
}
```

如果每次调用都需要遍历不断增长的子树，理论上可能产生：

\[
1+2+3+\dots+100=5050
\]

次节点级计算量。

优化后：

```cpp
for (int32 i = 0; i < 100; ++i)
{
    Panel->AddChild(CreateEntry());
}

// 确实需要立即获得尺寸时再调用
Panel->ForceLayoutPrepass();
```

一般情况下，Slate 本身就会进行必要的 Prepass。只有当本帧动态添加控件，并且必须立即使用最新布局结果时，才需要考虑额外调用。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/UMG/UWidget/ForceLayoutPrepass?lang=en-US\&utm_source=chatgpt.com)

---

# 十一、UI 可见性优化 ★★★★

## 1. Visibility 的五种状态

这是 UE 面试中非常常见的基础题。

| Visibility | 中文 | 是否显示 | 是否占布局空间 | 自身接受点击 | 子控件接受点击 |
|---|---|---|---|---|---|
| Visible | 可见 | 是 | 是 | 是 | 是 |
| Hidden | 隐藏 | 否 | 是 | 否 | 否 |
| Collapsed | 折叠 | 否 | 否 | 否 | 否 |
| HitTestInvisible | 自身及子控件不可命中 | 是 | 是 | 否 | 否 |
| SelfHitTestInvisible | 仅自身不可命中 | 是 | 是 | 否 | 是 |

点击能力还取决于控件自身是否支持输入以及其他父级设置。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/UMG/Components/ESlateVisibility?application_version=5.5\&utm_source=chatgpt.com)

---

## 2. Hidden 和 Collapsed 的区别

假设一个 VerticalBox 包含三个按钮：

| 控件 | 高度 |
|---|---:|
| Button A | 100 |
| Button B | 100 |
| Button C | 100 |

如果 Button B 设置成 Hidden：

- Button B 不显示。
- 保留原来占据的 100 高度。
- Button C 位置基本保持不变。

如果设置成 Collapsed：

- Button B 不显示。
- 不再占据布局空间。
- Button C 向上移动。

对于长期不使用的界面，通常可以使用 Collapsed。

但频繁切换 Collapsed 也可能导致布局失效，因此需要结合场景判断。

---

## 3. Hit Test（命中检测）优化

UE 需要处理鼠标、触摸、按钮等输入。

纯展示控件通常无需参与输入命中检测。

例如：

- 怪物血条。
- 伤害飘字。
- 装饰背景。
- 准星。
- 受击特效。
- 普通 HUD 图标。

```cpp
Widget->SetVisibility(
    ESlateVisibility::HitTestInvisible
);
```

如果容器自身不需要响应输入，但内部按钮需要交互：

```cpp
Widget->SetVisibility(
    ESlateVisibility::SelfHitTestInvisible
);
```

---

## 4. 透明度设为 0 是否等于隐藏？

不等于。

```cpp
Widget->SetRenderOpacity(0.f);
```

主要改变渲染透明度。

即使某些绘制路径能够跳过完全透明的内容，布局占位、数据绑定、输入检测、外部委托等工作仍然可能存在。

因此需要隐藏控件时，直接使用合适的 Visibility，并按需停止相关业务更新。

---

# 十二、UI 文本优化 ★★★★

## 1. 为什么文本比较昂贵？

文字渲染可能涉及：

- 字符串格式化。
- 本地化处理。
- 字形查找。
- 字体回退。
- 字形排版。
- 自动换行。
- 文本尺寸测量。
- 字形缓存。
- 字体图集更新。

中文字体的潜在字形数量很多，首次出现某些字符时，还可能涉及新的字形生成和缓存。

---

## 2. 避免每帧 SetText

例如技能倒计时：

```cpp
void UpdateCooldown(float RemainingTime)
{
    CooldownText->SetText(
        FText::AsNumber(RemainingTime)
    );
}
```

如果 UI 只显示整数秒，完全没有必要每帧重新构造文本。

```cpp
void UpdateCooldown(float RemainingTime)
{
    const int32 Seconds =
        FMath::CeilToInt(
            FMath::Max(RemainingTime, 0.f)
        );

    // 显示内容没变就跳过
    if (Seconds == CachedSeconds)
    {
        return;
    }

    CachedSeconds = Seconds;

    CooldownText->SetText(
        FText::AsNumber(Seconds)
    );
}
```

假设一个技能冷却 10 秒，在 60 FPS 下：

| 更新方式 | 文本更新次数 |
|---|---:|
| 每帧更新 | 约 600 次 |
| 整秒变化更新 | 约 10～11 次 |
| 每 0.1 秒更新 | 约 100 次 |

还可以进一步通过集中计时器减少每帧检查。

---

## 3. TextBlock 和 RichTextBlock

| 对比 | TextBlock | RichTextBlock |
|---|---|---|
| 普通文本 | 支持 | 支持 |
| 多种样式 | 有限 | 支持 |
| 标签解析 | 通常不需要 | 需要 |
| 图片嵌入 | 不直接支持 | 可通过装饰器实现 |
| 处理复杂度 | 较低 | 较高 |

例如伤害数字、血量、金币数量、倒计时，优先使用 TextBlock。

聊天、带物品链接的系统消息、复杂技能描述等场景再使用 RichTextBlock。

---

## 4. 字体优化建议

- 统一常用字体和字号。
- 减少大量不同的描边组合。
- 避免不必要的动态字号变化。
- 高频数字使用稳定的显示宽度。
- 按需预热常用数字和关键字符。
- 避免大量动态富文本重建。
- 控制多语言字体回退的复杂度。

尤其是伤害数字，可以考虑使用专用数字字体或数字图集。

---

# 十三、UI 动画优化 ★★★★

UI 动画同样会产生持续的性能消耗。

## 1. 常见动画实现方式

| 动画方式 | CPU 成本 | GPU 成本 | 适用场景 |
|---|---|---|---|
| UMG Animation | 中到高 | 取决于视觉内容 | 面板入场、按钮动画 |
| Blueprint Tick | 取决于逻辑 | 取决于视觉内容 | 少量简单动画 |
| C++ 集中更新 | 可控 | 取决于视觉内容 | 大量飘字 |
| UI 材质动画 | 通常较低 | 取决于材质复杂度 | 流光、技能冷却 |
| 持续修改布局 | 通常较高 | 取决于重绘范围 | 特殊排版需求 |

UMG 动画使用 Sequencer 相关机制，存在动画初始化、属性路径解析和每帧求值等开销。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/optimization-guidelines-for-umg-in-unreal-engine?utm_source=chatgpt.com)

---

## 2. 使用材质实现技能冷却

例如技能冷却扇形遮罩。

传统方案可能每帧：

- 更新 Widget。
- 修改遮罩。
- 更新旋转角度。
- 更新文本。

可以将扇形遮罩交给 UI 材质计算。

技能开始时传入：

```cpp
CooldownMID->SetScalarParameterValue(
    TEXT("StartTime"),
    StartTime
);

CooldownMID->SetScalarParameterValue(
    TEXT("Duration"),
    Duration
);
```

材质内部利用时间计算：

\[
Progress=
Saturate\left(
\frac{Time-StartTime}{Duration}
\right)
\]

剩余比例：

\[
Remaining=1-Progress
\]

随后根据 UV 坐标计算当前像素对应的角度，从而实现扇形遮罩。

这样可以减少 CPU 每帧修改控件的工作。

实际项目还需要确保传入的开始时间和材质使用同一时间基准，同时处理暂停、时间缩放、冷却修改以及服务器纠正。

### 注意

- 材质依然消耗 GPU。
- 大量不同的动态材质实例可能影响合批。
- 放在低频刷新的 Retainer Box 内，视觉刷新频率也会受到限制。

---

# 十四、UI 资源加载和内存优化 ★★★★★

## 1. 为什么打开 UI 会卡顿？

假设主界面直接引用：

- 背包。
- 商城。
- 角色养成。
- 任务。
- 活动。
- 1000 个物品图标。
- 100 张角色立绘。

如果这些资源通过大量硬引用连接，加载主界面时可能连带加载许多当前用不到的资源。

```mermaid
flowchart TD
    A["主界面 Widget"] --> B["背包界面"]
    A --> C["商城界面"]
    A --> D["角色养成界面"]

    B --> E["大量物品图标"]
    C --> F["大量商品图片"]
    D --> G["角色立绘与模型资源"]
```

这可能导致：

- 首次加载卡顿。
- 内存占用过高。
- 纹理显存占用过高。
- 首次创建大量 UObject。
- 后续 GC 成本增加。

---

## 2. 使用软引用

硬引用：

```cpp
UPROPERTY(EditDefaultsOnly)
TObjectPtr<UTexture2D> ItemIcon;
```

软引用：

```cpp
UPROPERTY(EditDefaultsOnly)
TSoftObjectPtr<UTexture2D> ItemIcon;
```

Widget Class 也可以使用软引用：

```cpp
UPROPERTY(EditDefaultsOnly)
TSoftClassPtr<UUserWidget> ShopWidgetClass;
```

软引用允许先保存资源路径，在真正需要时再加载资源。

---

## 3. 异步加载 UI

```cpp
FStreamableManager& Streamable =
    UAssetManager::GetStreamableManager();

LoadHandle = Streamable.RequestAsyncLoad(
    ShopWidgetClass.ToSoftObjectPath(),

    FStreamableDelegate::CreateUObject(
        this,
        &UUIManager::OnShopClassLoaded
    )
);
```

加载完成：

```cpp
void UUIManager::OnShopClassLoaded()
{
    // 确认用户仍然希望打开商城
    if (!bWantsShopOpen)
    {
        return;
    }

    UClass* LoadedClass = ShopWidgetClass.Get();

    if (!LoadedClass)
    {
        return;
    }

    UUserWidget* ShopWidget =
        CreateWidget<UUserWidget>(
            GetWorld(),
            LoadedClass
        );

    if (ShopWidget)
    {
        ShopWidget->AddToViewport();
    }
}
```

需要注意：

**异步加载资源只能解决部分加载阻塞问题，CreateWidget、初始化业务数据、构建控件树仍然可能在游戏线程产生尖峰。**

复杂界面还需要结合：

- 列表虚拟化。
- 按需构建子页面。
- 分帧初始化。
- 提前预加载。
- 延迟加载非首屏图片。

---

## 4. 大型项目 UI 生命周期管理

| UI 类型 | 推荐管理方式 |
|---|---|
| 战斗 HUD | 战斗期间常驻 |
| 主角血条 | 常驻 |
| 技能栏 | 常驻 |
| 伤害飘字 | 对象池 |
| 怪物血条 | 对象池、按需分配 |
| 背包 | 高频使用时预加载或缓存 |
| 商城 | 异步加载、按需释放 |
| 活动界面 | 按活动周期加载 |
| 角色图鉴 | 分页加载、图片按需加载 |
| 剧情特殊 UI | 使用前加载，结束后释放 |

关闭页面后，还要检查以下引用是否继续持有资源：

- UIManager 的强引用。
- Widget 对象池。
- 异步加载 Handle。
- 委托或捕获对象的回调。
- 动态材质和 Brush。
- 仍然存在的子页面。

---

# 十五、商业项目案例：大量怪物血条如何优化？★★★★★

假设同屏存在 1000 个怪物。

每个怪物都有：

- 名称。
- 等级。
- 生命值。
- 韧性条。
- Buff。
- 弱点标记。
- 锁定标记。

为每一个怪物创建完整的 WidgetComponent，并持续刷新，就可能产生很大的性能压力。

## 1. World Space 和 Screen Space

| 对比 | World Space | Screen Space |
|---|---|---|
| 中文 | 世界空间 UI | 屏幕空间 UI |
| 展示形式 | 场景中的 UI 表面 | 屏幕上的 UI |
| 深度遮挡 | 可以自然参与场景遮挡 | 通常需要自行处理 |
| 透视缩放 | 可以自然产生 | 需要按需求计算 |
| Render Target | 通常需要 | 集中屏幕 HUD 可以避免每个目标独立 RT |
| 典型场景 | 交互屏幕、VR 面板 | 血条、目标标记、飘字 |

WidgetComponent 还提供了 `Manually Redraw`、`Redraw Time`、`Draw at Desired Size` 等设置，其中每帧根据期望尺寸调整渲染目标可能产生较高成本。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/widget-components-in-unreal-engine?utm_source=chatgpt.com)

---

## 2. 推荐集中管理血条

```mermaid
flowchart TD
    A["1000 个怪物"] --> B["血条管理器"]

    B --> C["距离筛选"]
    C --> D["视野与屏幕范围筛选"]
    D --> E["战斗状态筛选"]
    E --> F["优先级排序"]
    F --> G["保留需要显示的目标"]

    G --> H["血条对象池"]
    H --> I["统一投影屏幕坐标"]
    I --> J["屏幕空间 HUD"]
```

管理器可以集中处理：

- 血条创建和回收。
- 目标筛选。
- 距离判断。
- 遮挡检测。
- 世界坐标投影。
- 更新频率。
- 显示优先级。

---

## 3. 血条 LOD（细节层次）

下面是一组示例设计参数，并非引擎固定标准。

| 条件 | 显示内容 | 位置刷新策略 |
|---|---|---|
| Boss、锁定目标 | 完整血条、名称、韧性、Buff | 每帧 |
| 0～10 米 | 完整血条 | 每帧 |
| 10～30 米 | 简化血条 | 30 Hz |
| 30～50 米 | 简单血条或标记 | 10～20 Hz |
| 超过 50 米 | 根据玩法隐藏 | 停止常规刷新 |
| 屏幕外 | 隐藏或回收 | 低频重新评估 |
| 非战斗且满血 | 按需求隐藏 | 事件唤醒 |

位置降频后可以利用插值改善跳动。

对于高速移动的相机，建议区分目标世界位置采样和相机投影。即使目标没有移动，相机转动也需要及时更新其屏幕位置。

---

## 4. 距离筛选

```cpp
const float DistanceSq =
    FVector::DistSquared(
        PlayerLocation,
        EnemyLocation
    );

// UE 默认距离单位为厘米
constexpr float MaxDistance = 5000.f;

if (DistanceSq >
    FMath::Square(MaxDistance))
{
    // 超过 50 米
    HideHealthBar(Enemy);
    return;
}
```

使用距离平方可以避免不必要的平方根运算。

---

## 5. 世界坐标转换到 UI 坐标

```cpp
FVector WorldPosition =
    Enemy->GetActorLocation()
    + FVector(0.f, 0.f, 200.f);

FVector2D WidgetPosition;

bool bSuccess =
    UWidgetLayoutLibrary::
    ProjectWorldLocationToWidgetPosition(
        PlayerController,
        WorldPosition,
        WidgetPosition,
        true
    );

if (bSuccess)
{
    HealthWidget->SetRenderTranslation(
        WidgetPosition
    );
}
```

此处假设控件位于坐标原点和布局方式匹配的全屏父容器中，实际还需要处理锚点、父容器局部坐标、对齐方式以及屏幕边界。

---

## 6. 遮挡检测优化

不要对 1000 个怪物每帧执行一次 LineTrace。

在 60 FPS 下会达到：

\[
1000\times60=60000
\]

次射线检测每秒。

可以依次使用：

1. 距离过滤。
2. 摄像机朝向过滤。
3. 屏幕范围过滤。
4. 战斗优先级过滤。
5. 分帧遮挡检测。
6. 缓存短时间内的遮挡结果。

假设每帧限制 10 个普通目标进行遮挡检测，在 60 FPS 下就只有 600 次每秒。

Boss 和锁定目标可以单独分配更高的检测优先级。

---

# 十六、商业项目案例：大量伤害飘字如何优化？★★★★★

假设玩家释放一个大范围多段技能。

- 每段攻击命中 100 个怪物。
- 技能共有 10 段。
- 每次命中生成一个伤害数字。

一次技能可能产生 1000 个伤害飘字事件。

---

## 1. 基础优化

- 使用对象池。
- 限制同屏飘字数量。
- 屏幕外目标不生成飘字。
- 普通伤害和暴击使用不同优先级。
- 避免每个飘字独立执行复杂蓝图 Tick。
- 使用统一管理器更新位置和生命周期。
- 减少动态文本样式和字体组合。

---

## 2. 伤害数字合并

例如同一目标在很短时间内受到伤害：

| 时间 | 伤害 |
|---|---:|
| 0 ms | 120 |
| 20 ms | 180 |
| 50 ms | 200 |
| 80 ms | 300 |

可以根据表现需求，将其合并为：

\[
120+180+200+300=800
\]

显示一个 800 的伤害数字。

这里合并的是 UI 表现，底层实际伤害、命中次数以及 GAS 效果仍然正常执行。

暴击、特殊伤害、元素反应等可以保留独立表现。

---

## 3. 集中更新飘字

```cpp
struct FDamageNumber
{
    // 初始位置
    FVector2D StartPosition;

    // 移动速度
    FVector2D Velocity;

    // 已存在时间
    float Age = 0.f;

    // 总生命周期
    float Lifetime = 0.8f;

    // 显示伤害
    int32 Damage = 0;
};
```

```cpp
void UDamageManager::Update(float DeltaTime)
{
    for (int32 Index = Numbers.Num() - 1;
         Index >= 0;
         --Index)
    {
        FDamageNumber& Number = Numbers[Index];

        Number.Age += DeltaTime;

        if (Number.Age >= Number.Lifetime)
        {
            // 生命周期结束，移除数据
            Numbers.RemoveAtSwap(Index);
            continue;
        }

        // 计算当前位置
        FVector2D Position =
            Number.StartPosition
            + Number.Velocity * Number.Age;

        // 计算透明度
        float Alpha =
            1.f - Number.Age / Number.Lifetime;

        UpdateVisual(Index, Position, Alpha);
    }
}
```

集中更新可以减少大量独立 Widget 的 Tick 调度和蓝图调用，也更方便控制总体预算。

但如果仍然保留大量 Widget 并每帧更新它们，布局和绘制成本依然存在。

---

## 4. 进阶优化：自定义 Slate 批量绘制

如果性能分析确认大量 UMG 飘字依然是瓶颈，可以考虑：

使用一个自定义 Slate 控件，在 `OnPaint` 中集中绘制所有数字。

```mermaid
flowchart TD
    A["伤害事件"] --> B["伤害数字数据数组"]
    B --> C["统一动画计算"]
    C --> D["一个自定义 Slate 控件"]
    D --> E["OnPaint"]
    E --> F["批量生成数字绘制元素"]
    F --> G["Slate 合批"]
```

核心思路：

```cpp
// 简化伪代码
int32 SDamageLayer::OnPaint(...)
{
    for (const FDamageNumber& Number : Numbers)
    {
        FSlateDrawElement::MakeText(
            OutDrawElements,
            LayerId,
            Number.PaintGeometry,
            Number.CachedText,
            Number.Font,
            ESlateDrawEffect::None,
            Number.Color
        );
    }

    return LayerId;
}
```

这样可以减少：

- 大量 UUserWidget。
- 多层布局容器。
- 独立 Tick。
- 频繁的控件创建和回收。

进一步可以使用数字图集和自定义顶点绘制。

但最终 Draw Call 数量依然受字体图集、绘制层级、材质和裁剪状态影响。

---

# 十七、UI 性能分析工具 ★★★★★

性能优化需要通过数据确定瓶颈。

## 1. 常用控制台命令

| 命令 | 作用 |
|---|---|
| `stat fps` | 查看帧率 |
| `stat unit` | 查看主要线程及 GPU 帧时间 |
| `stat slate` | 查看 Slate 性能统计 |
| `stat slateverbose` | 更详细的 Slate 统计 |
| `stat gpu` | 查看 GPU 时间统计 |
| `stat rhi` | 查看 RHI 和绘制相关统计 |
| `stat memory` | 查看内存统计 |
| `WidgetReflector` | 打开控件反射器 |
| `ProfileGPU` | 在支持的版本和平台分析 GPU 帧 |

部分命令的可用性及显示内容取决于引擎版本、平台和构建配置。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/stat-commands-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 2. Widget Reflector（控件反射器）

打开方式：

```text
Tools → Debug → Widget Reflector
```

快捷键：

```text
Ctrl + Shift + W
```

它可以用于查看：

- Slate 控件树。
- 控件层级。
- 控件类型。
- 可见性。
- 命中检测。
- 控件几何信息。
- 裁剪情况。
- 缓存和调试信息。

特别适合排查：

- 为什么鼠标点击不到按钮？
- 为什么某个 UI 层级特别深？
- 为什么某张图片遮挡了输入？
- 哪个父控件影响了布局？ [Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-the-slate-widget-reflector-in-unreal-engine?utm_source=chatgpt.com)


---

## 3. Unreal Insights 和 Slate Insights

这是深入定位 UI CPU 性能瓶颈的重要工具。

启用 Slate Insights 插件后，可以使用启动参数：

```text
-trace=default,slate
```

然后使用 Unreal Insights 打开采集结果，查看 Slate Frame View。

重点关注两个区域：

### Invalidation（失效原因）

| 标记 | 含义 |
|---|---|
| L | Layout，布局失效 |
| P | Paint，绘制失效 |
| U | Volatile，易变性变化 |
| C | Child Order，子控件结构变化 |
| R | Render Transform，渲染变换变化 |
| V | Visibility，可见性变化 |

### Update（更新原因）

| 标记 | 含义 |
|---|---|
| U | Tick 更新 |
| T | Active Timer 更新 |
| P | 失效后重新绘制 |
| V | Volatile 持续重绘 |

这两个区域中相同字母可能代表不同含义，需要分别阅读。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/slate-insights-in-unreal-engine?utm_source=chatgpt.com)

---

## 4. 如何根据性能现象判断问题？

| 性能现象 | 优先排查 |
|---|---|
| UI 静止时 Game Thread 仍然很高 | Tick、传统绑定、计时器 |
| Slate Prepass 很高 | 布局失效、层级过深 |
| Slate Paint 很高 | 大量动态控件、缓存失效 |
| Render Thread 很高 | Draw Call、Layer、批次过多 |
| GPU 时间明显增加 | Overdraw、模糊、复杂材质 |
| 打开背包瞬间卡顿 | 同步加载、大量控件创建 |
| 滚动背包卡顿 | 非虚拟化列表、图片加载、文本更新 |
| 周期性卡顿 | GC、集中刷新、Retainer 重绘 |
| 关闭界面后内存不下降 | 强引用、对象池、加载 Handle |
| 怪物数量增加时 UI 耗时暴涨 | 血条、投影、射线检测、飘字 |

---

## 5. 实际项目性能分析流程

```mermaid
flowchart TD
    A["发现 UI 掉帧"] --> B["stat unit 确定主要瓶颈"]

    B --> C["Game Thread"]
    B --> D["Render Thread"]
    B --> E["GPU"]
    B --> F["内存与卡顿"]

    C --> G["Slate Insights"]
    G --> H["Tick / Layout / Paint"]

    D --> I["绘制批次分析"]
    I --> J["Layer / 材质 / 裁剪"]

    E --> K["GPU Profiler / 帧捕获"]
    K --> L["Overdraw / 模糊 / RT"]

    F --> M["Memory / Asset Loading Insights"]
    M --> N["资源加载 / 强引用 / GC"]
```

### 建议进行四组对照测试

| 测试组 | 测试内容 |
|---|---|
| A | 完全移除目标 UI |
| B | 显示 UI，冻结业务数据更新 |
| C | 显示 UI，关闭动画及复杂材质 |
| D | UI 完整运行 |

保持相机、场景、怪物数量和分辨率一致，比较各组线程耗时。

这样可以逐步区分逻辑更新、布局计算和 GPU 绘制成本。

最终应尽量在目标设备的独立运行或打包版本上验证，因为编辑器自身也大量使用 Slate。

---

# 十八、UE5 UI 底层源码重点

如果准备中高级客户端开发面试，建议重点了解以下源码。

| 类或函数 | 主要职责 |
|---|---|
| `UUserWidget` | 用户控件生命周期 |
| `UWidget` | UMG 控件基类 |
| `UWidgetTree` | UMG 控件树 |
| `UWidget::TakeWidget` | 获取或构建底层 Slate 控件 |
| `UWidget::RebuildWidget` | 构建 Slate 控件 |
| `SWidget` | Slate 控件基类 |
| `SWidget::SlatePrepass` | 布局预计算 |
| `SWidget::ComputeDesiredSize` | 计算期望尺寸 |
| `SWidget::ArrangeChildren` | 排列子控件 |
| `SWidget::Paint` | 绘制入口 |
| `SWidget::OnPaint` | 具体绘制逻辑 |
| `FSlateInvalidationRoot` | 失效缓存管理 |
| `FSlateDrawElement` | 绘制元素 |
| `FSlateElementBatcher` | 绘制元素批处理 |
| `FSlateRenderBatch` | 最终渲染批次 |
| `FSlateRHIRenderer` | Slate 渲染提交 |
| `FUserWidgetPool` | UI 控件对象池 |
| `SListView` | 虚拟列表实现 |
| `SRetainerWidget` | 离屏渲染缓存 |

主要源码目录：

```text
Engine/Source/Runtime/UMG/

Engine/Source/Runtime/Slate/

Engine/Source/Runtime/SlateCore/

Engine/Source/Runtime/SlateRHIRenderer/
```

建议优先阅读三条主线：

1. `UUserWidget → UWidget → SWidget`，理解 UMG 与 Slate 的关系。
2. `SlatePrepass → ArrangeChildren → OnPaint`，理解布局和绘制。
3. `FSlateDrawElement → FSlateElementBatcher → FSlateRenderBatch`，理解合批和渲染。

---

# 十九、UE UI 性能优化高频面试题及答案

## 面试题 1：你会从哪些方面进行 UI 性能优化？

**参考回答**

我会从 CPU、GPU、内存和资源加载四个方面进行优化。

CPU 方面主要减少 Widget Tick、传统属性绑定、布局失效和控件树重建，使用事件驱动、失效缓存、虚拟列表以及对象池。

GPU 方面主要减少 Overdraw、复杂 UI 材质、全屏模糊和不必要的 Draw Call，通过共享纹理资源、减少绘制层级和统一裁剪增加合批机会。

内存方面主要使用软引用、异步加载和合理的 UI 生命周期管理，避免大量不使用的界面和纹理资源常驻。

最后通过 Unreal Insights、Slate Insights 以及 GPU 性能分析工具验证优化结果。

---

## 面试题 2：UMG 和 Slate 有什么区别？

UMG 是建立在 Slate 之上的可视化 UI 系统，通过 UObject、反射和蓝图提供方便的 UI 开发接口。

Slate 是底层 C++ UI 框架，负责实际的控件布局、输入处理、绘制元素生成等工作。

例如 UButton 底层对应 SButton，UTextBlock 底层对应 STextBlock。

---

## 面试题 3：为什么传统属性绑定性能不好？

传统属性绑定可能每帧进行轮询求值，即使数据没有变化，也会产生函数调用、对象访问和数据转换成本。

对于血量、金币、背包数量等数据，可以通过 Delegate 或 MVVM FieldNotify 在数据变化时更新 UI，减少无效计算。

---

## 面试题 4：Invalidation Box 和 Retainer Box 有什么区别？

Invalidation Box 缓存控件布局、几何和绘制数据，主要减少 CPU 重复计算。

Retainer Box 将子控件渲染到纹理中，可以降低最终绘制批次以及控制离屏刷新频率，但需要额外显存，并且重绘时存在额外成本。

静态 UI 优先考虑失效缓存，复杂且可以接受降频的 UI 可以考虑 Retainer Box。

---

## 面试题 5：一个 UI 的文字变化，会导致整个 UI 重建吗？

不一定。

文字变化可能导致文本尺寸改变，进而触发布局失效。影响范围取决于父控件是否依赖该文本的期望尺寸，以及当前失效缓存结构。

如果只是修改颜色，通常只需要更新绘制数据。

如果反复添加、删除控件，则可能产生更大范围的层级、布局和绘制更新。

---

## 面试题 6：如何减少 UI 的 Draw Call？

主要通过以下方式：

- 使用共享纹理资源和图集。
- 减少不必要的 Layer ID。
- 减少 Canvas Panel 嵌套。
- 减少不同的 UI 材质和动态材质实例。
- 减少不同裁剪区域。
- 对合适的复杂 UI 使用 Retainer Box。
- 大量同类元素采用集中绘制方案。

---

## 面试题 7：为什么使用同一张图集仍然无法合批？

因为纹理资源只是合批条件之一。

如果不同控件使用了不同的 Layer ID、材质、着色器、裁剪区域或绘制状态，仍然可能产生独立的渲染批次。

---

## 面试题 8：如何优化一万个道具的背包？

使用 TileView 或 ListView 实现列表虚拟化。

只创建当前可视区域附近需要的控件，滚动时复用离开可视范围的控件。

道具图标通过软引用异步加载，并利用请求版本号解决控件复用时的图片错乱问题。数据更新采用增量刷新，避免重建整个列表。

---

## 面试题 9：Hidden 和 Collapsed 有什么区别？

Hidden 不显示控件，但保留布局空间。

Collapsed 不显示控件，同时不占据布局空间。

长期不需要显示且无需保留空间的 UI 通常可以使用 Collapsed。频繁切换时需要注意布局失效成本。

---

## 面试题 10：如何优化大量伤害飘字？

可以使用对象池、统一更新管理器、飘字数量限制、可视范围裁剪以及短时间伤害合并。

如果大量 UMG 控件仍然成为性能瓶颈，可以使用自定义 Slate 控件配合数字图集进行集中绘制，减少控件数量和独立更新成本。

---

## 面试题 11：使用 Invalidation Box 后，为什么 GPU 时间没有明显降低？

因为 Invalidation Box 主要复用 CPU 侧的布局和绘制数据。

如果最终绘制的元素、覆盖面积、Draw Call 和材质复杂度仍然相同，GPU 依然需要完成类似的渲染工作。

此时应该继续分析 Overdraw、绘制批次、纹理采样和 UI 材质。

---

## 面试题 12：为什么使用 Retainer Box 后反而更慢？

可能存在以下原因：

- Retainer Box 每帧都需要重绘。
- 离屏纹理分辨率过高。
- 子控件持续产生失效。
- 多个 Retainer Box 同一帧刷新。
- 额外的离屏绘制和最终合成成本超过了缓存收益。

需要结合实际刷新频率和 GPU 采集结果进行判断。

---

## 面试题 13：UI 设置为 Collapsed 后，为什么仍然消耗内存？

Collapsed 只改变控件的可见性和布局参与状态。

控件对象、内部成员、资源引用、对象池引用等仍然可能存在。

如果需要释放内存，还要移除不必要的强引用、清理加载句柄、释放缓存，等待对象满足 GC 回收条件。

---

## 面试题 14：UMG 改成纯 Slate 一定能够提高性能吗？

不一定。

直接编写 Slate 可以减少一部分 UObject 包装、蓝图调用和不必要的控件层级，也更方便实现自定义批量绘制。

但如果性能瓶颈来自 GPU Overdraw、大量纹理采样、复杂材质或频繁布局失效，仅仅将 UMG 改写为 Slate，收益可能有限。

---

## 面试题 15：UI 是否应该完全禁止 Tick？

不应该。

对于需要连续变化的表现，例如准星跟随、伤害飘字、平滑血条、实时目标追踪，每帧更新可能是合理的。

关键是控制更新范围和频率。

例如生命值发生变化时启动血条插值动画，插值结束后停止更新。这样既能保持流畅表现，又能减少空闲状态的 CPU 消耗。

---

# 二十、最终总结

对于 UE5 大型动作游戏客户端开发，UI 性能优化最值得掌握的内容可以归纳为以下八点。

| 核心原则 | 技术方案 |
|---|---|
| 数据不变时减少更新 | Delegate、MVVM |
| 布局不变时复用计算结果 | Invalidation |
| 低频内容减少绘制次数 | Retainer Box |
| 屏幕外数据减少控件创建 | ListView、TileView |
| 高频临时控件反复复用 | Widget Pool |
| 同类绘制尽量合并 | Atlas、Layer、Batch |
| 减少无效像素计算 | Overdraw 优化 |
| 不需要的资源按需加载和释放 | AssetManager、软引用 |

**面试时尤其要能够区分以下四种优化的本质。**

- **Invalidation Box** 解决重复布局和绘制数据计算问题。
- **Retainer Box** 解决部分重复渲染和刷新频率问题。
- **ListView** 解决大量数据对应过多显示控件的问题。
- **Object Pool** 解决频繁创建和销毁控件的问题。

最后，UI 性能优化的目标是让每一帧只执行当前画面真正需要的工作，同时保证战斗反馈、操作响应和视觉表现。
