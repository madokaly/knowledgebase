# UE5 Shader 性能优化详解

以《鸣潮》这类开放世界、二次元、实时动作游戏为背景，从 **GPU 底层执行原理、Shader 代码优化、UE5 材质优化、角色渲染、战斗特效、移动端优化、性能分析工具以及高频面试题**几个方面进行讲解。

重点关注中高级 UE5 游戏客户端开发岗位经常涉及的知识点。

---

# 一、Shader 性能优化知识体系

| 优化方向 | 核心知识点 | 面试重要程度 |
|---|---|---|
| Shader 指令优化 | 减少数学运算、复杂函数 | ★★★★★ |
| 纹理采样优化 | Texture Sample、MipMap、通道合并 | ★★★★★ |
| Overdraw 优化 | 重复绘制、半透明、粒子特效 | ★★★★★ |
| Shader 分支优化 | 动态分支、静态分支、分支发散 | ★★★★★ |
| 顶点着色器优化 | VS、顶点计算、WPO | ★★★★★ |
| 像素着色器优化 | PS、逐像素计算、插值 | ★★★★★ |
| Early-Z 优化 | 提前深度测试、深度预通过 | ★★★★★ |
| Shader 变体优化 | Shader Permutation、静态开关 | ★★★★★ |
| 材质实例优化 | MI、MID、参数共享 | ★★★★★ |
| 移动端优化 | FP16、带宽、发热 | ★★★★★ |
| Shader 编译优化 | DDC、PSO、预编译 | ★★★★★ |
| GPU 并行优化 | Warp、Wave、寄存器、Occupancy | ★★★★ |
| 后处理优化 | 降采样、模糊、多 Pass | ★★★★ |
| Compute Shader 优化 | 线程组、共享内存 | ★★★★ |
| 性能分析 | Unreal Insights、RenderDoc、GPU Profiler | ★★★★★ |

---

# 二、Shader 为什么会产生性能开销？

## 2.1 GPU 渲染流水线

先回顾 GPU 实时渲染流程。

```mermaid
flowchart TD
    A["CPU 提交绘制命令 Draw Call"] --> B["输入装配 IA"]
    B --> C["Vertex Shader 顶点着色器"]
    C --> D["图元装配与裁剪"]
    D --> E["Rasterization 光栅化"]
    E --> F["Early-Z 提前深度测试"]
    F --> G["Pixel Shader 像素着色器"]
    G --> H["后续深度与模板测试"]
    H --> I["Blending 颜色混合"]
    I --> J["Render Target 渲染目标"]
```

这是简化后的传统光栅化流程，实际深度测试执行位置取决于 Shader 和硬件。

其中开发过程中主要关注三个 Shader。

| Shader | 中文名称 | 执行对象 | 常见功能 |
|---|---|---|---|
| VS | Vertex Shader，顶点着色器 | 顶点 | 坐标变换、顶点动画、风摆 |
| PS | Pixel Shader，像素着色器 | 片元 | 纹理采样、材质计算、光照 |
| CS | Compute Shader，计算着色器 | 计算线程 | 粒子模拟、后处理、GPU 剔除 |

在 UE5 的延迟渲染管线中，Base Pass 的像素着色器主要负责计算材质属性并写入 GBuffer，许多直接光照计算会在后续光照阶段完成。

---

## 2.2 Shader 性能开销的本质

可以使用一个简化模型理解。

\[
总工作量 \approx Shader执行次数 \times 单次执行成本
\]

进一步拆分：

\[
W \approx N_{VS}C_{VS}+N_{PS}C_{PS}+N_{CS}C_{CS}
\]

其中：

- \(N_{VS}\) 表示顶点着色器执行次数。
- \(N_{PS}\) 表示像素着色器执行次数。
- \(N_{CS}\) 表示计算着色器执行次数。
- \(C\) 表示每次执行的平均工作量。

实际 GPU 耗时还受到并行度、缓存命中率、显存带宽、硬件吞吐量等因素影响，不能直接使用这个公式计算毫秒数。

### 举个例子

假设一个游戏运行在 1920 × 1080 分辨率下。

\[
1920\times1080=2,073,600
\]

约 207 万个屏幕像素。

假设每个像素平均执行 200 条 Shader 指令，每个位置着色一次。

\[
2073600\times200=414720000
\]

每帧约 4.15 亿次标量化前的指令工作量估算。

如果存在平均 4 层重复着色：

\[
2073600\times200\times4
=1658880000
\]

每帧约 16.59 亿。

假设目标是 60 FPS：

\[
1658880000\times60
\approx995.3亿
\]

这只是工作量示意，GPU 实际会以并行线程组执行指令。

从中可以看出，Shader 优化主要有三个方向。

1. **减少 Shader 的执行次数。**
2. **降低 Shader 单次执行的成本。**
3. **提高 GPU 并行执行与数据访问效率。**

很多时候，第一个方向带来的收益最大。

---

## 2.3 为什么像素着色器通常比顶点着色器更值得优化？

假设一个角色有 5 万个顶点，近距离占据屏幕的 50%。

| 项目 | 数量 |
|---|---:|
| 模型顶点数量 | 50,000 |
| 屏幕像素数量 | 2,073,600 |
| 角色覆盖像素 | 1,036,800 |
| 顶点着色器执行次数估算 | 50,000 |
| 像素着色器执行次数估算 | 1,036,800 |

两者相差约 20 倍。

假设有一个需要执行 10 条指令的计算。

放在顶点着色器：

\[
50000\times10=500000
\]

放在像素着色器：

\[
1036800\times10=10368000
\]

因此，在视觉效果允许的情况下，可以考虑将部分逐像素计算移动到顶点阶段。

但对于远处的高精度模型、小三角形密集场景，顶点处理也可能成为主要瓶颈。

---

# 三、Shader 数学运算优化（★★★★★）

这是最基础的 Shader 代码优化。

## 3.1 常见数学函数的性能开销

| 运算 | 中文解释 | 通常的相对成本 |
|---|---|---|
| `+`、`-` | 加减法 | 低 |
| `*` | 乘法 | 低 |
| `mad`、`fma` | 乘加运算 | 低 |
| `min/max` | 最小值、最大值 | 低 |
| `saturate` | 限制在 0～1 | 低 |
| `abs` | 绝对值 | 低 |
| `dot` | 点乘 | 较低 |
| `lerp` | 线性插值 | 较低 |
| `/` | 除法 | 视情况而定 |
| `sqrt` | 平方根 | 中等 |
| `normalize` | 向量归一化 | 中等 |
| `pow` | 幂运算 | 视指数而定 |
| `sin/cos` | 三角函数 | 通常较高 |
| `acos/atan2` | 反三角函数 | 通常较高 |
| `exp/log` | 指数、对数 | 通常较高 |

具体开销取决于 GPU 架构、编译器以及输入是否为常量。

不能简单认为某个函数一定等于多少条 GPU 指令。

---

## 3.2 使用距离平方代替距离计算

### 优化前

例如角色技能范围判断。

```hlsl
// 计算当前位置到技能中心的距离
float Distance = length(WorldPos - SkillCenter);

// 判断是否在技能范围内
if (Distance < Radius)
{
    Color = SkillColor;
}
```

`length()` 的数学原理：

\[
Length=\sqrt{x^2+y^2+z^2}
\]

内部需要进行平方根运算。

### 优化后

```hlsl
// 当前像素到技能中心的方向向量
float3 Delta = WorldPos - SkillCenter;

// 计算距离平方
float DistanceSq = dot(Delta, Delta);

// 比较距离平方，避免开平方
if (DistanceSq < Radius * Radius)
{
    Color = SkillColor;
}
```

数学原理：

\[
\sqrt{x^2+y^2+z^2}<R
\]

当半径非负时，等价于：

\[
x^2+y^2+z^2<R^2
\]

### 适用场景

- 技能范围判断。
- 圆形攻击预警。
- 草地交互范围。
- 角色距离淡出判断。
- 局部特效范围。
- GPU 粒子距离剔除。

注意，如果需要根据真实距离进行线性渐变，直接使用距离平方会改变渐变曲线。

---

## 3.3 使用点乘代替角度计算

例如判断一个像素是否处于 Boss 的扇形攻击区域。

### 优化前

```hlsl
float3 ToPixel = normalize(WorldPos - BossPos);

// 计算两个方向之间的夹角
float Angle = acos(dot(BossForward, ToPixel));

// 判断是否处于攻击范围
if (Angle < HalfAngle)
{
    Color = WarningColor;
}
```

这里使用了开销相对较高的 `acos()`。

### 优化后

```hlsl
float3 ToPixel = normalize(WorldPos - BossPos);

// 计算方向点积
float CosAngle = dot(BossForward, ToPixel);

// CosHalfAngle 由 CPU 提前计算
if (CosAngle > CosHalfAngle)
{
    Color = WarningColor;
}
```

数学原理：

\[
A\cdot B=|A||B|\cos\theta
\]

当两个向量均为单位向量时：

\[
A\cdot B=\cos\theta
\]

例如攻击扇形总角度为 120°，半角为 60°。

\[
\cos60^\circ=0.5
\]

因此判断：

```hlsl
dot(BossForward, ToPixel) > 0.5
```

即可判断是否在扇形角度内。

UE C++ 中可以提前计算阈值。

```cpp
// 扇形总角度
const float AttackAngle = 120.0f;

// 将半角转换为弧度并计算余弦值
const float CosHalfAngle = FMath::Cos(
    FMath::DegreesToRadians(AttackAngle * 0.5f)
);

// 传递给动态材质实例
DynamicMaterial->SetScalarParameterValue(
    TEXT("CosHalfAngle"),
    CosHalfAngle
);
```

实际地面攻击预警通常使用 XY 平面的方向，并处理中心位置零向量的问题。

---

## 3.4 使用乘法代替简单 Pow

### 优化前

```hlsl
float Result = pow(X, 4.0);
```

### 优化后

```hlsl
// X 的平方
float X2 = X * X;

// X 的四次方
float Result = X2 * X2;
```

例如 Fresnel（菲涅耳）边缘光。

```hlsl
// 计算法线与视线方向的夹角关系
float NdotV = saturate(dot(Normal, ViewDir));

// 越靠近物体边缘，数值越大
float Rim = 1.0 - NdotV;

// 使用乘法实现四次方
float Rim2 = Rim * Rim;
float Rim4 = Rim2 * Rim2;

// 最终边缘光
float3 RimColor = Rim4 * LightColor;
```

常见替换：

| 原始写法 | 可替换写法 |
|---|---|
| `pow(x, 2)` | `x*x` |
| `pow(x, 3)` | `x*x*x` |
| `pow(x, 4)` | `x2*x2` |
| `pow(x, 0.5)` | `sqrt(x)`，非负输入 |

现代 Shader 编译器可能已经自动完成这些优化，因此应检查编译结果，避免为了减少源码中的函数调用而牺牲可读性。

