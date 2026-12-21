# 一、什么是 Early-Z 和 Normal Z？

Early-Z（提前深度测试）和 Normal Z（常规深度测试，也称 Late-Z，延迟深度测试）是 GPU 在渲染过程中进行深度测试的两种执行方式。

它们的核心区别在于**深度测试发生在片元着色器执行之前，还是执行之后**。

- **Normal Z**：先执行片元着色器，再进行深度测试，如果测试失败，之前计算的颜色结果就浪费了。
- **Early-Z**：先进行深度测试，如果测试失败，就可以直接跳过对应的片元着色计算。

Early-Z 的主要目的就是减少 **Overdraw（过度绘制）** 带来的性能消耗。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/sm5-attributes-earlydepthstencil?utm_source=chatgpt.com)

> 注意，在讨论深度值的映射方式时，Normal Z 也可能指与 Reversed-Z（反向深度）相对应的传统深度。本篇按照渲染管线执行顺序来讲解，Normal Z 指 Late-Z。

---

# 二、理解深度测试之前的基础知识

## 2.1 什么是深度缓冲区（Depth Buffer）

深度缓冲区又称 Z-Buffer，用于记录屏幕各个采样位置当前通过深度测试并写入的深度值。

假设游戏场景中有以下三个物体。

| 物体 | 距离摄像机 | 假设深度值 |
|---|---:|---:|
| 墙壁 | 2 米 | 0.2 |
| 角色 | 5 米 | 0.5 |
| 地形 | 8 米 | 0.8 |

为了方便理解，暂时采用传统深度映射。

- 深度值越小，距离摄像机越近。
- 深度值越大，距离摄像机越远。
- 深度缓冲区初始值为 1.0。
- 深度比较方式为 Less（小于）。

实际透视投影产生的深度值通常是非线性的，这里的数值仅用于演示。

当墙壁、角色、地形同时覆盖屏幕上的同一个像素位置时，最终应该显示墙壁。

GPU 就是通过深度测试来解决这种遮挡关系。

## 2.2 深度测试的基本原理

假设当前深度缓冲区中已经保存了墙壁的深度值 0.2。

现在准备渲染角色，其深度值为 0.5。

```cpp
// 当前准备绘制的角色片元深度
float CurrentDepth = 0.5f;

// 深度缓冲区中已经保存的墙壁深度
float BufferDepth = 0.2f;

// 执行深度测试
if (CurrentDepth < BufferDepth)
{
    // 当前片元更加靠近摄像机
    // 深度测试通过，允许写入颜色

    ColorBuffer[x][y] = CurrentColor;

    // 开启深度写入时，更新深度缓冲区
    DepthBuffer[x][y] = CurrentDepth;
}
else
{
    // 当前片元被遮挡
    // 深度测试失败，放弃颜色输出
}
```

由于：

\[
0.5 > 0.2
\]

所以角色片元被墙壁遮挡，深度测试失败。

这里就产生了一个值得思考的问题。

**既然角色已经被墙壁挡住了，还有必要计算角色的纹理、法线、光照、阴影等信息吗？**

这就是 Early-Z 要解决的问题。

---

## 2.3 深度测试和深度写入的区别

这是理解 Early-Z 非常重要的一个知识点。

| 功能 | 英文 | 作用 |
|---|---|---|
| 深度测试 | Depth Test / ZTest | 判断当前片元能否通过深度比较 |
| 深度写入 | Depth Write / ZWrite | 将通过测试的深度值写入深度缓冲区 |

这两个操作可以独立控制。

例如：

| 材质类型 | 深度测试 | 深度写入 |
|---|---|---|
| 不透明物体 Opaque | 开启 | 开启 |
| 遮罩材质 Masked | 开启 | 通常开启 |
| 普通半透明材质 Translucent | 通常开启 | 通常关闭 |
| 部分特殊 UI | 关闭 | 关闭 |
| 深度预处理 Depth Prepass | 开启 | 开启 |

**开启深度测试，不代表一定开启深度写入。**

同样，提前执行深度测试，也不代表一定提前执行深度写入。

后面讲解 Early-Z 失效条件时，这一点非常重要。

---

# 三、Normal Z（常规深度测试）

也称为 Late-Z（延迟深度测试）。

## 3.1 执行流程

```mermaid
flowchart TD
    A["顶点数据 Vertex Data"] --> B["顶点着色器 Vertex Shader"]
    B --> C["图元装配、裁剪"]
    C --> D["光栅化 Rasterization"]
    D --> E["生成片元 Fragment"]
    E --> F["片元着色器 Pixel Shader"]
    F --> G["纹理采样、法线、材质、光照计算"]
    G --> H{"深度测试 ZTest"}
    H -->|失败| I["丢弃当前输出<br/>着色计算已经发生"]
    H -->|通过| J["颜色混合与写入"]
    H -->|通过且允许写入| K["更新深度缓冲区"]

    style F fill:#d97706,color:#fff
    style G fill:#d97706,color:#fff
    style H fill:#2563eb,color:#fff
    style I fill:#dc2626,color:#fff
    style J fill:#16803c,color:#fff
```

Normal Z 的特点是，片元已经执行了着色器计算，之后才判断是否被遮挡。

## 3.2 Normal Z 的模拟代码

以下代码用于模拟 GPU 的逻辑执行顺序。

