# 详解 Forward Rendering（前向渲染）和 Deferred Rendering（延迟渲染）

Forward Rendering 和 Deferred Rendering 是现代游戏引擎中两种非常重要的渲染路径，也是 **UE5 游戏客户端开发、图形学、渲染优化面试中的高频知识点**。

理解这两种渲染路径，需要重点掌握以下几个问题。

- 光照计算是在什么时候执行的？
- 为什么延迟渲染适合大量动态光源？
- 为什么延迟渲染需要 GBuffer？
- 为什么延迟渲染难以处理透明物体？
- 为什么延迟渲染不方便使用 MSAA？
- 为什么前向渲染在移动端和 VR 中仍然很常见？
- Forward+ 和 Clustered Rendering 又解决了什么问题？
- UE5 中如何选择渲染路径？

下面结合渲染管线、GPU 底层原理、Shader 代码以及鸣潮类开放世界动作游戏的实际场景进行讲解。

---

# 一、两者的核心区别

**前向渲染是在绘制物体的过程中直接计算光照，延迟渲染是先记录物体的表面信息，等确定可见表面后再统一计算光照。**

这里的「延迟」指的是将光照计算推迟到后面的渲染阶段，依然在当前帧内完成。

| 对比项 | Forward Rendering（前向渲染） | Deferred Rendering（延迟渲染） |
|---|---|---|
| 核心思想 | 绘制物体时计算光照 | 先存储表面数据，再计算光照 |
| 光照计算阶段 | 主要在物体的像素着色器中 | 独立的光照阶段 |
| GBuffer | 通常不需要完整 GBuffer | 需要 |
| 深度缓存 | 需要 | 需要 |
| 大量动态光源 | 传统方案开销较大 | 比较擅长 |
| 透明物体 | 容易处理 | 通常结合前向渲染 |
| MSAA | 容易支持 | 实现复杂、开销较大 |
| 显存占用 | 通常较低 | 通常较高 |
| 显存带宽 | 通常较低 | 通常较高 |
| 自定义光照模型 | 灵活 | 受 GBuffer 和光照阶段约束 |
| 屏幕空间效果 | 部分效果需要额外数据 | 容易利用现有 GBuffer |
| 常见应用 | VR、移动端、部分风格化游戏 | PC、主机、大型开放世界游戏 |
| UE5 桌面端 | 可选渲染路径 | 默认渲染路径 |

---

# 二、先理解一个基本问题：计算光照需要什么数据？

假设我们要计算一个角色身上的某个像素最终显示什么颜色。

GPU 至少可能需要以下信息。

| 数据 | 英文名称 | 作用 |
|---|---|---|
| 表面位置 | World Position | 计算光照方向、距离衰减 |
| 表面法线 | Normal | 计算光照夹角 |
| 基础颜色 | Base Color | 决定材质的基础颜色 |
| 粗糙度 | Roughness | 决定高光的分布和锐利程度 |
| 金属度 | Metallic | 决定金属与非金属的反射特性 |
| 镜面反射参数 | Specular | 控制部分镜面反射特性 |
| 环境光遮蔽 | AO | 近似局部环境光遮挡 |
| 摄像机位置 | Camera Position | 计算观察方向 |
| 光源位置 | Light Position | 计算光照方向和距离 |
| 光源颜色 | Light Color | 决定光照颜色 |
| 光源强度 | Light Intensity | 决定光照强度 |
| 阴影信息 | Shadow | 判断光线是否被遮挡 |

以最简单的 Lambert（兰伯特）漫反射为例：

\[
C_{diffuse}=C_{base}\cdot C_{light}\cdot\max(N\cdot L,0)
\]

其中：

- \(C_{base}\)：物体基础颜色。
- \(C_{light}\)：光源颜色及强度。
- \(N\)：归一化表面法线。
- \(L\)：从表面指向光源的单位向量。
- \(N\cdot L\)：法线和光照方向的点积。

如果考虑多个光源、镜面反射、距离衰减、阴影等，可以简化表示为：

\[
C_{final}=C_{indirect}+C_{emissive}
+\sum_{i=1}^{n}
(D_i+S_i)A_iV_i
\]

其中：

- \(D_i\)：第 i 个光源的漫反射贡献。
- \(S_i\)：第 i 个光源的镜面反射贡献。
- \(A_i\)：距离及角度衰减。
- \(V_i\)：阴影可见性。
- \(C_{indirect}\)：间接光照。
- \(C_{emissive}\)：自发光。

前向渲染和延迟渲染都可以使用这些光照公式，也都可以实现 PBR（基于物理的渲染）。

**它们最主要的区别是这些数据如何组织，以及什么时候执行光照计算。**

---

# 三、Forward Rendering（前向渲染）详解

## 3.1 什么是前向渲染？

前向渲染是比较直观的渲染方式。

GPU 在绘制一个物体时，直接获取这个物体的材质信息和影响它的光源信息，在着色器中计算光照，并将计算结果写入颜色缓冲区。

例如绘制一个角色：

1. 获取角色模型顶点。
2. 执行顶点变换。
3. 进行图元装配、裁剪和光栅化。
4. 获取角色表面的片元。
5. 采样角色的颜色贴图、法线贴图等。
6. 计算影响角色的光源。
7. 计算漫反射、镜面反射、阴影等。
8. 输出当前表面的光照颜色。
9. 通过相关测试后写入颜色缓冲区。

## 3.2 前向渲染流程图

```mermaid
flowchart TD
    A["CPU 提交绘制命令"] --> B["Vertex Shader<br/>顶点着色器"]
    B --> C["图元装配、裁剪、光栅化"]
    C --> D{"Early-Z 深度测试<br/>条件允许时"}
    D -->|未通过| E["提前剔除"]
    D -->|通过| F["Pixel Shader<br/>像素着色器"]
    G["材质贴图<br/>颜色、法线、粗糙度"] --> F
    H["光源列表<br/>方向、颜色、强度"] --> F
    I["Shadow Map<br/>阴影贴图"] --> F
    F --> J["计算漫反射、镜面反射<br/>衰减、阴影等"]
    J --> K["深度、模板及颜色混合等操作"]
    K --> L["Scene Color<br/>场景颜色缓冲"]
    L --> M["后处理"]
    M --> N["最终画面"]

    style F fill:#2563eb,color:#fff
    style J fill:#dc7500,color:#fff
    style L fill:#16835f,color:#fff
```

前向渲染最重要的特点是：

**材质计算和直接光照计算通常在同一个物体的着色过程中完成。**

注意，即使使用前向渲染，也可能存在深度预处理、阴影绘制、后处理等多个 Pass。

前向渲染并不代表整个场景只需要一个 Pass。

---

## 3.3 前向渲染 Shader 实现

下面使用简化的 HLSL 伪代码进行说明。

```hlsl
// 像素着色器输入
struct PSInput
{
    float4 Position      : SV_POSITION; // 屏幕空间位置
    float3 WorldPosition : TEXCOORD0;   // 世界空间位置
    float3 WorldNormal   : TEXCOORD1;   // 世界空间法线
    float2 UV            : TEXCOORD2;   // 纹理坐标
};

// 前向渲染像素着色器
float4 ForwardPS(PSInput Input) : SV_Target
{
    // 1. 采样物体基础颜色
    float3 BaseColor =
        BaseColorTexture.Sample(TextureSampler, Input.UV).rgb;

    // 2. 获取归一化世界空间法线
    float3 N = normalize(Input.WorldNormal);

    // 3. 计算观察方向
    float3 V = normalize(CameraPosition - Input.WorldPosition);

    // 4. 初始化间接光照
    float3 FinalColor = BaseColor * AmbientColor;

    // 5. 遍历可能影响当前表面的光源
    for (int i = 0; i < LightCount; ++i)
    {
        // 光源相对于当前表面的向量
        float3 ToLight =
            Lights[i].Position - Input.WorldPosition;

        // 当前表面到光源的距离
        float Distance = length(ToLight);

        // 归一化光照方向
        float3 L = normalize(ToLight);

        // 超出光照范围就跳过
        if (Distance > Lights[i].Radius)
        {
            continue;
        }

        // 6. 计算 Lambert 漫反射
        float NdotL = saturate(dot(N, L));

        float3 Diffuse = BaseColor * NdotL;

        // 7. 计算 Blinn-Phong 镜面反射
        float3 H = normalize(L + V);

        float Specular =
            pow(saturate(dot(N, H)), 32.0)
            * step(0.0001, NdotL);

        // 8. 计算距离衰减
        float Attenuation =
            CalculateAttenuation(Distance, Lights[i].Radius);

        // 9. 查询阴影
        float Shadow =
            CalculateShadow(Input.WorldPosition, i);

        // 10. 累加当前光源的贡献
        FinalColor +=
            (Diffuse + Specular)
            * Lights[i].Color
            * Lights[i].Intensity
            * Attenuation
            * Shadow;
    }

    // 11. 直接输出光照后的颜色
    return float4(FinalColor, 1.0);
}
```

这里使用了简化的传统光照模型，实际 UE5 中通常会使用更复杂的 PBR、BRDF（双向反射分布函数）等计算。

重点看这部分：

```hlsl
for (int i = 0; i < LightCount; ++i)
{
    // 计算每个光源的光照贡献
}
```

**每个需要执行该着色器的片元，都可能需要遍历多个光源。**

这就是传统前向渲染在大量动态光源场景下可能遇到的性能问题。

---

# 四、前向渲染的两个核心性能问题

## 4.1 问题一：大量动态光源

假设一个动作游戏战斗场景中存在以下光源。