---

## 3.5 减少重复计算

### 优化前

```hlsl
float Diffuse = saturate(
    dot(normalize(Normal), normalize(LightDir))
);

float Rim = 1.0 - saturate(
    dot(normalize(Normal), normalize(ViewDir))
);
```

### 优化后

```hlsl
// 统一计算归一化向量
float3 N = normalize(Normal);
float3 L = normalize(LightDir);
float3 V = normalize(ViewDir);

// 漫反射
float Diffuse = saturate(dot(N, L));

// 边缘光
float Rim = 1.0 - saturate(dot(N, V));
```

进一步，如果输入已经能够保证是单位向量，则可以省略对应的归一化过程。

不过要注意，从顶点阶段插值到像素阶段的法线通常需要重新归一化。

---

## 3.6 将不变计算提前执行

例如技能材质中计算旋转 UV。

### 优化前

```hlsl
// 如果这些运算按像素执行，会增加重复工作
float S = sin(Angle);
float C = cos(Angle);

float2 RotatedUV;

RotatedUV.x = UV.x * C - UV.y * S;
RotatedUV.y = UV.x * S + UV.y * C;
```

### 优化后

可以由 CPU 提前计算角度的正余弦。

```cpp
float SinValue;
float CosValue;

// 一次计算正弦和余弦
FMath::SinCos(&SinValue, &CosValue, Angle);

// 将结果传入材质
DynamicMaterial->SetVectorParameterValue(
    TEXT("RotationParam"),
    FLinearColor(CosValue, SinValue, 0, 0)
);
```

Shader 中：

```hlsl
float C = RotationParam.x;
float S = RotationParam.y;

float2 RotatedUV = float2(
    UV.x * C - UV.y * S,
    UV.x * S + UV.y * C
);
```

### 推荐计算位置

| 变化频率 | 推荐计算位置 |
|---|---|
| 永远不变化 | 离线烘焙、编译期常量 |
| 每个场景变化 | 全局参数、MPC |
| 每帧变化一次 | CPU 或统一参数计算 |
| 每个物体变化 | 对象参数、实例数据 |
| 每个顶点变化 | Vertex Shader |
| 每个像素变化 | Pixel Shader |

UE 材质系统自身也具有常量折叠以及统一表达式求值能力。手动转移到 CPU 前，应确认原计算确实在逐像素执行，同时避免引入大量材质参数更新。

---

# 四、纹理采样优化（★★★★★）

纹理采样是 Shader 性能优化中非常重要的一部分，尤其是移动端。

## 4.1 为什么纹理采样比较昂贵？

执行下面的代码：

```hlsl
float4 Color = Texture.Sample(Sampler, UV);
```

GPU 可能需要完成：

1. 计算纹理坐标。
2. 计算纹理坐标的屏幕空间导数。
3. 确定 MipMap 层级。
4. 查询纹理缓存。
5. 读取纹理数据。
6. 执行纹理过滤。
7. 返回采样结果。

如果数据已经位于缓存中，访问速度较快。

如果缓存未命中，则可能需要访问更低级缓存或显存。

```mermaid
flowchart TD
    A["Shader 发起纹理采样"] --> B{"纹理缓存命中？"}
    B -->|命中| C["读取缓存数据"]
    B -->|未命中| D["访问下一级缓存"]
    D --> E{"数据存在？"}
    E -->|是| C
    E -->|否| F["访问显存或系统内存"]
    F --> G["更新缓存"]
    G --> C
    C --> H["纹理过滤与返回结果"]
```

GPU 可以通过切换其他可执行的线程组隐藏部分等待时间，但无法无限隐藏访存延迟。

---

## 4.2 纹理通道合并（Texture Packing）

这是商业项目最常见的材质优化方法之一。

假设一个 PBR 材质使用：

| 纹理 | 用途 |
|---|---|
| BaseColor | 基础颜色 |
| Normal | 法线 |
| Metallic | 金属度 |
| Roughness | 粗糙度 |
| AO | 环境光遮蔽 |

### 优化前

```hlsl
float3 BaseColor = BaseTex.Sample(S, UV).rgb;

float3 Normal = NormalTex.Sample(S, UV).rgb;

float Metallic = MetallicTex.Sample(S, UV).r;

float Roughness = RoughnessTex.Sample(S, UV).r;

float AO = AOTex.Sample(S, UV).r;
```

共 5 次纹理采样。

### 优化后

将 AO、Roughness、Metallic 合并到同一张 ORM 纹理。

| 通道 | 存储内容 |
|---|---|
| R | Occlusion，环境光遮蔽 |
| G | Roughness，粗糙度 |
| B | Metallic，金属度 |
| A | 可选的其他遮罩 |

```mermaid
flowchart LR
    A["AO"] --> D["R 通道"]
    B["Roughness"] --> E["G 通道"]
    C["Metallic"] --> F["B 通道"]
    D --> G["ORM 合并纹理"]
    E --> G
    F --> G
    G --> H["一次纹理采样"]
```

Shader：

```hlsl
float3 BaseColor = BaseTex.Sample(S, UV).rgb;

float3 Normal = NormalTex.Sample(S, UV).rgb;

// 一次采样获取三个材质参数
float3 ORM = ORMTex.Sample(S, UV).rgb;

float AO = ORM.r;
float Roughness = ORM.g;
float Metallic = ORM.b;
```

| 对比 | 优化前 | 优化后 |
|---|---:|---:|
| 纹理数量 | 5 | 3 |
| 采样次数 | 5 | 3 |
| 属性遮罩采样 | 3 | 1 |
| 总采样次数减少 | — | 40% |

这里的 40% 是采样指令数量减少比例，实际 GPU 耗时要通过测试确定。

Epic 官方材质文档也介绍了使用不同颜色通道存储多种遮罩的方式。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/using-texture-masks-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### UE5 中的注意事项

- 遮罩纹理通常关闭 `sRGB`。
- 根据实际需求选择 Masks 等压缩设置。
- 尽量合并使用相同 UV、分辨率以及采样方式的纹理。
- 根据压缩格式考虑通道精度。
- Alpha 通道可能增加纹理压缩后的内存占用。

例如一张原本只需要 256 × 256 的遮罩，强行合并进 4096 × 4096 的纹理，也可能造成资源浪费。

---

## 4.3 二次元角色纹理通道合并

在 NPR（Non-Photorealistic Rendering，非真实感渲染）角色中，可以使用类似的通道设计。

例如：

| 通道 | 角色材质用途 |
|---|---|
| R | 阴影区域控制 |
| G | 高光强度控制 |
| B | 边缘光遮罩 |
| A | 自发光遮罩 |

```hlsl
// 一次采样读取角色多个区域控制参数
float4 Mask = CharacterMask.Sample(S, UV);

float ShadowMask = Mask.r;
float SpecularMask = Mask.g;
float RimMask = Mask.b;
float EmissiveMask = Mask.a;
```

可以避免每种效果单独采样一张遮罩纹理。

这种设计尤其适合：

- 角色头发。
- 角色服装。
- 金属装饰。
- 武器材质。
- 技能特效。

---

## 4.4 MipMap 优化

### 什么是 MipMap？

MipMap 是提前生成多个不同分辨率的纹理层级。

| 层级 | 分辨率 | 相对像素数量 |
|---|---|---:|
| Mip 0 | 2048 × 2048 | 100% |
| Mip 1 | 1024 × 1024 | 25% |
| Mip 2 | 512 × 512 | 6.25% |
| Mip 3 | 256 × 256 | 1.56% |
| Mip 4 | 128 × 128 | 0.39% |

当物体距离摄像机较远时，GPU 通常选择更低分辨率的 Mip 层级。

### 为什么能够优化性能？

假设远处的物体只占据屏幕 128 × 128 的范围。

如果仍然直接访问 2048 × 2048 的原始纹理，会导致：

- 相邻像素访问的纹理数据距离较远。
- 缓存局部性降低。
- 显存带宽压力增加。
- 纹理容易闪烁和产生锯齿。

使用合适的低分辨率 Mip 后，相邻片元更容易访问相邻的纹理数据。

### MipMap 的内存代价

完整的二维 Mip 链理论上约为原纹理的：

\[
1+\frac14+\frac1{16}+\frac1{64}+\cdots
=\frac43
\]

即增加约 33.3% 的存储空间。

但是可以获得：

- 更好的纹理缓存命中率。
- 更少的高分辨率纹理访问。
- 更稳定的远距离画面。
- 更好的纹理流送管理。

### UE5 常用配置

| 配置项 | 作用 |
|---|---|
| Mip Gen Settings | MipMap 生成方式 |
| LOD Bias | 偏移纹理使用层级 |
| Texture Group | 按资源类型管理纹理 |
| Max Texture Size | 限制纹理最大尺寸 |
| Never Stream | 是否禁止纹理流送 |
| Texture Streaming | 按需求加载纹理层级 |

---

## 4.5 减少依赖纹理采样

Dependent Texture Read（依赖纹理读取）是指后一次纹理采样需要等待前一次采样结果。

### 优化前

```hlsl
// 第一次采样
float2 Offset = NoiseTex.Sample(S, UV).rg;

// 第二次采样依赖第一次的返回结果
float4 Color = MainTex.Sample(S, UV + Offset);
```

执行关系：

```mermaid
flowchart LR
    A["采样 Noise"] --> B["等待结果"]
    B --> C["计算偏移 UV"]
    C --> D["采样 MainTex"]
    D --> E["等待结果"]
```

常见于：

- 火焰扭曲。
- 水面折射。
- 空气扭曲。
- 技能流光。
- 屏幕空间特效。

### 独立采样示例

```hlsl
// 两次采样之间不存在数据依赖
float4 ColorA = TextureA.Sample(S, UV1);
float4 ColorB = TextureB.Sample(S, UV2);

// 合并采样结果
float4 Result = ColorA * ColorB;
```

独立采样能够给编译器和 GPU 更多并行调度机会。

如果必须保留扭曲效果，可以考虑：

- 减少连续扭曲层数。
- 复用已有的噪声采样结果。
- 使用顶点 UV 动画近似。
- 将多个噪声通道合并。
- 远距离关闭扭曲效果。

---

## 4.6 Shared Sampler 优化

UE 材质的 Texture Sample 节点中有 `Sampler Source`。

常见设置：

| 设置 | 作用 |
|---|---|
| From Texture Asset | 使用纹理自身采样器设置 |
| Shared: Wrap | 共享重复寻址采样器 |
| Shared: Clamp | 共享边界限制采样器 |

使用 Shared Sampler 可以在受支持的平台上降低独立采样器状态的占用。

但要区分三个概念。

| 概念 | 含义 |
|---|---|
| Texture | 纹理资源 |
| Sampler | 过滤和寻址状态 |
| Texture Sample | 实际的纹理采样操作 |