```cpp
void RenderFragment(Fragment Frag)
{
    // =====================================
    // 第一步：执行片元着色器
    // =====================================

    // 采样基础颜色纹理
    float3 BaseColor = SampleBaseColor(Frag.UV);

    // 采样法线贴图
    float3 Normal = SampleNormalMap(Frag.UV);

    // 采样粗糙度
    float Roughness = SampleRoughness(Frag.UV);

    // 计算漫反射光照
    float3 Diffuse = CalculateDiffuse(Normal);

    // 计算镜面反射
    float3 Specular = CalculateSpecular(Normal, Roughness);

    // 计算阴影
    float Shadow = CalculateShadow(Frag.WorldPosition);

    // 计算最终颜色
    float3 FinalColor =
        (BaseColor * Diffuse + Specular) * Shadow;

    // =====================================
    // 第二步：执行深度测试
    // =====================================

    if (Frag.Depth >= DepthBuffer[Frag.X][Frag.Y])
    {
        // 深度测试失败
        // 前面的计算全部浪费了
        return;
    }

    // =====================================
    // 第三步：写入颜色和深度
    // =====================================

    ColorBuffer[Frag.X][Frag.Y] = FinalColor;

    DepthBuffer[Frag.X][Frag.Y] = Frag.Depth;
}
```

这里使用前向渲染的不透明材质举例。在延迟渲染中，Base Pass 主要计算材质属性并写入 GBuffer，完整光照通常在后续阶段执行。

## 3.3 Normal Z 的性能问题

假设屏幕同一个位置存在三个重叠物体，按照从近到远的顺序绘制。

| 绘制顺序 | 物体 | 当前深度 | 缓冲区深度 | 执行片元着色器 | 深度测试 |
|---|---|---:|---:|---|---|
| 1 | 墙壁 | 0.2 | 1.0 | 是 | 通过 |
| 2 | 角色 | 0.5 | 0.2 | 是 | 失败 |
| 3 | 地形 | 0.8 | 0.2 | 是 | 失败 |

最终结果：

- 片元着色器执行 3 次。
- 深度测试执行 3 次。
- 只有墙壁的颜色被保留。
- 角色和地形的着色计算被浪费。

如果角色使用了非常复杂的材质，就可能浪费大量 GPU 计算资源。

## 3.4 Normal Z 的优缺点

### 优点

- 可以使用片元着色器计算出的最终深度。
- 可以正确处理片元丢弃操作。
- 可以处理复杂的覆盖率变化。
- 适用于需要保留着色器副作用的情况。

### 缺点

- 被遮挡的片元仍然可能执行完整的着色计算。
- 增加纹理采样开销。
- 增加 GPU 算术运算开销。
- 场景重叠严重时容易产生大量无效计算。

---

# 四、Early-Z（提前深度测试）

## 4.1 执行流程

Early-Z 将能够安全提前执行的深度测试放在片元着色器之前。

```mermaid
flowchart TD
    A["顶点数据 Vertex Data"] --> B["顶点着色器 Vertex Shader"]
    B --> C["图元装配、裁剪"]
    C --> D["光栅化 Rasterization"]
    D --> E["生成片元 Fragment"]
    E --> F{"提前深度测试 Early-Z"}
    F -->|失败| G["提前剔除<br/>跳过片元着色计算"]
    F -->|通过| H["片元着色器 Pixel Shader"]
    H --> I["纹理采样、法线、材质、光照计算"]
    I --> J["颜色混合与写入"]
    I --> K["根据状态更新深度"]

    style F fill:#2563eb,color:#fff
    style G fill:#16803c,color:#fff
    style H fill:#d97706,color:#fff
    style I fill:#d97706,color:#fff
```

这是简化后的逻辑流程。实际 GPU 可以将深度测试、深度写入以及最终确认拆分到不同阶段执行。

## 4.2 Early-Z 的模拟代码

```cpp
void RenderFragment(Fragment Frag)
{
    // =====================================
    // 第一步：提前执行深度测试
    // =====================================

    if (Frag.Depth >= DepthBuffer[Frag.X][Frag.Y])
    {
        // 当前片元已经被遮挡

        // 直接跳过后面的所有着色计算
        return;
    }

    // =====================================
    // 第二步：执行片元着色器
    // =====================================

    // 采样基础颜色
    float3 BaseColor = SampleBaseColor(Frag.UV);

    // 采样法线
    float3 Normal = SampleNormalMap(Frag.UV);

    // 采样粗糙度
    float Roughness = SampleRoughness(Frag.UV);

    // 计算漫反射
    float3 Diffuse = CalculateDiffuse(Normal);

    // 计算镜面反射
    float3 Specular = CalculateSpecular(Normal, Roughness);

    // 计算阴影
    float Shadow = CalculateShadow(Frag.WorldPosition);

    // 最终颜色
    float3 FinalColor =
        (BaseColor * Diffuse + Specular) * Shadow;

    // =====================================
    // 第三步：写入颜色和深度
    // =====================================

    ColorBuffer[Frag.X][Frag.Y] = FinalColor;

    DepthBuffer[Frag.X][Frag.Y] = Frag.Depth;
}
```

可以发现，最大的变化就是深度测试的位置提前了。

当深度测试失败时，可以节省以下计算。

| 计算内容 | Early-Z 剔除后能否节省 |
|---|---|
| 顶点着色器计算 | 不能直接节省 |
| 顶点坐标变换 | 不能直接节省 |
| 顶点阶段骨骼蒙皮 | 不能直接节省 |
| 图元装配 | 不能直接节省 |
| 逐片元纹理采样 | 可以 |
| 逐片元法线计算 | 可以 |
| 逐片元 PBR 材质计算 | 可以 |
| 前向渲染逐片元光照 | 可以 |
| 逐片元阴影采样 | 可以 |
| 被拒绝片元的颜色写入 | 可以避免 |

**Early-Z 主要优化 GPU 的片元处理阶段。**

---

## 4.3 Early-Z 的实际效果演示

假设角色在屏幕上占据 100 个片元，其中一部分被前面的墙壁遮挡。

可以调整墙壁的遮挡比例，并切换墙壁和角色的绘制顺序，观察两种深度测试的区别。



