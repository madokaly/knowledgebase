# 一、Shadow Map 阴影优化方案总览

Shadow Map（阴影贴图）是实时渲染中非常常用的阴影实现技术，也是游戏客户端、图形学、UE5 渲染相关面试中的高频知识点。

Shadow Map 的优化主要围绕以下四个方向展开。

- **阴影精度优化**，解决阴影锯齿、模糊、细节丢失。
- **阴影质量优化**，解决阴影条纹、悬浮、边缘生硬。
- **阴影稳定性优化**，解决镜头移动时阴影闪烁、抖动。
- **阴影性能优化**，降低 Draw Call、GPU 计算量和显存占用。

建议重点掌握以下技术。

| 优化方案 | 中文名称 | 主要解决的问题 | 面试重点 |
|---|---|---|---|
| Depth Bias | 深度偏移 | 自阴影条纹 | ★★★★★ |
| Slope Scale Bias | 斜率深度偏移 | 倾斜表面自阴影 | ★★★★★ |
| Normal Bias | 法线偏移 | 自阴影精度问题 | ★★★★ |
| PCF | 百分比渐近过滤 | 阴影锯齿 | ★★★★★ |
| PCSS | 百分比渐近软阴影 | 接触硬、远处软 | ★★★★★ |
| CSM | 级联阴影贴图 | 大场景阴影精度不足 | ★★★★★ |
| Stable CSM | 稳定级联阴影 | 阴影移动闪烁 | ★★★★ |
| Shadow Cache | 阴影缓存 | 重复渲染 | ★★★★★ |
| Shadow Atlas | 阴影图集 | 多光源资源管理 | ★★★★ |
| Shadow LOD | 阴影细节层次 | 几何计算开销 | ★★★★ |
| Contact Shadow | 接触阴影 | 角色脚底、细小物体阴影 | ★★★★ |
| Distance Field Shadow | 距离场阴影 | 远距离阴影、软阴影 | ★★★★ |
| Virtual Shadow Maps | 虚拟阴影贴图 | 大场景高精度阴影 | ★★★★★ |
| Variance Shadow Maps | 方差阴影贴图 | 大范围阴影过滤 | ★★★ |

下面从底层原理逐个讲解，最后结合 UE5 和鸣潮类开放世界动作游戏分析实际优化方案。

---

# 二、首先理解 Shadow Map 为什么需要优化

## 2.1 Shadow Map 基本原理

Shadow Map 的核心思想是：

**站在光源的位置观察场景，记录光源能够看到的最近物体深度，再判断摄像机看到的物体是否被其他物体遮挡。**

整个过程通常分为两个阶段。

```mermaid
flowchart TD
    A["场景中的物体"] --> B["第一阶段：光源视角"]
    B --> C["光源空间坐标变换"]
    C --> D["光栅化与深度测试"]
    D --> E["生成 Shadow Map<br/>保存最近深度"]

    A --> F["第二阶段：摄像机视角"]
    F --> G["获取当前像素的世界坐标"]
    G --> H["转换到光源空间"]
    H --> I["得到 UV 和当前深度"]

    E --> J["采样阴影贴图"]
    I --> J
    J --> K{"当前深度是否大于<br/>贴图深度加偏移量？"}
    K -->|"是"| L["处于阴影中"]
    K -->|"否"| M["受到直接光照"]
```

### 第一阶段：生成阴影贴图

从光源的角度渲染所有可能产生阴影的物体。

世界坐标转换到光源裁剪空间：

\[
P_{light}=M_{VP}^{light}P_{world}
\]

其中：

- \(P_{world}\)：物体的世界空间坐标。
- \(M_{VP}^{light}\)：光源的观察投影矩阵。
- \(P_{light}\)：光源裁剪空间坐标。

经过光栅化和深度测试，得到一张深度纹理。

不同光源通常使用不同的投影方式。

| 光源类型 | 投影方式 | 常见阴影纹理 |
|---|---|---|
| Directional Light（平行光） | 正交投影 | 2D Shadow Map、CSM |
| Spot Light（聚光灯） | 透视投影 | 2D Shadow Map |
| Point Light（点光源） | 六个方向的透视投影 | Cube Shadow Map |

### 第二阶段：计算阴影

假设场景中有一棵树和一块地面。

| 物体 | 到光源的深度 |
|---|---:|
| 树冠 | 5 |
| 树下的地面 | 8 |
| Shadow Map 记录的最近深度 | 5 |

当摄像机渲染树下的地面时：

\[
8>5
\]

说明地面与光源之间存在遮挡物，因此地面处于阴影中。

简化 HLSL 实现如下。

```hlsl
float CalculateShadow(float3 WorldPosition)
{
    // 1. 世界空间转换到光源裁剪空间
    float4 LightPos = mul(
        LightViewProjection,
        float4(WorldPosition, 1.0)
    );

    // 2. 透视除法
    float3 NDC = LightPos.xyz / LightPos.w;

    // 3. 转换到纹理 UV 坐标
    float2 UV = NDC.xy * float2(0.5, -0.5) + 0.5;

    // 4. 当前像素在光源空间中的深度
    float CurrentDepth = NDC.z;

    // 5. 光源能够看到的最近深度
    float ClosestDepth =
        ShadowMap.SampleLevel(PointSampler, UV, 0).r;

    // 6. 判断是否被遮挡
    float Visibility =
        CurrentDepth > ClosestDepth ? 0.0 : 1.0;

    return Visibility;
}
```

这里统一采用普通 Z 深度、Direct3D 风格的深度范围，并假设采样位置位于有效投影范围内。实际使用 Reversed-Z（反向深度）时，需要相应调整比较方向和偏移符号。

最终光照可以简化为：

```hlsl
// 阴影主要影响对应光源的直接光照
float3 FinalColor =
    IndirectLighting
    + DirectLighting * Visibility
    + Emissive;
```

---

## 2.2 Shadow Map 存在的核心问题

| 问题 | 英文名称 | 产生原因 |
|---|---|---|
| 阴影锯齿 | Shadow Aliasing | 阴影贴图分辨率有限 |
| 阴影条纹 | Shadow Acne | 深度采样与实际表面深度存在误差 |
| 阴影悬浮 | Peter Panning | 深度偏移过大 |
| 阴影边缘生硬 | Hard Shadow | 单次深度比较只有两种结果 |
| 远距离阴影模糊 | Perspective Aliasing 等 | 阴影纹素分配不合理 |
| 阴影闪烁 | Shadow Shimmering | 阴影采样网格随镜头变化 |
| 性能开销大 | Shadow Rendering Cost | 场景重复绘制和大量纹理采样 |
| 显存占用高 | Memory Cost | 高分辨率、多级联、多光源 |

可以先通过下面的交互演示观察这些问题。

尝试将深度偏移调到 0，再逐渐增大到 100 cm，然后切换分辨率和 PCF 过滤方式，观察地面条纹、阴影锯齿和墙脚阴影分离的变化。



这里使用简化的平行光、薄墙和地面模型，偏移量为演示场景中的世界空间距离，不对应 UE5 编辑器中的 Bias 参数数值。

---

# 三、Depth Bias（深度偏移）

**面试频率：★★★★★**

主要解决 Shadow Acne（阴影痤疮、自阴影条纹）。

## 3.1 为什么会出现 Shadow Acne？

假设现在只有一块平坦的地面，没有任何其他遮挡物。

理论上，光源直接照射地面，地面不应该出现阴影。

但是实际渲染时可能出现大量黑色条纹。

原因主要有三个。

### 原因一：阴影贴图精度有限

Shadow Map 的每个 Texel（纹素）只能记录有限精度的深度值。

例如：

| 数据 | 深度 |
|---|---:|
| 理论地面深度 | 0.500000 |
| Shadow Map 存储深度 | 0.499999 |
| 当前片元计算深度 | 0.500001 |

进行比较：

\[
0.500001>0.499999
\]

于是系统错误地认为地面被遮挡了。

### 原因二：一个阴影纹素对应多个屏幕像素

假设一个阴影纹素覆盖了一块倾斜的地面。

这个纹素只能保存一个代表性深度。

| 地面采样点 | 实际深度 | 纹素记录深度 | 判断结果 |
|---|---:|---:|---|
| A | 4.98 | 5.00 | 受光 |
| B | 4.99 | 5.00 | 受光 |
| C | 5.00 | 5.00 | 受光 |
| D | 5.01 | 5.00 | 错误阴影 |
| E | 5.02 | 5.00 | 错误阴影 |

即使深度缓冲拥有很高的数值精度，这种空间采样误差仍然存在。

### 原因三：光线与表面接近平行

当光线斜着照射地面时，相邻阴影纹素对应的深度变化会非常大。

因此以下场景特别容易出现阴影条纹：

- 傍晚太阳斜射地面。
- 山坡、屋顶等倾斜表面。
- 与光照方向接近平行的墙面。
- 低面数的曲面模型。

---

## 3.2 Depth Bias 的解决原理

在深度比较时，允许一定范围的误差。

原始判断条件：