例如 10 张纹理共用一个 Sampler，依然可能需要执行 10 次采样。

**共享采样器不能直接消除纹理采样指令。**

---

# 五、减少 Overdraw 重复绘制（★★★★★）

这是动作游戏、技能特效以及移动端最重要的 Shader 优化方向之一。

## 5.1 什么是 Overdraw？

Overdraw 指屏幕同一个位置被重复绘制多次。

例如：

- 背景场景。
- 角色模型。
- 武器拖尾。
- 火焰粒子。
- 爆炸烟雾。
- 技能光效。
- 屏幕闪光。

这些内容可能覆盖在相同的屏幕区域。

假设一个区域存在以下叠加：

| 绘制内容 | 覆盖层数 |
|---|---:|
| 场景 | 1 |
| 角色 | 1 |
| 技能火焰 | 4 |
| 爆炸烟雾 | 5 |
| 武器拖尾 | 3 |
| 技能光圈 | 2 |
| 合计 | 16 |

即使最终屏幕只显示一个颜色，该位置此前也可能进行了大量着色和混合计算。

---

## 5.2 为什么半透明材质性能开销大？

常见半透明混合公式：

\[
C_{out}=\alpha C_{src}+(1-\alpha)C_{dst}
\]

其中：

- \(C_{src}\) 表示当前片元颜色。
- \(C_{dst}\) 表示渲染目标中已有的颜色。
- \(\alpha\) 表示透明度。

例如：

```hlsl
float3 FinalColor =
    SourceColor * Alpha +
    DestinationColor * (1.0 - Alpha);
```

当多个透明物体叠加时，需要保留后面物体的颜色贡献。

普通半透明材质通常：

- 执行深度测试。
- 不写入主场景深度。
- 需要进行颜色混合。
- 多层透明物体之间难以利用深度进行彼此遮挡剔除。
- 某些混合模式需要排序。

因此，大量半透明叠加会显著增加 GPU 开销。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-transparency-in-unreal-engine-materials?utm_source=chatgpt.com)

---

## 5.3 Opaque、Masked、Translucent 的区别

| 特性 | Opaque | Masked | Translucent |
|---|---|---|---|
| 中文 | 不透明 | 遮罩裁剪 | 半透明 |
| 透明效果 | 不支持 | 完全显示或丢弃 | 连续透明度 |
| 常规深度写入 | 支持 | 保留片元支持 | 通常不写入 |
| Early-Z 利用 | 通常较好 | 受裁剪影响 | 可以利用已有不透明深度 |
| 颜色混合 | 通常不需要 | 通常不需要 | 需要 |
| 典型开销 | 低 | 中等 | 较高 |
| 常见应用 | 场景、角色 | 草、头发卡片 | 火焰、烟雾、玻璃 |

在其他条件相同时，一般优先考虑：

\[
Opaque \rightarrow Masked \rightarrow Translucent
\]

具体仍要结合材质复杂度、覆盖面积和绘制层数。

---

## 5.4 透明度为 0 的像素是否消耗性能？

**通常仍然会消耗性能。**

例如：

```hlsl
float4 Color = MainTex.Sample(S, UV);

float Noise = NoiseTex.Sample(S, UV).r;

float Mask = MaskTex.Sample(S, UV).r;

// 此时前面的计算已经执行
Color.a = 0;

return Color;
```

如果透明度来自运行时纹理或参数，GPU 通常需要先执行相关 Shader 计算，才能知道这个片元的透明度。

如果整个结果在编译期就确定无效，编译器可能进行额外优化。

这也是为什么一张有大量透明区域的粒子贴图，即使肉眼只能看到少量火花，也可能产生较大的性能开销。

---

## 5.5 技能特效如何减少 Overdraw？

假设有一张 1024 × 1024 火焰贴图，真正有效的火焰区域只占 30%。

使用一个完整矩形面片绘制时，剩余 70% 区域也可能进行片元着色。

### 方案一：缩小粒子面片

让粒子的实际绘制范围贴合有效特效区域。

### 方案二：使用 Niagara Cutout

Niagara Sprite Renderer 支持根据透明度纹理生成更贴合有效区域的几何边界。

例如：

- 四顶点边界。
- 八顶点边界。
- 调整 Alpha Threshold（透明度阈值）。
- 使用指定纹理生成 Cutout 数据。

增加边界顶点可以降低无效片元覆盖，同时会增加三角形处理开销，适合面积较大、透明区域较多的粒子。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/Niagara/ENiagaraSpriteCutoutMode?utm_source=chatgpt.com)

### 方案三：减少粒子叠加层数

例如一组技能原本由以下内容组成：

| 特效 | 优化前 | 优化后示例 |
|---|---:|---:|
| 火焰层 | 6 | 3 |
| 烟雾层 | 8 | 4 |
| 发光层 | 4 | 2 |
| 扭曲层 | 3 | 1 |
| 冲击波 | 3 | 1 |
| 总层数 | 24 | 11 |

可以通过序列帧、合并纹理和重新设计视觉层次，减少重复绘制。

### 方案四：限制屏幕覆盖面积

一个非常容易被忽略的问题。

假设：

- 100 个粒子。
- 每个粒子覆盖 100 × 100 像素。

总覆盖量约为：

\[
100\times100\times100=100万
\]

如果只有 10 个粒子，但每个覆盖 500 × 500 像素：

\[
10\times500\times500=250万
\]

粒子数量减少了 90%，片元覆盖量反而增加了 150%。

因此，粒子优化需要同时关注：

- 粒子数量。
- 粒子屏幕面积。
- 粒子重叠程度。
- 单个粒子的材质复杂度。
- 粒子生命周期。

### 方案五：Niagara 分级

通过 Niagara Effect Type（特效类型）设置：

- 距离剔除。
- 实例数量限制。
- 可见性剔除。
- 不同平台的质量分级。
- 不同重要程度的特效预算。

Epic 提供了通过 Effect Type 对一组 Niagara 特效进行统一性能管理的机制。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/debugging-and-optimization-in-niagara-effects-for-unreal-engine?utm_source=chatgpt.com)

例如多人动作游戏可以采用：

| 特效类型 | 优先级 |
|---|---|
| Boss 必杀技范围预警 | 最高 |
| 自己的攻击特效 | 高 |
| Boss 攻击主体 | 高 |
| 队友攻击特效 | 中 |
| 远处小怪特效 | 低 |
| 环境装饰粒子 | 最低 |

战斗判定提示需要始终保持清晰，装饰性效果可以优先降级。

---

# 六、Early-Z 优化（★★★★★）

## 6.1 Early-Z 的核心作用

Early-Z（提前深度测试）可以在执行昂贵的像素着色器之前，剔除确定被遮挡的片元。

### 没有利用 Early-Z

```mermaid
flowchart TD
    A["光栅化产生片元"] --> B["执行 Pixel Shader"]
    B --> C["纹理采样"]
    C --> D["材质与光照计算"]
    D --> E{"深度测试通过？"}
    E -->|是| F["写入渲染目标"]
    E -->|否| G["丢弃片元"]
```

被遮挡的片元已经执行了前面的材质计算。

### 利用 Early-Z

```mermaid
flowchart TD
    A["光栅化产生片元"] --> B{"提前深度测试通过？"}
    B -->|否| C["提前剔除片元"]
    B -->|是| D["执行 Pixel Shader"]
    D --> E["纹理与材质计算"]
    E --> F["写入渲染目标"]
```

被遮挡的片元可以跳过昂贵的像素着色工作。

---

## 6.2 哪些操作会影响 Early-Z？

常见情况：

| 操作 | 影响 |
|---|---|
| `discard` | 可能限制提前深度写入 |
| `clip()` | 需要知道片元是否被裁剪 |
| 修改输出深度 | 可能无法提前确定最终深度 |
| Pixel Depth Offset | 可能限制部分提前深度优化 |
| 半透明混合 | 通常不能依靠自身深度写入遮挡后续透明层 |
| UAV 写入等副作用 | 可能影响提前测试的执行条件 |

例如：

```hlsl
float Alpha = MaskTex.Sample(S, UV).r;

// 透明度小于阈值则丢弃片元
clip(Alpha - 0.5);
```

GPU 必须获得 Alpha 结果，才能判断是否保留片元。

需要注意，`clip()` 和 `discard` 并不意味着所有 Early-Z 能力一定完全失效。部分硬件仍可提前拒绝被已有深度遮挡的片元，只是提前测试和提前写入受到不同限制。[NVIDIA Technical Blog](https://developer.nvidia.com/blog/advanced-api-performance-shaders/?utm_source=chatgpt.com)

---

## 6.3 UE5 Depth PrePass 深度预通过

Depth PrePass 是在正式绘制复杂材质之前，先绘制一次深度。

```mermaid
flowchart TD
    A["场景几何体"] --> B["Depth PrePass"]
    B --> C["生成深度缓冲"]
    C --> D["Base Pass"]
    D --> E["利用已有深度剔除遮挡片元"]
    E --> F["执行可见区域材质计算"]
```

### 优点

- 减少复杂像素着色器的重复执行。
- 提高遮挡密集场景性能。
- 有利于部分依赖场景深度的渲染功能。

### 缺点

- 增加几何提交和顶点处理工作。
- 增加额外的深度绘制成本。
- Masked 材质可能仍然需要在深度阶段采样透明度。

UE5 项目设置中有 Early Z Pass 相关选项，可控制不透明和遮罩物体参与深度预通过的方式。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/rendering-settings-in-the-unreal-engine-project-settings?lang=en-US\&utm_source=chatgpt.com)

因此，需要结合渲染路径、平台以及场景测试收益。

---

# 七、Shader 分支优化（★★★★★）

这是面试中非常常见的底层问题。

## 7.1 GPU 为什么不喜欢大量 if？

需要先理解 GPU 的并行执行方式。

CPU 擅长复杂逻辑和低延迟控制。

GPU 擅长大量线程并行执行相同或相近的指令。

常见概念：

| 名称 | 中文解释 |
|---|---|
| SIMD | 单指令多数据 |
| SIMT | 单指令多线程 |
| Warp | NVIDIA 的线程执行组 |
| Wavefront | AMD 的线程执行组 |
| Lane | 执行组中的单个线程通道 |

例如 NVIDIA 的一个 Warp 通常包含 32 个线程，AMD 常见 Wave32、Wave64 等执行模式。

---

## 7.2 什么是分支发散？

Branch Divergence（分支发散），指同一个线程执行组中的线程进入了不同的控制流路径。

例如：

```hlsl
if (Mask > 0.5)
{
    Color = CalculateFire();
}
else
{
    Color = CalculateIce();
}
```

假设一个执行组内有 32 个线程。

其中：

- 16 个线程需要执行火焰计算。
- 16 个线程需要执行冰霜计算。

GPU 可能需要分别执行两条路径，并屏蔽当前路径不参与的线程。