这里采用理想化的单采样模型，忽略 GPU 并行执行粒度、辅助线程等因素。可以看到，Early-Z 的优化效果与绘制顺序密切相关。

---

# 五、Early-Z 和 Normal Z 是剔除片元还是像素？

**这是非常容易被面试官追问的问题。**

首先需要区分三个概念。

| 名称 | 英文 | 含义 |
|---|---|---|
| 像素 | Pixel | 屏幕或渲染目标上的一个位置 |
| 片元 | Fragment | 光栅化产生的候选渲染数据 |
| 采样点 | Sample | 像素内部进行覆盖和深度判断的位置 |

## 5.1 一个像素可以对应多个片元

例如屏幕上的像素位置 `(100, 100)`，同时被墙壁、角色、地形覆盖。

```mermaid
flowchart TD
    A["墙壁三角形"] --> D["墙壁片元 Z = 0.2"]
    B["角色三角形"] --> E["角色片元 Z = 0.5"]
    C["地形三角形"] --> F["地形片元 Z = 0.8"]
    D --> G{"深度测试"}
    E --> G
    F --> G
    G -->|可见| H["屏幕像素 100,100<br/>显示墙壁颜色"]
    G -->|被遮挡| I["拒绝角色和地形的输出"]

    style H fill:#16803c,color:#fff
    style I fill:#dc2626,color:#fff
```

三个片元竞争同一个屏幕位置。

最终这个位置只显示墙壁颜色。

## 5.2 Early-Z 剔除的是什么？

在普通单采样渲染中，可以理解为：

**Early-Z 在片元着色之前，剔除被遮挡的片元。**

此时片元的最终颜色还没有计算。

## 5.3 Normal Z 剔除的是什么？

在普通单采样渲染中，可以理解为：

**Normal Z 在片元着色之后，拒绝深度测试失败的片元输出。**

此时颜色已经计算完成，但不会写入对应的颜色缓冲区。

屏幕中原本已经存在的像素颜色仍然保留。

## 5.4 开启 MSAA 后的情况

假设开启 4x MSAA（四倍多重采样抗锯齿），一个像素内部存在四个采样点。

| 采样点 | 已有深度 | 当前片元深度 | 测试结果 |
|---|---:|---:|---|
| Sample 0 | 0.2 | 0.5 | 失败 |
| Sample 1 | 0.2 | 0.5 | 失败 |
| Sample 2 | 0.8 | 0.5 | 通过 |
| Sample 3 | 0.9 | 0.5 | 通过 |

虽然前两个采样点被遮挡，但后两个仍然可见，因此当前片元通常仍需要执行着色计算。

只有所有相关采样点都被拒绝时，才有机会完全跳过该片元的着色。

在 MSAA 下，深度测试通常以采样点为单位，而片元着色器可以按像素频率执行，也可以按采样点频率执行。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3d11/d3d10-graphics-programming-guide-rasterizer-stage-rules?utm_source=chatgpt.com)

### 面试标准回答

> Early-Z 和 Late-Z 在概念上都是对光栅化产生的片元进行可见性判断。
>
> Early-Z 在片元着色前拒绝不可见片元，Late-Z 在片元着色后拒绝其输出。
>
> 更严格地说，深度测试作用于被覆盖的采样点，尤其是在 MSAA 开启的情况下。

---

# 六、为什么 Early-Z 要尽量从前往后绘制？

这是 Early-Z 最重要的优化原则之一。

## 6.1 从前往后绘制（Front-to-Back）

假设绘制顺序为墙壁、角色、地形。

| 绘制物体 | 当前深度 | 原深度 | 深度测试 | 执行着色器 | 更新后深度 |
|---|---:|---:|---|---|---:|
| 墙壁 | 0.2 | 1.0 | 通过 | 是 | 0.2 |
| 角色 | 0.5 | 0.2 | 失败 | 否 | 0.2 |
| 地形 | 0.8 | 0.2 | 失败 | 否 | 0.2 |

最终只需要执行一次有效的片元着色。

因为最近的物体已经提前写入深度，后面的物体可以直接被剔除。

## 6.2 从后往前绘制（Back-to-Front）

假设绘制顺序为地形、角色、墙壁。

| 绘制物体 | 当前深度 | 原深度 | 深度测试 | 执行着色器 | 更新后深度 |
|---|---:|---:|---|---|---:|
| 地形 | 0.8 | 1.0 | 通过 | 是 | 0.8 |
| 角色 | 0.5 | 0.8 | 通过 | 是 | 0.5 |
| 墙壁 | 0.2 | 0.5 | 通过 | 是 | 0.2 |

所有片元都通过了当时的深度测试。

即使 GPU 支持 Early-Z，也无法通过已有深度提前判断后面会出现一个更近的物体。

最终执行了三次片元着色。

### 结论

- 不透明物体尽量从前往后绘制。
- 普通半透明物体通常需要从后往前绘制，以保证颜色混合正确。
- 实际引擎还需要平衡材质排序、PSO 切换、批次合并等开销。

**Early-Z 能利用已经存在的深度信息，无法凭空预测未来将要绘制的物体。**

---

# 七、Early-Z 在什么情况下会失效？

这是图形学面试中的核心问题。

准确地说，某些操作会限制 Early-Z 的提前剔除能力，或者导致深度写入必须延迟执行。具体行为还与 GPU 架构、驱动和图形 API 有关。

## 7.1 使用 Discard / Clip（片元丢弃）

★★★★★

例如游戏中常见的：

- 草地
- 树叶
- 铁丝网
- 角色睫毛
- 镂空服装
- 溶解特效

这些材质经常使用 Alpha Test（透明度测试）。

### HLSL 示例