| 光源 | 数量 |
|---|---:|
| 太阳方向光 | 1 |
| 路灯 | 20 |
| 场景火把 | 10 |
| 角色武器发光灯 | 4 |
| 怪物技能灯光 | 15 |
| 爆炸产生的灯光 | 10 |
| 合计 | 60 |

这里假设这些光效实际创建了光源，单纯的自发光材质不一定会产生对应的动态光源。

如果使用最简单的前向渲染方案，每个片元都遍历全部60个光源。

屏幕分辨率为1920 × 1080。

\[
1920\times1080=2,073,600
\]

大约207万个像素。

假设每个像素只执行一次像素着色器：

\[
2,073,600\times60
=124,416,000
\]

每帧约需要进行 **1.24 亿次光源循环迭代**。

如果游戏运行在60 FPS：

\[
124,416,000\times60
\approx74.65亿
\]

每秒约74.65亿次光源循环迭代。

每次迭代还可能包含：

- 向量归一化。
- 点积。
- 距离计算。
- 漫反射计算。
- 镜面反射计算。
- BRDF 计算。
- 阴影贴图采样。
- 光照衰减。

实际引擎会通过光源剔除、分块、空间加速等方式减少无效计算，以上仅用于说明朴素算法的开销。

### 传统前向渲染的两种实现方式

| 实现方式 | 原理 | 缺点 |
|---|---|---|
| Single Pass Forward（单遍前向） | 一个 Shader 内循环计算多个光源 | Shader 计算复杂，光源列表可能很长 |
| Multi Pass Forward（多遍前向） | 基础 Pass 后额外绘制光源贡献 | Draw Call、顶点处理和光栅化开销增加 |

因此，面试中经常听到的复杂度：

\[
O(物体数量\times光源数量)
\]

更多是在描述朴素的逐物体、逐光源提交方式。

如果分析像素着色器的光照计算，更合理的简化表达是：

\[
O(F\times L)
\]

- \(F\)：实际进入着色计算的片元数量。
- \(L\)：每个片元平均遍历的光源数量。

---

## 4.2 问题二：Overdraw（过度绘制）

这是理解前向渲染和延迟渲染区别的另一个关键。

假设摄像机前方存在三个不透明物体。

- 最远处是一堵墙。
- 中间是一只怪物。
- 最近处是玩家角色。

它们恰好覆盖了屏幕上的同一个像素。

```mermaid
flowchart LR
    A["摄像机"] --> B["玩家角色<br/>距离 2m"]
    B --> C["怪物<br/>距离 5m"]
    C --> D["墙壁<br/>距离 10m"]

    style B fill:#16835f,color:#fff
    style C fill:#d97706,color:#fff
    style D fill:#64748b,color:#fff
```

最终摄像机只能看到玩家角色。

假设按照从远到近的顺序绘制，并且没有完整的深度预处理。

| 绘制顺序 | 物体 | 深度测试 | 光照计算 | 最终是否可见 |
|---|---|---|---|---|
| 第一次 | 墙壁 | 通过 | 执行 | 否 |
| 第二次 | 怪物 | 通过 | 执行 | 否 |
| 第三次 | 玩家 | 通过 | 执行 | 是 |

如果每个物体都受到10个光源影响：

\[
3\times10=30
\]

总共执行了30次光源计算，但最终只有玩家的10次计算产生了可见贡献。

另外20次计算被后面绘制的物体覆盖了。

这就是典型的 Overdraw（过度绘制）带来的浪费。

---

## 4.3 Early-Z 能解决前向渲染的 Overdraw 吗？

**可以解决一部分，而且在条件合适时效果非常好。**

Early-Z（提前深度测试）会尝试在执行昂贵的像素着色器之前进行深度判断。

如果调整绘制顺序，先绘制最近的玩家角色。

| 绘制顺序 | 物体 | 深度测试 | 是否计算光照 |
|---|---|---|---|
| 第一次 | 玩家 | 通过 | 是 |
| 第二次 | 怪物 | 未通过 | 否 |
| 第三次 | 墙壁 | 未通过 | 否 |

这样只需要执行10次光源计算。

但是 Early-Z 依赖于已有的深度信息，以及 Shader 和渲染状态能否支持提前测试。

如果先绘制远处的墙壁，GPU 并不知道之后还会有一个更近的角色挡住墙壁。

因此仍然可能产生浪费。

### 解决方案：Depth Pre-Pass（深度预处理）

在正式进行材质和光照计算之前，先将不透明物体的深度绘制一遍。

```mermaid
flowchart TD
    A["所有不透明物体"] --> B["Depth Pre-Pass<br/>只绘制深度"]
    B --> C["Depth Buffer<br/>记录最近的表面深度"]
    C --> D["正式前向渲染"]
    D --> E{"当前片元是否可见"}
    E -->|否| F["提前剔除"]
    E -->|是| G["计算材质和光照"]
    G --> H["输出场景颜色"]

    style B fill:#2563eb,color:#fff
    style G fill:#16835f,color:#fff
```

这样可以大幅减少被遮挡表面的光照计算。

代价是：

- 增加一次几何体绘制。
- 增加顶点着色器执行开销。
- 增加部分 Draw Call。
- Masked（遮罩）材质可能需要额外采样透明度贴图。
- 对于几何处理已经很重的场景，不一定划算。

**所以前向渲染并不必然存在严重的重复光照计算，Depth Pre-Pass、Early-Z 和合理的绘制顺序都可以改善这个问题。**

---

# 五、Deferred Rendering（延迟渲染）详解

## 5.1 什么是延迟渲染？

延迟渲染的核心思想是将材质属性计算和主要的直接光照计算分离。

通常分成两个核心阶段。

### 第一阶段：Geometry Pass（几何阶段）

绘制场景中的不透明物体，获取表面材质属性。

例如：

- 基础颜色。
- 世界空间法线。
- 粗糙度。
- 金属度。
- 镜面反射参数。
- 着色模型。
- 深度。

将这些信息存储到一组特殊的缓冲区中。

这组缓冲区就是 **GBuffer（Geometry Buffer，几何缓冲）**。

### 第二阶段：Lighting Pass（光照阶段）

读取 GBuffer 和深度缓存中的信息。

根据光源的位置、颜色、强度以及阴影等数据，对已经确定的可见表面计算光照。

最后将光照结果写入场景颜色缓冲区。

UE 的实际 Base Pass 还可能处理自发光、预计算间接光等内容，因此不能将它理解为绝对不进行任何光照相关计算的阶段。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/graphics-programming-overview-for-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 5.2 延迟渲染完整流程图

```mermaid
flowchart TD
    A["CPU 提交绘制命令"] --> B["顶点着色器"]
    B --> C["图元装配、裁剪、光栅化"]
    C --> D["深度测试"]
    D --> E["Geometry Pass / Base Pass<br/>计算材质属性"]

    E --> F1["Base Color<br/>基础颜色"]
    E --> F2["Normal<br/>法线"]
    E --> F3["Roughness / Metallic<br/>粗糙度、金属度"]
    E --> F4["Depth<br/>深度"]

    F1 --> G["Lighting Pass<br/>延迟光照阶段"]
    F2 --> G
    F3 --> G
    F4 --> G

    H["光源数据"] --> G
    I["阴影信息"] --> G

    G --> J["计算可见表面的光照"]
    J --> K["Scene Color<br/>场景颜色"]
    K --> L["半透明物体渲染<br/>通常采用前向方式"]
    L --> M["后处理"]
    M --> N["最终画面"]

    style E fill:#2563eb,color:#fff
    style G fill:#d97706,color:#fff
    style J fill:#d97706,color:#fff
    style K fill:#16835f,color:#fff
```

可以发现，延迟渲染将整个流程拆成了两个相对独立的部分。

| 阶段 | 解决的问题 |
|---|---|
| Geometry Pass | 屏幕上的这个位置是什么材质、什么表面？ |
| Lighting Pass | 这个表面在当前光照环境下应该显示什么颜色？ |

---

# 六、GBuffer（几何缓冲）详解

GBuffer 是延迟渲染最重要的数据结构。

## 6.1 GBuffer 到底是什么？

GBuffer 通常是一组与屏幕渲染分辨率对应的纹理或 Render Target（渲染目标）。

每张纹理负责保存不同的表面属性。

例如屏幕分辨率为1920 × 1080，那么一张全分辨率 GBuffer 纹理就包含约207万个像素位置。

假设屏幕坐标 `(500, 300)` 对应角色身上的一块金属盔甲。

那么这个位置在不同缓冲区中可能保存以下信息。

| 缓冲区 | 示例数据 | 含义 |
|---|---|---|
| Base Color Buffer | (0.8, 0.2, 0.1) | 偏红色材质 |
| Normal Buffer | (0, 0.6, 0.8) | 表面法线方向 |
| Roughness Buffer | 0.2 | 表面比较光滑 |
| Metallic Buffer | 1.0 | 金属材质 |
| Specular Buffer | 0.5 | 镜面反射参数 |
| AO Buffer | 0.9 | 环境遮蔽较弱 |
| Depth Buffer | 0.73 | 当前像素的设备深度 |
| Shading Model ID | Default Lit | 使用默认受光模型 |

光照阶段读取这些数据，就可以知道当前像素对应的表面应该如何与光线交互。

此时通常不需要重新绘制角色模型来获取这些材质属性。

---

## 6.2 为什么 GBuffer 需要多张纹理？

普通 RGBA 纹理只有四个通道。