| 执行阶段 | 线程 0～15 | 线程 16～31 |
|---|---|---|
| 火焰计算 | 执行 | 屏蔽 |
| 冰霜计算 | 屏蔽 | 执行 |
| 后续计算 | 执行 | 执行 |

这会降低线程执行效率。

```mermaid
flowchart TD
    A["一个 Wave 中的线程"] --> B{"Mask 是否大于 0.5"}
    B -->|部分线程| C["执行火焰路径"]
    B -->|其余线程| D["执行冰霜路径"]
    C --> E["控制流重新汇合"]
    D --> E
    E --> F["继续执行后续指令"]
```

如果整个 Wave 中所有线程都进入相同分支，就不会出现这种分支发散。

---

## 7.3 使用 lerp 代替简单分支

### 优化前

```hlsl
if (Mask > 0.5)
{
    Color = ColorA;
}
else
{
    Color = ColorB;
}
```

### 优化后

```hlsl
float Weight = step(0.5, Mask);

float3 Color = lerp(ColorB, ColorA, Weight);
```

`step()` 在相等时返回 1，因此示例在阈值相等处相当于 `>=`，严格相等行为有要求时需要单独处理。

`lerp()` 原理：

\[
lerp(A,B,t)=A+(B-A)t
\]

适用于：

- 两种颜色切换。
- 简单遮罩。
- 明暗区域过渡。
- 数值选择。

### 是否所有 if 都应该替换为 lerp？

**不能。**

例如：

```hlsl
float3 A = ExpensiveShaderA();
float3 B = ExpensiveShaderB();

return lerp(A, B, Mask);
```

通常需要先计算 A 和 B 两个结果。

如果两个函数都涉及大量纹理采样，反而可能增加性能开销。

当条件在整个绘制批次中保持一致，且分支内部成本较高时，可以保留动态分支。

```hlsl
[branch]
if (EnableExpensiveEffect)
{
    Color += CalculateExpensiveEffect();
}
```

`[branch]` 和 `[flatten]` 是提供给编译器的控制流提示，最终是否采用以及效果如何，需要检查目标平台编译结果。[NVIDIA Technical Blog](https://developer.nvidia.com/blog/advanced-api-performance-shaders/?utm_source=chatgpt.com)

---

## 7.4 静态分支与动态分支

UE5 材质中非常重要的知识点。

| 类型 | Static Switch | 动态分支 |
|---|---|---|
| 中文 | 静态开关 | 运行时分支 |
| 决定时间 | Shader 编译期 | Shader 执行期 |
| 无用分支 | 可以编译移除 | 可能保留 |
| 运行时修改 | 通常不支持 | 支持 |
| Shader 变体 | 增加 | 通常不增加 |
| 分支发散 | 无 | 可能存在 |
| 适用场景 | 材质功能配置 | 实时效果变化 |

静态开关类似：

```hlsl
#if USE_RIM_LIGHT

    // 只有开启边缘光的变体才包含这段代码
    Color += CalculateRimLight();

#endif
```

动态分支类似：

```hlsl
if (EnableRimLight > 0.5)
{
    Color += CalculateRimLight();
}
```

另外，UE 材质图中的普通 `If` 节点不能直接等价于 GPU 一定会跳过未选择的计算，需要查看生成代码和最终编译结果。

---

# 八、顶点着色器与像素着色器优化（★★★★★）

## 8.1 将计算从 PS 移动到 VS

UE5 中可以使用：

- Customized UVs（自定义 UV）。
- VertexInterpolator（顶点插值器）。

将适合插值的计算放到顶点阶段。

### 优化前

```hlsl
// Pixel Shader 中逐像素执行
float2 NewUV = UV * Tiling + Offset;

float4 Color = MainTex.Sample(S, NewUV);
```

### 优化后

顶点着色器：

```hlsl
// 顶点阶段进行 UV 缩放与偏移
Output.NewUV = Input.UV * Tiling + Offset;
```

像素着色器：

```hlsl
// 获取插值后的 UV
float4 Color = MainTex.Sample(S, Input.NewUV);
```

流程：

```mermaid
flowchart TD
    A["模型顶点 UV"] --> B["Vertex Shader 执行 UV 运算"]
    B --> C["光栅化阶段插值"]
    C --> D["Pixel Shader 获取插值结果"]
    D --> E["纹理采样"]
```

UE 的 Customized UVs 提供了在顶点阶段执行此类计算的能力。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/customized-uvs-in-unreal-engine-materials?utm_source=chatgpt.com)

---

## 8.2 哪些计算可以移动到 VS？

| 运算 | 是否适合 | 原因 |
|---|---|---|
| UV 缩放 | 适合 | 线性运算 |
| UV 偏移 | 适合 | 仿射运算 |
| 固定角度 UV 旋转 | 适合 | 仿射运算 |
| 颜色线性变化 | 适合 | 插值结果稳定 |
| 简单距离近似 | 视情况 | 存在插值误差 |
| Fresnel 边缘光 | 视情况 | 非线性计算 |
| 高光计算 | 通常不适合 | 容易丢失高光细节 |
| 法线贴图采样 | 通常不适合 | 需要逐像素细节 |
| 非线性 UV 扭曲 | 谨慎 | 依赖网格精度 |

---

## 8.3 为什么非线性计算移动到 VS 会产生误差？

假设两个顶点：

\[
x_0=0,\quad x_1=1
\]

计算函数：

\[
f(x)=x^2
\]

如果先插值再计算，中点结果为：

\[
f(0.5)=0.25
\]

如果先在顶点阶段计算：

\[
f(0)=0
\]

\[
f(1)=1
\]

再对结果插值：

\[
lerp(0,1,0.5)=0.5
\]

两个结果不同。

\[
0.25\neq0.5
\]

因此，高光、曲线变形、复杂边缘光等效果移动到顶点阶段后，会受到模型三角形密度的影响。

另外，顶点向像素阶段传递额外数据也会增加插值器及相关带宽负担。

---

# 九、WPO 顶点动画优化（★★★★★）

WPO 全称 World Position Offset，世界位置偏移。

经常用于：

- 草地风摆。
- 树木摇动。
- 角色衣服摆动。
- 水面波动。
- 武器变形。
- 场景破碎效果。

## 9.1 WPO 为什么昂贵？

假设一片草地：

- 10 万株草。
- 每株草 20 个顶点。

总顶点数量：

\[
100000\times20=200万
\]

如果每个顶点执行多个噪声采样、三角函数和变换计算，会产生大量顶点处理开销。

同一套变形还可能出现在：

- Base Pass。
- Depth Pass。
- Shadow Depth Pass。
- Velocity Pass。

具体取决于渲染配置和材质使用方式。

---

## 9.2 简化风摆计算

### 优化前

```hlsl
float Wind =
    sin(Time + WorldPos.x * 0.1) *
    cos(Time + WorldPos.y * 0.2);

float Noise = NoiseTex.SampleLevel(
    S,
    WorldPos.xy * 0.01,
    0
).r;

float3 Offset = WindDir * Wind * Noise * Strength;
```

### 优化后

```hlsl
// 使用顶点颜色控制草根与草尖的摆动程度
float Weight = VertexColor.r;

// 使用较简单的波形
float Phase = dot(WorldPos.xy, WindFrequency);

float Wind = sin(Time * WindSpeed + Phase);

// 最终顶点偏移
float3 Offset =
    WindDir * Wind * Strength * Weight;
```

可以进一步将：

- 风向。
- 风力。
- 风速。
- 时间参数。

统一通过 Material Parameter Collection（材质参数集合）管理。

---

## 9.3 使用距离分级

例如以下示意配置。

| 距离 | WPO 效果 |
|---|---|
| 0～15 米 | 完整风摆、角色交互 |
| 15～40 米 | 简化风摆 |
| 40～80 米 | 低频简单摆动 |
| 80 米以外 | 关闭 WPO |

具体阈值由场景和设备性能决定。

UE5 中可以结合：

- World Position Offset Disable Distance。
- Mesh LOD 材质替换。
- 材质质量等级。
- 植被实例分级。

---

## 9.4 WPO 对 VSM 的影响

这是 UE5 中较深入的面试知识点。

VSM（Virtual Shadow Maps，虚拟阴影贴图）会缓存已经渲染的阴影页面。

对于静止的物体，之前的阴影数据可以复用。

如果物体持续执行 WPO：

```mermaid
flowchart TD
    A["草木执行 WPO"] --> B["几何体位置可能变化"]
    B --> C["相关 VSM 缓存页面失效"]
    C --> D["重新绘制阴影页面"]
    D --> E["增加 GPU 开销"]
```

因此，风摆材质可能同时增加：

- 顶点 Shader 成本。
- 阴影绘制成本。
- VSM 缓存失效成本。

Epic 官方文档指出，WPO、PDO 等变形功能可能引起虚拟阴影缓存失效，并建议在远距离限制变形或切换材质。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

这是为什么有时候关闭草地风摆后，Shadow Depths 的耗时也会明显下降。

---

# 十、Shader 精度优化（★★★★★）

## 10.1 Float 与 Half

Shader 中常见浮点精度：

| 类型 | 常见含义 | 用途 |
|---|---|---|
| `float` | FP32，32 位浮点 | 坐标、深度、精确计算 |
| `half` | 半精度表达，实际映射依平台 | 颜色、材质中间值 |
| `min16float` | 最低 16 位浮点精度要求 | 允许低精度的运算 |
| `float16_t` | 原生 16 位浮点，需支持 | 显式半精度运算 |

使用较低精度可能带来：

- 降低寄存器占用。
- 提高部分硬件的计算吞吐量。
- 降低部分数据传输开销。
- 降低移动设备功耗。

但 GPU 和编译器可能仍然采用 FP32 执行最低精度类型。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/using-hlsl-minimum-precision?utm_source=chatgpt.com)

---

## 10.2 优化示例

### 优化前

```hlsl
float3 BaseColor;
float3 LightColor;
float Roughness;
float Metallic;
float AO;

float3 FinalColor =
    BaseColor * LightColor * AO;
```

### 优化后

```hlsl
// 对精度要求较低的颜色与遮罩
half3 BaseColor;
half3 LightColor;

half Roughness;
half Metallic;
half AO;

half3 FinalColor =
    BaseColor * LightColor * AO;
```

### 哪些数据适合使用低精度？

| 数据 | 推荐策略 |
|---|---|
| 普通颜色 | 可尝试 Half |
| 普通遮罩 | 可尝试 Half |
| 粗糙度 | 可尝试 Half |
| 金属度 | 可尝试 Half |
| 普通光照系数 | 可尝试 Half |
| 法线 | 根据光照精度测试 |
| 世界坐标 | 优先高精度 |
| 深度计算 | 优先 Float |
| 大范围 UV | 优先 Float |
| 高精度阴影计算 | 优先 Float |
| 长时间累计时间 | 优先 Float |