```hlsl
float4 MainPS(float2 UV : TEXCOORD0) : SV_Target
{
    // 采样纹理
    float4 Color = BaseTexture.Sample(BaseSampler, UV);

    // 如果透明度低于 0.5
    // 丢弃当前片元
    clip(Color.a - 0.5);

    return Color;
}
```

### 为什么影响 Early-Z？

假设树叶使用一张矩形面片，纹理中的部分区域完全透明。

- 树叶面片深度为 0.2。
- 后面的角色深度为 0.5。

如果 GPU 在执行片元着色器之前，就直接将整个矩形面片的深度 0.2 写入深度缓冲区，后面的角色就会被整个矩形遮挡。

实际上，树叶的透明区域应该能够看到角色。

GPU 必须等到纹理采样和 `clip()` 执行后，才能确定哪些位置真正需要写入深度。

### 现代 GPU 的处理方式

很多 GPU 可以将操作拆开。

```mermaid
flowchart TD
    A["光栅化生成片元"] --> B{"提前深度测试"}
    B -->|失败| C["直接剔除"]
    B -->|通过| D["执行片元着色器"]
    D --> E["采样 Alpha"]
    E --> F{"Alpha 是否达标"}
    F -->|否| G["Discard 丢弃<br/>不写入深度"]
    F -->|是| H["写入颜色和深度"]

    style B fill:#2563eb,color:#fff
    style C fill:#16803c,color:#fff
    style G fill:#dc2626,color:#fff
```

这种方式通常称为：

- Early Depth Test（提前深度测试）
- Late Depth Write（延迟深度写入）