\[
D_{current}>D_{shadow}
\]

优化之后：

\[
D_{current}>D_{shadow}+Bias
\]

代码实现：

```hlsl
// 深度偏移量
float Bias = 0.0005;

// 当前深度减去一定容差
float Visibility =
    CurrentDepth - Bias > ClosestDepth
    ? 0.0
    : 1.0;
```

例如：

| 参数 | 数值 |
|---|---:|
| 当前深度 | 0.5001 |
| 阴影贴图深度 | 0.5000 |
| Bias | 0.0005 |

计算结果：

\[
0.5001-0.0005=0.4996
\]

\[
0.4996<0.5000
\]

因此判定为受光，解决了错误的自阴影。

深度偏移既可以在生成 Shadow Map 的光栅化阶段应用，也可以在接收阴影时调整比较深度。

---

## 3.3 Depth Bias 的副作用：Peter Panning

Peter Panning（阴影悬浮）表示物体与其投影之间出现明显的间隙。

例如：

- 角色脚底与地面阴影分离。
- 石头看起来悬浮在空中。
- 墙角出现不应该存在的亮光。
- 薄物体的阴影消失。

假设真实遮挡关系如下：

| 参数 | 数值 |
|---|---:|
| 遮挡物深度 | 5.00 |
| 地面深度 | 5.03 |
| Bias | 0.05 |

比较：

\[
5.03-0.05=4.98
\]

\[
4.98<5.00
\]

地面被错误判断为受光。

因此：

| Bias 大小 | 结果 |
|---|---|
| 太小 | Shadow Acne，自阴影条纹 |
| 合适 | 正常阴影 |
| 太大 | Peter Panning，阴影悬浮 |

**Depth Bias 的本质是容忍深度误差，而过大的容差会丢失真实遮挡。**

---

# 四、Slope Scale Bias（斜率深度偏移）

**面试频率：★★★★★**

固定 Bias 无法同时适应不同倾斜程度的表面。

例如：

| 表面 | 所需 Bias |
|---|---|
| 正对光源的地面 | 较小 |
| 倾斜山坡 | 较大 |
| 接近平行于光线的墙壁 | 更大 |

因此需要根据表面的深度变化动态计算偏移量。

## 4.1 基于深度斜率计算

GPU 光栅化阶段常见的斜率偏移思想为：

\[
Bias=B_{constant}+B_{slope}\times m
\]

其中：

\[
m=\max\left(
\left|\frac{\partial z}{\partial x}\right|,
\left|\frac{\partial z}{\partial y}\right|
\right)
\]

各参数含义：

- \(B_{constant}\)：固定深度偏移。
- \(B_{slope}\)：斜率偏移系数。
- \(m\)：三角形在光源投影空间中的最大深度斜率。

斜率越大，偏移量越大。