### 为什么坐标不能随意使用 Half？

IEEE FP16 最大有限值约为：

\[
65504
\]

UE 默认世界单位为厘米。

如果将绝对位置直接存入 FP16，单轴坐标超过约 655 米就存在超出表示范围的风险，在此之前也可能已经产生明显精度损失。

可能出现：

- 纹理抖动。
- 地形闪烁。
- 阴影异常。
- 大世界坐标精度丢失。

因此，移动端需要根据数据范围有选择地降精度。

---

# 十一、Shader 寄存器与 GPU 并行优化（★★★★）

这是中高级图形方向面试常见的深入问题。

## 11.1 什么是寄存器？

寄存器（Register）是 GPU 核心中用于保存线程临时数据的高速存储资源。

例如：

```hlsl
float3 Normal;
float3 ViewDir;
float3 LightDir;
float3 HalfDir;

float3 Diffuse;
float3 Specular;
float3 RimColor;
```

这些变量的中间值可能需要使用寄存器保存。

每个 GPU 执行单元拥有有限的寄存器资源。

---

## 11.2 什么是 Occupancy？

Occupancy（线程驻留率），可以理解为 GPU 当前驻留的 Wave 数量相对于硬件最大可驻留 Wave 数量的比例。

\[
Occupancy=
\frac{当前驻留Wave数量}{最大可驻留Wave数量}
\]

假设某个简化 GPU 执行单元：

- 拥有 65536 个寄存器。
- 每个 Wave 包含 32 个线程。

每个线程使用 32 个寄存器：

\[
\frac{65536}{32\times32}=64
\]

理论上寄存器资源能够容纳 64 个 Wave。

如果每个线程使用 128 个寄存器：

\[
\frac{65536}{128\times32}=16
\]

理论上只能容纳 16 个 Wave。

这个例子只考虑寄存器限制，实际还受到硬件最大 Wave 数量、寄存器分配粒度、共享内存等限制。

### 为什么驻留率会影响性能？

当 Wave A 等待纹理读取时：

```mermaid
flowchart TD
    A["Wave A 发起纹理读取"] --> B["Wave A 等待数据"]
    B --> C["调度 Wave B 执行计算"]
    C --> D["调度 Wave C 执行计算"]
    D --> E["Wave A 数据返回"]
    E --> F["继续执行 Wave A"]
```

如果驻留的 Wave 数量不足，GPU 可能找不到其他可执行工作，从而产生空闲时间。

寄存器和共享内存都是影响 Occupancy 的重要资源。[AMD GPUOpen](https://gpuopen.com/learn/occupancy-explained/?utm_source=chatgpt.com)

---

## 11.3 什么是 Register Spilling？

Register Spilling（寄存器溢出），指编译器无法将需要的所有中间数据保留在寄存器中，于是将部分数据放入临时存储空间。

可能产生额外的：

- 数据写入。
- 数据读取。
- 缓存访问。
- 内存等待。

### 优化方式

- 减少同时存活的临时变量。
- 避免过大的局部数组。
- 避免过度展开循环。
- 减少复杂 Shader 中同时保留的大量中间结果。
- 在允许的情况下使用较低精度。
- 检查目标 GPU 的最终寄存器分配。

例如：

```hlsl
// 多个中间结果同时保留
float4 A = SampleA();
float4 B = SampleB();
float4 C = SampleC();
float4 D = SampleD();

float4 Result = A + B + C + D;
```

可以测试改为：

```hlsl
float4 Result = SampleA();

Result += SampleB();
Result += SampleC();
Result += SampleD();
```

但现代编译器会自动分析变量生命周期，以上改写不保证一定减少寄存器，还可能影响并行采样调度。

**Occupancy 也并非越高越好。** 达到足够隐藏延迟的程度后，还需要考虑指令吞吐量和缓存效率。

---

# 十二、Shader 循环优化（★★★★）

## 12.1 减少循环次数

例如屏幕模糊效果：

```hlsl
float3 Color = 0;

for (int i = 0; i < 32; i++)
{
    Color += MainTex.Sample(
        S,
        UV + Offset[i]
    ).rgb;
}

Color /= 32.0;
```

如果全屏运行在 1080P：

\[
2073600\times32=66355200
\]

每帧约 6636 万次纹理采样。

如果降低到 8 次：

\[
2073600\times8=16588800
\]

采样次数减少 75%。

当然，需要验证模糊质量。

---

## 12.2 Loop 与 Unroll

HLSL 提供循环控制属性。

### `[unroll]` 循环展开

```hlsl
[unroll]
for (int i = 0; i < 4; i++)
{
    Color += SampleColor(i);
}
```

近似展开为：

```hlsl
Color += SampleColor(0);
Color += SampleColor(1);
Color += SampleColor(2);
Color += SampleColor(3);
```

优点：

- 减少循环判断。
- 方便常量传播。
- 提供更多指令调度机会。

缺点：

- 增加代码体积。
- 可能增加寄存器压力。
- 大循环展开可能降低指令缓存效率。

### `[loop]` 保留循环结构

```hlsl
[loop]
for (int i = 0; i < SampleCount; i++)
{
    Color += SampleColor(i);
}
```

适合循环次数较大或者运行时变化的情况。

| 场景 | 推荐策略 |
|---|---|
| 固定 2～4 次简单循环 | 可以尝试展开 |
| 少量固定采样 | 可以尝试展开 |
| 大量复杂循环 | 谨慎展开 |
| 动态迭代次数 | 通常保留循环 |
| Ray Marching 光线步进 | 控制最大次数并合理提前退出 |

---

# 十三、Shader 变体优化（★★★★★）

这是 UE5 商业项目中非常重要的工程问题。

## 13.1 什么是 Shader Permutation？

Shader Permutation，即 Shader 排列组合或 Shader 变体。

假设有一个角色主材质。

支持以下功能：

| 功能 | 开关 |
|---|---|
| 边缘光 | 开 / 关 |
| 自发光 | 开 / 关 |
| 溶解 | 开 / 关 |
| 描边控制 | 开 / 关 |
| 受击闪白 | 开 / 关 |
| 流光 | 开 / 关 |
| 法线贴图 | 开 / 关 |
| 特殊高光 | 开 / 关 |

如果全部使用独立的 Static Switch：

\[
2^8=256
\]

理论上存在 256 种材质静态参数组合。

继续增加：

| 静态开关数量 | 理论组合数量 |
|---|---:|
| 4 | 16 |
| 8 | 256 |
| 10 | 1,024 |
| 15 | 32,768 |
| 20 | 1,048,576 |

UE 通常根据实际使用的组合及编译规则生成对应 Shader，并不会必然编译全部理论组合。

但还需要考虑：

- 不同渲染平台。
- 不同 Feature Level。
- 不同材质质量等级。
- 不同 Vertex Factory。
- 不同渲染 Pass。
- 不同光照策略。

最终可能导致大量 Shader 编译任务。

Epic 明确指出，Static Switch 可以在编译时移除未使用的分支，但过度使用会引起 Shader 变体快速增长。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/material-parameter-expressions-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

## 13.2 Shader 变体爆炸的影响

- 编辑器首次打开编译时间增加。
- 修改主材质后重新编译时间增加。
- Cook 打包时间增加。
- Shader Library 体积增加。
- DDC 占用增加。
- Shader 资源管理压力增加。
- PSO 数量和管理成本增加。

---

## 13.3 如何进行主材质设计？

不建议所有内容共用一个包含大量可选功能的超级主材质。

可以按照渲染用途拆分。

```mermaid
flowchart TD
    A["项目材质体系"] --> B["角色材质"]
    A --> C["场景材质"]
    A --> D["特效材质"]
    A --> E["后处理材质"]

    B --> B1["皮肤与脸部"]
    B --> B2["头发"]
    B --> B3["服装与武器"]

    C --> C1["建筑"]
    C --> C2["植被"]
    C --> C3["地形"]

    D --> D1["普通粒子"]
    D --> D2["溶解与拖尾"]
    D --> D3["扭曲"]
```

### 推荐分类

| 功能 | 推荐实现 |
|---|---|
| 基础颜色变化 | Vector Parameter |
| 受击闪白强度 | Scalar Parameter |
| 溶解进度 | Scalar Parameter |
| 是否需要整套溶解功能 | Static Switch 或独立材质 |
| 是否使用法线贴图 | Static Switch |
| 角色皮肤与头发差异 | 独立主材质 |
| 高低画质功能 | Quality Switch、材质分级 |
| 全局风力 | MPC |
| 大量实例的颜色差异 | Per Instance Custom Data 等 |

可以使用 UE 的 Material Analyzer 工具分析材质实例及静态参数组合，寻找可以减少的 Shader 变体。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-material-analyzer-tool?lang=en-US\&utm_source=chatgpt.com)

---

# 十四、UE5 材质实例优化（★★★★★）

## 14.1 Material、MI、MID 的区别

| 类型 | 中文 | 用途 |
|---|---|---|
| Material | 主材质 | 定义渲染逻辑 |
| Material Instance Constant | 常量材质实例 | 编辑器配置材质参数 |
| Material Instance Dynamic | 动态材质实例 | 运行时修改参数 |
| MPC | 材质参数集合 | 多材质共享全局参数 |

普通标量、向量等参数的修改通常不需要重新编译 Shader，而静态参数变化可能生成不同的 Shader 变体。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/instanced-materials-in-unreal-engine?utm_source=chatgpt.com)

---

## 14.2 避免每帧创建 MID

### 错误写法

```cpp
void AMyCharacter::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    // 错误：每帧创建动态材质实例
    UMaterialInstanceDynamic* MID =
        GetMesh()->CreateDynamicMaterialInstance(0);

    if (MID)
    {
        MID->SetScalarParameterValue(
            TEXT("HitFlash"),
            FlashValue
        );
    }
}
```

问题：

- 频繁创建 UObject。
- 增加内存分配。
- 增加 GC 压力。
- 增加渲染资源更新成本。
- 重复设置材质。

### 优化后

头文件：

```cpp
UPROPERTY(Transient)
TObjectPtr<UMaterialInstanceDynamic> CharacterMID;
```

初始化：

```cpp
void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    // 只创建一次，后续重复使用
    CharacterMID =
        GetMesh()->CreateDynamicMaterialInstance(0);
}
```

更新参数：

```cpp
void AMyCharacter::SetHitFlash(float Value)
{
    if (!CharacterMID)
    {
        return;
    }

    static const FName HitFlashName(TEXT("HitFlash"));

    // 更新已有材质实例参数
    CharacterMID->SetScalarParameterValue(
        HitFlashName,
        Value
    );
}
```

还可以避免参数没有变化时重复提交更新。

---

## 14.3 进一步优化角色受击闪白

假设同屏存在 100 个怪物，每个怪物有 5 个材质槽。

如果每个材质都创建独立 MID：