因此，**使用 Discard 不一定会完全关闭 Early-Z，但通常会限制提前深度写入，并可能降低提前剔除效率。** [therealmjp.github.io](https://therealmjp.github.io/posts/to-earlyz-or-not-to-earlyz/?utm_source=chatgpt.com)

---

## 7.2 在片元着色器中修改深度

★★★★★

例如 HLSL 中的 `SV_Depth`。

```hlsl
struct PSOutput
{
    // 输出颜色
    float4 Color : SV_Target;

    // 自定义输出深度
    float Depth : SV_Depth;
};

PSOutput MainPS(float4 Position : SV_Position)
{
    PSOutput Output;

    Output.Color = float4(1, 0, 0, 1);

    // 手动修改最终深度
    Output.Depth = Position.z - 0.3;

    return Output;
}
```

假设当前数据如下。

| 数据 | 深度值 |
|---|---:|
| 深度缓冲区 | 0.4 |
| 光栅化产生的深度 | 0.6 |
| 着色器修改后的深度 | 0.3 |

如果提前进行深度测试：

\[
0.6 > 0.4
\]

当前片元会被剔除。

但是执行着色器之后：

\[
0.3 < 0.4
\]

当前片元实际上应该通过深度测试。

这就产生了错误的渲染结果。

所以当片元着色器可以任意修改深度时，GPU 通常需要在执行着色器之后才能完成正确的深度判断。

### 进阶知识：Conservative Depth（保守深度）

如果程序能够保证深度只向特定方向修改，GPU 就可能继续进行部分提前剔除。

HLSL 提供了以下语义。

| 语义 | 作用 |
|---|---|
| SV_Depth | 可以自定义最终深度 |
| SV_DepthGreaterEqual | 输出深度保证大于等于原深度 |
| SV_DepthLessEqual | 输出深度保证小于等于原深度 |

例如传统 Less 深度测试中，如果能够保证深度只会变大，那么原本已经被遮挡的片元，修改后依旧会被遮挡。

因此 GPU 可以安全地提前剔除这些片元。[Microsoft Learn](https://learn.microsoft.com/ja-jp/windows/win32/direct3dhlsl/dx-graphics-hlsl-semantics?utm_source=chatgpt.com)

---

## 7.3 UAV 写入与原子操作

★★★★☆

UAV（Unordered Access View，无序访问视图）允许着色器对部分 GPU 资源进行读写。

例如：

```hlsl
// GPU 上的可读写缓冲区
RWStructuredBuffer<uint> Counter : register(u0);

float4 MainPS() : SV_Target
{
    // 原子操作
    // 每执行一次片元着色器，计数器加一
    InterlockedAdd(Counter[0], 1);

    return float4(1, 0, 0, 1);
}
```

假设有 100 个片元，其中 80 个被遮挡。

如果执行全部着色器：

```cpp
Counter = 100;
```

如果 Early-Z 提前剔除 80 个片元：

```cpp
Counter = 20;
```

两种执行方式会产生不同的程序结果。

这种对颜色输出以外资源产生的影响，称为 **Side Effect（副作用）**。

当 API 要求保留这些副作用时，GPU 就不能随意跳过被遮挡片元的着色器执行。[docs.vulkan.org](https://docs.vulkan.org/features/latest/features/proposals/VK_EXT_shader_early_and_late_fragment_tests.html?utm_source=chatgpt.com)

### 强制提前深度测试

HLSL 可以使用以下属性。

```hlsl
[earlydepthstencil]
float4 MainPS() : SV_Target
{
    // 强制在执行着色器之前
    // 进行深度和模板测试

    InterlockedAdd(Counter[0], 1);

    return float4(1, 0, 0, 1);
}
```

`[earlydepthstencil]` 可以要求 GPU 提前进行深度和模板测试。使用时需要确保这种执行顺序符合程序预期，尤其需要注意深度写入、Discard 和着色器副作用之间的关系。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/sm5-attributes-earlydepthstencil?utm_source=chatgpt.com)

---

## 7.4 Alpha To Coverage（透明度转覆盖率）

★★★☆☆

通常配合 MSAA 使用。

例如 4x MSAA 中，透明度可以影响最终参与写入的采样点数量。

| Alpha | 示例覆盖采样点数量 |
|---|---:|
| 1.0 | 4 |
| 0.75 | 3 |
| 0.5 | 2 |
| 0.25 | 1 |
| 0.0 | 0 |

由于最终覆盖哪些采样点需要依赖片元着色器输出的 Alpha 值，因此可能限制提前深度写入。

实际覆盖模式由硬件和实现决定。

---

## 7.5 半透明物体一定无法使用 Early-Z 吗？

**不一定。**

这是一个非常常见的误区。

普通半透明物体通常采用：

```cpp
ZTest  = LessEqual;  // 开启深度测试
ZWrite = Off;        // 关闭深度写入
Blend  = On;         // 开启颜色混合
```

假设场景中：

- 不透明墙壁深度为 0.2。
- 半透明技能特效深度为 0.6。

由于墙壁已经写入深度，技能特效可以通过 Early-Z 被提前剔除。

但是多个半透明特效之间，因为通常不写入深度，无法通过彼此的深度信息有效剔除。

这也是动作游戏中大量粒子、烟雾、火焰、技能特效容易造成严重 Overdraw 的原因。

---

## 7.6 Early-Z 影响因素总结

| 操作 | 对 Early-Z 的影响 | 原因 |
|---|---|---|
| 普通不透明材质 | 通常效果很好 | 深度和覆盖率可以提前确定 |
| Discard / Clip | 可能降低效率 | 最终是否写入深度尚未确定 |
| 任意修改 SV_Depth | 通常严重限制 | 最终深度未知 |
| Conservative Depth | 可保留部分优化 | 深度变化方向已知 |
| UAV 写入 | 可能限制 | 着色器存在副作用 |
| 原子操作 | 可能限制 | 跳过执行可能改变结果 |
| Alpha To Coverage | 可能限制 | 最终覆盖率未知 |
| 关闭深度写入 | 仍可进行提前测试 | 仍能利用已有深度 |
| 开启颜色混合 | 不一定影响 | 混合本身不要求关闭深度测试 |
| 关闭深度测试 | 无法进行深度剔除 | 没有执行深度比较 |
| 从远往近绘制 | 优化效果较差 | 缺少前方遮挡物的深度信息 |

---

# 八、Early-Z 和 Z-Prepass 的区别

★★★★★ UE5 面试重点

很多人会把 Early-Z 和 Z-Prepass 混为一谈。

实际上，它们属于不同层面的技术。

## 8.1 Early-Z

Early-Z 是 GPU 提前执行深度测试的机制。

只要已经存在有效的深度信息，并且着色器及渲染状态允许，GPU 就有机会执行提前剔除。

它不要求引擎一定额外绘制一次场景。

## 8.2 Z-Prepass（深度预处理）

Z-Prepass 又称：

- Depth Prepass（深度预处理）
- Depth Only Pass（仅深度渲染阶段）
- Z Pre-Pass（深度预通道）

它是一种渲染策略。

在正式绘制复杂材质之前，先使用尽可能简单的着色器绘制场景，提前建立深度缓冲区。

然后正式渲染时，利用这个深度缓冲区进行 Early-Z 剔除。

### 执行流程

```mermaid
flowchart TD
    A["场景中的不透明物体"] --> B

    subgraph P1["第一阶段：Depth Prepass"]
        B["顶点变换"] --> C["光栅化"]
        C --> D["深度测试"]
        D --> E["写入深度缓冲区"]
    end

    E --> F

    subgraph P2["第二阶段：Base Pass"]
        F["再次提交几何体"] --> G["光栅化"]
        G --> H{"Early-Z 深度测试"}
        H -->|被遮挡| I["跳过复杂材质计算"]
        H -->|可见| J["执行复杂材质计算"]
        J --> K["写入 GBuffer 或颜色"]
    end

    style E fill:#2563eb,color:#fff
    style H fill:#2563eb,color:#fff
    style I fill:#16803c,color:#fff
    style J fill:#d97706,color:#fff
```

## 8.3 第一阶段：Depth Prepass

```cpp
// 伪代码：深度预处理阶段

SetColorWrite(false); // 关闭颜色写入

SetDepthTest(true);   // 开启深度测试

SetDepthWrite(true);  // 开启深度写入

SetDepthFunc(Less);   // 传统深度比较

for (Mesh& MeshData : OpaqueMeshes)
{
    // 使用简单的深度着色器
    BindDepthOnlyShader();

    // 绘制几何体，建立深度缓冲区
    DrawMesh(MeshData);
}
```

这一阶段通常不需要计算：

- 完整的 PBR 材质。
- 漫反射光照。
- 镜面反射。
- 环境光照。
- 完整的颜色输出。

但仍然可能需要计算：

- 顶点位置变换。
- 骨骼蒙皮。
- World Position Offset（世界位置偏移）。
- Masked 材质的透明度裁剪。

## 8.4 第二阶段：正式渲染

```cpp
// 伪代码：正式渲染阶段

SetColorWrite(true);  // 开启颜色写入

SetDepthTest(true);   // 开启深度测试

SetDepthWrite(false); // 已经建立完整深度时可关闭

SetDepthFunc(Equal);  // 只绘制与预处理深度一致的位置

for (Mesh& MeshData : OpaqueMeshes)
{
    // 使用完整的复杂材质
    BindFullMaterialShader();

    DrawMesh(MeshData);
}
```

假设预处理阶段已经计算出以下深度。

| 物体 | 物体深度 | 预处理深度 | Equal 测试 | 执行复杂材质 |
|---|---:|---:|---|---|
| 墙壁 | 0.2 | 0.2 | 通过 | 是 |
| 角色 | 0.5 | 0.2 | 失败 | 否 |
| 地形 | 0.8 | 0.2 | 失败 | 否 |

即使正式渲染阶段先绘制地形，也能利用预处理阶段的深度提前剔除。

这里使用 Equal 举例，实际引擎可能根据预处理覆盖范围、深度精度、材质类型以及渲染路径选择其他比较方式。

---

## 8.5 为什么多绘制一次反而可能更快？

假设一个场景存在 1000 万个候选片元，最终只有 200 万个可见片元。

为了方便计算，假设：

- 简单深度处理成本为 1 个单位。
- 复杂材质计算成本为 100 个单位。
- 暂时忽略额外几何处理与带宽成本。

### 未进行有效提前剔除

\[
1000万 \times 100 = 10亿
\]

### 使用 Depth Prepass

第一阶段深度处理：

\[
1000万 \times 1 = 1000万
\]

第二阶段复杂材质计算：

\[
200万 \times 100 = 2亿
\]

合计：

\[
1000万 + 2亿 = 2.1亿
\]

在这个理想模型中，计算成本减少了约 79%。

不过这只是用于说明原理的估算，实际项目本身可能已经通过普通 Early-Z 节省了大量工作，额外增加 Prepass 的收益需要单独测量。

## 8.6 Z-Prepass 的缺点

- 增加额外的绘制调用。
- 增加顶点处理开销。
- 增加光栅化开销。
- 增加深度缓冲区读写开销。
- 骨骼模型和顶点动画可能需要重复计算。
- Masked 材质可能需要额外的纹理采样。

因此 Z-Prepass 并非所有场景都适合。

| 场景 | 开启 Z-Prepass 的潜在收益 |
|---|---|
| 大量建筑互相遮挡 | 高 |
| 复杂角色材质 | 较高 |
| 大量复杂不透明材质 | 高 |
| 场景遮挡严重 | 高 |
| 材质非常简单 | 较低 |
| 几何体数量巨大且顶点处理昂贵 | 需要谨慎 |
| 大量半透明粒子 | 对粒子之间的遮挡帮助有限 |
| 移动端 Tile-Based GPU | 需要结合硬件实测 |

---

# 九、Early-Z 和 Hi-Z 的区别

★★★★★

Hi-Z 全称为 Hierarchical Z（层次化深度）。

Early-Z 强调深度测试的执行时间。

Hi-Z 强调通过层次化的深度信息，提高深度判断的效率。

## 9.1 普通深度测试

假设一个区域包含 16 个深度值。

| | | | |
|---:|---:|---:|---:|
| 0.2 | 0.2 | 0.3 | 0.3 |
| 0.2 | 0.3 | 0.2 | 0.3 |
| 0.3 | 0.3 | 0.2 | 0.2 |
| 0.2 | 0.2 | 0.3 | 0.3 |

现在有一个新的三角形覆盖这个区域，其最近深度为 0.6。

如果逐个进行比较，就需要对多个采样位置进行判断。

## 9.2 Hi-Z 深度测试

对于传统 Less 深度测试，可以记录该区域已有深度的最大值。

\[
Z_{max}=0.3
\]

新三角形在该区域的最近深度：

\[
Z_{min}=0.6
\]

由于：

\[
0.6 > 0.3
\]

说明整个三角形在该区域都被遮挡。

GPU 可以直接拒绝整个区域的相关工作，无须逐个位置进行完整的精细测试。

```mermaid
flowchart TD
    A["光栅化产生候选区域"] --> B{"Hi-Z 层次深度测试"}
    B -->|整个区域被遮挡| C["批量剔除"]
    B -->|无法确定| D["更细粒度深度测试"]
    D --> E{"Early-Z"}
    E -->|失败| F["剔除不可见片元"]
    E -->|通过| G["执行片元着色器"]

    style B fill:#7c3aed,color:#fff
    style E fill:#2563eb,color:#fff
    style C fill:#16803c,color:#fff
    style F fill:#16803c,color:#fff
```

这是概念示意，实际 GPU 可能使用不同的区域划分和深度压缩方式。

## 9.3 三者的区别

| 对比项 | Early-Z | Hi-Z | Z-Prepass |
|---|---|---|---|
| 中文名 | 提前深度测试 | 层次化深度 | 深度预处理 |
| 核心目的 | 提前跳过着色计算 | 批量加速深度判断 | 提前建立深度数据 |
| 关注点 | 测试时间 | 测试粒度 | 渲染阶段安排 |
| 是否需要额外绘制场景 | 通常不需要 | 硬件 Hi-Z 通常不需要 | 通常需要 |
| 是否可以同时使用 | 可以 | 可以 | 可以 |

另外，UE5 中经常提到的 HZB（Hierarchical Z-Buffer，层次深度缓冲区）通常是引擎显式构建的深度金字塔，可用于遮挡剔除等功能。它与 GPU 内部硬件 Hi-Z 的思想相似，但属于不同层面的实现。

---

# 十、UE5 中的 Early-Z 实现

## 10.1 UE5 的 Early Z Pass 设置

在 UE5 中可以通过以下路径查看。

**Project Settings → Engine → Rendering → Optimizations → Early Z Pass**

常见选项包括：

| 选项 | 中文含义 |
|---|---|
| None | 不主动使用该深度预处理模式 |
| Opaque Meshes Only | 仅处理不透明网格 |
| Opaque and Masked Meshes | 处理不透明和遮罩网格 |
| Decide Automatically | 根据引擎启用的功能自动决定 |

UE 的 Early Z Pass 设置主要控制是否通过 Depth Only Pass 提前建立深度，从而帮助 Base Pass 进行深度剔除。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/rendering-settings-in-the-unreal-engine-project-settings?lang=en-US\&utm_source=chatgpt.com)

**关闭 UE5 的 Early Z Pass，不代表关闭 GPU 硬件的 Early-Z 功能。**

这也是非常值得注意的面试考点。

---

## 10.2 UE5 延迟渲染中的位置

以下是传统不透明延迟渲染路径的简化流程。

```mermaid
flowchart TD
    A["场景可见性判断"] --> B["视锥剔除、遮挡剔除"]
    B --> C["Depth Prepass"]
    C --> D["生成 Scene Depth"]
    D --> E["Base Pass"]
    E --> F{"利用 Early-Z 判断"}
    F -->|不可见| G["跳过材质计算"]
    F -->|可见| H["执行材质着色器"]
    H --> I["写入 GBuffer"]
    I --> J["Deferred Lighting 延迟光照"]
    J --> K["半透明物体渲染"]
    K --> L["Post Process 后处理"]

    style C fill:#7c3aed,color:#fff
    style D fill:#2563eb,color:#fff
    style F fill:#2563eb,color:#fff
    style G fill:#16803c,color:#fff
```

不同 UE5 版本、Nanite、移动渲染路径以及项目配置都会影响实际 Pass 的组织方式。

在传统延迟渲染中，Early-Z 主要帮助减少 Base Pass 中的：

- BaseColor（基础颜色）纹理采样。
- Normal（法线）计算。
- Metallic（金属度）计算。
- Roughness（粗糙度）计算。
- 材质节点运算。
- GBuffer 写入。

---

## 10.3 UE5 使用 Reversed-Z（反向深度）

前面的例子使用传统深度，方便理解。

但是 UE5 常规场景投影采用反向深度映射，近裁剪面对应 1，远处趋近于 0。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FSceneViewProjectionData?application_version=5.8\&utm_source=chatgpt.com)

