# 一、什么是 NPR 卡通渲染

**NPR（Non-Photorealistic Rendering，非真实感渲染）**，是一类以艺术风格表达为主要目标的渲染技术。

在游戏开发中，常见的二次元、动漫、手绘、水墨、漫画等渲染风格，都属于 NPR 的范畴。

其中，二次元动作游戏最常用的是：

- **Toon Shading（卡通着色）**
- **Cel Shading（赛璐璐着色）**

例如《鸣潮》《原神》《崩坏：星穹铁道》《绝区零》《罪恶装备》等游戏，都可以作为学习风格化角色渲染的视觉参考。

下面以**UE5 二次元动作游戏客户端开发**为背景，重点讲解其底层数学原理、Shader 实现、渲染管线以及面试常见问题。涉及具体商业游戏时，以通用技术方案为例，不推断其未公开的内部实现。

---

# 二、NPR 的核心技术体系

| 技术 | 中文名称 | 主要作用 | 面试建议优先级 |
|---|---|---|---|
| Toon Diffuse | 卡通漫反射 | 实现明暗分层 | ★★★★★ |
| Ramp Texture | 渐变映射贴图 | 控制明暗颜色和过渡 | ★★★★★ |
| Half Lambert | 半兰伯特光照 | 扩展光照控制范围 | ★★★★★ |
| Toon Specular | 卡通高光 | 实现块状高光 | ★★★★★ |
| Outline | 描边 | 实现动漫轮廓线 | ★★★★★ |
| Rim Lighting | 边缘光 | 突出角色轮廓 | ★★★★★ |
| Face SDF | 面部距离场及阈值阴影 | 控制二次元脸部阴影 | ★★★★★ |
| Normal Editing | 法线编辑 | 优化明暗区域形状 | ★★★★★ |
| Hair Shading | 头发渲染 | 实现发丝高光、光带 | ★★★★ |
| MatCap | 材质捕获贴图 | 模拟风格化金属反射 | ★★★★ |
| Light Map / Mask | 光照控制贴图 | 分区域控制材质表现 | ★★★★★ |
| Shadow Map | 阴影贴图 | 实现物体遮挡投影 | ★★★★★ |
| Custom Shading Model | 自定义着色模型 | 实现引擎级卡通光照 | ★★★★★ |
| Post Processing | 屏幕后处理 | 描边、调色、画面统一 | ★★★★ |

以上优先级是针对 UE 游戏客户端岗位的学习建议，并非统计数据。

## 2.1 先直观看一下卡通渲染的效果

拖动下面的光源方位和明暗阈值，观察连续光照如何变成卡通明暗分区，并尝试关闭右侧球体的高光、边缘光和描边。



建议重点观察三个现象：

1. 连续漫反射的亮度随表面朝向连续变化。
2. 卡通漫反射将连续亮度划分为有限的颜色区域。
3. 高光、边缘光、描边能够进一步强化形体和材质特征。

这就是最基础的卡通渲染思路。

---

# 三、PBR 与 NPR 的区别

PBR 是 Physically Based Rendering，即基于物理的渲染。

NPR 更强调美术对最终画面表现的控制。

| 对比项 | PBR 物理渲染 | NPR 卡通渲染 |
|---|---|---|
| 核心目标 | 物理可信性 | 艺术表现力 |
| 漫反射 | 通常连续变化 | 经常进行明暗分层 |
| 高光 | 微表面 BRDF 等模型 | 块状、条状、手绘高光 |
| 阴影 | 根据光照和遮挡计算 | 可以通过贴图主动控制 |
| 法线 | 尽可能符合表面形状 | 经常人为修改 |
| 边缘光 | 基于反射和光照关系 | 可以人为强化 |
| 描边 | 通常不需要 | 经常使用 |
| 面部 | 真实几何和皮肤散射 | 阈值阴影、特殊法线 |
| 能量守恒 | 通常需要考虑 | 可以根据美术需求调整 |
| 光照颜色 | 根据光源与环境计算 | 可由美术指定亮暗配色 |

需要注意，**PBR 和 NPR 可以结合使用。**

例如，一款二次元开放世界动作游戏可以采用以下设计：

- 角色皮肤使用卡通渲染。
- 角色头发使用自定义高光。
- 武器使用风格化 PBR。
- 场景使用 PBR 和全局光照。
- 最终通过后处理统一画面风格。