| 通道 | 含义 |
|---|---|
| R | Red，红色通道 |
| G | Green，绿色通道 |
| B | Blue，蓝色通道 |
| A | Alpha，透明度或其他数据通道 |

但材质信息远远超过四个数值。

仅法线和基础颜色就需要多个分量，还有金属度、粗糙度、着色模型等其他属性。

所以通常需要多张纹理，并且会进行通道复用和数据压缩。

例如下面是一种简化的 GBuffer 布局。

| Render Target | R | G | B | A |
|---|---|---|---|---|
| GBuffer A | Normal.X | Normal.Y | Normal.Z | 其他参数 |
| GBuffer B | Metallic | Specular | Roughness | Shading Model ID |
| GBuffer C | BaseColor.R | BaseColor.G | BaseColor.B | AO |
| GBuffer D | CustomData.R | CustomData.G | CustomData.B | CustomData.A |
| Scene Depth | 深度 | — | — | — |

这是方便理解的教学布局。UE5 的实际 GBuffer 格式会随平台、引擎版本、材质系统、Substrate 和渲染配置发生变化。

---

## 6.3 MRT（Multiple Render Targets，多渲染目标）

问题来了。

如果有四张 GBuffer 纹理，是否需要将场景绘制四遍？

通常不需要。

GPU 提供了一种机制，叫做 **MRT（Multiple Render Targets，多渲染目标）**。

允许一次像素着色器执行同时输出到多个渲染目标。

```mermaid
flowchart TD
    A["角色模型"] --> B["Vertex Shader"]
    B --> C["光栅化"]
    C --> D["Pixel Shader<br/>一次材质计算"]
    D --> E["SV_Target0<br/>法线"]
    D --> F["SV_Target1<br/>金属度、粗糙度"]
    D --> G["SV_Target2<br/>基础颜色、AO"]
    D --> H["SV_Target3<br/>自定义数据"]

    style D fill:#2563eb,color:#fff
    style E fill:#16835f,color:#fff
    style F fill:#16835f,color:#fff
    style G fill:#16835f,color:#fff
    style H fill:#16835f,color:#fff
```

### HLSL 示例

```hlsl
// 定义多个渲染目标
struct GBufferOutput
{
    float4 GBufferA : SV_Target0; // 法线

    float4 GBufferB : SV_Target1; // 金属度、粗糙度等

    float4 GBufferC : SV_Target2; // 基础颜色、AO

    float4 GBufferD : SV_Target3; // 自定义材质数据
};

GBufferOutput GeometryPS(PSInput Input)
{
    GBufferOutput Output;

    // 1. 计算世界空间法线
    float3 Normal = normalize(Input.WorldNormal);

    // 2. 采样基础颜色
    float3 BaseColor =
        BaseColorTexture.Sample(TextureSampler, Input.UV).rgb;

    // 3. 获取材质属性
    float Metallic = GetMetallic(Input.UV);
    float Roughness = GetRoughness(Input.UV);
    float Specular = GetSpecular(Input.UV);
    float AO = GetAmbientOcclusion(Input.UV);

    // 4. 将法线从 [-1,1] 编码到 [0,1]
    Output.GBufferA =
        float4(Normal * 0.5 + 0.5, 1.0);

    // 5. 输出材质参数
    Output.GBufferB =
        float4(Metallic, Specular, Roughness, 0.0);

    // 6. 输出基础颜色和环境遮蔽
    Output.GBufferC =
        float4(BaseColor, AO);

    // 7. 输出自定义数据
    Output.GBufferD =
        float4(0, 0, 0, 0);

    return Output;
}
```

注意这段代码中没有遍历动态光源。

主要工作是获取材质信息，并写入不同的缓冲区。

深度通常由 GPU 的深度测试和深度写入机制单独处理。

---

## 6.4 为什么 GBuffer 通常不直接存储世界坐标？

世界坐标包含三个浮点数。

```cpp
float3 WorldPosition;
```

如果使用三个32位浮点数，每个像素需要12字节。

在1920 × 1080分辨率下，仅这一项就需要：

\[
1920\times1080\times12
\approx24.88MB
\]

而 GPU 已经有 Depth Buffer（深度缓存）。

通过以下数据可以反推出世界空间位置。

- 屏幕 UV 坐标。
- 深度值。
- View-Projection Matrix 的逆矩阵（视图投影逆矩阵）。

### 数学原理

顶点从世界空间变换到裁剪空间：

\[
P_{clip}=M_{VP}P_{world}
\]

经过透视除法得到 NDC（标准化设备坐标）。

知道 NDC 和逆矩阵后，就可以反向恢复世界位置：

\[
P_h=M_{VP}^{-1}P_{ndc}
\]

\[
P_{world}=\frac{P_h.xyz}{P_h.w}
\]

### Shader 示例

下面以常见的 Direct3D 深度范围和屏幕 UV 约定为例。

```hlsl
float3 ReconstructWorldPosition(float2 UV)
{
    // 1. 读取深度缓存
    float Depth =
        SceneDepth.SampleLevel(PointSampler, UV, 0).r;

    // 2. 将 UV 转换为 NDC 坐标
    float2 NDC;

    NDC.x = UV.x * 2.0 - 1.0;
    NDC.y = 1.0 - UV.y * 2.0;

    // 3. 构造齐次坐标
    float4 ClipPosition =
        float4(NDC, Depth, 1.0);

    // 4. 使用视图投影逆矩阵进行反变换
    float4 WorldPosition =
        mul(InvViewProjection, ClipPosition);

    // 5. 齐次坐标除以 W
    return WorldPosition.xyz / WorldPosition.w;
}
```

UE5 中还需要考虑 Reversed-Z（反向深度）、坐标约定、视口范围和相机相对坐标等问题，实际开发中优先使用引擎已有的转换函数。

**本质上，这是一种用少量数学计算换取显存容量和带宽的优化。**

---

# 七、延迟渲染的光照阶段如何实现？

## 7.1 全屏光照计算

Geometry Pass 完成之后，GBuffer 已经保存了可见表面的数据。

接下来可以绘制一个覆盖整个屏幕的三角形，执行全屏像素着色器。

也可以使用 Compute Shader（计算着色器）来处理。

```mermaid
flowchart TD
    A["GBuffer<br/>材质信息"] --> E["延迟光照 Shader"]
    B["Scene Depth<br/>重建世界坐标"] --> E
    C["Light Data<br/>光源信息"] --> E
    D["Shadow Map<br/>阴影信息"] --> E
    E --> F["计算各光源贡献"]
    F --> G["累加光照结果"]
    G --> H["HDR Scene Color"]

    style E fill:#d97706,color:#fff
    style H fill:#16835f,color:#fff
```

### HLSL 示例

```hlsl
float4 DeferredLightingPS(float2 UV : TEXCOORD0)
    : SV_Target
{
    // 1. 从 GBuffer 中读取法线
    float3 N =
        GBufferA.SampleLevel(PointSampler, UV, 0).rgb;

    // 将法线从 [0,1] 解码到 [-1,1]
    N = normalize(N * 2.0 - 1.0);

    // 2. 读取材质参数
    float4 MaterialData =
        GBufferB.SampleLevel(PointSampler, UV, 0);

    float Metallic  = MaterialData.r;
    float Specular  = MaterialData.g;
    float Roughness = MaterialData.b;

    // 3. 读取基础颜色
    float3 BaseColor =
        GBufferC.SampleLevel(PointSampler, UV, 0).rgb;

    // 4. 根据深度重建世界位置
    float3 WorldPosition =
        ReconstructWorldPosition(UV);

    // 5. 计算观察方向
    float3 V =
        normalize(CameraPosition - WorldPosition);

    float3 Lighting = float3(0, 0, 0);

    // 6. 遍历光源
    for (int i = 0; i < LightCount; ++i)
    {
        Lighting += CalculatePBRLighting(
            WorldPosition,
            N,
            V,
            BaseColor,
            Metallic,
            Roughness,
            Specular,
            Lights[i]
        );
    }

    // 7. 返回直接光照贡献，供场景颜色合成
    return float4(Lighting, 1.0);
}
```

这里有一个非常重要的问题。

**前向渲染也遍历光源，延迟渲染也遍历光源，为什么延迟渲染会更快？**

这是面试中非常值得深入回答的地方。

---

# 八、为什么延迟渲染适合大量动态光源？★★★★★

主要有三个原因。

## 8.1 原因一：避免对最终不可见的不透明表面重复计算光照

回到之前的例子。

同一个像素位置存在墙壁、怪物、玩家三个不透明物体。

采用延迟渲染，先进行 Geometry Pass。

| 绘制顺序 | 写入 GBuffer | 是否执行主要动态光照 |
|---|---|---|
| 墙壁 | 墙壁材质信息 | 否 |
| 怪物 | 覆盖为怪物材质信息 | 否 |
| 玩家 | 覆盖为玩家材质信息 | 否 |

Geometry Pass 结束后，GBuffer 中最终留下的是玩家的表面信息。

接下来进入 Lighting Pass。

只需要针对玩家的表面计算光照。

假设每个表面都受到10个光源影响。

| 渲染方式 | 材质计算次数 | 光源计算次数 |
|---|---:|---:|
| 朴素前向渲染 | 3 | 30 |
| 延迟渲染 | 3 | 10 |
| 配合完整深度预处理的前向渲染 | 1 | 10 |
| 配合完整深度预处理的延迟渲染 | 1 | 10 |

以上忽略 GPU 并行执行、辅助片元等额外开销。

所以延迟渲染天然能够避免一类重复光照问题，但 Geometry Pass 本身依然可能存在 Overdraw。