| 对比项 | 传统 Z | Reversed-Z |
|---|---:|---:|
| 近处深度 | 0 | 1 |
| 远处深度 | 1 | 0 |
| 深度清除值 | 1 | 0 |
| 常见比较方式 | Less / LessEqual | Greater / GreaterEqual |
| 距离摄像机越近 | 深度越小 | 深度越大 |

因此，在 UE5 中可以将深度比较简化理解为：

```cpp
// UE5 反向深度的概念示例

// 墙壁更加靠近摄像机
float WallDepth = 0.8f;

// 角色在墙壁后面
float CharacterDepth = 0.3f;

// 已经写入墙壁深度
float BufferDepth = WallDepth;

// 反向深度采用更大或相等比较
if (CharacterDepth >= BufferDepth)
{
    // 通过深度测试
    ExecutePixelShader();
}
else
{
    // 0.3 < 0.8
    // 角色被墙壁遮挡
    // 可以提前剔除
}
```

Reversed-Z 配合浮点深度缓冲区，可以改善远距离深度精度，减少 Z-Fighting（深度冲突）问题。

### 一定要区分这两个概念

- Early-Z / Late-Z 决定什么时候进行深度测试。
- Traditional-Z / Reversed-Z 决定深度值如何映射以及如何比较。

它们可以自由组合。