实际图形 API 还需要根据深度格式处理常量偏移的单位，并可以通过 DepthBiasClamp 限制过大的偏移。[Microsoft Learn](https://learn.microsoft.com/windows/win32/direct3d11/d3d10-graphics-programming-guide-output-merger-stage-depth-bias?utm_source=chatgpt.com)

## 4.2 基于法线的近似实现

在 Shader 中也可以通过表面法线与光源方向的夹角估算偏移。

```hlsl
// N：表面法线
// L：从表面指向光源的单位向量

float NdotL = saturate(dot(N, L));

// 表面越倾斜，偏移量越大
float Bias = max(
    0.005 * (1.0 - NdotL),
    0.0005
);

// 阴影深度比较
float Visibility =
    CurrentDepth - Bias <= ClosestDepth
    ? 1.0
    : 0.0;
```

| N·L | 表面情况 | Bias |
|---:|---|---:|
| 1.0 | 正对光源 | 0.0005 |
| 0.8 | 轻微倾斜 | 0.0010 |
| 0.5 | 明显倾斜 | 0.0025 |
| 0.1 | 接近掠射 | 0.0045 |
| 0.0 | 光线平行表面 | 0.0050 |

这种写法属于角度相关的近似偏移，与硬件根据三角形深度导数计算的 Slope Scale Bias 存在区别。

---

# 五、Normal Bias（法线偏移）

**面试频率：★★★★**

Depth Bias 调整的是比较深度，Normal Bias 调整的是用于阴影查询的空间位置。

## 5.1 实现原理

将接收阴影的表面位置沿着几何法线方向移动一小段距离。

\[
P'=P+N\times Bias
\]

其中：

- \(P\)：原始世界坐标。
- \(N\)：表面的几何法线。
- \(P'\)：用于采样阴影的新坐标。

```hlsl
float3 ApplyNormalBias(
    float3 WorldPosition,
    float3 Normal,
    float3 LightDirection,
    float Bias)
{
    float NdotL =
        saturate(dot(Normal, LightDirection));

    // 计算夹角对应的 sin 值
    float SinTheta =
        sqrt(saturate(1.0 - NdotL * NdotL));

    // 沿法线移动阴影查询位置
    return WorldPosition
        + Normal * Bias * SinTheta;
}
```

然后使用新的坐标计算光源空间 UV 和深度。

注意，实际模型顶点和碰撞位置没有发生变化。

## 5.2 三种 Bias 对比

| 特性 | Depth Bias | Slope Scale Bias | Normal Bias |
|---|---|---|---|
| 中文 | 固定深度偏移 | 斜率深度偏移 | 法线偏移 |
| 修改内容 | 深度值 | 根据斜率修改深度 | 阴影查询位置 |
| 是否考虑表面角度 | 否 | 是 | 可以 |
| 主要优势 | 简单、便宜 | 适应倾斜表面 | 有效改善自阴影 |
| 主要缺点 | 容易悬浮 | 极端斜率可能偏移过大 | 轮廓偏移、漏光 |

实际项目中可以组合使用，并根据每级阴影纹素对应的世界空间大小进行缩放。

---

# 六、提高 Shadow Map 分辨率

**面试频率：★★★★**

## 6.1 阴影锯齿为什么产生？

假设太阳光使用一张 1024×1024 的阴影贴图，正交投影覆盖宽度为 1024 米。

那么每个阴影纹素代表的世界空间宽度为：

\[
\frac{1024m}{1024}=1m
\]

意味着在光源投影平面上，每隔 1 米才有一个深度采样点。

如果角色的武器只有 5 厘米宽，那么武器的投影很可能完全丢失。

计算公式：

\[
TexelSize=\frac{OrthographicWidth}{Resolution}
\]

| 阴影分辨率 | 覆盖宽度 | 单个纹素对应宽度 |
|---|---:|---:|
| 1024 | 100m | 9.77cm |
| 2048 | 100m | 4.88cm |
| 4096 | 100m | 2.44cm |
| 8192 | 100m | 1.22cm |
| 2048 | 20m | 0.98cm |

可以发现，缩小阴影覆盖范围同样能够有效提高阴影精度。

这也是后面 CSM 的核心思想。

## 6.2 为什么不能无限提高分辨率？

假设使用 D32 深度纹理，每个纹素占用 4 字节。

\[
Memory=Width\times Height\times4
\]

| 分辨率 | 单张阴影图显存 | 四张阴影图显存 |
|---|---:|---:|
| 512×512 | 1 MiB | 4 MiB |
| 1024×1024 | 4 MiB | 16 MiB |
| 2048×2048 | 16 MiB | 64 MiB |
| 4096×4096 | 64 MiB | 256 MiB |
| 8192×8192 | 256 MiB | 1024 MiB |

这里忽略资源对齐、压缩和附加缓冲。

当宽度和高度分别提高两倍时：

- 纹素数量变成原来的 4 倍。
- 显存需求变成原来的 4 倍。
- 潜在的光栅化和深度写入工作量显著增加。
- 实际 GPU 耗时取决于几何量、覆盖率和带宽等因素。

因此需要更加合理地分配阴影精度。

---

# 七、PCF（Percentage Closer Filtering）

**百分比渐近过滤，面试频率：★★★★★**

PCF 是最经典的阴影抗锯齿算法之一。

## 7.1 普通 Shadow Map 的问题

普通阴影深度比较只有两种结果。

```hlsl
float Visibility =
    CurrentDepth <= ShadowDepth ? 1.0 : 0.0;
```

| Visibility | 含义 |
|---:|---|
| 0 | 完全处于阴影中 |
| 1 | 完全受到光照 |

因此阴影边缘非常生硬，而且容易产生阶梯状锯齿。

## 7.2 PCF 核心原理

对当前阴影 UV 周围的多个纹素进行深度比较，然后对比较结果进行平均。

假设采用 3×3 的采样区域。

当前像素深度为 5。

Shadow Map 中的深度：

|  |  |  |
|---:|---:|---:|
| 3 | 3 | 8 |
| 3 | 8 | 8 |
| 3 | 8 | 8 |

分别判断当前像素是否受到光照。

|  |  |  |
|---:|---:|---:|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 0 | 1 | 1 |

其中：

- 0 表示遮挡。
- 1 表示受光。

最终结果：

\[
Visibility=\frac{5}{9}\approx0.556
\]

因此当前像素保留约 55.6% 的直接光照。

阴影边缘就可以产生平滑过渡。

---

## 7.3 PCF Shader 实现

```hlsl
float CalculatePCF(
    float2 UV,
    float CurrentDepth,
    float Bias,
    float2 ShadowMapSize)
{
    // 单个阴影纹素对应的 UV 偏移
    float2 TexelSize = 1.0 / ShadowMapSize;

    float Visibility = 0.0;

    // 3×3 采样
    [unroll]
    for (int x = -1; x <= 1; ++x)
    {
        [unroll]
        for (int y = -1; y <= 1; ++y)
        {
            // 计算周围纹素坐标
            float2 Offset = float2(x, y) * TexelSize;

            // 使用点采样读取深度
            float ShadowDepth =
                ShadowMap.SampleLevel(
                    PointSampler,
                    UV + Offset,
                    0
                ).r;

            // 每次采样分别进行深度比较
            Visibility +=
                CurrentDepth - Bias <= ShadowDepth
                ? 1.0
                : 0.0;
        }
    }

    // 对比较结果求平均
    return Visibility / 9.0;
}
```

这里省略了阴影图边界和图集越界处理。

## 7.4 为什么不能直接对深度值进行平均？

这是一个非常高频的面试追问。

假设当前深度为 6，周围两个深度分别为：

- 2，存在遮挡。
- 10，不存在遮挡。

如果先平均深度：

\[
\frac{2+10}{2}=6
\]

再进行比较：

\[
6\leq6
\]

得到完全受光。

但是分别比较：

\[
6>2\Rightarrow0
\]

\[
6<10\Rightarrow1
\]

最终：

\[
Visibility=\frac{0+1}{2}=0.5
\]

两种结果完全不同。

**PCF 的关键是先进行深度比较，再过滤比较结果。**

普通的纹理双线性过滤会混合原始深度值，无法直接实现正确的 PCF。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/desktop/DxTechArts/cascaded-shadow-maps?utm_source=chatgpt.com)

---

## 7.5 硬件 PCF 优化

现代 GPU 支持 Comparison Sampler（比较采样器）。

```hlsl
Texture2D<float> ShadowMap;

SamplerComparisonState ShadowSampler;

float CalculateHardwarePCF(
    float2 UV,
    float CurrentDepth,
    float Bias)
{
    return ShadowMap.SampleCmpLevelZero(
        ShadowSampler,
        UV,
        CurrentDepth - Bias
    );
}
```

当比较采样器采用线性过滤时，硬件可以对相邻纹素分别比较，再对比较结果进行双线性插值。

这样可以减少 Shader 中手动进行深度比较和过滤的指令数量。

## 7.6 PCF 性能优化

| 采样方式 | 手动点采样次数 | 特点 |
|---|---:|---|
| 单次采样 | 1 | 边缘生硬 |
| 2×2 PCF | 4 | 基础平滑 |
| 3×3 PCF | 9 | 常见质量折中 |
| 5×5 PCF | 25 | 更平滑 |
| 7×7 PCF | 49 | 成本较高 |
| 9×9 PCF | 81 | 大范围过滤成本高 |

常用优化手段：

- 使用硬件比较采样。
- 使用加权采样减少实际采样指令。
- 使用 Poisson Disk（泊松圆盘）分布采样。
- 近距离多采样，远距离少采样。
- 结合 TAA（时间抗锯齿）累积历史结果。
- 对确定完全受光或完全遮挡的区域提前结束计算。

### PCF 的缺点

PCF 使用固定过滤半径时，容易出现以下问题：

- 物体接触地面的地方也会变模糊。
- 无法自然表现遮挡物与接收面距离对半影宽度的影响。
- 过滤范围越大，越容易出现深度偏移不足的问题。
- 无法恢复阴影图中已经丢失的几何细节。

因此引出了 PCSS。

---

# 八、PCSS（Percentage Closer Soft Shadows）

**百分比渐近软阴影，面试频率：★★★★★**

PCSS 的目标是实现更加真实的软阴影。

## 8.1 真实世界中的阴影

观察现实生活中的树木阴影。

- 树根附近的阴影非常清晰。
- 树枝距离地面越高，阴影越模糊。
- 光源尺寸越大，半影越宽。

这是因为现实中的光源通常具有一定的面积。

阴影区域可以分成：

| 区域 | 英文 | 含义 |
|---|---|---|
| 本影 | Umbra | 光源完全被遮挡 |
| 半影 | Penumbra | 光源部分被遮挡 |
| 受光区 | Lit Region | 光源没有被遮挡 |

PCSS 利用遮挡物深度估计半影大小，再动态调整 PCF 的采样范围。

---

## 8.2 PCSS 三个核心步骤

```mermaid
flowchart TD
    A["当前接收阴影的像素"] --> B["第一步：Blocker Search<br/>搜索遮挡物"]
    B --> C{"是否找到遮挡物？"}
    C -->|"否"| D["完全受光"]
    C -->|"是"| E["计算遮挡物平均深度"]
    E --> F["第二步：Penumbra Estimation<br/>估算半影宽度"]
    F --> G["计算动态过滤半径"]
    G --> H["第三步：可变半径 PCF"]
    H --> I["得到最终软阴影"]
```

### 第一步：Blocker Search（遮挡物搜索）

在当前阴影纹理 UV 周围寻找比当前接收点更靠近光源的深度。

例如当前接收面深度为 10。

| 采样深度 | 是否为遮挡物 |
|---:|---|
| 3 | 是 |
| 4 | 是 |
| 5 | 是 |
| 12 | 否 |
| 15 | 否 |

遮挡物平均深度：

\[
D_{blocker}=\frac{3+4+5}{3}=4
\]

### 第二步：Penumbra Estimation（半影估算）

利用相似三角形，在面光源、遮挡物和接收面近似平行的条件下：

\[
W_{penumbra}
=
W_{light}
\frac{D_{receiver}-D_{blocker}}
{D_{blocker}}
\]

其中：

- \(W_{light}\)：光源宽度。
- \(D_{receiver}\)：接收面到光源的距离。
- \(D_{blocker}\)：遮挡物到光源的平均距离。
- \(W_{penumbra}\)：估算的半影宽度。

这是经典 PCSS 的核心公式。[developer.download.nvidia.com](https://developer.download.nvidia.com/shaderlibrary/docs/shadow_PCSS.pdf?utm_source=chatgpt.com#page=1)

例如光源宽度为 1 米，遮挡物距离光源 5 米。

| 接收面深度 | 遮挡物与接收面距离 | 半影宽度 |
|---:|---:|---:|
| 5.1m | 0.1m | 0.02m |
| 6m | 1m | 0.2m |
| 10m | 5m | 1m |
| 15m | 10m | 2m |

遮挡物距离接收面越远，阴影越柔和。

这里需要使用具有正确几何意义的线性深度。透视投影下不能直接将非线性深度缓冲值代入公式。平行光一般根据光源角直径和遮挡距离估算半影。

### 第三步：动态半径 PCF

根据半影宽度计算阴影纹理中的采样半径。

```hlsl
// PCSS 核心流程示意
float CalculatePCSS(
    float2 UV,
    float ReceiverDepth)
{
    // 1. 搜索遮挡物
    float BlockerDepth =
        FindAverageBlockerDepth(
            UV,
            ReceiverDepth
        );

    // 没有遮挡物，完全受光
    if (BlockerDepth <= 0.0)
    {
        return 1.0;
    }

    // 2. 计算半影宽度
    float PenumbraWidth =
        LightWidth *
        (ReceiverDepth - BlockerDepth)
        / max(BlockerDepth, 0.0001);

    // 3. 将世界空间半影宽度转换到 UV 采样半径
    float FilterRadius =
        ConvertPenumbraToUVRadius(
            PenumbraWidth,
            ReceiverDepth
        );

    // 4. 限制最大采样范围
    FilterRadius = min(
        FilterRadius,
        MaxFilterRadius
    );

    // 5. 执行可变半径 PCF
    return VariableRadiusPCF(
        UV,
        ReceiverDepth,
        FilterRadius
    );
}
```

上述代码是算法伪代码，具体 UV 转换和遮挡物搜索范围需要根据光源投影方式计算。

---

## 8.3 PCF 和 PCSS 的区别

| 对比 | PCF | PCSS |
|---|---|---|
| 过滤半径 | 通常固定 | 动态计算 |
| 是否搜索遮挡物 | 不需要额外搜索 | 需要 |
| 接触位置 | 可能模糊 | 更清晰 |
| 远离遮挡物的位置 | 同样的过滤范围 | 阴影逐渐柔化 |
| 光源大小影响 | 通常不直接体现 | 可以体现 |
| GPU 开销 | 较低 | 较高 |
| 实现复杂度 | 较低 | 较高 |

PCSS 本质上可以理解为：

**遮挡物搜索 + 半影宽度估算 + 动态半径 PCF。**

---

# 九、CSM（Cascaded Shadow Maps）

**级联阴影贴图，面试频率：★★★★★**

这是大型开放世界游戏中最值得重点掌握的传统阴影优化技术。

## 9.1 为什么需要 CSM？

假设现在开发一个开放世界动作游戏，太阳光需要覆盖 1000 米的场景。

使用一张 2048×2048 的 Shadow Map。

\[
TexelSize=\frac{1000}{2048}
\approx0.488m
\]

每个阴影纹素对应约 48.8 厘米。

角色的手指、武器、衣服、头发等细节很容易丢失。

但对于距离摄像机 1000 米的建筑物，48.8 厘米的精度可能已经足够。

这是因为摄像机使用透视投影。

- 近处物体占据大量屏幕像素。
- 远处物体占据少量屏幕像素。
- 普通平行光阴影图在光源投影平面上均匀分配精度。

这就产生了精度分配不合理的问题。

---

## 9.2 CSM 的核心思想

将摄像机视锥体按照距离划分成多个区域，每个区域分别生成阴影贴图。

```mermaid
flowchart TD
    A["摄像机视锥体<br/>0～500米"] --> B["Cascade 0<br/>0～10米"]
    A --> C["Cascade 1<br/>10～40米"]
    A --> D["Cascade 2<br/>40～150米"]
    A --> E["Cascade 3<br/>150～500米"]

    B --> F["近景阴影图<br/>角色、武器"]
    C --> G["中近景阴影图<br/>怪物、树木"]
    D --> H["中远景阴影图<br/>建筑、道路"]
    E --> I["远景阴影图<br/>山体、地形"]
```

每一级都可以使用 2048×2048 的阴影贴图，但覆盖范围不同。

假设各级光源正交投影宽度如下。

| 级联 | 投影覆盖宽度 | 分辨率 | 每纹素对应宽度 |
|---|---:|---:|---:|
| Cascade 0 | 20m | 2048 | 0.98cm |
| Cascade 1 | 80m | 2048 | 3.91cm |
| Cascade 2 | 300m | 2048 | 14.65cm |
| Cascade 3 | 1000m | 2048 | 48.83cm |

这样在保持远距离阴影覆盖能力的同时，大幅提高近距离阴影精度。

注意，摄像机的级联距离和实际光源正交投影宽度是不同的概念，后者还受到 FOV、宽高比和光源方向影响。

---

## 9.3 CSM 的具体实现流程

### 第一步：划分摄像机视锥体

常见的划分方式有三种。

#### ① 均匀划分 Uniform Split

\[
C_i=n+(f-n)\frac{i}{N}
\]

例如 0～400 米划分为四级：

- 0～100 米。
- 100～200 米。
- 200～300 米。
- 300～400 米。

缺点是近距离阴影仍然可能不够精细。

#### ② 对数划分 Logarithmic Split

\[
C_i=n\left(\frac{f}{n}\right)^{i/N}
\]

能够将更多精度分配到近距离区域。

其中：

- \(n\)：近裁剪面距离，必须大于 0。
- \(f\)：阴影最大覆盖距离。
- \(N\)：级联数量。
- \(i\)：当前级联索引。

#### ③ 混合划分 Practical Split

结合均匀划分与对数划分。

\[
C_i=
\lambda C_i^{log}
+
(1-\lambda)C_i^{uniform}
\]

```cpp
float CalculateCascadeSplit(
    int Index,
    int CascadeCount,
    float NearPlane,
    float FarPlane,
    float Lambda)
{
    float Ratio =
        float(Index) / CascadeCount;

    // 均匀划分
    float UniformSplit =
        NearPlane
        + (FarPlane - NearPlane) * Ratio;

    // 对数划分
    float LogSplit =
        NearPlane *
        pow(FarPlane / NearPlane, Ratio);

    // 混合两种划分结果
    return UniformSplit * (1.0f - Lambda)
         + LogSplit * Lambda;
}
```

| Lambda | 效果 |
|---:|---|
| 0 | 完全均匀划分 |
| 0.5 | 混合划分 |
| 1 | 完全对数划分 |

这是通用 CSM 的实现方法，UE5 的级联分配参数具有自己的计算方式。

---

### 第二步：计算每个视锥体分段的包围范围

对于每一级：

1. 获取分段视锥体的 8 个顶点。
2. 将这 8 个顶点转换到光源观察空间。
3. 计算光源空间下的包围盒或稳定包围球。
4. 根据包围范围构建正交投影矩阵。
5. 扩展深度范围以容纳可能投射阴影的遮挡物。

这里有一个特别重要的细节。

**摄像机看不见的物体，也可能向摄像机看得见的区域投射阴影。**

例如角色站在建筑物投下的阴影中，而建筑物位于摄像机后方。

因此不能直接将摄像机视锥剔除结果用于阴影投射物剔除。

---

### 第三步：渲染每一级 Shadow Map

```cpp
for (int Index = 0; Index < CascadeCount; ++Index)
{
    // 计算当前级联对应的摄像机视锥
    Frustum Slice =
        CalculateCameraFrustumSlice(Index);

    // 计算光源观察投影矩阵
    Matrix LightVP =
        CalculateLightViewProjection(Slice);

    // 查找可能影响当前级联的阴影投射物
    auto Casters =
        CullShadowCasters(LightVP);

    // 渲染当前级联深度贴图
    RenderShadowDepth(
        Casters,
        LightVP,
        ShadowMaps[Index]
    );
}
```

### 第四步：根据像素深度选择级联

```hlsl
// 正值的摄像机空间线性深度
int SelectCascade(float ViewDepth)
{
    if (ViewDepth < 10.0)
        return 0;

    if (ViewDepth < 40.0)
        return 1;

    if (ViewDepth < 150.0)
        return 2;

    return 3;
}
```

正常情况下，一个像素只需要采样对应的一级阴影贴图。

只有在级联过渡区域，才需要额外采样相邻级联。

---

# 十、CSM 的进一步优化

## 10.1 Cascade Blending（级联混合）

不同级联的阴影精度不同。

例如：

- 第一级阴影非常清晰。
- 第二级阴影相对模糊。

当角色从第一级移动到第二级时，可能突然看到阴影清晰度发生变化，形成明显的分界线。

解决办法是在级联之间设置重叠过渡区域。

假设第一级结束距离为 20 米，过渡区域为 18～20 米。

```hlsl
// 计算当前像素在过渡区域中的比例
float BlendFactor =
    smoothstep(18.0, 20.0, ViewDepth);

// 分别采样两个级联
float NearVisibility =
    SampleCascade(0, WorldPosition);

float FarVisibility =
    SampleCascade(1, WorldPosition);

// 混合阴影可见度
float Visibility =
    lerp(
        NearVisibility,
        FarVisibility,
        BlendFactor
    );
```

| 摄像机深度 | 第一级权重 | 第二级权重 |
|---:|---:|---:|
| 18m | 100% | 0% |
| 19m | 50% | 50% |
| 20m | 0% | 100% |

两个级联必须在过渡区域都存在有效阴影数据。通常只在过渡带中执行双级联采样，避免整个屏幕增加采样开销。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/desktop/DxTechArts/cascaded-shadow-maps?utm_source=chatgpt.com)

---

## 10.2 Stable CSM（稳定级联阴影）

**面试频率：★★★★**

### 为什么移动摄像机时阴影会闪烁？

假设摄像机移动了 0.01 米。

由于级联阴影矩阵跟随摄像机移动，Shadow Map 的投影位置也发生了变化。

即使场景中的树木、建筑和太阳完全没有移动，同一个世界空间位置也可能被采样到不同的阴影纹素。

这就出现了 Shadow Shimmering（阴影闪烁、爬动）。

### 优化一：Texel Snapping（纹素对齐）

让阴影投影中心沿着阴影纹素的整数倍移动。

假设：

- 正交投影宽度为 100 米。
- Shadow Map 分辨率为 1024。

则：

\[
TexelSize=\frac{100}{1024}
\approx0.097656m
\]

光源空间投影中心按照这个单位对齐。

```cpp
// 当前级联每个纹素对应的世界空间尺寸
float TexelSize =
    OrthoWidth / ShadowResolution;

// 光源空间中的阴影投影中心
float2 Center = LightSpaceCenter;

// 对齐到最近的阴影纹素网格
Center.x =
    round(Center.x / TexelSize) * TexelSize;

Center.y =
    round(Center.y / TexelSize) * TexelSize;
```

这样摄像机的小幅移动不会持续改变阴影采样网格。

### 优化二：固定正交投影尺寸

如果每帧都利用当前视锥体计算最紧凑的 AABB，当摄像机旋转时，包围盒尺寸就会变化。

即使做了纹素对齐，阴影仍然可能发生闪烁。

常见解决办法：

- 使用包围球包围每级视锥体。
- 根据包围球直径确定正交投影宽度。
- 在 FOV 和级联范围固定时保持投影尺寸稳定。
- 再进行 Texel Snapping。

代价是部分阴影纹素利用率下降，但换来了更好的时间稳定性。[The Witness](https://www.the-witness.net/news/2010/03/graphics-tech-shadow-maps-part-1/?utm_source=chatgpt.com)

---

## 10.3 CSM 的性能优化

CSM 最大的性能问题是同一个物体可能被多个级联重复绘制。

例如一棵体积较大的树，同时影响三个级联，那么它可能参与三次阴影深度渲染。

常见优化方法：

| 优化方案 | 原理 |
|---|---|
| 减少级联数量 | 降低重复渲染次数 |
| 缩短动态阴影距离 | 减少阴影投射物数量 |
| 远级联降低分辨率 | 降低光栅化和带宽开销 |
| 远级联使用低模 | 减少顶点数量 |
| 远级联降低更新频率 | 降低平均每帧开销 |
| 小物体阴影剔除 | 避免无意义的绘制 |
| 远距离使用距离场阴影 | 减少传统级联覆盖范围 |
| 静态阴影缓存 | 避免重复绘制静态物体 |

远级联降低更新频率时需要处理太阳移动、镜头快速运动和动态物体，否则可能出现阴影延迟。

---

# 十一、Shadow Map Cache（阴影缓存）

**面试频率：★★★★★**

## 11.1 为什么需要阴影缓存？

假设场景中存在：

- 1000 个建筑物。
- 5000 棵静止的树。
- 100 个角色。
- 10 个动态光源。

如果每一帧都重新渲染所有建筑物的阴影，将产生大量重复工作。

对于位置、轮廓和光照投影关系没有改变的物体，可以复用之前生成的阴影数据。

## 11.2 静态与动态阴影分离

```mermaid
flowchart TD
    A["所有阴影投射物"] --> B["静态物体<br/>建筑、岩石、地形"]
    A --> C["动态物体<br/>角色、怪物、移动平台"]

    B --> D{"缓存是否有效？"}
    D -->|"有效"| E["读取静态阴影缓存"]
    D -->|"失效"| F["重新生成静态阴影"]
    F --> E

    C --> G["生成动态阴影"]

    E --> H["合并静态与动态深度"]
    G --> H
    H --> I["阴影比较与过滤"]
```

在相同的光源投影和深度编码下，普通 Z 深度可以这样合并：

```hlsl
// 静态场景最近深度
float StaticDepth =
    StaticShadowMap.SampleLevel(
        PointSampler, UV, 0
    ).r;

// 动态场景最近深度
float DynamicDepth =
    DynamicShadowMap.SampleLevel(
        PointSampler, UV, 0
    ).r;

// 取距离光源最近的遮挡物
float FinalDepth =
    min(StaticDepth, DynamicDepth);
```

Reversed-Z 对应使用 `max`。

需要注意，存在 PCF 过滤时，直接对两个已经过滤完的阴影可见度取最小值，通常不等价于先逐纹素合并深度再进行过滤。

## 11.3 哪些情况会导致缓存失效？

- 光源位置发生变化。
- 光源方向发生变化。
- 投影矩阵发生变化。
- 阴影投射物发生移动。
- 骨骼动画造成模型变形。
- WPO（World Position Offset，世界位置偏移）造成顶点变化。
- 模型增加、删除或者发生影响阴影的材质变化。

### 为什么局部光源更容易进行传统阴影缓存？

固定位置的点光源和聚光灯，其阴影投影通常不依赖摄像机位置。

平行光使用 CSM 时，投影区域会跟随摄像机移动，缓存复用更加困难。

可以利用稳定投影、滚动更新和虚拟分页缓存解决部分问题。

---

# 十二、Shadow Atlas（阴影图集）

**面试频率：★★★★**

在存在大量点光源和聚光灯的场景中，如果每个光源都使用独立阴影纹理，会增加资源管理、纹理绑定和内存分配的复杂度。

Shadow Atlas 将多个光源的阴影存储到一张较大的纹理中。

例如一张 4096×4096 的阴影图集，可以划分为：

| 光源 | 分配的阴影分辨率 | 使用场景 |
|---|---:|---|
| 光源 A | 2048×2048 | 玩家附近的重要灯光 |
| 光源 B | 1024×1024 | Boss 附近灯光 |
| 光源 C | 1024×1024 | 室内聚光灯 |
| 光源 D | 512×512 | 远距离灯光 |
| 光源 E | 256×256 | 次要装饰灯光 |

采样时需要将原本的 UV 转换到图集对应区域。

```hlsl
// 当前光源阴影区域占图集的比例
float2 Scale =
    ShadowRegionSize / AtlasSize;

// 当前光源在图集中的起始位置
float2 Offset =
    ShadowRegionOrigin / AtlasSize;

// 转换为图集 UV
float2 AtlasUV =
    ShadowUV * Scale + Offset;
```

### 优点

- 集中管理阴影纹理资源。
- 减少独立纹理切换。
- 支持根据重要程度动态分配分辨率。
- 提高多光源场景中的内存利用率。

### 缺点

- 需要处理图集空间碎片。
- 需要进行动态分配与回收。
- PCF 过滤可能采样到其他光源的区域。
- 需要增加 Padding（边缘保护区域）。

Shadow Atlas 本身不会自动减少需要绘制的几何体数量，也不会自动减少阴影深度绘制次数。

---

# 十三、Shadow LOD 和阴影剔除

**面试频率：★★★★★，商业项目中非常重要。**

## 13.1 Shadow LOD（阴影细节层次）

一个角色可能由以下部分组成：

- 身体。
- 头发。
- 衣服。
- 武器。
- 装饰物。
- 飘带。
- 配件。

假设角色本体有 10 万个三角形。

如果角色占据的阴影区域已经非常小，那么没有必要使用完整的 10 万个三角形生成阴影。

可以使用简化的阴影模型。

| 角色距离 | 正常渲染模型 | 阴影模型示例 |
|---|---:|---:|
| 0～10m | 100000 面 | 50000 面 |
| 10～30m | 50000 面 | 15000 面 |
| 30～80m | 15000 面 | 3000 面 |
| 80m 以上 | 5000 面 | 简化投影或关闭 |

以上只是示例预算，需要根据实际模型轮廓和目标硬件调整。

### Shadow Proxy（阴影代理模型）

可以专门制作一个低面数模型用于投射阴影。

例如：

- 完整角色模型负责摄像机渲染。
- 简化角色模型负责 Shadow Depth Pass。
- 代理模型保留身体、头部和主要武器轮廓。
- 移除不影响阴影轮廓的内部结构和细小装饰。

优点是减少顶点处理、蒙皮计算和阴影绘制成本。

对于主角和 Boss，需要避免代理模型与实际动画轮廓明显不一致。

---

## 13.2 小物体阴影剔除

如果一个物体投影到阴影贴图后连一个纹素都不到，那么它产生的阴影通常非常不稳定。

可以根据：

- 物体包围盒大小。
- 距离摄像机的距离。
- 阴影纹素覆盖范围。
- 物体投影到屏幕上的尺寸。
- 物体的重要程度。

决定是否保留阴影。

```cpp
// 简化的阴影投射物剔除逻辑
bool ShouldCastShadow(
    float ProjectedDiameter,
    float ShadowTexelSize,
    bool bImportantObject)
{
    // 玩家、Boss 等重要物体优先保留
    if (bImportantObject)
    {
        return true;
    }

    // 投影尺寸小于一个阴影纹素
    if (ProjectedDiameter < ShadowTexelSize)
    {
        return false;
    }

    return true;
}
```

实际项目还应使用淡出和滞回机制，避免物体在阈值附近反复开启、关闭阴影。

---

## 13.3 为什么植被阴影特别消耗性能？

开放世界游戏中，植被通常是阴影性能优化的重点。

主要原因：

### ① 数量非常多

一片森林可能包含大量树木、灌木和草地实例。

### ② Masked 材质需要透明度测试

普通不透明模型生成阴影时，通常可以使用非常简单的深度绘制流程。

树叶常使用 Masked（遮罩）材质，需要额外采样透明度纹理。

```hlsl
float Alpha = LeafTexture.Sample(
    TextureSampler,
    UV
).a;

// 丢弃透明部分
clip(Alpha - 0.5);
```

这会增加纹理采样和片元处理成本。

### ③ WPO 风吹动画

树叶和草地经常使用 WPO 实现风吹效果。

这会：

- 增加顶点计算成本。
- 让阴影轮廓持续变化。
- 导致阴影缓存不断失效。

### 常见优化方案

| 物体 | 近距离 | 中距离 | 远距离 |
|---|---|---|---|
| 树木 | 完整动态阴影 | 简化阴影模型 | 距离场或缓存阴影 |
| 灌木 | 动态阴影 | 降低阴影精度 | 关闭实时投影 |
| 草地 | 局部动态或接触阴影 | 简化阴影 | 关闭 |
| 风吹动画 | 正常 WPO | 降低幅度或频率 | 禁用 WPO |

---

# 十四、Contact Shadow（接触阴影）

**面试频率：★★★★**

Contact Shadow 主要用于补充 Shadow Map 难以表现的细小阴影。

例如：

- 角色脚底与地面接触。
- 武器贴近角色身体。
- 石头与地面的接缝。
- 衣服与皮肤之间的细节。
- 草地和小型装饰物。

## 14.1 实现原理

常见实现采用 Screen Space Ray Marching（屏幕空间光线步进）。

```mermaid
flowchart TD
    A["当前屏幕像素"] --> B["从深度缓冲重建位置"]
    B --> C["沿着指向光源的方向步进"]
    C --> D["将采样位置投影回屏幕"]
    D --> E["读取 Scene Depth"]
    E --> F{"是否发现遮挡物？"}
    F -->|"是"| G["产生接触阴影"]
    F -->|"否"| H{"超过最大步进距离？"}
    H -->|"否"| C
    H -->|"是"| I["没有检测到遮挡"]
```

### 优点

- 可以补充细小几何阴影。
- 不需要为这些细节额外生成高分辨率 Shadow Map。
- 对角色脚底的接触感提升明显。

### 缺点

- 无法可靠检测屏幕外的遮挡物。
- 深度缓冲通常只记录摄像机可见的第一层表面。
- 容易出现屏幕边缘消失、穿透和噪点。
- 步进距离和步进次数越大，计算开销越高。

Contact Shadow 通常作为主阴影系统的补充。

---

# 十五、Distance Field Shadow（距离场阴影）

**面试频率：★★★★**

距离场阴影常用于降低远距离动态阴影的开销，并生成柔和的阴影。

## 15.1 什么是 SDF？

SDF（Signed Distance Field，有符号距离场）记录空间中某个位置到物体表面的最近距离。

常见约定：

| SDF 数值 | 含义 |
|---:|---|
| 大于 0 | 位于物体外部 |
| 等于 0 | 位于物体表面 |
| 小于 0 | 位于物体内部 |

## 15.2 如何利用距离场判断阴影？

从接收点向光源方向进行距离场追踪。

```hlsl
float TraceDistanceFieldShadow(
    float3 Origin,
    float3 LightDir,
    float MaxDistance)
{
    // 起点稍微偏移，避免立即命中自身
    float Travel = 0.01;

    for (int i = 0; i < 64; ++i)
    {
        float3 Position =
            Origin + LightDir * Travel;

        // 查询当前位置到最近表面的距离
        float Distance = SampleSDF(Position);

        // 命中遮挡物
        if (Distance < 0.001)
        {
            return 0.0;
        }

        // 利用距离场进行自适应步进
        Travel += Distance;

        // 到达最大检测距离
        if (Travel >= MaxDistance)
        {
            return 1.0;
        }
    }

    // 简化示例中的追踪预算耗尽处理
    return 1.0;
}
```

这种根据最近表面距离决定步长的方法叫作 Sphere Tracing（球体追踪）。

进一步根据光线路径与物体之间的最小相对距离，可以估算软阴影。

## 15.3 为什么适合远距离场景？

传统 CSM 需要从光源角度重新绘制大量远距离几何体。

距离场阴影可以利用已有的距离场数据进行遮挡查询，避免重新绘制对应的全部高精度模型。

常见组合：

| 距离 | 阴影方案 |
|---|---|
| 近距离 | 高精度 CSM |
| 中距离 | 低精度 CSM |
| 远距离 | Distance Field Shadow |
| 超远距离 | 烘焙阴影或淡出 |

距离场也存在限制，例如薄物体精度不足、距离场显存开销，以及普通 Mesh Distance Field 难以准确表示实时骨骼变形。

---

# 十六、VSM（Variance Shadow Maps）方差阴影贴图

这里要特别注意，图形学和 UE5 中经常出现两种都叫 VSM 的技术。

| 缩写 | 英文 | 中文 |
|---|---|---|
| VSM | Variance Shadow Maps | 方差阴影贴图 |
| VSM | Virtual Shadow Maps | 虚拟阴影贴图 |

两者的实现原理完全不同。

## 16.1 方差阴影贴图原理

普通 Shadow Map 存储深度：

\[
D
\]

Variance Shadow Maps 存储两个统计量：

\[
M_1=E[D]
\]

\[
M_2=E[D^2]
\]

生成纹理时可以写入：

```hlsl
float2 StoreMoments(float Depth)
{
    return float2(
        Depth,
        Depth * Depth
    );
}
```

经过纹理过滤得到深度的一阶矩和二阶矩。

方差为：

\[
\sigma^2=M_2-M_1^2
\]

再使用单侧切比雪夫不等式估算可见度上界。

当接收深度 \(t>\mu\) 时：

\[
P(D\ge t)
\le
\frac{\sigma^2}
{\sigma^2+(t-\mu)^2}
\]

```hlsl
float CalculateVarianceShadow(
    float2 Moments,
    float CurrentDepth)
{
    // 深度均值
    float Mean = Moments.x;

    if (CurrentDepth <= Mean)
    {
        return 1.0;
    }

    // 深度方差
    float Variance =
        Moments.y - Mean * Mean;

    // 避免数值精度问题
    Variance = max(Variance, 0.00002);

    float Difference =
        CurrentDepth - Mean;

    // 估算可见度上界
    return Variance /
        (Variance + Difference * Difference);
}
```

### 优点

由于存储的是统计矩，可以使用：

- 双线性过滤。
- 高斯模糊。
- Mipmap。
- 预过滤技术。

适合较大范围的阴影过滤。

### 缺点：Light Bleeding（漏光）

当采样区域内存在深度差异很大的遮挡物时，方差会变大，估算出来的可见度可能高于实际值。

原本应该完全处于阴影中的区域就会出现漏光。

这是方差阴影贴图的典型问题。[NVIDIA Developer](https://developer.nvidia.com/gpugems/gpugems3/part-ii-light-and-shadows/chapter-8-summed-area-variance-shadow-maps?utm_source=chatgpt.com)

---

# 十七、UE5 Virtual Shadow Maps（虚拟阴影贴图）

**面试频率：★★★★★，UE5 重点。**

UE5 的 Virtual Shadow Maps 主要解决大型场景、高精度几何体和高分辨率动态阴影的资源分配问题。

## 17.1 为什么传统 Shadow Map 不适合无限提高分辨率？

假设需要一张：

\[
16384\times16384
\]

的 D32 Shadow Map。

需要的显存为：

\[
16384^2\times4=1GiB
\]

如果多个光源都使用这样的阴影贴图，显存开销会非常大。

而且当前摄像机可能只看到了其中很小的一部分区域。

UE5 Virtual Shadow Maps 的解决思路与虚拟纹理类似。

**将超高分辨率的逻辑阴影纹理划分成很多小页面，只为当前需要的页面分配物理存储并更新内容。**

---

## 17.2 虚拟分页机制

Epic 官方文档描述的实现中，单张虚拟阴影图的虚拟分辨率为 16384×16384，每个 Page（页面）为 128×128。平行光进一步使用多级 Clipmap 扩展覆盖范围。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

计算：

\[
\frac{16384}{128}=128
\]

单个最高分辨率层级可以划分为：

\[
128\times128=16384
\]

个虚拟页面。

```mermaid
flowchart TD
    A["摄像机深度缓冲<br/>Scene Depth"] --> B["分析可见像素需要的阴影区域"]
    B --> C["标记所需虚拟页面"]
    C --> D{"页面是否已经缓存？"}

    D -->|"未缓存"| E["分配物理页面"]
    D -->|"已缓存"| F{"缓存是否失效？"}

    F -->|"失效"| G["重新绘制对应页面"]
    F -->|"有效"| H["直接复用页面"]
    E --> G

    G --> I["物理阴影页面池"]
    H --> I

    I --> J["通过页表查询阴影深度"]
    J --> K["阴影投影与软阴影计算"]
```

假设某一帧只需要其中 1000 个页面，按每纹素 4 字节粗略计算：

\[
1000\times128\times128\times4
=62.5MiB
\]

这只是说明按需分页的理论数据量，不代表 UE5 实际分配的页面池大小。实际实现还包含页表、多层级、缓存和其他资源。

---

## 17.3 Clipmap（多层嵌套覆盖）

平行光需要覆盖非常大的开放世界。

UE5 Virtual Shadow Maps 使用 Clipmap 管理不同范围的阴影精度。

其思想可以理解为以摄像机附近为中心，建立一系列覆盖范围逐级扩大的阴影层级。

| 层级示例 | 覆盖范围 | 阴影精度 |
|---|---:|---|
| Level 0 | 近距离区域 | 极高 |
| Level 1 | 扩大 2 倍 | 高 |
| Level 2 | 扩大 4 倍 | 中高 |
| Level 3 | 扩大 8 倍 | 中 |
| Level 4 | 扩大 16 倍 | 较低 |

它与传统 CSM 都具有近处分配更多精度的思想，但空间组织和页面管理方式存在差异。

| 对比 | 传统 CSM | Virtual Shadow Maps |
|---|---|---|
| 精度分配 | 摄像机视锥分段 | Clipmap、Mip 和按需页面 |
| 纹理管理 | 多级阴影贴图 | 虚拟地址与物理页面池 |
| 更新方式 | 通常按级联更新 | 按页面更新和缓存 |
| 高精度几何 | 成本较高 | 更适合配合 Nanite |
| 静态复用 | 需要额外缓存设计 | 内置页面缓存机制 |
| 动态场景 | 重复绘制较多 | 受页面失效范围影响 |

**UE5 项目启用 Virtual Shadow Maps 后，平行光不再使用传统 CSM 进行级联渲染。** [Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/shadowing-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 17.4 SMRT（Shadow Map Ray Tracing）

UE5 Virtual Shadow Maps 使用 SMRT 实现具有半影变化的软阴影。

SMRT 全称为 Shadow Map Ray Tracing（阴影贴图光线追踪）。

其基本流程：

1. 从需要计算阴影的表面位置出发。
2. 根据光源面积或角度生成多条采样光线。
3. 沿光线在虚拟阴影贴图中进行多次深度查询。
4. 统计被遮挡和未被遮挡的光线比例。
5. 得到具有软硬变化的阴影效果。

它使用阴影贴图中的深度信息进行追踪，因此具有单层深度表示带来的局限性。

| 对比 | PCF | PCSS | SMRT |
|---|---|---|---|
| 主要方法 | 邻域深度比较 | 估算半影后过滤 | 阴影图中进行光线采样 |
| 半影变化 | 通常固定 | 支持 | 支持 |
| 接触硬化 | 较弱 | 支持 | 支持 |
| 光源尺寸影响 | 需要额外设计 | 支持 | 支持 |
| 主要开销 | 纹理采样 | 搜索和过滤 | 光线数量与步进采样 |

UE5 中可以通过以下参数影响软阴影：

- Directional Light 的 Source Angle（光源角度）。
- Point Light 和 Spot Light 的 Source Radius（光源半径）。
- SMRT Ray Count（光线数量）。
- SMRT Samples Per Ray（每条光线采样次数）。

光线数量越少，半影区域越容易出现噪点。每条光线的采样次数越少，可表现的软阴影范围也会受到限制。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

---

# 十八、UE5 Virtual Shadow Maps 性能优化实战

这是 UE5 游戏客户端开发中非常值得重点掌握的一部分。

## 18.1 首先区分两类阴影开销

UE5 的虚拟阴影性能主要可以分为两个部分。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

| GPU 阶段 | 中文含义 | 主要开销 |
|---|---|---|
| Shadow Depths | 阴影深度生成 | 几何绘制、页面更新、蒙皮、WPO |
| Shadow Projection | 阴影投影计算 | 屏幕像素、光源数量、SMRT 采样 |

两者的优化方向明显不同。

### Shadow Depths 耗时过高

优先排查：

- 阴影投射物数量是否过多。
- 是否存在大量植被。
- WPO 是否导致页面持续失效。
- 非 Nanite 几何体是否过多。
- 骨骼模型是否过于复杂。
- 光源是否持续移动或旋转。
- 模型包围盒是否过大。

### Shadow Projection 耗时过高

优先排查：

- 多个投影光源是否覆盖了相同的屏幕区域。
- 阴影光源影响半径是否过大。
- 软阴影光线数量是否过高。
- 每条光线的采样次数是否过高。
- 屏幕渲染分辨率是否过高。

例如 Shadow Depths 耗时 5ms，而 Shadow Projection 只有 0.5ms，那么优先降低 SMRT 采样次数通常无法解决主要瓶颈。

---

## 18.2 常用 UE5 调试命令

以下根据 Epic UE5 官方文档整理，具体控制台变量在不同 UE5 小版本中可能有所变化。

```ini
; 查看 GPU 各阶段开销
stat gpu

; GPU 性能分析
ProfileGPU

; 开启虚拟阴影页面统计
r.Shadow.Virtual.Stats 1

; 查看阴影缓存页面
r.Shadow.Virtual.Visualize cache

; 查看阴影层级
r.Shadow.Virtual.Visualize mip

; 查看虚拟页面
r.Shadow.Virtual.Visualize vpage

; 查看最终阴影遮罩
r.Shadow.Virtual.Visualize mask
```

可视化命令需要配合编辑器中的 Virtual Shadow Map Visualization 视图使用。

### 重点关注页面缓存颜色

| 颜色 | 含义 |
|---|---|
| 绿色 | 已缓存页面，可以复用 |
| 红色 | 新页面或已经失效、需要重新渲染的页面 |
| 蓝色 | 静态页面已缓存，动态部分需要更新 |

当摄像机保持静止时，如果大量区域仍然持续显示红色，就需要重点检查动态几何、WPO 和光源变化。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

---

## 18.3 优化阴影分辨率

```ini
; 平行光虚拟阴影分辨率偏移
r.Shadow.Virtual.ResolutionLodBiasDirectional 0

; 局部光源虚拟阴影分辨率偏移
r.Shadow.Virtual.ResolutionLodBiasLocal 0
```

以平行光参数为例：

| Bias 相对变化 | 线性分辨率变化 |
|---:|---|
| -2 | 提高到约 4 倍 |
| -1 | 提高到约 2 倍 |
| 0 | 保持基准 |
| +1 | 降低到约一半 |

负值通常提高阴影精度，同时增加页面需求和渲染压力。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

不建议在没有性能分析的情况下直接大幅降低这个参数。

---

## 18.4 优化软阴影采样次数

```ini
; 平行光每像素使用的 SMRT 光线数量
r.Shadow.Virtual.SMRT.RayCountDirectional 4

; 平行光每条光线采样次数
r.Shadow.Virtual.SMRT.SamplesPerRayDirectional 4

; 局部光源光线数量
r.Shadow.Virtual.SMRT.RayCountLocal 4

; 局部光源每条光线采样次数
r.Shadow.Virtual.SMRT.SamplesPerRayLocal 4
```

理论采样工作量可以粗略估算为：

\[
Cost\propto RayCount\times SamplesPerRay
\]

| 光线数量 | 每条光线采样次数 | 理论采样预算 |
|---:|---:|---:|
| 8 | 8 | 64 |
| 8 | 4 | 32 |
| 4 | 4 | 16 |
| 2 | 4 | 8 |

实际 GPU 耗时还会受到自适应采样、提前退出和缓存命中率影响。

如果只想测试软阴影的性能占比，可以临时关闭 SMRT。

```ini
r.Shadow.Virtual.SMRT.RayCountDirectional 0
r.Shadow.Virtual.SMRT.RayCountLocal 0
```

此时会退回单次采样硬阴影，适合进行性能对比测试。

---

## 18.5 优化 WPO 导致的缓存失效

这是开放世界植被场景中经常遇到的问题。

假设一片草原有大量草地实例，而且全部使用风吹动画。

即使玩家站在原地不动，草地仍在移动，导致阴影页面持续失效。

优化方式：

- 使用 `World Position Offset Disable Distance` 在远处关闭 WPO。
- 利用模型 LOD 切换到不包含 WPO 的材质。
- 远距离植被关闭动态投影。
- 合理控制模型 Bounds（包围盒）。
- 对确实不会改变阴影轮廓的对象调整 Shadow Cache Invalidation Behavior。

UE5 文档也建议通过远距离禁用变形、调整材质和控制缓存失效来减少重复绘制。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

不要将真实持续变化的物体直接标记为永不失效，否则会出现阴影残留或阴影与模型不同步。

---

## 18.6 UE5 中 Bias 参数需要注意什么？

传统 Shadow Maps 可以在光源组件中调整：

- Shadow Bias。
- Shadow Slope Bias。
- Shadow Filter Sharpen。

而 Virtual Shadow Maps 使用自己的偏移机制。

例如：

```ini
r.Shadow.Virtual.NormalBias 0.5
```

当低面数角色或者曲面出现不正常的阴影分界时，优先检查模型几何密度、法线与表面轮廓，再考虑调整全局 Normal Bias。

传统光源组件上的 Shadow Bias、Shadow Slope Bias 不会直接影响 Virtual Shadow Maps。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

---

# 十九、鸣潮类开放世界动作游戏如何设计阴影优化方案？

以下是一套面向类似项目的工程设计示例，不代表《鸣潮》实际使用的内部实现。

## 19.1 按物体重要程度划分

| 物体 | 阴影优先级 | 优化方案 |
|---|---|---|
| 玩家角色 | 最高 | 高精度动态阴影、接触阴影 |
| Boss | 最高 | 高精度骨骼阴影、主要轮廓保留 |
| 近距离怪物 | 高 | 动态阴影、Shadow LOD |
| 远距离怪物 | 中低 | 简化投影、低模代理 |
| 建筑 | 高 | 缓存阴影、Nanite 或距离场 |
| 山体 | 中 | 远距离阴影、距离场 |
| 树木 | 中高 | 分距离 LOD、限制 WPO |
| 草地 | 低 | 近景接触阴影、远景关闭 |
| 技能特效 | 按需 | 大部分关闭动态投影 |
| 装饰物 | 低 | 小物体阴影剔除 |

## 19.2 不同平台使用不同方案

| 技术 | 高端 PC | 中端 PC | 移动端 |
|---|---|---|---|
| 主方向光 | VSM | VSM 或 CSM | CSM |
| 软阴影 | SMRT | 降低采样的 SMRT 或 PCF | 小范围 PCF |
| 远距离阴影 | Clipmap、距离场 | 距离场、简化级联 | 烘焙或淡出 |
| 角色阴影 | 高精度动态阴影 | 动态 Shadow LOD | 简化实时阴影或投影 |
| 草地阴影 | 局部动态阴影 | 限制距离 | 大量关闭 |
| 技能灯光 | 选择性投影 | 限制数量 | 通常关闭投影 |
| 接触阴影 | 按需开启 | 限制范围 | 根据 GPU 能力决定 |

## 19.3 战斗场景中的特殊优化

例如 Boss 战突然释放大量技能。

场景中同时出现：

- 玩家技能光源。
- Boss 技能光源。
- 爆炸光源。
- 多个召唤物。
- 大量粒子特效。
- 动态武器和飘带。

如果每个技能都创建一个开启实时阴影的点光源，性能可能迅速下降。

因为一个传统点光源通常需要覆盖六个方向的阴影深度。

假设同时出现 10 个这样的点光源，就可能涉及 60 个方向的阴影视图，具体绘制次数还取决于引擎的批处理和渲染实现。

商业项目中可以设计动态阴影光源预算。

```cpp
// 简化的光源重要度计算示意
float CalculateLightImportance(
    float Intensity,
    float ScreenCoverage,
    float Distance,
    float GameplayWeight)
{
    return Intensity
        * ScreenCoverage
        * GameplayWeight
        / (1.0f + Distance * Distance);
}
```

然后：

1. 根据距离、屏幕覆盖率和玩法重要度排序。
2. 保留最重要的若干个实时阴影光源。
3. 其他技能光源只提供光照，不产生实时阴影。
4. 对切换设置滞回和淡入淡出，避免阴影闪烁。
5. 对纯视觉效果使用 Emissive（自发光）、Bloom（泛光）等方式补充表现。

---

# 二十、Shadow Map 高频面试题及答案

## 1. Shadow Map 有哪些常见的优化方案？

可以分成五类回答。

- **精度优化**：提高分辨率、缩小投影范围、CSM、虚拟分页。
- **质量优化**：Depth Bias、Slope Scale Bias、Normal Bias、PCF、PCSS。
- **稳定性优化**：Texel Snapping、固定投影尺寸、级联混合。
- **渲染优化**：阴影缓存、阴影 LOD、投射物剔除、降低更新频率。
- **替代与补充方案**：接触阴影、距离场阴影、烘焙阴影、简化投影。

---

## 2. 为什么 Shadow Map 会出现锯齿？

Shadow Map 的分辨率有限，一个阴影纹素可能对应多个屏幕像素。

如果这些屏幕像素读取相同的阴影深度，阴影轮廓就会呈现阶梯状。

解决方法：

- 提高阴影分辨率。
- 缩小阴影投影范围。
- 使用 CSM。
- 使用 PCF、PCSS。
- 使用 Virtual Shadow Maps。

---

## 3. Shadow Acne 和 Peter Panning 有什么区别？

Shadow Acne 是由于深度精度和离散采样误差，使物体错误地遮挡自身。

Peter Panning 是由于 Bias 过大，真实遮挡被错误忽略，导致阴影与物体分离。

调整 Bias 时需要在二者之间取得平衡。

---

## 4. 为什么不能只使用固定 Bias？

不同表面的倾斜程度不同，同一纹素覆盖范围内的深度变化量也不同。

固定 Bias 过小会导致倾斜表面出现条纹，过大会导致其他表面出现阴影悬浮。

因此通常结合斜率偏移、法线偏移和纹素尺寸动态调整。

---

## 5. PCF 为什么要先比较深度再平均？

因为阴影测试是一个非线性判断过程。

深度的平均值不能代表遮挡比例。

PCF 通过多次独立深度比较，计算受光样本所占比例，得到连续的阴影可见度。

---

## 6. PCSS 为什么能够实现近硬远软？

PCSS 首先搜索遮挡物，计算遮挡物平均深度，再根据光源大小和遮挡物与接收面之间的距离估算半影宽度。

遮挡物距离接收面越近，过滤半径越小。

遮挡物距离接收面越远，过滤半径越大。

最终通过动态半径 PCF 实现软阴影。

---

## 7. CSM 为什么可以提高阴影清晰度？

CSM 将摄像机视锥体划分为多个距离区间，每个区间独立生成阴影贴图。

近距离级联覆盖范围较小，因此相同分辨率下，每个阴影纹素对应的世界空间范围更小，能够保留更多细节。

代价是额外的阴影纹理和重复几何绘制。

---

## 8. 为什么摄像机移动时阴影会闪烁？

因为摄像机移动会改变阴影投影矩阵，导致世界空间中的静态表面相对于阴影纹素网格不断发生变化。

解决方法：

- 使用 Texel Snapping。
- 固定级联正交投影尺寸。
- 使用稳定包围球。
- 设置合理的级联过渡区域。
- 配合时间抗锯齿降低剩余的时间噪声。

---

## 9. 摄像机看不到的物体，可以直接剔除它的阴影吗？

不能直接剔除。

摄像机视锥体之外的物体仍然可能向摄像机可见区域投射阴影。

需要根据接收阴影的区域和光源方向构建潜在投射物范围，再进行阴影专用剔除。

---

## 10. 为什么点光源阴影通常比聚光灯阴影更贵？

聚光灯只需要覆盖一个锥形区域，通常使用一张透视阴影贴图。

点光源需要覆盖周围所有方向，传统实现通常使用 Cubemap 的六个面。

因此可能需要更多几何绘制、阴影存储和场景剔除工作。

实际成本并不一定严格等于聚光灯的 6 倍。

---

## 11. UE5 的 Virtual Shadow Maps 为什么性能有时反而很差？

因为它的性能高度依赖页面需求量和缓存复用率。

以下情况会造成较大的性能压力：

- 大量 WPO 植被。
- 持续移动的太阳光。
- 大量动态角色。
- 大量非 Nanite 几何体。
- 过大的模型 Bounds。
- 多个高分辨率投影光源。
- 过高的 SMRT 采样数量。

应该分别分析 Shadow Depths 和 Shadow Projection，确定真正的瓶颈。

---

## 12. 如果让你优化一个大型开放世界游戏的阴影，你会怎么做？

面试时可以这样回答：

> 我会先通过 GPU Profiler 分析阴影深度生成和阴影投影两个阶段的耗时。
>
> 如果阴影深度生成开销较高，我会检查阴影投射物数量、植被、骨骼模型、Shadow LOD、缓存命中率以及动态光源数量。
>
> 如果阴影投影开销较高，我会优化光源覆盖范围、PCF 或 SMRT 采样数量，以及同时影响单个像素的阴影光源数量。
>
> 对大型场景，使用 CSM 或 Virtual Shadow Maps 分配近远距离阴影精度。近距离保留角色和 Boss 的高质量阴影，远距离使用简化模型、距离场阴影、缓存或者烘焙阴影。
>
> 最后在目标设备上通过固定镜头路径和典型战斗场景进行性能对比，检查 GPU 耗时、显存占用、阴影稳定性和画质损失。

---

# 二十一、最终总结

可以将整个 Shadow Map 优化体系记成下面这张表。

| 遇到的问题 | 优先考虑的解决方案 |
|---|---|
| 地面出现黑色条纹 | Depth Bias |
| 倾斜表面出现条纹 | Slope Scale Bias |
| 曲面自阴影异常 | Normal Bias、改善模型几何 |
| 阴影与脚底分离 | 减小 Bias、接触阴影 |
| 阴影边缘锯齿 | PCF |
| 阴影缺少自然软硬变化 | PCSS、SMRT |
| 大场景近处阴影模糊 | CSM、Virtual Shadow Maps |
| 摄像机移动阴影闪烁 | Stable CSM、Texel Snapping |
| 级联之间出现分界线 | Cascade Blending |
| 阴影重复渲染开销大 | Shadow Cache |
| 多光源显存管理复杂 | Shadow Atlas |
| 阴影模型面数太高 | Shadow LOD、Shadow Proxy |
| 远距离阴影成本太高 | Distance Field Shadow |
| 细小物体阴影缺失 | Contact Shadow |
| UE5 虚拟阴影页面频繁失效 | 优化 WPO、Bounds、动态几何 |
| UE5 软阴影计算太贵 | 降低 SMRT 采样预算 |

**如果是准备 UE5 游戏客户端中高级岗位面试，最应该掌握的六个知识点是 Depth Bias、PCF、PCSS、CSM、Shadow Cache 和 UE5 Virtual Shadow Maps。**

其中 PCF、PCSS、CSM 要能够讲清楚底层数学原理，Virtual Shadow Maps 和 Shadow Cache 则要能够结合实际项目分析性能瓶颈。
