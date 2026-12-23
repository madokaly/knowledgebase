# 一、什么是 PBR？

**PBR（Physically Based Rendering，基于物理的渲染）**，是一套以真实世界中的光学规律为基础，通过数学模型模拟光线与物体表面相互作用的渲染方法。

目前 UE5、Unity HDRP 等现代游戏引擎都广泛使用 PBR。

对于游戏客户端开发，尤其是 UE5 动作游戏开发，PBR 主要需要掌握以下知识点。

| 核心知识点 | 中文解释 | 面试重要程度 |
|---|---|---|
| Rendering Equation | 渲染方程 | ★★★★★ |
| BRDF | 双向反射分布函数 | ★★★★★ |
| Energy Conservation | 能量守恒 | ★★★★★ |
| Microfacet Theory | 微表面理论 | ★★★★★ |
| Cook-Torrance | 微表面镜面反射模型 | ★★★★★ |
| NDF（D） | 法线分布函数 | ★★★★★ |
| Geometry（G） | 几何遮蔽函数 | ★★★★★ |
| Fresnel（F） | 菲涅尔反射 | ★★★★★ |
| Metallic | 金属度 | ★★★★★ |
| Roughness | 粗糙度 | ★★★★★ |
| F0 | 基础镜面反射率 | ★★★★★ |
| IBL | 基于图像的光照 | ★★★★★ |
| BRDF LUT | BRDF 预积分查找表 | ★★★★ |
| Multiple Scattering | 多次散射 | ★★★★ |

下面以 **UE5 常用的金属度－粗糙度工作流（Metallic-Roughness Workflow）** 为背景，重点讲解不透明材质的 PBR 原理。

---

# 二、PBR 能实现什么效果？

假设现在需要制作一把游戏角色使用的武器。

武器由以下材质组成。

- 光滑的金属刀刃
- 磨砂的金属护手
- 皮革缠绕的刀柄
- 红色油漆
- 金色装饰

即使这些物体使用相同的基础颜色，在相同的光照环境下，也应该表现出不同的视觉效果。

下面三个材质球使用相同的基础颜色，可以切换查看漫反射和镜面反射的贡献。



重点观察以下现象。

- 光滑金属的反射比较集中，环境倒影清晰。
- 磨砂金属的反射比较分散，高光范围更大。
- 非金属漆面具有明显的漫反射，镜面高光接近光源颜色。
- 金属的镜面反射会受到自身颜色的影响。
- 在常用 PBR 模型中，纯金属没有漫反射分量。

这些现象背后的原因，就是 PBR 的核心原理。

---

# 三、传统光照模型与 PBR 的区别

## 3.1 传统光照模型

传统游戏渲染中经常使用 Blinn-Phong 光照模型。

其最终颜色可以简化表示为：

\[
C=C_{ambient}+C_{diffuse}+C_{specular}
\]

其中：

\[
C_{diffuse}=K_dI\max(N\cdot L,0)
\]

\[
C_{specular}=K_sI\max(N\cdot H,0)^p
\]

| 参数 | 含义 |
|---|---|
| \(K_d\) | 漫反射系数 |
| \(K_s\) | 镜面反射系数 |
| \(I\) | 光照强度 |
| \(N\) | 表面法线 |
| \(L\) | 指向光源的方向 |
| \(H\) | 半程向量 |
| \(p\) | 高光指数 |

对应的 HLSL 核心代码：

```hlsl
// 漫反射
float NdotL = saturate(dot(N, L));

float3 Diffuse =
    BaseColor * LightColor * NdotL;

// 半程向量
float3 H = normalize(L + V);

// 镜面反射
float SpecularFactor =
    pow(saturate(dot(N, H)), Shininess);

float3 Specular =
    SpecularColor * LightColor * SpecularFactor;

// 最终颜色
float3 FinalColor =
    Ambient + Diffuse + Specular;
```

传统的经验光照模型存在一些常见问题。

### 问题一：容易违反能量守恒

假设物体接收到100单位光能。

美术设置：

- 漫反射贡献80单位。
- 镜面反射贡献60单位。

最终反射出去140单位光能。

物体凭空产生了40单位能量，不符合物理规律。

传统模型如果缺少归一化和能量约束，就可能出现这种问题。

### 问题二：高光控制缺乏物理意义

传统模型可以通过修改高光指数控制高光范围。

```hlsl
Shininess = 8;
Shininess = 32;
Shininess = 128;
```

但这些数值与真实材质的微观结构缺少直接联系。

### 问题三：材质在不同光照下容易失真

例如某个角色在白天场景中看起来正常，切换到室内场景后却显得像塑料。

这往往需要重新调整材质和光照参数。

PBR 通过统一材质参数的物理含义，提高材质在不同光照环境下的一致性。

## 3.2 两者对比

| 对比项 | 传统 Blinn-Phong | 现代 PBR |
|---|---|---|
| 理论基础 | 经验公式 | 物理规律与近似模型 |
| 漫反射 | Lambert 等 | Lambert、Burley 等 |
| 镜面反射 | 高光指数 | 微表面 BRDF |
| 高光范围 | Shininess | Roughness |
| 能量守恒 | 需要额外约束 | 模型设计的重要原则 |
| 菲涅尔效应 | 经常省略 | 核心组成 |
| 微表面遮挡 | 通常忽略 | Geometry 项 |
| 金属表现 | 依赖人工调整 | 金属度与反射率 |
| 环境光照 | 简单环境光较常见 | 常结合 IBL |
| 计算成本 | 较低 | 通常较高 |

需要注意，PBR 是一套渲染理念，可以使用多种不同的光照模型。

---

# 四、PBR 的理论基础：渲染方程

这是整个真实感渲染的数学基础。

## 4.1 渲染方程（Rendering Equation）

对于普通不透明表面，渲染方程可以写成：

\[
\boxed{
L_o(p,V)=L_e(p,V)+
\int_{\Omega}
f_r(p,L,V)L_i(p,L)
(N\cdot L)d\omega_i
}
\]

第一次看到这个公式可能比较难理解。

我们将它拆开。

| 参数 | 中文名称 | 作用 |
|---|---|---|
| \(p\) | 表面位置 | 当前计算光照的位置 |
| \(V\) | 观察方向 | 表面指向摄像机 |
| \(L\) | 入射方向 | 表面指向光源 |
| \(N\) | 表面法线 | 表面朝向 |
| \(L_o\) | 出射辐亮度 | 最终朝摄像机发出的光 |
| \(L_e\) | 自发光辐亮度 | 物体自身发出的光 |
| \(L_i\) | 入射辐亮度 | 从某个方向到达表面的光 |
| \(f_r\) | BRDF | 材质如何反射光 |
| \(N\cdot L\) | 余弦项 | 光线入射角度的影响 |
| \(\Omega\) | 上半球 | 所有可能的入射方向 |
| \(d\omega_i\) | 微分立体角 | 对入射方向进行积分的微小单位 |