---

## 8.2 原因二：光照计算与场景几何复杂度解耦

假设游戏中存在：

- 1000个物体。
- 100个动态光源。

传统多遍前向渲染可能需要处理大量的物体和光源组合。

延迟渲染则将工作拆开。

### 几何阶段

绘制1000个物体，生成 GBuffer。

### 光照阶段

针对屏幕上的可见表面，处理100个光源。

在光照阶段，通常不需要再次遍历和绘制这1000个物体的原始网格。

即使一个角色拥有10万个三角形，只要它在屏幕中的覆盖面积没有增加，延迟光照阶段处理它的成本也不会直接随着三角形数量增加。

当然，几何阶段和阴影绘制阶段仍然需要处理这些几何数据。

---

## 8.3 原因三：Light Volume（光照体积）

这是延迟渲染处理大量局部光源的关键技术之一。

假设有一个点光源，其影响半径为5米。

它只能照亮附近的物体。

显然没有必要让屏幕上所有像素都计算它的光照。

因此可以为不同光源构造不同的包围体。

| 光源类型 | 英文 | 常见光照范围表示 |
|---|---|---|
| 方向光 | Directional Light | 全屏或相应可见区域 |
| 点光源 | Point Light | 球体 |
| 聚光灯 | Spot Light | 圆锥体 |
| 矩形光源 | Rect Light | 保守包围体 |

### 点光源为什么用球体？

因为点光源向四周发光，假设衰减半径为 \(R\)。

对于表面位置 \(P\) 和光源位置 \(L\)，如果：

\[
\|P-L\|>R
\]

说明这个表面超出了光照范围。

可以跳过后续光照计算。

```mermaid
flowchart TD
    A["点光源<br/>半径 5m"] --> B["构建球形光照体积"]
    B --> C["光栅化球体的屏幕覆盖区域"]
    C --> D["读取深度并重建表面位置"]
    D --> E{"表面是否在光照范围内"}
    E -->|否| F["跳过该光源"]
    E -->|是| G["读取 GBuffer"]
    G --> H["计算该光源贡献"]
    H --> I["累加至 Scene Color"]

    style B fill:#2563eb,color:#fff
    style H fill:#d97706,color:#fff
    style I fill:#16835f,color:#fff
```

球体本身不会像普通模型一样显示在画面中，它的作用是限制光照计算区域。

还可以结合深度测试、Stencil Buffer（模板缓存）等进一步减少无效计算。[Deferred Shading](https://learnopengl.com/Advanced-Lighting/Deferred-Shading?utm_source=chatgpt.com)

---

## 8.4 使用实际数据对比性能

假设：

- 分辨率为1920 × 1080。
- 场景中存在100个点光源。
- 每个光源平均覆盖屏幕面积的5%。
- 暂时忽略阴影和其他阶段。

### 方案一：朴素前向渲染

每个像素遍历100个光源：

\[
2,073,600\times100
=207,360,000
\]

约2.07亿次光源迭代。

### 方案二：朴素全屏延迟渲染

如果延迟光照 Shader 依然遍历全部100个光源：

\[
2,073,600\times100
=207,360,000
\]

同样约2.07亿次光源迭代。

### 方案三：延迟渲染配合光照体积

每个光源平均只处理5%的屏幕：

\[
2,073,600\times100\times0.05
=10,368,000
\]

约1037万次光源迭代。

| 方案 | 理论光源迭代次数 |
|---|---:|
| 朴素前向渲染 | 2.07亿 |
| 朴素全屏延迟渲染 | 2.07亿 |
| 延迟渲染 + 光照体积 | 1037万 |
| Forward+，假设平均每像素5个候选光源 | 1037万 |

这个例子忽略了光源剔除、GBuffer 读写及其他固定开销，不能直接换算为实际帧率提升。

**延迟渲染本身不会自动让大量光源变得便宜。真正重要的是可见表面筛选、光源影响范围限制，以及光照和几何处理的解耦。**

---

# 九、延迟渲染为什么不适合透明物体？★★★★★

这是非常高频的面试题。

## 9.1 不透明物体只需要保留最近的表面

假设摄像机看向三个不透明物体。

- 玩家。
- 怪物。
- 墙壁。

玩家挡住了怪物和墙壁。

最终只需要保留玩家的信息。

传统单层 GBuffer 完全可以满足需求。

---

## 9.2 透明物体需要同时保留多层信息

假设摄像机前方存在：

- 第一层：半透明技能护盾。
- 第二层：半透明玻璃。
- 第三层：玩家角色。

```mermaid
flowchart LR
    A["摄像机"] --> B["技能护盾<br/>透明度 30%"]
    B --> C["玻璃<br/>透明度 50%"]
    C --> D["玩家角色<br/>不透明"]

    style B fill:#2989c9,color:#fff
    style C fill:#5e8a9f,color:#fff
    style D fill:#16835f,color:#fff
```

最终画面需要三层物体共同贡献颜色。

普通 Alpha Blending（透明度混合）的公式为：

\[
C_{out}=\alpha C_{src}+(1-\alpha)C_{dst}
\]

先计算玻璃和角色：

\[
C_1=0.5C_{glass}+0.5C_{player}
\]

再计算技能护盾：

\[
C_{final}=0.3C_{shield}+0.7C_1
\]

展开后：

\[
C_{final}
=0.3C_{shield}
+0.35C_{glass}
+0.35C_{player}
\]

也就是说，三层物体的光照结果都发挥了作用。

但是传统单层 GBuffer 在一个像素位置通常只保留一组表面信息。

| 表面信息 | 护盾 | 玻璃 | 玩家 |
|---|---|---|---|
| 法线 | N1 | N2 | N3 |
| 基础颜色 | C1 | C2 | C3 |
| 粗糙度 | R1 | R2 | R3 |
| 深度 | D1 | D2 | D3 |

如果只保留护盾，那么玻璃和角色的材质信息就丢失了。

如果直接混合三组法线、粗糙度再计算一次光照，结果通常也是错误的。

因为光照函数包含大量非线性计算：

\[
Lighting(Mix(A,B))
\neq Mix(Lighting(A),Lighting(B))
\]

应该先分别计算各层表面的光照，再进行颜色混合。

---

## 9.3 实际游戏引擎如何解决？

常用方式是混合渲染。

```mermaid
flowchart TD
    A["场景物体"] --> B["不透明物体"]
    A --> C["半透明物体"]

    B --> D["延迟渲染"]
    D --> E["生成 GBuffer"]
    E --> F["延迟光照"]
    F --> G["不透明场景颜色及深度"]

    C --> H["透明物体排序"]
    H --> I["前向计算透明表面光照"]

    G --> J["透明颜色混合"]
    I --> J

    J --> K["后处理及最终画面"]

    style D fill:#2563eb,color:#fff
    style I fill:#d97706,color:#fff
    style K fill:#16835f,color:#fff
```

UE5 的延迟渲染路径也支持在半透明材质上使用前向着色功能，例如 Surface ForwardShading，从而获得逐像素的多光源高光等效果。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/lit-translucency-in-unreal-engine?utm_source=chatgpt.com)

### 动作游戏中的典型分类

| 游戏对象 | 常用渲染方式 |
|---|---|
| 角色身体 | 延迟渲染 |
| 怪物模型 | 延迟渲染 |
| 建筑 | 延迟渲染 |
| 地形 | 延迟渲染 |
| 不透明武器 | 延迟渲染 |
| Masked 树叶 | 可以进入延迟渲染 |
| 半透明玻璃 | 前向或专用透明路径 |
| 技能护盾 | 前向或专用透明路径 |
| 刀光拖尾 | 透明或加法混合 |
| 火焰粒子 | 透明或加法混合 |
| 烟雾 | 透明或体积渲染 |
| 水面 | 取决于专用水体渲染方案 |

注意区分两种材质。

| 类型 | Masked（遮罩） | Translucent（半透明） |
|---|---|---|
| 透明方式 | 保留或丢弃 | 连续透明度 |
| 是否需要多层颜色混合 | 通常不需要 | 通常需要 |
| 是否写入深度 | 通常写入 | 通常不写入场景深度 |
| 是否适合传统延迟渲染 | 适合 | 不适合 |
| 常见场景 | 树叶、镂空铁网 | 玻璃、护盾、烟雾 |

理论上可以通过多层 GBuffer、Depth Peeling（深度剥离）、OIT（顺序无关透明）等方案处理多层透明，但会引入额外的存储和计算成本。

---

# 十、为什么延迟渲染不方便使用 MSAA？★★★★★

## 10.1 MSAA 的基本原理

MSAA（Multi-Sample Anti-Aliasing，多重采样抗锯齿）会在一个像素内部设置多个采样点，记录不同位置的几何覆盖和深度信息。

例如4× MSAA，一个像素中有4个采样点。

假设这个像素恰好位于角色和背景的边界。

| 采样点 | 所属物体 |
|---|---|
| Sample 0 | 红色角色 |
| Sample 1 | 红色角色 |
| Sample 2 | 红色角色 |
| Sample 3 | 蓝色背景 |

最终颜色可以通过 Resolve（多重采样解析）得到：

\[
C_{final}=
\frac{3C_{red}+C_{blue}}{4}
\]

最终生成平滑的几何边缘。

---

## 10.2 前向渲染为什么容易使用 MSAA？

前向渲染输出的已经是计算完成的表面颜色。

因此不同物体的采样点可以分别保存对应颜色，最后进行平均。

通常不需要对同一图元覆盖的每个采样点都单独执行一次完整像素着色。