\[
100\times5=500
\]

最多涉及 500 个动态材质实例。

如果每帧更新，则会产生大量 CPU 到渲染线程的数据更新。

一种优化思路是传递受击发生时间，让 Shader 自己根据时间计算闪白进度。

```hlsl
// 当前游戏时间与受击时间的差值
float Elapsed = GameTime - HitStartTime;

// 闪白逐渐衰减
float Flash = saturate(
    1.0 - Elapsed * InvHitDuration
);

// 最终颜色
float3 FinalColor = lerp(
    BaseColor,
    HitColor,
    Flash
);
```

C++ 中仅在受击事件发生时更新：

```cpp
void AMyCharacter::OnHit()
{
    if (!CharacterMID)
    {
        return;
    }

    static const FName HitTimeName(TEXT("HitStartTime"));

    CharacterMID->SetScalarParameterValue(
        HitTimeName,
        GetWorld()->GetTimeSeconds()
    );
}
```

需要确保 CPU 与材质使用相同的时间基准，并正确设置初始时间。

还可以使用 Custom Primitive Data（自定义图元数据）传递每个角色的受击参数，减少创建独立 MID 的需求。

这种方案减少 CPU 参数更新频率，同时增加少量 GPU 计算，需要根据实际瓶颈选择。

---

# 十五、后处理 Shader 优化（★★★★★）

后处理通常覆盖较大的屏幕区域，因此非常容易成为 GPU 瓶颈。

常见后处理：

- Bloom（泛光）。
- Motion Blur（运动模糊）。
- Depth of Field（景深）。
- SSAO（屏幕空间环境光遮蔽）。
- 描边。
- 屏幕扭曲。
- 径向模糊。
- 受击屏幕特效。

---

## 15.1 降采样优化

假设后处理运行在 1920 × 1080。

| 分辨率 | 像素数量 | 相对计算量 |
|---|---:|---:|
| 1920 × 1080 | 2,073,600 | 100% |
| 1440 × 810 | 1,166,400 | 56.25% |
| 960 × 540 | 518,400 | 25% |
| 480 × 270 | 129,600 | 6.25% |

当宽高都降低到一半时：

\[
\frac12\times\frac12=\frac14
\]

像素数量减少 75%。

例如 Bloom 可以采用：

```mermaid
flowchart TD
    A["原始场景颜色"] --> B["提取高亮区域"]
    B --> C["二分之一分辨率"]
    C --> D["四分之一分辨率"]
    D --> E["低分辨率模糊"]
    E --> F["逐级上采样"]
    F --> G["合成回原始场景"]
```

UE5 的 User Scene Textures 可以用于实现这类多 Pass、降采样和模糊效果。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/post-process-material-user-scene-textures-in-unreal-engine?lang=zh-CN\&utm_source=chatgpt.com)

---

## 15.2 高斯模糊优化

假设使用 9 × 9 的高斯模糊核。

普通二维高斯模糊：

\[
9\times9=81
\]

每个像素需要 81 次采样。

利用高斯核的可分离性：

第一遍进行水平方向模糊。

第二遍进行垂直方向模糊。

\[
9+9=18
\]

| 方法 | 理论采样次数 |
|---|---:|
| 直接二维 9 × 9 | 81 |
| 可分离高斯模糊 | 18 |
| 减少比例 | 77.78% |

代码示意：

```hlsl
float3 Result = 0;

[unroll]
for (int i = -4; i <= 4; i++)
{
    // Direction 为 (1,0) 时执行水平模糊
    // Direction 为 (0,1) 时执行垂直模糊
    float2 Offset =
        Direction * TexelSize * i;

    Result += MainTex.Sample(
        S,
        UV + Offset
    ).rgb * Weight[i + 4];
}

return Result;
```

代价是增加一次中间渲染目标写入和读取，因此最终收益还受到带宽影响。

---

## 15.3 减少全屏 Pass 数量

假设玩家释放大招时：

| 后处理效果 | Pass 数量 |
|---|---:|
| 屏幕变色 | 1 |
| 饱和度调整 | 1 |
| 暗角 | 1 |
| 受击闪光 | 1 |
| 色彩偏移 | 1 |

如果这些操作使用相同的输入和执行阶段，并且能够保持正确的处理顺序，可以合并部分计算。

```hlsl
float3 Color = SceneColor;

// 饱和度调整
float Gray = dot(
    Color,
    float3(0.299, 0.587, 0.114)
);

Color = lerp(Gray.xxx, Color, Saturation);

// 屏幕颜色调整
Color *= TintColor;

// 暗角
Color *= Vignette;

// 受击闪光
Color += HitFlashColor * HitFlashStrength;

return Color;
```

可以减少：

- 全屏绘制次数。
- Render Target 切换。
- 中间结果写入和读取。
- 显存带宽消耗。

如果效果之间存在模糊、采样邻域、不同分辨率或者严格的数据依赖，则不能随意合并。

---

# 十六、Compute Shader 优化（★★★★）

Compute Shader 在现代游戏中常用于：

- GPU 粒子模拟。
- GPU 剔除。
- 大规模实例处理。
- 后处理。
- 光照计算。
- 布料模拟。

## 16.1 合理设置线程组大小

```hlsl
[numthreads(8, 8, 1)]
void MainCS(
    uint3 DTid : SV_DispatchThreadID
)
{
    // 防止越界访问
    if (DTid.x >= Width || DTid.y >= Height)
    {
        return;
    }

    OutputTexture[DTid.xy] =
        InputTexture[DTid.xy];
}
```

一个线程组包含：

\[
8\times8=64
\]

个线程。

常见配置：

| 线程组 | 线程数量 | 使用场景 |
|---|---:|---|
| `8×8×1` | 64 | 二维图像处理 |
| `16×8×1` | 128 | 图像计算 |
| `16×16×1` | 256 | 图像处理 |
| `64×1×1` | 64 | 一维数据 |
| `128×1×1` | 128 | 粒子与实例数据 |
| `256×1×1` | 256 | 大量连续数据 |

线程组大小需要结合 Wave 大小、寄存器使用量和共享内存进行测试。

---

## 16.2 使用共享内存

`groupshared` 表示线程组内共享的存储区域。

例如一个 8 × 8 的区域，执行 3 × 3 的卷积。

每个线程独立读取：

\[
8\times8\times9=576
\]

次逻辑读取。

如果先把包含边界的 10 × 10 区域加载到共享内存：

\[
10\times10=100
\]

次全局逻辑读取即可覆盖该区域，随后各线程重复利用共享数据。

```hlsl
// 线程组共享数据
groupshared float4 SharedData[10][10];
```

使用：

```hlsl
GroupMemoryBarrierWithGroupSync();
```

确保线程组内相应数据加载完成，再进行计算。

注意不能让部分线程提前退出后，剩余线程仍进入需要整个线程组参与的同步屏障。

同时，共享内存也会占用 GPU 资源，降低部分情况下的 Occupancy。

---

# 十七、Shader 编译与 PSO 优化（★★★★★）

这是 UE5 商业动作游戏中解决首次释放技能卡顿的重要内容。

## 17.1 为什么第一次释放技能会卡顿？

例如：

玩家第一次释放大招时卡顿 100ms，第二次释放非常流畅。

可能原因：

- 技能资源首次加载。
- Niagara 系统首次初始化。
- 纹理和模型上传 GPU。
- Shader 代码首次加载。
- PSO 首次创建。
- 驱动层编译。
- 渲染资源初始化。

需要区分持续 GPU 耗时和首次使用卡顿。

---

## 17.2 什么是 PSO？

PSO 全称 Pipeline State Object，图形管线状态对象。

一个图形 PSO 通常包含：

- Vertex Shader。
- Pixel Shader。
- 顶点输入布局。
- 光栅化状态。
- 深度模板状态。
- 混合状态。
- 渲染目标格式。
- 采样配置。

即使 Shader 字节码已经准备完毕，首次创建对应 PSO 仍然可能产生耗时。

```mermaid
flowchart TD
    A["UE 材质节点"] --> B["生成 Shader 代码"]
    B --> C["目标平台 Shader 编译"]
    C --> D["Shader Library"]
    D --> E["加载 Shader 字节码"]
    E --> F["组合图形管线状态"]
    F --> G["创建 PSO"]
    G --> H["GPU 执行绘制"]
```

---

## 17.3 DDC、Shader Library、PSO Cache 的区别

| 系统 | 中文 | 主要作用 |
|---|---|---|
| DDC | 派生数据缓存 | 减少资源处理和重复构建 |
| Shader Library | Shader 代码库 | 存储目标平台编译后的 Shader 代码 |
| PSO Cache | 管线状态缓存 | 管理需要提前准备的管线状态 |
| PSO Precaching | PSO 预缓存 | 提前请求和创建可能使用的 PSO |
| Driver Cache | 驱动缓存 | 复用驱动层编译结果 |

---

## 17.4 如何解决 PSO 卡顿？

### 方法一：PSO Precaching

在资源加载、组件准备等阶段，提前发起所需 PSO 的创建工作。

### 方法二：收集实际运行的 PSO

通过自动化场景、战斗流程、技能遍历等方式覆盖需要的渲染状态，配合目标平台支持的缓存机制。

### 方法三：控制 Shader 变体

减少不必要的静态参数组合以及渲染状态差异。

### 方法四：技能预热

例如进入 Boss 战之前：

- 异步加载 Boss 技能资源。
- 加载使用的材质和纹理。
- 初始化必要的 Niagara 系统。
- 提前准备对应 PSO。

### 方法五：使用工具验证

UE 支持以下 PSO 验证方式：

```text
r.PSOPrecache.Validation 1
```

```text
stat PSOPrecache
```

详细验证可以使用：

```text
r.PSOPrecache.Validation 2
```

重点关注：

- Missed（未覆盖）。
- Too Late（预缓存完成过晚）。
- 实际 PSO 创建引起的卡顿。

这些统计需要在支持的版本、平台及配置下使用。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/pso-precaching-for-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 十八、UE5 Shader 性能分析工具（★★★★★）

实际项目中，应该先定位瓶颈，再实施优化。

## 18.1 常用控制台命令

| 命令 | 用途 |
|---|---|
| `stat unit` | 查看 CPU、GPU、帧时间 |
| `stat gpu` | 查看 GPU 各阶段耗时 |
| `stat fps` | 查看帧率 |
| `stat rhi` | 查看绘制与 RHI 统计 |
| `stat scenerendering` | 查看场景渲染统计 |
| `ProfileGPU` | GPU 单帧分析，具体输出依版本而定 |
| `stat streaming` | 纹理流送统计 |
| `stat PSOPrecache` | PSO 预缓存统计 |
| `r.ScreenPercentage 50` | 调整主要渲染分辨率进行对照 |
| `r.ScreenPercentage 100` | 恢复到 100% 比例 |

部分命令需要 Development 构建或对应统计功能支持。