---

# 十一、动作游戏中的实际优化案例

以类似鸣潮的大型开放世界动作游戏为例，以下是通用的工程优化思路。

## 11.1 城市场景中的建筑遮挡

假设玩家站在一栋大型建筑前面，建筑后面存在：

- 100 个 NPC。
- 大量植被。
- 商店内部场景。
- 远处复杂建筑。

可以结合多层剔除机制。

| 优化阶段 | 解决的问题 |
|---|---|
| 距离剔除 Distance Culling | 不绘制超出有效距离的物体 |
| 视锥剔除 Frustum Culling | 不绘制摄像机视野外的物体 |
| 遮挡剔除 Occlusion Culling | 尽量排除被完全遮挡的物体 |
| Depth Prepass | 提前建立建筑深度 |
| Hi-Z | 批量剔除被遮挡区域 |
| Early-Z | 跳过剩余不可见片元的着色 |

能在更早阶段剔除的物体，通常可以节省更多工作。

例如一个完全被建筑挡住的 NPC，如果通过对象级遮挡剔除提前排除，就有机会连绘制提交、顶点变换等开销一起节省。

仅依靠 Early-Z，通常只能减少后面的片元处理开销。

---

## 11.2 大面积草地

草地具有以下特点：

- 大量重复面片。
- 大量相互遮挡。
- 经常使用 Masked 材质。
- 使用透明度裁剪。
- 可能存在风吹草动的 WPO 顶点动画。

这些特点可能导致 Early-Z 效率降低。

常见优化方法：

- 减少草地面片中完全透明的区域。
- 优化草叶网格形状。
- 使用距离 LOD。
- 减少远处草地密度。
- 限制远距离 WPO 计算。
- 测试将 Masked 材质纳入深度预处理。
- 减少不必要的复杂材质计算。

---

## 11.3 大量技能特效

假设角色释放大招，屏幕上同时存在：

- 火焰粒子。
- 闪电。
- 烟雾。
- 冲击波。
- 半透明刀光。
- 爆炸特效。

这些效果大量使用半透明材质。

由于它们通常关闭深度写入，即使前面的粒子已经绘制，后面的粒子也可能继续执行昂贵的片元着色。

优化方向包括：

- 限制粒子屏幕覆盖面积。
- 限制同屏粒子数量。
- 降低特效材质复杂度。
- 根据距离进行特效 LOD。
- 减少无意义的透明区域。
- 对合适的特效使用低分辨率渲染。
- 尽可能利用不透明场景的深度测试。

仅仅开启 Early Z Pass，通常无法解决大量半透明粒子互相重叠造成的性能问题。

---

# 十二、Early-Z 和 Normal Z 优缺点总结