| 采样点 | 已完成光照的颜色 |
|---|---|
| Sample 0 | 红色 |
| Sample 1 | 红色 |
| Sample 2 | 红色 |
| Sample 3 | 蓝色 |

将这些颜色合并即可。

---

## 10.3 延迟渲染为什么更加复杂？

延迟渲染在 Geometry Pass 中存储的是材质数据。

假设角色为光滑金属，背景为粗糙墙面。

| 采样点 | 法线 | 粗糙度 | 金属度 |
|---|---|---:|---:|
| Sample 0 | N1 | 0.1 | 1 |
| Sample 1 | N1 | 0.1 | 1 |
| Sample 2 | N1 | 0.1 | 1 |
| Sample 3 | N2 | 0.9 | 0 |

如果在光照计算之前直接平均这些数据：

\[
Roughness=\frac{0.1+0.1+0.1+0.9}{4}=0.3
\]

\[
Metallic=\frac{1+1+1+0}{4}=0.75
\]

这样得到的是一个粗糙度0.3、金属度0.75的虚构材质。

实际场景中并不存在这个表面。

它的光照结果很可能出现错误。

### 更合理的解决方式

- 为每个采样点保存对应的 GBuffer 数据。
- 检测哪些像素存在多个不同表面。
- 普通区域执行一次光照计算。
- 几何边缘区域按采样点或不同表面计算光照。
- 最后合并光照后的颜色。

这样虽然可以实现延迟渲染的 MSAA，但是：

- GBuffer 显存占用增加。
- 显存带宽增加。
- 边缘光照计算复杂。
- Shader 实现复杂。
- 后续屏幕空间效果处理更麻烦。

### UE5 中的抗锯齿支持

| 抗锯齿方式 | 前向渲染 | 延迟渲染 |
|---|---|---|
| FXAA（快速近似抗锯齿） | 支持 | 支持 |
| TAA（时间抗锯齿） | 支持 | 支持 |
| MSAA（多重采样抗锯齿） | 支持 | UE5 标准延迟路径不支持 |
| TSR（时间超级分辨率） | 取决于平台及配置 | 桌面端常用 |

UE5 官方文档明确将标准 MSAA 支持限定在前向渲染路径。MSAA 主要改善几何边缘锯齿，对材质高光闪烁等问题的改善有限。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/anti-aliasing-and-upscaling-in-unreal-engine?utm_source=chatgpt.com)

**面试时要区分图形学理论上的可实现性和具体游戏引擎提供的功能。**

---

# 十一、延迟渲染为什么占用更多显存和带宽？

## 11.1 显存占用

假设某个简化的延迟渲染器使用以下缓冲区。

| 缓冲区 | 格式 | 每像素字节数 |
|---|---|---:|
| GBuffer A | RGBA8 | 4 |
| GBuffer B | RGBA8 | 4 |
| GBuffer C | RGBA8 | 4 |
| GBuffer D | RGBA8 | 4 |
| Depth Buffer | D32 | 4 |
| Scene Color | RGBA16F | 8 |
| 合计 | | 28 |

不考虑压缩、额外缓冲、内存对齐和资源复用。

### 1080P 分辨率

\[
1920\times1080\times28
=58,060,800Bytes
\]

约58.1 MB。

### 2K 分辨率（2560 × 1440）

\[
2560\times1440\times28
\approx103.2MB
\]

### 4K 分辨率

\[
3840\times2160\times28
\approx232.2MB
\]

对比只考虑颜色和深度的简化前向渲染器：

| 分辨率 | 前向渲染（12 B/像素） | 延迟渲染（28 B/像素） |
|---|---:|---:|
| 1280 × 720 | 11.1 MB | 25.8 MB |
| 1920 × 1080 | 24.9 MB | 58.1 MB |
| 2560 × 1440 | 44.2 MB | 103.2 MB |
| 3840 × 2160 | 99.5 MB | 232.2 MB |

以上仅比较假设的基础渲染目标，实际游戏还包含：

- Shadow Map（阴影贴图）。
- Velocity Buffer（速度缓冲）。
- History Buffer（历史帧缓冲）。
- HZB（层次深度缓冲）。
- 后处理临时纹理。
- 反射纹理等。

另外，开启高倍 MSAA 的前向渲染也可能产生很高的显存占用。

---

## 11.2 显存带宽

显存容量表示需要多少空间保存数据。

显存带宽表示单位时间内需要读写多少数据。

延迟渲染需要：

1. Geometry Pass 写入 GBuffer。
2. Lighting Pass 读取 GBuffer。
3. 将光照结果写入 Scene Color。
4. 其他屏幕空间效果可能再次读取 GBuffer。

假设 GBuffer 为每像素16字节。

4K 分辨率下，只考虑一次完整写入和一次完整读取：

\[
3840\times2160\times16\times2
\approx265.4MB
\]

如果运行在60 FPS：

\[
265.4MB\times60
\approx15.93GB/s
\]

这还没有计算深度缓存、颜色缓存、阴影、后处理等开销。

实际外部显存流量还会受到 GPU Cache、硬件压缩、Tile Memory、重复读取等因素影响。

**因此延迟渲染在高分辨率、显存带宽有限的设备上，可能会受到明显的带宽限制。**

---

# 十二、为什么延迟渲染更容易实现屏幕空间效果？

因为 GBuffer 已经存储了屏幕上可见表面的大量信息。

很多屏幕空间算法可以直接复用这些数据。

| 渲染效果 | 英文全称 | 常用数据 |
|---|---|---|
| SSAO | Screen Space Ambient Occlusion | 深度、法线 |
| SSR | Screen Space Reflection | 深度、法线、粗糙度、场景颜色 |
| SSGI | Screen Space Global Illumination | 深度、法线、场景颜色等 |
| 角色描边 | Outline | 深度、法线、模板 |
| 延迟贴花 | Deferred Decal | 深度、材质属性 |
| 屏幕空间接触阴影 | Contact Shadow | 深度、光照方向 |
| 景深 | Depth of Field | 深度、场景颜色 |
| 运动模糊 | Motion Blur | 速度、深度、场景颜色 |

例如实现角色描边。

可以比较当前像素与周围像素之间的法线差异和深度差异。

```hlsl
// 当前像素法线
float3 N1 = GetWorldNormal(UV);

// 相邻像素法线
float3 N2 = GetWorldNormal(UV + Offset);

// 法线差异
float NormalEdge = 1.0 - saturate(dot(N1, N2));

// 当前像素与相邻像素的线性深度
float Depth1 = GetLinearDepth(UV);
float Depth2 = GetLinearDepth(UV + Offset);

// 深度差异
float DepthEdge = abs(Depth1 - Depth2);

// 判断是否位于物体边缘
float Edge =
    step(NormalThreshold, NormalEdge)
    + step(DepthThreshold, DepthEdge);

return saturate(Edge);
```

法线差异可以帮助检测表面转折。

深度差异可以帮助检测轮廓及物体交界。

前向渲染同样可以实现许多屏幕空间效果，只是需要根据算法额外生成所需的数据，或者从深度等现有信息中进行重建。

UE5 桌面前向渲染器对标准 GBuffer 采样以及 SSR、SSAO、接触阴影等功能存在限制。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/forward-shading-renderer-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 十三、为什么前向渲染更适合自定义光照和卡通渲染？

这是鸣潮类二次元动作游戏开发中特别值得关注的问题。

## 13.1 前向渲染的自定义光照

假设角色使用 Toon Shading（卡通渲染）。

需要实现：

- 明暗二分。
- 自定义阴影颜色。
- Ramp（色阶渐变）贴图。
- 面部 SDF 阴影。
- 头发各向异性高光。
- 菲涅耳边缘光。
- 特殊受击闪白。
- 不同材质独立的光照参数。

在自研前向渲染器中，可以直接在角色的像素着色器中处理。

```hlsl
// 计算表面与光源的夹角
float NdotL = dot(N, L);

// 半兰伯特
float HalfLambert = NdotL * 0.5 + 0.5;

// 自定义明暗分界线
float LightFactor = smoothstep(
    ShadowThreshold - Softness,
    ShadowThreshold + Softness,
    HalfLambert
);

// 自定义阴影区域颜色
float3 DarkColor = BaseColor * ShadowTint;

// 自定义亮部颜色
float3 BrightColor = BaseColor * LightTint;

// 混合明暗颜色
float3 ToonColor =
    lerp(DarkColor, BrightColor, LightFactor);

// 计算边缘光
float Rim = pow(
    1.0 - saturate(dot(N, V)),
    RimPower
);

// 叠加边缘光
ToonColor += Rim * RimColor;
```

角色 Shader 可以直接访问特定贴图、材质参数和光照信息。

当然，在 UE5 的标准材质系统中，即使开启前向渲染，也不代表材质节点可以直接修改整个引擎的逐光源光照循环。深度定制仍可能需要修改引擎着色代码。

---

## 13.2 延迟渲染为什么更麻烦？

因为在 Lighting Pass 中，原来那个角色材质的 Shader 通常已经执行结束了。

光照阶段主要根据 GBuffer 中的数据进行计算。

假设我们需要以下额外参数：

- 面部阴影阈值。
- 角色专属 SDF 参数。
- 头发高光偏移。
- 专属阴影颜色。
- Ramp 贴图索引。
- 边缘光强度。

那么光照阶段如何获取这些参数？

常见做法有：