---

## 18.2 Shader Complexity

快捷键：

```text
Alt + 8
```

Shader Complexity（着色器复杂度）用于观察场景中材质指令复杂度及重复绘制情况。

| 颜色 | 通常含义 |
|---|---|
| 绿色 | 较低 |
| 黄绿色 | 一般 |
| 红色 | 较高 |
| 粉色 | 很高 |
| 白色 | 极高 |

重点检查：

- 大面积白色技能特效。
- 植被重叠区域。
- 复杂半透明材质。
- 多层地形材质。
- 全屏覆盖特效。

### Shader Complexity 是否准确？

它主要依据指令数量进行可视化，无法准确反映所有纹理访问、循环、缓存、分支及硬件执行差异。

例如 16 条纹理读取指令与 16 条简单加法指令，实际成本可能差距很大。

因此它适合快速寻找可疑区域，最终仍需结合 GPU 时间和硬件分析。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/viewport-modes-in-unreal-engine?application_version=5.9\&utm_source=chatgpt.com)

---

## 18.3 Quad Overdraw

Quad Overdraw（四像素块过度绘制）主要用于检查小三角形以及低效率的片元覆盖。

传统 GPU 光栅化过程中，像素着色通常以 2 × 2 的 Quad（四像素组）进行组织，以支持屏幕空间导数等计算。

假设一个很小的三角形只覆盖其中一个像素。

| 像素位置 | 状态 |
|---|---|
| 左上 | 有效片元 |
| 右上 | 辅助计算线程 |
| 左下 | 辅助计算线程 |
| 右下 | 辅助计算线程 |

此时部分线程可能参与计算，却不会产生有效的像素输出。

小三角形越多，这种浪费可能越明显。[developer.arm.com](https://developer.arm.com/community/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/mali-and-unreal-engine-s-nanite-enabling-the-future-of-mobile-graphics?utm_source=chatgpt.com)

常见场景：

- 高精度远景模型。
- 密集草地。
- 细碎头发卡片。
- 大量小型粒子。
- 过密的传统网格三角形。

优化方式：

- 合理使用 LOD。
- 降低远距离三角形密度。
- 使用 HLOD。
- 在适用的平台和资产上采用 Nanite。
- 减少极细、极小的三角形。

### Shader Complexity 与 Quad Overdraw 的区别

| 工具 | 重点检查 |
|---|---|
| Shader Complexity | 材质指令和重复着色的估计成本 |
| Quad Overdraw | 小三角形造成的 Quad 利用率问题 |
| Shader Complexity & Quads | 综合观察两类成本 |

---

## 18.4 Material Editor Stats

打开 UE5 材质编辑器，查看：

- Stats。
- Platform Stats。
- HLSL Code。

重点关注：

| 指标 | 含义 |
|---|---|
| Base Pass Shader Instructions | 基础渲染阶段指令数量 |
| Vertex Shader Instructions | 顶点着色器指令数量 |
| Texture Samplers | 使用的采样器数量 |
| Texture Lookups | 纹理采样次数 |
| Interpolators | 顶点到像素的插值数据 |
| Platform Stats | 不同目标平台的编译统计 |

Epic 的材质编辑器提供 Stats 和 Platform Stats，用于检查目标平台的材质成本。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/optimization-and-development-best-practices-for-mobile-projects-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

不要直接将编辑器中的 PC Shader 指令数量当成 Android 真机性能。

---

## 18.5 GPU 专业分析工具

| 工具 | 用途 |
|---|---|
| Unreal Insights | CPU、GPU 时间线和卡顿分析 |
| RenderDoc | 抓帧、Draw Call、纹理、Shader 调试 |
| NVIDIA Nsight Graphics | NVIDIA GPU 深度性能分析 |
| Radeon GPU Profiler | AMD GPU 执行分析 |
| Radeon GPU Analyzer | Shader 编译和寄存器分析 |
| Arm Performance Studio | Mali GPU 性能分析 |
| Mali Offline Compiler | Mali Shader 静态成本分析 |
| Snapdragon Profiler | 高通移动平台性能分析 |
| Xcode GPU Frame Capture | Apple GPU 分析 |

重点关注：

- ALU 利用率。
- 纹理单元利用率。
- 显存带宽。
- Cache Miss（缓存未命中）。
- Fragment 数量。
- 寄存器占用。
- Wave Occupancy。
- 分支发散。
- GPU 等待时间。

---

# 十九、如何判断 Shader 到底卡在哪里？

## 19.1 判断 CPU 瓶颈还是 GPU 瓶颈

假设 `stat unit` 显示：

| 指标 | 耗时 |
|---|---:|
| Frame | 25 ms |
| Game | 6 ms |
| Draw | 8 ms |
| GPU | 24 ms |

说明 GPU 是主要可疑瓶颈。

如果：

| 指标 | 耗时 |
|---|---:|
| Frame | 25 ms |
| Game | 24 ms |
| Draw | 8 ms |
| GPU | 10 ms |

此时应该优先分析 Game Thread。

还要排除垂直同步、帧率限制和线程等待造成的影响。

---

## 19.2 通过降低分辨率判断像素瓶颈

执行：

```text
r.ScreenPercentage 50
```

假设实际内部渲染宽高均降低一半。

### 情况一

| 指标 | 100% | 50% |
|---|---:|---:|
| GPU | 24 ms | 11 ms |

说明瓶颈很可能与屏幕像素数量相关。

重点检查：

- Pixel Shader。
- Overdraw。
- 后处理。
- 屏幕空间光照。
- Render Target 带宽。
- 半透明混合。

### 情况二

| 指标 | 100% | 50% |
|---|---:|---:|
| GPU | 24 ms | 22 ms |

则需要重点检查：

- 顶点处理。
- 几何体数量。
- WPO。
- 固定分辨率阴影。
- 独立于屏幕分辨率的 Compute Shader。

UE 官方也建议通过比较不同 Screen Percentage 的性能来判断渲染分辨率对 GPU 成本的影响。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/temporal-super-resolution-in-unreal-engine?utm_source=chatgpt.com)

需要确认动态分辨率、TSR 等功能是否影响了实际内部渲染尺寸。

---

## 19.3 如何区分 ALU、纹理采样与带宽瓶颈？

| 瓶颈 | 常见表现 | 对照实验 |
|---|---|---|
| ALU 计算瓶颈 | 数学运算复杂 | 简化光照、噪声、数学函数 |
| Texture 采样瓶颈 | 多层纹理及依赖读取 | 用常量替代部分纹理采样 |
| Bandwidth 带宽瓶颈 | 大量 RT 读写、高分辨率 | 降低纹理或 RT 精度与尺寸 |
| Overdraw 瓶颈 | 半透明重叠严重 | 关闭部分粒子、缩小覆盖范围 |
| Vertex 顶点瓶颈 | 高密度模型、复杂 WPO | 降低模型 LOD、关闭风摆 |
| 分支瓶颈 | 大量不一致分支 | 简化条件、测试统一分支 |
| 寄存器瓶颈 | Occupancy 低、出现 Spill | 分析最终编译代码和硬件计数器 |

每次尽量只修改一个变量，保持相同摄像机、战斗流程、设备温度和渲染配置。

---

# 二十、动作游戏实际优化案例

以下为模拟项目案例，用于说明排查和优化方法，数据并非《鸣潮》的内部实测结果。

## 案例一：Boss 释放大招时掉帧

### 问题描述

- 平时运行 60 FPS。
- Boss 释放大招时下降到 35 FPS 左右。
- 技能结束后恢复正常。

### 第一步：分析 GPU 耗时

假设得到以下简化统计。

| 渲染阶段 | 平时 | 大招期间 |
|---|---:|---:|
| Base Pass | 3.2 ms | 3.5 ms |
| Shadow | 2.0 ms | 2.5 ms |
| Lighting | 2.5 ms | 2.8 ms |
| Translucency | 1.5 ms | 10.5 ms |
| Post Process | 2.0 ms | 5.0 ms |
| 其他 | 2.0 ms | 4.0 ms |
| 总计 | 13.2 ms | 28.3 ms |

可以发现主要问题为：

- Translucency（半透明）。
- Post Process（后处理）。

### 第二步：检查 Shader Complexity

发现：

- 技能中心区域大面积白色。
- 多个火焰粒子互相叠加。
- 大量透明空白区域。
- 三层屏幕扭曲。
- 多次径向模糊。

### 第三步：实施优化

| 项目 | 优化前 | 优化后示例 |
|---|---|---|
| 火焰粒子 | 500 | 220 |
| 材质纹理采样 | 8 次 | 4 次 |
| 扭曲层数 | 3 | 1 |
| 粒子边界 | 完整矩形 | Cutout |
| 径向模糊 | 全分辨率 | 半分辨率 |
| 模糊采样 | 24 次 | 8 次 |
| 队友技能 | 完整效果 | 分级简化 |

### 第四步：复测

假设优化后：

| 指标 | 优化前 | 优化后 |
|---|---:|---:|
| Translucency | 10.5 ms | 4.0 ms |
| Post Process | 5.0 ms | 2.5 ms |
| GPU 总时间 | 28.3 ms | 16.2 ms |
| GPU 理论帧率 | 35.3 FPS | 61.7 FPS |

60 FPS 的单帧预算为：

\[
\frac{1000}{60}=16.67ms
\]

此时 GPU 时间进入目标预算。

---

## 案例二：草地场景 GPU 耗时过高

### 问题原因

- 草地使用大量 Masked 材质。
- 每株草都进行 WPO 风摆。
- 远距离草地仍执行完整动态计算。
- 大量细小三角形。
- 草地参与动态阴影绘制。
- VSM 缓存持续失效。

### 优化方案

| 优化项 | 具体做法 |
|---|---|
| 草地面片 | 减少无效透明面积 |
| LOD | 远距离降低几何密度 |
| WPO | 远距离关闭 |
| 风摆计算 | 简化噪声与三角函数 |
| 遮罩纹理 | 合理压缩、使用 MipMap |
| 阴影 | 限制远处草地动态阴影 |
| 顶点颜色 | 控制草根、草尖摆动权重 |
| 实例管理 | 使用合适的植被实例化和剔除 |

重点需要同时检查 Base Pass、Depth Pass、Shadow Depths，而不能只查看草地材质的 PS 指令数量。

---

## 案例三：二次元角色 Shader 过于复杂

假设角色材质包含：

- BaseColor。
- Normal。
- 阴影 Ramp。
- SDF 脸部阴影。
- 双层高光。
- 各向异性头发高光。
- 边缘光。
- 自发光。
- 溶解。
- 受击闪白。
- 武器流光。

如果所有角色、所有距离都执行完整计算，将造成大量额外工作。

### 按距离进行材质分级