《Hi-Fi RUSH》的公开 GDC 技术分享就展示了卡通渲染与延迟渲染、动态阴影、环境光遮蔽、全局光照、SSR 等技术结合的实践。[media.gdcvault.com](https://media.gdcvault.com/gdc2024/Slides/GDC%2Bslide%2Bpresentations/Tanaka_Kosuke_3D_Toon_Rendering.pdf?utm_source=chatgpt.com#page=124)

---

# 四、卡通漫反射（Toon Diffuse）★★★★★

这是整个 NPR 最核心的知识点。

## 4.1 回顾 Lambert 漫反射

标准 Lambert 漫反射的简化公式：

\[
C_{diffuse}=C_{base}\cdot C_{light}\cdot \max(0,N\cdot L)
\]

各参数含义：

| 参数 | 含义 |
|---|---|
| \(N\) | 表面单位法线 |
| \(L\) | 表面指向光源的单位向量 |
| \(C_{base}\) | 物体基础颜色 |
| \(C_{light}\) | 光源颜色及强度 |
| \(N\cdot L\) | 法线与光照方向的点积 |

这里省略了物理模型中的部分归一化系数。

因为：

\[
N\cdot L=\cos\theta
\]

所以表面越朝向光源，得到的光照越强。

| 夹角 | N·L | Lambert 亮度 |
|---|---:|---:|
| 0° | 1.000 | 1.000 |
| 30° | 0.866 | 0.866 |
| 60° | 0.500 | 0.500 |
| 90° | 0.000 | 0.000 |
| 120° | -0.500 | 0.000 |
| 180° | -1.000 | 0.000 |

HLSL 实现：

```hlsl
// 表面世界空间法线
float3 N = normalize(WorldNormal);

// 表面指向光源的方向
float3 L = normalize(LightDirection);

// 计算漫反射强度
float NdotL = saturate(dot(N, L));

// 最终漫反射颜色
float3 Diffuse = BaseColor * LightColor * NdotL;
```

这种光照具有连续的明暗渐变。

而二次元角色通常希望出现明显的亮面、暗面分界。

---

## 4.2 使用 Step 实现二分光照

最简单的卡通渲染方式，就是对漫反射进行阈值判断。

\[
D=
\begin{cases}
1 & N\cdot L\geq T\\
0 & N\cdot L<T
\end{cases}
\]

其中 \(T\) 是美术指定的明暗阈值。

假设阈值为 0.3。

| N·L | 普通漫反射 | 卡通亮面权重 |
|---|---:|---:|
| 1.0 | 1.0 | 1 |
| 0.8 | 0.8 | 1 |
| 0.5 | 0.5 | 1 |
| 0.3 | 0.3 | 1 |
| 0.2 | 0.2 | 0 |
| 0.1 | 0.1 | 0 |
| -0.5 | 0 | 0 |

Shader 实现：

```hlsl
// 计算光照点积
float NdotL = dot(N, L);

// 明暗分界阈值
float Threshold = 0.3;

// 大于等于阈值返回1，否则返回0
float LightMask = step(Threshold, NdotL);

// 亮面颜色
float3 BrightColor = BaseColor;

// 暗面颜色，由美术控制
float3 ShadowColor = BaseColor * float3(0.65, 0.55, 0.75);

// 根据明暗权重选择颜色
float3 FinalColor = lerp(
    ShadowColor,
    BrightColor,
    LightMask
);
```

其中：

```hlsl
lerp(A, B, T)
```

等价于：

\[
A(1-T)+BT
\]

- T = 0，返回暗面颜色。
- T = 1，返回亮面颜色。
- T = 0.5，返回两者的中间颜色。

### 为什么暗面不直接使用黑色？

因为二次元画面需要保留颜色信息。

例如：

- 白色衣服的暗面可以偏蓝紫色。
- 皮肤的暗面可以偏暖红色。
- 金色武器的暗面可以偏棕色。
- 黑色头发的亮面可以偏蓝色。

如果直接将漫反射乘以 0，大量区域会变成纯黑，丢失材质细节。

---

## 4.3 使用 SmoothStep 柔化明暗边界

直接使用 Step 存在一个问题。

当角色移动或光源旋转时，某个像素的光照可能发生以下变化：

| 帧 | N·L | Step 输出 |
|---|---:|---:|
| 第1帧 | 0.299 | 0 |
| 第2帧 | 0.301 | 1 |
| 第3帧 | 0.298 | 0 |
| 第4帧 | 0.302 | 1 |

即使光照变化非常小，像素也会在亮面和暗面之间反复跳变。

容易产生：

- 阴影边缘锯齿。
- 角色移动时光照闪烁。
- 远距离阴影不稳定。
- TAA、TSR 历史画面残留。

因此可以使用 SmoothStep。

```hlsl
float Threshold = 0.3;

// 明暗边界过渡半宽
float Softness = 0.03;

float LightMask = smoothstep(
    Threshold - Softness,
    Threshold + Softness,
    NdotL
);

float3 FinalColor = lerp(
    ShadowColor,
    BrightColor,
    LightMask
);
```

SmoothStep 的数学原理：

\[
t=saturate\left(\frac{x-a}{b-a}\right)
\]

\[
smoothstep(a,b,x)=t^2(3-2t)
\]

这样就能在明暗边界附近形成平滑过渡。

### 进一步优化：使用 fwidth

固定的 Softness 无法保证不同模型距离、曲率和分辨率下的边界宽度一致。

可以利用屏幕空间导数进行自适应处理。

```hlsl
float NdotL = dot(N, L);

// 光照值在相邻像素之间的变化幅度
float Width = max(fwidth(NdotL) * 0.5, 0.0001);

// 禁止过渡过窄
Width = max(Width, MinSoftness);

// 自适应明暗过渡
float LightMask = smoothstep(
    Threshold - Width,
    Threshold + Width,
    NdotL
);
```

其中：

\[
fwidth(x)=|ddx(x)|+|ddy(x)|
\]

- ddx 表示屏幕水平方向的局部变化。
- ddy 表示屏幕垂直方向的局部变化。

它可以帮助减轻程序化分界线的空间锯齿，但仍需结合时间抗锯齿等方案处理运动闪烁。[Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-fwidth?utm_source=chatgpt.com)

---

## 4.4 三分光照、多级光照

实际角色可能需要三层颜色。

- 高亮区域。
- 普通亮面。
- 暗面。

例如：

```hlsl
float NdotL = dot(N, L);

// 第一层明暗分界
float Mask1 = smoothstep(
    0.15, 0.20, NdotL
);

// 第二层高亮分界
float Mask2 = smoothstep(
    0.75, 0.80, NdotL
);

// 暗面到普通亮面
float3 Color = lerp(
    ShadowColor,
    MidColor,
    Mask1
);

// 普通亮面到高亮面
Color = lerp(
    Color,
    BrightColor,
    Mask2
);
```

特点是实现简单，但当光照层级越来越多时，Shader 参数和逻辑也会越来越复杂。

这时就可以使用 Ramp Texture。

---

# 五、Ramp Texture（渐变映射贴图）★★★★★

## 5.1 Ramp 的核心原理

Ramp Texture 可以理解为一张**由美术绘制的光照颜色查找表**。

普通漫反射直接利用 N·L 计算颜色。

Ramp 则利用 N·L 计算纹理采样坐标，再从贴图中获取颜色。

```mermaid
flowchart TD
    A["模型表面法线 N"] --> C["计算 N·L"]
    B["光照方向 L"] --> C
    C --> D["映射到 0～1"]
    D --> E["作为 Ramp 纹理的 U 坐标"]
    E --> F["采样美术绘制的颜色"]
    G["基础颜色 BaseColor"] --> H["计算最终漫反射"]
    F --> H
```

假设有一张 256×1 的 Ramp 贴图。

| U 坐标 | 贴图区域 | 对应颜色 |
|---|---|---|
| 0～0.2 | 深暗面 | 深紫色 |
| 0.2～0.45 | 普通暗面 | 蓝紫色 |
| 0.45～0.5 | 明暗交界 | 偏红过渡色 |
| 0.5～0.85 | 亮面 | 浅色 |
| 0.85～1.0 | 高亮面 | 暖白色 |

只需要修改这张贴图，就可以改变光照颜色、分层数量以及明暗过渡。

---

## 5.2 为什么经常使用 Half Lambert？

普通点积范围：

\[
N\cdot L\in[-1,1]
\]

而常用的纹理采样坐标范围：

\[
UV\in[0,1]
\]

因此需要进行范围转换。

\[
HalfLambert=N\cdot L\times0.5+0.5
\]

| N·L | Lambert | Half Lambert |
|---|---:|---:|
| 1 | 1 | 1 |
| 0.5 | 0.5 | 0.75 |
| 0 | 0 | 0.5 |
| -0.5 | 0 | 0.25 |
| -1 | 0 | 0 |

普通 Lambert 会将背光面的点积全部截断为 0。

Half Lambert 保留了背光区域的方向差异，让美术能够进一步控制暗面的颜色变化。

```hlsl
float NdotL = dot(N, L);

// 将 [-1, 1] 映射到 [0, 1]
float HalfLambert = NdotL * 0.5 + 0.5;

// 构建纹理采样坐标
float2 RampUV = float2(HalfLambert, 0.5);

// 采样渐变贴图
float3 RampColor = RampTexture.Sample(
    RampSampler,
    RampUV
).rgb;

// 最终漫反射颜色
float3 Diffuse = BaseColor * RampColor;
```

部分 Half Lambert 实现还会进行平方操作：

```hlsl
HalfLambert *= HalfLambert;
```

这样会改变亮度分布。若仅用于 Ramp 查表，通常可以直接通过美术绘制的 Ramp 控制曲线。

Valve 在《Team Fortress 2》的公开渲染论文中，也介绍了通过修改 Lambert 光照并采样美术制作的一维纹理来控制着色风格的方法。[cdn.cloudflare.steamstatic.com](https://cdn.cloudflare.steamstatic.com/apps/valve/2007/NPAR07_IllustrativeRenderingInTeamFortress2.pdf?utm_source=chatgpt.com#page=4)

---

## 5.3 一张 Ramp 如何控制多个材质？

可以将不同材质的 Ramp 放在一张二维贴图的不同区域。

例如：

| 贴图行 | 对应材质 |
|---|---|
| 第0行 | 皮肤 |
| 第1行 | 头发 |
| 第2行 | 布料 |
| 第3行 | 金属 |
| 第4行 | 皮革 |
| 第5行 | 特殊装饰 |

假设一共有 6 行。

```hlsl
// 当前材质编号
float MaterialID = 2;

// 光照方向决定横坐标
float U = dot(N, L) * 0.5 + 0.5;

// 材质编号决定纵坐标
// 加0.5是为了采样对应行的中心
float V = (MaterialID + 0.5) / 6.0;

float3 RampColor = RampTexture.Sample(
    RampSampler,
    float2(U, V)
).rgb;
```

这样就可以让同一套 Shader 表现不同的材质风格。

### 项目中需要注意

- 纹理寻址通常使用 Clamp，避免首尾循环。
- 不同行之间需要防止双线性过滤串色。
- 根据需求选择 Mipmap 策略，避免远距离不同 Ramp 混合。
- 材质 ID、阈值等数据贴图应关闭 sRGB。
- 颜色 Ramp 根据其制作和编码方式设置 sRGB。

---

# 六、卡通阴影与真实投影的结合 ★★★★★

这是面试中非常容易混淆的地方。

**N·L 只能判断表面朝向，无法判断光源与表面之间有没有遮挡物。**

假设角色站在房屋下面，脸部正对太阳。

此时：

\[
N\cdot L=1
\]

但屋顶挡住了太阳，角色依然应该处于阴影中。

因此需要区分两种阴影。

## 6.1 明暗阴影与投射阴影

| 类型 | 英文 | 实现方式 | 举例 |
|---|---|---|---|
| 形体明暗 | Form Shadow | N·L、Ramp、阈值 | 身体背光的一面 |
| 投射阴影 | Cast Shadow | Shadow Map、VSM 等 | 刘海投在脸上的阴影 |
| 接触遮蔽 | Ambient Occlusion | AO、SSAO、GTAO 等 | 衣领、腋下、褶皱 |

它们解决的问题不同。

## 6.2 如何结合 Shadow Map？

假设已经从阴影系统获得了光源可见性：

```hlsl
// 1表示完全可见
// 0表示完全被遮挡
// 中间值表示部分遮挡或过滤后的阴影
float ShadowVisibility;
```

然后计算卡通明暗：

```hlsl
float NdotL = dot(N, L);

float ToonMask = smoothstep(
    Threshold - Softness,
    Threshold + Softness,
    NdotL
);

// 结合真实遮挡
float FinalLightMask = ToonMask * ShadowVisibility;

// 在暗面色和亮面色之间插值
float3 Diffuse = lerp(
    ShadowColor,
    BrightColor,
    FinalLightMask
);
```

也可以根据美术需求使用：

```hlsl
float FinalLightMask = min(
    ToonMask,
    ShadowVisibility
);
```

两种方式对于二值权重等价，对于半阴影和过渡区域的表现有所区别。

## 6.3 为什么不直接将最终颜色乘以阴影值？

例如：

```hlsl
FinalColor *= ShadowVisibility;
```

当阴影值为 0 时，会导致整个颜色变黑，包括原本应该保留的环境光、暗面颜色和部分风格化效果。

更合理的设计是：

```hlsl
// 只控制亮面和暗面之间的关系
float3 Diffuse = lerp(
    ShadowColor,
    BrightColor,
    ToonMask * ShadowVisibility
);

// 分别控制其他光照贡献
float3 FinalColor =
    Diffuse
    + Specular * ShadowVisibility
    + RimLighting
    + Emissive;
```

实际项目还可以单独控制环境光和边缘光是否受遮挡影响。

---

# 七、Face SDF 面部阴影渲染 ★★★★★

这是二次元角色渲染中非常重要的技术。

## 7.1 为什么脸部不能直接使用普通卡通光照？

假设一个二次元角色具有正常的三维面部结构。

- 鼻梁凸起。
- 眼窝凹陷。
- 嘴唇凸起。
- 下巴具有弧度。
- 脸颊具有曲面。

如果直接使用：

```hlsl
step(Threshold, dot(N, L));
```

就可能产生以下问题：

- 鼻子出现大面积三角形阴影。
- 眼窝出现不自然的黑块。
- 嘴巴附近出现碎片阴影。
- 转头时脸部阴影突然跳变。
- 面部显得过于立体，破坏二次元美术风格。

二次元美术通常希望主动设计脸部阴影的形状。

例如：

| 光照方向 | 希望得到的面部表现 |
|---|---|
| 正面光 | 脸部基本全亮 |
| 右前方45° | 左侧脸颊出现少量阴影 |
| 右侧90° | 左侧脸部大面积进入阴影 |
| 右后方135° | 大部分脸部进入阴影 |
| 正后方180° | 基本全暗，保留轮廓光 |

这时可以使用 Face SDF 或面部阴影阈值贴图。

---

## 7.2 SDF 是什么？

SDF 的全称是：

**Signed Distance Field，有符号距离场。**

对于一个二维形状，距离场存储的是每个位置到最近边界的距离，并通过正负号区分边界内外。

例如约定：

| 数值 | 含义 |
|---|---|
| 正数 | 位于亮面区域内部 |
| 0 | 位于明暗边界 |
| 负数 | 位于暗面区域内部 |

通过改变比较阈值，可以扩张或者收缩区域。

不过，二次元游戏中经常被称为 Face SDF 的技术，最终运行时使用的贴图也可能是**通过多个方向的阴影图及距离场插值生成的光照角度阈值图**。

这种贴图的像素值表示该位置何时进入阴影，与严格数学意义上的空间距离场有所区别。

---

## 7.3 面部阴影贴图如何制作？

假设美术绘制了以下角度的面部阴影。

| 光照角度 | 阴影图 |
|---|---|
| 0° | 正面光 |
| 22.5° | 轻微侧光 |
| 45° | 右前侧光 |
| 67.5° | 强侧光 |
| 90° | 正侧光 |
| 112.5° | 侧后光 |
| 135° | 后侧光 |
| 157.5° | 接近背光 |
| 180° | 完全背光 |

制作工具可以根据这些关键角度的明暗区域生成连续的阈值贴图。

```mermaid
flowchart TD
    A["美术绘制多个光照角度的阴影"] --> B["生成各角度的二值遮罩"]
    B --> C["计算距离场或进行区域插值"]
    C --> D["生成面部阴影阈值贴图"]
    D --> E["运行时采样贴图"]
    F["光源方向与头部朝向"] --> G["计算相对光照角度"]
    G --> H["比较角度与贴图阈值"]
    E --> H
    H --> I["得到面部亮面与暗面"]
```

这种方法要求同一侧光照旋转时，单个像素的明暗变化能够由所用的阈值表示。复杂的多次明暗切换需要增加贴图或使用其他表示方式。

《Hi-Fi RUSH》的 GDC 分享公开介绍了类似的面部 Threshold Map 技术，包括根据水平光照方向翻转纹理的处理方式。[media.gdcvault.com](https://media.gdcvault.com/gdc2024/Slides/GDC%2Bslide%2Bpresentations/Tanaka_Kosuke_3D_Toon_Rendering.pdf?utm_source=chatgpt.com#page=124)

---

## 7.4 运行时如何计算 Face SDF？

需要获得几个重要方向：

```hlsl
float3 FaceForward;   // 头部正前方
float3 FaceRight;     // 头部右方
float3 FaceUp;        // 头部上方
float3 LightDir;      // 指向光源的方向
```

### 第一步：将光照方向投影到头部水平面

```hlsl
// 去掉光照在头部竖直方向的分量
float3 HorizontalLight =
    LightDir - dot(LightDir, FaceUp) * FaceUp;

float LengthSq = dot(HorizontalLight, HorizontalLight);

// 防止光源恰好位于头顶时归一化零向量
float3 L = LengthSq > 0.00001
    ? HorizontalLight * rsqrt(LengthSq)
    : FaceForward;
```

目的在于让主要脸部阴影由左右方向控制，减少太阳高度变化造成的异常。

### 第二步：计算光照和脸部朝向的夹角

```hlsl
float CosAngle = clamp(
    dot(FaceForward, L),
    -1.0,
    1.0
);

// 转换为0～1范围
float Angle01 = acos(CosAngle) / PI;
```

| 相对角度 | Angle01 |
|---|---:|
| 0° | 0 |
| 45° | 0.25 |
| 90° | 0.5 |
| 135° | 0.75 |
| 180° | 1 |

### 第三步：判断光照来自左边还是右边

```hlsl
float Side = dot(FaceRight, L);

float2 FaceUV = UV;

// 假设贴图按照右侧光制作
if (Side < 0.0)
{
    // 左侧光照时水平翻转UV
    FaceUV.x = 1.0 - FaceUV.x;
}
```

这样左右对称的脸部就可以共用一张贴图。

如果角色面部存在明显的不对称结构，也可以使用左右两张贴图，或者将左右数据分别存储在 R、G 通道。

### 第四步：采样贴图并比较

假设当前贴图存储的是每个像素进入阴影的角度阈值。

```hlsl
float FaceThreshold = FaceShadowTexture.Sample(
    FaceSampler,
    FaceUV
).r;

// 当前角度越大，进入阴影的区域越多
float ShadowMask = smoothstep(
    FaceThreshold - 0.01,
    FaceThreshold + 0.01,
    Angle01
);

// 计算最终面部颜色
float3 FaceColor = lerp(
    FaceBrightColor,
    FaceShadowColor,
    ShadowMask
);
```

---

## 7.5 举一个完整的计算例子

假设当前有四个面部像素。

| 像素位置 | 阴影阈值 | 对应进入阴影角度 |
|---|---:|---:|
| 左侧脸颊 | 0.2 | 36° |
| 鼻梁附近 | 0.4 | 72° |
| 右侧脸颊 | 0.7 | 126° |
| 右侧脸部边缘 | 0.9 | 162° |

现在光源位于角色右侧 90°。

\[
Angle01=\frac{90}{180}=0.5
\]

比较结果：

| 像素位置 | 计算过程 | 最终表现 |
|---|---|---|
| 左侧脸颊 | 0.5 > 0.2 | 暗面 |
| 鼻梁附近 | 0.5 > 0.4 | 暗面 |
| 右侧脸颊 | 0.5 < 0.7 | 亮面 |
| 右侧脸部边缘 | 0.5 < 0.9 | 亮面 |

随着光源旋转，阴影按照美术设计的区域变化。

**整个过程可以脱离脸部真实几何法线对明暗分区的直接控制。**

这就是 Face SDF 技术非常适合二次元角色的原因。

---

## 7.6 角色转头时如何处理？

这也是一个很常见的项目问题。

假设角色身体朝向前方，但是正在播放转头动画。

此时如果使用：

```cpp
Character->GetActorForwardVector();
```

计算脸部方向，就会出现身体方向和头部方向不一致的问题。

正确的方案是获取头部骨骼或者头部 Socket 的世界变换。

```cpp
// 获取头部Socket世界空间变换
FTransform HeadTransform =
    GetMesh()->GetSocketTransform(
        TEXT("FaceDirection"),
        RTS_World
    );

// 假定该Socket的X轴朝前
FVector FaceForward =
    HeadTransform.GetUnitAxis(EAxis::X);

// Y轴朝右
FVector FaceRight =
    HeadTransform.GetUnitAxis(EAxis::Y);

// Z轴朝上
FVector FaceUp =
    HeadTransform.GetUnitAxis(EAxis::Z);
```

然后传递给材质。

```cpp
// 将头部方向传递给动态材质实例
FaceMID->SetVectorParameterValue(
    TEXT("FaceForward"),
    FLinearColor(
        FaceForward.X,
        FaceForward.Y,
        FaceForward.Z,
        0.0f
    )
);
```

实际项目需要保证：

- Socket 坐标轴与美术约定一致。
- 在骨骼姿势更新完成后读取变换。
- 使用当前头部朝向。
- 避免所有远处 NPC 每帧执行不必要的材质参数更新。

---

# 八、法线编辑（Normal Editing）★★★★★

## 8.1 为什么 NPR 经常需要修改法线？

回顾漫反射：

\[
D=N\cdot L
\]

只要修改法线 \(N\)，就可以改变光照明暗边界。

因此，即使模型的几何顶点位置完全不变，也可以让角色表现出不同的光照效果。

例如：

| 部位 | 原始法线可能产生的问题 | 修改方式 |
|---|---|---|
| 脸部 | 鼻梁、眼窝阴影碎片 | 使用平滑代理模型法线 |
| 头发 | 每个发片独立产生阴影 | 使用整体头部体积法线 |
| 裙子 | 褶皱产生大量碎阴影 | 平滑部分法线 |
| 衣服 | 小细节抢占主要明暗 | 降低局部法线影响 |
| 描边 | 硬边处外扩断裂 | 使用独立平滑法线 |

## 8.2 球形法线

假设希望头发整体看起来像一个完整的球形体积。

可以使用顶点指向球心外侧的方向作为法线。

\[
N_{sphere}=normalize(P-C)
\]

其中：

- P 是当前表面位置。
- C 是球体中心位置。

```hlsl
// 根据球心构造球形法线
float3 SphereNormal = normalize(
    WorldPosition - HeadCenter
);

// 混合原始法线和球形法线
float3 EditedNormal = normalize(
    lerp(
        OriginalNormal,
        SphereNormal,
        NormalBlend
    )
);
```

这样能够减少多个发片之间的光照割裂感。

## 8.3 法线传递

更常见的美术工作流是在 Blender、Maya 等软件中：

1. 创建一个平滑、简化的代理模型。
2. 将代理模型调整为合适的头部或身体轮廓。
3. 将代理模型的法线传递给实际渲染模型。
4. 导出模型及自定义法线。
5. UE 导入时保留相应的法线数据。

### 为什么不直接把整个模型平滑掉？

因为简化模型几何可能破坏角色轮廓和动画细节。

修改法线可以保留原本的几何外形，同时控制光照表现。

---

# 九、卡通高光（Toon Specular）★★★★★

## 9.1 回顾 Blinn-Phong 高光

Blinn-Phong 使用半程向量计算高光。

\[
H=\frac{L+V}{|L+V|}
\]

\[
Specular=\max(0,N\cdot H)^p
\]

其中：

| 参数 | 含义 |
|---|---|
| L | 表面指向光源的方向 |
| V | 表面指向摄像机的方向 |
| H | 半程向量 |
| p | 高光指数，控制高光集中程度 |

```hlsl
float3 H = normalize(L + V);

float NdotH = saturate(dot(N, H));

float Specular = pow(NdotH, Shininess);
```

普通高光具有连续渐变。

二次元角色则经常希望高光具有明确的块状边缘。

---

## 9.2 卡通高光实现

对普通高光进行阈值处理。

```hlsl
float3 H = normalize(L + V);

float NdotH = saturate(dot(N, H));

// 普通Blinn-Phong高光
float Spec = pow(NdotH, 32.0);

// 将连续高光转换为块状高光
float ToonSpec = smoothstep(
    0.45,
    0.55,
    Spec
);

// 根据贴图控制高光区域
ToonSpec *= SpecMask;

// 根据光照和遮挡限制高光
ToonSpec *= LightMask;

// 最终高光颜色
float3 Specular =
    ToonSpec * SpecColor * SpecIntensity;
```

如果只需要进行阈值比较，也可以预先将高光指数对应的阈值换算到 N·H 空间，减少逐像素 `pow` 运算。

## 9.3 不同材质的高光设计

| 材质 | 高光表现 |
|---|---|
| 皮肤 | 较弱、较柔和 |
| 库存布料、棉布 | 很弱或者关闭 |
| 丝绸 | 较宽的方向性高光 |
| 金属 | 高对比、大块反射 |
| 皮革 | 清晰、较集中的高光 |
| 头发 | 条状高光、环状光带 |
| 眼睛 | 美术绘制的固定高光与动态高光 |

因此，一个角色通常需要专门的高光遮罩贴图。

---

# 十、头发渲染（Hair Shading）★★★★

二次元头发的一个典型特征是具有明显的**高光光带**。

## 10.1 为什么头发高光呈条状？

真实发丝具有方向性。

沿头发方向和垂直头发方向的反射性质有所不同，这种现象称为：

**Anisotropic Reflection（各向异性反射）。**

普通的高光主要由法线方向决定。

各向异性高光还需要使用发丝的切线方向。

---

## 10.2 Kajiya-Kay 类高光原理

设：

- T 是发丝方向。
- H 是半程向量。

可以构造：

\[
Specular=(\sqrt{1-(T\cdot H)^2})^p
\]

当 H 与发丝方向接近垂直时，高光较强。

```hlsl
// 发丝切线方向
float3 T = normalize(HairTangent);

// 半程向量
float3 H = normalize(L + V);

// 发丝方向与半程向量的点积
float TdotH = dot(T, H);

// 计算各向异性高光
float SinTH = sqrt(
    saturate(1.0 - TdotH * TdotH)
);

float HairSpec = pow(SinTH, 64.0);

// 转换为卡通光带
HairSpec = smoothstep(
    0.4,
    0.5,
    HairSpec
);

// 通过贴图控制高光形状
HairSpec *= HairSpecMask;
```

这是简化的方向性高光实现。

---

## 10.3 美术控制的头发光带

二次元游戏也经常直接绘制高光遮罩。

例如：

```hlsl
// 通过纹理控制高光的形状
float HairMask = HairTexture.Sample(
    HairSampler,
    UV
).r;

// 根据视角稍微移动高光
float Offset = dot(V, HeadUp) * 0.05;

float2 HighlightUV = UV;
HighlightUV.y += Offset;

// 采样高光纹理
float Highlight = HighlightTexture.Sample(
    HairSampler,
    HighlightUV
).r;

float3 HairHighlight =
    HairMask * Highlight * HighlightColor;
```

实际制作中还可以叠加：

- 主高光。
- 次高光。
- 发丝破碎遮罩。
- 发梢染色。
- 边缘光。
- 头发自身遮挡。
- 刘海在脸部的投影。

这样既能保持美术设计的形状，也可以让高光随摄像机和角色运动发生变化。

---

# 十一、边缘光（Rim Lighting）★★★★★

边缘光是动作游戏中非常常见的效果。

主要作用：

- 强化角色轮廓。
- 区分角色和背景。
- 强化逆光效果。
- 提高战斗中的角色辨识度。
- 实现受击闪光、技能强化效果。

## 11.1 基于 Fresnel 的边缘光

首先计算：

\[
N\cdot V
\]

当表面正对摄像机时：

\[
N\cdot V\approx1
\]

当表面位于模型轮廓附近时：

\[
N\cdot V\approx0
\]

因此可以取反：

\[
Rim=1-\max(0,N\cdot V)
\]

再通过幂运算控制边缘光范围：

\[
Rim=(1-\max(0,N\cdot V))^p
\]

```hlsl
float3 N = normalize(WorldNormal);

float3 V = normalize(
    CameraPosition - WorldPosition
);

// 法线和视线的夹角关系
float NdotV = saturate(dot(N, V));

// 边缘光
float Rim = 1.0 - NdotV;

// 控制边缘光范围
Rim = pow(Rim, RimPower);

// 最终边缘光颜色
float3 RimLighting =
    Rim * RimColor * RimIntensity;
```

注意，这里使用的是类似 Fresnel 的艺术化近似，并非完整的物理菲涅耳公式。

| RimPower | 表现 |
|---:|---|
| 1 | 范围很宽 |
| 2 | 较宽 |
| 4 | 较集中 |
| 8 | 较细 |
| 16 | 非常细 |

---

## 11.2 卡通边缘光

可以进一步进行阈值处理。

```hlsl
float Rim = 1.0 - saturate(dot(N, V));

float ToonRim = smoothstep(
    0.65,
    0.70,
    Rim
);

float3 RimColorResult =
    ToonRim * RimColor;
```

这样可以产生比较明确的边缘亮色区域。

## 11.3 方向性边缘光

如果只使用 Fresnel，整个角色轮廓都会发光。

为了让边缘光和光照方向产生联系，可以加入 N·L。

```hlsl
float Rim = pow(
    1.0 - saturate(dot(N, V)),
    4.0
);

// 只允许朝向指定光源的一侧出现边缘光
float DirectionMask = smoothstep(
    -0.1,
    0.3,
    dot(N, L)
);

float3 RimLighting =
    Rim
    * DirectionMask
    * RimColor
    * RimIntensity;
```

## 11.4 Fresnel 边缘光有什么缺点？

它依赖模型法线。

如果角色存在大量褶皱、头发、盔甲等结构，内部法线也可能与视线接近垂直。

结果就是角色内部出现大量不需要的发光区域。

解决方式包括：

- 使用平滑法线。
- 使用 RimMask 遮罩。
- 限制光照方向。
- 使用屏幕空间深度边缘光。

---

# 十二、屏幕空间深度边缘光（Depth Rim）

这种方案可以与前面学习过的 Depth Buffer 联系起来。

## 12.1 基本原理

假设当前像素属于角色肩膀。

- 当前像素的线性深度为 3 米。
- 沿屏幕空间法线方向偏移几个像素。
- 偏移后采样到背景墙壁，深度为 10 米。

那么深度差为：

\[
\Delta Depth=10-3=7
\]

说明当前像素很可能靠近角色轮廓。

而角色内部相邻像素通常深度差较小。

## 12.2 Shader 实现

以下是能够访问场景深度的渲染阶段中的示意代码。

```hlsl
// 当前像素的线性深度
float DepthCenter = GetLinearDepth(UV);

// 获取视图空间法线
float3 ViewNormal = GetViewNormal(UV);

// 投影到屏幕平面
float2 Dir = ViewNormal.xy;

// 防止归一化零向量
Dir /= max(length(Dir), 0.0001);

// 偏移若干像素
float2 OffsetUV =
    UV + Dir * RimWidth * InvViewSize;

// 获取偏移后的线性深度
float DepthOffset = GetLinearDepth(OffsetUV);

// 判断是否存在明显深度差
float DepthDiff = DepthOffset - DepthCenter;

// 计算边缘光遮罩
float DepthRim = smoothstep(
    0.05,
    0.15,
    DepthDiff
);

// 最终边缘光
float3 RimLighting = DepthRim * RimColor;
```

上面示例假设深度单位为米。UE 项目中应根据实际线性深度单位、坐标方向和渲染分辨率进行换算。

### Fresnel 和 Depth Rim 对比

| 对比项 | Fresnel | Depth Rim |
|---|---|---|
| 依赖数据 | 法线、视线 | 深度、屏幕坐标 |
| 性能开销 | 较低 | 额外深度采样 |
| 内部误亮 | 较容易出现 | 通常较少 |
| 像素宽度控制 | 相对困难 | 比较容易 |
| 背景影响 | 较小 | 较大 |
| 屏幕边缘问题 | 较少 | 需要处理 |
| 适用场景 | 通用角色、技能 | 高质量角色轮廓 |

---

# 十三、描边（Outline）★★★★★

描边是二次元渲染中最经典的技术之一。

常见实现有以下几种：

| 方案 | 英文 | 核心原理 |
|---|---|---|
| 反向外壳描边 | Inverted Hull | 模型沿法线外扩并渲染背面 |
| 深度描边 | Depth Outline | 检测相邻像素深度差 |
| 法线描边 | Normal Outline | 检测相邻像素法线差 |
| 模板描边 | Stencil Outline | 检测指定对象的模板边界 |
| 手绘描边 | Texture Outline | 在线条贴图中绘制细节 |

其中最常问的是前两种。

---

# 十四、反向外壳描边（Inverted Hull）★★★★★

## 14.1 核心原理

对同一个模型进行两次绘制。

### 第一次绘制

正常渲染角色。

### 第二次绘制

1. 将模型顶点沿法线向外扩张。
2. 剔除正面三角形。
3. 只绘制背面三角形。
4. 使用深色材质。
5. 利用深度测试隐藏被原模型遮挡的部分。

最终只有扩张后超出原模型轮廓的部分可见。

```mermaid
flowchart TD
    A["原始角色模型"] --> B["正常渲染角色"]
    A --> C["沿平滑法线外扩顶点"]
    C --> D["剔除正面三角形"]
    D --> E["背面输出描边颜色"]
    B --> F["深度测试与颜色合成"]
    E --> F
    F --> G["得到角色外轮廓线"]
```

## 14.2 顶点着色器实现

\[
P'=P+N\times Width
\]

```hlsl
// 原始顶点世界空间位置
float3 Position = WorldPosition;

// 外扩方向
float3 Normal = normalize(WorldNormal);

// 沿法线向外扩张
float3 OutlinePosition =
    Position + Normal * OutlineWidth;

// 转换到裁剪空间
float4 ClipPosition = mul(
    ViewProjectionMatrix,
    float4(OutlinePosition, 1.0)
);
```

像素着色器直接输出描边颜色。

```hlsl
return float4(OutlineColor, 1.0);
```

渲染状态通常需要：

```cpp
CullMode = Front;       // 剔除正面
DepthTest = Enabled;    // 开启深度测试
```

深度写入和渲染顺序则根据具体实现配置。

---

## 14.3 问题一：为什么距离越远，描边越细？

因为世界空间外扩使用的是固定的空间距离。

假设角色外扩 1 厘米。

- 摄像机距离角色 1 米时，描边可能占多个像素。
- 摄像机距离角色 10 米时，描边可能不足一个像素。

这是透视投影造成的。

### 解决方式：裁剪空间外扩

在 Clip Space 中按照目标像素宽度偏移。

```hlsl
// 顶点的裁剪空间位置
float4 ClipPos = WorldToClip(PositionWS);

// 法线投影得到的屏幕方向
float2 ScreenDir = ProjectNormalToScreen(NormalWS);

ScreenDir /= max(length(ScreenDir), 0.0001);

// 将像素宽度转换成NDC偏移
float2 NDCOffset =
    ScreenDir * OutlinePixelWidth * 2.0 / ViewSize;

// 乘以W抵消后续透视除法
ClipPos.xy += NDCOffset * ClipPos.w;
```

因为 GPU 后续会进行透视除法：

\[
P_{ndc}=\frac{P_{clip}}{w}
\]

所以提前乘以 \(w\)，能够抵消透视除法对该偏移量的影响。

这是实现近似固定屏幕像素宽度描边的关键。

实际计算屏幕方向时还需要考虑投影矩阵、宽高比以及视口坐标方向。

---

## 14.4 问题二：为什么描边会断裂？

这是一个非常经典的面试问题。

假设立方体的一个角点实际上存在三个顶点。

虽然它们的位置相同，但是因为硬边或者 UV 接缝，法线不同。

| 顶点 | 位置 | 法线 |
|---|---|---|
| A | (1,1,1) | (1,0,0) |
| B | (1,1,1) | (0,1,0) |
| C | (1,1,1) | (0,0,1) |

沿法线外扩之后：

```cpp
A = (1.1, 1.0, 1.0);
B = (1.0, 1.1, 1.0);
C = (1.0, 1.0, 1.1);
```

原本重合的三个顶点向不同方向移动，模型出现裂缝。

### 解决方案：使用平滑法线外扩

对同一位置的相关顶点法线进行平均。

\[
N_{smooth}=normalize(N_1+N_2+N_3)
\]

得到：

\[
N_{smooth}\approx(0.577,0.577,0.577)
\]

让三个顶点沿相同方向外扩。

```hlsl
float3 SmoothNormal = DecodeSmoothNormal(
    VertexColor.rgb
);

float3 OutlinePosition =
    Position + SmoothNormal * Width;
```

这些额外的平滑法线可以存储在：

- 顶点颜色。
- 额外 UV 通道。
- 独立顶点属性。

很多项目会保留两套法线：

| 法线 | 用途 |
|---|---|
| 原始着色法线 | 正常光照计算 |
| 平滑描边法线 | 描边顶点外扩 |

对于骨骼动画角色，还要正确处理额外法线在蒙皮过程中的变换。常见做法是将平滑法线编码到切线空间，在运行时利用蒙皮后的切线基进行重建。

---

## 14.5 问题三：为什么眼睛、嘴巴也出现黑色描边？

因为反向外壳并不知道哪些区域应该描边。

可以通过顶点颜色控制描边宽度。

```hlsl
// A通道表示描边宽度权重
float WidthMask = VertexColor.a;

// 最终外扩宽度
float FinalWidth = OutlineWidth * WidthMask;

float3 NewPosition =
    Position + SmoothNormal * FinalWidth;
```

例如：

| 区域 | 描边权重 |
|---|---:|
| 头发外轮廓 | 1.0 |
| 衣服外轮廓 | 1.0 |
| 脸部轮廓 | 0.5 |
| 鼻子 | 0.0 |
| 嘴巴内部 | 0.0 |
| 眼睛 | 0.0 |

这样就可以实现更接近手绘的线条。

---

# 十五、屏幕空间描边（Post Process Outline）★★★★★

## 15.1 深度描边原理

利用 Depth Buffer 中相邻像素之间的深度差异判断轮廓。

假设当前像素的线性深度为 3 米。

| 采样位置 | 深度 |
|---|---:|
| 当前像素 | 3.00 |
| 左侧像素 | 3.01 |
| 右侧像素 | 10.00 |
| 上方像素 | 3.02 |
| 下方像素 | 3.00 |

右侧深度差明显较大。

说明当前位置附近可能存在模型边界。

```hlsl
float Center = GetLinearDepth(UV);

float Left = GetLinearDepth(
    UV - float2(TexelSize.x, 0)
);

float Right = GetLinearDepth(
    UV + float2(TexelSize.x, 0)
);

float Up = GetLinearDepth(
    UV + float2(0, TexelSize.y)
);

float Down = GetLinearDepth(
    UV - float2(0, TexelSize.y)
);

// 最大深度差
float Edge = max(
    max(abs(Center - Left), abs(Center - Right)),
    max(abs(Center - Up), abs(Center - Down))
);

// 判断是否为轮廓
float Outline = step(DepthThreshold, Edge);

// 混合描边颜色
float3 FinalColor = lerp(
    SceneColor,
    OutlineColor,
    Outline
);
```

进一步可以使用 Sobel、Roberts 等边缘检测算法。

---

## 15.2 为什么需要法线描边？

深度描边有一个缺点。

两个表面的深度可能非常接近，但是它们的朝向差别很大。

例如：

- 盔甲棱角。
- 鼻梁侧面。
- 衣服折线。
- 武器切面。

此时可以通过法线差异判断边缘。

```hlsl
float3 N0 = GetWorldNormal(UV);

float3 N1 = GetWorldNormal(
    UV + float2(TexelSize.x, 0)
);

// 相同法线点积接近1
// 差异越大，结果越大
float NormalDiff = 1.0 - dot(N0, N1);

float NormalEdge = step(
    NormalThreshold,
    NormalDiff
);
```

最终将深度和法线描边进行合并。

```hlsl
float Outline = max(
    DepthEdge,
    NormalEdge
);
```

---

## 15.3 UE5 如何只给角色描边？

可以使用：

- Custom Depth（自定义深度缓冲）。
- Custom Stencil（自定义模板缓冲）。

例如为不同角色指定模板值。

| 对象 | Custom Stencil |
|---|---:|
| 玩家角色 | 1 |
| 普通敌人 | 2 |
| Boss | 3 |
| 队友 | 4 |
| 可交互道具 | 5 |

C++ 设置：

```cpp
// 开启自定义深度写入
GetMesh()->SetRenderCustomDepth(true);

// 设置模板值
GetMesh()->SetCustomDepthStencilValue(2);
```

然后在后处理材质中：

1. 采样 Custom Stencil。
2. 判断当前对象类型。
3. 检查相邻像素的模板值或深度差。
4. 根据对象类型选择描边颜色。
5. 与场景颜色进行混合。

例如：

```hlsl
float Stencil = GetCustomStencil(UV);

float3 OutlineColor = float3(0, 0, 0);

if (Stencil == 2)
{
    // 敌人红色描边
    OutlineColor = float3(1, 0, 0);
}
else if (Stencil == 4)
{
    // 队友蓝色描边
    OutlineColor = float3(0, 0.5, 1);
}
```

如果要实现外侧描边，还需要检查相邻像素的模板值，因为轮廓外侧的当前像素可能属于背景。

UE 官方后处理文档也提供了基于 Custom Depth 的物体轮廓实现，并说明了时间抗锯齿造成的轮廓抖动问题。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/post-process-materials-in-unreal-engine?utm_source=chatgpt.com)

---

## 15.4 两种主流描边的优缺点

| 对比项 | 反向外壳描边 | 屏幕空间描边 |
|---|---|---|
| 实现阶段 | 模型渲染阶段 | 后处理阶段 |
| 核心输入 | 顶点、法线 | 深度、法线、模板 |
| 额外模型绘制 | 通常需要 | 取决于是否需要额外缓冲 |
| 顶点开销 | 增加 | 较低 |
| 屏幕像素开销 | 与模型覆盖范围有关 | 通常与屏幕分辨率有关 |
| 线条粗细控制 | 可通过顶点色精细控制 | 像素宽度容易控制 |
| 内部线条 | 较难控制 | 相对容易 |
| 硬边断裂 | 可能出现 | 不依赖模型外扩 |
| 遮挡问题 | 依赖正常深度测试 | 需要主动处理 |
| 适用场景 | 二次元角色艺术描边 | 场景、敌人高亮、交互提示 |

对于动作游戏，我更建议根据需求组合使用。

- 主角使用反向外壳进行艺术描边。
- 敌人锁定使用 Custom Stencil 高亮。
- 特殊场景使用屏幕空间边缘检测。

---

# 十六、MatCap（金属材质捕获）★★★★

MatCap 全称为 Material Capture。

它是一种将预先绘制或渲染好的球形材质效果，通过法线方向映射到模型表面的技术。

## 16.1 基本原理

准备一张包含金属高光和反射效果的球形贴图。

将当前像素的法线变换到观察空间，然后使用法线的 XY 分量采样贴图。

```hlsl
// 世界空间法线转换到观察空间
float3 ViewNormal = normalize(
    mul((float3x3)ViewMatrix, WorldNormal)
);

// 将[-1,1]转换为[0,1]
float2 MatCapUV =
    ViewNormal.xy * 0.5 + 0.5;

// 根据纹理坐标约定决定是否翻转Y
MatCapUV.y = 1.0 - MatCapUV.y;

// 采样材质捕获贴图
float3 MatCapColor = MatCapTexture.Sample(
    MatCapSampler,
    MatCapUV
).rgb;
```

然后使用金属遮罩进行混合。

```hlsl
float3 FinalColor = lerp(
    ToonDiffuse,
    MatCapColor * BaseColor,
    MetalMask
);
```

## 16.2 优缺点

**优点**

- 计算开销较低。
- 美术对高光形状的控制能力强。
- 容易实现夸张的金属效果。
- 对复杂环境反射依赖较少。

**缺点**

- 反射效果容易跟随摄像机。
- 不能准确反映场景中的真实物体。
- 与实际环境光照可能不一致。
- 简单映射在大视场角下可能产生失真。

常用于角色的金属装饰、武器、盔甲、宝石等。

---

# 十七、NPR 中的光照控制贴图 ★★★★★

商业角色渲染中，非常重要的一项工作就是设计贴图数据。

## 17.1 为什么需要 Mask 贴图？

假设一个角色穿着：

- 金属盔甲。
- 布料披风。
- 皮革腰带。
- 金色装饰。
- 普通衬衫。

如果全部使用同一套高光和阴影参数，很难表现不同材质。

因此可以使用纹理通道存储不同控制信息。

例如设计一张：

```cpp
T_Character_LightMask
```

| 通道 | 存储信息 | 作用 |
|---|---|---|
| R | Specular Mask | 控制高光强度 |
| G | Shadow Offset | 控制阴影边界偏移 |
| B | Rim Mask | 控制边缘光 |
| A | Material ID | 区分材质区域 |

这只是一个示例通道约定，各项目可以自行设计。

```hlsl
float4 Mask = LightMaskTexture.Sample(
    MaskSampler,
    UV
);

float SpecMask = Mask.r;

// 将0～1映射到-1～1
float ShadowOffset = Mask.g * 2.0 - 1.0;

float RimMask = Mask.b;

// 假设使用8种材质
int MaterialID = (int)round(Mask.a * 7.0);
```

然后分别应用：

```hlsl
// 每个像素可以使用不同的明暗阈值
float FinalThreshold =
    BaseThreshold + ShadowOffset * 0.2;

// 控制明暗分界
float LightMask = smoothstep(
    FinalThreshold - Softness,
    FinalThreshold + Softness,
    NdotL
);

// 控制高光
Specular *= SpecMask;

// 控制边缘光
RimLighting *= RimMask;
```

这就是美术能够精确控制角色各个区域表现的重要原因。

## 17.2 通道打包有什么好处？

假设原本需要四张独立的灰度贴图。

通过 RGBA 通道打包，可以将四项数据合并为一张纹理。

主要收益包括：

- 减少纹理采样次数。
- 减少部分纹理资源绑定。
- 提高纹理数据利用率。
- 方便统一管理。

不过实际显存收益取决于纹理压缩格式。

尤其是 Material ID 这类离散信息，需要防止纹理过滤、Mipmap 和有损压缩导致错误跨区。

---

# 十八、多光源情况下如何实现 NPR？★★★★★

这是中高级 UE 渲染岗位非常值得关注的问题。

## 18.1 为什么多光源容易破坏卡通效果？

假设角色同时受到：

- 太阳光。
- 火把。
- 技能火焰。
- 爆炸光源。
- 武器发光。
- 场景点光源。

如果每盏灯都独立计算一次二分光照：

```hlsl
for (int i = 0; i < LightCount; ++i)
{
    float NdotL = dot(N, Lights[i].Direction);

    float Mask = step(0.3, NdotL);

    Color += Mask * Lights[i].Color;
}
```

不同光源的分界线会相互叠加。

最终可能出现：

- 多条交错的明暗边界。
- 角色脸部阴影混乱。
- 局部区域过曝。
- 技能释放时角色颜色剧烈闪烁。
- 角色失去原本的美术风格。

---

## 18.2 常见方案一：主光源与辅助光源分离

这是比较适合二次元动作游戏的方案。

### 主光源（Key Light）

负责：

- 基础明暗分区。
- 角色面部 SDF。
- 主要高光。
- 主要投射阴影。

### 辅助光源（Fill Light）

负责：

- 局部颜色变化。
- 技能光照反馈。
- 环境补光。
- 特殊效果。

辅助光源可以使用较平滑的光照函数，并限制最大贡献。

```hlsl
// 主光源决定角色整体明暗
float3 MainColor = CalculateToonLight(
    N,
    MainLight
);

float3 AdditionalColor = 0;

// 其他光源使用相对柔和的光照
for (int i = 0; i < AdditionalLightCount; ++i)
{
    float3 L = AdditionalLights[i].Direction;

    float Diffuse = saturate(dot(N, L));

    AdditionalColor +=
        Diffuse
        * AdditionalLights[i].Color
        * AdditionalLights[i].Attenuation;
}

// 限制辅助光影响
AdditionalColor = min(
    AdditionalColor,
    MaxAdditionalColor
);

float3 FinalColor =
    MainColor + AdditionalColor;
```

---

## 18.3 常见方案二：角色专属光照

角色使用一套相对独立的光照方向和颜色。

例如：

- 场景太阳从角色背后照射。
- 角色脸部仍然保留一定的正面补光。
- 进入室内时，角色主光方向平滑过渡。
- 大招特写期间使用专门设计的角色灯光。

《Hi-Fi RUSH》的公开分享中就明确介绍了角色光照与环境光照分离的设计。[media.gdcvault.com](https://media.gdcvault.com/gdc2024/Slides/GDC%2Bslide%2Bpresentations/Tanaka_Kosuke_3D_Toon_Rendering.pdf?utm_source=chatgpt.com#page=124)

这种方案的核心目标是保持角色在不同场景下的可读性。

## 18.4 常见方案三：先累积光照，再进行卡通化

先将所有光源贡献累积起来：

\[
I=\sum_i I_i
\]

然后统一进行分层。

\[
Color=Ramp(I)
\]

优势是减少多条独立的明暗分界。

缺点是：

- 不同方向的光照信息容易混合。
- 难以精确区分每盏灯的颜色和阴影。
- 需要设计合理的亮度归一化。
- 可能需要额外的光照缓冲和合成阶段。

---

# 十九、UE5 中如何实现 NPR？★★★★★

UE5 中大致可以分为四种技术路线。

| 方案 | 是否需要修改引擎 | 光照控制能力 | 实现难度 |
|---|---|---|---|
| Unlit 材质手动计算 | 否 | 较强，但需要自行提供光照数据 | ★★ |
| Default Lit 材质配合美术控制 | 否 | 有一定限制 | ★★ |
| Post Process 后处理 | 否 | 适合全局风格化 | ★★★ |
| 自定义 Shading Model / 渲染 Pass | 通常需要引擎或渲染扩展 | 很强 | ★★★★★ |

---

## 19.1 方案一：使用 Unlit 材质实现

这是最适合学习和快速验证的一种方式。

将材质设置为：

```text
Material Domain = Surface
Blend Mode      = Opaque
Shading Model   = Unlit
```

自己计算光照，并将结果输出到 Emissive Color。

### UE 材质节点逻辑

```mermaid
flowchart TD
    A["PixelNormalWS<br/>世界空间像素法线"] --> C["DotProduct"]
    B["MPC 主光源方向"] --> C
    C --> D["Multiply 0.5"]
    D --> E["Add 0.5"]
    E --> F["AppendVector 构建UV"]
    F --> G["Ramp Texture Sample"]
    H["BaseColor 基础颜色"] --> I["Multiply"]
    G --> I
    I --> J["叠加高光与边缘光"]
    J --> K["Emissive Color"]
```

UE 官方文档中，Unlit 模型主要通过 Emissive 输出颜色，而 Default Lit 会参与引擎的直接光照、间接光照和镜面反射计算。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/shading-models-in-unreal-engine?utm_source=chatgpt.com)

### 优点

- 不需要修改引擎源码。
- 开发效率高。
- 美术表现自由。
- 方便调试卡通光照算法。

### 缺点

- 无法自动获得完整的引擎逐灯光照计算。
- 需要自行管理主光源方向与颜色。
- 接收真实动态阴影比较麻烦。
- 环境光照与反射需要额外设计。
- 仍然会受到曝光、色调映射等后处理影响。

注意，Unlit 材质依然可以配合正常的模型阴影投射。能否向场景投射阴影和自身是否接收常规光照是两个问题。

---

## 19.2 UE5 如何取得主光源方向？

很多人刚开始制作卡通材质时，会想到直接使用 LightVector 节点。

但 UE 普通 Surface 材质无法通过该节点直接获取任意当前光源方向。官方文档将 LightVector 的适用范围限定在 Deferred Decal 和 Light Function 等材质域。[Epic Developer Community](https://dev.epicgames.com/documentation/fr-fr/unreal-engine/vector-material-expressions-in-unreal-engine?utm_source=chatgpt.com)

常见的解决方案是使用：

**Material Parameter Collection（MPC，材质参数集合）。**

### C++ 示例

```cpp
#include "Engine/DirectionalLight.h"
#include "Kismet/KismetMaterialLibrary.h"
#include "Materials/MaterialParameterCollection.h"

void AToonLightManager::UpdateMainLight()
{
    if (!MainLight || !LightCollection)
    {
        return;
    }

    // UE定向光的ForwardVector通常表示光线传播方向
    // Shader中的L需要表面指向光源，因此取反
    const FVector LightDirection =
        -MainLight->GetActorForwardVector();

    // 将主光方向写入全局材质参数集合
    UKismetMaterialLibrary::SetVectorParameterValue(
        this,
        LightCollection,
        TEXT("MainLightDirection"),
        FLinearColor(
            LightDirection.X,
            LightDirection.Y,
            LightDirection.Z,
            0.0f
        )
    );
}
```

材质通过 Collection Parameter 节点获取参数。

MPC 适合共享主光源、天空颜色等全局参数。对于每个角色不同的头部方向、受击强度等参数，则可以使用 MID 或 Custom Primitive Data。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-material-parameter-collections-in-unreal-engine?utm_source=chatgpt.com)

| 数据 | 推荐传递方式 |
|---|---|
| 主光源方向 | MPC |
| 主光源颜色 | MPC |
| 昼夜变化参数 | MPC |
| 环境风格颜色 | MPC |
| 每个角色头部朝向 | MID / Custom Primitive Data |
| 受击闪白强度 | Custom Primitive Data |
| 角色溶解进度 | MID / Custom Primitive Data |
| 每个角色描边参数 | MID / Custom Primitive Data |

---

# 二十、UE5 自定义 Shading Model ★★★★★

这是大型项目可能采用的引擎级方案。

## 20.1 为什么需要修改引擎？

使用普通材质节点或 Custom HLSL 节点，很难直接替换 UE 延迟光照阶段的核心光照函数。

原因需要结合之前学习过的 Deferred Rendering 理解。

在传统延迟渲染流程中：

```mermaid
flowchart TD
    A["角色模型"] --> B["Base Pass"]
    B --> C["写入 GBuffer"]
    C --> D["BaseColor / Normal / Roughness"]
    C --> E["ShadingModelID / CustomData"]
    D --> F["Deferred Lighting 延迟光照"]
    E --> F
    G["场景光源"] --> F
    H["阴影可见性"] --> F
    F --> I["计算直接光照"]
    I --> J["SceneColor"]
    J --> K["后处理与最终输出"]
```

普通材质主要负责生成部分表面数据。

逐灯光照计算发生在后续的光照阶段。

所以你在材质中编写一个：

```hlsl
float Toon = step(0.5, dot(N, L));
```

并将它接到 Default Lit 的 Base Color，后续仍然会参与 UE 原有的光照计算。

这可能造成重复明暗处理。

---

## 20.2 自定义着色模型的核心思路

假设增加一种着色模型：

```cpp
MSM_ToonLit
```

整体工作可以分为以下几个步骤：

1. 增加 ToonLit 着色模型标识。
2. 支持材质编辑器选择该模型。
3. 支持材质编译和 Shader 宏定义。
4. 支持 Base Pass 写入自定义数据。
5. 在光照阶段识别 ToonLit。
6. 执行自定义漫反射和高光函数。
7. 正确处理阴影、间接光照和其他渲染功能。

### 概念性 Shader 代码

```hlsl
switch (GBuffer.ShadingModelID)
{
    case SHADINGMODELID_DEFAULT_LIT:
    {
        // UE常规PBR光照
        return DefaultLitBxDF(...);
    }

    case SHADINGMODELID_TOON_LIT:
    {
        // 自定义卡通光照
        return ToonLitBxDF(...);
    }
}
```

### 自定义卡通光照函数

下面是原理级伪代码，具体接口需要根据 UE 版本和渲染路径调整。

```hlsl
FDirectLighting ToonLitBxDF(
    FGBufferData GBuffer,
    float3 N,
    float3 V,
    float3 L)
{
    FDirectLighting Lighting = (FDirectLighting)0;

    // 读取基础颜色
    float3 BaseColor = GBuffer.BaseColor;

    // 读取自定义参数
    float Threshold = GBuffer.CustomData.x;
    float Softness  = GBuffer.CustomData.y;
    float SpecMask  = GBuffer.CustomData.z;

    // 计算明暗分区
    float NdotL = dot(N, L);

    float ToonMask = smoothstep(
        Threshold - Softness,
        Threshold + Softness,
        NdotL
    );

    // 当前光源提供的亮面增量
    Lighting.Diffuse =
        BaseColor * ToonMask;

    // 计算半程向量
    float3 H = normalize(L + V);

    // 块状高光
    float Spec = saturate(dot(N, H));

    float ToonSpec = smoothstep(
        0.95,
        0.98,
        Spec
    );

    Lighting.Specular =
        ToonSpec * SpecMask;

    return Lighting;
}
```

这里示意的是逐灯贡献，暗面基础颜色可以在独立的环境光或角色合成阶段加入，避免每盏灯重复累加暗面颜色。

实际接入还需要检查外层是否已经乘过 N·L、阴影、光源强度和距离衰减，避免重复计算。

---

## 20.3 自定义 Shading Model 为什么需要 GBuffer？

假设不同角色使用不同参数：

- 明暗阈值。
- 高光强度。
- Ramp 编号。
- 阴影偏移。
- 材质类型。

Base Pass 阶段知道这些信息。

但是进入 Deferred Lighting 阶段后，通常无法直接访问原本的材质图及其所有纹理。

因此需要通过 GBuffer 或其他可访问的数据资源进行传递。

例如设计：

| 数据位置 | 存储内容 |
|---|---|
| BaseColor | 基础颜色 |
| WorldNormal | 着色法线 |
| Roughness | 粗糙度或高光控制 |
| ShadingModelID | ToonLit 标识 |
| CustomData.R | 明暗阈值 |
| CustomData.G | 高光遮罩 |
| CustomData.B | Ramp 编号 |
| CustomData.A | 特殊材质类型 |

实际分配需要根据 UE 版本、材质体系和项目中的其他功能决定。

### 如果 GBuffer 不够用怎么办？

常见方案：

- 对参数进行量化和打包。
- 复用当前着色模型不需要的通道。
- 使用材质 ID 查找独立参数表。
- 增加额外 Render Target。
- 将部分角色光照放到独立渲染 Pass。
- 在 Base Pass 提前计算部分结果。

需要权衡额外的显存占用、带宽消耗以及引擎维护成本。

---

## 20.4 UE 源码中可以重点关注哪些文件？

以下是传统 UE5 材质与延迟着色路径中常见的学习入口，具体文件和实现随引擎版本、Substrate 配置存在变化。

| 文件 | 主要作用 |
|---|---|
| `EngineTypes.h` | 材质着色模型相关枚举 |
| `MaterialShared.cpp` | 材质资源、编译相关逻辑 |
| `HLSLMaterialTranslator.cpp` | 传统材质表达式向 HLSL 转换 |
| `BasePassPixelShader.usf` | Base Pass 像素着色 |
| `ShadingCommon.ush` | 着色模型相关公共定义 |
| `ShadingModelsMaterial.ush` | 材质数据与着色模型处理 |
| `ShadingModels.ush` | 各类直接光照模型 |
| `DeferredShadingCommon.ush` | GBuffer 编解码相关逻辑 |
| `DeferredLightPixelShaders.usf` | 延迟光照像素着色 |
| `DeferredLightingCommon.ush` | 延迟光照公共逻辑 |
| `DeferredShadingRenderer.cpp` | 延迟渲染整体流程 |

建议优先理解：

```cpp
BasePass
    → GBuffer
    → ShadingModelID
    → DirectLighting
    → BxDF
    → SceneColor
```

之后再尝试增加新的着色模型。

---

# 二十一、Forward 和 Deferred 哪个更适合 NPR？

结合前面学习的前向渲染和延迟渲染来理解。

| 对比项 | Forward Rendering | Deferred Rendering |
|---|---|---|
| 光照计算位置 | 模型绘制阶段 | GBuffer 之后 |
| 访问原始材质纹理 | 方便 | 逐灯阶段受到限制 |
| 特殊角色光照 | 容易进行针对性设计 | 需要提前规划数据 |
| 多动态光源 | 依赖灯光筛选和实现 | 通常有优势 |
| GBuffer 带宽 | 较低 | 较高 |
| MSAA | 通常更方便 | 相对困难 |
| 屏幕空间法线描边 | 需要额外法线来源 | 比较方便 |
| 复杂材质自定义 | 比较灵活 | 受 GBuffer 布局影响 |

UE 官方文档指出，桌面 Forward Renderer 无法像 Deferred Renderer 一样直接进行 GBuffer 纹理采样。[Epic Developer Community](https://dev.epicgames.com/documentation/unreal-engine/forward-shading-renderer-in-unreal-engine?lang=en-US\&utm_source=chatgpt.com)

### 二次元动作游戏可以采用混合方案

```mermaid
flowchart TD
    A["场景模型"] --> B["延迟渲染"]
    B --> C["场景PBR光照"]
    D["角色模型"] --> E["自定义角色光照Pass"]
    E --> F["Ramp / Face SDF / 高光"]
    F --> G["角色描边与边缘光"]
    C --> H["场景与角色合成"]
    G --> H
    H --> I["半透明技能特效"]
    I --> J["曝光、调色、抗锯齿"]
    J --> K["最终画面"]
```

这种设计能够让场景保留复杂的环境光照能力，同时让角色具有更独立的美术表现。

不过它也需要额外解决：

- 角色和场景的深度关系。
- 角色接收场景阴影。
- 角色向场景投射阴影。
- 半透明特效遮挡。
- 全局光照交互。
- 运动矢量。
- TAA、TSR。
- 自定义渲染 Pass 的维护成本。

---

# 二十二、完整的 NPR Shader 示例

下面将前面介绍的主要功能组合在一起。

这是教学用 HLSL，假设已经由外部提供归一化所需的光照方向、阴影可见性和纹理数据。实际 UE 接入时需要根据材质节点或引擎 Shader 接口进行适配。

```hlsl
float3 CalculateToonLighting(
    float3 BaseColor,          // 基础颜色
    float3 WorldNormal,        // 世界空间法线
    float3 LightDirection,     // 指向光源的方向
    float3 ViewDirection,      // 指向摄像机的方向
    float3 LightColor,         // 主光源颜色
    float ShadowVisibility,    // 阴影可见性
    float4 Mask                // 光照控制贴图
)
{
    // ====================================
    // 1. 初始化方向
    // ====================================

    float3 N = normalize(WorldNormal);
    float3 L = normalize(LightDirection);
    float3 V = normalize(ViewDirection);

    // 安全计算半程向量
    float3 HalfVector = L + V;

    float3 H = HalfVector * rsqrt(
        max(dot(HalfVector, HalfVector), 0.00001)
    );


    // ====================================
    // 2. 获取美术控制参数
    // ====================================

    float SpecMask = Mask.r;

    float ShadowOffset =
        Mask.g * 2.0 - 1.0;

    float RimMask = Mask.b;


    // ====================================
    // 3. 计算卡通漫反射
    // ====================================

    float NdotL = dot(N, L);

    // 每个像素可以有不同的阴影偏移
    float Threshold =
        0.2 + ShadowOffset * 0.15;

    // 使用屏幕空间导数减少锯齿
    float SignedLight = NdotL - Threshold;

    float Softness = max(
        fwidth(SignedLight) * 0.5,
        0.015
    );

    float ToonMask = smoothstep(
        -Softness,
        Softness,
        SignedLight
    );


    // ====================================
    // 4. 结合真实阴影
    // ====================================

    float LightMask =
        ToonMask * saturate(ShadowVisibility);

    // 美术指定暗面偏色
    float3 ShadowColor =
        BaseColor * float3(0.60, 0.50, 0.70);

    float3 BrightColor =
        BaseColor * LightColor;

    float3 Diffuse = lerp(
        ShadowColor,
        BrightColor,
        LightMask
    );


    // ====================================
    // 5. 卡通高光
    // ====================================

    float NdotH = saturate(dot(N, H));

    float Specular = smoothstep(
        0.96,
        0.98,
        NdotH
    );

    Specular *= SpecMask;

    // 限制暗面高光
    Specular *= LightMask;

    float3 SpecularColor =
        Specular * LightColor * 0.8;


    // ====================================
    // 6. 计算边缘光
    // ====================================

    float NdotV = saturate(dot(N, V));

    float Rim = 1.0 - NdotV;

    Rim = smoothstep(
        0.60,
        0.75,
        Rim
    );

    // 限制边缘光方向
    float RimDirection = smoothstep(
        -0.2,
        0.3,
        NdotL
    );

    Rim *= RimDirection;
    Rim *= RimMask;

    float3 RimColor =
        float3(0.6, 0.8, 1.0);

    float3 RimLighting =
        Rim * RimColor * 0.5;


    // ====================================
    // 7. 最终合成
    // ====================================

    float3 FinalColor =
        Diffuse
        + SpecularColor
        + RimLighting;

    return FinalColor;
}
```

这个 Shader 已经包含了最基础的：

- 二分卡通漫反射。
- 美术阴影偏移。
- 自适应明暗边界。
- 真实遮挡权重。
- 卡通高光。
- 方向性边缘光。
- 光照遮罩控制。

在此基础上，面部、头发、眼睛、金属等区域可以继续使用专门的着色函数，描边则单独绘制。

---

# 二十三、鸣潮类动作游戏的 NPR 渲染架构设计

假设让我设计一套 UE5 二次元开放世界动作游戏角色渲染系统，我会将它划分成以下模块。

## 23.1 角色材质模块

| 模块 | 主要技术 |
|---|---|
| 身体 Body | Ramp、二分阴影、Mask |
| 脸部 Face | Face SDF、特殊法线、刘海投影 |
| 头发 Hair | 各向异性高光、手绘光带 |
| 眼睛 Eye | 手绘虹膜、高光、视差 |
| 衣服 Cloth | 分层光照、材质 ID |
| 金属 Metal | MatCap、风格化 PBR |
| 描边 Outline | 平滑法线外扩 |
| 边缘光 Rim | Fresnel、Depth Rim |
| 技能效果 Effect | Emissive、溶解、闪光 |

## 23.2 角色光照管理模块

```mermaid
flowchart TD
    A["昼夜系统"] --> D["角色光照管理器"]
    B["天气与场景环境"] --> D
    C["技能和战斗光源"] --> D
    D --> E["全局光照参数 MPC"]
    D --> F["角色独立参数 MID / CPD"]
    D --> G["主光源和辅助光源筛选"]
    E --> H["角色材质"]
    F --> H
    G --> H
    H --> I["身体、脸、头发、武器"]
```

主要负责：

- 主光源选择。
- 角色光源方向修正。
- 环境颜色采样。
- 室内外光照切换。
- 昼夜光照过渡。
- 技能光源优先级。
- 大招演出光照覆盖。

## 23.3 战斗表现模块

例如战斗系统与渲染系统联动：

| 战斗事件 | 渲染表现 |
|---|---|
| 普通受击 | 角色短暂闪白 |
| 完美闪避 | 蓝色轮廓光、残影 |
| 弹反成功 | 武器高光增强 |
| 进入霸体 | 金色边缘光 |
| 角色被锁定 | 指定颜色描边 |
| Boss 进入二阶段 | 材质变化、发光增强 |
| 角色死亡 | Dissolve 溶解 |
| 大招释放 | 独立角色光照、曝光控制 |

例如受击闪白：

```hlsl
float3 HitColor = float3(1.0, 1.0, 1.0);

float3 FinalColor = lerp(
    ToonColor,
    HitColor,
    HitFlashIntensity
);
```

由战斗逻辑将 `HitFlashIntensity` 设置为 1，然后通过时间曲线衰减至 0。

在多人游戏中，通常同步受击事件和必要的时间信息，由各客户端本地驱动材质表现。

---

# 二十四、NPR 性能优化 ★★★★★

## 24.1 NPR 一定比 PBR 性能好吗？

**不一定。**

基础二分光照的数学计算确实很简单，但完整的二次元角色渲染还可能包含：

- 多次模型绘制。
- 多张控制贴图。
- 特殊脸部光照。
- 头发光照。
- 屏幕空间描边。
- 独立角色阴影。
- 多个自定义渲染 Pass。
- 高质量后处理。

最终性能开销可能非常高。

## 24.2 常见性能瓶颈

| 性能瓶颈 | 产生原因 | 优化方案 |
|---|---|---|
| Draw Call | 多材质、多 Pass 描边 | 合并材质、按距离关闭描边 |
| 顶点开销 | 骨骼模型重复绘制 | LOD、简化描边网格 |
| 纹理带宽 | 多张 Mask、Ramp | 通道打包、降低分辨率 |
| Overdraw | 头发、半透明特效 | 减少重叠、合理使用 Masked |
| 全屏后处理 | 多次深度、法线采样 | 合并 Pass、减少采样 |
| Shader 运算 | pow、acos、复杂光照 | 预计算、查表、数学简化 |
| 阴影开销 | 多角色动态阴影 | 阴影分级、限制投影光源 |
| CPU 参数更新 | 大量角色逐帧更新 MID | CPD、更新频率分级 |
| Shader 变体 | 大量静态开关 | 控制排列组合 |

---

## 24.3 如何优化 Face SDF？

前面使用：

```hlsl
float Angle01 = acos(dot(FaceForward, L)) / PI;
```

`acos` 是相对复杂的反三角函数。

如果贴图制作阶段允许重新编码，可以直接使用：

```hlsl
float FaceLight =
    1.0 - (dot(FaceForward, L) * 0.5 + 0.5);
```

即：

\[
FaceLight=\frac{1-\cos\theta}{2}
\]

这样可以避免逐像素 `acos`。

不过它与原来的角度映射并不线性等价，必须相应转换贴图中的阈值。

此外，同一个角色面对同一个定向光时，头部相对光照角度通常是整个脸部共享的，可以在 CPU、顶点阶段或其他共享计算阶段提前算好。

---

## 24.4 如何优化屏幕空间描边？

假设使用 1080P 分辨率。

\[
1920\times1080=2,073,600
\]

如果每个像素需要采样 9 次深度：

\[
2,073,600\times9=18,662,400
\]

每帧理论上接近 1866 万次深度采样请求。

如果再采样 9 次法线，就接近 3732 万次纹理采样请求。

实际带宽取决于纹理缓存、压缩、格式和 GPU 架构。

可以采取：

- 使用四邻域替代八邻域。
- 深度描边和法线描边按需启用。
- 合并多个后处理 Pass。
- 只处理目标角色覆盖区域及其外扩范围。
- 对低端设备使用简化方案。
- 在允许的情况下使用低分辨率中间缓冲。

---

## 24.5 NPR 角色 LOD 分级

假设游戏中同时存在大量角色。

| 功能 | 主角特写 | 近距离角色 | 中距离角色 | 远距离角色 |
|---|---|---|---|---|
| Face SDF | 开启 | 开启 | 简化 | 关闭 |
| 头发高光 | 多层 | 单层 | 简化 | 关闭 |
| 描边 | 精细 | 普通 | 简化 | 按需关闭 |
| Depth Rim | 开启 | 按需 | 关闭 | 关闭 |
| Fresnel | 开启 | 开启 | 简化 | 按需关闭 |
| 动态阴影 | 高质量 | 普通 | 降级 | 简化投影 |
| 材质贴图 | 高分辨率 | 正常 | 降低 | 低分辨率 |
| 辅助光源 | 多个 | 少量 | 主光源 | 简化光照 |

具体切换距离建议结合角色屏幕占比和平台 GPU 预算决定。

---

# 二十五、NPR 高频面试题及答案

## 1. 什么是 NPR？它与 PBR 有什么区别？

**参考回答：**

NPR 是非真实感渲染，核心目标是实现符合美术需求的风格化画面。

PBR 强调物理可信的材质和光照关系，例如微表面模型、菲涅耳和能量守恒。

NPR 可以通过光照量化、Ramp 贴图、自定义法线、卡通高光、描边和边缘光等技术，主动控制最终画面表现。

实际项目可以将两种技术结合使用。

---

## 2. 如何实现最简单的卡通渲染？

通过法线与光照方向点积计算漫反射强度，再使用 Step 或 SmoothStep 对光照进行分层。

```hlsl
float Mask = step(0.3, dot(N, L));

float3 Color = lerp(
    ShadowColor,
    LightColor,
    Mask
);
```

进一步可以增加 Ramp、高光、描边和边缘光。

---

## 3. 为什么卡通渲染经常使用 Half Lambert？

因为普通 Lambert 会将背光面的负点积截断为 0，导致背光方向信息丢失。

Half Lambert 将点积从 [-1,1] 映射到 [0,1]，可以保留完整的朝向变化，方便采样 Ramp 纹理并控制背光区域的颜色。

---

## 4. Ramp 贴图有什么作用？

Ramp 通过纹理查表将连续光照值映射为美术设计的颜色分布。

可以控制：

- 明暗分层。
- 阴影颜色。
- 明暗边界。
- 光照过渡。
- 不同材质的光照风格。

同时减少频繁修改 Shader 的需求。

---

## 5. 卡通阴影和 Shadow Map 有什么区别？

卡通明暗通常通过法线与光照方向计算，决定表面属于亮面还是暗面。

Shadow Map 通过光源空间的深度比较，判断光线是否被其他几何体遮挡。

两者可以结合使用，让角色既有卡通明暗分层，又能正确接收场景投影。

---

## 6. 为什么二次元角色脸部需要 SDF？

因为真实面部法线会在鼻梁、眼窝、嘴部等区域产生复杂的阴影形状，这些阴影容易破坏二次元角色的美术风格。

Face SDF 或阴影阈值贴图可以保存美术设计的面部阴影变化规律，根据光照与头部的相对角度控制每个像素的明暗状态。

---

## 7. 模型描边怎么实现？为什么会断裂？

反向外壳描边通过沿法线扩张顶点、剔除正面三角形、绘制深色背面实现。

由于硬边和 UV 接缝处可能存在位置相同、法线不同的顶点，外扩后这些顶点会分离，形成裂缝。

可以通过离线计算平滑描边法线，并存储在顶点色或额外 UV 通道中解决。

---

## 8. 为什么裁剪空间描边要乘以 W？

GPU 在裁剪空间之后会执行透视除法：

\[
P_{ndc}=P_{clip}/w
\]

如果直接对裁剪空间 XY 增加固定偏移，偏移量会受到 W 影响。

因此提前将目标 NDC 偏移量乘以 W，可以抵消后续透视除法，从而保持近似固定的屏幕像素宽度。

---

## 9. 边缘光和描边有什么区别？

边缘光通常利用法线和视线夹角，或者屏幕空间深度差，在角色表面产生亮色区域。

描边通常通过模型外扩或者屏幕空间边缘检测生成轮廓线。

边缘光更偏向光照表现，描边更偏向线条和形体表达。

---

## 10. UE5 中如何实现自定义卡通光照？

简单方案可以使用 Unlit 材质，通过 MPC 传递主光源方向，手动计算 Ramp、卡通高光和边缘光。

如果需要完整接入动态光源、阴影系统以及逐灯光照计算，可以考虑自定义 Shading Model，扩展 GBuffer 数据和光照函数，或者增加独立的角色渲染 Pass。

---

## 11. 为什么不能直接在 UE Default Lit 材质中完整实现自定义卡通光照？

因为传统延迟渲染将表面材质计算和逐灯光照计算分离。

材质主要在 Base Pass 中生成 GBuffer 数据，后续的 Deferred Lighting 使用引擎内置光照模型进行计算。

普通材质 Custom 节点无法直接替换延迟光照阶段的核心 BxDF 函数，因此通常需要采用 Unlit、渲染扩展或者引擎级着色模型方案。

---

## 12. 如何解决卡通阴影移动时闪烁？

可以从以下几个方面处理：

- 使用 SmoothStep 替代硬 Step。
- 使用 fwidth 自适应调整边界宽度。
- 优化模型和法线连续性。
- 减少高频法线贴图对主要明暗的干扰。
- 优化阴影贴图分辨率与过滤。
- 正确生成运动矢量。
- 调整 TAA、TSR 与描边后处理的执行位置。
- 对主光源切换进行平滑过渡。

---

# 二十六、最终总结

NPR 卡通渲染建议重点掌握下面这 10 个核心公式和原理。

| 技术 | 核心公式或原理 |
|---|---|
| Lambert 漫反射 | \(max(0,N\cdot L)\) |
| 半兰伯特 | \(0.5(N\cdot L)+0.5\) |
| 卡通明暗 | \(step(T,N\cdot L)\) |
| 平滑明暗 | \(smoothstep(T-w,T+w,N\cdot L)\) |
| Ramp 光照 | \(Ramp(0.5(N\cdot L)+0.5)\) |
| 卡通高光 | \(step(T,max(0,N\cdot H)^p)\) |
| 边缘光 | \((1-max(0,N\cdot V))^p\) |
| 模型描边 | \(P'=P+N\times Width\) |
| 深度描边 | \(\lvert Depth_0-Depth_1\rvert>T\) |
| 面部阴影 | 光照相对角度与面部贴图阈值比较 |

对于 **UE5 二次元动作游戏客户端面试**，我建议按照以下顺序掌握。

**第一阶段，基础光照**

1. Lambert 与 Half Lambert。
2. Step 与 SmoothStep。
3. Ramp Texture。
4. Blinn-Phong 卡通高光。
5. Fresnel 边缘光。

**第二阶段，角色渲染**

1. Face SDF 面部阴影。
2. 法线编辑与传递。
3. 反向外壳描边及断裂处理。
4. 屏幕空间深度描边。
5. 头发各向异性高光。
6. 光照控制贴图。

**第三阶段，引擎底层**

1. UE5 Base Pass 与 GBuffer。
2. Deferred Lighting。
3. 自定义 Shading Model。
4. 角色独立渲染 Pass。
5. 多光源管理。
6. NPR 性能优化。

其中，**Face SDF、平滑法线描边、Ramp 光照、自定义 Shading Model 和多光源处理**，是从基础卡通 Shader 进一步深入商业级角色渲染时，最值得重点研究的五个方向。