| 解决方案 | 原理 | 代价 |
|---|---|---|
| 扩展 GBuffer | 增加额外纹理或通道 | 显存和带宽增加 |
| 复用现有通道 | 使用暂时未使用的材质属性 | 参数表达能力受限 |
| 新增 Shading Model | 根据着色模型 ID 执行不同算法 | 需要修改引擎着色流程 |
| 参数索引 | GBuffer 保存 ID，再查找参数表 | 增加读取和管理成本 |
| 独立角色 Pass | 对角色执行专门的着色逻辑 | 增加渲染阶段和合成工作 |
| 混合渲染 | 场景延迟渲染，部分角色前向渲染 | 管线维护复杂 |

### 鸣潮类游戏可能采用的设计

| 渲染内容 | 可选技术方案 |
|---|---|
| 大世界地形 | Deferred PBR |
| 建筑 | Deferred PBR |
| 普通场景物体 | Deferred PBR |
| 二次元角色身体 | 自定义延迟着色模型或独立前向 Pass |
| 角色面部 | SDF + 自定义光照 |
| 角色头发 | 自定义各向异性高光 |
| 角色描边 | 反向外壳或屏幕空间描边 |
| 武器拖尾 | 前向透明渲染 |
| 技能特效 | Niagara + 透明渲染 |
| 受击闪白 | 材质参数、自发光或专用 Pass |

这是面向此类游戏的可选架构设计，不代表《鸣潮》实际采用的内部渲染方案。

---

# 十四、Forward+（增强型前向渲染）详解

传统前向渲染最大的问题之一是大量光源。

那么能否在执行像素着色器之前，就提前确定哪些光源可能影响当前像素？

这就是 Forward+ 的核心思想。

## 14.1 Forward+ 的原理

Forward+ 通常先将整个屏幕划分成多个小块。

这些小块称为 Tile（屏幕瓦片、屏幕分块）。

例如每块16 × 16像素。

1920 × 1080分辨率下：

\[
TileX=\lceil1920/16\rceil=120
\]

\[
TileY=\lceil1080/16\rceil=68
\]

总共：

\[
120\times68=8160
\]

每一个 Tile 都维护自己的光源列表。

假设整个场景存在100个动态光源。

| 屏幕分块 | 可能产生影响的光源 ID |
|---|---|
| Tile 0 | 1、5、7 |
| Tile 1 | 1、5 |
| Tile 2 | 8、12、15、16 |
| Tile 3 | 20 |
| Tile 4 | 无 |
| Tile 5 | 32、34、60 |

如果某个像素位于 Tile 0，那么它只需要遍历1、5、7这三个候选光源。

无需遍历全部100个光源。

Forward+ 的经典实现会使用 Compute Shader 进行光源剔除，生成每个分块的光源列表。[AMD GPUOpen](https://gpuopen.com/learn/forwardplus11-directx-11-sdk-sample/?utm_source=chatgpt.com)

---

## 14.2 Forward+ 渲染流程

```mermaid
flowchart TD
    A["场景几何体"] --> B["Depth Pre-Pass"]
    B --> C["深度缓存"]
    C --> D["Compute Shader<br/>计算各 Tile 的深度范围"]
    E["场景光源数据"] --> F["Light Culling<br/>光源剔除"]
    D --> F
    F --> G["生成每个 Tile 的光源索引列表"]
    G --> H["Forward Pass<br/>前向渲染物体"]
    H --> I["根据像素位置找到 Tile"]
    I --> J["只遍历该 Tile 的候选光源"]
    J --> K["输出光照颜色"]

    style F fill:#2563eb,color:#fff
    style G fill:#2563eb,color:#fff
    style J fill:#d97706,color:#fff
    style K fill:#16835f,color:#fff
```

## 14.3 Forward+ Shader 示例

```hlsl
// 获取当前像素的屏幕坐标
uint2 PixelCoord = uint2(Input.Position.xy);

// 每个 Tile 的大小为 16 × 16
uint2 TileCoord = PixelCoord / 16;

// 将二维 Tile 坐标转换为一维索引
uint TileIndex =
    TileCoord.y * TileCountX + TileCoord.x;

// 获取当前 Tile 的光源列表信息
LightGridData Grid = LightGrid[TileIndex];

// 光源索引列表起点
uint StartIndex = Grid.Offset;

// 当前 Tile 的候选光源数量
uint Count = Grid.Count;

float3 FinalColor = 0;

// 只遍历当前 Tile 中的光源
for (uint i = 0; i < Count; ++i)
{
    // 获取真实光源索引
    uint LightIndex =
        LightIndexBuffer[StartIndex + i];

    // 获取光源数据
    LightData Light = Lights[LightIndex];

    // 计算当前光源的贡献
    FinalColor += CalculateLighting(
        Light,
        WorldPosition,
        Normal,
        ViewDirection
    );
}
```

相较于传统方案，核心变化很简单。

传统前向：

```hlsl
for (int i = 0; i < AllLightCount; ++i)
```

Forward+：

```hlsl
for (int i = 0; i < TileLightCount; ++i)
```

通过额外的光源剔除阶段，大幅降低无关光源的计算。

Forward+ 仍属于前向渲染，因为材质和光照依然在绘制物体时完成。

---

# 十五、Clustered Rendering（分簇渲染）详解

## 15.1 Tiled Forward+ 还有什么问题？

传统 Tiled Rendering（分块渲染）主要根据屏幕 XY 坐标划分区域。

假设屏幕同一个 Tile 中：

- 最近的角色距离摄像机2米。
- 远处的山体距离摄像机1000米。

如果这个 Tile 的深度范围很大，可能会同时包含：

- 角色附近的点光源。
- 中间建筑的火把。
- 远处山上的灯光。

虽然远处灯光不影响角色，但它们可能进入同一个 Tile 的光源列表。

因此仍然会产生无效计算。

---

## 15.2 Clustered Rendering 的解决方案

在 XY 屏幕分块的基础上，再沿摄像机深度方向 Z 进行划分。

| 算法 | 空间划分 |
|---|---|
| Tiled Rendering | X、Y 二维划分 |
| Clustered Rendering | X、Y、Z 三维划分 |

每个三维区域称为 Cluster（簇）。

```mermaid
flowchart TD
    A["摄像机视锥体"] --> B["沿屏幕 X、Y 划分 Tile"]
    B --> C["沿深度 Z 划分空间"]
    C --> D["近距离 Cluster<br/>角色附近"]
    C --> E["中距离 Cluster<br/>建筑附近"]
    C --> F["远距离 Cluster<br/>远景附近"]

    D --> G["光源 1、2、3"]
    E --> H["光源 8、9"]
    F --> I["光源 25、26、30"]

    style D fill:#2563eb,color:#fff
    style E fill:#d97706,color:#fff
    style F fill:#16835f,color:#fff
```

实际中常使用对数或类似策略划分深度，让摄像机附近的空间划分更精细。

一种常见的对数深度分层公式：

\[
Z_i=Near\left(\frac{Far}{Near}\right)^{i/N}
\]

- Near：近裁剪面距离。
- Far：光照网格的远端距离。
- N：深度切片数量。
- i：当前切片索引。

这样可以减少透视场景中远近跨度带来的无效光源。

---

## 15.3 Forward+ 和 Deferred Rendering 的关系

一个非常容易混淆的知识点。

**Forward、Deferred 描述的是材质与光照计算如何组织。Tiled、Clustered 描述的是如何划分空间和剔除光源。**

两组技术可以相互组合。

| 技术方案 | 光照计算时机 | 光源筛选 |
|---|---|---|
| Traditional Forward | 绘制物体时 | 全部或按物体筛选 |
| Tiled Forward+ | 绘制物体时 | 二维屏幕分块 |
| Clustered Forward | 绘制物体时 | 三维视锥体分簇 |
| Traditional Deferred | GBuffer 生成后 | 全屏或光照体积 |
| Tiled Deferred | GBuffer 生成后 | 二维屏幕分块 |
| Clustered Deferred | GBuffer 生成后 | 三维视锥体分簇 |

所以不能简单认为现代前向渲染一定无法处理大量动态光源。

同样也不能认为延迟渲染一定比前向渲染快。

---

# 十六、UE5 中的前向渲染和延迟渲染

## 16.1 UE5 默认使用什么渲染方式？

UE5 桌面端默认使用 Deferred Rendering（延迟渲染）。

其渲染流程可以简化理解为：

```mermaid
flowchart TD
    A["InitViews<br/>视图初始化与可见性剔除"] --> B["PrePass<br/>深度预处理"]
    B --> C["BasePass<br/>不透明材质及 GBuffer"]
    C --> D["HZB、贴花及相关屏幕空间处理"]
    D --> E["Deferred Lighting<br/>延迟光照"]
    F["阴影数据"] --> E
    G["间接光照与反射"] --> H["场景光照合成"]
    E --> H
    H --> I["Translucency<br/>半透明渲染"]
    I --> J["Post Processing<br/>后处理"]
    J --> K["最终输出"]

    style C fill:#2563eb,color:#fff
    style E fill:#d97706,color:#fff
    style I fill:#8056bb,color:#fff
    style K fill:#16835f,color:#fff
```

这是概念流程。实际 UE5 会通过 RDG（Render Dependency Graph，渲染依赖图）管理各 Pass，具体顺序受到 Nanite、Lumen、阴影方案以及渲染配置影响。

## 16.2 UE5 中值得关注的源码

如果你准备 UE5 中高级游戏客户端面试，可以重点了解这些源码入口。

| 源码文件 | 主要作用 |
|---|---|
| `DeferredShadingRenderer.cpp` | 桌面渲染主流程 |
| `SceneRendering.cpp` | 场景渲染及视图相关逻辑 |
| `DepthRendering.cpp` | 深度渲染 |
| `BasePassRendering.cpp` | 基础渲染阶段 |
| `LightRendering.cpp` | 光源渲染 |
| `LightGridInjection.cpp` | 光源网格构建及剔除 |
| `TranslucentRendering.cpp` | 半透明渲染 |
| `BasePassPixelShader.usf` | Base Pass 像素着色器 |
| `DeferredLightPixelShaders.usf` | 延迟光照像素着色器 |
| `ShadingModels.ush` | 着色模型 |
| `BRDF.ush` | BRDF 相关计算 |
| `ForwardLightingCommon.ush` | 前向光照相关公共逻辑 |

主要关注目录：

```text
Engine/Source/Runtime/Renderer/Private/

Engine/Shaders/Private/
```

### 核心函数及阶段

| 函数或入口 | 作用 |
|---|---|
| `FDeferredShadingSceneRenderer::Render()` | 桌面场景渲染主入口 |
| `InitViews()` | 初始化视图、可见性计算 |
| `RenderPrePass()` | 深度预处理 |
| `RenderBasePass()` | 基础材质渲染 |
| `RenderLights()` | 光源处理与绘制 |
| `RenderTranslucency()` | 半透明物体处理 |
| `AddPostProcessingPasses()` | 添加后处理阶段 |

具体函数签名和调用关系会随 UE5 的版本变化。

有一点值得注意，UE5 桌面前向和延迟路径会共享大量渲染框架代码，不能仅通过类名 `FDeferredShadingSceneRenderer` 判断当前是否启用了前向着色。

---

## 16.3 UE5 中如何开启前向渲染？

打开项目设置：

**Edit → Project Settings → Engine → Rendering → Forward Renderer**

勾选：

```text
Forward Shading
```

然后重启编辑器，并等待相关 Shader 重新编译。

也可以通过项目配置设置：

```ini
[/Script/Engine.RendererSettings]
r.ForwardShading=True
```

UE5 的桌面前向渲染器会将光源和 Reflection Capture（反射捕获）分配到视锥体空间网格中，每个像素只遍历可能影响它的光源和反射捕获。

因此 UE5 的桌面前向渲染已经采用了现代分簇光源管理思想。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/forward-shading-renderer-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 16.4 UE5 两种路径的功能区别

以下以标准桌面渲染路径为主。

| 功能 | Deferred | Forward |
|---|---|---|
| PBR | 支持 | 支持 |
| 动态光源 | 支持 | 支持 |
| 静态光照烘焙 | 支持 | 支持 |
| GBuffer 材质采样 | 支持 | 不支持完整 GBuffer 采样 |
| MSAA | 不支持 | 支持 |
| TAA | 支持 | 支持 |
| Lumen GI | 支持，受平台限制 | 不支持 |
| Nanite | 支持，受平台限制 | 标准前向路径不支持 |
| SSR | 支持 | 标准前向路径不支持 |
| SSAO | 支持 | 标准前向路径不支持 |
| Contact Shadows | 支持 | 标准前向路径不支持 |
| DBuffer Decals | 支持 | 支持 |
| 半透明材质 | 支持 | 支持 |
| VR | 支持 | 常用 |

具体还需要结合目标 UE5 版本和平台的功能支持表。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/supported-features-by-rendering-path-for-desktop-with-unreal-engine?utm_source=chatgpt.com)