| 功能 | 近景角色 | 中景角色 | 远景角色 |
|---|---|---|---|
| 基础颜色 | 保留 | 保留 | 保留 |
| 卡通阴影 | 完整 | 简化 | 简化 |
| 法线贴图 | 完整 | 简化 | 可关闭 |
| SDF 脸部阴影 | 保留 | 视情况 | 关闭 |
| 头发高光 | 双层 | 单层 | 简化 |
| 边缘光 | 完整 | 简化 | 关闭 |
| 描边 | 完整 | 简化 | 视情况 |
| 溶解 | 按需 | 按需 | 简化 |
| 装饰流光 | 保留 | 减少 | 关闭 |

UE5 中，可通过不同 LOD 的材质配置、材质质量等级、独立简化材质等方式实现。

---

# 二十一、PC 与移动端 Shader 优化区别

| 优化方向 | PC | 移动端 |
|---|---|---|
| 数学计算 | 关注高成本计算 | 对复杂运算更加敏感 |
| 纹理采样 | 关注缓存与带宽 | 严格控制采样和带宽 |
| FP16 | 根据 GPU 测试 | 重点考虑 |
| 半透明 | 控制覆盖面积 | 高优先级控制 |
| Overdraw | 重要 | 非常重要 |
| Render Target | 控制数量和格式 | 尤其关注内存读写 |
| 后处理 | 高低质量分级 | 尽量减少全屏 Pass |
| WPO | 控制重复执行 | 严格限制复杂度 |
| Shader 变体 | 控制编译和 PSO | 同时考虑包体和兼容性 |
| 功耗 | 关注性能与利用率 | 关注发热和持续性能 |

移动端很多 GPU 采用 Tile-Based Rendering（基于分块的渲染架构），会将屏幕划分成多个小块，尽量在片上存储中完成渲染。

因此移动端尤其需要注意：

- 大量半透明叠加。
- 频繁读写中间 Render Target。
- 不必要的场景颜色读取。
- 高精度 HDR 缓冲区。
- 多次全屏后处理。
- 复杂 Masked 材质。
- 大面积屏幕扭曲。

同时应使用真机长时间战斗测试，观察发热降频后的稳定帧率。

---

# 二十二、Shader 优化的常见误区

| 常见误区 | 正确理解 |
|---|---|
| Shader 节点越少越好 | 需要查看编译后的实际代码 |
| Shader 指令越少一定越快 | 还受到采样、带宽、寄存器等影响 |
| 所有 if 都应该使用 lerp | 昂贵的统一分支可能更高效 |
| Static Switch 越多越好 | 可能造成 Shader 变体爆炸 |
| 材质实例一定能够减少 Draw Call | 还取决于几何体、状态和实例化条件 |
| 透明度为 0 就没有性能开销 | 相关片元计算通常已经执行 |
| Masked 一定比半透明便宜 | 需要考虑裁剪、覆盖面积、深度阶段 |
| Half 一定比 Float 快一倍 | 取决于 GPU 和编译器 |
| Shared Sampler 可以减少采样次数 | 它主要减少独立采样器状态 |
| 使用 Custom HLSL 一定更快 | 可能阻碍 UE 材质编译器的部分优化 |
| WPO 只影响顶点着色器 | 还可能影响阴影以及缓存 |
| Shader 编译完成就不会卡顿 | 仍可能发生 PSO 创建与资源初始化 |
| 粒子数量越少一定越快 | 还要关注覆盖面积和叠加层数 |
| GPU Occupancy 越高越好 | 需要结合访存与计算吞吐量判断 |

特别是 UE 材质 Custom 节点，Epic 提醒自定义表达式可能影响材质系统进行常量折叠的能力。因此，普通材质节点能够方便表达的计算，不必为了性能盲目改成 Custom HLSL。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/custom-material-expressions-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

---

# 二十三、Shader 性能优化高频面试题及答案

## 1. Shader 性能优化有哪些常见手段？★★★★★

**参考回答**

我通常从以下几个方面进行 Shader 优化：

1. 减少 Shader 执行次数，例如利用 Early-Z、减少 Overdraw、降低无效像素覆盖。
2. 降低单次执行成本，例如简化数学运算、减少复杂光照计算。
3. 减少纹理采样，通过通道合并、MipMap 和采样结果复用优化访存。
4. 将适合插值的逐像素计算移动到顶点着色器。
5. 减少分支发散，合理使用静态分支与动态分支。
6. 根据平台降低计算精度和寄存器压力。
7. 控制 Shader 变体数量，提前进行 PSO 缓存。
8. 结合 GPU Profiler 和真机性能数据验证优化效果。

---

## 2. 为什么像素着色器通常比顶点着色器更需要优化？★★★★★

因为像素着色器的执行次数与屏幕分辨率、覆盖面积和 Overdraw 密切相关。

一个只有几千个顶点的模型，近距离可能覆盖数百万个屏幕像素。

将适合插值的计算移动到顶点阶段，可以显著降低重复计算量。

但是高密度网格、远景小三角形、复杂 WPO 等场景也可能受到顶点处理能力限制。

---

## 3. GPU 为什么不喜欢 if？★★★★★

GPU 通常以 Warp 或 Wave 为单位并行执行线程。

如果同一个执行组中的线程进入不同分支，GPU 可能需要分别执行不同路径，并对部分线程进行屏蔽，导致线程利用率下降。

这称为 Branch Divergence（分支发散）。

如果所有线程的条件一致，则动态分支仍然可能带来明显收益。

---

## 4. lerp 一定比 if 快吗？★★★★★

不一定。

`lerp` 适合简单数值和颜色选择。

如果两个输入都涉及大量计算、纹理采样，使用 `lerp` 可能导致两个输入都被计算。

当条件一致且某条路径成本较高时，真实的动态分支可能更合适。

---

## 5. 为什么半透明材质开销大？★★★★★

主要原因包括：

- 通常不写入主场景深度。
- 多层透明物体难以互相遮挡剔除。
- 需要执行颜色混合。
- 容易造成大量重复着色。
- 可能涉及额外的排序和场景颜色读取。
- 增加渲染目标读写压力。

因此，技能特效优化要优先检查半透明覆盖面积和叠加层数。

---

## 6. 如何优化角色材质的纹理采样？★★★★★

- 将 AO、粗糙度、金属度合并为 ORM。
- 合并边缘光、自发光等区域遮罩。
- 复用已有采样结果。
- 使用合理的纹理分辨率。
- 使用 MipMap 和纹理流送。
- 减少连续依赖纹理读取。
- 远距离关闭不必要的细节纹理。

---

## 7. Static Switch 有什么优缺点？★★★★★

Static Switch 在编译阶段确定使用的分支，可以移除无用代码，降低运行时 Shader 成本。

缺点是不同静态参数组合会产生额外 Shader 变体，可能导致编译时间、包体、资源管理和 PSO 数量增加。

因此适合稳定的材质功能配置，频繁变化的运行时参数通常使用动态参数。

---

## 8. Shader Complexity 全是绿色，为什么 GPU 还是很慢？★★★★★

Shader Complexity 主要反映指令数量估计。

它不能完整反映：

- 纹理缓存未命中。
- 显存带宽瓶颈。
- 动态循环。
- GPU 寄存器压力。
- 顶点处理开销。
- 阴影渲染。
- Compute Shader。
- 后处理和其他渲染阶段。

需要结合 `stat gpu`、Unreal Insights 以及硬件性能分析工具继续定位。

---

## 9. 为什么大量小三角形会影响 Shader 性能？★★★★

传统硬件通常以 2 × 2 像素 Quad 组织片元计算。

当三角形很小时，一个 Quad 中可能只有一个有效片元，其他线程作为辅助计算线程参与工作。

这会降低有效片元比例，同时增加图元处理压力。

可以通过 LOD、HLOD、简化网格以及适用情况下的 Nanite 进行优化。

---

## 10. 为什么第一次释放技能会卡顿？★★★★★

可能涉及资源加载、纹理上传、Niagara 初始化、Shader 代码加载以及 PSO 首次创建。

即使 Shader 已经离线编译，运行时仍然可能需要创建对应的图形管线状态对象。

解决方案包括异步资源加载、技能预热、PSO Precaching、实际 PSO 收集和缓存覆盖率验证。

---

## 11. 如何优化开放世界草地 Shader？★★★★★

- 使用简单的 Masked 材质。
- 减少透明空白区域。
- 简化 WPO 风摆。
- 使用顶点颜色控制风摆权重。
- 远距离关闭 WPO。
- 降低草地 LOD。
- 控制动态阴影范围。
- 减少 VSM 缓存失效。
- 使用共享全局风力参数。

---

## 12. Shader 中寄存器使用过多有什么影响？★★★★

GPU 的寄存器资源有限。

当每个线程占用过多寄存器时，GPU 能够同时驻留的 Wave 数量可能下降，导致隐藏纹理读取和访存延迟的能力降低。

严重时还会发生 Register Spilling，产生额外的存储访问。

优化时应关注寄存器分配结果、变量生命周期、循环展开程度以及实际 Occupancy。

---

## 13. 如何判断是 Shader 计算瓶颈还是带宽瓶颈？★★★★★

我会先使用 GPU Profiler 定位具体 Pass，然后进行对照实验。

- 简化数学计算后耗时明显下降，可能是 ALU 瓶颈。
- 减少纹理采样后耗时下降，可能是纹理访问瓶颈。
- 降低 Render Target 分辨率或者格式精度后改善，可能与带宽相关。
- 减少粒子覆盖后改善，可能是 Overdraw 或填充率瓶颈。

最后结合目标 GPU 的硬件性能计数器验证判断。

---

# 二十四、面试前重点记忆总结

如果面试官问：

> 在 UE5 动作游戏项目中，你是如何进行 Shader 性能优化的？

可以按照以下思路回答。

**首先，我会通过 `stat unit`、`stat gpu` 和 Unreal Insights 确认 GPU 瓶颈，并定位具体渲染阶段。**

对于 Shader 本身，主要从五个方面优化：

- **减少执行次数**，利用 Early-Z、LOD、降低 Overdraw、控制技能特效覆盖范围。
- **减少计算量**，简化复杂数学函数，将适合插值的计算移动到 VS，提前处理不随像素变化的数据。
- **优化纹理和带宽**，使用通道合并、MipMap、合理压缩、降低依赖采样和 Render Target 读写。
- **提高 GPU 并行效率**，减少分支发散，控制寄存器压力，合理使用 FP16。
- **优化工程层面的 Shader 管理**，控制 Static Switch 和 Shader Permutation 数量，通过 PSO 预缓存解决首次释放技能卡顿。

对于动作游戏，我会额外重点关注 **Niagara 半透明特效、角色 NPR 材质、植被 WPO、虚拟阴影缓存和大招全屏后处理**。

最后在目标设备上进行相同场景、相同画质的前后对比，使用 GPU 毫秒耗时、战斗峰值帧时间、画面质量以及移动端持续运行表现验证优化收益。