渲染方程描述了来自各个方向的光经过表面反射后，最终沿观察方向离开的过程。[pbr-book.org](https://pbr-book.org/4ed/Light_Transport_I_Surface_Reflection/The_Light_Transport_Equation?utm_source=chatgpt.com)

可以直观理解为：

\[
\boxed{
最终光照=自发光+所有方向的反射光
}
\]

其中：

\[
反射光=入射光\times材质反射特性\times入射角度影响
\]

## 4.2 为什么需要积分？

假设一个角色站在室外。

角色表面可能同时接收到以下光照。

```mermaid
flowchart TD
    A["太阳直射光"] --> E["角色表面的一点"]
    B["天空环境光"] --> E
    C["地面反弹光"] --> E
    D["周围建筑反射光"] --> E
    E --> F["BRDF 计算材质反射"]
    F --> G["沿观察方向的出射光"]
    G --> H["摄像机"]
```

真实世界中的光线可以来自无数个方向。

因此，需要对表面上方整个半球的入射光进行积分。

但是，实时游戏无法对无限多个方向逐一计算。

通常会采用以下近似方案。

| 光照来源 | 常用实现方式 |
|---|---|
| 太阳光 | Directional Light，平行光 |
| 灯泡 | Point Light，点光源 |
| 手电筒 | Spot Light，聚光灯 |
| 天空光 | Sky Light |
| 环境镜面反射 | IBL、反射捕获、SSR |
| 间接光照 | Lightmap、Lumen、光线追踪 |

最终可以在工程上拆分为：

\[
L_o=L_{direct}+L_{indirect}+L_{emissive}
\]

进一步拆分：

\[
\boxed{
L_o=
直接漫反射+
直接镜面反射+
间接漫反射+
间接镜面反射+
自发光
}
\]

这是理解整个 PBR 光照系统非常重要的一步。

---

# 五、BRDF 双向反射分布函数

## 5.1 BRDF 是什么？

**BRDF（Bidirectional Reflectance Distribution Function，双向反射分布函数）**，用于描述光线从某个方向照射到物体表面后，有多少光会沿指定方向反射出去。

数学定义：

\[
f_r(L,V)=
\frac{dL_o(V)}{dE_i(L)}
\]

也可以表示为：

\[
f_r(L,V)=
\frac{dL_o(V)}
{L_i(L)(N\cdot L)d\omega_i}
\]

其中：

- \(dL_o\) 表示微小的出射辐亮度。
- \(dE_i\) 表示微小的入射辐照度。

可以将 BRDF 理解为一个描述材质反射特性的函数。

```cpp
// 教学伪代码
float3 EvaluateBRDF(
    float3 Normal,        // 表面法线
    float3 LightDir,      // 光源方向
    float3 ViewDir,       // 观察方向
    float3 BaseColor,     // 基础颜色
    float Metallic,       // 金属度
    float Roughness       // 粗糙度
);
```

对于同一个光源、同一个观察方向：

- 木头返回一种反射分布。
- 金属返回另一种反射分布。
- 塑料返回另一种反射分布。

这就是材质看起来不同的根本原因。

## 5.2 BRDF 的三个重要性质

物理合理的 BRDF 通常需要满足以下性质。[pbr-book.org](https://pbr-book.org/4ed/Radiometry,_Spectra,_and_Color/Surface_Reflection?utm_source=chatgpt.com)

### ① 非负性（Non-Negativity）

\[
f_r(L,V)\geq0
\]

反射光不能为负数。

### ② 互易性（Helmholtz Reciprocity）

\[
f_r(L,V)=f_r(V,L)
\]

对于通常的互易反射材质，交换光源方向和观察方向，BRDF 的结果保持一致。

注意，这里保持一致的是 BRDF 数值。最终光照还会受到入射角度、距离衰减等因素影响。

### ③ 能量守恒（Energy Conservation）

\[
\int_{\Omega}
f_r(L,V)(N\cdot V)d\omega_o
\leq1
\]

物体反射出去的总能量不能超过接收到的能量。

这里有一个非常容易被面试官追问的地方。

**BRDF 的数值可以大于1吗？**

可以。

因为 BRDF 描述的是单位立体角上的反射分布，单位为 \(sr^{-1}\)。

能量守恒约束的是整个半球积分后的反射能量。

例如镜子可以把大量光能集中反射到很小的角度范围，因此其反射分布的峰值可以非常高。

---

# 六、光线打到物体表面后发生了什么？

这是理解金属度、粗糙度和菲涅尔效应的基础。

```mermaid
flowchart TD
    A["入射光"] --> B["物体表面"]
    B --> C["表面反射"]
    B --> D["进入物体内部"]
    C --> E["镜面反射 Specular"]
    D --> F["内部散射"]
    D --> G["被吸收"]
    D --> H["从另一侧透射"]
    F --> I["重新从表面射出"]
    I --> J["漫反射 Diffuse"]
```

## 6.1 镜面反射（Specular Reflection）

光线在物体表面发生反射。

常见表现：

- 镜子的倒影
- 金属武器的高光
- 汽车表面的反光
- 水面的反射
- 角色皮肤上的油光

镜面反射具有明显的方向性，会随着摄像机位置变化。

## 6.2 漫反射（Diffuse Reflection）

部分光线进入非金属材质内部，在内部发生散射，部分波长被吸收，剩余光线重新离开物体。

例如一块红色塑料。

- 白光照射到塑料表面。
- 一部分光直接发生镜面反射。
- 另一部分光进入塑料内部。
- 部分绿光、蓝光被吸收。
- 更多红光经过散射后离开表面。

因此我们看到红色的塑料，以及接近白色的高光。

## 6.3 光能分配

假设接收到100单位光能。

| 去向 | 能量 |
|---|---:|
| 表面镜面反射 | 4 |
| 进入物体内部 | 96 |
| 内部吸收 | 36 |
| 内部散射后射出 | 60 |
| 最终反射能量 | 64 |

剩余36单位能量被吸收。

因此，PBR 中需要对漫反射和镜面反射进行能量分配。

---

# 七、微表面理论（Microfacet Theory）★★★★★

这是现代实时 PBR 最核心的理论之一。

## 7.1 为什么会有粗糙度？

从宏观角度观察，一块金属板可能非常平滑。

但是如果使用显微镜观察，会发现它的表面存在大量细小的凹凸结构。

微表面理论将物体表面看作由大量极小的镜面组成。

每一个微小镜面称为：

**Microfacet（微表面、微面元）。**

每一个微表面都拥有自己的法线方向，并遵循镜面反射定律。

## 7.2 光滑表面与粗糙表面

| 对比项 | 光滑表面 | 粗糙表面 |
|---|---|---|
| 微表面法线 | 比较集中 | 比较分散 |
| 反射方向 | 比较集中 | 比较分散 |
| 高光范围 | 小 | 大 |
| 高光峰值 | 高 | 低 |
| 环境倒影 | 清晰 | 模糊 |
| 常见物体 | 抛光金属、镜子 | 磨砂金属、粗糙塑料 |

例如，同一块金属经过打磨后：

- 金属度没有发生变化。
- 金属的基础反射颜色基本不变。
- 粗糙度降低。
- 微表面法线更加集中。
- 反射变得更加清晰。

**粗糙度主要控制反射光的方向分布。**

粗糙度增大时，高光通常会变宽、变暗。实际总反射能量还会受到菲涅尔效应、遮蔽以及多次散射等因素影响。

## 7.3 为什么不直接模拟所有微表面？

假设一个角色模型拥有10万个三角形。

如果将每个三角形进一步细分为数万个微表面，再逐个计算光线反射，计算成本会非常高。

因此，实时渲染采用统计学方法描述微表面。

主要解决三个问题。

| 问题 | 对应函数 |
|---|---|
| 有多少微表面朝向正确的反射方向？ | D，法线分布函数 |
| 这些微表面有没有被其他微表面挡住？ | G，几何遮蔽函数 |
| 每个微表面能够反射多少光？ | F，菲涅尔函数 |

这三个函数共同组成了现代 PBR 的核心镜面反射公式。

---

# 八、Cook-Torrance 镜面反射模型 ★★★★★

## 8.1 核心公式

现代实时 PBR 经常采用 Cook-Torrance 微表面模型。

\[
\boxed{
f_{specular}=
\frac{D\cdot F\cdot G}
{4(N\cdot L)(N\cdot V)}
}
\]

这个公式建议直接记住。

| 参数 | 英文名称 | 中文解释 |
|---|---|---|
| D | Normal Distribution Function | 法线分布函数 |
| F | Fresnel Function | 菲涅尔反射函数 |
| G | Geometry Function | 几何遮蔽函数 |
| N | Normal | 表面法线 |
| L | Light Direction | 光源方向 |
| V | View Direction | 观察方向 |
| H | Half Vector | 半程向量 |

其中：

\[
H=\frac{L+V}{|L+V|}
\]

对应代码：

```hlsl
// 表面法线
float3 N = normalize(Normal);

// 表面指向光源
float3 L = normalize(LightPosition - WorldPosition);

// 表面指向摄像机
float3 V = normalize(CameraPosition - WorldPosition);

// 半程向量
float3 H = normalize(L + V);

// 常用点积
float NoL = saturate(dot(N, L));
float NoV = saturate(dot(N, V));
float NoH = saturate(dot(N, H));
float VoH = saturate(dot(V, H));
```

`saturate(x)` 相当于：

```hlsl
clamp(x, 0.0, 1.0);
```

## 8.2 为什么需要半程向量 H？

回顾物理中的镜面反射定律。

\[
入射角=反射角
\]

如果一束光恰好从光源反射到摄像机，那么执行这次反射的微表面法线，必须平分光源方向和观察方向之间的夹角。

这个方向就是 H。

因此：

- N 表示宏观表面的法线。
- H 表示能将当前光线反射到摄像机的微表面法线方向。

当 \(N\) 和 \(H\) 非常接近时，对于光滑材质，通常有较强的高光。

当 \(N\) 和 \(H\) 相差较大时，光滑材质很难产生明显高光。

## 8.3 为什么分母有 \(4NoLNoV\)？

分母来源于微表面 BRDF 的数学推导。

主要涉及：

- 宏观表面和微表面的投影面积转换。
- 微表面法线分布到反射方向分布的变量转换。
- 入射方向和观察方向的投影关系。

其中系数4与半程向量到反射方向的立体角转换有关。

实际编写 Shader 时，经常将 G 和分母合并计算。

\[
Vis=\frac{G}{4NoLNoV}
\]

于是：

\[
f_{specular}=D\cdot F\cdot Vis
\]

因此在引擎 Shader 源码中看到 `Vis` 或 `Visibility` 时，要注意它可能已经包含了分母。

---

# 九、D 项：法线分布函数 NDF ★★★★★

## 9.1 D 项解决什么问题？

D 的全称是：

**Normal Distribution Function（法线分布函数）**

它描述微表面法线的统计分布，决定有多少微表面的朝向能够将光线反射到摄像机。

它直接影响：

- 高光范围
- 高光峰值
- 高光的衰减形状
- 表面反射的清晰程度

## 9.2 常用的 NDF 算法

| 算法 | 特点 |
|---|---|
| Blinn-Phong | 计算简单，传统模型常用 |
| Beckmann | 基于高斯斜率分布 |
| GGX | 高光具有较自然的长尾，现代 PBR 常用 |

UE 的经典实时 PBR 方案使用 GGX 法线分布函数，并采用粗糙度平方作为微表面参数。[cdn2.unrealengine.com](https://cdn2.unrealengine.com/Resources/files/2013SiggraphPresentationsNotes-26915738.pdf?utm_source=chatgpt.com)

## 9.3 GGX 公式

\[
\boxed{
D_{GGX}=
\frac{\alpha^2}
{\pi((N\cdot H)^2(\alpha^2-1)+1)^2}
}
\]

其中：

\[
\alpha=Roughness^2
\]

因此：

\[
\alpha^2=Roughness^4
\]

这是一个很容易写错的地方。

材质输入的 Roughness 通常是经过感知重映射的粗糙度。

公式中的 \(\alpha\) 是微表面分布参数。

### HLSL 实现

```hlsl
float DistributionGGX(
    float3 N,
    float3 H,
    float Roughness)
{
    // 材质粗糙度转换为微表面参数
    float a = Roughness * Roughness;

    // a²，等于 Roughness 的四次方
    float a2 = a * a;

    // 宏观法线与半程向量的夹角余弦
    float NoH = saturate(dot(N, H));

    float NoH2 = NoH * NoH;

    // GGX 分母的一部分
    float Denom =
        NoH2 * (a2 - 1.0) + 1.0;

    Denom = PI * Denom * Denom;

    // 防止分母为零
    return a2 / max(Denom, 1e-12);
}
```

工程中还需要限制最小粗糙度，或者单独处理理想镜面，避免极端参数造成数值问题。

## 9.4 粗糙度变化的数学算例

假设：

\[
N\cdot H=1
\]

也就是当前表面正好位于高光中心。

GGX 公式可以简化为：

\[
D=\frac{1}{\pi Roughness^4}
\]

代入不同的粗糙度。

| Roughness | α | 高光中心的 D 值 |
|---:|---:|---:|
| 0.1 | 0.01 | 3183.10 |
| 0.2 | 0.04 | 198.94 |
| 0.3 | 0.09 | 39.30 |
| 0.4 | 0.16 | 12.43 |
| 0.5 | 0.25 | 5.09 |
| 0.6 | 0.36 | 2.46 |
| 0.8 | 0.64 | 0.78 |
| 1.0 | 1.00 | 0.32 |

可以发现，粗糙度越低，高光中心的 D 值越大。

当粗糙度从0.2增加到0.4时：

\[
\frac{198.94}{12.43}\approx16
\]

高光中心的 D 值降低了约16倍。

这解释了为什么游戏中稍微修改一下粗糙度，就可能造成非常明显的视觉变化。

注意，这里计算的是 D 项的峰值，最终像素亮度还需要结合 F、G、光源以及曝光等因素。

### 面试重点

**为什么粗糙度越高，高光范围越大，高光亮度越低？**

因为粗糙度增大后，微表面法线的分布更加分散。

原本集中在某个方向上的反射贡献，会分布到更大的方向范围，因此高光范围扩大，中心峰值下降。

---

# 十、G 项：几何遮蔽函数 ★★★★★

## 10.1 什么是几何遮蔽？

微表面之间并不是完全独立的。

某个微表面即使拥有正确的法线方向，也可能被旁边的微表面挡住。

几何遮蔽主要分为两种。

| 类型 | 中文解释 |
|---|---|
| Shadowing | 微表面遮挡了入射光 |
| Masking | 微表面遮挡了反射光到摄像机的路径 |

### Shadowing（入射遮挡）

某个微表面朝向正确，但是光线在到达它之前，就被其他微表面挡住了。

### Masking（出射遮挡）

光线成功到达微表面，也发生了反射。

但是反射光在到达摄像机之前，被旁边的微表面挡住了。

因此，需要使用 G 项对实际可见的微表面进行修正。[pbr-book.org](https://pbr-book.org/3ed-2018/Reflection_Models/Microfacet_Models?utm_source=chatgpt.com)

## 10.2 哪些情况下遮蔽更明显？

通常有以下几种情况。

- 表面粗糙度较高。
- 光源接近表面的切线方向。
- 摄像机接近表面的切线方向。
- 微表面起伏比较明显。

G 的取值通常在：

\[
0\leq G\leq1
\]

| G 值 | 含义 |
|---:|---|
| 1 | 没有微表面遮挡损失 |
| 0.8 | 保留约80%的对应贡献 |
| 0.3 | 大部分贡献被遮挡 |
| 0 | 完全被遮挡 |

## 10.3 Smith 几何遮蔽函数

一种常见的可分离 Smith 形式为：

\[
G(L,V)=G_1(L)G_1(V)
\]

对于 GGX，可以使用：

\[
G_1(X)=
\frac{2(N\cdot X)}
{(N\cdot X)+
\sqrt{\alpha^2+(1-\alpha^2)(N\cdot X)^2}}
\]

教学和实时渲染中还经常使用计算更加简单的 Schlick-GGX 近似。

\[
G_1(X)=
\frac{N\cdot X}
{(N\cdot X)(1-k)+k}
\]

经典直接光照近似中：

\[
k=\frac{(Roughness+1)^2}{8}
\]

这是常见的直接光照重映射方案，IBL 和其他 Smith 实现可能采用不同的处理。[cdn2.unrealengine.com](https://cdn2.unrealengine.com/Resources/files/2013SiggraphPresentationsNotes-26915738.pdf?utm_source=chatgpt.com)

### HLSL 实现

```hlsl
float GeometrySchlickGGX(
    float NoX,
    float Roughness)
{
    // 直接光照使用的粗糙度重映射
    float r = Roughness + 1.0;

    float k = (r * r) / 8.0;

    float Denom =
        NoX * (1.0 - k) + k;

    return NoX / max(Denom, 0.000001);
}

float GeometrySmith(
    float3 N,
    float3 V,
    float3 L,
    float Roughness)
{
    float NoV = saturate(dot(N, V));
    float NoL = saturate(dot(N, L));

    // 出射方向的遮蔽
    float G_View =
        GeometrySchlickGGX(NoV, Roughness);

    // 入射方向的遮蔽
    float G_Light =
        GeometrySchlickGGX(NoL, Roughness);

    // 合并两个方向的遮蔽
    return G_View * G_Light;
}
```

## 10.4 G、AO 和 Shadow Map 有什么区别？

这是一个高频面试问题。

| 对比项 | G 项 | AO | Shadow Map |
|---|---|---|---|
| 中文 | 微表面几何遮蔽 | 环境光遮蔽 | 阴影贴图 |
| 遮挡尺度 | 微观 | 局部几何结构 | 场景物体 |
| 主要对象 | 微表面之间 | 缝隙、墙角等 | 物体之间 |
| 与光源方向有关 | 是 | 普通标量 AO 通常无关 | 是 |
| 与观察方向有关 | 是 | 视实现而定 | 通常无关 |
| 主要影响 | 镜面 BRDF | 间接光照 | 直接光照 |
| 实现方式 | 数学公式 | 贴图、SSAO、GTAO 等 | 光源空间深度比较 |

例如角色拿着一把金属剑。

- 金属表面微小凹凸产生的遮挡，由 G 项描述。
- 剑柄缝隙中的环境光变暗，可以由 AO 描述。
- 剑投射到地面上的阴影，可以由 Shadow Map 描述。

---

# 十一、F 项：菲涅尔反射 Fresnel ★★★★★

这是理解 PBR 最重要的知识点之一。

## 11.1 什么是菲涅尔效应？

**菲涅尔效应描述了光线在两种介质交界面上的反射比例随入射角度发生变化的现象。**

现实中最典型的例子就是水面。

当你站在池塘旁边：

- 垂直向下看，可以看到水底。
- 逐渐降低视线，可以看到更多天空倒影。
- 接近水平观察水面时，水面看起来接近镜子。

类似现象还会出现在：

- 玻璃
- 塑料
- 皮革
- 汽车表面
- 角色皮肤

这就是为什么很多物体在边缘位置会表现出更明显的反射。

## 11.2 什么是 F0？

**F0（Normal Incidence Reflectance，法向入射反射率）**，表示光线垂直照射到材质界面时的镜面反射比例。

对于非吸收的电介质，可以通过折射率计算。

\[
\boxed{
F_0=
\left(
\frac{n_1-n_2}{n_1+n_2}
\right)^2
}
\]

其中：

- \(n_1\) 表示入射介质折射率。
- \(n_2\) 表示目标介质折射率。

假设光线从空气进入玻璃。

空气折射率约为：

\[
n_1=1.0
\]

玻璃折射率约为：

\[
n_2=1.5
\]

则：

\[
F_0=
\left(
\frac{1-1.5}{1+1.5}
\right)^2
\]

\[
F_0=0.04
\]

也就是说，垂直入射时，约4%的光能在这个界面发生镜面反射。

### 常见非金属材质的 F0

| 材质 | 近似折射率 | F0 |
|---|---:|---:|
| 水 | 1.33 | 0.020 |
| 冰 | 1.31 | 0.018 |
| 玻璃 | 1.50 | 0.040 |
| 常见塑料 | 1.50 | 0.040 |
| 钻石 | 2.42 | 0.172 |

因此，许多实时 PBR 系统会将普通非金属材质的默认 F0 设置为0.04。

## 11.3 Schlick 菲涅尔近似公式

完整的菲涅尔方程计算相对复杂。

实时游戏中常使用 Schlick 近似。

\[
\boxed{
F=F_0+(1-F_0)(1-V\cdot H)^5
}
\]

其中：

- \(F_0\) 表示基础镜面反射率。
- \(V\) 表示观察方向。
- \(H\) 表示半程向量。

### HLSL 实现

```hlsl
float3 FresnelSchlick(
    float CosTheta,
    float3 F0)
{
    // 防止点积超出范围
    CosTheta = saturate(CosTheta);

    // 菲涅尔近似
    return F0 +
        (1.0 - F0) *
        pow(1.0 - CosTheta, 5.0);
}
```

调用方式：

```hlsl
float VoH = saturate(dot(V, H));

float3 F = FresnelSchlick(VoH, F0);
```

## 11.4 菲涅尔数值算例

假设一个普通非金属材质：

\[
F_0=0.04
\]

根据 Schlick 公式计算。

| 相对于微表面法线的角度 | \(V\cdot H\) | 镜面反射率 |
|---:|---:|---:|
| 0° | 1.000 | 4.00% |
| 30° | 0.866 | 4.00% |
| 45° | 0.707 | 4.21% |
| 60° | 0.500 | 7.00% |
| 75° | 0.259 | 25.47% |
| 80° | 0.174 | 40.99% |
| 85° | 0.087 | 64.85% |
| 90° | 0.000 | 100% |

可以发现，越接近掠射角，反射率越高。

即使是普通非金属材质，在非常倾斜的入射角度下，也可能表现出很强的反射。

## 11.5 为什么直接光照使用 V·H，边缘光却经常使用 N·V？

这是非常值得理解的一个区别。

### 微表面镜面反射

```hlsl
dot(V, H)
```

H 表示实际参与当前镜面反射的微表面法线。

因此，Cook-Torrance 直接光照中的菲涅尔项通常使用 \(V\cdot H\)。

### 游戏角色边缘光

```hlsl
float Rim =
    pow(1.0 - saturate(dot(N, V)), 3.0);
```

这里使用宏观表面法线与观察方向的夹角。

经常用于：

- 角色轮廓光
- 技能护盾
- 受击高亮
- 幻影效果
- 二次元角色边缘光

这是借用了菲涅尔现象的视觉特征，属于常见的艺术化处理。

---

# 十二、金属与非金属的区别 ★★★★★

## 12.1 非金属（Dielectric，电介质）

例如：

- 木头
- 塑料
- 皮革
- 石头
- 陶瓷
- 油漆

对于常见不透明非金属材质：

- 部分光线在表面发生镜面反射。
- 部分光线进入材质内部。
- 内部发生吸收和散射。
- 产生带有材质颜色的漫反射。

其镜面反射通常接近中性颜色。

例如红色塑料在白光下表现为：

- 红色漫反射。
- 接近白色的镜面高光。

## 12.2 金属（Conductor，导体）

例如：

- 黄金
- 白银
- 铜
- 铁
- 铝

金属内部存在大量自由电子，光进入金属后会迅速衰减。

常用金属度 PBR 模型中，纯金属通常只保留镜面反射，忽略体散射形成的漫反射。

同时，金属的反射率具有明显的波长依赖性。

例如黄金会更多地反射长波长可见光，因此其镜面反射呈现金黄色。

### 金属与非金属对比

| 属性 | 非金属 | 金属 |
|---|---|---|
| Metallic | 0 | 1 |
| 漫反射 | 有 | 通常近似为0 |
| 镜面反射 | 有 | 有 |
| F0 | 通常较低 | 通常较高 |
| 镜面反射颜色 | 通常接近中性 | 可以带颜色 |
| BaseColor | 主要控制漫反射颜色 | 主要控制镜面反射颜色 |
| 粗糙度 | 可高可低 | 可高可低 |

## 12.3 Metallic 如何参与计算？

常见金属度工作流采用以下公式。

```hlsl
// 非金属默认基础镜面反射率
float3 F0 = float3(0.04, 0.04, 0.04);

// 根据金属度插值
F0 = lerp(F0, BaseColor, Metallic);
```

其中：

\[
lerp(A,B,t)=A(1-t)+Bt
\]

因此：

\[
\boxed{
F_0=0.04(1-Metallic)+BaseColor\cdot Metallic
}
\]

### 情况一：红色塑料

```hlsl
BaseColor = float3(0.8, 0.1, 0.1);

Metallic = 0.0;
```

最终：

```hlsl
F0 = float3(0.04, 0.04, 0.04);
```

表现为红色漫反射和中性镜面高光。

### 情况二：铜制金属

```hlsl
BaseColor = float3(0.95, 0.64, 0.54);

Metallic = 1.0;
```

最终：

```hlsl
F0 = float3(0.95, 0.64, 0.54);
```

表现为带有铜色的镜面反射。

### 情况三：生锈的金属

假设一把铁剑发生生锈。

| 区域 | Metallic | Roughness 示例 |
|---|---:|---:|
| 抛光刀刃 | 1 | 0.15 |
| 普通金属 | 1 | 0.35 |
| 生锈区域 | 0 | 0.85 |
| 油漆区域 | 0 | 0.45 |
| 皮革区域 | 0 | 0.70 |

生锈区域主要表现为氧化物，其表面按照非金属处理。

## 12.4 Metallic 可以设置成0.5吗？

技术上可以。

但是对于均匀、纯净的普通材质，通常优先选择0或者1。

中间值常用于：

- 一个像素内混合多种材质。
- 金属与锈迹的过渡区域。
- 贴图边界过滤。
- Mipmap 采样。
- 材质混合和艺术化效果。

例如汽车喷漆区域的最外层是油漆，应按非金属处理，露出的金属部分才使用金属度1。这也是 Epic 推荐的材质制作思路。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/physically-based-materials-in-unreal-engine?utm_source=chatgpt.com)

---

# 十三、漫反射模型与能量守恒 ★★★★★

## 13.1 Lambert 漫反射模型

实时 PBR 中常用 Lambert 漫反射模型。

\[
\boxed{
f_{diffuse}=\frac{BaseColor}{\pi}
}
\]

对应代码：

```hlsl
float3 DiffuseBRDF =
    BaseColor / PI;
```

这里有一个非常高频的面试问题。

## 13.2 为什么 Lambert 漫反射需要除以 π？

假设物体表面向上半球均匀地反射光线。

整个上半球的立体角是：

\[
2\pi
\]

但反射能量积分中还存在余弦项。

\[
\int_{\Omega}\cos\theta d\omega
\]

将立体角展开：

\[
d\omega=\sin\theta d\theta d\phi
\]

于是：

\[
\int_0^{2\pi}
\int_0^{\frac{\pi}{2}}
\cos\theta\sin\theta
d\theta d\phi
\]

计算结果：

\[
2\pi\times\frac12=\pi
\]

因此，如果希望整个半球反射出去的能量等于材质的漫反射率，就需要除以 π。

\[
\int_{\Omega}
\frac{BaseColor}{\pi}
\cos\theta d\omega
=BaseColor
\]

**除以 π 的作用是对 Lambert 漫反射进行能量归一化。**

## 13.3 如何分配漫反射和镜面反射？

一种常见的教学近似为：

\[
K_s=F
\]

\[
K_d=(1-F)(1-Metallic)
\]

对应代码：

```hlsl
// 镜面反射的能量比例
float3 Ks = F;

// 剩余的能量用于漫反射等过程
float3 Kd = 1.0 - Ks;

// 金属没有漫反射分量
Kd *= 1.0 - Metallic;
```

最终：

```hlsl
float3 Diffuse =
    Kd * BaseColor / PI;
```

### 非金属情况

假设：

```hlsl
Metallic = 0.0;
F = 0.04;
```

则：

```hlsl
Ks = 0.04;
Kd = 0.96;
```

### 金属情况

假设：

```hlsl
Metallic = 1.0;
```

则：

```hlsl
Kd = 0.0;
```

漫反射完全消失。

需要注意，这是一种常用的实时近似，并不能单独保证任意参数下的严格能量守恒。不同引擎可能使用不同的漫反射模型、能量补偿和分层材质方案。

---

# 十四、完整 PBR 直接光照公式 ★★★★★

现在将前面的知识点全部组合起来。

## 14.1 完整 BRDF

\[
f_r=f_{diffuse}+f_{specular}
\]

展开后：

\[
\boxed{
f_r=
K_d\frac{BaseColor}{\pi}
+
\frac{DFG}
{4(N\cdot L)(N\cdot V)}
}
\]

其中：

\[
K_d=(1-F)(1-Metallic)
\]

代入渲染方程，单个解析光源的直接光照贡献可以近似写成：

\[
\boxed{
L_{direct}=
\left(
K_d\frac{BaseColor}{\pi}
+
\frac{DFG}{4NoLNoV}
\right)
L_iNoL
}
\]

实际还需要加入阴影和光照衰减。

## 14.2 计算流程

```mermaid
flowchart TD
    A["读取材质参数"] --> B["计算 N、L、V、H"]
    B --> C["D：GGX 法线分布"]
    B --> D["G：微表面几何遮蔽"]
    B --> E["F：菲涅尔反射"]
    C --> F["Cook-Torrance 镜面反射"]
    D --> F
    E --> F
    E --> G["计算剩余漫反射权重"]
    G --> H["Lambert 漫反射"]
    F --> I["合并 BRDF"]
    H --> I
    I --> J["乘以光照、NoL、阴影和衰减"]
    J --> K["直接光照结果"]
```

## 14.3 完整 HLSL 示例代码

下面是一份方便理解原理的直接光照实现，使用前面介绍的 GGX、Schlick Fresnel 和 Schlick-GGX。

```hlsl
static const float PI = 3.14159265359;

// =====================================================
// D：GGX 法线分布函数
// =====================================================
float D_GGX(float NoH, float Roughness)
{
    float a = Roughness * Roughness;
    float a2 = a * a;

    float d = NoH * NoH * (a2 - 1.0) + 1.0;

    return a2 / max(PI * d * d, 1e-12);
}

// =====================================================
// F：菲涅尔反射
// =====================================================
float3 F_Schlick(float VoH, float3 F0)
{
    float x = 1.0 - saturate(VoH);

    // x 的五次方
    float x5 = x * x * x * x * x;

    return F0 + (1.0 - F0) * x5;
}

// =====================================================
// G：单方向几何遮蔽
// =====================================================
float G_Schlick(float NoX, float Roughness)
{
    float r = Roughness + 1.0;

    float k = r * r / 8.0;

    return NoX / (NoX * (1.0 - k) + k);
}

// =====================================================
// G：Smith 几何遮蔽
// =====================================================
float G_Smith(
    float NoV,
    float NoL,
    float Roughness)
{
    return G_Schlick(NoV, Roughness)
         * G_Schlick(NoL, Roughness);
}

// =====================================================
// 计算单个光源产生的 PBR 直接光照
// N、V、L 均为归一化方向
// =====================================================
float3 CalculatePBR(
    float3 N,
    float3 V,
    float3 L,
    float3 BaseColor,
    float Metallic,
    float Roughness,
    float3 LightColor,
    float LightIntensity,
    float Attenuation,
    float Shadow)
{
    // 1. 限制参数范围
    Roughness = clamp(Roughness, 0.05, 1.0);

    Metallic = saturate(Metallic);

    // 2. 计算点积
    float NoL = saturate(dot(N, L));
    float NoV = saturate(dot(N, V));

    // 背光或背面，不贡献当前直接光
    if (NoL <= 0.0 || NoV <= 0.0)
    {
        return float3(0, 0, 0);
    }

    // 3. 计算半程向量
    float3 H = normalize(V + L);

    float NoH = saturate(dot(N, H));
    float VoH = saturate(dot(V, H));

    // 4. 计算基础镜面反射率
    float3 F0 = lerp(
        float3(0.04, 0.04, 0.04),
        BaseColor,
        Metallic
    );

    // 5. 计算微表面模型的三个核心参数
    float D = D_GGX(NoH, Roughness);

    float G = G_Smith(NoV, NoL, Roughness);

    float3 F = F_Schlick(VoH, F0);

    // 6. Cook-Torrance 镜面反射
    float3 Specular =
        (D * G * F)
        / max(4.0 * NoV * NoL, 0.000001);

    // 7. 漫反射能量分配
    float3 Kd = (1.0 - F) * (1.0 - Metallic);

    // 8. Lambert 漫反射
    float3 Diffuse =
        Kd * BaseColor / PI;

    // 9. 光源颜色、强度和距离衰减
    float3 Radiance =
        LightColor * LightIntensity * Attenuation;

    // 10. 合并直接光照
    // Shadow 为可见度，1 表示未被遮挡
    float3 DirectLighting =
        (Diffuse + Specular)
        * Radiance
        * NoL
        * Shadow;

    return DirectLighting;
}
```

多个光源则进行累加。

```hlsl
float3 DirectLighting = 0;

for (int i = 0; i < LightCount; ++i)
{
    DirectLighting += CalculatePBR(
        N,
        V,
        Lights[i].Direction,
        BaseColor,
        Metallic,
        Roughness,
        Lights[i].Color,
        Lights[i].Intensity,
        Lights[i].Attenuation,
        Lights[i].Shadow
    );
}
```

这份代码用于理解数学原理，省略了引擎中的光源形状处理、能量补偿、Shader 优化和特殊材质分支，与 UE5 实际 Shader 的实现细节会有差异。

---

# 十五、完整计算一次 PBR 光照

假设现在有一个红色塑料球。

材质参数：

```hlsl
BaseColor = float3(0.8, 0.2, 0.1);

Metallic = 0.0;

Roughness = 0.5;
```

为了方便计算，假设光源方向、观察方向与法线完全一致。

```hlsl
N = float3(0, 0, 1);
L = float3(0, 0, 1);
V = float3(0, 0, 1);
H = float3(0, 0, 1);
```

因此：

\[
NoL=NoV=NoH=VoH=1
\]

光照强度设为1，忽略阴影、间接光照和距离衰减。

## 第一步：计算 F0

由于是非金属：

\[
F_0=(0.04,0.04,0.04)
\]

## 第二步：计算 D

\[
\alpha=0.5^2=0.25
\]

\[
\alpha^2=0.0625
\]

\[
D=\frac{1}{\pi\times0.0625}
\]

\[
D\approx5.093
\]

## 第三步：计算 G

由于入射方向和观察方向均垂直表面：

\[
G=1
\]

## 第四步：计算 F

\[
F=0.04+(1-0.04)(1-1)^5
\]

\[
F=0.04
\]

## 第五步：计算镜面反射

\[
Specular=
\frac{5.093\times1\times0.04}{4}
\]

\[
Specular\approx0.05093
\]

因此：

```hlsl
Specular = float3(
    0.05093,
    0.05093,
    0.05093
);
```

## 第六步：计算漫反射

\[
K_d=(1-0.04)(1-0)=0.96
\]

\[
Diffuse=
\frac{0.96(0.8,0.2,0.1)}{\pi}
\]

得到：

```hlsl
Diffuse = float3(
    0.24446,
    0.06112,
    0.03056
);
```

## 第七步：计算最终直接光照

```hlsl
FinalColor = Diffuse + Specular;
```

结果：

```hlsl
FinalColor = float3(
    0.29539,
    0.11205,
    0.08149
);
```

这就是当前着色点在线性空间下的直接光照结果。

之后通常还需要加上间接光照、自发光，再经过曝光、色调映射等流程才能显示到屏幕上。

---

# 十六、IBL 基于图像的光照 ★★★★★

前面主要讲解了直接光照。

但是仅仅实现直接光照，通常还无法得到完整、自然的 PBR 效果。

## 16.1 为什么需要 IBL？

假设一个纯金属球放在房间中。

它的参数为：

```hlsl
Metallic = 1.0;

Roughness = 0.15;
```

由于纯金属没有漫反射：

```hlsl
Diffuse = 0;
```

如果场景中只有一个点光源，又没有任何环境反射，那么金属球可能只有一个很亮的高光，其余区域接近黑色。

这是因为金属的视觉表现非常依赖周围环境的反射。

因此需要引入：

**IBL（Image Based Lighting，基于图像的光照）。**

IBL 使用环境图像描述来自不同方向的光照信息。

例如一张 HDR 环境贴图中包含：

- 天空
- 太阳
- 地面
- 建筑
- 窗户
- 室内灯光

通过对环境贴图进行采样，就可以计算环境对物体产生的光照贡献。

## 16.2 Cubemap 环境立方体贴图

Cubemap 由六张纹理组成。

| 方向 | 表示 |
|---|---|
| +X | X 轴正方向 |
| -X | X 轴负方向 |
| +Y | Y 轴正方向 |
| -Y | Y 轴负方向 |
| +Z | Z 轴正方向 |
| -Z | Z 轴负方向 |

与普通二维纹理不同，Cubemap 可以直接使用三维方向向量进行采样。

```hlsl
float3 EnvironmentColor =
    EnvironmentMap.Sample(
        EnvironmentSampler,
        Direction
    ).rgb;
```

例如计算理想镜面反射方向：

\[
R=2(N\cdot V)N-V
\]

对应代码：

```hlsl
float3 R = reflect(-V, N);
```

然后采样环境贴图：

```hlsl
float3 ReflectionColor =
    EnvironmentMap.Sample(
        EnvironmentSampler,
        R
    ).rgb;
```

但这样直接采样只适合接近理想镜面的情况。

粗糙材质需要考虑一段方向范围内的环境光贡献。

---

# 十七、IBL 具体实现原理

IBL 通常拆分为两部分。

```mermaid
flowchart TD
    A["HDR 环境贴图"] --> B["漫反射卷积"]
    A --> C["GGX 镜面预过滤"]
    B --> D["Irradiance Map 辐照度贴图"]
    C --> E["不同粗糙度的环境贴图 Mip"]
    F["预积分 BRDF"] --> G["BRDF LUT"]
    D --> H["间接漫反射"]
    E --> I["间接镜面反射"]
    G --> I
    H --> J["间接光照结果"]
    I --> J
```

## 17.1 间接漫反射（Diffuse IBL）

漫反射需要考虑整个半球上的环境光。

\[
L_{diffuse}=
\frac{BaseColor}{\pi}
\int_{\Omega}
L_i(L)(N\cdot L)d\omega_i
\]

由于 Lambert 漫反射与观察方向无关，可以提前计算：

\[
E(N)=
\int_{\Omega}
L_i(L)(N\cdot L)d\omega_i
\]

将计算结果保存到：

**Irradiance Map（辐照度贴图）**

运行时只需要根据表面法线进行采样。

```hlsl
// 根据法线方向采样辐照度贴图
float3 Irradiance =
    IrradianceMap.Sample(
        EnvSampler,
        N
    ).rgb;

// 计算间接漫反射
float3 DiffuseIBL =
    Kd * BaseColor * Irradiance / PI;
```

部分实现会提前将 \(1/\pi\) 烘焙到贴图中，此时运行时无需再次相除。

除了辐照度贴图，游戏引擎也经常使用 SH（Spherical Harmonics，球谐函数）压缩低频的漫反射环境光信息。

## 17.2 间接镜面反射（Specular IBL）

镜面反射积分更加复杂。

\[
L_{specular}=
\int_{\Omega}
L_i(L)
\frac{DFG}{4NoLNoV}
NoL\,d\omega_i
\]

它同时受到以下因素影响：

- 表面法线
- 观察方向
- 粗糙度
- 菲涅尔反射
- 环境光颜色
- 几何遮蔽

如果每个像素都实时采样数百次环境贴图，性能成本会非常高。

因此，经典实时 PBR 使用：

**Split Sum Approximation（分离求和近似）**

将计算近似拆分为：

1. Prefiltered Environment Map，预过滤环境贴图。
2. BRDF LUT，预积分查找表。

这是 Epic 经典实时 PBR 方案中的重要优化。[cdn2.unrealengine.com](https://cdn2.unrealengine.com/Resources/files/2013SiggraphPresentationsNotes-26915738.pdf?utm_source=chatgpt.com)

---

## 17.3 Prefiltered Environment Map 预过滤环境贴图

针对不同粗糙度，提前对环境贴图进行 GGX 卷积处理。

| Mip 层级示例 | 粗糙度示例 | 表现 |
|---|---:|---|
| Mip 0 | 0.0 | 清晰反射 |
| Mip 1 | 0.2 | 轻微模糊 |
| Mip 2 | 0.4 | 中等模糊 |
| Mip 3 | 0.6 | 比较模糊 |
| Mip 4 | 0.8 | 非常模糊 |
| Mip 5 | 1.0 | 大范围反射 |

运行时根据粗糙度选择不同的 Mip 层级。

```hlsl
// 计算镜面反射方向
float3 R = reflect(-V, N);

// 根据粗糙度选择预过滤层级
float MipLevel =
    Roughness * MaxReflectionMip;

// 采样预过滤环境贴图
float3 PrefilteredColor =
    PrefilterMap.SampleLevel(
        EnvSampler,
        R,
        MipLevel
    ).rgb;
```

这里的 Mip 映射是一种示例约定，实际引擎可以采用非线性映射。

需要注意，预过滤环境贴图的 Mip 是按照微表面反射分布进行卷积生成的，普通纹理的缩小过滤无法精确替代这一过程。

---

## 17.4 BRDF LUT 是什么？

LUT 全称为：

**Look-Up Table（查找表）**

BRDF LUT 用于保存提前计算好的部分 BRDF 积分结果。

通常使用一张二维纹理。

| 纹理坐标或通道 | 含义 |
|---|---|
| U | \(N\cdot V\) |
| V | Roughness |
| R | 缩放系数 A |
| G | 偏移系数 B |

为什么可以存成两个通道？

因为 Schlick 菲涅尔公式可以展开。

令：

\[
F_c=(1-V\cdot H)^5
\]

则：

\[
F=F_0+(1-F_0)F_c
\]

整理得到：

\[
F=F_0(1-F_c)+F_c
\]

因此，可以将积分中与 \(F_0\) 相关和无关的部分拆开。

最终近似表示为：

\[
\boxed{
L_{specularIBL}
\approx
PrefilteredColor
(F_0A+B)
}
\]

其中 A、B 可以预计算并存储到二维纹理中。

对应代码：

```hlsl
float NoV = saturate(dot(N, V));

// 采样 BRDF 查找表
float2 BRDF =
    BRDFLUT.Sample(
        ClampSampler,
        float2(NoV, Roughness)
    ).rg;

// 计算间接镜面反射
float3 SpecularIBL =
    PrefilteredColor *
    (F0 * BRDF.x + BRDF.y);
```

这样，原本需要大量采样和复杂积分的计算，可以近似转换为：

- 一次预过滤环境贴图查询。
- 一次 BRDF LUT 查询。
- 少量乘加运算。

### 高频面试问题

**为什么 BRDF LUT 不需要将 BaseColor 和 Metallic 作为额外的纹理维度？**

因为在这种近似中，BaseColor 和 Metallic 对基础镜面反射率的影响已经被分离到 \(F_0\) 中。

运行时可以直接使用 \(F_0\) 与预积分结果组合，不需要额外增加查找表维度。

---

# 十八、PBR 中的多次散射

这是中高级渲染岗位经常深入追问的内容。

## 18.1 单次散射存在什么问题？

前面讲解的基础 Cook-Torrance 模型主要考虑单次镜面反射。

假设光线击中一个微表面，然后被另一个微表面挡住。

基础单次散射模型会将这部分贡献通过 G 项剔除。

但是在真实世界中，这束光可能发生第二次、第三次反射，最终仍然离开表面并进入摄像机。

```mermaid
flowchart TD
    A["入射光"] --> B["第一次微表面反射"]
    B --> C["直接离开表面"]
    B --> D["击中其他微表面"]
    D --> E["第二次反射"]
    E --> F["离开表面"]
    E --> G["继续反射或被吸收"]
```

基础单次散射模型忽略了后续反射的贡献。

因此可能导致：

- 粗糙金属过暗。
- 高粗糙度区域损失过多能量。
- 材质随着粗糙度增加出现不自然的变黑。

这是经典微表面模型已知的近似误差。[pbr-book.org](https://pbr-book.org/4ed/Reflection_Models/Roughness_Using_Microfacet_Theory?utm_source=chatgpt.com)

## 18.2 如何解决？

常见方案包括：

- Multiple Scattering BRDF，多次散射 BRDF。
- Energy Compensation，能量补偿。
- 使用预积分 LUT 估算损失的反射能量。
- 更完整的微表面光线追踪。

可以概念性地表示为：

\[
f_{specular}=
f_{single}+f_{multiple}
\]

即：

\[
镜面反射=单次散射贡献+多次散射贡献
\]

### 白炉测试（White Furnace Test）

这是验证 BRDF 能量表现的一种常见方法。

将一个完全反射、没有吸收的材质球放在亮度均匀的白色环境中。

理论上，如果模型能够正确保留全部能量，那么该材质球应当与周围白色环境融为一体。

如果粗糙度增加后球体明显变暗，可能意味着模型遗漏了多次散射等能量贡献。

---

# 十九、UE5 中 PBR 材质参数详解

## 19.1 常用材质输入

以 UE5 常见的 Default Lit 材质工作流为例。

| UE5 材质参数 | 中文名称 | 主要作用 |
|---|---|---|
| Base Color | 基础颜色 | 控制漫反射颜色或金属反射颜色 |
| Metallic | 金属度 | 控制材质的金属属性 |
| Specular | 镜面反射参数 | 主要调整非金属的 F0 |
| Roughness | 粗糙度 | 控制微表面反射分布 |
| Normal | 法线 | 改变局部着色法线 |
| Ambient Occlusion | 环境光遮蔽 | 描述局部环境光遮挡 |
| Emissive Color | 自发光 | 表面自身发光 |
| Opacity | 不透明度 | 控制透明材质表现 |
| Anisotropy | 各向异性 | 控制不同方向上的反射分布 |
| Tangent | 切线 | 控制各向异性的方向 |

## 19.2 Base Color 基础颜色

Base Color 在不同材质类型下具有不同含义。

```hlsl
// 非金属
DiffuseColor = BaseColor;

// 金属
SpecularColor = BaseColor;
```

制作 Base Color 贴图时，应尽量避免直接烘焙：

- 场景阴影
- 镜面高光
- 强烈方向光
- 固定环境反射

否则，当场景中的灯光改变后，可能出现重复光照或者错误的阴影。

## 19.3 UE5 的 Specular 为什么默认是0.5？

这是非常高频的 UE 渲染面试问题。

UE 传统金属度工作流中，非金属的 F0 常用映射为：

\[
\boxed{
F_0=0.08\times Specular
}
\]

因此：

\[
Specular=0.5
\]

对应：

\[
F_0=0.08\times0.5=0.04
\]

也就是常见非金属材质约4%的法向入射反射率。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/physically-based-materials-in-unreal-engine?utm_source=chatgpt.com)

| UE Specular | 对应非金属 F0 |
|---:|---:|
| 0.0 | 0% |
| 0.25 | 2% |
| 0.5 | 4% |
| 0.75 | 6% |
| 1.0 | 8% |

在简化的 Shader 中，可以写成：

```hlsl
float3 F0 = lerp(
    0.08 * Specular,
    BaseColor,
    Metallic
);
```

对于普通非金属材质，通常保持 Specular 默认值即可。

如果希望材质看起来更加粗糙、没有明显高光，首先应该调整 Roughness。

## 19.4 Roughness 粗糙度

以下为制作游戏材质时可以参考的起始值，具体数值需要结合参考照片、贴图和场景光照调整。

| 材质 | Metallic | Roughness 参考值 |
|---|---:|---:|
| 抛光刀刃 | 1 | 0.05～0.20 |
| 金色装饰 | 1 | 0.15～0.30 |
| 普通钢铁 | 1 | 0.25～0.50 |
| 磨砂金属 | 1 | 0.50～0.80 |
| 生锈区域 | 0 | 0.70～1.00 |
| 亮面塑料 | 0 | 0.15～0.35 |
| 皮革 | 0 | 0.40～0.75 |
| 普通布料 | 0 | 0.65～0.95 |
| 石头 | 0 | 0.65～0.95 |

## 19.5 Normal 和 Roughness 的区别

这两个参数都可以让物体看起来更加凹凸不平，很容易混淆。

| 对比项 | Normal | Roughness |
|---|---|---|
| 中文 | 法线贴图 | 粗糙度贴图 |
| 修改对象 | 局部着色法线 | 微表面法线统计分布 |
| 主要影响 | 光照方向和局部反射方向 | 高光宽度和反射清晰度 |
| 能否表现明显凹凸 | 可以模拟 | 通常不能 |
| 是否影响轮廓 | 普通法线贴图不会 | 不会 |
| 数据类型 | 三维向量 | 标量 |

例如制作一块划伤的金属。

- Normal 表现划痕的凹凸方向。
- Roughness 表现划痕区域的反射模糊程度。
- Metallic 表现金属是否裸露。
- Base Color 表现氧化、污渍和基础颜色。

---

# 二十、UE5 中常用的 PBR 贴图打包

游戏项目通常不会给每个标量参数单独创建一张纹理。

经常采用 ORM 贴图进行通道打包。

## 20.1 ORM 贴图

| 通道 | 参数 | 中文含义 |
|---|---|---|
| R | Occlusion | 环境光遮蔽 |
| G | Roughness | 粗糙度 |
| B | Metallic | 金属度 |

对应代码：

```hlsl
// 一次纹理采样获得三个材质参数
float3 ORM =
    ORMTexture.Sample(
        TextureSampler,
        UV
    ).rgb;

// R：环境光遮蔽
float AO = ORM.r;

// G：粗糙度
float Roughness = ORM.g;

// B：金属度
float Metallic = ORM.b;
```

这样可以：

- 减少纹理采样次数。
- 减少独立纹理资源数量。
- 降低部分纹理访问成本。
- 方便统一管理材质资源。

ORM 是常见约定，项目也可以使用其他通道排列方式。

## 20.2 哪些贴图需要开启 sRGB？

| 贴图类型 | sRGB 设置 |
|---|---|
| Base Color | 通常开启 |
| Emissive 颜色贴图 | 根据存储编码决定 |
| Normal | 关闭 |
| Metallic | 关闭 |
| Roughness | 关闭 |
| AO | 关闭 |
| ORM | 关闭 |
| 普通 Mask | 关闭 |

原因是 Base Color 通常存储经过 sRGB 编码的颜色数据，需要转换到线性空间参与光照计算。

而 Roughness、Metallic、AO 等存储的是数值数据，应直接读取。Epic 也明确建议用于通道打包的 Mask 纹理关闭 sRGB。[Epic Developer Community](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-texture-masks-in-unreal-engine?utm_source=chatgpt.com)

### 错误开启 sRGB 会发生什么？

假设粗糙度贴图存储了0.5。

正确读取：

```hlsl
Roughness = 0.5;
```

错误开启 sRGB 后，经过解码：

```hlsl
Roughness ≈ 0.214;
```

因此原本粗糙度0.5的材质，会表现得像粗糙度0.214的材质。

由于 GGX 高光峰值与粗糙度四次方有关，这种错误会造成非常明显的高光差异。

---

# 二十一、PBR 在 UE5 渲染管线中的位置

结合前面学习过的延迟渲染、GBuffer、阴影和后处理，可以将典型桌面端延迟渲染流程简化为：

```mermaid
flowchart TD
    A["模型顶点与材质数据"] --> B["顶点处理与光栅化"]
    B --> C["Base Pass 材质求值"]
    C --> D["GBuffer"]
    D --> E["基础颜色、法线、金属度、粗糙度等"]
    E --> F["直接光照 PBR BRDF"]
    G["光源数据"] --> F
    H["Shadow Map / VSM"] --> F
    E --> I["间接光照与环境反射"]
    J["Lumen / IBL / 反射捕获"] --> I
    F --> K["HDR Scene Color"]
    I --> K
    K --> L["曝光、Bloom、色调映射等"]
    L --> M["输出到屏幕"]
```

具体 Pass 顺序、材质数据布局和光照合成方式会随 UE5 版本、渲染路径和项目配置变化。

## 21.1 Base Pass 阶段

主要处理：

- 材质纹理采样。
- Base Color 计算。
- Normal 计算。
- Roughness 计算。
- Metallic 计算。
- 写入 GBuffer 等渲染目标。

## 21.2 Lighting Pass 阶段

读取相关 GBuffer 数据。

```hlsl
// 教学伪代码
MaterialData Material =
    DecodeGBuffer(ScreenUV);

float3 N = Material.WorldNormal;

float3 BaseColor = Material.BaseColor;

float Metallic = Material.Metallic;

float Roughness = Material.Roughness;
```

然后结合光源信息计算 BRDF。

```hlsl
float3 DirectLight =
    EvaluateBRDF(Material, LightData);
```

## 21.3 间接光照阶段

通过不同的技术获得间接光照信息。

例如：

- Lumen Global Illumination
- Lumen Reflections
- Sky Light
- Reflection Capture
- Screen Space Reflection
- Lightmap

## 21.4 HDR 与后处理阶段

PBR 计算得到的光照结果可能远大于1。

例如：

```hlsl
SceneColor = float3(8.0, 5.0, 2.0);
```

因此需要 HDR（High Dynamic Range，高动态范围）缓冲保存光照结果。

之后再经过：

- Exposure，曝光。
- Bloom，泛光。
- Tone Mapping，色调映射。
- Color Grading，颜色分级。
- 输出颜色空间转换。

最后显示到屏幕。

这也是为什么 PBR 的 Shader 计算中不能随意对最终光照结果使用 `saturate()`，否则会损失高亮区域的信息。

---

# 二十二、PBR 与 Lumen、光线追踪的关系

这几个概念经常被混淆。

| 技术 | 主要解决的问题 |
|---|---|
| PBR | 光线到达材质表面后如何反射 |
| BRDF | 用数学函数描述方向性反射 |
| Ray Tracing | 光线沿某个方向传播后击中什么 |
| Lumen | 动态全局光照与反射 |
| IBL | 从环境图像获取光照 |
| Shadow Map | 光源方向是否存在遮挡 |
| SSAO | 屏幕空间局部环境遮蔽 |

例如一束光从太阳射向金属剑，再反射到墙壁上。

- 阴影技术判断太阳光能否到达金属剑。
- PBR 计算金属剑会向各个方向反射多少光。
- 光线追踪等技术可以确定反射方向上击中了什么物体。
- 全局光照系统估算反弹光对周围环境的影响。
- 墙壁的 PBR 材质继续计算接收到的光如何反射。

因此，这些技术可以共同组成完整的渲染系统。

---

# 二十三、PBR 常见性能优化

对于 UE5 游戏客户端面试，除了掌握公式，还需要知道如何优化。

## 23.1 数学计算优化

### 五次方优化

菲涅尔公式：

```hlsl
pow(1.0 - VoH, 5.0);
```

可以显式写成：

```hlsl
float x = 1.0 - VoH;

float x2 = x * x;

float x5 = x2 * x2 * x;
```

Shader 编译器也可能自动完成这种优化。

### 合并 G 和分母

```hlsl
float Vis =
    G / (4.0 * NoL * NoV);

float3 Specular =
    D * Vis * F;
```

使用针对特定可见性模型化简后的公式，可以减少部分重复计算。

## 23.2 预计算

| 原始计算 | 优化方式 |
|---|---|
| 漫反射环境积分 | Irradiance Map、SH |
| 镜面环境积分 | 预过滤 Cubemap |
| BRDF 环境积分 | BRDF LUT |
| 静态间接光照 | Lightmap |
| 部分复杂能量补偿 | 预积分查找表 |

## 23.3 减少材质采样

- 使用 ORM 通道打包。
- 合理设置纹理分辨率。
- 使用 Mipmap。
- 使用材质实例复用材质。
- 对远距离角色使用简化材质。
- 避免不必要的复杂材质分层。

## 23.4 减少无效像素计算

- Early-Z，提前深度测试。
- Hi-Z，层次深度剔除。
- 遮挡剔除。
- 降低 Overdraw，减少重复绘制。
- 使用合适的光源剔除策略。
- 控制动态光源覆盖范围。

因为 PBR 中涉及大量逐像素计算，所以减少无效的像素着色工作常常比单独优化某个乘法更加有效。

## 23.5 镜面反射抗锯齿

当粗糙度非常低，GGX 高光分布非常集中时，容易产生：

- 金属高光闪烁。
- 远距离武器亮点跳动。
- 镜头移动时反射抖动。
- 法线贴图细节产生噪声。

常见解决方案：

- 设置合理的最小粗糙度。
- Specular Anti-Aliasing，镜面反射抗锯齿。
- 根据像素覆盖范围内的法线变化调整有效粗糙度。
- 使用合理的法线贴图过滤。
- 配合 TAA、TSR 等时间抗锯齿技术。

---

# 二十四、PBR 高频面试题及答案

## 1. 什么是 PBR？★★★★★

PBR 是基于物理规律的渲染方法，通过能量守恒、微表面理论、菲涅尔效应和物理合理的材质参数，模拟光线与物体表面的相互作用，使材质在不同光照环境下保持较好的一致性。

---

## 2. PBR 最核心的公式是什么？★★★★★

Cook-Torrance 微表面镜面反射公式。

\[
f_{specular}=
\frac{DFG}{4NoLNoV}
\]

其中：

- D 控制微表面法线的统计分布。
- G 控制微表面之间的遮挡。
- F 控制不同入射角度下的反射比例。

再结合漫反射模型，构成完整的反射 BRDF。

---

## 3. 为什么粗糙度越大，高光越模糊？★★★★★

因为粗糙度越大，微表面法线分布越分散，反射光能够分布到更大的方向范围，从而使高光范围增大、峰值降低，环境反射也更加模糊。

---

## 4. 为什么金属没有漫反射？★★★★★

金属具有大量自由电子，光进入金属后会快速衰减，常见可见光条件下，体散射形成的漫反射贡献很小。

因此，常用实时金属度工作流将纯金属的漫反射近似为0，通过有颜色的镜面反射表现材质。

---

## 5. 为什么金属在没有环境反射时容易变黑？★★★★★

纯金属几乎没有漫反射，主要依靠镜面反射表现。

当场景缺少环境光照和环境反射时，除直接光源产生高光的区域外，其他方向能够反射到摄像机的光非常少，因此金属容易表现为黑色。

---

## 6. Metallic 和 Roughness 有什么区别？★★★★★

Metallic 控制材质的金属属性，影响漫反射贡献和基础镜面反射颜色。

Roughness 控制微表面法线分布，影响高光范围、峰值和反射清晰程度。

金属可以非常粗糙，非金属也可以非常光滑。

---

## 7. 为什么非金属的默认 F0 是0.04？★★★★★

许多常见非金属材质的折射率接近1.5。

根据菲涅尔方程：

\[
F_0=
\left(\frac{1.5-1}{1.5+1}\right)^2
=0.04
\]

因此可以使用0.04作为常见非金属材质的基础镜面反射率近似值。

---

## 8. UE5 的 Specular 默认为什么是0.5？★★★★★

传统 UE 材质工作流中，非金属基础反射率采用：

\[
F_0=0.08\times Specular
\]

默认 Specular 为0.5，对应 F0 为0.04，符合大部分普通非金属材质的反射特性。

---

## 9. 为什么 Lambert 漫反射需要除以 π？★★★★★

因为对整个上半球的余弦项积分得到 π。

为了使漫反射模型满足能量归一化，需要将漫反射颜色除以 π。

---

## 10. 为什么 D 项可以大于1？是否违反能量守恒？★★★★★

D 是法线分布密度，可以在特定方向上具有非常高的峰值。

能量守恒约束的是整个方向范围内积分后的反射能量，因此单个方向上的分布密度大于1并不违反能量守恒。

---

## 11. 什么是 IBL？为什么需要预过滤环境贴图？★★★★★

IBL 使用环境图像提供来自各个方向的光照。

由于粗糙材质会反射较大方向范围内的环境光，实时逐像素积分成本非常高，因此提前根据不同粗糙度对环境贴图进行卷积，并保存到不同 Mip 层级中。

运行时根据粗糙度采样对应层级即可近似获得环境反射。

---

## 12. BRDF LUT 有什么作用？★★★★

提前计算与观察角度、粗糙度相关的部分 BRDF 积分。

运行时使用 \(NoV\) 和 Roughness 查询二维纹理，获得缩放系数和偏移系数，再结合 F0 和预过滤环境贴图计算间接镜面反射，从而减少实时积分开销。

---

## 13. PBR 一定需要延迟渲染吗？★★★★

不需要。

PBR 描述光照和材质的计算方式，前向渲染与延迟渲染描述渲染流程的组织方式。

两种渲染路径都可以使用 PBR 材质模型。

---

## 14. PBR 一定需要光线追踪吗？★★★★

不需要。

传统光栅化渲染可以通过 GGX、菲涅尔、Shadow Map、IBL、反射捕获和预计算光照等技术实现 PBR。

光线追踪可以进一步改善光照可见性、反射和间接光照的准确性。

---

## 15. 为什么粗糙金属可能出现额外的能量损失？★★★★

基础微表面模型只考虑单次散射。

被其他微表面遮挡的反射光，在真实世界中可能继续发生多次反射并最终离开表面。

如果模型直接忽略这些贡献，粗糙金属就容易偏暗，可以使用多次散射模型或能量补偿技术改善。

---

# 二十五、最后总结

整个 PBR 原理可以归纳为下面这张知识结构图。

```mermaid
flowchart TD
    A["PBR 基于物理的渲染"] --> B["渲染方程"]
    B --> C["直接光照"]
    B --> D["间接光照"]
    B --> E["自发光"]
    C --> F["BRDF"]
    F --> G["Lambert 漫反射"]
    F --> H["Cook-Torrance 镜面反射"]
    H --> I["D：法线分布 GGX"]
    H --> J["G：几何遮蔽 Smith"]
    H --> K["F：菲涅尔 Schlick"]
    D --> L["漫反射环境光"]
    D --> M["镜面环境反射"]
    L --> N["辐照度贴图与球谐函数"]
    M --> O["预过滤环境贴图"]
    M --> P["BRDF LUT"]
```

如果是准备 **UE5 游戏客户端开发面试**，建议优先记住下面这五个公式。

### ① 完整 BRDF

\[
\boxed{
f_r=
K_d\frac{BaseColor}{\pi}
+
\frac{DFG}{4NoLNoV}
}
\]

### ② GGX 法线分布

\[
\boxed{
D=
\frac{\alpha^2}
{\pi(NoH^2(\alpha^2-1)+1)^2}
}
\]

### ③ 菲涅尔反射

\[
\boxed{
F=F_0+(1-F_0)(1-VoH)^5
}
\]

### ④ 金属度与基础反射率

\[
\boxed{
F_0=lerp(0.04,BaseColor,Metallic)
}
\]

### ⑤ 漫反射能量分配近似

\[
\boxed{
K_d=(1-F)(1-Metallic)
}
\]

最后，把 D、F、G 记成三个问题，就很容易理解整个 Cook-Torrance 模型。

- **D（法线分布）**：有多少微表面能够把光反射到摄像机？
- **G（几何遮蔽）**：这些微表面有没有被其他微表面挡住？
- **F（菲涅尔反射）**：光线到达这些微表面后，有多少比例会发生反射？

理解这三个问题，再结合能量守恒、金属度、粗糙度和 IBL，就掌握了现代游戏实时 PBR 的核心原理。