---

# 十七、为什么移动端和 VR 经常使用前向渲染？

## 17.1 移动端

移动端 GPU 通常更加关注：

- 功耗。
- 内存带宽。
- 发热。
- GPU 算力。
- 内存容量。
- 长时间运行时的性能稳定性。

前向渲染可以减少完整 GBuffer 的生成和读写。

如果场景主要依赖：

- 烘焙光照。
- 一盏主要方向光。
- 少量动态光源。
- 简化材质。

那么前向渲染往往具有很好的性价比。

### 但是移动端一定应该使用前向渲染吗？

不一定。

现代移动 GPU 常采用 Tile-Based Rendering（基于瓦片的渲染架构）。

它们可以利用片上 Tile Memory（瓦片内存）暂时存储 GBuffer，减少外部内存读写。

UE5 的 Mobile Deferred（移动端延迟渲染）就可以利用这种硬件特性。

对于大量动态光源、复杂材质的大型移动端场景，Mobile Deferred 甚至可能具有明显优势。Epic 也建议在支持条件合适的移动项目上优先评估该路径。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-mobile-deferred-shading-mode-in-unreal-engine?utm_source=chatgpt.com)

UE5 移动端配置：

```ini
; 移动端前向渲染
r.Mobile.ShadingPath=0
```

```ini
; 移动端延迟渲染
r.Mobile.ShadingPath=1
```

需要注意，移动端渲染路径和桌面端的 `r.ForwardShading` 属于不同的配置体系。

---

## 17.2 VR 游戏

VR 游戏经常选择前向渲染，主要有以下原因。

### 原因一：双眼渲染开销

VR 需要生成左右眼对应的画面。

虽然可以使用 Instanced Stereo（实例化立体渲染）等技术减少部分提交和几何处理成本，但像素着色、渲染目标及带宽压力依然较大。

### 原因二：帧时间要求严格

| 刷新率 | 每帧时间预算 |
|---|---:|
| 60 Hz | 16.67 ms |
| 72 Hz | 13.89 ms |
| 90 Hz | 11.11 ms |
| 120 Hz | 8.33 ms |

如果目标是90 Hz，一帧必须尽量控制在11.11 ms以内。

### 原因三：MSAA 能提供较好的几何边缘清晰度

VR 中头部持续运动，TAA 的历史帧混合可能带来一定的画面模糊和拖影。

前向渲染能够使用 MSAA，在许多 VR 内容中具有更清晰的几何轮廓。

但也需要控制镜面高光锯齿以及 MSAA 自身的带宽成本。

---

# 十八、商业动作游戏如何选择渲染路径？

假设我们开发一款类似鸣潮的开放世界动作游戏。

场景中存在：

- 大规模开放世界。
- 动态昼夜循环。
- 大量建筑和植被。
- 城市夜景灯光。
- 多名高精度角色。
- Boss 战斗。
- 大量技能特效。
- 风格化角色渲染。
- PC 和移动端跨平台。

可以按平台和内容分别考虑。

| 游戏类型或需求 | 优先考虑的方案 | 原因 |
|---|---|---|
| PC 高画质开放世界 | Deferred | 多光源、复杂屏幕空间效果 |
| UE5 Lumen、Nanite 项目 | Deferred | 引擎功能兼容性 |
| 大量动态局部灯光 | Deferred / Clustered Forward | 光源剔除效率高 |
| 独立 VR 游戏 | Forward + MSAA | 边缘清晰度及性能预算 |
| 低端移动设备 | Mobile Forward | 简化材质、减少带宽压力 |
| 中高端移动开放世界 | Mobile Deferred 或 Mobile Forward | 根据 GPU 架构和实际性能决定 |
| 二次元卡通角色 | 自定义 Shading Model / 专用 Forward Pass | 灵活控制角色光照 |
| 大量透明技能特效 | 前向透明路径 | 支持多层颜色混合 |
| 大量烘焙光照场景 | Forward | 动态光照需求低 |

### 实际项目中的优化重点

例如一个 Boss 释放大招，GPU 帧时间突然从10 ms增加到了24 ms。

此时不能直接判断是延迟渲染效率低。

应该分别检查：

| 性能瓶颈 | 可能原因 | 优化方式 |
|---|---|---|
| BasePass | 材质过于复杂 | 简化 Shader、减少纹理采样 |
| DeferredLighting | 动态光源数量过多 | 限制光源数量和半径 |
| ShadowDepths | 大量动态投影物体 | 限制阴影光源和投影距离 |
| Translucency | 粒子大面积重叠 | 降低透明 Overdraw |
| Niagara | 粒子数量过多 | LOD、距离剔除、预算管理 |
| PostProcessing | 全屏特效叠加 | 降低分辨率、合并部分处理 |
| Lumen | 动态间接光照开销过高 | 调整对应质量等级 |

例如技能爆炸可能需要20个视觉发光点。

可以通过：

- 20个自发光粒子。
- 1～2个真正的动态点光源。
- Bloom（泛光）。
- 局部材质颜色变化。

近似实现大量发光效果。

如果全部使用带动态阴影的点光源，即使采用延迟渲染也会非常昂贵。

---

# 十九、如何在 UE5 中实际观察两者的区别？

## 19.1 查看 GBuffer

编辑器视口中打开：

**View Mode → Buffer Visualization**

重点观察：

| 可视化模式 | 查看内容 |
|---|---|
| Base Color | 基础颜色 |
| World Normal | 世界空间法线 |
| Roughness | 粗糙度 |
| Metallic | 金属度 |
| Specular | 镜面反射参数 |
| Scene Depth | 场景深度 |
| Ambient Occlusion | 环境光遮蔽 |
| Shading Model | 着色模型 |

建议观察同一个金属角色在不同缓冲区中的表现。

你会发现 Base Color 中通常没有最终的动态受光明暗，World Normal 中则会呈现不同颜色的方向信息。

这些数据正是延迟光照阶段的重要输入。

## 19.2 性能分析命令

在 UE5 控制台中输入：

```cpp
stat unit
```

查看 Game Thread、Render Thread 和 GPU 等帧时间。

```cpp
stat gpu
```

查看各 GPU 渲染阶段的耗时统计。

```cpp
ProfileGPU
```

抓取 GPU 单帧性能信息。

```cpp
stat scenerendering
```