| 对比项 | Early-Z | Normal Z / Late-Z |
|---|---|---|
| 中文名称 | 提前深度测试 | 延迟深度测试 |
| 执行时间 | 片元着色器之前 | 片元着色器之后 |
| 被遮挡片元是否执行着色器 | 可以跳过 | 已经执行 |
| 能否减少无效纹理采样 | 可以 | 不能通过晚期测试减少 |
| 能否减少无效材质计算 | 可以 | 不能通过晚期测试减少 |
| 能否直接减少顶点计算 | 不能 | 不能 |
| 能否直接减少 Draw Call | 不能 | 不能 |
| 任意自定义深度 | 受到限制 | 可以处理 |
| Discard / Clip | 可能受到限制 | 可以处理 |
| 着色器副作用 | 可能受到限制 | 可以保留 |
| 对绘制顺序的性能敏感度 | 较高 | 相对较低 |
| 主要优势 | 减少无效着色计算 | 保证复杂着色行为的正确性 |

现代 GPU 可能在一次绘制中同时使用提前测试、延迟写入以及后续的深度确认，并不一定严格二选一。

---

# 十三、高频面试题及答案

## 1. Early-Z 和 Normal Z 有什么区别？★★★★★

Normal Z 在片元着色器执行之后进行深度测试，被遮挡的片元已经完成材质计算，产生了无效开销。

Early-Z 将能够安全提前执行的深度测试放在片元着色器之前，提前剔除不可见片元，减少纹理采样、材质计算和相关的 GPU 开销。

---

## 2. Early-Z 剔除的是像素还是片元？★★★★★

通常描述为提前剔除被遮挡的片元。

严格来说，深度测试作用于采样点。当一个片元覆盖的相关采样点全部测试失败时，就有机会跳过对应的片元着色计算。

---

## 3. Normal Z 剔除的是像素还是片元？★★★★★

Normal Z 拒绝的是已经完成着色、但深度测试失败的片元输出。

对于深度测试失败的采样点，其颜色不会覆盖颜色缓冲区中已经存在的结果。

---

## 4. 为什么使用 Discard 会影响 Early-Z？★★★★★

因为 Discard 是否执行需要等到片元着色器运行后才能确定。

如果提前写入深度，之后又将片元丢弃，就可能错误遮挡后面的物体。

现代 GPU 可以通过提前深度测试、延迟深度写入来保留部分优化。

---

## 5. 为什么修改 SV_Depth 会影响 Early-Z？★★★★★

因为光栅化产生的深度不一定等于片元着色器输出的最终深度。

如果使用原始深度提前剔除，就可能误删本应该显示的片元。

除非能够通过保守深度语义保证修改方向，否则通常需要延迟深度判断。

---

## 6. Early-Z 为什么需要从前往后绘制？★★★★★

因为 Early-Z 依赖已经存在的深度缓冲区。

先绘制近处物体，可以提前建立有效的遮挡深度，使后面的物体直接深度测试失败。

如果先绘制远处物体，远处物体往往也会通过深度测试，造成不必要的着色计算。

---

## 7. Early-Z 和 Z-Prepass 有什么区别？★★★★★

Early-Z 是 GPU 提前执行深度测试的机制。

Z-Prepass 是引擎额外安排的深度渲染阶段，通过提前建立深度缓冲区，提高后续正式渲染中的 Early-Z 剔除效率。

---

## 8. Early-Z 可以减少 Draw Call 吗？★★★★☆

不能直接减少。

Early-Z 发生在绘制命令提交以及几何处理之后，主要减少片元着色计算。

如果需要减少 Draw Call，可以考虑：

- Instancing（实例化）。
- Mesh Merge（网格合并）。
- HLOD（层次化细节层次）。
- 对象级遮挡剔除。
- 减少材质槽位。

---

## 9. Early-Z 可以完全消除 Overdraw 吗？★★★★☆

不能。

原因包括：

- 物体绘制顺序不理想。
- 半透明物体通常不写入深度。
- Discard 和自定义深度可能限制提前测试。
- GPU 以并行线程组执行着色计算。
- 部分片元需要作为辅助线程参与导数计算。

例如 GPU 常使用 2×2 的 Quad（四片元组）进行导数计算，即使其中部分片元不可见，也可能仍然需要执行部分着色器指令。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3d11/d3d10-graphics-programming-guide-rasterizer-stage-rules?utm_source=chatgpt.com)

因此，理论上剔除 50% 的片元，并不代表 GPU 耗时一定降低 50%。

---

## 10. 为什么 UE5 开启 Early Z Pass 后反而性能下降？★★★★★

因为 Depth Prepass 本身具有额外开销。

当场景中的材质非常简单、遮挡率较低，或者顶点处理非常昂贵时，额外的深度预处理成本可能超过节省的片元着色成本。

需要结合 GPU 性能分析，比较开启前后的：

- PrePass 耗时。
- BasePass 耗时。
- GPU 总帧时间。
- 顶点和片元着色器调用次数。
- 深度剔除效率。

---

# 十四、面试时建议记住的核心结论

**Early-Z 的本质是利用已有的深度信息，提前判断片元的可见性，尽可能避免执行昂贵且无效的片元着色计算。**

需要重点掌握以下六点：

1. **Normal Z**：先着色，后进行深度测试。
2. **Early-Z**：先进行深度测试，通过后再着色。
3. **Z-Prepass**：额外绘制深度，为后续 Early-Z 提供遮挡信息。
4. **Hi-Z**：利用层次化深度数据实现批量剔除。
5. **Reversed-Z**：改变深度映射方式，提高深度精度。
6. **Discard、SV_Depth、UAV**：可能限制 Early-Z 的优化能力，其中提前深度测试和提前深度写入需要分开理解。