查看场景渲染相关统计信息。

还可以结合：

- Unreal Insights。
- RenderDoc。
- Shader Complexity（着色器复杂度）。
- Quad Overdraw（四像素组过度绘制）。
- Light Complexity（光照复杂度）。

进行进一步分析。

### 推荐实验

建立一个固定场景，分别测试以下情况。

| 实验 | 光源数量 | 是否动态阴影 | 观察重点 |
|---|---:|---|---|
| 实验一 | 1 | 关闭 | 基础渲染成本 |
| 实验二 | 20 | 关闭 | 多光源计算 |
| 实验三 | 100 | 关闭 | 光源剔除效率 |
| 实验四 | 20 | 开启 | 阴影绘制成本 |
| 实验五 | 20 | 关闭 | 增大光源半径 |
| 实验六 | 20 | 关闭 | 增加透明粒子 |

保持摄像机、分辨率和画质配置一致，分别测试前向和延迟渲染。

重点比较 GPU 毫秒数，避免只看 FPS。

---

# 二十、高频面试题及详细答案

## 1. 前向渲染和延迟渲染有什么区别？★★★★★

前向渲染在绘制物体时直接进行材质和光照计算，并输出光照后的颜色。

延迟渲染先通过 Geometry Pass 将法线、基础颜色、粗糙度、金属度等属性写入 GBuffer，然后通过独立的 Lighting Pass 对可见表面计算光照。

前向渲染的优势是材质灵活、透明物体处理方便、容易支持 MSAA、通常带宽开销较低。

延迟渲染的优势是几何与光照解耦，适合大量动态光源，同时便于复用 GBuffer 实现屏幕空间效果。

---

## 2. 为什么延迟渲染适合大量动态光源？★★★★★

主要有三个原因。

1. 将几何处理和光照计算分离，光照阶段不需要重复绘制原始场景网格。
2. 对最终可见的不透明表面执行主要动态光照计算，避免为已经被覆盖的表面计算光照。
3. 可以结合 Light Volume、Tiled Rendering、Clustered Rendering 等技术，将光照计算限制在真正可能受到影响的区域。

---

## 3. GBuffer 是什么？★★★★★

GBuffer 是延迟渲染中用于保存可见表面几何和材质属性的一组缓冲区。

通常包括：

- Base Color。
- Normal。
- Metallic。
- Roughness。
- Specular。
- AO。
- Shading Model。
- Custom Data。

配合 Scene Depth 可以重建世界位置。

GPU 通常通过 MRT 技术一次绘制输出多个渲染目标。

---

## 4. 为什么延迟渲染不适合半透明物体？★★★★★

传统 GBuffer 的每个像素位置通常只保存一层表面信息。

透明物体需要同时保留多个表面的材质和光照结果，并按照透明度进行颜色混合。

由于光照函数通常具有非线性，直接混合材质参数后再计算光照会产生错误。

因此实际引擎通常先使用延迟渲染处理不透明物体，再使用前向或专用透明路径绘制半透明物体。

---

## 5. 为什么延迟渲染不方便使用 MSAA？★★★★★

MSAA 的不同采样点可能属于不同的物体，具有不同的法线、深度、粗糙度等属性。

如果直接平均 GBuffer 属性，会生成错误的材质数据。

正确实现通常需要保存多采样 GBuffer，并对边缘像素的不同表面分别计算光照，最后再合并颜色。

这会增加存储、带宽和着色计算成本。

---

## 6. 延迟渲染是否完全没有 Overdraw？★★★★★

仍然存在。

Geometry Pass 可能重复绘制同一个屏幕位置，并多次计算材质、写入 GBuffer。

延迟渲染主要减少最终不可见表面的重复光照计算。

此外，多个光照体积可能相互重叠，半透明渲染也仍然可能产生严重的 Overdraw。

---

## 7. 前向渲染一定比延迟渲染慢吗？★★★★★

不一定。

当场景光源较少、材质较简单、带宽有限，或者大量使用预计算光照时，前向渲染可能更快。

现代 Forward+ 和 Clustered Forward 也可以通过高效的光源剔除支持大量光源。

实际性能取决于场景复杂度、光源覆盖范围、GPU 架构、渲染分辨率和材质成本。

---

## 8. 为什么延迟渲染需要更多显存带宽？★★★★☆

因为延迟渲染需要先将材质和表面信息写入多个 GBuffer 渲染目标，之后在光照阶段再读取这些信息。

高分辨率下，GBuffer 读写会消耗大量带宽。

移动端的 Tile Memory 和桌面 GPU 的缓存及压缩等技术可以缓解这类开销。

---

## 9. Forward+ 和传统前向渲染有什么区别？★★★★★

传统前向渲染可能在每次绘制时遍历大量光源。

Forward+ 通过额外的光源剔除阶段，将屏幕划分为多个 Tile，并为每个 Tile 建立光源索引列表。

像素着色器只需要遍历当前区域的候选光源。

它保留了前向渲染的材质处理特点，同时改善了大量动态光源场景下的计算效率。

---

## 10. Tiled Rendering 和 Clustered Rendering 有什么区别？★★★★☆

Tiled Rendering 主要沿屏幕的 X、Y 方向进行二维分块。

Clustered Rendering 进一步沿摄像机深度 Z 方向划分空间，形成三维的视锥体分簇。

Clustered Rendering 能更准确地区分远近物体受到的光源影响，减少深度跨度较大场景中的无效光源计算。

---

## 11. 延迟渲染是不是每个像素只计算一次光照？★★★★★

不准确。

传统单层延迟渲染通常只保留每个像素最终可见的不透明表面。

但这个表面仍然可能受到多个光源影响。

如果有20个光源同时影响一个像素，那么这个像素仍然可能需要计算20份光照贡献。

---

## 12. 延迟渲染是否能降低 Draw Call？★★★★☆

不一定。

延迟渲染可以避免传统多遍前向渲染中部分逐物体、逐光源产生的重复绘制。

但是它也可能增加：

- GBuffer 相关 Pass。
- 光照体积绘制。
- 独立光照 Pass。
- 额外的屏幕空间处理。

最终 Draw Call 数量需要结合具体实现分析。

---

## 13. 延迟渲染是否可以使用 Early-Z？★★★★★

可以。

延迟渲染的 Geometry Pass 同样需要进行光栅化、深度测试以及材质计算。

使用 Early-Z 可以提前剔除被遮挡的片元，减少材质采样、Shader 计算以及 GBuffer 写入。

前向和延迟渲染都能够使用 Depth Pre-Pass、Early-Z、Hi-Z 等优化技术。

---

## 14. 为什么大量带阴影的动态光源在延迟渲染中仍然很贵？★★★★★

延迟渲染主要优化摄像机可见表面的光照计算。

动态阴影还需要从光源的视角生成阴影数据，或者执行相应的阴影追踪和更新操作。

例如传统点光源使用立方体阴影贴图时，可能需要处理六个方向的场景几何。

此外，光照阶段还需要查询阴影信息并执行过滤。

因此动态阴影的成本仍然可能非常高。

---

## 15. 如果让你设计一个大型二次元动作游戏的渲染方案，你会如何选择？★★★★★

可以这样回答：

> 我会优先根据目标平台、渲染功能需求和 GPU 性能预算确定基础渲染路径。
>
> PC 和主机端的大型开放世界场景可以优先考虑延迟渲染，利用 GBuffer、光源剔除和屏幕空间技术处理复杂场景及动态光照。
>
> 对于二次元角色，可以通过自定义 Shading Model、扩展材质数据或独立角色渲染 Pass，实现面部 SDF 阴影、卡通明暗分层和特殊高光。
>
> 半透明技能特效、护盾和武器拖尾采用透明渲染路径，重点控制 Overdraw。
>
> 移动端根据 GPU 架构、动态光源数量和带宽压力，分别评估 Mobile Forward 和 Mobile Deferred。
>
> 最后通过 GPU Profiling、RenderDoc 和 Unreal Insights 对实际场景进行性能验证。

---

# 二十一、最终总结

## 四种常用渲染方案对比

| 对比项 | 传统 Forward | Forward+ | Deferred | Clustered Deferred |
|---|---|---|---|---|
| 材质与光照分离 | 否 | 否 | 是 | 是 |
| 完整 GBuffer | 不需要 | 不需要 | 需要 | 需要 |
| 光源筛选 | 全部或逐物体 | 屏幕分块/分簇 | 光照体积等 | 三维分簇 |
| 大量动态光源 | 较弱 | 强 | 强 | 强 |
| 半透明处理 | 容易 | 容易 | 需要额外路径 | 需要额外路径 |
| MSAA | 容易 | 容易 | 复杂 | 复杂 |
| 材质自由度 | 高 | 高 | 受一定限制 | 受一定限制 |
| GBuffer 带宽 | 低 | 低 | 较高 | 较高 |
| 屏幕空间效果 | 需要相应数据 | 需要相应数据 | 方便 | 方便 |

## 最值得记住的六句话

1. **Forward Rendering：绘制物体时直接计算光照。**
2. **Deferred Rendering：先保存可见表面的材质数据，再统一计算光照。**
3. **GBuffer：延迟渲染中连接几何阶段和光照阶段的数据载体。**
4. **Forward+：通过提前筛选光源，减少前向渲染中的无效光照计算。**
5. **Clustered Rendering：将视锥体划分为三维区域，为每个区域建立候选光源列表。**
6. **现代游戏引擎通常混合使用多种渲染技术，根据物体类型、目标平台和性能瓶颈选择最合适的实现。**
